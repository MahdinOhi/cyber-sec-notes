---
title: Counter Synchronization and Drift in OTP Systems
module: Identity and Access Management
category: OTP Internals
difficulty: Advanced
tags:
  - mfa
  - otp
  - drift
  - resynchronization
  - time-steps
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Counter Synchronization and Drift in OTP Systems

> [!info]+ Key idea
>
> HOTP drifts when the device generates more codes than the verifier accepts. TOTP drifts when clocks disagree. Both systems use bounded windows and careful resynchronisation; wide windows trade usability for guessing exposure.

## Introduction

OTP systems rely on a moving factor that both sides must agree on. In HOTP the moving factor is an event counter. In TOTP it is a time step. Agreement is rarely perfect. Users press buttons without logging in, phones lose time, and servers restart mid-transaction. Drift is the difference between the authenticator's moving factor and the verifier's expectation.

Drift is not a cryptographic weakness. HMAC still produces correct tags. The problem is that the verifier may compute the tag for the wrong counter or time step. The engineering task is to find the right value without making guessing easy.

This note explains the causes of drift, the mathematics of windows, resynchronisation procedures, and the NIST lifetime requirement. It builds on [[08-HOTP]], [[15-TOTP-Algorithm-and-Time-Steps]], and [[17-Dynamic-Truncation-and-Verification-Windows]].

## Sources of Drift in HOTP

HOTP drift occurs when the authenticator advances its counter more often than the verifier advances its own.

The user may generate codes while exploring the device or testing the application. Each generation increments the counter but no code is submitted.

The user may submit a code that is valid but the server may crash before persisting the new counter. The server stays behind.

The user may generate codes for a different service using the same device, if the device mishandles multiple credentials.

An attacker with physical access to a token may press the button repeatedly to push the counter beyond the verifier's window. This is a denial-of-service attack.

The verifier's normal response is a look-ahead window. It computes codes for counters from its stored value up to the stored value plus a small number, commonly ten. If a submitted code matches counter C, the verifier sets its counter to C+1. The window then moves forward.

> [!warning]+ Bounded windows only
>
> An unbounded search makes every observed code valid indefinitely. Keep the window small and rate limit verification.

## Sources of Drift in TOTP

TOTP drift comes from clock disagreement between the authenticator and the verifier.

The phone clock may be set incorrectly or may drift over months because of a weak oscillator.

The verifier's clock may be wrong if time synchronisation fails.

A user may generate a code just before a time-step boundary and submit it just after. The code belongs to the previous step, which is legitimate. RFC 6238 notes that codes should not be accepted if the time step has passed without a grace period, so implementations use adjacent steps.

Network delay and user entry time add a few seconds. NIST requires the lifetime to include both.

The verifier handles TOTP drift by checking adjacent time steps. A common setting is one step on each side. With a 30-second step, that covers roughly 90 seconds of verifier time.

## Comparing the Two Drift Models

| Aspect | HOTP | TOTP |
|---|---|---|
| Moving factor | Event counter | Time-derived integer |
| Drift cause | Extra code generation | Clock disagreement |
| Window type | Look-ahead counters | Adjacent time steps |
| State to persist | Counter and consumed codes | Consumed codes by step |
| Resynchronisation | Two consecutive codes | Clock correction or re-enrollment |
| Attack on drift | Button flooding | Clock manipulation |

HOTP drift is cumulative and unbounded in principle, because the user can keep pressing the button. TOTP drift is bounded by how far the clock can be wrong. That is one reason TOTP is more common.

## The Mathematics of Windows

Let W be the number of candidate values checked. For a six-digit code, the chance that a random guess matches any one candidate is W divided by one million. With W equal to three, the chance is about one in 333,000 per attempt. With W equal to 21, it is about one in 47,600.

NIST requires rate limiting when the authenticator output is shorter than 64 bits. Six decimal digits are about 19.9 bits, well below the threshold. A narrow window and throttling work together. A wide window without throttling is unsafe.

For HOTP, the effective window also depends on how quickly the verifier advances its counter after success. Advancing to the matched counter plus one prevents old codes from remaining valid.

For TOTP, the window should cover expected drift plus entry time, not the maximum conceivable clock error. If a device is more than the window away, re-enrollment is safer than widening the window for everyone.

## NIST Requirements on Lifetime

NIST SP 800-63B states that time-based OTPs shall have a defined lifetime determined by the expected clock drift in either direction of the authenticator over its lifetime plus an allowance for network delay and claimant entry of the OTP. It also states that a clock-based nonce shall change at least once every two minutes.

These requirements imply that implementers must document their parameters. A 30-second step with a window of one gives a lifetime of about 90 seconds, which covers modest drift and entry time. A 60-second step with a window of one gives roughly three minutes. A five-minute step would violate the two-minute nonce change rule.

