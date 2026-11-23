---
title: Birthday Bound
aliases:
  - Birthday Paradox
  - Birthday Attack Bound
tags:
  - cryptography
  - fundamentals
  - mathematics
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Birthday Bound

> [!info]+ Key idea
>
> The birthday bound says that a collision among random $n$-bit values becomes likely after roughly $2^{n/2}$ samples, not $2^{n}$. It is the reason an $n$-bit hash gives only about $n/2$ bits of collision resistance and why random nonces and tokens need careful sizing.

## The birthday paradox

The birthday paradox asks how many people must be in a room before two are likely to share a birthday. With 365 possible birthdays, intuition suggests a large number, but the answer is only 23 for a fifty percent chance. The reason is that the number of pairs grows quadratically with the number of people. With 23 people there are

$$\binom{23}{2} = \frac{23 \cdot 22}{2} = 253$$

pairs, and each pair is a chance for a match; see [[Probability-Fundamentals]] and [[Conditional-Probability]].

The same mathematics applies to cryptographic values. If a function produces $n$-bit outputs and behaves like a random function, then after collecting $q$ outputs the number of pairs is about $q^2/2$. A collision becomes likely when this approaches the number of possible outputs $N = 2^{n}$.

## Deriving the bound

Assume outputs are independent and uniformly distributed over $N$ possibilities. The probability that all $q$ values are distinct is

$$\Pr[\text{no collision}] = \prod_{i=0}^{q-1} \left(1 - \frac{i}{N}\right)$$

Here $q$ is the number of sampled values, $N$ the size of the output space, and $i$ indexes the successive draws. Using the approximation $1 - x \approx e^{-x}$ for small $x$:

$$\Pr[\text{no collision}] \approx \exp\left(-\frac{q(q-1)}{2N}\right) \approx \exp\left(-\frac{q^2}{2N}\right)$$

The collision probability is therefore

$$\Pr[\text{collision}] \approx 1 - \exp\left(-\frac{q^2}{2N}\right)$$

Here the exponential term gives the chance of no collision, and its complement is the chance of at least one.

To find the number of samples needed for probability $p$, solve for $q$:

$$q \approx \sqrt{2N \ln\left(\frac{1}{1-p}\right)}$$

For $p = 1/2$, this gives $q \approx 1.177\sqrt{N} \approx \sqrt{2N\ln 2}$. For an $n$-bit output with $N = 2^{n}$:

$$q \approx 2^{n/2}\sqrt{2\ln 2} \approx 1.18 \cdot 2^{n/2}$$

So the work to find a collision is about $2^{n/2}$ evaluations; see [[Computational-Complexity-in-Cryptography]].

> [!note]+ Square root, not half the exponent by accident
>
> The $n/2$ comes from taking a square root of $N = 2^{n}$. The number of pairs grows as $q^2$, so setting $q^2 \approx N$ gives $q \approx \sqrt{N} = 2^{n/2}$; see [[Hash-Length-and-Security]].

## Consequences for hash functions

A hash function with an $n$-bit output provides different strengths for different goals.

Preimage resistance costs about $2^{n}$ evaluations, because the attacker must find an input for a specific output; see [[Preimage-Resistance]].

Second-preimage resistance costs about $2^{n}$ for a fixed input; see [[Second-Preimage-Resistance]].

Collision resistance costs about $2^{n/2}$, because any two colliding inputs will do; see [[Collision-Resistance]].

This is why SHA-256, with a 256-bit output, is described as giving roughly 128 bits of collision security and 256 bits of preimage security; see [[SHA-2]] and [[Cryptographic-Security-Levels]]. It is also why a hash intended for collision resistance needs twice the output length of the desired security level.

The same reasoning explains the deprecation of MD5 and SHA-1. MD5 has a 128-bit output, giving at most 64 bits of collision resistance, and practical collisions were found; see [[MD5]]. SHA-1 has a 160-bit output, giving at most 80 bits, and collisions were demonstrated; see [[SHA-1]].

## Applications beyond hashing

The bound appears anywhere random values are compared.

Nonce sizes. If a nonce is drawn uniformly at random from $2^{n}$ possibilities, collisions among messages become likely after about $2^{n/2}$ messages. For AES-GCM, a 96-bit nonce gives a comfortable margin, while short nonces are dangerous; see [[Nonces]], [[GCM]], and [[Nonce-Reuse-Symmetric]].

