---
title: Stacked Queries in SQL Injection
aliases:
  - Stacked Queries SQLi
  - Stacked-Queries
tags:
  - web-security
  - sql-injection
  - sqlmap
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Stacked Queries in SQL Injection

> [!info]+ Key idea
>
> Stacked-query injection terminates the original SQL statement with a semicolon and appends a second one. It is more powerful than the other families because the second statement need not fit the original query's structure, but it works only when the database driver allows multiple statements in one execution.

## What stacked queries are

Most injection techniques modify the query they are injected into: they change a predicate, add a UNION, or trigger an error. Stacked queries are different. The semicolon is a statement separator in SQL. If the application concatenates input into a query and the driver executes the whole string, an attacker can close the first statement and add an entirely new one.

For example, if the application builds `SELECT * FROM users WHERE id = <input>`, an input of `1; DROP TABLE logs` attempts to run two statements: the original SELECT and a DELETE-like operation. The second statement does not need compatible columns or a display path, which makes this family unusually flexible.

> [!warning]+ Authorized use only
>
> Stacked queries can modify or delete data. Use them only against a disposable local intentionally vulnerable application with a snapshot ready. Never run a stacked-query test against a system you do not own, and never use destructive statements even in the lab unless the exercise explicitly requires it and the VM can be restored.

## The prerequisite: multiple statement support

Many application frameworks and database drivers deliberately disable multiple statements in a single call as a defence in depth measure. MySQL connectors often require a `multipleStatements` style option; PostgreSQL and other drivers have their own controls. If the driver sends the string as a single statement, the appended text is a syntax error and the technique fails.

This is why SQLMap's stacked-query tests often fail even on applications that are clearly injectable by other techniques. The vulnerability is in the application's concatenation, but exploitability by stacked queries additionally depends on driver configuration.

## SQLMap usage

The `S` letter in `--technique` selects stacked queries:

```bash
# Stacked-query test against a disposable local lab application
python3 sqlmap.py -u 'http://127.0.0.1/items?id=1' \
  --technique=S \
  --batch
```

Related advanced options include `--os-cmd`, `--os-shell`, `--file-write`, `--file-read`, and `--udf-inject`, which rely on stacked queries and specific DBMS privileges. Do not explore these until you are working on a disposable VM you control and have confirmed the application supports multiple statements.

## Vulnerable and corrected code

A local lab example where stacked queries are possible depends on the driver setting. Conceptually:

```python
# VULNERABLE educational example - local lab only
cur.execute("SELECT name FROM items WHERE id = " + item_id)
```

If the connector allows multiple statements, appending `; SELECT ...` executes a second query.

Corrected version:

```python
# CORRECTED version
cur.execute("SELECT name FROM items WHERE id = ?", (item_id,))
```

With a parameter placeholder, the entire input is a value in the WHERE clause. The semicolon is just a character inside that value and cannot terminate the statement. Driver-level multiple-statement settings become irrelevant to this vulnerability because no attacker-controlled text ever reaches the statement grammar.

## Comparison with other techniques

| Family | Needs display path | Needs matching columns | Can modify data |
| --- | --- | --- | --- |
| UNION | Yes | Yes | No |
| Error-based | Error display | No | No |
| Boolean blind | Content difference | No | No |
| Time blind | Timing difference | No | No |
| Stacked | No | No | Yes, if permitted |

Stacked queries are the only family that can directly run a new statement with arbitrary effect. That is why they are both powerful and heavily constrained.

## Detection and failure scenarios

If stacked tests fail on a known vulnerable page, check driver configuration first. If the application reports a syntax error containing the appended text, the driver treated everything as one statement and the technique is unavailable.

If the application uses an ORM that prepares statements, concatenation may not be possible at all, and the page may not be injectable by any family.

If SQLMap reports stacked injection but a manual statement has no visible effect, remember that a stacked SELECT may execute without displaying its result. The evidence may be an error difference or timing, not visible data.

## False positives and negatives

A false positive occurs when an error difference is interpreted as stacked execution even though the second statement never ran. Confirm by choosing a second statement whose effect is observable in the lab, such as a harmless row insertion into a test table, then clean up.

