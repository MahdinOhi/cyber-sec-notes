---
title: Euler's Totient Function
aliases:
  - Euler Phi Function
  - Totient
tags:
  - cryptography
  - mathematics
  - number-theory
type: math
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Euler's Totient Function

> [!info]+ Key idea
>
> Euler's totient function $\phi(n)$ counts how many integers from 1 to $n$ are coprime to $n$. Those integers are exactly the invertible residues in $\mathbb{Z}_{n}$, so $\phi(n)$ is the size of the multiplicative group used by RSA and the exponent to which every invertible residue raises to 1.

## 1. Definition and first values

For a positive integer $n$, Euler's totient function $\phi(n)$ is the number of integers $k$ with $1 \le k \le n$ such that $\gcd(k, n) = 1$. These integers are called the totatives of $n$.

Worked example: compute $\phi(12)$. The integers from 1 to 12 are 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, and 12. Those coprime to 12 are 1, 5, 7, and 11, so $\phi(12) = 4$. Note that $\gcd(12,12) = 12$, so $n$ itself is never counted unless $n = 1$.

By convention $\phi(1) = 1$, because the single integer 1 satisfies $\gcd(1,1) = 1$. The first values are given below.

| $n$ | Coprime residues from 1 to $n$ | $\phi(n)$ |
|---|---|---|
| 2 | 1 | 1 |
| 3 | 1, 2 | 2 |
| 4 | 1, 3 | 2 |
| 5 | 1, 2, 3, 4 | 4 |
| 6 | 1, 5 | 2 |
| 7 | 1, 2, 3, 4, 5, 6 | 6 |
| 8 | 1, 3, 5, 7 | 4 |
| 9 | 1, 2, 4, 5, 7, 8 | 6 |
| 10 | 1, 3, 7, 9 | 4 |
| 12 | 1, 5, 7, 11 | 4 |

Leonhard Euler introduced the function in 1760 while generalising Fermat's little theorem, and Carl Friedrich Gauss later used the notation $\phi$ that is standard today. The function is also called Euler's phi function.

## 2. Computing the totient

Several formulas make $\phi$ easy to compute without enumerating every integer.

For a prime $p$:

\[ \phi(p) = p - 1 \]

because every positive integer less than $p$ is coprime to $p$. For a prime power $p^{k}$ with $k \ge 1$:

\[ \phi(p^{k}) = p^{k} - p^{k-1} = p^{k-1}(p-1) \]

because among the integers 1 through $p^{k}$, exactly the multiples of $p$ fail to be coprime, and there are $p^{k-1}$ such multiples.

For two coprime integers $a$ and $b$:

\[ \phi(ab) = \phi(a)\,\phi(b) \quad \text{whenever} \quad \gcd(a,b) = 1 \]

which makes $\phi$ a multiplicative function. For the RSA modulus $n = pq$ with distinct primes $p$ and $q$:

\[ \phi(n) = (p-1)(q-1) = n - p - q + 1 \]

The general product formula, sometimes called Euler's product formula, is

\[ \phi(n) = n \prod_{p \mid n} \left(1 - \frac{1}{p}\right) \]

where $n$ is a positive integer, the product runs over the distinct prime divisors $p$ of $n$, and each factor removes the fraction of integers divisible by that prime. Repeated prime factors do not add new factors to the product.

Worked example: compute $\phi(12)$ by the product formula. The distinct prime divisors of $12 = 2^{2} \cdot 3$ are 2 and 3, so $\phi(12) = 12(1 - 1/2)(1 - 1/3) = 12 \cdot (1/2) \cdot (2/3) = 4$, matching the enumeration.

Worked example: compute $\phi(360)$. Since $360 = 2^{3} \cdot 3^{2} \cdot 5$, apply the prime-power formula to each factor and multiply: $\phi(2^{3}) = 8 - 4 = 4$, $\phi(3^{2}) = 9 - 3 = 6$, and $\phi(5) = 4$. Then $\phi(360) = 4 \cdot 6 \cdot 4 = 96$. The product formula gives the same result: $360 \cdot (1/2) \cdot (2/3) \cdot (4/5) = 96$.

Worked example for RSA: let $p = 61$ and $q = 53$, so $n = 3233$ and $\phi(n) = 60 \cdot 52 = 3120$. These are educational values with a 12-bit modulus and are never secure in practice.

