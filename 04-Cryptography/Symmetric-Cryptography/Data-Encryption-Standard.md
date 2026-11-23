---
title: Data Encryption Standard
aliases:
  - DES
  - Data Encryption Standard
tags:
  - cryptography
  - symmetric
  - algorithm
  - historical
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Data Encryption Standard

> [!info]+ Key idea
>
> DES is a 16-round Feistel block cipher with a 64-bit block and a 56-bit key, standardised in 1977 and the first widely deployed modern cipher. Its structure was sound, but its 56-bit key is now trivially breakable by brute force, so DES is obsolete and must never be used for new systems.

## What this note covers

This note explains DES in detail: its history, overall Feistel structure, the initial and final permutations, the round function with its expansion, S-boxes and P-permutation, and the key schedule. It includes the required round diagram, worked numeric examples, and a full explanation of why DES is no longer secure. It also covers the cryptanalytic history and the transition to Triple-DES and AES.

The note draws on [[Feistel-Networks]], [[Substitution-and-Permutation]], [[Confusion-and-Diffusion]], and [[Key-Scheduling]], and it connects to [[Triple-DES]] and [[Advanced-Encryption-Standard]]. The attacks that broke it are in [[Brute-Force-Attacks-Crypto]], [[Differential-Cryptanalysis]], and [[Linear-Cryptanalysis]].

> [!warning]+ Historical algorithm only
>
> DES must not be used for any new encryption. Its 56-bit key can be recovered by brute force with modest resources, and its 64-bit block is too small for high-volume data. Everything here is for understanding the design and its historical role. Use AES ([[Advanced-Encryption-Standard]]) or ChaCha20 ([[ChaCha20]]) instead.

## History

DES originated in the early 1970s at IBM, where a team led by Horst Feistel developed a cipher called Lucifer. In 1973 the United States National Bureau of Standards, now NIST, issued a call for a standard encryption algorithm for unclassified government data. IBM submitted a modified Lucifer design. The National Security Agency reviewed it, influenced the S-box design and reduced the key length, and the result was published as Federal Information Processing Standard 46 (FIPS 46) in 1977.

The key-length reduction from Lucifer's 128 bits to 56 bits was controversial. Critics suspected the NSA had deliberately weakened the cipher to make it breakable by intelligence agencies while keeping it strong enough for commercial use. Later research vindicated the S-box design: when differential cryptanalysis was rediscovered publicly in the late 1980s, it turned out that DES's S-boxes were specifically chosen to resist it, a technique the NSA had known about for years. The key length, however, proved to be the cipher's downfall.

DES was widely adopted, especially in banking and finance. It remained a federal standard until NIST withdrew it in 2005, after it had been effectively broken by brute force in the late 1990s. Its structure heavily influenced subsequent designs, and its immediate successor, Triple-DES, simply applies DES multiple times; see [[Triple-DES]].

## Overall structure

DES is a block cipher with a 64-bit block size and a 56-bit key. The 64-bit key is supplied with 8 parity bits, one per byte, which are ignored by the algorithm, leaving 56 effective key bits.

Encryption proceeds as follows:

1. The 64-bit plaintext passes through an initial permutation IP, which rearranges the bits.
2. The result is split into two 32-bit halves, $L_0$ and $R_0$.
3. Sixteen identical rounds of Feistel processing are applied, each with a distinct 48-bit subkey derived from the main key.
4. The two halves are swapped after the last round and passed through the inverse initial permutation $IP^{-1}$, also called the final permutation, to produce the 64-bit ciphertext.

The Feistel round follows the standard form described in [[Feistel-Networks]]:

\[
L_i = R_{i-1}
\]
\[
R_i = L_{i-1} \oplus f(R_{i-1}, K_i)
\]

where $f$ is the DES round function and $K_i$ is the 48-bit subkey for round $i$. Because the structure is Feistel, decryption uses the same algorithm with the subkeys applied in reverse order, $K_{16}$ through $K_1$.

The diagram below shows the DES rounds with quoted labels and no semicolons inside the diagram text.

