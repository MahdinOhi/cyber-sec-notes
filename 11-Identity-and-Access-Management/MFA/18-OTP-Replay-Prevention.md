---
title: OTP Replay Prevention
module: Identity and Access Management
category: OTP Internals
difficulty: Advanced
tags:
  - mfa
  - otp
  - replay
  - one-time
  - database-design
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# OTP Replay Prevention

> [!info]+ Key idea
>
> An OTP is only one-time if the verifier remembers that it was used. NIST requires verifiers to accept a code only once while it is valid. That rule needs a durable, atomic, shared record of consumed codes.

## Introduction

A correctly computed OTP proves that the submitter holds the shared secret at that moment. It does not prove that this is the first submission. An attacker who observes a valid code can submit it again. If the verifier accepts it twice, replay resistance is lost.

NIST SP 800-63B states this directly for both single-factor and multi-factor OTP verifiers: verifiers shall accept a given OTP only once while it is valid to provide replay resistance. It adds that verifiers may warn the claimant if an attacker has been able to authenticate in advance, and may warn a subscriber in an existing session of attempted duplicate use.

This note explains the data model, transaction boundaries, distributed-system concerns, expiry and cleanup, alerting, and testing. It applies to TOTP, HOTP, and short-lived out-of-band codes. [[16-Counter-Synchronization-and-Drift]] covers the related drift problem, and [[17-Dynamic-Truncation-and-Verification-Windows]] explains why multiple candidate steps increase the need for consumption records.

## Why Cryptography Alone Is Not Enough

HMAC makes the code unforgeable without the key. It does not make the code single-use. The same tag is valid for every submission within the code's lifetime. The verifier must add state.

The state can be small. It needs to identify the credential, the moving-factor value, and the time of acceptance. It does not need to store the code itself. A marker derived from the credential and step is enough to detect reuse.

For TOTP, the natural marker is the credential identifier plus the time step. For HOTP, it is the credential identifier plus the counter. For out-of-band codes, it is the challenge identifier. Two different credentials may legitimately produce the same six-digit value at the same step, so the credential identifier is always part of the key.

```mermaid
flowchart TD
  S["Submitted code received"] --> C["Compute candidate steps or counters"]
  C --> M["Build credential plus step marker"]
  M --> Q["Query consumed record store"]
  Q --> F["Marker absent: proceed"]
  Q --> U["Marker present: reject and alert"]
  F --> W["Write marker in same transaction as session creation"]
  W --> A["Authentication accepted"]
  U --> D["Deny and record replay event"]
```

The diagram shows the decision point. The check and the write must be atomic. A gap between them allows two simultaneous requests to both see an absent marker and both succeed.

## Data Model

A minimal replay record contains the following fields.

- A tenant or credential identifier that scopes the marker.
- The moving-factor value, such as a time step or counter.
- The acceptance timestamp.
- An optional expiry timestamp derived from the code lifetime.
- An optional flag for suspected replay attempts.

A unique constraint on the credential identifier plus moving-factor value enforces one acceptance. The database, not application code, should enforce that constraint. Application-level checks are useful for user messages but not sufficient for correctness.

Do not store the raw code. A code is short and guessable, and storing it adds no security once the marker exists. If a record must be correlated with a specific challenge, store a salted hash of the code.

Retention should cover the code lifetime plus a safety margin. A TOTP code accepted at step C cannot become valid again later, because its step passes, but a record kept for a short period helps detect an attacker who tries the same code during the drift window.

## Atomicity and Transactions

The critical operation is a compare-and-set. The verifier checks whether the marker exists and inserts it only if absent. Do this in a single database transaction with a unique constraint. If the insert violates the constraint, the code was already consumed.

A common bug is to check in one query, then write in another. Two requests can interleave. In a busy system the race is realistic, especially when an attacker sends parallel submissions.

For TOTP, the transaction should also create the session or at least record the successful authentication. If the session is created outside the transaction and the marker insert fails, the user may already have a valid session. Roll back both.

For HOTP, the counter update and the consumed marker must be in the same transaction. A crash between them allows the old code to be replayed. [[16-Counter-Synchronization-and-Drift]] describes this failure.

## Distributed Systems

A single application instance can use a local database table. Multiple instances need a shared store. A replay cache held in each process's memory is not sufficient, because an attacker can send two requests to different instances.

Options include a shared relational database, a distributed cache with atomic set-if-absent semantics, or a dedicated key-value store with expiry. Choose a store that supports atomic operations and durability. A cache that evicts entries under memory pressure may forget a consumed marker before the code lifetime ends.

