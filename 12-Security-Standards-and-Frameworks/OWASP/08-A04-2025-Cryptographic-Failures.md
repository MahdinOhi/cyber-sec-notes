---
title: A04 2025 Cryptographic Failures
module: Security Standards and Frameworks
category: OWASP
difficulty: Advanced
tags:
  - owasp
  - top-10
  - cryptography
  - tls
  - passwords
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/Top10/2025/A04_2025-Cryptographic_Failures/
  - https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
  - https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html
---

# A04:2025 Cryptographic Failures

> [!info]+ Key idea
>
> Cryptographic failures are missing or weak protection of data in transit and at rest. The category covers broken algorithms, poor key management, weak randomness, and absent TLS. It often leads to sensitive data exposure or system compromise.

## Position and Data

A04 fell from second in 2021 to fourth in 2025. OWASP maps 32 Common Weakness Enumerations (CWEs) to it. The average incidence rate is 3.80% and the maximum is 13.77%. The data includes more than 1.6 million occurrences and about 2,185 related common vulnerabilities and exposures (CVEs). The average weighted exploit score is 7.23 and the average impact score is 3.90.

Three of the most common CWEs involve weak pseudo-random number generation. They are CWE-327 Use of a Broken or Risky Cryptographic Algorithm, CWE-331 Insufficient Entropy, CWE-1241 Use of Predictable Algorithm in Random Number Generator, and CWE-338 Use of Cryptographically Weak Pseudo-Random Number Generator.

## Definition and Terminology

Cryptography protects confidentiality and integrity. A04 covers failures in that protection. The category is about root causes, not the symptom of exposed data.

Several terms are essential.

- Encryption transforms data into an unreadable form using a key. Decryption reverses it.
- A hash function maps data to a fixed-size value. A cryptographic hash is one-way and resistant to collisions.
- A salt is random data added to a password before hashing so identical passwords produce different hashes.
- A work factor, or cost factor, makes password hashing deliberately slow.
- A nonce or initialization vector (IV) is a value used once with a key so repeated messages differ.
- Authenticated encryption provides both confidentiality and integrity in one operation.
- Transport Layer Security (TLS) encrypts data in transit. HTTPS is HTTP over TLS.

The category also covers key management. A key is a secret value that controls a cryptographic operation. Default keys, hard-coded keys, reused keys, and keys without rotation are all failures.

## Why the Category Fell

A04 fell two places, but the risk did not disappear. OWASP attributes the change partly to better tooling and wider adoption of HTTPS. CPU instructions now accelerate encryption, and certificate issuance is far easier than it was. Services such as Let's Encrypt and cloud certificate management removed old barriers.

The fall also reflects the rise of new categories. A02 Security Misconfiguration and A03 Software Supply Chain Failures overtook it in the ranking. A category's rank is relative. A system with sensitive data and weak crypto remains critically exposed regardless of its position on a list.

## Root Cause

The root cause is treating cryptography as a feature to add rather than a property to design.

Developers often choose an algorithm by name recognition. MD5 and SHA-1 are familiar and still appear in code, though they are deprecated for security use. A fast general-purpose hash may be used for passwords, allowing an attacker with a stolen database to test billions of guesses per second on graphics hardware.

Randomness is another root cause. A predictable random generator produces session tokens, password reset links, or initialization vectors that an attacker can guess. Sometimes the developer chooses a weak function. Sometimes the function is strong but the developer overrides its built-in seeding with a predictable value.

Key management fails when keys live in source code, configuration files, or environment variables that many people can read. A key checked into a repository remains in history even after removal.

Transport protection fails when TLS is optional, when old protocol versions are allowed, or when certificate validation is disabled. A downgrade attack forces a connection to a weaker protocol. A missing HTTP Strict Transport Security (HSTS) header lets a browser try plain HTTP.

## Attack Surface

- Any login or password storage system.
- Password reset tokens and email verification links.
- Session identifiers and cookies.
- Data in transit between browser, API, and external services.
- Database fields containing personal, financial, or health data.
- Backups, exports, and log files.
- Initialization vectors and nonces in encryption code.
- Certificate validation in HTTP clients and mobile applications.
- Cipher suites and protocol versions offered by servers.
- Cloud storage encryption settings and key services.

