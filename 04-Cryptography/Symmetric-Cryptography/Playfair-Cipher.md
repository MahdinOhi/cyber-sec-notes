---
title: Playfair Cipher
aliases:
  - Playfair Cipher
  - Digraph Substitution Cipher
tags:
  - cryptography
  - classical
  - cipher
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Playfair Cipher

> [!info]+ Key idea
>
> The Playfair cipher encrypts pairs of letters using a 5 by 5 keyword-derived grid, which hides single-letter frequencies and was considered strong for decades. It is nevertheless insecure because it preserves digraph frequencies and leaks reversible patterns that can be exploited with modest ciphertext.

## What this note covers

This note explains the Playfair cipher's key square, its four encryption rules, a full worked example, a Python educational implementation, and the weaknesses that make it breakable. It shows how moving from single letters to pairs improved on earlier ciphers but still failed to provide real confusion or diffusion.

The note belongs to the classical section ([[Classical-Cryptography]]), follows [[Vigenere-Cipher]], and leads to [[Hill-Cipher]]. It uses [[Frequency-Analysis]] and [[Confusion-and-Diffusion]].

## History and idea

The Playfair cipher was invented by Charles Wheatstone in 1854 and promoted by Lord Playfair, which is why it carries Playfair's name. It was used by the British military in the Second Boer War and by Australia during the Second World War, valued for being easy to use with pencil and paper while providing more security than simple substitution.

The key innovation is encrypting digraphs (pairs of letters) instead of single letters. A monoalphabetic substitution ([[Monoalphabetic-Substitution-Cipher]]) preserves single-letter frequencies, making it trivially breakable. By encrypting pairs, Playfair flattens the single-letter distribution: the same plaintext letter can encrypt to different ciphertext letters depending on its partner. This was a genuine advance in 1854, but it is far from secure by modern standards.

## Building the key square

The key is a 5 by 5 grid containing 25 letters. The English alphabet has 26 letters, so I and J are merged into a single cell (usually J is treated as I). The grid is filled as follows:

1. Write the keyword with duplicate letters removed, merging I and J.
2. Fill the remaining cells with the rest of the alphabet in order, skipping letters already present and omitting the merged letter.

For the keyword "PLAYFAIR EXAMPLE", remove duplicates: P, L, A, Y, F, I (J merged into I), R, E, X, M. Then add the remaining letters of the alphabet in order, excluding those already used and excluding J: B, C, D, G, H, K, N, O, Q, S, T, U, V, W, Z.

The resulting grid is:

| | Col 1 | Col 2 | Col 3 | Col 4 | Col 5 |
|---|---|---|---|---|---|
| Row 1 | P | L | A | Y | F |
| Row 2 | I | R | E | X | M |
| Row 3 | B | C | D | G | H |
| Row 4 | K | N | O | Q | S |
| Row 5 | T | U | V | W | Z |

Each plaintext pair is located in this grid and transformed by one of four rules.

## Preparing the plaintext

Before encryption, the plaintext is processed:

- Remove spaces and punctuation.
- Split into pairs of two letters.
- If a pair has two identical letters (for example "LL"), insert an X between them, because the cipher requires two different letters. The X is removed after decryption.
- If the plaintext has an odd number of letters, append an X to complete the final pair.

For example, "MEET AT NOON" becomes "MEETATNOON", which splits as ME ET AT NO ON. No pair has repeated letters, so no filler is needed. "HELLO" becomes "HE LX LO" after inserting an X in "LL".

## The four encryption rules

For a plaintext pair $(a, b)$, locate both letters in the grid:

1. If both letters are in the same row, replace each with the letter immediately to its right, wrapping from column 5 back to column 1.
2. If both letters are in the same column, replace each with the letter immediately below it, wrapping from row 5 back to row 1.
3. If the letters are in different rows and different columns, form a rectangle: replace each letter with the letter in the same row but the other letter's column, that is, swap the columns.
4. If a pair has identical letters, which should have been handled during preparation, the cipher cannot encrypt it; insert an X as described.

