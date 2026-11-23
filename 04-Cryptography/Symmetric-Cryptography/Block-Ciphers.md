---
title: Block Ciphers
aliases:
  - Block Cipher
tags:
  - cryptography
  - symmetric
  - foundations
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Block Ciphers

> [!info]+ Key idea
>
> A block cipher encrypts data in fixed-size chunks called blocks, using a secret key to apply a complex, reversible transformation to each block. Modern block ciphers are iterated: they repeat a simple round function many times, and they are the foundation of AES and historically DES.

## What this note covers

This note explains what a block cipher is, how it processes fixed-size blocks, and how it is built from repeated rounds. It compares the two dominant round structures (Feistel networks and substitution-permutation networks), explains why a mode of operation is required to encrypt messages longer than one block, and surveys important block ciphers. It also introduces block size, padding, and the security notions that apply to a block cipher considered as an idealised building block.

This note builds on [[Secret-Key-Encryption]] and leads into [[Feistel-Networks]], [[Substitution-Permutation-Networks]], [[Data-Encryption-Standard]], and [[Advanced-Encryption-Standard]]. Padding is covered in [[Padding-Schemes]] and the modes that use block ciphers in [[ECB]], [[CBC]], and [[CTR]].

## Definition and basic idea

A block cipher is a deterministic cipher that encrypts a fixed number of bits at a time. That fixed chunk is called a block. If the block size is $n$ bits, then the cipher maps an $n$-bit plaintext block to an $n$-bit ciphertext block:

\[
E_K : \{0,1\}^n \rightarrow \{0,1\}^n
\]

The key $K$ selects which of many possible permutations is applied. For a fixed key, the mapping is a bijection (a one-to-one and onto function), which means every plaintext block maps to exactly one ciphertext block and every ciphertext block corresponds to exactly one plaintext block. This reversibility is what makes decryption possible.

Two parameters define a block cipher:

- The block size $n$. AES uses $n = 128$ bits (16 bytes). DES uses $n = 64$ bits (8 bytes).
- The key size, which may differ from the block size. AES supports 128, 192, and 256-bit keys; DES uses a 56-bit key.

Determinism is important: encrypting the same block twice with the same key gives the same ciphertext. This is fine for a single block, but it creates a serious pattern leak when a whole message is encrypted as many blocks using the simplest mode, as explained below and in [[ECB]].

## Internals: iterated round structure

A secure block cipher is not a single simple mathematical operation. It is an iterated cipher: it applies a relatively simple round function repeatedly, each time under a different subkey derived from the main key.

If there are $r$ rounds, the process looks like this:

\[
X_0 = P
\]
\[
X_i = F(X_{i-1}, K_i) \quad \text{for } i = 1, 2, \ldots, r
\]
\[
C = X_r
\]

Here $X_0$ is the plaintext block, $X_i$ is the intermediate value after round $i$, $F$ is the round function, $K_i$ is the round key (or subkey) for round $i$, and $C$ is the final ciphertext. The round keys are produced by a key schedule, covered in [[Key-Scheduling]].

Why repeat a simple function instead of designing one complicated function? Shannon's insight, developed in [[Confusion-and-Diffusion]], was that a small number of simple rounds that each provide confusion (making the relationship between key and ciphertext complex) and diffusion (spreading each plaintext bit across many ciphertext bits) produce a transformation that is easy to implement but hard to analyse without the key. After enough rounds, changing one plaintext bit changes about half of the ciphertext bits, an effect called the avalanche effect.

The two most important ways to arrange the rounds are Feistel networks and substitution-permutation networks.

## Feistel networks

A Feistel network splits the block into two halves, left $L$ and right $R$. In each round, the right half is passed through a round function $f$ together with a round key, and the result is combined with the left half using XOR. The halves are then swapped. For round $i$:

\[
L_i = R_{i-1}
\]
\[
R_i = L_{i-1} \oplus f(R_{i-1}, K_i)
\]

where $\oplus$ denotes bitwise exclusive-OR. The great advantage of this structure is that decryption uses the same code as encryption: simply feed the ciphertext back through the rounds with the round keys in reverse order. The round function $f$ does not even need to be invertible, which gives the designer great freedom. DES is a Feistel cipher; see [[Feistel-Networks]] and [[Data-Encryption-Standard]].

## Substitution-permutation networks

A substitution-permutation network, or SPN, treats the whole block at once and alternates two kinds of layers in every round:

- a substitution layer made of small S-boxes (lookup tables) that provide confusion, and
- a permutation layer (a bitwise rearrangement) that provides diffusion.

A round key is mixed in, usually with XOR, at each round. Unlike a Feistel network, the S-boxes must be invertible so that decryption can undo each round. AES is an SPN cipher; see [[Substitution-Permutation-Networks]] and [[AES-Internal-Architecture]].

The diagram below contrasts the two structures at a high level.

