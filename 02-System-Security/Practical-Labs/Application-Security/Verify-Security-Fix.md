---
title: Verify Security Fix
aliases:
  - Verify a Vulnerability Fix Lab
  - Security Fix Regression Lab
tags:
  - system-security
  - application-security
  - verification
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Verify Security Fix

> [!info]+ Key idea
>
> A fix is only real when evidence proves it: the attack no longer works, normal behaviour still works, and the scanners stay clean. This lab builds one verification script that reruns functional tests, static analysis, secret scanning, and dependency scanning against the corrected app from the previous lab, then records the results in a report.

## Lab Title

Verify Security Fix — running a repeatable verification suite (functional, SAST, secrets, and dependencies) against a remediated local application.

## Objective

By the end of this lab you will be able to:

1. Explain what "verification" means beyond "the code changed".
2. Build a single script that runs four independent checks and fails loudly on any regression.
3. Interpret each tool's exit code and output as evidence.
4. Produce a short verification report that records commands, dates, and results.
5. Explain the limits of a green verification run.

This lab completes the remediation cycle started in [[Fix-Vulnerable-Application]] and applies the ideas in [[Patch-Verification]], [[Security-Baseline-Validation]], and [[Security-Testing-Automation]].

## Difficulty Level

Intermediate. You should have completed [[Fix-Vulnerable-Application]] or be comfortable recreating its corrected app.

## Required Knowledge

You should understand:

- That exit codes (`0` for success, non-zero for failure) let scripts chain checks.
- The four check families used here: functional tests, SAST, secret scanning, dependency scanning.
- That verification is performed on the corrected code with the same tools used to find the original issues.
- Basic Bash scripting and pytest.

## Required Tools

- Ubuntu 24.04 LTS VM or local machine with Python 3.11+, `python3-venv`, `pip`, and Git.
- The corrected project from [[Fix-Vulnerable-Application]] (Flask, pytest, Werkzeug).
- Bandit, pip-audit, and GitLeaks (or the Python fallback scanner) in the venv or on PATH.
- `curl` for a final manual check.

All checks are local. The app binds to `127.0.0.1` only and no external host is contacted except advisory services used by the dependency scanner.

## Lab Environment

> [!warning]+ Authorized lab only
>
> Work in a local VM or folder you control. The app is lab-only and must bind to loopback. Use dummy credentials and dummy data. Take a snapshot or backup before starting. Do not run this suite against a system you do not own.

Assumed environment:

- OS: Ubuntu 24.04 LTS.
- Working folder: `~/appsec-lab/verify-lab`, a local Git repository containing the corrected `app.py`, `test_fix.py`, `users.db`, and `requirements.txt`.
- Venv: `~/appsec-lab/verify-lab/.venv`, ignored by Git.
- App address for the manual check: `http://127.0.0.1:5004`.

## Network and System Architecture

The verification script is an orchestrator. It invokes four checks sequentially and aggregates their results into one report file and one overall exit status.

```mermaid
flowchart TD
    A["verify.sh"] --> B["pytest functional tests"]
    A --> C["Bandit SAST"]
    A --> D["GitLeaks / Python secret scan"]
    A --> E["pip-audit dependency scan"]
    B --> F{"all checks passed?"}
    C --> F
    D --> F
    E --> F
    F -->|yes| G["PASS: write verification-report.txt"]
    F -->|no| H["FAIL: report lists failing check"]
```

Each arrow into the decision node represents an independent check. A failure in any one makes the whole verification fail, which is the correct behaviour for a release gate.

## Safety Requirements

- Keep the corrected app on loopback and use `timeout` for any live request.
- Never suppress a failing check just to obtain a green result; record and investigate it.
- Use dummy secrets only when supplying environment variables to the app.
- Keep the report inside the lab folder; it may contain host and version details.
- Snapshot or back up before starting.

## Initial System State

Create a fresh project containing the corrected application. If you completed the previous lab, copy its files; otherwise recreate them with the commands below.

```bash
# Purpose: set up the verification lab from the corrected app.
mkdir -p ~/appsec-lab/verify-lab
cd ~/appsec-lab/verify-lab
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install flask pytest bandit pip-audit
git init -q
git config user.name "Lab User"
git config user.email "labuser@example.invalid"
printf '%s\n' '.venv/' '__pycache__/' '*.pyc' 'users.db' 'verification-report.txt' > .gitignore
```

