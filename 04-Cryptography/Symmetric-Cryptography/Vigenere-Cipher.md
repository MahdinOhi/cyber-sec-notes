---
title: Vigenere Cipher
aliases:
  - Vigenere Cipher
  - Polyalphabetic Cipher
tags:
  - cryptography
  - classical
  - cipher
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Vigenere Cipher

> [!info]+ Key idea
>
> The Vigenere cipher uses a keyword to select a sequence of Caesar shifts, flattening the letter-frequency distribution and defeating simple frequency analysis. It was called unbreakable for centuries, but the repeating key leaks through repeated ciphertext patterns and can be recovered by the Kasiski examination and the index of coincidence.

## What this note covers

This note explains the polyalphabetic Vigenere cipher, its modular arithmetic, a full worked example, a Python educational implementation, and the two classical attacks that break it: the Kasiski examination for key length and frequency analysis per key position for the key itself. It demonstrates exactly why the cipher is insecure.

The note belongs to the classical section ([[Classical-Cryptography]]), follows [[Monoalphabetic-Substitution-Cipher]], and leads to [[Playfair-Cipher]] and [[One-Time-Pad]]. It uses [[Modular-Arithmetic]], [[Frequency-Analysis]], and [[Entropy]].

## History

The Vigenere cipher is named after the French diplomat and cryptographer Blaise de Vigenere, who described a related autokey cipher in 1586. The simpler repeating-key version commonly called the Vigenere cipher was actually described earlier by Giovan Battista Bellaso in 1553. The misattribution is historical, but the name is now standard.

For roughly three centuries the repeating-key Vigenere cipher was regarded as unbreakable, earning the description "le chiffre indecifrable" (the indecipherable cipher). It was broken in the nineteenth century, first by Friedrich Kasiski and independently by Charles Babbage, using the statistical methods described below. Its history is a good example of how confidence in a cipher based on complexity alone can be misplaced; see [[Security-Through-Obscurity]].

## How it works

The Vigenere cipher is a polyalphabetic substitution cipher: it uses multiple substitution alphabets in rotation. The key is a keyword, and each letter of the keyword specifies a Caesar shift for the corresponding plaintext letter. The keyword repeats across the message.

Assign letters their numeric values A = 0 through Z = 25. For plaintext letter $P_i$ and key letter $K_{i \bmod m}$, where $m$ is the keyword length, encryption is:

\[
C_i = (P_i + K_{(i \bmod m)}) \bmod 26
\]

Decryption subtracts the key letter:

\[
P_i = (C_i - K_{(i \bmod m)}) \bmod 26
\]

The index $i \bmod m$ means that after the keyword is exhausted, it starts again from the beginning. This is the repeating-key property that eventually destroys the cipher.

A helpful visual tool is the Vigenere tableau (or tabula recta): a 26 by 26 grid where row $k$ is the alphabet shifted by $k$. Encryption looks up the plaintext letter as a column and the key letter as a row; the intersection is the ciphertext letter. The table is generated entirely by the formula above.

## Worked example

Encrypt the plaintext "ATTACK AT DAWN" with the keyword "LEMON".

First convert the keyword to shifts: L = 11, E = 4, M = 12, O = 14, N = 13. The keyword length is 5, so the shifts repeat: 11, 4, 12, 14, 13, 11, 4, 12, 14, 13, ...

Now process each letter, skipping spaces (the key does not advance on spaces in this convention):

| Position | Plain | Value | Key letter | Key value | $(P+K)\bmod 26$ | Cipher |
|---|---|---|---|---|---|---|
| 1 | A | 0 | L | 11 | 11 | L |
| 2 | T | 19 | E | 4 | 23 | X |
| 3 | T | 19 | M | 12 | 31 mod 26 = 5 | F |
| 4 | A | 0 | O | 14 | 14 | O |
| 5 | C | 2 | N | 13 | 15 | P |
| 6 | K | 10 | L | 11 | 21 | V |
| 7 | A | 0 | E | 4 | 4 | E |
| 8 | T | 19 | M | 12 | 31 mod 26 = 5 | F |
| 9 | D | 3 | O | 14 | 17 | R |
| 10 | A | 0 | N | 13 | 13 | N |
| 11 | W | 22 | L | 11 | 33 mod 26 = 7 | H |
| 12 | N | 13 | E | 4 | 17 | R |

The ciphertext is "LXFO PV EFRNHR" (with spaces preserved in their original positions: "LXFOPV EFRNHR" if we keep the space after six letters). More precisely, grouping by the original word lengths: "LXFOPV EF RNHR" maps to "ATTACK AT DAWN".

Decryption reverses the process. For the first letter, L (11) minus L (11) gives 0, A. For the second, X (23) minus E (4) gives 19, T. Continuing recovers the plaintext.

Notice that the two T's in "ATTACK" encrypt to different letters: the first T becomes X with shift 4, the second becomes F with shift 12. This is the polyalphabetic effect that flattens frequencies, and it is why simple frequency analysis fails.

