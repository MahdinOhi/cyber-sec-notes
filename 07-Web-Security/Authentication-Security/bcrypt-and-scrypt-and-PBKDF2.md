---
title: bcrypt and scrypt and PBKDF2
aliases:
  - Legacy Password Hash Functions
  - bcrypt scrypt PBKDF2 Comparison
tags:
  - web-security
  - authentication
  - passwords
  - cryptography
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# bcrypt and scrypt and PBKDF2

> [!info]+ Key idea
>
> bcrypt, scrypt, and PBKDF2 are established password hashing functions. Argon2id is preferred for new systems, but these three remain important for legacy systems, memory-hard alternatives, and FIPS-compliant environments.

## 1. Fundamentals

This note compares three password hashing functions that predate Argon2. Each is acceptable in the right context, and each has limitations that must be understood before use. The comparison builds on [[Password-KDFs]] and contrasts with [[Argon2id]].

bcrypt was published in 1999. It is based on the Blowfish block cipher and was designed when central processing unit (CPU) cost was the main constraint. Its single tunable parameter is a work factor. Each increment doubles the computation. bcrypt was widely deployed for two decades and remains common in older systems. Its main limitation is a 72-byte input boundary in most implementations.

scrypt was created by Colin Percival in 2009. It was designed to be memory-hard, so an attacker cannot gain a large advantage by using specialized hardware. scrypt has three parameters: cost `N`, block size `r`, and parallelism `p`. It is the OWASP fallback when Argon2id is unavailable. Its parameters are harder to reason about than a single work factor.

PBKDF2 is part of PKCS #5 and was standardized in RFC 2898. It applies a pseudorandom function, usually HMAC, repeatedly to the password and salt. Its cost is the iteration count. PBKDF2 has almost no memory cost, so it is weaker against hardware attacks than memory-hard functions. It remains important because it has FIPS-validated implementations and is permitted by NIST guidance.

The OWASP Password Storage Cheat Sheet gives current settings for each function. For bcrypt, use a work factor of at least ten and enforce a 72-byte password limit. For scrypt, use a cost of two to the power of seventeen, block size eight, and parallelism one. For PBKDF2 with HMAC-SHA-256, use 600,000 iterations. These values were checked on 2026-11-26.

Choosing among them follows a simple order. Use Argon2id when possible. If the platform does not support it, use scrypt. If the system is legacy bcrypt, keep bcrypt with a suitable work factor and plan migration. If compliance requires an approved algorithm, use PBKDF2 with HMAC-SHA-256. Never choose a function because it appears in an old tutorial without checking current guidance.

A key idea for all three is that the algorithm name alone is not enough. Weak parameters can make a strong algorithm ineffective. A bcrypt hash with work factor four is far weaker than one with work factor twelve. Reviewers must inspect the encoded string and the configuration. This is a common source of false confidence in security reviews.

## 2. Architecture and Technical Internals

Each function encodes its parameters into the stored hash string, which allows verification without a separate settings table. The details differ.

bcrypt produces a string with the prefix `$2b$` in current implementations, followed by the work factor, a 22-character salt, and a 31-character digest. Older prefixes such as `$2a$` and `$2y$` appear in legacy data. The work factor is stored as a two-digit number. Verification reads it and performs the matching number of key setup rounds. The 72-byte input limit comes from the Blowfish key schedule.

scrypt produces a string that records `N`, `r`, and `p` along with the salt and digest. Many libraries use a format beginning with `$scrypt$`. The cost `N` must be a power of two. The block size `r` controls the size of each memory block. Parallelism `p` controls the number of independent sequences. The memory used is roughly proportional to `128 * N * r * p` bytes, so the OWASP setting consumes about 16 MiB.

PBKDF2 has no single standard encoding. Libraries often use a format such as `$pbkdf2-sha256$iterations$salt$digest`. Because the underlying hash matters, the record must name it. HMAC-SHA-256 is widely supported and recommended by NIST. PBKDF2-HMAC-SHA1 appears in legacy systems and requires a much higher iteration count.

The following diagram shows how the three functions fit a common verification flow.

```mermaid
flowchart TD
  A["Candidate password"] --> B["Load encoded hash"]
  B --> C{"Algorithm prefix"}
  C -->|bcrypt| D["Read work factor and salt"]
  C -->|scrypt| E["Read N r p and salt"]
  C -->|PBKDF2| F["Read hash iterations and salt"]
  D --> G["Derive with library"]
  E --> G
  F --> G
  G --> H["Constant-time compare"]
```

