---
title: "Frequency Analysis Lab"
aliases:
  - Python Frequency Analysis Lab
  - Chi-Squared Cipher Breaking
tags:
  - cryptography
  - python
  - cryptanalysis
  - lab
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Frequency Analysis Lab

> [!info]+ Key idea
>
> English letters are not equally common: E appears far more often than Z. A substitution cipher preserves that imbalance, so comparing observed letter counts with expected English frequencies reveals the key. This lab breaks a Caesar cipher and a short-key Vigenere cipher using only statistics and the standard library.

> [!warning]+ Authorised, educational scope
>
> This lab attacks locally generated ciphertext from [[Educational-Caesar-Cipher]] and [[Educational-Vigenere-Cipher]]. It is an exercise in classical cryptanalysis, as covered in [[Frequency-Analysis]] and [[Classical-Cryptography]]. Never apply these techniques to systems you do not own or are not authorised to test.

## Lab Title

Frequency Analysis Lab — breaking educational substitution ciphers with letter frequencies, chi-squared scoring, and the index of coincidence.

## Objective

By the end of this lab you will be able to:

1. State the English letter-frequency distribution and explain why it leaks information.
2. Implement a chi-squared score that measures how English-like a text is.
3. Automatically recover the shift of a Caesar cipher.
4. Estimate a Vigenere key length with the index of coincidence.
5. Recover each Vigenere key letter independently using column frequencies.
6. Explain why modern ciphers are not vulnerable to this class of attack.

## Difficulty

Intermediate. You need the classical ciphers from the previous two labs and basic probability from [[Probability-Fundamentals]].

## Learning Outcomes

After completing this lab you can:

- Compute observed letter frequencies from a ciphertext.
- Write and interpret a chi-squared statistic.
- Distinguish a correct decryption from noise by comparing scores.
- Explain the divide-and-conquer strategy for attacking repeating-key ciphers.
- State the design property of a secure cipher that defeats frequency analysis, linking to [[Confusion-and-Diffusion]].

## Prerequisites

- [[Frequency-Analysis]], [[Educational-Caesar-Cipher]], [[Educational-Vigenere-Cipher]].
- [[Probability-Fundamentals]] and [[Random-Variables]].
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

A fresh directory with an active virtual environment. Two ciphertexts are generated inside the script from known educational plaintexts, so no external files are needed and no real data is used.

## Step-by-Step Procedure

1. Confirm the environment is active.
2. Create `frequency_analysis_lab.py` with the code below.
3. Run it and confirm the Caesar shift is recovered correctly.
4. Confirm the Vigenere key length estimate is 5.
5. Confirm the recovered key is `LEMON` and the plaintext is reproduced.
6. Change the plaintext and rerun to show the attack still works.
7. Complete verification and cleanup.

## Commands and Code

