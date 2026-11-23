---
title: PBKDF2
aliases:
  - Password-Based Key Derivation Function 2
  - PKCS#5 v2.1 KDF
tags:
  - cryptography
  - passwords
  - kdf
  - hmac
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# PBKDF2

> [!info]+ Key idea
>
> PBKDF2 derives a key from a password by repeatedly applying a pseudorandom function, normally HMAC, over the password and a salt, then XORing the results of each iteration. Its long iteration count makes guessing slow, but it uses little memory, so it is now a compliance-friendly rather than a state-of-the-art choice.

PBKDF2 stands for Password-Based Key Derivation Function 2. It was first specified in PKCS#5 version 2.0 in 1999, revised in RFC 2898 in 2000, and is currently specified in RFC 8018 (PKCS#5 version 2.1) from 2017. For many years it was the default recommendation for password storage and password-based encryption. It remains widely used because it has FIPS-validated implementations and is supported by virtually every cryptographic library.

Its main limitation is that it is not memory-hard. Because it consists mainly of repeated HMAC calls, GPUs and ASICs accelerate it very effectively. New systems should prefer Argon2id or scrypt unless regulatory requirements demand PBKDF2. [[Work-Factors]] discusses the trade-off, and [[Password-Hashing]] introduces the threat model.

## Inputs and output

PBKDF2 takes five inputs.

The password $P$ is a byte string, usually the user's password encoded as UTF-8.

The salt $S$ is a byte string, unique per user, typically at least 16 bytes. It is not secret.

The iteration count $c$ is a positive integer controlling the cost. Larger is better, subject to performance.

The derived-key length $\ell$ is the desired output length in bytes.

The pseudorandom function $\operatorname{PRF}$ is normally $\operatorname{HMAC\text{-}SHA256}$ or $\operatorname{HMAC\text{-}SHA512}$. RFC 8018 allows other PRFs, but HMAC is the standard choice.

The output is a derived key $DK$ of exactly $\ell$ bytes.

## The algorithm

PBKDF2 produces the derived key in blocks. Let $hLen$ be the output length of the PRF in bytes, for example 32 for HMAC-SHA-256. The number of blocks needed is:

$$
d = \left\lceil \frac{\ell}{hLen} \right\rceil
$$

For each block index $i$ from 1 to $d$, compute:

$$
U_1 = \operatorname{PRF}(P,\ S \parallel \operatorname{INT}_{32}(i))
$$

$$
U_j = \operatorname{PRF}(P,\ U_{j-1}) \quad \text{for } j = 2,\ldots,c
$$

$$
T_i = U_1 \oplus U_2 \oplus \cdots \oplus U_c
$$

Here $\operatorname{INT}_{32}(i)$ is the four-byte big-endian encoding of $i$, $\parallel$ is concatenation, and $\oplus$ is bitwise XOR. The final derived key is:

$$
DK = T_1 \parallel T_2 \parallel \cdots \parallel T_d
$$

truncated to exactly $\ell$ bytes.

Every variable is now defined: $P$ is the password, $S$ the salt, $c$ the iteration count, $i$ the block index, $U_j$ the intermediate pseudorandom values, $T_i$ the XOR-accumulated block, $hLen$ the PRF output length, $d$ the number of blocks, and $DK$ the derived key.

The purpose of the XOR across iterations is subtle. A naive design might use only $U_c$, which is a sequential chain of length $c$. The XOR makes it impossible to skip ahead: to compute any $T_i$ you must evaluate every $U_j$ from 1 to $c$. It also prevents certain attacks where precomputation could reuse intermediate values. The block index in $U_1$ binds each block to a different input, so requesting a longer derived key does not simply repeat the same block.

### Worked numerical illustration

Consider a tiny educational example with $\ell = 20$ bytes and HMAC-SHA-1, which has $hLen = 20$. Then $d=1$ and only one block is needed. With $c=2$:

$$
U_1 = \operatorname{HMAC\text{-}SHA1}(P,\ S \parallel \texttt{00 00 00 01})
$$

