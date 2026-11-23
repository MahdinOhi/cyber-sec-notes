---
title: "Euclidean Algorithm Lab"
aliases:
  - Python Euclidean Algorithm Lab
  - GCD in Python
tags:
  - cryptography
  - python
  - mathematics
  - lab
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Euclidean Algorithm Lab

> [!info]+ Key idea
>
> The Euclidean algorithm finds the greatest common divisor (GCD) of two integers by repeatedly replacing a pair with the smaller number and the remainder. This lab implements it, counts its steps, and shows why it is fast enough to underpin key generation in [[RSA-Key-Generation]].

> [!warning]+ Educational parameters only
>
> The integers here are small enough to trace by hand. They are not cryptographic parameters. GCD computation appears in real systems with numbers hundreds of digits long, but the algorithm is identical.

## Lab Title

Euclidean Algorithm Lab — implementing and tracing the classical GCD algorithm in pure Python, then using it to test coprimality.

## Objective

By the end of this lab you will be able to:

1. State the Euclidean algorithm and explain why it terminates.
2. Implement `gcd` iteratively and recursively.
3. Trace the sequence of remainders for a given pair of integers.
4. Explain the connection between GCD and coprime numbers in [[Greatest-Common-Divisor]].
5. Measure how the number of steps grows with input size.
6. Use `math.gcd` correctly in production code.

This lab supports [[Greatest-Common-Divisor]] and leads directly into [[Extended-Euclidean-Algorithm-Lab]] and [[Modular-Inverse-Lab]].

## Difficulty

Beginner. You need integer division, remainders, and basic loops. No cryptography library is required.

## Learning Outcomes

After completing this lab you can:

- Compute $\gcd(a,b)$ by hand and in code.
- Explain the invariant $\gcd(a,b) = \gcd(b, a \bmod b)$.
- Count division steps and relate the worst case to Fibonacci numbers.
- Decide whether two numbers are coprime, a prerequisite for RSA key generation.
- Choose the standard-library function over a hand-written one for real work.

## Prerequisites

- Python 3.11+.
- The theory in [[Greatest-Common-Divisor]] and [[Modular-Arithmetic]].
- Comfort with the `%` operator from [[Modular-Arithmetic-Lab]].

## Required Software

- Python 3.11+ with the standard library only.
- A terminal and text editor.

## Environment Setup

Create a dedicated virtual environment following the same pattern as [[Modular-Arithmetic-Lab]].

On Linux or macOS:

```bash
python3 --version
python3 -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
python --version
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

No `pip install` is needed. The `math.gcd` function ships with Python.

## Initial State

A fresh directory with an active virtual environment and no source files. The worked example uses $a = 1071$ and $b = 462$, a classic pair whose GCD is 21.

## Step-by-Step Procedure

1. Confirm the virtual environment is active.
2. Create `euclidean_algorithm_lab.py` with the functions below.
3. Run the script and study the trace for 1071 and 462.
4. Verify each division step with a calculator or by hand.
5. Compare your iterative and recursive results on several pairs.
6. Run the step-count experiment and describe the pattern.
7. Complete the verification checklist and clean up.

## Commands and Code

```python
"""Euclidean algorithm lab using only the Python standard library."""

from math import gcd as stdlib_gcd


def gcd_iterative(a: int, b: int) -> int:
    """Return gcd(a, b) by repeated remainder, using Euclidean's method."""
    a, b = abs(a), abs(b)
    while b != 0:
        a, b = b, a % b
    return a


def gcd_recursive(a: int, b: int) -> int:
    """Return gcd(a, b) using the recursive formulation of the algorithm."""
    a, b = abs(a), abs(b)
    if b == 0:
        return a
    return gcd_recursive(b, a % b)


def gcd_trace(a: int, b: int) -> list[tuple[int, int, int]]:
    """Record each (a, b, remainder) triple until the remainder is zero."""
    steps: list[tuple[int, int, int]] = []
    a, b = abs(a), abs(b)
    while b != 0:
        remainder = a % b
        steps.append((a, b, remainder))
        a, b = b, remainder
    return steps


def are_coprime(a: int, b: int) -> bool:
    """Return True when gcd(a, b) is 1, which is required for modular inverses."""
    return gcd_iterative(a, b) == 1


def count_steps(a: int, b: int) -> int:
    """Count how many divisions the iterative algorithm performs."""
    return len(gcd_trace(a, b))


