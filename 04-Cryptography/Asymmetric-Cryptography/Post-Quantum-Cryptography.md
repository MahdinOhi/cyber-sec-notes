---
title: Post-Quantum Cryptography
aliases:
  - PQC
  - Quantum-Resistant Cryptography
tags:
  - cryptography
  - post-quantum
  - standards
  - migration
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Post-Quantum Cryptography

> [!info]+ Key idea
>
> Post-quantum cryptography is classical cryptography designed to resist attackers equipped with large quantum computers. As of 2026 the finalized NIST standards are FIPS 203 for ML-KEM, FIPS 204 for ML-DSA, and FIPS 205 for SLH-DSA, all published on 13 August 2024.

## Introduction

Post-quantum cryptography, often abbreviated PQC, is the study and deployment of cryptographic algorithms that run on ordinary classical computers but remain secure against adversaries who have a sufficiently powerful quantum computer. The name is slightly misleading: the algorithms are not quantum algorithms, and they do not require quantum hardware. They are conventional software and hardware implementations whose mathematical foundations are believed to be hard even for quantum machines.

The need for PQC comes from two specific quantum algorithms. Shor's algorithm, published in 1994, solves integer factorization and the discrete logarithm problem in polynomial time on a sufficiently large quantum computer. That means it breaks [[Introduction-to-RSA|RSA]], [[Diffie-Hellman-Key-Exchange|Diffie-Hellman]], [[Elliptic-Curve-Diffie-Hellman]], [[DSA]], and [[ECDSA]] in principle. Grover's algorithm, published in 1996, gives a quadratic speedup for unstructured search, which weakens symmetric encryption and hashes but does not break them outright. The mechanics are explained in [[Quantum-Computing-and-Cryptography]] and, from the attack perspective, in [[Shor-Algorithm]] and [[Grover-Algorithm]].

> [!important]+ Post-quantum is not quantum cryptography
>
> Post-quantum cryptography is not the same as quantum cryptography or quantum key distribution (QKD). PQC uses ordinary computers and ordinary networks, replacing the mathematical problem underneath a public-key algorithm. QKD uses quantum mechanical properties such as the no-cloning theorem and measurement disturbance to distribute keys over a dedicated quantum channel, usually with special hardware and distance limits. PQC is a software and standards migration; QKD is a physics-based communications technology. Most practical migration programs focus on PQC.

## What quantum computers change

The security of a cryptographic scheme depends on the best known algorithm for breaking it. A quantum computer changes that landscape in an uneven way.

### Shor's algorithm and public-key cryptography

Shor's algorithm finds the prime factors of an integer and discrete logarithms in groups such as $\mathbb{Z}_p^{*}$ and elliptic curve groups in time polynomial in the bit length of the input. In practical terms, a sufficiently large, error-corrected quantum computer would recover RSA private keys and Diffie-Hellman or elliptic-curve private keys. There is no known way to patch RSA or ECC by simply increasing key sizes by a modest factor, because the running time grows polynomially rather than exponentially.

The exact resource requirements are uncertain and depend on physical qubit quality, error correction overhead, and architectural choices. Published estimates vary widely, but all agree that current noisy quantum devices cannot run Shor's algorithm against real cryptographic key sizes. The threat is nonetheless taken seriously because of the harvest-now-decrypt-later attack described below.

### Grover's algorithm and symmetric cryptography

Grover's algorithm searches an unstructured space of size $N$ in about $\sqrt{N}$ steps instead of $N$. For a symmetric key of $n$ bits, brute force costs $2^{n}$ classically and about $2^{n/2}$ with Grover. The practical effect is that key lengths should be doubled to preserve the same security margin: AES-128 offers roughly 64 bits of generic quantum search resistance, while AES-256 offers roughly 128 bits. This is why post-quantum guidance continues to recommend AES-256 and SHA-384 or SHA-512 for long-lived data.

Quantum algorithms can also speed up hash collision search by roughly a cube root factor rather than a square root factor, so the security of an $n$-bit hash against collisions is reduced toward $2^{n/3}$ in the worst theoretical case. The NIST PQC FAQ notes that realistic parallel and depth constraints make such attacks much less practical than the raw asymptotic bounds suggest, and that for many proposed post-quantum systems the best practical attack remains a classical one.

