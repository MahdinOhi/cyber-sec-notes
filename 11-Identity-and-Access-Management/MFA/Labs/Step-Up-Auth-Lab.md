---
title: Step-Up Authentication Lab
module: Identity and Access Management
category: Labs
difficulty: Advanced
tags:
  - mfa
  - step-up
  - lab
  - django
  - flask
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Step-Up Authentication Lab

> [!info]+ Key idea
>
> This lab builds a step-up flow that binds a challenge to an action, verifies fresh proof, rotates the session key, and raises the server-side assurance level only after success.

## Lab Title

Step-Up Authentication Lab: enforcing action-based assurance with Django and Flask.

## Objective

By the end of this lab the learner can:

1. Define an assurance requirement for a sensitive action.
2. Issue a challenge bound to the session and the action.
3. Refuse to perform the action until the challenge succeeds.
4. Rotate the session identifier on assurance change.
5. Explain why a phishing-resistant factor is needed for high-value step-up.
6. Test that a challenge for one action cannot authorise another.

## Difficulty

Advanced. The learner needs Flask or Django experience and familiarity with server-side sessions.

## Estimated Duration

90 to 120 minutes.

## Prerequisites

The learner should understand:

- Step-up concepts in [[03-Step-Up-and-Adaptive-Authentication]].
- Middleware enforcement in [[29-MFA-Middleware]].
- Implementation patterns in [[30-Step-Up-Implementation]].
- Assurance levels in [[04-Authentication-Assurance-Levels]].

Use an isolated environment. Do not connect the lab to a production identity provider.

## Environment

Local Python 3.11 or newer. Flask 3.x is used for the main procedure; a short Django variant is included. All identities are synthetic and use the reserved `.test` domain. All output is illustrative and `NOT_TESTED` because nothing is executed for this note.

## Required Tools

- Python 3.11 or newer with `pip`.
- Flask 3.x and optionally Django 5.x.
- `pyotp` and `cryptography` for the TOTP challenge.
- A local authenticator application.

Installation:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install Flask pyotp cryptography
```

## Setup Instructions

Create the project directory and set the lab secrets from environment variables.

```bash
mkdir step-up-lab
cd step-up-lab
export FLASK_SECRET="$(python3 -c 'import secrets; print(secrets.token_urlsafe(32))')"
export MFA_KEY="$(python3 -c 'from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())')"
```

Create `step_app.py` with configuration and a synthetic policy table:

```python
import os, secrets, time
from flask import Flask, jsonify, request, session
from cryptography.fernet import Fernet
import pyotp

app = Flask(__name__)
app.secret_key = os.environ["FLASK_SECRET"]
app.config.update(SESSION_COOKIE_HTTPONLY=True, SESSION_COOKIE_SAMESITE="Lax")
cipher = Fernet(os.environ["MFA_KEY"].encode("ascii"))

REQUIREMENTS = {"export.create": 2, "admin.grant": 3}
CHALLENGE_TTL = 300
ENCRYPTED_KEYS = {}  # synthetic user_id -> Fernet token, populated in step 2
```

Expected result: imports succeed and both environment variables are present. Missing values cause a startup failure.

## Test Identities

| Identity | Purpose | Notes |
|---|---|---|
| `ada.lovelace@example.test` | Normal step-up | Has an active TOTP credential |
| `grace.hopper@example.test` | High-assurance action | Used to show AAL3 denial |
| `alan.turing@example.test` | Challenge misuse | Used to test cross-action rejection |

## Step-by-Step Procedure

1. Create a simulated login endpoint that sets `session["user_id"]` and `session["aal"]` to one.
2. Enroll a TOTP credential using [[TOTP-Enrollment-Lab]] and store the ciphertext for each synthetic user.
3. Add a before-request handler that reads `REQUIREMENTS` by endpoint name and compares it with the session AAL and timestamp.
4. Confirm that a request to the export endpoint returns HTTP 428.
5. Call the begin endpoint with the action name and confirm a challenge is stored.
6. Submit a code from the authenticator application to the confirm endpoint.
7. Confirm the session AAL becomes two and the session identifier changes.
8. Retry the export endpoint and confirm it succeeds.
9. Confirm that a challenge created for `export.create` cannot complete `admin.grant`.
10. Confirm that an expired challenge is rejected.
11. Discuss why an AAL3 action requires a device-bound key rather than TOTP.

The step-up flow is shown below.

```mermaid
flowchart TD
  R["Sensitive action requested"] --> P["Policy compares required and achieved AAL"]
  P --> OK["Sufficient: action proceeds"]
  P --> LOW["Insufficient: 428 response"]
  LOW --> C["Create challenge bound to action"]
  C --> U["User submits fresh proof"]
  U --> V["Verify proof and challenge"]
  V --> BAD["Failure: deny"]
  V --> GOOD["Success: rotate session and raise AAL"]
  GOOD --> A["Retry action"]
