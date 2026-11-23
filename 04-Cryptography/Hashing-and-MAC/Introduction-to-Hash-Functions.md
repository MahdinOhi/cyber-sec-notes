---
title: Introduction to Hash Functions
aliases:
  - Hash Function Basics
  - Hashing Introduction
tags:
  - cryptography
  - hashing
  - fundamentals
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Introduction to Hash Functions

> [!info]+ Key idea
>
> A hash function takes an input of any length and produces a short, fixed-length value called a hash, digest, or fingerprint. Cryptographic hash functions add strong guarantees that make the fingerprint a compact and trustworthy stand-in for the original data.

## What a hash function does

Imagine you have a file, a message, a password, or a whole disk image, and you want a short label that uniquely represents it. A hash function (a procedure that maps input data to a fixed-size output) gives you exactly that. You feed in data of any size, and out comes a string of bits of a fixed length. For SHA-256, the output is always 256 bits, which is 32 bytes, usually written as 64 hexadecimal characters. Whether the input is one byte or one terabyte, the output length never changes.

The input is usually called the message, the input string, or the preimage (the original data before hashing). The output is called the hash value, the hash, the message digest, or simply the digest. The process of computing it is called hashing.

The most basic expectation is that the same input always gives the same output. If you hash the word "cat" today and again next year on a different computer, you must get the same result. This property is called determinism, and it is what makes hashes useful as stable identifiers. A second expectation is that the function is fast to compute: hashing a large file should take a reasonable amount of time, not longer than reading the file itself.

The third expectation is the interesting one. In a normal, non-cryptographic hash function, the output is just a compact representation used for indexing. In a cryptographic hash function, the output is also a security barrier: it should be practically impossible to recover the input from the output, and practically impossible to find two different inputs that produce the same output. Those extra guarantees are what this module is about.

> [!note]+ Hash is not encryption
>
> Hashing is a one-way compression of information; encryption is a reversible transformation that preserves information. You cannot "decrypt" a hash. This difference is explored in the comparison table below.

## Where hash functions appear in everyday technology

Hash functions are everywhere in computing, often in places the user never sees.

In a hash table (a data structure that maps keys to storage locations), a simple hash function converts a key such as a username into an array index. This is the oldest and most common non-security use. The hash function here is chosen for speed and even distribution, not for security. A programmer would never use a cryptographic hash for a small in-memory hash table because it would be needlessly slow.

In a download, the website often publishes a checksum (a short hash of the file). After downloading, your machine computes the hash of the downloaded file and compares it with the published value. If they match, the file is very likely complete and uncorrupted. This is an integrity check (a check that data has not changed accidentally or maliciously).

In password storage, a system does not save your password. It saves a value derived from the password by a deliberately slow hashing process. When you log in, the system hashes what you typed and compares it with the stored value. This way, a stolen database does not directly reveal passwords. This specialized use is covered later in the password-hashing notes of Module 4.

In digital signatures, a signing algorithm does not encrypt the whole document with a slow public-key operation. It hashes the document to a short digest and signs the digest instead. This is both faster and mathematically convenient. The security of the signature then depends on the hash function being collision resistant.

In blockchains and content-addressed storage, the hash of the content is used as its address. Git, the version control system, names every commit, tree, and file object by the SHA-1 (later also SHA-256) hash of its contents. If a single bit of the content changes, the address changes. This makes tampering evident.

In message authentication codes and key derivation, hashes are combined with secrets to prove that a message came from someone who knows the key, or to stretch a small secret into a longer key. Those topics belong to the MAC and KDF sections of Module 4.

## A short history

The idea of a hash function for computing indexes dates back to the 1950s. Cryptographic hashing as a distinct discipline grew in the 1970s and 1980s, driven by the need for efficient digital signatures.

One early family was MD2, MD4, and MD5, designed by Ronald Rivest. MD4 was published in 1990 and broken quickly. MD5 followed in 1991 as RFC 1321 in 1992, producing a 128-bit digest. It was widely deployed for years before practical collision attacks destroyed its collision resistance in the 2000s.

