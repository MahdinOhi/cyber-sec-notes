---
title: Password Hashing
aliases:
  - Password Hash Verification
  - Slow Hash for Passwords
tags:
  - web-security
  - authentication
  - passwords
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Password Hashing

> [!info]+ Key idea
>
> Password hashing converts a password into a verifier with a deliberately slow, memory-hard function. The verifier lets a server check a guess without storing the secret, and the high cost makes offline guessing expensive.

## 1. Fundamentals

Password hashing is the process of deriving a fixed-length verifier from a password using a slow key derivation function (KDF). The function is deterministic for a given password, salt, and set of parameters. Given the verifier, an attacker cannot easily recover the password. Given a candidate password, the server can compute a verifier and compare it with the stored one.

A cryptographic hash function such as SHA-256 is one-way and fast. One-wayness is useful, but speed is harmful for passwords. An attacker who steals a table of SHA-256 digests can test billions of guesses per second using graphics processing units (GPUs). A password KDF such as Argon2id is one-way and deliberately slow and memory-hard. Each guess consumes a controlled amount of time and memory, which limits how many guesses an attacker can test per second and per dollar of hardware.

The term "password hashing" is sometimes used loosely for any one-way transform of a password. In this vault it means the use of an approved password KDF: Argon2id, scrypt, bcrypt, or PBKDF2. General-purpose hashes are not acceptable for this purpose. The distinction matters because a student may see SHA-256 used correctly for file integrity and wrongly assume it is suitable for passwords.

Three properties define a good password hash. It must be one-way, so the password cannot be recovered from the verifier. It must be salted, so identical passwords produce different verifiers and precomputed tables do not apply. It must be tunable in cost, so the work per guess can rise as hardware improves. Memory hardness is an additional property that reduces the advantage of specialized hardware. Argon2id provides all four.

Hashing is not encryption. Encryption is reversible with a key. Hashing has no decryption step. When a user forgets a password, the system cannot send it back; it can only reset it. Applications that offer "recover your password" are actually performing a reset, which is why the reset flow must be secured. See [[Account-Recovery-and-Password-Reset]].

The cost of hashing appears twice. It is paid once during registration or password change, and once on every login. Designers tune the cost so login remains fast for users but expensive for attackers. This is possible because legitimate users perform one derivation, while an attacker must perform one per guess. A setting that adds 50 milliseconds to login is invisible to a user but adds decades of work to a cracking run across a large password space.

Password hashing is only one part of storage. The salt, the pepper, and the database design also matter. [[Password-Storage]] covers the storage boundary, and [[Salting-and-Peppering]] covers salt and pepper mechanics. This note focuses on the derivation and comparison step itself.

## 2. Architecture and Technical Internals

A password KDF takes four inputs: the password, a salt, a set of cost parameters, and in some designs a secret pepper. It produces a digest. Libraries encode the parameters, salt, and digest into one string. The following diagram shows the derivation and verification paths.

```mermaid
flowchart TD
  A["Password from user"] --> H["KDF library"]
  S["Random salt"] --> H
  C["Cost parameters"] --> H
  P["Optional pepper"] --> H
  H --> E["Encoded hash string"]
  E --> D["Database storage"]
  D --> V["Verification on login"]
  F["Candidate password"] --> V
  V --> R["Constant-time boolean result"]
```

During registration, the library generates a salt, applies the cost parameters, and returns an encoded string. During login, the server passes the stored string and the candidate password to the verification function. The library parses the parameters from the encoded string, recomputes the digest, and returns a boolean.

Argon2id has three main cost parameters. Memory cost `m` is the total memory in kibibytes. Iterations `t` is the number of passes over the memory. Parallelism `p` is the number of lanes. The OWASP recommended minimum is `m=19456`, `t=2`, and `p=1`. RFC 9106 defines these parameters and notes that increasing parallelism does not multiply the memory cost or act as an iteration count. Argon2id mixes data-dependent and data-independent memory access, which gives a balance between resistance to side-channel leaks and resistance to GPU attacks.

