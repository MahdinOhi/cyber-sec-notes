---
title: Step-Up and Adaptive Authentication
module: Identity and Access Management
category: Fundamentals
difficulty: Intermediate
tags:
  - mfa
  - step-up
  - adaptive-authentication
  - risk-based
  - sessions
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Step-Up and Adaptive Authentication

> [!info]+ Key idea
>
> Step-up authentication raises the assurance of an existing session before a sensitive action. Adaptive authentication chooses when to require that step by evaluating risk signals. Risk signals trigger a demand for proof; they never replace a factor.

## Introduction

A user signs in once, then spends an hour reading dashboards and editing records. Most of those actions are low risk. A few are not: exporting a full customer list, changing a payment destination, granting a new administrator role. Treating all actions identically forces friction on routine work while under-protecting critical work. Step-up authentication solves this by asking for fresh proof only when the action demands it.

NIST SP 800-63B describes step-up directly: when a session has been authenticated at a given authentication assurance level, shortened to AAL, and a higher AAL is required, an authentication process may raise the session's AAL. This definition has two implications. The current session must carry an assurance value, and the system must know the minimum assurance for the requested action. Without both, step-up cannot be enforced consistently.

Adaptive authentication is the policy layer that decides when to step up. It evaluates signals such as device familiarity, location change, request timing, and user role. The output is a decision: allow, require an additional factor, or deny. Adaptive systems are sometimes marketed as risk-based authentication. The terminology varies, but the engineering requirement is the same. A risk decision must be explainable, logged, and bounded by policy.

This note explains the architecture, the decision inputs, the session model, and the implementation pattern. It connects to [[01-MFA-Fundamentals]], [[02-Factor-Independence]], [[04-Authentication-Assurance-Levels]], and [[30-Step-Up-Implementation]].

> [!warning]+ Risk signals are not factors
>
> NIST SP 800-63-4 states that indicators of potential fraud may prompt additional controls but do not change the AAL of a transaction and do not substitute for an authentication factor. Never treat an unfamiliar IP address as proof of possession.

## Why Step-Up Matters

Single sign-on creates a single high-value session. After a strong initial login, the session cookie or token is accepted by many services. An attacker who steals that cookie can act without repeating MFA. Step-up limits the damage by requiring a fresh interactive proof at the moment of a sensitive action. The attacker may hold the session but cannot produce the second proof.

Step-up also improves usability. Users tolerate an extra prompt for a rare, high-impact action. They resent it on every page view. By moving the prompt to the boundary that matters, an organisation can raise assurance where it counts without slowing routine work.

Compliance frameworks often require reauthentication for privileged operations. NIST sets overall and inactivity timeouts by AAL: about 30 days overall at AAL1, 24 hours overall and 1 hour inactivity at AAL2, and 12 hours overall and 15 minutes inactivity at AAL3. Step-up complements these timeouts. A timeout says the session is too old. Step-up says the session is too weak for this action.

## The Decision Inputs

An adaptive policy consumes several classes of input. Each class has different trustworthiness and different failure modes.

Session assurance is the most important input. It records how the session was authenticated: which factors were used, at what time, and to what AAL. This value must be server-side. A client-supplied assurance flag is untrusted.

Action sensitivity is the second input. Each operation should have a required assurance level. Define this in policy next to the operation, not scattered through view code. A payment change may require AAL2 with a phishing-resistant factor. A profile edit may require AAL1.

Device state is the third input. A registered device identifier, a device certificate, or a managed-device attestation increases confidence. An unrecognised device may trigger step-up. Device identifiers are not secrets and can be cloned, so treat them as signals only.

Network and location context is the fourth input. An IP address in an unexpected country, a cloud provider range, or a sudden change between requests may indicate account takeover. IP geolocation is approximate and affects mobile users and VPN users, so it should trigger step-up rather than denial.

Behavioural signals form the fifth class. Typing cadence, request rate, and time of day can help detect automation. These signals have high false-positive rates and privacy implications. NIST requires organisations to assess the efficacy and negative impact of fraud indicators and to include them in a privacy risk assessment.

