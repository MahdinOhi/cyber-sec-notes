---
title: Greatest Common Divisor
aliases:
  - GCD
  - Highest Common Factor
tags:
  - cryptography
  - mathematics
  - number-theory
type: math
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Greatest Common Divisor

> [!info]+ Key idea
>
> The greatest common divisor of two integers is the largest positive integer that divides both of them. In cryptography it is the gatekeeper of invertibility: a residue $a$ has a multiplicative inverse modulo $n$ exactly when $\gcd(a, n) = 1$, so the Euclidean algorithm that computes the gcd also decides which RSA exponents are valid.

## 1. Definition and terminology

For two integers $a$ and $b$ that are not both zero, the greatest common divisor, written $\gcd(a, b)$, is the largest positive integer $d$ such that $d \mid a$ and $d \mid b$, where the vertical bar means "divides". For example, the positive divisors of 12 are 1, 2, 3, 4, 6, and 12, while the positive divisors of 18 are 1, 2, 3, 6, 9, and 18. The common divisors are 1, 2, 3, and 6, so $\gcd(12, 18) = 6$.

When $\gcd(a, b) = 1$ the two integers are called coprime or relatively prime. This condition is far more important in cryptography than the value of the gcd itself, because it is exactly the condition for an inverse to exist modulo a composite number. Two distinct primes are always coprime, as are any two consecutive integers.

The related least common multiple, written $\operatorname{lcm}(a, b)$, is the smallest positive integer divisible by both $a$ and $b$. The two concepts satisfy

\[ \gcd(a, b) \cdot \operatorname{lcm}(a, b) = \vert a b \vert \]

where $a$ and $b$ are nonzero integers, $\gcd(a,b)$ is their greatest common divisor, and $\operatorname{lcm}(a,b)$ is their least common multiple. For $a = 12$ and $b = 18$, the left side is $6 \cdot 36 = 216$ and $\vert 12 \cdot 18 \vert = 216$, confirming the identity.

## 2. Fundamental properties

The gcd behaves predictably under the operations that modular arithmetic uses. If $a = qb + r$ with quotient $q$ and remainder $r$, then

\[ \gcd(a, b) = \gcd(b, r) \]

where $a$ and $b$ are integers with $b > 0$, $q$ is the integer quotient from the division algorithm, and $r = a \bmod b$ is the remainder. This identity is the engine of [[Euclidean-Algorithm]] and follows because any common divisor of $a$ and $b$ also divides $a - qb = r$, and any common divisor of $b$ and $r$ also divides $qb + r = a$.

A second property connects the gcd to reduction modulo $n$:

\[ \gcd(a, n) = \gcd(a \bmod n, \, n) \]

where $a$ is any integer, $n$ is a positive modulus, and $a \bmod n$ is the canonical remainder. This means the gcd depends only on the residue class of $a$, so it is well defined on $\mathbb{Z}_{n}$. It also means that reducing a large operand before computing a gcd is both correct and much faster.

Other useful properties include symmetry $\gcd(a,b) = \gcd(b,a)$, homogeneity $\gcd(ka, kb) = \vert k \vert \gcd(a,b)$ for integer $k$, and the extension to more than two arguments through $\gcd(a,b,c) = \gcd(\gcd(a,b),c)$. The gcd of a set of numbers is the largest positive integer dividing every member of the set.

The diagram below relates the main divisibility concepts and shows the logical route from a gcd of 1 to a multiplicative inverse.

```mermaid
flowchart TD
    A["Two integers a and b"] --> B["Compute gcd using repeated division"]
    B --> C["gcd equals 1 means coprime"]
    B --> D["gcd greater than 1 means shared factor"]
    C --> E["Inverse of a modulo b exists"]
    D --> F["Inverse of a modulo b does not exist"]
    C --> G["Z modulo b is a field only when b is prime"]
```

The diagram encodes a crucial restriction: coprime residues are invertible even modulo a composite, but the whole ring $\mathbb{Z}_{n}$ is a field only when $n$ is prime. RSA exploits exactly this gap by using a composite modulus while choosing an exponent coprime to $\phi(n)$.

## 3. Worked examples by hand

