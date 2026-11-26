---
title: BOLA Lab
aliases:
  - Broken Object Level Authorization Lab
  - Insecure Direct Object Reference API Lab
tags:
  - web-security
  - api-security
  - access-control
  - lab
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# BOLA Lab

> [!info]+ Key idea
>
> Broken Object Level Authorization happens when an API checks that you are logged in but forgets to check that the record belongs to you. Changing one number in a URL can then expose another user's data. This lab shows the flaw and its fix using two local tenants and dummy records.

Broken Object Level Authorization, often shortened to BOLA, is the number one category in the OWASP API Security Top 10 2023. The older web term for the same pattern is Insecure Direct Object Reference, or IDOR. In both cases the server accepts an object identifier from the client and looks up the object without confirming that the caller owns it. Read [[BOLA-Web]] and [[IDOR]] for the background, and [[API1-2023-Broken-Object-Level-Authorization]] for the category definition.

## Title

BOLA Lab: demonstrating and fixing broken object-level authorization across two local tenants.

## Objective

You will create an API with two tenants, each holding private documents. You will change a document identifier in a request to read the other tenant's document, then add an ownership check that blocks the access. You will finish with a repeatable test that fails when the check is removed.

## Difficulty

Intermediate. You should be comfortable with Python functions and with reading JSON. The lab uses only a small amount of code.

## Learning Outcomes

After this lab you can:

1. Define BOLA and explain why it ranks first in the API Security Top 10 2023.
2. Distinguish object-level authorization from function-level authorization.
3. Explain why sequential numeric identifiers make enumeration easy but are not the root cause.
4. Add an owner predicate to a database query.
5. Use an opaque identifier as a defence in depth measure.
6. Test a list endpoint and a batch endpoint for the same flaw.
7. Explain why a 404 response can be safer than a 403 response.
8. Write a regression test that asserts denial.

## Prerequisites

- The virtual environment from [[Secure-REST-API-Lab]] with FastAPI and uvicorn.
- `httpx` installed for tests.
- A basic understanding of SQL `WHERE` clauses.
- A local machine with ports 8200 and 8201 free.
- Reading of [[API-Object-Level-Authorization]] is helpful.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Runs the API and tests |
| FastAPI and uvicorn | Serve the local endpoints |
| sqlite3 | Holds two tenants' dummy documents |
| `curl` | Sends manual probes |
| `httpx` | Runs automated assertions |
| `uuid` module | Generates opaque identifiers for the hardened version |

The `uuid` module is part of the Python standard library. A universally unique identifier (UUID) is a 128-bit value that is impractical to guess. It is a defence in depth measure, not a substitute for authorization.

## Software Versions

- Python 3.11.8 or newer.
- FastAPI 0.110 or newer.
- uvicorn 0.27 or newer.
- httpx 0.27 or newer.
- SQLite 3.40 or newer.

## Lab Architecture

Two tenants, North and South, each own one document. The API exposes a read-by-identifier route and a list route. In the vulnerable version the database query filters only on the document identifier. In the secure version it also filters on the tenant from the token.

```mermaid
flowchart LR
  N["Tenant North token"] --> R["GET /doc/2"]
  R --> V{"Vulnerable: id only"}
  V --> S["South document returned"]
  R --> W["Secure: id plus tenant"]
  W --> D["Deny with 404"]
```

The diagram shows the same request reaching two different query designs. The vulnerable path ignores who is asking. The secure path includes the tenant in the lookup, so a foreign record cannot match.

## Environment Setup

Create the tenant database.

```python
# seed_bola.py - two tenants and two dummy documents
import sqlite3

conn = sqlite3.connect("bola.db")
conn.execute("DROP TABLE IF EXISTS documents")
conn.execute("CREATE TABLE documents (id INTEGER PRIMARY KEY, tenant TEXT, title TEXT, body TEXT)")
conn.executemany(
    "INSERT INTO documents VALUES (?, ?, ?, ?)",
    [
        (1, "north", "North planning note", "dummy north content"),
        (2, "south", "South planning note", "dummy south content"),
    ],
)
conn.commit()
conn.close()
print("Seeded bola.db with two tenant documents")
```

