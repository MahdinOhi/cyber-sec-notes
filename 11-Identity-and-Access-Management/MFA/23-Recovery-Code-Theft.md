---
title: Recovery Code Theft
module: Identity and Access Management
category: Security
difficulty: Intermediate
tags:
  - mfa
  - recovery-codes
  - account-recovery
  - hashing
  - throttling
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Recovery Code Theft

> [!info]+ Key idea
>
> Recovery codes bypass every primary factor, so they are a high-value target. NIST requires at least 64 random bits, hashed storage, throttling, single use with replacement, and notification after recovery.

## Introduction

Recovery codes are printed or saved secrets that let a subscriber regain access when all authenticators are lost. NIST calls them saved recovery codes and treats them as a look-up secret authenticator. They are deliberately powerful: presenting one can restore an account.

That power makes them an attractive target. An attacker who steals a recovery code does not need the password, the phone, or the security key. A single code can undo every other control.

NIST SP 800-63B sets specific requirements. A saved recovery code shall include at least 64 bits from an approved random bit generator. It may be numeric or a printable ASCII representation such as Base64, or a machine-readable optical label. The verifier shall store codes in hashed form using an approved one-way function, shall throttle verification, shall invalidate a code after use, and shall issue a new one. Reissuing a code shall cause an account recovery notification. Every recovery event shall cause a notification.

This note explains the attack paths, the storage and verification requirements, detection, and incident response. [[28-Recovery-Codes]] gives the implementation pattern, and [[24-Weak-Enrollment-and-Recovery]] covers the wider workflow.

## Attack Paths

Recovery codes can be stolen in several ways.

Phishing can ask a user to enter a recovery code on a fake page, often with a pretext such as "verify your backup method". A password manager that stores codes alongside credentials increases the impact of a vault compromise.

Physical theft occurs when a user prints codes and leaves the paper in an accessible place. Shoulder surfing and screenshots capture codes displayed on screen.

Database theft exposes codes if they are stored in plaintext or weakly hashed. A short code hashed with a fast hash can be cracked offline.

Support desk abuse occurs when an agent accepts a recovery code from an unverified caller or reveals codes from a ticket. Insiders with database access may read plaintext codes.

Malware on a user's device can read a file where codes were saved. Cloud sync of a plaintext note file spreads them to other devices.

```mermaid
flowchart TD
  A["Attacker obtains recovery code"] --> B["Presents code instead of factors"]
  B --> C["Verifier hashes and checks record"]
  C --> D["Code valid and unused"]
  D --> E["Account recovered"]
  E --> F["Attacker binds new authenticator"]
  G["Throttling and notification"] --> B
  H["Hash at rest and single use"] --> C
```

The diagram shows why recovery is a separate security boundary. A valid code replaces all primary factors in one step.

## Storage Requirements

NIST requires saved recovery codes to be stored in hashed form using an approved one-way function. For codes with fewer than 112 bits of security strength, the guidance for look-up secrets requires a salted hash using a suitable password hashing scheme, with a salt of at least 32 bits.

A 64-bit random code is short enough that an attacker with a hash can guess it, though 64 bits is still large. Use Argon2id, bcrypt, or scrypt with a work factor, plus a unique salt per code. Store the algorithm identifier and work factor with the record so hashes can be migrated.

Never store plaintext codes. Never encrypt them reversibly unless a documented operational requirement exists, and treat the encryption key as highly sensitive. Hashing is sufficient because verification only needs comparison.

Do not store codes in application logs, analytics events, support tickets, or error messages. The display step is the only time plaintext should exist in the application.

## Generation Requirements

Generate codes with an approved random bit generator. Use `secrets.token_urlsafe(18)` or an equivalent library call that provides at least 64 bits of entropy. Do not derive codes from a username, a password, a timestamp, or a sequence.

Format codes for reliable manual entry. Avoid ambiguous characters such as `0` and `O` or `1`, `l`, and `I` where practical. Group characters in blocks and include a checksum if the format is long. NIST permits numeric, printable ASCII, or optical label formats.

Generate a set of codes at enrollment, commonly ten. Show them once. After each use, invalidate that code and issue a replacement so the set size stays constant.

## Verification and Single Use

Verification follows a strict sequence.

1. Rate limit attempts by account and by source.
2. Hash the submitted code with the stored salt and parameters.
3. Compare in constant time with the stored hash.
4. Confirm the code has not been used.
5. On success, mark it used and generate a replacement in the same transaction.
6. Send a recovery notification.
7. Invalidate existing sessions and require reauthentication.

The transaction in step five matters. A crash between marking used and issuing a replacement leaves the user with fewer codes. A crash between acceptance and marking used allows replay.

## Throttling

