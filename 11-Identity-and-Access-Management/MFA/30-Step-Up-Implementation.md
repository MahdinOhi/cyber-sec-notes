---
title: Step-Up Authentication Implementation
module: Identity and Access Management
category: Implementation
difficulty: Advanced
tags:
  - mfa
  - step-up
  - django
  - flask
  - webauthn
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Step-Up Authentication Implementation

> [!info]+ Key idea
>
> Step-up issues a fresh challenge for a sensitive action, raises the session assurance only after success, and rotates the session key. The challenge must be bound to the action and cannot be replayed.

## Introduction

Step-up authentication turns the policy described in [[03-Step-Up-and-Adaptive-Authentication]] into working code. The application denies an action, issues a challenge, verifies it, and then retries the action with a stronger session.

NIST SP 800-63B permits step-up when a session authenticated at one AAL needs a higher level. The implementation must record the achieved level server-side and must not perform the action before the challenge succeeds.

This note gives Django and Flask implementations for TOTP step-up, then extends to WebAuthn for phishing-resistant step-up. [[29-MFA-Middleware]] covers the enforcement layer.

## Step-Up Flow

```mermaid
flowchart TD
  R["Sensitive action requested"] --> P["Middleware compares required and achieved AAL"]
  P --> OK["Sufficient: proceed"]
  P --> LOW["Insufficient: issue challenge"]
  LOW --> C["Generate challenge bound to session and action"]
  C --> U["User completes TOTP or WebAuthn proof"]
  U --> V["Verifier checks challenge and proof"]
  V --> BAD["Failure: deny and throttle"]
  V --> GOOD["Success: rotate session key and raise AAL"]
  GOOD --> A["Action proceeds"]
  C --> L["Challenge event logged without secrets"]
```

The diagram shows that the challenge is bound to both session and action. Without that binding, a challenge obtained for a harmless action could be used to authorise a sensitive one.

## Challenge Design

A challenge record contains the session identifier, the action name, a random nonce, an expiry, and a state of pending or consumed. The nonce is at least 112 bits from an approved random source.

For TOTP step-up, the challenge assures freshness but the code itself proves possession. For WebAuthn step-up, the nonce becomes the WebAuthn challenge and the signature binds it to the origin.

Store the challenge server-side, with a short expiry such as five minutes. Consume it atomically on success. A reused challenge must fail.

## Django Implementation

The following illustrative example is `NOT_TESTED`. It uses `django-otp` for the second factor.

```python
import secrets, time
from django.http import JsonResponse
from django.views.decorators.http import require_POST
from django_otp.decorators import otp_required

CHALLENGE_TTL = 300

def request_step_up(request, action: str):
    nonce = secrets.token_urlsafe(24)
    request.session["step_challenge"] = {
        "nonce": nonce, "action": action, "expires": time.time() + CHALLENGE_TTL
    }
    return JsonResponse({"step_up_required": True, "nonce": nonce}, status=428)

def complete_totp_step_up(request, action: str, code: str) -> bool:
    state = request.session.get("step_challenge")
    if not state or state["action"] != action or time.time() > state["expires"]:
        return False
    from django_otp import devices_for_user
    for device in devices_for_user(request.user):
        if device.verify_token(code):
            request.session.pop("step_challenge", None)
            request.session.cycle_key()
            request.session["aal"] = 2
            request.session["last_reauth"] = time.time()
            return True
    return False

@require_POST
@otp_required
def confirm_step_up(request):
    action = request.POST.get("action", "")
    if not complete_totp_step_up(request, action, request.POST.get("code", "")):
        return JsonResponse({"error": "invalid challenge"}, status=400)
    return JsonResponse({"status": "assurance raised"})
```

Purpose: bind a challenge to an action, verify a TOTP code, and raise the session AAL.

Prerequisites: Django 5.x, `django-otp`. Installation: `python3 -m pip install Django django-otp`.

Explanation: `request_step_up` stores challenge state in the server-side session. `complete_totp_step_up` checks action and expiry before verification. `cycle_key()` rotates the session identifier to prevent fixation. Expected output is a JSON response and a Boolean.

