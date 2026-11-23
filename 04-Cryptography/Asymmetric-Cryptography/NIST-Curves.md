---
title: NIST Curves
aliases:
  - NIST P-curves
  - FIPS curves
  - P-256
tags:
  - cryptography
  - ecc
  - standards
  - nist
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# NIST Curves

> [!info]+ Key idea
>
> The NIST curves are elliptic curves standardized by the US National Institute of Standards and Technology for digital signatures and key agreement. They are widely deployed and approved, but their constants and generation process have been questioned, which is why many modern systems prefer transparently generated curves such as Curve25519.

## Introduction

The NIST curves are a set of elliptic curves published by NIST for use in US government cryptography and adopted widely in industry. The prime-field curves are named P-224, P-256, P-384, and P-521, where the number indicates the bit length of the field prime. An older curve, P-192, has been deprecated. There are also binary-field curves named B-233, B-283, B-409, and B-571 and K-233, K-283, K-409, and K-571.

These curves appear in many standards and products: P-256 is used in TLS, in smart cards, and in many hardware security modules; secp256k1, a related but non-NIST curve, is used by Bitcoin. Understanding the NIST curves means understanding both their technical properties and the trust questions that surround them.

This note lists the curves and their parameters, explains their status in current standards, presents the security properties, discusses the controversy around their origins, and gives guidance on when they are and are not appropriate. [[Curve25519]] presents the main alternative.

> [!warning]+ Not all curves are secure
>
> The name "NIST curve" does not by itself guarantee safety. Some curves in various standards have been broken or deprecated. Always use a curve from a current, trusted standard and verify its parameters; see [[Curve-Parameters]] and [[ECC-Security-Considerations]].

## The prime-field curves

The four current NIST prime-field curves are defined by $y^2 = x^3 - 3x + b \pmod p$, with the coefficient $a = -3$ fixed and $b$ chosen per curve. Fixing $a = -3$ allows a small optimization in the arithmetic.

The field primes have special forms that make modular reduction efficient:

- $p_{224} = 2^{224} - 2^{96} + 1$
- $p_{256} = 2^{256} - 2^{224} + 2^{192} + 2^{96} - 1$
- $p_{384} = 2^{384} - 2^{128} - 2^{96} + 2^{32} - 1$
- $p_{521} = 2^{521} - 1$ (a Mersenne prime)

The following table summarizes the curves and their approximate security levels, following NIST SP 800-57.

| Curve | Field size | Approximate security | Common aliases |
|---|---|---|---|
| P-224 | 224 bits | 112 bits | secp224r1 |
| P-256 | 256 bits | 128 bits | secp256r1, prime256v1 |
| P-384 | 384 bits | 192 bits | secp384r1 |
| P-521 | 521 bits | 256 bits | secp521r1 |

P-192, once included, provides about 96 bits of security and has been removed from current standards. It should not be used in new systems.

The binary curves (B and K families) are defined over $\mathbb{F}_{2^m}$. They offer similar security levels but are less common in new deployments because prime-field arithmetic is generally easier to implement correctly and is better supported in modern libraries.

## Standards status

NIST FIPS 186-5, published in February 2023, approves ECDSA using P-224, P-256, P-384, and P-521, as well as EdDSA with Ed25519 and Ed448. This is the current Digital Signature Standard. Earlier versions, FIPS 186-3 and 186-4, introduced and refined the elliptic-curve signatures.

NIST SP 800-56A Rev. 3 approves elliptic-curve key agreement using these curves, with requirements for point validation and key checks. RFC 8446 permits P-256 and P-384 in TLS 1.3 under the names `secp256r1` and `secp384r1`. SEC 1 defines the same curves under the `secp...r1` names.

> [!note]+ Verified standard names
>
> FIPS 186-5 is the current Digital Signature Standard. The post-quantum standards are FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), and FIPS 205 (SLH-DSA). Do not describe draft algorithms as final standards. This note describes only approved elliptic curves.

## Security properties

The NIST prime curves have strong mathematical properties:

- Their orders are prime or have a large prime factor with a small cofactor ($h = 1$ for the prime-field curves, since the group order itself is prime).
- They are not supersingular and have large embedding degrees, resisting the MOV attack.
- They are not anomalous, avoiding the Smart-Satoh-Semaev attack.
- They use $a = -3$, which permits efficient arithmetic.

Their security levels follow the generic Pollard rho estimate: about half the field size in bits. P-256 gives about 128 bits of security, which is considered adequate for new systems as of this writing, though post-quantum migration is underway.

The main technical concern is not a known break but the question of how the curve constants were chosen.

## The controversy over curve origins

The coefficients $b$ of the NIST prime curves were generated from seeds using a hash-based process described in the standards. For example, the seed for P-256 is a specific 256-bit value, and hashing it produces the coefficient. The problem, critics argue, is that the seeds themselves appear to be arbitrary numbers with no explanation of how they were selected.

