---
title: TOTP and HOTP
aliases:
  - Time Based One Time Password
  - HMAC Based One Time Password
tags:
  - web-security
  - authentication
  - mfa
  - otp
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# TOTP and HOTP

> [!info]+ Key idea
>
> HOTP and TOTP turn a shared secret into short-lived one-time codes. HOTP uses a counter, and TOTP uses time. They are easy to deploy but the secret is shared, so the codes can be phished and replayed within a time window.

## 1. Fundamentals

### 1.1 What one-time passwords are

A one-time password, shortened to OTP, is a code that is valid for only one login or a short period. Unlike a password, it cannot be reused indefinitely. OTPs are commonly used as a second factor after a password.

HOTP stands for HMAC-Based One-Time Password. It is defined in RFC 4226, published in December 2005. It uses a counter that increments each time a code is generated. TOTP stands for Time-Based One-Time Password. It is defined in RFC 6238, published in May 2011. It uses the current time as the counter.

### 1.2 Why they were created

Static passwords can be replayed. A one-time code limits the value of a captured code because it changes. HOTP and TOTP give a standard way to generate codes without a network connection. An authenticator app can compute a code locally from a shared secret.

### 1.3 Simple example

A user scans a QR code when enrolling an authenticator app. The app stores a shared secret. Every thirty seconds it computes a six-digit code. The server computes the same code from the same secret and current time. When the user enters the code, the server compares. If it matches, the second factor passes.

### 1.4 Terminology

- Shared secret: a random key known to both the authenticator and the server.
- Time step: the interval used by TOTP, usually thirty seconds.
- Counter: the value used by HOTP, incremented per code.
- Drift: the difference between the client and server clocks.
- Truncation: reducing a hash to a short numeric code.
- Replay window: the period during which a code remains acceptable.

### 1.5 Relationship between the two

TOTP is a special case of HOTP. It replaces the incrementing counter with a value derived from time. RFC 6238 defines the time step and shows how to use HOTP with that counter. Both use the same underlying computation.

## 2. Architecture and Technical Internals

### 2.1 The HOTP algorithm

RFC 4226 defines the computation as follows.

```text
HOTP(K, C) = Truncate(HMAC-SHA-1(K, C)) mod 10^Digit
```

Explanation of the steps:

1. Compute the HMAC of the counter using the shared secret as the key.
2. Use the last byte of the result as an offset to select four bytes.
3. Mask the high bit and interpret the bytes as an integer.
4. Take the last six digits to form the code.

The counter is an eight-byte value. Both parties keep it synchronized. Each successful use increments it.

### 2.2 The TOTP algorithm

RFC 6238 replaces the counter with a time value.

```text
T = floor((current_unix_time - T0) / X)
TOTP(K, T) = HOTP(K, T)
```

Explanation: `T0` is the start time, usually zero, and `X` is the time step, usually thirty seconds. The server computes the code for the current step. To handle clock drift, it may also accept the previous and next steps.

### 2.3 Provisioning

The shared secret is usually provisioned with a QR code. The QR encodes a URI with the secret, the account name, and the issuer.

```text
otpauth://totp/Local%20Demo:user%40example.local?secret=EXAMPLEBASE32SECRET&issuer=Local%20Demo&digits=6&period=30
```

Explanation: the URI names the algorithm implicitly as TOTP, includes the base32 encoded secret, and sets the digit count and period. Expected behavior is that an authenticator app imports the secret. A common error is to display the secret in logs or to reuse a secret across users.

### 2.4 Server-side validation

```mermaid
flowchart LR
  A["User Submits Code"] --> B["Server Computes Expected Codes for Time Steps"]
  B --> C["Compare with Constant Time Function"]
  C --> D["Accept or Reject"]
  D --> E["Mark Code as Used"]
```

The server should compute codes for a small window around the current time. It must record which code was used so it cannot be replayed within the window.

### 2.5 Secret storage

The shared secret must be protected at rest. Encrypt it with a key managed separately from the database. A breach that exposes secrets lets an attacker generate valid codes offline. See [[Password-Storage]] in this domain for general secret handling principles.

