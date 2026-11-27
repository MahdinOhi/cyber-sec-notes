---
title: Local IdP and SP Setup
module: Identity and Access Management
category: SAML
difficulty: Intermediate
tags:
  - saml
  - lab
  - idp
  - sp
  - python3-saml
  - pysaml2
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Local IdP and SP Setup

> [!info]+ Key idea
>
> A local identity provider and service provider let a learner practice SAML without touching a production federation. Use maintained libraries on both sides, synthetic identities, separate signing keys, and local hostnames so that every message can be inspected safely.

## 1. Introduction: why build a local federation

SAML is hard to learn from reading alone. The interesting behaviour happens in the redirects, the base64-encoded form fields, and the exact values inside the assertion. A local federation gives the learner a complete system where every message can be captured and every configuration change can be observed.

The lab in this note uses two applications on one machine:

- An identity provider (IdP) based on the maintained `pysaml2` library, using its official example IdP as a starting point.
- A service provider (SP) built with Flask and the maintained `python3-saml` toolkit.

Both use synthetic identities only. The IdP signs responses with a locally generated certificate. The SP trusts that certificate through its settings. No real user accounts, no real credentials, and no public identity provider are involved.

> [!warning]+ Isolate the lab
>
> Bind services to loopback or an isolated container network. Do not expose the IdP or SP to the internet. Never reuse a password from a real system for a synthetic lab account. See the authorized-practice callout in [[27-XML-Signature-Wrapping]].

## 2. Architecture

```mermaid
flowchart TD
  B["Browser on lab host"] -->|"GET /sso"| S["Flask SP with python3-saml"]
  S -->|"AuthnRequest via redirect"| B
  B -->|"AuthnRequest"| I["pysaml2 example IdP"]
  I -->|"Login form"| B
  B -->|"Synthetic credentials"| I
  I -->|"Signed Response via POST"| B
  B -->|"SAMLResponse to ACS"| S
  S -->|"Validated session"| B
  M["SP and IdP metadata files"] --> S
  M --> I
  C["Local certificates"] --> I
  C --> S
```

The diagram shows the browser as the messenger. The SP and IdP never call each other directly in the basic flow. They exchange metadata out of band, and the browser carries the signed messages. The metadata and certificate boxes feed both applications.

## 3. Components and directory layout

A clear directory layout keeps the lab understandable.

```text
saml-lab/
  idp/
    idp.py                 from pysaml2 example/idp2
    idp_conf.py            local configuration
    idp_user.py            synthetic user store
    certs/
      idp-signing.crt
      idp-signing.key
    metadata/
      idp-metadata.xml
  sp/
    app.py                 Flask application
    settings/
      settings.json
      advanced_settings.json
    certs/
      sp.crt
      sp.key
    metadata/
      sp-metadata.xml
  shared/
    README.txt             local hostnames and fingerprints
```

Keep private keys inside the lab directory, never in a shared note. The `shared/README.txt` file records synthetic hostnames and certificate fingerprints so the two halves can be configured consistently. See [[39-Metadata-Generation]] and [[40-SP-Configuration]] for the detailed files.

## 4. Prerequisites

- Python 3.10 or newer and `pip`.
- OpenSSL 1.1.1 or newer for certificate generation.
- A modern browser with developer tools.
- Local administrator access to add hostnames, or a container runtime with an isolated network.
- Optional: `xmlsec1` and `openssl` command line tools for inspection.
- A code editor.

