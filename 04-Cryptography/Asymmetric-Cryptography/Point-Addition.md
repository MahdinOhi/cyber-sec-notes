---
title: Elliptic Curve Point Addition
aliases:
  - EC point addition
  - Chord-and-tangent addition
tags:
  - cryptography
  - ecc
  - mathematics
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Elliptic Curve Point Addition

> [!info]+ Key idea
>
> Adding two distinct points on an elliptic curve means drawing the line through them, finding its third intersection with the curve, and reflecting that point across the x-axis. The same geometric rule becomes a few field operations that form the core of elliptic-curve arithmetic.

## Introduction

Point addition is the fundamental operation of the elliptic-curve group. It takes two points $P$ and $Q$ on a curve and produces a third point $P + Q$ that is also on the curve. Together with point doubling ([[Point-Doubling]]), it defines the group law described in [[Elliptic-Curve-Mathematics]] and makes scalar multiplication ([[Scalar-Multiplication]]) possible.

This note focuses on the case where $P$ and $Q$ are distinct. It presents the geometric construction, derives the algebraic formulas, walks through numerical examples over a small prime field, handles the special cases, and gives working Python code. The geometry is developed here for intuition; the resulting formulas are what implementations actually use.

## The geometric construction

Over the real numbers, the rule for adding two distinct points $P$ and $Q$ is:

1. Draw the straight line passing through $P$ and $Q$.
2. Because the curve is a cubic, this line meets the curve at exactly one more point, $R'$.
3. Reflect $R'$ across the $x$-axis to obtain $R$.
4. Define $P + Q = R$.

The reflection is essential. Without it, the operation would not have the point at infinity as a proper identity, and associativity would fail in the familiar form.

The following diagram illustrates the construction. The labels describe the steps, and the figure is schematic rather than a plot of specific coordinates.

```mermaid
flowchart LR
    P["Point P"] --> LINE["Draw line through P and Q"]
    Q["Point Q"] --> LINE
    LINE --> THIRD["Find third intersection R prime"]
    THIRD --> REFLECT["Reflect across x-axis"]
    REFLECT --> R["Result R = P plus Q"]
```

The diagram shows the flow from the two input points to the result. In practice, none of this geometry is drawn: the formulas below compute $R$ directly.

## Deriving the algebraic formulas

Let the curve be

$$y^2 = x^3 + ax + b$$

over a field of characteristic not 2 or 3, such as $\mathbb{F}_p$ for a prime $p > 3$. Let $P = (x_1, y_1)$ and $Q = (x_2, y_2)$ be distinct points with $x_1 \ne x_2$.

The slope of the line through them is

$$\lambda = \frac{y_2 - y_1}{x_2 - x_1}.$$

In a prime field, division means multiplying by the modular inverse: $\lambda = (y_2 - y_1) \cdot (x_2 - x_1)^{-1} \bmod p$.

The line through $P$ with slope $\lambda$ has equation $y = \lambda(x - x_1) + y_1$. Substituting into the curve equation and collecting terms gives a cubic in $x$ whose three roots are $x_1$, $x_2$, and the $x$-coordinate $x_3$ of $R'$. The sum of the roots of a monic cubic $x^3 + c_2 x^2 + \cdots$ equals $-c_2$. After substitution the coefficient of $x^2$ is $-\lambda^2$, so

$$x_1 + x_2 + x_3 = \lambda^2,$$

which gives

$$x_3 = \lambda^2 - x_1 - x_2.$$

The $y$-coordinate of the point on the line above $x_3$ is $\lambda(x_3 - x_1) + y_1$. Reflecting across the $x$-axis negates it, so the sum point has

$$y_3 = \lambda(x_1 - x_3) - y_1.$$

Variables:

- $\lambda$ is the slope of the line through $P$ and $Q$;
- $x_1, y_1$ and $x_2, y_2$ are the coordinates of the two input points;
- $a$ and $b$ are the curve coefficients;
- $x_3, y_3$ are the coordinates of the result $P + Q$;
- the point at infinity is written $\mathcal{O}$.

Note that $a$ and $b$ do not appear in the final addition formulas. They matter only for ensuring the points lie on the curve and for doubling.

## Worked example over a small prime field

Use the toy curve

$$y^2 \equiv x^3 + 2x + 2 \pmod{17}$$

with $a = 2$, $b = 2$, $p = 17$. Take $P = (5, 1)$ and $Q = (6, 3)$, both of which lie on the curve (verified in [[Elliptic-Curve-Mathematics]]).

Step 1: compute the slope.

