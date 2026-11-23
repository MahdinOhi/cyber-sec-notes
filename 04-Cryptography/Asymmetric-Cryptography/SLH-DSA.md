---
title: SLH-DSA
aliases:
  - Stateless Hash-Based Digital Signature Standard
  - FIPS 205
  - SPHINCS+
tags:
  - cryptography
  - post-quantum
  - hash-based
  - digital-signatures
  - standards
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# SLH-DSA

> [!info]+ Key idea
>
> SLH-DSA is the NIST stateless hash-based signature standard defined in FIPS 205 and finalized on 13 August 2024. It derives from SPHINCS+, relies only on hash-function security, and avoids the state management problem of older hash-based signatures at the cost of large signatures and slower signing.

## Introduction

SLH-DSA, the Stateless Hash-Based Digital Signature Standard, is NIST FIPS 205, finalized on 13 August 2024. It is derived from SPHINCS+, which NIST selected for standardization in 2022 as a conservative alternative to the lattice-based [[ML-DSA]]. The defining property of SLH-DSA is its assumption: its security rests on the properties of a cryptographic hash function, not on lattices, codes, or elliptic curves.

Why does that matter? If a breakthrough breaks the module-lattice assumptions behind [[ML-KEM]] and [[ML-DSA]], hash-based signatures would be unaffected. Cryptographic hashes have also been studied for decades, and their security requirements are comparatively well understood. The trade-off is that signatures are much larger and signing is much slower than lattice alternatives. The general signature framework is in [[Digital-Signature-Fundamentals]], and the hash primitives are in [[SHA-2]], [[SHA-3]], and [[Cryptographic-Hash-Functions]].

> [!important]+ Standards accuracy
>
> SLH-DSA is a finalized NIST standard, FIPS 205, published 13 August 2024. The draft was FIPS 205 ipd and is not current. Stateful hash-based schemes such as XMSS and LMS are separate standardized systems with different operational requirements; they are not SLH-DSA.

## Hash-based signatures in brief

Hash-based signatures are built from one-time signature schemes. A one-time signature can safely sign exactly one message with a given key. The core idea goes back to Lamport signatures: the private key is a set of random values, the public key is their hashes, and signing reveals one value from each pair depending on the message bit. Verification hashes the revealed values and compares with the public key. A one-time signature is conceptually simple and depends only on hash security, but its key and signature are large.

Merkle introduced a way to combine many one-time public keys into one small public key using a hash tree. The root of the tree is the public key, and each signature includes a one-time signature plus an authentication path of sibling hashes leading from a leaf to the root. This turns a one-time scheme into a many-time scheme, but the signer must remember which leaf was used, which introduces state. Losing that state and reusing a leaf destroys security.

SLH-DSA eliminates state by deriving all per-signature values pseudorandomly from the secret key and the message. The same leaf will never be reused except with negligible probability, because a different message produces different derived values.

## Parameter sets

FIPS 205 specifies twelve parameter sets. They are named by hash family, security level, and speed variant:

- SLH-DSA-SHA2-128s, SLH-DSA-SHA2-128f
- SLH-DSA-SHA2-192s, SLH-DSA-SHA2-192f
- SLH-DSA-SHA2-256s, SLH-DSA-SHA2-256f
- SLH-DSA-SHAKE-128s, SLH-DSA-SHAKE-128f
- SLH-DSA-SHAKE-192s, SLH-DSA-SHAKE-192f
- SLH-DSA-SHAKE-256s, SLH-DSA-SHAKE-256f

The suffix has a specific meaning: s denotes small signature size with slower signing, and f denotes fast signing with a larger signature. Verification is relatively fast in both cases. The numbers 128, 192, and 256 refer to the target security strength in bits, and the hash family selects SHA-2 or SHAKE as the internal function. Do not mix values between parameter sets or invent intermediate sizes; the standard fixes all constants.

## The three layers of SLH-DSA

Understanding SLH-DSA is easiest in three layers.

### Layer 1: WOTS+ one-time signatures

