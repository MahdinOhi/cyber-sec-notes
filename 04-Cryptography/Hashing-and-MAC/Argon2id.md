---
title: Argon2id
aliases:
  - Argon2id password hashing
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

# Argon2id

> [!info]+ Key idea
>
> Argon2id is the hybrid variant of Argon2 that uses data-independent memory access for the first half of the first pass and data-dependent access afterwards. It is the only variant RFC 9106 requires implementations to support and is the recommended default for password storage.

Argon2id combines the two strategies used by Argon2d and Argon2i. The goal is to obtain Argon2i's resistance to side-channel attacks during the phase where password-dependent data is first written to memory, and Argon2d's resistance to time-memory trade-off attacks for the rest of the computation. RFC 9106 states that Argon2id MUST be supported by any implementation of that document, while Argon2d and Argon2i MAY be supported. OWASP's current guidance names it as the preferred password hashing function.

This note focuses on the variant's design rationale, parameter choices, library usage, and migration advice. The full algorithm is in [[Argon2]], and the parameter-tuning process is in [[Work-Factors]].

## Why a hybrid is needed

The three Argon2 variants differ only in how they choose the reference block $B[l][z]$ used by the compression function.

Argon2d derives the reference index from the data in the previous block. Because the index depends on secret-derived values, an attacker cannot know the access pattern without computing the password-dependent state. This is excellent for resisting trade-off attacks. But an attacker who can observe cache timing on the same machine can infer which memory locations are accessed and learn about the password. RFC 9106 therefore describes Argon2d as suitable for cryptocurrencies and proof-of-work applications with no side-channel threats.

Argon2i derives the reference index from a pseudorandom sequence that depends only on public parameters. The access pattern is independent of the password, so cache timing leaks nothing about secrets. The cost is weaker trade-off resistance: published attacks reduce its time-area product by factors of 2 to 5 depending on passes and memory size.

Argon2id takes the first half of the first pass over memory using Argon2i indexing, then switches to Argon2d indexing. During the first half, the memory is being filled with values derived from the password, so protecting the access pattern matters most. Once that phase is complete, using data-dependent indexing gives the trade-off resistance of Argon2d without exposing the sensitive early phase.

RFC 9106 Section 3.4.1.3 states the rule precisely: if the pass number is 0 and the slice number is 0 or 1, compute the index values as for Argon2i; otherwise compute them as for Argon2d.

## Security properties

RFC 9106 Section 7.2 reports the best-known trade-off attacks. For one-pass Argon2id, the combined low-storage and ranking attack reduces the time-area product by about a factor of 2.1. For Argon2id with multiple passes, the ranking attack achieves a factor of about 1.33. These are much smaller than the factors for Argon2i and are the reason Argon2id is preferred for password hashing.

The side-channel protection is not absolute. It addresses cache-timing attacks that observe memory access patterns. It does not protect against an attacker who can read process memory, inject faults, or observe the final tag through a remote timing channel. Use a constant-time comparison when verifying; see [[Timing-Safe-Comparison]].

The underlying hash security is that of BLAKE2b: roughly $2^{256}$ work for a collision and $2^{512}$ for a preimage, as stated in RFC 9106 Section 7.1.

## Parameters and current guidance

Argon2id has three cost parameters.

The memory cost $m$ is given in kibibytes. It determines the size of the block matrix and is the main defence against GPU and ASIC attacks.

The time cost $t$, also called passes or iterations, controls how many times the memory is traversed.

The parallelism $p$ sets the number of lanes. It changes the hash value and must be supported by the platform. It is not an iteration count and does not simply multiply the cost of one guess on a single-core attacker.

RFC 9106 gives two recommended settings:

- First option: $t=1$, $p=4$, $m=2^{21}$ KiB (2 GiB), 128-byte salt, 256-bit tag.
- Second option: $t=3$, $p=4$, $m=2^{16}$ KiB (64 MiB), 128-byte salt, 256-bit tag.