Installing the Python scanners into the same venv keeps everything isolated. GitLeaks is a separate binary installed from its official release (see the reference), not from pip; if you cannot install it in the lab, use the Python scanner from [[Detect-Hardcoded-Secrets]] as the third check.

Create the database and the corrected app (identical in substance to the previous lab):

```bash
# Purpose: create the dummy database using the setup script from the prior lab.
python - <<'PY'
import sqlite3
from werkzeug.security import generate_password_hash
conn = sqlite3.connect("users.db")
cur = conn.cursor()
cur.execute("DROP TABLE IF EXISTS users")
cur.execute("CREATE TABLE users (username TEXT PRIMARY KEY, password TEXT)")
cur.executemany(
    "INSERT INTO users (username, password) VALUES (?, ?)",
    [
        ("alice", generate_password_hash("P@ssw0rd-Lab-Only")),
        ("admin", generate_password_hash("Admin-Lab-Only-123")),
    ],
)
conn.commit()
conn.close()
print("dummy database ready")
PY
```

```python
# app.py — corrected application under verification.
import os
import sqlite3
from flask import Flask, abort, request
from werkzeug.security import check_password_hash

app = Flask(__name__)
app.config["SECRET_KEY"] = os.environ["APP_SECRET_KEY"]

@app.route("/login", methods=["POST"])
def login():
    username = request.form.get("username", "")
    password = request.form.get("password", "")
    conn = sqlite3.connect("users.db")
    cur = conn.cursor()
    cur.execute("SELECT password FROM users WHERE username = ?", (username,))
    row = cur.fetchone()
    conn.close()
    if row and check_password_hash(row[0], password):
        return "LOGIN OK: " + username
    abort(401, "invalid credentials")

if __name__ == "__main__":
    app.run(host="127.0.0.1", port=5004, debug=False)
```

## Step-by-Step Procedure

1. Recreate the corrected app and its functional tests.
2. Create the verification script that runs four checks.
3. Run the script and read the report.
4. Perform a manual end-to-end check against the running app.
5. Deliberately break one control and confirm the suite fails (negative control).
6. Restore and clean up.

The negative control in step 5 is important: a test suite that never fails is not evidence of anything.

## Commands and Scripts

Create the functional tests `test_fix.py`:

```python
# test_fix.py — functional regression tests for the corrected app.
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
    response = client.post("/login", data={"username": "admin' --", "password": "wrong"})
    assert response.status_code == 401

def test_legitimate_login_still_works(client):
    response = client.post("/login", data={"username": "alice", "password": "P@ssw0rd-Lab-Only"})
    assert response.status_code == 200
    assert b"LOGIN OK: alice" in response.data

def test_wrong_password_is_rejected(client):
    response = client.post("/login", data={"username": "alice", "password": "wrong"})
    assert response.status_code == 401
```

Create a pinned requirements file with patched versions, then the orchestrator script `verify.sh`:

```bash
# verify.sh — repeatable verification gate for the corrected lab app.
# Exits 0 only if every check passes. Read-only with respect to the system.
#!/usr/bin/env bash
set -uo pipefail

REPORT="verification-report.txt"
DATE=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
OVERALL=0

: > "$REPORT"   # truncate or create the report file
echo "Security verification report" | tee -a "$REPORT"
echo "GeneratedAt: $DATE" | tee -a "$REPORT"

# Check 1: functional regression tests.
echo -e "\n[1] Functional tests" | tee -a "$REPORT"
if APP_SECRET_KEY=lab-only-secret pytest -q test_fix.py | tee -a "$REPORT"; then
    echo "RESULT: PASS" | tee -a "$REPORT"
else
    echo "RESULT: FAIL" | tee -a "$REPORT"
    OVERALL=1
fi

# Check 2: static analysis; -ll hides low-severity noise.
echo -e "\n[2] Static analysis (Bandit)" | tee -a "$REPORT"
if bandit -r app.py -ll | tee -a "$REPORT"; then
    echo "RESULT: PASS" | tee -a "$REPORT"
else
    echo "RESULT: FAIL" | tee -a "$REPORT"
    OVERALL=1
fi

# Check 3: secret scan of the working tree.
echo -e "\n[3] Secret scan" | tee -a "$REPORT"
if gitleaks detect --source . --no-banner | tee -a "$REPORT"; then
    echo "RESULT: PASS" | tee -a "$REPORT"
else
    echo "RESULT: FAIL" | tee -a "$REPORT"
    OVERALL=1
fi

# Check 4: dependency scan with strict exit behaviour.
echo -e "\n[4] Dependency scan" | tee -a "$REPORT"
if pip-audit --requirement requirements.txt --strict | tee -a "$REPORT"; then
    echo "RESULT: PASS" | tee -a "$REPORT"
else
    echo "RESULT: FAIL" | tee -a "$REPORT"
    OVERALL=1
fi

echo -e "\nOverall: $([ $OVERALL -eq 0 ] && echo PASS || echo FAIL)" | tee -a "$REPORT"
exit $OVERALL
```

