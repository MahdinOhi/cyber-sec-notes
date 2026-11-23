---
title: "Extended Euclidean Algorithm Lab"
aliases:
  - Python Extended Euclidean Algorithm Lab
  - Bezout Coefficients in Python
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

# Extended Euclidean Algorithm Lab

> [!info]+ Key idea
>
> The extended Euclidean algorithm does more than find the greatest common divisor: it also produces the two Bezout coefficients $x$ and $y$ with $ax + by = \gcd(a,b)$. Those coefficients are exactly what is needed to compute a modular inverse, the operation that makes [[RSA-Key-Generation]] possible.

> [!warning]+ Educational parameters only
>
> The values used here are small so every coefficient can be checked by substitution. They are not secure key material.

## Lab Title

Extended Euclidean Algorithm Lab — computing Bezout coefficients in Python and using them to express a GCD as a linear combination.

## Objective

By the end of this lab you will be able to:

1. State Bezout's identity and explain what the extended Euclidean algorithm returns.
2. Implement the extended algorithm iteratively and keep track of both coefficient sequences.
3. Verify the identity $ax + by = \gcd(a,b)$ by direct substitution.
4. Explain how the coefficients yield a modular inverse when the GCD is 1.
5. Trace the coefficient updates step by step.
6. Connect the result to [[Extended-Euclidean-Algorithm]] and [[Multiplicative-Inverses]].

## Difficulty

Intermediate. You need the ordinary Euclidean algorithm from [[Euclidean-Algorithm-Lab]] and comfort with linear equations.

## Learning Outcomes

After completing this lab you can:

- Compute $x$ and $y$ satisfying $ax + by = \gcd(a,b)$ for any integer pair.
- Explain the recurrence that updates the coefficients at each division step.
- Verify a claimed Bezout representation by expanding and simplifying.
- Describe why the algorithm fails to give an inverse when $\gcd(a,n) \neq 1$.
- Identify the coefficients as the private exponent in a toy RSA example.

## Prerequisites

- The Euclidean algorithm from [[Euclidean-Algorithm-Lab]].
- [[Modular-Arithmetic]] and [[Greatest-Common-Divisor]].
- Python 3.11+ with the standard library.

## Required Software

- Python 3.11+ (standard library only).
- A terminal and text editor.

## Environment Setup

Reuse the virtual-environment pattern from earlier labs:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

No additional packages are required.

## Initial State

A fresh directory with an active virtual environment. The worked example again uses $a = 1071$, $b = 462$, whose GCD is 21, so you can compare directly with the previous lab.

## Step-by-Step Procedure

1. Confirm the environment is active.
2. Create `extended_euclidean_lab.py` with the implementation below.
3. Run it and inspect the coefficient trace.
4. Substitute the returned $x$ and $y$ into $ax + by$ and confirm the result is 21.
5. Run the coprime example and identify which coefficient is the modular inverse.
6. Explain in your own words why the algorithm stops.
7. Complete verification and cleanup.

## Commands and Code

