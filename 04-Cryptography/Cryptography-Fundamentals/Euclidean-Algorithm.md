---
title: Euclidean Algorithm
aliases:
  - Euclid's Algorithm
  - Repeated Division for GCD
tags:
  - cryptography
  - mathematics
  - algorithms
  - number-theory
type: math
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Euclidean Algorithm

> [!info]+ Key idea
>
> The Euclidean algorithm computes the greatest common divisor of two integers by replacing the larger number with the remainder of dividing the larger by the smaller, repeating until the remainder is zero. It runs in logarithmic time, which makes it the practical tool for checking coprimality and for building the modular inverses that RSA and other public-key systems require.

## 1. Historical background

The Euclidean algorithm appears in Book VII of Euclid's Elements, written around 300 BCE, making it one of the oldest documented algorithms still in everyday use. Euclid described it geometrically as finding the greatest common measure of two line segments by repeatedly subtracting the shorter from the longer. The modern arithmetic version replaces repeated subtraction with division, which accelerates the process enormously when the two numbers differ greatly in size.

Around 1800 CE the algorithm became a benchmark for computational number theory. Gabriel Lamé proved in 1844 that the number of division steps is at most five times the number of decimal digits in the smaller input, a result that founded the analysis of algorithmic complexity. In 1969 Donald Knuth described it as the father of all algorithms because of its elegance and enduring usefulness. Today it is embedded in every big-number library and executes thousands of times during a single RSA key generation.

## 2. The core identity and its proof

The algorithm rests on one identity. Let $a$ and $b$ be integers with $b > 0$, and write $a = qb + r$ using the division algorithm, where $q$ is the quotient and $r = a \bmod b$ satisfies $0 \le r < b$. Then

\[ \gcd(a, b) = \gcd(b, \, a \bmod b) \]

where $\gcd$ denotes the greatest common divisor, $a$ and $b$ are the input integers, $q$ is the integer quotient, and $r = a \bmod b$ is the remainder. To prove the identity, let $d = \gcd(a,b)$. Since $d \mid a$ and $d \mid b$, it divides $a - qb = r$, so $d$ is a common divisor of $b$ and $r$, giving $d \le \gcd(b,r)$. Conversely, any common divisor $e$ of $b$ and $r$ divides $qb + r = a$, so $e$ is a common divisor of $a$ and $b$, giving $e \le d$. The two inequalities force equality.

Because the remainder strictly decreases at each step ($0 \le r < b$), the process must terminate. When the remainder becomes zero, say $a_k = q_k b_k + 0$, the gcd is $b_k$, since $\gcd(b_k, 0) = b_k$ for positive $b_k$.

## 3. The algorithm in steps

Given two non-negative integers $a$ and $b$, not both zero:

1. If $b = 0$, return $a$ as the gcd.
2. Otherwise compute $r = a \bmod b$.
3. Replace the pair $(a, b)$ with $(b, r)$.
4. Return to step 1.

The following flowchart shows the control flow. All node labels are quoted so that commas and parentheses inside them are treated as text.

```mermaid
flowchart TD
    START["Start with integers a and b"] --> TEST["Is b equal to zero"]
    TEST -->|yes| RETURN["Return a as the gcd"]
    TEST -->|no| REM["Compute r equal to a modulo b"]
    REM --> SHIFT["Replace a with b and b with r"]
    SHIFT --> TEST
```

The single loop is the whole algorithm. There is no branching on primality and no search; the sequence of remainders is deterministic and shrinks quickly.

## 4. Worked example one: gcd of 1071 and 462

This classic example makes every division visible.

- Step 1: $1071 = 2 \cdot 462 + 147$, so $\gcd(1071, 462) = \gcd(462, 147)$.
- Step 2: $462 = 3 \cdot 147 + 21$, so $\gcd(462, 147) = \gcd(147, 21)$.
- Step 3: $147 = 7 \cdot 21 + 0$, so $\gcd(147, 21) = \gcd(21, 0) = 21$.

