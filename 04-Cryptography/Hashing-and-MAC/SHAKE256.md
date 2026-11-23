---
title: SHAKE256
aliases:
  - SHAKE-256
  - SHAKE256 XOF
tags:
  - cryptography
  - hashing
  - xof
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# SHAKE256

> [!info]+ Key idea
>
> SHAKE256 is the high-security extendable-output function from FIPS 202. With a 512-bit capacity it provides about 256 bits of collision security and can generate an arbitrary number of output bytes, making it a standard choice for post-quantum cryptography and large pseudorandom streams.

## Definition and parameters

SHAKE256 is the stronger of the two SHAKE functions. It uses the same Keccak sponge as SHA3-256, with the same 1600-bit state and the same 24-round permutation, but with a different domain separator and variable output length.

Its parameters are:

\[
b = 1600, \quad r = 1088, \quad c = 512
\]

The rate of 1088 bits, or 136 bytes, is smaller than SHAKE128's 1344 bits, so SHAKE256 absorbs fewer message bits per permutation and is somewhat slower. The larger capacity of 512 bits raises the generic collision work to:

\[
2^{c/2} = 2^{256}
\]

Preimage security is bounded by the capacity and by the requested output length $d$. Requesting at least 64 bytes gives 512 output bits, matching the capacity. For shorter outputs the attacker can search the output space, so requesting a sensible length matters. A common conservative rule is to request at least 64 bytes when relying on the full 256-bit preimage strength.

The domain-separation suffix for SHAKE is the same as for SHAKE128 and different from the fixed-output SHA-3 hashes. SHAKE128 and SHAKE256 are distinguished by their rates and capacities, not by different suffixes.

## How the sponge operates

The message is padded with pad10*1 so that its length is a multiple of 136 bytes, then absorbed into the rate portion of the state with a permutation after every block. Output is squeezed from the rate portion, again with a permutation between output blocks.

Because only the rate portion is exposed, SHAKE256 resists length extension in the same way as SHA-3. An observer who sees the output does not know the capacity portion of the final state and cannot continue the computation.

The full sponge mechanism is explained in [[Sponge-Construction]], and the permutation is described in [[SHA-3]].

## Official test vectors

The following values were verified with Python 3.11:

```text
SHAKE256("", 32 bytes)    = 46b9dd2b0ba88d13233b3feb743eeb243fcd52ea62b81b82b50c27646ed5762f
SHAKE256("abc", 32 bytes) = 483366601360a8771c6863080cc4114d8db44530f8f1e1ee4f94ea37e78b5739
SHAKE256("abc", 64 bytes) = 483366601360a8771c6863080cc4114d8db44530f8f1e1ee4f94ea37e78b5739d5a15bef186a5386c75744c0527e1faa9f8726e462a12a4feb06bd8801e751e4
```

The 64-byte output starts with the 32-byte output. This prefix property holds because squeezing is a stream: requesting more bytes simply continues where the shorter request stopped.

## Python examples

```python
import hashlib

msg = b"abc"

short = hashlib.shake_256(msg).hexdigest(32)
long = hashlib.shake_256(msg).hexdigest(64)
empty = hashlib.shake_256(b"").hexdigest(32)

print("SHAKE256 32 bytes:", short)
print("SHAKE256 64 bytes:", long)
print("SHAKE256 empty:   ", empty)
print("prefix matches:   ", long.startswith(short))
```

Objective: reproduce official vectors and confirm the prefix property. Dependencies: Python 3.11, standard library. `hexdigest(n)` takes a byte count.

Verified output:

```text
SHAKE256 32 bytes: 483366601360a8771c6863080cc4114d8db44530f8f1e1ee4f94ea37e78b5739
SHAKE256 64 bytes: 483366601360a8771c6863080cc4114d8db44530f8f1e1ee4f94ea37e78b5739d5a15bef186a5386c75744c0527e1faa9f8726e462a12a4feb06bd8801e751e4
SHAKE256 empty:    46b9dd2b0ba88d13233b3feb743eeb243fcd52ea62b81b82b50c27646ed5762f
prefix matches:    True
```

