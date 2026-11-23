---
title: Cryptographic Implementation
aliases:
  - Using Cryptography Correctly
  - Crypto Implementation Mistakes
tags:
  - application-security
  - cryptography
  - ae-ad
  - hashing
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Cryptographic Implementation

> [!info]+ Key idea
>
> Cryptography is rarely broken by attacking the mathematics. It is broken by using the right primitive in the wrong way: reusing a nonce, hashing a password with a fast hash, generating a "random" token with a predictable function, or leaving a key in source code. This note teaches how to use vetted libraries correctly.

## Why implementation matters more than algorithm choice

Modern algorithms such as AES, ChaCha20, and SHA-3 are publicly scrutinised and, when used correctly, are extremely strong. Real-world failures almost always come from the surrounding implementation rather than the algorithm itself. Industry guidance is blunt: do not design your own encryption scheme or implement a primitive from scratch in production. Use a well-maintained library that exposes safe, high-level interfaces.

> [!note]+ Relationship to the Cryptography domain
>
> This note explains the security properties a developer must get right and the API patterns that enforce them. The mathematical foundations, algorithm internals, mode-of-operation details, and key-exchange background belong to the Cryptography domain at `04-Cryptography/`. Read that domain for the theory behind block ciphers, hash functions, and public-key systems. Here we focus on correct application use.

> [!warning]+ Scope and safety
>
> All examples are for an authorized lab: a local VM or isolated container with dummy data and dummy keys only. The "vulnerable" samples exist to teach recognition and must never be pointed at real data or systems. Never hardcode a real secret, and never test cryptographic attacks against systems you do not own.

---

## Level 1: the four jobs developers actually need

Application code usually needs cryptography for only four jobs:

1. Confidentiality: keep data secret from anyone who reads the storage or the network. Achieved with encryption.
2. Integrity and authenticity: detect that data was changed and confirm who (or what) produced it. Achieved with a message authentication code (MAC) or a digital signature.
3. Password verification: confirm a user knows their password without storing the password itself. Achieved with a slow, salted password hash.
4. Randomness: generate tokens, nonces, salts, and keys that an attacker cannot predict. Achieved with a cryptographically secure random number generator (CSPRNG).

The single most important rule is to use a construction that provides all the properties the job needs. For encrypting application data, that means authenticated encryption.

## Level 2: authenticated encryption with associated data (AEAD)

Encryption alone does not tell you whether ciphertext was altered. A malleable encryption mode such as AES in Counter mode (CTR) or Electronic Codebook mode (ECB) lets an attacker flip bits in the plaintext by modifying the ciphertext, often with predictable effects. An AEAD cipher (authenticated encryption with associated data) encrypts data and produces an authentication tag in one operation; decryption verifies the tag and refuses to release plaintext if anything changed.

Two widely recommended AEAD constructions are:

- AES-GCM (Advanced Encryption Standard in Galois/Counter Mode), fast in hardware and common in TLS and storage.
- ChaCha20-Poly1305, fast in software and used in TLS 1.3 and WireGuard.

A nonce (a number used once) is an input that must never repeat with the same key. Reusing a nonce with AES-GCM can allow an attacker to recover the authentication key and forge tags, a catastrophic failure. The nonce does not need to be secret, but it must be unique. A 12-byte random nonce from a CSPRNG is the standard choice for GCM; a random 96-bit nonce is vanishingly unlikely to repeat within a practical number of messages under one key, but implementations with very high message counts should use a counter-based scheme.

Associated data (AAD) is extra information that is authenticated but not encrypted, such as a user ID or a record version. It binds the ciphertext to its context so an attacker cannot copy a valid ciphertext from one record into another.

A typical AEAD flow is:

```mermaid
flowchart LR
    K["Secret key (32 bytes)"] --> E["AEAD encrypt"]
    N["Unique nonce (12 bytes)"] --> E
    P["Plaintext"] --> E
    A["Associated data (context)"] --> E
    E --> C["Ciphertext + auth tag"]
    C --> D["AEAD decrypt"]
    K --> D
    N --> D
    A --> D
    D --> V{Tag valid?}
    V -->|yes| R["Original plaintext"]
    V -->|no| X["Raise error: do not release data"]
```