Example one: compute $\gcd(48, 18)$ using repeated division. Divide 48 by 18 to get quotient 2 remainder 12, so $\gcd(48,18) = \gcd(18,12)$. Divide 18 by 12 to get quotient 1 remainder 6, so $\gcd(18,12) = \gcd(12,6)$. Divide 12 by 6 to get quotient 2 remainder 0, so $\gcd(12,6) = 6$. Therefore $\gcd(48,18) = 6$.

Example two: decide whether 17 and 3120 are coprime, a check that appears in RSA key generation. Divide 3120 by 17 to get quotient 183 remainder 9, because $17 \cdot 183 = 3111$. Then $\gcd(3120,17) = \gcd(17,9)$. Divide 17 by 9 to get remainder 8, then $\gcd(9,8)$. Divide 9 by 8 to get remainder 1, then $\gcd(8,1)$. Divide 8 by 1 to get remainder 0, so the gcd is 1. Therefore 17 and 3120 are coprime and 17 has an inverse modulo 3120; [[Extended-Euclidean-Algorithm]] finds it as 2753.

Example three: decide whether 3 and 21 are coprime. Divide 21 by 3 to get remainder 0, so $\gcd(21,3) = 3$. Since 3 is not prime to 21, no inverse of 3 modulo 21 exists. Direct inspection confirms this: multiples of 3 modulo 21 are 0, 3, 6, 9, 12, 15, and 18, and 1 never appears.

Example four using prime factorisations: $84 = 2^{2} \cdot 3 \cdot 7$ and $90 = 2 \cdot 3^{2} \cdot 5$. The gcd takes the smallest exponent of each common prime, giving $2^{1} \cdot 3^{1} = 6$. The lcm takes the largest exponent, giving $2^{2} \cdot 3^{2} \cdot 5 \cdot 7 = 1260$. The product identity gives $6 \cdot 1260 = 7560 = 84 \cdot 90$. Factorisation is conceptual and slow; repeated division is the practical method.

## 4. The gcd in ordinary arithmetic and in modular arithmetic

In ordinary integer arithmetic the gcd measures shared multiplicative structure and is independent of any modulus. In modular arithmetic the same number decides which elements can be divided by. Specifically, the congruence

\[ a x \equiv b \pmod{n} \]

where $a$, $b$, and $n$ are integers with $n > 0$, and $x$ is the unknown residue, has a solution if and only if $\gcd(a, n)$ divides $b$. When $\gcd(a,n) = 1$ the solution is unique modulo $n$ and is $x \equiv a^{-1} b \pmod{n}$. When the gcd is greater than 1 and divides $b$, there are exactly $\gcd(a,n)$ distinct solutions modulo $n$; otherwise there are none. This classification is used in cryptanalysis when solving linear congruences that arise from weak key schedules.

Contrast this with ordinary division. Over the integers, $2x = 4$ has the single solution $x = 2$. Modulo 6, the congruence $2x \equiv 4 \pmod{6}$ has two solutions, $x = 2$ and $x = 5$, because both satisfy $2x = 4 + 6k$ for some integer $k$. The non-uniqueness is a direct consequence of $\gcd(2, 6) = 2$. Cryptographic protocols implicitly rely on uniqueness when they compute a session key from an exponent, so parameters are chosen to make the relevant gcd equal to 1.

Another contrast concerns zero divisors. In ordinary integer arithmetic, $ab = 0$ forces $a = 0$ or $b = 0$. In $\mathbb{Z}_{n}$ with composite $n$, the condition $\gcd(u, n) > 1$ and $\gcd(v, n) > 1$ can produce $uv \equiv 0 \pmod{n}$ with both $u$ and $v$ nonzero, as in $2 \cdot 3 \equiv 0 \pmod{6}$. The gcd identifies precisely which residues are dangerous in this way: those that share a factor with the modulus.

## 5. Where the gcd appears in cryptographic algorithms

