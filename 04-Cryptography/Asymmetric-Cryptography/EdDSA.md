---
title: Edwards-curve Digital Signature Algorithm
aliases:
  - EdDSA
  - Edwards-curve DSA
tags:
  - cryptography
  - ecc
  - signatures
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Edwards-curve Digital Signature Algorithm

> [!info]+ Key idea
>
> EdDSA is a digital signature family built on Edwards curves using a Schnorr-like equation. It derives nonces deterministically from the private key and message, uses complete addition formulas, and is simpler and safer to implement than ECDSA.

## Introduction

EdDSA (Edwards-curve Digital Signature Algorithm) is a modern signature scheme specified in RFC 8032. Unlike ECDSA, which is an elliptic-curve adaptation of DSA, EdDSA is based on a signature equation due to Claus Schnorr, adapted to Edwards curves. The design goals were high speed, small signatures, resistance to side-channel attacks, and immunity to the nonce failures that plague ECDSA.

RFC 8032 defines two instances: Ed25519, using the 255-bit curve described in [[Ed25519]], and Ed448, using the 448-bit curve Curve448 in Edwards form. Ed25519 is by far the most common. Both are approved in NIST FIPS 186-5.

This note presents the general EdDSA framework, explains how it differs from ECDSA, describes the pure and prehash variants, summarizes the security reasoning, and points to the concrete Ed25519 note for worked values and code.

## Historical background

Schnorr signatures were proposed by Claus Schnorr in the late 1980s and are valued for their simplicity and provable security under the discrete logarithm assumption. For various reasons, including patent concerns and standardization choices, DSA and ECDSA were standardized instead of Schnorr in many early systems.

EdDSA, published in 2011 by Bernstein and colleagues, revived the Schnorr approach on Edwards curves. Edwards curves have complete addition formulas, meaning the same formula works for all pairs of points without special cases. This property makes constant-time implementations much easier than with short Weierstrass curves, where point addition and doubling have special cases.

RFC 8032 standardized Ed25519 and Ed448 in 2017. NIST added EdDSA to FIPS 186-5 in 2023, giving it formal approval for US government use.

## Mathematical setting

EdDSA uses a twisted Edwards curve of the form

$$a x^2 + y^2 = 1 + d x^2 y^2$$

over a finite field $\mathbb{F}_p$. For Ed25519, $a = -1$ and the curve is

$$-x^2 + y^2 = 1 + d x^2 y^2.$$

Variables:

- $p$ is the field prime;
- $a$ and $d$ are curve constants;
- $(x, y)$ are point coordinates;
- $B$ is the base point of prime order $L$;
- $L$ is the prime subgroup order;
- $h$ is the cofactor.

The group operations on Edwards curves are complete, so the addition formula has no exceptional cases for distinct points or doubling. This is a major implementation advantage.

## Key generation, signing, and verification

The EdDSA framework, instantiated by Ed25519, works as follows.

Key generation:

1. Generate a random private seed of b bits.
2. Hash the seed to obtain a scalar $a$ after clamping, plus a secret `prefix`.
3. Compute the public key $A = aB$.

Signing a message $M$:

1. Compute the nonce scalar $r = H(\text{prefix} \parallel M) \bmod L$.
2. Compute $R = rB$.
3. Compute the challenge $k = H(R \parallel A \parallel M) \bmod L$.
4. Compute $S = (r + k a) \bmod L$.
5. Output the signature $R \parallel S$.

Verification:

1. Check that $S$ is in the valid range and that $R$ and $A$ are valid points.
2. Compute $k = H(R \parallel A \parallel M) \bmod L$.
3. Accept if

$$S B = R + k A.$$

Variables:

- $a$ is the private scalar;
- $A$ is the public key point;
- $r$ is the nonce scalar;
- $R$ is the nonce point;
- $k$ is the challenge scalar;
- $S$ is the signature scalar;
- $B$ is the base point;
- $H$ is a cryptographic hash function, SHA-512 for Ed25519.

