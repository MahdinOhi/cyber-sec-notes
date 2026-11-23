---
title: Second-Preimage Resistance
aliases:
  - Second Preimage Resistance
  - Weak Collision Resistance
tags:
  - cryptography
  - hashing
  - security-properties
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Second-Preimage Resistance

> [!info]+ Key idea
>
> Second-preimage resistance says that given one specific message, you cannot find a different message with the same hash. For a fixed target an ideal $n$-bit hash costs about $2^n$ evaluations. The often-quoted $2^{n/2}$ figure applies to a different setting where the attacker chooses the first message and uses a birthday search.

## Definition

Let $H$ be an $n$-bit hash function and let $m_1$ be a message chosen by someone else. Second-preimage resistance says it is infeasible to find a message $m_2$ such that:

\[
m_2 \ne m_1 \quad \text{and} \quad H(m_2) = H(m_1)
\]

The attacker is given both $m_1$ and its digest. The task is to substitute a different input while keeping the fingerprint unchanged. This is sometimes called weak collision resistance, because the attacker cannot choose the first member of the pair.

The property protects a specific workflow: a document is hashed and the hash is published, then an attacker tries to replace the document with a different one that has the same fingerprint. If the hash is second-preimage resistant, the replacement fails.

## The game and the fixed-target work factor

The formal game is straightforward:

1. The challenger chooses a message $m_1$, computes $y = H(m_1)$, and gives both to the attacker.
2. The attacker returns a message $m_2 \ne m_1$.
3. The attacker wins if $H(m_2) = y$.

The attacker must hit one particular output value. As in the preimage game, each trial succeeds with probability $2^{-n}$, so the expected work is:

\[
q \approx 2^n
\]

For SHA-256 this is $2^{256}$ evaluations. For a 128-bit hash it is $2^{128}$. There is no birthday shortcut because the attacker cannot rearrange the target: the digest is fixed before the attack starts.

An important detail is that many preimages of $y$ exist in principle, because the input space is far larger than $2^n$. The point is that none are known and finding one by search costs $2^n$.

## Why some sources quote $2^{n/2}$

This is the part of the subject that most often causes confusion. The $2^{n/2}$ figure is correct for a related but different attack setting, and it is worth understanding exactly where it comes from.

Suppose an attacker can choose the first message before anyone signs or stores its hash. The attacker generates many candidate messages, hashes them all, and looks for any two that collide. By the birthday effect, this takes about $2^{n/2}$ evaluations. The attacker then gets one of the colliding messages authenticated and presents the other. From the verifier's point of view, the authenticated message has been replaced by a second preimage, but the attacker actually ran a collision search with a freely chosen starting point.

The distinction is visible in the following comparison.

| Scenario | Who chooses $m_1$ | Generic work for $n$-bit hash |
|---|---|---|
| True second preimage | The challenger, before the attack | $2^n$ |
| Birthday-style substitution | The attacker, before authentication | $2^{n/2}$ |
| Plain collision search | The attacker chooses both | $2^{n/2}$ |

Both the $2^n$ and $2^{n/2}$ numbers appear in textbooks and standards. A statement such as "an $n$-bit hash gives $2^n$ preimage, $2^{n/2}$ collision, and $2^{n/2}$ second-preimage security" is using the second row of the table: the birthday-style, chosen-starting-point case. For a genuinely fixed message the cost remains $2^n$. Being explicit about which game is being played avoids the apparent contradiction.

The chosen-prefix collision attacks on MD5 and SHA-1, described in [[MD5]] and [[SHA-1]], are exactly this birthday-style scenario. They are devastating for signatures because the attacker controls both prefixes.

## The attack workflow

The diagram shows the fixed-target second-preimage search. It resembles the preimage search, but the attacker starts with a known message and excludes it from the answers.

```mermaid
flowchart TD
    M1["Given message m1 and digest H(m1)"] --> GEN["Generate candidate m2"]
    GEN --> COMP{"m2 differs from m1?"}
    COMP -->|"no"| GEN
    COMP -->|"yes"| HASH["Compute H(m2)"]
    HASH --> EQ{"H(m2) equals H(m1)?"}
    EQ -->|"no"| GEN
    EQ -->|"yes"| WIN["Second preimage found"]
```

The birthday-style variant replaces the single-target loop with a store of hashed candidates and a check for any repeated digest. That is the algorithm derived in [[Birthday-Attacks-Hash]].

## Long-message second preimages

There is a subtle attack on Merkle-Damgård hashes that can reduce the work below $2^n$ when the original message is very long. To understand it, recall that a Merkle-Damgård hash processes blocks sequentially, so a message of $2^k$ blocks has $2^k$ intermediate chaining values.

An attacker can search for a message block that maps one of those intermediate values back to an earlier intermediate value, forming a cycle. The number of available starting points is $2^k$, so the work to find such a block is about $2^{n-k}$ rather than $2^n$. Once a cycle is found, the attacker can splice the message and obtain a second preimage of the long message with fewer than $2^n$ operations.

