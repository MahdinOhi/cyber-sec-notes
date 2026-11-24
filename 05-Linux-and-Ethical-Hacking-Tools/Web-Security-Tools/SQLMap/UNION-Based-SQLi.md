---
title: UNION-Based SQL Injection
aliases:
  - UNION SQL Injection
  - UNION-Based-SQLi
tags:
  - web-security
  - sql-injection
  - sqlmap
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# UNION-Based SQL Injection

> [!info]+ Key idea
>
> UNION-based injection appends a second SELECT whose rows appear in the application's output. It is fast because a single request can return whole rows, but it requires the injected query to match the original query's column count and compatible data types.

## Why UNION works

SQL's `UNION` operator combines the result sets of two SELECT statements. If an application concatenates input into a query that displays rows, an attacker can close the original expression and add `UNION SELECT ...`. The database executes both statements and returns a combined result. If the application renders every row of that result, the attacker's data appears in the page.

The requirement is structural. The two SELECT statements must produce the same number of columns, and corresponding columns must have compatible types. This makes UNION injection a puzzle: first determine the column count, then find a column position whose type can carry text.

> [!warning]+ Authorized use only
>
> Use UNION techniques only against a local intentionally vulnerable application with dummy data. Never append queries to a public or third-party site. Snapshot the lab VM before a run.

## Determining the column count

The standard method is to add `ORDER BY n` to the original query and increase `n` until the database raises an error indicating that the column does not exist. If `ORDER BY 3` succeeds and `ORDER BY 4` fails, the original query selects three columns.

SQLMap automates this. `--union-cols` sets the range of column counts to test, and `--union-char` chooses the character used when brute-forcing values. `--union-from` supplies a table for the FROM clause when the DBMS requires one. `--union-values` provides explicit column values.

```bash
# UNION test with a bounded column range on a local lab page
python3 sqlmap.py -u 'http://127.0.0.1/products?id=1' \
  --technique=U \
  --union-cols=1-10 \
  --batch
```

The range is illustrative; choose a range consistent with the local application.

## Finding the display column

Once the count is known, the attacker supplies a row of distinct markers, one per column, and observes which marker appears in the page. That column position is the display column and can be used to return data.

If no marker appears, the application may render only the first row of the result, in which case the original condition must be made false so the injected row becomes first. This is a common reason a UNION attempt returns nothing even though the query executes.

## A worked example

Assume a vulnerable query:

```text
SELECT name, price, description FROM products WHERE id = <input>
```

It returns three columns. An injected input of `1 UNION SELECT 'a', 'b', 'c'` produces:

```text
SELECT name, price, description FROM products WHERE id = 1
UNION SELECT 'a', 'b', 'c'
```

If the page displays all three columns, the letters appear. Replacing `'a'` with `(SELECT database())` then displays the database name.

## Vulnerable and corrected code

```python
# VULNERABLE educational example - local lab only
from flask import Flask, request
import sqlite3

app = Flask(__name__)

@app.route('/products')
def products():
    pid = request.args.get('id', '1')
    db = sqlite3.connect('lab.db')
    cur = db.cursor()
    cur.execute("SELECT name, price, description FROM products WHERE id = " + pid)
    return str(cur.fetchall())
```

The query returns all matching rows, so an injected UNION row is displayed.

Corrected version:

```python
# CORRECTED version
@app.route('/products')
def products():
    pid = request.args.get('id', '1')
    if not pid.isdigit():
        return 'Invalid request', 400
    db = sqlite3.connect('lab.db')
    cur = db.cursor()
    cur.execute("SELECT name, price, description FROM products WHERE id = ?", (pid,))
    return str(cur.fetchall())
```

The injected text is bound as a value in the WHERE clause. It cannot add a UNION, so the result set structure is fixed.

## Advantages

UNION injection is fast: a single request can return an entire row of data, and character extraction is unnecessary. It also gives strong evidence, because the returned data is visibly controlled by the attacker. In a lab it is usually the first technique to try on a page that displays query results.

## Limitations and failure cases

The original query must display multiple rows, or the attacker must be able to suppress the original row so the injected one appears first.

Column count and types must match. A numeric column cannot carry a long string without conversion.

Some applications render only a fixed template and ignore extra rows.

