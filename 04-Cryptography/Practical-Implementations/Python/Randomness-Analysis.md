---
title: "Randomness Analysis"
aliases:
  - Python Randomness Analysis Lab
  - Mersenne Twister Prediction Lab
tags:
  - cryptography
  - python
  - randomness
  - cryptanalysis
  - lab
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Randomness Analysis

> [!info]+ Key idea
>
> Random-looking output is not the same as secure randomness. Python's `random` module produces statistically decent sequences that are fully predictable once 624 outputs are observed, while `secrets` draws from the operating system's cryptographically secure generator. This lab measures simple statistical properties and then breaks `random` outright.

> [!warning] Never use `random` for security values
>
> The `random` module appears here only as the subject of an attack. Keys, nonces, tokens, salts, and passwords must use `secrets` or a library that calls the operating system generator, as explained in [[Secure-Random-Number-Generation]].

## Lab Title

Randomness Analysis — comparing `secrets` and `random` with statistical tests, then predicting the Mersenne Twister from 624 observed outputs.

## Objective

By the end of this lab you will be able to:

1. Generate random bytes and integers with `secrets`.
2. Apply monobit and runs statistical tests to a bit sequence.
3. Explain why passing statistical tests does not establish security.
4. Recover the internal state of Python's Mersenne Twister from 624 outputs.
5. Predict future outputs of `random` with `setstate`.
6. State the properties required of a cryptographic random number generator.

## Difficulty

Advanced. You need [[Probability-Fundamentals]], [[Random-Variables]], and [[Entropy]].

## Learning Outcomes

After completing this lab you can:

- Describe the difference between statistical and cryptographic randomness.
- Explain the 19937-bit state of the Mersenne Twister and why 624 words reveal it.
- Implement untempering and state reconstruction.
- Interpret monobit and runs statistics with appropriate caution.
- Choose the correct Python API for each randomness task.

## Prerequisites

- [[Randomness-and-Entropy]], [[Secure-Random-Number-Generation]], [[Weak-Random-Number-Generation]].
- [[Probability-Fundamentals]], [[Entropy]], [[Information-Theory-Basics]].
- Python 3.11+ with the standard library.

## Required Software

- Python 3.11+.
- Terminal and text editor. No third-party packages.

## Environment Setup

```bash
python3 --version
python3 -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

## Initial State

A fresh directory with an active environment. No files are created. All sequences are generated in memory during the run.

## Step-by-Step Procedure

1. Confirm the environment is active.
2. Create `randomness_analysis.py` with the code below.
3. Run it and read the statistical test results.
4. Confirm the Mersenne Twister prediction matches the true future outputs.
5. Explain why `secrets` would defeat the same attack.
6. Complete verification and cleanup.

## Commands and Code

```python
"""Randomness analysis lab. random is used only to demonstrate its insecurity."""

import math
import random
import secrets


def bits_from_bytes(data: bytes) -> list[int]:
    """Expand bytes into a list of bits, most significant bit first."""
    return [(byte >> shift) & 1 for byte in data for shift in range(7, -1, -1)]


def monobit_statistic(bits: list[int]) -> float:
    """Return the standardised difference between ones and zeros."""
    ones = sum(bits)
    n = len(bits)
    if n == 0:
        return 0.0
    return (2 * ones - n) / math.sqrt(n)


def runs_statistic(bits: list[int]) -> tuple[int, int]:
    """Return the number of runs and the number of transitions."""
    if not bits:
        return 0, 0
    transitions = sum(1 for i in range(1, len(bits)) if bits[i] != bits[i - 1])
    return transitions + 1, transitions


