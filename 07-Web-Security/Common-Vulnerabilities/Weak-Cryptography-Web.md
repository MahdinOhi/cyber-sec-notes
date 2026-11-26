---
title: Weak Cryptography on the Web
aliases:
  - Cryptographic Failures Web
  - Weak Crypto
tags:
  - web-security
  - cryptography
  - owasp-a04
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Weak Cryptography on the Web

> [!info]+ Key idea
>
> Weak cryptography means a web application protects data with an outdated algorithm, a short key, poor randomness, or incorrect use of a good algorithm. In the OWASP Top 10 2025 this is A04 Cryptographic Failures. The fix is to use vetted libraries, current algorithms, and correct key management.

## 1. Definition and purpose

Cryptography protects confidentiality and integrity. Web applications use it for transport encryption, password storage, tokens, cookies, and sensitive fields. A cryptographic failure occurs when that protection is too weak or applied incorrectly.

The 2021 OWASP category was called Sensitive Data Exposure. The 2025 release renamed it A04 Cryptographic Failures to focus on the root cause rather than the symptom. This was checked against the official OWASP site on 2026-11-26.

> [!note+] Scope boundary
>
>Deep mathematical treatment belongs in `04-Cryptography/` of this vault. This note focuses on how weak cryptography appears in web applications and how to avoid it. Transport Layer Security (TLS) depth is in `Web-Fundamentals/TLS-Architecture.md` and related notes.

### Why it matters

Weak cryptography turns a protected asset into a public one after a modest effort. An attacker who steals a database hashed with a fast algorithm can recover many passwords. An attacker who sees a token signed with a weak key can forge new ones.

## 2. Fundamentals: what "weak" means

Weakness comes from several sources.

- Outdated algorithms: MD5, SHA-1, DES, RC4, and ECB mode.
- Short keys: keys below current recommended lengths.
- Fast hashing for passwords: passwords need deliberately slow hashes.
- Poor randomness: predictable salts, tokens, and keys.
- Incorrect use: reusing an initialisation vector (IV), using a stream cipher incorrectly, or skipping authentication of ciphertext.
- Weak key management: hard-coded keys, keys in source control, no rotation.
- Missing encryption: sensitive data stored or sent in plain text.

```mermaid
flowchart TD
  A["Sensitive data"] --> B{"Encrypted or hashed correctly?"}
  B -->|No| C["Exposure after minor effort"]
  B -->|Yes| D{"Keys managed safely?"}
  D -->|No| C
  D -->|Yes| E["Protection holds"]
```

Both the algorithm and the key lifecycle must be correct. A strong algorithm with a leaked key provides no protection.

## 3. Technical internals: common web failures

### Password hashing

Passwords must be hashed with a slow, salted function. Argon2id is the first choice. bcrypt, scrypt, and PBKDF2 are acceptable with suitable parameters. Fast hashes such as SHA-256 are wrong for passwords because attackers can test billions of candidates per second offline. See [[Weak-Passwords]] and `Authentication-Security/Password-Hashing.md`.

### Transport encryption

TLS protects data in transit. TLS 1.2 and TLS 1.3 are current. RFC 9846 from July 2026 obsoletes RFC 8446 as the current TLS 1.3 specification; mention both with that status when the topic requires version detail. Weak ciphers, old protocol versions, and poor certificate validation undermine transport security.

### Token signing

A JSON Web Token must be signed with a strong algorithm and verified correctly. Accepting the `none` algorithm or confusing symmetric and asymmetric keys breaks the token. See [[JWT-Implementation-Mistakes]].

### Cookie and session identifiers

Identifiers must come from a cryptographically secure random source with enough length. Predictable identifiers allow session hijacking. See [[Session-Hijacking]].

### Encryption of stored fields

Sensitive fields such as national identifiers may need encryption at rest. Use authenticated encryption such as AES-GCM or ChaCha20-Poly1305 through a library. Never design a custom scheme. Never use Electronic Codebook mode (ECB), which reveals patterns in plaintext.

### Randomness

Use the operating system random source through language libraries: `secrets` in Python, `crypto` in Node.js. Never use `Math.random()` or `random` for security values.

## 4. Root cause and affected components

The root cause is using cryptographic primitives without understanding their requirements, or reusing outdated patterns copied from old examples.

Affected components:

- Password storage and verification.
- Token issuance and verification.
- Transport configuration and certificate handling.
- Field-level encryption and decryption.
- Random token and identifier generation.
- Key storage and rotation systems.

## 5. Prerequisites and impact

The attacker may need to steal a database, observe network traffic, or obtain a token. For weak hashing, a leaked database is enough. For weak transport, a network position is enough.

