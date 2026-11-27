---
title: TOTP Enrollment Flow
module: Identity and Access Management
category: Implementation
difficulty: Intermediate
tags:
  - mfa
  - totp
  - enrollment
  - django
  - flask
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# TOTP Enrollment Flow

> [!info]+ Key idea
>
> TOTP enrollment generates a shared key, shows it once, proves possession with a code, and stores only ciphertext. The whole flow runs in a session that already meets the required assurance level.

## Introduction

Enrollment is where an account gains a second factor. It is also where an attacker can gain control of the account by binding a factor they hold. The design must therefore treat enrollment as a privileged operation.

This note implements the enrollment sequence described in [[07-TOTP]] and [[19-Secret-Provisioning-and-Storage]]. It covers both Django, using the maintained `django-otp` package, and Flask, using `pyotp` and `cryptography`. All identities are synthetic and use the reserved `.test` domain.

> [!warning]+ Authorized lab only
>
> Run these examples in an isolated development environment with synthetic accounts. Do not point them at a production identity store or use real personal data.

## Enrollment Requirements

A conforming enrollment flow satisfies the following rules.

The session must already be authenticated at the required assurance level. NIST treats adding an authenticator as post-enrollment binding.

The verifier generates the shared key with an approved random bit generator. At least 112 bits of security strength are required; 160 bits is typical.

The key crosses to the authenticator over an authenticated protected channel, in practice HTTPS.

The user proves possession by submitting a code generated from the key before the credential becomes active.

The verifier stores the key encrypted at rest, with access limited to the verification component.

Recovery codes are generated, hashed, and shown once. [[28-Recovery-Codes]] covers them.

The binding event is logged and the subscriber is notified.

```mermaid
flowchart TD
  S["Subscriber signs in at required assurance level"] --> A["Policy checks session AAL"]
  A --> G["Verifier generates 160 bit key"]
  G --> Q["QR code and manual key shown once"]
  Q --> E["Authenticator application stores key"]
  E --> C["User submits current code"]
  C --> V["Verifier recomputes and checks code"]
  V --> OK["Proof succeeds"]
  OK --> K["Key stored encrypted with key identifier"]
  K --> R["Recovery codes hashed and shown once"]
  R --> L["Binding event logged and notification sent"]
  L --> D["Credential marked active"]
  V --> BAD["Proof fails: credential stays pending"]
```

The diagram shows the pending state. A credential is not active until proof succeeds. That prevents a typo or an attacker's partial registration from taking effect.

## Django Implementation with django-otp

`django-otp` is a maintained package that provides a TOTP device model, verification helpers, and middleware.

Purpose: enroll a TOTP device for a synthetic user and activate it only after a valid code.

Prerequisites: Django 5.x, Python 3.11 or newer, HTTPS in development. Dependencies: `django-otp`.

Installation:

```bash
python3 -m pip install Django django-otp
```

Settings excerpt:

```python
INSTALLED_APPS = [
    "django.contrib.auth",
    "django.contrib.sessions",
    "django_otp",
    "django_otp.plugins.otp_totp",
]
MIDDLEWARE = [
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django_otp.middleware.OTPMiddleware",
]
SESSION_COOKIE_SECURE = True
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_SAMESITE = "Lax"
```

View functions:

```python
from django.http import JsonResponse
from django.views.decorators.http import require_POST
from django_otp.plugins.otp_totp.models import TOTPDevice
from django_otp import devices_for_user

def check_binding_assurance(request, required_aal: int = 2) -> bool:
    return int(request.session.get("aal", 1)) >= required_aal \
        and bool(request.session.get("binding_fresh", False))

@require_POST
def begin_enrollment(request):
    if not request.user.is_authenticated:
        return JsonResponse({"error": "authentication required"}, status=401)
    if not check_binding_assurance(request):
        return JsonResponse({"error": "step up required"}, status=428)
    device, created = TOTPDevice.objects.get_or_create(
        user=request.user, name="lab-authenticator", defaults={"confirmed": False}
    )
    # django-otp stores the key in the device record. Wrap the field with
    # field-level encryption under a managed key before production use.
    return JsonResponse({"config_url": device.config_url})

@require_POST
def confirm_enrollment(request):
    code = request.POST.get("code", "")
    for device in devices_for_user(request.user):
        if not device.confirmed and device.verify_token(code):
            device.confirmed = True
            device.save(update_fields=["confirmed"])
            return JsonResponse({"status": "active"})
    return JsonResponse({"error": "invalid code"}, status=400)
```

