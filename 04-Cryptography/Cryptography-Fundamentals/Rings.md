---
title: Rings
aliases:
  - Ring Theory
  - Commutative Rings
tags:
  - cryptography
  - mathematics
  - abstract-algebra
  - rings
type: math
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Rings

> [!info]+ Key idea
>
> A ring is a set with two operations, where addition forms a group and multiplication is associative and distributive but need not have inverses. The integers modulo a composite number form a ring rather than a field, and that difference is exactly what RSA exploits and what forces AES to use an irreducible polynomial instead of an arbitrary modulus.

## 1. Definition

A ring is a set $R$ with two binary operations, addition $+$ and multiplication $\cdot$, satisfying the following axioms.

- $(R, +)$ is an abelian group with identity element 0; see [[Groups]].
- Multiplication is associative: $(a \cdot b) \cdot c = a \cdot (b \cdot c)$ for all $a, b, c \in R$.
- Multiplication distributes over addition: $a \cdot (b + c) = a \cdot b + a \cdot c$ and $(a + b) \cdot c = a \cdot c + b \cdot c$.
- If there is a multiplicative identity 1 satisfying $1 \cdot a = a \cdot 1 = a$, the ring is called a ring with unity or unital ring.

Here $R$ is the underlying set, $a$, $b$, and $c$ are arbitrary elements, 0 is the additive identity, and 1 is the multiplicative identity when it exists. If multiplication is commutative, meaning $a \cdot b = b \cdot a$, the ring is a commutative ring. Most rings in cryptography are commutative and unital.

A zero divisor is a nonzero element $a$ for which there exists a nonzero $b$ with $a \cdot b = 0$. A commutative ring with unity and no zero divisors is called an integral domain. The integers $\mathbb{Z}$ are an integral domain, while $\mathbb{Z}_{6}$ is not.

## 2. Examples relevant to cryptography

- $(\mathbb{Z}, +, \cdot)$ is the prototype commutative ring with unity and no zero divisors.
- $(\mathbb{Z}_{n}, +, \cdot)$ is a finite commutative ring with unity. It is an integral domain, and hence a field, exactly when $n$ is prime.
- Polynomial rings $F[x]$ over a field $F$ are integral domains; see [[Polynomials-over-Finite-Fields]].
- Quotient rings $F[x]/(m(x))$ are fields exactly when $m(x)$ is irreducible over $F$; otherwise they are rings with zero divisors.
- Matrix rings $M_{n}(R)$ are generally noncommutative and contain zero divisors.
- The ring of integers modulo $2^{n}$ underlies fixed-width processor arithmetic and many hash functions.

The diagram below places rings between groups and fields and shows the two main cryptographic branches.

```mermaid
flowchart TD
    R["Rings with two operations"] --> C["Commutative rings"]
    R --> NC["Noncommutative rings such as matrices"]
    C --> D["Integral domains with no zero divisors"]
    D --> F["Fields where every nonzero element is invertible"]
    C --> ZN["Z modulo composite n with zero divisors"]
    ZN --> RSA["RSA works in this ring with a hidden factorisation"]
    F --> FF["Finite fields used by AES and ECC"]
    C --> POLY["Polynomial quotient rings used by lattice schemes"]
```

The figure makes a crucial distinction visible. Fields sit inside rings, but not the other way round. RSA cannot be described using only fields because its modulus is composite; AES uses a field because its reduction polynomial is irreducible.

## 3. Zero divisors and why they matter

Worked example in $\mathbb{Z}_{6}$: the elements 2 and 3 are nonzero, but $2 \cdot 3 = 6 \equiv 0 \pmod{6}$. Therefore 2 and 3 are zero divisors. Consequently 2 has no inverse: if it did, multiplying $2 \cdot 3 \equiv 0$ by $2^{-1}$ would give $3 \equiv 0 \pmod{6}$, which is false. The invertible elements of $\mathbb{Z}_{6}$ are only 1 and 5, matching $\phi(6) = 2$.

Worked example in $\mathbb{Z}_{8}$: $2 \cdot 4 = 8 \equiv 0 \pmod{8}$ and $4 \cdot 2 \equiv 0$, so both are zero divisors. The element 6 is also a zero divisor because $6 \cdot 4 = 24 \equiv 0 \pmod{8}$. The odd elements 1, 3, 5, and 7 are units.

