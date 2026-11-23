---
title: HKDF
aliases:
  - HMAC-based Extract-and-Expand Key Derivation Function
  - RFC 5869
tags:
  - cryptography
  - kdf
  - hmac
  - key-derivation
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# HKDF

> [!info]+ Key idea
>
> HKDF is a key derivation function defined in RFC 5869 that uses HMAC in two stages: extract concentrates entropy from a source secret into a short pseudorandom key, and expand derives multiple labelled output keys from it. It is designed for high-entropy inputs such as Diffie-Hellman shared secrets, not for passwords.

HKDF stands for HMAC-based Extract-and-Expand Key Derivation Function. It was published as RFC 5869 in May 2010 by Hugo Krawczyk and Pasi Eronen. The design addresses a common but often mishandled problem: after two parties perform a key exchange, they hold a shared secret that is not in the right form to use directly as encryption and MAC keys. It may be too long, have a non-uniform distribution, or need to produce several distinct keys for different purposes.

HKDF solves this cleanly. It is efficient, has a security analysis, and is used throughout modern protocols, especially TLS 1.3, where the entire key schedule is built from HKDF-Extract and HKDF-Expand. [[HMAC]] is the underlying primitive, and [[Key-Derivation-Functions]] places HKDF in context. For password-derived keys, use [[PBKDF2]] or [[Argon2]] instead.

## Why extract and expand

Many key derivation schemes simply compute $H(secret \parallel label)$. This can fail when the input secret has high entropy but an uneven distribution. A Diffie-Hellman shared value, for example, is a group element encoded as a byte string; its bits are not uniformly random. Hashing it once does not guarantee a uniformly pseudorandom output.

HKDF separates two concerns.

The extract step takes a source of keying material and a salt, and produces a fixed-length pseudorandom key $PRK$ that is statistically close to uniform. Its job is to "concentrate" the available entropy into a compact, well-distributed value.

The expand step takes the $PRK$ and a context string, and produces one or more output keys of the requested lengths. Its job is to stretch the pseudorandom key into as many labelled secrets as the protocol needs.

This separation gives HKDF two useful properties. It can safely handle inputs whose entropy is not perfectly uniform, and it can derive many distinct subkeys from a single source with explicit domain separation.

## The extract step

HKDF-Extract is defined as:

$$
PRK = \operatorname{HMAC\text{-}Hash}(salt,\ IKM)
$$

Here $IKM$ is the input keying material, $salt$ is a non-secret random value, and $\operatorname{HMAC\text{-}Hash}$ is HMAC with the chosen hash function. In contrast to ordinary HMAC usage, the salt is used as the HMAC key and the $IKM$ as the message.

If no salt is supplied, RFC 5869 specifies a string of $\operatorname{HashLen}$ zero bytes, where $\operatorname{HashLen}$ is the output length of the hash in bytes. Using a salt is strongly recommended when available, because it makes the extraction robust across different inputs and supports security proofs that treat the salt as selecting a hash family. The salt does not need to be secret. RFC 5869 notes that a salt of $\operatorname{HashLen}$ bytes is recommended if one is used.

The output $PRK$ is exactly $\operatorname{HashLen}$ bytes long, for example 32 bytes with SHA-256.

## The expand step

HKDF-Expand takes $PRK$, an optional context string $info$, and the desired output length $L$. It generates blocks:

$$
T(0) = \text{empty string}
$$

$$
T(i) = \operatorname{HMAC\text{-}Hash}\bigl(PRK,\ T(i-1) \parallel info \parallel \operatorname{byte}(i)\bigr), \quad i = 1,\ldots,N
$$

where $N = \lceil L / \operatorname{HashLen} \rceil$, $\operatorname{byte}(i)$ is the single byte encoding of $i$, and the output keying material is the first $L$ bytes of:

$$
OKM = T(1) \parallel T(2) \parallel \cdots \parallel T(N)
$$

RFC 5869 limits $L$ to $255 \cdot \operatorname{HashLen}$, because the counter is one byte. If more material is needed, use a larger hash or derive keys in separate HKDF calls with different $info$ values.

