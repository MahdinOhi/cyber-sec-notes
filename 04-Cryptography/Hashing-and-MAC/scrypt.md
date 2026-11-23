---
title: scrypt
aliases:
  - scrypt KDF
  - ROMix
tags:
  - cryptography
  - passwords
  - kdf
  - memory-hard
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# scrypt

> [!info]+ Key idea
>
> scrypt is a password-based KDF that deliberately uses large amounts of memory through its ROMix construction. It was one of the first widely deployed memory-hard functions and remains a strong alternative when Argon2id is unavailable.

scrypt was designed by Colin Percival in 2009 for the Tarsnap backup service and was motivated by the growing gap between CPU and attacker hardware. Its central idea is that password guessing should be limited by memory capacity and bandwidth, not just by arithmetic. The algorithm was standardised as RFC 7914 in 2016. [[Memory-Hard-Functions]] explains the general concept; [[Argon2id]] covers the newer function that has largely superseded it.

scrypt is still used in password managers, cryptocurrency key derivation, encrypted backups, and some operating systems. It has no known practical attacks that break its security properties, and it remains a sound choice when a maintained implementation is available.

## Design overview

scrypt combines three building blocks.

PBKDF2-HMAC-SHA256 is used twice: once to produce an initial pseudorandom vector and once to produce the final derived key.

Salsa20/8, a reduced-round version of the Salsa20 stream cipher, provides the mixing function. Using eight rounds rather than the full twenty makes each mixing step cheap while still being adequate for this purpose.

ROMix (Random Access Machine Mix) is the memory-hard core. It fills a large array with pseudorandom blocks, then repeatedly reads a pseudorandomly chosen block, updates it, and writes it back. The access pattern is data-independent in the sense needed for side-channel resistance on the memory indices, but the values written depend on previous blocks, so an attacker cannot skip the work without storing the array.

## Inputs and parameters

scrypt takes the password $P$, a salt $S$, and three cost parameters.

$N$ is the CPU and memory cost. It must be a power of two greater than 1.

$r$ is the block size parameter. Larger $r$ increases memory and the granularity of mixing. The common value is 8.

$p$ is the parallelisation parameter. It controls how many independent ROMix instances are run and then combined.

The derived key length is usually denoted $\text{dkLen}$.

Memory usage is approximately:

$$
M_{\text{scrypt}} \approx 128 \cdot N \cdot r \ \text{bytes}
$$

where the factor 128 comes from the size of each Salsa20/8 block group in bytes. With $N=2^{17}$, $r=8$, $p=1$, memory is $128 \cdot 131072 \cdot 8 = 134{,}217{,}728$ bytes, or 128 MiB.

The time cost is roughly proportional to $N \cdot r \cdot p$ Salsa20/8 core operations.

### Parameter example

Take $N = 2^{14} = 16384$, $r = 8$, $p = 1$. Then:

$$
M = 128 \cdot 16384 \cdot 8 = 16{,}777{,}216 \ \text{bytes} = 16 \ \text{MiB}
$$

This is a small example suitable for a constrained device but below current OWASP minimum guidance for general password storage. A stronger setting is $N=2^{17}$, $r=8$, $p=1$ at 128 MiB. [[Work-Factors]] lists several alternative combinations that provide similar defence with different memory and parallelism trade-offs.

## The ROMix procedure

For parameters $N$ and $r$, ROMix operates on a block $X$ of $128r$ bytes.

1. Allocate an array $V$ of $N$ blocks, each $128r$ bytes.
2. Set $V[0] = X$.
3. For $i = 1$ to $N-1$, set $V[i] = \operatorname{Salsa20/8}(V[i-1])$. This fills the memory with a pseudorandom chain.
4. For $i = 0$ to $N-1$, compute $j = \operatorname{Integerify}(X) \bmod N$, set $X = X \oplus V[j]$, then $X = \operatorname{Salsa20/8}(X)$.

