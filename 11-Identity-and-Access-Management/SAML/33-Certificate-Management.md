---
title: SAML Certificate Management
module: Identity and Access Management
category: SAML
difficulty: Intermediate
tags:
  - saml
  - x509
  - key-rotation
  - metadata
  - trust-anchor
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# SAML Certificate Management

> [!info]+ Key idea
>
> In SAML, X.509 certificates are the trust anchors that bind an assertion signature to an identity provider. Most federation certificates are self-signed, so trust comes from the metadata exchange, not from a public certificate authority. Good certificate management means knowing which key signs what, distributing it through trusted metadata, and rotating it with an overlap window.

## 1. Introduction: two different uses of certificates

A new learner often assumes that SAML certificates work like the certificate on a web server. That assumption causes real outages. A TLS certificate is validated against a chain of certificate authorities and a hostname. A SAML signing certificate is usually self-signed and is trusted because the federation partner placed it in metadata. There is no public authority in the path.

SAML uses certificates in three distinct roles:

1. Signing. The IdP signs responses or assertions with its private key and publishes the matching certificate. The SP verifies with that certificate. The SP may also sign AuthnRequests and logout messages with its own key.
2. Encryption. The SP publishes a certificate whose public key the IdP uses to encrypt assertions or the NameID. The SP keeps the corresponding private key to decrypt.
3. Metadata signing. A federation operator may sign the metadata document itself so consumers can detect tampering.

These roles should use separate keys. A key used for signing should not be reused for encryption, and a metadata signing key should be independent of the operational signing key. The W3C XML Signature Best Practices note that distinct keys should be used when encrypting and signing.

> [!warning]+ Never place a private key in notes or repositories
>
> Every key in this note is generated locally for a synthetic lab. Store real private keys in a protected key store or hardware module, never in Markdown, source control, or a shared document. See [[34-Secret-Management]] in the IAM Fundamentals folder for secret handling principles.

## 2. Where certificates appear in metadata

SAML metadata is an XML document that describes an entity. Inside `<md:EntityDescriptor>` each `<md:SSODescriptor>` or `<md:RoleDescriptor>` can contain one or more `<md:KeyDescriptor>` elements. The `use` attribute distinguishes signing from encryption.

```xml
<md:EntityDescriptor entityID="https://idp.lab.example.test/metadata"
    xmlns:md="urn:oasis:names:tc:SAML:2.0:metadata"
    validUntil="2027-11-27T00:00:00Z">
  <md:IDPSSODescriptor protocolSupportEnumeration="urn:oasis:names:tc:SAML:2.0:protocol">
    <md:KeyDescriptor use="signing">
      <ds:KeyInfo xmlns:ds="http://www.w3.org/2000/09/xmldsig#">
        <ds:X509Data>
          <ds:X509Certificate>MIIC...</ds:X509Certificate>
        </ds:X509Data>
      </ds:KeyInfo>
    </md:KeyDescriptor>
    <md:KeyDescriptor use="encryption">
      <ds:KeyInfo>
        <ds:X509Data>
          <ds:X509Certificate>MIIC...</ds:X509Certificate>
        </ds:X509Data>
      </ds:KeyInfo>
    </md:KeyDescriptor>
    <md:SingleSignOnService Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect"
        Location="https://idp.lab.example.test/sso" />
  </md:IDPSSODescriptor>
</md:EntityDescriptor>
```

The SP reads the signing certificate from this document and places it in its own configuration. If the metadata is delivered over an untrusted channel, an attacker can substitute a certificate and sign assertions themselves. Metadata integrity is therefore part of certificate trust. Use HTTPS, validate the source, and where possible verify a metadata signature. See [[05-Metadata]] and [[10-Metadata-Exchange]].

## 3. Creating a lab certificate

For a local lab, create a self-signed certificate with a strong key. The following commands use OpenSSL. They generate a 3072-bit RSA key and a certificate valid for 397 days. All names are synthetic.

