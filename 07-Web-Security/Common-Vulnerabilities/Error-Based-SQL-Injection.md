---
title: Error-Based SQL Injection
aliases:
  - Error-Based SQLi
  - Error SQL Injection
tags:
  - web-security
  - injection
  - sqli
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Error-Based SQL Injection

> [!info]+ Key idea
>
> Error-based SQL injection makes the database raise an error that contains useful data. The application then prints that error to the user. Fixing the flaw means binding query values and hiding detailed errors from users.

## 1. Fundamentals

Error-based SQL injection is a direct form of [[SQL-Injection]]. The attacker crafts input that forces the database to produce an error. The error text includes data from the database, such as a value from a table or a piece of the query. If the application displays that error, the attacker reads the result immediately.

This technique is popular because it is fast. One request can return a useful value. It does not need the matching column count of [[Union-Based-SQL-Injection]]. It also does not need the slow inference of [[Blind-SQL-Injection]]. Its weakness is that it depends on verbose error handling. A well-configured application shows generic errors and logs details safely.

### 1.1 A short history

Error-based techniques were among the first injection methods studied. Early web applications often printed database errors directly. Researchers found that a crafted input could make an error include part of a query result. Tools automated the process. As frameworks began to hide errors by default, attackers shifted to blind channels. The technique remains relevant because debug settings are frequently left enabled by mistake. A single configuration error can reopen the channel.

### 1.2 How an error can carry data

Many database systems provide functions that convert a value to a different type. If the conversion fails, the error message includes the value that failed. An attacker can wrap a query result in such a function. The conversion fails on purpose. The error then echoes the data the attacker wanted.

The attacker is not breaking the database. They are using normal error reporting as a channel. The real flaw is that untrusted input reached query code. Verbose errors make the flaw easier to exploit. They are not the root cause.

Different databases expose different error formats. Some include the failing value directly. Others include only the function name and the data type. Some hide errors unless the client has a privileged role. The attacker adapts to what is visible. A defender should not depend on a particular database's behaviour. The fix works everywhere.

Another source of useful errors is constraint enforcement. If a query inserts a value that violates a unique constraint, the error may name the column. That helps an attacker map the schema. A foreign key error can reveal relationships between tables. Even a syntax error can reveal the portion of the query that the parser rejected. All of these become harmless once user input is bound as data.

### 1.3 What this means for defenders

A team that hides errors removes this channel. That is a useful hardening step. But it does not fix the injection. The attacker can switch to boolean or timing channels described in [[Boolean-Based-SQL-Injection]] and [[Time-Based-SQL-Injection]]. Error suppression belongs in defense in depth. Bound parameters belong in the fix.

> [!warning]+ Lab scope only
>
> All examples here use a localhost service with dummy data. Do not test error handling against any system you do not own or have written permission to assess.

## 2. Technical internals

### 2.1 The error channel

The database produces errors for many reasons. A syntax error shows that input changed the query. A type conversion error can echo a value. A constraint error can reveal column names. Each of these can help an attacker map a system.

The attacker first confirms that an error appears at all. Then they learn which kinds of errors are shown. In a lab you can observe both a normal request and a request with a harmless marker. The difference tells you whether errors reach the response.

### 2.2 Request and response flow

The flow is short. The attacker sends input. The application concatenates it into a query. The database raises an error. The application catches or fails to catch the error. The error text appears in the response. The attacker reads it.

```mermaid
flowchart TD
    A["Attacker sends crafted parameter"] --> B["Application concatenates into query"]
    B --> C["Database raises an error with data"]
    C --> D["Application fails to catch the error"]
    D --> E["Error text appears in response"]
    E --> F["Attacker reads the data"]
    F --> A
```

The diagram shows why error-based extraction is efficient. The data travels back inside an error message. One request yields one value. The loop repeats only when the attacker wants more values.

### 2.3 Vulnerable and secure code

The Flask example below shows a handler that lets database errors reach the response.