WOTS+ is an improved Winternitz one-time signature scheme. The Winternitz parameter $w$ controls a trade-off between signature size and the number of hash operations.

Define a hash chain of length $w-1$:

\[
h^{0}(x) = x, \qquad h^{i}(x) = H\big(h^{i-1}(x)\big) \quad \text{for } i = 1, \dots, w-1.
\]

The variables are $x$, the chain start value; $H$, the hash function; $i$, the chain index; and $w$, the number of possible values per digit.

To create a one-time public key, the signer generates several secret chain starting values and hashes each one $w-1$ times to produce public values. To sign, the message is split into base-$w$ digits, and for digit value $a_i$ the signer reveals $h^{a_i}(x_i)$. The verifier hashes the revealed value forward $w-1-a_i$ times and compares with the public value.

A toy illustration: take $w = 4$, so chains have length 3 and digits take values 0 to 3. Suppose one message digit is 2 and the corresponding secret start is $x$. The signer reveals $h^{2}(x)$. The verifier computes $H(h^{2}(x)) = h^{3}(x)$ and checks it against the public value. An attacker who sees $h^{2}(x)$ can compute later chain values but cannot compute $h(x)$ or $x$, because hashes cannot be inverted.

A checksum is appended to the message digits so an attacker cannot forge a different message by increasing some digits and ignoring others. The crucial limitation remains: revealing chain values for two different messages can expose earlier chain positions, so a WOTS+ key must be used once.

### Layer 2: Merkle trees and FORS

A Merkle tree combines many one-time public keys into one root. Each leaf holds a hash of a WOTS+ public key. Each internal node is the hash of its two children, and the root is the public key of the tree. To authenticate a leaf, a signature includes the WOTS+ signature and an authentication path consisting of the sibling hashes from that leaf to the root. The verifier recomputes the path and checks that the final value equals the root. This structure is the same idea used in certificate transparency systems and in distributed ledgers where planned in other parts of the vault.

SLH-DSA uses a few-time signature scheme called FORS, the Forest of Random Subsets, at the bottom layer. FORS uses several small Merkle trees. A message hash is split into index values, one per tree, and the signature reveals the leaf secrets at those indices. The verifier hashes each revealed leaf to its root and combines the roots into the FORS public key. Because the indices depend on the message, two different messages usually reveal different leaves, so FORS can safely be used a small number of times.

### Layer 3: The hypertree

A single Merkle tree of practical height can authenticate only a limited number of one-time keys. SLH-DSA builds a hypertree with several layers. Each upper-layer tree signs the root of the tree below it using WOTS+, and the bottom layer uses FORS to sign the actual message. The top-level root is the overall public key.

The hypertree gives an enormous number of possible signatures from one key while keeping individual trees small enough to manage. The reported number of allowed signatures is extremely large, so in practice the key can be treated as reusable without tracking usage.

## Signature workflow

```mermaid
flowchart TD
    A["Secret key contains SK.seed SK.prf and public key seed"] --> B["Derive per-signature randomness from PRF of SK.prf and message"]
    B --> C["Choose an unused FORS tree index from the derived value"]
    C --> D["Sign message hash with FORS using pseudorandom leaves"]
    D --> E["Authenticate the FORS root with a WOTS+ signature"]
    E --> F["Authenticate each WOTS+ root through Merkle layers"]
    F --> G["Combine signatures and authentication paths into sigma"]
    G --> H["Send message and sigma with public key"]
    H --> I["Verifier hashes message into FORS indices and checks FORS"]
    I --> J["Verify WOTS+ chains and Merkle paths up to the root"]
    J --> K{"Does the path match the public root"}
    K -->|"yes"| L["Accept signature"]
    K -->|"no"| M["Reject signature"]
```

The diagram emphasizes the chain of trust inside a single signature: message to FORS, FORS root to WOTS+, WOTS+ root through Merkle trees to the public root. There is no secret-dependent state to update, which is what makes the scheme stateless.

## Statelessness and seed derivation

Stateful hash-based signatures keep a counter of used leaves. If the counter is lost, for example after a backup restore, the same leaf may be reused and the secret exposed. This is a serious operational burden.

