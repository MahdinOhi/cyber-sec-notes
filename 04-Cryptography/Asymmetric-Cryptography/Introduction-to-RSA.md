---
title: Introduction to RSA
aliases:
  - RSA cryptosystem
  - Rivest Shamir Adleman
tags:
  - cryptography
  - asymmetric
  - rsa
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Introduction to RSA

> [!info]+ Key idea
>
> RSA is a public-key cryptosystem whose security rests on the difficulty of factoring the product of two large primes. It supports encryption, decryption, and digital signatures through modular exponentiation, and it remains the most widely deployed asymmetric algorithm for certificates and key transport.

## History and significance

RSA was invented by Ron Rivest, Adi Shamir, and Leonard Adleman at MIT and published in 1977, with the landmark paper appearing in Communications of the ACM in 1978. The name RSA is formed from the authors' surnames. It was the first practical public-key cryptosystem to provide both encryption and digital signatures, and it transformed cryptography from a largely government-dominated field into one with open academic research and commercial applications.

An equivalent system had been developed by Clifford Cocks at the British intelligence agency GCHQ in 1973, but that work was classified and became public only in 1997. The independent public invention by Rivest, Shamir, and Adleman is what shaped the Internet.

RSA's importance comes from a rare combination: a simple mathematical description, efficient implementation, and a security foundation tied to a problem that has resisted attack for decades. It underpins web certificates, code signing, email security, and many key-transport protocols. Even as elliptic-curve and post-quantum systems gain ground, RSA remains unavoidable in the infrastructure of the modern Internet.

## The core idea in one paragraph

Choose two large random primes $p$ and $q$ and multiply them to form the modulus $n = pq$. Choose a public exponent $e$ that is coprime to the Carmichael function $\lambda(n) = \operatorname{lcm}(p-1, q-1)$, and compute the private exponent $d$ as the modular inverse of $e$ modulo $\lambda(n)$. Publish $(n, e)$ as the public key and keep $d$, together with $p$ and $q$, as the private key. To encrypt a message representative $m$, compute

$$
c = m^e \bmod n.
$$

To decrypt, compute

$$
m = c^d \bmod n.
$$

Because $e d \equiv 1 \pmod{\lambda(n)}$, the two exponentiations cancel. An attacker who sees $n$ and $e$ but not $d$ would need to factor $n$ to recover $p$ and $q$, and therefore $d$. For a properly generated modulus of 2048 bits or more, factoring is infeasible with current classical computing.

## The five operations of RSA

The RSA standard, RFC 8017, defines a small set of primitives and builds schemes on top of them.

| Operation | Formula | Key used | Purpose |
|---|---|---|---|
| Key generation | $n = pq$, $e d \equiv 1 \pmod{\lambda(n)}$ | Both | Create the key pair |
| Encryption primitive | $c = m^e \bmod n$ | Public $(n,e)$ | Transform a message representative |
| Decryption primitive | $m = c^d \bmod n$ | Private $d$ or CRT values | Recover the message representative |
| Signature primitive | $s = m^d \bmod n$ | Private $d$ | Sign an encoded message hash |
| Verification primitive | $m = s^e \bmod n$ | Public $(n,e)$ | Check a signature |

Notice that encryption and verification use the public exponent, while decryption and signing use the private exponent. The mathematics is the same; the encoding wrapped around it and the key used determine the security goal. This is why padding is essential: the raw exponentiation is a permutation, not a secure scheme.

## The complete data flow

The following diagram shows a full encryption and decryption path, including the encoding step that turns a message into a number and the decoding step that reverses it. This is the first of the three required RSA diagrams; the detailed encryption and decryption diagrams appear in [[RSA-Encryption]] and [[RSA-Decryption]].

```mermaid
flowchart TD
    subgraph Sender["Sender side"]
        M["Plaintext message bytes"] --> PAD["Padding scheme such as OAEP"]
        SEED["Fresh random seed"] --> PAD
        PAD --> EM["Encoded message EM, an octet string"]
        EM --> I2OSP["OS2IP conversion to integer m"]
        I2OSP --> EXP1["c equals m to the power e mod n"]
        PUB["Recipient public key n and e"] --> EXP1
        EXP1 --> CIPHER["Ciphertext C"]
    end
    CIPHER --> NET["Insecure channel or storage"]
    NET --> EXP2["m equals c to the power d mod n"]
    PRIV["Recipient private key d or CRT parameters"] --> EXP2
    EXP2 --> I2OSP2["I2OSP conversion to encoded message EM"]
    I2OSP2 --> UNPAD["Padding checks and decoding"]
    UNPAD --> OUT["Recovered message bytes"]
```

