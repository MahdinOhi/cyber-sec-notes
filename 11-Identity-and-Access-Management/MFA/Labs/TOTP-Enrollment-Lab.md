---
title: TOTP Enrollment Lab
module: Identity and Access Management
category: Labs
difficulty: Intermediate
tags:
  - mfa
  - totp
  - lab
  - enrollment
  - django
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# TOTP Enrollment Lab

> [!info]+ Key idea
>
> This lab builds a TOTP enrollment flow in an isolated environment. The credential stays pending until the user proves possession, and the stored key is ciphertext rather than plaintext.

## Lab Title

TOTP Enrollment Lab: building and testing a proof-of-possession enrollment flow with a maintained library.

## Objective

By the end of this lab the learner can:

1. Generate a TOTP shared key with an approved random source.
2. Build an `otpauth://` provisioning URI and render it as a QR code.
3. Keep a credential in a pending state until the user submits a valid code.
4. Store the key encrypted at rest and confirm that no plaintext appears in the database.
5. Log the binding event and explain why notification matters.

The lab does not implement recovery, throttling, or replay prevention. Those are covered in [[27-TOTP-Verification]] and [[28-Recovery-Codes]].

## Difficulty

Intermediate. The learner needs basic Python and Flask or Django experience. No prior TOTP implementation experience is required.

## Estimated Duration

90 to 120 minutes, including setup, implementation, verification, and cleanup.

## Prerequisites

Before starting, the learner should understand:

- The role of a shared secret in TOTP, as described in [[07-TOTP]].
- The factor independence rule in [[02-Factor-Independence]].
- The difference between encoding and encryption.
- Basic HTTPS concepts and why a protected channel is required.

The learner must use an isolated development environment. Do not connect the lab to a production identity store.

## Environment

Use a local virtual machine or a container with Python 3.11 or newer. The lab uses the reserved `.test` domain and the address `https://iam.example.test` only as a conceptual label; a local HTTP development server is acceptable for the code exercise, but all examples are marked `NOT_TESTED` because nothing is executed for this note.

Operating system: Ubuntu 24.04 or Windows 11 with Python installed. Database: SQLite for simplicity. Browser: any current Chrome-family browser with an authenticator application or an extension that can scan QR codes.

No real phone number, real email address, or real credential appears in this lab.

## Required Tools

- Python 3.11 or newer.
- `pip` and a virtual environment.
- Flask 3.x or Django 5.x. Choose one; the main procedure uses Flask.
- `pyotp` for key generation and code verification.
- `qrcode` and Pillow for image generation.
- `cryptography` for Fernet encryption.
- A local authenticator application for scanning the QR code.

Installation:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install Flask pyotp qrcode Pillow cryptography
```

## Setup Instructions

Create a project directory and a minimal Flask application. Set the two required keys from environment variables. In a real deployment these values come from a managed secret service; the environment variable is used here only to keep the lab self-contained.

```bash
mkdir totp-enrollment-lab
cd totp-enrollment-lab
export FLASK_SECRET="$(python3 -c 'import secrets; print(secrets.token_urlsafe(32))')"
export MFA_KEY="$(python3 -c 'from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())')"
```

Create `app.py` with the imports and configuration:

```python
import io
import os
import secrets
from flask import Flask, jsonify, request, session
from cryptography.fernet import Fernet
import pyotp
import qrcode

app = Flask(__name__)
app.secret_key = os.environ["FLASK_SECRET"]
app.config.update(
    SESSION_COOKIE_HTTPONLY=True,
    SESSION_COOKIE_SAMESITE="Lax",
)
cipher = Fernet(os.environ["MFA_KEY"].encode("ascii"))