Error handling: deny on missing or expired challenges, increment a throttle on wrong codes, and never perform the action on a failure path. Security considerations: keep challenge state out of client cookies, require HTTPS, and log the event without the code. Limitations: the example omits replay tracking for the TOTP code itself; reuse [[27-TOTP-Verification]] logic.

## Flask Implementation

```python
import secrets, time
from flask import jsonify, request, session
from flask_login import current_user, login_required

@app.post("/step-up/begin")
@login_required
def begin_step_up():
    action = request.form["action"]
    session["challenge"] = {
        "nonce": secrets.token_urlsafe(24),
        "action": action,
        "expires": time.time() + 300,
    }
    return jsonify({"step_up_required": True}), 428

@app.post("/step-up/confirm")
@login_required
def confirm_step_up():
    state = session.get("challenge")
    if not state or state["action"] != request.form["action"]:
        return jsonify({"error": "invalid challenge"}), 400
    if time.time() > state["expires"]:
        return jsonify({"error": "expired challenge"}), 400
    secret = cipher.decrypt(current_user.totp_key_encrypted).decode("ascii")
    if not pyotp.TOTP(secret).verify(request.form["code"], valid_window=1):
        return jsonify({"error": "invalid code"}), 401
    user_id = session["user_id"]
    session.clear()
    session["user_id"] = user_id
    session["aal"] = 2
    session["last_reauth"] = time.time()
    return jsonify({"status": "assurance raised"})
```

Explanation: the Flask version stores challenge state in the server-side session and rebuilds the session after success. Expected output is JSON. Error handling covers missing, expired, and invalid challenges. Security considerations: the Flask secret and Fernet key must come from a managed store. Limitations: the example omits throttling and replay consumption.

## Phishing-Resistant Step-Up

For high-value actions, TOTP step-up is insufficient because it can be relayed. Use WebAuthn with user verification.

The challenge nonce becomes the WebAuthn challenge. The verifier calls the library with `expected_origin`, `expected_rp_id`, and `require_user_verification=True`. A successful assertion proves possession of a credential bound to the real origin.

```python
from webauthn import verify_authentication_response

def verify_step_up_assertion(response, challenge, public_key, sign_count,
                             rp_id, origin) -> bool:
    try:
        verify_authentication_response(
            response=response,
            expected_challenge=challenge,
            expected_rp_id=rp_id,
            expected_origin=origin,
            credential_public_key=public_key,
            credential_current_sign_count=sign_count,
            require_user_verification=True,
        )
        return True
    except Exception:
        return False
```

Explanation: the library validates origin, RP ID hash, challenge, signature, flags, and counter. Expected output is a Boolean. Error handling must deny and log on any exception. Security considerations: do not fall back to TOTP when this fails, because that enables downgrade. Limitations: the caller must persist the new sign count and bind the credential to the user.

## Session Handling

Three rules govern session changes during step-up.

Rotate the identifier when assurance increases. This prevents an attacker who fixed the identifier from sharing the upgraded session.

Set the achieved AAL and the timestamp in the same session update. A level without a timestamp cannot be checked for freshness.

Adjust timeouts to the new level. An AAL2 session inherits AAL2 limits; do not keep AAL1 timeouts.

After recovery, invalidate all existing sessions before creating a new one. [[24-Weak-Enrollment-and-Recovery]] explains why.

## Risk Signals

Step-up can be triggered by policy or by risk. Policy triggers are deterministic and should cover the sensitive actions. Risk triggers include new device, unusual location, high request rate, and privileged role.

Keep the two decision paths separate. A risk signal raises a requirement; it does not become a factor. NIST states that fraud indicators do not change the AAL of a transaction by themselves.

Store signal values and evaluation times so a decision can be explained. Avoid opaque scores.

## Logging and Testing

Log the action, required AAL, achieved AAL, challenge type, outcome, and time. Never log codes, challenges, or assertions.

A lab validation plan should assert the following. A sensitive action without step-up returns 428. A challenge for one action cannot complete another. An expired challenge fails. A reused challenge fails. A successful step-up rotates the session key. A stale session after step-up requires renewal. A WebAuthn assertion with the wrong origin fails. No secret appears in logs.

## Common Mistakes

Allowing the client to set the achieved AAL is a critical flaw.

Completing the action before the challenge succeeds creates a bypass.