Impact includes password recovery, token forgery, data disclosure, and session theft. Because the same weak pattern may be used across many systems, one mistake can have wide reach.

## 6. Request and response flow

Illustrative weak token signing:

```text
header: {"alg":"HS256","typ":"JWT"}
secret: "mysecret"
```

A short, guessable secret allows an attacker to forge tokens. Illustrative corrected approach uses an asymmetric key pair with a strong private key and a published public key.

Illustrative password hash comparison:

```text
stored: 5d41402abc4b2a76b9719d911017c592
```

This looks like an MD5 hash. It is fast and unsalted, so it is weak for passwords. A corrected store contains an Argon2id encoded string with parameters and a salt. These values are illustrative.

## 7. Detection

Testing in an authorized lab:

1. Inspect stored password hashes and identify the algorithm.
2. Review token signing configuration and verify algorithm pinning.
3. Check TLS configuration with a local scanner against the lab host.
4. Search code for weak primitives such as MD5, SHA-1, ECB, or `Math.random`.
5. Check key storage for hard-coded values.
6. Confirm random tokens are long and unique.
7. Review certificate validation in outbound requests.

Illustrative code search:

```bash
grep -R -n -E 'MD5|SHA1|createHash\(|Math\.random' ./src | head -n 20
```

This lists candidate lines for manual review. It targets the local lab source tree.

## 8. Prevention and mitigation

### Prevention

- Use Argon2id or another recommended password hashing function with tuned parameters.
- Use TLS 1.2 or TLS 1.3 with strong cipher suites and valid certificates.
- Use maintained cryptography libraries; never implement primitives from scratch.
- Use authenticated encryption modes such as AES-GCM or ChaCha20-Poly1305.
- Generate all security values with a cryptographically secure random source.
- Pin JWT algorithms and verify all claims.
- Store keys in a secret manager, rotate them, and restrict access.
- Prefer vetted high-level libraries such as libsodium or the cryptography package.
- Run static analysis rules that flag deprecated algorithms.

### Mitigation

If weak cryptography is found, migrate hashes on next login, rotate keys and tokens, upgrade transport configuration, and force password resets where hashes may have been recovered.

## 9. Practical implementation

### Vulnerable Python password hashing

```python
# VULNERABLE - lab demonstration only.
import hashlib

def hash_password(password):
    return hashlib.md5(password.encode()).hexdigest()
```

MD5 is fast and unsalted. An attacker can test huge numbers of guesses offline.

### Corrected Python password hashing

```python
# CORRECTED - Argon2id through a maintained library.
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError

ph = PasswordHasher(time_cost=3, memory_cost=65536, parallelism=2)

def hash_password(password):
    return ph.hash(password)             # includes salt and parameters

def verify_password(stored, password):
    try:
        return ph.verify(stored, password)
    except VerifyMismatchError:
        return False
```

Install with `pip install argon2-cffi` inside the lab. Tune parameters to the hardware. The encoded string contains the salt, so no separate storage is needed.

### Vulnerable Express.js token secret

```javascript
// VULNERABLE - lab demonstration only.
const jwt = require("jsonwebtoken");
const token = jwt.sign({ sub: user.id, role: "admin" }, "secret");
```

### Corrected Express.js token signing

```javascript
// CORRECTED - strong key from environment and explicit options.
const jwt = require("jsonwebtoken");
const privateKey = process.env.JWT_PRIVATE_KEY_PEM;

const token = jwt.sign(
  { sub: user.id, role: user.role },
  privateKey,
  { algorithm: "RS256", expiresIn: "10m", audience: "lab-api", issuer: "lab" }
);
```

The key comes from configuration. The algorithm is pinned. Expiry, audience, and issuer are set. Verify with matching options as shown in [[JWT-Implementation-Mistakes]].

### Vulnerable random token generation

```javascript
// VULNERABLE - lab demonstration only.
const token = Math.random().toString(36).slice(2);
```

### Corrected random token generation

```javascript
// CORRECTED - secure random source.
const crypto = require("crypto");
const token = crypto.randomBytes(32).toString("base64url");
```

Python equivalent:

```python
# CORRECTED - secrets module for security values.
import secrets
token = secrets.token_urlsafe(32)
```

## 10. Testing method

1. Create a lab account and inspect the stored hash format.
2. Confirm the hash is a slow, salted format.
3. Inspect token algorithm and claims in the local lab.
4. Confirm a modified token is rejected.
5. Confirm generated tokens are long and unique across samples.
6. Scan lab headers for TLS-related configuration, if TLS is enabled locally.
7. Run a code search for deprecated primitives and review each hit.

Illustrative hash format check:

```bash
grep -o '\$argon2id\$[^ ]*' lab-database-dump.txt | head -n 3
```

This checks for Argon2id encoded hashes in a lab dump. It does not target a real database.

## 11. Advanced considerations

Migration from weak hashes needs care. A common pattern verifies the old hash at next login and immediately rehashes with the new function. This avoids a disruptive mass reset. Accounts that never log in may need a forced reset after a deadline.

Key rotation needs overlap. Publish new public keys while accepting old ones for a bounded period, then retire old keys after the maximum token lifetime. Store keys in a hardware security module or managed secret service for high-value systems.

Post-quantum cryptography is emerging. Symmetric algorithms and hashes remain strong with adequate sizes, while public-key algorithms face future risk. Follow standards bodies for migration guidance rather than adopting experimental schemes early.

> [!important]+ Key takeaway
>
>Use vetted libraries, current algorithms, strong randomness, and disciplined key management. Never hash passwords with a fast general-purpose hash. Pin token algorithms. Migrate weak hashes at next login and rotate keys carefully.

## 12. Summary

Weak cryptography includes outdated algorithms, short keys, fast password hashes, poor randomness, and bad key management. It is OWASP Top 10 2025 A04, previously called Sensitive Data Exposure. Detect by inspecting hash formats, token configuration, and code for deprecated primitives. Prevent with Argon2id, TLS 1.2 or 1.3, authenticated encryption, secure randomness, and managed keys. Migrate and rotate during mitigation.

## Background and algorithm deprecation

Cryptographic recommendations change over time. Algorithms once considered strong become weak as research advances and hardware improves. MD5 and SHA-1 are no longer suitable for signatures. DES and RC4 are obsolete. Electronic Codebook mode reveals patterns and should never be used.

The OWASP Top 10 2021 category was called Sensitive Data Exposure. The 2025 release calls it A04 Cryptographic Failures. This was checked on 2026-11-26. The rename emphasises that the failure is in how cryptography is chosen and used.

Transport Layer Security also evolved. TLS 1.2 and TLS 1.3 are current. RFC 9846 from July 2026 obsoletes RFC 8446 as the current TLS 1.3 specification. Mention both with that status when version detail matters.

## Worked example in a local lab

A lab application stores passwords as MD5 digests. A student uses a small dictionary locally and recovers several dummy passwords quickly. After switching to Argon2id with tuned parameters, the same dictionary takes far longer and does not recover the values in the test window.

The student then inspects a token signed with a short hard-coded secret and confirms a forged token is accepted. After moving to an asymmetric key pair and pinning the algorithm, a forged token is rejected.

Illustrative Argon2id use:

```python
# CORRECTED - maintained library, encoded salt and parameters.
from argon2 import PasswordHasher
ph = PasswordHasher(time_cost=3, memory_cost=65536, parallelism=2)
stored = ph.hash("lab-passphrase")
print(ph.verify(stored, "lab-passphrase"))
```

This runs in the lab and prints True. Never implement password hashing manually.

## Randomness and key lifecycle

Security values must come from a cryptographically secure random source. Python `secrets` and Node.js `crypto.randomBytes` are appropriate. `Math.random()` and the standard `random` module are not, because their outputs can be predicted from prior values.

Keys need a lifecycle. Generate them in a controlled environment, store them in a secret manager or hardware module, restrict access, rotate them, and destroy them at end of life. A strong algorithm with a hard-coded key in source control provides no protection.

Rotation with overlap is important for tokens. Publish the new public key while accepting the old one for a bounded period. Retire the old key after the maximum token lifetime. See [[JWT-Implementation-Mistakes]].

## Migration strategy

Migrating password hashes requires care. Verify the old hash at next successful login and immediately rehash with the new function. Accounts that never log in may need a forced reset after a deadline. This avoids a disruptive mass reset while improving storage.

Transport upgrades are simpler. Disable old protocol versions and weak ciphers at the server, then verify with a local scanner. Test client compatibility before rollout.

## Comparison of weak and strong choices

| Purpose | Weak choice | Strong choice |
|---|---|---|
| Password storage | MD5 or SHA-256 | Argon2id |
| Token signature | Short shared secret | RS256 or EdDSA key pair |
| Field encryption | ECB mode | AES-GCM |
| Random token | Math.random | crypto.randomBytes |
| Transport | TLS 1.0 | TLS 1.2 or 1.3 |

The table gives a quick reference for review. Always use a maintained library.

## Common mistakes and misconceptions

- Using a fast general-purpose hash for passwords.
- Implementing a cryptographic primitive from scratch.
- Reusing an initialisation vector.
- Hard-coding keys in source.
- Using encryption where a one-way hash is required.
- Assuming a long value from a weak random source is safe.

