---
title: Elliptic Curves over Finite Fields
aliases:
  - EC over finite fields
  - Point counting
tags:
  - cryptography
  - ecc
  - finite-fields
  - mathematics
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Elliptic Curves over Finite Fields

> [!info]+ Key idea
>
> Elliptic-curve cryptography uses curves defined over finite fields, where the points form a finite group whose size is close to the field size. Hasse's theorem bounds that size, and the subgroup order and cofactor determine both security and the care needed when validating points.

## Introduction

The geometric picture of an elliptic curve over the real numbers is useful for intuition, but cryptography needs finite sets. A finite field (also called a Galois field) is a field with finitely many elements, so arithmetic stays inside a closed set. For prime fields $\mathbb{F}_p$, elements are the integers $0$ through $p-1$ with addition and multiplication modulo $p$.

When an elliptic curve is defined over a finite field, only finitely many points satisfy the equation. These points form a finite abelian group, which is the structure used in all elliptic-curve protocols. This note explains how curves are defined over prime fields and binary fields, how to count points, what Hasse's theorem says, how group order affects security, and how to enumerate points in code.

The group law itself is covered in [[Elliptic-Curve-Mathematics]], [[Point-Addition]], and [[Point-Doubling]].

## Prime fields and binary fields

Two families of finite fields are used in ECC.

Prime fields $\mathbb{F}_p$, where $p$ is a prime. Elements are integers modulo $p$, and the curve is usually given by

$$y^2 \equiv x^3 + ax + b \pmod p.$$

Most modern curves, including secp256r1, secp256k1, and Curve25519 (in Montgomery form), use prime fields. The prime is often chosen with a special shape, such as $2^{255} - 19$, to make modular reduction fast; see [[Curve25519]].

Binary fields $\mathbb{F}_{2^m}$, where elements are polynomials of degree less than $m$ with coefficients in $\{0,1\}$, and arithmetic is done modulo an irreducible polynomial. The curve equation uses slightly different forms, such as $y^2 + xy = x^3 + a_2x^2 + a_6$, because the short Weierstrass form is not valid in characteristic 2. Binary-field curves were once popular for hardware efficiency but are less common in new designs. NIST recommends the binary curves B-233, B-283, B-409, and B-571 in FIPS 186-5, but most new deployments prefer prime fields.

This note focuses on prime fields because they dominate current practice.

## Counting points

Given $p$, $a$, and $b$, we can count the number of affine points $(x, y)$ with $y^2 \equiv x^3 + ax + b \pmod p$. For each $x \in \mathbb{F}_p$, compute the right-hand side $r = x^3 + ax + b \bmod p$. Then:

- if $r = 0$, there is exactly one solution $y = 0$;
- if $r$ is a nonzero quadratic residue modulo $p$ (a value that has a square root), there are two solutions $y$ and $p - y$;
- if $r$ is a quadratic non-residue, there are no solutions.

Quadratic residuosity can be tested with Euler's criterion: $r$ is a residue if $r^{(p-1)/2} \equiv 1 \pmod p$, and a non-residue if $r^{(p-1)/2} \equiv -1 \pmod p$.

The total number of points in the group, including the point at infinity $\mathcal{O}$, is

$$N = \#E(\mathbb{F}_p) = 1 + \sum_{x \in \mathbb{F}_p} \left(1 + \left(\frac{x^3 + ax + b}{p}\right)\right),$$

where:

- $N$ is the group order;
- the leading 1 counts $\mathcal{O}$;
- the Legendre symbol $\left(\frac{r}{p}\right)$ equals 1 if $r$ is a nonzero quadratic residue, $-1$ if it is a non-residue, and 0 if $r \equiv 0 \pmod p$;
- the sum runs over all field elements $x$.

This formula is a compact way of stating the counting rule above.

### Worked point-counting example

Use the toy curve $y^2 \equiv x^3 + 2x + 2 \pmod{17}$. Compute $r(x) = x^3 + 2x + 2 \bmod 17$ for each $x$ and determine whether it is a square.

