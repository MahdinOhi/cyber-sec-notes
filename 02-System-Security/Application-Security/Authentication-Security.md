---
title: Authentication Security
aliases:
  - Secure Authentication
  - Password Storage
tags:
  - system-security
  - application-security
  - authentication
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Authentication Security

> [!info]+ Key idea
>
> Authentication is the process of proving who a user is. Secure authentication stores passwords with slow, salted, memory-hard hashing, adds multi-factor authentication, binds sessions to the authenticated identity, and avoids the flaws that let attackers enumerate accounts, stuff credentials, or reuse stolen tokens.

> [!warning]+ Authorized-lab scope
>
> All credentials and tokens shown are dummy lab values, such as `labuser` and `P@ssw0rd-Lab-Only`. Never test authentication attacks against a real account or service. Use a local application on an isolated network.

## What authentication must achieve

Authentication answers the question "who is making this request?" It is distinct from authorisation, which asks "what may this identity do?" That distinction is developed in [[Authorization-Security]]. A perfectly authenticated user can still be denied access to a specific record; a perfectly authorised rule is meaningless if the identity can be forged.

The security objectives most relevant here are authenticity and accountability. If authentication is weak, an attacker can act as another user, and the audit trail attributes their actions to the wrong person.

Common authentication mechanisms include passwords, one-time codes, hardware tokens, certificates, and biometrics. Passwords remain the most widespread, which is why password storage and password-attack resistance deserve detailed attention.

## Password storage: what not to do

The worst mistake is storing passwords in plain text. If the database leaks, every account is immediately compromised, and because people reuse passwords, other systems are affected too. A close second is reversible encryption: if the application can decrypt passwords, an attacker who obtains the key can too.

A third mistake is a fast general-purpose hash such as SHA-256 used directly. Hashes are one-way, which is good, but they are fast to compute. An attacker with a stolen hash database can try billions of guesses per second on commodity hardware. Without a unique salt per user, identical passwords produce identical hashes, letting an attacker crack many accounts at once with precomputed tables.

> [!important]+ Hashing versus encryption
>
> Hashing is one-way: you cannot recover the original from the hash. Encryption is two-way: with the key you can recover the original. Passwords should be hashed, never encrypted, because the application never needs to read the original password.

## Password hashing: bcrypt, Argon2, and scrypt

Password hashing functions are deliberately slow and resource-intensive. They have a salt (a random value unique to each user, stored alongside the hash) and a cost parameter that makes each guess expensive.

### bcrypt

bcrypt is a password hashing function based on the Blowfish cipher. It includes a salt and a work factor (a cost exponent that roughly doubles the computation for each increment). A cost of 12 means 2^12 iterations. bcrypt limits passwords to 72 bytes, which is a known constraint; a long passphrase beyond that is effectively truncated. Despite its age, bcrypt remains widely used and acceptable when configured with an appropriate cost.

### scrypt

scrypt is a password-based key derivation function that is both computationally and memory hard, meaning it requires significant memory as well as CPU time. The memory requirement makes large-scale hardware attacks more expensive.

### Argon2

Argon2 is the winner of the Password Hashing Competition and is standardised in RFC 9106. It comes in variants; Argon2id (a hybrid of the data-independent and data-dependent versions) is the recommended general choice because it resists both GPU and side-channel attacks. Its parameters control memory use, iteration count, and parallelism. OWASP's Password Storage Cheat Sheet recommends Argon2id as the first choice, with scrypt and bcrypt as acceptable alternatives.

A typical Argon2id configuration uses a memory cost in the tens of megabytes and an iteration count in the low single digits, tuned so that verification takes a practical but attacker-discouraging amount of time on your hardware. The exact parameters should be chosen by measurement, not copied blindly, and re-evaluated as hardware improves.

```mermaid
flowchart TD
    P["User password"] --> S["Generate random salt"]
    S --> K["Password hash function: Argon2id / bcrypt / scrypt"]
    C["Cost and memory parameters"] --> K
    K --> H["Stored hash record: algorithm, parameters, salt, hash"]
    V["Login attempt"] --> K2["Hash with stored salt and parameters"]
    H --> CMP{"Constant-time compare?"}
    K2 --> CMP
    CMP -->|"match"| OK["Authenticated"]
    CMP -->|"no match"| FAIL["Generic failure, log privately"]
```

The diagram shows why the salt and parameters are stored with the hash: they are needed to verify a later login. The comparison should use a constant-time function so the time taken does not reveal how many characters matched, which would help an attacker guess the password one character at a time.

## Worked example 1: password storage in Python

Vulnerable code using a fast hash and no salt:

```python
# VULNERABLE - lab demonstration only
import hashlib

def hash_password(password):
    return hashlib.sha256(password.encode()).hexdigest()

def verify_password(password, stored):
    return hash_password(password) == stored
```

Why it is vulnerable, line by line:

- `hashlib.sha256` is a general-purpose cryptographic hash designed to be fast. Speed is exactly wrong for password storage because it lets an attacker test huge numbers of guesses quickly.
- There is no salt, so two users with the same password get the same hash, and precomputed rainbow tables can be used.
- `==` compares strings with a timing-dependent operation in Python, which can leak partial-match information in theory; a constant-time comparison is preferred.
- There is no cost parameter, so the function cannot be made slower as hardware improves.

Corrected code using Argon2id from the `argon2-cffi` package:

```python
# CORRECTED - Argon2id with unique salt and constant-time verify
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError

ph = PasswordHasher(
    time_cost=3,          # iterations
    memory_cost=65536,    # 64 MiB
    parallelism=2,        # parallel lanes
    hash_len=32,
    salt_len=16,
)

def hash_password(password):
    return ph.hash(password)   # returns algorithm, params, salt, and hash in one string

def verify_password(password, stored):
    try:
        return ph.verify(stored, password)  # constant-time, reads params from stored string
    except VerifyMismatchError:
        return False
```

Line by line:

- `PasswordHasher` from `argon2-cffi` implements Argon2id and handles salt generation and encoding.
- `time_cost=3` sets the number of iterations; increasing it makes each hash slower.
- `memory_cost=65536` sets memory use to 64 MiB, making GPU and ASIC attacks expensive.
- `parallelism=2` sets the number of parallel lanes.
- `hash_len` and `salt_len` set the output and salt sizes in bytes; 16-byte salts are more than adequate.
- `ph.hash(password)` generates a fresh random salt each time and returns a single encoded string containing the algorithm, parameters, salt, and hash.
- `ph.verify(stored, password)` reads the parameters from the stored string, recomputes, and compares in constant time. It returns True on success and raises `VerifyMismatchError` on failure.

Installation and testing:

```bash
python -m pip install argon2-cffi
```

```python
# pytest style, lab only
def test_hash_and_verify():
    h1 = hash_password("P@ssw0rd-Lab-Only")
    h2 = hash_password("P@ssw0rd-Lab-Only")
    assert h1 != h2                    # unique salt each time
    assert verify_password("P@ssw0rd-Lab-Only", h1)
    assert not verify_password("wrong", h1)
```

The first assertion proves salting works: the same password produces different stored values. The others prove verification succeeds for the correct password and fails for a wrong one. A further check can assert that the stored string begins with `$argon2id$`, confirming the algorithm.

## Worked example 2: Django authentication configuration

Django's built-in authentication uses PBKDF2 by default and supports Argon2, bcrypt, and others through its password hashers. The secure approach is to use the framework's system rather than hand-rolling hashes.

Vulnerable pattern: storing a custom SHA-256 hash in the user table and comparing it manually, as in the Python example, or setting `PASSWORD_HASHERS` to a fast legacy hasher.

Reasonable configuration in `settings.py`:

```python
# CORRECTED - Django password hashing configuration
PASSWORD_HASHERS = [
    "django.contrib.auth.hashers.Argon2PasswordHasher",
    "django.contrib.auth.hashers.PBKDF2PasswordHasher",
    "django.contrib.auth.hashers.PBKDF2SHA1PasswordHasher",
]

AUTH_PASSWORD_VALIDATORS = [
    {"NAME": "django.contrib.auth.password_validation.UserAttributeSimilarityValidator"},
    {"NAME": "django.contrib.auth.password_validation.MinimumLengthValidator",
     "OPTIONS": {"min_length": 12}},
    {"NAME": "django.contrib.auth.password_validation.CommonPasswordValidator"},
    {"NAME": "django.contrib.auth.password_validation.NumericPasswordValidator"},
]
```

Line by line:

- The first hasher is the one used for new passwords; the others remain listed so Django can verify and transparently upgrade older hashes when a user next logs in. This is called hash migration.
- `UserAttributeSimilarityValidator` rejects passwords too similar to the username or email.
- `MinimumLengthValidator` enforces a minimum length of 12 characters; length matters more than arbitrary symbol rules.
- `CommonPasswordValidator` rejects passwords from a list of common choices.
- `NumericPasswordValidator` rejects all-numeric passwords.

Note that Argon2 support requires the `argon2-cffi` package to be installed; otherwise Django falls back to the next hasher. Verify by checking that a newly created user's stored password begins with the Argon2 prefix.

How to test: create a lab user with a weak password through the management command and confirm the validator refuses it; create one with a strong passphrase and confirm the stored value uses Argon2; log in and confirm the session is created. Django's test client can automate all three.