The label `OS2IP` means octet string to integer primitive, and `I2OSP` means integer to octet string primitive. RFC 8017 defines both. They exist because the message is a string of bytes while the exponentiation operates on integers in the range $0$ to $n-1$.

## Why the arithmetic works

Euler's theorem says that if $\gcd(a, n) = 1$, then $a^{\phi(n)} \equiv 1 \pmod n$. For $n = pq$, the Carmichael function $\lambda(n) = \operatorname{lcm}(p-1, q-1)$ divides $\phi(n)$, and the stronger congruence $a^{\lambda(n)} \equiv 1 \pmod n$ holds. If $e d \equiv 1 \pmod{\lambda(n)}$, then $e d = 1 + k\lambda(n)$ for some integer $k$, so

$$
(m^e)^d = m^{ed} = m^{1 + k\lambda(n)} \equiv m \cdot (m^{\lambda(n)})^k \equiv m \pmod n.
$$

This argument is given fully in [[RSA-Mathematical-Foundations]], including the case where $m$ is not coprime to $n$. The practical consequence is that the private exponent is the inverse of the public exponent in the multiplicative group modulo $\lambda(n)$, which is exactly what the extended Euclidean algorithm computes. See [[Extended-Euclidean-Algorithm]].

## What makes RSA secure

The security argument has two layers.

1. The RSA problem: given $n$, $e$, and $c = m^e \bmod n$, recover $m$. This is believed to be hard for well-chosen parameters.
2. Factoring: given $n$, find $p$ and $q$. Knowing $p$ and $q$ lets anyone compute $\lambda(n)$ and therefore $d$, so factoring breaks RSA.

Factoring is the best known general attack on RSA, but it is not proven that breaking RSA requires factoring; the relationship between the two problems is an open question. What matters for engineering is that no efficient classical method is known for either problem at adequate key sizes. The number field sieve is the best general factoring algorithm and runs in sub-exponential time. See [[RSA-Attacks]] and [[RSA-Security]].

Crucially, the hardness applies only when keys are generated correctly. Small primes, primes that are too close together, reused primes, or predictable randomness all produce moduli that are easy to factor. The mathematical strength of RSA does not compensate for poor key generation.

## Key sizes and current guidance

NIST guidance in SP 800-57 Part 1 Revision 5 treats RSA moduli of at least 2048 bits as acceptable for use through 2030, with 3072 bits or more recommended for protection beyond that horizon. FIPS 186-5 requires RSA moduli of at least 2048 bits for signature generation, and it specifies how primes and exponents must be generated. NIST SP 800-56B Revision 2 governs RSA-based key establishment and was reaffirmed as current in January 2026.

Common practice in 2026:

- 2048-bit RSA remains widely deployed and is acceptable for many uses, but it is at the lower boundary of current guidance.
- 3072-bit RSA is the usual choice for new long-lived signing keys and for systems that want margin beyond 2030.
- 4096-bit RSA is used where policy demands it, but the performance cost is significant and the security gain over 3072 bits is modest relative to the extra computation.
- Keys below 2048 bits are deprecated. A 1024-bit RSA key is no longer considered adequately secure.

| Modulus size | Approximate classical security | Status |
|---|---|---|
| 512 bits | Trivially factorable today | Obsolete, never use |
| 1024 bits | Within reach of well-resourced attackers | Deprecated |
| 2048 bits | Acceptable through 2030 under current NIST guidance | Minimum for new deployments |
| 3072 bits | Comparable to roughly 128-bit symmetric security | Recommended for longer horizons |
| 4096 bits | Higher margin, slower operations | Used where required by policy |

These are classical security estimates. A sufficiently large quantum computer running Shor's algorithm would break RSA at any practical key size, which is why NIST standardised post-quantum alternatives in FIPS 203, 204, and 205. See [[Post-Quantum-Cryptography]].

## Where RSA is used

