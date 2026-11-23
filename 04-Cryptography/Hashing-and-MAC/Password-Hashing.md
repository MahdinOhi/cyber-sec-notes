---
title: Password Hashing
aliases:
  - Password Storage
  - Slow Hash
tags:
  - cryptography
  - passwords
  - kdf
  - authentication
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Password Hashing

> [!info]+ Key idea
>
> Password hashing is deliberately slow, salted, and often memory-hard key derivation. Its purpose is to make each guess by an attacker who has stolen the database as expensive as possible, while keeping a legitimate login affordable. It is a different problem from message authentication, where speed is a virtue.

Passwords are the most common authentication mechanism, and their storage is one of the most frequently mishandled problems in security. The goal is not to keep the password secret from the system: the system must be able to verify it. The goal is to ensure that an attacker who steals a copy of the credential database cannot cheaply recover the plaintext passwords. Because passwords usually have low entropy and humans reuse them across sites, a breach can cascade into account takeover elsewhere.

This note introduces the threat model, the properties a password hashing function must have, the roles of salt, pepper, and work factors, and the main algorithm families. The individual pieces are developed in [[Salt]], [[Pepper]], [[Work-Factors]], [[Memory-Hard-Functions]], [[PBKDF2]], [[bcrypt]], [[scrypt]], [[Argon2]], and [[Argon2id]], with end-to-end design in [[Password-Storage-Design]] and the attacker's perspective in [[Password-Cracking-Fundamentals]].

## Why ordinary hashing fails

The naive approach is to store $H(password)$ with a fast hash such as SHA-256. This fails for several reasons.

First, fast hashes allow enormous guessing rates. A modern GPU can compute billions of SHA-256 digests per second. Human-chosen passwords often have only 20 to 40 bits of entropy, so a dictionary of common passwords plus rules is exhausted quickly.

Second, identical passwords produce identical hashes. An attacker who steals the database immediately sees which accounts share a password, and can focus effort on one value that unlocks many accounts.

Third, precomputation is possible. If the hash function is fast and unsalted, an attacker can build a lookup table mapping digest to password once and reuse it for every breach. Rainbow tables are a space-efficient version of this idea.

Fourth, fast hashes offer no cost knob. As hardware improves, the attacker's advantage grows without any action on the defender's part. A password hashing scheme needs parameters that can be increased over time.

A password hashing function addresses all four points: it is slow and configurable, it uses a unique random salt per password, it is designed to resist hardware acceleration, and its parameters are stored with each hash so they can be upgraded.

## The threat model

Understanding password hashing requires being precise about who attacks what.

An online attacker tries passwords through the normal login endpoint. Defences here are rate limiting, account lockout, CAPTCHA, and multi-factor authentication. Password hashing helps only indirectly, because each failed login costs the server a hash computation.

An offline attacker has obtained a copy of the password database, perhaps through SQL injection, a backup leak, or a stolen disk. They can test guesses locally without interacting with the service, using as many machines as they can afford. This is the scenario password hashing is designed for.

The offline attacker knows the salt, the algorithm, and the work factors, because these are stored alongside the hash. Kerckhoffs's principle applies: security must not depend on hiding the method. [[Kerckhoffs-Principle]] in Module 1 states the general rule.

Some attackers are "opportunistic", using commodity GPUs and public wordlists. Others are well funded and can build custom ASICs. Memory-hard functions such as scrypt and Argon2 are specifically intended to make custom hardware less advantageous by requiring large amounts of RAM.

The defender's constraint is that every login must perform the same expensive computation. If the work factor is too high, legitimate users experience delays and the service becomes a target for denial of service. Current guidance and deployment performance must both be considered; [[Work-Factors]] covers the tuning process.

## The password hashing pipeline

```mermaid
flowchart TD
    PW["User password bytes"] --> SALT["Generate unique random salt per account"]
    RAND["Cryptographically secure random source"] --> SALT
    SALT --> KDF["Password KDF, for example Argon2id"]
    PW --> KDF
    PARAM["Work factors: memory m, passes t, parallelism p"] --> KDF
    PEPPER["Optional server side pepper from secure store"] --> KDF
    KDF --> HASH["Derived hash value"]
    HASH --> FORMAT["Encode result with algorithm, parameters, salt and hash"]
    SALT --> FORMAT
    FORMAT --> DB["Store encoded string in database"]
    DB --> VERIFY["On login, parse parameters and recompute"]
    VERIFY --> CMP["Constant time comparison with stored hash"]
    CMP -->|match| OK["Login accepted"]
    CMP -->|mismatch| FAIL["Login rejected"]
```

The diagram shows the full storage and verification path. The salt is unique per account and is stored in cleartext next to the hash. The work factors are also stored, so the verifier knows how to reproduce the computation and so the parameters can be upgraded later. The pepper is optional and, if used, lives outside the database. Everything except the pepper is assumed known to the attacker.

## Properties of a good password hashing function

A suitable function has the following properties.

