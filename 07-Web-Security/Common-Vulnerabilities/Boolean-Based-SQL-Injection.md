---
title: Boolean-Based SQL Injection
aliases:
  - Boolean SQLi
  - Conditional SQL Injection
tags:
  - web-security
  - injection
  - sqli
  - blind
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Boolean-Based SQL Injection

> [!info]+ Key idea
>
> Boolean-based SQL injection makes the application answer a true or false question through a visible difference in its response. An attacker reads data one bit at a time. The fix is a parameterized query that prevents the question from being injected at all.

## 1. Fundamentals

Boolean-based SQL injection is a form of [[Blind-SQL-Injection]]. The attacker places a condition inside a query. The database evaluates the condition as true or false. The application then behaves slightly differently depending on the result. That difference is the answer to the question.

The technique is called boolean because the condition has only two outcomes. It is called inferential because the attacker infers the answer from behaviour rather than reading it directly. A single request reveals one bit. A chain of requests reveals a full value.

### 1.3 A worked mental example

Imagine a page that greets a user by name. The query looks up the name in a table. When a row is found, the page says "Hello, name". When no row is found, the page says "User not found". Those two strings are the two states of the channel.

Now imagine the attacker asks the database a question that is true. The query still returns a row, so the greeting appears. Then the attacker asks a question that is false. No row is returned, so the failure message appears. By choosing the question, the attacker controls which state appears. The state carries the answer.

This example shows why the technique is slow. Each request answers exactly one question. To learn a single character, the attacker may need several requests. To learn a long value, the attacker needs thousands. Only automation makes this practical.

### 1.4 Common misconceptions

One misconception is that boolean injection requires an error message. It does not. It requires only a difference. Another misconception is that a site with no visible database output is safe. It is not. The response still changes when a row appears or disappears. A third misconception is that the attack needs privileged database access. It does not. A low-privilege account can still answer true or false questions about data it can read.

### 1.1 The core idea

Suppose a web page shows a product when a product number is found. If the number exists, the page shows the product name. If it does not, the page shows a short message. An attacker can change the product number parameter so that the query asks a question. For example, the attacker can ask whether the first character of an administrator's stored secret is the letter a. If the answer is true, the page shows the product. If false, it shows the short message. The attacker has learned one fact.

Repeating this for every letter and every position reconstructs the secret. The process is slow by human standards. It is fast for a script.

### 1.2 Where it fits in the injection family

The injection family has several branches. [[Union-Based-SQL-Injection]] adds extra rows to the result. [[Error-Based-SQL-Injection]] makes the database print useful text in an error. [[Time-Based-SQL-Injection]] encodes the answer as a delay. Boolean-based injection encodes the answer as a difference in content or structure. All four share the same root cause. They differ only in how the answer is carried back to the attacker.

> [!warning]+ Lab scope only
>
> Every example in this note uses a localhost service with dummy data. Do not apply these methods to any system you do not own or have written permission to test.

## 2. Technical internals

### 2.1 The boolean condition

A boolean condition is an expression that evaluates to true or false. In SQL, comparisons such as `1 = 1` and `a = b` are boolean expressions. Logical operators such as `AND` and `OR` combine them. An attacker injects such an expression into a parameter that will be concatenated into a query.

The application's response depends on whether the query returns a row. A true condition keeps the row in the result. A false condition removes it. The application then takes one of two paths. It may render a full page or an empty page. It may return status 200 or status 500. It may include a specific word. Any stable difference works.

The condition is usually added with an `AND` or `OR` operator. With `AND`, the attacker narrows an existing result. With `OR`, the attacker broadens it. The choice depends on how the original query is shaped. The attacker must also close any open string literal, often with a quote, and comment out the remaining original text. These small syntax details are why the technique needs careful study. The underlying idea stays simple: make the query ask a question whose answer the attacker can see.

Different databases offer different ways to express a condition. Most support comparison operators and `CASE` expressions. A `CASE` expression returns one value when a condition is true and another when it is false. This lets an attacker encode the answer directly in a returned column. The feedback channel then becomes the column value rather than the presence of a row.

