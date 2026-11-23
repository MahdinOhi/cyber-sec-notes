---
title: Run Static Analysis
aliases:
  - SAST Lab with Bandit
  - Static Application Security Testing Lab
tags:
  - system-security
  - application-security
  - sast
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Run Static Analysis

> [!info]+ Key idea
>
> Static Application Security Testing (SAST) reads source code without running it and flags patterns that are likely to be vulnerabilities. In this lab you will run Bandit against a deliberately unsafe Python/Flask file, read each finding, rewrite the code, and show that the findings disappear while the app still works.

## Lab Title

Run Static Analysis — detecting dangerous Python coding patterns with Bandit and proving the corrected code passes the same scan.

## Objective

By the end of this lab you will be able to:

1. Explain what SAST is, where it fits in the secure SDLC, and what it cannot detect.
2. Run Bandit and (optionally) Semgrep on a local Python project.
3. Interpret severity, confidence, line number, and CWE references in a finding.
4. Show vulnerable code and corrected code for unsafe patterns such as `eval`, `shell=True`, `yaml.load`, and hardcoded credentials.
5. Write a verification test that proves the corrected code both passes SAST and behaves correctly.

The theory is in [[Static-Application-Security-Testing]] and [[Secure-Coding]].

## Difficulty Level

Beginner to intermediate. You should be able to read Python functions and use a terminal.

## Required Knowledge

You should understand:

- That SAST inspects code statically; it does not need the application to run.
- What a CWE (Common Weakness Enumeration) identifier is; see [[CWE]].
- The difference between a shell command string and an argument list passed to a process.
- Basic Flask routing.

## Required Tools

- Ubuntu 24.04 LTS VM or local machine with Python 3.11+, `python3-venv`, and `pip`.
- Bandit (`python -m pip install bandit`), a Python SAST tool from the Python Code Quality Authority.
- Optional: Semgrep (`python -m pip install semgrep`) for a second engine.
- A local Git repository for the project.
- A text editor.

All analysis runs locally. No application is exposed beyond `127.0.0.1`, and no external system is tested.

## Lab Environment

> [!warning]+ Isolate the lab
>
> Use a local VM or folder you control. The vulnerable code in this lab is intentionally unsafe and must never be deployed. Bind any Flask app to loopback only. Take a snapshot or folder backup before starting. Use dummy values only.

Assumed environment:

- OS: Ubuntu 24.04 LTS.
- Working folder: `~/appsec-lab/sast-lab`, a local Git repository.
- Venv: `~/appsec-lab/sast-lab/.venv`, ignored by Git.
- Network: none required for analysis; loopback only if the app is run.

## Network and System Architecture

SAST is an offline analysis step. It reads source files and produces a report; it does not send requests to the application.

```mermaid
flowchart LR
    A["Python source<br/>vulnerable app.py"] --> B["Bandit / Semgrep"]
    C["Rule packs<br/>Bxxx checks / CWE mappings"] --> B
    B --> D["Report:<br/>severity, line, CWE, message"]
    A --> E["Rewritten secure app.py"]
    E --> B
    B --> F["Clean report"]
    F --> G["Functional test confirms behaviour"]
```

The same analyser examines both versions. That is the point: a reduction in findings is attributable to the code change, not to a different tool.

## Safety Requirements

- Keep the vulnerable file inside the lab repository and never deploy it.
- Do not "fix" findings by suppressing them without understanding them; that hides risk rather than removing it.
- If you run the app, bind to `127.0.0.1` and use a timeout so it cannot linger.
- Mark sample output as illustrative; actual findings depend on the tool version and rules.
- Take a snapshot or backup first.

## Initial System State

Create the project and install the tools:

```bash
# Purpose: create the SAST lab project, venv, and local repository.
mkdir -p ~/appsec-lab/sast-lab
cd ~/appsec-lab/sast-lab
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install bandit flask pyyaml
git init -q
git config user.name "Lab User"
git config user.email "labuser@example.invalid"
printf '%s\n' '.venv/' '__pycache__/' '*.pyc' > .gitignore
```

