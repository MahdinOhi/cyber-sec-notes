---
title: Injection Testing Lab
aliases:
  - A05 2025 Injection Testing Laboratory
  - SQL and Command Injection Test Lab
tags:
  - web-security
  - owasp
  - injection
  - lab
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Injection Testing Lab

> [!info]+ Key idea
>
> Injection happens when untrusted input becomes part of a command or query. A single quote in a search field can change a Structured Query Language (SQL) statement. In this lab you test a local application with dummy records, observe how input changes behaviour, then switch to parameterized queries that keep data and code separate.

Injection is A05 in the OWASP Top 10 2025. The category includes SQL injection, NoSQL injection, operating system command injection, and other cases where input is interpreted as instructions. Read [[A05-2025-Injection]], [[SQL-Injection]], and [[Parameterized-Queries]] before starting.

## Title

Injection Testing Lab: detecting SQL and command injection on a local application and verifying the fixes.

## Objective

You will send carefully chosen test strings to a local search route and a local lookup route. You will classify the response as normal, error-based, or behaviour-based evidence. You will then switch to safe implementations and re-run the same strings.

## Difficulty

Intermediate. You need basic SQL knowledge and familiarity with HTTP query parameters. Each test string is explained before use.

## Learning Outcomes

After this lab you can:

1. Explain the root cause of injection in one sentence.
2. Describe how a string-concatenated query differs from a parameterized query.
3. Use error-based observation on a local target.
4. Use boolean-based observation when errors are hidden.
5. Explain why time-based tests are slow and noisy.
6. Describe NoSQL and command injection at a high level.
7. Map injection to A05:2025.
8. Verify that a fix removes the behaviour, not just the error message.

## Prerequisites

- Python 3.11+ with FastAPI, uvicorn, and `httpx`.
- Basic SQL `SELECT` and `WHERE` syntax.
- Reading of [[Blind-SQL-Injection]] and [[NoSQL-Injection]] is helpful.
- A local machine with port 9600 free.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Runs the local application and its SQLite database |
| FastAPI | Defines the vulnerable and secure routes |
| sqlite3 | Stores dummy records |
| `curl` | Sends test strings |
| `httpx` | Runs a repeatable test set |

SQLite is a small file-based database bundled with Python. A parameterized query uses a placeholder such as `?` so the driver sends data separately from the query text.

## Software Versions

- Python 3.11.8 or newer.
- FastAPI 0.110 or newer.
- uvicorn 0.27 or newer.
- SQLite 3.40 or newer.
- httpx 0.27 or newer.

## Lab Architecture

The local application has a search route and a lookup route. In vulnerable mode the search route builds SQL by concatenation and the lookup route passes input to a shell command. In secure mode the search route uses parameters and the lookup route avoids the shell entirely.

```mermaid
flowchart LR
  A["Test string in query parameter"] --> B{"Vulnerable handler"}
  B --> C["String becomes part of command"]
  C --> D["Response differs from normal"]
  A --> E{"Secure handler"}
  E --> F["Input stays as data"]
  F --> G["Response stays within expected shape"]
```

The diagram captures the idea of a differential test. You compare what happens with ordinary input and with unusual input. A meaningful difference is evidence that input is being interpreted.

## Environment Setup

Activate the virtual environment.

```bash
cd ~/websec-lab/rest-api
source .venv/bin/activate
pip install "fastapi>=0.110" "uvicorn>=0.27" "httpx>=0.27"
```

Seed the dummy database.

```python
# seed_injection.py - creates a local database with dummy records
import sqlite3

conn = sqlite3.connect("injection.db")
conn.execute("DROP TABLE IF EXISTS products")
conn.execute("CREATE TABLE products (id INTEGER PRIMARY KEY, name TEXT, price INTEGER)")
conn.executemany(
    "INSERT INTO products VALUES (?, ?, ?)",
    [(1, "dummy widget", 10), (2, "dummy gadget", 20), (3, "secret dummy record", 99)],
)
conn.commit()
conn.close()
print("Seeded injection.db")
```

Run `python3 seed_injection.py`. It prints the seed message.

Create the application.

```python
# injection_target.py - local injection test application
from fastapi import FastAPI
import sqlite3, subprocess

app = FastAPI()
MODE = "vulnerable"  # change to "secure"

@app.get("/search")
def search(q: str = ""):
    conn = sqlite3.connect("injection.db")
    if MODE == "vulnerable":
        # FLAW: input is concatenated into the query text
        sql = "SELECT name, price FROM products WHERE name LIKE '%" + q + "%'"
        rows = conn.execute(sql).fetchall()
    else:
        # FIX: a placeholder keeps input as data
        rows = conn.execute(
            "SELECT name, price FROM products WHERE name LIKE ?", (f"%{q}%",)
        ).fetchall()
    conn.close()
    return {"rows": rows}

@app.get("/lookup")
def lookup(name: str = "widget"):
    if MODE == "vulnerable":
        # FLAW: a shell interprets the composed command string
        cmd = "echo dummy-prefix-" + name
        out = subprocess.getoutput(cmd)
    else:
        # FIX: no shell, arguments are passed as a list
        out = subprocess.run(
            ["echo", "dummy-prefix-" + name], capture_output=True, text=True
        ).stdout.strip()
    return {"output": out}
```

