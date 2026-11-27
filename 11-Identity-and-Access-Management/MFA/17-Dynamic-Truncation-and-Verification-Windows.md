---
title: Dynamic Truncation and Verification Windows
module: Identity and Access Management
category: OTP Internals
difficulty: Advanced
tags:
  - mfa
  - otp
  - truncation
  - rfc-4226
  - verification-window
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Dynamic Truncation and Verification Windows

> [!info]+ Key idea
>
> Dynamic truncation turns a long HMAC tag into a short code using a tag-dependent offset. The verification window decides how many moving-factor values are checked. Both details control guessing exposure and interoperability.

## Introduction

An HMAC tag is 20 bytes with SHA-1 or 32 bytes with SHA-256. A user can type six decimal digits. HOTP and TOTP must reduce the tag to a short code without introducing bias or platform differences. RFC 4226 defines a procedure called dynamic truncation for this purpose.

The verification window is the companion problem. Because clocks and counters drift, the verifier checks more than one candidate value. Every extra candidate gives an attacker another chance to guess. The window must be wide enough for legitimate use and narrow enough to keep guessing hard.

This note explains the truncation procedure with a worked example, the verification window design, code-length trade-offs, and the NIST throttling requirement. It supports [[07-TOTP]], [[08-HOTP]], [[14-HMAC-and-Shared-Secrets]], and [[16-Counter-Synchronization-and-Drift]].

## The Dynamic Truncation Procedure

RFC 4226 section 5.4 defines dynamic truncation as follows. Let the HMAC result be an array of bytes indexed from zero.

1. Take the low four bits of the last byte of the tag. This value is the offset, from zero to fifteen.
2. Take the four bytes beginning at that offset.
3. Mask the most significant bit of the first of those bytes, leaving a 31-bit value.
4. Interpret the four bytes as a big-endian integer.
5. Reduce the integer modulo 10 to the power of the digit count.
6. Left-pad the result with zeros to the required number of digits.

The offset depends on the tag, so an attacker cannot target a fixed part of the HMAC output. Masking the high bit avoids differences between signed and unsigned integer representations across languages.

```mermaid
flowchart TD
  H["HMAC tag bytes"] --> L["Read low four bits of final byte"]
  L --> O["Offset value 0 to 15"]
  O --> S["Select four bytes at offset"]
  S --> M["Mask high bit of first byte"]
  M --> I["Interpret as big-endian integer"]
  I --> R["Modulo 10 to the digit count"]
  R --> P["Left-pad with zeros"]
  P --> C["User-facing code"]
```

The diagram shows that truncation is deterministic. The same tag always produces the same code. There is no random choice in truncation; randomness appears only when the key is generated.

## Worked Example

Assume a SHA-1 HMAC tag with 20 bytes. Suppose the final byte is 0xEF. The low four bits are 0xF, or decimal fifteen. The offset is fifteen. The bytes at positions fifteen, sixteen, seventeen, and eighteen form the selected value. Suppose those bytes are 0x3A, 0x7B, 0xC1, 0x09. Masking the high bit of the first byte turns 0x3A into 0x3A because its high bit is already zero. The 31-bit integer is 0x3A7BC109, which is 981,680,137 in decimal.

For six digits, reduce modulo one million. 981,680,137 modulo 1,000,000 equals 680,137. The displayed code is `680137`.

If the final byte had been 0x03, the offset would be three. A different set of four bytes would be used. That is the data-dependent selection.

The example uses invented bytes for illustration. Production validation should use the published RFC vectors, not invented values.

## Bias and Code Length

The 31-bit integer ranges from zero to 2,147,483,647. Reducing modulo one million maps values above 1,999,999 onto lower ranges a second time. Codes from zero to 147,647 are slightly more likely than codes from 147,648 to 999,999. RFC 4226 accepts this small bias for short codes.

The bias is negligible for practical security compared with throttling. With six digits, a random guess has a probability close to one in a million. With eight digits, it is close to one in a hundred million.

Longer codes reduce guessing but increase typing errors. NIST allows truncation to as few as six decimal digits and requires throttling when output is shorter than 64 bits. Six digits plus throttling is the usual balance.

## Verification Window Design

The verifier computes the expected code for each candidate moving-factor value in its window. A match is accepted if the code has not been consumed.

For TOTP, candidates are time steps around the current step. A symmetric window of one checks the previous, current, and next step. That is three candidates. For HOTP, candidates are counters from the stored counter up to a look-ahead limit. A look-ahead of ten gives eleven candidates.

The effective guessing probability is the number of candidates divided by the code space. A TOTP window of one gives about three in a million per attempt. With a failed-attempt limit of five, the chance of guessing by brute force is about fifteen in a million, which is acceptable when combined with account lockout and notification.

