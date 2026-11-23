---
title: Deterministic Hashing
aliases:
  - Deterministic Hash
  - Repeatable Hashing
tags:
  - cryptography
  - hashing
  - properties
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Deterministic Hashing

> [!info]+ Key idea
>
> A plain hash is deterministic: the same bytes always produce the same digest, on every machine and at every time. That repeatability makes hashes usable as identifiers and integrity references, but it also enables precomputation attacks, which is why password storage deliberately adds randomness.

## What deterministic means

A function is deterministic if it always returns the same result for the same input. For a hash function this means:

\[
m_1 = m_2 \implies H(m_1) = H(m_2)
\]

If you hash the file `report.pdf` today and again next month, on a different computer and a different operating system, you get exactly the same digest. There is no random seed, no time dependence, and no hidden state. The algorithm is a fixed public procedure.

Determinism is a defining feature of hash functions. It is what allows a digest to be written down, published, stored in a database, or embedded in a certificate and checked later by someone else. If hashing were random, none of those uses would work.

Standard algorithms such as MD5, SHA-1, SHA-2, SHA-3, BLAKE2, and BLAKE3 are all deterministic. Their initialization values and constants are fixed by their specifications. Extendable-output functions are deterministic too: requesting $k$ bytes from SHAKE128 on a given input always returns the same $k$ bytes.

## Why repeatability is useful

Repeatability turns a digest into a stable name for data. Several important systems depend on it.

Content-addressed storage names objects by the hash of their contents. Git is the best-known example: a commit object is named by the SHA-1 or SHA-256 hash of its serialized content. Two developers who have the same content will independently compute the same object name, so they can exchange objects by name without negotiating identifiers. IPFS uses the same idea with multihashes.

Caching and deduplication systems use hashes as keys. A backup system can hash each block of a file and store only blocks it has not seen before. The hash must be deterministic for this to work, because the same block must always produce the same key.

Integrity verification compares a computed hash with a previously recorded one. Software distributors publish checksums or signed digests; users recompute the hash of the downloaded file and compare. Determinism is what makes the comparison meaningful.

Test vectors rely on determinism. A standard can publish the digest of the string `abc`, and every correct implementation must reproduce it. The vectors in this module's algorithm notes are examples.

Digital signatures hash a document before signing. The verifier rehashes the received document and checks the signature against that digest. If hashing were not deterministic, verification would fail.

## The diagram

The diagram below contrasts deterministic hashing with two related but different constructions.

```mermaid
flowchart TD
    A["Same input bytes"] --> B["Plain hash function"]
    B --> C["Same digest every time"]
    A --> D["Hash plus random salt"]
    D --> E["Different digest each time"]
    A --> F["Keyed hash or MAC"]
    F --> G["Same digest for the same key"]
    F --> H["Different digest for a different key"]
```

A plain hash has no extra input. A salted construction adds random bytes to the input before hashing. A keyed construction, such as HMAC, adds a secret parameter. Both salted and keyed constructions are still deterministic once the salt or key is fixed; they merely have an additional input that changes the result.

## Contrast with salted hashing

Password storage is the main place where determinism is deliberately avoided. If a system stored $\text{SHA256}(\text{password})$ directly, then two users with the same password would have the same stored value, and an attacker could build one lookup table that breaks every account at once.

The fix is to generate a random salt (a short random string) for each user and store $\text{Salt} \parallel \text{Hash}(\text{salt} \parallel \text{password})$. Each account now has a different stored value even if the passwords match. The attacker must guess the password separately for each salt.

This does not make the hash function itself nondeterministic. Given the same salt and the same password, the result is identical. The randomness is supplied externally and stored alongside the result. See [[Salt]] and [[Password-Hashing]] for the full treatment.

> [!note]+ Determinism and dictionary attacks
>
> A deterministic hash of a low-entropy input is vulnerable to precomputation. An attacker can hash a dictionary of common passwords once and compare the results against a stolen table. Salting defeats the reuse of that table, while a slow password-hashing function makes each guess expensive.

## Contrast with keyed hashing

A message authentication code takes a secret key in addition to the message. HMAC-SHA256 is defined as:

\[
\text{HMAC}(K, m) = H\big((K \oplus \text{opad}) \parallel H((K \oplus \text{ipad}) \parallel m)\big)
\]

where $K$ is the key and ipad and opad are fixed padding constants. For a fixed key the MAC is deterministic, which is what allows verification. Across different keys the output changes completely. This keyed determinism is different from the unkeyed determinism of a plain hash.

Keying is not a substitute for salting in password storage. A keyed hash with a single global secret still gives equal outputs for equal passwords, though the secret raises the cost of offline attacks if it is kept separate from the database. The standard choice remains a per-user salt with a memory-hard function.

