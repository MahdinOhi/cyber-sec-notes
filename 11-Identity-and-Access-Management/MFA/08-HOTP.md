---
title: HMAC-Based One-Time Password (HOTP)
module: Identity and Access Management
category: Methods
difficulty: Intermediate
tags:
  - mfa
  - hotp
  - otp
  - rfc-4226
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# HMAC-Based One-Time Password (HOTP)

> [!info]+ Key idea
>
> HOTP derives a one-time code from a shared secret and an incrementing counter. Both sides keep a counter, so the main engineering challenge is resynchronisation when they drift. HOTP is replay resistant when codes are accepted once, but it is not phishing resistant.

## Introduction

The HMAC-based one-time password algorithm, shortened to HOTP, is specified in RFC 4226. It was the first open standard for event-driven one-time passwords. The authenticator and the verifier share a secret key and a counter. Each time a code is needed, the counter increases and both sides compute a value from HMAC of the key and the counter. A truncation step turns the HMAC output into a short decimal code.

HOTP differs from TOTP in its moving factor. TOTP derives the counter from the clock. HOTP increments the counter each time a code is generated. This makes HOTP suitable for devices without a clock and for workflows where codes are issued on demand rather than on a schedule. It also introduces counter drift: if the user generates codes without submitting them, the device counter moves ahead of the server counter.

NIST SP 800-63B treats an OTP device as a physical authenticator. A HOTP generator with no activation secret is a single-factor authenticator. With a PIN or biometric that unlocks the generator, it becomes multi-factor. In combination with a password it can contribute to AAL2, but OTP authentication is not phishing-resistant.

This note covers the architecture, enrollment, flow, counter management, security properties, and implementation of HOTP. [[15-TOTP-Algorithm-and-Time-Steps]] compares the two algorithms, and [[16-Counter-Synchronization-and-Drift]] examines drift in depth.

## Architecture and Components

A HOTP system has four parts.

The shared key is generated at enrollment with an approved random bit generator. NIST requires at least 112 bits of security strength. The verifier stores it encrypted; the authenticator stores it in its own protected memory. The key persists for the lifetime of the credential.

The counter is the moving factor. The authenticator increments it when a code is displayed. The verifier maintains its own view of the counter and increments it when a code is accepted. Some designs display the next code after acceptance so the user can see the counter advance.

The authenticator is a hardware token or software application. Hardware tokens may have a button that advances the counter. Software applications usually advance silently when opened.

The verifier recomputes candidate codes for a small look-ahead window of counter values. It accepts a match, advances its counter past the matched value, and records the used code to prevent replay.

```mermaid
flowchart TD
  E["Enrollment in authenticated session"] --> K["Generate shared key and initial counter"]
  K --> A["Authenticator stores key and counter"]
  K --> V["Verifier stores encrypted key and counter"]
  B["User requests a code"] --> I["Authenticator increments counter"]
  I --> H["HMAC of key and counter"]
  H --> D["Dynamic truncation to six digits"]
  D --> U["User submits code"]
  U --> W["Verifier computes codes for look-ahead window"]
  W --> M["Match found"]
  M --> C["Advance server counter past match"]
  C --> R["Record consumed code"]
  R --> S["Accept authentication"]
```

The diagram highlights the stateful nature of HOTP. Both sides must maintain a counter, and the verifier must persist it. A crash between acceptance and counter update can create a replay window, so update the counter and the consumed record atomically.

## Enrollment and Binding

Enrollment follows the same privileged pattern as TOTP. The subscriber authenticates at an adequate level, the verifier generates the key, and the secret crosses to the authenticator once over an authenticated protected channel. The subscriber proves possession by returning a code before the credential becomes active.

NIST requires approved cryptography for key establishment when binding a single-factor OTP authenticator. In practice this means generating the key with an approved random bit generator and protecting the provisioning channel with TLS. The QR code or manual entry string is the provisioning format; [[26-QR-Code-Generation]] describes the URI convention, which uses `otpauth://hotp/` for HOTP and includes a `counter` parameter.