SLH-DSA avoids state by generating all nondeterministic material from a pseudorandom function keyed by part of the secret key and evaluated on the message and index. Two different messages almost certainly produce different FORS indices and different WOTS+ secrets. The scheme is therefore deterministic in the sense that the same key and message yield the same signature, but it never requires the signer to remember what was signed before.

This design choice is why SLH-DSA is suitable for general-purpose use, including certificates and code signing, where a strict state counter would be impractical. Stateful schemes remain useful in specialized applications such as firmware signing, where the signer can guarantee careful counter management and wants smaller signatures.

## Security analysis

### Security assumption

SLH-DSA security reduces to properties of the hash function: preimage resistance, second-preimage resistance, and collision resistance. No algebraic structure such as a lattice or a group is involved. A break of SHA-2 or SHAKE would affect the corresponding parameter sets, but a break of lattices would not affect SLH-DSA at all.

### Quantum considerations

Grover's algorithm gives a quadratic speedup for brute-force search, so an $n$-bit preimage problem costs about $2^{n/2}$ quantum operations instead of $2^{n}$. Hash-based signatures therefore use hash outputs roughly twice as long as a classical security target would suggest. NIST's security categories account for this, and the parameter sets labeled 128, 192, and 256 are defined relative to AES-128, AES-192, and AES-256 as described in [[Post-Quantum-Cryptography]]. The NIST PQC FAQ also notes that realistic depth and parallelism limits make generic quantum collision attacks much less practical than raw asymptotic estimates.

### Practical limitations

- Signature size ranges from several kilobytes to tens of kilobytes depending on the parameter set, far larger than ML-DSA or EdDSA.
- Signing is slow because it involves many hash chain evaluations, especially for the s variants. Verification is much faster.
- Implementations must use the exact hash functions and encoding rules of the chosen parameter set. Domain separation between different hash uses is essential.
- The pseudorandom seed derivation must use a proper pseudorandom function and a secret key with sufficient entropy. See [[Secure-Random-Number-Generation]] and [[Keyed-Hashing]].
- Fault attacks that skip a Merkle path check can reveal internal values. Implementations should verify signatures they produce before release.

## SLH-DSA compared with ML-DSA

| Property | SLH-DSA | ML-DSA |
|---|---|---|
| Assumption | Hash functions only | Module lattices |
| Signature size | Several to tens of kB | 2.4 to 4.6 kB |
| Signing speed | Slower | Faster |
| Verification speed | Moderate | Fast |
| State | Stateless | Stateless |
| Standard | FIPS 205 | FIPS 204 |
| Best use case | Conservative long-lived signatures | General-purpose signatures |

A robust migration strategy can deploy both: ML-DSA for everyday performance and SLH-DSA for high-value roots of trust where diversity of assumptions is worth the cost.

## Relationship to other notes

The hash primitives are covered in [[Cryptographic-Hash-Functions]], [[SHA-2]], [[SHA-3]], and [[Hash-Based-Authentication]]. The general signature framework is in [[Digital-Signature-Fundamentals]]. The lattice-based alternative is [[ML-DSA]], the KEM counterpart is [[ML-KEM]], and the threat model is [[Post-Quantum-Cryptography]] and [[Quantum-Computing-and-Cryptography]]. Merkle trees also appear in [[Public-Key-Infrastructure]] contexts.

## The WOTS+ checksum in more detail

Splitting a message into base-$w$ digits and revealing chain values is not enough by itself. An attacker who sees the revealed values could increase some digits, because higher chain positions are computable from lower ones by additional hashing. For example, revealing $h^{2}(x)$ also lets anyone compute $h^{3}(x)$, so a digit 2 can be changed into digit 3.

WOTS+ prevents this by appending a checksum to the message digits. The checksum is the sum of $w - 1 - a_i$ over the message digits, encoded in base $w$ as extra digits. Increasing a message digit reduces the checksum, and reducing a checksum digit would require inverting a hash, which is infeasible. The total number of chain starts is the sum of the message-digit count and the checksum-digit count, and every chain is used for exactly one signature.

