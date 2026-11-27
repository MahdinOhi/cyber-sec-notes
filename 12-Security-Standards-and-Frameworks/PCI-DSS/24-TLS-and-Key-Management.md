---
title: TLS and Key Management
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Advanced
tags:
  - pci-dss
  - cryptography
  - tls
  - key-management
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI SSC Document Library (PCI DSS v4.0.1)
  - NIST SP 800-57 Part 1 Rev. 5
  - IETF RFC index
---

# TLS and Key Management

> [!info]+ Key idea
>
> PCI DSS requires strong cryptography for cardholder data in transit over open, public networks and protection for stored account data. The security of those controls depends on sound key management: generate, distribute, rotate, and destroy keys without exposing them.

> [!warning]+ Copyright and scope note
>
> This note explains PCI DSS concepts in original words. It does not reproduce the standard text. Consult the official PCI DSS v4.0.1 document and current cryptographic guidance for exact wording and effective dates.

## Introduction

Encryption is the most visible control in payment security. Yet encryption failures rarely come from the cipher itself. They come from weak protocols, misconfigured certificates, reused keys, and keys stored next to the data they protect. This note covers both halves of the problem: Transport Layer Security (TLS) for data in transit, and key management for the keys that make encryption meaningful.

Two PCI DSS requirement themes are in play. The first is protection of stored account data, which includes rendering the primary account number (PAN) unreadable. The second is protection of cardholder data during transmission over open, public networks, which is where TLS applies. Both themes depend on key management. An encrypted database with a key stored in a plain text configuration file is not meaningfully protected.

This note builds from cryptographic basics to operational practice. It stays within the payment security context. Full TLS protocol mechanics live in the networking domain at `01-Networking-Fundamentals/Protocols/TLS.md` and in the cryptography domain. This note does not repeat that depth.

> [!note]+ Standards status
>
> The vault's cryptography material records RFC 9846 (July 2026) as the current Transport Layer Security 1.3 specification, obsoleting RFC 8446. Verify this against the IETF RFC index before relying on it for a production design. PCI DSS guidance recommends strong cryptography and discourages deprecated protocols such as Secure Sockets Layer and early TLS.

## Historical background

Payment systems first protected card data with proprietary protocols. As the internet became the main payment channel, TLS became the default transport protection. Early versions were weak. Secure Sockets Layer version 3 and Transport Layer Security 1.0 and 1.1 accumulated known weaknesses, including BEAST, POODLE, and RC4 issues. PCI DSS responded by prohibiting these protocols for card data protection after defined migration deadlines.

The industry then moved to TLS 1.2 and later TLS 1.3. TLS 1.3 removed many legacy features and simplified the handshake. At the same time, the standard began to treat key management as a discipline of its own. Guidance from the National Institute of Standards and Technology (NIST) describes a key lifecycle with generation, distribution, storage, use, rotation, and destruction. Payment security adopted the same model.

## Core concepts

- Cryptography. The practice of protecting information by transforming it into an unreadable form and reversing that transformation with a key.
- Symmetric encryption. The same secret key encrypts and decrypts. Fast and suited to bulk data.
- Asymmetric encryption. A public key encrypts and a private key decrypts. Used for key exchange and digital signatures.
- Hash function. A one-way function that maps data to a fixed-length digest. A keyed hash uses a secret key and can verify integrity and authenticity.
- PAN. The primary account number printed on the card.
- Tokenization. Replacing a PAN with a surrogate value that has no mathematical relationship to the original.
- Truncation. Removing digits from a PAN so the full value is not present.
- Key management. The policies, processes, and systems that protect cryptographic keys throughout their lifetime.
- Hardware security module (HSM). A dedicated device that generates and protects keys and performs cryptographic operations without exposing keys in memory.
- Certificate authority (CA). An entity that issues digital certificates binding a public key to an identity.

> [!important]+ Encryption at rest is more than a cipher
>
> To render a PAN unreadable, PCI DSS accepts several approaches: strong encryption with managed keys, one-way hashing of the full PAN, truncation, or tokenization. Each approach moves risk somewhere. Encryption concentrates risk in key management. Hashing requires a strong keyed construction to resist brute force. Tokenization concentrates risk in the token service.

## Protecting stored account data

Start by deciding whether a full PAN is needed at all. Most applications need only the last four digits for display and a token for future charges. Removing the full PAN from application databases is the highest-value design choice. It reduces the number of systems that handle sensitive data and simplifies the control set.

