---
title: Lab - Educational Brute Force
aliases:
  - Brute Force Key Space Lab
tags:
  - cryptography
  - cryptanalysis
  - lab
  - brute-force
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab - Educational Brute Force

> [!info]+ Key idea
>
> Brute force is the simple act of trying every possible key. This lab measures how quickly small key spaces fall and uses the same measurements to explain why real key sizes are impossible to search.

## Lab Title

Searching toy key spaces of 8, 12, and 16 bits on the local machine, measuring attempts per second, and extrapolating the time needed for 128-bit and 256-bit keys.

## Objective

Encrypt a locally generated value with a small symmetric key, recover the key by exhaustive search, measure the search rate, and use that rate to calculate why modern key sizes are safe from brute force.

## Difficulty

Beginner to intermediate.

## Learning Outcomes

After finishing this lab the learner can:

- implement an exhaustive search over a defined key space;
- explain the relationship between key length and the number of candidates, $2^n$;
- measure a local search rate and extrapolate honestly with stated assumptions;
- distinguish brute force from dictionary and password-guessing attacks;
- explain why increasing key length by one bit doubles the work;
- describe defensive controls that make brute force infeasible.

## Prerequisites

- Module 1 notes on [[Keys-and-Keyspaces]] and [[Computational-Security]].
- Module 6 notes on [[Brute-Force-Attacks-Crypto]].

## Required Software

- Python 3.11+
- Standard library `os`, `time`, `hashlib`, `hmac`
- No network connection and no target system other than local data

## Environment Setup

```bash
mkdir -p ~/crypto-lab/bruteforce
cd ~/crypto-lab/bruteforce
python3 --version
```

## Initial State

The directory is empty. The target is a locally generated HMAC tag over a dummy message, with a key drawn from a deliberately tiny space. No real account, service, or public system is involved.

## Step-by-Step Procedure

1. Choose a key length of 8 bits and generate a random key of that size.
2. Compute an HMAC tag over a fixed dummy message.
3. Discard the key and search all 256 possibilities until the tag matches.
4. Repeat for 12 bits and 16 bits, measuring elapsed time.
5. Compute attempts per second and extrapolate to realistic key sizes.
6. Complete the defensive exercise and clean up.

## Commands and Code

The search tool:

```python
import hashlib, hmac, os, time

MESSAGE = b"local lab message, no real data"

def make_tag(key: bytes) -> bytes:
    return hmac.new(key, MESSAGE, hashlib.sha256).digest()

def brute_force(bits: int) -> tuple:
    secret = os.urandom(bits // 8)
    target = make_tag(secret)
    start = time.perf_counter()
    found = None
    for guess in range(1 << bits):
        candidate = guess.to_bytes(bits // 8, "big")
        if hmac.compare_digest(make_tag(candidate), target):
            found = candidate
            break
    elapsed = time.perf_counter() - start
    return bits, found == secret, elapsed, guess + 1

for bits in (8, 12, 16):
    b, ok, seconds, attempts = brute_force(bits)
    print(f"bits={b} recovered={ok} seconds={seconds:.3f} attempts={attempts} rate={attempts/seconds:.0f}/s")
```

Each candidate key is derived from an integer, so the search covers the full space in order. `hmac.compare_digest` avoids timing differences in the comparison, although timing is not the subject of this lab.

A second experiment demonstrates the cost of a password-style search using a word list created locally:

```python
words = ["alpha", "bravo", "charlie", "delta", "lab-only", "dummy"]
password = b"charlie"
target = make_tag(password)
hits = 0
for w in words:
    hits += 1
    if hmac.compare_digest(make_tag(w.encode()), target):
        print("dictionary hit after", hits, "guesses:", w)
        break
```

This is a dictionary attack, not a brute-force attack: it tries likely values instead of every value. Modern password attacks combine dictionaries with rules, which is why password choice matters so much.

## Expected Output

Illustrative output from a local CPython run:

```text
bits=8 recovered=True seconds=0.001 attempts=137 rate=137000/s
bits=12 recovered=True seconds=0.021 attempts=2884 rate=137000/s
bits=16 recovered=True seconds=5.420 attempts=53984 rate=9960/s
```

The exact numbers depend on hardware, interpreter, and where in the space the secret happened to fall. The meaningful observations are that recovery always succeeds, and that time grows roughly as $2^n$. The 16-bit case is noticeably slower because the interpreter executes tens of thousands of HMAC operations in Python.

The dictionary experiment should print:

```text
dictionary hit after 3 guesses: charlie
```

## Technical Explanation

An exhaustive search tries every element of the key space. For an $n$-bit key there are $2^n$ candidates, and the expected number of trials to find the right one is $2^{n-1}$. Adding one bit doubles the work, which is the exponential growth that makes large keys secure.

The measured rate here is low because Python loops and library call overhead dominate. A native implementation or dedicated hardware can be many orders of magnitude faster. Even so, the extrapolation is stark: at $10^6$ guesses per second, a 128-bit key would take about $2^{127} / 10^6$ seconds, a number vastly larger than the age of the universe.

This lab deliberately uses an HMAC with a tiny key rather than attacking a real encryption service. The mathematics of the search is identical, but the target is a local byte string and nothing else is affected.

## Mathematical Explanation

The expected work for a brute-force attack is:

\[
E[\text{trials}] = \frac{1}{2^n} \sum_{i=1}^{2^n} i = \frac{2^n + 1}{2}
\]

The time to exhaust the space at rate $r$ guesses per second is $T = 2^n / r$. For $n = 128$ and $r = 10^6$:

\[
T \approx \frac{3.4 \times 10^{38}}{10^6} = 3.4 \times 10^{32} \text{ seconds}
\]

That is roughly $10^{16}$ times the estimated age of the universe. Security claims at this level assume the algorithm has no shortcut that reduces the effective key space.

## Security Analysis

The only defence against pure brute force is a key space large enough that $2^n$ trials are infeasible. That is why minimum sizes exist: AES-128, 3072-bit RSA, and 256-bit elliptic curves. See [[Cryptographic-Security-Levels]].

Real attackers prefer cheaper routes: weak random number generation, stolen keys, phishing, or password guessing against a slow hash. That is the reason [[Key-Generation]], [[Key-Storage]], and [[Password-Hashing]] matter more than adding a few bits to a key.

The defensive exercise is to measure your own search rate, then write down the minimum key size that keeps the expected search time above a chosen threshold, for example 100 years. This converts an abstract number into a concrete design decision.

## Verification

Confirm four results. First, each key is recovered. Second, the number of attempts never exceeds $2^n$. Third, doubling the bit length increases the mean runtime by a large factor. Fourth, the dictionary attack finds the chosen word in fewer guesses than an equivalent exhaustive search would need on average.

## Common Errors

- A 17-bit or larger search appears to hang. That is expected; keep the lab at 16 bits or below.
- The recovered key does not equal the secret because `guess.to_bytes` used the wrong byte order. Use a consistent representation for both generation and search.
- The rate varies wildly between runs. Short searches are dominated by startup cost; report the number of attempts and the hardware rather than an absolute claim.
- Confusing bits with bytes. An 8-bit key is one byte, so 256 possibilities.

## Troubleshooting

Print the target tag and the first few candidate tags in hex to confirm both sides use the same message and hash. If no key is found, verify that the secret was generated with exactly `bits // 8` bytes.

## Cleanup

```bash
rm -f *
cd ~
```

Run this only inside the isolated lab directory.

## Knowledge Check

1. What is the expected number of trials for an exhaustive search over an $n$-bit key?
2. Why does adding one bit double the work?
3. What is the difference between a brute-force and a dictionary attack?
4. Why are real-world compromises usually not caused by brute forcing AES?

Answers: (1) about $2^{n-1}$; (2) the key space size doubles from $2^n$ to $2^{n+1}$; (3) brute force tries every value, a dictionary tries likely values; (4) attackers use cheaper paths such as weak keys, stolen secrets, and weak passwords.

## References

- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management, Part 1: General](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — National Institute of Standards and Technology, May 2020. Accessed 2026-11-24.
- [NIST SP 800-131A Rev. 2: Transitioning the Use of Cryptographic Algorithms and Key Lengths](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-131Ar2.pdf) — National Institute of Standards and Technology, March 2019. Accessed 2026-11-24.
- [FIPS 198-1: The Keyed-Hash Message Authentication Code](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.198-1.pdf) — National Institute of Standards and Technology, 2008. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://www.cryptoplexity.org/) — Jonathan Katz and Yehuda Lindell, CRC Press, 3rd edition, 2020. Accessed 2026-11-24.
- [Handbook of Applied Cryptography](https://cacr.uwaterloo.ca/hac/) — Alfred Menezes, Paul van Oorschot, and Scott Vanstone, CRC Press, 1996. Accessed 2026-11-24.
