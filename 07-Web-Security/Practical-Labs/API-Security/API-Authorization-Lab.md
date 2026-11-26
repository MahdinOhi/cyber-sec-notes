---
title: API Authorization Lab
aliases:
  - REST Authorization Laboratory
  - Function and Object Authorization Lab
tags:
  - web-security
  - api-security
  - authorization
  - lab
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Authorization Lab

> [!info]+ Key idea
>
> Authentication answers who you are. Authorization answers what you may do. An API can authenticate every caller perfectly and still leak data if it forgets to check permission on each object and each function. This lab makes you prove both checks on a local service.

Authorization is the process of deciding whether an authenticated caller may perform a specific action on a specific resource. It is one of the most common failure points in Application Programming Interfaces (APIs). This lab runs entirely on your own machine with dummy users and dummy records. Read [[REST-API-Authorization]], [[API-Function-Level-Authorization]], and [[API-Object-Level-Authorization]] first.

## Title

API Authorization Lab: enforcing function-level and object-level authorization in a local REST service.

## Objective

You will build a small API with two roles and two users, find authorization gaps in a vulnerable version, then enforce checks in a secure version. You will prove that a normal user cannot call an administrator function and cannot read another user's record.

## Difficulty

Intermediate. You need the basics of HTTP and a little Python. The lab explains JavaScript Object Notation (JSON) Web Tokens (JWT) as it goes, but reading [[JWT-Verification]] beforehand helps.

## Learning Outcomes

After this lab you can:

1. State the difference between authentication and authorization in one sentence each.
2. Explain broken function-level authorization and broken object-level authorization.
3. Read claims from a signed token and use them in a decision.
4. Deny a function call based on a role claim.
5. Deny an object read based on an owner claim.
6. Apply checks centrally with a dependency instead of repeating them in every handler.
7. Test authorization with two different caller identities.
8. Map each flaw to the correct OWASP API Security Top 10 2023 category.

## Prerequisites

- Python 3.11 or newer with a virtual environment.
- FastAPI, uvicorn, and `httpx` installed.
- A terminal and a browser.
- Completion of [[Secure-REST-API-Lab]] or equivalent familiarity with FastAPI.
- A machine you own, with the service bound to `127.0.0.1`.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Runs the local API and test script |
| FastAPI | Declares routes and dependencies |
| PyJWT | Creates and verifies local signed tokens |
| `httpx` or `curl` | Sends requests with different tokens |
| sqlite3 | Stores dummy users and dummy notes |

PyJWT is a trusted library for creating and checking JWTs. Never write your own token signing code. A JWT is a compact, signed statement of claims that a client can present to a server.

## Software Versions

- Python 3.11.8 or newer.
- FastAPI 0.110 or newer.
- PyJWT 2.8 or newer.
- sqlite3 3.40 or newer.
- curl 8.5 or newer.

Check with `pip list` inside the virtual environment. Pin these in a `requirements.txt` file if you want repeatable results.

## Lab Architecture

Two identities exist. Alice has the role `user`. Bob has the role `admin`. Each user owns a private note. The API exposes a normal read route and an administrative listing route. A dependency reads the token and decides whether the call continues.

```mermaid
flowchart TD
  A["Client sends request with token"] --> B["Auth dependency verifies signature"]
  B --> C{"Role check passes"}
  C -- no --> D["Return 403 Forbidden"]
  C -- yes --> E{"Owner check passes"}
  E -- no --> D
  E -- yes --> F["Return requested note"]
```

The diagram shows two gates. The first gate checks the function: may this role call this route. The second gate checks the object: does this record belong to the caller. Both gates must pass. A service that only has the first gate still leaks data between users.

## Environment Setup

1. Enter your lab folder and activate the virtual environment from the previous lab.

```bash
cd ~/websec-lab/rest-api
source .venv/bin/activate
pip install "pyjwt>=2.8" "httpx>=0.27"
```

2. Seed the database with two users and two private notes.

