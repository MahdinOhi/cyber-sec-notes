---
title: ECB Mode
aliases:
  - Electronic Codebook
  - ECB
tags:
  - cryptography
  - symmetric
  - block-cipher-mode
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# ECB Mode

> [!info]+ Key idea
>
> ECB encrypts each plaintext block independently with the same key. It is the simplest block cipher mode, but equal plaintext blocks always produce equal ciphertext blocks, so it reveals patterns and is not safe for messages longer than one block.

## Introduction

Electronic Codebook mode, usually shortened to ECB, is the oldest and simplest way to use a block cipher. A block cipher such as AES encrypts exactly one fixed-size block at a time. AES has a block size of 128 bits, which is 16 bytes. If a message is longer than 16 bytes, something must decide how the cipher is applied repeatedly. ECB makes that decision in the most direct way possible: split the message into 16-byte blocks and encrypt every block separately with the same key.

The name comes from old codebooks, where each plaintext word or phrase had a fixed entry in a book and a clerk looked up the corresponding code word. In ECB, each possible plaintext block plays the role of a codebook entry. Because the mapping from plaintext block to ciphertext block is fixed for a given key, the same input block always produces the same output block. That property is the source of both ECB's simplicity and its fatal weakness.

NIST SP 800-38A, published in December 2001, defines ECB as one of five confidentiality modes of operation for an approved symmetric key block cipher. The standard includes it for historical reasons and for restricted uses, not as a general-purpose encryption mode. Understanding ECB is still important because it is the baseline against which all other modes are explained, and because developers continue to select it by accident when a library default is left unchanged.

## How ECB works

The message is divided into blocks of exactly the block size $n$ of the underlying cipher. For AES, $n = 128$ bits. If the final block is shorter, a padding scheme (see [[Padding-Schemes]]) must add bytes until the block is complete. ECB itself does not define padding.

For each block index $i$, encryption and decryption are:

$$C_i = E_K(P_i)$$

$$P_i = D_K(C_i)$$

Here $E_K$ is the block cipher encryption function under secret key $K$, $D_K$ is its inverse, $P_i$ is the $i$-th plaintext block, and $C_i$ is the $i$-th ciphertext block. There is no feedback from one block to the next. There is no initialization vector and no nonce. The only secret is the key.

A concrete illustration with 16-byte AES blocks:

| Block | Plaintext bytes (illustrative) | Operation | Ciphertext bytes (illustrative) |
|---|---|---|---|
| 1 | `HELLO WORLD.....` | `AES_K(block 1)` | `9f1c...` |
| 2 | `HELLO WORLD.....` | `AES_K(block 2)` | `9f1c...` |
| 3 | `SECRET DATA.....` | `AES_K(block 3)` | `4ab2...` |

The two identical plaintext blocks produce byte-for-byte identical ciphertext blocks. This is not a bug in the AES implementation. It is the defining behaviour of ECB.

## Required inputs and parameters

ECB needs only two things:

- A secret key $K$ of a length supported by the block cipher. AES supports 128, 192, and 256-bit keys.
- The plaintext, expressed as a sequence of complete blocks. ECB requires the caller to supply padding when the last block is short.

There is no IV, no nonce, and no counter. This makes ECB deterministic: encrypting the same plaintext under the same key twice gives exactly the same ciphertext. Determinism is useful in a few narrow settings, such as encrypting a single random block or deriving other primitives, but it is exactly what breaks semantic security for longer messages.

## Parallelization and error propagation

ECB is trivially parallelizable in both directions. Every block can be encrypted independently, and every block can be decrypted independently. On modern CPUs with AES hardware instructions, a multi-block ECB operation can be spread over many cores or pipelined deeply. This performance property is real, but it is not a reason to use ECB, because CTR mode ([[CTR]]) is equally parallelizable and does not leak block equality in the same way.

Error propagation is minimal. If a bit flips in ciphertext block $C_i$ during storage or transmission, decryption of that block produces a completely different plaintext block because of the avalanche effect of the block cipher. Blocks $C_{i-1}$ and $C_{i+1}$ are unaffected. This looks attractive, but it also means an attacker can freely swap, delete, duplicate, or reorder whole blocks. Swapping two ciphertext blocks simply swaps the corresponding plaintext blocks. No detection occurs.

## Authentication properties

ECB provides no authentication and no integrity. It is a confidentiality-only mode. An attacker who can modify ciphertext can:

- swap two ciphertext blocks and thereby swap two plaintext blocks;
- duplicate a block and thereby duplicate plaintext;
- delete a block and shift the remaining plaintext;
- replace a block with a previously observed block from another message encrypted with the same key.

