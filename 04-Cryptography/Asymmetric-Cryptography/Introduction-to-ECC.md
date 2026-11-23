---
title: Introduction to Elliptic Curve Cryptography
aliases:
  - ECC
  - Elliptic Curve Cryptography
tags:
  - cryptography
  - ecc
  - public-key
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Introduction to Elliptic Curve Cryptography

> [!info]+ Key idea
>
> Elliptic-curve cryptography (ECC) builds public-key systems from the arithmetic of points on elliptic curves over finite fields. Because the best known attack on these curves is a generic square-root search, ECC gives security comparable to RSA or finite-field DH with much smaller keys.

## Introduction

Elliptic-curve cryptography is a branch of public-key cryptography based on the algebraic structure of elliptic curves over finite fields. It was proposed independently by Neal Koblitz and Victor Miller in the mid-1980s, and it has since become the dominant approach for key exchange and digital signatures in constrained and high-performance environments alike.

The appeal of ECC is efficiency. A 256-bit elliptic-curve key gives roughly the same security as a 3072-bit RSA key or a 3072-bit finite-field Diffie-Hellman key. Smaller keys mean less bandwidth, smaller certificates, faster computations, and lower power consumption. This is why ECC is used in TLS 1.3, smartphones, smart cards, IoT devices, and cryptocurrencies.

This note is the entry point to the ECC notes in this module. It explains what elliptic curves are at a high level, why they form a group, how the group supports cryptography, why the keys can be small, and where ECC is used. Detailed mathematics follows in [[Elliptic-Curve-Mathematics]], [[Elliptic-Curves-over-Finite-Fields]], [[Point-Addition]], [[Point-Doubling]], and [[Scalar-Multiplication]], while the hard problem is treated in [[ECDLP]].

> [!note]+ Prerequisites
>
> This note assumes familiarity with modular arithmetic, groups, and finite fields from Module 1, and with the ideas in [[Diffie-Hellman-Key-Exchange]] and [[Discrete-Logarithm-Problem]]. If the phrase "group of points" is unfamiliar, review [[Groups]] and [[Finite-Fields]].

## What is an elliptic curve?

An elliptic curve is not an ellipse, despite the name. It is the set of points $(x, y)$ satisfying an equation of the form

$$y^2 = x^3 + ax + b,$$

called the short Weierstrass form, together with a special point at infinity $\mathcal{O}$. Here $a$ and $b$ are constants that satisfy a condition ensuring the curve has no sharp corners or self-intersections. When plotted over the real numbers, such a curve has a smooth, roughly symmetrical shape.

The cryptography happens not over the real numbers but over a finite field. For prime fields, the field is $\mathbb{F}_p = \{0, 1, \dots, p-1\}$ with arithmetic modulo $p$, and the equation becomes

$$y^2 \equiv x^3 + ax + b \pmod p,$$

where:

- $p$ is a prime defining the field;
- $a$ and $b$ are elements of $\mathbb{F}_p$;
- $x$ and $y$ are elements of $\mathbb{F}_p$;
- the nonsingularity condition is $4a^3 + 27b^2 \not\equiv 0 \pmod p$.

Because the field is finite, the curve contains only finitely many points. For a typical 256-bit prime, the number of points is roughly $2^{256}$. Those points, together with a carefully defined addition operation, form a finite abelian group. [[Elliptic-Curves-over-Finite-Fields]] explains point counting, and [[Elliptic-Curve-Mathematics]] develops the group law.

## Why points form a group

The remarkable fact that makes ECC possible is that the points on an elliptic curve can be added to produce another point on the curve, following a rule with a simple geometric picture.

If $P$ and $Q$ are two distinct points, draw the straight line through them. This line intersects the curve at a third point $R'$. Reflect $R'$ across the $x$-axis to get $R = P + Q$. If $P = Q$, use the tangent line at $P$ instead; this gives the doubling operation $2P$. Adding a point to its reflection gives the point at infinity $\mathcal{O}$, which acts as the identity element, so $P + (-P) = \mathcal{O}$.

These operations satisfy the group axioms: closure, associativity, identity, inverses, and commutativity. The associative law is not obvious from the geometry and requires algebraic proof, but it holds. The result is an abelian group whose elements are curve points.

Diagrams and formulas for these operations appear in [[Point-Addition]] and [[Point-Doubling]].

## Scalar multiplication and the hard problem

Once we have a group, we can repeatedly add a point $P$ to itself. This is scalar multiplication:

$$Q = kP = \underbrace{P + P + \cdots + P}_{k \text{ times}}.$$

