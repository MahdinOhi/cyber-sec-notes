---
title: SQL Injection
aliases:
  - SQLi
  - SQL Injection Attack
tags:
  - web-security
  - injection
  - sqli
  - owasp-a05
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# SQL Injection

> [!info]+ Key idea
>
> SQL injection happens when untrusted input is placed inside a database query as code instead of data. The database then executes attacker-controlled instructions. The fix is to separate code from data with parameterized queries.

## 1. Fundamentals

SQL injection, often shortened to SQLi, is a vulnerability that lets an attacker change the meaning of a Structured Query Language (SQL) statement. SQL is the language used to ask a relational database for data. A web application builds SQL statements from user input. If the application joins that input directly into the statement text, the attacker can add new SQL syntax. The database cannot tell the difference between the developer's intended code and the attacker's added code. It executes both.

The purpose of this note is to explain the whole vulnerability. You will learn what SQL injection is, why it exists, how it works, what it can break, how to find it in a lab, and how to stop it. The note uses a small fictional application called the Lab Notes App. All data is dummy data. All hosts are localhost. No example attacks a real system.

### 1.1 A simple example

Imagine a login form. The application asks for a username and a password. Behind the scenes it builds a query like this:

```sql
SELECT id, username FROM users WHERE username = 'alice' AND password = 'labpass';
```

The words `SELECT`, `FROM`, and `WHERE` are SQL code. The strings `alice` and `labpass` are data. The application should keep those two categories apart. A vulnerable application does not. It builds the statement by string concatenation, like this Python example shows.

```python
# Label: deliberately vulnerable demonstration code, lab use only.
def vulnerable_login(username, password):
    sql = (
        "SELECT id, username FROM users "
        "WHERE username = '" + username + "' "
        "AND password = '" + password + "';"
    )
    # db.execute(sql) would now run the combined string.
    return sql

print(vulnerable_login("alice", "labpass"))
```

The `+` operator joins text. If the user types a normal name, the query stays normal. If the user types a quote mark and extra words, the query changes shape. This is the root of the problem.

> [!warning]+ Lab scope only
>
> Every vulnerable example in this note is for a local lab with dummy data. Do not point these techniques at any system you do not own or have written permission to test.

### 1.2 Why SQL injection exists

SQL injection exists because early web developers treated database queries as strings. A string is easy to build. It is also easy to corrupt. The database receives one flat piece of text. It parses that text into code and data. If the developer has mixed attacker data into the code part, the parser follows the attacker's instructions.

The design flaw is a broken trust boundary. Input arrives from a browser. The browser is outside the trust boundary. The database is inside. Between them, the application must translate input into a safe query. When it skips that translation, the attacker crosses the boundary for free.

### 1.3 Important terms

- Query: a request for data from a database.
- Statement: the full SQL text that the database executes.
- Parameter: a placeholder in a query that holds a value supplied separately.
- Concatenation: joining two strings end to end.
- Parser: the part of the database that reads SQL text and decides what it means.
- Payload: the input an attacker sends to change the query.

## 2. Technical internals

### 2.1 How the database handles a statement

When a database receives a statement, it performs several steps. First it scans the text and breaks it into tokens. Tokens are keywords, identifiers, operators, and literals. Then it builds a parse tree. Then it plans an execution path. Then it runs the plan and returns rows.

In a concatenated query, the attacker's text becomes tokens. A single quote `'` ends a string literal. The word `OR` becomes a logical operator. The sequence `--` starts a comment in many databases, so the rest of the line is ignored. These three small pieces let an attacker rewrite a query.

Consider this vulnerable statement built from a username field:

```sql
SELECT id, username FROM users WHERE username = 'USER_INPUT' AND password = 'ANY';
```

If the input ends the string and adds a true condition, the password check can be bypassed. The database sees a condition that is always true. It returns rows. The application believes the login succeeded.

> [!note]+ Illustrative output
>
> The rows shown in lab examples below are illustrative. They were not captured from a live database.

### 2.2 Request and response flow

The flow of a typical injection follows a fixed path. The browser sends an HTTP request. The request carries a parameter such as a search term. The web framework reads the parameter. The application builds a query string. The database driver sends the string to the database. The database parses and runs it. The application reads the result. It writes a response. The browser renders the response.

The diagram below shows this path with the injection point marked.

```mermaid
flowchart TD
    U["User browser"] --> R["HTTP request with parameter"]
    R --> F["Framework reads parameter"]
    F --> A["Application concatenates SQL"]
    A --> D["Database driver sends statement"]
    D --> DB["Database parses and executes"]
    DB --> RES["Rows returned to application"]
    RES --> P["Response page rendered"]
    A -. "Injection point" .-> X["Attacker text becomes SQL code"]
    X --> DB
