---
title: BLAKE3
aliases:
  - BLAKE3 Hash
  - BLAKE3 XOF
tags:
  - cryptography
  - hashing
  - algorithm
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# BLAKE3

> [!info]+ Key idea
>
> BLAKE3 is a 2020 hash built from an optimized BLAKE2-like compression function arranged as a binary Merkle tree. It is fast, parallelizable, streaming-capable, and provides hashing, keyed MAC, key derivation, and extendable output in one algorithm.

## History and goals

BLAKE3 was released in 2020 by Jack O'Connor, Samuel Neves, Jean-Philippe Aumasson, and Zooko Wilcox-O'Hearn. It is based on the compression function of BLAKE2s and on the Bao tree mode. The official specification is hosted by the BLAKE3 project and by the Community Cryptography Specification Project (c2sp.org/BLAKE3).

The design goals were to be substantially faster than MD5, SHA-1, SHA-2, SHA-3, and BLAKE2; to be secure against length extension; to scale across any number of CPU cores and SIMD lanes; to support verified streaming and incremental updates; and to provide several cryptographic modes with one algorithm.

BLAKE3 is not a NIST standard. It is public-domain software with permissive licensing and has seen rapid adoption in tools such as Cargo, Bazel, LLVM, Nix, IPFS, and OpenZFS.

## Architecture

BLAKE3 processes input in a tree of fixed-size units.

- A chunk is 1024 bytes, which is 16 blocks of 64 bytes.
- A block is 64 bytes, the basic unit fed to the compression function.
- The compression function operates on a 256-bit chaining value and produces a 256-bit output plus additional words used to build the final output.
- Seven compression rounds are used, compared with ten in BLAKE2s.

A message shorter than or equal to one chunk is hashed as a single stack of blocks. Longer messages are split into chunks, each hashed independently into a chaining value. Those chunk values are then combined pairwise up a binary tree until a single root value remains. The root is used to produce the output.

```mermaid
flowchart TD
    B0["Block 0"] --> C0["Chunk 0 chaining value"]
    B1["Block 1"] --> C0
    C0 --> P0["Parent node"]
    C1["Chunk 1 chaining value"] --> P0
    C2["Chunk 2 chaining value"] --> P1["Parent node"]
    C3["Chunk 3 chaining value"] --> P1
    P0 --> ROOT["Root chaining value"]
    P1 --> ROOT
    ROOT --> OUT["Output with XOF or keyed mode"]
```

Because branches of the tree are independent, a multi-core processor can hash different chunks in parallel. This is something Merkle-Damgård and sponge constructions cannot do for a single message.

The output stage uses a separate "output" chaining value, so the tree root never appears directly as the digest. This design resists length extension: knowing an output does not reveal the internal root state. Finalization also XORs the input bytes into the output, ensuring that the hash of a message whose chaining value is known still depends on the message itself.

## The compression function

The compression function derives from BLAKE2s. It mixes a 64-byte block into a working state using the G function, which combines additions, XORs, and rotations of 32-bit words. Seven rounds provide the same mixing strength that BLAKE2s obtains in ten rounds, because BLAKE3's compression function also feeds the counter and block-length words into the state in a way that strengthens diffusion.

The permutation of message words changes between rounds, so every input word affects every part of the state. Security analysis in the BLAKE3 paper argues that seven rounds give a generous margin against known attack techniques.

## Modes

BLAKE3 provides three modes from the same algorithm.

The unkeyed hash mode is the default, producing a 32-byte digest that can be extended using the XOF interface.

The keyed mode takes a 32-byte key and produces a message authentication code. The key changes the initialization of the tree so that a keyed output cannot be confused with an unkeyed one.

The derive-key mode takes a context string and key material and derives a 32-byte key. The context string should be hardcoded, globally unique, and application-specific. A suggested format is an application name, a commit timestamp, and a purpose. This mode is intended for deriving subkeys, not for hashing passwords.

