---
title: OTP Verification Lab
module: Identity and Access Management
category: Labs
difficulty: Advanced
tags:
  - mfa
  - otp
  - verification
  - lab
  - replay
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# OTP Verification Lab

> [!info]+ Key idea
>
> This lab builds a verifier that checks a time window, consumes each code once, and throttles failures. It shows that one-time behaviour comes from verifier state, not from the algorithm.

## Lab Title

OTP Verification Lab: implementing drift windows, replay prevention, and throttling with maintained libraries.

## Objective

By the end of this lab the learner can:

1. Verify a TOTP code across a narrow window of time steps.
2. Record consumed codes so a valid value cannot be reused.
3. Apply a failed-attempt throttle that survives new login sessions.
4. Explain why constant-time comparison matters.
5. Distinguish a wrong code, an expired code, and a replayed code in logs while returning a generic client error.

The lab assumes enrollment is already implemented as in [[TOTP-Enrollment-Lab]].

## Difficulty

Advanced. The learner needs Python experience and familiarity with database transactions. No cryptography implementation is required.

## Estimated Duration

90 to 120 minutes.

## Prerequisites

The learner should understand:

- TOTP generation and time steps in [[15-TOTP-Algorithm-and-Time-Steps]].
- Drift and verification windows in [[17-Dynamic-Truncation-and-Verification-Windows]].
- Replay prevention in [[18-OTP-Replay-Prevention]].
- NIST rate-limiting requirements in [[04-Authentication-Assurance-Levels]].

Use an isolated environment. Do not connect this lab to a live service.

## Environment

Local Python 3.11 or newer environment with SQLite. The lab uses synthetic identities in the `.test` domain. All output is labelled illustrative and `NOT_TESTED` because nothing is executed for this note.

## Required Tools

- Python 3.11 or newer with `pip`.
- Flask 3.x.
- `pyotp` and `cryptography`.
- A local authenticator application to generate codes.

Installation:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install Flask pyotp cryptography
```

## Setup Instructions

Create a project directory and initialise the shared state. Use environment variables for the Fernet key, never a hardcoded value.

```bash
mkdir otp-verification-lab
cd otp-verification-lab
export MFA_KEY="$(python3 -c 'from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())')"
```

Create `verify_app.py` with configuration and in-memory stores:

```python
import hashlib
import os
import time
from flask import Flask, jsonify, request, session
from cryptography.fernet import Fernet
import pyotp

app = Flask(__name__)
app.secret_key = os.environ.get("LAB_SECRET", "lab-only-not-production")
cipher = Fernet(os.environ["MFA_KEY"].encode("ascii"))

ENCRYPTED_KEYS = {}     # user_id -> Fernet token
FAILED = {}             # user_id -> count
CONSUMED = set()        # (user_id, step) markers
MAX_FAILURES = 5
```

Expected result: imports succeed and `MFA_KEY` is present. If the key is missing the application fails closed.

## Test Identities

| Identity | Purpose | Notes |
|---|---|---|
| `ada.lovelace@example.test` | Normal verification | One active credential |
| `grace.hopper@example.test` | Drift tests | Used for adjacent-step cases |
| `alan.turing@example.test` | Throttle tests | Used for failure counter cases |

All identities are synthetic. No real personal data appears.

## Step-by-Step Procedure

1. Enroll each synthetic identity using the pattern from [[TOTP-Enrollment-Lab]] and store the Fernet token in `ENCRYPTED_KEYS`.
2. Add a login helper that sets `session["user_id"]` and a simulated primary AAL.
3. Implement a function that returns the current time step from `pyotp`.
4. Implement a verification loop over three steps: previous, current, and next.
5. Use `pyotp.utils.strings_equal` for constant-time comparison.
6. On a match, check `CONSUMED` for the credential and step marker.
7. On first use, add the marker and set the session AAL to two.
8. On failure, increment `FAILED` for the user and return a generic error.
9. Confirm that the failure counter is not reset by a new session.
10. Confirm that a code accepted once is rejected on a second attempt.

The verification flow is shown below.

```mermaid
flowchart TD
  S["Code submitted with session"] --> T["Check failed attempt counter"]
  T --> OK["Counter below limit"]
  T --> LOCK["Counter exhausted: deny"]
  OK --> D["Decrypt stored key"]
  D --> N["Compute codes for previous, current, next step"]
  N --> M["Constant time comparison"]
  M --> GOOD["Match found"]
  M --> BAD["No match: increment counter"]
  GOOD --> R["Check consumed marker for step"]
  R --> USED["Already used: deny and alert"]
  R --> FRESH["Not used: add marker"]
  FRESH --> A["Raise session AAL and accept"]
