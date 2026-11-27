---
title: TOTP Algorithm and Time Steps
module: Identity and Access Management
category: OTP Internals
difficulty: Advanced
tags:
  - mfa
  - totp
  - rfc-6238
  - time-steps
  - algorithm
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# TOTP Algorithm and Time Steps

> [!info]+ Key idea
>
> TOTP turns the current time into an HOTP counter. The verifier and authenticator divide Unix time by a time step, feed the resulting integer into HMAC, and truncate the tag into a code. The time step controls both usability and exposure.

## Introduction

RFC 6238 defines the time-based one-time password algorithm as a variant of HOTP. The only structural change is the moving factor. HOTP uses an event counter that both sides increment. TOTP uses an integer derived from the current time, so no counter state must be synchronised between devices.

The algorithm is small, but the details matter. The counter is an eight-byte big-endian integer. The time step is usually 30 seconds. The start time is usually the Unix epoch. The hash algorithm and digit count must agree on both sides. A mismatch in any of these produces codes that never verify.

This note explains the formula, the parameters, a worked example, and the security effect of time-step choices. [[14-HMAC-and-Shared-Secrets]] covers HMAC, [[17-Dynamic-Truncation-and-Verification-Windows]] covers truncation and windows, and [[16-Counter-Synchronization-and-Drift]] covers drift.

## The TOTP Formula

RFC 6238 defines the moving factor C as the number of time steps since a start time T0.

C = floor((current Unix time - T0) / X)

where X is the time step in seconds. The default T0 is zero, the Unix epoch. The default X is 30.

The authenticator and verifier then compute:

TOTP = HOTP(K, C)

where K is the shared secret. HOTP applies HMAC to K and an eight-byte big-endian representation of C, then truncates the tag.

The verifier computes candidate values for C and neighbouring counters and compares them with the submitted code. Success consumes the accepted counter value so the code cannot be reused in the same step.

```mermaid
flowchart TD
  T["Read current Unix time"] --> S["Subtract start time T0"]
  S --> D["Divide by time step X"]
  D --> F["Floor to integer C"]
  F --> E["Encode C as 8 byte big-endian"]
  E --> H["HMAC with shared key K"]
  H --> TR["Dynamic truncation"]
  TR --> M["Modulo 10 to the digits"]
  M --> P["Pad with leading zeros"]
  P --> O["Displayed code"]
```

The diagram shows that TOTP is deterministic. Given the same key, time, algorithm, and digits, both sides produce the same value. There is no randomness in code generation; randomness belongs only in key generation.

## Parameters and Defaults

| Parameter | Symbol | Default | Notes |
|---|---|---|---|
| Shared secret | K | 160 bits typical | At least 112 bits required |
| Start time | T0 | 0 | Unix epoch |
| Time step | X | 30 seconds | Must change at least every two minutes |
| Hash | H | SHA-1 | SHA-256 and SHA-512 permitted |
| Digits | d | 6 | Truncation to six decimal places |

The provisioning URI conveys these parameters. An `otpauth://totp/` URI may include `secret`, `issuer`, `algorithm`, `digits`, and `period`. [[26-QR-Code-Generation]] describes the format.

## Counter Encoding

The counter C is encoded as an eight-byte unsigned big-endian integer. Big-endian means the most significant byte comes first. RFC 4226 specifies this encoding for HOTP, and RFC 6238 reuses it.

A common implementation error is encoding the counter as a decimal string. That produces a different HMAC input, so codes never match another implementation. Another error is using a signed integer or a platform-specific byte order. Use a library that handles the encoding.

For a time in November 2026, Unix time is roughly 1.79 billion seconds. Dividing by 30 gives a counter around 59 million, which fits comfortably in eight bytes. The counter will not overflow for practical timescales.

## Dynamic Truncation and Digits

Dynamic truncation uses the low four bits of the final HMAC byte as an offset. Four bytes starting at that offset form a value whose high bit is masked. The result is reduced modulo 10 to the power of d, then left-padded with zeros to d digits.