It is computationally expensive, with an adjustable cost. Raising the cost should increase the attacker's work roughly linearly or better, while the defender pays the same increase once per login.

It is memory-hard where possible. Requiring a large working set makes GPUs and ASICs less effective, because those devices have high compute-to-memory ratios. The theory is developed in [[Memory-Hard-Functions]].

It is salted. Each account uses a unique random salt so that identical passwords produce different hashes and precomputation cannot be amortised across accounts or breaches.

It is deterministic given its inputs. The verifier must be able to recompute the same hash from the password, salt, and parameters.

It produces a fixed-length output of at least 128 bits, typically 256 bits. Longer outputs reduce collision concerns when the hash is also used as a key.

It supports parameter upgrades. The encoded hash string should record the algorithm and cost settings so old and new hashes can coexist during migration.

It uses a constant-time comparison during verification. [[Timing-Safe-Comparison]] explains why.

## The main algorithm families

PBKDF2 (RFC 8018) repeatedly applies HMAC with a pseudorandom function such as HMAC-SHA-256. It is simple, standardised, and has FIPS-validated implementations, which makes it the common choice in regulated environments. Its downside is that it uses little memory, so GPUs and ASICs accelerate it efficiently. See [[PBKDF2]].

bcrypt was designed in 1999 from the Blowfish block cipher. It has a work factor that doubles the cost for each increment and a 72-byte input limit in most implementations. It uses a small amount of memory and is now considered a legacy choice where Argon2 or scrypt are available. See [[bcrypt]].

scrypt (RFC 7914) was designed by Colin Percival in 2009 and uses a memory-hard construction called ROMix built on Salsa20/8. It requires about $128 \cdot N \cdot r$ bytes of memory, making hardware attacks more expensive. See [[scrypt]].

Argon2 won the 2015 Password Hashing Competition and was standardised as RFC 9106 in 2021. It has three variants: Argon2d, Argon2i, and Argon2id. Argon2id combines data-independent and data-dependent memory access and is the recommended variant for password storage. See [[Argon2]] and [[Argon2id]].

A comparison of these functions, with current parameter guidance, appears in [[Work-Factors]].

## Work factors and the cost balance

The work factor is the set of parameters that controls how expensive a hash computation is. For PBKDF2 it is an iteration count. For bcrypt it is a cost exponent. For scrypt it is $N$, $r$, and $p$. For Argon2 it is memory $m$, passes $t$, and parallelism $p$.

Work factors must be chosen based on current guidance and measured on the actual deployment hardware. OWASP's Password Storage Cheat Sheet, at the time of writing, lists Argon2id with m=19456 KiB, t=2, p=1 as one minimum configuration, and PBKDF2-HMAC-SHA256 with 600,000 iterations. RFC 9106 recommends Argon2id with t=1, p=4 and 2 GiB of memory as its first option, or t=3, p=4 and 64 MiB as a lower-memory option. These numbers are not universal constants: guidance evolves, hardware changes, and a busy authentication service cannot necessarily afford a 2 GiB allocation per login.

The correct process is to benchmark on production-like hardware, choose the largest cost that meets latency and throughput requirements, add a safety margin, and plan periodic increases. Treat published numbers as floors rather than targets, and record the date of the decision.

## Practical example with argon2-cffi

The following uses the maintained `argon2-cffi` library, which binds to the reference Argon2 implementation.

```python
# Objective: hash and verify a password with Argon2id.
# Dependencies: pip install argon2-cffi, Python 3.11+
# Parameters shown are illustrative minimums; benchmark for your hardware.

from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError, VerificationError

ph = PasswordHasher(
    time_cost=2,
    memory_cost=19456,   # KiB, 19 MiB
    parallelism=1,
    hash_len=32,
    salt_len=16,
)

stored = ph.hash("correct horse battery staple")
print(stored)   # PHC string containing parameters, salt and hash

try:
    ok = ph.verify(stored, "correct horse battery staple")
    print(ok)   # True
except (VerifyMismatchError, VerificationError):
    print("authentication failed")
```

The `hash()` method generates a random salt, runs Argon2id, and returns a modular PHC string that encodes the algorithm, version, parameters, salt, and hash. The `verify()` method parses that string, recomputes the hash with the stored parameters, and performs a safe comparison. It raises `VerifyMismatchError` for a wrong password.

If the stored parameters are weaker than the application's current policy, call `ph.check_needs_rehash(stored)` after a successful verification and replace the stored string with `ph.hash(password)`. This is how migrations work without forcing a global password reset; see [[Password-Storage-Design]].

The printed PHC string is environment-dependent because the salt is random. Do not assert a fixed expected value. Validate correctness by verifying the correct password and rejecting an incorrect one.

## Passwords, keys, and entropy

A password hashing function does not create entropy. If a password has 30 bits of entropy, no amount of hashing raises that to 128 bits; the hash only slows down exploitation. This distinction matters when a password is used to derive an encryption key. For that use case, a password-based KDF with strong parameters is required, and the resulting key strength is still bounded by the password entropy. [[Key-Derivation-Functions]] discusses the general problem and [[Password-Cracking-Fundamentals]] quantifies guessing cost.

