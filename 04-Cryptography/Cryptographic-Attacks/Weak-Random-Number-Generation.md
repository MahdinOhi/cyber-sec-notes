---
title: Weak Random Number Generation
aliases:
  - Weak RNG
  - Predictable Randomness
  - PRNG Failure
tags:
  - cryptography
  - cryptanalysis
  - randomness
  - implementation
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Weak Random Number Generation

> [!info]+ Key idea
>
> If the random numbers used to generate keys, nonces, and secrets are predictable, the strongest algorithm offers no protection. Weak random number generation is an implementation failure that has caused some of the most damaging real-world cryptographic breaches.

---

## Definition and Scope

Weak random number generation occurs when a system produces values that are supposed to be secret and unpredictable but are not. Cryptographic security requires values that an attacker cannot guess, even with knowledge of the algorithm and previous outputs. When a generator is weak, keys collide, nonces repeat, and secrets become guessable.

This is an implementation and design failure, not an algorithm break. It belongs with [[Nonce-Reuse-Attacks]], [[Key-Reuse]], and [[Hardcoded-Cryptographic-Secrets]] as a key-management and secret-generation problem.

> [!warning]+ Classification
>
> Weak randomness defeats cryptography from below: the mathematics is fine, but the inputs are predictable. It is one of the most practical and frequently exploited failures in real systems.

---

## Historical Background

Several landmark incidents illustrate the damage. In 2008 it was discovered that a Debian OpenSSL patch had removed a source of entropy from the random number generator, producing only a small set of possible keys. This made SSH and TLS keys generated on affected systems trivially guessable — a flaw tracked as CVE-2008-0166. See `13-Security-Research-and-Case-Studies/`.

In 2010 the PS3 console was compromised because its ECDSA signature scheme used a constant nonce instead of a random one, allowing the private key to be solved algebraically. In 2012 Lenstra and colleagues published "Mining your Ps and Qs," showing that many RSA public keys on the internet shared prime factors because of weak randomness during key generation, allowing them to be factored. More recently, poor randomness in IoT devices has led to widespread key collisions.

---

## Target Algorithms and Protocols

Weak randomness affects every algorithm that needs unpredictability:

- Key generation for RSA, ECC, and symmetric keys. See [[RSA-Key-Generation]] and [[Secure-Random-Number-Generation]].
- Nonces for AEAD modes such as GCM and for DSA/ECDSA signatures. See [[Nonce-Reuse-Attacks]] and [[ECDSA]].
- Session identifiers, tokens, and password-reset links in web applications.
- Salts for password hashing. See [[Salt]].
- Initialization vectors and padding randomness. See [[IV-Reuse]].

It does not mean the algorithms are weak; it means their security assumptions are violated.

---

## Required Conditions and Attacker Capabilities

- A generator with insufficient entropy, a small internal state, a predictable seed, or a flawed implementation.
- Access to outputs that let the attacker infer the generator state, such as public nonces or signatures.
- Sometimes only a few outputs are needed; in other cases the attacker needs many samples.
- Knowledge of the generator algorithm and seeding process.

---

## Mathematical and Technical Foundation

A cryptographically secure pseudorandom number generator (CSPRNG) must be next-bit unpredictable: given all previous outputs, the next bit cannot be predicted with probability better than $1/2$ by any efficient adversary. It must also resist state compromise through forward and backward security. See [[Secure-Random-Number-Generation]].

The danger of predictability can be seen in ECDSA. A signature uses a per-signature random nonce $k$:

\[ s = k^{-1}(z + r\,d) \bmod n \]

where $d$ is the private key and $z$ is a hash of the message. If two signatures use the same $k$ for different messages, an attacker solves for $k$ and then for $d$:

\[ k = \frac{z_1 - z_2}{s_1 - s_2} \bmod n, \qquad d = \frac{s_1 k - z_1}{r} \bmod n \]

If $k$ is merely predictable rather than repeated, an attacker who guesses part of $k$ can use lattice techniques to recover $d$. This is why deterministic nonce derivation (RFC 6979) is used in modern ECDSA: it removes reliance on runtime randomness for the nonce. See [[ECDSA]].

For RSA key generation, if the prime selection uses weak randomness, two keys may share a prime. If $n_1 = p q_1$ and $n_2 = p q_2$, then:

\[ \gcd(n_1, n_2) = p \]

so both moduli are factored and both private keys recovered. This is exactly what the "Mining your Ps and Qs" study found.

Entropy is measured in bits. A generator seeded with only 32 bits of entropy produces at most $2^{32}$ possible outputs, which is brute-forceable. A secure seed needs at least the security level of the system, typically 128 bits or more. See [[Entropy]] and [[Randomness-and-Entropy]].

---

## Attack Mechanism

- Identify values produced by the weak generator: keys, nonces, tokens, or salts.
- Gather samples, often from public data such as signatures or certificates.
- Infer the generator state or detect collisions, using algebra, gcd computations, or statistical tests.
- Recover keys or predict future outputs.
- Use the recovered secrets to decrypt, forge, or impersonate.