Computing $Q$ from $k$ and $P$ is efficient with the double-and-add algorithm, which uses the binary representation of $k$ and needs only about $\log_2 k$ doublings and additions. See [[Scalar-Multiplication]].

The reverse problem, finding $k$ given $P$ and $Q$, is the elliptic-curve discrete logarithm problem (ECDLP). For a well-chosen curve, this is believed to be very hard. The best known generic algorithms, such as Pollard rho, need about $\sqrt{n}$ operations, where $n$ is the order of the subgroup generated by $P$. When $n$ is a 256-bit number, $\sqrt{n} \approx 2^{128}$, which is infeasible. See [[ECDLP]].

This one-way structure mirrors the discrete log in $\mathbb{Z}_p^*$ that underlies DH, but with an important difference: for elliptic curves, no sub-exponential index-calculus attack is known. That is the source of the key-size advantage.

## Why ECC needs smaller keys

Security estimates compare the work needed for the best known attack. For finite-field DH, the number field sieve solves discrete logs in sub-exponential time, so a 2048-bit prime is needed for roughly 112 bits of security and 3072 bits for roughly 128 bits. For elliptic curves, the best known attack is the generic square-root attack, so a 256-bit curve gives about 128 bits of security.

The following table uses estimates from NIST SP 800-57.

| Security level (bits) | RSA / finite-field DH modulus | Elliptic-curve field size |
|---|---|---|
| 80 | 1024 bits | 160 bits |
| 112 | 2048 bits | 224 bits |
| 128 | 3072 bits | 256 bits |
| 192 | 7680 bits | 384 bits |
| 256 | 15360 bits | 521 bits |

The size difference grows with security level. At the 256-bit level, RSA would need a 15360-bit modulus while ECC needs only 521 bits. This is why ECC is preferred for modern systems.

> [!warning]+ Not all curves are secure
>
> The security estimates in the table hold only for well-chosen curves. Curves with special properties, small subgroups, smooth orders, or weak generation procedures can be much easier to attack. Curve selection is a serious responsibility, covered in [[Curve-Parameters]], [[NIST-Curves]], [[Curve25519]], and [[ECC-Security-Considerations]].

## A tiny worked example

To make the arithmetic concrete, consider the curve

$$y^2 \equiv x^3 + 2x + 2 \pmod{17}.$$

Here $p = 17$, $a = 2$, $b = 2$. The nonsingularity condition is $4a^3 + 27b^2 = 4 \cdot 8 + 27 \cdot 4 = 32 + 108 = 140 \equiv 4 \pmod{17}$, which is nonzero, so the curve is valid.

Enumerating all $x$ from 0 to 16 and finding the $y$ values whose square equals $x^3 + 2x + 2 \bmod 17$ gives 18 affine points plus the point at infinity $\mathcal{O}$, for a total of 19 points:

$\mathcal{O}$, $(0,6)$, $(0,11)$, $(3,1)$, $(3,16)$, $(5,1)$, $(5,16)$, $(6,3)$, $(6,14)$, $(7,6)$, $(7,11)$, $(9,1)$, $(9,16)$, $(10,6)$, $(10,11)$, $(13,7)$, $(13,10)$, $(16,4)$, $(16,13)$.

The group order is 19, which is prime. Therefore every non-identity point generates the whole group. Take the generator $G = (5, 1)$. Using the point-doubling formula from [[Point-Doubling]],

$$\lambda = \frac{3x_1^2 + a}{2y_1} \bmod p = \frac{3 \cdot 25 + 2}{2} \bmod 17 = \frac{77}{2} \bmod 17.$$

Since $2^{-1} \bmod 17 = 9$, we get $\lambda = 77 \cdot 9 \bmod 17 = 693 \bmod 17 = 13$. Then

$$x_2 = \lambda^2 - 2x_1 = 169 - 10 = 159 \equiv 6 \pmod{17},$$

$$y_2 = \lambda(x_1 - x_2) - y_1 = 13(5 - 6) - 1 = -14 \equiv 3 \pmod{17}.$$

So $2G = (6, 3)$, which is on the curve. Repeating gives $7G = (0, 6)$ and $11G = (13, 10)$, values used in [[Elliptic-Curve-Diffie-Hellman]].

> [!warning]+ This curve is a teaching toy
>
> With only 19 points, an attacker can find any scalar by trying all 18 possibilities. Real ECC uses a field of about $2^{256}$ elements. The example is for understanding the group law only.

## Main ECC applications

