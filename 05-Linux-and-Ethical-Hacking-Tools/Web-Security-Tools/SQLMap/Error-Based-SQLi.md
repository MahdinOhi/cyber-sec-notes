---
title: Error-Based SQL Injection
aliases:
  - Error-Based SQLi
  - Error-Based-SQLi
tags:
  - web-security
  - sql-injection
  - sqlmap
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Error-Based SQL Injection

> [!info]+ Key idea
>
> Error-based injection makes the database produce an error message that contains data the attacker chose. When the application displays database errors, this turns a single request into a data extraction step, which is much faster than blind inference.

## The idea in one paragraph

Many database functions raise an error when given invalid input, and the error text echoes part of that input. If the attacker can place a computed expression inside such a function, the error message carries the result of the expression. For example, a function that expects XML and receives an invalid string may report the offending token, which can be a subquery result. The application then prints the error, and the attacker reads the data directly from the page.

This is an in-band technique: the data comes back through the same channel as the request. It requires two conditions: the injection point must allow the crafted expression, and the application must expose database error text. Production applications should suppress such errors, which is why this technique is common in labs and less common in hardened targets.

> [!warning]+ Authorized use only
>
> All examples use a local intentionally vulnerable application with dummy data. Never probe public systems. Snapshot the lab VM before a run because some error-based payloads can trigger heavy processing.

## How the data channel works

Abstractly, the attacker wants to evaluate an expression `E` that returns a value of interest, such as the database name. They place `E` inside a function `f` that fails and includes its argument in the error text: `f(E)`. The database raises an error containing the string form of `E`'s result. The application displays it.

The expression can be any valid scalar subquery, for example `(SELECT database())`. The attacker therefore chooses both the computation and the wrapper that leaks it.

Common DBMS-specific wrappers include:

MySQL and MariaDB: `UPDATEXML` or `EXTRACTVALUE` with an invalid XPath expression, or `EXP` with an overly large value.

Microsoft SQL Server: `CONVERT(int, expression)` on a non-numeric string, which reports the string in the error.

PostgreSQL: functions that cast text to a numeric type, producing an error containing the text.

Oracle: functions whose invalid arguments are echoed in error text.

SQLMap selects the appropriate wrapper after fingerprinting the DBMS.

## Vulnerable and corrected code

A local lab application that displays database errors might look like this:

```python
# VULNERABLE educational example - local lab only
from flask import Flask, request
import sqlite3

app = Flask(__name__)

@app.route('/item')
def item():
    iid = request.args.get('id', '1')
    db = sqlite3.connect('lab.db')
    cur = db.cursor()
    try:
        cur.execute("SELECT name FROM items WHERE id = " + iid)
        row = cur.fetchone()
    except Exception as exc:
        return 'Database error: ' + str(exc)
    return str(row)
```

Two flaws combine here: concatenation allows the query to be changed, and the exception text is returned to the user. Either alone is less useful; together they create an error-based channel.

Corrected application code addresses both:

```python
# CORRECTED version
@app.route('/item')
def item():
    iid = request.args.get('id', '1')
    if not iid.isdigit():
        return 'Invalid request', 400
    db = sqlite3.connect('lab.db')
    cur = db.cursor()
    try:
        cur.execute("SELECT name FROM items WHERE id = ?", (iid,))
        row = cur.fetchone()
    except Exception:
        app.logger.exception('database failure')
        return 'Internal error', 500
    return str(row)
```

The query is parameterised, and details are written to the server log instead of the response. An attacker can no longer inject an expression, and even a different vulnerability that produces an error will not leak its text.

## Running SQLMap with error technique

```bash
# Error-based-only test against the local lab application
python3 sqlmap.py -u 'http://127.0.0.1/item?id=1' \
  --technique=E \
  --current-db \
  --batch
```

Explanation:

- `--technique=E` restricts testing to error-based payloads.
- `--current-db` requests the database name once injection is confirmed.
- `--batch` accepts defaults; omit it in a teaching run to observe decisions.

Use `-v 3` to see the payloads and `-t /tmp/sqlmap-traffic.log` to record requests and responses for a lab report.

## Advantages and limits

Error-based extraction is fast because one request can return a full value. It also tends to produce high-confidence evidence: the error message directly contains data the attacker asked for, which is hard to explain by page dynamics.