The extendable-output function can produce arbitrarily many bytes. The first 32 bytes equal the default digest.

## Official test vectors

The official BLAKE3 repository publishes machine-readable test vectors in `test_vectors/test_vectors.json`. The inputs are byte strings filled with a repeating sequence from 0 to 250; each case gives extended outputs for the hash, keyed_hash, and derive_key modes.

For the zero-length input, the first 32 bytes of the hash output are:

```text
af1349b9f5f9a1a6a0404dea36dcc9499bcb25c9adc112b7cc9a93cae41f3262
```

For a one-byte input of `0x00`, the first 32 bytes are:

```text
2d3adedff11b61f14c886e35afa036736dcd87a74d27b5c1510225d0f592e213
```

These values are quoted from the official repository file and were not executed locally, because the Python environment used to prepare this note did not have the `blake3` package installed. Validate against the full repository file before using them in a test suite.

## Python usage

BLAKE3 is not included in Python's `hashlib`. Install the maintained Python binding:

```bash
pip install blake3
```

The following example uses the API from the official `blake3-py` package.

```python
import blake3

msg = b"abc"

print("default:", blake3.blake3(msg).hexdigest())

h = blake3.blake3()
h.update(b"ab")
h.update(b"c")
print("chunked:", h.hexdigest())

print("XOF 64 bytes:", blake3.blake3(msg).hexdigest(length=64))
```

Objective: compute a default digest, an incremental digest, and an extended output. Dependencies: Python 3.11 and the `blake3` package. `hexdigest(length=64)` requests 64 bytes of extended output. The two digest calls should produce the same value, demonstrating incremental hashing.

Keyed mode and key derivation:

```python
import blake3
import secrets

key = secrets.token_bytes(32)
mac = blake3.keyed_hash(key, b"important message").hexdigest()
print("MAC:", mac)

context = "MyApp 2026-11-24 email subkey"
material = secrets.token_bytes(32)
subkey = blake3.derive_key(context, material).hex()
print("subkey:", subkey)
```

Objective: use the native MAC and KDF modes. Dependencies: Python 3.11 and `blake3`. `secrets.token_bytes` provides cryptographically secure randomness, never use `random`. The context string should be unique per application and purpose.

These snippets were not executed locally because the package was unavailable in the preparation environment. Confirm the API against the installed version before relying on them.

## Performance

BLAKE3 is designed for modern processors. It uses SIMD instructions and multiple threads where available. On large inputs it is typically several times faster than BLAKE2b and substantially faster than SHA-256 and SHA-3.

Its tree structure also enables verified streaming: a verifier can check a slice of a large file by hashing only the path from that chunk to the root, rather than the whole file. This is useful in distributed storage systems.

Performance varies by implementation, CPU, and input size. Always benchmark on the target platform rather than relying on published numbers.

## Security properties

BLAKE3 has a 256-bit output, giving about 128 bits of collision security and 256 bits of preimage security before quantum considerations. The keyed mode provides MAC security, and derive-key mode provides domain-separated key derivation.

Length extension is prevented by the output-stage design. Truncating the output reduces security in the usual way.

BLAKE3 was designed recently and has received less cryptanalytic attention than SHA-2 or SHA-3, but it builds on BLAKE2, which was heavily analysed. The BLAKE3 paper documents the security arguments. For FIPS-regulated systems, BLAKE3 is not an approved algorithm.

## Comparison

| Feature | BLAKE3 | BLAKE2b | SHA-256 | SHA3-256 |
|---|---|---|---|---|
| Output | 256 bit, extendable | up to 512 bit | 256 bit | 256 bit |
| Structure | Merkle tree | HAIFA-like | Merkle-Damgård | Sponge |
| Compression rounds | 7 | 12 | 64 | 24 permutation rounds |
| Parallel hashing | Yes | Tree mode only | No | No |
| Keyed mode | Native | Native | HMAC needed | KMAC or HMAC |
| Length extension | Resistant | Resistant | Vulnerable | Resistant |
| Standard | c2sp.org/BLAKE3 | RFC 7693 | FIPS 180-4 | FIPS 202 |