For d equal to six, the modulus is one million. The code space has one million values. The theoretical maximum of the 31-bit number is about 2.15 billion, so the modulo introduces a tiny bias toward low values. RFC 4226 accepts this bias for short codes. [[17-Dynamic-Truncation-and-Verification-Windows]] explains the step with numbers.

## Worked Example Using a Published Vector

RFC 6238 Appendix B provides test vectors for a 20-byte secret and several times. For SHA-1 with a 30-second step and six digits, the vector at time 59 seconds produces a published eight-digit value, and the six-digit code is the last six digits. Use the vector exactly as published to validate a library.

The procedure is as follows.

1. Decode the published Base32 secret.
2. Set the test clock to the published time.
3. Compute the counter with the published time step.
4. Use a maintained library to generate the code.
5. Compare with the published value.

Do not treat the published secret as anything but test data. Never use it in a real enrollment.

## Time-Step Selection

The time step controls the trade-off between usability and exposure. A 30-second step gives the user about 30 seconds to type a code before it changes. NIST states that authenticator output should allow at least one minute between changes and ideally two full minutes for usability, while also requiring clock-based nonces to change at least once every two minutes. A 30-second step with a drift window easily satisfies both, because the effective display period is longer than one step.

A shorter step reduces the time a stolen code remains valid but increases the chance that a code changes while the user is typing. A longer step helps slow typists but gives an attacker more time to relay or guess.

The verifier's lifetime is not just the step. NIST requires a defined lifetime based on expected clock drift in each direction plus network delay and user entry time. With a 30-second step and a window of one adjacent step, a code may be valid for roughly 90 seconds from the verifier's perspective. Document that value in policy.

> [!important]+ Do not widen the window to hide drift
>
> A wide window multiplies guessing chances. Correct the device clock or re-enroll instead of accepting many steps.

## Hash Algorithm Options

RFC 6238 permits SHA-1, SHA-256, and SHA-512. The library must know which to use. Store the algorithm with the credential so a service can support mixed enrollments during migration.

SHA-256 and SHA-512 produce longer tags, but the six-digit output means the practical difference is small. Choose them when policy requires a newer hash. Do not assume that changing the algorithm invalidates existing credentials; the stored parameter handles it.

## Comparison with HOTP Internals

| Aspect | TOTP | HOTP |
|---|---|---|
| Moving factor | Time-derived C | Incrementing counter |
| State on device | Clock | Counter |
| State on server | Clock | Counter |
| Drift source | Clock skew | Extra code generation |
| Typical window | Adjacent time steps | Look-ahead counters |
| Formula | HOTP(K, floor((t-T0)/X)) | HMAC(K, counter) |

The HMAC and truncation steps are identical. Only the source of C differs. That is why a single library can support both.

## Security Analysis

The code space is one million values. Rate limiting is mandatory for six-digit codes under NIST. Without throttling, an attacker can guess a code within the validity window.

Replay resistance depends on consuming accepted codes. A code that is still within the window must not be accepted twice. Record the user and counter value.

Phishing resistance is absent. The code is not bound to an origin, and the user types it manually. [[05-Phishing-Resistance]] explains why.

Key strength matters more than hash choice. A 160-bit key with SHA-1 is stronger than a 40-bit key with SHA-512.

Time source integrity matters on both sides. A device with a wildly wrong clock cannot authenticate. The verifier's clock should be synchronised through a trusted time service.

## Implementation with a Maintained Library

Use `pyotp` for generation and verification. The following illustrative example is `NOT_TESTED` and uses a synthetic identity.

```python
import hashlib
import pyotp

SECRET = pyotp.random_base32(length=32)
totp = pyotp.TOTP(SECRET, digits=6, interval=30, digest=hashlib.sha1)

uri = totp.provisioning_uri(
    name="grace.hopper@example.test", issuer_name="Lab IAM"
)

def verify(submitted: str) -> bool:
    return totp.verify(submitted, valid_window=1)
```