### What remains hard

No efficient quantum algorithm is known for the core problems used by the standardized post-quantum schemes: module lattices with errors, and hash-function inversion and collision finding with sufficiently large outputs. Code-based and multivariate schemes rely on other hard problems. Quantum cryptanalysis has reduced some security estimates, but it has not produced a Shor-style collapse of these families.

## The NIST standardization process

NIST began a public post-quantum standardization process in 2016, modeled on its earlier competitions but explicitly not called a competition. Submissions were evaluated on security, performance, and implementation characteristics. The process ran multiple rounds:

- 2016: call for proposals for public-key encryption, key encapsulation, and digital signatures.
- 2017: first round of 69 submitted algorithms.
- 2019: second round narrowed to 26 candidates.
- 2020: third round narrowed to 15 candidates plus alternates.
- 2022: NIST announced its first selections, choosing CRYSTALS-Kyber for encryption and KEM, CRYSTALS-Dilithium, Falcon, and SPHINCS+ for signatures.
- 2023: draft standards FIPS 203, FIPS 204, and FIPS 205 were released for public comment.
- 2024: the three standards were finalized on 13 August 2024.
- 2024 onward: a fourth round continued for additional key encapsulation mechanisms, and NIST published transition planning documents.

> [!warning]+ Only three finalized FIPS standards
>
> As of November 2026, the finalized post-quantum FIPS standards are FIPS 203, FIPS 204, and FIPS 205. Other algorithms from the NIST process, including additional key-encapsulation candidates, must not be described as finalized standards. Check the NIST Post-Quantum Cryptography project page for current status before writing or configuring any system.

NIST IR 8547, "Transition to Post-Quantum Cryptography Standards," became final on 27 October 2026. It identifies quantum-vulnerable standards and describes the migration to quantum-resistant alternatives. It also notes that minor errata exist for FIPS 203 and FIPS 204 and will be corrected in future revisions; these do not change the algorithms' status as final standards.

## The finalized standards

| Standard | Algorithm | Function | Mathematical basis | Key sizes or parameter sets |
|---|---|---|---|---|
| FIPS 203 | ML-KEM | Key encapsulation | Module Learning with Errors | ML-KEM-512, ML-KEM-768, ML-KEM-1024 |
| FIPS 204 | ML-DSA | Digital signature | Module-LWE and Module-SIS | ML-DSA-44, ML-DSA-65, ML-DSA-87 |
| FIPS 205 | SLH-DSA | Digital signature | Hash functions only | SHA2 and SHAKE variants at 128, 192, and 256 bit levels |

FIPS 203 is derived from CRYSTALS-Kyber and is a key encapsulation mechanism rather than a direct Diffie-Hellman replacement, a design choice explained in the NIST PQC FAQ and in [[ML-KEM]]. FIPS 204 is derived from CRYSTALS-Dilithium and uses rejection sampling, described in [[ML-DSA]]. FIPS 205 is derived from SPHINCS+ and is a stateless hash-based signature, described in [[SLH-DSA]].

## Families of post-quantum algorithms

### Lattice-based cryptography

Lattice schemes base security on problems such as Learning with Errors, Short Integer Solution, and their module and ring variants. They offer the best overall balance of speed and size and dominate the NIST selections: both FIPS 203 and FIPS 204 are lattice-based. The core ideas are introduced in [[Lattice-Based-Cryptography]]. Advantages include fast operations and reasonable key sizes. Concerns include the relative youth of the assumptions compared with factoring, and sensitivity to implementation side channels.

### Hash-based signatures

Hash-based signatures rely only on the security of a cryptographic hash function. [[SLH-DSA]] is stateless and uses many one-time signatures organized in Merkle trees and a hypertree. Their security assumption is conservative, but signatures are large and signing is slower than lattice alternatives. Stateful hash-based signatures such as XMSS and LMS can be faster but require careful state management and are suited to limited applications such as code signing.

### Code-based cryptography

Code-based schemes rely on the difficulty of decoding a general linear code. Classic McEliece, one of the oldest post-quantum proposals, has very large public keys but small ciphertexts and a long security track record. It was part of the NIST fourth round for additional KEMs. Other code-based candidates included BIKE and HQC.