Bandit is the analyser, Flask is the web framework, and PyYAML is included because one of the vulnerable patterns uses YAML parsing.

## Step-by-Step Procedure

1. Create a Python file containing several unsafe patterns.
2. Run Bandit and capture the findings.
3. Map each finding to a CWE and explain the real risk.
4. Rewrite the file with safe alternatives.
5. Re-run Bandit and confirm improvement.
6. Run a functional test to prove the app still works.
7. Commit and clean up.

## Commands and Scripts

Create the vulnerable file `app.py`:

```python
# app.py — VULNERABLE laboratory version. Unsafe patterns are intentional.
import os
import subprocess
import yaml
from flask import Flask, request

app = Flask(__name__)
PASSWORD = "P@ssw0rd-Lab-Only"  # dummy hardcoded credential

@app.route("/calc", methods=["POST"])
def calc():
    # VULNERABLE: eval executes arbitrary Python from user input.
    expression = request.form.get("expr", "")
    return str(eval(expression))

@app.route("/ping", methods=["POST"])
def ping():
    # VULNERABLE: shell=True with unsanitised input allows command injection.
    host = request.form.get("host", "")
    subprocess.run("ping -c 1 " + host, shell=True)
    return "ping attempted"

@app.route("/load", methods=["POST"])
def load():
    # VULNERABLE: yaml.load on untrusted data can instantiate arbitrary objects.
    data = request.form.get("yaml", "")
    obj = yaml.load(data, Loader=yaml.Loader)
    return str(obj)

@app.route("/admin")
def admin():
    # VULNERABLE: assert used for access control; removed under python -O.
    token = request.args.get("token", "")
    assert token == PASSWORD, "denied"
    return "secret area"

if __name__ == "__main__":
    app.run(host="127.0.0.1", port=5002, debug=False)
```

Run Bandit with a report file:

```bash
# Purpose: scan the vulnerable source and save a detailed report.
# -r recurses into folders; -f json selects machine-readable output.
bandit -r . -f json -o bandit-before.json --exclude .venv
```

`-r .` scans the current directory recursively. `-f json -o ...` writes structured output so the before/after counts can be compared. `--exclude .venv` avoids scanning third-party packages. For a shorter human-readable view, run `bandit -r app.py -v`.

Review the vulnerability classes Bandit typically reports here:

- `eval()` maps to CWE-95 (improper neutralisation of directives in dynamically evaluated code).
- `subprocess` with `shell=True` and a variable command maps to CWE-78 (OS command injection).
- `yaml.load` with an unsafe loader maps to CWE-502 (deserialization of untrusted data).
- Hardcoded password maps to CWE-798 (use of hard-coded credentials).
- `assert` for access control maps to CWE-617 or is flagged as a test-related issue.

Now the corrected version of the file:

```python
# app.py — CORRECTED laboratory version. Unsafe patterns removed.
import ipaddress
import os
import subprocess
import yaml
from flask import Flask, abort, request

app = Flask(__name__)
# FIX: credential comes from the environment; no default is supplied.
EXPECTED_TOKEN = os.environ["APP_ADMIN_TOKEN"]

@app.route("/calc", methods=["POST"])
def calc():
    # FIX: never evaluate user text. This lab only needs integer addition.
    a = request.form.get("a", "")
    b = request.form.get("b", "")
    if not (a.isdigit() and b.isdigit()):
        abort(400, "integers only")
    return str(int(a) + int(b))

@app.route("/ping", methods=["POST"])
def ping():
    # FIX: strict validation plus an argument list with shell=False.
    host = request.form.get("host", "")
    try:
        ipaddress.ip_address(host)  # raises ValueError unless a valid IP
    except ValueError:
        abort(400, "a valid IP address is required")
    subprocess.run(["ping", "-c", "1", host], shell=False, check=False)
    return "ping attempted"

@app.route("/load", methods=["POST"])
def load():
    # FIX: safe_load builds only plain Python types, never arbitrary objects.
    data = request.form.get("yaml", "")
    obj = yaml.safe_load(data)
    return str(obj)

@app.route("/admin")
def admin():
    # FIX: explicit conditional instead of assert, constant-time comparison.
    import hmac
    token = request.args.get("token", "")
    if not hmac.compare_digest(token, EXPECTED_TOKEN):
        abort(403)
    return "secret area"

if __name__ == "__main__":
    app.run(host="127.0.0.1", port=5002, debug=False)
```

