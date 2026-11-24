---
title: SQL Injection Fundamentals
aliases:
  - SQL Injection Fundamentals
  - SQLi Fundamentals
tags:
  - web-security
  - sql-injection
  - fundamentals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SQL Injection Fundamentals

> [!info]+ Key idea
>
> SQL injection happens when untrusted input is concatenated into a SQL statement so that the input changes the statement's structure. The fix is not to filter special characters but to separate code from data with parameterised queries, which make the input a value that can never become SQL syntax.

## What SQL injection is

A web application frequently builds SQL queries using values supplied by a user: a product ID from a URL, a search term from a form, a username from a login. If the application pastes that value directly into the query text, the database cannot tell which parts of the final string were written by the programmer and which parts came from the user. A carefully chosen input can therefore add clauses, change conditions, or append additional statements.

The result is a confusion between code and data. The programmer intended the input to be a value; the database received it as part of the program. This is the root cause, and every technique in this note is a consequence of it.

> [!warning]+ Authorized use only
>
> All examples here use intentionally vulnerable local applications such as DVWA or a purpose-built lab app on `127.0.0.1` or `192.168.56.0/24`. Never test SQL injection on public systems or any application you do not own or have written permission to test. Use dummy data only.

## A technical and mathematical description

Let a query template be a string with a hole: `T = "SELECT * FROM users WHERE id = " + p`, where `p` is user input. The application intends the parsed query to have a fixed structure: a projection, a table, and a predicate comparing a column to a value. Call this intended parse tree `A`.

The actual query sent is `Q = T1 ⊕ p ⊕ T2`, where `⊕` is string concatenation. The database parser computes a parse tree `parse(Q)`. The vulnerability exists when the attacker can choose `p` such that `parse(Q) ≠ A` in a security-relevant way. In other words, the attacker controls syntax, not just a value.

For a numeric parameter, the intended predicate is `id = 1`. If the attacker supplies `1 OR 1=1`, the predicate becomes `id = 1 OR 1 = 1`. The second clause is a tautology: it evaluates to true for every row. The set of returned rows changes from `{rows where id = 1}` to `{all rows}`. Formally the attacker has changed the predicate from `P(id)` to `P(id) ∨ True`, and since `P ∨ True ≡ True`, the result set is the whole table.

For a string parameter, the attacker must first close the quoted literal. Supplying `' OR '1'='1` into `WHERE name = '<input>'` produces `WHERE name = '' OR '1'='1'`, again a tautology. The quote is not "special" in a moral sense; it is simply a token that terminates a literal in the SQL grammar. Any input that is interpreted as a grammar token rather than as literal content can change the tree.

This framing explains why blacklisting characters is unreliable. The set of grammar tokens that can change `parse(Q)` is large and depends on the DBMS, its version, encoding, and configuration. Trying to remove a finite subset of dangerous characters leaves infinitely many alternative encodings and constructs. The robust solution changes the representation so that `p` is never concatenated into the grammar at all.

## Parameterised queries: the correct model

With a parameterised query, the application sends two things to the database: a statement with placeholders and a separate value. The database parses the statement first, producing a fixed parse tree with a hole for a value, then binds the value into that hole. The value is never parsed as SQL.

Formally, the statement `S = "SELECT * FROM users WHERE id = ?"` is parsed once into `A`. The value `v` is then bound to the placeholder: `execute(A, v)`. For every possible `v`, including strings containing quotes and keywords, `parse(S)` remains `A`. The attacker can only change the value of a comparison, never the structure of the query. This is the property that makes parameterisation a complete fix rather than a partial one.

```mermaid
flowchart TD
    INPUT["Untrusted input"]
    VULN["String concatenation into SQL text"]
    PARSE1["Database parses combined string"]
    TREE1["Attacker changes parse tree"]
    SAFE["Parameter placeholder and bound value"]
    PARSE2["Database parses statement once"]
    TREE2["Fixed parse tree value cannot become syntax"]

    INPUT --> VULN
    VULN --> PARSE1
    PARSE1 --> TREE1
    INPUT --> SAFE
    SAFE --> PARSE2
    PARSE2 --> TREE2
```

