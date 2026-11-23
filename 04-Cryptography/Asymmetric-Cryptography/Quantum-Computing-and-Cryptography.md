---
title: Quantum Computing and Cryptography
aliases:
  - Quantum Computing and Cryptography
  - Quantum Threat to Cryptography
tags:
  - cryptography
  - quantum-computing
  - post-quantum
  - cryptanalysis
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Quantum Computing and Cryptography

> [!info]+ Key idea
>
> A sufficiently large quantum computer would run Shor's algorithm to break RSA, Diffie-Hellman, and elliptic-curve cryptography, while Grover's algorithm only gives a quadratic speedup against symmetric keys and hashes. This asymmetry is why post-quantum migration replaces public-key algorithms but mostly keeps symmetric ones with larger keys.

## Introduction

Quantum computing applies the principles of quantum mechanics to computation. Instead of bits that are definitely 0 or 1, a quantum computer manipulates qubits that can exist in superpositions of states. When carefully controlled, the amplitudes of those states interfere so that wrong answers cancel and right answers reinforce. For a few specific problems this produces dramatic speedups over the best known classical algorithms.

Cryptography cares because the security of a scheme is defined relative to the best algorithm available to an attacker. Two quantum algorithms matter: Shor's algorithm, published in 1994, and Grover's algorithm, published in 1996. Shor's algorithm threatens the mathematical problems used by all widely deployed public-key cryptography. Grover's algorithm weakens but does not break symmetric cryptography and hashing. [[Post-Quantum-Cryptography]] describes the standardized replacements, and [[Shor-Algorithm]] and [[Grover-Algorithm]] analyze the attacks in the cryptanalysis module.

This note explains the quantum ideas at a conceptual level, the consequences for each class of cryptographic primitive, and the distinction between post-quantum algorithms and quantum key distribution.

## Qubits, superposition, and measurement

A classical bit is either 0 or 1. A qubit is described by a state

\[
|\psi\rangle = \alpha|0\rangle + \beta|1\rangle,
\]

where $\alpha$ and $\beta$ are complex numbers called amplitudes and

\[
|\alpha|^{2} + |\beta|^{2} = 1.
\]

The notation $|\psi\rangle$ is Dirac notation for a quantum state. When the state is measured, the result is 0 with probability $|\alpha|^{2}$ and 1 with probability $|\beta|^{2}$. After measurement the state collapses to the observed value, so the original superposition cannot be recovered.

Two further properties matter. Entanglement means the state of two or more qubits cannot be described independently, even when they are far apart. The no-cloning theorem says an unknown quantum state cannot be copied exactly. These properties are the basis of quantum key distribution, discussed later.

Quantum computation proceeds by applying quantum gates, which are reversible operations on qubits. Common examples include the Hadamard gate, which creates equal superpositions, the phase gate, which changes relative phases, and the controlled-NOT gate, which entangles qubits. A sequence of gates forms a quantum circuit. The art of quantum algorithm design is arranging interference so that measuring the final state gives a useful answer with high probability.

The quantum Fourier transform is a key subroutine. It is the quantum analogue of the discrete Fourier transform and can be computed on $n$ qubits using a number of gates polynomial in $n$, whereas the classical fast Fourier transform requires $O(n 2^{n})$ operations on the full $2^{n}$-dimensional vector. This exponential difference is what powers Shor's algorithm.

> [!note]+ Quantum computers are not just fast classical computers
>
> A quantum computer does not speed up every calculation. It is useful only where a problem has structure that can be exploited through interference. For ordinary tasks such as database lookups by key, hashing, and simulation of simple programs, quantum machines offer little or no advantage.

## Shor's algorithm

### What it solves

Shor's algorithm solves two problems that underpin nearly all deployed public-key cryptography:

- Integer factorization: given a composite integer $N$, find its prime factors. This breaks RSA.
- Discrete logarithms: given $g$, $h = g^x$ in a finite group, find $x$. This breaks Diffie-Hellman, DSA, ECDSA, EdDSA, and elliptic-curve Diffie-Hellman.

The running time is polynomial in the number of bits of the input, roughly cubic with practical constants depending on the implementation. Classical algorithms for the same problems run in sub-exponential but super-polynomial time, which is why sufficiently large keys are safe today but not against a large quantum computer.

### How it works conceptually

