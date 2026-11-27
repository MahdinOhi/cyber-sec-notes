---
title: Signing and Encryption Certificates
module: Identity and Access Management
category: SAML
difficulty: Intermediate
tags:
  - saml
  - certificates
  - keys
  - metadata
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0 Metadata
  - OASIS SAML 2.0 Security and Privacy Considerations
  - W3C XML Signature
---

# Signing and Encryption Certificates

> [!info]+ Key idea
>
> SAML uses public key certificates published in metadata for two separate purposes: signing statements and encrypting data. The private keys stay with their owners, and the public halves are trusted only when they arrive through a protected channel.

Certificates are the practical form of trust in a SAML deployment. This note explains how signing and encryption keys are used, how they are published in metadata, and how to handle them safely. The cryptographic operations themselves are covered in [[19-XML-Signature]] and [[20-XML-Encryption]].

## 1. Two keys, two jobs

SAML deployments normally keep two key pairs.

| Key pair | Purpose | Public half in metadata | Private half held by |
|---|---|---|---|
| Signing key | Sign assertions, responses, requests, logout messages | `KeyDescriptor use="signing"` | The issuing system |
| Encryption key | Decrypt data encrypted for this system | `KeyDescriptor use="encryption"` | The receiving system |

Keeping the jobs separate has two benefits. First, a signing key can be rotated without breaking decryption of older messages. Second, the damage from a leaked key is limited to its purpose.

A `KeyDescriptor` with no `use` attribute means the key may be used for both. That is legal in the schema but less safe. Prefer explicit values.

## 2. What the certificate contains

An X.509 certificate binds a public key to a subject name and a validity period. In SAML, the most important part is the public key. The subject name is often not used for trust decisions. The entity identifier in metadata is the real identity.

A certificate contains the following fields of interest.

- The subject and issuer distinguished names.
- The validity period with `notBefore` and `notAfter`.
- The public key algorithm and the key value.
- The signature of the issuing certificate authority.
- The serial number and extensions.

SAML software usually extracts the public key from the `X509Certificate` base64 content. Some deployments also validate the certificate chain. Others pin the exact certificate or public key. See [[04-Federation-and-Trust]].

> [!important]+ Pinning versus PKIX
>
> Pinning means trusting an exact key from metadata. PKIX means validating a chain to a trusted certificate authority. Both are used. Pinning is simpler and common in federations. PKIX adds lifecycle controls but requires careful chain and name checks.

## 3. Publishing keys in metadata

Keys appear inside `KeyDescriptor` elements. A typical fragment follows. All values are synthetic.

```xml
<md:KeyDescriptor xmlns:md="urn:oasis:names:tc:SAML:2.0:metadata"
                  xmlns:ds="http://www.w3.org/2000/09/xmldsig#"
                  use="signing">
  <ds:KeyInfo>
    <ds:KeyName>idp-signing-2026</ds:KeyName>
    <ds:X509Data>
      <ds:X509Certificate>SYNTHETIC_SIGNING_CERTIFICATE_B64</ds:X509Certificate>
    </ds:X509Data>
  </ds:KeyInfo>
</md:KeyDescriptor>
<md:KeyDescriptor xmlns:md="urn:oasis:names:tc:SAML:2.0:metadata"
                  xmlns:ds="http://www.w3.org/2000/09/xmldsig#"
                  use="encryption">
  <ds:KeyInfo>
    <ds:X509Data>
      <ds:X509Certificate>SYNTHETIC_ENCRYPTION_CERTIFICATE_B64</ds:X509Certificate>
    </ds:X509Data>
  </ds:KeyInfo>
  <md:EncryptionMethod Algorithm="http://www.w3.org/2001/04/xmlenc#aes128-cbc"/>
</md:KeyDescriptor>
```

This example is illustrative and `NOT_TESTED`. `KeyInfo` is defined by the XML Signature specification and may contain `KeyName`, `KeyValue`, or `X509Data`. `EncryptionMethod` is defined by the SAML metadata schema.

## 4. Signing operations

The IdP signs assertions or responses with its private signing key. The SP verifies with the public key from the IdP's metadata. The SP signs requests when the SP descriptor says `AuthnRequestsSigned="true"`. The IdP verifies with the SP's public key.

