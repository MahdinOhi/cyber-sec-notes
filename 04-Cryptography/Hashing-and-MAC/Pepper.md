---
title: Pepper
aliases:
  - Password Pepper
  - Secret Pepper
tags:
  - cryptography
  - passwords
  - key-management
  - authentication
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Pepper

> [!info]+ Key idea
>
> A pepper is a secret value added to password hashing that is stored outside the credential database. An attacker who steals only the database cannot verify guesses without the pepper, but an attacker who compromises the application server usually can. It is a defence-in-depth measure, not a replacement for salts or work factors.

A pepper is an application-wide secret mixed into each password hash computation. Unlike a [[Salt]], it is not stored next to the hash and is not known to an attacker who obtains a copy of the database. The idea is to add a second barrier: database theft alone becomes insufficient to begin offline guessing. The pepper must be recovered from a different system, such as an environment variable, a configuration file with restricted permissions, a secrets manager, or a hardware security module.

Peppering is optional. Modern password hashing with Argon2id, a unique salt, and a well-chosen work factor is already strong. Peppers add operational complexity, especially around rotation and availability, so they should be adopted when the threat model includes database-only compromise and the organisation can manage the secret properly. [[Password-Hashing]] introduces the overall problem, and [[Password-Storage-Design]] shows where a pepper fits in a full design.

## How a pepper is applied

Conceptually, the pepper is an additional input to the password hashing function:

$$
h = \operatorname{KDF}(password \parallel pepper,\ salt,\ parameters)
$$

Some libraries expose a dedicated secret parameter. Argon2, for example, defines an optional secret value $K$ and associated data $X$ in its input specification (RFC 9106 Section 3.1). A pepper can be supplied as that secret value. Where the library has no such parameter, the pepper can be applied through an HMAC stage before the KDF:

$$
p' = \operatorname{HMAC\text{-}SHA256}(pepper,\ password)
$$

