---
title: ML-DSA
aliases:
  - Module-Lattice-Based Digital Signature Standard
  - FIPS 204
  - Dilithium
tags:
  - cryptography
  - post-quantum
  - lattice
  - digital-signatures
  - standards
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# ML-DSA

> [!info]+ Key idea
>
> ML-DSA is the NIST post-quantum digital signature standard defined in FIPS 204 and finalized on 13 August 2024. It is derived from CRYSTALS-Dilithium, relies on module-lattice problems, and uses Fiat-Shamir with rejection sampling to produce signatures without leaking the secret key.

## Introduction

ML-DSA, the Module-Lattice-Based Digital Signature Standard, is NIST FIPS 204, published in final form on 13 August 2024. It is the lattice-based successor to signatures such as [[RSA-PSS]], [[DSA]], [[ECDSA]], and [[EdDSA]], all of which are broken by Shor's algorithm on a sufficiently large quantum computer. The algorithm is derived from CRYSTALS-Dilithium, which NIST selected in 2022 for post-quantum signatures.

The general interface and security goals of a signature scheme are established in [[Digital-Signature-Fundamentals]]. What makes ML-DSA distinctive is its internal construction: it uses the module-lattice setting introduced in [[Lattice-Based-Cryptography]] and a technique called Fiat-Shamir with aborts, where a candidate signature is rejected if its distribution would reveal information about the secret.

> [!important]+ Standards accuracy
>
> ML-DSA is a finalized NIST standard, FIPS 204, dated 13 August 2024. The earlier draft was FIPS 204 ipd and is not the current specification. NIST has noted minor errata to be corrected in a future revision. Do not describe other lattice signature candidates such as Falcon as finalized NIST FIPS standards.

## Parameters and sizes

FIPS 204 defines three parameter sets. The standard names and their approximate NIST security levels are:

| Parameter set | Module dimensions $(k, l)$ | Public key | Signature | NIST level |
|---|---|---|---|---|
| ML-DSA-44 | $(4, 4)$ | 1312 bytes | 2420 bytes | 2 |
| ML-DSA-65 | $(5, 6)$ | 1952 bytes | 3309 bytes | 3 |
| ML-DSA-87 | $(7, 8)$ | 2592 bytes | 4627 bytes | 5 |

The numbers $k$ and $l$ are the dimensions of the module: $k$ is the output dimension and $l$ is the secret dimension. Larger values give higher security at the cost of larger keys and signatures. The shared lattice ring is $R_q = \mathbb{Z}_q[x]/(x^{256}+1)$ with $q = 8380417$, a prime chosen to support efficient number theoretic transforms and the required rounding operations.

Signatures are much larger than Ed25519's 64 bytes but dramatically smaller than the hash-based signatures in [[SLH-DSA]]. This size advantage is why ML-DSA is the default choice for certificates and TLS authentication in post-quantum deployments.

## Mathematical foundation

ML-DSA relies on two related module-lattice assumptions.

The Module Learning with Errors problem, described in [[Lattice-Based-Cryptography]], hides a secret vector $\mathbf{s}$ in a noisy linear relation $\mathbf{t} \approx A\mathbf{s}$. This hides information about the secret key.

The Module Short Integer Solution problem asks for a short vector $\mathbf{z}$ satisfying $A\mathbf{z} \equiv 0 \pmod q$ for a random matrix $A$. Forging an ML-DSA signature without the secret would effectively require finding such a short vector, which is believed hard even quantumly.

Combining both assumptions in one scheme lets the designers prove that forgeries are as hard as solving worst-case lattice problems, under the random oracle model.

### Variables used in this note

- $q$ is the modulus and $n = 256$ is the ring dimension.
- $k$ and $l$ are the module dimensions.
- $A \in R_q^{k \times l}$ is a public matrix derived from a short seed.
- $\mathbf{s}_1 \in R_q^{l}$ and $\mathbf{s}_2 \in R_q^{k}$ are secret vectors with small coefficients.
- $\mathbf{t} \equiv A\mathbf{s}_1 + \mathbf{s}_2 \pmod q$ is the public vector.
- $\gamma_1$ bounds the coefficients of the masking vector $\mathbf{y}$.
- $\beta$ is the rejection bound used to control information leakage.
- $\omega$ is the maximum number of nonzero entries in the hint vector.
- $\mu$ is the hashed message together with public key data.
- $c$ is a challenge polynomial with a few coefficients equal to $\pm 1$.
- $\mathbf{z} = \mathbf{y} + c\mathbf{s}_1$ is the candidate response included in the signature.
- $\mathbf{h}$ is a hint vector that tells the verifier how rounding was performed.