> [!important]+ Design rule
>
> Every risk signal must have a documented effect. A signal that cannot be explained to a user or audited later should not drive an access decision.

## Architecture

Four components implement step-up. The policy engine stores required assurance per action. The session store holds the achieved assurance and the time it was set. The risk evaluator collects signals and produces a recommendation. The challenge orchestrator issues the correct second-factor challenge and updates the session after success.

```mermaid
flowchart TD
  R["User requests sensitive action"] --> G["Gateway reads action requirement from policy"]
  G --> S["Session store provides current assurance level"]
  S --> E["Risk evaluator collects device and network signals"]
  E --> D["Decision component compares achieved versus required level"]
  D --> OK["Assurance sufficient: action proceeds"]
  D --> LOW["Assurance insufficient: challenge issued"]
  LOW --> C["User completes fresh second factor"]
  C --> U["Session assurance updated and action proceeds"]
  E --> L["Decision and signals written to audit log"]
```

The diagram separates decision from enforcement. The gateway enforces. The policy engine decides. Keeping them apart allows the same decision logic to serve several applications. [[29-MFA-Middleware]] shows enforcement inside Django and Flask request pipelines.

## Step-Up Flow with a Second Factor

A concrete flow clarifies the ordering. The verifier must not perform the sensitive action before the challenge succeeds. It also must not leak the existence of the action before the session is checked.

```mermaid
sequenceDiagram
  participant U as User
  participant A as Application
  participant P as Policy engine
  participant V as MFA verifier
  U->>A: Request export of customer records
  A->>P: Ask required assurance for export action
  P-->>A: AAL2 with phishing-resistant factor
  A->>A: Compare session assurance and age
  A->>U: Return step-up challenge without performing action
  U->>V: Complete WebAuthn assertion
  V-->>A: Fresh assurance proof
  A->>A: Raise session assurance and set timestamp
  A-->>U: Perform export and return result
```

The application returns the challenge before performing any part of the action. This ordering prevents a race where a client sends the export request again with a stale session and the server processes it.

## Session Assurance Model

A robust session record contains more than a user identifier. The following fields support step-up decisions.

- The achieved AAL, stored as an integer or an enum.
- The factor categories used and the identifier of the possession device.
- The authentication timestamp and the last reauthentication timestamp.
- The session identifier, generated with an approved random bit generator and rotated at privilege change.
- A flag indicating whether the session is bound to a device or a client certificate.
- The risk score from the last evaluation, with its expiry time.

Session fixation is a real risk during step-up. If an attacker fixes the session identifier before the user authenticates, then the attacker shares the upgraded session. Rotate the session identifier whenever assurance increases. In Django, call `request.session.cycle_key()` after a successful challenge. In Flask, regenerate the session and copy only non-security data.

Timeout handling must be consistent. After a step-up, reset the inactivity timer. Do not reset a timeout beyond the AAL of the session being refreshed; NIST states that when retry counts are reset after success, the maximum AAL of the authenticator reset must not exceed the AAL of the session.

## Risk Scoring Without False Precision

Teams often build elaborate numeric scores. Simpler policies are easier to audit and usually safer. Use a small set of rules with explicit outcomes.

| Signal | Condition | Effect |
|---|---|---|
| New device | Device identifier unseen for this user | Require AAL2 for sensitive actions |
| Location change | Country differs from last successful login | Require fresh factor |
| Request burst | More than ten sensitive requests in one minute | Throttle and alert |
| Session age | Older than the AAL timeout | Force reauthentication |
| Privileged role | Role grants administrative access | Require phishing-resistant factor |

Each rule produces a requirement, not a verdict. The final decision compares the requirement with achieved assurance. This design keeps the AAL logic separate from signal collection and makes it possible to explain a decision: "A new device was seen, so AAL2 with a phishing-resistant factor was required."

Avoid combining signals into a single opaque score. A score hides which signal caused the challenge, complicates redress, and encourages tuning that accidentally discriminates against users. If a score is necessary, store the contributing signals alongside it.

## Implementation Pattern in Django

Django provides a mature session framework and the `django-otp` package supplies TOTP devices and verification helpers. The example below is illustrative and `NOT_TESTED`. It assumes `django-otp` is installed and configured, and that a synthetic user account exists.

