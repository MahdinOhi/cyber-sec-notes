---
title: RSA Attacks
aliases:
  - Attacks on RSA
tags:
  - cryptography
  - asymmetric
  - rsa
  - attack-technique
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# RSA Attacks

> [!info]+ Key idea
>
> Attacks on RSA fall into three groups: mathematical attacks on the modulus or exponent, padding and protocol attacks that abuse decryption or verification behaviour, and implementation attacks that exploit side channels. At proper key sizes the mathematics resists attack, while padding and implementation flaws have caused most real breaches.

## How to read this note

Each attack is described with its prerequisites, mechanism, practicality in 2026, and mitigation. All descriptions are conceptual and intended for authorised study in local labs. No procedure for attacking real systems is provided.

The attacks are grouped as follows:

1. Factorisation attacks on the modulus.
2. Small-exponent and related-message attacks.
3. Common-modulus and small-private-exponent attacks.
4. Padding-oracle attacks, including Bleichenbacher and ROBOT.
5. Fault and side-channel attacks.

> [!warning]+ Authorised use only
>
> Experimental reproduction belongs in an isolated lab with toy keys or keys generated for the exercise. Never probe or attack systems you do not own or have explicit permission to test.

## 1. Factorisation attacks

Prerequisites: the attacker needs the public modulus $n$ and enough computing power for the chosen method.

Mechanism: if the attacker recovers $p$ and $q$, they compute $\lambda(n) = \operatorname{lcm}(p-1,q-1)$ and $d = e^{-1} \bmod \lambda(n)$, obtaining the private key. General-purpose factoring uses the number field sieve, which is sub-exponential. Special-purpose methods exploit weak key generation:

- Trial division and Pollard's rho method find small factors quickly.
- Elliptic-curve factorisation is efficient when a factor is moderately small.
- Fermat's method works when $p$ and $q$ are close to $\sqrt n$.
- Computing $\gcd(n_1, n_2)$ reveals a shared prime if two moduli have one.

Practicality: factoring a properly generated 2048-bit modulus is infeasible with classical computing. Factoring 512-bit and 1024-bit moduli is feasible or plausibly feasible for well-resourced attackers. Shared-prime attacks are instantaneous and have been found in real certificate data sets.

Impact: total loss of confidentiality and the ability to forge signatures with the key.

Mitigation: use at least 2048-bit moduli, preferably 3072 bits for longer protection; generate primes randomly and independently with a secure random source; check that the primes are distinct and not too close together. See [[RSA-Key-Generation]] and [[RSA-Security]].

## 2. Small-exponent attacks

### Textbook small-exponent exposure

Prerequisites: $e$ is small, typically $e = 3$, the plaintext is not padded, and $m^e < n$.

Mechanism: if no modular reduction occurs, $c = m^e$ is an ordinary integer. The attacker computes an integer $e$-th root of $c$ and recovers $m$ exactly.

Practicality: trivial when the conditions hold. Proper padding makes the encoded block close to $n$ in size, so $m^e$ always wraps.

Mitigation: use OAEP and $e = 65537$. See [[RSA-OAEP]].

### Related-message and Franklin-Reiter attack

Prerequisites: the same small $e$ is used to encrypt two messages with a known linear relationship, without proper padding.

Mechanism: if $m_2 = a m_1 + b$ for known $a$ and $b$, then the two ciphertexts give two polynomials in $m_1$ modulo $n$:

$$
c_1 = m_1^e \bmod n, \qquad c_2 = (a m_1 + b)^e \bmod n.
$$

Computing the polynomial greatest common divisor of $x^e - c_1$ and $(a x + b)^e - c_2$ over $\mathbb{Z}_n$ reveals $x - m_1$ and therefore the message.

Practicality: efficient when the conditions hold. Randomised padding destroys the known relationship between encoded blocks.

Mitigation: never reuse an RSA key with deterministic padding; use OAEP.

### Coppersmith-style attacks

Prerequisites: a small exponent and partial knowledge of the plaintext, such as a fixed prefix and unknown short suffix.

Mechanism: lattice-based techniques due to Coppersmith can find small roots of polynomial equations modulo $n$. They recover a message when enough of it is known, or when a short padding is applied deterministically.

Practicality: practically relevant for toy examples and badly designed proprietary padding schemes; not applicable to correctly used OAEP with a full random seed.

Mitigation: use standard padding, full-length random seeds, and $e = 65537$.

## 3. Common-modulus attack

Prerequisites: two different public exponents $e_1$ and $e_2$ are used with the same modulus $n$, and $\gcd(e_1, e_2) = 1$. The same message $m$ is encrypted under both exponents, without padding.

