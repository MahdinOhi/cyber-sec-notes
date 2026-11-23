---
title: Scan Dependencies
aliases:
  - Dependency Scanning Lab
  - Software Composition Analysis Lab
tags:
  - system-security
  - application-security
  - sca
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Scan Dependencies

> [!info]+ Key idea
>
> Most modern applications are mostly other people's code. A vulnerable dependency is a vulnerability in your application even though you never wrote the flawed line. This lab uses `pip-audit` and OSV-Scanner on a local virtual environment with deliberately old pinned packages, then fixes the pins and proves the scan is clean.

## Lab Title

Scan Dependencies — using Software Composition Analysis (SCA) to find vulnerable packages in a local Python project and remediating them by upgrading with verification.

## Objective

By the end of this lab you will be able to:

1. Explain what Software Composition Analysis (SCA) is and why transitive dependencies matter.
2. Run `pip-audit` and OSV-Scanner against a local virtual environment.
3. Read a finding: package, installed version, advisory identifier, and fixed version.
4. Produce vulnerable and corrected `requirements.txt` pins and explain the change.
5. Re-run the scan and show a passing result plus a working application test.

The theory is in [[Software-Composition-Analysis]], [[Dependency-Security]], and [[Software-Bill-of-Materials]].

## Difficulty Level

Beginner to intermediate. You need Python virtual environments and basic `pip` usage.

## Required Knowledge

You should understand:

- That `requirements.txt` pins package versions so installs are repeatable.
- The difference between a direct dependency (you listed it) and a transitive dependency (a dependency of a dependency).
- What a CVE (Common Vulnerabilities and Exposures identifier) and an advisory database are; see [[CVE]].
- That "no findings" depends on the current state of the advisory database and can change over time.

## Required Tools

- Ubuntu 24.04 LTS VM or local machine with Python 3.11+, `python3-venv`, and `pip`.
- `pip-audit` (`python -m pip install pip-audit`) inside a separate tool virtual environment or the project venv.
- Optionally OSV-Scanner (`https://github.com/google/osv-scanner`) if you want a second tool.
- A local Git repository to hold the project files.
- Internet access only to your package index and advisory database while installing and scanning. No public host is scanned.

## Lab Environment

> [!warning]+ Isolate the lab
>
> Use a local VM or folder you control. This lab installs intentionally old package versions into an isolated venv — never into your system Python. Do not deploy the vulnerable versions anywhere, and never scan or connect to public systems. Take a VM snapshot or folder backup before starting.

Assumed environment:

- OS: Ubuntu 24.04 LTS.
- Working folder: `~/appsec-lab/dep-scan`, a local Git repository.
- Network: only outbound access to your configured package index and advisory service; the lab app, if run, binds to `127.0.0.1`.
- The venv lives inside the project folder and is ignored by Git.

## Network and System Architecture

The scanner reads the project's dependency list and the installed packages in the venv, compares them with an advisory database, and emits findings. No target system is probed.

```mermaid
flowchart LR
    A["requirements.txt<br/>pinned versions"] --> B["pip install into venv"]
    B --> C["pip-audit / OSV-Scanner"]
    D["Advisory database<br/>OSV / PyPI advisories"] --> C
    C --> E["Findings: package, version, advisory, fix"]
    A --> F["Corrected pins<br/>upgraded versions"]
    F --> C
    C --> G["Clean scan + passing app test"]
```

The upper branch shows the vulnerable state, the lower branch the corrected state. The advisory database is an external reference, not a scanned target. Findings can change as the database updates, which is why the date of the scan is recorded.

## Safety Requirements

- Keep all installs inside the venv; never use `sudo pip install`.
- The old package versions are for detection practice only. Do not expose an app that uses them beyond loopback.
- Do not invent advisory identifiers. Record exactly what your tool reports and mark sample output as illustrative.
- Keep the repository local; do not push vulnerable pins to a shared remote.
- Take a snapshot or backup first so you can return to a clean state.

## Initial System State

Create the project, venv, and repository:

```bash
# Purpose: create the dependency-scan lab project and its tools.
mkdir -p ~/appsec-lab/dep-scan
cd ~/appsec-lab/dep-scan
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install pip-audit
git init -q
git config user.name "Lab User"
git config user.email "labuser@example.invalid"
printf '%s\n' '.venv/' '__pycache__/' '*.pyc' > .gitignore
```

`pip-audit` is the scanner; installing it first means it is available before the vulnerable packages are added. `printf` writes three ignore rules, one per line.

