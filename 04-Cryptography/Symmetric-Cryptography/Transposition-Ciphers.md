---
title: Transposition Ciphers
aliases:
  - Transposition Cipher
  - Permutation Cipher
tags:
  - cryptography
  - classical
  - cipher
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Transposition Ciphers

> [!info]+ Key idea
>
> A transposition cipher rearranges the positions of letters without changing the letters themselves. It hides word boundaries and local patterns, but leaves letter frequencies completely unchanged, so anagram-style and pattern-based attacks recover the message.

## What this note covers

This note explains transposition ciphers, in which the positions of letters are permuted according to a key. It covers the rail fence cipher, columnar transposition, and double transposition, with worked examples, Python educational implementations, and the attacks that break them. It explains why permutation alone cannot provide confidentiality.

The note belongs to the classical section ([[Classical-Cryptography]]), follows [[Hill-Cipher]], and leads to [[One-Time-Pad]]. It uses [[Substitution-and-Permutation]] and [[Frequency-Analysis]].

## Definition and idea

A transposition cipher (also called a permutation cipher) rearranges the letters of the plaintext according to a rule determined by the key. No letter is changed: every plaintext letter appears exactly once in the ciphertext, only in a different position.

Mathematically, a transposition is a permutation $\pi$ of the positions $\{1, 2, \ldots, n\}$ of a message of length $n$. Encryption places the letter at position $i$ into position $\pi(i)$:

\[
C_{\pi(i)} = P_i
\]

Decryption applies the inverse permutation $\pi^{-1}$. Because a permutation is a bijection, the operation is always reversible.

This is the exact opposite of a substitution cipher ([[Monoalphabetic-Substitution-Cipher]]): substitution changes letter identities but keeps positions, while transposition changes positions but keeps letter identities. Modern ciphers use both, as explained in [[Substitution-and-Permutation]] and [[Confusion-and-Diffusion]].

## The rail fence cipher

The rail fence cipher is the simplest transposition. The plaintext is written diagonally across a number of "rails" (rows), then read off row by row.

With two rails, write the letters alternately on the top and bottom rail. For the message "ATTACK AT DAWN" (spaces removed, "ATTACKATDAWN"), the letters fall as:

- Rail 1 (top): positions 1, 3, 5, 7, 9, 11 → A, T, C, A, D, W
- Rail 2 (bottom): positions 2, 4, 6, 8, 10, 12 → T, A, K, T, A, N

Reading rail 1 then rail 2 gives the ciphertext "ATCADWTAKTAN".

Decryption reconstructs the rail lengths and distributes the ciphertext letters back onto the rails, then reads diagonally. With an even number of rails the two rows have equal length; with an odd number the top rail may have one extra letter, which must be tracked.

With three rails, the pattern zigzags: A on row 1, T on row 2, T on row 3, A on row 2, C on row 1, and so on. The number of rails is the key. There are very few useful rail counts, so brute force is trivial: try each rail count from 2 upward and look for readable text.

## Columnar transposition

Columnar transposition is stronger and more flexible. The plaintext is written into a rectangle row by row, and the columns are read out in an order determined by a keyword.

Worked example. Encrypt "ATTACK AT DAWN" with the keyword "ZEBRA".

First remove spaces: "ATTACKATDAWN" (12 letters). The keyword has 5 letters, so write the text into rows of 5:

```text
A T T A C
K A T D A
W N
```

The last row has only 2 letters, so pad it with three filler characters, one X for each empty cell:

```text
A T T A C
K A T D A
W N X X X
```

Now determine the column order from the keyword ZEBRA. Sort its distinct letters alphabetically: A, B, E, R, Z. They therefore have ranks A=1, B=2, E=3, R=4, Z=5. The keyword letters in positions 1 to 5 are Z, E, B, R, A, whose ranks are 5, 3, 2, 4, 1. Reading the columns in ascending rank order gives: column 5 (A), column 3 (B), column 2 (E), column 4 (R), column 1 (Z).

Extract each column top to bottom:

- Column 5: C, A, X → "CAX"
- Column 3: T, T, X → "TTX"
- Column 2: T, A, N → "TAN"
- Column 4: A, D, X → "ADX"
- Column 1: A, K, W → "AKW"

Ciphertext: "CAXTTXTANADXAKW".

Decryption reconstructs the rectangle dimensions from the ciphertext length and keyword length, refills the columns in the key order, and reads the rows, then strips filler characters.

> [!note]+ Keyword ranking
>
> If a keyword contains repeated letters, the repeated occurrences are ranked left to right to give a deterministic order. For example, in "BANANA" the A's are ranked by their positions. This detail is essential for interoperability.

## Double transposition

A single columnar transposition can be strengthened by applying a second transposition with a different keyword, or by applying the same transposition twice. This is called double transposition. It was used by several armies in the twentieth century because it is easy to perform by hand yet produces a more thorough scrambling.

Double transposition still preserves letter frequencies, because no letter is ever changed. Frequency analysis alone does not break it directly, but pattern analysis and known-plaintext techniques do. With enough ciphertext or a good crib, the two keyword lengths can be found by searching permutations and checking which reconstruction produces readable text.

