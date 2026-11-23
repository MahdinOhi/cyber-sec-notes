---
title: Elliptic Curve Mathematics
aliases:
  - EC mathematics
  - Weierstrass equation
  - Group law on elliptic curves
tags:
  - cryptography
  - ecc
  - mathematics
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Elliptic Curve Mathematics

> [!info]+ Key idea
>
> Elliptic-curve cryptography rests on a smooth cubic curve whose points form an abelian group under a geometric chord-and-tangent rule. The algebraic formulas derived from that geometry turn the group law into efficient arithmetic, which is why curves can be used for keys and signatures.

## Introduction

This note develops the mathematics of elliptic curves from the ground up. The goal is to show how a geometric picture becomes an algebraic group law, and how that group law becomes the arithmetic used in [[Point-Addition]], [[Point-Doubling]], and [[Scalar-Multiplication]]. We work first over the real numbers to build intuition, then state how the same equations apply over a finite field.

The treatment assumes modular arithmetic and basic group theory from Module 1. Every major equation is followed by a definition of its variables and a numerical illustration where practical.

## The Weierstrass equation

An elliptic curve over a field $K$ is given by the general Weierstrass equation

$$y^2 + a_1 xy + a_3 y = x^3 + a_2 x^2 + a_4 x + a_6,$$

where $a_1, a_2, a_3, a_4, a_6 \in K$. For fields of characteristic not 2 or 3, which includes the prime fields used in mainstream ECC, this simplifies by a change of variables to the short Weierstrass form

$$y^2 = x^3 + ax + b,$$

where:

- $x, y \in K$ are the coordinates of a point;
- $a, b \in K$ are constants defining the curve;
- $K$ is the underlying field, either the real numbers $\mathbb{R}$ for intuition or a finite field $\mathbb{F}_p$ for cryptography.

The curve also includes one extra point, the point at infinity $\mathcal{O}$, which is treated as the identity of the group.

### Nonsingularity

For the curve to be an elliptic curve, it must be nonsingular, meaning it has no cusp (a sharp point) or node (a self-intersection). Algebraically, this is equivalent to the discriminant

$$\Delta = -16(4a^3 + 27b^2)$$

being nonzero. In a field of characteristic not 2 or 3, this is usually stated as

$$4a^3 + 27b^2 \ne 0.$$

If the discriminant is zero, the curve is singular and the group law breaks down; such curves are not used in cryptography.

Worked check: for the toy curve $y^2 = x^3 + 2x + 2$ over $\mathbb{F}_{17}$ from [[Introduction-to-ECC]], $a = 2$ and $b = 2$, so

$$4a^3 + 27b^2 = 4 \cdot 8 + 27 \cdot 4 = 32 + 108 = 140 \equiv 4 \pmod{17},$$

which is nonzero, so the curve is nonsingular.

## Points and the point at infinity

A point on the curve is a pair $(x, y)$ satisfying the equation, plus the special point $\mathcal{O}$. Over the real numbers, the curve has a shape symmetric about the $x$-axis: if $(x, y)$ is on the curve, so is $(x, -y)$, because the equation contains $y^2$.

The point at infinity $\mathcal{O}$ is not an ordinary coordinate pair. It can be understood as the limit of points going off to infinity along the vertical direction. In the group law it plays the role of zero: $P + \mathcal{O} = P$ for all $P$. It is also the result of adding a point to its reflection: $P + (-P) = \mathcal{O}$.

Projective coordinates give a formal way to represent $\mathcal{O}$. Instead of affine coordinates $(x, y)$, use triples $(X : Y : Z)$ with $x = X/Z$ and $y = Y/Z$ when $Z \ne 0$. The point at infinity corresponds to $Z = 0$. Implementations often use projective or Jacobian coordinates internally to avoid modular inversions, which are expensive.

## The chord-and-tangent group law

The group law has a geometric definition over the reals.

Given two distinct points $P$ and $Q$ on the curve:

1. Draw the line through $P$ and $Q$.
2. This line meets the curve at exactly one more point $R'$ (counting multiplicity).
3. Reflect $R'$ across the $x$-axis to obtain $R$.
4. Define $P + Q = R$.

Given a single point $P$ with $y_P \ne 0$:

1. Draw the tangent line to the curve at $P$.
2. It meets the curve at one more point $R'$.
3. Reflect $R'$ to obtain $R = 2P$.

