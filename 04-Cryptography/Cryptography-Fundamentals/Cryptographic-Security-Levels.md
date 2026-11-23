---
title: Cryptographic Security Levels
aliases:
  - Security Levels
  - Bits of Security
tags:
  - cryptography
  - fundamentals
  - parameters
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Cryptographic Security Levels

> [!info]+ Key idea
>
> A security level is an estimate, in bits, of the work needed for the best known attack to break a scheme. It lets very different algorithms be compared: a 256-bit elliptic-curve key and a 3072-bit RSA key both give roughly 128 bits of security. Key length alone is not a security level.

## Why security levels are needed

A key length does not tell an attacker how hard a system is to break. A 256-bit elliptic-curve key and a 256-bit RSA key offer dramatically different resistance, because the best attacks against them have very different complexity; see [[Keys-and-Keyspaces]]. To compare algorithms fairly, cryptographers express strength in bits of security.

A scheme with an $s$-bit security level is expected to require about $2^{s}$ operations to break using the best known attack. This is a work estimate, not a guarantee. It depends on the current state of cryptanalysis and on the resources model; see [[Computational-Security]] and [[Computational-Complexity-in-Cryptography]].

The concept applies across primitives. It allows a designer to say that a hash function with a 256-bit output gives about 128 bits of collision security, or that a post-quantum scheme in NIST category 3 is roughly comparable to AES-192; see [[Birthday-Bound]] and [[ML-KEM]].

> [!important]+ A security level is an estimate with a date
>
> If a better attack is discovered, the level drops. DES was once considered adequate and is now trivially breakable; see [[History-and-Evolution-of-Cryptography]]. Always record when a level was checked; see [[Cryptographic-Standards-and-Recommendations]].

## Computing a level

For a symmetric cipher with a uniformly random $n$-bit key and no better attack than exhaustive search, the expected work is

$$W \approx 2^{n-1}$$

so the security level is approximately $n-1$ bits, conventionally rounded to $n$; see [[Keys-and-Keyspaces]] and [[Brute-Force-Attacks-Crypto]].

For an $n$-bit hash function, the levels differ by property. Preimage resistance costs about $2^{n}$ operations, second-preimage resistance about $2^{n}$, and collision resistance about $2^{n/2}$ because of the birthday effect; see [[Birthday-Bound]] and [[Hash-Length-and-Security]].

For public-key schemes, the level comes from the complexity of the best known algorithm for the underlying problem. Integer factorization and discrete logarithm in finite fields are solvable by sub-exponential algorithms, so RSA and finite-field Diffie-Hellman need large keys. Elliptic-curve discrete logarithms have only generic algorithms, so much shorter keys suffice; see [[Introduction-to-RSA]], [[Discrete-Logarithm-Problem]], and [[ECDLP]].

For post-quantum schemes, the level is tied to the best known classical and quantum attacks on the underlying lattice or hash problem; see [[Lattice-Based-Cryptography]], [[ML-KEM]], [[ML-DSA]], and [[SLH-DSA]].

## Comparing parameter sets

The diagram below places common parameter choices on a common scale. It is a conceptual comparison, not a complete table of every standard parameter set.

```mermaid
flowchart TD
    subgraph L112["About 112-bit security"]
        A1["RSA 2048"]
        A2["ECC 224"]
    end
    subgraph L128["About 128-bit security"]
        B1["AES-128"]
        B2["RSA 3072"]
        B3["ECC 256"]
        B4["ML-KEM-768"]
    end
    subgraph L192["About 192-bit security"]
        C1["AES-192"]
        C2["ECC 384"]
        C3["ML-KEM parameter set 3"]
    end
    subgraph L256["About 256-bit security"]
        D1["AES-256"]
        D2["ECC 521"]
        D3["SHA-256 collision security about 128 bits"]
    end
    L112 --> L128
    L128 --> L192
    L192 --> L256
```

The arrows indicate increasing resistance. Note that SHA-256 appears in the highest group by output length but gives only about 128 bits of collision resistance, which is why it is grouped with 128-bit security in practical guidance; see [[Birthday-Bound]]. The post-quantum entries are illustrative standard parameter sets; see [[Cryptographic-Standards-and-Recommendations]] for the authoritative mapping.