Therefore $\gcd(1071, 462) = 21$. Check by division: $1071 / 21 = 51$ and $462 / 21 = 22$, and $\gcd(51,22) = 1$, so 21 is indeed the greatest common divisor.

## 5. Worked example two: an RSA-style coprimality check

RSA key generation needs an exponent $e$ with $\gcd(e, \phi(n)) = 1$. Take the educational values $p = 61$, $q = 53$, so $\phi(n) = (p-1)(q-1) = 60 \cdot 52 = 3120$, and let $e = 17$.

- $3120 = 183 \cdot 17 + 9$, so the next pair is $(17, 9)$.
- $17 = 1 \cdot 9 + 8$, so the next pair is $(9, 8)$.
- $9 = 1 \cdot 8 + 1$, so the next pair is $(8, 1)$.
- $8 = 8 \cdot 1 + 0$, so the gcd is 1.

Therefore 17 and 3120 are coprime and 17 is a valid public exponent for these toy primes. The same chain run backward produces $1 = 1 \cdot 9 - 1 \cdot 8 = -1 \cdot 17 + 2 \cdot 9 = -1 \cdot 17 + 2 \cdot 3120 - 366 \cdot 17 = 2 \cdot 3120 - 367 \cdot 17$, showing that $17 \cdot (-367) \equiv 1 \pmod{3120}$, so the private exponent is $d = -367 \bmod 3120 = 2753$. That backward phase is the subject of [[Extended-Euclidean-Algorithm]].

The parameters 61 and 53 are educational and produce a 12-bit modulus that can be factored by inspection. They illustrate the mathematics only and are never secure.

## 6. Worked example three: worst-case input

The algorithm runs slowest when the quotients are all 1, which happens for consecutive Fibonacci numbers. Let $F_1 = 1$, $F_2 = 1$, and $F_{k+2} = F_{k+1} + F_k$ for $k \ge 1$. Then $\gcd(F_{k+1}, F_k) = 1$, and the remainder sequence is $F_{k-1}, F_{k-2}, \ldots, 1, 0$.

Take $F_{10} = 55$ and $F_{9} = 34$:

- $55 = 1 \cdot 34 + 21$
- $34 = 1 \cdot 21 + 13$
- $21 = 1 \cdot 13 + 8$
- $13 = 1 \cdot 8 + 5$
- $8 = 1 \cdot 5 + 3$
- $5 = 1 \cdot 3 + 2$
- $3 = 1 \cdot 2 + 1$
- $2 = 2 \cdot 1 + 0$

The gcd is 1 after eight divisions. Since Fibonacci numbers grow as $\phi^{k}$ where $\phi = (1+\sqrt{5})/2$ is the golden ratio, the number of steps grows only logarithmically with the input size. Lamé's theorem makes this precise: for inputs with $D$ decimal digits, at most $5D$ divisions are needed. A pair of 1000-digit integers needs fewer than 5000 divisions, which a modern computer performs almost instantly.

## 7. Complexity and the modular connection

Each division of an $m$-bit number by an $n$-bit number costs roughly $O(mn)$ bit operations with schoolbook division, and there are $O(\log n)$ such divisions, giving a total of roughly $O(n^{2})$ bit operations for inputs of similar size. Faster multiplication and division reduce this further, but the key point is that the cost grows polynomially with the bit length rather than exponentially. This is why gcd computation is classified as easy while factoring, the problem RSA relies on, is believed to be hard.

The modular identity

\[ \gcd(a, n) = \gcd(n, \, a \bmod n) \]

where $a$ is any integer, $n$ is a positive modulus, and $a \bmod n$ is the canonical remainder, shows that reducing modulo $n$ before running the algorithm is always safe. In ordinary integer arithmetic, $a$ and $n$ may be enormous and far apart; in modular arithmetic the representative $a \bmod n$ is already smaller than $n$, so the first division immediately produces a compact pair. This is the bridge between the two settings: the Euclidean algorithm works on ordinary integers, but its result decides whether a residue class modulo $n$ is invertible.