The binding event is logged and the subscriber is notified. Recovery codes are issued at the same time so a lost token does not become a lost account. [[25-TOTP-Enrollment-Flow]] gives a pattern that adapts directly to HOTP.

## Authentication Flow with Counter Drift

The verifier cannot know exactly how many times the user has pressed the token button. It checks a window of candidate counters ahead of its stored value. A typical look-ahead is ten values.

```mermaid
sequenceDiagram
  participant U as User
  participant A as Application
  participant V as Verifier
  participant T as HOTP token
  U->>A: Submit username and password
  A->>V: Verify password hash
  V-->>A: Primary factor accepted
  A->>U: Request HOTP code
  U->>T: Press token button
  T->>T: Increment counter and compute code
  T-->>U: Six digit code displayed
  U->>A: Submit code
  A->>V: Check codes for counters C through C plus window
  V->>V: Confirm code not already consumed
  V-->>A: Accept and advance stored counter
  A-->>U: Session created
```

If the user presses the button more times than the look-ahead window, verification fails. The verifier can offer a resynchronisation procedure that asks for two consecutive codes, confirms both against a larger window, and then sets the counter accordingly. RFC 4226 discusses resynchronisation. Implement it carefully, because a large window increases guessing exposure.

> [!warning]+ Never accept unlimited counters
>
> A verifier that searches an unbounded counter range turns the code into a long-lived guessable value. Bound the window and throttle failures.

## Algorithm Overview

HOTP uses HMAC with a cryptographic hash function, SHA-1 in the base specification. Let K be the shared secret, C be an eight-byte counter, and H be the chosen hash. The authenticator computes HMAC(K, C). A dynamic truncation step uses the low four bits of the last HMAC byte as an offset, takes four bytes from that position, masks the high bit, and interprets the result as a 31-bit integer. The code is that integer modulo ten to the power of the digit count, padded with leading zeros.

Dynamic truncation is described in RFC 4226 section 5.4. It avoids bias from taking a fixed prefix, because HMAC output bytes are not necessarily uniformly distributed in a way that a simple modulo would preserve. [[17-Dynamic-Truncation-and-Verification-Windows]] explains the step in detail.

RFC 4226 includes test vectors in Appendix D. Use them to validate a library integration. Do not implement the primitive in production code.

## Counter Synchronisation and Drift

Drift is the defining operational problem of HOTP. Three events cause it.

The user generates codes without authenticating, for example by pressing the token button while learning the device. The token counter advances and the server counter does not.

The user submits a code but the server crashes before persisting the new counter. The server counter stays behind. The same code may be accepted again unless the consumed-code record is written atomically.

A user generates many codes to test the application or an attacker floods the token to push it beyond the look-ahead window. The legitimate user is then locked out.

Mitigations include a bounded look-ahead window, atomic counter and replay updates, a resynchronisation flow with two consecutive codes, rate limits on verification attempts, and user guidance not to press the button unnecessarily.

For TOTP, clock drift plays the same role as counter drift. [[16-Counter-Synchronization-and-Drift]] compares both.

## Secret Storage and Protection

HOTP keys are long-lived symmetric secrets. An attacker who reads one can generate every future code. NIST states that symmetric keys held by verifiers shall be strongly protected against unauthorized disclosure with access controls limiting access to the components that require them.

Store the key with authenticated encryption under a managed key. Restrict the decryption capability to the verification service. Keep the counter and consumed-code records in the same transaction boundary as the acceptance decision. Never log the key, the counter value in a user-facing message, or the generated code.

Backups must be encrypted. Development and test environments must use synthetic keys. A common failure is copying a production database into a staging environment where the encryption key is weaker.

## Security Analysis

HOTP provides replay resistance when each code is accepted once. The consumed record must survive restarts and be written atomically with the counter update. Without that, an attacker who observes a code can replay it.