## Key generation

Key generation proceeds as follows.

1. Generate a 32-byte seed $\xi$ and derive from it a matrix seed $\rho$ and a noise seed.
2. Expand $\rho$ deterministically with SHAKE128 to obtain the matrix $A$. Storing only the seed keeps the public key compact.
3. Sample the small secret vectors $\mathbf{s}_1$ and $\mathbf{s}_2$ with coefficients in $[-\gamma_1, \gamma_1]$.
4. Compute

\[
\mathbf{t} \equiv A\mathbf{s}_1 + \mathbf{s}_2 \pmod q.
\]

5. Split $\mathbf{t}$ into high bits $\mathbf{t}_1$ and low bits $\mathbf{t}_0$. The public key is $(\rho, \mathbf{t}_1)$. The private key contains $\mathbf{s}_1$, $\mathbf{s}_2$, $\mathbf{t}_0$, the hash of the public key, and the seed. Splitting the bits lets the verifier reconstruct the right values from the signature without storing all of $\mathbf{t}$ in the public key.

## Signing with rejection sampling

The signing algorithm is the heart of ML-DSA. The following steps describe the construction at a conceptual level; the exact encodings and hash invocations are in FIPS 204.

1. Form the message representative $\mu$ by hashing the message together with the hash of the public key. Including the public key prevents a signature from being reused under a different key.

\[
\mu = H(\text{public key hash} \,\|\, m).
\]

2. Sample a random masking vector $\mathbf{y}$ with each coefficient in $[-\gamma_1, \gamma_1]$. In deterministic mode this randomness is derived from the secret seed and the message; in randomized mode fresh randomness is used.

3. Compute the commitment

\[
\mathbf{w} \equiv A\mathbf{y} \pmod q.
\]

4. Extract the high bits $\mathbf{w}_1$ of $\mathbf{w}$ by dividing coefficients by $2^d$ and rounding, where $d$ is a parameter from the standard.

5. Derive the challenge by hashing:

\[
c = H_1(\mu \,\|\, \mathbf{w}_1).
\]

The hash output is mapped to a polynomial whose coefficients are mostly zero and a few equal to $+1$ or $-1$. This is the Fiat-Shamir transform: the verifier's random challenge is replaced by a hash value that the signer cannot predict before committing to $\mathbf{w}_1$.

6. Compute the response

\[
\mathbf{z} \equiv \mathbf{y} + c\,\mathbf{s}_1 \pmod q.
\]

7. Rejection sampling. If any coefficient of $\mathbf{z}$ has magnitude greater than $\gamma_1 - \beta$, discard the attempt and start again with a fresh $\mathbf{y}$. Also reject if the hint vector described below would have more than $\omega$ nonzero entries. These checks ensure that accepted signatures reveal no statistical information about $\mathbf{s}_1$.

8. Compute a hint vector $\mathbf{h}$ that records where rounding $\mathbf{w}$ differed from rounding the value the verifier will reconstruct. This allows the verifier to recover $\mathbf{w}_1$ from $\mathbf{z}$ and $c$ even though the verifier cannot see $\mathbf{y}$.

9. Encode $(\mathbf{z}, c, \mathbf{h})$ as the signature.

### Why rejection sampling prevents leakage

The term $c\,\mathbf{s}_1$ in $\mathbf{z}$ depends on the secret, so publishing $\mathbf{z}$ directly would reveal information over many signatures. The rejection rule fixes this. For each coefficient, the accepted values of $z$ lie in a fixed interval $[-\gamma_1+\beta, \gamma_1-\beta]$. Because $\mathbf{y}$ is uniform over a shifted interval, the accepted $\mathbf{z}$ values are uniform over the same fixed interval regardless of the secret coefficient.

A toy illustration: let $\gamma_1 = 5$ and $\beta = 2$, so responses with $|z| > 3$ are rejected. Suppose one coefficient of $\mathbf{s}_1$ is $1$ and the challenge coefficient is $c = 1$. Then $z = y + 1$, and acceptance requires $|y + 1| \le 3$, meaning $y \in [-4, 2]$. If instead the secret coefficient were $2$, acceptance would require $y \in [-5, 1]$. In both cases the accepted $z$ values are exactly $\{-3, -2, -1, 0, 1, 2, 3\}$, uniformly distributed. The secret changes which $y$ values are accepted, but not the distribution of published $z$.

