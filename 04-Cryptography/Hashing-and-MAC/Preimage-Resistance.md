---
title: Preimage Resistance
aliases:
  - One-Way Property of Hashes
  - One-Way Hash
tags:
  - cryptography
  - hashing
  - security-properties
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Preimage Resistance

> [!info]+ Key idea
>
> Preimage resistance is the one-way property of a hash: given only a digest, an attacker cannot find any input that produces it. For an ideal $n$-bit hash the work is about $2^n$ evaluations, so a 256-bit hash gives 256 bits of preimage security.

## Definition

Let $H$ be a hash function with an $n$-bit output. Preimage resistance says that given a hash value $y$ that is the output of $H$ on some (perhaps unknown) message, it is computationally infeasible to find any input $m$ such that:

\[
H(m) = y
\]

The word "any" is important. The attacker does not need to find the original input, only some input that maps to the same digest. Because the input space is much larger than the output space, many such preimages exist for typical hash values. The point is that none of them can be found efficiently.

The term comes from the mathematical idea of an image. If $y = H(m)$, then $m$ is a preimage of $y$. A one-way function is easy to evaluate in the forward direction but infeasible to invert, which is exactly what preimage resistance expresses.

In protocol terms, preimage resistance protects situations where the hash is published but the input is meant to stay secret. A stored password hash is the standard example. If an attacker reads the stored digest, preimage resistance says they cannot compute a password from it directly.

## The formal game

Security definitions are often written as games between a challenger and an attacker. For preimage resistance:

1. The challenger picks a message $m$ at random from a large domain and computes $y = H(m)$.
2. The challenger gives $y$ to the attacker.
3. The attacker outputs a candidate $m'$.
4. The attacker wins if $H(m') = y$.

The hash is preimage resistant if every efficient attacker wins with only negligible probability. The random choice of $m$ in step 1 matters: it prevents a definition that is trivially satisfied by a function that is easy to invert only on a few special outputs.

There is a variant called everywhere preimage resistance, where the target $y$ is any $n$-bit string, not necessarily an actual output. This distinction rarely matters for well-designed hashes, but it appears in formal treatments.

## Deriving the $2^n$ work factor

For an ideal hash, each trial input behaves like an independent uniform draw from the $2^n$ possible outputs. The probability that a single guess hits the target is:

\[
P(\text{success in one try}) = \frac{1}{2^n} = 2^{-n}
\]

If an attacker tries $q$ distinct inputs, the probability that at least one hits the target is:

\[
P(\text{success}) = 1 - \left(1 - 2^{-n}\right)^q
\]

Using the approximation $(1 - x)^q \approx 1 - qx$ for small $x$, this becomes:

\[
P(\text{success}) \approx q \cdot 2^{-n} = \frac{q}{2^n}
\]

Setting $P = 0.5$ gives $q \approx 2^{n-1}$, and setting $P \approx 1$ gives $q \approx 2^n$. That is where the $2^n$ figure comes from. It is an expected work, not a guarantee: an attacker might get lucky on the first try, but the chance is only $2^{-n}$.

For SHA-256, $n = 256$, so a generic preimage search needs about $2^{256}$ evaluations. To put that number in perspective, even a machine performing one trillion ($10^{12} \approx 2^{40}$) hashes per second would need about $2^{216}$ seconds, vastly longer than the age of the universe.

For a 64-bit hash, the same search needs about $2^{64}$ evaluations, which is at the edge of feasibility for a large distributed attacker. This is why output length matters so much, and why short hashes must never be used for security.

> [!note]+ Preimage and second preimage compared
>
> Both require about $2^n$ work for an ideal hash, but the games differ. A preimage attack starts with only a digest. A second-preimage attack starts with a specific message and must find a different one with the same digest. See [[Second-Preimage-Resistance]].

## The search process

The diagram below shows a brute-force preimage search. Each candidate is hashed and compared with the target; only a match ends the loop.

```mermaid
flowchart TD
    T["Target digest y"] --> C["Choose candidate input m"]
    C --> H["Compute H(m)"]
    H --> Q{"H(m) equals y?"}
    Q -->|"no"| C
    Q -->|"yes"| W["Preimage found"]
```

The loop has no shortcuts for an ideal hash. A real hash may have structural weaknesses that allow a smarter search, which is why cryptanalysis matters.

## A toy brute-force example

A full 256-bit preimage search is impossible to demonstrate, so the next example uses a deliberately tiny 8-bit hash formed by taking the first byte of SHA-256. This is educational only and is not secure.

```python
import hashlib

def tiny_hash(m: bytes) -> bytes:
    return hashlib.sha256(m).digest()[:1]

target_message = b"secret-42"
target = tiny_hash(target_message)

print("target byte:", target.hex())

for i in range(10000):
    candidate = f"try-{i}".encode()
    if tiny_hash(candidate) == target:
        print("found:", candidate.decode(), "after", i + 1, "trials")
        break
```

Objective: make the search loop and the meaning of a preimage visible with numbers small enough to observe. Dependencies: Python 3.11, standard library only. `digest()[:1]` keeps the first byte, producing an 8-bit hash. The loop tries candidates of the form `try-0`, `try-1`, and so on. There is no guarantee that a match appears within any fixed number of trials, but with 256 possible outputs the expected wait is about 256 trials.

Verified output on Python 3.11:

```text
target byte: b0
found: try-750 after 751 trials
```

The digest `b0` is the first byte of the SHA-256 hash of `secret-42`, which is `b0c3080370a33d3dd5af0ee9c3f0d328f2f87a5de7eb1eea31dc38da9151730d`. The found input is not the original message; it is a different input with the same truncated digest. That is exactly the definition of a preimage: any input will do. If you rerun the code with a different target message, the matching trial number will change.

The expected number of trials for an 8-bit hash is $2^8 = 256$. The observed 751 is a normal statistical fluctuation. Repeating the experiment many times and averaging would approach 256.

## Preimage resistance of real algorithms

### MD5

MD5 produces a 128-bit digest, so a generic preimage search costs about $2^{128}$. MD5's collision resistance is completely broken, but that does not automatically break preimage resistance. RFC 6151 notes a published preimage attack with complexity about $2^{123.4}$, which is faster than exhaustive search but still far beyond practical reach. The important lesson is that a broken collision property and a broken preimage property are different things.

MD5 should still not be used for security, because many protocols need collision resistance and the published attacks are cheap. But the reason to retire it is not that its one-wayness has collapsed.

### SHA-1

SHA-1 produces a 160-bit digest. Its collision resistance was destroyed by the 2017 SHAttered collision and the 2020 chosen-prefix attacks described in [[SHA-1]]. Full-round SHA-1 has no known practical preimage attack; the best published results remain far from feasibility. Nevertheless, NIST announced in December 2022 that SHA-1 should be phased out of all specified protocols by the end of 2030, and new designs should use SHA-2 or SHA-3.

### SHA-2, SHA-3, BLAKE2 and BLAKE3

No published attack finds preimages of full-round SHA-256, SHA-512, SHA-3, SHAKE, BLAKE2, or BLAKE3 with work close to the generic bounds. Their preimage strengths are essentially their output lengths in bits, subject to the caveat about extendable-output functions discussed in the SHAKE notes.

### Truncated and short hashes

Truncating a digest reduces preimage security exactly in proportion to the number of bits kept. A 256-bit digest cut to 64 bits offers only 64 bits of preimage resistance. Systems that store shortened hashes for space reasons must accept that trade-off explicitly.

## What preimage resistance does not guarantee

This is the most practically important section of the note, because password storage is where preimage resistance is most often misunderstood.

If a password is chosen from a space of only $2^{40}$ possibilities, an attacker can try all of them regardless of whether the hash has 256-bit preimage resistance. Hash function strength cannot create entropy that was not in the input. The effective security is the minimum of the input entropy and the hash's preimage strength.

This is why password hashing uses slow, memory-hard functions such as Argon2id: they reduce the number of guesses an attacker can test per second. Salting prevents precomputation and forces the attacker to attack each account separately. See [[Password-Hashing]] and [[Salt]] in the later part of Module 4.

Preimage resistance also does not stop an attacker who already knows the input. If a digest is published together with the message, there is nothing to invert. The hash only demonstrates that the message has not changed.

Finally, preimage resistance does not imply collision resistance. A function can be hard to invert while having easily found pairs that collide. Constructing such a function is easy: take a strong hash and discard some output bits.

## Security implications and design rules

Choose an output at least as long as the required preimage security. A system needing 128-bit security against inversion needs at least 128 output bits, but because collision resistance usually matters too, 256 bits is the normal minimum.

Never rely on a hash alone to protect a low-entropy secret. Use a password-hashing scheme with a salt and a work factor.

Use maintained libraries and standard algorithms. The toy hash in the example exists only for teaching.

When verifying a digest supplied by someone else, compare it in constant time if it is security-sensitive, to avoid leaking information through timing. This applies more strongly to MACs; see [[Timing-Safe-Comparison]].

## Summary

Preimage resistance says that a digest cannot be inverted to any input that produces it. For an ideal $n$-bit hash the work is $2^n$, derived from the fact that each guess succeeds with probability $2^{-n}$. MD5 and SHA-1 retain substantial, though reduced, preimage resistance even though their collision resistance is broken. Real-world password security depends as much on input entropy and hashing speed as on the primitive's theoretical one-wayness.

## Search probability in more detail

The estimate of $2^n$ work is an expectation, but an attacker may want to know the probability of success after a specific number of trials. That probability is:

\[
P(\text{success after } q \text{ trials}) = 1 - (1 - 2^{-n})^q
\]

For $q$ much smaller than $2^n$, the expression simplifies to approximately $q / 2^n$. This linear region is where most realistic searches sit. For example, an attacker trying $2^{40}$ inputs against a 128-bit hash has a success probability of about $2^{40} / 2^{128} = 2^{-88}$, which is negligible.

At the other extreme, when $q = 2^n$, the probability is $1 - (1 - 2^{-n})^{2^n}$, which approaches $1 - e^{-1} \approx 0.632$. To reach a 90 percent chance, the attacker needs about $2.3 \cdot 2^n$ trials. These constants do not change the security level, which is conventionally quoted as the work for a 50 percent chance, but they are useful when reasoning about bounded adversaries.

Another detail is that the trials must be distinct in an ideal analysis. Repeating the same input wastes work, because the hash is deterministic. Real attackers therefore generate inputs systematically, for example by incrementing a counter or enumerating a word list.

The presence of many preimages does not help the attacker unless they can be found. For an $n$-bit output and a message space of $2^m$ elements with $m > n$, each digest has about $2^{m-n}$ preimages on average. All of them are equally hard to find by generic search, because finding one still requires about $2^n$ trials if the search space is uniformly covered.

## What preimage resistance means for protocols

A protocol designer should ask exactly which secret is protected by preimage resistance and how much entropy that secret has.

In password verification, the stored value is a hash of a low-entropy input. Preimage resistance says the attacker cannot invert the hash, but the attacker does not need to invert it; they guess passwords and hash the guesses. The relevant security parameter is therefore the entropy of the password and the speed of the password-hashing function, not just the digest length.

In hash-based token systems, a random token of 128 bits is hashed and only the digest is stored. An attacker who steals the digest needs about $2^{128}$ work to find a token by brute force, assuming the token is uniformly random. If the token were a four-digit number, the hash length would be irrelevant.

In commitment schemes, one party publishes $H(r \parallel m)$ and later reveals $r$ and $m$. Preimage resistance prevents an observer from learning $m$ before the reveal, provided $r$ has enough entropy. A short or predictable $r$ destroys the hiding property even with a perfect hash.

In random-oracle-based constructions, preimage resistance is often assumed as part of the ideal-hash model. Proofs may require the hash to behave like a random function rather than merely being one-way. When reading such proofs, note the exact assumption; one-wayness alone is weaker.

These examples share a rule: the security of a system is the minimum of the primitive's strength and the entropy or unpredictability of the inputs it protects. A strong hash cannot compensate for weak inputs.

## Numerical scales for intuition

It helps to convert a few powers of two into physical terms. A machine performing one billion hashes per second needs about 36 years to complete $2^{58}$ operations, and about 36 thousand years for $2^{68}$. Reaching $2^{128}$ is not merely difficult; it is beyond the energy budget of the planet. Holding a modern GPU cluster for a year does not change the conclusion.

Conversely, small output spaces fall quickly. A 32-bit digest has about 4.3 billion possibilities. At one billion hashes per second, an exhaustive preimage search completes in seconds. A 40-bit digest needs about 18 minutes at the same rate. These numbers explain why checksums of 32 or 40 bits are useful for detecting accidental errors but offer no protection against an adversary.

The intermediate case of 64 bits needs roughly 584 years at one billion per second for a full search, but an attacker with specialized hardware and a 50 percent stopping point would do better. Sixty-four bits is generally considered too short for a long-term security claim.

The practical rule is to add a large safety margin. Outputs of 128 bits or more are the norm, and 256 bits is the default for new designs.

## References

- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [RFC 6151: Updated Security Considerations for the MD5 Message-Digest and the HMAC-MD5 Algorithms](https://www.rfc-editor.org/rfc/rfc6151) — S. Turner and L. Chen, IETF, March 2011. Accessed 2026-11-24.
- [RFC 4270: Attacks on Cryptographic Hashes in Internet Protocols](https://www.rfc-editor.org/rfc/rfc4270) — P. Hoffman and B. Schneier, IETF, November 2005. Accessed 2026-11-24.
- [NIST Retires SHA-1 Cryptographic Algorithm](https://www.nist.gov/news-events/news/2022/12/nist-retires-sha-1-cryptographic-algorithm) — National Institute of Standards and Technology, December 15 2022. Accessed 2026-11-24.
- [Python hashlib documentation](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation, current. Accessed 2026-11-24.