HOTP does not provide phishing resistance. The user manually transfers the code, so an impostor verifier can relay it. NIST explicitly excludes manually entered authenticator outputs from phishing resistance.

Guess resistance depends on code length and throttling. Six decimal digits give one chance in a million per guess. A window of ten counters and no throttle gives ten chances per attempt. NIST requires rate limiting for OTP verifiers when output is shorter than 64 bits.

Authentication intent is present in the act of generating and typing a code, but an attacker with endpoint control can induce the user to do so. At AAL3, where intent is required and OTP is unsuitable, use a hardware key instead.

Residual risks include server key theft, token cloning, weak recovery, and real-time relay. Each needs a separate control. [[02-Factor-Independence]] explains why a password plus HOTP in the same vault is weaker than it appears.

## Comparison with TOTP

| Aspect | HOTP | TOTP |
|---|---|---|
| Standard | RFC 4226 | RFC 6238 |
| Moving factor | Event counter | Time step |
| Needs a clock | No | Yes |
| Drift type | Counter drift | Clock drift |
| Look-ahead | Counter window | Time-step window |
| Code reuse window | Until next counter | Until time step passes |
| Offline use | Yes | Yes |
| Provisioning URI | `otpauth://hotp/` with counter | `otpauth://totp/` with period |
| Phishing resistance | No | No |

HOTP is useful when a device has no clock or when codes are issued on demand. TOTP is easier for most users because no button needs to be pressed and the window is time bounded. Both share the same HMAC core and the same secret strength requirements.

## Implementation Pattern

Use a maintained library. `pyotp` supports both HOTP and TOTP. The example below is illustrative and `NOT_TESTED`.

Purpose: enroll an HOTP credential and verify codes with a bounded look-ahead window.

Prerequisites: Python 3.11 or newer. Dependencies: `pyotp` and `cryptography`. Installation:

```bash
python3 -m pip install pyotp cryptography
```

Code:

```python
import os
import secrets
from cryptography.fernet import Fernet
import pyotp

cipher = Fernet(os.environ["MFA_KEY"].encode("ascii"))
USER_ID = "ada.lovelace@example.test"

def enroll() -> tuple[bytes, str]:
    key = pyotp.random_base32(length=32)
    encrypted = cipher.encrypt(key.encode("ascii"))
    hotp = pyotp.HOTP(key, initial_count=0)
    uri = hotp.provisioning_uri(name=USER_ID, issuer_name="Lab IAM")
    return encrypted, uri

def verify(encrypted: bytes, submitted: str, server_counter: int,
           window: int = 10) -> int | None:
    key = cipher.decrypt(encrypted).decode("ascii")
    hotp = pyotp.HOTP(key)
    for candidate in range(server_counter, server_counter + window + 1):
        if hotp.at(candidate) == submitted:
            return candidate + 1
    return None
```

Explanation: `random_base32(length=32)` gives 160 bits of key material. The URI includes the initial counter so the authenticator starts in sync. `verify` searches a bounded window and returns the new server counter on success. The caller must then write the counter and consumed code in one transaction.

Expected output format: `enroll` returns ciphertext bytes and a URI string. `verify` returns an integer counter or `None`.

Error handling: fail closed on decryption errors, malformed codes, and exhausted windows. Increment a throttle counter on every failure. Do not reset the throttle when the user requests a new code.

Security considerations: keep the Fernet key in a managed service. Never log the URI or the code. The comparison should be constant time where the library provides it.

Limitations: the example does not implement the consumed-code table, resynchronisation, or recovery. Add those before production use. Testing should assert that a code from the current counter verifies, that a code beyond the window fails, and that a consumed code fails on a second attempt.

## Operational Considerations

Hardware HOTP tokens may have a battery and a display. Replace batteries before they fail and track expiry. Software HOTP applications need backup guidance because a phone replacement can lose the counter state.

Help desk procedures must never ask a user to read a code aloud. An agent who does so can authenticate as the user. Verify identity through a separate channel and log the interaction.

