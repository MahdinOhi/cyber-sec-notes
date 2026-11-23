---
title: Fields
aliases:
  - Field Theory
  - Division Rings
tags:
  - cryptography
  - mathematics
  - abstract-algebra
  - fields
type: math
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Fields

> [!info]+ Key idea
>
> A field is a ring in which every nonzero element has a multiplicative inverse, so addition, subtraction, multiplication, and division all work without exceptions. The integers modulo a prime and the 256-element field used by AES are fields, while the integers modulo a composite RSA modulus are not.

## 1. Definition

A field is a set $F$ with two operations, addition $+$ and multiplication $\cdot$, such that the following hold.

- $(F, +)$ is an abelian group with additive identity 0.
- The nonzero elements $F \setminus \{0\}$ form an abelian group under multiplication with multiplicative identity 1.
- Multiplication distributes over addition: $a(b+c) = ab + ac$ and $(a+b)c = ac + bc$.

Here $F$ is the field, $0$ is the additive identity, $1$ is the multiplicative identity with $1 \ne 0$, and $a$, $b$, and $c$ are arbitrary elements. The phrase "the nonzero elements form an abelian group" is the key addition to [[Rings]]: it means every nonzero element has an inverse and multiplication is commutative. If multiplication is not commutative the structure is called a division ring; cryptographic constructions almost always use commutative fields.

From the axioms it follows that a field has no zero divisors, so $ab = 0$ implies $a = 0$ or $b = 0$, and cancellation is valid for any nonzero factor. These are exactly the properties that make field arithmetic predictable and that make finite fields attractive for cryptographic design; see [[Finite-Fields]].

## 2. Examples and non-examples

| Set | Field? | Reason |
|---|---|---|
| Rational numbers $\mathbb{Q}$ | Yes | Every nonzero rational has a reciprocal |
| Real numbers $\mathbb{R}$ | Yes | Standard arithmetic satisfies all axioms |
| Complex numbers $\mathbb{C}$ | Yes | Every nonzero complex number has an inverse |
| Integers $\mathbb{Z}$ | No | Most integers lack integer reciprocals |
| $\mathbb{Z}_{p}$ for prime $p$ | Yes | Every nonzero residue is invertible |
| $\mathbb{Z}_{n}$ for composite $n$ | No | Zero divisors such as $2 \cdot 3 \equiv 0 \pmod{6}$ |
| $\mathbb{F}_{2}[x]/(x^{2}+1)$ over $\mathbb{F}_{2}$ | No | $x^{2}+1 = (x+1)^{2}$ is reducible |
| $\mathbb{F}_{2}[x]/(x^{2}+x+1)$ over $\mathbb{F}_{2}$ | Yes | $x^{2}+x+1$ is irreducible over $\mathbb{F}_{2}$ |
| $\mathbb{F}_{2}[x]/(0\text{x}11\text{B})$ | Yes | The AES polynomial is irreducible |

The table highlights a recurring design rule: to build a finite field from polynomials, the reduction polynomial must be irreducible. [[Polynomials-over-Finite-Fields]] explains how irreducibility is tested.

## 3. Characteristic and prime subfields

The characteristic of a field is the smallest positive integer $c$ such that adding the multiplicative identity to itself $c$ times gives zero, meaning $c \cdot 1 = 0$. If no such integer exists, the characteristic is zero. Fields of characteristic zero contain a copy of $\mathbb{Q}$, while fields of prime characteristic $p$ contain a copy of $\mathbb{F}_{p}$, called the prime subfield.

Worked example: in $\mathbb{F}_{7}$, adding 1 seven times gives $7 \bmod 7 = 0$, so the characteristic is 7. In $\mathbb{F}_{2^{8}}$ the characteristic is 2 because $1 + 1 = 0$, even though the field has 256 elements. This is why addition in the AES field is XOR.

A field extension $E$ of a field $F$, written $E/F$, is a field $E$ containing $F$ as a subfield. The degree of the extension, written $[E:F]$, is the dimension of $E$ as a vector space over $F$. For $\mathbb{F}_{2^{8}}/\mathbb{F}_{2}$ the degree is 8, because each element can be written uniquely as a linear combination of the basis elements $1, x, x^{2}, \ldots, x^{7}$ with coefficients in $\mathbb{F}_{2}$. This is exactly the byte representation used by AES.

The tower diagram below shows the extension relationships.