The diagram emphasises that the same key, nonce, and associated data must be supplied at decryption, and that a failed tag check must never release plaintext.

### Python example with the `cryptography` library

Install in the lab: `python -m pip install cryptography`.

```python
# CORRECTED - authenticated encryption with AES-GCM
import os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

# Generate a fresh 256-bit key and store it in a secrets manager in real systems.
key = AESGCM.generate_key(bit_length=256)          # 32 random bytes
aes = AESGCM(key)

plaintext = b"lab record: dummy patient data"
aad = b"record-id-42"                              # authenticated, not encrypted
nonce = os.urandom(12)                             # unique per encryption under this key

ciphertext = aes.encrypt(nonce, plaintext, aad)    # ciphertext || 16-byte tag
recovered = aes.decrypt(nonce, ciphertext, aad)    # raises InvalidTag on tampering
assert recovered == plaintext
```

Line by line:

- `AESGCM.generate_key(bit_length=256)` uses the operating system's CSPRNG to create a random key. In production this would come from a key management service, not be generated ad hoc per message.
- `AESGCM(key)` constructs a high-level AEAD object that handles mode and tag details for you.
- `aad = b"record-id-42"` binds the ciphertext to a specific record. If the same ciphertext is replayed under a different record ID, decryption fails.
- `os.urandom(12)` draws a fresh 96-bit nonce from the OS CSPRNG.
- `aes.encrypt(...)` returns the encrypted bytes with the authentication tag appended.
- `aes.decrypt(...)` verifies the tag before returning plaintext and raises `InvalidTag` if the data or AAD was altered.

Verification in the lab: flip one byte of `ciphertext` and call `decrypt` again; it must raise an exception. Change `aad` and decrypt; it must also fail. Those two tests prove both integrity and context binding.

### The misuse to avoid

The classic mistake is to use a raw block cipher mode without authentication, or to reuse a nonce:

```python
# VULNERABLE LAB EXAMPLE - nonce reuse destroys AES-GCM security
nonce = b"fixed-nonce!"        # FLAW: constant nonce reused for every message
aes.encrypt(nonce, message1, aad)
aes.encrypt(nonce, message2, aad)   # two messages, same key + nonce
```

With the same key and nonce, an attacker who obtains two ciphertexts can XOR them to cancel the keystream and recover relationships between the plaintexts, and can forge valid tags. Never hardcode or reuse a nonce; generate it freshly from a CSPRNG for every encryption under a given key, or use a deterministic counter that is guaranteed never to repeat.

## Level 2: password hashing

Passwords must not be stored as plaintext or encrypted with a reversible cipher. They are stored as the output of a deliberately slow, salted hash so that even if the database leaks, an attacker must spend significant work per guess.

The properties required are:

- Salt: a unique random value per password, stored alongside the hash. It prevents precomputed rainbow-table attacks and makes identical passwords produce different hashes.
- Slowness / work factor: the hash is intentionally expensive in CPU and/or memory, tuned so a single verification takes a noticeable but acceptable time (for example 100 to 500 ms on your hardware).
- Memory hardness: modern algorithms such as Argon2id consume significant memory, which makes cheap parallel attacks with graphics cards or specialised chips much harder.

Recommended algorithms, in rough order of preference: Argon2id, scrypt, bcrypt, and PBKDF2 (with a high iteration count). Never use a fast general-purpose hash such as MD5, SHA-1, or SHA-256 for passwords.

```python
# CORRECTED - password hashing with scrypt from the standard library
import hashlib, os, hmac

def hash_password(password: str) -> bytes:
    salt = os.urandom(16)
    # n, r, p tune cost; tune n so verification is ~100-500 ms on your hardware.
    dk = hashlib.scrypt(password.encode(), salt=salt, n=2**14, r=8, p=1, dklen=32)
    return salt + dk                       # store both together

def verify_password(password: str, stored: bytes) -> bool:
    salt, expected = stored[:16], stored[16:]
    candidate = hashlib.scrypt(password.encode(), salt=salt, n=2**14, r=8, p=1, dklen=32)
    return hmac.compare_digest(candidate, expected)
```

