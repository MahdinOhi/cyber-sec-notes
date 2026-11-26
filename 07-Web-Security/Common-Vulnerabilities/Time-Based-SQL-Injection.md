---
title: Time-Based SQL Injection
aliases:
  - Time-Based SQLi
  - Timing SQL Injection
tags:
  - web-security
  - injection
  - sqli
  - blind
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Time-Based SQL Injection

> [!info]+ Key idea
>
> Time-based SQL injection makes the database pause when a condition is true. The attacker measures the pause to learn one bit at a time. A parameterized query stops the injected condition from reaching the database, so the delay can never be created.

## 1. Fundamentals

Time-based SQL injection is a form of [[Blind-SQL-Injection]]. The attacker injects a condition that includes a deliberate delay. If the condition is true, the database waits before responding. If it is false, the database responds at normal speed. The response time carries the answer.

This technique is used when the application gives no useful content difference. A boolean channel needs a visible change in the page. A time channel needs only a measurable difference in duration. That makes time-based injection useful against APIs and background endpoints that return identical responses.

### 1.1 How a delay answers a question

Imagine a login endpoint that always returns the same short message. There is no content difference. An attacker can still ask: "Is the first character of the stored secret the letter a?" If the answer is true, the database waits five seconds. If false, it waits zero seconds. The attacker measures the response and records the answer. Repeating the question for each position rebuilds the value.

The delay is not an attack on availability by itself. It is a signalling mechanism. The attacker is using time as a data channel.

### 1.2 Where it fits in the injection family

[[Union-Based-SQL-Injection]] reads data directly. [[Error-Based-SQL-Injection]] reads it through error text. [[Boolean-Based-SQL-Injection]] reads it through a content difference. Time-based injection reads it through duration. All four share one root cause: untrusted input becomes query code. The fix is identical in every case.

### 1.3 Historical background

Time-based techniques appeared in public security research in the early 2000s. Researchers showed that a database could be made to wait conditionally and that the wait could be measured over HTTP. The idea was soon included in automated tools. This history explains why modern scanners include timing probes. It also explains why hiding errors was never a complete defence. The channel moved from error text to time without changing the underlying bug.

### 1.4 Why the technique persists

Time-based injection persists because many applications return uniform responses. Application programming interfaces, single-page application back ends, and health endpoints often return the same small JSON body for many outcomes. That uniformity removes a boolean channel but leaves timing intact. As long as the application waits for the database, the channel exists.

> [!warning]+ Lab scope only
>
> All examples here use a localhost service with dummy data. Deliberately slowing a service you do not own is disruption and is unauthorized.

## 2. Technical internals

### 2.1 Delay functions

Different database systems offer different sleep functions. Some use `SLEEP(seconds)`. Others use `WAITFOR DELAY`. The exact name matters only when you write a lab exercise. The concept does not depend on the function name. What matters is that the database can pause execution based on a condition.

The attacker combines the delay with a comparison. A conditional expression waits only when the comparison is true. The application then takes longer to respond. The attacker measures that time.

### 2.2 Measuring the signal

Response time is a noisy channel. Network latency, server load, and caching all add variation. An attacker must separate the injected delay from normal jitter. The usual method is to take a baseline. Send a normal request and record the duration. Then send the conditional request. If the second duration exceeds the baseline by a clear margin, the condition is true.

Repeated measurement improves reliability. An attacker may send the same request several times and compare the median. A defender can exploit this weakness. Adding random small delays makes the channel noisier. This raises the cost but does not remove the flaw.

A second source of noise is caching. If a cached response is returned before the application reaches the database, the injected delay never runs. This makes time-based injection unreliable against cached endpoints. It also means that a negative result does not prove safety. The attacker may have measured a cache hit rather than a safe query. Automated tools account for this by adding cache-busting values to requests.

A third source of noise is connection pooling. If the pool is busy, a normal request may wait for a free connection. That wait can look like an injected delay. Careful baselining separates pool wait from database wait. The lab exercise below asks you to record a baseline before any conditional request.

### 2.3 Request and response flow

The time-based loop mirrors the boolean loop. The difference is the feedback channel.

