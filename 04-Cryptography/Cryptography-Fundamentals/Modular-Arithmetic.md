---
title: Modular Arithmetic
aliases:
  - Clock Arithmetic
  - Arithmetic Modulo n
tags:
  - cryptography
  - mathematics
  - modular-arithmetic
  - foundations
type: math
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Modular Arithmetic

> [!info]+ Key idea
>
> Modular arithmetic replaces the infinite number line with a finite cycle of length $n$, where two integers are treated as identical when they differ by a multiple of $n$. This single idea makes RSA, Diffie-Hellman, elliptic curve cryptography, and most hash and MAC constructions possible, because it keeps every intermediate value inside a fixed bounded set.

## 1. The division algorithm and the modulo operation

Every careful treatment of modular arithmetic begins with the division algorithm, which is a statement about integers rather than an algorithm in the computational sense. It says that for any integer $a$ and any positive integer $n$, there exist unique integers $q$ and $r$ such that

\[ a = q \, n + r \quad \text{with} \quad 0 \le r < n \]

where $a$ is called the dividend, $n$ is called the divisor or modulus, $q$ is the quotient obtained by integer division, and $r$ is the remainder. The remainder is the value produced by the Python expression `a % n` and is written $r = a \bmod n$.

Worked example: let $a = 45$ and $n = 12$. Dividing 45 by 12 gives quotient $q = 3$ and remainder $r = 9$, because $45 = 3 \cdot 12 + 9$ and $0 \le 9 < 12$. Therefore $45 \bmod 12 = 9$.

The same computation with a negative dividend: let $a = -5$ and $n = 12$. The quotient must be chosen so that the remainder is non-negative, so $q = -1$ and $r = 7$, because $-5 = (-1) \cdot 12 + 7$. Therefore $-5 \bmod 12 = 7$. Languages differ on this point: Python and mathematical convention return the non-negative remainder 7, while some C implementations with truncated division return -5. Cryptographic code must agree on the convention, because a negative residue can change a key derivation result.

## 2. Residue classes

Once a modulus $n$ is fixed, every integer belongs to one of $n$ groups called residue classes. The residue class of an integer $a$ modulo $n$ is the set of all integers that leave the same remainder as $a$ when divided by $n$:

\[ [a]_{n} = \{ a + k \, n \; \mid \; k \in \mathbb{Z} \} \]

where $n$ is the positive modulus, $a$ is any integer called a representative of the class, $k$ ranges over all integers, and $\mathbb{Z}$ denotes the set of all integers. For example, $[9]_{12}$ contains $9, 21, 33, -3, -15$, and infinitely many others. The set of all residue classes modulo $n$ is written $\mathbb{Z}_{n}$ or $\mathbb{Z}/n\mathbb{Z}$ and has exactly $n$ elements, namely $[0]_{n}, [1]_{n}, \ldots, [n-1]_{n}$.

The standard representative of a class is the unique remainder $r$ with $0 \le r < n$. Computations usually operate on these canonical representatives, but the algebra is really happening on the classes. The expression $21 \equiv 9 \pmod{12}$, read as "21 is congruent to 9 modulo 12", states that 21 and 9 lie in the same residue class. The formal definition is

\[ a \equiv b \pmod{n} \quad \text{if and only if} \quad n \mid (a - b) \]

where $a$ and $b$ are integers, $n$ is a positive integer modulus, and the vertical bar means "divides", so $n \mid (a-b)$ says that $a-b$ is an integer multiple of $n$. For $a = 21$ and $b = 9$, the difference is 12, which is divisible by 12. [[Congruences]] develops this relation in detail.

The following diagram shows how the infinite integers collapse into a small cycle of residue classes when the modulus is 5. Arrows indicate successive addition of 1 within the cycle.

```mermaid
flowchart LR
    R0["Residue 0"] --> R1["Residue 1"]
    R1 --> R2["Residue 2"]
    R2 --> R3["Residue 3"]
    R3 --> R4["Residue 4"]
    R4 --> R0
    INT["All integers map into exactly one residue"] --> R0
    INT --> R2
    INT --> R4
```

The cycle is the defining picture of modular arithmetic. After residue 4 comes residue 0, so the set closes on itself and never grows. A hash digest of fixed length behaves the same way: it is an element of a finite set, so two different inputs must eventually share an output, which is the pigeonhole principle behind collision resistance limits discussed in [[Probability-Fundamentals]].