## Step-by-Step Procedure

1. Write a `requirements.txt` pinned to deliberately old versions.
2. Install those versions into the venv.
3. Run `pip-audit` and record findings.
4. Optionally confirm with OSV-Scanner.
5. Upgrade the pins to current patched versions and reinstall.
6. Re-run the scan and a small functional test.
7. Commit the corrected state and clean up.

## Commands and Scripts

Create the vulnerable requirements file. These are intentionally outdated pins chosen only to produce findings in the lab:

```text
# requirements.txt — VULNERABLE laboratory pins (old versions, deliberately).
Flask==2.0.1
requests==2.19.0
```

Install them into the isolated environment:

```bash
# Purpose: install the vulnerable pins into the venv only.
python -m pip install -r requirements.txt
```

Expected: pip installs the packages and warns that newer versions exist. The warning is expected.

Run the dependency scan:

```bash
# Purpose: audit installed packages against known advisories.
# --strict exits non-zero if any vulnerabilities are found, useful for CI.
pip-audit --requirement requirements.txt --strict
```

`--requirement` tells pip-audit to read the pinned list (it can also scan the active environment). `--strict` makes any finding a failure, which is how you would enforce a policy in automation. Purpose: find known vulnerabilities; privileges: standard user; expected output: a table of findings and a non-zero exit status.

An equivalent OSV-Scanner run:

```bash
# Purpose: cross-check findings with a second advisory source.
osv-scanner --requirements requirements.txt
```

A minimal application to test that the corrected environment still works. Save as `app.py`:

```python
# app.py — tiny local app used to prove the upgraded environment is functional.
from flask import Flask
import requests  # imported to prove the dependency is present and importable

app = Flask(__name__)

@app.route("/")
def index():
    return "dependency scan lab app"

if __name__ == "__main__":
    # Loopback only; never expose a lab app to the network.
    app.run(host="127.0.0.1", port=5001, debug=False)
```

Now the corrected pins. Replace `requirements.txt` with current, patched minimum versions. Use versions that your package index reports as current at the time of the lab; the important property is "not the old vulnerable pins":

```text
# requirements.txt — CORRECTED laboratory pins.
# Values shown are illustrative; confirm current secure versions with
# `pip index versions <package>` before committing in a real project.
Flask>=3.0.3
requests>=2.31.0
```

Upgrade the environment:

```bash
# Purpose: install the corrected pins, replacing the old versions.
python -m pip install --upgrade -r requirements.txt
```

`--upgrade` tells pip to replace older installed versions. Then re-run the audit:

```bash
# Purpose: prove the corrected environment has no known findings.
pip-audit --requirement requirements.txt --strict
echo "exit=$?"
```

Finally, commit the corrected state:

```bash
# Purpose: record the fixed pins and app in the local repository.
git add requirements.txt app.py .gitignore
git commit -q -m "Upgrade vulnerable dependencies after SCA scan"
```

## Expected Output

Illustrative vulnerable scan output (exact advisories depend on the current database — treat identifiers as examples and verify with your tool):

```text
# Example output (illustrative; verify with your own pip-audit run)
Name      Installed Version  Advisory        Fixed Version
-------   -----------------  --------------  -------------
requests  2.19.0             CVE-2018-18074  2.20.0
Flask     2.0.1              (advisory varies by database) 2.2.5
Found 2 known vulnerabilities in 2 packages
```

Illustrative corrected scan output:

```text
# Example output (illustrative)
No vulnerabilities found
exit=0
```

If your tool reports a different count, that is fine: advisory databases change. Record the date and the exact tool output rather than memorising a number.

## Technical Explanation

Software Composition Analysis is the practice of identifying the third-party components in a codebase and checking them against vulnerability data. It exists because modern applications are assembled from libraries rather than written from scratch. A flaw in one library (for example, a URL-parsing bug that leaks an Authorization header on redirect) affects every application that uses the flawed version, even if that application's own code is correct.

The scan works in two stages. First the tool builds an inventory: from `requirements.txt`, from installed package metadata, or from a lock file. Second it matches each package name and version against advisory records such as OSV (a distributed vulnerability database) or PyPI advisories. A match is a candidate finding. The fixed version tells you the minimum version that resolves the issue. This is the practical side of [[Vulnerability-Discovery]] and [[Patch-Identification]].

