---
title: Shor Algorithm
aliases:
  - Shor's algorithm
  - Quantum factoring algorithm
tags:
  - cryptography
  - attacks
  - quantum
  - mathematics
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Shor Algorithm

> [!info]+ Key idea
>
> Shor's algorithm factors integers and solves discrete logarithms in polynomial time on a sufficiently large quantum computer. It works by reducing the number-theoretic problem to finding the period of a modular exponential function, then using the quantum Fourier transform to extract that period efficiently. This would break RSA, Diffie-Hellman, and elliptic-curve cryptography.

> [!note]+ Attack class
>
> This is a mathematical quantum algorithm, not an implementation bug. It is correct in theory and demonstrated on tiny inputs, but no existing quantum computer can run it on cryptographic-size keys. Its importance is the polynomial time complexity, which collapses the hardness assumptions of public-key cryptography.

## Definition and overview

Peter Shor published his algorithm in 1994. It solves two related problems: factoring a composite integer and computing discrete logarithms. Both are believed to be hard for classical computers, and both underpin nearly all deployed public-key cryptography.

The algorithm has a classical part and a quantum part. The classical part reduces factoring to period finding. The quantum part finds the period of a function using a quantum Fourier transform. The result is an algorithm whose running time grows polynomially with the number of bits in the input, roughly on the order of the cube of the bit length, compared with the sub-exponential running time of the best classical method, the general number field sieve.

For cryptography this is decisive. RSA security rests on factoring being hard; Diffie-Hellman and elliptic curves rest on discrete logarithms being hard. Shor's algorithm makes both easy in principle, so a large quantum computer would break them completely.

## History

Shor's result was published in 1994 in a FOCS paper and expanded in 1997 in the SIAM Journal on Computing. It was one of the first demonstrations that quantum computers could solve a problem of major practical importance exponentially faster than known classical methods, and it catalyzed the field of quantum computing and the later development of post-quantum cryptography.

Experimental demonstrations have factored small numbers, such as 15 and 21, using various quantum architectures. These are proof-of-concept demonstrations that validate the algorithm's steps on tiny inputs, not threats to real keys. Resource estimates for factoring RSA-2048 suggest millions of physical qubits with extensive error correction, far beyond current technology. See [[Quantum-Cryptanalysis]] for the broader picture.

## Target and affected systems

Shor's algorithm targets:

- Integer factorization, breaking RSA encryption and RSA signatures.
- The discrete logarithm problem in finite fields, breaking Diffie-Hellman, DSA, and ElGamal.
- The elliptic-curve discrete logarithm problem, breaking ECDH, ECDSA, and EdDSA.

It does not directly break symmetric encryption or hash functions, which are affected by Grover's algorithm instead, as described in [[Grover-Algorithm]]. It does not break lattice-based, hash-based, code-based, or multivariate post-quantum algorithms, which is why those are the basis of NIST's post-quantum standards.

## Conditions required for the attack

For Shor's algorithm to threaten a real key:

- A fault-tolerant quantum computer with enough logical qubits to represent the numbers involved.
- A very large number of high-fidelity quantum gates, with error correction to suppress noise.
- The public modulus or group parameters, which are public.
- The ability to run the algorithm and perform the classical post-processing.

No current machine satisfies these conditions for cryptographic sizes. The algorithm is a theoretical and long-term threat, not a present operational one.

## Attacker capabilities and prerequisites

The attacker needs access to a large quantum computer, which is a resource far beyond individuals today. It also needs to know the public key, which is available from certificates or transcripts.

Because the attack is offline, the attacker does not need network access at attack time. It can work from recorded handshakes or public keys. This is why the harvest-now-decrypt-later model is taken seriously for data with long secrecy requirements.

## Technical and mathematical foundation

The factoring version of Shor's algorithm uses the following reduction. Given an odd composite N that is not a prime power, choose a random integer a with 1 less than a less than N and gcd(a, N) equal to 1. Consider the function

\[
f(x) = a^x \bmod N
\]

This function is periodic. Its period r is the smallest positive integer such that

\[
a^r \equiv 1 \pmod N
\]

If r is even and a to the power r over 2 is not congruent to minus 1 modulo N, then

\[
\gcd(a^{r/2} - 1, N)
\]

is a nontrivial factor of N. The reasoning is that a to the r over 2 is a square root of 1 modulo N that is not one of the trivial roots plus or minus 1, and such roots reveal factors. Repeating with a few random choices of a gives a factor with high probability.

The hard part is finding r. Classically, finding the period of this function is as hard as factoring. Quantum mechanically, it is efficient:

1. Prepare a superposition over many values of x, typically up to a value Q that is a power of two larger than N squared.
2. Compute f(x) into a second register, creating entanglement between x and f(x).
3. Measure the second register. This collapses the first register into a superposition of values spaced by the period r.
4. Apply the quantum Fourier transform to the first register. The QFT converts the periodic pattern into peaks at multiples of Q over r.
5. Measure the first register. With good probability the result y satisfies that y over Q is close to k over r for some integer k.
6. Use the continued fraction expansion of y over Q to recover r.

The quantum Fourier transform is the key primitive. It is the quantum analogue of the discrete Fourier transform and runs in time polynomial in the number of qubits, whereas the classical fast Fourier transform also runs in polynomial time but cannot be applied to an exponentially large superposition of values the way the quantum version can. The power comes from being able to evaluate f on a superposition and then extract global periodic structure through interference.

The overall complexity is roughly O of (log N) cubed gate operations, which is polynomial in the bit length of N. This is exponentially faster than the best known classical factoring algorithm, whose complexity is sub-exponential.

The discrete logarithm version is similar. To find x such that g to the x equals h modulo p, one considers the function f(a, b) equal to g to the a times h to the minus b modulo p. Its period is related to the unknown x, and the same period-finding approach recovers x. The elliptic-curve version adapts the same idea to the group of points on a curve.

