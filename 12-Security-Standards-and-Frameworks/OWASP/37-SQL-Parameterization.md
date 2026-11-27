---
title: SQL Parameterization
module: Security Standards and Frameworks
category: Practice and Labs
difficulty: Intermediate
tags:
  - owasp
  - sql-injection
  - databases
  - secure-code
  - python
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
  - https://owasp.org/www-community/attacks/SQL_Injection
---

# SQL Parameterization

> [!info]+ Key idea
>
> A parameterized query sends the SQL structure and the data separately. The database treats data as values, never as SQL code. This removes the root cause of SQL injection.

## Introduction

SQL injection happens when untrusted input changes the meaning of a database query. It is old, well understood, and still common. The reason is simple: many applications build SQL by joining strings together. If a user controls part of the string, the user can control the query.

The fix is equally simple in principle. Never place user data into the SQL text. Send the SQL text with placeholders, then supply the data separately. The database driver handles the rest.

This note explains the mechanism, shows vulnerable and corrected code in several languages, and gives a local verification script. See [[09-A05-2025-Injection]] for the OWASP Top 10 2025 risk category and [[29-Cheat-Sheet-Series]] for implementation guidance.

## How Injection Works

Consider an application that looks up a user by name. The intended query is:

```sql
SELECT id, email FROM users WHERE name = 'alice'
```

If the application builds this string by concatenation, an attacker can supply a value such as `alice' OR '1'='1`. The resulting query becomes:

```sql
SELECT id, email FROM users WHERE name = 'alice' OR '1'='1'
```

The condition is now always true. The query returns every user. With a `UNION` clause, an attacker can read data from other tables. With stacked statements, an attacker may modify data. With blind techniques, the attacker infers data from true or false responses or from response timing.

> [!important]+ The root cause is structural
>
> Injection is not caused by special characters alone. It is caused by mixing code and data in one string. Encoding quotes does not fix the design, because databases and drivers decode values in different ways.

### Forms of SQL Injection

- In-band injection returns data directly in the response, often through a `UNION` query.
- Boolean blind injection asks true or false questions and infers data from response differences.
- Time-based blind injection asks the database to delay its response when a condition is true.
- Out-of-band injection makes the database send data to a system the attacker controls. This depends on database features and network access.
- Second-order injection stores a malicious value and triggers it later in a different query.

All forms share the same root cause. Parameterization addresses all of them when applied consistently.

## How Parameterization Works

A parameterized query has two phases.

1. The application sends the SQL statement with placeholders to the database. The database parses the statement and builds an execution plan. The placeholders are not values yet.
2. The application sends the values. The database binds them to the placeholders. Values are never parsed as SQL.

```mermaid
flowchart TD
  A["Application builds SQL with placeholders"] --> B["Database parses statement"]
  B --> C["Execution plan created"]
  C --> D["Application sends bound values"]
  D --> E["Database binds values to placeholders"]
  E --> F["Query executes with data as values"]
  G["Attacker controls a value"] --> D
```

The diagram shows why parameterization works. Parsing happens before values arrive. An attacker who controls a value cannot introduce new SQL structure.

### Placeholder Styles

Different drivers use different placeholder syntaxes.

- Python DB-API with sqlite3 and psycopg uses `?` or `%s` depending on the driver.
- JDBC uses `?`.
- PDO supports `?` and named placeholders such as `:name`.
- Go's database/sql uses `$1`, `$2` for PostgreSQL and `?` for MySQL.

The exact syntax belongs to the driver. Check the documentation for your stack. The principle is identical.

## Vulnerable and Corrected Python Code

Purpose: demonstrate SQL injection and its correction with a local SQLite database.
Prerequisites: Python 3.9 or later. Dependencies: standard library `sqlite3`. Installation: none.
Security considerations: the payloads are synthetic and the database is local. Do not point this code at any shared database.

```python
import sqlite3

def vulnerable_lookup(username: str):
    connection = sqlite3.connect("lab.db")
    cursor = connection.cursor()
    sql = "SELECT id, email FROM users WHERE name = '" + username + "'"
    cursor.execute(sql)
    return cursor.fetchall()
```