---

## Step-by-Step Conceptual Demonstration

Objective: show how shared prime factors from weak randomness let an attacker factor RSA moduli, offline.

Dependencies: Python 3.11 standard library.

The example creates two toy moduli that share a prime, then recovers that prime with a gcd. The numbers are tiny and insecure on purpose.

```python
from math import gcd

p = 1000003  # toy prime shared due to weak randomness
q1, q2 = 1000033, 1000037
n1, n2 = p * q1, p * q2

common = gcd(n1, n2)
print("modulus 1:", n1)
print("modulus 2:", n2)
print("recovered shared factor:", common)
print("is prime factor:", common == p)
```

`gcd` computes the greatest common divisor; a shared prime reveals the factor. Expected output: the shared prime 1000003. This is illustrative and not recorded from a verified run; real RSA moduli are far larger, and the study found real cases of shared factors.

Common errors include using tiny primes for anything real and assuming gcd finds collisions only in toy examples — it works at any size. Production limits: this demonstrates the flaw, not an attack on well-generated keys. A safe environment is an offline venv.

---

## Security Impact

Weak randomness can expose every key and secret generated by the affected system. Because keys often protect large amounts of data and are reused, the damage is broad and long-lasting. Incidents such as the Debian OpenSSL flaw required mass key revocation. The attack is often silent: an attacker can recover keys from public data without touching the victim system.

---

## Detection

Detect weak randomness by testing generated values for collisions, statistical bias, and shared factors across many keys. Health checks on entropy sources, monitoring generator reseeding, and compliance with standards such as NIST SP 800-90B help. In logs, repeated tokens or nonces are a strong warning sign. See [[Nonce-Reuse-Attacks]].

---

## Prevention and Mitigation

- Use operating-system cryptographic randomness: `secrets` in Python, `/dev/urandom` on Linux, `BCryptGenRandom` on Windows, or `getrandom`. See [[Secure-Random-Number-Generation]].
- Never use `random`, `Math.random`, or other non-cryptographic generators for keys or nonces.
- Use deterministic nonce derivation such as RFC 6979 for ECDSA.
- Ensure proper entropy seeding at boot and use hardware entropy sources where available.
- Follow NIST SP 800-90A for approved DRBGs and SP 800-90B for entropy assessment.
- Generate keys in a controlled environment and verify uniqueness where feasible.

---

## Current Relevance

Weak randomness remains highly practical and is a leading cause of real cryptographic failures, especially in embedded devices and IoT where entropy is scarce. It is not a threat to systems that use proper OS randomness. The rise of deterministic signature nonces and better entropy sources has reduced but not eliminated the problem.

> [!important]+ Practicality statement
>
> Highly practical wherever poor randomness is used. Not a threat to systems using approved CSPRNGs with adequate entropy. The defence is OS-provided cryptographic randomness and deterministic nonces where appropriate.

---

## Related Concepts

The root cause behind [[Nonce-Reuse-Attacks]], [[IV-Reuse]], and [[Key-Reuse]]. Covered positively in [[Secure-Random-Number-Generation]] and [[Randomness-and-Entropy]]. Related to [[Salt]] and [[Hardcoded-Cryptographic-Secrets]]. Applies to ECDSA in [[ECDSA]] and RSA in [[RSA-Key-Generation]].

---

## References

- Lenstra, A. K., Hughes, J. P., Augier, M., Bos, J. W., Kleinjung, T., and Wachter, C. "Ron was wrong, Whit is right." Cryptology ePrint Archive, Report 2012/064, 2012. https://eprint.iacr.org/2012/064 — Accessed 2026-11-24.
- National Institute of Standards and Technology. *NIST SP 800-90A Revision 1: Recommendation for Random Number Generation Using Deterministic Random Bit Generators*. 2015. https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-90Ar1.pdf — Accessed 2026-11-24.
- National Institute of Standards and Technology. *NIST SP 800-90B: Recommendation for the Entropy Sources Used for Random Bit Generation*. 2018. https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-90B.pdf — Accessed 2026-11-24.
- Eastlake, D., Jones, S., and Hansen, T. *Randomness Requirements for Security*, RFC 4086. IETF, 2005. https://www.rfc-editor.org/rfc/rfc4086 — Accessed 2026-11-24.
- Pornin, T. *Deterministic Usage of the Digital Signature Algorithm (DSA) and Elliptic Curve Digital Signature Algorithm (ECDSA)*, RFC 6979. IETF, 2013. https://www.rfc-editor.org/rfc/rfc6979 — Accessed 2026-11-24.
- Yilek, S., Resch, M., Enright, H., Anderson, R., and Bellovin, S. M. "When Private Keys are Public: Results from the 2008 Debian OpenSSL Vulnerability." *Internet Measurement Conference*, 2009. Accessed 2026-11-24.