$$
h = \operatorname{KDF}(p',\ salt,\ parameters)
$$

This approach requires care. Pre-hashing a password before bcrypt with a plain fast hash introduces null-byte and password-shucking problems; OWASP's guidance recommends using an HMAC with the pepper as the key and base64-encoding the result, as discussed in [[bcrypt]]. Using the KDF's native secret parameter is cleaner when available.

The pepper must be stable for as long as any stored hash depends on it. If it changes, all existing hashes become unverifiable unless the old pepper is retained or the hashes are re-derived.

## What a pepper protects against

A pepper helps in a narrow but realistic scenario: the attacker exfiltrates the database but does not compromise the application's secret store. This happens with misconfigured backups, leaked SQL dumps, stolen database snapshots, and attacks on a replica that does not hold application secrets. Without the pepper, the attacker can immediately begin testing guesses. With it, every guess requires the pepper.

A pepper also prevents an attacker who has obtained a hash from checking it against another breach database using the same password. Because the pepper differs per application, the derived values differ.

A pepper does not help if the attacker gains code execution on the application server, reads its environment, or obtains the secrets manager credentials. In that case the pepper is just another value in memory at login time and can be captured. It also does not help against an online attacker who can submit guesses through the login endpoint, because the server applies the pepper for them; rate limiting is the defence there.

## Storage options and trade-offs

| Storage location | Strength | Weakness |
|---|---|---|
| Environment variable | Simple, keeps value out of database | Visible to process inspection and many deployment tools |
| Configuration file with restricted permissions | Simple, easy to rotate | May be included in backups or source control by mistake |
| Secrets manager such as HashiCorp Vault or cloud KMS | Strong access control and audit | Adds dependency and latency at login time |
| Hardware security module | Strongest protection, non-exportable keys | Highest cost and complexity, limited throughput |
| Hard-coded in source | Very weak | Shared across all deployments, leaked with source history |

A random 256-bit pepper from `secrets.token_bytes(32)` is the normal choice. It should be generated once per deployment environment, stored in the secret store, and never committed to version control. Development, staging, and production should use different peppers.

## Rotation

Rotation is the hardest operational part. Since every stored hash depends on the pepper, changing it invalidates all hashes. Three approaches exist.

The first is to accept a forced password reset for all users. This is simple but unpopular and may indicate a breach publicly.

The second is to keep a version identifier with each hash and store multiple peppers. On login, use the version stored with the hash to select the pepper; after a successful login, rehash with the current pepper. Over time old peppers are retired. This is the same migration pattern used for work-factor upgrades; see [[Work-Factors]].

The third is to wrap the pepper in an envelope-encryption scheme so that the application can re-encrypt a small key rather than rehash every password. This reduces the migration problem but adds a key-management subsystem.

Choose the rotation strategy before deploying the first pepper. Retrofitting it after a breach is difficult.

## Worked example with Argon2id

Argon2 defines an optional secret input, but the common high-level Python API does not expose it directly. A portable approach is to apply the pepper with an HMAC first, base64-encode the result to printable text, and then pass that value to the password hashing library.

```python
# Objective: apply a pepper before Argon2id hashing.
# Dependencies: pip install argon2-cffi, Python 3.11+
# The pepper must come from a secure secret store in production.

import base64
import hashlib
import hmac
import os
from argon2 import PasswordHasher

pepper = os.urandom(32)          # load from secret store, not from source
password = b"correct horse battery staple"

# HMAC with the pepper as key, then base64 to avoid null bytes and the
# 72-byte bcrypt truncation issue noted by OWASP.
peppered = base64.b64encode(
    hmac.new(pepper, password, hashlib.sha384).digest()
)

ph = PasswordHasher(time_cost=2, memory_cost=19456,
                    parallelism=1, hash_len=32, salt_len=16)
stored = ph.hash(peppered)
print(stored)                    # PHC string, salt generated automatically
```

At login time, recompute `peppered` from the supplied password and the same pepper, then call `ph.verify(stored, peppered)`. The library performs the comparison internally in a safe way; see [[Timing-Safe-Comparison]]. If the pepper is unavailable because the secrets manager is down, logins fail. This availability cost is the price of the extra protection.

For direct access to Argon2's native secret input, `argon2-cffi` exposes a `core()` binding that accepts a raw RFC 9106 context including secret and associated-data fields. That interface is documented as hazardous materials and requires the caller to manage buffers, so it is not shown here. The HMAC approach above is simpler and uses only maintained high-level APIs.

The example prints only the length, not the derived bytes, because the output depends on the random salt and pepper and is not a fixed expected value.

## Pepper versus salt

The two are often confused because both are random-looking values added to password hashing.

A salt is public, unique per user, and stored with the hash. Its job is to prevent amortisation and precomputation across accounts.

A pepper is secret, usually global, and stored outside the database. Its job is to make database-only compromise insufficient for offline guessing.

If you can only implement one, implement the salt. Salts are mandatory in any serious password scheme; peppers are optional hardening.

## Summary

A pepper is a secret added to password hashing and kept outside the credential database. It protects against an attacker who steals the database but not the application's secrets, and it prevents cross-application hash reuse. It does not protect against full server compromise or online guessing. Use a 256-bit random value from a secure source, store it in a secrets manager or HSM, plan rotation with per-hash versioning, and remember that a pepper complements rather than replaces salts, slow KDFs, and rate limiting.

## Threat scenarios in more detail

Consider three levels of compromise and what a pepper does at each.

A database-only breach, such as a leaked SQL dump or a stolen backup that does not include application configuration, leaves the pepper unavailable. The attacker has hashes, salts, and parameters, but every guess requires the pepper. This is the scenario where peppers provide their full value.

A web-server compromise where the attacker can read environment variables or application source but not the broader secrets infrastructure usually exposes the pepper. Once it is known, the pepper adds no protection against offline cracking. It may still slow the attacker down during the initial hours of an incident, which has operational value.

A full infrastructure compromise, including access to a secrets manager or HSM with sufficient permissions, exposes everything. Here the pepper is no different from any other secret the attacker holds. Defence in depth means delaying and detecting, not assuming perfect prevention.

The practical conclusion is that a pepper is worth adding when the organisation can keep it in a store with different access controls from the database. If both are in the same configuration file, the pepper adds no meaningful security and only creates rotation problems.

## Hardware-backed storage

A hardware security module (HSM) or a cloud key management service can hold a pepper so that it is never exportable. The application sends a request to compute an HMAC and receives the result, rather than receiving the key itself. This gives strong protection against memory-scraping attacks and enforces an audit trail on each use.

The trade-offs are latency and throughput. Every password hash would require a round trip to the HSM, which may be unacceptable for a high-traffic login service. A common compromise is to wrap a per-application pepper with a key held in the HSM and keep the unwrapped value in memory only for the lifetime of the process. This reduces exposure compared with storing it in a database-backed configuration, though not as much as a non-exportable key.

Secrets managers such as HashiCorp Vault or cloud secret stores sit between these extremes. They provide access control, audit logging, and rotation support without the throughput limits of performing every HMAC in hardware. The `07-Practical-Implementations/Key-Management/` notes in Module 7 cover key storage architectures.

## Rotation with versioned peppers

A versioned pepper scheme stores a small version identifier with each hash. The verifier selects the pepper from a table keyed by that identifier. To rotate, add a new pepper with a new version, use it for all new hashes, and rehash existing records at the next successful login. Once no records reference an old version, remove it from the store.

The encoding must carry both the pepper version and the KDF parameters. The modular PHC string format has no standard pepper field, so many applications add a prefix such as `pv2$` before the PHC string or store the version in a separate column. Whatever the choice, the verifier must parse it before selecting the pepper.

Emergency rotation after a suspected pepper leak is different. Since an attacker with the old pepper can now test guesses offline for records that use it, the organisation should force password resets for affected accounts rather than relying on lazy migration alone. Detectability matters: a pepper stored in an HSM with audit logging makes it far easier to know whether a leak occurred.

## Testing peppered hashes

A test suite should confirm that the same password with two different peppers produces different hashes, that verification fails with the wrong pepper, and that a hash created under pepper version 1 verifies after version 2 is added but before migration. It should also confirm that the pepper never appears in logs, error messages, or the encoded hash string.

If a wrapper function applies HMAC and then Argon2, verify that the HMAC output is base64-encoded before being passed on. Without encoding, a null byte in the HMAC output may cause truncation in some underlying implementations, as OWASP notes for bcrypt. This is a subtle bug that a test with a fixed password may not reveal, so include passwords that produce HMAC outputs with a leading zero byte.

## Pepper versus other server-side secrets

A pepper is one of several secrets an authentication server holds. Session signing keys, CSRF tokens, and encryption keys all serve different purposes and must be separated. Reusing a pepper as a session signing key, for example, means that a forged session token might be replayed as password input in some constructions. Derive distinct values from a master secret with HKDF and labelled `info` strings; see [[HKDF]].

The pepper also differs from a key-encryption key used to wrap other secrets. A wrapping key protects confidentiality of stored keys and may be rotated by re-encrypting them. A pepper participates in every password hash, so rotating it requires rehashing or versioning. Treat the operational difference explicitly in key-management documentation.

## Is a pepper worth the complexity?

For a small application with good password hashing, the answer may be no. Argon2id with a proper salt and work factor already makes offline cracking expensive. A pepper stored in an environment variable that is backed up alongside the database provides little additional protection and introduces a failure mode: lose the pepper and every password becomes unverifiable.

For a large service with a mature secrets infrastructure, the answer is more often yes. The pepper is a cheap additional barrier against the common case of database-only compromise, and the organisation already has the tooling to store and rotate it. The decision should be based on the actual threat model and operational maturity, not on a checklist.

## Pepper and multi-factor authentication

A pepper protects stored password verifiers against offline cracking after a database-only breach. Multi-factor authentication protects the login against use of a correct password. They address different stages of an attack and complement each other. An organisation with strong MFA may treat a pepper as optional, while one with password-only authentication has more to gain from it.

Neither control protects against an attacker who has already stolen both the database and the pepper and is performing offline guesses. Once that happens, the only remaining defences are password entropy and the KDF work factor. [[Password-Cracking-Fundamentals]] describes that situation.

## Summary of trade-offs

A pepper is cheap to add if the organisation already has a secrets store, and it meaningfully changes the outcome of a database-only breach. It is expensive to add if no such store exists, because it introduces an availability dependency and a rotation burden. The decision should be made explicitly and documented, with the storage location, versioning scheme, and rotation owner recorded. An undocumented pepper that nobody knows how to rotate is a future outage waiting to happen.

## References

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-24.
- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — A. Biryukov, D. Dinu, D. Khovratovich, S. Josefsson, IETF, September 2021. Accessed 2026-11-24.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — NIST, May 2020. Accessed 2026-11-24.
- [`argon2-cffi` documentation](https://argon2-cffi.readthedocs.io/) — Hynek Schlawack, current. Accessed 2026-11-24.
