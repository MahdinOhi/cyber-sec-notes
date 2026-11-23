---
title: Elliptic Curve Domain Parameters
aliases:
  - Curve parameters
  - EC domain parameters
  - Domain parameter generation
tags:
  - cryptography
  - ecc
  - standards
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Elliptic Curve Domain Parameters

> [!info]+ Key idea
>
> An elliptic-curve cryptosystem is defined by a tuple of public domain parameters, usually $(p, a, b, G, n, h)$. Their selection determines the security of every key and signature built on the curve, so weak or maliciously chosen parameters can silently break an otherwise correct implementation.

## Introduction

Before two parties can use elliptic-curve cryptography, they must agree on the curve and the group they will use. These public values are called domain parameters. For a curve over a prime field in short Weierstrass form, the parameters are often written as a six-tuple

$$(p, a, b, G, n, h),$$

and for binary fields extra field-defining values are added. The parameters are not secret, but they must be chosen with great care: an attacker who can influence them may create a curve on which the discrete logarithm problem is easy.

This note defines each parameter, explains how valid parameters are generated and verified, lists the security criteria that a good curve must satisfy, discusses the risk of malicious parameter generation, and works through a small example. Specific curves and their properties are covered in [[NIST-Curves]], [[Curve25519]], and [[ECC-Security-Considerations]].

## The six parameters

For a prime-field curve in short Weierstrass form, the tuple is $(p, a, b, G, n, h)$.

$p$ is the prime defining the field $\mathbb{F}_p$. It sets the size of the coordinates and roughly the size of the group. For a 128-bit security target, $p$ is about 256 bits.

$a$ and $b$ are the curve coefficients in the equation

$$y^2 \equiv x^3 + ax + b \pmod p.$$

They must satisfy $4a^3 + 27b^2 \not\equiv 0 \pmod p$, otherwise the curve is singular.

$G = (x_G, y_G)$ is the base point, a point on the curve that generates the subgroup used for cryptography.

$n$ is the order of $G$, the smallest positive integer with $nG = \mathcal{O}$. It should be a large prime, because the security of ECDLP depends on the largest prime factor of the group order.

$h$ is the cofactor, defined by

$$h = \frac{N}{n},$$

where $N = \#E(\mathbb{F}_p)$ is the total number of points on the curve. The cofactor measures how much larger the full group is than the prime-order subgroup.

In some standards, additional values appear: the field representation identifier, an optional seed used to generate $a$ and $b$ verifiably at random, and the curve name or object identifier.

## Requirements on the parameters

A secure curve must satisfy several conditions.

Large prime subgroup: $n$ should be a prime of at least about 224 bits for 112-bit security, 256 bits for 128-bit security, and so on. A smooth order would allow the Pohlig-Hellman algorithm to solve ECDLP by working in small subgroups.

Nonsingular curve: $4a^3 + 27b^2 \not\equiv 0 \pmod p$, so the group law is valid.

Correct base point: $G$ must lie on the curve and have order exactly $n$. This is verified by checking that $nG = \mathcal{O}$ and that $n$ is prime.

Large embedding degree: the embedding degree $k$, the smallest positive integer with $n \mid p^k - 1$, must be large enough that the MOV attack is infeasible. RFC 7748 requires $k > (n-1)/100$ for its curves.

Not supersingular: supersingular curves over prime fields have small embedding degree and are vulnerable to MOV.

Not anomalous: a curve whose group order equals $p$ (trace of Frobenius $t = 1$) is vulnerable to attacks by Smart, Satoh, and Semaev in the prime-field case.

Large CM discriminant: curves with small complex-multiplication discriminant may be vulnerable to specialized attacks. RFC 7748 requires a discriminant greater than $2^{100}$.

Small cofactor or manageable cofactor: a small $h$ makes it easier to ensure points lie in the prime-order subgroup. X25519 has $h = 8$ and handles it by clamping; some older curves have $h = 1$.

Hasse bound: the group order must satisfy $|N - (p+1)| \le 2\sqrt{p}$, which any true elliptic curve does. This is a useful sanity check.

## Verifying parameters

Given a tuple $(p, a, b, G, n, h)$, a verifier should check:

1. $p$ is prime and large enough.
2. $0 \le a, b < p$ and $4a^3 + 27b^2 \not\equiv 0 \pmod p$.
3. $G$ satisfies the curve equation.
4. $n$ is prime.
5. $nG = \mathcal{O}$ (so the order divides $n$).
6. $h = N/n$ is an integer, where $N$ is the curve group order computed with Schoof's algorithm or obtained from a trusted source.
7. The embedding degree is large and the curve is not supersingular or anomalous.

The following Python code checks the basic conditions for a small educational curve. Dependencies: Python 3.11 or newer, standard library only; no primality or point-counting routine is included because those are nontrivial for real sizes.