> [!note]+ Why RSA keys are so large
>
> The best factoring algorithms are sub-exponential, so RSA key length must grow faster than elliptic-curve key length to achieve the same level. This is why 3072-bit RSA is comparable to 256-bit ECC; see [[RSA-Security]] and [[ECC-Security-Considerations]].

## NIST security categories for post-quantum algorithms

NIST defined five security categories for the post-quantum standardisation process, expressed in terms of comparison to symmetric algorithms rather than a single work estimate.

Category 1 is at least as hard to break as AES-128 key search.

Category 2 is at least as hard as SHA-256 collision search.

Category 3 is at least as hard as AES-192 key search.

Category 4 is at least as hard as SHA-384 or SHA-512 collision search.

Category 5 is at least as hard as AES-256 key search.

The final standards use these categories. ML-KEM defines parameter sets corresponding roughly to categories 1, 3 and 5; ML-DSA and SLH-DSA likewise define sets across the range; see [[ML-KEM]], [[ML-DSA]], and [[SLH-DSA]]. Always name the parameter set when stating a post-quantum security level; see [[Cryptographic-Algorithms]].

> [!warning]+ Do not describe draft algorithms as standards
>
> FIPS 203, 204 and 205 were published as final standards in August 2024. ML-KEM, ML-DSA and SLH-DSA are their standardised names; the earlier competition names CRYSTALS-Kyber, CRYSTALS-Dilithium and SPHINCS+ refer to the submitted algorithms; see [[Post-Quantum-Cryptography]].

## Choosing a security level

Several factors influence the choice.

The sensitivity and lifetime of the data matter. A message that must remain secret for thirty years needs a level that will survive future algorithmic and hardware advances; see [[Perfect-Forward-Secrecy]].

The threat model matters. An attacker with a large budget may be able to mount attacks that a hobbyist cannot; see [[Threat-Models]] and [[Adversary-Models]].

Quantum considerations matter. Grover's algorithm reduces symmetric security by a square root, so AES-256 offers roughly 128 bits against quantum search. Shor's algorithm breaks factoring and discrete logarithms entirely, so RSA and ECC are not post-quantum secure; see [[Grover-Algorithm]] and [[Shor-Algorithm]].

Performance and message size matter. Larger parameters increase computation, bandwidth and storage. Post-quantum signatures and public keys are considerably larger than elliptic-curve equivalents, which affects protocol design; see [[Hybrid-Post-Quantum-Key-Exchange]].

Standards provide baselines. For new systems, 128 bits is the common minimum, with 256-bit symmetric options for long-term protection; see [[Cryptographic-Standards-and-Recommendations]].

## Security level versus other properties

A security level measures resistance to a defined attack, usually key recovery or forgery. It does not measure everything.

It does not cover implementation flaws. A 256-bit key stored in a log file offers no practical security; see [[Insecure-Key-Storage]].

It does not cover nonce misuse. A GCM key with a reused nonce can be compromised far more easily than $2^{128}$ work suggests; see [[Nonce-Reuse-Symmetric]].

It does not cover protocol mistakes. A downgrade attack can force the use of a weaker algorithm regardless of the available strength; see [[Downgrade-Attacks-Crypto]].

It does not cover side channels. Timing and power attacks can recover keys with far less work than the nominal level; see [[Side-Channel-Attacks]].

It does not cover the human layer. Passwords with low entropy have effective strength far below their apparent length; see [[Password-Cracking-Fundamentals]] and [[Randomness-and-Entropy]].

> [!tip]+ Reading a parameter claim
>
> Ask four questions: what security level is claimed, against which attack, under which assumptions, and as of what date? A number without those qualifiers is not a useful security statement; see [[Computational-Security]].

## A short calculation example

Suppose a system uses a 128-bit symmetric key. The expected number of trials for exhaustive search is about $2^{127}$. At a rate of one trillion trials per second, the expected time is greater than $10^{25}$ years; see the worked calculation in [[Computational-Security]].

Now suppose the same system uses SHA-256 for collision resistance. The birthday bound gives about $2^{128}$ operations to find a collision, not $2^{256}$; see [[Birthday-Bound]]. The hash output is longer than the symmetric key, but the collision security level is the same. This is the clearest demonstration that output length and security level are different concepts.

