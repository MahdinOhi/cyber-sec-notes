---
title: Secure Credential Storage
aliases:
  - Credential Protection Design
  - Secrets Management
tags:
  - linux
  - passwords
  - defense
  - storage
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Secure Credential Storage

> [!info]+ Key idea
>
> Secure credential storage is a system property, not a single algorithm. It combines a memory-hard KDF, unique salts, an out-of-band pepper, narrow access control, encryption where appropriate, auditing, and a tested incident response plan.

> [!note+] Capstone note
>
> This note brings together [[Password-Storage]], [[Password-Hashing]], [[Salting]], and [[Peppering]]. The cryptographic primitives are treated in `04-Cryptography/Hashing-and-MAC/Password-Storage-Design.md`.

## Introduction

Earlier notes in this domain examined individual controls: salting prevents precomputation, a slow KDF raises the cost of each guess, and a pepper makes a database-only theft insufficient. Secure credential storage is what happens when those controls are combined with operational practice. A strong KDF configured in a file that anyone can read is not secure storage. A pepper stored in the same database as the verifiers is not a pepper.

The goal is defence in depth. If one layer fails, another should still protect the credentials. If the database is stolen, the pepper and KDF slow the attacker. If the application server is compromised, the external secret store should limit what can be extracted. If an insider reads the table, auditing should record it and the verifiers should still be hard to use.

The threat model must be explicit. We assume attackers can read the credential database, may read application configuration, may exploit SQL injection, and may steal backups. We assume they cannot read a hardware security module's key material. We also assume that at some point a user's password will be weak, so the design must cope with that reality.

This note presents a reference architecture, the controls at each layer, practical Linux examples, and an incident response view. It is a design guide rather than a single recipe, because deployment constraints differ.

## Reference architecture

The architecture separates the verifier store from the secret store and places an authentication service between applications and both stores.

```mermaid
flowchart TD
    APP["Application"] --> AUTH["Authentication service"]
    AUTH --> VDB["Verifier database"]
    AUTH --> SEC["Secret store or HSM"]
    VDB --> REC["Verifier records with salts and parameters"]
    SEC --> PEP["Pepper and encryption keys"]
    AUD["Audit log"] <-- "records all access" --> AUTH
    BAK["Encrypted backups"] <-- "separate key control" --> VDB
    OPS["Operations team"] --> AUD
```

The verifier database holds algorithm identifiers, parameters, salts, and derived values. The secret store holds the pepper and any keys used for encryption. The authentication service is the only component that reads both. Applications ask it to verify credentials rather than reading the store directly. Audit logs capture every access. Backups are encrypted with keys held outside the database environment.

This separation reduces the number of components that can see everything. It also creates a clear place to implement policy: the authentication service can rehash verifiers, enforce breached-password checks, and emit telemetry.

## Layer one: the verifier record

Every record should carry its own algorithm identifier, cost parameters, salt, and derived value. Self-describing records allow algorithms and parameters to change over time without a global migration. A schema with separate columns makes it easy to query which records still use an old algorithm.

The salt must be unique and generated with a cryptographically secure source. Sixteen bytes is a sensible default. The KDF should be Argon2id with memory and iteration costs chosen from local benchmarks, or bcrypt or PBKDF2 where constraints require them. Deprecated formats such as DES-crypt and unsalted hashes should be flagged and migrated.

A pepper can be supplied through the secret field of Argon2 or by an HMAC step before derivation. Because a lost pepper makes verification impossible, it must be versioned. Each record stores the pepper version so that rotation can proceed lazily.

## Layer two: the secret store

The pepper and encryption keys belong outside the database. Options in increasing order of protection:

A configuration file with restrictive permissions is the simplest but weakest option. If the application and database share a host, a host compromise exposes both.

Environment variables keep secrets out of source files but are visible to process inspection and may be captured in crash dumps or orchestration metadata.

A managed secret store such as HashiCorp Vault or a cloud key management service provides access control, auditing, and rotation. It introduces a dependency on an external service.

A hardware security module holds keys in tamper-resistant hardware and exposes cryptographic operations without revealing the key. It gives the strongest separation at the highest cost and complexity.

Whichever option is used, generate secrets with a secure random source, never commit them to source control, and rotate them with a versioning scheme. Add secret scanning to the continuous integration pipeline so that accidental commits are caught.

## Layer three: storage encryption and file permissions

Encryption at rest protects database files, backups, and snapshots from someone who obtains the physical or virtual disk without the key. It does not protect against an attacker who can query the running database with legitimate credentials. It is still worthwhile because stolen backups are a common source of breaches.