Its limits are significant. The application must display errors, the error-suppression behaviour may differ between development and production, and some DBMS versions do not offer a suitable function. A web application firewall may block the characteristic function names. If the application returns a generic error page, this family fails and a blind technique is needed.

## False positives

An error message that appears for malformed input does not prove injection. To confirm:

Check that the error contains a value computed from the injected expression, not merely a generic failure message.

Replay the payload through a proxy and read the exact request and response.

Change the expression and verify that the leaked value changes accordingly.

Run an obviously harmless malformed value and confirm it does not produce the same text.

Dynamic pages that include user input in error pages can mimic a leak; the distinction is whether database-computed data appears.

## False negatives

Error-based tests fail when errors are suppressed, when the DBMS function is unavailable, when the payload cannot close the original expression, when `--technique` excludes E, or when a proxy replaces error bodies. In those cases try UNION, boolean, or time-based families.

## Verification and remediation

In the lab, inspect the local application code to confirm both the concatenation and the error disclosure. After applying the corrected code, rerun the identical SQLMap command with `--flush-session`. No error-based injection should be detected.

Defensive measures are: parameterised queries as the primary fix, generic error responses to users, detailed errors only in protected logs, and least-privilege database accounts. Note that suppressing errors alone is defence in depth, not a fix, because other techniques do not need error text.

## Detection in logs

Error-based traffic contains unusual function names and nested subqueries concatenated with SQL keywords. Server logs show a spike in database errors. Alerting on both patterns is useful, but code fixes remove the cause.

## Summary

Error-based injection uses database error messages as a data channel, often extracting a value in one request. It needs both an injectable query and visible error text. SQLMap automates the DBMS-specific wrappers, but the tester must verify that the leaked value is computed data and not a generic error. Parameterise queries and suppress detailed errors in production.

## Why error messages leak computed values

Database error messages are designed to help developers diagnose mistakes. When a function receives an argument of the wrong type or an invalid XML path, it often reports the offending value. If the attacker controls that argument and can place a subquery inside it, the error text carries the result of the subquery back to the client.

The general shape is a wrapper function `f` applied to an expression `E`:

```text
f((SELECT database()))
```

The function fails, and the error includes the string form of `E`. The attacker has turned a diagnostic mechanism into a data channel. The data is not "printed" by the application deliberately; it is embedded in an error the application chose to display.

## DBMS-specific wrappers

Different databases offer different wrappers. MySQL and MariaDB commonly use `UPDATEXML` or `EXTRACTVALUE` with an invalid XPath expression, or `EXP` with an overly large argument. Microsoft SQL Server commonly uses a conversion error, where converting a string to an integer reports the string. PostgreSQL offers cast errors that include the offending text. Oracle has functions whose invalid arguments appear in error text.

SQLMap chooses a wrapper based on the fingerprinted DBMS. If fingerprinting fails, forcing a wrong value means the generated function may not exist, and the test fails silently. Verify the local database before forcing `--dbms`.

## A worked example with the local application

Return to the vulnerable Flask handler shown earlier. It concatenates `id` into the query and returns the exception text. A request containing a crafted expression produces an exception whose text includes a database-computed value. The page therefore displays data that was never intended to be visible.

The corrected handler binds the value and logs the exception internally. Even if a different bug caused an exception, the response contains only a generic message. Both changes matter: one removes the injection, the other removes the leak.

## Error visibility across environments

A common surprise is that a lab application displays detailed errors while a deployed version does not. Development frameworks often include debug pages with stack traces and SQL text. Production configurations usually suppress them. A technique that works in the lab may therefore fail elsewhere for reasons unrelated to the vulnerability. Record the environment in the report.

A related issue is middleware: a reverse proxy or an application framework may replace database errors with a generic page. Capturing responses through a proxy shows whether the database error ever reached the client.

## Advantages over blind techniques

Error-based extraction is fast because one request returns a whole value. It is also high confidence: the error contains data computed by the database, which cannot be explained by simple reflection of the payload text. When available, it is usually the best first choice after UNION.

## Confirming a finding

Confirmation steps:

Check that the error text contains a value that the application did not send in the request.

Change the subquery and confirm the leaked value changes accordingly.

