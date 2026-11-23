---
title: Hash Comparison
aliases:
  - Hash Function Comparison
  - Choosing a Hash Function
tags:
  - cryptography
  - hashing
  - comparison
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Hash Comparison

> [!info]+ Key idea
>
> All modern hashes provide deterministic fingerprints, but they differ in output length, construction, speed, standards status, and resistance to length extension. Choose by required security level first, then by standards and platform constraints; never select MD5 or SHA-1 for any security use.

## Why comparison matters

The hash landscape contains deprecated algorithms, approved standards, and fast modern designs with different trade-offs. A reader who understands each note in this module still needs a way to decide which algorithm to use in a real system.

This note synthesises the earlier material into comparison tables and a decision process. It does not repeat the internal details of each algorithm; those live in [[MD5]], [[SHA-1]], [[SHA-2]], [[SHA-2-Variants]], [[SHA-3]], [[SHAKE128]], [[SHAKE256]], [[BLAKE2]], and [[BLAKE3]].

## Complete algorithm comparison

| Algorithm | Output | Block or rate | Construction | Rounds | Collision work | Length extension | Status |
|---|---|---|---|---|---|---|---|
| MD5 | 128 bit | 512 bit | Merkle-Damgård | 64 steps | Broken, practical | Vulnerable | Deprecated |
| SHA-1 | 160 bit | 512 bit | Merkle-Damgård | 80 steps | Broken, practical | Vulnerable | Retired, phase-out by 2030 |
| SHA-224 | 224 bit | 512 bit | Merkle-Damgård | 64 | $2^{112}$ | Vulnerable | Approved |
| SHA-256 | 256 bit | 512 bit | Merkle-Damgård | 64 | $2^{128}$ | Vulnerable | Recommended |
| SHA-384 | 384 bit | 1024 bit | Merkle-Damgård | 80 | $2^{192}$ | Vulnerable | Recommended |
| SHA-512 | 512 bit | 1024 bit | Merkle-Damgård | 80 | $2^{256}$ | Vulnerable | Recommended |
| SHA-512/224 | 224 bit | 1024 bit | Merkle-Damgård | 80 | $2^{112}$ | Vulnerable | Approved |
| SHA-512/256 | 256 bit | 1024 bit | Merkle-Damgård | 80 | $2^{128}$ | Vulnerable | Recommended |
| SHA3-224 | 224 bit | 1152 bit rate | Sponge | 24 | $2^{112}$ | Resistant | Approved |
| SHA3-256 | 256 bit | 1088 bit rate | Sponge | 24 | $2^{128}$ | Resistant | Recommended |
| SHA3-384 | 384 bit | 832 bit rate | Sponge | 24 | $2^{192}$ | Resistant | Recommended |
| SHA3-512 | 512 bit | 576 bit rate | Sponge | 24 | $2^{256}$ | Resistant | Recommended |
| SHAKE128 | Variable | 1344 bit rate | Sponge | 24 | about $2^{128}$ | Resistant | Recommended as XOF |
| SHAKE256 | Variable | 1088 bit rate | Sponge | 24 | about $2^{256}$ | Resistant | Recommended as XOF |
| BLAKE2b | up to 512 bit | 1024 bit | HAIFA-like | 12 | $2^{n/2}$ | Resistant | Widely used, not FIPS |
| BLAKE2s | up to 256 bit | 512 bit | HAIFA-like | 10 | $2^{n/2}$ | Resistant | Widely used, not FIPS |
| BLAKE3 | 256 bit, extendable | 512 bit block | Merkle tree | 7 | $2^{128}$ | Resistant | Widely used, not FIPS |

The "rounds" column is approximate across families, because a round means different amounts of work. SHA-2's 64 rounds are small operations on 32-bit words, while SHA-3's 24 rounds operate on a 1600-bit state.

## Standards status

NIST's FIPS 180-4 specifies SHA-1 and the SHA-2 family. FIPS 202 specifies SHA-3 and SHAKE. NIST SP 800-185 specifies SHA-3-derived functions such as KMAC and cSHAKE.

