---
title: Peppering
aliases:
  - Password Pepper
  - Server-Side Secret
tags:
  - linux
  - passwords
  - cryptography
  - fundamentals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Peppering

> [!info]+ Key idea
>
> A pepper is a secret value added to every password before derivation and stored outside the credential database. If an attacker steals only the database, they cannot test guesses without the pepper, which turns a direct cracking problem into a much harder one.

> [!warning]+ Operational risk
>
> A pepper is a single point of failure. If it is lost, every verifier becomes impossible to check. Store it with the same care as a high-value private key, keep backups under separate control, and never commit it to a source repository.

## Introduction

Salting solves the problem of amortisation across accounts, but it assumes the attacker has the verifier database. In many real breaches that is exactly what happens: a backup is exposed, a database server is compromised, or a directory is left on a public bucket. The salt is in the database, so the attacker has everything needed to start guessing.

Peppering adds a second component that is deliberately not in the database. It is a secret shared by the application, kept in a configuration file with restrictive permissions, an environment variable injected at deployment, or a hardware security module. The derivation becomes `KDF(password, salt, pepper, parameters)`. An attacker who steals only the database lacks the pepper and cannot verify guesses.

The idea is sometimes called server-side salt or secret salt, but pepper is the common term and the one used in this vault and in `04-Cryptography/Hashing-and-MAC/Pepper.md`. It is not a standard primitive with a single specification; it is a design pattern implemented using the secret or associated-data fields of a KDF, or by concatenating the pepper with the password before derivation.

## How a pepper is applied

There are three common ways to apply a pepper.

The first is concatenation: compute `KDF(pepper + password, salt, parameters)`. This is simple but requires care about encoding and about the KDF's input length limits. It also means the pepper is effectively part of the password, so it must be high entropy itself.

The second is the HMAC-before-hash pattern: compute `KDF(HMAC-SHA256(pepper, password), salt, parameters)`. This gives a fixed-length intermediate value and binds the pepper cryptographically. It is a maintained construction in several authentication libraries.

The third uses a KDF that has an explicit secret input. Argon2 accepts a secret value and associated data, both of which can carry a pepper. This is the cleanest approach because the implementation is designed for it.

The following diagram shows the separation of storage locations.

```mermaid
flowchart TD
    PW["Dummy password"] --> KDF["Password KDF"]
    SALT["Unique salt"] --> KDF
    PEP["Pepper from secret store"] --> KDF
    PAR["Cost parameters"] --> KDF
    KDF --> VER["Derived verifier"]
    SALT --> DB["Credential database"]
    PAR --> DB
    VER --> DB
    PEP --> SEC["Secret store outside database"]
    DB -. "not available to attacker with DB only" .-> KDF
```

The dotted line indicates the key property: the database alone does not contain the pepper.

## Practical example with a maintained library

The following example uses `argon2-cffi`, whose low-level API accepts a secret parameter. The pepper is read from an environment variable in the lab so that it never appears in the database or the source file. In production, prefer a managed secret store over plain environment variables where possible.

```bash
python3 -m venv ~/pepper-lab-venv
source ~/pepper-lab-venv/bin/activate
python -m pip install argon2-cffi
```

```python
import os
from argon2.low_level import hash_secret, verify_secret, Type

pepper = os.environ.get("LAB_PEPPER", "dummy-lab-pepper-not-for-production").encode()
password = b"lab-only-dummy-1"
salt = b"salt1234dummy"

derived = hash_secret(
    secret=password,
    salt=salt,
    time_cost=3,
    memory_cost=65536,
    parallelism=4,
    hash_len=32,
    type=Type.ID,
    secret_arg=pepper,
)
print(derived.decode())

verify_secret(derived, password, secret_arg=pepper)
print("verified with pepper")
```

Check the installed version's signature with `help(hash_secret)` before relying on the parameter names, because the low-level API has changed across releases. If your version does not expose `secret_arg`, use the HMAC-before-hash pattern instead with the `hmac` module from the standard library. The important point is that the pepper is a separate secret, not a column in the credentials table.

Verify that the pepper is actually required by attempting verification with a wrong pepper and confirming that it fails. Do this only with dummy values.

## Security analysis

### What a pepper protects against

A database-only breach becomes insufficient for offline guessing. This is valuable because database backups, read replicas, and misconfigured storage are common sources of leaks. It also protects against an attacker who exploits a SQL injection that can read the users table but cannot reach the application's secret store.

