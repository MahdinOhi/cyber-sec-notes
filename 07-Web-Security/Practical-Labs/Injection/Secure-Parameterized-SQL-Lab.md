---
title: Secure Parameterized SQL Lab
aliases:
  - Parameterized Queries Lab
tags:
  - web-security
  - practical-lab
  - injection
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Secure Parameterized SQL Lab

> [!info]+ Key idea
>
> A parameter keeps user data out of SQL code. In this lab you build several queries with placeholders, verify that hostile-looking input stays inert, and learn the cases where parameters do not apply.

## Title

Secure Parameterized SQL Lab. Correct use of placeholders across SELECT, INSERT, and dynamic identifiers.

## Objective

You will implement parameterized queries for a small local user database. You will test them with strings that resemble SQL code and confirm they are treated as data. You will also handle a case where user input selects a sort column, which cannot be parameterized. You will use an allowlist for that case and explain why.

## Difficulty

Intermediate.

## Learning Outcomes

After finishing this lab, you can:

1. Write SELECT and INSERT statements with placeholders.
2. Explain why placeholders are not string interpolation.
3. Verify that quote characters and keywords in input stay inert.
4. Use an allowlist for identifiers such as column names.
5. Apply least privilege to a local database account.
6. State the limits of parameterized queries.

## Prerequisites

- Python 3.11 or newer.
- Flask 3.x in a virtual environment.
- SQLite.
- Completion of [[SQL-Injection-Lab]] is helpful.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Runs the lab app. |
| Flask 3.x | Provides local HTTP routes. |
| SQLite | Provides the local database. |
| `curl` | Sends test inputs. |

## Software Versions

Use Python 3.11, Flask 3.x, and `curl` 8.x.

```bash
python --version
python -c "import flask; print(flask.__version__)"
curl --version
```

These commands print installed versions. Keep the same virtual environment from the previous lab if you created one.

## Lab Architecture

A local Flask app exposes a lookup route, a create route, and a sort route. The first two use placeholders. The third uses an allowlist because column names cannot be bound as values.

```mermaid
flowchart LR
  C["curl with dummy input"] --> F["Local Flask app 127.0.0.1 8101"]
  F --> P["Placeholder binding for values"]
  F --> A["Allowlist for identifiers"]
  P --> DB["Local SQLite dummy database"]
  A --> DB
  DB --> O["Dummy response"]
```

Two defenses appear side by side. Placeholders protect values. Allowlists protect structural parts of a query.

## Environment Setup

```python
# secure_sql.py - local secure query lab on 127.0.0.1:8101.
import sqlite3
from flask import Flask, request

app = Flask(__name__)
DB = "secure_lab.db"

SORT_COLUMNS = {"name": "name", "id": "id"}

def init_db():
    con = sqlite3.connect(DB)
    con.execute("CREATE TABLE IF NOT EXISTS users "
                "(id INTEGER PRIMARY KEY, name TEXT, note TEXT)")
    con.execute("DELETE FROM users")
    con.executemany("INSERT INTO users (name, note) VALUES (?, ?)", [
        ("alice", "dummy note A"),
        ("bob", "dummy note B"),
    ])
    con.commit()
    con.close()

@app.route("/lookup")
def lookup():
    name = request.args.get("name", "")
    sql = "SELECT id, name FROM users WHERE name = ?"
    con = sqlite3.connect(DB)
    rows = con.execute(sql, (name,)).fetchall()
    con.close()
    return {"rows": rows}

@app.route("/create")
def create():
    name = request.args.get("name", "")
    note = request.args.get("note", "")
    sql = "INSERT INTO users (name, note) VALUES (?, ?)"
    con = sqlite3.connect(DB)
    con.execute(sql, (name, note))
    con.commit()
    con.close()
    return {"created": name}

@app.route("/sorted")
def sorted_users():
    col = request.args.get("col", "name")
    # Identifiers cannot be bound. Choose from a fixed allowlist.
    safe_col = SORT_COLUMNS.get(col, "name")
    sql = "SELECT id, name FROM users ORDER BY " + safe_col
    con = sqlite3.connect(DB)
    rows = con.execute(sql).fetchall()
    con.close()
    return {"sql": sql, "rows": rows}

init_db()
app.run(host="127.0.0.1", port=8101)
```

The lookup and create routes use `?` placeholders. The sorted route maps a user string to a fixed column name. Anything not in the map falls back to `name`.

```bash
python secure_sql.py
```

Start the app in one terminal.

## Safety Requirements

> [!warning]+ Authorized use only
>
> Use only `127.0.0.1:8101` and dummy records. Do not aim any request at a site you do not own.

- Do not insert real personal data into `/create`.
- Do not use a shared database file.
- Stop the app when you finish and delete the database.
- Treat every hostile-looking string as a test input, not an attack on a real system.

## Step-by-Step Procedure