$$\lambda = \frac{y_2 - y_1}{x_2 - x_1} = \frac{3 - 1}{6 - 5} = \frac{2}{1} = 2.$$

Step 2: compute $x_3$.

$$x_3 = \lambda^2 - x_1 - x_2 = 4 - 5 - 6 = -7 \equiv 10 \pmod{17}.$$

Step 3: compute $y_3$.

$$y_3 = \lambda(x_1 - x_3) - y_1 = 2(5 - 10) - 1 = -10 - 1 = -11 \equiv 6 \pmod{17}.$$

So $P + Q = (10, 6)$. Check that this point is on the curve: $x^3 + 2x + 2 = 1000 + 20 + 2 = 1022 \equiv 2 \pmod{17}$ (since $17 \cdot 60 = 1020$), and $y^2 = 36 \equiv 2 \pmod{17}$. It matches.

This result was independently verified with a small Python script during preparation of this note.

### Second example with a modular inverse

Take $P = (0, 6)$ and $Q = (3, 1)$ on the same curve. Both are valid points.

Step 1: the slope is

$$\lambda = \frac{1 - 6}{3 - 0} = \frac{-5}{3} \bmod 17.$$

We need $3^{-1} \bmod 17$. Since $3 \cdot 6 = 18 \equiv 1 \pmod{17}$, the inverse is 6. Thus $\lambda = -5 \cdot 6 = -30 \equiv 4 \pmod{17}$ (because $-30 + 34 = 4$).

Step 2: $x_3 = 4^2 - 0 - 3 = 16 - 3 = 13$.

Step 3: $y_3 = 4(0 - 13) - 6 = -52 - 6 = -58 \equiv 10 \pmod{17}$ (since $-58 + 68 = 10$).

So $P + Q = (13, 10)$. Check: $13^3 + 2 \cdot 13 + 2 = 2197 + 26 + 2 = 2225$, and $2225 \bmod 17 = 15$; $10^2 = 100 \equiv 15 \pmod{17}$. Correct.

## Special cases

Point addition must handle several cases that the basic formulas do not cover.

Adding the point at infinity: $P + \mathcal{O} = P$. The point at infinity is the identity element.

Adding inverse points: if $Q = -P = (x_1, -y_1)$, the line through them is vertical and there is no finite third intersection. Define $P + (-P) = \mathcal{O}$. In code this is detected by $x_1 = x_2$ and $y_1 \equiv -y_2 \pmod p$.

Equal points: if $P = Q$, the slope formula divides by zero. This case is point doubling, handled in [[Point-Doubling]] with the tangent slope $\lambda = (3x_1^2 + a)/(2y_1)$.

Point with $y = 0$: if $y_1 = 0$, then $2P = \mathcal{O}$; this is a doubling case.

These cases must be implemented explicitly. Forgetting the inverse case is a common source of division-by-zero bugs.

## Addition in affine and projective coordinates

The formulas above use affine coordinates $(x, y)$ and require one modular inversion to compute $\lambda$. Modular inversion is relatively expensive, roughly comparable to many multiplications. High-performance implementations therefore use projective or Jacobian coordinates, representing a point as $(X : Y : Z)$ with $x = X/Z^2$ and $y = Y/Z^3$ in Jacobian form. Addition and doubling can then be done with multiplications only, and a single inversion is deferred until the final result is needed.

The trade-off is more complicated formulas and more temporary variables. For educational purposes, affine coordinates are clearer; for production, constant-time projective formulas are standard. See [[ECC-Security-Considerations]] for side-channel concerns.

## The commutative group property

Point addition is commutative: $P + Q = Q + P$. Geometrically, the line through $P$ and $Q$ is the same as the line through $Q$ and $P$. Algebraically, swapping the points negates both numerator and denominator of $\lambda$, leaving it unchanged, and the formulas are symmetric in $x_1$ and $x_2$.

Associativity, $(P + Q) + R = P + (Q + R)$, is much harder to prove geometrically but follows from the algebraic theory of the group law. It is essential because it makes repeated addition well-defined and enables scalar multiplication.

## Python implementation

The following educational function implements point addition over $\mathbb{F}_p$. Dependencies: Python 3.11 or newer, standard library only.