A digital signature gives three properties.

1. Integrity — the signed content was not changed.
2. Authenticity — the holder of the private key created the signature.
3. Non-repudiation — with proper key control, the signer cannot easily deny creating it.

A signature does not give confidentiality. Everyone who receives the XML can read it. Encryption is needed for that.

## 5. Encryption operations

When an IdP sends sensitive attributes, it may encrypt the assertion or individual elements. The IdP uses the SP's public encryption key from metadata. The SP decrypts with its private key.

SAML defines `EncryptedAssertion`, `EncryptedID`, and `EncryptedAttribute`. Each holds XML Encryption structures. A common pattern is to generate a random symmetric key, encrypt the data with it, then encrypt the symmetric key with the recipient's public key. The encrypted key travels with the data.

Encryption protects data at rest in the message and in transit through the browser. TLS is still required for the connection itself.

## 6. Certificate lifecycle

A certificate has a lifecycle.

1. Generation. Create a key pair and a certificate or a self-signed certificate.
2. Publication. Add the public certificate to metadata.
3. Use. Sign or encrypt with the private key.
4. Rotation. Add a new key before the old one expires.
5. Retirement. Remove the old key after all caches have refreshed.
6. Revocation. If a key is compromised, remove trust quickly and investigate.

Rotation is the hardest step. The overlap procedure in [[10-Metadata-Exchange]] applies.

## 7. Protecting private keys

Private keys are high-value secrets.

- Store them in a hardware security module or a protected key store where possible.
- Restrict file permissions to the service account.
- Never commit them to source control.
- Never place them in metadata or in a SAML message.
- Back them up securely with access control and auditing.
- Monitor for unexpected use.

> [!warning]+ Metadata holds public material only
>
> If a `KeyInfo` element appears to contain a private key, treat the deployment as compromised. Rotate the key immediately and investigate how the key was exposed.

## 8. Inspecting a certificate from metadata

The following Python snippet extracts the base64 certificate text from metadata. It is illustrative and `NOT_TESTED`.

```python
from xml.etree import ElementTree as ET
import base64
import sys

MD = "{urn:oasis:names:tc:SAML:2.0:metadata}"
DS = "{http://www.w3.org/2000/09/xmldsig#}"

root = ET.parse(sys.argv[1]).getroot()
for descriptor in root.iter():
    if not descriptor.tag.endswith("KeyDescriptor"):
        continue
    use = descriptor.get("use") or "unspecified"
    certs = descriptor.findall(f".//{DS}X509Certificate")
    for cert in certs:
        der = base64.b64decode((cert.text or "").strip())
        print("use:", use, "decoded DER bytes:", len(der))
```

Purpose: to show where certificates live in metadata and confirm that they are base64 encoded.

Prerequisites: Python 3.9 or later and a metadata file.

Installation: none.

Execution: `python list_certs.py metadata.xml`.

Expected output format: one line per certificate with its declared use and DER length.

Error handling: malformed base64 raises `binascii.Error`. Missing certificates produce no output.

Security considerations: the snippet does not validate the certificate or the metadata signature. A length is not proof of a valid certificate.

Limitations: it does not parse X.509 fields. Use a dedicated library for that.

Testing: `NOT_TESTED`.

A related command-line check uses OpenSSL. The following command is illustrative and `NOT_TESTED`.

```bash
openssl x509 -in idp-signing-cert.pem -noout -subject -issuer -dates -fingerprint -sha256
```

Purpose: to display the subject, issuer, validity dates, and SHA-256 fingerprint of a certificate.

Prerequisites: OpenSSL is installed.

Installation: included with most Linux distributions and available for Windows.

Execution: run the command in a shell with a certificate file in PEM format.

Expected output format: labelled lines for subject, issuer, notBefore, notAfter, and the fingerprint.

Error handling: an invalid file produces a parse error. Check the file format before use.

Security considerations: a fingerprint must be compared with a value obtained through a trusted channel.

Limitations: command output varies slightly by OpenSSL version.

Testing: `NOT_TESTED`.

## 9. Algorithm considerations

