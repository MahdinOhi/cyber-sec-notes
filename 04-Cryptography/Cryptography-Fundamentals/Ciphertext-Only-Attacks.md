---
title: Ciphertext-Only Attacks
aliases:
  - COA
  - Ciphertext Only Attack
tags:
  - cryptography
  - fundamentals
  - attacks
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Ciphertext-Only Attacks

> [!info]+ Key idea
>
> A ciphertext-only attack is the weakest classical adversary model: the attacker has only intercepted ciphertexts and no known plaintext or oracle access. Any scheme that fails here is broken in the most fundamental sense. Modern ciphers are designed so that ciphertexts reveal no exploitable statistical structure, which is the intuition behind indistinguishability.

## The model stated precisely

In a ciphertext-only attack, the attacker possesses one or more ciphertexts $c_1, c_2, \ldots$ and knows the algorithm, but knows no corresponding plaintexts and cannot query encryption or decryption. The goal is to recover plaintexts, recover the key, or distinguish the cipher from random.

This is the weakest model in terms of attacker capability. Because the attacker needs so little, it is the most dangerous when it succeeds: any deployment that exposes ciphertext at all gives the attacker everything required; see [[Adversary-Models]].

The model is passive. The attacker observes and records but does not interfere; see [[Passive-and-Active-Attacks]]. Historical cryptanalysis was largely ciphertext-only because messages were intercepted from radio or courier channels.

> [!note]+ Knowing the algorithm is assumed
>
> Following [[Kerckhoffs-Principle]], the attacker knows the cipher and its parameters. Only the key is secret. A design that requires the attacker to be ignorant of the algorithm relies on [[Security-Through-Obscurity]] and is not considered secure.

## Classical ciphertext-only techniques

Several historical techniques work with no plaintext at all.

Frequency analysis exploits the non-uniform distribution of letters in natural language. In English, the letter $E$ appears roughly 12.7 percent of the time. If the most common ciphertext symbol appears with similar frequency, a monoalphabetic substitution is likely; see [[Frequency-Analysis]] and [[Monoalphabetic-Substitution-Cipher]].

Index of coincidence measures the probability that two randomly chosen letters from a text are identical. For English it is around 0.066, close to the value for the plaintext, while for uniform random letters it is about $1/26 \approx 0.038$. This statistic helps detect the period of a polyalphabetic cipher; see [[Vigenere-Cipher]].

Kasiski examination finds the distance between repeated ciphertext substrings. If the same plaintext fragment is encrypted at positions separated by a multiple of the keyword length, the ciphertext repeats. The greatest common divisor of several such distances gives the likely key length; see [[Vigenere-Cipher]] and [[History-and-Evolution-of-Cryptography]].

Brute force enumerates all keys and looks for readable output. For a Caesar shift with 25 possibilities this is trivial; see [[Keys-and-Keyspaces]] and [[Brute-Force-Attacks-Crypto]].

Pattern analysis exploits structure such as single-letter words, repeated letter pairs and common endings. These clues help reconstruct a substitution without any known plaintext; see [[Classical-Cryptography]].

All of these attacks work because classical ciphers preserve statistical properties of the plaintext. Modern ciphers are designed to destroy those properties; see [[Confusion-and-Diffusion]].

## A worked frequency example

Suppose a ciphertext of 500 letters contains symbol $X$ 63 times, which is 12.6 percent. The analyst tentatively maps $X$ to $E$. The next most frequent symbols occur at 9 percent and 8 percent, consistent with $T$ and $A$. Examining bigrams and common word patterns refines the mapping until readable text appears.

The statistical foundation can be expressed with a simple count. If $n_j$ is the number of occurrences of ciphertext symbol $j$ in a text of length $N$, the observed frequency is

$$\hat{p}_j = \frac{n_j}{N}$$

Here $n_j$ is the count of symbol $j$, $N$ the total number of symbols, and $\hat{p}_j$ the estimated probability. Comparing the vector $\hat{p}$ with the known letter-frequency distribution of the language suggests the substitution mapping. With short texts the estimate is unreliable, which is why classical attacks need enough ciphertext; see [[Probability-Fundamentals]] and [[Conditional-Probability]].

