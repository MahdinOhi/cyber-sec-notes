---
title: Password KDFs
aliases:
  - Password-Based Key Derivation Functions
  - Key Stretching
tags:
  - web-security
  - authentication
  - cryptography
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Password KDFs

> [!info]+ Key idea
>
> A password-based key derivation function turns a low-entropy password into a strong verifier by applying deliberate computational work. The work is tunable and often memory-hard, which makes each guessing attempt expensive for an attacker.

## 1. Fundamentals

A key derivation function (KDF) is an algorithm that produces one or more secret keys from an input secret. A password-based KDF takes a password as its input and stretches it into a value suitable for verification or encryption. The term "key stretching" captures the idea: a short, weak human secret is processed through many expensive steps to produce a value that resists guessing.

A general-purpose hash function such as SHA-256 is not a password KDF. It is fast by design and consumes almost no memory. An attacker with a stolen digest can test billions of candidates per second. A password KDF is slow and often memory-hard. It applies many iterations or a large working set so that each guess costs a meaningful amount of time and memory. The difference is not a minor detail; it is the entire security property.

Four families dominate password storage. Argon2id is the current general recommendation. scrypt is a memory-hard alternative. bcrypt is a legacy workhorse based on the Blowfish cipher. PBKDF2 is the standard choice when FIPS compliance is required. Each accepts a password and a salt, and each exposes a cost parameter that can be raised over time. [[Argon2id]] and [[bcrypt-and-scrypt-and-PBKDF2]] examine the algorithms individually.

A KDF produces the same output for the same inputs. That determinism is what allows verification: the server recomputes the verifier from a candidate password and compares. Determinism is safe here because the salt is unique per user and the output is one-way. An attacker who sees a verifier cannot run the function backward to obtain the password.

Password KDFs also appear outside login systems. They derive encryption keys from passphrases, unlock disk encryption, and protect private key files. The same properties apply: slow derivation, unique salt, and tunable cost. This vault places the algorithm family in `04-Cryptography/` for deeper mathematical treatment and keeps the authentication-focused view here.

The output of a password KDF is not always stored directly. In password storage, libraries encode the salt and parameters with the digest into one string. In key derivation for encryption, the output may be used as an encryption key and discarded after use. The distinction matters for design, but the underlying primitive is the same.

Choosing a KDF is a decision with long consequences. A hash stored today may remain in the database for years. A weak choice creates a liability that lasts until every affected user changes their password. Prefer an algorithm with a published specification, broad library support, and active review. Argon2id meets those criteria.

Entropy is the quantity that KDFs cannot create. A password drawn from a small space has low entropy, and stretching adds work but not new randomness. If a password is one of the ten thousand most common values, an attacker tries those first and the KDF cost only slows the attempt. This is why a breach-password check at creation time is valuable. The KDF protects the storage; the policy protects the input.

The output length of a KDF is also a design choice. For password verification, a digest of 32 bytes is ample. Longer outputs add storage without meaningful security. For encryption key derivation, the output length must match the cipher key size. A common mistake is requesting too few bytes for a key and then padding them, which weakens the result. Use the library default for verification and the exact required length for encryption.

A KDF is different from a random number generator. The KDF takes a password and produces a deterministic value. A random generator produces unpredictable values from entropy. Password systems need both: the generator creates salts and session identifiers, while the KDF creates verifiers. Confusing the two leads to designs that use a password as a source of randomness, which is unsafe.

## 2. Architecture and Technical Internals

A password KDF takes these inputs: the password, a unique salt, cost parameters, and optionally a secret pepper. It produces a fixed-length output. The cost parameters differ by algorithm.

The following diagram shows the common structure.

```mermaid
flowchart TD
  A["Password"] --> K["Password KDF"]
  S["Unique salt"] --> K
  P["Optional pepper"] --> K
  M["Cost parameters"] --> K
  K --> O["Derived verifier"]
  O --> E["Encoded record for storage"]
```

Argon2id defines three cost parameters. Memory cost `m` is the working set in kibibytes. Iteration count `t` is the number of passes. Parallelism `p` is the number of lanes. The OWASP minimum is 19 MiB, two passes, and one lane. RFC 9106 defines the parameters and warns that parallelism does not multiply memory or serve as an iteration count.