A pepper also means that an attacker who obtains an old database cannot test passwords that were created after the pepper was rotated, provided old verifiers were rehashed or the rotation is versioned.

### What a pepper does not protect against

If the attacker compromises the application server, they can usually read the pepper from its configuration or memory. If they steal both the database and the secret store, peppering adds nothing. It also does not help against online attacks, phishing, or reuse. Treat it as one layer, not a solution.

### Prerequisites

For peppering to work, the secret store must be genuinely separate from the database. A pepper stored in the same configuration management system that can be read by the database account provides little benefit. Access to the pepper should be limited to the authentication component and audited.

### Common mistakes

Hard-coding a pepper in source code is the most common error, especially when the source is public. Using a short or human-chosen pepper gives it little entropy. Reusing one pepper across unrelated environments means a leak in development affects production. Failing to version the pepper makes rotation impossible without locking out users. Logging the pepper during debugging is another recurring failure.

## Advanced topics

### Pepper rotation and versioning

Because a lost pepper is catastrophic, rotation should be planned. Store a version identifier with each verifier. The application holds a map from version to pepper value. On login, it reads the version from the verifier, selects the matching pepper, verifies, and then rehashes with the current version. Old peppers can be retired once no records use them. This is the same lazy-migration pattern used for KDF parameter changes.

### Hardware security modules

A hardware security module, abbreviated HSM, stores secrets in tamper-resistant hardware and exposes cryptographic operations without revealing the key. Using an HSM for the pepper means an attacker with database and application access still cannot extract the secret, only invoke the operation. Cloud key management services offer a similar model. The trade-offs are cost, latency, and availability; the authentication path now depends on an external service being reachable.

### Multi-tenant designs

In a system with many tenants, a separate pepper per tenant limits the blast radius of a compromise. The tenant identifier selects the pepper at verification time. This adds key-management complexity but is worthwhile when a single database holds data for many organisations.

### Interaction with salt and KDF

Peppering does not replace salting. Unique salts are still needed so that identical passwords produce different verifiers and precomputed tables fail. The KDF is still needed to make each guess expensive. The pepper is an additional layer that only matters when the database is stolen without the secret store. All three components should be present in a high-value design.

## Operational lifecycle of a pepper

A pepper is a secret with a lifecycle, and most pepper failures are lifecycle failures rather than cryptographic ones. The stages deserve explicit ownership.

Generation happens once, on a trusted machine, using a cryptographically secure random source. At least 32 bytes of entropy are appropriate for a value that will protect every verifier in the system. The generator output should be written directly into the secret store rather than displayed on a screen or pasted through a chat window.

Distribution moves the pepper to the authentication service. Distribution channels are a common weak point: a value sent by email or stored in a ticket remains in those systems long after deployment. Prefer a secret management workflow where the service pulls its secret at startup and authenticates to the secret store with a separate identity.

Storage places the pepper in a location the application can read but the database account cannot. On Linux this may be a file with mode 600 owned by the service account, or an environment variable injected by the orchestrator. In production, a managed secret store is better because it adds access control and audit. The storage location should be documented so that a future administrator does not copy the pepper into a config file that is backed up with the database.

Use reads the pepper on every verification. It does not need to remain in plaintext in memory for the whole process lifetime if the platform can retrieve it on demand, but the retrieval must be fast enough not to dominate login latency. Caching it in memory is normal; the risk is that a process dump or core file captures it, so core dumps should be disabled for the authentication service.

Rotation follows the versioning pattern. A new pepper version is generated, new verifiers use it, and existing verifiers are converted on successful login. The old pepper remains available until no record references it. Rotation should be tested in the lab, including the case where the pepper store is temporarily unavailable at the exact moment a user logs in.

Destruction is the final stage. Once no verifier depends on an old pepper, the old value must be removed from every location, including backups of configuration files and the memory of any long-running process. A pepper that was leaked earlier can then no longer be used. Record the destruction in the change log so that the audit trail is complete.

## Peppering beyond web applications

The pattern appears in many systems, and recognising it helps when designing defences elsewhere.

Disk encryption uses a high-entropy key derived from a passphrase. The salt and KDF parameters are stored with the encrypted volume, while the passphrase is supplied by the user. A hardware token or TPM can hold part of the key, acting like a pepper that is not on the disk. This is why a stolen laptop may be unreadable even though the encrypted volume is available.