This matters because of a possible "nothing up my sleeve" failure. If an attacker with special knowledge searched many seeds until finding a curve with a weakness known only to them, they could publish a curve that looks random and secure but is actually weak. Verifying the hash derivation confirms only that $b$ came from the seed, not that the seed was chosen honestly.

The concern was amplified by the revelation that NIST's Dual_EC_DRBG, a random number generator based on elliptic curves, contained a suspected backdoor. Although Dual_EC_DRBG is a separate algorithm from the signature curves, the incident reduced trust in NIST's elliptic-curve choices.

Prominent cryptographers, including Daniel J. Bernstein and Tanja Lange through the SafeCurves project, have analyzed the curves against a list of security criteria and advocated for curves with fully transparent generation. There is no public evidence that any NIST curve is backdoored, and no known attack breaks them faster than Pollard rho. The debate is about trust and defense in depth, not a demonstrated vulnerability.

> [!important]+ Do not overstate the controversy
>
> There is no proof that NIST curves are weak or backdoored. They remain approved standards and are safe from all known classical attacks when correctly implemented. The criticism is that their generation is less transparent than newer curves, which motivates preferring transparently generated alternatives in new designs.

## Comparison with Curve25519

The following table contrasts P-256 with Curve25519, the most common alternative.

| Property | P-256 | Curve25519 |
|---|---|---|
| Field | $2^{256} - 2^{224} + 2^{192} + 2^{96} - 1$ | $2^{255} - 19$ |
| Curve form | Short Weierstrass | Montgomery |
| Cofactor | 1 | 8 |
| Constant origin | Hash of an unexplained seed | Small constant 486662 from a documented search |
| Signature scheme | ECDSA | Ed25519 (EdDSA) |
| Constant-time implementation | Harder | Designed for it |

P-256 has cofactor 1, which simplifies point validation. Curve25519 has cofactor 8 and requires clamping and all-zero checks, but its arithmetic is faster and its constant-time implementation is simpler. Both give roughly 128-bit security. [[Curve25519]] and [[X25519]] cover the alternative in depth.

## Choosing between curves

For a new system:

- If interoperability with existing infrastructure or regulatory approval of NIST curves is required, P-256 and P-384 are reasonable and widely supported choices.
- If a modern, transparently generated curve is preferred and the protocol permits it, X25519 for key exchange and Ed25519 for signatures are excellent choices.
- Avoid P-192, binary curves in new designs unless required, and any curve not from a trusted standard.
- Never accept arbitrary curve parameters supplied by a peer; use a fixed list of named curves. TLS 1.3 enforces this.

The broader decision framework is in [[ECC-Security-Considerations]].

## Worked parameter illustration

For P-256, the tuple $(p, a, b, G, n, h)$ is:

- $p = 2^{256} - 2^{224} + 2^{192} + 2^{96} - 1$
- $a = -3 \bmod p$
- $b =$ the 256-bit value derived from the published seed
- $G =$ a published base point of order $n$
- $n =$ a 256-bit prime close to $p$
- $h = 1$

Because $h = 1$, the full group has prime order and every point except infinity generates it. This is convenient: a received point is valid if it lies on the curve and is not infinity. There is no need for a separate subgroup check, although implementations still validate that the point satisfies the curve equation.

The exact values of $b$, $G$, and $n$ are long hexadecimal constants published in FIPS 186-5 and SEC 2. They are not reproduced here to avoid transcription errors; consult the standard when implementing.

## FIPS 186 history and scope

The Digital Signature Standard has evolved through several revisions. FIPS 186, published in 1994, specified DSA. FIPS 186-2 added elliptic-curve DSA and RSA. FIPS 186-3 in 2009 expanded the elliptic-curve curves and added larger sizes. FIPS 186-4 in 2013 refined the approved curves and removed some weaker ones. FIPS 186-5, published in February 2023, is the current version. It approves DSA, RSA, ECDSA using the P and B curves, and EdDSA using Ed25519 and Ed448.

The inclusion of EdDSA in FIPS 186-5 is significant: it brings the modern, deterministic signature scheme into the approved set, so systems that need FIPS validation are no longer limited to ECDSA and DSA. It also reflects the maturity of RFC 8032.

NIST SP 800-56A Rev. 3 covers key agreement rather than signatures. It approves elliptic-curve DH with the same curves and specifies the validation procedures that implementations must perform. FIPS 186-5 and SP 800-56A together form the US government's approved elliptic-curve toolkit.

## Alternative curve sets

The NIST curves are not the only standardized options.

SEC 1 and SEC 2, from the Standards for Efficient Cryptography Group, define curves named `secp...r1` (random seed) and `secp...k1` (Koblitz). The P-curves overlap with the NIST set: secp256r1 is P-256. secp256k1 is a different curve with a special form, $y^2 = x^3 + 7$ over $2^{256} - 2^{32} - 977$. It is not a NIST curve and is used mainly in Bitcoin. Its special structure gives efficient arithmetic but also means it does not meet some transparency criteria; it remains widely used and has no known practical weakness.