bcrypt is based on the Blowfish cipher and has a single work factor. Each increment of the work factor doubles the work. Its input is limited to 72 bytes in most implementations. scrypt uses a cost parameter `N`, a block size `r`, and a parallelism parameter `p`. PBKDF2 applies an HMAC repeatedly; its cost is the iteration count, and HMAC-SHA-256 is the widely supported underlying function. These four algorithms are compared in [[bcrypt-and-scrypt-and-PBKDF2]], and the family is introduced in [[Password-KDFs]].

The encoded string is an interface between the library and the database. A typical Argon2id encoded hash begins with `$argon2id$`, followed by the version, parameters, a base64 salt, and a base64 digest. Because the parameters are embedded, the server does not need a separate table of settings. It also means a single database can hold hashes produced by different generations of settings.

Constant-time comparison is essential. A normal string comparison may stop at the first differing byte. The time it takes then reveals how many leading bytes matched. An attacker can measure that time over many requests and recover the digest byte by byte, then forge a matching value. Password libraries implement comparison with a routine that takes the same time for all inputs of the same length. Application code should call `verify` and never compare digests itself.

Rehashing uses the same encoded-string design. After a successful verification, the server checks whether the hash used current parameters. If not, it computes a new hash from the already-supplied password and updates the record. This is called lazy upgrading. It avoids a global reset and migrates the database as users log in. The rehash must happen only after a successful check, never before.

Verification order also matters for account enumeration. If a username does not exist, the server should still perform a derivation with a dummy hash. Otherwise the response for a missing account returns faster than the response for a real account, and an attacker can enumerate users by timing. The dummy hash should use the same parameters as a real one.

> [!important]+ Library rule
>
> Always call the hash and verify functions of a maintained library. Do not implement the Argon2 compression function, the bcrypt key schedule, or a constant-time compare by hand. The code you skip is exactly the code that is hard to get right.

## 3. Security Analysis

The primary attack on password hashes is offline guessing. The attacker obtains the encoded hashes and tests candidate passwords locally. The cost per guess is set by the KDF. A fast hash offers almost no resistance. A slow memory-hard hash raises the cost substantially. The attacker still wins if the password is short or common, so breach checks and length rules remain important.

Hardware advantage is the reason memory hardness matters. GPUs and application-specific integrated circuits (ASICs) can run simple hash loops in parallel. Memory-hard functions require large working sets, which are expensive to replicate on such hardware. This narrows the gap between a defender's server and an attacker's cracking rig. Argon2id and scrypt are memory-hard; PBKDF2 and bcrypt are not, though their sequential structure still limits some parallelism.

Timing attacks target the comparison step. A non-constant-time compare leaks information. Because password verification happens over a network, measurement noise makes the attack harder, but it is still a real risk on fast local networks and inside data centers. Library verify functions remove the problem.

Denial of service is a cost-side risk. If a KDF is tuned too expensive, an attacker can send many login requests and consume central processing unit (CPU) and memory on the server. Rate limiting must sit in front of the KDF. Apply a per-address and per-account limit before deriving a hash. Also cap request body size so an attacker cannot send enormous passwords to waste memory.

Truncation and encoding errors weaken hashes. bcrypt silently truncates at 72 bytes in many libraries, so two long passwords that share the first 72 bytes become the same verifier. Enforce a maximum input length when using bcrypt. When pre-hashing to avoid the limit, encode the intermediate digest as base64 before passing it to bcrypt, because a raw digest may contain a null byte that bcrypt treats as a terminator. OWASP documents this pitfall.

Migration errors can lock out users. Removing an old hasher from the configuration before all hashes are upgraded makes those accounts unverifiable. Keep older hashers readable until monitoring shows no remaining accounts on them. Track the distribution of hash versions as an operational metric.

The table below summarizes algorithm properties.

| Algorithm | Memory hard | Tunable cost | Known limit | Guidance |
|---|---|---|---|---|
| Argon2id | Yes | Memory, passes, lanes | Newer library support | Preferred |
| scrypt | Yes | Cost, block size, lanes | Parameter complexity | Fallback |
| bcrypt | No | Work factor | 72-byte input | Legacy only |
| PBKDF2 | No | Iterations | Needs HMAC choice | FIPS contexts |