```python
"""Extended Euclidean algorithm lab using only the Python standard library."""


def egcd(a: int, b: int) -> tuple[int, int, int]:
    """Return (g, x, y) with a*x + b*y == g == gcd(a, b)."""
    old_r, r = abs(a), abs(b)
    old_s, s = 1, 0   # coefficient of a
    old_t, t = 0, 1   # coefficient of b
    while r != 0:
        q = old_r // r
        old_r, r = r, old_r - q * r
        old_s, s = s, old_s - q * s
        old_t, t = t, old_t - q * t
    if a < 0:
        old_s = -old_s
    if b < 0:
        old_t = -old_t
    return old_r, old_s, old_t


def egcd_trace(a: int, b: int) -> list[tuple[int, int, int, int, int]]:
    """Record (quotient, remainder, coeff of a, coeff of b, new remainder)."""
    rows: list[tuple[int, int, int, int, int]] = []
    old_r, r = abs(a), abs(b)
    old_s, s = 1, 0
    old_t, t = 0, 1
    while r != 0:
        q = old_r // r
        rows.append((q, old_r, old_s, old_t, r))
        old_r, r = r, old_r - q * r
        old_s, s = s, old_s - q * s
        old_t, t = t, old_t - q * t
    return rows


def verify_bezout(a: int, b: int) -> None:
    """Print the algorithm result and check the identity by substitution."""
    g, x, y = egcd(a, b)
    print(f"egcd({a}, {b}) -> g={g}, x={x}, y={y}")
    print(f"  check: {a}*({x}) + {b}*({y}) = {a * x + b * y}")
    print(f"  identity holds: {a * x + b * y == g}")


def main() -> None:
    print("Extended Euclidean trace for 1071 and 462")
    print("  q   old_r   s (of a)   t (of b)   new r")
    for q, old_r, s, t, r in egcd_trace(1071, 462):
        print(f"  {q:>2}  {old_r:>6}  {s:>9}  {t:>9}  {r:>6}")

    print()
    verify_bezout(1071, 462)
    print()
    verify_bezout(240, 46)

    # When gcd is 1, x is the inverse of a modulo b.
    a, n = 17, 3120
    g, x, _ = egcd(a, n)
    inverse = x % n
    print(f"\nModular inverse preview: inverse of {a} mod {n} is {inverse}")
    print(f"  check: ({a} * {inverse}) mod {n} = {(a * inverse) % n}")
    print(f"  gcd is 1: {g == 1}")


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `old_r, r = abs(a), abs(b)` starts the remainder pair; `old_s, s` and `old_t, t` track how the current remainders are written as combinations of the original $a$ and $b$.
- The update uses the same quotient $q = \lfloor \text{old\_r}/r \rfloor$ as the ordinary algorithm, then applies it to all three pairs: remainder, coefficient of $a$, and coefficient of $b$.
- The reason the coefficient recurrences work is that if $\text{old\_r} = \text{old\_s}\,a + \text{old\_t}\,b$ and $r = s\,a + t\,b$, then $\text{old\_r} - q r = (\text{old\_s} - q s)a + (\text{old\_t} - q t)b$.
- The sign fixes after the loop restore correctness for negative inputs; without them the identity would hold for $|a|$ and $|b|$ instead.
- `verify_bezout` prints the direct substitution so you never have to trust the algorithm blind.
- The final block previews the modular inverse: when $\gcd(a,n)=1$, the coefficient $x$ satisfies $ax \equiv 1 \pmod n$ after reduction, which is the subject of [[Modular-Inverse-Lab]].

Run it:

```bash
python extended_euclidean_lab.py
```

## Expected Output

Illustrative output from Python 3.13 follows.

```text
Extended Euclidean trace for 1071 and 462
  q   old_r   s (of a)   t (of b)   new r
   2     1071          1          0      147
   3      462          0          1       21
   7      147          1         -2        0

Extended algorithm results:
egcd(1071, 462) -> g=21, x=-3, y=7
  check: 1071*(-3) + 462*(7) = 21
  identity holds: True

egcd(240, 46) -> g=2, x=-9, y=47
  check: 240*(-9) + 46*(47) = 2
  identity holds: True

Modular inverse preview: inverse of 17 mod 3120 is 2753
  check: (17 * 2753) mod 3120 = 1
  gcd is 1: True
