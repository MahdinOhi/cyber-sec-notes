---
title: Padding in Hash Functions
aliases:
  - Hash Padding
  - Merkle-Damgard Padding
tags:
  - cryptography
  - hashing
  - construction
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Padding in Hash Functions

> [!info]+ Key idea
>
> Padding makes a message fit the block structure of a hash and removes ambiguity about where the message ends. In Merkle-Damgård hashes it also carries the original length, and that design choice is directly responsible for length-extension attacks.

## Why padding is needed

Block-based hash functions process data in fixed-size chunks. SHA-256 works on 512-bit blocks, SHA-512 on 1024-bit blocks, and MD5 on 512-bit blocks. Real messages rarely have exactly those lengths, so something must fill the final block.

Simply adding zeros is not enough. If the message `abc` and the message `abc\x00` both padded with zeros to the same length, they would produce the same padded input and therefore the same digest, even though the messages differ. The padding must be unambiguous.

A good padding scheme satisfies three requirements:

- It extends the message to a multiple of the block size.
- It is injective, meaning different messages never produce the same padded result.
- It includes enough information to prevent structural attacks that exploit the final block.

Different construction families solve this in different ways.

## Merkle-Damgård padding

MD5, SHA-1, and the SHA-2 family use a scheme often called MD padding. In byte-oriented terms for SHA-256:

1. Append the byte `0x80`, which in binary is `10000000`. The leading 1 bit marks the end of the message.
2. Append zero bytes until the current length is 56 bytes modulo 64. This leaves exactly eight bytes for the length field in the last block.
3. Append the original message length as a 64-bit big-endian integer.

For SHA-512 the block is 128 bytes, the length field is 128 bits, and the zero filling continues until the current length is 112 bytes modulo 128.

Let $L$ be the original message length in bytes and $B$ the block size in bytes. The number of padding bytes for SHA-256 is:

\[
\text{pad} = (56 - ((L + 1) \bmod 64)) \bmod 64 + 1 + 8
\]

The first term computes how many zeros are needed, the second accounts for the `0x80` marker, and the third accounts for the length field.

The diagram shows the layout of the final block.

```mermaid
flowchart LR
    MSG["Message bytes"] --> ONE["0x80 marker"]
    ONE --> ZEROS["Zero bytes as needed"]
    ZEROS --> LEN["64-bit original length"]
    LEN --> BLK["Complete final block"]
```

Original length matters because two messages of different lengths cannot have identical final blocks. This is part of the collision-resistance proof of the Merkle-Damgård construction; see [[Merkle-Damgard-Construction]].

### Boundary cases

If the message length is 55 bytes, appending `0x80` brings it to 56 bytes, so no zeros are needed, and the length field follows immediately. If the message length is 56 bytes, appending `0x80` brings it to 57 bytes, and a full extra block of padding is required. This boundary behavior often surprises implementers and is a good test case.

## Sponge padding

Sponge functions use a different rule called pad10*1. Append a 1 bit, then zero or more 0 bits, then a final 1 bit, so that the padded length is a multiple of the rate $r$. The final 1 bit makes the padding injective even when the message ends in ones or zeros.

After the message padding, a domain-separation suffix is applied. In FIPS 202, SHA-3 hash functions use a suffix whose bit pattern ends in `0110` and SHAKE functions use one ending in `1111`. These values distinguish a fixed-output hash from an extendable-output function applied to the same input.

The sponge rule does not encode the message length explicitly. Security does not depend on a length field because the capacity and the permutation provide the needed separation.

## Other padding styles

BLAKE2 does not use MD padding. It processes the message in blocks and marks the final block with a flag bit that distinguishes the last block from intermediate blocks. The final block is padded with zeros, and a counter records how many bytes are part of the message. This avoids the length field at the end and contributes to BLAKE2's resistance to length extension.

BLAKE3 uses a Merkle tree over chunks. Each chunk is processed with its own block boundaries, and the tree construction handles the end of the input explicitly. There is no single global padding field in the Merkle-Damgård sense.

HMAC uses two fixed pads, ipad and opad, but these are not message padding. They are constants XORed with the key before hashing. See [[HMAC]].

## Padding and length extension

The MD padding rule is what makes length extension possible. An attacker who knows $H(m)$ and the length of $m$ can reconstruct the exact padding that was appended after $m$. Starting from the digest as the chaining value, the attacker processes that padding followed by a chosen suffix and obtains the digest of the extended message.

The attack works because the digest is the full final chaining value, and the padding is public and predictable. Neither fact is a flaw in the compression function; both come from the construction and padding design.

Consequences in practice:

A MAC built as $H(secret \parallel message)$ is unsafe with SHA-2, because the attacker knows the message length even if they do not know the secret. Use HMAC.

A protocol that signs $H(prefix \parallel data)$ must define the length and boundaries of every field, so an attacker cannot move data from one field into another by exploiting padding.

Truncating a SHA-2 digest does not fix the problem, because the remaining bytes are still part of the chaining state.

SHA-3, BLAKE2, and BLAKE3 avoid length extension by design, though HMAC remains the standard way to build a MAC from a hash.

## Padding in Python

The following function reproduces SHA-256's padding bytes and prints compact information about several message lengths. It is an educational helper, not a hash implementation.

```python
def sha256_padding(length: int) -> bytes:
    p = b"\x80"
    while (length + len(p)) % 64 != 56:
        p += b"\x00"
    return p + length.to_bytes(8, "big")

for L in (0, 3, 55, 56, 64):
    pad = sha256_padding(L)
    print("length", L, "padding bytes", len(pad),
          "first 4", pad[:4].hex(), "last 12", pad[-12:].hex())
```

Objective: see how the marker, zeros, and length field change at block boundaries. Dependencies: Python 3.11, no external packages. The loop uses the condition that the current total length must be 56 bytes modulo 64 before writing the eight-byte length.

Verified output on Python 3.11:

```text
length 0 padding bytes 64 first 4 80000000 last 12 000000000000000000000000
length 3 padding bytes 61 first 4 80000000 last 12 000000000000000000000003
length 55 padding bytes 9 first 4 80000000 last 12 800000000000000037
length 56 padding bytes 72 first 4 80000000 last 12 000000000000000000000038
length 64 padding bytes 64 first 4 80000000 last 12 000000000000000000000040
```

For a three-byte message such as `abc`, the padded input is 64 bytes: three message bytes, the marker `80`, 60 zero bytes, and the length `0000000000000018`. For a 55-byte message the length field immediately follows the marker. For 56 bytes an entire extra block is needed.

You can confirm that Python's SHA-256 implementation behaves consistently by hashing the manually padded bytes through a custom Merkle-Damgård loop, but the library already handles all of this internally.

## Padding versus padding oracles

Padding in hash functions should not be confused with padding in block cipher modes such as PKCS#7. A padding oracle attack against CBC mode exploits a server that reveals whether decrypted padding is valid. That is a different problem: it concerns decryption of ciphertext, not hashing. The related note [[Padding-Oracle-Vulnerabilities]] lives in Module 2 because it is a block-cipher mode issue.

The word "padding" is shared, but the purposes differ. Hash padding is public and deterministic. Cipher padding must be checked during decryption, and errors in that check leak information.

## Common mistakes

Using all-zero padding without a length field creates ambiguity.

Forgetting the 128-bit length field in SHA-512 produces incorrect digests.

Hardcoding a padding length without handling the 55 or 56 byte boundary.

Assuming the length field is appended before the zero bytes. The order is marker, zeros, length.

Assuming SHA-3 uses the same rule as SHA-2. Sponge padding is different and includes domain separation.

Confusing padding schemes across algorithms when writing a from-scratch implementation. Each standard defines its own exact bytes.

## Summary

Hash padding fills the final block, marks the true end of the message, and, in Merkle-Damgård designs, records the original length. SHA-256 uses a marker byte, zeros, and a 64-bit length; SHA-3 uses pad10*1 plus domain separation; BLAKE2 and BLAKE3 use final-block flags and counters. The predictable MD padding is what enables length-extension attacks, so keyed hashing should use HMAC or a hash that is extension resistant by design.

## Worked padding rules across algorithms

Seeing the exact bytes for several algorithms removes much of the mystery.

For MD5 and a message of three bytes `abc`, padding appends `0x80`, then 60 zero bytes, then the 64-bit little-endian length `0300000000000000`. The padded length is 64 bytes. Notice the little-endian order: MD5 was specified at a time when its designer worked with little-endian machines, and the standard preserves that choice.

For SHA-1 and SHA-256 with the same message, the structure is identical except that the length is big-endian: `0000000000000018`. A from-scratch implementation that gets the endianness wrong will produce completely different digests while still looking plausible.

For SHA-512, a three-byte message is padded to 128 bytes. The marker is followed by zeros until byte 112 of the block, and the original length is written as a 128-bit big-endian integer in the last 16 bytes. The same three-byte message therefore produces a much longer padded input under SHA-512 than under SHA-256, even though the digest is larger too.

