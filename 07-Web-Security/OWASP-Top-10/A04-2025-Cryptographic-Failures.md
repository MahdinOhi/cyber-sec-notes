---
title: A04 2025 Cryptographic Failures
aliases:
  - A04 Cryptographic Failures
  - Cryptographic Failures
tags:
  - web-security
  - owasp
  - cryptography
  - data-protection
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# A04:2025 Cryptographic Failures

Cryptographic Failures fell from second place in 2021 to fourth in 2025. It holds 32 Common Weakness Enumerations (CWEs) and appears in about 3.80 percent of tested applications. The category often leads to sensitive data exposure or system compromise. This note explains how cryptography fails in web applications and how to choose and use it correctly. For the underlying algorithms, see `04-Cryptography/`; this note focuses on web-facing use.

> [!info]+ Key idea
>
> Cryptographic failures happen when data or connections are protected incorrectly. The cause is usually a wrong algorithm, a weak key, a missing check, or cleartext storage. The fix is to use vetted libraries and protocols with correct settings, not to invent your own crypto.

## Fundamentals

### What the category covers

Cryptographic Failures covers weaknesses in the protection of data in transit and at rest. It replaced the older symptom-based name Sensitive Data Exposure in 2017. The rename matters. Sensitive data exposure is what you see after a failure. The root cause is usually a cryptographic mistake.

Common examples include:

- Transmitting data over plain HTTP instead of HTTPS.
- Using weak or deprecated algorithms such as MD5 or SHA-1 for security purposes.
- Using outdated cipher suites or old TLS versions.
- Storing passwords with fast general-purpose hashes instead of password hashing functions.
- Hard-coding keys or secrets in source code.
- Using weak random number generators for tokens or nonces.
- Missing certificate validation in server-to-server calls.
- Reusing initialization vectors (IVs) or nonces with a stream cipher.

> [!note]+ Related domain
>
> Algorithm depth, such as how AES or RSA works, belongs in `04-Cryptography/`. This note explains web usage and configuration. Avoid duplicating those explanations here.

### Data classifications

Not all data needs the same protection. Public marketing content needs none. Personal data, credentials, payment data, and health data need strong protection. Regulations such as the General Data Protection Regulation (GDPR) and the Payment Card Industry Data Security Standard (PCI DSS) require specific safeguards. Classify data first, then choose controls. Encrypting everything without a plan often leads to poor key management.

### Data in transit and data at rest

Data in transit is information moving across a network. Transport Layer Security (TLS) protects it. Data at rest is information stored on disk, in a database, or in a backup. Encryption at rest protects it. Both require correct key management. A strong cipher with a leaked key gives no protection.

### Terminology

- Cipher (an algorithm for encrypting or decrypting data).
- Key (secret information that controls a cipher).
- Hash (a one-way function that maps data to a fixed-size digest).
- Salt (random data added to a password before hashing).
- Initialization vector or nonce (a value that makes encryption of repeated data produce different output).
- Certificate (a document that binds a public key to an identity).
- Perfect forward secrecy (a property that keeps past sessions safe if a long-term key is later stolen).

## Technical internals

### TLS versions and current status

Transport Layer Security (TLS) 1.2 and TLS 1.3 are the versions in use. RFC 8446 defined TLS 1.3. RFC 9846, published in July 2026, obsoletes RFC 8446 as the current TLS 1.3 specification. Mention both with that status when precision matters. TLS 1.0 and 1.1 are deprecated and must not be used. SSL versions are obsolete.

TLS 1.3 simplified the handshake and removed weak cipher suites. It mandatorily uses forward-secret key exchange in common configurations. TLS 1.2 remains widely supported but needs careful cipher suite selection. Prefer TLS 1.3 where both sides support it.

> [!important]+ Verified standards fact
>
> RFC 9846 (July 2026) obsoletes RFC 8446 as the current TLS 1.3 specification. When a note or report mentions the TLS 1.3 specification, state that RFC 8446 was the original and RFC 9846 is the current obsoleting document.

### Certificate validation

A client verifies a server certificate by checking that it chains to a trusted certificate authority, that it is valid for the requested hostname, and that it has not expired or been revoked. Skipping any check defeats transport security. Server-to-server code often disables verification during development and never re-enables it. That is a common A04 finding.

Hostname verification matters as much as chain verification. A valid certificate for a different host does not authenticate the intended server. Browsers enforce this strictly. Custom HTTP clients must do the same.

### Password storage

