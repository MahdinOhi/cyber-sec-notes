---
title: Elliptic Curve Point Doubling
aliases:
  - EC point doubling
  - Doubling an elliptic curve point
tags:
  - cryptography
  - ecc
  - mathematics
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Elliptic Curve Point Doubling

> [!info]+ Key idea
>
> Point doubling computes $2P = P + P$ by using the tangent line at $P$ instead of a secant through two distinct points. It is the second primitive operation of elliptic-curve arithmetic and, together with point addition, makes scalar multiplication efficient.

## Introduction

Point addition ([[Point-Addition]]) handles two distinct points. When the two points are the same, the line through them is not defined, and we must use the tangent line to the curve at that point instead. This operation is called point doubling and produces $2P = P + P$.

Doubling is not just a special case of addition. It is the engine of scalar multiplication: the double-and-add algorithm ([[Scalar-Multiplication]]) computes $kP$ by a sequence of doublings and conditional additions, with roughly one doubling per bit of $k$. Improving doubling formulas therefore directly improves every elliptic-curve operation.

This note derives the doubling formula from the geometry, works through numerical examples, treats the special cases, compares affine and projective formulas, and gives tested Python code.

## The geometric construction

Over the real numbers, the rule for doubling a point $P$ is:

1. Draw the tangent line to the curve at $P$.
2. This tangent meets the curve at exactly one more point $R'$ (counting $P$ twice, since the line touches there).
3. Reflect $R'$ across the $x$-axis to get $R$.
4. Define $2P = R$.

This is the natural limiting case of the chord rule: as $Q$ approaches $P$, the secant line through $P$ and $Q$ becomes the tangent at $P$.

```mermaid
flowchart LR
    P["Point P"] --> TAN["Draw tangent line at P"]
    TAN --> THIRD["Find second intersection R prime"]
    THIRD --> REFLECT["Reflect across x-axis"]
    REFLECT --> R["Result R = 2P"]
```

The diagram shows the steps. In an implementation, the tangent slope is computed algebraically and no geometry is drawn.

## Deriving the slope formula

Let the curve be

$$y^2 = x^3 + ax + b$$

over a field of characteristic not 2 or 3, and let $P = (x_1, y_1)$ with $y_1 \ne 0$. Differentiate implicitly with respect to $x$:

$$2y \frac{dy}{dx} = 3x^2 + a.$$

Solving for the slope of the tangent line gives

$$\lambda = \frac{dy}{dx} = \frac{3x_1^2 + a}{2y_1},$$

where:

- $\lambda$ is the slope of the tangent at $P$;
- $x_1, y_1$ are the coordinates of $P$;
- $a$ is the linear coefficient of the curve equation;
- $y_1 \ne 0$ is required, otherwise the tangent is vertical.

Once $\lambda$ is known, the same formulas as for point addition give the result:

$$x_2 = \lambda^2 - 2x_1,$$

$$y_2 = \lambda(x_1 - x_2) - y_1.$$

Variables:

- $x_2, y_2$ are the coordinates of $2P$;
- the term $-2x_1$ appears because the two input points are identical, so $x_1 + x_1 = 2x_1$ in the general addition formula.

## Worked example over a small prime field

Use the toy curve

$$y^2 \equiv x^3 + 2x + 2 \pmod{17},$$

so $a = 2$, $b = 2$, $p = 17$. Double the point $P = (5, 1)$.

Step 1: compute the tangent slope.

$$\lambda = \frac{3x_1^2 + a}{2y_1} = \frac{3 \cdot 5^2 + 2}{2 \cdot 1} = \frac{75 + 2}{2} = \frac{77}{2} \bmod 17.$$

Reduce 77 modulo 17: $17 \cdot 4 = 68$, so $77 \equiv 9 \pmod{17}$. We need $2^{-1} \bmod 17$, which is 9 (since $2 \cdot 9 = 18 \equiv 1$). Therefore

$$\lambda = 9 \cdot 9 = 81 \equiv 13 \pmod{17}.$$

(Equivalently, $77 \cdot 9 = 693$, and $693 = 17 \cdot 40 + 13$, also giving 13.)

Step 2: compute the new $x$-coordinate.

$$x_2 = \lambda^2 - 2x_1 = 13^2 - 2 \cdot 5 = 169 - 10 = 159 \equiv 6 \pmod{17},$$

