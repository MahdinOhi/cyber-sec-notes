---
title: Lab - Caesar Frequency Analysis
aliases:
  - Caesar Cipher Frequency Analysis Lab
tags:
  - cryptography
  - cryptanalysis
  - lab
  - classical
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab - Caesar Frequency Analysis

> [!info]+ Key idea
>
> A Caesar cipher preserves the frequency pattern of the underlying language. Counting letters is enough to recover the shift, which is why classical substitution offers no real confidentiality today.

## Lab Title

Breaking a locally generated Caesar ciphertext by frequency analysis and by exhaustive key search, then measuring how ciphertext length affects the reliability of the frequency method.

## Objective

Encrypt a locally written English passage with a Caesar shift, recover the plaintext without knowing the key using two independent methods, and complete a defensive exercise that explains why the technique fails against modern ciphers.

## Difficulty

Beginner. Only basic Python and counting are required.

## Learning Outcomes

After finishing this lab the learner can:

- describe the Caesar cipher as a shift over a 26-letter alphabet;
- compute a letter-frequency distribution from text;
- identify the shift by aligning ciphertext frequencies with English frequencies;
- recover the key by exhaustive search over all 26 possibilities;
- explain why frequency analysis breaks monoalphabetic substitution;
- explain why modern ciphers resist this kind of statistical attack.

## Prerequisites

- Module 2 notes on [[Caesar-Cipher]], [[Classical-Cryptography]], and [[Frequency-Analysis]].
- No network access is needed at any point.

## Required Software

- Python 3.11+
- Standard library only: `string`, `collections`, `random`

## Environment Setup

```bash
mkdir -p ~/crypto-lab/caesar
cd ~/crypto-lab/caesar
python3 --version
```

## Initial State

The directory is empty. The plaintext used in this lab is written locally and contains no personal or sensitive information. No public system is contacted.

## Step-by-Step Procedure

1. Write a local plaintext sample of at least 500 characters.
2. Encrypt it with a randomly chosen shift and discard the shift value.
3. Count ciphertext letter frequencies and compare them with expected English frequencies.
4. Find the shift that maximises the match and decrypt with it.
5. Recover the key independently by trying all 26 shifts and scoring the results.
6. Repeat with very short texts to observe failure.
7. Complete the defensive mitigation exercise and clean up.

## Commands and Code

Create the plaintext and encrypt it locally:

```python
import random, string

plaintext = (
    "Cryptography is the practice of securing information by transforming it "
    "into a form that unauthorized parties cannot read. The Caesar cipher is "
    "one of the oldest known techniques and it works by shifting every letter "
    "by the same amount. Because the pattern of letters is preserved, a simple "
    "count of letter frequencies reveals the shift. This sample text is long "
    "enough for that method to work reliably. Frequency analysis was developed "
    "by scholars in the Islamic world and later used widely in Europe. It remains "
    "an excellent teaching example because the mathematics is simple and visible. "
) * 3

shift = random.randrange(1, 26)   # the secret, not printed

def caesar(text: str, k: int) -> str:
    out = []
    for ch in text:
        if ch.isalpha():
            base = ord('a') if ch.islower() else ord('A')
            out.append(chr((ord(ch) - base + k) % 26 + base))
        else:
            out.append(ch)
    return "".join(out)

ciphertext = caesar(plaintext, shift)
open("cipher.txt", "w").write(ciphertext)
print("ciphertext length:", len(ciphertext))
print("first 80 chars:", ciphertext[:80])
```

The Caesar transformation for a lowercase letter with index $x$ is $y = (x + k) \bmod 26$. Spaces and punctuation are left untouched, which leaks word boundaries and further helps the attacker.

Frequency analysis uses a reference distribution for English:

```python
from collections import Counter
import string

ENGLISH = [0.0817, 0.0149, 0.0278, 0.0425, 0.1270, 0.0223, 0.0202, 0.0609,
           0.0697, 0.0015, 0.0077, 0.0403, 0.0241, 0.0675, 0.0751, 0.0193,
           0.0009, 0.0599, 0.0633, 0.0906, 0.0276, 0.0098, 0.0236, 0.0015,
           0.0197, 0.0007]

letters = [c.lower() for c in ciphertext if c.isalpha()]
counts = Counter(letters)
total = len(letters)
observed = [counts.get(chr(ord('a') + i), 0) / total for i in range(26)]

def score_for_shift(k: int) -> float:
    # If the plaintext letter is p, the ciphertext letter is p + k.
    return sum(observed[(i + k) % 26] * ENGLISH[i] for i in range(26))

best_k = max(range(26), key=score_for_shift)
print("estimated shift:", best_k)
print("decrypted prefix:", caesar(ciphertext, -best_k)[:80])
```

The scoring function asks: if ciphertext letter $i+k$ appears with the observed frequency, how well does it match the expected frequency of plaintext letter $i$? The shift with the largest weighted sum is the best candidate.

Exhaustive search with a readability score provides an independent check:

```python
COMMON = (" the ", " and ", " that ", " cipher ", " is ", " to ")

def readability(text: str) -> int:
    low = " " + text.lower() + " "
    return sum(low.count(word) for word in COMMON)

candidates = [(readability(caesar(ciphertext, -k)), k) for k in range(26)]
candidates.sort(reverse=True)
print("top three shifts:", [k for _, k in candidates[:3]])
print("best candidate plaintext:", caesar(ciphertext, -candidates[0][1])[:120])
```