Passwords must be stored with a password hashing function such as Argon2id, bcrypt, scrypt, or PBKDF2. These functions are deliberately slow and use salt. A fast general-purpose hash such as SHA-256 is wrong for passwords because an attacker can test billions of guesses per second. Do not implement password hashing from scratch. Use a vetted library with reviewed parameters.

A pepper is a secret added to all password hashes and kept outside the database. It helps if only the database leaks. Key management for the pepper belongs in a secret manager. Detailed parameter tuning is covered in `04-Cryptography/` and `04-Authentication-Security/` style notes in the Authentication Security folder.

### Symmetric encryption pitfalls

When encrypting data at rest with AES, use an authenticated mode such as AES-GCM or AES-CTR with a separate message authentication code. Never use ECB mode, which reveals patterns. Never reuse a nonce with the same key in GCM or CTR mode; reuse can leak plaintext relationships. Use a library that generates nonces safely and stores them alongside the ciphertext.

The diagram below shows the decision flow for selecting protection.

```mermaid
flowchart TD
  Start["Need to protect data"] --> Transit{"Moving over network"}
  Transit -->|yes| TLS["Use TLS 1.3 with certificate validation"]
  Transit -->|no| Rest{"Stored data"}
  Rest -->|password| KDF["Use Argon2id with a unique salt"]
  Rest -->|other| Enc["Use AES-GCM with a unique nonce"]
  TLS --> Keys["Manage keys in a secret manager"]
  KDF --> Keys
  Enc --> Keys
  Keys --> Audit["Audit configuration and rotate keys"]
```

Read the diagram as a decision tree. Network data goes to TLS. Stored passwords go to a password hashing function. Other stored data goes to authenticated encryption. All paths converge on key management and auditing, because keys are the common dependency.

## Security analysis

### Threat model

The attacker may be a network observer, a database thief, or an insider with storage access. Prerequisites depend on the flaw. Plain HTTP needs only a position on the network path. Weak password hashes need a database leak. Hard-coded keys need source access or a public repository scan.

The attack surface includes transport configuration, certificate handling, storage encryption, secrets management, and random number generation.

### Impact

- Theft of credentials leading to account takeover.
- Exposure of personal, financial, or health data.
- Session hijacking when tokens travel over plain HTTP.
- Impersonation of servers when certificate checks are skipped.
- Long-term compromise when past traffic is recorded and later decrypted because forward secrecy was absent.

### Detection

1. Scan for plain HTTP endpoints and mixed content.
2. Inspect TLS configuration with a local checker such as `openssl s_client`.
3. Review storage code for fast hashes or ECB mode.
4. Search source code for hard-coded keys and secrets.
5. Check that random tokens use a cryptographically secure generator.
6. Verify certificate validation in server-to-server calls.
7. Confirm that cookies carry the Secure attribute.

> [!warning]+ Safety boundary
>
> Inspect only your own lab endpoints. Do not test TLS weaknesses against public sites without written permission.

### Prevention principles

1. Use HTTPS everywhere and redirect HTTP to HTTPS.
2. Prefer TLS 1.3 and disable deprecated versions.
3. Validate certificates and hostnames in every client.
4. Use Argon2id or another vetted password hashing function with unique salts.
5. Use authenticated encryption modes with unique nonces.
6. Generate secrets with a cryptographically secure random source.
7. Store keys in a secret manager and rotate them.
8. Never invent cryptographic algorithms or protocols.

## Practical implementation

### Password hashing with Python

```python
# Vulnerable illustrative password storage for a local lab only.
import hashlib

def store_password_vulnerable(password: str) -> str:
    return hashlib.sha256(password.encode("utf-8")).hexdigest()
```

```python
# Secure alternative using a vetted password hashing library.
from argon2 import PasswordHasher

ph = PasswordHasher()

def store_password_secure(password: str) -> str:
    return ph.hash(password)

def verify_password(stored: str, candidate: str) -> bool:
    try:
        return ph.verify(stored, candidate)
    except Exception:
        return False
```

Explain the code. The vulnerable version uses SHA-256, which is fast and unsalted. An attacker with the database can test guesses very quickly. The secure version uses Argon2id through the `argon2-cffi` library, which handles salting and parameters. The verify function catches verification errors and returns false. Dependencies are Python 3.11 and `argon2-cffi` installed in the lab. Expected output is a long encoded hash string and a boolean verification result. Security implication: the library encodes parameters and salt in the hash string, which makes storage simple. A common error is writing your own salt concatenation or comparing hashes with ordinary string equality in security-critical code; use library verification. Verify by hashing the same password twice and confirming the strings differ but both verify.