Prerequisites: Python 3.11 or newer and `pyotp`. Installation: `python3 -m pip install pyotp`. Explanation: `interval=30` sets X, `digits=6` sets d, and `digest` sets H. `valid_window=1` checks one step on each side. Expected output: the URI is a string and `verify` returns a Boolean.

Error handling: reject malformed codes and increment a throttle on failure. Security considerations: encrypt the secret at rest, never log the URI, and add replay consumption. Limitations: `pyotp` does not enforce throttling or single use. Testing should use RFC vectors and assert that codes outside the window fail.

## Common Mistakes

Using a non-random secret is the worst mistake. Use an approved random source.

Mismatching parameters between authenticator and verifier causes persistent failures. Store algorithm, digits, and period with the credential.

Accepting a code more than once removes replay resistance.

Using a wide window to accommodate many users with bad clocks weakens every account.

Assuming SHA-1 means insecure ignores HMAC's construction and the standards that specify it.

## Historical Development

RFC 6238 was published in 2011 to extend the HOTP standard published six years earlier. The motivation was practical: counters require state synchronisation, while almost every authenticator device already had a clock. Deriving the counter from time removed a support burden and made software authenticators straightforward.

The specification deliberately kept the HOTP core unchanged. That allowed implementations to reuse HMAC code and test vectors. It also meant that the security properties of HMAC and truncation carried over without new analysis.

NIST incorporated TOTP into its authenticator taxonomy and added operational requirements. The key must provide at least 112 bits of security strength. A clock-based nonce must change at least once every two minutes. A time-based code must have a defined lifetime covering drift, network delay, and entry time. Codes must be accepted only once. These requirements translate the algorithm into a usable authentication method.

## STRIDE Threat Analysis

Spoofing threats include stolen keys and relay proxies. Encryption at rest and a phishing-resistant alternative address them.

Tampering threats include altered stored parameters. An attacker who changes the period or algorithm can lock out users or create predictable codes. Protect parameters with integrity controls.

Repudiation threats are handled by logging verification events without codes.

Information disclosure threats include provisioning URIs in logs and screenshots. Treat URIs as secrets.

Denial of service threats include clock failure and throttling lockout. Monitor time synchronisation and use gradual backoff.

Elevation of privilege threats include binding a new credential from a stolen session. Require step-up for binding.

## Worked Scenarios with Synthetic Identities

Scenario one: `mary.jackson@example.test` sets up TOTP with a QR code. The verification step fails because her phone clock is four minutes slow. The verifier does not widen the global window. Instead it prompts her to enable automatic time and retries successfully.

Scenario two: An attacker obtains a valid code from a phishing page and submits it twice. The second submission is rejected by the replay table. An alert is raised because a correct but consumed code indicates observation.

Scenario three: An administrator changes the TOTP period from 30 to 60 seconds on the server without re-enrolling users. Every code fails. The fix is to store the period per credential and keep it stable, or to re-enroll deliberately.

## Parameter Migration

Changing a parameter is a migration, not a configuration tweak. If the period, digits, or algorithm changes, existing credentials must be re-enrolled or interpreted with their original parameters. Store a parameter set with each credential and version it.

A phased migration keeps old credentials valid under old parameters while new enrolments use the new set. The verifier selects parameters from the credential record, not from global state. Notify users and provide a clear reason for re-enrollment.

## Testing and Validation Checklist

A lab validation plan should assert the following. RFC vectors produce published values. Counter encoding is eight-byte big-endian. A code from the current step verifies. A code from an adjacent step verifies within the configured window. A code two steps away fails. A consumed code fails on a second attempt. A code with a changed digest or digit count fails. No secret or URI appears in logs. Throttling persists across attempts.

## Parameter Interactions and Failure Analysis

