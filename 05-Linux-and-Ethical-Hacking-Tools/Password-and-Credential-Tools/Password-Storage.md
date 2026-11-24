---
title: Password Storage
aliases:
  - Password Verifier Storage
  - Credential Database Design
tags:
  - linux
  - passwords
  - storage
  - fundamentals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Password Storage

> [!info]+ Key idea
>
> Password storage keeps a verifier, never the password itself. A safe design stores a slow, salted, memory-hard derived value together with its parameters, and keeps any additional secret pepper outside the database. The history of password storage is a series of responses to attacks that made earlier designs cheap to reverse.

> [!warning]+ Educational code only
>
> The vulnerable examples below are labelled so you can see exactly what not to do. Never deploy them. All inputs are dummy strings generated locally, and no real credential or breached database is used anywhere in this note.

## Introduction

When a service needs to check a password later, it must keep something that allows the check. The obvious approach is to store the password itself, but that is catastrophic: anyone who reads the database has every credential. The entire field of password storage is the search for a value that lets a verifier confirm a correct password while giving an attacker who steals the database as little as possible.

That value is called a verifier or stored hash. The safe design has a consistent shape: a password KDF takes the password, a unique random salt, and a set of cost parameters, and produces a derived value. The database stores the algorithm identifier, the parameters, the salt, and the derived value. At login the system repeats the derivation and compares.

The history has five broad stages. The earliest systems stored plaintext. Unix introduced a one-way hash with a salt in the 1970s. As hardware improved, fast general-purpose hashes such as MD5 and SHA-1 were used with iterations, which only delayed the problem. Dedicated password KDFs such as PBKDF2 and bcrypt raised the cost per guess. Finally, memory-hard functions such as scrypt and Argon2 were designed to resist the parallelism of graphics processors. Each stage was a response to attackers gaining cheaper computation.

The vault treats the cryptographic primitives in `04-Cryptography/Hashing-and-MAC/Password-Hashing.md` and `04-Cryptography/Hashing-and-MAC/Password-Storage-Design.md`. This note concentrates on the storage structure, the database layout, the operational lifecycle, and the contrast between vulnerable and secure implementations.

## What the database record contains

A verifier record has four logical parts.

The algorithm identifier tells the verifier which function to run. It may be a numeric mode, a textual prefix such as `$argon2id$`, or a column in a table. Storing it with the record allows multiple algorithms to coexist during migration.

The parameters describe the work: iteration count, memory size, parallelism, and block size. Because hardware gets faster, parameters must be record-specific rather than global constants. Old records can remain valid while new records use stronger settings.

The salt is a unique random value per password, typically 16 bytes or more. It need not be secret. Its job is to make every derivation unique so that an attacker cannot precompute one table for the whole database or spot users who share a password.

The derived value is the output of the KDF. For Argon2id this is typically 32 bytes. It is compared with a newly derived value using a constant-time comparison function.

An optional pepper is a secret added to the input before derivation. It is stored in a configuration file, environment variable, or hardware security module rather than in the database. Its purpose is to make a database-only theft insufficient. See [[Peppering]].

A typical textual encoding combines these into one string:

```text
$argon2id$v=19$m=65536,t=3,p=4$c2FsdDEyMzQ$YT1iPmM9ZA
```

The fields are separated by dollar signs: the algorithm, the version, the parameters, the base64-encoded salt, and the base64-encoded derived value. The exact string above is a structural illustration with dummy base64 values, not a real verifier.

## Vulnerable storage patterns

Understanding failure modes is easier when you can see them. The following examples are deliberately wrong.

### Pattern one: plaintext

Storing the password directly means a single read of the table exposes every account. It also exposes passwords reused on other sites. There is no defence after the fact; every user must be notified and every password reset.

### Pattern two: fast unsalted hash

The next example uses Python's standard `hashlib`, which is a maintained and correct library for general hashing but the wrong tool for password storage. It is used here only to demonstrate the failure.

```python
import hashlib

# VULNERABLE DEMONSTRATION - never use for real passwords
password = b"lab-only-dummy-1"
stored = hashlib.md5(password).hexdigest()
print(stored)
print("0e7aa9bbb18085ee147ce4e6e6ef5c9f")
```

The printed value was generated locally for this dummy input. The problem is not that MD5 is broken as a hash function in this narrow use; it is that a modern GPU can test billions of such derivations per second, and identical passwords produce identical stored values. A single precomputed table serves the whole database.

### Pattern three: fast hash with a salt