def unshift_right(value: int, shift: int) -> int:
    """Invert a right-shift-xor step of the Mersenne Twister tempering."""
    result = value
    for _ in range(32 // shift + 1):
        result = value ^ (result >> shift)
    return result & 0xFFFFFFFF


def unshift_left(value: int, shift: int, mask: int) -> int:
    """Invert a left-shift-xor step of the Mersenne Twister tempering."""
    result = value
    for _ in range(32 // shift + 1):
        result = value ^ ((result << shift) & mask)
    return result & 0xFFFFFFFF


def untemper(value: int) -> int:
    """Reverse the four tempering steps to recover a raw MT state word."""
    value = unshift_right(value, 18)
    value = unshift_left(value, 15, 0xEFC60000)
    value = unshift_left(value, 7, 0x9D2C5680)
    value = unshift_right(value, 11)
    return value


def statistics_demo() -> None:
    secure_bits = bits_from_bytes(secrets.token_bytes(4096))
    random.seed(7)
    weak_bits = bits_from_bytes(random.randbytes(4096))
    for label, bits in (("secrets", secure_bits), ("random", weak_bits)):
        runs, transitions = runs_statistic(bits)
        print(f"  {label}: monobit={monobit_statistic(bits):.3f}, "
              f"runs={runs}, transitions={transitions}")


def prediction_demo() -> None:
    # The seed is public here so the demonstration is reproducible.
    random.seed(12345)
    observed = [random.getrandbits(32) for _ in range(624)]
    future = [random.getrandbits(32) for _ in range(5)]

    state_words = [untemper(word) for word in observed]
    state = (3, tuple(state_words + [624]), None)
    random.setstate(state)
    predicted = [random.getrandbits(32) for _ in range(5)]
    print("Mersenne Twister prediction from 624 outputs")
    print("  true future:", [hex(x) for x in future])
    print("  predicted:  ", [hex(x) for x in predicted])
    print("  prediction correct:", predicted == future)


def main() -> None:
    print("Randomness analysis")
    statistics_demo()
    print()
    prediction_demo()
    print("\nSecure alternative")
    token = secrets.token_hex(16)
    print("  secrets.token_hex(16) length:", len(token), "hex characters")
    print("  secrets.randbelow(100) in range:", 0 <= secrets.randbelow(100) < 100)


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `bits_from_bytes` expands each byte into eight bits so the statistical tests operate on a binary sequence.
- `monobit_statistic` standardises the difference between ones and zeros. Values near zero look balanced; large absolute values indicate bias. It is a necessary but far from sufficient test.
- `runs_statistic` counts transitions between consecutive bits. Too few or too many runs indicate structure.
- `unshift_right` and `unshift_left` invert the Tempering shifts and XORs. Iterating converges because each step's effect on the low or high bits diminishes.
- `untemper` reverses all four tempering operations, recovering the raw state word from each observed 32-bit output.
- `setstate` receives `(3, tuple(624 words + index), None)`. Setting the index to 624 forces a twist, so the next generated words match the original generator's future outputs exactly.
- The secure alternative uses `secrets` for a token and a bounded integer. The operating system generator cannot be reconstructed from observed outputs.

Run it:

```bash
python randomness_analysis.py
```

## Expected Output

Illustrative output from Python 3.13 follows. Statistical values vary with the random sample; the prediction result is exact and reproducible.

```text
Randomness analysis
  secrets: monobit=-2.420, runs=16466, transitions=16465
  random: monobit=-1.757, runs=16456, transitions=16455

Mersenne Twister prediction from 624 outputs
  true future: ['0xf8a76ffd', '0xd9820ed4', '0xb3b2cbcd', '0x7b8837d1', '0xeab59d63']
  predicted:   ['0xf8a76ffd', '0xd9820ed4', '0xb3b2cbcd', '0x7b8837d1', '0xeab59d63']
  prediction correct: True

Secure alternative
  secrets.token_hex(16) length: 32 hex characters
  secrets.randbelow(100) in range: True
```

These values were recorded from a real run. The statistical numbers vary because the `secrets` sample changes every run; the future words are fixed by seed 12345 and the prediction Boolean is always `True`.

## Technical Explanation

The Mersenne Twister has an internal state of 19937 bits and generates 32-bit outputs by twisting the state and then applying a reversible tempering function. After 624 consecutive 32-bit outputs, every state word has appeared once, so the full state can be reconstructed by untempering. From that point, all future outputs are deterministic.

This is why statistical tests are not security tests. A generator can produce beautifully uniform bits and still be predictable. The monobit and runs tests here are classic checks from the NIST SP 800-22 suite, but passing them says only that obvious biases are absent.

`secrets` delegates to the operating system generator, such as `getrandom()` on Linux or `BCryptGenRandom` on Windows. These generators collect entropy from hardware and system events, reseed continuously, and are designed so that observing outputs does not reveal internal state.

Related failures have occurred in real systems: predictable random values in session tokens, nonces, and key generation have led to major compromises, as surveyed in [[Weak-Random-Number-Generation]] and [[Nonce-Reuse-Attacks]].

## Mathematical Explanation

The Mersenne Twister state is an array of 624 words of 32 bits, giving $624 \times 32 = 19968$ bits, of which 19937 are used. The tempering function applies four invertible transformations:

$$y = x \oplus (x \gg 11)$$
$$y = y \oplus ((y \ll 7) \& \texttt{0x9d2c5680})$$
$$y = y \oplus ((y \ll 15) \& \texttt{0xefc60000})$$
$$y = y \oplus (y \gg 18)$$

Define the variables:

- $x$ is a raw state word.
- $y$ is the tempered output.
- $\gg$ and $\ll$ are right and left shifts.
- The hexadecimal constants are masks defined by the generator.

Because each transformation is invertible, untempering recovers $x$ from $y$. After collecting 624 outputs, the attacker has all 624 raw state words. Calling `setstate` with those words and an index of 624 reproduces the generator exactly.

The monobit statistic is:

$$Z = \frac{2n_1 - n}{\sqrt{n}}$$

where $n_1$ is the number of ones and $n$ is the total number of bits. Under a fair Bernoulli model, $Z$ is approximately standard normal, so $|Z| > 3$ occurs rarely by chance. The runs statistic counts maximal sequences of identical bits; too few runs indicate correlation.

For a cryptographic generator, predicting the next bit from any amount of past output must be infeasible. The Mersenne Twister fails this requirement decisively after 624 words.

## Security Analysis

Never use `random`, `Math.random()` in JavaScript, or similar general-purpose generators for security values. Even seeding them with a secret does not help: an attacker who observes enough output can reconstruct the state, and the seed space of 32-bit seeds is brute-forceable.

Use `secrets.token_bytes` for keys and nonces, `secrets.token_urlsafe` for tokens, and `secrets.randbelow` for bounded integers. When a library generates keys internally, as in [[AES-GCM-Encryption]] and [[Ed25519-Signatures]], it already uses the secure source.

Entropy availability matters on embedded systems and early boot. A generator cannot create unpredictability from nothing; it needs a hardware or environmental source, which is the subject of [[Entropy]] and [[Secure-Random-Number-Generation]].

Statistical testing still has value as a regression check for hardware generators and implementations, but it must never be treated as proof of security. NIST SP 800-22 provides a battery of tests for that purpose.

## Verification

1. Confirm the prediction Boolean is `True`.
2. Confirm exactly 624 observed outputs are needed.
3. Confirm `secrets.token_hex(16)` returns 32 hex characters.
4. Confirm `secrets.randbelow(100)` always returns a value below 100.
5. Change the seed and confirm the prediction still works.
6. Replace `random.seed(12345)` with no seed and confirm the attack still works after collecting the outputs.
7. Confirm no `random` call is used for any key, nonce, or token in the secure section.

## Common Errors

- Believing that a statistical test passing means a generator is cryptographically secure.
- Using `random` for keys, nonces, salts, or tokens.
- Collecting fewer than 624 words and expecting full-state recovery.
- Forgetting that `getrandbits(32)` yields tempered output, not raw state.
- Comparing floating-point statistics to exact expected values; they vary by run.

## Troubleshooting

If the prediction fails, confirm exactly 624 outputs are collected and that the state tuple uses index 624. If untempering produces values above 32 bits, check the masks and the final `& 0xFFFFFFFF`. If statistics look extreme, increase the sample size.

## Cleanup

```bash
deactivate
cd ..
rm -rf randomness-analysis-lab
```

On Windows PowerShell use `Remove-Item -Recurse -Force randomness-analysis-lab`. No keys or secrets were generated.

## Knowledge Check

1. Why does passing statistical tests not prove cryptographic security?
2. How many 32-bit Mersenne Twister outputs reveal the full state?
3. What does untempering recover?
4. Why is `secrets` not predictable from past outputs?
5. Name two real assets that have been compromised by weak randomness.
6. What is the role of NIST SP 800-22 in randomness evaluation?

## References

- [NIST Special Publication 800-22 Rev. 1a](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-22r1a.pdf) — NIST, 2010, statistical test suite. Accessed 2026-11-24.
- [Python Documentation: secrets](https://docs.python.org/3/library/secrets.html) — Python Software Foundation, current. Accessed 2026-11-24.
- [Python Documentation: random](https://docs.python.org/3/library/random.html) — Python Software Foundation, current. Accessed 2026-11-24.
- [Mersenne Twister](https://en.wikipedia.org/wiki/Mersenne_Twister) — M. Matsumoto and T. Nishimura, general reference. Accessed 2026-11-24.
- [RFC 4086: Randomness Requirements for Security](https://www.rfc-editor.org/rfc/rfc4086) — IETF, 2005. Accessed 2026-11-24.