## Defence in depth checklist

1. Use Argon2id or another recommended password hash.
2. Use TLS 1.2 or 1.3 with valid certificates.
3. Use authenticated encryption modes.
4. Generate security values with secure randomness.
5. Verify JWT algorithms and claims.
6. Manage keys in a secret store with rotation.
7. Run static analysis for deprecated primitives.
8. Migrate weak hashes at next login.

## Deployment and operational notes

Run static analysis rules that flag deprecated primitives. A grep for MD5, SHA-1, ECB, and weak random calls finds candidates quickly. Review each hit and replace it with a vetted library call.

Manage keys outside source control. Store them in a secret manager, restrict access, and rotate them. A strong algorithm with a leaked key provides no protection.

Run a local TLS configuration check against the lab host. Confirm old protocol versions and weak ciphers are disabled. Test client compatibility before rollout.

## Trade-offs and residual risk

Argon2id parameters cost memory and CPU. Tune them to the hardware so legitimate logins remain fast while offline guessing stays expensive. Revisit the values after a hardware change.

Post-quantum migration is emerging. Follow standards guidance rather than adopting experimental schemes early. Symmetric algorithms and hashes remain strong with adequate sizes.

## Worked observation

Store a dummy password with MD5 and recover it from a small dictionary. Then repeat with Argon2id and observe the difference. Inspect a token with a short secret and confirm a forged token passes; after moving to a key pair, the forged token is rejected.

## Review checklist

1. Use Argon2id for passwords.
2. Use TLS 1.2 or 1.3.
3. Use authenticated encryption modes.
4. Generate values with secure randomness.
5. Verify JWT algorithms and claims.
6. Manage keys with rotation.
7. Run static analysis for deprecated primitives.
8. Migrate weak hashes at next login.

## Detailed review notes

Cryptographic failures occur when data is protected with a weak algorithm, a short key, poor randomness, or incorrect use of a sound algorithm. The OWASP Top 10 2021 category was called Sensitive Data Exposure. The 2025 release calls it A04 Cryptographic Failures. This was checked on 2026-11-26. The rename focuses attention on the cause rather than the symptom.

Password storage is the most common web example. Passwords must be hashed with a slow, salted function. Argon2id is the first choice, with bcrypt, scrypt, and PBKDF2 acceptable with suitable parameters. A fast hash such as SHA-256 allows billions of guesses per second after a database leak. Reference the cryptography domain of this vault for the mathematical depth.

Transport encryption has its own timeline. TLS 1.2 and TLS 1.3 are current. RFC 9846 from July 2026 obsoletes RFC 8446 as the current TLS 1.3 specification. Mention both with that status when version detail matters. Disable old protocol versions and weak ciphers.

Token signing depends on key strength and algorithm pinning. A short shared secret can be guessed. A verifier that accepts whatever algorithm the token declares can be confused into using a public key as a symmetric secret. See JWT Implementation Mistakes for the verification gate.

Randomness is a frequent hidden flaw. Security values must come from an operating system random source exposed through a language library. Python secrets and Node.js crypto are appropriate. Math.random and the standard random module are predictable. Length alone does not compensate for a weak source.

Encryption at rest requires authenticated modes such as AES-GCM or ChaCha20-Poly1305 through a maintained library. Never use Electronic Codebook mode, which reveals patterns. Never design a custom scheme.

Keys need a lifecycle. Generate them in a controlled environment, store them in a secret manager, restrict access, rotate them with overlap, and destroy them at end of life. A strong algorithm with a hard-coded key in source control provides no protection.

Migration should be staged. Verify old password hashes at next login and rehash immediately with the new function. Force a reset after a deadline for accounts that never return. Run static analysis for deprecated primitives and rerun it after upgrades.

## Final verification note

Rerun the static analysis rule set after dependency upgrades. A library update can change default parameters or introduce a deprecated algorithm. Record the result with the release notes.

## References

- [OWASP Top 10 2025: A04 Cryptographic Failures](https://owasp.org/Top10/2025/A04_2025-Cryptographic_Failures/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 9846: TLS Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF. July 2026. Accessed 2026-11-26.
- [RFC 8446: TLS Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF. Obsoleted by RFC 9846. Accessed 2026-11-26.
- [Argon2 reference](https://github.com/P-H-C/phc-winner-argon2) — Password Hashing Competition. Accessed 2026-11-26.
- [Node.js crypto documentation](https://nodejs.org/api/crypto.html) — Node.js project. Accessed 2026-11-26.
- [Python secrets module documentation](https://docs.python.org/3/library/secrets.html) — Python Software Foundation. Accessed 2026-11-26.
- [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