Transitive dependencies are the hard part. Pinning Flask may pull in Werkzeug, Jinja2, and Click, each of which can have its own advisories. A lock file or `pip freeze > requirements.lock` captures the full resolved graph and makes scans reproducible; that artefact is a simple form of Software Bill of Materials, discussed in [[Software-Bill-of-Materials]].

Limitations matter. A scan only knows what the advisory database knows, so a brand-new flaw may be missed (a false negative). Version matching can flag a library that your code never calls on the vulnerable path (a practical false positive). And a clean scan is a snapshot: new advisories appear over time, so scanning must be continuous, as described in [[Continuous-Vulnerability-Monitoring]].

## Verification Procedure

Verify three things: the old versions are gone, the scan is clean, and the app still runs.

```bash
# Purpose: confirm installed versions match the corrected pins.
python -m pip show requests Flask | grep -E '^(Name|Version):'
```

The versions should be at or above the corrected minimums. Re-run the audit as above and confirm `exit=0`. Then start the app briefly and test it:

```bash
# Purpose: start the upgraded app and test that it still serves requests.
timeout 5s python app.py &
sleep 2
curl -s http://127.0.0.1:5001/
wait
```

Expected response: `dependency scan lab app`. If the app fails to import `requests`, the corrected install did not complete; re-run the install step.

## Common Errors

- `pip-audit: command not found`: install it in the active venv, or call it with `python -m pip_audit`.
- SSL or network errors during the audit: the tool must reach the advisory service. Check VM networking; do not disable certificate verification as a workaround.
- Findings remain after upgrade: a transitive dependency is still old. Use `pip-audit` without `--requirement` to scan the full environment and identify which package to upgrade.
- `ModuleNotFoundError` after upgrading: the app was started with the system Python instead of the venv Python. Reactivate the venv.

## Troubleshooting

Start with the inventory. `python -m pip list --format=freeze` shows exactly what is installed, which is often different from what you expected if a prior install left a version behind. If advisory lookups are inconsistent, record the tool version (`pip-audit --version`) and the scan date, because databases update continuously. If the app fails after upgrade, check the library's changelog — a major-version upgrade can change APIs, which is why real teams test before deploying; see [[Dependency-Updates]] and [[Patch-Testing]].

## Security Observations

Dependency risk is supply-chain risk. An attacker who compromises a popular library can reach every downstream user, so SCA is a core control in [[Supply-Chain-Security]]. But SCA is not the same as code review: a clean scan says nothing about a backdoor that has no advisory yet. Combine it with pinning, lock files, provenance checks, and the secret scanning in [[Detect-Hardcoded-Secrets]].

Consider the operational trade-off. Upgrading quickly reduces known risk but can break functionality; waiting reduces breakage but extends exposure. The disciplined answer is to test upgrades in the lab, then roll out with verification and rollback as described in [[Patch-Lifecycle]]. This lab is that cycle in miniature.

## Cleanup Procedure

```bash
# Purpose: remove the dependency-scan lab from the VM.
cd ~
rm -rf ~/appsec-lab/dep-scan
```

If you installed `pip-audit` or OSV-Scanner globally, leave them (harmless) or remove them with the method used to install. Because the vulnerable packages lived only inside the deleted venv, no system Python was affected. Verify cleanup with:

```bash
# Purpose: confirm the lab project is gone.
test ! -d ~/appsec-lab/dep-scan && echo "cleanup complete"
```

## Questions

1. What is the difference between a direct and a transitive dependency, and why do both matter for SCA?
2. Why can a finding from `pip-audit` change between two scans days apart with no code change?
3. What does `--strict` add to an audit command in an automation context?
4. Give one reason a vulnerability matcher might produce a false positive.
5. Why must security testing happen before deploying an upgraded dependency?

## References

- [pip-audit documentation](https://pip-audit.readthedocs.io/) — Python Packaging Authority, current. Accessed 2026-11-23.
- [OSV: Open Source Vulnerabilities](https://osv.dev/) — Google / OSV contributors, current. Accessed 2026-11-23.
- [OSV-Scanner documentation](https://google.github.io/osv-scanner/) — Google, current. Accessed 2026-11-23.
- [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/) — OWASP, current. Accessed 2026-11-23.
- [pip documentation: requirements files](https://pip.pypa.io/en/stable/reference/requirements-file-format/) — Python Packaging Authority, current. Accessed 2026-11-23.
- [NIST SP 800-161 Rev. 1: Supply Chain Risk Management](https://doi.org/10.6028/NIST.SP.800-161r1) — NIST, 2022. Accessed 2026-11-23.
