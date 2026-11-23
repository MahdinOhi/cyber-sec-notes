---
title: Substitution-Permutation Networks
aliases:
  - SPN
  - Substitution-Permutation Network
tags:
  - cryptography
  - symmetric
  - design-principles
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Substitution-Permutation Networks

> [!info]+ Key idea
>
> A substitution-permutation network encrypts the entire block in each round by alternating a layer of non-linear S-boxes for confusion with a layer of bit-shuffling and mixing for diffusion, plus key mixing. AES is the most important example.

## What this note covers

This note explains the substitution-permutation network (SPN), the round structure used by AES. It covers the substitution layer, the permutation and mixing layer, key mixing, the requirement that all components be invertible, the number of rounds, and the wide-trail design strategy. It works through a small numerical SPN example and compares SPNs with Feistel networks.

The note builds on [[Substitution-and-Permutation]], [[Confusion-and-Diffusion]], and [[Feistel-Networks]], and it leads into [[Advanced-Encryption-Standard]] and [[AES-Internal-Architecture]].

## Definition and structure

A substitution-permutation network is a block cipher design in which each round transforms the entire block through a sequence of layers:

1. a substitution layer, made of small S-boxes, which provides confusion;
2. a permutation or linear mixing layer, which provides diffusion;
3. a key-mixing layer, which combines the round key with the data, usually with XOR.

Between rounds, the full block is carried forward, unlike a Feistel network which handles one half at a time. Because every component must be reversible for decryption, the S-boxes must be invertible and the mixing layer must be a bijection.

The diagram below shows the layers of one round.

```mermaid
flowchart TD
    IN["Input block for round i"] --> KEY["Key mixing layer: XOR with round key K i"]
    KEY --> SUB["Substitution layer: parallel S-boxes"]
    SUB --> PERM["Diffusion layer: permutation and linear mixing"]
    PERM --> OUT["Output block for round i"]
    OUT --> NEXT["Feeds the next round"]
```

The order of the layers can vary between designs. Some ciphers mix the key at the start, some at the end, and some do both. AES applies AddRoundKey first in round 1, then SubBytes, ShiftRows, MixColumns, and finally AddRoundKey again; see [[AES-Internal-Architecture]].

## The substitution layer

The substitution layer consists of several small S-boxes operating in parallel on pieces of the block. A block of 128 bits might be divided into sixteen 8-bit bytes, with one S-box applied to each byte. The S-boxes are the only non-linear part of the cipher, so they are the main source of confusion.

For an SPN to be decryptable, each S-box must be a bijection: a one-to-one mapping from its input space to its output space. The AES S-box maps each 8-bit byte to another 8-bit byte and is invertible because it is built from the multiplicative inverse in the finite field $GF(2^8)$ followed by an affine transformation; see [[Finite-Fields]] and [[AES-SubBytes]].

The strength of the S-box determines the cipher's resistance to linear and differential cryptanalysis ([[Linear-Cryptanalysis]], [[Differential-Cryptanalysis]]). Designers choose S-boxes with high non-linearity, low differential uniformity, and good avalanche behaviour.

## The diffusion layer

The diffusion layer spreads the output of each S-box across the inputs of several S-boxes in the next round. Without it, an attacker could analyse each S-box independently, and the cipher would be little stronger than a set of independent small substitutions.

Diffusion is achieved with a combination of:

- permutations, which move bits or bytes to new positions (for example AES's ShiftRows, described in [[AES-ShiftRows]]);
- linear mixing transformations, which combine several input elements into each output element (for example AES's MixColumns, described in [[AES-MixColumns]]).

The diffusion layer must be a bijection so it can be inverted during decryption. It is linear over the relevant algebraic structure, typically $GF(2)$ for bit permutations or $GF(2^8)$ for byte mixing.

The quality of diffusion is measured by its branch number, a concept formalised by Rijmen and Daemen. The branch number of a linear transformation $L$ is:

\[
\mathcal{B}(L) = \min_{x \neq 0} \big( \mathrm{wt}(x) + \mathrm{wt}(L(x)) \big)
\]

where $\mathrm{wt}(x)$ is the number of non-zero components of $x$. A higher branch number means that a small change in the input produces a change in many output components. AES's MixColumns has branch number 5, which is optimal for a 4-byte transformation, meaning that a single non-zero input byte produces at least four non-zero output bytes.

## Key mixing

Key mixing combines the round key with the data, almost always using XOR because it is fast, invertible, and simple:

\[
X_i \leftarrow X_i \oplus K_i
\]

Since XOR is its own inverse, the same operation undoes it during decryption with the same round key. The round keys $K_i$ are derived from the main key by a key schedule ([[Key-Scheduling]]), which must produce round keys that are distinct and not trivially related.

Key mixing ensures that without the key, an attacker cannot compute the intermediate values even if they know the substitution and permutation layers, which are public. This is the practical expression of Kerckhoffs's principle ([[Kerckhoffs-Principle]]).

## Worked numerical example of a miniature SPN

Build a tiny educational SPN with a 4-bit block, one 4-bit S-box $S$, and a permutation $P$ that reverses the bit order. Use two round keys $K_1 = 0101_2$ and $K_2 = 0011_2$. Let the substitution table be the same as in [[Substitution-and-Permutation]]:

| Input (hex) | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A | B | C | D | E | F |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Output (hex) | E | 4 | D | 1 | 2 | F | B | 8 | 3 | A | 6 | C | 5 | 9 | 0 | 7 |

A round is: XOR key, apply S-box, apply permutation. Plaintext $X_0 = 1100_2$ (hex C).

Round 1:
1. Key mixing: $1100 \oplus 0101 = 1001_2$ (hex 9).
2. Substitution: $S(9) = A$ (hex) $= 1010_2$.
3. Permutation (reverse bits): $1010 \rightarrow 0101_2$.

Round 2:
1. Key mixing: $0101 \oplus 0011 = 0110_2$ (hex 6).
2. Substitution: $S(6) = B$ (hex) $= 1011_2$.
3. Permutation (reverse bits): $1011 \rightarrow 1101_2$.

Ciphertext $= 1101_2$ (hex D).

Decryption reverses the layers. The permutation inverse of a bit reversal is the same reversal. The S-box inverse is read from the table by swapping rows and columns: for example since $S(9) = A$, the inverse satisfies $S^{-1}(A) = 9$. XOR with the same key undoes key mixing. Working backwards from $1101_2$: reverse bits gives $1011_2$, $S^{-1}(B) = 6$, XOR $0011$ gives $0101_2$; reverse bits gives $1010_2$, $S^{-1}(A) = 9$, XOR $0101$ gives $1100_2$, the plaintext. This confirms every SPN layer is invertible.

## Number of rounds

Like any iterated cipher, an SPN needs enough rounds that diffusion is complete and no shortcut attack exists. The round count depends on the strength of the diffusion layer and S-boxes.

AES uses 10 rounds for 128-bit keys, 12 for 192-bit keys, and 14 for 256-bit keys; see [[AES-Key-Sizes-and-Rounds]]. These numbers were chosen with a security margin above the best known attacks. DES, a Feistel cipher, uses 16 rounds partly because its diffusion is slower.

If an SPN has too few rounds, differential and linear attacks can exploit partial diffusion. Reduced-round AES variants are studied in cryptanalysis, and attacks on 7-round AES-128 exist in academic literature, though full AES remains secure.

## The wide-trail design strategy

AES was designed using the wide-trail strategy, developed by Joan Daemen and Vincent Rijmen. The idea is to guarantee resistance to differential and linear cryptanalysis by proving a lower bound on the number of active S-boxes in any characteristic.

An active S-box is one whose input difference is non-zero (for differential cryptanalysis) or whose input mask is non-zero (for linear cryptanalysis). Each active S-box contributes a probability penalty, because no S-box has a perfectly likely difference or a perfectly biased linear approximation. If the diffusion layer ensures that any multi-round characteristic must pass through many active S-boxes, the total probability becomes too small to exploit.

The branch number of the diffusion layer is what makes the strategy work: a transformation with a high branch number forces many active S-boxes in consecutive rounds. This gives a provable bound on the security of the round structure, independently of the specific S-box content.

## Comparison with Feistel networks

| Aspect | Substitution-permutation network | Feistel network |
|---|---|---|
| Units transformed per round | Whole block | One half of the block |
| Component invertibility | All components must be invertible | Round function need not be invertible |
| Decryption implementation | Needs inverse S-boxes and inverse mixing | Same structure, reversed round keys |
| Diffusion speed | Fast, full block each round | Slower, half block each round |
| Typical round count | 10 to 14 in AES | 16 in DES |
| Examples | AES, Serpent, PRESENT | DES, Blowfish, Twofish, Camellia |

The choice is a trade-off. SPNs diffuse quickly and suit modern processors well. Feistel networks save implementation cost because encryption and decryption share code. Both are capable of high security when designed properly.

## Security and implementation notes

An SPN's security rests on the four properties discussed throughout this module: a non-linear, well-designed S-box layer; a diffusion layer with a high branch number; a sound key schedule; and enough rounds. If any is weak, the cipher fails.

In software, the S-box lookup can leak information through cache timing if the lookup index depends on secret data. AES implementations therefore use bitslicing or hardware instructions such as AES-NI to avoid table lookups. This is a side-channel concern rather than a flaw in the SPN design itself; see [[Side-Channel-Attacks]] in Module 6.

In hardware, the linear diffusion layer is cheap to implement as wiring, and the S-boxes dominate the area. SPNs are therefore popular in constrained hardware as well, with lightweight ciphers such as PRESENT using a compact 4-bit S-box and a bit permutation.

## The branch number in detail

The branch number is the key quantitative tool in SPN design. For a linear transformation $L$ operating on $t$ words, the branch number is defined as

\[
\mathcal{B}(L) = \min_{x \neq 0} \left( \mathrm{wt}(x) + \mathrm{wt}(L(x)) \right)
\]

where $\mathrm{wt}(x)$ counts the non-zero words in $x$. A transformation with branch number $B$ guarantees that if the input has $a$ non-zero words, the output has at least $B - a$ non-zero words.

AES's MixColumns operates on four bytes and has branch number 5. If one input byte is non-zero, the output must have at least four non-zero bytes; if two input bytes are non-zero, the output has at least three. This is the maximum possible for a 4-word transformation.

Why does this matter for security? In differential cryptanalysis, an active S-box is one with a non-zero input difference. Each active S-box multiplies the probability of a characteristic by a factor less than one. If the diffusion layer guarantees that any two-round characteristic passes through at least a certain number of active S-boxes, the total probability becomes astronomically small. This is the wide-trail strategy, and the branch number provides the proof. See [[Differential-Cryptanalysis]] and [[AES-MixColumns]].

## Design history and the AES competition

SPNs were studied in the 1980s and 1990s. The cipher SAFER and the SEED cipher used SPN-like structures, but the most influential example is Rijndael, designed by Joan Daemen and Vincent Rijmen, which was selected as AES in 2000; see [[Advanced-Encryption-Standard]].

The AES competition, run by NIST, required candidates to be efficient, simple, and secure against all known attacks. Rijndael's SPN structure, combined with the wide-trail design method, gave it a strong security argument and excellent performance across platforms. Its S-box has a compact algebraic description, and its linear layers are cheap to implement, which is why it won.

Another notable SPN is Serpent, an AES finalist that uses a conservative design with many rounds and small S-boxes. PRESENT is a lightweight SPN for constrained devices, using a 4-bit S-box and a bit permutation. These examples show that the SPN structure is flexible enough for very different environments.

## Common pitfalls

Using an S-box that is not invertible when the cipher needs decryption.

A diffusion layer with a low branch number, allowing attacks with few active S-boxes.

Too few rounds, leaving exploitable partial diffusion.

Implementing S-box lookups with data-dependent table access, which leaks through cache timing; see [[Side-Channel-Attacks]] in Module 6. AES-NI avoids this.

Assuming that the inverse S-box is the same as the forward one; in AES it is not.

## Decryption in an SPN

Because every SPN layer must be invertible, decryption applies the inverse layers in reverse order. If encryption runs key mixing, substitution, permutation, then the decryption of a round runs the inverse permutation, the inverse S-box, and the same key mixing, because XOR is its own inverse. The round keys are therefore used in reverse order, just as in a Feistel cipher, but the operations themselves differ between the two directions.

The inverse permutation is computed from the forward one by inverting the position mapping: if the forward permutation sends input position $i$ to output position $p(i)$, the inverse sends position $p(i)$ back to $i$. The inverse S-box is the lookup table with rows and columns exchanged. In AES the inverse S-box is a separate published table, because the forward S-box is not an involution; see [[AES-SubBytes]]. MixColumns is inverted by multiplying by the inverse matrix over $GF(2^8)$; see [[AES-MixColumns]].

This need for explicit inverse components is the main implementation cost of an SPN compared with a Feistel network. In hardware the extra logic consumes area, and in software the inverse S-box table consumes cache. The benefit is faster diffusion and a simpler security analysis through the wide-trail method.

## Historical note on SPN analysis

The substitution-permutation structure was studied long before AES. In the 1980s, researchers analysed simplified SPNs and developed many of the attacks that modern ciphers must resist. The wide-trail strategy emerged from this work, turning SPN design from an art into a discipline with provable bounds. When NIST ran the AES competition in 1997 to 2000, the finalists were required to resist differential, linear, and other known attacks, and the winning design Rijndael came with a particularly clear security argument grounded in its SPN structure. This history is a good example of how public competition and academic analysis improve cryptographic designs; see [[Cryptographic-Standards-and-Recommendations]].

## Summary

A substitution-permutation network applies three layers per round to the whole block: non-linear S-boxes for confusion, a permutation and linear mixing layer for diffusion, and XOR with a round key. Every component must be invertible, which means the S-boxes and mixing layer have explicit inverses. The diffusion layer's branch number measures how strongly it spreads changes and determines how many S-boxes any attack must activate. AES is the leading SPN, using the wide-trail strategy to prove resistance to differential and linear cryptanalysis. Compared with Feistel networks, SPNs diffuse faster but need separate inverse components for decryption.

## References

- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [The Design of Rijndael: AES - The Advanced Encryption Standard](https://link.springer.com/book/10.1007/978-3-662-04722-4) — Joan Daemen and Vincent Rijmen, Springer, 2002. Accessed 2026-11-24.
- [Communication Theory of Secrecy Systems](https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf) — Claude E. Shannon, Bell System Technical Journal, 1949. Accessed 2026-11-24.
- [FIPS 46-3: Data Encryption Standard](https://csrc.nist.gov/pubs/fips/46-3/final) — National Institute of Standards and Technology, 1999. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://www.cryptoplexity.org/) — Jonathan Katz and Yehuda Lindell, CRC Press, 3rd edition, 2020. Accessed 2026-11-24.
- [Cryptography and Network Security: Principles and Practice](https://www.pearson.com/en-us/subject-catalog/p/cryptography-and-network-security-principles-and-practice/P200000003364) — William Stallings, Pearson, 8th edition, 2022. Accessed 2026-11-24.