The verification equation follows directly from signing: $S = r + ka$, so $SB = rB + k(aB) = R + kA$. Full details, including the exact byte encodings and the RFC 8032 test vector, are in [[Ed25519]].

## The Schnorr structure

The equation $S = r + k a$ is the Schnorr signature form. The challenge $k$ depends on the message and the nonce point, which makes it infeasible to forge without knowing $a$. The security proof models the hash function as a random oracle and relies on the hardness of the discrete logarithm problem in the curve group.

A key difference from ECDSA is the position of the message in the computation. In ECDSA, the message hash enters the scalar equation as an additive term; in EdDSA, it enters the hash that produces the challenge. Both are sound, but the Schnorr form allows simpler proofs and supports advanced constructions such as threshold signatures and aggregate signatures.

## Deterministic nonces

The most important practical difference from ECDSA is nonce generation. In ECDSA, the signer must generate a fresh random $k$ for each signature, and reusing $k$ leaks the private key. In EdDSA, $r$ is computed as a hash of the secret `prefix` and the message. Since the prefix is secret and the hash is deterministic, the same message produces the same nonce, but an attacker cannot predict it without the prefix.

Benefits:

- No randomness failure can cause nonce reuse.
- Signatures are deterministic, which is useful for testing and reproducibility.
- Implementation is simpler because no random generator is needed during signing.

Trade-offs:

- A fault during signing that changes the computation of a deterministic signature could reveal the key, because the same nonce might be used with a faulty result. Implementations used in hostile environments add fault countermeasures.
- Side-channel attacks must still be considered; the hashing and arithmetic must be constant-time.

RFC 6979 provides a similar deterministic nonce mechanism for ECDSA, described in [[ECDSA]], but EdDSA builds it into the design.

## Pure EdDSA and prehash variants

RFC 8032 defines pure EdDSA, where the message is hashed together with the nonce and public key as described above. It also defines the context and prehash variants:

- Ed25519ph and Ed448ph use a prehash of the message, computed with SHA-512 or SHAKE256, before the EdDSA computation. This is useful when the message is very large or when a specific hash is required by a protocol.
- Contexts allow domain separation, so a signature intended for one application cannot be replayed in another.

The variants are separate signature systems; a key should not be used interchangeably between pure and prehash forms. RFC 8032 discusses the security considerations.

## Ed25519 and Ed448

| Property | Ed25519 | Ed448 |
|---|---|---|
| Field prime | $2^{255} - 19$ | $2^{448} - 2^{224} - 1$ |
| Curve | edwards25519 | edwards448 |
| Security level | about 128 bits | about 224 bits |
| Public key | 32 bytes | 57 bytes |
| Signature | 64 bytes | 114 bytes |
| Hash | SHA-512 | SHAKE256 |

Ed25519 is the default choice for most applications. Ed448 is for designs that want a larger security margin, at the cost of larger keys and signatures.

## Comparison with ECDSA

| Property | ECDSA | EdDSA |
|---|---|---|
| Signature equation | $s = k^{-1}(z + rd)$ | $S = r + k a$ |
| Nonce source | Fresh randomness required | Deterministic from key and message |
| Nonce misuse consequence | Private key recovery | Not applicable through randomness |
| Curve model | Short Weierstrass | Edwards |
| Addition formulas | Exceptional cases | Complete |
| Constant-time implementation | Harder | Easier |
| Public key size | 33 to 65 bytes | 32 bytes (Ed25519) |
| Standards | FIPS 186-5, SEC 1 | RFC 8032, FIPS 186-5 |

EdDSA is generally considered the better design for new systems, but ECDSA remains necessary for compatibility with existing infrastructure such as Bitcoin and older certificates.

## Security considerations

EdDSA security relies on:

- the hardness of the ECDLP in the chosen curve;
- the hash function behaving like a random function;
- correct validation of encoded points during verification;
- constant-time implementation of hashing and arithmetic;
- protection against fault attacks where relevant.

