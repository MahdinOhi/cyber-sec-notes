---
title: CFB Mode
aliases:
  - Cipher Feedback
  - CFB
tags:
  - cryptography
  - symmetric
  - block-cipher-mode
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# CFB Mode

> [!info]+ Key idea
>
> CFB turns a block cipher into a self-synchronizing stream cipher by feeding ciphertext back into the block cipher to produce keystream. It needs no padding, but it provides no authentication and its error propagation is worse than that of CTR.

## Introduction

Cipher Feedback mode, written CFB, is one of the five confidentiality modes defined in NIST SP 800-38A from December 2001. It is a way of using a block cipher as a stream cipher. Instead of encrypting a plaintext block directly, CFB encrypts a feedback value to produce keystream and XORs that keystream with plaintext. Because the feedback value is derived from previous ciphertext, the keystream depends on the message, and the receiver can reproduce it from the ciphertext it receives.

CFB historically mattered on noisy communication links because it is self-synchronizing: after a short disturbance, the decryptor resynchronises automatically once enough ciphertext has passed through the feedback register. With the widespread move to reliable packet networks and AEAD modes ([[AEAD]]), CFB is now mostly of historical and educational interest.

## How CFB works

CFB can process data in units of $s$ bits, where $s$ is 1, 8, 64, or 128 for the NIST specification. The full-block version with $s = 128$ for AES is the most common. The description below uses full blocks; the smaller-$s$ variants shift the feedback register by $s$ bits rather than a whole block.

A 16-byte IV initializes the feedback register. For block index $i$:

$$O_i = E_K(C_{i-1})$$

$$C_i = P_i \oplus O_i$$

with $C_0 = IV$. Decryption uses the same encryption function:

$$P_i = C_i \oplus E_K(C_{i-1})$$

The important detail is that both encryption and decryption call the forward block cipher $E_K$. Decryption never calls $D_K$. This is because the block cipher is being used as a pseudorandom generator, not as a reversible transformation.

For $s$-bit CFB, the register is shifted left by $s$ bits and the $s$ output bits from $E_K$ are used as the keystream segment. The mode is then self-synchronizing after roughly one block of correct ciphertext.

## Required inputs and parameters

CFB needs:

- A secret key $K$, typically 128, 192, or 256 bits for AES.
- An initialization vector of one block, 16 bytes for AES.
- Plaintext of any length; no padding is required because keystream is XORed with individual bits or bytes.

The IV requirement follows the same reasoning as CBC: it should be unpredictable and unique per message under a given key. If the IV is predictable or reused, the first block loses its confidentiality in the same chosen-plaintext sense described in [[CBC]]. NIST SP 800-38A requires an IV that is unpredictable for CFB, just as for CBC.

## Parallelization and error propagation

Encryption is sequential in full-block CFB because the next feedback value is the ciphertext just produced. Decryption can be parallelized in CFB128, since each keystream block depends only on the previous ciphertext block, which is already available in the received message. This mirrors CBC's asymmetry.

Error propagation is one of CFB's defining characteristics and one of its drawbacks:

- A bit error in ciphertext block $C_i$ flips the corresponding bit in $P_i$.
- The corrupted $C_i$ is then fed into the block cipher for the next block, so $P_{i+1}$ is randomised almost completely.
- From block $i+2$ onward, decryption is correct again, because the feedback register now contains clean ciphertext.

For $s$-bit CFB, the disturbance lasts until the corrupted bits have been shifted out of the register, which takes $\lceil n/s \rceil$ steps. This is the self-synchronizing property: the system recovers without an out-of-band resynchronisation signal. It is useful on links where bit slips occur, but it also means one transmission error damages two plaintext blocks.

## Authentication properties

CFB provides confidentiality only. There is no integrity check, no tag, and no way for the receiver to detect deliberate modification.

The mode is malleable. Flipping a bit of $C_i$ flips the same bit of $P_i$, which gives an attacker direct control over a plaintext bit at the cost of randomising $P_{i+1}$. An attacker who can inject or delete ciphertext can also shift the feedback register and desynchronise the link until it resynchronises. As with all unauthenticated modes, the fix is encrypt-then-MAC ([[Authenticated-Encryption]]), but a modern AEAD scheme is preferable.

## Security limitations

- No authentication or integrity.
- Bit-level malleability in the current block.
- Error in one ciphertext block damages two plaintext blocks.
- Requires an unpredictable IV, which is easy to get wrong.
- Small-$s$ variants are slow, because one block cipher call produces only $s$ bits of keystream.
- Offers no defence against replay or reordering.
- Reveals message length exactly.

## Common mistakes

- Using CFB because it needs no padding and assuming that removes the need for care. No padding is indeed an advantage over CBC, but it does not provide integrity.
- Reusing or hard-coding the IV.
- Choosing $s = 1$ or $s = 8$ for performance reasons. These variants are extremely slow; use CTR or a stream cipher instead.
- Believing the self-synchronizing property is a security feature. It is a robustness feature for noisy channels, not authentication.
- Combining CFB with a MAC that covers only the plaintext and not the IV and ciphertext.

## Recommended use cases

CFB appears in legacy systems and in constrained environments where streaming without padding and self-synchronization were historically valued. For new designs it is not recommended. Use AES-GCM ([[GCM]]) or ChaCha20-Poly1305 ([[ChaCha20-Poly1305-Implementation]]) instead. If a pure stream cipher without authentication is genuinely needed as a building block, CTR ([[CTR]]) gives better parallelism and simpler error propagation.

## Comparison at a glance

| Property | CFB behaviour |
|---|---|
| Inputs | Key, unpredictable 16-byte IV, plaintext of any length |
| Padding required | No |
| Encryption parallelizable | No |
| Decryption parallelizable | Yes for full-block CFB |
| Error propagation | Current block bit flip, next block randomised |
| Self-synchronizing | Yes |
| Integrity | None |
| Recommended for new systems | No |

## References

- [NIST SP 800-38A: Recommendation for Block Cipher Modes of Operation, Methods and Techniques](https://doi.org/10.6028/NIST.SP.800-38A) — NIST, Morris Dworkin, December 2001. Accessed 2026-11-24.
- [NIST SP 800-38D: Galois/Counter Mode and GMAC](https://doi.org/10.6028/NIST.SP.800-38D) — NIST, November 2007. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — D. McGrew, IETF, January 2008. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — NIST, November 2001. Accessed 2026-11-24.
- [Python cryptography, symmetric encryption modes](https://cryptography.io/en/latest/hazmat/primitives/symmetric-encryption/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