```

Explain the diagram before coding. The two rejections mean different things: a wrong code fails comparison, while a replayed code passes comparison but fails the consumed check.

## Commands and Code

Verification function:

```python
def verify_code(user_id: str, submitted: str) -> int | None:
    if FAILED.get(user_id, 0) >= MAX_FAILURES:
        return None
    blob = ENCRYPTED_KEYS.get(user_id)
    if not blob:
        return None
    secret = cipher.decrypt(blob.encode("ascii")).decode("ascii")
    totp = pyotp.TOTP(secret, digits=6, interval=30, digest=hashlib.sha1)
    current = totp.timestep()
    for step in (current - 1, current, current + 1):
        if pyotp.utils.strings_equal(totp.at(step), submitted):
            marker = (user_id, step)
            if marker in CONSUMED:
                return None
            CONSUMED.add(marker)
            FAILED[user_id] = 0
            return step
    FAILED[user_id] = FAILED.get(user_id, 0) + 1
    return None
```

Endpoint:

```python
@app.post("/mfa/verify")
def mfa_verify():
    user_id = session.get("user_id")
    if not user_id:
        return jsonify({"error": "authentication required"}), 401
    result = verify_code(user_id, request.form["code"])
    if result is None:
        return jsonify({"error": "invalid code"}), 401
    session["aal"] = 2
    return jsonify({"status": "verified"})