Install the Python packages in a virtual environment so the lab does not affect other projects.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install flask python3-saml pysaml2 isodate
```

Explanation: `venv` creates an isolated interpreter. `flask` provides the SP web application. `python3-saml` provides the SP SAML logic and depends on `xmlsec` and `lxml` bindings. `pysaml2` provides the IdP. `isodate` parses the ISO 8601 timestamps used by SAML. Expected output: a successful install with no compiler errors. Error handling: if `lxml` or `xmlsec` fails to build, install the operating system development packages and reinstall `lxml` from source as recommended by the python3-saml project. Security considerations: do not install these packages globally in a shared environment. Limitations: commands are illustrative and `NOT_TESTED` here.

## 5. Local hostnames

Use distinct hostnames so the SP and IdP have different origins. Add entries to the hosts file on the lab machine.

```text
# Add to /etc/hosts on Linux or C:\Windows\System32\drivers\etc\hosts on Windows.
127.0.0.1  sp.lab.example.test
127.0.0.1  idp.lab.example.test
```

Purpose: give each application a stable origin and matching entity identifiers. Explanation: SAML binding is sensitive to exact URLs, so stable names avoid failures when the port or address changes. Expected output: both names resolve to loopback. Error handling: flush the DNS cache if the names do not resolve. Security considerations: these names are reserved for the lab; never point them at a real service. Limitations: host file editing requires elevated privileges on some systems.

For a purely local lab, HTTP on distinct ports is acceptable. In any environment that is not fully isolated, use HTTPS with locally trusted certificates, because bearer assertions must not travel over an untrusted channel. The python3-saml request dict has an `https` field that the application must set correctly when TLS terminates at the application.

## 6. Certificates

Generate separate signing certificates for the IdP and SP. The commands below mirror [[33-Certificate-Management]].

```bash
mkdir -p idp/certs sp/certs shared

# IdP signing key and certificate.
openssl req -x509 -newkey rsa:3072 -sha256 -nodes -days 397 \
  -keyout idp/certs/idp-signing.key -out idp/certs/idp-signing.crt \
  -subj "/C=US/O=Lab/CN=idp.lab.example.test" \
  -addext "keyUsage=digitalSignature"

# SP signing key and certificate.
openssl req -x509 -newkey rsa:3072 -sha256 -nodes -days 397 \
  -keyout sp/certs/sp.key -out sp/certs/sp.crt \
  -subj "/C=US/O=Lab/CN=sp.lab.example.test" \
  -addext "keyUsage=digitalSignature"

# Record fingerprints for out-of-band comparison.
openssl x509 -in idp/certs/idp-signing.crt -noout -fingerprint -sha256
openssl x509 -in sp/certs/sp.crt -noout -fingerprint -sha256
```

Purpose: create distinct self-signed signing keys for both entities. Explanation: `-x509` creates a self-signed certificate, `-nodes` leaves the lab key unencrypted, and `-addext` restricts key usage. Expected output: two key and certificate pairs and two SHA-256 fingerprint lines. Error handling: if `-addext` is unavailable, use a configuration file. Security considerations: these keys are lab-only; never copy them into a production system. Limitations: illustrative and `NOT_TESTED` here. Testing: confirm the fingerprints differ.

## 7. The IdP side

The `pysaml2` project ships an example IdP under `example/idp2`. It contains `idp.py`, `idp_conf.py.example`, and `idp_user.py`. Start from that example rather than writing an IdP from scratch.

1. Copy `idp.py`, `idp_conf.py.example`, `idp_user.py`, the templates, and the static files into `saml-lab/idp/`.
2. Rename `idp_conf.py.example` to `idp_conf.py`.
3. Set the entity ID to `https://idp.lab.example.test/metadata` or the local HTTP equivalent.
4. Point the signing certificate and key settings at the files created in section 6.
5. Define synthetic users in `idp_user.py`, for example `lab-user-01` and `lab-admin-99`. Use synthetic passwords stored only in the lab configuration, never real credentials.
6. Configure the IdP to issue a bearer assertion with `NameID`, an `AudienceRestriction` for the SP entity ID, and short `NotBefore` and `NotOnOrAfter` values.

Start the IdP with the example entry point and confirm its metadata endpoint is reachable. Consult the official pysaml2 documentation and the example files for the exact configuration keys, because they vary by version. Do not guess option names.

> [!note]+ Use the official example as the source of truth
>
> The pysaml2 example IdP already implements the entity configuration, metadata endpoint, login form, and response signing. Copying and adapting it is safer and shorter than writing an IdP from memory. See [[41-IdP-Configuration]] for the settings that matter for this lab.

## 8. The SP side

The SP is a Flask application using python3-saml. The minimal settings are shown here; the full files appear in [[40-SP-Configuration]].