On Linux, file permissions are the first line of defence for local secret files. A pepper file readable only by the service account can be created with:

```bash
sudo install -o svc -g svc -m 600 /dev/null /etc/labapp/pepper.key
sudo head -c 32 /dev/urandom | base64 | sudo tee /etc/labapp/pepper.key > /dev/null
sudo ls -l /etc/labapp/pepper.key
```

`install` creates the file with the right owner and mode, `head` reads 32 random bytes, `base64` makes them printable, and `tee` writes the result. The final listing should show mode 600 owned by the service account. Never print the pepper to a shared terminal; the listing shows metadata only. In production, generate and store the pepper in a managed secret store instead of a local file.

Backups of the credential store must be encrypted with a separate key and stored in a different trust domain. A backup restored onto a test server with default credentials is a classic way to expose verifiers. Track which backups exist and destroy them securely when they expire.

## Layer four: access control and auditing

Only the authentication service should read verifiers. Reporting tools, analytics jobs, and administrators should work with aggregated data instead. Where administrative access is necessary, require a second factor and log the session.

Database auditing should record reads of the verifier table, especially bulk reads and access outside maintenance windows. Alert on a query that returns an unusually large number of rows or on a new client connecting to the database. Encrypt audit logs and store them where the application cannot modify them, so that an attacker cannot erase evidence.

Linux auditd can watch local files containing secrets. A rule such as:

```text
-w /etc/labapp/pepper.key -p rwa -k pepper_access
```

records reads, writes, and attribute changes to the pepper file. Search the audit log with `ausearch -k pepper_access`. This is a lab example; policy should be defined centrally in production.

## Comparing storage options

The following table summarises where each control helps. It is a design aid, not a scoring system.

| Control | Stops database-only theft | Stops application compromise | Stops online guessing |
|---|---|---|---|
| Unique salt | Partly, by blocking tables | No | No |
| Slow memory-hard KDF | Yes, by raising cost | No | Partly, through latency |
| Pepper outside database | Yes | No | No |
| HSM-held pepper | Yes | Mostly | No |
| Rate limiting | No | No | Yes |
| Multi-factor authentication | No | No | Yes |
| Encryption at rest | Partly, for offline disk theft | No | No |
| Audit and alerting | No | Detects | Detects |

No single row covers every column. The design is secure because the rows overlap.

## Security analysis

### Attack scenarios

A SQL injection reads the users table. The attacker gets salts, parameters, and derived values but not the pepper. Offline guessing is expensive and the pepper blocks it entirely if the KDF uses the secret field correctly. Audit logs show the bulk read.

A web application server is compromised. The attacker can read the pepper from its runtime environment and call the authentication service. The HSM variant limits what they can extract, and audit logs show the unusual access. Multi-factor authentication still protects individual accounts.

A database backup is found on a misconfigured storage bucket. Encryption at rest with a separate key prevents use. If the backup is unencrypted, the verifiers are exposed but salts and the pepper remain protective.

An insider with legitimate database access copies the verifier table. Auditing detects the volume. The pepper and KDF limit what they can do with it. Access reviews should have prevented the privilege in the first place.

### Common mistakes

Storing the pepper in the same database is the most frequent design error. Using a global salt defeats per-account uniqueness. Choosing a KDF cost from a tutorial without measuring causes either weak protection or outages. Omitting the algorithm identifier makes migration painful. Logging the password or pepper during debugging exposes the strongest secrets. Forgetting to encrypt backups undermines every other control.

## Practical lab build

The following sequence builds a small secure verifier store using maintained libraries, entirely with dummy data. It is a teaching model, not production code.

```bash
python3 -m venv ~/secure-store-venv
source ~/secure-store-venv/bin/activate
python -m pip install argon2-cffi
```

```python
import os
from argon2.low_level import hash_secret, verify_secret, Type

# Dummy pepper supplied from the environment in this lab.
pepper = os.environ.get("LAB_PEPPER", "dummy-lab-pepper").encode()
password = b"lab-only-dummy-1"
salt = os.urandom(16)

verifier = hash_secret(
    secret=password,
    salt=salt,
    time_cost=3,
    memory_cost=65536,
    parallelism=4,
    hash_len=32,
    type=Type.ID,
    secret_arg=pepper,
)

verify_secret(verifier, password, secret_arg=pepper)
print("verified with lab pepper")
print("verifier prefix:", verifier.decode().split("$")[1])
```