```mermaid
flowchart TD
    subgraph F["Feistel network"]
        FP["Split block into L and R"] --> FR["Round: L new equals R old, R new equals L old XOR f of R old"]
        FR --> FS["Swap halves each round"]
        FS --> FO["Output recombined halves"]
    end
    subgraph S["Substitution-permutation network"]
        SP["Whole block enters"] --> SS["Substitution layer with S-boxes"]
        SS --> PP["Permutation layer spreads bits"]
        PP --> SK["XOR round key"]
        SK --> SO["Repeat for all rounds"]
    end
```

In the Feistel path only one half is transformed per round and the halves are swapped, which is why decryption is the reverse key order. In the SPN path the entire block passes through substitution and permutation layers every round, which tends to diffuse faster but requires invertible components.

## Block size and its consequences

The block size matters for both security and convenience.

DES's 64-bit block means $2^{64}$ possible input blocks. That sounds large, but when a mode like CBC processes many gigabytes under one key, the chance of repeating a block (a collision) becomes non-negligible, and an attacker can exploit repeated blocks to leak information. This is related to the birthday bound, covered in [[Birthday-Bound]]. Modern ciphers use 128-bit blocks, for which $2^{128}$ possible blocks make such collisions utterly infeasible in practice.

The block size also determines how data must be handled when the message length is not an exact multiple of the block size. The last partial block must be padded. Padding schemes are covered in [[Padding-Schemes]].

A cipher with a small block size is problematic even with a large key. This is why Triple-DES, which inherits DES's 64-bit block, is deprecated not only for its effective key length but also for its small block size in high-volume settings; see [[Triple-DES]].

## Encrypting more than one block: modes of operation

A block cipher by itself encrypts exactly one block. To encrypt a message of arbitrary length, a mode of operation describes how to apply the block cipher repeatedly. This module covers the principal modes:

- Electronic Codebook mode ([[ECB]]) encrypts each block independently. It is insecure because identical plaintext blocks give identical ciphertext blocks, so patterns in the plaintext show through. The classic illustration is an image encrypted with ECB in which the outline of the picture remains visible.
- Cipher Block Chaining mode ([[CBC]]) XORs each plaintext block with the previous ciphertext block before encryption, with an initialization vector ([[Initialization-Vectors]]) for the first block. This hides patterns but requires padding and is malleable without a MAC.
- Counter mode ([[CTR]]) turns the block cipher into a stream cipher by encrypting a counter value and XORing the result with the plaintext. It needs careful counter management ([[Counter-Management]]) and a unique nonce ([[Nonces]]).
- Galois/Counter Mode ([[GCM]]) adds authentication to counter mode and is the recommended modern choice; see [[GCM]] and [[AEAD]].

The crucial point is that the security of a message often depends more on the mode and the correct use of nonces and initialization vectors than on the block cipher itself. A perfect block cipher used in ECB leaks patterns; a good mode with a reused nonce can fail catastrophically.

## Worked example: a toy 4-bit block cipher

To see the round idea concretely, consider a deliberately tiny educational cipher with a 4-bit block (values 0 to 15) and a round function consisting of a 4-bit S-box followed by a rotation. This is not secure; it only illustrates the mechanics.

Let the round function $f$ be "add the round key modulo 16, then replace each value with its S-box output," where for simplicity the S-box is the identity in this illustration (a real S-box is non-linear and is defined in [[Substitution-and-Permutation]]). Let the plaintext block be $P = 3$ and let there be two rounds with round keys $K_1 = 5$ and $K_2 = 7$, using the simple iterated form $X_i = (X_{i-1} + K_i) \bmod 16$.

Round 1: $X_1 = (3 + 5) \bmod 16 = 8$.
Round 2: $X_2 = (8 + 7) \bmod 16 = 15 \bmod 16 = 15$.
Ciphertext: $C = 15$.

Decryption subtracts the keys in reverse order: $(15 - 7) \bmod 16 = 8$, then $(8 - 5) \bmod 16 = 3$, recovering $P = 3$. This shows the round structure and the reverse-key-order decryption idea. A real cipher's round function is far more complex, non-linear, and differs per round only in the subkey, and reversing it requires invertible components or the Feistel trick.

## Security notions for a block cipher

A block cipher is often idealised as a pseudorandom permutation, or PRP. Informally, a PRP is a family of permutations (one per key) that cannot be distinguished from a truly random permutation by an attacker with realistic computing power. This notion is defined in [[Computational-Security]] and depends on the random-oracle and standard models discussed there.

The main attacks on block ciphers are:

- Exhaustive key search, whose cost depends on key length. See [[Brute-Force-Attacks-Crypto]].
- Differential cryptanalysis, which studies how differences in input pairs propagate through rounds; see [[Differential-Cryptanalysis]].
- Linear cryptanalysis, which finds linear approximations to the cipher's behaviour; see [[Linear-Cryptanalysis]].
- Meet-in-the-middle attacks, which defeat some multiple-encryption constructions; see [[Meet-in-the-Middle-Attacks]] and the discussion of [[Triple-DES]].