## Applications

BLAKE3 is used for file hashing and integrity in build systems, package managers, and storage projects. It appears in Cargo, Bazel, LLVM, Nix, and OpenZFS.

Its XOF and key derivation modes make it useful in protocols that need several values from one seed.

It is not a password hash. The official documentation explicitly recommends Argon2 for password storage, because BLAKE3 is deliberately fast.

## Common mistakes

Expecting BLAKE3 in `hashlib`. It requires a third-party package.

Assuming BLAKE3 output equals BLAKE2s output truncated. They are different algorithms.

Using derive-key mode on a password. It is not memory-hard or slow.

Assuming FIPS approval. BLAKE3 is not a NIST standard.

Treating the quoted test vectors as locally verified. They come from the official repository but were not executed in the preparation environment.

## Summary

BLAKE3 is a fast 2020 hash built from a seven-round BLAKE2s-like compression function arranged in a Merkle tree. It supports unkeyed hashing, keyed MACs, key derivation, and extendable output in one algorithm, resists length extension, and can use multiple CPU cores. Python support requires the third-party `blake3` package. It is not FIPS-approved and is not a password hash.

## Chunks, blocks, and the tree in more detail

The unit structure of BLAKE3 is carefully chosen. A block is 64 bytes, matching the BLAKE2s compression function's input size. A chunk is 1024 bytes, which is 16 blocks. Chunk boundaries are fixed at 1024 bytes of the original message, so two implementations always build the same tree.

For a message of one chunk or less, BLAKE3 builds a stack of block chaining values and combines them sequentially into a single chunk value. For longer messages, each full chunk is reduced to a chaining value, and those values become the leaves of a binary tree. The tree is balanced: leaves are paired, then pairs are paired, and so on until one root remains. The rightmost chunk may be partial, and its length is tracked in the node's state.

A key detail is that the tree is not a Merkle tree over hash outputs in the naive sense. Each parent node applies the same compression function with a different keying of the output, and the chaining value includes a counter that identifies the node's position. This prevents rearrangements of chunks from producing the same root.

The tree structure gives three practical benefits. First, different threads can hash different chunks simultaneously. Second, a verifier who has the root and the sibling path can check one chunk without reading the whole file. Third, a streaming implementation can emit a valid partial tree as data arrives, which is useful for large files.

## The output stage

BLAKE3 does not simply publish the root chaining value as the digest. A separate output chaining value is derived, and the final digest is produced by applying the compression function in a special output mode. The input bytes are XORed into the output, so the digest depends on the message even if an attacker somehow knows the internal chaining value.

This design is the reason BLAKE3 resists length extension. A digest reveals an output value, not the tree root, and the output mode is different from the chaining mode. An attacker cannot restart the computation from a digest as if it were an internal state.

The same output stage provides extendable output. Requesting more bytes continues the output stream with additional compression calls. The first 32 bytes of a longer output equal the default digest, so the XOF and hash modes are consistent.

## Verifying the official vectors

The official repository publishes test vectors in JSON form. Each case specifies an input length and three extended outputs: one for the hash mode, one for keyed_hash, and one for derive_key. The inputs are not arbitrary text; they are bytes filled with a repeating sequence from 0 through 250. This makes the vectors reproducible without embedding large files.

The key used for keyed_hash is the 32-byte ASCII string `whats the Elvish word for friend`. The context string used for derive_key is `BLAKE3 2019-12-27 16:29:52 test vectors context`. These exact strings matter; changing one byte changes the result.

For the zero-length input, the first 32 bytes of the hash output are:

```text
af1349b9f5f9a1a6a0404dea36dcc9499bcb25c9adc112b7cc9a93cae41f3262
```

