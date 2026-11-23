---
title: SHA-2
aliases:
  - Secure Hash Algorithm 2
  - SHA-2 Family
tags:
  - cryptography
  - hashing
  - algorithm
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# SHA-2

> [!info]+ Key idea
>
> SHA-2 is a family of Merkle-Damgård hashes specified in FIPS 180-4. Its compression functions use a message schedule and dozens of rounds of bitwise mixing driven by constants derived from prime numbers. SHA-2 remains a recommended standard, with SHA-256 providing about 128 bits of collision security.

## History and family members

NIST introduced SHA-2 in FIPS 180-2 in 2002, after SHA-1's theoretical weaknesses were becoming clear. The original family contained SHA-256, SHA-384, and SHA-512. FIPS 180-4 added SHA-224 in 2008 and published SHA-512/224 and SHA-512/256 with different initialization values.

The six members are:

- SHA-224, a 224-bit output based on 32-bit words.
- SHA-256, a 256-bit output based on 32-bit words.
- SHA-384, a 384-bit output based on 64-bit words.
- SHA-512, a 512-bit output based on 64-bit words.
- SHA-512/224, a 224-bit output based on SHA-512 with a different IV.
- SHA-512/256, a 256-bit output based on SHA-512 with a different IV.

All six use the Merkle-Damgård construction described in [[Merkle-Damgard-Construction]] and the padding rule described in [[Padding-in-Hash-Functions]]. They differ in word size, number of rounds, block size, constants, and output length. The variant-by-variant comparison is in [[SHA-2-Variants]].

SHA-2 was designed by the NSA and has withstood two decades of cryptanalysis. No practical collision or preimage attack on any full-round member is known. It is approved for federal use and is the most widely deployed hash family today.

## Design parameters

The two main "widths" of the family are SHA-256 and SHA-512.

| Parameter | SHA-256 | SHA-512 |
|---|---|---|
| Output and state | 256 bits | 512 bits |
| Word size | 32 bits | 64 bits |
| Block size | 512 bits | 1024 bits |
| Rounds | 64 | 80 |
| Message schedule words | 64 | 80 |
| Length field | 64 bits | 128 bits |
| Working variables | a through h | a through h |

The 32-bit variants use rotations and shifts appropriate to 32-bit words; the 64-bit variants use larger rotation constants. Their structures are otherwise nearly identical, which makes them a convenient pair to study.

## The message schedule

Before the compression function runs, one message block is expanded into a schedule of words.

For SHA-256, a 512-bit block is parsed as sixteen 32-bit big-endian words $W_0$ through $W_{15}$. The remaining words are computed as:

\[
W_t = \sigma_1(W_{t-2}) + W_{t-7} + \sigma_0(W_{t-15}) + W_{t-16}
\quad \text{for } 16 \le t \le 63
\]

with all additions modulo $2^{32}$. The small functions are:

\[
\sigma_0(x) = \text{ROTR}^7(x) \oplus \text{ROTR}^{18}(x) \oplus \text{SHR}^3(x)
\]
\[
\sigma_1(x) = \text{ROTR}^{17}(x) \oplus \text{ROTR}^{19}(x) \oplus \text{SHR}^{10}(x)
\]

Here $\text{ROTR}^k$ is a right rotation by $k$ bits and $\text{SHR}^k$ is a right shift by $k$ bits. Rotation preserves all bits, while shifting discards high bits; combining both gives good diffusion.

SHA-512 uses 80 words and the analogous recurrence:

\[
W_t = \sigma_1(W_{t-2}) + W_{t-7} + \sigma_0(W_{t-15}) + W_{t-16}
\]

with 64-bit words and rotations of 1, 8, and 7 for $\sigma_0$, and 19, 61, and 6 for $\sigma_1$.

The message schedule makes every round depend on a mixture of many message words. This is a major difference from SHA-1's simple XOR-and-rotate schedule, which contributed to SHA-1's downfall.

## The constants

SHA-256 uses 64 constants $K_0$ through $K_{63}$. Each is the first 32 bits of the fractional part of the cube root of one of the first 64 prime numbers. For example, the cube root of 2 begins 1.259921..., and the first 32 bits of the fractional part give `0x428a2f98`, the first constant.

The eight initial hash values are the first 32 bits of the fractional parts of the square roots of the first eight primes: 2, 3, 5, 7, 11, 13, 17, and 19. This gives:

