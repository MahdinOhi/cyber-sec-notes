---
title: "Modular Inverse Lab"
aliases:
  - Python Modular Inverse Lab
  - Multiplicative Inverse Modulo n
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

# Modular Inverse Lab

> [!info]+ Key idea
>
> A modular inverse of $a$ modulo $n$ is a number $a^{-1}$ such that $a \cdot a^{-1} \equiv 1 \pmod n$. It exists only when $a$ and $n$ are coprime, and it is computed with the extended Euclidean algorithm from the previous lab. This lab makes that operation concrete and connects it to RSA key generation in [[RSA-Key-Generation]].

> [!warning]+ Educational parameters only
>
> The toy values here are chosen for hand calculation. A real RSA private exponent is derived from hundred-digit primes using a maintained library, not the helper functions in this lab.

## Lab Title

Modular Inverse Lab — computing multiplicative inverses modulo $n$ with the extended Euclidean algorithm, with Fermat's little theorem as a cross-check.

## Objective

By the end of this lab you will be able to:

1. Define a modular inverse and state the condition for its existence.
2. Compute $a^{-1} \bmod n$ using Bezout coefficients.
3. Verify an inverse by multiplying and reducing modulo $n$.
4. Explain why inverses fail to exist when $\gcd(a,n) \neq 1$.
5. Use Fermat's little theorem as an alternative method for prime moduli.
6. Recognise Python's `pow(a, -1, n)` as the standard-library solution.

## Difficulty

Intermediate. You need the extended Euclidean algorithm from [[Extended-Euclidean-Algorithm-Lab]] and the congruence notation from [[Congruences]].

## Learning Outcomes

After completing this lab you can:

- Decide whether an inverse exists for a given pair.
- Derive an inverse from a Bezout identity step by step.
- Explain why an inverse is unique modulo $n$ when it exists.
- Compare the extended-Euclid and Fermat methods and state when each applies.
- Relate inverses to decryption exponents in a toy RSA system.

## Prerequisites

- [[Extended-Euclidean-Algorithm-Lab]] and [[Euclidean-Algorithm-Lab]].
- [[Multiplicative-Inverses]], [[Fermats-Little-Theorem]], and [[Eulers-Theorem]].
- Python 3.11+ (standard library only).

## Required Software

- Python 3.11+.
- Terminal and text editor. No third-party packages.

## Environment Setup

Use the same isolated environment pattern as the earlier mathematics labs:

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

A fresh directory with an active virtual environment. The main worked example uses $a = 17$ and $n = 3120$, the same values that appear in toy RSA descriptions, because $\phi(3121) = 3120$ for the prime 3121.

## Step-by-Step Procedure

1. Confirm the environment is active.
2. Create `modular_inverse_lab.py` with the implementation below.
3. Run the script and inspect the Bezout-based inverse.
4. Verify the product $17 \cdot 2753$ reduces to 1 modulo 3120.
5. Try pairs with GCD greater than 1 and observe the failure.
6. Compare the Fermat method for a prime modulus with the Euclid method.
7. Complete verification and cleanup.

## Commands and Code