A false negative occurs when multiple statements are actually allowed but SQLMap's probes are blocked by syntax constraints, when the DBMS dialect is wrong, or when the technique was excluded from `--technique`.

## Verification and remediation

Verify in the lab by replaying one payload through a proxy, confirming the statement separator is present in the request, and checking the application state for the expected effect. Inspect the local source to find the concatenation.

Remediation: parameterised queries, disabling multiple statements at the driver level, and least-privilege database accounts. The first is the actual fix; the second and third limit damage.

## Detection and defence

Logs show semicolons followed by SQL keywords in parameter values, attempts to create or drop objects, and unusual database activity. Database auditing is especially useful here because the second statement may succeed without any visible HTTP response change. Alert on privilege changes, new users, and schema changes originating from the application account.

## Summary

Stacked queries use the SQL statement separator to append a new statement. They do not need a display path or matching columns and can modify data, which makes them powerful but dependent on driver support. Use them only on disposable local lab applications, verify the effect manually, and fix the root cause with parameterised queries and least privilege.

## Why statement separation is different from expression injection

The other injection families work inside a single statement. They change a predicate, add a UNION, trigger an error, or create a delay. Stacked queries escape the statement entirely. The semicolon is a statement terminator in SQL, so text after it can be an independent statement with its own purpose.

This distinction has two consequences. First, stacked queries do not need to fit the shape of the original query: no matching column count, no compatible types, no display channel. Second, they can perform actions the original statement never contemplated, such as creating a user, writing a file, or changing a row. That is why they are both powerful and the most dangerous family to experiment with.

## The driver as an additional gate

Stacked execution requires the database driver to send multiple statements in one call. Many drivers disable this by default precisely to limit the effect of SQL injection. A MySQL connector may require an explicit option often described as multiple statements; other connectors have their own controls. A framework may prepare statements in a way that prevents concatenation entirely.

Therefore an application can be vulnerable to UNION or boolean injection but not to stacked queries. When SQLMap's S tests fail, the first hypothesis should be driver configuration, not that the application is safe.

## Safe lab experimentation

Use a disposable VM with a snapshot. Choose a harmless second statement whose effect can be observed locally, such as inserting a row into a test table with a distinctive marker. Confirm the row appears, then restore the snapshot. Never use destructive statements as a first experiment, even in the lab, because a failed cleanup leaves a broken target.

Record the exact statement in the lab notes. A finding of stacked injection should state what was demonstrated, not what might theoretically be possible.

## Vulnerable and corrected context

```python
# VULNERABLE educational example - local lab only
cur.execute("SELECT name FROM items WHERE id = " + item_id)
```

If the connector accepts multiple statements, the input can append a second one.

```python
# CORRECTED version
cur.execute("SELECT name FROM items WHERE id = ?", (item_id,))
```

The input becomes a value within the predicate. The semicolon is an ordinary character in that value and cannot terminate the statement. The driver setting becomes irrelevant to this vulnerability because the attacker never controls statement text.

## Detection signals

A successful stacked query may produce no visible change at all: the first statement returns normally and the second has no output channel. Detection therefore relies on an observable side effect or on a difference in error behaviour. Confirm by checking the local database state after the request, which is only appropriate on a lab system you own.

Logs show semicolons followed by SQL keywords inside parameter values. Database auditing can show unexpected statements from the application account, which is a stronger signal than the HTTP log.

## False positives and negatives

A false positive occurs when an error difference is interpreted as a second statement executing even though the driver rejected the whole string. Confirm with a harmless observable effect.

A false negative occurs when multiple statements are allowed but SQLMap's probe syntax does not fit the context, when the DBMS dialect is wrong, or when the technique was excluded. Verbosity 3 shows the exact payload; reconstruct the final SQL text by hand to see why it failed.

## Advanced options and their prerequisites

Options such as `--os-cmd`, `--os-shell`, `--file-read`, `--file-write`, and `--udf-inject` depend on stacked execution and on DBMS privileges or configuration. They are out of scope for an introductory lab and should only be explored on a disposable VM with a clear understanding of the prerequisites. The official usage wiki documents them; do not assume they work on every target.

