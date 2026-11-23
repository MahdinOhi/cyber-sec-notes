---
title: Block Cipher Mode Comparison
aliases:
  - Mode Comparison
  - Block Cipher Modes of Operation Comparison
tags:
  - cryptography
  - symmetric
  - block-cipher-mode
  - comparison
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Block Cipher Mode Comparison

> [!info]+ Key idea
>
> ECB, CBC, CFB, OFB, and CTR provide confidentiality only. GCM and CCM add authentication, and XTS is specialised for storage. The right choice depends on integrity needs, parallelism, data size, and whether nonce uniqueness can be guaranteed.

## Introduction

A block cipher such as AES encrypts one 16-byte block. A mode of operation defines how to use it repeatedly for longer messages. The choice of mode determines what an attacker can learn from ciphertext, how errors spread, whether work can be parallelised, and whether tampering is detected.

This note consolidates the individual notes [[ECB]], [[CBC]], [[CFB]], [[OFB]], [[CTR]], [[GCM]], [[CCM]], and [[XTS]] into two comparison tables. The first covers operational behaviour, the second covers security. A short decision guide follows.

## Operational properties

| Mode | Standard | Inputs | Padding | Parallel encryption | Parallel decryption | Error propagation |
|---|---|---|---|---|---|---|
| ECB | SP 800-38A | Key only | Required by caller | Yes | Yes | One block |
| CBC | SP 800-38A | Key, random IV | Required | No | Yes | One block randomised, one bit flipped in next |
| CFB | SP 800-38A | Key, random IV | No | No | Yes for full block | Current block plus next block |
| OFB | SP 800-38A | Key, unique IV | No | Keystream sequential | With precomputed keystream | Single bit |
| CTR | SP 800-38A | Key, unique nonce or counter block | No | Yes | Yes | Single bit |
| GCM | SP 800-38D | Key, 12-byte nonce, optional AAD | No | Yes | Yes | Single bit, then whole record rejected |
| CCM | SP 800-38C | Key, 12-byte nonce, optional AAD | Internal formatting | No | CTR part only | Single bit, then whole record rejected |
| XTS | SP 800-38E | Double-length key, 16-byte tweak | No, ciphertext stealing | Yes | Yes | One block, two with stealing |

Notes on the table:

- "Parallel encryption" refers to different blocks of one message, not to AES rounds inside a block.
- CBC encryption is sequential because block $i$ needs the ciphertext of block $i-1$. Decryption can be parallelised because those ciphertext blocks are already in the message.
- CFB decryption is parallelisable in the full-block variant because keystream depends on ciphertext. Smaller $s$ values behave differently but are rarely used.
- GCM's GHASH is sequential in its basic form, but implementations use interleaved multiplication chains to obtain practical parallelism.

## Security properties

| Mode | Confidentiality | Integrity | IV or nonce rule | Deterministic | Reuse consequence | New systems |
|---|---|---|---|---|---|---|
| ECB | Weak for multi-block data | None | No IV | Yes | Block equality leaks as a codebook | No |
| CBC | CPA-secure with random IV | None | Unpredictable, random IV | No | Equal first blocks, prefix leak | No |
| CFB | CPA-secure with random IV | None | Unpredictable IV | No | Equal first blocks | No |
| OFB | CPA-secure with unique IV | None | Unique IV | No | Keystream reused, plaintext XOR | No |
| CTR | CPA-secure with unique nonce | None | Unique nonce or counter block | No | Keystream reused, plaintext XOR | Only inside AEAD |
| GCM | Yes | Yes, AEAD with AAD | Unique 12-byte nonce | No | Plaintext XOR plus GHASH forgery | Yes |
| CCM | Yes | Yes, AEAD with AAD | Unique nonce | No | Plaintext XOR | Constrained devices |
| XTS | Yes for storage | None | Unique tweak per data unit | Per address | Equality leak at same block position | Storage only |

## How to read the security column

Confidentiality here means indistinguishability against a chosen-plaintext attacker when the IV or nonce rules are followed. A mode that is CPA-secure can still be completely insecure against an attacker who can modify ciphertext, because modification is a chosen-ciphertext capability.

Integrity means the receiver can detect modification. Only GCM, CCM, and other AEAD modes provide it. ECB, CBC, CFB, OFB, CTR, and XTS require a separate MAC, applied with encrypt-then-MAC composition ([[Authenticated-Encryption]]).

