---
title: ML-KEM
aliases:
  - Module-Lattice-Based Key-Encapsulation Mechanism Standard
  - FIPS 203
  - Kyber
tags:
  - cryptography
  - post-quantum
  - lattice
  - key-encapsulation
  - standards
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# ML-KEM

> [!info]+ Key idea
>
> ML-KEM is the NIST post-quantum key encapsulation mechanism standardized in FIPS 203 on 13 August 2024. It derives from CRYSTALS-Kyber, bases its security on Module Learning with Errors, and lets two parties establish a shared secret over a public channel using compact lattice keys and ciphertexts.

## Introduction

ML-KEM, the Module-Lattice-Based Key-Encapsulation Mechanism Standard, is defined in NIST FIPS 203, finalized on 13 August 2024. The algorithm is derived from CRYSTALS-Kyber, which NIST selected in 2022 as its primary post-quantum encryption and key-establishment scheme. The standard specifies three parameter sets: ML-KEM-512, ML-KEM-768, and ML-KEM-1024, in order of increasing security strength and decreasing performance.

A key encapsulation mechanism, or KEM, is not the same as public-key encryption and not the same as Diffie-Hellman key exchange. It is a three-algorithm primitive that lets one party generate a key pair, a second party encapsulate a fresh random shared secret under the public key, and the first party recover that same secret with the private key. The shared secret is then used with symmetric cryptography. This design is covered in [[Key-Encapsulation]] and was a deliberate choice by NIST, explained in the agency's post-quantum FAQ, because a secure KEM is easier to define and standardize than a full Diffie-Hellman replacement.

ML-KEM is central to post-quantum deployment because protocols such as [[TLS]] need to agree on symmetric keys. In practice, early deployments use [[Hybrid-Post-Quantum-Key-Exchange]], combining ML-KEM with X25519 or ECDH, as specified by RFC 9954. See [[Post-Quantum-Cryptography]] and [[Lattice-Based-Cryptography]] for the wider context.

> [!important]+ Standards accuracy
>
> ML-KEM is a finalized NIST standard, FIPS 203, published 13 August 2024. The draft version was designated FIPS 203 ipd and is no longer the current document. NIST has noted minor errata that will be corrected in a future revision; these do not change the algorithm's status.

## The KEM interface

A KEM consists of three algorithms.

1. Key generation:

\[
(ek, dk) \leftarrow \mathsf{ML\text{-}KEM.KeyGen}()
\]

where $ek$ is the encapsulation public key and $dk$ is the decapsulation private key.

2. Encapsulation:

\[
(c, K) \leftarrow \mathsf{ML\text{-}KEM.Encaps}(ek)
\]

where $c$ is a ciphertext and $K$ is a shared secret. The sender sends $c$ to the holder of $dk$ and keeps $K$.

3. Decapsulation:

\[
K' \leftarrow \mathsf{ML\text{-}KEM.Decaps}(dk, c)
\]

Correctness requires $K' = K$ for honestly generated values.

The security goal is indistinguishability under adaptive chosen ciphertext attack, abbreviated IND-CCA2. An attacker who can ask for the decapsulation of chosen ciphertexts must still be unable to distinguish the real shared secret from a random string. Achieving this goal requires more than plain Module-LWE; ML-KEM applies a Fujisaki-Okamoto style transform so that a modified ciphertext fails a re-encryption check.

## Mathematical setting

### Polynomial rings

ML-KEM works in the ring

\[
R_q = \mathbb{Z}_q[x]/(x^{256} + 1),
\]

where $q = 3329$ and $\mathbb{Z}_q$ is the integers modulo $q$. An element of $R_q$ is a polynomial with 256 coefficients, each reduced modulo 3329. Because $x^{256} \equiv -1$, polynomial multiplication wraps around with a sign change, which makes products efficient and keeps degrees bounded.

The number 3329 is a prime of the form $256 \cdot 13 + 1$. This structure allows the Number Theoretic Transform, a fast convolution algorithm, to multiply polynomials in roughly $256 \log_2 256$ operations instead of the $256^2$ operations needed for schoolbook multiplication. This is the main reason the scheme is fast in software.

### Modules and the parameter k

Instead of single ring elements, ML-KEM uses vectors of $k$ ring elements, living in the module $R_q^k$. A module is a generalization of a vector space where the scalars come from a ring. Here the secret is a vector $\mathbf{s} \in R_q^k$, the public matrix $A$ has dimensions $k \times k$ over $R_q$, and the relation has the Module-LWE form

\[
\mathbf{t} \equiv A\mathbf{s} + \mathbf{e} \pmod q,
\]

where $\mathbf{e}$ is a vector of small-error polynomials.

