---
title: Confusion and Diffusion
aliases:
  - Confusion and Diffusion
  - Shannon's Principles
tags:
  - cryptography
  - symmetric
  - design-principles
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Confusion and Diffusion

> [!info]+ Key idea
>
> Confusion makes the relationship between the key and the ciphertext as complex as possible, while diffusion spreads the influence of each plaintext bit across many ciphertext bits. Together, these two principles from Claude Shannon are the foundation of every modern symmetric cipher design.

## What this note covers

This note explains the two design principles that Claude Shannon identified as the essence of a secure cipher: confusion and diffusion. It defines each precisely, explains how substitution and permutation achieve them, introduces the avalanche effect and the strict avalanche criterion as measurable consequences, and shows how the classical ciphers fail by lacking one or both properties. It also explains how modern ciphers apply the principles round by round.

The note builds on [[Substitution-and-Permutation]] and feeds into [[Feistel-Networks]], [[Substitution-Permutation-Networks]], [[Data-Encryption-Standard]], and [[Advanced-Encryption-Standard]]. The statistical attacks that exploit weak confusion or diffusion are in [[Frequency-Analysis]], [[Differential-Cryptanalysis]], and [[Linear-Cryptanalysis]].

## Historical background

In 1949 the mathematician and engineer Claude Shannon published a paper called "Communication Theory of Secrecy Systems". It is one of the founding documents of modern cryptography. Shannon applied information theory (see [[Information-Theory-Basics]] and [[Entropy]]) to the problem of secrecy and gave the first rigorous treatment of what makes a cipher secure.

Among his many contributions, Shannon identified two properties that a strong cipher should have. He called them confusion and diffusion. His reasoning was that an attacker who sees ciphertext tries to infer either the key or the plaintext by finding statistical relationships. A good cipher destroys such relationships. Confusion attacks the key-ciphertext relationship; diffusion attacks the plaintext-ciphertext relationship.

Shannon also formalised the idea of perfect secrecy (see [[Information-Theoretic-Security]] and [[One-Time-Pad]]), showing that a cipher can be unbreakable if the key has as much entropy as the message. Since that is usually impractical, real ciphers rely on confusion and diffusion to achieve computational security instead.

## Confusion

Confusion means making the relationship between the ciphertext and the key as complicated and non-linear as possible. The goal is that knowing many plaintext-ciphertext pairs should still not reveal the key, because each bit of the ciphertext depends on many bits of the key in a tangled way.

In simple terms: the attacker should be confused about how the key produces the ciphertext.

The main tool for confusion is non-linear substitution, implemented with S-boxes (see [[Substitution-and-Permutation]]). A linear transformation, such as $C = (P + K) \bmod 26$ used by the Caesar cipher ([[Caesar-Cipher]]), provides almost no confusion: a single plaintext-ciphertext pair reveals the key immediately, because $K = C - P \bmod 26$.

A non-linear S-box breaks this. If $S$ is a well-designed 8-bit S-box, knowing that input byte $x$ produces output byte $S(x)$ gives an attacker no direct way to compute the key, because the mapping is a complicated lookup rather than a formula. Confusion is measured by how resistant the S-box is to linear and algebraic approximation.

The diagram below illustrates the idea. With a linear key relation, a pair of values reveals the key; with a non-linear S-box, the path is obscured.

```mermaid
flowchart LR
    subgraph L["Weak confusion, linear"]
        LP["Plaintext P"] --> LA["Add key K"]
        LA --> LC["Ciphertext C reveals K directly"]
    end
    subgraph N["Strong confusion, non-linear"]
        NP["Plaintext P"] --> NX["XOR with key"]
        NX --> NS["Non-linear S-box lookup"]
        NS --> NC["Ciphertext C hides K"]
    end
```

In the linear path, $C - P$ gives $K$. In the non-linear path, the S-box lookup breaks the simple arithmetic relationship, so the attacker cannot solve for $K$ directly.

## Diffusion

