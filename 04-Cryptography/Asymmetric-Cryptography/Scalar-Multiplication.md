---
title: Elliptic Curve Scalar Multiplication
aliases:
  - Scalar multiplication
  - Double-and-add
  - Point multiplication
tags:
  - cryptography
  - ecc
  - algorithms
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Elliptic Curve Scalar Multiplication

> [!info]+ Key idea
>
> Scalar multiplication computes $Q = kP$ by adding a point to itself $k$ times, but the double-and-add algorithm does it in about $\log_2 k$ steps instead of $k$. This efficiency makes elliptic-curve keys practical, while the difficulty of reversing the operation gives ECC its security.

## Introduction

Scalar multiplication is the operation that turns the elliptic-curve group into a cryptographic primitive. It takes an integer $k$ (the scalar) and a point $P$ and returns the point

$$Q = kP = \underbrace{P + P + \cdots + P}_{k \text{ times}}.$$

In elliptic-curve protocols, $P$ is a public base point and $k$ is a private key, so $Q$ is the corresponding public key. Computing $Q$ from $k$ and $P$ must be fast; finding $k$ from $Q$ and $P$ must be infeasible. That asymmetry is the elliptic-curve discrete logarithm problem ([[ECDLP]]).

A naive implementation would perform $k - 1$ point additions. For a 256-bit scalar that is about $2^{256}$ operations, impossible. The double-and-add algorithm reduces this to about 256 doublings and 128 additions, which is fast enough for real-time use. This note explains the algorithm, works through a complete example, shows a diagram, and discusses efficiency and side-channel issues.

Prerequisites are [[Point-Addition]] and [[Point-Doubling]].

## The binary method (double-and-add)

The algorithm uses the binary representation of $k$. Write

$$k = \sum_{i=0}^{m} k_i 2^i, \qquad k_i \in \{0, 1\},$$

where:

- $k$ is the scalar, with binary digits $k_i$;
- $m = \lfloor \log_2 k \rfloor$ is the position of the highest set bit;
- $k_i$ is the $i$-th binary digit of $k$.

Then by distributivity of scalar multiplication over addition,

$$kP = \sum_{i=0}^{m} k_i (2^i P).$$

This means we can compute the points $P, 2P, 4P, 8P, \dots$ by repeated doubling and add into an accumulator only those powers whose bit $k_i$ is 1.

There are two common orderings.

Left-to-right (most significant bit first): start with $R = \mathcal{O}$, then for each bit from $m$ down to 0, double $R$ and, if the bit is 1, add $P$.

Right-to-left (least significant bit first): start with $R = \mathcal{O}$ and $A = P$, then for each bit from 0 up to $m$, if the bit is 1 set $R = R + A$, then set $A = 2A$.

Both produce the same result. The left-to-right version is described here.

```text
R = infinity
for i from m down to 0:
    R = 2R
    if k_i == 1:
        R = R + P
return R
```

The loop is written in `text` because it is pseudocode, not executable code. A working Python implementation appears below.

## The algorithm as a diagram

The following flowchart shows the left-to-right double-and-add loop. Labels are quoted and contain no semicolons, in accordance with the vault's Mermaid rules.

```mermaid
flowchart TD
    START["Start with scalar k and point P"] --> BIN["Write k in binary from bit k_m down to bit k_0"]
    BIN --> INIT["Set accumulator R to infinity"]
    INIT --> LOOP["For each bit from most significant to least significant"]
    LOOP --> DOUBLE["Double the accumulator R = 2R"]
    DOUBLE --> CHECK{"Is current bit equal to 1?"}
    CHECK -->|yes| ADD["Add P to accumulator R = R + P"]
    CHECK -->|no| NEXT["Continue to next bit"]
    ADD --> NEXT
    NEXT --> MORE{"More bits remain?"}
    MORE -->|yes| LOOP
    MORE -->|no| RESULT["Result is R = kP"]
```

The diagram emphasizes that doubling happens every iteration, while addition happens only for set bits. This is why the cost is dominated by doublings.

## Worked numerical example