The US National Institute of Standards and Technology (NIST) published the Secure Hash Standard, FIPS 180, in 1993, defining SHA with a 160-bit output. A corrected version, SHA-1, appeared in FIPS 180-1 in 1995. SHA-1 became the default hash for TLS certificates, code signing, and Git. Like MD5, it eventually fell to collision attacks, with a practical collision demonstrated in 2017 and NIST announcing its retirement in 2022.

FIPS 180-2 in 2002 introduced the SHA-2 family: SHA-256, SHA-384, and SHA-512, later joined by SHA-224, SHA-512/224, and SHA-512/256. SHA-2 remains a recommended standard today. It uses the Merkle-Damgård construction, the same general design as MD5 and SHA-1, but with stronger compression functions and larger outputs.

NIST ran a public competition for a next-generation hash and selected Keccak in 2012. The result was published as FIPS 202 in 2015 under the name SHA-3. SHA-3 uses a completely different design called the sponge construction, so it does not share the structural weaknesses of the Merkle-Damgård family. Alongside SHA-3 came the extendable output functions SHAKE128 and SHAKE256.

BLAKE2, published in 2012 and standardized as RFC 7693 in 2015, is a faster hash based on the ChaCha stream cipher's round function. BLAKE3, released in 2020, improves on BLAKE2 with a Merkle-tree design that allows parallel computation and an extendable output.

This module follows roughly that historical order: properties and constructions first, then MD5 and SHA-1 as cautionary examples, then SHA-2, SHA-3, SHAKE, BLAKE2, and BLAKE3 as the modern choices.

## The three jobs of a cryptographic hash

Cryptographic hash functions are usually asked to provide three related but distinct security properties. They are defined precisely in dedicated notes, but an intuitive introduction helps here.

Preimage resistance means that given only a hash value, you cannot find any input that produces it. This is the "one-way" property. It matters for password storage: an attacker who steals a stored hash should not be able to work out the password.

Second-preimage resistance means that given a specific input, you cannot find a different input with the same hash. This matters when a hash is attached to a particular document: an attacker should not be able to swap in a different document with the same fingerprint.

Collision resistance means that you cannot find any two different inputs that share a hash, even if you are free to choose both. This is the strongest of the three in the sense that a collision attack is the easiest to mount. It matters for digital signatures, where an attacker might prepare two documents, get one signed, and then present the other.

If you remember one thing from this introduction, let it be this: the difficulty of these attacks for a good n-bit hash is roughly 2^n for preimage and second-preimage attacks against a fixed target, and 2^(n/2) for collision attacks, because of the birthday effect. The factor-of-two-square-root difference between 2^n and 2^(n/2) explains why hash outputs need to be at least twice as long as the desired collision security level. The notes [[Hash-Length-and-Security]] and [[Birthday-Attacks-Hash]] derive this carefully.

## Hash functions compared with encryption

| Feature | Hash function | Encryption |
|---|---|---|
| Output length | Fixed, independent of input | Roughly proportional to input |
| Reversible | No, by design | Yes, with the key |
| Uses a key | No, for a plain hash | Yes |
| Main goal | Compact fingerprint, integrity | Confidentiality |
| Example | SHA-256, BLAKE3 | AES-GCM, RSA-OAEP |

A hash can be turned into a keyed function by mixing in a secret, which produces a message authentication code such as HMAC. That is still not encryption, because the output is not meant to be decoded back into the message.

## A first Python example

Python's standard library includes `hashlib`, which exposes all the common hash algorithms. No installation is needed. The following example hashes the three-byte string `abc` with several algorithms and prints the hexadecimal digest.

```python
import hashlib

data = b"abc"

for name in ("md5", "sha1", "sha256", "sha3_256", "blake2b"):
    h = hashlib.new(name, data)
    print(f"{name:10s} {len(h.digest()) * 8:3d} bits  {h.hexdigest()}")
```