### Multivariate cryptography

Multivariate schemes rely on the difficulty of solving systems of polynomial equations over a finite field. They can produce short signatures but often have large public keys. Some candidates were broken during the NIST process, illustrating that the field is still maturing.

### Isogeny-based cryptography

Isogeny schemes used maps between elliptic curves. The prominent candidate SIKE was broken in 2022 by an efficient classical attack, demonstrating why NIST requires broad cryptanalysis before standardization. Isogeny-based constructions are an active research area but none is a finalized NIST standard.

## Security levels

NIST defined five security strength categories so candidates could be compared like for like.

| Level | Reference primitive | Meaning |
|---|---|---|
| 1 | AES-128 | At least as hard as key search on AES-128 |
| 2 | SHA-256 | At least as hard as finding SHA-256 collisions |
| 3 | AES-192 | At least as hard as key search on AES-192 |
| 4 | SHA-384 | At least as hard as finding SHA-384 collisions |
| 5 | AES-256 | At least as hard as key search on AES-256 |

NIST's FAQ describes levels 2 and 3 as probably secure for the foreseeable future and level 1 as likely secure unless quantum computers improve faster than anticipated. Levels 4 and 5 are described as likely excessive for most uses. The parameter names in FIPS 203 and FIPS 204 encode these levels: ML-KEM-512 corresponds roughly to level 1, ML-KEM-768 to level 3, and ML-KEM-1024 to level 5, while ML-DSA-44, ML-DSA-65, and ML-DSA-87 correspond to levels 2, 3, and 5.

## Migration and deployment

### Harvest now, decrypt later

An attacker can record encrypted traffic today and decrypt it years later once a large quantum computer exists. This makes confidentiality for long-lived secrets urgent even though no such computer exists today. Data with a secrecy lifetime of ten years or more, such as government records, medical data, and intellectual property, is the primary motivation for early migration. Authentication is less exposed to retroactive attack, because a forged signature cannot change a past recorded session after the fact, but signatures used for software updates and long-lived certificates still need a migration plan.

### Crypto-agility

Crypto-agility is the ability to replace algorithms without redesigning the system. It requires abstracting algorithm identifiers, negotiating algorithms in protocols, supporting multiple algorithms simultaneously, and avoiding hardcoded assumptions about key and signature sizes. Protocols such as [[TLS]] negotiate named groups and signature algorithms, which makes them a natural place to introduce post-quantum options.

### Hybrid deployment

During migration, many systems combine a classical algorithm with a post-quantum one so that the connection remains secure as long as at least one component is unbroken. This is hybrid key exchange, covered in detail in [[Hybrid-Post-Quantum-Key-Exchange]]. It is a hedge against both quantum progress and cryptanalytic surprises in newer post-quantum schemes.

### Practical steps for an organization

- Inventory where public-key cryptography is used, including TLS, VPNs, code signing, email, certificates, and stored encrypted data.
- Prioritize systems protecting data with long secrecy lifetimes.
- Update libraries and hardware security modules to versions that support FIPS 203, 204, and 205 or their implementation equivalents.
- Test hybrid key exchange in TLS and plan for larger handshake messages, because post-quantum public keys and ciphertexts are much larger than elliptic-curve values.
- Track standards changes, including the errata notes for FIPS 203 and FIPS 204 and future additional KEM standards.

## Relationship to other notes

The quantum algorithms behind the threat are explained in [[Quantum-Computing-and-Cryptography]], [[Shor-Algorithm]], and [[Grover-Algorithm]]. The individual standards are covered in [[ML-KEM]], [[ML-DSA]], and [[SLH-DSA]], with the mathematical background in [[Lattice-Based-Cryptography]]. Deployment patterns are in [[Hybrid-Post-Quantum-Key-Exchange]]. Signatures generally are introduced in [[Digital-Signature-Fundamentals]].

## How algorithms were evaluated

NIST's call for proposals asked for public-key encryption, key encapsulation, and digital signatures, and evaluated submissions on three broad criteria. Security was assessed through cryptanalysis by the worldwide research community, with attention to both classical and quantum attacks. Cost and performance covered key and signature sizes, speed across platforms from servers to microcontrollers, and bandwidth. Implementation characteristics included simplicity, resistance to side channels, and flexibility.

