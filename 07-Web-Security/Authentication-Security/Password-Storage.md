---
title: Password Storage
aliases:
  - Secure Password Storage
  - Password Verifier Storage
tags:
  - web-security
  - authentication
  - passwords
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Password Storage

> [!info]+ Key idea
>
> Password storage means keeping a verifier that is expensive to attack offline. Use a slow, memory-hard key derivation function with a unique salt per user, and keep any pepper outside the database. Never store a plaintext or reversibly encrypted password.

## 1. Fundamentals

Password storage answers one question: what exactly should the database hold after a user creates a password? The correct answer is a verifier produced by a slow key derivation function (KDF). A verifier is a value that lets the server check a candidate password without ever revealing the original. The most common verifier is the output of Argon2id combined with a random salt and encoded into one string.

The wrong answers are common in old systems. Plaintext storage writes the password directly. Reversible encryption stores the password under a key so it can be decrypted. A fast general-purpose hash such as SHA-256 stores a digest that can be tested billions of times per second on graphics hardware. All three are unacceptable for new systems. The OWASP Password Storage Cheat Sheet states this rule plainly and names Argon2id, scrypt, bcrypt, and PBKDF2 as the acceptable families.

Why not encrypt? Encryption is reversible by design. If the application can decrypt a password, then an attacker who gains the same access can too. A key management mistake exposes everything at once. Hashing is one-way, so even a full database theft does not hand the attacker usable passwords. The only remaining attack is guessing, and a slow memory-hard function makes guessing expensive.

Why not a fast hash? A fast hash such as SHA-256 was designed to be fast. That property is useful for file integrity and useless for passwords. An attacker with a stolen table can test enormous numbers of candidates per second. A password KDF is deliberately slow and memory-hard, which means each guess consumes time and memory. This changes the economics of cracking.

A salt is a unique random value added to each password before derivation. It ensures that identical passwords produce different verifiers, so an attacker cannot spot users who share a password. It also defeats rainbow tables, which are precomputed lookup tables of hashes for common passwords. Modern libraries generate and store the salt inside the encoded hash string, so developers rarely handle it directly. [[Salting-and-Peppering]] explains the details.

A pepper is a secret value shared across all passwords and stored outside the database. It is appended to the password before hashing. If an attacker steals only the database, they cannot test guesses without the pepper. This adds a second storage boundary. The pepper must not be committed to source control or stored in the same table as the hashes.

Storage design is part of a larger authentication system. Registration creates the first verifier. Login checks it. Password change replaces it. Account deletion removes it. Each stage must use the same library and the same current parameters. Inconsistent implementations are a common source of weakness.

A useful way to reason about storage is to list what an attacker gets at each level of access. A read-only database leak exposes encoded hashes and salts. With a pepper held elsewhere, the attacker cannot test guesses. Without a pepper, they can test guesses at a rate set by the KDF. A full application host compromise may expose the pepper and the database, so the attacker can test guesses with full parameters. A full backup compromise that includes both is the worst case. A good design slows the attacker at every level and limits which single mistake causes total loss.

The format of the stored string also matters for operations. Because the parameters are embedded, an operator can look at a hash and tell which generation it belongs to. That helps during incident response. It also supports a mixed fleet during upgrades, where some accounts have old hashes and others have new ones. A system that stores parameters in a separate configuration table loses this property and must guess which settings produced each hash.

One more concept is verifier hiding. Some systems store a hash of the verifier or use a keyed function so that even the hash cannot be used directly. This is related to peppering and adds another secret to manage. It is useful in high-security environments but complicates recovery and migration. For most applications, Argon2id plus a pepper in a secret manager is sufficient and easier to operate correctly.

## 2. Architecture and Technical Internals

An encoded hash is a compact record of everything needed to verify a password later. A typical Argon2id encoded string contains the algorithm name, the version, the memory cost, the iteration count, the parallelism, the salt, and the digest. Because the parameters travel with the hash, an application can raise its standards without breaking existing accounts.