The guideline also states that verifiers shall accept a given OTP only once while it is valid. Drift handling must therefore be compatible with replay prevention. Accepting three adjacent steps means tracking consumed codes for all three.

## HOTP Resynchronisation

When the token counter moves beyond the look-ahead window, verification fails. A resynchronisation procedure can recover without re-enrolling.

The verifier asks for two consecutive codes. The user generates the first, then the second, and submits both. The verifier searches a larger range for a pair of adjacent counters whose codes match both submitted values. If exactly one pair matches, the verifier sets its counter to the second matched counter plus one.

The two-code requirement matters. A single code could match many counters in a large range by chance. Two consecutive codes narrow the match substantially.

Resynchronisation must be throttled more strictly than ordinary verification, because it deliberately uses a large search range. Limit attempts per account, require an authenticated primary factor, and log the event. If resynchronisation fails repeatedly, revoke and re-enroll the credential.

```mermaid
flowchart TD
  F["Ordinary verification fails"] --> R["User requests resynchronisation"]
  R --> A["Primary factor rechecked"]
  A --> C["User generates two consecutive codes"]
  C --> S["Verifier searches expanded range for adjacent pair"]
  S --> U["Unique pair found"]
  U --> N["Counter set to second value plus one"]
  N --> OK["Credential restored"]
  S --> M["No unique pair or attempts exhausted"]
  M --> X["Revoke and re-enroll"]
```

The diagram shows that resynchronisation is a controlled recovery path, not a bypass. The primary factor is rechecked and the outcome is logged.

## TOTP Drift Handling

TOTP does not need counter resynchronisation. The verifier checks neighbouring steps. If the device clock is consistently outside the window, the remedy is to correct the clock.

Some implementations learn a per-credential time offset. After a successful verification at step C+k, the verifier stores an offset of k steps and applies it to future attempts. This improves usability for a device with a stable but wrong clock.

Offset learning needs safeguards. Bound the offset to a small range, update it only on successful verification with a fresh code, and never let it drift without limit. An attacker who can influence verification might otherwise push the offset toward their own time step. [[18-OTP-Replay-Prevention]] covers the replay records that must accompany any offset.

> [!important]+ Do not confuse step validity with code consumption
>
> A code from an adjacent step may be valid for verification, but once accepted it must be consumed. Validity describes time; consumption enforces single use.

## Implementation Pattern

The following illustrative Python example is `NOT_TESTED`. It uses `pyotp` and a simple replay record to handle drift safely.

```python
import os
import pyotp
from cryptography.fernet import Fernet

cipher = Fernet(os.environ["MFA_KEY"].encode("ascii"))

def verify_with_drift(encrypted_key: bytes, submitted: str,
                      consumed: set[tuple[str, int]]) -> int | None:
    secret = cipher.decrypt(encrypted_key).decode("ascii")
    totp = pyotp.TOTP(secret)
    for offset in (-1, 0, 1):
        step = totp.timestep() + offset
        expected = totp.at(step)
        if pyotp.utils.strings_equal(expected, submitted):
            marker = (secret, step)
            if marker in consumed:
                return None
            consumed.add(marker)
            return step
    return None
```

Explanation: the function checks three steps, uses a constant-time comparison helper, and records consumed markers keyed by secret and step. Expected output is the accepted step or `None`.

Error handling: fail closed on decryption errors. Reject malformed codes. Security considerations: the consumed set must be durable in production and shared across application instances. Limitations: the example omits throttling and persistent offset learning. Testing should assert that a previous-step code verifies once, that a two-step-old code fails, and that a consumed code fails on reuse.

## Threat Analysis

Counter flooding against HOTP is a denial-of-service attack. Rate limit generation requests where possible and cap the search range.

Clock manipulation against TOTP can move a device outside the window. Treat this as user error or compromise, not as a reason to widen windows globally.

Replay across windows occurs when the same code is accepted in two adjacent steps. Consumption records keyed by secret and step prevent it.

Resynchronisation abuse is possible when a large search range is available. Require the primary factor and strict throttling.

## Operational Guidance

Measure drift in production. Track the distribution of accepted offsets without logging codes. If many users rely on an adjacent step, investigate clock synchronisation or entry time rather than widening the window.

Provide clear user guidance. Tell users to enable automatic time and to press a hardware token only when logging in.

Document the window and lifetime in policy so auditors can verify compliance with NIST.

## Common Mistakes

Using an unlimited look-ahead range is the most dangerous mistake.

Resetting the failed counter on each new challenge enables guessing.

Learning an offset without a bound pushes credentials further out of sync over time.

Treating a valid code as fresh after acceptance enables replay.

Re-enrolling unnecessarily after a single failure frustrates users; use resynchronisation where safe.

## Historical Perspective