## Python educational implementation

```python
"""Educational Vigenere cipher with a repeating keyword."""

ALPHABET = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"

def keyword_shifts(keyword: str) -> list[int]:
    return [ALPHABET.index(ch) for ch in keyword.upper() if ch in ALPHABET]

def vigenere(text: str, keyword: str, decrypt: bool = False) -> str:
    shifts = keyword_shifts(keyword)
    if not shifts:
        raise ValueError("keyword must contain a letter")
    out = []
    ki = 0
    sign = -1 if decrypt else 1
    for ch in text.upper():
        if ch in ALPHABET:
            p = ALPHABET.index(ch)
            k = shifts[ki % len(shifts)]
            out.append(ALPHABET[(p + sign * k) % 26])
            ki += 1
        else:
            out.append(ch)
    return "".join(out)

def encrypt(plaintext: str, keyword: str) -> str:
    return vigenere(plaintext, keyword)

def decrypt(ciphertext: str, keyword: str) -> str:
    return vigenere(ciphertext, keyword, decrypt=True)

ct = encrypt("ATTACK AT DAWN", "LEMON")
print("Ciphertext:", ct)
print("Recovered :", decrypt(ct, "LEMON"))
```

To run it, save as `vigenere.py` and run `python vigenere.py` with Python 3.11 or later. The expected ciphertext is `LXFOPV EF RNHR` under the spacing convention used, and the recovered text is `ATTACK AT DAWN`. The code was reasoned through but not executed in the writing environment.

This is a teaching implementation only. It has no authentication, uses a short repeating key, and must never protect real data.

## Why the cipher was considered strong

A monoalphabetic substitution preserves the relative frequencies of letters: E is always encoded as the same letter, so the most common ciphertext letter reveals E. The Vigenere cipher uses several alphabets in rotation, so a plaintext E is encoded differently depending on its position and the keyword letter in use. The result is a flatter frequency distribution that defeats simple counting.

For a keyword of length $m$, each position in the message belongs to one of $m$ "columns", each encrypted with a single Caesar shift. If the keyword is long and non-repeating, the cipher approaches the one-time pad ([[One-Time-Pad]]), which is perfectly secure. The weakness comes from the key being short and repeated.

## Why the Vigenere cipher is insecure

The repeating key leaves two kinds of traces, and each gives the attacker a handle.

### Attack 1: the Kasiski examination finds the key length

When a plaintext fragment repeats and the distance between repetitions is a multiple of the keyword length, the same key letters align with the same plaintext letters, producing identical ciphertext fragments.

For example, if the word "ATTACK" appears twice in a message and the distance between the two occurrences is 15 characters, and the keyword has length 5, then 15 is a multiple of 5, so both occurrences are encrypted with the same key sequence and produce the same ciphertext.

The method:

1. Search the ciphertext for repeated strings of three or more letters.
2. Record the distances between repeated occurrences.
3. Find the greatest common divisor, or a common factor, of those distances. The key length is likely a factor of the distances.
4. Test the candidate length with the index of coincidence.

In our short example the repeated letter patterns are too sparse for a reliable Kasiski examination, but in a paragraph-length message there are usually many repeated trigrams whose distances share a common factor equal to the key length.

### Attack 2: the index of coincidence confirms the key length and finds the key

The index of coincidence (IC) is a measure of how likely it is that two randomly chosen letters from a text are the same. It is defined as:

\[
IC = \frac{\sum_{i=A}^{Z} f_i(f_i - 1)}{N(N-1)}
\]

where $f_i$ is the count of letter $i$ and $N$ is the total number of letters. For random text, IC is about 0.038. For English text, IC is about 0.066, because English letters are not uniformly distributed.

A monoalphabetic substitution preserves IC at about 0.066. A Vigenere ciphertext with a long enough key looks closer to random, with IC near 0.038. To find the key length $m$, the attacker splits the ciphertext into $m$ columns by position modulo $m$ and computes the average IC of the columns:

- If the guess for $m$ is wrong, each column mixes several Caesar alphabets and has IC near 0.038.
- If the guess is correct, each column is a single Caesar shift of English, preserving IC near 0.066.

The guess whose columns give an average IC near 0.066 reveals the key length.

Once the length is known, the attacker treats each column as a Caesar cipher. For each column, try all 26 shifts and choose the one whose decrypted letters have English-like frequency distribution (the chi-squared test is a standard way to score this). The 26 best shifts, one per column, spell out the keyword.

> [!important+] The attack is ciphertext only
>
> Both steps need only the intercepted ciphertext. No known plaintext and no access to the encryption machine are required. The recurring structure of the key and the statistics of natural language are sufficient. This is why the Vigenere cipher, despite its much larger effective key space, offers no real security.

### Demonstrating the weakness with a short example

Even the worked example leaks structure. The keyword "LEMON" has length 5. In the ciphertext, if the plaintext contained the repeated word "ATTACK" separated by a multiple of 5 characters, the repeated ciphertext "LXFOPV" would appear. An attacker spotting that repetition would suspect a key length dividing the separation. In longer messages, the pattern is unmistakable.

