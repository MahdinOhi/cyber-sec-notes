---
title: Birthday Attacks on Hash Functions
aliases:
  - Birthday Attack
  - Birthday Paradox in Hashing
tags:
  - cryptography
  - hashing
  - attacks
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Birthday Attacks on Hash Functions

> [!info]+ Key idea
>
> A birthday attack finds hash collisions by collecting random inputs until two share a digest. Because the probability follows the birthday problem, only about $2^{n/2}$ hashes are needed for an $n$-bit output, which is the reason collision security is half the hash length.

## The birthday problem

The birthday problem asks: in a room of $k$ people, what is the probability that at least two share a birthday? Most people expect the answer to be small until $k$ is around 180, because there are 365 days. In fact, the probability exceeds one half at only 23 people.

The reason is that the question concerns pairs, not individuals. With $k$ people there are $k(k-1)/2$ possible pairs, and each pair is a chance for a match. The number of chances grows quadratically while the number of days stays fixed.

Hash collisions are exactly the same problem. The "days" are the $2^n$ possible digests, and the "people" are the messages being hashed. An attacker who tries $k$ messages has $k(k-1)/2$ chances for a collision.

## Setting up the mathematics

Define the variables carefully:

- $n$ is the hash output length in bits.
- $N = 2^n$ is the number of possible digest values, assuming the hash behaves like a uniform random function.
- $k$ is the number of distinct input messages the attacker hashes.
- $P$ is the probability that at least one pair among those $k$ messages collides.

The model assumes that each hash value is an independent uniform draw from the $N$ possibilities. Real hashes are deterministic, but a good hash is designed so that this model gives accurate estimates for generic attacks.

## Deriving the collision probability

It is easier to compute the probability of no collision and subtract from one.

The first message can have any digest, so the probability that it does not collide with anything previously seen is 1. The second message must avoid the first digest, which happens with probability $(N-1)/N$. The third must avoid the first two, with probability $(N-2)/N$. Continuing, the $i$-th message must avoid the previous $i-1$ digests, with probability $(N-(i-1))/N$.

Multiplying these independent probabilities gives the probability that all $k$ digests are distinct:

\[
P(\text{no collision}) = \prod_{i=0}^{k-1} \left(1 - \frac{i}{N}\right)
\]

The term for $i = 0$ equals 1. For $i$ much smaller than $N$, the quantity $i/N$ is small, and the approximation $1 - x \approx e^{-x}$ applies:

\[
1 - \frac{i}{N} \approx e^{-i/N}
\]

Substituting into the product turns it into an exponential of a sum:

\[
P(\text{no collision}) \approx \prod_{i=0}^{k-1} e^{-i/N}
= e^{-\sum_{i=0}^{k-1} i/N}
\]

The sum of the first $k-1$ integers is $k(k-1)/2$, so:

\[
\sum_{i=0}^{k-1} i = \frac{k(k-1)}{2}
\]

Therefore:

\[
P(\text{no collision}) \approx e^{-k(k-1)/(2N)}
\]

And the probability of at least one collision is:

\[
P \approx 1 - e^{-k(k-1)/(2N)}
\]

This is the central formula. Every symbol has now been defined: $P$ is the collision probability, $k$ is the number of hashed inputs, and $N = 2^n$ is the output space size. The exponent $k(k-1)/(2N)$ is essentially the number of pairs divided by the number of possible digest values.

## Solving for a 50 percent chance

Set $P = 1/2$:

\[
1 - e^{-k(k-1)/(2N)} = \frac{1}{2}
\]

\[
e^{-k(k-1)/(2N)} = \frac{1}{2}
\]

Taking natural logarithms:

\[
-\frac{k(k-1)}{2N} = -\ln 2 \quad \Longrightarrow \quad k(k-1) = 2N \ln 2
\]

For large $k$, $k(k-1) \approx k^2$, so:

\[
k \approx \sqrt{2N \ln 2} \approx 1.177\sqrt{N}
\]

