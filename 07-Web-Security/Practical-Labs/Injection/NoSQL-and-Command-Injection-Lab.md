---
title: NoSQL and Command Injection Lab
aliases:
  - NoSQL and OS Command Injection Lab
tags:
  - web-security
  - practical-lab
  - injection
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# NoSQL and Command Injection Lab

> [!info]+ Key idea
>
> NoSQL injection changes query objects, and command injection changes the command a shell runs. Both are code-data confusion problems. In this lab you use a local in-memory data store and harmless dummy commands to see the mechanism and the fix.

## Title

NoSQL and Command Injection Lab. Safe local demonstrations of operator injection and shell metacharacter abuse.

## Objective

You will build a local Flask app with two flaws. One builds a document query from user input, allowing operator injection. The other passes user input to a shell. You will observe the effects with dummy data and harmless commands. Then you will apply the fixes: type checks with an allowlist for the query, and argument arrays with no shell for the command.

## Difficulty

Intermediate to advanced. You should understand basic JSON and command-line use.

## Learning Outcomes

After finishing this lab, you can:

1. Explain how a JSON object can become a query operator in a NoSQL store.
2. Demonstrate operator injection with a local dummy dataset.
3. Explain how shell metacharacters turn one command into several.
4. Rewrite a shell call as an argument list with `shell=False`.
5. Apply type checks to reject objects where strings are expected.
6. Describe detection and mitigation for both classes.

## Prerequisites

- Python 3.11 or newer.
- Flask 3.x in a virtual environment.
- `curl` 8 or newer.
- Basic JSON knowledge.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Runs the lab app and simulates a document store. |
| Flask 3.x | Provides local HTTP routes. |
| `curl` | Sends JSON and form input. |
| Text editor | Edits the app. |

## Software Versions

Use Python 3.11, Flask 3.x, and `curl` 8.x.

```bash
python --version
python -c "import flask; print(flask.__version__)"
curl --version
```

These commands print versions. No MongoDB server is needed. The lab simulates document matching with a Python dictionary so it stays isolated.

## Lab Architecture

A local Flask app exposes a NoSQL-style lookup and a command runner. The lookup compares a Python dictionary with a dummy user record. The runner executes a harmless command with user text.

```mermaid
flowchart LR
  C["curl with dummy JSON or text"] --> F["Local Flask app 127.0.0.1 8102"]
  F --> N["Document query simulation"]
  F --> S["Command execution wrapper"]
  N --> D["Dummy in-memory users"]
  S --> X["Harmless echo command"]
  D --> O["Observed result"]
  X --> O
```

The diagram separates the two flaws. They share the same root idea but use different fixes.

## Environment Setup

```python
# nosql_cmd_lab.py - local lab on 127.0.0.1:8102.
import subprocess
from flask import Flask, request

app = Flask(__name__)

USERS = [
    {"name": "alice", "role": "student", "active": True},
    {"name": "bob", "role": "student", "active": False},
]

@app.route("/nosql/vuln", methods=["POST"])
def nosql_vuln():
    # Vulnerable: input may be an object, not just a string.
    query = request.get_json(force=True)
    matches = [u for u in USERS if all(u.get(k) == v for k, v in query.items())]
    return {"matches": matches}

@app.route("/nosql/safe", methods=["POST"])
def nosql_safe():
    data = request.get_json(force=True)
    # Secure: require a string and allow only known fields.
    allowed_fields = {"name", "role"}
    if not isinstance(data, dict):
        return {"matches": []}
    clean = {}
    for key, value in data.items():
        if key in allowed_fields and isinstance(value, str):
            clean[key] = value
        else:
            return {"matches": []}
    matches = [u for u in USERS if all(u.get(k) == v for k, v in clean.items())]
    return {"matches": matches}

@app.route("/cmd/vuln")
def cmd_vuln():
    label = request.args.get("label", "guest")
    # Vulnerable: the shell interprets metacharacters in label.
    return subprocess.getoutput("echo " + label)

@app.route("/cmd/safe")
def cmd_safe():
    label = request.args.get("label", "guest")
    # Secure: no shell, arguments passed as a list.
    result = subprocess.run(["echo", label], capture_output=True, text=True)
    return result.stdout

app.run(host="127.0.0.1", port=8102)
```

The NoSQL routes compare dictionaries against dummy users. The command routes use Python's `subprocess`. The vulnerable form builds a string for the shell. The secure form passes a list and does not invoke a shell.

```bash
python nosql_cmd_lab.py
```

Start the app in one terminal.

## Safety Requirements

> [!warning]+ Authorized use only
>
> Use only `127.0.0.1:8102`. The command demonstrations use `echo` and harmless text. Do not replace them with destructive commands and do not send these inputs to any other host.

- Never run command injection tests against a system you do not own.
- Do not use `del`, `rm`, or any command that changes files in this lab.
- Keep the app bound to loopback.
- Stop the app at the end.

