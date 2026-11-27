---
title: Secret Provisioning and Storage for OTP
module: Identity and Access Management
category: OTP Internals
difficulty: Advanced
tags:
  - mfa
  - secrets
  - provisioning
  - encryption
  - key-management
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Secret Provisioning and Storage for OTP

> [!info]+ Key idea
>
> An OTP shared key must cross from the verifier to the authenticator once and then remain secret forever on both sides. Provision it over an authenticated protected channel, store it encrypted under a managed key, and restrict decryption to the verification service.

## Introduction

The security of TOTP and HOTP rests on a symmetric key shared by the authenticator and the verifier. Unlike a password, this key cannot be stored as a one-way hash, because the verifier must recompute codes. It is a long-lived secret with two copies.

That creates two hard problems. Provisioning must deliver the key to the right device without exposing it. Storage must protect the server copy against database theft, backups, insiders, and misconfiguration.

NIST SP 800-63B requires approved cryptography for key establishment when binding an OTP authenticator. It requires verifiers to strongly protect symmetric keys against unauthorized disclosure with access controls that limit access to only the components that require them. It also requires approved encryption and an authenticated protected channel when collecting an OTP.

This note covers provisioning formats, key generation, encryption at rest, key hierarchy, rotation, backups, access control, and logging. [[14-HMAC-and-Shared-Secrets]] explains why the key matters, and [[25-TOTP-Enrollment-Flow]] shows the enrollment workflow.

> [!warning]+ Never store plaintext secrets
>
> Do not store OTP keys or recovery codes in plaintext in a database, cache, log, configuration file, or backup. This rule applies to development and test environments too, using synthetic data.

## Provisioning Methods

Several methods transfer the key to the authenticator.

A QR code containing an `otpauth://` URI is the most common. The URI includes the secret in Base32, the account label, the issuer, and optional parameters. The authenticator application scans the image and stores the key. The image itself is a secret for the moment it is displayed.

Manual entry is the fallback. The verifier shows the Base32 string in groups of four characters. Users with poor cameras or no scanner can type it. Manual entry is error prone, so the enrollment flow must verify a code before activating the credential.

A hardware token may be provisioned through a secure programming device. The seed load happens in a controlled environment and the programming file is sensitive material.

Push-based provisioning sends the key through an authenticated channel to a managed app. The app stores it in the platform keystore.

A sync fabric may copy a credential to several devices. NIST Appendix B requires such keys to be encrypted in the sync fabric, protected by multi-factor authentication for access, and visible to the user in an interface that does not expose the key itself.

```mermaid
flowchart TD
  E["Enrollment begins in authenticated session"] --> G["Approved random source generates key"]
  G --> Q["QR code or Base32 string displayed once"]
  Q --> A["Authenticator stores key locally"]
  A --> P["User submits a code to prove possession"]
  P --> C["Verifier stores encrypted key"]
  C --> N["Binding logged and subscriber notified"]
  G --> K["Master key from managed key service"]
  K --> C
```

The diagram separates the display path from the storage path. Both handle the same secret, so both need protection.

## The Provisioning URI

The Key URI Format used by Google Authenticator and compatible applications has the following shape for TOTP:

`otpauth://totp/Issuer:label?secret=BASE32&issuer=Issuer&algorithm=SHA1&digits=6&period=30`

For HOTP the scheme is `otpauth://hotp/` and a `counter` parameter replaces `period`. The issuer and label help users distinguish credentials. Percent encoding is required for characters that are not allowed in a URI component.

The secret parameter is the raw key in Base32. It is not encrypted. A screenshot of the QR code is equivalent to a screenshot of a password. Tell users not to save it.

## Key Generation Requirements

Generate the key with an approved random bit generator. In Python, use `secrets` or a library such as `pyotp` that draws from the operating system random source. Never derive a key from a password, username, email address, timestamp, or device serial number.