Deterministic encryption always reveals whether two messages are equal. ECB is deterministic block by block, which is much worse than whole-message determinism.

## Why ECB leaks patterns

Because $C_i = E_K(P_i)$ with no state, equal plaintext blocks always give equal ciphertext blocks. Repeated headers, repeated fields, and uniform image regions remain visible. This is a structural leak, not an AES weakness; see [[ECB]].

## Why CBC alone lacks authentication

CBC decryption is $P_i = D_K(C_i) \oplus C_{i-1}$. Flipping a bit of $C_{i-1}$ flips the same bit of $P_i$, giving an attacker predictable control over plaintext. There is no tag, so the receiver cannot tell. CBC also permits block reordering and replay. Padding checks on CBC plaintext create the padding-oracle attack surface described in [[Padding-Oracle-Vulnerabilities]].

## Why GCM nonce reuse is catastrophic

GCM's confidentiality uses CTR, so a repeated nonce repeats the keystream and reveals the XOR of two plaintexts. Its authentication uses GHASH with subkey $H = E_K(0^{128})$ and tag mask $E_K(J_0)$. Two distinct ciphertext-tag pairs under the same nonce cancel the mask and allow $H$ to be computed by a field inversion. Once $H$ and $E_K(J_0)$ are known, valid tags can be computed for arbitrary ciphertexts. See [[GCM]] and [[Nonce-Reuse-Symmetric]].

## Choosing a mode

Use the following decision sequence:

1. Do you need integrity? Almost always yes. If so, choose an AEAD mode rather than a confidentiality-only mode plus a hand-written MAC.
2. Is AES hardware acceleration available? If yes, choose AES-GCM. If no, compare ChaCha20-Poly1305 ([[ChaCha20-Poly1305-Implementation]]).
3. Are you encrypting a disk or block device? Choose XTS-AES and handle integrity at another layer.
4. Are you in a highly constrained device with small packets? Consider AES-CCM.
5. Can you guarantee nonce uniqueness? If not, use a misuse-resistant scheme ([[Misuse-Resistant-Encryption]]).
6. Are you maintaining legacy code? Migrate to AEAD when possible; until then apply encrypt-then-MAC and eliminate padding oracles.

Never choose ECB for a multi-block message, and never choose a confidentiality-only mode for a new protocol.

## Common comparison mistakes

- Ranking modes only by speed. GCM is fast, but its nonce fragility is a design constraint.
- Treating error propagation as an integrity feature. Minimal propagation simply means tampering affects less data, not that it is detected.
- Assuming that a mode with no padding is automatically safe from padding oracles. The oracle comes from application error handling, not from the padding bytes themselves; AEAD removes the issue by authenticating before decryption.
- Using XTS for files because it is a modern mode. It has no tag.
- Assuming CBC plus HMAC is equivalent to GCM. It can provide similar services, but only with correct composition, key separation, uniform errors, and constant-time MAC verification.

## Comparison at a glance

| Need | Best fit |
|---|---|
| General-purpose authenticated encryption with AES hardware | AES-GCM |
| Authenticated encryption without AES hardware | ChaCha20-Poly1305 |
| Constrained devices and small packets | AES-CCM |
| Nonce uniqueness uncertain | AES-GCM-SIV or AES-SIV |
| Full-disk encryption | XTS-AES |
| Legacy compatibility only | CBC with encrypt-then-MAC |
| Teaching block cipher internals | ECB |

## References

- [NIST SP 800-38A: Recommendation for Block Cipher Modes of Operation, Methods and Techniques](https://doi.org/10.6028/NIST.SP.800-38A) — NIST, Morris Dworkin, December 2001. Accessed 2026-11-24.
- [NIST SP 800-38C: The CCM Mode for Authentication and Confidentiality](https://doi.org/10.6028/NIST.SP.800-38C) — NIST, May 2007. Accessed 2026-11-24.
- [NIST SP 800-38D: Galois/Counter Mode and GMAC](https://doi.org/10.6028/NIST.SP.800-38D) — NIST, November 2007. Accessed 2026-11-24.
- [NIST SP 800-38E: XTS-AES Mode for Confidentiality on Storage Devices](https://doi.org/10.6028/NIST.SP.800-38E) — NIST, January 2010. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — D. McGrew, IETF, January 2008. Accessed 2026-11-24.
- [Python cryptography, symmetric encryption modes](https://cryptography.io/en/latest/hazmat/primitives/symmetric-encryption/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