Explanation: `begin_enrollment` refuses requests from sessions that have not met the binding policy. `TOTPDevice` supplies `config_url`, an `otpauth://` URI. `confirmed` starts false, so the device cannot be used until `confirm_enrollment` validates a code. `verify_token` uses the library's time-step and window logic.

Expected output format: `begin_enrollment` returns JSON with `config_url`; `confirm_enrollment` returns a JSON `status` or an `error` with HTTP 400.

Execution: call the first endpoint from an authenticated session, scan the URI with an authenticator application, then post the displayed code to the second endpoint.

Error handling: reject unauthenticated requests, require step-up for low assurance, reject malformed codes, and increment a throttling counter. Security considerations: enable field-level encryption for the key, serve over HTTPS, and log the binding event. Never log `config_url`.

Limitations: this example omits recovery code issuance, notification, and replay tracking. Add them before production use. Testing should assert that an AAL1 session receives 428, that an unconfirmed device cannot authenticate, that a valid code activates it, and that the stored key is not plaintext.

## Flask Implementation with pyotp

Flask has no built-in OTP model, so the application manages the key and credential state.

Purpose: generate a TOTP key, display a provisioning URI once, and confirm enrollment with a code.

Prerequisites: Flask 3.x, Python 3.11 or newer, `pyotp`, `cryptography`.

Installation:

```bash
python3 -m pip install Flask pyotp cryptography
```

Code:

```python
import os
import secrets
from flask import Flask, jsonify, request, session
from flask_login import LoginManager, current_user, login_required
from cryptography.fernet import Fernet
import pyotp

app = Flask(__name__)
app.secret_key = os.environ["FLASK_SECRET"]
app.config.update(SESSION_COOKIE_SECURE=True, SESSION_COOKIE_HTTPONLY=True)
login_manager = LoginManager(app)
cipher = Fernet(os.environ["MFA_KEY"].encode("ascii"))

@app.post("/mfa/enroll/begin")
@login_required
def begin():
    if int(session.get("aal", 1)) < 2:
        return jsonify({"error": "step up required"}), 428
    key = pyotp.random_base32(length=32)
    session["pending_encrypted_key"] = cipher.encrypt(key.encode("ascii")).decode("ascii")
    uri = pyotp.TOTP(key).provisioning_uri(
        name=current_user.id, issuer_name="Lab IAM"
    )
    return jsonify({"config_url": uri})

@app.post("/mfa/enroll/confirm")
@login_required
def confirm():
    blob = session.get("pending_encrypted_key")
    if not blob:
        return jsonify({"error": "no pending enrollment"}), 400
    key = cipher.decrypt(blob.encode("ascii")).decode("ascii")
    if not pyotp.TOTP(key).verify(request.form["code"], valid_window=1):
        return jsonify({"error": "invalid code"}), 400
    save_encrypted_key_for_user(current_user.id, blob)
    session.pop("pending_encrypted_key", None)
    session["aal"] = 2
    return jsonify({"status": "active"})
```

Explanation: the pending key is stored encrypted in the server-side session, never in plaintext. The URI is returned once. Confirmation decrypts the key in memory, verifies the code, persists the encrypted blob, and raises the session AAL.

Expected output format is JSON with `config_url` or `status`. Error handling covers missing sessions, invalid codes, and failed decryption. Security considerations: keys in session storage must be encrypted, and the Flask secret must come from a managed store. Limitations: the example omits throttling, replay prevention, notification, and duplicate credential checks.

## User Experience Details

Show the QR code and the manual key together. The manual key should be grouped in blocks of four characters with a copy button. Tell the user that the key is shown only once and should not be screenshotted.

Provide clear instructions for common authenticator applications. Explain that the code changes every 30 seconds and that the device clock must be correct.