```json
{
  "strict": true,
  "debug": true,
  "sp": {
    "entityId": "https://sp.lab.example.test/metadata",
    "assertionConsumerService": {
      "url": "https://sp.lab.example.test/acs",
      "binding": "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
    },
    "singleLogoutService": {
      "url": "https://sp.lab.example.test/sls",
      "binding": "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect"
    },
    "NameIDFormat": "urn:oasis:names:tc:SAML:1.1:nameid-format:unspecified"
  },
  "idp": {
    "entityId": "https://idp.lab.example.test/metadata",
    "singleSignOnService": {
      "url": "https://idp.lab.example.test/sso",
      "binding": "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect"
    },
    "singleLogoutService": {
      "url": "https://idp.lab.example.test/slo",
      "binding": "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect"
    },
    "x509cert": "PASTE_THE_IdP_CERTIFICATE_WITHOUT_PEM_MARKERS"
  }
}
```

Purpose: configure the SP with its own endpoints and the IdP signing certificate. Explanation: `strict` activates full validation. The SP entity ID and ACS URL must match the metadata exactly. The `idp.x509cert` value is the public certificate created in section 6, pasted without the BEGIN and END lines. Expected output: a valid settings file that the toolkit accepts. Error handling: the toolkit reports settings errors at startup; fix the exact field named in the error. Security considerations: paste only public certificate data; never paste a private key. Limitations: illustrative, `NOT_TESTED` here. Testing: validate SP metadata with the toolkit's `validate_metadata` method.

The Flask application needs four routes: metadata publication, login, ACS, and SLS. The toolkit documentation provides complete demos for Flask and Django. Adapt the demo rather than writing the request dict mapping from memory; the exact keys for the request dict are documented by the project.

## 9. Running the flow

1. Start the IdP and confirm its login page loads.
2. Start the SP and visit its login route.
3. The SP redirects the browser to the IdP with an AuthnRequest. Confirm the request ID is stored in the SP session.
4. Authenticate with a synthetic identity such as `lab-user-01`.
5. The IdP posts a signed response to the SP's ACS endpoint.
6. The SP validates the response and creates a session. The page shows the NameID and attributes.
7. Capture the `SAMLResponse` field in the browser developer tools and decode it for inspection. See [[42-Assertion-Inspection]].
8. Trigger logout and confirm the SLS endpoint processes the logout messages. See [[09-Single-Logout-Service]].

```bash
# Decode a captured SAMLResponse for inspection (lab use only).
python3 - <<'PY'
import base64
from defusedxml.common import DefusedXmlException
from lxml import etree

encoded = input("Paste captured SAMLResponse: ").strip()
raw = base64.b64decode(encoded)
parser = etree.XMLParser(resolve_entities=False, no_network=True,
                         load_dtd=False, huge_tree=False)
print(etree.tostring(etree.fromstring(raw, parser=parser),
                     pretty_print=True).decode())
PY
```

Purpose: turn a captured form field into readable XML. Prerequisites: the Python packages from section 4. Explanation: `b64decode` reverses the POST binding encoding. The parser disables DTD and entity processing before building the tree. Expected output: formatted XML with `Response`, `Assertion`, and `Signature` elements. Error handling: a decode error usually means the field was copied with whitespace; trim it. Security considerations: inspect only lab messages; never print real assertions into a terminal log. Limitations: illustrative and `NOT_TESTED` here. Testing: confirm the `InResponseTo`, audience, and timestamp values match the lab configuration.

## 10. Verification checklist

- The SP metadata entity ID matches `sp.entityId`.
- The IdP metadata signing certificate fingerprint matches the generated certificate.
- The AuthnRequest ID is present in the SP session before the redirect.
- The response status is Success.
- The signature verifies with the IdP certificate.
- Audience equals the SP entity ID.
- Destination and recipient equal the ACS URL.
- `InResponseTo` equals the stored request ID.
- The assertion is inside its time window.
- Logout returns the browser to the SP with a validated LogoutResponse.

## 11. Troubleshooting

| Symptom | Likely cause | Action |
|---|---|---|
| IdP page does not load | Wrong port or host entry | Check hosts file and listening port |
| Signature invalid at SP | Wrong IdP certificate configured | Compare fingerprints |
| Audience error | SP entity ID mismatch | Align metadata and settings |
| Destination error | URL string mismatch | Use the exact ACS URL |
| InResponseTo error | Request ID not stored | Check session storage and cookies |
| Settings validation error | Wrong binding or endpoint | Check the named field |