```mermaid
flowchart TD
    A["Attacker builds a conditional delay"] --> B["Condition sent in request parameter"]
    B --> C["Application concatenates into query"]
    C --> D["Database evaluates condition"]
    D --> E{"Condition result"}
    E -- "True" --> F["Database waits, response is slow"]
    E -- "False" --> G["No wait, response is fast"]
    F --> H["Attacker measures time and records bit"]
    G --> H
    H --> A
```

The diagram shows that the application and database behave normally except for duration. There is no error and no changed page. This is why time-based flaws often escape notice in manual testing.

### 2.4 Vulnerable and secure code

The Flask example below shows a handler where a parameter reaches a query. The vulnerable form concatenates the value. The secure form binds it.

```python
# Label: deliberately vulnerable Flask handler, lab use only.
from flask import Flask, request
import sqlite3

app = Flask(__name__)

@app.route("/lookup-vulnerable")
def lookup_vulnerable():
    term = request.args.get("term", "")
    con = sqlite3.connect("lab.db")
    cur = con.cursor()
    sql = "SELECT title FROM lab_notes WHERE title = '" + term + "'"
    row = cur.execute(sql).fetchone()
    con.close()
    return {"found": row is not None}

# Label: secure Flask handler using a bound parameter.
@app.route("/lookup-safe")
def lookup_safe():
    term = request.args.get("term", "")
    con = sqlite3.connect("lab.db")
    cur = con.cursor()
    row = cur.execute("SELECT title FROM lab_notes WHERE title = ?", (term,)).fetchone()
    con.close()
    return {"found": row is not None}
```

Both handlers return the same JSON shape. The vulnerable one lets `term` change the query structure, so a conditional delay can be added. The secure one passes `term` as a value. The database treats it as a literal string. No delay can be introduced through it.

The key detail is the `?` placeholder. It tells the driver that the following value is data. The driver sends the query text first. It sends the value in a separate step. The database has already parsed the query when the value arrives. The value can never become an instruction.

### 2.5 Django and Express comparisons

The Django example contrasts a raw query with the ORM.

```python
# Label: deliberately vulnerable Django raw query, lab use only.
from django.db import connection

def vulnerable_lookup(request):
    term = request.GET.get("term", "")
    with connection.cursor() as cur:
        cur.execute("SELECT title FROM lab_notes WHERE title = '" + term + "'")
        return cur.fetchone()

# Label: secure Django ORM query.
from notes.models import LabNote

def safe_lookup(request):
    term = request.GET.get("term", "")
    return LabNote.objects.filter(title=term).first()
```

The Express example uses PostgreSQL placeholders.

```javascript
// Label: deliberately vulnerable Express handler, lab use only.
app.get("/lookup-vulnerable", async (req, res) => {
  const sql = "SELECT title FROM lab_notes WHERE title = '" + req.query.term + "'";
  const result = await client.query(sql);
  res.json({ found: result.rowCount > 0 });
});

// Label: secure Express handler with a bound parameter.
app.get("/lookup-safe", async (req, res) => {
  const sql = "SELECT title FROM lab_notes WHERE title = $1";
  const result = await client.query(sql, [req.query.term]);
  res.json({ found: result.rowCount > 0 });
});
```

In both frameworks the safe version is short. Security does not require complex code. It requires choosing the parameterized form.

## 3. Security analysis

### 3.1 Root cause

The root cause is concatenation of untrusted input into a query. The database receives one string and parses it. The attacker supplies part of that string. Bound parameters remove the attacker's ability to add syntax.

### 3.2 Affected component

Any query built from a request value is potentially affected. Time-based injection is most useful where content and errors are hidden. That includes APIs, health checks, and internal administrative endpoints. Any of these can carry a delay-producing condition.

### 3.3 Prerequisites

The attacker needs an injectable parameter and a measurable timing difference. The application must wait for the database before responding. If the response is generated from cache, the channel disappears. If a load balancer hides timing, the channel weakens. The attacker also needs the database user to have permission to call the delay function. Many databases allow this to ordinary users.

### 3.4 Impact

The main impact is confidential data loss. An attacker can read any value the application account can read. A secondary impact is denial of service. A condition that is always true can make every request slow. This can exhaust worker processes. Because the delay comes from legitimate database functions, it may look like a performance problem rather than an attack.