scrypt defines cost `N`, block size `r`, and parallelism `p`. The OWASP fallback is `N` of two to the power of seventeen, `r` of eight, and `p` of one. The function fills a large vector with pseudorandom values and then reads it in a pattern that is hard to optimize on specialized hardware.

bcrypt has one work factor. Each increment doubles the number of key setup rounds. Its password input is limited to 72 bytes in most implementations. A longer password is truncated, which is why applications using bcrypt must enforce a limit. OWASP documents a pre-hashing pattern for cases where longer passwords are required.

PBKDF2 applies an HMAC repeatedly. Its cost is the iteration count. The underlying hash must be chosen; HMAC-SHA-256 is widely supported and recommended by NIST. The OWASP recommendation is 600,000 iterations for PBKDF2-HMAC-SHA256, 220,000 for PBKDF2-HMAC-SHA512, and 1,400,000 for PBKDF2-HMAC-SHA1, with the last reserved for legacy systems.

A comparison of the four families is useful:

| Algorithm | Family | Memory hard | Main parameter | Preferred use |
|---|---|---|---|---|
| Argon2id | Argon2 | Yes | Memory, passes, lanes | General default |
| scrypt | KDF | Yes | Cost N, block size | Fallback |
| bcrypt | Cipher-based | No | Work factor | Legacy systems |
| PBKDF2 | HMAC-based | No | Iteration count | FIPS contexts |

Key stretching is the reason iteration counts work. If an attacker must perform one thousand iterations per guess, their throughput drops by a factor of one thousand compared with a fast hash. Raising to one million iterations drops it further. A legitimate user pays the cost once per login, so the trade-off favors the defender.

Encoded output is part of the design. A library usually returns a string that names the algorithm, records the parameters, includes the salt, and holds the digest. This allows one database to contain hashes from several generations. Verification reads the parameters from the string, so raising the cost does not invalidate old accounts. [[Password-Hashing]] describes this pattern in more detail.

> [!important+] Standard parameters
>
> Use published minimums as a floor, not a target. Benchmark on your hardware and raise the cost until login latency reaches the limit your application can tolerate. Check the values against current guidance before each major review.

## 3. Security Analysis

The central threat is offline guessing. An attacker who steals the verifier table tests candidate passwords locally. The KDF sets the cost per guess. A memory-hard function narrows the speed advantage of GPUs and ASICs because each guess needs a large working set. A non-memory-hard function leaves that advantage intact.

Parameter weakness is a common flaw. A configuration of Argon2id with 8 MiB and one pass is technically Argon2id but far weaker than the recommended minimum. Reviewers must inspect parameters, not just algorithm names. Automated tests should assert that new hashes use the expected settings.

Hardware progress erodes old settings. A work factor that was expensive a decade ago may be cheap now. Periodic review is required. Track the date and hardware of each tuning decision so future engineers can judge whether it is still valid.

Timing leaks can occur if application code compares outputs itself. Library verify functions use constant-time comparison. Application code must call them and avoid inspecting the digest. Missing accounts must still trigger a dummy derivation to prevent timing-based enumeration.

Cost-based denial of service is a real risk. A very expensive KDF can be used by an attacker to exhaust server resources. Place rate limits before the derivation and cap input length. This is especially important for unauthenticated login endpoints exposed to the internet.

Implementation errors in custom KDF code are severe. Do not implement the Argon2 compression function, the scrypt ROMix routine, or PBKDF2 loops from a textbook. Use a maintained library that has been reviewed. Hand-written crypto is the most reliable way to introduce a subtle flaw.

The table below maps threats to controls.

| Threat | Root cause | Control |
|---|---|---|
| Offline cracking | Fast hash or low cost | Argon2id at recommended settings |
| GPU advantage | No memory hardness | Argon2id or scrypt |
| Enumeration | Missing account skips work | Dummy derivation |
| Timing leak | Manual comparison | Library verify |
| Resource exhaustion | Expensive KDF exposed | Rate limits and input caps |
| Migration lockout | Old hasher removed | Keep readers and lazy upgrade |