## 3. The group of units

The $\phi(n)$ integers counted by the totient are precisely the invertible elements of $\mathbb{Z}_{n}$. They form a group under multiplication modulo $n$, called the unit group and written $\mathbb{Z}_{n}^{*}$ or $U(n)$. The identity is 1, the product of two units is a unit, and the inverse of a unit exists by Bezout's identity; see [[Groups]] and [[Multiplicative-Inverses]].

For a prime $p$, the unit group $\mathbb{Z}_{p}^{*}$ has $p-1$ elements and is cyclic, meaning every unit is a power of a generator called a primitive root. For a composite $n$, the unit group may not be cyclic. RSA uses the unit group of a composite modulus, and the fact that its order $\phi(n)$ is secret is the trapdoor.

The following diagram shows how the totient is computed from the prime factorisation and where the result is used.

```mermaid
flowchart TD
    A["Positive integer n"] --> B["Find the distinct prime divisors"]
    B --> C["Apply the product formula"]
    C --> D["Result phi n counts the invertible residues"]
    D --> E["Order of the unit group Z n star"]
    E --> F["RSA private exponent is the inverse of e modulo phi or lambda"]
```

The diagram highlights a practical point: computing $\phi(n)$ is easy if the factorisation of $n$ is known and believed hard otherwise. That asymmetry is exactly the RSA trapdoor, and it is why publishing $n$ without $p$ and $q$ is safe under the factoring assumption.

## 4. Euler's theorem as a consequence

[[Eulers-Theorem]] states that if $\gcd(a,n) = 1$, then

\[ a^{\phi(n)} \equiv 1 \pmod{n} \]

where $a$ is any integer coprime to $n$, $n$ is a positive modulus, and $\phi(n)$ is Euler's totient. This generalises [[Fermats-Little-Theorem]], since $\phi(p) = p-1$ when $p$ is prime. It follows from Lagrange's theorem in group theory: the order of any group element divides the order of the group, which here is $\phi(n)$.

Worked example: let $n = 10$ and $a = 3$. Then $\phi(10) = 4$ and $3^{4} = 81 \equiv 1 \pmod{10}$. Let $n = 12$ and $a = 5$. Then $\phi(12) = 4$ and $5^{4} = 625 = 52 \cdot 12 + 1$, so $625 \equiv 1 \pmod{12}$.

The theorem also gives an inversion formula when the totient is known:

\[ a^{-1} \equiv a^{\phi(n)-1} \pmod{n} \]

where $\gcd(a,n)=1$. In RSA this equals $e^{\phi(\phi(n))-1}$ only if one knows the factorisation of $\phi(n)$, which is typically not the case, so the extended Euclidean algorithm is the standard way to compute $d$.

## 5. The Carmichael function

The Carmichael function $\lambda(n)$ is the smallest positive integer $m$ such that $a^{m} \equiv 1 \pmod{n}$ for every unit $a$. It divides $\phi(n)$ and is sometimes smaller. For $n = pq$ with distinct odd primes,

\[ \lambda(n) = \operatorname{lcm}(p-1, q-1) \]

where lcm denotes the least common multiple. RFC 8017 defines the RSA private exponent using $\lambda(n)$ rather than $\phi(n)$, because this yields the smallest valid exponent and still guarantees correctness. Both choices are accepted because $e d \equiv 1 \pmod{\phi(n)}$ implies $e d \equiv 1 \pmod{\lambda(n)}$ when $\lambda(n)$ divides $\phi(n)$.

Worked example: for $p=61$ and $q=53$, $\lambda(n) = \operatorname{lcm}(60,52) = 780$, which is one quarter of $\phi(n) = 3120$. An exponent satisfying $17d \equiv 1 \pmod{780}$ is $d = 413$, which is smaller than 2753 and also works. This is why some implementations produce different but equivalent private exponents.

## 6. Ordinary arithmetic versus totient arithmetic

In ordinary integer arithmetic, $\phi(n)$ has no direct analogue; it is a counting function, not an operation on a single number. In modular arithmetic, $\phi(n)$ measures the size of the set where division is possible. For a prime modulus, $\phi(p) = p-1$, so all but one of the $p$ residues are invertible and the single exception is zero. For a composite modulus such as $n = 12$, only 4 of 12 residues are invertible, so most elements cannot be divided by.