Explanation of the important lines:

- `set -uo pipefail` (not `-e`) is deliberate: we want the script to continue after a failed check so the report lists all problems. `pipefail` still makes a failed tool propagate through `tee`.
- `: > "$REPORT"` creates or empties the report so each run is fresh.
- `| tee -a "$REPORT"` sends output to the screen and appends it to the report at the same time.
- Each `if ... then ... else` records PASS or FAIL and sets `OVERALL=1` on failure. The script exits with that aggregate status, which a continuous-integration system can act on.
- `APP_SECRET_KEY=lab-only-secret pytest ...` supplies the dummy secret only to the test process.

Run it:

```bash
# Purpose: execute all four verification checks and write the report.
chmod u+x verify.sh
./verify.sh
echo "verification exit=$?"
cat verification-report.txt
```

## Expected Output

Illustrative report excerpt:

```text
# Example output (illustrative)
Security verification report
GeneratedAt: 2026-11-23T09:40:00Z

[1] Functional tests
...
3 passed
RESULT: PASS

[2] Static analysis (Bandit)
[main]\t location=app.py
No issues identified.
RESULT: PASS

[3] Secret scan
no leaks found
RESULT: PASS

[4] Dependency scan
No vulnerabilities found
RESULT: PASS

Overall: PASS
verification exit=0
```

## Technical Explanation

Verification is the discipline of producing evidence that a change achieved its goal. In security work it has two halves: the fix must stop the bad behaviour, and it must not break the good behaviour. The functional tests cover both—the injection payload must return 401 while legitimate login still returns 200. [[Patch-Verification]] explains why testing and rollback are mandatory parts of a patch cycle rather than optional extras.

Using four independent check families avoids a common mistake: trusting the tool that found the original bug. SAST checks that no new unsafe pattern was introduced, secret scanning checks that no dummy or real credential was committed, and dependency scanning checks that a patched library did not reintroduce an old version. Together they approximate the "verify nothing regressed" requirement in [[Security-Baseline-Validation]]. The automation pattern itself is described in [[Security-Testing-Automation]].

Exit codes are the glue. `pytest` returns 0 when all tests pass, Bandit returns non-zero when it finds issues, GitLeaks returns non-zero on findings, and pip-audit with `--strict` returns non-zero on vulnerabilities. The script aggregates them so a single command answers "is this safe to proceed?". That is the basis of a CI quality gate.

Limits are real. A green run says the known checks passed at the recorded time against the recorded versions. It says nothing about a zero-day, a logic flaw the tests did not express, or a misconfiguration in deployment. Advisory databases change, so the dependency result is time-sensitive. Treat the report as evidence for a decision, not as a guarantee of safety.

## Verification Procedure

First, confirm the report exists and contains four PASS lines:

```bash
# Purpose: confirm every check reported PASS.
grep -c '^RESULT: PASS' verification-report.txt
grep '^Overall:' verification-report.txt
```

Expected: `4` and `Overall: PASS`.

Second, perform a manual end-to-end check against the live app, so verification is not only in-process:

```bash
# Purpose: manually confirm the attack fails and login works on the running app.
APP_SECRET_KEY=lab-only-secret timeout 12s python app.py &
sleep 2
curl -s -o /dev/null -w 'injection status: %{http_code}\n' \
  -X POST -d "username=admin' --&password=wrong" http://127.0.0.1:5004/login
curl -s -X POST -d 'username=alice&password=P@ssw0rd-Lab-Only' http://127.0.0.1:5004/login
wait
```

