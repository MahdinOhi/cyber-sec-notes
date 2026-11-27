---
title: Recovery Codes Lab
module: Identity and Access Management
category: Labs
difficulty: Advanced
tags:
  - mfa
  - recovery-codes
  - lab
  - argon2id
  - account-recovery
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Recovery Codes Lab

> [!info]+ Key idea
>
> This lab implements recovery codes with Argon2id hashes, single use, replacement, throttling, and notification. It shows how to recover an account without creating a weaker permanent path.

## Lab Title

Recovery Codes Lab: hashed, single-use recovery codes with atomic replacement and recovery notifications.

## Objective

By the end of this lab the learner can:

1. Generate recovery codes with at least 64 random bits.
2. Store only Argon2id hashes and confirm that plaintext never reaches the store.
3. Verify a submitted code with throttling.
4. Consume a code and issue a replacement in one atomic transaction.
5. Explain the NIST requirement for notification after recovery.
6. Describe the additional method required for recovery at AAL2.

## Difficulty

Advanced. The learner needs Python experience and basic database concepts.

## Estimated Duration

90 to 120 minutes.

## Prerequisites

The learner should understand:

- Recovery code requirements in [[28-Recovery-Codes]].
- Theft paths in [[23-Recovery-Code-Theft]].
- Enrollment and recovery weaknesses in [[24-Weak-Enrollment-and-Recovery]].
- NIST recovery rules in [[04-Authentication-Assurance-Levels]].

Use an isolated environment with synthetic identities.

## Environment

Local Python 3.11 or newer with SQLite. All identities are synthetic and use the reserved `.test` domain. All output is illustrative and `NOT_TESTED` because nothing is executed for this note.

## Required Tools

- Python 3.11 or newer with `pip`.
- Flask 3.x.
- `argon2-cffi` for Argon2id hashing.
- A local SQLite database.

Installation:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install Flask argon2-cffi
```

## Setup Instructions

Create the lab directory and initialise the database.

```bash
mkdir recovery-codes-lab
cd recovery-codes-lab
export LAB_SECRET="$(python3 -c 'import secrets; print(secrets.token_urlsafe(32))')"
```

Create `recovery_app.py` with configuration and a minimal model:

```python
import os
import secrets
import sqlite3
from flask import Flask, jsonify, request, session
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError

app = Flask(__name__)
app.secret_key = os.environ["LAB_SECRET"]
hasher = PasswordHasher()
ATTEMPTS = {}   # (user_id, method) -> consecutive failures
DB = "lab.db"

def db():
    conn = sqlite3.connect(DB)
    conn.row_factory = sqlite3.Row
    return conn

def init_db():
    with db() as conn:
        conn.execute("""
            CREATE TABLE IF NOT EXISTS recovery_code (
                id INTEGER PRIMARY KEY,
                user_id TEXT NOT NULL,
                code_hash TEXT NOT NULL,
                label TEXT NOT NULL,
                used_at TEXT
            )
        """)
init_db()
```

Expected result: the database file is created with one table. If `LAB_SECRET` is missing, startup fails closed.

## Test Identities

| Identity | Purpose | Notes |
|---|---|---|
| `ada.lovelace@example.test` | Normal recovery | Ten codes issued |
| `grace.hopper@example.test` | Replay test | Used code submitted twice |
| `alan.turing@example.test` | Throttle test | Wrong codes submitted repeatedly |

## Step-by-Step Procedure

1. Start the application locally.
2. Call the issuance endpoint for `ada.lovelace@example.test` and record the ten plaintext codes in a temporary variable. Do not write them to a file.
3. Inspect the database and confirm that only hash strings beginning with `$argon2id$` are stored.
4. Submit one code to the verification endpoint and confirm success.
5. Confirm that a replacement code exists and the used code has a timestamp.
6. Submit the used code again and confirm rejection.
7. For `alan.turing@example.test`, submit five wrong codes and confirm that further attempts are refused.
8. Add a second method check to represent the NIST AAL2 rule, such as a bound single-factor credential flag.
9. Confirm that recovery without the second method is denied.
10. Confirm that a notification event is recorded in the lab log.

The recovery flow is shown below.

```mermaid
flowchart TD
  U["User starts recovery without session"] --> M["Check policy for required methods"]
  M --> C["Submit recovery code"]
  C --> T["Throttle check"]
  T --> V["Argon2id verify"]
  V --> BAD["Wrong code: increment counter"]
  V --> USED["Used code: deny"]
  V --> GOOD["Unused code found"]
  GOOD --> X["Atomic transaction: mark used and add replacement"]
  X --> N["Record notification event"]
  N --> B["Bind new authenticator at required AAL"]
```

The diagram shows that code acceptance is only one step. Recovery finishes when a new authenticator is bound and the subscriber is notified.

## Commands and Code

Issuance:

```python
@app.post("/recovery/issue")
def issue():
    user_id = request.form["user_id"]
    codes = []
    with db() as conn:
        conn.execute("DELETE FROM recovery_code WHERE user_id = ? AND used_at IS NULL",
                     (user_id,))
        for index in range(10):
            code = secrets.token_urlsafe(18)
            conn.execute(
                "INSERT INTO recovery_code (user_id, code_hash, label) VALUES (?, ?, ?)",
                (user_id, hasher.hash(code), f"code-{index + 1:02d}"),
            )
            codes.append(code)
    return jsonify({"codes": codes})
