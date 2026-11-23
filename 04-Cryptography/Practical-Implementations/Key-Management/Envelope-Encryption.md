---
title: Envelope Encryption
aliases:
  - Hybrid File Encryption
  - Data Key and Master Key Pattern
tags:
  - cryptography
  - key-management
  - encryption
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Envelope Encryption

> [!info]+ Key idea
>
> Envelope encryption encrypts data with a fresh data key and then encrypts that small key with a long-lived master key, so rotating protection requires rewrapping a tiny key instead of re-encrypting everything.

## Introduction and purpose

Envelope encryption is a construction that separates bulk data encryption from key protection. A new symmetric data key (DK) is generated for each file, message, or record. The data is encrypted with the DK using an authenticated mode such as AES-GCM. The DK is then encrypted, or wrapped, under a key-encryption key (KEK) that is held in a stronger store such as an HSM or cloud KMS. The wrapped DK is stored alongside the ciphertext.

The name comes from the image of a letter inside an envelope: the message is protected by its own key, and that key is placed inside a sealed wrapper that only the KEK holder can open.

This pattern is the standard design in cloud storage, database encryption, and key management services. It makes rotation cheap, supports per-object access control, and limits the amount of data encrypted under any single key.

## The complete key lifecycle in context

Envelope encryption spans stages 2 through 6 of the lifecycle for both the data key and the master key.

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

For each object, a fresh DK is generated and used once, then wrapped and stored. The KEK is long-lived and follows the full lifecycle including rotation and destruction. Keeping the two lifetimes separate is the main benefit of the design.

## How failures defeat strong algorithms

Envelope encryption is only as strong as its weakest layer. Failure patterns include:

- Reusing the same DK for many objects. This removes the per-object isolation and multiplies nonce-management risk; see [[Nonce-Reuse-Symmetric]].
- Storing the DK next to the wrapped DK with the same access controls, so an attacker who reads the object reads both.
- Wrapping the DK with a KEK derived from a weak password, making offline guessing possible.
- Rotating the KEK without rewrapping the DKs, so old KEKs must be kept forever.
- Omitting authentication of the ciphertext, leaving the data malleable; see [[Authenticated-Encryption]].

In every case AES itself behaves correctly while the system around it fails.

## Structure of an encrypted object

A typical envelope-encrypted blob has four parts:

- A header with a format version and the KEK identifier.
- The wrapped data key.
- The nonce used with the data key.
- The ciphertext and authentication tag produced by the AEAD algorithm.

The header must be authenticated as associated data, or an attacker could swap a KEK identifier and cause confusion. Many designs bind the header to the AEAD computation by passing it as additional authenticated data (AAD).

The mathematics of the two layers is straightforward:

\[
C = \text{AEAD}_{\text{DK}}(\text{nonce}, P, \text{header})
\]

\[
W = \text{Wrap}_{\text{KEK}}(\text{DK})
\]

Decryption reverses the order: unwrap $W$ with the KEK to obtain DK, then decrypt $C$ with DK. The security of the data is the minimum of the two layers, which is why the KEK is stored in the stronger boundary.

## Practical procedure with code

The example below encrypts a local file using AES-GCM with a fresh data key and wraps that key under a locally held KEK using AES Key Wrap. All keys are generated locally for the lab.

