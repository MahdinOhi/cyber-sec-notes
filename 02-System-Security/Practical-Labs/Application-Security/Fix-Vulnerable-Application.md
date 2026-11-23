---
title: Fix Vulnerable Application
aliases:
  - Remediate SQL Injection Lab
  - Patch a Vulnerable Flask App Lab
tags:
  - system-security
  - application-security
  - remediation
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Fix Vulnerable Application

> [!info]+ Key idea
>
> Finding a flaw is only half the work; the other half is changing the code correctly and proving the change works without breaking the application. This lab takes a local Flask app with SQL injection, hardcoded credentials, and plaintext password storage, rewrites the unsafe parts, and runs a test that fails on the old code and passes on the new.

## Lab Title

Fix Vulnerable Application — remediating SQL injection, hardcoded secrets, and plaintext passwords in a local Flask/SQLite app with a proof-of-fix test.

## Objective

By the end of this lab you will be able to:

1. Explain how string-concatenated SQL enables injection and how parameterised queries stop it.
2. Demonstrate authentication bypass against a local vulnerable app using a dummy payload.
3. Rewrite the app with parameterised queries, hashed passwords, and environment-supplied secrets.
4. Write and run a regression test that proves the flaw is fixed and legitimate login still works.
5. Describe the limits of the fix and what further hardening would require.

Theory is in [[SQL-Injection-Fundamentals]], [[Database-Security]], [[Secure-Coding]], and [[Vulnerability-Remediation]]. The next lab, [[Verify-Security-Fix]], expands the verification into a full suite.

## Difficulty Level

Intermediate. You should be comfortable with Python, SQL basics, and Flask routes.

## Required Knowledge

You should understand:

- A SQL query is text sent to a database; if user input is concatenated into it, the input can change the query's meaning.
- What a SQL comment marker (`--`) does in many SQL dialects.
- What a password hash is, and that storing a hash is safer than storing a password; see [[Cryptographic-Implementation]].
- Basic `sqlite3` usage in Python.

## Required Tools

- Ubuntu 24.04 LTS VM or local machine with Python 3.11+, `python3-venv`, and `pip`.
- Flask and pytest in a venv. SQLite3 is included with Python.
- A local Git repository so the vulnerable and corrected versions can be committed separately.
- A text editor.

All data is local and invented. The app binds to `127.0.0.1` only.

## Lab Environment

> [!warning]+ Authorized lab only
>
> Use a local VM or folder you control. The app is deliberately vulnerable in its first version and must never be deployed. Use only dummy users and dummy passwords. Take a snapshot or folder backup before starting. Never point the payload at a system you do not own.

Assumed environment:

- OS: Ubuntu 24.04 LTS.
- Working folder: `~/appsec-lab/fix-lab`, a local Git repository.
- App address: `http://127.0.0.1:5004` only.
- Database: `~/appsec-lab/fix-lab/users.db`, a local SQLite file created by the lab.

## Network and System Architecture

The app reads from a local SQLite database. The attack sends a crafted username that turns the intended login query into a different one. After remediation, user input is passed as a parameter, so it can never alter the query structure.

```mermaid
flowchart LR
    A["Client request<br/>username=admin' --"] --> B["Flask route"]
    B --> C["Vulnerable: f-string SQL"]
    C --> D["SQLite returns admin row<br/>authentication bypassed"]
    B --> E["Corrected: parameterised query"]
    E --> F["SQLite treats input as data"]
    F --> G["No matching row -> 401"]
    E --> H["Hashed password check"]
    H --> I["Legitimate login works"]
```

The upper path is the attack; the lower path is the fix. Both use the same database, which shows that remediation lives in the code rather than in the data store.

## Safety Requirements

- Bind to `127.0.0.1` and use a `timeout` when running the server.
- Use only dummy accounts such as `alice` with password `P@ssw0rd-Lab-Only`.
- Do not copy this vulnerable code into a shared or production repository.
- Keep the database file inside the lab folder; it contains only dummy data.
- Snapshot or back up before starting.

## Initial System State

Create the project and dependencies:

```bash
# Purpose: set up the remediation lab project and tools.
mkdir -p ~/appsec-lab/fix-lab
cd ~/appsec-lab/fix-lab
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install flask pytest
git init -q
git config user.name "Lab User"
git config user.email "labuser@example.invalid"
printf '%s\n' '.venv/' '__pycache__/' '*.pyc' 'users.db' > .gitignore
```

Create the database with dummy accounts. Save as `setup_db.py`:

```python
# setup_db.py — creates a local SQLite database with dummy users.
import sqlite3

conn = sqlite3.connect("users.db")
cur = conn.cursor()
cur.execute("DROP TABLE IF EXISTS users")
cur.execute(
    "CREATE TABLE users (username TEXT PRIMARY KEY, password TEXT)"
)
# Dummy values only; no real credentials.
cur.executemany(
    "INSERT INTO users (username, password) VALUES (?, ?)",
    [("alice", "P@ssw0rd-Lab-Only"), ("admin", "Admin-Lab-Only-123")],
)
conn.commit()
conn.close()
print("lab database created")
```

Note that even this setup script uses parameterised inserts (`?` placeholders), which is the correct habit. Run it:

```bash
# Purpose: create the local dummy-user database.
python setup_db.py
```

## Step-by-Step Procedure

1. Write the vulnerable app with concatenated SQL.
2. Demonstrate authentication bypass with a local request.
3. Save the vulnerable version in Git.
4. Rewrite the app with Parameterised queries, hashed passwords, and an environment secret.
5. Migrate the database to store hashes.
6. Write and run the proof-of-fix test.
7. Commit the corrected version and clean up.

## Commands and Scripts

Create the vulnerable app `app.py`:

```python
# app.py — VULNERABLE laboratory version. Flaws are intentional.
import sqlite3
from flask import Flask, request

app = Flask(__name__)
SECRET = "hardcoded-lab-secret"  # dummy hardcoded secret

@app.route("/login", methods=["POST"])
def login():
    username = request.form.get("username", "")
    password = request.form.get("password", "")
    conn = sqlite3.connect("users.db")
    cur = conn.cursor()
    # VULNERABLE: user input concatenated into SQL changes the query meaning.
    query = (
        "SELECT username FROM users WHERE username='" + username +
        "' AND password='" + password + "'"
    )
    cur.execute(query)
    row = cur.fetchone()
    conn.close()
    if row:
        return "LOGIN OK: " + row[0]
    return "LOGIN FAILED", 401

if __name__ == "__main__":
    app.run(host="127.0.0.1", port=5004, debug=False)
```

Demonstrate the bypass:

```bash
# Purpose: show that a crafted username bypasses the password check locally.
cd ~/appsec-lab/fix-lab
source .venv/bin/activate
timeout 30s python app.py &
sleep 2
curl -s -X POST -d "username=admin' --&password=wrong" http://127.0.0.1:5004/login
```

The trailing `--` comments out the password part of the generated SQL, so the query becomes `SELECT username FROM users WHERE username='admin'`, and the app returns `LOGIN OK: admin`. Save the vulnerable version:

```bash
# Purpose: record the vulnerable baseline in Git.
git add app.py setup_db.py .gitignore
git commit -q -m "Vulnerable lab app: SQL injection baseline"
```

Now rewrite `app.py` with the fixes. Parameterised queries keep user input as data; Werkzeug's password helpers store and verify salted hashes; the secret comes from the environment.