Factoring an odd composite $N$ can be reduced to finding the order of a randomly chosen value $a$ modulo $N$. The order $r$ is the smallest positive integer such that

\[
a^{r} \equiv 1 \pmod N.
\]

With $r$ in hand, and under suitable conditions, $\gcd(a^{r/2} - 1, N)$ gives a nontrivial factor of $N$. Computing $a^{r} \bmod N$ classically is easy by repeated squaring. Finding $r$ by trying exponents is exponentially expensive.

Shor's algorithm constructs a quantum superposition over many exponents, computes $a^{k} \bmod N$ for all of them in one pass, and then applies the quantum Fourier transform to reveal the period $r$ of the resulting function. Interference suppresses all periods except the true one. Finding a discrete logarithm uses the same period-finding idea in a different group.

### Impact on cryptography

| Primitive | Hard problem | Impact of Shor |
|---|---|---|
| RSA | Integer factorization | Broken in principle |
| Finite-field Diffie-Hellman | Discrete logarithm | Broken in principle |
| DSA and ECDSA | Discrete logarithm | Broken in principle |
| EdDSA | Elliptic-curve discrete logarithm | Broken in principle |
| ECDH | Elliptic-curve discrete logarithm | Broken in principle |
| Lattice schemes | Module-LWE and Module-SIS | No known polynomial-time quantum attack |
| Hash-based signatures | Hash preimage and collision resistance | No Shor-style attack |

Increasing RSA or elliptic-curve key sizes does not provide a durable defense, because the quantum running time grows only polynomially with the bit length. The response must be a change of underlying problem, which is what [[ML-KEM]], [[ML-DSA]], and [[SLH-DSA]] provide.

### Practical timeline uncertainty

Shor's algorithm requires a large fault-tolerant quantum computer with extensive error correction. Today's devices are noisy and far too small to attack real key sizes. Published resource estimates vary widely because they depend on physical error rates, error-correcting codes, and architectural assumptions. What is certain is that current machines cannot run it against production keys. What is uncertain is the timeline for a machine that can. Planning therefore focuses on the lifetime of the protected data rather than on a predicted date, as described in [[Post-Quantum-Cryptography]] and NIST IR 8547.

## Grover's algorithm

### What it solves

Grover's algorithm searches an unstructured space of $N$ candidates in about $\sqrt{N}$ queries, using a technique called amplitude amplification. If a classical brute-force search over $n$-bit keys takes $2^{n}$ trials, Grover takes about $2^{n/2}$ trials. This is a quadratic speedup, not an exponential one.

For symmetric and hash-based primitives the consequences are manageable:

- AES-128 key search drops from roughly $2^{128}$ to $2^{64}$ quantum operations. AES-256 drops to roughly $2^{128}$, which is still considered secure. This is why post-quantum guidance favors AES-256 for long-lived data.
- Hash preimage search drops from $2^{n}$ to $2^{n/2}$ for an $n$-bit digest. SHA-256 preimage resistance becomes roughly 128 bits, which is acceptable.
- Collision search can be sped up by algorithms related to Grover to about $2^{n/3}$ for an $n$-bit hash, rather than the classical $2^{n/2}$. This is why SHA-384 and SHA-512 are preferred for post-quantum signature schemes.

NIST's post-quantum FAQ adds an important practical caveat. Quantum gates are expected to be far slower and more energy intensive than classical gates, and real attacks must run in parallel across many machines, which reduces the effective benefit of Grover. For attacks that must complete within years or decades, variants of Grover may offer no practical advantage at all. The conservative engineering response is still to double symmetric key sizes where long-term security matters.

### Why Grover does not break symmetric cryptography

Shor's algorithm exploits algebraic structure: the periodicity of modular exponentiation. Symmetric ciphers and hashes are designed to destroy structure through confusion and diffusion, leaving an attacker with essentially unstructured search. Grover's quadratic speedup is the best generic improvement available against such a black box, and doubling the key length cancels it.

## Quantum-safe and quantum-vulnerable primitives

