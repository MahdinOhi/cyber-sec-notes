---
title: DSA
aliases:
  - Digital Signature Algorithm
  - Digital Signature Standard
tags:
  - cryptography
  - asymmetric-cryptography
  - digital-signatures
  - standards
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# DSA

> [!info]+ Key idea
>
> DSA is a U.S. federal digital signature algorithm based on the discrete logarithm problem in a prime-order subgroup. It is a standardized refinement of ElGamal and Schnorr signatures, but FIPS 186-5 no longer approves it for generating new signatures.

## Introduction and standards status

The Digital Signature Algorithm was proposed by NIST in 1991 as part of the Digital Signature Standard (DSS) and became FIPS 186 in 1994. It was designed to provide a federal standard for digital signatures with a compact signature size and no patent licensing barrier. DSA is a variant of the [[ElGamal-Signatures|ElGamal signature scheme]] and of Schnorr signatures, adapted to use a prime-order subgroup and to produce two fixed-width integers.

> [!important]+ Current standards status
>
> NIST published FIPS 186-5 on 3 February 2023. That revision specifies EdDSA and RSA-based signatures and no longer approves DSA for generating new signatures. Verification of DSA signatures created before the implementation date remains allowed for legacy compatibility. Do not select DSA for new systems. Use [[EdDSA]], [[ECDSA]], RSA with PSS padding, or the post-quantum [[ML-DSA]] and [[SLH-DSA]] instead.

This note explains DSA because it is historically central and because its structure makes the nonce-reuse problem especially clear. Everything said here about the importance of the random value $k$ applies equally to [[ECDSA]], which is the elliptic-curve analogue still in wide use.

## Parameters and keys

DSA operates in the multiplicative group modulo a large prime $p$. A prime $q$ divides $p-1$, and the generator $g$ has order exactly $q$. Working in a prime-order subgroup avoids the small-subgroup weaknesses that affect naive ElGamal implementations.

Historical FIPS 186-4 parameter lengths are shown below. These are no longer recommended for new systems under FIPS 186-5, but they explain how the algorithm was deployed.

| Modulus length $L$ | Subgroup length $N$ | Historical use |
|---|---|---|
| 1024 bits | 160 bits | Legacy, now considered too weak |
| 2048 bits | 224 bits | Legacy |
| 2048 bits | 256 bits | Common legacy deployment |
| 3072 bits | 256 bits | Larger legacy deployment |

With a hash function $H$, the hash output is truncated or padded so it is at most $N$ bits before being interpreted as an integer. SHA-2 functions are used in modern deployments; the original standard used SHA-1, which is deprecated. See [[SHA-2]] and [[Hash-Length-and-Security]] for why the hash output length matters.

### Key generation

Key generation has two phases.

First, the domain parameters $(p, q, g)$ are chosen. Select an $N$-bit prime $q$, then an $L$-bit prime $p$ such that $q$ divides $p-1$. Choose a base value $h$ and compute

\[
g \equiv h^{(p-1)/q} \pmod p.
\]

If $g = 1$, choose another $h$ and retry. The result $g$ has order $q$ because raising it to the power $q$ gives $h^{p-1} \equiv 1 \pmod p$ by Fermat's little theorem.

Second, each user picks a private key $x$ uniformly from $\{1, \dots, q-1\}$ and computes the public key

\[
y \equiv g^{x} \pmod p.
\]

The private key is $x$ and the public key is $y$, together with the shared parameters $(p, q, g)$.

## Signing and verification

### Signing

To sign a message $m$, the signer computes the hash $H(m)$ and performs the following steps.

1. Choose a fresh random integer $k$ with $1 \le k \le q-1$ that has never been used before.
2. Compute

\[
r \equiv \left(g^{k} \bmod p\right) \bmod q.
\]

If $r = 0$, choose a new $k$.

3. Compute the modular inverse $k^{-1} \bmod q$ using the extended Euclidean algorithm from [[Extended-Euclidean-Algorithm]].
4. Compute

\[
s \equiv k^{-1}\left(H(m) + x\,r\right) \pmod q.
\]

If $s = 0$, choose a new $k$.

The signature is the pair $(r, s)$. Both components are integers smaller than $q$, so the signature is roughly $2N$ bits long, which is much smaller than an RSA signature for comparable security.

### Verification

