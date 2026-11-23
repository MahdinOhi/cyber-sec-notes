---
title: Quantum Cryptanalysis
aliases:
  - Quantum attacks on cryptography
  - Post-quantum threat
tags:
  - cryptography
  - attacks
  - quantum
  - post-quantum
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Quantum Cryptanalysis

> [!info]+ Key idea
>
> Quantum cryptanalysis studies how a large-scale quantum computer would attack cryptographic systems. Shor's algorithm would break RSA, Diffie-Hellman, and elliptic-curve cryptography in polynomial time, while Grover's algorithm would give a quadratic speedup against symmetric ciphers and hashes. No current quantum computer can do this at relevant sizes, but the threat is driving a global migration to post-quantum algorithms.

> [!note]+ Attack class
>
> This is a mathematical and computational threat, not an implementation bug. It targets the hardness assumptions of public-key cryptography. Symmetric cryptography is affected more mildly and can be restored by increasing key sizes.

## Definition and overview

A quantum computer uses quantum mechanical phenomena such as superposition and entanglement to process information in ways that classical computers cannot efficiently reproduce. For certain problems, quantum algorithms offer dramatic speedups. Cryptanalysis is one of the fields most affected, because the hardness of factoring and discrete logarithms underpins most current public-key cryptography.

Two algorithms dominate the discussion. Shor's algorithm solves factoring and discrete logarithms in polynomial time, which would render RSA, finite-field Diffie-Hellman, and elliptic-curve cryptography insecure on a sufficiently powerful quantum computer. Grover's algorithm gives a quadratic speedup for unstructured search, which reduces the effective strength of symmetric keys and hashes by roughly half the exponent.

The practical status matters. As of 2026, quantum computers are small, noisy, and far from the scale needed to break real cryptographic keys. Estimates for breaking RSA-2048 with Shor's algorithm involve millions of physical qubits and extensive error correction, well beyond current machines. Nevertheless, the "harvest now, decrypt later" threat motivates moving to quantum-resistant algorithms, because an adversary can record encrypted traffic today and decrypt it when the technology matures.

## History

Quantum computing was proposed in the 1980s by physicists such as Richard Feynman and David Deutsch, who observed that simulating quantum systems might require a quantum computer. In 1994, Peter Shor published an algorithm that factors integers and computes discrete logarithms in polynomial time, which instantly created a serious long-term threat to public-key cryptography. In 1996, Lov Grover published a search algorithm with a quadratic speedup, which affects symmetric cryptography less dramatically.

The realization that quantum computers might eventually break widely used cryptography led to the field of post-quantum cryptography, which develops classical algorithms believed to resist quantum attacks. NIST began a standardization process in 2016, announced the first selected algorithms in 2022, and published the first post-quantum standards in 2024: ML-KEM as FIPS 203, ML-DSA as FIPS 204, and SLH-DSA as FIPS 205.

As of 2026, these standards are newly published and migration is underway. It is important to describe them correctly: they are final standards, not drafts, and they are based on lattices and hash functions rather than factoring or discrete logarithms. The related notes are [[ML-KEM]], [[ML-DSA]], and [[SLH-DSA]].

## Target and affected systems

Quantum cryptanalysis targets the hardness assumptions of cryptographic algorithms:

- Integer factorization, which underlies RSA encryption and signatures.
- The discrete logarithm problem in finite fields, which underlies Diffie-Hellman, DSA, and ElGamal.
- The elliptic-curve discrete logarithm problem, which underlies ECDH and ECDSA.
- Symmetric key search, where Grover's algorithm reduces brute-force effort from 2 to the k to 2 to the k over 2 for a k-bit key.
- Hash preimage search, where Grover's algorithm gives a similar quadratic speedup.

Systems already using post-quantum algorithms such as ML-KEM and ML-DSA are designed to resist known quantum attacks. Symmetric algorithms like AES-256 and hash functions like SHA-384 or SHA-512 remain secure with appropriate sizes.

## Conditions required for the attack

For Shor's algorithm to be practical:

- A fault-tolerant quantum computer with enough logical qubits and low enough error rates to run the algorithm on a full-size modulus or curve.
- The ability to perform a very large number of quantum gates, potentially billions, with error correction.
- The public key or curve parameters, which are public anyway.