This contrast explains why prime moduli dominate key exchange and elliptic curves, while RSA deliberately accepts a composite modulus with a sparse set of units and hides its factorisation. It also explains why the totient, rather than the modulus itself, appears in exponent relations: the multiplicative order of an element is bounded by the number of units, not by the number of all residues.

## 7. Cryptographic algorithms that use the totient

- RSA key generation computes $\phi(n) = (p-1)(q-1)$ or $\lambda(n) = \operatorname{lcm}(p-1,q-1)$, then chooses $e$ with $\gcd(e, \phi(n)) = 1$ and computes $d = e^{-1} \bmod \phi(n)$; see RFC 8017.
- RSA correctness proofs use Euler's theorem applied to the unit group modulo $n$ and the Chinese remainder theorem for the general case.
- Diffie-Hellman parameter selection reasons about $\phi(p) = p-1$ when choosing a prime modulus and a generator of a large prime-order subgroup.
- DSA chooses a prime divisor $q$ of $p-1$, a relation that comes from the structure of $\phi(p)$.
- Miller-Rabin and other primality tests use knowledge of $n-1$ and its factorisation, which for a prime equals $\phi(n)$.
- Multiplicative order assumptions in Paillier and other public-key schemes rely on $\phi(n)$ and related group orders.

## 8. Python implementation

The script computes the totient by enumeration and by the product formula, verifies they agree, and derives RSA toy parameters.

```python
# Educational Euler totient helpers

from math import gcd, lcm

def totient_by_count(n: int) -> int:
    """Count totatives directly, suitable only for small n."""
    if n < 1:
        raise ValueError("n must be positive")
    return sum(1 for k in range(1, n + 1) if gcd(k, n) == 1)

def distinct_prime_factors(n: int) -> list[int]:
    """Return the distinct prime divisors of n by trial division."""
    remaining = n
    factor = 2
    factors = []
    while factor * factor <= remaining:
        if remaining % factor == 0:
            factors.append(factor)
            while remaining % factor == 0:
                remaining //= factor
        factor += 1
    if remaining > 1:
        factors.append(remaining)
    return factors

def totient_by_formula(n: int) -> int:
    """Compute phi of n using Euler's product formula."""
    if n < 1:
        raise ValueError("n must be positive")
    result = n
    for prime in distinct_prime_factors(n):
        result -= result // prime
    return result

print(totient_by_count(12))             # 4
print(totient_by_formula(360))          # 96
print(totient_by_formula(3233))         # 3120 for the toy RSA modulus
print(lcm(60, 52))                      # 780, the Carmichael lambda
print(all(totient_by_count(n) == totient_by_formula(n) for n in range(1, 101)))  # True
```

The update `result -= result // prime` implements multiplication by $1 - 1/p$ using integer arithmetic, which avoids floating point rounding. The final line cross-checks the two independent methods for the first hundred positive integers. Dependencies are Python 3.11 standard library only and no installation is required. The printed values match the worked examples. Trial division makes `distinct_prime_factors` unsuitable for cryptographic moduli; production systems use libraries with advanced factoring-free routines only when the factorisation is already known, as in key generation. No timing or side-channel testing was performed.

## 9. Common mathematical mistakes

- Including $n$ itself when counting totatives for $n > 1$. Since $\gcd(n,n) = n$, it is not coprime and is excluded.
- Assuming $\phi(ab) = \phi(a)\phi(b)$ always. Multiplicativity requires $\gcd(a,b) = 1$; for example $\phi(4) = 2$ but $\phi(2)\phi(2) = 1$.
- Using $\phi(p^{k}) = p^{k} - 1$, which is true only for $k=1$. The correct value subtracts $p^{k-1}$.
- Confusing $\phi(n)$ with $\lambda(n)$. Both give valid RSA exponents but $\lambda(n)$ is smaller and is the value used by RFC 8017.
- Applying Euler's theorem to an $a$ that is not coprime to $n$. The congruence $a^{\phi(n)} \equiv 1 \pmod{n}$ can fail for such $a$.
- Treating $\phi(n)$ as easy to compute from $n$ alone for a large composite. It requires the prime factorisation, which is the hard problem RSA relies on.
- Rounding the product formula with floating point. Use integer arithmetic, as in the code above, especially for large $n$.