```bash
# Create a self-signed signing certificate for the lab IdP.
openssl req -x509 -newkey rsa:3072 -sha256 -nodes \
  -keyout idp-signing.key -out idp-signing.crt -days 397 \
  -subj "/C=US/O=Lab/CN=idp.lab.example.test" \
  -addext "keyUsage=digitalSignature" \
  -addext "extendedKeyUsage=1.3.6.1.5.5.7.3.1"

# Create a separate certificate for encryption.
openssl req -x509 -newkey rsa:3072 -sha256 -nodes \
  -keyout idp-encryption.key -out idp-encryption.crt -days 397 \
  -subj "/C=US/O=Lab/CN=idp-encryption.lab.example.test" \
  -addext "keyUsage=keyEncipherment"

# Show the SHA-256 fingerprint to compare with metadata.
openssl x509 -in idp-signing.crt -noout -fingerprint -sha256
```

Purpose: produce lab-only signing and encryption certificates with distinct keys. Prerequisites: OpenSSL 1.1.1 or newer with support for `-addext`. Explanation: `-x509 -newkey rsa:3072` creates a self-signed certificate and a 3072-bit RSA private key. `-sha256` selects SHA-256 for the certificate signature. `-nodes` leaves the private key unencrypted, which is acceptable only in an isolated lab. `keyUsage=digitalSignature` marks the signing key; `keyEncipherment` marks the encryption key. The object identifier `1.3.6.1.5.5.7.3.1` is the TLS web server authentication extended key usage and is not required for SAML; it is shown only because some toolkits expect it. Expected output format: a fingerprint line of colon-separated hexadecimal pairs. Error handling: if `-addext` is unsupported, place the extensions in a configuration file instead. Security considerations: never use these keys outside the lab, and delete them during cleanup. Limitations: illustrative commands, `NOT_TESTED` here. Testing: confirm the two certificates have different fingerprints and that the key usage fields differ.

## 4. Trusting the certificate

The SP must decide which public key to trust. There are three patterns, in increasing order of strength.

### 4.1 Certificate fingerprint

The SP stores a hash of the certificate, for example a SHA-256 fingerprint, and accepts a signature only if the certificate in the message hashes to that value. This is simple but weak as a trust anchor. The python3-saml documentation explicitly warns that a fingerprint is a hash and is open to collision attacks, and recommends registering the full certificate instead. Some toolkits have deprecated fingerprint-based validation. It remains useful in a test environment and for comparing values out of band.

### 4.2 Full certificate in configuration

The SP stores the exact certificate bytes from trusted metadata and uses the public key from that certificate. This removes the hash-collision concern and makes the trust decision explicit. The python3-saml setting `idp.x509cert` holds the certificate without PEM markers. The library also supports `x509certMulti` with lists of signing and encryption certificates for rollover.

### 4.3 Metadata-driven trust

The SP consumes signed or securely delivered metadata and extracts the key descriptors automatically. This scales to many IdPs and supports rollover, because new certificates appear in fresh metadata. The risk is metadata integrity: a consumer that fetches metadata from an arbitrary URL without validating the source is exposed to substitution. The python3-saml documentation notes that its metadata parser does not validate the URL and warns about server-side request forgery when untrusted users can supply the URL. Always validate the URL against an allowlist and fetch over HTTPS.

> [!important]+ Prefer the full certificate
>
> In production, configure the full IdP signing certificate from trusted metadata. Use fingerprints only as a secondary check or in a lab. See [[28-Signature-Validation-Errors]] for errors caused by the wrong key.

## 5. The certificate lifecycle

Certificate management is a process, not a one-time setup. The lifecycle has five stages.

### 5.1 Inventory

Record every certificate in the federation: owner, entity, role (signing, encryption, metadata), fingerprint, expiry date, and where it is configured. An SP cannot rotate what it cannot find. Include the certificate used to verify AuthnRequest signatures if the IdP validates them.

### 5.2 Generation

Generate keys on a trusted host or in a hardware security module. Use a modern key size and SHA-256 or stronger signatures. Keep private keys out of application code. For a hardware module, the private key never leaves the device and the application signs through an interface.

### 5.3 Distribution

Publish the public certificate in metadata and deliver the metadata over a trusted channel. Confirm the fingerprint with the partner through a separate channel where high assurance is needed. Record the time of the exchange.

### 5.4 Rotation