RFC 8032 requires that verifiers check that decoded points are valid and that $S$ is in the allowed range. Implementations that accept non-canonical encodings risk signature malleability or other attacks. [[ECC-Security-Considerations]] covers general elliptic-curve implementation pitfalls.

## Where EdDSA is used

- OpenSSH, TLS 1.3, GnuPG, and age.
- Signal and other messaging protocols.
- Package managers and software signing systems.
- New certificate deployments where Ed25519 support is available.

## Security intuition for the Schnorr equation

The security of EdDSA can be understood from the equation $S = r + ka \bmod L$. A forger knows $B$, $A = aB$, the message $M$, and the challenge hash function. To produce a valid signature, they must find $R$ and $S$ satisfying $SB = R + kA$, where $k$ is the hash of $R$, $A$, and $M$.

If the forger chooses $R$ first, $k$ is fixed, and they would need to find $S$ with $SB = R + kA$. This is equivalent to solving a discrete logarithm, because it requires finding a scalar that maps $B$ to a specific point. If they choose $S$ first, they must find an $R$ whose hash yields a consistent $k$, which requires inverting the hash function. Neither is feasible.

The deterministic derivation of $r$ from the secret prefix and the message adds another layer: even the party signing cannot choose $r$ freely, so they cannot exploit a bad choice of nonce. This is why the scheme is immune to the nonce-reuse failures of ECDSA.

Formal proofs model the hash function as a random oracle and reduce a successful forgery to solving the ECDLP in the underlying group. The reduction is tight, meaning the security of the signature is closely tied to the hardness of the discrete logarithm.

## Threshold and aggregate signatures

Schnorr-style signatures, including EdDSA, support advanced constructions that are awkward with ECDSA.

Threshold signatures let a group of $t$ out of $n$ participants jointly produce a signature, while any fewer than $t$ cannot. Because the Schnorr equation is linear in the secret scalars, secret sharing can be combined with signature generation: each participant contributes a share of $S$, and the shares sum to a valid signature. This is used in distributed key generation and in some cryptocurrency wallets.

Aggregate signatures allow many signatures to be combined into one. In the simplest form, a set of signatures on the same message can be added together, because the $S$ values and $R$ points add linearly. More sophisticated schemes handle different messages with additional mechanisms to prevent rogue-key attacks, where a malicious participant chooses a public key that cancels out others.

Multisignatures let several parties sign the same message and produce a single compact signature. Schnorr-based multisignatures such as MuSig achieve signature sizes independent of the number of signers, which is valuable for blockchain applications where block space is expensive.

These constructions are active areas of research and deployment. They depend on careful protocol design to avoid subtle attacks; a naïve sum of public keys is vulnerable to rogue-key attacks, so practical schemes include proof-of-possession or key-commitment steps.

## EdDSA in standards and protocols

RFC 8032 is the primary specification, defining Ed25519 and Ed448. FIPS 186-5 added EdDSA to the US government's approved signature algorithms in 2023. RFC 8446 permits Ed25519 and Ed448 in TLS 1.3 certificate signatures. OpenSSH supports `ssh-ed25519` keys. Many newer protocols prefer Ed25519 over ECDSA for its implementation safety and performance.

When interoperating, note that pure EdDSA and the prehash variants are distinct signature schemes, and an implementation must know which one a protocol expects. Context strings, where used, must match exactly.

## EdDSA and the random oracle model

The security proof for Schnorr-style signatures, including EdDSA, is usually given in the random oracle model. In this model, the hash function is idealized as a truly random function that everyone can query. A forger is allowed to query the hash on chosen inputs, and the proof shows that any successful forgery can be turned into an algorithm for solving the discrete logarithm.

The random oracle model is a heuristic: real hash functions are deterministic algorithms, not random oracles. A proof in the model does not guarantee security for every possible instantiation, but decades of experience suggest that well-designed hashes such as SHA-512 behave convincingly like random oracles for these purposes. EdDSA's security therefore rests on two assumptions: the ECDLP is hard in the chosen curve, and the hash function does not have exploitable structure.

