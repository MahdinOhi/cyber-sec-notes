---
title: Lattice-Based Cryptography
aliases:
  - Lattice Cryptography
  - LWE Cryptography
tags:
  - cryptography
  - post-quantum
  - lattices
  - mathematics
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lattice-Based Cryptography

> [!info]+ Key idea
>
> Lattice-based cryptography builds encryption and signatures on the difficulty of solving problems in high-dimensional repeating grids of points, especially Learning with Errors and its module variants. These problems have worst-case hardness reductions, resist known quantum attacks, and underlie the NIST standards ML-KEM and ML-DSA.

## Introduction

A lattice is an infinite, regularly repeating arrangement of points in $n$-dimensional space. The simplest example is the set of all integer coordinates in $\mathbb{R}^n$, but lattices can be tilted and stretched by choosing different generating vectors. Cryptography became interested in lattices because some lattice problems appear to remain hard even for quantum computers, in contrast to factoring and discrete logarithms, which Shor's algorithm breaks. See [[Quantum-Computing-and-Cryptography]] and [[Post-Quantum-Cryptography]] for the threat model.

Lattice cryptography began with Ajtai's 1996 worst-case to average-case reduction, which showed that solving a randomly generated instance of a certain lattice problem is at least as hard as solving the hardest instances of a related problem. Regev's Learning with Errors problem in 2005 made this practical, and the ring and module variants introduced shortly afterward made it fast enough for real protocols. The two NIST standards finalized in 2024, [[ML-KEM]] based on FIPS 203 and [[ML-DSA]] based on FIPS 204, are both module-lattice schemes.

This note explains the concepts at a level sufficient to understand those standards without requiring a full treatment of lattice reduction theory.

## Lattices and hard problems

### Definition of a lattice

Given $n$ linearly independent basis vectors $b_1, \dots, b_n$ in $\mathbb{R}^n$, the lattice they generate is the set of all integer combinations:

\[
L = \left\{ z_1 b_1 + z_2 b_2 + \cdots + z_n b_n \;:\; z_i \in \mathbb{Z} \right\}.
\]

The vectors $b_i$ form a basis, and $n$ is the dimension or rank. The same lattice has infinitely many bases. Some bases consist of short, nearly perpendicular vectors and are easy to work with; others consist of long, skewed vectors that hide the structure. Finding a short basis from a bad basis is the computational core of lattice cryptography.

A useful mental picture is a two-dimensional grid of dots. The point nearest to a given off-grid location is easy to find when the grid is drawn with perpendicular axes. If the grid is drawn using long, almost parallel basis vectors, the same question becomes surprisingly hard as the dimension grows.

### Shortest Vector Problem and Closest Vector Problem

Two classical lattice problems define the difficulty.

The Shortest Vector Problem, SVP, asks for the shortest nonzero vector in a lattice. Formally, find $v \in L$, $v \ne 0$, minimizing the Euclidean norm $\|v\|$. The norm of a vector $v = (v_1, \dots, v_n)$ is

\[
\|v\| = \sqrt{v_1^2 + v_2^2 + \cdots + v_n^2}.
\]

The Closest Vector Problem, CVP, asks for the lattice point nearest to a given target vector $t$ that is not in the lattice. These problems are believed to be hard in high dimensions. The best known algorithms, such as LLL and BKZ lattice reduction, run in time exponential in the dimension, though the constants matter a great deal in practice.

Cryptography relies on approximate versions of these problems. The gap between the shortest vector and what is easy to find is called the approximation factor. Larger gaps make the problem easier, so parameter choices must leave a sufficient gap.

## Learning with Errors

### The problem statement

Learning with Errors, abbreviated LWE, was introduced by Oded Regev in 2005. Let $q$ be a modulus, $n$ a dimension, and $s \in \mathbb{Z}_q^n$ a secret vector. An LWE sample consists of a random vector $a \in \mathbb{Z}_q^n$ together with a value

\[
b \equiv \langle a, s \rangle + e \pmod q.
\]

Here $\langle a, s \rangle = a_1 s_1 + \cdots + a_n s_n$ is the inner product computed modulo $q$, and $e$ is a small random error drawn from an error distribution $\chi$, typically centered around zero with small magnitude. An attacker is given many pairs $(a, b)$ and must recover $s$.

