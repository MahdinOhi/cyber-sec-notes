---
title: Recovery Codes Implementation
module: Identity and Access Management
category: Implementation
difficulty: Advanced
tags:
  - mfa
  - recovery-codes
  - argon2id
  - account-recovery
  - django
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Recovery Codes Implementation

> [!info]+ Key idea
>
> Generate recovery codes with at least 64 random bits, show them once, store only Argon2id hashes, throttle verification, invalidate on use, issue a replacement, and notify the subscriber.

## Introduction

Recovery codes are the fallback when every primary authenticator is lost. They are also the most powerful secret in the account, because presenting one can bypass all factors. The implementation must reflect that power.

NIST SP 800-63B sets the rules for saved recovery codes. They shall include at least 64 bits from an approved random bit generator. They may be numeric, printable ASCII, or a machine-readable optical label. Verification is subject to throttling. Codes shall be stored in hashed form using an approved one-way function. After use, the code shall be invalidated and a new one issued. Reissuing shall cause a notification, and every recovery event shall cause a notification.

This note implements those rules with Python, Django, Flask, and `argon2-cffi`. [[23-Recovery-Code-Theft]] explains the attack paths and [[24-Weak-Enrollment-and-Recovery]] covers the surrounding workflow.

## Design Overview

A recovery code system has four operations.

Enrollment generates a set of codes, displays plaintext once, and stores only hashes.

Verification hashes a submitted code, compares in constant time, and checks that the code is unused.

Consumption marks the code used and creates a replacement in the same transaction.

Notification informs the subscriber through a verified channel.

```mermaid
flowchart TD
  E["Enrollment generates ten codes"] --> H["Store Argon2id hashes with salt"]
  E --> S["Show plaintext once"]
  U["User submits code during recovery"] --> T["Throttle check"]
  T --> V["Hash and constant time compare"]
  V --> M["Unused code found"]
  M --> C["Mark used and generate replacement atomically"]
  C --> N["Send recovery notification"]
  N --> B["Bind new authenticator at required AAL"]
  V --> X["No match: increment failure counter"]
```

The diagram shows that recovery is not complete until a new factor is bound. The code only restores the ability to reach that step.

## Code Generation and Format

Use `secrets.token_urlsafe(18)` or an equivalent call from a maintained library. This provides more than 64 bits of entropy. Do not derive codes from a password, sequence, or timestamp.

Format codes in groups, for example four characters separated by a hyphen. Grouping improves manual entry and reduces errors. Avoid ambiguous characters where the chosen alphabet allows.

Store a display label such as "recovery code 3 of 10" so users can track which codes they used. Do not store the code itself.

A set of ten codes is common. The exact number is a policy choice; NIST does not mandate ten. Track the remaining count and warn when it is low.

## Hashing with Argon2id

Argon2id is a memory-hard password hashing function standardised in RFC 9106. It resists GPU and ASIC attacks better than fast hashes. `argon2-cffi` provides a maintained implementation.

Each code gets a unique salt and a work factor. Store the algorithm identifier and parameters with the hash so verification remains possible after a parameter change. The library encodes parameters in the hash string.

A 64-bit random code is not a password, but NIST requires an approved one-way function and, for short look-up secrets, a salted hash with a suitable scheme. Argon2id satisfies both.

## Storage Model

A minimal model contains the following fields.

- A reference to the user or account.
- The Argon2id hash string.
- A used flag and usage timestamp.
- A display label.
- A creation timestamp.

Never store plaintext. A backup of the table must be protected like any other secret store, although hashes are much less valuable than plaintext.

## Django Implementation

The following illustrative example is `NOT_TESTED`.

