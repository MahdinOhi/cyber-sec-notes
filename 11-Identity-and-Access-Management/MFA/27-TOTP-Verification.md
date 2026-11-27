---
title: TOTP Verification
module: Identity and Access Management
category: Implementation
difficulty: Advanced
tags:
  - mfa
  - totp
  - verification
  - django
  - flask
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# TOTP Verification

> [!info]+ Key idea
>
> TOTP verification recomputes codes for a narrow window, compares in constant time, consumes the accepted step once, and throttles failures. Correct code generation is not enough; the verifier supplies replay resistance and guess resistance.

## Introduction

Verification is the part of TOTP that runs on every login. It must be correct, fast, and resistant to guessing and replay. A verifier that accepts the same code twice provides no replay resistance. A verifier that allows unlimited attempts makes six digits guessable.

NIST SP 800-63B requires verifiers to accept a given OTP only once while it is valid, to rate limit failed attempts when output is shorter than 64 bits, and to use approved encryption and an authenticated protected channel when collecting an OTP.

This note implements the verification flow in Django and Flask using maintained libraries. It builds on [[15-TOTP-Algorithm-and-Time-Steps]], [[17-Dynamic-Truncation-and-Verification-Windows]], and [[18-OTP-Replay-Prevention]].

## Verification Flow

The following diagram shows the complete decision path including replay and throttling checks.

```mermaid
flowchart TD
  P["Primary password accepted"] --> C["Login form requests TOTP code"]
  C --> S["Submission arrives with session identifier"]
  S --> T["Check throttle counter for account"]
  T --> L["Counter below limit"]
  T --> B["Counter exhausted: deny and alert"]
  L --> D["Decrypt stored key in memory"]
  D --> N["Compute candidates for current step and neighbours"]
  N --> M["Constant time comparison with submitted code"]
  M --> OK["Match found"]
  M --> BAD["No match: increment counter and return generic error"]
  OK --> R["Check consumed marker for credential and step"]
  R --> USED["Marker present: deny and raise replay alert"]
  R --> NEW["Marker absent"]
  NEW --> W["Write marker and create session atomically"]
  W --> A["Authentication accepted at achieved AAL"]
```

The order matters. Throttling is checked before expensive work. Replay is checked after cryptographic match, because a wrong code cannot be a replay of a valid one.

## Verification Steps in Detail

1. Confirm that the primary factor succeeded for this session. Do not verify a second factor in isolation.
2. Look up the active credential for the user. A pending credential cannot be used.
3. Check the throttle state. Use a counter per account and optionally per source address.
4. Decrypt the stored key in memory. Limit the lifetime of the plaintext.
5. Compute candidate codes for the current time step and the configured window.
6. Compare each candidate with the submitted value in constant time.
7. If no candidate matches, increment the failed counter and return a generic error.
8. If a match is found, check the consumed marker for that credential and step.
9. On first use, write the marker and create the session in one transaction.
10. Log the outcome without the code.

## Throttling Design

NIST permits up to 100 consecutive failed attempts as an upper bound and allows lower limits. For a six-digit code, a practical limit is five attempts per account with increasing delay. Generating a new code or a new login session must not reset the counter.

Apply the counter to the account, not only to the session. An attacker can start many sessions. Also track attempts by source address to detect distributed guessing.

After success, reset the failed counter for the authenticators used. NIST says the verifier should disregard previous failed attempts after success, and that a reset must not exceed the AAL of the session.

## Replay Record Design

The consumed marker uses the credential identifier and the time step. A unique database constraint enforces single use. The record does not store the code. [[18-OTP-Replay-Prevention]] describes the schema and transaction.

Retention covers the maximum window plus a few minutes. Cleanup must not remove markers while a code could still be valid across instances.

## Django Verification

The following illustrative example is `NOT_TESTED`.