```python
# Educational point addition over F_p. NOT production code.
p, a, b = 17, 2, 2

def add(P, Q):
    if P is None:
        return Q
    if Q is None:
        return P
    x1, y1 = P
    x2, y2 = Q
    if x1 == x2 and (y1 + y2) % p == 0:
        return None                      # P + (-P) = infinity
    if x1 == x2 and y1 == y2:
        lam = (3 * x1 * x1 + a) * pow(2 * y1, -1, p) % p
    else:
        lam = (y2 - y1) * pow(x2 - x1, -1, p) % p
    x3 = (lam * lam - x1 - x2) % p
    y3 = (lam * (x1 - x3) - y1) % p
    return (x3, y3)

print("(5,1) + (6,3) =", add((5, 1), (6, 3)))   # (10, 6)
print("(0,6) + (3,1) =", add((0, 6), (3, 1)))   # (13, 10)
print("(5,1) + (5,16)=", add((5, 1), (5, 16)))  # None
```

Objective and structure: the function checks identity and inverse cases, selects the ordinary or doubling slope, then applies the formulas. `None` represents the point at infinity. Expected output is `(10, 6)`, `(13, 10)`, and `None` for the inverse pair. To test, add any two points listed in [[Introduction-to-ECC]] and verify the result is also on the curve. Common errors include using a non-invertible denominator (which signals a missed special case) and forgetting to reduce modulo $p$ at each step. Production limitations: affine coordinates and variable-time inversion make this unsuitable for real keys; use a constant-time library.

## A geometric derivation of the formulas

The algebraic formulas can be derived directly from the geometry. Consider the line through $P = (x_1, y_1)$ and $Q = (x_2, y_2)$ with slope $\lambda$:

$$y = \lambda(x - x_1) + y_1.$$

Substituting into the curve equation $y^2 = x^3 + ax + b$ gives

$$(\lambda(x - x_1) + y_1)^2 = x^3 + ax + b.$$

Expanding and moving everything to one side produces a monic cubic polynomial in $x$. Because $P$ and $Q$ lie on both the line and the curve, $x_1$ and $x_2$ are two roots. Let the third root be $x_3$. For a monic cubic $x^3 + c_2 x^2 + c_1 x + c_0$, the sum of the roots equals $-c_2$. In the expanded equation, the coefficient of $x^2$ is $-\lambda^2$, so

$$x_1 + x_2 + x_3 = \lambda^2.$$

Rearranging gives $x_3 = \lambda^2 - x_1 - x_2$, which is the formula used above. The $y$-coordinate on the line at $x_3$ is $\lambda(x_3 - x_1) + y_1$, and reflecting across the $x$-axis negates it, giving $y_3 = \lambda(x_1 - x_3) - y_1$.

This derivation shows that the formulas are not arbitrary; they are a direct translation of the chord-and-reflect rule into algebra. It also shows why the same formulas work for doubling: the tangent line is simply the limiting case where the two roots $x_1$ and $x_2$ coincide.

## Addition in Jacobian coordinates

Affine addition requires one inversion. In Jacobian coordinates, a point $(x, y)$ is represented by $(X, Y, Z)$ with $x = X/Z^2$ and $y = Y/Z^3$. The formulas for adding two points avoid inversion; here is one standard set for a short Weierstrass curve.

Let $P = (X_1, Y_1, Z_1)$ and $Q = (X_2, Y_2, Z_2)$. Define

$$U_1 = X_1 Z_2^2, \qquad U_2 = X_2 Z_1^2,$$

$$S_1 = Y_1 Z_2^3, \qquad S_2 = Y_2 Z_1^3,$$

$$H = U_2 - U_1, \qquad R = S_2 - S_1.$$

If $H = 0$ and $R = 0$, the points are equal and doubling formulas apply. Otherwise,

$$X_3 = R^2 - H^3 - 2U_1 H^2,$$

$$Y_3 = R(U_1 H^2 - X_3) - S_1 H^3,$$

$$Z_3 = H Z_1 Z_2.$$

Variables: $U_i$ and $S_i$ are scaled coordinates, $H$ and $R$ are differences, and $(X_3, Y_3, Z_3)$ is the result in Jacobian form. The final conversion to affine requires computing $1/Z_3$ once.

These formulas are longer but use only multiplications and squarings. They are the basis of high-performance implementations. They are presented for completeness; the worked examples use affine coordinates for clarity.

## Comparing addition and doubling costs

In affine coordinates, one point addition needs one inversion, one multiplication for the slope, and a few more multiplications. Inversion dominates the cost. In Jacobian coordinates, addition needs roughly 16 field multiplications, while doubling needs about 8, depending on the exact formulas. This is why doubling is cheaper, and why the double-and-add algorithm's one doubling per bit is more efficient than an addition per bit would be.

The Montgomery ladder used by X25519 has a different profile: each step performs one addition and one doubling with a fixed pattern, and because it works with a single coordinate, its constants are small. This contributes to X25519's speed.

## Common implementation errors

