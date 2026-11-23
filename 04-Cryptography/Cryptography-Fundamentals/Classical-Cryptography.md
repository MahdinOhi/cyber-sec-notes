---
title: Classical Cryptography
aliases:
  - Classical Ciphers
  - Pre-modern Cryptography
tags:
  - cryptography
  - fundamentals
  - classical-ciphers
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Classical Cryptography

> [!info]+ Key idea
>
> Classical cryptography covers hand-operated and early mechanical ciphers that rely on letter substitution, transposition, and physical devices. They are insecure by modern standards because they leak statistical patterns and have small key spaces, but studying them teaches the ideas of pattern leakage, key space, and adversary capability more clearly than any abstract definition.

## Scope and purpose of this note

Classical cryptography is the period of secret writing before electronic computers and before formal security definitions. It spans roughly three millennia, from simple Greek transposition to rotor machines of the Second World War. This note explains the mechanisms of the main families, shows why they fail, and extracts the design lessons that shaped [[Modern-Cryptography]].

The individual ciphers also have their own planned notes: [[Caesar-Cipher]], [[Monoalphabetic-Substitution-Cipher]], [[Vigenere-Cipher]], [[Playfair-Cipher]], [[Hill-Cipher]], [[Transposition-Ciphers]], and [[One-Time-Pad]]. This note is the map; those notes are the depth. To avoid duplication, the sections here focus on the common principles and the attacks that exploit them, and link to the individual notes for full constructions.

A firm rule applies throughout: classical ciphers are educational artefacts. None is acceptable for new systems. The security lessons are valuable; the algorithms are not.

## The two primitive operations

Almost every classical cipher is built from one or both of two operations.

Substitution replaces a symbol with another symbol without changing its position. If the plaintext is `ATTACK`, a substitution might produce `DWWDFN` by shifting each letter forward three places. The positions are unchanged, but the identities are transformed. A substitution can be monoalphabetic, using one fixed mapping for the whole message, or polyalphabetic, using several mappings selected by a key or by position.

Transposition rearranges the symbols without changing their identities. If the plaintext is `ATTACK`, a simple transposition that writes two letters per row and reads down the columns gives `ATC ATK` and so on. The letters are the same, but their order is different.

Modern block ciphers still use these two ideas under more sophisticated names. Confusion, which obscures the relationship between key and ciphertext, generalises substitution. Diffusion, which spreads one plaintext bit over many ciphertext bits, generalises transposition. [[Confusion-and-Diffusion]] develops this connection, and [[Advanced-Encryption-Standard]] shows both principles used at the bit and byte level.

## Monoalphabetic substitution and the Caesar cipher

The Caesar cipher replaces each letter with the letter a fixed number of positions later in the alphabet. Number the letters from $0$ to $25$, let $m$ be the plaintext letter value, $k$ the key, and $c$ the ciphertext value. Encryption is

$$c \equiv m + k \pmod{26}$$

and decryption is

$$m \equiv c - k \pmod{26}$$

Here the modulus $26$ is the alphabet size, and the arithmetic is modular: values wrap around so that $25 + 3 \equiv 2$, meaning $Z$ maps to $C$. Modular arithmetic is explained from first principles in [[Modular-Arithmetic]].

The key space has 26 possible shifts, of which 25 are useful. An attacker who intercepts a ciphertext can try each one and look for readable text. This is a brute-force attack, and it needs no linguistic skill at all. The small key space is the first great lesson of classical cryptography: security cannot exceed the number of possible keys, because the attacker can enumerate them. See [[Keys-and-Keyspaces]].

A general monoalphabetic substitution uses an arbitrary permutation of the alphabet rather than a simple shift. The key space then has $26!$ possible mappings, which is about $4 \times 10^{26}$, far too many for brute force. Yet these ciphers are still easy to break because of letter frequency. English text does not use letters uniformly: $E$, $T$, $A$ and $O$ are common, while $J$, $Q$, $X$ and $Z$ are rare. Substitution preserves the frequency distribution, only renaming the letters. Counting ciphertext letters and matching the most frequent one to $E$ recovers much of the mapping. See [[Frequency-Analysis]] and [[Monoalphabetic-Substitution-Cipher]].

This is the second great lesson: a large key space does not guarantee security if the transformation leaks statistical structure. Modern ciphers are designed so that their output is indistinguishable from random to an attacker without the key.

## Polyalphabetic substitution