```python
from django.db import models, transaction
from django.http import JsonResponse
from django.views.decorators.http import require_POST
from django_otp import devices_for_user

class ConsumedStep(models.Model):
    credential_id = models.CharField(max_length=64)
    step = models.BigIntegerField()
    class Meta:
        constraints = [models.UniqueConstraint(
            fields=["credential_id", "step"], name="uniq_consumed_step")]

def verify_totp(user, submitted: str, session_key: str) -> bool:
    for device in devices_for_user(user):
        if not device.confirmed:
            continue
        step = device.timestep()
        for candidate in (step - 1, step, step + 1):
            if device.verify_token(submitted):
                try:
                    with transaction.atomic():
                        ConsumedStep.objects.create(
                            credential_id=str(device.pk), step=candidate
                        )
                        # Session creation belongs in this transaction.
                    return True
                except Exception:
                    return False
    return False

@require_POST
def login_second_factor(request):
    if not request.user.is_authenticated:
        return JsonResponse({"error": "authentication required"}, status=401)
    if not verify_totp(request.user, request.POST.get("code", ""), request.session.session_key):
        return JsonResponse({"error": "invalid code"}, status=401)
    request.session["aal"] = 2
    return JsonResponse({"status": "authenticated"})
```

Explanation: `django-otp` handles time-step computation and comparison. The example wraps marker creation in a transaction with a unique constraint. Expected output is a Boolean and a JSON response.

Error handling: a uniqueness violation means replay and must raise an alert. A database outage must fail closed. Security considerations: encrypt the stored key, throttle before verification, and log without codes. Limitations: the snippet calls `verify_token` inside a loop, which recomputes using the library's own window. In production, use one call and derive the accepted step from a library helper or record the step explicitly.

## Flask Verification with pyotp

```python
import hashlib
import pyotp
from flask import jsonify, request, session
from flask_login import current_user, login_required

@login_required
@app.post("/mfa/verify")
def verify():
    blob = current_user.totp_key_encrypted
    secret = cipher.decrypt(blob).decode("ascii")
    totp = pyotp.TOTP(secret, digits=6, interval=30, digest=hashlib.sha1)
    current = totp.timestep()
    accepted = None
    for step in (current - 1, current, current + 1):
        if pyotp.utils.strings_equal(totp.at(step), request.form["code"]):
            accepted = step
            break
    if accepted is None:
        return jsonify({"error": "invalid code"}), 401
    if not consume_once(current_user.id, accepted):
        return jsonify({"error": "invalid code"}), 401
    session["aal"] = 2
    return jsonify({"status": "authenticated"})
```

Explanation: the verifier checks three steps with constant-time comparison and consumes the accepted marker atomically. Expected output is JSON. Error handling should increment a throttle on failure and alert on replay. Security considerations: decrypt in memory only and never log the code. Limitations: the example omits throttling and key rotation handling. Testing should assert success for each of the three steps, failure outside the window, and rejection of a consumed code.

> [!important]+ Do not leak which check failed
>
> Return the same generic error for a wrong code, an expired code, and a replayed code. Detailed reasons help an attacker distinguish cases. Log the detail server-side instead.

## Logging

Log the subject identifier, session identifier, credential identifier, time, outcome, and failure reason code. Do not log the submitted code, the expected code, the decrypted key, or the provisioning URI.

Alert on replay attempts, throttle exhaustion, and a successful verification after a failure burst. These events often indicate an active attack. [[20-MFA-Fatigue]] and [[22-Real-Time-Phishing-Proxies]] describe the related threats.

## Common Mistakes

Comparing strings with the equality operator introduces a timing side channel.

Accepting a code multiple times removes replay resistance.

Resetting the throttle when a new session starts enables guessing.

Checking a wide window to reduce support tickets multiplies guessing chances.

Performing the action before verification succeeds creates a bypass.

Logging the code creates a disclosure path.

## Verification Deep Dive

Verification is the most frequently executed part of an MFA system. It must be correct under concurrency, fast enough for interactive login, and resistant to both guessing and replay. The code that generates a valid value is simple; the code that decides whether to accept it is where security lives.