A modern application may need to verify several families during migration. Keeping the algorithm prefix in the encoded string makes this possible. The verifier dispatches to the matching library function based on the prefix. Application code should not parse or recompute digests itself.

bcrypt pre-hashing is a specialized topic. OWASP describes a pattern for passwords longer than 72 bytes: compute a keyed hash of the password with a pepper, encode the result as a printable string with base64, and then pass that string to bcrypt. The encoding step matters because raw binary may contain a null byte that bcrypt treats as a terminator. OWASP warns that plain SHA-512 pre-hashing without a key can be as weak as plain SHA-512.

Parameter upgrades work through lazy rehash. After a successful verification, the server checks the encoded parameters. If they are below policy, it computes a new hash from the same password and updates the record. For bcrypt this means a higher work factor. For PBKDF2 it means more iterations. This keeps old accounts usable while raising security over time.

> [!important]+ No hand-rolled implementations
>
> Do not write the Blowfish key schedule, the scrypt ROMix function, or the PBKDF2 loop yourself. Use a maintained library. The reference implementations have been reviewed for subtle errors that textbook code often contains.

## 3. Security Analysis

bcrypt is moderate against offline cracking. Its work factor makes guessing expensive on CPUs, but its low memory use leaves a relative advantage to GPUs and ASICs compared with memory-hard functions. Its 72-byte limit is a functional weakness: a long passphrase is silently truncated, so two different long passwords may produce the same verifier. Enforce a maximum length or use the documented pre-hashing pattern.

scrypt is strong against hardware attacks because of memory hardness. Its weakness is parameter complexity. A mistaken `N` that is not a power of two may be rejected by the library, or worse, lead to an unintended configuration. A high `N` also consumes server memory during login. Benchmark before deployment.

PBKDF2 is the weakest of the three against dedicated hardware because it has almost no memory cost. Its iteration count raises cost linearly. Its strength is standards approval and library availability. In FIPS environments it may be the only permitted choice. Use HMAC-SHA-256 rather than HMAC-SHA1, and follow the current iteration guidance.

Common mistakes repeat across all three. Using a fast hash in place of one of them is the worst. Using a strong function with weak parameters is almost as bad. Reusing a salt across users defeats the purpose. Comparing digests in application code leaks timing. Storing a pepper in the same database removes its benefit.

The table below summarizes the comparison.

| Property | bcrypt | scrypt | PBKDF2 |
|---|---|---|---|
| Year introduced | 1999 | 2009 | 2000 |
| Memory hard | No | Yes | No |
| Main parameter | Work factor | Cost N | Iterations |
| OWASP setting | Cost 10 or more | 2^17, r=8, p=1 | 600k HMAC-SHA256 |
| Known limitation | 72-byte input | Parameter complexity | Low memory cost |
| Typical use | Legacy systems | Fallback | Compliance |

Detection of weak configurations is a review exercise. Inspect the encoded hash prefix and parameters. For bcrypt, check that the work factor is at least ten. For scrypt, check that `N` is at least two to the power of seventeen. For PBKDF2, check that iterations are at least 600,000 with HMAC-SHA-256. Add these checks to automated tests so a code change cannot lower them silently.

Impact analysis follows the usual pattern. A weak configuration turns a database leak into account takeover. The harm spreads because users reuse passwords. bcrypt truncation can cause surprising collisions. PBKDF2 with SHA1 and a low count is especially vulnerable to GPU cracking.

Limitations deserve emphasis. None of these functions stops phishing or online guessing without rate limits. None makes a weak password strong. bcrypt and PBKDF2 are not memory-hard. These are storage controls, not complete authentication systems.

## 4. Practical Implementation

The examples use dummy passwords on localhost and maintained libraries.

### Django

Django supports bcrypt and PBKDF2 through hashers. A legacy project may list bcrypt first during a transition.

```python
# settings.py — legacy lab configuration
PASSWORD_HASHERS = [
    "django.contrib.auth.hashers.BCryptSHA256PasswordHasher",
    "django.contrib.auth.hashers.PBKDF2PasswordHasher",
]
```

`BCryptSHA256PasswordHasher` pre-hashes with SHA-256 before bcrypt, which avoids the 72-byte issue in a documented way. Dependencies are Django and the `bcrypt` package. Expected output is a stored string with a bcrypt prefix. A common error is using the plain BCryptPasswordHasher with long passwords. Verify locally by creating a dummy user and inspecting the prefix.

