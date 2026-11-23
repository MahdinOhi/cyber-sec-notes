---
title: Polynomials over Finite Fields
aliases:
  - Finite Field Polynomials
  - Polynomial Arithmetic over GF(2)
tags:
  - cryptography
  - mathematics
  - abstract-algebra
  - polynomials
type: math
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Polynomials over Finite Fields

> [!info]+ Key idea
>
> Polynomials whose coefficients lie in a finite field can be added with XOR, multiplied without carries, and reduced modulo an irreducible polynomial to form a finite field. This is the construction behind AES's S-box and MixColumns step, GCM's GHASH function, and the polynomial rings used by post-quantum cryptography.

## 1. Definition and representation

Let $F$ be a field such as $\mathbb{F}_{2}$ or $\mathbb{F}_{p}$. A polynomial $f(x)$ over $F$ is an expression

\[ f(x) = a_n x^{n} + a_{n-1} x^{n-1} + \cdots + a_1 x + a_0 \]

where $n$ is a non-negative integer called the degree when $a_n \ne 0$, each $a_i \in F$ is a coefficient, and $x$ is an indeterminate, meaning a formal symbol rather than an unknown to be solved for. The set of all polynomials over $F$ is written $F[x]$.

When $F = \mathbb{F}_{2}$, each coefficient is a bit, so a polynomial can be stored as a bit string or an integer. The polynomial $x^{8} + x^{4} + x^{3} + x + 1$ has bits 1 0001 1011 from degree 8 down to degree 0, which is the hexadecimal value $0\text{x}11\text{B}$ used by AES. The polynomial $x^{7} + x^{3} + 1$ is the bit string 10001001, or $0\text{x}89$. This compact encoding is why binary polynomials are so convenient in software and hardware.

Polynomial arithmetic is formal: adding $x^{2}+1$ and $x^{2}+x$ in $\mathbb{F}_{2}[x]$ gives $x+1$, because the two $x^{2}$ terms cancel when coefficients are added modulo 2. Addition of binary polynomials is exactly bitwise XOR, and subtraction is the same operation because $a - a = 0$ in characteristic 2; see [[Finite-Fields]].

## 2. Multiplication and division

Multiplication of polynomials uses the distributive law and combines like powers by adding their coefficients in the field. For binary polynomials this is carryless multiplication: partial products are shifted and combined with XOR rather than integer addition.

Worked example: multiply $a(x) = x + 1$ by $b(x) = x^{2} + x + 1$ over $\mathbb{F}_{2}$. Expanding gives $x^{3} + x^{2} + x + x^{2} + x + 1$. Combining like terms modulo 2 cancels the two $x^{2}$ terms and the two $x$ terms, leaving $x^{3} + 1$. In bit form, $0\text{x}03 \cdot 0\text{x}07 = 0\text{x}09$ under carryless multiplication.

Polynomial division is analogous to integer long division. For polynomials $f(x)$ and $g(x) \ne 0$ over a field, there exist unique quotient $q(x)$ and remainder $r(x)$ with

\[ f(x) = q(x) \, g(x) + r(x) \quad \text{with} \quad \deg r(x) < \deg g(x) \]

where $f(x)$ is the dividend, $g(x)$ is the divisor, $q(x)$ is the quotient, $r(x)$ is the remainder, and $\deg$ denotes the degree of a polynomial. If $r(x) = 0$, then $g(x)$ divides $f(x)$, written $g(x) \mid f(x)$.

Worked example: divide $f(x) = x^{4} + x + 1$ by $g(x) = x^{2} + 1$ over $\mathbb{F}_{2}$. The leading term $x^{4}$ divided by $x^{2}$ gives $x^{2}$, so subtract $x^{2}(x^{2}+1) = x^{4} + x^{2}$, leaving $x^{2} + x + 1$. Next, $x^{2}$ divided by $x^{2}$ gives 1, so subtract $x^{2} + 1$, leaving $x$. Therefore $q(x) = x^{2} + 1$ and $r(x) = x$, and indeed $f(x) = (x^{2}+1)(x^{2}+1) + x$.

## 3. Irreducible polynomials

A nonconstant polynomial $f(x)$ over a field is irreducible if it cannot be written as a product of two polynomials of lower positive degree. Irreducible polynomials are the polynomial analogue of prime numbers, and they play the same role: quotienting by one produces a field.

For binary polynomials of degree 2 there is exactly one irreducible example, $x^{2}+x+1$, because the other degree-2 polynomials have roots in $\mathbb{F}_{2}$ and therefore factor. For degree 8, several irreducible polynomials exist; AES specifies

\[ m(x) = x^{8} + x^{4} + x^{3} + x + 1 \]