Submissions had to provide known-answer tests and reference implementations, and NIST encouraged independent benchmarking through projects such as SUPERCOP and Open Quantum Safe. Several candidates were broken during the process, and others were revised. This attrition is a feature of an open standardization process: confidence comes from many researchers trying to break an algorithm, not from a claim made by its designers.

Security estimates are not static. For example, NIST has published analysis in response to questions about the security of ML-KEM-512, and the FAQ notes that parameter categories may be refined as the science develops. The NIST security categories are defined relative to reference primitives, so if AES-128 were ever judged too weak, category 1 would be reconsidered. This is why notes should cite a specific standard version and recheck status periodically.

```mermaid
flowchart TD
    A["Shor algorithm breaks factoring and discrete logarithms"] --> B["RSA DH ECC and DSA become vulnerable"]
    C["Grover algorithm gives quadratic search speedup"] --> D["Symmetric keys and hashes lose about half their bits"]
    B --> E["Replace public-key assumptions"]
    D --> F["Increase symmetric key and hash sizes"]
    E --> G["Lattice standards ML-KEM and ML-DSA"]
    E --> H["Hash-based standard SLH-DSA"]
    F --> I["AES-256 and SHA-384 or SHA-512"]
```

The diagram separates the two responses. Public-key algorithms must be replaced because no key-size increase saves them from polynomial-time attacks. Symmetric algorithms survive with adjusted parameters because their best generic attack is only quadratically faster.

## Additional candidates and status discipline

The fourth round considered additional key encapsulation mechanisms, including Classic McEliece, BIKE, HQC, and the isogeny candidate SIKE. SIKE was broken in 2022 by a classical attack, and NIST eliminated it. Classic McEliece has a very long security history but very large public keys. HQC was selected later as an additional KEM. Work on these algorithms continued after the first three FIPS were finalized.

None of these extra candidates should be described as a finalized NIST FIPS standard as of November 2026. The phrase "selected for standardization" means NIST intends to work toward a standard; it is not the same as a published final FIPS. The difference matters for compliance claims and for procurement decisions. Always name the exact FIPS number and publication date when asserting that an algorithm is standardized.

## Implementation landscape

Post-quantum algorithms are available in maintained libraries and providers. The Python `cryptography` package supports ML-KEM, ML-DSA, and SLH-DSA in recent versions, and OpenSSL-based providers such as the Open Quantum Safe project offer experimental integrations. Hardware vendors and HSM manufacturers have been adding support, but validation status varies by product and should be checked before a compliance claim. When testing implementations, use the known-answer tests published with each standard and include negative tests that feed malformed ciphertexts and signatures to the decoder.

## References

- [Transition to Post-Quantum Cryptography Standards](https://doi.org/10.6028/NIST.IR.8547) — NIST, NIST Internal Report 8547, final, 27 October 2026. Accessed 2026-11-24.
- [Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://doi.org/10.6028/NIST.FIPS.203) — NIST, FIPS 203, 13 August 2024. Accessed 2026-11-24.
- [Module-Lattice-Based Digital Signature Standard](https://doi.org/10.6028/NIST.FIPS.204) — NIST, FIPS 204, 13 August 2024. Accessed 2026-11-24.
- [Stateless Hash-Based Digital Signature Standard](https://doi.org/10.6028/NIST.FIPS.205) — NIST, FIPS 205, 13 August 2024. Accessed 2026-11-24.
- [Post-Quantum Cryptography project and FAQs](https://csrc.nist.gov/Projects/post-quantum-cryptography/faqs) — NIST, current. Accessed 2026-11-24.
- [Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer](https://doi.org/10.1137/S0097539795293172) — Peter W. Shor, SIAM Journal on Computing, 1997. Accessed 2026-11-24.
- [A Fast Quantum Mechanical Algorithm for Database Search](https://doi.org/10.1145/237814.237866) — Lov K. Grover, STOC 1996. Accessed 2026-11-24.
- [Introduction to Post-Quantum Cryptography](https://doi.org/10.1007/978-3-540-88702-7_1) — Daniel J. Bernstein, in Post-Quantum Cryptography, Springer, 2009. Accessed 2026-11-24.