### 2.2 Bit extraction with binary search

A naive attacker asks one question per character. A smarter attacker uses binary search. Binary search asks whether a value is greater than a midpoint. Each answer halves the remaining range. For a character set of 64 values, binary search needs about six questions instead of 64. For a 32-character secret, that is roughly 192 requests. Automation makes this trivial.

The principle matters for defenders. A control that slows one request per minute still leaves an attacker able to extract data in hours. Only removing the injection removes the risk.

### 2.3 Request and response flow

The boolean loop has five steps. The attacker builds a condition. The request carries it to the application. The application concatenates it into a query. The database evaluates it. The response reveals the answer. Then the loop repeats with a refined condition.

```mermaid
flowchart TD
    A["Attacker builds a condition"] --> B["Condition sent in request parameter"]
    B --> C["Application concatenates into query"]
    C --> D["Database evaluates true or false"]
    D --> E{"Result"}
    E -- "True" --> F["Row present, full page"]
    E -- "False" --> G["No row, short page"]
    F --> H["Attacker learns one bit"]
    G --> H
    H --> A
```

The diagram shows a closed loop. The attacker controls the input at the start. The application controls the query construction in the middle. The database controls the evaluation. The only place to break the loop is the query construction step. That is where a bound parameter belongs.

### 2.4 Vulnerable and secure code

The Flask example below shows the same handler in two forms. The vulnerable form joins the parameter into the query. The secure form binds it.

```python
# Label: deliberately vulnerable Flask handler, lab use only.
from flask import Flask, request
import sqlite3

app = Flask(__name__)

@app.route("/product-vulnerable")
def product_vulnerable():
    pid = request.args.get("id", "")
    con = sqlite3.connect("lab.db")
    cur = con.cursor()
    sql = "SELECT name FROM products WHERE id = " + pid
    row = cur.execute(sql).fetchone()
    con.close()
    if row:
        return "Product: " + row[0]
    return "No product"

# Label: secure Flask handler using a bound parameter.
@app.route("/product-safe")
def product_safe():
    pid = request.args.get("id", "")
    con = sqlite3.connect("lab.db")
    cur = con.cursor()
    row = cur.execute("SELECT name FROM products WHERE id = ?", (pid,)).fetchone()
    con.close()
    if row:
        return "Product: " + row[0]
    return "No product"
```

In the vulnerable handler, `pid` is joined after `id =`. Anything the user types becomes part of the expression. In the secure handler, `?` is a placeholder. The driver sends the value separately. Even if the value contains a comparison, it stays a string and cannot change the query structure.

The two handlers return the same text for normal input. This is why boolean injection is easy to miss in casual testing. You must test with values that contain SQL syntax.

### 2.5 Django and Express comparisons

The Django example below contrasts a raw query with the ORM.

```python
# Label: deliberately vulnerable Django raw query, lab use only.
from django.db import connection

def vulnerable_product(request):
    pid = request.GET.get("id", "")
    with connection.cursor() as cur:
        cur.execute("SELECT name FROM products WHERE id = " + pid)
        row = cur.fetchone()
    return row

# Label: secure Django ORM query.
from shop.models import Product

def safe_product(request):
    pid = request.GET.get("id", "")
    return Product.objects.filter(id=pid).first()
```

The Express example below uses PostgreSQL placeholders.

```javascript
// Label: deliberately vulnerable Express handler, lab use only.
app.get("/product-vulnerable", async (req, res) => {
  const sql = "SELECT name FROM products WHERE id = " + req.query.id;
  const result = await client.query(sql);
  res.send(result.rowCount ? "Product: " + result.rows[0].name : "No product");
});

// Label: secure Express handler with a bound parameter.
app.get("/product-safe", async (req, res) => {
  const sql = "SELECT name FROM products WHERE id = $1";
  const result = await client.query(sql, [req.query.id]);
  res.send(result.rowCount ? "Product: " + result.rows[0].name : "No product");
});
```

