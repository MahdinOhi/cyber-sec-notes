---
title: SQL Injection Lab
aliases:
  - Local SQL Injection Lab
tags:
  - web-security
  - practical-lab
  - injection
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# SQL Injection Lab

> [!info]+ Key idea
>
> SQL injection happens when untrusted input becomes part of a query string. In this lab you use a local SQLite database and a deliberately vulnerable query. You observe how input changes the query, then you apply a parameterized fix and compare results.

## Title

SQL Injection Lab. Safe local demonstration of query structure, injection impact, and the parameterized fix.

## Objective

You will build a local Flask application with a vulnerable login lookup. You will send dummy inputs that change the query logic. You will explain the result using the generated SQL. Then you will patch the query with parameters and confirm the same inputs fail. You will use only a local SQLite database with dummy users.

## Difficulty

Intermediate. Basic SQL and Python are required.

## Learning Outcomes

After finishing this lab, you can:

1. Explain how string concatenation turns input into SQL code.
2. Demonstrate a tautology-based login bypass in a local lab.
3. Use `UNION` to read an extra column from a local dummy table.
4. Explain why quoting or escaping is not a complete fix.
5. Rewrite the query with placeholders and verify the fix.
6. Describe detection and mitigation for SQL injection.

## Prerequisites

- Python 3.11 or newer.
- Flask 3.x installed in a virtual environment.
- SQLite3 command-line tool, optional.
- Basic SQL knowledge from `01-Networking-Fundamentals/` is not needed, but SELECT and WHERE are.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Runs the lab application. |
| Flask 3.x | Provides a tiny local web layer. |
| `curl` | Sends crafted requests. |
| SQLite | Stores dummy users locally. |

## Software Versions

Use Python 3.11, Flask 3.x, and `curl` 8.x.

```bash
python --version
python -c "import flask; print(flask.__version__)"
curl --version
```

These commands print versions. Create a virtual environment before installing Flask so the lab stays isolated.

## Lab Architecture

A local Flask app reads a local SQLite file. `curl` sends inputs that flow into a query string. The database returns rows to the app, which displays dummy results.

```mermaid
flowchart LR
  C["curl with dummy input"] --> F["Local Flask app 127.0.0.1 8100"]
  F --> Q["Query built by concatenation"]
  Q --> DB["Local SQLite dummy database"]
  DB --> RES["Dummy response"]
  RES --> A["Analyze query structure"]
```

The same app has two routes. One builds the query by concatenation. The other uses parameters. Comparing them shows the fix.

## Environment Setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install "flask==3.*"
```

This creates a virtual environment and installs Flask. On Linux or macOS, activate with `source .venv/bin/activate`. The pinned major version keeps behavior stable.

```python
# sqli_lab.py - local vulnerable and secure routes on 127.0.0.1:8100.
import sqlite3
from flask import Flask, request

app = Flask(__name__)

def init_db():
    con = sqlite3.connect("lab.db")
    con.execute("CREATE TABLE IF NOT EXISTS users "
                "(id INTEGER PRIMARY KEY, name TEXT, password TEXT)")
    con.execute("DELETE FROM users")
    con.executemany("INSERT INTO users (name, password) VALUES (?, ?)", [
        ("alice", "dummy-pass-1"),
        ("bob", "dummy-pass-2"),
    ])
    con.commit()
    con.close()

@app.route("/vuln")
def vuln():
    name = request.args.get("name", "")
    # Vulnerable: input is concatenated into the SQL string.
    sql = "SELECT name FROM users WHERE name = '" + name + "'"
    con = sqlite3.connect("lab.db")
    rows = con.execute(sql).fetchall()
    con.close()
    return {"sql": sql, "rows": rows}

@app.route("/safe")
def safe():
    name = request.args.get("name", "")
    # Secure: a placeholder keeps data separate from code.
    sql = "SELECT name FROM users WHERE name = ?"
    con = sqlite3.connect("lab.db")
    rows = con.execute(sql, (name,)).fetchall()
    con.close()
    return {"sql": sql, "rows": rows}

