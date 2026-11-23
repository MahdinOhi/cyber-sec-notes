---
title: Argon2
aliases:
  - Argon2 memory-hard function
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

# Argon2

> [!info]+ Key idea
>
> Argon2 is a memory-hard password hashing function standardised in RFC 9106. It fills a matrix of 1 KiB blocks using a BLAKE2b-based compression function, with three variants that differ in how they choose memory addresses. Argon2id is the recommended variant for password storage.

Argon2 was designed by Alex Biryukov, Daniel Dinu, and Dmitry Khovratovich and won the 2015 Password Hashing Competition. It was published as RFC 9106 in September 2021 by the IRTF Crypto Forum Research Group. The RFC describes version 1.3 of the algorithm and corresponds to the reference implementation used in most libraries.

The function is designed to maximise memory filling and make effective use of multiple cores while resisting time-memory trade-off attacks. It has three variants: Argon2d, Argon2i, and Argon2id. RFC 9106 requires implementations to support Argon2id and states that it is the recommended choice for password hashing. This note explains the algorithm internals; [[Argon2id]] focuses on variant selection and deployment.

## Inputs and outputs

RFC 9106 Section 3.1 defines the following inputs.

The message $P$ is the password, at most $2^{32}-1$ bytes.

The nonce $S$ is the salt, at most $2^{32}-1$ bytes, with 16 bytes recommended and uniqueness required for each password.

The degree of parallelism $p$ is an integer from 1 to $2^{24}-1$. It sets the number of independent lanes.

The tag length $T$ is an integer number of bytes from 4 upward.

The memory size $m$ is an integer number of kibibytes from $8p$ upward.

The number of passes $t$ is an integer from 1 upward.

The version $v$ must be the single byte 0x13, which is decimal 19.

The optional secret value $K$ and associated data $X$ allow extra inputs, each up to $2^{32}-1$ bytes.

The type $y$ is 0 for Argon2d, 1 for Argon2i, and 2 for Argon2id.

The output, called the tag, is $T$ bytes long.

## Algorithm overview

Argon2 is a mode of operation over a fixed-input-length compression function $G$ and uses BLAKE2b as its internal hash. The operation has seven steps.

First, compute the initial 64-byte value $H_0$:

$$
H_0 = H^{64}\bigl(\operatorname{LE32}(p) \parallel \operatorname{LE32}(T) \parallel \operatorname{LE32}(m) \parallel \operatorname{LE32}(t) \parallel \operatorname{LE32}(v) \parallel \operatorname{LE32}(y) \parallel \operatorname{LE32}(|P|) \parallel P \parallel \operatorname{LE32}(|S|) \parallel S \parallel \operatorname{LE32}(|K|) \parallel K \parallel \operatorname{LE32}(|X|) \parallel X\bigr)
$$

Here $H^{64}$ is BLAKE2b with a 64-byte output, $\operatorname{LE32}$ encodes a 32-bit integer in little-endian byte order, and $|P|$ denotes the byte length. Including all parameters in $H_0$ means that changing any of them changes the entire computation, which prevents parameter-confusion attacks.

Second, allocate the memory. The actual number of 1 KiB blocks is:

$$
m' = 4p \cdot \left\lfloor \frac{m}{4p} \right\rfloor
$$

The memory is viewed as a matrix $B[i][j]$ with $p$ rows called lanes and $q=m'/p$ columns.

Third, compute the first two blocks of each lane:

$$
B[i][0] = H'^{1024}\bigl(H_0 \parallel \operatorname{LE32}(0) \parallel \operatorname{LE32}(i)\bigr)
$$

$$
B[i][1] = H'^{1024}\bigl(H_0 \parallel \operatorname{LE32}(1) \parallel \operatorname{LE32}(i)\bigr)
$$

where $H'^{1024}$ is a variable-length hash built from BLAKE2b that produces 1024 bytes.

Fourth, fill the remaining blocks. For all lanes $i$ and columns $j$ from 2 to $q-1$:

$$
B[i][j] = G\bigl(B[i][j-1],\ B[l][z]\bigr)
$$

The reference block $B[l][z]$ is selected by an indexing rule that depends on the Argon2 variant. The computation must proceed slicewise: all blocks in slice 0 are computed for every lane before slice 1, and so on. There are four slices.