Sensitive data needs classification before protection. Passwords, credit card numbers, health records, personal information, and business secrets need extra protection. Privacy laws such as the General Data Protection Regulation and payment standards such as PCI DSS may require specific controls.

## Technical Mechanism

The diagram below shows two common failures and their consequences.

```mermaid
flowchart TD
  P["Password"] --> F["Fast unsalted hash"]
  F --> DB["Stolen password database"]
  DB --> GPU["GPU cracking and rainbow tables"]
  T["Browser request"] --> HTTP["Plain HTTP or weak TLS"]
  HTTP --> MITM["On-path attacker"]
  MITM --> COOKIE["Session cookie theft"]
  K["Hard-coded key"] --> SRC["Source repository"]
  SRC --> LEAK["Key exposure"]
  S["Salted adaptive hash"] --> SAFE["Slow offline cracking"]
  TLS["TLS 1.2 or newer with HSTS"] --> SAFET["Protected transport"]
```

The upper paths show failure. A fast unsalted hash yields to offline cracking. Plain HTTP exposes cookies to an on-path attacker. A hard-coded key leaks through the repository. The lower paths show the secure alternatives: a salted adaptive hash and strong transport with HSTS.

An important mechanism is the difference between encryption and hashing. Encryption is reversible with a key. Hashing is not. Passwords should be hashed, not encrypted, because the application never needs to recover the original value. Data that must be read later should be encrypted with authenticated encryption such as AES-GCM or ChaCha20-Poly1305.

## Vulnerable Local Example

The following Python script stores passwords with a fast hash and generates a token with a predictable generator. It uses only the standard library and synthetic data.

Purpose: demonstrate weak password storage and weak randomness. Prerequisites: Python 3.8 or newer. Dependencies: none. Installation: none. Code validation: `NOT_TESTED` unless run locally.

```python
import hashlib
import random

def store_password(password):
    return hashlib.md5(password.encode("utf-8")).hexdigest()

def make_reset_token():
    random.seed(1234)
    return "".join(str(random.randint(0, 9)) for _ in range(8))

print(store_password("SyntheticPass1"))
print(make_reset_token())
```

`store_password` uses MD5 with no salt. An attacker with the stored value can test guesses quickly and use precomputed tables. `make_reset_token` seeds a non-cryptographic generator with a fixed value, so every token is identical and predictable.

Expected output format: a 32-character hexadecimal digest and an eight-digit token. Error handling is not needed. Security considerations: use synthetic passwords only; never run this pattern with real credentials. Limitations: a real system has a database and a mail service. Testing method: run the token function twice and confirm the same value both times, demonstrating the flaw.

## Secure Local Example

The corrected version uses an adaptive hash and a cryptographically secure generator.

```python
import hashlib
import hmac
import os

def store_password(password, salt=None):
    salt = salt or os.urandom(16)
    digest = hashlib.pbkdf2_hmac(
        "sha512", password.encode("utf-8"), salt, 600_000
    )
    return "pbkdf2-sha512$600000$" + salt.hex() + "$" + digest.hex()

def check_password(password, stored):
    kind, rounds, salt_hex, digest_hex = stored.split("$")
    salt = bytes.fromhex(salt_hex)
    candidate = hashlib.pbkdf2_hmac(
        "sha512", password.encode("utf-8"), salt, int(rounds)
    )
    return hmac.compare_digest(candidate, bytes.fromhex(digest_hex))

def make_reset_token():
    return os.urandom(24).hex()
```

`store_password` generates a random salt and derives a key with 600,000 iterations of PBKDF2-HMAC-SHA-512. The stored string records the algorithm, iteration count, salt, and digest so the value can be verified later and the cost can be raised over time. `check_password` uses `hmac.compare_digest` to avoid timing differences. `make_reset_token` reads 24 bytes from the operating system's cryptographically secure source.

OWASP also recommends Argon2, yescrypt, and scrypt where available. Argon2id is a common first choice because it resists both GPU and side-channel attacks. bcrypt remains acceptable for legacy systems.

Expected output format: a stored string with four dollar-separated fields, and a 48-character hexadecimal token. Limitations: this example lacks a key derivation policy for migration and does not rate-limit verification attempts. Testing method: store a password, verify it with the correct value and a wrong value, and confirm different salts produce different stored strings for the same password.

