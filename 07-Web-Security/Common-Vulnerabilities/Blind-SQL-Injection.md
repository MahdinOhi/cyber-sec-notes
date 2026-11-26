---
title: Blind SQL Injection
aliases:
  - Blind SQLi
  - Inferential SQL Injection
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

# Blind SQL Injection

> [!info]+ Key idea
>
> Blind SQL injection is injection where the application does not show query results or database errors. The attacker learns the answer one question at a time by observing a change in behaviour. The fix is the same as for any injection: keep code and data apart with parameters.

## 1. Fundamentals

Blind SQL injection is a form of [[SQL-Injection]] in which the response does not carry the data the attacker wants. A normal injection might print a table of usernames. A blind injection gives only a yes or no signal. The attacker turns that signal into a data-reading tool by asking many small questions.

The word "blind" describes the attacker's view, not a weakness in the database. The database still runs the changed query. The application simply hides the output. Perhaps it returns a generic error page. Perhaps it shows the same page for success and failure. The attacker must infer what happened from side effects.

This note explains the two main blind techniques and the reasoning behind them. [[Boolean-Based-SQL-Injection]] covers questions answered by a difference in page content. [[Time-Based-SQL-Injection]] covers questions answered by a delay. Both share the model described here.

### 1.1 Why blind injection matters

Blind injection matters because hiding errors does not fix the flaw. Many developers think that a generic error page stops injection. It does not. It only removes one channel of feedback. As long as the query changes, an attacker can still extract data slowly. A determined attacker can automate thousands of requests.

### 1.2 A simple mental model

Think of the application as a black box with one button. Pressing the button returns either a short page or a long page. The attacker cannot see inside. But the attacker can ask: "Is the first letter of the administrator password the letter a?" If the answer is yes, the page is long. If no, the page is short. Repeat for every letter and every position. The attacker rebuilds the secret one character at a time.

This is an inference attack. The attacker infers hidden data from observable behaviour.

### 1.3 Historical development

Blind injection became well known in the early 2000s. Researchers published techniques that used `WAITFOR DELAY` on Microsoft SQL Server and `SLEEP` on MySQL. These functions let an attacker ask a question that is answered by time. Later work formalised boolean-based extraction, where the answer is encoded in page content. Tools such as sqlmap automated both approaches. Understanding the history helps explain why modern scanners include timing probes. The technique did not disappear when error messages were hidden. It adapted to the new feedback channel.

### 1.4 How blind injection differs from direct injection

It is useful to compare the two forms side by side. The underlying bug is identical. Only the feedback differs.

| Property | Direct injection | Blind injection |
|---|---|---|
| Data in response | Often visible | Hidden |
| Error messages | Often visible | Suppressed |
| Feedback speed | One request can return many rows | One request returns one bit |
| Automation need | Low | High |
| Detection difficulty | Easier | Harder |
| Root cause | Code and data mixed | Code and data mixed |
| Primary fix | Parameterized query | Parameterized query |

The table makes the key point clear. The fix column is the same. A team that treats blind injection as a separate problem will waste effort on error suppression.

> [!warning]+ Lab scope only
>
> All examples here are for a localhost lab with dummy data. Automated extraction against a system you do not own is unauthorized and illegal.

## 2. Technical internals

### 2.1 The feedback channel

Every blind attack needs a feedback channel. A feedback channel is any difference the attacker can measure.

- A different HTTP status code, such as 200 versus 500.
- A different page length or a different element in the page.
- A different redirect target.
- A measurable delay in response time.
- An out-of-band network event, such as a domain name lookup on a server the attacker controls.

The first four are in-band. The response comes back on the same connection. The last one is out-of-band and needs a second channel.

### 2.2 Request and response flow

The flow of a blind injection repeats a fixed loop. The attacker sends a request with a condition embedded in a parameter. The application builds a query that contains the condition. The database evaluates the condition as true or false. The application produces a response that depends on the result. The attacker reads the response and records one bit of information. Then the attacker changes the condition and repeats.