```

The injection point sits where the application concatenates input. Everything after that point runs with the database's own privileges. The attacker does not need a database account. The application already has one.

### 2.3 Where input can enter

Input is not limited to the visible form field. Any part of a request can carry data that reaches a query.

- Query string parameters in the uniform resource locator (URL).
- Form body fields sent by a POST request.
- Request headers such as the user agent or the referrer.
- Cookies that the application reads and trusts.
- Path segments that a router passes to a handler.
- Data loaded from a file or a message queue.

A rule of thumb: if a value can be changed by a user, treat it as untrusted. This includes values that the browser set automatically.

## 3. Security analysis

### 3.1 Root cause

The root cause is the mixing of code and data in one string. The application gives the database a single text blob. There is no boundary marker that says which part is code and which part is data. The database must guess. The attacker exploits that guess.

Parameterized queries fix the root cause. They send the code and the data over separate channels. The database parses the code first. Values arrive later as bound parameters. They can never become tokens. The structure of the query stays fixed.

### 3.2 Affected component

The affected component is the data access layer of an application. This includes the code that builds queries, the database driver, and any object relational mapper (ORM) that is used incorrectly. Raw SQL helpers are the most common source. An ORM can also be abused if it accepts raw fragments from user input.

### 3.3 Threat model and prerequisites

An attacker needs three things. First, an input that reaches a query. Second, the ability to control that input. Third, a response that reveals something useful, either directly or through a difference in behaviour. The last point matters for blind forms of injection, covered in [[Blind-SQL-Injection]].

The attacker does not need physical access. They do not need credentials in most cases. They need only a browser or a command-line tool such as `curl`.

### 3.4 Impact

The impact depends on the privileges of the application's database account.

- Confidentiality: an attacker can read data they should not see, such as other users' records.
- Integrity: an attacker can change or delete records.
- Availability: an attacker can make the database slow or unavailable.
- Authentication bypass: an attacker can log in without a password.
- Privilege escalation: an attacker can read password hashes or secret keys and use them elsewhere.
- Remote code execution: some databases let a privileged user run operating system commands. This is a worst case, not a default.

SQL injection was ranked as the most serious web vulnerability for many years. In the OWASP Top 10 2025 release it appears as part of A05 Injection. Read [[OWASP-Top-10-2025-Overview]] and [[A05-2025-Injection]] for the current category mapping.

### 3.5 Detection

Detection has two sides. Defenders detect flaws before release. Operators detect attacks in progress.

Static analysis tools scan source code for string concatenation near query calls. Dynamic scanners send test input and watch for errors or changed responses. Code review is still the most reliable method. Look for query strings that contain a variable joined with `+`, an f-string, or a format call.

Runtime detection uses web application firewalls and database monitoring. A firewall matches common payload patterns. Database monitoring watches for many failed parses or for queries with unusual structure. Neither control fixes the bug. They only raise the cost of an attack.

## 4. Prevention and mitigation

### 4.1 Parameterized queries

Parameterized queries are the primary control. The developer writes the SQL code with placeholders. The driver sends the values in a separate step. The database treats the values strictly as data.

In Python with the standard DB-API, the code looks like this. The `%s` marker is a placeholder. The second argument is a tuple of values.

```python
# Label: secure version using a parameterized query.
def secure_login(cursor, username, password):
    sql = (
        "SELECT id, username FROM users "
        "WHERE username = %s AND password = %s;"
    )
    cursor.execute(sql, (username, password))
    return cursor.fetchone()