The verifier checks that $0 < r < q$ and $0 < s < q$, then computes

\[
w \equiv s^{-1} \pmod q,
\]

\[
u_1 \equiv H(m)\,w \pmod q,
\]

\[
u_2 \equiv r\,w \pmod q,
\]

\[
v \equiv \left(g^{u_1}\,y^{u_2} \bmod p\right) \bmod q.
\]

The signature is accepted if and only if $v = r$. The derivation of this equality is the same as in [[ElGamal-Signatures]] and is repeated briefly here because DSA uses $y$ for the public key rather than $h$.

Starting from the signing equation, multiply by $s^{-1}$:

\[
k \equiv H(m)\,s^{-1} + x\,r\,s^{-1} \equiv u_1 + x\,u_2 \pmod q.
\]

Since $g$ has order $q$, exponents may be reduced modulo $q$:

\[
g^{k} \equiv g^{u_1 + x u_2} \equiv g^{u_1}\,(g^{x})^{u_2} \equiv g^{u_1}\,y^{u_2} \pmod p.
\]

Reducing modulo $q$ gives $r = v$.

## Worked example with deliberately tiny numbers

Let $p = 23$, $q = 11$, and $g = 2$. Since $2^{11} = 2048 \equiv 1 \pmod{23}$, the element $g$ has order 11. Let the private key be $x = 6$, giving the public key

\[
y \equiv 2^{6} = 64 \equiv 18 \pmod{23}.
\]

Take a message whose hash is $H(m) = 3$ and choose $k = 5$.

Compute $r$:

\[
g^{k} = 2^{5} = 32 \equiv 9 \pmod{23}, \qquad r = 9 \bmod 11 = 9.
\]

The inverse of $k = 5$ modulo 11 is 9, because $5 \cdot 9 = 45 \equiv 1 \pmod{11}$. Then

\[
x\,r = 6 \cdot 9 = 54 \equiv 10 \pmod{11},
\]

\[
H(m) + x r = 3 + 10 = 13 \equiv 2 \pmod{11},
\]

\[
s \equiv 9 \cdot 2 = 18 \equiv 7 \pmod{11}.
\]

The signature is $(r, s) = (9, 7)$.

Verification: $w = s^{-1} = 7^{-1} \bmod 11 = 8$. Then $u_1 = 3 \cdot 8 = 24 \equiv 2$ and $u_2 = 9 \cdot 8 = 72 \equiv 6$, all modulo 11. Now

\[
g^{u_1} = 2^{2} = 4, \qquad y^{u_2} = 18^{6} \equiv 8 \pmod{23}
\]

because $18^2 \equiv 2$ and $18^6 = (18^2)^3 \equiv 2^3 = 8$. Thus

\[
v \equiv (4 \cdot 8) \bmod 23 \bmod 11 = 32 \bmod 23 \bmod 11 = 9 \bmod 11 = 9.
\]

Since $v = 9 = r$, the signature is valid.

These numbers are far too small to be secure. With $q = 11$, an attacker can brute-force the private key $x$ immediately.

## Signature workflow

```mermaid
flowchart TD
    A["Domain parameters p q g are shared"] --> B["User picks private x and publishes y as g to the x mod p"]
    B --> C["Signer hashes the message to H(m)"]
    C --> D["Choose fresh random k"]
    D --> E["Compute r from g to the k mod p then mod q"]
    E --> F["Compute s from k inverse times H(m) plus x times r mod q"]
    F --> G["Signature is pair r and s"]
    G --> H["Verifier checks r and s are within range"]
    H --> I["Compute w u1 u2 and v from public key"]
    I --> J{"Does v equal r"}
    J -->|"yes"| K["Accept signature"]
    J -->|"no"| L["Reject signature"]
```

The diagram highlights that the verifier never sees $x$ or $k$. It only uses the public key $y$, the parameters, the message hash, and the two signature integers.

## Nonce discipline and key recovery

The random value $k$ is the single most dangerous part of DSA. It must be unique, unpredictable, and generated with a cryptographically secure random source. Three failure modes destroy security.

First, reusing $k$ for two messages with hashes $H_1$ and $H_2$ gives the same $r$ and two equations:

\[
s_1 \equiv k^{-1}(H_1 + x r) \pmod q, \qquad s_2 \equiv k^{-1}(H_2 + x r) \pmod q.
\]