A more realistic example derives multiple labelled values from a single seed, which is a common pattern in cryptographic algorithms:

```python
import hashlib

seed = b"a 32-byte master secret goes here"

def derive(label: bytes, length: int) -> bytes:
    data = label + b"\x00" + seed
    return hashlib.shake_256(data).digest(length)

seed_a = derive(b"algorithm A seed", 32)
seed_b = derive(b"algorithm B seed", 48)
print(seed_a.hex())
print(seed_b.hex())
```

Objective: show domain separation by labelling derived values. Dependencies: Python 3.11, standard library. Including a distinct label means different callers get different streams from the same seed. The NUL separator prevents ambiguity between labels and seed content.

For novel protocol work, prefer a studied construction such as HKDF when deriving keys from a secret. SHAKE itself is a primitive, not a full KDF with a security proof for arbitrary key derivation patterns.

## Applications

SHAKE256 appears in several important places.

Post-quantum cryptography. NIST's standardized post-quantum algorithms use SHAKE heavily. ML-KEM, specified in FIPS 203, and ML-DSA, specified in FIPS 204, use SHAKE-based functions for pseudorandom generation and hashing. SLH-DSA, specified in FIPS 205, also uses SHA-2 and SHAKE variants. When reading those standards, note the exact function used in each place; they are not interchangeable.

Large pseudorandom streams. Algorithms that need many pseudorandom bytes from a compact seed, such as lattice-based schemes, use SHAKE256 as an efficient stream generator.

Long-term signatures. A design wanting a large security margin can use SHAKE256 with an appropriate output length, or the fixed-output SHA3-512.

Key derivation. In constrained or standardized settings, SHAKE256 can derive multiple values from a master secret, with explicit labels for domain separation.

## SHAKE256 compared with SHAKE128

| Feature | SHAKE128 | SHAKE256 |
|---|---|---|
| Capacity | 256 bits | 512 bits |
| Rate | 1344 bits | 1088 bits |
| Absorption speed | Faster | Slower |
| Collision security | about 128 bits | about 256 bits |
| Preimage bound | up to about 128 bits | up to about 256 bits |
| Recommended output | at least 32 bytes | at least 64 bytes |
| Typical use | General pseudorandom streams | High-security and post-quantum uses |

Both are approved in FIPS 202. SHAKE128 is adequate for most applications; SHAKE256 is chosen where a larger margin is needed or where a standard mandates it.

## Security considerations

The generic bounds for SHAKE256 assume the Keccak permutation behaves ideally. No practical attack on the full permutation is known.

Requesting a very short output weakens preimage security, because the attacker can search over all outputs of that length. A 16-byte output has at most 128 bits of preimage security regardless of the 512-bit capacity.

Using SHAKE256 output as a MAC without a key is wrong. Use KMAC256, defined in NIST SP 800-185, or HMAC-SHA3-256.

Using SHAKE256 for password hashing is wrong. It is fast, and password storage needs deliberate slowness and memory use; see [[Password-Hashing]].

Domain separation matters. A protocol that uses SHAKE256 for several purposes must include distinct labels so that a value generated for one purpose cannot be reinterpreted as a value for another.

## Common mistakes

Assuming the 256 in the name means a 256-byte output. It means a 256-bit security level.

Assuming SHAKE256 output equals SHA3-256 output with extra bytes. They share a permutation but have different rates and domain separators.

Requesting 32 bytes and claiming 256-bit preimage security. The output length limits the preimage bound.

Skipping domain labels when deriving multiple values.

Using a hand-rolled SHAKE implementation in production. Use a maintained library and check the FIPS 202 vectors.

## Summary

SHAKE256 is a FIPS 202 extendable-output function with a 1600-bit Keccak state, a 1088-bit rate, and a 512-bit capacity. It provides roughly 256 bits of collision security and supports arbitrary output lengths with the prefix property. It is widely used in post-quantum standards and other settings needing large pseudorandom streams. Output length and domain separation must be chosen carefully.

## Security analysis in more detail