since $17 \cdot 9 = 153$ and $159 - 153 = 6$.

Step 3: compute the new $y$-coordinate.

$$y_2 = \lambda(x_1 - x_2) - y_1 = 13(5 - 6) - 1 = 13(-1) - 1 = -14 \equiv 3 \pmod{17}.$$

So $2P = (6, 3)$. Check: $6^3 + 2 \cdot 6 + 2 = 216 + 12 + 2 = 230$, and $230 \bmod 17 = 9$ (since $17 \cdot 13 = 221$). Also $3^2 = 9$. The point is on the curve.

This result was independently verified with a small Python script during preparation of this note.

### Second example

Double $Q = (3, 1)$ on the same curve.

Step 1:

$$\lambda = \frac{3 \cdot 3^2 + 2}{2 \cdot 1} = \frac{27 + 2}{2} = \frac{29}{2} \bmod 17.$$

$29 \equiv 12 \pmod{17}$, and $2^{-1} = 9$, so $\lambda = 12 \cdot 9 = 108 \equiv 6 \pmod{17}$ (since $17 \cdot 6 = 102$).

Step 2: $x_2 = 6^2 - 2 \cdot 3 = 36 - 6 = 30 \equiv 13 \pmod{17}$.

Step 3: $y_2 = 6(3 - 13) - 1 = 6(-10) - 1 = -61 \equiv 7 \pmod{17}$ (since $-61 + 68 = 7$).

So $2Q = (13, 7)$. Check: $13^3 + 26 + 2 = 2225 \equiv 15 \pmod{17}$, and $7^2 = 49 \equiv 15 \pmod{17}$. Correct.

## Special cases

If $y_1 = 0$, the tangent at $P$ is vertical and

$$2P = \mathcal{O}.$$

This happens because such a point is its own inverse. Over $\mathbb{F}_p$, a point with $y = 0$ exists only if $x^3 + ax + b$ has a root in the field.

If $x_1 = y_1 = 0$ cannot occur for a valid nonsingular curve with $b \ne 0$, since $(0,0)$ would require $b = 0$ and then $4a^3 + 27 \cdot 0 \ne 0$ could still hold, but the point $(0,0)$ would have order 2. Such points should be handled by the vertical-tangent rule.

If $2P = \mathcal{O}$ and the implementation represents infinity as `None`, the code must detect $y_1 = 0$ before attempting to invert $2y_1$.

## Efficiency and alternative formulas

The affine doubling formula needs one modular inversion to compute $1/(2y_1)$. In projective or Jacobian coordinates, doubling can be done with multiplications and squarings only, saving the inversion. For Jacobian coordinates $(X : Y : Z)$ with $x = X/Z^2$ and $y = Y/Z^3$, one common doubling formula computes:

$$S = 4X Y^2,$$

$$M = 3X^2 + a Z^4,$$

$$X' = M^2 - 2S,$$

$$Y' = M(S - X') - 8Y^4,$$

$$Z' = 2YZ.$$

Variables:

- $X, Y, Z$ are the Jacobian coordinates of $P$;
- $S, M$ are temporary values;
- $X', Y', Z'$ are the Jacobian coordinates of $2P$;
- $a$ is the curve coefficient.

These formulas are more complex but avoid inversions, and they are the basis of high-performance implementations. They are included here for completeness; the worked examples use affine coordinates for clarity.

## Doubling in scalar multiplication

To see why doubling matters, note the binary expansion of a scalar. For $k = 13$, the binary representation is $1101_2$, so

$$13P = 2(2(2(P)) + P) + P = 8P + 4P + P.$$

The algorithm performs three doublings and two additions. For a 256-bit scalar, it performs about 256 doublings and, on average, 128 additions. Doubling therefore dominates the cost, which is why curve designers optimize it and why curves with efficient doubling formulas are preferred. The full algorithm is in [[Scalar-Multiplication]].

## Python implementation

The following educational function doubles a point over $\mathbb{F}_p$. Dependencies: Python 3.11 or newer, standard library only.