$$
U_2 = \operatorname{HMAC\text{-}SHA1}(P,\ U_1)
$$

$$
T_1 = U_1 \oplus U_2
$$

The derived key is the first 20 bytes of $T_1$. In a real system $c$ would be in the hundreds of thousands, and the output would typically be 32 bytes with HMAC-SHA-256. This example shows the structure only; it is insecure and must not be used.

## Security properties

The security of PBKDF2 rests on the PRF. With HMAC-SHA-256, each iteration produces a pseudorandom output, and the XOR chain prevents shortcut computation. The work for an attacker is approximately $c$ PRF evaluations per guess per output block.

Because the salt is unique per user, an attacker cannot amortise work across accounts. Because the iteration count is stored with the hash, it can be increased over time. Because the output is a byte string of controllable length, it can be used directly as an encryption key or as a stored password verifier.

There is an important limit: PBKDF2's security is bounded by the entropy of the password. If the password has 30 bits of entropy, an attacker needs on average $2^{29}$ guesses regardless of the iteration count; the count only multiplies the cost of each guess. [[Password-Cracking-Fundamentals]] develops the arithmetic.

A second limit is memory. PBKDF2 needs only a few hash states, so an attacker can evaluate many guesses in parallel on a GPU. This is the main reason it has fallen out of favour for new password storage. [[Memory-Hard-Functions]] explains the consequences.

## Current parameter guidance

Work-factor guidance changes over time. OWASP's Password Storage Cheat Sheet, at the time of writing, lists:

- PBKDF2-HMAC-SHA256: 600,000 iterations, recommended
- PBKDF2-HMAC-SHA512: 220,000 iterations
- PBKDF2-HMAC-SHA1: 1,400,000 iterations, legacy only, do not select for new systems

The SHA-1 count is higher because SHA-1 HMAC is faster per iteration. These figures are minimums, not universal targets. Benchmark on the deployment hardware and recheck current guidance; [[Work-Factors]] gives the full procedure.

NIST SP 800-63B permits PBKDF2 as one approved password hashing approach, and FIPS-validated implementations exist. That is the main reason to choose it today. RFC 8018 itself does not prescribe a specific iteration count, leaving the choice to the application.

## Implementation in Python

Python's `hashlib.pbkdf2_hmac` is implemented in C and is the correct standard-library choice.

```python
# Objective: derive and verify a password verifier with PBKDF2-HMAC-SHA256.
# Dependencies: Python 3.11+ standard library.
# Iterations shown reflect current OWASP guidance, recheck and benchmark.

import hashlib
import hmac
import os

password = b"correct horse battery staple"
salt = os.urandom(16)                 # unique per user, stored in cleartext
iterations = 600_000
dklen = 32

derived = hashlib.pbkdf2_hmac(
    "sha256", password, salt, iterations, dklen=dklen
)
print(derived.hex())                  # 64 hex characters

# Verification recomputes with the stored salt and iteration count.
candidate = b"correct horse battery staple"
check = hashlib.pbkdf2_hmac("sha256", candidate, salt, iterations, dklen=dklen)
print(hmac.compare_digest(derived, check))   # True
```

The first argument names the hash; the second is the password bytes; the third is the salt; the fourth is the iteration count. The optional `dklen` sets the output length. In production, store the salt, iteration count, hash name, and derived value together, for example in a PHC-like string or a structured database row. Use `hmac.compare_digest` for the comparison; see [[Timing-Safe-Comparison]].

The `cryptography` package also provides PBKDF2HMAC through its KDF interface, which is useful when the derived key feeds directly into an encryption operation:

```python
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC

kdf = PBKDF2HMAC(
    algorithm=hashes.SHA256(),
    length=32,
    salt=salt,
    iterations=600_000,
)
key = kdf.derive(password)
```

Both approaches call the same underlying primitive. Do not implement the XOR loop manually: the standard library is faster and has been reviewed.