NIST SP 800-131A Rev.2 sets a minimum security strength of 112 bits at publication. Use at least 160 bits, which is 32 Base32 characters. This gives margin and matches common authenticator applications.

Each credential gets a unique key. Reuse across users or services breaks independence and turns one compromise into many.

Test keys in an isolated lab with synthetic identities. Never copy production keys into a development environment.

## Encryption at Rest

Use authenticated encryption. AES-GCM and Fernet are good choices. Authenticated encryption provides confidentiality and detects tampering, so an attacker who modifies ciphertext cannot produce a valid decryption.

The master encryption key should live in a managed key service or hardware security module. It should never appear in a configuration file, environment variable committed to source control, or container image. Applications obtain it at runtime through an authenticated workload identity.

Use a key hierarchy. A master key protects per-record data keys, or the master key directly encrypts each record with a unique nonce. Include a key identifier with each record so rotation can proceed gradually.

Restrict decryption to the verification service identity. Developers and administrators should not be able to decrypt production keys as part of routine work. Log decryption events with the service identity and purpose, but never log the key.

## Implementation Pattern

The following illustrative Django example is `NOT_TESTED`. It defines an encrypted field pattern and an enrollment helper using `cryptography` and `pyotp`.

```python
import os
from cryptography.fernet import Fernet
import pyotp

master_key = os.environ["MFA_KEY"]  # From a managed secret store in production
cipher = Fernet(master_key.encode("ascii"))

def encrypt_secret(secret_b32: str) -> bytes:
    return cipher.encrypt(secret_b32.encode("ascii"))

def decrypt_secret(blob: bytes) -> str:
    return cipher.decrypt(blob).decode("ascii")

def new_credential(user_id: str) -> tuple[bytes, str]:
    secret = pyotp.random_base32(length=32)
    encrypted = encrypt_secret(secret)
    uri = pyotp.TOTP(secret).provisioning_uri(
        name=user_id, issuer_name="Lab IAM"
    )
    return encrypted, uri
```

Purpose: create a credential whose stored form is ciphertext and whose provisioning form is a URI.

Prerequisites: Python 3.11 or newer, `cryptography`, `pyotp`. Installation: `python3 -m pip install cryptography pyotp`.

Explanation: `random_base32(length=32)` produces 160 bits. `Fernet.encrypt` adds a timestamp and authentication tag. `provisioning_uri` builds the URI. Expected output is ciphertext bytes and a URI string.

Error handling: fail closed at startup if the key is missing. Treat an `InvalidToken` exception as a tampering alert. Security considerations: the plaintext exists briefly in memory; restrict the number of processes that can decrypt. Limitations: this snippet omits the key identifier, database model, and access controls. Testing should assert that the stored blob contains no plaintext, that a tampered blob fails, and that two credentials have different secrets.

## Key Rotation

Rotate the master encryption key on a schedule and after a suspected compromise. Because credentials are long-lived, rotation requires re-encryption of stored records.

Add a key identifier to each record. During rotation, the service decrypts with the old key and re-encrypts with the new one. New records use the new key. Once all records carry the new identifier, retire the old key according to policy.

Never rotate the OTP credential secret without user involvement. Changing the key means the authenticator application must receive the new secret, which is a new enrollment. Distinguish master key rotation from credential re-enrollment in operational procedures.

## Backups and Recovery

Backups of the credential store contain encrypted keys. They need the same protection as production data. A backup restored into a test environment must not inherit a weaker key or broader access.

Include the key service in disaster recovery planning. If the master key is lost, every credential becomes unusable. Store escrow material under strict separation of duties and test restoration in a lab.

Access to backups should require the same service identity controls as production. A backup that can be read by any administrator defeats the access control on the live database.

## Access Control and Auditing

Grant decryption permission only to the verification service. Enrollment needs encryption permission, not necessarily decryption. Recovery services may need temporary access under a separate identity.