## 3. Addition, subtraction, and multiplication modulo n

The operations on $\mathbb{Z}_{n}$ are inherited from ordinary integer arithmetic and then reduced. For residues $a$ and $b$ in $\mathbb{Z}_{n}$:

\[ (a + b) \bmod n = ((a \bmod n) + (b \bmod n)) \bmod n \]
\[ (a \cdot b) \bmod n = ((a \bmod n) \cdot (b \bmod n)) \bmod n \]

where $a$ and $b$ are any integers, $n$ is the positive modulus, and the outer `mod n` selects the canonical representative of the resulting class. Subtraction is defined similarly, with a final reduction to make the answer non-negative. These rules are valid because congruence is compatible with addition and multiplication: if $a \equiv a' \pmod{n}$ and $b \equiv b' \pmod{n}$, then $a + b \equiv a' + b' \pmod{n}$ and $a b \equiv a' b' \pmod{n}$.

Worked example with $n = 7$: compute $(5 + 6) \bmod 7$. Ordinary addition gives 11, and $11 = 1 \cdot 7 + 4$, so the result is 4. This matches clock intuition: on a seven-hour clock, six hours after five o'clock is four o'clock.

Worked example with $n = 7$: compute $(5 \cdot 6) \bmod 7$. Ordinary multiplication gives 30, and $30 = 4 \cdot 7 + 2$, so the result is 2. Equivalently, reduce first by observing $5 \equiv -2 \pmod{7}$ and $6 \equiv -1 \pmod{7}$, so the product is congruent to $(-2)(-1) = 2$. Using negative representatives is often faster by hand.

The structure $(\mathbb{Z}_{n}, +)$ is an abelian group, meaning addition is closed, associative, commutative, has identity 0, and every element $a$ has additive inverse $n-a$; see [[Groups]]. Multiplication in $\mathbb{Z}_{n}$ is associative, commutative, and has identity 1, but not every nonzero element has a multiplicative inverse when $n$ is composite. That distinction leads directly to [[Multiplicative-Inverses]] and [[Eulers-Totient-Function]].

## 4. Modular exponentiation

Exponentiation is repeated multiplication, so it inherits the reduction rule:

\[ c = m^{e} \bmod n \]

where $m$ is the base called the message in RSA, $e$ is a non-negative integer exponent, $n$ is the positive modulus, and $c$ is the resulting ciphertext representative. Computing $m^{e}$ first and reducing at the end is impossible for cryptographic sizes because $m^{e}$ would have thousands or millions of digits. The efficient method is exponentiation by squaring, also called binary exponentiation, which alternates squaring the base and shifting the exponent.

The algorithm relies on two identities:

\[ m^{2k} = (m^{k})^{2} \quad \text{and} \quad m^{2k+1} = m \cdot (m^{k})^{2} \]

where $m$ is the base, $k$ is a non-negative integer, and the identities express the exponent in terms of halving. After each step the intermediate result is reduced modulo $n$, which keeps every value smaller than $n^{2}$.

Worked example: compute $3^{13} \bmod 17$. Write the exponent 13 in binary as 1101, which equals $8 + 4 + 1$. Square repeatedly, reducing each time:

- $3^{1} \bmod 17 = 3$.
- $3^{2} \bmod 17 = 9$.
- $3^{4} \bmod 17 = 9^{2} \bmod 17 = 81 \bmod 17 = 13$, because $81 = 4 \cdot 17 + 13$.
- $3^{8} \bmod 17 = 13^{2} \bmod 17 = 169 \bmod 17 = 16$, because $169 = 9 \cdot 17 + 16$.

Now multiply the powers whose bits are set: $3^{13} = 3^{8} \cdot 3^{4} \cdot 3^{1}$. Reducing step by step gives $16 \cdot 13 = 208$ and $208 \bmod 17 = 4$ because $208 = 12 \cdot 17 + 4$. Then $4 \cdot 3 = 12$. Therefore $3^{13} \bmod 17 = 12$. As a check, $3^{13} = 1594323$ and dividing by 17 gives remainder 12.

This operation is the direct computational core of RSA encryption and decryption, of Diffie-Hellman shared-secret computation, and of the Miller-Rabin primality test described in [[Prime-Numbers]]. Efficient implementations use Montgomery multiplication to perform the modular reductions, as implemented in OpenSSL's big-number routines and Python's built-in `pow` with three arguments.