Purpose: enforce step-up for a view that exports records.

Prerequisites: Django 5.x, `django-otp`, Python 3.11 or newer. Installation:

```bash
python3 -m pip install Django django-otp
```

Settings sketch:

```python
# settings.py excerpt for a lab deployment
INSTALLED_APPS = [
    "django.contrib.sessions",
    "django.contrib.auth",
    "django_otp",
    "django_otp.plugins.otp_totp",
]

MIDDLEWARE = [
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django_otp.middleware.OTPMiddleware",
]

SESSION_COOKIE_SECURE = True
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_SAMESITE = "Lax"
```

View logic:

```python
from django.http import JsonResponse
from django.views.decorators.http import require_POST
from django_otp import devices_for_user
from django_otp.decorators import otp_required

def assurance_ok(request, required_aal: int) -> bool:
    current = int(request.session.get("aal", 1))
    last = request.session.get("last_reauth", 0)
    import time
    fresh = (time.time() - last) < 900
    return current >= required_aal and fresh

@require_POST
def export_records(request):
    if not request.user.is_authenticated:
        return JsonResponse({"error": "authentication required"}, status=401)
    if not assurance_ok(request, 2):
        return JsonResponse({"step_up_required": True}, status=428)
    # Export logic runs only after the assurance check.
    return JsonResponse({"status": "queued"})
```

The helper `assurance_ok` reads server-side session data. A `428 Precondition Required` response tells the client to complete a challenge before retrying. A freshness window of fifteen minutes is used for the lab; production values should follow the AAL timeout table.

Challenge endpoint:

```python
@otp_required
def confirm_step_up(request):
    request.session.cycle_key()
    request.session["aal"] = 2
    import time
    request.session["last_reauth"] = time.time()
    return JsonResponse({"status": "assurance raised"})
```

Explanation: the `otp_required` decorator from `django-otp` requires a verified OTP device for the current request. After success, `cycle_key()` rotates the session key to prevent fixation. The session then records the higher AAL and the new timestamp. Expected output format is a JSON object with a `status` field.

Error handling: return 401 for unauthenticated requests, 428 when step-up is needed, and 403 when the user's account cannot satisfy the required AAL. Never perform the action in an error branch. Security considerations: the endpoint must require HTTPS, and the OTP device must be bound to the user before the challenge. Limitations: this example uses TOTP, which is not phishing-resistant. For AAL3 actions use a WebAuthn device and validate origin, challenge, signature, and authenticator data as described in [[24-WebAuthn-Architecture]]. Testing: assert that a request with `aal=1` returns 428, that a request with `aal=2` and a stale timestamp returns 428, and that a successful challenge rotates the session key.

## Implementation Pattern in Flask

Flask has no built-in session assurance field, so the application must add one. The example uses `flask-login` for user sessions and `pyotp` for verification. It is illustrative and `NOT_TESTED`.

```python
import os
import time
from flask import Flask, jsonify, request, session
from flask_login import LoginManager, current_user, login_required
from cryptography.fernet import Fernet
import pyotp

app = Flask(__name__)
app.secret_key = os.environ["FLASK_SECRET"]
app.config.update(
    SESSION_COOKIE_SECURE=True,
    SESSION_COOKIE_HTTPONLY=True,
    SESSION_COOKIE_SAMESITE="Lax",
)
login_manager = LoginManager(app)
cipher = Fernet(os.environ["MFA_KEY"].encode("ascii"))

def require_aal(level: int):
    def decorator(fn):
        def wrapped(*args, **kwargs):
            if int(session.get("aal", 1)) < level:
                return jsonify({"step_up_required": True}), 428
            if time.time() - session.get("last_reauth", 0) > 900:
                return jsonify({"step_up_required": True}), 428
            return fn(*args, **kwargs)
        wrapped.__name__ = fn.__name__
        return login_required(wrapped)
    return decorator

@app.post("/mfa/step-up")
@login_required
def step_up():
    encrypted = current_user.totp_key_encrypted
    key = cipher.decrypt(encrypted).decode("ascii")
    if not pyotp.TOTP(key).verify(request.form["code"], valid_window=1):
        return jsonify({"error": "invalid code"}), 401
    session.clear()
    session["user_id"] = current_user.id
    session["aal"] = 2
    session["last_reauth"] = time.time()
    return jsonify({"status": "assurance raised"})
```