The quadratic residues modulo 17 (nonzero squares) are $1, 2, 4, 8, 9, 13, 15, 16$. For each $x$:

- $x = 0$: $r = 2$, which is a residue, two points $(0,6)$ and $(0,11)$.
- $x = 1$: $r = 1 + 2 + 2 = 5$, non-residue, no points.
- $x = 2$: $r = 8 + 4 + 2 = 14$, non-residue, no points.
- $x = 3$: $r = 27 + 6 + 2 = 35 \equiv 1$, residue, two points $(3,1)$ and $(3,16)$.
- $x = 4$: $r = 64 + 8 + 2 = 74 \equiv 6$, non-residue.
- $x = 5$: $r = 125 + 10 + 2 = 137 \equiv 1$, residue, two points $(5,1)$ and $(5,16)$.
- $x = 6$: $r = 216 + 12 + 2 = 230 \equiv 9$, residue, two points $(6,3)$ and $(6,14)$.
- $x = 7$: $r = 343 + 14 + 2 = 359 \equiv 2$, residue, two points $(7,6)$ and $(7,11)$.
- $x = 8$: $r = 512 + 16 + 2 = 530 \equiv 3$, non-residue.
- $x = 9$: $r = 729 + 18 + 2 = 749 \equiv 1$, residue, two points $(9,1)$ and $(9,16)$.
- $x = 10$: $r = 1000 + 20 + 2 = 1022 \equiv 2$, residue, two points $(10,6)$ and $(10,11)$.
- $x = 11$: $r = 1331 + 22 + 2 = 1355$; $17 \cdot 79 = 1343$, remainder 12, a non-residue, so no points.
- $x = 12$: $1728 + 24 + 2 = 1754$; $17 \cdot 103 = 1751$, remainder 3, non-residue.
- $x = 13$: $2197 + 26 + 2 = 2225$; $17 \cdot 130 = 2210$, remainder 15, residue, two points $(13,7)$ and $(13,10)$.
- $x = 14$: $2744 + 28 + 2 = 2774$; $17 \cdot 163 = 2771$, remainder 3, non-residue.
- $x = 15$: $3375 + 30 + 2 = 3407$; $17 \cdot 200 = 3400$, remainder 7, non-residue.
- $x = 16$: $4096 + 32 + 2 = 4130$; $17 \cdot 242 = 4114$, remainder 16, residue, two points $(16,4)$ and $(16,13)$.

Counting: 9 values of $x$ give two points each = 18 affine points, plus $\mathcal{O}$ gives $N = 19$. This matches [[Introduction-to-ECC]] and the independent computation. Because 19 is prime, the entire group is cyclic of prime order, and any non-identity point generates it.

> [!warning]+ Toy parameters only
>
> A curve over $\mathbb{F}_{17}$ with 19 points offers no security. The counting procedure is identical for real curves over $\mathbb{F}_p$ with $p$ about $2^{256}$, but enumerating points by brute force is then impossible. Real point counts are computed with sophisticated algorithms such as Schoof's algorithm.

## Hasse's theorem

Counting points by enumeration is infeasible for cryptographic field sizes, but we do not need the exact count by hand. Hasse's theorem gives a tight bound:

$$|N - (p + 1)| \le 2\sqrt{p},$$

where:

- $N = \#E(\mathbb{F}_p)$ is the group order;
- $p$ is the field prime;
- the difference $t = p + 1 - N$ is called the trace of Frobenius.

The theorem says the group order is close to $p + 1$, within about $2\sqrt{p}$. For a 256-bit prime, $2\sqrt{p} \approx 2^{129}$, which is tiny relative to $p$. So a 256-bit curve has a group order of about $2^{256}$, which is what gives roughly 128-bit security against Pollard rho.

For the toy curve, $t = 17 + 1 - 19 = -1$, and $|t| = 1 \le 2\sqrt{17} \approx 8.25$, consistent with the theorem.

## Subgroups, order, and cofactor

Security usually relies on a cyclic subgroup of large prime order $n$, not necessarily the whole group. Let $G$ be a point of prime order $n$. Then $n$ divides $N$, and the cofactor is