## 3. Security Analysis

### 3.1 Phishing

TOTP codes are not bound to the site. A user tricked into entering a code on a fake page gives the attacker a code that works at the real site. An attacker can relay the code in real time. This is a fundamental limitation. See [[Origin-Binding-and-Phishing-Resistance]].

### 3.2 Replay within the window

A code accepted for thirty seconds can be replayed during that window. The server should mark a used code as consumed so a second attempt fails. Without this, a phished code can be used more than once.

### 3.3 Secret theft

The shared secret lives in two places. A compromise of either the server or the user's authenticator exposes it. Server-side encryption and client-side secure storage reduce risk.

### 3.4 Clock drift

If the client and server clocks differ too much, valid codes are rejected. A small acceptance window helps but increases replay risk. Use time synchronization and keep the window narrow.

### 3.5 Brute force

A six-digit code has a million possibilities. Without rate limits, an attacker can try many codes. Apply strict attempt limits per account and per source. See [[Account-Lockout-and-Rate-Limiting]].

### 3.6 Detection

Log successful and failed code validations. Alert on repeated failures, codes accepted from unusual locations, and use of codes from a time step far from the current one.

## 4. Practical Implementation

### 4.1 Generating a TOTP code

```python
import base64
import hashlib
import hmac
import struct
import time

def totp(secret_b32, now=None, step=30, digits=6):
    key = base64.b32decode(secret_b32 + "=" * ((8 - len(secret_b32) % 8) % 8))
    counter = int((time.time() if now is None else now) // step)
    msg = struct.pack(">Q", counter)
    digest = hmac.new(key, msg, hashlib.sha1).digest()
    offset = digest[-1] & 0x0F
    value = struct.unpack(">I", digest[offset:offset + 4])[0] & 0x7FFFFFFF
    return str(value % (10 ** digits)).zfill(digits)
```

Explanation: the function decodes the base32 secret, builds the time-based counter, computes HMAC-SHA1, applies dynamic truncation, and formats the result. The dependency is the Python standard library. Expected output is a six-digit string. This is for a local lab; production systems should use a maintained library.

### 4.2 Verifying with a drift window

```python
def verify_totp(submitted, secret_b32, now, step=30, window=1):
    for delta in range(-window, window + 1):
        expected = totp(secret_b32, now + delta * step, step)
        if hmac.compare_digest(submitted, expected):
            return True
    return False
```

Explanation: the function checks the current step and one step on either side. Constant-time comparison avoids timing leaks. Expected output is a boolean. A common error is to accept a large window, which increases replay risk.

### 4.3 Vulnerable and corrected verification

Here is a vulnerable check.

```python
# Vulnerable: plain equality and no replay tracking.
def vulnerable_check(submitted, expected):
    return submitted == expected
```

Here is the corrected check.

```python
# Corrected: constant time comparison and single use enforcement.
def safe_check(submitted, expected, used_codes, now):
    key = (expected, now // 30)
    if key in used_codes:
        return False
    if not hmac.compare_digest(submitted, expected):
        return False
    used_codes.add(key)
    return True
```

The vulnerable version permits timing attacks and replay. The corrected version consumes the code. A real system stores used codes with an expiry so the set does not grow forever.

### 4.4 Lab verification checklist

1. Generate a code and confirm a matching server computation.
2. Confirm a code from the previous time step is accepted within the window.
3. Confirm a reused code is rejected.
4. Confirm a wrong code is rejected.
5. Confirm five wrong attempts trigger a lockout.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 Algorithm variants

RFC 6238 also describes SHA-256 and SHA-512 variants. Use them when required by policy, but confirm the authenticator app supports them. SHA-1 remains widely used and is acceptable for this purpose because HMAC is not broken by SHA-1 collisions.

### 5.2 HOTP in practice

HOTP is useful when the client and server cannot agree on time. It requires counter synchronization and is less common in consumer apps. Some hardware tokens use it. A server must handle the case where the client counter runs ahead of the server.

### 5.3 Assurance levels

