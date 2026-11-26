---
title: Argon2id
aliases:
  - Argon2id Password Hashing
  - Argon2 Memory-Hard Hash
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

# Argon2id

> [!info]+ Key idea
>
> Argon2id is the recommended password hashing algorithm. It is memory-hard, so each guess consumes a large working set, and it mixes data-dependent and data-independent access to resist both GPU attacks and side-channel leaks.

> [!important]+ Standards note
>
> Argon2 is standardized in RFC 9106, published by the IETF in 2021. The OWASP Password Storage Cheat Sheet recommends Argon2id with at least 19 MiB of memory, two iterations, and one lane of parallelism. Both facts were checked on 2026-11-26.

## 1. Fundamentals

Argon2 is a password hashing function that won the Password Hashing Competition in 2015. The competition was created because older functions such as bcrypt and PBKDF2 were designed before modern graphics processors (GPUs) and application-specific integrated circuits (ASICs) became common. The goal was a function that makes password guessing expensive across many kinds of hardware.

The Argon2 family has three variants. Argon2d uses data-dependent memory access, which gives strong resistance to time-memory trade-off attacks but leaves some side-channel risk. Argon2i uses data-independent access, which resists side-channel leaks better but is less resistant to trade-offs. Argon2id combines both. It starts with a data-independent phase and then uses a data-dependent phase. This hybrid design is why OWASP recommends the id variant for password storage.

Memory hardness is the defining property. A memory-hard function requires a large working set of random access memory during computation. A GPU has many arithmetic units but limited memory per unit, so it cannot run many instances of a memory-hard function in parallel. This narrows the speed advantage that specialized hardware otherwise gives an attacker. Argon2 fills a memory matrix with pseudorandom values and then reads from it in a pattern that is hard to predict or compress.

Argon2id is a key derivation function, not a general hash. It takes a password, a salt, cost parameters, and an optional secret. It produces a digest. The same inputs always produce the same output, which is what allows verification. The output is one-way, so an attacker cannot derive the password from the digest. [[Password-KDFs]] places Argon2id in the wider family.

The algorithm uses BLAKE2b as its internal compression function. BLAKE2b is a fast, modern hash with good security margins. Argon2 builds on it by adding the large memory matrix and the iterative passes. Students do not need to implement BLAKE2b; the point here is that Argon2 is built from reviewed primitives rather than a custom design.

The main reason to choose Argon2id over older functions is the combination of memory hardness and side-channel resistance. bcrypt has a small memory footprint. PBKDF2 has almost none. scrypt is memory-hard but has more complex parameter interactions. Argon2id provides a single well-defined recommended configuration. That simplicity reduces configuration mistakes.

Argon2id is not approved under Federal Information Processing Standards (FIPS). A regulated environment may be required to use PBKDF2 instead. This is a compliance constraint, not a statement that PBKDF2 is stronger. Document the reason in the design record so future reviewers do not "fix" the choice. [[bcrypt-and-scrypt-and-PBKDF2]] compares the alternatives.

The competition background explains why the hybrid variant exists. When Argon2 was designed, Argon2d offered the best resistance to time-memory trade-off attacks, but its data-dependent memory access could leak information through cache timing. Argon2i fixed the leak but gave attackers a cheaper trade-off. The designers combined them so that the early passes are data-independent and the later passes are data-dependent. Students who understand this history rarely confuse the variants.

Another point is that Argon2id is a key derivation function, so it can produce output for purposes other than password verification. A keyed mode can derive an encryption key from a passphrase. The same parameters apply. The authentication use case stores the verifier; the encryption use case typically discards the key after use. Confusing the two leads to designs that store keys they should not keep.

Library support is part of the algorithm choice. Argon2id is available in Django, Node.js, Python, Go, Java, and many other ecosystems. Broad support reduces the chance of a bespoke implementation. When evaluating a language, check that the library exposes Argon2id explicitly and that it is maintained. A wrapper around an old C library may not support the current RFC 9106 version.

## 2. Architecture and Technical Internals

Argon2id has three cost parameters. Memory cost `m` sets the total memory in kibibytes. Iteration count `t` sets the number of passes over the memory. Parallelism `p` sets the number of lanes. The OWASP minimum is `m=19456`, `t=2`, and `p=1`. The following diagram shows how these inputs produce a verifier.