Diffusion means spreading the influence of each plaintext bit over many ciphertext bits, so that statistical structure in the plaintext is dissipated. The goal is that changing a single plaintext bit changes roughly half of the ciphertext bits, making it impossible to see patterns such as letter frequencies in the ciphertext.

In simple terms: each plaintext bit should be diffused across the whole ciphertext, so the ciphertext looks random even when the plaintext does not.

The main tool for diffusion is permutation (see [[Substitution-and-Permutation]]), including bit shuffles and linear mixing operations. A P-box moves input bits to different output positions. More powerful mixing, such as AES's MixColumns step ([[AES-MixColumns]]), combines several input bytes into each output byte, so that one input byte influences four output bytes.

Classical substitution ciphers fail at diffusion. In a monoalphabetic substitution cipher ([[Monoalphabetic-Substitution-Cipher]]), each plaintext letter maps to exactly one ciphertext letter regardless of its neighbours. The frequency distribution of English is therefore preserved: the most common ciphertext letter is probably the encoding of "E". Frequency analysis ([[Frequency-Analysis]]) exploits exactly this lack of diffusion. A transposition cipher ([[Transposition-Ciphers]]) preserves letter frequencies completely, so it also fails, though it provides diffusion of position.

## The avalanche effect

The avalanche effect is the observable consequence of good diffusion. It states that a small change in the input, such as flipping one bit, should produce a large and seemingly random change in the output, typically about half of the output bits flipping.

If a cipher has an $n$-bit block, then flipping one input bit should flip approximately $n/2$ output bits. For a 128-bit block, that is about 64 output bits. This makes the relationship between input and output look random.

The strict avalanche criterion (SAC), formalised by Webster and Tavares in 1986, sharpens this: for any single input bit flipped, each output bit should change with probability exactly one half, when averaged over all inputs. In an ideal cipher, flipping input bit $j$ changes output bit $i$ for exactly half of all possible inputs.

A related property is the bit independence criterion, which requires that output bits change independently of one another when an input bit is flipped. These criteria are used to evaluate S-boxes and round functions during cipher design.

A worked numerical illustration. Suppose a 16-bit cipher block is encrypted and then one plaintext bit is flipped. If the cipher has good diffusion, the number of differing ciphertext bits should be near 8. An experiment might produce differences of 7, 9, 6, 10, 8 across five trials, averaging around 8. If instead the differences were 1, 1, 2, 1, 1, the cipher would have poor diffusion and would be vulnerable to analysis.

> [!info]+ How to measure diffusion in practice
>
> Take a fixed key, encrypt a block, flip one plaintext bit, encrypt again, and count how many ciphertext bits differ. Repeat for many input bits and many random blocks. A well-designed cipher gives a distribution centred near half the block length. If the average is far from half, or if some input bits change only a few output bits, diffusion is inadequate.

## How modern ciphers apply both principles

Modern block ciphers apply confusion and diffusion repeatedly, once per round, and the repetition is what makes them strong. After one round, diffusion may be partial; after ten or more rounds, every plaintext bit influences every ciphertext bit, and every key bit affects the whole output.

In a Feistel cipher such as DES (see [[Feistel-Networks]] and [[Data-Encryption-Standard]]):

- Confusion comes from the non-linear S-boxes inside the round function $f$.
- Diffusion comes from the expansion permutation, the S-boxes collectively, and the P-permutation that follows them, which spread each right-half bit across the left half.
- Repeating 16 rounds makes the effect global.

In a substitution-permutation network such as AES (see [[Substitution-Permutation-Networks]] and [[Advanced-Encryption-Standard]]):

- Confusion comes from the SubBytes step, which applies a non-linear S-box to every byte.
- Diffusion comes from ShiftRows and MixColumns, which move bytes around and mix them linearly.
- Repeating 10, 12, or 14 rounds (depending on key size) achieves full diffusion.

The general pattern is captured in the diagram below.

```mermaid
flowchart TD
    START["Plaintext block"] --> R["Round: confuse with S-boxes"]
    R --> D["Round: diffuse with permutation and mixing"]
    D --> K["Round: mix in key"]
    K --> Q{"More rounds?"}
    Q -->|"yes"| R
    Q -->|"no"| CIPHER["Ciphertext block"]
```