When a full PAN must be stored, use strong encryption with a managed key. The encrypted value must be unreadable to anyone who obtains the database file without the key. That requirement rules out storing the key in the same database, in a nearby configuration file, or in source code. It also rules out home-made ciphers and obsolete algorithms.

Keyed hashing is an alternative when the stored value only needs to be compared, not recovered. A keyed hash with a secret pepper (a secret value added to the input) resists brute-force attacks on the limited PAN space. A plain unsalted hash does not. Because a PAN has at most sixteen digits, an attacker can enumerate candidates quickly unless a secret key is included.

Truncation removes all but an approved subset of digits. It is simple and safe for reporting. Tokenization replaces the PAN with a random surrogate. Reverse mapping lives in a tokenization service with strict access control. The tokenization service itself becomes a connected-to component of the CDE.

## TLS for data in transit

TLS protects data moving across a network. Three properties matter: confidentiality, so an observer cannot read the data; integrity, so an attacker cannot modify it unnoticed; and authentication, so the client knows it is talking to the legitimate server.

A secure TLS configuration for payment traffic follows several rules.

- Use a current protocol version. Disable Secure Sockets Layer and Transport Layer Security 1.0 and 1.1. Prefer Transport Layer Security 1.2 with strong cipher suites or Transport Layer Security 1.3.
- Use strong cipher suites. Avoid RC4, DES, 3DES, and export-grade suites. Prefer authenticated encryption modes.
- Validate certificates. Use certificates from a trusted certificate authority, with correct host names and unexpired validity. Do not disable hostname verification.
- Control renegotiation and compression. Disable TLS compression to avoid information leakage.
- Protect private keys. Store server private keys with restricted permissions or in an HSM. Never commit them to source control.
- Monitor the configuration. Scan public endpoints regularly and track certificate expiry.

> [!warning]+ No exception for internal traffic
>
> A common misconception says internal networks are trusted and TLS is unnecessary. PCI DSS requires strong cryptography for cardholder data over open, public networks. Internal networks can still carry sensitive data, and attackers who gain a foothold can sniff internal traffic. Use TLS internally as well, especially across zone boundaries.

## The key lifecycle

A key moves through a defined lifecycle. Each stage has a control objective.

1. Generation. Create keys with a cryptographically secure random generator and adequate length. Record the key identifier, algorithm, purpose, owner, and creation date.
2. Distribution. Move keys through a protected channel. Use a key-wrapping key or a secure protocol. Never send a key by email or chat.
3. Storage. Keep keys in a protected store with access control and audit logging. An HSM or a managed key service is preferred for high-value keys.
4. Use. Restrict which systems and principals may use each key. Separate keys by purpose so a data-encryption key is not reused for signing.
5. Rotation. Replace keys on a defined schedule and after a suspected compromise. Rotation requires re-encrypting data or maintaining a key hierarchy that lets old keys decrypt old records.
6. Revocation. Mark a key unusable before its planned expiry if it may be exposed.
7. Destruction. Delete keys securely when they are no longer needed, and record the destruction. Without a record, an auditor cannot prove the key is gone.

```mermaid
flowchart TD
    A["Generate key"] --> B["Record metadata"]
    B --> C["Distribute through protected channel"]
    C --> D["Store in HSM or key vault"]
    D --> E["Use under access control"]
    E --> F{"Rotation due or compromise suspected"}
    F -->|"Yes"| G["Generate replacement key"]
    G --> H["Re-encrypt or wrap keys"]
    H --> I["Revoke and destroy old key"]
    I --> J["Log destruction"]
    F -->|"No"| E
```

The diagram shows a closed loop. The decision node asks whether rotation is due. If yes, a replacement key is generated, data or wrapped keys are re-encrypted, and the old key is revoked and destroyed with a log entry. The loop returns to normal use. Each arrow corresponds to a control that must produce evidence.

## Separation of duties and dual control

High-value key operations should require more than one person. Dual control means two authorized people must act together. Split knowledge means each person holds only part of a secret. These practices reduce the risk that a single compromised administrator can extract a master key.

Apply separation of duties to certificate management too. The person who requests a certificate should not be the only person who can approve its use. Track every certificate in an inventory with an owner, expiry date, and renewal status. Expired certificates cause outages; untracked certificates cause security gaps.

## Practical configuration and verification

The following OpenSSL commands illustrate certificate inspection in a lab. They are NOT_TESTED and use synthetic host names.

```bash
# Illustrative only, NOT_TESTED.
# Inspect the certificate presented by a lab TLS endpoint.
openssl s_client -connect lab-pay.example.test:443 -servername lab-pay.example.test < /dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates

# Verify a local certificate chain against a synthetic trust store.
openssl verify -CAfile synthetic-ca.pem server-cert.pem
```

