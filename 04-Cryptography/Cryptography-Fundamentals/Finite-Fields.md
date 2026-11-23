---
title: Finite Fields
aliases:
  - Galois Fields
  - GF(p^k)
tags:
  - cryptography
  - mathematics
  - abstract-algebra
  - finite-fields
type: math
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Finite Fields

> [!info]+ Key idea
>
> A finite field is a finite set in which addition, subtraction, multiplication, and division by any nonzero element all behave exactly as expected. AES uses the field with $2^{8}$ elements to define its S-box and MixColumns step, while elliptic curve cryptography uses prime fields and binary fields to define curve arithmetic, making finite fields the single most important algebraic structure in modern cryptography.

## 1. Definition and classification

A field is a set $F$ with two operations, addition and multiplication, satisfying the field axioms listed in [[Fields]]: both operations are commutative and associative, multiplication distributes over addition, there are additive and multiplicative identities, every element has an additive inverse, and every nonzero element has a multiplicative inverse. A finite field is a field with finitely many elements; the number of elements is called the order of the field.

The classification theorem for finite fields is remarkably clean. A finite field of order $q$ exists if and only if $q$ is a power of a prime, so $q = p^{k}$ for some prime $p$ and positive integer $k$. Moreover, any two finite fields of the same order are isomorphic, meaning they have identical algebraic structure and differ only in the names of their elements. Consequently we may speak of "the" field of order $q$, written $\mathbb{F}_{q}$ or $\operatorname{GF}(q)$.

When $k = 1$, the field is the prime field $\mathbb{F}_{p}$, which is just the integers modulo $p$ with addition and multiplication defined in [[Modular-Arithmetic]]. When $k > 1$, the field is an extension field constructed with polynomials; see [[Polynomials-over-Finite-Fields]]. The prime $p$ is called the characteristic of the field, because adding any element to itself $p$ times gives zero.

The following diagram shows the family tree and the two cryptographic branches.

```mermaid
flowchart TD
    F["Finite fields GF p to the power k"] --> PRIME["Prime fields GF p with k equals one"]
    F --> EXT["Extension fields GF p to the power k with k greater than one"]
    PRIME --> P256["Prime field used by NIST P-256 and curve25519"]
    EXT --> GF28["GF 2 to the power eight used by AES"]
    GF28 --> SBOX["S-box inversion and MixColumns multiplication"]
    P256 --> ECC["Elliptic curve point arithmetic and ECDH"]
```

The diagram makes the central point visible: AES and ECC use the same abstract structure but different members of the family. AES needs a field with 256 elements so that each field element is exactly one byte. ECC usually needs a very large prime field so that discrete logarithms are hard.

## 2. Prime fields and extension fields

In $\mathbb{F}_{p}$, the elements are the residues $0, 1, \ldots, p-1$, addition and multiplication are performed modulo $p$, and every nonzero element has an inverse by [[Fermats-Little-Theorem]] or [[Extended-Euclidean-Algorithm]].

Worked example in $\mathbb{F}_{7}$: compute $5 + 4$ and $5 \cdot 4$. Addition gives $9 \bmod 7 = 2$. Multiplication gives $20 \bmod 7 = 6$. The inverse of 5 is 3 because $5 \cdot 3 = 15 \equiv 1 \pmod{7}$, so $5 / 4$ means $5 \cdot 4^{-1}$; since $4 \cdot 2 = 8 \equiv 1$, we get $5/4 = 5 \cdot 2 = 10 \equiv 3 \pmod{7}$. These are the same computations as in [[Modular-Arithmetic]], now interpreted as field operations.

An extension field $\mathbb{F}_{p^{k}}$ is constructed by choosing an irreducible polynomial $m(x)$ of degree $k$ over $\mathbb{F}_{p}$ and defining the field elements to be polynomials of degree less than $k$ with coefficients in $\mathbb{F}_{p}$. Addition is coefficientwise modulo $p$, and multiplication is polynomial multiplication followed by reduction modulo $m(x)$. Irreducibility, defined in [[Polynomials-over-Finite-Fields]], guarantees that every nonzero polynomial has an inverse.