ECC supports the same public-key tasks as older systems:

- Key exchange: ECDH and X25519 establish shared secrets. See [[Elliptic-Curve-Diffie-Hellman]] and [[X25519]].
- Digital signatures: ECDSA and EdDSA sign messages. See [[ECDSA]] and [[EdDSA]].
- Encryption: elliptic-curve variants of ElGamal and integrated encryption schemes provide public-key encryption, usually as hybrid encryption.

ECC does not replace symmetric cryptography. It is used to agree keys and sign, while symmetric algorithms such as AES and ChaCha20 carry the bulk data.

Where ECC is deployed:

- TLS 1.3 uses X25519 and P-256 for key exchange and ECDSA or Ed25519 for signatures.
- Bitcoin and Ethereum use the secp256k1 curve for ECDSA signatures.
- Signal and WhatsApp use X25519 and Ed25519.
- Smart cards, passports, and IoT devices use ECC because of its small footprint.

## History and standardization

Elliptic curves were studied for centuries in pure mathematics before being applied to cryptography. The cryptographic proposals by Koblitz (1987) and Miller (1985) were initially met with skepticism about security and speed. Advances in algorithms and Moore's law made ECC practical by the 2000s.

Standards include NIST FIPS 186-5 for signature curves, SEC 1 from the Standards for Efficient Cryptography Group, RFC 7748 for Curve25519 and X25519, RFC 8032 for Ed25519, and RFC 8446 for TLS 1.3 usage. [[NIST-Curves]] and [[Curve25519]] discuss specific curves and the politics of curve selection.

## Common misconceptions

ECC is not inherently more secure than RSA at the same bit length; it is more secure per bit because the attacks are different. A 256-bit ECC key and a 256-bit RSA key are not comparable: the RSA key is far too small. ECC is not quantum-resistant; Shor's algorithm breaks it just as it breaks RSA and finite-field DH. Not every curve is safe; weak curves exist and some standard curves have been questioned. ECC is not only for signatures; it supports key exchange and encryption too.

## Historical development

Elliptic curves have been studied in mathematics for over a century, long before computers existed. They appear in the theory of elliptic integrals, in the proof of Fermat's Last Theorem, and in number theory more broadly. The group law on a cubic curve was known in the nineteenth century.

The idea of using elliptic curves in cryptography was proposed independently by Neal Koblitz in 1987 and Victor Miller in 1985. Their motivation was that the elliptic-curve discrete logarithm problem seemed harder, per bit, than factoring or the finite-field discrete log. At the time, the proposal was not widely embraced. ECC algorithms were slower than RSA on the hardware of the day, the mathematics was less familiar to engineers, and there was concern about undiscovered attacks.

The 1990s and 2000s changed this picture. Advances in algorithms made curve arithmetic fast, and Moore's law made the smaller keys increasingly attractive as RSA key sizes grew. Standards emerged: SEC 1 in 2000, NIST's recommended curves in 1999, and IEEE P1363. By the 2010s, ECC was the default for new protocols. TLS 1.3, finalized in 2018, made elliptic-curve key exchange the norm.

The 2000s and 2010s also brought controversy. Dual_EC_DRBG, a NIST random number generator based on elliptic curves, was suspected of containing a backdoor. Although it was a separate algorithm from the signature curves, the incident eroded trust in NIST-generated curve parameters and spurred the development of transparently generated curves such as Curve25519. See [[NIST-Curves]] and [[Curve25519]].

## ECC compared with RSA at the algorithmic level

RSA's security rests on the difficulty of factoring a large composite number $n = pq$. Its public key is $n$ and an exponent $e$; its private key depends on the secret factors. Encryption and signature verification use modular exponentiation with a large modulus.

ECC's security rests on the ECDLP. Its public key is a curve point; its private key is a scalar. Signing and key agreement use scalar multiplication in a much smaller field.

The key-size difference comes from the attacks, not from the operations. The number field sieve factors integers and computes finite-field discrete logs in sub-exponential time. No comparable algorithm is known for well-chosen elliptic curves, so the best attack remains Pollard rho with its square-root cost. A 256-bit ECC key and a 3072-bit RSA key give roughly comparable security.

Operationally, ECC key generation is much faster than RSA key generation, which must find two large primes. ECC signing is usually faster than RSA signing, while RSA verification with a small public exponent can be faster than ECC verification. These details matter in specific applications but do not change the overall conclusion: ECC gives strong security with far smaller keys.