NIST SP 800-63B treats one-time passwords as a lower assurance method compared with phishing-resistant authenticators. They may be acceptable for some accounts but not for high-value roles.

### 5.4 Standards direction

RFC 4226 and RFC 6238 are stable. Current guidance recommends moving to phishing-resistant methods for sensitive accounts. TOTP remains useful as a widely supported second factor.

## 6. Worked Examples and Deeper Analysis

### 6.1 A local computation

Suppose the base32 secret is `EXAMPLEBASE32SECRET` and the current time step is `1790000000`. The server and the app both compute HMAC-SHA1 over the eight-byte counter, truncate to six digits, and produce the same code. If the app's clock is thirty seconds ahead, the server's window includes the app's step and the code still works.

### 6.2 Comparing HOTP and TOTP

| Property | HOTP | TOTP |
|---|---|---|
| Input | Counter | Current time |
| Synchronization | Counter must match | Clocks must match |
| Replay window | Until counter advances | Time step plus drift |
| Common use | Hardware tokens | Authenticator apps |

TOTP is more common because clock synchronization is easier to manage than counter synchronization across many devices.

### 6.3 Case study: phishing a code

A user enters a TOTP code into a fake page. The attacker forwards it to the real site within the same thirty-second window. The login succeeds. The fix is an origin-bound credential. Rate limits and single-use codes reduce repeated abuse but cannot stop this attack.

### 6.4 Case study: secret in a database breach

An attacker steals a database of TOTP secrets. They generate valid codes for every user. Password changes do not help because the secret is separate. The fix is to encrypt secrets with a key held outside the database and to rotate secrets after a breach.

### 6.5 Testing locally

1. Generate a code with the Python function.
2. Confirm a server computation matches.
3. Confirm a code from the next step is accepted within the window.
4. Confirm replay fails.
5. Confirm a wrong code fails.
6. Confirm lockout after five failures.

Record observed behavior and mark untested steps.

### 6.6 Common errors

- Large drift window. Fix: keep it to one step.
- No replay tracking. Fix: consume codes.
- Plain equality comparison. Fix: use constant time.
- Secrets in plain text. Fix: encrypt at rest.
- Treating TOTP as phishing resistant. Fix: describe it accurately.

## 7. Design Review Checklist

1. Confirm secrets are random and unique per user.
2. Confirm secrets are encrypted at rest.
3. Confirm codes are six digits or more.
4. Confirm the time step is thirty seconds.
5. Confirm the drift window is at most one step.
6. Confirm used codes are rejected.
7. Confirm comparison is constant time.
8. Confirm rate limits are enforced.
9. Confirm enrolment shows the secret only once.
10. Test the full validation logic locally.

## 8. Final Notes

TOTP and HOTP are simple and widely supported. Their main weakness is that the secret is shared and the code is not bound to a site. Use them as a second factor where phishing resistance is not required, and move high-value accounts to origin-bound credentials.

## 9. Extended Discussion

### 9.1 Why dynamic truncation matters

The HMAC output is twenty bytes for SHA-1. A code must be short. RFC 4226 defines a truncation method that selects four bytes based on the last byte of the digest. This is deterministic so both parties select the same bytes. A naive implementation that always takes the first four bytes still works between matching clients and servers but does not follow the standard and will fail with standard apps.

### 9.2 Time synchronization

TOTP depends on both parties knowing the current time. Network time protocol keeps servers accurate. User devices usually synchronize with the platform. A drift of more than one step causes login failures. A small window handles normal drift, but a large window gives attackers more replay opportunity.

### 9.3 Enrollment security

The secret should be shown once during enrollment. The service should require the user to enter a code to confirm enrollment before activating it. Without this check, a user may enroll a secret they cannot read and be locked out.

### 9.4 Recovery of lost authenticators

Losing a TOTP device requires recovery. Backup codes are a common solution. See [[Recovery-Mechanisms]]. A recovery path that is weaker than TOTP undermines the second factor.

### 9.5 Learning path

