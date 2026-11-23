---
title: CMAC
aliases:
  - AES-CMAC
  - Cipher-based Message Authentication Code
tags:
  - cryptography
  - mac
  - aes
  - block-cipher
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# CMAC

> [!info]+ Key idea
>
> CMAC builds a message authentication code from a block cipher such as AES by chaining blocks in CBC fashion and masking the final block with one of two subkeys derived from the encryption key. It gives AES-only environments a secure MAC without needing a separate hash function.

A Cipher-based Message Authentication Code (CMAC) is a MAC constructed from a block cipher. The most common form is AES-CMAC, specified in RFC 4493 and in NIST Special Publication 800-38B. The design is an improvement over the older CBC-MAC, which is secure only for messages of a single fixed length and becomes forgeable when variable-length messages are allowed. CMAC fixes that problem by deriving two secret subkeys and applying one of them to the last block depending on whether the message ends exactly on a block boundary.

AES-CMAC is a good choice when a device already has an AES implementation but no hash function, which is common in embedded systems and smart cards. It is standardised, has published test vectors, and produces a 128-bit tag when used with AES. It is not as widely supported in high-level libraries as HMAC, so in web and server code [[HMAC]] is usually the more convenient choice.

## Background: why CBC-MAC needed fixing

The original CBC-MAC is simple. Split the message into 128-bit blocks $m_1,\ldots,m_n$, set $x_0 = 0^{128}$, and compute:

$$
x_i = E_K(x_{i-1} \oplus m_i) \quad \text{for } i = 1,\ldots,n
$$

The tag is $x_n$. This works safely only when every message has exactly the same number of blocks. If variable lengths are allowed, an attacker who knows the tag of a one-block message $m$ can construct a valid two-block message: take $m_1' = m$ and $m_2' = m \oplus T$, where $T$ is the known tag. Then the CBC-MAC of the two-block message equals the CBC-MAC of a different one-block message under a related construction, enabling forgery. The general fix is to make the final block depend on the message length in a keyed way, which is exactly what CMAC does with its subkeys.

## Subkey derivation

CMAC uses a single block-cipher key $K$ but derives two additional 128-bit subkeys $K_1$ and $K_2$ from it. First compute:

$$
L = E_K(0^{128})
$$

where $0^{128}$ is a block of 128 zero bits and $E_K$ is block encryption (AES) under key $K$.

The subkeys are obtained by multiplying $L$ by $x$ in the finite field $\mathbb{F}_{2^{128}}$, which in implementation terms is a left shift by one bit with a conditional XOR. If the most significant bit of $L$ is 0:

$$
K_1 = (L \ll 1)
$$

Otherwise:

$$
K_1 = (L \ll 1) \oplus R
$$

where $R = \texttt{0x87}$ followed by 15 zero bytes. The constant 0x87 encodes the reduction polynomial $x^{128} + x^{7} + x^{2} + x + 1$ used by GCM and CMAC. $K_2$ is derived from $K_1$ in exactly the same way:

$$
K_2 = \begin{cases}
(K_1 \ll 1) & \text{if } \operatorname{MSB}(K_1)=0 \\
(K_1 \ll 1) \oplus R & \text{otherwise}
\end{cases}
$$

Here $\ll$ denotes a left shift of the 128-bit value, $\oplus$ is bitwise XOR, and $\operatorname{MSB}$ is the most significant bit. The purpose of the conditional XOR is to reduce the overflow bit back into the field, keeping the result a valid 128-bit field element. This is the same arithmetic used in [[GMAC]], and [[Finite-Fields]] explains why it is well-defined.

Because $L$, $K_1$, and $K_2$ are all derived from $K$, an attacker who does not know $K$ cannot compute them. The subkeys are never transmitted.

## MAC computation

Given a message $M$ of arbitrary byte length, the algorithm proceeds as follows.

1. If $M$ is empty, set $n=1$ and $m_1$ to a single block containing the 0x80 padding byte followed by zeros. Otherwise, split $M$ into complete 128-bit blocks. If the final block is incomplete, append a single 1 bit (byte 0x80) followed by enough zero bits to fill 128 bits.
2. Determine whether the final block was complete before padding. If it was complete, set the masked final block to:

$$
m_n^{*} = m_n \oplus K_1
$$

If the final block needed padding, set:

$$
m_n^{*} = m_n \oplus K_2
$$

3. Initialise $x_0 = 0^{128}$ and process all but the final block:

$$
x_i = E_K(x_{i-1} \oplus m_i) \quad \text{for } i = 1,\ldots,n-1
$$

4. Compute the tag:

$$
T = E_K(x_{n-1} \oplus m_n^{*})
$$

The full 128-bit value $T$ is the MAC. Some protocols truncate it, with the usual security trade-off discussed in [[Message-Authentication-Codes]].

```mermaid
flowchart TD
    KEY["AES key K"] --> LBLK["L equals AES encryption of 128 zero bits"]
    LBLK --> K1["Derive K1 by left shift and conditional XOR with 0x87"]
    K1 --> K2["Derive K2 by left shift and conditional XOR with 0x87"]
    MSG["Message M"] --> SPLIT["Split into 128 bit blocks"]
    SPLIT --> LAST{"Final block complete?"}
    LAST -->|yes| MASK1["XOR final block with K1"]
    LAST -->|no| PAD["Append 0x80 then zero bits"]
    PAD --> MASK2["XOR padded final block with K2"]
    K2 --> MASK1
    K2 --> MASK2
    MASK1 --> CHAIN["CBC chain over all preceding blocks"]
    MASK2 --> CHAIN
    CHAIN --> AESFINAL["Final AES encryption"]
    AESFINAL --> TAG["128 bit CMAC tag"]
```

The diagram highlights the two decisions that distinguish CMAC from raw CBC-MAC: which subkey masks the last block, and the presence of a final AES encryption after that mask. Note that there is no separate padding of a complete final block; a message that is already a multiple of 16 bytes is not extended.

## A worked example with published vectors

RFC 4493 provides a complete test vector for AES-128-CMAC. With key:

```text
2b7e151628aed2a6abf7158809cf4f3c
```

and an empty message, the expected tag is:

```text
bb1d6929e95937287fa37d129b756746
```

With a message of exactly one 16-byte block `6bc1bee22e409f96e93d7e117393172a`, the expected tag is:

```text
070a16b46b4d4144f79bdd9dd04a287c
```

These values are published by the IETF and should be used to validate any implementation. For the empty-message case, $L = \operatorname{AES}_K(0^{128})$ can be computed independently, $K_1$ and $K_2$ derived as above, and the padded single block $\texttt{80 00 \ldots 00} \oplus K_2$ encrypted to obtain the tag.

A common implementation error is getting the byte order wrong in the 0x87 constant. The constant is the first byte of a 16-byte block, not the last. Another is shifting the entire 128-bit block right instead of left. Test vectors catch both immediately.

## Implementation in Python

Python's standard library does not expose CMAC directly. The `cryptography` package does, and it is the maintained library to use.

```python
# Objective: compute and verify an AES-CMAC tag.
# Dependencies: pip install cryptography
# Note: install into a virtual environment; see the project LEARNING-PLAN.md.

from cryptography.hazmat.primitives.cmac import CMAC
from cryptography.hazmat.primitives.ciphers.algorithms import AES
from cryptography.hazmat.primitives import cmac as cmac_module
import os

key = os.urandom(16)                 # AES-128 key, 128 bits
message = b"Authenticated with AES-CMAC"

c = CMAC(AES(key))
c.update(message)
tag = c.finalize()
print(tag.hex())                     # 32 hex characters, 16 bytes

# Verification: use a constant-time comparison.
import hmac
expected = tag
received = expected
print(hmac.compare_digest(received, expected))   # True
```

The `CMAC` object accepts an AES algorithm instance, supports incremental `.update()` calls for streaming, and returns raw bytes from `.finalize()`. After finalization the object cannot be reused; create a new one for the next message. The constant-time comparison via `hmac.compare_digest` follows the same reasoning as in [[Timing-Safe-Comparison]].