The DBMS may require a FROM clause in a SELECT, which `--union-from` addresses.

Different DBMS and versions have different syntax for string literals and comments, so fingerprinting must succeed.

## False positives and negatives

A page that echoes all input can make a UNION payload appear to work even though no database query was influenced. Confirm by checking that the displayed value came from a subquery rather than from direct reflection of the payload text.

False negatives occur when the column count is outside the tested range, when the display column is not where the tester expects, when the application shows only one row, or when error-based or blind techniques would work but UNION was excluded. Try `--technique=BEU` on a local page to compare families.

## Verification and remediation

Capture one successful UNION request through [[Proxy-ZAP|ZAP]] and read the exact response. Confirm that a value computed by the database appears in the page. Inspect the local source to find the concatenation. After the fix, rerun with `--flush-session` and confirm UNION injection is no longer detected.

Defensive measures are parameterised queries, minimal result rendering, and generic error handling. Rendering fewer columns reduces the attack surface but is not a fix.

## Detection in logs

UNION traffic contains the keyword UNION combined with SELECT, ORDER BY probes, and markers. Logs and WAF rules can flag it. The durable control remains the code fix.

## Summary

UNION injection appends a result set to the original query so the application displays attacker-chosen data. It requires matching column count and compatible types, which SQLMap discovers automatically. It is fast and high-confidence when it works, but it needs a page that renders query rows. Parameterisation fixes it completely.

## The algebra of a UNION query

A UNION combines two result sets into one. Formally, if the original query produces a relation R with columns c1 through cn, and the injected SELECT produces a relation S with the same arity and compatible domains, the result is R âˆª S. The database requires matching arity because a relation is defined by its column structure. It requires compatible types because a union of a number column and a text column is undefined in most systems.

This explains the two puzzles a tester must solve. First, find n. Second, find a column position whose type can carry the data of interest. Once both are known, any scalar expression can be placed in that position and its value appears in the combined result.

The original query's result may be filtered by the application or displayed only partially. If the application shows only the first row, the attacker must make the original row disappear so the injected row becomes first. This is why UNION payloads often change the original condition to a false one, for example by using a nonexistent ID or a contradictory clause.

## Determining column count with ORDER BY

The standard technique uses the ordering clause as an oracle. `ORDER BY 1` sorts by the first column, `ORDER BY 2` by the second, and so on. When the number exceeds the query's column count, the database raises an error. By increasing the number until an error appears, the tester learns the count.

SQLMap automates this with `--union-cols`, which sets the range to test. A narrow range speeds up a lab exercise and reduces load. `--union-char` chooses the filler value used while brute-forcing the display column. `--union-from` supplies a FROM clause for databases such as Oracle that require one in a SELECT.

## Finding the display column

Once the count is known, the tester supplies a row of distinct markers. If the page shows one of them, that position is the display column. If none appears, either the injected row is not being displayed or the types are incompatible and the query fails silently.

A reliable local exercise is to build a small application that renders all three columns of a product table. Inject markers and observe which one appears. Then replace one marker with `(SELECT database())` and observe the computed value. This makes the mechanism concrete.

## Type compatibility and conversion

A text value in a numeric column may be converted or rejected. A long string may be truncated. Some databases require explicit casts. SQLMap's `--no-cast` option turns off its casting mechanism, and the hexadecimal option `--hex` can avoid encoding problems by retrieving values as hex strings.

When a value does not appear despite successful injection, type incompatibility is a likely cause rather than a failure of the injection itself. Testing with a simple numeric marker first can distinguish the two cases.

## Vulnerable and corrected code in context

```python
# VULNERABLE educational example - local lab only
cur.execute("SELECT name, price, description FROM products WHERE id = " + pid)
rows = cur.fetchall()
return render_template('products.html', rows=rows)
```

The template renders every row, so an injected row is visible.

```python
# CORRECTED version
if not pid.isdigit():
    return 'invalid', 400
cur.execute("SELECT name, price, description FROM products WHERE id = ?", (pid,))
```

The placeholder prevents the injected SELECT from becoming part of the statement. A semicolon or UNION keyword inside `pid` is just a string value in the comparison.

## When UNION is unavailable