Metrics to track include verification failures per credential, resynchronisation events, and codes rejected as consumed. A spike in resynchronisation suggests user confusion or an attack pushing counters forward.

Registration of multiple HOTP credentials gives users a backup. Each credential must have its own key and counter. Never clone a key between devices, because independent counters would diverge immediately.

## Common Mistakes

Searching an unbounded range of counters is the most dangerous mistake. Keep the window small.

Failing to persist the counter atomically allows replay. Write the counter and consumed record together.

Using the same key for HOTP and TOTP credentials breaks independence and confuses provisioning. Generate fresh keys.

Displaying the counter in support tooling without need exposes state to insiders. Restrict access.

Treating HOTP as phishing resistant is a policy error. Offer WebAuthn or another origin-bound method for privileged access.

## Historical Background and Standards Evolution

Event-driven one-time passwords predate the RFC. Early commercial tokens used proprietary algorithms and required vendor-specific verifiers. RFC 4226, published in 2005, gave the industry a common construction based on HMAC and dynamic truncation. Its test vectors allowed independent implementations to interoperate. RFC 6238 later reused the same construction with a time-derived counter, producing TOTP.

The design goal of RFC 4226 was a one-time password algorithm that could run on inexpensive hardware, needed no clock, and exposed no useful information if a code was observed. The counter provides freshness; HMAC provides keyed integrity; truncation keeps the user-facing output short. The RFC explicitly discusses resynchronisation because counter drift was expected in real deployments.

NIST later incorporated OTP into its authenticator taxonomy. SP 800-63B treats a single-factor OTP device as something you have. A device that requires a PIN before producing a code is a multi-factor authenticator. Keys must provide at least 112 bits of security strength, symmetric keys at verifiers must be strongly protected, and codes must be accepted only once. These requirements apply identically to HOTP and TOTP.

## STRIDE Threat Analysis

Spoofing includes token cloning and relay. An attacker who copies the key can generate every code. An attacker with a phishing proxy can relay a code without the key. Mitigations are encrypted storage, non-exportable keys where possible, and a phishing-resistant alternative.

Tampering includes alteration of the counter or the consumed-code record. If an attacker resets the server counter, old codes become valid again. Use authenticated database records and transactional updates.

Repudiation is limited because the log shows which credential verified, but the user can claim the token was stolen. Log device identifiers and timestamps without logging codes.

Information disclosure includes keys in backups, codes in logs, and counters exposed through APIs. Restrict access and avoid unnecessary fields in responses.

Denial of service includes counter flooding. An attacker with physical access to a token can press the button repeatedly and push it beyond the look-ahead window. Rate limit verification and offer a guided resynchronisation.

Elevation of privilege includes binding a new HOTP credential from a stolen session. Require step-up for binding and notify the subscriber.

## Worked Scenarios with Synthetic Identities

Scenario one: `jean.bartik@example.test` presses the token button ten times while exploring the device. The server counter is at zero and the look-ahead window is ten. The eleventh code fails. The verifier offers resynchronisation by asking for two consecutive codes. Both match a larger search range, and the counter is reset. The account is recovered without weakening the window permanently.

Scenario two: An attacker captures a valid code from `shafi.goldwasser@example.test` through a fake page. The code is submitted once by the attacker and again by the legitimate user. The second attempt is rejected by the consumed-code table, and an alert is raised. The session from the first attempt must still be revoked, because consuming the code did not prevent the initial fraud.

Scenario three: A verifier crashes after accepting a code but before writing the counter. The record and counter are updated in separate transactions. The old code remains valid and is replayed. The fix is a single transaction that writes both the new counter and the consumed code marker.

## Hardware Token Lifecycle

Hardware HOTP tokens have a physical lifecycle. Procurement records the serial number and the key seed. Issuance binds the token to a subscriber in an authenticated session. Replacement revokes the old credential and binds a new one. Retirement destroys the key material and records the disposal.