## 3. Why AES uses GF(2^8)

AES operates on bytes, and a byte has exactly $2^{8} = 256$ possible values. Choosing the field $\mathbb{F}_{2^{8}}$ gives a perfect match: each byte is one field element, so no packing or wasted states are needed. The field has characteristic 2, meaning $1 + 1 = 0$, so addition of field elements is exactly bitwise XOR. This makes addition fast in both hardware and software.

AES represents a byte $b_{7}b_{6}\ldots b_{0}$ as the polynomial

\[ a(x) = \sum_{i=0}^{7} b_i x^{i} \]

where $b_i \in \{0,1\}$ is bit $i$ of the byte and $x^{i}$ is the monomial of degree $i$. Multiplication uses carryless polynomial multiplication and reduces modulo the irreducible polynomial

\[ m(x) = x^{8} + x^{4} + x^{3} + x + 1 \]

whose coefficient bits are 1 0001 1011, written $0\text{x}11\text{B}$ in hexadecimal. FIPS 197 specifies this polynomial in Section 5.2.

The S-box is built from the multiplicative inverse in this field: for each nonzero byte $a$, compute $a^{-1}$ modulo $m(x)$, then apply an affine transformation over $\mathbb{F}_{2}$; zero maps to a specified constant. Inversion is highly nonlinear, which is exactly what a substitution layer needs to resist linear and differential cryptanalysis. The inverse of the byte $0\text{x}53$ is $0\text{x}\text{CA}$, a published illustration from the AES standard's field arithmetic.

MixColumns multiplies each column of the AES state by a fixed polynomial $03 x^{3} + 01 x^{2} + 01 x + 02$ modulo $x^{4} + 1$ over $\mathbb{F}_{2^{8}}$. The multiplications by $01$, $02$, and $03$ are cheap: multiplying by $02$ is the xtime operation, defined as a left shift with a conditional XOR of $0\text{x}1\text{B}$ when the high bit is set, and multiplying by $03$ is xtime followed by XOR with the original byte. No general-purpose multiplication is required.

Worked example of field multiplication: compute $0\text{x}57 \cdot 0\text{x}83$ in $\mathbb{F}_{2^{8}}$. Write $0\text{x}83 = 10000011_{2}$, which has bits 0, 1, and 7 set, so the product is $a \cdot (1 \oplus x \oplus x^{7})$ where $a = 0\text{x}57$. Compute the xtime chain by repeated shifting with reduction:

- $\operatorname{xtime}(0\text{x}57) = 0\text{x}\text{AE}$
- $\operatorname{xtime}^{2}(0\text{x}57) = 0\text{x}47$
- $\operatorname{xtime}^{3}(0\text{x}57) = 0\text{x}8\text{E}$
- $\operatorname{xtime}^{4}(0\text{x}57) = 0\text{x}07$
- $\operatorname{xtime}^{5}(0\text{x}57) = 0\text{x}0\text{E}$
- $\operatorname{xtime}^{6}(0\text{x}57) = 0\text{x}1\text{C}$
- $\operatorname{xtime}^{7}(0\text{x}57) = 0\text{x}38$

Add the selected terms with XOR: $0\text{x}57 \oplus 0\text{x}\text{AE} \oplus 0\text{x}38 = 0\text{x}\text{C}1$. Therefore $0\text{x}57 \cdot 0\text{x}83 = 0\text{x}\text{C}1$ in the AES field. This is a standard illustrative vector, verified by the step-by-step computation above; it is not a key or secret value.

## 4. Why finite fields matter for elliptic curve cryptography

An elliptic curve over a field $\mathbb{F}$ is defined by an equation such as