```python
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from cryptography.hazmat.primitives.keywrap import aes_key_wrap, aes_key_unwrap
import os, struct

KEK = AESGCM.generate_key(bit_length=256)
KEK_ID = 7

def seal(plaintext: bytes) -> bytes:
    dk = AESGCM.generate_key(bit_length=256)
    nonce = os.urandom(12)
    header = struct.pack(">BI", 1, KEK_ID)
    ct = AESGCM(dk).encrypt(nonce, plaintext, header)
    wrapped = aes_key_wrap(KEK, dk)
    return header + struct.pack(">H", len(wrapped)) + wrapped + nonce + ct

def open_blob(blob: bytes) -> bytes:
    version, kek_id = struct.unpack(">BI", blob[:5])
    assert version == 1 and kek_id == KEK_ID
    wlen = struct.unpack(">H", blob[5:7])[0]
    wrapped = blob[7:7 + wlen]
    nonce = blob[7 + wlen:19 + wlen]
    ct = blob[19 + wlen:]
    dk = aes_key_unwrap(KEK, wrapped)
    header = blob[:5]
    return AESGCM(dk).decrypt(nonce, ct, header)

message = b"lab record: intentionally dummy content"
blob = seal(message)
print("blob length:", len(blob))
print("round trip ok:", open_blob(blob) == message)
```

The header is passed as AAD so that changing the KEK identifier or version invalidates the authentication tag. The wrapped key is only 40 bytes for a 32-byte DK, which is what makes KEK rotation inexpensive.

Rotating the KEK now means rewrapping the small DK rather than re-encrypting the data:

```python
NEW_KEK = AESGCM.generate_key(bit_length=256)
NEW_KEK_ID = 8
wlen = struct.unpack(">H", blob[5:7])[0]
old_wrapped = blob[7:7 + wlen]
dk = aes_key_unwrap(KEK, old_wrapped)
new_wrapped = aes_key_wrap(NEW_KEK, dk)
new_header = struct.pack(">BI", 1, NEW_KEK_ID)
rewrapped = new_header + struct.pack(">H", len(new_wrapped)) + new_wrapped + blob[7 + wlen:]
```

Note that the ciphertext and nonce are unchanged: the data key is the same, only its wrapper changed.

## Verification

Test four properties. First, a sealed blob decrypts to the original plaintext. Second, modifying any byte in the header or ciphertext causes an authentication failure. Third, a blob cannot be unwrapped with the wrong KEK. Fourth, after rewrapping, the new KEK opens the blob and the old one no longer does. These are the round-trip and negative-test patterns developed in [[Round-Trip-Tests]] and [[Authentication-Failure-Tests]].

## Security analysis

The main benefit of envelope encryption is operational: per-object data keys limit exposure, and KEK rotation is fast. Its main risk is metadata mismanagement. If the KEK identifier is wrong or the format version changes without a migration path, data becomes unreadable. Always authenticate the header and keep a registry of KEK identifiers.

Use a cryptographically secure source for every data key, and ensure the KEK is at least as strong as the DK. Store the KEK in hardware or a managed service where policy permits. Never write the unwrapped DK to a log or a temporary file.

## Common errors and troubleshooting

- Decryption fails after rewrapping because the header was not updated with the new KEK identifier.
- A blob from another system fails because the header format or AAD convention differs. Record the format version and document the AAD bytes exactly.
- Key-wrap errors indicate a wrong KEK or corrupted wrapped bytes; both should be treated as failures, never ignored.
- Reusing one DK for a whole directory removes the isolation that makes the pattern useful.

## Summary

Envelope encryption uses a fresh data key per object and a long-lived wrapping key to protect those data keys. It limits exposure, enables cheap rotation, and fits hardware-backed key stores. The design works only when data keys are unique, the header is authenticated, and the wrapping key is protected more strongly than the data it indirectly protects.

## References

- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management, Part 1: General](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — National Institute of Standards and Technology, May 2020. Accessed 2026-11-24.
- [RFC 3394: Advanced Encryption Standard (AES) Key Wrap Algorithm](https://www.rfc-editor.org/rfc/rfc3394) — IETF, 2002. Accessed 2026-11-24.
- [NIST SP 800-38D: Galois/Counter Mode and GMAC](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-38D.pdf) — National Institute of Standards and Technology, November 2007. Accessed 2026-11-24.
- [Python cryptography key wrapping documentation](https://cryptography.io/en/latest/hazmat/primitives/keywrap/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [Python cryptography AEAD documentation](https://cryptography.io/en/latest/hazmat/primitives/aead/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