## Contrast with randomized hashing in signatures

Some signature schemes randomize the message before hashing, for example by prefixing a random value. This prevents certain chosen-message attacks and is part of the design of EdDSA and RSA-PSS. Again, the underlying hash remains deterministic; the randomness is an input chosen by the signing algorithm.

There have also been proposals for randomized hashing as a defense against collision attacks on weak hashes. These constructs try to make an attacker's prepared collision useless by choosing a random salt at signing time. They are a mitigation, not a substitute for a strong hash, and they are generally not used in modern designs that can simply choose SHA-2 or SHA-3.

## Security consequences of determinism

Determinism is neutral from a security viewpoint; it is neither good nor bad by itself. Its consequences depend on the setting.

The positive side is reproducibility and verifiability. A third party can independently recompute a hash and get the same answer. This is essential for audits, signatures, and consensus systems.

The negative side is precomputation. Because the function is fixed and public, an attacker can compute hashes for likely inputs in advance. Rainbow tables (precomputed tables of hash chains) exploit this against unsalted password hashes and short keyspaces.

Determinism also means that equal inputs are visibly equal. A system that hashes sensitive values and exposes the digests leaks equality information: two users with the same input will have the same digest. In some applications this is a privacy leak. Adding a salt to each record hides equality.

Length extension is another consequence of determinism combined with Merkle-Damgård structure. Knowing $H(m)$ reveals the internal state after processing $m$, which lets an attacker extend the message without knowing $m$. This is covered in [[Padding-in-Hash-Functions]].

## Python examples

The first example confirms determinism directly with SHA-256.

```python
import hashlib

msg = b"password"

h1 = hashlib.sha256(msg).hexdigest()
h2 = hashlib.sha256(msg).hexdigest()

print("first: ", h1)
print("second:", h2)
print("equal: ", h1 == h2)
```

Verified output on Python 3.11:

```text
first:  5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8
second: 5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8
equal:  True
```

The second example shows how the same bytes give different results under different additional inputs. The salt is a fixed byte string here so that the output is reproducible for teaching; a real application should generate it with `secrets.token_bytes(16)`.

```python
import hashlib
import hmac

msg = b"password"
salt = bytes.fromhex("00112233445566778899aabbccddeeff")

print("plain:  ", hashlib.sha256(msg).hexdigest())
print("salted: ", hashlib.sha256(salt + msg).hexdigest())
print("keyed:  ", hmac.new(b"secret", msg, hashlib.sha256).hexdigest())
```

Verified output:

```text
plain:   5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8
salted:  9db024047938d4cad75a5684778b36d7f38b7f792ad69fd1a8aebe48bdc011eb
keyed:   8c9a239e21f7bb939f8b570ae81daa50028d6a3d3250111e2d4cd269c2ab54bb
```

Objective: see that determinism applies to a fixed function of a fixed input, and that changing the salt or key changes the digest. Dependencies: Python 3.11, standard library. `bytes.fromhex` converts a hexadecimal string into bytes. `hmac.new` builds a keyed MAC using SHA-256. Common errors include using a predictable salt, hardcoding a key, and confusing the salted value with a secure password hash. A single SHA-256 call with a salt is still far too fast for password storage; use Argon2id.

## Determinism and incremental hashing

Hash objects in Python support `update()` calls that can be split across chunks. The result is still deterministic, because feeding `b"abc"` in one call or as `b"a"`, `b"b"`, `b"c"` gives the same digest. This follows from the construction: each block's chaining value depends only on the previous state and the block contents, not on how the input was divided.

```python
import hashlib

one_shot = hashlib.sha256(b"abc").hexdigest()

h = hashlib.sha256()
h.update(b"a")
h.update(b"b")
h.update(b"c")
chunked = h.hexdigest()

print("one_shot:", one_shot)
print("chunked: ", chunked)
print("equal:   ", one_shot == chunked)
```

Verified output: `one_shot` and `chunked` are both `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad`, and `equal` is `True`.

## Determinism across implementations

A correct implementation must match the published vectors, regardless of programming language, hardware architecture, or endianness. This is a strong form of determinism: the standard defines the byte order of message words and the exact constants, so a SHA-256 digest computed in Python equals one computed in C, JavaScript, or a hardware accelerator.

Users occasionally encounter different results because of encoding rather than hashing. Hashing the string "café" as UTF-8 bytes gives a different digest from hashing it as Latin-1 bytes. The hash function is deterministic over bytes; mapping characters to bytes is a separate step. Always encode text explicitly, preferably as UTF-8.

## Common mistakes

Assuming that a hash hides equality is wrong. Equal inputs yield equal digests by definition.

