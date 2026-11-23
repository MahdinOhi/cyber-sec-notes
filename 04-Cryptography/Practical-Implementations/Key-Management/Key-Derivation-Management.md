---
title: Key Derivation Management
aliases:
  - Managing Derived Keys
  - KDF Key Hierarchy
tags:
  - cryptography
  - key-management
  - kdf
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Key Derivation Management

> [!info]+ Key idea
>
> A key derivation function turns one high-entropy secret into many context-specific keys. Managing that hierarchy means controlling the inputs, the labels, and the lifetime of every derived key.

## Introduction and purpose

Key derivation management is the discipline of creating and tracking keys produced by a key derivation function (KDF). A KDF is a deterministic algorithm that maps a secret input, called keying material, plus public context values into output keying material. Because the output is deterministic, the same inputs always give the same key, which is exactly what protocols need when two parties must independently compute a shared session key.

The core management insight is that a derived key inherits its strength from the input secret. A KDF cannot create entropy; it can only stretch and separate what already exists. If the master secret has 128 bits of entropy, no derived key can have more than 128 bits of effective strength.

This note builds on [[Key-Derivation-Functions]] and [[HKDF]] concepts from Module 4 and on the NIST SP 800-108 family of derivation functions, and it supports [[Key-Separation]] and [[Envelope-Encryption]] in this module.

## The complete key lifecycle in context

Derived keys follow the same lifecycle as generated keys, but they add a parent-child relationship that must be recorded.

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

For derived keys, stage 2 is split between generating the root secret and running the KDF. Stage 3 must record the derivation path: the parent identifier, the algorithm, the label, and the context. Without that record, a derived key cannot be independently regenerated after a crash.

## How failures defeat strong algorithms

Common derivation failures make strong ciphers irrelevant:

- Using a KDF with a low-entropy password as input. The output looks random but is guessable offline. Password-based KDFs such as Argon2id are required in that case; see [[Argon2]].
- Using the same input and label to derive keys for two different purposes. The keys are identical, so a key intended for encryption can be used as a MAC key, breaking [[Key-Separation]].
- Deriving keys without a salt or context string, so identical master secrets in different deployments produce identical keys.
- Treating derived keys as independent when they are not. Compromise of the parent secret reveals every child.
- Reusing a nonce or counter value in a KDF that relies on it, producing duplicate outputs.

In each case the AES or ChaCha20 layer is sound; the hierarchy feeding it is broken.

## KDF families and their management rules

HKDF, defined in RFC 5869, has two stages: extract and expand. Extract compresses the input keying material and salt into a pseudorandom key; expand derives labelled outputs. HKDF is appropriate when the input is already high-entropy, such as a Diffie-Hellman shared secret.

NIST SP 800-108 defines KDFs using pseudorandom functions in counter mode, feedback mode, and double-pipeline mode. It specifies a fixed input structure that includes a label and context, which is exactly the metadata management needs.

Password-based KDFs such as PBKDF2, scrypt, and Argon2id are for low-entropy inputs. They add computational and memory cost to slow guessing. Management of their parameters (iteration count, memory size, parallelism, salt) is part of the key's metadata, because changing a parameter changes the derived key.

The following properties should be recorded for every derived key:

- Parent secret identifier and derivation algorithm with version.
- Label and context string, including protocol name and direction of traffic.
- Salt or nonce value if used.
- Output length and intended purpose.
- Cryptoperiod and rotation relationship to the parent.

## Practical procedure with code

The example derives separate encryption and authentication keys from one locally generated master secret using HKDF with domain separation.

```python
from cryptography.hazmat.primitives.kdf.hkdf import HKDF
from cryptography.hazmat.primitives import hashes
import secrets

# A high-entropy master secret, for example from a Diffie-Hellman exchange.
master = secrets.token_bytes(32)
salt = secrets.token_bytes(16)
info_enc = b"lab-v1/encryption/client-to-server"
info_mac = b"lab-v1/authentication/client-to-server"

def derive(info: bytes, length: int = 32) -> bytes:
    return HKDF(
        algorithm=hashes.SHA256(),
        length=length,
        salt=salt,
        info=info,
    ).derive(master)

enc_key = derive(info_enc)
mac_key = derive(info_mac)

print("encryption key prefix:", enc_key.hex()[:16])
print("authentication key prefix:", mac_key.hex()[:16])
assert enc_key != mac_key
```

The different `info` strings are the domain separation. Changing one byte changes the output key completely because HKDF's expand stage hashes the label into each output block. Reusing the same label would produce identical keys.

A password-based derivation for comparison uses Argon2id, which is designed for low-entropy inputs:

```python
from argon2.low_level import hash_secret_raw, Type

password = b"lab-password-only-123"
pwd_salt = secrets.token_bytes(16)
pwd_key = hash_secret_raw(
    secret=password,
    salt=pwd_salt,
    time_cost=3,
    memory_cost=65536,
    parallelism=2,
    hash_len=32,
    type=Type.ID,
)
print("derived password key prefix:", pwd_key.hex()[:16])
```

The parameters (time cost 3, 64 MiB memory, parallelism 2) are illustrative lab values. Production parameters should follow current OWASP or RFC 9106 guidance and be tuned to the deployment hardware. The salt is not secret but must be unique per password.

## Verification

Verify determinism and separation. Deriving twice with the same inputs must give the same output. Deriving with a different label must give a different output. Deriving with a different salt must give a different output. These are compact assertions suitable for [[Known-Answer-Tests]] once official vectors are added.

```python
assert derive(info_enc) == enc_key
assert derive(b"lab-v1/encryption/server-to-client") != enc_key
```

## Security analysis

The master secret is the root of trust. Deriving ten keys from it does not create ten independent secrets; it creates ten keys that all fail together if the root leaks. Mitigate this by limiting how widely a root is used, by rotating roots on a schedule, and by deriving short-lived session keys so that compromise of a session key does not expose the root.

Use explicit, versioned labels. A label such as `v1/encryption/client-to-server` survives protocol changes better than a bare string. Record the KDF version because migrating from one KDF to another changes every derived key.

## Common errors and troubleshooting

- Two systems derive different keys despite sharing a secret. Compare the salt, label, context, output length, and hash algorithm byte for byte.
- A derived key works for encryption but fails authentication. The two purposes need distinct labels, not one key reused.
- Argon2id derivation is too slow in production. Tune parameters within the guidance of RFC 9106 rather than removing memory hardness.
- A key cannot be regenerated after a restart. Persist the derivation metadata alongside the key identifier.

## Summary

Key derivation turns one strong secret into many labelled keys, but it cannot manufacture entropy. Manage the parent secret, record labels and context, separate purposes with domain separation, and choose a KDF appropriate to the input strength. Strong AES with keys derived from a weak source or reused labels is no stronger than the weakest part of the hierarchy.

## References

- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869) — IETF, 2010. Accessed 2026-11-24.
- [NIST SP 800-108 Rev. 1: Recommendation for Key Derivation Using Pseudorandom Functions](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-108r1.pdf) — National Institute of Standards and Technology, May 2022. Accessed 2026-11-24.
- [NIST SP 800-56C Rev. 2: Recommendation for Key-Derivation Methods in Key-Establishment Schemes](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Cr2.pdf) — National Institute of Standards and Technology, January 2020. Accessed 2026-11-24.
- [RFC 9106: Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications](https://www.rfc-editor.org/rfc/rfc9106) — IETF, 2021. Accessed 2026-11-24.
- [Python cryptography HKDF documentation](https://cryptography.io/en/latest/hazmat/primitives/kdf/hkdf/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