Rotation is the highest-risk operation. Use an overlap window in which both the old and new certificates are accepted. The sequence is:

1. The IdP generates a new key pair and adds the new certificate to its metadata while keeping the old one.
2. The SP consumes the updated metadata and adds the new certificate to its trusted list, keeping the old one.
3. The IdP switches to signing with the new key.
4. After all partners have updated, the IdP removes the old certificate from metadata.
5. The SP removes the old certificate from its trusted list and archives it.

```mermaid
sequenceDiagram
  participant I as IdP
  participant M as Metadata
  participant S as SP

  I->>I: Generate new signing key
  I->>M: Publish old and new certificates
  S->>M: Refresh metadata
  S->>S: Trust both certificates
  I->>I: Switch signing to new key
  I->>S: Response signed with new key
  S->>S: Verify with new certificate
  I->>M: Remove old certificate
  S->>M: Refresh metadata
  S->>S: Remove old certificate
```

The diagram shows why the overlap is required. If the SP removed the old certificate in step 3 before the IdP switched, logins would fail in the gap. If the IdP switched before the SP refreshed metadata, logins would also fail. Coordination is the control.

### 5.5 Revocation and expiry

If a private key is suspected compromised, remove its certificate from metadata immediately, switch to the backup key, and investigate. SAML does not use online certificate status protocol (OCSP) or certificate revocation lists (CRLs) in the way TLS does; removal from trusted metadata is the revocation mechanism. Monitor expiry dates and rotate well before they pass. An expired certificate often still verifies mathematically, so expiry is a policy check the deployment must perform itself.

## 6. Certificate validation errors in practice

| Symptom | Likely cause | Action |
|---|---|---|
| Signature invalid after IdP change | IdP rotated key, SP has old certificate | Refresh metadata, add new certificate |
| Signature invalid everywhere | SP and IdP use different entity configurations | Compare entity IDs and certificates |
| All logins fail at once | Expired certificate or metadata | Check validity dates and refresh |
| Only one SP fails | Audience or certificate misconfiguration at that partner | Check that partner's SP settings |
| Intermittent failures during rollover | Only one of two certificates configured | Enable both certificates temporarily |
| Encryption failures after rotation | SP private key does not match published certificate | Publish matching encryption certificate |

See [[28-Signature-Validation-Errors]] for the broader error triage.

## 7. Security analysis

### 7.1 Assets and trust boundaries

The private signing key is the highest-value asset. Whoever holds it can issue assertions for any user of the IdP. The metadata channel is a trust boundary: an attacker who can modify metadata can replace the signing certificate. The SP configuration is another boundary, because an operator with write access can insert a certificate of their choice.

### 7.2 Threats and mitigations

| Threat | Mechanism | Mitigation |
|---|---|---|
| Metadata substitution | Attacker replaces certificate in metadata | HTTPS, signed metadata, out-of-band fingerprint check |
| Stale trust after rollover | Old certificate remains trusted | Scheduled review and removal after overlap |
| Private key theft | Key stored in code or backup | Hardware module or protected key store, access control |
| Fingerprint collision | Weak trust anchor | Use full certificate |
| SSRF through metadata URL | Untrusted URL supplied by user | Allowlist URLs, validate input |
| Weak key or algorithm | Small RSA key or SHA-1 | Modern key size, reject deprecated algorithms |

### 7.3 Residual risk

A self-signed certificate has no revocation infrastructure. If a key is stolen and used before the partner updates metadata, the attacker can sign valid assertions. Rapid revocation and short assertion lifetimes limit the damage. Monitoring for unexpected signing certificates in incoming messages is a useful compensating control.

## 8. Common mistakes and misconceptions

- Treating a self-signed SAML certificate as invalid because no public authority signed it.
- Using one key for signing, encryption, and metadata signing.
- Rotating the IdP key without an overlap window.
- Keeping a fingerprint as the only trust anchor in production.
- Fetching metadata from a URL supplied by an untrusted user without validation.
- Deleting the old certificate immediately after the IdP announces a new one.
- Assuming certificate expiry is enforced automatically by every toolkit.
- Storing private keys in the same repository as the application settings.

## 9. Relation to other validation topics

