---
title: Secure Input Validation Lab
aliases:
  - Secure Input Validation Lab
tags:
  - web-security
  - lab
  - secure-coding
  - input-validation
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Secure Input Validation Lab

> [!info]+ Key idea
>
> Input validation is the first trust boundary in a web application. This lab builds a local Flask service, feeds it hostile data, and proves that strict validation blocks injection while permissive parsing lets hostile data reach a database.

## Title

Secure Input Validation Lab: Building a Local Trust Boundary for User Data. This lab teaches the reader how to validate untrusted input at the point where it enters an application. The lab uses a local container and dummy data only. No public system is contacted.

## Objective

The reader will build two versions of a small user-registration endpoint. The first version accepts any input and builds a database query by string concatenation. The second version validates every field, rejects unexpected values, and uses a parameterized query. The reader will send the same hostile inputs to both versions and compare the results. At the end, the reader will explain why validation belongs at the trust boundary, not only at the database.

## Difficulty

Beginner to intermediate. The reader needs basic Python and HTTP knowledge. No previous penetration testing experience is required. Every tool is introduced from first principles.

## Learning Outcomes

After this lab, the reader can:

1. Define input validation and state where it belongs in a request flow.
2. Distinguish allowlist validation from denylist validation.
3. Send hostile HTTP input with `curl` and with Python `requests`.
4. Explain how string concatenation creates SQL injection (a flaw where attacker text becomes part of a query).
5. Write a schema-based validator that rejects unexpected types and lengths.
6. Apply a parameterized query as the second layer of defense.
7. Verify that a hostile input produces a safe, predictable response.
8. Map the flaw to A05 Injection in the OWASP Top 10 2025 release.

## Prerequisites

The reader should know the following ideas before starting:

- HTTP request and response structure (method, headers, body, status code).
- Basic Python syntax and functions.
- Basic SQL `SELECT` and `INSERT` statements.
- The client-server model.
- Command-line use in Linux, macOS, or Windows.

The reader does not need to know Flask or Docker in advance. Setup steps explain each command. Review [[Input-Validation-and-Output-Encoding]] and [[SQL-Injection]] before this lab if those ideas are new.

## Required Tools

| Tool | Purpose | Why it is safe here |
|---|---|---|
| Docker Engine 24+ | Runs the lab app in an isolated container | Container has no route to public hosts |
| Python 3.11+ | Runs the test client scripts | Client talks only to `127.0.0.1` |
| `curl` 8+ | Sends raw HTTP requests | Requests target localhost only |
| `requests` 2.31+ | Sends scripted HTTP requests | Used inside test scripts |
| Flask 3.0+ | Hosts the vulnerable and secure endpoints | Bound to `127.0.0.1` inside the container |
| SQLite 3.40+ | Stores dummy user records | Local file, no network service |
| A browser | Views the JSON responses | Opens `http://127.0.0.1:5000` only |

Install every tool inside a lab virtual machine or a local container. Do not install test tooling on a production host.

## Software Versions

The lab was designed with these versions:

- Docker Engine 24.0.7 or newer.
- Python 3.11.8.
- Flask 3.0.3.
- `requests` 2.31.0.
- SQLite 3.40.1.
- `curl` 8.6.0.

Version differences matter for error messages and default settings. If a version differs, read the change notes for that tool. The validation logic does not depend on a specific patch release.

## Lab Architecture

The lab has three parts. A Flask application exposes two endpoints. A SQLite database stores dummy users. A test client sends requests from the host to the container. The diagram shows the flow.

```mermaid
flowchart LR
  C["Test client curl or Python"] --> P["Port mapping 127.0.0.1 5000"]
  P --> F["Flask app in container"]
  F --> V{"Validation layer present"}
  V -->|"No"| S["Vulnerable endpoint builds SQL string"]
  V -->|"Yes"| E["Secure endpoint validates then binds parameters"]
  S --> D["SQLite dummy database"]
  E --> D
  D --> R["JSON response back to client"]
```

The client never reaches the database directly. The only path to data goes through the Flask application. That makes the application the trust boundary we test. The vulnerable endpoint has no validation layer, so hostile text flows straight into a query. The secure endpoint adds validation and parameter binding before the database call.

## Environment Setup

Perform these steps inside a lab virtual machine. Take a snapshot before you begin.

1. Create a working directory and enter it.