Vulnerable version explanation: the value is concatenated into SQL. A username containing a quote can change the query structure. The function also leaves the connection open, which is a separate quality issue. Code status: NOT_TESTED.

```python
import sqlite3

def corrected_lookup(username: str):
    with sqlite3.connect("lab.db") as connection:
        cursor = connection.cursor()
        cursor.execute(
            "SELECT id, email FROM users WHERE name = ?",
            (username,),
        )
        return cursor.fetchall()
```

Corrected version explanation: the question mark is a placeholder. The tuple is the parameter sequence. The driver sends the value separately, so the database never parses it as SQL. The context manager closes the connection.

Expected output format: a list of row tuples, such as `[(1, "learner@example.test")]` for a synthetic user. This note does not print results because it was not executed. Error handling: a malformed query raises `sqlite3.Error`; production code should catch it and log without echoing the SQL. Limitations: SQLite placeholder syntax differs from other drivers. Code status: NOT_TESTED.

> [!warning]+ Parameterization does not validate
>
> A parameterized query with an enormous input still consumes resources. Validate length and type separately, and apply limits at the database and application layers.

## Dynamic Identifiers Need an Allowlist

Placeholders can represent values. They cannot represent table names, column names, or sort direction. A query such as `SELECT * FROM ?` is not valid because the database must know the structure before binding.

When a user chooses a column to sort by, map the choice to a fixed allowlist.

```python
SORT_COLUMNS = {
    "name": "name ASC",
    "created": "created_at DESC",
    "email": "email ASC",
}

def list_users(order: str):
    clause = SORT_COLUMNS.get(order)
    if clause is None:
        raise ValueError("unsupported sort order")
    with sqlite3.connect("lab.db") as connection:
        cursor = connection.cursor()
        cursor.execute(f"SELECT id, name, email FROM users ORDER BY {clause}")
        return cursor.fetchall()
```

Explanation: the f-string is safe here because `clause` is selected from a fixed dictionary, never from user text directly. This is the correct pattern for dynamic identifiers: validate against an allowlist, then use the trusted value.

Expected output format: a list of rows ordered by the chosen column. Error handling: an unsupported choice raises `ValueError`. Limitations: the map must be maintained when the schema changes. Code status: NOT_TESTED.

## Common Mistakes with Parameters

1. Placing quotes around a placeholder, such as `'?'`. This sends the placeholder as a literal string.
2. Building an `IN` clause with concatenated values. Build a placeholder list of the correct length instead.
3. Using string formatting to add values, including f-strings.
4. Assuming an ORM makes raw SQL safe. Raw SQL inside an ORM needs parameters too.
5. Trusting stored procedure names built from user input.
6. Encoding user input with `html.escape` before placing it in SQL. This is the wrong context.
7. Forgetting that a value from a trusted internal service can still be attacker-controlled if that service was compromised.

### IN Clause Example

```python
ids = [1, 2, 3]
if not ids:
    rows = []
else:
    placeholders = ",".join("?" for _ in ids)
    sql = f"SELECT id FROM users WHERE id IN ({placeholders})"
    with sqlite3.connect("lab.db") as connection:
        rows = connection.execute(sql, tuple(ids)).fetchall()
```

Explanation: the number of placeholders is derived from the number of values. The values are still bound separately. Only the placeholder list is generated as text, and it contains no user data. Code status: NOT_TESTED.

## Other Languages

### Java JDBC

```java
String sql = "SELECT id FROM users WHERE name = ?";
try (PreparedStatement statement = connection.prepareStatement(sql)) {
    statement.setString(1, username);
    try (ResultSet results = statement.executeQuery()) {
        while (results.next()) {
            System.out.println(results.getInt("id"));
        }
    }
}
```

Explanation: `PreparedStatement` parses the SQL before values are set with `setString`. Do not concatenate the username into the SQL string. Prerequisites: a JDBC driver and a local database. Code status: NOT_TESTED.

### Node.js with node-postgres

```javascript
const { Pool } = require("pg");
const pool = new Pool();

async function lookup(username) {
  const result = await pool.query(
    "SELECT id FROM users WHERE name = $1",
    [username]
  );
  return result.rows;
}
```

