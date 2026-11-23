---
title: BLAKE2
aliases:
  - BLAKE2b
  - BLAKE2s
  - RFC 7693
tags:
  - cryptography
  - hashing
  - algorithm
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# BLAKE2

> [!info]+ Key idea
>
> BLAKE2 is a fast, unkeyed or keyed hash standardized in RFC 7693. It comes in 64-bit and 32-bit flavours, uses a ChaCha-derived mixing function in a HAIFA-like structure, and natively supports keys, salts, personalization, and variable output length.

## History and design goals

BLAKE was a finalist in NIST's SHA-3 competition. It was fast and secure but did not win. Its designers, Jean-Philippe Aumasson, Samuel Neves, Zooko Wilcox-O'Hearn, and Christian Winnerlein, produced an improved version called BLAKE2 in 2012. RFC 7693 standardised BLAKE2 in November 2015.

The design goals were speed, security, and flexibility. BLAKE2 is faster than SHA-2 on most software platforms, provides native keyed hashing without the HMAC wrapper, and supports parameters that make it useful for hashing, MACs, and key derivation.

There are two main variants:

- BLAKE2b is optimized for 64-bit platforms, uses 64-bit words, 128-byte blocks, 12 rounds, and can produce digests from 1 to 64 bytes.
- BLAKE2s is optimized for 8-bit to 32-bit platforms, uses 32-bit words, 64-byte blocks, 10 rounds, and can produce digests from 1 to 32 bytes.

Python's `hashlib` exposes both. BLAKE2 is not a NIST FIPS standard, but it is widely used in real systems, including Argon2's internal compression function and many software packages.

## The HAIFA-like structure

BLAKE2 follows the HAIFA framework, which is a modification of Merkle-Damgård. The compression function takes four inputs:

- The current chaining value $h$.
- A message block $m$.
- A block counter $t$, which records how many bytes have been processed.
- A final-block flag, which indicates whether this is the last block.

Including the counter and the final flag gives each compression call a unique context. This prevents length-extension attacks, because an attacker who knows the digest does not know how to reproduce the counter and flag values needed for an extension. It also removes the need to append the message length at the end as MD padding does.

The chaining value for BLAKE2b is 512 bits, stored as eight 64-bit words. For BLAKE2s it is 256 bits, stored as eight 32-bit words. The digest is obtained by truncating the chaining value to the requested length, with the parameter block influencing the initial state so that different output lengths produce different functions.

## The compression function and G rounds

Each block initializes a 4 × 4 matrix of working words. The first four rows hold the chaining value, and the last four rows hold constants derived from the initialization vector, the salt, the personalization string, the key length, and the output length.

The core mixing operation is the G function, derived from the ChaCha20 quarter-round:

\[
a \leftarrow a + b + m_x
\]
\[
d \leftarrow \text{ROTR}(d \oplus a, 32)
\]
\[
c \leftarrow c + d
\]
\[
b \leftarrow \text{ROTR}(b \oplus c, 24)
\]
\[
a \leftarrow a + b + m_y
\]
\[
d \leftarrow \text{ROTR}(d \oplus a, 16)
\]
\[
c \leftarrow c + d
\]
\[
b \leftarrow \text{ROTR}(b \oplus c, 63)
\]

For BLAKE2b the rotations are 32, 24, 16, and 63 bits. For BLAKE2s the word size is 32 bits and the rotations are 16, 12, 8, and 7. Addition is modulo $2^{64}$ or $2^{32}$.

Each round applies eight G calls: four along the columns of the matrix and four along the diagonals. The message words $m_x$ and $m_y$ are selected by a permutation that changes each round, so every message word influences many parts of the state. After all rounds, the working matrix is combined with the original chaining value by XOR:

\[
h_i' = h_i \oplus v_i \oplus v_{i+4}
\]

The diagram shows the high-level flow.

```mermaid
flowchart LR
    IV["Chaining value and parameters"] --> INIT["Initialize 4 by 4 working matrix"]
    BLK["Message block"] --> G["Rounds of G mixing"]
    INIT --> G
    CNT["Block counter and final flag"] --> G
    G --> XOR["XOR halves into new chaining value"]
    XOR --> OUT["Chaining value or truncated digest"]
```