Detection of hashing flaws is mostly a review activity. Search the codebase for `md5`, `sha1`, and `sha256` near password fields. Check that no verification uses `===` on digests. Confirm that a test with two accounts sharing a password produces different stored strings. Confirm that the plaintext does not appear in the database.

Impact analysis is straightforward. Weak hashes turn one database leak into many account takeovers, both locally and on other sites where users reused passwords. Strong hashes reduce the immediate yield but do not make a breach harmless. Sessions created before the breach may still be valid, so plan for session invalidation as part of incident response.

Limitations deserve emphasis. Hashing protects stored verifiers, not credentials in transit and not credentials typed into a phishing page. It does not stop keyloggers or malicious browser extensions. It cannot make a one-character password strong. Combine it with transport security, rate limits, MFA, and monitoring.

## 4. Practical Implementation

The examples use dummy values on localhost and delegate all cryptography to libraries.

### Django

Django exposes hashing through helper functions on the user model.

```python
# local lab example
from django.contrib.auth import get_user_model
User = get_user_model()
u = User(username="demo")
u.set_password("lab-only-dummy-password")
print(u.password)
```

`set_password` calls the first hasher in `PASSWORD_HASHERS`, generates a salt, and stores one encoded string. Expected output starts with `argon2`. A common error is assigning a raw string to `u.password`, which stores plaintext. Verify locally by printing the prefix, not the full password.

Verification uses `check_password`:

```python
# local lab example
from django.contrib.auth.hashers import check_password
ok = check_password("lab-only-dummy-password", u.password)
print(ok)
```

This function parses the algorithm from the encoded string, calls the matching hasher, and performs a constant-time comparison. It returns a boolean. Dependencies are Django and `argon2-cffi`. Expected output is `True`. A common error is calling the hash function directly instead of the check function, which produces a new salt and always fails. Verify locally in a Django shell.

The vulnerable pattern is shown for contrast and must never be used:

```python
# VULNERABLE — do not use
import hashlib
weak = hashlib.sha256(b"lab-only-dummy-password").hexdigest()
```

This value is fast to compute and easy to crack. The secure pattern above replaces it. There is no legitimate new use of a bare SHA-256 digest for passwords.

### Express.js

The `argon2` package exposes both operations.

```javascript
// hashing.js — local lab example
const argon2 = require("argon2");

async function hashAndCheck() {
  const hash = await argon2.hash("lab-only-dummy-password", {
    type: argon2.argon2id,
    memoryCost: 19456,
    timeCost: 2,
    parallelism: 1
  });
  const ok = await argon2.verify(hash, "lab-only-dummy-password");
  return { prefix: hash.slice(0, 12), ok };
}
```

This function hashes a dummy password with the OWASP minimum parameters and verifies it. It returns only the prefix of the hash, never the secret. Dependencies are installed with `npm install argon2`. Expected output is an object whose `ok` value is true. A common error is using `argon2.argon2i` instead of `argon2id`, which has different side-channel properties. Verify locally with `node hashing.js`.

A lazy upgrade wrapper checks the encoded prefix before rehashing:

```javascript
// upgrade.js — local lab example
async function verifyAndUpgrade(hash, plain) {
  const ok = await argon2.verify(hash, plain);
  if (!ok) return { ok: false, newHash: null };
  const needsUpgrade = !hash.startsWith("$argon2id$m=19456,t=2,p=1");
  const newHash = needsUpgrade
    ? await argon2.hash(plain, {
        type: argon2.argon2id,
        memoryCost: 19456,
        timeCost: 2,
        parallelism: 1
      })
    : null;
  return { ok: true, newHash };
}
```

This code verifies first and only rehashes on success. The caller updates the database when `newHash` is not null. A common error is rehashing before verification, which lets an attacker overwrite a good hash with a hash of a wrong password. Verify locally by passing an old hash and checking that a new one is returned only after a correct password.

## 5. Advanced Topics

