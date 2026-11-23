---
title: Substitution and Permutation
aliases:
  - Substitution and Permutation
  - S-boxes and P-boxes
tags:
  - cryptography
  - symmetric
  - design-principles
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Substitution and Permutation

> [!info]+ Key idea
>
> Substitution replaces values with other values, while permutation rearranges the positions of values. Modern symmetric ciphers alternate these two simple operations many times to build transformations that are easy to compute but hard to reverse without the key.

## What this note covers

This note explains the two primitive operations from which nearly all symmetric ciphers are built: substitution and permutation. It defines S-boxes and P-boxes, shows worked examples of each, explains why substitution provides confusion and permutation provides diffusion, and describes how they combine in round functions. It also surveys classical substitution and transposition ciphers as historical ancestors.

The note builds on [[Secret-Key-Encryption]] and feeds into [[Confusion-and-Diffusion]], [[Feistel-Networks]], [[Substitution-Permutation-Networks]], and [[Data-Encryption-Standard]]. Classical examples are in [[Monoalphabetic-Substitution-Cipher]] and [[Transposition-Ciphers]].

## Substitution: replacing values

Substitution means replacing each element of a message with a different element according to a fixed rule. In a simple letter cipher, the rule might be "replace A with Q, B with F," and so on. The rule is the key. Decryption uses the reverse rule.

In modern block ciphers, substitution is performed by a lookup table called an S-box (substitution box). An S-box maps an $m$-bit input to an $n$-bit output, where typically $m = n$ for an invertible transformation. For example, DES uses eight S-boxes, each mapping 6 bits to 4 bits, while AES uses one 8-bit-to-8-bit S-box applied to every byte.

A small 4-bit S-box can be written as a table. Suppose the S-box $S$ is defined by:

| Input (hex) | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A | B | C | D | E | F |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Output (hex) | E | 4 | D | 1 | 2 | F | B | 8 | 3 | A | 6 | C | 5 | 9 | 0 | 7 |

If the input nibble is $2$ (hex), the output is $S(2) = D$ (hex). If the input is $A$, the output is $S(A) = 6$. For the cipher to be decryptable, the S-box must be a bijection, meaning every output value appears exactly once in the table. Checking the table above, each hex digit from 0 to F appears exactly once, so it is invertible.

The critical property of a cryptographic S-box is non-linearity. If the S-box output were a linear function of the input, for example $S(x) = 3x + 5 \bmod 16$, the whole cipher could be broken by solving a system of linear equations. Non-linear S-boxes are what make algebraic attacks hard. The AES S-box is carefully designed with a specific algebraic structure over a finite field; see [[Finite-Fields]] and [[AES-SubBytes]].

> [!note]+ Why S-boxes are small
>
> A full S-box for a 128-bit block would need $2^{128}$ entries, which is impossible to store. Real ciphers therefore use small S-boxes (typically 4 to 8 bits) applied in parallel to pieces of the block, then mix the results with permutations. This is the essence of the substitution-permutation design.

## Permutation: rearranging positions

Permutation means rearranging the positions of bits without changing their values. If the input is the bit string $b_0 b_1 b_2 b_3$, a permutation might output $b_2 b_0 b_3 b_1$. No bit is added or lost; they are simply moved.

In block ciphers, a bit permutation is often called a P-box (permutation box). Its job is diffusion: spreading the influence of each input bit across many output bits so that changing one plaintext bit changes many ciphertext bits. This connects directly to the avalanche effect discussed in [[Confusion-and-Diffusion]].

A worked 8-bit example. Let the input byte have bits numbered $b_7 b_6 b_5 b_4 b_3 b_2 b_1 b_0$ (where $b_7$ is the most significant bit). Define the permutation $P$ that produces the output in the order:

\[
(b_3, b_0, b_7, b_4, b_1, b_6, b_5, b_2)
\]

If the input is the byte with bits $1\,0\,1\,1\,0\,0\,1\,0$ (that is $b_7=1, b_6=0, b_5=1, b_4=1, b_3=0, b_2=0, b_1=1, b_0=0$), then applying the order above gives:

- output bit 7 = $b_3 = 0$
- output bit 6 = $b_0 = 0$
- output bit 5 = $b_7 = 1$
- output bit 4 = $b_4 = 1$
- output bit 3 = $b_1 = 1$
- output bit 2 = $b_6 = 0$
- output bit 1 = $b_5 = 1$
- output bit 0 = $b_2 = 0$

So the output byte is $0\,0\,1\,1\,1\,0\,1\,0$. Notice that the number of 1 bits is preserved (three 1s in, three 1s out), because a permutation only moves bits.

A permutation is linear, which means it cannot by itself provide security. An attacker who knows the permutation can undo it trivially. Permutations are powerful only when combined with non-linear substitutions and key mixing.

## Combining substitution and permutation

Shannon's insight, formalised in his 1949 paper and explained in [[Confusion-and-Diffusion]], was that a secure cipher can be built by alternating layers of substitution and permutation:

- substitution creates confusion by making the relationship between the key and the ciphertext complicated and non-linear;
- permutation creates diffusion by spreading each plaintext bit over many ciphertext bits, hiding statistical structure.

A single round of such a network looks like this:

```mermaid
flowchart LR
    IN["Input block"] --> SBOX["Substitution layer: small S-boxes"]
    SBOX --> PBOX["Permutation layer: rearrange bit positions"]
    PBOX --> KEY["Mix in round key with XOR"]
    KEY --> OUT["Output of one round"]
```

The output of one round becomes the input of the next. After many rounds, a single input bit has diffused across the whole block, and the non-linear S-boxes have made the relation to the key extremely complex. AES applies this pattern in its SubBytes, ShiftRows, MixColumns, and AddRoundKey steps; see [[AES-SubBytes]], [[AES-ShiftRows]], and [[AES-MixColumns]].

Two design rules make the combination strong:

- The S-boxes must be non-linear and have good avalanche properties, so a small input change produces a large output change.
- The permutation must spread bits widely, so that the outputs of different S-boxes are mixed together in the next round. This is why AES's MixColumns and ShiftRows steps exist: they ensure that each byte in a round depends on several bytes from the previous round.

## Worked example: two rounds of a miniature SPN

Let us build a tiny educational SPN with a 4-bit block, a single 4-bit S-box $S$ (the one in the table above), and a permutation $P$ that reverses the bit order. We use two rounds with round keys $K_1 = 0101_2$ and $K_2 = 0011_2$. The round is: XOR the key, apply $S$, then apply $P$.

Let the plaintext be $P_0 = 1100_2$ (hex C).

Round 1:
1. XOR with $K_1$: $1100 \oplus 0101 = 1001_2$ (hex 9).
2. Apply S-box: $S(9) = A$ (hex) $= 1010_2$.
3. Apply permutation (reverse bits): $1010 \rightarrow 0101_2$.

Round 2:
1. XOR with $K_2$: $0101 \oplus 0011 = 0110_2$ (hex 6).
2. Apply S-box: $S(6) = B$ (hex) $= 1011_2$.
3. Apply permutation (reverse bits): $1011 \rightarrow 1101_2$.

Ciphertext: $1101_2$ (hex D).

To decrypt, reverse the steps in reverse order. The permutation is its own inverse when it simply reverses bits, but a general permutation needs its inverse table. The S-box must be invertible (it is, in our table). The XOR uses the same key again. This demonstrates both the reversibility and the fact that each round mixes the bits more thoroughly. A real cipher uses 128-bit blocks, 8-bit S-boxes, well-chosen permutations, and 10 or more rounds.

## Classical ancestors

The classical ciphers in this module are pure substitution or pure permutation, which is exactly why they are weak.

A monoalphabetic substitution cipher replaces each letter with one fixed substitute; see [[Monoalphabetic-Substitution-Cipher]]. It is substitution without permutation, so letter frequencies survive and frequency analysis breaks it. A Vigenere cipher uses several substitutions in rotation; see [[Vigenere-Cipher]]. It hides single-letter frequencies but is broken by looking at repeated patterns and key-length statistics.

