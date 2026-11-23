---
title: SHA-3
aliases:
  - Keccak
  - Secure Hash Algorithm 3
tags:
  - cryptography
  - hashing
  - algorithm
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# SHA-3

> [!info]+ Key idea
>
> SHA-3 is the sponge-based hash standardized in FIPS 202 in 2015. It uses the Keccak-f[1600] permutation over a 1600-bit state and offers four fixed-output sizes. Its completely different design gives a safety net if SHA-2 ever falls, and it resists length extension by construction.

## History and standardization

NIST launched the SHA-3 Cryptographic Hash Algorithm Competition in 2007, not because SHA-2 was broken, but to diversify the hash portfolio. The existing SHA family all shared the Merkle-Damgård design, so a single structural weakness could have affected all of them.

Sixty-four submissions entered the first round. Fourteen advanced to the second round, and five finalists remained in 2011: BLAKE, Grøstl, JH, Keccak, and Skein. In October 2012, NIST selected Keccak, designed by Guido Bertoni, Joan Daemen, Michaël Peeters, and Gilles Van Assche.

The final standard, FIPS 202, was published in August 2015. It specifies four hash functions, SHA3-224, SHA3-256, SHA3-384, and SHA3-512, and two extendable-output functions, SHAKE128 and SHAKE256. The algorithm specified in FIPS 202 differs slightly from the original Keccak submission in its padding and domain-separation bits, so implementations of "Keccak" and "SHA-3" may produce different digests.

In 2025 NIST announced an intention to update FIPS 202, and the standard page notes a typographical error in a non-normative appendix. The core algorithm remains as published in 2015.

## Design philosophy

SHA-3 is a sponge function, described in detail in [[Sponge-Construction]]. Its internal permutation is the key component. Instead of a small compression function repeated with message blocks, SHA-3 uses a wide permutation that mixes the entire 1600-bit state.

The state is arranged as a $5 \times 5$ array of 64-bit lanes, giving $25 \times 64 = 1600$ bits. It can also be viewed as a three-dimensional array with planes and slices, which is how the permutation steps are defined.

The permutation is called Keccak-f[1600], where 1600 is the state width. It consists of 24 rounds. Each round has five steps applied in order: theta, rho, pi, chi, and iota.

## The five round steps

Theta XORs into each lane the XOR of two neighbouring columns. This is the main diffusion step across columns of the state. A difference in one lane quickly spreads to several lanes.

Rho rotates each of the 25 lanes by a fixed offset. The offsets are chosen so that no two lanes in the same slice rotate by the same amount.

Pi permutes the lanes within the array, moving each lane to a different position. This spreads differences across slices.

Chi applies a nonlinear bitwise function to each row:

\[
A[x,y] \leftarrow A[x,y] \oplus \big(\neg A[x+1,y] \land A[x+2,y]\big)
\]

Chi is the only nonlinear step and provides confusion. It is designed to be cheap in both hardware and software.

Iota XORs a round-dependent constant into a single lane. This breaks the symmetry between rounds and prevents fixed points that could be exploited.

The diagram sketches one round.

```mermaid
flowchart TD
    S["1600-bit state as 5 by 5 lanes"] --> TH["Theta: mix neighbouring columns"]
    TH --> RH["Rho: rotate each lane"]
    RH --> PI["Pi: move lanes to new positions"]
    PI --> CH["Chi: nonlinear row mixing"]
    CH --> IO["Iota: XOR round constant"]
    IO --> NEXT["Next of 24 rounds"]
```

The permutation uses only XOR, AND, NOT, and rotations. There are no lookup tables or arithmetic multipliers, which makes it efficient in hardware and compact in code.

## Parameters of the four SHA-3 hashes

| Function | State $b$ | Rate $r$ | Capacity $c$ | Output | Collision work | Preimage work |
|---|---|---|---|---|---|---|
| SHA3-224 | 1600 bit | 1152 bit | 448 bit | 224 bit | $2^{112}$ | $2^{224}$ |
| SHA3-256 | 1600 bit | 1088 bit | 512 bit | 256 bit | $2^{128}$ | $2^{256}$ |
| SHA3-384 | 1600 bit | 832 bit | 768 bit | 384 bit | $2^{192}$ | $2^{384}$ |
| SHA3-512 | 1600 bit | 576 bit | 1024 bit | 512 bit | $2^{256}$ | $2^{512}$ |