```python
# Label: deliberately vulnerable Flask handler, lab use only.
from flask import Flask, request
import sqlite3

app = Flask(__name__)

@app.route("/profile-vulnerable")
def profile_vulnerable():
    uid = request.args.get("id", "")
    con = sqlite3.connect("lab.db")
    cur = con.cursor()
    sql = "SELECT name FROM lab_users WHERE id = " + uid
    try:
        row = cur.execute(sql).fetchone()
        return {"name": row[0] if row else None}
    except sqlite3.Error as exc:
        # Mistake: the raw database message is returned to the user.
        return {"error": str(exc)}, 500
    finally:
        con.close()

# Label: secure handler with a bound parameter and safe error handling.
@app.route("/profile-safe")
def profile_safe():
    uid = request.args.get("id", "")
    con = sqlite3.connect("lab.db")
    cur = con.cursor()
    try:
        row = cur.execute("SELECT name FROM lab_users WHERE id = ?", (uid,)).fetchone()
        return {"name": row[0] if row else None}
    except sqlite3.Error:
        # Log details on the server; return a generic message.
        app.logger.exception("database error in profile_safe")
        return {"error": "internal error"}, 500
    finally:
        con.close()
```

The vulnerable handler has two problems. It concatenates `uid` into the query. It also returns `str(exc)` to the user. The secure handler binds `uid` and returns a generic message. It logs the exception with a server-side logger. This preserves diagnostic value without helping an attacker.

Examine the `finally` block in both handlers. It closes the database connection. This is good practice because an open connection consumes a pool slot. A handler that leaks connections can fail under load. The secure version keeps this behaviour. Security fixes should not remove unrelated correctness code.

Now examine the `except` clause in the secure handler. It catches `sqlite3.Error`, which is the base class for database errors in that library. Catching a narrow class is better than catching every exception. It avoids hiding programming mistakes such as a typo in a variable name. The logger writes the full exception to the server log. The response contains only a short message. This is the pattern to copy.

### 2.4 Django and Express comparisons

```python
# Label: deliberately vulnerable Django raw query, lab use only.
from django.db import connection
from django.http import JsonResponse

def vulnerable_profile(request):
    uid = request.GET.get("id", "")
    with connection.cursor() as cur:
        cur.execute("SELECT name FROM lab_users WHERE id = " + uid)
        row = cur.fetchone()
    return JsonResponse({"name": row[0] if row else None})

# Label: secure Django ORM query with safe error handling.
from users.models import LabUser

def safe_profile(request):
    uid = request.GET.get("id", "")
    try:
        user = LabUser.objects.filter(id=uid).first()
    except Exception:
        return JsonResponse({"error": "internal error"}, status=500)
    return JsonResponse({"name": user.name if user else None})
```

```javascript
// Label: deliberately vulnerable Express handler, lab use only.
app.get("/profile-vulnerable", async (req, res) => {
  try {
    const sql = "SELECT name FROM lab_users WHERE id = " + req.query.id;
    const result = await client.query(sql);
    res.json({ name: result.rows[0] ? result.rows[0].name : null });
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// Label: secure Express handler with a bound parameter and generic error.
app.get("/profile-safe", async (req, res) => {
  try {
    const sql = "SELECT name FROM lab_users WHERE id = $1";
    const result = await client.query(sql, [req.query.id]);
    res.json({ name: result.rows[0] ? result.rows[0].name : null });
  } catch (err) {
    console.error("database error in profile-safe", err);
    res.status(500).json({ error: "internal error" });
  }
});
```

Both secure versions follow the same pattern. Bind the value. Catch the error. Log it privately. Return a generic message.

## 3. Security analysis

### 3.1 Root cause

The root cause is concatenation of untrusted input into a query. Verbose errors are an enabling factor. They turn the flaw into a fast data channel. A team must address both. Binding removes the flaw. Safe error handling removes the channel.

### 3.2 Affected component

The affected components are the query builder and the error handler. Development frameworks often show detailed errors by default in development mode. If that mode reaches production, error-based injection becomes easy. Check the framework configuration before release.

### 3.3 Prerequisites

The attacker needs an injectable parameter and an error message that reaches the response. Some attacks need the database user to have permission to call conversion functions. Most ordinary users do. A debug mode or a custom error page that prints exception text is enough.

### 3.4 Impact