Special cases:

- If $Q = -P$ (that is, $Q = (x_P, -y_P)$), the line through them is vertical and there is no third finite intersection. Define $P + (-P) = \mathcal{O}$.
- If $P = \mathcal{O}$, define $\mathcal{O} + Q = Q$.
- If $P = Q$ and $y_P = 0$, the tangent is vertical and $2P = \mathcal{O}$.

The reason for reflecting across the $x$-axis is to make the group law associative and to give the desired identity. Without the reflection, the resulting operation would not satisfy the group axioms in the usual form.

### Why a line meets the curve in three points

Substituting the equation of a line $y = \lambda x + \nu$ into the curve equation $y^2 = x^3 + ax + b$ gives

$$(\lambda x + \nu)^2 = x^3 + ax + b,$$

which expands to a cubic polynomial in $x$:

$$x^3 - \lambda^2 x^2 + (a - 2\lambda\nu)x + (b - \nu^2) = 0.$$

A cubic has exactly three roots over an algebraically closed field, counted with multiplicity. Since $P$ and $Q$ are two of them, the third root gives $R'$. This is the algebraic reason the construction works and leads directly to the addition formulas.

## Algebraic formulas for point addition

Let $P = (x_1, y_1)$ and $Q = (x_2, y_2)$ be two distinct points with $x_1 \ne x_2$, on a curve $y^2 = x^3 + ax + b$ over a field of characteristic not 2 or 3. Define the slope

$$\lambda = \frac{y_2 - y_1}{x_2 - x_1},$$

where the division is performed in the field (over $\mathbb{F}_p$, it means multiplying by the modular inverse of the denominator). Then the sum $R = P + Q = (x_3, y_3)$ is

$$x_3 = \lambda^2 - x_1 - x_2,$$

$$y_3 = \lambda(x_1 - x_3) - y_1.$$

Variables:

- $\lambda$ is the slope of the line through $P$ and $Q$;
- $x_3, y_3$ are the coordinates of the resulting point;
- $a$ is the curve coefficient (it does not appear in the addition formula but appears in doubling).

Worked example over $\mathbb{F}_{17}$ with the toy curve $a = 2$, $b = 2$: let $P = (5, 1)$ and $Q = (6, 3)$. Both satisfy $y^2 \equiv x^3 + 2x + 2 \pmod{17}$.

The slope is

$$\lambda = \frac{3 - 1}{6 - 5} = \frac{2}{1} = 2.$$

Then

$$x_3 = 2^2 - 5 - 6 = 4 - 11 = -7 \equiv 10 \pmod{17},$$

$$y_3 = 2(5 - 10) - 1 = 2(-5) - 1 = -11 \equiv 6 \pmod{17}.$$

So $P + Q = (10, 6)$. This matches the result computed by an independent small Python script during preparation of this note. Full details are in [[Point-Addition]].

## Algebraic formulas for point doubling

When $P = Q$, the slope is that of the tangent line. Implicit differentiation of $y^2 = x^3 + ax + b$ gives $2y\,dy/dx = 3x^2 + a$, so

$$\lambda = \frac{3x_1^2 + a}{2y_1},$$

and the same formulas for $x_3$ and $y_3$ apply. Here $a$ is the curve coefficient and $(x_1, y_1)$ are the coordinates of $P$. The condition $y_1 \ne 0$ is required; if $y_1 = 0$ the tangent is vertical and $2P = \mathcal{O}$. The doubling formula is treated fully in [[Point-Doubling]].

Worked example: double $P = (5, 1)$ on the toy curve with $a = 2$ over $\mathbb{F}_{17}$. The slope is

$$\lambda = \frac{3 \cdot 5^2 + 2}{2 \cdot 1} = \frac{75 + 2}{2} = \frac{77}{2} \bmod 17.$$

Since $2^{-1} \bmod 17 = 9$ (because $2 \cdot 9 = 18 \equiv 1$), we have $\lambda = 77 \cdot 9 = 693 \equiv 13 \pmod{17}$. Then

$$x_3 = 13^2 - 2 \cdot 5 = 169 - 10 = 159 \equiv 6 \pmod{17},$$

$$y_3 = 13(5 - 6) - 1 = -13 - 1 = -14 \equiv 3 \pmod{17}.$$