The cost is that many candidates are discarded. Typical acceptance probabilities are on the order of one in four to one in eight, so signing takes several loop iterations. Verification performs no rejection and is much faster.

## Verification

The verifier checks the signature $(z, c, h)$ as follows.

1. Check that $c$ is in the correct format and that $\|z\|_{\infty} \le \gamma_1 - \beta$. This is the infinity norm, the largest absolute coefficient value. Reject if the bound fails.

2. Reconstruct a commitment from the signature:

\[
\mathbf{w}' \equiv A\mathbf{z} - c\,\mathbf{t}_1 \cdot 2^d \pmod q.
\]

3. Apply the hint vector to recover the rounded high bits:

\[
\mathbf{w}_1' = \mathsf{UseHint}(\mathbf{h}, \mathbf{w}').
\]

4. Recompute the challenge:

\[
c' = H_1(\mu \,\|\, \mathbf{w}_1').
\]

5. Accept if and only if $c' = c$ and the hint vector has at most $\omega$ nonzero entries.

The equality $c' = c$ succeeds for honest signatures because $A\mathbf{z} = A\mathbf{y} + cA\mathbf{s}_1$ and $\mathbf{t} = A\mathbf{s}_1 + \mathbf{s}_2$, so after subtracting the public high bits and applying the hints the verifier obtains the same $\mathbf{w}_1$ the signer hashed.

## Signature workflow

```mermaid
flowchart TD
    A["KeyGen derives A from seed and sets t as A times s1 plus s2"] --> B["Publish public key rho and t1"]
    B --> C["Hash message with public key hash to form mu"]
    C --> D["Sample masking vector y in range gamma1"]
    D --> E["Compute w as A times y and take high bits w1"]
    E --> F["Derive challenge c by hashing mu and w1"]
    F --> G["Compute response z as y plus c times s1"]
    G --> H{"Is z within bound or hints within omega"}
    H -->|"no"| D
    H -->|"yes"| I["Build hint vector h and output signature z c h"]
    I --> J["Verifier reconstructs w prime from A z minus c t1"]
    J --> K["Apply hints and recompute challenge c prime"]
    K --> L{"Does c prime equal c and z satisfy bound"}
    L -->|"yes"| M["Accept signature"]
    L -->|"no"| N["Reject signature"]
```

The loop in the diagram is the rejection sampling step. It repeats only on the signing side; verification is a single pass.

## Deterministic and randomized signing

FIPS 204 supports both deterministic and randomized signing modes. In deterministic mode the internal randomness is derived from the secret key seed and the message, so the same key and message always produce the same signature. This eliminates dependence on a live random source and makes nonce reuse impossible, which is the failure that destroys [[DSA]] and [[ECDSA]]. In randomized mode a fresh seed is used, which can make certain fault attacks harder because the attacker cannot predict the internal values.

Implementations must not mix modes inconsistently and must follow the standard's encodings exactly. NIST's post-quantum FAQ clarifies that seed-based key formats are acceptable for FIPS 204 modules and that the internal key generation function may be used to expand a seed into a signing key.

## Security analysis

ML-DSA is designed to be existentially unforgeable under chosen message attack in the random oracle model, assuming Module-LWE and Module-SIS are hard.

Practical concerns:

- Rejection sampling leaks if implemented incorrectly. The bounds and the hint count must be enforced exactly, and both must be constant time where secret data is involved.
- Fault attacks can target the rejection check or the challenge comparison. If an attacker can force a signature to be emitted from a rejected candidate, the secret may be recoverable. Countermeasures include repeating checks and verifying the signature before output.
- Randomness must be cryptographically secure in randomized mode, as described in [[Secure-Random-Number-Generation]].
- Hash inputs must follow the standard's domain separation. ML-DSA includes the public key hash in $\mu$, which prevents cross-key signature reuse.
- Key and signature sizes are larger than classical signatures, so certificates and protocol messages grow. This matters in constrained environments and in TLS handshake fragmentation.
- Shor's algorithm does not break lattice problems, so ML-DSA is designed to remain secure against quantum adversaries. See [[Quantum-Computing-and-Cryptography]].

## ML-DSA compared with alternatives