## Multi-factor authentication

Multi-factor authentication (MFA) requires two or more factors from different categories: something you know (password), something you have (a phone or hardware token), or something you are (biometric). A password plus a one-time code is the common form.

Security properties to look for:

- Time-based one-time passwords (TOTP) use a shared secret and the current time to generate short-lived codes. The secret must be stored encrypted and shown only once at enrolment.
- Recovery codes must be generated with strong randomness, stored hashed, and single-use.
- Enrolment should require re-authentication, so an attacker with an active session cannot add their own factor.
- The second factor must be checked on sensitive operations, not only at login, depending on the risk.
- SMS codes are better than nothing but vulnerable to SIM-swap attacks; authenticator apps or hardware tokens are stronger.

A common flaw is a "remember this device" feature that stores a persistent token in a cookie without binding it to the device or expiring it. See [[Session-Management]] for the general treatment.

## Session binding and common flaws

Once authenticated, the application issues a session identifier. Security depends on handling it correctly.

- Regenerate the session identifier on login and privilege change. If the identifier stays the same, an attacker who planted a known session ID before login can hijack the authenticated session (session fixation).
- Set cookies with `HttpOnly` (blocks JavaScript access), `Secure` (HTTPS only), and `SameSite` (reduces cross-site request sending).
- Bind the session to the authenticated identity server-side. Do not trust a client-supplied user ID.
- Expire idle and absolute sessions, and invalidate sessions on logout and password change.
- Do not place sensitive data in the session cookie itself; store an opaque identifier and keep data server-side.
- Apply rate limiting and lockout carefully to resist credential stuffing without enabling denial of service against legitimate users.

Credential stuffing is the automated replay of username/password pairs leaked from other sites. Defences include rate limiting, checking against breached-password lists, MFA, and monitoring for distributed patterns that a single-source rate limit misses.

## Information leakage and other flaws

Authentication forms are a common source of subtle leaks:

- Generic errors: "invalid credentials" for both unknown user and wrong password. Distinct messages let attackers enumerate accounts.
- Consistent responses: response bodies and timing should be similar for the two failure cases. A dummy hash computation for unknown users helps equalise timing.
- No user enumeration through reset, registration, or profile endpoints. These are frequent oversights even when login is careful.
- Passwords never logged, echoed, or included in error messages.
- Constant-time comparison wherever a secret or hash is checked.

> [!note+] Related domains
>
> At enterprise scale, identity federation, single sign-on, and directory integration belong to `11-Identity-and-Access-Management/`. Transport protection for credentials relies on TLS configuration in Module 3 and the networking domain `01-Networking-Fundamentals/`. Those paths are named rather than linked because those domains are currently empty.

## Common mistakes and limitations

- Using a fast hash or no salt.
- Choosing cost parameters once and never revisiting them.
- Implementing MFA with unverified recovery paths that bypass it.
- Treating password complexity as a substitute for length and breached-password screening.
- Assuming framework defaults are perfect; verify the configuration and installed dependencies.
- Logging successful authentication without the actor and source, which breaks accountability; see [[Logging-Security]].

Strong authentication reduces credential-stuffing and account-takeover risk but cannot prevent a user from being phished into revealing a one-time code, nor a compromised endpoint from capturing input. It works best alongside authorisation, monitoring, and user education.

## Verification checklist

For a lab application: confirm stored passwords use a slow salted hash with the intended parameters; confirm two hashes of the same password differ; confirm generic errors for both failure modes; confirm session IDs change on login; confirm cookie flags are set; confirm MFA cannot be enrolled without re-authentication; and confirm rate limits activate after repeated failures. Record the evidence for each check.

## Summary

Secure authentication proves identity without leaking information or giving attackers cheap guessing opportunities. Store passwords with Argon2id (or scrypt or bcrypt) using unique salts and tuned cost parameters, and use constant-time verification. Prefer framework hashing systems so old hashes can be migrated. Add multi-factor authentication with protected enrolment and single-use recovery codes. Bind sessions to the authenticated identity, regenerate identifiers on login, set secure cookie flags, and return generic errors. Test each property in an authorised lab.

## References

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [RFC 9106: Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications](https://www.rfc-editor.org/rfc/rfc9106) — IETF, 2021. Accessed 2026-11-23.
- [Django Documentation: Password management](https://docs.djangoproject.com/en/stable/topics/auth/passwords/) — Django Software Foundation, current. Accessed 2026-11-23.
- [OWASP Top 10:2021 — A07:2021 Identification and Authentication Failures](https://owasp.org/Top10/A07_2021-Identification_and_Authentication_Failures/) — OWASP, 2021. Accessed 2026-11-23.
