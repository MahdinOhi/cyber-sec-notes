---
title: SAML Metadata Exchange Lab
module: Identity and Access Management
category: SAML
difficulty: Intermediate
tags:
  - saml
  - lab
  - metadata
  - certificate
  - federation
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# SAML Metadata Exchange Lab

> [!info]+ Key idea
>
> This lab generates metadata on both sides of a local federation, validates it, exchanges it, and confirms that each entity trusts the correct certificate. It also practises a certificate rollover with an overlap window.

## Lab Title

Generating, Validating, and Exchanging SAML Metadata Between a Local IdP and SP

## Objective

Generate metadata from the local IdP and SP built in [[SAML-IdP-SP-Setup-Lab]], validate each document, exchange them through a controlled local channel, and import the partner's signing certificate into each configuration. Then perform a safe certificate rollover and confirm that logins keep working. By the end, the reader can explain why metadata is a trust anchor.

## Difficulty

Intermediate. The reader should have completed the IdP and SP setup lab and understand the entity descriptor structure from [[39-Metadata-Generation]].

## Estimated Duration

60 to 90 minutes, including the rollover exercise.

## Prerequisites

- A working local IdP and SP from [[SAML-IdP-SP-Setup-Lab]].
- Python virtual environment with the lab packages installed.
- OpenSSL and a text editor.
- Browser developer tools.
- Synthetic identities only.

## Environment

The lab keeps metadata in two directories. Each entity publishes its own document and consumes a copy of the partner's document. No network fetch is required; files are copied through the local `shared` directory. This keeps the trust decision explicit and avoids server-side request forgery risks.

```mermaid
flowchart TD
  S["SP settings and SP cert"] --> G1["Generate SP metadata"]
  I["IdP config and IdP cert"] --> G2["Generate IdP metadata"]
  G1 --> V["Validate both documents"]
  G2 --> V
  V --> X["Exchange through shared directory"]
  X --> C["Compare certificate fingerprints"]
  C --> T["Test login in both directions"]
```

The diagram shows that validation and fingerprint comparison sit between generation and use. Skipping them is the most common cause of a broken federation.

## Required Tools

- `python3-saml` for SP metadata generation and validation.
- `pysaml2` and its example IdP configuration for IdP metadata.
- `openssl` for fingerprint comparison.
- `defusedxml` and `lxml` for safe parsing of metadata.
- `cryptography` for reading the certificate bytes from metadata.
- A browser for the final login check.

## Setup Instructions

Activate the virtual environment from the setup lab. Confirm both servers are stopped before editing configuration files. Create a `shared` directory for the exchange if it does not already exist.

```bash
source saml-lab/.venv/bin/activate
mkdir -p saml-lab/shared
```

Add routes for the SP metadata endpoint using the toolkit. The toolkit builds the document from settings and can validate it before publication.

```python
from flask import Response
from onelogin.saml2.auth import OneLogin_Saml2_Auth
from onelogin.saml2.settings import OneLogin_Saml2_Settings


def metadata_response(prepare_request, request):
    auth = OneLogin_Saml2_Auth(prepare_request(request))
    saml_settings = auth.get_settings()
    xml = saml_settings.get_sp_metadata()
    errors = saml_settings.validate_metadata(xml)
    if errors:
        raise RuntimeError("Invalid metadata: " + ", ".join(errors))
    return Response(xml, mimetype="application/samlmetadata+xml")
```

Purpose: generate and validate SP metadata before it is published. Prerequisites: a configured Flask SP. Explanation: `get_sp_metadata()` builds the entity descriptor. `validate_metadata()` checks it. Expected output: valid XML with the SP entity ID, ACS endpoint, and signing certificate. Error handling: never publish invalid metadata. Limitations: illustrative and `NOT_TESTED` here.

Generate IdP metadata from the pysaml2 configuration using the functions documented in the project. Confirm the document contains the IdP entity ID, one SingleSignOnService endpoint, a signing KeyDescriptor, and the correct certificate fingerprint.

## Test Identities

Use `lab-user-01` with attributes `cn=Lab User One` and `groups=lab-users`. No real user data appears in metadata or in the exchange log. The certificate subject names use `lab.example.test` only.

## Step-by-Step Procedure

1. Generate SP metadata through the new endpoint and save it as `shared/sp-metadata.xml`.
2. Generate IdP metadata from the pysaml2 configuration and save it as `shared/idp-metadata.xml`.
3. Validate both documents structurally. Confirm each has exactly one `EntityDescriptor` with the expected entity ID.
4. Compare the certificate inside each metadata file with the locally generated certificate fingerprint.
5. Copy `idp-metadata.xml` into the SP's `metadata` directory and configure the SP to use its signing certificate.
6. Copy `sp-metadata.xml` into the IdP's `metadata` directory and register the SP as a relying party.
7. Confirm the time fields `validUntil` and `cacheDuration` are present and sensible for a lab.
8. Start both servers and complete one login with `lab-user-01`.
9. Perform the rollover: generate a new IdP signing key, publish both certificates in IdP metadata, refresh the SP configuration, switch the IdP to the new key, and confirm login still works.
10. Remove the old certificate from metadata and the SP configuration, then repeat the login.