RFC 4226 anticipated counter drift and included a resynchronisation discussion. Early hardware tokens had buttons specifically to generate codes, so extra generation was common. Verifiers implemented look-ahead windows of varying sizes, sometimes too large. Experience showed that a small window plus a two-code resynchronisation procedure gave better security than a large permanent window.

RFC 6238 removed counter drift by using time, but introduced clock drift. The specification lets implementers choose the time step and includes test vectors at several times. NIST added the lifetime requirement so that drift allowances are explicit rather than accidental.

## STRIDE Threat Analysis

Spoofing threats include replay of observed codes. Consumption records prevent it.

Tampering threats include modification of stored counters or offsets. Use authenticated storage for credential state.

Repudiation threats are handled by logging drift events and resynchronisation outcomes.

Information disclosure threats include logs that accidentally contain codes. Keep code values out of logs.

Denial of service threats include counter flooding and clock manipulation. Rate limit and bound offsets.

Elevation of privilege threats include a resynchronisation path that skips the primary factor. Recheck it.

## Worked Scenarios with Synthetic Identities

Scenario one: `linus.torvalds@example.test` presses a hardware HOTP token twenty times. The verifier counter is at five with a window of ten. Verification fails. Resynchronisation asks for two consecutive codes, finds a unique adjacent pair in a range of one hundred, and sets the counter. No re-enrollment is needed.

Scenario two: `radia.perlman@example.test` travels with a phone whose clock drifts by 90 seconds. The verifier accepts a code from the previous step and stores a bounded offset of minus one step. Later attempts use the offset. After the user corrects the clock, successful verification at the current step clears the offset.

Scenario three: An attacker submits a code from an adjacent step twice. The first attempt succeeds and records the marker. The second attempt matches the same step and is rejected. An alert is raised.

## Testing and Validation Checklist

A lab plan should assert the following. A code at the window edge verifies once. A code one beyond the window fails. Two consecutive codes resynchronise a HOTP credential to the expected counter. Resynchronisation requires the primary factor. Resynchronisation attempts are throttled. A learned TOTP offset is bounded. A consumed marker is durable across service restarts. Acceptance of a code from one step does not permit reuse in another step.

## Deep Dive into Drift Mathematics

Drift can be modelled as an integer difference between the authenticator's moving factor and the verifier's expectation. Let A be the authenticator counter or time step and let V be the verifier's value. Drift D equals A minus V. A verifier accepts when D falls inside the configured window.

For HOTP, D increases by one each time the user generates a code without a successful login. It never decreases on its own. The verifier recovers by advancing V to the matched counter plus one. For TOTP, D is determined by clock difference divided by the time step. It may be positive or negative and may change as clocks are corrected.

A bounded window is safe only when throttling limits attempts. With W candidates and a six-digit code, the per-attempt guessing probability is approximately W divided by one million. If W is three and the failed-attempt limit is five, the cumulative probability is about fifteen in a million. If W is one hundred, it rises to about five hundred in a million. The difference is significant.

### Resynchronisation Security

The two-code resynchronisation procedure is a careful compromise. A single code found in a large search range could match by chance. Two consecutive codes are much less likely to match by chance, because the verifier requires adjacent counters.

The search range for resynchronisation should still be bounded. A range of one hundred counters with two codes gives a small but nonzero chance of a coincidental match. Use a strict attempt limit and require the primary factor. Log every resynchronisation event and review a sample.

If resynchronisation fails repeatedly, revoke and re-enroll. Continuing to enlarge the search range is a dangerous path. An attacker with physical access to a token can keep pressing the button to exhaust any practical range.

### Time Offset Learning

Some verifiers learn a per-credential time offset after a successful verification at a neighbouring step. The offset is applied to future attempts. This improves usability for a device with a stable clock error.

Offset learning needs safeguards. Bound the offset to a small range, such as plus or minus three steps. Update it only when a code verifies at that offset and is consumed. Clear it when a code verifies at the current step. Never allow an attacker to influence the offset through failed attempts.

Store the offset with the credential and protect it with integrity controls. A tampered offset could shift the accepted window toward an attacker's time step.

### Comparison with Other Synchronisation Problems

Counter drift resembles sequence number problems in network protocols. TCP uses sequence numbers and windows to handle loss and reordering. OTP systems use a similar idea with a much smaller window and a human in the loop. The difference is that an OTP attacker can guess values, so the window must be small.

Clock drift resembles certificate validity checks. Both require a trusted time source and a tolerance. Certificates use minutes or hours; OTP uses seconds. The same operational lesson applies: synchronise the verifier clock and monitor it.

### Worked Numerical Example with Synthetic Identities