Objective: see how the same input produces different fixed-length outputs under different algorithms. Dependencies: Python 3.11 or newer, standard library only. The call `hashlib.new(name, data)` constructs a hash object for the named algorithm and feeds in the bytes in one step. `digest()` returns raw bytes, while `hexdigest()` returns the printable hexadecimal form. `len(h.digest()) * 8` converts the byte length to bits.

Running this on Python 3.11 produced the following output, which was verified for this note:

```text
md5        128 bits  900150983cd24fb0d6963f7d28e17f72
sha1       160 bits  a9993e364706816aba3e25717850c26c9cd0d89d
sha256     256 bits  ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
sha3_256   256 bits  3a985da74fe225b2045c172d6bd390bd855f086e3e9d525b46bfe24511431532
blake2b    512 bits  ba80a53f981c4d0d6a2797b69f12f6e94c212f14685ac4b74b12bb6fdbffa2d17d87c5392aab792dc252d5de4533cc9518d38aa8dbf1925ab92386edd4009923
```

Common errors include passing a Python string instead of bytes, which raises a `TypeError`, and confusing `sha3_256` with `sha256`, which are entirely different algorithms. On some Linux distributions, `hashlib.md5` may be blocked in FIPS mode unless you pass `usedforsecurity=False`, because MD5 is disallowed for security use.

For larger inputs, you can feed data in chunks. This is essential for hashing files that do not fit in memory:

```python
import hashlib

h = hashlib.sha256()
with open("example.bin", "rb") as f:
    for chunk in iter(lambda: f.read(65536), b""):
        h.update(chunk)
print(h.hexdigest())
```

Each call to `update()` continues the same hash computation as if all chunks had been supplied at once. This works because the internal state carries forward between calls.

## The hashing pipeline at a glance

The diagram below shows the high-level flow from an arbitrary input to a digest, and the internal repetition of a compression step that most hash functions perform.

```mermaid
flowchart LR
    MSG["Message of arbitrary length"] --> PAD["Padding and length encoding"]
    PAD --> BLK["Split into fixed-size blocks"]
    BLK --> COMP["Compression function with chaining state"]
    COMP --> COMP
    COMP --> FIN["Final chaining state"]
    FIN --> OUT["Fixed-length digest"]
```

The message is first padded so its length is a multiple of the block size, and the original length is usually appended. It is then split into blocks. Each block is mixed with the current chaining state by a compression function (a function that combines a fixed-size state with one message block). The output becomes the state for the next block. After the last block, the state is the digest, sometimes after a final transformation. This is the Merkle-Damgård pattern used by MD5, SHA-1, and SHA-2; see [[Merkle-Damgard-Construction]]. SHA-3 instead uses a sponge, described in [[Sponge-Construction]].

## Common misconceptions

A hash is not unique in the mathematical sense. Because the input space is infinite and the output space is finite, collisions must exist by the pigeonhole principle. Security relies on collisions being infeasible to find, not on being impossible.

A longer hash is not automatically better in every dimension. Speed, resistance to length extension, availability of hardware support, and standard status all matter. The comparison in [[Hash-Comparison]] weighs these factors.

A hash does not prove who created a message. It only shows that the data has not changed relative to a reference value. To attach identity, you need a MAC ([[Message-Authentication-Codes]]) or a digital signature.

Finally, a hash of a password is not the same as a password hash in the security sense. Ordinary fast hashes are the wrong tool for storing passwords because an attacker can test billions of guesses per second. Slow, memory-hard functions such as Argon2 are required.

## Where to go next

The natural next step is [[Cryptographic-Hash-Functions]], which states the security model formally and surveys the design families. [[Hash-Properties]] then unpacks the individual properties, and the three resistance notes examine each one in depth. For hands-on verification, every algorithm note in this module includes Python examples and official test vectors.

## The digest as a compact identity

One of the most useful ways to think about a digest is as a compact identity for a large object. If two files have the same SHA-256 digest, the practical assumption is that they are the same file. This assumption is so widely used that it is easy to forget it is a security claim rather than a mathematical fact.