Common errors include using too few iterations, reusing a salt, storing the salt and hash in separate tables without a reliable link, and comparing the derived value with `==`. Another subtle error is using a password longer than the hash block size with an implementation that re-does the key pre-hashing on every iteration, which can create a denial-of-service vector for very long passwords. OWASP notes this issue; the CPython implementation handles it correctly.

## PBKDF2 as a general KDF

Although PBKDF2 is most often used for passwords, it can derive keys from any secret. When the input is a high-entropy secret such as a Diffie-Hellman shared value, PBKDF2 is unnecessary: [[HKDF]] is faster and designed for that purpose. The extract-and-expand structure of HKDF handles uneven entropy distribution more cleanly, and it supports labelled subkeys through its `info` parameter. Use PBKDF2 when a standardised, FIPS-friendly password KDF is required; use HKDF for key derivation from high-entropy secrets.

## Limitations and common criticisms

PBKDF2 is not memory-hard. A 2013 analysis and subsequent practice have shown that GPU and ASIC attacks are much cheaper against PBKDF2 than against scrypt or Argon2 at equivalent defender latency. It also parallelises well across output blocks: requesting many blocks lets an attacker work on several blocks simultaneously, though this matters less for typical 32-byte outputs.

The iteration count must be increased over time as hardware improves. Applications that hard-code a count and never migrate will silently weaken.

PBKDF2 does not include a pepper natively. One can be applied by HMAC-preprocessing the password, with the same cautions discussed in [[Pepper]].

## Summary

PBKDF2 derives one or more keys by iterating a PRF, normally HMAC, over a salted password and XORing the iteration outputs. It is standardised in RFC 8018, widely available, and permitted in regulated environments. Its iteration count controls cost, with current OWASP guidance suggesting 600,000 iterations for HMAC-SHA-256 as a minimum to be benchmarked locally. Its lack of memory hardness makes it a second choice behind Argon2id and scrypt for new password storage, but it remains important for compliance and legacy systems.

## Official test vector

RFC 6070 provides PBKDF2-HMAC-SHA1 vectors derived from PKCS#5. One case uses password `password`, salt `salt`, one iteration, and a 20-byte derived key. The expected output is:

```text
0c60c80f961f0e71f3a9b524af6012062fe037a6
```

This value is quoted from RFC 6070 and can be checked with the standard library:

```python
import hashlib

derived = hashlib.pbkdf2_hmac("sha1", b"password", b"salt", 1, dklen=20)
assert derived.hex() == "0c60c80f961f0e71f3a9b524af6012062fe037a6"
```

The vector is for SHA-1 and one iteration, so it validates the block structure only. It is not a secure parameter set. For conformance testing of HMAC-SHA-256, use the HMAC vectors in RFC 4231 together with the PBKDF2 formula, or use vectors from an implementation's own test suite.

## Multi-block derivation and dkLen

When $\ell > hLen$, PBKDF2 computes multiple blocks and concatenates them. With HMAC-SHA-256 and a requested output of 64 bytes, $d=2$: block 1 uses $\operatorname{INT}_{32}(1)$ and block 2 uses $\operatorname{INT}_{32}(2)$. Each block runs the full $c$-iteration chain, so deriving a 64-byte key costs twice as much as a 32-byte key.

This matters for password storage. A 32-byte verifier is enough for security; requesting 64 bytes doubles the cost for both defender and attacker without adding meaningful protection against guessing. For key derivation where a cipher needs a specific length, derive exactly that length.

The counter is a 32-bit big-endian integer, so at most $2^{32}$ blocks can be produced. This limit is never reached in practice.

## Comparison with other password KDFs

| Property | PBKDF2 | bcrypt | scrypt | Argon2id |
|---|---|---|---|---|
| Memory use | Negligible | About 4 KiB | $128Nr$ bytes | $m$ KiB |
| Cost parameter | Linear iterations | Exponent, doubling | N, r, p | m, t, p |
| Input length limit | None practical | 72 bytes | None practical | $2^{32}-1$ bytes |
| FIPS validated implementations | Yes | No | No | No |
| GPU resistance | Low | Low to moderate | High | High |