\[ y^{2} = x^{3} + a x + b \]

where $x$ and $y$ are field elements called coordinates, and $a$ and $b$ are fixed field elements chosen so that the right-hand side has no repeated roots, equivalently $4a^{3} + 27b^{2} \ne 0$ in $\mathbb{F}$. When the field is $\mathbb{F}_{p}$ with $p$ a large prime, all coordinate arithmetic is modular integer arithmetic; when the field is $\mathbb{F}_{2^{m}}$, coordinate arithmetic uses the carryless operations described above.

Finite fields matter here for four reasons.

- They give exact arithmetic. There is no rounding, so a point computed by one implementation is identical to the same point computed by another, which is essential for interoperability of signatures and key agreement.
- They keep values bounded. Every coordinate fits in a fixed number of bits, which makes keys compact and arithmetic predictable in time and memory.
- They guarantee inverses. Point addition over prime fields requires inverting $x_2 - x_1$, which is possible for every nonzero difference because $\mathbb{F}_{p}$ is a field. If the modulus were composite, the difference could be a zero divisor and addition would fail.
- They support a finite abelian group of points. The set of curve points plus a point at infinity forms a group, so scalar multiplication is well defined and the discrete logarithm problem is available as a hardness assumption; see [[Groups]].

Curve25519 uses the prime field $\mathbb{F}_{p}$ with $p = 2^{255} - 19$, chosen because its special form makes reduction very fast while keeping the field large enough for security. NIST P-256 uses a prime defined by a particular 256-bit polynomial. Some standardised curves use binary fields $\mathbb{F}_{2^{m}}$, where inversion and multiplication use shifts and XOR. In every case the security rests on the group of points over the field, not on the field alone; a large field with a weak curve group is still insecure.

## 5. Ordinary arithmetic versus finite-field arithmetic

The table below contrasts the two settings explicitly.

| Property | Ordinary rational arithmetic | Finite field $\mathbb{F}_{q}$ |
|---|---|---|
| Number of elements | Infinite | Exactly $q$ |
| Example of $1+1$ | 2 | 0 when the characteristic is 2 |
| Size of results | Grows with computation | Always bounded by the field |
| Inverses | Exists for every nonzero rational | Exists for every nonzero element |
| Rounding | Exact in rationals but finite in floating point | Always exact |
| Reduction step | None | Modulo a prime or an irreducible polynomial |
| Suitability for hardware | Variable | Fixed width and predictable |

The characteristic-2 row is the one that surprises beginners most. In $\mathbb{F}_{2^{8}}$, adding a byte to itself gives zero, and subtraction is the same operation as addition. This is not a bug; it follows from $1 + 1 = 0$, so $a + a = a(1+1) = 0$ for every element $a$.

The same contrast explains why finite fields are chosen over integer arithmetic for AES. Integer multiplication produces carries that couple neighbouring bit positions in a way that is hard to analyse and uneven in hardware. Field multiplication in $\mathbb{F}_{2^{8}}$ has no carries, spreads bits in a structured way, and has a well-developed theory of nonlinearity that lets designers argue about resistance to cryptanalysis.

## 6. Python implementation

The script implements addition, xtime multiplication, general field multiplication, and inversion in $\mathbb{F}_{2^{8}}$ using the AES reduction polynomial. The inversion routine uses the extended Euclidean algorithm for polynomials, mirroring the integer version in [[Extended-Euclidean-Algorithm]].