Tenant names are dummy labels. The content is a dummy string with no real data. Run `python3 seed_bola.py`; it prints the seed message.

## Safety Requirements

> [!warning+] Stay on loopback
>
> Bind both servers to `127.0.0.1`. Do not attempt this identifier change against any service you do not own. Tenant names and documents are fictional.

- Use dummy documents only.
- Keep the service on loopback and stop it after the lab.
- Do not reuse the tokens or identifiers in another environment.
- Snapshot your VM before starting if you use one.

## Step-by-Step Procedure

1. Seed the database.
2. Start the vulnerable service on port 8200.
3. Authenticate as North and request document 2, which belongs to South. Record the status and body.
4. Start the secure service on port 8201 and repeat. Record the status.
5. Repeat the probe against the list route.
6. Add a regression test and run it.

The key observation is that a valid token for North should never return South's document.

## Commands and Code

The vulnerable service filters only on the identifier.

```python
# vulnerable_bola.py - missing tenant predicate
from fastapi import FastAPI, Header
from typing import Optional
import sqlite3

app = FastAPI()

@app.get("/doc/{doc_id}")
def read_doc(doc_id: int, x_tenant: Optional[str] = Header(default=None)):
    conn = sqlite3.connect("bola.db")
    row = conn.execute(
        "SELECT title, body FROM documents WHERE id = ?", (doc_id,)
    ).fetchone()
    conn.close()
    if row is None:
        return {"error": "not found"}
    return {"tenant_header": x_tenant, "title": row[0], "body": row[1]}

@app.get("/docs")
def list_docs(x_tenant: Optional[str] = Header(default=None)):
    conn = sqlite3.connect("bola.db")
    rows = conn.execute("SELECT id, title FROM documents").fetchall()
    conn.close()
    return {"tenant_header": x_tenant, "docs": rows}
```

The header `X-Tenant` simulates an identity. In a real API the tenant would come from a verified token, not a plain header. Flaw 1 is the `WHERE id = ?` clause with no tenant condition. Flaw 2 is the list route returning every row regardless of the caller.

The secure version treats the tenant as authoritative.

```python
# secure_bola.py - tenant scoped queries and opaque identifiers
from fastapi import FastAPI, Header, HTTPException
from typing import Optional
import sqlite3, uuid

app = FastAPI()

# Map a verified subject to a tenant. In production this comes from the token claims.
SUBJECTS = {"north-token": "north", "south-token": "south"}

def tenant_for(authorization: Optional[str]) -> str:
    if not authorization or not authorization.startswith("Bearer "):
        raise HTTPException(status_code=401, detail="Missing token")
    subject = authorization.split(" ", 1)[1]
    tenant = SUBJECTS.get(subject)
    if tenant is None:
        raise HTTPException(status_code=401, detail="Invalid token")
    return tenant

@app.get("/doc/{doc_id}")
def read_doc(doc_id: int, authorization: Optional[str] = Header(default=None)):
    tenant = tenant_for(authorization)
    conn = sqlite3.connect("bola.db")
    # FIX: the tenant condition is part of the lookup, not a later check
    row = conn.execute(
        "SELECT title, body FROM documents WHERE id = ? AND tenant = ?",
        (doc_id, tenant),
    ).fetchone()
    conn.close()
    if row is None:
        # FIX: same response for missing and forbidden objects
        raise HTTPException(status_code=404, detail="Document not found")
    return {"title": row[0], "body": row[1]}

@app.get("/docs")
def list_docs(authorization: Optional[str] = Header(default=None)):
    tenant = tenant_for(authorization)
    conn = sqlite3.connect("bola.db")
    rows = conn.execute(
        "SELECT id, title FROM documents WHERE tenant = ?", (tenant,)
    ).fetchall()
    conn.close()
    return {"docs": rows}

@app.post("/doc")
def create_doc(title: str, body: str, authorization: Optional[str] = Header(default=None)):
    tenant = tenant_for(authorization)
    # Defence in depth: an opaque identifier replaces a sequential integer
    public_id = str(uuid.uuid4())
    conn = sqlite3.connect("bola.db")
    conn.execute(
        "INSERT INTO documents (id, tenant, title, body) VALUES (?, ?, ?, ?)",
        (abs(hash(public_id)) % 1000000, tenant, title, body),
    )
    conn.commit()
    conn.close()
    return {"public_id": public_id}
```