Where possible, replace passwords with higher-entropy authenticators: passkeys using public-key cryptography, hardware tokens, or randomly generated secrets stored in a password manager. Password hashing is damage limitation, not a complete answer.

## Summary

Password hashing protects credentials against an offline attacker who has stolen the database. Unlike a MAC hash, it must be slow, salted, parameterised, and preferably memory-hard. The main choices are Argon2id, scrypt, bcrypt, and PBKDF2, with Argon2id the preferred modern default. Work factors must reflect current guidance and measured deployment performance rather than a fixed universal number. Use a maintained library, store parameters with the hash, compare in constant time, and support rehashing when policy changes.

## A short history of password hashing

Early Unix systems stored a DES-based hash with a 12-bit salt and an 8-character password limit. It was adequate for its time but became trivially brute-forceable as hardware improved. MD5crypt, introduced in the 1990s, increased the salt size and added iterations, but MD5 was designed to be fast and the iteration count was modest.

bcrypt appeared in 1999 with an adjustable cost and a design based on Blowfish's key schedule. SHA-based crypt variants and PBKDF2 followed, offering standardised iteration counts. scrypt in 2009 added memory hardness, and Argon2 won the 2015 Password Hashing Competition before being standardised in RFC 9106 in 2021.

The trajectory shows a consistent theme: each generation made the function slower and more resource-hungry, and each generation of attackers responded with better hardware. The Password Hashing Competition was notable because it required submitted designs to address GPU and ASIC attacks explicitly, not just iteration counts. [[bcrypt]], [[scrypt]], and [[Argon2]] describe the resulting algorithms.

## The economics of guessing

An attacker's decision to attack a password database depends on expected value. If a breached service has a million accounts and common passwords crack in seconds, the attacker can expect thousands of successes from a short wordlist. Strong hashing raises the cost per account, which reduces the return on the same effort.

This is why the most important practical factor is often password quality rather than the choice between two strong KDFs. A password with 40 bits of entropy against Argon2id at 100 ms per guess still requires about $2^{39} \times 0.1$ seconds of single-core work, which is enormous. A password with 15 bits of entropy falls quickly regardless of the KDF. Password managers that generate unique random passwords change the exponent, while a harder KDF only changes the multiplier.

Attackers also prioritise accounts. Administrator accounts, accounts with stored payment data, and accounts reused across services are targeted first. Defenders can mirror this by requiring stronger authentication for privileged roles and by using multi-factor authentication on high-value accounts.

## Hashing versus encryption for passwords

Passwords should be hashed, not encrypted. Encryption is reversible: if the decryption key leaks, all passwords are recovered at once. Hashing is one-way and, with a salt, forces an attacker to attack each account separately. The fact that a password must sometimes be recovered for a legacy system does not justify reversible storage; redesign the workflow instead.

A related mistake is storing a password in a cookie or token in reversible form so that it can be re-verified. Use a random session identifier and keep the password verifier on the server. [[Password-Storage-Design]] gives the full storage flow.

## What to tell users

Users should be encouraged to use long unique passwords generated by a password manager, or passkeys where available. Composition rules that require special characters and digits mostly push users toward predictable patterns. Length is a better proxy for entropy, and screening against known-breached passwords is more effective than arbitrary rules.

After a breach, notify affected users and force resets. If the hashes were weak, assume all passwords are compromised and consider the possibility of credential stuffing against other services. [[Password-Cracking-Fundamentals]] describes the attacker's process so that the response can be proportionate.

## Relationship to key derivation

A password hashing function can also derive an encryption key from a password, for example to protect a password manager vault. In that case the salt and work factors are stored with the encrypted data, and the derived key is passed to an AEAD. The same rules apply, with one addition: the key derivation must produce exactly the number of bytes the cipher requires, and separate keys for different purposes should be derived with a KDF that supports labelled outputs. [[Key-Derivation-Functions]] explains how to structure this.

## References

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-24.
- [RFC 9106: Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications](https://www.rfc-editor.org/rfc/rfc9106) — A. Biryukov, D. Dinu, D. Khovratovich, S. Josefsson, IETF, September 2021. Accessed 2026-11-24.
- [RFC 8018: PKCS #5: Password-Based Cryptography Specification Version 2.1](https://www.rfc-editor.org/rfc/rfc8018) — K. Moriarty et al., IETF, January 2017. Accessed 2026-11-24.
- [RFC 7914: The scrypt Password-Based Key Derivation Function](https://www.rfc-editor.org/rfc/rfc7914) — C. Percival, S. Josefsson, IETF, August 2016. Accessed 2026-11-24.
- [NIST SP 800-63B: Digital Identity Guidelines, Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-24.
- [`argon2-cffi` documentation](https://argon2-cffi.readthedocs.io/) — Hynek Schlawack, current. Accessed 2026-11-24.