The two branches are the whole story. The top branch is vulnerable because parsing happens after the input is mixed in. The bottom branch is safe because parsing happens before the value is bound.

## Vulnerable and corrected application code

The following Flask example uses SQLite and shows both forms. It is deliberately local and uses only lab data.

Vulnerable version:

```python
# VULNERABLE educational example - local lab only
from flask import Flask, request
import sqlite3

app = Flask(__name__)

@app.route('/user')
def user():
    uid = request.args.get('id', '1')
    db = sqlite3.connect('lab.db')
    cur = db.cursor()
    query = "SELECT name, email FROM users WHERE id = " + uid
    cur.execute(query)
    row = cur.fetchone()
    return str(row)
```

Why it is vulnerable: `uid` is concatenated directly into `query`. A value such as `1 OR 1=1` changes the predicate. The database receives one string and has no way to know which part came from the programmer.

Corrected version:

```python
# CORRECTED version using a parameter placeholder
from flask import Flask, request
import sqlite3

app = Flask(__name__)

@app.route('/user')
def user():
    uid = request.args.get('id', '1')
    if not uid.isdigit():
        return 'invalid id', 400
    db = sqlite3.connect('lab.db')
    cur = db.cursor()
    query = "SELECT name, email FROM users WHERE id = ?"
    cur.execute(query, (uid,))
    row = cur.fetchone()
    return str(row)
```

What changed: the value is passed separately in a tuple, so SQLite binds it to the placeholder. The type check is an additional validation layer, but it is not the fix; the parameter placeholder is. Even if the check were removed, the query structure would remain fixed.

A second example with a string parameter shows the quoted case.

Vulnerable version:

```python
# VULNERABLE educational example - local lab only
query = "SELECT * FROM users WHERE name = '" + name + "'"
cur.execute(query)
```

Corrected version:

```python
# CORRECTED version
query = "SELECT * FROM users WHERE name = ?"
cur.execute(query, (name,))
```

The corrected form works for any input, including a name containing a quote, without special handling.

## The main injection techniques

Injection techniques are ways of extracting information when the application does not display query results directly.

Boolean-based blind: the attacker appends a condition whose truth changes something observable, such as whether a row is returned. By asking many true or false questions, one bit at a time, data can be reconstructed. If the character set has `k` possible values, binary search needs approximately `log2(k)` requests per character; for a 95-character printable set that is about seven requests per character. This is why blind extraction is slow but reliable. See [[Boolean-Based-Blind]].

Time-based blind: the condition is encoded as a delay, for example `AND IF(condition, SLEEP(5), 0)`. The attacker measures response time and infers the condition. The signal must be distinguished from network jitter, so repeated measurements and statistical comparison are needed. See [[Time-Based-Blind]].

Error-based: the payload causes the database to include a computed value in an error message that the application displays. This can extract data in one request per value when the application leaks errors. See [[Error-Based-SQLi]].

UNION-based: the attacker appends a second `SELECT` whose column count and types match the original, so its rows appear in the result. Determining the column count is typically done with `ORDER BY n` until an error occurs. See [[UNION-Based-SQLi]].

Stacked queries: a semicolon terminates the first statement and a second follows. Support depends on the driver and configuration; many applications disable multiple statements. See [[Stacked-Queries]].

Out-of-band: the database is made to perform an external request, such as a DNS lookup containing the data. This requires network egress from the database host and a domain the tester controls; in a lab it can be simulated locally.

## Where injection can appear

Any input that reaches a query is a candidate: URL parameters, POST bodies, cookies, headers such as `User-Agent` and `Referer`, path segments, JSON fields, and XML content. A common mistake is testing only visible form fields. See [[Injection-Points]] and [[Cookies-and-Headers]] for how broader coverage is achieved.