### Parameter sets

The standard defines three parameter sets. The values below are those specified by FIPS 203.

| Parameter set | Module rank $k$ | Encapsulation key size | Ciphertext size | Approximate NIST level |
|---|---|---|---|---|
| ML-KEM-512 | 2 | 800 bytes | 768 bytes | 1 |
| ML-KEM-768 | 3 | 1184 bytes | 1088 bytes | 3 |
| ML-KEM-1024 | 4 | 1568 bytes | 1568 bytes | 5 |

All three use $n = 256$ and $q = 3329$, and all produce a 32-byte shared secret. The shared secret length is fixed, which matters for the hybrid construction in RFC 9954 and is discussed in [[Hybrid-Post-Quantum-Key-Exchange]]. Public keys and ciphertexts are far larger than the 32-byte values used by X25519, but all three sets fit within the 16-bit field limits of the TLS 1.3 KeyShareEntry structure.

NIST security levels are defined in [[Post-Quantum-Cryptography]]. ML-KEM-768 is the most commonly deployed set in hybrid TLS deployments because it targets level 3 with reasonable performance.

## Core operations

### Compression and decompression

ML-KEM reduces bandwidth by rounding coefficients to fewer bits before encoding them. Compression is a lossy but deliberately controlled operation. For a coefficient $x \in \mathbb{Z}_q$ and a parameter $d$, define

\[
\mathsf{Compress}_q(x, d) = \left( \left\lfloor \frac{2^{d}}{q}\,x + \frac{1}{2} \right\rfloor \bmod 2^{d} \right),
\]

which maps $x$ to a value in $\{0, \dots, 2^{d}-1\}$. Decompression maps back:

\[
\mathsf{Decompress}_q(y, d) = \left\lfloor \frac{q}{2^{d}}\,y + \frac{1}{2} \right\rfloor.
\]

The variables are $q = 3329$, $x$ the original coefficient, $y$ the compressed coefficient, and $d$ the number of bits kept. The rounding introduces an error of at most $q/2^{d+1}$ in each coefficient. Parameters are chosen so that this extra error remains small enough for correct decoding.

A small educational example uses $q = 17$ and $d = 2$, so $2^d = 4$ and $q/2^d = 4.25$. Take $x = 14$. Then

\[
\mathsf{Compress}_{17}(14, 2) = \left\lfloor \frac{4}{17} \cdot 14 + 0.5 \right\rfloor \bmod 4 = \lfloor 3.29 + 0.5 \rfloor \bmod 4 = 3 \bmod 4 = 3.
\]

Decompressing gives

\[
\mathsf{Decompress}_{17}(3, 2) = \lfloor 4.25 \cdot 3 + 0.5 \rfloor = \lfloor 13.25 \rfloor = 13.
\]

The original 14 became 13, an error of 1, which is within the bound $17/2^{3} = 2.125$. This toy modulus is insecure; it only shows how rounding works.

### Noise sampling

Small errors are sampled from a centered binomial distribution using SHAKE256 output. The parameter $\eta$ controls the width of the distribution: coefficients lie roughly in $[-\eta, \eta]$. FIPS 203 uses $\eta_1$ for the secret and one error vector and $\eta_2$ for the second error vector, with values chosen per parameter set. Sampling deterministically from a seed means a key can be stored as a short seed and expanded when needed; the NIST PQC FAQ confirms that seed-based key formats are acceptable for FIPS 203 modules.

### Key generation

Internally, key generation proceeds as follows.

1. Generate a 32-byte seed $\rho$ for the matrix and a 32-byte seed $\sigma$ for the noise, plus a 32-byte rejection seed $z$.
2. Expand $\rho$ with SHAKE128 to produce the matrix $A \in R_q^{k \times k}$. Because $A$ is derived deterministically from a short seed, it does not need to be stored in the public key.
3. Sample the secret vector $\mathbf{s}$ and error vector $\mathbf{e}$ from the centered binomial distribution defined by $\eta_1$.
4. Compute

\[
\mathbf{t} \equiv A\mathbf{s} + \mathbf{e} \pmod q.
\]

5. The encapsulation key is essentially the pair $(\rho, \mathsf{compress}(\mathbf{t}))$, with $\mathbf{t}$ stored using 12 bits per coefficient. The decapsulation key contains the encapsulation key, the secret $\mathbf{s}$, the error $\mathbf{e}$, the hash $H(ek)$, and the rejection seed $z$.

The public key is therefore compact: 32 bytes for $\rho$ plus $12kn/8$ bytes for the compressed $\mathbf{t}$. For $k = 2$ this gives $32 + 768 = 800$ bytes, matching the table.