So $2P = (6, 3)$, consistent with [[Introduction-to-ECC]].

## Group structure over finite fields

Over a finite field $\mathbb{F}_p$, the set of points on an elliptic curve forms a finite abelian group. Its order (number of points) is denoted $\#E(\mathbb{F}_p)$ or $N$. Hasse's theorem bounds it:

$$|N - (p + 1)| \le 2\sqrt{p}.$$

For the toy curve, $p = 17$ and $N = 19$, so $N - (p+1) = 19 - 18 = 1$, and $2\sqrt{17} \approx 8.25$, so the bound holds.

By the structure theorem for finite abelian groups, $E(\mathbb{F}_p)$ is isomorphic either to a cyclic group $\mathbb{Z}_m$ or to a product $\mathbb{Z}_{n_1} \times \mathbb{Z}_{n_2}$ where $n_1$ divides $n_2$. Cryptography normally works in a cyclic subgroup of large prime order $n$. The cofactor is

$$h = \frac{N}{n}.$$

When $h = 1$, the whole group has prime order. When $h > 1$, implementations must take care to use points in the prime-order subgroup and to validate received points. See [[Curve-Parameters]] and [[Elliptic-Curves-over-Finite-Fields]].

## Other curve models

The short Weierstrass form is not the only way to represent an elliptic curve. Other models are used for efficiency or special properties:

- Montgomery form $v^2 = u^3 + Au^2 + u$, used by Curve25519 and X25519 ([[Curve25519]], [[X25519]]). It allows fast arithmetic using only the $u$-coordinate.
- Twisted Edwards form $-x^2 + y^2 = 1 + dx^2y^2$, used by Ed25519 ([[Ed25519]]). It has complete, exception-free addition formulas that are naturally constant-time.
- Legendre and Huff forms, used in some specialized protocols.

These models are birationally equivalent to Weierstrass form, meaning there are rational maps between them, so they describe the same underlying curve group but with different coordinate representations.

## The group law in code

The following educational Python function implements point addition and doubling over $\mathbb{F}_p$ using the formulas above. Dependencies: Python 3.11 or newer, standard library only. It uses `pow(x, -1, p)` for modular inverse, which requires Python 3.8 or newer.

```python
# Educational elliptic-curve arithmetic over F_p. NOT production code.
p, a, b = 17, 2, 2  # tiny toy curve

def inverse(x):
    return pow(x % p, -1, p)

def point_add(P, Q):
    if P is None:
        return Q
    if Q is None:
        return P
    x1, y1 = P
    x2, y2 = Q
    if x1 == x2 and (y1 + y2) % p == 0:
        return None  # point at infinity
    if P == Q:
        lam = (3 * x1 * x1 + a) * inverse(2 * y1) % p
    else:
        lam = (y2 - y1) * inverse(x2 - x1) % p
    x3 = (lam * lam - x1 - x2) % p
    y3 = (lam * (x1 - x3) - y1) % p
    return (x3, y3)

print("(5,1) + (6,3) =", point_add((5, 1), (6, 3)))  # (10, 6)
print("2(5,1)       =", point_add((5, 1), (5, 1)))  # (6, 3)
```

Objective and structure: `point_add` handles the identity, inverses, doubling, and ordinary addition, applying the formulas derived above. The `None` value represents $\mathcal{O}$. Expected output is `(5,1) + (6,3) = (10, 6)` and `2(5,1) = (6, 3)`. To test, try other point pairs from [[Introduction-to-ECC]] and verify the result is one of the 19 valid points. Common errors include forgetting the inverse case, which causes division by zero, and using a singular curve. Production limitations: affine coordinates require a modular inversion per operation, which is slow; real implementations use projective coordinates and constant-time formulas.

## Singular curves and why they are excluded

The requirement $4a^3 + 27b^2 \ne 0$ deserves explanation. When it fails, the polynomial $x^3 + ax + b$ has a repeated root, and the curve has a singular point where it is not smooth. There are two types.

A cusp occurs when $a = b = 0$, giving $y^2 = x^3$. Near the origin the curve has a sharp point. The set of nonsingular points can be given a group structure, but it is isomorphic to the additive group of the field, on which the discrete logarithm is trivial.