- [[11-Signing-and-Encryption-Certificates]] introduces the two certificate roles.
- [[28-Signature-Validation-Errors]] covers errors caused by wrong keys.
- [[27-XML-Signature-Wrapping]] covers attacks that exploit signature structure rather than keys.
- [[36-Weak-Algorithms]] covers algorithm strength.
- [[05-Metadata]] and [[10-Metadata-Exchange]] cover metadata integrity.
- [[39-Metadata-Generation]] covers publishing certificates in metadata.
- [[Metadata-Exchange-Lab]] gives a hands-on exchange exercise.

## 10. Summary

SAML certificates are federation trust anchors, usually self-signed and trusted through metadata. Separate keys for signing, encryption, and metadata signing. Prefer the full certificate over a fingerprint, obtain it through trusted metadata, and validate metadata integrity. Maintain an inventory, monitor expiry, and rotate with a documented overlap window in which both old and new certificates are trusted. Remove retired certificates after the transition and treat a stolen private key as an incident.


## 9. Mapping certificates to real entities

A common operational failure is having a certificate but not knowing which entity or role it belongs to. Build a table with one row per key pair. For each row record the entity ID, the federation environment, the role, the key algorithm and size, the SHA-256 fingerprint, the notBefore and notOnOrAfter dates, the configuration files that reference it, and the owner.

The table should answer four questions instantly. Which certificate does this SP trust for a given IdP? Which private key signs this IdP's responses? Which certificate is published for encryption? Which certificate is retired but still present during a rollover? A federation that cannot answer these questions cannot rotate safely.

Keep the table in an operational record, not in a public note. It contains fingerprints and file paths but no private keys. Update it as part of the change process, not after the fact. Review it quarterly against the running configuration, because configuration drift is inevitable when several people administer a federation.

## 10. Key storage and access control

The private signing key is the most sensitive asset in the IdP. Store it in a protected directory with permissions limited to the service account. For higher assurance, use a hardware security module or a platform key store so the private key never appears as a file. The application then asks the store to sign, and the key cannot be copied by a backup job.

Avoid passing private keys through environment variables in production. Environment variables are visible to child processes and often appear in crash dumps and container inspection output. A mounted secret file with restricted permissions or a secrets manager is preferable. The lab uses a file under the project directory only because isolation makes the risk acceptable.

Separate the signing key from the encryption key. A signing key is used often and may be exposed to more code paths; an encryption key is used for a different operation and should have a different lifetime. Metadata signing should use a third key with a longer lifetime and tighter controls, because metadata is the trust root for the other two.

Back up keys according to the organisation's recovery policy, but remember that a backup of a private key is another copy to protect. Encrypt backups and restrict restoration. A lost signing key is inconvenient; a leaked signing key is an incident that allows an attacker to become any user.

## 11. Handling a suspected key compromise

Treat a stolen signing key as an incident. The immediate steps are to stop signing with the key, publish metadata without it, and update every relying party. If the IdP cannot switch keys immediately, disable the affected federation endpoint. A short outage is better than allowing an attacker to issue assertions.

Next, determine the exposure window. Review signing logs and assertion issuance records for unexpected subjects, audiences, or timestamps. An attacker with the key can mint an assertion for any subject, so focus on assertions that were never requested by a corresponding AuthnRequest. Request correlation at the SP is a useful detection source because a forged assertion may carry a guessed or missing `InResponseTo`.

Then notify relying parties and coordinate a trust refresh. Self-signed SAML certificates have no revocation list; removal from metadata is the revocation mechanism. Partners that cache metadata aggressively may continue trusting the old key until their cache expires. Contact them directly rather than waiting for automatic refresh.

After the incident, review how the key was exposed. Common causes include a key committed to source control, a key in a container image layer, a shared administrative account, or a backup with weak protection. Fix the root cause before generating the replacement key, or the new key will be exposed the same way.

## 12. Testing certificate handling in the lab

1. Generate two lab certificates and confirm their fingerprints differ.
2. Configure the SP with the correct certificate and confirm login succeeds.
3. Replace the SP's certificate with the other lab certificate and confirm signature validation fails.
4. Restore the correct certificate and confirm login succeeds.
5. Set `x509certMulti` with both certificates and confirm responses signed by either key are accepted.
6. Remove the old certificate after a simulated rollover and confirm the old key is rejected.
7. Inspect a captured response's `KeyInfo` and compare the embedded certificate fingerprint with the trusted value.