```mermaid
flowchart TD
    P["64-bit plaintext"] --> IP["Initial permutation IP"]
    IP --> SPLIT["Split into L0 and R0"]
    SPLIT --> R1["Round 1 with subkey K1"]
    R1 --> R2["Round 2 with subkey K2"]
    R2 --> RDOTS["Rounds 3 through 15"]
    RDOTS --> R16["Round 16 with subkey K16"]
    R16 --> SWAP["Swap halves"]
    SWAP --> FP["Final permutation IP inverse"]
    FP --> C["64-bit ciphertext"]
```

Each round takes the previous right half and the round subkey, computes the function $f$, and XORs the result into the left half. After 16 rounds the halves are swapped so the final output aligns with the initial permutation convention.

## The round function f

The round function $f(R, K)$ takes a 32-bit right half and a 48-bit subkey and produces a 32-bit output. It has four steps.

```mermaid
flowchart LR
    R["32-bit right half R"] --> E["Expansion E to 48 bits"]
    K["48-bit subkey K i"] --> XOR["XOR"]
    E --> XOR
    XOR --> SB["Eight S-boxes, 6 bits to 4 bits each"]
    SB --> PBOX["P-permutation of 32 bits"]
    PBOX --> OUT["32-bit output of f"]
```

### Step 1: Expansion permutation E

The 32-bit right half is expanded to 48 bits by repeating certain bits. The expansion table selects the 32 input bits into 48 positions, with some bits used twice. The first few output bits, for example, are taken from input positions 32, 1, 2, 3, 4, 5, so bit 1 and its neighbours reappear. The purpose is twofold: it makes the 48-bit result the same size as the subkey so they can be XORed, and it creates diffusion because one input bit influences two S-boxes.

### Step 2: XOR with the subkey

The 48-bit expanded value is XORed with the 48-bit round subkey $K_i$. This is the only place where the key enters the round, and it is where key dependence is introduced.

### Step 3: Eight S-boxes

The 48-bit result is divided into eight groups of 6 bits. Each group enters a different S-box, and each S-box maps 6 input bits to 4 output bits, producing a total of 32 bits. The S-boxes are the source of non-linearity (confusion) in DES; see [[Substitution-and-Permutation]].

Each S-box is a 4 by 16 table. To use it, take the 6 input bits $b_1 b_2 b_3 b_4 b_5 b_6$. The outer bits $b_1 b_6$ select one of four rows, and the middle four bits $b_2 b_3 b_4 b_5$ select one of sixteen columns. The entry at that row and column is a number from 0 to 15, which is written as 4 output bits.

Worked example. Suppose S-box 1 receives the 6 bits `101011`. The outer bits are `11` (binary 3), selecting row 3. The middle bits are `0101` (binary 5), selecting column 5. The value in S-box 1 at row 3, column 5 determines the 4-bit output. This table is fixed by the standard and is not derived from the key; the key only changes which 6-bit groups reach the S-boxes.

The S-boxes were designed so that changing a single input bit changes at least two output bits, giving strong avalanche behaviour. They were also designed to resist differential cryptanalysis, as later confirmed.

### Step 4: P-permutation

The 32 outputs of the eight S-boxes are rearranged by a fixed permutation P. This spreads the outputs across the 32-bit result, providing diffusion so that the bits from one S-box influence several S-boxes in the next round. The output of P is the output of $f$.

## The DES key schedule

The 56-bit effective key is expanded into sixteen 48-bit subkeys. The schedule is described in detail in [[Key-Scheduling]]; here is the DES-specific summary.

1. The 64-bit key passes through Permuted Choice 1 (PC-1), which discards the 8 parity bits and rearranges the remaining 56 bits.
2. The 56 bits are split into two 28-bit halves, $C_0$ and $D_0$.
3. For each round, both halves are rotated left by 1 or 2 bits according to a fixed schedule of 16 shifts. The shift amounts are 1, 1, 2, 2, 2, 2, 2, 2, 1, 2, 2, 2, 2, 2, 2, 1.
4. The rotated 56-bit value passes through Permuted Choice 2 (PC-2), which selects 48 bits in a fixed order to form the subkey $K_i$.

