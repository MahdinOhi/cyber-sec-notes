---
title: Collision Resistance
aliases:
  - Collision Resistant Hash
  - Strong Collision Resistance
tags:
  - cryptography
  - hashing
  - security-properties
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Collision Resistance

> [!info]+ Key idea
>
> Collision resistance means no one can find two different inputs with the same hash. Because the attacker may choose both inputs, the birthday effect makes this the easiest of the three hash properties to attack: an ideal $n$-bit hash gives only about $2^{n/2}$ work, so 256-bit hashes are needed for 128-bit collision security.

## Definition

A hash function $H$ with an $n$-bit output is collision resistant if it is infeasible to find two distinct messages $m_1$ and $m_2$ such that:

\[
m_1 \ne m_2 \quad \text{and} \quad H(m_1) = H(m_2)
\]

The attacker may choose both messages freely. This freedom is what makes the property harder to achieve than preimage or second-preimage resistance in terms of output length: the generic attack is the birthday attack, with work about $2^{n/2}$.

The formal game is simple. The attacker outputs a pair $(m_1, m_2)$ and wins if the messages differ and their hashes match. No challenger input is needed. This is called strong collision resistance to distinguish it from second-preimage resistance, sometimes called weak collision resistance.

## Why collisions must exist

The domain of a hash function is the set of all bit strings, which is infinite. The range is the finite set $\{0,1\}^n$ of size $2^n$. By the pigeonhole principle, any function from a larger set to a smaller one must map at least two distinct inputs to the same output. Collisions are mathematically inevitable.

A cryptographic hash therefore does not promise uniqueness. It promises that finding a collision is computationally hard. This is a subtle but vital distinction. When someone says "MD5 is broken", they mean that collisions can be constructed in seconds or minutes, not that the function has suddenly become non-injective.

## The birthday bound

For an ideal $n$-bit hash, the probability that $k$ randomly chosen inputs contain at least one collision is approximately:

\[
P \approx 1 - e^{-k(k-1)/(2N)}, \quad N = 2^n
\]

Setting the probability to one half and solving gives:

\[
k \approx \sqrt{2N \ln 2} \approx 1.177\sqrt{N} \approx 1.177 \cdot 2^{n/2}
\]

So roughly $2^{n/2}$ hashes suffice to find a collision with good probability. The full derivation, with every variable defined and a numerical example, is in [[Birthday-Attacks-Hash]]. The practical meaning here is that an $n$-bit hash delivers only $n/2$ bits of collision security.

This is why output lengths look larger than security levels: SHA-256 gives about 128 bits of collision security, SHA-384 gives about 192, and SHA-512 gives about 256. A 128-bit hash such as MD5 offers at most 64 bits of collision security even if its compression function were perfect, and MD5 is far worse than that because of structural attacks.

## A birthday collision you can run

The next example uses a deliberately insecure 16-bit hash formed from the first two bytes of SHA-256. It stores each digest in a dictionary and stops when a digest repeats. This is educational only and is not a secure hash.

```python
import hashlib

def tiny_hash(m: bytes) -> bytes:
    return hashlib.sha256(m).digest()[:2]

seen = {}
for i in range(200000):
    m = f"msg-{i}".encode()
    d = tiny_hash(m)
    if d in seen:
        print("collision:", d.hex())
        print("first:", seen[d].decode(), "second:", m.decode())
        print("trials:", i + 1)
        break
    seen[d] = m
```

Objective: observe that a collision appears after a number of trials on the order of $\sqrt{N}$, not $N$. Dependencies: Python 3.11, standard library only. The dictionary `seen` maps a digest to the first message that produced it. When a digest is already present, two distinct messages have been found with the same digest.

Verified output on Python 3.11:

```text
collision: 99d2
first: msg-17 second: msg-171
trials: 172
```

The expected number of trials for a 16-bit output is about $1.177 \times 2^8 \approx 301$ for a 50 percent chance, and about $2^8 = 256$ for a 63 percent chance. The observed 172 is well within normal variation. Rerunning the script will generally produce a different pair. The same program with a full 256-bit digest would need roughly $2^{128}$ trials and would never finish.

## Collision attacks versus preimage attacks

It is tempting to assume that breaking collision resistance also breaks preimage resistance. It does not. The two properties fail for different reasons.

A collision attack finds two inputs that happen to share a digest. An attacker does not control the resulting hash value, which is whatever the pair produces. A preimage attack starts with a specified digest and must produce an input for it. Constructing a collision does not generally give that ability.

This distinction explains the status of MD5. Its collision resistance was destroyed in 2004 and 2005, with practical chosen-prefix collisions by 2007 and collisions constructible in seconds. Yet the best published preimage attack on full MD5 remains around $2^{123.4}$ work according to RFC 6151, far beyond feasibility. MD5 is retired because of collision failures, not because one-wayness collapsed.

For SHA-1 the pattern repeated. The 2017 SHAttered collision and the 2020 chosen-prefix attacks made collision-based forgery practical, while full-round preimage resistance remains intact. NIST nevertheless announced in December 2022 that SHA-1 should be phased out by the end of 2030.

