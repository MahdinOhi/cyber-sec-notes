---
title: Salting and Peppering
aliases:
  - Password Salts
  - Password Pepper
tags:
  - web-security
  - authentication
  - passwords
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Salting and Peppering

> [!info]+ Key idea
>
> A salt is a unique random value stored with each password hash. A pepper is a shared secret stored outside the database. The salt defeats precomputed tables and makes identical passwords look different; the pepper protects hashes when only the database leaks.

## 1. Fundamentals

Salting and peppering are two related techniques that strengthen stored password verifiers. Both add extra input to the hashing process. They differ in scope and storage. A salt is unique per password and is stored publicly with the hash. A pepper is shared across all passwords and is kept secret outside the database.

A salt solves a specific problem. Without a salt, two users with the same password get the same hash. An attacker who steals the table can spot those users immediately and crack one hash to reveal many passwords. A precomputed rainbow table, which maps common passwords to their hashes, also works against unsalted hashes. Adding a unique random salt before hashing makes each verifier different, so the attacker must guess separately for every account. The cost of a cracking run then grows in direct proportion to the number of users.

A pepper solves a different problem. If an attacker steals only the database through a SQL injection flaw or a leaked backup, they have the hashes and salts but not the pepper. Without the pepper, their guesses produce the wrong verifier, so they cannot crack any password. The pepper turns a single-boundary breach into a harmless event. It does not help if the attacker also compromises the application host where the pepper lives.

Modern password libraries generate salts automatically. A developer using Argon2id through a maintained library normally never creates a salt by hand. The library draws random bytes from the operating system, applies them in the derivation, and includes them in the encoded hash string. Manual salt generation is a common source of mistakes, such as reusing a constant or using a predictable value from a timestamp. [[Password-Hashing]] explains the encoded format.

Peppering is less standardized. Some libraries offer a secret or key option that feeds a pepper into the derivation. Others require the application to combine the pepper with the password before calling the hash function. OWASP describes peppering as a class of strategies rather than a single algorithm. The essential rules are that the pepper is secret, random, shared, and stored separately from the hashes.

The two techniques are complementary, not alternatives. A system should always salt through its library and may add a pepper for extra protection. Salting is mandatory for any password store. Peppering is a defense-in-depth measure that helps against a specific breach scenario. Neither removes the need for a slow memory-hard function.

A helpful analogy is a locked box inside a safe. The salt is a unique label on each box that prevents one key from opening all of them. The pepper is the combination to the safe that holds the boxes. A thief who steals the labels still needs the safe combination. A thief who steals both has everything, so the boxes themselves must be strong.

The history of salting is instructive. Early Unix systems stored passwords with a two-character salt derived from a counter. That was enough to block the simplest lookup tables of the time but far too small by modern standards. The lesson is that a salt must scale with the attacker's storage and computing power. A sixteen-byte random salt is cheap today and remains safe for the foreseeable future.

Peppering has a shorter history in web applications and more variation in practice. Some teams implement it as an HMAC over the password before hashing. Others rely on a keyed mode in the password KDF. Both are valid when the secret stays outside the database. What matters is consistency: every hash and every verification must use the same construction. A mix of keyed and unkeyed hashes in one table requires version tags to tell them apart.

## 2. Architecture and Technical Internals

A salt must be unique and random. Uniqueness means no two password hashes share a salt. Randomness means the salt is drawn from a cryptographically secure random source, not from a counter, a timestamp, or a user identifier. The salt does not need to be secret. It is stored inside the encoded hash and is available to anyone who can read the database.

The recommended salt length depends on the algorithm. Argon2id libraries typically use 16 bytes. That produces a huge space of possible salts, so collisions are effectively impossible. A longer salt adds storage but little security. A shorter salt, such as four bytes, increases the chance that two users share one by accident.

The following diagram shows how salt and pepper enter the derivation.

```mermaid
flowchart TD
  A["Password"] --> H["KDF library"]
  S["Per-user random salt"] --> H
  P["Shared secret pepper"] --> H
  H --> E["Encoded hash with salt"]
  E --> D["User database"]
  P --> K["Secret manager outside database"]
  D --> B["Backup with hashes and salts"]
  K --> C["Backup with separate access control"]
```

The password, salt, and pepper all feed the KDF. The encoded hash retains the salt but not the pepper. The pepper lives in a secret manager. Database backups contain salts and hashes but not the pepper, which is the property that makes peppering useful.

Verification follows the reverse path. The server loads the encoded hash, extracts the salt and parameters, retrieves the pepper from the secret manager, and calls the library verification function with the candidate password. The library recomputes the digest and compares it in constant time. The pepper must be identical to the one used at creation, or every verification fails. This is the main operational risk of peppering.

Some libraries support a keyed mode. In that mode the pepper is passed as a separate argument and mixed into the internal state. This is the cleanest approach because the library handles the details. When a library has no keyed mode, OWASP documents a pre-hashing pattern: compute a keyed hash of the password with the pepper, encode the result as a printable string, and pass that string to the password KDF. Encoding matters because some KDFs stop at a null byte in raw binary input.

