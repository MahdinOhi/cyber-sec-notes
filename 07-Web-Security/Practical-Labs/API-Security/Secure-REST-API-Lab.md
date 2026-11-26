---
title: Secure REST API Lab
aliases:
  - REST API Security Laboratory
  - Hardened REST Service Lab
tags:
  - web-security
  - api-security
  - rest
  - lab
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Secure REST API Lab

> [!info]+ Key idea
>
> A REST API is only as secure as the checks it performs on every request. In this lab you build a small local service twice: once with common mistakes, then again with validation, filtering, and safe error handling. You prove the difference with requests sent only to your own machine.

This lab gives you hands-on practice with the controls that make a Representational State Transfer (REST) Application Programming Interface (API) safe. REST is an architectural style where clients use standard Hypertext Transfer Protocol (HTTP) methods such as GET and POST to act on resources identified by Uniform Resource Locators (URLs). You will work entirely inside a local container or a localhost server with dummy data. Nothing in this lab touches a public system.

Read the theory in [[REST-Architecture]], [[API-Input-Validation]], and [[Request-Validation-and-Response-Serialization]] before you start. Those notes explain the ideas this lab puts into practice.

## Title

Secure REST API Lab: building and testing a hardened local REST service with input validation, output filtering, and safe error handling.

## Objective

The objective is to make you able to build a minimal REST API, identify security weaknesses in a deliberately flawed version, and rebuild the same API with correct controls. When you finish, you can explain why each control matters and demonstrate the difference with `curl` requests against a service you own.

## Difficulty

Beginner to intermediate. You need basic Python and basic HTTP knowledge. No prior penetration testing experience is required. The lab introduces each tool and concept as it appears.

## Learning Outcomes

After completing this lab you can:

1. Describe the parts of a REST request: method, path, headers, query parameters, and body.
2. Explain why client-supplied input must never be trusted.
3. Write a parameterized database query instead of a string-concatenated query.
4. Filter response fields so internal data such as password hashes never leaves the API.
5. Return generic error messages that do not reveal stack traces or database details.
6. Use a schema validator to reject malformed request bodies.
7. Compare vulnerable and secure code side by side and state the exact fix for each flaw.
8. Verify a fix with a repeatable local test.

## Prerequisites

Before you begin, confirm the following:

- You can open a terminal and run commands.
- You understand what a client and a server are, and what GET and POST mean.
- You have read the notes on [[HTTP-Request-Structure]] and [[HTTP-Response-Structure]].
- You have Python 3.11 or newer installed, or you have Docker installed.
- You are working on a machine you own or a lab virtual machine (VM) you control.

## Required Tools

| Tool | Purpose | Why it is safe here |
|---|---|---|
| Python 3.11+ | Runs the local API and test scripts | Binds to `127.0.0.1` only |
| FastAPI | Web framework with request validation | Runs locally with dummy data |
| uvicorn | Local ASGI server | Listens on loopback only |
| sqlite3 | Local test database | File-based, no network exposure |
| `curl` | Sends raw HTTP requests | Targets only localhost |
| Docker (optional) | Isolated container for the app | No host ports published publicly |
| Browser developer tools | Views responses and headers | Reads only your local page |

FastAPI is a Python web framework that turns function annotations into request validation. Uvicorn is the server that runs the framework. ASGI means Asynchronous Server Gateway Interface, the standard Python interface between a web server and an application.

## Software Versions

Use these versions so the commands behave as written:

- Python 3.11.8 or newer.
- FastAPI 0.110 or newer.
- uvicorn 0.27 or newer.
- pydantic 2.6 or newer.
- SQLite 3.40 or newer (bundled with Python).
- curl 8.5 or newer.
- Docker Engine 25 or newer, if you use the container option.

Check your versions with `python3 --version` and `curl --version`. Exact versions matter because request-validation error formats changed between pydantic 1 and 2.

## Lab Architecture

The lab has one API service and one client on the same machine. The service listens on the loopback address `127.0.0.1`, which is a special address that never leaves your computer. A local SQLite file holds dummy users. The client is `curl` or a Python script.

```mermaid
flowchart LR
  C["curl or Python client"] --> A["FastAPI app on 127.0.0.1:8000"]
  A --> V["Pydantic validation layer"]
  V --> Q["Parameterized SQL query"]
  Q --> D["SQLite dummy database"]
  A --> R["Filtered JSON response"]
  R --> C
```

In the diagram, the client sends a request to the local app. The validation layer checks the shape of the data. The query layer uses placeholders so user input cannot become code. The response layer removes internal fields before the JSON (JavaScript Object Notation) reply returns to the client.

