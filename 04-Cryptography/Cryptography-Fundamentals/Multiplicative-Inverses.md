---
title: Multiplicative Inverses
aliases:
  - Modular Inverse
  - Inverse Element
tags:
  - cryptography
  - mathematics
  - number-theory
type: math
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Multiplicative Inverses

> [!info]+ Key idea
>
> The multiplicative inverse of $a$ modulo $n$ is the number $a^{-1}$ satisfying $a \cdot a^{-1} \equiv 1 \pmod{n}$. It exists exactly when $a$ and $n$ are coprime, and finding it with the extended Euclidean algorithm is the step that turns RSA public exponent selection into a working private key.

## 1. Definition in ordinary and modular arithmetic

In ordinary arithmetic over the real or rational numbers, the multiplicative inverse of a nonzero number $a$ is $1/a$, because $a \cdot (1/a) = 1$. The number zero has no inverse because no value multiplied by zero gives 1. This familiar case is so simple that it hides the complications that appear in modular arithmetic.

In $\mathbb{Z}_{n}$, the multiplicative inverse of a residue $a$ is a residue $a^{-1}$ such that

\[ a \cdot a^{-1} \equiv 1 \pmod{n} \]

where $a$ is an integer residue modulo $n$, $a^{-1}$ is the inverse residue, $n$ is a positive modulus, and the congruence means that the product leaves remainder 1 when divided by $n$. If such a residue exists, it is unique modulo $n$: if $ax \equiv 1 \pmod{n}$ and $ay \equiv 1 \pmod{n}$, then $a(x-y) \equiv 0 \pmod{n}$, and since $a$ is invertible we may multiply by $a^{-1}$ to get $x \equiv y \pmod{n}$.

The inverse is a property of the residue class, not of a particular representative. For example, the inverse of 3 modulo 11 is 4 because $3 \cdot 4 = 12$ and $12 \bmod 11 = 1$. The inverse of 14 modulo 11 is also 4, because $14 \equiv 3 \pmod{11}$.

## 2. Existence condition

Let $a$ and $n$ be integers with $n > 0$. The inverse $a^{-1} \bmod n$ exists if and only if

\[ \gcd(a, n) = 1 \]

where $\gcd$ denotes the greatest common divisor. This follows directly from Bezout's identity, developed in [[Extended-Euclidean-Algorithm]]: there exist integers $x$ and $y$ with $ax + ny = \gcd(a,n)$. Reducing modulo $n$ gives $ax \equiv \gcd(a,n) \pmod{n}$. The right side equals 1 exactly when the gcd is 1, and then $x$ is the inverse. Conversely, if $ax \equiv 1 \pmod{n}$, then $ax - 1$ is a multiple of $n$, so $ax - ny = 1$ for some integer $y$, which forces $\gcd(a,n)$ to divide 1 and therefore to equal 1.

When $n = p$ is prime, every nonzero residue is coprime to $p$, so all $p-1$ nonzero elements of $\mathbb{Z}_{p}$ have inverses. This is one of the reasons prime moduli are preferred. When $n$ is composite, only the elements of a subset are invertible; those elements form a group under multiplication called the unit group of $\mathbb{Z}_{n}$, whose size is $\phi(n)$, the subject of [[Eulers-Totient-Function]].

The decision procedure is summarised below.

```mermaid
flowchart TD
    A["Given residue a and modulus n"] --> B["Compute gcd of a and n"]
    B --> C{"Does the gcd equal one"}
    C -->|yes| D["Use extended Euclid to find the inverse"]
    C -->|no| E["No inverse exists, division is impossible"]
    D --> F["Verify that a times the inverse modulo n is one"]
```

The verification step is essential in code because it catches both arithmetic mistakes and parameter errors. A library that silently returns an incorrect inverse can produce a private key that fails to decrypt.

## 3. Worked examples