The natural defence against frequency analysis is to change the mapping as the message progresses. A polyalphabetic cipher uses several substitution alphabets, selected by a key.

The Vigenère cipher uses a keyword. If the keyword is `KEY` and the plaintext is `ATTACKATDAWN`, the shifts are $10, 4, 24$ repeated, because $K = 10$, $E = 4$, $Y = 24$ when letters are numbered from zero. Encryption is

$$c_i \equiv (m_i + k_{i \bmod d}) \pmod{26}$$

where $m_i$ is the $i$-th plaintext letter, $c_i$ the $i$-th ciphertext letter, $k_j$ the $j$-th key letter value, and $d$ the keyword length. The same plaintext letter becomes different ciphertext letters at different positions, flattening the frequency distribution. For two centuries this was considered unbreakable.

It fails because the key repeats. If the keyword has length $d$, then every $d$-th letter uses the same alphabet. An attacker can find $d$ by examining distances between repeated ciphertext substrings: repeated plaintext segments encrypted at positions separated by a multiple of $d$ produce identical ciphertext. This is the Kasiski examination, and it works best when the message is long relative to the key. Once $d$ is known, the ciphertext splits into $d$ columns, each encrypted with a single Caesar shift, and frequency analysis solves each column. See [[Vigenere-Cipher]], [[Frequency-Analysis]], and [[Introduction-to-Cryptanalysis]].

The third lesson follows: repeating a short secret across many messages or long messages creates exploitable structure. Modern systems replace repetition with nonces and counters, and they never reuse a keystream. [[Nonces]] and [[Nonce-Reuse-Symmetric]] develop this.

The one-time pad is the limiting case of polyalphabetic substitution with a key as long as the message, chosen uniformly at random, and never reused. It is unbreakable in the information-theoretic sense, but it requires secure distribution of a key as long as every message. See [[One-Time-Pad]] and [[Information-Theoretic-Security]].

## Transposition ciphers

Transposition ciphers permute the positions of the letters. A simple columnar transposition writes the plaintext into a grid of fixed width and reads it out column by column. If the plaintext is `ATTACKATDAWN` and the grid has four columns, the grid is filled row by row and read down the columns, producing something like `AAKTA ACWTTDN` depending on the final partial row. The exact output depends on padding rules, which is why toy examples must always state the rule.

Transposition alone preserves single-letter frequencies exactly, so frequency analysis of individual letters does not help. But the arrangement leaks structure, and an attacker who suspects the grid width can try candidates and look for recognisable words or bigrams. More importantly, transposition does not hide the fact that the same letters appear; it only moves them.

The fourth lesson: hiding the identity of symbols and hiding their position are separate problems, and a good cipher attacks both. Classical designs that combined substitution and transposition, such as the ADFGVX cipher used in the First World War, were stronger than either alone but still fell to statistical and procedural attacks.

## Playfair and Hill: bridging to mathematics

Two classical ciphers are worth singling out because they anticipate modern thinking.

The Playfair cipher, invented by Charles Wheatstone and promoted by Lord Playfair, encrypts pairs of letters using a 5 by 5 grid built from a keyword. It merges $I$ and $J$ to fit 25 letters. For each pair, if the letters are in the same row, each is replaced by the letter to its right; if in the same column, each is replaced by the letter below; otherwise they are replaced by the opposite corners of the rectangle. Because it operates on pairs, it hides single-letter frequencies and requires digram analysis. See [[Playfair-Cipher]].

The Hill cipher, invented by Lester Hill in 1929, is the first truly algebraic cipher. It treats blocks of $d$ letters as vectors over the integers modulo 26 and multiplies by an invertible $d \times d$ matrix:

$$\mathbf{c} \equiv K \mathbf{m} \pmod{26}$$

Here $\mathbf{m}$ is a column vector of $d$ plaintext letter values, $\mathbf{c}$ the ciphertext vector, and $K$ the key matrix, which must have an inverse modulo 26 for decryption to be possible. Since 26 is not prime, invertibility requires that the determinant of $K$ be coprime to 26, meaning not divisible by 2 or 13. The inverse is

$$\mathbf{m} \equiv K^{-1} \mathbf{c} \pmod{26}$$

For a 2 by 2 matrix $K = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$, the determinant is $ad - bc$, and the inverse multiplies the adjugate by the modular inverse of the determinant. The concept of a modular inverse is covered in [[Multiplicative-Inverses]].