Point addition code is a frequent source of bugs. The most common errors are failing to detect the inverse case, which causes an inversion of zero; forgetting to reduce modulo $p$ after every operation, which causes overflow in fixed-width arithmetic; using the doubling slope when points are distinct or vice versa; and mishandling the point at infinity in projective coordinates, where $Z = 0$.

Testing should include known points from the curve, the identity case, the inverse case, and the doubling case. Cross-checking against an independent implementation or standard test vectors is essential. A single sign error in the $y_3$ formula produces a point that is still on the curve but is the negation of the expected result, which can pass a superficial curve-membership check.

## Worked example with a negative slope

A third example reinforces the reduction of negative values. Take $P = (0, 11)$ and $Q = (9, 1)$ on the toy curve over $\mathbb{F}_{17}$. Both are valid points from [[Introduction-to-ECC]].

The slope is

$$\lambda = \frac{1 - 11}{9 - 0} = \frac{-10}{9} \bmod 17.$$

The inverse of 9 modulo 17 is 2, because $9 \cdot 2 = 18 \equiv 1$. Therefore $\lambda = -10 \cdot 2 = -20 \equiv 14 \pmod{17}$ (since $-20 + 34 = 14$).

Then $x_3 = 14^2 - 0 - 9 = 196 - 9 = 187$, and $187 \bmod 17 = 0$ (since $17 \cdot 11 = 187$). So $x_3 = 0$.

Finally, $y_3 = 14(0 - 0) - 11 = -11 \equiv 6 \pmod{17}$. So $P + Q = (0, 6)$. Check that this is on the curve: $0^3 + 0 + 2 = 2$, and $6^2 = 36 \equiv 2 \pmod{17}$. Correct.

Notice that the result $(0, 6)$ is the negation of the input $P = (0, 11)$, which is a legitimate outcome. Adding points can produce any point on the curve, including one of the inputs.

## Associativity consequences

Because point addition is associative, the expression $P + Q + R$ is unambiguous, and scalar multiplication $kP$ is well-defined as repeated addition regardless of grouping. This is what allows double-and-add to work: the identity $2(2P) = 4P$ holds without ambiguity.

If associativity failed, the entire algebraic structure would collapse. Cryptographic protocols rely on identities such as $a(bP) = b(aP) = (ab)P$, which follow from associativity and commutativity. Every ECDH and ECDSA computation depends on these identities.

## Testing the group law

A simple test harness for point addition should check closure, commutativity, identity, inverses, and associativity over all points of a small curve.

```python
# Educational group-law property test on a tiny curve.
p, a, b = 17, 2, 2
G = (5, 1)

# Reuse the add() function from the main implementation above.
# Checks over a few points from the curve listing.
P, Q = (5, 1), (6, 3)
assert add(P, Q) == add(Q, P)              # commutativity
assert add(P, None) == P                   # identity
assert add(P, (5, 16)) is None             # inverse
assert add(add(P, Q), G) == add(P, add(Q, G))  # associativity
print("group-law properties hold")
```

Objective and structure: the assertions test the defining properties of an abelian group. Expected output is `group-law properties hold`. To test, replace $P$ and $Q$ with other points from [[Introduction-to-ECC]]. Production limitations: this covers a tiny curve only; real validation uses standard test vectors and extensive randomized testing.

## References

- [Guide to Elliptic Curve Cryptography](https://doi.org/10.1007/b97644) — Darrel Hankerson, Alfred Menezes, Scott Vanstone, Springer, 2004. Accessed 2026-11-24.
- [Elliptic Curves: Number Theory and Cryptography, 2nd edition](https://doi.org/10.1201/9781420071474) — Lawrence C. Washington, Chapman and Hall/CRC, 2008. Accessed 2026-11-24.
- [SEC 1: Elliptic Curve Cryptography, Version 2.0](https://www.secg.org/sec1-v2.pdf) — Certicom Research, May 2009. Accessed 2026-11-24.
- [RFC 6090: Fundamental Elliptic Curve Cryptography Algorithms](https://www.rfc-editor.org/rfc/rfc6090) — IETF, February 2011. Accessed 2026-11-24.
- [The Arithmetic of Elliptic Curves](https://doi.org/10.1007/978-0-387-09494-6) — Joseph H. Silverman, Springer, 2nd edition, 2009. Accessed 2026-11-24.
- [NIST SP 800-56A Rev. 3: Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Ar3.pdf) — NIST, April 2018. Accessed 2026-11-24.
- [RFC 4492: Elliptic Curve Cryptography (ECC) Cipher Suites for Transport Layer Security (TLS)](https://www.rfc-editor.org/rfc/rfc4492) — IETF, May 2006. Accessed 2026-11-24.