Start with ordering. The primary factor must succeed before a second-factor challenge is issued. Otherwise an attacker can enumerate accounts by observing which ones request a code. The verifier should return the same generic response for an unknown user and a known user until the password check succeeds.

Next, load only credentials in an active state. A pending credential must never authenticate. [[31-MFA-Status-Management]] defines the states. A user with several active credentials may submit a code from any of them, but each has its own key and replay markers.

Then check throttling before doing cryptographic work. A denial-of-service attacker should not force the service to decrypt keys and compute codes. Use a per-account counter and a per-source counter. A new login session must not reset either.

### Comparison Semantics

The comparison must be constant time. A naive Python expression such as `expected == submitted` may return as soon as a difference is found. An attacker who can measure response time may learn the matching prefix. Use `hmac.compare_digest` or the helper in `pyotp`.

Do not leak which check failed. A wrong code, an expired code, a pending credential, and a replayed code should all produce the same client response. Log the specific reason server-side. A detailed error helps an attacker distinguish cases and tune a guess.

Normalise the submitted value before comparison. Accept codes with leading zeros. Strip surrounding whitespace but do not strip internal characters. Trimming so aggressively that a wrong code becomes correct is a subtle bug.

### Atomic Acceptance

The accepted step or counter must be consumed exactly once. Use a database unique constraint on credential identifier plus moving factor. Insert the marker and create the session in one transaction. A uniqueness violation means the code was already used.

If the application is distributed, the replay store must be shared. A per-process cache allows parallel requests to different instances to succeed. [[18-OTP-Replay-Prevention]] covers the design.

After success, reset the failure counter for the credentials used. NIST says the verifier should disregard previous failed attempts after success. Do not reset a counter for an authenticator whose AAL exceeds the session AAL.

### Logging Design

Log the subject identifier, session identifier, credential identifier, timestamp, outcome, and reason code. Do not log the submitted value, the expected value, the decrypted key, or the provisioning URI. A salted hash with short retention is acceptable if correlation is needed, but a marker is usually better.

Alert on three patterns. A replay attempt means a correct code was observed. A success after a failure burst suggests fatigue or guessing. A high rate of expired-window failures suggests clock problems or a relay.

### Worked Scenarios with Synthetic Identities

Scenario one: `ada.lovelace@example.test` submits a code from the previous step. The verifier accepts it, records the marker for that step, and raises the session AAL. A second submission of the same code is rejected.

Scenario two: `grace.hopper@example.test` makes five wrong attempts. The verifier returns generic errors, increments the counter, and refuses further attempts. Starting a new browser session does not reset the counter.

Scenario three: An attacker sends the same valid code to two application instances at once. The shared database unique constraint permits one success. The other request receives a generic error and produces a replay alert.

### Library Boundaries

`django-otp` supplies device models, `verify_token`, and middleware. It handles time-step computation and tolerance but not application-level replay prevention or throttling. Add those in the application.

`pyotp` supplies key generation, URI construction, `at`, `timestep`, and `verify`. Its `strings_equal` helper gives constant-time comparison. It does not provide a replay store or a throttle.

Do not implement HMAC, truncation, or password hashing from scratch. Use the libraries and validate the integration with RFC vectors. [[14-HMAC-and-Shared-Secrets]] explains the construction for understanding.

### Standards Mapping

NIST SP 800-63B requires single use, throttling for short outputs, approved encryption and an authenticated protected channel when collecting an OTP, and a defined lifetime covering drift, network delay, and entry time. RFC 6238 defines the algorithm and parameters.

At AAL2 at least one authenticator must be replay resistant, and the verifier must offer a phishing-resistant option. TOTP with single-use enforcement satisfies replay resistance but not phishing resistance. [[04-Authentication-Assurance-Levels]] explains the levels.

### Validation Checklist

A lab plan should assert the following. A current-step code succeeds once. A previous-step code succeeds once. A code two steps away fails. A consumed code fails on reuse. Five failures lock the account. A new session does not reset the counter. Client errors are generic. No secret appears in logs. The primary factor is required before the challenge. A pending credential cannot authenticate.