```python
# Educational arithmetic in GF(2^8) using the AES reduction polynomial

AES_MODULUS = 0x11B  # x^8 + x^4 + x^3 + x + 1

def field_add(a: int, b: int) -> int:
    """Add two field elements, which is bitwise XOR in characteristic two."""
    return a ^ b

def xtime(a: int) -> int:
    """Multiply by the field element x, reducing with the AES polynomial."""
    shifted = (a << 1) & 0xFF
    return shifted ^ 0x1B if a & 0x80 else shifted

def field_multiply(a: int, b: int) -> int:
    """Multiply two field elements by carryless shift and add."""
    result = 0
    x, y = a & 0xFF, b & 0xFF
    while y:
        if y & 1:
            result ^= x
        x = xtime(x)
        y >>= 1
    return result

def polynomial_divmod(dividend: int, divisor: int) -> tuple[int, int]:
    """Divide binary polynomials represented as integers, returning quotient and remainder."""
    quotient = 0
    remainder = dividend
    divisor_degree = divisor.bit_length() - 1
    while remainder.bit_length() - 1 >= divisor_degree and remainder:
        shift = remainder.bit_length() - divisor.bit_length()
        quotient ^= 1 << shift
        remainder ^= divisor << shift
    return quotient, remainder

def field_inverse(a: int) -> int:
    """Return the inverse of a nonzero byte using polynomial extended Euclid."""
    if a == 0:
        raise ValueError("Zero has no inverse")
    old_r, r = AES_MODULUS, a
    old_s, s = 0, 1
    while r:
        quotient, remainder = polynomial_divmod(old_r, r)
        old_r, r = r, remainder
        old_s, s = s, old_s ^ polynomial_multiply(quotient, s)
    if old_r != 1:
        raise ValueError("Reduction polynomial was not irreducible")
    return old_s & 0xFF

def polynomial_multiply(a: int, b: int) -> int:
    """Carryless multiplication of two binary polynomials."""
    result = 0
    while b:
        if b & 1:
            result ^= a
        a <<= 1
        b >>= 1
    return result

print(hex(field_multiply(0x57, 0x83)))   # 0xc1
print(hex(field_inverse(0x53)))          # 0xca
print(hex(field_multiply(0x53, 0xca)))   # 0x1
print(field_add(0x0F, 0x0F))             # 0
```

The `xtime` function shifts left by one bit and, when the original high bit was set, XORs the low byte with $0\text{x}1\text{B}$, which implements reduction by $x^{8} \equiv x^{4}+x^{3}+x+1$. The inversion routine maintains polynomial Bezout coefficients with XOR in place of integer subtraction, because over $\mathbb{F}_{2}$ subtraction and addition are the same operation. Dependencies are Python 3.11 standard library only and no installation is required. The three illustrative outputs are the standard field examples discussed above and are verified by the code's own multiplication check. The implementation is educational, uses branch-dependent operations, and must not be used where timing leaks matter; production AES uses constant-time table or AES-NI implementations. No timing testing was performed.

## 7. Cryptographic algorithms that use finite fields

- AES uses $\mathbb{F}_{2^{8}}$ for SubBytes inversion and MixColumns multiplication, and $\mathbb{F}_{2}$ coefficients for its affine transformation; see FIPS 197.
- ECDH and ECDSA operate on groups of points over $\mathbb{F}_{p}$ or $\mathbb{F}_{2^{m}}$; examples include NIST P-256, curve25519, and secp256k1.
- Finite-field Diffie-Hellman works in the multiplicative group of $\mathbb{F}_{p}^{*}$.
- DSA works in a prime-order subgroup of $\mathbb{F}_{p}^{*}$.
- GCM mode represents authentication tags as polynomials over $\mathbb{F}_{2^{128}}$ and computes GHASH with carryless multiplication.
- Polynomial commitments, Reed-Solomon codes, and some secret-sharing schemes evaluate polynomials over finite fields.

## 8. Common mathematical mistakes