Latency matters. The replay check sits in the login path and must be fast. Keep the marker small and index it. A secondary index on the credential identifier helps cleanup.

Clock skew across instances can affect expiry decisions. Use the same time source for all verifiers. A marker created by one instance must be read correctly by another.

## Expiry and Cleanup

Replay records are short-lived. A practical retention period for TOTP is the maximum drift window plus a few minutes. For out-of-band codes, retention covers the 10-minute validity period plus a margin.

Cleanup can be a scheduled job that deletes records older than the retention period. Do not delete records that are still within the code lifetime. An attacker who knows the retention schedule could time a replay just after cleanup.

Partitioning by time or credential makes cleanup cheaper. A table with an index on the acceptance timestamp allows batch deletion without scanning the whole store.

> [!warning]+ Never rely on expiry alone
>
> Expiry limits how long a code is valid. It does not prevent reuse during that period. Both controls are required.

## Detection and Alerting

A replay attempt is a security signal. A code that is cryptographically correct but already consumed usually means someone observed it. NIST permits verifiers to warn the claimant and to warn a subscriber in an existing session.

Log the event with the credential identifier, time, source address, and moving-factor value. Do not log the code. Alert on repeated replay attempts across accounts from one source, which suggests automated credential harvesting.

Response options include revoking the affected session, forcing reauthentication, disabling the credential pending review, and notifying the subscriber through a separate channel. Choose the response in policy before an incident.

## Implementation Pattern

The following illustrative Django example is `NOT_TESTED`. It uses a unique constraint and a transaction to make consumption atomic.

```python
from django.db import models, transaction
from django.utils import timezone

class ConsumedOtp(models.Model):
    credential_id = models.CharField(max_length=64)
    moving_factor = models.BigIntegerField()
    accepted_at = models.DateTimeField(default=timezone.now)

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["credential_id", "moving_factor"],
                name="uniq_consumed_otp",
            )
        ]
        indexes = [models.Index(fields=["accepted_at"])]

def consume_once(credential_id: str, moving_factor: int) -> bool:
    try:
        with transaction.atomic():
            ConsumedOtp.objects.create(
                credential_id=credential_id,
                moving_factor=moving_factor,
            )
        return True
    except Exception:
        return False
```

Explanation: the unique constraint enforces single use at the database level. `transaction.atomic` makes the insert a single unit. A duplicate insert raises an exception, which the function maps to `False`. Expected output is a Boolean.

Error handling: distinguish a uniqueness violation from a database outage. A uniqueness violation means replay; an outage must fail closed. Security considerations: scope the credential identifier to the tenant, keep the store shared across instances, and add alerting on the exception path. Limitations: the example omits expiry cleanup and session creation. Testing should assert that the first call returns `True`, the second returns `False`, and concurrent calls produce exactly one success.

## Threat Analysis

Observation attacks include phishing proxies and shoulder surfing. Replay prevention limits the damage to the first use. Phishing-resistant methods remain the stronger defence.

Race attacks send parallel submissions to different instances. A shared atomic store defeats them.

Cleanup timing attacks wait for records to be deleted. Retention beyond the code lifetime prevents this.

Insider attacks modify the replay table. Protect it with access controls and audit changes.

Denial of service can occur if an attacker consumes codes before the legitimate user. The user sees a failed login and must wait for the next step. Alerting on replay helps distinguish this from user error.

## Comparison with Other One-Time Mechanisms

| Mechanism | Single-use enforced by | Where state lives |
|---|---|---|
| TOTP | Consumed step record | Verifier database |
| HOTP | Counter plus consumed counter | Verifier database |
| Out-of-band code | Challenge consumed flag | Verifier database |
| Recovery code | Code invalidated after use | Hashed record with used flag |
| WebAuthn challenge | Challenge deleted after response | Server session |

All of these rely on verifier state. None is inherently one-time without it.

## Common Mistakes

Storing a replay cache only in process memory is a frequent mistake in horizontally scaled systems.

Checking and writing in separate transactions allows a race.

Expiring records before the code lifetime ends enables timed replay.

Logging the code creates a new disclosure path.

Treating a replay as a user error misses a valuable detection signal.

Forgetting to include the credential identifier causes false rejections when two users submit the same digits.

## Historical Perspective

Early OTP systems often assumed that a short validity window made reuse impossible. Attackers showed that a code observed through phishing or shoulder surfing could be submitted again within the window. Standards then made single use explicit. RFC 4226 and RFC 6238 describe one-time behaviour, and NIST turns it into a requirement for verifiers.