OWASP's current Password Storage Cheat Sheet lists several minimum configurations with equivalent defence, including m=19456 KiB (19 MiB) with t=2 and p=1, m=12288 KiB with t=3 and p=1, and m=47104 KiB (46 MiB) with t=1 and p=1. It emphasises benchmarking on the target system and notes that increasing parallelism is not a guarantee of slower password guessing.

These numbers are guidance at a point in time, not universal constants. Choose from current primary sources, measure on production-like hardware, and record the decision. A service with high login throughput may need a lower memory setting; an offline password manager can afford far more. [[Work-Factors]] gives the full procedure.

## Recommended implementation

The `argon2-cffi` package binds to the reference implementation and is the standard Python choice. It also ships named profiles corresponding to the RFC recommendations.

```python
# Objective: hash and verify passwords with Argon2id.
# Dependencies: pip install argon2-cffi, Python 3.11+
# Parameters are illustrative minimums, benchmark before production.

from argon2 import PasswordHasher, Type
from argon2.exceptions import VerifyMismatchError, VerificationError
from argon2.profiles import RFC_9106_LOW_MEMORY

ph = PasswordHasher(
    time_cost=RFC_9106_LOW_MEMORY.time_cost,
    memory_cost=RFC_9106_LOW_MEMORY.memory_cost,
    parallelism=RFC_9106_LOW_MEMORY.parallelism,
    hash_len=32,
    salt_len=16,
    type=Type.ID,          # explicit, though ID is the modern default
)

stored = ph.hash("correct horse battery staple")
print(stored)

try:
    ph.verify(stored, "correct horse battery staple")
    if ph.check_needs_rehash(stored):
        stored = ph.hash("correct horse battery staple")
except (VerifyMismatchError, VerificationError):
    stored = None
```

The encoded output is a PHC string of the form:

```text
$argon2id$v=19$m=65536,t=3,p=4$c2FsdA...$aGFzaA...
```

It records the algorithm, version, parameters, salt, and hash. This self-describing format is what makes lazy migration possible. The `verify` method parses the string, recomputes with the stored parameters, and performs the comparison. `check_needs_rehash` compares the stored parameters with the current policy, returning true when an upgrade is due.

Because the salt is random, the printed string changes on every run. Validate by verifying the correct password and rejecting a wrong one, and by checking the RFC 9106 test vector through the low-level API if you need to validate a wrapper.

Common errors include using `Type.I` for legacy compatibility without realising the weaker trade-off resistance, setting memory above the container limit, and increasing parallelism on a platform with fewer cores. Recent `argon2-cffi` versions raise `UnsupportedParametersError` where appropriate.

## Choosing Argon2id over alternatives

Compared with scrypt, Argon2id has a stronger design lineage, explicit RFC parameter recommendations, and better trade-off resistance. OWASP recommends scrypt only when Argon2id is unavailable.

Compared with bcrypt, Argon2id uses far more memory and has no 72-byte input limit. bcrypt is now a legacy choice.

Compared with PBKDF2, Argon2id is dramatically more resistant to GPU and ASIC cracking. PBKDF2 remains relevant mainly where FIPS-validated implementations are required.

Compared with Argon2i, Argon2id offers better trade-off resistance while retaining side-channel protection. Compared with Argon2d, Argon2id is safe on machines where an attacker might observe cache behaviour. For password storage there is rarely a reason to choose either variant.

## Migration and operations

Moving from an older hash to Argon2id uses lazy migration. Store a format identifier or rely on the PHC prefix, verify the old hash on login, then rehash with Argon2id and replace the stored record. During the transition the verifier must accept both formats. [[Password-Storage-Design]] describes the full flow.

Operational risks include memory pressure under concurrency, since each hash allocates roughly $m$ KiB. If 100 logins run simultaneously with a 64 MiB setting, about 6.4 GiB is needed just for workspaces. Rate limiting and concurrency caps are essential. [[Work-Factors]] covers the calculation.