1. Start the app.
2. Send a normal lookup for `alice` and record the row.
3. Send a lookup with a quote and an `OR` clause. Confirm it returns no rows.
4. Create a user whose note contains SQL-looking text. Read it back with a lookup and confirm it is stored literally.
5. Send a sort request with `col=id` and with `col=name`. Confirm both work.
6. Send a sort request with a crafted column name. Confirm the allowlist falls back safely.
7. Explain which values were bound and which part was chosen from a fixed map.
8. Stop the app and clean up the database.

## Commands and Code

```bash
curl "http://127.0.0.1:8101/lookup?name=alice"
```

This returns the dummy row for Alice. The SQL text uses `?`, so the value is bound separately.

```bash
curl --get --data-urlencode "name=alice' OR '1'='1" http://127.0.0.1:8101/lookup
```

The input contains a quote and a tautology. Because it is bound as a single value, the database looks for a user whose name equals that whole string. No rows return.

```bash
curl --get --data-urlencode "name=carol" \
  --data-urlencode "note=text'); DROP TABLE users;--" \
  http://127.0.0.1:8101/create
```

This creates a user whose note looks like a destructive statement. The text is stored as data. The table is not affected. Verify with a normal lookup.

```bash
curl "http://127.0.0.1:8101/sorted?col=id"
curl --get --data-urlencode "col=id; DROP TABLE users" http://127.0.0.1:8101/sorted
```

The first request sorts by `id`. The second attempts a crafted column name. The allowlist does not contain that value, so the app uses `name`. The response shows the SQL string, which proves no untrusted text reached it.

```python
# Least-privilege pattern shown as a fragment, not run in this SQLite lab.
# GRANT SELECT, INSERT ON app.users TO 'app_user';
# A production account should not have DROP or ALTER rights.
```

This is illustrative SQL for a server database. SQLite in the lab does not use roles. Least privilege limits the impact if an injection is found elsewhere. See [[SQL-Injection-Lab]].

## Expected Output

Illustrative, not captured evidence.

```json
{"rows": [[1, "alice"]]}
```

For the hostile lookup:

```json
{"rows": []}
```

For the crafted sort column:

```json
{"sql": "SELECT id, name FROM users ORDER BY name", "rows": [[1, "alice"], [2, "bob"]]}
```

The SQL string contains only the allowlisted column. Exact row order and IDs depend on your run.

## Technical Explanation

A parameterized query has two parts: a template with placeholders and a list of values. The driver sends the template to the database for parsing. The values travel through a separate channel. The database cannot reinterpret a value as syntax because parsing already happened. This is a structural guarantee, not a character filter.

Different drivers use different placeholder styles. Python's `sqlite3` and `psycopg` use `?` or `%s` depending on the driver. Never build the placeholder string itself from user input.

Identifiers such as table names and column names cannot be bound as values. A placeholder is only valid where the database expects a value. For identifiers, use a fixed map from user-facing names to real names, as this lab does. If a dynamic identifier is unavoidable, validate it against a strict pattern and quote it with the driver's quoting function.

Input validation is still useful. It rejects nonsense early and reduces log noise. It is not the root fix because validation rules can miss encodings and alternate representations. Parameterization holds even when validation fails.

Least privilege limits blast radius. A compromised query should not run with an account that can drop tables or read unrelated schemas. Connection strings should not be exposed in client code. See `04-Authentication-Security/` for secrets handling.

### Extended Parameterization Reference

A prepared statement has a lifecycle. The driver sends the query template to the database. The database parses it and creates an execution plan. The driver then sends the values through a separate protocol message. The database binds each value to its placeholder. Parsing never happens again, so characters in the value cannot become syntax. This is the reason parameterization is a structural fix rather than a filter.

Different drivers expose different placeholder syntaxes. Python's `sqlite3` uses `?`. PostgreSQL drivers often use `%s` in psycopg or `$1` in asyncpg. JavaScript libraries use `$1` in node-postgres. Never build the placeholder string itself from user data, and never switch styles without checking the driver documentation.

### Dynamic Identifiers and Query Shapes

Parameters work for values. They do not work for table names, column names, or sort direction. Those are structural parts of the query. Use a fixed map from user-facing names to real identifiers, as the sorted route did. If a query shape must change, choose among several predefined templates rather than assembling text.

An `IN` clause with a variable number of values is a common case. Generate the correct number of placeholders from the list length, then bind each element. The placeholder string is generated from a count, not from user text, so the structure stays safe.

### Stored Procedures and ORMs

Stored procedures can be safe when they use parameters internally. They become vulnerable when they concatenate input into a dynamic SQL string. Object-relational mappings also generate parameterized queries for normal use, but raw query methods can reintroduce concatenation. Review the raw query paths in a codebase, not only the high-level API.

### Transactions and Errors

Use transactions for related writes. A failed statement should not leave partial state. Handle database errors generically in the response and log the detail with a request identifier. Parameterization prevents injection, but error handling prevents information disclosure. Both belong in a secure data layer.

