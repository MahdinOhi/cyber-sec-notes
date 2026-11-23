---
title: Secure Coding
aliases:
  - Secure Coding Practices
  - Defensive Programming
tags:
  - system-security
  - application-security
  - coding
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Secure Coding

> [!info]+ Key idea
>
> Secure coding is the set of habits that make software handle hostile input and unexpected states safely: validate at boundaries, use APIs that are safe by construction, avoid assembling instructions from data, fail closed with minimal error detail, and keep secrets and excessive privilege out of code. These habits are language-agnostic; only the specific APIs change.

> [!warning]+ Authorized-lab scope
>
> All vulnerable snippets below are teaching examples. Run them only in a local virtual environment or container on an isolated host-only network, using dummy data such as `labuser` and `P@ssw0rd-Lab-Only`. Never point them at a real service or real user data.

## What secure coding is, and what it is not

Secure coding is not a special dialect of programming. It is ordinary programming with a different default question. Instead of asking only "what happens when the user does what I expect?", the secure programmer also asks "what happens when the user, or another system, does something I did not expect?"

Most serious application flaws come from a small number of repeated mistakes:

- Treating data as instructions. Text from a user becomes part of a SQL statement, a shell command, or an HTML page.
- Trusting a boundary. A value arriving from a browser, a file, or a third-party API is used without checking.
- Failing open. An error or missing configuration leaves access allowed or a safe check skipped.
- Leaking information. An error message, a verbose response, or a log entry reveals internal details.
- Holding too much power. Code runs with more privilege than it needs, or embeds a secret that grants broad access.

Secure coding addresses each with a concrete habit. The OWASP Secure Coding Practices Quick Reference Guide is a compact checklist of these habits, and the cheat sheets give language-specific detail.

## Principle 1: Validate at every trust boundary

A trust boundary is a point where data comes from somewhere the code does not fully control. Anything from outside the function's own trusted logic is suspect: HTTP parameters, headers, cookies, uploaded files, environment variables, messages from a queue, responses from another service, and even rows in a database written by a different user.

The rule is to validate as early as possible and as close to the boundary as possible, using allowlisting (define what is permitted and reject everything else) rather than denylisting (try to list bad values and block them). Allowlisting wins because the set of bad values is effectively infinite, while the set of valid values for a given field is usually small.

Validation needs several kinds of checks:

- Type: is this value an integer where an integer is expected?
- Length and range: is it within the allowed size or numeric bounds?
- Format: does it match the expected pattern, such as an email address or a date?
- Semantics: does it make sense in context, such as an order quantity greater than zero?
- Canonical form: after decoding, is it still valid? Attackers double-encode values to slip past naive filters.

Details and corrected code are in [[Input-Validation]]. The secure coding takeaway is to make a habit of naming the boundary in code, so the validation is not forgotten.

## Principle 2: Use safe APIs that separate code from data

The strongest fixes are structural: choose an API where user data cannot become instructions at all.

- Database access: use parameterised queries or an object-relational mapper (ORM) instead of string concatenation. A parameter is sent to the database separately from the query text, so the database never interprets it as SQL.

- Operating-system commands: avoid the shell entirely. Pass an argument list to the process, not a command string that the shell parses. Where a shell is unavoidable, escape every argument with a language-provided quoting function.

- HTML output: use a template engine that escapes by default, and choose the encoding for the output context. See [[Output-Encoding]].

- File paths: never build a path by concatenating user input. Map an identifier to a known path server-side, or resolve the final path and verify it stays within an allowed root.

- Deserialisation: avoid deserialising objects from untrusted sources with formats that can instantiate arbitrary types. Use a data-only format such as JSON with a schema check. See [[Insecure-Deserialization]].

The pattern in every case is the same: keep the instruction and the data in separate channels. When code glues them together with string concatenation, injection is possible by construction.

## Principle 3: Fail closed and handle errors carefully

"Fail closed" means that when something goes wrong, the system defaults to the secure state: deny access, stop processing, and report a generic error. The opposite, fail open, means an error leaves the door unlocked.

Error handling has two goals that pull in different directions. Developers want detail for debugging; users and attackers should not get internals. The resolution is to give the user a generic message and log the detail privately.

Requirements for safe error handling:

- Return a generic message to the client, such as "Unable to complete request." Avoid stack traces, SQL text, file paths, and library versions.
- Log the detail server-side with enough context to diagnose: what failed, when, for which request identifier, and from which source address. See [[Logging-Security]].
- Do not leak information through differences in response. A login form should give the same message and a similar response time for unknown user and wrong password.
- Clean up resources on failure so that an error does not leave a partial transaction or a locked file.
- Avoid swallowing errors. Catching an exception and doing nothing can hide a security check that did not run.

## Principle 4: Minimise privilege and exposure in code

- Run with the least privilege the task needs. A function that reads a configuration file does not need write access to it.
- Do not embed credentials, API keys, or private keys in source. Load them from a secret manager or environment injected at runtime. See [[Secrets-Detection]].
- Keep debug mode off in production. Debug pages and stack traces are an information goldmine.
- Remove or protect unused endpoints, test routes, and development headers.
- Set restrictive defaults on security-relevant options: cookie flags, CORS policy, HTTP headers, and file permissions.