```python
# Educational parameter check for a tiny curve. NOT for real curve generation.
p, a, b = 17, 2, 2
G = (5, 1)
n = 19
h = 1

def is_on_curve(P):
    x, y = P
    return (y * y - (x**3 + a * x + b)) % p == 0

assert (4 * a**3 + 27 * b**2) % p != 0      # nonsingular
assert is_on_curve(G)                        # base point on curve
assert (n * h) == 19                         # N = n*h for this toy curve
print("basic parameter checks passed")
```

Objective and structure: the code checks nonsingularity and that $G$ lies on the curve, then confirms the product $n \cdot h$ matches the known group order. Expected output is `basic parameter checks passed`. To test, change $a$ or $b$ to a singular choice such as $a = 0, b = 0$ and confirm the first assert fails. Production limitations: real verification needs primality testing, point counting with Schoof's algorithm, and embedding degree computation; use a vetted library.

## Verifiably random generation

One way to reduce suspicion about parameter choice is to derive $a$ and $b$ from a public seed using a deterministic process, such as hashing the seed. Anyone can then recompute the coefficients and confirm they were not chosen to be weak. This is called verifiably random generation and is used by NIST curves ([[NIST-Curves]]).

The process is roughly:

1. Choose a seed $S$ of appropriate length.
2. Compute a hash value $H$ from $S$.
3. Set $b$ (and sometimes $a$) from $H$, adjusting bits until a curve with the required properties is found.
4. Publish $S$ so others can repeat the derivation.

Verifiable randomness does not prove the curve is safe; it only shows the coefficients were not freely chosen. The designer might still have searched many seeds until finding a curve with a hidden weakness. This is why some designers, such as the authors of Curve25519, instead published a fully transparent, deterministic selection process with simple constants; see [[Curve25519]].

## The risk of malicious parameters

Parameter selection is a trust point. An attacker who can choose the curve may construct one that looks valid but has a hidden weakness, such as a small embedding degree, a smooth order, or a structure known only to them. This is a real concern in standardized cryptography and has led to suspicion around some NIST curves, discussed in [[NIST-Curves]].

Mitigations include:

- Use curves from reputable, transparent standards.
- Prefer curves where the design rationale is public and the constants are explained.
- Verify published parameters independently.
- Avoid allowing peers to negotiate arbitrary custom curves in a protocol. TLS 1.3 only permits a fixed list of named groups for this reason.

## Worked example with the toy curve

For the educational curve from [[Introduction-to-ECC]]:

$$y^2 \equiv x^3 + 2x + 2 \pmod{17},$$

the parameters are:

- $p = 17$
- $a = 2$, $b = 2$
- $G = (5, 1)$
- $N = 19$ (the total number of points, from [[Elliptic-Curves-over-Finite-Fields]])
- $n = 19$ (prime; since $N$ is prime, any non-identity point has order 19)
- $h = N/n = 19/19 = 1$

Check Hasse's bound: $|N - (p+1)| = |19 - 18| = 1 \le 2\sqrt{17} \approx 8.25$. Satisfied.

Check the group order: because $N = 19$ is prime, $n = 19$ is prime and $h = 1$. The base point $G = (5,1)$ has order 19, verified in [[Scalar-Multiplication]] where $19G = \mathcal{O}$.

This tuple satisfies the structural conditions, but $p = 17$ is far too small for security. The example shows the form of the parameters, not a safe set.

> [!warning]+ Toy parameters only
>
> Never use a curve with a 17-bit field. The only purpose here is to show how the six values fit together.

## Standards for curve parameters

- NIST FIPS 186-5 specifies curves for digital signatures, including P-224, P-256, P-384, P-521, and binary curves B-233 through B-571. See [[NIST-Curves]].
- SEC 1 from the Standards for Efficient Cryptography Group defines curves such as secp256r1 and secp256k1.
- RFC 7748 defines Curve25519 and Curve448 with a transparent generation procedure.
- RFC 8446 restricts TLS 1.3 to a fixed list of named groups, avoiding arbitrary curve negotiation.
- ANSSI and ECC Brainpool publish alternative curve sets with their own generation rules.

## Parameter validation in protocols

A protocol should never accept arbitrary curve parameters from a peer. Doing so allows an attacker to supply a weak curve specifically chosen to be easy to break. TLS 1.3 addresses this by defining a fixed registry of named groups, identified by two-byte codes in the supported_groups extension. The client offers a list, and the server selects one; no custom parameters can be expressed.

IPsec's IKEv2 similarly uses numbered DH group identifiers. SSH negotiates named key exchange algorithms such as `curve25519-sha256`. In all these protocols, the set of acceptable curves is a local policy decision, not something the peer can influence beyond selecting from the allowed set.

A library that supports importing arbitrary curve parameters should treat them as untrusted input. Applications should restrict parameters to a configured allowlist and reject everything else. This is a protocol-level control that complements the mathematical checks described above.

## Generating a curve from scratch

Generating a new curve is a serious undertaking and is rarely justified. The process would be:

1. Choose a field size based on the target security level.
2. Choose a prime $p$ with good arithmetic properties and no suspicious structure.
3. Search for coefficients $a$ and $b$ such that the curve is nonsingular and the group order $N$ has a large prime factor $n$.
4. Compute $N$ exactly with Schoof's algorithm or a variant.
5. Verify the embedding degree, trace, and CM discriminant criteria.
6. Choose a base point $G$ of order $n$.
7. Publish the derivation so others can verify it.

Each step can hide pitfalls. A prime chosen for performance might have a special form that accelerates attacks. A seed used to generate coefficients might have been selected after a long search for a weak curve. Point counting is error-prone. For these reasons, new curves are normally introduced only by expert teams with public review, as happened with Curve25519 and Curve448.

The SafeCurves project provides a checklist and automated evaluations that can serve as a starting point for assessing a candidate curve. Passing the checklist is necessary but not a proof of security.

## Domain parameters in code

The `cryptography` library packages domain parameters into named objects, so applications rarely manipulate the tuple directly. For elliptic curves, one selects a class such as `ec.SECP256R1()` and the library supplies the parameters. For finite-field DH, `dh.DHParameterNumbers(p, g)` allows explicit values, but applications should load standardized parameters rather than generating their own.

The following snippet shows how to inspect a named curve's parameters. Dependencies: Python 3.11 or newer and `pip install cryptography`.

```python
from cryptography.hazmat.primitives.asymmetric import ec

curve = ec.SECP256R1()
print(curve.name)
print(curve.key_size)
print(curve.curve)
```

Objective and structure: `curve.name` gives the standard name, `key_size` gives the field size in bits, and `curve.curve` exposes the underlying curve object. Expected output includes the name `secp256r1` and key size 256. To test, repeat with `ec.SECP384R1()` and confirm the size changes. Production limitations: this only inspects metadata; it does not validate an externally supplied parameter set. Common errors include confusing the curve key size with the security level, which is about half as large.

## Deprecated and broken parameters

Not all published curves remain safe. Curves with small fields, such as 160-bit or 192-bit prime-field curves, are deprecated because they give less than 112 bits of security. P-192 has been removed from current standards. Binary curves with special structures have been deprecated by some organizations. Curves based on weak random number generation or unexplained constants should be avoided.

Because standards evolve, implementations should log which curves they support and have a mechanism to disable curves that become deprecated. Hard-coding a curve list with no update path is a maintenance risk.

## The cofactor in practice

The cofactor $h = N/n$ is easy to overlook but has real consequences. When $h = 1$, the curve group has prime order and every point except infinity generates it. Validation is simple: check that the point lies on the curve. P-256 and secp256k1 have this property.

When $h > 1$, the group contains a small subgroup. An attacker can send a point $T$ of small order $t$. An honest party computing $dT$ obtains one of only $t$ possible results, leaking $d \bmod t$. Repeating with different small subgroups can recover the whole scalar.

There are two standard responses. The first is cofactor multiplication: after receiving a point $Q$, compute $hQ$ before using it. This clears the small-order component and leaves a point in the prime-order subgroup. The second is explicit subgroup checking: verify that $nQ = \mathcal{O}$, which confirms the point has order dividing $n$.

X25519 takes a different route. Its scalars are clamped to be multiples of $h = 8$, so multiplying any point by a clamped scalar automatically clears the small-order component. It also recommends checking for an all-zero shared secret. Both mechanisms are necessary; clamping alone does not tell the caller that the peer sent a low-order point.

## Emerging curves and parameter agility

Cryptography is not static. New curves are proposed, old ones are deprecated, and attacks improve. A well-designed system should be able to change curves without a redesign. This is called cryptographic agility.

TLS 1.3 provides agility through the supported_groups extension: clients advertise a list of curves and servers select one. Applications can update their lists as guidance changes. Certificate algorithms provide a similar mechanism through signature algorithm negotiation.

Agility has a cost. Supporting many curves increases code size and testing burden, and complex negotiation can introduce downgrade vulnerabilities. A balanced approach supports a small set of well-vetted curves with a clear policy for adding and removing them.

The post-quantum transition is the current test of agility. Systems that hard-coded a single key exchange algorithm are difficult to migrate, while those with a negotiation mechanism can add hybrid and post-quantum options. See [[Hybrid-Post-Quantum-Key-Exchange]].

## References

- [SEC 1: Elliptic Curve Cryptography, Version 2.0](https://www.secg.org/sec1-v2.pdf) — Certicom Research, May 2009. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard (DSS)](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf) — NIST, February 2023. Accessed 2026-11-24.
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF, January 2016. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, August 2018. Accessed 2026-11-24.
- [SafeCurves: choosing safe curves for elliptic-curve cryptography](https://safecurves.cr.yp.to/) — Daniel J. Bernstein and Tanja Lange, current. Accessed 2026-11-24.
- [NIST SP 800-56A Rev. 3: Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Ar3.pdf) — NIST, April 2018. Accessed 2026-11-24.