Second-order injection occurs when input is stored safely and later retrieved and used unsafely in a different query. The initial request looks harmless, which makes this class hard to detect automatically.

## Impact

Depending on the database user's privileges and the application design, SQL injection can lead to unauthorised data reading, authentication bypass, data modification, disclosure of password hashes, reading or writing files on the database host, and in some configurations operating system command execution. The impact is bounded by privileges and by what the application exposes, so a finding should be assessed rather than assumed to be total compromise.

## Detection and prevention

Detection in logs includes repeated requests containing SQL keywords, quotes, comment markers, and delay functions; unusual error messages; and long delays on specific parameters. Web application firewalls can flag these patterns but are bypassable and should not be the primary control.

Prevention is parameterised queries everywhere, plus least privilege for the database account, no verbose database errors in production, input validation as defence in depth, and code review that looks for string concatenation into SQL. Stored procedures are safe only if they also avoid concatenation. Object-relational mappers reduce risk when used as intended but can still be misused with raw SQL fragments.

## Relationship to SQLMap

SQLMap automates the detection and exploitation techniques described above. It does not make the underlying concept optional: understanding the parse-tree distinction and the cost of blind extraction is what lets you interpret SQLMap's output and recognise false results. See [[SQLMap-Overview]] and [[Detection-Limitations]].

## Summary

SQL injection is a code-data confusion: concatenated input changes the parse tree of a query. The mathematical view is that the attacker transforms a predicate `P` into a different predicate such as `P ∨ True`, while parameterisation fixes the tree and binds the input as a value. Learn the technique families and their costs, then use SQLMap as an automation layer over that understanding.

## A deeper look at the parse-tree model

To make the code-data distinction precise, it helps to think about what the database does with a statement. The client sends a string. The database lexes that string into tokens, parses the tokens into a tree, resolves names, plans execution, and then runs the plan with whatever values are present. Parameterisation splits this process: the statement is parsed and planned with placeholders, and values are supplied when the plan runs.

Under concatenation, the attacker's text participates in lexing and parsing. Under binding, it participates only in execution. This is why a parameter value such as `1 OR 1=1` behaves differently in the two models. In the concatenated model the lexer sees the tokens `1`, `OR`, `1`, `=`, `1`, and the parser builds a predicate with a disjunction. In the bound model the entire string is a single value token; if the column is numeric the database tries to convert it and fails, and if the column is text the database compares literally to the string. In neither case does a new predicate appear.

The asymmetry can be stated as a property: for a parameterised statement S and any values v1 and v2, the parse tree of S is identical. The only thing that changes is the binding. For a concatenated statement, the parse tree is a function of the input, so the attacker chooses among a space of possible trees. Security requires that the attacker's choice set contain only trees the programmer intended. Concatenation makes that guarantee impossible.

This also explains why stored procedures are not automatically safe. A stored procedure that internally concatenates a parameter into dynamic SQL has the same flaw, just moved into the database. Safety depends on whether placeholders are used at the point where the query text is assembled, not on where the assembly happens.

## A second vulnerable example with a string literal

Consider a login query built with a string literal:

```text
SELECT id FROM users WHERE username = '<input>' AND password = '<input2>'
```

If the first input is `admin' --`, the resulting text becomes:

```text
SELECT id FROM users WHERE username = 'admin' --' AND password = 'anything'
```

The comment marker removes the password condition from the parsed statement. The query now returns the row for `admin` without checking a password. This is an authentication bypass, and it is a direct consequence of the attacker closing a literal and commenting out the rest of the grammar.

The corrected form uses two placeholders and passes both values separately:

```python
cur.execute(
    "SELECT id FROM users WHERE username = ? AND password = ?",
    (username, password),
)
```

Now the single quote and comment marker are characters inside a value. They cannot terminate the literal because the literal boundary was fixed when the statement was parsed.

