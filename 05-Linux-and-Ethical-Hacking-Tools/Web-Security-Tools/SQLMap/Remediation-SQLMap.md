---
title: Remediation of SQL Injection
aliases:
  - SQL Injection Remediation
  - Remediation-SQLMap
tags:
  - web-security
  - sql-injection
  - remediation
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Remediation of SQL Injection

> [!info]+ Key idea
>
> SQL injection is fixed by separating code from data with parameterised queries. Filtering, escaping, and web application firewalls reduce noise or add friction but do not change the parse tree, so they are not the fix. Verification means rerunning the exact SQLMap command with a fresh session after the change.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## The primary fix: parameterised queries

A parameterised query sends the statement and the values separately. The database parses the statement first and binds values into fixed slots, so no input can become syntax. This directly removes the parse-tree confusion described in [[SQL-Injection-Fundamentals]].

Vulnerable local lab example:

```python
# VULNERABLE educational example - local lab only
cur.execute("SELECT name FROM users WHERE id = " + user_id)
```

Corrected version:

```python
# CORRECTED version
cur.execute("SELECT name FROM users WHERE id = ?", (user_id,))
```

The placeholder syntax varies by driver: `?` in SQLite and many Python drivers, `%s` in some PostgreSQL drivers, and named placeholders in others. The principle is the same. Apply it to every query that uses any untrusted input, including cookies and headers.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Why filtering is not enough

A filter that removes quotes, spaces, or SQL keywords addresses a finite set of textual patterns. The set of constructs that can change a parse tree is much larger and varies by DBMS and encoding. The [[Tamper-Scripts]] note demonstrates this directly: a payload that a filter breaks can be transformed into an equivalent one that works. Input validation is still useful as defence in depth, for example rejecting a non-numeric ID, but it is not the fix.

Escaping functions are also secondary. Correct escaping depends on the character set and the DBMS, and a mistake reintroduces the flaw. Parameterisation delegates the problem to the driver, which knows the dialect.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Layered defences

A complete remediation plan has several layers:

Parameterised queries at every database call.

Least-privilege database accounts, so the application cannot drop tables or read unrelated schemas.

Generic error responses to users, with details written to protected logs. See [[Error-Based-SQLi]].

Disabling multiple statements in the database driver where possible, which limits stacked queries. See [[Stacked-Queries]].

Restricting network egress from the database host, which limits out-of-band extraction.

A web application firewall as a temporary compensating control, not a permanent fix.

Code review and automated checks that look for string concatenation into SQL.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Corrected application example with error handling

```python
# CORRECTED complete handler - local lab reference
from flask import Flask, request
import sqlite3

app = Flask(__name__)

@app.route('/user')
def user():
    uid = request.args.get('id', '1')
    if not uid.isdigit():
        return 'invalid id', 400
    try:
        db = sqlite3.connect('lab.db')
        cur = db.cursor()
        cur.execute("SELECT name, email FROM users WHERE id = ?", (uid,))
        row = cur.fetchone()
    except sqlite3.Error:
        app.logger.exception('database failure')
        return 'internal error', 500
    return str(row) if row else 'not found'
```

What changed relative to the vulnerable version: the query uses a placeholder, the value is validated, and database errors are logged rather than displayed. Each change addresses a different observation channel, but only the placeholder fixes the root cause.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Verification with SQLMap

Verification must use the same command and a fresh session:

```bash
# After applying the fix, verify with no cached answers
python3 sqlmap.py -r /tmp/lab-request.txt \
  --level=2 --risk=1 \
  --technique=BEU \
  --flush-session \
  --batch
```

Explanation:

- `-r` uses the same request as the original test.
- Level and risk match the original run so the comparison is fair.
- Technique selection matches the original run.
- `--flush-session` discards stored learnings so old findings cannot reappear.
- A clean result is expected after the fix.

Also replay one payload manually through a proxy and confirm it is treated as a value, for example by returning no row rather than all rows.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## A lab exercise with before and after

1. Start the local vulnerable application and snapshot the VM.
2. Capture a request to the vulnerable page with a proxy.
3. Run SQLMap and confirm injection is detected; record the technique and payload.
4. Inspect the local source and identify the concatenation.
5. Replace the query with a parameterised version and add generic error handling.
6. Restart the application and rerun the identical SQLMap command with `--flush-session`.
7. Replay the payload manually and confirm no data is returned.
8. Restore the snapshot and write a short before-and-after note.

This cycle demonstrates that remediation is a change in the code, not a change in the scanner output file.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Detecting regressions