The IETF specifies MD5 in RFC 1321, BLAKE2 in RFC 7693, and HMAC in RFC 2104. BLAKE3 is specified by the BLAKE3 project and the Community Cryptography Specification Project, not by NIST or the IETF.

Standards status matters for procurement, compliance, and interoperability. A system that must use FIPS-validated cryptography cannot simply choose BLAKE3 because it is faster.

## Deprecation summary

MD5's collision resistance was destroyed by the Wang attacks in 2004 and 2005, with practical chosen-prefix collisions by 2007 and real-world certificate forgeries in 2008 and 2010. RFC 6151 states that MD5 is no longer acceptable where collision resistance is required. It remains acceptable only as a non-security checksum.

SHA-1's collision resistance was broken by the 2017 SHAttered collision and the 2020 chosen-prefix collision. NIST announced on 15 December 2022 that SHA-1 should be phased out of all specified protocols by 31 December 2030, with a planned FIPS 180-5 that removes the SHA-1 specification. Modern browsers and certificate authorities already reject SHA-1 signatures.

Neither algorithm should appear in a new design. Migration away from SHA-1 in legacy systems should be planned well before the 2030 deadline.

## Security level selection

The first question is the required collision security, because hash outputs must be roughly twice as long as the desired collision strength.

- For 112-bit collision security, use a 224-bit hash: SHA-224, SHA-512/224, or SHA3-224.
- For 128-bit collision security, use a 256-bit hash: SHA-256, SHA-512/256, or SHA3-256.
- For 192-bit collision security, use SHA-384 or SHA3-384.
- For 256-bit collision security, use SHA-512 or SHA3-512.

Preimage security equals the output length for these hashes, so a 256-bit hash gives 256 bits of preimage security. The apparent mismatch with the 128-bit collision figure is the birthday effect, explained in [[Birthday-Attacks-Hash]].

For most applications, 128-bit collision security is plenty. SHA-256 is the default choice.

## Speed and platform considerations

Speed depends on hardware, input size, and implementation quality.

SHA-256 is very fast on x86 processors with SHA-NI instructions. SHA-512 is faster than SHA-256 on many 64-bit CPUs because it processes twice as much data per block, despite using larger words.

SHA-3 is efficient in dedicated hardware and acceptable in software, but often slower than SHA-2 on general-purpose CPUs without specialized instructions.

BLAKE2 and BLAKE3 are fast in software. BLAKE3 is fastest on large inputs because it can use multiple cores and SIMD lanes.

For short messages, setup cost dominates and differences shrink. Benchmark on the target platform.

## Keyed use and length extension

If a system needs authentication, it needs a MAC, not a bare hash.

HMAC works with any hash, including SHA-2 and SHA-3. HMAC-SHA256 is the most common choice and has strong security proofs.

BLAKE2 and BLAKE3 have native keyed modes that avoid the HMAC wrapper. KMAC is the standardized SHA-3-based MAC defined in NIST SP 800-185.

Never build a MAC as $H(secret \parallel message)$ with SHA-2 or any Merkle-Damgård hash. Length extension lets an attacker append data without knowing the secret. SHA-3 and BLAKE-based hashes resist length extension, but a proper MAC construction is still the right choice.

## Variable output

If the application needs arbitrary-length output, use an extendable-output function.

SHAKE128 gives about 128 bits of security with a 256-bit capacity. SHAKE256 gives about 256 bits with a 512-bit capacity. Both are FIPS 202 standards.

BLAKE3 also provides extendable output and is faster, but it is not a FIPS standard.

Request an output length appropriate to the security level. Thirty-two bytes for SHAKE128 and sixty-four bytes for SHAKE256 are conservative choices, as discussed in [[Hash-Length-and-Security]].

## Decision diagram