Subtracting and solving yields

\[
k \equiv (H_1 - H_2)(s_1 - s_2)^{-1} \pmod q,
\]

\[
x \equiv (s_1 k - H_1)\,r^{-1} \pmod q.
\]

The private key is completely exposed.

Second, a predictable $k$ is equally fatal. An attacker who guesses $k$ computes $x \equiv (s k - H(m)) r^{-1} \pmod q$ from a single signature.

Third, partial knowledge of $k$ across many signatures can be turned into a key recovery attack with lattice reduction. This is why biased or truncated nonces are unsafe even when they are not repeated.

RFC 6979 specifies deterministic generation of $k$ from the private key and the message hash using HMAC-DRBG, which removes the risk of a bad random source. The same technique is used with [[ECDSA]]. [[EdDSA]] derives its nonce by hashing the secret and message, making deterministic operation intrinsic.

## Security analysis

DSA is existentially unforgeable under chosen message attack if the discrete logarithm problem is hard in the chosen group and $k$ is properly random. The proof is in the random oracle model, so it assumes an ideal hash function.

Practical considerations:

- Parameter strength: 1024-bit DSA is obsolete. Historically, 2048/256 and 3072/256 were used for longer-lived keys, but since DSA is no longer approved for new signatures this is largely a legacy concern.
- Hash truncation: truncating a SHA-2 hash to $N$ bits is safe only when the truncated length still resists collision attacks. See [[Birthday-Bound]].
- Subgroup validation: shared parameters must be generated and validated carefully, and received values must lie in the prime-order subgroup.
- Side channels: computing $s$ involves the secret $x$, and operations with $k$ involve secret data. Implementations must use constant-time arithmetic or blinding, as with [[Timing-Attacks]] against RSA.
- Quantum threat: Shor's algorithm breaks the discrete logarithm problem on a sufficiently large quantum computer, so DSA offers no long-term post-quantum security. See [[Quantum-Computing-and-Cryptography]].

## DSA in context

| Property | DSA | ECDSA | EdDSA | ML-DSA |
|---|---|---|---|---|
| Group | Prime-order subgroup of $\mathbb{Z}_p^{*}$ | Elliptic curve group | Edwards curve group | Module lattices |
| Hard problem | Discrete logarithm | Elliptic-curve DLP | Elliptic-curve DLP | Module-LWE and Module-SIS |
| New signing approved by FIPS 186-5 | No | Yes, within limits | Yes | Yes, under FIPS 204 |
| Nonce | Random $k$, RFC 6979 optional | Random $k$, RFC 6979 optional | Derived deterministically | Rejection sampling |
| Post-quantum | No | No | No | Yes |

DSA's main modern role is verifying old signatures and serving as a teaching example for the broader family of discrete-logarithm signatures. See [[Digital-Signature-Fundamentals]] for the general framework, [[ElGamal-Signatures]] for the construction it refines, and [[ECDSA]] for the still-deployed elliptic-curve form.

## Domain parameter generation and validation

The shared parameters $(p, q, g)$ are a trust point for the whole system. FIPS 186-4 specified procedures for generating provable primes so that $q$ divides $p-1$ and both primes resist known factoring methods. A common construction uses a safe prime $p = 2q + 1$, which forces the subgroup of order $q$ to be as large as possible. The generator is derived as $g = h^{(p-1)/q} \bmod p$ from a random base $h$, then checked to ensure it is not the identity.

Verifiers should validate domain parameters before trusting signatures. The checks include confirming that $p$ and $q$ are prime and of the expected length, that $q$ divides $p-1$, that $1 < g < p$, and that $g^{q} \bmod p = 1$. If these checks are skipped, an attacker may choose weak parameters that make signature forgery or key recovery easy. Parameter validation is the signature analogue of the subgroup validation recommended in [[ElGamal-Encryption]].

Parameters may be generated by a standards body, a vendor, or an individual user. When shared across a large population, they become a high-value target for manipulation, which is why standardized parameter sets are preferred over locally invented ones.

## Legacy deployments and deprecation

DSA was once widely used in SSH, IPsec, PGP, and government systems. Its 160-bit subgroup with a 1024-bit modulus is now considered too weak, and NIST Special Publication 800-57 assigns it a security strength below current recommendations. OpenSSH removed DSA support in version 10.0, reflecting the general trend.