Detection in this area is mostly review and testing. Inspect configuration for the algorithm and parameters. Confirm that a hash string contains expected settings. Confirm that verification uses a library function. Confirm that two identical passwords produce different stored values.

Impact analysis is severe because a weak KDF turns one leak into many takeovers. The affected users often reuse passwords elsewhere, so harm spreads beyond the application. A strong KDF reduces but does not eliminate the impact. Incident response must still invalidate sessions and notify users.

Limitations matter. A KDF does not stop phishing, keyloggers, or online guessing without throttling. It cannot make a very short password strong. It does not replace MFA. Treat it as one layer in a defense stack.

## 4. Practical Implementation

The examples use local dummy data and maintained libraries.

### Django

Django selects the KDF through an ordered list.

```python
# settings.py — local lab configuration
PASSWORD_HASHERS = [
    "django.contrib.auth.hashers.Argon2PasswordHasher",
    "django.contrib.auth.hashers.PBKDF2PasswordHasher",
]
```

The first entry creates new hashes. The others remain readable for verification. Dependencies are Django and `argon2-cffi`. Expected output is a stored string beginning with `argon2`. A common error is listing a weak hasher first. Verify locally with `python manage.py shell` and `u.set_password("dummy")`.

Custom parameters for the Argon2 hasher can be set in a subclass if the defaults do not match policy:

```python
# hashers.py — local lab example
from django.contrib.auth.hashers import Argon2PasswordHasher

class StrongArgon2Hasher(Argon2PasswordHasher):
    memory_cost = 19456
    time_cost = 2
    parallelism = 1
```

Point `PASSWORD_HASHERS` at this class. Expected behavior is that new hashes record these values. A common error is changing parameters without keeping the old hasher available. Verify locally by inspecting the encoded string prefix.

### Express.js

The `argon2` package covers the preferred family.

```javascript
// kdf.js — local lab example
const argon2 = require("argon2");

const OPTS = {
  type: argon2.argon2id,
  memoryCost: 19456,
  timeCost: 2,
  parallelism: 1
};

async function makeVerifier(plain) {
  return argon2.hash(plain, OPTS);
}
```

This function creates a verifier with the OWASP minimum settings. Dependencies are installed with `npm install argon2`. Expected output is an encoded string beginning with `$argon2id$`. A common error is using `argon2i` instead of `argon2id`. Verify locally by printing the prefix only.

Node also exposes PBKDF2 through its standard crypto module for FIPS-oriented deployments:

```javascript
// pbkdf2.js — local lab example
const crypto = require("crypto");

function pbkdf2Verifier(plain, salt) {
  return new Promise((resolve, reject) => {
    crypto.pbkdf2(plain, salt, 600000, 32, "sha256", (err, key) => {
      if (err) return reject(err);
      resolve(key.toString("base64"));
    });
  });
}
```

This function derives a 32-byte key with 600,000 iterations of HMAC-SHA-256, matching the OWASP recommendation. The salt must be unique and generated with `crypto.randomBytes(16)`. Dependencies are the built-in `crypto` module. Expected output is a base64 string. A common error is using a low iteration count copied from an old tutorial. Verify locally with a small script and a dummy password.

The vulnerable alternative is a single fast hash and must never be used:

```javascript
// VULNERABLE — do not use
const weak = crypto.createHash("sha256").update(plain).digest("hex");
```

It has no salt, no cost, and no memory hardness. The secure functions above replace it.

## 5. Advanced Topics

Benchmarking is a required skill. Write a small local script that hashes a dummy password one hundred times with candidate settings and reports the average latency. Run it on hardware similar to production. Choose the strongest settings that fit the latency budget. Record the result with the date. Re-run after major hardware or traffic changes.

FIPS compliance changes the algorithm choice. Argon2id is not approved under Federal Information Processing Standards. PBKDF2 with HMAC-SHA-256 is approved and appears in NIST guidance. When compliance applies, document the requirement so the choice is not mistaken for ignorance of newer algorithms. [[Password-Storage]] discusses the operational side.

Keyed derivation is an advanced option. Some Argon2 libraries accept a secret input, which acts as a pepper. This keeps the secret out of the encoded string. Use the library option rather than manual concatenation. If the library lacks support, follow the documented pre-hashing recipe and encode the intermediate value as a printable string.