NIST applies the general throttling requirement to recovery code verification. Consecutive failed attempts on a specific authenticator for one account should be limited, with 100 as an upper bound and lower limits permitted. Use a tighter limit for recovery codes because they bypass other factors.

Apply backoff after failures. Require a bot detection challenge before allowing further attempts. Never reset the failed counter when the user requests a new code or a new login session.

Alert on distributed attempts across many accounts from one source. An attacker may try one code per account to avoid per-account limits.

## Detection and Notification

Every recovery event shall cause a notification. Send it through a channel distinct from the one used in the recovery where practical. Include the time, source address, and a way to report an unauthorised event.

Alert on recovery followed by a new factor binding, a recovery address change, or a sensitive action within a short window. These sequences are typical of account takeover.

Track the remaining code count per account and notify the user when it is low. A user who has used several codes may be under attack or may be struggling with a device.

Monitor support desk activity. An agent who performs many recoveries in a short period deserves review.

## Implementation Pattern

The following illustrative Django example is `NOT_TESTED`. It uses `argon2-cffi` for hashing and `secrets` for generation.

```python
import os
import secrets
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError

hasher = PasswordHasher()

def new_code() -> str:
    return secrets.token_urlsafe(18)

def store_code(code: str) -> str:
    return hasher.hash(code)

def check_code(stored_hash: str, submitted: str) -> bool:
    try:
        return hasher.verify(stored_hash, submitted)
    except VerifyMismatchError:
        return False
```

Purpose: generate, hash, and verify recovery codes without storing plaintext.

Prerequisites: Python 3.11 or newer and `argon2-cffi`. Installation: `python3 -m pip install argon2-cffi`.

Explanation: `token_urlsafe(18)` supplies 144 bits before encoding, which exceeds the 64-bit minimum. Argon2id adds a salt and work factor. Expected output is a string code, a hash string beginning `$argon2id$`, and a Boolean.

Error handling: treat a verification exception as failure and increment the throttle. Security considerations: generate codes in a secure context, display once, and write the used flag in the same transaction that creates the replacement. Limitations: the snippet omits throttling, notification, and the used flag. Testing should assert that a stored record contains no plaintext, that a correct code verifies once, that a wrong code fails, and that reuse is rejected.

## Comparison with Recovery Methods

| Method | Strength | Weakness | NIST status |
|---|---|---|---|
| Saved recovery code | Offline, no delivery channel | Can be stolen physically or digitally | Accepted |
| Issued code by email | Convenient | Mailbox compromise | Accepted with validity limits |
| Issued code by SMS | Broad reach | Restricted channel | Accepted with restrictions |
| Recovery contact | Human verification | Social engineering | Accepted |
| Repeated proofing | Strong identity check | Costly and slow | Recommended where proofed |

NIST validity limits for issued codes are 21 days for postal mail within the contiguous United States, 30 days outside it, 10 minutes for text or voice, and 24 hours for email. The style of these rules matters: recovery secrets should expire.

## Incident Response

If recovery code theft is suspected, invalidate all remaining codes for the account, revoke sessions, and require re-enrollment with strong proof. Review binding and recovery events in the incident window. Notify the subscriber through a verified channel.

If the theft came from a database breach, treat all recovery hashes as exposed and force reissuance across affected accounts. Argon2id slows cracking but does not make exposure harmless.

If a support agent was involved, review the ticket history and retrain or restrict the agent. If a user saved codes in a cloud note, advise them to delete the note and enable stronger authentication.

## Common Mistakes

Storing codes in plaintext is the most serious mistake.

Using a fast hash such as unsalted SHA-256 makes offline cracking easy.

Generating codes from a predictable sequence lets an attacker derive them.

Failing to invalidate a used code enables replay.

Omitting notification leaves the subscriber unaware of takeover.

Allowing recovery codes to be displayed again after enrollment creates a second theft window.

## Deep Dive into Recovery as an Attack Surface

Recovery is the exception path that must exist for every authentication system. It is also the path an attacker will choose when the primary factors are strong. Security investment that hardens login without hardening recovery produces little benefit.

The reason is simple. A recovery code replaces all factors. It does not matter whether the account uses TOTP, a hardware key, or a smart card if a single saved code can restore access. The strength of the recovery path becomes the effective strength of the account.

NIST treats saved recovery codes as look-up secrets. That classification brings specific requirements: approved random generation, delivery over an authenticated protected channel, hashed storage, throttling, single use, and replacement. [[28-Recovery-Codes]] implements them.

### Threat Model with STRIDE

Spoofing threats include phishing for a code and social engineering of support staff. Mitigations include user guidance, verified identity checks, and notification.

Tampering threats include modification of the used flag in the database. Protect the table with access controls and audit changes.