init_db()
app.run(host="127.0.0.1", port=8100)
```

The app creates two dummy users. The `/vuln` route concatenates input into SQL. The `/safe` route uses a placeholder. Both return the SQL string and rows so you can compare them.

```bash
python sqli_lab.py
```

Run it in one terminal. It binds only to loopback.

## Safety Requirements

> [!warning]+ Authorized use only
>
> Send payloads only to `127.0.0.1:8100`. Do not test SQL injection on any site you do not own or have written permission to test. Use only the dummy database created by this lab.

- Never point this payload at a real application.
- Do not use real credentials in the dummy database.
- Do not connect the lab app to a production database.
- Stop the app when you finish.

## Step-by-Step Procedure

1. Start the Flask app and confirm it listens on `127.0.0.1:8100`.
2. Send a normal request to `/vuln?name=alice` and record the SQL string and rows.
3. Send a tautology input to `/vuln` and observe that more rows return.
4. Use a `UNION` input to read a password column from the dummy table.
5. Send the same inputs to `/safe` and confirm they return no extra rows.
6. Inspect the SQL string from `/safe` and explain why the input stayed data.
7. Add input validation as an extra layer and note that it is not the primary fix.
8. Stop the app and delete the dummy database.

## Commands and Code

```bash
curl "http://127.0.0.1:8100/vuln?name=alice"
```

This normal request returns the generated SQL and one row. Read the SQL string carefully. The input appears inside single quotes.

```bash
curl --get --data-urlencode "name=alice' OR '1'='1" http://127.0.0.1:8100/vuln
```

`--get` sends a GET request. `--data-urlencode` escapes the value correctly for the URL. The payload closes the quoted string and adds a condition that is always true. The generated query becomes:

```sql
SELECT name FROM users WHERE name = 'alice' OR '1'='1'
```

This returns every row. The application logic believed it was looking up one user.

```bash
curl --get --data-urlencode "name=nope' UNION SELECT password FROM users--" http://127.0.0.1:8100/vuln
```

This payload adds a `UNION` clause to read the password column. The `--` sequence comments out the trailing quote. The response contains dummy passwords from the local table. This demonstrates data disclosure.

```bash
curl --get --data-urlencode "name=alice' OR '1'='1" http://127.0.0.1:8100/safe
```

Against the secure route, the same string is bound as a literal value. The query looks for a user whose name equals that whole string. No rows return. The input never becomes SQL code.

```python
# Extra layer: allowlist validation, not a replacement for parameters.
import re

def valid_name(value: str) -> bool:
    return bool(re.fullmatch(r"[A-Za-z0-9_-]{1,32}", value))