See [[28-Signature-Validation-Errors]] for a deeper triage method.

## 12. Security considerations

The lab is safe only while it stays isolated. Bind services to loopback, use synthetic users, use lab-only certificates, and never connect the IdP to a real directory. Do not reuse lab passwords elsewhere. Do not paste real assertions, tokens, or personal data into notes. When the exercise ends, remove the host entries and delete the key files as described in [[SAML-IdP-SP-Setup-Lab]].

## 13. Summary

A local SAML lab uses pysaml2 as the IdP and python3-saml as the SP. Generate separate self-signed certificates, configure matching entity IDs and endpoints, exchange metadata, and use synthetic identities. Walk through login, inspect the response, validate the signature and conditions, and complete logout. The lab is a safe place to practise every check in [[37-SAML-Assertion-Validation-Steps]] before working with a real federation.


## 14. Security policy and assurance choices

The lab deliberately uses a single factor, password based authentication. That is enough to learn SAML, but it is not a model for production assurance. NIST SP 800-63-4 describes digital identity guidelines, including assurance levels and the use of multifactor authentication. When the lab is extended, change one thing at a time: first add a second factor at the IdP, then observe how the `AuthnContextClassRef` in the assertion changes, then configure the SP to require that context. The SAML protocol carries the statement about how authentication happened; it does not perform the authentication itself.

A useful extension is to require signed AuthnRequests. The SP publishes its certificate in metadata and enables `authnRequestsSigned`. The IdP imports the SP metadata and verifies the request. Capture the redirect and observe that the signature is in the query string rather than the XML. This exercise connects the local lab to [[21-HTTP-Redirect-Binding]] and shows why exact URL reconstruction matters.

Another extension is to encrypt the assertion. Generate a separate SP encryption key, publish it in SP metadata as a KeyDescriptor with `use="encryption"`, and configure the IdP to encrypt to that certificate. The SP needs the matching private key. Confirm that decryption does not replace signature validation: an encrypted assertion still needs every condition check after it is decrypted.

## 15. Keeping the lab reproducible

Write a short build note that records every command used to create the lab, the exact certificate fingerprints, the entity IDs, and the port numbers. A lab that cannot be rebuilt is only useful once. Store the note without private keys. When something breaks, rebuild from the note rather than patching the current state; that confirms the steps are complete and teaches the flow again.

Version control the configuration files but not the private keys. Add a ignore rule for `*.key` and for captured response files. It is surprisingly easy to commit a lab key, and a lab key committed to a repository is a habit that will follow into larger projects. Review the repository contents before sharing it.

Record observations in a table with columns for scenario, request ID, assertion ID, result, and lesson. Keep identifiers but not full messages. After completing the inspection and validation labs, the table becomes a personal reference that explains what each field does. That is the educational goal of the whole exercise.

## 16. Connecting the lab to the security notes

Every security control in this module can be demonstrated here. Delete the IdP certificate from the SP settings and observe a signature failure. Change the audience and observe an audience error. Shift the clock on one host and observe a time failure. Replay a captured response and observe the replay behaviour, or the lack of it if no cache is configured. Modify the XML structure and observe whether the SP consumes the signed node. Each demonstration turns an abstract warning into a concrete memory.

Do these experiments only in the lab. The same changes in a production federation create outages or expose users. The local environment exists so mistakes are cheap. Use that freedom deliberately: break one thing, predict the error, then verify the prediction. Prediction is what separates understanding from recognition.

## 17. Summary of the setup

The setup is complete when both hostnames resolve, both metadata endpoints describe the correct entity IDs and endpoints, the certificate fingerprints match the local keys, a login with `lab-user-01` succeeds, and a logout clears the session. Everything else in this module builds on that baseline. If the baseline is unstable, fix it before studying validation failures, because a broken environment produces misleading errors.


## 18. Extending the lab safely

A local federation is a platform for experiments. Once the baseline works, change one setting at a time and predict the result before testing. Good experiments include removing a signature requirement, changing the audience, shifting the SP clock by a few minutes, and replaying a captured response. Each experiment maps directly to a security note in this module. Keep a table of the change, the predicted error, and the observed error. The difference between prediction and observation is where learning happens.