For Grover's algorithm:

- A quantum computer able to query the encryption or hash function as an oracle coherently.
- Enough resources to run roughly 2 to the k over 2 iterations for a k-bit key.

No current machine meets these conditions for real cryptographic parameters. The attacks are theoretical in the sense that the algorithms are correct and well understood, but the hardware does not yet exist at the required scale.

## Attacker capabilities and prerequisites

The attacker would need access to a large fault-tolerant quantum computer, which today is a nation-state or large research consortium capability at best, and even they do not have machines at the required scale. The attacker would also need to record the traffic or obtain the public key in advance.

The "harvest now, decrypt later" model assumes an adversary records encrypted traffic today and waits for quantum capability. This is a serious concern for data that must remain secret for many years, such as state secrets, health records, and long-term credentials. It is less relevant for short-lived session data that will be worthless by the time the technology arrives.

## Technical and mathematical foundation

Quantum computers operate on qubits, which can exist in superpositions of the classical states 0 and 1. A system of n qubits can represent a superposition of 2 to the n basis states simultaneously. Quantum algorithms manipulate these amplitudes with quantum gates, and measurement collapses the state to a classical outcome with probabilities given by the squared amplitudes.

Two properties matter for cryptanalysis. Interference lets an algorithm amplify the amplitude of correct answers and cancel incorrect ones. Entanglement lets qubits be correlated in ways that classical bits cannot, allowing certain global properties of a function to be extracted efficiently.

Shor's algorithm exploits the fact that factoring and discrete logarithms can be reduced to finding the period of a function. A quantum computer can evaluate the function on a superposition of many inputs and use the quantum Fourier transform to extract the period with high probability in polynomial time. Classical algorithms do not know how to do this efficiently. The details are in [[Shor-Algorithm]].

Grover's algorithm treats searching as amplitude amplification. It repeatedly applies an oracle that flips the sign of the marked solution and a diffusion operator that inverts amplitudes about their average. After roughly pi over 4 times the square root of N iterations, the probability of measuring the solution is high. This gives a quadratic, not exponential, speedup. The details are in [[Grover-Algorithm]].

The distinction is crucial. Shor's algorithm changes the complexity class of factoring and discrete logarithms from sub-exponential or exponential to polynomial, which is catastrophic. Grover's algorithm only halves the exponent for brute force, which can be compensated for by doubling key sizes.

## Attack mechanism

The mechanisms differ by algorithm.

```mermaid
flowchart TD
    A["Large scale quantum computer"] --> B{"Which algorithm?"}
    B -->|"Shor"| C["Period finding via quantum Fourier transform"]
    C --> D["Factor RSA or solve discrete log in polynomial time"]
    B -->|"Grover"| E["Amplitude amplification over search space"]
    E --> F["Quadratic speedup for brute force and preimages"]
    D --> G["Public key cryptography broken"]
    F --> H["Symmetric key sizes need doubling for same margin"]
```

The diagram shows the asymmetry: Shor breaks an entire class of public-key systems, while Grover requires only a defensive adjustment to symmetric parameters.

## Step-by-step conceptual demonstration

Conceptual comparison of impact:

1. An adversary records TLS traffic protected by RSA-2048 or ECDH with a 256-bit curve.
2. With a sufficiently large quantum computer running Shor's algorithm, the adversary derives the private key from the public key in polynomial time, decrypts the recorded session, and recovers the data.
3. Against AES-128, Grover's algorithm reduces brute-force effort from about 2 to the 128 to about 2 to the 64 operations. This is still a very large number, but the security margin is reduced.
4. Against AES-256, Grover reduces effort to about 2 to the 128, which remains secure.
5. For hashes, Grover reduces preimage resistance from 2 to the n to about 2 to the n over 2. Quantum collision algorithms also exist but give more modest improvements over the classical birthday bound.
6. The defensive response is to migrate public-key systems to post-quantum algorithms and to prefer larger symmetric keys and hashes.

There is no meaningful local lab for Shor's or Grover's algorithms at cryptographic sizes. An educational lab can simulate Shor's period-finding step on a classical computer for tiny numbers, or use a quantum simulator library to run a small instance. All such demonstrations are educational and operate on toy inputs.