```python
"""Modular inverse lab using only the Python standard library."""


def egcd(a: int, b: int) -> tuple[int, int, int]:
    """Return (g, x, y) with a*x + b*y == g == gcd(a, b)."""
    old_r, r = a, b
    old_s, s = 1, 0
    old_t, t = 0, 1
    while r != 0:
        q = old_r // r
        old_r, r = r, old_r - q * r
        old_s, s = s, old_s - q * s
        old_t, t = t, old_t - q * t
    return old_r, old_s, old_t


def inverse_by_egcd(a: int, n: int) -> int:
    """Return a^-1 mod n, raising ValueError when no inverse exists."""
    if n <= 0:
        raise ValueError("modulus must be positive")
    g, x, _ = egcd(a % n, n)
    if g != 1:
        raise ValueError(f"no inverse: gcd({a}, {n}) = {g}")
    return x % n


def inverse_by_fermat(a: int, p: int) -> int:
    """Return a^-1 mod p for prime p using a^(p-2) mod p."""
    return pow(a, p - 2, p)


def main() -> None:
    a, n = 17, 3120
    g, x, y = egcd(a, n)
    print(f"egcd({a}, {n}) -> g={g}, x={x}, y={y}")
    print(f"  identity: {a}*({x}) + {n}*({y}) = {a * x + n * y}")

    inv = inverse_by_egcd(a, n)
    print(f"\nInverse of {a} mod {n}: {inv}")
    print(f"  check: ({a} * {inv}) mod {n} = {(a * inv) % n}")
    print(f"  standard library pow: {pow(a, -1, n)}")

    print("\nPairs without an inverse:")
    for pair in [(6, 4), (21, 6), (10, 15)]:
        try:
            inverse_by_egcd(*pair)
        except ValueError as exc:
            print(f"  {pair}: {exc}")

    p = 17
    print(f"\nFermat method modulo prime {p}:")
    for value in range(2, 8):
        via_fermat = inverse_by_fermat(value, p)
        via_egcd = inverse_by_egcd(value, p)
        print(f"  {value}^-1 = {via_fermat}, egcd gives {via_egcd}, match={via_fermat == via_egcd}")


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `egcd` is the same routine built in [[Extended-Euclidean-Algorithm-Lab]], reused rather than rewritten.
- `inverse_by_egcd` reduces $a$ modulo $n$ first, then requires the GCD to be exactly 1. If it is not, no inverse exists and a clear error is raised.
- `return x % n` converts a possibly negative Bezout coefficient into the least non-negative residue, which is the conventional representation of an inverse.
- `inverse_by_fermat` uses $a^{p-2} \bmod p$, valid only when $p$ is prime. The three-argument `pow` keeps the computation fast.
- `pow(a, -1, n)` is Python 3.8+ built-in support for modular inverses and raises `ValueError` when none exists. It is the right choice in real code.
- The final loop cross-checks two independent methods, which is a good habit when testing cryptographic arithmetic.

Run it:

```bash
python modular_inverse_lab.py
```

## Expected Output

Illustrative output from Python 3.13 follows.

```text
egcd(17, 3120) -> g=1, x=-367, y=2
  identity: 17*(-367) + 3120*(2) = 1

Inverse of 17 mod 3120: 2753
  check: (17 * 2753) mod 3120 = 1
  standard library pow: 2753

Pairs without an inverse:
  (6, 4): no inverse: gcd(6, 4) = 2
  (21, 6): no inverse: gcd(21, 6) = 3
  (10, 15): no inverse: gcd(10, 15) = 5

Fermat method modulo prime 17:
  2^-1 = 9, egcd gives 9, match=True
  3^-1 = 6, egcd gives 6, match=True
  4^-1 = 13, egcd gives 13, match=True
  5^-1 = 7, egcd gives 7, match=True
  6^-1 = 3, egcd gives 3, match=True
  7^-1 = 5, egcd gives 5, match=True
