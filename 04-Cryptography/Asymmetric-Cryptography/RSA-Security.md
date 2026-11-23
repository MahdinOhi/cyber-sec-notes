---
title: RSA Security
aliases:
  - Security of RSA
tags:
  - cryptography
  - asymmetric
  - rsa
  - security
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# RSA Security

> [!info]+ Key idea
>
> RSA's security rests on the difficulty of factoring large semiprimes and on the assumed hardness of inverting the RSA function. At proper key sizes the mathematics has withstood decades of attack, so real-world failures almost always come from weak key generation, unsafe padding, side channels, or poor key management.

## The underlying assumptions

RSA security can be stated at several levels.

- The factoring assumption: given $n = pq$ with large random primes, recovering $p$ and $q$ is infeasible.
- The RSA assumption: given $n$, $e$, and $c = m^e \bmod n$, recovering $m$ is infeasible.
- Scheme-level security: RSA-OAEP is indistinguishable under adaptive chosen-ciphertext attacks and RSASSA-PSS is existentially unforgeable under chosen-message attacks, under stated assumptions and in the random oracle model.

Factoring would break the RSA assumption, because knowing $p$ and $q$ reveals $\lambda(n)$ and hence $d$. The converse is not proven: it is an open problem whether inverting RSA requires factoring. The scheme-level reductions are conditional on the RSA assumption and on the hash and mask generation function behaving like random oracles. RFC 8017 discusses the limits of these reductions honestly, noting for OAEP that the reduction to RSA inversion is not tight for concrete parameters.

This layered structure is important. A proof of security is not a promise that no attack exists; it says that breaking the scheme would imply breaking a problem believed to be hard. See [[Trapdoor-One-Way-Functions]] and [[RSA-Mathematical-Foundations]].

## The state of factoring

The best general-purpose classical factoring algorithm is the number field sieve, which runs in sub-exponential time. Its running time grows roughly as

$$
\exp\left(c\,(\ln n)^{1/3}(\ln\ln n)^{2/3}\right),
$$

where $n$ is the number to be factored and $c$ is a constant. Sub-exponential is much better than exponential but much worse than polynomial. As key length grows, factoring becomes dramatically harder.

Factoring progress is incremental. Records are set for special-purpose numbers and for specific RSA challenges, but there has been no sudden algorithmic breakthrough that threatens properly generated keys. The practical rule is to choose key sizes with a margin over current capability and to follow standards guidance.

| Modulus size | Practical assessment |
|---|---|
| 512 bits | Factored routinely; completely obsolete |
| 768 bits | Within reach of determined attackers; obsolete |
| 1024 bits | Deprecated; considered within reach of well-resourced adversaries |
| 2048 bits | Currently acceptable under NIST guidance through 2030 |
| 3072 bits | Recommended for protection beyond 2030 |
| 4096 bits | Higher margin with significant performance cost |

NIST SP 800-57 Part 1 Revision 5 gives the authoritative key-size guidance for US government use, and FIPS 186-5 sets a minimum of 2048 bits for RSA signature generation. NIST SP 800-56B Revision 2, reaffirmed as current in January 2026, covers RSA key establishment. See [[Introduction-to-RSA]] for the full table.

## Special factorisation situations

Even a large modulus can be easy to factor if it was generated badly.

- A prime that is too small makes the modulus easier to attack with methods such as elliptic-curve factorisation, which is efficient when a small factor exists.
- Primes that are too close together allow Fermat's factorisation, which searches near $\sqrt n$.
- A shared prime between two moduli is found instantly with the greatest common divisor, a bug seen in real deployments with weak random number generators.
- A modulus with more than two prime factors reduces the size of each factor; multi-prime RSA must account for this.
- Deterministic or predictable prime generation removes the search problem entirely for an attacker who knows the generator.

These are key-generation failures, not failures of RSA. See [[RSA-Key-Generation]] and [[RSA-Attacks]].

## The quantum threat

A large enough quantum computer running Shor's algorithm would factor integers and solve discrete logarithms in polynomial time. That would break RSA, finite-field Diffie-Hellman, and elliptic-curve cryptography at any practical parameter size. The threat is not immediate: current quantum hardware is far from the scale needed, and estimates of when it might arrive are uncertain.

Because long-lived signed data and recorded traffic may need protection for many years, the cryptographic community has already standardised quantum-resistant alternatives. NIST FIPS 203 defines ML-KEM for key establishment, FIPS 204 defines ML-DSA for signatures, and FIPS 205 defines SLH-DSA as a hash-based alternative. Post-quantum TLS deployments commonly use hybrid key exchange combining a classical elliptic-curve share with ML-KEM, so security holds if either component remains sound. See [[Post-Quantum-Cryptography]], [[ML-KEM]], and [[Hybrid-Post-Quantum-Key-Exchange]].

## Side-channel security

The mathematics of RSA assumes an attacker who sees only the public values and ciphertexts. Real attackers also observe timing, power consumption, electromagnetic emissions, cache behaviour, and error messages.

- Timing attacks: variations in exponentiation time can reveal secret exponent bits. Blinding and constant-time algorithms are the standard defences. See [[Timing-Attacks]].
- Power and electromagnetic analysis: the pattern of squaring and multiplication can be observed in hardware. Smart cards and HSMs are designed with countermeasures. See [[Power-Analysis]].
- Cache attacks: memory access patterns in shared implementations can leak information about the exponent. See [[Cache-Attacks]].
- Fault attacks: inducing a fault during one CRT branch can reveal the factors. Implementations verify the result before release. See [[Fault-Injection]].
- Padding oracles: differences in error behaviour reveal information about decoded blocks. See [[Bleichenbacher-Attack]] and [[ROBOT-Attack]].