Without the error, recovering $s$ is easy linear algebra: with $n$ independent samples, Gaussian elimination over $\mathbb{Z}_q$ solves the system exactly. The error is what makes the problem hard. Each equation is slightly wrong, so linear algebra produces a wrong answer, and finding the small correction is equivalent to a lattice problem.

### A deliberately tiny worked example

Let $n = 2$, $q = 17$, and let the secret be $s = (3, 4)$. Let errors be drawn from $\{-1, 0, 1\}$. Take two random vectors $a_1 = (5, 2)$ and $a_2 = (7, 9)$.

For $a_1$, the noiseless inner product is

\[
\langle a_1, s \rangle = 5 \cdot 3 + 2 \cdot 4 = 15 + 8 = 23 \equiv 6 \pmod{17}.
\]

With error $e_1 = 1$, the observed value is $b_1 = 7$, giving the sample $(5, 2, 7)$.

For $a_2$,

\[
\langle a_2, s \rangle = 7 \cdot 3 + 9 \cdot 4 = 21 + 36 = 57 \equiv 6 \pmod{17}.
\]

With error $e_2 = -1$, the observed value is $b_2 = 5$, giving the sample $(7, 9, 5)$.

If the errors had been zero, the two equations $5s_1 + 2s_2 \equiv 6$ and $7s_1 + 9s_2 \equiv 6$ would determine $s = (3, 4)$ exactly. With the errors, solving the linear system yields an incorrect vector. The attacker must instead search for a small error vector $e$ that makes $b - e$ consistent with some short secret. In two dimensions this is trivial, which is why the example is educational only. In dimensions of several hundred, with carefully chosen $q$ and error distribution, the best known classical and quantum algorithms require infeasible work.

### Why LWE is attractive

Regev proved a reduction showing that solving LWE on average is at least as hard as solving certain worst-case lattice problems approximately. This is a much stronger foundation than most pre-quantum public-key assumptions, where hardness is asserted for a specific generated instance without a worst-case guarantee. The reduction is not a proof that LWE is hard in an absolute sense, but it means that breaking LWE would imply a major breakthrough in lattice algorithms.

## From LWE to ring and module lattices

Plain LWE is secure but inefficient. A public key containing $n$ vectors of $n$ numbers each has size proportional to $n^2$, which becomes large at secure dimensions.

### Ring-LWE

Ring-LWE replaces vectors with elements of a polynomial ring. Let

\[
R = \mathbb{Z}[x]/(x^n + 1),
\]

the ring of polynomials with integer coefficients modulo $x^n + 1$, where $n$ is usually a power of two. Reducing modulo $x^n + 1$ means that $x^n \equiv -1$, so products wrap around with a sign change. Working modulo a prime $q$ gives

\[
R_q = \mathbb{Z}_q[x]/(x^n + 1).
\]

An element of $R_q$ is a polynomial with $n$ coefficients, each in $\mathbb{Z}_q$. Multiplication of two elements can be done efficiently using the Number Theoretic Transform, essentially a fast Fourier transform over a finite field, in $O(n \log n)$ operations. The LWE relation becomes

\[
b \equiv a \cdot s + e \in R_q,
\]

where $a$, $s$, and $e$ are polynomials and the error polynomial has small coefficients. This compacts the key from $n^2$ coefficients to $n$ coefficients.

Ring-LWE introduced an extra structural assumption: the ring itself must not leak information. Some attacks exploit specific rings or small embeddings, so parameter selection is delicate.

### Module-LWE

Module-LWE is a compromise between plain LWE and Ring-LWE. Instead of single ring elements, it uses vectors of ring elements. Let $k$ be a small integer and work in $R_q^k$, which is a module over $R_q$. A module is like a vector space where the scalars come from a ring rather than a field. The secret is a vector $\mathbf{s} \in R_q^k$, the public value is a matrix $A$ over $R_q$, and samples satisfy

\[
\mathbf{b} \equiv A \mathbf{s} + \mathbf{e} \pmod q,
\]

where $\mathbf{e}$ is a vector of small-error polynomials.

Setting $k = 1$ gives Ring-LWE, and letting $n = 1$ and using many independent coefficients approaches plain LWE. Intermediate values such as $k = 2$, $3$, or $4$ give a good balance: enough structure for efficiency, but less algebraic structure than a single ring, which improves confidence in the hardness. This is exactly the design chosen by FIPS 203 for [[ML-KEM]] and FIPS 204 for [[ML-DSA]], where the parameter $k$ selects the security level.