## Principle 5: Keep the code simple and reviewable

Complexity hides mistakes. A short function with one clear responsibility is easier to review for security than a long function with five branches and implicit state. Prefer well-understood library routines over hand-written cryptography, parsing, and escaping. When a hand-written routine is unavoidable, document why and cover it with tests.

## Worked example 1: SQL injection in Python

The scenario is a lab-only function that looks up a user by name. The database contains a dummy user `labuser`.

Vulnerable code:

```python
# VULNERABLE - lab demonstration only, never use on a real system
import sqlite3

def find_user(username):
    conn = sqlite3.connect("lab_users.db")
    cur = conn.cursor()
    query = "SELECT id, email FROM users WHERE name = '" + username + "'"
    cur.execute(query)
    return cur.fetchall()
```

Why it is vulnerable, line by line:

- `sqlite3.connect` opens a local lab database. In a real application this would be a network database with broader consequences.
- `query = ... + username + ...` concatenates the untrusted parameter directly into SQL text. This is the root cause: data and instruction share one channel.
- `cur.execute(query)` sends the combined string to the database, which parses it as SQL.
- `cur.fetchall()` returns whatever the altered query produced.

In an authorised lab, an attacker could supply a value such as `' OR '1'='1` to make the condition always true and return every row. A more dangerous payload could append a second statement to modify data, depending on the database driver. The point is that the attacker controls the structure of the query, not just a value.

Corrected code:

```python
# CORRECTED - parameterised query
import sqlite3

def find_user(username):
    conn = sqlite3.connect("lab_users.db")
    cur = conn.cursor()
    query = "SELECT id, email FROM users WHERE name = ?"
    cur.execute(query, (username,))
    return cur.fetchall()
```

What changed:

- The query text is now a fixed string containing a placeholder `?`. No user data is ever concatenated into it.
- `cur.execute(query, (username,))` passes the value as a separate parameter. The database driver binds it as data, so quote characters in the input cannot alter the statement structure.
- A defensive addition would be a length check on `username` before the query, and a check that exactly one row is expected, but the injection flaw itself is removed structurally.

How to test the fix in the lab:

```python
# Test harness (pytest style), lab only
def test_injection_is_neutralised():
    assert find_user("labuser")  # normal lookup still works
    assert find_user("' OR '1'='1") == []  # no rows leaked
```

Run with `pytest -q` inside the lab virtual environment. The first assertion proves the feature still works; the second proves the malicious input is treated as a literal name that no user has, so no rows are returned. A stronger test creates two dummy users and asserts that only the matching one is returned.

## Worked example 2: Command injection in Python

Vulnerable code:

```python
# VULNERABLE - lab demonstration only
import os

def ping_host(host):
    os.system("ping -c 1 " + host)
```

Why it is vulnerable: `os.system` passes the string to a shell, which interprets metacharacters. An attacker who controls `host` can append `; cat /etc/passwd` (in the lab) and the shell runs a second command. Even a hostname with a space or semicolon can change behaviour. The root cause is again concatenation of untrusted data into an instruction channel, here a shell command.

Corrected code:

```python
# CORRECTED - no shell, argument list, allowlisted host
import ipaddress
import subprocess

def ping_host(host):
    ipaddress.ip_address(host)  # raises ValueError for anything not a valid IP
    result = subprocess.run(
        ["ping", "-c", "1", host],
        capture_output=True,
        text=True,
        timeout=3,
        check=False,
    )
    return result.returncode
```

Line by line:

- `ipaddress.ip_address(host)` validates that the input is a valid IP address. This is an allowlist: only well-formed IPs pass; a string with a semicolon raises `ValueError` and never reaches the process.
- `subprocess.run` with a list does not invoke a shell, so metacharacters in the list elements have no special meaning.
- `capture_output=True` collects output instead of printing it; `text=True` decodes it.
- `timeout=3` prevents a slow host from hanging the application, a small availability control.
- `check=False` means a non-zero return code does not raise; the function returns it to the caller, which can decide what to do.

How to test: call `ping_host("192.168.56.10")` against a lab host and expect `0`; call `ping_host("127.0.0.1; echo leaked")` and expect a `ValueError` before any command runs. The second test proves validation happens before execution.

## Worked example 3: Unsafe DOM update in JavaScript

The scenario is a browser page that greets a user by name taken from the URL.

Vulnerable code:

```javascript
// VULNERABLE - lab demonstration only
const params = new URLSearchParams(window.location.search);
const name = params.get("name");
document.getElementById("greeting").innerHTML = "Hello, " + name;
```

Why it is vulnerable: `innerHTML` parses its argument as HTML. If `name` contains `<img src=x onerror=...>`, the browser treats it as markup and may execute script. This is DOM-based cross-site scripting (XSS). The root cause is writing untrusted data into an HTML-parsing sink.

Corrected code:

```javascript
// CORRECTED - textContent treats input as text, never markup
const params = new URLSearchParams(window.location.search);
const name = params.get("name") || "guest";
document.getElementById("greeting").textContent = "Hello, " + name;
```

What changed:

- `textContent` writes a text node rather than parsing HTML, so any markup in `name` is displayed literally and cannot execute.
- The `|| "guest"` fallback avoids showing "null" when the parameter is missing, a small robustness improvement.

If HTML markup is genuinely required, the correct approach is a maintained sanitisation library or a template that escapes by default, never manual string replacement. Context matters: encoding for an HTML body is different from encoding for an attribute, a script block, or a URL. See [[Output-Encoding]] and [[Cross-Site-Scripting-Fundamentals]].

How to test in the lab: load the page with `?name=<img src=x onerror=alert(1)>` in a local test browser and confirm that the literal text appears and no dialog opens. Then load it with a normal name and confirm the greeting still renders. Automated tests can use a browser-testing framework to assert that no script node was created.

## Error handling example: leaking versus protecting

Vulnerable Python Flask-style handler:

```python
# VULNERABLE - lab demonstration only
@app.route("/login", methods=["POST"])
def login():
    user = get_user(request.form["username"])
    if user is None:
        return "No such user: " + request.form["username"], 404
    if not check_password(user, request.form["password"]):
        return "Wrong password for " + user.name, 403
    return "ok"
```

The two error branches reveal whether an account exists and echo user-supplied text into the response. An attacker can enumerate accounts, and the reflected username may create an XSS path if the response is rendered as HTML.

Corrected approach:

```python
# CORRECTED - generic response, detail logged privately
@app.route("/login", methods=["POST"])
def login():
    user = get_user(request.form["username"])
    if user is None or not check_password(user, request.form["password"]):
        log.info("failed login", extra={"source": request.remote_addr})
        return "Invalid credentials", 401
    return "ok"
```

Changes: one generic response for both failure cases, a private log entry for diagnosis, and no reflection of user input. In production, add rate limiting and a constant-time dummy hash for unknown users to reduce response-time differences; that deeper treatment is in [[Authentication-Security]].

## Secure coding standards and checklists

A team does not rely on memory. It adopts a standard and enforces it through review and tooling.

- OWASP Secure Coding Practices Quick Reference Guide: a short checklist covering input validation, authentication, session management, output encoding, database access, file handling, and error handling.
- OWASP ASVS: a deeper set of verification requirements with levels, useful for deciding how much rigor a system needs.
- Language-specific guides such as CERT secure coding standards where relevant, and the framework's own security guidance.
- Static analysis rules that encode the standard automatically; see [[Static-Application-Security-Testing]].

A useful personal habit is a short pre-commit checklist: did I validate every new input, use parameterised access, avoid shell string building, escape output, remove debug artefacts, and avoid secrets in the diff? Over time this becomes automatic.

## Common mistakes

- Denylisting instead of allowlisting. A filter that blocks `<script>` misses `<ScRiPt>` and dozens of alternatives.
- Validating on the client only. Client-side checks are convenience; the server must repeat them because the client is controlled by the attacker.
- Sanitising after use rather than at the boundary. Validation must happen before the value reaches a sensitive operation.
- Catching all exceptions and continuing. This can silently skip a failed security check.
- Rolling your own cryptography, escaping, or parsing when a vetted library exists.
- Believing a single fix removes a class. Fix one concatenation, and another may remain; use automated search and review to find siblings.

## Verification and limitations

Secure coding reduces the number and severity of defects but cannot guarantee absence of flaws. Logic bugs, design flaws, and unknown vulnerabilities remain. That is why coding sits inside the full lifecycle with design review, [[Code-Review]], and multiple test types.

Practical verification in a lab repository: keep a `tests/security/` folder with one regression test per flaw class you have fixed; run SAST on every commit; run the vulnerable and corrected functions side by side in a notebook or script to see the different behaviour; and re-run the threat model when a change introduces a new boundary.

## Summary

Secure coding is a set of language-independent habits: validate at boundaries with allowlists, use APIs that keep data separate from instructions, fail closed with generic external errors and private detailed logs, minimise privilege and exposure, and keep code simple enough to review. The Python SQL and command injection examples show how string concatenation into an instruction channel creates flaws and how parameterised queries, argument lists, and validation remove them. The JavaScript example shows that writing untrusted text with `textContent` instead of `innerHTML` removes DOM XSS. Each fix is verified with a small test in an authorised lab.

## References

- [OWASP Secure Coding Practices Quick Reference Guide](https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/) — OWASP, 2010. Accessed 2026-11-23.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — OWASP, current. Accessed 2026-11-23.
- [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [OWASP Application Security Verification Standard 4.0.3](https://owasp.org/www-project-application-security-verification-standard/) — OWASP, 2021. Accessed 2026-11-23.
- [OWASP Top 10:2021](https://owasp.org/www-project-top-ten/) — OWASP, 2021. Accessed 2026-11-23.
- [Python Documentation: subprocess — Subprocess management](https://docs.python.org/3/library/subprocess.html) — Python Software Foundation, current. Accessed 2026-11-23.
