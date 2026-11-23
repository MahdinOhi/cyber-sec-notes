---
title: ChaCha20-Poly1305 Implementation
aliases:
  - ChaCha20-Poly1305
  - RFC 8439 AEAD
tags:
  - cryptography
  - symmetric
  - aead
  - implementation
type: implementation
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# ChaCha20-Poly1305 Implementation

> [!info]+ Key idea
>
> ChaCha20-Poly1305 is an AEAD scheme that combines a fast software stream cipher with a one-time polynomial authenticator. RFC 8439 defines the construction with a 256-bit key, a 96-bit nonce, and a 128-bit tag, and nonce reuse destroys both confidentiality and authenticity.

## Introduction

ChaCha20 is a stream cipher designed by Daniel J. Bernstein. Poly1305 is a message authentication code also designed by Bernstein. RFC 7539 first described their combination for IETF protocols, and RFC 8439 from June 2018 obsoletes and improves that document. RFC 8439 is an Informational RFC produced by the IRTF Crypto Forum Research Group, not an Internet Standards Track document, but it is the stable reference used by TLS 1.3, QUIC, WireGuard, and many other protocols.

The motivation is practical. AES is extremely fast when the processor has AES hardware instructions, but on devices without them a software AES implementation is slower and can leak cache-timing information. ChaCha20 uses only additions, XORs, and rotations on 32-bit words, which are constant-time on ordinary processors. RFC 8439 notes that ChaCha20 is around three times as fast as AES in software-only implementations on platforms lacking AES hardware.

## The two primitives

### ChaCha20 keystream generation

The ChaCha20 state has sixteen 32-bit words arranged as a 4 by 4 matrix. It is initialised from:

- four constant words: `0x61707865`, `0x3320646e`, `0x79622d32`, `0x6b206574`, which spell "expand 32-byte k";
- eight words from the 256-bit key;
- one 32-bit block counter;
- three 32-bit words forming the 96-bit nonce.

The core operation is the quarter round on four words $a, b, c, d$:

$$a \mathrel{+}= b,\quad d \mathrel{\oplus}= a,\quad d \mathrel{\lll}= 16$$

$$c \mathrel{+}= d,\quad b \mathrel{\oplus}= c,\quad b \mathrel{\lll}= 12$$

$$a \mathrel{+}= b,\quad d \mathrel{\oplus}= a,\quad d \mathrel{\lll}= 8$$

$$c \mathrel{+}= d,\quad b \mathrel{\oplus}= c,\quad b \mathrel{\lll}= 7$$

Addition is modulo $2^{32}$, and $\lll$ is a left rotation. The block function applies eight quarter rounds per round, alternating column and diagonal patterns, repeated for 10 double rounds, which is 20 rounds total. The original state is then added back word by word and serialised in little-endian order to produce 64 keystream bytes.

Encryption is XOR of the keystream with the plaintext:

$$C_i = P_i \oplus \mathrm{ChaCha20Block}(K, \text{counter} + i, N)$$

The counter starts at 1 in the AEAD construction because block 0 is reserved for generating the Poly1305 key.

### Poly1305 authentication

Poly1305 is a one-time authenticator. It takes a 32-byte one-time key split into a 128-bit multiplier $r$ and a 128-bit pad $s$, and produces a 16-byte tag. The multiplier is clamped: certain bits are cleared so that arithmetic behaves correctly. The accumulator is computed over 16-byte message blocks in the prime field modulo $2^{130} - 5$:

$$a_i = ((a_{i-1} + n_i) \cdot r) \bmod (2^{130} - 5)$$

where $n_i$ is the next message block interpreted as a little-endian integer with a high bit appended. The final tag is $(a + s) \bmod 2^{128}$, serialised little-endian.

The word one-time is essential. If the same $(r, s)$ pair is used for two messages, an attacker can solve for the key and forge tags. In the AEAD construction, the one-time key is derived from the session key and nonce, so nonce reuse repeats it.

## The AEAD construction

RFC 8439 section 2.8 combines the primitives as follows.

1. Generate the Poly1305 one-time key from the 256-bit key and nonce by running the ChaCha20 block function with counter 0 and taking the first 32 bytes.
2. Encrypt the plaintext with ChaCha20 using counter 1 and the same key and nonce.
3. Build the MAC input by concatenating: AAD, zero padding to a 16-byte boundary, ciphertext, zero padding to a 16-byte boundary, the 64-bit little-endian AAD length, and the 64-bit little-endian ciphertext length.
4. Compute the 16-byte Poly1305 tag over that buffer.

Decryption reverses the XOR, recomputes the tag over AAD and ciphertext, and compares it with the received tag using a constant-time comparison.

```mermaid
flowchart TD
    K["256 bit key"] --> B0["ChaCha20 block counter 0"]
    N["96 bit nonce"] --> B0
    B0 --> OTK["First 32 bytes become the Poly1305 one time key"]
    K --> B1["ChaCha20 keystream counter 1 onward"]
    N --> B1
    P["Plaintext"] --> XOR["XOR with keystream"]
    B1 --> XOR
    XOR --> C["Ciphertext"]
    C --> MACBUF["AAD, pad, ciphertext, pad, length fields"]
    A["Associated data"] --> MACBUF
    OTK --> POLY["Poly1305"]
    MACBUF --> POLY
    POLY --> TAG["16 byte tag"]
```

The diagram shows why the nonce is critical: it feeds both the keystream generator and the one-time authenticator key derivation.

## Parameters and limits

RFC 8439 specifies:

- key length: 32 bytes;
- nonce length: 12 bytes;
- tag length: 16 bytes;
- maximum plaintext per nonce: 274,877,906,880 bytes, just under 256 GiB, because the block counter is 32 bits and each block is 64 bytes;
- maximum AAD: $2^{64} - 1$ bytes, because of the length field in the MAC input.

RFC 8439 notes that this message limit is enough for traffic protocols such as IPsec and TLS but may be too small for large file or disk encryption. For such uses a different nonce layout with a wider counter would be needed, which is a protocol design decision, not something an application should improvise.

## Python example: high-level API

The `ChaCha20Poly1305` class from `cryptography` implements RFC 8439.

```python
import secrets
from cryptography.exceptions import InvalidTag
from cryptography.hazmat.primitives.ciphers.aead import ChaCha20Poly1305

key = ChaCha20Poly1305.generate_key()      # 32 random bytes
nonce = secrets.token_bytes(12)            # unique per message under this key
aad = b"packet-header-v1"

aead = ChaCha20Poly1305(key)
sealed = aead.encrypt(nonce, b"message", aad)   # ciphertext plus 16-byte tag

try:
    plaintext = aead.decrypt(nonce, sealed, aad)
except InvalidTag:
    plaintext = None
```

Install with `pip install cryptography`. The `encrypt` method returns ciphertext with the tag appended. Any change to the nonce, AAD, key, or ciphertext causes `InvalidTag`. The code was not executed in this environment; run it locally to confirm the round trip.

## RFC 8439 known-answer test

The RFC provides a complete AEAD test vector in section 2.8.2. It is useful for verifying an implementation. The inputs are:

```python
from cryptography.hazmat.primitives.ciphers.aead import ChaCha20Poly1305

key = bytes.fromhex(
    "808182838485868788898a8b8c8d8e8f"
    "909192939495969798999a9b9c9d9e9f"
)
nonce = bytes.fromhex("070000004041424344454647")
aad = bytes.fromhex("50515253c0c1c2c3c4c5c6c7")
plaintext = (
    b"Ladies and Gentlemen of the class of '99: If I could offer you "
    b"only one tip for the future, sunscreen would be it."
)

sealed = ChaCha20Poly1305(key).encrypt(nonce, plaintext, aad)
ciphertext, tag = sealed[:-16], sealed[-16:]
```

Expected values from RFC 8439 section 2.8.2, listed here for comparison and not generated by running the code in this environment:

- ciphertext: `d31a8d34648e60db7b86afbc53ef7ec2a4aded51296e08fea9e2b5a736ee62d63dbea45e8ca9671282fafb69da92728b1a71de0a9e060b2905d6a5b67ecd3b3692ddbd7f2d778b8c9803aee328091b58fab324e4fad675945585808b4831d7bc3ff4def08e4b7a9de576d26586cec64b6116`
- tag: `1ae10b594f09e26a7e902ecbd0600691`

If the local output differs, check the nonce byte order, the AAD bytes, and the trailing space in the plaintext string.

## Nonce reuse consequences

RFC 8439 section 4 is direct: repeating a nonce means the Poly1305 one-time key and the keystream are identical between messages. The XOR of the plaintexts is revealed, and the one-time authenticator key is compromised, enabling forgery. This matches the GCM failure pattern ([[Nonce-Reuse-Symmetric]]).

Countermeasures are the same: generate 96-bit nonces from a secure source ([[Key-and-Nonce-Generation]]), enforce a per-key message limit, coordinate across devices, and if uniqueness cannot be guaranteed use a misuse-resistant scheme ([[Misuse-Resistant-Encryption]]).

## Common mistakes

- Using a 64-bit or 32-bit nonce with a custom construction. RFC 8439 requires 96 bits for the IETF AEAD.
- Reusing the Poly1305 one-time key for a purpose other than the AEAD, such as a general MAC.
- Using the ChaCha20 block at counter 0 for encryption instead of Poly1305 key derivation.
- Assuming the scheme is a NIST-approved FIPS algorithm. RFC 8439 is Informational; check local compliance requirements.
- Using a short tag or a non-constant-time tag comparison.
- Using ChaCha20 alone without Poly1305 and assuming integrity.

## Recommended use cases

ChaCha20-Poly1305 is an excellent default when:

- devices lack AES hardware acceleration;
- constant-time software behaviour is important;
- a protocol already specifies it, as in TLS 1.3 and QUIC;
- the implementation must be simple and auditable.

Where AES hardware is available, AES-GCM may be faster. See [[AEAD-Comparison]] for a detailed comparison.

## Comparison at a glance

| Property | ChaCha20-Poly1305 |
|---|---|
| Standard | RFC 8439, June 2018, Informational |
| Key | 256 bits |
| Nonce | 96 bits |
| Tag | 128 bits |
| Max plaintext per nonce | Just under 256 GiB |
| Parallelizable | Keystream yes, Poly1305 sequential |
| Nonce reuse | Catastrophic |
| Hardware dependency | None, constant-time in software |

## References

- [RFC 8439: ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc8439) — Y. Nir and A. Langley, IRTF, June 2018, sections 2.3, 2.5, 2.8 and 4. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — D. McGrew, IETF, January 2008. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, August 2018. Accessed 2026-11-24.
- [NIST SP 800-38D: Galois/Counter Mode and GMAC](https://doi.org/10.6028/NIST.SP.800-38D) — NIST, November 2007. Accessed 2026-11-24.
- [Python cryptography, AEAD classes](https://cryptography.io/en/latest/hazmat/primitives/aead/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