The secure query puts `AND tenant = ?` in the same `WHERE` clause. That structure means a foreign record never enters the result set, so there is no moment where the code holds data it should not return. The list route uses the same tenant filter. The create route shows an opaque identifier, but note the important caveat: the numeric database key is still generated here for the dummy schema. An opaque identifier only raises the cost of guessing; it never replaces the ownership check.

Start the services.

```bash
uvicorn vulnerable_bola:app --host 127.0.0.1 --port 8200
uvicorn secure_bola:app --host 127.0.0.1 --port 8201
```

Probe both.

```bash
# Vulnerable: North header asks for South's document 2
curl -s -H "X-Tenant: north" http://127.0.0.1:8200/doc/2

# Secure: North token asks for South's document 2
curl -s -i -H "Authorization: Bearer north-token" http://127.0.0.1:8201/doc/2

# Secure: North lists documents
curl -s -H "Authorization: Bearer north-token" http://127.0.0.1:8201/docs
```

## Expected Output

The output below is illustrative, not captured from a graded run.

The vulnerable call returns status 200 and South's data even though the header says North.

```json
{"tenant_header":"north","title":"South planning note","body":"dummy south content"}
```

The secure call returns status 404.

```json
{"detail":"Document not found"}
```

The secure list returns only North's document.

```json
{"docs":[[1,"North planning note"]]}
```

## Technical Explanation

BOLA is a failure of object-level authorization. The server authenticates the caller and then uses a client-supplied identifier to fetch a record. If the query does not include the caller's scope, the record is returned. Sequential integers such as 1 and 2 make the flaw easy to find because an attacker can increment a number. However, the root cause is the missing check, not the numbering. Switching to UUIDs hides the flaw temporarily but does not fix it.

The secure design uses a scoped query. The tenant value comes from a verified token, not from a client header. This distinction is vital. A header like `X-Tenant: north` is just a claim the client makes. A signed token claim is a value the server can trust because it verified the signature. In this lab the token map is a simplified stand-in for real verification.

Using 404 for both missing and forbidden objects avoids an existence oracle. An oracle is any response difference that lets an attacker infer hidden state. If a forbidden object returned 403 and a missing object returned 404, the attacker could enumerate which identifiers exist even while being denied access. A uniform 404 removes that signal.

Batch and list endpoints need the same check. A list route that filters on nothing leaks the whole table. A batch route that accepts a list of identifiers can be abused to request many foreign objects in one call. The same tenant predicate must appear in every query.

It helps to place BOLA on the horizontal and vertical escalation scale. Horizontal escalation means staying at the same role but moving to another user's data, which is exactly what the North to South probe does. Vertical escalation means moving to a higher privilege, such as a normal user calling an admin function. Some BOLA flaws become vertical when the object itself carries power, for example an invoice that can be paid or a task that can be approved. The fix is the same in both cases: decide whether this caller may act on this object.

A common misconception is that an unguessable identifier solves the problem. It does raise the cost of a blind scan. It does not stop an attacker who learns an identifier from a shared link, a log, an error message, or another endpoint. Identifiers also leak through referrer headers and client-side code. Treat the identifier as public and the authorization decision as the only reliable boundary.

