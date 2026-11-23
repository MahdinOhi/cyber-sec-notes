---
title: Grover Algorithm
aliases:
  - Grover's algorithm
  - Quantum search algorithm
tags:
  - cryptography
  - attacks
  - quantum
  - symmetric
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Grover Algorithm

> [!info]+ Key idea
>
> Grover's algorithm gives a quantum computer a quadratic speedup for searching an unstructured space. Instead of trying N possibilities one by one, it finds a marked item in about the square root of N steps. For cryptography this means brute-forcing a k-bit symmetric key takes about 2 to the k over 2 operations rather than 2 to the k, so key sizes must be doubled to keep the same security margin.

> [!note]+ Attack class
>
> This is a mathematical quantum algorithm, not an implementation bug. Unlike Shor's algorithm, it does not destroy an entire class of cryptography; it reduces security by half the exponent. Symmetric algorithms remain secure if keys are large enough.

## Definition and overview

Lov Grover published his search algorithm in 1996. It solves the problem of finding a marked item in an unsorted database of N items. Classically, this requires examining about N items in the worst case. Grover's algorithm does it in about the square root of N queries, using a quantum phenomenon called amplitude amplification.

The algorithm assumes the search can be expressed as an oracle: a quantum operation that can recognize the correct answer when it is presented in a superposition. It then repeatedly applies the oracle and a diffusion operator to amplify the probability of measuring the correct answer.

For cryptography, the "database" is the set of possible keys or preimages. Brute-forcing a k-bit key classically takes on the order of 2 to the k operations. Grover reduces this to about 2 to the k over 2. This is a real reduction but far less dramatic than Shor's polynomial-time factoring. A 128-bit key drops to roughly 64-bit effort, which is concerning; a 256-bit key drops to roughly 128-bit effort, which remains secure.

## History

Grover's algorithm was introduced in 1996 and quickly recognized as a general speedup for a wide range of search problems. It was shown to be optimal for unstructured search: no quantum algorithm can do better than a quadratic speedup for a black-box search problem.

In cryptography, the implication for symmetric key sizes was noted soon after. It contributed to recommendations that AES-256 be preferred for long-term security and that hash outputs be at least 256 bits to retain adequate preimage resistance in a post-quantum world.

Unlike Shor's algorithm, Grover's algorithm is relatively modest in its hardware demands per query, but it still requires a fault-tolerant quantum computer with enough qubits to represent the search space and the oracle. No current machine can apply it to real cryptographic key sizes.

## Target and affected systems

Grover's algorithm affects:

- Brute-force search over symmetric encryption keys, reducing the effective strength of AES and similar ciphers by half the exponent.
- Preimage search on cryptographic hashes, reducing preimage effort from 2 to the n to about 2 to the n over 2 for an n-bit output.
- Search over other unstructured spaces, such as password or token guessing, where the oracle can be evaluated coherently.

It does not break public-key systems the way Shor's algorithm does, and it does not affect the collision resistance of hashes as dramatically, because quantum collision algorithms give more limited improvements over the classical birthday bound.

## Conditions required for the attack

Grover's algorithm needs:

- A quantum computer able to hold a superposition over the search space, requiring roughly k qubits for a k-bit key space.
- An efficient quantum oracle that can test a candidate answer, meaning the encryption or hash function must be implementable as a quantum circuit.
- The ability to run about 2 to the k over 2 iterations coherently with low error.
- A way to verify a candidate once found, usually a known plaintext-ciphertext pair or a target hash.

No current hardware meets these conditions for real key sizes.

## Attacker capabilities and prerequisites

The attacker needs a fault-tolerant quantum computer and a known check for a correct answer, such as a plaintext-ciphertext pair. It does not need any secret material beyond that verification data.

The number of logical qubits needed is comparable to the key size plus working space, and the number of iterations is exponential in half the key size. For AES-128 that is about 2 to the 64 iterations, which remains an enormous number even with a quantum computer.

## Technical and mathematical foundation

Grover's algorithm works on an N-dimensional search space. It begins by creating an equal superposition over all N basis states:

\[
\ket{s} = \frac{1}{\sqrt{N}} \sum_{x=0}^{N-1} \ket{x}
\]

Each iteration has two steps. First, the oracle flips the sign of the amplitude of the marked state. Second, the diffusion operator inverts all amplitudes about their average, which amplifies the marked amplitude relative to the others. After about

\[
\frac{\pi}{4}\sqrt{N}
\]

iterations, the amplitude of the marked state is close to one, so a measurement returns it with high probability.

The intuition is that each iteration rotates the state vector a small fixed angle toward the marked state. Because the initial angle is about one over the square root of N, the number of rotations needed is proportional to the square root of N.

For a k-bit key, N equals 2 to the k, so the number of iterations is about 2 to the k over 2. This is the source of the "quadratic speedup" and the "halve the security bits" rule.

The algorithm is optimal for unstructured search, meaning a quadratic speedup is the best possible in the black-box model. This is why the defensive response is simply to use larger keys rather than to expect a better algorithm.