Use the toy curve $y^2 \equiv x^3 + 2x + 2 \pmod{17}$ from [[Introduction-to-ECC]] and the generator $G = (5, 1)$. Compute

$$13G.$$

The binary expansion of 13 is $1101_2$, since $13 = 8 + 4 + 1$. So the bits, from most significant to least, are 1, 1, 0, 1.

We use the left-to-right algorithm. Start with $R = \mathcal{O}$.

Bit 3 (value 1): double $R = 2\mathcal{O} = \mathcal{O}$, then add $G$:

$$R = \mathcal{O} + G = G = (5, 1).$$

Bit 2 (value 1): double:

$$R = 2G = (6, 3),$$

using the doubling computation from [[Point-Doubling]]. Then add $G$:

$$R = (6, 3) + (5, 1).$$

Compute the slope $\lambda = (1 - 3)/(5 - 6) = (-2)/(-1) = 2 \bmod 17$. Then $x = 4 - 6 - 5 = -7 \equiv 10$, and $y = 2(6 - 10) - 3 = -8 - 3 = -11 \equiv 6$. So $R = (10, 6)$, which is $3G$, consistent with [[Introduction-to-ECC]].

Bit 1 (value 0): double only:

$$R = 2(3G) = 6G.$$

We compute $2(10, 6)$: $\lambda = (3 \cdot 100 + 2)/(2 \cdot 6) = 302/12 \bmod 17$. Reduce: $302 \bmod 17 = 13$ (since $17 \cdot 17 = 289$), and $12^{-1} \bmod 17 = 10$ (since $12 \cdot 10 = 120 \equiv 1$). So $\lambda = 13 \cdot 10 = 130 \equiv 11 \pmod{17}$ (since $17 \cdot 7 = 119$). Then $x = 121 - 20 = 101 \equiv 16 \pmod{17}$ (since $17 \cdot 5 = 85$), and $y = 11(10 - 16) - 6 = -66 - 6 = -72 \equiv 13 \pmod{17}$ (since $-72 + 85 = 13$). So $6G = (16, 13)$.

Bit 0 (value 1): double:

$$2(6G) = 12G.$$

We compute $2(16, 13)$: $\lambda = (3 \cdot 256 + 2)/(2 \cdot 13) = 770/26 \bmod 17$. Reduce: $770 \bmod 17 = 5$ (since $17 \cdot 45 = 765$), and $26 \equiv 9$, with $9^{-1} = 2$ (since $9 \cdot 2 = 18 \equiv 1$). So $\lambda = 5 \cdot 2 = 10$. Then $x = 100 - 32 = 68 \equiv 0 \pmod{17}$, and $y = 10(16 - 0) - 13 = 160 - 13 = 147 \equiv 11 \pmod{17}$ (since $17 \cdot 8 = 136$). So $12G = (0, 11)$.

Then add $G$:

$$R = (0, 11) + (5, 1).$$

Compute $\lambda = (1 - 11)/(5 - 0) = (-10)/5 \bmod 17$. $5^{-1} \bmod 17 = 7$ (since $5 \cdot 7 = 35 \equiv 1$), so $\lambda = -10 \cdot 7 = -70 \equiv 15 \pmod{17}$ (because $-70 + 85 = 15$). Now $x = 15^2 - 0 - 5 = 225 - 5 = 220 \equiv 16 \pmod{17}$ (since $17 \cdot 12 = 204$), and $y = 15(0 - 16) - 11 = -240 - 11 = -251 \equiv 4 \pmod{17}$ (since $17 \cdot 15 = 255$, so $-251 \equiv 4$). So the result is $(16, 4)$.

The independently computed value of $13G$ on this curve is $(16, 4)$, matching. Therefore

$$13G = (16, 4).$$

This example shows the full process: four doublings and three additions for a 4-bit scalar. For a 256-bit scalar the same pattern runs 256 times.

> [!warning]+ Toy curve only
>
> The curve over $\mathbb{F}_{17}$ has just 19 points, so the discrete log is trivial. The algorithm is identical for real curves; only the sizes change.

## Cost and complexity