The function $\operatorname{Integerify}$ interprets the first 64 bytes of $X$ as a little-endian integer, which determines the next index to read. The second loop makes $N$ pseudorandom reads from the large array, so an attacker who does not store the array must recompute large parts of it.

With $p > 1$, $p$ such ROMix computations run on different intermediate values derived from the password and salt, and their outputs are concatenated before the final PBKDF2 step.

## Security properties

scrypt's security argument is based on the cost of the memory accesses. The best-known time-memory trade-offs require an attacker to store a fraction of the array and recompute missing entries, which increases time. The design is therefore more resistant to GPU and ASIC attacks than PBKDF2.

The output is pseudorandom and its length is controllable. The salt must be unique per user. The work factors are stored with the hash so verification can reproduce the computation.

A practical limit is memory capacity on the defender's side. At 128 MiB per hash, only a limited number of concurrent logins can be served without exhausting RAM. Choosing $p>1$ with a smaller $N$ can trade memory for CPU, but OWASP notes that increasing parallelism is not simply equivalent to more memory; the alternatives listed in [[Work-Factors]] are calibrated combinations.

scrypt is not officially a FIPS-approved function, which is one reason regulated environments sometimes choose PBKDF2 instead.

## Implementation in Python

Python's `hashlib.scrypt` provides a standard-library implementation backed by OpenSSL.

```python
# Objective: derive and verify a password hash with scrypt.
# Dependencies: Python 3.11+ with OpenSSL support.
# Parameters reflect current OWASP guidance; benchmark before production use.

import hashlib
import hmac
import os

password = b"correct horse battery staple"
salt = os.urandom(16)

N = 2 ** 17      # 131072
r = 8
p = 1
dklen = 32
maxmem = 200 * 1024 * 1024   # OpenSSL default is often 32 MiB, too low here

derived = hashlib.scrypt(
    password, salt=salt, n=N, r=r, p=p, dklen=dklen, maxmem=maxmem
)
print(derived.hex())

candidate = b"correct horse battery staple"
check = hashlib.scrypt(candidate, salt=salt, n=N, r=r, p=p,
                       dklen=dklen, maxmem=maxmem)
print(hmac.compare_digest(derived, check))   # True
```

The `maxmem` argument matters: OpenSSL's default memory cap is commonly 32 MiB, which is below the 128 MiB required by $N=2^{17}$, $r=8$. Without raising it, the call raises a `ValueError`. This is one of the most common errors when moving from toy parameters to real ones.

The `cryptography` package also exposes scrypt through its KDF interface:

```python
from cryptography.hazmat.primitives.kdf.scrypt import Scrypt

kdf = Scrypt(salt=salt, length=32, n=2**17, r=8, p=1)
key = kdf.derive(password)
```

`cryptography` manages the OpenSSL memory limit internally, which makes it less error-prone for this parameter set. Verify with `kdf.verify(password, key)`, which raises on mismatch.

The printed derived value depends on the random salt, so do not assert a fixed expected output. Validate against RFC 7914 vectors if implementing a wrapper, and always test both correct and incorrect passwords.

## Common errors

Using a non-power-of-two $N$ causes an immediate error. Choosing $N$ and $r$ whose product requires more memory than the platform allows causes failure or, worse, swapping that destroys performance and security assumptions.

Forgetting to store the parameters alongside the hash makes verification impossible after a policy change. Store $N$, $r$, $p$, the salt, and the hash as one record.

Reusing a salt across users defeats the purpose. Generate a fresh 16-byte salt from `os.urandom` or `secrets.token_bytes` for every password.

Using scrypt as a general-purpose fast KDF for high-entropy secrets is unnecessary work. [[HKDF]] is designed for that case.

## scrypt versus Argon2

Both are memory-hard and both are suitable for password storage. Argon2 has several advantages: it is the winner of an open competition, is standardised in RFC 9106 with explicit parameter recommendations, supports three variants with different side-channel properties, and tends to use memory more efficiently. Argon2id also gives better resistance to certain trade-off attacks.