There is a third impact. A time-based flaw can be used to map the database schema. An attacker can ask whether a table or column exists and read the answer from duration. This reconnaissance makes later attacks faster. It also means that a flaw which seems low value can lead to a much larger breach.

### 3.5 Detection

Static analysis finds the concatenation. Code review confirms it. Dynamic testing sends a baseline request and a conditional request and compares durations. Defensive monitoring watches for requests with unusually long database wait times. Application performance monitoring can reveal a spike in slow queries that has no obvious cause.

> [!note]+ Illustrative timing
>
> Any durations shown in lab examples are illustrative. They were not measured on a live system. Always record the environment and version when you capture real timings.

## 4. Prevention and mitigation

### 4.1 Primary control

Use bound parameters. This removes the injected condition before the database parses the query. See [[Parameterized-Queries]] for the full treatment. A parameterized query has the same response time regardless of input content.

### 4.2 Secondary controls

- Validate input types so that numeric fields accept digits only.
- Apply query timeouts at the database and the application layer. A timeout limits the damage of an always-true delay.
- Use least privilege so the application account cannot call dangerous database functions where that is possible.
- Monitor query duration and alert on sustained outliers.
- Rate limit requests to slow automated extraction.

Set the database statement timeout low enough that a single request cannot hang a worker. In PostgreSQL this is a session setting. In an application pool it can be set per connection. Test the setting in the lab so that normal queries still finish. A timeout that is too aggressive will break legitimate requests.

### 4.3 Limitations of secondary controls

A timeout stops a long pause but does not stop a short one. An attacker can use a one-second delay and stay under the limit. Least privilege does not help if the database allows delays to all users. Monitoring detects but does not prevent. Only parameters fix the bug.

## 5. Practical implementation in the lab

### 5.1 Environment

Run a Flask service bound to `127.0.0.1` with a SQLite database containing dummy notes. SQLite does not include a sleep function by default, so the lab compares relative behaviour using deliberately harmless test values. In a lab that uses PostgreSQL, a conditional delay can be demonstrated safely against the local instance. Never point timing tests at a shared or production database.

```sql
-- Label: dummy schema for the local lab.
CREATE TABLE lab_notes (id INTEGER PRIMARY KEY, title TEXT, body TEXT);
INSERT INTO lab_notes (id, title, body)
VALUES (1, 'alpha-note', 'dummy body one');
INSERT INTO lab_notes (id, title, body)
VALUES (2, 'beta-note', 'dummy body two');
```

This SQL creates a small table with two dummy rows. Run it only in the local lab database.

### 5.2 Establishing a baseline

Measure a normal request first. Use `curl` with a timing output. The command below prints the total time in seconds.

```bash
curl -s -o /dev/null -w "%{time_total}\n" \
  "http://127.0.0.1:5000/lookup-vulnerable?term=alpha-note"
```

Explain the command. `-s` suppresses progress. `-o /dev/null` discards the body. `-w` prints the total time. The URL points at the localhost service with a dummy title. Illustrative output is shown below.

```text
0.012
```

This number is illustrative. It was not captured from a live service. Real values depend on hardware and load.

### 5.3 Comparing a conditional request

In a PostgreSQL lab, you can compare a normal request with a conditional one that asks the local database to wait only when a known dummy condition is true. Record both durations. Confirm that the longer duration tracks the condition and not general load. Repeat several times to reduce noise. Keep the test inside your own lab and use only dummy data.

### 5.4 Testing the secure route

Send the same values to `/lookup-safe`. Durations should stay close to the baseline. If a value produces a longer delay on the secure route, the binding is broken. Check the code for concatenation.

### 5.5 Troubleshooting the lab

- If timings are unstable, stop background tasks and repeat the measurement.
- If every request is slow, check the database connection pool and the service logs.
- If the secure route shows the same delay, confirm the parameter is passed as an array or tuple.
- If no delay appears, confirm the database user can call the delay function in the lab.

### 5.6 Documenting the lab result

Write a short record of your test. Include the service version, the database version, the baseline duration, and the conditional duration. State clearly that the values are illustrative if you did not capture them. Note the number of repetitions and how you handled noise. A good record lets a reviewer reproduce the result.