Explanation: the decorator checks both level and freshness before calling the view. The challenge endpoint decrypts the stored key only in memory, verifies the code, then clears and rebuilds the session to rotate its contents. Expected output is JSON. Error handling covers missing credentials and stale sessions. Security considerations: the Flask secret key and Fernet key must come from a managed secret store. Limitations: this pattern does not implement throttling or replay prevention; reuse the logic in [[27-TOTP-Verification]]. Testing should cover stale sessions, invalid codes, and session rotation.

## Attacks Against Step-Up

Attackers adapt to step-up. Understanding their methods prevents broken implementations.

Challenge suppression occurs when malware on the endpoint hides the prompt or auto-approves it. A phishing-resistant factor with authentication intent, such as a security key requiring a touch, makes suppression harder.

Session fixation occurs when the attacker holds a session identifier across the upgrade. Rotating the key on assurance change closes this path.

Trigger manipulation occurs when the attacker avoids flagged actions. If only exports require step-up, the attacker may use ordinary reads to exfiltrate data slowly. Policy should cover the realistic set of sensitive operations, not just one obvious endpoint.

Alert flooding occurs when the attacker generates many risk events so defenders ignore them. Rate limit challenges and group alerts by session.

Recovery abuse occurs when the attacker bypasses step-up through a recovery workflow. Every recovery must notify the subscriber and require the methods described in [[28-Recovery-Codes]].

## Failure Modes and Safe Degradation

Step-up systems fail in ways that ordinary login systems do not. The most dangerous failure is failing open. If the policy service is unavailable, a poorly built application may skip the check and process the action. Treat a policy lookup failure as denial. Store the minimum policy locally with the application so a network partition does not turn into a bypass, and alert when the local copy is used.

The second failure is stale assurance. A session may be upgraded at 09:00 and still carry the upgraded flag at 17:00. Without a freshness check, an attacker who steals the cookie hours later inherits strong assurance. Always pair the level with a timestamp and compare both. The NIST timeout table is a useful starting point for freshness windows.

The third failure is incomplete coverage. Developers add step-up to one export endpoint and forget a second API route that returns the same data. Prevent this by placing enforcement in middleware that covers a URL prefix or a method set, rather than in individual views. [[29-MFA-Middleware]] describes the pattern. Audit the policy by enumerating routes and confirming each has a requirement.

The fourth failure is challenge loops. If the challenge endpoint itself requires the assurance it is meant to raise, the user can never proceed. Keep the challenge endpoint reachable from the low-assurance session, but restrict it to a small set of operations and rate limit it.

The fifth failure is loss of the second factor. A user who upgrades with a hardware key and then leaves the key at home cannot perform the sensitive action. Allow a different factor of equivalent strength where policy permits, and record the substitution. For AAL3 actions the alternative must also satisfy non-exportability and intent.

> [!warning]+ Never downgrade silently
>
> If no available factor can satisfy the requirement, deny the action and explain why. Silently accepting a weaker factor converts step-up into theatre.

## Worked Scenarios with Synthetic Identities

Scenario one: `barbara.liskov@example.test` has an AAL2 session created with a password and TOTP. She requests a password reset for a subordinate account. The policy marks such resets as requiring a phishing-resistant factor. The gateway returns a 428 response. She completes a WebAuthn assertion with her security key, the session key rotates, and the reset proceeds. The audit log records the original factors, the new factor, and the action.

Scenario two: `dennis.ritchie@example.test` travels and signs in from a new country. The session reaches AAL2 with a synced passkey. Reading mail is allowed. Exporting the repository requires AAL3 because it contains signing material. The system denies the export and explains that a device-bound key is required. This is correct behaviour even though the user is legitimate; the alternative is to register a device-bound key before travelling.

