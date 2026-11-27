---
title: SAML IdP and SP Setup Lab
module: Identity and Access Management
category: SAML
difficulty: Intermediate
tags:
  - saml
  - lab
  - idp
  - sp
  - python3-saml
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# SAML IdP and SP Setup Lab

> [!info]+ Key idea
>
> This lab builds an isolated SAML federation with a local identity provider and service provider. You generate certificates, exchange metadata, log in with synthetic identities, and observe the full browser flow before moving to inspection and validation exercises.

## Lab Title

SAML Identity Provider and Service Provider Setup with Local Hostnames

## Objective

Build a working SAML 2.0 federation on one machine. By the end, the reader can start a local IdP and SP, generate and exchange metadata, complete a browser single sign-on flow with a synthetic identity, and explain how each message moves between the components. The lab also establishes the environment used by [[Metadata-Exchange-Lab]], [[Assertion-Inspection-Lab]], and [[Signed-Assertion-Validation-Lab]].

## Difficulty

Intermediate. The reader needs basic command line skills, familiarity with Python virtual environments, and an understanding of the IdP and SP roles from [[02-Identity-and-Service-Provider]]. No prior SAML configuration experience is required.

## Estimated Duration

90 to 120 minutes for a first run. A repeat run with prepared files takes about 30 minutes.

## Prerequisites

- Python 3.10 or newer with `pip`.
- OpenSSL 1.1.1 or newer.
- A modern browser with developer tools.
- Local administrator access to edit the hosts file, or a container runtime with an isolated network.
- Completion of the reading in [[01-SAML-Fundamentals]] and [[25-Web-Browser-SSO-Profile]].
- An isolated directory that contains no real credentials or personal data.

> [!warning]+ Authorized practice only
>
> Bind every service to loopback or an isolated container network. Use synthetic identities only. Never connect this lab to a production directory or a real identity provider.

## Environment

The lab uses two local hostnames on one machine. `sp.lab.example.test` hosts a Flask service provider using python3-saml. `idp.lab.example.test` hosts an identity provider based on the maintained pysaml2 example IdP. Both resolve to `127.0.0.1` through the hosts file. Distinct hostnames matter because SAML validation compares exact URLs.

```mermaid
flowchart TD
  B["Browser"] -->|"AuthnRequest"| I["Local pysaml2 IdP"]
  I -->|"Login form"| B
  B -->|"Signed response"| S["Local Flask SP"]
  S -->|"Session"| B
  M["Exchanged metadata files"] --> I
  M --> S
```

The diagram shows the browser as the messenger. The SP and IdP exchange metadata out of band before any login happens. Neither application calls the other directly during the basic flow.

## Required Tools

- `python3` and `pip` for the virtual environment.
- `flask`, `python3-saml`, and `pysaml2` Python packages.
- `openssl` for certificate generation and fingerprint checks.
- A text editor for settings files.
- Browser developer tools for capturing requests.
- Optional: `xmlsec1` for independent signature verification.

## Setup Instructions

Create the project layout and install the packages.

```bash
mkdir -p saml-lab/idp/certs saml-lab/idp/metadata
mkdir -p saml-lab/sp/settings saml-lab/sp/certs saml-lab/sp/metadata
python3 -m venv saml-lab/.venv
source saml-lab/.venv/bin/activate
python -m pip install --upgrade pip
python -m pip install flask python3-saml pysaml2 isodate
```

Purpose: create an isolated directory and install maintained libraries. Prerequisites: Python and OpenSSL installed. Explanation: `venv` isolates the lab packages. The three SAML packages provide the SP toolkit, the IdP library, and ISO 8601 parsing. Expected output: a successful install. Error handling: if `lxml` or `xmlsec` fails to build, install operating system development headers and reinstall `lxml` from source as the python3-saml project recommends. The commands are illustrative and `NOT_TESTED` in this environment.