Blinding is a particularly effective general defence. Before exponentiation with the private key, the ciphertext is multiplied by a random value $r^e \bmod n$; the exponentiation is performed on the blinded value; and the result is divided by $r$ with a modular inverse. The attacker sees the same final result but the intermediate values are random each time, so repeated observations cannot be averaged to recover the exponent.

> [!warning]+ Library choice is a security decision
>
> Writing RSA private-key operations from a textbook algorithm almost always introduces timing and fault vulnerabilities. Use a maintained library or hardware module that implements blinding, constant-time arithmetic, and strict padding checks. See [[RSA-Implementation-Mistakes]].

## Security of padding schemes

Raw RSA is not a secure scheme, so padding security is RSA security in practice.

- RSAES-OAEP gives chosen-ciphertext security when all decoding failures produce the same observable result. Manger's timing attack shows why uniform failures alone are not enough if the code returns early. See [[RSA-OAEP]].
- RSASSA-PSS has a tight security reduction and randomises signatures. See [[RSA-PSS]].
- PKCS #1 v1.5 encryption is vulnerable to Bleichenbacher's attack when an oracle exists, and this was exploited in real TLS deployments decades later. See [[RSA-Attacks]].
- PKCS #1 v1.5 signatures can be forged against lax verifiers that do not compare the exact expected encoding.

RFC 8017 requires support for OAEP in new applications and discourages using one key pair with multiple schemes. See [[RSA-Padding]].

## Key management as part of RSA security

Strong mathematics is irrelevant if the private key is exposed. Common real-world causes of RSA compromise include:

- Private keys stored unencrypted on servers or in source repositories.
- Keys generated on a machine and copied to many hosts.
- Weak passphrases protecting exported keys.
- Failure to rotate keys after a suspected compromise.
- Acceptance of public keys without certificate validation.
- Shared primes from poor random number generation.

See [[Key-Pairs]], [[Public-Key-Infrastructure]], and [[Certificate-Validation-Failures]]. Hardware security modules and PKCS #11 tokens reduce exposure by keeping the private key non-exportable; see [[PKCS-Standards]].

## Comparison with other public-key families

| Family | Classical security basis | Key size for comparable security | Quantum resistant |
|---|---|---|---|
| RSA | Factoring | 2048 to 3072 bits | No |
| Finite-field Diffie-Hellman | Discrete logarithm | 2048 to 3072 bits | No |
| Elliptic-curve cryptography | Elliptic-curve discrete logarithm | 256 to 384 bits | No |
| Lattice-based schemes | Module lattice problems | Parameter sets in FIPS 203 and 204 | Yes |

Elliptic curves are preferred for new key agreement and signatures where a small footprint matters, largely because they offer equivalent security with much smaller keys and faster private-key operations. RSA remains entrenched in certificates, code signing, and legacy protocols. Its simple mathematics and long history are genuine advantages for interoperability and auditability.

## Standards position in 2026

- FIPS 186-5 final was published in February 2023, superseding FIPS 186-4, and includes RSA, ECDSA, and EdDSA for signature generation. NIST noted errata in May 2025.
- NIST SP 800-56B Revision 2 is the current guidance for RSA-based key establishment, finalised in March 2019 and reaffirmed in January 2026.
- NIST SP 800-57 Part 1 Revision 5 from May 2020 provides key-size guidance.
- RFC 8017 from November 2016 is the current PKCS #1 specification.
- FIPS 203, 204, and 205 are the final post-quantum standards for key establishment and signatures.

Readers should recheck these statuses when time-sensitive guidance matters, especially key-size transition dates and post-quantum migration requirements.

## Summary

RSA's mathematical security rests on factoring and RSA inversion, both of which have resisted attack at standard key sizes. Proper key generation and padding are essential; most real failures come from implementation and operational mistakes. Side-channel defences such as blinding and constant-time arithmetic are mandatory for private-key operations. Quantum computing motivates migration to the post-quantum standards, but RSA remains secure against classical attackers when used correctly. The next notes catalogue the specific attacks that have targeted RSA.

## References

- [FIPS 186-5: Digital Signature Standard (DSS)](https://csrc.nist.gov/pubs/fips/186-5/final) — National Institute of Standards and Technology, 2023. Accessed 2026-11-24.
- [NIST SP 800-56B Revision 2: Pair-Wise Key-Establishment Using Integer Factorization Cryptography](https://csrc.nist.gov/pubs/sp/800/56/b/r2/final) — Elaine Barker et al., NIST, 2019, reaffirmed 2026. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Revision 5: Recommendation for Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) — Elaine Barker, NIST, 2020. Accessed 2026-11-24.
- [RFC 8017: PKCS #1 RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — K. Moriarty et al., IETF, 2016. Accessed 2026-11-24.
- [Polynomial-Time Quantum Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer](https://arxiv.org/abs/quant-ph/9508027) — Peter Shor, 1995, SIAM Journal on Computing, 1997. Accessed 2026-11-24.
- [FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://csrc.nist.gov/pubs/fips/203/final) — National Institute of Standards and Technology, 2024. Accessed 2026-11-24.