Example one: find $7^{-1} \bmod 26$. Applying the Euclidean algorithm gives $26 = 3 \cdot 7 + 5$, $7 = 1 \cdot 5 + 2$, and $5 = 2 \cdot 2 + 1$. Working backward, $1 = 5 - 2 \cdot 2 = 5 - 2(7-5) = 3 \cdot 5 - 2 \cdot 7 = 3(26 - 3 \cdot 7) - 2 \cdot 7 = 3 \cdot 26 - 11 \cdot 7$. Reducing gives $-11 \cdot 7 \equiv 1 \pmod{26}$, so $7^{-1} \equiv -11 \equiv 15 \pmod{26}$. Check: $7 \cdot 15 = 105 = 4 \cdot 26 + 1$.

Example two: find $17^{-1} \bmod 3120$, the RSA toy case. The chain $3120 = 183 \cdot 17 + 9$, $17 = 1 \cdot 9 + 8$, $9 = 1 \cdot 8 + 1$ gives $1 = 2 \cdot 3120 - 367 \cdot 17$. Therefore $17^{-1} \equiv -367 \equiv 2753 \pmod{3120}$. Check: $17 \cdot 2753 = 46801 = 15 \cdot 3120 + 1$.

Example three: show that 2 has no inverse modulo 4. We have $\gcd(2,4) = 2$, not 1, so no inverse exists. Direct inspection of multiples $2 \cdot 0 = 0$, $2 \cdot 1 = 2$, $2 \cdot 2 = 0$, $2 \cdot 3 = 2$ modulo 4 shows the product is never 1. The element 2 is a zero divisor because $2 \cdot 2 \equiv 0 \pmod{4}$ with both factors nonzero.

Example four: find the inverse of 3 modulo 7 by brute force, valid only for tiny moduli. Multiplying 3 by each residue gives 0, 3, 6, 2, 5, 1 for multipliers 0 through 5, so $3^{-1} \equiv 5 \pmod{7}$. Brute force costs $O(n)$ and is completely impractical for cryptographic moduli; it is shown only to make the definition concrete.

Example five using exponentiation: [[Eulers-Theorem]] states that if $\gcd(a,n)=1$ then $a^{\phi(n)} \equiv 1 \pmod{n}$, so $a^{-1} \equiv a^{\phi(n)-1} \pmod{n}$. For $a = 3$ and $n = 7$, $\phi(7) = 6$, so $3^{-1} \equiv 3^{5} = 243 \equiv 5 \pmod{7}$, matching the brute-force answer. This method needs knowledge of $\phi(n)$, which is exactly what an RSA private key holder knows and an attacker does not.

## 4. Inverses in finite fields

In a finite field every nonzero element has an inverse, by definition. This makes inversion a primitive operation in AES and elliptic curve implementations.

In the prime field $\mathbb{F}_{p}$, inversion is the same modular inverse discussed above. Elliptic curve point operations over a prime field require inversions to compute slopes: for points $P = (x_1, y_1)$ and $Q = (x_2, y_2)$, the slope of the line through them involves $(x_2 - x_1)^{-1} \bmod p$. Because inversion is much slower than multiplication, implementations use projective coordinates that defer inversions until the end of a scalar multiplication; see [[Finite-Fields]].

In the binary field $\mathbb{F}_{2^{8}}$ used by AES, the elements are bytes interpreted as polynomials over $\{0,1\}$ and the inverse is taken modulo the irreducible polynomial $x^{8} + x^{4} + x^{3} + x + 1$. The inverse of the byte $0\text{x}53$ is $0\text{x}\text{CA}$, and the AES S-box applies an affine transformation to that inverse. The standard gives the full 256-entry table, which implementations use to avoid the cost of computing a polynomial inversion for every byte; see [[Polynomials-over-Finite-Fields]] and FIPS 197. All byte values here are educational references to the published AES table and are not key material.

Ordinary arithmetic versus modular arithmetic is again visible. Over the integers, the inverse of 3 is the fraction $1/3$, which is not an integer. Modulo 7 the inverse of 3 is the integer 5, because the finite set wraps around and $3 \cdot 5 = 15$ lands on 1. Fractions never appear in modular arithmetic; the inverse is always another element of the same finite set.

## 5. Python implementation

The script computes inverses by extended Euclid and by Euler's theorem, then verifies each result. Python's `pow(a, -1, n)` provides a built-in cross-check from version 3.8.

