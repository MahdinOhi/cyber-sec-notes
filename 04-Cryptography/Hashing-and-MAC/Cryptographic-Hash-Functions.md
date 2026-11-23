---
title: Cryptographic Hash Functions
aliases:
  - Secure Hash Functions
  - Crypto Hash
tags:
  - cryptography
  - hashing
  - security-model
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Cryptographic Hash Functions

> [!info]+ Key idea
>
> A cryptographic hash function is a public, deterministic, fixed-output function that behaves like a random function: its output reveals nothing about the input, and finding inputs with a given relationship (a preimage, a second preimage, or a collision) is infeasible. Its security is measured in bits of work, not in lines of code.

## Formal definition and the security model

A hash function is a mathematical function $H$ that maps an input message $m$ of arbitrary length to an output $h$ of fixed length $n$ bits:

\[
h = H(m), \quad h \in \{0,1\}^n
\]

Here $n$ is the output length in bits, $\{0,1\}^n$ is the set of all bit strings of length $n$, and $m$ can be any length. For SHA-256, $n = 256$. For MD5, $n = 128$.

A cryptographic hash function must also be efficient: computing $H(m)$ should take time roughly proportional to the length of $m$. Efficiency and security are both required. A function that is secure but takes a year to hash a kilobyte would be useless.

The function is public. There is no secret parameter, in line with Kerckhoffs's principle (the idea that a cryptographic system should remain secure even if everything about it except the key is known). Anyone can compute a hash, which is why hashes can serve as public fingerprints. Security comes from the computational difficulty of inverting or finding structured pairs, not from hiding the algorithm.

> [!important]+ What "infeasible" means
>
> In cryptography, infeasible does not mean impossible. It means that the best known attack requires so many operations that no realistic adversary can perform them within a relevant time and budget. A typical baseline in modern standards is 112 bits of security, meaning roughly $2^{112}$ operations.

## The three security properties and their strengths

The standard trio of properties is preimage resistance, second-preimage resistance, and collision resistance. Each corresponds to a different game played between a challenger and an attacker, and each has a characteristic work factor for an ideal hash with an $n$-bit output.

| Property | Attacker is given | Attacker must find | Ideal work factor |
|---|---|---|---|
| Preimage resistance | a hash value $y$ | any $m$ with $H(m) = y$ | $2^n$ |
| Second-preimage resistance | a message $m_1$ | any $m_2 \ne m_1$ with $H(m_2) = H(m_1)$ | $2^n$ for a fixed target |
| Collision resistance | nothing | any pair $m_1 \ne m_2$ with $H(m_1) = H(m_2)$ | $2^{n/2}$ |

The table deserves careful reading. Preimage and second-preimage attacks against a fixed, given target require brute-force search over roughly $2^n$ candidates, because the attacker is looking for one specific output value. Collision attacks are easier: the attacker is free to choose both inputs, so the birthday effect reduces the work to about $2^{n/2}$. This is the origin of the rule that an $n$-bit hash gives $n$ bits of preimage security but only $n/2$ bits of collision security.

There is a subtlety about second-preimage resistance that causes confusion in the literature. Some sources quote a $2^{n/2}$ second-preimage figure because birthday-style search applies when the first message is not fixed in advance, as in the classic attack on naive signature schemes where the attacker first finds a colliding pair and then gets one member signed. For a genuinely fixed message, the work stays near $2^n$. Both numbers appear in the literature because they describe two different attack settings. The dedicated note [[Second-Preimage-Resistance]] separates them precisely, and [[Birthday-Attacks-Hash]] derives the $2^{n/2}$ bound.

The properties are related but not equivalent. Collision resistance implies second-preimage resistance: if you can find a second preimage for any chosen message, you can find a collision by picking a random message and looking for its second preimage. The converse does not hold. Preimage resistance does not imply collision resistance either. A hash can be one-way and still have easily found collisions. This is why standards specify all three.

## The random oracle model

To reason about hash functions, cryptographers often use an idealization called the random oracle model. In this model, the hash function is replaced by a truly random function that returns a fresh uniformly random $n$-bit answer for every new input, while always returning the same answer for the same input. No one can compute the function more cheaply than by querying the oracle.