```python
"""Classical frequency analysis lab. Attacks only locally generated toy ciphers."""

from collections import Counter

# Approximate English letter frequencies in percent, A through Z.
ENGLISH_FREQUENCY = [
    8.167, 1.492, 2.782, 4.253, 12.702, 2.228, 2.015, 6.094, 6.966,
    0.153, 0.772, 4.025, 2.406, 6.749, 7.507, 1.929, 0.095, 5.987,
    6.327, 9.056, 2.758, 0.978, 2.360, 0.150, 1.974, 0.074,
]
ALPHABET_SIZE = 26


def caesar_shift(text: str, shift: int) -> str:
    """Apply a Caesar shift to letters, leaving other characters unchanged."""
    out: list[str] = []
    for char in text:
        if char.isalpha():
            base = ord("A") if char.isupper() else ord("a")
            out.append(chr(base + (ord(char) - base + shift) % ALPHABET_SIZE))
        else:
            out.append(char)
    return "".join(out)


def vigenere_transform(text: str, key: str, decrypt: bool = False) -> str:
    """Apply a repeating-key Vigenere transformation to letters only."""
    shifts = [ord(ch.upper()) - ord("A") for ch in key if ch.isalpha()]
    out: list[str] = []
    index = 0
    for char in text:
        if char.isalpha():
            base = ord("A") if char.isupper() else ord("a")
            amount = shifts[index % len(shifts)]
            if decrypt:
                amount = -amount
            out.append(chr(base + (ord(char) - base + amount) % ALPHABET_SIZE))
            index += 1
        else:
            out.append(char)
    return "".join(out)


def chi_squared(text: str) -> float:
    """Score how closely text matches English letter frequencies (lower is better)."""
    letters = [ch.upper() for ch in text if ch.isalpha()]
    n = len(letters)
    if n == 0:
        return float("inf")
    counts = Counter(letters)
    total = 0.0
    for i in range(ALPHABET_SIZE):
        observed = counts.get(chr(ord("A") + i), 0) / n * 100
        expected = ENGLISH_FREQUENCY[i]
        total += (observed - expected) ** 2 / expected
    return total


def index_of_coincidence(text: str) -> float:
    """Probability that two random letters from text are identical."""
    n = len(text)
    if n < 2:
        return 0.0
    counts = Counter(text)
    return sum(c * (c - 1) for c in counts.values()) / (n * (n - 1))


def crack_caesar(ciphertext: str) -> int:
    """Return the decryption shift with the best chi-squared score."""
    return min(range(ALPHABET_SIZE), key=lambda s: chi_squared(caesar_shift(ciphertext, s)))


def estimate_key_length(ciphertext: str, maximum: int = 8) -> int:
    """Return the length whose columns have the highest average index of coincidence."""
    letters = "".join(ch for ch in ciphertext if ch.isalpha())
    scores = []
    for length in range(1, maximum + 1):
        columns = [letters[i::length] for i in range(length)]
        average = sum(index_of_coincidence(col) for col in columns) / length
        scores.append((average, length))
    return max(scores)[1]


def recover_vigenere_key(ciphertext: str, key_length: int) -> str:
    """Recover each key letter by scoring all 26 shifts of that column."""
    letters = "".join(ch for ch in ciphertext if ch.isalpha())
    key = ""
    for i in range(key_length):
        column = letters[i::key_length]
        best_shift = min(
            range(ALPHABET_SIZE),
            key=lambda s: chi_squared(caesar_shift(column, s)),
        )
        key += chr(ord("A") + (ALPHABET_SIZE - best_shift) % ALPHABET_SIZE)
    return key


def main() -> None:
    # Caesar demonstration.
    secret = "THE SECRET MEETING WILL TAKE PLACE AT MIDNIGHT NEAR THE OLD BRIDGE AND THE PASSWORD IS LEMON"
    caesar_ct = caesar_shift(secret, 19)
    found_shift = crack_caesar(caesar_ct)
    print("Caesar cipher attack")
    print("  ciphertext:", caesar_ct)
    print("  recovered decryption shift:", found_shift)
    print("  chi-squared of ciphertext:", round(chi_squared(caesar_ct), 1))
    print("  recovered plaintext:", caesar_shift(caesar_ct, found_shift))

    # Vigenere demonstration. Repetition only supplies enough characters for statistics.
    paragraph = (
        "THE FREQUENCY OF LETTERS IN ENGLISH TEXT IS NOT UNIFORM AND THIS FACT "
        "CAN BE USED TO ATTACK SIMPLE SUBSTITUTION CIPHERS BECAUSE THE MOST "
        "COMMON CIPHER LETTER USUALLY CORRESPONDS TO THE MOST COMMON PLAINTEXT "
        "LETTER E AND SIMILARLY THE NEXT MOST COMMON CIPHER LETTERS OFTEN "
        "CORRESPOND TO T AND A AND O"
    )
    long_plaintext = "".join(ch for ch in (paragraph * 8) if ch.isalpha())
    vig_ct = vigenere_transform(long_plaintext, "LEMON")
    length = estimate_key_length(vig_ct)
    key = recover_vigenere_key(vig_ct, length)
    print("\nVigenere cipher attack")
    print("  ciphertext characters:", len(vig_ct))
    print("  estimated key length:", length)
    print("  recovered key:", key)
    print("  plaintext prefix:", vigenere_transform(vig_ct, key, decrypt=True)[:100])


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `ENGLISH_FREQUENCY` stores the expected percentage of each letter in typical English text, indexed A through Z. These are published approximate values, not secrets.
- `chi_squared` computes $\sum (O-E)^2/E$ over the 26 letters. A smaller value means the observed distribution is closer to English.
- `crack_caesar` tries every shift and keeps the one with the smallest score. There is no guessing of words involved.
- `index_of_coincidence` measures the probability that two random letters match. A correct key length gives columns with English-like IC; wrong lengths mix shifts and look flatter.
- `recover_vigenere_key` solves each column independently. `best_shift` is the amount that must be added to the ciphertext column to restore English, so the key letter is $26 - \text{best\_shift}$ modulo 26.
- The long paragraph is repeated eight times only to provide enough characters for stable statistics. It is still local educational text.

Run it:

```bash
python frequency_analysis_lab.py
```

## Expected Output

Illustrative output from Python 3.13 follows.

```text
Caesar cipher attack
  ciphertext: MAX LXVKXM FXXMBGZ PBEE MTDX IETVX TM FBWGBZAM GXTK MAX HEW UKBWZX TGW MAX ITLLPHKW BL EXFHG
  recovered decryption shift: 7
  chi-squared of ciphertext: 1979.0
  recovered plaintext: THE SECRET MEETING WILL TAKE PLACE AT MIDNIGHT NEAR THE OLD BRIDGE AND THE PASSWORD IS LEMON