Before the loop can start, the attacker must find a parameter that reaches a query. This is the discovery phase. Discovery often uses a benign marker, such as an extra quote, and watches for any behaviour change. Once a parameter is confirmed as injectable, the attacker selects a feedback channel. The choice depends on what the application exposes. If page content varies, boolean probing works. If content is constant but timing varies, time probing works. If neither varies, an out-of-band channel may be needed.

Each channel has a cost. Boolean probing needs a stable difference in the page. Time probing needs a measurable delay and can be disrupted by caching. Out-of-band probing needs network egress from the database. The attacker picks the cheapest reliable channel. Defenders can raise that cost at every step, but only parameters eliminate the flaw.

```mermaid
flowchart TD
    A["Attacker picks a true or false question"] --> B["Question placed in request parameter"]
    B --> C["Application builds query with condition"]
    C --> D["Database evaluates condition"]
    D --> E{"Condition result"}
    E -- "True" --> F["Response has feature X"]
    E -- "False" --> G["Response lacks feature X"]
    F --> H["Attacker records one bit"]
    G --> H
    H --> A
```

The loop shows why blind injection is slow. Each question yields one bit. Reading a 32-character secret may need thousands of requests. Automation is what makes it practical.

### 2.3 How a condition changes the query

The attacker uses SQL operators to make the query behave differently based on a condition. A common form is a conditional expression that returns one row when true and no rows when false. Another form adds a delay when true.

A safe query has a fixed structure. A vulnerable query can be extended with an `OR` clause, a comment, or a conditional expression. The database parser simply follows the new structure. It has no concept of intent.

In a lab you can compare a vulnerable and a secure handler to see the difference.

```python
# Label: deliberately vulnerable Flask handler, lab use only.
from flask import Flask, request
import sqlite3

app = Flask(__name__)

@app.route("/blind-vulnerable")
def blind_vulnerable():
    name = request.args.get("name", "")
    con = sqlite3.connect("lab.db")
    cur = con.cursor()
    sql = "SELECT secret FROM lab_users WHERE name = '" + name + "'"
    row = cur.execute(sql).fetchone()
    con.close()
    # Same page for both cases, but different body length.
    return "found" if row else "missing"

# Label: secure handler using a bound parameter.
@app.route("/blind-safe")
def blind_safe():
    name = request.args.get("name", "")
    con = sqlite3.connect("lab.db")
    cur = con.cursor()
    row = cur.execute(
        "SELECT secret FROM lab_users WHERE name = ?", (name,)
    ).fetchone()
    con.close()
    return "found" if row else "missing"
```

The visible output is the same word in both handlers. The vulnerable handler still lets the attacker change the query structure through `name`. The secure handler does not. The difference can be observed by sending input that contains SQL syntax in the lab.

Look closely at the two handlers. Both call `fetchone`, which returns a row or nothing. Both return the same two words. The only meaningful difference is how the query is built. In the vulnerable version, the `+` operator places `name` inside the string literal. In the secure version, `?` reserves a slot and the tuple supplies the value. The database driver sends the slot and the value in separate messages. This is the entire defence. Everything else in this note is a consequence of that one design choice.

The same pattern holds in Django. A raw cursor query built with concatenation is vulnerable. A query built with `filter` or a cursor with a parameter tuple is safe. Do not assume that using an ORM makes you safe. An ORM can still accept raw SQL through methods such as `raw` or `extra`. Those methods need the same discipline.

## 3. Security analysis

### 3.1 Root cause

The root cause is identical to [[SQL-Injection]]: untrusted data is concatenated into query code. Blind injection is not a separate bug. It is the same bug observed through a different feedback channel.

### 3.2 Affected component

The affected component is any query built from user input where the application hides results and errors. Search pages, login forms, and lookup endpoints are common. Application programming interfaces (APIs) often hide errors, which makes blind testing the only option during an authorized assessment.

### 3.3 Prerequisites

The attacker needs an injectable parameter and a measurable difference in behaviour. The difference must be stable and repeatable. A page that changes randomly is a poor channel. The attacker also needs patience or automation.