A student can implement HOTP first, then derive TOTP from it, then add a drift window, and finally add replay tracking. Each step builds on the previous one and makes the role of the standard clear.

## 10. Deep Dive

### 10.1 The truncation step explained

The HMAC output is longer than a six-digit code. RFC 4226 defines dynamic truncation. The low four bits of the last byte choose an offset into the digest. Four bytes starting at that offset are read as a big-endian integer with the top bit masked. The last six digits of that number form the code. Both parties follow the same rule, so they agree without sending the offset.

### 10.2 Counter synchronization in HOTP

HOTP requires both parties to track a counter. If the client generates several codes without using them, the server counter falls behind. The server can look ahead a limited number of steps to resynchronize. This is called the look-ahead window. A large window increases the chance that a captured code is accepted, so keep it small.

### 10.3 Time step selection

RFC 6238 recommends a thirty-second step. A shorter step reduces the replay window but may produce codes that expire before the user types them. A longer step is convenient but gives an attacker more time. Thirty seconds is a practical balance. The period should be fixed at enrollment and stored with the secret.

### 10.4 Shared secret generation

The secret should be at least 160 bits and generated by a secure source. It is encoded in base32 for the QR code. Each user needs a unique secret. A service that reuses a secret across users allows one user to generate codes for another.

### 10.5 Storage protection

Encrypt secrets at rest with a key held outside the database. Restrict access to the encryption key. Rotate it according to policy. If a breach occurs, rotate all secrets and invalidate all sessions. A plain database column of secrets is a high-value target.

### 10.6 Enrollment confirmation

After showing the QR code, require the user to enter a code before activating the factor. Without this step, a mistyped secret leaves the user locked out. Confirmation also proves the user captured the secret successfully.

### 10.7 Phishing limitations

A TOTP code is not tied to a site. A fake page can collect it and relay it immediately. This is a protocol limitation, not an implementation bug. Number matching and origin-bound credentials address it. See [[Origin-Binding-and-Phishing-Resistance]].

### 10.8 Testing locally

Implement HOTP first and verify against a known test vector from RFC 4226. Then derive TOTP from it. Add a one-step drift window and single-use enforcement. Confirm that a code outside the window fails and that a reused code fails.

### 10.9 Final reflection

One-time passwords were a major improvement over static passwords and remain widely deployed. Their limitation is not the algorithm but the absence of origin binding. A learner should be able to explain both facts: the code is fresh, and the code is phishable. Holding both ideas at once is the mark of a clear security model.

### 10.10 Additional considerations

A learner implementing TOTP should verify against the test vectors in RFC 6238 before trusting their code. The vectors cover several time values and hash algorithms. A mismatch usually means the counter was computed incorrectly or the base32 secret was decoded with the wrong padding.

Another practical point is that authenticator apps may display the remaining time for the current code. This is a usability feature, not a security control. The server decides which time step is acceptable. A tester should never assume that the app's display matches the server's window exactly.

Finally, consider the case of a user who travels across time zones. TOTP uses Unix time, which is independent of time zones. Only clock skew matters, not local time settings. This is a common source of confusion for beginners.

### 10.11 Quick reference table

| Question | Answer |
|---|---|
| What does HOTP use as input | A counter |
| What does TOTP use as input | Current time step |
| Default step | 30 seconds |
| Default digits | 6 |
| Phishing resistant | No |
| Replay window | One or two steps |

### 10.12 One last point

A TOTP secret is a shared secret, so both the server and the authenticator must protect it. A breach on either side exposes the factor. This is the key difference from public key credentials, where the server holds no secret.

## Summary

HOTP generates one-time codes from a counter, and TOTP generates them from time. Both use a shared secret and HMAC. They are easy to deploy but are phishable and replayable within a window. Rate limits, encryption, single-use enforcement, and small drift windows are essential.

## References

- [RFC 4226: HOTP: An HMAC-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc4226) — IETF, December 2005. Accessed 2026-11-26.
- [RFC 6238: TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF, May 2011. Accessed 2026-11-26.
- [NIST SP 800-63B: Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017. Accessed 2026-11-26.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
