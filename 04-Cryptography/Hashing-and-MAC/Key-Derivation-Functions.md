---
title: Key Derivation Functions
aliases:
  - KDF
  - Key Derivation
tags:
  - cryptography
  - kdf
  - key-management
  - hashing
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Key Derivation Functions

> [!info]+ Key idea
>
> A key derivation function turns a source secret into one or more cryptographically strong keys of the required lengths. KDFs split into two families: fast extract-and-expand KDFs for high-entropy secrets, such as HKDF, and deliberately slow password KDFs, such as PBKDF2, scrypt, and Argon2.

Cryptographic protocols rarely use a shared secret directly. A Diffie-Hellman exchange produces a group element; a password produces a guessable string; a master key may need to yield separate keys for encryption, authentication, and initialisation vectors. A key derivation function (KDF) performs this transformation. It takes a source secret and public context, and produces output keying material suitable for specific algorithms.

This note is the map of the KDF landscape. It explains the security goals, the two major families, the designs in common use, and the rules for domain separation and parameter choice. [[HKDF]] covers the high-entropy case in detail, while [[PBKDF2]], [[scrypt]], [[Argon2]], [[Argon2id]], and [[Password-Hashing]] cover the password case. [[Keyed-Hashing]] explains why HMAC is the usual building block.

## What a KDF must achieve

A KDF takes an input secret $S$, public parameters such as a salt and context string, and a requested output length $L$, then produces output $K$:

$$
K = \operatorname{KDF}(S,\ \text{salt},\ \text{context},\ L)
$$

The security requirements depend on the setting, but several are common.

The output should be pseudorandom: to an observer who does not know $S$, it should be indistinguishable from random bytes of the same length.

The output should be bound to context. Deriving a key for encryption and a key for authentication from the same $S$ must yield different, independent values. This is called key separation or domain separation.

The function should handle the actual entropy of the input honestly. It cannot create entropy that is not present. If $S$ is a low-entropy password, the KDF can only slow down an attacker; it cannot make the result strong.

The function should be deterministic. Given the same inputs, it must produce the same output, because the other party must be able to derive the same key.

Some KDFs also need to be slow and memory-hard. That requirement belongs specifically to password KDFs.

## Two families with different goals

The most important distinction in KDF selection is the entropy of the input secret.

High-entropy inputs come from cryptographic random generators, key exchanges, or previous keys. A 256-bit ECDH shared value has about 256 bits of uncertainty. An attacker cannot enumerate it. The KDF's job is to reshape and label this secret efficiently. Speed is desirable. HKDF is the standard choice.

Low-entropy inputs are passwords or passphrases chosen by humans. A typical password may have 20 to 50 bits of entropy. An attacker who sees derived material can enumerate guesses offline. The KDF's job is to make each guess expensive. Speed is harmful. PBKDF2, scrypt, bcrypt, and Argon2 are the choices.

Using the wrong family is a serious error. HKDF applied to a password gives an attacker billions of guesses per second. Argon2 applied to an ECDH secret wastes time and memory without improving security.

## The extract-and-expand paradigm

HKDF formalises a two-stage design that is now used widely.

The extract stage compresses the input secret and an optional salt into a short pseudorandom key:

$$
PRK = \operatorname{HMAC}(salt,\ IKM)
$$

The expand stage stretches the $PRK$ into labelled outputs:

$$
OKM = \operatorname{HMAC}(PRK,\ info \parallel \text{counter})
$$

The benefit is that one high-entropy input can produce many independent keys, each bound to a purpose through the $info$ string. TLS 1.3 derives its entire key schedule this way. [[HKDF]] gives the exact formulas and code.

Extract-and-expand is not appropriate for passwords, because the extract step is fast and offers no guessing resistance. Password KDFs use iteration or memory-hard loops instead.

## Password KDFs