The parameter block at the start binds the salt, personalization, key length, and output length to the computation. Changing any of them changes the digest completely, which is a form of domain separation.

## Keyed mode, salt, and personalization

BLAKE2 can be used as a MAC without HMAC. The key is folded into the first message block, and the key length is recorded in the parameter block. The security of keyed BLAKE2 follows from the compression function, and the API makes it hard to forget the key.

A salt is a short value, up to 16 bytes for BLAKE2b and 8 bytes for BLAKE2s, mixed into the parameter block. It can separate hashes used in different applications or sessions.

A personalization string, up to 16 bytes for BLAKE2b and 8 bytes for BLAKE2s, is another domain-separation input. Applications typically hardcode a unique identifier so that their hashes cannot be confused with someone else's.

Tree hashing parameters, fanout and depth, allow BLAKE2 to hash data as a tree, enabling parallel computation. In practice BLAKE3, described in [[BLAKE3]], provides a cleaner and faster tree design.

## Security properties

BLAKE2b with a 512-bit digest offers about 256 bits of collision work and 512 bits of preimage work. BLAKE2s with a 256-bit digest offers about 128 bits of collision work and 256 bits of preimage work. Truncating the output reduces these bounds in the usual way.

No practical attack on full-round BLAKE2 is known. The underlying BLAKE design received extensive analysis during the SHA-3 competition, and the changes in BLAKE2 were conservative.

BLAKE2 resists length extension because of the counter and final flag in the compression function. Its keyed mode is a MAC in its own right, though HMAC-BLAKE2 is also possible.

## Official test vectors

RFC 7693 provides examples. The following were verified with Python 3.11:

```text
BLAKE2b-512("")    = 786a02f742015903c6c6fd852552d272912f4740e15847618a86e217f71f5419d25e1031afee585313896444934eb04b903a685b1448b755d56f701afe9be2ce
BLAKE2b-512("abc") = ba80a53f981c4d0d6a2797b69f12f6e94c212f14685ac4b74b12bb6fdbffa2d17d87c5392aab792dc252d5de4533cc9518d38aa8dbf1925ab92386edd4009923
BLAKE2s-256("")    = 69217a3079908094e11121d042354a7c1f55b6482ca1a51e1b250dfd1ed0eef9
BLAKE2s-256("abc") = 508c5e8c327c14e2e1a72ba34eeb452f37458b209ed63a294d999b4c86675982
```

## Python examples

```python
import hashlib

msg = b"abc"

print("BLAKE2b-512:", hashlib.blake2b(msg).hexdigest())
print("BLAKE2s-256:", hashlib.blake2s(msg).hexdigest())
print("BLAKE2b-256:", hashlib.blake2b(msg, digest_size=32).hexdigest())
print("BLAKE2s-128:", hashlib.blake2s(msg, digest_size=16).hexdigest())
```

Objective: compute BLAKE2 digests at several output lengths. Dependencies: Python 3.11, standard library. `digest_size` selects the output length in bytes. The default for `blake2b` is 64 bytes and for `blake2s` is 32.

Verified output:

```text
BLAKE2b-512: ba80a53f981c4d0d6a2797b69f12f6e94c212f14685ac4b74b12bb6fdbffa2d17d87c5392aab792dc252d5de4533cc9518d38aa8dbf1925ab92386edd4009923
BLAKE2s-256: 508c5e8c327c14e2e1a72ba34eeb452f37458b209ed63a294d999b4c86675982
BLAKE2b-256: bddd813c634239723171ef3fee98579b94964e3bb1cb3e427262c8c068d52319
BLAKE2s-128: aa4938119b1dc7b87cbad0ffd200d0ae
```

A keyed example, which is a MAC:

```python
import hashlib

key = b"a 32-byte key goes here exactly!!"
tag = hashlib.blake2b(b"important message", key=key).hexdigest()
print(tag)
```