The four TOTP parameters are not independent in practice. The time step determines how long a code stays on screen. The window determines how many steps are checked. The digit count determines guessing resistance. The digest determines the tag length. A change to one parameter changes the effective security of the others.

A 30-second step with a window of one checks three steps. A 60-second step with the same window checks three minutes of verifier time. A shorter step reduces exposure but risks a code changing while the user types. A longer window compensates for clock drift but multiplies guessing chances.

NIST requires that a clock-based nonce change at least once every two minutes. A 30-second step satisfies that comfortably. A 120-second step is the upper boundary. A 300-second step would violate the rule regardless of how the verifier is configured.

### Counter Derivation Details

Unix time counts seconds since 1 January 1970, excluding leap seconds. TOTP divides that value by the time step and takes the floor. The result is an integer that increases at each boundary. RFC 6238 states that the counter is an eight-byte big-endian value.

For a time near November 2026, Unix time is roughly 1.79 billion seconds. Dividing by 30 gives approximately 59.7 million. Encoded as eight bytes, the value begins with several zero bytes. A library handles this. Manual implementations often fail because they encode the counter as a decimal string.

The start time T0 defaults to zero. Some systems use a different T0, but both sides must agree. Store T0 with the credential if it is ever changed. A mismatch produces codes that never verify.

### Digest and Digit Interactions

RFC 6238 permits SHA-1, SHA-256, and SHA-512. The tag is 20, 32, or 64 bytes. Dynamic truncation uses four bytes regardless, so the digest choice does not change the code length. It changes the input pool from which the offset selects bytes.

The digit count is independent. Six digits are standard. Eight digits reduce guessing probability but increase typing errors. NIST allows as few as six decimal digits and requires throttling for shorter outputs. Choose six for usability and rely on rate limiting.

Changing the digest or digit count is a credential migration. Store both values per credential. During a phased migration the verifier selects parameters from the credential record. A global change breaks every existing authenticator.

### Clock Synchronisation Requirements

The verifier's clock should be synchronised through a trusted network time service. A wrong server clock causes widespread failures. The authenticator clock is outside the organisation's control, so the window handles it.

Network Time Protocol, shortened to NTP, is the common synchronisation mechanism. Use authenticated time where policy requires it. Monitor clock offset on verifiers and alert on large jumps. A sudden jump can invalidate codes for a short period and confuse users.

Mobile devices normally synchronise time automatically. Users who disable automatic time often experience verification failures. Support guidance should include enabling automatic time before re-enrolling a credential.

### Worked Failure Scenarios with Synthetic Identities

Scenario one: `grace.hopper@example.test` uses a phone whose clock is two minutes slow. A window of one fails. The correct response is to correct the clock, not to widen the window globally. Widening to eight steps would increase guessing chances by a factor of more than five for all users.

Scenario two: `alan.turing@example.test` changes the digest from SHA-1 to SHA-256 in an authenticator application while the verifier still expects SHA-1. Every code fails. The remedy is to keep the stored parameter and configure the application to match.

Scenario three: A verifier restart resets its clock to an older value because time synchronisation failed. Codes from the future fail. Monitoring clock offset detects the problem quickly.

### Standards Cross-Reference

RFC 4226 defines HOTP and the truncation procedure. RFC 6238 defines TOTP as HOTP with a time-derived counter. NIST SP 800-63B requires at least 112 bits of key strength, a nonce that changes at least every two minutes, and a defined code lifetime. NIST SP 800-131A Rev.2 gives the strength floor.

These documents are consistent. A 160-bit key with a 30-second step, six digits, and SHA-1 satisfies the base algorithm and the NIST requirements. The verifier still needs throttling, single use, and encrypted storage, which are implementation responsibilities.

### Validation Programme

Build a test harness that uses RFC vectors for each digest. Confirm that the counter encoding is eight-byte big-endian. Confirm that a code from the previous step verifies once and that a code two steps away fails. Confirm that changing the digest or digits produces a different code. Confirm that the stored credential carries its parameters.