## 5. Ordinary integer arithmetic versus modular arithmetic

The table below states the contrast explicitly, because confusing the two systems is the single most common source of error for beginners.

| Property | Ordinary integers $\mathbb{Z}$ | Integers modulo $n$, $\mathbb{Z}_{n}$ |
|---|---|---|
| Number of elements | Infinite | Exactly $n$ |
| Layout | Number line extending in both directions | Cycle that wraps after $n-1$ |
| Value of $7 + 8$ | 15 | 3 when $n = 12$ |
| Equality | Numerical equality | Congruence, written $a \equiv b \pmod{n}$ |
| Additive inverse of $a$ | $-a$ | $n - a$ |
| Multiplicative inverse of 3 modulo 7 | Does not exist among integers | 5, because $3 \cdot 5 \equiv 1 \pmod{7}$ |
| Zero divisors | None, since $ab = 0$ implies $a = 0$ or $b = 0$ | Possible when $n$ is composite, for example $2 \cdot 3 \equiv 0 \pmod{6}$ |
| Ordering | Well-defined less-than relation | No compatible ordering |
| Division | Often not exact | Defined only for invertible elements |
| Size of intermediate results | Grows with each multiplication | Always bounded by the modulus |

Two consequences deserve emphasis. First, the absence of a meaningful ordering means that inequalities and comparisons cannot be transported from the integers into $\mathbb{Z}_{n}$; a statement such as "ciphertext $c$ is larger than key $k$" has no invariant meaning after reduction. Second, the existence of zero divisors when $n$ is composite means that cancellation is unsafe: from $2a \equiv 2b \pmod{6}$ it does not follow that $a \equiv b \pmod{6}$, because 2 is not invertible modulo 6. RSA works with a composite modulus but carefully controls which elements are used, while Diffie-Hellman works in a prime modulus group so that every nonzero element is invertible.

## 6. Why modular arithmetic is the language of public-key cryptography

Public-key systems need a one-way function with a trapdoor: easy to compute in the forward direction, infeasible to invert without secret information. Modular exponentiation provides exactly this in certain groups. Computing $c = m^{e} \bmod n$ takes only a few hundred multiplications even for 2048-bit numbers, but recovering $m$ from $c$ without the private exponent is believed to be as hard as factoring $n$. The finiteness of $\mathbb{Z}_{n}$ is what makes the operation efficient and what makes the search space bounded and analysable.

- RSA uses exponentiation in $\mathbb{Z}_{n}$ with a composite modulus $n = pq$, where $p$ and $q$ are large primes, and correctness follows from [[Eulers-Theorem]] and [[Chinese-Remainder-Theorem]].
- Finite-field Diffie-Hellman uses exponentiation in the multiplicative group of a prime field $\mathbb{Z}_{p}^{*}$, where the security rests on the discrete logarithm problem.
- Elliptic curve cryptography replaces multiplication modulo $p$ with point addition on a curve over a finite field, but the scalars are still reduced modulo the order of the group.
- DSA and ECDSA compute signatures by reducing values modulo the order $q$ of a subgroup, so every signature component is a residue.
- AES does not use modular integer arithmetic for its main state transformations, but its S-box uses a finite field of characteristic 2, which is the analogous finite algebraic structure described in [[Finite-Fields]].
- Hash functions such as SHA-256 use addition modulo $2^{32}$ in their compression functions, a special case of $\mathbb{Z}_{n}$ with $n = 2^{32}$.

## 7. Python implementation

The standard library already implements fast modular exponentiation in `pow`. The educational functions below show the underlying logic so that each step can be inspected.

```python
# Educational modular arithmetic helpers, not for production cryptography

def mod_add(a: int, b: int, n: int) -> int:
    """Return the canonical residue of a plus b modulo n."""
    if n <= 0:
        raise ValueError("The modulus must be positive")
    return (a + b) % n


def mod_mul(a: int, b: int, n: int) -> int:
    """Return the canonical residue of a times b modulo n."""
    if n <= 0:
        raise ValueError("The modulus must be positive")
    return (a * b) % n


def mod_pow(base: int, exponent: int, modulus: int) -> int:
    """Compute base raised to exponent modulo modulus by repeated squaring."""
    if modulus <= 0:
        raise ValueError("The modulus must be positive")
    if exponent < 0:
        raise ValueError("This helper accepts non-negative exponents only")
    result = 1
    base %= modulus
    while exponent > 0:
        if exponent & 1:
            result = mod_mul(result, base, modulus)
        base = mod_mul(base, base, modulus)
        exponent >>= 1
    return result

print(mod_add(5, 6, 7))          # 4
print(mod_mul(5, 6, 7))          # 2
print(mod_pow(3, 13, 17))        # 12
print(pow(3, 13, 17))            # 12, built-in cross-check
print(mod_add(-5, 0, 12))        # 7
```

