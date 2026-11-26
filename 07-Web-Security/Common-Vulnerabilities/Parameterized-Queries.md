---
title: Parameterized Queries
aliases:
  - Prepared Statements
  - Bound Parameters
tags:
  - web-security
  - injection
  - sql
  - defense
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Parameterized Queries

> [!info]+ Key idea
>
> A parameterized query sends the SQL code and the data over separate channels. The database parses the code first and treats later values strictly as data. This single habit removes the root cause of SQL injection.

## 1. Fundamentals

A parameterized query is a query with placeholders. The application supplies the query text and a list of values. The database driver sends them separately. The database parses the text into a fixed structure. It then binds each value into that structure. A value can never become a keyword, an operator, or a new clause.

The technique is also called a prepared statement. Some databases prepare the statement once and reuse it. Others simply bind values at execution. Both forms give the same security property. The query structure is decided before values arrive.

### 1.1 Why separation works

SQL injection happens because a concatenated query is one string. The database parses that string and cannot tell which part came from the developer. A parameterized query gives the database two things. The first is a statement with holes. The second is values for those holes. The parser has finished before the values are inserted. There is no way for a value to change the parse tree.

Think of a fill-in-the-blank form. The blanks accept writing, not new instructions. Whatever you write in a blank stays in that blank. This is the mental model to keep.

### 1.2 Comparison with escaping

Escaping tries to make a dangerous string safe by adding backslashes or doubling quotes. It depends on knowing every rule of the target parser. It fails when a second layer decodes the value. It fails when the encoding changes.

Binding does not transform the value. It changes how the value is delivered. The parser never sees the value as text to interpret. This is why binding is reliable and escaping is fragile. Use escaping only for output contexts such as HTML, where binding does not apply.

### 1.3 A short history

Prepared statements appeared in early relational database systems. They were designed for performance. A statement could be compiled once and run many times with different values. Security researchers later recognised the more important benefit. The structure stays fixed, so injection is impossible. Modern guidance treats them as the primary control for [[SQL-Injection]].

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy data. Use them only in your own test environment.

## 2. Technical internals

### 2.1 The two-channel model

A database driver usually performs several steps. It sends the statement text to the database. The database parses and compiles it. The driver sends parameter values with type information. The database binds them to the compiled plan. It executes the plan and returns rows.

Because the values arrive after parsing, special characters in them have no syntactic meaning. A quote is just a character inside a string. A semicolon does not end a statement. The word `UNION` is ordinary text.

This property holds for every injection variant. A union cannot be added because the text cannot become an operator. A conditional delay cannot be added because the text cannot become a function call. Error-based payloads stay literal. This is why one control fixes the whole family described in [[SQL-Injection]].

### 2.2 Placeholder styles

Different drivers use different markers.

| Driver or database | Placeholder style |
|---|---|
| Python DB-API with SQLite or PostgreSQL | `%s` or `?` |
| PostgreSQL native drivers | `$1`, `$2`, and so on |
| Java JDBC | `?` |
| PDO with MySQL | `?` or named markers |

Always follow the driver documentation. Mixing styles causes errors. The important rule is that every value uses a placeholder.

### 2.3 Request and response flow

The browser sends a value. The application chooses a statement with placeholders. The driver sends the statement and the values. The database returns rows.

```mermaid
flowchart TD
    A["Browser sends value"] --> B["Application selects fixed SQL text"]
    B --> C["Driver sends statement for parsing"]
    C --> D["Database builds fixed plan"]
    D --> E["Driver binds value as data"]
    E --> F["Database executes plan"]
    F --> G["Rows returned"]
    B -. "No string join" .-> H["Input cannot change structure"]
    H --> D
```

The diagram shows that the value never enters the statement text. That is the entire defence.

### 2.4 Vulnerable and secure code in Python DB-API

The example uses SQLite through the standard library.

```python
# Label: deliberately vulnerable query, lab use only.
def vulnerable_find(cursor, title):
    sql = "SELECT body FROM notes WHERE title = '" + title + "'"
    return cursor.execute(sql).fetchall()

# Label: secure query with a bound parameter.
def secure_find(cursor, title):
    sql = "SELECT body FROM notes WHERE title = ?"
    return cursor.execute(sql, (title,)).fetchall()
```