```python
from django.db import models, transaction
from django.utils import timezone
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError
import secrets

hasher = PasswordHasher()

class RecoveryCode(models.Model):
    user = models.ForeignKey("auth.User", on_delete=models.CASCADE)
    code_hash = models.CharField(max_length=255)
    label = models.CharField(max_length=32)
    used_at = models.DateTimeField(null=True, blank=True)
    created_at = models.DateTimeField(default=timezone.now)

def issue_codes(user, count: int = 10) -> list[str]:
    plaintext = []
    with transaction.atomic():
        RecoveryCode.objects.filter(user=user, used_at__isnull=True).delete()
        for index in range(count):
            code = secrets.token_urlsafe(18)
            RecoveryCode.objects.create(
                user=user, code_hash=hasher.hash(code),
                label=f"code-{index + 1:02d}"
            )
            plaintext.append(code)
    return plaintext
```

Purpose: replace any existing unused codes with a fresh set and return plaintext for one-time display.

Prerequisites: Django 5.x, Python 3.11 or newer, `argon2-cffi`. Installation: `python3 -m pip install Django argon2-cffi`.

Explanation: `transaction.atomic` makes replacement all-or-nothing. `hasher.hash` stores a salted Argon2id verifier. Expected output is a list of ten strings.

Verification and consumption:

```python
def consume_code(user, submitted: str) -> bool:
    for record in RecoveryCode.objects.filter(user=user, used_at__isnull=True):
        try:
            matched = hasher.verify(record.code_hash, submitted)
        except VerifyMismatchError:
            continue
        if not matched:
            continue
        with transaction.atomic():
            current = RecoveryCode.objects.select_for_update().get(pk=record.pk)
            if current.used_at is not None:
                return False
            current.used_at = timezone.now()
            current.save(update_fields=["used_at"])
            new_code = secrets.token_urlsafe(18)
            RecoveryCode.objects.create(
                user=user, code_hash=hasher.hash(new_code),
                label=record.label
            )
        return True
    return False
```

Explanation: `select_for_update` prevents two concurrent requests from consuming the same code. The replacement code is created in the same transaction. Expected output is a Boolean.

Error handling: an exception from Argon2 verification counts as a failed attempt. Security considerations: throttle before this function runs, notify after success, and never log the submitted code. Limitations: the example omits notification, throttling, and session invalidation. Testing should assert that a code works once, that reuse fails, that a replacement exists, and that no plaintext is stored.

## Flask Implementation Sketch

Flask follows the same pattern using SQLAlchemy or a simple data store. The hashing logic is identical.

```python
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError
import secrets

hasher = PasswordHasher()

def generate_set(count: int = 10) -> list[tuple[str, str]]:
    return [(secrets.token_urlsafe(18), "") for _ in range(count)]

def verify_and_mark(records, submitted: str) -> bool:
    for record in records:
        try:
            if hasher.verify(record.code_hash, submitted):
                record.used_at = now()
                return True
        except VerifyMismatchError:
            continue
    return False
```

Explanation: the plaintext list is returned to the caller for one-time display, while records hold only hashes. Expected output is a list of pairs and a Boolean. Prerequisites and installation match the Django example. Security considerations: persist `used_at` atomically with replacement. Limitations: this sketch omits database transactions and notification.

## Recovery Workflow at AAL2

NIST requires an AAL2 account to recover using two codes from different methods, or one code plus a bound single-factor authenticator, or repeated identity proofing.

A practical implementation sets a policy object describing the allowed combination. The recovery endpoint checks both before creating a session. After success, the application invalidates existing sessions, requires binding a new authenticator, and notifies the subscriber.

For an account without identity proofing, recovery shall use a saved code, issued code, or recovery contact. Design the policy per account type rather than globally.

## Notification

Send a notification after any recovery event and after reissuing codes. Include the time and a way to report the event. Use a channel distinct from the one used in recovery where practical.

Notification is not optional. It is the main detection mechanism for a subscriber whose account was taken over through recovery.

## Detection and Monitoring

Alert on repeated failed recovery attempts, recovery from a new location, recovery followed by new factor binding, and low remaining code counts. Track agent-assisted recoveries separately.

Log the code identifier or label, not the code. A recovery event should be reconstructable without exposing the secret.

## Common Mistakes