```python
# Educational modular inverse helpers

from math import gcd

def extended_gcd(a: int, b: int) -> tuple[int, int, int]:
    """Return g, x, y with a*x + b*y = g."""
    old_r, r = a, b
    old_s, s = 1, 0
    old_t, t = 0, 1
    while r != 0:
        q = old_r // r
        old_r, r = r, old_r - q * r
        old_s, s = s, old_s - q * s
        old_t, t = t, old_t - q * t
    return abs(old_r), old_s, old_t

def inverse_by_euclid(a: int, n: int) -> int:
    """Return a inverse modulo n using extended Euclid."""
    if n <= 0:
        raise ValueError("The modulus must be positive")
    g, x, _ = extended_gcd(a % n, n)
    if g != 1:
        raise ValueError("No inverse exists because the gcd is not one")
    return x % n

def inverse_by_euler(a: int, n: int, phi_n: int) -> int:
    """Return a inverse modulo n using Euler's theorem and a known phi."""
    if gcd(a, n) != 1:
        raise ValueError("Euler inversion requires coprime inputs")
    return pow(a, phi_n - 1, n)

for a, n, expected in [(7, 26, 15), (17, 3120, 2753), (3, 7, 5)]:
    value = inverse_by_euclid(a, n)
    print(a, n, value, (a * value) % n == 1, value == expected)

print(inverse_by_euler(3, 7, 6))         # 5
print(pow(17, -1, 3120))                 # 2753, built-in cross-check
try:
    inverse_by_euclid(2, 4)
except ValueError as error:
    print("Rejected as expected:", error)
```

The loop prints four values per case: the residue, the modulus, the computed inverse, and a boolean confirming that the product reduces to 1, followed by a comparison with the expected value. Dependencies are Python 3.11 standard library only and no installation is required. All expected values come from the worked examples above. The built-in `pow(a, -1, n)` raises `ValueError` when no inverse exists, matching the explicit check. No timing or side-channel testing was performed; the educational helpers are not constant-time and must not be used with secret-dependent inputs.

## 6. Cryptographic algorithms that use multiplicative inverses

- RSA uses $d = e^{-1} \bmod \phi(n)$, and the CRT form uses inverses of each prime modulo the other; see RFC 8017.
- ECDSA signing computes $s = k^{-1}(z + rd) \bmod q$ where $k$ is an ephemeral nonce, $z$ is a hash-derived integer, $r$ and $d$ are signature and key components, and $q$ is the group order. Reusing $k$ with the same key allows an attacker to solve for $d$, which is why nonce generation must use a secure random source.
- DSA uses the same inversion structure with a different equation.
- EdDSA in RFC 8032 computes a scalar inverse during verification, using the group order as modulus.
- Elliptic curve point addition in affine coordinates inverts the difference of two x-coordinates modulo the field prime.
- AES byte inversion is the nonlinear core of the S-box, implemented either with the published table or with polynomial arithmetic.
- Affine ciphers use inverses to decrypt, and the Hill cipher inverts a matrix modulo 26, which requires the determinant to be coprime to 26.

## 7. Common mathematical mistakes

- Assuming every nonzero element is invertible. In $\mathbb{Z}_{n}$ with composite $n$ this is false; only the $\phi(n)$ units are invertible.
- Confusing the additive inverse with the multiplicative inverse. The additive inverse of 3 modulo 7 is 4 because $3+4 \equiv 0$, while the multiplicative inverse is 5 because $3 \cdot 5 \equiv 1$.
- Reporting $1/a$ as a fraction in a modular answer. There are no fractions in $\mathbb{Z}_{n}$; the inverse is an integer in the range $0$ through $n-1$.
- Forgetting to reduce a negative Bezout coefficient. Leaving the answer as -367 modulo 3120 is mathematically correct but operationally easy to mishandle.
- Trying to invert an element modulo a modulus whose factorisation is unknown when using Euler's method. Extended Euclid works without knowing the factorisation, which is why it is the general tool.
- Using an inverse when $\gcd(a,n) > 1$ and hoping the congruence still has a solution. The linear congruence $ax \equiv 1 \pmod{n}$ has no solution in that case.
- Treating the inverse of a byte in $\mathbb{F}_{2^{8}}$ as a modular integer inverse modulo 256. The operations and reduction polynomial are different; see [[Finite-Fields]].