Random tokens. Session identifiers drawn from a small space will collide or be guessable sooner than intuition suggests. A 64-bit token has about 32 bits of collision resistance; see [[Randomness-and-Entropy]].

Salt uniqueness. Salts must be unique per user, and the birthday bound tells us how large they should be for a given number of users; see [[Salt]].

Block cipher distinguishers. A pseudo-random permutation can be distinguished from a random function after about $2^{n/2}$ queries for an $n$-bit block, which is one reason the 128-bit block size of AES matters; see [[Block-Ciphers]] and [[Advanced-Encryption-Standard]].

Meet-in-the-middle attacks trade memory for time and often have birthday-like complexity; see [[Meet-in-the-Middle-Attacks]].

```mermaid
flowchart TD
    A["Output space size N equals 2 to the n"] --> B["Number of pairs among q samples about q squared over 2"]
    B --> C{"Is q squared comparable to N?"}
    C -->|"No"| D["Collision unlikely"]
    C -->|"Yes"| E["Collision likely"]
    E --> F["Required samples about 2 to the n over 2"]
    F --> G1["Hash collision resistance about n over 2 bits"]
    F --> G2["Random nonces need enough bits for message counts"]
    F --> G3["Block ciphers need wide blocks"]
```

The diagram shows that one probability result drives several independent design rules; see [[Security-Goals]].

## A simulation in code

The following educational code simulates birthday collisions for a small output space. It uses Python's `random` module because the goal is a probability demonstration, not security-sensitive generation; see [[Secure-Random-Number-Generation]] for the correct API when security matters.

```python
# EDUCATIONAL ONLY - simulate birthday collisions in a small space.
# Objective: verify that collisions appear near the square-root threshold.
# Dependencies: Python 3.11 standard library only.
# Note: random is used for a probability experiment, NOT for cryptography.

import random


def find_collision(bits: int, trials: int = 100000) -> int | None:
    space = 1 << bits
    seen = set()
    for i in range(trials):
        value = random.randrange(space)
        if value in seen:
            return i + 1
        seen.add(value)
    return None


if __name__ == "__main__":
    for bits in (8, 12, 16):
        found = find_collision(bits)
        threshold = (1 << bits) ** 0.5
        print(f"{bits}-bit space: collision at {found}, sqrt(N) about {threshold:.0f}")
```

Installation is unnecessary. The function samples values from a space of $2^{\text{bits}}$ possibilities and returns the first repeat. Expected behavior: collisions appear on the order of $\sqrt{N}$ samples, with significant variation between runs. This is a described expectation; the code was not executed here. Common errors include using too few trials and treating a single run as evidence. Production limitation: this is a probability experiment, not a cryptanalytic tool; see [[Probability-Fundamentals]].

## Exact versus approximate formulas

The approximation $1 - x \approx e^{-x}$ is accurate when $i/N$ is small, which holds while $q \ll N$. For small spaces or large sample counts, the exact product should be used; see [[Probability-Fundamentals]].

A common rough rule is that the collision probability reaches about fifty percent at $q \approx \sqrt{2N\ln 2}$, which is about $1.18\sqrt{N}$. For a 64-bit space this is roughly $2^{32.5}$ samples. For a 128-bit space it is about $2^{64.5}$ samples, which is why 128-bit tags are considered safe against random forgery; see [[GCM]] and [[Cryptographic-Security-Levels]].

The bound also applies to the number of messages encrypted under a single key in modes with a birthday-type limit; see [[GCM]] and [[Counter-Management]]. Standards place limits on how much data may be protected under one key for exactly this reason; see [[Cryptographic-Standards-and-Recommendations]].

## Common misconceptions

"A 128-bit hash gives 128 bits of collision security." It gives about 64; see [[Hash-Length-and-Security]].

"Collisions are impossible with a large output." They are certain to exist by the pigeonhole principle; the question is the work to find one; see [[Collision-Resistance]].

"Random nonces are safe if they are random." Random nonces collide with birthday probability; uniqueness requires either enough bits or a deterministic counter; see [[Nonces]].