Protect the seed file used during provisioning. It is equivalent to the full set of token keys. Generate seeds in a hardware security module where practical and restrict the number of people who can export them.

Battery life matters for tokens with displays. Monitor expiry dates and warn users before failure. A user with a dead token needs recovery codes or a second credential. Never ask the user to mail the token to support with the key intact.

Software HOTP applications move the token into a phone. Device replacement now includes counter state. If the application supports encrypted backup, follow the NIST syncable authenticator rules: keys encrypted in the sync fabric, access protected by multi-factor authentication, and a user interface that shows where keys are stored. Note that exportable keys cannot be used at AAL3.

## Multi-Factor HOTP with an Activation Secret

A HOTP generator can require a PIN or biometric before it displays a code. That changes the authenticator from single-factor to multi-factor. NIST calls the local PIN an activation secret. It is not sent to the verifier and is used locally to unlock the key.

The verifier requirements remain similar. It still duplicates the OTP computation without needing the activation factor. But NIST requires that the unencrypted key and activation secret be erased immediately after the code is generated. The verifier also requires throttling of consecutive failed activation attempts. The authenticator can implement throttling locally by counting failures or by producing an invalid output that the verifier rejects.

This design improves independence when the PIN and the server password differ. It does not improve phishing resistance, because the output is still typed manually.

## Validation with Published Test Vectors

RFC 4226 Appendix D provides counter values, secrets, and expected HOTP values for SHA-1. Use these vectors to validate a library integration before deploying it. Feed the counter directly into the library generator with a fixed secret and compare the output.

A mismatch usually means one of four things: the secret was decoded incorrectly, the counter was interpreted as the wrong width or byte order, the digit count differs, or the truncation offset was computed incorrectly. Check each in order. Never adjust a library to match a mistaken expectation.

Test the resynchronisation logic separately with synthetic counters. Assert that a code at the window edge is accepted, that a code one beyond the window is rejected, and that two consecutive codes reset the counter to the expected value.

## Common Misconceptions

Some teams believe HOTP is more secure than TOTP because it has no clock. The constructions are the same, and the security depends on key strength, code length, throttling, and single use. HOTP trades clock drift for counter drift, which is often harder for users to understand.

Others believe a look-ahead window of 100 is harmless. It multiplies guessing chances by 101. Keep the window as small as usability allows and rely on resynchronisation for edge cases.

Some assume that the counter can be derived from the code. It cannot; HMAC prevents that. But an observer who sees many codes still learns nothing about the key.

Finally, some treat HOTP as suitable for AAL3. It is not. AAL3 requires public-key cryptography, non-exportable keys, phishing resistance, and intent. Use a hardware security key or a certificate authenticator instead.

## Summary

HOTP computes a one-time code from a shared secret and an incrementing counter. It needs no clock, but both sides must track the counter and the verifier must allow a bounded look-ahead window. Replay resistance depends on consuming each code and updating the counter atomically. Phishing resistance is absent because the user types the code manually. Use maintained libraries, encrypt the key at rest, throttle failures, and provide resynchronisation and recovery. Continue with [[16-Counter-Synchronization-and-Drift]], [[17-Dynamic-Truncation-and-Verification-Windows]], and [[15-TOTP-Algorithm-and-Time-Steps]].

## References

- [RFC 4226: HOTP: An HMAC-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc4226) — IETF. Accessed 2026-11-27.
- [RFC 2104: HMAC: Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — IETF. Accessed 2026-11-27.
- [RFC 6238: TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-27.
- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [NIST SP 800-131A Revision 2, Transitioning the Use of Cryptographic Algorithms and Key Lengths](https://csrc.nist.gov/pubs/sp/800/131/a/r2/final) — NIST. Accessed 2026-11-27.
- [pyotp documentation](https://pyauth.github.io/pyotp/) — PyOTP contributors. Accessed 2026-11-27.
- [Key URI Format for Google Authenticator](https://github.com/google/google-authenticator/wiki/Key-Uri-Format) — Google. Accessed 2026-11-27.