```mermaid
flowchart TD
    A["Quantum algorithm capabilities"] --> B["Shor polynomial time factoring and discrete log"]
    A --> C["Grover quadratic unstructured search"]
    B --> D["RSA vulnerable"]
    B --> E["Diffie-Hellman and ECC vulnerable"]
    B --> F["DSA ECDSA EdDSA vulnerable"]
    C --> G["Symmetric keys weakened but not broken"]
    C --> H["Hash outputs weakened but not broken"]
    G --> I["Use AES-256 for long-lived data"]
    H --> J["Use SHA-384 or SHA-512"]
    D --> K["Replace with post-quantum standards"]
    E --> K
    F --> K
    K --> L["ML-KEM FIPS 203"]
    K --> M["ML-DSA FIPS 204"]
    K --> N["SLH-DSA FIPS 205"]
```

The diagram separates the two attack families. The Shor branch eliminates the mathematical assumptions of public-key cryptography and requires new algorithms. The Grover branch only reduces effective security levels and is handled by using larger symmetric parameters, which is why [[Advanced-Encryption-Standard]] and [[SHA-2]] remain in use.

## Post-quantum cryptography versus quantum key distribution

These two approaches are often confused. They solve related problems in completely different ways.

Post-quantum cryptography uses ordinary algorithms on ordinary computers. A server and client replace their key exchange and signature algorithms with post-quantum ones, such as ML-KEM and ML-DSA, and communicate over the existing Internet. The security comes from the assumed difficulty of a mathematical problem. Deployment is primarily a software and standards migration.

Quantum key distribution uses quantum states to distribute a secret key. Protocols such as BB84 encode bits in quantum states, and the no-cloning theorem plus measurement disturbance lets the parties detect an eavesdropper. Security comes from physics rather than from a computational assumption. However, QKD requires dedicated quantum channels, typically fiber or line-of-sight links, has distance and rate limitations, often needs trusted relay nodes for long distances, and has its own implementation side channels. It does not authenticate the parties by itself and does not replace digital signatures.

In practice, most organizations plan post-quantum migrations, not QKD deployments. Hybrid key exchange, described in [[Hybrid-Post-Quantum-Key-Exchange]], is a software change that can be rolled out through protocol updates such as [[TLS]]. QKD remains a specialized technology for high-value point-to-point links.

## Threat models and migration

### Harvest-now-decrypt-later

An attacker who records encrypted traffic today can store it and decrypt it when a capable quantum computer becomes available. This makes confidentiality for long-lived information urgent even though such a computer does not yet exist. Authentication is less exposed retroactively, because a later forgery cannot change a recorded handshake, but long-lived code-signing and certificate hierarchies still need a migration plan. See [[Forward-Secrecy-DH]] and [[Perfect-Forward-Secrecy]] for related concepts.

### Crypto-agility

Systems should be able to change algorithms without redesign. That means negotiating algorithms, supporting more than one at a time, avoiding hardcoded key and signature sizes, and tracking standards changes. [[TLS]] has named groups and signature algorithm extensions that make this practical. [[Hybrid-Post-Quantum-Key-Exchange]] is a concrete example of agility in action.

### Standards baseline

The finalized post-quantum standards are FIPS 203 for [[ML-KEM]], FIPS 204 for [[ML-DSA]], and FIPS 205 for [[SLH-DSA]], all dated 13 August 2024. NIST IR 8547, final on 27 October 2026, describes the transition. No other post-quantum algorithm should be called a finalized NIST standard as of November 2026.

## Relationship to other notes

The attacks are analyzed in [[Shor-Algorithm]] and [[Grover-Algorithm]] in the cryptanalysis module. The algorithmic responses are [[Post-Quantum-Cryptography]], [[Lattice-Based-Cryptography]], [[ML-KEM]], [[ML-DSA]], and [[SLH-DSA]]. Deployment is in [[Hybrid-Post-Quantum-Key-Exchange]]. The symmetric primitives that survive are [[Advanced-Encryption-Standard]] and [[SHA-2]], and the mathematical background includes [[Number-Systems]] and [[Computational-Complexity-in-Cryptography]].

## Physical qubits, logical qubits, and error correction

The qubits used in hardware are physical systems such as superconducting circuits or trapped ions, and they are noisy. Their states decohere quickly and gates fail with small probabilities. Quantum error correction encodes one logical qubit into many physical qubits and repeatedly measures error syndromes to detect and correct mistakes without destroying the encoded state. The threshold theorem says that if physical error rates are below a certain threshold, increasing the code distance can suppress logical errors arbitrarily.