Another contrast is worth stating. In ordinary arithmetic the gcd of two huge integers can reveal a shared factor that is itself large, and finding it by factoring would be expensive. The Euclidean algorithm finds the same gcd without ever factoring either input. Modular arithmetic inherits this efficiency, which is why key generation can check $\gcd(e, \phi(n)) = 1$ even though $\phi(n)$ is a 2048-bit value whose factorisation the owner knows but an attacker does not.

## 8. Binary GCD and practical variants

Stein's algorithm, also called the binary gcd, replaces division with subtraction and right shifts. It uses the facts that $\gcd(2a, 2b) = 2\gcd(a,b)$, that $\gcd(a, 2b) = \gcd(a,b)$ when $a$ is odd, and that $\gcd(a,b) = \gcd(a, b-a)$ for $a < b$. Since shifts and subtractions are cheaper than division on binary hardware, the binary version can be faster in low-level implementations, although modern big-number libraries often use a hybrid of Lehmer's algorithm and binary methods.

## 9. Python implementation

Two versions are shown. The first mirrors the mathematical algorithm; the second implements the binary variant to make the shift-based idea concrete.

```python
# Educational Euclidean and binary gcd implementations

from math import gcd as std_gcd

def euclid(a: int, b: int) -> int:
    """Compute gcd by repeated division."""
    x, y = abs(a), abs(b)
    if x == 0 and y == 0:
        raise ValueError("gcd is undefined for two zeros")
    while y:
        x, y = y, x % y
    return x


def binary_gcd(a: int, b: int) -> int:
    """Compute gcd using only shifts and subtractions."""
    x, y = abs(a), abs(b)
    if x == 0 and y == 0:
        raise ValueError("gcd is undefined for two zeros")
    if x == 0:
        return y
    if y == 0:
        return x
    shift = 0
    while (x | y) & 1 == 0:
        x >>= 1
        y >>= 1
        shift += 1
    while x & 1 == 0:
        x >>= 1
    while y:
        while y & 1 == 0:
            y >>= 1
        if x > y:
            x, y = y, x
        y -= x
    return x << shift

print(euclid(1071, 462))                       # 21
print(binary_gcd(1071, 462))                   # 21
print(euclid(3120, 17))                        # 1
print(euclid(55, 34))                          # 1
print(euclid(1071, 462) == std_gcd(1071, 462))  # True
```

In `binary_gcd`, the variable `shift` counts how many factors of 2 were removed from both inputs at the start, and the final left shift restores those factors to the result. The bitwise test that ORs the two values and checks that the low bit is zero tells us whether both inputs are even. Dependencies are Python 3.11 standard library only and no installation is required. All outputs match the worked examples, and the last line cross-checks the result against `math.gcd`. No timing measurements, large-input stress tests, or side-channel evaluations were performed; these routines are for learning, not for production key generation.

## 10. Cryptographic algorithms that use the Euclidean algorithm

- RSA key generation calls the Euclidean algorithm to verify that the public exponent is coprime to Euler's totient or to the Carmichael function of the modulus.
- The extended form computes the private exponent $d$ as a modular inverse, as specified in RFC 8017.
- Diffie-Hellman group validation and subgroup checks use gcd computations on the group order.
- ECDSA and DSA signature verification reduce values modulo the subgroup order and may invert scalars with the extended form.
- Primality testing libraries strip small factors using gcd checks before running Miller-Rabin rounds.
- Pollard's rho factoring method computes $\gcd(\vert x_i - x_j \vert, n)$ at intervals to discover a nontrivial factor of an RSA modulus.
- Post-quantum lattice schemes use related divisibility and inversion routines when constructing polynomial moduli.

## 11. Common mathematical mistakes