The parameter $w$ controls a trade-off. A small $w$ such as 4 gives more digits and more chains, producing larger signatures but fewer hash operations per chain. A large $w$ gives fewer chains and shorter signatures but requires many more hash evaluations in each chain. FIPS 205 chooses values per parameter set to balance signing time and signature size, which is why the s and f variants differ.

## Stateful and stateless hash-based signatures

The older stateful schemes XMSS and LMS build a Merkle tree over one-time keys and require the signer to track which leaf was used. They offer smaller signatures and faster signing than SLH-DSA, but the state requirement is operationally demanding. A restored backup or a duplicated signer can reuse a leaf, which exposes the underlying one-time secret. NIST has stated that stateful hash-based signatures do not fit the signature API used in the post-quantum process and will be standardized separately for limited uses such as code signing, where state can be managed reliably.

SLH-DSA is stateless because all signing material is derived from the secret key and the message. The trade-off is that each signature carries a long hypertree authentication path and FORS data, making signatures much larger. For general-purpose protocols such as TLS and certificates, where signers cannot be trusted to maintain delicate counters, statelessness is worth the size cost.

## Security reduction shape

The security argument for SLH-DSA is a sequence of reductions. Forging a signature implies either finding a collision in the hash function used for tree nodes, finding a preimage of a one-time public value, or breaking the pseudorandom function used for seed derivation. Each of these is a standard hash-related problem. Because no group or lattice structure is involved, there is no algebraic shortcut analogous to Shor's algorithm. The practical security therefore tracks the chosen hash output length, with Grover's quadratic speedup accounted for by the security categories described in [[Post-Quantum-Cryptography]].

## Verification cost and hash usage

Verification is much cheaper than signing because the verifier does not traverse the hash chains; it only hashes the revealed chain values a small number of times to confirm the endpoints, then checks the Merkle authentication paths. Even so, a SLH-DSA signature contains many hashes and path elements, so verification is slower than for ML-DSA or EdDSA. Applications that verify large numbers of signatures should benchmark the specific parameter set on their hardware.

The internal hash calls are domain separated: distinct prefix bytes identify chain hashing, tree hashing, pseudorandom generation, and message compression. Reusing a hash output across these roles would create cross-protocol attacks, so implementations must not simplify the standard's prefixes. Both SHA-2 and SHAKE variants are defined because implementers may already have optimized one family or need a particular hardware acceleration path. The security argument is identical for both, provided the underlying hash has the required resistance properties.

## References

- [Stateless Hash-Based Digital Signature Standard](https://doi.org/10.6028/NIST.FIPS.205) — NIST, FIPS 205, 13 August 2024. Accessed 2026-11-24.
- [SPHINCS+: Submission to the NIST Post-Quantum Cryptography Standardization Project](https://sphincs.org/data/sphincs+-r3.1-specification.pdf) — Daniel J. Bernstein and others, SPHINCS+ specification, 2019. Accessed 2026-11-24.
- [SPHINCS: Practical Stateless Hash-Based Signatures](https://doi.org/10.1007/978-3-662-46800-5_19) — Johannes Buchmann, Erik Dahmen, and Andreas Hülsing, EUROCRYPT 2015. Accessed 2026-11-24.
- [Secure Hash Standard](https://doi.org/10.6028/NIST.FIPS.180-4) — NIST, FIPS 180-4, 2015. Accessed 2026-11-24.
- [SHA-3 Standard: Permutation-Based Hash and Extendable-Output Functions](https://doi.org/10.6028/NIST.FIPS.202) — NIST, FIPS 202, 2015. Accessed 2026-11-24.
- [Module-Lattice-Based Digital Signature Standard](https://doi.org/10.6028/NIST.FIPS.204) — NIST, FIPS 204, 13 August 2024. Accessed 2026-11-24.
- [Post-Quantum Cryptography FAQs](https://csrc.nist.gov/Projects/post-quantum-cryptography/faqs) — NIST, current. Accessed 2026-11-24.
