---
title: Key Rotation
aliases:
  - Cryptographic Key Rotation
  - Scheduled Key Replacement
tags:
  - cryptography
  - key-management
  - lifecycle
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Key Rotation

> [!info]+ Key idea
>
> Keys wear out through use and through time. Rotation replaces an active key with a fresh one on a planned schedule, limiting how much data any single key protects and how much damage a compromise can cause.

## Introduction and purpose

Key rotation is the planned replacement of a key at the end of its cryptoperiod, which is the time span during which a key is authorised for use. Rotation is not the same as revocation: rotation is orderly and scheduled, while revocation is an emergency response to suspected compromise; see [[Key-Revocation]]. It is also distinct from expiration, which is the point at which a key stops being valid; see [[Key-Expiration]].

The reasons for rotation are practical. A key used to encrypt enormous amounts of data gives an attacker more ciphertext to analyse, more opportunities to obtain a known plaintext, and a larger blast radius if it leaks. Compliance standards such as PCI DSS and NIST guidance require defined cryptoperiods for exactly these reasons. In authenticated encryption with a fixed key, reuse also raises nonce-management risk: the more messages encrypted under one key, the more carefully nonces must be unique.

## The complete key lifecycle in context

Rotation is stage 7 in the lifecycle, where the decision is made to replace the active key.

```mermaid
flowchart TD
    A["1 Plan and policy: algorithm, key size, lifetime"] --> B["2 Generate: unpredictable random keying material"]
    B --> C["3 Register and label: owner, purpose, ID, dates"]
    C --> D["4 Distribute and install: secure channel to authorised entity"]
    D --> E["5 Store and protect: secrets inside a trust boundary"]
    E --> F["6 Use: encrypt, decrypt, sign, verify, derive"]
    F --> G{"7 Rotate: replace at end of crypto period"}
    G -->|"still valid"| F
    G -->|"new key active"| H["8 Retire old key from new operations"]
    H --> I["9 Expire: reach end of lifetime"]
    I --> J["10 Archive or escrow: recovery of old data only"]
    I --> K["11 Revoke: emergency invalidation"]
    K --> L["12 Destroy: cryptographically erase all copies"]
    J --> L
    L --> A
```

The loop from stage 7 back to stage 6 is important. Rotation does not immediately delete the old key. There is usually an overlap period in which new encryptions use the new key while decryptions with the old key must still work. Handling that overlap is the main engineering challenge of rotation.

## How rotation failures defeat strong algorithms

A system that never rotates a key concentrates risk indefinitely. If an attacker steals the key today, all past and all future data protected by it is exposed. Rotation limits the window, but only if it is done correctly.

Common failures include:

- Replacing the key everywhere at once while old ciphertext still exists, making archived data unreadable.
- Rotating the encryption key but leaving the key-encryption key unchanged for years, so the wrapping layer remains the weak point.
- Using a version identifier that is not stored with the ciphertext, so decryption cannot tell which key to use.
- Generating the "new" key from the old key with a weak transformation, so compromise of one reveals the other.
- Silently reusing an old nonce with the same key after a rotation-and-rollback cycle, which breaks AES-GCM authentication properties; see [[Nonce-Reuse-Demonstration]].

Each of these leaves the algorithm intact while destroying the protection rotation was meant to provide.

## Rotation models

There are several established patterns.

Scheduled rotation uses a fixed cryptoperiod, such as 90 days for a data-encryption key or one to three years for a signing key. The schedule appears in policy and is enforced by automation.

Usage-based rotation triggers after a threshold, for example after $2^{32}$ encryptions with a GCM key or after a certain volume of data. NIST SP 800-38D limits the number of invocations with a single key and nonce pair.

Versioned keys are the standard implementation technique. Each key has an identifier, and every ciphertext carries that identifier in a header. Decryption looks up the correct key by version. This enables a smooth overlap: new writes use the latest version, old reads use their recorded version.

Envelope encryption makes rotation cheap. Data is encrypted with a randomly generated data key, and that data key is wrapped by a master key. Rotating the master key only requires rewrapping the data keys, not re-encrypting all the data; see [[Envelope-Encryption]].

Asymmetric keys used for signatures are rotated by publishing the new public key while keeping the old one available for verification until all old signatures expire. This is how certificate chains and code-signing programmes operate.

## Practical procedure with code