Run the harness whenever the library version changes. A dependency upgrade can change defaults. Treat the parameters as part of the credential, not as configuration that can change silently.

### Operational Metrics

Track the distribution of accepted offsets without logging codes. If most users verify at the current step, the window is well sized. If many rely on an adjacent step, investigate clock synchronisation. If a few accounts always need the maximum offset, contact those users.

Track verification failures by reason: wrong code, expired window, replay, and throttle. A high expired count suggests a delivery or entry-time problem. A high replay count suggests an active attack. [[18-OTP-Replay-Prevention]] explains the alerting.

## Further Implementation Notes and Review

Time-step computation is a boundary between two clocks. Even a perfectly implemented algorithm cannot compensate for a verifier whose clock jumps. Deploy a trusted time service, monitor offset, and alert on changes larger than a few seconds. A jump backwards can make codes from the future fail; a jump forwards can make old codes appear current. [[16-Counter-Synchronization-and-Drift]] covers the handling.

The RFC test vectors are the ground truth for algorithm correctness. They cover SHA-1, SHA-256, and SHA-512 at several times. A harness should feed the vector time into the library through a testing helper and compare the generated value. Do not change the published secret or time to make a test pass. If a vector fails, inspect key decoding, counter encoding, digest selection, and digit count in that order.

Parameter storage is a long-term concern. A credential created years ago may carry a digest that is no longer the default. Store algorithm, digits, period, and start time with the credential. A migration can then reinterpret old credentials correctly while new enrollments use updated settings. A global parameter change breaks every existing authenticator and is a common operational incident.

The user-facing effect of the step is straightforward. A code changes every thirty seconds, so a user who hesitates may see it change before submission. A window of one adjacent step covers that. A wider window helps a slow typist but weakens guessing resistance for everyone. Provide clear guidance and keep the window narrow.

Rate limiting is not optional. Six digits and three candidate steps give a meaningful chance over many attempts. NIST requires throttling when output is shorter than 64 bits. Use a per-account counter that survives new sessions and a per-source counter for distributed attacks. [[18-OTP-Replay-Prevention]] explains the shared state needed across instances.

A final review point is the distinction between code validity and credential validity. A code may be mathematically valid for a time step while the credential is suspended or revoked. The verifier must check status before computing codes. [[31-MFA-Status-Management]] defines the states that the verification path must respect.

## Closing Perspective

The algorithm is deliberately small. Its strength comes from the key, the throttling, and the verifier's state rather than from complexity. A learner who understands the formula can debug a broken integration, but a secure deployment still needs all the surrounding controls. Keep parameters with credentials, validate with published vectors, and treat every change to the window as a security decision.

## Summary

TOTP converts time into an HOTP counter using floor((t-T0)/X), then applies HMAC and dynamic truncation. Defaults are a 30-second step, six digits, SHA-1, and an epoch start time. Store the parameters with the credential. Rate limit, consume codes once, and keep the drift window narrow. Continue with [[16-Counter-Synchronization-and-Drift]] and [[17-Dynamic-Truncation-and-Verification-Windows]].

## References

- [RFC 6238: TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-27.
- [RFC 4226: HOTP: An HMAC-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc4226) — IETF. Accessed 2026-11-27.
- [RFC 2104: HMAC: Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — IETF. Accessed 2026-11-27.
- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [NIST SP 800-131A Revision 2, Transitioning the Use of Cryptographic Algorithms and Key Lengths](https://csrc.nist.gov/pubs/sp/800/131/a/r2/final) — NIST. Accessed 2026-11-27.
- [pyotp documentation](https://pyauth.github.io/pyotp/) — PyOTP contributors. Accessed 2026-11-27.
- [Key URI Format for Google Authenticator](https://github.com/google/google-authenticator/wiki/Key-Uri-Format) — Google. Accessed 2026-11-27.