```

Explain the diagram before coding. The action is not performed on the first request. The client must complete the challenge and retry.

## Commands and Code

Policy enforcement:

```python
AAL_TIMEOUTS = {1: 30 * 24 * 3600, 2: 24 * 3600, 3: 12 * 3600}

@app.before_request
def enforce():
    required = REQUIREMENTS.get(request.endpoint)
    if required is None:
        return None
    if not session.get("user_id"):
        return jsonify({"error": "authentication required"}), 401
    achieved = int(session.get("aal", 1))
    last = float(session.get("last_reauth", 0))
    if achieved < required or (time.time() - last) > AAL_TIMEOUTS[achieved]:
        return jsonify({"error": "step up required"}), 428
    return None

@app.post("/export/create")
def create_export():
    return jsonify({"status": "queued"})

@app.post("/admin/grant")
def admin_grant():
    return jsonify({"status": "granted"})
```

Challenge endpoints:

```python
@app.post("/step-up/begin")
def begin():
    action = request.form["action"]
    session["challenge"] = {
        "nonce": secrets.token_urlsafe(24),
        "action": action,
        "expires": time.time() + CHALLENGE_TTL,
    }
    return jsonify({"step_up_required": True}), 428

@app.post("/step-up/confirm")
def confirm():
    state = session.get("challenge")
    if not state or state["action"] != request.form["action"]:
        return jsonify({"error": "invalid challenge"}), 400
    if time.time() > state["expires"]:
        return jsonify({"error": "expired challenge"}), 400
    blob = ENCRYPTED_KEYS[session["user_id"]]
    secret = cipher.decrypt(blob.encode("ascii")).decode("ascii")
    if not pyotp.TOTP(secret).verify(request.form["code"], valid_window=1):
        return jsonify({"error": "invalid code"}), 401
    user_id = session["user_id"]
    session.clear()
    session["user_id"] = user_id
    session["aal"] = 2
    session["last_reauth"] = time.time()
    return jsonify({"status": "assurance raised"})
```

Explanation: the before-request handler enforces the policy for named endpoints. The challenge stores an action, so a challenge for one endpoint cannot complete another. `session.clear()` rebuilds the session and rotates its contents. Expected output format is JSON with HTTP 428 for step-up.

Error handling: deny on missing fields, expired challenges, and wrong codes. Security considerations: keep the challenge server-side, require HTTPS, and never log codes. Limitations: the lab omits replay consumption for the TOTP code and a real WebAuthn step-up.

Django variant:

```python
@otp_required
def confirm_step_up(request):
    state = request.session.get("challenge")
    if not state or state["action"] != request.POST["action"]:
        return JsonResponse({"error": "invalid challenge"}, status=400)
    request.session.cycle_key()
    request.session["aal"] = 2
    return JsonResponse({"status": "assurance raised"})