scrypt is older, simpler in structure, and widely available. It remains a reasonable choice where Argon2 libraries are unavailable or where compatibility with existing systems matters. OWASP's guidance is explicit: Argon2id first, scrypt when Argon2id is not available.

## Summary

scrypt is a memory-hard password KDF standardised in RFC 7914. It fills a large array with Salsa20/8 outputs and then makes repeated pseudorandom reads through ROMix, forcing an attacker to pay memory and bandwidth costs per guess. Memory use is about $128Nr$ bytes. Python supports it through `hashlib.scrypt` and the `cryptography` package, with attention needed to the OpenSSL memory cap. Use Argon2id where available and scrypt as a strong alternative.

## Salsa20/8 and BlockMix

Salsa20 is a stream cipher built around a quarter-round function that mixes four 32-bit words using addition, XOR, and rotation. The full cipher uses 20 rounds; scrypt uses eight, written Salsa20/8. Reducing the round count is acceptable here because the output is not used directly as a keystream but as pseudorandom data inside ROMix.

BlockMix is the transformation applied to a $128r$-byte block. It splits the block into $2r$ 64-byte chunks, applies Salsa20/8 to each, and recombines them in a specific order: the odd-indexed results form the first half and the even-indexed results the second half. This reordering is important for the security analysis and is a common source of implementation mistakes.

The array $V$ in ROMix holds $N$ such blocks. Each entry is $128r$ bytes, which gives the memory formula $128Nr$. The final PBKDF2 step then produces the derived key from the mixed block.

## Parameter trade-offs in practice

Increasing $N$ raises both memory and time linearly. Increasing $r$ raises memory linearly but makes each Salsa20/8 call operate on more data, which increases time as well. Increasing $p$ creates more independent ROMix instances; it raises time roughly linearly but does not multiply the memory of a single instance, though total memory grows with $p$.

OWASP's alternative settings illustrate the trade-off. A setting of $N=2^{17}$, $r=8$, $p=1$ uses 128 MiB. A setting of $N=2^{13}$, $r=8$, $p=10$ uses 8 MiB but requires ten sequential ROMix instances. The total work is comparable, but the memory profile is very different. Choose based on the deployment's memory and latency constraints, and benchmark both.

A very large $r$ can improve bandwidth hardness on some hardware but may reduce the number of independent memory accesses. Most deployments keep $r=8$ and vary $N$ and $p$.

## A second implementation path

The `cryptography` package's `Scrypt.verify` method avoids manual comparison:

```python
from cryptography.hazmat.primitives.kdf.scrypt import Scrypt

kdf = Scrypt(salt=salt, length=32, n=2**17, r=8, p=1)
key = kdf.derive(password)
kdf.verify(password, key)     # returns None on success, raises on failure
```

This is preferable to recomputing and comparing manually, because the library handles the verification path. The parameters must be stored alongside the key or hash for later verification, typically in an encoded string. [[Password-Storage-Design]] describes that format.

If `hashlib.scrypt` is used instead, remember that the `maxmem` cap is a frequent source of failures at realistic parameters. Set it above the computed $128Nr$ requirement with some headroom.

## Memory allocation failure and swapping

A scrypt call with a large $N$ and $r$ attempts to allocate a large contiguous workspace. If the operating system cannot satisfy it, the call fails with an error. If the system does satisfy it by swapping to disk, performance collapses and the security assumption of fast random access is broken. Never allow a password hashing workspace to swap. Use container memory limits, disable swap on systems that handle authentication, and benchmark under the same constraints as production.

An attacker who can trigger many simultaneous scrypt operations can exhaust memory even when each individual call succeeds. Bound concurrency with a semaphore and rate-limit login attempts. This operational risk is shared with Argon2 and is discussed in [[Work-Factors]].

## Why scrypt remains relevant