```

Explanation: `pyotp.utils.strings_equal` avoids timing leaks. `CONSUMED` enforces single use per user and step. `FAILED` persists across sessions because it lives outside the session object. Expected output format is a JSON status or error.

Error handling: return the same generic error for wrong, expired, and replayed codes. Log the specific reason server-side. Security considerations: `CONSUMED` must be durable and shared across instances in production. Limitations: the in-memory sets are suitable only for the lab.

## Expected Results

The learner observes the following.

- A code from the current step verifies and raises the session AAL.
- A code generated in the previous step verifies within the window.
- A code two steps old fails.
- The same code fails on a second submission.
- After five wrong codes, further attempts are refused until the lab counter is reset manually.
- Starting a new session does not clear the failure counter.
- The log contains reason codes but no submitted values.

Illustrative response shape:

```json
{"status": "verified"}
```

This output is illustrative and `NOT_TESTED`. No code was executed for this note.

## Technical Explanation

TOTP verification is deterministic. The verifier computes the same code the authenticator computed, using the same key, digest, digits, and period. Drift means the two sides may disagree about the current step, so the verifier checks neighbours.

Replay prevention is separate from code correctness. A replayed code is cryptographically valid; it is rejected only because the verifier remembers the step. That memory is the `CONSUMED` set. A production system replaces it with a database table with a unique constraint and an atomic write, as described in [[18-OTP-Replay-Prevention]].

Throttling limits guessing. Six decimal digits give about one chance in a million per candidate. Three candidates and five attempts give roughly fifteen chances in a million. That is acceptable only because failures are limited. NIST requires throttling when output is shorter than 64 bits.

Constant-time comparison prevents an attacker from learning how many characters matched by measuring response time. The library helper handles it.

## Extended Technical Background for the Lab

The verification lab isolates the decision logic from code generation. `pyotp` produces candidate codes; the application decides whether to accept one. That separation is deliberate. The library implements the algorithm correctly, but it cannot know the account's throttle state, credential status, or replay history. Those are application responsibilities.

The in-memory structures in the lab stand in for shared durable state. `CONSUMED` is a set of credential and step markers. In production it becomes a database table with a unique constraint. `FAILED` is a counter per account. In production it becomes a row in a shared store with atomic increments. A per-process cache would allow parallel requests to different instances to succeed with the same code.

The order of checks matters for both security and performance. Throttling is checked first because it is cheap and stops an attacker before cryptographic work. Status is checked before computing codes so a suspended credential cannot be used. Comparison uses a constant-time helper. Replay is checked only after a match, because a wrong code cannot be a replay.

Returning a generic error is a deliberate design choice. A wrong code, an expired code, a suspended credential, and a replayed code all produce the same client response. The log carries the reason. This prevents an attacker from using error differences as an oracle while still giving defenders useful telemetry.

NIST requires single use and throttling for OTP verifiers. RFC 6238 defines the code generation. The lab implements the NIST requirements at the application layer. At AAL2, single-use TOTP supplies replay resistance but not phishing resistance, because a real-time proxy can relay the code. [[22-Real-Time-Phishing-Proxies]] explains the attack.

For additional practice, replace `CONSUMED` with a SQLite table with a unique constraint on user and step. Wrap the insert and session update in one transaction. Assert that two concurrent calls produce exactly one success. Then add a cleanup job that removes markers older than ten minutes and assert that a code cannot be replayed after cleanup because its time step is no longer in the window.

Add a second exercise for parameter storage. Store digest, digits, and period with the synthetic credential and pass them explicitly to `pyotp.TOTP`. Change the library default to a conflicting value and assert that verification still succeeds because the stored parameters win. This catches a common migration bug.

## Further Lab Exercises

Exercise A adds a database replay store. Create a table with columns for user, step, and acceptance time, and a unique constraint on user and step. Replace the `CONSUMED` set with an insert into this table. Wrap the insert and session update in one transaction. Assert that two parallel submissions produce exactly one success. Then restart the application and confirm that a consumed code is still rejected.

Exercise B adds durable throttling. Replace `FAILED` with a table row per user. Use an atomic increment and assert that a new session does not reset the count. Add a per-source counter and assert that attempts from different addresses are limited.

Exercise C parameterises the algorithm. Store digest, digits, and period with each synthetic credential and pass them to `pyotp.TOTP`. Change the library default to a conflicting value and confirm that stored parameters win. This exercise catches a common migration failure.

Exercise D adds reason-code logging. Replace the single error response with internal codes for no session, no credential, throttled, no match, and replay. Map all of them to the same client response. Search the log to confirm that the reason is present and the submitted code is absent.

Each exercise should be recorded with the synthetic identity, the assertion, and the result. Do not record real codes or secrets. All work stays in the isolated lab.

## Final Lab Validation Note

Finish by running the complete assertion list and recording results as pass or fail with the synthetic identity used. Include the current-step success, adjacent-step success, two-step failure, consumed-code rejection, throttling lockout, counter persistence across sessions, generic client errors, and a log scan for secrets. Do not record actual code values in the report.

If any assertion fails, identify whether the cause is parameter mismatch, state handling, or comparison logic. Parameter mismatches usually produce consistent failures for all codes. State handling failures produce intermittent success on a value that should be consumed. Comparison failures are rare with a maintained library but appear when a custom equality check replaces the helper.

## Additional Discussion Questions for the Lab

Discuss why the verifier checks status before computing codes. Discuss why throttling is checked before decryption. Discuss why a replay event deserves an alert while a wrong code does not. Discuss how the design would change if the service used HOTP instead of TOTP, particularly around counter persistence and look-ahead windows.

Each discussion should reference a specific line in the lab code. The goal is to connect the abstract NIST requirements to the concrete decisions in the verifier. Record answers in the lab report without including synthetic code values.

## Closing Reflection

Write a short reflection on the difference between a correct code and an acceptable code. A correct code passes HMAC and truncation. An acceptable code also passes status, throttle, window, and replay checks. The lab implements both layers. This distinction explains why a cryptographically sound algorithm is not a complete verifier.

## Verification

Verify the lab with these checks.

1. Confirm a current-step code succeeds once.
2. Confirm a previous-step code succeeds once.
3. Confirm a code two steps away fails.
4. Confirm a consumed code fails on reuse.
5. Confirm five failures lock the user out.
6. Confirm a new session does not reset `FAILED`.
7. Confirm `CONSUMED` contains a tuple for the accepted user and step.
8. Confirm no submitted code appears in any log.
9. Confirm a request without a session receives 401.

Record each result as pass or fail with the synthetic identity used.

## Troubleshooting

Every code fails. Check that the authenticator uses SHA-1, six digits, and a 30-second period. Confirm the device clock and the lab clock agree.

A previous-step code fails. The loop must include `current - 1`. Confirm the library's `timestep()` method is available in the installed version.

A consumed code succeeds. The marker check must happen before `FAILED` is reset. Confirm the marker tuple uses the user identifier and step.

The throttle resets unexpectedly. `FAILED` must live outside the Flask session object.

Fernet decryption fails. Confirm `MFA_KEY` matches the value used during enrollment.

## Security Considerations

Use synthetic identities only. Do not test against accounts you do not own or have permission to assess.

The lab omits a durable replay store, distributed throttling, and notification. Those are required before real use. The in-memory structures are not shared across processes and must not be treated as production patterns.

Do not log codes, expected values, or decrypted keys. Return generic errors to clients.

Statement of verification: all code in this lab is `NOT_TESTED`. No commands were executed and no output was captured for this note.

## Cleanup

Stop the server, delete the project directory, clear the `MFA_KEY` environment variable, and remove the synthetic credentials from the test authenticator application.

```bash
deactivate
rm -rf otp-verification-lab
unset MFA_KEY
```

## Review Questions

1. Why is a replayed code cryptographically valid but rejected?
2. What is the effect of checking three steps on guessing probability?
3. Why must the failure counter survive a new session?
4. What does constant-time comparison prevent?
5. Why do clients receive a generic error for all failure types?
6. What production component replaces the in-memory `CONSUMED` set?
7. Which NIST requirements does this lab implement?

## References

- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [RFC 6238: TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-27.
- [RFC 4226: HOTP: An HMAC-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc4226) — IETF. Accessed 2026-11-27.
- [pyotp documentation](https://pyauth.github.io/pyotp/) — PyOTP contributors. Accessed 2026-11-27.
- [Django documentation: Transactions](https://docs.djangoproject.com/en/stable/topics/db/transactions/) — Django Software Foundation. Accessed 2026-11-27.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