Decryption reverses the rules: use left instead of right, above instead of below, and the same rectangle swap for rule 3.

## Worked example

Use the grid above and encrypt "MEET AT NOON", prepared as the pairs ME ET AT NO ON.

Pair ME: M is at row 2, column 5; E is at row 2, column 3. Same row, rule 1: M shifts right from column 5 to column 1, giving I. E shifts right from column 3 to column 4, giving X. Result: IX.

Pair ET: E at row 2, column 3; T at row 5, column 1. Different rows and columns, rule 3: form a rectangle. E takes T's column (1) in E's row (2), giving I. T takes E's column (3) in T's row (5), giving V. Result: IV.

Pair AT: A at row 1, column 3; T at row 5, column 1. Different rows and columns, rule 3: A takes column 1 of row 1, giving P. T takes column 3 of row 5, giving V. Result: PV.

Pair NO: N at row 4, column 2; O at row 4, column 3. Same row, rule 1: N shifts right to O; O shifts right to Q. Result: OQ.

Pair ON: O at row 4, column 3; N at row 4, column 2. Same row, rule 1: O shifts right to Q; N shifts right to O. Result: QO.

Ciphertext pairs: IX IV PV OQ QO, or "IXIVPVOQQO".

Decryption reverses each step. For pair IX: I at row 2 column 1, X at row 2 column 4, same row, shift left: I goes left from column 1 to column 5, giving M; X goes left to column 3, giving E. Result ME. Continuing recovers the plaintext.

Notice that the two E's in "MEET" encrypt to different letters (X in pair ME, then I in pair ET), showing the polyalphabetic effect within digraphs.

## Python educational implementation

```python
"""Educational Playfair cipher. For teaching only, not secure."""

def make_square(keyword: str) -> list[list[str]]:
    letters = "ABCDEFGHIKLMNOPQRSTUVWXYZ"  # I and J merged
    seen = []
    for ch in keyword.upper().replace("J", "I"):
        if ch in letters and ch not in seen:
            seen.append(ch)
    for ch in letters:
        if ch not in seen:
            seen.append(ch)
    return [seen[i:i + 5] for i in range(0, 25, 5)]

def locate(square: list[list[str]], ch: str) -> tuple[int, int]:
    ch = "I" if ch == "J" else ch
    for r in range(5):
        for c in range(5):
            if square[r][c] == ch:
                return r, c
    raise ValueError(f"letter {ch} not in square")

def prepare(text: str) -> list[str]:
    text = "".join(ch for ch in text.upper() if ch.isalpha()).replace("J", "I")
    pairs = []
    i = 0
    while i < len(text):
        a = text[i]
        b = text[i + 1] if i + 1 < len(text) else "X"
        if a == b:
            b = "X"
            i += 1
        else:
            i += 2
        pairs.append(a + b)
    return pairs

def encrypt_pair(square: list[list[str]], pair: str) -> str:
    (r1, c1), (r2, c2) = locate(square, pair[0]), locate(square, pair[1])
    if r1 == r2:
        return square[r1][(c1 + 1) % 5] + square[r2][(c2 + 1) % 5]
    if c1 == c2:
        return square[(r1 + 1) % 5][c1] + square[(r2 + 1) % 5][c2]
    return square[r1][c2] + square[r2][c1]

def decrypt_pair(square: list[list[str]], pair: str) -> str:
    (r1, c1), (r2, c2) = locate(square, pair[0]), locate(square, pair[1])
    if r1 == r2:
        return square[r1][(c1 - 1) % 5] + square[r2][(c2 - 1) % 5]
    if c1 == c2:
        return square[(r1 - 1) % 5][c1] + square[(r2 - 1) % 5][c2]
    return square[r1][c2] + square[r2][c1]

def encrypt(text: str, key: str) -> str:
    square = make_square(key)
    return "".join(encrypt_pair(square, p) for p in prepare(text))

def decrypt(text: str, key: str) -> str:
    square = make_square(key)
    pairs = [text[i:i + 2] for i in range(0, len(text), 2)]
    return "".join(decrypt_pair(square, p) for p in pairs)

key = "PLAYFAIR EXAMPLE"
ct = encrypt("MEET AT NOON", key)
print("Ciphertext:", ct)
print("Recovered :", decrypt(ct, key))
```