- RSA key generation requires $\gcd(e, \phi(n)) = 1$ where $\phi(n) = (p-1)(q-1)$, so that the public exponent $e$ has an inverse modulo $\phi(n)$; see [[Eulers-Totient-Function]] and [[Multiplicative-Inverses]].
- RSA private key computation in PKCS#1 uses $d = e^{-1} \bmod \lambda(n)$ where $\lambda$ is the Carmichael function, again requiring coprimality; see RFC 8017.
- The Miller-Rabin test and other primality routines use gcd checks to detect small factors before running expensive rounds.
- Diffie-Hellman parameter validation checks that the generator $g$ has the expected order, which can be expressed using gcd conditions on the exponent relative to $p-1$.
- Pollard's rho and Pollard's $p-1$ factoring algorithms repeatedly compute gcds to discover a nontrivial factor of an RSA modulus; these are the attacks that make small primes dangerous.
- Lattice-based post-quantum cryptography uses gcd and related divisibility tests during modulus and polynomial selection, though the core hardness assumption is different.
- Hash and MAC implementations that mask secrets with XOR do not need gcd, but any subsequent modular reduction or inversion does.

## 6. Python implementation

Python's `math.gcd` uses an optimised binary Euclidean algorithm and accepts multiple arguments from version 3.9. The educational implementation below shows the repeated-division method explicitly.

```python
# Educational gcd helpers with a standard-library cross-check

from math import gcd as std_gcd

def euclid_gcd(a: int, b: int) -> int:
    """Return the greatest common divisor using repeated division."""
    x, y = abs(a), abs(b)
    if x == 0 and y == 0:
        raise ValueError("gcd is undefined when both arguments are zero")
    while y != 0:
        x, y = y, x % y
    return x


def are_coprime(a: int, b: int) -> bool:
    """Return True when the greatest common divisor is one."""
    return euclid_gcd(a, b) == 1


def gcd_many(values: list[int]) -> int:
    """Fold the gcd over a list of integers."""
    if not values:
        raise ValueError("At least one value is required")
    result = abs(values[0])
    for value in values[1:]:
        result = euclid_gcd(result, value)
    return result

print(euclid_gcd(48, 18))            # 6
print(euclid_gcd(3120, 17))          # 1
print(are_coprime(17, 3120))         # True
print(are_coprime(3, 21))            # False
print(gcd_many([84, 90, 126]))       # 6
print(euclid_gcd(48, 18) == std_gcd(48, 18))  # True
```

The loop in `euclid_gcd` replaces the pair $(x, y)$ with $(y, x \bmod y)$ until the second entry becomes zero, at which point the first entry is the gcd, exactly as the identity $\gcd(a,b) = \gcd(b, a \bmod b)$ predicts. Taking absolute values first handles negative inputs, and the explicit error for the pair $(0,0)$ avoids returning a meaningless zero. Dependencies are the Python 3.11 standard library only. No installation is required. All printed results match the worked examples above, and the final line cross-checks against `math.gcd`. No performance benchmarking or side-channel testing was performed.

## 7. Common mathematical mistakes

- Writing $\gcd(0, 0) = 0$ without qualification. Some libraries adopt that convention, but mathematically the greatest common divisor of two zeros is undefined because every positive integer divides zero.
- Forgetting absolute values. The gcd is always non-negative, so $\gcd(-12, 18) = 6$, not -6.
- Assuming that $\gcd(a, b) = 1$ means $a$ and $b$ are prime. They need only be coprime; 8 and 9 are coprime although both are composite.
- Confusing the gcd with the lcm. The gcd divides both numbers while the lcm is divisible by both; for 12 and 18 the values are 6 and 36 respectively.
- Applying cancellation modulo a composite modulus without checking coprimality. The step from $ac \equiv bc \pmod{n}$ to $a \equiv b \pmod{n}$ requires $\gcd(c, n) = 1$.
- Using factorisation to compute a gcd of large numbers. Factoring is far harder than repeated division, and the Euclidean algorithm runs in time proportional to the number of digits.
- Ignoring the condition for a linear congruence to have a solution. If $\gcd(a, n)$ does not divide $b$, the congruence $ax \equiv b \pmod{n}$ has no solution at all.

## 8. Further worked examples

Example with negative inputs: compute $\gcd(-48, 18)$. The greatest common divisor is defined to be non-negative, so $\gcd(-48,18) = \gcd(48,18) = 6$. The Euclidean algorithm itself works with positive operands, and robust implementations take absolute values before entering the remainder loop. Language differences matter here. Python floors toward negative infinity, so a positive divisor always produces a non-negative remainder, while C and Java truncate integer division toward zero and can produce a negative remainder for a negative dividend. The final gcd agrees across languages once absolute values are used, but intermediate values differ, which is a common source of confusion when a student ports a textbook algorithm between languages.