Using a global nonce instead of one bound to the session and action allows cross-request reuse.

Falling back to a weaker method enables downgrade.

Keeping the old session identifier enables fixation.

## Step-Up Engineering Deep Dive

Step-up is a protocol between the application and the user. The application makes a claim: this action needs stronger proof. The user responds with a fresh authenticator output. The application then changes the session. Each part of that exchange must be bound so an attacker cannot mix steps from different transactions.

The first binding is to the session. A challenge created for one browser session must not complete another. Store the challenge in server-side session state or in a record keyed by the session identifier.

The second binding is to the action. A challenge obtained through a harmless endpoint must not authorise a privileged one. Store the action name in the challenge and compare it at completion. [[29-MFA-Middleware]] enforces the requirement that triggers the challenge.

The third binding is to time. A challenge must expire. Five minutes is a reasonable lab value. A long-lived challenge gives an attacker time to obtain proof from the victim under a pretext.

The fourth binding is to the authenticator ceremony. For WebAuthn, the challenge nonce becomes the WebAuthn challenge and the signature covers it. For TOTP, the code proves possession but is not bound to the action, so the application supplies the binding through its own challenge record.

### State Machine

Define the following challenge states.

`issued`: the challenge record exists, is bound to a session and action, and has not been answered.

`consumed`: a valid proof was submitted and the challenge was used.

`expired`: the validity window passed.

`failed`: too many incorrect attempts occurred.

Consume the challenge atomically with the session update. A reused challenge must fail. An expired challenge must fail even if the proof is otherwise valid.

### Session Upgrade Rules

Three fields change on success. The achieved AAL increases. The last reauthentication timestamp updates. The session identifier rotates.

Do not lower the AAL on a later weaker action. A session that reached AAL2 stays at AAL2 until it expires. A step-down would create confusing policy behaviour and could be exploited.

Do not extend a timeout beyond the new level. If an AAL1 session is upgraded to AAL2, apply AAL2 timeouts. NIST gives 24 hours overall and 1 hour inactivity at AAL2.

After recovery, invalidate all sessions before creating a new one. A session created before recovery may belong to an attacker. [[24-Weak-Enrollment-and-Recovery]] explains the workflow.

### Phishing-Resistant Step-Up

TOTP step-up fails against a real-time proxy because the code can be relayed. For high-value actions use WebAuthn with user verification. The relying party generates a fresh challenge, validates the assertion against the expected origin and RP ID, requires the user verified flag, and checks the signature and counter.

A maintained library performs the cryptographic checks. The application still binds the WebAuthn challenge to the action and consumes it once. Never fall back to TOTP when WebAuthn fails, because an attacker can cause the failure to force a downgrade.

The user's credential must satisfy policy. A synced passkey is origin bound but exportable, so it cannot support AAL3. A device-bound key with user verification can. [[10-Hardware-Security-Keys]] explains the distinction.

### Risk-Triggered Step-Up

Risk signals may initiate step-up, but they are not factors. NIST states that fraud indicators do not change the AAL of a transaction by themselves. A signal raises a requirement; the user still satisfies it with an authenticator.

Use a small set of explainable rules. New device, unexpected location, high request rate, and privileged role are enough for most systems. Store the signal values and evaluation time so support staff can explain a challenge.

Avoid opaque scores. A score hides which signal caused the decision, complicates redress, and encourages tuning that may discriminate. If a score is unavoidable, store the contributing signals beside it.

### Worked Scenarios with Synthetic Identities

Scenario one: `ada.lovelace@example.test` requests an export. The middleware finds AAL2 required and the session has AAL1. A challenge is issued for the export action. She completes TOTP step-up. The session rotates and the export proceeds on retry.

Scenario two: An attacker obtains a challenge for `export.create` and tries to use it for `admin.grant`. The action comparison fails. No session change occurs.

Scenario three: `grace.hopper@example.test` requests an AAL3 action with an AAL2 session and a TOTP credential. The system denies and explains that a device-bound key is required. This is correct; offering TOTP would defeat the policy.

### Logging and Metrics

Log the action, required AAL, achieved AAL, challenge type, outcome, and time. Do not log codes, nonces, or assertions. Track completion rate, abandonment rate, and median time to complete.