## Environment Setup

Follow these steps to build the lab environment.

1. Create a working folder and enter it.

```bash
mkdir -p ~/websec-lab/rest-api && cd ~/websec-lab/rest-api
```

This command makes a directory and moves into it. The `~` symbol means your home folder.

2. Create a virtual environment. A virtual environment is an isolated folder for Python packages.

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On Windows, activate with `.venv\Scripts\activate` instead. The prompt changes to show the environment name.

3. Install the required packages.

```bash
pip install "fastapi>=0.110" "uvicorn>=0.27" "pydantic>=2.6" "httpx>=0.27"
```

The `>=` signs request a minimum version. `httpx` is used by the test script to send requests from Python.

4. Create the dummy database with a small seed script.

```python
# seed_db.py - creates a local SQLite file with dummy users only
import sqlite3

conn = sqlite3.connect("users.db")
conn.execute("DROP TABLE IF EXISTS users")
conn.execute(
    "CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT, email TEXT, password_hash TEXT, role TEXT)"
)
# Dummy hashes are placeholders, never real credentials
conn.executemany(
    "INSERT INTO users (id, name, email, password_hash, role) VALUES (?, ?, ?, ?, ?)",
    [
        (1, "Alice Example", "alice@example.test", "DUMMY_HASH_1", "user"),
        (2, "Bob Example", "bob@example.test", "DUMMY_HASH_2", "admin"),
    ],
)
conn.commit()
conn.close()
print("Seeded users.db with two dummy records")
```

The script uses `?` placeholders even for seeding. That habit carries into application code. The domain `example.test` is reserved for documentation and cannot be a real public site. The hash values are labelled dummy and are not usable passwords.

Run it with `python3 seed_db.py`. Expected output is the line `Seeded users.db with two dummy records`.

## Safety Requirements

> [!warning]+ Local scope only
>
> Bind the server to `127.0.0.1`. Never bind to `0.0.0.0` on a shared network, and never point these requests at a host you do not own. The domains in this lab are reserved test domains that resolve nowhere.

- Use dummy data only. Do not place real personal information in the database.
- Keep the server on loopback. The command in this lab uses `--host 127.0.0.1`.
- Do not reuse the example password hashes anywhere else.
- Take a VM snapshot before you start if you use a virtual machine.
- Stop the server when you finish. The Cleanup section shows how.
- This lab teaches defence. The vulnerable version exists only to show the contrast and to test your own local service.

## Step-by-Step Procedure

Work through the steps in order. Keep a text file of what you observe.

1. Write the vulnerable service in a file named `vulnerable_api.py`. Run it and send requests that reveal the flaws.
2. Write the secure service in a file named `secure_api.py`. Run it on a different port.
3. Send the same requests to both services and record the differences.
4. Explain each difference in your own words.

You will use three probe requests.

- A normal request for user 1.
- A request for a non-existent user, which shows error handling.
- A malformed body, which shows validation behaviour.

## Commands and Code

First, the vulnerable version. Study it, then run it only on localhost.

```python
# vulnerable_api.py - intentionally flawed, for local comparison only
from fastapi import FastAPI, Request
import sqlite3

app = FastAPI()

@app.get("/user/{user_id}")
def get_user(user_id: str):
    conn = sqlite3.connect("users.db")
    # FLAW 1: string concatenation lets input change the query
    sql = "SELECT * FROM users WHERE id = " + user_id
    rows = conn.execute(sql).fetchall()
    conn.close()
    # FLAW 2: returns every column, including the password hash
    return {"rows": rows}

@app.post("/user")
async def create_user(request: Request):
    body = await request.json()
    # FLAW 3: no schema validation, any shape is accepted
    conn = sqlite3.connect("users.db")
    name = body.get("name")
    sql = "INSERT INTO users (name) VALUES ('" + str(name) + "')"
    conn.execute(sql)
    conn.commit()
    conn.close()
    # FLAW 4: raw exception text can leak internal details
    return {"ok": True, "echo": str(body)}
```

This code contains four deliberate flaws. Flaw 1 builds SQL by joining a string, so input can alter the query. Flaw 2 returns the whole database row, exposing the `password_hash` column. Flaw 3 accepts any JSON body without checking fields. Flaw 4 echoes raw input and can surface exceptions to the client.

Run the vulnerable service.

```bash
uvicorn vulnerable_api:app --host 127.0.0.1 --port 8000
```

The `--host` flag sets the address, and `--port` sets the local port. Uvicorn prints a startup line and then waits. Keep this terminal open.