def main() -> None:
    a, b = 1071, 462
    print("Euclidean algorithm trace for", a, "and", b)
    print("  a      b      a mod b")
    for x, y, r in gcd_trace(a, b):
        print(f"  {x:>4}  {y:>4}  {r:>7}")

    result = gcd_iterative(a, b)
    print("\nComputed gcd:", result)
    print("Recursive gcd:", gcd_recursive(a, b))
    print("Standard library gcd:", stdlib_gcd(a, b))

    print("\nCoprimality checks:")
    for pair in [(17, 5), (21, 6), (13, 26), (9, 28)]:
        print(f"  gcd{pair} = {gcd_iterative(*pair)} -> coprime={are_coprime(*pair)}")

    print("\nStep counts (worst cases are consecutive Fibonacci numbers):")
    fib = [0, 1]
    for _ in range(10):
        fib.append(fib[-1] + fib[-2])
    for n in fib[3:11]:
        print(f"  steps for ({n}, {fib[fib.index(n) - 1]}) = {count_steps(n, fib[fib.index(n) - 1])}")


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `gcd_iterative` keeps the invariant that the GCD of the current pair equals the GCD of the original pair. The assignment `a, b = b, a % b` is simultaneous in Python, so the old value of `a` is used to compute the remainder.
- The loop stops when `b` becomes 0. At that point `a` is the GCD, because $\gcd(a, 0) = a$.
- `abs` at the start handles negative inputs, since the GCD is defined as a non-negative number.
- `gcd_recursive` expresses the same idea in one line. Python's recursion limit makes it unsuitable for extremely large inputs, but it is useful for teaching.
- `gcd_trace` stores each step so you can inspect the algorithm rather than trust it.
- `are_coprime` is the test used before computing a modular inverse, which you will need in [[RSA-Key-Generation]].
- `stdlib_gcd` is the function to use in real code: it is written in C, handles arbitrary integers, and is heavily tested.

Run it:

```bash
python euclidean_algorithm_lab.py
```

## Expected Output

Illustrative output from Python 3.13 follows.

```text
Euclidean algorithm trace for 1071 and 462
  a      b      a mod b
  1071   462        147
   462   147         21
   147    21          0

Computed gcd: 21
Recursive gcd: 21
Standard library gcd: 21

Coprimality checks:
  gcd(17, 5) = 1 -> coprime=True
  gcd(21, 6) = 3 -> coprime=False
  gcd(13, 26) = 13 -> coprime=False
  gcd(9, 28) = 1 -> coprime=True

Step counts (worst cases are consecutive Fibonacci numbers):
  steps for (2, 1) = 1
  steps for (3, 2) = 2
  steps for (5, 3) = 3
  steps for (8, 5) = 4
  steps for (13, 8) = 5
  steps for (21, 13) = 6
  steps for (34, 21) = 7
  steps for (55, 34) = 8
```

The trace ends with a zero remainder, and the last non-zero remainder is 21.

## Technical Explanation

The Euclidean algorithm relies on the observation that any common divisor of $a$ and $b$ also divides $a - qb$ for any integer $q$. Choosing $q = \lfloor a/b \rfloor$ gives the remainder $r = a \bmod b$, so the common divisors of $a$ and $b$ are exactly the common divisors of $b$ and $r$. That reduces the problem to a smaller pair.

Termination is guaranteed because the second argument strictly decreases: $0 \le a \bmod b < b$. A strictly decreasing sequence of non-negative integers must reach zero. When the remainder is zero, the other number is the GCD.

The algorithm is remarkably efficient. Lamé's theorem states that the number of division steps is at most five times the number of decimal digits of the smaller number. The worst case occurs for consecutive Fibonacci numbers, which is what the step-count section demonstrates. For a 2048-bit RSA modulus this means only a few thousand divisions, easily performed in milliseconds.

## Mathematical Explanation

Let $a$ and $b$ be non-negative integers, not both zero. The greatest common divisor $\gcd(a,b)$ is the largest positive integer that divides both.

Define the variables:

- $a$ is the current larger argument.
- $b$ is the current smaller argument.
- $q = \lfloor a/b \rfloor$ is the quotient.
- $r = a - qb = a \bmod b$ is the remainder, with $0 \le r < b$.

The core identity is:

$$\gcd(a, b) = \gcd(b, a \bmod b)$$

