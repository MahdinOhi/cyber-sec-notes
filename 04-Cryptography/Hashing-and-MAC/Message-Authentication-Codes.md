---
title: Message Authentication Codes
aliases:
  - MAC
  - MACs
  - Keyed Message Digest
tags:
  - cryptography
  - hashing
  - mac
  - authentication
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Message Authentication Codes

> [!info]+ Key idea
>
> A message authentication code (MAC) is a short, key-dependent tag computed from a message and a secret key. Anyone who knows the key can create and verify the tag, which proves to the verifier that the message came from a key holder and was not changed in transit.

A message authentication code answers a practical question that an ordinary hash function cannot answer: did this message come from someone who shares my secret, and is it exactly the message that person sent? The answer is a small piece of data called a tag, an authenticator, or a MAC value. The sender computes the tag from the message and a secret key, then sends both. The receiver recomputes the tag from the received message using the same key and compares. If the values match, the receiver accepts; otherwise the receiver rejects.

This mechanism is one of the most widely used cryptographic tools in the world. Every time a web browser completes a TLS handshake, MACs (in the form of HMAC inside the Finished messages and as part of AEAD record protection) confirm that handshake messages were not altered. Every time an IPsec or WireGuard packet is accepted, a MAC or an authenticator derived from a keyed hash confirms its origin. Password-derived keys, API request signatures, and software update manifests use the same idea.

The purpose of this note is to build the concept from first principles: what problem MACs solve, what security definition they aim for, how they are constructed, what attacks they resist, and where they are used. Notes [[HMAC]], [[CMAC]], [[GMAC]], and [[Poly1305]] cover the major constructions in detail, while [[Authentication-vs-Integrity]] and [[MAC-vs-Digital-Signature]] place MACs in the wider landscape of security goals.

## The problem a MAC solves

Imagine two parties, Alice and Bob, who already share a secret key $K$. This is the standard assumption of symmetric cryptography, and it is not a weakness of the setting. In many real systems the shared secret was established earlier by a key exchange, provisioned by an administrator, or derived from a password. Alice wants to send Bob a message $m$ over an insecure channel. An attacker, Eve, can read, delete, replay, and modify anything on that channel.