## Complete Verification Pipeline Analysis

A production verification pipeline begins before the code arrives. The login view checks the primary factor, creates a partially authenticated session, and records the time. The session state must distinguish a session that has only the password from one that has completed MFA. If the application marks the session as fully authenticated too early, a client can skip the second factor by directly requesting a protected resource.

The challenge request should be rate limited. An attacker who can request unlimited codes can flood a user's authenticator or generate state growth. For TOTP there is no delivery cost, but the verification endpoint still needs a request limit. The limit should be per account and per source address.

When the code arrives, the verifier first checks that the session is in the partially authenticated state. A code submitted without a matching primary session is rejected. This prevents an attacker from using a code observed elsewhere against an account where they do not have the password.

The verifier then loads active credentials for the user. A credential in pending, suspended, revoked, or expired state is ignored. If no active credential exists, the request fails with the same generic error as a wrong code. This avoids disclosing account configuration.

Throttling comes next. The counter lives outside the session so a new browser session does not reset it. Use a durable store shared across instances. Increment on every failed attempt, including malformed codes. A malformed code should not be a free probing mechanism.

Decryption happens in memory. The master key comes from a managed service and is never logged. The plaintext key exists for the duration of verification and is discarded. A decryption failure indicates tampering or a key rotation problem and should fail closed with an alert.

Candidate generation covers the configured window. For each candidate step, the library computes the code. Use constant-time comparison. On a match, check the consumed marker. If the marker exists, treat it as replay and alert. If absent, write it and create the session in one transaction.

Success resets the failure counter for the credentials used. It also sets the achieved AAL and timestamp. Rotate the session identifier. Log the outcome with a reason code but no secret.

## Error Taxonomy

Define a small set of internal reason codes and map them all to one client response.

`NO_PRIMARY`: no partially authenticated session.

`NO_CREDENTIAL`: no active credential.

`THROTTLED`: failure limit reached.

`INVALID_FORMAT`: the submission is not a plausible code.

`NO_MATCH`: no candidate matched.

`REPLAY`: a candidate matched but the marker exists.

`SYSTEM_ERROR`: decryption or storage failure.

The client sees only a generic authentication failure. The logs carry the reason code. This design supports investigation without helping an attacker. It also makes metrics meaningful: a spike in `NO_MATCH` suggests user error or a relay, while a spike in `REPLAY` suggests an attack.

## Distributed Verification

A horizontally scaled service must share two pieces of state: the throttle counter and the consumed markers. A local cache is not enough. Use a shared database or a key-value store with atomic operations. A cache miss must fall through to the authoritative store.

Clock synchronisation across instances matters for step computation. A verifier whose clock is ahead by a step will reject codes that another instance accepts. Use a trusted time service and monitor offsets. Alert on jumps larger than a few seconds.

Session state also needs to be shared or the user must be pinned to one instance. A stateless signed session is convenient but complicates immediate revocation. Most high-assurance systems use server-side sessions in a shared store.

## Testing Strategy

Unit tests should cover code generation with RFC vectors, window behaviour at the edges, constant-time comparison, and replay marker logic. Integration tests should cover the full HTTP flow with a synthetic user and a real authenticator application or a deterministic test key.

Concurrency tests should send parallel submissions of the same code and assert exactly one success. Failure tests should assert that five wrong attempts lock the account and that a new session does not reset the count. Logging tests should search all output for the submitted code and the stored key and assert that neither appears.

Run the tests whenever a dependency version changes. Libraries can change defaults for digest, digits, or window behaviour. Store parameters explicitly in the credential record so a library default cannot silently change verification.

## Final Review Notes

Verification is where theory becomes security. The algorithm gives a correct code; the verifier must decide whether to accept it. That decision requires status checks, throttling, a bounded window, constant-time comparison, a replay marker, an atomic transaction, and careful logging.