Repudiation threats arise when recovery is not logged. Record the method, time, source, and outcome without the code.

Information disclosure threats include plaintext codes in logs, screenshots, and support tickets. Hash at rest and restrict display.

Denial of service threats include an attacker consuming codes to force the user into a harder recovery path. Alert on repeated failures and offer an alternative.

Elevation of privilege threats include a recovery code that restores a full session without binding a new factor. Require re-binding after recovery.

### Storage Comparison

| Storage method | Database leak impact | Offline guessing | Meets NIST |
|---|---|---|---|
| Plaintext | Full compromise | Not needed | No |
| Fast unsalted hash | Codes recoverable | Easy | No |
| Salted fast hash | Codes recoverable with effort | Moderate | Not preferred |
| Argon2id with salt | Expensive to recover | Hard | Yes |
| Encrypted reversibly | Depends on key | Not applicable | Only with strong key custody |

Argon2id is the correct choice for a saved code of at least 64 random bits. RFC 9106 defines it. [[28-Recovery-Codes]] shows the hashing code.

### Worked Scenarios with Synthetic Identities

Scenario one: `ada.lovelace@example.test` stores recovery codes in a cloud note. Malware on her laptop reads the note. The attacker uses one code and binds a new factor. Notification to her email prompts a report. The response revokes the new factor and resets the password.

Scenario two: `grace.hopper@example.test` uses a service that stores codes as unsalted SHA-256 hashes. A database leak exposes the hashes. The attacker cracks them offline in hours. The fix is Argon2id with a salt.

Scenario three: `alan.turing@example.test` has a code stolen from a support ticket. The service invalidates codes after use and requires a second method at AAL2. The attacker cannot supply the second method and fails.

### Detection Rules

Alert on recovery from a new location, recovery followed by new factor binding, multiple failed recovery attempts, and low remaining code counts. Track support-assisted recovery by agent. A high volume by one agent deserves review.

Notify the subscriber after every recovery event and after code reissuance. NIST requires both. Send the notice through a channel distinct from the one used where practical.

### Incident Response Checklist

Invalidate all remaining codes, revoke sessions, require re-enrollment with strong proof, and review binding events. If the cause was a database breach, force reissuance across affected accounts. If a support agent was involved, review their ticket history.

### Standards Mapping

NIST SP 800-63B requires at least 64 bits from an approved random bit generator, hashed storage, throttling, invalidation after use, replacement, and notification. It requires issued codes to expire quickly: 10 minutes by text or voice, 24 hours by email, and 21 or 30 days by post. At AAL2 recovery requires two methods from different classes or one method plus a bound single-factor authenticator. [[04-Authentication-Assurance-Levels]] gives the full table.

## Additional Prevention and Response Practice

Storage is the first line of defence. Plaintext codes in a database turn a single read into account takeover across the user population. Argon2id with a salt makes offline recovery expensive. A fast hash is not sufficient even though the code is random. RFC 9106 defines Argon2id and [[28-Recovery-Codes]] shows the implementation.

Display is the second line of defence. A code shown once is less likely to be copied into durable systems. Tell users to store codes offline. Warn against cloud notes and screenshots. Provide a way to regenerate codes from an authenticated session at adequate assurance, because users will lose them.

Verification is the third line of defence. Throttle failures, consume used codes, and require an additional method at AAL2. NIST permits up to 100 consecutive failures as an upper bound; use a tighter limit for recovery. A single code should never be enough for an AAL2 account.

Notification is the detection mechanism. Send a message after every recovery and after code reissuance. Include the time and a way to report the event. A subscriber who did not initiate recovery now has a chance to respond. [[24-Weak-Enrollment-and-Recovery]] covers the workflow.

Response should invalidate all remaining codes, revoke sessions, and require re-enrollment with strong proof. If a support agent was involved, review their ticket history. If the cause was a database breach, force reissuance across affected accounts. Exposure of hashes is not harmless even when cracking is expensive.

Residual risk comes from user behaviour. A determined user can store codes anywhere. The design cannot prevent that, but it can make the consequences visible through notification and monitoring. Combine technical controls with clear guidance.

## Case Studies and Response Exercises

Exercise one uses `ada.lovelace@example.test` with codes stored in a cloud note. A simulated malware read steals one code. The attacker uses it and binds a new factor. Notification prompts a report. The team revokes the new factor, resets the password, and invalidates the remaining codes.

Exercise two uses `grace.hopper@example.test` with unsalted SHA-256 hashes in a copied database. The team demonstrates that a short code is recoverable offline with modest effort. They replace the hashes with Argon2id and force reissuance for the synthetic account.