Add the hostnames to the hosts file. On Linux this is `/etc/hosts`. On Windows it is `C:\Windows\System32\drivers\etc\hosts`.

```text
127.0.0.1  sp.lab.example.test
127.0.0.1  idp.lab.example.test
```

Generate two separate self-signed signing certificates.

```bash
openssl req -x509 -newkey rsa:3072 -sha256 -nodes -days 397 \
  -keyout idp/certs/idp-signing.key -out idp/certs/idp-signing.crt \
  -subj "/C=US/O=Lab/CN=idp.lab.example.test" \
  -addext "keyUsage=digitalSignature"

openssl req -x509 -newkey rsa:3072 -sha256 -nodes -days 397 \
  -keyout sp/certs/sp.key -out sp/certs/sp.crt \
  -subj "/C=US/O=Lab/CN=sp.lab.example.test" \
  -addext "keyUsage=digitalSignature"

openssl x509 -in idp/certs/idp-signing.crt -noout -fingerprint -sha256
```

Purpose: create distinct keys for the IdP and SP. Explanation: separate keys follow the principle in [[33-Certificate-Management]]. The fingerprint is recorded for out-of-band comparison. Expected output: two key and certificate pairs and one fingerprint line. Error handling: use a configuration file if `-addext` is unsupported. Security considerations: these are lab-only keys. Limitations: illustrative and `NOT_TESTED` here.

Configure the SP with `settings.json` containing `strict: true`, the SP entity ID and ACS URL, the IdP entity ID and SSO URL, and the IdP certificate without PEM markers. Use the shape shown in [[40-SP-Configuration]]. Configure the IdP by copying the pysaml2 `example/idp2` files, renaming `idp_conf.py.example`, and setting the entity ID, endpoints, signing certificate path, and synthetic users. Use the official example and documentation for exact option names because they vary by version.

## Test Identities

Use only synthetic identities. The following table lists the lab accounts.

| Username | Role | Attributes | Password storage |
|---|---|---|---|
| `lab-user-01` | Standard lab user | `cn=Lab User One`, `groups=lab-users` | Lab configuration only |
| `lab-admin-99` | Elevated lab user | `cn=Lab Admin`, `groups=lab-admins` | Lab configuration only |

Never reuse a password from a real system. Do not place these credentials in a shared note or a repository. Delete them during cleanup.

## Step-by-Step Procedure

1. Confirm both hostnames resolve to loopback.
2. Start the IdP from its example entry point and open its metadata endpoint in the browser. Confirm the entity ID and signing certificate fingerprint.
3. Start the Flask SP and open its metadata endpoint. Confirm the SP entity ID, ACS URL, and certificate.
4. Copy each metadata file into the other entity's `metadata` directory and configure each side to trust the other.
5. Open the SP login route. Confirm the browser is redirected to the IdP SSO endpoint and that an `AuthnRequest` ID is stored in the SP session.
6. Authenticate as `lab-user-01`. Confirm the IdP posts a signed response to the SP ACS endpoint.
7. Confirm the SP creates a session and displays the NameID and attributes.
8. Capture the `SAMLResponse` form field in the browser developer tools and decode it with the safe script in [[42-Assertion-Inspection]].
9. Trigger logout and confirm the browser returns through the SLS endpoint.
10. Record the request ID, response ID, and assertion ID for the report. Keep identifiers only, not the full message.

## Commands and Code

Map the Flask request to the toolkit request dictionary.

```python
from urllib.parse import urlparse


def prepare_request(request):
    url_data = urlparse(request.url)
    return {
        "http_host": request.netloc,
        "script_name": request.path,
        "get_data": request.args.copy(),
        "post_data": request.form.copy(),
        "https": "on" if request.scheme == "https" else "off",
    }
```

Purpose: build the dictionary expected by python3-saml. Explanation: the toolkit uses these fields to reconstruct the current URL for destination validation. Expected output: a dictionary accepted by `OneLogin_Saml2_Auth`. Error handling: missing fields cause destination errors. Limitations: illustrative and `NOT_TESTED` here.