Each loop increases both confusion and diffusion. The number of rounds is chosen so that no known attack can exploit partial diffusion faster than brute force. Too few rounds leave exploitable structure, which is why reduced-round versions of ciphers are common targets for cryptanalysis.

## Why classical ciphers fail

Each classical cipher in this module fails the confusion or diffusion test, which is why all of them are insecure.

- Caesar cipher ([[Caesar-Cipher]]): confusion is minimal because a single pair reveals the shift key; diffusion is absent because each letter maps independently. Broken by brute force over 26 keys.
- Monoalphabetic substitution ([[Monoalphabetic-Substitution-Cipher]]): confusion is moderate because the mapping is a permutation of 26 letters, but diffusion is absent, so letter frequencies survive. Broken by frequency analysis.
- Vigenere cipher ([[Vigenere-Cipher]]): confusion improves because the key repeats over multiple letters, but diffusion is still weak and the key length leaks through repeated patterns. Broken by the Kasiski examination and the index of coincidence.
- Playfair cipher ([[Playfair-Cipher]]): operates on pairs of letters, giving some diffusion within a pair, but the digraph frequencies survive. Broken by digraph frequency analysis.
- Hill cipher ([[Hill-Cipher]]): a linear matrix transformation over the alphabet. It provides diffusion across a block of letters but almost no confusion because the whole system is linear, so known-plaintext attack solves for the matrix directly.
- Transposition ciphers ([[Transposition-Ciphers]]): pure diffusion of position, no confusion, and letter frequencies unchanged. Broken by anagram and pattern analysis.

These failures are developed with worked attacks in the classical cipher notes. The unifying lesson: a secure cipher needs non-linearity (for confusion) and widespread mixing (for diffusion), repeated enough times.

## Measuring confusion and diffusion together

Cipher designers evaluate both properties with statistical tests before a design is accepted.

For confusion, they check how well the cipher resists linear approximation and differential characteristics. Linear cryptanalysis ([[Linear-Cryptanalysis]]) looks for linear relations that hold with probability noticeably different from one half; a strong cipher has no such relations with useful bias. Differential cryptanalysis ([[Differential-Cryptanalysis]]) looks for input differences that lead to output differences with high probability; a strong cipher has flat difference distributions.

For diffusion, they use the avalanche tests described earlier, along with diffusion tests that measure how many rounds are needed before every output bit depends on every input bit. AES needs only a couple of rounds for full diffusion, which is one reason its round count can be modest compared with DES.

The wide trail strategy is a design methodology that builds provable resistance to linear and differential attacks by ensuring that any characteristic must pass through many active S-boxes, each contributing a probability penalty. AES was designed using this strategy; see [[Advanced-Encryption-Standard]].

## Quantifying confusion and diffusion

Both principles can be measured. Confusion is evaluated by testing how well the S-boxes resist approximation. Linear cryptanalysis ([[Linear-Cryptanalysis]]) looks for linear equations relating input, output, and key bits that hold with probability noticeably different from one half. The bias of the best such approximation measures the S-box's non-linearity; lower bias is better. Differential cryptanalysis ([[Differential-Cryptanalysis]]) looks for input differences that produce particular output differences with high probability; the maximum differential probability should be low.

Diffusion is evaluated with avalanche tests. The strict avalanche criterion says each output bit should change with probability one half when a single input bit is flipped. The bit independence criterion adds that output bits should change independently. The branch number, introduced in [[Substitution-Permutation-Networks]], measures how many input and output words a linear transformation affects; a high branch number forces many active S-boxes in any differential or linear characteristic, which is the wide-trail strategy used by AES.

These metrics turn a vague design goal into a testable property. A cipher designer can compute them for each component before building the full cipher.

## How the principles guide cipher design

Shannon's principles are not just descriptive; they are prescriptive. When designing a new cipher, the engineer asks two questions at every layer: does this layer make the key relationship harder to understand, and does this layer spread plaintext influence widely?