PBKDF2 (RFC 8018) iterates HMAC and XORs the iteration outputs. It is standardised and FIPS-friendly but uses little memory. [[PBKDF2]] explains the formula and current iteration guidance.

bcrypt derives from the Blowfish key schedule and is now considered legacy because of its 72-byte input limit and small memory footprint. [[bcrypt]] covers it.

scrypt (RFC 7914) uses the ROMix construction to force large memory use. [[scrypt]] describes its $N$, $r$, and $p$ parameters.

Argon2id (RFC 9106) combines data-independent and data-dependent memory access and is the recommended modern choice. [[Argon2]] and [[Argon2id]] explain the internals and parameters.

All password KDFs must be used with a unique random salt per password. The salt prevents amortisation of guessing effort across accounts and defeats precomputed tables; see [[Salt]]. A pepper may be added as a server-side secret; see [[Pepper]]. Work factors must be tuned from current guidance and measured performance; see [[Work-Factors]].

## Key separation and domain separation

Deriving several keys from one master secret is routine, but it must be done carefully. Reusing the same key for two purposes can turn a secure algorithm into an insecure one. For example, a key used both for CBC encryption and for CBC-MAC creation enables forgery.

Domain separation means including a unique label in the KDF input for each purpose:

$$
K_{\text{enc}} = \operatorname{KDF}(S,\ \text{"encryption key"}),\qquad
K_{\text{mac}} = \operatorname{KDF}(S,\ \text{"MAC key"})
$$

Even if the labels differ only by a few bytes, HMAC's pseudorandomness makes the outputs independent. TLS 1.3 uses longer structured labels that include the protocol version and transcript hash, which also binds keys to the exact handshake.

The same principle applies beyond KDFs. MAC inputs should include protocol identifiers, and hash-based signatures hash a domain-separation prefix before the message. [[Keyed-Hashing-Mistakes]] lists failures caused by missing separation.

## KDFs versus hashes and MACs

The three primitives look similar from the outside but serve different purposes.

A hash function maps arbitrary data to a fixed-length digest. It is public and fast. It provides integrity against accidents but not authentication.

A MAC maps a message and a secret key to a tag. It is fast and provides authentication and integrity for messages. Verification is part of its interface.

A KDF maps a secret to output keys. It has no verification step. Its output is meant to be consumed by another algorithm, not compared directly. Password KDFs are deliberately slow.

The primitives are related. HMAC is a MAC that serves as the internal PRF of PBKDF2 and HKDF. KMAC, defined for SHA-3 in NIST SP 800-185, is a keyed hash that can also act as a KDF. Argon2 uses BLAKE2b internally. [[HMAC]] and [[Keyed-Hashing]] make these relationships explicit.

## Entropy and output length

A KDF cannot increase entropy. If the input has 40 bits of uncertainty, no output can have more than 40 bits of effective security against exhaustive search, though it may look statistically random. This is why password strength remains important even with a strong KDF.

Output length should match the consuming algorithm. AES-256 needs 32 bytes. ChaCha20 needs 32 bytes. HMAC-SHA-256 can use a 32-byte key. Deriving much more than the input entropy does not add security, but it is harmless and sometimes convenient for key hierarchies.

For password verifiers, 256-bit output is standard. For key encryption keys, the length follows the cipher.

## Selecting a KDF

The decision process is straightforward.

If the input is a high-entropy secret from a key exchange, random generator, or key hierarchy, use HKDF with SHA-256 or SHA-384 and distinct `info` labels.

If the input is a password and the output will be stored as a verifier, use Argon2id with tuned parameters. Use scrypt if Argon2id is unavailable. Use PBKDF2 when compliance demands a FIPS-validated implementation. Do not use bcrypt for new systems.

If the input is a password and the output will encrypt data, use the same password KDF family with parameters appropriate for the device, and derive both the encryption key and any authentication key through separate outputs or labels.