A key is only as strong as the algorithm used with it. SAML implementations must select safe algorithms for XML Signature and XML Encryption. Weak options such as SHA-1 for signatures should be rejected. Algorithm confusion and wrapping attacks are covered in [[36-Weak-Algorithms]] and [[27-XML-Signature-Wrapping]].

## 10. Relationship to other notes

[[05-Metadata]] shows the full metadata structure. [[10-Metadata-Exchange]] explains distribution. [[19-XML-Signature]] and [[20-XML-Encryption]] explain the cryptography. [[33-Certificate-Management]] covers rotation and failure handling.

## 11. How trust in a certificate is established

A certificate is a data structure. It becomes a trust anchor only through a decision by the receiver. In SAML, that decision is usually expressed by loading a specific certificate from metadata that came through a trusted channel.

The SP does not normally care about the subject name inside the certificate. What matters is the public key and the source of the metadata. A self-signed certificate is perfectly acceptable in a federation, as long as it arrived through a protected channel and its fingerprint was verified. Conversely, a certificate signed by a well-known authority is not acceptable if it arrived in an untrusted file.

This surprises people who expect PKIX to decide everything. SAML deployments often use certificates simply as containers for public keys. The entity identifier in metadata is the real name. The certificate binds the key to that name operationally, through the federation process, not cryptographically through a chain.

Some deployments do run full PKIX validation. They check the chain to a trusted root, the validity dates, and revocation. Even then, they should check that the certificate belongs to the expected entity. A valid certificate for a different entity is not useful.

## 12. Key selection during verification

When a signed message arrives, the verifier must choose a key. The safest process ignores any key embedded in the message and uses only keys from trusted metadata.

If metadata contains several keys, the verifier may use a key name or a key identifier in the message to select among them. This is safe because all candidates are already trusted. If no identifier is present, the verifier tries each trusted key in turn. A signature that verifies with any one of them is accepted.

A verifier must never add a key to its trusted set because the message supplied it. That is the equivalent of letting a stranger hand you a badge and then checking whether the badge is valid. Signature wrapping attacks often rely on this mistake.

For encryption, the sender chooses a key from the recipient's metadata. The `KeyDescriptor` marked for encryption is the right choice. The recipient finds the matching private key locally. If the message names a key that the recipient does not hold, it rejects rather than trying unrelated keys.

## 13. Rotation planning

A rotation plan has a timeline. Before the switch, the new public key is added to metadata while the old key remains. Metadata is published and consumers refresh. After a propagation period long enough for every cache, the signer switches to the new key. The old key stays in metadata for another period. Finally it is removed.

The propagation period should be based on the longest cache duration among consumers, plus a margin for failures. A common mistake is to set the period based on the fastest consumer.

During the overlap, a verifier accepts signatures from either key. This is why multiple `KeyDescriptor` elements are useful. After the overlap, only the new key should verify. If an old signature still arrives, it indicates a replay or a stale consumer.

Encryption rotation is slightly different. The sender must know which key to use. During overlap, the recipient publishes both keys and the sender switches when ready. Decryption support for the old private key must remain until no messages encrypted with it can arrive.

## 14. Protecting private keys in practice

Private key protection is an operational discipline.

Store keys in a hardware security module or a managed key store when possible. If files are used, restrict permissions to the service account and keep them outside the web root. Never include a private key in a repository, a container image layer, or a configuration backup that is widely accessible.

Limit who can export or use the key. Use role-based access control and log every operation. A signing service should expose a "sign this data" interface rather than a "give me the key" interface. That way, applications can sign without ever seeing the private material.

Monitor for unexpected use. A sudden increase in signing operations may indicate a compromised service. A signature created outside the normal window or for an unusual audience deserves investigation.

Rotate keys after any suspected exposure. Do not attempt to determine whether the key was actually copied. The cost of rotation is lower than the cost of a forged assertion.

## 15. Algorithm agility

A key is useful only with an algorithm. SAML deployments should maintain an allowlist of acceptable signature and encryption algorithms. Weak algorithms, such as those based on SHA-1 for signatures, should be rejected.