Both frameworks offer a safe path. The developer must choose it.

## 3. Security analysis

### 3.1 Root cause

The root cause is string concatenation near a query. The developer builds the statement text from a value the user controls. The database parser cannot tell where the developer's code ends and the attacker's data begins. A bound parameter creates that boundary.

### 3.2 Affected component

Any endpoint that builds a query from a request parameter can be affected. Common examples include product lookups, search pages, report filters, and identifier-based routes. APIs are especially exposed because they often return small, uniform responses that still differ by one bit.

### 3.3 Prerequisites

The attacker needs three conditions. The parameter must reach a query. The value must be attacker-controlled. The response must have a stable true or false difference. Without the third condition, the attacker moves to a time-based channel described in [[Time-Based-SQL-Injection]].

### 3.4 Impact

Boolean-based injection can read any data the application account can read. That includes other users' records, configuration tables, and credential material. It can also be used to confirm the presence of tables or columns before a deeper attack. The slow speed does not reduce the final impact. It only changes the time to completion.

A second impact is detection evasion. Many simple scanners look for error text or dumped rows. A boolean flaw shows neither. It may survive a scan that claims the application is clean.

### 3.5 Detection

Static analysis finds concatenation near query calls. Code review is reliable. Dynamic testing needs to send conditions and look for response differences. Defensive monitoring looks for repeated requests from one source with small changes in a parameter. Such patterns indicate automated probing.

> [!note]+ Distinguishing a real difference from noise
>
> A page may change for reasons unrelated to the query. Time-based content, rotating tokens, or advertisements can confuse a boolean channel. Confirm that the difference tracks the injected condition and not some other variable.

## 4. Prevention and mitigation

### 4.1 Primary control

Use parameterized queries everywhere. They fix the flaw at its source. In Python with the DB-API, pass values as a tuple. In PostgreSQL with `pg`, use `$1`, `$2`, and so on. With an ORM, use the query builder.

### 4.2 Secondary controls

- Validate numeric identifiers so they contain only digits. This is useful but not sufficient.
- Return uniform error pages to remove one feedback channel.
- Apply rate limits to slow automated extraction.
- Give the database account only the privileges the application needs.
- Log and alert on repeated query failures or repeated similar requests.

### 4.3 Common mistakes

A frequent mistake is to escape quotes instead of using parameters. Escaping depends on the database and the encoding in use. It fails when a second layer decodes the value. Another mistake is to trust a web application firewall as the only control. Signatures can be evaded. Neither approach replaces a bound parameter.

## 5. Practical implementation in the lab

### 5.1 Environment

Run a Flask service on `127.0.0.1` with a SQLite database. Create a `products` table with three dummy rows. Create a `lab_users` table with two dummy rows that hold a fake secret. Do not use real data.

```sql
-- Label: dummy schema for the local lab.
CREATE TABLE products (id INTEGER PRIMARY KEY, name TEXT);
INSERT INTO products (id, name) VALUES (1, 'alpha-notebook');
INSERT INTO products (id, name) VALUES (2, 'beta-mug');
CREATE TABLE lab_users (id INTEGER PRIMARY KEY, secret TEXT);
INSERT INTO lab_users (id, secret) VALUES (1, 'dummy-secret-one');
```

This SQL builds two small tables. The first holds product names. The second holds a fake secret. Run it only in the local lab database.

### 5.2 establishing the two response states

Before any test, record the two normal states. Request an existing product and a missing product. Note the response body and length. These are your true and false reference points.

```bash
curl -s "http://127.0.0.1:5000/product-vulnerable?id=1"
curl -s "http://127.0.0.1:5000/product-vulnerable?id=999"
```

The first request asks for a dummy product that exists. The second asks for one that does not. Illustrative output is shown below. It was not captured from a live service.

```text
Product: alpha-notebook
No product
```

### 5.3 Testing the true and false channel