Worked contrast in $\mathbb{Z}_{7}$: since 7 is prime, there are no zero divisors. If $ab \equiv 0 \pmod{7}$, then 7 divides $ab$, so 7 divides $a$ or $b$, meaning $a = 0$ or $b = 0$ in the field. This is why cancellation is safe in prime fields and why division works for every nonzero element.

Ordinary integer arithmetic versus modular ring arithmetic: in $\mathbb{Z}$, a product can be zero only if one factor is zero, so factorisation is a rigid structure. In $\mathbb{Z}_{n}$ with composite $n$, new zero divisors appear that do not correspond to zero in the integers. These zero divisors are not defects; for RSA they are the hidden structure that an attacker would need to factor $n$ in order to exploit.

## 4. Ideals and quotient rings

An ideal $I$ of a ring $R$ is a subset that is an additive subgroup and absorbs multiplication, meaning $r \cdot i \in I$ for every $r \in R$ and $i \in I$. Ideals allow the construction of quotient rings $R/I$, whose elements are cosets of $I$ and whose operations are inherited from $R$.

The integers modulo $n$ are the quotient ring $\mathbb{Z}/n\mathbb{Z}$, where the ideal is the set of all multiples of $n$. Similarly, the field used by AES is the quotient ring $\mathbb{F}_{2}[x]/(m(x))$, where $m(x) = x^{8} + x^{4} + x^{3} + x + 1$ generates the ideal. Whereas $\mathbb{Z}/n\mathbb{Z}$ is a field only when $n$ is prime, $\mathbb{F}_{2}[x]/(m(x))$ is a field only when $m(x)$ is irreducible.

Worked example in $\mathbb{F}_{2}[x]/(x^{2}+1)$: the polynomial $x^{2}+1$ factors over $\mathbb{F}_{2}$ as $(x+1)^{2}$, because $(x+1)^{2} = x^{2} + 2x + 1 = x^{2}+1$ when coefficients are taken modulo 2. Since the modulus is reducible, the quotient is a ring with zero divisors. Indeed the class of $x+1$ is nonzero but its square is zero. This is a compact demonstration of why AES needs an irreducible polynomial.

## 5. Ring structure in cryptographic constructions

RSA works in the ring $\mathbb{Z}_{n}$ with $n = pq$. The encryption and decryption maps are exponentiations, and correctness follows from the group of units plus the Chinese remainder decomposition

\[ \mathbb{Z}_{pq} \cong \mathbb{Z}_{p} \times \mathbb{Z}_{q} \]

where $p$ and $q$ are distinct primes and the isomorphism is the pair of reductions modulo $p$ and modulo $q$. The ring on the left has $pq$ elements and the product ring on the right also has $pq$ elements, with componentwise addition and multiplication. This is the algebraic statement behind the fast CRT decryption in [[Chinese-Remainder-Theorem]].

AES works in the quotient ring $\mathbb{F}_{2}[x]/(m(x))$ and relies on $m(x)$ being irreducible so that the quotient is the field $\mathbb{F}_{2^{8}}$. MixColumns additionally works in the quotient $\mathbb{F}_{2^{8}}[y]/(y^{4}+1)$; here $y^{4}+1$ is reducible, so that quotient is a ring, but the coefficients come from a field and the multiplication still has the properties AES needs.

Lattice-based post-quantum schemes such as ML-KEM and ML-DSA, standardised as FIPS 203 and FIPS 204, work in polynomial quotient rings of the form

\[ R_{q} = \mathbb{Z}_{q}[x]/(x^{n} + 1) \]

where $q$ is a modulus, $n$ is a power of two, and the quotient polynomial $x^{n}+1$ is chosen for efficient reduction using the negacyclic property. These schemes rely on the hardness of lattice problems in such rings, not on factoring or discrete logarithms. The standards are final publications; drafts should not be described as final.

Hash functions use the ring of integers modulo $2^{32}$ or $2^{64}$, where addition is cheap because it is exactly the wraparound of a machine register. The Chinese remainder and residue number system techniques used in fully homomorphic encryption are also ring-theoretic.

## 6. Python implementation

The script demonstrates zero divisors in composite rings, verifies the ring of units, and implements polynomial multiplication in the AES-like quotient ring.