### The Module-SIS problem

Signatures need a different but related assumption. The Short Integer Solution problem, SIS, asks for a short nonzero vector $\mathbf{z}$ satisfying $A\mathbf{z} \equiv 0 \pmod q$ for a random matrix $A$. The module version, Module-SIS, asks for short vectors of ring elements satisfying the same relation. ML-DSA's security relies on Module-SIS and Module-LWE together: the former prevents forging short signatures, and the latter hides the secret.

## Where rejection sampling appears

Lattice signatures such as ML-DSA use the Fiat-Shamir transform with aborts, also called rejection sampling. The goal is to prevent a signature from leaking information about the secret through the statistical distribution of its values.

The basic pattern is as follows. The signer samples a random masking vector $\mathbf{y}$ from a small distribution, computes a commitment $\mathbf{w} = A\mathbf{y}$, and derives a challenge $c$ by hashing the message together with $\mathbf{w}$. The candidate response is

\[
\mathbf{z} = \mathbf{y} + c\,\mathbf{s}_1,
\]

where $\mathbf{s}_1$ is part of the secret key. The distribution of $\mathbf{z}$ depends on the secret through the term $c\mathbf{s}_1$, so publishing it directly would leak information over many signatures.

The fix is rejection sampling. If $\mathbf{z}$ is too large, or if certain rounding "hints" exceed a bound, the signer discards the candidate and starts over with a fresh $\mathbf{y}$. Parameters are chosen so that the accepted $\mathbf{z}$ follows a distribution independent of the secret. The probability of acceptance is modest, often around one in four to one in eight depending on the parameter set, so signing is slower than verification but still fast in practice. A small "hint" vector is included in the signature so the verifier can reconstruct the same rounded commitment from $\mathbf{z}$ and the challenge. The full algorithm is described in [[ML-DSA]].

## Algorithms built on lattices

| Algorithm | Function | Lattice assumption | Status |
|---|---|---|---|
| ML-KEM | Key encapsulation | Module-LWE | NIST FIPS 203, finalized 2024 |
| ML-DSA | Digital signature | Module-LWE and Module-SIS | NIST FIPS 204, finalized 2024 |
| Falcon | Digital signature | NTRU lattices | Selected by NIST, not a FIPS standard |
| NTRU | Encryption or KEM | NTRU lattice problems | Standardized in IEEE 1363.1, not a NIST FIPS |
| FrodoKEM | Key encapsulation | Plain LWE | Research and standardization efforts, not a NIST FIPS |

The distinction between a NIST-selected algorithm and a finalized FIPS standard matters. Falcon was selected for standardization but no FIPS has been published for it as of November 2026. Do not describe it as a NIST standard in the same sense as ML-KEM or ML-DSA.

## Security and implementation considerations

Lattice schemes have strong theoretical foundations but demanding implementations.

- Noise management: errors must be large enough for hardness and small enough for correct decryption or signature acceptance. Decryption failures can leak information, so FIPS 203 specifies implicit rejection behavior on failure.
- Side channels: operations involving secret polynomials must be constant time. Secret-dependent branching or memory access can leak key material, as in [[Cache-Attacks]] and [[Timing-Attacks]].
- Fault attacks: skipping a rejection check or perturbing a computation can expose the secret. Implementations should verify internal consistency where feasible.
- Randomness: masking vectors and errors must come from a cryptographically secure generator. See [[Secure-Random-Number-Generation]].
- Parameter discipline: never modify parameters informally. Small changes can destroy the worst-case reduction or the correctness bounds. Use the exact sets from the standard.

## Relationship to other notes

The next three notes apply these ideas: [[ML-KEM]] is the KEM from FIPS 203, [[ML-DSA]] is the signature scheme from FIPS 204, and [[Hybrid-Post-Quantum-Key-Exchange]] explains how lattice KEMs are deployed alongside classical key exchange. The quantum threat is in [[Quantum-Computing-and-Cryptography]], and the broader family picture is in [[Post-Quantum-Cryptography]]. Mathematical prerequisites include [[Finite-Fields]], [[Polynomials-over-Finite-Fields]], [[Groups]], and [[Rings]].

## Worst-case reductions and lattice reduction