A node occurs when $a$ and $b$ satisfy $4a^3 + 27b^2 = 0$ with $a \ne 0$. The curve crosses itself at one point. The nonsingular points form a group isomorphic to the multiplicative group of the field or a related quadratic extension, where index calculus applies.

In both cases the group law is either undefined at the singular point or the resulting discrete logarithm problem is easy. This is why singular curves are excluded from cryptography. The check is cheap and should be part of any parameter validation; see [[Curve-Parameters]].

Worked check of a singular case: take $a = 0$ and $b = 0$ over $\mathbb{F}_{17}$. Then $4a^3 + 27b^2 = 0$, so the curve $y^2 = x^3$ is singular and must not be used. Compare with the toy curve $a = 2$, $b = 2$, where the discriminant expression is 4 modulo 17, so the curve is valid.

## Projective and Jacobian coordinates

The affine formulas for point addition and doubling require a modular inversion to compute a slope. Inversion is expensive: with the extended Euclidean algorithm it costs considerably more than a multiplication. Since a scalar multiplication performs hundreds of additions and doublings, avoiding inversions matters.

Projective coordinates represent an affine point $(x, y)$ as a triple $(X : Y : Z)$ with $x = X/Z$ and $y = Y/Z$. Jacobian coordinates use $x = X/Z^2$ and $y = Y/Z^3$, which gives slightly faster formulas. The point at infinity is represented by $Z = 0$.

In these systems, addition and doubling are expressed using only multiplications, squarings, and additions in the field. A single inversion is needed at the very end to convert the result back to affine coordinates. For a scalar multiplication with 256 doublings, this replaces roughly 256 inversions with one, a large speedup.

The trade-off is more complex formulas and more temporary variables, which increases the risk of implementation errors and can complicate constant-time behavior. RFC 7748's X25519 avoids the problem differently, using Montgomery coordinates that track only a ratio and thus need no inversion until the final step.

## The group law over extension fields

Although this note focuses on prime fields, the same Weierstrass equation and group law work over any field of characteristic not 2 or 3, including extension fields $\mathbb{F}_{p^m}$. Some pairing-based protocols deliberately use curves over extension fields. The MOV attack, mentioned in [[ECDLP]], uses a pairing to move a discrete logarithm from an elliptic-curve group into a finite field extension, which is why embedding degree matters.

For characteristic 2 fields $\mathbb{F}_{2^m}$, the short Weierstrass form is not valid and other equations are used, as noted in [[Elliptic-Curves-over-Finite-Fields]]. The group law still holds but the formulas differ.

## Associativity and the chord rule

Commutativity of the chord-and-tangent rule is visually obvious: the line through $P$ and $Q$ is the same as the line through $Q$ and $P$. Associativity is not visually obvious. A geometric proof involves showing that two different ways of drawing lines through three points lead to the same final reflected point, with careful handling of the special cases where lines become vertical or points coincide.

An algebraic proof uses the fact that the group law corresponds to addition in the Picard group of the curve, a construction from algebraic geometry. For the purposes of this series, it is enough to accept that associativity holds for a nonsingular cubic; this has been rigorously established and is the foundation of all elliptic-curve arithmetic.

## References

- [Guide to Elliptic Curve Cryptography](https://doi.org/10.1007/b97644) — Darrel Hankerson, Alfred Menezes, Scott Vanstone, Springer, 2004. Accessed 2026-11-24.
- [Elliptic Curves: Number Theory and Cryptography, 2nd edition](https://doi.org/10.1201/9781420071474) — Lawrence C. Washington, Chapman and Hall/CRC, 2008. Accessed 2026-11-24.
- [SEC 1: Elliptic Curve Cryptography, Version 2.0](https://www.secg.org/sec1-v2.pdf) — Certicom Research, May 2009. Accessed 2026-11-24.
- [RFC 6090: Fundamental Elliptic Curve Cryptography Algorithms](https://www.rfc-editor.org/rfc/rfc6090) — IETF, February 2011. Accessed 2026-11-24.
- [The Arithmetic of Elliptic Curves](https://doi.org/10.1007/978-0-387-09494-6) — Joseph H. Silverman, Springer, 2nd edition, 2009. Accessed 2026-11-24.
- [NIST SP 800-56A Rev. 3: Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Ar3.pdf) — NIST, April 2018. Accessed 2026-11-24.
