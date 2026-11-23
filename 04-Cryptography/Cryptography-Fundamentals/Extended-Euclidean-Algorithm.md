---
title: Extended Euclidean Algorithm
aliases:
  - Extended Euclid
  - Bezout Coefficient Computation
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

# Extended Euclidean Algorithm

> [!info]+ Key idea
>
> The extended Euclidean algorithm runs the Euclidean algorithm forward to obtain the gcd, then works backward through the quotients to find integers $x$ and $y$ satisfying $ax + by = \gcd(a,b)$. When the gcd is 1, the coefficient $x$ is the multiplicative inverse of $a$ modulo $b$, which is exactly what RSA key generation needs.

## 1. Bezout's identity and why it matters

The ordinary Euclidean algorithm produces only the final gcd. The extended version also produces the coefficients that express that gcd as a linear combination of the inputs. This statement is called Bezout's identity:

\[ a x + b y = \gcd(a, b) \]

where $a$ and $b$ are integers that are not both zero, $x$ and $y$ are integers called Bezout coefficients, and $\gcd(a,b)$ is the greatest common divisor. For $a = 240$ and $b = 46$, the gcd is 2 and one valid pair of coefficients is $x = -9$, $y = 47$, because $240 \cdot (-9) + 46 \cdot 47 = -2160 + 2162 = 2$. Coefficients are not unique; adding $kb/\gcd(a,b)$ to $x$ and subtracting $ka/\gcd(a,b)$ from $y$ gives another solution for any integer $k$.

When $\gcd(a, n) = 1$, Bezout's identity becomes $ax + ny = 1$. Reducing both sides modulo $n$ gives

\[ a x \equiv 1 \pmod{n} \]

where $a$ and $n$ are coprime integers, $x$ is the Bezout coefficient of $a$, $n$ is the modulus, and the congruence states that $x$ is the multiplicative inverse of $a$ modulo $n$. This single reduction converts a gcd computation into the inverse operation used by RSA, DSA, ECDSA, and affine ciphers.

## 2. The two phases of the algorithm

The extended algorithm has a forward phase and a backward phase.

In the forward phase, apply ordinary Euclid and record every quotient. If $r_0 = a$ and $r_1 = b$, then each step computes

\[ r_{i+1} = r_{i-1} - q_i \, r_i \quad \text{with} \quad q_i = \left\lfloor \frac{r_{i-1}}{r_i} \right\rfloor \]

where $r_{i-1}$ and $r_i$ are consecutive remainders, $q_i$ is the integer quotient at step $i$, and $r_{i+1}$ is the next remainder with $0 \le r_{i+1} < r_i$.

In the backward phase, start from the last nonzero remainder $g = \gcd(a,b)$ and rewrite it in terms of earlier remainders, substituting until only $a$ and $b$ remain. Alternatively, maintain coefficient pairs throughout the forward pass using

\[ s_{i+1} = s_{i-1} - q_i \, s_i, \qquad t_{i+1} = t_{i-1} - q_i \, t_i \]

where $s_i$ and $t_i$ are integers satisfying $r_i = s_i a + t_i b$, initialized with $s_0 = 1, t_0 = 0$ and $s_1 = 0, t_1 = 1$. The final row with remainder $g$ gives $g = s_k a + t_k b$, so $x = s_k$ and $y = t_k$.

The following diagram shows how the two phases relate.

```mermaid
flowchart TD
    A["Forward phase: divide and record quotients"] --> B["Remainders decrease to the gcd"]
    B --> C["Backward phase: substitute quotients in reverse order"]
    C --> D["Obtain coefficients x and y with ax plus by equals gcd"]
    D --> E["When gcd is one, x is the inverse of a modulo b"]
```

The backward substitution is just algebra applied to the forward chain, so the extra cost of the extension is a constant factor more arithmetic at each step. The running time remains logarithmic in the input size.

## 3. Worked example one: gcd of 240 and 46

Forward phase, with each quotient written above the division:

- $240 = 5 \cdot 46 + 10$, so $q_0 = 5$ and $r_2 = 10$.
- $46 = 4 \cdot 10 + 6$, so $q_1 = 4$ and $r_3 = 6$.
- $10 = 1 \cdot 6 + 4$, so $q_2 = 1$ and $r_4 = 4$.
- $6 = 1 \cdot 4 + 2$, so $q_3 = 1$ and $r_5 = 2$.
- $4 = 2 \cdot 2 + 0$, so $q_4 = 2$ and the gcd is 2.

