---
title: Hash Length and Security
aliases:
  - Hash Output Length
  - Digest Size and Security Strength
tags:
  - cryptography
  - hashing
  - security-levels
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Hash Length and Security

> [!info]+ Key idea
>
> An $n$-bit hash gives about $n$ bits of preimage security and $n/2$ bits of collision security. This is why 256-bit hashes are the modern baseline for 128-bit security and why truncating a digest directly reduces its protection.

## The output length is the main security parameter

For a well-designed hash function, the security of the three classic properties depends mostly on the output length $n$. If no structural attack is known, the work factors are:

\[
\text{preimage} \approx 2^n, \qquad
\text{second preimage} \approx 2^n \text{ for a fixed target}, \qquad
\text{collision} \approx 2^{n/2}
\]

The collision bound is lower because the attacker may choose both inputs and benefits from the birthday effect. The derivation of the $2^{n/2}$ figure is in [[Birthday-Attacks-Hash]].

The practical consequence is a rule of thumb: output length should be at least twice the desired collision security level. A system that requires 128-bit security against all classical attacks needs a 256-bit hash. This is the main reason SHA-256 is the default choice in modern protocols.

## Security levels of common hashes

The table below assumes ideal behavior. For MD5 and SHA-1, the real collision resistance is far below the ideal value because of structural attacks.

| Algorithm | Output $n$ | Preimage (ideal) | Collision (ideal) | Recommended use |
|---|---|---|---|---|
| MD5 | 128 | $2^{128}$ | $2^{64}$ | None for security; broken collisions |
| SHA-1 | 160 | $2^{160}$ | $2^{80}$ | None for security; broken collisions |
| SHA-224 | 224 | $2^{224}$ | $2^{112}$ | Legacy constrained use |
| SHA-256 | 256 | $2^{256}$ | $2^{128}$ | Recommended |
| SHA-384 | 384 | $2^{384}$ | $2^{192}$ | Recommended |
| SHA-512 | 512 | $2^{512}$ | $2^{256}$ | Recommended |
| SHA-512/224 | 224 | $2^{224}$ | $2^{112}$ | Specialized |
| SHA-512/256 | 256 | $2^{256}$ | $2^{128}$ | Specialized |
| SHA3-224 | 224 | $2^{224}$ | $2^{112}$ | Allowed |
| SHA3-256 | 256 | $2^{256}$ | $2^{128}$ | Recommended |
| SHA3-384 | 384 | $2^{384}$ | $2^{192}$ | Recommended |
| SHA3-512 | 512 | $2^{512}$ | $2^{256}$ | Recommended |
| BLAKE2s | up to 256 | $2^{n}$ | $2^{n/2}$ | Recommended |
| BLAKE2b | up to 512 | $2^{n}$ | $2^{n/2}$ | Recommended |
| BLAKE3 | 256 | $2^{256}$ | $2^{128}$ | Recommended |
| SHAKE128 | variable | capacity-limited | about $2^{128}$ | Use with adequate output length |
| SHAKE256 | variable | capacity-limited | about $2^{256}$ | Use with adequate output length |

The 112-bit collision level of SHA-224 corresponds to NIST's long-standing minimum security strength for federal use. New designs normally choose 128 bits or more, which means a 256-bit hash.

## Why SHA-224 and SHA-512/256 exist

SHA-224 is not simply SHA-256 with eight bytes removed. It uses a different initialization value and a truncated output, so it is a distinct function. Its 224-bit output gives 112 bits of collision security. It exists mainly to match the 112-bit security level of triple DES and older 2048-bit RSA deployments in constrained environments.

SHA-512/224 and SHA-512/256 are variants of SHA-512 with different initialization values and truncated outputs. They provide the same security levels as SHA-224 and SHA-256 but use 64-bit words, which can be faster on 64-bit processors. The different initialization values prevent a simple length-extension relationship between the full and truncated versions. See [[SHA-2-Variants]] for the full comparison.

## Truncation reduces security predictably

Truncating a digest to $t$ bits produces a $t$-bit hash. All security properties scale with $t$:

\[
\text{preimage} \approx 2^t, \qquad \text{collision} \approx 2^{t/2}
\]

For example, taking 16 bytes of a SHA-256 digest gives $t = 128$, hence 128 bits of preimage security and only 64 bits of collision security. That is acceptable for some uses, such as an integrity tag in a protocol that already has collision-resistant hashes elsewhere, but it is not acceptable for digital signatures.

Taking 4 bytes gives $t = 32$, so a collision needs only about $2^{16} = 65536$ evaluations. This is trivially achievable and must never be used for security.

```python
import hashlib

full = hashlib.sha256(b"abc").digest()
print("full  :", full.hex())
print("16 B  :", full[:16].hex())
print("4 B   :", full[:4].hex())
print("bits  :", len(full) * 8, len(full[:16]) * 8, len(full[:4]) * 8)
```

Verified output on Python 3.11:

```text
full  : ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
16 B  : ba7816bf8f01cfea414140de
4 B   : ba7816bf
bits  : 256 128 32
```

Objective: see exactly what truncation does and how the bit count changes. Dependencies: Python 3.11, standard library only. The slice `full[:16]` keeps the first 16 bytes. Truncation is safe only when the resulting length is chosen deliberately and the reduced security is acceptable for the application.

## Capacity and output length in sponge functions

SHA-3 and the SHAKE functions have two relevant parameters: the rate $r$ and the capacity $c$, with state width $b = r + c$. For fixed-output SHA-3, the output length equals the requested digest size, and the capacity is twice the output length for each variant. For SHA3-256, $r = 1088$ and $c = 512$, giving roughly 256 bits of collision resistance and 256 bits of preimage resistance.

For the extendable-output functions, the security is bounded by the capacity rather than by the requested output length alone. SHAKE128 has $c = 256$, so its collision security is about $2^{128}$. SHAKE256 has $c = 512$, giving about $2^{256}$. Requesting a very short output limits preimage security to the output length, because the attacker can search over all short outputs; requesting a long output does not exceed the capacity bound.

A conservative and widely used choice is to request at least 32 bytes from SHAKE128 and at least 64 bytes from SHAKE256 when those full security levels are intended. The exact recommended minimum depends on the security property being used; consult FIPS 202 and the relevant NIST guidance for a specific protocol. The SHAKE notes in this module discuss this in more detail.

## The quantum-computing caveat

A large fault-tolerant quantum computer would change the work factors.

Grover's algorithm (a quantum search technique) finds a preimage of an $n$-bit hash in about $2^{n/2}$ operations, halving the exponent. A 256-bit hash would then give about 128 bits of preimage security, which remains substantial.

Quantum collision algorithms, notably the work by Brassard, Høyer, and Tapp, find collisions in about $2^{n/3}$ queries, which is better than the classical $2^{n/2}$ but still exponential. A 256-bit hash would give roughly 85 bits of collision security against such an attack.

These results are theoretical for current hardware; no quantum computer of the required scale exists. They are the reason cryptographers prefer larger hashes and why post-quantum standards use SHA-512 or SHAKE256 in several places. For a beginner, the practical conclusion is simple: 256 bits is a safe baseline today and remains comfortable against known quantum attacks.

## Choosing an output length

A short decision process works for most applications.

If you need a general-purpose integrity hash or a digest for signatures, choose 256 bits or more. SHA-256 or SHA3-256 is appropriate.

If you need a larger collision margin, such as for long-term signatures, choose 384 or 512 bits. SHA-384, SHA-512, SHA3-384, or SHA3-512 are appropriate.

If you need a variable-length output for key derivation or randomized algorithms, use SHAKE128 or SHAKE256 with an output length appropriate to the required security.

If you are matching a legacy format, you may be forced to use a shorter hash. Document the reduced security and never extend it to new uses.

If you are storing passwords, output length is the wrong knob. Use Argon2id with a salt and a work factor; the security comes from slowness and memory use, not from digest size.

## The diagram

The diagram below shows how output length feeds into the three work factors.

```mermaid
flowchart TD
    N["Hash output length n bits"] --> P["Preimage work about 2 to the n"]
    N --> S["Second preimage work about 2 to the n"]
    N --> C["Collision work about 2 to the n over 2"]
    C --> R["Rule: choose n at least twice the needed collision security"]
```

The relationship is exponential, so adding 32 output bits multiplies the work by $2^{32}$. This is why a relatively small increase in digest length has such a large effect on security.

## Common mistakes

Assuming that a 128-bit hash gives 128 bits of collision security is wrong; it gives about 64.

Truncating a digest to save bandwidth without recalculating the security level is dangerous.

Assuming longer is always better without considering speed and protocol constraints. A 512-bit hash is not necessary for most applications and can slow down constrained devices.

Confusing the output length with the internal state size. BLAKE3 has a 256-bit output but a larger internal chaining value; SHA-3's state is 1600 bits regardless of output size.

Assuming that quantum computers make all hashes useless. They reduce exponents but do not break 256-bit hashes outright.

## Summary

Output length determines the work factors of a hash: $2^n$ for preimage and second preimage against a fixed target, and $2^{n/2}$ for collisions. Hence 256-bit hashes deliver 128-bit collision security and are the modern baseline. Truncation reduces security in proportion to the bits kept. Sponge functions add the capacity as a second bound, and quantum algorithms reduce but do not eliminate the security margin of standard hash lengths.

## Deriving security levels from output length

The relationship between bits and work is exponential, which makes it easy to underestimate. A few worked calculations help.

Suppose a system requires 128 bits of collision security. The collision work for an $n$-bit hash is about $2^{n/2}$, so $n/2 \ge 128$ and $n \ge 256$. SHA-256 and SHA3-256 meet this exactly. SHA-224 gives only 112 bits of collision security and is therefore below the target.