Scenario three: An attacker replays a stolen cookie for `edsger.dijkstra@example.test`. The session is AAL2 and fresh enough for ordinary reads. The attacker requests a bulk export. The risk evaluator also sees a new device identifier and an unusual request rate. Step-up is required. The attacker cannot produce the factor, so the export is denied. The event is logged and the subscriber is notified.

These scenarios show that step-up is most valuable when policy covers the action that matters and the second proof is independent of the stolen session.

## Interaction with Session Timeouts

NIST sets overall and inactivity timeouts by AAL. An overall timeout limits the total life of an authenticated session. An inactivity timeout ends a session after a period with no activity. Step-up interacts with both.

After a successful step-up, the overall timeout should not extend beyond the maximum for the newly achieved level. If an AAL1 session is upgraded to AAL2, the session now inherits AAL2 limits. Resetting an AAL2 timer to the AAL1 value would violate the policy. Conversely, reauthentication after inactivity should not raise the level beyond what the factors used can support.

Implementers should also decide whether a step-up resets the inactivity timer. The safe choice is yes, because the user just demonstrated active presence. Record the reset so audit records do not show a gap.

When a session expires, discard the assurance value with the session. Persisting an AAL flag in a long-lived cookie without a server record creates a bypass. Store assurance with the server-side session object and bind it to the session identifier.

## Continuous Access Evaluation

Traditional step-up is event driven: the user requests an action, and the system challenges. Continuous access evaluation, shortened to CAE, changes the model by monitoring signals during a session and revoking or challenging when conditions change. For example, a user token may be revoked when an administrator disables the account or when a risk signal crosses a threshold.

CAE is useful but has limits. Signals arrive with delay. A challenge issued after an action has completed is too late. Treat CAE as an additional control, not a replacement for checking assurance at the moment of the action.

Signals also need freshness bounds. A device risk score computed at login may be hours old by the time of a sensitive action. Store the time at which each signal was evaluated and decay its influence. A simple rule is to ignore device signals older than fifteen minutes for AAL2 actions and five minutes for AAL3 actions.

Privacy is a real constraint. NIST requires organisations to assess fraud indicators for efficacy and negative impact and to include them in a privacy risk assessment. Collect the minimum signals needed, define retention periods, and allow users to see and contest decisions where practical. [[36-Continuous-and-Context-Aware-Access]] in the IAM Fundamentals domain covers the broader pattern.

## Logging and Audit Fields

Every step-up decision should produce an audit event. Useful fields include the synthetic or real subject identifier, session identifier, action name, required AAL, achieved AAL, signal summary, decision, challenge type, challenge outcome, timestamp, and source address. Never log codes, shared keys, challenge values, or biometric templates.

Logs serve two purposes. They support incident response by showing which action was protected by which factor. They also support redress when a legitimate user is challenged repeatedly. Without the signal summary, support staff cannot explain why a challenge appeared.

Aggregate metrics help tune policy. Track the percentage of sensitive actions challenged, the completion rate, the false-denial rate from support tickets, and the number of challenges triggered by each signal. A signal that generates many challenges but no detected fraud should be reviewed.

## Summary

Step-up raises session assurance before a sensitive action. Adaptive authentication selects when to demand it from device, network, behavioural, and action-sensitivity signals. Risk signals trigger proof but never replace a factor. Store assurance server-side, rotate the session key when assurance changes, and place the required level next to the operation in policy. Use phishing-resistant factors for high-value actions. Django and Flask can both implement the pattern with maintained packages and encrypted secret storage. Continue with [[04-Authentication-Assurance-Levels]] and [[30-Step-Up-Implementation]].

## References

- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4, Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. 2025. Accessed 2026-11-27.
- [Django documentation: Sessions](https://docs.djangoproject.com/en/stable/topics/http/sessions/) — Django Software Foundation. Accessed 2026-11-27.
- [django-otp documentation](https://django-otp.readthedocs.io/) — django-otp contributors. Accessed 2026-11-27.
- [Flask documentation: Sessions](https://flask.palletsprojects.com/en/stable/api/#sessions) — Pallets. Accessed 2026-11-27.
- [Flask-Login documentation](https://flask-login.readthedocs.io/) — Flask-Login contributors. Accessed 2026-11-27.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