```mermaid
flowchart TD
  A["Password"] --> H["Argon2id"]
  S["Unique salt 16 bytes"] --> H
  M["Memory cost m"] --> H
  T["Iterations t"] --> H
  L["Lanes p"] --> H
  K["Optional secret pepper"] --> H
  H --> O["Encoded hash string"]
  O --> D["Database"]
```

The library generates a salt, applies the parameters, and returns one encoded string. A typical string begins with `$argon2id$`, followed by the version, the parameters, a base64 salt, and a base64 digest. Because the parameters are inside the string, verification reads them automatically and a mixed-generation database remains usable.

Internally, Argon2 builds a memory matrix divided into lanes and slices. It fills the matrix with initial blocks derived from the password and salt using BLAKE2b. It then performs passes over the matrix. In the first pass, Argon2id uses data-independent indexing, which means the memory addresses do not depend on secret data. In later passes, it uses data-dependent indexing, which makes trade-off attacks harder. Each block is combined with others through the compression function.

Parallelism has a specific meaning that students often misunderstand. Increasing `p` adds lanes so the function can use more central processing unit (CPU) cores. It does not multiply the total memory cost and it does not act as an iteration count. OWASP explicitly warns about this. To make an attacker work harder, raise memory `m` or iterations `t`, not parallelism. Raising `p` is mainly a way to use available cores on the server.

RFC 9106 defines two parameter sets. The first is the minimum recommended for general use, which is 19 MiB, two iterations, and one lane. The second is a higher-memory option intended for high-value keys, using 64 MiB of memory with specific settings. Most password stores use the first set. Choose the higher option only after benchmarking on production-like hardware.

The internal version matters. RFC 9106 describes version 0x13. Older implementations may use version 0x10, which has known weaknesses. A library should produce the current version. Check the encoded string during testing. Verify through the library so it can parse the version correctly.

Verification recomputes the digest from a candidate password using the stored salt and parameters, then compares in constant time. The library handles the comparison. Application code must never extract the digest and compare it with `===`. [[Password-Hashing]] explains why timing leaks matter.

> [!important]+ Parameter misconception
>
> Raising parallelism does not make a password harder to crack. Memory cost and iteration count do. Set `p` to match available CPU cores, and spend the security budget on `m` and `t`.

## 3. Security Analysis

Argon2id resists GPU cracking through memory hardness. A GPU has high arithmetic throughput but limited memory bandwidth per core. Each Argon2id instance needs a working set measured in megabytes, so the number of concurrent guesses is limited. This changes the economics of a cracking attack compared with SHA-256 or PBKDF2.

It resists time-memory trade-off attacks through its data-dependent phase. An attacker may try to use less memory by recomputing values, but that costs extra computation. Argon2id is designed so the product of time and memory stays high. This is an active research area and the reason RFC 9106 specifies the parameters carefully.

It resists side-channel leaks through its data-independent first phase. In a side-channel attack, an observer infers secret data from timing or cache behavior. Argon2i was designed for this; Argon2id inherits the property in its first half. The data-dependent second half restores trade-off resistance without exposing the whole computation.

Weak parameters are the most common practical problem. A configuration that uses 8 MiB and one pass is not following the recommendation. Reviewers must inspect the encoded string, not just the algorithm name. Automated tests can assert that new hashes contain `m=19456,t=2,p=1`.

Denial of service is the cost-side risk. A high-memory hash consumes server memory for each concurrent login. An attacker who sends many login requests can exhaust memory. Rate limits must sit in front of the KDF, and input size must be capped. Monitor memory usage on authentication servers during load tests.

Keyed mode adds a pepper. Some Argon2 libraries accept a secret input that is mixed into the derivation. Use this instead of concatenating a pepper into the password when the library supports it. The encoded string remains unchanged, so the pepper stays outside the database. [[Salting-and-Peppering]] covers pepper management.

The table below compares Argon2id with its variants.

| Variant | Access pattern | Trade-off resistance | Side-channel resistance | Recommendation |
|---|---|---|---|---|
| Argon2d | Data-dependent | High | Lower | Not for passwords |
| Argon2i | Data-independent | Lower | High | Legacy niche |
| Argon2id | Hybrid | High | High | Preferred |