The operational lesson is that one-time is a property of the whole system, not of the algorithm. A verifier that restarts and loses its replay state has effectively disabled the control. A horizontally scaled service with per-process caches has the same problem.

## STRIDE Threat Analysis

Spoofing threats include replay of observed codes. Durable markers address them.

Tampering threats include modification of the replay store. Use database access controls and audit writes.

Repudiation threats arise if replay alerts are not logged. Record the event without the code.

Information disclosure threats include codes in logs. Keep code values out of all logs.

Denial of service threats include an attacker consuming a code before the user. Alert and offer step-up.

Elevation of privilege threats include a race across instances. Atomic writes close it.

## Worked Scenarios with Synthetic Identities

Scenario one: `barbara.liskov@example.test` approves a login while a phishing proxy observes the code. The attacker submits it from another address. The marker exists, so the second attempt fails. An alert is raised and the original session is revoked.

Scenario two: A service runs three application servers with local replay caches. An attacker sends the same code to two servers at once. Both accept. The fix is a shared database with a unique constraint.

Scenario three: A cleanup job deletes markers older than ten minutes. An attacker replays a code twelve minutes after acceptance. The code belongs to an old time step and fails verification anyway. The control that actually prevents the replay is the drift window, which shows why retention and validity work together.

## Performance and Scaling

The replay check is on the critical path of every OTP verification. Keep the marker table small and indexed. A unique index on credential and moving factor makes lookups fast. Partition by time for cheap cleanup.

At high volume, write amplification matters. Each successful verification adds a row. Retention measured in minutes keeps the table bounded.

A distributed cache with atomic set-if-absent can reduce database load. Ensure persistence and expiry semantics match the code lifetime. If the cache evicts early, reuse becomes possible.

## Testing and Validation Checklist

A lab plan should assert the following. The first acceptance returns success. A second acceptance of the same credential and step returns failure. Two concurrent attempts produce exactly one success. A different user with the same code succeeds, because markers are credential scoped. A marker older than retention is removed. A replay attempt produces an audit event. No code value appears in the audit event. A database outage fails closed.

## Common Misconceptions

Some teams believe TLS prevents replay. TLS protects the connection but the code remains valid after the connection ends.

Others believe a short time step makes replay irrelevant. Codes remain valid across the drift window.

Some assume the unique constraint is optional. It is the actual enforcement point.

Finally, some think replay alerts are noise. A correct but consumed code is strong evidence of observation.

## Advanced State Engineering

Replay prevention is a state problem that must be solved at every layer of the application stack. The logical operation is simple: check for a marker, then create it if absent. The difficulty is making that operation atomic and durable under concurrency and failure.

A single-process application with a local database can use a unique constraint and a transaction. A multi-process application must use a shared store. A cache with set-if-absent semantics can work, but only if it does not evict entries before the code lifetime ends. A cache that loses a marker under memory pressure creates a replay window.

Use the database as the authoritative store for high-assurance systems. A relational table with a unique index on credential identifier and moving factor gives both correctness and simple queries. A distributed cache may sit in front for speed, but a cache miss must fall through to the database.

### Transaction Boundaries

The marker write must be in the same transaction as the security decision. For TOTP, that decision includes creating the session or at least recording the successful authentication. If the session is created first and the marker insert fails, the attacker has a valid session despite the replay detection.

For HOTP, the counter update and marker insert must be atomic. A crash between them allows an old code to be replayed. For out-of-band codes, the challenge consumed flag must be updated with the session creation.

A retry after a database failure must not create two sessions. Design the endpoint to be idempotent by marker. If the marker already exists and the request is a retry from the same session, return the existing session rather than creating a new one.

### Tenant and Credential Scoping

The marker key must include the tenant and credential identifiers. Two users may submit the same six-digit value at the same step, which is normal. A marker keyed only by the code would reject the second user.

In a multi-tenant service, include the tenant identifier in the unique constraint. A global credential identifier may collide across tenants. Test cross-tenant isolation explicitly.

### Retention and Cleanup

Retention must exceed the maximum code lifetime. For TOTP with a window of one and a 30-second step, a few minutes is enough. For out-of-band codes with a ten-minute validity period, retention should exceed ten minutes plus a margin.

Cleanup by acceptance timestamp with an indexed column. Partitioning by time makes deletion cheap. Do not delete markers still inside the validity window, because an attacker may time a replay to follow cleanup.

Keep the table small. Each successful verification adds one row. Retention measured in minutes keeps growth bounded even at high volume.

### Alerting Design

A replay event is a correct code presented twice. That is strong evidence that someone observed the code. Do not treat it as a user error.

