---
title: RSA Factorization Attacks
aliases:
  - Factoring RSA modulus
  - RSA factorization
tags:
  - cryptography
  - attacks
  - RSA
  - mathematics
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# RSA Factorization Attacks

> [!info]+ Key idea
>
> RSA's security rests on the difficulty of factoring the public modulus n into its secret prime factors p and q. A factorization attack recovers those primes, from which the private exponent d is computed directly. This is a mathematical attack on the core assumption of RSA, not an implementation bug.

> [!note]+ Attack class
>
> This is a mathematical attack. It targets the hardness assumption itself. Against properly generated 2048-bit or larger moduli it is not practical with known classical algorithms; against small, poorly generated, or special-form moduli it can be easy.

## Definition and overview

In RSA, a public modulus n is the product of two large primes p and q. The public exponent e and private exponent d are related modulo the totient of n, which is computed from p and q. Anyone who knows p and q can compute d and decrypt all messages or forge all signatures. A factorization attack is any method that recovers p and q from n.

Factoring is not known to be hard in a proof sense; it is hard because no efficient classical algorithm is known. This is an important distinction. RSA relies on a computational assumption, not on a proven impossibility. Advances in algorithms or computing power can erode it, which is why key sizes are increased over time.

Factoring attacks divide into two groups. General-purpose methods work on any modulus but have sub-exponential running time, meaning they are faster than brute force but still infeasible for large keys. Special-purpose methods exploit weaknesses in how a particular modulus was generated, such as primes that are too close together or primes with smooth p minus one. The foundational RSA material is in [[Introduction-to-RSA]] and [[RSA-Mathematical-Foundations]].

## History

Factoring has been studied for centuries, but it became a central practical concern with the publication of RSA in 1977. The challenge of factoring RSA numbers drove major algorithmic progress.

Key milestones include Pollard's rho method in 1975, Pollard's p minus one method in 1974, the quadratic sieve in the 1980s, and the number field sieve in the late 1980s. The General Number Field Sieve, or GNFS, became the fastest known general-purpose method for large integers.

Progress can be measured by records. RSA-129, a 425-bit number, was factored in 1994. RSA-768, a 768-bit number, was factored in 2009 by a large academic collaboration using GNFS. As of 2026, no 1024-bit RSA modulus has been publicly factored, but the extrapolation from 768 bits leads most experts to treat 1024-bit RSA as insecure against well-resourced adversaries. RSA-2048 remains far out of reach of classical algorithms.

This history is the main reason standards bodies moved from 1024-bit to 2048-bit RSA as the minimum, with 3072-bit recommended for longer-term 128-bit security.

## Target and affected systems

The target is the RSA modulus and everything that depends on its secrecy:

- RSA encryption and key transport, where factoring reveals the plaintext of recorded ciphertexts.
- RSA digital signatures, where factoring allows forgery of any signed message.
- TLS RSA key exchange, where factoring the server key decrypts all recorded sessions that used it.
- Code-signing and certificate authority keys, where factoring enables fraudulent signatures and certificates.
- Any system that derives security from the hardness of factoring, including some variants of Rabin and Paillier.

Systems using elliptic-curve cryptography are not affected by factoring attacks, because their hardness assumption is the discrete logarithm problem on curves. They are affected by Shor's algorithm on a large quantum computer instead, as described in [[Shor-Algorithm]].

## Conditions required for the attack

The conditions depend on the method:

- General methods such as GNFS work on any modulus but need enormous computational resources that grow with the bit length.
- Special methods need a weakness in key generation: primes close together for Fermat's method, a smooth p minus one for Pollard's method, small private exponent for Wiener's attack, or partial key exposure for Coppersmith's method.
- Small moduli can be factored with modest resources; 512-bit and smaller moduli are easily factored today.

The practical condition is therefore the size and quality of the modulus. A 2048-bit modulus generated with a good random source and distinct random primes presents no known exploitable weakness to classical factoring.

## Attacker capabilities and prerequisites

For small or weak moduli, the attacker needs only commodity hardware and open-source mathematical software such as SageMath, GMP, or a computer algebra system. Special-purpose methods can be run on a laptop.

For a 1024-bit modulus, the attacker would need resources comparable to a large research project, which places it within reach of nation-state-level adversaries but not ordinary attackers. For 2048 bits, no known classical attacker has sufficient resources.

The attacker only needs the public modulus and public exponent, both of which are public by definition. No network access to a victim is required for the factoring itself; recorded ciphertexts can be decrypted offline once p and q are known.