Log key generation, binding, decryption for verification, rotation, and revocation. Log the credential identifier and service identity, not the secret. Monitor unusual decryption volumes, which may indicate bulk exfiltration.

NIST requires verifiers to use access controls that limit key access to components that require it. Document the components and review the list periodically.

## Threat Analysis

Database theft exposes ciphertext. The master key is the second factor, so protect it separately.

Insider misuse is reduced by least privilege and logging.

Provisioning leakage occurs through screenshots, logs, or support tools. Treat the URI as a secret and redact it.

Sync fabric compromise is possible for synced credentials. NIST requires encrypted storage and multi-factor access to the fabric. See [[23-Passkeys]] in the Authentication domain.

Endpoint compromise on the user's device can read the key from memory. Hardware-bound authenticators reduce this risk.

## Comparison of Storage Approaches

| Approach | Server holds | Breach impact | Rotation |
|---|---|---|---|
| Plaintext key | Key | Full compromise | Trivial but unsafe |
| Password hash of key | Nothing usable | Cannot verify | Not possible |
| Encrypted key | Ciphertext plus managed key | Low if key is separate | Re-encrypt |
| Public key only | Public key | Cannot sign | New credential |

The last row applies to WebAuthn and certificates, which avoid shared secrets entirely. [[05-Phishing-Resistance]] explains the advantage.

## Common Mistakes

Storing a key in plaintext is the most serious mistake.

Using a password hash for a key makes verification impossible.

Keeping the encryption key in the same database as the ciphertext removes the protection.

Copying production secrets into development environments exposes them to weaker controls.

Displaying the provisioning URI after enrollment gives attackers a second chance to read it.

Omitting a key identifier makes rotation difficult.

## Provisioning URI Details

The `otpauth://` URI is a convention rather than an IETF standard, but it is widely supported. The authority section names the algorithm, such as `totp` or `hotp`. The path contains the issuer and label, usually separated by a colon. The query string carries `secret`, `issuer`, `algorithm`, `digits`, and either `period` or `counter`.

Labels must be percent encoded. A label with a colon can confuse parsers, so use a clear convention such as `Issuer:account`. The issuer parameter should match the leading part of the label so applications group credentials correctly.

The secret parameter is Base32 without padding in most implementations. Decode consistently. A mismatch in padding usually does not change the decoded bytes, but a mismatch in alphabet does.

Because the URI contains the secret, treat it as a credential. Do not place it in a URL that a browser will log, in an analytics event, or in a support ticket.

## STRIDE Threat Analysis

Spoofing threats include binding a key to the wrong account. Require an authenticated session and verify a code before activation.

Tampering threats include modified ciphertext or parameters. Authenticated encryption protects the key; integrity controls protect parameters.

Repudiation threats arise if binding is not logged. Record the event with time and service identity.

Information disclosure threats include plaintext in logs, screenshots, and backups. Restrict display and encrypt storage.

Denial of service threats include loss of the master key. Maintain tested escrow and recovery.

Elevation of privilege threats include broad decryption roles. Limit access to the verification service.

## Worked Scenarios with Synthetic Identities

Scenario one: `ada.lovelace@example.test` enrolls TOTP. The verifier generates 160 bits, displays a URI once, stores ciphertext, and proves possession with a code. A later database breach yields ciphertext only.

Scenario two: An operator copies the credential table into a development database and uses a test key. The test key is stored in a source file. The plaintext is still protected in production, but the process creates a habit that will eventually expose real keys. Synthetic keys must be generated fresh in development.

Scenario three: The master key is rotated. Each record carries a key identifier. The service decrypts old records, re-encrypts them, and updates the identifier. New enrollments use the new key immediately. No user re-enrollment is required.

## Secret Management Service Design

A dedicated key service separates key custody from application data. The service exposes two operations: encrypt with a key identifier and decrypt with a key identifier. It authenticates callers through workload identity and authorises each operation. It logs access without logging plaintext.