Several conditions block UNION exploitation: the application renders only one fixed row, the result set is used internally without being displayed, the column count cannot be satisfied, the DBMS requires syntax the payload cannot provide, or the parameter context cannot be closed with a prefix and suffix. When UNION fails, error-based or blind families may still work. A lab test that tries `--technique=BEU` gives a quick comparison.

## False positives and negatives

A page that echoes all request parameters can make an injected marker appear without any database involvement. Confirm that the marker came from a subquery by using a value the request did not contain, such as the database name.

False negatives occur when the column count lies outside the tested range, when the display column is not where expected, when the original row remains first, or when types prevent display. Verbosity 3 shows the generated UNION statements, which makes diagnosis straightforward.

## Performance and data volume

UNION is the fastest family because whole values arrive in single requests. There is little to optimise beyond bounding the column range and choosing a small value to extract. For a lab exercise, retrieving the database name is sufficient; dumping a full table adds volume and redaction work without teaching more.

## Verification and remediation

Capture one successful UNION request through a proxy and confirm the response contains a database-computed value. Inspect the local source to identify the concatenation. Apply placeholders, then rerun the identical command with `--flush-session`. No UNION injection should be detected.

## Why the first row matters

Many applications render only the first row of a result set. If the original condition returns a row, the injected row is second and never displayed. A standard fix in the lab is to make the original condition false, so the injected row becomes the first and only row. This is why UNION payloads often include a contradictory clause or an ID known not to exist.

A learner who sees no marker despite successful injection should check this first. Changing the original value to a nonexistent ID and rerunning often makes the marker appear immediately.

## Reading the generated UNION statement

At verbosity 3, SQLMap shows the appended SELECT. Reconstruct the whole statement and check: does the column count match, are the types compatible, is the comment syntax correct for the DBMS, and is the original row suppressed? If any answer is wrong, the payload cannot produce a visible result even though injection may be possible by another family.

## Union-based enumeration as repeated queries

Once a working UNION is known, enumeration replaces the marker with subqueries that return metadata. Each request returns a value directly, so enumeration is fast. `--union-cols` and `--union-char` help establish the structure; after that the same shape is reused with different expressions.

## Confirmation against local data

Compare an enumerated value with the local database on the lab VM. A mismatch may indicate that the application connects to a different database than the one inspected, or that a stale session supplied an old answer. Use `--flush-session` for a clean comparison.

## Final lab checklist

Confirm the page displays query rows, determine the column count with a bounded range, identify the display column with markers, and replace a marker with a database-computed value. Replay the successful payload through a proxy and verify the value is computed rather than reflected. Inspect the local source for the concatenation. After applying a parameter placeholder, rerun with a fresh session and confirm no UNION injection is detected. Record the column count and marker positions in the lab note so the experiment can be reproduced.

## Verification mindset for SQLMap work

Every SQLMap exercise should end with a short, explicit verification record. The first element is a positive control: a deliberately vulnerable local page that must produce the expected result with the chosen settings. If the positive control fails, the configuration is broken and every other result from that run is unreliable. The second element is a negative control: a harmless page with dynamic content that should produce no finding. If it does, the comparator markers are unsuitable for the application. The third element is a manual replay of the exact payload through a proxy, confirming that the observed signal follows the logical condition and is not produced by randomness, reflection, caching, or rate limiting.

The fourth element is session hygiene. After any change to the application, rerun with a fresh session so stored answers cannot mask the new state. The fifth is an honest coverage statement naming the parameters, places, techniques, and endpoints that were actually tested, together with those that were not. A clean result supported by these five elements is meaningful; a clean result without them is only an absence of output.

This discipline applies whether the note you are reading is about a technique family, a command option, or a troubleshooting procedure. The tool automates a pipeline of inferences, and each inference can fail silently. Verification is how a tester converts the tool's output into a claim that another person can check. Record the command, the payload, the response, the manual replay, and the conclusion, and keep the evidence in a protected local directory until the lab is cleaned up.
## References

- [SQLMap Usage Wiki](https://github.com/sqlmapproject/sqlmap/wiki/Usage) â€” SQLMap developers, revised 2026. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
- [PortSwigger Web Security Academy: UNION-Based SQL Injection](https://portswigger.net/web-security/sql-injection) â€” PortSwigger, current. Accessed 2026-11-25.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