```bash
mkdir -p ~/labs/input-validation && cd ~/labs/input-validation
```

This command creates a dedicated folder. Working in a dedicated folder keeps lab files separate from other work. The `&&` operator runs the second command only if the first succeeds.

2. Create a `Dockerfile` for the lab image.

```dockerfile
FROM python:3.11-slim
WORKDIR /app
RUN pip install --no-cache-dir Flask==3.0.3 requests==2.31.0
COPY app.py /app/app.py
EXPOSE 5000
CMD ["python", "/app/app.py"]
```

The `FROM` line selects a small Python image. The `RUN` line installs pinned packages. Pinning versions makes the lab repeatable. The `COPY` line places the application file inside the image. The `EXPOSE` line documents the port. The `CMD` line starts the app.

3. Build the image and start the container.

```bash
docker build -t sec-validation-lab .
docker run -d --name validation-lab -p 127.0.0.1:5000:5000 sec-validation-lab
```

The `build` command creates an image named `sec-validation-lab`. The `run` command starts a container named `validation-lab`. The `-p 127.0.0.1:5000:5000` flag binds the container port to the loopback address of the host only. Binding to loopback prevents other machines from reaching the lab. The `-d` flag runs the container in the background.

4. Confirm the service is reachable.

```bash
curl -s http://127.0.0.1:5000/health
```

A healthy service returns a small JSON object. If the connection is refused, check that the container is running with `docker ps`.

## Safety Requirements

> [!warning]+ Authorized lab only
>
> Run every command against `127.0.0.1` or a container you created. Never point these requests at a public website. Never scan a system you do not own.

- Use dummy data only. The database contains invented names such as `alice@example.test`. The `.test` domain is reserved for documentation and never resolves on the public internet.
- Keep the port bound to `127.0.0.1`. Do not use `-p 5000:5000` on a shared network.
- Take a VM snapshot before the first hostile request. Revert to the snapshot if the app behaves unexpectedly.
- Do not reuse credentials from any real account in this lab.
- Stop and remove the container during cleanup.

## Step-by-Step Procedure

Follow these steps in order. Record each response in a lab notebook.

1. Start the container as shown in the Environment Setup section. Confirm `/health` responds.
2. Open `app.py` in an editor and read both endpoints. Identify the vulnerable endpoint, which builds SQL with an f-string.
3. Run the baseline request. Send a normal username such as `alice`. Record the status code and JSON body.
4. Run the hostile request. Send a username that contains a SQL payload such as `' OR '1'='1`. Record the status code and JSON body.
5. Observe the difference. The vulnerable endpoint returns more rows or an error that reveals SQL structure. The secure endpoint rejects the input with status 400.
6. Add unexpected types. Send a JSON number where a string is expected. Observe that the secure endpoint rejects the type.
7. Add a long string. Send a 10,000-character username. Observe that the secure endpoint rejects the length.
8. Read the validation function line by line. Explain each rule in your own words.
9. Switch the secure endpoint to use a parameterized query. Confirm the same hostile input is harmless even if validation is bypassed.
10. Complete the Verification section. Then perform cleanup.

## Commands and Code

This section contains the vulnerable application, the secure replacement, and the test commands. Each block is explained.

First, the vulnerable application. Save this file as `app.py` in the working directory.

```python
from flask import Flask, request, jsonify
import sqlite3

app = Flask(__name__)

def init_db():
    conn = sqlite3.connect("users.db")
    conn.execute("CREATE TABLE IF NOT EXISTS users (name TEXT)")
    conn.execute("DELETE FROM users")
    conn.executemany(
        "INSERT INTO users (name) VALUES (?)",
        [("alice",), ("bob",), ("carol",)]
    )
    conn.commit()
    conn.close()

init_db()

@app.get("/health")
def health():
    return jsonify({"status": "ok"})

@app.get("/vulnerable")
def vulnerable():
    name = request.args.get("name", "")
    conn = sqlite3.connect("users.db")
    query = "SELECT name FROM users WHERE name = '" + name + "'"
    rows = conn.execute(query).fetchall()
    conn.close()
    return jsonify({"query": query, "rows": [r[0] for r in rows]})
```

The `init_db` function creates a table and inserts three dummy names. The `DELETE` line makes each start clean. The `/vulnerable` endpoint reads the `name` query parameter. It concatenates that text into a SQL string. Concatenation is the flaw. Attacker text becomes executable query text. The response echoes the query to help learning. A real application would never echo a query.

