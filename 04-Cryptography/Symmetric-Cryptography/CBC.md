---
title: CBC Mode
aliases:
  - Cipher Block Chaining
  - CBC
tags:
  - cryptography
  - symmetric
  - block-cipher-mode
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# CBC Mode

> [!info]+ Key idea
>
> CBC chains each plaintext block into the next by XORing it with the previous ciphertext block before encryption. This hides repeated plaintext blocks, but the mode provides no authentication and is malleable, so it must not be used alone.

## Introduction

Cipher Block Chaining, written CBC, was designed to remove the most obvious weakness of [[ECB]]. In ECB, identical plaintext blocks become identical ciphertext blocks. CBC breaks that pattern by mixing the previous ciphertext block into the current plaintext block before encryption. Because ciphertext blocks differ from one message to the next (provided the starting value is chosen properly), two equal plaintext blocks in the same message normally encrypt to different ciphertext blocks.

CBC is defined in NIST SP 800-38A from December 2001 and was for decades the most widely used confidentiality mode. It appeared in TLS versions before 1.3, in IPsec, in many file and disk encryption systems, and in countless application protocols. Its long history is also a warning: numerous padding-oracle attacks exploited applications that used CBC without proper authentication ([[Padding-Oracle-Vulnerabilities]]). Modern designs prefer an AEAD mode such as AES-GCM ([[GCM]]).

## How CBC works

The message is split into blocks of the cipher's block size. For AES the block size is 128 bits, or 16 bytes. An initial value called the initialization vector, written IV, starts the chain. The IV is exactly one block long and does not need to be secret, but it must be chosen carefully.

Encryption for block $i$ is:

$$C_i = E_K(P_i \oplus C_{i-1})$$

with the special first case:

$$C_1 = E_K(P_1 \oplus IV)$$

Decryption reverses the steps:

$$P_i = D_K(C_i) \oplus C_{i-1}$$

$$P_1 = D_K(C_1) \oplus IV$$

Here $\oplus$ denotes bitwise XOR, $E_K$ is block cipher encryption under key $K$, and $D_K$ is block cipher decryption. The XOR is what makes the mode "chaining": the ciphertext of block $i-1$ becomes the mask for block $i$.

The diagram shows two blocks of CBC encryption. The IV plays the role of the previous ciphertext block for the first block.

```mermaid
flowchart LR
    IV["IV, 16 bytes for AES"] --> X1["XOR"]
    P1["Plaintext block P1"] --> X1
    X1 --> E1["AES encryption with key K"]
    E1 --> C1["Ciphertext block C1"]
    C1 --> X2["XOR"]
    P2["Plaintext block P2"] --> X2
    X2 --> E2["AES encryption with key K"]
    E2 --> C2["Ciphertext block C2"]
    C2 --> X3["XOR for the next block"]
```

Decryption runs the block cipher backwards and then XORs with the previous ciphertext block. The previous ciphertext block is already available in the received message, so decryption of different blocks can happen in parallel even though encryption cannot.

## Required inputs and parameters

CBC needs:

- A secret key $K$, typically 128, 192, or 256 bits for AES.
- An initialization vector $IV$ of exactly one block, 16 bytes for AES.
- Plaintext padded to a whole number of blocks. CBC is a block-oriented mode and therefore needs a padding scheme such as PKCS#7 ([[Padding-Schemes]]).

The IV is not a secret. It is usually stored or transmitted alongside the ciphertext, often as the first block of the encrypted record. A common format is `IV || ciphertext || MAC`, where the MAC covers all preceding fields.

### IV requirements

For CBC, the IV must be unpredictable to an attacker before the plaintext is chosen. In practice this means generating it uniformly at random with a cryptographically secure generator ([[Key-and-Nonce-Generation]]). Merely being unique is not enough. If an attacker can predict the IV, a chosen-plaintext attack can distinguish messages: the attacker picks $P_1 = IV_{guessed} \oplus X$ and observes whether the result matches a previous encryption of $X$.

Random 128-bit IVs make collisions negligible for realistic message counts. The IV must also never be reused with the same key for messages where this unpredictability matters, because reuse reveals whether the first plaintext blocks are equal and can expose common prefixes.

## Parallelization and error propagation

Encryption is inherently sequential. Block $i$ cannot be encrypted until block $i-1$ exists, because the previous ciphertext is the mask. Hardware implementations can pipeline the AES rounds, but across blocks the dependency remains.

Decryption is parallelizable. Every plaintext block needs only the current ciphertext block and the previous ciphertext block, both of which are already present in the message. This is one reason CBC remained attractive for large stored data even though encryption was slow.

Error propagation is limited but important:

- A bit flip in ciphertext block $C_i$ completely randomises plaintext block $P_i$ because the block cipher output changes unpredictably.
- The same bit flip also flips the corresponding bit in $P_{i+1}$, because $C_i$ is used as the XOR mask for the next block during decryption.
- Blocks after $i+1$ are unaffected.

Deleting or inserting a whole ciphertext block shifts all subsequent plaintext blocks, which produces garbage from that point onward. An attacker who knows some plaintext can use this controlled corruption to modify specific plaintext bits.

## Why CBC alone lacks authentication

Confidentiality and integrity are different security services. CBC provides only confidentiality. It does not tell the receiver whether the ciphertext was modified.

The malleability is algebraic. From the decryption equation:

$$P_i = D_K(C_i) \oplus C_{i-1}$$

Consider flipping bit $j$ of the previous ciphertext block $C_{i-1}$. During decryption, this flips bit $j$ of $P_i$ in a completely predictable way, while $P_{i-1}$ becomes randomised. An attacker who can guess the original plaintext of $P_i$ can therefore change it to any desired value with the same length, at the cost of corrupting one neighbouring block. This is enough to change a monetary amount, a status flag, or a filename in a record.

CBC also has no way to detect block reordering or replay. A reordered ciphertext block decrypts to a different plaintext block, and nothing in CBC signals the change.

The fix is to add a message authentication code over the IV, the ciphertext, and any associated cleartext metadata, using encrypt-then-MAC composition ([[Authenticated-Encryption]]). The MAC key should be independent of the encryption key. Even then, CBC remains vulnerable to padding-oracle attacks if the receiver distinguishes padding errors from MAC errors or leaks timing differences ([[Padding-Oracle-Vulnerabilities]]). A safer choice is to abandon CBC in favour of AEAD.

## Security limitations

- No authentication or integrity by itself.
- Malleable through controlled modification of the previous ciphertext block.
- Requires correct, unpredictable IV generation.
- Requires padding, which creates an oracle if error handling is sloppy.
- Encryption is sequential, which limits throughput on parallel hardware.
- Reveals message length up to block granularity, and padding can leak a little more.
- Plaintext equality is hidden within a message, but equal messages under the same key with equal IVs produce equal ciphertexts.

## Common mistakes

- Reusing a fixed IV, especially a string literal. This removes the randomness that CBC depends on.
- Using a sequential counter as the IV. It is predictable, which defeats the CPA requirement.
- Treating the IV as secret. It is not, and hiding it does not fix a bad IV.
- Assuming that encryption alone protects data from tampering. This is the most damaging CBC misconception.
- Verifying a MAC before checking padding but leaking different error messages or timing for the two checks. That recreates a padding oracle.
- Implementing custom padding checks that return early on the first bad byte.
- Using CBC in a new protocol when AES-GCM or ChaCha20-Poly1305 is available.

## Recommended use cases

CBC is a legacy option today. It may still be encountered in:

- Older TLS cipher suites and older IPsec configurations, where it should be disabled in favour of AEAD suites.
- Interoperability with systems that cannot be upgraded.
- Educational examples that demonstrate why authenticated encryption was invented.

For new systems, prefer AES-GCM when AES hardware acceleration exists, or ChaCha20-Poly1305 where software performance and constant-time behaviour matter ([[AEAD-Comparison]]). If disk encryption is the goal, XTS-AES is the standard choice, with its own limitations ([[XTS]]).

## Comparison at a glance

| Property | CBC behaviour |
|---|---|
| Inputs | Key, random 16-byte IV, padded plaintext |
| IV requirement | Unpredictable, random, never repeated |
| Deterministic | No, when the IV is random |
| Encryption parallelizable | No |
| Decryption parallelizable | Yes |
| Error propagation | One block randomised, one bit flipped in next block |
| Padding required | Yes |
| Integrity | None |
| Recommended for new systems | No |

## References

- [NIST SP 800-38A: Recommendation for Block Cipher Modes of Operation, Methods and Techniques](https://doi.org/10.6028/NIST.SP.800-38A) — NIST, Morris Dworkin, December 2001. Accessed 2026-11-24.
- [RFC 5246: The Transport Layer Security Protocol Version 1.2](https://www.rfc-editor.org/rfc/rfc5246) — IETF, August 2008, section 6.2.3.2 and implementation note on padding timing. Accessed 2026-11-24.
- [NIST SP 800-38D: Galois/Counter Mode and GMAC](https://doi.org/10.6028/NIST.SP.800-38D) — NIST, November 2007. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — D. McGrew, IETF, January 2008. Accessed 2026-11-24.
- [Python cryptography, symmetric encryption modes](https://cryptography.io/en/latest/hazmat/primitives/symmetric-encryption/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