```mermaid
flowchart TD
    F2["Base field F 2 with elements 0 and 1"] --> F4["F 4 of degree two over F 2"]
    F2 --> F256["F 256 of degree eight over F 2"]
    F4 --> F256
    FP["Prime field F p with p elements"] --> ECP["Elliptic curve group over F p"]
    F256 --> AES["AES S-box and MixColumns"]
    ECP --> ECDH["Elliptic curve Diffie-Hellman and ECDSA"]
```

The diagram shows that the AES field can be viewed either as a direct eighth-degree extension of $\mathbb{F}_{2}$ or as a fourth-degree extension of $\mathbb{F}_{4}$. Implementations sometimes use the tower view, called a tower field, because inversion in small subfields is cheaper; this is an optimisation technique rather than a different field.

## 4. Worked example: constructing F(4)

Let us build the field with four elements from scratch. Start with $\mathbb{F}_{2} = \{0,1\}$ and choose the polynomial $m(x) = x^{2} + x + 1$. It is irreducible over $\mathbb{F}_{2}$ because evaluating it at 0 gives 1 and at 1 gives $1+1+1 = 1 \bmod 2$, so it has no root and, being degree 2, no factor.

The elements of $F = \mathbb{F}_{2}[x]/(m(x))$ are the polynomials of degree less than 2, namely $0$, $1$, $x$, and $x+1$. Addition is coefficientwise XOR. For example, $x + (x+1) = 1$ because $x + x = 0$ in characteristic 2.

Multiplication uses $x^{2} \equiv x + 1$, which follows from $x^{2} + x + 1 = 0$ rearranged in characteristic 2, where subtraction equals addition. Compute $x \cdot (x+1) = x^{2} + x \equiv (x+1) + x = 1$. Therefore $x$ and $x+1$ are inverses of each other. The full multiplication table is:

| $\cdot$ | 0 | 1 | $x$ | $x+1$ |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | $x$ | $x+1$ |
| $x$ | 0 | $x$ | $x+1$ | 1 |
| $x+1$ | 0 | $x+1$ | 1 | $x$ |

Every nonzero element appears in each nonzero row and column, confirming that the nonzero elements form a multiplicative group of order 3, which is cyclic with generator $x$.

Worked example in $\mathbb{F}_{256}$ relevant to AES: the inverse of $0\text{x}53$ is $0\text{x}\text{CA}$, so $0\text{x}53 \cdot 0\text{x}\text{CA} \equiv 1$ modulo $0\text{x}11\text{B}$. The S-box then applies an affine transformation to that inverse. These are published values from the AES field arithmetic and are not secrets.

## 5. Ordinary arithmetic versus field arithmetic

In ordinary rational arithmetic, dividing by a nonzero number always works but the result may be a fraction outside the integers. In a finite field, dividing by a nonzero element always works and the result is another element of the same finite set. For example, in $\mathbb{F}_{7}$ the quotient $3/4$ means $3 \cdot 4^{-1}$, and since $4^{-1} = 2$ because $4 \cdot 2 = 8 \equiv 1$, we get $3/4 = 6$ in $\mathbb{F}_{7}$, with no fraction anywhere.

The contrast with rings is equally important. In a ring, division can fail for zero divisors; in a field it never fails for a nonzero divisor. This is why RSA computations that require inverses are defined modulo $\phi(n)$ or modulo the prime factors rather than modulo the composite $n$ alone, and why AES insists on an irreducible reduction polynomial.

A third contrast concerns size. Infinite fields such as $\mathbb{Q}$ have unbounded elements, while finite fields have exactly $p^{k}$ elements and every operation returns a value in that set. That boundedness is what allows a 128-bit AES block to be treated as a fixed vector of field elements with no growth.

## 6. Python implementation

The script implements arithmetic in the four-element field $\mathbb{F}_{4}$ using bit pairs to represent polynomials, then verifies every nonzero element has an inverse.

```python
# Educational arithmetic in the field with four elements

# Bit pair interpretation: 0=zero, 1=one, 2=x, 3=x+1
MODULUS = 0b111  # x^2 + x + 1

def field_add(a: int, b: int) -> int:
    """Add two elements of F4 using XOR."""
    return a ^ b

def poly_mul_reduced(a: int, b: int) -> int:
    """Multiply two F4 elements and reduce modulo x^2 + x + 1."""
    result = 0
    while b:
        if b & 1:
            result ^= a
        a <<= 1
        b >>= 1
    while result.bit_length() > 2:
        shift = result.bit_length() - 3
        result ^= MODULUS << shift
    return result & 0b11

ELEMENTS = [0, 1, 2, 3]
print("addition table")
for a in ELEMENTS:
    print([field_add(a, b) for b in ELEMENTS])
print("inverse of x is", next(b for b in ELEMENTS if poly_mul_reduced(2, b) == 1))
print("inverse of x+1 is", next(b for b in ELEMENTS if poly_mul_reduced(3, b) == 1))
print("all nonzero invertible", all(any(poly_mul_reduced(a, b) == 1 for b in ELEMENTS) for a in ELEMENTS[1:]))
```