Now the secure addition. Append this code to `app.py`.

```python
from pydantic import BaseModel, ValidationError, field_validator

class UserName(BaseModel):
    name: str

    @field_validator("name")
    @classmethod
    def check_name(cls, value):
        if not value.isascii():
            raise ValueError("name must be ASCII")
        if not value.isalnum():
            raise ValueError("name must be letters and digits only")
        if len(value) < 1 or len(value) > 32:
            raise ValueError("name length must be 1 to 32")
        return value

@app.get("/secure")
def secure():
    try:
        model = UserName(name=request.args.get("name", ""))
    except ValidationError as exc:
        return jsonify({"error": "invalid input", "detail": exc.errors()}), 400
    conn = sqlite3.connect("users.db")
    rows = conn.execute(
        "SELECT name FROM users WHERE name = ?", (model.name,)
    ).fetchall()
    conn.close()
    return jsonify({"rows": [r[0] for r in rows]})
```

The `UserName` class defines a schema. A schema is a formal description of allowed data. The `field_validator` checks three rules: ASCII characters only, letters and digits only, and a length between 1 and 32. These rules form an allowlist. An allowlist accepts only known-good values. It is stronger than a denylist, which tries to list known-bad values. The `/secure` endpoint validates first. It then uses a parameterized query. The `?` placeholder sends the value separately from the SQL text. The database treats the value as data, never as code. This is the second layer of defense.

Install the added dependency by editing the `Dockerfile` `RUN` line.

```dockerfile
RUN pip install --no-cache-dir Flask==3.0.3 requests==2.31.0 pydantic==2.6.4
```

Rebuild the image after this change. The rebuild step is shown in the Troubleshooting section.

Now the test commands. Run the baseline request.

```bash
curl -s "http://127.0.0.1:5000/vulnerable?name=alice"
```

This request sends a normal name. Expected output is one row: `alice`. The response also echoes the SQL query.

Run the hostile request against the vulnerable endpoint.

```bash
curl -s "http://127.0.0.1:5000/vulnerable?name=%27%20OR%20%271%27%3D%271"
```

The percent codes are URL encoding. `%27` is a single quote. `%20` is a space. `%3D` is an equals sign. The decoded input is `' OR '1'='1`. This payload changes the query logic so every row matches. The vulnerable endpoint returns all three names.

Run the same payload against the secure endpoint.

```bash
curl -s "http://127.0.0.1:5000/secure?name=%27%20OR%20%271%27%3D%271"
```

The secure endpoint returns status 400 with an error body. It never reaches the database.

Run a scripted batch of tests with Python. Save this as `test_client.py`.

```python
import requests

BASE = "http://127.0.0.1:5000"
cases = ["alice", "' OR '1'='1", "a" * 10000, "123", "<script>"]

for case in cases:
    label = case if len(case) < 30 else case[:27] + "..."
    r = requests.get(BASE + "/secure", params={"name": case}, timeout=5)
    print(f"{label!r:35} -> {r.status_code} {r.json()}")
```

The `params` argument makes `requests` encode the value safely. The timeout prevents a hung request. The loop prints each case with its status code. This script gives repeatable evidence for the lab report.

## Expected Output

The following output is illustrative. It shows the shape of responses you should see. Actual error text from Pydantic may differ by version.

Baseline request to `/vulnerable`:

```json
{"query": "SELECT name FROM users WHERE name = 'alice'", "rows": ["alice"]}
```

Hostile request to `/vulnerable`:

```json
{"query": "SELECT name FROM users WHERE name = '' OR '1'='1'", "rows": ["alice", "bob", "carol"]}
```

The hostile request returns all three rows. This proves the injection succeeded. The query text shows why: the quote closes the string literal and `OR '1'='1'` makes the condition always true.

Hostile request to `/secure`:

```json
{"error": "invalid input", "detail": [{"type": "value_error", "loc": ["name"]}]}
```

The status code is 400. The database is not queried. The hostile text is rejected at the boundary.

Scripted test output:

```text
'alice'                              -> 200 {'rows': ['alice']}
"' OR '1'='1"                        -> 400 {'error': 'invalid input', ...}
'aaaaaaaaaaaaaaaaaaaaaaaaaaa...'     -> 400 {'error': 'invalid input', ...}
'123'                                -> 200 {'rows': []}
'<script>'                           -> 400 {'error': 'invalid input', ...}
```

The numeric string `123` passes because it is alphanumeric. It returns no rows. That result is correct. Validation checks shape, not meaning. Business rules decide whether a numeric username is allowed.

## Technical Explanation

Input validation is the process of checking data before an application uses it. The check happens at a trust boundary. A trust boundary is a place where data moves from an untrusted zone to a trusted zone. An HTTP request crosses from the public network into the application. That crossing is a trust boundary. Data from a query string, a form field, a header, or a cookie is untrusted.

The root cause of the vulnerable endpoint is a category mistake. The code treats attacker text as part of a program. SQL is a small program. When the application concatenates input into that program, the attacker can write new instructions. The database cannot tell which part came from the developer and which part came from the user. Both arrive as one string.

Parameterized queries fix the category mistake. The driver sends the SQL text and the values over separate channels. In many databases the query is prepared first. The plan is fixed. Values are bound later as data. Even if a value contains a quote or a keyword, the parser never reads it as code. This protection does not depend on how clever the attacker is.

Validation adds a different kind of protection. It reduces the attack surface. Attack surface is the total set of places where an attacker can send input. A strict schema accepts a small set of shapes. Everything else is rejected early. Early rejection saves work and makes logs cleaner. It also stops hostile text from reaching other sinks. A sink is a place where data is consumed, such as a database, a shell, or an HTML page. One validator can protect many sinks.

Allowlists and denylists differ in a critical way. An allowlist defines what is permitted. A denylist defines what is blocked. Attackers can usually find a value that is not on a denylist. Encoding tricks, unusual whitespace, and alternate character sets defeat simple denylists. Allowlists fail closed. That means anything not explicitly allowed is rejected. Fail-closed designs are safer.

Schema validation libraries such as Pydantic describe allowed shapes in one place. The schema becomes documentation. It also becomes a test target. A tester can generate cases from the schema. Developers can read the schema to learn the contract. This shared description reduces mistakes across a team.

Validation must match context. A field that holds an email address needs a different rule from a field that holds a date. A rule that is too strict rejects valid users. A rule that is too loose admits hostile data. The right rule comes from the business requirement, not from a generic regex copied from the internet.

There is a common misconception that validation alone stops SQL injection. It helps, but it is not sufficient. A validator can have a bug. A new code path can forget to call it. Parameterized queries remain the primary control for SQL injection. Validation is defense in depth. Defense in depth means several independent controls protect the same asset. When one control fails, another still holds.

The OWASP Top 10 2025 release places SQL injection in A05 Injection. The 2021 release called the category A03 Injection. The 2025 release moved it to fifth place and kept the name. This lab maps to A05:2025. Readers who learned the older label should note the change.

## Security Analysis

The threat model is simple. An unauthenticated client sends a query parameter. The client controls the value completely. The asset is the user table and the application logic that reads it.

The attack surface is the `name` parameter on both endpoints. The vulnerable endpoint has no validation. It has no parameter binding. It has two missing controls. The secure endpoint has both.

The root cause of the found issue is string concatenation with untrusted data. The prerequisite for exploitation is a reachable endpoint that builds SQL this way. The mechanism is quote injection. A single quote closes the string literal. Extra SQL then changes the statement. The impact in this lab is disclosure of all dummy names. In a real application the impact could be full database read, write, or deletion.

Detection starts with observation. The echoed query makes detection trivial in this lab. In a real application, detection uses error messages, unusual row counts, or slow responses. A tester can send a single quote and watch for a database error. That simple probe finds many injection flaws.

Prevention uses two controls. First, validate with an allowlist at the boundary. Second, bind parameters at the database call. The second control is mandatory. The first control reduces noise and protects other sinks.

Mitigation after discovery follows a clear order. Patch the endpoint to use parameterized queries. Add the validator. Add regression tests that send the hostile payload. Deploy the patched version. Then confirm that the payload returns 400. Confirm that normal input still works.

Limitations matter. This lab uses SQLite and a single table. Real databases add stored procedures, multiple schemas, and prepared statement caching. Those features do not change the core rule. Values and code must stay separate. This lab also uses JSON output. A different output context would need different encoding. See [[Secure-Output-Encoding-Lab]] for that topic.

