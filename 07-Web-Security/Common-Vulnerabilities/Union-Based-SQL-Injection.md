---
title: Union-Based SQL Injection
aliases:
  - Union SQLi
  - UNION Injection
tags:
  - web-security
  - injection
  - sqli
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Union-Based SQL Injection

> [!info]+ Key idea
>
> Union-based SQL injection adds a UNION clause to a query so the database returns rows from another table. The extra rows appear in the application response. Bound parameters keep the added clause from becoming query code.

## 1. Fundamentals

Union-based SQL injection is a direct form of [[SQL-Injection]]. The attacker extends a query with the SQL `UNION` operator. That operator combines the results of two queries into one result set. If the second query reads a different table, the application may display that table's data in the page.

This technique is called direct because the attacker often sees the stolen data in the response. That makes it faster than [[Blind-SQL-Injection]]. It also makes it easier to detect when you test your own lab application.

### 1.1 What the UNION operator does

The `UNION` operator joins two result sets. Both must have the same number of columns. Their column types should be compatible. When an attacker adds a `UNION` to an existing query, the database runs both queries and returns the combined rows. The application usually cannot tell that the second set came from somewhere else. It renders all rows the same way.

### 1.2 Why the column count matters

The original query returns a fixed number of columns. The injected query must match that count. If it does not, the database returns an error. The attacker determines the count by adding extra columns one at a time until the error stops. In a lab you can observe this error and learn why the count matters. No real data is needed.

### 1.3 Why matching types matter

Even with the right number of columns, the data types must be compatible. If the first query returns text and the injected query returns an integer, some databases convert the value. Others reject it. An attacker who understands type conversion can return numbers as text. In a lab you can see how the database handles a mixed result. This explains why some injected queries fail even when the column count is correct.

### 1.4 Detection by the attacker

Before reading data, an attacker confirms that a parameter is injectable. A common method is to add an extra quote and observe an error. Another is to add an `OR` condition that is always true and see whether the result changes. Only after confirmation does the attacker work out the column count and build a union. This sequence matters for defenders. A single failed probe is not proof of attack. A series of probes in a short window is a stronger signal.

> [!warning]+ Lab scope only
>
> All examples here use a localhost service with dummy data. Do not apply these methods to any system you do not own or have written permission to test.

## 2. Technical internals

### 2.1 How the result set is extended

The application builds a query that selects a few columns from a table. The attacker adds a `UNION` and a second `SELECT` for another table. The database parses the whole string. It runs both selects. The combined result flows back to the application. The application renders each row as if it were a normal result.

The attacker must close the open string literal before the `UNION`. A quote mark ends the literal. The rest of the original query must be removed, often with a comment. These syntax details are mechanical. The core idea is simple: add a second query whose rows the attacker wants to see.

The database optimizer treats the union as one statement. It executes both selects and merges their results. The merge removes duplicates unless the `ALL` variant is used. The application receives rows with the same column names as the original query. It renders them with the same template. This is why the attack is so effective: the application's own display logic does the attacker's work.

NULL values are often used as placeholders in the injected select. A placeholder lets the attacker match the column count without knowing useful values. The attacker then replaces one placeholder with the data they want. In a lab you can use harmless placeholder strings to observe the process. This is a good way to learn how the column count constrains the query.

### 2.3 Database differences

Each database system has its own rules. Some require explicit type casts. Some permit a union of different types by converting them. Some reject a union when the column count differs. The attacker must adapt to the target. A defender cannot rely on these differences for security. A parameterized query behaves the same way on every database.

### 2.2 Request and response flow

The flow differs from blind injection because the response carries the data directly.

```mermaid
flowchart TD
    A["Attacker adds UNION to a parameter"] --> B["Application concatenates into query"]
    B --> C["Database parses original query plus added query"]
    C --> D["Database returns combined rows"]
    D --> E["Application renders all rows"]
    E --> F["Attacker reads extra data in response"]
    F --> G["Attacker refines the added query"]
    G --> A
```