In each case $b = r + c = 1600$ and the capacity is twice the output length. This choice makes collision security equal to the output length in bits, unlike SHA-2 where collision security is half the output length. A 256-bit SHA-2 hash and a 256-bit SHA-3 hash both provide about 128 bits of collision resistance, but they reach it by different parameter choices.

A larger rate means faster hashing because more message bits are absorbed per permutation. A larger capacity gives a higher security level. The four variants trade these off.

## Padding and domain separation

SHA-3 uses the pad10*1 rule: append a 1 bit, enough 0 bits, and a final 1 bit so the padded message length is a multiple of the rate. Then append a domain-separation suffix. FIPS 202 uses a suffix ending in `0110` for SHA-3 hashes and `1111` for SHAKE functions.

The domain separator prevents an output from one function being confused with an output of another. Without it, a SHA3-256 digest could also be the beginning of a SHAKE256 output for the same input, which would weaken protocols that use both.

## Security properties

No practical attack on any full-round SHA-3 hash or on Keccak-f itself is known. The best published preimage and collision results cover reduced-round versions and remain far from threatening the full 24 rounds.

The wide-trail design strategy gives provable lower bounds on how quickly differences and linear correlations spread through the permutation. This is a stronger design argument than anything available for MD5 or SHA-1.

SHA-3 is resistant to length extension because the output exposes only the rate portion of the state. An attacker who sees a digest cannot reconstruct the capacity part needed to continue the sponge.

Quantum computers reduce security as described in [[Hash-Length-and-Security]]. SHA3-512 retains a large margin.

## Official test vectors

The following vectors for `abc` were verified with Python 3.11:

```text
SHA3-224("abc") = 6b4e03423667dbb73b6e15454f0eb1abd4597f9a1b078e3f5b5a6bc7
SHA3-256("abc") = 3a985da74fe225b2045c172d6bd390bd855f086e3e9d525b46bfe24511431532
SHA3-384("abc") = ec01498288516fc926459f58e2c6ad8df9b473cb0fc08c2596da7cf0e49be4b298d88cea927ac7f539f1edf228376d25
SHA3-512("abc") = b751850b1a57168a5693cd924b6b096e08f621827444f70d884f5d0240d2712e10e116e9192af3c91a7ec57647e3934057340b4cf408d5a56592f8274eec53f0
```

For comparison, SHA3-256 of the empty string is `a7ffc6f8bf1ed76651c14756a061d662f580ff4de43b49fa82d80a4b80f8434a`. Note how different these are from SHA-2 values for the same input: SHA-3 is not a variant of SHA-2.

## Python examples

```python
import hashlib

msg = b"abc"
for name in ("sha3_224", "sha3_256", "sha3_384", "sha3_512"):
    h = hashlib.new(name, msg)
    print(f"{name:10s} {len(h.digest()) * 8:3d} bits  {h.hexdigest()}")
```

Objective: compute all four fixed-output SHA-3 hashes. Dependencies: Python 3.11, standard library. The algorithm names use underscores in Python.

Verified output:

```text
sha3_224   224 bits  6b4e03423667dbb73b6e15454f0eb1abd4597f9a1b078e3f5b5a6bc7
sha3_256   256 bits  3a985da74fe225b2045c172d6bd390bd855f086e3e9d525b46bfe24511431532
sha3_384   384 bits  ec01498288516fc926459f58e2c6ad8df9b473cb0fc08c2596da7cf0e49be4b298d88cea927ac7f539f1edf228376d25
sha3_512   512 bits  b751850b1a57168a5693cd924b6b096e08f621827444f70d884f5d0240d2712e10e116e9192af3c91a7ec57647e3934057340b4cf408d5a56592f8274eec53f0
```

Incremental hashing works the same way as for SHA-2:

```python
import hashlib

h = hashlib.sha3_256()
h.update(b"The quick brown fox ")
h.update(b"jumps over the lazy dog")
print(h.hexdigest())
```

Common errors include using `sha256` when `sha3_256` was intended, expecting SHA-3 to match pre-standard Keccak vectors, and passing bit counts instead of byte counts to SHAKE.

## SHA-3 compared with SHA-2

| Feature | SHA-2 | SHA-3 |
|---|---|---|
| Standard | FIPS 180-4 | FIPS 202 |
| Construction | Merkle-Damgård | Sponge |
| Core operation | Small compression function | Wide 1600-bit permutation |
| Rounds | 64 or 80 | 24 |
| Length extension | Vulnerable | Resistant |
| Variable output | No | Yes, via SHAKE |
| Parallel hashing | No | No |
| Hardware efficiency | Good with SHA-NI on x86 | Good in dedicated hardware |
| Adoption | Very widespread | Growing, less widespread |

Both families are considered secure. SHA-2 is faster on many general-purpose CPUs because of dedicated instructions such as SHA-NI. SHA-3 is valuable as a structurally independent alternative and for its extendable-output functions.

BLAKE3 is faster than both and supports parallel hashing, but it is not a NIST standard. The choice depends on the environment and the requirements.

## Applications

SHA-3 is used in systems that want a hash from a different design family than SHA-2, including some blockchain protocols and long-term archival formats.

SHAKE128 and SHAKE256 are heavily used in post-quantum cryptography. The NIST post-quantum standards use SHAKE internally for pseudorandom generation and hashing.

HMAC-SHA3 is a standardized MAC option, though HMAC-SHA256 is more common.

## Common mistakes

Assuming SHA-3 replaces SHA-2. Both are approved and secure; SHA-3 is an alternative, not a mandatory successor.

Assuming Keccak-256 and SHA3-256 produce the same digest. The padding differs.

Assuming SHA-3 uses Merkle-Damgård padding. It uses pad10*1 with domain separation.

Assuming the 1600-bit state means 1600-bit security. Security is governed by the capacity, not the full state size.

Using SHA3-224 when a 128-bit collision level is required. It provides only 112 bits.

## Summary

SHA-3 is the FIPS 202 hash family based on the Keccak sponge. It uses the 24-round Keccak-f[1600] permutation over a 1600-bit state arranged as 25 lanes of 64 bits. Four fixed-output sizes are defined, each with capacity twice the output length. SHA-3 resists length extension and supports variable-length output through SHAKE. No practical attack threatens the full algorithm, and it stands as a structurally independent alternative to SHA-2.

## The state as a three-dimensional array

Keccak's 1600-bit state can be viewed as a 5 by 5 array of 64-bit lanes, and each lane can be viewed as a column of 64 bits. This gives a three-dimensional structure indexed by $x$, $y$, and $z$. The round steps exploit all three dimensions.

Theta mixes along $x$ and $z$ by combining each lane with parity information from neighbouring columns. Rho rotates lanes by offsets that depend on $x$ and $y$. Pi moves lanes within the $x$–$y$ plane. Chi mixes bits within each row, operating along $x$ with the same $z$ index. Iota breaks symmetry by changing one bit pattern.

Thinking in three dimensions explains why the design is called a wide-trail design. Differences introduced in one small region spread across rows, columns, and slices within a few rounds.

For a beginner, the two-dimensional picture of 25 lanes is enough. The important point is that the permutation operates on the entire state at once, unlike SHA-2's compression function, which updates eight words through small operations.

## Round constants and their purpose

Twenty-four round constants are specified in FIPS 202. Each is a 64-bit value generated from a simple recurrence. Iota XORs one constant into a single lane per round.

Without these constants, every round would apply the same transformation. A state with certain symmetries could then remain symmetric, and an attacker might exploit that structure to build distinguishers. Adding a different constant each round prevents this.

The constants are public and fixed. As with SHA-2's prime-derived constants, there is no secret: the generation rule is in the standard so anyone can verify them.