The Hill cipher is historically important because it shows that linear algebra over a finite ring can implement encryption. It is also vulnerable to a known-plaintext attack: with $d$ independent plaintext-ciphertext pairs, the attacker solves for $K$ by linear algebra, because the transformation is linear. See [[Known-Plaintext-Attacks]]. Modern ciphers deliberately introduce nonlinear components to prevent exactly this kind of solve. [[Finite-Fields]] and [[AES-SubBytes]] show how nonlinearity is added in AES.

> [!note]+ Why the modulus 26 is awkward
>
> Modular inversion works cleanly for a prime modulus, but 26 is composite, so some matrices are not invertible. This is why AES works over the finite field with 256 elements rather than over the integers modulo 256. A field guarantees that every nonzero element has an inverse. See [[Finite-Fields]] and [[Fields]].

## Mechanical ciphers

Mechanical ciphers automated polyalphabetic substitution. A rotor machine contains several wheels, each implementing a fixed substitution. After each keystroke, one or more wheels advance, changing the substitution for the next letter. With $r$ rotors each having 26 positions, the number of rotor states is roughly $26^r$. A three-rotor machine has about 17,576 states, and a plugboard that swaps pairs of letters multiplies this enormously.

The Enigma family used a reflector, a fixed permutation that sent the signal back through the rotors in reverse. This made the machine self-reciprocal: the same setting encrypted and decrypted. It also introduced a fatal flaw, because a letter could never encrypt to itself. When operators followed predictable procedures, such as sending a standard message key or repeating a known phrase, cryptanalysts exploited the constraint. Polish and British analysts built electromechanical counting machines and then the Colossus computer to search the possibilities. See [[History-and-Evolution-of-Cryptography]].

The Lorenz machine, used for high-command teleprinter traffic, used a different mechanism based on adding bit streams generated by pin wheels. Its traffic was broken by analysing the statistical structure of the wheel lengths, and the Colossus computer was built to speed up this analysis. The episode shows that even a machine with a huge nominal key space can fail if its components repeat with short periods.

The core lesson of mechanical cryptography: mechanical complexity is not mathematical security. A machine that implements a periodic keystream is, from the attacker's perspective, just a polyalphabetic cipher with a long keyword. If the period is short or the procedure is predictable, the structure can be found.

## Attacks that defin classical cryptography

The following attack families are the reason classical systems disappeared. Each has a modern counterpart.

- Brute force enumerates keys. It defeats any cipher whose key space is too small. Modern counterpart: key-length selection and [[Cryptographic-Security-Levels]].
- Frequency analysis exploits non-uniform symbol distributions. Modern counterpart: statistical distinguishers and [[Ciphertext-Only-Attacks]].
- Known plaintext uses known message-ciphertext pairs to solve for the key. Modern counterpart: linear and algebraic attacks, [[Known-Plaintext-Attacks]].
- Chosen plaintext lets the attacker feed selected inputs and observe outputs. Modern counterpart: differential cryptanalysis, [[Chosen-Plaintext-Attacks]].
- Replay and procedure attacks exploit predictable operational habits. Modern counterpart: protocol attacks and [[Passive-and-Active-Attacks]].

A compact way to see the progression is to note which information the attacker needs. Ciphertext-only attacks are the weakest model and therefore the most dangerous, because the attacker needs the least. If a cipher fails under ciphertext-only attack, it is broken in the most fundamental sense. The hierarchy of attack models is formalised in [[Adversary-Models]].

```mermaid
flowchart TD
    A["Classical cipher families"] --> B["Monoalphabetic substitution"]
    A --> C["Polyalphabetic substitution"]
    A --> D["Transposition"]
    A --> E["Mechanical rotor machines"]
    B --> F["Frequency analysis"]
    C --> G["Kasiski and period detection"]
    D --> H["Anagram and bigram analysis"]
    E --> I["Procedural flaws and counting machines"]
    F --> J["Key space is not enough"]
    G --> K["Repeating keys leak structure"]
    H --> L["Position and identity both matter"]
    I --> M["Complexity is not security"]
```

The diagram maps each family to the attack that defeated it and to the lesson extracted. The lessons on the right are the ones carried into modern design.

## A small worked cryptanalytic example

To see frequency analysis concretely, suppose an attacker intercepts a monoalphabetic ciphertext in which the most frequent symbol, say $X$, occurs 63 times out of 500 letters, about 12.6 percent. In English, $E$ occurs about 12.7 percent. The attacker tentatively maps $X$ to $E$. Suppose the next most frequent symbols occur at 9 percent and 8 percent, consistent with $T$ and $A$. Partial words begin to appear, and the attacker refines the mapping using common bigrams such as `TH`, `HE` and `ING`.