A real hash function is deterministic and compactly described, so it cannot literally be a random function. Nevertheless, the random oracle model gives useful design targets and accurate estimates for generic attacks. When a designer says that SHA-256 provides 128-bit collision resistance, they mean it matches the random oracle bound of $2^{128}$ work for a 256-bit output.

The model has limits. It can be misleading for constructions where the internal structure is exploited, as happened with MD5 and SHA-1. Proofs in the random oracle model do not automatically carry over to real hash functions. Treat the model as a measuring stick, not a proof of security.

## Construction families

Real hash functions are built by repeating a small compression step many times. Four main design families have appeared in practice.

### Merkle-Damgård

The Merkle-Damgård construction, published in 1979, processes fixed-size blocks through a compression function $f$ that takes the current chaining value and one block and returns the next chaining value:

\[
CV_0 = IV, \qquad CV_{i+1} = f(CV_i, M_i), \qquad H(m) = g(CV_t)
\]

Here $IV$ is a fixed initial value, $M_i$ is the $i$-th padded message block, $t$ is the number of blocks, and $g$ is a finalization function, often the identity. The construction has a useful proof: if the compression function is collision resistant, then the whole hash is collision resistant. This made it the dominant design for decades. MD5, SHA-1, and the SHA-2 family all use it. Its weaknesses are length-extension attacks, multicollisions, and the narrow-pipe problem; see [[Merkle-Damgard-Construction]] and [[Padding-in-Hash-Functions]].

### Sponge

The sponge construction, used by SHA-3, keeps a large internal state of $b = r + c$ bits, where $r$ is the rate and $c$ is the capacity. Message blocks of $r$ bits are absorbed into the state, interleaved with a permutation $f$. Output blocks of $r$ bits are then squeezed out, again interleaved with $f$. Only the rate part of the state is exposed, so the secret capacity acts as a security margin. The construction naturally supports variable-length output and resists length extension. See [[Sponge-Construction]] and [[SHA-3]].

### HAIFA and wide-pipe designs

HAIFA (Hash Iterative Framework with Incremental Hashing and Finalization) is a modification of Merkle-Damgård that feeds the block counter and the total message length into every compression call. This breaks length-extension attacks and makes the design more robust. BLAKE and BLAKE2 follow this style. A wide-pipe design uses an internal state substantially larger than the final output, so that finding internal collisions remains hard even when the output is short.

### Tree and ARX constructions

BLAKE3 uses a binary Merkle tree internally, hashing independent chunks so that many cores can work in parallel and so that a verifier can check a slice of a large file without hashing everything. Its compression function is based on add-rotate-XOR (ARX) operations borrowed from ChaCha20. See [[BLAKE3]].

## The hash family landscape

The diagram below groups the main algorithm families and shows which construction each uses.

```mermaid
flowchart TD
    ROOT["Cryptographic hash functions"] --> MD["Merkle-Damgård family"]
    ROOT --> SP["Sponge family"]
    ROOT --> TR["Tree and HAIFA family"]
    MD --> M5["MD5: 128 bits, broken collisions"]
    MD --> S1["SHA-1: 160 bits, broken collisions"]
    MD --> S2["SHA-2: 224 to 512 bits, recommended"]
    SP --> S3["SHA-3: 224 to 512 bits, recommended"]
    SP --> SK["SHAKE128 and SHAKE256, extendable output"]
    TR --> B2["BLAKE2, fast and keyed"]
    TR --> B3["BLAKE3, parallel and extendable"]
```

MD5 and SHA-1 are historically important but must not be used where collision resistance matters. SHA-2 and SHA-3 are the current NIST-approved choices. BLAKE2 and BLAKE3 are modern, fast, widely used designs that are not FIPS standards but have strong security records. The detailed comparison lives in [[Hash-Comparison]].

## What can go wrong

Hash functions fail in several distinct ways, and it is worth separating them now because the later notes do so in detail.

A broken compression function can allow collisions to be constructed with less work than the birthday bound. This is what happened to MD5 and SHA-1: cryptanalysts found differential paths through the compression function that are far more likely than random chance.