The relevant distinction for a reader is between verifying old data and creating new signatures. Because FIPS 186-5 no longer approves DSA for signature generation, new systems should choose [[EdDSA]] or [[ECDSA]] for classical use and [[ML-DSA]] or [[SLH-DSA]] when post-quantum security is needed. Old signatures remain meaningful as historical evidence if the parameters were sound and the signing key was protected, so verification support persists in libraries. Signing new data with DSA is a deprecation problem, not a mathematical break of the primitive.

## DSA compared with Schnorr signatures

Schnorr signatures were published in 1989 and use the relation $R = g^{k}$, $e = H(R \,\|\, m)$, and $s = k + x e \bmod q$. Verification checks $g^{s} \equiv R\,h^{e} \pmod p$. DSA can be seen as a variant that moves part of the challenge into the response formula and uses $r$ as a reduced commitment.

| Property | DSA | Schnorr |
|---|---|---|
| Signature components | Two integers modulo $q$ | One group element and one scalar |
| Verification equation | $v = (g^{u_1} y^{u_2} \bmod p) \bmod q$ | $g^{s} = R h^{e}$ |
| Aggregation | Not supported natively | Supported, basis of MuSig |
| Standard status | No longer approved for new signing by FIPS 186-5 | Used in many modern protocols |
| Historical driver | Avoided contested patents | Patent issues delayed adoption |

The linearity of Schnorr signatures makes them attractive for multi-signature and threshold settings, where several parties jointly sign a single transaction. DSA's structure does not support this cleanly, which is another reason the ecosystem has moved on.

## Computational cost and why the design mattered

DSA was designed at a time when RSA signatures were much larger and patent concerns surrounded public-key cryptography. Its two-integer signature is compact, and precomputation helps: the expensive modular exponentiation $g^{k} \bmod p$ and the inverse $k^{-1} \bmod q$ depend only on $k$, not on the message, so a signer can prepare a pool of nonce values in advance and use them as messages arrive. Verification requires two exponentiations but no secret data, making it suitable for busy servers.

That design advantage is no longer decisive. EdDSA offers similar or smaller signatures with deterministic nonces, and post-quantum schemes trade size for quantum resistance. The historical lesson is that algorithm choice depends on the whole environment: patents, standards, hardware, message size, and operational discipline all mattered. A scheme that is mathematically elegant can still fail in practice if implementers mishandle the nonce, which is the recurring problem shown by the key-recovery equations earlier.

## Summary for learners

DSA is best understood as a bridge between the original ElGamal signature idea and the standardized discrete-logarithm signatures that followed. Its algebra is compact and its verification equation is a direct consequence of modular exponentiation in a prime-order group. Its operational lesson is equally important: a single bad random value can reveal the entire private key. Both lessons carry forward to [[ECDSA]] and to the rejection-sampling discipline of [[ML-DSA]], where randomness is still central but is handled through a controlled accept-or-reject procedure rather than a single nonce.

## References

- [Digital Signature Standard](https://doi.org/10.6028/NIST.FIPS.186-5) — NIST, FIPS 186-5, 3 February 2023. Accessed 2026-11-24.
- [Digital Signature Standard](https://csrc.nist.gov/pubs/fips/186-4/final) — NIST, FIPS 186-4, 19 July 2013. Accessed 2026-11-24.
- [Recommendation for Key Management Part 1: General](https://doi.org/10.6028/NIST.SP.800-57pt1r5) — NIST, Special Publication 800-57 Part 1 Rev. 5, 2016. Accessed 2026-11-24.
- [Deterministic Usage of the Digital Signature Algorithm and Elliptic Curve Digital Signature Algorithm](https://www.rfc-editor.org/info/rfc6979) — IETF, RFC 6979, 2013. Accessed 2026-11-24.
- [Handbook of Applied Cryptography](https://cacr.uwaterloo.ca/hac/) — Alfred Menezes, Paul van Oorschot, and Scott Vanstone, CRC Press, 1996, chapter 11. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://www.crcpress.com/Introduction-to-Modern-Cryptography/Katz-Lindell/p/book/9781135358592) — Jonathan Katz and Yehuda Lindell, CRC Press, third edition, 2021. Accessed 2026-11-24.