The following diagram shows where the verifier lives in the storage architecture.

```mermaid
flowchart TD
  A["New password from client"] --> B["Trusted KDF library"]
  P["Pepper from secret manager"] --> B
  R["Random salt from library"] --> B
  B --> C["Encoded hash string"]
  C --> D["User table in primary database"]
  P --> E["Secret store outside database"]
  D --> F["Backup with hashes only"]
  E --> G["Backup with separate access control"]
```

The password, a random salt, and the pepper enter the KDF. The library produces one encoded string. That string goes into the user table. The pepper lives in a separate secret store with its own access control and backup policy. A database backup therefore contains hashes but not the pepper, which limits the damage from a leaked backup.

The verification path is the reverse. The server loads the encoded string, extracts the parameters, and calls the library with the supplied password and the pepper. The library recomputes a digest and compares it with the stored digest in constant time. Application code should never perform that comparison itself.

Cost parameters control the work per guess. For Argon2id, the OWASP guidance is a minimum of 19 MiB of memory, two iterations, and one lane of parallelism. RFC 9106 defines these parameters and offers a higher-memory option for very sensitive contexts. For scrypt, the guidance is a cost of two to the power of seventeen, block size eight, and parallelism one. For bcrypt, use a work factor of at least ten and enforce a 72-byte input limit. For PBKDF2 with HMAC-SHA-256, use at least 600,000 iterations. These numbers were checked against the OWASP cheat sheet on 2026-11-26.

Parameter choice is a performance trade-off. Higher memory and more iterations increase login latency and server cost. The right value is the highest setting the system can tolerate at peak load. Measure before choosing. A setting that makes login take several seconds will push users toward insecure workarounds and may enable denial of service through expensive login requests. Apply rate limits before the KDF where possible.

Database schema design is straightforward. The user table stores an identifier and one encoded hash column. It does not store a separate salt column when the library encodes the salt. It does not store a password history table with previous values. Keeping fewer copies reduces exposure. If a system must prevent password reuse across changes, store verifiers of the last few passwords using the same KDF and compare them through the library.

Hash upgrading is a key operational property. Because the parameters are inside the encoded string, the server can support several generations at once. Django lists its hashers in order and uses the first for new hashes while still verifying older ones. A successful login with an outdated hash triggers a rehash with the current setting. This is described further in [[Password-Hashing]].

> [!important]+ Storage boundary rule
>
> The pepper belongs in a secret manager, an environment variable secured by the platform, or a hardware security module. It does not belong in the application database, a configuration file committed to git, or a client-side bundle.

## 3. Security Analysis

The main threat to stored passwords is offline cracking. An attacker obtains a copy of the user table through a backup leak, a SQL injection flaw, or a compromised host. The attacker then tests candidate passwords locally. The speed of that test depends on the KDF and on the hardware available to the attacker. A slow memory-hard function with a unique salt raises the cost per guess by orders of magnitude compared with a fast hash.

A second threat is the database-only breach. If the application uses a pepper stored elsewhere, an attacker with only the database cannot even begin useful guessing. This is why peppering is valuable despite being simple. The limitation is that a full host compromise may expose both the database and the pepper. In that case the pepper adds little, but the KDF still slows the attacker.

A third threat is hash comparison errors. A naive equality check can leak timing information. Modern password libraries include a constant-time comparison, so application code should delegate the entire verification. Do not extract the digest and compare it in application code.

A fourth threat is weak input handling. If a long password is truncated silently, two different passwords may become one. bcrypt has a 72-byte limit in most implementations, so applications using it must enforce that limit explicitly or pre-hash with a base64-encoded HMAC before bcrypt, as described by OWASP. Argon2id does not have the same practical limit, which is another reason to prefer it.

A fifth threat is overwriting during migration. A bulk migration that converts old hashes to new ones without the original password is impossible with a one-way function. The only safe migration is lazy upgrading at login, or a forced password reset. Any tool that claims to convert hashes in bulk without credentials is either wrong or storing something it should not.