Send an obviously harmless malformed value and confirm it does not produce the same structured leak.

Replay through a proxy and read the exact request and response.

Inspect the local source to confirm concatenation and error display.

If the error is generic, the finding is not supported and a blind technique may be needed.

## False positives and negatives

A false positive occurs when an error message appears because of malformed input but contains no computed data. A validation error that echoes the raw parameter is not proof of SQL injection. The distinguishing feature is a database-computed value in the error.

A false negative occurs when errors are suppressed, the wrapper function is unavailable, the payload context is wrong, or a filter changes the payload. Add a tamper script for encoding issues, fix the prefix and suffix for syntax issues, and switch families when disclosure is absent.

## Remediation and verification

Apply parameterisation and generic error handling. Then rerun the same command with `--flush-session` and `--technique=E`. No error-based injection should be detected. Replay the original error-producing payload manually and confirm the response is generic.

## Error-based detection in a lab report

A strong error-based finding has three pieces of evidence: the payload that caused the error, the error text containing a database-computed value, and the local source showing the concatenation. Without the second piece the finding may be a generic error; without the third it may be an application that deliberately includes user input in messages.

A good lab exercise records all three side by side. It then applies the corrected handler, which binds the value and returns a generic response, and shows that the same payload no longer produces a leak. This makes the abstract idea of a data channel immediately visible.

## When error-based fails but injection exists

Many production-like applications return uniform error pages. An error-based payload may still execute but its message never reaches the client. In that case a UNION payload that returns data in the normal response, or a blind technique, may work. This is a coverage issue: the absence of error-based evidence does not mean the parameter is safe.

Middleware can also normalise errors. A reverse proxy may replace a detailed error with a generic status page. Inspecting the raw response through a proxy reveals whether the database error ever arrived.

## Choosing values to leak

For a lab demonstration, leak a short deterministic value such as the database name rather than a large table. The payload is clearer, the response is easier to read, and the exercise stays fast. `--hex` can help when the value contains characters that are awkward to display or encode.

## Defensive verification

After remediation, two checks are appropriate. First, replay the payload and confirm the response is generic. Second, inspect the server log to confirm that the exception was recorded there with details, demonstrating that diagnostics were preserved without exposing them. This distinction between internal logging and external display is a common professional requirement.

## Final lab checklist

For an error-based exercise, confirm that the application displays database error text, capture one malformed request through a proxy to see the raw error, run SQLMap with the error technique only, and record the payload and the leak. Replay the payload manually and confirm the leaked value is computed by the database rather than reflected from the request. Inspect the local source for both the concatenation and the error display. After applying parameterisation and generic error handling, replay the payload and rerun with a fresh session. This sequence demonstrates the channel and its removal in a few minutes.

## Verification mindset for SQLMap work

Every SQLMap exercise should end with a short, explicit verification record. The first element is a positive control: a deliberately vulnerable local page that must produce the expected result with the chosen settings. If the positive control fails, the configuration is broken and every other result from that run is unreliable. The second element is a negative control: a harmless page with dynamic content that should produce no finding. If it does, the comparator markers are unsuitable for the application. The third element is a manual replay of the exact payload through a proxy, confirming that the observed signal follows the logical condition and is not produced by randomness, reflection, caching, or rate limiting.

The fourth element is session hygiene. After any change to the application, rerun with a fresh session so stored answers cannot mask the new state. The fifth is an honest coverage statement naming the parameters, places, techniques, and endpoints that were actually tested, together with those that were not. A clean result supported by these five elements is meaningful; a clean result without them is only an absence of output.

This discipline applies whether the note you are reading is about a technique family, a command option, or a troubleshooting procedure. The tool automates a pipeline of inferences, and each inference can fail silently. Verification is how a tester converts the tool's output into a claim that another person can check. Record the command, the payload, the response, the manual replay, and the conclusion, and keep the evidence in a protected local directory until the lab is cleaned up.
## References

- [SQLMap Usage Wiki](https://github.com/sqlmapproject/sqlmap/wiki/Usage) â€” SQLMap developers, revised 2026. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP Error Handling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html) â€” OWASP, current. Accessed 2026-11-25.
- [PortSwigger Web Security Academy: Error-Based SQL Injection](https://portswigger.net/web-security/sql-injection) â€” PortSwigger, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