### Inspecting TLS configuration

```bash
openssl s_client -connect 127.0.0.1:8443 -tls1_3 </dev/null 2>/dev/null | grep -E "Protocol|Cipher"
```

Purpose: the command opens a TLS 1.3 connection to a local server and prints the negotiated protocol and cipher. `-tls1_3` forces that version. The redirect provides empty input and hides noise. Prerequisites are OpenSSL and a local TLS server on port 8443. Expected output is illustrative lines such as `Protocol : TLSv1.3` and a cipher name. Security implication: confirming the protocol helps detect deprecated versions. A common error is pointing the command at a public host. Verify that no TLS 1.0 or 1.1 handshake succeeds in your lab.

### Secure HTTP client with verification enabled

```python
# Secure server-to-server request with certificate verification on.
import requests

response = requests.get(
    "https://lab.local/api/status",
    timeout=5,
    verify="/path/to/lab/ca-bundle.pem",
)
response.raise_for_status()
print(response.json())
```

Explain the code. The `verify` argument points to a certificate authority bundle for the lab. Removing it or setting `verify=False` disables validation and creates an A04 finding. The timeout prevents a hung request. Dependencies are Python 3.11 and the `requests` library. Expected output is a parsed JSON status object from the local lab service. Security implication: certificate validation protects against man-in-the-middle attacks. A common error is copying `verify=False` from a debugging example into production. Verify by replacing the CA bundle with an unrelated certificate and confirming the request fails.

## Advanced topics

### Key management at scale

Large systems use a hardware security module or a managed key service. Keys are scoped, rotated, and audited. Applications obtain keys at runtime through identity-based access rather than embedding them. Rotation must support both old and new keys during transition. Backup encryption keys need separate protection because a lost key means lost data.

### Forward secrecy and record-now-decrypt-later

Without forward secrecy, an attacker who records encrypted traffic and later steals the long-term key can decrypt past sessions. TLS 1.3 with ephemeral key exchange largely addresses this. TLS 1.2 must be configured with ephemeral Diffie-Hellman suites to gain the property. This matters for data that must stay secret for years.

### Compliance and data protection

Regulations often require encryption of specific data classes and key custody controls. Map each requirement to a concrete technical control. Document cipher suites, key lengths, rotation schedules, and access policies. Evidence helps audits and incident response.

### Relationship to other categories

Cryptographic failures overlap with A02 when TLS is misconfigured, with A07 when session tokens are weak, and with A08 when signed artifacts are not verified. Map to A04 when the root cause is a cryptographic choice or its incorrect use. Algorithm-level depth belongs in `04-Cryptography/`.

## Summary

A04:2025 Cryptographic Failures covers weak algorithms, missing encryption, broken certificate validation, poor password storage, and bad key or nonce handling. The durable fix is to use vetted libraries and current protocols, validate certificates everywhere, hash passwords with Argon2id, encrypt with authenticated modes, and manage keys carefully. Remember that RFC 9846 now obsoletes RFC 8446 for TLS 1.3.


## Review questions with worked answers

Question one. Which edition renamed Sensitive Data Exposure to Cryptographic Failures? The 2017 edition. The 2025 edition keeps the name and holds it at fourth place.

Question two. What is the status of RFC 9846? Published in July 2026, it obsoletes RFC 8446 as the current TLS 1.3 specification. Mention both when precision matters.

Question three. Why is SHA-256 wrong for passwords? It is fast and unsalted by default. An attacker with a database can test billions of guesses. Use Argon2id, bcrypt, scrypt, or PBKDF2.

Question four. What does an initialization vector or nonce do? It makes repeated encryption of the same data produce different output. Reusing one with the same key in a stream mode can leak information.

Question five. Why is certificate validation important in server-to-server calls? Without it, a man in the middle can impersonate the target service. Custom HTTP clients often disable it during development and never re-enable it.

Question six. Is a hash enough to prove a file was not changed? No. An attacker who can replace the file can also replace the hash. Use a signature or a keyed message authentication code.

## Extended scenario: a TLS configuration audit

A local service terminates TLS. Inspect the negotiated protocol with a local OpenSSL command. Confirm that TLS 1.3 is preferred and that deprecated versions are disabled. Check the certificate chain and hostname. Review the cipher suites for TLS 1.2 if it must remain enabled. Confirm that HSTS is present on HTTPS responses where appropriate.