None of these changes requires knowing the key. To obtain integrity, a separate message authentication code (MAC) must be applied, and the composition must be chosen carefully. The safe pattern is encrypt-then-MAC, described in [[Authenticated-Encryption]]. Better still, use an AEAD mode such as AES-GCM ([[GCM]]) that provides both services in one construction. See [[Authentication-Failure-Handling]] for what happens when verification fails.

## Why ECB leaks patterns

A secure encryption scheme should hide whether two plaintext blocks are equal. This property is called semantic security under chosen-plaintext attack, written IND-CPA. ECB fails it in the strongest possible way: equality of plaintext blocks is preserved exactly, because the block cipher is a deterministic permutation and the same key is reused for every block.

The consequence is visible pattern leakage. If a message contains repeated headers, repeated field names, repeated XML or JSON structures, or a picture with large areas of one colour, those repetitions survive encryption as repeated ciphertext blocks. The famous ECB penguin demonstration encrypts a bitmap image with ECB. The outline of the penguin remains clearly visible because large regions of identical pixels become regions of identical ciphertext blocks, even though the individual block values look random.

Even without an image, an attacker can learn a great deal:

- Repeated 16-byte records reveal record structure and counts.
- A known plaintext block encrypted elsewhere under the same key can be recognised by searching for its ciphertext block, which is a codebook attack.
- With enough known plaintext, an attacker builds a partial codebook of plaintext-to-ciphertext block pairs and can decrypt any future message that reuses those blocks.

This is why ECB is described as leaking patterns rather than merely being "less secure". The leak is structural and does not depend on a weakness in AES itself.

## Security limitations

The core limitations of ECB are:

- Equal plaintext blocks give equal ciphertext blocks for any message of two or more blocks.
- It is deterministic, so it leaks equality across messages encrypted under the same key.
- It offers no integrity and no replay protection.
- It is vulnerable to block reordering, deletion, and duplication.
- It requires the caller to handle padding correctly, which introduces padding-oracle risk when combined with naive MAC designs ([[Padding-Oracle-Vulnerabilities]]).
- It does not hide message length, and padding can reveal additional length information.

No amount of key length or cipher strength fixes these problems. AES-256 in ECB is still pattern-leaking, because the problem is in the mode, not in the block cipher.

## Common mistakes

- Selecting ECB because it is the default in a low-level API. Many libraries require the caller to name a mode explicitly; ECB is sometimes chosen by newcomers because it needs no IV and therefore looks simpler.
- Assuming that encrypting each block with a different key would fix the issue. It avoids the codebook leak, but managing one key per block is impractical and still provides no integrity.
- Using ECB for database fields that contain repeating values, such as country codes or status flags. Equality of encrypted values becomes visible.
- Using ECB for structured documents, images, or archives, where repeated blocks are guaranteed to occur.
- Believing that adding a MAC fixes pattern leakage. Encrypt-then-MAC with ECB gives integrity but does not make ECB semantically secure. The underlying confidentiality is still weak.
- Comparing raw ECB ciphertexts to test for equal plaintexts. This is exactly the leakage an attacker also exploits.

## Recommended use cases

ECB is appropriate only in narrow situations:

- Encrypting a single 16-byte block when the input is random and no two blocks are ever processed under the same key in a pattern-revealing way.
- As an internal building block inside another construction that provides its own structure, for example a key-wrapping algorithm or the data-encryption step of XTS where the tweak makes each block position distinct ([[XTS]]).
- Teaching and test-vector work, where the goal is to isolate the behaviour of the block cipher itself.

For ordinary applications, the recommendation is to use AES-GCM ([[GCM]]) or ChaCha20-Poly1305 ([[ChaCha20-Poly1305-Implementation]]). If messages may be large and nonce uniqueness cannot be guaranteed, consider a misuse-resistant option ([[Misuse-Resistant-Encryption]]). If storage encryption is the goal, use XTS-AES with the understanding that it still lacks authentication.

## Comparison at a glance

| Property | ECB behaviour |
|---|---|
| Inputs | Key, plaintext blocks, external padding |
| IV or nonce | None |
| Deterministic | Yes |
| Encryption parallelizable | Yes |
| Decryption parallelizable | Yes |
| Error propagation | One block only |
| Integrity | None |
| Pattern leakage | Severe |
| Recommended for new systems | No |

## References

- [NIST SP 800-38A: Recommendation for Block Cipher Modes of Operation, Methods and Techniques](https://doi.org/10.6028/NIST.SP.800-38A) — NIST, Morris Dworkin, December 2001. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — NIST, November 2001. Accessed 2026-11-24.
- [NIST SP 800-38D: Galois/Counter Mode and GMAC](https://doi.org/10.6028/NIST.SP.800-38D) — NIST, November 2007. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — D. McGrew, IETF, January 2008. Accessed 2026-11-24.
- [Python cryptography, symmetric encryption modes](https://cryptography.io/en/latest/hazmat/primitives/symmetric-encryption/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