The reduction loop clears bits above degree 1 by XORing a shifted copy of $x^{2}+x+1$, which is valid because $x^{2} \equiv x+1$ modulo that polynomial. Dependencies are Python 3.11 standard library only and no installation is required. The expected results are that `inverse of x is 3`, `inverse of x+1 is 2`, and `all nonzero invertible True`, matching the multiplication table above. The addition table rows should each be a permutation of the four elements. This code is educational and performs no constant-time operations or input validation. No timing testing was performed.

## 7. Cryptographic algorithms that use fields

- AES uses $\mathbb{F}_{2^{8}}$ with reduction polynomial $0\text{x}11\text{B}$ for its S-box inversion and MixColumns arithmetic; see FIPS 197.
- Elliptic curve cryptography over prime fields uses $\mathbb{F}_{p}$ for coordinates, with $p$ a large prime; examples include curve25519 and NIST P-256.
- Elliptic curve cryptography over binary fields uses $\mathbb{F}_{2^{m}}$ with polynomial or normal basis representation.
- Finite-field Diffie-Hellman and DSA use the multiplicative group of $\mathbb{F}_{p}^{*}$.
- GCM uses $\mathbb{F}_{2^{128}}$ for GHASH multiplication, with reduction polynomial $x^{128} + x^{7} + x^{2} + x + 1$.
- Reed-Solomon error correction and Shamir secret sharing evaluate polynomials over finite fields.
- Pairing-based cryptography uses extension fields $\mathbb{F}_{p^{k}}$ for $k$ typically between 6 and 24.

## 8. Common mathematical mistakes

- Calling $\mathbb{Z}_{n}$ a field when $n$ is composite. It has zero divisors and is only a ring.
- Assuming a quotient polynomial ring is a field for any modulus. Irreducibility of the modulus is required.
- Writing the AES reduction polynomial as $0\text{x}11\text{D}$ or another value. The standard specifies $0\text{x}11\text{B}$.
- Using ordinary XOR to invert a byte modulo 256 instead of polynomial inversion modulo $0\text{x}11\text{B}$. These are different structures.
- Confusing the field characteristic with the field size. $\mathbb{F}_{2^{8}}$ has characteristic 2 and 256 elements.
- Treating the group of curve points as a field. The coordinates lie in a field, while the points form an abelian group.
- Assuming every finite field has a unique representation. Fields of the same order are isomorphic, but different bases and reduction polynomials give different encodings.

## 9. A second worked construction: the field with eight elements

Build $\mathbb{F}_{8}$ as $\mathbb{F}_{2}[x]/(x^{3}+x+1)$. The polynomial $m(x) = x^{3}+x+1$ has no root in $\mathbb{F}_{2}$ because $m(0)=1$ and $m(1)=1+1+1=1$, and a cubic with no root is irreducible. The eight elements are the polynomials of degree at most 2: 0, 1, $x$, $x+1$, $x^{2}$, $x^{2}+1$, $x^{2}+x$, and $x^{2}+x+1$. Addition is XOR of coefficient triples.

Multiplication uses the relation $x^{3} = x+1$, obtained from $x^{3}+x+1=0$ by adding $x+1$ to both sides in characteristic 2. Worked example: compute $x^{2} \cdot (x+1) = x^{3}+x^{2} \equiv (x+1) + x^{2} = x^{2}+x+1$. To invert $x+1$, divide $m(x) = x^{3}+x+1$ by $x+1$. The first quotient term is $x^{2}$, giving $x^{3}+x^{2}$ and remainder $x^{2}+x+1$; the next quotient term is $x$, giving $x^{2}+x$ and remainder 1. Hence the full quotient is $x^{2}+x$ and

\[ x^{3}+x+1 = (x^{2}+x)(x+1) + 1 \]