An ordinary cryptographic hash such as SHA-256 produces a checksum $h = H(m)$. Bob can recompute $h$ and detect accidental corruption, which is useful. But Eve can also recompute $H(m')$ for a modified message $m'$ and replace both the message and its hash. The hash alone carries no secret, so it provides no evidence about who created the message. Worse, for hash functions built on the Merkle-Damgård construction (MD5, SHA-1, and the SHA-2 family), an attacker who knows $H(m)$ can often compute $H(m \parallel \text{extension})$ for an appended suffix without knowing the original message prefix, an attack explored in [[Keyed-Hashing-Mistakes]] and [[Hash-Based-Authentication]].

A MAC adds the secret key to the computation:

$$
T = \operatorname{MAC}(K, m)
$$

Here $K$ is the secret key, $m$ is the message of arbitrary length, and $T$ is the tag, typically 128 to 512 bits long. Alice sends $(m, T)$. Bob receives $(m', T')$ and computes $T^{*}=\operatorname{MAC}(K,m')$. He accepts only if $T'$ and $T^{*}$ are equal. Because Eve does not know $K$, she cannot compute the correct tag for a message she invented, and she cannot tweak a message while keeping the tag valid (except with negligible probability). This property is called unforgeability, and it is the formal security goal of a MAC.

## A precise security goal: existential unforgeability

Cryptographers do not accept vague claims like "the tag is hard to guess". They define an experiment in which an adversary plays against a challenger. The standard notion for MACs is existential unforgeability under chosen-message attack, abbreviated EUF-CMA. The word "existential" means the attacker wins if they can forge a tag for *any* new message, even a meaningless one. The word "chosen-message" means the attacker can ask for tags on messages of their choosing.

The experiment runs as follows.

1. The challenger generates a secret key $K$ and gives the adversary access to a tagging oracle $\operatorname{MAC}(K,\cdot)$.
2. The adversary adaptively submits up to $q$ messages $m_1,\ldots,m_q$ and receives the corresponding tags $T_1,\ldots,T_q$.
3. The adversary outputs a candidate pair $(m^{*},T^{*})$.
4. The adversary wins if $m^{*}$ is not one of the queried messages and $\operatorname{MAC}(K,m^{*}) = T^{*}$.

A MAC is EUF-CMA secure if every efficient adversary has only a negligible probability of winning this game. Two details matter. First, the adversary is allowed to learn many valid message-tag pairs, so a design that leaks the key after a few queries is broken. Second, the new message must genuinely be new: a replay of a previously observed pair is not a forgery in this definition, which is why protocols add nonces and sequence numbers to prevent replay at the protocol level, as discussed in [[Message-Integrity]].

For a good MAC with an $n$-bit tag, the best generic strategy is guessing a tag at random, which succeeds with probability about $2^{-n}$ per attempt. This is why 128-bit tags are the usual minimum for new designs: an attacker with realistic computing resources cannot win by guessing. Short tags such as 32 bits are dangerous in high-volume systems, because the birthday-bound-style accumulation of attempts can make a success likely; see [[Birthday-Bound]] for the general mathematics.

## How MACs are constructed

Three main families of MAC construction appear in practice.

Keyed hash constructions derive a MAC from a cryptographic hash function. HMAC (RFC 2104) is the dominant example and is examined in full in [[HMAC]]. Its strength is that it works with existing, well-analysed hash implementations such as SHA-256 and SHA-3, and its security proof reduces to properties of the underlying compression function. The important design lesson from HMAC is that a plain "hash the key next to the message" construction is not enough; the key must be mixed in through a structure that defeats length extension.

Block-cipher-based constructions build a MAC from a block cipher used with a secret key. CMAC (RFC 4493) uses AES with derived subkeys and handles messages of any length, as covered in [[CMAC]]. Earlier designs such as CBC-MAC require careful restrictions on message lengths and are easy to misuse. The appeal of block-cipher MACs is that they need only an AES implementation, which is often already present for encryption.

Universal-hash and polynomial constructions compute a tag by evaluating a polynomial over a finite field with a secret multiplier. GMAC, the authentication component of GCM, uses GHASH over the field $\mathbb{F}_{2^{128}}$ and is described in [[GMAC]]. Poly1305 (RFC 8439) uses arithmetic modulo the prime $2^{130}-5$ and is described in [[Poly1305]]. Polynomial MACs are extremely fast in software, but many of them are one-time or nonce-dependent: reusing a key-nonce pair can reveal the authentication key. ChaCha20-Poly1305 handles this by deriving a fresh one-time Poly1305 key from the nonce for every message.

All three families share the same interface. The MAC function is deterministic: the same key and message always produce the same tag. (Randomised MACs exist in theory but are rarely deployed.) The function is keyed: without the key, computing a valid tag for a new message should be infeasible. And the output is compact: a fixed-length string independent of the message length.

## The verification step and its dangers

Verification is conceptually trivial: recompute and compare. In practice this step has caused real vulnerabilities. A naive implementation in a high-level language might write:

```python
# Educational illustration only - do not use this pattern for verification.
def unsafe_verify(received_tag: bytes, expected_tag: bytes) -> bool:
    return received_tag == expected_tag
```

The problem is that the `==` operator on byte strings in many languages returns as soon as it finds a differing byte. An attacker who can measure the verification time with sufficient precision can learn how many leading bytes matched, then guess the tag one byte at a time. This is a timing side channel, and it applies to MAC verification, password comparisons, and signature checks. The fix is a constant-time comparison function. Python provides `hmac.compare_digest`, and this is covered in detail in [[Timing-Safe-Comparison]].

A second verification pitfall is accepting tags of variable length. If the implementation compares only the prefix of the supplied tag against the computed tag, an attacker can submit a one-byte tag and succeed with probability $2^{-8}$. Always require the received tag to have exactly the expected length before comparing. A third pitfall is using different keys for tagging and verification in a bidirectional protocol without realising it; many protocols derive separate traffic keys for each direction precisely to avoid reflection attacks.

## What a MAC does and does not provide

It is tempting to say "a MAC provides authentication and integrity" and stop there. That sentence is a useful shorthand but it hides important qualifications, which [[Authentication-vs-Integrity]] unpacks.

A MAC provides data-origin authentication in the limited sense that the message was created by someone holding $K$. It does not identify which person that was if the key is shared among many devices. It provides integrity in the sense that unauthorised modification will be detected with overwhelming probability. It does not repair corrupted data or tell you which bits changed.

A MAC does not provide non-repudiation. Because the key is shared, Bob can compute the same tag Alice did. If Alice later denies sending the message, Bob cannot prove to a third party that Alice, rather than Bob himself, created it. This is the fundamental reason digital signatures exist, and the comparison is developed in [[MAC-vs-Digital-Signature]].

A MAC does not provide public verifiability. Verification requires the secret key, so anyone who can verify can also forge. This is acceptable in two-party or small-group settings where all verifiers are trusted, but it rules out use cases such as software signing where millions of users must verify a tag but must not be able to create one.

A MAC does not, by itself, provide confidentiality. The message is sent in cleartext. When both secrecy and authenticity are needed, the correct tool is authenticated encryption (AEAD), which combines a cipher with an integrity mechanism in a single construction; see [[AEAD]] and, for the combined design, [[GMAC]]. Encrypting a message and appending a MAC computed independently is possible but easy to get wrong, because the MAC must cover the ciphertext, the nonce, and any associated data.

A MAC does not prevent replay. If Eve records a valid $(m,T)$ pair and sends it again later, verification succeeds. The receiver must add freshness, normally with a nonce, timestamp, or sequence number that is itself covered by the MAC.

## Real-world uses

Transport security is the largest user. In TLS 1.3, the Finished message is a MAC over the entire handshake transcript keyed with a key derived from the master secret; see [[HKDF-in-TLS]] (planned in Module 5) and [[Hash-Based-Authentication]]. Record protection uses AEAD algorithms whose authentication component is a MAC. IPsec ESP uses HMAC or AES-GCM. WireGuard uses BLAKE2s-based keyed hashing and Poly1305-style authentication in its Noise construction.

Network management protocols use MACs heavily. SNMPv3 uses HMAC with MD5 or SHA for message authentication. DNSSEC is a notable exception: it uses public-key signatures rather than MACs precisely because verification must be public.

Application-level uses include webhook request signatures (HMAC over the request body with a shared secret), password-derived tokens, JSON Web Tokens with HMAC signing (HS256), and cookie integrity protection. Cloud storage systems compute HMACs over object metadata to detect tampering. Firmware update manifests are often signed with public keys, but internal distribution within a single organisation sometimes uses MACs where all endpoints hold a provisioning key.

Password storage is a related but different application. The same keyed hash primitive appears in PBKDF2 and in the HMAC inside Argon2's design, but the security game changes: for passwords the attacker knows the "message" and tries to guess it, so the construction must be deliberately slow and salted. That subject begins in [[Password-Hashing]].

## Selecting a MAC

When choosing a MAC for a new system, the following reasoning applies.

If an AEAD mode is available, prefer it over composing encryption and a MAC yourself. AES-GCM and ChaCha20-Poly1305 are the two dominant choices, and both are defined with their authentication component built in. GCM is fast in hardware on CPUs with AES-NI; ChaCha20-Poly1305 is fast in software and avoids AES timing issues on devices without AES acceleration.

If a standalone MAC is needed, HMAC-SHA-256 is the safest default because it is widely supported, well studied, and available in every major cryptographic library. HMAC-SHA-3 is also sound. AES-CMAC is appropriate when only an AES primitive is available. Poly1305 should not be used directly as a general-purpose MAC by application code, because its keys are one-time; it belongs inside a protocol that derives a fresh key per message.

The tag should be at least 128 bits. Truncating tags saves bandwidth but directly reduces forgery resistance. Keys should come from a secure random generator or a KDF, should be at least 128 bits long, and must not be reused across different protocols, because cross-protocol reuse can turn a secure MAC into an insecure oracle.

## Summary

A MAC is a keyed checksum. It gives a party that holds the secret key the ability to verify both the origin and the integrity of a message, and it gives an attacker without the key no practical way to produce a valid tag for a new message. Its security is captured by the EUF-CMA experiment, its constructions come from keyed hashes, block ciphers, or polynomial evaluation, and its correct use requires a constant-time comparison, adequate tag length, nonce or sequence coverage against replay, and careful key separation. Its most important limitation is that the shared key makes verification private, which is why public-key signatures are needed when many parties must verify but none may forge.

## Security proofs and construction patterns

Understanding why MAC constructions work helps in judging new designs. The standard approach in modern cryptography is to build a MAC from a pseudorandom function (PRF). A PRF is a keyed function that cannot be distinguished from a truly random function by any efficient attacker who can query it. If $F$ is a secure PRF with an $n$-bit output and we define $\operatorname{MAC}(K,m)=F_K(m)$, then the resulting MAC is secure: a tag for a new message is indistinguishable from a random $n$-bit string, so guessing succeeds with probability about $2^{-n}$.

This is the theoretical foundation beneath the practical constructions. HMAC is proved to be a PRF when the underlying compression function behaves like one. CMAC is proved secure when the block cipher is a secure pseudorandom permutation. GMAC and Poly1305 come from the theory of universal hashing: a family of hash functions is $\epsilon$-almost universal if any two distinct messages collide under a randomly chosen member of the family with probability at most $\epsilon$. A tag built from such a family plus a one-time pad has a forgery probability bounded by $\epsilon$.

Two generic composition patterns are worth knowing. Encrypt-then-MAC means computing $C=E_{K_1}(m)$ and $T=\operatorname{MAC}_{K_2}(C)$, then sending $(C,T)$. MAC-then-encrypt and encrypt-and-MAC are also possible, but they have weaker general security guarantees and have led to real attacks. The AEAD constructions standardised by the IETF choose a secure composition once and expose a simple interface; [[AEAD]] explains the result. When building a protocol, use AEAD rather than making this choice yourself.

## Historical development

Message authentication codes predate modern cryptography in the form of handwritten signatures and sealed documents, but their digital history begins in the 1970s and 1980s with bank networks. Early systems used DES in CBC mode to generate a cryptographic check value. The ANSI X9.19 standard defined a retail MAC based on double DES, and the need for something faster and more flexible drove research through the 1990s.

That decade produced both the problem and the solution. Researchers showed how naive keyed hashes such as $H(K\parallel m)$ fail to length extension, and in 1996 Krawczyk, Bellare, and Canetti published HMAC with a proof that made it acceptable for standards use. RFC 2104 followed in 1997, and NIST adopted the construction in FIPS 198. CMAC was standardised in 2005 as a replacement for the restricted CBC-MAC. GCM and GMAC appeared in 2007, Poly1305 was adopted for IETF protocols in the 2010s, and KMAC was standardised for SHA-3 in 2016. The trajectory is clear: designs moved from ad hoc compositions toward primitives with proofs and self-contained parameter sets.

## MACs in storage and logging

Although the phrase "message authentication" suggests network traffic, the same tool protects stored data. A database record can carry a MAC computed over its fields with a key held by the application. When the record is read, the MAC is recomputed. This detects unauthorised modification by an attacker who has database access but not the application key, which is a realistic separation of privileges. [[Pepper]] discusses the same assumption in the password context.

Audit logs use a related idea. Each log entry includes a MAC or a hash chained to the previous entry, so removing or changing an old entry breaks the chain. Signing the chain head periodically with a private key adds public verifiability. Certificate transparency logs use Merkle trees for a scalable version of this design; [[Message-Integrity]] introduces hash chaining.

A key-management requirement follows: a MAC over stored data is only useful if the key is not available to whoever can modify the data. Storing both in the same database reduces the protection to a formatting check. The `07-Practical-Implementations/Key-Management/` notes in Module 7 cover the lifecycle in more detail.

## Testing and validation

A MAC implementation should be tested in three ways. Known-answer tests use published vectors and confirm the implementation computes the correct tag. Negative tests modify a single byte of the message or tag and confirm rejection. Interoperability tests compare against an independent implementation.

Do not invent expected outputs. Each standard has official vectors: RFC 4231 for HMAC with SHA-2, RFC 4493 for AES-CMAC, NIST SP 800-38D for GCM, RFC 8439 for ChaCha20-Poly1305, and RFC 9106 for Argon2. Record the library name and version that produced your results.

Edge cases deserve explicit tests. Empty messages, messages whose length is exactly one block, messages one byte shorter or longer than a block boundary, and very long messages catch padding and indexing errors. For HMAC, include keys shorter than the block size and keys longer than the hash output, because the normalisation rule changes at those boundaries.

Verification tests must also check failure handling. Confirm that a wrong tag aborts processing, that a tag of the wrong length is rejected before comparison, and that error messages are identical for all failure causes. A test that only checks the success path will not detect a timing or oracle flaw.

## Common misconceptions

A MAC is sometimes described as "a hash with a key". That is a useful picture but a dangerous one if it leads to placing the key next to the message and hashing once. The construction, not the presence of a key, is what provides security.

A MAC is sometimes said to "prove who sent the message". It proves that a key holder sent it. If a key is shared by a team, an operator, or multiple devices, the statement is weaker than it sounds.

A MAC is sometimes assumed to protect the whole protocol. It protects exactly the bytes covered by the tag. Headers, lengths, versions, and identifiers must be included, and replay must be handled separately.

Finally, a MAC is sometimes used as a password hash because it involves a key and a hash. That is unsafe: MACs are fast, and password storage requires slow, memory-hard functions. [[Keyed-Hashing-Mistakes]] collects these and related errors.

## References

- [RFC 2104: HMAC: Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — H. Krawczyk, M. Bellare, R. Canetti, IETF, February 1997. Accessed 2026-11-24.
- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — NIST, August 2015. Accessed 2026-11-24.
- [NIST SP 800-38D: Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf) — NIST, November 2007. Accessed 2026-11-24.
- [RFC 4493: The AES-CMAC Algorithm](https://www.rfc-editor.org/rfc/rfc4493) — J. Song, R. Poovendran, J. Lee, T. Iwata, IETF, June 2006. Accessed 2026-11-24.
- [RFC 8439: ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc8439) — Y. Nir, A. Langley, IETF, June 2018. Accessed 2026-11-24.
- [Introduction to Modern Cryptography, Chapter 9: Message Authentication](https://www.cs.umd.edu/~jkatz/imc.html) — J. Katz, Y. Lindell, CRC Press, 3rd edition, 2020. Accessed 2026-11-24.
- [Python `hmac` module documentation](https://docs.python.org/3/library/hmac.html) — Python Software Foundation, current. Accessed 2026-11-24.
