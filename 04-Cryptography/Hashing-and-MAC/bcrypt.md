---
title: bcrypt
aliases:
  - bcrypt password hash
  - EksBlowfish
tags:
  - cryptography
  - passwords
  - hashing
  - blowfish
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# bcrypt

> [!info]+ Key idea
>
> bcrypt is a password hashing function from 1999 built on a modified Blowfish key schedule. Its cost parameter doubles the work for each increment, and it embeds a salt and parameters in a compact encoded string. It is a legacy choice today: input length limits and small memory use make Argon2id or scrypt preferable for new systems.

bcrypt was designed by Niels Provos and David Mazieres and presented at USENIX in 1999. It was the default password hashing scheme in OpenBSD for many years and remains widely deployed in web frameworks. The name reflects its relationship to the Blowfish block cipher, but bcrypt is not encryption: it is a one-way password hashing function with an adjustable cost.

Its design was innovative because it made the expensive part of Blowfish, the key schedule, deliberately more expensive and controlled by a cost parameter. This let administrators increase the cost as hardware improved without changing the stored format. [[Password-Hashing]] introduces the threat model, and [[Work-Factors]] covers parameter choice.

## Design background

Blowfish is a 64-bit block cipher designed by Bruce Schneier in 1993. Its key schedule expands a key of up to 448 bits into 18 subkeys and four S-boxes totalling about 4 KiB of state. The schedule is relatively slow, which was already unusual for a block cipher.

bcrypt exploits this. It replaces Blowfish's S-box initialisation with a version called EksBlowfish (expensive key schedule Blowfish). The setup phase repeatedly applies the key and salt to the subkeys and S-boxes, and the cost parameter controls how many times this happens. Each increment of the cost doubles the number of iterations.

The final bcrypt hash is produced by encrypting a fixed 192-bit magic string "OrpheanBeholderScryDoubt" 64 times with the expanded EksBlowfish state. The result is combined with the salt and cost into an encoded string.

## The encoded format

A typical bcrypt hash looks like this:

```text
$2b$12$KIXn3CLYyhw7i.R5D0xTt.M9kQ0mS5yPzCq.eZJnW8vHqYvT7yK
```

The fields are separated by dollar signs.

`$2b$` is the version identifier. Older versions are `$2$` and `$2a$`, and `$2y$` appears in some implementations. The `$2b$` variant fixed a sign-extension bug in `$2a$` for passwords containing bytes with the high bit set.

`12` is the cost parameter. The key schedule runs $2^{12} = 4096$ times.

The next 22 characters are a base64-like encoding of the 16-byte salt.

The final 31 characters encode the 23-byte hash result.

The encoded string is self-contained: a verifier can parse it and reproduce the computation without any external state. This is the same design principle as the modular PHC string format used by Argon2; see [[Password-Storage-Design]].

## Cost behaviour

Increasing the cost by one roughly doubles the computation time. A cost of 10 means $2^{10}=1024$ iterations; a cost of 12 means 4096; a cost of 14 means 16384. This exponential behaviour makes tuning simple in principle, but the difference between adjacent costs may be large on a given machine.

OWASP's current guidance states that the cost should be as large as verification server performance allows, with a minimum of 10. As with all work factors, this is a floor that must be checked against current guidance and measured on the actual deployment hardware; see [[Work-Factors]].

bcrypt uses about 4 KiB of working state, far less than scrypt or Argon2. This makes it vulnerable to GPU acceleration relative to memory-hard functions, though the complex S-box lookups and branching make it harder to accelerate than PBKDF2.

## The 72-byte input limit

Blowfish's key schedule accepts at most 56 bytes in the original cipher, and bcrypt implementations conventionally accept at most 72 bytes of password input. Bytes beyond that are silently ignored in most implementations. This has two consequences.

First, two users with passwords sharing the same 72-byte prefix will have identical hashes. Second, a user who chooses a long passphrase may believe the extra words add security when they do not.

Applications using bcrypt should enforce a maximum password length of 72 bytes, or less if the specific library has a smaller limit. Note that the limit is in bytes, not characters: a 40-character password in UTF-8 may exceed 72 bytes.

If longer passwords must be supported, pre-hashing is possible but dangerous. OWASP recommends HMAC-SHA-384 with a pepper as the key, then base64-encoding the result before bcrypt, as discussed in [[Pepper]]. Plain approaches such as `bcrypt(sha256(password))` can suffer from null-byte truncation in the original bcrypt implementation and from password-shucking attacks, where knowledge of an inner hash from another breach reduces cracking to testing that hash. Do not pre-hash casually.

## Implementation in Python

The maintained `bcrypt` package provides the standard interface.