```python
# app.py — CORRECTED laboratory version.
import os
import sqlite3
from flask import Flask, abort, request
from werkzeug.security import check_password_hash, generate_password_hash

app = Flask(__name__)
# FIX: no default value, so the app fails closed if configuration is missing.
app.config["SECRET_KEY"] = os.environ["APP_SECRET_KEY"]

@app.route("/login", methods=["POST"])
def login():
    username = request.form.get("username", "")
    password = request.form.get("password", "")
    conn = sqlite3.connect("users.db")
    cur = conn.cursor()
    # FIX: '?' placeholders bind values; input can never become SQL syntax.
    cur.execute("SELECT password FROM users WHERE username = ?", (username,))
    row = cur.fetchone()
    conn.close()
    # FIX: verify a salted hash instead of comparing plaintext.
    if row and check_password_hash(row[0], password):
        return "LOGIN OK: " + username
    # FIX: identical failure message for unknown user and wrong password.
    abort(401, "invalid credentials")

@app.route("/hash-demo")
def hash_demo():
    # Helper used by the migration step; disabled unless lab token is supplied.
    token = request.args.get("token", "")
    if token != os.environ.get("APP_MIGRATE_TOKEN", ""):
        abort(403)
    return generate_password_hash("P@ssw0rd-Lab-Only")

if __name__ == "__main__":
    app.run(host="127.0.0.1", port=5004, debug=False)
```

Migrate the dummy database to hashed passwords using a small local script:

```python
# migrate_db.py — converts dummy plaintext passwords to salted hashes.
import sqlite3
from werkzeug.security import generate_password_hash

conn = sqlite3.connect("users.db")
cur = conn.cursor()
cur.execute("SELECT username, password FROM users")
users = cur.fetchall()
for username, plaintext in users:
    cur.execute(
        "UPDATE users SET password = ? WHERE username = ?",
        (generate_password_hash(plaintext), username),
    )
conn.commit()
conn.close()
print("migrated", len(users), "dummy users to hashed passwords")
```

```bash
# Purpose: hash the dummy passwords before testing the corrected app.
python migrate_db.py
```

`generate_password_hash` from Werkzeug uses a salted PBKDF2-based hash by default, so identical passwords produce different stored values and offline cracking is slowed.

## Expected Output

Illustrative vulnerable response:

```text
# Example output (illustrative)
LOGIN OK: admin
```

Illustrative migration output:

```text
# Example output (illustrative)
migrated 2 dummy users to hashed passwords
```

After the fix, the earlier payload should return HTTP 401 instead of `LOGIN OK`. The exact message body depends on Flask's error handling, which is why the test checks the status code.

## Technical Explanation

SQL injection occurs when untrusted input is concatenated into a SQL statement. The database cannot tell which parts of the string came from the developer and which came from the user, so a value like `admin' --` closes the quoted string and comments out the password condition. The app then authenticates the attacker as `admin`. This is CWE-89 and is explained in depth in [[SQL-Injection-Fundamentals]].

Parameterised queries fix the root cause. With `cur.execute("... WHERE username = ?", (username,))`, the SQL text and the values travel separately. The database driver binds the value to a placeholder, so characters such as quotes and comment markers are treated as literal data, never as SQL syntax. This is more reliable than escaping characters yourself and is the recommended control in [[Database-Security]].

Two further issues were fixed. A hardcoded secret in source is exposed to anyone who can read the repository, so the corrected app reads `APP_SECRET_KEY` from the environment with no fallback, following the pattern from [[Detect-Hardcoded-Secrets]]. Plaintext password storage means a database leak immediately exposes every account; storing salted hashes reduces that impact and is a basic application of [[Cryptographic-Implementation]]. Returning the same failure message for unknown user and wrong password avoids revealing which usernames exist.

Limitations remain. Parameterised queries stop injection in this query, but the app still lacks rate limiting, account lockout, multi-factor authentication, audit logging, and transport encryption. Input validation remains useful as defence in depth (see [[Input-Validation]]), and error handling should avoid leaking stack traces (see [[Error-Handling]]). Security is accumulated in layers, not delivered by one fix.

## Verification Procedure

Write the proof-of-fix test as `test_fix.py`:

```python
# test_fix.py — regression test proving the SQL injection fix works.
import os
import pytest
from app import app

os.environ.setdefault("APP_SECRET_KEY", "lab-only-secret")

@pytest.fixture
def client():
    app.config["TESTING"] = True
    with app.test_client() as c:
        yield c

def test_injection_payload_is_rejected(client):
    # The exact payload that succeeded before the fix must now fail.
    response = client.post(
        "/login",
        data={"username": "admin' --", "password": "wrong"},
    )
    assert response.status_code == 401

def test_legitimate_login_still_works(client):
    response = client.post(
        "/login",
        data={"username": "alice", "password": "P@ssw0rd-Lab-Only"},
    )
    assert response.status_code == 200
    assert b"LOGIN OK: alice" in response.data

def test_wrong_password_is_rejected(client):
    response = client.post(
        "/login",
        data={"username": "alice", "password": "wrong-password"},
    )
    assert response.status_code == 401
```