Residual risk remains after the fix. A validator can be too permissive. A parameter can be reused in a different sink. Log injection can occur if the raw input is logged without escaping. Each sink needs its own review.

## Verification

Perform these checks before you declare success.

1. Send `name=alice` to `/secure`. Confirm status 200 and one row. This proves normal traffic still works.
2. Send the quote payload to `/secure`. Confirm status 400 and no rows. This proves the boundary rejects hostile input.
3. Send a 10,000-character name. Confirm status 400. This proves length limits work.
4. Send a JSON body with a number to `/secure`. Because the endpoint reads a query string, the number becomes the string `"5"`. Confirm it either passes as a valid name or is rejected by the alphanumeric rule. Record the exact behavior.
5. Temporarily comment out the validator in a local copy. Send the quote payload. Confirm the parameterized query still returns no rows. This proves parameter binding works alone. Restore the file afterward.
6. Check the container logs with `docker logs validation-lab`. Confirm that no SQL error appears.

Record each result in a table in your notebook. Include the input, expected status, actual status, and a pass or fail mark.

> [!note]+ Evidence quality
>
> Output printed in this note is illustrative. It was not captured from a live run. Write your own observed output in the lab report and label it as captured.

## Troubleshooting

Problem: `curl` returns "Connection refused".
Solution: The container is not running or the port is wrong. Run `docker ps` and check the port mapping. Confirm the app binds to `0.0.0.0` inside the container so the port mapping works.

Problem: `docker build` fails on `pip install`.
Solution: Check network access inside the build environment. Use a local package mirror if needed. Pin versions that exist for your Python version.

Problem: Pydantic import fails after adding the dependency.
Solution: The image was not rebuilt. Rebuild with the following commands.

```bash
docker stop validation-lab
docker rm validation-lab
docker build -t sec-validation-lab .
docker run -d --name validation-lab -p 127.0.0.1:5000:5000 sec-validation-lab
```

These commands stop the old container, remove it, rebuild the image with the new dependency, and start a fresh container. Rebuilding is required because image layers are cached.

Problem: The hostile payload returns 400 but no `detail` field.
Solution: Pydantic error format changes between releases. Check the installed version with `pip show pydantic`. Read the release notes for that version.

Problem: The long string request is rejected by the web server before Flask sees it.
Solution: Some servers limit header and URL length. Reduce the string length or send the value in a POST body. Record the limit you observe.

## Cleanup

Cleanup removes all lab artifacts. Perform these steps when the lab is complete.

```bash
docker stop validation-lab
docker rm validation-lab
docker rmi sec-validation-lab
rm -rf ~/labs/input-validation
```

The `stop` command halts the container. The `rm` command deletes the container. The `rmi` command deletes the image. The final command removes the working directory and the local database file.

If you used a virtual machine, revert to the snapshot taken before the lab. Confirm that no process listens on port 5000 afterward. Run `docker ps -a` to verify no lab container remains.

## Review Questions

1. What is a trust boundary, and where is it in this lab?
2. Why does string concatenation turn data into code in a SQL query?
3. Give one example of an allowlist rule and one example of a denylist rule.
4. Why is parameter binding required even when validation is present?
5. What does "fail closed" mean?
6. Why did the numeric string `123` pass validation? Is that a bug? Explain.
7. Which OWASP Top 10 2025 category covers this flaw? What was its number in 2021?
8. Name one sink other than a database that untrusted input might reach.

## References

- [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10 2025: A05 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) — OWASP. Accessed 2026-11-26.
- [Pydantic Documentation: Validators](https://docs.pydantic.dev/latest/concepts/validators/) — Pydantic. Accessed 2026-11-26.
- [Flask Documentation: Request](https://flask.palletsprojects.com/en/stable/api/#flask.request) — Pallets Projects. Accessed 2026-11-26.
- [Python sqlite3 Documentation](https://docs.python.org/3/library/sqlite3.html) — Python Software Foundation. Accessed 2026-11-26.
- [requests Documentation: Quickstart](https://requests.readthedocs.io/en/latest/user/quickstart/) — requests contributors. Accessed 2026-11-26.
- [RFC 3986: Uniform Resource Identifiers](https://www.rfc-editor.org/rfc/rfc3986) — IETF. Accessed 2026-11-26.
