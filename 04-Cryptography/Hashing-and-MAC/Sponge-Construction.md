---
title: Sponge Construction
aliases:
  - Sponge Function
  - Sponge-Based Hashing
tags:
  - cryptography
  - hashing
  - construction
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Sponge Construction

> [!info]+ Key idea
>
> The sponge construction keeps a large internal state, absorbs input blocks into one part of it while applying a permutation, then squeezes output from the same part. Because the rest of the state is never exposed, sponges naturally support variable-length output and resist length-extension attacks.

## Origins

The sponge construction was introduced by Guido Bertoni, Joan Daemen, Michaël Peeters, and Gilles Van Assche as part of the KECCAK algorithm. NIST selected Keccak as the winner of its SHA-3 competition in 2012 and published it as FIPS 202 in 2015 under the name SHA-3.

The design philosophy differs sharply from Merkle-Damgård. Instead of compressing a message into a chaining value through many small steps, a sponge maintains a state of $b$ bits and repeatedly applies a wide permutation to it. The state is divided into two parts:

- The rate $r$, which is the part that interacts with the input and output.
- The capacity $c$, which is never exposed directly.

The relation is:

\[
b = r + c
\]

For SHA3-256, $b = 1600$, $r = 1088$, and $c = 512$. A larger capacity gives a higher security level but a slower hash, because fewer message bits are processed per permutation.

## Absorbing and squeezing

The sponge operates in two phases.

In the absorb phase, the padded message is split into blocks of $r$ bits. For each block $M_i$:

\[
S \leftarrow S \oplus (M_i \parallel 0^c)
\]
\[
S \leftarrow f(S)
\]

The message block is padded with zeros to $b$ bits and XORed into the state, then the permutation $f$ is applied. The capacity part is affected by the permutation, but it is never directly overwritten by message bits.

In the squeeze phase, output blocks are taken from the first $r$ bits of the state:

\[
Z_i = \text{leftmost}_r(S)
\]
\[
S \leftarrow f(S) \quad \text{if more output is needed}
\]

The process continues until the requested number of output bits has been produced. If the requested output is shorter than $r$, no extra permutation is needed after the final absorption.

The diagram shows the two phases.

```mermaid
flowchart LR
    M0["Padded block M0"] --> X0["XOR into rate part"]
    S0["Initial state S0"] --> X0
    X0 --> P0["Permutation f"]
    P0 --> S1["State S1"]
    M1["Padded block M1"] --> X1["XOR into rate part"]
    S1 --> X1
    X1 --> P1["Permutation f"]
    P1 --> S2["State S2"]
    S2 --> OUT["Take r output bits"]
    OUT --> P2["Permutation f"]
    P2 --> OUT2["Take next r output bits"]
```

The capacity portion of each state is deliberately not shown as an output. Keeping it hidden is what gives the sponge its security and its resistance to extension.

## Padding in the sponge

The sponge uses a padding scheme called pad10*1, which appends a 1 bit, zero or more 0 bits, and a final 1 bit, so that the total padded message length is a multiple of $r$. The final 1 bit is essential: without it, a message ending in zeros would be ambiguous after padding.

After padding, domain-separation bits are appended or XORed into the last block. For SHA-3 hash functions the suffix is `06` in hexadecimal, and for SHAKE functions it is `1F` in the bit-string convention used by FIPS 202. These constants ensure that a SHA3-256 output cannot also be a prefix of a SHAKE output for the same message, which would be a serious domain confusion problem.

## The Keccak-f permutation

SHA-3 uses Keccak-f[1600], a permutation over a 1600-bit state. The state can be visualized as a $5 \times 5$ array of 64-bit lanes. Each round applies five steps:

1. Theta mixes each lane with XORs of neighbouring columns, providing diffusion across the state.
2. Rho rotates each lane by a fixed offset.
3. Pi permutes the lanes within the array.
4. Chi applies a nonlinear bitwise function within each row, providing confusion.
5. Iota XORs a round constant into one lane, breaking symmetry between rounds.

The permutation runs 24 rounds. It is designed for efficient hardware and software implementation, using only XOR, AND, NOT, and rotations. There are no multiplication tables or large substitution boxes, which makes it compact in hardware.

The design uses a "wide trail" strategy: the authors proved lower bounds on how quickly differences and correlations spread across the state. This gives confidence that the full 24 rounds have a large security margin. The permutation is described conceptually here; [[SHA-3]] gives the parameter details for each SHA-3 variant.

## Security bounds

For a sponge with capacity $c$, the best generic attacks have work:

\[
\text{collision} \approx 2^{c/2}, \qquad
\text{preimage} \approx \min(2^c,\, 2^d)
\]

where $d$ is the output length in bits. The output length also limits preimage security, because an attacker can simply search over all $d$-bit outputs.

For SHA3-256, $c = 512$, so collision work is about $2^{256}$ and preimage work about $2^{256}$, matching its 256-bit output. For SHAKE128, $c = 256$, so collision work is about $2^{128}$; preimage work depends on the requested output length and is bounded above by $2^{128}$. These bounds explain why the SHAKE variants are named after their security level rather than their output length.