```python
# seed_authz.py - dummy identities and notes for the local lab
import sqlite3

conn = sqlite3.connect("authz.db")
conn.execute("DROP TABLE IF EXISTS users")
conn.execute("DROP TABLE IF EXISTS notes")
conn.execute("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT, role TEXT, secret TEXT)")
conn.execute("CREATE TABLE notes (id INTEGER PRIMARY KEY, owner_id INTEGER, body TEXT)")
conn.executemany(
    "INSERT INTO users VALUES (?, ?, ?, ?)",
    [(1, "Alice", "user", "dummy-alice-secret"),
     (2, "Bob", "admin", "dummy-bob-secret")],
)
conn.executemany(
    "INSERT INTO notes VALUES (?, ?, ?)",
    [(10, 1, "Alice private note"),
     (11, 2, "Bob private note")],
)
conn.commit()
conn.close()
print("Seeded authz.db")
```

The `secret` field is a dummy string used only to sign local tokens. In a real system the signing key lives in a secrets manager, never in a database row. Running the script prints `Seeded authz.db`.

## Safety Requirements

> [!warning]+ Authorized lab only
>
> Every identity here is fictional. Never test these tokens or requests against a real service. The signing key is a dummy value and must not be reused.

- Bind all servers to `127.0.0.1`.
- Use only dummy names, dummy notes, and a dummy signing key.
- Do not copy tokens from this lab into another environment.
- Snapshot the VM before starting if you use one.
- Stop servers after the lab.

## Step-by-Step Procedure

1. Write the vulnerable service with no role check and no owner check.
2. Obtain a token for Alice and a token for Bob from the local token route.
3. Use Alice's token to call the admin route and to read Bob's note.
4. Write the secure service with two checks.
5. Repeat the same two calls and confirm both are denied.

Record the status codes. A 200 where you expected a 403 is the evidence of a flaw.

## Commands and Code

The vulnerable version omits both checks.

```python
# vulnerable_authz.py - intentionally missing authorization checks
from fastapi import FastAPI, Request
import jwt, sqlite3, time

app = FastAPI()
KEY = "dummy-lab-signing-key"

def make_token(user_id, role):
    return jwt.encode({"sub": str(user_id), "role": role, "exp": time.time() + 600}, KEY, algorithm="HS256")

@app.get("/token/{user_id}")
def token(user_id: int):
    role = "admin" if user_id == 2 else "user"
    return {"token": make_token(user_id, role)}

@app.get("/admin/notes")
def admin_notes(request: Request):
    # FLAW 1: no role check at all
    conn = sqlite3.connect("authz.db")
    rows = conn.execute("SELECT * FROM notes").fetchall()
    conn.close()
    return {"notes": rows}

@app.get("/note/{note_id}")
def read_note(note_id: int):
    # FLAW 2: no owner check at all
    conn = sqlite3.connect("authz.db")
    row = conn.execute("SELECT * FROM notes WHERE id = ?", (note_id,)).fetchone()
    conn.close()
    return {"note": row}
```

Flaw 1 lets any caller list all notes because the handler never inspects the role. Flaw 2 lets any caller read any note because the handler never compares the note owner with the caller. Note that the token is created locally and signed with a symmetric key. Symmetric means the same key signs and verifies.

The secure version adds a dependency and an owner check.