where all coefficient arithmetic is in $\mathbb{F}_{2}$, so subtraction equals addition. Rearranging gives $1 = (x^{3}+x+1) + (x^{2}+x)(x+1)$, and the term containing $m(x)$ vanishes on reduction, so the inverse of $x+1$ is $x^{2}+x$. Check: $(x+1)(x^{2}+x) = x^{3}+x^{2}+x^{2}+x = x^{3}+x \equiv (x+1)+x = 1$. The inverse is correct, confirming that the quotient is a field.

This construction generalises directly to $\mathbb{F}_{2^{8}}$: replace $m(x)$ by the AES polynomial $x^{8}+x^{4}+x^{3}+x+1$ and work with bytes instead of three-bit strings. The only differences are the degree and the irreducible polynomial; the algebraic ideas are unchanged.

## 10. Algebraic closures and why cryptographers avoid infinities

Every field $F$ has an algebraic closure $\overline{F}$, a field containing $F$ in which every nonconstant polynomial with coefficients in $F$ has a root. The algebraic closure of $\mathbb{F}_{p}$ contains $\mathbb{F}_{p^{k}}$ for every positive $k$, so it is infinite even though each finite subfield is small. Algebraic closures are indispensable for proving general theorems about polynomial factorisation and are used in the design and analysis of pairing-based cryptography, where extension fields of large degree arise naturally.

Cryptographic implementations, however, must work in a concrete finite field with a fixed representation. An infinite algebraic closure cannot be stored or transmitted, and arithmetic in a large extension field is slower than in a base field. Designers therefore choose the smallest field that supports the required group structure and security level: $\mathbb{F}_{2^{8}}$ for a byte-oriented S-box, $\mathbb{F}_{p}$ with a 256-bit prime for elliptic curves, and $\mathbb{F}_{p^{k}}$ with moderate $k$ for pairings. Choosing a larger field than necessary increases bandwidth and attack surface without improving the underlying hardness assumption.

Another practical consideration is representation. Two isomorphic fields can have very different implementation costs: polynomial basis arithmetic uses shifts and XOR, while normal basis arithmetic makes squaring cheap but multiplication more involved. AES specifies a polynomial basis and a fixed irreducible polynomial so that all implementations produce identical bytes. Interoperability depends on fixing these choices in the standard, not merely on agreeing to use "the field with 256 elements".

Hardware and software trade-offs. Addition in $\mathbb{F}_{2^{8}}$ is a single XOR instruction, and multiplication by $x$ is a shift plus a conditional XOR, which is why AES is efficient even on small processors. Inversion is the expensive operation, so implementations either store the published 256-entry S-box table or use a tower-field formula that reduces the problem to inversion in $\mathbb{F}_{4}$ and $\mathbb{F}_{16}$. Table-based implementations are fast but can leak through cache timing unless carefully masked; arithmetic implementations using the tower avoid data-dependent memory access but need more instructions. For prime fields, inversion by extended Euclid involves branches on secret data, whereas Fermat-based inversion with a fixed exponent can be written in constant time. These engineering choices do not change the underlying field but dramatically affect side-channel resistance, so a design must be evaluated in the exact representation and on the exact platform where it will run. The mathematics tells you what is computable; the implementation tells you what is safe.

## 12. Where to go next

[[Finite-Fields]] develops the AES and ECC use cases in full, and [[Polynomials-over-Finite-Fields]] explains irreducibility and the Euclidean algorithm for polynomials. [[Groups]] supplies the multiplicative group structure used in the definition.

## References

- [Handbook of Applied Cryptography, Chapter 4](https://cacr.uwaterloo.ca/hac/) — Menezes, A. J., van Oorschot, P. C., and Vanstone, S. A., CRC Press, 1996. Accessed 2026-11-24.
- [A Computational Introduction to Number Theory and Algebra, Chapter 5](https://shoup.net/ntb/) — Shoup, V., Cambridge University Press, 2nd edition, 2008. Accessed 2026-11-24.
- [Contemporary Abstract Algebra](https://www.cengage.com/) — Gallian, J. A., Cengage Learning, 10th edition, 2021. Accessed 2026-11-24.
- [NIST FIPS 197: Advanced Encryption Standard, Section 5.2](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — NIST, 2001. Accessed 2026-11-24.
- [Guide to Elliptic Curve Cryptography](https://link.springer.com/book/10.1007/b97644) — Hankerson, D., Menezes, A. J., and Vanstone, S. A., Springer, 2004. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — IETF, 2008. Accessed 2026-11-24.