The reason lattice cryptography is taken seriously is not that lattice problems are obviously hard, but that there are reductions linking average-case instances to worst-case ones. Ajtai's 1996 result showed that finding short vectors in random lattices is at least as hard as solving the shortest vector problem in every lattice of a certain class. Regev extended this to LWE, showing that an efficient LWE solver would yield an efficient quantum algorithm for worst-case lattice problems. Later work removed the need for a quantum algorithm in several reductions, strengthening the foundation.

A reduction of this kind is different from the assumption behind factoring. For RSA, hardness is asserted for numbers generated in a particular way; there is no theorem saying that breaking one RSA modulus breaks all factoring. For LWE, breaking a random instance would imply a breakthrough for all instances of a related worst-case problem. This does not prove LWE is hard in an absolute sense, since the worst-case problem might itself be easy, but it removes a whole class of worries about weak special cases.

The main tool for attacking lattices is lattice reduction. The LLL algorithm finds relatively short vectors in polynomial time, and the BKZ family gives stronger results at exponential cost that grows with the block size. Concrete security estimates model the best known reduction attack and compare its cost to the target security level. These estimates are refined as algorithms improve, which is why parameter choices include a security margin.

## From LWE to usable primitives

Regev's original encryption scheme was elegant but inefficient. The trapdoor construction of Gentry, Peikert, and Vaikuntanathan showed how to generate a lattice with a hidden short basis, enabling signatures and identity-based encryption. Lyubashevsky and colleagues introduced Ring-LWE with its compact polynomial representation, and the module variant was developed to balance efficiency against algebraic structure.

Each step traded some structure for speed:

- Plain LWE has minimal extra structure and large keys.
- Ring-LWE compresses keys to $n$ coefficients but relies on properties of a specific ring.
- Module-LWE keeps a small matrix of ring elements, retaining most of the efficiency while reducing the reliance on any single ring's structure.

The standardized algorithms sit at the module end of this spectrum. [[ML-KEM]] uses Module-LWE with a matrix seed expanded by SHAKE128, and [[ML-DSA]] adds Module-SIS for signatures. Falcon, which was selected by NIST but has no final FIPS, uses NTRU lattices and trapdoor sampling instead.

```mermaid
flowchart TD
    A["Choose modulus q dimension n and error distribution"] --> B["Sample secret s and error e"]
    B --> C["Generate random vector a and compute b as inner product of a and s plus e"]
    C --> D["Publish pairs a and b while keeping s secret"]
    D --> E["Attacker must recover s despite small errors"]
    E --> F["Best attacks reduce to lattice problems"]
```

The diagram shows the sample-generation pipeline. The error is the only difference from a solvable linear system, but it is the difference that makes the problem hard.

## References

- [On Lattices, Learning with Errors, Random Linear Codes, and Cryptography](https://doi.org/10.1145/1060590.1060603) — Oded Regev, STOC 2005. Accessed 2026-11-24.
- [Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://doi.org/10.6028/NIST.FIPS.203) — NIST, FIPS 203, 13 August 2024. Accessed 2026-11-24.
- [Module-Lattice-Based Digital Signature Standard](https://doi.org/10.6028/NIST.FIPS.204) — NIST, FIPS 204, 13 August 2024. Accessed 2026-11-24.
- [A Decade of Lattice Cryptography](https://doi.org/10.1561/0400000075) — Chris Peikert, Foundations and Trends in Theoretical Computer Science, vol. 10, no. 4, 2016. Accessed 2026-11-24.
- [A Modular Analysis of the Fujisaki-Okamoto Transformation](https://doi.org/10.1007/978-3-319-70500-2_12) — Dennis Hofheinz, Kathrin Hövelmanns, and Eike Kiltz, TCC 2017. Accessed 2026-11-24.
- [CRYSTALS-Kyber: A CCA-Secure Module-Lattice-Based KEM](https://doi.org/10.1109/EuroSP.2018.00032) — Joppe Bos, Léo Ducas, Eike Kiltz, and others, IEEE European Symposium on Security and Privacy, 2018. Accessed 2026-11-24.
- [CRYSTALS-Dilithium: A Lattice-Based Digital Signature Scheme](https://doi.org/10.1007/s10623-017-0467-9) — Léo Ducas and others, Designs, Codes and Cryptography, 2018. Accessed 2026-11-24.