The relation $c = 2n$ for a fixed-output SHA-3 hash ensures that collision security equals the output length in bits, unlike Merkle-Damgård hashes where collision security is half the output length.

## Why sponges resist length extension

In a Merkle-Damgård hash, the digest is the full chaining state, so an attacker who knows the digest can continue the computation. In a sponge, the output consists only of the rate portion. The capacity portion remains hidden, and the final permutation has mixed rate and capacity together. An attacker who sees the digest does not know the full state and therefore cannot reconstruct what a continued computation would produce.

This is a structural advantage. It means SHA-3 does not need the double-hashing trick of HMAC to avoid extension, though HMAC-SHA3 is still a perfectly valid MAC and is standardized.

## Extendable output

Because the squeeze phase can continue indefinitely, a sponge naturally provides an extendable-output function. SHAKE128 and SHAKE256 are the standardized XOFs. Requesting $d$ bytes produces a deterministic $d$-byte string, and requesting a longer output extends a shorter one:

\[
\text{SHAKE128}(m, 64) = \text{SHAKE128}(m, 32) \parallel \text{more bytes}
\]

This property is useful for key derivation, for generating pseudorandom data from a seed, and for algorithms such as lattice-based signatures that need many pseudorandom values from a short seed.

A caution: requesting an extremely short output reduces preimage security to the output length. A 16-byte SHAKE128 output has 128-bit preimage security, which is fine; an 8-byte output has only 64 bits.

## Python examples

The following code uses SHAKE128 and SHAKE256 from `hashlib`. No installation is required.

```python
import hashlib

msg = b"abc"

x128_32 = hashlib.shake_128(msg).hexdigest(32)
x128_64 = hashlib.shake_128(msg).hexdigest(64)
x256_32 = hashlib.shake_256(msg).hexdigest(32)

print("SHAKE128 32 bytes:", x128_32)
print("SHAKE128 64 bytes:", x128_64)
print("SHAKE256 32 bytes:", x256_32)
print("prefix matches:   ", x128_64.startswith(x128_32))
```

Objective: see variable-length output and the prefix property. Dependencies: Python 3.11, standard library. The argument to `hexdigest()` is the requested number of bytes, not bits. `startswith` checks that the 32-byte output equals the first 32 bytes of the 64-byte output.

Verified output on Python 3.11:

```text
SHAKE128 32 bytes: 5881092dd818bf5cf8a3ddb793fbcba74097d5c526a6d35f97b83351940f2cc8
SHAKE128 64 bytes: 5881092dd818bf5cf8a3ddb793fbcba74097d5c526a6d35f97b83351940f2cc844c50af32acd3f2cdd066568706f509bc1bdde58295dae3f891a9a0fca578378
SHAKE256 32 bytes: 483366601360a8771c6863080cc4114d8db44530f8f1e1ee4f94ea37e78b5739
prefix matches:    True
```

A fixed-output SHA-3 hash can be produced in the same style:

```python
import hashlib

print(hashlib.sha3_256(b"abc").hexdigest())
```

Verified output: `3a985da74fe225b2045c172d6bd390bd855f086e3e9d525b46bfe24511431532`.

Common errors include confusing `sha3_256` with `sha256`, passing a bit count where `hexdigest()` expects bytes, and assuming SHAKE output can be "decrypted" back to the input.

## Sponge compared with Merkle-Damgård

| Feature | Merkle-Damgård | Sponge |
|---|---|---|
| State exposed as output | Entire chaining value | Only the rate portion |
| Internal state size | Usually equals output | Larger than output |
| Collision security | $2^{n/2}$ | $2^{c/2}$ |
| Length extension | Possible | Not possible |
| Variable output | Requires custom design | Native |
| Hashing multiple cores | Sequential | Sequential |
| Examples | MD5, SHA-1, SHA-2 | SHA-3, SHAKE |

The sponge is not parallelizable in its basic form, which is one reason BLAKE3 uses a tree instead. See [[BLAKE3]].

## Applications

SHA-3 is used where a NIST-approved alternative to SHA-2 is desired, in digital signatures, key derivation, and pseudorandom bit generation.

SHAKE is used where variable-length output is convenient, notably in post-quantum schemes. Several NIST post-quantum standards use SHAKE internally.

Sponges also appear in authenticated encryption and in dedicated pseudorandom functions, because the permutation can be reused as a primitive.

## Common mistakes

Assuming Keccak and SHA-3 are identical. The SHA-3 standard uses specific padding and domain-separation bits; pre-standard Keccak implementations use different ones and produce different digests.

Assuming that a larger rate is always better. It increases speed but reduces capacity and therefore security.

Requesting very short SHAKE outputs and claiming the full security level.

Using the sponge output as a secret without understanding that the digest reveals the rate portion of the state.

## Summary

The sponge construction absorbs message blocks into the rate portion of a large state, applies a wide permutation such as Keccak-f, and squeezes output from the rate portion. Security is governed by the hidden capacity $c$, with about $2^{c/2}$ collision work. Because only part of the state is exposed, sponges resist length extension and support variable-length output. SHA-3 and SHAKE are the standardized instances.