# In-memory lab store. Replace with a database in a real deployment.
USERS = {}
```

Expected result: the module imports without error and the two keys are present in the environment. If a key is missing, startup fails closed, which is the desired behaviour.

## Test Identities

Use only these synthetic identities. They use the reserved `.test` top-level domain.

| Identity | Purpose | Notes |
|---|---|---|
| `ada.lovelace@example.test` | Primary enrollment user | Starts with no credential |
| `grace.hopper@example.test` | Second user | Tests isolation between accounts |
| `lab-admin@example.test` | Administrator | Used only for policy discussion |

No password value is recorded in this lab. A real laboratory would use a test password from a local fixture, never a production credential.

## Step-by-Step Procedure

Follow these steps in order.

1. Start the application with `flask --app app run --debug` in the lab environment.
2. Create a login helper that sets `session["user_id"]` and `session["aal"]` for the synthetic user. Do not implement a real password system for this lab.
3. Add an enrollment start endpoint that refuses requests when the session AAL is below two.
4. Generate a 160-bit key with `pyotp.random_base32(length=32)`.
5. Encrypt the key with Fernet and place the ciphertext in server-side session state as `pending_key`.
6. Build the provisioning URI with `provisioning_uri` and include the issuer name `Lab IAM`.
7. Add a QR endpoint that regenerates the URI from the encrypted pending key and returns PNG bytes with a `Cache-Control: no-store` header.
8. Scan the image with the authenticator application, or copy the manual key from a JSON response.
9. Add a confirmation endpoint that decrypts the key, verifies a submitted code with `valid_window=1`, and only then writes the ciphertext into the user record.
10. Confirm that a wrong code leaves the credential pending.
11. After success, inspect the user record and verify that it contains ciphertext and no plaintext Base32 string.
12. Add a state field with values `pending` and `active`, mirroring [[31-MFA-Status-Management]].

The enrollment flow is shown below.

```mermaid
flowchart TD
  S["Lab user signs in with synthetic identity"] --> A["Policy checks session AAL"]
  A --> G["Generate 160 bit key"]
  G --> Q["QR code shown once"]
  Q --> P["User reads code from authenticator"]
  P --> C["Submit code to confirmation endpoint"]
  C --> V["Recompute expected code"]
  V --> OK["Match: store ciphertext and mark active"]
  V --> BAD["No match: keep credential pending"]
```

Explain the diagram before moving on. The important point is that the credential moves to active only after proof. A pending credential never authenticates.

## Commands and Code

The enrollment endpoints are shown below. They are illustrative and `NOT_TESTED`.

```python
@app.post("/lab/login")
def lab_login():
    session["user_id"] = request.form["user_id"]
    session["aal"] = 2  # Simulated for the lab only
    return jsonify({"status": "signed in"})

@app.post("/mfa/enroll/begin")
def enroll_begin():
    if session.get("aal", 1) < 2:
        return jsonify({"error": "step up required"}), 428
    user_id = session["user_id"]
    secret = pyotp.random_base32(length=32)
    blob = cipher.encrypt(secret.encode("ascii")).decode("ascii")
    session["pending_key"] = blob
    uri = pyotp.TOTP(secret).provisioning_uri(
        name=user_id, issuer_name="Lab IAM"
    )
    return jsonify({"config_url": uri})

@app.get("/mfa/qr")
def mfa_qr():
    blob = session.get("pending_key")
    if not blob:
        return jsonify({"error": "no pending enrollment"}), 400
    secret = cipher.decrypt(blob.encode("ascii")).decode("ascii")
    uri = pyotp.TOTP(secret).provisioning_uri(
        name=session["user_id"], issuer_name="Lab IAM"
    )
    image = qrcode.make(uri)
    out = io.BytesIO()
    image.save(out, format="PNG")
    from flask import Response
    return Response(out.getvalue(), mimetype="image/png",
                    headers={"Cache-Control": "no-store"})