"The birthday attack only affects hashes." It affects any system where random values are compared; see [[Birthday-Attacks-Crypto]] and [[Birthday-Attacks-Hash]].

## Worked numerical examples

The formula can be applied to familiar cases.

For birthdays, $N = 365$. Substituting into $q \approx \sqrt{2N\ln(1/(1-p))}$ with $p = 0.5$ gives about 22.3, so 23 people are enough; see [[Probability-Fundamentals]].

For an 8-bit value, $N = 256$, and the square-root threshold is about 19 samples. A collision among 8-bit identifiers is therefore common in even a small system.

For a 32-bit value, $N \approx 4.3 \times 10^{9}$, and the threshold is about $2^{16}$, or roughly 65,000 samples. A 32-bit session identifier is unsafe for large services.

For a 64-bit value, the threshold is about $2^{32}$, around four billion samples. This is large but not beyond a determined attacker.

For a 128-bit value, the threshold is about $2^{64}$, which is far beyond current capabilities. This is why 128-bit tags and nonces are considered safe for most purposes; see [[GCM]] and [[Cryptographic-Security-Levels]].

These examples explain why random identifiers are often 128 bits or longer, and why short hash outputs are deprecated; see [[Hash-Length-and-Security]] and [[Randomness-and-Entropy]].

## Generalisations of the bound

The basic result can be extended.

Multiple collisions. The expected number of colliding pairs among $q$ samples is approximately $q^2/(2N)$; see [[Random-Variables]]. When this reaches one, a collision is likely.

Matching a subset. If an attacker targets a particular subset of $N$ outputs, the work changes. This matters for preimage attacks, where the target is fixed and the cost stays near $2^{n}$; see [[Preimage-Resistance]].

Non-uniform outputs. If outputs are biased, collisions appear sooner than the uniform bound predicts. This is one reason biased generators are dangerous; see [[Randomness-and-Entropy]] and [[Weak-Random-Number-Generation]].

q-collisions. Finding $k$ colliding values requires more work than finding one, but the scaling is still governed by the square-root relationship; see [[Birthday-Attacks-Hash]].

The bound is a lower-level tool than a full security proof. It gives the right exponent, but concrete security statements also need constants and query models; see [[Computational-Security]].

## Relationship to other cryptographic bounds

The birthday bound is one of several work estimates used in cryptography.

Exhaustive key search over a space of $2^{n}$ keys requires about $2^{n-1}$ trials; see [[Keys-and-Keyspaces]] and [[Brute-Force-Attacks-Crypto]].

Collision search requires about $2^{n/2}$ evaluations, as derived above; see [[Collision-Resistance]].

Meet-in-the-middle attacks use storage to reduce time, often with complexity near $2^{n/2}$ for two-layer constructions; see [[Meet-in-the-Middle-Attacks]].

Pollard's rho algorithm finds discrete logarithms with about $\sqrt{q}$ group operations for a group of order $q$; see [[Discrete-Logarithm-Problem]] and [[ECDLP]].

Grover's algorithm gives a quantum quadratic speed-up, which is the quantum analogue of the birthday effect; see [[Grover-Algorithm]] and [[Post-Quantum-Cryptography]].

Recognising the common square-root pattern helps when comparing security levels across primitives; see [[Cryptographic-Security-Levels]].

> [!note]+ Why the bound matters for GCM
>
> GCM authentication tags are typically 128 bits, giving a forgery probability near $2^{-128}$ per attempt. However, the underlying counter mode has a birthday-type limit on how much data can be encrypted under one key. Standards set message and data limits accordingly; see [[GCM]] and [[Counter-Management]].

## Extras: exact calculation for small cases

For small $N$ the exact product can be evaluated directly. With $N = 365$ and $q = 23$:

$$\Pr[\text{no collision}] = \prod_{i=0}^{22}\left(1 - \frac{i}{365}\right) \approx 0.493$$

so the collision probability is about 0.507; see [[Probability-Fundamentals]]. The approximation $\exp(-q^2/(2N))$ gives $\exp(-253/365) \approx 0.50$, which is close enough for design work. With $q = 57$ the probability exceeds 0.99, showing how quickly the curve rises once the threshold is passed.