A structural weakness of the construction, such as length extension, can break a protocol even when the compression function is sound. In a length-extension attack, an attacker who knows $H(m)$ and the length of $m$ can compute $H(m \parallel p \parallel x)$ for a chosen suffix $x$ without knowing $m$, because the internal state after $m$ is essentially the digest. This is why secret-prefix MACs built as $H(secret \parallel message)$ are unsafe with Merkle-Damgård hashes. HMAC avoids the problem by hashing twice with different pads.

A short output limits all security properties. A 64-bit hash can be collided in about $2^{32}$ operations, which is trivial on modern hardware, regardless of how good the compression function is. See [[Hash-Length-and-Security]].

Implementation mistakes matter too. Feeding a program a string instead of bytes, truncating a digest, comparing hashes with a timing-dependent operation, or using a fast hash for passwords all undermine security even when the underlying primitive is strong.

## Standards and current status

NIST's Secure Hash Standard, FIPS 180-4, specifies SHA-1, SHA-224, SHA-256, SHA-384, SHA-512, SHA-512/224, and SHA-512/256. FIPS 202 specifies SHA-3 and the SHAKE extendable-output functions. The IETF specifies MD5 in RFC 1321 and BLAKE2 in RFC 7693.

Status matters as much as specification. NIST disallowed SHA-1 for digital signature generation years ago and in December 2022 announced that SHA-1 should be phased out of all specified protocols by the end of 2030, with a planned FIPS 180-5 that removes the SHA-1 specification. RFC 6151 states that MD5 is no longer acceptable where collision resistance is required. Neither MD5 nor SHA-1 should be chosen for a new design. SHA-2, SHA-3, SHAKE, BLAKE2, and BLAKE3 remain sound choices for their respective use cases.

> [!warning]+ Do not design your own hash
>
> Custom hash functions almost always fail in subtle ways. Use a standard algorithm through a maintained library. The educational implementations in this module exist to explain internal behavior, not to be deployed.

## Python: inspecting available algorithms

The following snippet lists the hash algorithms available in the local Python build and checks their output sizes. It uses only the standard library.

```python
import hashlib

for name in sorted(hashlib.algorithms_available):
    h = hashlib.new(name, b"abc")
    print(f"{name:12s} {len(h.digest()) * 8:4d} bits")
```

`hashlib.algorithms_available` reports algorithms provided by OpenSSL as well as Python's built-ins, so the exact list depends on the OpenSSL build. On the machine used to prepare this note it included `md5`, `sha1`, `sha224`, `sha256`, `sha384`, `sha512`, `sha512_224`, `sha512_256`, `sha3_224`, `sha3_256`, `sha3_384`, `sha3_512`, `shake_128`, `shake_256`, `blake2b`, `blake2s`, `ripemd160`, and `sm3`. Older systems may lack the SHA-3 or BLAKE2 entries; in that case upgrade Python or use a maintained library such as `cryptography`.

Some environments run Python in FIPS mode, where MD5 is blocked for security use. The following call makes the non-security intent explicit:

```python
import hashlib

h = hashlib.md5(b"abc", usedforsecurity=False)
print(h.hexdigest())
```

Expected output, verified on Python 3.11: `900150983cd24fb0d6963f7d28e17f72`. Use this only for tasks such as matching a legacy checksum, never for security.

## Applications that depend on the properties

Different applications lean on different properties, and knowing which one matters prevents bad design choices.

File integrity checking against accidental corruption needs only determinism and a low accidental-collision rate, so even a non-cryptographic checksum can suffice. Integrity against a deliberate attacker needs collision resistance or a MAC.

Digital signatures need collision resistance above all, because the signer signs a digest. A chosen-prefix collision lets an attacker obtain a signature on one document and transfer it to another.

Password verification needs preimage resistance plus deliberate slowness. Collision resistance is almost irrelevant because the attacker already knows the input.

Content addressing, as in Git, needs collision resistance so that two different objects cannot share an address, and preimage resistance is not the main concern.

Key derivation needs the hash to behave like a pseudorandom function when keyed. HMAC and HKDF are the standard tools there.

## Summary and links