Proof sketch: let $d = \gcd(a,b)$. Then $d \mid a$ and $d \mid b$, so $d \mid (a - qb) = r$, meaning $d$ is a common divisor of $b$ and $r$. Conversely, any common divisor of $b$ and $r$ divides $b$ and $r + qb = a$, so it divides $\gcd(a,b)$. The sets of common divisors are identical, so their greatest elements are equal.

Worked example with $a = 1071$, $b = 462$:

1. $1071 = 2 \cdot 462 + 147$, so $\gcd(1071,462) = \gcd(462,147)$.
2. $462 = 3 \cdot 147 + 21$, so $\gcd(462,147) = \gcd(147,21)$.
3. $147 = 7 \cdot 21 + 0$, so $\gcd(147,21) = 21$.

Therefore $\gcd(1071,462) = 21$, matching the program.

Two integers are coprime when $\gcd(a,b) = 1$. This condition is essential for the existence of a modular inverse, developed in [[Extended-Euclidean-Algorithm-Lab]] and [[Multiplicative-Inverses]].

## Security Analysis

The Euclidean algorithm itself leaks little about its inputs when implemented on public values such as RSA moduli. However, when the inputs are secret, the sequence of divisions can leak information through timing and branch patterns. For example, algorithms that select the exponent bits of a secret according to the data can be attacked with timing measurements, as described in [[Timing-Attacks]].

In practice, GCD is most often applied to public data: checking that $e$ and $\phi(n)$ are coprime during RSA key generation, or reducing fractions in public parameters. Secret-dependent GCD operations should use constant-time libraries, not the loop shown here.

The step-count experiment also matters for denial-of-service resistance: an algorithm whose runtime grows linearly with the value rather than the bit length would be vulnerable to huge inputs. Euclid's logarithmic behaviour avoids this.

## Verification

1. Confirm the trace shows remainders 147, 21, and 0.
2. Confirm all three GCD implementations return 21 for the worked pair.
3. Verify $\gcd(21,6) = 3$ by listing divisors of each number.
4. Confirm `are_coprime(9, 28)` is true and `are_coprime(13, 26)` is false.
5. Check that the step counts for Fibonacci pairs increase by exactly one each time.
6. Cross-check several results against `math.gcd`, which is the reference implementation.

## Common Errors

- Assigning `a = b; b = a % b` in two separate statements: the second line then uses the new `a`, producing a wrong result or a division by zero. Use tuple assignment.
- Forgetting `abs`: negative inputs can cause confusing remainders.
- Testing coprimality with `gcd == 1` after a buggy GCD routine: always cross-check with `math.gcd`.
- Using the recursive version with very large inputs: Python's recursion limit will raise `RecursionError`.
- Assuming the algorithm works on non-integers: it is defined only for integers.

## Troubleshooting

If the trace is empty, check that neither input is zero: $\gcd(0,0)$ is undefined and the loop returns 0. If the iterative and recursive results disagree, print the trace to find where the remainder sequence diverges. If a step count is zero, the second input was zero.

## Cleanup

Deactivate the environment and remove the directory when finished:

```bash
deactivate
cd ..
rm -rf euclidean-algorithm-lab
```

On Windows PowerShell use `Remove-Item -Recurse -Force euclidean-algorithm-lab`. No sensitive material was created.

## Knowledge Check

1. State the identity that makes the Euclidean algorithm work and justify it in one sentence.
2. Why must the algorithm terminate?
3. Compute $\gcd(252, 105)$ by hand, then check with the script.
4. Which pairs in the coprimality section are coprime, and why does that matter for inverses?
5. What are the worst-case inputs for the Euclidean algorithm?
6. Why should real code prefer `math.gcd` over a hand-written loop?

## References

- [Greatest Common Divisor](https://en.wikipedia.org/wiki/Greatest_common_divisor) — Wikipedia contributors, general reference. Accessed 2026-11-24.
- [Knuth, The Art of Computer Programming, Volume 1](https://www-cs-faculty.stanford.edu/~knuth/taocp.html) — Donald E. Knuth, Addison-Wesley, 3rd edition, 1997, section 1.1 on Euclid's algorithm. Accessed 2026-11-24.
- [Python Documentation: math.gcd](https://docs.python.org/3/library/math.html#math.gcd) — Python Software Foundation, current. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf) — NIST, 2023, uses coprimality in RSA and DSA parameter generation. Accessed 2026-11-24.
- [NIST Cryptographic Standards and Guidelines](https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines) — NIST, current. Accessed 2026-11-24.