The output confirms verification and shows the algorithm prefix. The verifier contains the parameters and salt, so a database row can store it as a single field. Check the low-level API signature in your installed version; parameter names have changed across releases. If `secret_arg` is unavailable, use an HMAC step with the `hmac` module before calling the high-level API.

To demonstrate lazy rehashing, create a second verifier with a larger memory cost and replace the stored value only after a successful verification. This is the migration pattern described in [[Password-Hashing]].

## Incident response view

When a credential store is suspected compromised, determine which controls held. If verifiers were unsalted or used a fast hash, assume complete compromise and force resets immediately. If a strong memory-hard KDF was used with a pepper that is not in the stolen data, offline cracking may be infeasible and resets can be prioritised.

Preserve logs of access to the verifier store and the secret store. Identify which accounts were accessed and whether sessions were hijacked. Revoke sessions, reset credentials, and require re-enrolment of second factors where appropriate. Notify affected users and warn about credential stuffing against other services. Review why the control failed and update the architecture.

## Advanced topics

### Zero-standing-privilege access

Instead of granting persistent database access to administrators, use just-in-time access that requires approval and expires automatically. This reduces the chance that a compromised administrator account can read verifiers. Combined with session recording, it creates an auditable trail.

### Key rotation without downtime

Versioned peppers and encryption keys allow rotation without locking out users. New records use the current version; old records are converted on next login. A background job can convert inactive accounts over time. Once no records reference an old version, the old secret can be destroyed. Test the process in a lab before using it in production.

### Multi-tenant isolation

When one platform hosts many organisations, separate keys per tenant limit the blast radius of a compromise. The tenant identifier selects the key at verification time. Key management becomes more complex but the reduction in impact is significant for high-value tenants.

### Regulatory and audit considerations

Standards such as PCI DSS and ISO 27001 require protection of authentication data and evidence of access control. Document the architecture, the parameter choices, the rotation schedule, and the incident procedure. Auditors look for evidence that controls are applied, not just described.

## A review checklist

A design review can be reduced to a set of concrete questions.

Does every verifier carry its own algorithm identifier, parameters, and salt? If any are implicit, migration will break old records.

Is the salt unique and generated from a secure source? Duplicate or deterministic salts remove a core property.

Is the KDF memory-hard with parameters measured on production-like hardware? A cost that causes timeouts will be bypassed.

Is the pepper stored outside the database and versioned for rotation? A pepper in the same store as the verifiers is not a pepper.

Can any component other than the authentication service read the verifier table? Remove unnecessary grants and audit the rest.

Are backups encrypted with separately controlled keys, and has a restore been tested without exposing data to a development environment?

Are reads of the verifier and secret stores logged to a location the application cannot modify?

Is there a rehearsed incident procedure covering resets, session revocation, and notification?

Answering no to any question identifies a concrete improvement. The checklist is deliberately short so that it can be used at each design review rather than once at launch.

## Failure modes to watch for

Configuration drift is common: a parameter changed in one environment but not another leaves inconsistent protection. Secrets in source control remain in history even after removal. Overly broad service accounts let a compromise of one component read both stores. Unmonitored read replicas create an invisible copy of the verifier database. Each of these has a straightforward control, but only if the architecture is reviewed periodically.

## Relationship to the wider system

Credential storage does not exist in isolation. Logging, monitoring, backup, and identity governance all touch it. A change to any of those systems can weaken storage without changing a single line of authentication code, which is why the architecture should be reviewed whenever a neighbouring system is replaced.

## Summary

Secure credential storage combines self-describing verifier records with unique salts, a memory-hard KDF, an out-of-band pepper, narrow access control, encryption at rest, auditing, and a tested response plan. No single control covers every threat; the layers overlap. Keep secrets in a managed store where possible, version them for rotation, protect backups, and audit every read of the verifier table. Build and test the design in a lab with dummy data before deploying it.

## Related notes

- [[Password-Storage]]
- [[Password-Hashing]]
- [[Salting]]
- [[Peppering]]
- [[Multi-Factor-Authentication]]

## References

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — A. Biryukov et al., IETF, September 2021. Accessed 2026-11-25.
- [HashiCorp Vault documentation](https://developer.hashicorp.com/vault/docs) — HashiCorp, current. Accessed 2026-11-25.
- [auditctl(8) — Linux manual page](https://man7.org/linux/man-pages/man8/auditctl.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-25.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- `04-Cryptography/Hashing-and-MAC/Password-Storage-Design.md` — this vault, accessed 2026-11-25.