```

The driver sends the query text and the two values separately. If the username contains a quote, the driver escapes it as data. No new token is created. The query shape cannot change.

Different drivers use different placeholder styles. PostgreSQL drivers often use `%s`. SQLite drivers also use `?`. Always follow the driver documentation. See [[Parameterized-Queries]] for a full treatment.

### 4.2 Object relational mappers

An object relational mapper (ORM) maps Python or JavaScript objects to database rows. Django's ORM and SQLAlchemy are common examples. A correctly used ORM builds parameterized queries for you.

The Django example below contrasts a raw concatenated query with the safe ORM form.

```python
# Label: deliberately vulnerable Django raw query, lab use only.
from django.db import connection

def vulnerable_find(request):
    name = request.GET.get("name", "")
    with connection.cursor() as cursor:
        cursor.execute(
            "SELECT id, name FROM lab_notes WHERE name = '" + name + "'"
        )
        return cursor.fetchall()

# Label: secure Django ORM equivalent.
from myapp.models import LabNote

def secure_find(request):
    name = request.GET.get("name", "")
    return list(LabNote.objects.filter(name=name).values("id", "name"))
```

The vulnerable form joins the query parameter into the text. The secure form passes the value to `filter`, which builds a bound parameter. Django escapes it safely.

### 4.3 Stored procedures

Stored procedures are SQL programs kept inside the database. They can help when they use parameters and never build dynamic SQL with concatenation. They do not help if the procedure itself concatenates input. A stored procedure is not a magic shield.

### 4.4 Input validation as a secondary control

Validation can reject obviously bad input. For example, a numeric identifier should contain only digits. This reduces the attack surface. It does not replace parameters. Validation can be bypassed. Parameters cannot.

### 4.5 Least privilege

Give the application database account only the rights it needs. A read-only reporting endpoint should not use an account with write access. Least privilege limits the damage when a flaw is found.

### 4.6 Defense in depth

Combine controls. Use parameters at the data layer. Use validation at the edge. Use least privilege at the database. Use monitoring at runtime. Each layer reduces risk. None replaces the first layer.

## 5. Practical implementation in the lab

### 5.1 Environment

Use a local container that runs a small Python web application and a SQLite or PostgreSQL database. Bind the service to `127.0.0.1`. Fill the database with dummy rows such as `alice`, `bob`, and `carol`. Do not use real personal data.

### 5.2 Vulnerable and corrected code side by side

The Flask example below shows a complete request handler in two forms. The first form is vulnerable. The second form is safe. Both use the same database table.

```python
# Label: deliberately vulnerable Flask handler, lab use only.
from flask import Flask, request
import sqlite3

app = Flask(__name__)

@app.route("/notes")
def vulnerable_notes():
    title = request.args.get("title", "")
    con = sqlite3.connect("lab.db")
    cur = con.cursor()
    sql = "SELECT body FROM notes WHERE title = '" + title + "'"
    rows = cur.execute(sql).fetchall()
    con.close()
    return {"rows": rows}

# Label: secure Flask handler using a bound parameter.
@app.route("/notes-safe")
def safe_notes():
    title = request.args.get("title", "")
    con = sqlite3.connect("lab.db")
    cur = con.cursor()
    rows = cur.execute(
        "SELECT body FROM notes WHERE title = ?", (title,)
    ).fetchall()
    con.close()
    return {"rows": rows}