Exercise three uses `alan.turing@example.test` at AAL2. The attacker has one code but no bound factor. The recovery endpoint denies the request. The team records that policy prevented a single secret from taking over the account.

Use only synthetic codes in these exercises. Never place real recovery material in a note, ticket, or test report.

### User Guidance Text

Tell users that recovery codes are equivalent to passwords, that they should be stored offline, and that the service will never ask for one by email or phone. Recommend printing them or using a physical password manager rather than a cloud note. Explain that a code is valid once and that using it produces a notification. Ask users to report any recovery they did not start.

### Detection Catalogue

Alert on repeated failures, recovery from a new location, recovery followed by new factor binding, and a low remaining code count. Track agent-assisted recovery by agent. Send notification after every recovery and every reissuance. Log method labels rather than codes.

### Residual Risk Statement

Argon2id and throttling raise the cost of attack but do not make exposure harmless. A user who stores codes insecurely remains vulnerable. The design reduces the window and makes abuse visible; it cannot control user behaviour completely.

## Additional Notes on Programme Governance

Document recovery as a distinct control domain. Many organisations have a password policy, an MFA policy, and no recovery policy. NIST gives enough detail to write one: generation, storage, verification, validity, notification, and permitted combinations by AAL.

Include recovery in the threat model with its own assets. The assets are the plaintext codes at display time, the hashes at rest, and the recovery workflow itself. An attacker who controls the workflow does not need the hashes.

Review the support process for code handling. No ticket should ever contain a plaintext code. If a user reads a code to an agent, the agent should treat the code as compromised and force reissuance. This is inconvenient but correct.

Measure recovery volume and outcomes. A high rate of recovery may indicate weak primary factors or a usability problem. A high failure rate may indicate an attack. Track the method combination used for each successful recovery.

## Last Review Point

Treat a recovery code as a full credential. Generate at least 64 random bits, hash with Argon2id, display once, throttle, consume on use, replace atomically, and notify. At AAL2 require a second method. Log method labels and outcomes without codes. A stolen code is an incident, not a minor user error.

## Additional Review Material

Consider the case where a user photographs the code sheet for convenience. The image syncs to a cloud photo library. The user has effectively stored a full credential in a system protected by a password. User guidance should call out this specific mistake because it is common and easy to understand.

Consider the case where a help desk agent asks a caller to read a code. The agent should refuse and force reissuance. A code spoken aloud is compromised regardless of the caller's identity. Include this rule in the support script and in training.

Consider the case where codes are printed on a shared printer. Another person may collect them. Issue codes only in an authenticated session and advise users to collect them immediately. A service that mails codes to a postal address must follow the validity limit for that channel.

Consider the case where an attacker uses one code on a low-value service to learn the user's habits before attacking a high-value service. Reusing code formats across services makes correlation easier. Generate independent codes per service with an approved random source.

## Closing Summary Extension

A final point about scope: recovery codes are one of four NIST recovery classes. Issued codes, recovery contacts, and repeated proofing have their own validity rules. A service that implements only saved codes still satisfies the requirement to support one or more methods, but it should document the choice and the risk analysis. [[28-Recovery-Codes]] gives the implementation pattern for the saved-code option.

## Final Validation Note

Before closing the review, confirm that the service can revoke all recovery codes for one account quickly. During an incident, waiting for a scheduled job is unacceptable. The operation should invalidate unused codes, log the event, and notify the subscriber. It should not require a code to perform. [[31-MFA-Status-Management]] explains why transitions need guarded methods and audit records.

## Closing Review Check

Confirm that the recovery policy states the validity of each method. Saved codes remain until used, but issued codes expire by channel and recovery contacts may add a day for relay. A policy that omits validity leaves old codes usable indefinitely. Record the rule in the policy document and test it in the lab.

## Summary

Recovery codes bypass every primary factor, so theft of one is equivalent to account takeover. Generate at least 64 random bits with an approved source, store salted Argon2id hashes, display once, throttle verification, invalidate after use, issue a replacement, and notify the subscriber. Alert on recovery followed by binding or sensitive actions. Continue with [[24-Weak-Enrollment-and-Recovery]], [[28-Recovery-Codes]], and [[04-Authentication-Assurance-Levels]].

## References

- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4, Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. 2025. Accessed 2026-11-27.
- [RFC 9106: Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications](https://www.rfc-editor.org/rfc/rfc9106) — IETF. Accessed 2026-11-27.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [argon2-cffi documentation](https://argon2-cffi.readthedocs.io/) — argon2-cffi contributors. Accessed 2026-11-27.
- [NIST SP 800-132, Recommendation for Password-Based Key Derivation](https://csrc.nist.gov/pubs/sp/800/132/final) — NIST. Accessed 2026-11-27.