This process needs only ciphertext, so it is a ciphertext-only attack. It succeeds because the cipher preserves the frequency distribution. A Vigenère cipher with a keyword of length five breaks the message into five independent distributions, each still non-uniform but based on only one fifth of the text. With a long enough message, each column still has enough letters for frequency analysis. With a key as long as the message and truly random, the distributions become uniform and the attack fails entirely, which is the one-time pad.

In code, counting frequencies is straightforward. The following educational snippet illustrates the idea on a toy string. It does not break real ciphers and uses no security-sensitive randomness.

```python
# EDUCATIONAL ONLY - letter frequency counting for classical analysis.
# Objective: show that substitution preserves the symbol distribution.
# Dependencies: Python 3.11 standard library only.

from collections import Counter

SAMPLE_CIPHERTEXT = "KHOOR ZRUOG"  # toy Caesar(3) example, not real data


def letter_frequencies(text: str) -> dict[str, float]:
    """Return the relative frequency of each alphabetic character."""
    letters = [ch for ch in text.upper() if "A" <= ch <= "Z"]
    if not letters:
        return {}
    counts = Counter(letters)
    total = len(letters)
    return {ch: round(n / total, 4) for ch, n in counts.most_common()}


if __name__ == "__main__":
    print(letter_frequencies(SAMPLE_CIPHERTEXT))
```

The objective is to show the mechanism of counting. There are no installation steps. The function filters non-letters, counts each symbol, and divides by the total, so the results sum to one. On the sample string the most common letters will be `O` and `R`, reflecting the plaintext `HELLO WORLD` shifted by three. The output shown by a run is deterministic and has not been recorded here, so treat it as an expectation rather than verified terminal output.

Common errors include forgetting to normalise case, including spaces in the count, and drawing conclusions from very short samples. The production limitation is severe: frequency analysis of modern ciphers reveals nothing useful, because their output is designed to be statistically random.

## Why classical ciphers are still taught

Three reasons justify the space given to classical methods.

First, they make abstraction concrete. Terms such as key space, plaintext, ciphertext, encryption, and decryption are easy to define and hard to feel. A Caesar cipher makes them immediate.

Second, they demonstrate attack reasoning with minimal mathematics. A learner can perform frequency analysis by hand and understand what an adversary achieves before learning about distinguishers and reductions.

Third, they explain the design of modern algorithms by contrast. AES uses substitution boxes for confusion and a MixColumns step for diffusion, but the purpose of those steps is the same as the purpose of classical substitution and transposition: destroy statistical structure. See [[Confusion-and-Diffusion]] and [[AES-Internal-Architecture]].

None of this means a classical cipher is a reasonable starting point for a real design. The correct use is pedagogical. If a real requirement appears, choose a standardised algorithm from [[Cryptographic-Standards-and-Recommendations]].

## Summary

Classical cryptography rests on substitution, transposition, and mechanical implementations of polyalphabetic substitution. They fail through brute force, statistical leakage, repeated keys, and procedural predictability. The lessons that survive are that key space matters, structure leaks, repetition is dangerous, identity and position both need protection, and mechanical complexity is not security. Those lessons are the foundation of the formal approach in [[Modern-Cryptography]].

## References

- [Handbook of Applied Cryptography, Chapter 1](https://cacr.uwaterloo.ca/hac/about/chap1.pdf) — Menezes, van Oorschot and Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [Communication Theory of Secrecy Systems](https://doi.org/10.1002/j.1538-7305.1949.tb03624.x) — C. E. Shannon, Bell System Technical Journal 28(4), 1949. Accessed 2026-11-24.
- [La cryptographie militaire](https://www.petitcolas.net/fabien/kerckhoffs/index.html) — Auguste Kerckhoffs, Journal des sciences militaires, 1883. Accessed 2026-11-24.
- [The Codebreakers: The Story of Secret Writing](https://www.simonandschuster.com/books/The-Codebreakers/David-Kahn/9780684831305) — David Kahn, Scribner, 1996 edition. Accessed 2026-11-24.
- [RFC 4949: Internet Security Glossary, Version 2](https://www.rfc-editor.org/rfc/rfc4949) — Internet Engineering Task Force, 2007. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