Explanation: `$1` is a placeholder and the array supplies the value. Prerequisites: the `pg` package and a local database. Install with `npm install pg`. Code status: NOT_TESTED.

### PHP with PDO

```php
$statement = $pdo->prepare("SELECT id FROM users WHERE name = :name");
$statement->execute(["name" => $username]);
$rows = $statement->fetchAll();
```

Explanation: the named placeholder `:name` is bound during execution. Prerequisites: PDO and a driver. Code status: NOT_TESTED.

## Verification Script

The following script uses an in-memory SQLite database, so it is safe to run locally. It demonstrates that a synthetic injection payload does not change the result of a parameterized query.

Purpose: compare a concatenated query with a parameterized query on local synthetic data.
Prerequisites: Python 3.9 or later. Dependencies: standard library only. Installation: none.

```python
import sqlite3

PAYLOAD = "alice' OR '1'='1"

def build_database() -> sqlite3.Connection:
    connection = sqlite3.connect(":memory:")
    connection.execute("CREATE TABLE users (id INTEGER, name TEXT, secret TEXT)")
    connection.executemany(
        "INSERT INTO users VALUES (?, ?, ?)",
        [(1, "alice", "synthetic-one"), (2, "bob", "synthetic-two")],
    )
    return connection

def run_checks() -> None:
    connection = build_database()
    vulnerable_sql = "SELECT id FROM users WHERE name = '" + PAYLOAD + "'"
    vulnerable_rows = connection.execute(vulnerable_sql).fetchall()
    safe_rows = connection.execute(
        "SELECT id FROM users WHERE name = ?", (PAYLOAD,)
    ).fetchall()
    print(f"vulnerable rows: {len(vulnerable_rows)}")
    print(f"parameterized rows: {len(safe_rows)}")
    connection.close()

if __name__ == "__main__":
    run_checks()
```

Explanation: the in-memory database holds two synthetic users. The concatenated query returns both rows because the injected condition is true. The parameterized query returns no rows because no user has that exact name.

Expected output format: two lines with row counts. This note does not print counts because it was not executed. Error handling: malformed SQL raises `sqlite3.Error`. Limitations: this demonstrates one payload in one database. Code status: NOT_TESTED.

Testing method: run the script and confirm that the vulnerable count is greater than the parameterized count. Then change the payload to a normal name and confirm that both return the same single row.

## Mapping to Standards

| Topic | ASVS area | WSTG area | Risk |
|---|---|---|---|
| Parameterized queries | Encoding and sanitization | SQL injection tests | [[09-A05-2025-Injection]] |
| Dynamic identifiers | Access control and input validation | Input validation tests | Injection |
| ORM raw queries | Data access | SQL injection tests | Injection |
| Resource limits | Business logic | Denial of service tests | [[20-API4-Unrestricted-Resource-Consumption]] |

## Limitations

Parameterization prevents SQL injection through values. It does not solve every database security problem.

- It does not enforce authorization. A valid parameterized query can still read another user's record. See [[05-A01-2025-Broken-Access-Control]].
- It does not protect against excessive results. Add `LIMIT` and validate page sizes.
- It does not protect the connection string or credentials.
- It does not fix a compromised database account with excessive privileges. Use least privilege.
- Dynamic identifiers still need allowlists.

## Stored Procedures and ORMs

Two common shortcuts deserve attention.

### Stored Procedures

A stored procedure is SQL code saved in the database. Calling a stored procedure can be safe, but only if the call uses parameters. A procedure that builds SQL internally by concatenation is just as vulnerable as application code.

```sql
CREATE PROCEDURE lookup_user(IN supplied_name VARCHAR(80))
BEGIN
  SET @sql = CONCAT('SELECT id FROM users WHERE name = ''', supplied_name, '''');
  PREPARE statement FROM @sql;
  EXECUTE statement;
END
```

Explanation: this procedure is vulnerable because it concatenates the input into SQL before preparing it. The safe version uses a parameterized statement inside the procedure or a plain parameterized `SELECT`. Do not assume that moving SQL into the database removes injection risk.

### Object-Relational Mappers

An object-relational mapper (ORM) builds queries from application objects. Most ORMs parameterize values automatically. This makes accidental injection less likely. The risk returns when a developer uses raw SQL features of the ORM with string formatting.