```

Explanation: `django-otp` supplies the `@otp_required` decorator and Django supplies `cycle_key()`. Expected output is JSON.

## Expected Results

The learner observes the following.

- A request to `export.create` from an AAL1 session returns 428.
- The begin endpoint stores a challenge with a nonce, action, and expiry.
- A valid code raises the session AAL to two and changes the session contents.
- The retried export request succeeds.
- A challenge for `export.create` fails when submitted for `admin.grant`.
- An expired challenge fails.
- An AAL2 session cannot satisfy the AAL3 requirement for `admin.grant`.
- No code or challenge nonce appears in logs.

Illustrative response shape:

```json
{"status": "assurance raised"}
```

This output is illustrative and `NOT_TESTED`. No code was executed for this note.

## Technical Explanation

Step-up is a policy decision enforced at the verifier. The session carries an achieved AAL and a timestamp. The policy table carries the requirement. Comparing them produces a deterministic decision.

Binding the challenge to the action prevents a subtle attack. Without the action field, a user could obtain a challenge through a low-value endpoint and use it to satisfy a high-value one. The nonce ensures freshness, and the expiry bounds the window.

Session rotation prevents fixation. An attacker who fixes a session identifier before the user steps up would otherwise share the upgraded session. Clearing and rebuilding the session removes that risk.

TOTP step-up is not phishing resistant. A real-time proxy can relay the challenge and the code. For AAL3 actions the verifier should require a WebAuthn assertion with user verification and validate origin, RP ID hash, challenge, signature, and flags as described in [[05-Phishing-Resistance]].

## Extended Technical Background for the Lab

Step-up is a small protocol with strict binding requirements. The lab stores a challenge with an action name, a random nonce, and an expiry in server-side session state. The confirm endpoint checks all three before accepting proof. A challenge obtained for one action cannot complete another, and an expired challenge is refused.

The before-request handler is the enforcement point. It reads the endpoint name and consults a policy table. This is more precise than path matching because a named endpoint has a stable identity. A missing policy entry is dangerous; a production service should fail closed for any endpoint inside a protected namespace. [[29-MFA-Middleware]] explains the design.

Session rotation is a critical step. The lab clears the Flask session and rebuilds it with the user identifier, AAL, and timestamp. Without this, an attacker who fixed the session identifier before the user stepped up would share the upgraded session. Django provides `cycle_key()` for the same purpose.

The lab uses TOTP for the proof, which is sufficient to demonstrate binding but not suitable for high-value production actions. TOTP is phishable because the code can be relayed. A production step-up for an AAL3 action should use WebAuthn with user verification and validate origin, RP ID, challenge, signature, flags, and counter. [[05-Phishing-Resistance]] covers the validation set.

Risk signals may trigger step-up but are not factors. A new device or unusual location raises a requirement; the user still satisfies it with an authenticator. NIST states that fraud indicators do not change the AAL by themselves. Store the signal and its evaluation time so a support agent can explain a challenge.

For additional practice, add a second challenge endpoint that uses a deterministic test credential and assert that two concurrent confirm requests produce only one upgrade. Then add a rule that a challenge issued more than five minutes ago is rejected even if the proof is otherwise valid. Finally, add an audit record for every denial with the required and achieved AAL but without the nonce.

## Further Lab Exercises

Exercise A implements challenge binding to the session. Copy a challenge from one synthetic session into another and assert that confirmation fails. This demonstrates that a challenge is not a bearer token.

Exercise B implements concurrency. Send two confirm requests with the same code at the same time and assert that only one raises the session AAL. Use a conditional update or a transaction to consume the challenge once.

Exercise C implements a WebAuthn step-up with a maintained library. Register a device-bound credential for a synthetic identity and use its assertion as the proof. Assert that a response with the wrong origin is rejected and that a reused challenge fails.

Exercise D implements risk-triggered step-up. Add a rule that a login from a new device raises the requirement for the export endpoint. Store the signal value and evaluation time. Assert that the denial message names the action but not the secret.

Exercise E implements audit records. Write an event for every challenge with the required and achieved AAL, outcome, and reason. Assert that no nonce or code appears in the log. These exercises extend the lab from a demonstration into a tested policy component.

## Final Lab Validation Note

Finish by running the complete assertion list and recording results as pass or fail with the synthetic identity used. Include the 428 response, challenge binding, expiry, reuse rejection, session rotation, AAL3 denial with a TOTP credential, wrong-origin rejection in the WebAuthn extension, and a log scan for nonces. Do not record actual challenge values.

If a low-AAL request succeeds, check the before-request handler order and the policy table entry. If cross-action reuse succeeds, check the action comparison. If the session AAL does not persist, confirm that the Flask secret is stable and that the rebuilt session contains the updated fields. These checks cover the most common errors.

## Additional Discussion Questions for the Lab

Discuss why the challenge stores the action name. Discuss why the session is rebuilt after success. Discuss why a TOTP proof is not suitable for an AAL3 action. Discuss which validation checks a WebAuthn assertion requires and what happens if origin validation is skipped.

Connect each answer to a specific line in the lab code or to a requirement in NIST SP 800-63B. Record answers in the lab report without including synthetic challenge values or codes.

## Closing Reflection

Write a short reflection on why the challenge must be bound to the action. Without that binding, a user could obtain a challenge through a harmless endpoint and use it for a privileged one. The lab stores the action name and compares it on confirmation. Record how this differs from simply checking that a code is valid.

## Final Note

Keep the synthetic challenge values only for the duration of the exercise. Never paste a real assertion into a lab report. The discipline of handling test secrets correctly carries over to production work.

## Final Check

Confirm that every assertion in the verification list was recorded with the synthetic identity used and a pass or fail result. Do not report success for an assertion that was not run.
## Verification

Verify the lab with these checks.

1. Confirm an AAL1 request to a protected endpoint returns 428.
2. Confirm the challenge contains a nonce, action, and expiry.
3. Confirm a valid code raises AAL to two.
4. Confirm the session identifier or contents change on success.
5. Confirm cross-action challenge reuse fails.
6. Confirm an expired challenge fails.
7. Confirm an AAL2 session cannot perform an AAL3 action.
8. Confirm no secret appears in logs.
9. Confirm the action is not performed before verification succeeds.

Record each result as pass or fail with the synthetic identity used.

## Troubleshooting

Every protected request returns 428. Confirm the simulated login sets `aal` and `last_reauth`.

The code is rejected. Confirm the authenticator and verifier share the same key and parameters.

Cross-action reuse succeeds. Confirm the comparison `state["action"] != request.form["action"]` is present.

The session AAL does not persist. Confirm the session is server-side and that the secret key is stable.

Expired challenges still work. Confirm the timestamp comparison uses `time.time()` and the configured TTL.

## Security Considerations

Use synthetic identities only. Do not test against systems you do not own or have permission to assess.

The lab omits a durable challenge store, a real WebAuthn step-up, throttling, audit logging, and notification. Add them before production use. Do not log codes or nonces.

Statement of verification: all code in this lab is `NOT_TESTED`. No commands were executed and no output was captured for this note.

## Cleanup

Stop the server, delete the project directory, clear the environment variables, and remove synthetic credentials from the authenticator application.

```bash
deactivate
rm -rf step-up-lab
unset FLASK_SECRET MFA_KEY
```

## Review Questions

1. Why must the challenge be bound to the action?
2. Why does the session identifier change after step-up?
3. Why is the action not performed on the first request?
4. Why is TOTP unsuitable for AAL3 step-up?
5. What does a risk signal do in a step-up decision?
6. Which validation checks does a WebAuthn assertion require?
7. What production components are missing from this lab?

## References

- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.
- [Django documentation: Sessions](https://docs.djangoproject.com/en/stable/topics/http/sessions/) — Django Software Foundation. Accessed 2026-11-27.
- [django-otp documentation](https://django-otp.readthedocs.io/) — django-otp contributors. Accessed 2026-11-27.
- [Flask documentation: before_request](https://flask.palletsprojects.com/en/stable/api/#flask.Flask.before_request) — Pallets. Accessed 2026-11-27.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