A pepper should not be stored in the same table as hashes, in a configuration file committed to source control, or in a frontend bundle. Good locations include a secret manager, a platform environment variable with restricted access, or a hardware security module. The pepper needs its own backup and access policy. If it is lost, every password must be reset.

Pepper rotation requires versioning. Add a version tag to the stored record and keep the old pepper until all users have been rehashed. During verification, select the pepper by version. After a successful check with an old pepper, recompute the hash with the current pepper and update the version. This is the same lazy migration pattern used for cost parameters. Without versioning, rotation causes a global lockout.

> [!important]+ Public salt, secret pepper
>
> It is safe and normal for the salt to be public. It is dangerous for the pepper to be public. Confusing the two leads either to storing a pepper in the hash string or to hiding a salt that does not need hiding.

## 3. Security Analysis

Salting addresses two threats. The first is the rainbow table, a precomputed mapping from passwords to hashes. A unique salt makes such a table useless because the attacker must compute a separate table for every salt. The second is the detection of password reuse across accounts. With unique salts, two users with the same password produce different verifiers, so an attacker cannot tell they share a secret without cracking both.

The quality of a salt matters. A constant salt across all users gives the appearance of salting without the benefit. A salt derived from the username is predictable and lets an attacker precompute targeted tables. A salt generated from a weak random source may repeat. Use the operating system random source through the library.

Peppering addresses the database-only breach. This is a common scenario because SQL injection and leaked backups expose the user table without necessarily exposing environment secrets. In that scenario, a pepper stops all offline guessing. The limitation is clear: a full host compromise often exposes both. Peppering is therefore defense in depth, not a replacement for a strong KDF.

Pepper loss is a serious availability risk. If the secret is deleted or rotated without migration, every verification fails. There is no way to recover the original passwords from the hashes. The only remedy is a global reset. Plan rotation carefully and keep an audited copy in a secure store.

Pepper leakage has a different impact. If the pepper leaks but the database does not, the attacker still needs hashes. If both leak, the pepper adds no protection and the KDF becomes the only defense. This is why a strong Argon2id configuration remains mandatory even when a pepper is used.

Timing and comparison issues are handled by the library. Application code should not assemble digests manually or compare them with `===`. If a pre-hashing pattern is required, follow the documented recipe exactly. OWASP warns that a raw binary digest may contain a null byte that truncates the input in bcrypt, and that unkeyed pre-hashing with SHA-512 can be as weak as plain SHA-512.

Multi-tenant deployments have a scope decision. A single pepper across all tenants means a breach in one tenant's configuration may affect all. A pepper per tenant limits blast radius but increases key management work. Choose based on the isolation model and document the mapping.

The table below compares the two techniques.

| Property | Salt | Pepper |
|---|---|---|
| Scope | Unique per password | Shared across passwords |
| Visibility | Stored with hash | Kept secret |
| Main threat addressed | Rainbow tables and reuse detection | Database-only breach |
| Loss consequence | Verification fails for one account | Verification fails for all accounts |
| Rotation | New salt on every rehash | Requires versioning and migration |
| Mandatory | Yes | No, defense in depth |

Detection of salt problems comes from tests. Create two users with the same password and assert the stored hashes differ. Inspect a sample of hashes and check that no two share a salt prefix. Pepper problems are operational: alert on a sudden rise in verification failures, which suggests a pepper mismatch after a deployment.

Limitations must be stated. Salting and peppering do not make weak passwords strong. They do not stop phishing or online guessing without rate limits. They do not protect credentials in transit. They are storage controls inside a larger authentication design.

## 4. Practical Implementation

The examples use dummy data on localhost. They rely on library features rather than custom cryptography.

### Django

Django salts automatically through its hashers. No application code is needed for the salt.

```python
# local lab example — confirm salts differ
from django.contrib.auth import get_user_model
User = get_user_model()
a = User(username="demo1"); a.set_password("same-dummy-password"); a.save()
b = User(username="demo2"); b.set_password("same-dummy-password"); b.save()
print(a.password[:60])
print(b.password[:60])
```

Both users choose the same password, but the encoded hashes contain different salts and therefore differ. Dependencies are Django and a local database. Expected output is two different strings with the same algorithm prefix. A common error is storing a salt in a separate column and reusing it across users. Verify locally in a Django shell against a test database.

A pepper can be added with a custom hasher that mixes a secret from the environment. A minimal pattern delegates to the built-in hasher after appending the pepper:

```python
# hashers.py — local lab example, concept sketch
import os
from django.contrib.auth.hashers import Argon2PasswordHasher

class PepperArgon2Hasher(Argon2PasswordHasher):
    algorithm = "pepper_argon2"

    def encode(self, password, salt, **params):
        pepper = os.environ["PEPPER"]
        return super().encode(password + pepper, salt, **params)

    def decode(self, encoded):
        decoded = super().decode(encoded)
        decoded.algorithm = self.algorithm
        return decoded

    def verify(self, password, encoded):
        pepper = os.environ["PEPPER"]
        return super().verify(password + pepper, encoded)
```