The vulnerable lookup uses `subprocess.getoutput`, which runs a shell. The secure version uses `subprocess.run` with a list, so arguments are never interpreted as shell syntax.

Start the service.

```bash
uvicorn injection_target:app --host 127.0.0.1 --port 9600
```

## Safety Requirements

> [!warning+] Authorized local test only
>
> Send these test strings only to `127.0.0.1:9600`. The database contains dummy records. Do not point an injection test at a real site.

- Use dummy data only.
- Keep the test set small and the strings harmless.
- Do not include malicious payloads that delete data.
- Stop the service after the lab.
- Take a VM snapshot first if you use one.

## Step-by-Step Procedure

1. Send an ordinary search string and record the normal response.
2. Send a single quote and observe whether the response becomes an error or changes shape.
3. Send a boolean-style string and compare the rows returned.
4. Send a shell metacharacter to `/lookup` and compare the output.
5. Switch `MODE` to `secure`, restart, and repeat all steps.
6. Record which observations disappear after the fix.
7. Explain the root cause and the control that removed it.

## Commands and Code

Send a normal request.

```bash
curl -s "http://127.0.0.1:9600/search?q=dummy"
```

Send a single quote. This test checks whether the application treats the quote as data or as syntax.

```bash
curl -s -i "http://127.0.0.1:9600/search?q=%27"
```

The `%27` sequence is the URL-encoded form of a single quote. Encoding matters because a bare quote can break the command line.

Send a boolean-style string. The OR clause, if interpreted, changes which rows match.

```bash
curl -s "http://127.0.0.1:9600/search?q=dummy%27%20OR%201%3D1--"
```

This decodes to `dummy' OR 1=1--`. In a vulnerable concatenation the trailing comment marker removes the rest of the query, so all rows may appear. In a parameterized query the entire string is treated as a literal search term and no rows match.

Test the lookup route.

```bash
curl -s "http://127.0.0.1:9600/lookup?name=widget"
curl -s "http://127.0.0.1:9600/lookup?name=widget%3Bid"
```

The second value decodes to `widget;id`. A shell would treat the semicolon as a command separator. With a list-based call, the semicolon is part of a single argument.

Run the same set with `httpx` for repeatability.

```python
# injection_tests.py - differential tests against the local target
import httpx

base = "http://127.0.0.1:9600"
strings = ["dummy", "'", "dummy' OR 1=1--"]
for s in strings:
    r = httpx.get(f"{base}/search", params={"q": s})
    print(repr(s), r.status_code, str(r.json().get("rows"))[:120])

for n in ["widget", "widget;id"]:
    r = httpx.get(f"{base}/lookup", params={"name": n})
    print(repr(n), r.json()["output"][:120])
```

Printing a truncated response keeps the output readable. Compare the vulnerable and secure outputs line by line.

## Expected Output

The following output is illustrative. It shows the pattern, not captured grading data.

In vulnerable mode the ordinary search returns two dummy rows. The single quote produces an error or an unusual response. The boolean-style string returns all three rows, including the record named `secret dummy record`. The second lookup may include extra output from the `id` command.

In secure mode all three searches return either the expected matches or an empty list. No error response appears for the quote. The boolean-style string returns no rows. The second lookup prints a single literal line containing the semicolon.

## Technical Explanation

Injection occurs when a program builds a command from a template and untrusted data, then hands the result to an interpreter. The interpreter cannot tell which parts were intended as code. A database, a shell, a directory protocol, or a template engine can all be the interpreter.

SQL injection is the best-known form. In the vulnerable code the query string is assembled with concatenation. A quote supplied by the client closes the string literal in the template, so the following text becomes SQL syntax. A parameterized query avoids this by sending the query text and the values through separate channels. The database driver inserts values only after the query has been parsed.

Error-based observation uses the content of error messages. If a malformed quote produces a database error with SQL text, you learn that input reached the query. Boolean-based observation compares responses for two inputs that should differ only in a condition. Time-based observation measures delay but is slow and noisy; this lab does not use it.

Command injection is similar but targets a shell. Shells interpret metacharacters such as semicolons, pipes, and ampersands as separators. Passing an argument list to a process without a shell removes that interpretation. The secure version uses `subprocess.run` with a list, so each element is a single argument.