Argon2 is the stronger modern design, but scrypt has advantages. It has been deployed for over fifteen years, is supported by OpenSSL and most language runtimes, and has a simple parameter model. Some standards and products mandate it. It is also easier to reason about for environments that need a single memory-hard option without choosing among variants.

There is no known practical attack that breaks scrypt when parameters are chosen correctly. Its trade-off resistance is somewhat weaker than Argon2's, but the difference is modest compared with the gap between either and PBKDF2. Choosing scrypt because Argon2 is unavailable is a sound engineering decision, not a security compromise that should cause alarm.

## A worked parameter table

The following table makes the memory cost concrete for $r=8$.

| N | $128Nr$ | Human-readable | Typical use |
|---|---|---|---|
| $2^{10}$ | 1,048,576 bytes | 1 MiB | Testing only |
| $2^{14}$ | 16,777,216 bytes | 16 MiB | Constrained devices, below current guidance |
| $2^{15}$ | 33,554,432 bytes | 32 MiB | Older recommendation |
| $2^{16}$ | 67,108,864 bytes | 64 MiB | OWASP alternative with p=2 |
| $2^{17}$ | 134,217,728 bytes | 128 MiB | OWASP minimum with p=1 |

The equation $128Nr$ is worth remembering because it lets you predict whether a parameter set will fit in a container before running it. Note that $N$ must be a power of two, and $r$ and $p$ must be positive integers. RFC 7914 also requires $p \le (2^{32}-1)/(128r)$ and bounds on $N$ relative to the hash output size. Libraries check these constraints.

## ROMix structure in pseudocode

The following pseudocode is educational, not a production implementation. It shows why the memory array is necessary.

```text
V = array of N blocks, each 128*r bytes
X = input block of 128*r bytes
V[0] = X
for i = 1 to N-1:
    V[i] = BlockMix_salsa8(V[i-1])
for i = 0 to N-1:
    j = Integerify(X) mod N
    X = X XOR V[j]
    X = BlockMix_salsa8(X)
return X
```

An attacker who does not store $V$ must recompute $V[j]$ from the beginning for each of the $N$ iterations, which costs far more than storing it. This is the essence of the memory-hard argument. The function `Integerify` reads a 64-bit little-endian value from the first 8 bytes of the last 64-byte chunk of the block, so the next index depends on the evolving state.

With $p>1$, the input is split into $p$ streams, ROMix runs on each, and the results are concatenated before the final PBKDF2 step. The streams are independent, which allows parallel implementations, but total memory grows with $p$ if all streams are kept alive.

## Origin and adoption

scrypt was created by Colin Percival for the Tarsnap backup service and presented at BSDCan in 2009. Its motivation was that existing KDFs were becoming cheap on custom hardware while memory remained expensive. RFC 7914 standardised it in 2016. It was used in early cryptocurrency systems, in the LUKS disk-encryption ecosystem, and in several password managers.

Its adoption declined after Argon2 won the Password Hashing Competition in 2015 and was standardised in 2021, but scrypt remains a perfectly respectable choice where Argon2 is unavailable or where compatibility with existing systems matters. OWASP ranks it immediately after Argon2id. [[Memory-Hard-Functions]] compares the two designs.

## References

- [RFC 7914: The scrypt Password-Based Key Derivation Function](https://www.rfc-editor.org/rfc/rfc7914) — C. Percival, S. Josefsson, IETF, August 2016. Accessed 2026-11-24.
- [Stronger Key Derivation via Sequential Memory-Hard Functions](https://www.tarsnap.com/scrypt/scrypt.pdf) — C. Percival, BSDCan 2009, 2009. Accessed 2026-11-24.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-24.
- [Python `hashlib.scrypt` documentation](https://docs.python.org/3/library/hashlib.html#hashlib.scrypt) — Python Software Foundation, current. Accessed 2026-11-24.
- [Python `cryptography` Scrypt documentation](https://cryptography.io/en/latest/hazmat/primitives/key-derivation-functions/#scrypt) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — A. Biryukov et al., IETF, September 2021. Accessed 2026-11-24.