Fifth, if $t>1$, repeat the pass. On later passes, the newly computed value is XORed with the old one:

$$
B[i][j] = G\bigl(B[i][j-1],\ B[l][z]\bigr) \oplus B[i][j]
$$

Sixth, compute the final block by XORing the last column across all lanes:

$$
C = B[0][q-1] \oplus B[1][q-1] \oplus \cdots \oplus B[p-1][q-1]
$$

Seventh, produce the tag:

$$
\text{tag} = H'^{T}(C)
$$

```mermaid
flowchart TD
    IN["Password P, salt S, parameters m t p and type y"] --> H0["Compute H0 with BLAKE2b over all inputs and lengths"]
    H0 --> ALLOC["Allocate m prime blocks in p lanes and 4 slices"]
    ALLOC --> INIT["Fill first two blocks of each lane with H prime"]
    INIT --> FILL["Fill remaining blocks with compression function G"]
    FILL --> IDX["Reference block index depends on variant d i or id"]
    FILL --> PASS{"More passes than one?"}
    PASS -->|yes| XORPASS["Repeat pass and XOR old block values"]
    PASS -->|no| FINAL["XOR last column across all lanes to get C"]
    XORPASS --> FINAL
    FINAL --> TAG["Compute tag as H prime of C"]
```

The diagram shows the flow from parameters to tag. The memory matrix is the defining feature: every block depends on a previous block and on a reference block, so the computation cannot be done in constant space without recomputation.

## The compression function G

The compression function $G$ takes two 1024-byte inputs $X$ and $Y$ and produces a 1024-byte output. It first computes:

$$
R = X \oplus Y
$$

The 1024 bytes of $R$ are viewed as an 8 by 8 matrix of 16-byte registers. The BLAKE2b-derived permutation $P$ is applied to each row, then to each column, producing $Z$. Finally:

$$
G(X,Y) = Z \oplus R
$$

The permutation $P$ operates on eight 16-byte inputs viewed as a 4 by 4 matrix of 64-bit words and applies eight calls to the mixing function $GB$. The mixing function uses modular addition, XOR, rotation, and 64-bit multiplication:

$$
a = (a + b + 2\cdot\operatorname{trunc}(a)\cdot\operatorname{trunc}(b)) \bmod 2^{64}
$$

$$
d = (d \oplus a) \ggg 32
$$

$$
c = (c + d + 2\cdot\operatorname{trunc}(c)\cdot\operatorname{trunc}(d)) \bmod 2^{64}
$$

$$
b = (b \oplus c) \ggg 24
$$

and then a second round with rotations 16 and 63. Here $\ggg$ denotes right rotation, and $\operatorname{trunc}$ takes the low 32 bits.

The 64-bit multiplications are the main difference from BLAKE2b. They increase circuit depth and therefore the cost of ASIC implementations, while CPUs handle them efficiently through pipelining. This is a deliberate hardware-resistance measure.

## Indexing and the three variants

The reference block index $B[l][z]$ is derived from two 32-bit values $J_1$ and $J_2$.

In Argon2d, $J_1$ and $J_2$ come from the first two 32-bit words of the previous block $B[i][j-1]$. The addresses therefore depend on computed data, which gives strong resistance to trade-off attacks but leaks information through memory access timing.

In Argon2i, $J_1$ and $J_2$ come from a separate pseudorandom sequence derived from the public parameters, the pass number, lane, and slice, processed through the compression function. Addresses are independent of secret data, which protects against cache-timing attacks but allows certain trade-off attacks.

In Argon2id, the rule is: if the pass number is 0 and the slice number is 0 or 1, compute $J_1$ and $J_2$ as in Argon2i; otherwise compute them as in Argon2d. This hybrid gives side-channel protection during the first half of the first pass and strong trade-off resistance for the rest.

The lane index is $l = J_2 \bmod p$, and the column index $z$ is chosen from the set of allowable previously computed blocks using a non-uniform mapping based on $J_1$. For the first pass and first slice, references are restricted to the current lane. RFC 9106 Section 3.4 gives the exact rules.

## Parameter selection in RFC 9106

RFC 9106 Section 4 gives explicit recommendations.