Re-run the same scan:

```bash
# Purpose: confirm the unsafe patterns are gone from the corrected code.
bandit -r . -f json -o bandit-after.json --exclude .venv
python - <<'PY'
# Purpose: compare finding counts between the two scans.
import json
for label in ("before", "after"):
    data = json.load(open(f"bandit-{label}.json"))
    print(label, "findings:", len(data["results"]))
PY
```

The small Python snippet reads both JSON reports and prints counts. This is a verification check, not production code.

## Expected Output

Illustrative before-scan summary:

```text
# Example output (illustrative; counts depend on Bandit version)
>> Issue: [B307:eval] Use of possibly insecure function - consider using safer ast.literal_eval
   Severity: High   Confidence: High
   Location: app.py:12
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True
   Severity: High   Confidence: High
   Location: app.py:19
>> Issue: [B506:yaml_load] Use of unsafe yaml load
   Severity: Medium   Confidence: High
   Location: app.py:27
>> Issue: [B105:hardcoded_password_string] Possible hardcoded password
   Severity: Low   Confidence: Medium
   Location: app.py:8
```

Illustrative comparison output:

```text
# Example output (illustrative)
before findings: 5
after findings: 0
```

A small number of low-confidence findings may remain; investigate each rather than assuming the number must be zero.

## Technical Explanation

SAST analyses source code for patterns known to be dangerous. Bandit parses Python into an abstract syntax tree, then applies rules (named Bxxx) that look for calls such as `eval`, `subprocess` with `shell=True`, or unsafe deserialisation. Because it reads code rather than executing it, SAST can run early in development, before a test environment exists. That is its main advantage and is why it is a standard gate in the secure SDLC; see [[Secure-Software-Development-Lifecycle]].

Each finding carries severity (how bad if exploited), confidence (how sure the rule is), a location, and often a CWE reference. Understanding those fields matters. A high-severity, high-confidence finding such as `eval()` on request data is a real remote code execution risk. A low-confidence "possible hardcoded password" might be a test fixture. Triage means confirming each finding by reading the code around it.

The fixes illustrate general principles. `eval()` executes arbitrary Python, so the corrected route accepts only digits and computes a fixed operation. `shell=True` passes a string to a shell, where metacharacters such as `;` start new commands; the corrected route validates the input as an IP address with the standard `ipaddress` module and passes an argument list with `shell=False`, so no shell interpretation occurs. `yaml.load` with `yaml.Loader` can construct arbitrary objects; `yaml.safe_load` restricts construction to simple types. `assert` statements are removed when Python runs with optimisation, so access control must be a real conditional; `hmac.compare_digest` avoids timing leaks. These are the practical forms of [[Command-Injection-Fundamentals]], [[Insecure-Deserialization]], and [[Input-Validation]].

Limitations are significant. SAST cannot find problems that depend on runtime data, such as broken access control across a whole workflow, and it can flood developers with false positives. It is complementary to dynamic testing, described in [[Dynamic-Application-Security-Testing]] and exercised in [[Test-Input-Validation]].

## Verification Procedure

Beyond the scan comparison, verify behaviour. Start the corrected app with a lab-only token and test each route:

```bash
# Purpose: run the corrected app briefly and exercise the safe routes.
APP_ADMIN_TOKEN=lab-token-123 timeout 8s python app.py &
sleep 2
curl -s -X POST -d 'a=2&b=3' http://127.0.0.1:5002/calc
curl -s -X POST -d 'host=192.168.56.30' http://127.0.0.1:5002/ping
curl -s -o /dev/null -w '%{http_code}\n' 'http://127.0.0.1:5002/admin?token=wrong'
wait
```

Expected: `/calc` returns `5`; `/ping` returns `ping attempted`; the wrong admin token returns `403`. The functional check matters because a SAST-clean program could still be broken.

Run Bandit with a severity threshold as a gate:

```bash
# Purpose: fail the scan only on medium or higher severity findings.
bandit -r app.py -ll --exclude .venv
```

`-ll` raises the threshold to medium severity. A zero exit status confirms no medium or high findings.

## Common Errors

- Bandit reports findings inside `.venv`: add `--exclude .venv` or scan only `app.py`.
- `ModuleNotFoundError`: the venv is not active. Reactivate it.
- `KeyError: 'APP_ADMIN_TOKEN'` when starting the app: the environment variable is missing; supply the lab-only value as shown. This fail-closed behaviour is intentional.
- After the fix, Bandit still reports the old lines: make sure you edited the file that Bandit scans, and that you are in the right directory.

## Troubleshooting

If you need to see exactly which rule fired, use `bandit -r app.py -f txt -v` and search for the B-number in the Bandit documentation. If a low-confidence finding is a false positive, Bandit supports a `# nosec` comment with a short justification — but use it sparingly and always document why, because suppression is how real vulnerabilities get hidden. If Semgrep is installed, compare its findings with Bandit's; differing results usually reflect different rule sets rather than one tool being wrong.

## Security Observations

Static analysis shifts detection to the earliest, cheapest point in the lifecycle. It is most effective when combined with code review, described in [[Code-Review]], and with the secret and dependency scanning in [[Detect-Hardcoded-Secrets]] and [[Scan-Dependencies]]. No single tool covers all classes.

Treat SAST output as evidence, not as truth. A clean Bandit run does not mean the application is secure; the routes in the "corrected" file are simplified for teaching and a real application would need authentication, authorisation, rate limiting, and proper logging. Remember that security is a property of the whole system, as emphasised in [[Introduction-to-Application-Security]].

## Cleanup Procedure

```bash
# Purpose: remove the SAST lab project and all generated reports.
cd ~
rm -rf ~/appsec-lab/sast-lab
```

Confirm cleanup:

```bash
# Purpose: verify the lab folder is gone.
test ! -d ~/appsec-lab/sast-lab && echo "cleanup complete"
```

No running processes should remain because each app start used `timeout`. If you installed Bandit or Semgrep into a shared tool venv, you may keep them.

## Questions

1. What is the difference between SAST and dynamic testing, and why are both needed?
2. How do severity and confidence differ, and how should each affect triage?
3. Explain why `shell=False` with an argument list prevents command injection.
4. Why is `assert` unsuitable for access control in Python?
5. Give two limitations of SAST that mean a clean scan is not proof of security.

## References

- [Bandit documentation](https://bandit.readthedocs.io/) — Python Code Quality Authority, current. Accessed 2026-11-23.
- [Bandit test plugins (B-number reference)](https://bandit.readthedocs.io/en/latest/plugins/index.html) — Python Code Quality Authority, current. Accessed 2026-11-23.
- [OWASP Source Code Analysis Tools](https://owasp.org/www-community/Source_Code_Analysis_Tools) — OWASP, current. Accessed 2026-11-23.
- [CWE-78: OS Command Injection](https://cwe.mitre.org/data/definitions/78.html) — MITRE, current. Accessed 2026-11-23.
- [CWE-502: Deserialization of Untrusted Data](https://cwe.mitre.org/data/definitions/502.html) — MITRE, current. Accessed 2026-11-23.
- [Semgrep documentation](https://semgrep.dev/docs/) — Semgrep Inc., current. Accessed 2026-11-23.