## Impact

- Complete compromise of RSA, Diffie-Hellman, and elliptic-curve cryptography if large fault-tolerant quantum computers become available.
- Exposure of all recorded traffic protected only by those algorithms, which is why migration is urgent for long-lived secrets.
- Need to replace or augment public-key infrastructure with post-quantum algorithms.
- Reduced security margins for symmetric encryption and hashing, addressed by larger keys and outputs.
- Large economic and operational cost of migrating cryptographic infrastructure worldwide.

## Detection

There is no attack traffic to detect in the classical sense because the computation happens on the attacker's quantum computer. Defensive "detection" is really readiness assessment:

- Inventory where RSA, DH, and ECC are used and classify data by how long it must remain secret.
- Track progress in quantum hardware and cryptanalysis, since timelines are uncertain.
- Monitor standards and regulatory guidance for migration deadlines.
- Test post-quantum and hybrid deployments in lab environments.

## Prevention

- Migrate public-key cryptography to post-quantum algorithms standardized by NIST: ML-KEM for key establishment, ML-DSA for signatures, and SLH-DSA as a hash-based alternative.
- Use hybrid key exchange combining a classical and a post-quantum algorithm during the transition, as described in [[Hybrid-Post-Quantum-Key-Exchange]].
- Increase symmetric key sizes, preferring AES-256, and use hashes with at least 256-bit outputs.
- Protect long-lived secrets with quantum-resistant algorithms now, because harvest-now-decrypt-later is a real risk.
- Follow current guidance from NIST and other standards bodies, and avoid describing draft algorithms as final standards.

## Mitigation and incident response

- Prioritize migration for systems protecting data with long confidentiality lifetimes.
- Deploy crypto-agility so algorithms can be replaced without redesigning systems.
- Use hybrid schemes during transition to hedge against both classical and quantum attacks.
- Replace long-term signing keys and certificates with post-quantum or hybrid equivalents as the ecosystem supports them.
- Plan for the fact that recorded traffic protected only by classical public-key algorithms may be exposed in the future.

## Current relevance and practicality

Quantum attacks are not practical against any real cryptographic system today because the required hardware does not exist. The algorithms themselves are correct and have been verified on tiny inputs. The threat is strategic rather than immediate, but it is taken seriously enough that standards bodies have finalized post-quantum algorithms and large organizations are migrating.

The honest position is that timelines are uncertain. Estimates for breaking RSA-2048 range from many years to potentially never if error correction proves harder than expected. What is clear is that the migration is happening and that new systems should be designed with crypto-agility and post-quantum support in mind.

## Related attacks

- [[Shor-Algorithm]] is the polynomial-time factoring and discrete-logarithm algorithm.
- [[Grover-Algorithm]] is the quadratic speedup for search.
- [[Post-Quantum-Cryptography]] covers the defensive algorithms.
- [[Hybrid-Post-Quantum-Key-Exchange]] covers transitional deployments.
- [[RSA-Factorization-Attacks]] and [[Weak-DH-Parameter-Attacks]] are the classical counterparts.
- [[Quantum-Computing-and-Cryptography]] provides the broader context.

## References

- Shor, P. W. "Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer." SIAM Journal on Computing, 1997. https://doi.org/10.1137/S0097539795293172. Accessed 2026-11-24.
- Grover, L. K. "A Fast Quantum Mechanical Algorithm for Database Search." STOC 1996, 1996. https://doi.org/10.1145/237814.237866. Accessed 2026-11-24.
- NIST. "FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard." 2024. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf. Accessed 2026-11-24.
- NIST. "FIPS 204: Module-Lattice-Based Digital Signature Standard." 2024. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf. Accessed 2026-11-24.
- NIST. "FIPS 205: Stateless Hash-Based Digital Signature Standard." 2024. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf. Accessed 2026-11-24.
- Gidney, C. and Ekerå, M. "How to factor 2048 bit RSA integers in 8 hours using 20 million noisy qubits." Quantum, 2021. https://doi.org/10.22331/q-2021-04-15-433. Accessed 2026-11-24.