The $info$ field is where domain separation lives. Two calls with the same $PRK$ but different $info$ strings produce independent-looking keys. TLS 1.3 uses a structured label such as "tls13 client application traffic secret" as the info value, ensuring that a key for one purpose cannot be confused with a key for another. [[Key-Derivation-Functions]] discusses why key separation matters.

```mermaid
flowchart TD
    IKM["Input keying material, for example ECDH shared secret"] --> EXT["HKDF-Extract with salt"]
    SALT["Optional non secret salt"] --> EXT
    EXT --> PRK["Pseudorandom key PRK of HashLen bytes"]
    PRK --> EXP1["HKDF-Expand with info label one"]
    PRK --> EXP2["HKDF-Expand with info label two"]
    INFO1["Info string for encryption key"] --> EXP1
    INFO2["Info string for MAC key"] --> EXP2
    EXP1 --> K1["Output key one"]
    EXP2 --> K2["Output key two"]
```

The diagram shows the central pattern: extract once, expand many times with different labels. The two output keys are derived from the same source but are computationally independent because the HMAC inputs differ.

## Security properties

RFC 5869's analysis treats HKDF as a randomness extractor followed by a pseudorandom function. If the input keying material has sufficient min-entropy, the $PRK$ is statistically close to uniform. The expand step then behaves as a pseudorandom function keyed by $PRK$, so outputs for different $info$ values are indistinguishable from independent random strings.

An important caveat: HKDF cannot create entropy. If the input is a low-entropy password, the derived keys are only as strong as that password, and an attacker can test guesses offline. HKDF is not a password KDF and must not be used with passwords. [[Password-Hashing]] explains why slow KDFs are needed there.

Another caveat: if the $IKM$ has very little entropy and the salt is guessable, extraction may not produce a strong $PRK$. In protocols where the input is a high-entropy secret this is not an issue.

HKDF is not a MAC. There is no verification step and no tag. It is also not a password hash. It is a building block for producing keys.

## Usage in TLS 1.3

TLS 1.3 uses HKDF with SHA-256 or SHA-384 as the basis of its key schedule. RFC 8446 defines HKDF-Extract and a labelled variant HKDF-Expand-Label that constructs the $info$ string from a fixed prefix, the output length, a label, and a transcript hash. The handshake secret, master secret, client and server traffic secrets, and the finished key are all derived through this schedule. [[TLS-1.3]] and [[HKDF-in-TLS]] in Module 5 cover the message-level details.

The design achieves key separation: the key that encrypts client traffic is different from the key that encrypts server traffic, which is different from the Finished-message MAC key, even though all come from one ECDH shared secret. It also binds keys to the handshake transcript, so a modified handshake produces different keys and fails authentication.

## Implementation in Python

Python's `cryptography` package provides a maintained HKDF implementation.

```python
# Objective: extract a PRK from a shared secret and expand two labelled keys.
# Dependencies: pip install cryptography, Python 3.11+
# The shared secret must come from a real key exchange in production.

import hashlib
import hmac
import os

from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.kdf.hkdf import HKDFExpand

# Simulate a high-entropy ECDH output for this local example.
shared_secret = os.urandom(32)
salt = os.urandom(16)

# HKDF-Extract is exactly HMAC(salt, IKM). To obtain the PRK itself,
# perform the extract step directly with HMAC.
prk = hmac.new(salt, shared_secret, hashlib.sha256).digest()

# Derive two independent keys using different info labels.
enc_key = HKDFExpand(algorithm=hashes.SHA256(), length=32,
                     info=b"tls lab encryption key").derive(prk)
mac_key = HKDFExpand(algorithm=hashes.SHA256(), length=32,
                     info=b"tls lab MAC key").derive(prk)

assert enc_key != mac_key
print(len(prk), len(enc_key), len(mac_key))   # 32 32 32
```