Assume `barbara.liskov@example.test` has a HOTP credential with verifier counter 100 and a look-ahead window of ten. The user presses the token fifteen times and submits the code for counter 115. The verifier searches 100 through 110 and fails. Resynchronisation asks for codes at 115 and 116. The verifier searches a range of 100 for two adjacent values and finds a unique pair. It sets the counter to 117. The window then covers 117 through 127.

Assume `dennis.ritchie@example.test` has a TOTP credential with a verifier clock one minute ahead of the phone. With a 30-second step, the phone is two steps behind. A window of one fails. A bounded learned offset of minus two steps would allow verification, but the safer action is to correct the phone clock.

### Standards Guidance

NIST SP 800-63B requires clock-based authenticators to change the nonce at least once every two minutes. It requires TOTP lifetime to account for expected drift in either direction plus network delay and user entry time. It requires codes to be accepted only once while valid. Drift handling therefore cannot be separated from replay prevention.

RFC 4226 discusses resynchronisation for HOTP. RFC 6238 includes test vectors across time values. Use the standards as the source of truth rather than vendor guidance when parameters differ.

### Testing Checklist

A lab validation plan should assert the following. A counter at the look-ahead edge verifies. A counter one beyond fails. Two consecutive codes resynchronise to the expected value. Resynchronisation requires the primary factor and is throttled. A TOTP code from one adjacent step verifies. A code two steps away fails. A learned offset is bounded and clears on a current-step success. A consumed marker is durable. No code appears in logs.

### Common Operational Errors

Increasing the window to solve support tickets is the most common error. It weakens every account. Correct clocks and re-enroll drifting devices instead.

Forgetting to persist the counter after HOTP success causes repeated drift. Write the counter and consumed marker in one transaction.

Treating all authenticators as having counters causes false rejections. Some WebAuthn authenticators do not implement counters. Follow the library guidance.

## Additional Operational Guidance and Review

Drift handling is a balance between user experience and guessing resistance. The safest approach is to keep windows narrow and fix the underlying cause of drift. For HOTP that means telling users not to generate codes unnecessarily and performing a guarded resynchronisation when they do. For TOTP it means enabling automatic time on devices and correcting the verifier clock.

Never widen a window as a permanent response to support tickets. Each additional candidate increases the chance that a random guess succeeds. If many users struggle, investigate the distribution of accepted offsets. A cluster at one neighbouring step suggests a systematic clock error that can be fixed. A uniform spread suggests an attack or a parameter mismatch.

Resynchronisation is itself a privileged operation. Require the primary factor, bound the search range, and throttle attempts. Two consecutive codes provide a strong check because a coincidental match of two adjacent counters is unlikely. If the procedure fails, revoke and re-enroll rather than expanding the range indefinitely.

Offset learning can improve TOTP usability for a device with a stable clock error. Bound the offset, update it only on successful verification, and clear it when a current-step code succeeds. Store it with integrity protection. A tampered offset could shift the accepted window in an attacker's favour.

The standards are clear on lifetime. NIST requires clock-based nonces to change at least once every two minutes and time-based codes to have a defined lifetime based on drift, network delay, and entry time. RFC 4226 and RFC 6238 define the algorithms but leave window sizing to implementers. Document the chosen window and lifetime in policy.

Testing should cover the edges. Assert that a code at the look-ahead boundary verifies, that one beyond fails, that two consecutive codes resynchronise correctly, and that a learned offset is bounded. Confirm that a consumed marker survives service restarts and that no code appears in logs. These checks catch the most common implementation errors.

## Closing Perspective

Drift is inevitable in any moving-factor system. The goal is not to eliminate it but to handle it within bounds that do not weaken guessing resistance. HOTP needs a guarded resynchronisation procedure. TOTP needs a narrow window and, optionally, a bounded learned offset. Both need durable consumed markers so a corrected drift does not reopen a replay path. Document the chosen window and lifetime so the design can be reviewed.

## Summary

HOTP drifts when the authenticator counter advances beyond the verifier's window. TOTP drifts when clocks disagree. Both use bounded windows; HOTP adds a two-code resynchronisation procedure and TOTP may learn a bounded offset. NIST requires a defined code lifetime covering drift, delay, and entry time, and single-use acceptance. Keep windows narrow, throttle failures, and record consumed codes. Continue with [[17-Dynamic-Truncation-and-Verification-Windows]] and [[18-OTP-Replay-Prevention]].

## References

- [RFC 4226: HOTP: An HMAC-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc4226) — IETF. Accessed 2026-11-27.
- [RFC 6238: TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-27.
- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [pyotp documentation](https://pyauth.github.io/pyotp/) — PyOTP contributors. Accessed 2026-11-27.
- [NIST SP 800-131A Revision 2, Transitioning the Use of Cryptographic Algorithms and Key Lengths](https://csrc.nist.gov/pubs/sp/800/131/a/r2/final) — NIST. Accessed 2026-11-27.