Detection of misconfiguration comes from encoded-string inspection. Write a test that creates a hash and checks that it begins with `$argon2id$` and contains the expected parameter values. Alert if any new account record uses an older version prefix. Track the distribution of versions as an operational metric.

Impact analysis is straightforward. A strong Argon2id configuration greatly slows offline cracking but does not make a weak password safe. If a user chooses a value from a common list, the attacker tries it first and the cost per guess is paid only a few times. Breach checks at password creation remain important. Hashing and policy work together.

Limitations must be stated. Argon2id does not protect credentials in transit, stop phishing, or replace MFA. It is not FIPS approved. It requires a maintained library and careful parameter management. Treat it as the strongest general choice for storage, not as a complete authentication system.

## 4. Practical Implementation

Both examples use dummy passwords and localhost. They delegate all cryptography to libraries.

### Django

Current Django releases use Argon2id as the default hasher.

```python
# settings.py — local lab configuration
PASSWORD_HASHERS = [
    "django.contrib.auth.hashers.Argon2PasswordHasher",
    "django.contrib.auth.hashers.PBKDF2PasswordHasher",
]
```

The first entry creates new hashes. The second remains readable for older accounts. Dependencies are Django and `argon2-cffi`, installed with `pip install django argon2-cffi`. Expected output is a stored string beginning with `argon2`. A common error is removing the PBKDF2 hasher before old hashes are upgraded. Verify locally with a shell command that creates a dummy user and prints the first 40 characters of the password field.

A custom hasher can set explicit parameters:

```python
# hashers.py — local lab example
from django.contrib.auth.hashers import Argon2PasswordHasher

class LabArgon2Hasher(Argon2PasswordHasher):
    algorithm = "argon2"
    memory_cost = 19456
    time_cost = 2
    parallelism = 1
```

Keeping the same `algorithm` value ensures compatibility with Django's decoder. Point `PASSWORD_HASHERS` at this class. Expected behavior is that new hashes record the stated settings. A common error is changing the algorithm string, which makes Django unable to find the decoder. Verify locally by inspecting an encoded hash.

Set and check a password through the model API:

```python
# local lab example
from django.contrib.auth import get_user_model
from django.contrib.auth.hashers import check_password
u = get_user_model()(username="demo")
u.set_password("lab-only-dummy-password")
print(u.password[:50])
print(check_password("lab-only-dummy-password", u.password))
```

`set_password` generates a salt and uses the first hasher. `check_password` verifies through the matching hasher with a constant-time comparison. Expected output is a prefix string and `True`. A common error is assigning the password as a plain attribute. Verify locally in a Django shell against a local database.

### Express.js

The `argon2` package provides Argon2id hashing and verification.

```javascript
// argon.js — local lab example
const argon2 = require("argon2");

const OPTS = {
  type: argon2.argon2id,
  memoryCost: 19456,
  timeCost: 2,
  parallelism: 1
};

async function hashAndVerify() {
  const hash = await argon2.hash("lab-only-dummy-password", OPTS);
  const ok = await argon2.verify(hash, "lab-only-dummy-password");
  return { prefix: hash.slice(0, 16), ok };
}
```

This function hashes and verifies a dummy password with the OWASP minimum settings. Dependencies are installed with `npm install argon2`. Expected output is an object with a prefix beginning `$argon2id$` and an `ok` value of true. A common error is selecting `argon2.argon2i` instead of `argon2id`. Verify locally with `node argon.js`.

A keyed mode example shows pepper handling:

```javascript
// keyed.js — local lab example
const argon2 = require("argon2");

async function keyedHash(plain) {
  return argon2.hash(plain, {
    type: argon2.argon2id,
    memoryCost: 19456,
    timeCost: 2,
    parallelism: 1,
    secret: Buffer.from(process.env.PEPPER, "utf8")
  });
}
```

The `secret` option mixes a pepper into the derivation without storing it in the encoded string. Dependencies include the environment variable from a local secret store. Expected output is an encoded string with no visible pepper. A common error is omitting the same option during verification, which makes every check fail. Confirm the option name against the installed package version before relying on it.

The vulnerable alternative is a low-parameter hash:

```javascript
// VULNERABLE — do not use
const weak = await argon2.hash(plain, {
  type: argon2.argon2id,
  memoryCost: 1024,
  timeCost: 1,
  parallelism: 1
});
```

