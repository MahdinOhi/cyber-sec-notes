---
title: Key Wrapping
aliases:
  - AES Key Wrap
  - Key Encryption Key
tags:
  - cryptography
  - key-management
  - encryption
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Key Wrapping

> [!info]+ Key idea
>
> Key wrapping encrypts one key with another so a secret can be stored or transported safely. It differs from ordinary encryption because it must also detect any modification of the protected key.

## Introduction and purpose

Key wrapping is the encryption of keying material under a key-encryption key (KEK). It is used when a key must be stored outside its protected boundary or sent to another authorised party; see [[Key-Storage]] and [[Key-Distribution]]. It is also the mechanism that makes [[Envelope-Encryption]] practical.

Ordinary encryption with a mode such as CBC does not automatically protect against modification, and a modified key can be dangerous: a one-bit change may produce a valid-looking but wrong key that silently corrupts data or, worse, a key that an attacker can exploit. For that reason, standards define dedicated key-wrap algorithms that provide both confidentiality and integrity in one primitive.

The two main standards are RFC 3394, the AES Key Wrap Algorithm, and RFC 5649, which adds support for key lengths that are not multiples of 64 bits. Both are approved in NIST SP 800-38F.

## The complete key lifecycle in context

Wrapping is a protection technique used across several lifecycle stages, especially storage, distribution, and backup.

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
    I --> K["11 Revoke: emergency invalidation"]
    I --> J["10 Archive or escrow: recovery of old data only"]
    K --> L["12 Destroy: cryptographically erase all copies"]
    J --> L
    L --> A
```

Whenever a key crosses a boundary in this diagram, wrapping is the usual way to keep it secret. The KEK itself must be protected by a stronger or equal boundary, typically hardware; see [[Hardware-Security-Modules]].

## How wrapping failures defeat strong algorithms

A key that is wrapped incorrectly is exposed just as surely as one written in plaintext. Failure patterns include:

- Using a mode that encrypts but does not authenticate, so an attacker can modify the wrapped key without detection.
- Using a KEK derived from a weak password, allowing offline guessing of the wrapped secret.
- Storing the KEK in the same file or directory as the wrapped key.
- Reusing a KEK for both key wrapping and bulk data encryption, which violates [[Key-Separation]].
- Treating a wrap error as a recoverable warning and falling back to a plaintext key.

The wrapped key may look like random bytes, but if the integrity check is absent or the KEK is guessable, the protection is illusory.

## How AES Key Wrap works

RFC 3394 treats the key to be wrapped as a sequence of 64-bit blocks, $A_1$ through $A_n$, with an integrity check value placed in an initial register $A_0$. The algorithm performs six rounds of AES encryption in ECB-like fashion over concatenated values, mixing the register with a counter at each step. It is deliberately not a plain mode of operation: the feedback structure binds every block to every other, so a change to any ciphertext block corrupts the integrity check with overwhelming probability.

The output is eight bytes longer than the input, and unwrapping checks that the recovered integrity value matches the expected constant. If it does not, the operation fails and no key is returned.

RFC 5649 extends the construction with a padding mechanism and an alternative initial value, allowing key lengths from one byte upward. It is the better choice for arbitrary-length secrets.

NIST SP 800-38F approves both algorithms and specifies that the KEK must have a security strength at least equal to the key being wrapped.

## Practical procedure with code

The example wraps keys of two different lengths using the two standards, then demonstrates integrity failure on modification.

```python
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from cryptography.hazmat.primitives.keywrap import aes_key_wrap, aes_key_unwrap, aes_key_wrap_with_padding, aes_key_unwrap_with_padding
import binascii

KEK = AESGCM.generate_key(bit_length=256)

# A 128-bit key, valid for RFC 3394.
key128 = AESGCM.generate_key(bit_length=128)
wrapped = aes_key_wrap(KEK, key128)
print("RFC 3394 input/output bytes:", len(key128), len(wrapped))
assert aes_key_unwrap(KEK, wrapped) == key128

# A 20-byte secret, which needs RFC 5649 padding.
secret20 = AESGCM.generate_key(bit_length=160)
padded = aes_key_wrap_with_padding(KEK, secret20)
print("RFC 5649 input/output bytes:", len(secret20), len(padded))
assert aes_key_unwrap_with_padding(KEK, padded) == secret20

print("wrapped sample (hex prefix):", binascii.hexlify(wrapped[:8]).decode())
```

The eight-byte expansion in the RFC 3394 case is the integrity value. The RFC 5649 output is rounded up to a multiple of eight bytes and carries both a length indicator and the integrity value.

A tamper check should always be part of the test:

```python
tampered = bytearray(wrapped)
tampered[-1] ^= 1
try:
    aes_key_unwrap(KEK, bytes(tampered))
    print("ERROR: tampered key accepted")
except Exception as exc:
    print("tampered wrap rejected:", type(exc).__name__)
```

OpenSSL CLI alternatives exist through the `openssl enc` family, but the dedicated Python functions are clearer for learning because they enforce the standard's checks automatically.

## Verification

A wrapping implementation is verified by four checks. First, unwrap returns the exact original key. Second, the wrapped output is at least eight bytes longer than the input. Third, a wrong KEK fails. Fourth, a single-bit change to the wrapped bytes fails. Official test vectors for the algorithms are published by NIST as part of its algorithm validation programme; see [[Official-Test-Vectors]] for the method of using them.

## Security analysis

The KEK is the root of the wrapping operation. Use a key of equal or greater strength, store it in a stronger boundary, and never reuse it for another purpose. Give each wrapped key a label and a key identifier so the correct KEK can be selected at unwrap time.

Wrapping does not provide forward secrecy. If a KEK is recorded by an attacker today and the wrapped key is captured today, the attacker can unwrap it later. For transported keys this risk is usually acceptable because wrapped keys are short-lived; for long-term storage it is a reason to rotate the KEK and rewrap periodically.

## Common errors and troubleshooting

- An unwrap fails with an integrity error: wrong KEK, corrupted bytes, or mixing RFC 3394 with RFC 5649.
- A key length is not a multiple of eight bytes. Use RFC 5649 rather than trying to pad manually.
- A wrapped key works in one library but not another because of differing conventions for the padding algorithm; confirm the standard version.
- A fallback path writes the plaintext key when wrapping fails. Remove that path.

## Summary

Key wrapping encrypts a key under a KEK while detecting any modification. Use RFC 3394 for 64-bit-multiple keys and RFC 5649 for arbitrary lengths, protect the KEK more strongly than the wrapped data, and always treat an integrity failure as fatal. Wrapping is the mechanism that makes secure storage, distribution, and envelope encryption workable.

## References

- [RFC 3394: Advanced Encryption Standard (AES) Key Wrap Algorithm](https://www.rfc-editor.org/rfc/rfc3394) — IETF, 2002. Accessed 2026-11-24.
- [RFC 5649: Advanced Encryption Standard (AES) Key Wrap with Padding Algorithm](https://www.rfc-editor.org/rfc/rfc5649) — IETF, 2009. Accessed 2026-11-24.
- [NIST SP 800-38F: Recommendation for Block Cipher Modes of Operation: Methods for Key Wrapping](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-38F.pdf) — National Institute of Standards and Technology, December 2012. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management, Part 1: General](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — National Institute of Standards and Technology, May 2020. Accessed 2026-11-24.
- [Python cryptography key wrapping documentation](https://cryptography.io/en/latest/hazmat/primitives/keywrap/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