The table below compares storage choices.

| Storage choice | Offline cracking cost | Reversible | Verdict |
|---|---|---|---|
| Plaintext | None | Yes | Forbidden |
| Reversible encryption | None with key | Yes | Forbidden |
| SHA-256 with salt | Very low | No | Forbidden for new systems |
| bcrypt cost 10 | Moderate | No | Legacy only |
| scrypt 2^17, r=8, p=1 | High | No | Acceptable fallback |
| PBKDF2 600k HMAC-SHA256 | High | No | Use when FIPS required |
| Argon2id 19 MiB, t=2, p=1 | High and memory-hard | No | Preferred |

Detection is limited because storage flaws are design flaws. They surface during code review, dependency scanning, and penetration tests. A reviewer should grep for fast hash functions near password fields. A test can create two accounts with the same password and verify that the stored strings differ. A second test can confirm that the plaintext value does not appear anywhere in the database.

Impact analysis is severe. A database of weak hashes usually leads to account takeover across the same service and across other services where users reused passwords. Attackers also sell such databases. The long tail of harm lasts for years because passwords persist in human memory.

Limitations matter. A strong KDF cannot protect a password that an attacker already knows through phishing. It cannot protect sessions that were issued before a breach. It does not help if the application logs plaintext on the login route. Storage is one layer and must be combined with transport security, rate limits, and monitoring.

## 4. Practical Implementation

Both examples use dummy data on localhost and call trusted libraries.

### Django

Django handles encoded hashes through its user model. The default hasher in current releases is Argon2id.

```python
# settings.py — verify the ordered hashers
PASSWORD_HASHERS = [
    "django.contrib.auth.hashers.Argon2PasswordHasher",
    "django.contrib.auth.hashers.PBKDF2PasswordHasher",
]
```

This list means new hashes use Argon2id while existing PBKDF2 hashes still verify. Dependencies are Django with the `argon2-cffi` package installed. Expected result is that `user.password` begins with `argon2`. A common error is removing older hashers before all users have logged in, which locks those users out.

Set a strong password through the model API:

```python
# shell example — local lab only
from django.contrib.auth import get_user_model
u = get_user_model().objects.create(username="demo")
u.set_password("lab-only-dummy-password")
u.save()
print(u.password[:40])
```

`set_password` generates a random salt, calls the configured hasher, and stores one encoded string. Never assign to `u.password` directly. Expected output is a string beginning with `argon2$`. A common error is copying the plaintext into the field during data seeding. Verify locally with `python manage.py shell` against a local SQLite database.

A pepper can be added with a custom hasher that mixes a secret from the environment before delegating to Argon2id. Keep the pepper in the environment, not in the database. If a custom hasher is used, document that losing the pepper makes all hashes unverifiable.

### Express.js

The `argon2` package produces and verifies encoded strings.

```javascript
// hashing.js — local lab example
const argon2 = require("argon2");

async function storePassword(plain) {
  return argon2.hash(plain, {
    type: argon2.argon2id,
    memoryCost: 19456,  // 19 MiB
    timeCost: 2,
    parallelism: 1
  });
}
```

This function uses Argon2id with the OWASP minimum parameters. It returns one encoded string that includes the salt and settings. Dependencies are installed with `npm install argon2`. Expected input is a plaintext string from a local test form. Expected output is a string beginning with `$argon2id$`. A common error is passing an options object with the wrong key names, which the library rejects with a clear error. Verify locally by hashing and printing the prefix, never the password.

Verification delegates the whole check:

```javascript
// verify.js — local lab example
async function checkPassword(hash, plain) {
  try {
    return await argon2.verify(hash, plain);
  } catch (err) {
    return false;
  }
}
```