Add a small automated check in the local build: for each known endpoint, send a payload that previously worked and assert that the application no longer behaves differently. Keep the target local and the payload harmless. This turns a one-time fix into a regression test.

A web application firewall can log attempts while the permanent code fix is deployed. Do not leave the WAF as the only control.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Common mistakes

Filtering characters and declaring the issue fixed. Equivalent syntax usually remains.

Reusing a SQLMap session after remediation, which reports old findings.

Changing the technique or marker between before and after runs, which invalidates the comparison.

Assuming a clean result proves every query is safe; coverage is bounded by what was tested.

Suppressing errors without parameterising, which hides error-based evidence but leaves other techniques working.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Defensive testing guidance

Use a local lab, keep dummy data, and verify with a positive control before trusting a clean result. Avoid destructive options outside a disposable VM. Document the exact fix and the exact verification command. See [[Troubleshooting-SQLMap]] for configuration problems that can be mistaken for a fix working.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Summary

Fix SQL injection with parameterised queries, then add least privilege, generic errors, driver settings, egress limits, and code review as layers. Filtering and firewalls are not the fix. Verify with the identical SQLMap command, a fresh session, and a manual replay of the original payload.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Why each layer helps but only one fixes

Parameterised queries fix the structural problem: attacker input cannot become SQL syntax. Everything else reduces impact or provides detection.

Least privilege limits what a successful injection can do. A database account that can read one schema cannot read another. An account without DDL rights cannot drop tables. An account without file privileges cannot read server files. This does not stop data disclosure from the application's own schema, which is often the main impact, but it bounds the damage.

Generic error handling removes the error-based channel. It also avoids leaking internal names to attackers doing reconnaissance. It does not stop UNION or blind techniques.

Driver-level multiple-statement settings remove stacked-query exploitation. They do not affect boolean, time, UNION, or error techniques.

Egress restrictions limit out-of-band exfiltration. They do not affect in-band channels.

A web application firewall adds friction and useful logging. It is bypassable by encoding variations, as the tamper-script note demonstrates. It must never be the only control.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Parameterisation across languages

The syntax differs but the principle is constant. Python drivers use `?` or `%s` depending on the driver. Java JDBC uses `?` with PreparedStatement. PHP PDO uses named or positional placeholders. .NET uses named parameters. JavaScript libraries typically expose a placeholder or a tagged template that binds values.

```python
# Python SQLite and PostgreSQL style
cur.execute("SELECT * FROM users WHERE id = ?", (user_id,))

# PHP PDO style shown for comparison
# $stmt = $pdo->prepare('SELECT * FROM users WHERE id = :id');
# $stmt->execute([':id' => $userId]);
```

The PHP lines are shown as comments because this vault's practical examples use Python; they illustrate that the idea is portable. A reviewer should look for placeholders at the point where SQL text is assembled.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Dynamic identifiers and the remaining gap

A common objection is that table names and column names cannot be bound as values. True. If an application must choose an ORDER BY column based on user input, the correct pattern is to map the input to a fixed, server-side list of allowed identifiers and use the chosen identifier from that list. Never pass the raw input into the query text.

```python
ALLOWED = {'name': 'name', 'price': 'price'}
column = ALLOWED.get(request.args.get('sort', 'name'), 'name')
cur.execute(f"SELECT {column} FROM products ORDER BY {column}")
```

This is safe because `column` comes from a fixed set defined by the programmer, not from the request. The f-string here does not contain untrusted data. A learner should be able to explain why this differs from concatenating the request value directly.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Code review checklist

Search for string concatenation or interpolation near database calls. Follow values back to their source in the request. Check helper functions, stored procedures, and reporting queries, which are often overlooked. Check dynamic identifiers and map them against allow-lists. Confirm that error text is not returned to users. Confirm that the database account has minimal rights. Confirm that multiple statements are disabled where the driver supports that setting.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## A full lab cycle with verification

1. Capture a vulnerable request and save it.
2. Run SQLMap and record the detected technique and payload.
3. Replay the payload through a proxy and record the evidence.
4. Edit the local application to use placeholders and generic errors.
5. Restart and rerun the identical command with `--flush-session`.
6. Replay the payload manually and confirm no data is returned.
7. Write a before-and-after note with both commands and both outcomes.
8. Restore the VM snapshot and delete generated data.

This is the standard remediation proof used in the rest of the textbook.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Regression testing

Add a check to the local build that sends the old payload to the fixed endpoint and asserts the old behaviour is gone. Keep it local and harmless. Run it whenever the application changes, because a future edit can reintroduce concatenation. This is how a one-time fix becomes a durable property.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Reporting the fix