For SHA3-256 the rate is 136 bytes. The pad10*1 rule appends a byte whose bits are `1000 0110` in the last position when the message occupies exactly the right length: a 1 bit, zeros, and a final 1 bit, combined with the domain separator. The exact byte depends on how many message bytes remain in the final rate block. This is why SHA-3 implementations compute padding with bit-level care rather than fixed byte strings.

BLAKE2b uses no trailing length field. The final block is padded with zeros, and a flag bit in the block's internal state marks it as final. A block counter, carried from the start of the message, tells the compression function how many bytes have been processed. The counter and flag are inputs to the compression function, so they affect the digest directly.

## Padding and the security proof

Padding is not merely bookkeeping. It is part of what makes the security argument work.

In the Merkle-Damgård proof, the final block must encode the original message length. Without it, two messages of different lengths could have identical padded inputs, and the reduction from hash collisions to compression-function collisions would fail. Consider two messages `a` and `a` followed by a zero byte. If padding were only a `0x80` marker plus zeros, both could pad to the same block, producing the same digest despite differing inputs. The length field distinguishes them.

The marker bit provides a different guarantee. It makes padding injective: no two different messages produce the same padded byte string. If padding were all zeros, a message ending in zeros would be ambiguous with a shorter message followed by padding.

Sponge padding does not need a length field because the security argument is different. The capacity and the permutation prevent the relevant structural attacks. The final 1 bit of pad10*1 still provides injectivity, and the domain separator prevents cross-protocol confusion.

BLAKE2's counter and final flag serve the same role as the length field in a different form. Because every compression call receives a unique counter, an attacker cannot take a digest from a short message and continue as if more blocks had been processed.

## Implementation checklist

A short checklist prevents most padding bugs.

Compute the padded length before allocating buffers, and verify it is a multiple of the block size.

Test the exact boundary message lengths. For SHA-256 these are 55, 56, 63, 64, and 119 bytes. For SHA-512 the corresponding values are 111, 112, 127, and 128.

Use unsigned arithmetic for the length field. A negative or overflowing length is a serious bug.

Write big-endian or little-endian explicitly, according to the algorithm. Do not rely on the host architecture.

If implementing sponge padding, work in bits and then convert to bytes, or use a well-tested helper.

Verify against the official vectors, including empty input and multi-block input. Passing only the `abc` vector is not enough.

Check incremental hashing: feeding the message in two chunks must produce the same result as hashing it in one call. A padding implementation that finalizes early will fail this test.

Finally, keep padding code separate from the compression function. This makes it easier to test and easier to audit.

## Padding in official test vectors

Official test vectors implicitly test padding. The vector for an empty message exercises a full block of padding. The vector for a short message such as `abc` tests the common case. Vectors whose input crosses the 55-byte boundary test the extra-block case.

A from-scratch implementation that fails the empty-message vector almost certainly has a padding bug. One that passes short vectors but fails long ones often has a counter or length-field error. One that passes everything except messages that are exactly one block long usually mishandles the boundary rule.

When debugging, it is useful to print the padded message as hexadecimal and compare it with an independent calculation of the padding bytes. Do not print the digest alone; it hides where the error occurred.

Padding is also part of incremental hashing. A library cannot finalize until it knows the total message length, because the length field must be correct. If an implementation writes an assumed length before the final chunk arrives, chunked hashing will fail even though one-shot hashing works.

## Why padding cannot be skipped

It is tempting to think that padding is an implementation detail that could be omitted when messages happen to fill a block exactly. Doing so would break the hash.

If a message is exactly one block long and no padding is added, the receiver cannot distinguish it from a longer message whose next blocks happen to look like padding. The marker bit and length field provide that distinction. Standards therefore require padding even for perfectly aligned messages, which is why a 64-byte SHA-256 input produces two blocks, not one.

This rule is also why a hash of an empty message is a meaningful value. Empty input still receives a full block of padding, and the resulting digest is a well-defined constant.

## References

- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [FIPS 202: SHA-3 Standard - Permutation-Based Hash and Extendable-Output Functions](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.202.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [RFC 1321: The MD5 Message-Digest Algorithm](https://www.rfc-editor.org/rfc/rfc1321) — R. Rivest, IETF, April 1992. Accessed 2026-11-24.
- [RFC 7693: The BLAKE2 Cryptographic Hash and Message Authentication Code (MAC)](https://www.rfc-editor.org/rfc/rfc7693) — M. Saarinen and J.-P. Aumasson, IETF, November 2015. Accessed 2026-11-24.
- [RFC 2104: HMAC - Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — H. Krawczyk, M. Bellare, and R. Canetti, IETF, February 1997. Accessed 2026-11-24.
