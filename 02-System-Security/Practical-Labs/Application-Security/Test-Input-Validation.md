---
title: Test Input Validation
aliases:
  - Input Validation Testing Lab
  - XSS and Path Traversal Test Lab
tags:
  - system-security
  - application-security
  - input-validation
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Test Input Validation

> [!info]+ Key idea
>
> Input validation means checking untrusted data before your application uses it. In this lab you will send hostile inputs to a local Flask app, watch reflected cross-site scripting (XSS) and path traversal succeed, then apply server-side validation and output encoding and prove with automated tests that the same inputs are now handled safely.

## Lab Title

Test Input Validation — demonstrating XSS and path traversal against a local application, then verifying that validation and encoding block them.

## Objective

By the end of this lab you will be able to:

1. Define input validation and output encoding and explain why both are required.
2. Demonstrate reflected XSS and path traversal against an app bound to `127.0.0.1`.
3. Write corrected code that validates input against an allowlist and encodes output.
4. Write pytest tests that fail on the vulnerable app and pass on the corrected app.
5. Explain the limits of validation and where deeper defences are needed.

Theory lives in [[Input-Validation]], [[Output-Encoding]], [[Cross-Site-Scripting-Fundamentals]], and [[Path-Traversal-Fundamentals]]. This lab complements the static analysis in [[Run-Static-Analysis]] by testing behaviour at runtime.

## Difficulty Level

Intermediate. You should be comfortable with Python functions, HTTP requests, and basic pytest.

## Required Knowledge

You should understand:

- That data arriving from a browser (query strings, form fields) is untrusted.
- What HTML and JavaScript tags are, at a basic level.
- What a file path with `../` means (moving up one directory).
- The difference between rejecting input and escaping it on output.

## Required Tools

- Ubuntu 24.04 LTS VM or local machine with Python 3.11+, `python3-venv`, and `pip`.
- Flask, `requests`, and `pytest` installed in a venv.
- Optionally a browser on the same machine to view the reflected output.
- A local Git repository.

All testing targets the app on `127.0.0.1` only. Never test these payloads against a system you do not own.

## Lab Environment

> [!warning]+ Authorized lab only
>
> Use an isolated VM or local folder you control. The app is intentionally vulnerable and must bind to `127.0.0.1`. Do not point these requests at any remote host, and do not use real user data. Take a snapshot or backup before starting.

Assumed environment:

- OS: Ubuntu 24.04 LTS.
- Working folder: `~/appsec-lab/input-lab`, a local Git repository.
- App address: `http://127.0.0.1:5003` only.
- Venv: `~/appsec-lab/input-lab/.venv`, ignored by Git.

## Network and System Architecture

The test harness sends crafted HTTP requests to the local app. The app reads input and produces output; the test checks whether dangerous content appears unescaped or whether files outside the intended folder can be read.

```mermaid
flowchart LR
    A["pytest / curl<br/>crafted requests"] --> B["Flask app on 127.0.0.1:5003"]
    B --> C["Route /greet<br/>reflects name"]
    B --> D["Route /file<br/>opens requested file"]
    C --> E["Vulnerable: raw HTML returned"]
    D --> F["Vulnerable: ../ escapes folder"]
    E --> G["Fix: encode output + allowlist"]
    F --> G
    G --> H["Tests pass after fix"]
```

The left side is the tester, the middle is the app, and the right side shows the two fixes converging on passing tests. No traffic leaves the loopback interface.

## Safety Requirements

- Bind the app to `127.0.0.1` and never `0.0.0.0`.
- Use payloads that prove a concept (for example `<script>alert(1)</script>`) and do not cause damage.
- The files used for the path traversal demo are dummy files created in the lab. Do not attempt to read real system files.
- Keep the vulnerable version out of any shared repository.
- Use `timeout` when starting the app so it cannot linger after the lab.

## Initial System State

Create the project and dependencies:

```bash
# Purpose: set up the input-validation lab project and test tools.
mkdir -p ~/appsec-lab/input-lab/files
cd ~/appsec-lab/input-lab
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install flask requests pytest
git init -q
git config user.name "Lab User"
git config user.email "labuser@example.invalid"
printf '%s\n' '.venv/' '__pycache__/' '*.pyc' > .gitignore
echo "public lab file" > files/public.txt
```

The `files/public.txt` dummy file gives the file route something safe to serve.

## Step-by-Step Procedure

1. Write the vulnerable Flask app with two unsafe routes.
2. Prove both flaws with `curl` and record the output.
3. Write pytest tests that assert the safe behaviour; they should fail.
4. Rewrite the app with validation and encoding.
5. Re-run the tests; they should pass.
6. Verify by manual request and clean up.

## Commands and Scripts

Create the vulnerable app `app.py`:

```python
# app.py — VULNERABLE laboratory version. Flaws are intentional.
from flask import Flask, request

app = Flask(__name__)

@app.route("/greet")
def greet():
    # VULNERABLE: user input is placed directly into an HTML response.
    name = request.args.get("name", "guest")
    return f"<h1>Hello, {name}</h1>"

@app.route("/file")
def file_read():
    # VULNERABLE: user input is concatenated into a filesystem path.
    name = request.args.get("name", "public.txt")
    path = "files/" + name
    with open(path, "r", encoding="utf-8") as handle:
        return handle.read()

if __name__ == "__main__":
    # Loopback only: never expose a vulnerable app outside this machine.
    app.run(host="127.0.0.1", port=5003, debug=False)
```

Start it briefly and demonstrate the flaws:

```bash
# Purpose: run the vulnerable app and send proof-of-concept requests.
cd ~/appsec-lab/input-lab
source .venv/bin/activate
timeout 40s python app.py &
sleep 2

# Reflected XSS: the script tag appears unescaped in the response body.
curl -s 'http://127.0.0.1:5003/greet?name=%3Cscript%3Ealert(1)%3C/script%3E'

# Path traversal: ../ escapes the files directory and reads a parent file.
curl -s 'http://127.0.0.1:5003/file?name=../.gitignore'
```

The first request returns `<h1>Hello, <script>alert(1)</script></h1>`, meaning a browser would execute the script. The second returns the contents of `.gitignore`, proving the app read outside its intended folder. Both are local demonstrations only.

Now create tests that describe the safe behaviour. Save as `test_app.py`:

```python
# test_app.py — tests that express the SECURE behaviour.
# They FAIL against the vulnerable app and PASS after the fix.
import pytest
from app import app

@pytest.fixture
def client():
    app.config["TESTING"] = True
    with app.test_client() as c:
        yield c

def test_greet_escapes_script_tags(client):
    payload = "<script>alert(1)</script>"
    response = client.get("/greet", query_string={"name": payload})
    body = response.get_data(as_text=True)
    # Safe behaviour: the raw tag must not appear; an escaped form must.
    assert "<script>" not in body
    assert "&lt;script&gt;" in body

def test_file_rejects_traversal(client):
    response = client.get("/file", query_string={"name": "../.gitignore"})
    # Safe behaviour: traversal is refused with HTTP 400.
    assert response.status_code == 400

def test_file_allows_safe_name(client):
    response = client.get("/file", query_string={"name": "public.txt"})
    assert response.status_code == 200
    assert "public lab file" in response.get_data(as_text=True)
```

`app.test_client()` sends requests in-process, so no server needs to be running. The three tests encode the intended contract: escape HTML, reject traversal, and still serve legitimate files.

Run them against the vulnerable app to confirm failure:

```bash
# Purpose: confirm the tests detect the vulnerabilities.
pytest -q
```

Expected: two failures (`test_greet_escapes_script_tags` and `test_file_rejects_traversal`) and one pass.

Now the corrected app:

```python
# app.py — CORRECTED laboratory version. Validation and encoding applied.
import os
from flask import Flask, abort, request
from markupsafe import escape

app = Flask(__name__)
BASE_DIR = os.path.abspath("files")

@app.route("/greet")
def greet():
    # FIX: encode data on output so it is treated as text, never as markup.
    name = request.args.get("name", "guest")
    return f"<h1>Hello, {escape(name)}</h1>"

@app.route("/file")
def file_read():
    # FIX: strict allowlist of characters, then verify the resolved path
    # stays inside BASE_DIR. Both checks are needed.
    name = request.args.get("name", "public.txt")
    if not name or any(c not in "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789._-" for c in name):
        abort(400, "invalid file name")
    target = os.path.abspath(os.path.join(BASE_DIR, name))
    if not target.startswith(BASE_DIR + os.sep):
        abort(400, "invalid path")
    if not os.path.isfile(target):
        abort(404)
    with open(target, "r", encoding="utf-8") as handle:
        return handle.read()

if __name__ == "__main__":
    app.run(host="127.0.0.1", port=5003, debug=False)
```

`escape(name)` converts `<` to `&lt;` and `>` to `&gt;`, so a browser renders text instead of executing a script. The file route first allows only a narrow character set (no slash, no backslash), then resolves the absolute path and checks it begins with the intended base directory. The second check is defence in depth in case the allowlist is later relaxed.

## Expected Output

Illustrative vulnerable responses:

```text
# Example output (illustrative)
<h1>Hello, <script>alert(1)</script></h1>
# second request:
# .venv/
# __pycache__/
# *.pyc
```

Illustrative pytest result before the fix:

```text
# Example output (illustrative)
test_app.py::test_greet_escapes_script_tags FAILED
test_app.py::test_file_rejects_traversal FAILED
test_app.py::test_file_allows_safe_name PASSED
2 failed, 1 passed
```

Illustrative result after the fix:

```text
# Example output (illustrative)
3 passed
```

## Technical Explanation

