---
title: SQL Injection Fundamentals
aliases:
  - SQLi
  - SQL Injection Root Cause and Fix
tags:
  - application-security
  - injection
  - sqli
  - owasp
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# SQL Injection Fundamentals

> [!info]+ Key idea
>
> SQL injection happens when untrusted input is concatenated into a SQL statement, so the database cannot tell where the developer's code ends and the attacker's data begins. The fix is not to filter special characters; it is to send SQL and data separately using parameterised queries.

## What SQL injection is

SQL (Structured Query Language) is the language used to query relational databases. A typical application builds a query containing a value supplied by the user, for example a username from a login form. If the application sticks that value directly into the query string, an attacker can include SQL syntax in the value and change the meaning of the whole statement.

Consider this intended query:

```sql
SELECT id, name FROM users WHERE name = 'labuser'
```

If the application inserts the raw input `labuser' OR '1'='1`, the query becomes:

```sql
SELECT id, name FROM users WHERE name = 'labuser' OR '1'='1'
```

The condition is now always true, so every row is returned. That is a simple injection. The general principle is far broader: an attacker can read other tables, modify data, bypass authentication, or, with sufficient privileges, execute operating-system commands.

SQL injection is CWE-89 and sits at the top of the OWASP Top 10 category A03:2021 Injection. It has appeared in countless breaches for over two decades, which is remarkable because the fix has been well understood for just as long.

> [!warning]+ Authorized-lab boundary
>
> Everything in this note is for an authorized lab: a local VM running a deliberately vulnerable app (for example OWASP Juice Shop or DVWA) or a local SQLite/PostgreSQL instance you created. Take a snapshot first, use a host-only network, and use dummy data only. Never inject into a system you do not own or have written permission to test. The example payloads below are harmless in a lab and are shown strictly for education.

> [!note]+ Relationship to other notes
>
> [[Database-Security]] covers least-privilege roles and encryption at the database layer; the two notes are complementary. [[Input-Validation]] explains validation as defence in depth. Web-specific exploitation is in `07-Web-Security/`. Deeper database configuration is in Module 3's [[Database-Configuration-Security]].

---

## Level 1: the root cause explained simply

A SQL statement is a program written in SQL. When you build it with string concatenation, you are asking the database to parse a program that contains attacker-controlled text. The database has no way to know which parts the developer intended as instructions and which parts came from the user.

The correct mental model is "data versus code":

- Code: the structure of the query, such as `SELECT ... FROM ... WHERE name = ?`.
- Data: the value that should be compared, such as `labuser`.

Parameterised queries keep these two channels separate. The database parses the code first, with a placeholder standing in for the value; later it supplies the value purely as data. Even if the value contains `' OR '1'='1`, it is compared literally and cannot become SQL.

A common but wrong instinct is to escape or blacklist special characters such as single quotes. Blacklists fail because SQL has many equivalent encodings (URL encoding, hex, Unicode, comments like `/**/`) and because different databases have different escaping rules. Escaping by hand is error-prone; parameterisation is structural.

## Level 2: how injections work — three lab classes

### Union-based injection

A `UNION` combines the results of two SELECT statements. If an attacker can close the original string and append a `UNION SELECT`, they can pull data from other tables into the response. Against a lab endpoint that returns a product name:

```text
Input:  labitem' UNION SELECT NULL, username, password FROM users--
```

The trailing `--` comments out the rest of the original query. The result set now includes rows from the `users` table, which the page displays. The attacker must guess the correct number and types of columns, which they discover by incrementing the number of `NULL` placeholders until the query stops erroring. This is why verbose errors are dangerous (see [[Error-Handling]]).

### Boolean-based blind injection

Sometimes the application does not display query results or errors. An attacker can still extract data one bit at a time by asking true/false questions and observing a difference in behaviour, for example whether a product is displayed at all:

```text
Input:  labitem' AND SUBSTRING((SELECT password FROM users LIMIT 1),1,1) = 'a'--
```