In your own lab, you can test whether a condition changes the response. Build a request value that ends the current expression and adds a comparison you know is true, then one you know is false. Compare which reference state appears. This confirms the channel without extracting any real secret.

Keep the test focused on dummy data. The purpose is to learn the mechanism, not to harvest information. Record both requests and both responses in your lab notes.

### 5.4 Testing the secure route

Send the identical values to `/product-safe`. The response should not change with the condition. A missing value should behave like any other missing identifier. If a condition changes the response on the secure route, the binding is not working. Check the code.

### 5.5 Troubleshooting the lab

- If both requests return the same body, confirm that the product identifier is numeric in the schema. A text column may need different handling.
- If the service returns a 500 error for every request, check the database connection string and that the table names match.
- If the secure route also changes with a condition, the placeholder is not being used. Inspect the query string in the code.
- If response sizes vary for unrelated reasons, remove dynamic content such as timestamps from the page.

### 5.6 Verification checklist

1. Confirm the vulnerable route has two distinct response states.
2. Confirm a true condition selects the full-page state.
3. Confirm a false condition selects the short-page state.
4. Confirm the secure route ignores the condition entirely.
5. Confirm no SQL error text appears in any response.
6. Confirm the source has no concatenation near a query call.

## 6. Advanced topics

### 6.1 Why uniform responses still leak bits

Developers often make both error pages look identical. This helps, but it does not close the channel. If one path returns a row and the other does not, some downstream code usually differs. The difference might be a header, a cookie, a redirect, or a timing variation. A determined attacker measures all of them. The only way to guarantee no difference is to prevent the condition from entering the query.

### 6.2 Relationship to time-based injection

When content is truly uniform, attackers use time. [[Time-Based-SQL-Injection]] explains how a delay carries the same bit. The two techniques are interchangeable. Anything you can express as a boolean condition you can express as a conditional delay.

### 6.3 Detection engineering

A security operations team can build a rule for repeated requests to one endpoint where a parameter changes by small amounts. The rule should look for volume and regularity, not payload strings. Payload strings change often. Volume and regularity are more stable signals. Tune the rule against normal traffic to avoid false positives.

### 6.4 Impact on incident response

When a boolean flaw is exploited, the log volume is unusual. Thousands of requests hit one endpoint in a short window. Each request is nearly identical. This pattern is a useful detection signal. Keep logs long enough to see the whole sequence. Short retention hides the attack. Alert on request rate and parameter variability, not on a single payload string.

### 6.5 Secure review checklist for code

During review, search query construction sites. Ask these questions.

- Is the value bound as a parameter?
- Is any part of the query text derived from a request?
- Are column names or table names taken from user input?
- Does an ORM raw method accept a value without binding?
- Are tests present that pass hostile-looking values and assert no change in behaviour?

This checklist turns the theory into a repeatable habit.

## 7. Summary

Boolean-based injection turns a query condition into a visible true or false signal. The attacker reads data one bit at a time. A stable response difference is the feedback channel. Uniform error pages and rate limits raise the cost but do not fix the bug. A parameterized query removes the condition from the code path. Test only in a local lab with dummy data.

> [!important]+ Key takeaway
>
> If a request value can change a query condition, the flaw is injection. Bind the value as a parameter. Do not rely on hiding the difference.

## References

- [OWASP Blind SQL Injection](https://owasp.org/www-community/attacks/Blind_SQL_Injection) — OWASP. Version: current. Accessed 2026-11-26.
- [PortSwigger SQL injection: blind](https://portswigger.net/web-security/sql-injection/blind) — PortSwigger. Version: current. Accessed 2026-11-26.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [Django security: SQL injection protection](https://docs.djangoproject.com/en/5.1/topics/security/#sql-injection-protection) — Django Software Foundation. Version: 5.1. Accessed 2026-11-26.
- [node-postgres: Parameterized queries](https://node-postgres.com/features/queries) — node-postgres project. Version: current. Accessed 2026-11-26.
- [OWASP A05:2025 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) — OWASP. Version: 2025. Accessed 2026-11-26.