A compliant PBKDF2 configuration uses the built-in hasher:

```python
# settings.py — compliance-oriented lab configuration
PASSWORD_HASHERS = [
    "django.contrib.auth.hashers.PBKDF2PasswordHasher",
]
```

Django's PBKDF2 hasher uses HMAC-SHA-256 and a high iteration count in current releases. Check the encoded string to see the recorded count. Expected output begins with `pbkdf2_sha256`. A common error is assuming a low count from an old article. Verify locally in a shell with `u.set_password("dummy")`.

### Express.js

The `bcrypt` package handles bcrypt with a work factor.

```javascript
// bcrypt-example.js — local lab example
const bcrypt = require("bcrypt");

async function hashAndVerify() {
  const hash = await bcrypt.hash("lab-only-dummy-password", 10);
  const ok = await bcrypt.compare("lab-only-dummy-password", hash);
  return { prefix: hash.slice(0, 7), ok };
}
```

The second argument to `hash` is the work factor. `compare` performs the verification. Dependencies are installed with `npm install bcrypt`. Expected output is a prefix beginning `$2b$` and an `ok` value of true. A common error is using a work factor copied from an old example, such as four. Verify locally with `node bcrypt-example.js`.

Node's standard crypto module provides scrypt:

```javascript
// scrypt-example.js — local lab example
const crypto = require("crypto");

function scryptVerifier(plain, salt) {
  return new Promise((resolve, reject) => {
    crypto.scrypt(plain, salt, 32, { N: 131072, r: 8, p: 1 }, (err, key) => {
      if (err) return reject(err);
      resolve(key.toString("base64"));
    });
  });
}
```

This function uses the OWASP scrypt parameters. `N` is two to the power of seventeen, written as 131072. The salt should be generated with `crypto.randomBytes(16)`. Dependencies are built in. Expected output is a base64 string. A common error is choosing an `N` that is not a power of two, which the library rejects. Verify locally with a small script and a dummy password.

PBKDF2 in Node uses the standard crypto module:

```javascript
// pbkdf2-example.js — local lab example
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

This derives a 32-byte key with 600,000 iterations of HMAC-SHA-256. Expected output is a base64 string. A common error is copying a tutorial that uses 10,000 iterations. Verify locally with a small script.

The vulnerable alternative is a fast unsalted hash:

```javascript
// VULNERABLE — do not use
const weak = crypto.createHash("md5").update(plain).digest("hex");
```

MD5 is fast and broken for this purpose. The secure functions above replace it.

## 5. Advanced Topics

Migration strategy is the most common real-world use of these algorithms. A system built with bcrypt may want to move to Argon2id. Keep both verifiers readable through version tags or encoded prefixes. After a successful login with a bcrypt hash, create an Argon2id hash from the same password and update the record. Track the remaining bcrypt count and alert when it reaches zero.

Pre-hashing decisions need care. Django's `BCryptSHA256PasswordHasher` uses SHA-256 before bcrypt and is a documented approach. The alternative keyed pattern uses base64-encoded HMAC with a pepper. OWASP warns that unkeyed pre-hashing with a single fast hash can reduce security. Prefer a library that implements the pattern for you.

FIPS compliance is a constraint, not a preference. PBKDF2 with HMAC-SHA-256 is approved and appears in NIST guidance. Argon2id and scrypt are not approved. When a system operates under FIPS rules, document the requirement. A reviewer who sees PBKDF2 should understand that it is intentional.

Benchmarking applies to all three. Run local scripts with candidate parameters and measure latency. For scrypt, also measure memory use. Choose settings that fit the load profile. Record the decision. Re-run the benchmark after hardware changes.

Side-channel behavior differs. bcrypt has a fairly uniform memory access pattern. scrypt's access pattern is data-dependent and can leak through cache timing in some contexts. PBKDF2 is simple and regular. In most web deployments the network masks these signals, but co-tenant cloud environments deserve review.

Research on these algorithms is mature. bcrypt has been analyzed for decades and is considered sound within its limits. scrypt has strong memory-hardness properties. PBKDF2 is well understood but weak against hardware. Newer guidance consistently prefers Argon2id. Use these three for the contexts described above rather than as first choices.

> [!note]+ Not executed
>
> Code examples are written for a local lab and were not run during writing. Output prefixes come from library documentation. Confirm package APIs against your installed versions before use.

## Design Decisions and Trade-offs

Choosing a password function is rarely a pure cryptography decision. It is a negotiation between security, compliance, platform support, and operational cost. The three functions in this note illustrate that trade-off well.

bcrypt wins on deployment history. Nearly every language has a stable bcrypt library, and many legacy databases already contain bcrypt hashes. Migrating away costs development time and introduces risk. The pragmatic answer is to keep bcrypt where it exists, raise the work factor, and rehash on successful login. A forced global reset is disruptive and usually unnecessary. If a legacy system uses bcrypt with a low cost, raising the cost for new hashes while keeping the old ones readable is a safe path.

scrypt wins on memory hardness among the older options. It is a good choice when Argon2id is unavailable but hardware resistance still matters. The cost is parameter complexity. A team must understand `N`, `r`, and `p` well enough to choose safe values and benchmark memory use. scrypt is less forgiving of a copy-paste mistake than bcrypt, where a single work factor is easy to inspect.

PBKDF2 wins on approval status. It is the only one of the three with FIPS-validated implementations and explicit NIST support. A regulated organization may have no choice. The security trade-off is real: PBKDF2 has almost no memory cost, so hardware attacks are cheaper. Compensate with a high iteration count, strict rate limits, and MFA. Document the constraint so the design is not judged by the wrong standard.

Across all three, the salt strategy is identical. Let the library generate a unique random salt and encode it with the hash. A shared salt, a username-derived salt, or a counter-based salt defeats the purpose. Add a test that creates two accounts with the same password and asserts different stored values. This single test catches a surprisingly large class of mistakes.

The comparison also teaches a broader lesson about algorithm longevity. A function that was strong when chosen may become weak as hardware improves. Review parameters on a schedule, keep encoded settings readable, and design for lazy upgrades. A system that treats hashing as a one-time decision will eventually fall behind.

Incident response is another practical dimension. When a database leaks, responders need to know which family and parameters protected each account. That determines how quickly an attacker can crack values and whether forced resets are needed. Maintain an inventory of hash versions and the dates they were introduced. A team that cannot answer this question during an incident will either overreact or underreact.

## Practical Rules

- Prefer Argon2id for new systems; use these three only for the stated contexts.
- Use bcrypt cost 10 or more and enforce a 72-byte limit.
- Use scrypt with `N=131072`, `r=8`, `p=1`.
- Use PBKDF2 with HMAC-SHA-256 and 600,000 iterations.
- Keep older hashes readable during migration and rehash after successful login.
- Never implement these algorithms from scratch.
- Inspect encoded strings in tests to confirm parameters.
- Rate-limit login before the expensive derivation.

A final rule is to record why a non-Argon2 algorithm was chosen. Whether the reason is legacy compatibility, library availability, or compliance, a written explanation prevents a future reviewer from treating the choice as a mistake or, worse, changing it without understanding the consequence. Keep the record next to the configuration so it is read when the setting is reviewed. An unlabeled parameter is an invitation to an unnecessary and risky change. Add a short test comment in the configuration file that names the source of the recommendation and the date it was checked. That small note saves a future engineer a long investigation and keeps the review record close to the code it describes. Review it whenever the hashing dependency changes or a new standard is published.

## Summary

bcrypt, scrypt, and PBKDF2 remain relevant for legacy systems, memory-hard fallbacks, and compliance. Argon2id is preferred for new work. Each algorithm needs correct parameters, a unique salt, and delegation to a maintained library. The next note covers [[Password-Policies]].

## References

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 2898: PKCS #5 Password-Based Cryptography](https://www.rfc-editor.org/rfc/rfc2898) — IETF, 2000. Accessed 2026-11-26.
- [RFC 7914: scrypt](https://www.rfc-editor.org/rfc/rfc7914) — IETF, 2016. Accessed 2026-11-26.
- [NIST SP 800-63B-4: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — National Institute of Standards and Technology, final July 2025. Accessed 2026-11-26.
- [Django Password Management Documentation](https://docs.djangoproject.com/en/stable/topics/auth/passwords/) — Django Software Foundation. Accessed 2026-11-26.
- [bcrypt npm package](https://github.com/kelektiv/node.bcrypt.js) — bcrypt project. Accessed 2026-11-26.
- [Node.js Crypto Documentation](https://nodejs.org/api/crypto.html) — Node.js project. Accessed 2026-11-26.