For an $m$-bit scalar with about $m/2$ set bits, double-and-add performs:

- $m$ point doublings;
- about $m/2$ point additions.

For $m = 256$, that is roughly 256 doublings and 128 additions. Each doubling or addition in affine coordinates costs one inversion, but in projective coordinates costs only multiplications and squarings, so implementations use projective coordinates internally and invert once at the end.

The complexity is therefore $O(m)$ group operations, linear in the bit length of the scalar. This is what makes ECC efficient.

## Improved methods

Several refinements reduce the number of additions.

Windowed methods: precompute multiples $P, 2P, \dots, (2^w - 1)P$ for a window width $w$, then process $w$ bits at a time. For $w = 4$, this needs 15 precomputed points but reduces additions.

Non-adjacent form (NAF): represent $k$ using digits from $\{-1, 0, 1\}$ with no two adjacent nonzero digits. Since $-P$ is cheap to compute on an elliptic curve (negate the $y$-coordinate), NAF reduces the average number of additions.

Montgomery ladder: processes bits from most significant to least with a fixed pattern of one addition and one doubling per bit, independent of the secret bits. This makes it naturally constant-time and is used by X25519 ([[X25519]]).

Fixed-base comb methods: when multiplying a fixed base point (as in signature verification or key generation), more table-based methods are possible.

## Side-channel considerations

The simple double-and-add algorithm leaks the scalar through timing and power consumption: the extra addition when a bit is 1 changes the operation sequence and the time taken. An attacker who can measure this may recover the private key. This is a classic side-channel attack.

Countermeasures include:

- Always performing both the addition and a dummy operation, so the pattern is independent of the bits.
- Using the Montgomery ladder, which has a uniform pattern.
- Using constant-time point selection with conditional swaps instead of branches.
- Blinding, where a random multiple of the point is added and later removed, so the observed operations do not correspond directly to the secret.

RFC 7748 designs X25519 specifically to make constant-time implementation straightforward. Implementers should use vetted libraries rather than writing their own scalar multiplication for secrets.

## Python implementation

The following educational function implements left-to-right double-and-add over $\mathbb{F}_p$. Dependencies: Python 3.11 or newer, standard library only.

```python
# Educational scalar multiplication. NOT production code.
p, a, b = 17, 2, 2

def add(P, Q):
    if P is None:
        return Q
    if Q is None:
        return P
    x1, y1 = P
    x2, y2 = Q
    if x1 == x2 and (y1 + y2) % p == 0:
        return None
    if P == Q:
        lam = (3 * x1 * x1 + a) * pow(2 * y1, -1, p) % p
    else:
        lam = (y2 - y1) * pow(x2 - x1, -1, p) % p
    x3 = (lam * lam - x1 - x2) % p
    y3 = (lam * (x1 - x3) - y1) % p
    return (x3, y3)

def scalar_mult(k, P):
    R = None
    for bit in bin(k)[2:]:          # bits from most significant
        R = add(R, R)               # double
        if bit == "1":
            R = add(R, P)           # add when bit is set
    return R

G = (5, 1)
print("7G  =", scalar_mult(7, G))    # (0, 6)
print("11G =", scalar_mult(11, G))   # (13, 10)
print("13G =", scalar_mult(13, G))   # (16, 4)
```

Objective and structure: `add` implements the group law from [[Point-Addition]], and `scalar_mult` iterates over the binary digits of $k$, doubling each time and conditionally adding $P$. Expected output is `7G = (0, 6)`, `11G = (13, 10)`, and `13G = (16, 4)`. To test, compute $kG$ for several $k$ and compare with repeated addition. Common errors include starting the loop at the wrong bit and mishandling the point at infinity. Production limitations: the branching on `bit` leaks the scalar; real implementations use constant-time ladders.

## Shamir's trick for two scalar multiplications

Signature verification often needs two scalar multiplications: computing $u_1 G + u_2 Q$ in ECDSA or $SB$ and $R + kA$ in EdDSA. Doing them separately doubles the work. Shamir's trick computes a linear combination $mP + nQ$ in about the same time as a single scalar multiplication with a scalar of length $\max(|m|, |n|)$.

