---
title: Detect Hardcoded Secrets
aliases:
  - Secret Scanning Lab
  - Finding Hardcoded Credentials Lab
tags:
  - system-security
  - application-security
  - secrets
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Detect Hardcoded Secrets

> [!info]+ Key idea
>
> A password or API key written directly into source code is a secret that leaks the moment the code is shared. In this lab you will create a local Git repository that deliberately contains dummy secrets, find them with a scanner and a simple pattern check, then fix the code to read secrets from environment variables and prove the scan comes back clean.

## Lab Title

Detect Hardcoded Secrets — finding credentials committed to a local repository and replacing them with environment-based configuration.

## Objective

By the end of this lab you will be able to:

1. Explain why hardcoded secrets are dangerous and how they leak through version control.
2. Use a secret scanner (GitLeaks) and a small Python pattern check against a local repository.
3. Show vulnerable code containing dummy secrets and corrected code that loads them from environment variables.
4. Write a test that proves the literal secrets are gone and the application still works.
5. Follow safe handling practices so no real credential ever enters a lab file.

The theory behind this lab is in [[Secrets-Detection]] and [[Secrets-Management]].

## Difficulty Level

Beginner to intermediate. Python basics and basic Git commands are enough.

## Required Knowledge

You should understand:

- That a Git repository records every version of every file, so deleting a secret from the latest commit does not remove it from history.
- What an environment variable is: a named value supplied to a process by the operating system, often used for configuration.
- Basic Python string handling and regular expressions.
- The concept described in [[Supply-Chain-Security]] that leaked credentials let an attacker bypass normal access controls.

## Required Tools

- Ubuntu 24.04 LTS VM or a local development machine, with Python 3.11+, `python3-venv`, `pip`, and `git`.
- A virtual environment (venv) so dependencies stay isolated.
- GitLeaks (a secret scanner). Install from the official release or with `go install` if Go is present; a Python fallback is provided if you cannot install it.
- A text editor.

All work happens in a local Git repository. Never push this repository to a public remote.

## Lab Environment

> [!warning]+ Isolate the lab
>
> Use a local VM or a local folder on a machine you control. Do not connect the repository to any remote. Use only dummy values such as `P@ssw0rd-Lab-Only` and `lab-api-key-0000`. Never place a real token, private key, or cloud credential in the repository, even temporarily. Take a VM snapshot or a folder backup before starting if you want a clean rollback.

Assumed environment:

- OS: Ubuntu 24.04 LTS (Windows commands differ only in venv activation; noted where relevant).
- Working folder: `~/appsec-lab` containing a Git repository `~/appsec-lab/vuln-app`.
- Network: none required; the Flask app, if run, binds to `127.0.0.1` only.

## Network and System Architecture

The lab is entirely local. A repository holds source files with dummy secrets. A scanner reads those files (and Git history) and reports findings. After the fix, the same scanner reads environment-variable references instead of literals.

```mermaid
flowchart LR
    A["Local Git repo<br/>vuln-app"] --> B["Source files with<br/>dummy secret literals"]
    B --> C["GitLeaks / Python<br/>pattern scanner"]
    C --> D["Findings report"]
    A --> E["Fix: os.environ<br/>references + .env.example"]
    E --> F["Rescan"]
    F --> G["Clean result + passing test"]
```

The left side is the vulnerable state; the lower branch is the corrected state. The scanner is the same in both runs, which is what makes the comparison meaningful.

## Safety Requirements

- Keep the repository local; do not add a remote or push.
- Use dummy secrets only. The values in this lab are invented and have no valid service behind them.
- Do not run the scanner against directories outside the lab. Secret scanners can read anything your user can read.
- If you commit dummy secrets, understand that they remain in Git history. The cleanup section shows how to reset the lab repository safely.
- Never reuse a lab secret on a real system.

## Initial System State

Prepare the virtual environment and repository:

```bash
# Purpose: create the lab folder, a venv, and a local Git repository.
mkdir -p ~/appsec-lab/vuln-app
cd ~/appsec-lab/vuln-app
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
git init -q
git config user.name "Lab User"
git config user.email "labuser@example.invalid"
```

`python3 -m venv .venv` creates an isolated Python environment in `.venv`. `source .venv/bin/activate` activates it (on Windows PowerShell, use `.venv\Scripts\Activate.ps1`). `git init` creates a repository; setting a local user name and a `.invalid` email (a reserved example-only domain) avoids commit errors without identifying a real person.

Confirm the tools:

```bash
# Purpose: verify Python, pip, and Git are available.
python --version
git --version
gitleaks version 2>/dev/null || echo "GitLeaks not installed - Python fallback will be used"
```

## Step-by-Step Procedure

1. Create a Flask application file that contains dummy hardcoded secrets.
2. Create a `.gitignore` and commit the vulnerable version.
3. Run the secret scanner and record findings.
4. Rewrite the code to read secrets from environment variables.
5. Run a Python check and the scanner again.
6. Write and run a test proving the fix.
7. Clean up.

## Commands and Scripts

Create the vulnerable application `app.py`:

```python
# app.py — VULNERABLE laboratory version. Contains dummy secrets on purpose.
from flask import Flask

app = Flask(__name__)

# VULNERABLE: secrets are literals in source code.
# In a real project these would be live credentials and would leak via Git.
app.config["SECRET_KEY"] = "hardcoded-lab-key-1234"
DATABASE_PASSWORD = "P@ssw0rd-Lab-Only"
API_TOKEN = "lab-api-key-0000"

@app.route("/")
def index():
    return "Lab endpoint is running"

if __name__ == "__main__":
    # Bind to loopback only: never expose a lab app to the network.
    app.run(host="127.0.0.1", port=5000, debug=False)
```

Install Flask into the venv and commit:

```bash
# Purpose: install Flask locally and record the vulnerable version in Git.
python -m pip install "flask==3.0.3"
cat > .gitignore <<'EOF'
.venv/
__pycache__/
*.pyc
EOF
git add app.py .gitignore
git commit -q -m "Vulnerable lab app with dummy hardcoded secrets"
```

`cat > .gitignore` writes ignore rules so the virtual environment and Python bytecode are not tracked. The heredoc (`<<'EOF'`) feeds multiple lines into the file.

Now run GitLeaks against the repository:

```bash
# Purpose: scan the local repository for secret-like strings.
# --no-banner keeps output short; the default scans files and Git history.
gitleaks detect --source . --no-banner --report-path gitleaks-report.json
```

`--source .` selects the current repository. `--report-path` writes findings to a JSON file. GitLeaks exits with a non-zero status when it finds secrets, which is useful in automation.

If GitLeaks is unavailable, use this small Python pattern check. Save as `scan_secrets.py`:

```python
# scan_secrets.py — minimal lab-only secret pattern check.
# Not a replacement for a production scanner, but enough to teach the idea.
import re
import sys
from pathlib import Path

# Patterns look for common secret shapes. They intentionally match our dummy values.
PATTERNS = {
    "generic secret assignment": re.compile(
        r"(?i)(secret|password|token|api[_-]?key)\s*[=:]\s*['\"][^'\"]{6,}['\"]"
    ),
}

def scan(path: Path) -> list[str]:
    findings = []
    for file in path.rglob("*"):
        if not file.is_file():
            continue
        if any(part in {".venv", ".git", "__pycache__"} for part in file.parts):
            continue
        try:
            text = file.read_text(encoding="utf-8")
        except (UnicodeDecodeError, OSError):
            continue
        for name, pattern in PATTERNS.items():
            for match in pattern.finditer(text):
                findings.append(f"{file}: {name}: {match.group(0)}")
    return findings

if __name__ == "__main__":
    hits = scan(Path(sys.argv[1] if len(sys.argv) > 1 else "."))
    print("\n".join(hits) if hits else "No secret-like strings found")
    sys.exit(1 if hits else 0)
```

The script walks the repository with `Path.rglob`, skips dependency and Git folders, and applies a case-insensitive regular expression that matches assignments such as `SECRET_KEY = "..."`. Exiting 1 on findings makes it scriptable.

Now the corrected version. Replace the secret lines in `app.py` with environment lookups:

```python
# app.py — CORRECTED laboratory version. Secrets come from the environment.
import os
from flask import Flask

app = Flask(__name__)

# FIX: required secrets have no default, so the app fails closed if misconfigured.
app.config["SECRET_KEY"] = os.environ["APP_SECRET_KEY"]
DATABASE_PASSWORD = os.environ["APP_DB_PASSWORD"]
API_TOKEN = os.environ["APP_API_TOKEN"]

@app.route("/")
def index():
    return "Lab endpoint is running"

if __name__ == "__main__":
    app.run(host="127.0.0.1", port=5000, debug=False)
```

Also add a template file that documents the variable names without revealing values:

```bash
# Purpose: create a safe template showing required variable names only.
cat > .env.example <<'EOF'
# Copy to a private .env file and fill with lab-only values. Never commit real values.
APP_SECRET_KEY=
APP_DB_PASSWORD=
APP_API_TOKEN=
EOF
```

## Expected Output

Illustrative GitLeaks finding before the fix:

```text
# Example output (illustrative)
Finding: Generic API Key
File: app.py
Line: 7
Secret: lab-api-key-0000
```

Illustrative Python scanner output before the fix:

```text
# Example output (illustrative)
app.py: generic secret assignment: SECRET_KEY = "hardcoded-lab-key-1234"
app.py: generic secret assignment: DATABASE_PASSWORD = "P@ssw0rd-Lab-Only"
app.py: generic secret assignment: API_TOKEN = "lab-api-key-0000"
```

After the fix, both tools should report no findings in the working tree. GitLeaks may still report the original strings in the earlier commit history; that is expected and is discussed below.

## Technical Explanation

Hardcoded secrets are credentials embedded in source code. They are dangerous because source code is copied widely: into version control, build artifacts, container images, and developer laptops. A single public repository can expose a live key to automated scanners within minutes. Unlike a compromised password, a leaked key often cannot be "reset" without changing every system that trusts it. The root cause is mixing configuration (which changes per environment) with code (which does not).