Storing plaintext codes is the most serious mistake.

Using a fast hash makes a database leak useful to an attacker.

Failing to invalidate a used code enables replay.

Omitting notification leaves the user unaware.

Allowing recovery to create a full session without binding a new factor leaves the account weak.

Resetting the throttle on each attempt enables brute force.

## Recovery Workflow Deep Dive

A recovery code is not a login method. It is a controlled way to rebuild the authenticator set. Treating it as a login shortcut is the most common design error. The code grants temporary authority to bind a new factor, not to operate the account indefinitely.

NIST defines account recovery as recovering from loss of control of the authenticators needed to authenticate at a desired AAL. Once recovery completes, the subscriber binds one or more new authenticators. An account recovery event always causes a notification. This sequence is important: recovery ends with new authenticators, not with a permanent bypass.

### Policy by Account Type

Different accounts need different recovery rules. An account without identity proofing cannot use repeated proofing. It must use a saved code, an issued code, or a recovery contact.

An AAL2 account must use one of three combinations. Two codes from different methods from the saved, issued, and contact set. One such code plus authentication with a bound single-factor authenticator. Or repeated identity proofing when the account was proofed.

An AAL3 account proofed at IAL1 or IAL2 follows the AAL2 rules. An AAL3 account proofed at IAL3 requires a biometric comparison against the sample from attended proofing. [[04-Authentication-Assurance-Levels]] gives the table.

Implement this as a policy object, not scattered conditionals. Each account record should state its maximum AAL and proofing level. The recovery endpoint selects the requirement from that record.

### Issued Codes and Contacts

Saved codes are not the only method. An issued code is sent to a recovery address when needed. NIST limits validity to 10 minutes by text or voice, 24 hours by email, 21 days by domestic post, and 30 days by international post. The variety reflects delivery speed.

A recovery contact receives an issued code on the subscriber's behalf. Validity may be extended by 24 hours to give the contact time to relay it. NIST requires methods to view and manage contacts and recommends an annual reminder to review them.

When a new recovery address is established, verify it with a confirmation code that has the same characteristics as a recovery code. CSPs must allow at least two recovery addresses. This prevents an attacker from adding an address that later becomes a recovery path.

### Code Format and Usability

Use `secrets.token_urlsafe(18)` for generation. Group characters in blocks to reduce entry errors. Avoid ambiguous glyphs where the alphabet allows. Show a code only once and tell the user to store it offline.

A printed sheet is a reasonable practice. A cloud note is not, because it is reachable from any synced device and often protected only by a password. Explain the difference in user guidance.

Track the remaining count and warn when it is low. A user with no codes and no other factor has no recovery path at all. Offer a way to regenerate codes from an authenticated session at adequate assurance.

### Transaction Design

The recovery transaction has several steps. Verify the required methods. Hash and compare each code. Mark used codes. Generate replacements. Invalidate existing sessions. Require binding of a new authenticator. Send notification. Write audit records.

Put the code consumption and replacement in one transaction. Put session invalidation immediately after. If a failure occurs midway, fail closed and require the user to restart.

Bind the new authenticator in a fresh session at the required AAL. Do not let the recovery session become the ordinary working session. This is the step that restores the account's security posture.

### Worked Scenarios with Synthetic Identities

Scenario one: `grace.hopper@example.test` loses her phone. She uses a saved code plus her still-valid password. The service satisfies the AAL2 rule, invalidates sessions, and requires a new TOTP device. Notification is sent.

Scenario two: `alan.turing@example.test` tries to recover with a single saved code. The service denies the request because the account requires two methods. The attacker cannot supply the second method.

Scenario three: A database leak exposes recovery hashes. Argon2id makes offline recovery expensive. The organisation still forces reissuance across affected accounts because exposure is not harmless.

### Detection and Notification

Alert on repeated failures, recovery from a new location, recovery followed by binding, and a low remaining count. Track agent-assisted recovery by agent. Notify the subscriber after every recovery and every reissuance.