Algorithm agility means being able to change the allowlist without rewriting the application. Store the policy in configuration. When an algorithm is deprecated, remove it from the allowlist and monitor failures before enforcing the change in production.

An attacker may try to downgrade the algorithm by choosing a weak option in the message. The verifier must ignore that choice and apply its own policy. This is the same rule as for keys.

## 16. Study questions and answers

Question one: why publish separate signing and encryption keys? Answer: because the jobs are different and rotation risks are different. Separating them limits damage from a leak and allows independent rotation.

Question two: does a certificate in the message prove identity? Answer: no. It is a hint. The verifier must use a key from trusted metadata.

Question three: what is the most important field in a certificate for SAML? Answer: the public key. The subject name is descriptive. The entity identifier in metadata is the authoritative name.

Question four: why keep the old key during rotation? Answer: because some consumers have cached the old metadata. Removing it early causes signature failures.

Question five: what should a verifier do with an unknown key name? Answer: ignore it and use only keys from metadata. Never add a message-supplied key to the trust set.

Question six: why should private keys never be in source control? Answer: because anyone with repository access could sign assertions. Rotation is expensive and the exposure may be invisible.

Question seven: what does algorithm agility require? Answer: configuration-driven allowlists and the ability to change them without code changes.

## 17. Field reference for keys in metadata

The following table collects the elements and attributes that matter when reading key information from metadata.

| Element or attribute | Namespace | Meaning |
|---|---|---|
| `KeyDescriptor` | metadata | Declares one public key for a role |
| `use` | metadata | Declares the purpose as signing or encryption |
| `KeyInfo` | XML Signature | Container for key material |
| `KeyName` | XML Signature | A short label for the key |
| `KeyValue` | XML Signature | A key expressed as parameters |
| `X509Data` | XML Signature | Container for certificate data |
| `X509Certificate` | XML Signature | Base64-encoded certificate |
| `EncryptionMethod` | metadata | An algorithm the entity supports for encryption |
| `validUntil` | metadata | Expiry of the enclosing descriptor |

A reviewer should confirm that every role that promises signed messages has at least one signing key. A role that expects encrypted messages should have an encryption key. A key with no `use` value is a legacy pattern that deserves review.

## 18. Common certificate mistakes and their symptoms

| Mistake | Symptom | Fix |
|---|---|---|
| Published certificate does not match the signing key | Signature verification fails everywhere | Republish metadata from the actual signing certificate |
| Old key removed too early | Only some SPs fail | Restore the key until caches refresh |
| Private key published in metadata | Key must be considered compromised | Rotate immediately and review access |
| Same key used for signing and encryption | Rotation risks are coupled | Issue two keys with explicit uses |
| No expiry monitoring | Sudden total login failure | Alert before `validUntil` |
| Key from message trusted | Forged assertions accepted | Use only keys from metadata |

## 19. More study questions

Question eight: what happens if two keys in metadata could verify a signature? Answer: the verifier tries each trusted key. Success with any one of them is sufficient. This supports rotation without a flag day.

Question nine: should a verifier reject a message that carries an unexpected key name? Answer: no, not solely for that reason. The key name is a hint. Use the trusted key set for verification and ignore unknown hints.

Question ten: why is a short validity window not enough without a signature? Answer: because anyone can create XML with a short window. The signature proves who created it. The window limits replay. Both are needed.

Question eleven: what is the safest way to rotate an encryption key? Answer: publish the new key while keeping the old private key available for decryption. Let senders switch when they refresh metadata. Remove the old key after no encrypted messages can arrive.

Question twelve: how does a deployment detect a compromised signing key? Answer: through monitoring. Unexpected signing volume, assertions with unusual audiences, and logins at odd times are signals. There is no protocol field that flags compromise.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `Signing key` | Private key used to create signatures |
| `Encryption key` | Public key used to encrypt for a party |
| `KeyDescriptor use` | Purpose of a published key |
| `X509Certificate` | Base64 certificate in KeyInfo |
| `KeyInfo` | Container of key hints |
| `Fingerprint` | Hash used to identify a certificate |
| `Overlap` | Period when old and new keys are both accepted |
| `Hardware module` | Protected key store |
| `Allowlist` | Approved algorithms |
| `Rotation` | Replacing a key safely |

