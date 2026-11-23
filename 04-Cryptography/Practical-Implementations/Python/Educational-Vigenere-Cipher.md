---
title: "Educational Vigenere Cipher"
aliases:
  - Python Vigenere Cipher Lab
  - Polyalphabetic Substitution Lab
tags:
  - cryptography
  - python
  - classical-cipher
  - lab
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Educational Vigenere Cipher

> [!info]+ Key idea
>
> The Vigenere cipher applies a different Caesar shift for each letter, chosen by repeating a keyword. This flattens letter frequencies and defeated simple analysis for centuries, but it is still insecure because the key repeats. This lab implements it and finds the key length with the index of coincidence, the same statistical idea used in [[Frequency-Analysis]].

> [!warning]+ Educational implementation only
>
> This is a classical cipher with no modern security. It has no integrity, it leaks key length through statistics, and it is trivially broken with enough ciphertext. Never use it to protect real data. Use [[AES-GCM-Encryption]] or [[ChaCha20-Poly1305]] instead.

## Lab Title

Educational Vigenere Cipher — implementing polyalphabetic substitution and measuring the repeating-key weakness with the index of coincidence.

## Objective

By the end of this lab you will be able to:

1. Describe how a keyword selects per-letter Caesar shifts.
2. Implement Vigenere encryption and decryption over mixed-case text.
3. Explain why repeating the key creates a periodic structure.
4. Compute the index of coincidence for candidate key lengths.
5. Recover a short key from a long ciphertext using frequency statistics.
6. Contrast this with a one-time pad, described in [[One-Time-Pad]].

## Difficulty

Intermediate. You need the Caesar cipher from [[Educational-Caesar-Cipher]] and basic statistics.

## Learning Outcomes

After completing this lab you can:

- Write the encryption rule $c_i = (p_i + k_{i \bmod m}) \bmod 26$.
- Preserve case and skip non-letters while keeping the key index aligned.
- Explain the difference between monoalphabetic and polyalphabetic substitution.
- Compute and interpret the index of coincidence.
- State exactly why a non-repeating, random key would change the security picture.

## Prerequisites

- [[Vigenere-Cipher]], [[Caesar-Cipher]], and [[Frequency-Analysis]].
- [[Modular-Arithmetic]] and [[Probability-Fundamentals]].
- Python 3.11+ with the standard library.

## Required Software

- Python 3.11+.
- Terminal and text editor. No third-party packages.

## Environment Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

## Initial State

A fresh directory with an active virtual environment. The primary example is the classic plaintext `ATTACKATDAWN` with key `LEMON`, which produces the well-known ciphertext `LXFOPVEFRNHR`.

## Step-by-Step Procedure

1. Confirm the environment is active.
2. Create `educational_vigenere_cipher.py` with the implementation below.
3. Run it and confirm the classic test vector.
4. Verify round-trip decryption on mixed-case text with punctuation.
5. Study the index-of-coincidence table and identify the dominant key length.
6. Read the recovered key and confirm it matches the original.
7. Complete verification and cleanup.

## Commands and Code