For a polyalphabetic cipher the same calculation applied to the whole text gives a flatter distribution, because each plaintext letter is encrypted under several alphabets. Determining the period splits the text into columns, each with its own distribution; see [[Vigenere-Cipher]].

> [!important]+ Statistical attacks need data
>
> A short ciphertext may not contain enough samples for reliable frequencies. This is one reason messages are padded and why modern protocols limit how much data is encrypted under one key; see [[Padding-Schemes]] and [[CTR]].

## A small counting example in code

The following educational code computes letter frequencies for a toy ciphertext. It illustrates the measurement, not a practical attack.

```python
# EDUCATIONAL ONLY - count ciphertext letter frequencies.
# Objective: show the measurement behind frequency analysis.
# Dependencies: Python 3.11 standard library only.

from collections import Counter

SAMPLE = "KHOORZRUOG"  # toy Caesar example, not real intercepted data


def frequencies(text: str) -> dict[str, float]:
    letters = [ch for ch in text.upper() if "A" <= ch <= "Z"]
    if not letters:
        return {}
    counts = Counter(letters)
    return {ch: round(n / len(letters), 4) for ch, n in counts.most_common()}


if __name__ == "__main__":
    print(frequencies(SAMPLE))
```

Installation is unnecessary. The function filters non-letters, counts each symbol, and divides by the total so the values are relative frequencies. Expected output is a dictionary with `O` and `R` among the most frequent symbols for this shifted sample; this is a described expectation and was not executed here. Common errors include including spaces and using too short a sample. Production limitation: this technique reveals nothing useful about modern cipher output.

## Why modern ciphers resist ciphertext-only attacks

A secure modern cipher should produce output indistinguishable from random to an attacker without the key. This property, formalised as indistinguishability, rules out the statistical biases that frequency analysis needs; see [[Chosen-Plaintext-Attacks]] and [[Computational-Security]].

Confusion hides the relationship between key and ciphertext, typically with nonlinear substitution; see [[AES-SubBytes]]. Diffusion spreads each plaintext bit across many ciphertext bits, typically with linear mixing; see [[AES-MixColumns]]. Together they flatten any statistical structure; see [[Confusion-and-Diffusion]].

Randomization or unique nonces ensures that equal plaintexts do not produce equal ciphertexts; see [[Plaintext-and-Ciphertext]]. Without this, an attacker can detect repeated messages even without knowing their content, which is a ciphertext-only success.

Large key spaces defeat brute force; see [[Keys-and-Keyspaces]]. A 128-bit key requires about $2^{127}$ trials on average; see [[Cryptographic-Security-Levels]].

One caveat: a cipher can hide content while leaking length, timing and metadata. Those are ciphertext-only observations in a broad sense, but they belong to traffic analysis rather than cryptanalysis of the cipher; see [[Confidentiality]] and [[Passive-and-Active-Attacks]].

```mermaid
flowchart TD
    A["Attacker has ciphertext only"] --> B{"Does output preserve plaintext statistics?"}
    B -->|"Yes"| C["Frequency and pattern attacks succeed"]
    C --> D["Classical cipher broken"]
    B -->|"No"| E{"Is key space small?"}
    E -->|"Yes"| F["Brute force succeeds"]
    E -->|"No"| G["Ciphertext-only attack fails"]
    G --> H["Security depends on computational assumptions"]
```

The diagram shows the two historical routes to a ciphertext-only break: structure and small key space. Modern designs eliminate both.

## Relation to perfect secrecy

Shannon's perfect secrecy is defined in the ciphertext-only setting. It requires that observing a ciphertext does not change the probability distribution of the plaintext; see [[Information-Theoretic-Security]].

The one-time pad satisfies this exactly when the key is uniform, as long as the message and used once. For any other cipher with a short key, the distribution of plaintext given ciphertext is not identical to the prior distribution, so perfect secrecy fails. It may still offer computational security; see [[Computational-Security]].

This connection explains why ciphertext-only attacks are the theoretical baseline. If a scheme leaks information even to an attacker who only observes, it cannot be perfectly secret. If it does not, it may still be computationally breakable with more capable attackers.

## Defences

Use a standardised modern cipher with adequate key length; see [[Cryptographic-Standards-and-Recommendations]].