The `cryptography` package also offers `cmac.AESCMAC` aliases in some versions; check the installed version's documentation rather than assuming an API. Illustrative output above is not printed from a tested run in this note; validate against RFC 4493 vectors when you run it.

## Security considerations

CMAC is secure as a MAC under the assumption that AES is a secure pseudorandom permutation. Its security is bounded by the block size: because the internal state is 128 bits, look for collisions after roughly $2^{64}$ blocks under a single key, consistent with the birthday bound. In practice this is far beyond realistic message volumes, but it is the reason standards limit the amount of data processed under one key.

Key length follows AES: 128, 192, or 256 bits. A 128-bit key provides 128-bit security against brute force, which is ample. The tag is always 128 bits with AES regardless of key size.

CMAC is deterministic, so it gives no protection against replay. Protocols using it must include nonces or counters in the authenticated message. It also provides no confidentiality; use an AEAD mode such as AES-GCM when both secrecy and authentication are required.

Unlike HMAC, CMAC cannot be rekeyed by hashing a long key, because there is no hash function. Keys must already be of the correct AES length. For password-derived keys, use a KDF first; see [[Key-Derivation-Functions]].

## Comparison with other MACs

| Property | AES-CMAC | HMAC-SHA-256 | GMAC | Poly1305 |
|---|---|---|---|---|
| Underlying primitive | AES block cipher | SHA-256 hash | AES block cipher | Modular arithmetic |
| Typical tag size | 128 bits | 256 bits, truncatable | 128 bits | 128 bits |
| Speed in software | Fast with AES-NI | Fast | Fast with AES-NI | Very fast |
| Requires nonce | No | No | Yes | Yes, one-time key |
| Public verifiability | No | No | No | No |
| Standard | RFC 4493, SP 800-38B | RFC 2104, FIPS 198-1 | SP 800-38D | RFC 8439 |

GMAC is generally preferred for new high-speed protocols because it can be computed in parallel and is part of AES-GCM. CMAC is preferred in constrained environments that have AES but little else. HMAC is preferred where library support and simplicity matter most.

## Summary

CMAC converts a block cipher into a variable-length MAC by deriving two subkeys from the cipher key, masking the final block with one of them based on whether padding was needed, and running a CBC-style chain before a final encryption. RFC 4493 defines AES-CMAC with published test vectors, and Python's `cryptography` package implements it. It is secure under the pseudorandom-permutation assumption for AES, produces 128-bit tags, and is a practical choice for AES-only environments.

## Subkey derivation by example

The finite-field doubling that produces $K_1$ and $K_2$ is easiest to see with concrete bytes. Take the AES-128 key from RFC 4493, `2b7e151628aed2a6abf7158809cf4f3c`. Encrypting 128 zero bits under this key gives:

```text
L = 7df76b0c1ab899b33e42f047b91b546f
```

The most significant bit of $L$ is 0, because the first byte is 0x7d. Therefore no reduction constant is needed:

```text
K1 = fbeed618357133667c85e08f7236a8de
```

The most significant bit of $K_1$ is 1, because the first byte is 0xfb. Shifting left and XORing the reduction constant 0x87 into the final byte gives:

```text
K2 = f7ddac306ae266ccf90bc11ee46d513b
```

These values are derived from the published RFC vector and the doubling rule; they can be checked with a short Python script. The important observation is that $K_1$ and $K_2$ are distinct secret values derived deterministically from $K$, so an attacker who sees tags for many messages learns nothing about them directly.

The conditional XOR implements reduction modulo the polynomial $x^{128}+x^7+x^2+x+1$. If the shifted value fits in 128 bits, nothing is added. If a 129th bit would overflow, XORing 0x87 into the low byte subtracts a multiple of the reduction polynomial. [[Polynomials-over-Finite-Fields]] explains why this keeps the result inside the field.

## Message-length rules in detail

The distinction between a complete final block and a padded final block is the heart of CMAC. Consider three cases for AES with 16-byte blocks.

A 16-byte message is one complete block. The final block is XORed with $K_1$ and encrypted. No padding is added.