Adding a salt stops precomputed tables but not fast guessing. The salt must be unique and random; using the username or a fixed constant as a salt is a common mistake.

```python
import hashlib
import secrets

# STILL VULNERABLE - salted but fast
password = b"lab-only-dummy-1"
salt = secrets.token_bytes(16)
derived = hashlib.sha256(salt + password).hexdigest()
record = salt.hex() + ":" + derived
print(record)
```

The output varies because the salt is random, so no fixed value is printed. The record stores the salt and the digest, which is the right structure, but the cost per guess is still one SHA-256 call. An attacker with a stolen database can test enormous numbers of candidates per second.

### Pattern four: home-made iteration loops

Developers sometimes try to fix speed by hashing repeatedly in a loop. Unless this is done with a reviewed KDF construction such as PBKDF2, it may have subtle flaws, and it still lacks the memory hardness that limits parallel hardware. Use a maintained library instead.

## Secure storage with a maintained library

Argon2 is the winner of the Password Hashing Competition and is specified in RFC 9106. Argon2id is the variant recommended for password storage because it combines data-independent memory access, which resists side channels, with data-dependent access, which resists certain time-memory trade-offs. The Python package `argon2-cffi` is a maintained binding to the reference implementation.

Installation in a lab virtual environment:

```bash
python3 -m venv ~/password-lab-venv
source ~/password-lab-venv/bin/activate
python -m pip install --upgrade pip
python -m pip install argon2-cffi
```

The following code creates and verifies a verifier. It uses a dummy password and prints a record so you can inspect the structure. It does not connect to any real service.

```python
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError

ph = PasswordHasher(
    time_cost=3,
    memory_cost=65536,
    parallelism=4,
    hash_len=32,
    salt_len=16,
)

password = "lab-only-dummy-1"
verifier = ph.hash(password)
print(verifier)

try:
    ph.verify(verifier, password)
    print("match")
except VerifyMismatchError:
    print("mismatch")
```

The printed verifier begins with `$argon2id$` and contains the parameters, salt, and derived value. The exact string differs on every run because a fresh salt is generated. Verification uses a constant-time comparison inside the library. The memory cost of 65536 means 64 MiB per derivation; the time cost of 3 means three passes over the memory. Choose values by benchmarking on your own hardware so that login latency stays acceptable; see `04-Cryptography/Hashing-and-MAC/Work-Factors.md`.

The library also supports rehashing when parameters change:

```python
if ph.check_needs_rehash(verifier):
    new_verifier = ph.hash(password)
    print("store the new verifier on next successful login")
```

This pattern lets an operator raise the memory cost over time without forcing a global password reset. The new verifier is written only after a successful login, because that is the only moment when the clear text password is available.

For contexts where Argon2 is not available, bcrypt and PBKDF2 remain acceptable if configured with adequate cost. The important properties are a unique salt, a cost that is high enough, and a maintained implementation. Avoid deprecated formats such as DES-crypt and unsalted fast hashes.

## Database layout

A dedicated credentials table should keep verifiers separate from profile data. A minimal schema has an account identifier, the algorithm identifier, the parameters, the salt, the derived value, and a timestamp for the last change. Separating fields rather than packing them into one string makes it easier to query which accounts still use an old algorithm.

Access control on this table should be narrow. The application needs to read and write verifiers; it does not need to read them for any other purpose. Database accounts used by reporting tools should have no access. Enable auditing on reads of the table, because bulk reads are a sign of credential theft.

Backups of the credential store deserve the same protection as the live store. Encrypted backups with separate key management are standard practice. A backup that is restored onto a test server with default credentials is a common way to leak an entire verifier database.

## Security analysis

### Attack surface

An attacker who reads the verifier store can mount an offline guessing attack with no further interaction. The speed of that attack depends on the KDF and its parameters, not on the network. An attacker who can also read the pepper, or who finds it in a source repository or configuration backup, removes that extra layer entirely.

An attacker who can write to the store may replace a verifier with one they know, creating a backdoor account. Integrity controls and auditing matter as much as confidentiality here.

### Prerequisites and mechanism

Offline guessing requires the verifier, the algorithm, and the parameters, all of which are normally in the record. The attacker generates candidates, derives a value for each, and compares. Salts prevent amortisation across accounts; memory hardness limits how many derivations can run in parallel on one device.

### Impact

Weak storage turns a database breach into a mass credential breach. Because people reuse passwords, the impact spills into unrelated services. Forced resets, incident response, and notification costs are substantial.