## Technical and mathematical foundation

The RSA relationship is that the public exponent e and private exponent d satisfy

\[
e \cdot d \equiv 1 \pmod{\varphi(n)}
\]

where the Euler totient for a two-prime modulus is

\[
\varphi(n) = (p-1)(q-1)
\]

Computing phi of n requires knowing p and q. Factoring n gives them, and then d is computed with the extended Euclidean algorithm as the inverse of e modulo phi of n.

A small educational example makes this concrete. Let p equal 61 and q equal 53, both insecurely tiny. Then n equals 3233 and phi of n equals 60 times 52, which is 3120. With e equal 17, the private exponent d is the inverse of 17 modulo 3120, which is 2753, because 17 times 2753 equals 46801, and that is congruent to 1 modulo 3120. Anyone who factors 3233 into 61 and 53 can compute d and decrypt. These numbers are educational only.

General-purpose algorithms have the following conceptual behavior:

- Trial division tests small primes up to the square root of n. It is exponential in the bit length and hopeless for real RSA.
- Pollard's rho uses a pseudo-random sequence and cycle detection to find a factor in roughly n to the one-quarter expected steps, which is about 2 to the power 256 for a 1024-bit n, still infeasible.
- Pollard's p minus one works when p minus one is smooth, meaning all its prime factors are small. It raises a base to a large factorial modulo n and uses the greatest common divisor with n to reveal p.
- The elliptic-curve method, ECM, has running time that depends mostly on the size of the smallest factor, making it effective for finding moderate factors.
- The quadratic sieve and the General Number Field Sieve use relations among many congruences to find a square congruent to another square modulo n, which yields a factor through the greatest common divisor of a difference of squares with n.

The GNFS has sub-exponential complexity expressed with the L-notation as

\[
L_n\left[\frac{1}{3}, \sqrt[3]{\frac{64}{9}}\right]
\]

where n is the number to be factored. The constant is approximately 1.923. This is much faster than exponential but still grows too quickly for 2048-bit keys.

Special-purpose algorithms exploit generation errors:

- Fermat's method works when p and q are close, because then n is close to a perfect square and a difference-of-squares representation is found quickly.
- Coppersmith's method can factor n when roughly half of the bits of p are known, or when a small root of a polynomial modulo n can be found. This underlies attacks on stereotyped RSA messages and some partial key exposure scenarios.

## Attack mechanism

The general mechanism for the most important family, the congruence-of-squares methods used by the quadratic sieve and GNFS, is as follows.

```mermaid
flowchart TD
    A["Choose many random values"] --> B["Collect relations that factor into small primes"]
    B --> C["Combine relations into x squared congruent y squared mod n"]
    C --> D["Compute gcd of x minus y with n"]
    D --> E{"gcd is a nontrivial factor?"}
    E -->|"yes"| F["Factor found, compute d"]
    E -->|"no"| A
```

The key trick is that if x squared is congruent to y squared modulo n but x is not congruent to plus or minus y, then the greatest common divisor of x minus y and n is a nontrivial factor. Finding such a pair is the hard work that the sieve performs.

For special-purpose methods the mechanism is simpler: exploit a structural property to produce an equation with a small solution, then solve it. Fermat's method searches for a square just above n; Pollard's p minus one constructs a number divisible by p minus one; Coppersmith's method finds a small root of a polynomial modulo n using lattice reduction.

## Step-by-step conceptual demonstration

Using the tiny educational modulus n equal to 3233:

1. The attacker receives the public values n equal to 3233 and e equal to 17.
2. Trial division by small primes finds that 3233 divided by 61 equals 53, so p is 61 and q is 53.
3. Compute phi of n as 60 times 52, which is 3120.
4. Compute d as the modular inverse of 17 modulo 3120 using the extended Euclidean algorithm, giving 2753.
5. Decrypt any recorded ciphertext c by computing c to the power 2753 modulo 3233.
6. This is trivially fast only because the numbers are tiny. For a real modulus every step would be infeasible except for the final exponentiation, which is easy once d is known.

For a local educational lab, use SageMath or Python with sympy to factor a small modulus and then reconstruct d. Label all values as educational and never generate a real key for the exercise. Compare the time needed for 64-bit, 128-bit, and 256-bit moduli to see the growth, while noting that this growth is only a hint of the real difficulty at 2048 bits.

## Impact