Expected: `injection status: 401` and `LOGIN OK: alice`.

Third, run the negative control. Temporarily reintroduce a flaw by changing the query to concatenation in a copy of the app, then run pytest again:

```bash
# Purpose: prove the tests actually detect a regression.
cp app.py app.py.bak
python - <<'PY'
p = "app.py"
s = open(p).read()
s = s.replace('cur.execute("SELECT password FROM users WHERE username = ?", (username,))',
              'cur.execute("SELECT password FROM users WHERE username = \'" + username + "\'")')
open(p, "w").write(s)
PY
APP_SECRET_KEY=lab-only-secret pytest -q test_fix.py
cp app.py.bak app.py
rm app.py.bak
```

The injection test should now FAIL. Restoring the file and rerunning `./verify.sh` should return to PASS. If the negative control does not fail, your tests are not actually testing the fix.

## Common Errors

- `gitleaks: command not found`: GitLeaks was not installed from its official release. Install it, or substitute the Python scanner from [[Detect-Hardcoded-Secrets]] and rerun check 3.
- Bandit reports low-severity findings: `-ll` should hide them. If a medium or high finding appears, investigate the code rather than raising the threshold.
- The report shows FAIL for dependencies: a new advisory affects a pinned version. Upgrade the pin in the lab and rerun; this is the normal maintenance cycle from [[Dependency-Updates]].
- pytest fails with `KeyError`: the environment variable was not supplied. Use the prefix shown in the script.
- The negative control does not fail: the replacement string did not match. Open `app.py` and confirm the vulnerable query is present before drawing conclusions.

## Troubleshooting

Run each check individually to isolate a failure: `pytest -q`, `bandit -r app.py -ll`, `gitleaks detect --source .`, `pip-audit --requirement requirements.txt --strict`. Check tool versions with `<tool> --version` and record them, because results can differ between releases. If the report contains interleaved lines, remove `tee` and redirect each tool to its own file; interleaving is a cosmetic issue, not a security one.

## Security Observations

A verification suite is itself a security asset: it encodes what the team believes "secure" means for this component. Keeping it under version control means the expectation survives staff changes, and running it on every commit turns verification into a continuous control rather than a one-time event. This is the practical form of [[Continuous-Vulnerability-Monitoring]] applied at code level.

Be careful not to over-trust the gate. Scanning tools can disagree, and an attacker only needs one missed path. Combine the suite with code review in [[Code-Review]] and periodic manual testing in [[Application-Security-Testing]]. Also remember that a report containing versions and host details is mildly sensitive; keep it in the lab.

## Cleanup Procedure

```bash
# Purpose: stop any running app and remove the verification lab.
pkill -f "python app.py" 2>/dev/null || true
cd ~
rm -rf ~/appsec-lab/verify-lab
```

Confirm cleanup:

```bash
# Purpose: verify removal.
test ! -d ~/appsec-lab/verify-lab && echo "cleanup complete"
```

All credentials and data were dummy values, so no rotation or data handling is required. No system configuration was changed.

## Questions

1. Why should verification include both a negative test (attack blocked) and a positive test (normal function works)?
2. What does the `-ll` flag change in a Bandit run, and why is it used here?
3. Explain why the script uses `set -uo pipefail` instead of `set -euo pipefail`.
4. What is a negative control, and why is it important in a verification exercise?
5. Give two reasons a fully green verification report is not a guarantee of security.

## References

- [NIST SP 800-40 Rev. 4: Guide to Enterprise Patch Management Technologies](https://doi.org/10.6028/NIST.SP.800-40r4) — NIST, 2024. Accessed 2026-11-23.
- [pytest documentation](https://docs.pytest.org/) — pytest contributors, current. Accessed 2026-11-23.
- [Bandit documentation](https://bandit.readthedocs.io/) — Python Code Quality Authority, current. Accessed 2026-11-23.
- [pip-audit documentation](https://pip-audit.readthedocs.io/) — Python Packaging Authority, current. Accessed 2026-11-23.
- [GitLeaks documentation](https://github.com/gitleaks/gitleaks) — GitLeaks contributors, current. Accessed 2026-11-23.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP, current. Accessed 2026-11-23.