The corrected pattern separates the two. `os.environ["APP_SECRET_KEY"]` reads a value supplied at runtime. Using subscript access rather than `os.environ.get("APP_SECRET_KEY", "default")` is deliberate: if the variable is missing, the application raises an error at startup instead of running with a weak fallback. This is the fail-safe defaults principle discussed in [[Fail-Safe-Defaults]]. In production, the environment would be populated by a secrets manager or orchestration platform; see [[Secrets-Management]].

Two limitations deserve attention. First, a scanner that checks only the working tree misses secrets in Git history. A real remediation must rotate the exposed credential and, if required, rewrite history. Second, pattern scanners produce false positives (a test string that looks like a key) and false negatives (a secret with an unusual format). scanners are a safety net, not proof of absence; [[Secrets-Detection]] explains this trade-off.

## Verification Procedure

Prove the literal strings are gone from the working tree:

```bash
# Purpose: confirm no dummy secret literals remain in current source files.
python scan_secrets.py . ; echo "exit=$?"
grep -R "P@ssw0rd-Lab-Only\|lab-api-key-0000\|hardcoded-lab-key-1234" \
     --exclude-dir=.venv --exclude-dir=.git . || echo "No literals found"
```

Both should indicate no findings. Then prove the corrected app still starts when the environment is supplied, using a timeout so it cannot run forever:

```bash
# Purpose: start the fixed app with lab-only environment values and confirm it binds.
APP_SECRET_KEY=lab-secret-value APP_DB_PASSWORD=lab-db-value APP_API_TOKEN=lab-token-value \
  timeout 5s python app.py
```

In a second terminal, while the app runs, confirm the loopback binding:

```bash
# Purpose: verify the app answers only on localhost.
curl -s http://127.0.0.1:5000/
```

Expected: `Lab endpoint is running`. Attempting `curl http://<VM-host-IP>:5000/` from another machine should fail because the app binds to `127.0.0.1`.

Finally, test the fail-closed behaviour by starting with no environment variables; the app should raise a `KeyError` rather than run.

## Common Errors

- `ModuleNotFoundError: No module named flask`: the venv is not activated. Run `source .venv/bin/activate` again.
- GitLeaks reports secrets even after the fix: it is scanning history. This is correct behaviour. For the lab, note that history still contains the dummy values; a real incident requires credential rotation.
- `KeyError: 'APP_SECRET_KEY'`: you started the app without the environment variables. This is the intended fail-closed result, not a bug.
- The Python scanner flags `.env.example`: the template has no values, so this should not happen; if it does, check that no value accidentally followed the `=`.

## Troubleshooting

If GitLeaks will not install, the Python scanner is sufficient for the learning objective; the important idea is that automated pattern detection exists and can be run locally. If the regular expression misses one of your test strings, inspect it with `re.findall` in an interactive Python session and adjust the pattern—this is exactly how real detection rules are tuned.

If `curl` cannot reach the app, confirm it is still running within the 5-second timeout and that no firewall rule on the VM blocks loopback. Remember the app is intentionally short-lived.

## Security Observations

A leaked secret is an authentication bypass: it grants access without going through the normal login controls, which is why this class of bug frequently appears in supply-chain incidents discussed in [[Supply-Chain-Security]]. Detection in source is one layer; other layers are secret scanning on commit (pre-commit hooks), rotation policies, and short-lived credentials. No single layer is sufficient.

Consider the history problem carefully. A common mistake is to "fix" a leaked secret by editing the file and committing again. The old value remains in earlier commits and in any clone. The correct response is to rotate the credential first, then decide whether history rewriting is warranted. For this lab the values are dummy, so simple deletion of the lab folder is adequate cleanup.

## Cleanup Procedure

```bash
# Purpose: remove the entire lab repository and its dummy secrets from the VM.
cd ~
rm -rf ~/appsec-lab
```

If you installed GitLeaks system-wide, you may leave it installed (it is harmless) or remove it with the same package method used to install it. Confirm no lab folder remains:

```bash
# Purpose: verify cleanup.
test ! -d ~/appsec-lab && echo "cleanup complete"
```

Because every secret in this lab was a dummy value with no real service, no credential rotation is needed. On a real system, rotation would be mandatory.

## Questions

1. Why does editing a file to remove a secret not remove it from a Git repository?
2. What is the security benefit of `os.environ["KEY"]` over `os.environ.get("KEY", "default")`?
3. Give one example each of a false positive and a false negative for a secret scanner.
4. Why should the lab app bind to 127.0.0.1 rather than 0.0.0.0?
5. In a real incident, what must happen before history rewriting is considered?

## References

- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [GitLeaks documentation](https://github.com/gitleaks/gitleaks) — GitLeaks contributors, current. Accessed 2026-11-23.
- [Python venv documentation](https://docs.python.org/3/library/venv.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [Flask documentation: Configuration](https://flask.palletsprojects.com/en/stable/config/) — Pallets Projects, current. Accessed 2026-11-23.
- [Git documentation: gitignore](https://git-scm.com/docs/gitignore) — Git contributors, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