The example below implements versioned rotation for local AES-GCM file encryption. It writes a header containing a key version, then the nonce and ciphertext. Both keys are generated locally and labelled with dummy identifiers.

```python
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from cryptography.hazmat.primitives import hashes
import hashlib, os, struct

# Lab key ring: version 1 is active, version 2 will replace it.
keyring = {
    1: AESGCM.generate_key(bit_length=256),
    2: AESGCM.generate_key(bit_length=256),
}
active_version = 1

def encrypt(message: bytes, version: int) -> bytes:
    nonce = os.urandom(12)
    ct = AESGCM(keyring[version]).encrypt(nonce, message, None)
    return struct.pack(">I", version) + nonce + ct

def decrypt(blob: bytes) -> bytes:
    version = struct.unpack(">I", blob[:4])[0]
    nonce, ct = blob[4:16], blob[16:]
    return AESGCM(keyring[version]).decrypt(nonce, ct, None)

old_blob = encrypt(b"encrypted before rotation", active_version)
print("old blob key version:", struct.unpack(">I", old_blob[:4])[0])

active_version = 2
new_blob = encrypt(b"encrypted after rotation", active_version)
print("new blob key version:", struct.unpack(">I", new_blob[:4])[0])
print("old still readable:", decrypt(old_blob).decode())
print("new readable:", decrypt(new_blob).decode())
```

The header is four bytes in big-endian order. Storing the version with the data is what makes rotation possible without breaking old records. The nonce is freshly random for each message; with a new key, nonce reuse across the two versions is harmless, but within one version it is not.

A rotation step in a real system also rewraps stored data keys:

```python
from cryptography.hazmat.primitives.keywrap import aes_key_wrap, aes_key_unwrap

old_master = keyring[1]
new_master = keyring[2]
stored_wrapped_dk = aes_key_wrap(old_master, keyring[2][:16])
dk = aes_key_unwrap(old_master, stored_wrapped_dk)
rewrapped = aes_key_wrap(new_master, dk)
assert aes_key_unwrap(new_master, rewrapped) == dk
print("data key rewrapped without re-encrypting data")
```

## Verification

Test four things after a rotation. First, a message encrypted with the old key still decrypts. Second, a new message uses the new version number. Third, the old key is no longer accepted for new encryption. Fourth, rewrapped data keys are recoverable with the new master but not with the old one. Each check is an assertion in a small test file, which fits the pattern of [[Round-Trip-Tests]] and [[Negative-Tests]].

## Security analysis

Rotation reduces exposure but introduces operational risk. The main controls are automation, inventory, and overlap management. Every key must have a recorded owner, purpose, creation time, and scheduled rotation time. Automation should alert before the deadline, perform the rotation, and verify that new writes use the new key.

Limit the damage of a compromised key by rotating the key-encryption key as well as data keys, and by keeping different keys for different environments. Development, testing, and production must never share a key. After rotation, destroy the old key only when all data protected by it has been re-encrypted or is no longer needed; see [[Key-Destruction]] and [[Key-Backup]].

## Common errors and troubleshooting

- Old data fails to decrypt after rotation: the version header is missing, corrupted, or the old key was deleted too early.
- New data still uses the old version: configuration caching or a stale deployment; confirm the active version at runtime.
- Rewrapped keys fail to unwrap: wrong master key or a key-wrap algorithm mismatch.
- Rotation appears to succeed but nothing changed: the code may be generating keys without updating the active-version pointer.

## Summary

Rotation replaces keys on a planned schedule to limit exposure and satisfy policy. The practical requirements are version identifiers stored with ciphertext, an overlap period for old data, automation, and destruction of the old key only after it is truly obsolete. Done well, rotation caps the damage of a leak; done badly, it either breaks old data or changes nothing.

## References

- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management, Part 1: General](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — National Institute of Standards and Technology, May 2020. Accessed 2026-11-24.
- [NIST SP 800-38D: Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode and GMAC](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-38D.pdf) — National Institute of Standards and Technology, November 2007. Accessed 2026-11-24.
- [RFC 3394: Advanced Encryption Standard (AES) Key Wrap Algorithm](https://www.rfc-editor.org/rfc/rfc3394) — IETF, 2002. Accessed 2026-11-24.
- [PCI DSS v4.0.1](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council, 2024. Accessed 2026-11-24.
- [Python cryptography AESGCM documentation](https://cryptography.io/en/latest/hazmat/primitives/aead/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