For an elliptic-curve system with a 256-bit key, the best known attacks require about $2^{128}$ operations; see [[ECC-Security-Considerations]]. For RSA, achieving the same level requires a 3072-bit modulus; see [[RSA-Security]]. All three are described as offering 128-bit security despite very different key lengths.

## How standards express strength

Standards use several related but distinct ways to describe strength, and mixing them causes errors.

Key length is the number of bits in the key. It is easy to state but misleading as a measure of security; see [[Keys-and-Keyspaces]].

Security level is the estimated work in bits to break the scheme; see the diagram above.

Security category is the NIST post-quantum labelling that compares an algorithm to a symmetric reference; see [[ML-KEM]].

Security strength in NIST SP 800-57 is the term for the expected work to mount a key search or attack, expressed in bits. NIST maps algorithm and key-size combinations to strength levels; see [[Cryptographic-Standards-and-Recommendations]].

A correct statement uses all relevant terms precisely: "AES-256 has a 256-bit key and about 256 bits of security against classical search, reduced to about 128 bits against Grover's algorithm." See [[Grover-Algorithm]].

> [!note]+ Security strength and lifetime
>
> NIST guidance relates security strength to how long information must be protected. Longer lifetimes call for higher strength; see [[Perfect-Forward-Secrecy]] and [[Post-Quantum-Cryptography]].

## Choosing parameters for a system

A practical process for choosing parameters follows a few steps.

First, decide how long the data must remain secret. A session key may need protection for minutes; a signed legal document may need decades; see [[Security-Goals]].

Second, identify adversaries with long-term recording capability. If an attacker can store traffic today, post-quantum key establishment is needed even if quantum computers do not yet exist; see [[Post-Quantum-Cryptography]].

Third, choose a baseline level. A common choice is 128 bits, with 256 bits for long-term symmetric protection; see [[Cryptographic-Standards-and-Recommendations]].

Fourth, select exact parameter sets from a standard, not from memory. Record the document and version; see [[Cryptographic-Algorithms]].

Fifth, check operational constraints. Larger post-quantum keys and signatures affect packet sizes, handshake latency and storage; see [[Hybrid-Post-Quantum-Key-Exchange]].

Sixth, document the decision with a review date; see [[Threat-Models]].

```mermaid
flowchart TD
    A["Data secrecy lifetime"] --> B["Adversary recording capability"]
    B --> C["Target security level in bits"]
    C --> D["Select standard algorithm and parameter set"]
    D --> E["Check message size and performance"]
    E --> F["Document with standard version and date"]
    F --> G["Review on standards or threat change"]
```

The diagram makes parameter selection a repeatable process rather than a matter of preference; see [[Security-Goals]].

## Historical changes in recommended levels

Recommended levels have risen steadily.

In the 1970s, a 56-bit key was considered adequate for DES; see [[History-and-Evolution-of-Cryptography]]. By the late 1990s dedicated hardware could break it in days; see [[Brute-Force-Attacks-Crypto]].

A 1024-bit RSA key was once standard; it is now disallowed because factoring advances put it within reach of well-resourced attackers; see [[RSA-Security]].

SHA-1 was widely used for signatures until collision attacks made it unsuitable; see [[SHA-1]] and [[Collision-Attacks]].

These changes explain why this note records a check date. A parameter set that is acceptable today may not be acceptable in a decade; see [[Cryptographic-Standards-and-Recommendations]].

## Worked parameter comparison

The following table makes the comparison concrete for a 128-bit target.

| Primitive | Parameter for about 128-bit security | Basis of estimate |
|---|---|---|
| Symmetric cipher | 128-bit key | Exhaustive search, about $2^{127}$ trials |
| AES with quantum attacker | 256-bit key | Grover search, about $2^{128}$ operations |
| Hash collision resistance | 256-bit output | Birthday bound, about $2^{128}$ evaluations |
| Hash preimage resistance | 128-bit output | Exhaustive search, about $2^{128}$ evaluations |
| RSA | 3072-bit modulus | Best known factoring algorithms |
| Finite-field Diffie-Hellman | 3072-bit modulus | Best known discrete logarithm algorithms |
| Elliptic-curve cryptography | 256-bit key | Generic discrete logarithm algorithms |
| Post-quantum KEM | NIST category 3 or 5 set | Best known classical and quantum attacks |
| MAC forgery | 128-bit tag | Random guessing, about $2^{-128}$ per attempt |

