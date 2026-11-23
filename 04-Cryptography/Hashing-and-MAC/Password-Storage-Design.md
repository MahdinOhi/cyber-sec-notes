---
title: Password Storage Design
aliases:
  - Credential Storage Design
  - Password Database Design
tags:
  - cryptography
  - passwords
  - authentication
  - implementation
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Password Storage Design

> [!info]+ Key idea
>
> Secure password storage is a system design problem: choose a slow salted KDF, store a self-contained record with parameters, verify in constant time, add server-side secrets and rate limits where appropriate, and support lazy migration so algorithms and work factors can change over time.

Choosing Argon2id is only one part of protecting credentials. The surrounding design determines whether the hash is stored correctly, whether verification is safe, whether an old hash can be upgraded, and whether an attacker who steals the database gains anything that can be used elsewhere. This note brings the individual pieces together into an end-to-end design.

The components are covered individually in [[Password-Hashing]], [[Salt]], [[Pepper]], [[Work-Factors]], [[Argon2id]], and [[Timing-Safe-Comparison]]. The attacker's view is in [[Password-Cracking-Fundamentals]].

## Design goals

A credential storage system should satisfy the following goals.

It should make offline guessing expensive, using a slow, salted, preferably memory-hard function with tuned parameters.

It should never store a plaintext password or a reversible encryption of one. Password verification requires a one-way function.

It should store everything needed for verification in one self-contained record: algorithm, version, parameters, salt, and hash. This avoids mismatches during restores and migrations.

It should support multiple algorithms and parameter sets at once, so old records remain verifiable while new ones use stronger settings.

It should verify in constant time and present uniform failure messages to users.

It should limit online guessing through rate limiting, and it should support multi-factor authentication so that a cracked password is not sufficient for account access.

It should keep any server-side pepper outside the database, with a documented rotation plan.

## Registration flow

When a user creates an account or changes a password, the system performs these steps.

1. Validate the password against policy. Prefer length and blocklists of common passwords over arbitrary character rules. Check that the UTF-8 encoding is at most the input limit of the chosen KDF in practice, although Argon2 has no restrictive limit like bcrypt's 72 bytes.
2. Generate a unique 16-byte salt from `secrets.token_bytes` or `os.urandom`.
3. Optionally apply a pepper using an HMAC stage with a server-side secret; see [[Pepper]].
4. Run the password KDF with current parameters to produce a 32-byte hash.
5. Encode the algorithm identifier, version, parameters, salt, and hash into a single string.
6. Store that string in the credential table alongside the user identifier.
7. Discard the plaintext password and all intermediate values as soon as possible.

The plaintext password should never be logged, included in an error message, or sent to telemetry. It should exist only in memory for the duration of the request.

## Login flow

1. Look up the user's stored record.
2. Parse the algorithm identifier and parameters from the record.
3. Apply the same pepper preprocessing if the record requires it.
4. Recompute the KDF using the supplied password, the stored salt, and the stored parameters.
5. Compare in constant time, using the password library's verify function where available.
6. On success, check whether the stored record meets current policy. If not, rehash the supplied password with current parameters and replace the record.
7. On failure, increment rate-limit counters and return a generic error.

The verification must use the parameters stored in the record, not global defaults. If a user has an old Argon2id hash with 19 MiB of memory and the new policy uses 64 MiB, the verifier must still use 19 MiB to check that record, or the login will fail.

```mermaid
flowchart TD
    USER["User submits password"] --> LOOKUP["Load stored credential record"]
    LOOKUP --> PARSE["Parse algorithm, version, parameters, salt and hash"]
    PARSE --> PREP["Apply pepper HMAC if configured"]
    PREP --> KDF["Recompute KDF with stored parameters"]
    KDF --> CMP["Constant time comparison"]
    CMP -->|mismatch| FAIL["Generic failure, increment rate limit"]
    CMP -->|match| POLICY{"Record meets current policy?"}
    POLICY -->|no| REHASH["Rehash with current parameters and replace record"]
    POLICY -->|yes| OK["Issue session"]
    REHASH --> OK
```

The diagram shows that policy checking happens only after successful authentication, because rehashing requires the plaintext password. This is the key idea behind lazy migration.

## Storage formats

The modular PHC string format is the most convenient representation. Argon2, scrypt, and several other functions use it. A PHC string has the form:

```text
$argon2id$v=19$m=19456,t=2,p=1$c2FsdA...$aGFzaA...
```

The fields are the algorithm name, version, a parameter string, the base64-encoded salt, and the base64-encoded hash. Some formats add a final field for associated data.

The format is important because it makes records self-describing. A database can hold Argon2id records with different parameters, legacy bcrypt records, and PBKDF2 records in the same column, and the verifier can dispatch on the prefix. Without such a format, migrations require separate columns or a fragile schema.