Mechanism: since $e_1$ and $e_2$ are coprime, the extended Euclidean algorithm gives integers $a$ and $b$ with $a e_1 + b e_2 = 1$. Then

$$
c_1^a \cdot c_2^b \equiv m^{a e_1} \cdot m^{b e_2} \equiv m^{a e_1 + b e_2} \equiv m \pmod n.
$$

One of $a$ or $b$ is negative, so the computation uses modular inverses. The message is recovered without factoring $n$.

Practicality: trivial when the conditions hold. The attack explained why protocols must never reuse a modulus with different exponents and why padding is mandatory.

Mitigation: generate a fresh modulus per key pair, use a single fixed exponent, and apply OAEP. See [[RSA-Mathematical-Foundations]].

## 4. Wiener's attack on small private exponents

Prerequisites: the private exponent $d$ is unusually small, roughly $d < n^{0.25}/3$, and $e$ is correspondingly large.

Mechanism: from $e d \equiv 1 \pmod{\lambda(n)}$ there exists $k$ with $e d - k\lambda(n) = 1$. Dividing by $e\lambda(n)$ gives an approximation of $k/d$ to $e/n$. Continued fractions of $e/n$ reveal candidate values of $k$ and $d$, which can be tested.

Practicality: efficient when $d$ is small. Correct key generation chooses $d$ close to $\lambda(n)$, so the attack does not apply.

Mitigation: choose $e$ first, then compute $d$ as the inverse modulo $\lambda(n)$; never choose a small $d$ deliberately to speed up decryption. See [[RSA-Key-Generation]].

## 5. Bleichenbacher's attack and ROBOT

### Bleichenbacher's attack

Prerequisites: a system decrypts RSAES-PKCS1-v1_5 ciphertexts and reveals whether the recovered block has valid padding. The leak may be an explicit error message, a different response, or timing.

Mechanism: in 1998 Daniel Bleichenbacher showed that a padding oracle allows an adaptive attacker to recover the plaintext of a chosen ciphertext. The attacker multiplies a target ciphertext by chosen values, submits the results, and uses the valid-or-invalid answers to narrow the range of possible plaintexts. The original attack required around a million oracle queries in the worst case, which was feasible against long-lived TLS servers.

Practicality: directly applicable to PKCS #1 v1.5 encryption when an oracle exists. It does not break OAEP, whose structure and checks are different.

Impact: decryption of session keys and therefore of recorded TLS sessions in vulnerable deployments.

Mitigation: use OAEP; when legacy v1.5 is unavoidable, decode in constant time and return one generic failure for all errors. See [[RSA-Padding]] and [[RSA-Decryption]].

### ROBOT

Prerequisites: an implementation leaks a Bleichenbacher-style oracle, often through subtle differences in TLS alert behaviour or timing.

Mechanism: ROBOT, published in 2017, systematised the detection and exploitation of Bleichenbacher oracles across many TLS implementations. The research showed that the attack class remained practically exploitable nearly two decades after the original result, including against major web servers and middleboxes.

Practicality: demonstrated against real Internet systems at the time of publication. Modern TLS 1.3 removed RSA key transport, and patched stacks use hardened decoding, but legacy systems may remain vulnerable.

Impact: session key recovery and passive decryption of traffic.

Mitigation: migrate to TLS 1.3, disable static RSA key transport, use OAEP or ECDHE, and verify with an oracle-detection test in a lab. See [[Bleichenbacher-Attack]] in the attacks module.

> [!important+] Why this attack class keeps returning
>
> The mathematics is never broken. The vulnerability appears when a developer adds a helpful error message, returns early from a padding check, or changes the HTTP response based on decryption success. The defence is a single observable behaviour for all failures.

## 6. Manger's attack on OAEP error leakage

Prerequisites: an OAEP implementation whose timing or behaviour depends on which structural check failed.

Mechanism: James Manger showed in 2001 that if an implementation reveals whether the leading zero octet is valid, an attacker can use chosen ciphertexts and timing differences to learn about the encoded block and eventually recover a plaintext.

Practicality: applies only to flawed implementations; RFC 8017 was written with embedded encoding and decoding precisely to encourage correct error handling.

Mitigation: decode the entire block before reporting failure, return one generic error, and use a vetted library. See [[RSA-OAEP]].

## 7. Signature forgery against lax verification

Prerequisites: a verifier that accepts non-canonical PKCS #1 v1.5 signature encodings.

Mechanism: early forgery attacks exploited verifiers that searched for a hash value in the recovered block rather than reconstructing and comparing the exact expected encoding. An attacker could construct values whose exponentiation produced a block containing the right hash in an unexpected position. Variants using hash functions with weaknesses such as MD5 made the attack easier.