One practical consequence is certificate size. An RSA certificate with a 3072-bit key is larger than an ECDSA certificate with a P-256 key, which matters in handshakes with many certificates. Another consequence is memory and power consumption, which is why ECC dominates in smart cards and IoT devices.

## Learning roadmap through the ECC notes

The ECC notes in this module are designed to be read in a specific order. [[Elliptic-Curve-Mathematics]] develops the Weierstrass equation and the group law. [[Elliptic-Curves-over-Finite-Fields]] explains finite fields, point counting, and Hasse's theorem. [[Point-Addition]] and [[Point-Doubling]] give the geometric and algebraic rules for the group operations. [[Scalar-Multiplication]] shows how to compute $kP$ efficiently. [[ECDLP]] states the hardness assumption and surveys attacks.

The remaining notes move from theory to practice. [[Curve-Parameters]] defines what a valid curve tuple contains. [[NIST-Curves]], [[Curve25519]], [[Ed25519]], [[ECDSA]], and [[EdDSA]] cover specific curves and signature schemes. [[ECC-Security-Considerations]] collects the implementation and deployment lessons.

A reader who wants only the practical bottom line should read this note, [[Elliptic-Curve-Diffie-Hellman]], [[X25519]], [[Ed25519]], and [[ECC-Security-Considerations]]. A reader who wants to understand why the security claims hold should read the full sequence.

## The role of finite fields

A finite field is a set in which addition, subtraction, multiplication, and division (except by zero) are all defined and stay within the set. The familiar examples are the integers modulo a prime, $\mathbb{F}_p$. Finite fields matter because they give exactly the property cryptography needs: arithmetic on a finite set that is easy to compute and hard to reverse.

Over the real numbers, the elliptic-curve group is infinite, and the discrete logarithm has a well-behaved structure that can be solved with ordinary logarithms and numerical methods. Over a finite field, the group is finite, the points are discrete, and there is no smooth structure to exploit. This is the same reason modular arithmetic underlies RSA and finite-field DH; see [[Finite-Fields]] and [[Modular-Arithmetic]].

The size of the field determines the number of available points. Hasse's theorem, described in [[Elliptic-Curves-over-Finite-Fields]], says the group order is close to the field size. Choosing a 256-bit field therefore gives roughly a 256-bit group order, and a subgroup of about 256 bits gives about 128 bits of security.

## Why the point at infinity matters

The point at infinity often confuses newcomers because it does not correspond to a coordinate pair. It is needed for the same reason that zero is needed in ordinary arithmetic: without an identity element, the points would not form a group.

Geometrically, adding a point to its reflection produces a vertical line, which has no third intersection with the curve. Rather than declaring the operation undefined, the theory defines the result as the point at infinity. This makes the group law total, associative, and closed. It also means that $nP = \mathcal{O}$ for the order $n$ of a point, which is the basis of all order checks and of the discrete logarithm problem.

Implementations represent the point at infinity specially, often as a null pointer or as a projective coordinate with $Z = 0$. Failing to handle it is a common source of bugs.

## Security assumptions in one paragraph

ECC security rests on the belief that the ECDLP is hard for well-chosen curves. Specifically, given $P$ and $Q = kP$, finding $k$ should require about $\sqrt{n}$ group operations, where $n$ is the subgroup order. This belief is supported by decades of research, but it is conditional: curves with special structure may admit faster attacks. It is also conditional on implementation quality: side channels and missing validation can leak keys even when the curve is strong. Finally, it is conditional on the adversary being classical; a large quantum computer would break the assumption entirely. These conditions are explored in [[ECDLP]] and [[ECC-Security-Considerations]].

## References

- [Guide to Elliptic Curve Cryptography](https://doi.org/10.1007/b97644) — Darrel Hankerson, Alfred Menezes, Scott Vanstone, Springer, 2004. Accessed 2026-11-24.
- [Elliptic Curve Cryptosystems](https://doi.org/10.1090/S0025-5718-1987-0866109-5) — Neal Koblitz, Mathematics of Computation, Vol. 48, No. 177, January 1987. Accessed 2026-11-24.
- [Uses of Elliptic Curves in Cryptography](https://doi.org/10.1007/3-540-39799-X_31) — Victor S. Miller, CRYPTO 1985, Springer, 1986. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — NIST, May 2020. Accessed 2026-11-24.
- [SEC 1: Elliptic Curve Cryptography, Version 2.0](https://www.secg.org/sec1-v2.pdf) — Certicom Research, May 2009. Accessed 2026-11-24.
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF, January 2016. Accessed 2026-11-24.