If the first character of the stored password is `a`, the condition is true and the page shows the product; otherwise it shows nothing. Repeating this for every position and character recovers the value. This is slow but fully automated with tools, and it requires no error messages at all.

### Stacked queries

Some drivers allow multiple statements separated by a semicolon in one call. An attacker can append a second statement:

```text
Input:  labitem'; DROP TABLE lab_notes;--
```

If the driver executes stacked statements and the database role has the privilege, the second statement runs. This is one reason least-privilege database roles matter (see [[Database-Security]]). SQLite's Python driver, for example, does not execute stacked statements by default, while some other configurations do; never rely on that as your defence.

> [!note]+ Time-based blind injection
>
> A related technique uses a delay function (for example `SLEEP(5)` in MySQL) to encode a true/false answer in the response time. It follows the same logic as boolean-based blind injection but relies on timing rather than page content. Both are extraction techniques; both are defeated by parameterised queries.

## Level 2: data flow of the flaw and the fix

```mermaid
flowchart TD
    U["Untrusted input"] --> V{How is query built?}
    V -->|"Concatenation / f-string"| X["One string: code + data mixed"]
    X --> P["DB parses attacker text as SQL"]
    P --> C["Injection: structure changes"]
    V -->|"Parameter binding"| Q["SQL template + separate value"]
    Q --> R["DB parses template; value is data only"]
    R --> S["Input compared literally; no injection"]
```

The single decision point is how the query is assembled. Everything downstream follows from it.

## Level 3: attack surface, impact, and detection

Attack prerequisites are simply an input that reaches a query and a database error or behavioural difference the attacker can observe. Some injections are blind and need only a timing or content difference.

Impact can include:

- Confidentiality: reading arbitrary tables, including credentials and personal data.
- Integrity: modifying or deleting records, escalating privileges by inserting an admin user.
- Availability: dropping tables or locking the database.
- Pivoting: with a highly privileged database account, reading files or executing commands on the database host.

Detection options include web application firewall rules (noisy and bypassable), code review and SAST (see [[Static-Application-Security-Testing]]), dynamic scanning with OWASP ZAP (see [[Dynamic-Application-Security-Testing]]), and log monitoring for SQL error patterns or repeated rejected inputs (see [[Logging-Security]]).

Common mistakes beyond concatenation include trusting hidden fields or cookies as "safe", relying on client-side validation, and using stored procedures that themselves concatenate input. Stored procedures are not automatically safe.

## Level 4: vulnerable and corrected code

The following Python examples use SQLite for portability in a lab. The same principle applies to PostgreSQL with `psycopg`, where the placeholder is `%s`.

### Vulnerable version

```python
# VULNERABLE LAB EXAMPLE - never deploy
import sqlite3

def get_user(connection, name):
    sql = "SELECT id, name FROM users WHERE name = '" + name + "'"
    cursor = connection.execute(sql)        # FLAW: input becomes part of the SQL
    return cursor.fetchall()

# Lab demonstration with a harmless payload:
# name = "labuser' OR '1'='1"
# Effective SQL: SELECT id, name FROM users WHERE name = 'labuser' OR '1'='1'
```

Line by line:

- `sql = ... + name + ...` places the user-supplied `name` inside quotes in the SQL text.
- The payload `labuser' OR '1'='1` closes the string literal and adds an always-true condition, so `fetchall()` returns every row rather than the one intended.
- Because the database parses the combined string as one program, the injected characters become operators.

### Corrected version

```python
# CORRECTED - parameterised query with a placeholder
import sqlite3

def get_user(connection, name):
    sql = "SELECT id, name FROM users WHERE name = ?"
    cursor = connection.execute(sql, (name,))   # value passed separately as data
    return cursor.fetchall()

# With name = "labuser' OR '1'='1", the database looks for a user
# literally named "labuser' OR '1'='1" and returns no rows.
```

Why this is correct, line by line:

- The SQL text contains a `?` placeholder, so the statement's structure is fixed before any value is considered.
- `(name,)` is a tuple of parameters. The driver sends the SQL and the values through different channels of the database protocol.
- The malicious string is compared as a literal value. It cannot terminate the string literal or add operators because it is never parsed as SQL.
- This works identically for numbers, strings, and dates, and is the only method you should use for user-controlled values. Identifiers such as table names cannot be parameterised; use an allowlist for those.

### ORM considerations

Object-relational mappers (ORMs) such as Django's ORM and SQLAlchemy build parameterised queries by default, so normal filter calls are safe:

```python
# SAFE - Django ORM parameterises behind the scenes
User.objects.filter(name=user_input)
```

But ORMs provide escape hatches that can reintroduce injection:

```python
# VULNERABLE - raw SQL with string formatting through the ORM
User.objects.raw("SELECT * FROM app_user WHERE name = '%s'" % user_input)
```

```python
# VULNERABLE - Django extra() with interpolated where clause
User.objects.extra(where=["name = '%s'" % user_input])
```

With `raw()` and `extra()`, you are back to building SQL strings. If you must use them, pass parameters correctly (`raw(sql, params)`) or avoid them. The same caution applies to raw cursors: `cursor.execute("... WHERE id = %s", (value,))` is safe, but f-strings are not.

### Verifying the fix in the lab

1. Run the vulnerable function with the payload `labuser' OR '1'='1` and observe that it returns all users. This confirms the flaw in your isolated lab app.
2. Run the corrected function with the same payload and confirm it returns zero rows (or only a literal match), proving the value is treated as data.
3. Try a union payload and a boolean-based payload against the corrected function; both must fail to change the result structure.
4. Use a SAST tool (Bandit or Semgrep) and a DAST tool (OWASP ZAP) against your own app and confirm the injection is reported before the fix and absent after it. See [[Application-Security-Testing]].
5. Confirm the database role used by the app is not a superuser, so even a hypothetical injection has limited reach ([[Database-Security]]).

## Level 5: advanced considerations

- Second-order injection. A value is safely stored, then later retrieved and concatenated into a different query. Parameterisation must be applied at every query, not only where input first enters.
- NoSQL injection. Document databases have their own injection class (for example operator objects in MongoDB queries). Validate types strictly rather than relying on SQL parameterisation.
- Prepared statement limits. Some drivers only prepare statements on the server after repeated use; binding is still the correct approach. Very large IN-clauses may need chunking or temporary tables rather than interpolation.
- Identifier quoting. Table and column names cannot be parameters. Map user-chosen sort fields to a fixed allowlist of column names.
- Defence in depth. Combine parameterisation with least-privilege roles, input validation ([[Input-Validation]]), WAF rules, and monitoring. None replaces the first control.
- Testing discipline. Add a regression test for each discovered injection: submit the exact payload that used to work and assert the safe behaviour. This prevents recurrence as code changes.

---

## References

- [SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — OWASP Cheat Sheet Series. Accessed 2026-11-23.
- [OWASP Top 10: A03:2021 Injection](https://owasp.org/Top10/A03_2021-Injection/) — OWASP, 2021. Accessed 2026-11-23.
- [CWE-89: Improper Neutralization of Special Elements used in an SQL Command](https://cwe.mitre.org/data/definitions/89.html) — MITRE, current version. Accessed 2026-11-23.
- [WSTG: Testing for SQL Injection](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/05-Testing_for_SQL_Injection/) — OWASP Web Security Testing Guide, current version. Accessed 2026-11-23.
- [Python documentation: sqlite3 — DB-API 2.0](https://docs.python.org/3/library/sqlite3.html) — Python Software Foundation, current version. Accessed 2026-11-23.
- [Django documentation: QuerySet API reference (raw and extra)](https://docs.djangoproject.com/en/stable/ref/models/querysets/) — Django Software Foundation, current stable version. Accessed 2026-11-23.