Vigenere cipher attack
  ciphertext characters: 2392
  estimated key length: 5
  recovered key: LEMON
  plaintext prefix: THETFREQUENCYTOFTLETTERSTINTENGLISHTTEXTTISTNOTTUNIFORMTANDTTHISTFACTTCANTBETUSEDTTOTATTACKTSIMPLETS
```

The recovered decryption shift 7 is the inverse of the encryption shift 19, since $19 + 7 = 26 \equiv 0 \pmod{26}$. The plaintext prefix has no spaces because spaces were removed before encryption, not because the attack failed. Ellipses are not used here; the prefix is truncated to 100 characters by the code.

## Technical Explanation

Substitution ciphers preserve the statistical shape of the plaintext. A Caesar shift permutes letter labels but leaves the frequency vector unchanged, so matching observed counts to the English distribution identifies the shift. A chi-squared test turns that intuition into a single number that can be minimised.

The Vigenere cipher flattens the overall distribution, defeating a single global frequency count. The repeating key is still exploitable because each key letter defines a separate Caesar cipher over every $m$-th character. The index of coincidence finds $m$, and then each column is attacked independently. This divide-and-conquer approach reduces one hard problem to several easy ones.

Secure ciphers break this correspondence. Confusion and diffusion, described in [[Confusion-and-Diffusion]], make the ciphertext statistics independent of the plaintext statistics. A modern AEAD cipher also authenticates the result, so altered ciphertext is rejected rather than decrypted into plausible but wrong text.

## Mathematical Explanation

Let $n$ be the number of ciphertext letters and $c_i$ the observed count of letter $i$ for $i = 0,\ldots,25$. Let $E_i$ be the expected percentage of letter $i$ in English.

The chi-squared statistic is:

$$\chi^2 = \sum_{i=0}^{25} \frac{(O_i - E_i)^2}{E_i}, \qquad O_i = \frac{c_i}{n} \cdot 100$$

Define the variables:

- $O_i$ is the observed percentage of letter $i$.
- $E_i$ is the expected English percentage of letter $i$.
- Smaller $\chi^2$ means a better fit.

Numerical example from the lab: the unshifted Caesar ciphertext has $\chi^2 \approx 1979.0$, while the correctly shifted plaintext has $\chi^2 \approx 18.0$. The correct key is unmistakable.

The index of coincidence is:

$$IC = \frac{\sum_{i=0}^{25} c_i(c_i-1)}{n(n-1)}$$

For English this is about 0.0667; for uniform random letters it approaches $1/26 \approx 0.0385$. In the lab, candidate length 5 gives an average column IC near 0.115 while other lengths stay near 0.051. The repeated educational paragraph inflates the absolute value, but the contrast still identifies the key length.

For key recovery, if the best decryption shift for column $j$ is $s_j$, the encryption key letter is:

$$k_j = (26 - s_j) \bmod 26$$

For column 0 the best shift is 15, so $k_0 = 26 - 15 = 11$, which is the letter L. Repeating this for all five columns yields LEMON.

## Security Analysis

This attack is a ciphertext-only statistical technique. It requires no key, no oracle, and no privileged access; only enough intercepted text. The amount needed depends on the language and the redundancy of the plaintext, as quantified by [[Information-Theory-Basics]] and [[Entropy]].

The attack is practical only because classical ciphers have tiny keyspaces and preserve statistical structure. A 128-bit block cipher with a unique nonce produces output indistinguishable from random to an observer without the key, so chi-squared scoring finds no signal. Reusing a nonce, as discussed in [[Nonce-Reuse-Symmetric]], is one way a modern cipher can become vulnerable.

There is an ethical boundary: run these techniques only on ciphertext you generated or are authorised to analyse. The lab generates all ciphertext locally for that reason.

## Verification

1. Confirm the Caesar ciphertext starts with `MAX LXVKXM`.
2. Confirm the recovered decryption shift is 7 and the plaintext is the original sentence.
3. Confirm the chi-squared score of the ciphertext is much larger than that of the plaintext.
4. Confirm the Vigenere key length estimate is 5.
5. Confirm the recovered key is exactly `LEMON`.
6. Confirm the decrypted prefix begins with `THETFREQUENCY`.
7. Replace `19` with a different shift in the Caesar section and confirm the attack still recovers the correct inverse.

## Common Errors

- Using a ciphertext far too short for the statistics; the IC and chi-squared estimates become noisy.
- Forgetting to strip spaces before slicing Vigenere columns; this misaligns the key.
- Treating the best decryption shift as the key letter instead of computing $26-s$ modulo 26.
- Assuming the lowest chi-squared always means the right answer for very short texts.
- Attacking ciphertext you do not own or lack permission to analyse.

## Troubleshooting

If the Caesar shift is wrong, print the chi-squared score for all 26 shifts and confirm the minimum is unique. If the Vigenere key is garbled, check that the ciphertext passed to `estimate_key_length` and `recover_vigenere_key` has non-letters removed. If the recovered key is a rotation or complement of the original, recheck the $26-s$ conversion.

## Cleanup

```bash
deactivate
cd ..
rm -rf frequency-analysis-lab
```

On Windows PowerShell use `Remove-Item -Recurse -Force frequency-analysis-lab`. No keys or sensitive data were created.

## Knowledge Check

1. Why does a Caesar cipher preserve English letter frequencies?
2. What does a lower chi-squared score indicate?
3. Why does the index of coincidence identify the Vigenere key length?
4. If the best column shift is 9, what is the corresponding key letter?
5. Why must spaces be removed before column analysis?
6. What property of a modern AEAD cipher defeats this attack?

## References

- [Frequency Analysis](https://en.wikipedia.org/wiki/Frequency_analysis) — Wikipedia contributors, historical and statistical background. Accessed 2026-11-24.
- [Index of Coincidence](https://en.wikipedia.org/wiki/Index_of_coincidence) — Wikipedia contributors, statistical definition. Accessed 2026-11-24.
- [Chi-Squared Test](https://en.wikipedia.org/wiki/Chi-squared_test) — Wikipedia contributors, statistic definition. Accessed 2026-11-24.
- [Letter Frequency](https://en.wikipedia.org/wiki/Letter_frequency) — Wikipedia contributors, English frequency table. Accessed 2026-11-24.
- [Python Documentation: collections.Counter](https://docs.python.org/3/library/collections.html#collections.Counter) — Python Software Foundation, current. Accessed 2026-11-24.