The loop in `mod_pow` examines the least significant bit of the exponent with `exponent & 1`, multiplies the accumulated result when that bit is 1, squares the base on every iteration, and shifts the exponent right by one. This performs at most $2 \log_{2} e$ multiplications, so a 2048-bit exponent needs about 4096 modular multiplications rather than an impossible number of repeated products. The final print compares the educational function with Python's built-in three-argument `pow`, which is implemented in C and is the version to use in real code. The built-in is fast for normal integers but is not constant-time, so refer to a vetted library when secrets are involved.

Dependencies are Python 3.11 standard library only. No installation is required. The four outputs follow directly from the worked examples above and were cross-checked against the built-in `pow`. Timing behaviour was not measured and no side-channel evaluation was performed.

## 8. Common mathematical mistakes

- Reducing only at the end of a long computation. Intermediate products then grow to huge size and slow the program dramatically; every multiplication should be followed by reduction.
- Using the word "mod" without stating the modulus. The statement $7 \bmod n = 7$ is true only when $n > 7$.
- Confusing the binary and unary meanings of `mod`. In $a \equiv b \pmod{n}$ the phrase applies to the whole congruence, whereas $a \bmod n$ is an operation returning a single value.
- Assuming cancellation is valid in every modulus. From $ac \equiv bc \pmod{n}$ one may conclude $a \equiv b \pmod{n}$ only when $\gcd(c, n) = 1$; see [[Greatest-Common-Divisor]].
- Computing negative residues by repeatedly adding the modulus a fixed number of times. Use the mathematical rule $a \bmod n = a - n \lfloor a/n \rfloor$, or simply the `%` operator in Python.
- Treating all nonzero residues as invertible. In $\mathbb{Z}_{8}$ the elements 2, 4, and 6 have no inverse, which is why RSA key generation must check $\gcd(e, \phi(n)) = 1$.
- Using ordinary division instead of multiplying by an inverse. Division modulo $n$ means multiplying by $c^{-1} \bmod n$, and the inverse exists only under the coprimality condition above.
- Assuming that an equality of residues implies equality of representatives. The classes $[9]_{12}$ and $[21]_{12}$ are equal as classes, but 9 and 21 are different integers.

## 9. Where to go next

[[Congruences]] formalises the equivalence relation used here, [[Prime-Numbers]] and [[Greatest-Common-Divisor]] supply the conditions under which inverses exist, and [[Fermats-Little-Theorem]] together with [[Eulers-Theorem]] explain why exponentiation with the right exponent reverses a modular exponentiation. Those four notes complete the mathematical argument behind RSA.

## References

- [Handbook of Applied Cryptography, Chapter 2](https://cacr.uwaterloo.ca/hac/) — Menezes, A. J., van Oorschot, P. C., and Vanstone, S. A., CRC Press, 1996. Accessed 2026-11-24.
- [A Computational Introduction to Number Theory and Algebra, Chapters 1 and 2](https://shoup.net/ntb/) — Shoup, V., Cambridge University Press, 2nd edition, 2008. Accessed 2026-11-24.
- [NIST SP 800-56B Revision 2: Recommendation for Pair-Wise Key Establishment Using Integer Factorization Cryptography](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Br2.pdf) — NIST, 2019. Accessed 2026-11-24.
- [RFC 8017: PKCS #1, RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF, 2016. Accessed 2026-11-24.
- [Discrete Mathematics and Its Applications](https://www.mheducation.com/) — Rosen, K. H., McGraw-Hill, 8th edition, 2019. Accessed 2026-11-24.
- [Python 3 documentation: Built-in Functions, pow](https://docs.python.org/3/library/functions.html) — Python Software Foundation, current. Accessed 2026-11-24.