## 10. Further properties and computational aspects

Totients of numbers with repeated prime factors. Let $n = 2^{4} \cdot 3^{2} \cdot 5 = 720$. Applying the prime-power formula to each coprime factor gives $\phi(2^{4}) = 16 - 8 = 8$, $\phi(3^{2}) = 9 - 3 = 6$, and $\phi(5) = 4$, so $\phi(720) = 8 \cdot 6 \cdot 4 = 192$. The product formula confirms this: $720(1-1/2)(1-1/3)(1-1/5) = 720 \cdot (1/2) \cdot (2/3) \cdot (4/5) = 192$. Notice that $\phi(720) / 720 = 4/15$, so a little over a quarter of the residues modulo 720 are units. The ratio $\phi(n)/n$ depends only on the distinct primes dividing $n$, not on their exponents, which is why adding powers of 2 to an RSA modulus does not change the fraction of invertible residues.

A useful identity for any positive integer $n$ is

\[ \sum_{d \mid n} \phi(d) = n \]

where the sum runs over every positive divisor $d$ of $n$. Worked example: the divisors of 12 are 1, 2, 3, 4, 6, and 12, with totients 1, 1, 2, 2, 2, and 4, summing to 12. The identity is proved by grouping the integers from 1 to $n$ according to $\gcd(k,n)$: those with $\gcd(k,n) = n/d$ are counted by $\phi(d)$. This identity is occasionally used to check totient tables and to derive properties of cyclic groups.

Cyclicity. The unit group $\mathbb{Z}_{n}^{*}$ is cyclic only for certain $n$, namely $n = 1, 2, 4$, $p^{k}$, and $2p^{k}$ with $p$ an odd prime and $k \ge 1$. For a prime $p$, the group is cyclic of order $p-1$, which is why a generator exists and discrete logarithms are defined over the whole nonzero set. For a general composite such as $n = 15$, the group has order $\phi(15) = 8$ but is not cyclic, because the maximum element order is $\operatorname{lcm}(2,4) = 4$. This is why Diffie-Hellman uses prime moduli and carefully chosen subgroups rather than arbitrary composites.

Computational aspects. Computing $\phi(n)$ by enumerating totatives costs $O(n)$ and is feasible only for small $n$. The product formula reduces the work to factoring $n$, which is fast for small factors and slow for the product of two large primes. For an RSA modulus the owner knows $p$ and $q$ and computes $\phi(n)$ instantly, while an attacker who only knows $n$ faces the factoring problem. This asymmetry is the trapdoor. Implementations must not confuse the ease of testing a candidate exponent with the hardness of deriving the totient: checking $\gcd(e,\phi(n)) = 1$ is done by the key owner, not by an outside party.

## 11. Where to go next

[[Eulers-Theorem]] uses the totient to generalise Fermat's result, and [[Chinese-Remainder-Theorem]] explains the efficient RSA decryption that works with $p$ and $q$ separately. [[Groups]] supplies Lagrange's theorem, which is the deepest explanation for why the exponent $\phi(n)$ works.

## References

- [Handbook of Applied Cryptography, Chapter 2](https://cacr.uwaterloo.ca/hac/) — Menezes, A. J., van Oorschot, P. C., and Vanstone, S. A., CRC Press, 1996. Accessed 2026-11-24.
- [A Computational Introduction to Number Theory and Algebra, Chapter 2](https://shoup.net/ntb/) — Shoup, V., Cambridge University Press, 2nd edition, 2008. Accessed 2026-11-24.
- [Discrete Mathematics and Its Applications, Section 4.4](https://www.mheducation.com/) — Rosen, K. H., McGraw-Hill, 8th edition, 2019. Accessed 2026-11-24.
- [RFC 8017: PKCS #1, RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [NIST SP 800-56B Revision 2: Recommendation for Pair-Wise Key Establishment Using Integer Factorization Cryptography](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Br2.pdf) — NIST, 2019. Accessed 2026-11-24.
- [Python 3 documentation: math.gcd and math.lcm](https://docs.python.org/3/library/math.html) — Python Software Foundation, current. Accessed 2026-11-24.