Start the login and store the request ID.

```python
from onelogin.saml2.auth import OneLogin_Saml2_Auth

auth = OneLogin_Saml2_Auth(prepare_request(request))
url = auth.login()
request_id = auth.get_last_request_id()
session.setdefault("saml_pending_requests", {})
session["saml_pending_requests"][request_id] = {"issuer": "https://idp.lab.example.test/metadata"}
session.modified = True
```

Purpose: record the AuthnRequest ID before leaving the SP. Explanation: `get_last_request_id()` exposes the ID placed in the request. Storing it in a collection supports multiple tabs. Expected output: a redirect URL and one pending entry. Security considerations: the session must be server-side or signed. Limitations: illustrative and `NOT_TESTED` here.

Verify the certificate used by the IdP matches the configured one.

```bash
openssl x509 -in idp/certs/idp-signing.crt -noout -fingerprint -sha256
```

Expected output format: a colon-separated SHA-256 fingerprint that matches the value recorded in the SP settings and the IdP metadata.

## Expected Results

- Both hostnames resolve to `127.0.0.1`.
- The IdP metadata entity ID is `https://idp.lab.example.test/metadata`.
- The SP metadata entity ID is `https://sp.lab.example.test/metadata`.
- The certificate fingerprints in metadata match the locally generated certificates.
- Login redirects the browser to the IdP and returns a signed response to `/acs`.
- The SP displays `lab-user-01` and the `lab-users` group.
- The response status is Success.
- Logout returns the browser to the SP and clears the session.
- The SP reports no validation errors in strict mode.

## Technical Explanation

The flow has four moves. First, the SP builds an AuthnRequest with a random ID and redirects the browser. Second, the IdP authenticates the synthetic user and builds an assertion containing issuer, subject, conditions, attribute statement, and a signature. Third, the browser posts the base64 response to the ACS. Fourth, the SP verifies the signature and all conditions before creating a session.

The IdP and SP never need to call each other directly. Metadata carries the endpoints and certificates. This is why metadata integrity matters: a replaced certificate would let an attacker sign assertions the SP trusts. The browser carries the messages, which is why the SP must validate them rather than trust their origin.

The `InResponseTo` value binds the response to the request the SP issued. The audience and recipient values bind the assertion to this SP. The time window limits how long a captured assertion is useful. Together these controls make the lab a faithful model of a real federation without any real user data.


### Additional background on the flow

It is worth restating why each artifact exists. The AuthnRequest tells the IdP who is asking for a login and where the response should go. The IdP builds an assertion that states who the user is, when the statement was made, how long it is valid, and which service may consume it. The signature binds those statements to the IdP key. The response wraps the assertion for transport. The browser carries both, which is why the SP must validate rather than trust the origin of the POST.

The request ID, response ID, and assertion ID have different jobs. The request ID binds the response to a transaction the SP started. The response ID identifies the protocol message. The assertion ID identifies the statement about the user and is the value used for replay protection. Confusing these three makes debugging difficult, so record them separately in the lab report.

A new learner often asks why the IdP does not call the SP directly. The Web Browser SSO profile is designed around a browser that may be anywhere on the network. Direct server-to-server calls would require the IdP to reach every SP endpoint, which is impractical across firewalls and NAT. The browser solves reachability; signatures and conditions solve trust. The lab reproduces this arrangement exactly.

### Extensions worth trying after the baseline

Add a second SP and register it at the IdP. Log in to both with the same synthetic user and compare the audience and recipient fields. Configure different attribute release for each SP. These changes show that federation is a set of pairwise trust relationships, not a global login. Keep the same isolation rules and generate a new certificate for the second SP.

Add signed AuthnRequests and observe the signature parameters in the redirect URL. Add assertion encryption and observe that a successful decryption does not remove the need for validation. Each extension adds one concept without changing the rest of the environment. Record the result in the build note and restore the baseline before moving to the next lab.