Purpose: read certificate identity and validity, and check chain trust. Prerequisites: OpenSSL on a Linux or macOS host. Dependencies: a lab endpoint and a synthetic certificate authority file. Installation: install OpenSSL from the operating system package manager. Execution: run each command in a shell. Expected output: the first command prints subject, issuer, and validity dates; the second prints `OK` for a trusted chain or an error describing the failure. Error handling: a connection failure usually means the host name or port is wrong; a verification failure usually means a missing intermediate certificate. Security considerations: use only lab hosts and synthetic certificates; never disable verification to make an error disappear. Limitations: these commands inspect configuration, not application behaviour. Testing method: create a synthetic certificate authority and server certificate, then confirm a valid chain produces `OK`.

## Algorithm and key strength considerations

Choosing an algorithm is a decision about how much work an attacker must do. Symmetric keys for payment data should be long enough that brute force is impractical. Asymmetric keys used for key exchange or signatures should meet current guidance from NIST and the IETF. Avoid proprietary algorithms and algorithms that have known practical attacks.

Hash functions used for integrity should come from a current family. Older hash functions have collision weaknesses that undermine digital signatures. Key derivation functions used to turn a password into a key should be memory-hard and use a unique salt per record. A fast generic hash is unsuitable for passwords because an attacker can test billions of guesses per second.

> [!important]+ Do not design your own cipher
>
> Custom cryptography fails in subtle ways. Use well-reviewed libraries and standard algorithms. Configuration errors are far more common than mathematical breaks, and standard libraries have been tested against both.

Key strength must match the lifetime of the data. A key protecting a short-lived session token needs less longevity than a key protecting archived transaction records. Plan re-encryption before the chosen key strength becomes inadequate. Record the algorithm and key length in the key inventory so an assessor can see the policy is applied consistently.

## Certificate lifecycle management

A certificate is a public key plus an identity, signed by a certificate authority. Managing certificates is a smaller version of key management, with a strong dependency on time.

1. Request. Generate a key pair and a certificate signing request with the correct subject alternative names.
2. Issue. Obtain a certificate from an approved internal or public certificate authority.
3. Deploy. Install the certificate and chain on the endpoint with restricted private key permissions.
4. Inventory. Record the host name, owner, issuer, serial number, issue date, and expiry date.
5. Monitor. Alert before expiry with enough lead time to renew and deploy.
6. Renew and revoke. Replace the certificate on schedule and revoke the old one if it may be exposed.

Automated certificate management reduces expiry outages. Where automation is not available, a shared calendar with named owners is the minimum. Never disable certificate validation to work around an error. Investigate the cause: an expired certificate, a missing intermediate, a wrong host name, or an untrusted issuer each has a specific fix.

Certificate transparency logs can help detect unauthorized certificates issued for a domain. Monitoring them is a useful defensive practice for public payment endpoints.

## Hardware security modules and managed key services

A hardware security module protects keys with physical and logical controls. Keys are generated inside the device and never exported in plain form. Applications request cryptographic operations through an interface, and the device performs them internally. This design defeats an attacker who steals a database backup or gains file system access, because the key is not present on the host.

Cloud key management services provide a similar model through an application programming interface. Keys live in a managed service with access policies and audit logs. Applications call the service to encrypt or decrypt. The security depends on identity policies, so overbroad roles are the main risk.

An HSM or key service is not a complete answer. It must be configured with correct access control, monitored, and included in rotation planning. Backup and recovery of the key store need their own procedure. Losing all copies of a master key makes encrypted data permanently unreadable. Document a recovery exercise that proves the procedure works, and run it against synthetic data.

## Failure modes and audit limits

- Key stored with data. The most common failure. Encryption provides no protection when the key is readable by the same account that reads the database.
- Reused keys. Using one key across environments means a development leak compromises production.
- Weak randomness. Keys generated from predictable sources are guessable.
- Missing rotation. Keys that never expire increase the value of a single compromise.
- Orphaned keys. Old keys left in a key vault after migration create confusion and may be used by mistake.
- Certificate expiry. Unmonitored certificates cause payment outages.
- Deprecated protocols left enabled for a legacy client. Each exception becomes an attack path.
- Application logs capturing PANs or sensitive authentication data during TLS debugging.

Assessors examine configuration and sample data. They may check that a stored PAN is unreadable, that keys are managed, and that public endpoints do not negotiate deprecated protocols. They cannot prove that a key was never leaked. The control relies on design, access logs, and evidence of process.

## Trade-offs