Log the credential identifier, time, source address, and moving factor value. Do not log the code. Alert on repeated events across accounts from one source. Consider revoking the session created by the first use and notifying the subscriber.

NIST permits verifiers to warn a claimant that an attacker authenticated in advance and to warn a subscriber in an existing session. Implement the warning through a notification channel that is separate from the login flow where practical.

### Worked Scenarios with Synthetic Identities

Scenario one: `katherine.johnson@example.test` approves a login while a proxy observes the code. The attacker submits it from a different address. The marker exists, so the second attempt is rejected. The alert leads to session revocation.

Scenario two: A service runs three application instances with in-memory replay caches. An attacker sends the same code to two instances. Both accept. The fix is a shared database with a unique constraint.

Scenario three: A cleanup job deletes markers older than five minutes while an out-of-band code remains valid for ten. An attacker replays at seven minutes. The fix is to align retention with the longest validity period.

### Comparison with WebAuthn Challenges

WebAuthn also uses one-time challenges, but the state is a random nonce stored in the server session rather than acode marker. The verifier deletes the nonce after a response. The principle is identical: a fresh value plus atomic consumption.

RFC 9700 applies the same idea to OAuth 2.0 authorization codes. A code must be used once and bound to the client and redirect URI. These parallels show that one-time state is a recurring requirement in identity protocols.

### Validation Checklist

A lab plan should assert the following. First use succeeds. Second use fails. Concurrent attempts yield exactly one success. A different user with the same digits succeeds. A marker older than retention is removed. A replay produces an audit event. No code appears in the audit event. A database outage fails closed. A retry after a transient failure does not create two sessions.

## Additional Engineering Notes and Review

Replay prevention is the clearest example of a security property that requires state. The algorithm produces a valid code; only the verifier can decide that this particular code has already been used. A system that loses that state under restart, concurrency, or cache eviction has silently disabled the control.

The unique constraint is the enforcement point. Application-level checks are useful for fast failure and user messaging, but the database must refuse a duplicate marker. A transaction wraps the check and the session creation so that a replay cannot produce a valid session. For HOTP the counter update belongs in the same transaction.

Distributed systems need a shared store. A per-process cache allows the same code to succeed on two instances. A cache with set-if-absent semantics can work if it is durable for the code lifetime, but a relational table is simpler to reason about for high assurance. A cache miss must fall through to the authoritative store.

Retention must cover the full validity window plus a margin. A cleanup job that deletes markers too early enables a timed replay. Index the acceptance timestamp for cheap deletion. Partitioning by time helps at high volume. Keep the table small so lookups remain fast.

Alerting turns a rejected replay into detection. A correct but consumed code usually means an observer captured it. Log the credential identifier, time, and source without the code. Consider revoking the session created by the first use and notifying the subscriber. NIST permits warnings to both claimant and subscriber.

Test concurrency explicitly. Send the same code to two instances at once and assert exactly one success. Test cross-tenant isolation so a marker for one tenant cannot block another. Test that a database outage fails closed and that a retry does not create two sessions. These checks catch subtle failures that ordinary unit tests miss.

## Closing Perspective

One-time behaviour is a property of the verifier's memory. A unique database constraint, an atomic transaction, and a shared durable store are the core of the design. A replay attempt is not merely a failed login; it is evidence that a valid code was observed. Log it, alert on it, and consider revoking the session created by the first use. These steps turn a defensive check into a detection source.

## Final Note on Marker Design

Keep markers small and indexed. A tuple of credential identifier and moving factor is enough. A salted hash of the submitted code is optional for correlation and should have short retention. Never keep the raw code in the marker table. The unique constraint is the enforcement point; everything else is optimisation.

## Summary

OTP replay prevention is a state problem, not a cryptographic one. Record a credential-scoped marker for each accepted time step or counter, enforce uniqueness in the database, and write the marker atomically with the authentication decision. Use a shared durable store across instances, retain records beyond the code lifetime, and alert on duplicate use. Continue with [[19-Secret-Provisioning-and-Storage]] and [[27-TOTP-Verification]].

## References

- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [RFC 6238: TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-27.
- [RFC 4226: HOTP: An HMAC-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc4226) — IETF. Accessed 2026-11-27.
- [Django documentation: Transactions](https://docs.djangoproject.com/en/stable/topics/db/transactions/) — Django Software Foundation. Accessed 2026-11-27.
- [Django documentation: Constraints](https://docs.djangoproject.com/en/stable/ref/models/constraints/) — Django Software Foundation. Accessed 2026-11-27.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