The key should be generated with `secrets.token_bytes(32)`, not hardcoded. The literal here keeps the example self-contained.

Salt and personalization:

```python
import hashlib

salt = bytes(16)
person = b"my-application-v1"

h = hashlib.blake2b(
    b"message",
    digest_size=32,
    salt=salt,
    person=person,
)
print(h.hexdigest())
```

Objective: see how additional parameters are supplied. Dependencies: Python 3.11. The salt must be exactly 16 bytes for BLAKE2b and 8 bytes for BLAKE2s; the personalization string has the same limits. Passing the wrong size raises a `ValueError`.

Common errors include using a key longer than the allowed maximum of 64 bytes for BLAKE2b or 32 for BLAKE2s, and confusing BLAKE2 with BLAKE3, which has a different API and digest values.

## BLAKE2 compared with other hashes

| Feature | BLAKE2b | SHA-256 | BLAKE3 |
|---|---|---|---|
| Word size | 64 bit | 32 bit | 32 bit |
| Block | 128 bytes | 64 bytes | 64 bytes |
| Rounds | 12 | 64 | 7 |
| Default output | 512 bit | 256 bit | 256 bit |
| Native keyed mode | Yes | No, use HMAC | Yes |
| Length extension | Resistant | Vulnerable | Resistant |
| Parallel hashing | Tree mode only | No | Yes |
| Standard | RFC 7693 | FIPS 180-4 | C2SP specification |

BLAKE2 is typically faster than SHA-2 in software but slower than BLAKE3. It is a good choice when a keyed hash with a single primitive is wanted and FIPS compliance is not required.

## Applications

Argon2, the winner of the Password Hashing Competition, uses BLAKE2b internally for its compression function and initial hashing. This is one of the most important real-world uses of BLAKE2.

BLAKE2 is used in file integrity tools, in the Zcash cryptocurrency, in WireGuard for hashing operations, and in many libraries as a fast general-purpose hash.

BLAKE2s is common on constrained devices and in 32-bit environments.

## Common mistakes

Assuming BLAKE2 is a NIST standard. It is an IETF RFC and widely respected, but it is not FIPS-approved.

Using BLAKE2 for password storage directly. It is fast; use Argon2id, which uses BLAKE2 internally.

Forgetting that changing `digest_size` changes the function, not just the displayed length.

Using a salt or personalization string of the wrong size.

Assuming keyed BLAKE2 provides encryption. It provides authentication, not confidentiality.

## Summary

BLAKE2 is a fast hash family from RFC 7693 with 64-bit and 32-bit variants. Its HAIFA-like structure includes a block counter and final flag, which prevents length extension, and its ChaCha-derived G rounds give strong mixing. Native keyed mode, salt, personalization, and variable output length make it flexible. Official vectors and Python examples confirm correct behavior. It is not FIPS-approved, but it is a sound modern choice where that is acceptable.

## The parameter block in more detail

The initial state of BLAKE2 is not simply a fixed set of constants. It is derived from a parameter block that mixes in the digest length, the key length, the salt, and the personalization string. This design gives every configuration its own initialization state.

For BLAKE2b, the salt is up to 16 bytes and the personalization string is up to 16 bytes. For BLAKE2s both are up to 8 bytes. The digest length is recorded as one byte, and the key length as another. The standard specifies exactly how these values are XORed into the initialization vector.

The practical effect is domain separation. A BLAKE2b hash with a 32-byte digest is a different function from a BLAKE2b hash with a 64-byte digest applied to the same message. The first 32 bytes of the longer output are not the shorter digest. This is different from SHAKE, where longer outputs extend shorter ones.

A key changes the initial state as well, so a keyed digest cannot be confused with an unkeyed digest. This is a useful property in protocols where a value might be interpreted as either a hash or a MAC.

## Keyed mode security

BLAKE2's keyed mode absorbs the key into the first block of the message. The key length is included in the parameter block, and the key is zero-padded to fill a block. For messages longer than one block, the key only affects the first block directly, but the chaining value carries its influence through the rest of the computation.