```

Confirmation endpoint:

```python
@app.post("/mfa/enroll/confirm")
def enroll_confirm():
    blob = session.get("pending_key")
    if not blob:
        return jsonify({"error": "no pending enrollment"}), 400
    secret = cipher.decrypt(blob.encode("ascii")).decode("ascii")
    if not pyotp.TOTP(secret).verify(request.form["code"], valid_window=1):
        return jsonify({"error": "invalid code"}), 400
    USERS[session["user_id"]] = {
        "key": blob,
        "status": "active",
    }
    session.pop("pending_key", None)
    return jsonify({"status": "active"})
```

Explanation of the code: `random_base32(length=32)` produces 160 bits. `Fernet.encrypt` produces authenticated ciphertext. `valid_window=1` checks one adjacent time step. The in-memory `USERS` map stands in for a database. Expected output format is JSON with `config_url` or `status`.

Error handling in the lab should return a generic error for a wrong code, refuse requests without a session, and remove pending state after too many failures. Security considerations: no plaintext key is written to the store, and the QR response is not cacheable. Limitations: the lab omits throttling, replay prevention, notification, and a real database.

## Expected Results

After completing the procedure, the learner observes the following.

- The provisioning URI begins with `otpauth://totp/` and includes `secret` and `issuer`.
- The QR image scans successfully in an authenticator application.
- A code from the current time step is accepted by the confirmation endpoint.
- A deliberately wrong code is rejected and the credential stays pending.
- The stored user record contains a Fernet token beginning with `gAAAAA`, not a Base32 key.
- The session no longer contains `pending_key` after success.

Illustrative output shape for a successful response:

```json
{"status": "active"}
```

This output is illustrative and `NOT_TESTED`. No code was executed for this note.

## Technical Explanation

The lab demonstrates two separate properties. First, the shared key is generated locally with an approved random source and is never derived from user data. Second, possession is proven before activation. Without the proof step, an attacker who reaches enrollment with a stolen session could bind a key they control.

Encryption at rest protects the stored copy. Fernet provides authenticated encryption, so tampering with the ciphertext is detected on decryption. The master key is separate from the application data store in a real deployment; the lab keeps it in an environment variable only for simplicity.

The `otpauth://` URI is a provisioning format, not a security mechanism. It carries the secret in plain text inside the QR image. That is why the image is generated on demand and marked no-store, and why the user is told not to screenshot it.

The drift window of one step covers modest clock error. A wider window would increase guessing exposure. [[16-Counter-Synchronization-and-Drift]] explains the trade-off.

## Extended Technical Background for the Lab

The enrollment flow demonstrates a general pattern that appears throughout identity systems: a privileged state change requires proof from the thing being enrolled. The same pattern appears when binding a WebAuthn credential, registering a push device, or adding a recovery contact. In each case the verifier generates or receives a secret, shows it once, and waits for the user to demonstrate possession before activating the record.

The pending state is the mechanism that makes this safe. A credential record that exists but cannot authenticate is harmless if an attacker creates it. A credential that becomes active immediately on creation is dangerous. The lab model with `pending_key` in session state and an `active` flag in the user record is a simplified version of the state machine in [[31-MFA-Status-Management]].

Encryption at rest deserves emphasis. A Base32 secret is not a password hash. A verifier must recover the original bytes to compute codes, so the stored form must be reversible. Authenticated encryption gives confidentiality and tamper detection. The master key belongs in a managed service; the lab uses an environment variable only because it runs in isolation.

The provisioning URI carries parameters that must be stored with the credential. Digest, digits, and period are not global configuration if the service supports mixed enrollments. A credential created with SHA-1 must continue to verify after the service adopts SHA-256 for new credentials. [[15-TOTP-Algorithm-and-Time-Steps]] explains why.

Clock correctness is a practical support issue. A user whose phone clock is wrong will see codes that the verifier rejects. The remedy is to correct the clock, not to widen the window for all users. Include this in the troubleshooting guidance given to support staff.