If proof fails, offer a retry with a short delay and a limited number of attempts. After the limit, discard the pending credential and require the user to start again.

Allow the user to name the credential, such as "work phone", so multiple devices can be managed. [[31-MFA-Status-Management]] defines the states.

## Logging and Notification

Log the following fields for each enrollment event: subject identifier, credential identifier, event type, time, source address, AAL of the session, and outcome. Do not log the key or the provisioning URI.

Send a notification after successful enrollment. If the user did not initiate it, they have a chance to respond. NIST requires notification for recovery and treats binding as a privileged event that should be visible to the subscriber.

## Common Mistakes

Activating a credential before proof of possession is the most serious mistake.

Allowing enrollment from a password-only session gives an attacker a direct path.

Storing the key in plaintext in a session cookie exposes it to the client.

Reusing a key from another credential breaks independence.

Omitting notification hides account takeover.

## Enrollment Security Analysis

Enrollment belongs to the same trust category as account recovery. A successful enrollment changes which secrets can authenticate the account. If an attacker controls the flow, they gain a durable credential that survives password changes. This is why the session assurance check is the first step in both the Django and Flask examples.

Consider the attacker who has a stolen session cookie but no password. With a weak enrollment endpoint, the attacker registers a TOTP device and locks out the victim. With the assurance check, the stolen cookie must itself carry sufficient AAL and freshness. A session created by a password-only login cannot pass. This is the same reasoning behind step-up for sensitive actions in [[30-Step-Up-Implementation]].

Consider the attacker who controls the user's phone. They can scan the QR code and enroll their own authenticator. The proof-of-possession step succeeds because the attacker holds the key. The defence is notification and a short window during which a newly enrolled factor cannot perform recovery or binding. [[24-Weak-Enrollment-and-Recovery]] covers the policy.

The provisioning channel is another trust boundary. An `otpauth://` URI contains the secret in a form that any application can read. It must travel over HTTPS and must not be stored. [[26-QR-Code-Generation]] explains the safe rendering pattern.

### State Machine for Enrollment

A robust enrolment is a state machine, not a single request. Define these states.

`not_started`: the account has no pending credential and no active credential.

`pending`: a key has been generated and shown, but no valid code has been submitted. The credential cannot authenticate.

`confirmed`: proof succeeded and the credential is active.

`failed`: attempts exceeded the limit; the pending key is discarded.

Each transition has a rule and an audit event. Start enrollment only from an authenticated session at adequate AAL. Move to pending after the key is generated. Move to confirmed only after a valid code. Move to failed after the attempt limit. Discard the plaintext key from session state on every terminal transition.

The state machine prevents two common bugs. A pending credential cannot be used to log in because only confirmed credentials are loaded by the verifier. A failed enrollment cannot leave a key in session storage indefinitely.

### Throttling and Attempt Limits

Proof-of-possession codes are guessable. Six digits give one chance in a million per attempt. A small window and an unlimited retry loop would still allow an attack. Apply the same throttling rules as for login: a per-account counter, increasing delay, and a hard limit.

Do not reset the counter when the user restarts enrollment. Generate a fresh key on restart, but keep the account-level failure count. Otherwise an attacker gets unlimited guesses by starting over.

After the limit, force the user to reauthenticate at the primary level before trying again. Log the event and consider notification if the pattern repeats.

### Multi-Credential Enrollment

Users often hold several authenticators. A phone app, a hardware key, and a backup device may all be valid. The enrollment flow must label each credential so users can manage them. [[31-MFA-Status-Management]] defines the lifecycle states.

Enrolling a second credential should require the same assurance as the first. It is a binding event. Do not allow a user who just logged in with a password to add a second factor without step-up.

At AAL3, policy may require two device-bound credentials. The enrollment flow should tell the user this and track progress toward the minimum. A user with only one key should see a clear next step rather than a silent downgrade.

### Recovery Code Integration

NIST recommends issuing a recovery code at enrollment when the option is supported. Issue codes only after the TOTP credential is confirmed. Store only Argon2id hashes and display the plaintext once. [[28-Recovery-Codes]] gives the implementation.