For hash functions, finding a preimage is an unstructured search over 2 to the n possible inputs, so Grover reduces it to about 2 to the n over 2. Collision finding is different because the birthday attack already gives a classical square-root speedup, and quantum collision algorithms improve this only by a smaller factor, roughly to 2 to the n over 3 in some constructions.

## Attack mechanism

The mechanism is repeated amplitude amplification.

```mermaid
flowchart TD
    A["Create uniform superposition over all candidates"] --> B["Oracle flips marked state amplitude"]
    B --> C["Diffusion operator amplifies marked amplitude"]
    C --> D{"Enough iterations?"}
    D -->|"no"| B
    D -->|"yes"| E["Measure to obtain candidate key"]
    E --> F["Verify against known plaintext or hash"]
```

The loop is the core of the algorithm. Each pass increases the probability that a measurement yields the correct answer.

## Step-by-step conceptual demonstration

Conceptual demonstration of the search process:

1. Suppose a toy search space of 8 candidates, so N equals 8 and the square root is about 3.
2. Initialize a uniform superposition over all 8 candidates.
3. Apply the oracle, which flips the amplitude of the marked candidate.
4. Apply the diffusion operator, which reflects amplitudes about their average, increasing the marked amplitude.
5. Repeat about 3 times.
6. Measure the state. With high probability the result is the marked candidate.
7. Classically, finding the marked candidate would require trying about 8 candidates; Grover uses about 3 queries.

For a local educational lab, use a quantum simulator such as Qiskit to run Grover's algorithm on a small search space and observe that the marked state's measurement probability rises after the expected number of iterations. Use only toy inputs and clearly label the demonstration educational. No real cipher or key should be used.

## Impact

- Reduction of symmetric key strength by half the exponent: AES-128 to about 64-bit effort, AES-256 to about 128-bit effort.
- Reduction of hash preimage resistance by half the exponent, making 256-bit hashes the safer choice for post-quantum security.
- Weakening of password and token guessing where the search is unstructured and the oracle can be evaluated.
- Need to update symmetric key size recommendations, though existing 256-bit algorithms remain secure.

The impact is manageable through larger parameters, unlike the impact of Shor's algorithm.

## Detection

As with other quantum attacks, there is no network signature. Readiness consists of auditing symmetric key and hash sizes, preferring AES-256 and SHA-256 or larger for long-lived security, and tracking quantum hardware progress.

## Prevention

- Prefer AES-256 over AES-128 for long-term symmetric security.
- Use hash functions with at least 256-bit outputs when preimage resistance matters in a post-quantum setting.
- Use full-entropy keys and tokens so that brute force is a genuine unstructured search and no shortcut exists.
- Combine quantum-resistant public-key algorithms with strong symmetric parameters in hybrid protocols.
- Design for crypto-agility so key sizes and algorithms can be updated.

## Mitigation and incident response

For systems using 128-bit symmetric keys or shorter hashes, plan a migration to larger parameters. For most deployed AES-256 and SHA-256 systems, no change is needed. Monitor standards guidance for updated key-size recommendations as quantum hardware develops.

## Current relevance and practicality

Grover's algorithm is not practically executable against real cryptographic keys today. The hardware requirements are substantial, and even with a quantum computer the remaining effort for a 256-bit key is astronomically large. The practical takeaway is defensive: use symmetric keys and hash outputs of adequate size, and the algorithm ceases to be a concern.

Grover is important because it is a general speedup that affects all symmetric cryptography, but it does not justify abandoning symmetric algorithms. It complements the more severe threat from [[Shor-Algorithm]] described in [[Quantum-Cryptanalysis]].

## Related attacks

- [[Shor-Algorithm]] is the polynomial-time algorithm that breaks public-key cryptography.
- [[Quantum-Cryptanalysis]] gives the broader context.
- [[Brute-Force-Attacks-Crypto]] is the classical search that Grover speeds up.
- [[Hash-Length-and-Security]] covers hash output sizes relevant to preimage resistance.
- [[Post-Quantum-Cryptography]] covers the defensive algorithms and parameter choices.

## References

- Grover, L. K. "A Fast Quantum Mechanical Algorithm for Database Search." STOC 1996, 1996. https://doi.org/10.1145/237814.237866. Accessed 2026-11-24.
- Bennett, C. H. et al. "Strengths and Weaknesses of Quantum Computing." SIAM Journal on Computing, 1997. https://doi.org/10.1137/S0097539795288490. Accessed 2026-11-24.
- Nielsen, M. A. and Chuang, I. L. "Quantum Computation and Quantum Information." Cambridge University Press, 2010. https://www.cambridge.org/highereducation/books/quantum-computation-and-quantum-information/01E96B1107DCE614BBDE153B47A126C6. Accessed 2026-11-24.
- NIST. "SP 800-57 Part 1 Revision 5: Recommendation for Key Management." 2020. https://doi.org/10.6028/NIST.SP.800-57pt1r5. Accessed 2026-11-24.
- Bernstein, D. J. "Cost-based analysis of post-quantum security." IACR Cryptology ePrint Archive, Report 2017/1310, 2017. https://eprint.iacr.org/2017/1310. Accessed 2026-11-24.