This design limits the blast radius of an application compromise. An attacker who reads the database cannot decrypt without calling the service, and the service can refuse unusual volumes.

The service should support rotation, versioning, and audited escrow access. It should be available in the same regions as the application, with a documented failure mode. Verification must fail closed if decryption is unavailable.

## Testing and Validation Checklist

A lab plan should assert the following. Generated keys have at least 112 bits of entropy. Stored records contain no plaintext. A tampered ciphertext fails decryption. A missing key fails closed. Each record carries a key identifier. Rotation re-encrypts records without user re-enrollment. Two credentials have different keys. No secret appears in logs or error messages. Enrollment requires an authenticated session and a proof code.

## Common Misconceptions

Some teams think encryption at rest is optional because the database is inside a private network. Insider access, backups, and application vulnerabilities make it necessary.

Others assume Base32 hides a key. It only changes representation.

Some assume the same master key can be used for passwords and OTP keys. Password hashes cannot be decrypted, and mixing key purposes complicates rotation.

Finally, some treat provisioning as complete once the QR code is shown. The proof step is what confirms that the right device received the key.

## Advanced Provisioning Channels

Provisioning is the moment when a secret has two copies and a human is involved. That makes it the highest-risk part of the credential lifecycle. Use an authenticated protected channel and display the secret only once.

A QR code is convenient but creates a visible secret. A user in a public place may expose it to a camera. Provide a manual entry option and advise users to enroll in a private setting. Do not send the URI by email, because mailboxes are durable stores that users rarely purge.

Hardware token provisioning is different. The seed is loaded in a controlled environment, often with a programming device. The seed file is equivalent to all tokens it contains. Generate it inside a hardware security module where practical, restrict export, and delete it after loading.

Sync fabrics introduce a third copy. NIST Appendix B requires encrypted storage, access protected by multi-factor authentication, and a user interface that shows where keys are stored without exposing the keys themselves. Syncable keys cannot be used at AAL3 because they are exportable.

### Key Service Design

A dedicated key service separates key custody from application data. It exposes encrypt and decrypt operations authenticated by workload identity. It logs each call with the caller, purpose, and record identifier, but never with plaintext.

This design limits the impact of an application compromise. An attacker who reads the credential table gets ciphertext. To decrypt, the attacker must call the key service, which can detect unusual volume and refuse. The key service should support rotation, versioning, and tested escrow recovery.

Availability is a concern. Verification calls the decrypt operation on every login. If the key service is unavailable, verification fails closed. Deploy the service in the same regions as the application and monitor latency.

### Rotation Procedure

Rotate the master key on a schedule and after a suspected compromise. Add a key version to each credential record. During rotation, the service decrypts with the old version and re-encrypts with the new one. New enrollments use the new version immediately.

Once all records carry the new version, retire the old key according to policy. Keep it available for backups restored from before the rotation. Document the retention period for retired keys.

Do not rotate the credential secret itself without user involvement. Changing the OTP key requires re-enrollment. Distinguish master key rotation from credential re-enrollment in procedures and user communications.

### Backup and Disaster Recovery

Backups contain encrypted keys. They need the same access controls as production data. A backup restored into a test environment must not use a weaker key or a broader role.

Include the key service in disaster recovery tests. If the master key is lost, every credential becomes unusable. Escrow material should require separation of duties and be tested periodically.

Retention rules apply to backups as well. An old backup may contain a key version that was retired. Keep the corresponding decryption key until the backup expires.

### STRIDE Analysis

Spoofing threats include binding a key to the wrong account. Require an authenticated session and a proof code before activation.

Tampering threats include modified ciphertext and altered parameters. Authenticated encryption detects modification of the key; integrity controls protect parameters.

Repudiation threats arise if binding is not logged. Record the credential identifier, time, and actor.

Information disclosure threats include URIs in logs, screenshots, and support tickets. Treat the URI as a secret.

Denial of service threats include key service outage. Monitor and fail closed.