## Python educational implementation

The following program implements the rail fence cipher with two rails and a columnar transposition keyed by a keyword.

```python
"""Educational transposition ciphers. For teaching only."""

def rail_fence_encrypt(text: str, rails: int = 2) -> str:
    rows = [[] for _ in range(rails)]
    row, direction = 0, 1
    for ch in text:
        rows[row].append(ch)
        if row == 0:
            direction = 1
        elif row == rails - 1:
            direction = -1
        row += direction
    return "".join("".join(r) for r in rows)

def rail_fence_decrypt(text: str, rails: int = 2) -> str:
    # Determine how many characters belong to each rail.
    n = len(text)
    pattern = []
    row, direction = 0, 1
    for _ in range(n):
        pattern.append(row)
        if row == 0:
            direction = 1
        elif row == rails - 1:
            direction = -1
        row += direction
    counts = [pattern.count(r) for r in range(rails)]
    rows, idx = [], 0
    for count in counts:
        rows.append(list(text[idx:idx + count]))
        idx += count
    result = []
    for r in pattern:
        result.append(rows[r].pop(0))
    return "".join(result)

def columnar_encrypt(text: str, keyword: str) -> str:
    cols = len(keyword)
    order = sorted(range(cols), key=lambda i: keyword[i])
    rows = [list(text[i:i + cols]) for i in range(0, len(text), cols)]
    pad = (-len(text)) % cols
    if pad:
        rows[-1] += ["X"] * pad
    return "".join(row[c] for c in order for row in rows)

print(rail_fence_encrypt("ATTACKATDAWN", 2))       # ATCADWTAKTAN
print(rail_fence_decrypt("ATCADWTAKTAN", 2))       # ATTACKATDAWN
print(columnar_encrypt("ATTACKATDAWN", "ZEBRA"))   # CAXTTXTANADXAKW
```

To run it, save as `transposition.py` and run `python transposition.py` with Python 3.11 or later. The expected outputs are the rail fence ciphertext `ATCADWTAKTAN`, its decryption back to `ATTACKATDAWN`, and the columnar ciphertext `CAXTTXTANADXAKW`. The code was reasoned through but not executed in the writing environment.

## Why transposition ciphers are insecure

Transposition changes positions but not letter identities, which leaves several exploitable traces.

- Letter frequencies are exactly preserved. If English text has 12.7 percent E's, the ciphertext has 12.7 percent E's. An attacker immediately knows the language and can apply frequency-based techniques.
- Word patterns can survive partially. If spaces are preserved, word lengths are visible. Even when spaces are removed, common digraphs and trigrams such as THE and ING appear with their normal frequencies, just scrambled across positions.
- The key space is small for simple schemes. The rail fence has only a handful of useful rail counts. A columnar transposition with a keyword of length $m$ has at most $m!$ column orders, which is large for, say, $m = 10$, but the structure allows attacks far better than brute force.
- Known plaintext is powerful. Given a crib, an attacker can test which permutation maps the known plaintext positions to the observed ciphertext positions and recover the column order.
- Anagram-style attacks work because the ciphertext is a rearrangement of the plaintext. For a short message, trying plausible rearrangements is easy.

The fundamental problem is the absence of confusion. A transposition is a linear permutation of positions: it provides diffusion of position but no non-linear change of values. As Shannon showed, both properties are needed for security ([[Confusion-and-Diffusion]]). Modern block ciphers always combine substitution with permutation ([[Substitution-and-Permutation]]).

The diagram below shows the contrast between the two classical approaches.

```mermaid
flowchart LR
    subgraph SUB["Substitution"]
        SP["Letters change"] --> SK["Positions stay"]
        SK --> SL["Frequencies change, patterns survive"]
    end
    subgraph TRA["Transposition"]
        TP["Letters stay"] --> TK["Positions change"]
        TK --> TL["Frequencies survive, patterns hidden"]
    end
```

Neither branch alone is sufficient. Only their combination, repeated over many rounds with key-dependent mixing, produces a secure cipher.

## From transposition to modern ciphers

The idea of permutation did not disappear; it became one half of modern cipher design. DES uses expansion and P-permutations ([[Data-Encryption-Standard]]), and AES uses ShiftRows and MixColumns ([[AES-ShiftRows]], [[AES-MixColumns]]). The difference is that these permutations operate on bits and bytes within a non-linear round structure, so letter or byte frequencies do not survive in a usable form.

The one-time pad ([[One-Time-Pad]]) is the only classical construction with perfect security, and it achieves that through a random key as long as the message, not through clever transposition.

## Attacks on columnar transposition

A columnar transposition can be attacked without knowing the keyword by searching over possible column counts.

For each candidate column count $m$, the attacker writes the ciphertext into a grid with $m$ columns and tries to reconstruct the column order. Because the plaintext is English, the correct arrangement will produce rows that look like English text, while wrong arrangements produce gibberish. The attacker can score candidate arrangements using letter and digraph frequencies.

A more direct method uses known plaintext. If the attacker knows a crib, they can determine where those letters must have been in the grid and deduce the column order from the positions of the corresponding ciphertext letters. With a few cribs, the keyword is recovered.