Stronger key protection adds operational cost. HSMs are expensive and require expertise. Frequent rotation increases the chance of an outage if re-encryption is not designed well. Tokenization outsources risk to a provider and creates a dependency. The right choice depends on data volume, transaction patterns, and the organization's role. A small merchant can outsource most of this problem. A large service provider needs a formal key management program with dedicated ownership.

## Worked example: replacing a stored PAN with a token

A fictional merchant stores full primary account numbers in an orders database to support repeat purchases. The security team wants to remove that data. The team selects a tokenization provider and follows a sequence.

First, they inventory every place the full PAN appears: the orders table, the reporting warehouse, two nightly exports, application logs, and database backups. Each location becomes a work item. Second, they change the checkout flow to send the PAN directly to the tokenization provider and store only the returned token and the last four digits. Third, they backfill existing records by sending each PAN to the provider and replacing it with a token. Fourth, they purge the old values from exports and logs and rotate the credentials used by the export jobs. Fifth, they verify by scanning the database and backups for card-shaped values using synthetic detection tooling.

The tokenization service now holds the mapping and becomes a connected-to component inside scope. The merchant keeps the token and last four digits, which are not account data in the same sense. The assessment scope shrinks because fewer systems hold full PANs. The work still required formal change control, testing with synthetic transactions, and evidence of the purge. The example shows that cryptography decisions are architecture decisions, not isolated configuration changes.

## Common mistakes

- Storing encryption keys in configuration files or source code.
- Using a plain hash of a PAN and calling it strong cryptography.
- Leaving Transport Layer Security 1.0 enabled for a legacy device.
- Reusing production keys in test environments.
- Ignoring certificate expiry until an outage occurs.
- Treating tokenization as if the token service were outside scope.
- Failing to log key destruction.

## Worked example: rotating a key without downtime

A fictional service provider encrypts stored primary account numbers with a data-encryption key wrapped by a master key in a key service. The policy requires rotation. The team plans a rotation that keeps the payment application available.

First, they generate a new master key version in the key service and grant the application role access to both the old and new versions. Second, they re-wrap each data-encryption key under the new master key without changing the encrypted data itself. Third, they verify that a sample of records decrypts correctly with the new wrapper. Fourth, they remove access to the old master key version after a defined observation period. Fifth, they revoke and destroy the old version and record the destruction.

Because the data itself was not re-encrypted, the operation is fast and low risk. The design works only because the key hierarchy separates data keys from master keys. A flat design with one key encrypting every record would require re-encrypting all data and would take far longer. The example shows why key architecture matters as much as key strength.

## Testing cryptographic controls in a lab

Before a design reaches production, verify it with synthetic data. Create a test database containing synthetic primary account numbers from a payment brand's test set. Confirm that an application user cannot read the raw value through the application, through a database query, or through a backup file. Confirm that an authorized service can decrypt for a legitimate purpose and that the action is logged.

Test TLS configuration with a scanner against a lab endpoint. Check the negotiated protocol version and cipher suite. Confirm that deprecated versions are rejected. Check that hostname validation fails for a wrong name. These tests prove configuration, not just intent.

Test key destruction by attempting to use a revoked key. The operation should fail and the failure should be logged. Keep the test procedure and results as evidence. A cryptographic control that has never been tested is an assumption.

## Internal standards and ownership

Write a short cryptographic standard that names the approved algorithms, minimum key lengths, protocol versions, and key sources. Require an exception for any deviation. The standard turns scattered decisions into an auditable rule set and makes review possible.

Assign an owner for the key inventory and a separate owner for the certificate inventory. Define who may request a key, who may approve it, and who may destroy it. Record these roles in the information security policy. An assessor will ask who is accountable; a named role is a better answer than a committee.

## Summary

Strong cryptography protects card data in transit and at rest, but the real work is key management. Remove PANs where possible, use current TLS configurations, protect keys through a full lifecycle, and keep evidence of every operation. Verify configurations in a lab and reconcile claims with certificate inventories and scan results.

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-57 Part 1 Rev. 5, Recommendation for Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST SP 800-52 Rev. 2, Guidelines for TLS Implementations](https://csrc.nist.gov/pubs/sp/800/52/r2/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [IETF RFC index](https://www.rfc-editor.org/rfc-index.html) — Internet Engineering Task Force. Accessed 2026-11-27.
- [OpenSSL documentation](https://docs.openssl.org/) — OpenSSL Project. Accessed 2026-11-27.
- [PCI SSC guidance documents](https://www.pcisecuritystandards.org/documents/) — PCI Security Standards Council. Accessed 2026-11-27.