Input validation and output encoding are different controls that solve different problems. Validation decides whether data is acceptable before the program uses it; encoding transforms data so it cannot be interpreted as code in a particular context. The XSS fix is primarily output encoding: the application accepts the name but renders it as text. The traversal fix is primarily validation: a file name containing `/`, `\`, or `..` is rejected outright.

Reflected XSS happens when a server copies a request value into a response without encoding. A victim who clicks a crafted link receives a page containing attacker-controlled JavaScript that runs in the site's origin, which is how session theft and defacement occur; see [[Cross-Site-Scripting-Fundamentals]]. Path traversal happens when user input influences a filesystem path, allowing `../` sequences to escape the intended directory and read or write arbitrary files; see [[Path-Traversal-Fundamentals]].

The corrected file route demonstrates an allowlist: only known-good characters are permitted, which is generally safer than a blocklist that tries to enumerate bad characters. It also verifies the resolved absolute path, a pattern sometimes called a containment check. `os.path.abspath` normalises `..` segments, so the comparison is meaningful.

Validation has limits. It depends on context: a value safe in a URL may be unsafe in SQL or a shell. It can also reject legitimate input, so rules must be tested. Encoding must match the output context; HTML encoding does not protect a JavaScript or SQL context. For those reasons, validation and encoding are layered with other controls such as Content Security Policy, parameterised queries (see [[Fix-Vulnerable-Application]]), and least-privilege file permissions.

## Verification Procedure

Run the full test suite and confirm all tests pass:

```bash
# Purpose: verify the corrected app satisfies every security test.
pytest -q
```

Then repeat the manual proof-of-concept against the corrected app:

```bash
# Purpose: confirm hostile inputs are now handled safely.
timeout 15s python app.py &
sleep 2
curl -s 'http://127.0.0.1:5003/greet?name=%3Cscript%3Ealert(1)%3C/script%3E'
curl -s -o /dev/null -w '%{http_code}\n' 'http://127.0.0.1:5003/file?name=../.gitignore'
wait
```

Expected: the greeting shows `&lt;script&gt;` as text, and the traversal request returns `400`. Also confirm a legitimate request still returns `200` with the dummy file content.

## Common Errors

- `ModuleNotFoundError: No module named markupsafe`: Flask normally installs it; reinstall Flask into the active venv.
- Tests pass against the vulnerable app unexpectedly: make sure you did not leave the corrected `app.py` in place, and that pytest imports the file from the lab folder.
- `FileNotFoundError` on the safe file route: check that `files/public.txt` exists and that you started the app from the project directory, because `BASE_DIR` uses a relative path resolved at import time.
- `curl` returns nothing: the app may have exited when the `timeout` expired. Restart it within the command block.

## Troubleshooting

Debug one test at a time with `pytest -q test_app.py::test_greet_escapes_script_tags -vv`. To see exactly what the app returned, add a temporary `print(body)` inside the test. If the traversal test returns `404` instead of `400`, the allowlist check passed but the containment check or file check fired; inspect which branch by reading the response body. Remember that the tests encode intended behaviour, so a failure is useful information rather than an inconvenience.

## Security Observations

This is a runtime exercise, the practical counterpart of the code-level analysis in [[Run-Static-Analysis]]. SAST would likely flag the f-string HTML response and the path concatenation; this lab shows what those patterns actually allow an attacker to do. The combination of static and dynamic evidence is far stronger than either alone, and is the essence of [[Application-Security-Testing]].

A clean result here is still narrow. The corrected app has no authentication, no rate limiting, and no logging. In a real application you would also set a Content Security Policy to reduce XSS impact and run the app with a service account that cannot read sensitive files. Defence in depth, introduced in [[Defense-in-Depth]], is the guiding principle.

## Cleanup Procedure

```bash
# Purpose: stop any app process and remove the input-validation lab.
pkill -f "python app.py" 2>/dev/null || true
cd ~
rm -rf ~/appsec-lab/input-lab
```

Confirm cleanup:

```bash
# Purpose: verify no lab folder remains.
test ! -d ~/appsec-lab/input-lab && echo "cleanup complete"
```

No system configuration was changed, so no rollback is required. If you took a snapshot and want the exact original state, revert to it.

## Questions

1. Explain the difference between input validation and output encoding with one example each from this lab.
2. Why is an allowlist generally safer than a blocklist?
3. Why does the file route perform both a character check and an absolute-path containment check?
4. Give one context where HTML encoding would not prevent injection.
5. Why is dynamic testing valuable even after a clean static analysis run?

## References

- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [OWASP Path Traversal](https://owasp.org/www-community/attacks/Path_Traversal) — OWASP, current. Accessed 2026-11-23.
- [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [Flask documentation: request and escape](https://flask.palletsprojects.com/en/stable/api/) — Pallets Projects, current. Accessed 2026-11-23.
- [pytest documentation](https://docs.pytest.org/) — pytest contributors, current. Accessed 2026-11-23.
- [CWE-22: Path Traversal](https://cwe.mitre.org/data/definitions/22.html) — MITRE, current. Accessed 2026-11-23.