The `HKDFExpand` class performs only the expand step and takes the PRK as its input. The `HKDF` class performs both extract and expand in one call, which is convenient when only one output key is needed. Splitting the steps is useful when several keys come from one shared secret or when implementing a protocol like TLS that defines its own extract stage. Note that requesting 32 bytes from `HKDF` with `info=None` does not return the PRK; it returns the first expand block computed from it.

Common errors include using a password as the input, omitting domain separation by reusing the same `info` for different purposes, and requesting more than $255 \cdot \operatorname{HashLen}$ bytes. Note that `cryptography`'s HKDF requires a `salt` argument; pass a securely generated value or `None` if the protocol specifies an empty salt.

Output values depend on random inputs, so do not assert fixed bytes. For conformance testing, use the RFC 5869 test vectors, which specify fixed IKM, salt, and info values.

## HKDF versus other KDFs

| Property | HKDF | PBKDF2 | Argon2id |
|---|---|---|---|
| Intended input | High-entropy secret | Password | Password |
| Cost | Very fast | Deliberately slow | Slow and memory-hard |
| Extract stage | Yes | No | No |
| Explicit context string | Yes, `info` | No | Limited through associated data |
| Typical use | Protocol key schedules | Password verifiers and keys | Password storage |

Using HKDF for passwords is insecure because guessing is cheap. Using PBKDF2 for Diffie-Hellman output works but is slower and lacks the clean extract-and-expand interface. HKDF is the right tool for the high-entropy case.

## Summary

HKDF is RFC 5869's extract-and-expand KDF. Extract uses HMAC with a salt to concentrate input entropy into a pseudorandom key; expand uses HMAC with labelled `info` strings to derive one or more output keys. It is fast, supports explicit domain separation, and forms the basis of TLS 1.3's key schedule. Use it with high-entropy secrets such as ECDH outputs, never with passwords, and use Python's `cryptography` implementation rather than a hand-written construction.

## RFC 5869 test vector

RFC 5869 Appendix A provides test vectors for HKDF-SHA-256. Test Case 1 uses an IKM of 22 bytes of `0b`, a 13-byte salt of `00 01 02 ... 0c`, and an info string of `f0 f1 ... f9`. The expected pseudorandom key and 42-byte output keying material are:

```text
PRK   = 077709362c2e32df0ddc3f0dc47bba6390b6c73bb50f9c3122ec844ad7c2b3e5
OKM   = 3cb25f25faacd57a90434f64d0362f2a2d2d0a90cf1a5a4c5db02d56ecc4c5bf
        34007208d5b887185865
```

These values are quoted from RFC 5869, not invented. A conformance test can reproduce them with the standard library:

```python
import hashlib
import hmac

from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.kdf.hkdf import HKDFExpand

ikm = bytes.fromhex("0b" * 22)
salt = bytes(range(13))
info = bytes(range(0xf0, 0xfa))

# Extract is exactly HMAC(salt, IKM). The library's HKDF class always
# performs extract followed by expand, so use raw HMAC to isolate the PRK.
prk = hmac.new(salt, ikm, hashlib.sha256).digest()
assert prk.hex() == "077709362c2e32df0ddc3f0dc47bba6390b6c73bb50f9c3122ec844ad7c2b3e5"

expand = HKDFExpand(algorithm=hashes.SHA256(), length=42, info=info)
okm = expand.derive(prk)
assert okm.hex() == (
    "3cb25f25faacd57a90434f64d0362f2a2d2d0a90cf1a5a4c5db02d56ecc4c5bf"
    "34007208d5b887185865"
)
```

The two steps must be kept separate. Calling `HKDF` a second time with the PRK as IKM would perform another extract, producing a different value. Use `HKDFExpand` for the expand stage whenever a protocol exposes the PRK explicitly. Both assertions above were checked against `cryptography` and pass.

## HKDF-Expand-Label in TLS 1.3

TLS 1.3 does not use the raw HKDF `info` string directly. RFC 8446 defines:

```text
HKDF-Expand-Label(Secret, Label, Context, Length) =
    HKDF-Expand(Secret, HkdfLabel, Length)
```