A 15-byte message needs one padding byte. Append 0x80, XOR the 16-byte result with $K_2$, and encrypt.

A 32-byte message has two complete blocks. The first is processed by the CBC chain, and the second is XORed with $K_1$ before the final encryption.

An empty message is treated as a single incomplete block containing 0x80 followed by zeros, and uses $K_2$. This rule is important because an empty input is common in protocol handshakes and is often omitted from tests.

The two subkeys prevent the variable-length forgery that breaks plain CBC-MAC. Intuitively, an attacker who appends a block cannot predict which subkey will mask the new final block, and adding blocks changes the CBC chain in a way that depends on the secret.

## Additional test vectors

RFC 4493 gives vectors for messages of length 0, 16, 40, and 64 bytes under the same AES-128 key. The 40-byte case uses the first three AES test blocks from FIPS 197:

```text
6bc1bee22e409f96e93d7e117393172a
ae2d8a571e03ac9c9eb76fac45af8e51
30c81c46a35ce411
```

The third block is only 15 bytes, so padding is applied and $K_2$ is used. The published tag is:

```text
dfa66747de9ae63030ca32611497c827
```

The 64-byte case consists of four complete blocks and uses $K_1$ for the final block. Its published tag is:

```text
51f0bebf7e3b9d92fc49741779363cfe
```

These values come from RFC 4493 and should be used directly in conformance tests. A hand-written implementation that gets the 40-byte case wrong is almost certainly applying the wrong subkey after padding.

## Security and operational details

CMAC is deterministic, so it needs no state beyond the key. It can be computed incrementally if the implementation buffers one block, because all but the final block can be processed as they arrive. The library API handles this.

The security bound is related to the block size. Because the internal chaining value is 128 bits, the risk of a collision grows with the number of blocks processed under one key. Standards therefore limit how much data should be authenticated with a single CMAC key. For most applications the limit is never reached, but a system that authenticates terabytes under one key should use a key hierarchy and rekey.

CMAC does not provide confidentiality. If the message must be secret, use AES-GCM or another AEAD mode. GMAC is usually faster for large messages because GHASH is parallelisable, while CMAC's CBC chain is inherently sequential. Choose CMAC where AES-GCM is unavailable or where a standalone MAC with no nonce is convenient.

Key lengths follow AES: 16, 24, or 32 bytes. The tag is always 16 bytes. Truncation is possible but reduces forgery resistance in direct proportion to the number of bits removed.

## Comparison with CBC-MAC and HMAC

| Property | CBC-MAC | AES-CMAC | HMAC-SHA-256 |
|---|---|---|---|
| Variable-length messages | No, insecure | Yes | Yes |
| Extra subkeys | None | $K_1$, $K_2$ | ipad, opad |
| Padding handling | Not specified safely | 0x80 with $K_2$ | Hash padding |
| Security proof | Only for fixed length | Proved under PRP assumption | Proved under PRF assumption |
| Library support | Rare | Moderate | Universal |

CBC-MAC should not be used for new designs. Its variable-length weakness is a classic teaching example, and CMAC exists precisely to fix it. HMAC remains the easiest standalone MAC to deploy because every language has a hash and an HMAC function. [[HMAC]] covers that construction.

## References

- [RFC 4493: The AES-CMAC Algorithm](https://www.rfc-editor.org/rfc/rfc4493) — J. Song, R. Poovendran, J. Lee, T. Iwata, IETF, June 2006. Accessed 2026-11-24.
- [NIST SP 800-38B: Recommendation for Block Cipher Modes of Operation: The CMAC Mode for Authentication](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-38B.pdf) — NIST, May 2005, updated October 2016. Accessed 2026-11-24.
- [NIST FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — NIST, November 2001. Accessed 2026-11-24.
- [Python `cryptography` CMAC documentation](https://cryptography.io/en/latest/hazmat/primitives/symmetric-encryption/#cmac) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [The Galois/Counter Mode of Operation](https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/examples/GCMexample.pdf) — D. McGrew, J. Viega, NIST, 2005. Accessed 2026-11-24.