$$h = \frac{N}{n}.$$

Cases:

- If $h = 1$, the whole group has prime order and every point (except $\mathcal{O}$) generates it. This is the cleanest case.
- If $h > 1$, the group contains smaller subgroups. An attacker who sends a point of small order can learn information about a private scalar during key exchange. Implementations must either check that received points lie in the prime-order subgroup or multiply by $h$ to clear small-order components. See [[Finite-Field-Diffie-Hellman]] for the analogous issue and [[X25519]] for how clamping addresses it.

Example: Curve25519 has $N = 8n$ with $n$ a large prime and cofactor $h = 8$. X25519 clears the cofactor by using scalars that are multiples of 8 and by checking for all-zero output.

## Group structure and the embedding degree

By the structure theorem, $E(\mathbb{F}_p)$ is isomorphic to $\mathbb{Z}_{n_1} \times \mathbb{Z}_{n_2}$ with $n_1 \mid n_2$. When the group order is prime, it is simply $\mathbb{Z}_N$.

Another security-relevant quantity is the embedding degree $k$: the smallest positive integer such that $n$ divides $p^k - 1$. If $k$ is small, the MOV attack (Menezes-Okamoto-Vanstone) can move the ECDLP into a finite field where index calculus applies, breaking the curve. Safe curves require a large embedding degree. Curve25519's generation enforces an embedding degree greater than $(n-1)/100$, as described in RFC 7748 Appendix A. See [[Curve-Parameters]] and [[ECC-Security-Considerations]].

## Point counting in Python

The following educational code enumerates the points of a small curve and prints the group order. Dependencies: Python 3.11 or newer, standard library only.

```python
# Educational point enumeration. NOT for real curve sizes.
p, a, b = 17, 2, 2

def legendre(r):
    r %= p
    if r == 0:
        return 0
    return 1 if pow(r, (p - 1) // 2, p) == 1 else -1

def sqrt_mod(r):
    r %= p
    for y in range(p):
        if (y * y) % p == r:
            return y
    return None

points = [None]  # None represents the point at infinity
for x in range(p):
    rhs = (x**3 + a * x + b) % p
    if legendre(rhs) in (0, 1):
        y = sqrt_mod(rhs)
        points.append((x, y))
        if y != 0:
            points.append((x, (-y) % p))

print("affine points:", len(points) - 1)
print("group order N:", len(points))
print("trace t:", p + 1 - len(points))
```

Objective and structure: `legendre` implements Euler's criterion, `sqrt_mod` finds a square root by search (only possible because $p$ is tiny), and the loop collects points. Expected output: 18 affine points, group order 19, trace $-1$. To test, change $a$, $b$, or $p$ and compare with a known curve; note that the curve must be nonsingular. Common errors include counting the point at infinity twice and mishandling $r = 0$, which has only one $y$ value. Production limitations: the brute-force square-root search is exponential in the size of $p$; real point counting uses Schoof's algorithm or its improvements.

## Binary-field considerations

Over $\mathbb{F}_{2^m}$, the short Weierstrass form is replaced by forms adapted to characteristic 2, and point addition formulas differ. The group order is close to $2^m$, and Hasse's bound becomes $|N - (2^m + 1)| \le 2\sqrt{2^m}$. Supersingular curves over binary fields have special structure that makes the ECDLP easier, so they are avoided. Because most modern deployments use prime fields, this note does not develop binary-field formulas; see the SEC 1 standard for details.

## The trace of Frobenius and its meaning

The difference $t = p + 1 - N$ between $p + 1$ and the actual group order is called the trace of Frobenius. Hasse's theorem says $|t| \le 2\sqrt{p}$. For a 256-bit prime, $t$ is at most about $2^{129}$, which is small compared with $N$ itself.

The trace is more than a counting artifact. It determines the group structure and is central to several attacks. A curve with $t = 1$ has $N = p$ and is called anomalous; such curves admit specialized attacks in the prime-field case and are excluded. A curve with $t = 0$ is supersingular over a prime field and has a small embedding degree, enabling the MOV attack.