The rule is the same: if you write SQL text, use placeholders. If you use the ORM's query builder, let it build the statement. Never pass a formatted string to a raw query method.

## Blind Injection and Detection

Not every injection returns data. In a blind case, the attacker asks questions through side effects.

Boolean blind injection uses two requests. One asks a true condition and one asks a false condition. If responses differ, the attacker can infer data one bit at a time. Time-based blind injection adds a delay on true conditions. The attacker measures response time.

Detection from the defender side has two parts.

1. Code review finds concatenation and raw query methods. This is the reliable method because it addresses the root cause.
2. Testing with controlled markers finds behaviour that changes unexpectedly. Send a harmless value containing a quote and observe whether the application errors or returns a different result set.

Do not rely on error messages to detect injection. A well-configured application hides database errors, so an attack can succeed without any visible error.

> [!tip]+ Use markers, not exploit payloads
>
> For routine verification, send a value such as `lab' --` and observe the result. You do not need a destructive payload to prove that concatenation is present. This keeps the test safe in a lab and reduces side effects.

## Database Hardening as Defence in Depth

Parameterization is the primary control. These additional controls limit impact when a flaw exists.

- Use a database account with least privilege. The application should not be able to drop tables or read unrelated schemas.
- Avoid a single account with administrator rights for every service.
- Disable detailed database errors in responses to users.
- Keep the database patched.
- Separate the application database from reporting and analytics accounts.
- Apply resource limits on query time and result size.
- Monitor for unusual query patterns and high result counts.

These controls do not replace parameterization. They reduce the damage when something goes wrong.

## Worked Second-Order Example

Second-order injection is worth understanding because it defeats naive testing. The application stores a value safely, then uses it unsafely later.

Phase one: a user registers with a name that contains a quote. The registration query is parameterized, so nothing breaks. The value is stored exactly as supplied.

Phase two: an administrative page displays reports by searching for the stored name using string concatenation. The stored value changes the query structure at that later point. The attacker never attacks the administrative page directly.

The fix is to parameterize the second query as well. Every query is a new boundary. A value being "from our own database" does not make it trusted.

```python
def report_for_name(name_from_storage: str):
    with sqlite3.connect("lab.db") as connection:
        cursor = connection.cursor()
        cursor.execute(
            "SELECT id, total FROM reports WHERE owner = ?",
            (name_from_storage,),
        )
        return cursor.fetchall()
```

Explanation: the stored value is bound as a parameter. Even if it contains quotes, it cannot change the query. Code status: NOT_TESTED.

## Testing in a Local Vulnerable Application

Use Juice Shop or WebGoat from [[33-Juice-Shop-and-WebGoat]] to practise detection. Find an endpoint that accepts a search term. Submit a harmless marker with a quote and observe whether the response changes in a way that suggests the query structure changed. Then use the proxy from [[32-ZAP]] to replay the request with a controlled variation.

Record the endpoint, the parameter, the request, and the observation. Do not run bulk extraction against any target that is not your own lab. The goal is to learn the pattern, not to extract data.

## Parameterization Across Query Types

The same rule applies to every statement type, not only `SELECT`.

```python
def insert_note(owner: str, title: str, body: str) -> int:
    with sqlite3.connect("lab.db") as connection:
        cursor = connection.cursor()
        cursor.execute(
            "INSERT INTO notes (owner, title, body) VALUES (?, ?, ?)",
            (owner, title, body),
        )
        return cursor.lastrowid

def rename_note(note_id: int, new_title: str) -> bool:
    with sqlite3.connect("lab.db") as connection:
        cursor = connection.cursor()
        cursor.execute(
            "UPDATE notes SET title = ? WHERE id = ?",
            (new_title, note_id),
        )
        return cursor.rowcount == 1

def delete_note(note_id: int) -> bool:
    with sqlite3.connect("lab.db") as connection:
        cursor = connection.cursor()
        cursor.execute("DELETE FROM notes WHERE id = ?", (note_id,))
        return cursor.rowcount == 1
```

Explanation: all three functions bind values. The `rowcount` check in the update and delete functions is a small integrity improvement: it detects when the expected row was not changed. This helps identify authorization mistakes, because an authorized user should affect exactly one row.