Backward phase, starting from the last nonzero remainder:

- $2 = 6 - 1 \cdot 4$.
- Substitute $4 = 10 - 1 \cdot 6$ to get $2 = 6 - (10 - 6) = 2 \cdot 6 - 10$.
- Substitute $6 = 46 - 4 \cdot 10$ to get $2 = 2(46 - 4 \cdot 10) - 10 = 2 \cdot 46 - 9 \cdot 10$.
- Substitute $10 = 240 - 5 \cdot 46$ to get $2 = 2 \cdot 46 - 9(240 - 5 \cdot 46) = -9 \cdot 240 + 47 \cdot 46$.

Thus $x = -9$ and $y = 47$, matching the identity stated earlier.

The same result appears in table form, where each row follows $s_{i+1} = s_{i-1} - q_i s_i$ and $t_{i+1} = t_{i-1} - q_i t_i$.

| Step $i$ | Remainder $r_i$ | Quotient $q_i$ | Coefficient $s_i$ | Coefficient $t_i$ |
|---|---|---|---|---|
| 0 | 240 | 5 | 1 | 0 |
| 1 | 46 | 4 | 0 | 1 |
| 2 | 10 | 1 | 1 | -5 |
| 3 | 6 | 1 | -4 | 21 |
| 4 | 4 | 2 | 5 | -26 |
| 5 | 2 | 0 | -9 | 47 |

Check the final row: $-9 \cdot 240 + 47 \cdot 46 = 2$. The table method avoids symbolic substitution and is what implementations use.

## 4. Worked example two: an RSA toy private exponent

Let $p = 61$ and $q = 53$, giving $\phi(n) = (p-1)(q-1) = 3120$, and choose the public exponent $e = 17$. These are educational values with a 12-bit modulus and are not secure. The private exponent must satisfy $17 d \equiv 1 \pmod{3120}$.

Forward phase:

- $3120 = 183 \cdot 17 + 9$.
- $17 = 1 \cdot 9 + 8$.
- $9 = 1 \cdot 8 + 1$.
- $8 = 8 \cdot 1 + 0$, so the gcd is 1.

Backward phase:

- $1 = 9 - 1 \cdot 8$.
- Replace $8 = 17 - 1 \cdot 9$ to obtain $1 = 9 - (17 - 9) = 2 \cdot 9 - 17$.
- Replace $9 = 3120 - 183 \cdot 17$ to obtain $1 = 2(3120 - 183 \cdot 17) - 17 = 2 \cdot 3120 - 367 \cdot 17$.

Therefore $-367 \cdot 17 \equiv 1 \pmod{3120}$ and $d = -367 \bmod 3120 = 3120 - 367 = 2753$.

Verification: $17 \cdot 2753 = 46801$ and $46801 = 15 \cdot 3120 + 1$, so $17 \cdot 2753 \bmod 3120 = 1$ as required. A toy message $m = 65$ encrypts to $c = 65^{17} \bmod 3233 = 2790$, and decrypting gives $2790^{2753} \bmod 3233 = 65$. These numbers are the standard RSA illustration and are too small to resist any real attack.

## 5. Worked example three: inverse modulo a small composite

Find the inverse of 7 modulo 26, which appears in the affine Caesar variant.

- $26 = 3 \cdot 7 + 5$.
- $7 = 1 \cdot 5 + 2$.
- $5 = 2 \cdot 2 + 1$.
- $2 = 2 \cdot 1 + 0$, so the gcd is 1 and an inverse exists.

Backward:

- $1 = 5 - 2 \cdot 2$.
- Replace $2 = 7 - 5$ to get $1 = 5 - 2(7 - 5) = 3 \cdot 5 - 2 \cdot 7$.
- Replace $5 = 26 - 3 \cdot 7$ to get $1 = 3(26 - 3 \cdot 7) - 2 \cdot 7 = 3 \cdot 26 - 11 \cdot 7$.

The coefficient of 7 is -11, so $7^{-1} \bmod 26 = 26 - 11 = 15$. Check: $7 \cdot 15 = 105$ and $105 = 4 \cdot 26 + 1$.

## 6. Integers versus polynomials