The trace can be computed efficiently with Schoof's algorithm, which uses the action of the Frobenius endomorphism on torsion points and the Chinese remainder theorem.Improved variants, such as Schoof-Elkies-Atkin, make point counting practical for cryptographic sizes. This is how implementers obtain the exact group order of a candidate curve without enumerating points.

For the toy curve $y^2 \equiv x^3 + 2x + 2 \pmod{17}$, the trace is $t = 17 + 1 - 19 = -1$, comfortably inside the Hasse bound. The group order 19 is prime, so the trace also tells us the curve has a very simple group structure.

## Supersingular and ordinary curves

Curves are classified as ordinary or supersingular according to their trace. For a prime-field curve, supersingular means $p \mid t$, which for $p > 3$ forces $t = 0$ and $N = p + 1$. Supersingular curves have embedding degree at most 6 over prime fields, which makes the MOV attack practical. They are therefore avoided in classical ECC.

Interestingly, supersingular curves are important in pairing-based cryptography, where the small embedding degree is a feature rather than a bug. Pairing-based protocols use specially constructed curves to enable identity-based encryption and short signatures. That is a different branch of cryptography from the ECC in this module and requires even more careful parameter selection.

Ordinary curves have $p \nmid t$ and are the basis of mainstream ECC. All the curves discussed in [[NIST-Curves]] and [[Curve25519]] are ordinary.

## Point counting in real standards

For a 256-bit curve, no one enumerates points. Standard bodies compute the order with Schoof-Elkies-Atkin or similar algorithms and publish the result. An implementer can verify a published order using the same algorithms if the necessary software is available, for example in SageMath or PARI/GP.

Verification is worthwhile because the group order is security-critical. If the order were smooth, the Pohlig-Hellman algorithm would break the curve. If it were anomalous or supersingular, specialized attacks would apply. A published order that passes the standard checks gives confidence that these cases are excluded.

The group order also determines the cofactor. For a curve with order $N = h n$ where $n$ is prime, the cofactor $h$ tells the implementer how much care is needed with validation. Curves with $h = 1$ are simplest; X25519's $h = 8$ requires extra measures described in [[X25519]].

## What finite field to choose

The choice of field affects both security and performance. Prime fields $\mathbb{F}_p$ allow a uniform representation of elements as integers and support efficient arithmetic when $p$ has a special shape. The primes $2^{255} - 19$ and $2^{448} - 2^{224} - 1$ are chosen so that reduction is fast; see [[Curve25519]].

Binary fields $\mathbb{F}_{2^m}$ allow arithmetic with bitwise operations, which can be fast in hardware. However, they require more complex curve equations in characteristic 2, and certain binary curves have been found to have weaker security than expected. Modern standards still include some binary curves, but new designs overwhelmingly use prime fields.

Extension fields $\mathbb{F}_{p^m}$ with $m > 1$ are used in pairing-based cryptography and in some specialized protocols. They are beyond the scope of this module.

## References

- [Elliptic Curves: Number Theory and Cryptography, 2nd edition](https://doi.org/10.1201/9781420071474) — Lawrence C. Washington, Chapman and Hall/CRC, 2008. Accessed 2026-11-24.
- [Guide to Elliptic Curve Cryptography](https://doi.org/10.1007/b97644) — Darrel Hankerson, Alfred Menezes, Scott Vanstone, Springer, 2004. Accessed 2026-11-24.
- [SEC 1: Elliptic Curve Cryptography, Version 2.0](https://www.secg.org/sec1-v2.pdf) — Certicom Research, May 2009. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard (DSS)](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf) — NIST, February 2023. Accessed 2026-11-24.
- [RFC 6090: Fundamental Elliptic Curve Cryptography Algorithms](https://www.rfc-editor.org/rfc/rfc6090) — IETF, February 2011. Accessed 2026-11-24.
- [Schoof's Algorithm and its Extensions](https://doi.org/10.1007/3-540-49162-7_11) — René Schoof, in Algorithmic Number Theory, Springer, 1995. Accessed 2026-11-24.