Now the secure version.

```python
# secure_api.py - hardened version of the same service
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, EmailStr, Field
import sqlite3

app = FastAPI()

class UserCreate(BaseModel):
    # FIX 3: a schema defines exactly what is accepted
    name: str = Field(min_length=1, max_length=80)
    email: EmailStr
    role: str = Field(pattern="^(user|admin)$")

class UserOut(BaseModel):
    # FIX 2: an output model lists only public fields
    id: int
    name: str
    email: EmailStr

@app.get("/user/{user_id}", response_model=UserOut)
def get_user(user_id: int):
    # FIX 1: type coercion plus a parameterized query
    if user_id <= 0:
        raise HTTPException(status_code=400, detail="Invalid user id")
    conn = sqlite3.connect("users.db")
    conn.row_factory = sqlite3.Row
    row = conn.execute(
        "SELECT id, name, email FROM users WHERE id = ?", (user_id,)
    ).fetchone()
    conn.close()
    if row is None:
        # FIX 4: a generic message, no stack trace
        raise HTTPException(status_code=404, detail="User not found")
    return dict(row)

@app.post("/user", response_model=UserOut, status_code=201)
def create_user(payload: UserCreate):
    conn = sqlite3.connect("users.db")
    cur = conn.execute(
        "INSERT INTO users (name, email, role) VALUES (?, ?, ?)",
        (payload.name, payload.email, payload.role),
    )
    new_id = cur.lastrowid
    conn.commit()
    conn.close()
    row = {"id": new_id, "name": payload.name, "email": payload.email}
    return row
```

The secure version makes four fixes. It declares an integer path parameter and a parameterized query in the same function. It selects only the three public columns instead of `*`. It defines a `UserCreate` schema with constraints, and a `UserOut` response model that filters output. It raises generic `HTTPException` errors.

Start it on a second port.

```bash
uvicorn secure_api:app --host 127.0.0.1 --port 8001
```

Send probe requests to both services.

```bash
# Probe A: normal request
curl -s http://127.0.0.1:8000/user/1
curl -s http://127.0.0.1:8001/user/1

# Probe B: missing user
curl -s -i http://127.0.0.1:8000/user/999

# Probe C: malformed creation body
curl -s -X POST http://127.0.0.1:8001/user \
  -H "Content-Type: application/json" \
  -d '{"name":"","email":"not-an-email","role":"superuser"}'
```

Probe C sends an empty name, an invalid email, and an unknown role. Pydantic rejects all three before the function runs.

## Expected Output

The following output is illustrative. It shows the shape of replies you should see, not captured data from a graded run.

For Probe A against the vulnerable service, the reply contains a nested row that includes the dummy hash.

```json
{"rows":[[1,"Alice Example","alice@example.test","DUMMY_HASH_1","user"]]}
```

For Probe A against the secure service, only public fields appear.

```json
{"id":1,"name":"Alice Example","email":"alice@example.test"}
```

For Probe B, the vulnerable service returns an empty list with status 200. The secure service returns status 404 with a short message.

```json
{"detail":"User not found"}
```

For Probe C, the secure service returns status 422 with a structured validation error naming the three bad fields. The vulnerable service would accept the body.

## Technical Explanation

A REST API maps HTTP methods to operations on resources. A GET request should read a resource and have no side effects. A POST request should create a resource. The path `/user/1` identifies user number 1. The status code tells the client what happened: 200 for success, 201 for creation, 400 for a bad request, 404 for a missing resource, and 422 for a validation failure.

Input validation is the practice of checking data before using it. In the secure code, FastAPI reads the path parameter and converts it to an integer. If a caller sends text, FastAPI rejects the request before your function runs. Pydantic then checks the POST body against the `UserCreate` schema. A schema is a formal description of allowed fields and types. Constraints such as `min_length` and `pattern` narrow what is acceptable.

Output filtering is the mirror image of input validation. The `UserOut` response model tells FastAPI to serialize only the listed fields. Even if the handler accidentally included a hash, the model would drop it. This is a defence in depth control: a second layer that protects you when the first layer fails.

Parameterized queries separate the query structure from the data. In `SELECT ... WHERE id = ?`, the question mark is a placeholder. The database driver sends the query text and the value separately, so the value is always treated as data. String concatenation has no such separation. This topic is covered in depth in [[Parameterized-Queries]].

Error handling matters because error messages are a common leak. A stack trace can reveal file paths, library versions, and query text. A generic message denies the attacker that information while still helping the honest user.

## Security Analysis

The four flaws map to recognized weakness classes.