The overhead is large. Surface-code estimates often assume thousands of physical qubits per logical qubit, depending on the error rate and the desired logical failure probability. Shor's algorithm against a 2048-bit RSA key needs thousands of logical qubits and a deep circuit of logical gates, which translates into millions of physical qubits under realistic assumptions. Published estimates differ substantially because they make different assumptions about gate speeds, error rates, and architectures. Many researchers expect a practical threat to be at least a decade away, while others urge faster migration because data recorded now can be decrypted later. NIST's transition report deliberately avoids a single prediction and focuses on the lifetime of protected information.

## Grover collision search in more detail

Finding a collision in an $n$-bit hash classically takes about $2^{n/2}$ evaluations because of the birthday paradox. Quantum algorithms based on amplitude amplification, such as the Brassard-Høyer-Tapp algorithm, can find collisions in roughly $2^{n/3}$ queries. This is a cube-root rather than square-root improvement, and it matters when choosing hash output lengths for post-quantum signatures. FIPS 205 includes parameter sets with different hash output sizes to account for this.

NIST's FAQ emphasizes that query counts are not the whole story. Quantum circuits must be deep enough to evaluate the hash many times, and depth-limited adversaries gain much less than the asymptotic formulas suggest. For attacks that must finish within years rather than centuries, the practical benefit may be small. The engineering response is still conservative: prefer SHA-384 or SHA-512 for long-lived post-quantum signatures rather than relying on optimistic assumptions about hardware limits.

## Limitations of quantum key distribution

QKD protocols such as BB84 encode information in quantum states and use measurement disturbance to detect eavesdropping. The no-cloning theorem prevents an attacker from making perfect copies of an unknown state. In principle this gives information-theoretic security for key distribution, independent of computational assumptions.

In practice QKD has significant constraints. It needs dedicated fiber or free-space optical links, suffers loss that limits distance, and usually requires trusted relay nodes for long distances, which reintroduces trust assumptions. Implementations have side channels in photon sources and detectors, and denial of service is trivial because blocking the quantum channel prevents key generation. QKD also does not authenticate the communicating parties by itself; it must be combined with classical authentication. These limitations are why most migration programs concentrate on post-quantum algorithms that run on existing networks, with QKD treated as a specialized option for particular links.

## Quantum algorithms that are not threats

Not every quantum algorithm matters to cryptography. Quantum simulation, linear-system solvers, and machine-learning algorithms can offer speedups for other domains, but they do not generally break cryptographic primitives. The two algorithms that changed security assumptions are Shor's and Grover's. This is why post-quantum migration focuses on replacing public-key assumptions and enlarging symmetric parameters, rather than discarding all existing cryptography.

## References

- [Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer](https://doi.org/10.1137/S0097539795293172) — Peter W. Shor, SIAM Journal on Computing, 1997. Accessed 2026-11-24.
- [A Fast Quantum Mechanical Algorithm for Database Search](https://doi.org/10.1145/237814.237866) — Lov K. Grover, STOC 1996. Accessed 2026-11-24.
- [Quantum Computation and Quantum Information](https://www.cambridge.org/highereducation/books/quantum-computation-and-quantum-information/C0468C606BE589B5A2B84C02C7520641) — Michael A. Nielsen and Isaac L. Chuang, Cambridge University Press, 2000. Accessed 2026-11-24.
- [Quantum Cryptography: Public Key Distribution and Coin Tossing](https://doi.org/10.1109/ISIT.1984.7176749) — Charles H. Bennett and Gilles Brassard, IEEE International Symposium on Information Theory, 1984. Accessed 2026-11-24.
- [Transition to Post-Quantum Cryptography Standards](https://doi.org/10.6028/NIST.IR.8547) — NIST, NIST IR 8547, final, 27 October 2026. Accessed 2026-11-24.
- [Post-Quantum Cryptography FAQs](https://csrc.nist.gov/Projects/post-quantum-cryptography/faqs) — NIST, current. Accessed 2026-11-24.
- [Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://doi.org/10.6028/NIST.FIPS.203) — NIST, FIPS 203, 13 August 2024. Accessed 2026-11-24.
- [Stateless Hash-Based Digital Signature Standard](https://doi.org/10.6028/NIST.FIPS.205) — NIST, FIPS 205, 13 August 2024. Accessed 2026-11-24.