## The state layout in more detail

The 1600-bit Keccak state is often drawn as a 5 by 5 array of 64-bit lanes. Coordinates are written $A[x, y]$ with $x$ indexing columns and $y$ indexing rows. The rate portion consists of the first lanes in this ordering, and the capacity portion consists of the rest.

For SHA3-256 the rate is 1088 bits, which is 17 lanes of 64 bits. The remaining 8 lanes, 512 bits, form the capacity. Absorbing a block XORs 17 message lanes into the state, leaving the other 8 lanes to be modified only by the permutation.

This layout explains the security bound. To distinguish the sponge from a random function or to find a collision, an attacker must create a specific difference in the hidden capacity portion. With only $2^c$ possible capacity values, the work is about $2^{c/2}$ for a collision.

The permutation is designed to mix rate and capacity thoroughly. If it did not, an attacker could track differences through the rate only and the bound would fail. The wide-trail analysis of Keccak provides evidence that the mixing is strong.

A useful comparison is with a block cipher. The permutation plays a role similar to a block cipher with a fixed key, but it has no key and is not designed to be invertible for encryption. It only needs to be a good mixing function.

## A tiny sponge walkthrough

The following educational example implements a sponge with an 8-bit rate and 8-bit capacity using SHA-256 as a stand-in for the permutation. It shows absorption and squeezing without the complexity of Keccak.

```python
import hashlib

def permute(state: bytes) -> bytes:
    return hashlib.sha256(state).digest()[:2]

def absorb(data: bytes, rate: int = 1, iv: bytes = b"\x00\x00") -> bytes:
    state = iv
    for byte in data:
        state = permute(bytes([state[0] ^ byte, state[1]]))
    return state

def squeeze(state: bytes, count: int, rate: int = 1) -> bytes:
    out = bytearray()
    for _ in range(count):
        out.append(state[0])
        state = permute(state)
    return bytes(out)

s = absorb(b"abc")
out = squeeze(s, 8)
print("state:", s.hex())
print("output:", out.hex())
```

Objective: make the absorb and squeeze phases visible with values small enough to inspect. Dependencies: Python 3.11, standard library. `permute` stands in for Keccak-f, `state[0]` is the rate byte, and `state[1]` is the capacity byte. Output values will vary only if the code changes, because the function is deterministic, but they are not standard vectors and must not be used for anything real.

The important observation is that output bytes reveal only the first byte of the state. The second byte is mixed in by the permutation but never exposed directly, which is the defining property of a sponge.

## Round constants and domain separation

Keccak-f applies 24 different round constants in the iota step. These constants are derived from a linear feedback shift register and are specified in FIPS 202. Their purpose is to break the symmetry that would otherwise make every round identical.

Without round constants, an attacker might exploit self-similarity: a state with a particular symmetric structure could remain symmetric through all rounds. Adding a different constant each round destroys that possibility.

Domain separation is the other subtle design element. SHA-3 and SHAKE use the same permutation and state size, so without different padding suffixes an output from one could be confused with an output from another. The suffixes make the functions domain-separated, which matters in protocols that use both a fixed-output hash and an XOF derived from the same message.

## A comparison with block ciphers

The permutation in a sponge is sometimes compared to a block cipher, but the two primitives have different requirements. A block cipher is a keyed family of permutations and must be hard to distinguish from a random permutation without the key. The sponge permutation is unkeyed and must be hard to distinguish from a random permutation in the much stronger sense needed for hashing, including resistance to structural distinctions that exploit its internal rounds.

A block cipher processes one fixed-size block per call. A sponge applies its permutation to a state that is much larger than the input block, then exposes only part of that state. The hidden capacity is what gives the sponge its security bound and its variable output capability.

Another difference is reversibility. Both permutations are mathematically reversible, but a block cipher's inverse is part of its interface, while the sponge never exposes an inverse. Security comes from hiding part of the state and from the mixing power of repeated rounds.

This comparison helps explain why SHA-3's permutation has 24 rounds over a large state rather than the 10 to 14 rounds typical of a block cipher over a small block. The wide state and the need to hide the capacity demand a generous mixing margin.

## Absorbing long messages

When a message is longer than one rate block, the sponge repeats the absorb step for each block. The capacity portion of the state is changed only by the permutation, never by direct XOR with message bits. This is the key structural difference from Merkle-Damgård, where the chaining value is fully replaced by the compression output.

Because the attacker never observes the full state, knowing the digest of one message does not reveal enough information to compute the digest of an extended message. The capacity acts as a hidden buffer of entropy that the permutation keeps mixing into the visible rate.

This property is not a matter of keeping a secret key; the sponge has no key. It is a structural property of exposing only part of the state.

## References

- [FIPS 202: SHA-3 Standard - Permutation-Based Hash and Extendable-Output Functions](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.202.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [Keccak reference](https://keccak.team/keccak.html) — G. Bertoni, J. Daemen, M. Peeters, and G. Van Assche, official project site. Accessed 2026-11-24.
- [Python hashlib documentation](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation, current. Accessed 2026-11-24.
- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