This sketch keeps the pepper in the environment and out of the database. In production, use a secret manager and add versioning. Dependencies are Django and the environment variable. Expected behavior is that hashes verify only when the pepper is present. A common error is changing the pepper without rehashing, which locks out all users. Verify locally by setting `PEPPER` to a dummy value, hashing, and checking that verification fails when the variable changes.

### Express.js

The `argon2` package supports a secret option in recent versions.

```javascript
// hashing.js — local lab example
const argon2 = require("argon2");
const pepper = process.env.PEPPER; // dummy value in local lab

async function hashWithPepper(plain) {
  return argon2.hash(plain, {
    type: argon2.argon2id,
    memoryCost: 19456,
    timeCost: 2,
    parallelism: 1,
    secret: Buffer.from(pepper, "utf8")
  });
}
```

The `secret` option mixes the pepper into the derivation without changing the encoded string. Dependencies are installed with `npm install argon2`. Expected output is an encoded string beginning with `$argon2id$` that does not contain the pepper. A common error is concatenating the pepper into the stored string; the library option avoids that. Verify locally by printing the prefix only.

Verification must use the same pepper:

```javascript
// verify.js — local lab example
async function verifyWithPepper(hash, plain) {
  return argon2.verify(hash, plain, {
    secret: Buffer.from(process.env.PEPPER, "utf8")
  });
}
```

This call recomputes the digest with the pepper and compares in constant time. If the pepper changes, verification fails for every user. Expected output is a boolean. A common error is omitting the option on verification, which silently returns false for all passwords. Verify locally with a small script that hashes and then verifies a dummy value.

The vulnerable pattern is shown for contrast:

```javascript
// VULNERABLE — do not use
const salt = "fixed-salt-for-all-users";
const weak = require("crypto").createHash("sha256").update(salt + password).digest("hex");
```

This uses a constant salt and a fast hash. Every user with the same password gets the same digest, and a rainbow table works. The secure pattern above replaces it.

## 5. Advanced Topics

Pepper versioning is the most important operational detail. Store a version number alongside the encoded hash, or embed it in a custom prefix. Keep a small set of active peppers during rotation. During verification, pick the matching pepper. After success, rehash with the current version. Once no records use an old version, retire that pepper from the secret manager. Track the count per version as a metric.

Hardware security modules change the threat model. An HSM can hold the pepper and perform the keyed operation internally, so the key never appears in application memory. The application sends the password and receives a derived value. This resists host compromise better than an environment variable. It also adds latency and cost, so it is reserved for high-value systems.

Key hierarchy design matters in large organizations. A root key in an HSM derives per-service peppers, and each service derives per-tenant peppers if isolation requires it. Rotating the root does not require rotating every derived secret at once if the hierarchy is designed well. Document the hierarchy and the rotation procedure before launch.

Compliance can constrain pepper use. Some standards require that keys used for protection be managed under specific controls. A pepper is a key, so treat it accordingly: generate it with approved randomness, restrict access, log use, and rotate on a schedule. A pepper stored as a plain environment variable may not satisfy a strict auditor.

Multi-region systems need consistent pepper access. If a user's hash was created in one region with a local pepper, another region cannot verify it without the same secret. Either share the pepper through the secret manager with strict access control, or keep authentication regional and replicate only non-sensitive profile data. Decide before deployment; retrofitting is painful.

Research questions around peppering are mostly operational rather than cryptographic. The benefit depends on the breach scenario. If attackers commonly steal both code and data, peppering adds little. If database-only leaks dominate, it adds a lot. Review incident data when deciding whether the complexity is justified.

> [!note]+ What was not verified
>
> The Django custom hasher is a concept sketch. Production code needs versioning, key management, and tests. The `secret` option in `argon2` should be confirmed against the installed package version before use. No live run was captured while writing.

## Practical Rules

- Generate salts only through the KDF library.
- Assert in a test that two users with the same password get different hashes.
- Store the pepper in a secret manager, never in the database or source.
- Use the library keyed mode when available.
- Version peppers before any rotation and migrate with lazy rehash.
- Alert on a sharp rise in verification failures after a secret change.
- Keep a strong KDF even when a pepper is in use.
- Document the key hierarchy and the backup policy for the pepper.

A final review rule is to treat the pepper as a production credential. Restrict who can read it, rotate it on a defined schedule, and include it in incident response. A pepper that nobody owns will eventually be lost during a routine secret cleanup.

## Summary

Salts are unique, public, and stored with the hash. Peppers are shared, secret, and stored outside the database. Salts defeat rainbow tables and hide password reuse; peppers protect against a database-only breach. Both require a strong KDF underneath. The next note covers [[Password-KDFs]] as a family.

## References

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-63B-4: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — National Institute of Standards and Technology, final July 2025. Accessed 2026-11-26.
- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — IETF, 2021. Accessed 2026-11-26.
- [Django Password Management Documentation](https://docs.djangoproject.com/en/stable/topics/auth/passwords/) — Django Software Foundation. Accessed 2026-11-26.
- [argon2 npm package](https://github.com/ranisalt/node-argon2) — argon2 project. Accessed 2026-11-26.
- [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