Line by line:

- `os.urandom(16)` creates a unique random salt per password.
- `hashlib.scrypt(...)` derives a 32-byte value; `n`, `r`, and `p` control CPU and memory cost. `n=2**14` is a lab value; raise it toward your latency target on production hardware.
- The function returns `salt + dk` so one database column holds everything needed to verify.
- `verify_password` recomputes the derived value using the stored salt.
- `hmac.compare_digest(...)` compares in constant time, avoiding a timing side channel that could reveal how many bytes matched.

Django's default hasher is PBKDF2 with a high iteration count, and it supports Argon2id as an alternative. Use `make_password` and `check_password` from `django.contrib.auth.hashers` rather than calling a hash function directly. Flask applications commonly use `werkzeug.security.generate_password_hash`, but prefer an explicit Argon2id or scrypt setup for new designs.

> [!important]+ Timing comparisons
>
> Whenever you compare a secret derived value, a MAC, or a token, use a constant-time comparison function such as `hmac.compare_digest`. A normal `==` may stop at the first differing byte, and the tiny timing difference can, over many requests, leak the correct prefix.

## Level 2: cryptographically secure randomness

Security tokens (session IDs, password-reset tokens, CSRF tokens, nonces, salts, and generated keys) must come from a CSPRNG. In Python, the `secrets` module and `os.urandom` are correct. The `random` module is not.

```python
# CORRECTED - security tokens from the secrets module
import secrets
reset_token = secrets.token_urlsafe(32)     # ~256 bits, URL-safe
nonce       = secrets.token_bytes(12)
```

```python
# VULNERABLE LAB EXAMPLE - never use random for security values
import random
token = str(random.randint(0, 999999))      # FLAW: predictable PRNG, only ~20 bits
```

Why the second is wrong: Python's `random` module uses a Mersenne Twister that is deterministic once enough outputs are observed, and it is not seeded from a secure entropy source for cryptographic purposes. A six-digit decimal token has only about 20 bits of entropy and is trivially brute-forced. Use at least 128 bits for session or reset tokens.

## Level 2: key management

A strong algorithm is worthless if the key is exposed. Key management covers generation, storage, rotation, and destruction.

- Generate keys with a CSPRNG, ideally inside the service that will use them or inside a hardware security module (HSM) or key management service (KMS).
- Store keys in a dedicated secrets manager (for example HashiCorp Vault, AWS KMS/Secrets Manager, Azure Key Vault) or, minimally, in environment variables injected at runtime. Never commit a key to source control; add secret scanning to CI (see [[Secrets-Detection]] and [[Security-Testing-Automation]]).
- Use envelope encryption: a master key in the KMS encrypts per-record data keys, so you can rotate the master key without re-encrypting every record.
- Rotate keys on a schedule and immediately after suspected exposure, keeping old keys only as long as needed to decrypt old data.
- Restrict access with least privilege and audit every key use. Link to [[Database-Security]] and [[Secrets-Management]] concepts in Module 3.

## Level 3: a catalogue of common misuse

| Mistake | Consequence | Correct approach |
|---|---|---|
| ECB mode for encryption | Patterns in plaintext remain visible; identical blocks produce identical ciphertext. | Use AEAD (AES-GCM or ChaCha20-Poly1305). |
| Encryption without a MAC | Attacker can modify ciphertext undetected. | Use AEAD, or encrypt-then-MAC with separate keys. |
| Reusing a nonce/IV with one key | Keystream reuse and GCM tag forgery. | Fresh random 96-bit nonce per message or strict counter. |
| Fast hash for passwords | Offline brute force becomes cheap. | Argon2id, scrypt, bcrypt, or PBKDF2 with strong work factor and per-user salt. |
| `random` module for tokens | Tokens are guessable. | `secrets` module or `os.urandom`. |
| MD5/SHA-1 for signatures | Collision attacks allow forged signatures. | SHA-256/SHA-3 or an AEAD MAC; for signatures use Ed25519 or RSA-PSS with SHA-256. |
| Hardcoded keys and credentials | Anyone with source access owns the data. | Secrets manager or KMS with least-privilege access. |
| Homemade "encryption" | Untested, almost always broken. | Vetted library, high-level API. |
| Deterministic encryption of low-entropy data | Attacker can infer equality and swap records. | Randomised AEAD or format-preserving encryption designed for the purpose. |