### Self-Check Questions

1. When is the query parsed? Before values are bound.
2. Why can't a column name be a parameter? The database expects a value, not an identifier.
3. How do you safely handle a variable IN list? Generate placeholders from the list length.
4. Can an ORM be vulnerable? Yes, through raw query methods.
5. Why log errors internally? Detailed messages help attackers map the schema.

### Extending the Lab

Add an `IN` lookup route that accepts a list of dummy names and generates one placeholder per item. Confirm that a value containing a quote stays inert. Add a transaction that creates two related records and rolls back on an error. Record the before and after state in your notes. Both exercises reinforce that structure and data are separate concerns.

## Security Analysis

- Root cause addressed: code and data separation.
- Prerequisites: driver support for placeholders, which all major drivers provide.
- Impact prevented: authentication bypass, data disclosure, and stacked statement execution through value inputs.
- Detection: review query strings for concatenation; use static analysis; test with hostile-looking values on authorized lab targets.
- Limitations: identifiers, ORDER BY direction, and entire subqueries cannot be bound. Use allowlists for those.
- Trade-off: some complex queries need careful refactoring, but the structure is clearer and safer.

Parameterized queries are the primary control in the OWASP SQL Injection Prevention Cheat Sheet. They apply across SQL dialects and frameworks. See [[Parameterized-Queries]].

### Further Practice

Add a lookup route that accepts a list of names and builds a variable-length `IN` clause from placeholders. Confirm that a value containing a quote is inert. Add a route that chooses a sort direction using an allowlist of `ASC` and `DESC`. Add a transaction that creates two records and rolls back on an error, then confirm neither record persisted. These exercises cover the three cases where developers often reintroduce injection.

### Code Review Questions

When reviewing a data access layer, ask where the query text comes from and where each value comes from. If any user-controlled text appears in the query string, require an allowlist justification. If a driver-specific placeholder style is used, confirm it matches the driver. If an ORM is in use, find every raw query path and review it as carefully as hand-written SQL.

### Trade-offs in Practice

Parameterized queries can change query plans in some databases when patterns vary widely. Modern optimizers handle this well, and the security benefit dominates. Do not revert to concatenation for performance without evidence from a measured test. If a query needs dynamic structure, use several fixed templates and choose among them rather than assembling text.

### Self-Check

State when the query is parsed. State which query parts cannot be parameters. State how to handle a variable IN list safely. State whether an ORM can be vulnerable. State why errors should be logged internally. Keep these with your comparison of vulnerable and secure routes.

### Final Review

State the core rule in one sentence: values are bound, structure is chosen. Every route in this lab follows that rule. The lookup and create routes bind values. The sorted route chooses structure from a fixed map. When you review a new data access layer, classify each piece of user input as a value or a structural choice, then apply the matching defense. A mistaken classification is how injection returns to code that otherwise looks secure. Keep the vulnerable and secure route snippets side by side so the difference stays visible. Review them once more before you finish, and confirm that every value in your own routes arrives through a placeholder.

## Verification

You completed the lab when:

1. A normal lookup returns one row.
2. A quote-and-OR input on lookup returns no rows.
3. A destructive-looking note is stored literally.
4. `col=id` and `col=name` both sort correctly.
5. A crafted column string falls back to the allowlisted default.
6. The response SQL string never contains user text.
7. The database was deleted in cleanup.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Placeholder syntax error | Wrong placeholder character for the driver | Use `?` with `sqlite3`. |
| Hostile input still returns rows | Tested the wrong route | Send it to `/lookup`, not `/vuln`. |
| Sort request fails | Column not in the allowlist map | Use `id` or `name`. |
| Database locked | Two app processes use one file | Stop all instances. |
| Note not visible | Lookup by a different name | Look up the name you created. |

## Cleanup

1. Stop Flask with Ctrl+C.
2. Delete `secure_lab.db`.
3. Remove the virtual environment if no longer needed.
4. Confirm no listener remains on port 8101.
5. Save the allowlist pattern in your notes.

## Review Questions

1. Why can a placeholder not be used for a column name?
2. What does the database do before binding values?
3. Why is validation not the root fix?
4. How does least privilege limit injection impact?
5. Which route in this lab needed an allowlist, and why?
6. Why did a destructive-looking note stay inert?
7. Name one limit of parameterized queries.

## References

- [SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Python sqlite3 placeholders](https://docs.python.org/3/library/sqlite3.html#sqlite3-placeholders) — Python Software Foundation. Accessed 2026-11-26.
- [Flask documentation](https://flask.palletsprojects.com/) — Pallets. Accessed 2026-11-26.
- [CWE-89: SQL Injection](https://cwe.mitre.org/data/definitions/89.html) — MITRE. Accessed 2026-11-26.
- [psycopg parameterized queries](https://www.psycopg.org/docs/usage.html#query-parameters) — psycopg project. Accessed 2026-11-26.