A wide window changes the arithmetic quickly. Fifty candidates give a fifty-in-a-million chance per attempt. That is still small, but it removes much of the margin that throttling provides.

> [!important]+ Window size is a security parameter
>
> Treat the window as security-relevant configuration. Change it only with a documented rationale and a review of throttling settings.

## Relationship to NIST Requirements

NIST SP 800-63B requires rate limiting for OTP verifiers when output is shorter than 64 bits. It requires verifiers to accept a given OTP only once while it is valid. It requires time-based OTPs to have a defined lifetime covering expected drift, network delay, and entry time.

These three requirements interact with truncation and windows. Short codes need throttling. Multiple candidate steps need replay records for each step. A long lifetime gives an attacker more time to use an observed code, so consumption is essential.

NIST also states that verifiers shall use approved encryption and an authenticated protected channel when collecting an OTP. Truncation and windows do not protect the code in transit; TLS does.

## Implementation with a Maintained Library

Use `pyotp` for generation and comparison. The following illustrative example is `NOT_TESTED`. It demonstrates a verification loop with three candidates and a replay set.

```python
import hashlib
import os
import pyotp
from cryptography.fernet import Fernet

cipher = Fernet(os.environ["MFA_KEY"].encode("ascii"))

def verify_window(encrypted_key: bytes, submitted: str,
                  consumed: set[tuple[str, int]]) -> int | None:
    secret = cipher.decrypt(encrypted_key).decode("ascii")
    totp = pyotp.TOTP(secret, digits=6, interval=30, digest=hashlib.sha1)
    current = totp.timestep()
    for step in (current - 1, current, current + 1):
        expected = totp.at(step)
        if pyotp.utils.strings_equal(expected, submitted):
            marker = (secret, step)
            if marker in consumed:
                return None
            consumed.add(marker)
            return step
    return None
```

Explanation: the function checks three steps, uses a constant-time comparison helper, and records a consumed marker per secret and step. Expected output is the accepted step or `None`.

Error handling: reject malformed input, fail closed on decryption errors, and increment a throttling counter on failure. Security considerations: the consumed set must be durable and shared across instances. Limitations: the example omits throttling, offset learning, and database transactions. Testing should assert that each of the three steps verifies once, that a step outside the window fails, and that a consumed code fails on reuse.

## Security Analysis

Phishing is the dominant residual risk. Truncation and windows do not bind the code to an origin, so a relay works. [[05-Phishing-Resistance]] explains why public-key methods are needed.

Guessing is controlled by code length, window size, and throttling. Change all three together.

Replay is controlled by consumption records. A code accepted in one step must be rejected in all candidates.

Side channels are reduced by constant-time comparison. A naive loop that exits early on the first mismatched character can leak information.

Interoperability depends on exact parameter agreement. A different digit count, digest, or byte order produces a different code. Use RFC vectors to validate.

## Common Mistakes

Using a fixed offset instead of the tag-dependent offset breaks the standard and weakens the design.

Forgetting to mask the high bit causes platform-dependent codes.

Using a signed integer interpretation changes the result on some systems.

Checking a very wide window to reduce support tickets multiplies guessing chances.

Comparing strings with the equality operator instead of a constant-time function introduces a timing side channel.

Accepting the same code twice removes replay resistance.

## Historical Rationale

RFC 4226 considered several ways to reduce an HMAC tag to a short code. Taking a fixed prefix would be simple, but it would expose the same bytes every time and make implementation differences more likely. Extracting bits from a data-dependent position, known as dynamic truncation, gives every byte of the tag a chance to influence the result and avoids dependence on a single region.

The mask on the high bit solved a portability problem. Languages differ in how they interpret a four-byte value with the top bit set. Masking it guarantees a positive 31-bit integer everywhere. RFC 4226 includes test vectors so implementations can prove compatibility.

Verification windows emerged from operational experience. Without a window, small clock errors caused widespread lockouts. With too large a window, brute-force attacks became practical. The standards therefore leave the window as an implementation parameter while requiring throttling.

## STRIDE Threat Analysis

Spoofing threats include guessed codes and relayed codes. Throttling and phishing-resistant alternatives address them.

Tampering threats include altered parameters such as digit count or digest. Store parameters with integrity controls.

Repudiation threats are handled by logging verification outcomes without code values.

Information disclosure threats include codes in logs and memory dumps. Minimise retention.

Denial of service threats include lockouts from repeated failures. Use gradual backoff and careful thresholds.

Elevation of privilege threats include reuse of a consumed code across application instances. Use a shared durable replay store.

## Worked Scenarios with Synthetic Identities

Scenario one: `ada.lovelace@example.test` uses a six-digit TOTP code. An attacker makes five guesses per minute for an hour. Throttling locks the credential after the configured limit. Without throttling, three candidate steps and a million-value space would still offer a meaningful chance over many attempts.