```mermaid
flowchart TD
    START["Select a hash"] --> Q0["Security use or only accidental-corruption check?"]
    Q0 -->|"only corruption check"| CRC["A simple checksum may be enough"]
    Q0 -->|"security use"| Q1["Need FIPS approved algorithm?"]
    Q1 -->|"yes"| Q2["Need variable length output?"]
    Q1 -->|"no"| Q3["Need parallel hashing or highest speed?"]
    Q2 -->|"yes"| SK["SHAKE128 or SHAKE256"]
    Q2 -->|"no"| S2["SHA-256 or SHA3-256"]
    Q3 -->|"yes"| B3["BLAKE3"]
    Q3 -->|"no"| B2["BLAKE2b or BLAKE2s"]
    S2 --> Q4["Need 256-bit collision margin?"]
    Q4 -->|"yes"| S512["SHA-512 or SHA3-512"]
```

## Migration guidance

Migrating from MD5 or SHA-1 depends on the use.

For digital signatures, replace $H$ with SHA-256 or SHA3-256 and re-sign. Old signatures under the broken hash may remain valid in legacy verifiers, so a transition period with dual verification is often needed.

For HMAC-MD5 or HMAC-SHA1, move to HMAC-SHA256. The migration is usually a configuration change.

For password hashes, do not simply switch the hash name. Move to Argon2id with a per-user salt and a work factor, and rehash on next login.

For Git object identifiers, use a tool-supported SHA-256 transition and collision detection. Do not attempt a manual rewrite.

For stored integrity baselines, recompute all hashes with the new algorithm and keep the old values only as historical records.

## Quantum considerations

Large fault-tolerant quantum computers would reduce preimage work by Grover's algorithm to about $2^{n/2}$ and collision work by quantum collision algorithms to about $2^{n/3}$. A 256-bit hash would then offer roughly 128 bits of preimage security and 85 bits of collision security, still large margins. SHA-512 and SHA3-512 retain more headroom.

These are theoretical considerations for future planning, not a reason to abandon current hashes. Post-quantum standards use SHA-2 and SHAKE internally, which is strong evidence that these primitives remain suitable.

## Common mistakes

Choosing a hash by speed alone. MD5 is fast and broken; BLAKE3 is fast and secure, but not FIPS-approved.

Assuming all 256-bit hashes have the same internal security. Construction matters for length extension and structural attacks.

Using a truncated digest without reducing the security estimate.

Assuming SHA-2 and SHA-3 are interchangeable in a byte-for-byte sense. Different algorithms give different digests, so a migration requires rehashing.

Treating a hash as a signature or a MAC. It provides neither identity nor authentication by itself.

## Summary

For new systems, SHA-256 is the default choice, SHA-3 is the structurally diverse alternative, SHAKE is the standard XOF, and BLAKE2 or BLAKE3 are fast non-FIPS options with native keyed modes. MD5 and SHA-1 must not be used for security. Choose output length from the required collision security, use HMAC or a native keyed mode for authentication, and plan migration of legacy hashes well before NIST's 2030 SHA-1 deadline.

## A use-case matrix

The table below maps common tasks to appropriate choices. It assumes no FIPS constraint unless stated.

| Task | Good choice | Reason | Avoid |
|---|---|---|---|
| File integrity, no adversary | SHA-256 or BLAKE3 | Fast, reliable | Any hash for authenticity |
| Software download verification | SHA-256 with signed digest | Detects corruption and tampering | MD5, SHA-1 |
| TLS handshake and records | SHA-256 or SHA-384 per standard | Protocol defines the suite | Custom choices |
| Digital signatures | SHA-256, SHA3-256, SHA-512 | Needs collision resistance | MD5, SHA-1, 224-bit if avoidable |
| Message authentication | HMAC-SHA256, KMAC, keyed BLAKE3 | Uses a secret properly | Plain hash of secret and message |
| Password storage | Argon2id with salt | Slow and memory-hard | Any fast hash |
| Key derivation | HKDF, KMAC, SHAKE with labels | Structured and analysed | Raw hash of a password |
| Content addressing | SHA-256 or BLAKE3 | Stable identifiers | Truncated or broken hashes |
| Long pseudorandom streams | SHAKE256 or BLAKE3 XOF | Variable output | Fixed hash with counters |
| FIPS-regulated system | SHA-2, SHA-3, SHAKE, HMAC | Approved algorithms | BLAKE2, BLAKE3 |