```python
# Educational ring demonstrations

def zero_divisors(n: int) -> list[int]:
    """List nonzero elements of Z modulo n that multiply with another to give zero."""
    return sorted({a for a in range(1, n) for b in range(1, n) if (a * b) % n == 0})

def units(n: int) -> list[int]:
    """List the invertible residues modulo n."""
    from math import gcd
    return [a for a in range(1, n) if gcd(a, n) == 1]

def poly_mul_mod(a: int, b: int, modulus_poly: int, degree: int) -> int:
    """Multiply binary polynomials and reduce modulo modulus_poly."""
    result = 0
    while b:
        if b & 1:
            result ^= a
        a <<= 1
        b >>= 1
    top = modulus_poly.bit_length() - 1
    for shift in range(result.bit_length() - 1, top - 1, -1):
        if result & (1 << shift):
            result ^= modulus_poly << (shift - top)
    return result & ((1 << degree) - 1)

print(zero_divisors(6))          # [2, 3, 4]
print(units(6))                  # [1, 5]
print(zero_divisors(7))          # []
print(poly_mul_mod(0b11, 0b11, 0b101, 2))   # 0, since (x+1)^2 = x^2+1 is a multiple of x^2+1
```

The function `zero_divisors` searches exhaustively, so it is only suitable for small moduli. The AES-style reduction in `poly_mul_mod` repeatedly clears the highest set bit by XORing a shifted copy of the modulus. The final example uses modulus $x^{2}+1$, written `0b101`, and returns 0 because $(x+1)^{2} = x^{2}+1$ in characteristic 2, confirming that this modulus is reducible and the quotient is not a field. All printed outputs follow directly from the worked examples and were verified by running the arithmetic. Dependencies are Python 3.11 standard library only and no installation is required. The code is educational and has no constant-time or input-validation guarantees. No timing testing was performed.

## 7. Cryptographic algorithms that use rings

- RSA operates in $\mathbb{Z}_{pq}$, a ring with zero divisors whose hidden factorisation provides the trapdoor.
- AES uses the polynomial quotient ring $\mathbb{F}_{2}[x]/(0\text{x}11\text{B})$, which is a field because the modulus is irreducible.
- GCM authentication multiplies in $\mathbb{F}_{2^{128}}$, again a field built as a polynomial quotient ring.
- ML-KEM (FIPS 203) and ML-DSA (FIPS 204) compute in rings $\mathbb{Z}_{q}[x]/(x^{n}+1)$ and rely on module-lattice hardness.
- NTRU and other lattice schemes use polynomial rings over small moduli.
- Fully homomorphic encryption schemes use residue number systems built from several coprime ring moduli.
- Hash functions rely on the ring $\mathbb{Z}_{2^{w}}$ for word-wise additions and rotations.

## 8. Common mathematical mistakes

- Assuming every ring has multiplicative inverses. Rings guarantee addition inverses, not multiplication inverses; that is the extra property of a field.
- Claiming $\mathbb{Z}_{n}$ is a field because $n$ is large. Only prime $n$ gives a field.
- Forgetting that a quotient ring is a field only when the modulus is irreducible. A reducible polynomial produces zero divisors.
- Confusing a polynomial with its value at a point. In $\mathbb{F}_{2}[x]$, the polynomials $x^{2}+1$ and $(x+1)^{2}$ are the same because coefficients are modulo 2.
- Applying cancellation in a ring with zero divisors. From $ab = ac$ with $a$ a zero divisor, $b = c$ does not follow.
- Treating matrix multiplication as commutative in ring arguments. Matrix rings are noncommutative and many familiar identities fail.
- Describing FIPS 203 and FIPS 204 as drafts. They are final NIST standards for ML-KEM and ML-DSA respectively.

## 9. Ring homomorphisms and counting zero divisors

A ring homomorphism is a function $f : R \to S$ between rings that preserves addition and multiplication, meaning $f(a+b) = f(a)+f(b)$ and $f(ab) = f(a)f(b)$, and usually satisfies $f(1_R) = 1_S$ for unital rings. Here $R$ and $S$ are rings, $a$ and $b$ are elements of $R$, and $f$ is the structure-preserving map. Reduction modulo $n$ is a homomorphism from $\mathbb{Z}$ to $\mathbb{Z}_{n}$, and the pair of reductions modulo $p$ and $q$ is the homomorphism underlying the Chinese remainder isomorphism in [[Chinese-Remainder-Theorem]]. Homomorphisms matter because they let a computation be moved into a smaller or more convenient ring without changing the algebraic relationships being studied.