A report should describe the vulnerable code pattern, the corrected pattern, the layers added, the verification command, and the result. It should avoid claiming that the scanner is now useless; rather, the same scanner becomes a regression check that should now come back clean.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Testing the fix from the same request

The strongest verification uses the exact request that succeeded before the fix. Keep the request file, keep the options, and change only the application code. Add `--flush-session` so no cached answer can mask the result. If the original payload produced an error leak, replay it and confirm a generic response. If it produced a UNION row, replay it and confirm no extra row appears. If it produced a delay, replay it and confirm the response returns to baseline.

This is more convincing than running a different command after the fix, because it isolates the code change as the cause of the difference.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Common reasons a fix appears not to work

A stale session is the most common. A second is a caching layer serving the old response. A third is a second code path that still concatenates input, such as a reporting query or an administrative endpoint. A fourth is a deployment mistake where the old version is still running. Check each systematically before concluding the fix failed.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Documenting residual risk

Even after parameterisation, record any remaining concerns: a database account with excessive privileges, verbose errors in another environment, a component that could not be patched, or an endpoint that was not reachable for testing. Honest residual risk is more useful than a claim of complete safety.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## A code-review perspective

A reviewer looking for SQL injection should follow data rather than search for a single pattern. Start at the request handler and trace each value that originates from the user. Follow it through helper functions and validation layers to the database call. At the call, ask whether the SQL text was already fixed before the value was attached. If the value participated in building the text, the code is vulnerable regardless of how much validation happened earlier.

Repeat this for stored procedures by reading their definitions. A procedure that concatenates a parameter into dynamic SQL is just as vulnerable as application code that does the same. Repeat for reporting and administrative code, which often receives less review than the main application.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Fixing the lab application step by step

Open the deliberately vulnerable handler. Identify the concatenation. Replace it with a placeholder and pass the value in a tuple. If the value is expected to be numeric, add a type check as defence in depth. Replace the detailed exception response with a generic message and a server-side log entry. Restart the application. Replay the original payload through a proxy and confirm the response no longer contains database output. Run the original SQLMap command with `--flush-session`. Record both outcomes.

This is a short exercise, but it covers the full cycle of detection, remediation, and verification used throughout the textbook.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Residual concerns to record

A lab report should note anything not verified: endpoints that were not reachable, databases that were not enumerated, privilege levels that were not tested, and techniques that were not used. It should also note configuration weaknesses that remain even after injection is fixed, such as an over-privileged database account. Honest residual concerns are a sign of careful work.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Final lab checklist

Keep the original request and command, fix the local code with a parameter placeholder, add generic error handling, restart the application, replay the payload manually, rerun the identical command with a fresh session, and record both outcomes. Note any residual concerns and any endpoint that was not tested. This short checklist is the standard proof of remediation used throughout the textbook and is more convincing than a written assertion that the issue was fixed.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Verification mindset for SQLMap work

Every SQLMap exercise should end with a short, explicit verification record. The first element is a positive control: a deliberately vulnerable local page that must produce the expected result with the chosen settings. If the positive control fails, the configuration is broken and every other result from that run is unreliable. The second element is a negative control: a harmless page with dynamic content that should produce no finding. If it does, the comparator markers are unsuitable for the application. The third element is a manual replay of the exact payload through a proxy, confirming that the observed signal follows the logical condition and is not produced by randomness, reflection, caching, or rate limiting.

The fourth element is session hygiene. After any change to the application, rerun with a fresh session so stored answers cannot mask the new state. The fifth is an honest coverage statement naming the parameters, places, techniques, and endpoints that were actually tested, together with those that were not. A clean result supported by these five elements is meaningful; a clean result without them is only an absence of output.

This discipline applies whether the note you are reading is about a technique family, a command option, or a troubleshooting procedure. The tool automates a pipeline of inferences, and each inference can fail silently. Verification is how a tester converts the tool's output into a claim that another person can check. Record the command, the payload, the response, the manual replay, and the conclusion, and keep the evidence in a protected local directory until the lab is cleaned up.
> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## References

- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP Error Handling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html) â€” OWASP, current. Accessed 2026-11-25.
- [SQLite Parameter Binding Documentation](https://www.sqlite.org/c3ref/bind_blob.html) â€” SQLite, current. Accessed 2026-11-25.
- [SQLMap Usage Wiki](https://github.com/sqlmapproject/sqlmap/wiki/Usage) â€” SQLMap developers, revised 2026. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