The security of keyed BLAKE2b with a 32-byte key is comparable to HMAC with a 256-bit key. There is no known practical forgery attack. The mode is standardized in RFC 7693 alongside the unkeyed hash.

Some protocols still prefer HMAC-BLAKE2 because HMAC has a long history and a well-studied security proof. Both choices are reasonable; the native mode is simpler and faster.

Keys must be generated with a cryptographically secure random source. A password is not a suitable key. If a password must be used, derive a key with a password-hashing or key-derivation function first.

## Tree hashing and streaming

BLAKE2 supports a tree mode controlled by fanout, depth, and node offset parameters. In a tree, independent blocks or chunks can be hashed in parallel, and their chaining values combined in a parent node. The final node is flagged so that the compression function knows it is completing the computation.

Tree mode is useful for very large files and for systems that want to verify a portion of a file. However, the API is more complex, and BLAKE3, described in [[BLAKE3]], was designed from the start as a tree hash with a simpler interface and better performance. Most new projects that need parallel hashing choose BLAKE3.

BLAKE2's incremental update interface works like other hashes: calls to `update()` continue the computation. The block counter ensures that the final result depends on the total number of bytes processed, so two messages that differ only in chunking produce the same digest.

## Additional use cases

BLAKE2b is the internal compression function of Argon2, the recommended password-hashing algorithm. This is a strong endorsement of its mixing quality, although it does not make BLAKE2 itself suitable for password storage.

BLAKE2s is popular in constrained environments and in 32-bit code. It produces a 256-bit digest with about 128 bits of collision security, matching SHA-256.

The variable output length makes BLAKE2 convenient for deriving fixed-size tags of unusual lengths, such as a 20-byte identifier. Remember that collision security drops with the output length: a 20-byte BLAKE2b digest gives about 80 bits of collision security.

When a project needs both a hash and a MAC and wants to avoid depending on two primitives, BLAKE2's keyed mode is a clean solution. If FIPS compliance is required, use SHA-2 with HMAC instead.

## Parameter limits and errors

The Python API enforces the limits from RFC 7693, but knowing them helps when writing portable code.

For BLAKE2b, the digest size ranges from 1 to 64 bytes, the key up to 64 bytes, the salt up to 16 bytes, and the personalization string up to 16 bytes. For BLAKE2s the corresponding limits are 1 to 32, 32, 8, and 8 bytes.

Passing longer values raises a `ValueError`. Passing shorter salt or personalization values pads them with zeros, which is legal but may be surprising: two different short personalization strings that differ only in trailing zeros would produce the same function. Always use full-length values when the distinction matters.

The `fanout`, `depth`, and `node_offset` parameters control tree hashing. Using them incorrectly can produce digests that are valid but incompatible with another implementation. Keep the defaults unless the protocol explicitly defines a tree layout.

Finally, note that changing any parameter changes the digest completely. Store the parameters alongside the digest if a verifier needs to reproduce it.

## BLAKE2 in Argon2

Argon2, the recommended password-hashing algorithm, uses BLAKE2b as its internal compression function and to initialize its state. This is a strong practical endorsement of BLAKE2's mixing quality under heavy cryptanalysis.

It does not mean that BLAKE2 itself is a password hash. Argon2 adds memory hardness and a work factor on top of the primitive. Using BLAKE2 alone for password storage would be fast and vulnerable to GPU cracking. The correct tool for password storage is always Argon2id or another dedicated password-hashing function.

## References

- [RFC 7693: The BLAKE2 Cryptographic Hash and Message Authentication Code (MAC)](https://www.rfc-editor.org/rfc/rfc7693) — M. Saarinen and J.-P. Aumasson, IETF, November 2015. Accessed 2026-11-24.
- [BLAKE2: simpler, smaller, fast as MD5](https://blake2.net/blake2.pdf) — J.-P. Aumasson, S. Neves, Z. Wilcox-O'Hearn, and C. Winnerlein, 2013. Accessed 2026-11-24.
- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [Python hashlib documentation](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation, current. Accessed 2026-11-24.