## Commands and Code

Compare the certificate in metadata with the local certificate.

```bash
openssl x509 -in saml-lab/idp/certs/idp-signing.crt \
  -noout -fingerprint -sha256
```

```python
import base64
from defusedxml.ElementTree import parse
from cryptography import x509
from cryptography.hazmat.primitives import hashes

root = parse("shared/idp-metadata.xml").getroot()
ns = {"ds": "http://www.w3.org/2000/09/xmldsig#"}
node = root.find(".//ds:X509Certificate", ns)
if node is None:
    raise SystemExit("No certificate found")
cert = x509.load_der_x509_certificate(base64.b64decode(node.text))
print(cert.fingerprint(hashes.SHA256()).hex().upper())
```

Purpose: verify that the published certificate matches the key that signs responses. Prerequisites: `defusedxml` and `cryptography`. Explanation: the XML element holds a base64 DER certificate. The script decodes and fingerprints it. Expected output format: a hexadecimal fingerprint equal to the OpenSSL fingerprint. Error handling: a parse error means malformed metadata. Security considerations: parse only local lab files. Limitations: illustrative and `NOT_TESTED` here. Testing: modify a copy of the metadata and confirm the fingerprints differ.

During rollover, configure the SP with `x509certMulti` so it trusts both certificates at once.

```json
{
  "idp": {
    "entityId": "https://idp.lab.example.test/metadata",
    "x509certMulti": {
      "signing": [
        "OLD_LAB_CERTIFICATE_BODY",
        "NEW_LAB_CERTIFICATE_BODY"
      ],
      "encryption": []
    }
  }
}
```

Purpose: accept both IdP keys during the overlap window. Prerequisites: two lab certificates. Explanation: when `x509certMulti` is present, the single certificate and fingerprint settings are ignored. Expected output: logins succeed with either signing key. Error handling: remove the old key only after the IdP stops using it. Security considerations: do not leave a retired key trusted indefinitely. Limitations: illustrative settings, `NOT_TESTED` here. Testing: sign with each key in turn and confirm acceptance.

## Expected Results

- Both metadata documents validate with no errors.
- Each entity ID matches the corresponding settings.
- Each certificate fingerprint in metadata matches the local certificate.
- `validUntil` and `cacheDuration` are present.
- A login using `lab-user-01` succeeds after the exchange.
- During rollover, logins succeed whether the IdP signs with the old or new key.
- After removing the old key, a response signed with it is rejected.

## Technical Explanation

Metadata is the agreement between the two entities. It states the names they use for each other, the endpoints they will call, and the keys they will trust. Because SAML certificates are usually self-signed, there is no external authority to establish trust. The metadata exchange is that authority.

A rollover shows why the exchange must be managed as a process. The IdP cannot switch keys instantly, because the SP may still hold the old certificate. The SP cannot remove the old certificate instantly, because in-flight responses may still be signed with it. Publishing both certificates and trusting both during a defined window removes the gap. Once every partner has refreshed, the old key can be retired.

The fingerprint comparison is a safety check, not the trust anchor in production. A fingerprint is a hash, and the python3-saml project recommends configuring the full certificate instead. In the lab, comparing fingerprints confirms that the file was copied correctly.


### Additional background on metadata trust

Metadata answers four questions for each partner: who they are, where their endpoints are, how messages are transported, and which keys they use. A missing answer causes a specific failure. A wrong entity ID causes issuer or audience errors. A wrong endpoint causes destination errors. A wrong binding causes discovery failures. A wrong certificate causes signature failures. Reading the failure and mapping it back to the metadata field is much faster than changing settings at random.

The trust decision is the important part. A TLS certificate on a public web server is validated against a chain of certificate authorities. A SAML signing certificate is usually self-signed and is trusted because it arrived in metadata from a source you already trust. That makes the metadata channel the root of trust. Deliver it over HTTPS, verify the source, compare fingerprints out of band for high-assurance federations, and consider signing the document.

### Extra exercise: detecting a substituted certificate

Make a copy of the IdP metadata and replace the certificate with the SP's public certificate. Import the modified copy into a test SP configuration. Confirm the SP rejects the IdP's real responses, because the key no longer matches. This demonstrates what a metadata substitution attack would look like and why integrity matters more than secrecy for these documents. Restore the correct metadata immediately afterward.

Now sign a metadata document with a separate lab key, configure the consumer to trust that key, and tamper with one endpoint URL. Confirm the consumer rejects the modified document. This is the stronger form of metadata protection. Note that the metadata signing key must be known in advance; a signature made by an unknown key provides no assurance.

Record the outcomes in the report with the detecting control. Do not write private keys into the notes. The exercise belongs in the lab because deliberately breaking trust in production would cause an outage for every user of the federation.

### More on the rollover exercise