```

Explanation: `token_urlsafe(18)` supplies more than 64 bits. Argon2id adds a salt and work factor. The plaintext list is returned once and never stored.

Verification and replacement:

```python
@app.post("/recovery/use")
def use():
    user_id = request.form["user_id"]
    submitted = request.form["code"]
    attempt_key = (user_id, "recovery")
    if ATTEMPTS.get(attempt_key, 0) >= 5:
        return jsonify({"error": "too many attempts"}), 429
    with db() as conn:
        rows = conn.execute(
            "SELECT * FROM recovery_code WHERE user_id = ? AND used_at IS NULL",
            (user_id,),
        ).fetchall()
        for row in rows:
            try:
                matched = hasher.verify(row["code_hash"], submitted)
            except VerifyMismatchError:
                continue
            if not matched:
                continue
            conn.execute("UPDATE recovery_code SET used_at = datetime('now') WHERE id = ?",
                         (row["id"],))
            replacement = secrets.token_urlsafe(18)
            conn.execute(
                "INSERT INTO recovery_code (user_id, code_hash, label) VALUES (?, ?, ?)",
                (user_id, hasher.hash(replacement), row["label"]),
            )
            ATTEMPTS[attempt_key] = 0
            return jsonify({"status": "recovered", "replacement": replacement})
    ATTEMPTS[attempt_key] = ATTEMPTS.get(attempt_key, 0) + 1
    return jsonify({"error": "invalid code"}), 401