ECC Brainpool published the Brainpool curves in 2005, generated with a documented procedure intended to avoid suspicion about the constants. BrainpoolP256r1 and larger variants are used in some European systems.

ANSSI, the French security agency, published the FRP256v1 curve with its own generation rationale.

Curve25519 and Curve448, standardized in RFC 7748, use fully transparent generation and are the preferred choice in many new protocols; see [[Curve25519]].

The existence of multiple sets reflects different trust models and design goals. Interoperability and regulatory requirements often determine the choice more than pure cryptography does.

## Migration guidance

For systems already using NIST curves, there is no emergency based on current public cryptanalysis. P-256 and P-384 remain approved and secure against all known classical attacks. The main reasons to migrate would be a need for the efficiency and implementation simplicity of Curve25519, or a policy preference for transparently generated curves.

Any migration must be planned carefully. Changing the curve changes key formats, certificate contents, and protocol negotiation. A phased approach is typical: add support for the new curve while retaining the old one, negotiate the new curve where both sides support it, and eventually deprecate the old one. TLS 1.3's supported_groups extension supports this pattern.

For new systems, the choice is simpler. Use X25519 for key exchange and Ed25519 for signatures unless interoperability or certification requires NIST curves. Both are approved in current standards and have excellent implementation support.

## Security margins

The security levels in the table are estimates based on the best known attacks. A 256-bit curve gives roughly 128 bits of security against classical adversaries. Some designers prefer P-384 or Curve448 for a larger margin against future analytical advances, at the cost of larger keys and slower operations.

RFC 7748 explicitly offers Curve448 as a hedge: its about 224-bit security level gives room against improvements in cryptanalysis that might reduce the effective strength of 256-bit curves. Neither curve resists a large quantum computer, so post-quantum migration is a separate concern; see [[ECC-Security-Considerations]].

## Binary curves in the NIST set

In addition to the prime-field P-curves, FIPS 186-5 includes binary-field curves. The B-curves use a polynomial basis and the K-curves use a normal basis: B-233, B-283, B-409, B-571 and K-233, K-283, K-409, K-571. The numbers indicate the field size $2^m$.

Binary curves were attractive because arithmetic over $\mathbb{F}_{2^m}$ maps naturally to hardware: addition is XOR, and multiplication can be implemented with shifts and reductions. However, the special equations required in characteristic two are more complex, and some binary curves have been found to have security properties below their nominal level. The National Institute of Standards and Technology has maintained them in the standard, but many other organizations and protocol specifications discourage their use in new systems.

For a new application, prime-field curves are the clear choice. P-256 and Curve25519 have broad library and hardware support, whereas binary curves are increasingly legacy.

## Interoperability considerations

Choosing a curve is rarely a purely cryptographic decision. Real systems must interoperate with certificates, clients, and hardware that may support only a subset of curves.

P-256 has the widest support. It appears in virtually every TLS implementation, in smart cards, in hardware security modules, and in operating system cryptographic frameworks. A service that needs to work with the broadest range of clients will usually offer P-256.

Curve25519 and Ed25519 are supported by modern libraries and protocols but may be absent in older hardware or in systems with strict certification requirements. Since FIPS 186-5 approved EdDSA, this gap is narrowing.

A common strategy is to offer multiple curves and negotiate. A server can present both an ECDSA P-256 certificate and an Ed25519 certificate, letting the client choose. This improves interoperability but increases operational complexity and the size of the handshake.

## Verifying curve constants

When implementing a curve, copy constants from an authoritative source rather than retyping them from memory. A single hexadecimal digit error produces a different curve and will cause interoperability failures or, worse, subtle security issues.

Official test vectors are essential. Sign and verify a known message, compute a known public key from a known private key, and perform a known ECDH exchange. If all match the published values, the constants are likely correct.

Libraries that expose named curves avoid this problem entirely. Applications should use `ec.SECP256R1()` rather than constructing parameter objects from hexadecimal strings.

## References

- [FIPS 186-5: Digital Signature Standard (DSS)](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf) — NIST, February 2023. Accessed 2026-11-24.
- [NIST SP 800-56A Rev. 3: Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Ar3.pdf) — NIST, April 2018. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — NIST, May 2020. Accessed 2026-11-24.
- [SEC 2: Recommended Elliptic Curve Domain Parameters, Version 2.0](https://www.secg.org/sec2-v2.pdf) — Certicom Research, January 2010. Accessed 2026-11-24.
- [SafeCurves: choosing safe curves for elliptic-curve cryptography](https://safecurves.cr.yp.to/) — Daniel J. Bernstein and Tanja Lange, current. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, August 2018. Accessed 2026-11-24.
