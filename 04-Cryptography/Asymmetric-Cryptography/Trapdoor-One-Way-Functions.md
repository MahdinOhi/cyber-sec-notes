---
title: Trapdoor One-Way Functions
aliases:
  - Trapdoor Function
  - One-Way Function
tags:
  - cryptography
  - asymmetric
  - mathematics
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Trapdoor One-Way Functions

> [!info]+ Key idea
>
> A one-way function is easy to evaluate but infeasible to invert. A trapdoor one-way function is easy to invert if you possess extra secret information, called the trapdoor. This single idea is the engine of public-key cryptography: the trapdoor is the private key.

## From one-way functions to trapdoors

Imagine a function $f$ with two properties. Given an input $x$, computing $f(x)$ is easy. Given only the output $y = f(x)$, finding any $x$ such that $f(x) = y$ is infeasible for any realistic amount of computation. Such a function is called one-way.

A one-way function by itself is useful for things like password hashing, where no one should be able to reverse the stored value. Public-key cryptography needs something more. It needs a function that is hard to invert for ordinary users but easy to invert for one party who knows a secret. That secret is the trapdoor, and the function is a trapdoor one-way function.

More formally, a trapdoor one-way function is a family of functions $f_k$ indexed by a key $k$, with three properties:

- Easy to compute: given the index $k$ and input $x$, computing $y = f_k(x)$ is efficient.
- Hard to invert without the trapdoor: given $k$ and $y$, finding $x$ is infeasible for any efficient algorithm that does not know the trapdoor $t$.
- Easy to invert with the trapdoor: given $k$, $y$, and $t$, recovering $x$ is efficient.

The key pair maps directly onto this definition. The public key is the index $k$ that anyone can use to evaluate the function. The private key contains the trapdoor $t$ that makes inversion easy. Encryption is evaluation of the function; decryption is inversion with the trapdoor. Signature schemes use the reverse arrangement: the private-key holder computes something that is hard to forge and anyone can check.

> [!important]+ Existence is an assumption
>
> It is not known whether one-way functions exist as a matter of mathematical proof. Their existence would imply that the complexity classes P and NP are not equal, an unsolved problem. Cryptography proceeds on the empirical belief that certain concrete functions are one-way because decades of effort have failed to invert them efficiently.

## What "easy" and "hard" mean

The words easy and hard refer to computational complexity measured against the size of the input in bits. Easy means polynomial time: the number of steps grows at most as some fixed power of the input length. Hard means that the best known algorithm grows faster than any polynomial, for example exponentially or sub-exponentially.

A second ingredient is the notion of negligible probability. A function $\mu(n)$ is negligible if it shrinks faster than the reciprocal of any polynomial: for every polynomial $p$, $\mu(n) < 1/p(n)$ for all sufficiently large $n$. Security definitions for cryptographic schemes require that an efficient attacker's success probability be negligible. This lets us speak precisely about infeasibility rather than using vague language.

These definitions matter when evaluating a candidate trapdoor function. It is not enough that no inversion method is known today. A good candidate has withstood sustained public analysis, has a clear relationship to a well-studied hard problem, and has parameter sizes that keep known attacks far out of reach.

## Candidate constructions

Several concrete functions are widely believed to have one-way or trapdoor properties.

### Multiplication and factoring

The function $f(p, q) = pq$ is easy to compute: multiplying two large primes is fast. Given only the product $n = pq$, recovering $p$ and $q$ is the integer factorization problem. Factoring a 2048-bit semiprime is infeasible with current classical algorithms.

Multiplication alone is not quite a trapdoor function in the sense needed for encryption, because the output is just the public modulus. RSA upgrades it by adding an exponentiation step: the function $f(m) = m^e \bmod n$ is easy to compute with the public key, and inversion with the trapdoor $d$ is fast because $(m^e)^d \equiv m \pmod n$. Without $d$, inversion appears to require factoring $n$. See [[Introduction-to-RSA]] and [[RSA-Mathematical-Foundations]].