Worked example: the map $f : \mathbb{Z}_{6} \to \mathbb{Z}_{3}$ given by $f(x) = x \bmod 3$ is a ring homomorphism. Take $a=4$ and $b=5$. Then $f(a+b) = f(9 \bmod 6 = 3) = 0$, while $f(a)+f(b) = 1 + 2 = 3 \equiv 0 \pmod 3$. For multiplication, $f(ab) = f(20 \bmod 6 = 2) = 2$, while $f(a)f(b) = 1 \cdot 2 = 2$. The map preserves both operations even though it is not injective, because several residues of $\mathbb{Z}_{6}$ collapse onto the same residue of $\mathbb{Z}_{3}$.

Counting zero divisors in $\mathbb{Z}_{n}$. An element $a$ of $\mathbb{Z}_{n}$ is a zero divisor exactly when $1 < \gcd(a,n) < n$, so the number of nonzero zero divisors is $n - \phi(n) - 1$ when $n$ is composite, excluding zero and the $\phi(n)$ units. For $n = 12$, $\phi(12) = 4$, so there are $12 - 4 - 1 = 7$ zero divisors, namely 2, 3, 4, 6, 8, 9, and 10. For a prime $p$, $\phi(p) = p-1$ and the count is $p - (p-1) - 1 = 0$, confirming that prime moduli have no zero divisors. This formula is a useful sanity check when enumerating units for small rings.

Worked example of a quotient ring that fails to be a field: take $\mathbb{F}_{2}[x]/(x^{3}+1)$. The polynomial $x^{3}+1$ factors over $\mathbb{F}_{2}$ as $(x+1)(x^{2}+x+1)$, so it is reducible and the quotient is a ring with zero divisors. Let $u$ be the class of $x+1$ and $v$ the class of $x^{2}+x+1$ in the quotient. Neither is zero because neither polynomial is a multiple of $x^{3}+1$, but their product is $x^{3}+1 \equiv 0$, so $uv = 0$. This is the polynomial analogue of $2 \cdot 3 \equiv 0 \pmod 6$ and explains why an arbitrary reduction polynomial cannot be used for AES: inversion would fail for some bytes.

Worked example of a quotient that does succeed: $\mathbb{F}_{2}[x]/(x^{3}+x+1)$ uses an irreducible cubic, so the quotient has $2^{3} = 8$ elements and is the field $\mathbb{F}_{8}$. Every nonzero element has an inverse, found with the polynomial extended Euclidean algorithm from [[Polynomials-over-Finite-Fields]]. Comparing the two examples makes the design rule concrete: irreducibility of the modulus is the single property that separates a field from a ring with zero divisors.

Characteristic of a ring. Besides the zero and identity elements, every ring has a characteristic defined as the smallest positive integer $c$ with $c \cdot 1 = 0$, or zero if no such integer exists. The rings $\mathbb{Z}_{n}$ have characteristic $n$, while the polynomial ring $\mathbb{F}_{2}[x]$ has characteristic 2 because adding any element to itself gives zero. The characteristic determines which coefficient arithmetic is available: in characteristic 2, the identity $a+a=0$ holds for every element, which is why binary field arithmetic uses XOR for both addition and subtraction. A ring of characteristic 0 contains a copy of the integers, as $\mathbb{Z}$ and $\mathbb{Q}$ do. Knowing the characteristic is often the quickest way to decide whether an algebraic identity from ordinary arithmetic survives in a cryptographic ring.

## 11. Where to go next

[[Fields]] adds inverses for multiplication and states exactly what is lost when moving from a ring to a field. [[Polynomials-over-Finite-Fields]] explains irreducibility, and [[Finite-Fields]] shows how the quotient construction produces the AES and ECC fields.

## References

- [Handbook of Applied Cryptography, Chapter 2](https://cacr.uwaterloo.ca/hac/) — Menezes, A. J., van Oorschot, P. C., and Vanstone, S. A., CRC Press, 1996. Accessed 2026-11-24.
- [A Computational Introduction to Number Theory and Algebra, Chapter 5](https://shoup.net/ntb/) — Shoup, V., Cambridge University Press, 2nd edition, 2008. Accessed 2026-11-24.
- [Contemporary Abstract Algebra](https://www.cengage.com/) — Gallian, J. A., Cengage Learning, 10th edition, 2021. Accessed 2026-11-24.
- [NIST FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf) — NIST, 2024. Accessed 2026-11-24.
- [NIST FIPS 204: Module-Lattice-Based Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf) — NIST, 2024. Accessed 2026-11-24.
- [NIST FIPS 197: Advanced Encryption Standard, Section 5.2](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — NIST, 2001. Accessed 2026-11-24.