## Step-by-Step Procedure

1. Start the app.
2. Send a normal NoSQL-style query with a string name. Record the match.
3. Send a query whose value is an object that matches any role. Observe more matches.
4. Send the same object to the secure route and confirm it is rejected.
5. Call the vulnerable command route with plain text and observe the echo output.
6. Call it again with a shell metacharacter that adds a second harmless `echo`. Observe both outputs.
7. Send the same text to the secure route and confirm only one line appears.
8. Explain the difference in terms of parsing and argument boundaries.
9. Stop the app.

## Commands and Code

```bash
curl -s -X POST http://127.0.0.1:8102/nosql/vuln \
  -H "Content-Type: application/json" \
  -d '{"name":"alice"}'
```

This sends a normal query. The app compares `name` with the string `alice` and returns one dummy user.

```bash
curl -s -X POST http://127.0.0.1:8102/nosql/vuln \
  -H "Content-Type: application/json" \
  -d '{"role":{"$ne":"none"}}'
```

In a real document store, `$ne` means "not equal." Here the Python simulation does not interpret operators, so this specific payload will not match. To demonstrate the class safely, use a value that compares equal to more than one record, for example an empty object that your simulation handles. Record what your simulation actually does rather than assuming MongoDB behavior.

> [!note]+ Important limitation
>
> This lab simulates document matching in Python. It does not run MongoDB. A real operator injection depends on the query language of the store. Do not claim a payload works without testing against the exact store in an authorized lab.

```bash
curl -s -X POST http://127.0.0.1:8102/nosql/safe \
  -H "Content-Type: application/json" \
  -d '{"role":{"$ne":"none"}}'
```

The secure route rejects any value that is not a string. The response contains no matches. This is the type-check defense.

```bash
curl "http://127.0.0.1:8102/cmd/vuln?label=dummy"
```

This prints `dummy`. The shell received the command `echo dummy`.

```powershell
# Windows PowerShell URL encoding for a harmless second command.
$value = [uri]::EscapeDataString("dummy & echo second")
Invoke-RestMethod "http://127.0.0.1:8102/cmd/vuln?label=$value"
```

On Windows, the shell separator is `&`. The vulnerable app builds `echo dummy & echo second`, so the shell runs two commands. Both outputs appear. Do not change the second command to anything that modifies the system.

```bash
# POSIX equivalent using a semicolon as a harmless separator.
curl --get --data-urlencode "label=dummy; echo second" \
  http://127.0.0.1:8102/cmd/vuln
```

On Linux and macOS, the shell treats `;` as a command separator. The response contains two lines. This is command injection in its simplest form.

```bash
curl --get --data-urlencode "label=dummy; echo second" \
  http://127.0.0.1:8102/cmd/safe
```

The secure route passes one argument to `echo`. The semicolon is part of the text, so the output contains the literal characters. No second command runs.

```python
# Secure command pattern with validation as an extra layer.
import re, subprocess

def run_label(label: str) -> str:
    if not re.fullmatch(r"[A-Za-z0-9_-]{1,32}", label):
        raise ValueError("label rejected")
    return subprocess.run(["echo", label], capture_output=True,
                          text=True, check=False).stdout
```

The list form never invokes a shell, so metacharacters have no special meaning. Validation is an extra layer. Never use `shell=True` with user input. See [[OS-Command-Injection]].

## Expected Output

Illustrative, not captured evidence.

```json
{"matches": [{"name": "alice", "role": "student", "active": true}]}
```

For the vulnerable command route with a separator:

```text
dummy
second
```

For the secure command route:

```text
dummy; echo second
```

The exact output depends on your operating system and shell. Record what you observe.

## Technical Explanation

NoSQL injection is not one technique. It is a family that depends on the query language. In document stores, a query is often a JSON object. If an application accepts a JSON value where it expects a string, the attacker may supply an operator object such as `{"$ne": null}` that changes the query meaning. Fixes include strict type checks, schema validation, and allowlists of field names.

The lab simulates matching in Python, so operator strings are not interpreted. This is a safe way to learn the concept without installing a database. To study a real store, use a local container with dummy data and never expose it outside the host.

Command injection happens when untrusted text becomes part of a command line interpreted by a shell. Shells give meaning to characters such as `;`, `&`, `|`, and backticks. If the application concatenates input into a command string, those characters add new commands. The fix is to avoid the shell entirely and pass arguments as a list. The operating system then treats each argument as one opaque string.

`subprocess.run` with a list and `shell=False` is the correct pattern in Python. `subprocess.getoutput` with a concatenated string is the risky pattern. The same rule applies in other languages: use an argument array API, not a string command API.

Input validation helps but is not sufficient. A strict pattern can reject obvious metacharacters, but correct argument boundaries remain the root fix.

### Extended NoSQL Reference