If a key is needed for a specific protocol, follow that protocol's specification rather than inventing a derivation. TLS, SSH, Signal, and IPsec all define their own key schedules.

## Implementation example

The following shows both families in one place.

```python
# Objective: derive keys from a high-entropy secret and from a password.
# Dependencies: pip install cryptography argon2-cffi, Python 3.11+

import os
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.kdf.hkdf import HKDF
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC
from argon2.low_level import hash_secret_raw, Type

# High-entropy input: HKDF is fast and appropriate.
ikm = os.urandom(32)
key = HKDF(algorithm=hashes.SHA256(), length=32,
           salt=os.urandom(16), info=b"session key v1").derive(ikm)

# Password input: use a slow KDF. PBKDF2 shown for compliance settings.
password_key = PBKDF2HMAC(
    algorithm=hashes.SHA256(), length=32,
    salt=os.urandom(16), iterations=600_000,
).derive(b"correct horse battery staple")

# Argon2id is the preferred modern option where available.
argon_key = hash_secret_raw(
    secret=b"correct horse battery staple",
    salt=os.urandom(16), time_cost=2, memory_cost=19456,
    parallelism=1, hash_len=32, type=Type.ID,
)

print(len(key), len(password_key), len(argon_key))   # 32 32 32
```

Work factors shown are illustrative minimums from current guidance and must be benchmarked; see [[Work-Factors]]. Never use Python's `random` module for salts or input secrets; see [[Secure-Random-Number-Generation]].

## Summary

Key derivation functions transform source secrets into usable keys. Fast KDFs built on extract-and-expand, above all HKDF, are right for high-entropy inputs and support explicit domain separation through labels. Slow, salted, parameterised password KDFs, above all Argon2id, are right for low-entropy human passwords because they make offline guessing expensive. A KDF cannot create entropy, so choose the family that matches the input, separate keys by purpose, and store parameters with password-derived values.

## Standards landscape

Several standards address KDFs from different angles. RFC 5869 defines HKDF for internet protocols. NIST SP 800-108 provides KDFs based on pseudorandom functions, organised into feedback, counter, and double-pipeline modes. NIST SP 800-56C Rev. 2 describes extraction-then-expansion for key agreement, which is the same paradigm as HKDF. RFC 8018 defines PBKDF2, RFC 7914 defines scrypt, and RFC 9106 defines Argon2. FIPS 198-1 standardises HMAC, which underlies several of them.

When a specification says "use a KDF", check which one it means and what input entropy it assumes. Substituting a different KDF with the same output length is not generally safe: a password KDF in a key-agreement schedule adds unacceptable latency, while HKDF in a password store adds no guessing resistance. [[Cryptographic-Standards-and-Recommendations]] in Module 1 explains how to read standards claims.

## Key hierarchies

Large systems derive a tree of keys rather than a flat set. A root secret is stored in a hardware security module. HKDF derives intermediate keys for each environment or service, and each of those derives leaf keys for specific purposes. This limits the blast radius of a leaf-key compromise and makes rotation manageable.

Each level needs a unique label. A common pattern is to use a structured string such as `service-v1/database/encryption` as the `info` parameter. Because HKDF's expand step is a pseudorandom function, different labels give independent keys. The root secret never leaves its secure store, and leaf keys can be rotated by re-deriving them.

The same pattern applies inside protocols. TLS 1.3 derives a handshake secret, then a master secret, then traffic secrets for each direction and epoch, with labels that bind each key to its role and the transcript. [[HKDF]] shows the extract-and-expand mechanics.

## Failure modes

Reusing a derived key for two purposes is the most common failure. It can happen when a protocol adds a new feature and derives the new key with the same label as an existing one. Version labels and explicit purpose strings prevent it.

Assuming a KDF adds entropy is the second. No transformation can make a guessable password unguessable. A KDF raises cost; it does not change the search space.

Forgetting to bind context is the third. A derived key that is not tied to the parties, protocol version, or session can be replayed in a different context. Include all of these in the `info` string or the KDF input.