Consider a package manager downloading a software archive. The repository publishes a 64-character hexadecimal string. After the download finishes, the package manager hashes the archive locally. If the computed string matches the published one, the package manager treats the archive as identical to the one the maintainers released. No one compares the files byte by byte; the digest stands in for the entire object.

The same idea appears in distributed systems. A content delivery network can store an object once and refer to it by digest in many places. A deduplicating backup system can avoid storing the same block twice if the digest is already known. A distributed file system can ask a peer for a block by digest and then verify that the received bytes hash to the requested value. In each case the digest is a short, stable handle for data that may be very large.

The handle is only trustworthy if collisions are infeasible. If someone could construct a malicious archive with the same digest as the legitimate one, the package manager would accept it. This is why a collision-resistant hash is required for security-sensitive content addressing, while a weak checksum is enough for detecting accidental corruption.

An important detail is that the digest identifies bytes, not meaning. Two documents that say the same thing in different words have different digests. Two files that differ only in metadata, such as a timestamp inside a document, also have different digests. Apps that want semantic identity must normalize the content before hashing it, and normalization itself must be specified carefully so that two implementations agree.

## How hashing supports the security goals

The vault's broader security model distinguishes confidentiality, integrity, authentication, and non-repudiation. Hashing contributes to three of them in distinct ways.

For integrity, a hash stored at a trusted point in time can be compared with a freshly computed hash later. If they differ, the data changed. This detects both accidental damage and deliberate modification, provided the stored hash itself is protected. A hash stored next to the file it protects proves very little, because an attacker can replace both.

For authentication, a hash must be combined with a secret. HMAC uses a hash as a building block to produce a tag that only someone who knows the key could have made. A bare hash cannot authenticate anyone, because everyone can compute it.

For non-repudiation, a digital signature hashes the message and signs the digest with a private key. The signature is strong evidence of who signed, but that evidence is only as trustworthy as the hash. If the hash admits chosen-prefix collisions, a signature on one document can be transferred to another, which is exactly what happened with MD5 and SHA-1 certificates.

Confidentiality is not a goal of hashing at all. A digest does not hide the input in the sense that encryption does. It merely makes recovery infeasible for a high-entropy input. Short or predictable inputs can often be guessed and verified against a digest, which is why password storage needs special treatment.

## A verification checklist for beginners

When you meet a hash function in a protocol or a tool, a short set of questions will reveal most of what you need to know.

First, ask which algorithm is specified and whether it is still approved. If the answer is MD5 or SHA-1, treat the protocol as legacy and look for a migration path.

Second, ask how many bits of output are used. A truncated digest may reduce collision security below the required level. Sixty-four bits of output means about thirty-two bits of collision security.

Third, ask whether the hash is used alone or with a key. A bare hash gives an integrity reference, not authentication. A MAC or signature is needed for identity.

Fourth, ask whether the input includes a length or delimiter. Concatenating fields without separators can let an attacker move bytes from one field into another while keeping the digest unchanged.

Fifth, ask whether the environment requires FIPS-approved algorithms. If it does, SHA-2, SHA-3, and SHAKE are available, while BLAKE2 and BLAKE3 are not.

Answering these five questions prevents the most common design errors and prepares you for the deeper property notes that follow.

## References

- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [FIPS 202: SHA-3 Standard - Permutation-Based Hash and Extendable-Output Functions](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.202.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [RFC 1321: The MD5 Message-Digest Algorithm](https://www.rfc-editor.org/rfc/rfc1321) — R. Rivest, IETF, April 1992. Accessed 2026-11-24.
- [RFC 7693: The BLAKE2 Cryptographic Hash and Message Authentication Code (MAC)](https://www.rfc-editor.org/rfc/rfc7693) — M. Saarinen and J.-P. Aumasson, IETF, November 2015. Accessed 2026-11-24.
- [Python hashlib documentation](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation, current. Accessed 2026-11-24.
- [NIST Retires SHA-1 Cryptographic Algorithm](https://www.nist.gov/news-events/news/2022/12/nist-retires-sha-1-cryptographic-algorithm) — National Institute of Standards and Technology, December 15 2022. Accessed 2026-11-24.
