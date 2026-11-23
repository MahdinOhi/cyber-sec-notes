---
title: Error Handling
aliases:
  - Secure Error Handling
  - Error Information Leakage
tags:
  - application-security
  - errors
  - information-leakage
  - logging
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Error Handling

> [!info]+ Key idea
>
> Errors are a two-audience channel. A developer needs rich detail to diagnose a fault; an attacker needs that same detail to map your stack, database, and code. Secure error handling gives each audience what it needs: a generic message with a reference ID to the user, and full context in a protected server-side log.

## The paradox of error messages

When something goes wrong, the application has two legitimate but conflicting needs. Support engineers want a stack trace, the failing SQL statement, the file path, the library version, and the input that triggered the fault. Security wants none of that to reach a potentially hostile user. An error page that prints a Python traceback, a database connection string, or an SQL query is a gift to an attacker: it reveals the framework and version, the schema, internal paths, and sometimes even data or credentials.

The classic weakness is CWE-209 (Generation of Error Message Containing Sensitive Information). Related problems include exposing a stack trace (CWE-497) and returning different errors for "user not found" versus "wrong password", which enables account enumeration.

> [!warning]+ Scope and safety
>
> All examples are for an authorized lab: a local VM or isolated container running your own app with dummy data. Never use a production error log or a real user's data when testing error paths. Verify error behaviour only against systems you own or have written permission to test.

> [!note]+ Relationship to other notes
>
> Error handling pairs directly with [[Logging-Security]]: the detail removed from the response must be written to a protected log. Framework configuration overlaps with [[Security-Misconfiguration]]. For how leaked errors feed SQL injection, see [[SQL-Injection-Fundamentals]]; for uniform authentication responses, see [[Authentication-Security]].

---

## Level 1: what leaks and why it matters

Common leaks in error output include:

- Stack traces, which reveallanguage, framework, version, and internal function names and file paths. An attacker uses this to select known exploits for that exact version.
- Database errors, which reveal table and column names, the query structure, and sometimes the raw input. SQL injection attackers use error messages as an oracle (a signal that reveals whether injected SQL was valid).
- Configuration and environment details, such as debug flags, secret keys, connection strings, and cloud metadata.
- Filesystem paths, which help an attacker craft path-traversal payloads or understand deployment layout.
- Detailed authentication errors, such as "no such user" versus "incorrect password", which let an attacker enumerate valid accounts before launching a password attack.
- Timing differences, where a slow response for one case reveals internal state even when the message is identical.

Each leak is a small piece of reconnaissance. Individually they may look harmless; together they let an attacker build an accurate map of the target and choose precise attacks.

## Level 2: the correct pattern

The secure pattern has four parts:

1. Catch the exception at the right boundary. Do not swallow it silently and do not let it reach the framework's default debug handler.
2. Assign a correlation ID (a short unique request identifier) so the user-facing message can reference an event that support can find in the logs.
3. Log the full detail server-side, including exception type, message, stack trace, request path, user identity if known, and the correlation ID. Never log secrets (see [[Logging-Security]]).
4. Return a generic, fixed message with an appropriate HTTP status code and the correlation ID. Never echo the raw exception text.

The flow is:

```mermaid
flowchart TD
    R["Request arrives"] --> H["Handler runs"]
    H --> E{Exception raised?}
    E -->|no| OK["Normal response"]
    E -->|yes| C["Catch at boundary; assign correlation ID"]
    C --> L["Log full detail server-side (secure log)"]
    C --> G["Return generic message + ID to user"]
    L --> S["Support/SIEM searches by ID"]
    G --> U["User quotes ID to support"]
    U --> S
```

The two branches after the catch point are the whole idea: the log keeps the truth, the response keeps only a reference.

### Status codes and message strategy

Use status codes honestly but messages generically. A `500 Internal Server Error` for an unexpected fault, `404 Not Found` for a missing resource, and `400 Bad Request` for malformed input are all fine. What must be generic is the explanatory text. For authentication failures, return the same status and message for both unknown users and wrong passwords, for example `401 Invalid credentials`.

> [!tip]+ Fail safely
>
> When an error occurs in a security check, fail closed (deny access) rather than open (allow access). If the authorization service is unreachable, the safe outcome is to refuse the request, not to assume the user is allowed. See [[Authorization-Security]] and [[Fail-Safe-Defaults]].

## Level 3: attack surface and detection

An attacker probes error handling deliberately:

- Send malformed input (quotes, null bytes, very long strings, unexpected types) and look for verbose errors.
- Request nonexistent paths to see whether the framework prints a version banner or directory listing.
- Send SQL metacharacters to a parameter and read any database error returned.
- Trigger authentication failures for known and unknown users and compare messages and response times.
- Force exceptions in debug pages to obtain an interactive console. In Flask, `debug=True` exposes the Werkzeug debugger, which can permit remote code execution if its PIN is obtained or guessed.

Detection from the defender's side means monitoring for bursts of error responses, unusual input that repeatedly triggers 4xx/5xx codes, and error rates that spike from a single source. Those patterns appear in the same logs described in [[Logging-Security]] and [[Endpoint-Monitoring]].

## Level 4: vulnerable and corrected code

### Vulnerable: raw exception text returned to the client

```python
# VULNERABLE LAB EXAMPLE - do not use
from flask import Flask, request
app = Flask(__name__)

@app.route("/lookup")
def lookup():
    user_id = request.args.get("id")
    # FLAW 1: input concatenated into SQL -> injection + verbose DB errors
    sql = "SELECT name FROM users WHERE id = '" + user_id + "'"
    try:
        row = db.execute(sql).fetchone()
        return row[0]
    except Exception as exc:
        # FLAW 2: raw exception text goes straight to the attacker
        return "Database error: " + str(exc), 500
```