Example with a large pair: compute $\gcd(1000000, 625000)$ by repeated division.

- $1000000 = 1 \cdot 625000 + 375000$.
- $625000 = 1 \cdot 375000 + 250000$.
- $375000 = 1 \cdot 250000 + 125000$.
- $250000 = 2 \cdot 125000 + 0$.

The gcd is 125000. This example shows why repeated division is practical: even with six-digit inputs only four steps were needed, whereas enumerating all divisors up to 625000 would require hundreds of thousands of trial divisions.

Example with three numbers: compute $\gcd(24, 36, 60)$. First $\gcd(24,36) = 12$ because $36 = 1 \cdot 24 + 12$ and $24 = 2 \cdot 12 + 0$. Then $\gcd(12,60) = 12$ because $60 = 5 \cdot 12 + 0$. Therefore the gcd of all three is 12, the largest integer dividing every member of the set. The least common multiple is computed from right to left in the same associative pattern: $\operatorname{lcm}(24,36) = 72$ and $\operatorname{lcm}(72,60) = 360$.

The product identity $\gcd(a,b)\operatorname{lcm}(a,b) = \vert ab \vert$ can be proved from prime factorisations. Write $a = \prod p_i^{\alpha_i}$ and $b = \prod p_i^{\beta_i}$ over all primes, where $\alpha_i$ and $\beta_i$ are non-negative exponents, most of them zero. Then $\gcd(a,b) = \prod p_i^{\min(\alpha_i,\beta_i)}$ and $\operatorname{lcm}(a,b) = \prod p_i^{\max(\alpha_i,\beta_i)}$. Because $\min(x,y) + \max(x,y) = x + y$ for any two numbers, the exponents add to $\alpha_i + \beta_i$, which is the exponent of $p_i$ in $ab$. This proof explains why the identity holds for every pair of positive integers and why it fails if one tries to replace gcd by an arbitrary common divisor.

## 9. Computational remarks

The number of division steps in the Euclidean algorithm was bounded by Lamé at five times the number of decimal digits, so computing a gcd of two 2048-bit RSA-related values takes a few thousand steps at most. This is why gcd checks are cheap even during key generation, where operands are enormous. In contrast, computing a gcd by first factoring each input would require solving the hard problem that RSA's security rests on, so the Euclidean method is not merely convenient but essential.

Cryptographic libraries usually implement a binary or hybrid gcd rather than the textbook division loop, because shifts and subtractions are cheap relative to division on large integers. Whatever the variant, the mathematical result is the same, and the callers rely only on the value and on the coprimality test, not on the internal sequence of remainders.

## 10. Where to go next

[[Euclidean-Algorithm]] studies the repeated-division method and its running time, while [[Extended-Euclidean-Algorithm]] recovers the coefficients that turn the gcd into an explicit multiplicative inverse. [[Prime-Numbers]] explains why prime moduli make every nonzero residue coprime to the modulus.

## References

- [Handbook of Applied Cryptography, Chapter 2](https://cacr.uwaterloo.ca/hac/) — Menezes, A. J., van Oorschot, P. C., and Vanstone, S. A., CRC Press, 1996. Accessed 2026-11-24.
- [A Computational Introduction to Number Theory and Algebra, Chapter 1](https://shoup.net/ntb/) — Shoup, V., Cambridge University Press, 2nd edition, 2008. Accessed 2026-11-24.
- [Discrete Mathematics and Its Applications, Section 4.3](https://www.mheducation.com/) — Rosen, K. H., McGraw-Hill, 8th edition, 2019. Accessed 2026-11-24.
- [The Art of Computer Programming, Volume 2: Seminumerical Algorithms](https://www-cs-faculty.stanford.edu/~knuth/taocp.html) — Knuth, D. E., Addison-Wesley, 3rd edition, 1997. Accessed 2026-11-24.
- [RFC 8017: PKCS #1, RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [Python 3 documentation: math.gcd](https://docs.python.org/3/library/math.html) — Python Software Foundation, current. Accessed 2026-11-24.