- Confusing $\mathbb{F}_{256}$ with the integers modulo 256. The latter is not a field because it has zero divisors; the former is a field built from binary polynomials.
- Using integer addition instead of XOR in characteristic 2. In $\mathbb{F}_{2^{8}}$, $0\text{x}57 + 0\text{x}57 = 0$, not $0\text{x}\text{AE}$.
- Choosing a reducible reduction polynomial. If $m(x)$ factors, some nonzero elements have no inverse and the structure is a ring, not a field.
- Reducing with the wrong constant. AES uses $0\text{x}11\text{B}$, not $0\text{x}11\text{D}$ or another polynomial.
- Applying Fermat's little theorem with exponent $q-2$ in a non-prime field. In $\mathbb{F}_{2^{8}}$ the multiplicative group has order 255, so exponent 253 would be needed, but the extended Euclidean method is clearer.
- Assuming the field guarantees security. AES and ECC are secure because of their overall construction and parameter choices, not merely because they use fields.
- Forgetting that elliptic curve coordinates are field elements while scalar multipliers live in the integer group of the curve order; the two moduli are different.

## 9. Subfields and the Frobenius map

Finite fields have a rigid subfield structure: $\mathbb{F}_{p^{d}}$ is a subfield of $\mathbb{F}_{p^{k}}$ if and only if $d$ divides $k$. For the AES field $\mathbb{F}_{2^{8}}$, the divisors of 8 are 1, 2, 4, and 8, so its proper subfields are $\mathbb{F}_{2}$, $\mathbb{F}_{4}$, and $\mathbb{F}_{16}$. This is why some implementations use a tower representation, building $\mathbb{F}_{2^{8}}$ as a degree-4 extension of $\mathbb{F}_{4}$ or a degree-2 extension of $\mathbb{F}_{16}$: inversion in the smaller field is cheaper, and the result is lifted back to the larger field.

The Frobenius map is the function

\[ \sigma(a) = a^{p} \]

where $a$ is an element of $\mathbb{F}_{p^{k}}$, $p$ is the characteristic, and $\sigma$ is called the Frobenius automorphism. In characteristic 2 it is the squaring map $a \mapsto a^{2}$. It preserves both addition and multiplication because $(a+b)^{p} = a^{p} + b^{p}$ when the binomial coefficients $\binom{p}{i}$ vanish modulo $p$ for $0 < i < p$. Its fixpoints are exactly the elements of the prime subfield $\mathbb{F}_{p}$. Repeated application gives $a^{p^{k}} = a$ for every element of $\mathbb{F}_{p^{k}}$, a fact used in irreducibility tests for polynomials and in the design of some S-boxes.

Worked example: in $\mathbb{F}_{4}$ from [[Fields]], let $\omega$ be a root of $x^{2}+x+1$. Then $\omega^{2} = \omega + 1$, and $\omega^{4} = (\omega+1)^{2} = \omega^{2} + 1 = \omega$, confirming that $\omega^{2^{2}} = \omega$ for every element of $\mathbb{F}_{4}$. The map $\omega \mapsto \omega^{2}$ swaps $\omega$ and $\omega+1$ while fixing 0 and 1, which is the nonidentity element of the Galois group of $\mathbb{F}_{4}$ over $\mathbb{F}_{2}$.

## 10. Where to go next

[[Fields]] states the axioms used here, [[Polynomials-over-Finite-Fields]] explains irreducibility and polynomial arithmetic in detail, and [[Groups]] covers the point groups of elliptic curves and the unit groups of prime fields.

## References

- [NIST FIPS 197: Advanced Encryption Standard, Section 5.2](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — NIST, 2001. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 4 and Chapter 14](https://cacr.uwaterloo.ca/hac/) — Menezes, A. J., van Oorschot, P. C., and Vanstone, S. A., CRC Press, 1996. Accessed 2026-11-24.
- [Guide to Elliptic Curve Cryptography](https://link.springer.com/book/10.1007/b97644) — Hankerson, D., Menezes, A. J., and Vanstone, S. A., Springer, 2004. Accessed 2026-11-24.
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF, 2016. Accessed 2026-11-24.
- [NIST SP 800-56A Revision 3: Recommendation for Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Ar3.pdf) — NIST, 2018. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — IETF, 2008. Accessed 2026-11-24.
