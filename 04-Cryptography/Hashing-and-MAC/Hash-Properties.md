---
title: Hash Properties
aliases:
  - Properties of Hash Functions
  - Hash Function Requirements
tags:
  - cryptography
  - hashing
  - security-properties
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Hash Properties

> [!info]+ Key idea
>
> A hash function is judged by a small set of precise properties. Three are security properties measured in work factors (preimage, second-preimage and collision resistance); the rest are behavioral requirements such as determinism, fixed output length, efficiency, and the avalanche effect. Confusing these categories is the root of most hash design mistakes.

## Two categories of property

When someone says a hash function is "good", they usually mean a bundle of separate requirements. It helps to divide them into two groups.

Security properties answer the question "how much work must an attacker do to break a guarantee?" There are three of them: preimage resistance, second-preimage resistance, and collision resistance. They are defined by games in which a attacker tries to find inputs with a particular relationship. Their strength is measured in bits, where $k$ bits of security means about $2^k$ operations.

Behavioral properties answer the question "does the function behave like a well-mixed, stable fingerprint?" These include determinism, fixed output length, efficiency, and the avalanche effect. They are not usually assigned a work factor, but a failure in one of them can be just as damaging. A hash whose output changes when you hash the same input twice is useless even if no one can find a collision.

The notes [[Cryptographic-Hash-Functions]] and [[Introduction-to-Hash-Functions]] introduced the subject at a higher level. This note is the systematic catalogue.

## Security property 1: preimage resistance

Given a hash value $y$ drawn from the output of $H$, it must be infeasible to find any input $m$ such that $H(m) = y$. Formally, for a hash with an $n$-bit output, the expected work for the best generic attack is $2^n$ evaluations of $H$: try inputs one by one until one matches. Each trial has probability $2^{-n}$ of success, so the expected number of trials is $2^n$.

This is the one-way property. It is what protects a stored password hash when the password is drawn from a large space, though real passwords have low entropy and fall to dictionary attacks despite preimage resistance. The precise definition, attack models, and worked examples are in [[Preimage-Resistance]].

## Security property 2: second-preimage resistance

Given a specific input $m_1$, it must be infeasible to find a different input $m_2 \ne m_1$ with $H(m_2) = H(m_1)$. For a fixed target, the generic work is again about $2^n$, because the attacker is aiming at one particular output value.

A closely related scenario appears in signature attacks: if the attacker can choose $m_1$ first, they can run a birthday search to find a colliding pair and then get one member signed. That search costs about $2^{n/2}$, which is why some references quote $2^{n/2}$ as the "second-preimage" strength. The distinction matters, and [[Second-Preimage-Resistance]] explains both settings carefully.

## Security property 3: collision resistance

It must be infeasible to find any two distinct inputs $m_1 \ne m_2$ such that $H(m_1) = H(m_2)$. Because the attacker may choose both inputs, the birthday effect gives a generic cost of about $2^{n/2}$ evaluations for an $n$-bit output. A 256-bit hash therefore offers roughly 128 bits of collision security.

Collisions must exist, because the set of all possible inputs is larger than the finite set of $2^n$ outputs. The pigeonhole principle guarantees this. Security is about the difficulty of finding a pair, not about their existence. The full derivation and real-world examples are in [[Collision-Resistance]] and [[Birthday-Attacks-Hash]].

## Security strength summary

The following table is the single most useful summary in this part of the module. For an ideal hash with an $n$-bit output and no structural weaknesses:

| Goal | Work factor | Security bits | Typical example with SHA-256 |
|---|---|---|---|
| Find a preimage of a given hash | $2^n$ | $n$ | $2^{256}$ |
| Find a second preimage of a fixed message | $2^n$ | $n$ | $2^{256}$ |
| Find a collision | $2^{n/2}$ | $n/2$ | $2^{128}$ |
| Birthday-style second preimage when the first message is chosen by the attacker | $2^{n/2}$ | $n/2$ | $2^{128}$ |

The last row is the source of much confusion. It is a collision attack reused against a signature, not a true second-preimage attack against a fixed message. Both figures are correct in their own settings.

A practical consequence is that output length must be at least twice the desired collision security. If a system requires 128-bit security against all attacks, it needs a 256-bit hash. This is why SHA-256 is the common baseline and why 128-bit hashes such as MD5 can never provide more than 64 bits of collision security even if their compression functions were perfect.

## How the three properties relate

The properties are not independent. The implications are summarized below.

```mermaid
flowchart TD
    CR["Collision resistance"] --> SPR["Second-preimage resistance"]
    SPR --> NCR["No easy collisions for a fixed target"]
    CR --> NP["Collision pairs cannot be generated"]
    NR["Preimage resistance"] --> OW["One-wayness"]
    OW --> NP
    NP -. "does not imply" .-> CR
    SPR -. "does not imply" .-> PR["Preimage resistance"]
```