Elevation of privilege threats include broad decryption roles. Limit access to the verification service.

### Worked Scenarios with Synthetic Identities

Scenario one: `ada.lovelace@example.test` enrolls a TOTP credential. The key service encrypts the key and returns a versioned token. A database breach yields tokens only.

Scenario two: An operator copies production tokens into a development database that uses a key stored in source control. The habit creates a future exposure even though this particular copy is synthetic. Generate fresh synthetic keys in development.

Scenario three: The master key is rotated. Older records are re-encrypted gradually. A backup from before the rotation is restored and still decrypts because the retired key remains in escrow.

### Testing Checklist

A lab plan should assert the following. Generated keys have at least 112 bits of entropy. Stored records contain no plaintext. A tampered token fails decryption. A missing key fails closed. Each record carries a key version. Rotation does not require user re-enrollment. Two credentials have different keys. No secret appears in logs. Provisioning requires an authenticated session and a proof code.

## Additional Provisioning and Storage Notes

The key hierarchy is the foundation of safe storage. A master key in a managed service protects per-record keys or encrypts each record directly with a unique nonce. A key identifier travels with every record so rotation can proceed gradually. Decryption permission belongs to the verification service identity, not to administrators or developers.

A dedicated key service improves separation. It exposes encrypt and decrypt operations, authenticates callers through workload identity, and logs access without plaintext. An attacker who reads the credential database gets ciphertext and must call the service to use it. Unusual call volumes can be detected and refused.

Provisioning is a moment of exposure. The URI or manual string contains the key in a form that any application can read. Use HTTPS, show it once, and do not persist it. Hardware token seeds require a controlled loading process; treat the seed file as equivalent to all tokens it contains. Sync fabrics create a third copy and must meet the NIST Appendix B requirements.

Rotation of the master key requires re-encryption, not user re-enrollment. Rotation of the credential key requires re-enrollment because the authenticator must receive the new secret. Distinguish these in procedures and user communications. Keep retired master keys available until backups that use them expire.

Auditing should cover key generation, binding, decryption for verification, rotation, and revocation. Log the credential identifier and service identity without the key. Monitor for unusual decryption volumes. NIST requires access controls that limit key access to components that need it; logging verifies that those controls hold.

Testing should assert at least eight properties. Generated keys have sufficient entropy. Stored records contain no plaintext. A tampered ciphertext fails. A missing key fails closed. Each record carries a key version. Rotation does not require user action. Two credentials have different keys. No secret appears in logs. These checks cover the main failure modes.

## Summary

Provision OTP keys once over an authenticated protected channel, usually as a QR code or manual Base32 string. Generate at least 112 bits with an approved random source. Store the key encrypted under a managed master key with a key identifier, restrict decryption to the verification service, and log access without secrets. Rotate the master key by re-encryption, not by changing user credentials. Continue with [[25-TOTP-Enrollment-Flow]], [[26-QR-Code-Generation]], and [[28-Recovery-Codes]].

## References

- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [NIST SP 800-131A Revision 2, Transitioning the Use of Cryptographic Algorithms and Key Lengths](https://csrc.nist.gov/pubs/sp/800/131/a/r2/final) — NIST. Accessed 2026-11-27.
- [NIST Special Publication 800-57 Part 1 Rev.5, Recommendation for Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) — NIST. Accessed 2026-11-27.
- [RFC 4648: The Base16, Base32, and Base64 Data Encodings](https://www.rfc-editor.org/rfc/rfc4648) — IETF. Accessed 2026-11-27.
- [cryptography documentation: Fernet](https://cryptography.io/en/latest/fernet/) — cryptography contributors. Accessed 2026-11-27.
- [Key URI Format for Google Authenticator](https://github.com/google/google-authenticator/wiki/Key-Uri-Format) — Google. Accessed 2026-11-27.
- [pyotp documentation](https://pyauth.github.io/pyotp/) — PyOTP contributors. Accessed 2026-11-27.
