---
title: Secure Authorization Lab
aliases:
  - Secure Authorization Lab
tags:
  - web-security
  - lab
  - secure-coding
  - authorization
  - access-control
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Secure Authorization Lab

> [!info]+ Key idea
>
> Authentication answers who a user is. Authorization answers what that user may do. This lab shows how a single missing check lets one local user read another user's record, and how object-level checks close the gap.

## Title

Secure Authorization Lab: Enforcing Object-Level Access Control. This lab builds a local Flask API with two dummy users. The reader logs in as one user and requests another user's record. The reader then adds a server-side ownership check and proves the request is denied.

## Objective

The reader will build two versions of a document endpoint. The first version looks up a document by its identifier and returns it to any caller who is logged in. The second version checks that the document belongs to the authenticated user before returning it. The reader will also add a function-level check for an admin route. At the end, the reader will explain why every request must be authorized on the server.

## Difficulty

Intermediate. The reader needs Python, HTTP, and basic SQL knowledge. No previous access control testing experience is required.

## Learning Outcomes

After this lab, the reader can:

1. Distinguish authentication from authorization.
2. Define insecure direct object reference (IDOR, a flaw where an identifier exposes another user's data).
3. Define broken object level authorization (BOLA, the API-focused name for the same class).
4. Explain horizontal and vertical privilege escalation.
5. Send requests with a forged identifier using `curl`.
6. Add an ownership check at the server, not in the client.
7. Add a function-level role check for an admin route.
8. Map the flaw to A01 Broken Access Control in OWASP Top 10 2025 and API1 BOLA in the OWASP API Security Top 10 2023.

## Prerequisites

The reader should know:

- HTTP status codes, especially 200, 401, 403, and 404.
- Cookies or bearer tokens at a basic level.
- Basic SQL `SELECT` syntax.
- Basic Python dictionaries and decorators.

Review [[Broken-Access-Control-Web]], [[IDOR]], [[BOLA-Web]], and [[Missing-Authorization-Checks]] before this lab.

## Required Tools

| Tool | Purpose | Why it is safe here |
|---|---|---|
| Docker Engine 24+ | Runs the lab app | Isolated container, loopback only |
| Python 3.11+ | Runs app and tests | No external calls |
| Flask 3.0+ | Serves the API | Local service |
| SQLite 3.40+ | Stores dummy documents | Local file |
| `curl` 8+ | Sends requests with cookies | Targets `127.0.0.1` |
| A browser | Optional inspection | Opens localhost only |

Use a lab virtual machine. Take a snapshot before starting.

## Software Versions

The lab was designed with:

- Docker Engine 24.0.7 or newer.
- Python 3.11.8.
- Flask 3.0.3.
- SQLite 3.40.1.
- `curl` 8.6.0.

These versions affect only error text. The authorization logic is stable across releases.

## Lab Architecture

The lab has a login route, a document route, and an admin route. Two dummy users own two documents. The diagram shows the request flow.

```mermaid
flowchart LR
  C["Test client"] --> L["POST /login with dummy user"]
  L --> T["Server issues session cookie"]
  T --> D["GET /documents/ID with cookie"]
  D --> A{"Authorization check present"}
  A -->|"No"| X["Return any document by ID"]
  A -->|"Yes"| O["Compare owner to session user"]
  O --> M["Match returns 200"]
  O --> N["No match returns 404"]
  D --> AD["GET /admin with cookie"]
  AD --> R{"Role check present"}
  R -->|"No"| Y["Any user sees admin page"]
  R -->|"Yes"| Z["Only admin role sees page"]
```

The unsafe path returns a document based only on its identifier. The safe path compares the owner field with the session user. The admin route adds a separate role check. That check covers function-level authorization.

## Environment Setup

Perform these steps in a lab virtual machine.

1. Create a working directory.

```bash
mkdir -p ~/labs/authorization && cd ~/labs/authorization
```

The command creates and enters a dedicated folder.

2. Create a `Dockerfile`.

```dockerfile
FROM python:3.11-slim
WORKDIR /app
RUN pip install --no-cache-dir Flask==3.0.3
COPY app.py /app/app.py
EXPOSE 5000
CMD ["python", "/app/app.py"]
```

The file selects Python, installs Flask at a pinned version, copies the app, and starts it.

3. Build and start the container.

```bash
docker build -t sec-authz-lab .
docker run -d --name authz-lab -p 127.0.0.1:5000:5000 sec-authz-lab
```

The port mapping binds to loopback only.

4. Confirm the service responds.

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:5000/health
```

Expected output is `200`.

## Safety Requirements

> [!warning]+ Authorized lab only
>
> Request only documents that you created in this lab. Never test identifier changes against a real system or another user's account.

- Use invented users such as `alice` and `bob` with dummy passwords.
- Do not reuse real credentials.
- Keep the container on loopback.
- Take a VM snapshot before the first forged request.
- Remove the container and image during cleanup.

## Step-by-Step Procedure

1. Start the container. Confirm `/health` returns 200.
2. Log in as `alice`. Save the returned session cookie value.
3. Request document `1`, which belongs to `alice`. Record the response.
4. Request document `2`, which belongs to `bob`, using `alice`'s cookie. Record the response. This is the IDOR test.
5. Inspect the app code. Find the query that uses only the document identifier.
6. Add an ownership check to the query. Rebuild and restart.
7. Repeat step 4. Confirm the response is now 404.
8. Request `/admin` as `alice`. Observe the result before the role check.
9. Add the role check. Repeat. Confirm `alice` receives 403 and `admin` receives 200.
10. Complete Verification and Cleanup.

## Commands and Code

The vulnerable app comes first. Save it as `app.py`.

```python
from flask import Flask, request, jsonify, make_response
import sqlite3

app = Flask(__name__)
app.secret_key = "lab-only-dummy-key"

def init_db():
    conn = sqlite3.connect("docs.db")
    conn.execute("CREATE TABLE IF NOT EXISTS users (id INTEGER, name TEXT, role TEXT)")
    conn.execute("CREATE TABLE IF NOT EXISTS docs (id INTEGER, owner_id INTEGER, title TEXT, body TEXT)")
    conn.execute("DELETE FROM users")
    conn.execute("DELETE FROM docs")
    conn.executemany("INSERT INTO users VALUES (?, ?, ?)", [
        (1, "alice", "user"), (2, "bob", "user"), (3, "admin", "admin")
    ])
    conn.executemany("INSERT INTO docs VALUES (?, ?, ?, ?)", [
        (1, 1, "Alice note", "dummy body one"),
        (2, 2, "Bob note", "dummy body two")
    ])
    conn.commit()
    conn.close()

init_db()

USERS = {1: "alice", 2: "bob", 3: "admin"}

@app.get("/health")
def health():
    return {"status": "ok"}

@app.post("/login")
def login():
    name = request.json.get("user", "")
    row = None
    conn = sqlite3.connect("docs.db")
    row = conn.execute("SELECT id FROM users WHERE name = ?", (name,)).fetchone()
    conn.close()
    if not row:
        return jsonify({"error": "unknown user"}), 401
    resp = make_response({"user": name, "id": row[0]})
    resp.set_cookie("uid", str(row[0]))
    return resp

@app.get("/documents/<int:doc_id>")
def documents(doc_id):
    uid = request.cookies.get("uid")
    if not uid:
        return jsonify({"error": "login required"}), 401
    conn = sqlite3.connect("docs.db")
    row = conn.execute(
        "SELECT title, body FROM docs WHERE id = ?", (doc_id,)
    ).fetchone()
    conn.close()
    if not row:
        return jsonify({"error": "not found"}), 404
    return jsonify({"title": row[0], "body": row[1]})

@app.get("/admin")
def admin():
    return jsonify({"secret": "dummy admin value"})
```

The `/documents/<int:doc_id>` route checks only that a cookie exists. It never compares the cookie to the document owner. Any logged-in user can read any document by changing the number. This is the IDOR flaw. The `/admin` route has no check at all. That is a function-level authorization flaw.

The secure replacement follows. Replace the two routes with these versions.

```python
@app.get("/documents/<int:doc_id>")
def documents(doc_id):
    uid = request.cookies.get("uid")
    if not uid or not uid.isdigit():
        return jsonify({"error": "login required"}), 401
    conn = sqlite3.connect("docs.db")
    row = conn.execute(
        "SELECT title, body FROM docs WHERE id = ? AND owner_id = ?",
        (doc_id, int(uid))
    ).fetchone()
    conn.close()
    if not row:
        return jsonify({"error": "not found"}), 404
    return jsonify({"title": row[0], "body": row[1]})

@app.get("/admin")
def admin():
    uid = request.cookies.get("uid")
    if not uid or not uid.isdigit():
        return jsonify({"error": "login required"}), 401
    conn = sqlite3.connect("docs.db")
    row = conn.execute("SELECT role FROM users WHERE id = ?", (int(uid),)).fetchone()
    conn.close()
    if not row or row[0] != "admin":
        return jsonify({"error": "forbidden"}), 403
    return jsonify({"secret": "dummy admin value"})
```

The document query now includes `owner_id = ?`. The owner must match the session user. A request for another user's document matches no row and returns 404. Returning 404 instead of 403 avoids confirming that the identifier exists. That choice reduces information disclosure. The admin route reads the role from the database for the session user. It returns 403 when the role is not `admin`. This is a function-level check. Both checks run on the server. A hidden button in the client would not protect either route.

The test commands follow. Log in as `alice` and save cookies.

```bash
curl -s -c alice.cookie -H "Content-Type: application/json" \
  -d '{"user":"alice"}' http://127.0.0.1:5000/login
```

The `-c` flag writes cookies to a file. The `-d` flag sends a JSON body. The header declares the body type. Confirm the response shows user `alice` and id 1.

Request `alice`'s document.

```bash
curl -s -b alice.cookie http://127.0.0.1:5000/documents/1
```

The `-b` flag sends the saved cookie. The response shows `Alice note`.

Request `bob`'s document with `alice`'s cookie.

```bash
curl -s -w "\n%{http_code}\n" -b alice.cookie http://127.0.0.1:5000/documents/2
```

Before the fix, the response shows `Bob note` with status 200. After the fix, the response is a not-found error with status 404.

Request the admin route as `alice`.

```bash
curl -s -w "\n%{http_code}\n" -b alice.cookie http://127.0.0.1:5000/admin
```

Before the fix, status 200 reveals the dummy secret. After the fix, status 403 denies access.

Log in as `admin` and confirm allowed access after the fix.

```bash
curl -s -c admin.cookie -H "Content-Type: application/json" \
  -d '{"user":"admin"}' http://127.0.0.1:5000/login
curl -s -w "\n%{http_code}\n" -b admin.cookie http://127.0.0.1:5000/admin
```

Expected status is 200 with the dummy secret.

## Expected Output

The following output is illustrative. It was not captured from a live run.

Login as alice:

```json
{"id": 1, "user": "alice"}
```

Own document before and after the fix:

```json
{"body": "dummy body one", "title": "Alice note"}
```

Other user's document before the fix:

```json
{"body": "dummy body two", "title": "Bob note"}
200
```

Other user's document after the fix:

```json
{"error": "not found"}
404
```

Admin route as alice before the fix:

```json
{"secret": "dummy admin value"}
200
```

Admin route as alice after the fix:

```json
{"error": "forbidden"}
403
```

Admin route as the admin user after the fix:

```json
{"secret": "dummy admin value"}
200
```

## Technical Explanation

Authentication and authorization are different jobs. Authentication verifies identity. It answers "who are you?" Authorization verifies permission. It answers "may you do this?" A user can be authenticated and still be denied. This lab uses a simple cookie with a user identifier. Real systems use signed session cookies or server-side session records. See [[Secure-Session-Code-Lab]] for that topic.

An insecure direct object reference happens when an application exposes an internal identifier and trusts the request that names it. The identifier might be a number, a UUID, or a filename. The flaw is not the identifier itself. The flaw is the missing check that the caller is allowed to use it. Changing `documents/1` to `documents/2` is the simplest probe. A tester does not need clever tools. They need two accounts and curiosity.

Broken object level authorization is the API-focused name. The OWASP API Security Top 10 2023 calls it API1 BOLA and ranks it first. The web name and the API name describe the same root cause. In this lab, the identifier is in the URL path. In other APIs it may be in a JSON body, a query parameter, or a nested object. Every place needs the same check.

Horizontal escalation means reaching another user at the same privilege level. Alice reading Bob's note is horizontal escalation. Vertical escalation means reaching a higher privilege level. A normal user reaching the admin route is vertical escalation. Both appear in this lab. Both need server-side checks.

The safest pattern is to scope the query by the authenticated subject. The query includes both the object identifier and the owner identifier. If the pair does not match, no row is returned. This is better than fetching the row and checking afterward in two ways. First, the database never exposes the row to application code. Second, the check cannot be forgotten in a branch, because it is part of the query.

Returning 404 for a denied object is a useful choice. A 403 response confirms that the object exists. That confirmation is information disclosure. A 404 response looks the same as a missing object. Some systems still use 403 for clarity. The right choice depends on policy. This lab uses 404 for objects and 403 for functions.

Function-level authorization checks the action, not the object. The admin route has no identifier. It still needs a role check. A common failure is assuming that a hidden link protects a route. Clients can be modified. An attacker sends the request directly. Every privileged route must check the role on the server.

Deny by default is the guiding principle. A route should deny access unless a rule explicitly grants it. Framework decorators that list allowed roles help. They still need correct configuration. Centralized policy code reduces the chance that one route forgets a check.

Client-side checks are useful for user experience but worthless as security. Hiding a button does not stop a crafted request. JavaScript can be edited in the browser. The server is the only place that can enforce a rule that matters.

In OWASP Top 10 2025, this flaw is A01 Broken Access Control. That category also holds other issues. Server-side request forgery moved into A01 in 2025. Readers who learned A01:2021 recognize the name. The category kept first place in 2025.

Centralized policy code reduces omissions. A decorator or middleware that checks a role on every request is harder to forget than a check written inside each handler. Frameworks support this pattern. Django has permission decorators. Express has middleware. FastAPI has dependencies. Use the mechanism your framework already provides instead of inventing a new one.

Deny by default is the matching principle. A route should return a denial unless a rule grants access. Allow-by-default designs fail when a new route is added and nobody updates the policy. Test the negative case for every route. Send a request from an account that should be denied. A test suite that checks only allowed access will miss missing checks.

## Security Analysis

The threat model has an authenticated but unprivileged user. That user controls identifier values and can call any route directly. The assets are other users' documents and the admin function.

The attack surface is every route that accepts an identifier and every route that performs a privileged action. This lab has one of each.

The root cause of the found issue is a missing authority check. Authentication was present. Authorization was absent. The prerequisite for exploitation is a valid session. The mechanism is identifier manipulation. The impact in this lab is disclosure of one dummy note and one dummy secret. In a real system the impact could be mass data theft or administrative takeover.

Detection starts with two accounts. Log in as the first account. Record an identifier that belongs to the second account. Request it. If the response reveals data, authorization is missing. Repeat for each privileged route. Automated scanners do this poorly because they need two sessions and an understanding of ownership. Manual testing is often required.

Prevention uses server-side checks on every request. Scope object queries by owner. Check roles before privileged functions. Deny by default. Centralize the policy to reduce omissions. Add tests that use two accounts and assert denial.

Mitigation after discovery follows a clear order. Add the owner filter to the query. Add the role check to the route. Return generic errors. Add regression tests for both accounts. Deploy. Re-run the forged requests. Review other routes that use identifiers.

Limitations matter. This lab uses a cookie with a plain user id. That cookie is forgeable. In a real system an attacker could change the cookie and become any user. This lab keeps it simple so authorization is the only lesson. A production system needs signed or opaque sessions. That topic is covered in [[Secure-Session-Code-Lab]].

Residual risk remains. A new route may forget the check. A query may be refactored and lose the owner filter. Continuous testing and code review catch these changes. Logging denied access attempts helps detection.

## Verification

Perform these checks before finishing.

1. Log in as `alice`. Request document 1. Confirm status 200 and Alice's note.
2. Request document 2 with Alice's cookie. Confirm status 404 after the fix.
3. Log in as `bob`. Request document 2. Confirm status 200 and Bob's note.
4. Log in as `bob`. Request document 1. Confirm status 404.
5. Request `/admin` as `alice` and `bob`. Confirm status 403.
6. Request `/admin` as `admin`. Confirm status 200.
7. Request `/documents/1` with no cookie. Confirm status 401.
8. Send a non-numeric cookie value. Confirm status 401. This proves the digit check works.

Record results in a matrix with rows for accounts and columns for routes. Mark each cell pass or fail.

> [!note]+ Evidence quality
>
> Output shown above is illustrative and was not captured from a live run. Record your own observed status codes and label them as captured.

## Troubleshooting

Problem: The forged request still returns 200 after the fix.
Solution: Flask may cache the old module. Stop and remove the container, rebuild the image, and start a fresh container. Confirm the new route code is in the image.

Problem: Every request returns 401.
Solution: Confirm the cookie name matches the code. Use `curl -v` to inspect request and response headers. Confirm the login response sets a cookie.

Problem: The admin check returns 403 for the admin user.
Solution: Confirm the `role` value in the database is exactly `admin`. Check the login cookie id for the admin user. Confirm the role query uses that id.

Problem: Status codes differ from the examples.
Solution: Record what you actually see. The lesson is the difference between allowed and denied, not the exact number. Explain why your framework chose that code.

## Cleanup

Run these commands when the lab is complete.

```bash
docker stop authz-lab
docker rm authz-lab
docker rmi sec-authz-lab
rm -f alice.cookie admin.cookie
rm -rf ~/labs/authorization
```

These commands stop and remove the container and image, delete saved cookies, and remove the working directory. Revert the virtual machine snapshot if you used one. Confirm no lab container remains.

## Review Questions

1. What is the difference between authentication and authorization?
2. What is an IDOR, and why does changing an identifier expose data?
3. What is BOLA, and which 2023 API category names it?
4. Give one example of horizontal escalation and one of vertical escalation in this lab.
5. Why is scoping the query by owner safer than checking after the fetch?
6. Why return 404 instead of 403 for a denied object?
7. Why can a hidden button never protect a route?
8. Which OWASP Top 10 2025 category covers this flaw?

## References

- [OWASP Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023: API1 BOLA](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — OWASP. Accessed 2026-11-26.
- [OWASP Insecure Direct Object Reference Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Flask Documentation: Cookies](https://flask.palletsprojects.com/en/stable/api/#flask.Response.set_cookie) — Pallets Projects. Accessed 2026-11-26.
- [Python sqlite3 Documentation](https://docs.python.org/3/library/sqlite3.html) — Python Software Foundation. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Access control](https://portswigger.net/web-security/access-control) — PortSwigger. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics, Status Codes](https://www.rfc-editor.org/rfc/rfc9110) — IETF. Accessed 2026-11-26.