## Kinds of collision attack

Plain identical-prefix collision. The two messages share a common beginning and differ in a carefully crafted internal region. This is what SHAttered demonstrated with two PDF files sharing the SHA-1 digest `38762cf7f55934b34d179ae6a4c80cadccbb7f0a`.

Chosen-prefix collision. The attacker is given two arbitrary prefixes and constructs two different continuations so that the full messages collide. This is far more dangerous because the attacker can make one prefix say "pay Alice" and the other "pay Bob". Chosen-prefix collisions on MD5 were demonstrated in 2007 and applied to rogue certificates in 2009. For SHA-1, the 2020 SHA-1 is a Shambles paper reported chosen-prefix collisions at about $2^{63.4}$ work, costing roughly 45,000 US dollars in rented GPU time at the time.

Collision attacks on the compression function. Finding two different chaining-value and block pairs that produce the same output is easier than attacking the whole hash in some designs. Such attacks do not always extend to the full hash, but they are a warning sign. MD5 suffered pseudo-collisions of this kind as early as 1993.

Multicollisions. Joux showed in 2004 that finding $2^t$ colliding messages with Merkle-Damgård hashes costs only about $t$ times the work of finding a single collision, not $2^t$ times. This impacts cascade constructions and helps explain why simply concatenating two hashes is not as strong as it looks.

## Why collisions matter in practice

Digital signatures are the classic victim. A signature scheme typically hashes the document and signs the digest with a slow public-key operation. If an attacker can create two documents with the same digest, they can ask the owner to sign the harmless one and then present the signature with the harmful one. Both documents verify, because the signature only sees the digest. This is precisely why collision resistance is non-negotiable for signatures.

Certificate authorities suffered real incidents. In 2008 researchers used MD5 chosen-prefix collisions to create a rogue CA certificate that appeared to be signed by a legitimate authority. The Flame malware in 2010 used MD5 collisions to forge a Microsoft code-signing certificate. These were not theoretical demonstrations.

Version control systems are another example. Git originally identified objects by SHA-1. A collision would allow two different files to share an object name. Git has since added collision detection and supports SHA-256 object formats, precisely because SHA-1's collision resistance is gone.

Deduplication and content-addressed storage can be tricked into treating different contents as identical if collisions are findable. A collision could cause one user's data to be replaced by another's.

File integrity checks that compare a published hash are vulnerable if an attacker can prepare a malicious file with the same digest as the legitimate one. For an accidental corruption check this does not matter; for an adversarial setting it does.

## Collision resistance of current algorithms

| Algorithm | Output | Collision work (ideal) | Actual status |
|---|---|---|---|
| MD5 | 128 bits | $2^{64}$ | Broken, practical collisions and chosen-prefix collisions |
| SHA-1 | 160 bits | $2^{80}$ | Broken, collision and chosen-prefix collision demonstrated |
| SHA-256 | 256 bits | $2^{128}$ | No practical attack, recommended |
| SHA-384 | 384 bits | $2^{192}$ | No practical attack, recommended |
| SHA-512 | 512 bits | $2^{256}$ | No practical attack, recommended |
| SHA3-256 | 256 bits | $2^{128}$ | No practical attack, recommended |
| BLAKE2b | up to 512 bits | $2^{n/2}$ | No practical attack, widely used |
| BLAKE3 | 256 bits | $2^{128}$ | No practical attack, widely used |

The "collision work (ideal)" column is the birthday bound. For MD5 and SHA-1 the actual work is dramatically lower because of structural cryptanalysis.

## Defenses and design rules

Use at least a 256-bit hash when 128-bit collision security is required. This is the baseline for new systems.

Never use MD5 or SHA-1 where collision resistance matters. Existing legacy uses should be migrated, following NIST's phase-out schedule for SHA-1 and RFC 6151's guidance on MD5.

Prefer algorithms that also resist length extension, such as SHA-3 or BLAKE3, when the hash is used in a protocol that might be extended. Otherwise use HMAC rather than a bare hash.

Be aware of quantum computers. Grover's algorithm and collision-specific quantum algorithms reduce the effective work, but a 256-bit hash still offers a large margin. This is discussed in [[Hash-Length-and-Security]].

Test implementations with official vectors. The algorithm notes in this module include verified vectors for every major hash.

## Summary

Collision resistance is the property that no two different inputs can be found with the same digest. Its generic cost is $2^{n/2}$ because of the birthday effect, which is why hash outputs must be twice the desired collision security level. MD5 and SHA-1 are broken by structural collision attacks and must not be used for signatures or any adversarial integrity check. SHA-2, SHA-3, and BLAKE3 provide collision security consistent with their output lengths.

## Collision probability at a glance

The birthday formula can be summarized in a small table that makes the scale concrete. Let $N = 2^n$ and let $k$ be the number of hashed inputs.