Scenario two: A service changes its digit count from six to eight without updating stored credential parameters. All existing users fail verification. The fix is a per-credential parameter set or a coordinated re-enrollment.

Scenario three: An attacker observes a valid code and tries it in two adjacent time steps on different application servers. One server holds a local replay cache and accepts it. The fix is a shared replay store with atomic writes.

## Interoperability Matrix

| Parameter | SHA-1 TOTP | SHA-256 TOTP | SHA-1 HOTP |
|---|---|---|---|
| Tag length | 20 bytes | 32 bytes | 20 bytes |
| Offset range | 0 to 15 | 0 to 15 | 0 to 15 |
| Selected bytes | 4 | 4 | 4 |
| Digit count | 6 typical | 6 or 8 | 6 typical |
| Counter encoding | 8-byte big-endian time step | Same | 8-byte big-endian counter |

The procedure is identical across rows; only the tag length and moving factor change. That is why one library can support all variants.

## Testing and Validation Checklist

A lab plan should assert the following. Published RFC vectors produce the expected codes. A code from the previous, current, and next step verifies once. A code two steps away fails. A consumed code fails on reuse across instances. A wrong digit count fails. A constant-time comparison is used. No code appears in logs. Throttling persists across attempts.

## Common Misconceptions

Some readers believe a longer HMAC tag produces a longer code automatically. The digit count is a separate parameter.

Others believe dynamic truncation hides the code. It does not; the code is meant to be displayed.

Some assume a wider window is harmless because six digits are hard to guess. The window multiplies the chance per attempt.

Finally, some assume truncation is where phishing resistance comes from. It is not; origin binding is a protocol property.

## Deep Dive into Truncation Bias and Window Math

Dynamic truncation selects four bytes from a data-dependent offset. The selected value is interpreted as a big-endian integer with the high bit masked, giving a range from zero to 2,147,483,647. Reducing that range modulo one million maps the first 147,648 values twice. Codes from 000000 through 147647 are therefore slightly more likely than codes from 147648 through 999999.

The bias is about seven percent in relative terms for the favoured range. It matters for mathematical purity but is dwarfed by throttling in practical security. RFC 4226 accepts it because the code is short by design and the verifier limits attempts.

A common misconception is that a longer digest produces a longer code. The digit count is separate. SHA-512 produces a 64-byte tag, but truncation still takes four bytes and reduces modulo the digit count. The choice of digest changes which bytes feed the selection, not the output length.

### Offset Selection Details

The offset comes from the low four bits of the final tag byte. The final byte of a SHA-1 tag is byte index 19; for SHA-256 it is index 31; for SHA-512 it is index 63. The value ranges from zero to fifteen. The four bytes selected therefore end no later than byte 18, 30, or 62 respectively, staying within the tag.

Masking the high bit of the first selected byte avoids a negative interpretation on systems using signed integers. Without the mask, two implementations could produce different codes for the same tag. RFC 4226 includes vectors that catch this error.

### Window Probability Model

Let N be the code space size, which is one million for six digits. Let W be the number of candidate moving-factor values. Assume the submitted code is random. The probability that it matches at least one candidate is approximately W divided by N.

With a TOTP window of one, W is three. With a HOTP look-ahead of ten, W is eleven. With an out-of-band code checked across one challenge, W is one. These numbers explain why TOTP and HOTP verifiers must throttle while a single challenge code can tolerate a slightly higher limit.

If an attacker makes F attempts before lockout, the cumulative probability is roughly F times W divided by N. With F five and W three, that is fifteen in a million. With F one hundred and W eleven, that is more than one in a thousand, which is why NIST's upper bound of 100 is an upper bound rather than a target.

### Constant-Time Comparison

A naive comparison loop can exit early when a character differs. Response time then reveals the length of the matching prefix. An attacker can use many attempts to learn the code one digit at a time. The effect is small over a network but measurable in a controlled environment.

Use `hmac.compare_digest` or the helper provided by `pyotp`. These functions compare all bytes and avoid secret-dependent branches. The cost is negligible for a short string.

### Parameters Across Methods

| Method | Tag source | Offset byte | Candidates | Typical digits |
|---|---|---|---|---|
| HOTP SHA-1 | 20-byte HMAC tag | Byte 19 | Counter window | 6 |
| TOTP SHA-1 | 20-byte HMAC tag | Byte 19 | Three time steps | 6 |
| TOTP SHA-256 | 32-byte HMAC tag | Byte 31 | Three time steps | 6 or 8 |
| TOTP SHA-512 | 64-byte HMAC tag | Byte 63 | Three time steps | 6 or 8 |

The procedure is identical. Only the tag length and the number of candidates change. That consistency is why one maintained library can support all variants.

### Failure Analysis with Synthetic Identities