Multi-tenant systems add another consideration. A tenant is an organization or account group whose data must stay separate from other tenants. Separation must hold in every query, in background jobs, in exports, and in search indexes. A search index that ignores tenant scope can return another tenant's document even when the main database query is correct. The rule is to carry the tenant context through every layer that can touch data.

## Security Analysis

The threat actor is an authenticated but unprivileged user. The prerequisites are a valid token and the ability to change a request parameter. No special tools are needed. The mechanism is a direct object reference the server fails to scope.

The impact in a real system is cross-tenant data disclosure. That can include personal records, invoices, or support tickets. In this lab the only data is dummy text, so the impact is conceptual.

Detection combines code review and active testing. Search for queries that use a client identifier without a tenant or owner condition. Then log in as two accounts and try to cross-read. Automated tools can help, but they cannot understand which field represents ownership in your model.

Prevention requires a policy that every object access is scoped. A useful pattern is to build the scope into a data access layer so handlers cannot query unscoped. Another is to write unit tests that assert denial for a foreign identifier. Property-level authorization, where some fields of an object are forbidden, is a separate control described in [[API3-2023-Broken-Object-Property-Level-Authorization]].

Limitations: the token map here is not production authentication. Real systems should use a verified JWT or an opaque session token, as covered in [[Bearer-Tokens]].

## Verification

Use a script that asserts denial for both routes.

```python
# verify_bola.py - proves the scoped queries hold
import httpx

base = "http://127.0.0.1:8201"
north = {"Authorization": "Bearer north-token"}
south = {"Authorization": "Bearer south-token"}

assert httpx.get(f"{base}/doc/2", headers=north).status_code == 404
assert httpx.get(f"{base}/doc/1", headers=north).status_code == 200
assert httpx.get(f"{base}/doc/1", headers=south).status_code == 404
docs = httpx.get(f"{base}/docs", headers=north).json()["docs"]
assert len(docs) == 1 and docs[0][1] == "North planning note"
print("All BOLA assertions passed")
```

Run `python3 verify_bola.py`. The expected line is `All BOLA assertions passed`. If it fails, inspect the query in `secure_bola.py` and confirm the `tenant` condition is present.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| 401 instead of 404 | Token string not in the `SUBJECTS` map | Use `north-token` or `south-token` exactly |
| 200 with wrong document | Running the vulnerable service on port 8201 | Check which file uvicorn loaded |
| 500 on request | `bola.db` missing | Run `python3 seed_bola.py` |
| List returns two rows | Tenant filter omitted | Add `WHERE tenant = ?` |
| New document has duplicate key | Dummy hash collision | Increase the modulus or add an auto-increment column |

## Cleanup

Stop both servers with Ctrl+C. Deactivate the virtual environment. Remove `bola.db` with `rm -f bola.db` or `del bola.db` on Windows. Restore your VM snapshot if you used one.

## Review Questions

1. What does BOLA stand for, and which API Security Top 10 2023 category is it?
2. Why are sequential identifiers not the root cause of BOLA?
3. Why does the secure version return 404 rather than 403?
4. Why is a signed token claim more trustworthy than a plain request header?
5. What is an existence oracle?
6. Why must list and batch endpoints receive the same check as single-object routes?
7. What is the difference between object-level and property-level authorization?

## References

- [OWASP API Security Top 10 2023: API1 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — OWASP. 2023 edition. Accessed 2026-11-26.
- [OWASP API Security Project](https://owasp.org/API-Security/) — OWASP. Accessed 2026-11-26.
- [OWASP IDOR Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [FastAPI Documentation: Header Parameters](https://fastapi.tiangolo.com/tutorial/header-params/) — FastAPI project. Accessed 2026-11-26.
- [Python uuid Documentation](https://docs.python.org/3/library/uuid.html) — Python Software Foundation. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics, Status Codes](https://www.rfc-editor.org/rfc/rfc9110) — IETF. Accessed 2026-11-26.