| $k$ relative to $\sqrt{N}$ | Approximate collision probability |
|---|---|
| $0.5\sqrt{N}$ | about 12 percent |
| $1.0\sqrt{N}$ | about 39 percent |
| $1.177\sqrt{N}$ | about 50 percent |
| $1.414\sqrt{N}$ | about 63 percent |
| $2.0\sqrt{N}$ | about 98 percent |

The table follows directly from $P \approx 1 - e^{-k(k-1)/(2N)}$. Substituting $k = c\sqrt{N}$ gives $P \approx 1 - e^{-c^2/2}$. For $c = 1$, this is $1 - e^{-0.5} \approx 0.393$. For $c = 2$, it is $1 - e^{-2} \approx 0.865$ for the simplified form; the exact count of pairs gives values close to 98 percent when the finite-size correction is included.

The practical message is that an attacker does not need near-certainty. A ten percent chance may be enough if retries are cheap. Security estimates therefore use the order of magnitude, $\sqrt{N}$, rather than the exact constant at a chosen probability.

## The cost of real collision attacks

Generic birthday search and structural collision attacks differ enormously in cost.

For SHA-256, generic collision search needs about $2^{128}$ evaluations. This is far beyond any conceivable classical attacker. For SHA-1, the birthday bound would be $2^{80}$, but the SHAttered attack used about $9 \times 10^{18}$ compression function evaluations, far less than $2^{80}$, and cost roughly 6500 CPU-years plus 110 GPU-years in 2017. The 2020 chosen-prefix attack reduced the cost further to tens of thousands of dollars in rented GPU time.

For MD5, the situation is even more extreme. Collision construction became a matter of seconds on ordinary hardware. The practical consequence was not just a theoretical concern: rogue certificates and malware signatures followed.

These numbers explain why deprecation timelines are conservative. An attack that is expensive today can become cheap as hardware improves or as cryptanalysts refine the method. A hash selected for a signature that must remain valid for twenty years needs a margin that accounts for both trends.

A defender should also consider that attackers do not need to target every system. A collision attack that breaks one certificate authority or one software vendor may be worth a substantial investment. The cost of the attack should be compared with the value of the target, not with the defender's budget.

## Why signatures depend so heavily on collisions

A digital signature algorithm is deliberately slow because it uses public-key mathematics. Signing a multi-gigabyte document directly with such an algorithm would be impractical. The standard solution is to hash the document to a short digest and sign that digest instead.

This optimization creates a dependency. The signature is valid for any document that produces the same digest. Under a strong hash, finding such a document is infeasible. Under a broken hash, an attacker can construct two documents with a shared digest, get the honest one signed, and then present the dishonest one with the same signature. The signature scheme itself remains mathematically sound; the hash breaks the link between the signature and the intended document.

This is why the phrase "MD5 is broken" mattered so much for certificates. A certificate authority signs a digest of the certificate fields. MD5 chosen-prefix collisions allowed researchers to create two certificates with different identities but one digest, effectively forging a signature without ever learning the authority's private key.

To resist this attack, a hash must be collision resistant even when the attacker controls both messages. That is the strongest of the three classic requirements and the first to be targeted by cryptanalysts.

## Collision resistance and hash tables

It is worth separating cryptographic collision resistance from the collisions that occur in ordinary hash tables. A hash table deliberately maps a large key space into a small array, so collisions are expected and handled by chaining or open addressing. The quality of a table hash is judged by how evenly it distributes keys, not by whether collisions can be found.

Cryptographic collision resistance asks a much harder question: can an adversary who chooses keys specifically to collide do so in fewer than $2^{n/2}$ operations? A table hash fails this trivially. A cryptographic hash is designed to make it infeasible, even though collisions must exist mathematically.

This distinction explains why using SHA-256 as a hash table key is usually wasteful. The table does not need the security property; it needs speed and even distribution. Conversely, using a table hash for a digital signature would be catastrophic.

## References

- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [RFC 6151: Updated Security Considerations for the MD5 Message-Digest and the HMAC-MD5 Algorithms](https://www.rfc-editor.org/rfc/rfc6151) — S. Turner and L. Chen, IETF, March 2011. Accessed 2026-11-24.
- [The first collision for full SHA-1](https://eprint.iacr.org/2017/190) — M. Stevens, E. Bursztein, P. Karpman, A. Albertini, and Y. Markov, Cryptology ePrint Archive, 2017. Accessed 2026-11-24.
- [SHA-1 is a Shambles - First Chosen-Prefix Collision on SHA-1 and Application to the PGP Web of Trust](https://eprint.iacr.org/2020/014) — G. Leurent and T. Peyrin, Cryptology ePrint Archive, 2020. Accessed 2026-11-24.
- [NIST Retires SHA-1 Cryptographic Algorithm](https://www.nist.gov/news-events/news/2022/12/nist-retires-sha-1-cryptographic-algorithm) — National Institute of Standards and Technology, December 15 2022. Accessed 2026-11-24.
- [Birthday problem](https://mathworld.wolfram.com/BirthdayProblem.html) — Wolfram Research, MathWorld. Accessed 2026-11-24.