which is irreducible over $\mathbb{F}_{2}$, so the quotient ring $\mathbb{F}_{2}[x]/(m(x))$ is the field $\mathbb{F}_{2^{8}}$.

To test irreducibility of a degree $n$ polynomial $f$ over $\mathbb{F}_{2}$, check that $x^{2^{n}} \equiv x \pmod{f(x)}$ and that $\gcd(x^{2^{n/p}} - x, f(x)) = 1$ for every prime divisor $p$ of $n$. For small degrees, checking that $f$ has no roots and no low-degree factors is enough; for degree 8, one must also exclude factors of degree 2 and 4.

The diagram below shows the construction pipeline from a bit string to a finite field.

```mermaid
flowchart TD
    A["Choose an irreducible polynomial m x of degree k over F 2"] --> B["Represent elements as polynomials of degree less than k"]
    B --> C["Add elements with XOR"]
    B --> D["Multiply with carryless multiplication"]
    D --> E["Reduce the product modulo m x"]
    E --> F["The result is the field F 2 to the power k"]
    F --> G["AES uses k equals eight and m x equals 0x11B"]
    F --> H["GCM uses k equals 128 and its specified reduction polynomial"]
```

The diagram captures the whole design: irreducibility is the only extra ingredient needed to turn polynomial arithmetic into field arithmetic.

## 4. Polynomial gcd and inversion

The Euclidean algorithm works over polynomials exactly as over integers, replacing division with polynomial long division; see [[Euclidean-Algorithm]]. The extended version produces polynomials $u(x)$ and $v(x)$ with

\[ a(x) \, u(x) + m(x) \, v(x) = \gcd(a(x), m(x)) \]

where $a(x)$ and $m(x)$ are polynomials over a field, and $u(x)$ and $v(x)$ are polynomial Bezout coefficients. When $m(x)$ is irreducible and $a(x)$ is nonzero of smaller degree, the gcd is 1, so $a(x)u(x) \equiv 1 \pmod{m(x)}$ and $u(x)$ is the inverse of $a(x)$ in the quotient field.

Worked example: invert $a(x) = x + 1$ in $\mathbb{F}_{2}[x]/(x^{2}+x+1)$. Divide $x^{2}+x+1$ by $x+1$ over $\mathbb{F}_{2}$. The leading term gives $x$, and $x(x+1) = x^{2}+x$, leaving 1. So $x^{2}+x+1 = x(x+1) + 1$, and rearranging in characteristic 2 gives $1 = x(x+1) + (x^{2}+x+1)$. Therefore the inverse of $x+1$ is $x$, matching the multiplication table in [[Fields]].

For the AES field, the inverse of the byte $0\text{x}53$ is $0\text{x}\text{CA}$, verified by carryless multiplication and reduction modulo $0\text{x}11\text{B}$. The S-box applies an affine transformation to this inverse; zero is mapped to a fixed constant because it has no inverse.

## 5. AES MixColumns as polynomial multiplication

MixColumns treats each four-byte column of the AES state as a polynomial over $\mathbb{F}_{2^{8}}$ and multiplies it by a fixed polynomial modulo $x^{4} + 1$:

\[ b(x) = (03\,x^{3} + 01\,x^{2} + 01\,x + 02) \cdot a(x) \pmod{x^{4}+1} \]

where $a(x)$ is the input column with bytes as coefficients, $b(x)$ is the output column, the hexadecimal coefficients $01$, $02$, and $03$ are elements of $\mathbb{F}_{2^{8}}$, and the reduction is modulo $x^{4}+1$ over that field. Because $x^{4} \equiv -1 \equiv 1$ in characteristic 2, reduction simply wraps the coefficients around with XOR.

Multiplication by $02$ is the xtime operation described in [[Finite-Fields]], and multiplication by $03$ is xtime XORed with the original byte. The result is a diffusion layer: changing one input byte affects all four output bytes, and the branch number of the transformation gives AES a provable resistance to certain differential and linear characteristics. FIPS 197 Section 5.2 specifies the field; Sections 5.3 and 5.4 specify the transformations.

GCM uses polynomial multiplication over $\mathbb{F}_{2^{128}}$ with reduction polynomial $x^{128}+x^{7}+x^{2}+x+1$ in its GHASH authentication function; see FIPS 197 for AES context and the GCM specification referenced in [[Finite-Fields]]. Lattice schemes use quotient rings $\mathbb{Z}_{q}[x]/(x^{n}+1)$ where $n$ is a power of two, and reduction modulo $x^{n}+1$ is the negacyclic wraparound that makes multiplication efficient.

## 6. Ordinary polynomial arithmetic versus finite-field polynomial arithmetic