The order matters. If codes are issued before proof, a user with a mistyped key has codes for a credential that never worked. If the enrollment fails, the codes are useless or, worse, an attacker who saw them can use them later.

### Logging and Notification Fields

Log the subject identifier, credential identifier, event type, session AAL, timestamp, source address, and outcome. Do not log the key, the URI, or the code. A binding notification should include the time and a way to report an unauthorised event.

Aggregate metrics help operations. Track enrollment starts, confirmation rate, failure rate, and time to confirmation. A low confirmation rate suggests a confusing interface or a parameter mismatch.

### Case Study with Synthetic Identities

A lab service enrolls `ada.lovelace@example.test`. The session carries AAL 2 and a fresh timestamp. The verifier generates a 160-bit key, shows a URI once, and stores ciphertext. The user scans the code, submits a valid code, and the credential becomes active. Ten recovery codes are hashed and shown once. A notification is sent. Later, an attacker with only the password cannot bind a new credential because the session AAL is too low.

### Validation Checklist

A lab plan should assert the following. Enrollment requires authentication. Enrollment requires adequate AAL. The key has at least 112 bits of entropy. The stored record contains no plaintext. A pending credential cannot authenticate. A valid code activates the credential. A wrong code leaves it pending. Attempts are throttled. Recovery codes are issued only after confirmation. A notification and audit event are recorded.

## Detailed Walkthrough for the Django Implementation

The Django example uses `django-otp`, which supplies a `TOTPDevice` model with fields for the user, the key, the verification counter, and a `confirmed` flag. The library stores the key in the device record, so field-level encryption is an application responsibility in a production deployment. The example comments note this explicitly. A real system should wrap the key column with an encryption field that calls a managed key service, so a database backup contains only ciphertext.

The assurance check before enrollment is the most important application-level addition. `django-otp` does not know about the application's AAL model. The view reads `request.session["aal"]` and a freshness marker, then refuses the request with HTTP 428 when they are insufficient. This mirrors the step-up protocol: an unauthenticated or low-assurance client receives a challenge requirement rather than a form. The client then completes step-up and retries.

The `confirm_enrollment` view iterates over devices for the current user and looks for an unconfirmed device whose `verify_token` accepts the code. On success it sets `confirmed=True` and saves that field. On failure it returns a generic error. The loop is bounded by the number of devices the user has pending; an attacker who can create unlimited pending devices could cause expensive work, so cap pending devices per account and rate limit the endpoint.

Django's session framework stores session data server-side by default, using a signed cookie that references a server record. This is beneficial for enrollment because the pending key can be placed in the session record without exposing it to the browser. If the deployment switches to signed-cookie sessions, the pending key would be readable by the client unless encrypted. The example uses `Fernet` on the key before placing it in the session, which protects it in either configuration.

The expected output of `begin_enrollment` is a JSON object with a `config_url` field. A browser renders this as a QR image or a manual string. The client must not log it. After a successful confirmation, the device can be used by `django_otp.devices_for_user` in the login verification path. The replay and throttle logic are still application responsibilities, as described in [[27-TOTP-Verification]].

Error handling in a production view should cover five cases. An unauthenticated request receives 401. A low-assurance session receives 428. A request without a pending device receives 400. A wrong code increments a throttle and receives a generic 400. A database or key service failure fails closed with a server error. None of these responses should include the secret or the reason in a form that helps an attacker.

Testing the flow requires synthetic identities and an isolated database. Assert that an AAL1 session cannot start enrollment, that an unconfirmed device is ignored by the verification path, that a valid code activates the device, that a wrong code leaves it pending, and that the stored key is not plaintext. Run the same assertions against the Flask implementation to ensure consistent behaviour.

## Operational Deployment Considerations

Enrollment is a user-facing process, so usability determines whether the control is adopted. Provide clear instructions for the most common authenticator applications. Show the manual key alongside the image. Explain that the code changes every thirty seconds and that the device clock must be accurate. Tell the user that the secret is displayed once and that they should not save a screenshot.

Support staff need a documented procedure for a failed enrollment. The common causes are a mistyped manual key, a clock error, a mismatched digest, and a user scanning the image into the wrong application. A simple diagnostic that compares a generated code with the submitted one can distinguish a key problem from a timing problem, but it must never display the key.