The diagram shows a short loop. One request can return many rows. This is why union-based extraction is much faster than bit-by-bit methods.

### 2.4 Vulnerable and secure code

The Flask example below shows a search handler in two forms.

```python
# Label: deliberately vulnerable Flask handler, lab use only.
from flask import Flask, request
import sqlite3

app = Flask(__name__)

@app.route("/search-vulnerable")
def search_vulnerable():
    q = request.args.get("q", "")
    con = sqlite3.connect("lab.db")
    cur = con.cursor()
    sql = "SELECT title, body FROM lab_notes WHERE title = '" + q + "'"
    rows = cur.execute(sql).fetchall()
    con.close()
    return {"rows": rows}

# Label: secure Flask handler using a bound parameter.
@app.route("/search-safe")
def search_safe():
    q = request.args.get("q", "")
    con = sqlite3.connect("lab.db")
    cur = con.cursor()
    rows = cur.execute(
        "SELECT title, body FROM lab_notes WHERE title = ?", (q,)
    ).fetchall()
    con.close()
    return {"rows": rows}
```

The vulnerable handler joins `q` into a string literal. Anything the user types becomes part of the statement. The secure handler passes `q` as a value. A `UNION` typed into the search box stays a literal string. It cannot become an operator.

### 2.5 Django and Express comparisons

```python
# Label: deliberately vulnerable Django raw query, lab use only.
from django.db import connection

def vulnerable_search(request):
    q = request.GET.get("q", "")
    with connection.cursor() as cur:
        cur.execute("SELECT title, body FROM lab_notes WHERE title = '" + q + "'")
        return cur.fetchall()

# Label: secure Django ORM query.
from notes.models import LabNote

def safe_search(request):
    q = request.GET.get("q", "")
    return list(LabNote.objects.filter(title=q).values("title", "body"))
```

```javascript
// Label: deliberately vulnerable Express handler, lab use only.
app.get("/search-vulnerable", async (req, res) => {
  const sql =
    "SELECT title, body FROM lab_notes WHERE title = '" + req.query.q + "'";
  const result = await client.query(sql);
  res.json(result.rows);
});

// Label: secure Express handler with a bound parameter.
app.get("/search-safe", async (req, res) => {
  const sql = "SELECT title, body FROM lab_notes WHERE title = $1";
  const result = await client.query(sql, [req.query.q]);
  res.json(result.rows);
});
```

Both safe versions keep the query structure fixed. The placeholder is the entire defence.

## 3. Security analysis

### 3.1 Root cause

The root cause is concatenation of a request value into a query string. The attacker can add an operator and a second query. A bound parameter separates code from data and removes the ability to add an operator.

### 3.2 Affected component

Any query whose select list is rendered to the user can be affected. Search pages, report pages, and list views are common. The technique needs the application to display multiple rows. If the application shows only one row, error-based or blind methods may be used instead.

### 3.3 Prerequisites

The attacker needs an injectable parameter, a matching column count, and a response that displays the extra rows. Many drivers block multiple statements, but `UNION` is a single statement, so it often works even when stacked queries are blocked.

### 3.4 Impact

Union-based injection can expose entire tables in a single request. The impact includes data theft, authentication bypass through reading credential tables, and reconnaissance of the schema. Because extraction is fast, the technique can move from discovery to full data loss quickly.

A successful union attack can also expose data that belongs to other tenants in a shared system. If one database holds several customers' records and the application account can read all of them, a union can cross that boundary. This makes multi-tenant isolation depend heavily on correct query construction and least privilege.

The technique can also be a stepping stone. An attacker reads the schema first, then targets the most valuable tables. A single injection flaw can therefore lead to a much larger breach than the original page suggests.

There is also an integrity risk. Some databases allow a union with functions that have side effects. A read-only-looking query may still change state. Least privilege limits this risk. Give the application account read access where write access is not required.

### 3.5 Detection