## Remediation layers

Parameterisation is the fix. Disabling multiple statements in the driver is useful defence in depth. Least privilege limits what a second statement could do. Database auditing detects unexpected statements. A web application firewall may block obvious separators but is bypassable and not a fix.

## Verification

After applying the fix, replay the same payload through a proxy and confirm the application state does not change. Rerun SQLMap with `--flush-session` and the same technique letter. No stacked injection should be detected.

## Why this family is often absent in modern stacks

Many modern development frameworks use database abstractions that prepare statements and execute one statement per call. Even when the underlying database supports multiple statements, the framework may not expose a path for attacker input to become a second statement. This is good news for security and a reason not to be surprised when stacked-query tests fail.

In a lab, a deliberately vulnerable application built with raw string concatenation and a permissive driver is needed to demonstrate this family. Building such an application yourself is instructive: it makes the role of the driver visible in a way that reading documentation does not.

## Safe experiment design

Choose a harmless second statement, such as an INSERT into a dedicated test table with a fixed marker value. Before running SQLMap, confirm the table exists in the local database and is empty. After the run, query the table locally to see whether the row appeared. Then restore the snapshot. This gives an unambiguous observable effect without risking the rest of the lab application.

Never begin with statements that remove data or change privileges, even on a disposable VM. The purpose of the exercise is to understand statement separation, not to practise destructive commands.

## Detection without visible output

A stacked SELECT may execute without displaying its result. If the payload's second statement has no output channel, detection must rely on an error difference, a timing effect, or a state change. This is why SQLMap's stacked tests may produce weaker evidence than UNION tests on the same application. A lab report should describe exactly what was observed rather than assuming the second statement's result was displayed.

## Comparison with UNION in the same lab

Run a UNION test and a stacked test against the same deliberately vulnerable page. The UNION test should show data in the response; the stacked test may show nothing visible. This contrast teaches that the two families solve different problems: UNION needs an output channel, while stacked needs statement execution.

## Remediation confirmation

After applying a parameter placeholder, replay the stacked payload and check the local test table. It should remain empty. Rerun SQLMap with the S technique and a fresh session. No stacked injection should be detected. Also disable multiple statements in the driver as defence in depth and record that change.

## Final lab checklist

Confirm the local database supports multiple statements in the driver configuration before attempting a stacked test. Use a disposable VM and a harmless second statement with an observable local effect. Take a snapshot first. After the run, check the local table for the expected row, restore the snapshot, and record what was demonstrated. After remediation, replay the payload and confirm the table remains empty. This disciplined approach keeps a powerful technique inside a safe and educational boundary.

## Verification mindset for SQLMap work

Every SQLMap exercise should end with a short, explicit verification record. The first element is a positive control: a deliberately vulnerable local page that must produce the expected result with the chosen settings. If the positive control fails, the configuration is broken and every other result from that run is unreliable. The second element is a negative control: a harmless page with dynamic content that should produce no finding. If it does, the comparator markers are unsuitable for the application. The third element is a manual replay of the exact payload through a proxy, confirming that the observed signal follows the logical condition and is not produced by randomness, reflection, caching, or rate limiting.

The fourth element is session hygiene. After any change to the application, rerun with a fresh session so stored answers cannot mask the new state. The fifth is an honest coverage statement naming the parameters, places, techniques, and endpoints that were actually tested, together with those that were not. A clean result supported by these five elements is meaningful; a clean result without them is only an absence of output.

This discipline applies whether the note you are reading is about a technique family, a command option, or a troubleshooting procedure. The tool automates a pipeline of inferences, and each inference can fail silently. Verification is how a tester converts the tool's output into a claim that another person can check. Record the command, the payload, the response, the manual replay, and the conclusion, and keep the evidence in a protected local directory until the lab is cleaned up.
## References

- [SQLMap Usage Wiki](https://github.com/sqlmapproject/sqlmap/wiki/Usage) â€” SQLMap developers, revised 2026. Accessed 2026-11-25.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
- [CWE-89](https://cwe.mitre.org/data/definitions/89.html) â€” MITRE, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