```python
"""Educational Vigenere cipher. Not secure. Standard library only."""

from collections import Counter

ALPHABET_SIZE = 26
ENGLISH_IC = 0.0667  # Approximate index of coincidence for English text.


def letter_to_number(char: str) -> int:
    """Map a letter to 0..25 regardless of case."""
    return ord(char.upper()) - ord("A")


def transform(text: str, key: str, decrypt: bool = False) -> str:
    """Encrypt or decrypt, preserving case and skipping non-letters."""
    shifts = [letter_to_number(ch) for ch in key if ch.isalpha()]
    if not shifts:
        raise ValueError("key must contain at least one letter")
    out: list[str] = []
    index = 0
    for char in text:
        if char.isalpha():
            base = ord("A") if char.isupper() else ord("a")
            shift = shifts[index % len(shifts)]
            if decrypt:
                shift = -shift
            out.append(chr(base + (ord(char) - base + shift) % ALPHABET_SIZE))
            index += 1
        else:
            out.append(char)
    return "".join(out)


def index_of_coincidence(text: str) -> float:
    """Return the probability that two random letters of text are equal."""
    letters = [ch.upper() for ch in text if ch.isalpha()]
    n = len(letters)
    if n < 2:
        return 0.0
    counts = Counter(letters)
    return sum(c * (c - 1) for c in counts.values()) / (n * (n - 1))


def best_key_length(ciphertext: str, max_length: int = 8) -> int:
    """Pick the key length whose columns have the highest average IC."""
    letters = "".join(ch for ch in ciphertext if ch.isalpha())
    scores = []
    for length in range(1, max_length + 1):
        columns = [letters[i::length] for i in range(length)]
        scores.append((sum(index_of_coincidence(col) for col in columns) / length, length))
    return max(scores)[1]


def main() -> None:
    plaintext = "ATTACKATDAWN"
    key = "LEMON"
    ciphertext = transform(plaintext, key)
    print("Educational Vigenere cipher (INSECURE)")
    print("  plaintext :", plaintext)
    print("  key       :", key)
    print("  ciphertext:", ciphertext)
    print("  expected  : LXFOPVEFRNHR")
    print("  decrypted :", transform(ciphertext, key, decrypt=True))

    mixed = "Meet me at the lab. Bring the map!"
    mixed_ct = transform(mixed, "key")
    print("\nMixed case and punctuation:")
    print("  plaintext :", mixed)
    print("  ciphertext:", mixed_ct)
    print("  decrypted :", transform(mixed_ct, "key", decrypt=True))

    long_text = (
        "THE VIGENERE CIPHER USES A KEYWORD TO SELECT SHIFTS FOR EACH LETTER "
        "AND THE KEYWORD REPEATS WHICH CREATES A PERIODIC STRUCTURE THAT CAN "
        "BE DETECTED WITH THE INDEX OF COINCIDENCE WHEN ENOUGH CIPHERTEXT IS "
        "AVAILABLE TO AN ATTACKER WHO KNOWS THE LANGUAGE OF THE PLAINTEXT"
    ) * 4
    sample_ct = transform(long_text, "LEMON")
    letters_only = "".join(ch for ch in sample_ct if ch.isalpha())
    print(f"\nIndex of coincidence of plaintext: {index_of_coincidence(long_text):.4f}")
    print(f"English reference value:          {ENGLISH_IC:.4f}")
    print("Candidate key lengths (average column IC, letters only):")
    for length in range(1, 9):
        columns = [letters_only[i::length] for i in range(length)]
        avg = sum(index_of_coincidence(col) for col in columns) / length
        print(f"  length {length}: {avg:.4f}")
    print("Best key length guess:", best_key_length(sample_ct))


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `transform` converts the key into a list of shifts once, then uses `index % len(shifts)` to repeat it. The `index` counter advances only for alphabetic characters, so spaces do not disturb the alignment.
- The `decrypt` flag negates the shift, reusing the same addition logic as encryption, exactly as in the Caesar lab.
- `index_of_coincidence` counts letter frequencies and computes $\sum c(c-1)/(n(n-1))$, the probability that two randomly chosen letters are identical. English text has a value near 0.0667, while random text is near 0.0385.
- `best_key_length` splits the ciphertext into columns by assuming a length, then averages the IC of each column. A correct key length gives columns that each behave like a Caesar-shifted English text, so their IC stays high.
- The long sample repeats a paragraph four times only to have enough characters for the statistic to stabilise. It is still educational text, not secret data.

Run it:

```bash
python educational_vigenere_cipher.py
```

## Expected Output

Illustrative output from Python 3.13 follows.

```text
Educational Vigenere cipher (INSECURE)
  plaintext : ATTACKATDAWN
  key       : LEMON
  ciphertext: LXFOPVEFRNHR
  expected  : LXFOPVEFRNHR
  decrypted : ATTACKATDAWN

Mixed case and punctuation:
  plaintext : Meet me at the lab. Bring the map!
  ciphertext: Wicd qc kx rri jkf. Zbmlq xfo qyz!
  decrypted : Meet me at the lab. Bring the map!

Index of coincidence of plaintext: 0.0763
English reference value:          0.0667
Candidate key lengths (average column IC, letters only):
  length 1: 0.0426
  length 2: 0.0423
  length 3: 0.0424
  length 4: 0.0423
  length 5: 0.0730
  length 6: 0.0411
  length 7: 0.0424
  length 8: 0.0411