Notification closes the loop. After a binding, the subscriber receives a message through a verified channel. A user who did not start enrollment now has a way to report it. NIST requires notification after recovery and treats binding as a privileged event. In a production system the notification would include the time and a way to report an unauthorised event.

For additional practice, extend the lab with a pending credential expiry. Give pending state a timestamp and discard it after ten minutes. Assert that an expired pending key cannot be confirmed. Then add a cap of one pending credential per user and assert that a second begin request replaces the first. These extensions exercise the lifecycle rules without adding new cryptographic code.

## Closing Reflection

Write a short reflection on what would break if the proof-of-possession step were removed. Consider an attacker who reaches enrollment with a stolen session. Without proof, that attacker binds a key the real user does not hold. The user is then locked out and the attacker has a durable credential. This thought experiment captures why the pending state exists.

## Verification

Verify the lab with the following checks.

1. Decode the QR image with a library or application and confirm the URI fields.
2. Confirm the secret is 32 Base32 characters.
3. Submit a code from the current step and confirm activation.
4. Submit the same code again through a separate verification endpoint from [[27-TOTP-Verification]] and confirm it is rejected by replay logic when that logic is added.
5. Search the in-memory store and logs for the plaintext Base32 string; the search must return nothing.
6. Confirm the response headers on the QR endpoint include `Cache-Control: no-store`.
7. Confirm an unauthenticated request to enrollment is refused.

Record results as pass or fail with the synthetic identity used. Do not record real codes.

## Troubleshooting

A code is always rejected. Check that the authenticator application and the verifier use the same secret, SHA-1 digest, six digits, and a 30-second period. Confirm the device clock is correct.

The QR image does not scan. Increase `box_size`, keep the border at four modules, and reduce the length of the label.

Fernet decryption raises an invalid token error. Confirm the same `MFA_KEY` is used in both processes and that the ciphertext was not modified.

The enrollment endpoint returns 428. The session AAL was not set by the simulated login. Set it to two in the lab helper.

The plaintext secret appears in a log. Remove debug printing of the `config_url` and restart the application.

## Security Considerations

This lab is defensive and uses synthetic identities only. Do not point it at a real identity provider. Do not use real phone numbers or real credentials.

Never store the shared key in plaintext. Never log the provisioning URI or the QR image. Do not embed the URI in a static page or a cacheable response.

The lab omits throttling and replay prevention. Adding them is a required next step before any real use. Recovery codes are not implemented here; see [[Recovery-Codes-Lab]].

Statement of verification: all code in this lab is `NOT_TESTED`. No commands were executed and no output was captured for this note.

## Cleanup

Stop the development server. Delete the virtual environment and the project directory. Clear environment variables from the shell session. Delete any QR images saved to disk and remove the synthetic authenticator credential from the test application. Confirm no synthetic secret remains in shell history or log files.

```bash
deactivate
rm -rf totp-enrollment-lab
unset FLASK_SECRET MFA_KEY
```

## Review Questions

1. Why must a credential remain pending until the user submits a code?
2. What does Fernet provide that Base32 encoding does not?
3. Why is the QR endpoint marked no-store?
4. What is the effect of `valid_window=1` on guessing probability?
5. Why is TOTP not phishing resistant even when enrollment is secure?
6. Which NIST requirements apply to the shared key and its storage?
7. What would change if the master key were lost?

## References

- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [RFC 6238: TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-27.
- [pyotp documentation](https://pyauth.github.io/pyotp/) — PyOTP contributors. Accessed 2026-11-27.
- [Key URI Format for Google Authenticator](https://github.com/google/google-authenticator/wiki/Key-Uri-Format) — Google. Accessed 2026-11-27.
- [cryptography documentation: Fernet](https://cryptography.io/en/latest/fernet/) — cryptography contributors. Accessed 2026-11-27.
- [Flask documentation: Sessions](https://flask.palletsprojects.com/en/stable/api/#sessions) — Pallets. Accessed 2026-11-27.