Padding-oracle attacks are a historical example of the "encryption without authentication" problem: an attacker learns about plaintext by observing whether a decrypted padding was valid, using the server's different error responses or timings. AEAD removes this class of bug because unauthenticated ciphertext never reaches the padding logic. See [[Error-Handling]] for why uniform error responses also matter.

## Level 4: verifying your implementation in the lab

For each cryptographic control, verification means proving both the happy path and the failure path.

1. AEAD: encrypt and decrypt successfully; then tamper with one ciphertext byte and with the associated data, and confirm decryption raises an error each time.
2. Password hashing: verify a correct password succeeds and a wrong one fails; confirm that hashing the same password twice yields different stored values (because the salts differ); inspect the stored value to confirm it does not contain the plaintext.
3. Randomness: generate two tokens and confirm they differ; check the token length is at least 32 URL-safe characters for a 192-bit token.
4. Key handling: search the repository with a secret scanner and confirm no key literal appears; confirm the app fails to start if the environment variable holding the key is absent.

Commands used should be run on Ubuntu 24.04 with Python 3.11+ in a virtual environment. `python -m pip install cryptography argon2-cffi` installs the lab dependencies. If `pip` reports a version conflict, create a fresh virtual environment rather than forcing an upgrade.

## Level 5: advanced and enterprise considerations

- Crypto-agility. Structure code so the algorithm and key size are configuration, not hard assumptions, allowing a swift move if an algorithm is deprecated. Avoid baking algorithm names into stored data formats without a version field.
- Key rotation with backward compatibility. During rotation you may need to try a small set of old keys to decrypt older records. Bound that set and log failures without leaking key material.
- Hardware-backed keys. HSMs and Trusted Platform Modules (TPMs) can hold keys that never leave the device, so even a full application compromise does not expose them. They introduce cost and operational complexity.
- Envelope encryption at scale. Encrypting each record with a unique data key wrapped by a KMS master key limits the blast radius of a single key leak and makes rotation cheap.
- Post-quantum migration. NIST has standardised post-quantum algorithms (for example ML-KEM and ML-DSA). Long-lived confidential data is vulnerable to "harvest now, decrypt later" attacks; plan a migration path and track library support. Treat this as an evolving area and recheck current guidance before making changes.
- Compliance. Standards such as PCI DSS and FIPS 140-3 constrain which algorithms and modules are acceptable. Validated modules may be required even when a different library would be technically stronger.
- Testing. Unit-test the failure paths, not just successful decryption. Add a regression test that asserts a fixed nonce is never used, and fuzz parsers that handle ciphertext to catch crashes and information leaks.

---

## References

- [Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html) — OWASP Cheat Sheet Series. Accessed 2026-11-23.
- [Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP Cheat Sheet Series. Accessed 2026-11-23.
- [NIST Special Publication 800-38D: Galois/Counter Mode (GCM)](https://doi.org/10.6028/NIST.SP.800-38D) — NIST, November 2007. Accessed 2026-11-23.
- [RFC 8439: ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc8439) — IETF, June 2018. Accessed 2026-11-23.
- [RFC 9106: Argon2 Memory-Hard Function for Password Hashing](https://www.rfc-editor.org/rfc/rfc9106) — IETF, September 2021. Accessed 2026-11-23.
- [Python `cryptography` documentation: Symmetric Encryption](https://cryptography.io/en/latest/hazmat/primitives/symmetric-encryption/) — Python Cryptographic Authority, current version. Accessed 2026-11-23.
- [Django documentation: Password management](https://docs.djangoproject.com/en/stable/topics/auth/passwords/) — Django Software Foundation, current stable version. Accessed 2026-11-23.
