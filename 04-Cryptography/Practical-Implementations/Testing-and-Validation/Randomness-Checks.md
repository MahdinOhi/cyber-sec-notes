---
title: Lab - Randomness Checks
aliases:
  - RNG Statistical Testing Lab
tags:
  - cryptography
  - testing
  - lab
  - randomness
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab - Randomness Checks

> [!info]+ Key idea
>
> Statistical tests can find a broken random source, but they cannot prove that a source is secure. This lab runs simple checks on local random bytes and explains what the results do and do not establish.

## Lab Title

Applying frequency, runs, and uniqueness checks to locally generated random bytes and comparing them with deliberately biased data.

## Objective

Generate bytes with `secrets`, compute simple statistics, compare them with a biased generator and a predictable generator, and explain why passing the checks is necessary but not sufficient for cryptographic randomness.

## Difficulty

Intermediate.

## Learning Outcomes

After finishing this lab the learner can:

- explain the role of statistical randomness tests;
- implement a monobit frequency check and a runs check;
- interpret a p-value correctly, and state what it does not prove;
- recognise biased and predictable generators with simple tests;
- explain why `random` must not be used for keys or nonces;
- describe the standards that govern approved random bit generators.

## Prerequisites

- Module 1 notes on [[Randomness-and-Entropy]], [[Entropy]], and [[Secure-Random-Number-Generation]].
- Module 6 notes on [[Weak-Random-Number-Generation]].

## Required Software

- Python 3.11+
- Standard library `secrets`, `random`, `math`, `collections`
- Optional: `scipy` for a formal chi-square p-value; the lab provides a manual calculation

## Environment Setup

```bash
mkdir -p ~/crypto-lab/randomness
cd ~/crypto-lab/randomness
python3 --version
```

## Initial State

The directory is empty. All bytes are generated locally. Three sources are compared: `secrets.token_bytes`, a biased source, and Python's `random` module used only as a negative example.

## Step-by-Step Procedure

1. Generate 100000 bytes from each source.
2. Compute the fraction of one bits.
3. Compute the number of runs and compare with the expected value.
4. Count duplicate 16-byte blocks.
5. Apply the checks to the `random` module and discuss why passing does not make it secure.
6. Clean up.

## Commands and Code

Save as `random_checks.py`:

```python
import secrets, random, math, struct

def bits(data: bytes):
    for b in data:
        for i in range(8):
            yield (b >> i) & 1

def monobit(data: bytes):
    xs = list(bits(data))
    ones = sum(xs)
    n = len(xs)
    # Standard normal approximation to the binomial test.
    s = (ones - n / 2) / math.sqrt(n / 4)
    return ones / n, s

def runs(data: bytes):
    xs = list(bits(data))
    r = 1 + sum(1 for i in range(1, len(xs)) if xs[i] != xs[i - 1])
    n = len(xs)
    expected = n / 2 + 1
    return r, expected

def duplicate_blocks(data: bytes, block=16):
    parts = [data[i:i+block] for i in range(0, len(data), block)]
    return len(parts) - len(set(parts))

def report(name, data):
    frac, s = monobit(data)
    r, expected = runs(data)
    print(f"{name}: ones={frac:.4f} z={s:+.2f} runs={r} expected~{expected:.0f} dup16={duplicate_blocks(data)}")

N = 100000
report("secrets", secrets.token_bytes(N))
report("biased", bytes((x >> 4) for x in secrets.token_bytes(N)))
report("random-module", bytes(random.getrandbits(8) for _ in range(N)))
```

The biased source keeps only the high nibble of each byte and shifts it into the low nibble. It should fail the monobit check because every byte has its upper four bits set to zero.

Demonstrate why `random` is unsuitable despite passing these checks:

```python
random.seed(1337)
a = bytes(random.getrandbits(8) for _ in range(16))
random.seed(1337)
b = bytes(random.getrandbits(8) for _ in range(16))
print("random module repeatable after seed:", a == b)
print("secrets repeatable:", secrets.token_bytes(16) == secrets.token_bytes(16))
```

The Mersenne Twister used by `random` is fully determined by its internal state. Observing enough outputs lets an attacker reconstruct that state and predict all future and past outputs. A statistical test on a single batch cannot detect that.

## Expected Output

Illustrative output from a local run:

```text
secrets: ones=0.5001 z=+0.17 runs=50021 expected~50000 dup16=0
biased: ones=0.2502 z=-345.00 runs=50031 expected~50000 dup16=0
random-module: ones=0.5003 z=+0.42 runs=49988 expected~50000 dup16=0
random module repeatable after seed: True
secrets repeatable: False
```