At scale, enrollment events should feed metrics. Track starts, confirmations, failures, abandonments, and time to confirmation. A high abandonment rate suggests a confusing interface. A high failure rate suggests a parameter mismatch or widespread clock problems. Use the data to improve the flow without weakening the proof requirement.

Notification is part of the design. After a successful binding, send a message through a verified channel. NIST requires notification after recovery and treats binding as a privileged event. A subscriber who did not initiate the enrollment now has a chance to report it. [[23-Recovery-Code-Theft]] explains why visible events matter.

Finally, document the residual risks. A user who enrolls on a compromised device gives the attacker the key at the moment it is displayed. A user who stores the manual key in a cloud note creates a durable copy. These risks cannot be removed by the enrollment flow alone. They are reasons to offer phishing-resistant alternatives and to educate users about secret handling.

## Final Review Notes

The enrollment flow is complete only when four conditions hold. The session met the required assurance. The key was generated with an approved random source. The user proved possession before activation. The stored form is ciphertext with a key version. A flow that satisfies three of these is not complete.

Remember that the library does not provide all of these. `django-otp` and `pyotp` generate keys, build URIs, and verify codes. The application supplies the assurance check, throttling, encrypted storage, replay prevention, notification, and status transitions. Treat the library as a component, not as a complete MFA system.

Testing should include a negative case where an attacker with a password-only session tries to enroll. The response must be a step-up requirement, not a form. A second negative case submits a wrong code and confirms the credential stays pending. A third searches storage for plaintext and expects nothing.

Documentation for users should be short and accurate. Explain that the secret is shown once, that the code changes every thirty seconds, and that the device clock must be correct. Tell users not to screenshot the image. Provide the manual key as a fallback.

Operational monitoring should include enrollment starts, confirmations, failures, and abandonments. A sudden change may indicate an attack or a broken client. Notify subscribers after binding so a malicious enrollment is visible.

## Review and Validation Summary

A secure enrollment flow is a chain of checks. The session must carry adequate and fresh assurance. The key must come from an approved random source. The URI must travel over an authenticated protected channel. The user must prove possession. The stored key must be ciphertext with a version. Recovery codes must be issued after confirmation. A notification and audit event must close the flow.

When reviewing an implementation, trace each check to a line of code. If a check exists only in a design document, it does not exist. The Django and Flask examples show where the application must add logic beyond the library. Use the validation checklist from the earlier section as a release gate.

## Additional Implementation Notes

Consider the case where a user abandons enrollment midway. The pending key remains in session state and possibly in a database record. Set a short lifetime for pending credentials and discard them on expiry. [[31-MFA-Status-Management]] defines the pending state.

Consider the case where a user already has an active credential and enrolls another. The new credential should be independent, with a fresh key. Never copy a key from one device to another as a convenience, because two credentials with one key are one factor. [[02-Factor-Independence]] explains the rule.

Consider the case where the key service is unavailable during enrollment. Fail closed. Do not fall back to storing a plaintext key. An outage is a reason to delay enrollment, not to weaken storage.

## Summary

TOTP enrollment runs in an authenticated high-assurance session, generates a fresh 160-bit key, displays it once as a URI and manual string, requires a proof code, stores only ciphertext, and notifies the subscriber. Django's `django-otp` and Flask with `pyotp` both implement the flow with maintained libraries. Continue with [[26-QR-Code-Generation]], [[27-TOTP-Verification]], and [[TOTP-Enrollment-Lab]].

## References

- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [RFC 6238: TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-27.
- [django-otp documentation](https://django-otp.readthedocs.io/) — django-otp contributors. Accessed 2026-11-27.
- [pyotp documentation](https://pyauth.github.io/pyotp/) — PyOTP contributors. Accessed 2026-11-27.
- [Django documentation: Sessions](https://docs.djangoproject.com/en/stable/topics/http/sessions/) — Django Software Foundation. Accessed 2026-11-27.
- [Flask documentation: Sessions](https://flask.palletsprojects.com/en/stable/api/#sessions) — Pallets. Accessed 2026-11-27.