The secure version passes a tuple as the second argument. The tuple must be a sequence even for one value. The trailing comma in `(title,)` makes it a tuple. Without the comma, Python passes a string and the driver may treat each character as a parameter.

### 2.5 Django ORM

Django's object relational mapper builds parameterized queries for you.

```python
# Label: deliberately vulnerable Django raw query, lab use only.
from django.db import connection

def vulnerable_find(request):
    title = request.GET.get("title", "")
    with connection.cursor() as cursor:
        cursor.execute(
            "SELECT body FROM notes WHERE title = '" + title + "'"
        )
        return cursor.fetchall()

# Label: secure Django ORM query.
from notes.models import Note

def secure_find(request):
    title = request.GET.get("title", "")
    return list(Note.objects.filter(title=title).values_list("body", flat=True))

# Label: secure Django raw query with a parameter tuple.
def secure_raw_find(request):
    title = request.GET.get("title", "")
    with connection.cursor() as cursor:
        cursor.execute("SELECT body FROM notes WHERE title = %s", [title])
        return cursor.fetchall()
```

The ORM form is usually best. It also handles quoting for different database back ends. The secure raw form is useful when an ORM cannot express a query.

### 2.6 Express.js with PostgreSQL

The `pg` library uses numbered placeholders.

```javascript
// Label: deliberately vulnerable Express query, lab use only.
app.get("/notes-vulnerable", async (req, res) => {
  const sql = "SELECT body FROM notes WHERE title = '" + req.query.title + "'";
  const result = await client.query(sql);
  res.json(result.rows);
});

// Label: secure Express query with a bound parameter.
app.get("/notes-safe", async (req, res) => {
  const sql = "SELECT body FROM notes WHERE title = $1";
  const result = await client.query(sql, [req.query.title]);
  res.json(result.rows);
});
```

The second argument is an array of values. The first value fills `$1`. A second value would fill `$2`. Never build the array by joining strings.

Notice that the query text in the secure handler is a constant. It is written once and never changed at runtime. This is a useful review heuristic. If the first argument to a query call is not a constant, ask why. Sometimes a dynamic query is legitimate, such as an optional filter. In those cases, build the text from fixed fragments and bind every value.

### 2.7 Dynamic column names

Parameters can bind values. They cannot bind identifiers such as column names or table names. If a user chooses a sort column, map the choice to a fixed allowlist.

```python
# Label: safe dynamic ordering with an allowlist.
SORT_COLUMNS = {"title": "title", "date": "created_at"}

def safe_sorted(cursor, choice):
    column = SORT_COLUMNS.get(choice)
    if column is None:
        raise ValueError("invalid sort column")
    # The column comes only from the allowlist, never from the request.
    return cursor.execute("SELECT title FROM notes ORDER BY " + column).fetchall()
```

The concatenation here is safe because the value comes from a developer-controlled map. The user never supplies the raw identifier. Validate the choice before lookup.

## 3. Security analysis

### 3.1 Root cause addressed

Parameterized queries remove the mixing of code and data. That is the root cause of every SQL injection variant in this chapter. Bound values cannot add operators, close literals, or start new statements.

### 3.2 Affected component

The control belongs in the data access layer. Every query that uses request data must use it. A single missed query can reopen the flaw. Centralize database access so that review is possible.

### 3.3 Prerequisites for success

The developer must use the placeholder correctly. The number of placeholders must match the number of values. The driver must support binding. Most modern drivers do.

### 3.4 Impact of correct use

Correct use prevents injection regardless of input content. It also improves performance when statements are reused. It can improve clarity because the query text is separated from data.

The control is complete for values. It does not cover identifiers. A table name or column name cannot be bound. Use a fixed allowlist for these. Map a user choice such as a sort field to a known identifier before adding it to the query text. Never add a raw request value as an identifier.

### 3.5 Limitations

Parameters do not validate business rules. They do not enforce authorization. They do not protect identifiers. Use an allowlist for identifiers. Use authorization checks for access decisions. Use validation for shape and length.

## 4. Implementation guidelines

### 4.1 Default rule

Use a placeholder for every value. Never join a request value into SQL. Treat an f-string or a format call near a query as a defect. Code review should flag it.

### 4.2 Batch operations