Static analysis finds the concatenation. Code review confirms it. Dynamic testing sends a value that attempts a `UNION` and checks for extra rows or column-count errors. Defensive logging looks for query strings that contain multiple `SELECT` keywords. A web application firewall may match the pattern, but signatures can be evaded.

Response analysis also helps. A page that suddenly shows more rows than usual, or rows with unexpected content, can indicate an attack. Alert on a sudden change in the number of rows returned by a list endpoint. Combine this with source volume to reduce false positives.

In a production environment, detailed database errors must never reach the user. Errors help an attacker count columns and learn the schema. Log them on the server with a correlation identifier. Show the user a generic message. This raises the cost of an attack without changing the underlying risk.

> [!note]+ Error messages
>
> A column-count error is diagnostic in a lab. In production, detailed database errors should be hidden from users and logged safely on the server.

## 4. Prevention and mitigation

### 4.1 Primary control

Bind every value. In Python pass a tuple. In PostgreSQL use `$1`. With an ORM use the query builder. Never build a query with `+`, an f-string, or a format call when the value comes from a request.

### 4.2 Secondary controls

- Validate that numeric fields contain only digits.
- Hide detailed errors from users.
- Apply least privilege to the database account.
- Log query patterns and alert on repeated structure changes.
- Use a web application firewall as a temporary compensating control.

### 4.3 Why escaping is weaker

Some teams escape quotes instead of binding values. Escaping depends on the database and the character encoding. A second decoding layer can undo it. Bound parameters do not depend on encoding rules. They are the correct control.

## 5. Practical implementation in the lab

### 5.1 Environment

Run a Flask service on `127.0.0.1` with a SQLite database. Create two tables with dummy data. The first holds notes. The second holds a fake secret. Both tables have two columns so a union can be demonstrated without type errors. Do not use real data. Install the lab dependencies in a virtual environment. Record the Python and SQLite versions in your lab notes. Keep the service bound to the loopback address so it is not exposed to the network.

```sql
-- Label: dummy schema for the local lab.
CREATE TABLE lab_notes (title TEXT, body TEXT);
INSERT INTO lab_notes VALUES ('alpha-note', 'dummy body one');
CREATE TABLE lab_secrets (label TEXT, value TEXT);
INSERT INTO lab_secrets VALUES ('dummy-label', 'dummy-secret-value');
```

This SQL creates two small tables with matching two-column shapes. Run it only in the local lab database.

### 5.2 Observing the normal response

Request a note that exists. Record the rows. This is your baseline.

```bash
curl -s "http://127.0.0.1:5000/search-vulnerable?q=alpha-note"
```

Explain the command. `curl` sends a GET request. `-s` suppresses progress. The URL points at the localhost lab service with a dummy query. Illustrative output is shown below. It was not captured from a live service.

```json
{"rows": [["alpha-note", "dummy body one"]]}
```

### 5.3 Testing the union in the lab

In your own lab, you can add a second select that reads the dummy secret table. Compare the response with the baseline. If extra rows appear, the parameter is injectable. Record the request and response in your notes. Use only dummy data and stop when you have confirmed the mechanism.

### 5.4 Testing the secure route

Send the identical value to `/search-safe`. The response should contain no extra rows. The text should be treated as a literal search term. If extra rows appear, the binding is broken. Inspect the code.

### 5.5 Why the secure route is safe

Look again at the secure handler. The query text contains a `?` marker and nothing else from the request. The driver receives the text and the value in separate steps. When the database parses the text, the value is not present. It arrives later as a bound parameter. A union string typed into the search box is therefore a literal search term. It cannot become an operator. This is true even if the string contains a quote, a comment marker, or the word `UNION`.

### 5.6 Troubleshooting the lab

- If a column-count error appears, make the two select lists match in count.
- If no rows appear, confirm that the dummy table has rows.
- If the secure route returns extra rows, check that the placeholder is used.
- If the service returns 500 for all requests, verify the database path.

### 5.7 Verification checklist