Expected output format: an integer identifier from `insert_note` and booleans from the other two functions. Error handling: database errors propagate; catch them at the boundary. Limitations: these functions do not check whether the caller may modify the note. Add that check before calling them. Code status: NOT_TESTED.

## Review Checklist

Use this checklist when reviewing a data access layer.

1. Search the code for string concatenation, f-strings, and format calls near SQL keywords.
2. Inspect raw query methods in ORMs.
3. Check stored procedures for internal concatenation.
4. Check dynamic column and table names against allowlists.
5. Check `IN` clauses and bulk updates for generated placeholders.
6. Check that values from storage and internal services are also bound.
7. Confirm that database errors are not returned to users.
8. Confirm that the database account has least privilege.
9. Confirm that query time and result size are limited.
10. Add a regression test with a harmless marker value.

A review that follows this list finds most injection flaws before deployment. It also produces evidence for [[27-ASVS]] verification and [[28-WSTG]] test planning.

## Common Defensive Patterns in Data Access

A data access layer is a good place to enforce consistency. Centralize query construction so that a reviewer can inspect one module rather than every handler.

- Use a small set of helpers for select, insert, update, and delete operations. Each helper accepts values as parameters.
- Make raw query methods obvious in code review by naming them clearly and restricting their use.
- Log query failures with a correlation identifier, but never log the full query with bound values.
- Add a test that submits a harmless marker to each data entry point and asserts that no extra rows are returned.
- Apply least privilege to the database account so that a flaw cannot drop tables or read unrelated schemas.

These patterns reduce the chance that one developer will introduce concatenation in a new feature. They also make [[27-ASVS]] verification easier, because the controls live in one place.

## Why Encoding Is Not the Fix

A common misconception is that escaping quotes at the input layer prevents SQL injection. It does not. SQL dialects differ in how they handle quotes and escapes. A database driver may decode a value again before parsing it. A value that looks safe after HTML escaping can still change a query.

The wrong approach produces two kinds of failure. First, legitimate data such as a name containing an apostrophe is displayed with visible escape characters. Second, a determined attacker finds a representation that bypasses the escaping and still changes the structure.

Parameterization avoids both problems because no transformation is needed. The database receives the value as data. Display concerns are handled separately by output encoding, as described in [[36-Input-Validation-and-Output-Encoding]].

## Documenting the Data Access Contract

Write down what each data access function expects. State the types, the allowed length, and the caller identity. This contract makes it clear where validation belongs and where parameterization belongs.

A function that accepts a user identifier as an integer can reject a string before reaching the database. A function that accepts a free-text search term must parameterize it. A function that accepts a sort choice must map it to an allowlist. Recording these rules prevents a future developer from treating all inputs the same way.

| Input kind | Validation | Database handling |
|---|---|---|
| Numeric identifier | Type and range check | Bound parameter |
| Free-text search | Length limit | Bound parameter |
| Sort column | Allowlist | Trusted clause from map |
| Page size | Range check | Bound parameter or fixed constant |

## Final Checklist

Before accepting a data access change, confirm the following in one short review.

- Every value entering SQL text is bound as a parameter.
- Every dynamic identifier comes from a fixed allowlist.
- Batch queries generate placeholders from value counts, not from user text.
- Stored procedures do not concatenate inputs internally.
- Raw query helpers in ORMs use placeholders.
- A harmless marker test exists for each entry point.

A review that follows this checklist takes minutes and prevents the most common injection flaw in web applications.

## Summary

SQL injection comes from mixing code and data. Parameterized queries keep them separate. Use them for every value, use allowlists for identifiers, and remember that parameterization is one control in a larger database security design.

## References

- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection) — OWASP. Accessed 2026-11-27.
- [OWASP Query Parameterization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Query_Parameterization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-27.
- [Python sqlite3 documentation](https://docs.python.org/3/library/sqlite3.html) — Python Software Foundation. Accessed 2026-11-27.
- [PostgreSQL prepared statements documentation](https://www.postgresql.org/docs/current/sql-prepare.html) — PostgreSQL. Accessed 2026-11-27.