Alert on repeated challenge abuse, cross-action attempts, and a high rate of expired challenges. These patterns indicate either an attack or a broken client.

### Validation Checklist

A lab plan should assert the following. A sensitive action without step-up returns 428. A challenge is bound to session and action. An expired challenge fails. A reused challenge fails. Success rotates the session key. A stale session after step-up requires renewal. A WebAuthn assertion with the wrong origin fails. No fallback to a weaker method occurs. No secret appears in logs.

## Full Request Lifecycle

A step-up request passes through several components. The user asks for a protected action. The middleware compares session assurance with the requirement. If assurance is insufficient, the middleware returns 428 and names the required level. The client calls a begin endpoint with the action name. The server creates a challenge bound to the session, action, and time. The user completes the authenticator ceremony. The client calls a confirm endpoint with the proof. The server validates, consumes the challenge, rotates the session, and returns success. The client retries the original action.

Each hop must preserve the binding. If the client can change the action name between begin and confirm, it can obtain a challenge for an easy action and use it for a hard one. The server should store the action in the challenge and compare, not trust the client's confirm value alone. Better still, store a challenge identifier and look up the action from server state.

The nonce is at least 112 bits from an approved random source. For WebAuthn it is passed to the library as the expected challenge. For TOTP it is an application-level freshness value. The nonce must be deleted after use. A challenge that can be reused is a replay path.

The expiry is short. Five minutes is generous for a human action. A longer window gives an attacker time to obtain proof from the victim under a pretext. After expiry, require a fresh challenge. Do not accept a late proof.

## Handling Concurrent Requests

A user may open two tabs and trigger two challenges. The session can hold only one pending challenge under the simple model. The second begin request should replace the first and produce a new nonce. The confirm endpoint accepts only the current nonce.

An attacker may send many begin requests to exhaust storage. Rate limit the begin endpoint per account. Cap pending challenges at one per session. Store the challenge in the server-side session rather than a global table where practical.

The confirm endpoint must be atomic. Two concurrent confirm requests with the same proof must not both raise the session. Use a transaction or a conditional update that consumes the challenge only if it is still pending.

## WebAuthn Step-Up Details

The WebAuthn begin endpoint generates a random challenge and stores it in the session. The browser calls `navigator.credentials.get()` with that challenge. The authenticator signs it after user presence and, if requested, user verification. The browser returns the assertion to the confirm endpoint.

The server passes the stored challenge, expected origin, expected RP ID, stored public key, and stored sign count to a maintained library. The library validates the signature, the authenticator data, the flags, and the counter. The application then consumes the challenge, rotates the session, and raises the AAL.

Policy must decide whether user verification is required. Without it the credential is a single-factor cryptographic authenticator, which may need a separate password to reach two factors. With it the credential can satisfy multi-factor requirements. At AAL3 user verification and a non-exportable key are required.

Do not accept a credential whose backup eligible flag violates policy for the action. A synced passkey is phishing resistant but exportable, so it cannot support AAL3. A device-bound credential can.

## Risk Signals and Explainability

A risk signal raises a requirement. It is not a factor. Define a small set of rules and store the reason for each decision. A new device might require AAL2. An unexpected location might require a fresh factor. A privileged role might require phishing resistance.

Explainability matters for support. When a user asks why they were challenged, staff should be able to name the signal. A store of signal values and evaluation times supports this. Avoid opaque scores that cannot be explained.

Bias and false positives are real. Geolocation is approximate and affects VPN and mobile users. Behavioural signals can penalise users with unusual routines. NIST requires assessment of efficacy and negative impact for fraud indicators.

## Session and Timeout Rules

After step-up, set the AAL to the achieved level and the timestamp to now. Rotate the session identifier. Apply the timeout for the new level. A session upgraded from AAL1 to AAL2 should use AAL2 timeouts.

Do not lower the AAL later. A session that reached a higher level stays there until expiry. Lowering it would surprise users and could be exploited to force a downgrade.

If the user performs a recovery, invalidate all sessions. A session that predates recovery may belong to an attacker. Require a fresh login after recovery.

## Validation Checklist