NoSQL injection uses a different mechanism. Instead of SQL syntax, an attacker supplies a query object or operator where the application expected a plain value. The fix is the same idea: validate the type and use the driver's parameter interface. The Common Vulnerabilities chapter covers this in [[NoSQL-Injection]].

All of these map to A05 Injection in the OWASP Top 10 2025. It is important not to use older category numbers when writing a report. The 2025 release keeps injection at position five.

## Security Analysis

The root cause is a missing separation between code and data. The attacker needs only a way to send input. The impact in a real system includes reading hidden records, modifying data, and running commands. In this lab the records are dummy and the command is harmless.

Detection combines code review and differential testing. Review looks for string concatenation near database or process calls. Testing compares normal and unusual input. A response that changes shape, returns extra rows, or includes unexpected output is a signal.

Prevention is to use safe interfaces. Parameterized queries for databases. Argument lists without shells for processes. Allowlists for fields and operators. Schema validation at the request boundary. Output encoding for the response context.

Limitations: this lab covers only a few patterns. Real applications use object-relational mappers, stored procedures, and template engines, each with its own safe interface. A fix that hides errors but keeps concatenation has not fixed the root cause. That is why the verification checks response rows, not just status codes.

Blind injection is worth understanding. Some applications suppress error details but still behave differently based on a condition. A tester sends two requests that differ only in a logical clause and compares the output. A boolean difference confirms that input reached the query even without an error message. Time-based tests add a deliberate delay to one branch and measure the response, but they are slow and can disturb a production service.

Second-order injection occurs when input is stored safely and later used unsafely. A value submitted today may appear in a report tomorrow, where a different query concatenates it. Testing must follow data through its whole lifecycle, including exports and background jobs. Review every place where stored values are read back into a command.

Object-relational mappers, shortened to ORMs, reduce injection risk but do not eliminate it. Most ORMs use parameters for normal filters. Problems appear when a developer passes raw SQL fragments, sorts by a client-supplied column name, or builds a query from a string. Allowlist column names and directions before using them.

Template injection and header injection are other members of the family. A template engine that evaluates user input can execute expressions. A header built from user input can contain a carriage return and line feed, which splits the response into two. Both are handled by avoiding interpretation: use fixed templates and reject control characters in headers.

Finally, remember that output encoding is a different control. Injection attacks an interpreter on the server or in the browser. Encoding protects a specific output context such as HTML text or an attribute. The two controls solve different problems and both are needed. A parameterized query does not make a response safe to place inside a script tag, and output encoding does not repair a concatenated SQL statement.

## Verification

Run the test set in both modes and assert the secure behaviour.

```python
# verify_injection.py - proves input stays data after the fix
import httpx

base = "http://127.0.0.1:9600"
r = httpx.get(f"{base}/search", params={"q": "dummy' OR 1=1--"})
assert r.status_code == 200
assert all("secret dummy record" not in str(row) for row in r.json()["rows"])
q = httpx.get(f"{base}/search", params={"q": "'"})
assert q.status_code == 200
l = httpx.get(f"{base}/lookup", params={"name": "widget;id"})
assert "uid=" not in l.json()["output"]
print("All injection assertions passed")
```

Run this after setting `MODE = "secure"`. The expected line is `All injection assertions passed`. The check for `uid=` guards against shell execution because the `id` command output begins with that text on many systems.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Server error on quote | Expected in vulnerable mode | Switch to secure mode |
| All rows still returned | Mode not changed or app not restarted | Restart uvicorn |
| 422 on request | Missing query parameter | Include `q` or `name` |
| Database not found | Seed script not run | Run `python3 seed_injection.py` |
| Lookup shows literal semicolon | Secure mode working | Expected, not a failure |

## Cleanup

Stop uvicorn with Ctrl+C. Remove `injection.db` with `rm -f injection.db` or `del injection.db` on Windows. Deactivate the virtual environment. Restore your VM snapshot if you used one.

## Review Questions

1. State the root cause of injection in one sentence.
2. Why does a parameterized query stop SQL injection?
3. What is the difference between error-based and boolean-based observation?
4. Why does passing an argument list avoid command injection?
5. Name one other interpreter besides a database and a shell.
6. Which OWASP Top 10 2025 category covers injection?
7. Why is hiding error messages not a fix?

## References

- [OWASP Top 10 2025: A05 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) — OWASP. 2025 release. Accessed 2026-11-26.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Injection_Prevention_Cheat_Sheet_in_Java.html) — OWASP. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide: Injection Testing](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/) — OWASP. Accessed 2026-11-26.
- [Python sqlite3 Documentation: Parameter Substitution](https://docs.python.org/3/library/sqlite3.html) — Python Software Foundation. Accessed 2026-11-26.
- [Python subprocess Documentation](https://docs.python.org/3/library/subprocess.html) — Python Software Foundation. Accessed 2026-11-26.