Using a deterministic hash directly for passwords ignores precomputation. Salt and use a slow function.

Building a secret-prefix MAC as $H(secret \parallel message)$ with SHA-2 is unsafe because of length extension, even though it is deterministic. Use HMAC.

Assuming BLAKE3's keyed mode is nondeterministic is wrong. It is deterministic for a fixed key; the key is simply an additional input.

Comparing digests with a plain string equality in a security-sensitive context can leak timing information. Use `hmac.compare_digest`. See [[Timing-Safe-Comparison]].

## Summary

Deterministic hashing means the same input bytes always produce the same digest. This enables content addressing, integrity checks, caching, signatures, and reproducible test vectors. The downside is that equal inputs are visible and precomputation is possible, which is why password storage adds per-user randomness and why authentication uses keys. Salt and key are extra inputs; once fixed, the hash remains deterministic.

## Equality leakage and privacy

The most overlooked consequence of determinism is that it reveals equality. If a system stores hashes of sensitive values and an attacker can see those hashes, equal inputs produce equal outputs. No inversion is needed to learn that two records share a value.

A common example is a database that stores hashed email addresses to "anonymise" them. Because email addresses are drawn from a small and predictable space, an attacker can hash a list of candidate addresses and compare. The hash does not hide the value at all. Salting each record with a unique random value prevents equality leakage and precomputation, though it also prevents cross-record matching, which may be the intended behavior.

The same issue appears in analytics. Hashing a user identifier with a global key makes it possible to correlate that user across systems, which is sometimes desired for analytics and sometimes a privacy violation. Using a different key or salt per context creates unlinkable pseudonyms.

There is also a positive side. Determinism allows a system to check whether two parties hold the same secret without revealing it: both hash the secret and compare digests. This works only when the secret has high entropy, because a low-entropy secret can be recovered by dictionary search against the digest.

The general rule is to decide explicitly whether equality should be visible. If it should, use a deterministic hash. If it should not, add randomness that is kept secret or stored separately.

## Determinism in distributed systems

Distributed systems rely heavily on deterministic hashing because different machines must independently compute the same result.

In a consistent hashing ring, nodes and keys are mapped to positions by a hash function. Every participant must agree on those positions, so the function must be fully specified, including byte order and encoding. Changing the hash implementation changes the mapping and can cause a large-scale reshuffling of data.

In distributed storage, a block is addressed by its digest. A node that receives a block can verify it without trusting the sender. This works only if every implementation computes the same digest from the same bytes.

In consensus protocols, hashes of messages and states are committed to a log. Different nodes must compute identical values or they will disagree about the state. This is one reason protocols pin the exact hash algorithm and serialization format in their specifications.

Serialization is an easy source of disagreement. The same logical object can be encoded in many ways: field order, integer endianness, whitespace, and optional fields all matter. A hash is computed over bytes, so two implementations that serialize differently will produce different digests even though their data means the same thing. Standards therefore define a canonical encoding whenever a hash is part of the protocol.

## A concrete content-addressing walkthrough

Git provides a compact example of deterministic hashing in practice. A blob object is formed by taking the file bytes, prepending a header that contains the word "blob", a space, the byte length, and a NUL byte, and hashing the result with SHA-1 or SHA-256. The digest becomes the object name.

Because the length is part of the header, a file containing the bytes of a shorter file plus extra header text cannot collide trivially with the shorter file. The header acts as domain separation and length information in one.

You can reproduce the idea in Python without using Git:

```python
import hashlib

data = b"hello\n"
header = b"blob " + str(len(data)).encode("ascii") + b"\x00"
object_bytes = header + data
print(hashlib.sha1(object_bytes).hexdigest())
```

Verified output on Python 3.11: `ce013625030ba8dba906f756967f9e9ca394464a`. This is the Git blob hash for the string "hello" followed by a newline under the original SHA-1 object format.

Objective: see how a deterministic hash plus a canonical header produces a stable content address. Dependencies: Python 3.11, standard library. The calculation is deterministic, so two machines produce the same name. The example demonstrates the idea only; do not implement Git object handling for production use.

## References

- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [RFC 2104: HMAC - Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — H. Krawczyk, M. Bellare, and R. Canetti, IETF, February 1997. Accessed 2026-11-24.
- [RFC 7693: The BLAKE2 Cryptographic Hash and Message Authentication Code (MAC)](https://www.rfc-editor.org/rfc/rfc7693) — M. Saarinen and J.-P. Aumasson, IETF, November 2015. Accessed 2026-11-24.
- [Python hashlib documentation](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation, current. Accessed 2026-11-24.
- [Python secrets documentation](https://docs.python.org/3/library/secrets.html) — Python Software Foundation, current. Accessed 2026-11-24.