The first recommended option is Argon2id with $t=1$, $p=4$, $m=2^{21}$ KiB (2 GiB), a 128-byte salt, and a 256-bit tag. The RFC calls this a default setting for all environments and states that it is secure against side-channel attacks and maximises adversarial costs on dedicated brute-force hardware.

The second recommended option is Argon2id with $t=3$, $p=4$, $m=2^{16}$ KiB (64 MiB), with the same salt and tag sizes. This is intended for memory-constrained environments.

The RFC also gives application-specific examples: backend server authentication with 8 lanes and 4 GiB at about 0.5 seconds, frontend server authentication with 4 lanes and 1 GiB, and disk encryption key derivation with 4 lanes and 6 GiB at about 3 seconds.

Its selection procedure is: choose Argon2id unless there is a specific reason not to, use $p=4$, determine the maximum affordable memory, determine the maximum affordable time, choose a 128-bit salt (64 bits only under space constraints), choose a 128-bit tag unless longer keys are needed, and then find the largest $t$ that fits the time budget. If $t=1$ already exceeds the budget, reduce $m$.

OWASP's current minimum configurations are lower, such as $m=19456$ KiB, $t=2$, $p=1$. These are floors for web applications rather than contradictions of the RFC. The correct approach is to benchmark on the target hardware and treat both sources as inputs to the decision; see [[Work-Factors]].

## Verified test vector

RFC 9106 Section 5.3 provides an Argon2id test vector, also reproduced in the `argon2-cffi` documentation. With password 32 bytes of 0x01, salt 16 bytes of 0x02, secret 8 bytes of 0x03, associated data 12 bytes of 0x04, memory 32 KiB, passes 3, parallelism 4 lanes, version 19, and tag length 32 bytes, the expected tag is:

```text
0d640df58d78766c08c037a34a8b53c9d01ef0452d75b65eb52520e96b01e659
```

This vector is quoted from the RFC and a maintained library's documentation, not invented. Use it to validate an implementation that exposes the secret and associated-data inputs through a low-level API. The high-level `PasswordHasher` API does not expose those inputs.

## Implementation with argon2-cffi

```python
# Objective: hash and verify with Argon2id using a maintained library.
# Dependencies: pip install argon2-cffi, Python 3.11+
# Parameters shown are illustrative; benchmark and recheck guidance.

from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError, VerificationError
from argon2.profiles import RFC_9106_LOW_MEMORY

ph = PasswordHasher(
    time_cost=RFC_9106_LOW_MEMORY.time_cost,
    memory_cost=RFC_9106_LOW_MEMORY.memory_cost,
    parallelism=RFC_9106_LOW_MEMORY.parallelism,
    hash_len=32,
    salt_len=16,
)

stored = ph.hash("correct horse battery staple")
print(stored)   # PHC string with algorithm, parameters, salt and hash

try:
    ph.verify(stored, "correct horse battery staple")
    needs = ph.check_needs_rehash(stored)
    print("verified, rehash needed:", needs)
except (VerifyMismatchError, VerificationError):
    print("authentication failed")
```

Using the RFC profile constants avoids hard-coding values and keeps the example aligned with the standard. `PasswordHasher.hash` generates a secure random salt and returns a self-contained PHC string. `verify` performs the comparison internally. `check_needs_rehash` supports lazy parameter upgrades.

The printed string is not fixed because the salt is random. Test correctness by verifying the correct password and rejecting a wrong one, and by running the published RFC vector through the low-level API.

Common errors include setting `parallelism` higher than the platform supports, allocating more memory than the container limit, and forgetting that increasing `parallelism` changes the resulting hash and is not simply an iteration multiplier. Recent `argon2-cffi` versions raise `UnsupportedParametersError` when a platform cannot support the requested settings.

## Security analysis

RFC 9106 Section 7.1 states that the collision and preimage resistance of Argon2 match BLAKE2b: about $2^{256}$ work to find a collision and $2^{512}$ for a preimage. KDF security for the keyed form is bounded by the key length and internal state.

Section 7.2 summarises trade-off attacks. The best attack on one-pass Argon2id combines a low-storage attack on the first half of the memory with a ranking attack on the second, reducing the time-area product by about a factor of 2.1. For Argon2id with multiple passes, the best attack is the ranking trade-off attack with a factor of about 1.33. These factors are modest and are the reason RFC 9106's recommendations use generous memory.