Best key length guess: 5
```

The correct key length 5 stands out clearly, because only then do the five columns each contain letters shifted by a single key letter. Verify the mixed-case ciphertext on your own run if your sample text differs; the classic `LXFOPVEFRNHR` vector is fixed and must match exactly.

## Technical Explanation

The Vigenere cipher is polyalphabetic: the substitution changes from letter to letter according to a repeating keyword. For a key of length $m$, the plaintext position $i$ uses key letter $i \bmod m$. This flattens the frequency distribution because, for example, plaintext E is encrypted differently depending on its position.

The periodicity is the fatal weakness. If an attacker guesses the key length $m$, they can split the ciphertext into $m$ columns. Every letter in a column was encrypted with the same shift, so each column is effectively a Caesar cipher. The index of coincidence detects this: a correct column has the uneven distribution of English, while an incorrect column mixes many shifts and looks closer to uniform.

Once the length is known, each column can be solved by trying 26 shifts and choosing the one giving the most English-like letter frequencies. A one-time pad avoids this entirely by using a key as long as the message that never repeats, as explained in [[One-Time-Pad]]; that construction is information-theoretically secure, unlike Vigenere.

## Mathematical Explanation

Number letters $0$ to $25$. Let $p_i$ be the plaintext letter at position $i$, $k_j$ the $j$-th key letter with $j = i \bmod m$, and $c_i$ the ciphertext letter.

Encryption:

$$c_i = (p_i + k_{i \bmod m}) \bmod 26$$

Decryption:

$$p_i = (c_i - k_{i \bmod m}) \bmod 26$$

Classic vector check with plaintext `ATTACKATDAWN` (positions A=0, T=19, ...) and key `LEMON` (L=11, E=4, M=12, O=14, N=13):

- Position 0: A=0, key L=11, $c_0 = 11$ = L.
- Position 1: T=19, key E=4, $c_1 = 23$ = X.
- Position 2: T=19, key M=12, $c_2 = 31 \bmod 26 = 5$ = F.
- Position 3: A=0, key O=14, $c_3 = 14$ = O.
- Position 4: C=2, key N=13, $c_4 = 15$ = P.

These give `LXFOP`, matching the first five characters of the expected vector.

The index of coincidence for a text with letter counts $c_1,\ldots,c_{26}$ and length $n$ is:

$$IC = \frac{\sum_{i=1}^{26} c_i(c_i-1)}{n(n-1)}$$

For English this is about 0.0667. For uniformly random letters it approaches $1/26 \approx 0.0385$. A correct key-length column preserves the English value; an incorrect one trends toward random. The lab's length-5 score near 0.0730 versus about 0.042 for other lengths makes the decision unambiguous.

## Security Analysis

Vigenere resists the elementary frequency analysis that breaks Caesar, which is why it was considered strong for centuries. It fails under modern ciphertext-only attacks once enough text is available, because the repeating key leaves statistical traces. The Kasiski examination, which looks for repeated ciphertext substrings, is an alternative key-length technique described in [[Classical-Cryptography]].

The cipher provides no integrity: altering a ciphertext letter changes the plaintext predictably, with no tag to detect it. It also offers no forward secrecy or resistance to replay.

The educational lesson is precise: a key that repeats is not enough. Shannon's condition for perfect secrecy, discussed in [[Information-Theoretic-Security]] and [[One-Time-Pad]], requires the key to be as long as the message, truly random, and never reused. A 5-letter Vigenere key repeated over hundreds of letters is nowhere close.

## Verification

1. Confirm the classic vector `ATTACKATDAWN` with key `LEMON` yields `LXFOPVEFRNHR`.
2. Confirm decryption of the classic vector returns the plaintext exactly.
3. Verify that non-letters are unchanged in the mixed-case example.
4. Confirm the index-of-coincidence function returns about 0.0667 for a long English passage.
5. Confirm it returns about 0.038 for uniformly random letters from `string.ascii_uppercase`.
6. Confirm `best_key_length` returns 5 for the sample ciphertext.
7. Verify that changing the key length to 1 reduces the cipher to the Caesar cipher from [[Educational-Caesar-Cipher]].

## Common Errors

- Advancing the key index on spaces and punctuation: this shifts the alignment and corrupts decryption.
- Forgetting to negate the shift when decrypting.
- Using too little ciphertext for the IC test; short samples give noisy scores.
- Assuming a high IC proves the key length without checking neighbouring lengths.
- Lowercasing the entire key without also handling the text case consistently.

## Troubleshooting

If the classic vector does not match, print the computed shift list for `LEMON` and confirm it is `[11, 4, 12, 14, 13]`. If mixed-case decryption fails, verify that the key index increments only inside the alphabetic branch. If the IC test is inconclusive, multiply the sample text length by two and rerun.

## Cleanup

```bash
deactivate
cd ..
rm -rf educational-vigenere-cipher-lab
```

On Windows PowerShell use `Remove-Item -Recurse -Force educational-vigenere-cipher-lab`. No secrets were created.

## Knowledge Check

1. Write the Vigenere encryption formula and define every variable.
2. Why does repeating the key make the cipher vulnerable?
3. What is the index of coincidence of English text, and why does a correct key column preserve it?
4. Compute the first five ciphertext letters of `ATTACKATDAWN` under `LEMON` by hand.
5. How does a one-time pad differ from Vigenere?
6. Why does this cipher provide no integrity?

## References

- [Vigenère Cipher](https://en.wikipedia.org/wiki/Vigen%C3%A8re_cipher) — Wikipedia contributors, historical background. Accessed 2026-11-24.
- [Index of Coincidence](https://en.wikipedia.org/wiki/Index_of_coincidence) — Wikipedia contributors, statistical definition. Accessed 2026-11-24.
- [One-Time Pad](https://en.wikipedia.org/wiki/One-time_pad) — Wikipedia contributors, perfect secrecy discussion. Accessed 2026-11-24.
- [Python Documentation: collections.Counter](https://docs.python.org/3/library/collections.html#collections.Counter) — Python Software Foundation, current. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — NIST, 2001, modern replacement context. Accessed 2026-11-24.