## Detection

Detection starts with classification. List the data the application handles and mark sensitive fields. Then trace each field to its storage and transport.

Code review looks for specific patterns. Search for MD5, SHA-1, DES, RC4, and ECB mode. Search for `random` where a security token is generated. Search for hard-coded key strings and certificate validation disabled flags. Search for SSL contexts that allow old protocol versions.

Automated tools help. Static analysis can flag weak algorithms. TLS scanners report protocol versions, cipher suites, and certificate issues. A local check can verify that HSTS is present. [[39-Security-Headers-and-CSP|Security headers and CSP]] covers that check.

Runtime detection includes monitoring TLS handshake failures and downgrade attempts. An unusual number of failed certificate validations may indicate an active attack.

## Testing in a Local Lab

1. Start a local server and confirm that HTTP redirects to HTTPS.
2. Inspect the TLS configuration and confirm TLS 1.2 or newer only.
3. Check the HSTS header value.
4. Inspect stored synthetic passwords and confirm they contain a salt and a work factor.
5. Generate two reset tokens and confirm they differ.
6. Send a request to an endpoint with an invalid certificate in a local test client and confirm rejection.
7. Confirm that responses containing sensitive data are not cached.
8. Review encryption code for authenticated modes and unique nonces.

Use synthetic data throughout. Do not test against systems you do not own.

## Mitigation and Controls

OWASP recommends the following minimum controls.

- Classify and label all data processed, stored, or transmitted.
- Store sensitive keys in a hardware security module or cloud key service.
- Use well-trusted cryptographic implementations.
- Do not store sensitive data unnecessarily. Discard it or use tokenization or truncation.
- Encrypt sensitive data at rest.
- Use current algorithms, protocols, and keys with proper key management.
- Encrypt data in transit with TLS 1.2 or newer, forward secrecy ciphers, and no cipher block chaining mode. Enforce HTTPS with HSTS.
- Disable caching for responses with sensitive data.
- Do not use unencrypted protocols such as FTP or plain SMTP for confidential data.
- Store passwords with adaptive salted hashing functions such as Argon2, yescrypt, scrypt, or PBKDF2-HMAC-SHA-512.
- Choose initialization vectors appropriately and never reuse one with a fixed key.
- Use authenticated encryption rather than encryption alone.
- Generate keys cryptographically and store them as byte arrays.
- Use cryptographic randomness and do not override secure seeding.
- Avoid MD5, SHA-1, CBC mode, and PKCS number 1 version 1.5 padding.
- Have settings reviewed by specialists or dedicated tools.

Preparation for post-quantum cryptography is also advised for high-risk systems. NIST published the first finalized post-quantum encryption standards in 2024.

## CWEs and Mapped Controls

| CWE | Weakness | Primary control |
|---|---|---|
| CWE-319 | Cleartext transmission | TLS 1.2 or newer and HSTS |
| CWE-321 | Hard-coded cryptographic key | Key service and environment isolation |
| CWE-327 | Broken or risky algorithm | Approved algorithm list |
| CWE-330 | Insufficiently random values | Cryptographically secure generator |
| CWE-338 | Weak pseudo-random generator | Operating system entropy source |
| CWE-759 | One-way hash without salt | Random per-password salt |
| CWE-916 | Insufficient computational effort | Adaptive hash with work factor |
| CWE-1241 | Predictable algorithm in generator | Secure generator for tokens |

These weaknesses map to ASVS V11 Cryptography, V12 Secure Communication, and V14 Data Protection; see [[27-ASVS|ASVS]].

## Key Management in Practice

Key management is the hardest part of applied cryptography. Algorithms are well studied and libraries are mature. Keys are operational secrets that must be generated, stored, rotated, revoked, and destroyed. A failure at any stage defeats the algorithm.

Generation must use a cryptographically secure source. A key derived from a human password is weak unless a password-based key derivation function is used. A key generated by a non-cryptographic random function may be predictable. Most modern runtimes provide a secure generator that reads entropy from the operating system.