Once the key length 5 is known, the attacker groups letters into five columns. Column 1 uses shift L = 11; its letters are a Caesar shift of English, and frequency analysis recovers 11. Repeating for all columns recovers LEMON, and the message is decrypted.

## Variants

- Autokey cipher, invented by Vigenere himself, uses the plaintext (or ciphertext) as part of the key after a short primer. This removes the repeating-key periodicity and is much stronger than the repeating-key version, though still breakable with modern methods.
- Beaufort cipher uses subtraction in a different arrangement; it is essentially equivalent in strength to Vigenere.
- Running-key cipher uses a long non-repeating text as the key. If the key is random and as long as the message and never reused, this is a one-time pad ([[One-Time-Pad]]). If the key is ordinary text, it remains vulnerable because the key text has statistical structure.

## The lesson for modern ciphers

The Vigenere cipher shows that hiding frequency statistics is not enough if the mechanism that hides them repeats. Modern stream ciphers and CTR mode avoid repetition by deriving a fresh keystream from a nonce ([[Nonces]]) for every message, so the "key" effectively never repeats ([[Stream-Ciphers]], [[Counter-Management]]). The one-time pad achieves perfect security by using a truly random key as long as the message and never reusing it. AES adds non-linear substitution and diffusion so that even long messages reveal no letter-level statistics ([[Advanced-Encryption-Standard]]).

## A complete key-recovery walkthrough

To see the attack end to end, imagine an attacker with a long ciphertext.

First, they compute the index of coincidence of the whole message. If it is near 0.038, the cipher is polyalphabetic with a repeating key rather than a simple substitution, which would give about 0.066.

Next, they guess key lengths from 2 to 20. For each guess $m$, they split the ciphertext into $m$ columns and compute the average IC of the columns. If the average is near 0.066, the guess is likely correct, because each column is then a single Caesar shift of English. A wrong guess gives roughly 0.038.

Having found $m$, the attacker attacks each column as a Caesar cipher. For each of the 26 shifts, they decrypt the column and score the result against English letter frequencies, often with a chi-squared statistic:

\[
\chi^2 = \sum_{i} \frac{(f_i - e_i)^2}{e_i}
\]

where $f_i$ is the observed count of letter $i$ and $e_i$ is the expected count in English. The shift with the smallest chi-squared value is the key letter for that column. The 26 winning shifts, read in column order, spell the keyword.

Finally, the attacker decrypts the whole message with the recovered keyword. The entire attack uses only the ciphertext.

## Comparison with the one-time pad

The Vigenere cipher becomes perfectly secure if the key is as long as the message, truly random, and never reused. That construction is exactly the one-time pad; see [[One-Time-Pad]]. The Vigenere cipher's failure is therefore not a flaw in the modular addition but a flaw in reusing a short key. This is the same distinction that separates a secure stream cipher from one with a reused nonce: the arithmetic is fine, but the key management is not.

## Common mistakes

Using a short keyword, which makes the periodicity obvious.

Using a keyword with a repeated pattern, which shortens the effective period.

Assuming that a long keyword makes the cipher secure; if it repeats at all, the Kasiski and IC attacks still work given enough text.

Using the cipher for data where the attacker can choose plaintext, which makes key recovery even easier.

Believing the historical claim that it is unbreakable; it was broken in the nineteenth century.

## Summary

The Vigenere cipher applies a sequence of Caesar shifts from a repeating keyword, flattening English letter frequencies and defeating simple frequency analysis. Encryption is $C_i = (P_i + K_{i \bmod m}) \bmod 26$; the worked example with keyword LEMON turns "ATTACK AT DAWN" into "LXFOPV EF RNHR". The cipher is insecure because the repeating key creates periodic patterns: the Kasiski examination recovers the key length from repeated ciphertext fragments, and the index of coincidence plus per-column frequency analysis recovers the keyword. Both are ciphertext-only attacks. Use this only as an educational tool.

## References

- [Cryptography and Network Security: Principles and Practice](https://www.pearson.com/en-us/subject-catalog/p/cryptography-and-network-security-principles-and-practice/P200000003364) — William Stallings, Pearson, 8th edition, 2022. Accessed 2026-11-24.
- [The Code Book](https://www.simonsingh.net/The_Black_Chamber/) — Simon Singh, Anchor, 1999. Accessed 2026-11-24.
- [Communication Theory of Secrecy Systems](https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf) — Claude E. Shannon, Bell System Technical Journal, 1949. Accessed 2026-11-24.
- [Handbook of Applied Cryptography](https://cacr.uwaterloo.ca/hac/) — Alfred Menezes, Paul van Oorschot, and Scott Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://www.cryptoplexity.org/) — Jonathan Katz and Yehuda Lindell, CRC Press, 3rd edition, 2020. Accessed 2026-11-24.