```python
# Educational point doubling over F_p. NOT production code.
p, a, b = 17, 2, 2

def double(P):
    if P is None:
        return None
    x, y = P
    if y == 0:
        return None                       # vertical tangent gives infinity
    lam = (3 * x * x + a) * pow(2 * y, -1, p) % p
    x2 = (lam * lam - 2 * x) % p
    y2 = (lam * (x - x2) - y) % p
    return (x2, y2)

print("2(5,1) =", double((5, 1)))   # (6, 3)
print("2(3,1) =", double((3, 1)))   # (13, 7)
```

Objective and structure: the function handles the identity and the vertical-tangent case, computes the tangent slope, then applies the doubling formulas. `None` represents the point at infinity. Expected output is `(6, 3)` and `(13, 7)`. To test, double the points listed in [[Introduction-to-ECC]] and check the result is one of the 19 valid points. Common errors include forgetting the $y = 0$ case, which causes an inversion of zero, and using the addition slope formula with identical points. Production limitations: affine coordinates leak timing through variable-time inversion; production code uses constant-time projective formulas.

## A second derivation of the slope

The tangent slope can also be derived without calculus, which is useful when working over finite fields where differentiation is not available in the same form. Take two distinct points $(x, y)$ and $(x + h, y')$ on the curve $y^2 = x^3 + ax + b$ and let $h$ approach zero. Both satisfy the curve equation, so subtracting gives

$$(y')^2 - y^2 = (x + h)^3 - x^3 + a h.$$

Factoring the left side as $(y' - y)(y' + y)$ and the right side as $h(3x^2 + 3xh + h^2 + a)$ gives

$$\frac{y' - y}{h} = \frac{3x^2 + 3xh + h^2 + a}{y' + y}.$$

As $h$ tends to zero, $y'$ tends to $y$, and the left side becomes the slope $\lambda$ while the right side becomes $(3x^2 + a)/(2y)$. This matches the result from implicit differentiation and is valid in any field of characteristic not 2.

## Unified formulas

The fact that addition and doubling have different formulas is inconvenient for constant-time implementations: a branch on whether $P = Q$ may leak information about secret data. Unified formulas are designed so that the same expression computes $P + Q$ correctly even when $P = Q$.

For Edwards curves, the addition formulas are complete and work for all inputs, including doubling. This is a major reason why Ed25519 is easier to implement in constant time than ECDSA on a Weierstrass curve. For Weierstrass curves, unified formulas exist but are more complex and often slower than separate formulas.

X25519 avoids the issue entirely by using the Montgomery ladder, where each iteration performs a fixed addition and a fixed doubling and selects values with constant-time conditional swaps. The caller never decides whether two secret points are equal.

## Doubling in Edwards form

For completeness, the doubling formula on a twisted Edwards curve $-x^2 + y^2 = 1 + d x^2 y^2$ is also compact. Given $P = (x_1, y_1)$, the doubled point $(x_2, y_2)$ has

$$x_2 = \frac{2 x_1 y_1}{1 + d x_1^2 y_1^2}, \qquad y_2 = \frac{y_1^2 + x_1^2}{1 - d x_1^2 y_1^2}.$$

Variables: $x_1, y_1$ are the coordinates of $P$; $d$ is the curve constant; $x_2, y_2$ are the coordinates of $2P$; all operations are in the field. These formulas are exception-free when the denominators are nonzero, which holds for valid curve points on the Edwards curves used in cryptography. This is why Ed25519 signing and verification can use a single addition routine for both addition and doubling.

## Additional worked example

Double the point $Q = (6, 3)$ on the toy curve over $\mathbb{F}_{17}$, which is $2G$. The slope is

$$\lambda = \frac{3 \cdot 6^2 + 2}{2 \cdot 3} = \frac{108 + 2}{6} = \frac{110}{6} \bmod 17.$$

Reduce: $110 \bmod 17 = 8$ (since $17 \cdot 6 = 102$), and $6^{-1} \bmod 17 = 3$ (since $6 \cdot 3 = 18 \equiv 1$). So $\lambda = 8 \cdot 3 = 24 \equiv 7 \pmod{17}$.

Then $x = 7^2 - 2 \cdot 6 = 49 - 12 = 37 \equiv 3 \pmod{17}$, and $y = 7(6 - 3) - 3 = 21 - 3 = 18 \equiv 1 \pmod{17}$. So $2(6,3) = (3,1)$, which is $4G$, consistent with the point sequence in [[Scalar-Multiplication]].

## Doubling as a special case of addition

It is instructive to see that the doubling slope formula is the limit of the addition slope formula. For addition,

$$\lambda_{\text{add}} = \frac{y_2 - y_1}{x_2 - x_1}.$$

Let $Q$ approach $P$ along the curve. Both numerator and denominator tend to zero, so we apply the limit. Writing $y_2 = y_1 + \Delta y$ and $x_2 = x_1 + \Delta x$, and using the curve equation, one obtains

$$\frac{\Delta y}{\Delta x} \to \frac{3x_1^2 + a}{2y_1},$$

which is exactly the doubling slope. This is the algebraic version of the geometric statement that the secant becomes the tangent. It also explains why the addition and doubling formulas share the same expressions for $x_3$ and $y_3$: only the slope differs.

In the field $\mathbb{F}_p$, there is no notion of a limit in the analytic sense, but the algebraic identity holds: the tangent line defined by the derivative formula intersects the curve at the third point predicted by the group law. The derivative is computed formally, using the rules of algebra, and the result is a valid field element as long as $2y_1 \ne 0$.

## Point orders and doubling

Doubling is the key operation for determining a point's order. A point $P$ has order $m$ if $mP = \mathcal{O}$ and no smaller positive multiple gives infinity. Because doubling rapidly produces $2P$, $4P$, $8P$, and so on, order-finding algorithms use repeated doubling together with the group order.

For the toy curve with group order 19, every non-identity point has order 19, because 19 is prime. Doubling a point such as $(5,1)$ gives $(6,3)$, then $(3,1)$, and after several doublings the multiples cycle through the group. This can be verified by repeatedly applying the doubling function.

In a cryptographic curve, the group order is composite and we work in a prime-order subgroup. Doubling a point in that subgroup stays in the subgroup. If a point lies outside it, doubling may eventually reveal its small-order component, which is why validation matters.

## A note on characteristic two

Over binary fields $\mathbb{F}_{2^m}$, the short Weierstrass form is replaced by equations such as $y^2 + xy = x^3 + a_2 x^2 + a_6$. The doubling formula is different because the derivative argument changes when $2 = 0$ in the field. These formulas are less common in modern systems, so this note does not develop them; see SEC 1 for the complete set.

## Summary of the doubling rule

Point doubling is the tangent-line version of point addition. Compute the tangent slope $\lambda = (3x_1^2 + a)/(2y_1)$, then use $x_2 = \lambda^2 - 2x_1$ and $y_2 = \lambda(x_1 - x_2) - y_1$. If $y_1 = 0$, the result is the point at infinity. All arithmetic is in the field, so division means multiplication by the modular inverse.

The worked examples in this note used the curve $y^2 \equiv x^3 + 2x + 2 \pmod{17}$ and gave $2(5,1) = (6,3)$, $2(3,1) = (13,7)$, and $2(6,3) = (3,1)$, all verified with an independent implementation. These are the same multiples that appear in the scalar multiplication examples in [[Scalar-Multiplication]].

A reader who has followed [[Point-Addition]] and this note now has the complete group law. The next step is [[Scalar-Multiplication]], which combines additions and doublings to compute $kP$ efficiently, and [[ECDLP]], which explains why reversing that computation is hard.

## References

- [Guide to Elliptic Curve Cryptography](https://doi.org/10.1007/b97644) — Darrel Hankerson, Alfred Menezes, Scott Vanstone, Springer, 2004. Accessed 2026-11-24.
- [Elliptic Curves: Number Theory and Cryptography, 2nd edition](https://doi.org/10.1201/9781420071474) — Lawrence C. Washington, Chapman and Hall/CRC, 2008. Accessed 2026-11-24.
- [SEC 1: Elliptic Curve Cryptography, Version 2.0](https://www.secg.org/sec1-v2.pdf) — Certicom Research, May 2009. Accessed 2026-11-24.
- [RFC 6090: Fundamental Elliptic Curve Cryptography Algorithms](https://www.rfc-editor.org/rfc/rfc6090) — IETF, February 2011. Accessed 2026-11-24.
- [The Arithmetic of Elliptic Curves](https://doi.org/10.1007/978-0-387-09494-6) — Joseph H. Silverman, Springer, 2nd edition, 2009. Accessed 2026-11-24.
- [NIST SP 800-56A Rev. 3: Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Ar3.pdf) — NIST, April 2018. Accessed 2026-11-24.