Each subkey uses 48 of the 56 key bits, and over the 16 rounds every key bit appears in about 14 subkeys. The schedule is mostly linear, which is a design weakness, and DES has a handful of weak keys for which all subkeys are identical; see [[Key-Scheduling]].

## Worked numeric example of one round

Use a simplified illustration of the round mechanics with small values. Let the right half be $R = 0\text{x}00000001$ (only the least significant bit set) and let the round subkey be arbitrary. After expansion, the set bit appears in two positions because expansion repeats certain bits. The S-box outputs therefore differ in two places, and the P-permutation spreads those differences across the 32-bit output. After XOR with the left half, roughly two bits of the left half change in this single round. Over 16 rounds, the avalanche effect makes every output bit depend on every input bit.

This illustrates why DES's round count is 16: a single round provides only local diffusion, and many rounds are needed for full diffusion. The design target was that no reduced-round attack could beat brute force.

## DES decryption

Because DES is a Feistel cipher, decryption is identical to encryption except that the subkeys are used in reverse order. If encryption uses $K_1, K_2, \ldots, K_{16}$, decryption uses $K_{16}, K_{15}, \ldots, K_1$. The round function $f$ need not be invertible, which is the defining Feistel advantage. This symmetry simplified DES hardware implementations substantially.

## Why DES is no longer secure

DES's failure is due primarily to its key length, with block size as a secondary concern.

### Brute-force key search

A 56-bit key gives $2^{56}$ possibilities, about $7.2 \times 10^{16}$. On average, an attacker needs to try half of them, $2^{55}$, to find the right key. This was considered infeasible in 1977 but became practical as computing power grew and as attacks could be parallelised.

A series of public challenges demonstrated the collapse:

- In 1997, a distributed internet effort recovered a DES key in about 96 days.
- In 1998, the Electronic Frontier Foundation built a dedicated machine called Deep Crack, costing roughly 250,000 dollars, which recovered a DES key in 56 hours.
- In 1999, Deep Crack working with the distributed network recovered a key in about 22 hours.

These results proved that DES offered no meaningful protection against a determined attacker. Any cipher with a 56-bit key is now considered broken by brute force. The relationship between key length and security level is covered in [[Cryptographic-Security-Levels]] and [[Brute-Force-Attacks-Crypto]].

### Small block size

DES's 64-bit block creates a second problem in high-volume encryption. By the birthday bound ([[Birthday-Bound]]), after encrypting roughly $2^{32}$ blocks (about 32 GB) under one key, the chance of a repeated ciphertext block becomes significant. Repeated blocks leak information about repeated plaintexts and enable attacks against some modes. Modern ciphers use 128-bit blocks to avoid this; see [[Block-Ciphers]].

### Cryptanalysis

DES has no known shortcut attack that breaks all 16 rounds faster than brute force in a practical sense, which is a testament to the quality of its S-boxes. Differential cryptanalysis ([[Differential-Cryptanalysis]]) breaks reduced-round DES faster than brute force but requires an impractical amount of chosen plaintext for the full cipher. Linear cryptanalysis ([[Linear-Cryptanalysis]]) likewise breaks reduced-round versions and can attack full DES with about $2^{43}$ known plaintexts, which is less than brute force in theory but still impractical in most settings. The practical break remains the short key.

### Related weaknesses

- Weak and semi-weak keys exist because of the linear key schedule; see [[Key-Scheduling]].
- DES provides confidentiality only and is malleable; it needs a mode with authentication, but its small block and deprecated status make the point moot.
- Its 64-bit block and 56-bit key are both below modern minimums.

## Standards status

NIST withdrew DES as a federal standard in 2005. The algorithm is deprecated everywhere. Triple-DES ([[Triple-DES]]), which applies DES two or three times with different keys, was introduced as a stopgap and is itself now deprecated for new encryption. AES ([[Advanced-Encryption-Standard]]), standardised as FIPS 197 in 2001, is the replacement and remains the recommended block cipher.