Storage should keep keys out of application code and configuration files. A hardware security module or a cloud key management service is preferred. These services perform cryptographic operations without exposing the raw key. Where such a service is unavailable, a secrets manager with strict access control is the next best option. A key checked into a repository is compromised even if it is removed later, because version control retains history.

Rotation limits the damage from an undetected leak. A rotation plan defines how a new key is introduced, how old data is re-encrypted, and when the old key is destroyed. Rotation without a plan can make historical data unreadable. Version identifiers stored with ciphertext allow the application to select the correct key.

Revocation handles a key that is known to be exposed. The application must stop using it and re-encrypt affected data. Destruction is the final stage. A key that is no longer needed should be deleted according to policy, with evidence of deletion.

## Transport Security Details

TLS protects data between parties. Several settings determine whether that protection is real.

The protocol version matters. TLS 1.2 and TLS 1.3 are current. Older versions have known weaknesses. A server should refuse older versions rather than negotiating down. Cipher suites matter too. Forward secrecy ensures that a stolen long-term key cannot decrypt past sessions. Cipher block chaining modes have a history of padding oracle issues and should be dropped.

Certificate validation is a common failure in clients. A client that accepts any certificate is vulnerable to an on-path attacker. Validation checks that the certificate is signed by a trusted authority, is valid for the host name, and has not expired. Developers sometimes disable validation to work around a local self-signed certificate. That change must never reach production. A local test should use a locally trusted certificate instead.

HSTS tells browsers to use HTTPS only. The max-age directive sets the enforcement period. The includeSubDomains directive extends it. The preload directive is a stronger commitment that requires submission to a browser list. A team should not preload until it is certain that all subdomains support HTTPS.

Responses with sensitive data must not be cached. Cache controls should be reviewed at the application, content delivery network, and proxy layers. A cached page containing personal data can be served to another user through a shared cache.

## Password Policy and Migration

Password storage choices have long consequences. A system that starts with an unsalted hash must migrate. Migration usually happens at next login. When a user authenticates, the application verifies the old hash, then replaces it with a new adaptive hash. Users who never log in keep the old format, so the team needs a plan for dormant accounts.

The iteration count or work factor should be tuned to the hardware. It must be high enough to slow an attacker but low enough that normal login remains fast. The value should be stored with the hash so it can be increased later. The secure example stores it in the encoded string for exactly this reason.

NIST Special Publication 800-63b advises against forced periodic password rotation unless a breach is suspected. Rotation encourages predictable changes and reuse. Modern guidance favors length, screening against known breached passwords, and multi-factor authentication. [[11-A07-2025-Authentication-Failures|A07 Authentication Failures]] covers that guidance in detail.

Breached password screening compares a new password against a list of known compromised credentials. A local implementation can use a hash set derived from a synthetic list. Privacy must be considered when sending password hashes to an external service.

## Post-Quantum Preparation

Quantum computers threaten public-key algorithms such as RSA and elliptic curve cryptography. Symmetric algorithms and hashes are less affected, though larger key sizes may be needed. NIST published the first finalized post-quantum encryption standards in 2024.

OWASP advises high-risk systems to prepare so they are safe no later than the end of 2030. Preparation begins with inventory. A team should know where public-key cryptography is used for key exchange and signatures. It should prefer libraries that can swap algorithms through configuration. It should plan for larger keys and signatures, which affect message sizes and storage.

Harvest-now-decrypt-later is the relevant threat. An attacker can record encrypted traffic today and decrypt it when a capable quantum computer exists. Data that must remain confidential for many years is at highest risk. Short-lived session data is less exposed.

## Common Crypto Misconceptions

Encryption is not authentication. An encrypted message may still be modified by someone who cannot read it. Authenticated encryption adds an integrity check. Obscurity is not security; a secret algorithm does not help once it is known. A custom protocol is usually weaker than a reviewed standard.

A longer key does not fix a broken mode. A key does not become safer because it is stored in an environment variable that only a few people can read; it needs a real access boundary. Finally, hashing a password with a pepper, a secret value added to all hashes, helps only if the pepper is stored separately from the database. If both are stolen, the advantage disappears.

## Key Takeaways

The following points are worth keeping after the detail has faded.

First, cryptographic failures is a root cause, not a single bug. A fix that applies only to the code that produced a finding will not protect the next feature. A fix that changes a policy, a shared component, or a design rule protects every path that uses it.