```

The identity $17(-367) + 3120(2) = -6239 + 6240 = 1$ is the Bezout relation that yields the inverse.

## Technical Explanation

Division in modular arithmetic is defined through inverses. To solve $ax \equiv b \pmod n$ when $\gcd(a,n)=1$, multiply both sides by $a^{-1}$ to get $x \equiv a^{-1}b \pmod n$. This is the modular equivalent of dividing by $a$.

When $\gcd(a,n) = g > 1$, the equation $ax \equiv 1 \pmod n$ has no solution because the left side is always divisible by $g$ while the right side is not. More generally, $ax \equiv b \pmod n$ is solvable only when $g \mid b$.

Uniqueness follows from cancellation: if $ax \equiv 1$ and $ay \equiv 1$, then $a(x-y) \equiv 0$, and because $a$ is invertible modulo $n$, $x \equiv y \pmod n$. So there is exactly one inverse in the set $\{0,\ldots,n-1\}$.

For a prime modulus $p$, Fermat's little theorem gives $a^{p-1} \equiv 1$, hence $a \cdot a^{p-2} \equiv 1$, so $a^{p-2}$ is the inverse. This method is elegant but strictly weaker than the extended Euclidean algorithm because it requires a prime modulus and exponentiation with a large exponent.

## Mathematical Explanation

Let $n$ be a positive integer and $a$ an integer with $\gcd(a,n)=1$.

Define the modular inverse $a^{-1}$ as the unique residue $x$ with $0 \le x < n$ satisfying:

$$a \cdot x \equiv 1 \pmod n$$

From Bezout's identity, there exist integers $x$ and $y$ with:

$$a x + n y = 1$$

Reducing both sides modulo $n$ eliminates the $ny$ term because $n \equiv 0 \pmod n$:

$$a x \equiv 1 \pmod n$$

Therefore $x \bmod n$ is the inverse.

Worked example for $a = 17$, $n = 3120$:

1. Extended Euclid gives $17(-367) + 3120(2) = 1$.
2. Reduce $-367$ modulo 3120: $-367 + 3120 = 2753$.
3. Verify: $17 \cdot 2753 = 46801$, and $46801 = 15 \cdot 3120 + 1$, so $17 \cdot 2753 \equiv 1 \pmod{3120}$.

This is exactly the value used to build a toy RSA key pair: if $p = 61$ and $q = 53$, then $n = 3233$ and $\phi(n) = 3120$, and choosing $e = 17$ gives $d = 2753$. The full example is in [[Educational-RSA]].

Fermat check for $p = 17$ and $a = 3$: $3^{15} \bmod 17 = 1$, so $3^{-1} \equiv 3^{15} \equiv 6 \pmod{17}$, and $3 \cdot 6 = 18 \equiv 1 \pmod{17}$, matching the program.

Euler's theorem generalises this to composite moduli: $a^{\phi(n)} \equiv 1 \pmod n$ when $\gcd(a,n)=1$, so $a^{\phi(n)-1}$ is an inverse. This underlies the correctness proof of RSA in [[Eulers-Theorem]].

## Security Analysis

Modular inverses are computed on secret values in RSA key generation: $\phi(n)$ is secret and $d$ is secret. A naive extended Euclidean implementation branches on secret-dependent quotients, creating a timing side channel. Production libraries use constant-time techniques or generate keys in a way that avoids leaking these values, discussed in [[Side-Channel-Attacks]] and [[RSA-Implementation-Mistakes]].

The toy example uses public, tiny numbers, so timing is irrelevant here. Its purpose is to show the algebraic relationship between $e$, $\phi(n)$, and $d$.

Another practical concern is error handling: returning a wrong inverse silently can cause decryption failures or, worse, subtle authentication bypasses. Always raise an error when the GCD is not 1, as `inverse_by_egcd` does.

## Verification

1. Confirm `inverse_by_egcd(17, 3120)` returns 2753.
2. Multiply $17 \times 2753 = 46801$ and confirm `46801 % 3120 == 1`.
3. Confirm `pow(17, -1, 3120)` also returns 2753.
4. Verify that all three non-coprime pairs raise `ValueError`.
5. Check that every Fermat result matches the Euclid result in the final table.
6. Test `inverse_by_egcd(5, 7)` and confirm the answer is 3, since $5 \cdot 3 = 15 \equiv 1 \pmod 7$.
7. Confirm inverses are unique by searching all residues $0$ to $n-1$ for a second solution.

## Common Errors

- Forgetting to reduce a negative Bezout coefficient into the range $0$ to $n-1$.
- Attempting an inverse when $\gcd(a,n) \neq 1$: the algorithm will return a coefficient that does not satisfy the congruence.
- Using the Fermat method with a composite modulus: the result is wrong and the error is silent.
- Confusing the inverse of $a$ modulo $n$ with the reciprocal $1/a$ in ordinary arithmetic.
- Using `pow(a, p - 2, p)` with a large secret exponent without constant-time protection in real systems.

## Troubleshooting

If the identity check prints a value other than 1, re-run `egcd` and print all three return values. If a negative inverse appears, confirm the `% n` reduction is present. If a Fermat result disagrees with Euclid, confirm the modulus is genuinely prime; 341 and 561 are classic pseudoprimes that fool naive tests.

## Cleanup

```bash
deactivate
cd ..
rm -rf modular-inverse-lab
```

On Windows PowerShell use `Remove-Item -Recurse -Force modular-inverse-lab`. No key material was created in this lab.

## Knowledge Check

1. State the condition under which $a^{-1} \bmod n$ exists.
2. Derive the inverse of 17 modulo 3120 from its Bezout identity.
3. Why does the Fermat method require a prime modulus?
4. Show that 6 has no inverse modulo 4.
5. Why is an inverse unique modulo $n$?
6. Where does the inverse appear in the toy RSA key generation of [[Educational-RSA]]?

## References

- [Multiplicative Inverse](https://en.wikipedia.org/wiki/Modular_multiplicative_inverse) — Wikipedia contributors, general reference. Accessed 2026-11-24.
- [Python Documentation: pow](https://docs.python.org/3/library/functions.html#pow) — Python Software Foundation, documents `pow(a, -1, mod)`. Accessed 2026-11-24.
- [Fermat's Little Theorem](https://en.wikipedia.org/wiki/Fermat%27s_little_theorem) — Wikipedia contributors, general reference. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf) — NIST, 2023, RSA parameter requirements. Accessed 2026-11-24.
- [NIST Cryptographic Standards and Guidelines](https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines) — NIST, current. Accessed 2026-11-24.