| Common mistake | Correct approach |
|---|---|
| Using a message-supplied key for verification | Use metadata keys only |
| Rotating without overlap | Publish new key before switching |
| Publishing a private key | Rotate and investigate |
| Reusing one key for two purposes | Separate signing and encryption |

## Additional study questions

Answer each question in your own words before reading the answer.

1. What are the two key purposes?

   Answer: Signing and encryption.

2. Does a certificate from the message prove identity?

   Answer: No. It is only a hint.

3. What is the authoritative name?

   Answer: The entity identifier in metadata.

4. Why is a self-signed certificate acceptable?

   Answer: If it arrived through a trusted channel and was verified.

5. What does PKIX add?

   Answer: Chain, validity, and revocation checks.

6. Why keep old keys during rotation?

   Answer: Some consumers have cached the old metadata.

7. How should private keys be stored?

   Answer: In a protected store with restricted access.

8. What is algorithm agility?

   Answer: Configuration-driven algorithm allowlists.

9. Why reject weak algorithms?

   Answer: They undermine the signature.

10. When should a key be rotated?

   Answer: After any suspected exposure.

11. How can compromise be detected?

   Answer: Through monitoring of signing volume and unusual assertions.

12. What does a KeyDescriptor without use mean?

   Answer: The key may be used for both purposes.

## Advanced topics

### Threat analysis

The main threat is key compromise. A leaked signing key lets an attacker issue assertions that pass every check. A leaked encryption private key exposes attributes. Protect private keys in hardware or restricted stores and monitor use.

Key substitution occurs when a verifier trusts a key from the message. Prevent it by using metadata keys only. Algorithm downgrade occurs when a weak algorithm is accepted. Prevent it with an allowlist.

Rotation errors cause outages. Removing a key before caches refresh breaks logins. Publishing a private key by mistake requires immediate rotation.

Residual risk remains if an IdP is compromised. No key control detects an attacker who legitimately holds the signing key.

### Implementation patterns

Generate separate signing and encryption keys. Publish them with explicit `use` values in metadata. Keep private keys in a protected store and expose only a signing interface to applications.

Rotate with overlap. Add the new public key, wait for propagation, switch, then remove the old key after another interval. Keep old decryption keys until no encrypted messages can arrive.

Maintain an algorithm allowlist in configuration. Remove deprecated algorithms without a code change.

Verify fingerprints during bootstrap through a second channel. Log every key operation.

### Troubleshooting guide

If signatures fail everywhere, compare the certificate in metadata with the certificate used by the signing service. A mismatch is the usual cause.

If only some SPs fail, suspect rotation timing. Some caches still hold the old key.

If decryption fails, confirm the SP holds the private key matching the published encryption certificate.

If a key appears unexpectedly, treat it as an incident. Verify through a second channel before accepting it.

If an algorithm is rejected, check the allowlist. A partner may be using an obsolete method.

### Extended review questions

1. Why separate keys? Answer: To limit damage and rotation risk.
2. What is a fingerprint used for? Answer: Out-of-band verification.
3. Is a self-signed certificate acceptable? Answer: Yes, if verified through a trusted channel.
4. Why keep old keys? Answer: For cached metadata and old encrypted messages.
5. Where should private keys live? Answer: In a protected store.
6. What is algorithm agility? Answer: Configuration-driven allowlists.
7. What happens on suspected exposure? Answer: Rotate immediately.
8. How is compromise detected? Answer: Through monitoring.
9. Is KeyInfo trusted? Answer: No.
10. What does a KeyDescriptor without use mean? Answer: The key may serve both purposes.
11. Why verify metadata signatures? Answer: To protect keys and endpoints.
12. What is PKIX validation? Answer: Chain, validity, and revocation checks.

## References

- [OASIS SAML 2.0 Metadata](https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [W3C XML Signature Syntax and Processing](https://www.w3.org/TR/xmldsig-core/) — W3C. Accessed 2026-11-27.
- [W3C XML Encryption Syntax and Processing](https://www.w3.org/TR/xmlenc-core/) — W3C. Accessed 2026-11-27.
- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