Second, every decision has a location. The server makes it at a trust boundary. A client cannot be trusted with a security decision, because the attacker controls the client. This rule explains why the mechanisms in this note belong in server-side code and configuration.

Third, a control without evidence is an assertion. Requirements, threat models, test matrices, and alert rules are the records that show a control exists. Reviewers and auditors work from records, not from confidence.

Fourth, detection and response are part of the design. A preventive control can fail. A log that records the failure and an alert that triggers a response turn a silent failure into a visible event. This is why the logging category and this topic often appear together in a review.

Fifth, risk depends on context. The same weakness in a local lab exercise and in a payment service has different consequences. Use the category guidance to structure thinking, then apply the organization's own data classification and exposure to set priority.

## Common Audit Findings

Reviews of cryptographic failures commonly produce the following observations.

A policy exists in a document but not in code. The team can describe the rule but cannot show where it is enforced. The remedy is to express the rule in a shared component.

A control covers one environment but not another. Development and staging are hardened while production drifts, or the reverse. The remedy is automated deployment from one baseline.

A test checks the happy path only. The negative case that matters most is never exercised. The remedy is a matrix with explicit expected results for each actor.

An exception has no owner or expiry. What began as a temporary workaround becomes permanent. The remedy is an exception register with review dates.

An alert exists but no playbook explains the response. The alert arrives and is ignored. The remedy is a use case with an action.

Each observation is process-level. Technical fixes alone will not prevent recurrence.

## Review Questions

1. What asset does this note help protect, and where does its data cross a trust boundary?
2. Which decision must the server make at that boundary?
3. What happens if the decision code fails or is unavailable?
4. What record proves that the decision was made correctly on the last release?
5. Which test would catch a regression introduced by a harmless-looking refactor?
6. How would an attacker automate an attack against this boundary?
7. What would you change first with a one-week budget and a two-person team?

## How to Practise

Use a local application and synthetic data. Start by drawing the relevant part of the architecture. Mark the boundary. Write the policy in one sentence. Implement the smallest control that enforces it. Write a test that fails without the control. Add a log event for the decision. Run the test after a deliberate regression.

Repeat the exercise with a second actor who has different permissions. Most controls that look correct with one actor fail with two. This is the cheapest way to find the gap before an attacker does.

Keep the artifacts in version control with the code. A note in a chat message disappears. A requirement, a test, and a log event survive.

Related notes: [[11-A07-2025-Authentication-Failures|A07]], [[06-A02-2025-Security-Misconfiguration|A02]].

## Common Mistakes

- Using a fast hash for passwords even with a salt.
- Reusing an initialization vector with the same key.
- Believing that encryption without integrity is sufficient.
- Disabling certificate validation to make a local test work, then shipping it.
- Keeping keys in source control.
- Supporting old TLS versions for a single legacy client.
- Logging sensitive plaintext during debugging and leaving the log in place.

## Relationship to Other Notes

A04 connects to [[11-A07-2025-Authentication-Failures|A07]] through password storage and recovery. It connects to [[06-A02-2025-Security-Misconfiguration|A02]] through TLS settings and headers. It connects to [[25-API9-Improper-Inventory-Management|API9]] through deprecated versions that may use weak protocols.

## Summary

Cryptographic failures remain common despite better tooling. The core controls are data classification, current algorithms, authenticated encryption, adaptive password hashing, strong randomness, careful key management, and enforced TLS with HSTS. Local examples show how small changes in code remove serious weaknesses.

## References

- [OWASP Top 10 2025: A04 Cryptographic Failures](https://owasp.org/Top10/2025/A04_2025-Cryptographic_Failures/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Transport Layer Protection Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Protection_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP HSTS Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Strict_Transport_Security_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Testing Guide: Testing for Weak Cryptography](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/09-Testing_for_Weak_Cryptography/) — OWASP Foundation. Accessed 2026-11-27.
- [NIST Post-Quantum Cryptography](https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards) — NIST. Accessed 2026-11-27.
- [CWE-916 Use of Password Hash With Insufficient Computational Effort](https://cwe.mitre.org/data/definitions/916.html) — MITRE. Accessed 2026-11-27.