If a custom format is unavoidable, include at least a version number, algorithm identifier, parameter values, salt, and hash, with explicit delimiters. Never rely on column-level defaults for parameters, because a schema change can silently reinterpret old hashes.

## Supporting multiple algorithms during migration

A migration from bcrypt to Argon2id works as follows.

Add a format identifier to new records, or rely on the PHC prefix. Configure the verifier to accept both bcrypt and Argon2id. On successful login with a bcrypt record, compute a fresh Argon2id hash from the supplied password and replace the record. Track the fraction of records still using the old format. After a defined period, expire accounts that have not logged in and require a reset.

Layering hashes, such as replacing `bcrypt(password)` with `argon2id(bcrypt(password))`, avoids needing the plaintext but permanently limits the new record to the strength of the inner hash. Use it only as a temporary bridge and replace it at the next login. OWASP discusses both upgrade methods in its Password Storage Cheat Sheet.

The verifier must not leak which algorithm a record uses through response timing or error messages, because that reveals information about the account's age. Uniform responses are the rule.

## Work factor and resource management

Every login consumes memory and CPU proportional to the work factor. A memory-hard function with $m$ KiB per hash and $c$ concurrent logins needs roughly $c \times m$ KiB. A 64 MiB setting with 100 concurrent logins needs about 6.4 GiB just for workspaces.

Mitigations include limiting concurrent hash operations with a semaphore, applying rate limits per account and per source address, adding progressive delays after failures, and using a queue that bounds the number of pending verifications. Without these controls, an attacker can turn the password KDF into a denial-of-service mechanism against the service itself.

Work factors should be recorded in configuration with the date of selection and the hardware benchmark results. Recheck guidance periodically and schedule upgrades. [[Work-Factors]] gives the tuning procedure.

## Complete implementation

The following example uses `argon2-cffi` for Argon2id and shows registration, verification, and lazy rehashing in one place.

```python
# Objective: implement registration, login and lazy rehash with Argon2id.
# Dependencies: pip install argon2-cffi, Python 3.11+
# Parameters are illustrative minimums; tune for the deployment.

from argon2 import PasswordHasher, Type
from argon2.exceptions import VerifyMismatchError, VerificationError

CURRENT = PasswordHasher(
    time_cost=2,
    memory_cost=19456,
    parallelism=1,
    hash_len=32,
    salt_len=16,
    type=Type.ID,
)

# In production this is a database lookup keyed by username.
records: dict[str, str] = {}

def register(username: str, password: str) -> None:
    records[username] = CURRENT.hash(password)

def login(username: str, password: str) -> bool:
    stored = records.get(username)
    if stored is None:
        # Perform a dummy verification to reduce username-enumeration timing.
        CURRENT.verify(CURRENT.hash("dummy"), "wrong")
        return False
    try:
        CURRENT.verify(stored, password)
    except (VerifyMismatchError, VerificationError):
        return False
    if CURRENT.check_needs_rehash(stored):
        records[username] = CURRENT.hash(password)
    return True

register("alice", "correct horse battery staple")
print(login("alice", "correct horse battery staple"))   # True
print(login("alice", "wrong"))                          # False
print(records["alice"])                                 # PHC string
```

The dummy verification on an unknown username reduces the timing difference between "user not found" and "wrong password", which otherwise enables account enumeration. It is an illustration; a real system should also apply rate limiting and uniform error messages. The in-memory dictionary stands in for a database and is not durable storage.

The stored PHC string contains the salt and parameters, so no separate columns are needed. The printed value is random because the salt is random; validate by checking the boolean results rather than a fixed hash.

## Additional controls

Password storage does not replace broader authentication controls.

Rate limiting restricts online guessing. It should be applied per account and per source, with exponential backoff.

Multi-factor authentication ensures that a cracked password alone is not enough. Public-key-based passkeys are stronger than one-time codes because they resist phishing.

Breach detection can check new passwords against lists of previously leaked passwords, using a k-anonymity API or a local hash set. [[Password-Cracking-Fundamentals]] explains why common passwords fail quickly.

Monitoring should alert on spikes in failed logins, unusual rehash rates, and large reads of the credential table, which may indicate exfiltration.

Credential stuffing defences include device fingerprinting and login throttling; see the Web Security domain notes in `07-Web-Security/`.

## Summary

Secure password storage combines a slow salted KDF with careful engineering. Store a self-contained PHC record containing the algorithm, parameters, salt, and hash; verify with the stored parameters in constant time; rehash lazily after successful logins when policy changes; keep peppers outside the database; and bound the CPU and memory used by concurrent verifications. Add rate limiting, multi-factor authentication, breach checks, and monitoring, because password hashing alone does not secure an authentication system.

## Database schema considerations