> [!warning]+ Do not implement DES
>
> Modern libraries may still offer DES for legacy interoperability, but there is no reason to choose it for new code. Any new design should use AES-GCM or ChaCha20-Poly1305. Using DES today would be a serious security error.

## DES in context

DES's historical importance is hard to overstate. It was the first public, standardised modern cipher, and it drove the commercial adoption of cryptography in banking, finance, and later computing. Its Feistel structure became a blueprint for many later ciphers, including Blowfish, Twofish, and Camellia. The public scrutiny it attracted helped establish the modern norm that cryptographic algorithms should be published and analysed openly, in line with Kerckhoffs's principle ([[Kerckhoffs-Principle]]).

The controversy over its key length also shaped the field. It highlighted the difference between an algorithm being well designed and having adequate parameters, and it motivated the longer keys required by AES and modern protocols. The story is a concrete example of why security parameters must be re-evaluated as computing power grows.

## The DES challenges in detail

The series of public DES challenges provides concrete evidence of the key's weakness.

In 1997, RSA Laboratories issued a challenge with a prize for recovering a DES key from a given ciphertext. A distributed network of volunteers across the internet found the key after about 96 days, demonstrating that ordinary hardware connected by the internet could break DES.

In 1998, the Electronic Frontier Foundation built a dedicated machine called Deep Crack. It used 1,536 custom chips, cost roughly 250,000 dollars, and recovered a DES key in 56 hours. The design was published openly, showing that the engineering was accessible to anyone with the budget.

In 1999, Deep Crack combined with the distributed network recovered another key in about 22 hours. The trend was unmistakable: DES was no longer a serious barrier.

These challenges are educational because they show how brute-force cost scales with key length and how parallelisation and custom hardware reduce the time. Adding bits to a key multiplies the work by two each time, which is why moving from 56 bits to 128 bits is such a decisive change.

## Common misconceptions

DES's structure was flawed. In fact the Feistel structure and S-boxes were sound; the key length was the problem.

Differential cryptanalysis broke DES in practice. It breaks reduced-round versions, but full 16-round DES resisted it; brute force was the practical break.

Triple-DES is just as broken as DES. It is not; three-key 3DES has about 112 bits of effective strength, though it is still deprecated; see [[Triple-DES]].

A longer DES key would fix everything. The 64-bit block would remain a problem for large data volumes.

## Summary

DES is a 16-round Feistel block cipher with a 64-bit block and a 56-bit effective key. It applies an initial permutation, sixteen rounds whose function $f$ consists of a 32-to-48 bit expansion, XOR with a 48-bit subkey, eight 6-to-4 bit S-boxes, and a P-permutation, then a final permutation. Its key schedule derives sixteen subkeys from the master key. The structure was strong and resistant to differential cryptanalysis, but the 56-bit key is breakable by brute force, as the EFF's Deep Crack machine demonstrated in 56 hours in 1998, and the 64-bit block is too small for high volumes. DES was withdrawn as a standard in 2005 and must not be used for new systems; use AES or ChaCha20 instead.

## References

- [FIPS 46-3: Data Encryption Standard](https://csrc.nist.gov/pubs/fips/46-3/final) — National Institute of Standards and Technology, 1999. Accessed 2026-11-24.
- [NIST SP 800-67 Revision 2: Recommendation for the Triple Data Encryption Algorithm Block Cipher](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-67r2.pdf) — National Institute of Standards and Technology, 2017. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [Cryptography and Network Security: Principles and Practice](https://www.pearson.com/en-us/subject-catalog/p/cryptography-and-network-security-principles-and-practice/P200000003364) — William Stallings, Pearson, 8th edition, 2022. Accessed 2026-11-24.
- [Differential Cryptanalysis of DES-like Cryptosystems](https://doi.org/10.1007/0-387-34805-0_7) — Eli Biham and Adi Shamir, Journal of Cryptology, 1991. Accessed 2026-11-24.
- [Applied Cryptanalysis: Breaking Ciphers in the Real World](https://www.wiley.com/en-us/Applied+Cryptanalysis-p-9780470114854) — Mark Stamp and Richard M. Low, Wiley, 2007. Accessed 2026-11-24.