## 8. Counting inverses and the unit group

The number of invertible residues modulo $n$ is exactly $\phi(n)$, Euler's totient; see [[Eulers-Totient-Function]]. This is not merely a count: the invertible residues form a group under multiplication, and every statement about inverses is a statement about that group.

Worked example: list the units of $\mathbb{Z}_{12}$ by testing the gcd condition against each residue.

| Residue $a$ | $\gcd(a,12)$ | Invertible? | Inverse if it exists |
|---|---|---|---|
| 1 | 1 | yes | 1 |
| 2 | 2 | no | none |
| 3 | 3 | no | none |
| 4 | 4 | no | none |
| 5 | 1 | yes | 5 |
| 6 | 6 | no | none |
| 7 | 1 | yes | 7 |
| 8 | 4 | no | none |
| 9 | 3 | no | none |
| 10 | 2 | no | none |
| 11 | 1 | yes | 11 |

The units are 1, 5, 7, and 11, so there are four of them and $\phi(12) = 4$. Each of these is its own inverse because $5^{2} = 25 \equiv 1 \pmod{12}$ and similarly for 7 and 11. This is a useful warning that a group need not be cyclic merely because its elements have small order; $\mathbb{Z}_{12}^{*}$ is isomorphic to the product of two groups of order 2.

For a prime modulus $p$, the situation is cleaner: the units are all nonzero residues and form a cyclic group of order $p-1$. A generator $g$ of that group has the property that the powers $g^{1}, g^{2}, \ldots, g^{p-1}$ run through every nonzero residue exactly once, so every nonzero element can be written as $g^{k}$ for some exponent $k$. The inverse of $g^{k}$ is then $g^{p-1-k}$, which is an alternative way to see why inversion is always possible in a prime field.

Inverses also appear in matrix settings. An $n \times n$ matrix over a field has a multiplicative inverse exactly when its determinant is nonzero, which is the matrix analogue of the gcd condition. The Hill cipher encrypts blocks by multiplying a vector by an invertible matrix modulo 26, and decryption requires the matrix inverse; the determinant must be coprime to 26 for that inverse to exist. This is a classical illustration, not a modern recommendation, but it shows how the same idea recurs across algebraic settings.

One final practical note: an inverse computation should always be followed by a verification that multiplying the result by the original value gives 1 modulo the stated modulus. This inexpensive check catches wrong gcd handling, an unreduced negative coefficient, and a modulus that was accidentally passed as the wrong argument. Cryptographic libraries often do this internally, and educational code should do it explicitly because debugging an incorrect private exponent is otherwise difficult.

## 9. Where to go next

[[Congruences]] formalises the equivalence relation used throughout, [[Eulers-Totient-Function]] counts how many invertible elements a modulus has, and [[Eulers-Theorem]] provides the exponentiation route to inversion. [[Groups]] places inverses in their proper abstract setting, where an inverse is one of the defining axioms.

## References

- [Handbook of Applied Cryptography, Chapter 2](https://cacr.uwaterloo.ca/hac/) — Menezes, A. J., van Oorschot, P. C., and Vanstone, S. A., CRC Press, 1996. Accessed 2026-11-24.
- [A Computational Introduction to Number Theory and Algebra, Chapter 1](https://shoup.net/ntb/) — Shoup, V., Cambridge University Press, 2nd edition, 2008. Accessed 2026-11-24.
- [NIST FIPS 197: Advanced Encryption Standard, Section 5.2](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — NIST, 2001. Accessed 2026-11-24.
- [RFC 8017: PKCS #1, RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [RFC 8032: Edwards-Curve Digital Signature Algorithm](https://www.rfc-editor.org/rfc/rfc8032) — IETF, 2017. Accessed 2026-11-24.
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF, 2016. Accessed 2026-11-24.
- [Python 3 documentation: Built-in Functions, pow](https://docs.python.org/3/library/functions.html) — Python Software Foundation, current. Accessed 2026-11-24.