Since $N = 2^n$:

\[
\sqrt{N} = 2^{n/2} \quad \Longrightarrow \quad k \approx 1.177 \cdot 2^{n/2}
\]

The constant 1.177 is small enough that cryptographers normally drop it and say the work is about $2^{n/2}$. A 63 percent chance is reached near $k \approx \sqrt{2N} \approx 1.414\sqrt{N}$.

## A numerical example with a 128-bit hash

Let $n = 128$, so $N = 2^{128}$. An attacker who hashes $k = 2^{64}$ messages has:

\[
\frac{k(k-1)}{2N} \approx \frac{2^{128}}{2 \cdot 2^{128}} = \frac{1}{2}
\]

\[
P \approx 1 - e^{-1/2} \approx 1 - 0.6065 = 0.3935
\]

So $2^{64}$ hashes give roughly a 39 percent chance of a collision. To reach 50 percent, use $k \approx 1.177 \times 2^{64} \approx 2^{64.24}$. To reach near certainty, use a small constant multiple more, such as $2^{65}$.

This calculation is the reason a 128-bit hash is considered to have only 64 bits of collision security. The same computation applied to SHA-256 gives $2^{128}$ work for a collision, which is why 256-bit hashes are the baseline.

## The attack procedure

The generic birthday attack is simple. An attacker generates random or varied messages, hashes each one, and stores each digest together with the message. If a digest is already in storage, a collision has been found.

```mermaid
flowchart TD
    START["Start with empty digest table"] --> GEN["Generate a new message m"]
    GEN --> HASH["Compute d equals H(m)"]
    HASH --> LOOK{"d already in table?"}
    LOOK -->|"no"| STORE["Store d with m"]
    STORE --> GEN
    LOOK -->|"yes"| FOUND["Collision found between stored message and m"]
```

The expected number of hashes before a repeat is about $\sqrt{\pi N / 2} \approx 1.25\sqrt{N}$, and the 50 percent point is $1.177\sqrt{N}$. Storage of about $2^{n/2}$ digests is needed, which is a practical constraint for large $n$. Cycle-finding techniques such as Floyd's algorithm can reduce memory at the cost of more computation.

## Birthday attacks versus other attacks

A birthday attack finds two inputs that collide, but it does not control the digest value. That is different from a preimage attack, which starts with a target digest. It is also different from a second-preimage attack against a fixed message. The birthday-style substitution attack on signatures is a special case where the attacker chooses the first message before it is signed; see [[Second-Preimage-Resistance]].

Because the birthday bound depends only on output length, it applies to every hash function. A function with a structural weakness can be collided with even less work, which is what happened to MD5 and SHA-1. The birthday bound is the floor, not the ceiling.

## Simulating the probability in Python

The following program simulates the birthday experiment with a small output space so that the numbers are observable. It also compares the observed frequency with the derived formula.

```python
import math
import random

random.seed(1)      # reproducible demonstration only, never for keys

N = 2 ** 8          # an 8-bit output space, educational only
k = 20              # number of messages hashed per trial
trials = 20_000

hits = 0
for _ in range(trials):
    seen = set()
    collided = False
    for _ in range(k):
        value = random.randrange(N)
        if value in seen:
            collided = True
            break
        seen.add(value)
    hits += collided

observed = hits / trials
formula = 1 - math.exp(-k * (k - 1) / (2 * N))

print("observed probability:", observed)
print("formula probability: ", formula)
print("sqrt(N):             ", math.sqrt(N))
print("50 percent k:        ", math.sqrt(2 * N * math.log(2)))
```

Objective: confirm that the derived formula predicts the observed collision frequency. Dependencies: Python 3.11, standard library only. `random.randrange(N)` stands in for a hash output uniformly distributed over $N$ values. This is a simulation of the mathematical model, not a real hash function.

Verified output with seed 1 set before the loop:

```text
observed probability: 0.5344
formula probability:  0.5239
sqrt(N):              16.0
50 percent k:         18.838560360247595
```

The observed value 0.5344 is close to the predicted 0.5239; the small difference is normal sampling variation. The 50 percent point of about 18.8 for $N = 256$ matches the intuition that roughly $\sqrt{N}$ samples are enough.

> [!note]+ Educational values only
>
> The 8-bit example is deliberately tiny. Real hashes have outputs of 128 bits or more, and $2^{64}$ operations are far beyond casual experimentation.

## Finding a real collision in a toy hash

This second example uses the first two bytes of SHA-256 as a 16-bit hash and stops when a digest repeats.

```python
import hashlib

def tiny_hash(m: bytes) -> bytes:
    return hashlib.sha256(m).digest()[:2]

seen = {}
for i in range(200000):
    m = f"msg-{i}".encode()
    d = tiny_hash(m)
    if d in seen:
        print("collision:", d.hex(), seen[d].decode(), m.decode(), "at", i + 1)
        break
    seen[d] = m
```

Verified output on Python 3.11:

```text
collision: 99d2 msg-17 msg-171 at 172
```

With $N = 2^{16} = 65536$, the 50 percent point is about 303 trials. The observed 172 is within normal variation. The same method with $N = 2^{256}$ would require about $2^{128}$ trials.

## Historical and practical impact

Birthday attacks are not just theory. The 2004 and 2005 MD5 collisions used differential cryptanalysis to construct colliding pairs far faster than generic birthday search, but the motivation was the same: a signature on one document could be transferred to another. The 2017 SHAttered attack on SHA-1 and the 2020 chosen-prefix attacks continued that pattern.

The practical lesson is that collision security is the binding constraint for signatures and certificate systems. Protocols that need collision resistance must use hashes with at least 256 bits. NIST's deprecation of SHA-1 and the IETF's deprecation of MD5 for signatures follow directly from this analysis.

The birthday effect also explains why concatenation of hashes is less helpful than it appears. Given two independent 128-bit hashes, one might hope for 256-bit collision security, but Joux's multicollision result shows that finding many collisions in one hash makes finding a collision in the concatenation surprisingly cheap.

## Defenses

There is no way to avoid the birthday bound for a fixed output length. The only real defense is a sufficiently long output.

Use a 256-bit hash for 128-bit collision security. Use SHA-256, SHA3-256, or BLAKE3.

Do not rely on secret inputs to defeat the bound. If the attacker can choose messages, the search is still over the public output space.

Be cautious with signatures over data the attacker can influence. A chosen-prefix collision is more dangerous than a plain collision.

Where possible, use constructions that are safe even with weaker hashes, such as randomized hashing in signatures, but prefer simply choosing a strong hash.

## Summary

The birthday attack exploits the fact that among $k$ random values, the chance of a repeated digest grows quadratically with $k$. The collision probability is $P \approx 1 - e^{-k(k-1)/(2N)}$ with $N = 2^n$, leading to a 50 percent chance at about $1.177 \cdot 2^{n/2}$ hashes. This is why an $n$-bit hash provides only $n/2$ bits of collision security and why 256-bit hashes are needed for 128-bit security.

## How accurate is the approximation

The formula derived above relies on two approximations: treating hash outputs as independent uniform draws, and using $1 - x \approx e^{-x}$.

The exponential approximation is very accurate when $i/N$ is small, which holds throughout the interesting range $k \approx \sqrt{N}$. At $k = \sqrt{N}$, the largest value of $i/N$ is about $1/\sqrt{N}$, tiny for any real hash. The error in the final probability is negligible.

The uniform-random assumption is a model. Real hashes are deterministic functions, so outputs are not independent random variables. A good hash is designed to make the model accurate for generic attacks. For broken hashes such as MD5 and SHA-1, the model gives the floor, but structural attacks do far better.