The impact includes data theft, schema discovery, and reconnaissance. Error text can reveal table names, column names, and query fragments. That information makes later attacks faster. A verbose error page can also leak internal paths and library versions. Those details help an attacker choose other attacks.

A second-order impact is reputational. A site that prints raw errors looks poorly maintained. Customers lose confidence. Search engines may index error pages. Support teams waste time on confusing messages. Good error handling is both a security control and a quality attribute.

In a multi-service architecture, an error from one service may be logged by another. A gateway might forward the upstream body to the client. Auditing must include every hop. Check the gateway, the reverse proxy, and the application. A safe handler is not enough if a proxy re-adds the detail.

### 3.5 Detection

Static analysis finds concatenation. Code review finds error handlers that return raw exception text. Dynamic testing sends a harmless marker and checks whether the response contains database words. Defensive monitoring looks for a spike in 500 responses from one source. That pattern often accompanies error-based probing.

> [!note]+ Lab versus production
>
> Showing errors is useful in a lab. It teaches the mechanism. In production, show generic messages and log details privately. Never copy a lab error page into production.

## 4. Prevention and mitigation

### 4.1 Primary control

Bind every value that comes from a request. Use a tuple in Python DB-API, `$1` in PostgreSQL, or an ORM query builder. This removes the attacker's ability to add syntax. See [[Parameterized-Queries]].

### 4.2 Error handling control

Configure the framework to disable debug mode in production. Catch database exceptions close to the query. Log the details with a correlation identifier. Return a generic message with that identifier so support can find the log entry. Never place raw exception text in a response body or header.

### 4.3 Secondary controls

- Apply least privilege to the database account.
- Hide stack traces and internal paths.
- Alert on unusual rates of server errors.
- Add a web application firewall as a temporary layer.
- Validate input types as a supporting measure.

### 4.4 Common mistakes

A common mistake is to escape quotes but still return raw errors. Escaping does not fix the query structure. Another mistake is to catch the exception but include it in a JSON field. The channel remains open. A third mistake is to rely on a global error page while individual handlers print their own errors. Audit every handler.

## 5. Practical implementation in the lab

### 5.1 Environment

Run a Flask service on `127.0.0.1` with a SQLite database. Create a `lab_users` table with two dummy rows. Use a virtual environment and record the Python and SQLite versions. Keep the service on the loopback address.

```sql
-- Label: dummy schema for the local lab.
CREATE TABLE lab_users (id INTEGER PRIMARY KEY, name TEXT, note TEXT);
INSERT INTO lab_users (id, name, note) VALUES (1, 'alice', 'dummy-note-a');
INSERT INTO lab_users (id, name, note) VALUES (2, 'bob', 'dummy-note-b');
```

This SQL creates a small user table with dummy values. Run it only in the local lab database.

### 5.2 Observing the error channel

Request a valid user and record the response. Then request a value that causes a database error in the vulnerable handler. Record the response body. Illustrative output is shown below. It was not captured from a live service.

```bash
curl -s "http://127.0.0.1:5000/profile-vulnerable?id=1"
curl -s "http://127.0.0.1:5000/profile-vulnerable?id=abc"
```

Explain the command. The first request asks for a dummy user that exists. The second asks for a value that does not match the numeric column. Illustrative output:

```json
{"name": "alice"}
```

```json
{"error": "no such column: abc"}
```

These strings are illustrative. They were not captured from a live service. The second response shows how an error can carry diagnostic information.

### 5.3 Testing the secure route

Send the same requests to `/profile-safe`. The valid request should return the same name. The invalid request should return a generic error with status 500. No database text should appear. If it does, the handler is still leaking errors.

### 5.4 Verifying the fix

Review the source. Confirm that the secure handler uses a `?` placeholder and a tuple. Confirm that the exception handler calls the application logger and returns a generic string. Confirm that debug mode is off. These three checks cover both the root cause and the channel.

To make the verification repeatable, write a small test. Send a value containing a quote to both handlers. Assert that the vulnerable handler shows an error and the secure handler does not. Assert that the secure response never contains database-specific words. Run the test after every change to the data access layer. This catches a regression that reintroduces either problem.

Record your lab evidence in a short table. List the request, the expected status, and whether the body contains a generic message. This format is the same one used in professional assessment reports. Practising it now makes later reporting easier.