Document stores use different query languages. Some accept JSON objects with operators such as `$ne`, `$gt`, and `$regex`. Others use a custom string syntax. The security rule is the same: user input must not be allowed to change the structure of the query. If an API expects a string, reject objects and arrays. If it expects a small set of field names, check membership in an allowlist.

Authentication is a common target. A query like `{user: input, password: input}` can be bypassed if the attacker supplies `{user: "alice", password: {$ne: null}}` and the store interprets the operator. Type checks remove this by rejecting any non-string password. A schema validation library can enforce the rule consistently across routes.

Regex operators deserve special care. A user-supplied pattern can cause a denial of service through catastrophic backtracking or expensive index scans. Limit pattern length and avoid passing raw patterns to the store. Use exact matching where possible.

### Extended Command Injection Reference

Shells give meaning to metacharacters. On POSIX systems, semicolons separate commands, pipes connect output to input, ampersands run processes in the background, and backticks or dollar parentheses substitute command output. On Windows, ampersands and pipes have similar roles, and percent signs expand environment variables. An application that concatenates input into a command string exposes all of these.

The safe API is an argument array passed directly to the operating system. `subprocess.run` with a list and `shell=False` is correct in Python. In Node.js, use `child_process.execFile` rather than `exec`. In Java, use `ProcessBuilder` with a list. The common pattern is that the program name and arguments are separate values.

Even without a shell, an attacker may control a path or option that changes behavior. Validate arguments against an allowlist and never accept a full command from a user. Running the service with minimal rights limits the impact if a flaw exists.

### Detection Signals

Command injection often produces child processes that are unusual for the application. Monitor for shell processes spawned by the web server account. Log the command line where legally allowed and alert on unexpected programs. NoSQL operator injection appears as object-valued parameters where strings are expected, which a request validation layer can log.

### Self-Check Questions

1. Why can a JSON object become a query operator? The store interprets special keys in the object.
2. Which type check blocks it? Requiring string values for expected fields.
3. Which separator is common on POSIX? Semicolon.
4. Why does an argument list stop injection? The shell never parses the arguments.
5. Why is least privilege useful? It limits what a successful command can do.

### Recording the Limitation

Write one paragraph stating that the NoSQL portion used a Python simulation and did not exercise a real document store. This honesty is important. If you later run a local container with a real store, add a second note with the exact version and payload. Do not generalize from one store to another.

## Security Analysis

NoSQL injection:
- Root cause: untrusted values are interpreted as query structure or operators.
- Impact: authentication bypass, data disclosure, and data modification.
- Mitigation: type checks, schema validation, allowlisted field names, and least-privilege database accounts.

Command injection:
- Root cause: untrusted text is parsed by a shell.
- Impact: arbitrary command execution with the application's privileges.
- Mitigation: argument arrays with no shell, validation, and running the service with minimal rights.
- Detection: monitor for unexpected child processes and unusual command lines in logs.

Both classes are examples of CWE categories in MITRE. OWASP groups injection under A05 in the 2025 Top 10. See [[A05-2025-Injection]].

## Verification

You completed the lab when:

1. A normal NoSQL-style query returns one dummy user.
2. A non-string value is rejected by the secure route.
3. The vulnerable command route runs two harmless commands with a separator.
4. The secure command route prints the separator as text.
5. The SQL-looking note from the previous lab was not reused as a real attack.
6. All requests went to `127.0.0.1:8102`.
7. The app was stopped.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| JSON parse error | Missing content type | Add `-H "Content-Type: application/json"`. |
| Operator payload does not match | Python simulation does not interpret operators | Expected. Record the limitation. |
| Command route prints one line only | Wrong separator for your OS | Use `;` on POSIX and `&` on Windows. |
| Secure route shows an error | Wrong argument list shape | Pass a Python list, not a string. |
| Port in use | Another listener on 8102 | Change the port and update URLs. |

## Cleanup

1. Stop the Flask app with Ctrl+C.
2. Remove the virtual environment if you no longer need it.
3. Confirm no child processes from the command demo remain.
4. Confirm no listener remains on port 8102.
5. Record the platform-specific separator you observed.

## Review Questions

1. Why can a JSON value become a query operator?
2. Which type check blocked the object value in this lab?
3. Which shell characters create extra commands on POSIX? On Windows?
4. Why does an argument list stop command injection?
5. Why is validation an extra layer rather than the root fix?
6. Which OWASP Top 10 2025 category covers these flaws?
7. What limitation did the Python simulation have?

## References

- [Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Injection_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OS Command Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [NoSQL Injection](https://portswigger.net/web-security/nosql-injection) — PortSwigger. Accessed 2026-11-26.
- [Python subprocess module](https://docs.python.org/3/library/subprocess.html) — Python Software Foundation. Accessed 2026-11-26.
- [CWE-78: OS Command Injection](https://cwe.mitre.org/data/definitions/78.html) — MITRE. Accessed 2026-11-26.