Order the checks so cheap rejections come first. Confirm the primary session, load only active credentials, check the throttle, then decrypt and compute. A denial-of-service attacker should not force expensive work. Return the same generic error for every failure type and keep the reason in logs.

Use maintained libraries for code generation and comparison. `django-otp` and `pyotp` handle the algorithm; the application handles state. A library that does not provide throttling or replay prevention leaves those to the caller. Do not implement HMAC or truncation from scratch.

Test with RFC vectors and with concurrency. A parallel replay must produce exactly one success. A new session must not reset the failure counter. A code outside the window must fail. No secret may appear in any log.

At AAL2, single-use TOTP provides replay resistance but not phishing resistance. Offer a phishing-resistant option for privileged users. [[05-Phishing-Resistance]] explains why a relayed code defeats manual entry.

## Review and Validation Summary

The verifier is responsible for every property that the algorithm does not provide. Check status, throttle, compute a bounded window, compare in constant time, consume the accepted step atomically, rotate the session, and log without secrets. Use `django-otp` or `pyotp` for the algorithm.

A useful release gate includes RFC vectors, an edge-window test, a replay test, a concurrency test, a throttle-persistence test, and a log scan for secrets. Run it after every dependency change. Store parameters per credential so a library default cannot silently change verification.

## Additional Implementation Notes

Consider a user with three active TOTP credentials. A submitted code matches only one of them. The verifier must identify which credential produced the match so the replay marker is keyed correctly. A marker keyed only by user and step could block the same digits from a different device.

Consider a code submitted during a key rotation. The credential record carries a key version. The verifier selects the version, calls the key service, and decrypts. If rotation is in progress, both versions may be valid for a short period. Store the version with the credential, not in global configuration.

Consider a database timeout during marker insertion. Fail closed and return a generic error. Do not create the session first and retry the marker write later. A retry that finds an existing marker must not create a second session.

## Last Review Point

Verification supplies the properties the algorithm lacks. Check status before computing, throttle before decrypting, compare in constant time, consume the accepted step atomically, rotate the session, and log without secrets. Store parameters per credential. Test concurrency and dependency changes. Single-use TOTP is replay resistant but still phishable.

## Additional Review Material

Consider the case where the submitted code is not a six-digit string. Reject it early with the same generic error and increment the throttle. A parser that accepts extra characters or scientific notation can create unexpected matches. Validate format before comparison.

Consider the case where a user copies a code with a trailing space. Strip surrounding whitespace but not internal characters. A leading zero must be preserved. Normalise before comparison so a correct code is not rejected for a formatting reason.

Consider the case where the key service returns an old version during rotation. The credential record names the version, so verification uses the right key. A global current key would break credentials that have not yet been re-encrypted.

Consider the case where the verifier clock steps backwards. Codes from the recent future may be accepted if the window covers them. Monitor clock steps and alert. [[16-Counter-Synchronization-and-Drift]] covers the handling.

## Closing Summary Extension

A final implementation point: use the same verification service for every entry point. A separate implementation in a mobile API or an administrative console is a common source of bypasses. Route all submissions through one component so throttling, replay prevention, and logging cannot diverge. [[29-MFA-Middleware]] explains how enforcement at the boundary supports this.

## Summary

TOTP verification recomputes codes for a narrow window, compares in constant time, consumes the accepted step once, and throttles failures. Throttle first, decrypt in memory, match, check the replay marker, then create the session atomically. Use `django-otp` or `pyotp` and add the state that libraries do not provide. Continue with [[28-Recovery-Codes]], [[29-MFA-Middleware]], and [[OTP-Verification-Lab]].

## References

- [RFC 6238: TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-27.
- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [django-otp documentation](https://django-otp.readthedocs.io/) — django-otp contributors. Accessed 2026-11-27.
- [pyotp documentation](https://pyauth.github.io/pyotp/) — PyOTP contributors. Accessed 2026-11-27.
- [Django documentation: Transactions](https://docs.djangoproject.com/en/stable/topics/db/transactions/) — Django Software Foundation. Accessed 2026-11-27.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