The idea is to process the bits of $m$ and $n$ in parallel. Precompute four points: $\mathcal{O}$, $P$, $Q$, and $P + Q$. At each bit position, double the accumulator, then add whichever of the four points corresponds to the pair of bits $(m_i, n_i)$. Since doubling happens once per bit regardless of the pair, the number of doublings equals the length of the longer scalar, and additions occur only when at least one bit is set.

This reduces verification cost substantially. For P-256 ECDSA, verification with Shamir's trick uses roughly 256 doublings and about 192 additions, instead of two full multiplications. The technique is standard in optimized libraries.

## Windowed methods in more detail

The basic double-and-add processes one bit at a time. Windowed methods process $w$ bits at a time to reduce the number of additions, at the cost of precomputation.

For a window width $w$, precompute $jP$ for $j = 0, 1, \dots, 2^w - 1$. Then write the scalar in base $2^w$ and, for each digit, perform $w$ doublings followed by one addition of the precomputed multiple. For $w = 4$, this needs 15 precomputed points but reduces additions from about 128 to about 64 for a 256-bit scalar.

The non-adjacent form (NAF) improves this further. NAF represents a scalar using digits $\{-1, 0, 1\}$ with the property that no two adjacent digits are nonzero. Every integer has a unique NAF representation, and it has fewer nonzero digits on average than the binary representation, about one third of the positions instead of one half. On an elliptic curve, negating a point is nearly free because it only changes the sign of the $y$-coordinate, so a digit of $-1$ costs the same as $+1$. Combining windows with NAF gives the windowed NAF method, which is widely used in high-performance implementations.

A sliding-window variant avoids fixed boundaries and skips leading zero bits within a window, giving a small additional improvement.

## Correctness and testing

Scalar multiplication code should be tested against several properties:

- $0P = \mathcal{O}$ and $1P = P$.
- $(m + n)P = mP + nP$ for small $m$ and $n$.
- $nP = \mathcal{O}$ where $n$ is the group order.
- Known multiples from published test vectors.
- Consistency between double-and-add, windowed, and ladder implementations on the same inputs.

Negative tests matter too. Passing a point not on the curve should be rejected by the caller; the multiplication routine itself typically assumes a valid point. Testing with the point at infinity should return infinity.

For constant-time implementations, timing tests can compare the execution time across scalars with different Hamming weights. A significant difference indicates a leak. Such testing is necessary but not sufficient, because more sophisticated side channels require specialized equipment.

## Relation to the discrete logarithm

Scalar multiplication is the easy direction of the ECDLP. Its efficiency is what makes public-key generation fast: computing $Q = dG$ from a random 256-bit $d$ takes a few hundred field operations. Its one-wayness is what makes the private key hard to recover. The same algorithm therefore serves both key generation and attacks: an attacker running Pollard rho is essentially performing many scalar multiplications, which is why the cost is measured in group operations.

## References

- [Guide to Elliptic Curve Cryptography](https://doi.org/10.1007/b97644) — Darrel Hankerson, Alfred Menezes, Scott Vanstone, Springer, 2004. Accessed 2026-11-24.
- [Speeding the Pollard and Elliptic Curve Methods of Factorization](https://doi.org/10.1090/S0025-5718-1987-0866113-7) — Peter L. Montgomery, Mathematics of Computation, Vol. 48, No. 177, January 1987. Accessed 2026-11-24.
- [SEC 1: Elliptic Curve Cryptography, Version 2.0](https://www.secg.org/sec1-v2.pdf) — Certicom Research, May 2009. Accessed 2026-11-24.
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF, January 2016. Accessed 2026-11-24.
- [NIST SP 800-56A Rev. 3: Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Ar3.pdf) — NIST, April 2018. Accessed 2026-11-24.
- [Elliptic Curves: Number Theory and Cryptography, 2nd edition](https://doi.org/10.1201/9781420071474) — Lawrence C. Washington, Chapman and Hall/CRC, 2008. Accessed 2026-11-24.