### Encapsulation

Encapsulation takes a fresh random 32-byte message $m$ and the public key. Conceptually:

1. Compute $H(ek)$, the hash of the encapsulation key, and derive a value $\bar{K}$ from $m$ and $H(ek)$ using the standard's key derivation function.
2. Derive the randomness vector $\mathbf{r}$ and two small error vectors $\mathbf{e}_1$ and $\mathbf{e}_2$ from $\bar{K}$.
3. Compute the two ciphertext components:

\[
\mathbf{u} \equiv A^{\mathsf{T}}\mathbf{r} + \mathbf{e}_1 \pmod q,
\]

\[
v \equiv \mathbf{t}^{\mathsf{T}}\mathbf{r} + e_2 + \mathsf{Decompress}(\mathsf{Decode}(m)) \pmod q.
\]

Here $\mathsf{Decode}(m)$ maps the 32 message bytes into a polynomial with 256 coefficients, one bit per coefficient, and $\mathsf{Decompress}$ lifts those bits to values near $0$ or $q/2$.

4. Compress $\mathbf{u}$ and $v$ to their stored bit lengths and concatenate them into the ciphertext $c$.
5. Compute the final shared secret $K$ by hashing $\bar{K}$ together with the hash of the ciphertext $c$.

The exact KDF and hash instantiations are specified in FIPS 203 and use the SHA-3 family. Implementations must follow the standard exactly; substituting a different hash breaks interoperability and the security proof.

### Decapsulation

Decapsulation reverses the process:

1. Decompress $\mathbf{u}$ and $v$ from the ciphertext.
2. Compute $v - \mathbf{s}^{\mathsf{T}}\mathbf{u}$ and decode it back to 32 bytes, producing a candidate message $m'$.
3. Re-run encapsulation using $m'$ and the stored $H(ek)$, producing a recomputed ciphertext $c'$ and a candidate shared secret $\bar{K}'$.
4. Compare $c'$ with the received $c$. If they match, return the shared secret derived from $\bar{K}'$. If they differ, return an implicit rejection value derived from the stored seed $z$ and the ciphertext.

This re-encryption check is the Fujisaki-Okamoto transform. It is what turns a passively secure encryption scheme into an IND-CCA2-secure KEM. Crucially, on failure the algorithm returns pseudorandom material derived from a secret seed rather than an error message, so an attacker cannot mount a decryption-failure oracle attack. The comparison must be constant time.

## KEM workflow

```mermaid
flowchart TD
    A["Receiver runs KeyGen with seeds rho sigma z"] --> B["Derive matrix A from rho"]
    B --> C["Sample secret s and error e"]
    C --> D["Compute t as A times s plus e modulo q"]
    D --> E["Publish encapsulation key ek containing rho and t"]
    E --> F["Sender samples random message m"]
    F --> G["Derive Kbar and randomness r from m and H(ek)"]
    G --> H["Compute u as A transpose times r plus e1"]
    H --> I["Compute v as t transpose times r plus e2 plus encoded m"]
    I --> J["Compress u and v into ciphertext c"]
    J --> K["Derive shared secret K from Kbar and H(c)"]
    K --> L["Receiver decompresses c and recovers candidate m"]
    L --> M["Re-encrypt and compare with received c"]
    M --> N{"Do the ciphertexts match"}
    N -->|"yes"| O["Return shared secret K"]
    N -->|"no"| P["Return implicit rejection value from seed z"]
```

The diagram shows why decapsulation is more expensive than encapsulation. The receiver must redo the entire encapsulation computation and compare the result. This cost is the price of chosen-ciphertext security.

## Security analysis

ML-KEM's confidentiality rests on the Module-LWE assumption: distinguishing $\mathbf{t} = A\mathbf{s} + \mathbf{e}$ from uniform is believed hard even for quantum computers. Forging a valid ciphertext that decapsulates without the secret would require solving a related lattice problem or finding a ciphertext that passes the re-encryption check.

Important implementation considerations:

- Decryption failures: because compression and noise can occasionally cause decoding errors, parameters are chosen so the failure probability is negligible. A nonzero failure rate must be handled by implicit rejection, never by revealing whether decoding failed.
- Constant-time comparison: the re-encryption check compares ciphertexts. A timing difference leaks information about the secret, so the comparison must be constant time.
- Fault resistance: an attacker who induces a fault in the comparison can potentially recover the key. Countermeasures include duplicating checks or verifying internal consistency.
- Key reuse: KEM public keys may be reused, but the random message $m$ in encapsulation must never repeat. RFC 9954 explicitly requires that implementations never reuse randomness when generating KEM ciphertexts.
- Randomness: seeds and message randomness must come from a cryptographically secure generator such as `secrets` in Python or a hardware random source.