A transposition cipher rearranges the letters but does not change them; see [[Transposition-Ciphers]]. It is permutation without substitution, so letter frequencies are completely preserved and anagram-style attacks recover the message.

Modern ciphers combine both ideas and repeat them many times, which is why they resist the statistical attacks that destroy classical ciphers. The key lesson: neither operation alone is enough; their careful alternation under many round keys is what creates a secure cipher.

## S-box design criteria

A cryptographic S-box is not chosen arbitrarily. Good S-boxes satisfy several criteria:

- Bijectivity (for invertible ciphers), so decryption is possible.
- Non-linearity, to resist linear cryptanalysis ([[Linear-Cryptanalysis]]).
- Good differential uniformity, meaning input differences do not produce predictable output differences, to resist differential cryptanalysis ([[Differential-Cryptanalysis]]).
- The avalanche criterion: flipping one input bit flips roughly half the output bits on average.
- No fixed points or opposite fixed points where avoidable, meaning $S(x) \neq x$ and $S(x) \neq \bar{x}$ for all $x$, which prevents trivial characteristics.

The AES S-box is constructed mathematically as the multiplicative inverse in the finite field $GF(2^8)$ followed by an affine transformation. This construction has provable resistance properties; see [[Finite-Fields]] and [[AES-SubBytes]]. DES S-boxes were designed in the 1970s with criteria that were partly classified at the time, and later research showed they were well chosen against differential cryptanalysis.

## Substitution across the ages

Substitution is the oldest cryptographic operation. The Caesar cipher ([[Caesar-Cipher]]) is a shift substitution with 26 possible alphabets. The monoalphabetic substitution cipher ([[Monoalphabetic-Substitution-Cipher]]) uses an arbitrary permutation of the alphabet, which greatly increases the key space but preserves letter frequencies. The Vigenere cipher ([[Vigenere-Cipher]]) uses several substitution alphabets in rotation to flatten those frequencies. The Playfair cipher ([[Playfair-Cipher]]) substitutes pairs of letters using a grid. Each step improved on the last, but all were eventually broken because they lacked either confusion or diffusion.

Modern S-boxes are the descendants of these ideas, but with a crucial difference: they are small, non-linear, and designed with specific mathematical properties. An 8-bit S-box like AES's has only 256 entries, small enough to analyse exhaustively, yet its non-linearity is carefully chosen. The AES S-box is built from the multiplicative inverse in the finite field $GF(2^8)$, an operation with strong non-linear properties, followed by an affine transformation that complicates algebraic attacks; see [[Finite-Fields]] and [[AES-SubBytes]]. DES uses eight different 6-to-4-bit S-boxes whose design criteria were classified for years; see [[Data-Encryption-Standard]].

The size of an S-box is a trade-off. A larger S-box gives stronger non-linearity per lookup but needs more memory and makes analysis harder. A smaller S-box is cheap to implement but must be combined with strong diffusion to be secure. Lightweight ciphers often use 4-bit S-boxes to save area, accepting that they need more rounds.

## Permutation across the ages

Transposition ciphers ([[Transposition-Ciphers]]) were the classical pure permutation designs. Rail fence and columnar transposition rearrange letters without changing them, so letter frequencies survive exactly. Their modern descendants are bit and byte permutations inside round functions.

DES uses an expansion permutation that both enlarges the right half and creates diffusion, followed by a P-permutation after the S-boxes; see [[Data-Encryption-Standard]]. AES uses ShiftRows, which cyclically shifts rows of the state matrix, and MixColumns, which mixes bytes within each column using linear algebra over $GF(2^8)$; see [[AES-ShiftRows]] and [[AES-MixColumns]].

A permutation is linear, so it cannot by itself resist algebraic attacks. Its job is to spread the non-linear outputs of the S-boxes so that the next round's S-boxes receive inputs depending on many previous S-box outputs. This is why ciphers alternate the two operations rather than grouping them.