### Detection

Detect access to the credential store rather than the guessing itself. Useful signals include a bulk read by an unusual account, a query that returns far more verifier rows than normal, access outside maintenance windows, and a dump written to a temporary file. Once a breach is confirmed, assume that all weakly stored verifiers are compromised.

### Mitigation

Use Argon2id with the largest memory cost that deployment performance allows, unique random salts, and a pepper stored outside the database where operationally practical. Keep the library updated. Rehash existing records when parameters increase. Add multi-factor authentication so that a recovered password is not sufficient.

## Advanced topics

### Pepper management

A pepper should be generated by a secure random source, stored outside the database, and rotated with a version identifier so that old verifiers can still be checked. Rotation requires rederivation on next login. A hardware security module can hold the pepper and expose only a derivation operation, which prevents it from being copied. The trade-off is availability: if the pepper is lost, every verifier becomes impossible to check.

### Migration between algorithms

A migration adds a new algorithm identifier and converts records lazily. On successful login, the system verifies with the old algorithm, derives a new verifier with the new algorithm, and replaces the record. A deadline can force resets for accounts that never log in. During the migration both implementations must be maintained, which increases code surface; the migration should be as short as practical.

### Memory cost and denial of service

Every login allocates the configured memory. If an attacker can trigger many logins, a very high memory cost can exhaust server memory. Mitigate this with rate limiting, connection caps, and a bounded queue rather than by lowering the cost to a weak value. The same concern applies to password-change endpoints. Test the configuration under realistic load before rollout.

### Separation of duties

In larger systems, a dedicated authentication service owns the verifier store, and other services ask it to check credentials over an authenticated channel. This reduces the number of components that can read the store and centralises policy. The authentication service becomes a high-value target and needs its own hardening, monitoring, and incident plan.

## Auditing an existing store

A practical audit answers four questions without exposing passwords.

Which algorithms are present? Group records by the algorithm identifier or prefix. Any fast or unsalted format should be flagged for migration.

Are salts unique? Compare salt fields across records. Duplicate or constant salts indicate a design error. A large number of duplicates may mean the salt was derived from the username.

Are parameters strong enough? Parse the cost fields from a sample of records and compare them with the current policy. Old records with low costs should be migrated lazily.

Who can read the store? Review database grants, application service accounts, backup jobs, and administrative access. Remove unnecessary read privileges and confirm that reads are audited.

Report the results as counts and percentages rather than listing individual verifiers. The audit itself becomes sensitive data if it includes derived values, so keep it in a restricted location.

## Backup and restore considerations

Backups often have weaker protection than the live database. An encrypted backup is useful only if the key is stored separately and access to it is controlled. Test a restore in the lab to confirm that the process works and that the restored copy inherits the same access controls.

Never restore a credential database into a test or development environment with default credentials. This is a common way that verifier stores leak. If a realistic copy is needed for testing, replace every derived value with a dummy value during the restore.

Track retention. Old backups remain attack targets long after the data is no longer needed. A documented destruction process reduces the amount of material an attacker can find.

## Documentation as a control

Write down the verifier format, the parameter choices, and the migration plan. Future maintainers need to know why a record looks the way it does, and an auditor needs evidence that the design was deliberate. A format document also prevents the common mistake of inventing a new encoding during an unrelated change.

## Summary

Password storage must keep only a verifier, built with a slow salted KDF whose parameters travel with the record. Fast unsalted hashes, fixed salts, and home-made iteration loops are vulnerable even when the library itself is sound. Argon2id with a unique salt and a strong memory cost is the current preferred choice, with bcrypt and PBKDF2 as acceptable alternatives. Protect the store with narrow access control and auditing, support lazy rehashing, and combine it with multi-factor authentication.

## Related notes

- [[Password-Hashing]]
- [[Salting]]
- [[Peppering]]
- [[Key-Derivation-Functions-Password]]
- [[Secure-Credential-Storage]]

## References

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [RFC 9106: Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications](https://www.rfc-editor.org/rfc/rfc9106) — A. Biryukov et al., IETF, September 2021. Accessed 2026-11-25.
- [argon2-cffi documentation](https://argon2-cffi.readthedocs.io/) — H. Wu and contributors, current. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines, Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-25.
- [Password Hashing Competition](https://password-hashing.net/) — Password Hashing Competition, 2015. Accessed 2026-11-25.
- [crypt(3) — Linux manual page](https://man7.org/linux/man-pages/man3/crypt.3.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