If the keyword length is known, the number of possible column orders is at most $m!$. For $m = 5$ this is only 120, which is trivial to search. Even for $m = 10$, three million arrangements are within reach of a computer, and frequency scoring quickly identifies the right one.

## Double transposition and its limits

Applying two transpositions with different keywords makes the cipher harder to break by hand, because the relationship between plaintext positions and ciphertext positions is more complex. Double transposition was used militarily into the Second World War.

Its limits are fundamental. No letter is ever changed, so letter frequencies are exactly preserved, and the cipher remains a permutation of positions. An attacker with enough ciphertext can use statistical patterns in digraph and trigraph positions to recover the two permutations, and a known crib gives strong constraints. The cipher provides diffusion of position but no confusion about letter identity; see [[Confusion-and-Diffusion]].

Modern block ciphers use permutation extensively, but always together with non-linear substitution and key-dependent round structure, which is what makes the permutation useful rather than transparent; see [[Substitution-and-Permutation]].

## Common mistakes

Preserving spaces and punctuation, which reveals word lengths directly.

Using a keyword with repeated letters without a consistent ranking rule, causing decryption failures.

Assuming that double transposition is secure because it is hard to do by hand.

Using a very short keyword, which gives a tiny number of column orders.

Treating the cipher as a code and reusing the same key for many messages.

## Worked decryption of the columnar example

Recovering "ATTACKATDAWN" from the ciphertext "CAXTTXTANADXAKW" with keyword ZEBRA shows the reverse procedure.

The ciphertext has 15 letters and the keyword has 5 letters, so the grid has 3 full rows of 5. The column order from the keyword ranking is 5, 3, 2, 4, 1 as computed earlier. To refill the grid, take the ciphertext in chunks of three characters, one chunk per column in that order:

- Column 5 (rank 1): CAX
- Column 3 (rank 2): TTX
- Column 2 (rank 3): TAN
- Column 4 (rank 4): ADX
- Column 1 (rank 5): AKW

Place each chunk down its column:

```text
Row 1: A T T A C
Row 2: K A T D A
Row 3: W N X X X
```

Reading the rows gives "ATTACKATDAWNXXX". The three trailing X characters are the filler added during encryption and are removed, leaving "ATTACKATDAWN". This works only because the receiver knows the rule for distinguishing filler from genuine final letters; a message format that does not specify this is ambiguous.

## A note on terminology

Historically, transposition and substitution are grouped under the heading of classical ciphers, and the distinction is not always sharp. A product cipher combines several substitution and transposition stages, which is exactly what modern block ciphers do; see [[Substitution-Permutation-Networks]]. The Hill cipher ([[Hill-Cipher]]) is sometimes called a block transposition because it mixes letters within a block, but it is really a linear substitution. What matters is not the label but whether the operation changes letter identities, rearranges positions, or does both.

## Keyword ranking revisited

The ranking rule for repeated keyword letters deserves a concrete illustration. Take the keyword "BANANA". Alphabetically the distinct letters are A, B, N, so the A occurrences get ranks 1, 3, and 6 in left-to-right order, the B gets rank 2, and the two N's get ranks 4 and 5. Reading the keyword B, A, N, A, N, A left to right, the rank sequence is 2, 1, 4, 3, 5, 6, and columns are read in ascending rank order.

Without this left-to-right tie-breaking rule, two implementations would produce different column orders and could not communicate. This is a small example of a general cryptographic principle: any ambiguity in a specification becomes an interoperability bug, and in security-relevant code it can become a vulnerability. Standard algorithms avoid ambiguity through precise specifications and published test vectors; see [[Cryptographic-Standards-and-Recommendations]].

## Summary

A transposition cipher permutes the positions of letters without changing their values. The rail fence writes letters across rows and reads them off; columnar transposition writes into a keyword-sized grid and reads columns in key order. A worked example with keyword ZEBRA turns "ATTACKATDAWN" into `CAXTTXTANADXAKW`. The ciphers are insecure because letter frequencies are exactly preserved, word and digraph patterns leak, key spaces are small or structurally attackable, and known plaintext reveals the permutation. Transposition provides diffusion of position but no confusion, so it must be combined with substitution, as in modern ciphers.

## References

- [Cryptography and Network Security: Principles and Practice](https://www.pearson.com/en-us/subject-catalog/p/cryptography-and-network-security-principles-and-practice/P200000003364) — William Stallings, Pearson, 8th edition, 2022. Accessed 2026-11-24.
- [The Code Book](https://www.simonsingh.net/The_Black_Chamber/) — Simon Singh, Anchor, 1999. Accessed 2026-11-24.
- [Communication Theory of Secrecy Systems](https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf) — Claude E. Shannon, Bell System Technical Journal, 1949. Accessed 2026-11-24.
- [Handbook of Applied Cryptography](https://cacr.uwaterloo.ca/hac/) — Alfred Menezes, Paul van Oorschot, and Scott Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://www.cryptoplexity.org/) — Jonathan Katz and Yehuda Lindell, CRC Press, 3rd edition, 2020. Accessed 2026-11-24.