### 3.4 Impact

The impact matches direct injection. An attacker can read secret data, change records, and bypass authentication. The only difference is speed. Blind extraction takes more requests. The final damage is the same.

There is a second impact. Blind flaws are harder to detect with simple scanners. A scanner that only looks for error messages or printed data will miss them. This makes blind injection more likely to survive into production.

### 3.5 Detection

Defensive detection uses the same tools as direct injection. Static analysis finds concatenation near query calls. Code review is decisive. Dynamic scanners need time-based or boolean-based probes to find blind flaws.

Operational detection looks for patterns of repeated requests. A single source sending thousands of similar queries with small changes is suspicious. Rate limiting slows extraction. It does not fix the bug.

> [!note]+ Detection versus testing
>
> Detection is the defensive act of finding a flaw. Testing is the authorized act of probing your own system. Both use similar methods. Only test systems you own or have written permission to assess.

## 4. Prevention and mitigation

### 4.1 Primary control

Parameterized queries remove the root cause in one step. The query text is fixed before values arrive. The attacker cannot add a condition. See [[Parameterized-Queries]].

```javascript
// Label: secure Express handler using a bound parameter.
app.get("/user-safe", async (req, res) => {
  const name = req.query.name;
  const sql = "SELECT secret FROM lab_users WHERE name = $1";
  const result = await client.query(sql, [name]);
  res.json({ found: result.rowCount > 0 });
});
```

The response still hides the secret. The query is safe because `$1` is a placeholder and the value is bound separately.

### 4.2 Secondary controls

- Hide detailed errors from users, but log them safely on the server. This removes a feedback channel without fixing the bug.
- Rate limit requests per source. This slows automated extraction.
- Apply least privilege to the database account. This limits what a successful attack can read.
- Monitor query patterns for repeated conditional probes.
- Use a web application firewall as a temporary compensating control, not a permanent fix.

### 4.3 Why error suppression is not enough

Teams sometimes suppress errors and consider the issue closed. That is a misconception. Suppression removes one channel. Boolean and time channels remain. The only complete fix is to separate code from data.

## 5. Practical implementation in the lab

### 5.1 Environment

Run a local Flask service bound to `127.0.0.1` with a SQLite database containing dummy users. Create a table with two rows. Record the exact page bodies for a known true case and a known false case. These become your reference points.

```sql
-- Label: dummy schema for the local lab.
CREATE TABLE lab_users (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  secret TEXT NOT NULL
);
INSERT INTO lab_users (name, secret) VALUES ('alice', 'dummy-alpha');
INSERT INTO lab_users (name, secret) VALUES ('bob', 'dummy-beta');
```

This SQL creates a small table. `id` is a unique key. `name` and `secret` hold dummy text. The two inserts add sample rows. Run it only in the local lab database.

### 5.2 Testing method

In your lab, confirm that a parameter can change behaviour. Compare the response for an existing name and a missing name. Note the body lengths. Then compare responses when the parameter contains SQL syntax. If the behaviour changes in a way that tracks a condition, you have a blind flaw in the lab app.

Use `curl` to capture response sizes.

```bash
curl -s -o /dev/null -w "%{http_code} %{size_download}\n" \
  "http://127.0.0.1:5000/blind-vulnerable?name=alice"
curl -s -o /dev/null -w "%{http_code} %{size_download}\n" \
  "http://127.0.0.1:5000/blind-vulnerable?name=nobody"
```

Explain the command. `-s` suppresses progress output. `-o /dev/null` discards the body. `-w` prints a format string with the status code and downloaded size. The two URLs query an existing and a missing dummy user. Illustrative output might be:

```text
200 5
200 7
```

These numbers are illustrative. They were not captured from a live service. The lengths differ because the words "found" and "missing" have different lengths. In a real application the difference could be a whole page.

### 5.3 Comparing with the secure route

Repeat the same requests against `/blind-safe`. The same two lengths appear for normal names. The important test is a value containing SQL syntax. On the vulnerable route that value changes the query. On the secure route it is treated as a literal name. Record both outcomes in your lab notes.