- String-concatenated SQL is the root cause of SQL injection (a flaw where input changes the meaning of a query). In the 2025 OWASP (Open Web Application Security Project) Top 10 this sits under A05 Injection.
- Returning all columns is excessive data exposure. It maps to A01 Broken Access Control in the 2025 release when it exposes data the caller should not see.
- Missing schema validation is insecure design, A06 in the 2025 release.
- Verbose errors map to A02 Security Misconfiguration and to A10 Mishandling of Exceptional Conditions.

The threat model assumes an attacker can send arbitrary requests to the API. That is a fair assumption because any client can craft HTTP. The prerequisite for exploitation is simply network reach to the service. In production the impact of the flaws would be data theft, account takeover, and reconnaissance. In this lab the only data is dummy, so impact is limited to learning.

Detection uses two methods. First, review code for string concatenation near database calls. Second, send unexpected input and inspect replies. If a reply echoes internal fields or shows a trace, you have found a leak.

Prevention is to validate input at the boundary, use parameterized queries, define output models, and return generic errors. Each control removes one root cause. Rate limiting and authorization are separate controls covered in other labs: [[API-Rate-Limiting-Lab]] and [[API-Authorization-Lab]].

Limitations deserve a note. This lab uses SQLite and a single process. A real service needs transport security with HTTPS (HTTP over Transport Layer Security), authentication, and authorization before it faces users. TLS is explained in the Web Fundamentals chapter of this vault.

## Verification

Confirm your work with these checks.

1. Run the secure service and request user 1. Confirm no `password_hash` field appears.
2. Request a negative id such as `/user/-3`. Confirm status 400.
3. Post a body with `role` set to `root`. Confirm status 422.
4. Grep your secure file for string concatenation near SQL.

```bash
grep -n 'execute' secure_api.py
```

You should see only parameterized calls with `?` placeholders.

5. Compare responses programmatically.

```python
# verify_lab.py - asserts the secure service hides internal fields
import httpx

r = httpx.get("http://127.0.0.1:8001/user/1")
assert r.status_code == 200
assert "password_hash" not in r.text
bad = httpx.post(
    "http://127.0.0.1:8001/user",
    json={"name": "", "email": "not-an-email", "role": "root"},
)
assert bad.status_code == 422
print("All secure-service assertions passed")
```

Run it with `python3 verify_lab.py`. The expected line is `All secure-service assertions passed`. If an assertion fails, read the response body to see which control broke.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `ModuleNotFoundError: No module named fastapi` | Virtual environment not active | Activate `.venv` and reinstall |
| Port already in use | Another process holds the port | Choose 8010 and 8011, or stop the old process |
| 422 on every request | Missing `Content-Type: application/json` | Add the header to `curl` |
| Database is locked | Two writers at once | Close connections; use one service at a time |
| Email validation fails | `email-validator` not installed | Run `pip install email-validator` |
| Old code still runs | Python cache | Restart uvicorn after editing |

If `EmailStr` raises an import error, install the extra package `email-validator`. Pydantic uses it for email checks.

## Cleanup

1. Stop each uvicorn process with Ctrl+C in its terminal.
2. Deactivate the virtual environment with `deactivate`.
3. Remove generated files if you do not need them.

```bash
rm -f users.db
```

On Windows use `del users.db`. Keep the source files if you want to review them later. If you used Docker, run `docker compose down` in the project folder. Taking a snapshot before the lab means you can also restore the VM to its earlier state.

## Review Questions

1. Why is a parameterized query safer than string concatenation?
2. What is the difference between input validation and output filtering?
3. Why should an API return a generic 404 instead of a detailed error?
4. Which OWASP Top 10 2025 category covers SQL injection?
5. What does the `response_model` argument accomplish in FastAPI?
6. Why do you bind the service to `127.0.0.1` instead of `0.0.0.0`?
7. Name one limitation of this lab that a production service must address.

## References

- [OWASP Top 10 2025](https://owasp.org/Top10/2025/) — OWASP. 2025 release. Accessed 2026-11-26.
- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html) — OWASP Cheat Sheet Series. Accessed 2026-11-26.
- [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [FastAPI Documentation: Request Body and Response Model](https://fastapi.tiangolo.com/tutorial/body/) — FastAPI project. Accessed 2026-11-26.
- [Pydantic Documentation: Models and Fields](https://docs.pydantic.dev/latest/concepts/models/) — Pydantic project. Accessed 2026-11-26.
- [Python sqlite3 Documentation](https://docs.python.org/3/library/sqlite3.html) — Python Software Foundation. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. Accessed 2026-11-26.