## Absorbing and squeezing a multi-block message

For SHA3-256 the rate is 1088 bits, or 136 bytes. A message of 200 bytes is padded to a multiple of 136 bytes, producing two rate blocks. The sponge starts from an all-zero 1600-bit state.

The first block is XORed into the first 136 bytes of the state, and Keccak-f is applied. The second block is XORed in, and Keccak-f is applied again. At this point the message has been absorbed.

To produce the 32-byte digest, the first 32 bytes of the rate portion are read out. No further permutation is needed, because 32 bytes is smaller than the 136-byte rate. If an XOF were asked for 200 bytes, the sponge would output the first 136 bytes, apply the permutation, and output the next 64 bytes.

The capacity portion of the state is never read. This is the key difference from Merkle-Damgård, where the final chaining value is the digest. It is also why SHA-3 output cannot be used to continue hashing an extended message.

## Domain separation in practice

A protocol that uses both SHA3-256 and SHAKE128 on the same message gets different results for two reasons: different rates and different padding suffixes. This is intentional. It means a value produced for one purpose cannot accidentally be accepted as a value for another purpose.

Some protocols add their own domain labels by prefixing the message with an application identifier. This is good practice, because it protects against cross-protocol attacks even when two systems use the same hash. A signature over a hash from one protocol should not be valid in another.

NIST SP 800-185 standardizes derived functions such as cSHAKE, KMAC, TupleHash, and ParallelHash that build domain separation and structured input handling into the construction. When a protocol needs more than a plain hash, these are better choices than inventing a custom scheme.

## Why the round count matters

Keccak-f uses 24 rounds over a 1600-bit state. The number is not arbitrary. Analysis of reduced-round versions shows that diffusion becomes good after a handful of rounds, but security against more subtle distinguishers needs more. The designers chose a generous margin so that future cryptanalysis would not erode it quickly.

This approach contrasts with MD5, whose 64 steps were barely enough. A design with a large margin can absorb improvements in attacks without needing an immediate replacement. It is one reason SHA-3 is considered a robust long-term choice.

Implementers should not reduce the round count for speed. A reduced-round Keccak may still pass simple avalanche tests while failing structural tests. The standard specifies 24 rounds, and interoperability requires exactly that.

## FIPS 202 and Keccak terminology

The names in this area are easy to confuse. Keccak is the algorithm family designed by Bertoni, Daemen, Peeters, and Van Assche. The SHA-3 competition selected Keccak, and FIPS 202 specifies a version with particular padding and domain-separation bits.

Many libraries offer both `keccak256` and `sha3_256`. They use the same permutation but different padding, so their digests differ. Ethereum uses the pre-standard Keccak-256 variant, which is why its addresses cannot be verified with `hashlib.sha3_256`.

When a specification says SHA-3, use the FIPS 202 function. When it says Keccak, check which padding convention is intended. Mixing them produces a digest that looks correct but fails verification.

## Summary of differences from earlier hashes

SHA-3 keeps the security goals of earlier hashes but changes the engine. Instead of a small compression function chained across blocks, it applies a wide permutation to a state whose hidden portion provides the security margin. Instead of publishing the full chaining value, it exposes only the rate portion. Instead of a fixed output, it offers both fixed digests and extendable output.

These changes are structural, not cosmetic. They give SHA-3 resistance to length extension and a different set of assumptions for cryptanalysis. For a reader who has understood the Merkle-Damgård discussion, SHA-3 is best seen as an answer to the weaknesses that construction could not fix.

## References

- [FIPS 202: SHA-3 Standard - Permutation-Based Hash and Extendable-Output Functions](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.202.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [SHA-3 Standard page and errata](https://csrc.nist.gov/pubs/fips/202/final) — National Institute of Standards and Technology, August 2015, updated 2026. Accessed 2026-11-24.
- [Keccak reference](https://keccak.team/keccak.html) — G. Bertoni, J. Daemen, M. Peeters, and G. Van Assche, official project site. Accessed 2026-11-24.
- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [Python hashlib documentation](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation, current. Accessed 2026-11-24.