The table shows why questions such as "is a 256-bit key better than a 3072-bit key" are meaningless without naming the primitive; see [[Keys-and-Keyspaces]] and [[Cryptographic-Algorithms]].

> [!important]+ Security levels are not additive
>
> Combining a 128-bit cipher with a 256-bit hash does not create a 384-bit system. The overall level is the minimum across the components relevant to the attack; see [[Cryptographic-Schemes]] and [[Protocol-Design-Principles]].

## Limits of the estimates

Security levels are estimates of the best known attack, not proofs of an upper bound on all attacks.

A new algorithm can reduce the level without warning; see [[History-and-Evolution-of-Cryptography]]. Quantum algorithms change the model for specific problems; see [[Shor-Algorithm]] and [[Grover-Algorithm]]. Implementation flaws can bypass the estimate entirely; see [[Side-Channel-Attacks]].

For post-quantum schemes, the estimates are less mature because the assumptions have been studied for less time. Standards define parameter sets conservatively, and hybrid deployment reduces reliance on any single assumption; see [[Hybrid-Post-Quantum-Key-Exchange]] and [[Cryptographic-Standards-and-Recommendations]].

The level also assumes the scheme is used within its limits. Nonce reuse, excessive data under one key and cross-protocol key reuse can all reduce the effective security far below the nominal level; see [[Nonce-Reuse-Symmetric]], [[Counter-Management]], and [[Cross-Protocol-Attacks]].

## Quick reference

A 128-bit symmetric key, a 256-bit hash output for collision resistance, a 3072-bit RSA modulus, a 256-bit elliptic curve and a NIST category 3 post-quantum parameter set are commonly described as offering comparable classical security; see [[Birthday-Bound]], [[RSA-Security]], [[ECC-Security-Considerations]], and [[ML-KEM]]. Doubling a symmetric key length squares the exhaustive search work; see [[Keys-and-Keyspaces]]. A quantum attacker halves symmetric strength but eliminates RSA and elliptic-curve security entirely; see [[Shor-Algorithm]] and [[Grover-Algorithm]]. These comparisons are estimates with a date, not permanent facts; see [[Cryptographic-Standards-and-Recommendations]].

Security levels also support communication between engineers and reviewers. A sentence such as "this design targets 128-bit security against classical attackers and uses a post-quantum KEM for long-term confidentiality" conveys more than a list of algorithm names; see [[Adversary-Models]] and [[Cryptographic-Standards-and-Recommendations]]. It can be checked, compared and revisited when guidance changes.

This module ends with standards because security levels are only meaningful when tied to published parameter sets; see [[Cryptographic-Standards-and-Recommendations]]. The documents define which combinations are approved and when they were last reviewed.

## Summary

A security level is the estimated work, in bits, needed for the best known attack. It allows symmetric, hash, public-key and post-quantum parameters to be compared on one scale. Hash collision security is about half the output length, elliptic-curve keys are much shorter than RSA keys for the same level, and NIST post-quantum categories compare to AES key search or SHA collision search. A level is an estimate with a date and does not cover implementation or protocol failures.

The next note, [[Birthday-Bound]], derives the probability result that drives hash output-length choices.

## References

- [NIST SP 800-57 Part 1 Revision 5: Recommendation for Key Management](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — National Institute of Standards and Technology, 2020. Accessed 2026-11-24.
- [NIST SP 800-131A Revision 2: Transitioning the Use of Cryptographic Algorithms and Key Lengths](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-131Ar2.pdf) — National Institute of Standards and Technology, 2019. Accessed 2026-11-24.
- [FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf) — National Institute of Standards and Technology, 2024. Accessed 2026-11-24.
- [FIPS 204: Module-Lattice-Based Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf) — National Institute of Standards and Technology, 2024. Accessed 2026-11-24.
- [FIPS 205: Stateless Hash-Based Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf) — National Institute of Standards and Technology, 2024. Accessed 2026-11-24.
- [NIST Post-Quantum Cryptography Standardization](https://csrc.nist.gov/projects/post-quantum-cryptography/post-quantum-cryptography-standardization) — National Institute of Standards and Technology, current. Accessed 2026-11-24.
- [RFC 4086: Randomness Requirements for Security](https://www.rfc-editor.org/rfc/rfc4086) — Internet Engineering Task Force, 2005. Accessed 2026-11-24.