Scenario one: `ada.lovelace@example.test` uses an eight-digit code with a window of three. The verifier has no throttle. The code space is one hundred million, but nine candidates and unlimited attempts make an attack possible. The fix is throttling, not more digits.

Scenario two: `grace.hopper@example.test` fails verification after a library upgrade. The new library defaults to SHA-256 while the credential record says SHA-1. The verifier must pass the stored digest explicitly. A global default is not enough.

Scenario three: An attacker sends two codes that differ only in the final digit and measures response time. The application uses a constant-time helper, so the timings are indistinguishable.

### Standards and Validation

RFC 4226 section 5.4 defines dynamic truncation and Appendix D gives vectors. RFC 6238 section 4 defines TOTP and Appendix B gives vectors. Use the vectors to validate the entire pipeline, including decoding, counter construction, HMAC, truncation, and digit count.

A validation harness should test every supported digest. It should also test that a changed period produces a different code and that a code from an unsupported digest fails. Keep the harness in the lab and run it on dependency upgrades.

### Operational Guidance

Document the window and digit count in the policy. Treat changes as security-relevant. Alert on a high rate of codes that match a neighbouring step, which may indicate clock problems or an attack.

Do not log the submitted code. If a replay alert needs correlation, log a salted hash with a short retention period. [[18-OTP-Replay-Prevention]] explains why markers are preferable to codes.

## Additional Mathematical and Operational Notes

Dynamic truncation is specified so that different implementations produce identical codes. The offset is taken from the low four bits of the final tag byte, four bytes are selected, the high bit of the first byte is masked, and the value is reduced modulo the digit count. A deviation in any step produces a code that another implementation will not accept. RFC 4226 vectors exist to catch these deviations.

The modulo operation introduces a small bias because the 31-bit range is not an exact multiple of one million. Codes at the low end are slightly more likely. The bias is acceptable because the code space is used with throttling, not as a long-term secret. Adding digits reduces guessing probability but increases user error, so six digits remain the practical default.

Window size should be derived from the code space and the throttle limit. With six digits and three candidates, five attempts give about fifteen chances in a million. With eleven candidates and one hundred attempts, the chance exceeds one in a thousand. This is why NIST's 100-attempt limit is an upper bound rather than a target. Choose a tighter operational limit.

Constant-time comparison is a small but important detail. A naive equality check may exit early and leak the length of the matching prefix through timing. Use the helper provided by the maintained library. The cost is negligible for a short string.

Parameter mismatches are the most common cause of verification failure. A client using SHA-256 while the server expects SHA-1, a digit count of eight versus six, or a period of sixty versus thirty will produce persistent failures. Store parameters per credential and validate with RFC vectors after any dependency upgrade.

Logging should record reason codes without values. A spike in expired-window events suggests clock problems. A spike in replay events suggests an attack. A spike in wrong-code events suggests user error or a relay. These categories guide response without exposing secrets. [[18-OTP-Replay-Prevention]] explains the replay marker design.

## Closing Perspective

Truncation and windows turn a long cryptographic tag into a usable six-digit value with bounded validity. The procedure is standardised so implementations agree, and the small modulo bias is acceptable when throttling is present. Treat the window as a security parameter with a documented rationale. Use constant-time comparison and record consumed markers so a correct value cannot be used twice. Validate with RFC vectors whenever a library changes.

## Final Note on Parameter Choice

Choose the window from measured device behaviour rather than guesswork. Collect the distribution of accepted offsets for a pilot group, then set the window just wide enough to cover the vast majority of legitimate attempts. A window that covers every conceivable clock error is a window that helps an attacker. Document the choice and revisit it when device populations change.

## Last Review Point

Remember that truncation selects four bytes from a tag that may be twenty, thirty-two, or sixty-four bytes long. The digest does not change the code length. The window does change the guessing exposure. Record both in the credential so verification remains stable across upgrades.

## Summary

Dynamic truncation uses the low four bits of the final HMAC byte as an offset, selects four bytes, masks the high bit, and reduces the integer to the chosen digit count. The verification window checks adjacent time steps or look-ahead counters. Keep the window narrow, use constant-time comparison, consume each code once, and throttle failures. Continue with [[18-OTP-Replay-Prevention]] and [[19-Secret-Provisioning-and-Storage]].

## References

- [RFC 4226: HOTP: An HMAC-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc4226) — IETF. Accessed 2026-11-27.
- [RFC 6238: TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-27.
- [RFC 2104: HMAC: Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — IETF. Accessed 2026-11-27.
- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [pyotp documentation](https://pyauth.github.io/pyotp/) — PyOTP contributors. Accessed 2026-11-27.
- [NIST SP 800-131A Revision 2, Transitioning the Use of Cryptographic Algorithms and Key Lengths](https://csrc.nist.gov/pubs/sp/800/131/a/r2/final) — NIST. Accessed 2026-11-27.