Practicality: historical but relevant whenever old verification code is reused. PSS verification is structured and less prone to this class of mistake.

Mitigation: use PSS; for v1.5, rebuild the exact expected encoding and compare it byte for byte. See [[RSA-Digital-Signatures]].

## 8. Fault and side-channel attacks

Prerequisites: physical or local access to the device performing private-key operations, or the ability to measure timing and power accurately.

Mechanism: a transient fault injected into one CRT branch produces a result that is correct modulo one prime but not the other. Computing $\gcd(s^e - m, n)$ on the faulty signature or plaintext reveals a factor. Timing and power attacks recover exponent bits from the pattern of squarings and multiplications.

Practicality: highly relevant to smart cards, HSMs, and embedded devices; harder against well-shielded servers but not impossible with precise measurement and co-location.

Mitigation: verify CRT results before output, use blinding, constant-time arithmetic, noise and shielding in hardware, and fault detectors. See [[Fault-Injection]], [[Timing-Attacks]], and [[RSA-Implementation-Mistakes]].

## Summary table

| Attack | Prerequisite | Practicality with correct modern usage | Main mitigation |
|---|---|---|---|
| Number field sieve factoring | Large computing effort | Infeasible at 2048 bits or more | Adequate key size |
| Fermat factoring | Primes too close | Only with bad generation | Random independent primes |
| Shared prime | Weak randomness | Instant if it occurs | Secure RNG and validation |
| Small exponent root | No padding and small $m$ | Trivial when conditions hold | OAEP, $e = 65537$ |
| Franklin-Reiter | Related messages, small $e$ | Effective with deterministic padding | Randomised padding |
| Coppersmith | Partial plaintext knowledge | Effective against weak padding | Full random seed |
| Common modulus | Reused $n$, different $e$ | Trivial when conditions hold | Fresh modulus per key |
| Wiener | Very small $d$ | Effective if misconfigured | Standard key generation |
| Bleichenbacher and ROBOT | PKCS #1 v1.5 padding oracle | Demonstrated in real systems | OAEP and uniform errors |
| Manger | OAEP error leakage | Flawed implementations only | Constant-time full decode |
| Lax signature verification | Non-canonical encodings accepted | Historical but possible | PSS and exact comparison |
| Fault and side channel | Local or physical access | Relevant to hardware and co-located hosts | Blinding and fault checks |

## Summary

RSA attacks target weak parameters, unsafe padding, and implementation behaviour rather than the core mathematics at proper key sizes. Factorisation, small-exponent, common-modulus, and small-$d$ attacks require specific mistakes in key generation or scheme use. Bleichenbacher, ROBOT, Manger, and lax verification attacks exploit information leaked during decoding or verification. Fault and side-channel attacks need physical or local access. The next note focuses entirely on implementation mistakes and how to avoid them.

## References

- [A Method for Obtaining Digital Signatures and Public-Key Cryptosystems](https://dl.acm.org/doi/10.1145/359340.359342) — Ron Rivest, Adi Shamir, and Leonard Adleman, Communications of the ACM, 21(2), 1978. Accessed 2026-11-24.
- [Chosen Ciphertext Attacks Against Protocols Based on the RSA Encryption Standard PKCS #1](https://link.springer.com/content/pdf/10.1007/BFb0055716.pdf) — Daniel Bleichenbacher, CRYPTO 1998, Springer, 1998. Accessed 2026-11-24.
- [The ROBOT Attack](https://robotattack.org/) — Hanno Böck, Juraj Somorovsky, and Craig Young, 2017. Accessed 2026-11-24.
- [A Chosen Ciphertext Attack on RSA Optimal Asymmetric Encryption Padding as Standardized in PKCS #1 v2.0](https://link.springer.com/content/pdf/10.1007/978-3-540-45146-4_16.pdf) — James Manger, CRYPTO 2001, Springer, 2001. Accessed 2026-11-24.
- [Cryptanalysis of Short RSA Secret Exponents](https://ieeexplore.ieee.org/document/10483) — Michael Wiener, IEEE Transactions on Information Theory, 36(3), 1990. Accessed 2026-11-24.
- [Finding Small Solutions to Small Degree Polynomials](https://link.springer.com/content/pdf/10.1007/3-540-45439-X_3.pdf) — Don Coppersmith, CAACR 2001, Springer, 2001. Accessed 2026-11-24.
- [RFC 8017: PKCS #1 RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — K. Moriarty et al., IETF, 2016. Accessed 2026-11-24.