```

The pair $x = -3$, $y = 7$ gives $1071(-3) + 462(7) = -3213 + 3234 = 21$, exactly the GCD found in [[Euclidean-Algorithm-Lab]].

## Technical Explanation

The ordinary Euclidean algorithm records only remainders. The extended version also records, at every step, how each remainder can be written as a linear combination of the original inputs. This adds a constant number of integer operations per division, so the running time is still logarithmic in the input size.

Bezout's identity guarantees that such coefficients exist: for any integers $a$ and $b$, there are integers $x$ and $y$ with $ax + by = \gcd(a,b)$. The extended algorithm is a constructive proof of that statement.

The coefficients are not unique. If $(x,y)$ is one solution, then $(x + kb/g,\; y - ka/g)$ is another for any integer $k$, where $g = \gcd(a,b)$. Reducing $x$ modulo $n$ selects the smallest non-negative representative, which is what the modular inverse routine needs.

## Mathematical Explanation

Let $a$ and $b$ be integers with $g = \gcd(a,b)$.

Define the variables:

- $r_i$ is the remainder at step $i$, with $r_0 = a$ and $r_1 = b$.
- $q_i = \lfloor r_{i-1}/r_i \rfloor$ is the quotient at step $i$.
- $s_i$ and $t_i$ satisfy $r_i = s_i a + t_i b$.

Initialize $s_0 = 1, t_0 = 0$ and $s_1 = 0, t_1 = 1$, because $a = 1\cdot a + 0\cdot b$ and $b = 0\cdot a + 1\cdot b$.

The recurrence for all three quantities is the same:

$$r_{i+1} = r_{i-1} - q_i r_i$$
$$s_{i+1} = s_{i-1} - q_i s_i$$
$$t_{i+1} = t_{i-1} - q_i t_i$$

When $r_{k+1} = 0$, the last non-zero remainder is $g = r_k$, and its coefficients satisfy:

$$a s_k + b t_k = g$$

This is Bezout's identity in constructed form.

Worked example for $a = 1071$, $b = 462$:

1. $q_1 = 2$: $r_2 = 1071 - 2(462) = 147$, $s_2 = 1 - 2(0) = 1$, $t_2 = 0 - 2(1) = -2$. So $147 = 1\cdot1071 - 2\cdot462$.
2. $q_2 = 3$: $r_3 = 462 - 3(147) = 21$, $s_3 = 0 - 3(1) = -3$, $t_3 = 1 - 3(-2) = 7$. So $21 = -3\cdot1071 + 7\cdot462$.
3. $q_3 = 7$: $r_4 = 147 - 7(21) = 0$, so stop. The last non-zero remainder is 21 with coefficients $(-3, 7)$.

The program returns exactly $(-3, 7)$, confirming the hand calculation. Coefficients are not unique: every pair of the form $(-3 + 22k,\; 7 - 51k)$ for integer $k$ also satisfies the identity, because $22 = b/g$ and $51 = a/g$. For $k = 1$ this gives $(19, -44)$, and indeed $1071(19) + 462(-44) = 20349 - 20328 = 21$. The algorithm returns one representative, and reducing it modulo $n$ selects the canonical residue needed for an inverse.

For the coprime case $a = 17$, $n = 3120$, the identity becomes $17x + 3120y = 1$. Reducing modulo 3120 gives $17x \equiv 1 \pmod{3120}$, so $x \bmod 3120 = 2753$ is the inverse, verified by $(17 \cdot 2753) \bmod 3120 = 1$.

## Security Analysis

Bezout coefficients are normally computed from public values. In RSA, $e$ is public and $\phi(n)$ is secret, so the private exponent $d$ is a secret derived from secret inputs. Running the extended algorithm on such data with ordinary Python integers can leak through timing because the sequence of quotients depends on the operands. Real RSA implementations use constant-time arithmetic or blind the computation, as discussed in [[Side-Channel-Attacks]].

The educational preview uses public toy numbers and therefore has no such concern. It demonstrates structure, not production practice. Always use a maintained library such as `cryptography` for real key generation, as shown in [[RSA-with-Maintained-Library]].

## Verification

1. Confirm the trace rows show quotients 2, 3, and 7 with final remainder 0.
2. Substitute every reported $(x,y)$ pair into $ax+by$ and confirm it equals the printed GCD.
3. Verify $17 \cdot 2753 \bmod 3120 = 1$ with a separate calculator.
4. Run `egcd(6, 4)` and confirm the GCD is 2, showing that no inverse of 6 modulo 4 exists.
5. Try negative inputs such as `egcd(-1071, 462)` and confirm the identity still holds.
6. Compare the GCD component of `egcd` with `math.gcd` for ten random positive pairs.

## Common Errors

- Using `//` where the quotient should round toward zero: floors are correct here for non-negative inputs.
- Losing the simultaneous assignment: the coefficient updates must all use the old $s$ and $t$ values.
- Forgetting to reduce a negative coefficient modulo $n$ when extracting an inverse.
- Assuming coefficients are unique: they form an infinite family, so a different but valid pair is not a bug.
- Attempting an inverse when the GCD is not 1: the result will not satisfy $ax \equiv 1 \pmod n$.

## Troubleshooting

If the identity check fails, print the trace and recompute the last non-zero remainder's coefficients by hand. If coefficients grow unexpectedly large, remember that intermediate Bezout values can exceed both inputs; this is normal. If a negative input produces a sign error, confirm the `if a < 0` and `if b < 0` fixes are present.

## Cleanup

```bash
deactivate
cd ..
rm -rf extended-euclidean-algorithm-lab
```

On Windows PowerShell use `Remove-Item -Recurse -Force extended-euclidean-algorithm-lab`. No secrets were generated.

## Knowledge Check

1. State Bezout's identity in your own words.
2. Why do the coefficient recurrences have the same form as the remainder recurrence?
3. Verify $240(-9) + 46(47) = 2$ by hand.
4. How does the extended algorithm produce a modular inverse?
5. What goes wrong when $\gcd(a,n) > 1$?
6. Why is the extended algorithm still logarithmic in runtime?

## References

- [Extended Euclidean Algorithm](https://en.wikipedia.org/wiki/Extended_Euclidean_algorithm) — Wikipedia contributors, general reference. Accessed 2026-11-24.
- [Bézout's Identity](https://en.wikipedia.org/wiki/B%C3%A9zout%27s_identity) — Wikipedia contributors, general reference. Accessed 2026-11-24.
- [Python Documentation: math.gcd](https://docs.python.org/3/library/math.html#math.gcd) — Python Software Foundation, current. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf) — NIST, 2023, parameter generation context. Accessed 2026-11-24.
- [NIST Cryptographic Standards and Guidelines](https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines) — NIST, current. Accessed 2026-11-24.