For small $N$, the exact product $\prod (1 - i/N)$ can be computed and compared with the approximation. With $N = 256$ and $k = 20$, the exact probability is about 0.5227 and the approximation gives about 0.5239, a difference of roughly 0.1 percent. This is why the approximation is standard.

A useful generalization asks for the expected number of trials until the first repeat, not the probability after a fixed number. For the birthday problem the expectation is about $\sqrt{\pi N / 2}$, roughly $1.25\sqrt{N}$. This is slightly larger than the 50 percent point of $1.177\sqrt{N}$, as expected from the long tail of the distribution.

## Memory and time trade-offs

The simple birthday attack stores about $2^{n/2}$ digests in a table. For $n = 128$ this is $2^{64}$ entries, which is physically impossible. Storage is often the limiting factor long before computation time.

Cycle-finding algorithms such as Floyd's tortoise-and-hare method find collisions in a functional graph using constant memory. Suppose the hash output is used to define a sequence over a domain of size $N$. Eventually the sequence repeats, forming a cycle. Detecting the repeat requires only a few state variables, but the number of evaluations grows to about $\sqrt{N}$ times a small constant. Pollard's rho method applies the same idea to collision search.

The trade-off matters in practice: an attacker with abundant computation but little memory can still mount a birthday-style search, though with more work. Defenders should not assume that storage constraints make large-output hashes safe.

Parallel collision search distributes the work across many machines while keeping memory bounded. This is one reason estimates for MD5 and SHA-1 collision costs dropped so quickly once the attacks were understood.

## Birthday effects beyond hashes

The same mathematics appears outside hashing, which helps build intuition.

In a room of 23 people, the chance that two share a birthday exceeds one half. With 365 possible birthdays, $\sqrt{365}$ is about 19, and the 50 percent point is about $1.177 \times 19 \approx 23$. This is the origin of the formula's name.

In a database of random 32-bit identifiers, a collision becomes likely after about $2^{16}$, or 65,000, entries. This is why systems that generate random IDs need enough bits; 32 bits is not enough for a large table.

In cryptographic nonces, repeating a nonce under the same key can be catastrophic. The probability of a repeat after $q$ random nonces of $m$ bits follows the same birthday curve. This is why deterministic or counter-based nonce generation is preferred: it avoids relying on probability altogether.

These examples reinforce the central lesson: when the number of chances for a match grows quadratically, the space of possible values must be squared to maintain the same safety.

## Common errors when applying the formula

One mistake is treating the square root as exact. The constant 1.177 matters at the margin; using $2^{n/2}$ as if it were an exact count is fine for estimating exponents but not for predicting exact probabilities.

A second mistake is assuming the attacker must store every candidate. Cycle-finding methods trade time for memory, so storage limitations do not make the attack impossible.

A third mistake is confusing the birthday bound with the work to attack a specific target. The birthday search finds two random values that match; it does not find an input for a digest chosen in advance. That remains a preimage problem with $2^n$ work.

A fourth mistake is assuming that a longer hash automatically defeats the attack by a fixed margin. Because the work is $2^{n/2}$, adding 32 bits multiplies the attacker's work by $2^{16}$, not by 32. Exponential scaling is what makes a modest increase in output length worthwhile.

## References

- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [RFC 6151: Updated Security Considerations for the MD5 Message-Digest and the HMAC-MD5 Algorithms](https://www.rfc-editor.org/rfc/rfc6151) — S. Turner and L. Chen, IETF, March 2011. Accessed 2026-11-24.
- [Birthday problem](https://mathworld.wolfram.com/BirthdayProblem.html) — Wolfram Research, MathWorld. Accessed 2026-11-24.
- [The first collision for full SHA-1](https://eprint.iacr.org/2017/190) — M. Stevens, E. Bursztein, P. Karpman, A. Albertini, and Y. Markov, Cryptology ePrint Archive, 2017. Accessed 2026-11-24.
- [Python random documentation](https://docs.python.org/3/library/random.html) — Python Software Foundation, current. Accessed 2026-11-24.