Collision resistance implies second-preimage resistance. If you could efficiently find a second preimage for any message you choose, you could create a collision by choosing a random message and finding its second preimage. Therefore any hash with a broken collision property also fails second-preimage resistance in the chosen-message sense.

The reverse implications do not hold. A function can be one-way and still have trivial collisions. For example, define $H(m)$ as the SHA-256 digest of $m$ with the last 8 bits forced to zero. Finding a preimage of a random output is still hard, but finding a collision needs only about $2^{32}$ trials because 32 bits of the output were discarded. Similarly, second-preimage resistance does not imply preimage resistance for all contrived functions, though it does for well-designed ones.

Because collision resistance is the hardest property to achieve and the easiest to attack, it is the first property to fail as cryptanalysis improves. MD5 and SHA-1 both retained useful preimage resistance long after their collision resistance was destroyed.

## Behavioral properties

### Determinism

The same input must always produce the same output, on any machine and at any time. Determinism is what allows a digest to be stored and compared later. It is also why a plain hash cannot be randomized: adding a random salt changes the digest. Salted hashing belongs to password storage, where randomness is introduced deliberately outside the plain hash; see [[Deterministic-Hashing]].

### Fixed output length

For a given algorithm, every digest has exactly the same length. SHA-256 always returns 32 bytes. This makes hashes convenient to store, compare, and embed in protocols. Extendable-output functions such as SHAKE relax the idea by allowing the caller to choose the length, but the length is still explicit and reproducible.

### Efficiency

A hash function must be fast enough to process large inputs. SHA-256 on modern hardware reaches hundreds of megabytes per second with hardware acceleration; BLAKE3 is faster still and can use multiple cores. Password hashing deliberately breaks this expectation by being slow, because speed is an advantage for an attacker guessing passwords.

### Avalanche effect

A small change in the input should change about half of the output bits. Flipping one input bit should not flip just one output bit, because that would let an attacker learn about the input from nearby outputs. This is the avalanche effect, measured statistically by the strict avalanche criterion. See [[Avalanche-Effect]] for the tests and a worked Python example.

### Diffusion and confusion

These two terms, borrowed from block-cipher design, apply here too. Diffusion spreads the influence of each input bit across many output bits. Confusion makes the relationship between input and output complicated and nonlinear. A compression function achieves both by mixing additions, rotations, bitwise logic, and substitutions over many rounds.

### Compression

A hash maps an unbounded domain into a finite range, so information is lost by design. This is not a bug: the digest is a compact representative, and information loss is what makes the function one-way. It also means that a digest cannot be used to reconstruct the original data.

### Public and unkeyed

A plain hash takes no secret parameter. This distinguishes it from a message authentication code, which uses a key. The lack of a key is not a weakness: a public fingerprint is often exactly what is needed. When authentication is required, use [[HMAC]] or another MAC rather than trying to make a secret hash.

## Additional properties that some functions provide

Length-extension resistance means that knowing $H(m)$ does not let you compute $H(m \parallel p \parallel x)$ for a chosen suffix $x$ without knowing $m$. Merkle-Damgård hashes such as SHA-256 lack this property; SHA-3 and BLAKE3 have it. This matters for protocol design even though it is not one of the classic three security properties.

Extendability is the ability to request an output of arbitrary length. SHAKE128 and SHAKE256 provide this. The first $k$ bits of a longer output equal the whole output when $k$ bits are requested, which is useful for key derivation and randomized algorithms.

Incremental hashing is the ability to update a digest as data arrives, without storing the whole input. All standard hashes support this through an update interface.

Parallelizability is the ability to use multiple processing cores. BLAKE3's Merkle tree allows this; Merkle-Damgård hashes are inherently sequential because each block depends on the previous chaining value.

Keying is the ability to accept a secret as part of the hash. BLAKE2 and BLAKE3 offer native keyed modes. For other hashes, HMAC is the standard wrapper.

## Demonstrating several properties in Python

The following example checks determinism, fixed length, and the avalanche effect using SHA-256. All outputs shown were produced on Python 3.11 and verified for this note.

```python
import hashlib

def digest(data: bytes) -> bytes:
    return hashlib.sha256(data).digest()

def differing_bits(a: bytes, b: bytes) -> int:
    return sum((x ^ y).bit_count() for x, y in zip(a, b))

msg1 = b"The quick brown fox jumps over the lazy dog"
msg2 = b"The quick brown fox jumps over the lazy cog"

h1 = digest(msg1)
h2 = digest(msg1)
h3 = digest(msg2)

print("deterministic:", h1 == h2)
print("digest bits:", len(h1) * 8)
print("differing output bits:", differing_bits(h1, h3))
print("h1:", h1.hex())
print("h3:", h3.hex())
```

Objective: verify in a few lines that a hash is stable, fixed-length, and sensitive to input changes. Dependencies: Python 3.11, standard library only. `bit_count()` counts the number of set bits in an integer, so XORing two digest bytes and counting set bits gives the number of positions where they differ. The two messages differ by one character, "dog" versus "cog".

Verified output:

```text
deterministic: True
digest bits: 256
differing output bits: 123
h1: d7a8fbb307d7809469ca9abcb0082e4f8d5651e46d3cdb762d02d0bf37c9e592
h3: e4c4d8f3bf76b692de791a173e05321150f7a345b46484fe427f6acc7ecc81be
```

About half of the 256 output bits changed, which is the expected avalanche behavior. One run is not a statistical test; [[Avalanche-Effect]] shows how to average over many trials.

A second short example shows why truncation reduces security. Taking only the first 32 bits of a SHA-256 digest creates a 32-bit hash whose collision work drops to roughly $2^{16}$, or about 65,000 evaluations. This is a trap in systems that shorten hashes to save space.

```python
import hashlib

full = hashlib.sha256(b"abc").digest()
short = full[:4]
print(short.hex())
```

Verified output: `ba7816bf`. This is not a secure digest; it is an illustration of the cost of truncation.

## Common mistakes

Calling a function collision resistant because no collision has been published is not sound. Absence of a published attack is weak evidence, though a long history of cryptanalysis does increase confidence.

Assuming preimage resistance protects a password is wrong when the password comes from a small space. The search space, not the hash output size, becomes the limiting factor.

Using a fast hash for password storage ignores the difference between an honest verifier and an attacker with specialized hardware. Use Argon2id.

Treating length extension as a theoretical curiosity leads to insecure MAC designs. Always use HMAC rather than a secret-prefix hash with SHA-2.

## Summary

A cryptographic hash is defined by three security properties with work factors $2^n$ for preimage, $2^n$ for second preimage against a fixed target, and $2^{n/2}$ for collisions, plus behavioral requirements of determinism, fixed length, efficiency, and avalanche behavior. Extra properties such as length-extension resistance, extendability, and keying distinguish the modern algorithms from the older ones. Each property has a dedicated note in this module for deeper study.

## Testing the properties empirically

It is natural to ask whether these properties can be verified experimentally. The honest answer is that a test can provide evidence of correctness or detect a bug, but it cannot prove security.

Determinism and fixed output length are easy to check. Hash the same input repeatedly across platforms and compare; check that the digest length never changes. Official test vectors do the same thing for correctness of the algorithm itself.

Avalanche behavior can be measured statistically, as shown in [[Avalanche-Effect]]. A good hash will flip close to half of its output bits when one input bit changes, averaged over many trials. A result far from 50 percent indicates a serious problem.

Collision and preimage resistance cannot be demonstrated directly, because the expected work is enormous. Instead, implementations are tested against published vectors, and the algorithm itself is studied by cryptanalysts. A new hash with no published attacks is not automatically secure; it is simply untested.

Negative tests matter too. An implementation should reject a salt of the wrong length, an output size outside the allowed range, or a key longer than the algorithm permits. Libraries that accept such inputs silently are a common source of bugs.

A practical test suite for a hash usually contains the algorithm's official vectors, a few vectors with long inputs that cross block boundaries, an incremental-hashing check, a check that different parameter choices give different outputs, and a timing check that compares fixed-size operations. The lab notes in Module 7 expand this into a full procedure.

## When properties fail: three short case studies

The abstract definitions become clearer when attached to real failures.

MD5 lost collision resistance first. Cryptanalysts constructed pairs of different messages with the same digest. Preimage resistance remained mostly intact, and HMAC-MD5 was not obviously broken. Yet the loss of collision resistance was enough to make MD5 unacceptable for signatures, because a signature only sees the digest. This shows that one property can fail while others survive, and that the failing property may be the one a protocol depends on.

SHA-1 followed a similar path, but the timeline was longer. A theoretical collision attack appeared in 2005, a real identical-prefix collision in 2017, and a practical chosen-prefix collision in 2020. Each step made attacks more relevant to real protocols. The chosen-prefix result was the decisive one for signatures because it let attackers control the meaning of both documents.

Length extension is a different kind of failure. It does not break any of the three classic properties of SHA-2, yet a protocol that builds a MAC as a secret-prefix hash can be defeated. This is why the behavioral and structural properties deserve as much attention as the formal security definitions.

A fourth instructive case is a short digest. Truncating SHA-256 to 32 bits does not damage the compression function at all, yet the result is trivially collidable. The property failure comes from parameter choice, not from design. It is a reminder that security is a property of the whole system, not just of the core algorithm.

## References

- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [FIPS 202: SHA-3 Standard - Permutation-Based Hash and Extendable-Output Functions](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.202.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [RFC 4270: Attacks on Cryptographic Hashes in Internet Protocols](https://www.rfc-editor.org/rfc/rfc4270) — P. Hoffman and B. Schneier, IETF, November 2005. Accessed 2026-11-24.
- [Birthday problem](https://mathworld.wolfram.com/BirthdayProblem.html) — Wolfram Research, MathWorld. Accessed 2026-11-24.
- [Python hashlib documentation](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation, current. Accessed 2026-11-24.