### 5.5 Troubleshooting the lab

- If errors still show database text, check the framework debug setting.
- If both handlers return generic errors, confirm you are calling the vulnerable route.
- If the query fails for valid input, check the column name and table name.
- If the service is unreachable, confirm the loopback address and port.

## 6. Advanced topics

### 6.1 Verbose errors in frameworks

Many frameworks show a detailed debug page when a setting is enabled. That page is valuable during development. It becomes dangerous in production. Deployment checklists should include a check that debug mode is off. Automated configuration scans can catch a mistake before release.

### 6.2 Relationship to other channels

Error-based injection is one of several extraction channels. If you remove verbose errors, an attacker may use [[Union-Based-SQL-Injection]] if rows are displayed. If rows are hidden, they may use [[Boolean-Based-SQL-Injection]] or [[Time-Based-SQL-Injection]]. A complete fix removes the injection itself. Read [[Blind-SQL-Injection]] for the shared model.

### 6.3 Logging without leaking

Safe logging keeps detail on the server. Use a structured logger. Include a correlation identifier in the response so support can match a user report to a log entry. Do not include the exception text in the identifier. Restrict log access to authorized staff. Rotate and protect logs because they can contain sensitive values.

### 6.4 Secure review checklist

- Is every query value bound?
- Is debug mode off in production?
- Do any handlers return raw exception text?
- Are stack traces hidden from users?
- Is unusual error volume monitored?
- Do tests assert that hostile input produces a generic error?

### 6.5 Enterprise error handling

Large organizations centralize error handling. A shared middleware catches unhandled exceptions and returns a standard response. This reduces the chance that one handler leaks detail. It also gives the operations team a single place to add correlation identifiers. The middleware must not log request bodies that contain secrets. Sanitize before logging.

Configuration management should enforce the production error setting. A deployment pipeline can fail a build if debug mode is enabled in a production profile. This is a cheap check with a high payoff. Combine it with a secret scanner and a static analysis step.

### 6.6 Defense in depth summary

Use bound parameters as the primary control. Add safe error handling to remove the channel. Add least privilege to limit damage. Add monitoring to detect probing. Each layer helps. Only the first layer fixes the flaw.

Error-based injection belongs to the A05 Injection category in the OWASP Top 10 2025. Read [[A05-2025-Injection]] for the category context. The same binding discipline also prevents the other variants in this chapter. See [[Parameterized-Queries]] for implementation patterns.

## 7. Summary

Error-based injection turns database errors into a data channel. It is fast when applications print raw error text. The fix has two parts: bind query values and return generic errors. Log details privately. Do not rely on error suppression alone. Test only in a local lab with dummy data.

> [!important]+ Key takeaway
>
> A raw database error in a response is a defect even when there is no injection. Remove it. Then bind every query value.

## 8. Operational Notes

### 8.1 Error handling configuration

Audit every handler that catches a database exception. Confirm it logs privately and returns a generic message. Search for exception text in response bodies. A single raw error can reveal a schema. Check error pages and application programming interfaces as well as HTML pages.

### 8.2 Centralised middleware

A shared error handler reduces the chance that one view leaks detail. Configure it once. Return a correlation identifier so support can find the log entry. Do not put the exception text in that identifier.

### 8.3 Monitoring

Alert on a spike in server errors from one source. Error-based probing produces many 500 responses in a short window. The pattern is more reliable than a payload signature. Keep logs sanitized.

## References

- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [PortSwigger SQL injection: error-based](https://portswigger.net/web-security/sql-injection/cheat-sheet) — PortSwigger. Version: current. Accessed 2026-11-26.
- [OWASP Error Handling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [OWASP A05:2025 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) — OWASP. Version: 2025. Accessed 2026-11-26.
- [Django security: SQL injection protection](https://docs.djangoproject.com/en/5.1/topics/security/#sql-injection-protection) — Django Software Foundation. Version: 5.1. Accessed 2026-11-26.
- [Flask: handling errors](https://flask.palletsprojects.com/en/stable/errorhandling/) — Pallets. Version: stable. Accessed 2026-11-26.