This is worth stating precisely because some protocols have been broken when a proof in the random oracle model did not translate to the concrete hash. No such break is known for Ed25519.

## Choosing between Ed25519 and Ed448

Ed25519 is the right default for almost every application. It is fast, compact, widely supported, and gives about 128 bits of security, which is considered adequate for the foreseeable future against classical adversaries.

Ed448 is appropriate when a design explicitly wants a larger security margin, for example because the data must remain secure for decades or because policy requires a higher level. Its larger keys and signatures increase bandwidth and storage costs, and library support is less universal.

For post-quantum security, neither is sufficient. Applications with long-term confidentiality requirements should plan a migration to post-quantum signatures such as ML-DSA (FIPS 204) or SLH-DSA (FIPS 205), possibly with hybrid signatures during a transition. See [[ECC-Security-Considerations]].

## Implementation guidance

Applications should use a maintained library rather than implementing EdDSA directly. The Python `cryptography` library, libsodium, OpenSSL, and BoringSSL all provide implementations. A good implementation:

- Generates seeds with a secure random generator.
- Uses complete Edwards formulas and constant-time field arithmetic.
- Decodes points strictly and rejects non-canonical encodings.
- Reduces the challenge and signature scalars modulo $L$ correctly.
- Verifies signatures with a constant-time comparison.
- Provides the official RFC 8032 test vectors in its test suite.

Hand-written implementations should at minimum reproduce every RFC 8032 test vector, including the longer messages and the prehash variants if those are supported. Subtle differences in hashing order or byte order produce signatures that are self-consistent but invalid to others.

## Relationship to the other notes in this module

EdDSA sits at the intersection of several topics developed elsewhere in this module. Its curve is birationally equivalent to Curve25519, described in [[Curve25519]]. Its concrete instantiation, including all byte encodings and the official test vector, is [[Ed25519]]. Its main alternative, which uses the older Weierstrass form and random nonces, is [[ECDSA]]. The general hard problem it relies on is [[ECDLP]], and the implementation pitfalls it avoids are collected in [[ECC-Security-Considerations]].

Reading those notes in sequence gives a complete picture: from the curve mathematics, through the signature construction, to the practical choices that determine whether a deployment is secure.

## Summary of the EdDSA advantage

The essential difference between EdDSA and ECDSA is that EdDSA removes the need for the signer to make a good random choice at signing time. Nonces are derived from a secret prefix and the message, addition formulas have no exceptional cases, and the verification equation is a single linear relation. Each of these properties reduces the number of ways an implementation can fail.

That is why EdDSA is recommended for new systems where interoperability allows it. It is not a stronger algorithm in terms of security level; Ed25519 and P-256 ECDSA both give about 128 bits. It is a better-engineered algorithm, with a design that makes security the default rather than an achievement.

## References

- [RFC 8032: Edwards-Curve Digital Signature Algorithm (EdDSA)](https://www.rfc-editor.org/rfc/rfc8032) — IETF, January 2017. Accessed 2026-11-24.
- [High-Speed High-Security Signatures](https://link.springer.com/chapter/10.1007/978-3-642-23951-9_9) — Daniel J. Bernstein, Niels Duif, Tanja Lange, Peter Schwabe, Bo-Yin Yang, CHES 2011, Springer, 2011. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard (DSS)](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf) — NIST, February 2023. Accessed 2026-11-24.
- [Efficient Signature Generation by Smart Cards](https://doi.org/10.1007/BF00196725) — Claus-P. Schnorr, Journal of Cryptology, Vol. 4, 1991. Accessed 2026-11-24.
- [RFC 6979: Deterministic Usage of DSA and ECDSA](https://www.rfc-editor.org/rfc/rfc6979) — IETF, August 2013. Accessed 2026-11-24.
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF, January 2016. Accessed 2026-11-24.