`argon2.verify` parses the encoded string, recomputes the digest, and compares in constant time. It returns a boolean. Catching errors and returning false keeps the caller simple and avoids leaking parse details. A common error is comparing the hash string with the password string using `===`. Verify locally with a small script that hashes a dummy value and then checks it.

The vulnerable alternative is included for contrast and must never be used:

```javascript
// VULNERABLE — do not use
const crypto = require("crypto");
function weakHash(plain) {
  return crypto.createHash("sha256").update(plain).digest("hex");
}
```

SHA-256 is fast and unsalted here, so an attacker can test huge numbers of guesses. The secure alternative above replaces it. There is no scenario in a new application where `weakHash` is acceptable.

## 5. Advanced Topics

Secret management for peppers is an operational discipline. A pepper should be generated with a cryptographic random source, stored in a dedicated secret manager, and rotated with a documented procedure. Rotation is harder than for other secrets because every stored hash depends on the old pepper. A common approach is to include a version tag in the encoded record and try the matching pepper during verification. Lazy rehash then moves users to the new pepper over time.

Backup strategy needs the same separation. Database backups contain hashes. Pepper backups live in a different system with different access control and retention. An operator who can restore a database backup should not automatically be able to read the pepper. This separation is what makes peppering worthwhile.

Multi-tenant systems must isolate hashes. A single pepper shared across all tenants means a breach in one tenant affects all. Prefer a pepper per tenant or per deployment, with the mapping held in the secret manager. The trade-off is operational complexity. Document the key hierarchy before launch.

Hardware-backed storage raises the bar further. A hardware security module (HSM) can hold the pepper and perform the HMAC operation without exposing the key. The application sends the password to the module and receives a derived value. This design resists host compromise better than an environment variable. It also adds latency and cost.

Compliance shapes algorithm choice. PBKDF2 is approved under Federal Information Processing Standards (FIPS) and appears in NIST guidance, so regulated environments may require it even though Argon2id is the stronger general choice. The OWASP cheat sheet recommends PBKDF2 with HMAC-SHA-256 and 600,000 iterations when FIPS compliance is required. Document the reason for the choice so future reviewers do not treat it as an oversight.

Migration from a legacy hash needs a clear plan. Keep the old verifier readable, verify with the old parameters on success, and immediately write a new hash with current settings. Force a reset only for accounts that cannot be migrated safely, such as those with unknown salts. Communicate the reason to users and avoid downtime.

Research on password hashing continues. The Argon2 family won the 2015 Password Hashing Competition, and RFC 9106 standardizes it. Newer work explores memory-hard functions that resist trade-off attacks more strongly. Until a successor has broad library support and standards approval, Argon2id is the practical default. When a new recommendation appears, wait for library implementations and standards bodies to converge before changing production systems. Early adoption of an unproven KDF creates more risk than staying with a well-reviewed one.

> [!warning]+ Do not build a custom hash format
>
> Use the encoding produced by a maintained library. A custom format invites parsing bugs and makes library upgrades risky. The encoded string is an interface; treat it as one.

## Summary

Password storage means keeping a slow, salted verifier and, optionally, a pepper held outside the database. Argon2id with 19 MiB, two iterations, and one lane is the current preferred setting. Fast hashes, plaintext, and reversible encryption are unacceptable. Because parameters live inside the encoded hash, systems can upgrade gradually. The next note covers [[Password-Hashing]] mechanics.

## References

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — IETF, 2021. Accessed 2026-11-26.
- [NIST SP 800-63B-4: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — National Institute of Standards and Technology, final July 2025. Accessed 2026-11-26.
- [Django Password Management Documentation](https://docs.djangoproject.com/en/stable/topics/auth/passwords/) — Django Software Foundation. Accessed 2026-11-26.
- [argon2 npm package](https://github.com/ranisalt/node-argon2) — argon2 project. Accessed 2026-11-26.
- [NIST FIPS 140-3](https://csrc.nist.gov/projects/fips-140-3) — National Institute of Standards and Technology. Accessed 2026-11-26.
