---
title: SHAKE128
aliases:
  - SHAKE-128
  - SHAKE128 XOF
tags:
  - cryptography
  - hashing
  - xof
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# SHAKE128

> [!info]+ Key idea
>
> SHAKE128 is a FIPS 202 extendable-output function built on the Keccak sponge. It has a 256-bit capacity, provides about 128 bits of collision security, and can produce any requested number of output bytes.

## What an extendable-output function is

A normal hash produces a fixed-length digest. An extendable-output function, or XOF, produces a stream of bytes whose length the caller chooses. SHAKE128 and SHAKE256 are the two XOFs standardized in FIPS 202.

The name SHAKE stands for Secure Hash Algorithm with K Extendable output. The number 128 denotes the security level, not the output length.

Formally, SHAKE128 takes a message $m$ and a requested output length $d$ in bytes and returns a $d$-byte string:

\[
z = \text{SHAKE128}(m, d)
\]

The function is deterministic: the same message and length always give the same output. If you request a longer output, the first bytes are identical to a shorter request:

\[
\text{SHAKE128}(m, d_2) = \text{SHAKE128}(m, d_1) \parallel \text{extra bytes}
\quad \text{for } d_2 > d_1
\]

This prefix property is important. It lets a protocol derive several values of different lengths from one hash computation, knowing they are consistent.

## Sponge parameters

SHAKE128 uses the same 1600-bit Keccak state as the SHA-3 hashes, but with different rate and capacity:

\[
b = 1600, \quad r = 1344, \quad c = 256
\]

The rate of 1344 bits, or 168 bytes, is larger than that of any fixed-output SHA-3 hash. This makes SHAKE128 fast because it absorbs many message bits per permutation. The capacity of 256 bits is smaller than SHA3-256's 512 bits, which is why its security level is lower.

The sponge mechanics are the same as described in [[Sponge-Construction]]: pad the message with pad10*1, absorb blocks of 168 bytes into the rate with a permutation after each, then squeeze output blocks of 168 bytes with a permutation between them.

A domain-separation suffix distinguishes SHAKE from SHA-3. In FIPS 202 notation the suffix for SHAKE ends in the bit pattern `1111`, while SHA-3 hashes use `0110`. This prevents a SHAKE output for some message from coinciding with a SHA-3 digest for the same message.

## Security level

The capacity $c = 256$ determines the generic security:

\[
\text{collision work} \approx 2^{c/2} = 2^{128}
\]

Preimage security is bounded by both the capacity and the requested output length. For short outputs, an attacker can search the space of $d$-bit outputs, so preimage work is about $2^{8d}$ for $d$ bytes until that exceeds the capacity bound. Requesting at least 32 bytes gives 256 bits of output, matching the capacity, so the bound becomes about $2^{128}$ for an attacker trying to hit a particular output.

This is why SHAKE128 is described as providing 128 bits of security: roughly $2^{128}$ work for both collision and preimage attacks when a sensible output length is used. For a definitive statement on the parameters and recommended output lengths for a given application, consult FIPS 202 and the relevant NIST guidance.

Requesting an extremely short output reduces security. A 4-byte SHAKE128 output has only 32 bits of preimage security and 16 bits of collision security. The function cannot create security that the output length discards.

## When to use SHAKE128

SHAKE128 is useful when:

A protocol needs output of arbitrary length, such as a pseudorandom stream for a cryptographic algorithm.

A construction needs several related values of different lengths derived from one seed.

A post-quantum scheme needs many pseudorandom values from a short seed.

A variable-length key or nonce must be derived deterministically from a master secret.

For a simple fixed-size integrity digest, a standard hash such as SHA-256 or SHA3-256 is more conventional. For password derivation, use a dedicated KDF such as HKDF or Argon2id rather than raw SHAKE.

## Official test vectors

FIPS 202 defines SHAKE examples. The following values were verified with Python 3.11:

```text
SHAKE128("", 32 bytes)   = 7f9c2ba4e88f827d616045507605853ed73b8093f6efbc88eb1a6eacfa66ef26
SHAKE128("abc", 32 bytes) = 5881092dd818bf5cf8a3ddb793fbcba74097d5c526a6d35f97b83351940f2cc8
SHAKE128("abc", 64 bytes) = 5881092dd818bf5cf8a3ddb793fbcba74097d5c526a6d35f97b83351940f2cc844c50af32acd3f2cdd066568706f509bc1bdde58295dae3f891a9a0fca578378
```

The 64-byte value begins with the 32-byte value, confirming the prefix property.

## Python examples

```python
import hashlib

msg = b"abc"

short = hashlib.shake_128(msg).hexdigest(32)
long = hashlib.shake_128(msg).hexdigest(64)
empty = hashlib.shake_128(b"").hexdigest(32)

print("SHAKE128 32 bytes:", short)
print("SHAKE128 64 bytes:", long)
print("SHAKE128 empty:   ", empty)
print("prefix matches:   ", long.startswith(short))
```

Objective: compute official vectors and verify the prefix property. Dependencies: Python 3.11, standard library. The argument to `hexdigest()` is a byte count, not a bit count. Calling `shake_128(msg)` creates a fresh hash object, so each call starts from the same message.

Verified output:

```text
SHAKE128 32 bytes: 5881092dd818bf5cf8a3ddb793fbcba74097d5c526a6d35f97b83351940f2cc8
SHAKE128 64 bytes: 5881092dd818bf5cf8a3ddb793fbcba74097d5c526a6d35f97b83351940f2cc844c50af32acd3f2cdd066568706f509bc1bdde58295dae3f891a9a0fca578378
SHAKE128 empty:    7f9c2ba4e88f827d616045507605853ed73b8093f6efbc88eb1a6eacfa66ef26
prefix matches:    True
```

To derive several named values from one seed, include a domain label in the input:

```python
import hashlib

seed = b"a 32-byte master secret goes here"

def derive(label: str, length: int) -> bytes:
    return hashlib.shake_128(label.encode("ascii") + b"\x00" + seed).digest(length)

enc_key = derive("encryption key", 32)
nonce_mask = derive("nonce mask", 12)
print(enc_key.hex())
print(nonce_mask.hex())
```

Objective: derive independent-looking values from one seed using explicit labels. Dependencies: Python 3.11, standard library. The separator byte and distinct labels prevent the concatenation from being ambiguous. This is a simple illustration; for a general key-derivation function, HKDF has a more carefully analysed structure and should be preferred when deriving keys from secrets.

A common implementation pattern for very long output is to use the digest method repeatedly with increasing lengths, but because SHAKE is a stream, calling `digest(n)` with the desired length is sufficient and efficient.

## SHAKE128 compared with SHA3-256

| Feature | SHAKE128 | SHA3-256 |
|---|---|---|
| Standard | FIPS 202 | FIPS 202 |
| Capacity | 256 bits | 512 bits |
| Rate | 1344 bits | 1088 bits |
| Output length | Caller chooses | Fixed 256 bits |
| Collision security | about 128 bits | about 128 bits |
| Preimage bound | limited by output length and capacity | about 256 bits |
| Domain separator | `1111` suffix | `0110` suffix |
| Typical use | Pseudorandom streams, KDFs | Fixed digests, signatures |

Both provide about 128 bits of collision security. SHA3-256 provides a higher preimage bound because of its larger capacity and fixed 256-bit output. SHAKE128 is faster at absorbing data but should be used with an output length appropriate to the security requirement.

## Relationship to other XOFs

SHAKE256, described in [[SHAKE256]], uses the same construction with capacity 512 and rate 1088. BLAKE3 also supports extendable output and is faster on many platforms, but it is not a NIST standard. The choice between SHAKE and BLAKE3 depends on whether standards compliance matters.

## Common mistakes

Requesting short outputs and claiming the full 128-bit security level.

Using SHAKE128 output directly as a password hash. It is fast and unsuitable for that purpose; use Argon2id.

Confusing the 128 in the name with a 128-bit output length. The output length is chosen by the caller.