A lab plan should assert the following. A sensitive action without step-up returns 428. A challenge is bound to session and action. An expired challenge fails. A reused challenge fails. Two concurrent confirms produce one upgrade. Success rotates the session key. A stale session after step-up requires renewal. A WebAuthn assertion with the wrong origin fails. A synced passkey fails an AAL3 action. No fallback to a weaker method occurs. No secret appears in logs.

## Final Review Notes

A step-up flow is a small protocol with four bindings. Bind the challenge to the session, to the action, to time, and to the authenticator ceremony. Missing any one creates a reuse path. Store the challenge server-side and consume it atomically with the session update.

Perform no part of the sensitive action before verification succeeds. Return a structured 428 response and require the client to retry. The retry must pass through the same middleware so the upgraded session is checked again.

WebAuthn is the correct choice for high-value step-up. Validate origin, RP ID, challenge, signature, flags, and counter with a maintained library. Require user verification. Do not fall back to a weaker method when WebAuthn fails, because an attacker can force that failure.

Risk signals raise requirements; they are not factors. Keep rules explainable and store the signal values. Avoid opaque scores. NIST states that fraud indicators do not change the AAL by themselves.

Test expired and reused challenges, cross-action attempts, concurrent confirms, session rotation, and stale sessions after upgrade. Confirm that no secret appears in logs. These tests cover the most common design errors.

## Review and Validation Summary

Step-up is a bound protocol. Challenge, session, action, and time are linked in server-side state. The action is not performed until verification succeeds. The session then rotates and rises in assurance. WebAuthn with user verification is required for high-value actions; TOTP remains phishable.

A release gate should cover expired and reused challenges, cross-action attempts, concurrent confirms, session rotation, stale sessions after upgrade, WebAuthn origin validation, and absence of fallback. Log outcomes without codes or assertions.

## Additional Implementation Notes

Consider a client that retries the original request several times after receiving 428. Each retry should pass through enforcement again. Once the session has been upgraded, enforcement allows it. Before upgrade, each retry receives 428 without performing the action.

Consider a user who abandons the challenge. The challenge expires, but the pending state remains in the session until a new begin request or a cleanup. Clear stale challenges on the next policy check. A stale challenge record is not a security bypass because it expires, but it consumes storage.

Consider multiple browser tabs. A begin request in one tab should invalidate a challenge in another. Store one pending challenge per session and replace it on begin. Confirm only the current nonce.

## Last Review Point

Bind the challenge to the session, action, and time. Do not perform the action before success. Use WebAuthn with user verification for high-value steps and never fall back to a weaker method. Rotate the session and apply the new level's timeouts. Treat risk signals as requirement raisers, not as factors.

## Additional Review Material

Consider the case where the client loses the response and retries the begin request. A new challenge is issued and the old one is invalidated. The user may see two prompts on the authenticator. Clear guidance and one pending challenge per session reduce confusion.

Consider the case where a user has two browser sessions on different devices. A challenge in one does not raise assurance in the other. This is correct. Each session must satisfy policy independently, and a stolen session must not inherit an upgrade performed elsewhere.

Consider the case where a step-up succeeds but the original action no longer needs protection because policy changed. The session is still upgraded. That is acceptable; a higher assurance level does not create a security problem. Do not implement step-down to save a few bytes of session state.

Consider the case where WebAuthn returns a credential from a different user. The verifier must confirm that the credential belongs to the claimed account. Signature validity alone is not enough. [[05-Phishing-Resistance]] lists the full validation set.

## Summary

Step-up implementation issues a challenge bound to session and action, verifies TOTP or WebAuthn proof, rotates the session key, and raises the server-side AAL only after success. Keep challenge endpoints reachable but rate limited, use phishing-resistant proof for high-value actions, and never fall back to a weaker method. Continue with [[31-MFA-Status-Management]], [[29-MFA-Middleware]], and [[Step-Up-Auth-Lab]].

## References

- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [Django documentation: Sessions](https://docs.djangoproject.com/en/stable/topics/http/sessions/) — Django Software Foundation. Accessed 2026-11-27.
- [django-otp documentation](https://django-otp.readthedocs.io/) — django-otp contributors. Accessed 2026-11-27.
- [Flask documentation: Sessions](https://flask.palletsprojects.com/en/stable/api/#sessions) — Pallets. Accessed 2026-11-27.
- [WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