## Deployment

ML-KEM is used as a KEM, not as a direct replacement for a Diffie-Hellman group. In TLS 1.3, the hybrid construction in RFC 9954 concatenates a classical ECDH share with an ML-KEM public key or ciphertext and concatenates the two shared secrets before feeding them to the TLS key schedule. Named groups such as X25519MLKEM768 are real IANA assignments; consult the IANA TLS parameters registry for the current list rather than assuming a fixed identifier.

Libraries and providers include the `cryptography` Python package, OpenSSL providers such as the Open Quantum Safe provider, and vendor TLS stacks. FIPS validation is handled through the CMVP program; check the current validation status of a specific module before claiming FIPS compliance.

## Relationship to other notes

The lattice mathematics is in [[Lattice-Based-Cryptography]], and the FO transform is discussed at a general level there. The signature counterpart is [[ML-DSA]] and the hash-based alternative is [[SLH-DSA]]. Hybrid deployment is covered in [[Hybrid-Post-Quantum-Key-Exchange]], and the quantum threat in [[Quantum-Computing-and-Cryptography]]. The general KEM concept is in [[Key-Encapsulation]], and [[TLS]] shows how shared secrets feed into a key schedule.

## Key formats and seed expansion

FIPS 203 defines both expanded keys and seed-based key formats. An expanded decapsulation key contains the encapsulation key, the secret vector, the low bits, the hash of the encapsulation key, and a 32-byte rejection seed. For ML-KEM-512 this totals 1632 bytes; larger sets are proportionally bigger. The encapsulation key itself is just 32 bytes of matrix seed plus the compressed public vector, which is why it is far smaller than the private key.

The NIST PQC FAQ confirms that a 64-byte seed $(d, z)$ is an acceptable alternative key format for FIPS 203 modules. The internal key generation function expands that seed into the full encapsulation and decapsulation keys when needed. This allows a key to be generated in one cryptographic module and imported into another as a compact seed, provided the combined implementation produces outputs identical to the original algorithm. Implementations must follow the standard's internal interfaces exactly; inventing a custom expansion breaks both interoperability and validation.

## ML-KEM compared with a Diffie-Hellman KEM

| Property | X25519 viewed as a KEM | ML-KEM-768 |
|---|---|---|
| Public key size | 32 bytes | 1184 bytes |
| Ciphertext or share size | 32 bytes | 1088 bytes |
| Shared secret size | 32 bytes | 32 bytes |
| Hard problem | Elliptic-curve discrete logarithm | Module-LWE |
| CCA2 security | Not formally satisfied, used with ephemeral keys | Yes, via re-encryption check |
| Quantum resistance | No | Yes |

RFC 9954 observes that Diffie-Hellman viewed as a KEM does not formally satisfy IND-CCA2, yet is safe for ephemeral key exchange in TLS 1.3. ML-KEM does satisfy IND-CCA2, which allows it to be treated as a general-purpose KEM with key reuse, subject to the standard's bounds. The two are combined in hybrid key exchange as described in [[Hybrid-Post-Quantum-Key-Exchange]].

## References

- [Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://doi.org/10.6028/NIST.FIPS.203) — NIST, FIPS 203, 13 August 2024. Accessed 2026-11-24.
- [CRYSTALS-Kyber: A CCA-Secure Module-Lattice-Based KEM](https://doi.org/10.1109/EuroSP.2018.00032) — Joppe Bos, Léo Ducas, Eike Kiltz, and others, IEEE European Symposium on Security and Privacy, 2018. Accessed 2026-11-24.
- [A Modular Analysis of the Fujisaki-Okamoto Transformation](https://doi.org/10.1007/978-3-319-70500-2_12) — Dennis Hofheinz, Kathrin Hövelmanns, and Eike Kiltz, TCC 2017. Accessed 2026-11-24.
- [Hybrid Key Exchange in TLS 1.3](https://www.rfc-editor.org/info/rfc9954) — IETF, RFC 9954, July 2026. Accessed 2026-11-24.
- [The Transport Layer Security Protocol Version 1.3](https://www.rfc-editor.org/info/rfc8446) — IETF, RFC 8446, 2018. Accessed 2026-11-24.
- [Post-Quantum Cryptography FAQs](https://csrc.nist.gov/Projects/post-quantum-cryptography/faqs) — NIST, current. Accessed 2026-11-24.
- [Transition to Post-Quantum Cryptography Standards](https://doi.org/10.6028/NIST.IR.8547) — NIST, NIST IR 8547, final, 27 October 2026. Accessed 2026-11-24.