- TLS certificates: RSA signatures authenticate servers, and RSA public keys appear in certificates even when the handshake uses elliptic-curve key exchange.
- Code signing: software vendors sign releases so operating systems can verify integrity and origin.
- Email security: S/MIME and OpenPGP use RSA for signing and encryption.
- Document signing: PDF and office document signatures rely on RSA or ECDSA.
- Key transport in legacy protocols: RSA encrypts a session key to a recipient.
- Hardware and embedded systems: RSA is simple enough to implement in smart cards and secure elements, although elliptic curves are often preferred now.

TLS 1.3 removed static RSA key transport in favour of ephemeral key exchange, but RSA signatures still authenticate the handshake. See [[TLS]] and [[RSA-Digital-Signatures]].

## RSA in the public-key landscape

RSA is one of several public-key families. Compared with elliptic-curve cryptography, RSA has much larger keys and slower private-key operations but simpler mathematics and a longer deployment history. Compared with post-quantum schemes, RSA has small signatures and fast verification but no resistance to quantum attacks.

| Family | Hard problem | Typical key or modulus size | Strength |
|---|---|---|---|
| RSA | Integer factorization | 2048 to 4096 bits | Long history, large keys |
| Diffie-Hellman | Discrete logarithm in finite fields | 2048 to 3072 bits | Key agreement only |
| Elliptic curves | Elliptic-curve discrete logarithm | 256 to 384 bits | Small keys, fast operations |
| Lattice-based | Module lattice problems | Parameter sets in FIPS 203 and 204 | Post-quantum, larger objects |

## Common misconceptions

- "RSA encrypts data directly in modern protocols." Usually it encrypts or signs a small encoded value; bulk data uses symmetric encryption. See [[Public-Key-Encryption]].
- "A larger key always means a stronger system." Correct padding, correct key generation, and secure implementation matter as much as size.
- "RSA is broken when factoring improves." Factoring progress is gradual, and key sizes are chosen with margins. A sudden algorithmic breakthrough would be a major event, but none has occurred at relevant sizes.
- "RSA and RSA-OAEP are the same thing." RSA is the underlying primitive; OAEP is the padding scheme that turns it into a secure encryption scheme. See [[RSA-OAEP]].

## Roadmap of the RSA notes

The remaining RSA notes proceed in a deliberate order. [[RSA-Mathematical-Foundations]] derives all equations and proves correctness. [[RSA-Key-Generation]] walks through prime generation, exponent selection, and a worked insecure example. [[RSA-Encryption]] and [[RSA-Decryption]] show the primitives and schemes. [[RSA-Modular-Exponentiation]] explains fast exponentiation and CRT acceleration. [[RSA-Padding]], [[RSA-OAEP]], [[RSA-PSS]], and [[RSA-Digital-Signatures]] cover the constructions that make RSA safe in practice. Finally [[RSA-Security]], [[RSA-Attacks]], and [[RSA-Implementation-Mistakes]] cover the threat landscape.

## Summary

RSA is a trapdoor permutation based on factoring. Its public operations are modular exponentiation with $(n, e)$, and its private operations use $d$ or CRT parameters. The system supports encryption, decryption, signatures, and verification, but it requires padding to be secure. Current guidance sets 2048 bits as a minimum and 3072 bits as a longer-term choice. RSA remains central to Internet trust even as the ecosystem migrates toward elliptic curves and post-quantum algorithms.

## References

- [A Method for Obtaining Digital Signatures and Public-Key Cryptosystems](https://dl.acm.org/doi/10.1145/359340.359342) — Ron Rivest, Adi Shamir, and Leonard Adleman, Communications of the ACM, 21(2), 1978. Accessed 2026-11-24.
- [RFC 8017: PKCS #1 RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — K. Moriarty et al., IETF, 2016. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard (DSS)](https://csrc.nist.gov/pubs/fips/186-5/final) — National Institute of Standards and Technology, 2023. Accessed 2026-11-24.
- [NIST SP 800-56B Revision 2: Pair-Wise Key-Establishment Using Integer Factorization Cryptography](https://csrc.nist.gov/pubs/sp/800/56/b/r2/final) — Elaine Barker et al., NIST, 2019, reaffirmed 2026. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Revision 5: Recommendation for Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) — Elaine Barker, NIST, 2020. Accessed 2026-11-24.
- [FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://csrc.nist.gov/pubs/fips/203/final) — National Institute of Standards and Technology, 2024. Accessed 2026-11-24.