Problems line by line:

- `sql = ... + user_id + ...` builds SQL by concatenation, which is itself an injection flaw (see [[SQL-Injection-Fundamentals]]).
- `except Exception as exc` catches broadly, which is acceptable at a top boundary but is doing the wrong job here because the handler then exposes `str(exc)`.
- `return "Database error: " + str(exc)` leaks the SQLite/PostgreSQL error message, which often includes the query text and schema details. An attacker can use the error as an injection oracle.

### Corrected: generic response plus server-side log

```python
# CORRECTED - Flask: parametrized SQL, generic error, full server-side log
import logging, uuid
from flask import Flask, request
app = Flask(__name__)
logger = logging.getLogger("lab.app")

@app.route("/lookup")
def lookup():
    correlation_id = str(uuid.uuid4())
    user_id = request.args.get("id", "")
    try:
        # Parameter binding keeps data separate from SQL.
        row = db.execute("SELECT name FROM users WHERE id = ?", (user_id,)).fetchone()
        return row[0] if row else ("Not found", 404)
    except Exception:
        # Full detail goes only to the protected server log.
        logger.exception("lookup_failed cid=%s path=%s", correlation_id, request.path)
        return ("Internal server error. Reference: " + correlation_id), 500
```

Why this is correct, line by line:

- `correlation_id = str(uuid.uuid4())` creates a unique ID tying the user message to the log entry.
- The SQL uses a `?` placeholder and a parameter tuple, so user input can never alter the query structure.
- `logger.exception(...)` records the exception type, message, and stack trace in the server log, together with the correlation ID and path. The log is protected as described in [[Logging-Security]].
- `return ("Internal server error. Reference: ...")` reveals nothing about the cause. Support can find the full detail by searching the ID.
- A missing row returns a plain `404` with no schema detail.

### Framework configuration matters

The same principle applies at the framework level. Django must run with `DEBUG = False` in any deployed environment; with `DEBUG = True`, Django renders detailed traceback pages containing settings and local variables. Flask's `app.run(debug=True)` and `app.debug = True` must never be used in production. Configure custom error handlers so every unhandled exception passes through the generic-response pattern:

```python
# CORRECTED - Django custom handlers in urls.py / views.py
# settings.py: DEBUG = False, and set ALLOWED_HOSTS correctly.
from django.http import JsonResponse

def handler500(request):
    # Log full detail via configured logging; return a generic body.
    return JsonResponse({"error": "internal_error", "reference": request.correlation_id}, status=500)

def handler404(request, exception):
    return JsonResponse({"error": "not_found"}, status=404)
```

### Verifying the fix in the lab

1. Send `GET /lookup?id=abc' OR '1'='1` to the vulnerable version and observe the leaked database error; send it to the corrected version and confirm a generic `500` with a reference ID.
2. Check the server log for the corrected version and confirm the full stack trace and correlation ID are present there, but not in the HTTP response body.
3. Request a nonexistent route and confirm no framework version banner or stack trace appears.
4. For authentication, attempt login with an unknown user and with a wrong password for a known user; both must return identical status, body, and near-identical timing.
5. Confirm `DEBUG = False` (Django) or `debug=False` (Flask) in the deployed configuration, and confirm an interactive debugger console is not reachable.

## Level 5: advanced considerations

- Structured error events. Emit errors as structured records (JSON) with fields such as `error.type`, `http.status`, `correlation_id`, and `user.id`, so monitoring can aggregate them. See [[Logging-Security]].
- Error budgets and alerting. A sudden rise in 500 responses may indicate an attack or a deployment fault. Alert on rate-of-change rather than absolute counts.
- Exception safety. Repeat the core check after a failed step if a security decision depends on it; ensure a partially completed transaction cannot leave the system in a permissive state (use database transactions, see [[Database-Security]]).
- Third-party errors. Wrap calls to external services so their error strings, which may contain tokens or internal hostnames, are never echoed or logged verbatim.
- Information leakage through headers and banners. Remove `Server` and `X-Powered-By` headers and default documentation pages; see [[Security-Misconfiguration]].
- Testing. Include negative-path tests in CI that assert a deliberately thrown exception returns a generic body and that the correlation ID appears in the captured log. This makes the error contract enforceable rather than a convention.

---

## References

- [Error Handling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html) — OWASP Cheat Sheet Series. Accessed 2026-11-23.
- [CWE-209: Generation of Error Message Containing Sensitive Information](https://cwe.mitre.org/data/definitions/209.html) — MITRE, current version. Accessed 2026-11-23.
- [OWASP Top 10: A05:2021 Security Misconfiguration](https://owasp.org/Top10/A05_2021-Security_Misconfiguration/) — OWASP, 2021. Accessed 2026-11-23.
- [The Web Application Hacker's Handbook / WSTG: Testing for Error Handling](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/08-Testing_for_Error_Handling/) — OWASP Web Security Testing Guide, current version. Accessed 2026-11-23.
- [Django documentation: Error reporting](https://docs.djangoproject.com/en/stable/howto/error-reporting/) — Django Software Foundation, current stable version. Accessed 2026-11-23.
- [Flask documentation: Error Handling](https://flask.palletsprojects.com/en/stable/errorhandling/) — Pallets Projects, current stable version. Accessed 2026-11-23.