Assuming SHAKE128 output equals SHA3-256 output truncated. They use different capacities and domain separators.

Using a plain SHAKE output as a MAC. It has no key. Use HMAC or KMAC, where KMAC is the SHA-3-based MAC defined in NIST SP 800-185.

## Summary

SHAKE128 is a FIPS 202 extendable-output function with a 1600-bit Keccak state, a 1344-bit rate, and a 256-bit capacity. It delivers about 128 bits of collision security and produces any requested number of output bytes, with longer outputs extending shorter ones. Official vectors and Python examples confirm the prefix property. Use it for pseudorandom streams and derived values, with an output length that matches the required security.

## The sponge parameters in context

SHAKE128 uses the same 1600-bit permutation as SHA-3, but its rate and capacity differ from every fixed-output SHA-3 hash. The rate of 1344 bits equals 21 lanes of 64 bits, so each absorbed block carries 168 bytes. Only 4 lanes, 256 bits, remain hidden as capacity.

Comparing with SHA3-256 is instructive. SHA3-256 hides 512 bits and absorbs 1088 bits per permutation; SHAKE128 hides 256 bits and absorbs 1344 bits. The XOF is faster per byte because it mixes more message data into each permutation, but its smaller capacity halves the collision security exponent from 256 to 128. This is exactly the trade-off the design intends: SHAKE128 is the faster, lower-security option and SHAKE256 is the slower, higher-security one.

The number 128 in the name is a security level, not an output size. A caller may request 16 bytes or 16 kilobytes. The security level describes the work an attacker needs to find a collision in the sponge, about $2^{128}$, and the work to find a preimage when the output is long enough, also about $2^{128}$.

## Output length guidance in detail

Choosing an output length requires thinking about the property the output is used for.

If the output is a digest that someone might collide, the length must be at least twice the required collision security in bits. For SHAKE128 with 128-bit collision security from the capacity, this means at least 256 bits, or 32 bytes. Requesting 32 bytes therefore aligns the output bound with the capacity bound.

If the output is used as a pseudorandom string, such as a mask in a cryptographic algorithm, the relevant property is indistinguishability from random. The sponge is designed to produce such strings as long as the capacity is sufficient and the output is not too short. Again, 32 bytes is a natural minimum.

If the output is a key for a symmetric cipher, the required length is determined by the cipher. A 128-bit key needs 16 bytes. SHAKE128 can produce that, but the preimage security of a 16-byte output is limited to 128 bits, which matches the capacity bound. That is acceptable for a 128-bit key.

If the output is a long stream for a lattice-based algorithm, lengths of thousands of bytes are common. The sponge continues squeezing with a permutation between blocks, so the cost grows linearly with output length. The security bound remains governed by the capacity.

A short output of 8 bytes would allow an attacker to find a preimage after about $2^{64}$ trials by searching the output space directly. That does not break the sponge; it simply means the caller asked for too little output.

## Worked vector comparison

The official vectors make the prefix property concrete. For the message `abc`, requesting 32 bytes gives:

```text
5881092dd818bf5cf8a3ddb793fbcba74097d5c526a6d35f97b83351940f2cc8
```

Requesting 64 bytes gives:

```text
5881092dd818bf5cf8a3ddb793fbcba74097d5c526a6d35f97b83351940f2cc844c50af32acd3f2cdd066568706f509bc1bdde58295dae3f891a9a0fca578378
```

The first 64 hexadecimal characters, which represent 32 bytes, are identical. This is not a coincidence or a library artifact; it follows from the sponge squeezing process. The permutation applied between output blocks does not retroactively change bytes already emitted.

For the empty message, the first 32 bytes are:

```text
7f9c2ba4e88f827d616045507605853ed73b8093f6efbc88eb1a6eacfa66ef26
```

These values match the FIPS 202 examples as returned by Python 3.11. When writing a test suite, compare full byte strings rather than printing only a few characters, because a prefix match can hide differences in the tail.

## Use in standards