```python
# secure_authz.py - authorization enforced at both gates
from fastapi import FastAPI, Depends, HTTPException, Header
from typing import Optional
import jwt, sqlite3, time

app = FastAPI()
KEY = "dummy-lab-signing-key"

def make_token(user_id, role):
    return jwt.encode({"sub": str(user_id), "role": role, "exp": time.time() + 600}, KEY, algorithm="HS256")

def current_user(authorization: Optional[str] = Header(default=None)):
    # FIX 1: one central place verifies the token
    if not authorization or not authorization.startswith("Bearer "):
        raise HTTPException(status_code=401, detail="Missing token")
    token = authorization.split(" ", 1)[1]
    try:
        claims = jwt.decode(token, KEY, algorithms=["HS256"])
    except jwt.PyJWTError:
        raise HTTPException(status_code=401, detail="Invalid token")
    return claims

def require_admin(claims=Depends(current_user)):
    # FIX 2: function-level authorization
    if claims.get("role") != "admin":
        raise HTTPException(status_code=403, detail="Admin role required")
    return claims

@app.get("/token/{user_id}")
def token(user_id: int):
    role = "admin" if user_id == 2 else "user"
    return {"token": make_token(user_id, role)}

@app.get("/admin/notes")
def admin_notes(claims=Depends(require_admin)):
    conn = sqlite3.connect("authz.db")
    rows = conn.execute("SELECT body FROM notes").fetchall()
    conn.close()
    return {"notes": rows}

@app.get("/note/{note_id}")
def read_note(note_id: int, claims=Depends(current_user)):
    # FIX 3: object-level authorization compares owner to caller
    conn = sqlite3.connect("authz.db")
    row = conn.execute(
        "SELECT body FROM notes WHERE id = ? AND owner_id = ?",
        (note_id, int(claims["sub"])),
    ).fetchone()
    conn.close()
    if row is None:
        raise HTTPException(status_code=404, detail="Note not found")
    return {"note": row}
```

The `Depends` mechanism is FastAPI's dependency injection. It runs the named function before the handler and passes the result in. Centralising verification here means you cannot forget it in a new route. The admin dependency adds a role check. The note handler adds the owner condition directly into the Structured Query Language (SQL) query, so a record owned by someone else is invisible.

Returning 404 instead of 403 for a foreign object is a deliberate choice. It avoids telling the caller that the object exists. This is called avoiding an existence oracle.

Start both services.

```bash
uvicorn vulnerable_authz:app --host 127.0.0.1 --port 8100
uvicorn secure_authz:app --host 127.0.0.1 --port 8101
```

Send the same probe sequence to each.

```bash
ALICE=$(curl -s http://127.0.0.1:8101/token/1 | python3 -c 'import sys,json;print(json.load(sys.stdin)["token"])')
BOB=$(curl -s http://127.0.0.1:8101/token/2 | python3 -c 'import sys,json;print(json.load(sys.stdin)["token"])')

# Alice calls the admin route
curl -s -o /dev/null -w "%{http_code}\n" -H "Authorization: Bearer $ALICE" http://127.0.0.1:8101/admin/notes

# Alice reads Bob's note number 11
curl -s -o /dev/null -w "%{http_code}\n" -H "Authorization: Bearer $ALICE" http://127.0.0.1:8101/note/11

# Bob reads his own note
curl -s -H "Authorization: Bearer $BOB" http://127.0.0.1:8101/note/11
```

The `-w "%{http_code}\n"` option prints only the status code. The `-o /dev/null` option discards the body. On Windows use `-o NUL` instead of `/dev/null`.

## Expected Output

The following output is illustrative and shows the expected pattern.

Against the vulnerable service, Alice's admin call returns status 200 with both notes, and Alice's read of note 11 returns status 200 with Bob's private note.

```json
{"notes":[[10,"Alice private note"],[11,"Bob private note"]]}
```

Against the secure service, the same two calls return status 403 and 404.

```json
{"detail":"Admin role required"}
{"detail":"Note not found"}
```

Bob's own read returns status 200 with only his note body.

## Technical Explanation

Authentication establishes an identity. A client presents a token, and the server verifies the signature and expiry. In this lab the token has three claims: `sub` is the subject identifier, `role` is the role, and `exp` is the expiry time. A claim is a statement in a token. Verification means checking the signature with the known key and checking that the current time is before `exp`.

Authorization happens after authentication. There are two common axes. Function-level authorization asks whether the role may call this endpoint. In the lab the `/admin/notes` route is a privileged function. Object-level authorization asks whether the caller may touch this particular record. Reading note 11 is allowed only for its owner.

Broken Function Level Authorization is API5 in the OWASP API Security Top 10 2023. Broken Object Level Authorization is API1 and is the most widely exploited API flaw. Both appear in this lab. In the OWASP Top 10 2025 web list, access control failures sit under A01 Broken Access Control.

A dependency is the right place for a check that applies to many routes. If you copy a check into each handler, a future handler will eventually forget it. FastAPI dependencies run in order and can raise an exception that stops processing. The `HTTPException` carries a status code and a short detail.