The classical number-theoretic tools used in the post-processing, such as the greatest common divisor and continued fractions, are covered in [[Euclidean-Algorithm]] and the Module 1 mathematics notes. The group theory is in [[Groups]].

## Attack mechanism

The mechanism is reduce, find period quantum mechanically, and post-process classically.

```mermaid
flowchart TD
    A["Choose random a coprime to N"] --> B["Define f x equals a to the x mod N"]
    B --> C["Create quantum superposition over x"]
    C --> D["Apply quantum Fourier transform"]
    D --> E["Measure to obtain period r"]
    E --> F["Check r even and a to the r over 2 not minus 1"]
    F -->|"conditions hold"| G["Compute gcd to obtain a factor"]
    F -->|"conditions fail"| A
    G --> H["Recover private key and decrypt"]
```

The loop at the top reflects the randomized nature of the algorithm; a few attempts usually suffice.

## Step-by-step conceptual demonstration

For toy N equal to 15, with educational values:

1. Choose a equal to 7, which is coprime to 15.
2. Compute powers of 7 modulo 15: 7 to the 1 is 7, to the 2 is 4, to the 3 is 13, to the 4 is 1. So the period r is 4.
3. r is even, and 7 to the 2 equals 4, which is not congruent to minus 1 modulo 15.
4. Compute gcd(4 minus 1, 15), which is gcd(3, 15), giving 3.
5. Compute gcd(4 plus 1, 15), which is gcd(5, 15), giving 5.
6. The factors 3 and 5 multiply to 15, so factoring succeeded.
7. In the real algorithm, step 2 is not done by listing powers; the quantum Fourier transform extracts r efficiently from a superposition even when r is enormous.

For a local educational lab, implement steps 1 through 6 in Python for small N to verify the classical reduction. A quantum simulation of period finding can be done with a library such as Qiskit for tiny inputs, but it is a demonstration only and operates on toy numbers. No real key should ever be used.

## Impact

- Polynomial-time factoring would make all RSA keys insecure regardless of size, since increasing key size only polynomially increases the work of Shor's algorithm.
- Polynomial-time discrete logarithms would break Diffie-Hellman and elliptic-curve cryptography in all parameter sizes.
- All recorded traffic protected only by these algorithms would become decryptable.
- Certificate authorities, code signing, and secure messaging would need wholesale migration to post-quantum algorithms.

The impact is total for the affected algorithm families and is why post-quantum standardization is urgent.

## Detection

There is no network signature for Shor's algorithm, since it runs offline on the attacker's machine. Readiness is measured instead by tracking quantum hardware progress and by auditing where classical public-key algorithms are still used for long-lived secrets.

## Prevention

- Migrate from RSA, DH, and ECC to post-quantum algorithms such as ML-KEM and ML-DSA, standardized as FIPS 203 and FIPS 204.
- Use hybrid key exchange during the transition so security does not depend on a single algorithm family.
- Design systems for crypto-agility so algorithms can be replaced as standards evolve.
- Protect data with long confidentiality requirements now, since harvest-now-decrypt-later attacks are credible.
- Monitor authoritative quantum resource estimates rather than assuming a fixed timeline.

## Mitigation and incident response

For organizations with legacy public-key dependencies, mitigation is migration: inventory uses of RSA, DH, and ECC, prioritize long-lived secrets, deploy hybrid schemes, and move to post-quantum algorithms as supported. If a key is suspected of being targeted by a future quantum adversary, treat recorded traffic as eventually exposed and plan credential rotation accordingly.

## Current relevance and practicality

Shor's algorithm is not practically executable against real keys today. Current quantum machines are far too small and noisy. The algorithm is mathematically correct and has been validated on tiny inputs, so the threat is real in the long term, but it is not a present attack vector.

Its significance is that it changes the complexity class of the problems underlying public-key cryptography. This is why it is considered a existential, long-term threat rather than a marginal improvement over classical factoring.

## Related attacks

- [[Quantum-Cryptanalysis]] gives the broader context.
- [[Grover-Algorithm]] is the other major quantum cryptanalytic algorithm.
- [[RSA-Factorization-Attacks]] and [[Weak-DH-Parameter-Attacks]] are the classical counterparts.
- [[Post-Quantum-Cryptography]] and [[Hybrid-Post-Quantum-Key-Exchange]] are the defenses.
- [[Lattice-Based-Cryptography]] underlies the main post-quantum standards.

## References

- Shor, P. W. "Algorithms for Quantum Computation: Discrete Logarithms and Factoring." FOCS 1994, 1994. https://doi.org/10.1109/SFCS.1994.365700. Accessed 2026-11-24.
- Shor, P. W. "Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer." SIAM Journal on Computing, 1997. https://doi.org/10.1137/S0097539795293172. Accessed 2026-11-24.
- Coppersmith, D. "An Exact Quantum Polynomial-Time Algorithm for Simon's Problem." Israel Symposium on Theory of Computing and Systems, 1997. https://doi.org/10.1109/ISTS.1997.609773. Accessed 2026-11-24.
- Gidney, C. and Ekerå, M. "How to factor 2048 bit RSA integers in 8 hours using 20 million noisy qubits." Quantum, 2021. https://doi.org/10.22331/q-2021-04-15-433. Accessed 2026-11-24.
- Nielsen, M. A. and Chuang, I. L. "Quantum Computation and Quantum Information." Cambridge University Press, 2010. https://www.cambridge.org/highereducation/books/quantum-computation-and-quantum-information/01E96B1107DCE614BBDE153B47A126C6. Accessed 2026-11-24.
- NIST. "FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard." 2024. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf. Accessed 2026-11-24.