\[
H_0^{(0)} = \texttt{0x6a09e667}, \quad H_1^{(0)} = \texttt{0xbb67ae85}, \quad \ldots
\]

SHA-512 uses the same idea with 64-bit fractions: the constants come from cube roots of the first 80 primes, and the initial values from square roots of the first eight primes.

These constants have no secret meaning. They provide fixed, publicly verifiable values that are "nothing up my sleeve" numbers: difficult for a designer to tune in a way that creates a hidden weakness. Their irrational origins make them effectively random while remaining reproducible by anyone.

## The compression function

The compression function takes the current 256-bit chaining value and one 512-bit block. It initializes eight working variables $a$ through $h$ from the chaining value, then runs 64 rounds.

Each round computes:

\[
T_1 = h + \Sigma_1(e) + \text{Ch}(e,f,g) + K_t + W_t
\]
\[
T_2 = \Sigma_0(a) + \text{Maj}(a,b,c)
\]

and then updates:

\[
h = g,\quad g = f,\quad f = e,\quad e = d + T_1,\quad
d = c,\quad c = b,\quad b = a,\quad a = T_1 + T_2
\]

All operations are modulo $2^{32}$. The large functions are:

\[
\Sigma_0(x) = \text{ROTR}^2(x) \oplus \text{ROTR}^{13}(x) \oplus \text{ROTR}^{22}(x)
\]
\[
\Sigma_1(x) = \text{ROTR}^6(x) \oplus \text{ROTR}^{11}(x) \oplus \text{ROTR}^{25}(x)
\]

The choose and majority functions work bit by bit:

\[
\text{Ch}(e,f,g) = (e \land f) \oplus (\neg e \land g)
\]
\[
\text{Maj}(a,b,c) = (a \land b) \oplus (a \land c) \oplus (b \land c)
\]

Ch selects a bit from $f$ or $g$ depending on the corresponding bit of $e$. Maj outputs the bit that appears in at least two of its three inputs. Together they provide nonlinearity that resists linear cryptanalysis.

SHA-512 uses the same round structure with 64-bit words. Its large rotations are 28, 34, and 39 for $\Sigma_0$, and 14, 18, and 41 for $\Sigma_1$.

After all rounds, the working variables are added to the incoming chaining value:

\[
H_i \leftarrow H_i + h_i
\]

This addition is the compression step that produces the next chaining value. The diagram shows one round.

```mermaid
flowchart TD
    A["Working variables a through h"] --> T1["Compute T1 with Sigma1, Ch, K and W"]
    A --> T2["Compute T2 with Sigma0 and Maj"]
    T1 --> UPD["Shift registers and update a and e"]
    T2 --> UPD
    UPD --> NEXT["Next round with new W and K"]
    NEXT --> ADD["After all rounds add to chaining value"]
```

## Complete hashing flow

Putting the pieces together, hashing a message with SHA-256 proceeds as follows.

1. Pad the message according to the MD rule, appending a `0x80` byte, zeros, and a 64-bit big-endian length.
2. Split the padded message into 512-bit blocks.
3. Initialize the eight hash words from the fixed square-root constants.
4. For each block, build the 64-word message schedule, run 64 compression rounds, and add the result to the chaining value.
5. Concatenate the eight 32-bit words in big-endian order to form the 32-byte digest.

The same flow with 64-bit words and 80 rounds gives SHA-512.

## Security properties

For SHA-256, the ideal bounds are about $2^{256}$ preimage work and $2^{128}$ collision work. For SHA-512 the corresponding figures are $2^{512}$ and $2^{256}$. No published attack comes close to these for full-round versions.

SHA-2 does inherit the structural issues of Merkle-Damgård, notably length extension. This does not make the hash broken, but it affects how it must be used. HMAC-SHA256 has a security proof that does not depend on collision resistance in the same way and is the correct choice for message authentication.

Chosen-prefix collisions on SHA-2 are not known. The attacks that destroyed MD5 and SHA-1 exploited weaknesses in their compression functions and message schedules, not the Merkle-Damgård framework alone.

Quantum computers would reduce preimage work to about $2^{128}$ for SHA-256 by Grover's algorithm and collision work to about $2^{85}$ by quantum collision algorithms, as discussed in [[Hash-Length-and-Security]]. SHA-512 retains a larger margin.

## Official test vectors

FIPS 180-4 and related standards define examples. The following were verified with Python 3.11:

```text
SHA-224("abc")      = 23097d223405d8228642a477bda255b32aadbce4bda0b3f7e36c9da7
SHA-256("abc")      = ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
SHA-384("abc")      = cb00753f45a35e8bb5a03d699ac65007272c32ab0eded1631a8b605a43ff5bed8086072ba1e7cc2358baeca134c825a7
SHA-512("abc")      = ddaf35a193617abacc417349ae20413112e6fa4e89a97ea20a9eeee64b55d39a2192992a274fc1a836ba3c23a3feebbd454d4423643ce80e2a9ac94fa54ca49f
SHA-512/224("abc")  = 4634270f707b6a54daae7530460842e20e37ed265ceee9a43e8924aa
SHA-512/256("abc")  = 53048e2681941ef99b2e29b76b4c7dabe4c2d0c634fc6d46e0e2f13107e7af23
```

SHA-256 of the empty string is `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`, another commonly used check value.

## Python examples

All six variants are available in `hashlib` on a standard Python 3.11 build.

```python
import hashlib

msg = b"abc"
names = ("sha224", "sha256", "sha384", "sha512", "sha512_224", "sha512_256")

for name in names:
    h = hashlib.new(name, msg)
    print(f"{name:12s} {len(h.digest()) * 8:3d} bits  {h.hexdigest()}")
```

Objective: compute all six SHA-2 variants and confirm their output lengths. Dependencies: Python 3.11, standard library. `hashlib.new` selects the algorithm by name; `digest()` gives raw bytes and `hexdigest()` gives printable hexadecimal.

Verified output:

```text
sha224       224 bits  23097d223405d8228642a477bda255b32aadbce4bda0b3f7e36c9da7
sha256       256 bits  ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
sha384       384 bits  cb00753f45a35e8bb5a03d699ac65007272c32ab0eded1631a8b605a43ff5bed8086072ba1e7cc2358baeca134c825a7
sha512       512 bits  ddaf35a193617abacc417349ae20413112e6fa4e89a97ea20a9eeee64b55d39a2192992a274fc1a836ba3c23a3feebbd454d4423643ce80e2a9ac94fa54ca49f
sha512_224   224 bits  4634270f707b6a54daae7530460842e20e37ed265ceee9a43e8924aa
sha512_256   256 bits  53048e2681941ef99b2e29b76b4c7dabe4c2d0c634fc6d46e0e2f13107e7af23
```

For large files, use incremental updates:

```python
import hashlib

h = hashlib.sha256()
with open("large_file.bin", "rb") as f:
    for chunk in iter(lambda: f.read(65536), b""):
        h.update(chunk)
print(h.hexdigest())
```

Each update continues the same computation, so memory use stays constant.

For authentication, prefer HMAC:

```python
import hashlib
import hmac

tag = hmac.new(b"secret-key", b"important message", hashlib.sha256).hexdigest()
print(tag)
```

The key must be generated with a secure random source such as `secrets.token_bytes(32)`, not a password or a hardcoded string. The example uses a literal only to keep the output deterministic for illustration.

## Implementation pitfalls

Endianness is the classic mistake. SHA-256 parses message words as big-endian and emits the final digest in big-endian order. MD5 used little-endian. Mixing them produces wrong results silently.

Padding boundaries at 55 and 56 bytes must be handled correctly, as shown in [[Padding-in-Hash-Functions]].

Message schedule words must be computed modulo $2^{32}$ for SHA-256 and modulo $2^{64}$ for SHA-512. In Python, mask with `& 0xffffffff` or `& 0xffffffffffffffff`.

Rotation is not the same as shifting. Rotations wrap bits around; shifts discard them.

Never implement a custom hash for production. The from-scratch exercises in a lab are for learning only. Use `hashlib`, OpenSSL, or a maintained library.

## Where SHA-2 is used

TLS 1.3 uses SHA-256 or SHA-384 in its handshake hashes and HMAC constructions. IPsec, SSH, PGP, code signing, and certificate transparency logs rely heavily on SHA-256. Bitcoin uses double SHA-256 for proof of work and transaction identifiers. Many password derivation functions, including PBKDF2-HMAC-SHA256, use SHA-2 internally.

SHA-512 is common where 64-bit performance matters or where a larger security margin is desirable. SHA-512/256 gives 256-bit output with SHA-512's internal structure.

## Common mistakes

Assuming SHA-2 means only SHA-256. There are six members with different IVs and security levels.

Using plain SHA-256 as a MAC. Use HMAC-SHA256.