The exact numbers vary. The meaningful observations are that `secrets` and `random` look similar statistically, while the biased source is obvious, and that `random` is reproducible after a seed while `secrets` is not.

## Technical Explanation

The monobit check counts how many bits are one. For truly random bits, this follows a binomial distribution with $p = 0.5$. The normal approximation gives a z-score; values beyond about $\pm 3$ are unusual. The biased source produces far too few one bits and fails dramatically.

The runs check counts transitions between zero and one. For independent random bits, the expected number of runs in $n$ bits is about $n/2 + 1$. Too few runs indicate clustering; too many indicate forced alternation.

Duplicate 16-byte blocks should be essentially absent in 100000 bytes from a good source. A generator that cycles or has a small state would show repeats.

These checks are simple versions of tests in the NIST SP 800-22 suite. Passing them is a necessary sanity check but far from sufficient. A cryptographically secure random bit generator must also resist state recovery, be properly seeded with entropy, and follow an approved construction such as those in NIST SP 800-90A. FIPS 140-3 validation covers the module as a whole.

## Mathematical Explanation

For $n$ independent fair bits, the number of ones $X$ has mean $n/2$ and variance $n/4$. The standardised statistic is:

\[
z = \frac{X - n/2}{\sqrt{n/4}}
\]

which is approximately standard normal for large $n$. A value near zero is expected; $|z| > 3$ occurs with probability under about 0.3 percent.

The expected number of runs is:

\[
E[R] = \frac{n}{2} + 1
\]

because each adjacent pair differs with probability one half. A large deviation suggests dependence between bits.

For duplicate blocks, the birthday bound gives an expected count of about $m^2 / (2 \cdot 2^{128})$ for $m$ blocks of 128 bits, which is negligible for realistic $m$.

## Security Analysis

The lab uses only locally generated data. Its defensive lesson is about interpretation: statistical tests detect gross failures such as a stuck bit or a short cycle, but cannot certify security.

Use `secrets` or the operating system's cryptographically secure interface for keys, nonces, and tokens. Use `random` only for simulations and teaching. In regulated environments, use a DRBG from a FIPS-validated module and follow SP 800-90B for entropy source validation. See [[Key-Generation]] and [[Secure-Random-Number-Generation]].

## Verification

Confirm four results. First, `secrets` has a one-bit fraction near 0.5 and a z-score within about $\pm 3$. Second, the biased source fails the monobit check. Third, the `random` module passes the statistical checks but is repeatable after a fixed seed. Fourth, no duplicate 16-byte blocks appear in the `secrets` sample. Record the actual numbers in your notes.

## Common Errors

- The biased source uses `x & 0x0f` instead of `x >> 4`, producing a similar bias but a different fraction. Either is fine; label the transformation correctly.
- A z-score near zero is interpreted as proof of security. It is only consistency with one statistical property.
- The `random` module is used for a real key in another part of your work. Replace it immediately with `secrets`.
- Duplicate blocks appear because the sample is too large for a short-nonce generator. That is a real finding, not noise.

## Troubleshooting

Print the first 32 bytes in hex from each source for visual inspection. If the z-score is large for `secrets`, rerun once; a single anomaly at the three-sigma level can occur by chance. Persistent anomalies indicate a platform problem.

## Cleanup

```bash
rm -f random_checks.py
cd ~
```

## Knowledge Check

1. What does the monobit check measure?
2. Why does `random` pass these checks but remain unsuitable for keys?
3. What is the correct interpretation of a z-score within three?
4. Which standards govern approved random bit generators?

Answers: (1) the balance of zero and one bits; (2) its Mersenne Twister state can be reconstructed from outputs; (3) consistency with one statistical property, not proof of security; (4) NIST SP 800-90A, SP 800-90B, and FIPS 140-3.

## References

- [NIST SP 800-90A Rev. 1: Recommendation for Random Number Generation Using Deterministic Random Bit Generators](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-90Ar1.pdf) — National Institute of Standards and Technology, June 2015. Accessed 2026-11-24.
- [NIST SP 800-90B: Recommendation for the Entropy Sources Used for Random Bit Generation](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-90B.pdf) — National Institute of Standards and Technology, January 2018. Accessed 2026-11-24.
- [NIST SP 800-22 Rev. 1a: A Statistical Test Suite for Random and Pseudorandom Number Generators](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-22r1a.pdf) — National Institute of Standards and Technology, 2010. Accessed 2026-11-24.
- [FIPS 140-3: Security Requirements for Cryptographic Modules](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.140-3.pdf) — National Institute of Standards and Technology, March 2019. Accessed 2026-11-24.
- [Python secrets documentation](https://docs.python.org/3/library/secrets.html) — Python Software Foundation, current. Accessed 2026-11-24.