The rollover is the most valuable part of this lab because it is the operation most likely to cause a production outage. Work through it slowly and announce each step in the report. When the IdP adds the new certificate to metadata, note that the SP still trusts only the old one and logins continue to work. When the SP adds the new certificate, both are trusted. When the IdP switches to the new key, logins still work because the SP accepts both. Only after every partner has refreshed should the old certificate be removed.

If a login fails at any step, stop and identify which side is out of sync. A signature failure during the overlap usually means the SP has not loaded the new certificate. A failure after the IdP removes the old certificate usually means the SP is still using a cached metadata document. Both are caused by timing, not by broken cryptography. Record the step and the fix.

### Additional verification questions

Ask these questions after the rollover. Does the SP metadata still describe the same endpoints? Does the IdP metadata still contain exactly one signing descriptor for each active key? Is the retired key absent from every configuration? Does a captured response verify with the new certificate? Can a response signed with the retired key still be accepted? The last question should have a negative answer. If it does not, the old trust entry was not fully removed.

Metadata is a living document. The habits learned here, comparing fingerprints, validating before publication, refreshing on a schedule, and coordinating changes, are the same habits needed for every federation rotation. The lab makes the consequences of skipping one visible within minutes.

### Closing reflection

Metadata work is quiet. When it succeeds, nothing unusual appears in the browser; when it fails, every login stops at once. That asymmetry is why it deserves a checklist and a rehearsed procedure. The rollover exercise gave you a safe view of the coordination required between two entities. Carry that habit into every federation change.

Record the final state of the lab in the report: which certificates are active, which were retired, the date of the exchange, and the result of the final login. Do not record private keys. This short record is the evidence that the trust configuration was deliberately changed and tested.

### Final reminder

Exchange metadata deliberately, not casually. Compare fingerprints, validate structure, record the source, and coordinate changes. The rollover exercise in this lab is the safest way to learn a procedure that must eventually be done carefully in production. A federation that masters this small process can add partners and replace keys without surprise outages or unnoticed trust changes.

### Final checklist expansion

At the end of the lab, confirm each of these statements before recording completion. SP metadata describes the SP entity ID and the ACS endpoint exactly. IdP metadata describes the IdP entity ID and the SSO endpoint exactly. Each signing certificate in metadata matches the local key. Each consumer has imported the correct partner document. The federation has survived a simulated rollover. A login with `lab-user-01` succeeds and a response signed with a retired key fails.

If any statement is false, repair it before moving to the inspection lab. The later labs assume a trustworthy federation; debugging metadata and signature errors at the same time is confusing and teaches less. A stable baseline makes every later negative test interpretable.
## Verification

- Open each metadata URL and confirm the content type is `application/samlmetadata+xml`.
- Confirm the SP metadata ACS binding is HTTP-POST and the IdP SSO binding is HTTP-Redirect.
- Confirm the SP settings validator reports no errors after import.
- Confirm the IdP logs show the SP entity ID as a known relying party.
- Complete a login and confirm no signature or audience error.
- During rollover, confirm both certificates appear in IdP metadata and in the SP trust list.
- After retirement, confirm the old certificate no longer validates.

## Troubleshooting

| Symptom | Likely cause | Action |
|---|---|---|
| Metadata validation error | Wrong binding URI or missing endpoint | Correct the named field |
| Fingerprint mismatch | Wrong certificate copied | Re-export from the correct key pair |
| Signature invalid after import | Stale SP settings cache | Restart the SP and refresh metadata |
| Rollover login fails | Only one certificate trusted | Enable `x509certMulti` with both |
| IdP rejects AuthnRequest | SP not registered as relying party | Import SP metadata at the IdP |
| Metadata parse error | Malformed XML or DTD | Regenerate with the library |

## Security Considerations

Treat metadata as a security asset. Do not fetch it from a user-supplied URL. Do not edit it by hand in production. Keep the exchange channel trusted and record the time and source of each update. Never place private keys in metadata; publish only public certificate bytes. Do not shorten `validUntil` to zero to avoid refresh work, because freshness is part of the control.

## Cleanup

Stop both servers. If performing a full lab teardown, remove the hostnames and delete the lab directory including all private keys. If continuing to the inspection lab, keep the federation running and retain only the synthetic identities and lab certificates. Delete temporary metadata copies that contain nothing but public data only after the next lab no longer needs them.

## Review Questions

1. Why is metadata a trust anchor in SAML?
2. What does `validUntil` protect against?
3. Why are two certificates needed during key rollover?
4. Why should a metadata URL be allowlisted?
5. What is the difference between a fingerprint check and full certificate trust?
6. Why must private keys never appear in metadata?

## References

- [OASIS SAML 2.0 Metadata](http://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](http://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [python3-saml toolkit](https://github.com/SAML-Toolkits/python3-saml) — SAML-Toolkits. Accessed 2026-11-27.
- [pysaml2 project](https://github.com/IdentityPython/pysaml2) — IdentityPython. Accessed 2026-11-27.
- [OWASP Server Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OpenSSL documentation](https://docs.openssl.org/) — OpenSSL project. Accessed 2026-11-27.