Using an unmaintained or hand-written KDF is the fourth. KDFs are small enough that developers often implement them from a specification, but subtle details such as block indices, endianness, and iteration chaining matter. Use a library and validate with published vectors. [[Keyed-Hashing-Mistakes]] lists the related coding errors.

## Classification table

| KDF | Input entropy | Cost | Memory | Primary standard |
|---|---|---|---|---|
| HKDF | High | Very low | Negligible | RFC 5869 |
| PBKDF2 | Low | Iterations | Negligible | RFC 8018 |
| bcrypt | Low | Cost exponent | About 4 KiB | Original 1999 paper |
| scrypt | Low | N, r, p | $128Nr$ bytes | RFC 7914 |
| Argon2d | Low or high | m, t, p | $m$ KiB | RFC 9106 |
| Argon2i | Low | m, t, p | $m$ KiB | RFC 9106 |
| Argon2id | Low | m, t, p | $m$ KiB | RFC 9106 |
| SP 800-108 KDF | High | Very low | Negligible | NIST SP 800-108 Rev. 1 |

The table is organised by the entropy of the input, which is the first question to ask when choosing. The second is whether the environment has a compliance requirement. The third is the available memory and latency budget.

## Entropy accounting example

Suppose a protocol derives three keys from a 256-bit ECDH shared secret. The shared secret has 256 bits of entropy. HKDF-Extract produces a 256-bit PRK, which retains essentially all of it. HKDF-Expand with three labels produces three 256-bit keys. Each key has 256 bits of security against an attacker who knows the public context but not the shared secret. Deriving three keys does not split the entropy, because the expand step is a pseudorandom function rather than a partition of bits.

Now suppose the input is a human password with 40 bits of entropy. Argon2id produces a 256-bit tag, but an attacker testing guesses still needs about $2^{39}$ evaluations on average. The tag looks random but carries only 40 bits of uncertainty about the password. [[Password-Cracking-Fundamentals]] quantifies this.

## KDFs inside protocols

Protocols rarely expose a bare KDF to applications. TLS 1.3 wraps HKDF in a labelled structure that binds keys to the handshake transcript. SSH derives keys from a hash of the exchange hash and shared secret. Signal's double ratchet uses a KDF chain in which each step produces both an output key and the next chaining key. WireGuard uses BLAKE2s-based keyed hashing to derive traffic keys from a handshake secret.

The common pattern is a KDF chain: a secret is fed into the KDF, part of the output is used as a key, and another part becomes the next secret. Advancing the chain gives forward secrecy because old outputs cannot be recomputed from later state. [[Forward-Secrecy-DH]] in Module 1 and [[Double-Ratchet-Algorithm]] in Module 5 develop the idea.

## References

- [RFC 5869: HKDF](https://www.rfc-editor.org/rfc/rfc5869) — H. Krawczyk, P. Eronen, IETF, May 2010. Accessed 2026-11-24.
- [RFC 8018: PKCS #5 Version 2.1](https://www.rfc-editor.org/rfc/rfc8018) — K. Moriarty et al., IETF, January 2017. Accessed 2026-11-24.
- [RFC 7914: The scrypt Password-Based Key Derivation Function](https://www.rfc-editor.org/rfc/rfc7914) — C. Percival, S. Josefsson, IETF, August 2016. Accessed 2026-11-24.
- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — A. Biryukov et al., IETF, September 2021. Accessed 2026-11-24.
- [NIST SP 800-108 Rev. 1: Recommendation for Key Derivation Using Pseudorandom Functions](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-108r1.pdf) — NIST, August 2022. Accessed 2026-11-24.
- [NIST SP 800-56C Rev. 2: Recommendation for Key Derivation through Extraction-then-Expansion](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Cr2.pdf) — NIST, November 2020. Accessed 2026-11-24.