For SHA-1 with $n = 160$, a message of length about $2^{60}$ bits would reduce the second-preimage work to about $2^{100}$. That is still far beyond current capability, and such enormous messages are unusual. The attack is conceptually important because it shows that the construction, not just the compression function, affects second-preimage resistance. Sponge and wide-pipe designs avoid this issue.

## Relationship to the other properties

Second-preimage resistance sits between collision resistance and preimage resistance in a useful way.

Collision resistance implies second-preimage resistance for a randomly chosen target. If you can find collisions cheaply, choose a random message and find a colliding partner; that partner is a second preimage with high probability. Consequently, MD5 and SHA-1, whose collision resistance is broken, cannot be relied on for second-preimage resistance either, even though direct second-preimage attacks remain hard.

Second-preimage resistance does not imply preimage resistance in general. One can construct artificial functions where finding a partner for a known input is hard but inverting an arbitrary digest is easy. For standard hashes the two properties tend to hold together.

Second-preimage resistance does not follow from preimage resistance. A hash can be hard to invert while still allowing an attacker to modify a known message without changing its digest.

For a rigorous treatment of these implications, see [[Hash-Properties]].

## A toy second-preimage search

The following example uses a deliberately insecure 16-bit hash made from the first two bytes of SHA-256. It is educational only. The task is to find a different message with the same truncated digest as `original document`.

```python
import hashlib

def tiny_hash(m: bytes) -> bytes:
    return hashlib.sha256(m).digest()[:2]

m1 = b"original document"
target = tiny_hash(m1)
print("target:", target.hex())

for i in range(200000):
    m2 = f"candidate-{i}".encode()
    if m2 != m1 and tiny_hash(m2) == target:
        print("found:", m2.decode(), "after", i + 1, "trials")
        break
```

Objective: see that the substitute message need not resemble the original, and that the search is over a target digest. Dependencies: Python 3.11, standard library only. The 16-bit output means a match is expected after about $2^{16} = 65536$ trials, though the actual number varies.

Verified output on Python 3.11:

```text
target: 68ac
found: candidate-118481 after 118482 trials
```

The full SHA-256 digest of `original document` begins with `68ac529512cd4a0a52f589badee948016727b2fc244b3653deb91ed84a700052`, so both `original document` and `candidate-118481` share the truncated digest `68ac`. Rerunning the script with a different original message will produce a different target and a different matching trial number. With a real 256-bit digest, the analogous loop would require about $2^{256}$ trials and would never finish.

## Real algorithms and current status

For SHA-256, SHA-512, SHA-3, SHAKE, BLAKE2, and BLAKE3, no practical second-preimage attack against a fixed message is known. The generic work factors apply.

MD5 and SHA-1 deserve special treatment. Their collision resistance is broken, and chosen-prefix collision techniques let an attacker prepare two messages with a shared digest before one is signed. That effectively delivers a second preimage in the chosen-starting-point model. For any protocol where an attacker can influence the original document, they must be treated as unusable. RFC 6151 states that MD5 is no longer acceptable where collision resistance is required, and the 2017 and 2020 SHA-1 results led NIST to announce a full phase-out by 2030.

The practical rule is simple: if a system needs to bind an identity to a particular document, use SHA-2, SHA-3, or BLAKE3, and avoid MD5 and SHA-1 entirely.

## Applications that rely on second-preimage resistance

Digital signatures sign a digest of a document. A verifier who has the signed digest must be confident that the document has not been swapped. That confidence comes from second-preimage resistance in the fixed-target sense.

Certificate transparency and software bill of materials systems record hashes of artifacts in append-only logs. Replacing an artifact without changing its recorded hash should be infeasible.

File integrity monitoring stores hashes of trusted system files. An attacker who modifies a binary must not be able to produce a different binary with the same stored hash.

Content-addressed storage names data by its digest. A second preimage would allow one address to refer to two different pieces of content, corrupting the addressing scheme.

In all of these, the attacker usually has some influence over the new content but not over the already recorded digest, which is precisely the fixed-target setting.

## Common mistakes

Confusing collisions with second preimages leads to the wrong security estimate. A public collision attack on a hash does not by itself produce a second preimage of a specific file, but chosen-prefix techniques often close that gap in real protocols.

Assuming that second-preimage resistance protects a signature when the attacker can choose the signed content is wrong. That is the birthday-style setting, with a $2^{n/2}$ cost.

Using a 128-bit hash and claiming 128 bits of protection against substitution is wrong when the attacker controls the first message; the birthday cost is $2^{64}$.

Ignoring length-extension issues is another error. Length extension is a structural property of Merkle-Damgård hashes, distinct from second-preimage resistance but relevant to the same protocols. See [[Padding-in-Hash-Functions]].

## Summary