Argon2id is resistant to side-channel attacks that observe memory access patterns during the data-independent phase. It does not defend against an attacker who can read process memory directly or who controls the input password.

## Summary

Argon2 is RFC 9106's memory-hard function. It fills a matrix of 1 KiB blocks with a BLAKE2b-derived compression function, uses four slices and p lanes for parallelism, and selects reference blocks differently in its d, i, and id variants. Argon2id is required by the RFC and recommended for passwords. Parameters m, t, and p control memory, passes, and lanes, with the RFC giving a 2 GiB first option and a 64 MiB second option. Use `argon2-cffi`, validate with the RFC test vector, and tune parameters to the deployment.

## Variable-length hash and initial blocks

The function $H'^T$ used for the initial blocks and the final tag is built from BLAKE2b. For an output of at most 64 bytes it is simply BLAKE2b with a length prefix. For longer outputs, it computes a chain of 64-byte values and emits 32-byte chunks from each, with a final shorter value. This construction lets Argon2 produce both the 1024-byte initial blocks and an arbitrary-length tag from one primitive.

The initial blocks are computed from $H_0$ plus a block index and a lane index. Because $H_0$ already commits to the password, salt, and all parameters, changing even one parameter changes every block in the matrix. This is why an attacker cannot precompute part of the computation for a different parameter set.

The compression function fills the matrix slice by slice. Splitting the work into four slices allows lanes to be computed in parallel within a slice, because blocks in the same slice of different lanes never reference each other. That is the source of Argon2's parallelism.

## Password versus secret input

RFC 9106 distinguishes the message $P$, which is the password in password hashing, from the optional secret value $K$. The secret value is intended for settings where an application has an additional server-side secret, conceptually similar to a pepper. It is included in $H_0$ and therefore affects the whole computation. [[Pepper]] explains how to use a server-side secret in practice and notes that the common high-level APIs do not expose this input directly.

Associated data $X$ is another optional input. It can carry context such as a user identifier or protocol version, binding the hash to that context. Because it is included in $H_0$, changing the associated data changes the tag. Applications that need domain separation can use this feature rather than preprocessing the password.

The high-level `PasswordHasher` API in `argon2-cffi` exposes only the password, salt, and cost parameters. The low-level `core()` binding is required to pass secret and associated-data values. That interface is documented as hazardous because the caller must manage C data structures and buffer clearing. Prefer HMAC preprocessing for peppers unless there is a specific reason to use the native inputs.

## Validation and compliance notes

Argon2 is standardised as an informational RFC by the IRTF Crypto Forum Research Group, not as a NIST FIPS. It won the Password Hashing Competition and is widely regarded as the strongest practical password KDF, but organisations with FIPS mandates may be required to use PBKDF2. OWASP explicitly notes that PBKDF2 should be preferred when FIPS-140 compliance is required.

When validating an implementation, cover all three variants if they are supported, and include the RFC vectors with secret and associated data. The high-level API cannot reproduce those vectors, so a low-level test path is needed. Record the library version because Argon2 parameter defaults have changed across `argon2-cffi` releases; the library now ships named profiles matching RFC 9106.

## References

- [RFC 9106: Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications](https://www.rfc-editor.org/rfc/rfc9106) — A. Biryukov, D. Dinu, D. Khovratovich, S. Josefsson, IETF, September 2021. Accessed 2026-11-24.
- [Argon2: the memory-hard function for password hashing and other applications](https://www.cryptolux.org/images/0/0d/Argon2.pdf) — A. Biryukov, D. Dinu, D. Khovratovich, 2017. Accessed 2026-11-24.
- [Argon2: New Generation of Memory-Hard Functions for Password Hashing and Other Applications](https://www.cryptolux.org/images/d/d0/Argon2ESP.pdf) — A. Biryukov, D. Dinu, D. Khovratovich, Euro S&P 2016. Accessed 2026-11-24.
- [`argon2-cffi` documentation](https://argon2-cffi.readthedocs.io/) — Hynek Schlawack, current. Accessed 2026-11-24.
- [Tradeoff Cryptanalysis of Memory-Hard Functions](https://eprint.iacr.org/2015/227.pdf) — A. Biryukov, D. Khovratovich, ASIACRYPT 2015. Accessed 2026-11-24.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-24.