```

This function accepts only letters, digits, underscore, and hyphen. Validation reduces attack surface but is not the root fix. Parameters are the root fix because they separate code from data. See [[Parameterized-Queries]].

## Expected Output

Illustrative, not captured evidence.

```json
{"rows": [["alice"]], "sql": "SELECT name FROM users WHERE name = 'alice'"}
```

For the tautology input on `/vuln`:

```json
{"rows": [["alice"], ["bob"]], "sql": "SELECT name FROM users WHERE name = 'alice' OR '1'='1'"}
```

For the same input on `/safe`:

```json
{"rows": [], "sql": "SELECT name FROM users WHERE name = ?"}
```

The exact JSON formatting depends on Flask's version. The pattern is what matters.

## Technical Explanation

SQL injection is a code-data confusion problem. The application builds a query by joining a trusted template with untrusted text. The database cannot tell which part came from the developer and which part came from the user. It parses the combined string as one program.

A tautology changes the WHERE clause so the condition is always true. A `UNION` appends another query whose columns match the original. Other variants use errors, timing, or stacked statements, depending on the database and driver. The theory and taxonomy live in [[SQL-Injection]] and [[Union-Based-SQL-Injection]].

Parameterized queries fix the root cause. The driver sends the query template and the values separately. The database parses the template first, then binds values into fixed slots. A value that looks like SQL is still just a value. This is not escaping; it is a structural separation. See [[Parameterized-Queries]].

Stored procedures and object-relational mapping can also help, but they have their own injection risks if they concatenate strings internally. Whitelist validation is a useful extra layer. Escaping single quotes alone is fragile because different contexts need different rules.

### Extended Injection Reference

SQL injection variants are grouped by how the attacker observes the result. In-band techniques return data in the application response, using union queries or error messages. Blind techniques infer data through boolean conditions or timing delays. Out-of-band techniques use a separate channel such as a DNS lookup from the database host. The lab demonstrated the first group because it is easiest to see locally. The theory of the other groups is in [[Blind-SQL-Injection]], [[Boolean-Based-SQL-Injection]], and [[Time-Based-SQL-Injection]].

A union query requires the injected query to return the same number of columns with compatible types as the original. Attackers first discover the column count by adding columns until the query stops failing. Our demo used one column because the original query selected one column. Real applications often select many, which makes the payload more complex. This is why automated tools help on authorized targets, but understanding the structure by hand is still essential.

### Why Quoting Fails

Adding quotes around input does not make concatenation safe. An attacker can include a closing quote in their value. Escaping the quote with a backslash can fail when the database interprets backslashes itself, or when a different encoding reaches the query. Prepared statements avoid the problem because the query is parsed before values are inserted. The database never re-parses the combined text.

Wrapper functions that call `mysql_real_escape_string` or similar are legacy approaches. They depend on character set configuration and can be bypassed in specific setups. Use parameters instead.

### Database Privileges

An application account should have only the rights it needs. A read-only reporting endpoint should use an account with SELECT on specific views. A write endpoint should not have DROP or ALTER. Least privilege limits what a successful injection can do. The lab used SQLite without roles, so this defense is described but not demonstrated. In a production review, check the actual grants for the connection string.

### Error Handling

Detailed database errors help attackers map the schema. A production application should return a generic message to users and log the detail internally with a request identifier. The lab deliberately returned the SQL string for teaching. Never do that in a real service.

### Self-Check Questions

1. What makes concatenation dangerous? The database parses the combined string as one program.
2. What does a tautology change? It makes the WHERE condition always true.
3. What must match for a union query? Column count and compatible types.
4. Why is escaping quotes fragile? Encodings and database rules vary.
5. How does least privilege limit impact? It removes rights the attacker would otherwise gain.

### Extending the Lab Safely

Add a third dummy user and repeat the tautology. Add a second column to the query and rebuild the union payload. Observe how the required column count changes. Keep all data dummy and all requests on loopback. These extensions deepen understanding without increasing risk.

## Security Analysis

- Root cause: string concatenation with untrusted input.
- Affected component: the database query layer.
- Prerequisites: an input that reaches a query and insufficient separation of code and data.
- Impact: authentication bypass, data disclosure, data modification, and in some configurations command execution on the database host.
- Detection: database error messages, unusual query logs, long or odd input strings, and automated scanning on authorized targets only.
- Mitigation: parameters, least-privilege database accounts, input validation, and generic error messages.
- Limitations: parameters do not fix a query whose table or column names come from user input. Those must be allowlisted.

This lab uses SQLite and dummy data. Real databases have different SQL dialects and capabilities. Do not assume a payload works elsewhere without an authorized test.

### Further Practice

Add a third dummy user and repeat the tautology to confirm it still returns all rows. Add a numeric field to the table and build a payload that targets it without quotes. Observe how the generated SQL changes. Add an error handler that returns a generic message while logging the database error internally. Confirm that the injected input still changes behavior even though the error text is hidden. These exercises show that hiding errors is not a fix.

### Finding the Fix in Your Own Code

Search a local project for string concatenation that ends in `execute`. Search for f-strings that contain user variables. Search for query builders that accept raw fragments. Each hit is a candidate for review. Not every hit is a flaw, because table names and fixed fragments can be safe, but every hit deserves a decision recorded in the code review.

### Testing Boundaries

Test input at the boundaries of type and encoding. A numeric parameter that accepts a string deserves scrutiny. A field decoded from URL encoding, then from JSON, then from base64 has three layers where validation can be bypassed. Parameterization holds across all of them because the value remains data regardless of encoding. This is the practical reason to prefer it over filtering.

### Self-Check

Explain concatenation in one sentence. Explain what a union payload needs. Explain why escaping quotes is fragile. State what a placeholder does. Name one impact beyond login bypass. Keep the answers with the generated SQL strings you observed.

## Verification

You completed the lab when:

1. The normal request returns one row.
2. The tautology returns all rows on `/vuln`.
3. The `UNION` input returns dummy passwords on `/vuln`.
4. Both payloads return no extra rows on `/safe`.
5. The `/safe` SQL string contains a placeholder.
6. All requests went to `127.0.0.1:8100`.
7. The dummy database was deleted in cleanup.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Flask reports port in use | Another process on 8100 | Change the port in both code and URL. |
| Payload returns a URL encoding error | Missing `--data-urlencode` | Use `curl --get --data-urlencode`. |
| `UNION` fails with column mismatch | Wrong number of columns | Match the original query's column count. |
| No rows on `/vuln` | Database not initialized | Restart the app to run `init_db`. |
| Secure route still returns rows | Wrong input sent | Confirm the name matches a dummy user exactly. |

## Cleanup

1. Stop Flask with Ctrl+C.
2. Delete `lab.db` from the lab folder.
3. Delete the virtual environment if you do not need it for other labs.
4. Confirm no listener remains on port 8100.
5. Keep the comparison notes about vulnerable and secure queries.

## Review Questions

1. Why does concatenation turn input into code?
2. What does the tautology `OR '1'='1'` change in the query?
3. How does `UNION` read another column?
4. Why is escaping quotes not a complete fix?
5. What does a parameter placeholder do?
6. Why is allowlist validation an extra layer rather than the root fix?
7. Name two impacts of SQL injection beyond login bypass.

## References

- [SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [SQL injection](https://portswigger.net/web-security/sql-injection) — PortSwigger. Accessed 2026-11-26.
- [Python sqlite3 module](https://docs.python.org/3/library/sqlite3.html) — Python Software Foundation. Accessed 2026-11-26.
- [Flask documentation](https://flask.palletsprojects.com/) — Pallets. Accessed 2026-11-26.
- [CWE-89: SQL Injection](https://cwe.mitre.org/data/definitions/89.html) — MITRE. Accessed 2026-11-26.