In ordinary high-school algebra over the reals, the product $(x+1)(x+1)$ is $x^{2}+2x+1$, with a coefficient of 2 on the middle term. Over $\mathbb{F}_{2}$ the coefficient 2 reduces to 0, so the product is $x^{2}+1$. This single change alters factorisation: $x^{2}+1 = (x+1)^{2}$ over $\mathbb{F}_{2}$, whereas over $\mathbb{R}$ it has no real roots.

In ordinary integer arithmetic, reducing modulo an integer creates the ring $\mathbb{Z}_{n}$, which is a field only when $n$ is prime. In polynomial arithmetic, reducing modulo a polynomial creates the ring $F[x]/(m(x))$, which is a field only when $m(x)$ is irreducible. The logical parallel is exact, but the notions of "prime" and "smaller degree" differ, so an irreducible polynomial of degree 8 is analogous to a prime whose "size" is 8, producing a field with $2^{8}$ elements rather than with 8 elements.

A third contrast is that ordinary polynomials are free-growing objects of unbounded degree, while elements of the quotient are always represented by polynomials of degree below $\deg m$. Every multiplication ends with a reduction step, so the representation has fixed size, which is what makes it usable inside a block cipher.

## 7. Python implementation

The following educational library implements binary polynomial arithmetic, reduction, multiplication, inversion via the extended Euclidean algorithm, and the AES xtime helper. The values were checked against the worked examples.

```python
# Educational binary polynomial arithmetic, not for production cryptography

def poly_add(a: int, b: int) -> int:
    """Add two binary polynomials using XOR."""
    return a ^ b

def poly_mul(a: int, b: int) -> int:
    """Multiply two binary polynomials without carries."""
    result = 0
    while b:
        if b & 1:
            result ^= a
        a <<= 1
        b >>= 1
    return result

def poly_divmod(dividend: int, divisor: int) -> tuple[int, int]:
    """Return the polynomial quotient and remainder of dividend divided by divisor."""
    if divisor == 0:
        raise ValueError("Division by zero polynomial")
    quotient = 0
    remainder = dividend
    divisor_degree = divisor.bit_length() - 1
    while remainder and remainder.bit_length() - 1 >= divisor_degree:
        shift = remainder.bit_length() - divisor.bit_length()
        quotient ^= 1 << shift
        remainder ^= divisor << shift
    return quotient, remainder

def poly_gcd_inverse(a: int, modulus: int) -> int:
    """Return the inverse of a modulo an irreducible binary polynomial."""
    old_r, r = modulus, a
    old_u, u = 0, 1
    while r:
        quotient, remainder = poly_divmod(old_r, r)
        old_r, r = r, remainder
        old_u, u = u, old_u ^ poly_mul(quotient, u)
    if old_r != 1:
        raise ValueError("The modulus is not irreducible or a is not invertible")
    return old_u

AES_MODULUS = 0x11B

def xtime(a: int) -> int:
    """Multiply a byte by x in the AES field."""
    shifted = (a << 1) & 0xFF
    return shifted ^ 0x1B if a & 0x80 else shifted

print(hex(poly_mul(0x03, 0x07)))                       # 0x9
print(hex(poly_divmod(0b10011, 0b101)[1]))             # 0x2, remainder x
print(hex(poly_gcd_inverse(0x53, AES_MODULUS)))        # 0xca
print(hex(xtime(0x57)))                                # 0xae
print(hex(poly_add(0b101, 0b111)))                     # 0x2
```

The inversion routine keeps the polynomial Bezout coefficient `old_u` alongside consecutive remainders, using XOR in place of subtraction because the coefficient field is $\mathbb{F}_{2}$. Dependencies are Python 3.11 standard library only and no installation is required. All five printed values were verified by running the arithmetic: `0x9`, `0x2`, `0xca`, `0xae`, and `0x2`. The functions accept integers as compact polynomial encodings and assume binary coefficients; they are educational, branch-dependent, and must not be used where timing leaks matter. No side-channel testing was performed.

## 8. Cryptographic algorithms that use polynomials over finite fields

- AES uses $\mathbb{F}_{2}[x]/(0\text{x}11\text{B})$ for byte inversion and $\mathbb{F}_{2^{8}}[y]/(y^{4}+1)$ for MixColumns.
- GCM uses $\mathbb{F}_{2^{128}}$ polynomial multiplication in GHASH, a universal hash that provides integrity when combined with a cipher.
- The original Rijndael proposal and many ciphers such as Twofish and Camellia use field arithmetic in their S-boxes and diffusion layers.
- Reed-Solomon codes, used in storage and communications, evaluate polynomials over finite fields.
- Shamir secret sharing constructs a random polynomial over a finite field and shares points on it.
- ML-KEM (FIPS 203) and ML-DSA (FIPS 204) use arithmetic in $\mathbb{Z}_{q}[x]/(x^{n}+1)$ and rely on lattice hardness assumptions.
- Bilinear pairings use extension fields constructed by successive polynomial quotients.