The same algorithm works over polynomials, and that matters for AES. In the finite field with $2^{8}$ elements, field elements are polynomials of degree at most 7 with coefficients in $\{0,1\}$, addition is XOR, and multiplication is carryless multiplication followed by reduction modulo the irreducible polynomial $m(x) = x^{8} + x^{4} + x^{3} + x + 1$. Computing the S-box inverse of a byte requires the inverse of a polynomial $a(x)$ modulo $m(x)$, and the extended Euclidean algorithm finds polynomials $u(x)$ and $v(x)$ with

\[ a(x) u(x) + m(x) v(x) = 1 \]

where $a(x)$ is the polynomial whose inverse is sought, $m(x)$ is the irreducible reduction polynomial, and $u(x)$ is the inverse of $a(x)$ modulo $m(x)$ because the term containing $m(x)$ vanishes on reduction. The AES S-box computes this inverse and then applies an affine transformation; see [[Finite-Fields]] and [[Polynomials-over-Finite-Fields]].

This is a direct example of ordinary arithmetic versus modular arithmetic. Over the integers, the extended algorithm finds integer coefficients such that a linear combination equals the gcd. Over polynomials with binary coefficients, it finds polynomial coefficients such that a linear combination equals the polynomial gcd, and the reduction step replaces large-integer modulo with polynomial remainder. The logical structure is identical; only the notion of "division with remainder" changes.

## 7. Python implementation

The script returns the Bezout coefficients together with the gcd, then wraps them in a modular inverse helper. A version using Python's built-in `pow(a, -1, n)` is included as a cross-check; that built-in uses the same mathematical idea in a highly optimised implementation.

```python
# Educational extended Euclidean algorithm and modular inverse

def extended_gcd(a: int, b: int) -> tuple[int, int, int]:
    """Return g, x, y such that a*x + b*y = g = gcd(a, b)."""
    old_r, r = a, b
    old_s, s = 1, 0
    old_t, t = 0, 1
    while r != 0:
        quotient = old_r // r
        old_r, r = r, old_r - quotient * r
        old_s, s = s, old_s - quotient * s
        old_t, t = t, old_t - quotient * t
    return abs(old_r), old_s, old_t


def mod_inverse(a: int, n: int) -> int:
    """Return the inverse of a modulo n, raising if it does not exist."""
    if n <= 0:
        raise ValueError("The modulus must be positive")
    g, x, _ = extended_gcd(a % n, n)
    if g != 1:
        raise ValueError("The inverse does not exist because gcd is not one")
    return x % n

print(extended_gcd(240, 46))          # (2, -9, 47)
print(extended_gcd(3120, 17))         # (1, 2, -367)
print(mod_inverse(17, 3120))          # 2753
print(mod_inverse(7, 26))             # 15
print(pow(17, -1, 3120))              # 2753, built-in cross-check
print((17 * 2753) % 3120)             # 1
```

The variables `old_r` and `r` hold consecutive remainders, while `old_s`, `s` and `old_t`, `t` hold the corresponding coefficients of the original inputs. After each quotient, the update `old_r, r = r, old_r - quotient * r` mirrors $r_{i+1} = r_{i-1} - q_i r_i$, and the coefficient updates mirror the recurrence for $s_i$ and $t_i$. When the loop ends, `old_r` is the gcd and `old_s` and `old_t` are the Bezout coefficients; the function returns the absolute value of the gcd so that negative inputs still produce a non-negative gcd.

Dependencies are Python 3.11 standard library only and no installation is required. All printed values match the worked examples and the final two lines verify the inversion identity. The code has no constant-time guarantees and must not be used with secret-dependent inputs in production; use the `cryptography` package or OpenSSL for that purpose. No timing or side-channel testing was performed.

## 8. Cryptographic algorithms that use the extended Euclidean algorithm

- RSA private key generation computes $d = e^{-1} \bmod \phi(n)$ or $d = e^{-1} \bmod \lambda(n)$ as described in RFC 8017.
- RSA CRT parameters require inverses of the prime factors modulo each other, which is how the fast decryption in [[Chinese-Remainder-Theorem]] is set up.
- DSA computes per-signature values involving $k^{-1} \bmod q$, and ECDSA does the same with scalar inverses modulo the group order.
- EdDSA and RFC 8032 implementations invert scalars modulo the group order during signing and verification.
- AES S-box generation in hardware and in educational implementations uses polynomial inversion via the extended Euclidean algorithm; production code usually uses the standard lookup table or the tower-field formula.
- Diffie-Hellman parameter validation and subgroup checks invert exponents when testing membership.
- Lattice and post-quantum schemes use inversion in polynomial rings as part of key generation and decoding.