Log the method labels used, not the codes. A label such as `code-03` supports audit without exposing the secret.

### Validation Checklist

A lab plan should assert the following. Codes have at least 64 random bits. Only hashes are stored. A correct code verifies once. Reuse fails. Replacement is created atomically. Throttling persists across sessions. A single code is insufficient at AAL2. Sessions are invalidated after success. Notification is sent. No plaintext appears in logs.

## Complete Recovery Transaction Design

Recovery is a multi-step transaction that crosses several trust boundaries. The user starts without an authenticated session. The verifier must decide which methods are required, check each one, and then allow the user to rebuild the authenticator set. A failure at any step must leave the account in a safe state.

Begin by reading the account's maximum AAL and proofing level from a trusted record. A client must not supply these values. Select the recovery requirement from policy. For an AAL2 account, the choices are two codes from different methods, one code plus a bound single-factor authenticator, or repeated proofing.

Each code verification follows the same rules as any other secret. Hash the submitted value with the stored parameters, compare in constant time, check the used flag, and throttle failures. Mark the code used only when the whole recovery succeeds, or immediately on use if policy requires one-time consumption even on a partial flow. The safer choice is to consume on successful verification of that code, because a code presented once should not remain valid.

When all required methods succeed, invalidate existing sessions before doing anything else. An attacker may hold a session from before the recovery. Then require the user to bind at least one new authenticator in a fresh session at the required AAL. Do not return the user to ordinary operation with no factors.

Send notification after success and after code reissuance. Record the event with method labels, time, source, and outcome. Do not log the codes themselves.

## Argon2id Parameters and Migration

RFC 9106 specifies Argon2id as the recommended variant for password hashing when both side-channel and GPU resistance are desired. `argon2-cffi` exposes the time cost, memory cost, and parallelism parameters. Choose values based on the verifier's capacity and measure verification latency. Recovery is rare, so a higher cost is acceptable.

Store the full encoded hash string, which includes the algorithm, version, parameters, salt, and digest. Verification reads all of it from the string. This allows parameters to change over time without a schema migration. When a code is used and replaced, hash the replacement with current parameters.

During a parameter change, old hashes remain valid until the codes they protect are used or expire. There is no need for a mass rehash, because recovery codes are consumed and replaced naturally. Track the parameter version in metrics if the organisation wants to know when migration is complete.

A 64-bit random code has substantial entropy, but a hash alone does not prevent online guessing. Throttling is mandatory. NIST applies the general limit of no more than 100 consecutive failed attempts as an upper bound; use a tighter limit for recovery.

## Issued Codes and Expiry

Issued recovery codes are sent to an address chosen by the subscriber. NIST limits their validity by delivery method. Ten minutes for text or voice, twenty-four hours for email, twenty-one days for domestic post, and thirty days for international post. These limits reflect the speed and exposure of each channel.

A confirmation code sent to a newly established recovery address has the same characteristics as a recovery code. The address is established only after the correct confirmation code is returned. CSPs must allow at least two recovery addresses. This prevents a single compromised address from being the only path back into an account.

Recovery contacts extend the model. Validity may be extended by twenty-four hours so a contact can relay the code. Provide methods to view and manage contacts and send an annual review reminder.

## Worked Transaction with Synthetic Identities

`grace.hopper@example.test` has an AAL2 account with a saved code and an active password. She loses her phone. She starts recovery and supplies a saved code. The verifier checks the hash, sees the code is unused, marks it used, and generates a replacement in the same transaction. The account still needs a second method, so the verifier accepts her password as the bound single-factor authenticator. Sessions are invalidated. She binds a new TOTP device in a fresh session. Notification is sent to her verified email. The audit log records two method labels, a new credential identifier, and the time.

If an attacker repeats the same code, the used flag causes rejection. If the attacker tries ten random codes, throttling stops them. If the attacker controls her email, the notification still reveals the event, and support can act on her report.

## Validation Checklist