### 5.4 Verification checklist

Verification in the lab means proving the fix works, not just assuming it. Use this checklist.

1. Confirm the vulnerable route accepts a value that changes the query structure. Record the request and the response difference.
2. Send the identical value to the secure route. Confirm the response matches a normal lookup for a non-existent name.
3. Confirm that no database error text appears in any response.
4. Confirm that the secure route returns the same result for normal names as the vulnerable route did.
5. Review the source and confirm there is no concatenation near a query call anywhere in the app.

Each step has a clear pass condition. If step 2 fails, the parameter is still being concatenated somewhere. Go back to the code.

### 5.5 Common lab errors

- The database file is locked because another process holds it open. Close the connection in every handler.
- The response body is cached by a proxy, so the lengths do not change. Disable caching in the lab.
- The test value contains characters that the shell interprets. Quote the URL in `curl`.
- A firewall blocks the localhost port. Bind the service to `127.0.0.1` and use the correct port.

Write down any error you hit and how you resolved it. This record is part of good lab practice.

## 6. Advanced topics

### 6.1 Automation and extraction efficiency

A manual attacker asks one question per request. An automated tool asks thousands. Efficiency comes from asking questions that return more than one bit. For example, a range test can narrow a value to a set in few requests, then a binary search finds the exact value. Binary search needs roughly log2 of the number of possibilities. This reduces hundreds of requests to tens.

### 6.2 Out-of-band channels

When no in-band difference exists, an attacker can use an out-of-band channel. The database makes a network request to a host the attacker controls. The request itself carries the data. Defenders can block outbound traffic from the database tier to stop this. Egress filtering is a useful network control. It does not replace parameters.

### 6.3 Blind injection in APIs

Application programming interfaces often return uniform errors. This hides direct injection but enables blind injection. API security testing must include boolean and time probes. See [[API-CSRF-Risks]] for context on how API behaviour differs from browser flows.

### 6.4 Secure development practices

Put injection tests into the build pipeline. Use static analysis on every commit. Train reviewers to flag string-built queries. Use an ORM with bound parameters. Run dynamic scans against a staging copy with dummy data. Track findings to closure.

A mature team also writes unit tests that assert safe behaviour. For example, a test can pass a value containing a quote to a query function and assert that no extra row is returned. This kind of test catches a regression if someone later replaces a parameter with concatenation.

### 6.5 Limitations of blocking techniques

Web application firewalls match known payload shapes. An attacker can encode characters in different ways to avoid a signature. Blocking rules also create false positives that annoy users. Rate limiting slows an attack but does not stop a patient one. Error suppression hides one channel but leaves others. Each of these controls has a place in defense in depth. None of them is a substitute for the primary control.

When you write a remediation report, state the fix in terms of the root cause. Say that the query must use a bound parameter. Do not recommend only a firewall rule. A rule can be bypassed. A bound parameter cannot.

## 7. Summary

Blind SQL injection hides data but keeps the flaw. The attacker infers secrets from boolean or timing differences, one question at a time. Error suppression is not a fix. Parameterized queries are the fix. Detect repeated probing with monitoring and rate limits. Test only in a local lab.

> [!important]+ Key takeaway
>
> A generic error page does not stop injection. It only removes one feedback channel. Bound parameters remove the vulnerability itself.

## References

- [OWASP Blind SQL Injection](https://owasp.org/www-community/attacks/Blind_SQL_Injection) — OWASP. Version: current. Accessed 2026-11-26.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [PortSwigger Blind SQL Injection](https://portswigger.net/web-security/sql-injection/blind) — PortSwigger. Version: current. Accessed 2026-11-26.
- [OWASP A05:2025 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) — OWASP. Version: 2025. Accessed 2026-11-26.
- [Django security: SQL injection protection](https://docs.djangoproject.com/en/5.1/topics/security/#sql-injection-protection) — Django Software Foundation. Version: 5.1. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/05-Testing_for_SQL_Injection) — OWASP. Version: latest. Accessed 2026-11-26.