Run it:

```bash
# Purpose: prove the fix with automated regression tests.
pytest -q test_fix.py
```

Expected illustrative output:

```text
# Example output (illustrative)
test_fix.py::test_injection_payload_is_rejected PASSED
test_fix.py::test_legitimate_login_still_works PASSED
test_fix.py::test_wrong_password_is_rejected PASSED
3 passed
```

Also confirm the stored passwords are hashes rather than plaintext:

```bash
# Purpose: inspect the dummy database to confirm passwords are hashed.
python - <<'PY'
import sqlite3
for name, value in sqlite3.connect("users.db").execute("SELECT username, password FROM users"):
    print(name, value[:20] + "...")
PY
```

Hashed values begin with a Werkzeug method prefix such as `pbkdf2:`, not with the original dummy password.

## Common Errors

- `KeyError: 'APP_SECRET_KEY'`: the corrected app fails closed when the variable is missing. Export `APP_SECRET_KEY=lab-only-secret` before running or testing.
- Injection payload still succeeds: the database was not migrated, or you are running the old `app.py`. Check `git status` and confirm the file contains `?` placeholders.
- Legitimate login fails after migration: the hash check compares against the migrated hash; re-run `migrate_db.py` once (it is idempotent in effect because it re-hashes current values) and retry.
- Tests import the wrong module: run pytest from the project directory so `import app` resolves to the local file.

## Troubleshooting

Inspect the generated SQL mentally by printing the vulnerable query string in a Python session; seeing how `--` comments out the rest makes the mechanism concrete. If a test fails, run it with `-vv` to see the response body. To verify the database state without a GUI, use `sqlite3 users.db "SELECT username, substr(password,1,20) FROM users;"` if the `sqlite3` CLI is installed, or the Python snippet above.

## Security Observations

This lab shows the essence of remediation: identify the root cause, change the smallest correct thing, and prove it with a test that would have failed before. The regression test is important because a "fix" that breaks login is not a fix. [[Vulnerability-Remediation]] and [[Patch-Verification]] describe this discipline at programme scale.

Notice how several flaws were fixed together because they lived in the same small file. In a real code review this is normal, but each change should still be traceable to a finding. A full assessment would also rerun SAST, secret scanning, and dependency scanning to confirm nothing was reintroduced; that is the job of [[Verify-Security-Fix]].

## Cleanup Procedure

```bash
# Purpose: stop the lab server and remove the remediation lab files.
pkill -f "python app.py" 2>/dev/null || true
cd ~
rm -rf ~/appsec-lab/fix-lab
```

Confirm cleanup:

```bash
# Purpose: verify the lab folder is gone.
test ! -d ~/appsec-lab/fix-lab && echo "cleanup complete"
```

The database contained only dummy users, so no data-protection procedure is needed. No system settings were changed.

## Questions

1. Why does a parameterised query stop SQL injection when escaping characters might not?
2. What SQL does `username=admin' --` produce in the vulnerable app, and why does it authenticate?
3. Why store salted password hashes rather than plaintext or unsalted hashes?
4. Why return the same error for an unknown user and a wrong password?
5. Name two security controls still missing from the corrected app and explain what each would add.

## References

- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [Python sqlite3 documentation](https://docs.python.org/3/library/sqlite3.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [Werkzeug security helpers](https://werkzeug.palletsprojects.com/en/stable/utils/#module-werkzeug.security) — Pallets Projects, current. Accessed 2026-11-23.
- [CWE-89: SQL Injection](https://cwe.mitre.org/data/definitions/89.html) — MITRE, current. Accessed 2026-11-23.
- [Flask documentation](https://flask.palletsprojects.com/en/stable/) — Pallets Projects, current. Accessed 2026-11-23.