Document the result with the RFC status. Write that RFC 8446 originally defined TLS 1.3 and RFC 9846 now obsoletes it. This precision matters in a report that cites standards.

```bash
openssl s_client -connect 127.0.0.1:8443 -tls1_3 </dev/null 2>/dev/null |
  grep -E "Protocol|Cipher|Verify return code"
```

Purpose: the command shows the negotiated protocol and cipher from a local server. Prerequisites are OpenSSL and a lab TLS listener. Expected output is illustrative lines naming TLSv1.3 and a cipher. Security implication: verifying the handshake confirms configuration. A common error is testing a public host without permission. Verify that a TLS 1.0 handshake fails in the lab.

## Extended scenario: password storage migration

A legacy database stores fast unsalted hashes. The team plans a migration. On the next successful login, verify the legacy hash and immediately replace it with an Argon2id hash. Track migration progress. Force a reset for accounts that never log in after a deadline. Never store the plaintext during migration.

Choose parameters from a vetted library and review them against current guidance. Do not invent a scheme. A pepper kept outside the database adds protection when only the database leaks, but it requires key management.

## Extended scenario: signed configuration

A service loads configuration from a remote endpoint at startup. An attacker who can replace the response could change security settings. Sign the configuration and verify the signature with a pinned public key before applying it. This is an integrity control that also prevents accidental corruption. Treat the key as a secret and rotate it on a schedule.

## Extended scenario: mapping the finding

A plain HTTP login form maps to A04:2025 Cryptographic Failures because credentials cross the network unprotected. A weak password hash also maps to A04. A verbose error that reveals a key maps to A02 when it is a configuration issue. Choose the category from the root cause. Algorithm-level depth belongs in the cryptography domain; this note covers web usage and configuration.

## Final notes

Use current protocols, validate certificates everywhere, hash passwords with vetted functions, encrypt with authenticated modes, generate random values with a secure source, and manage keys carefully. Never implement cryptography from scratch.


## Closing review points

Cryptographic failures are usually configuration or library choices, not new algorithms. Use TLS 1.3 with validated certificates, Argon2id for passwords, authenticated encryption modes with unique nonces, a secure random source for tokens, and a managed key store. State standards precisely: RFC 8446 originally defined TLS 1.3 and RFC 9846 now obsoletes it.

When writing a finding, name the exact weakness. A plain HTTP endpoint, a fast password hash, a skipped certificate check, and a reused nonce are four different problems with different fixes. Avoid the vague phrase weak crypto. The report should tell the developer which control to change and how to verify it.


## Final verification note

The durable rule is simple: use vetted libraries and protocols with correct settings. Plain HTTP, fast password hashes, skipped certificate checks, and reused nonces are four distinct failures with four distinct fixes. Name the exact one in a report. Do not write weak crypto as a finding.

State standards precisely. RFC 8446 originally defined TLS 1.3. RFC 9846, published in July 2026, obsoletes it as the current specification. Record the access date for both RFCs and for the OWASP category page. Algorithm-level depth belongs in the cryptography domain; this note covers web usage and configuration.


## Final note on standards precision

Cryptographic failures often come from a wrong choice rather than a broken algorithm. Use TLS with a validated certificate, a vetted password hashing function, an authenticated encryption mode with a unique nonce, and a secure random source. Manage keys outside source code and rotate them. Never implement a cryptographic primitive from scratch.

Standards precision matters in a technical vault. RFC 8446 originally defined TLS 1.3. RFC 9846, published in July 2026, obsoletes RFC 8446 as the current specification. State both with that status when the topic requires it. Record the access date for each RFC. Cite the OWASP 2025 category page for A04 Cryptographic Failures, which fell two places from A02:2021. Do not use the older 2017 symptom name Sensitive Data Exposure as a current category.

## References

- [OWASP Top 10:2025 A04 Cryptographic Failures](https://owasp.org/Top10/2025/A04_2025-Cryptographic_Failures/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Top 10:2025 Introduction](https://owasp.org/Top10/2025/0x00_2025-Introduction/) — OWASP. 2025. Accessed 2026-11-26.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF. 2018. Accessed 2026-11-26.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF. 2026. Accessed 2026-11-26.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Transport Layer Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Argon2 reference implementation and argon2-cffi](https://pypi.org/project/argon2-cffi/) — Python Packaging Authority. Accessed 2026-11-26.
- [CWE-327: Use of a Broken or Risky Cryptographic Algorithm](https://cwe.mitre.org/data/definitions/327.html) — MITRE. Accessed 2026-11-26.