## Expected Output

Illustrative output from one local run:

```text
ciphertext length: 1773
first 80 chars: Kzgxbwozixpg qa bpm xzikbqkm wn amkczqvo qvnwzuibqwv jg bzivanwzuqvo qb qvbw i n
estimated shift: 8
decrypted prefix: Cryptography is the practice of securing information by transforming it
top three shifts: [8, 25, 24]
best candidate plaintext: Cryptography is the practice of securing information by transforming it into a form that unauthorized parties cannot rea
```

The first 80 characters depend on the randomly chosen shift, so they will differ each run. The recovered shift and the decrypted prefix should agree with each other.

With a very short sample, for example `ciphertext[:40]`, the estimated shift is often wrong. That is an expected observation, not a bug.

## Technical Explanation

A Caesar cipher is a monoalphabetic substitution: each plaintext letter always maps to the same ciphertext letter. This preserves the statistical shape of the language. English letter frequencies are far from uniform; for example, `e` is about 12.7 percent of typical text while `z` is far below one percent. Aligning the two distributions reveals the shift.

Exhaustive search works because the key space is only 26 values. Trying all of them and scoring the output with common words is trivial. Key space size is a central concept in [[Keys-and-Keyspaces]]: a small key space is breakable even with a perfect algorithm.

Frequency analysis fails on short texts because random variation dominates the expected distribution. It also fails on a one-time pad with a truly random, never-reused key, because the ciphertext distribution is uniform and carries no statistical trace of the plaintext.

## Mathematical Explanation

Let $f_p(i)$ be the frequency of plaintext letter $i$ and $f_c(j)$ the observed ciphertext frequency. For a Caesar shift $k$:

\[
f_c(j) = f_p((j - k) \bmod 26)
\]

The recovery problem is therefore to find the $k$ that best aligns the two histograms. A simple estimator maximises the cross-correlation:

\[
\hat{k} = \arg\max_k \sum_{i=0}^{25} f_p(i) \, f_c((i + k) \bmod 26)
\]

This is the score used in the code. The correct shift produces the largest overlap because the histograms are the same shape, just rotated.

## Security Analysis

This attack is entirely local and educational. It uses text generated in this lab and requires no access to any external system. The defensive lesson is that hiding the algorithm does not help, which is [[Kerckhoffs-Principle]] in practice.

Mitigations against frequency analysis in real systems are not modifications of the Caesar cipher. They are the use of modern algorithms that diffuse the plaintext statistics across the ciphertext. AES in an authenticated mode produces output indistinguishable from random to an attacker without the key. A one-time pad provides information-theoretic secrecy when its key is random, as long as the message, and never reused. See [[One-Time-Pad]] and [[Confusion-and-Diffusion]].

## Verification

Confirm three results. First, the shift recovered by frequency analysis equals the shift found by exhaustive search. Second, decrypting with the recovered shift reproduces the exact local plaintext. Third, shortening the ciphertext to 40 characters often gives a wrong answer, demonstrating the role of sample size. Record the short-text result honestly, whatever it is.

## Common Errors

- The estimated shift is close but not exact because the local sample is too short or too repetitive. Increase the sample length or vary the wording.
- Decryption produces uppercase where lowercase was expected. The `caesar` helper preserves original case, so check the input text.
- The score function indexes the histogram in the wrong direction, giving an answer of $26 - k$. Compare against exhaustive search to catch this.
- Spaces are being shifted. The helper only transforms alphabetic characters, which is correct for this lab but also leaks word boundaries.

## Troubleshooting

Print the top five candidate shifts and their scores rather than only the best one. If two candidates are close, the text is probably too short. Inspect the observed histogram by printing the ten most common ciphertext letters and comparing them visually with the English top letters `etaoinshrd`.

## Cleanup

```bash
rm -f cipher.txt
cd ~
```

## Knowledge Check

1. Why does a Caesar cipher preserve letter frequencies?
2. What assumption does the frequency scoring function make about the plaintext?
3. Why does exhaustive search always succeed for this cipher?
4. What property of a modern cipher prevents this attack?

Answers: (1) every instance of a letter maps to the same ciphertext letter, so only the labels change; (2) that the plaintext is ordinary English with a known frequency distribution; (3) the key space has only 26 elements; (4) the ciphertext appears random and does not preserve plaintext letter statistics.

## References

- [Simon Singh, The Code Book](https://www.simonsingh.net/The_Black_Chamber/) — Simon Singh, Anchor, 1999. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management, Part 1: General](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — National Institute of Standards and Technology, May 2020. Accessed 2026-11-24.
- [Cryptography and Network Security: Principles and Practice](https://www.pearson.com/en-us/subject-catalog/p/cryptography-and-network-security-principles-and-practice/P200000003364) — William Stallings, Pearson, 8th edition, 2022. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://www.cryptoplexity.org/) — Jonathan Katz and Yehuda Lindell, CRC Press, 3rd edition, 2020. Accessed 2026-11-24.
- [Handbook of Applied Cryptography](https://cacr.uwaterloo.ca/hac/) — Alfred Menezes, Paul van Oorschot, and Scott Vanstone, CRC Press, 1996. Accessed 2026-11-24.