Why return 404 for a foreign object? If you return 403, you confirm the object exists. An attacker can then enumerate object identifiers. A 404 for both missing and forbidden objects removes that signal. This is a trade-off: it costs a little diagnostic clarity for honest users but denies reconnaissance.

## Security Analysis

The root cause in both flaws is a missing decision, not a broken algorithm. The server trusts that a valid token grants access to everything. That assumption is wrong because a token proves identity, not permission.

The attack prerequisites are modest. The attacker needs a valid low-privilege token, which a normal user already has. The attacker then changes an identifier in the URL or calls a hidden administrative path. No special tooling is required. In a real service the impact is full data leakage across tenants and privilege escalation to administrative functions.

Detection has two parts. Code review looks for routes that accept an object identifier without an ownership predicate. Testing uses two accounts and compares what each can see. Automated scanners can find some cases, but object-level checks usually need a human who understands the data model.

Prevention is to define a policy and enforce it centrally. Use a role check for functions. Use an owner predicate in the query for objects. Write tests that assert denial, not only success. Treat every identifier from a client as untrusted.

Limitations: this lab does not cover property-level authorization, where a user may edit some fields of an object but not others. That topic is covered by API3:2023 and in [[API-Property-Level-Authorization]].

## Verification

1. Start the secure service and fetch Alice's and Bob's tokens.
2. Assert that Alice gets 403 on `/admin/notes`.
3. Assert that Alice gets 404 on `/note/11`.
4. Assert that Bob gets 200 on `/note/11`.

```python
# verify_authz.py - regression checks for authorization decisions
import httpx

base = "http://127.0.0.1:8101"

def tok(uid):
    return httpx.get(f"{base}/token/{uid}").json()["token"]

alice = {"Authorization": f"Bearer {tok(1)}"}
bob = {"Authorization": f"Bearer {tok(2)}"}

assert httpx.get(f"{base}/admin/notes", headers=alice).status_code == 403
assert httpx.get(f"{base}/note/11", headers=alice).status_code == 404
assert httpx.get(f"{base}/note/11", headers=bob).status_code == 200
assert httpx.get(f"{base}/note/10", headers=bob).status_code == 404
print("All authorization assertions passed")
```

Run `python3 verify_authz.py`. The expected line is `All authorization assertions passed`. The last assertion confirms that even an administrator cannot read another user's private note in this design, which is a deliberate tenant-isolation choice.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| 401 on every call | Missing or malformed `Authorization` header | Include the literal word `Bearer` and a space |
| 422 on token route | Path parameter not an integer | Use `/token/1`, not `/token/alice` |
| Token rejected as expired | More than 600 seconds passed | Fetch a fresh token |
| 500 on note route | `authz.db` missing | Run `python3 seed_authz.py` |
| `PyJWTError` on valid token | Key string differs between files | Use the same `KEY` value in both |

## Cleanup

Stop both uvicorn processes with Ctrl+C. Deactivate the environment with `deactivate`. Remove `authz.db` if you no longer need it with `rm -f authz.db` or `del authz.db` on Windows. Restore your VM snapshot if you used one.

## Review Questions

1. Give one sentence each for authentication and authorization.
2. Which API Security Top 10 2023 category is object-level authorization?
3. Why does the secure version return 404 instead of 403 for a foreign note?
4. What does the FastAPI `Depends` mechanism guarantee?
5. What is a claim in a JWT?
6. Why must the signing key not be stored in the users table?
7. Name one authorization decision this lab does not cover.

## References

- [OWASP API Security Top 10 2023: API1 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — OWASP. 2023 edition. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023: API5 Broken Function Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa5-broken-function-level-authorization/) — OWASP. 2023 edition. Accessed 2026-11-26.
- [OWASP Top 10 2025: A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. 2025 release. Accessed 2026-11-26.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [FastAPI Documentation: Dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/) — FastAPI project. Accessed 2026-11-26.
- [PyJWT Documentation](https://pyjwt.readthedocs.io/en/stable/) — PyJWT project. Accessed 2026-11-26.
- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-26.