Batch inserts use the same rule. Build a statement with one set of placeholders and pass many value tuples. The driver repeats the execution. Do not build a long string of values.

```python
# Label: safe batch insert.
def insert_notes(cursor, rows):
    cursor.executemany(
        "INSERT INTO notes (title, body) VALUES (?, ?)",
        rows,
    )
```

The `executemany` method binds each tuple safely. It is also faster than many separate calls.

### 4.3 Stored procedures

Stored procedures can use parameters too. Call them through the driver's parameter API. A procedure that concatenates its own input is still vulnerable. Inspect the procedure body.

### 4.4 Common mistakes

A common mistake is to interpolate a value into a `LIKE` pattern without binding the whole pattern. Bind the pattern as a value. A second mistake is to assume an ORM is safe when using raw helpers. A third is to validate instead of binding. Validation is useful but not sufficient.

## 5. Practical implementation in the lab

### 5.1 Environment

Create a SQLite database with a `notes` table. Insert two dummy rows. Run Python and Node.js handlers on `127.0.0.1`. Record library versions.

```sql
-- Label: dummy schema for the local lab.
CREATE TABLE notes (title TEXT, body TEXT);
INSERT INTO notes VALUES ('alpha-note', 'dummy body one');
INSERT INTO notes VALUES ('beta-note', 'dummy body two');
```

This SQL creates a small table with dummy data. Run it only in the local lab.

### 5.2 Observing equivalence

Call both find functions with a normal title. Confirm they return the same rows.

```python
# Label: local lab demonstration call.
print(secure_find(con.cursor(), "alpha-note"))
```

Expected illustrative output:

```text
[('dummy body one',)]
```

This output is illustrative. It was not captured from a live database.

### 5.3 Testing with a hostile-looking value

In your own lab, pass a value containing a quote to both functions. The vulnerable function may change the query. The secure function should treat the value as text. Record both results. Use only dummy data.

### 5.4 Verification checklist

1. Confirm every query value uses a placeholder.
2. Confirm placeholder count matches value count.
3. Confirm identifiers come from allowlists.
4. Confirm ORM raw calls use parameter lists.
5. Confirm tests pass hostile-looking values.

### 5.5 Recording evidence

Record the database engine and driver versions. List each query call and the value shape you passed. Note whether the result stayed literal. State that output is illustrative if you did not capture it. This record is useful when you later document a fix.

### 5.6 Troubleshooting the lab

- If the driver reports the wrong number of parameters, count the placeholders.
- If a tuple of one value fails, add the trailing comma.
- If an ORM ignores the parameter, check the raw API signature.
- If results differ, compare the query text.

## 6. Advanced topics

### 6.1 Server-side prepared statements

Some drivers prepare statements on the server. The database caches the plan. This improves performance for repeated queries. It also makes the separation explicit. Enable server-side preparation where the driver supports it. Check the setting in production.

### 6.2 Parameterized queries in ORMs

An ORM generates SQL from model operations. It binds values automatically. Review any escape hatch such as `raw`, `extra`, or a raw cursor. These are the places where discipline can slip.

### 6.3 Defense in depth

Parameters are the primary control. Add input validation, least privilege, and monitoring. Validation catches malformed values early. Least privilege limits damage from a missed query. Monitoring detects probing. None replaces binding.

### 6.4 Secure review checklist

- Does every query use placeholders for values?
- Are identifiers from allowlists?
- Are raw ORM helpers parameterized?
- Are batch operations using executemany?
- Are tests present for hostile values?

### 6.5 Relationship to other notes

Parameterized queries are the fix for [[SQL-Injection]] and all its variants. The same principle of separating code from data appears in [[NoSQL-Injection]] and [[XPath-Injection]]. Read [[A05-2025-Injection]] for the category view.

### 6.6 How drivers bind values

A driver has two main approaches. In the first, it sends the statement text to the database and receives a compiled plan. It then sends the values with type information. In the second, it builds a protocol message that contains both the text and the values. The database parses the text and binds the values in one exchange.

Both approaches preserve the structure. The value is never spliced into the text. Some drivers quote values themselves before sending them. This is safe when done correctly by the driver because it knows the database's rules. It is different from application-level escaping, which is easy to get wrong.