Second-preimage resistance prevents substituting a different message for a known one without changing the hash. The generic work is $2^n$ for a fixed target and about $2^{n/2}$ when the attacker chooses the starting message and uses a birthday search. Long messages processed by Merkle-Damgård hashes can lower the fixed-target cost somewhat, but not enough to be practical for current algorithms. MD5 and SHA-1 fail the chosen-starting-point version through chosen-prefix collisions and are deprecated; SHA-2, SHA-3, and BLAKE3 remain appropriate.

## A worked long-message scenario

To see why message length affects second-preimage work in a Merkle-Damgård hash, consider a document of $2^{20}$ blocks hashed with a 160-bit chaining value. The computation visits $2^{20}$ intermediate chaining values, one after each block. Those values are all potential targets.

An attacker who wants a second preimage does not have to aim at the final digest directly. They can search for a message block that causes some intermediate value to reappear later in the chain. If a block $B$ satisfies $f(CV_i, B) = CV_j$ for $j > i$, the attacker can splice the message at that point and obtain a different input with the same final digest.

The number of available pairs $(i, j)$ is roughly $2^{40}$ for this message, so the expected work drops from $2^{160}$ to about $2^{120}$ by the birthday-style argument. This is still far beyond reach, but it is a real reduction. A much longer message would reduce the work further.

The attack requires the attacker to know the intermediate chaining values. In a Merkle-Damgård hash they can be recomputed from the known message, which is why the attack applies. A sponge hash does not expose its internal states, and a tree hash does not have a single sequential chain, so the same technique does not carry over.

This scenario matters most for systems that hash very large, attacker-influenced objects. It is one reason modern designs prefer internal states larger than their outputs.

## Protocol case studies

Certificate issuance depends on second-preimage resistance in the fixed-target sense. A certificate authority signs a digest of the certificate contents. If an attacker can change the contents without changing the digest, they can turn a harmless certificate into a powerful one. MD5 chosen-prefix collisions made this possible in 2008, which is why certificate authorities abandoned MD5.

Software update systems have the same requirement. An update package is accompanied by a signed digest. A second preimage would let an attacker substitute malware while keeping the valid signature. Code-signing systems moved from SHA-1 to SHA-256 well before practical SHA-1 collisions, precisely because the consequence of failure is severe.

Content-addressed storage needs the property in a slightly different way. If two different objects can share an address, a lookup by address may return the wrong object. Systems such as Git add explicit collision detection and have moved toward stronger hash options.

In all three cases, an attacker can influence the new content but not the already recorded digest. That is the fixed-target setting with $2^n$ work. Problems arise when the attacker can also influence the original content before it is hashed, because then the birthday-style $2^{n/2}$ attack applies. Protocols should therefore specify who controls each field and make sure that untrusted input cannot be placed in the hashed structure without a clear boundary.

## Keeping the three games separate

Students often mix up preimage, second preimage, and collision resistance because all three involve equal hashes. A simple set of questions keeps them distinct.

Ask what the attacker starts with. If the attacker is given only a digest, the task is a preimage. If they are given a particular message and its digest, and must find a different message, it is a second preimage. If they start with nothing and may choose both messages, it is a collision.

Then ask what the attacker is free to choose. In the collision game the attacker chooses both inputs, which is why the birthday shortcut applies. In the fixed-target second-preimage game the first input is fixed by the challenger, so the attacker must hit one digest and needs $2^n$ work. In the signature-substitution variant the attacker chooses the first input before it is authenticated, so the birthday shortcut returns and the work drops to $2^{n/2}$.

Finally ask what breaks in the application. Preimage failure exposes hidden inputs such as tokens. Second-preimage failure lets an attacker swap a known document. Collision failure lets an attacker prepare two documents and obtain a signature on one. Each failure mode maps to a different protocol requirement.

## References

- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [RFC 6151: Updated Security Considerations for the MD5 Message-Digest and the HMAC-MD5 Algorithms](https://www.rfc-editor.org/rfc/rfc6151) — S. Turner and L. Chen, IETF, March 2011. Accessed 2026-11-24.
- [SHA-1 is a Shambles - First Chosen-Prefix Collision on SHA-1 and Application to the PGP Web of Trust](https://eprint.iacr.org/2020/014) — G. Leurent and T. Peyrin, Cryptology ePrint Archive, 2020. Accessed 2026-11-24.
- [NIST Retires SHA-1 Cryptographic Algorithm](https://www.nist.gov/news-events/news/2022/12/nist-retires-sha-1-cryptographic-algorithm) — National Institute of Standards and Technology, December 15 2022. Accessed 2026-11-24.
- [RFC 4270: Attacks on Cryptographic Hashes in Internet Protocols](https://www.rfc-editor.org/rfc/rfc4270) — P. Hoffman and B. Schneier, IETF, November 2005. Accessed 2026-11-24.
- [Python hashlib documentation](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation, current. Accessed 2026-11-24.