For a cryptographic example with $N = 2^{64}$ and $q = 2^{32}$, the exponent is approximately $q^2/(2N) = 2^{64}/(2 \cdot 2^{64}) = 1/2$, giving a collision probability of about $1 - e^{-1/2} \approx 0.39$. Doubling the samples to $2^{33}$ raises the probability to about $1 - e^{-2} \approx 0.86$. This rapid transition is why nonce sizes are chosen with a generous margin; see [[Nonces]] and [[GCM]].

The general formula also shows how to size a random identifier for a target collision probability. Solving for the number of bits gives

$$n \ge 2\log_2 q - 2\log_2\sqrt{2\ln(1/(1-p))}$$

For $q = 10^{9}$ users and $p = 10^{-6}$, this gives roughly 90 bits of identifier space. This is why 128-bit identifiers are a comfortable default; see [[Randomness-and-Entropy]].

> [!note]+ Approximation limits
>
> The exponential approximation assumes $q \ll N$. Once $q$ approaches $N$, the exact formula must be used and the probability tends rapidly to one; see [[Random-Variables]].

## The coupon collector connection

A related problem asks how many samples are needed to see every value at least once. The answer grows as $N \ln N$, which is much larger than the $\sqrt{N}$ needed for a single collision. The distinction matters when generating unique values: random sampling is good at avoiding a single duplicate but inefficient at covering a whole space; see [[Counter-Management]].

For nonce generation, uniqueness can be guaranteed with a counter instead of random sampling; see [[Nonces]]. Random nonces are acceptable when the number of messages is far below the birthday threshold and the implementation can tolerate the residual probability; see [[GCM]] and [[Cryptographic-Security-Levels]].

## Summary of practical rules

The birthday bound yields several memorable rules. A random $n$-bit value gives about $n/2$ bits of collision resistance. An output space should be at least twice as long in bits as the desired collision security. Random nonces need a margin based on the expected number of messages; see [[Nonces]]. Random identifiers for large populations should be 128 bits or longer; see [[Randomness-and-Entropy]]. And hash collision resistance is always the weakest of the standard hash properties; see [[Hash-Properties]]. These rules are shortcuts; the full formula should be used when precise numbers matter; see [[Probability-Fundamentals]].

The result also explains why collisions found in a hash function do not automatically break every use of it. A signature scheme that relies on preimage resistance may remain sound after a collision attack is published, while a certificate scheme that relies on collision resistance may not; see [[Hash-Properties]], [[Digital-Signatures]], and [[SHA-1]]. Choosing the right property matters as much as choosing the output length; see [[Security-Goals]].

The bound also sets expectations for random tokens and identifiers. A token with 64 random bits may seem long, but its collision probability becomes noticeable after about $2^{32}$ issued tokens; see [[Randomness-and-Entropy]] and [[Cryptographic-Security-Levels]]. Choosing 128 bits removes that concern for practical system sizes.

The same reasoning explains the limits placed on the number of messages protected under one key in authenticated encryption; see [[GCM]] and [[Counter-Management]].

## Summary

The birthday bound arises because the number of pairs among $q$ samples grows quadratically. A collision in an $n$-bit random output space becomes likely after about $2^{n/2}$ samples, so collision resistance is about half the output length. The same reasoning sets hash output sizes, nonce lengths, token sizes and block widths, and it explains the deprecation of short hashes.

The next note, [[Computational-Complexity-in-Cryptography]], explains the complexity vocabulary used to state such work estimates.

## References

- [A Mathematical Theory of Communication](https://doi.org/10.1002/j.1538-7305.1948.tb01338.x) — C. E. Shannon, Bell System Technical Journal 27(3), 1948. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 9](https://cacr.uwaterloo.ca/hac/about/chap9.pdf) — Menezes, van Oorschot and Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — National Institute of Standards and Technology, 2015. Accessed 2026-11-24.
- [NIST SP 800-107 Revision 1: Recommendation for Applications Using Approved Hash Algorithms](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-107r1.pdf) — National Institute of Standards and Technology, 2012. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — Internet Engineering Task Force, 2008. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://web.cs.ucdavis.edu/~rogaway/classes/227/spring05/book/main.pdf) — Bellare and Rogaway, lecture-note draft, 2005. Accessed 2026-11-24.