This note framed hash functions as public, efficient, fixed-output functions with three quantifiable security goals, surveyed the construction families, and placed the major algorithms in their standards context. The next notes go deeper: [[Hash-Properties]] gives the full taxonomy, [[Preimage-Resistance]], [[Second-Preimage-Resistance]], and [[Collision-Resistance]] examine each property, [[Avalanche-Effect]] and [[Deterministic-Hashing]] cover behavioral requirements, and the construction and algorithm notes provide the internals.

## Design trade-offs that shape real hash functions

Every hash design makes compromises. Understanding the trade-offs makes the algorithm landscape much easier to remember.

The first trade-off is security versus speed. More rounds and a larger internal state generally make attacks harder but slow the function down. MD5 was fast because it used only 64 simple steps and a 128-bit state; that speed came with a security margin that cryptanalysis eventually erased. SHA-512 has a much larger state and 80 rounds, which makes it slower on short inputs but gives a large margin.

The second trade-off is state size versus output size. A narrow-pipe design such as SHA-256 keeps an internal state exactly as large as the digest. A wide-pipe design keeps a larger internal state and truncates at the end. The larger state makes internal collisions harder and reduces some long-message attacks. SHA-3 takes this idea furthest with a 1600-bit state even for a 224-bit output.

The third trade-off is structure versus flexibility. Merkle-Damgård hashes are simple and have a clean proof, but they process blocks sequentially and leak their chaining value. Sponge functions support variable output and hide their state, but also process sequentially. Tree hashes such as BLAKE3 can use many cores and support verified streaming, but their implementation is more complex.

The fourth trade-off is standard status versus raw performance. SHA-2 is approved and widely supported but not always the fastest. BLAKE3 is faster but not FIPS-approved. A regulated environment will choose the standard; a performance-critical open-source tool may choose BLAKE3.

The fifth trade-off is simplicity of analysis. Designs that use standard components and nothing-up-my-sleeve constants, such as SHA-2's cube-root values, are easier for the community to trust. Exotic designs with unexplained parameters attract suspicion even when no attack is known.

## How the field learned from failures

The history of hash functions is a sequence of lessons that shaped current practice.

The first lesson came from MD4 and MD5: a small number of rounds and a simple message schedule are vulnerable to differential cryptanalysis. Designers responded with more rounds and more complex schedules in SHA-1 and SHA-2.

The second lesson came from the structure itself. Length extension in Merkle-Damgård constructions showed that a clean collision-resistance proof does not guarantee safety in every protocol. This motivated the HAIFA framework and sponge construction, and it led to HMAC becoming the default way to key a hash.

The third lesson came from the gap between theory and practice. SHA-1 had a theoretical collision attack in 2005 but no working collision until 2017. The gap matters: a system cannot assume that a theoretical break is harmless, because attacks improve. NIST's long phase-out schedule for SHA-1 reflects the need to plan for improvements rather than wait for them.

The fourth lesson is that diversity matters. Because all early standard hashes shared one construction, a single structural discovery could have affected all of them. SHA-3 was selected partly to provide an independent design. The same reasoning supports keeping multiple hash families in standards today.

The fifth lesson is that implementation context changes the requirement. A checksum for accidental corruption has very different needs from a password hash or a signature digest. Choosing the right primitive requires understanding the application, not only the algorithm.

## References

- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [FIPS 202: SHA-3 Standard - Permutation-Based Hash and Extendable-Output Functions](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.202.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [RFC 6151: Updated Security Considerations for the MD5 Message-Digest and the HMAC-MD5 Algorithms](https://www.rfc-editor.org/rfc/rfc6151) — S. Turner and L. Chen, IETF, March 2011. Accessed 2026-11-24.
- [NIST Retires SHA-1 Cryptographic Algorithm](https://www.nist.gov/news-events/news/2022/12/nist-retires-sha-1-cryptographic-algorithm) — National Institute of Standards and Technology, December 15 2022. Accessed 2026-11-24.
- [Introduction to Modern Cryptography, Chapter 5](https://eprint.iacr.org/2018/1143) — J. Katz and Y. Lindell, textbook reference on hash-function definitions. Accessed 2026-11-24.
- [Python hashlib documentation](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation, current. Accessed 2026-11-24.