| Property | ML-DSA | SLH-DSA | EdDSA | Falcon |
|---|---|---|---|---|
| Assumption | Module lattices | Hash functions only | Elliptic-curve DLP | NTRU lattices |
| Signature size | 2.4 to 4.6 kB | Large, several to tens of kB | 64 bytes | Smaller than ML-DSA |
| Verification speed | Fast | Slower | Very fast | Very fast |
| Standard status | NIST FIPS 204 | NIST FIPS 205 | RFC 8032 | Selected by NIST, no final FIPS |
| Stateful | No | No | No | No |

For most general-purpose uses ML-DSA is the first choice because of its balanced size and speed. [[SLH-DSA]] is preferred when a conservative assumption based only on hash functions is worth the larger signatures, for example for long-lived trust anchors and firmware signing.

## Relationship to other notes

The lattice background is in [[Lattice-Based-Cryptography]] and the KEM counterpart is [[ML-KEM]]. Signature fundamentals are in [[Digital-Signature-Fundamentals]], and the older schemes it replaces are in [[DSA]], [[ECDSA]], [[EdDSA]], and [[RSA-PSS]]. Hash function requirements connect to [[SHA-3]] and [[Cryptographic-Hash-Functions]]. The migration context is [[Post-Quantum-Cryptography]] and [[Hybrid-Post-Quantum-Key-Exchange]].

## Key and signature encodings

The public key consists of the matrix seed $\rho$ and the compressed high bits of $\mathbf{t}$, packed into fixed-width byte strings. The private key additionally holds the low bits and both secret vectors, plus the hash of the public key and the generation seed. As with [[ML-KEM]], seed-based key formats are acceptable under the NIST FAQ when the internal expansion produces identical results.

A signature packs three objects: the response vector $\mathbf{z}$, the hint vector $\mathbf{h}$, and the challenge $c$. The hint vector is stored as a bit pattern marking where rounding differs from the verifier's reconstruction. The challenge is stored in a compact encoded form rather than as a full polynomial, because only a few coefficients are nonzero. Decoding must reject malformed challenges and hints; a verifier that accepts non-canonical encodings opens the door to signature malleability.

The message representative $\mu$ includes the hash of the public key. This is a deliberate domain separation measure: the same message signed under two different public keys produces different values of $\mu$, so a signature cannot be transplanted to another key. Applications can add their own context string on top of this when a protocol needs further separation between uses.

## Implementation pitfalls beyond rejection sampling

- The rejection loop must not leak how many attempts were needed or which value failed the bound. Secret-dependent branches are a classic source of timing and cache leakage, discussed in [[Timing-Attacks]] and [[Cache-Attacks]].
- The hint count check and the final challenge comparison must both be performed even when an earlier check would already reject, to avoid branching on secret-derived values.
- Fault attacks can target the comparison $c' = c$ or the norm bound. A common defense is to verify freshly generated signatures before releasing them and to detect inconsistent internal state.
- Randomness in randomized mode must come from a cryptographically secure source, as in [[Secure-Random-Number-Generation]].
- Hash inputs and output reductions must follow the standard exactly. Using SHA-256 where SHAKE is specified, or truncating differently, breaks interoperability and the security analysis.

## References

- [Module-Lattice-Based Digital Signature Standard](https://doi.org/10.6028/NIST.FIPS.204) — NIST, FIPS 204, 13 August 2024. Accessed 2026-11-24.
- [CRYSTALS-Dilithium: A Lattice-Based Digital Signature Scheme](https://doi.org/10.1007/s10623-017-0467-9) — Léo Ducas and others, Designs, Codes and Cryptography, 2018. Accessed 2026-11-24.
- [Fiat-Shamir with Aborts: Applications to Lattice and Isogeny-Based Signatures](https://doi.org/10.1007/978-3-642-10366-7_35) — Vadim Lyubashevsky, ASIACRYPT 2009. Accessed 2026-11-24.
- [Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://doi.org/10.6028/NIST.FIPS.203) — NIST, FIPS 203, 13 August 2024. Accessed 2026-11-24.
- [Stateless Hash-Based Digital Signature Standard](https://doi.org/10.6028/NIST.FIPS.205) — NIST, FIPS 205, 13 August 2024. Accessed 2026-11-24.
- [Post-Quantum Cryptography FAQs](https://csrc.nist.gov/Projects/post-quantum-cryptography/faqs) — NIST, current. Accessed 2026-11-24.