To run it, save as `playfair.py` and run `python playfair.py` with Python 3.11 or later. The expected ciphertext is `IXIVPVOQQO` and the recovered text is `MEETATNOON`, with the original spaces lost because Playfair removes them. The code was reasoned through but not executed in the writing environment.

## Why the Playfair cipher is insecure

Playfair improves on simple substitution by hiding single-letter frequencies, but it introduces exploitable weaknesses of its own.

- Digraph frequencies survive. English digraphs such as TH, HE, IN, ER, and AN have characteristic frequencies. In the worked example, the pair NO encrypts to OQ and ON to QO: the cipher has a reversible symmetry, because swapping a plaintext pair often swaps the ciphertext pair in the same-row and same-column rules. An attacker can exploit this.
- The cipher is reciprocal for pairs in the same row or column. If plaintext AB encrypts to CD using rule 1 or 2, then plaintext CD encrypts to AB. This symmetry leaks structure.
- A pair of letters in the same row always encrypts to two letters from that row, and a pair in the same column always encrypts to two letters from that column. Over many messages, an attacker can build up frequency statistics for digraphs and recover the grid.
- Known plaintext is powerful. A short known crib gives several digraph mappings, which constrain the relative positions of letters in the square. With around 20 to 30 digraphs, the grid can be reconstructed by hand.
- The effective key space is large but the structure limits it. The number of possible 25-letter squares derived from keywords is far smaller than the theoretical number of permutations, and many squares produce similar statistical behaviour.

A systematic attack uses digraph frequency analysis, analogous to the letter frequency analysis that breaks monoalphabetic substitution ([[Frequency-Analysis]]). Because English digraph frequencies are well known, the most common ciphertext digraphs can be matched to the most common English digraphs, and the grid is reconstructed letter by letter by solving row and column constraints.

Historical cryptanalysts broke Playfair routinely by the 1920s. It remained in use into the Second World War mainly because it required no special equipment and was adequate against short-term, low-resource opponents, not because it was fundamentally secure.

## Comparison with other classical ciphers

| Cipher | Unit encrypted | Main weakness |
|---|---|---|
| Caesar | Single letter, fixed shift | 26 keys, brute force |
| Monoalphabetic substitution | Single letter, fixed map | Letter frequencies survive |
| Vigenere | Single letter, rotating shifts | Repeating key, Kasiski attack |
| Playfair | Letter pairs via grid | Digraph frequencies and symmetry |
| Hill | Blocks of letters via matrix | Linear algebra, known plaintext |
| One-time pad | Each letter, random key | None if key is truly random and unique |

Each step in the progression fixed the previous weakness but introduced a new one. Only the one-time pad, with a random non-repeating key as long as the message, achieves perfect security; see [[One-Time-Pad]].

## A digraph frequency attack in outline

Because Playfair preserves digraph statistics, an attacker can attack it much like a monoalphabetic substitution but with pairs.

The attacker first counts the most common ciphertext digraphs and compares them with the known frequency of English digraphs such as TH, HE, IN, ER, AN, RE, and ON. A candidate mapping from a ciphertext digraph to an English digraph constrains the positions of four letters in the 5 by 5 square.

The rectangle rule is especially informative. If a plaintext pair in different rows and columns encrypts to a ciphertext pair that is the same pair with columns swapped, the attacker learns that the four letters form a rectangle in the square. Accumulating many such constraints determines the relative positions of letters, and the grid can be reconstructed up to a few symmetries, which are resolved by trial decryption.