```python
# Objective: hash and verify a password with bcrypt.
# Dependencies: pip install bcrypt, Python 3.11+
# Cost shown is a starting point; benchmark and recheck current guidance.

import bcrypt

password = b"correct horse battery staple"

# Generate a salt and hash in one call. bcrypt limits input to 72 bytes.
hashed = bcrypt.hashpw(password, bcrypt.gensalt(rounds=12))
print(hashed.decode())

# Verification parses the stored string, including cost and salt.
ok = bcrypt.checkpw(password, hashed)
print(ok)        # True

wrong = bcrypt.checkpw(b"wrong password", hashed)
print(wrong)     # False
```

The `gensalt(rounds=12)` call generates a random 16-byte salt and sets the cost. The `hashpw` function returns the full encoded string. `checkpw` parses the encoded string, recomputes the hash with the stored salt and cost, and performs a constant-time comparison internally.

Common errors include passing a Python `str` instead of `bytes`, exceeding 72 bytes, and lowering the cost to speed up tests without restoring it in production. The library raises a `ValueError` for a password longer than 72 bytes in recent versions; older versions truncated silently, so check the installed behaviour.

The printed hash is environment-dependent because the salt is random. Validate by checking correct and incorrect passwords, not by comparing to a fixed string.

## Security considerations

bcrypt has a 128-bit salt and a 192-bit internal hash, but the encoded output is 23 bytes. The effective security against offline guessing is determined by the password entropy and the cost, not by the output size.

The algorithm is deterministic given password, salt, and cost. The salt must be unique per user, which the library handles.

bcrypt has no native pepper. If one is needed, use the HMAC preprocessing pattern in [[Pepper]].

bcrypt is not memory-hard by modern standards. Its 4 KiB state is small enough that custom hardware can parallelise many guesses. This is why OWASP recommends it only for legacy systems where Argon2 and scrypt are unavailable.

There is also a theoretical concern: the Blowfish cipher has a relatively small block size of 64 bits, which is problematic for encryption of large amounts of data, but bcrypt's use of the cipher is limited to a fixed string, so the classic block-size attacks do not apply to password hashing.

## Migration away from bcrypt

If an application currently uses bcrypt, there is no emergency, but a planned migration to Argon2id is sensible. The standard approach is lazy migration: store a format identifier with each hash, and on successful login compute a new Argon2id hash from the supplied password and replace the stored value. During the transition the verifier must support both formats. [[Password-Storage-Design]] describes the process.

Layering hashes, such as storing `bcrypt(md5(password))`, can avoid forcing a reset but permanently degrades the new hash to the strength of the inner one. Use it only as a temporary bridge and replace it at the next login.

## Comparison

| Property | bcrypt | PBKDF2 | scrypt | Argon2id |
|---|---|---|---|---|
| Year | 1999 | 1999 or earlier | 2009 | 2015 |
| Base primitive | EksBlowfish | HMAC | Salsa20/8, ROMix | BLAKE2b compression |
| Cost control | Cost exponent, doubling | Iteration count | N, r, p | m, t, p |
| Memory use | About 4 KiB | Very small | $128Nr$ bytes | $m$ KiB |
| Input limit | 72 bytes | None practical | None practical | Very large |
| Current status | Legacy | Compliance choice | Good alternative | Preferred |

## Summary

bcrypt is a long-standing password hashing function that makes Blowfish's key schedule expensive under a cost parameter. Its encoded string carries the version, cost, salt, and hash, and its cost doubles for each increment. Input beyond 72 bytes is ignored, which requires an application-level limit or careful pre-hashing. Because it uses little memory, bcrypt is now recommended mainly for legacy systems; prefer Argon2id or scrypt for new deployments.

## Internal structure in more detail

EksBlowfish begins with the standard Blowfish initial state, which is derived from the hexadecimal digits of pi. It then mixes the password and salt into the P-array and S-boxes, repeating the process $2^{cost}$ times. Each repetition applies the Blowfish encryption primitive to successive pairs of subkeys and uses the outputs to replace entries. Because each step depends on the results of the previous one, the key schedule is inherently sequential and cannot be parallelised across iterations.

After setup, the fixed string "OrpheanBeholderScryDoubt" is encrypted 64 times in ECB-like fashion with the final state. The result is 192 bits, but the encoded hash stores 23 bytes. The salt is 16 bytes, making the total encoded string 60 characters including delimiters.

The design's strength in 1999 was that attackers could not reuse general-purpose DES or MD5 hardware to accelerate it. The complex S-box lookups and sequential key schedule made it awkward for early GPUs. Modern GPUs and ASICs are more capable, and the small state means many guesses can run in parallel, which is why the algorithm is now considered legacy.

## Version differences

The `$2$` version is the original. `$2a$` added a modification to handle non-ASCII characters, but some implementations had a sign-extension bug for bytes with the high bit set. `$2b$` fixed that bug by treating the password length as an unsigned value. `$2y$` is used by some implementations and is generally compatible with `$2b$` for ASCII passwords.