### 5.7 Verification checklist

1. Record a stable baseline duration for a normal request.
2. Confirm a true condition increases duration on the vulnerable route.
3. Confirm a false condition leaves duration near baseline.
4. Confirm no duration change occurs on the secure route.
5. Confirm no SQL error text appears.
6. Confirm the source uses bound parameters on the secure route.

## 6. Advanced topics

### 6.1 Out-of-band alternatives

When timing is too noisy, an attacker may use an out-of-band channel. The database makes a network request to a host the attacker controls. The data rides in the request. Blocking outbound traffic from the database tier raises the cost. Parameters remove the flaw entirely.

### 6.2 Timing and denial of service

An always-true delay can become a denial of service. Each request occupies a worker while the database waits. A small number of requests can exhaust the pool. This is a second reason to set query timeouts and rate limits. Those controls protect availability even when the injection flaw has been fixed elsewhere.

### 6.3 Noise as a defensive tool

Adding random small delays makes timing extraction harder. This is a legitimate defense in depth measure. It is not a fix. It also harms user experience, so use it carefully. Prefer parameters and timeouts first.

### 6.4 Automation and reliability

Automated tools take many samples and use statistical methods to decide true versus false. They discard outliers and compare medians. This is why a small injected delay can still be detected. A defender should assume that any stable difference will be found.

### 6.5 Secure coding patterns in detail

The most reliable pattern is to build the query text from constants only. Every value goes through a placeholder. The order of values must match the order of placeholders. In Python this means passing a tuple. In `pg` it means passing an array. In Django it means using the query builder rather than `raw`.

A second pattern is to centralize data access. When all queries go through one module, a reviewer can check that module once. It also makes it easy to add logging and timeouts in one place. A scattered data access layer is harder to audit and easier to get wrong.

A third pattern is to write tests that include hostile-looking values. A test passes a value containing a quote and a comparison. It asserts that the result is the same as a normal missing value. This test fails if someone later replaces a parameter with concatenation.

### 6.6 Secure review checklist

- Is every query value bound as a parameter?
- Do any raw query helpers accept request data?
- Are query timeouts configured?
- Is long database wait time monitored?
- Do unit tests pass hostile values and confirm no change in behaviour?

## 7. Summary

Time-based injection uses database delays as a signal. It works when content and errors are hidden. The attacker measures duration to learn one bit at a time. It can also become a denial of service. Bound parameters prevent the injected condition. Timeouts and monitoring limit residual damage. Test only in a local lab.

> [!important]+ Key takeaway
>
> A delay that depends on a request value is proof that input reached query code. Bind the value. Do not try to fix the problem by tuning timeouts alone.

## 8. Operational Notes

### 8.1 Baseline discipline

A timing channel is only useful to an attacker when the baseline is stable. Record a baseline before any conditional test. Use several samples and take the median. Note the server load and the network path. A single measurement is not evidence. This discipline is as important as the fix itself.

### 8.2 Query timeouts

Set a statement timeout at the database and a request timeout at the application. A timeout limits the availability impact of an always-true delay. It does not stop a short delay. Keep it as a secondary control.

### 8.3 Incident response

A time-based attack produces a wave of slow requests. Look for one source sending similar queries with small variations. Correlate with database wait events. Preserve the query log. Do not delete it while investigating.

## References

- [OWASP Blind SQL Injection](https://owasp.org/www-community/attacks/Blind_SQL_Injection) — OWASP. Version: current. Accessed 2026-11-26.
- [PortSwigger SQL injection: blind](https://portswigger.net/web-security/sql-injection/blind) — PortSwigger. Version: current. Accessed 2026-11-26.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [OWASP A05:2025 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) — OWASP. Version: 2025. Accessed 2026-11-26.
- [Django security: SQL injection protection](https://docs.djangoproject.com/en/5.1/topics/security/#sql-injection-protection) — Django Software Foundation. Version: 5.1. Accessed 2026-11-26.
- [PostgreSQL documentation: dblink and timing functions](https://www.postgresql.org/docs/current/functions.html) — PostgreSQL Global Development Group. Version: current. Accessed 2026-11-26.