- Stopping one division too early. The gcd is the last nonzero remainder, not the remainder that becomes zero; confusing the two gives the previous value in the chain.
- Assuming the inputs must be ordered with $a > b$. The algorithm works either way because a single division swaps their roles, but implementations that skip that division may loop incorrectly.
- Losing negative signs. Always take absolute values at the start, since gcd is defined to be non-negative.
- Treating the algorithm as a factoring method. It reveals the greatest common divisor but does not expose the individual prime factors of either input.
- Assuming the binary variant is always faster in Python. Big-integer shifts at the C level make the division-based version competitive, so measure before optimising.
- Using a floating-point approximation of the golden ratio to bound steps for enormous inputs. Use integer arithmetic or Lamé's digit bound instead, because floating point loses precision past about 53 bits.
- Forgetting that $\gcd(a, 0) = \vert a \vert$, which is the correct termination condition and not an error case.

## 12. Further worked examples and connections

Example four: compute $\gcd(1000000, 625000)$. The divisions are $1000000 = 1 \cdot 625000 + 375000$, then $625000 = 1 \cdot 375000 + 250000$, then $375000 = 1 \cdot 250000 + 125000$, and finally $250000 = 2 \cdot 125000 + 0$. The gcd is 125000. Only four quotient operations were needed for six-digit inputs, which demonstrates the logarithmic behaviour predicted by Lamé's theorem.

Example five with negative input: $\gcd(-48, 18) = \gcd(48,18) = 6$. Normalise both operands with absolute values before running the loop. This avoids language-dependent behaviour: Python's floor division keeps the remainder non-negative for a positive divisor, while languages that truncate toward zero can produce a negative intermediate remainder. The final gcd is the same once signs are normalised.

Connection to continued fractions: the quotients produced by the Euclidean algorithm are exactly the partial quotients in the continued-fraction expansion of the ratio $a/b$. For $a = 1071$ and $b = 462$, the quotients were 2, 3, and 7, giving $1071/462 = 2 + 1/(3 + 1/7)$, which can be checked by simplifying the right side. This connection is not decorative: the convergents of a continued fraction provide the best rational approximations to a real number, and the same recurrence that produces them is used in lattice reduction algorithms that attack RSA with small private exponents. A single algorithm therefore appears both in elementary gcd computation and in advanced cryptanalysis.

Implementation remarks: the division-based loop is already extremely fast, but big-integer libraries use Lehmer's algorithm, which extracts several quotient steps at once from the leading words of the operands and performs only one full-width division per batch. This reduces the constant factor substantially for thousand-bit numbers. Programmers should not attempt to reproduce such optimisations casually, because an incorrect quotient estimate silently produces a wrong gcd; use a maintained library implementation such as Python's `math.gcd` or OpenSSL's big-number routines.

## 13. Where to go next

[[Extended-Euclidean-Algorithm]] continues the remainder chain backward to produce integers $x$ and $y$ with $ax + by = \gcd(a,b)$, which is the form needed for modular inversion. [[Multiplicative-Inverses]] then applies that result directly to RSA key generation.

## References

- [Handbook of Applied Cryptography, Chapter 2](https://cacr.uwaterloo.ca/hac/) — Menezes, A. J., van Oorschot, P. C., and Vanstone, S. A., CRC Press, 1996. Accessed 2026-11-24.
- [The Art of Computer Programming, Volume 2: Seminumerical Algorithms, Section 4.5.2](https://www-cs-faculty.stanford.edu/~knuth/taocp.html) — Knuth, D. E., Addison-Wesley, 3rd edition, 1997. Accessed 2026-11-24.
- [A Computational Introduction to Number Theory and Algebra, Chapter 1](https://shoup.net/ntb/) — Shoup, V., Cambridge University Press, 2nd edition, 2008. Accessed 2026-11-24.
- [Discrete Mathematics and Its Applications, Section 4.3](https://www.mheducation.com/) — Rosen, K. H., McGraw-Hill, 8th edition, 2019. Accessed 2026-11-24.
- [RFC 8017: PKCS #1, RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [Python 3 documentation: math.gcd](https://docs.python.org/3/library/math.html) — Python Software Foundation, current. Accessed 2026-11-24.