## What the database account can and cannot do

Impact depends heavily on the privileges of the account the application uses. A read-only account on a single schema limits extraction to that schema. An account with DDL rights can create and drop objects. An account with file privileges on some systems can read files from the database host. An account that runs as an operating system administrator can, in some configurations, lead to command execution.

This is why least privilege is a meaningful layer even though it is not the fix. In the lab, create a dedicated database user for the application with only the rights it needs, and observe how the same injection technique yields less. The vulnerability remains, but the blast radius shrinks. A report should describe both the vulnerability and the privilege context, because the latter determines impact.

## Error visibility as a separate weakness

The vulnerable examples above combine two mistakes: concatenation and error disclosure. They are independent. An application can be injectable but silent, which forces blind techniques. It can also display errors while using parameterised queries, which leaks information about the database without allowing structural injection.

Error disclosure is still a problem: it reveals table names, versions, and internal paths that help an attacker plan. The corrected handler writes details to a protected log and returns a generic message. The combination of parameterisation and generic errors removes both the structural attack and the information leak.

## Organisation of techniques by what the attacker observes

The technique families can be classified by the output channel they need:

Rendered rows produce UNION exploitation, which is fastest.

Error text produces error-based exploitation, also fast but dependent on disclosure.

Presence or absence of content produces boolean-based blind exploitation, which is reliable but slow.

Response time produces time-based blind exploitation, which works when content is constant but is noisy.

External requests produce out-of-band exploitation, which needs network egress and a receiver the tester controls.

A real application may support several channels at once. SQLMap tries them in an order that favours fast, high-confidence evidence, which is why UNION and error-based results often appear before blind ones in a lab run.

## Common misconceptions worth correcting

Escaping is not the same as parameterisation. Escaping transforms special characters in a value; parameterisation prevents values from entering the grammar at all.

A web application firewall is not a fix. It can block known payloads, but the tamper-script concept shows that equivalent payloads exist.

A numeric parameter is not safe. Numbers can be concatenated just as strings can, and logical operators need no quotes.

An HTTPS connection does not protect against injection. Transport encryption protects the path, not the query construction.

A stored procedure is not automatically safe. It is safe only if it uses placeholders internally.

An ORM does not guarantee safety. Raw SQL fragments and dynamically constructed order-by clauses can reintroduce concatenation.

Testing only visible form fields is incomplete. Headers, cookies, and path segments can all reach queries.

A clean automated scan is not proof of safety. Coverage is always bounded by what was tested.

## How to recognise injection in application code during review

A code reviewer should search for string concatenation or interpolation near database calls. Patterns include the plus operator with a SQL string, f-strings containing SQL, format calls building SQL, and query fragments assembled from request data. The absence of these patterns near the database call is a positive signal, but the reviewer should also check helper functions and stored procedures, because assembly may happen elsewhere.

A useful review rule is: every value that originates from a request must reach the database through a binding mechanism. If it passes through concatenation first, the rule is violated regardless of validation applied along the way.

## Lab practice suggestions

Use a local deliberately vulnerable application with several injection examples of different types: a numeric GET parameter, a POST form, a cookie-based value, and a page that hides all output. For each, write down the intended query, mark which part is attacker-controlled, and predict which technique family will work. Then run SQLMap and compare the prediction with the result. When they differ, work out why. This exercise turns abstract concepts into reliable intuition.

After each exercise, edit the local application to use placeholders and rerun the same test. The change in behaviour is immediate and memorable.

## References

- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [OWASP SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection) — OWASP, current. Accessed 2026-11-25.
- [SQLite Parameter Binding Documentation](https://www.sqlite.org/c3ref/bind_blob.html) — SQLite, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [CWE-89: Improper Neutralization of Special Elements used in an SQL Command](https://cwe.mitre.org/data/definitions/89.html) — MITRE, current. Accessed 2026-11-25.