SHAKE128 is less common than SHAKE256 in post-quantum standards, because many post-quantum schemes target 128-bit or higher security and often choose the stronger function for simplicity. SHAKE128 still appears where a 128-bit security level is sufficient and speed matters.

NIST SP 800-185 defines cSHAKE128, a variant that takes a customization string and supports domain separation more explicitly. If a protocol needs several independently labeled streams, cSHAKE128 is a better standardized choice than manually concatenating labels into the SHAKE128 input.

KMAC128 is the corresponding message authentication code. It uses cSHAKE128 internally and is the right choice when a SHA-3-based MAC at the 128-bit security level is required.

HMAC-SHAKE128 is also possible in principle, because HMAC can be instantiated with an XOF output of fixed length, but it is less common than KMAC and requires careful specification of the output length.

## Implementation and troubleshooting notes

Python's `hashlib.shake_128` accepts either a bytes-like object at construction or incremental `update()` calls. The output methods are `digest(n)` and `hexdigest(n)`, where `n` is a byte count. There is no default length, so omitting the argument raises a `TypeError`.

A frequent mistake is passing a bit count. `hexdigest(32)` returns 64 hexadecimal characters representing 32 bytes, not 32 characters. Another mistake is reusing a hash object after calling `digest`; compute all needed lengths from a fresh object or call `digest` with the maximum length and slice it locally.

On systems using FIPS mode, SHAKE128 remains available because it is a FIPS-approved function. Older OpenSSL builds may not expose SHAKE through `hashlib`; check `hashlib.algorithms_available` and upgrade if necessary.

For cross-language implementations, verify that padding and domain separation match the standard exactly. A hand-written SHAKE implementation that uses Keccak's original padding will not produce FIPS 202 SHAKE outputs.

## Short questions and answers

Does SHAKE128 produce a 128-bit digest? No. It produces as many bytes as requested. The 128 refers to the security level.

Can I use the output as a MAC? No. Add a key with KMAC or HMAC, or use a native keyed hash such as BLAKE3's keyed mode.

Is a 16-byte output safe? It gives 128 bits of preimage security, matching the capacity bound, but only 64 bits of collision security. Use it only where collisions are not the security boundary.

Why does SHAKE128 differ from SHA3-256 on the same input? Different rate and domain-separation suffix. They are separate functions in FIPS 202.

Can I hash a file incrementally? Yes. Create a `shake_128` object, call `update()` with chunks, and then request the output length. Common errors include passing a bit count to `hexdigest()` and reusing a hash object after extracting output.

## Why the output is called a stream

The squeeze phase of SHAKE128 behaves like a stream generator. After absorbing the message, the sponge emits rate-sized blocks, applying the permutation between blocks. There is no finalization step that changes the last block differently from the others.

This is why the first 32 bytes of a 64-byte request equal the whole 32-byte request. It also means that an implementation can generate output lazily, block by block, without knowing in advance how many bytes will be needed. Some APIs expose this as a readable stream.

The trade-off is that a protocol must specify the exact output length. Unlike a fixed-output hash, where the length is implicit in the algorithm name, an XOF value is not fully defined until both the input and the requested length are fixed.

## Last checks before deployment

Confirm that the protocol specifies the exact number of output bytes. Confirm that a label or customization string is included if the seed is reused for several purposes. Confirm that the output is not being used as a password hash or as an unkeyed MAC. Verify at least one official vector with the intended library and platform. These four checks catch almost every deployment mistake with an XOF.

## References

- [FIPS 202: SHA-3 Standard - Permutation-Based Hash and Extendable-Output Functions](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.202.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [NIST SP 800-185: SHA-3 Derived Functions - cSHAKE, KMAC, TupleHash and ParallelHash](https://csrc.nist.gov/pubs/sp/800/185/final) — National Institute of Standards and Technology, December 2016. Accessed 2026-11-24.
- [Keccak reference](https://keccak.team/keccak.html) — G. Bertoni, J. Daemen, M. Peeters, and G. Van Assche, official project site. Accessed 2026-11-24.
- [Python hashlib documentation](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation, current. Accessed 2026-11-24.