Password managers derive a vault key from a master password with a memory-hard KDF. The salt is stored in the vault, while an optional hardware key requirement acts as a pepper. An attacker who steals the vault file still needs the master password and the hardware key.

Operating system verifier stores such as `/etc/shadow` use a per-user salt and a KDF, but no separate pepper by default. The protection against database-only theft comes from file permissions rather than a secret. This is adequate when the operating system is trusted, but it means a stolen shadow file is directly attackable. Some systems support a system-wide secret through PAM modules; check the distribution documentation.

Network protocols often derive keys from passwords plus nonces exchanged in the clear. The nonce plays the salt role, while any pre-shared secret plays the pepper role. Understanding the distinction helps when reading protocol specifications, because the same value may be called a salt, a nonce, or a challenge depending on the context.

## A worked lab scenario

Imagine a lab database with three dummy verifiers created with a pepper. The attacker copies only the database file. They can see each salt and each derived value, and they know the KDF and parameters. Without the pepper, every candidate derivation produces a value that does not match any stored verifier, because the pepper is part of the input. The attack fails regardless of how many candidates are tried.

Now imagine the application host is also compromised. The attacker reads the pepper from the process environment and can test candidates again. The KDF still forces them to pay the full cost per guess, so a memory-hard configuration keeps the attack expensive. If multi-factor authentication protects the accounts, even a recovered password cannot be used alone.

This scenario shows why the pepper is described as a layer rather than a solution. It changes the prerequisites for an attack, but it does not remove the need for the other controls.

## Common misconceptions

A pepper is not the same as an encryption key for the database. Encrypting the verifier column protects against a disk theft where the key is absent, but an attacker with a running database query sees decrypted values. A pepper changes the derivation itself, so it remains useful even when the plaintext verifier is visible.

A pepper is not a second password factor for the user. The user never sees it, and it does not provide phishing resistance. Its role is purely to make a stolen database harder to attack offline.

A long, complex pepper does not compensate for a weak KDF. Once the attacker has the pepper, the cost per guess returns to whatever the KDF provides. Both layers must be strong.

## Defensive takeaways

Treat the pepper as a production key with an owner, a rotation schedule, and a destruction procedure, not as a configuration constant. Generate it on trusted hardware, distribute it through a secret management workflow, and restrict access to the authentication component alone. Version every verifier with the pepper identifier so that rotation can proceed without a global reset.

Remember what the pepper does and does not do. It stops an attacker who has only the database, and it does nothing against an attacker who has also compromised the application. It does not slow a single guess once known, does not resist phishing, and does not replace the KDF, the salt, or multi-factor authentication. Auditing access to both stores is what turns a preventive control into a detectable one.

When choosing where to keep the pepper, weigh the threat model. A local file with mode 600 is acceptable for a single-host lab and for some small deployments. A managed secret store adds access control and audit. A hardware security module prevents extraction even from a compromised host. Each step adds operational complexity, so document the choice and the reason.

## Summary

A pepper is a secret stored outside the credential database and mixed into every password derivation. It protects against database-only theft because the attacker cannot test guesses without it. It does not protect against application compromise, phishing, or reuse. Generate it with a secure random source, keep it in a separate secret store, version it so it can be rotated, and combine it with unique salts, a memory-hard KDF, and multi-factor authentication.

## Related notes

- [[Salting]]
- [[Password-Hashing]]
- [[Password-Storage]]
- [[Secure-Credential-Storage]]

## References

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [RFC 9106: Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications](https://www.rfc-editor.org/rfc/rfc9106) — A. Biryukov et al., IETF, September 2021. Accessed 2026-11-25.
- [argon2-cffi documentation](https://argon2-cffi.readthedocs.io/) — H. Wu and contributors, current. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines, Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-25.
- `04-Cryptography/Hashing-and-MAC/Pepper.md` — this vault, accessed 2026-11-25.
- `04-Cryptography/Hashing-and-MAC/Password-Storage-Design.md` — this vault, accessed 2026-11-25.
- [Password Hashing Competition](https://password-hashing.net/) - Password Hashing Competition, 2015. Accessed 2026-11-25.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) - OWASP, current. Accessed 2026-11-25.