For a single zero byte, the first 32 bytes are:

```text
2d3adedff11b61f14c886e35afa036736dcd87a74d27b5c1510225d0f592e213
```

These values were quoted from the official repository and were not executed locally because the Python environment used for this note did not contain the `blake3` package. A proper validation run should install the package, load the full JSON file, and compare all cases and all three modes.

## Performance engineering notes

The reference implementation is small and readable. Optimized implementations use SIMD instructions such as AVX2 and AVX-512 to process several blocks in parallel. Runtime CPU feature detection selects the best available path.

The `rayon` feature in the Rust implementation enables multithreading. For large files, using multiple cores can produce a large speedup. For small inputs, thread setup dominates and a single thread is faster.

The Python binding exposes the same capabilities through a simple API. `blake3.blake3(data).hexdigest()` gives the default digest; `hexdigest(length=n)` gives extended output; `blake3.keyed_hash(key, data)` and `blake3.derive_key(context, material)` provide the other modes.

None of these snippets were executed during preparation because the package was unavailable. Confirm the API against the installed version before relying on it.

## Security posture

BLAKE3 has a 256-bit output, giving about 128 bits of collision security. Its seven-round compression function is derived from BLAKE2s, which received extensive analysis during the SHA-3 competition. The BLAKE3 paper documents the design rationale and security arguments.

The algorithm is relatively new, so it has not accumulated the decades of cryptanalysis that SHA-2 has. Projects that need a FIPS-approved algorithm should use SHA-2 or SHA-3. Projects that want high speed and accept a non-FIPS primitive can use BLAKE3 with confidence.

BLAKE3 is deliberately fast, which makes it unsuitable for password storage. The official documentation recommends Argon2 for that purpose.

## Adoption and interoperability

BLAKE3 has been adopted by several widely used tools. Cargo uses it for content addressing, Bazel uses it for caching, LLVM uses it in build infrastructure, and Nix and OpenZFS use it for integrity checks. These deployments demonstrate that the implementation is mature and fast.

Interoperability depends on using the exact algorithm, including the chunk size, tree layout, and domain separation between chaining and output modes. A library that claims BLAKE3 compatibility should pass the official JSON vectors for all three modes and all listed input lengths.

Because BLAKE3 is not a NIST or IETF standard, protocols that require standardized algorithms should use SHA-2, SHA-3, or SHAKE. Protocols that prioritize speed and accept a nonstandard primitive can use BLAKE3, but should pin the implementation and validate against the vectors.

## Default digest and extended output

BLAKE3's default output is 32 bytes. Requesting more bytes produces an extended stream whose first 32 bytes equal the default digest. This makes the XOF consistent with the hash mode, so a protocol can request a longer value without invalidating a previously computed short one.

The property is useful for algorithms that need a variable amount of pseudorandom material from one message. It also requires protocols to state the exact length they use. A BLAKE3 value described only as a hash is incomplete if more than 32 bytes were consumed.

## References

- [BLAKE3 official repository and test vectors](https://github.com/BLAKE3-team/BLAKE3) — BLAKE3 team, current. Accessed 2026-11-24.
- [BLAKE3 specification](https://c2sp.org/BLAKE3) — Community Cryptography Specification Project, current. Accessed 2026-11-24.
- [BLAKE3 paper](https://github.com/BLAKE3-team/BLAKE3-specs/blob/master/blake3.pdf) — J. O'Connor, S. Neves, J.-P. Aumasson, and Z. Wilcox-O'Hearn, 2020. Accessed 2026-11-24.
- [blake3-py Python package](https://github.com/oconnor663/blake3-py) — official Python bindings. Accessed 2026-11-24.
- [RFC 7693: The BLAKE2 Cryptographic Hash and Message Authentication Code (MAC)](https://www.rfc-editor.org/rfc/rfc7693) — M. Saarinen and J.-P. Aumasson, IETF, November 2015. Accessed 2026-11-24.