SHAKE256's capacity of 512 bits yields a generic collision work of $2^{256}$. This is a larger margin than any typical application needs, but it is useful in standards that want a uniform high-security primitive across many uses.

Preimage security needs more care with an XOF. The attacker can mount two kinds of search. The first targets the input space and is bounded by the capacity, about $2^{512}$ work. The second targets the output space: if the caller requested only $d$ bits, an attacker can enumerate random inputs until one produces the requested output, costing about $2^d$ work until that exceeds the capacity bound. The effective preimage work is therefore about $2^{\min(d,\,512)}$, and the security level cannot exceed $2^{256}$ because of the birthday-related bounds used in the standard's analysis. Requesting 64 bytes or more keeps the output length from being the limiting factor.

This is the reason standards often pair SHAKE256 with a minimum output length. A 64-byte request is a conservative default for a 256-bit security level.

Unlike SHA-2, SHAKE256 does not expose its internal state as output. Length extension is therefore not possible. An attacker who sees a 64-byte SHAKE256 output knows only the rate portion of the final state; the 512-bit capacity remains hidden.

## The role in post-quantum standards

NIST's post-quantum standards rely heavily on SHAKE. FIPS 203, the ML-KEM key encapsulation standard, uses SHAKE-based functions for pseudorandom generation and for deriving values during key generation and encapsulation. FIPS 204, the ML-DSA signature standard, uses SHAKE for generating masking vectors and for hashing messages. FIPS 205, the SLH-DSA standard, uses SHA-2 and SHAKE variants in different parameter sets.

The reason is practical. Lattice schemes need many pseudorandom values of varying lengths, and an XOF generates them from a short seed efficiently. A fixed-output hash would require repeated calls with counters and careful domain separation. SHAKE provides a stream directly.

When reading those standards, note that they often use SHAKE256 with specific output lengths and specific labels. The security of the scheme depends on those details, and substituting SHAKE128 or BLAKE3 would change the design and require new analysis.

## Worked output comparison

For the message `abc`, the first 32 bytes of SHAKE256 output are:

```text
483366601360a8771c6863080cc4114d8db44530f8f1e1ee4f94ea37e78b5739
```

The first 64 bytes are the same 32 bytes followed by:

```text
d5a15bef186a5386c75744c0527e1faa9f8726e462a12a4feb06bd8801e751e4
```

For the empty message, the first 32 bytes are:

```text
46b9dd2b0ba88d13233b3feb743eeb243fcd52ea62b81b82b50c27646ed5762f
```

These were verified with Python 3.11. A test suite should include multiple output lengths for the same message, because a bug in the permutation between squeezed blocks would only appear after the first rate block. With a rate of 136 bytes, requesting 200 bytes is enough to cross that boundary and exercise the second permutation.

## Domain separation and cSHAKE256

NIST SP 800-185 defines cSHAKE256, which adds a customization string to the input. This is more convenient than manually prefixing labels because the standard defines exactly how the customization string is encoded and length-delimited.

Use cSHAKE256 when a protocol needs several independent XOF streams from one seed, each with a distinct purpose. For example, a key exchange might need one stream for a shared secret mask and another for a confirmation hash. Including purpose strings prevents a value generated for one use from being interpreted as the other.

KMAC256 is the MAC built on cSHAKE256. It provides message authentication at the 256-bit security level and is the standardized alternative to HMAC when SHA-3 primitives are preferred.

TupleHash256 and ParallelHash256 are further derived functions for hashing structured tuples and for parallel hashing. These illustrate that the sponge is a flexible primitive, not just a drop-in replacement for a fixed-output hash.

## Implementation notes

Python exposes SHAKE256 as `hashlib.shake_256`. Use `hexdigest(n)` or `digest(n)` with the desired byte count. There is no fixed default.

A common error is assuming that requesting a longer output extends a previously computed shorter output without recomputation. The library always starts from the same initial state when a new object is created. If you need both a short and a long output, request the long one once and slice the bytes you need.

Another error is treating SHAKE256 output as a password hash. It is a fast primitive. Password storage requires a deliberately slow, memory-hard function such as Argon2id.