If a pepper is required, apply it with an HMAC stage before Argon2id rather than relying on a library-specific secret parameter, as described in [[Pepper]].

## Summary

Argon2id is the hybrid Argon2 variant recommended by RFC 9106 and OWASP for password storage. It uses data-independent indexing for the first half of the first pass and data-dependent indexing thereafter, balancing cache-timing resistance against time-memory trade-off resistance. Tune memory, passes, and parallelism from current guidance and measured hardware performance, store parameters in the PHC string, and use `argon2-cffi` for hashing and verification with lazy rehashing on login.

## Side-channel and trade-off balance in practice

The hybrid indexing rule has an important consequence for how attacks are analysed. An attacker who observes memory access patterns learns nothing about the password during the first half of the first pass, because those addresses are derived from public parameters. After that phase, the memory already contains password-dependent values, so data-dependent indexing does not reveal significantly more than an attacker could infer from the tag. This is the reasoning behind the switch point at pass 0, slices 0 and 1.

Trade-off attacks try to store fewer than $m$ blocks and recompute missing ones. For one-pass Argon2id the best known combined attack has a time-area reduction factor of about 2.1. For multi-pass Argon2id the ranking attack gives about 1.33. These numbers are from RFC 9106 and are modest compared with the factors for Argon2i. They justify choosing generous memory rather than trying to compensate entirely with extra passes.

Side-channel resistance is not absolute. An attacker with the ability to read process memory, observe power consumption, or inject faults is outside the model. Argon2id addresses cache-timing privacy, which is the relevant threat for shared servers and cloud environments. [[Side-Channel-Attacks]] in Module 6 covers the broader family.

## Parameter profiles in libraries

Recent versions of `argon2-cffi` ship named profiles that avoid hard-coded numbers:

```python
from argon2.profiles import RFC_9106_HIGH_MEMORY, RFC_9106_LOW_MEMORY
from argon2 import PasswordHasher

ph = PasswordHasher.from_parameters(RFC_9106_LOW_MEMORY)
stored = ph.hash("example password")
```

`RFC_9106_HIGH_MEMORY` corresponds to the first recommended option, with 2 GiB of memory, one pass, and four lanes. `RFC_9106_LOW_MEMORY` corresponds to the second, with 64 MiB, three passes, and four lanes. The library's default parameters follow the low-memory profile, but relying on defaults is poor practice because they have changed between releases. Use an explicit profile or explicit values, and record the choice.

The high-memory profile is usually unsuitable for web servers because each concurrent login would allocate 2 GiB. It can be appropriate for offline use such as password managers or disk encryption key derivation. [[Work-Factors]] explains how to choose between these extremes.

## Testing and migration details

A test suite should assert that two hashes of the same password differ because of the random salt, that verification succeeds with the stored PHC string, and that a wrong password raises `VerifyMismatchError`. It should also assert that `check_needs_rehash` returns true when the stored parameters are weaker than the current policy and that rehashing changes the stored string.

When migrating from bcrypt or PBKDF2, store a scheme prefix so the verifier can dispatch correctly. Existing records stay in the old format until the user logs in. After migration completes, disable the old verifier path to reduce attack surface. [[Password-Storage-Design]] gives the complete flow.

## Walkthrough with concrete parameters

Take a web application that chooses Argon2id with $m=19456$ KiB, $t=2$, $p=1$, a 16-byte salt, and a 32-byte tag. A user registers with a password. The salt is generated from `secrets.token_bytes(16)` and stored in the encoded hash. The algorithm computes $H_0$ over the password length, salt length, parameters, version byte 0x13, type 2, and the values themselves. It then allocates $m'=4 \cdot 1 \cdot \lfloor 19456/4 \rfloor = 19456$ blocks of 1 KiB, arranged as one lane with $q=19456$ columns.