Use authenticated encryption so that content and integrity are protected together; see [[AEAD]].

Use randomized encryption or unique nonces to hide equality of messages; see [[Nonces]].

Pad messages when length itself is sensitive; see [[Padding-Schemes]].

Limit the amount of data encrypted under one key to reduce the sample available to an attacker; see [[Counter-Management]].

Protect metadata at the protocol level when traffic analysis is in scope; see [[Confidentiality]].

> [!warning]+ Obscurity is not a defence
>
> Encoding ciphertext in Base64 or changing file extensions does not stop statistical analysis. The attacker can decode and normalize the data; see [[Security-Through-Obscurity]].

## Historical case studies

The importance of ciphertext-only attacks is best understood through historical successes.

The Vigenère cipher resisted frequency analysis for centuries because it flattens the letter distribution. Kasiski and Babbage broke it with ciphertext alone by finding the key period from repeated substrings; see [[Vigenere-Cipher]] and [[History-and-Evolution-of-Cryptography]].

The Enigma machine had a huge nominal key space, but structural constraints and predictable procedures allowed cryptanalysts to recover message keys from ciphertext; see [[History-and-Evolution-of-Cryptography]]. The attacks used known plaintext in some steps, but the volume of ciphertext was the essential resource.

The Lorenz cipher was broken by analysing statistical biases in the bit streams produced by its wheels, again using large volumes of intercepted ciphertext; see [[History-and-Evolution-of-Cryptography]].

These cases share a lesson: a long key does not help if the mechanism leaks structure that can be accumulated across messages; see [[Keys-and-Keyspaces]].

## Modern statistical attacks

Ciphertext-only attacks are not confined to classical ciphers. Any bias in the output of a modern primitive can, in principle, be exploited.

A distinguisher that detects a small bias in cipher output is a ciphertext-only attack in the broad sense. If a block cipher can be distinguished from a random permutation with significant advantage after a feasible number of queries, it is considered broken; see [[Advanced-Encryption-Standard]] and [[Cryptography-vs-Cryptanalysis-vs-Cryptology]].

Hash function collision attacks can also be viewed this way when the attacker only needs to find two inputs that collide; see [[Collision-Resistance]] and [[Birthday-Attacks-Hash]].

Misuse patterns such as nonce reuse can be detected by comparing ciphertexts; see [[Nonce-Reuse-Symmetric]]. Once detected, further analysis may recover plaintext without any chosen input.

The difference from classical attacks is the scale. Modern designs are built so that the required number of samples or the computational effort is infeasible; see [[Computational-Security]].

## Information leakage that is not cryptanalysis

A broad ciphertext-only attacker can learn useful facts without attacking the cipher.

Message length reveals activity patterns. Repeated ciphertexts reveal repeated messages under deterministic encryption. Timing reveals when communication occurred. Destinations reveal who communicates. These are observations of the ciphertext and its context, not attacks on the algorithm; see [[Confidentiality]] and [[Passive-and-Active-Attacks]].

Defences operate at the protocol and system level: padding to fixed lengths, traffic shaping, batching, and anonymity systems. Without them, a perfectly secure cipher can still support significant inference; see [[Threat-Models]].

> [!warning]+ Recorded ciphertext has a long life
>
> An attacker can store traffic indefinitely. Even if no attack exists today, a future key compromise or algorithmic advance can make old ciphertext readable; see [[Perfect-Forward-Secrecy]] and [[Post-Quantum-Cryptography]].

## Defensive checklist

Use a standardised cipher with a key length that meets current guidance; see [[Cryptographic-Standards-and-Recommendations]].

Use authenticated encryption with unique nonces; see [[AEAD]].

Use randomized encryption or nonce-based modes so that equal plaintexts do not produce equal ciphertexts; see [[Plaintext-and-Ciphertext]].

Pad messages when length is sensitive; see [[Padding-Schemes]].

Limit the amount of data encrypted under a single key; see [[Counter-Management]].

Protect metadata at the protocol layer if traffic analysis is a concern; see [[Confidentiality]].

Assume the attacker knows the algorithm, following [[Kerckhoffs-Principle]], and never rely on hiding it; see [[Security-Through-Obscurity]].