1. Record the baseline rows for a normal query.
2. Confirm the vulnerable route returns extra rows when a union is added.
3. Confirm the secure route returns no extra rows for the same value.
4. Confirm no error text leaks to the response.
5. Confirm the source uses bound parameters.

## 6. Advanced topics

### 6.1 Stacked queries versus union queries

A stacked query uses a semicolon to add a second statement. Many drivers block it. A union query stays inside one statement, so it often works when stacked queries do not. Do not assume that blocking semicolons protects you.

### 6.2 Second-order union injection

A value can be stored safely and later used unsafely. When the stored value is read and concatenated into a new query, a union can be injected at that second stage. Review every query construction site, including those that use database values.

### 6.3 Defensive query monitoring

Modern database monitoring tools can detect queries whose structure changes at runtime. A query that normally selects two columns and suddenly selects from an unexpected table is suspicious. Combine this signal with request logs to find the source. Monitoring detects. Parameters prevent.

### 6.4 Registration and login flows

Login forms are a common target for union injection. An application may look up a user by name and then compare a password. If the lookup is injectable, an attacker can return a row of their choosing. This can bypass authentication. The fix is the same: bind both the name and the password. Do not build the lookup with a concatenated string. Store passwords as salted hashes, never as plain text. See `04-Cryptography/` for hashing depth.

### 6.5 Secure development integration

Add a static analysis rule that flags any query string containing a variable. Add a unit test that passes a union-shaped value to each search endpoint and asserts no extra rows. Add a code review checklist item for raw query helpers. These steps make the control repeatable. A single fix in one handler is not enough if other handlers repeat the pattern.

### 6.6 Secure review checklist

- Is the query text built only from constants?
- Are all values passed as parameters?
- Do raw ORM helpers accept request data?
- Are detailed errors hidden from users?
- Are tests present that assert a union string has no effect?
- Does the response hide detailed database errors?
- Is the database account limited to the tables it needs?

### 6.7 Relationship to other defenses

Union injection is one part of the wider A05 Injection category in the OWASP Top 10 2025. Read [[A05-2025-Injection]] for the category view. The same parameterized-query discipline also prevents the other variants described in this chapter. A team that adopts bound parameters as a default removes an entire class of flaws at once. See [[Parameterized-Queries]] for the practical patterns.

## 7. Summary

Union-based injection adds a second query and displays its rows. It needs a matching column count and a response that renders multiple rows. It is fast and direct. Bound parameters remove the ability to add the union. Hide errors, apply least privilege, and monitor query structure. Test only in a local lab.

> [!important]+ Key takeaway
>
> If a search string can add an operator to a query, the flaw is injection. Bind the value. Do not rely on blocking semicolons or hiding errors.

## 8. Operational Notes

### 8.1 Schema minimisation

A union attack reads whatever the application account can read. Reduce that set. Give the account access only to the tables and columns the feature needs. A view can expose a narrow subset of a table. This limits the damage when a query is injectable.

### 8.2 Detecting extra rows

Alert when a list endpoint returns more rows than usual. A sudden change in result count can indicate a union. Combine this signal with request rate from one source. Tune it against normal traffic.

### 8.3 Lab evidence

Record the baseline rows and the rows returned after an injected union. State that the output is illustrative if you did not capture it. Note the database engine and version. A precise record supports a later fix.

## References

- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [PortSwigger SQL injection: UNION](https://portswigger.net/web-security/sql-injection/union-attacks) — PortSwigger. Version: current. Accessed 2026-11-26.
- [OWASP A05:2025 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) — OWASP. Version: 2025. Accessed 2026-11-26.
- [Django security: SQL injection protection](https://docs.djangoproject.com/en/5.1/topics/security/#sql-injection-protection) — Django Software Foundation. Version: 5.1. Accessed 2026-11-26.
- [SQLite: SELECT and UNION](https://www.sqlite.org/lang_select.html) — SQLite project. Version: current. Accessed 2026-11-26.
- [node-postgres: Parameterized queries](https://node-postgres.com/features/queries) — node-postgres project. Version: current. Accessed 2026-11-26.