The avoid column is as important as the good-choice column. Many failures come from using a perfectly good primitive in the wrong role.

## Standards compliance in practice

A FIPS-regulated environment must use algorithms approved in FIPS 180-4, FIPS 202, and related documents. That includes SHA-1 for legacy verification only, the SHA-2 family, SHA-3, and SHAKE. HMAC with an approved hash is also approved.

BLAKE2 and BLAKE3 are not FIPS-approved, even though they are secure and widely used. A product that needs a FIPS certificate cannot simply swap them in. Check the validation status of the module as well as the algorithm, because a validated module may only support a subset of operations.

IETF protocols often specify algorithm suites in RFCs. TLS 1.3, for example, defines which hashes may be used with which cipher suites. An implementation that chooses a different hash is not interoperable, regardless of its security.

When a standard mandates an algorithm, document the reason in the design notes. Future maintainers may wonder why a slower hash was chosen and may otherwise "improve" it incorrectly.

## Migration case studies

A certificate authority moving from SHA-1 to SHA-256 must reissue certificates because the signature covers the digest. During the transition, verifiers must accept both until old certificates expire. The critical detail is that the hash change is part of the signed structure, not just a configuration flag.

A web application moving from unsalted SHA-1 password hashes to Argon2id cannot compute the new hash from the old one. It must wait for each user's next successful login, verify the old hash, then store a new Argon2id hash and mark the record for migration. Accounts that never log in remain on the old scheme, so a cutoff date is needed.

A build system moving from MD5 to SHA-256 for artifact identifiers must consider existing caches. Old artifacts have old names, so either the system recomputes all hashes or supports both identifiers for a transition period.

A protocol moving from SHA-1 to SHA-3 for a commitment scheme must reissue commitments, because digests change completely. There is no way to translate a SHA-1 commitment into a SHA-3 commitment without the original data.

These examples share a theme: migration is mostly about data and interoperability, not about calling a different library function. Plan the transition before the old algorithm fails completely.

## Final selection rules

A short set of rules covers most decisions.

Use SHA-256 as the default for new systems. It is approved, fast, and gives 128-bit collision security.

Use SHA3-256 when a structurally independent design is wanted or when SHAKE is needed elsewhere.

Use SHA-512 or SHA3-512 when a larger long-term margin is justified.

Use SHAKE128 or SHAKE256 when variable output is genuinely required, with an output length appropriate to the security level.

Use BLAKE2 or BLAKE3 when FIPS compliance is not required and speed or native keying matters.

Never use MD5 or SHA-1 for security, and plan migration of legacy systems well before the SHA-1 phase-out deadline.

Treat a hash as one component of a system. Its security depends on how inputs are encoded, how outputs are stored, and whether a key or signature is used to provide authentication.

## References

- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [FIPS 202: SHA-3 Standard - Permutation-Based Hash and Extendable-Output Functions](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.202.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [RFC 6151: Updated Security Considerations for the MD5 Message-Digest and the HMAC-MD5 Algorithms](https://www.rfc-editor.org/rfc/rfc6151) — S. Turner and L. Chen, IETF, March 2011. Accessed 2026-11-24.
- [NIST Retires SHA-1 Cryptographic Algorithm](https://www.nist.gov/news-events/news/2022/12/nist-retires-sha-1-cryptographic-algorithm) — National Institute of Standards and Technology, December 15 2022. Accessed 2026-11-24.
- [RFC 7693: The BLAKE2 Cryptographic Hash and Message Authentication Code (MAC)](https://www.rfc-editor.org/rfc/rfc7693) — M. Saarinen and J.-P. Aumasson, IETF, November 2015. Accessed 2026-11-24.
- [NIST SP 800-185: SHA-3 Derived Functions - cSHAKE, KMAC, TupleHash and ParallelHash](https://csrc.nist.gov/pubs/sp/800/185/final) — National Institute of Standards and Technology, December 2016. Accessed 2026-11-24.