PBKDF2 remains relevant because of compliance, not because it is the strongest available option. When a regulator requires a FIPS-validated password KDF, PBKDF2-HMAC-SHA-256 with a high iteration count is the answer. In all other cases, Argon2id is preferred. [[Memory-Hard-Functions]] explains why.

## Parameter encoding and upgrades

A PBKDF2 record must carry at least the PRF name, salt, iteration count, and derived value. Some formats write these as `pbkdf2-sha256$600000$base64salt$base64hash`, which is similar in spirit to the PHC strings used by Argon2. Others store the fields in separate database columns. Either is fine if the association is reliable. Losing the iteration count makes old hashes unverifiable, so never treat it as a global constant that can be changed in place.

Upgrading an iteration count uses lazy migration: verify with the stored count, then rehash with the current count and replace the record. [[Password-Storage-Design]] describes the general pattern. During the transition the verifier must support more than one count.

## Long passwords and denial of service

When a password is longer than the PRF's block size, the HMAC key is hashed down to the output length. Well-written implementations do this once before the iteration loop. Poor implementations repeat the pre-hash on every iteration, which makes very long passwords disproportionately expensive. An attacker can exploit this by submitting extremely long passwords and exhausting server CPU. OWASP documents such an incident in a popular web framework.

Mitigations are to use an implementation that pre-hashes once, to cap accepted password length at a generous value such as 1024 bytes, and to apply request size limits at the web server. HMAC-based KDFs such as Argon2id and scrypt do not have the same issue. This is one more reason PBKDF2 is a compliance choice rather than a default.

## Historical context

PBKDF2 descends from PKCS#5, which was designed for password-based encryption in the 1990s. Its original purpose was to derive an encryption key from a password, not to store password verifiers. The iteration count was introduced to slow dictionary attacks against encrypted files. It was later adopted for password storage because it was the only widely standardised option with tunable cost.

That history explains its design: simple, iterative, and easy to implement with any HMAC. It also explains its limitation, because the designers did not anticipate GPUs with thousands of cores. Modern password KDFs were created specifically with that attacker in mind, which is why they are preferred today.

## PBKDF2 in key derivation versus verification

When PBKDF2 produces a password verifier, the output is stored and only the derived bytes matter. When it produces a key for encryption, the output is fed to a cipher and must have the exact required length. In the latter case the salt is typically stored alongside the ciphertext, because decryption needs it. The iteration count must also be stored, because it is needed to reproduce the key.

A common design error is to derive both the encryption key and the MAC key with the same PBKDF2 call and split the result arbitrarily. It is safer to run two derivations with different salts or to use a KDF with domain separation. HKDF can take the PBKDF2 output as input and derive labelled subkeys, combining PBKDF2's guessing resistance with HKDF's clean key separation. [[Key-Derivation-Functions]] explains the two families.

## Summary of limitations

PBKDF2 is standardised, portable, and easy to validate, but it is not memory-hard, it does not support labelled outputs, and it requires careful handling of long passwords in some implementations. Those limitations explain why it is a compliance choice rather than the first recommendation. Use Argon2id for new password storage where possible, and use PBKDF2 with a high iteration count where FIPS validation is required.

## References

- [RFC 8018: PKCS #5: Password-Based Cryptography Specification Version 2.1](https://www.rfc-editor.org/rfc/rfc8018) — K. Moriarty et al., IETF, January 2017. Accessed 2026-11-24.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-24.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-24.
- [RFC 2104: HMAC](https://www.rfc-editor.org/rfc/rfc2104) — H. Krawczyk, M. Bellare, R. Canetti, IETF, February 1997. Accessed 2026-11-24.
- [Python `hashlib.pbkdf2_hmac` documentation](https://docs.python.org/3/library/hashlib.html#hashlib.pbkdf2_hmac) — Python Software Foundation, current. Accessed 2026-11-24.
- [Python `cryptography` PBKDF2HMAC documentation](https://cryptography.io/en/latest/hazmat/primitives/key-derivation-functions/#pbkdf2) — Python Cryptographic Authority, current. Accessed 2026-11-24.