Known plaintext accelerates this dramatically. A crib of a few words provides many digraph pairs that directly constrain the grid. Historical cryptanalysts routinely broke Playfair traffic with a combination of digraph statistics and guessed words.

## Variants

Several variants were proposed to strengthen Playfair. The two-square and four-square ciphers use two or four grids to increase the key space and alter the transformation. The bifid cipher uses a single square but splits the coordinates of each letter across the message, mixing row and column information. These variants are more complex but still fall to statistical and known-plaintext attacks, because none introduces true confusion or a changing key.

## Common mistakes

Forgetting to insert X between doubled letters, making decryption ambiguous.

Losing information about whether a trailing X is filler or genuine, which the original message format must disambiguate.

Merging I and J without telling the receiver, causing decryption errors.

Assuming that encrypting pairs makes the cipher secure; digraph frequencies survive.

Using a memorable keyword, which shrinks the effective key space.

## Worked decryption of the example ciphertext

Decrypt "IXIVPVOQQO" with the same grid to confirm reversibility. Process the pairs IX, IV, PV, OQ, QO, using left instead of right for same-row pairs.

Pair IX: I is at row 2, column 1; X is at row 2, column 4. Same row, so shift left with wraparound. I moves from column 1 to column 5, giving M; X moves from column 4 to column 3, giving E. Result ME.

Pair IV: I at row 2, column 1; V at row 5, column 3. Different rows and columns, so use the rectangle. I takes V's column (3) in row 2, giving E; V takes I's column (1) in row 5, giving T. Result ET.

Pair PV: P at row 1, column 1; V at row 5, column 3. Rectangle: P takes column 3 in row 1, giving A; V takes column 1 in row 5, giving T. Result AT.

Pair OQ: O at row 4, column 3; Q at row 4, column 4. Same row, shift left: O goes to column 2, giving N; Q goes to column 3, giving O. Result NO.

Pair QO: Q at row 4, column 4; O at row 4, column 3. Same row, shift left: Q goes to column 3, giving O; O goes to column 2, giving N. Result ON.

The recovered text is MEETATNOON, matching the original plaintext after space removal.

This confirms reversibility, but it also highlights a practical hazard: Playfair is extremely sensitive to the exact grid and to the I/J merge convention. Both parties must construct the square identically and agree on filler handling, or decryption produces plausible-looking nonsense. Modern ciphers avoid such ambiguity through standardised specifications and test vectors.

## Summary

The Playfair cipher encrypts pairs of letters with a 5 by 5 keyword-derived grid, merging I and J and applying four positional rules. Encryption of "MEET AT NOON" with the key PLAYFAIR EXAMPLE gives `IXIVPVOQQO`. Encrypting pairs hides single-letter frequencies, an advance over earlier ciphers, but digraph frequencies survive, the same-row and same-column rules are reciprocal, and known plaintext reveals the grid layout. The cipher is breakable with digraph frequency analysis and is of historical and educational interest only. Never use it for real confidentiality.

## References

- [Cryptography and Network Security: Principles and Practice](https://www.pearson.com/en-us/subject-catalog/p/cryptography-and-network-security-principles-and-practice/P200000003364) — William Stallings, Pearson, 8th edition, 2022. Accessed 2026-11-24.
- [The Code Book](https://www.simonsingh.net/The_Black_Chamber/) — Simon Singh, Anchor, 1999. Accessed 2026-11-24.
- [Communication Theory of Secrecy Systems](https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf) — Claude E. Shannon, Bell System Technical Journal, 1949. Accessed 2026-11-24.
- [Handbook of Applied Cryptography](https://cacr.uwaterloo.ca/hac/) — Alfred Menezes, Paul van Oorschot, and Scott Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://www.cryptoplexity.org/) — Jonathan Katz and Yehuda Lindell, CRC Press, 3rd edition, 2020. Accessed 2026-11-24.