Suppose instead the requirement is 80 bits of collision security, which might be acceptable for a short-lived, low-value token. Then $n \ge 160$, so SHA-1's output length would be sufficient in principle. In practice SHA-1 is broken structurally, so one would choose SHA3-224 or a truncated SHAKE output instead. Output length sets the ceiling; structural attacks can lower the actual security below it.

For preimage security, the requirement maps directly to $n$. A 128-bit random token hashed with SHA-256 retains about 128 bits of preimage security, because the input entropy is the limiting factor. A 256-bit random token retains about 256 bits.

A useful formula for the required output is:

\[
n \ge \max(S_{\text{preimage}},\, 2 \cdot S_{\text{collision}})
\]

where $S_{\text{preimage}}$ and $S_{\text{collision}}$ are the required preimage and collision security levels in bits. For most systems the collision term dominates.

## Standards guidance in context

NIST defines approved security strengths in SP 800-57 and related guidance. The traditional minimum for federal use has been 112 bits, which aligns with the 224-bit hash variants. New systems typically choose 128 bits or more.

FIPS 180-4 specifies the SHA-2 family, including the truncated variants that were added to give 112-bit and 128-bit collision levels using the SHA-512 engine. FIPS 202 specifies SHA-3 and SHAKE, where capacity rather than output length sets the collision bound.

For digital signatures, the effective security strength of the whole scheme is limited by the hash's collision resistance. This is why a 2048-bit RSA key with SHA-256 does not give 256 bits of signature security; the hash caps it at 128 bits.

When a protocol combines a hash with other primitives, the overall security is the minimum of the components. A 512-bit hash paired with a 128-bit cipher yields a system whose symmetric security is 128 bits, unless the protocol needs the hash's full collision strength for some other purpose.

## The effect of truncation on different properties

Truncation does not affect all uses equally. This nuance matters when a short digest is unavoidable.

For a collision-resistant commitment, cutting from 256 to 128 bits drops collision work from $2^{128}$ to $2^{64}$. That is usually unacceptable for a long-lived commitment.

For an integrity tag in a protocol that already has a MAC, a 64-bit digest may be harmless, because an attacker cannot forge the MAC even if they find a hash collision. The hash is then being used as a shortening function, not as the security boundary.

For a cache key or a hash table index, collision work is irrelevant in the cryptographic sense. Fast non-cryptographic hashes are appropriate, and truncating a cryptographic hash is unnecessary overhead.

For a file identifier shown to users, a short prefix such as the first 12 hexadecimal characters is convenient for humans. Git does this for display. The system must still store and compare the full digest; the short form is only a label, and collisions in the short form are expected with enough objects.

This distinction between a security digest and a human-readable prefix is a common source of confusion. Always ask whether the shortened value is used for a decision or only for display.

## Quick reference table

The following table converts a required collision security level into a minimum output length.

| Required collision security | Minimum output length | Suitable algorithms |
|---|---|---|
| 64 bits | 128 bits | None recommended for security |
| 112 bits | 224 bits | SHA-224, SHA-512/224, SHA3-224 |
| 128 bits | 256 bits | SHA-256, SHA-512/256, SHA3-256, BLAKE3 |
| 192 bits | 384 bits | SHA-384, SHA3-384 |
| 256 bits | 512 bits | SHA-512, SHA3-512 |

A 64-bit collision level appears in the table only as a warning. SHA-224 is the smallest output normally seen in approved systems, and even then designers often prefer 256 bits because the cost difference is negligible.

Truncating a standard digest to reach one of these lengths is acceptable only if the reduced collision work is genuinely sufficient. A 128-bit truncation of SHA-512 gives 64 bits of collision security, which is not appropriate for signatures.

## A note on legacy lengths

Older systems often use 128-bit or 160-bit digests because they were considered adequate when designed. MD5 and SHA-1 are the best known, but other legacy hashes have similar lengths.

The output length alone does not prove a hash is broken. A hypothetical 160-bit hash with no structural weaknesses would still give 80 bits of collision security, which might be enough for a short-lived, low-value application. In practice, however, legacy hashes were designed decades ago and have usually received enough cryptanalysis to reveal structural problems. Retiring them is simpler than arguing about their remaining margin.

For any new design, there is no reason to choose a digest shorter than 256 bits. The storage cost is a few dozen bytes, and the security benefit is substantial.

## References

- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [FIPS 202: SHA-3 Standard - Permutation-Based Hash and Extendable-Output Functions](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.202.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [NIST SP 800-208: Recommendation for Stateful Hash-Based Signature Schemes](https://csrc.nist.gov/pubs/sp/800/208/final) — National Institute of Standards and Technology, October 2020. Accessed 2026-11-24.
- [NIST IR 8105: Report on Post-Quantum Cryptography](https://csrc.nist.gov/pubs/ir/8105/final) — National Institute of Standards and Technology, March 2016. Accessed 2026-11-24.
- [Python hashlib documentation](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation, current. Accessed 2026-11-24.