The first two blocks of the lane come from $H'^{1024}(H_0 \parallel LE32(0) \parallel LE32(0))$ and $H'^{1024}(H_0 \parallel LE32(1) \parallel LE32(0))$. Blocks 2 through 19455 are filled by the compression function $G$, using Argon2i indexing in slices 0 and 1 of pass 0 and Argon2d indexing afterwards. After the first pass, a second pass recomputes every block and XORs the new value with the old one. The final block is the XOR of the last column, and the tag is $H'^{32}(C)$.

At login, the verifier parses the stored PHC string, recovers the same parameters and salt, computes the same tag, and compares. Because the computation is deterministic, a matching tag proves that the supplied password is the one used at registration, subject to the entropy of that password.

## Comparison of the three variants

| Property | Argon2d | Argon2i | Argon2id |
|---|---|---|---|
| Reference indexing | Data-dependent | Data-independent | Hybrid |
| Cache-timing resistance | Weak | Strong | Strong |
| Trade-off resistance | Strongest | Weaker | Strong |
| RFC 9106 status | Optional | Optional | Required |
| Typical use | Proof of work, cryptocurrencies | Legacy password hashing | Password hashing, KDF |
| Recommended for new password stores | No | No | Yes |

Argon2i was originally the default in some libraries because its data-independent access was thought necessary for password security. The Password Hashing Competition and subsequent analysis showed that its trade-off resistance is weaker, and Argon2id was introduced to obtain both properties. Recent `argon2-cffi` versions changed their default from Argon2i to Argon2id, so code that relied on implicit defaults may produce different hashes after an upgrade. Pin the type explicitly.

## Choosing between memory and passes

OWASP's table of equivalent Argon2id configurations makes the trade-off explicit. A setting with 46 MiB and one pass, 19 MiB and two passes, 12 MiB and three passes, 9 MiB and four passes, or 7 MiB and five passes provides roughly equal defence. The difference is how the cost is split between memory capacity and sequential time. A server with abundant RAM but limited CPU should favour larger memory and fewer passes. A device with limited RAM but fast CPU should favour more passes.

The RFC 9106 recommendation of 64 MiB with three passes and four lanes, or 2 GiB with one pass and four lanes, sits above these web-application minimums. The stronger setting is appropriate when the deployment can afford it. Do not treat the minimum as a target. [[Work-Factors]] explains how to benchmark.

## Summary

Argon2id is the required and recommended variant of RFC 9106. Its hybrid indexing gives cache-timing resistance during the sensitive first pass and strong trade-off resistance afterwards. Use explicit parameters from current guidance, store them in the PHC string, verify with a maintained library, and rehash lazily when policy changes. It is the best default for new password storage.

The choice of Argon2id is now well supported by both standards and guidance. RFC 9106 requires it, OWASP recommends it, and maintained libraries expose it through safe high-level APIs. Following those recommendations avoids the long tail of subtle errors that affected earlier password hashing schemes.

## References

- [RFC 9106: Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications](https://www.rfc-editor.org/rfc/rfc9106) — A. Biryukov, D. Dinu, D. Khovratovich, S. Josefsson, IETF, September 2021. Accessed 2026-11-24.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-24.
- [`argon2-cffi` documentation](https://argon2-cffi.readthedocs.io/) — Hynek Schlawack, current. Accessed 2026-11-24.
- [Argon2: the memory-hard function for password hashing and other applications](https://www.cryptolux.org/images/0/0d/Argon2.pdf) — A. Biryukov, D. Dinu, D. Khovratovich, 2017. Accessed 2026-11-24.
- [Tradeoff Cryptanalysis of Memory-Hard Functions](https://eprint.iacr.org/2015/227.pdf) — A. Biryukov, D. Khovratovich, ASIACRYPT 2015. Accessed 2026-11-24.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-24.