In a Feistel cipher like DES ([[Feistel-Networks]], [[Data-Encryption-Standard]]), the round function's S-boxes provide confusion, while its expansion and P-permutation provide diffusion across the two halves. Because only one half is transformed per round, diffusion takes several rounds to cover the whole block, which is one reason DES uses 16 rounds.

In an SPN like AES ([[Substitution-Permutation-Networks]], [[Advanced-Encryption-Standard]]), the SubBytes step provides confusion and the ShiftRows plus MixColumns steps provide diffusion across the whole block each round. Faster diffusion allows fewer rounds: AES uses 10, 12, or 14 depending on key size.

Stream ciphers apply the same ideas in a different form: a non-linear state update provides confusion, and rotations across words provide diffusion. ChaCha20's quarter-round function mixes addition, rotation, and XOR to achieve both; see [[ChaCha20]].

## Common misconceptions

Avalanche is not the same as randomness. A cipher can have perfect avalanche and still be linear, and therefore breakable by algebra. The Hill cipher ([[Hill-Cipher]]) diffuses changes across the block but is entirely linear, so a few known plaintexts reveal the key.

Confusion and diffusion are not alternatives. A cipher needs both. Classical substitution had some confusion but no diffusion; transposition had diffusion of position but no confusion. Both are insecure.

More rounds are not always better. Rounds must be well designed; repeating a weak round many times does not create security. What matters is that each round contributes to both principles.

## A worked avalanche measurement

Here is a hypothetical illustration with an 8-bit block, using invented numbers to show how the measurement works rather than reporting real cipher output. Imagine that encrypting `00000000` under a fixed key gives `10110101`. Now flip the first input bit to `10000000` and imagine the result is `01101010`. Compare the two ciphertexts bit by bit:

- Position 1: 1 versus 0, changed
- Position 2: 0 versus 1, changed
- Position 3: 1 versus 1, unchanged
- Position 4: 1 versus 0, changed
- Position 5: 0 versus 1, changed
- Position 6: 1 versus 0, changed
- Position 7: 0 versus 1, changed
- Position 8: 1 versus 0, changed

Seven of eight bits changed. Repeating the experiment for every input bit and many random blocks, a good cipher gives an average near four changes out of eight, the expected value for an 8-bit block. Values far from four, or strong variation between input bits, indicate poor diffusion. This is the practical test a designer runs before more expensive cryptanalysis.

## Summary

Confusion and diffusion are Shannon's two principles for defeating statistical cryptanalysis. Confusion hides the key-ciphertext relationship using non-linear S-boxes; diffusion hides the plaintext-ciphertext relationship using permutations and linear mixing. Their measurable consequence is the avalanche effect: flipping one input bit should flip about half the output bits. Classical ciphers fail because they lack one or both properties, so their statistical structure leaks. Modern ciphers alternate non-linear substitution and bit-spreading permutation over many rounds, accumulating both confusion and diffusion until the ciphertext appears random. AES and DES are concrete realisations of this design philosophy.

## References

- [Communication Theory of Secrecy Systems](https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf) — Claude E. Shannon, Bell System Technical Journal, Vol. 28, No. 4, 1949. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [FIPS 46-3: Data Encryption Standard](https://csrc.nist.gov/pubs/fips/46-3/final) — National Institute of Standards and Technology, 1999. Accessed 2026-11-24.
- [On the Strict Avalanche Criterion of S-boxes](https://doi.org/10.1109/TIT.1986.1057254) — A. F. Webster and S. E. Tavares, IEEE Transactions on Information Theory, 1986. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://www.cryptoplexity.org/) — Jonathan Katz and Yehuda Lindell, CRC Press, 3rd edition, 2020. Accessed 2026-11-24.
- [Cryptography and Network Security: Principles and Practice](https://www.pearson.com/en-us/subject-catalog/p/cryptography-and-network-security-principles-and-practice/P200000003364) — William Stallings, Pearson, 8th edition, 2022. Accessed 2026-11-24.