Migration between families is possible with lazy upgrade. Keep both verifiers readable through version tags. After a successful login with an old algorithm, compute a new verifier with the preferred KDF and record the version. Over time the database converges. Forced reset is a fallback for records that cannot be migrated.

Key derivation for encryption uses the same functions with different goals. A passphrase-based file encryption tool derives an encryption key from the passphrase and a salt. The derived key is used and discarded, not stored. Authentication notes and encryption notes share the primitive but differ in what they keep. See `04-Cryptography/` for the mathematical treatment.

Research on memory-hard functions remains active. Time-memory trade-off attacks try to trade memory for computation. Argon2id and scrypt were designed to limit these gains. RFC 9106 is the current standard for Argon2. Prefer standards-backed algorithms over novel constructions that lack review.

Operational ownership matters as much as algorithm choice. Assign a named owner to the password configuration. That person reviews parameters each year, tracks library updates, and approves changes. Systems without an owner tend to keep a copied configuration long after the recommendation has changed. The owner should also maintain a short record of why each setting was chosen.

Incident response needs a KDF plan. If a database leak occurs, responders must know which algorithms and parameters were in use so they can estimate cracking risk and decide whether to force resets. Keep an inventory of hash versions and the date each was introduced. This inventory also helps during a migration, because it shows how many accounts remain on an old setting.

Client-side hashing is sometimes proposed as an extra layer. The idea is to hash the password in the browser before sending it, so the server never sees the plaintext. This does not remove the need for server-side hashing, because the hashed value becomes the effective password and must still be protected. It also breaks breach checking and complicates migration. OWASP does not recommend client-side hashing as a substitute for server-side storage.

Finally, consider how a KDF interacts with account recovery. A reset flow that sets a new password must use the same KDF and the same current parameters as registration. A reset endpoint that writes a fast hash creates a back door into an otherwise strong system. Add a test that creates a password through both paths and asserts the encoded strings use the same algorithm.

> [!note]+ Not executed
>
> The code examples are written for a local lab and were not run during writing. Latency claims are not reported because no benchmark was captured. Run the benchmark locally before selecting parameters for a real system.

## Practical Rules

- Choose Argon2id as the default and PBKDF2 only for compliance.
- Use published minimums as a floor, then benchmark and raise the cost.
- Keep the salt random and unique; let the library generate it.
- Use library verify functions and constant-time comparison.
- Keep older hashers readable during migration and rehash after success.
- Rate-limit login before the KDF to prevent resource exhaustion.
- Inspect encoded strings in tests to confirm algorithm and parameters.
- Document parameter decisions with date and hardware.

A final rule is to avoid mixing KDF families without version tags. A table that contains Argon2id, bcrypt, and PBKDF2 hashes needs an explicit record of which settings produced each one, or verification becomes guesswork. Modern libraries encode this, so prefer their format. Review the configuration on every dependency upgrade, because a library may change its defaults between versions. Keep the choice explicit in code so an upgrade cannot silently weaken the verifier. Add a test that fails when the encoded hash does not use the configured algorithm, and run it in continuous integration.

## Summary

Password KDFs stretch weak secrets into strong verifiers through tunable work. Argon2id is the preferred family, scrypt is a fallback, bcrypt is legacy, and PBKDF2 serves compliance needs. Parameters must be benchmarked and reviewed over time. The next note focuses on [[Argon2id]].

## References

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — IETF, 2021. Accessed 2026-11-26.
- [NIST SP 800-63B-4: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — National Institute of Standards and Technology, final July 2025. Accessed 2026-11-26.
- [RFC 2898: PKCS #5 PBKDF2](https://www.rfc-editor.org/rfc/rfc2898) — IETF, 2000. Accessed 2026-11-26.
- [Django Password Management Documentation](https://docs.djangoproject.com/en/stable/topics/auth/passwords/) — Django Software Foundation. Accessed 2026-11-26.
- [Node.js Crypto Documentation](https://nodejs.org/api/crypto.html) — Node.js project. Accessed 2026-11-26.
- [argon2 npm package](https://github.com/ranisalt/node-argon2) — argon2 project. Accessed 2026-11-26.