A hash string's version must be preserved during migration. If an implementation interprets a `$2a$` hash with a `$2b$` verifier, passwords containing high-bit bytes may fail to verify. Keep the version prefix intact in storage and let the library dispatch on it.

## Worked length handling

Because bcrypt counts bytes, a 72-character ASCII password is exactly at the limit. A password containing non-ASCII characters can exceed 72 bytes with fewer characters. For example, 25 three-byte UTF-8 characters occupy 75 bytes. The application should measure `len(password.encode("utf-8"))` and enforce the limit explicitly.

```python
encoded = "pässwörd".encode("utf-8")
print(len(encoded))   # 9 bytes, not 8 characters
```

If longer passwords must be accepted, use the HMAC-and-base64 preprocessing pattern described in [[Pepper]]. Never hash the password with a plain fast hash first and pass the raw digest bytes to bcrypt, because the original implementation may stop at the first null byte.

## bcrypt in the wider ecosystem

Many frameworks expose bcrypt through a simple API, and stored hashes beginning with `$2a$`, `$2b$`, or `$2y$` are widely recognised. This compatibility is useful during migrations but also means that old hashes may remain in a database for years. Always store a scheme identifier so a future verifier knows how to interpret each record.

Operating systems have used bcrypt-derived schemes for local password storage, and password managers have used it for vault keys. In those roles its 4 KiB memory footprint and cost exponent were reasonable when chosen. Modern guidance prefers Argon2id for new deployments, but bcrypt is not broken in the sense that a practical algebraic attack exists. Its weakness is economic: attackers can test guesses relatively cheaply with parallel hardware.

If a system must keep bcrypt for compatibility, increase the cost as far as login latency allows, enforce the 72-byte input limit, and add a pepper where practical. Consider offering users an upgrade to Argon2id at next login. [[Work-Factors]] and [[Password-Storage-Design]] cover the tuning and migration process.

## Testing a bcrypt integration

A conformance test should verify that a known password and a fixed salt and cost produce a known hash. Because bcrypt implementations differ slightly in how they encode non-ASCII input, generate such a vector with the library that will run in production and treat it as a regression baseline. Test that changing the cost changes the hash, that the same password and salt with the same cost is reproducible, and that a wrong password is rejected.

Negative tests should cover a password longer than 72 bytes, a malformed encoded hash, and a hash string with an unsupported version prefix. Each should fail explicitly rather than truncating or silently accepting. Confirm that the library rejects or truncates according to its documented behaviour, and enforce the limit in application code regardless.

## Relationship to Blowfish

Blowfish encrypts 64-bit blocks with a variable-length key and a key schedule that initialises 18 subkeys and four 256-entry S-boxes from the digits of pi, then mixes in the key. It was designed in 1993 as a fast, patent-free alternative to DES. Its small block size makes it unsuitable for encrypting large amounts of data under modern standards, but bcrypt uses it only on a fixed 24-byte string, so block-size collisions are not a concern for password hashing.

The expensive key schedule is what makes bcrypt useful. Each cost increment doubles the number of key-schedule iterations, and the operations are sequential because each iteration depends on the previous state. This sequential structure was the main reason bcrypt resisted early GPU attacks better than iteration-based hashes. Modern hardware is fast enough that the small 4 KiB state now limits its effectiveness.

## When bcrypt is still acceptable

An existing system with bcrypt at a reasonable cost, unique salts, and a supported version prefix is not an emergency. Continue to support it, raise the cost as hardware allows, and plan a migration to Argon2id at login. Adding a pepper can extend its useful life where Argon2id cannot be deployed immediately. [[Pepper]] discusses the pattern.

New systems should not choose bcrypt unless a platform constraint makes the alternatives unavailable. Its 72-byte limit, modest memory use, and lack of native parameter labelling make it less convenient than the modern options. [[Work-Factors]] gives the broader comparison.

## Summary

bcrypt was a landmark design that made password hashing adaptable to improving hardware through a cost exponent. It embeds a random salt and parameters in a 60-character encoded string, and recent libraries handle verification safely. Its 72-byte input limit and small memory footprint make it a legacy choice today. Prefer Argon2id or scrypt for new systems, keep bcrypt only for compatibility, raise its cost as far as performance allows, and plan migration at login.

## References

- [A Future-Adaptable Password Scheme](https://www.usenix.org/legacy/events/usenix99/provos/provos.pdf) — N. Provos, D. Mazieres, USENIX Annual Technical Conference, 1999. Accessed 2026-11-24.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-24.
- [Python `bcrypt` package documentation](https://bcrypt.readthedocs.io/) — bcrypt contributors, current. Accessed 2026-11-24.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-24.
- [Blowfish encryption algorithm](https://www.schneier.com/crypto/archives/blowfish/) — B. Schneier, 1993. Accessed 2026-11-24.