## 9. Common mathematical mistakes

- Adding binary polynomials with integer addition instead of XOR, which introduces carries and destroys the field structure.
- Using a reducible reduction polynomial and assuming the quotient is a field. Zero divisors then exist and inversion fails for some elements.
- Confusing the polynomial $x^{8}+x^{4}+x^{3}+x+1$ with the byte $0\text{x}11\text{B}$ as an integer to be reduced modulo 256; the encoding is compact notation, not ordinary integer arithmetic.
- Forgetting the final reduction after multiplication, which leaves a polynomial of too high degree to be a field element.
- Treating the indeterminate $x$ as a variable to solve for. Polynomials in a quotient ring are formal objects; only the coefficients matter.
- Assuming irreducibility over one field implies irreducibility over another. $x^{2}+1$ is irreducible over $\mathbb{R}$ but reducible over $\mathbb{F}_{2}$.
- Describing FIPS 203 and FIPS 204 as drafts. They are final NIST standards for ML-KEM and ML-DSA.

## 10. Irreducibility testing and polynomial gcd worked examples

Test whether $f(x) = x^{3}+x+1$ is irreducible over $\mathbb{F}_{2}$. A cubic is reducible exactly when it has a root in the base field, because any nontrivial factorisation must include a linear factor. Evaluate $f(0) = 1$ and $f(1) = 1+1+1 = 1 \bmod 2$. Neither is zero, so $f$ has no root and is irreducible. By contrast, $g(x) = x^{3}+x^{2}+1$ has $g(1) = 1+1+1 = 1$ and $g(0)=1$, so it is also irreducible; and $h(x) = x^{3}+1$ has $h(1)=0$, so it factors as $(x+1)(x^{2}+x+1)$. For degree 8 one must also exclude quadratic and quartic factors, which is why the Rabin irreducibility test uses the condition $x^{2^{n}} \equiv x \pmod{f}$ together with gcd checks against $x^{2^{n/p}}-x$ for each prime divisor $p$ of $n$.

Worked polynomial gcd: compute $\gcd(x^{4}+x^{3}+x+1,\; x^{3}+x+1)$ over $\mathbb{F}_{2}$. Divide the first by the second, remembering that subtraction equals XOR. The quotient is $x+1$ and the remainder is $x^{2}+x$. Next divide $x^{3}+x+1$ by $x^{2}+x$: the quotient is again $x+1$ and the remainder is 1. Since the last nonzero remainder is the constant polynomial 1, the gcd is 1 and the two polynomials are coprime. The extended version of this chain produces an inverse of one modulo the other, which is exactly what the field inversion routine in Section 7 computes.

This gcd condition also explains why a common factor between a message polynomial and the reduction polynomial is dangerous: if $\gcd(a(x),m(x)) \ne 1$, then $a(x)$ has no inverse and the corresponding byte cannot be substituted. AES avoids this by choosing an irreducible $m(x)$ and defining the inverse of zero separately.

The AES polynomial passes the irreducibility test described above, and its status as a published standard constant means implementations need not repeat the check; a designer choosing a new polynomial for a new protocol would have to.

## 12. Where to go next

[[Finite-Fields]] develops the AES and ECC field structures, [[Fields]] states the axioms, and [[Extended-Euclidean-Algorithm]] supplies the integer version of the inversion algorithm used here.

## References

- [NIST FIPS 197: Advanced Encryption Standard, Section 5.2](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — NIST, 2001. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 4](https://cacr.uwaterloo.ca/hac/) — Menezes, A. J., van Oorschot, P. C., and Vanstone, S. A., CRC Press, 1996. Accessed 2026-11-24.
- [A Computational Introduction to Number Theory and Algebra, Chapter 5](https://shoup.net/ntb/) — Shoup, V., Cambridge University Press, 2nd edition, 2008. Accessed 2026-11-24.
- [NIST FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf) — NIST, 2024. Accessed 2026-11-24.
- [NIST FIPS 204: Module-Lattice-Based Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf) — NIST, 2024. Accessed 2026-11-24.
- [The Art of Computer Programming, Volume 2: Seminumerical Algorithms](https://www-cs-faculty.stanford.edu/~knuth/taocp.html) — Knuth, D. E., Addison-Wesley, 3rd edition, 1997. Accessed 2026-11-24.