## 9. Common mathematical mistakes

- Reporting the coefficient of the second input when the inverse of the first input is wanted. In the RSA example the coefficient of 17 is -367 while the coefficient of 3120 is 2; the inverse is derived from -367.
- Forgetting to reduce a negative coefficient into the range $0$ through $n-1$. The inverse is a residue class, so report $-367 \bmod 3120 = 2753$.
- Accepting an inverse when the gcd is not 1. If $\gcd(a,n) = g > 1$, the equation $ax + ny = g$ reduces to $ax \equiv g \pmod{n}$, not to 1.
- Mixing up the update order in code. The new coefficient must use the old quotient and the old remainder pair; updating one variable in place before computing the others silently corrupts the result.
- Removing the sign of the gcd at the wrong time. Take the absolute value of the final gcd only after the coefficient loop finishes.
- Assuming coefficients are unique. They form an infinite family, so a different but equivalent answer is not necessarily an error.
- Using ordinary division instead of floor division for negative inputs. Python's `//` floors, which matches the mathematical quotient needed for non-negative remainders; verify behaviour before porting to languages that truncate toward zero.

## 10. The extended algorithm over polynomials

The same backward-substitution process works when the operands are polynomials over a field, with polynomial division replacing integer division and XOR or subtraction of polynomials replacing integer subtraction. This is the method used to compute inverses in $\mathbb{F}_{2^{8}}$ for the AES S-box when a table is not used.

Worked example: invert $a(x) = x + 1$ in $\mathbb{F}_{2}[x]/(x^{2}+x+1)$. Divide the modulus by $a(x)$ over $\mathbb{F}_{2}$. The leading term gives quotient $x$, and $x(x+1) = x^{2}+x$, leaving remainder 1 because $x^{2}+x+1 \oplus x^{2}\oplus x = 1$. Therefore

\[ (x^{2}+x+1) = x(x+1) + 1 \]

where the polynomial arithmetic uses XOR for both addition and subtraction. Rearranging in characteristic 2 gives $1 = x(x+1) + (x^{2}+x+1)$, so the coefficient of $x+1$ is $x$, and $x$ is the inverse of $x+1$ modulo $x^{2}+x+1$. The check is $(x+1)x = x^{2}+x \equiv 1 \pmod{x^{2}+x+1}$, because $x^{2}+x = (x^{2}+x+1) + 1$.

The structural identity is identical to the integer case: Bezout's identity produces a constant polynomial on the right, and the term containing the modulus vanishes on reduction. Implementers represent polynomials as bit strings, so the extended Euclidean routine uses shifts and XOR in place of multiplication and subtraction. See [[Polynomials-over-Finite-Fields]] and [[Finite-Fields]] for the field construction and a worked byte-level example.

## 11. Where to go next

[[Multiplicative-Inverses]] studies the inverse operation as a concept in its own right and states the exact existence condition. [[Eulers-Theorem]] gives an alternative way to compute inverses through exponentiation, and [[Chinese-Remainder-Theorem]] shows how several small inverses combine into one efficient RSA decryption.

## References

- [Handbook of Applied Cryptography, Chapter 2](https://cacr.uwaterloo.ca/hac/) — Menezes, A. J., van Oorschot, P. C., and Vanstone, S. A., CRC Press, 1996. Accessed 2026-11-24.
- [A Computational Introduction to Number Theory and Algebra, Chapter 1](https://shoup.net/ntb/) — Shoup, V., Cambridge University Press, 2nd edition, 2008. Accessed 2026-11-24.
- [The Art of Computer Programming, Volume 2: Seminumerical Algorithms, Section 4.5.2](https://www-cs-faculty.stanford.edu/~knuth/taocp.html) — Knuth, D. E., Addison-Wesley, 3rd edition, 1997. Accessed 2026-11-24.
- [NIST FIPS 197: Advanced Encryption Standard, Section 5.2](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — NIST, 2001. Accessed 2026-11-24.
- [RFC 8017: PKCS #1, RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [RFC 8032: Edwards-Curve Digital Signature Algorithm](https://www.rfc-editor.org/rfc/rfc8032) — IETF, 2017. Accessed 2026-11-24.
- [Python 3 documentation: Built-in Functions, pow](https://docs.python.org/3/library/functions.html) — Python Software Foundation, current. Accessed 2026-11-24.