### Modular exponentiation and discrete logarithms

The function $f(x) = g^x \bmod p$ is easy to compute with fast modular exponentiation. Given $g$, $p$, and $y = g^x \bmod p$, finding $x$ is the discrete logarithm problem. For a large prime $p$ chosen so that $p-1$ has a large prime factor, this is believed to be hard. Diffie-Hellman key agreement builds security on this function; see [[Diffie-Hellman-Key-Exchange]].

There is no efficient trapdoor for the discrete logarithm in the basic form, which is why this family is used for key agreement and signatures rather than for encryption with a published trapdoor.

### Elliptic-curve point multiplication

On an elliptic curve, computing $Q = xP$ from a secret integer $x$ and a public point $P$ is efficient, while recovering $x$ from $P$ and $Q$ is the elliptic-curve discrete logarithm problem. This is believed to be harder per bit than the finite-field version, which is why elliptic-curve keys are much smaller. See [[Elliptic-Curve-Mathematics]] and [[ECDLP]].

### Lattice problems

Lattice-based cryptography relies on problems such as learning with errors, where a small amount of noise makes a system of linear equations hard to solve. The trapdoor is a short basis of the lattice that allows the noise to be removed efficiently. These constructions underpin the NIST post-quantum standards FIPS 203 and FIPS 204. See [[Lattice-Based-Cryptography]].

## How the trapdoor is used in encryption

A public-key encryption scheme can be sketched at the level of the trapdoor function. Key generation chooses an instance of the function together with its trapdoor, publishing the instance as the public key and keeping the trapdoor as the private key.

To encrypt a message $m$, the sender applies the public function. For textbook RSA this is $c = m^e \bmod n$. To decrypt, the receiver applies the trapdoor: $m = c^d \bmod n$. The trapdoor makes inversion fast; without it, inversion appears to require solving the hard problem.

Raw trapdoor functions are not, by themselves, secure encryption. RSA without padding is deterministic and multiplicative, which leads to serious weaknesses: identical messages produce identical ciphertexts, and an attacker can multiply ciphertexts to create a valid ciphertext of a product of messages. Secure schemes wrap the trapdoor function in a padding layer such as OAEP, which adds randomness and structure. See [[RSA-Padding]] and [[RSA-OAEP]].

The same holds for signatures. Applying the trapdoor to a hash of a message produces a signature, and applying the public function verifies it. Without careful encoding, signatures can be forged by exploiting the algebraic structure; PSS and PKCS #1 v1.5 signature encoding exist to prevent this. See [[RSA-PSS]] and [[RSA-Digital-Signatures]].

## The relationship to P versus NP

One-way functions are closely connected to complexity theory. If P = NP, then every problem whose solution can be checked efficiently can also be solved efficiently, and one-way functions cannot exist. Conversely, the existence of one-way functions implies P is not equal to NP. Since the P versus NP question remains open, the existence of one-way functions is also unproven.

This is a theoretical caveat, not a practical reason to doubt modern cryptography. Cryptographic hardness assumptions are concrete statements about specific problems. Factoring a 2048-bit RSA modulus has resisted the best efforts of researchers for decades; that empirical record is what justifies its use, even without a formal proof that factoring is inherently hard.

## One-way functions versus one-way permutations

A one-way function need not be one-to-one. Many inputs may map to the same output, and an inverter only needs to find any valid preimage. A one-way permutation is a one-way function that is also a bijection on its domain: every output has exactly one preimage.

RSA exponentiation with a valid key is a permutation on the set $\{0, 1, \ldots, n-1\}$ because $e$ is coprime to $\lambda(n)$, so raising to the power $e$ has an inverse. Hash functions used for password storage are one-way functions but not permutations, because their output space is smaller than the space of possible inputs. The distinction matters for security proofs: some constructions require a permutation, while others only require a one-way function.

## Hardness assumptions and reductions

Cryptographers distinguish several kinds of assumption:

- A hard problem assumption, such as "factoring random 2048-bit semiprimes is infeasible".
- A reduction, showing that if an attacker can break the scheme then the hard problem can be solved. RSA-OAEP has a reduction to the RSA problem in the random oracle model, discussed in RFC 8017.
- A security model, such as chosen-plaintext or adaptive chosen-ciphertext attack, specifying what powers the attacker has. See [[Chosen-Ciphertext-Attacks]].

A proof of security is always conditional on the assumption and the model. It is still extremely valuable: it tells us that breaking the scheme requires breaking the underlying problem rather than exploiting a design flaw. Padding-oracle attacks historically succeeded not because factoring became easy but because implementations deviated from the secure construction by leaking information about decoding failures.

## Trapdoors in key establishment

Not every public-key application uses a trapdoor in the same way. In Diffie-Hellman, each party has a private exponent that acts like a trapdoor for its own public value, but there is no trapdoor that lets anyone invert the other party's public value. Both parties compute the same shared secret because exponentiation commutes:

$$
K = B^a \bmod p = A^b \bmod p,
$$

where $A = g^a \bmod p$ and $B = g^b \bmod p$. The security comes from the difficulty of computing $g^{ab}$ from $g^a$ and $g^b$ without either private exponent. This is the computational Diffie-Hellman problem, related to but not identical to the discrete logarithm problem. See [[Key-Exchange]] and [[Diffie-Hellman-Key-Exchange]].

Key encapsulation mechanisms, including RSA-KEM and the post-quantum ML-KEM, use a related pattern: encapsulate a random secret under a public key so that only the private-key holder can recover it, then derive a symmetric key from the secret. See [[Key-Encapsulation]].

## Where the trapdoor lives in real systems

The trapdoor is the private key, so the security of the entire construction depends on keeping it secret and on generating it correctly. If a random number generator is weak and two RSA moduli share a prime, an attacker can factor both with a single gcd computation. If the trapdoor is stored unencrypted on a disk, the mathematics becomes irrelevant. Implementation and operational failures are a far more common cause of real-world breaks than progress in factoring. See [[RSA-Attacks]] and [[RSA-Implementation-Mistakes]].

Hardware security modules take this principle to its conclusion: the trapdoor is generated inside the device and is never exported, so even an attacker who compromises the host software cannot copy the private key. Signing requests are sent in and signatures come out, but the secret never crosses the boundary.

## Summary

A trapdoor one-way function is easy to compute, hard to invert without secret information, and easy to invert with it. The public key is the function instance, and the private key is the trapdoor. Candidate constructions rely on factoring, discrete logarithms, elliptic-curve discrete logarithms, and lattice problems. Raw trapdoor functions are not secure schemes; padding and careful protocol design are required. The existence of one-way functions is an unproven assumption tied to P versus NP, but the empirical record of specific candidates justifies their use. The next notes apply these ideas to concrete mechanisms, beginning with [[Public-Key-Encryption]].

## References

- [New Directions in Cryptography](https://ieeexplore.ieee.org/document/1055638) — Whitfield Diffie and Martin Hellman, IEEE Transactions on Information Theory, 22(6), 1976. Accessed 2026-11-24.
- [A Method for Obtaining Digital Signatures and Public-Key Cryptosystems](https://dl.acm.org/doi/10.1145/359340.359342) — Ron Rivest, Adi Shamir, and Leonard Adleman, Communications of the ACM, 21(2), 1978. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 2 and Chapter 8](https://cacr.uwaterloo.ca/hac/) — Alfred Menezes, Paul van Oorschot, and Scott Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [RFC 8017: PKCS #1 RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — K. Moriarty et al., IETF, 2016. Accessed 2026-11-24.
- [FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://csrc.nist.gov/pubs/fips/203/final) — National Institute of Standards and Technology, 2024. Accessed 2026-11-24.
- [Computational Complexity: A Modern Approach](https://theoryofcomputing.org/) — Sanjeev Arora and Boaz Barak, Cambridge University Press, 2009. Accessed 2026-11-24.