When implementing in another language, verify against the FIPS 202 examples and also test a cross-block output length. Many libraries get the first block right and mishandle the permutation between squeezed blocks.

Finally, document the requested output length in any protocol specification. An XOF without a specified length is not a fully defined value, and two implementations that choose different lengths will not interoperate.

## A detailed use case

Imagine a protocol that needs, from one 32-byte master seed, a 32-byte encryption key, a 12-byte nonce mask, and a 64-byte pseudorandom pad. A fixed-output hash would require three calls with distinct counters and careful formatting. With SHAKE256, the protocol can hash a length-delimited label followed by the seed and request each length.

```python
import hashlib
import secrets

seed = secrets.token_bytes(32)

def stream(label: bytes, length: int) -> bytes:
    prefixed = len(label).to_bytes(1, "big") + label + seed
    return hashlib.shake_256(prefixed).digest(length)

key = stream(b"enc-key", 32)
mask = stream(b"nonce-mask", 12)
pad = stream(b"pad", 64)
```

Objective: derive labelled values of different lengths from one seed. Dependencies: Python 3.11, standard library. The one-byte label length prevents ambiguity between labels and seed bytes.

This illustration works, but a production design should prefer a standard KDF such as HKDF or cSHAKE256, because those constructions have defined security properties for key derivation. The example is included to show how XOF output lengths are chosen in practice.

If any derived value is shorter than 64 bytes, consider whether the reduced preimage bound matters. For a 128-bit key, 16 bytes is fine. For a value that must resist collision attacks, use at least 64 bytes.

## SHAKE256 versus SHA3-512

Both functions use the same 1600-bit permutation and the same 512-bit capacity. The differences are the rate and the output behavior. SHA3-512 uses a 576-bit rate and always produces 64 bytes. SHAKE256 uses a 1088-bit rate and produces as much output as requested.

Because SHAKE256 has a larger rate, it absorbs data faster. Because the capacity is the same, both offer roughly 256 bits of collision security. For a fixed 64-byte digest, SHAKE256 is often preferable on performance grounds, provided the protocol specifies the length and uses the correct domain separator.

SHA3-512 remains useful where a standardized fixed-output hash is required by a specification, and where interoperability with existing SHA-3 tooling matters.

## Final deployment checks

Before using SHAKE256 in a protocol, confirm four things. State the requested output length explicitly, because the function is not fully defined without it. Include a domain label if one seed feeds several purposes. Verify a multi-block output vector to exercise the permutation between squeezed blocks. Prefer cSHAKE256, KMAC256, or a standard KDF when the requirement is explicitly key derivation or authentication rather than raw pseudorandom expansion.

## Closing perspective

SHAKE256 is a deliberately over-provisioned primitive. Its 512-bit capacity gives security far beyond most application needs, and its variable output makes it adaptable to protocols that would otherwise need several fixed hashes. That flexibility comes with responsibility: the caller must choose the output length, the domain label, and the construction around it. When in doubt, use the standardized derived functions in NIST SP 800-185 rather than designing those details yourself.

## Verification habit

Keep a small script that checks the empty-message and `abc` vectors at 32 and 64 bytes. Run it after any library upgrade or platform change. XOF implementations are more likely than fixed hashes to contain subtle bugs in the transition between squeezed blocks, and a two-line check catches most of them.

## References

- [FIPS 202: SHA-3 Standard - Permutation-Based Hash and Extendable-Output Functions](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.202.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [NIST SP 800-185: SHA-3 Derived Functions - cSHAKE, KMAC, TupleHash and ParallelHash](https://csrc.nist.gov/pubs/sp/800/185/final) — National Institute of Standards and Technology, December 2016. Accessed 2026-11-24.
- [FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://csrc.nist.gov/pubs/fips/203/final) — National Institute of Standards and Technology, August 2024. Accessed 2026-11-24.
- [FIPS 204: Module-Lattice-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/204/final) — National Institute of Standards and Technology, August 2024. Accessed 2026-11-24.
- [Python hashlib documentation](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation, current. Accessed 2026-11-24.