Assuming SHA-2 is vulnerable to length extension in every context. The vulnerability is real for secret-prefix constructions, but HMAC and most well-designed protocols are unaffected.

Confusing SHA-2 with SHA-3. They are different constructions with different internal designs.

Using SHA-224 for new systems when 256-bit output is available at negligible cost.

## Summary

SHA-2 is the workhorse hash family of modern cryptography. SHA-256 uses a 512-bit block, a 64-word message schedule, and 64 rounds whose constants come from cube roots of primes; SHA-512 uses 64-bit words, 1024-bit blocks, and 80 rounds. No practical attack breaks the full algorithms, so SHA-2 remains recommended. Its Merkle-Damgård structure still requires HMAC rather than secret-prefix hashing for authentication.

## A symbolic round walkthrough

The round equations are compact, but it helps to trace the data flow symbolically.

Start with eight working words $a, b, c, d, e, f, g, h$. In each round, compute two temporary values. The first, $T_1$, combines the current $h$ with a rotated and mixed version of $e$, the choose function of $e$, $f$, and $g$, the round constant $K_t$, and the schedule word $W_t$. The second, $T_2$, combines a rotated and mixed version of $a$ with the majority function of $a$, $b$, and $c$.

Then shift the register: $h$ takes the old $g$, $g$ the old $f$, and so on down to $b$, which takes the old $a$. The word $e$ becomes the old $d$ plus $T_1$, and $a$ becomes $T_1 + T_2$.

This structure means that each round depends on many earlier values. The choose function lets bits of $e$ select between bits of $f$ and $g$, which is strongly nonlinear. The majority function outputs a bit only when at least two of its three inputs agree, which is also nonlinear. Rotations move high bits into low positions before additions, so carries spread information.

After all 64 rounds, the working words are added back to the original chaining value. This feed-forward is essential: without it, the compression function could be inverted by running the rounds backward from a chosen output.

## Where the constants come from

The constants are often described as "nothing up my sleeve" numbers. For SHA-256, take the first 64 prime numbers and compute their cube roots. Discard the integer part and take the first 32 bits of the fractional part as a hexadecimal word. The first prime is 2, whose cube root is about 1.2599; the fraction 0.2599 in binary begins with bits that give `0x428a2f98`.

The eight initial values come from square roots of the first eight primes in the same way. The square root of 2 is about 1.4142; the fractional part gives `0x6a09e667`.

This method has no cryptographic magic. Its value is procedural: anyone can recompute the constants with a calculator, so a designer could not have chosen them to create a hidden weakness. Random-looking constants generated by a secret process would be much less trustworthy.

SHA-512 repeats the method with 64-bit fractions from the cube roots of the first 80 primes and the square roots of the first eight primes.

## SHA-512 differences and 64-bit performance

SHA-512 uses 64-bit words, 80 rounds, and 1024-bit blocks. Its constants and initial values are 64 bits wide. The rotation amounts are larger, reflecting the wider words: 28, 34, and 39 for the large Sigma functions, and 14, 18, and 41 for the other.

On a 64-bit processor, SHA-512 often runs faster than SHA-256 despite doing more work per block, because it consumes twice as much data per block and its word operations map directly to machine instructions. On 32-bit processors the opposite is true, because each 64-bit addition must be assembled from two 32-bit operations with carries.

The length field also grows from 64 bits to 128 bits. This has no practical security effect for real messages; it simply reflects the larger word size and allows astronomically long inputs.

SHA-384, SHA-512/224, and SHA-512/256 reuse the SHA-512 engine with different initial values and truncated outputs. Because the underlying engine is the same, their per-byte speed is essentially identical to SHA-512. See [[SHA-2-Variants]].

## References

- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [RFC 6234: US Secure Hash Algorithms (SHA and SHA-based HMAC and HKDF)](https://www.rfc-editor.org/rfc/rfc6234) — D. Eastlake 3rd and T. Hansen, IETF, May 2011. Accessed 2026-11-24.
- [RFC 2104: HMAC - Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — H. Krawczyk, M. Bellare, and R. Canetti, IETF, February 1997. Accessed 2026-11-24.
- [NIST Retires SHA-1 Cryptographic Algorithm](https://www.nist.gov/news-events/news/2022/12/nist-retires-sha-1-cryptographic-algorithm) — National Institute of Standards and Technology, December 15 2022. Accessed 2026-11-24.
- [Python hashlib documentation](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation, current. Accessed 2026-11-24.