```

Explanation: the `with db()` block commits the update and replacement together. Expected output is JSON with a replacement code or an error. Error handling: treat verification exceptions as failures. Security considerations: never log the submitted code and require a second method before creating a session. Limitations: the lab omits the second-method check code and real notification delivery.

## Expected Results

The learner observes the following.

- Ten codes are returned once by the issuance endpoint.
- The database contains ten `$argon2id$` strings and no plaintext.
- A valid code returns `recovered` and a replacement.
- The used code has a timestamp and the replacement has the same label.
- Reusing the old code returns an error.
- Five wrong codes produce HTTP 429 on subsequent attempts.
- A recovery without the second method is denied when the policy check is added.

Illustrative response shape:

```json
{"status": "recovered", "replacement": "EXAMPLE_REPLACEMENT"}
```

This output is illustrative and `NOT_TESTED`. No code was executed for this note.

## Technical Explanation

Argon2id is memory hard, which raises the cost of offline guessing if the database is stolen. Each hash includes its own salt and parameters, so no separate salt column is needed.

Single use is enforced by the `used_at` field. The update and replacement happen in one transaction, so a crash cannot leave the account with fewer codes. Throttling limits online guessing. NIST requires both hashing and throttling for saved recovery codes.

The replacement keeps the set size constant. It is returned once for the same reason the original set was shown once: anyone who sees it has a valid recovery code.

At AAL2, a saved code alone is not enough. NIST requires two codes from different methods, or one code plus a bound single-factor authenticator, or repeated identity proofing. The lab represents the second option with a flag. Every recovery event causes a notification, which is the subscriber's chance to detect abuse.

## Extended Technical Background for the Lab

Recovery codes are a different kind of secret from a TOTP key. They are presented by the user rather than recomputed by a device. That makes storage simpler and verification more sensitive to online guessing. The lab hashes each code with Argon2id and enforces a small failure limit.

Argon2id is memory hard. An attacker who steals the database must spend substantial resources to test each candidate code. A fast hash would offer little protection because the code space is small. RFC 9106 defines the function and the lab uses a maintained implementation through `argon2-cffi`.

The replacement step is the part most often forgotten. After a code is used, the set size must remain constant. The lab performs the update and the insert in one `with db()` block, which commits both. A crash between them would leave the account with one fewer code and eventually with none. [[18-OTP-Replay-Prevention]] describes the same atomicity rule for OTP markers.

At AAL2, one code is not sufficient. NIST requires two codes from different methods, or one code plus authentication with a bound single-factor authenticator, or repeated identity proofing. The lab asks the learner to add a second-method flag and deny recovery when it is absent. This is a policy control, not a cryptographic one, and it is where many real deployments fail.

Notification is mandatory after recovery and after code reissuance. The lab records a notification event rather than sending a real message. In production the message goes through a verified channel and includes a way to report the event. A subscriber who did not initiate recovery has a chance to respond.

Session invalidation is another step that is easy to omit. A session created before recovery may belong to an attacker. The lab asks for this as an exercise; a production flow must invalidate all sessions before creating a new one. [[24-Weak-Enrollment-and-Recovery]] covers the full workflow.

For additional practice, add a `used_at` cleanup job that removes used records after thirty days. Assert that audit labels remain available in a separate log even after the record is deleted. Then add a per-source throttle alongside the per-user counter and assert that distributed attempts are limited. These extensions exercise operational concerns without changing the hashing code.

## Further Lab Exercises

Exercise A implements the AAL2 second method. Add a boolean flag to each synthetic user representing a bound single-factor authenticator. Deny recovery when only a code is presented. Assert that a code plus the flag succeeds and that the flag alone fails. This enforces the NIST rule that one recovery code is not enough at AAL2.

Exercise B implements notification. Add a table of notification events with user, type, time, and channel. Assert that one event is written on successful recovery and one on code reissuance. Assert that no code value appears in the event record.

Exercise C implements session invalidation. Give each synthetic user two active session identifiers before recovery. On success, remove both and create one fresh session. Assert that the old identifiers no longer access a protected endpoint.

Exercise D implements retention. Add a cleanup job that deletes used code records older than thirty days. Keep an audit label in a separate table. Assert that a deleted code cannot be recovered and that the audit label remains.

Exercise E implements per-source throttling alongside the per-user counter. Send attempts from two source addresses and assert that the combined limit applies. These exercises cover the operational controls that the base lab simplifies.

## Final Lab Validation Note

Finish by running the complete assertion list and recording results as pass or fail with the synthetic identity used. Include entropy, hashed storage, one-time use, replacement, throttling, session invalidation, second-method enforcement, notification, and a log scan for plaintext codes. Do not record actual codes in the report.

If a code verifies twice, check the `used_at` filter and the transaction boundary. If the throttle resets, confirm that `ATTEMPTS` lives outside the request. If the replacement is missing, confirm that the insert is inside the same transaction as the update. These three failures cover most implementation mistakes.

## Additional Discussion Questions for the Lab

Discuss why Argon2id is preferred over a fast hash for a random code. Discuss why the replacement is created in the same transaction as the consumption. Discuss why notification is required after every recovery event. Discuss what changes when the account requires AAL2 and one code is not enough.

Connect each answer to a specific part of the lab code or to a NIST requirement. The goal is to understand why the workflow is deliberately inconvenient. Record answers in the lab report without including synthetic recovery codes.

## Closing Reflection

Write a short reflection on why recovery is deliberately slower than login. A code that restores an account in one step is a powerful credential. Requiring a second method at AAL2, invalidating sessions, and binding a new factor all add friction. That friction is the control. Record which step the learner found most surprising.

## Final Note

Keep the synthetic code list only for the duration of the exercise. Delete it from memory and from the shell history when the lab ends. This habit matters more than any single line of code.

## Verification

Verify the lab with these checks.

1. Confirm the issuance response contains ten codes.
2. Query the database and confirm no plaintext code appears.
3. Confirm each hash begins with `$argon2id$`.
4. Confirm one successful use marks the row and creates a replacement.
5. Confirm reuse of the old code fails.
6. Confirm five failures produce HTTP 429.
7. Confirm the throttle is not reset by a new request.
8. Confirm a notification event is recorded for every success.
9. Confirm the second-method check denies recovery when absent.

Record results as pass or fail with the synthetic identity used.

## Troubleshooting

Argon2 verification always fails. Confirm the submitted string is exactly the generated code, with no added whitespace.

The plaintext code appears in the database. Confirm the INSERT uses `hasher.hash(code)` and not `code`.

A used code still works. Confirm the query filters `used_at IS NULL` and the update commits.

The throttle resets. `ATTEMPTS` must live outside the request and session objects.

The replacement is missing. Confirm the INSERT is inside the same transaction as the UPDATE.

## Security Considerations

Use synthetic identities only. Do not store real recovery codes or real personal data.

The lab omits real notification delivery, a durable distributed throttle, and the full second-method policy. Add them before any production use. Do not log codes or replacements.

Statement of verification: all code in this lab is `NOT_TESTED`. No commands were executed and no output was captured for this note.

## Cleanup

Stop the server, delete `lab.db`, remove the project directory, and clear environment variables. Confirm no synthetic code remains in shell history or temporary files.

```bash
deactivate
rm -rf recovery-codes-lab
unset LAB_SECRET
```

## Review Questions

1. Why are recovery codes hashed rather than encrypted?
2. What does Argon2id add compared with a fast hash?
3. Why must replacement and consumption be atomic?
4. Why is a second method required at AAL2?
5. What is the purpose of the recovery notification?
6. Why should a used code return the same generic error as a wrong code?
7. Which NIST requirements does the lab satisfy and which remain?

## References

- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [RFC 9106: Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications](https://www.rfc-editor.org/rfc/rfc9106) — IETF. Accessed 2026-11-27.
- [argon2-cffi documentation](https://argon2-cffi.readthedocs.io/) — argon2-cffi contributors. Accessed 2026-11-27.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [Flask documentation: Sessions](https://flask.palletsprojects.com/en/stable/api/#sessions) — Pallets. Accessed 2026-11-27.
- [NIST SP 800-132, Recommendation for Password-Based Key Derivation](https://csrc.nist.gov/pubs/sp/800/132/final) — NIST. Accessed 2026-11-27.