This uses the right algorithm with settings far below the minimum. It looks correct in a casual review and is much easier to crack. The secure configuration above replaces it.

## 5. Advanced Topics

Benchmarking should precede a production decision. Write a local script that performs one hundred hashes with candidate settings and reports the average and ninety-fifth percentile latency. Run it on hardware like the production servers. Choose the strongest settings that keep peak login latency acceptable. Record the date and hardware. Repeat after infrastructure changes.

The higher RFC 9106 option uses 64 MiB of memory. Consider it for keys that protect especially valuable data. For ordinary web passwords, 19 MiB is the practical default. Raising memory cost across a fleet increases memory pressure during login spikes, so roll out changes gradually and watch metrics.

FIPS environments cannot use Argon2id. PBKDF2 with HMAC-SHA-256 and 600,000 iterations is the documented alternative. State the requirement explicitly. A reviewer who sees PBKDF2 should be able to read why it was chosen in the design record.

Migration between versions is handled by encoded strings. Keep the old verifier readable, verify a successful login with the old settings, and immediately write a new hash with current settings. If the library changes its internal version, keep both versions supported during the transition. Track the count of each version in monitoring.

Keyed mode changes operations because the pepper becomes a dependency of every verification. Store it in a secret manager and version it. If the pepper must rotate, add a version tag to the record and keep the old pepper until lazy rehash completes. A pepper change without migration causes a global lockout.

Multi-region systems need consistent pepper access when keyed mode is used. Either share the pepper with strict access control or keep authentication regional. Decide before deployment because changing the model later requires rehashing every account.

Research on Argon2 continues. RFC 9106 is the current reference, and cryptanalysis papers examine trade-off resistance. Follow standards bodies and library maintainers for updates rather than isolated blog posts. Do not switch algorithms in response to a single unverified claim.

Capacity planning is easy to overlook. A high-memory hash raises memory use for every concurrent login. Estimate peak concurrent logins and multiply by the memory cost to find the baseline requirement. Add headroom for other services on the same host. If the numbers are uncomfortable, lower the parameter within guidance and compensate with strict rate limits rather than allowing the service to fail under load.

Incident response benefits from a parameter inventory. Record which parameter set each account uses and when it was introduced. After a breach, responders can estimate how long a cracking run would take and decide whether forced resets are necessary. Without that record, the team must guess, which leads either to panic or to complacency.

> [!note]+ Not executed
>
> Code examples are written for a local lab and were not run while writing. Prefixes and outputs are described from library documentation, not captured from a live run. Confirm the `secret` option against your installed `argon2` version.

## Practical Rules

- Use Argon2id, never Argon2i or Argon2d, for password storage.
- Set `m=19456`, `t=2`, `p=1` as a floor and benchmark before raising values.
- Do not treat parallelism as a security parameter.
- Let the library generate the salt and encode the parameters.
- Verify through the library with constant-time comparison.
- Keep older parameter sets readable during migration and rehash after success.
- Rate-limit login before hashing to prevent memory exhaustion.
- Check encoded strings in tests for the expected prefix and parameters.

One more rule concerns dependencies. Pin the hashing library version and review release notes before upgrading. A change in default parameters or encoded format can break verification for existing users. A staging test with a sample of old hashes catches the problem before production. Keep a small fixture of known hashes and verified passwords in the test suite so every upgrade proves backward compatibility.

## Summary

Argon2id is the recommended password hashing function. It is memory-hard, resists both GPU attacks and side-channel leaks, and is standardized in RFC 9106. Use 19 MiB, two iterations, and one lane as a minimum. Raising parallelism does not increase guessing cost. The next note compares [[bcrypt-and-scrypt-and-PBKDF2]].

## References

- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — IETF, 2021. Accessed 2026-11-26.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-63B-4: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — National Institute of Standards and Technology, final July 2025. Accessed 2026-11-26.
- [Argon2 reference implementation](https://github.com/P-H-C/phc-winner-argon2) — Password Hashing Competition. Accessed 2026-11-26.
- [Django Password Management Documentation](https://docs.djangoproject.com/en/stable/topics/auth/passwords/) — Django Software Foundation. Accessed 2026-11-26.
- [argon2 npm package](https://github.com/ranisalt/node-argon2) — argon2 project. Accessed 2026-11-26.