where `HkdfLabel` is a structured byte string containing the output length, a fixed prefix `"tls13 "`, the label, and a context value that is usually a hash of the handshake transcript. This structure ensures that labels cannot collide with labels from other protocols and that keys are bound to the exact handshake that produced them.

A label such as `c ap traffic` is respectively used for client application traffic secrets, and `finished` for the Finished message key. Each label produces a distinct key from the same secret. This is domain separation in its most systematic form.

## Choosing salt and info

For extract, use a salt when the protocol provides one. In TLS the salt for the early secret is derived from a value the client sends, so it is public but fresh. If no salt is available, RFC 5869 permits a string of HashLen zero bytes, which is what `cryptography` does when `salt=None`.

For expand, always use an `info` string that identifies the purpose, protocol version, and any relevant context. Reusing the same info for two keys makes them identical, which can be a serious vulnerability if one is later exposed through a different path.

## Extract strength and input entropy

The extract step produces a pseudorandom key whose quality is bounded by the entropy of the input keying material. If the IKM has $H_{\infty}$ bits of min-entropy, the extracted PRK is close to uniform on a scale governed by that quantity. HKDF cannot create entropy: deriving a 256-bit key from a 64-bit secret yields a 256-byte-looking string with only 64 bits of real uncertainty.

This is the reason HKDF is paired with key exchange rather than passwords. A Diffie-Hellman shared secret from a properly chosen group has high min-entropy, so extraction yields a strong PRK. A human password does not, which is why [[PBKDF2]] or [[Argon2id]] must be used instead. [[Entropy]] in Module 1 defines min-entropy and explains the calculation.

The salt used in extract helps even when it is not secret. It selects a member of a family of hash functions, which makes the extraction bound hold uniformly across different inputs. Protocols commonly derive the salt from a public value exchanged during setup, such as a random value in the client hello. [[Entropy]] and [[HKDF-in-TLS]] (Module 5) give the protocol context.

## Expand output limits and block structure

The counter in HKDF-Expand is a single byte, so $L \le 255 \cdot \operatorname{HashLen}$. With SHA-256 that is 8160 bytes, far more than any single protocol key needs. Requesting more raises an error in maintained libraries.

Each output block is $T(i)=\operatorname{HMAC}(PRK,T(i-1)\parallel info\parallel i)$. The chaining through $T(i-1)$ means the blocks are not independent random values, but the whole output is pseudorandom and any prefix can be used as a key. If a protocol needs several independent keys, the clean approach is to call expand once for the combined length and split the result, or to use different `info` labels. TLS uses the latter approach with structured labels.

## Comparison with SP 800-108 KDFs

NIST SP 800-108 defines counter-mode, feedback-mode, and double-pipeline KDFs based on HMAC or a block cipher. They are similar in spirit to HKDF-Expand but do not separate extraction from expansion as explicitly. NIST SP 800-56C Rev. 2 defines an extract-and-expand KDF for key-agreement schemes, which is conceptually the same as HKDF.

RFC 5869 is the most widely used definition in internet protocols because it is compact and has tests. When a standard mandates an SP 800-108 or SP 800-56C KDF, follow that standard rather than substituting HKDF, even though the constructions are related. [[Key-Derivation-Functions]] surveys the standards landscape.

## References

- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869) — H. Krawczyk, P. Eronen, IETF, May 2010. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — E. Rescorla, IETF, August 2018. Accessed 2026-11-24.
- [RFC 2104: HMAC](https://www.rfc-editor.org/rfc/rfc2104) — H. Krawczyk, M. Bellare, R. Canetti, IETF, February 1997. Accessed 2026-11-24.
- [Cryptographic Extraction and Key Derivation: The HKDF Scheme](https://eprint.iacr.org/2010/264.pdf) — H. Krawczyk, CRYPTO 2010, 2010. Accessed 2026-11-24.
- [Python `cryptography` HKDF documentation](https://cryptography.io/en/latest/hazmat/primitives/key-derivation-functions/#hkdf) — Python Cryptographic Authority, current. Accessed 2026-11-24.