Type information matters. A driver can send an integer as an integer rather than as text. This avoids implicit conversion and makes comparisons reliable. Pass values in their natural types. Do not turn every value into a string before binding.

### 6.7 Common anti-patterns

Review code for these patterns.

- An f-string that contains a request value and SQL keywords.
- A `.format()` call used to insert a value into SQL.
- A `%` string operation used to build a statement.
- A raw ORM method that receives a request dictionary.
- A stored procedure called by building a command string.
- A dynamic `ORDER BY` clause that uses a request value directly.
- A `LIKE` pattern built by concatenating a value with wildcard characters.

Each pattern can be replaced. Use placeholders for values. Use allowlists for identifiers. Build a LIKE pattern as a value and bind it.

### 6.8 Performance considerations

Prepared statements can improve performance because the database reuses the plan. This is most useful for queries executed many times with different values. Some pools disable server-side preparation by default. Check the setting.

There is a small cost to preparing a statement. For one-off queries, the cost is negligible. Do not avoid parameters for performance reasons. The security benefit is far more important. Measure before changing a working configuration.

### 6.9 Testing strategy

Write unit tests that pass hostile-looking values to every query function. A value containing a quote should be treated as text. A value containing a semicolon should not add a statement. Assert the exact rows returned. Run these tests in continuous integration.

Add a static analysis rule that flags string operations near query calls. Review any exception. A false positive is cheaper than a missed injection.

### 6.10 Enterprise patterns

Large teams centralize data access in a repository layer. Every query goes through that layer. The layer applies binding, timeouts, and logging. This makes review tractable. It also makes it easy to add a database firewall later.

Maintain a list of approved query patterns. New code should follow them. A code review checklist can ask whether any query text is built at runtime. If the answer is yes, require justification.

## 7. Summary

A parameterized query keeps SQL code and data separate. The database parses the code first, so values cannot change it. Use placeholders for every value and allowlists for identifiers. Prefer ORM query builders. Test in a local lab.

> [!important]+ Key takeaway
>
> If a query string contains a request value, replace it with a placeholder. This one change removes the whole injection class.

## 8. Operational Notes

### 8.1 Repository layer

Centralize data access in one module. Every query goes through it. The layer applies binding, timeouts, and logging. Review becomes a single activity. New code follows the same path.

### 8.2 Regression testing

Write a test for each query function with a hostile-looking value. Assert the exact rows returned. Run the test in continuous integration. A regression that replaces a parameter with concatenation will fail.

### 8.3 Lab evidence

Record the database engine, the driver version, and the placeholder style. Note the value shape you passed. State that output is illustrative if you did not capture it.

## 9. Deployment Checklist

1. Confirm every query value is passed through a placeholder.
2. Confirm no f-string or format call appears near a query call.
3. Confirm placeholder count matches the value count in each statement.
4. Confirm single-value tuples include the trailing comma.
5. Confirm identifiers such as column names come from fixed allowlists.
6. Confirm ORM raw helpers receive parameter lists and not concatenated strings.
7. Confirm batch inserts use the driver's batch API with value tuples.
8. Confirm stored procedures are called through the driver's parameter API.
9. Confirm procedure bodies do not concatenate their own input.
10. Confirm the query text is a constant wherever possible.
11. Confirm a repository layer centralises data access for review.
12. Confirm a static analysis rule flags string-built SQL.
13. Confirm a regression test passes hostile-looking values to every query function.
14. Confirm server-side preparation is enabled where the driver supports it.
15. Confirm database accounts have only the privileges the feature needs.
16. Confirm the lab records the database engine and driver version.
17. Confirm output is labelled illustrative if it was not captured.
18. Confirm review happens after any driver or framework upgrade.

## References

- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [OWASP Query Parameterization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Query_Parameterization_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [Python DB-API: PEP 249](https://peps.python.org/pep-0249/) — Python Software Foundation. Version: current. Accessed 2026-11-26.
- [Django database API: raw queries](https://docs.djangoproject.com/en/5.1/topics/db/sql/) — Django Software Foundation. Version: 5.1. Accessed 2026-11-26.
- [node-postgres: Parameterized queries](https://node-postgres.com/features/queries) — node-postgres project. Version: current. Accessed 2026-11-26.
- [OWASP A05:2025 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) — OWASP. Version: 2025. Accessed 2026-11-26.