## How layers reinforce each other

The interaction between substitution and permutation is what produces the avalanche effect ([[Confusion-and-Diffusion]]). Consider what happens to a single input bit over several rounds. In the substitution layer, if the bit enters an S-box, the S-box's non-linearity and avalanche property cause several output bits to change. The permutation layer then moves those changed bits to different positions, so they enter different S-boxes in the next round. After a few rounds, the single input bit influences every part of the block.

This is why a cipher with weak diffusion needs more rounds. If the permutation moves bits only short distances, it takes many rounds for a change to spread across the block. If the permutation spreads bits widely, fewer rounds are needed. The branch number, discussed in [[Substitution-Permutation-Networks]], quantifies this property.

Designers check the result with avalanche tests: flip one input bit and count how many output bits change. A good design gives roughly half. They also test resistance to differential and linear cryptanalysis ([[Differential-Cryptanalysis]], [[Linear-Cryptanalysis]]).

## Common mistakes

Using a linear or affine S-box, which makes the whole cipher solvable with linear algebra.

Using a permutation that does not spread bits far enough, leaving parts of the block only weakly mixed.

Reusing the same S-box for every purpose without checking its properties; some ciphers use several different S-boxes to avoid symmetry.

Assuming that a large S-box is automatically better; implementation cost and side-channel behaviour matter.

Choosing S-boxes by hand without published analysis. Use standard, well-studied S-boxes.

## How S-boxes are constructed

There are two main approaches to building an S-box. The first is random generation with testing: generate a table by secure randomness, then measure its non-linearity, differential uniformity, and avalanche behaviour, keeping only candidates that pass. This works but requires expensive search and yields no design rationale.

The second approach is mathematical construction. The AES S-box is the prime example: take the multiplicative inverse of each byte in the finite field $GF(2^8)$, then apply an affine transformation over $GF(2)$. The inverse function has excellent non-linearity and low differential uniformity, and the affine step removes fixed points and complicates algebraic description; see [[AES-SubBytes]] and [[Finite-Fields]]. DES S-boxes were designed with hand-crafted criteria that were partly classified at the time; later analysis confirmed they were chosen to resist differential cryptanalysis, a technique the design team apparently knew about years before it was published.

The choice affects implementation. A mathematically defined S-box can be computed on the fly, saving memory, while a random table must be stored. Both approaches are legitimate provided the resulting box meets the design criteria and has been publicly analysed.

## Summary

Substitution replaces values using non-linear S-boxes, creating confusion. Permutation rearranges bit positions using P-boxes, creating diffusion. Neither is secure alone: substitution alone preserves position patterns and permutation alone preserves value statistics. Secure ciphers alternate many rounds of both, mixing in round keys each time. S-boxes must be non-linear, invertible where required, and resistant to differential and linear attacks; permutations must spread bits widely. These two operations are the building blocks of Feistel networks and substitution-permutation networks, and hence of DES and AES.

## References

- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [FIPS 46-3: Data Encryption Standard](https://csrc.nist.gov/pubs/fips/46-3/final) — National Institute of Standards and Technology, 1999. Accessed 2026-11-24.
- [Communication Theory of Secrecy Systems](https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf) — Claude E. Shannon, Bell System Technical Journal, 1949. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://www.cryptoplexity.org/) — Jonathan Katz and Yehuda Lindell, CRC Press, 3rd edition, 2020. Accessed 2026-11-24.
- [Cryptography and Network Security: Principles and Practice](https://www.pearson.com/en-us/subject-catalog/p/cryptography-and-network-security-principles-and-practice/P200000003364) — William Stallings, Pearson, 8th edition, 2022. Accessed 2026-11-24.
- [Handbook of Applied Cryptography](https://cacr.uwaterloo.ca/hac/) — Alfred Menezes, Paul van Oorschot, and Scott Vanstone, CRC Press, 1996. Accessed 2026-11-24.