### More on exact matching

Every URL in this lab is compared as an exact string. The scheme, host, port, path, and any trailing slash all matter. The hostnames were chosen to make this visible: `sp.lab.example.test` and `idp.lab.example.test` differ in one label, so a mistake is obvious. In a real federation the two hosts may share a domain and differ only by a subdomain or a path. The same exactness applies there. When a login fails with a destination error, the first thing to compare is the full string in the message against the full string in the settings.

This rule also applies to entity identifiers. An entity ID looks like a URL but is used as a name. Never change one without coordinating with every partner, and never treat two values that differ only by a trailing slash as equivalent. The lab gives you a safe place to see what happens when they differ.

### Preparing for the next labs

Keep the federation running after this lab if the next exercises will follow immediately. Save the build note with hostnames, entity IDs, and fingerprints. Confirm a clean login one last time so the baseline is known. The metadata lab changes trust configuration, the inspection lab reads messages, and the validation lab deliberately breaks them. Each assumes this setup is stable and reproducible.
## Verification

- Inspect the captured response and confirm `Destination` equals the ACS URL.
- Confirm `InResponseTo` equals the request ID stored in the SP session.
- Confirm the audience equals the SP entity ID.
- Confirm the issuer equals the IdP entity ID.
- Confirm `StatusCode` is Success.
- Confirm the signature method is RSA-SHA256 or stronger.
- Confirm the SP session contains the NameID and attributes.
- Trigger a second login in another tab and confirm both succeed, proving the pending store is a collection.

## Troubleshooting

| Symptom | Likely cause | Action |
|---|---|---|
| Hostname does not resolve | Hosts file not saved | Save the file and flush DNS cache |
| IdP metadata missing | Example configuration incomplete | Recheck the pysaml2 example config |
| Signature invalid at SP | Wrong IdP certificate | Compare fingerprints |
| Destination error | URL mismatch across proxy or port | Align settings with the browser URL |
| InResponseTo error | Request ID not stored | Check session middleware and cookies |
| Audience error | Entity ID mismatch | Align metadata and settings |
| Settings validation error | Wrong binding URI | Correct the named field |

See [[28-Signature-Validation-Errors]] for a deeper method.

## Security Considerations

Keep the services bound to loopback. Use synthetic users and lab-only certificates. Do not expose the IdP login form to the internet. Do not paste real assertions, tokens, or personal data into the notes. Treat the lab as a place to make mistakes safely: deliberately break a setting, observe the failure, then restore it. That is how validation behaviour becomes intuitive.

## Cleanup

1. Close the browser tabs and stop both servers.
2. Remove the two hostnames from the hosts file.
3. Delete the `saml-lab` directory, including all private keys.
4. Delete any captured `SAMLResponse` values from shell history or notes.
5. Remove the virtual environment.

Keep only the observations recorded without credentials or full messages.

## Review Questions

1. Why do the SP and IdP need different hostnames?
2. What does `InResponseTo` prove, and what does it not prove?
3. Why must the IdP signing certificate come from trusted metadata rather than the message?
4. What breaks if both entities use the same signing key?
5. How would you confirm that the SP, not the IdP, created the session?
6. Why should the pending request store be a collection rather than one value?

## References

- [OASIS SAML 2.0 Profiles](http://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [python3-saml toolkit](https://github.com/SAML-Toolkits/python3-saml) — SAML-Toolkits. Accessed 2026-11-27.
- [pysaml2 project](https://github.com/IdentityPython/pysaml2) — IdentityPython. Accessed 2026-11-27.
- [pysaml2 example IdP](https://github.com/IdentityPython/pysaml2/tree/master/example/idp2) — IdentityPython. Accessed 2026-11-27.
- [OASIS SAML 2.0 Bindings](http://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OpenSSL documentation](https://docs.openssl.org/) — OpenSSL project. Accessed 2026-11-27.