A lab plan should assert the following. Codes have at least 64 random bits. Only Argon2id hashes are stored. A correct code verifies once. Reuse fails. Replacement is created atomically. Five failures lock the account. A new session does not reset the counter. A single code is insufficient at AAL2. A code plus a bound factor succeeds. Sessions are invalidated after success. A new factor must be bound before normal operation. Notification and audit records are created. No plaintext appears in logs.

## Final Review Notes

Recovery codes are the strongest secret in an account. Treat them accordingly. Generate at least 64 random bits, display once, store only Argon2id hashes, throttle verification, consume on use, replace atomically, and notify the subscriber. A single missing control makes the path attractive to attackers.

Remember that recovery is not login. It ends when a new authenticator is bound in a fresh session at the required AAL. Invalidate existing sessions first. At AAL2 require two methods or one method plus a bound factor. A code alone is never enough.

Store parameters with each hash. Argon2id encodes them in the hash string, which lets settings change over time without a mass migration. Old codes are consumed naturally and replaced with hashes using current settings.

Issued codes and recovery contacts are alternatives with their own validity limits. A confirmation code establishes a new address. CSPs must allow at least two addresses. These rules reduce the chance that a single compromised channel becomes the only recovery path.

Log method labels and outcomes without codes. Alert on repeated failures, recovery followed by binding, and low remaining counts. Send notification after every recovery and every reissuance.

## Review and Validation Summary

Recovery codes are the strongest secret in the account. Generate at least 64 random bits, display once, store Argon2id hashes, throttle, consume, replace atomically, and notify. Recovery ends with a new authenticator bound in a fresh session, not with an ordinary login.

A release gate should confirm entropy, hashed storage, single use, replacement, throttling, session invalidation, the AAL2 second method, notification, and the absence of plaintext in logs. Issued codes and recovery contacts have their own validity limits and address verification rules.

## Additional Implementation Notes

A user may print codes and then regenerate them from an authenticated session. The regeneration invalidates the old set. Tell the user that old printed sheets are no longer valid. A stale sheet is a security risk if someone finds it later.

A recovery attempt that fails the second method should still consume the code. Otherwise an attacker can retry the first method many times while guessing the second. Consume on successful verification of each method and issue replacements according to policy.

Agent-assisted recovery should use the same code path as self-service. A separate implementation that skips throttling or notification is a common bypass. Route both through one service with different authentication in front.

## Last Review Point

Recovery ends when a new authenticator is bound. The code is only the key to that workflow. Hash it, consume it, replace it, notify, and require the policy's second method at AAL2. Invalidate old sessions before creating a new one. Keep issued codes short lived and verify new addresses with confirmation codes.

## Closing Summary Extension

A final user-experience point: tell users how many codes remain and how to get more. A user who reaches zero codes without warning cannot recover. A self-service regeneration flow in an authenticated high-assurance session solves this. Invalidate the old set when new codes are issued and notify the subscriber, as NIST requires for reissuance.

## Summary

Recovery codes bypass all primary factors and need strong handling. Generate at least 64 random bits, display once, store Argon2id hashes, throttle verification, consume codes atomically with replacement, and notify the subscriber. At AAL2 combine recovery with a second method or a bound factor. Continue with [[23-Recovery-Code-Theft]], [[24-Weak-Enrollment-and-Recovery]], and [[Recovery-Codes-Lab]].

## References

- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [RFC 9106: Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications](https://www.rfc-editor.org/rfc/rfc9106) — IETF. Accessed 2026-11-27.
- [argon2-cffi documentation](https://argon2-cffi.readthedocs.io/) — argon2-cffi contributors. Accessed 2026-11-27.
- [Django documentation: Transactions](https://docs.djangoproject.com/en/stable/topics/db/transactions/) — Django Software Foundation. Accessed 2026-11-27.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [NIST SP 800-132, Recommendation for Password-Based Key Derivation](https://csrc.nist.gov/pubs/sp/800/132/final) — NIST. Accessed 2026-11-27.