A block cipher is considered secure if no attack recovers the key or distinguishes the cipher from a random permutation faster than brute force. DES, for example, is resistant to differential and linear cryptanalysis relative to its design era, but its 56-bit key makes it trivially breakable by exhaustive search today.

## Important block ciphers

| Cipher | Block size | Key size | Structure | Status |
|---|---|---|---|---|
| DES | 64 bits | 56 bits | Feistel, 16 rounds | Broken by brute force, obsolete |
| Triple-DES | 64 bits | 112 or 168 bits (effective 112) | Feistel, DES applied 2 or 3 times | Deprecated for new systems |
| AES | 128 bits | 128, 192, 256 bits | Substitution-permutation, 10 to 14 rounds | Current standard |
| Blowfish | 64 bits | 32 to 448 bits | Feistel | Legacy, small block |
| Twofish | 128 bits | up to 256 bits | Feistel-like | AES finalist, still respected |
| Camellia | 128 bits | 128, 192, 256 bits | Feistel-like | Standardised, used in some systems |

For new systems, AES is the primary recommendation, with ChaCha20 (a stream cipher, see [[ChaCha20]]) as the alternative where AES hardware acceleration is unavailable. DES and Triple-DES must not be used for new encryption; they appear in this module only for historical understanding.

## A concrete illustration of the ECB pattern leak

The need for a mode of operation is best seen with a picture-like example. Imagine a simple black-and-white image stored as pixel bytes and encrypted block by block with ECB ([[ECB]]). Because every block of identical pixels encrypts to the same ciphertext block, the large uniform regions of the image remain uniform in the ciphertext. An observer can see the outline of the picture even without the key. This is not a weakness of the block cipher; it is a weakness of using a deterministic cipher independently on each block.

CBC fixes this by chaining blocks: each plaintext block is XORed with the previous ciphertext block before encryption, so identical plaintext blocks at different positions give different ciphertext blocks. CTR fixes it by generating a keystream from a nonce and counter, so the block cipher never sees the plaintext directly. Both require careful handling of the IV or nonce ([[Initialization-Vectors]], [[Nonces]]).

A second illustration concerns repeated fields. If a database encrypts a status field with ECB, rows with the same status produce the same ciphertext, leaking how many rows share each status. This is a real class of information leak in systems that encrypt individual database fields without a mode.

## Design trade-offs in block ciphers

Designers must balance several competing goals.

Block size affects both security and performance. A larger block reduces birthday-bound collisions but makes the cipher slower and complicates padding. 128 bits is the modern compromise.

Key size affects brute-force resistance and key-management cost. Longer keys are better up to the point where the protocol, not the cipher, is the weakest link.

Round count affects security and speed. More rounds improve diffusion and resistance to cryptanalysis but increase latency. Designers choose the smallest number of rounds with a comfortable security margin.

Structure affects implementation. Feistel networks reuse code for encryption and decryption, which saves area in hardware. Substitution-permutation networks diffuse faster but need inverse components.

## Common mistakes

Using ECB because it is the default in some libraries; always choose an authenticated mode.

Using a block cipher without a mode at all, which only works for exactly one block.

Padding incorrectly or leaking padding validity; see [[Padding-Schemes]].

Choosing a cipher with a 64-bit block for high-volume data; see [[Triple-DES]].

Confusing the block size with the key size. AES-128 has a 128-bit block and a 128-bit key; these are different parameters.

## Summary

A block cipher is a keyed permutation over a fixed-size block, built by iterating a round function under derived subkeys. Feistel networks and substitution-permutation networks are the two main designs, differing in whether they transform half the block per round or the whole block at once. Because a block cipher encrypts only one block, a mode of operation is needed for longer messages, and the mode plus correct nonce handling often determines real-world security. A 128-bit block is the modern norm because smaller blocks leak information through collisions at high data volumes. The current standard block cipher is AES; DES and Triple-DES are obsolete or deprecated and must not be used in new systems.

## References

- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [FIPS 46-3: Data Encryption Standard](https://csrc.nist.gov/pubs/fips/46-3/final) — National Institute of Standards and Technology, 1999. Accessed 2026-11-24.
- [NIST SP 800-38A: Recommendation for Block Cipher Modes of Operation](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://www.cryptoplexity.org/) — Jonathan Katz and Yehuda Lindell, CRC Press, 3rd edition, 2020. Accessed 2026-11-24.
- [Cryptography and Network Security: Principles and Practice](https://www.pearson.com/en-us/subject-catalog/p/cryptography-and-network-security-principles-and-practice/P200000003364) — William Stallings, Pearson, 8th edition, 2022. Accessed 2026-11-24.
- [Handbook of Applied Cryptography](https://cacr.uwaterloo.ca/hac/) — Alfred Menezes, Paul van Oorschot, and Scott Vanstone, CRC Press, 1996. Accessed 2026-11-24.