```

In the vulnerable handler, the `title` value becomes part of the SQL string. In the secure handler, `?` is a placeholder and `(title,)` is a tuple that the driver binds. The secure query has one fixed shape no matter what the user types.

### 5.3 Testing method in the lab

Testing means sending input and observing whether the query shape changes. In your own lab, you can send a single quote in a parameter and watch what the application returns. An error that mentions SQL is a strong signal. A changed result set is another signal.

Use `curl` against the localhost service. The command below sends a harmless test value.

```bash
curl -s "http://127.0.0.1:5000/notes?title=lab"
```

Explain the command. `curl` is a tool that sends HTTP requests. `-s` keeps the output quiet. The URL points at the localhost lab service. The `title` parameter carries the test value. Expected output is a JSON object with dummy rows, labelled illustrative.

```json
{"rows": [["dummy note body"]]}
```

Now test the safe route with the same value. It should return the same rows. The difference appears only when the input contains SQL syntax. In a proper lab you can compare the two routes with a quote in the value. Record the difference in your notes. Do not test against any host outside your lab.

### 5.4 JavaScript and Express.js example

In a Node.js application with Express and the `pg` library, the same rule applies. Never join text into the query. Pass values as an array.

```javascript
// Label: deliberately vulnerable Express handler, lab use only.
app.get("/users-vulnerable", async (req, res) => {
  const id = req.query.id;
  const sql = "SELECT name FROM users WHERE id = " + id;
  const result = await client.query(sql);
  res.json(result.rows);
});

// Label: secure Express handler using a parameterized query.
app.get("/users-safe", async (req, res) => {
  const id = req.query.id;
  const sql = "SELECT name FROM users WHERE id = $1";
  const result = await client.query(sql, [id]);
  res.json(result.rows);
});
```

The placeholder `$1` in PostgreSQL style stands for the first value in the array. The driver sends code and data separately. The vulnerable version concatenates `id` into the text and is unsafe.

## 6. Advanced topics

### 6.1 Variants of SQL injection

SQL injection has several families. They differ in how the attacker gets feedback.

- Union-based injection adds a `UNION` clause to read extra rows. See [[Union-Based-SQL-Injection]].
- Error-based injection makes the database return useful text in an error. See [[Error-Based-SQL-Injection]].
- Boolean-based blind injection asks true or false questions through changed responses. See [[Boolean-Based-SQL-Injection]].
- Time-based blind injection asks questions through deliberate delays. See [[Time-Based-SQL-Injection]].
- Out-of-band injection sends data to a server the attacker controls. All these are forms of [[Blind-SQL-Injection]] when no direct data appears in the response.

### 6.2 Second-order injection

A second-order injection stores a payload in the database first. The payload sits harmlessly until another request reads it back and uses it in a query. The first request looks safe. The second request triggers the flaw. This is why output from the database is still untrusted input when it is reused in a new query.

### 6.3 Stacked queries

Some drivers allow several statements separated by a semicolon. An attacker can then add a second statement such as a data change. Many drivers block stacked statements. Do not rely on that block. Parameters still matter.

### 6.4 Automated detection and secure development life cycle

Secure teams put injection checks into continuous integration. Static analysis runs on every commit. Dependency scanners find vulnerable libraries. Dynamic scans run against a staging build with dummy data. Developers review any query that contains a variable. This shifts detection left, before release.

### 6.5 Trade-offs and limitations

Parameters fix injection but require discipline. Dynamic queries with a variable number of columns cannot always be parameterized column names. The safe approach is to validate column names against a fixed allowlist, then parameterize the values. Never let a user choose a raw column name.

## 7. Summary

SQL injection turns input into code. The root cause is mixing data with query text. The fix is a parameterized query that keeps code and data apart. Use an ORM correctly, apply least privilege, and validate input as a secondary layer. Test only in an isolated lab with dummy data.

> [!important]+ Key takeaway
>
> If a query string contains a variable joined into the text, treat it as a defect. Replace it with a bound parameter before release.

## References

- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [OWASP Query Parameterization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Query_Parameterization_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [OWASP A05:2025 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) — OWASP. Version: 2025. Accessed 2026-11-26.
- [PortSwigger SQL Injection](https://portswigger.net/web-security/sql-injection) — PortSwigger. Version: current. Accessed 2026-11-26.
- [Django security: SQL injection protection](https://docs.djangoproject.com/en/5.1/topics/security/#sql-injection-protection) — Django Software Foundation. Version: 5.1. Accessed 2026-11-26.
- [PEP 249: Python Database API Specification 2.0](https://peps.python.org/pep-0249/) — Python Software Foundation. Version: current. Accessed 2026-11-26.
- [node-postgres: Parameterized queries](https://node-postgres.com/features/queries) — node-postgres project. Version: current. Accessed 2026-11-26.