Any extension must preserve isolation. Keep services bound to loopback, keep identities synthetic, and keep keys inside the lab directory. Do not add a real directory or a real identity provider to the same machine without a clear boundary. If the lab is running in a container, keep it on a dedicated network and do not publish ports to the host interface. The point is to make mistakes cheap and contained.

Record the exact package versions in the build note. SAML libraries change their defaults over time; python3-saml enabled strict mode by default from version 1.8.0 and changed algorithm defaults in 1.13.0. A lab built with an older version may behave differently from the notes. Rebuilding the lab after an upgrade is a useful way to see which behaviours changed and to catch a default that no longer matches the documented expectations.

## 19. Working with multiple relying parties

A single SP is enough to learn the flow. A second SP makes federation concepts clearer. Clone the SP directory, change its entity ID and ACS URL, generate a new certificate, and register the new entity at the IdP. Log in to each SP with the same synthetic user and capture both responses. Compare the audience and recipient values. They should differ, which demonstrates why an assertion for one SP cannot be used at the other.

Add a third configuration where the IdP releases different attributes to the two SPs. Confirm that the second SP never receives the first SP's attributes. This is attribute release policy in action, and it is a practical introduction to least privilege in a federation. The IdP configuration notes explain the policy shape; the local lab makes the result visible.

When two SPs share a hostname with different paths, watch how the destination comparison behaves. A trailing slash or a different path is a different URL string, so the endpoints must be configured exactly. Using distinct hostnames avoids most of this confusion, which is why the lab chose that design.

## 20. Records to keep and records to avoid

Keep entity IDs, endpoint URLs, certificate fingerprints, package versions, request and assertion identifiers, error codes, and observations. These records describe the system without exposing replay assets or personal data. Delete private keys, full base64 messages, session cookies, and any password from the final notes. A lab report that is safe to share is much more useful than one that has to be hidden.

If a screenshot is needed, capture the decoded field list rather than the raw form value. Blur any identifier that could be tied to a real system, although in this lab everything is synthetic. Do not paste captured XML into a chat or a public document. The habit matters because the same workflow will later be used near real systems.

## 21. Summary of the learning path

This lab created the environment. [[Metadata-Exchange-Lab]] established trust between the entities. [[Assertion-Inspection-Lab]] made the messages readable. [[Signed-Assertion-Validation-Lab]] proved that the controls work by breaking each one. Together these exercises cover the practical side of the SAML module. A reader who can rebuild the lab from memory and explain every field in a captured assertion has understood the material, not merely memorised definitions.

## 22. Final verification before moving on

Before leaving the setup lab, verify five things in one sitting. The SP login route redirects to the IdP with a fresh AuthnRequest ID. The IdP login accepts `lab-user-01` and issues a signed response. The SP ACS endpoint validates that response and creates a session containing the NameID and attributes. The captured response has an audience matching the SP entity ID and an InResponseTo matching the stored request ID. Logout clears the session at both ends. If all five hold, the environment is ready for the metadata, inspection, and validation exercises.

Write the observed values into the build note, including the port numbers, the entity IDs, and the certificate fingerprints. Do not write any password or private key. The note should let a reader rebuild the same environment without guessing. This is the last task in the setup, and it is the one that makes the next three labs meaningful.

### Final note on isolation

Isolation is what makes the lab safe and what makes the results trustworthy. A local hostname, a loopback bind, and synthetic users mean a mistake cannot affect anyone else. They also mean that every error you see comes from your configuration rather than from an unrelated production change. Keep that isolation until the lab is deleted. When the exercises are finished, removing the hosts entries and the key files is part of the work, not an optional cleanup step.
## References

- [OASIS SAML 2.0 Profiles](http://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [python3-saml toolkit](https://github.com/SAML-Toolkits/python3-saml) — SAML-Toolkits. Accessed 2026-11-27.
- [pysaml2 project](https://github.com/IdentityPython/pysaml2) — IdentityPython. Accessed 2026-11-27.
- [pysaml2 example IdP](https://github.com/IdentityPython/pysaml2/tree/master/example/idp2) — IdentityPython. Accessed 2026-11-27.
- [OASIS SAML 2.0 Bindings](http://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OpenSSL documentation](https://docs.openssl.org/) — OpenSSL project. Accessed 2026-11-27.
- [NIST SP 800-63-4](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