A minimal credential table needs a user identifier and a single encoded hash string. Storing the salt, algorithm, and parameters in separate columns is possible but creates opportunities for mismatch. The encoded string approach also makes it easy to mix algorithms during migration. If separate columns are used, enforce not-null constraints and validate their ranges on read, because a corrupted or missing parameter can make verification impossible for that user.

The encoded string can be moderately long. Argon2 PHC strings with a 16-byte salt and 32-byte hash are around 100 characters; bcrypt strings are 60 characters. A column of VARCHAR(255) is ample. Do not truncate it. Add an index on the user identifier, not on the hash.

Backups of the credential table should be treated as highly sensitive. Encryption at rest protects against physical media theft but not against an attacker who compromises the application. This is the scenario where a pepper stored outside the database adds value; see [[Pepper]].

## Verification failure and enumeration

A verifier should take the same path whether the username exists or not. If an unknown user returns immediately while a known user with a wrong password spends 100 ms in a KDF, an attacker can enumerate valid usernames by timing. The example code includes a dummy verification for this reason.

Rate limiting should be applied before the expensive KDF where possible, so that an attacker cannot force unlimited hash computations. A per-IP limit stops automated guessing; a per-account limit stops targeted attacks. Progressive delays and CAPTCHA after repeated failures add further friction. Multi-factor authentication is the strongest control because a correct password alone no longer grants access.

Error messages should be identical for unknown user and wrong password. Internally, log enough to investigate an attack, but do not expose the distinction to the client. [[Timing-Safe-Comparison]] explains the same principle at the byte-comparison level.

## Testing the design end to end

A credential storage test suite should cover registration, successful login, failed login, password change, and migration. For each case, assert that the stored record has the expected format, that the parameters match the current policy for new records, and that no plaintext password appears in the record or in logs.

Negative tests should include a corrupted PHC string, a record with a parameter outside the accepted range, a tag-like field with the wrong length, and a login with a password that differs by one byte. Each should fail cleanly without leaking which check triggered the failure.

Migration tests should create a record with the old format, verify that login succeeds, confirm that the stored record is replaced with the new format, and confirm that a second login uses the new parameters. A test that only checks the final database state may miss a verifier that still depends on global defaults.

## Operational monitoring

Track the distribution of hash parameters in the credential table so that migration progress is visible. Alert on a sudden increase in failed logins, a spike in KDF latency, or a large read of the credential table. The last may indicate exfiltration, which changes the incident response from online rate limiting to offline breach handling.

Document the location of the pepper, the current parameters, and the upgrade history in an operations runbook. When an incident occurs, responders need to know whether a database-only leak exposes passwords and whether a pepper rotation is required. [[Password-Cracking-Fundamentals]] describes what an attacker can do with each combination of stolen data.

## Alternative authenticators

Password hashing protects one class of credential, but the strongest systems reduce their reliance on passwords. Passkeys use public-key cryptography: the service stores a public key and verifies a signature, so there is no password verifier to steal. Hardware security keys provide phishing-resistant second factors. One-time codes and recovery codes remain useful but have their own storage requirements.

Where passwords must remain, unique random passwords generated by a password manager remove most of the entropy problem. The storage design in this note still applies, because even a random 128-bit password should be hashed with a salted KDF. Defence in depth means assuming that any one control may fail. [[Password-Cracking-Fundamentals]] shows how quickly weak passwords fall.

## Common design failures

Storing passwords encrypted rather than hashed is the most serious failure, because one key compromise reveals every credential. Using a fast hash with a global salt defeats precomputation only partially and leaves guessing cheap. Hard-coding work factors prevents migration. Comparing hashes with `==` introduces a timing side channel. Returning different errors for unknown users enables enumeration. Each of these has appeared in real breaches and each is avoidable with the design described here.

A subtler failure is verifying a hash with global parameters rather than the parameters stored in the record. After a policy change, every old hash becomes unverifiable and users are locked out. Self-describing records and lazy migration solve this. [[Work-Factors]] and [[Argon2id]] explain the parameter choices and upgrade path.

The design described here is deliberately conservative: one self-contained record per credential, a slow salted KDF with explicit parameters, constant-time verification, and a migration path. Those four properties matter more than the specific algorithm chosen, because algorithms and work factors will change while the storage architecture remains. A storage layer built around them can adopt future KDFs without a painful redesign.

## References

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-24.
- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — A. Biryukov et al., IETF, September 2021. Accessed 2026-11-24.
- [NIST SP 800-63B: Digital Identity Guidelines, Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-24.
- [PHC string format specification](https://github.com/P-H-C/phc-string-format/blob/master/phc-sf-spec.md) — Password Hashing Competition, 2015. Accessed 2026-11-24.
- [`argon2-cffi` documentation](https://argon2-cffi.readthedocs.io/) — Hynek Schlawack, current. Accessed 2026-11-24.