## Why the model remains relevant

Even though modern ciphers resist ciphertext-only attacks, the model is still the first check for any new construction. If a scheme fails here, it is broken in the strongest sense, because every deployment exposes ciphertext to someone; see [[Passive-and-Active-Attacks]].

The model also matches several real adversaries. A satellite receiver that records military traffic, a network tap that captures encrypted packets, and a thief who copies a backup medium are all ciphertext-only attackers. For such adversaries, the only available evidence is the ciphertext and its context; see [[Threat-Models]].

Finally, the model provides the cleanest setting for information-theoretic analysis. Shannon's perfect secrecy conditions on the distribution of ciphertext alone; see [[Information-Theoretic-Security]]. This is why the one-time pad is usually introduced here: its proof shows that ciphertext-only attacks can be impossible in principle, not merely difficult; see [[One-Time-Pad]].

The contrast with computational security is instructive. A practically secure cipher may leak a tiny amount of information in theory, while a perfectly secret one leaks none. Both can resist every ciphertext-only attack an attacker can mount; see [[Computational-Security]].

## The role of volume

Ciphertext-only attacks are often limited by the amount of intercepted data rather than by computation. Frequency analysis needs enough letters for the distribution to be stable. Kasiski examination needs enough repeated substrings to identify a period. Distinguishers need enough samples for a small bias to rise above noise; see [[Frequency-Analysis]], [[Vigenere-Cipher]], and [[Computational-Security]].

This is why operational limits on data volume are a security control. Standards limit how much data may be encrypted under one key in GCM and other modes; see [[GCM]] and [[Counter-Management]]. It is also why short messages can be safer than long ones against statistical attacks, although padding and good design should make the point moot; see [[Padding-Schemes]].

> [!tip]+ Evaluating a statistical attack
>
> Ask how many ciphertext bytes the attack needs, how much computation it performs, and what success probability it achieves. An attack requiring more traffic than any real system produces is not a practical threat; see [[Cryptographic-Security-Levels]].

## Relationship to cryptanalysis practice

Ciphertext-only cryptanalysis is the purest form of the discipline described in [[Cryptography-vs-Cryptanalysis-vs-Cryptology]]. The analyst has no interaction with the system and must extract information from observation alone. This is the historical image of cryptanalysis, and it remains a useful test of a cipher's statistical quality.

Modern evaluation continues the tradition. A candidate cipher is subjected to statistical tests that look for any deviation from random behaviour; see [[Advanced-Encryption-Standard]] and [[Avalanche-Effect]]. A bias that would have been invisible in a short message becomes detectable across many samples, which is why evaluation uses large data sets; see [[Probability-Fundamentals]] and [[Random-Variables]].

The difference from historical practice is that modern attacks need not produce readable plaintext to count as successful. A distinguisher is enough to reject a design; see [[Cryptographic-Security-Levels]]. This raises the bar for new algorithms and explains why established standards are preferred over novel constructions; see [[Cryptographic-Standards-and-Recommendations]].

## Summary

A ciphertext-only attack gives the attacker only intercepted ciphertexts, with no plaintext or oracle access. Classical ciphers fail through frequency analysis, index of coincidence, Kasiski examination and brute force because they preserve statistical structure or have small key spaces. Modern ciphers defeat these attacks through confusion, diffusion, randomization and large keys, and their security is formalised as indistinguishability. Perfect secrecy is defined in this model.

The next notes move from attack models to the randomness that underpins keys and nonces, beginning with [[Randomness-and-Entropy]].

## References

- [Communication Theory of Secrecy Systems](https://doi.org/10.1002/j.1538-7305.1949.tb03624.x) — C. E. Shannon, Bell System Technical Journal 28(4), 1949. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 1](https://cacr.uwaterloo.ca/hac/about/chap1.pdf) — Menezes, van Oorschot and Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://web.cs.ucdavis.edu/~rogaway/classes/227/spring05/book/main.pdf) — Bellare and Rogaway, lecture-note draft, 2005. Accessed 2026-11-24.
- [RFC 4949: Internet Security Glossary, Version 2](https://www.rfc-editor.org/rfc/rfc4949) — Internet Engineering Task Force, 2007. Accessed 2026-11-24.