- Complete loss of confidentiality for RSA-encrypted data and recorded sessions using RSA key exchange.
- Ability to forge signatures for any message under the compromised key.
- Issuance of fraudulent certificates if a certificate authority key is factored.
- Collapse of forward secrecy guarantees for protocols that used static RSA key exchange, because recorded traffic becomes readable.
- Cascade effects when the same key is reused across services, a concern covered in [[Cross-Protocol-Attacks]].

Because factoring reveals the long-term private key, the impact is total for that key and all past traffic it protected without forward secrecy.

## Detection

Factoring itself is an offline mathematical activity and cannot be detected on a network. Related detection focuses on risk and on signs of weak keys:

- Check that moduli are at least 2048 bits, and 3072 bits for long-lived keys.
- Test generated primes for special forms that make factoring easier, such as primes too close together.
- Use established key-generation routines from maintained libraries rather than custom code.
- Monitor cryptographic research and standards updates for changes in recommended key sizes.
- Where compromise is suspected, look for unexpected signatures or certificates issued under the key.

## Prevention

- Use moduli of at least 2048 bits, preferably 3072 bits for long-term security.
- Generate primes with a cryptographically secure random source and reject primes that are too close together.
- Prefer elliptic-curve cryptography where appropriate, since it provides comparable security with smaller keys and is not affected by factoring.
- Use forward-secret key exchange so that later key compromise does not expose recorded sessions.
- Avoid partial key exposure by protecting private keys in hardware and preventing memory disclosure bugs such as [[Heartbleed]].
- Rotate keys when standards change and retire small keys before they become factorable.

## Mitigation and incident response

If a modulus is discovered to be factorable or actually factored:

- Stop using the key immediately and revoke any certificates that depend on it.
- Generate a replacement key with adequate size and distribute it through the normal trust channels.
- Treat all data encrypted under the old key as compromised, especially if no forward secrecy was used.
- Investigate signatures made with the key and determine whether any are fraudulent.
- Check whether the same key was reused elsewhere, as described in [[Common-Modulus-Attacks]] and [[Key-Reuse]].
- Update key-generation procedures to prevent the weakness from recurring.

## Current relevance and practicality

Factoring 2048-bit RSA is not practical with classical algorithms and known resources. Factoring 1024-bit RSA is considered feasible for very well-resourced adversaries and is deprecated by standards bodies. Factoring 512-bit and smaller moduli is easy and has been used in real attacks against legacy systems.

The long-term threat is quantum computing. Shor's algorithm can factor in polynomial time on a sufficiently large fault-tolerant quantum computer, which would break RSA entirely. Current quantum hardware is far from that scale, but the "harvest now, decrypt later" concern motivates migration to post-quantum algorithms such as ML-KEM and ML-DSA, discussed in [[Quantum-Cryptanalysis]].

## Related attacks

- [[Small-Exponent-Attacks]] and [[Common-Modulus-Attacks]] exploit RSA parameter choices rather than the factoring problem directly.
- [[Bleichenbacher-Attack]] and [[ROBOT-Attack]] attack RSA padding implementations rather than the modulus.
- [[Shor-Algorithm]] is the quantum algorithm that breaks factoring in polynomial time.
- [[Quantum-Cryptanalysis]] explains the broader impact.

## References

- Rivest, R. L., Shamir, A. and Adleman, L. "A Method for Obtaining Digital Signatures and Public-Key Cryptosystems." Communications of the ACM, 1978. https://doi.org/10.1145/359340.359342. Accessed 2026-11-24.
- Kleinjung, T. et al. "Factorization of a 768-bit RSA modulus." CRYPTO 2010, 2010. https://doi.org/10.1007/978-3-642-14623-7_18. Accessed 2026-11-24.
- Coppersmith, D. "Small Solutions to Polynomial Equations, and Low Exponent RSA Vulnerabilities." Journal of Cryptology, 1997. https://doi.org/10.1007/s001460050015. Accessed 2026-11-24.
- Pollard, J. M. "A Monte Carlo Method for Factorization." Nordisk Tidskrift for Informationsbehandling, 1975. https://doi.org/10.1007/BF01933433. Accessed 2026-11-24.
- Lenstra, A. K. and Lenstra, H. W. "The Development of the Number Field Sieve." Springer, 1993. https://doi.org/10.1007/BFb0091534. Accessed 2026-11-24.
- NIST. "SP 800-57 Part 1 Revision 5: Recommendation for Key Management." 2020. https://doi.org/10.6028/NIST.SP.800-57pt1r5. Accessed 2026-11-24.