Cost tuning is a measurement problem. Run a benchmark on production-like hardware and record the median and ninety-fifth percentile verification time. Choose the highest settings that keep the peak load acceptable. Recheck quarterly because hardware changes. Document the decision with the date and the measured latency so future reviewers understand why a value was chosen.

FIPS compliance changes the answer. Argon2id is not approved under Federal Information Processing Standards. When a system must use approved algorithms, PBKDF2 with HMAC-SHA-256 and at least 600,000 iterations is the OWASP recommendation. Record the compliance requirement in the design document. Do not let a future engineer replace it with Argon2id without understanding the constraint.

Side-channel resistance differs among Argon2 variants. Argon2i uses data-independent access and resists cache-timing leaks better. Argon2d uses data-dependent access and resists time-memory trade-offs better. Argon2id combines both and is the recommended variant. Do not substitute Argon2i for Argon2id in a password context; OWASP explicitly warns against it for the recommended parameter set.

Keyed hashing adds a pepper. Some libraries support a secret option that feeds a key into the derivation. This keeps the pepper outside the hash string. When available, prefer the library option over manual concatenation. If the library has no support, follow the documented pre-hashing pattern rather than inventing a scheme.

Multi-factor systems change the value of perfect hashing. When a strong second factor is required, the impact of a password breach is lower. This is an argument for MFA, not for weaker hashes. An attacker may target accounts without MFA, so the hash still matters for the whole population.

Research continues on attacks against memory-hard functions. Time-memory trade-off attacks try to reduce memory use at the cost of extra computation. Argon2id was designed with these in mind. Review new cryptanalysis before changing parameters, and rely on standards bodies rather than blog posts for the final judgment. RFC 9106 is the current reference for Argon2.

Operational metrics help. Track the count of active hash versions, the average verification time, and the rate of successful lazy upgrades. A stuck upgrade rate may indicate that users are not logging in or that a bug prevents rehashing. Alert on the appearance of any forbidden hash prefix, such as `$1$` for MD5-crypt, in a new account record.

> [!note]+ What this note did not test
>
> The code examples are written for localhost lab use and were not executed against a live database during writing. Output prefixes such as `argon2` are described from library documentation, not captured from a run. Verify them locally before relying on them.

## Practical Rules

The following rules are a compact checklist for reviews.

- Use Argon2id unless a compliance rule requires PBKDF2.
- Let the library generate the salt and encode the parameters.
- Verify through the library and never compare digests in application code.
- Verify before any lazy rehash, and update the stored string only after success.
- Keep older hashers readable during migrations and track the remaining count.
- Place rate limits in front of the KDF to prevent cost-based denial of service.
- Enforce an input limit when using bcrypt because of its 72-byte boundary.
- Never log a submitted password or a raw digest.

Two additional rules concern operations. First, treat the encoded hash as sensitive data even though it is not a plaintext secret. An attacker can work on it offline, so restrict read access and include it in breach response planning. Second, document the parameter choice with the date and the hardware used for measurement. A value without context looks arbitrary and may be changed carelessly.

A final rule concerns testing. Add an automated test that creates two users with the same password and asserts that their stored strings differ. Add a second test that verifies a correct password succeeds and a wrong one fails. Add a third test that confirms no plaintext value appears in the stored string. These three tests catch the most common implementation mistakes without needing a penetration test, and they are cheap enough to run on every build. Keep them in the authentication test suite so a refactor cannot silently weaken storage.

## Summary

Password hashing uses a slow memory-hard KDF to turn a password into a verifier. Argon2id with 19 MiB, two passes, and one lane is the current preference. The encoded string carries the parameters, which supports lazy upgrades. Comparison must be constant-time and delegated to a library. The next note covers [[Salting-and-Peppering]].

## References

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — IETF, 2021. Accessed 2026-11-26.
- [NIST SP 800-63B-4: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — National Institute of Standards and Technology, final July 2025. Accessed 2026-11-26.
- [Django Password Management Documentation](https://docs.djangoproject.com/en/stable/topics/auth/passwords/) — Django Software Foundation. Accessed 2026-11-26.
- [argon2 npm package](https://github.com/ranisalt/node-argon2) — argon2 project. Accessed 2026-11-26.
- [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