Record the outcomes without writing private keys to the report. This exercise complements [[33-Certificate-Management]] and feeds the negative tests in [[Signed-Assertion-Validation-Lab]].

## 13. Certificate expiry monitoring

Set alerts before expiry, not after. A certificate with a 397-day lifetime should trigger reminders at ninety, thirty, and seven days. Assign an owner for each reminder. An expired certificate often still verifies mathematically, so a toolkit that does not check validity dates will not fail until a partner refuses the key.

Metadata expiry deserves the same treatment. An expired metadata document must be refreshed, and a stale document may still advertise a retired certificate. Track `validUntil` for every federation document alongside certificate expiry in one calendar. Reviewing both together prevents the common situation where a key is rotated but the metadata that publishes it is stale.


## 14. Key and algorithm interaction

Certificate management and algorithm policy are separate controls that meet at verification time. A 3072-bit RSA key with a SHA-1 signature is still unacceptable, and a SHA-256 signature with a 1024-bit key is weak. Review both together. When a partner reports that a new certificate does not work, capture a response and read both the embedded certificate fingerprint and the declared signature algorithm. The failure may be in either dimension.

Key type also matters for interoperability. RSA-SHA256 is the most widely supported combination in SAML deployments. Elliptic curve signatures are compact and strong, but some older toolkits do not verify them. Before changing key type, confirm that every relying party supports it in a lab. Record the supported set in the inventory alongside the fingerprint. During a transition, publish both certificates in metadata and let partners move at their own pace.

Finally, remember that metadata signatures use their own key. A metadata signing key does not need to rotate on the same schedule as the operational signing key, but it needs stronger storage controls because it authenticates the distribution of the other keys. If the metadata signing key is compromised, an attacker can publish a replacement operational certificate and the whole federation will trust it. Treat that key as the root of the trust chain.

## 15. Practical review checklist

Run this checklist at each federation review:

1. List every signing, encryption, and metadata certificate with owner and expiry.
2. Confirm each certificate's role matches its key usage extension.
3. Confirm the published fingerprint matches the local certificate.
4. Confirm no retired certificate remains trusted past the overlap window.
5. Confirm key sizes and signature algorithms meet policy.
6. Confirm private keys are not present in code, notes, or container images.
7. Confirm a documented rotation procedure exists and has been tested in the lab.
8. Confirm monitoring alerts fire before expiry.

A checklist is useful because certificate work is infrequent. Operators forget details between rotations, and a forgotten detail is what causes an outage. Keeping the review short makes it likely to happen.

## 16. Closing thoughts on trust anchors

A SAML federation has no central certificate authority. Trust is created by the acts of publishing metadata and configuring a partner to rely on it. That makes the process, not the cryptography, the real security boundary. A mathematically perfect signature is meaningless if the SP trusted the wrong certificate. Keep the metadata channel trusted, keep the inventory current, rotate with overlap, and review the table of keys and roles regularly. These habits matter more than any single command.

A final operational point: test the rotation procedure in the lab before performing it in production. Generate a second certificate, publish both, switch the signer, update the consumer, and retire the old key. Time the steps and note every place where an operator could make a mistake. A rehearsed procedure is much less likely to cause an outage during a real rotation, and it reveals configuration that was forgotten in the documentation.
## References

- [OASIS SAML 2.0 Metadata](http://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](http://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [W3C XML Signature Best Practices](https://www.w3.org/TR/xmldsig-bestpractices/) — W3C. 11 April 2013. Accessed 2026-11-27.
- [python3-saml toolkit](https://github.com/SAML-Toolkits/python3-saml) — SAML-Toolkits. Accessed 2026-11-27.
- [OpenSSL documentation](https://docs.openssl.org/) — OpenSSL project. Accessed 2026-11-27.
- [NIST SP 800-57 Part 1, cryptographic key management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) — NIST. Accessed 2026-11-27.
- [OASIS SAML 2.0 Core](http://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
