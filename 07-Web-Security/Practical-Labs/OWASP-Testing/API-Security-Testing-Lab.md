---
title: API Security Testing Lab
aliases:
  - API Security Testing Laboratory
  - API Top 10 2023 Test Plan Lab
tags:
  - web-security
  - owasp
  - api-security
  - testing
  - lab
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Security Testing Lab

> [!info]+ Key idea
>
> API security testing combines discovery, schema review, and targeted checks for object-level and function-level authorization. This lab applies that workflow to a local mock API with dummy tenants and produces findings mapped to the OWASP API Security Top 10 2023.

An API is an Application Programming Interface, a set of rules that lets programs talk. Testing an API differs from testing a web page because clients call endpoints directly and responses are often JSON. Read [[OWASP-API-Security-Top-10-2023-Overview]], [[API-Discovery]], and [[OpenAPI-Based-Testing]] first.

## Title

API Security Testing Lab: a repeatable discovery and test workflow against a local mock API.

## Objective

You will discover endpoints from a schema, test object-level and function-level authorization, check rate limits and mass assignment, and record findings against the verified API Security Top 10 2023 categories. You will then apply fixes and re-run the workflow.

## Difficulty

Intermediate. You need basic Python, HTTP, and JSON knowledge. The lab introduces the workflow step by step.

## Learning Outcomes

After this lab you can:

1. List the ten verified OWASP API Security Top 10 2023 categories.
2. Discover endpoints from an OpenAPI document.
3. Test object-level authorization with two tenants.
4. Test function-level authorization with two roles.
5. Detect mass assignment by sending unexpected fields.
6. Check whether a rate limit produces status 429.
7. Write a finding that maps to a 2023 API category.
8. Verify that fixes hold with the same test set.

## Prerequisites

- Python 3.11+ with FastAPI, uvicorn, and `httpx`.
- Completion of [[Secure-REST-API-Lab]] and [[BOLA-Lab]] is helpful.
- Basic understanding of bearer tokens.
- A local machine with port 9800 free.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Runs the local mock API |
| FastAPI | Generates a schema and serves routes |
| `httpx` | Runs the test workflow |
| `curl` | Inspects raw responses |
| Text editor | Records findings |

Bearer tokens are strings presented in an `Authorization` header. The API in this lab uses fixed dummy tokens for teaching.

## Software Versions

- Python 3.11.8 or newer.
- FastAPI 0.110 or newer.
- uvicorn 0.27 or newer.
- httpx 0.27 or newer.
- OWASP API Security Top 10 2023 edition.

State the API Top 10 edition in every report. The 2023 release is current and differs from the older 2019 list.

## Lab Architecture

One local API exposes tenants, invoices, an admin route, a login route, and a generated OpenAPI document. Two tenants and two roles are available. The vulnerable mode omits authorization and limits. The secure mode enforces them.

```mermaid
flowchart TD
  A["OpenAPI document"] --> B["Endpoint inventory"]
  B --> C["Authorization tests"]
  B --> D["Resource tests"]
  B --> E["Input tests"]
  C --> F["Findings mapped to API Top 10 2023"]
  D --> F
  E --> F
```

The diagram shows that discovery feeds the other test families. Without an inventory you will miss routes, especially administrative ones.

## Environment Setup

Activate the virtual environment.

```bash
cd ~/websec-lab/rest-api
source .venv/bin/activate
pip install "fastapi>=0.110" "uvicorn>=0.27" "httpx>=0.27"
```

Create the mock API.

```python
# api_test_target.py - local mock API for the testing workflow
from fastapi import FastAPI, Header, Request
from typing import Optional
from fastapi.responses import JSONResponse

app = FastAPI(title="Dummy API Test Target", version="1.0")
MODE = "vulnerable"  # change to "secure"

TOKENS = {
    "north-user": ("north", "user"),
    "south-user": ("south", "user"),
    "north-admin": ("north", "admin"),
}
INVOICES = {
    1: {"tenant": "north", "amount": 10, "status": "open"},
    2: {"tenant": "south", "amount": 20, "status": "open"},
}
ATTEMPTS = []

def who(auth: Optional[str]):
    if not auth or not auth.startswith("Bearer "):
        return None, None
    return TOKENS.get(auth.split(" ", 1)[1], (None, None))

@app.get("/invoice/{invoice_id}")
def invoice(invoice_id: int, authorization: Optional[str] = Header(default=None)):
    tenant, _ = who(authorization)
    inv = INVOICES.get(invoice_id)
    if inv is None:
        return {"detail": "not found"}
    if MODE == "secure" and inv["tenant"] != tenant:
        return JSONResponse(status_code=404, content={"detail": "not found"})
    return inv

@app.get("/admin/invoices")
def admin_invoices(authorization: Optional[str] = Header(default=None)):
    _, role = who(authorization)
    if MODE == "secure" and role != "admin":
        return JSONResponse(status_code=403, content={"detail": "forbidden"})
    return INVOICES

@app.post("/invoice/{invoice_id}/update")
async def update(invoice_id: int, request: Request,
                 authorization: Optional[str] = Header(default=None)):
    tenant, _ = who(authorization)
    body = await request.json()
    inv = INVOICES.get(invoice_id)
    if inv is None:
        return {"ok": False}
    if MODE == "secure":
        if inv["tenant"] != tenant:
            return JSONResponse(status_code=404, content={"detail": "not found"})
        # Allowlist of writable fields
        inv["amount"] = body.get("amount", inv["amount"])
    else:
        # FLAW: mass assignment and no owner check
        for key, value in body.items():
            inv[key] = value
    return {"ok": True, "invoice": inv}

@app.post("/login")
def login(username: str, password: str):
    if MODE == "secure":
        ATTEMPTS.append(1)
        if len(ATTEMPTS) > 5:
            return JSONResponse(status_code=429, content={"detail": "slow down"})
    return {"ok": username == "alice" and password == "dummy-password"}
```

Start the service.

```bash
uvicorn api_test_target:app --host 127.0.0.1 --port 9800
```

## Safety Requirements

> [!warning+] Local mock only
>
> All tenants, tokens, and invoices are fictional. Do not run this workflow against an API you do not own or have written permission to test.

- Use only the dummy tokens listed above.
- Keep request counts small.
- Do not send real credentials or real tokens.
- Stop the service after the lab.
- Take a VM snapshot first if you use one.

## Step-by-Step Procedure

1. Fetch `/openapi.json` and list every path and method.
2. Mark which routes appear to need authentication.
3. Test invoice 2 with a North user token.
4. Test the admin route with a normal user token.
5. Send an update that changes `status`.
6. Send more than five login attempts and watch for 429.
7. Write a finding for each confirmed gap using the API Top 10 2023 category names.
8. Switch to secure mode and repeat steps 3 to 6.
9. Record which findings are closed.

## Commands and Code

Discover the inventory.

```bash
curl -s http://127.0.0.1:9800/openapi.json | \
  python3 -c 'import sys,json; d=json.load(sys.stdin); print("\n".join(d["paths"]))'
```

This command extracts the path list from the OpenAPI document. It gives you a starting inventory without guessing.

Run the workflow.

```python
# api_workflow.py - repeatable local API security checks
import httpx, json

base = "http://9800".replace("9800", "127.0.0.1:9800")
north = {"Authorization": "Bearer north-user"}

# Discovery
d = httpx.get(f"{base}/openapi.json").json()
print("Paths:", sorted(d["paths"]))

# Object-level authorization
r = httpx.get(f"{base}/invoice/2", headers=north)
print("Cross-tenant read status:", r.status_code, r.text[:120])

# Function-level authorization
r = httpx.get(f"{base}/admin/invoices", headers=north)
print("Admin as normal user status:", r.status_code)

# Mass assignment
r = httpx.post(f"{base}/invoice/1/update", headers=north,
               json={"status": "paid"})
print("Mass assignment result:", r.text[:120])

# Rate limit
codes = [httpx.post(f"{base}/login", params={"username": "alice",
         "password": "wrong"}).status_code for _ in range(7)]
print("Login status codes:", codes)
```

The base address is written with a small replace so the string stays readable; use `http://127.0.0.1:9800` directly if you prefer. Each block prints an observation that you copy into a finding.

A hardened schema for updates uses an explicit model.

```python
# secure_update_example.py - explicit writable fields
from pydantic import BaseModel, Field

class InvoiceUpdate(BaseModel):
    amount: int = Field(ge=0, le=1000000)

# FastAPI then binds the body to this model:
# def update(payload: InvoiceUpdate): ...
```

Pydantic rejects any field not listed in the model when extra fields are forbidden, and it validates the amount range. That single change removes the mass assignment path.

## Expected Output

The following output is illustrative.

In vulnerable mode the path list includes `/invoice/{invoice_id}`, `/admin/invoices`, `/invoice/{invoice_id}/update`, and `/login`. The cross-tenant read returns status 200 with South's invoice. The admin call returns status 200 for a normal user. The update sets South or North records to `paid` depending on the target. The login codes are seven 200s.

In secure mode the cross-tenant read returns 404, the admin call returns 403, the status field is ignored, and the login codes include 429 after the fifth attempt.

## Technical Explanation

The verified OWASP API Security Top 10 2023 categories are API1 Broken Object Level Authorization, API2 Broken Authentication, API3 Broken Object Property Level Authorization, API4 Unrestricted Resource Consumption, API5 Broken Function Level Authorization, API6 Unrestricted Access to Sensitive Business Flows, API7 Server-Side Request Forgery, API8 Security Misconfiguration, API9 Improper Inventory Management, and API10 Unsafe Consumption of APIs.

Note the difference from the web Top 10. In the web list, Server-Side Request Forgery was A10:2021 and is now folded into A01:2025. In the API list it remains a separate category at API7:2023. Both statements are correct because they refer to different standards.

Discovery matters because APIs change faster than documentation. An old OpenAPI document may omit a new administrative route. Combine schema review with observation: read client JavaScript, watch network traffic, and check common paths in your authorized lab. In this local service the generated document is accurate, which lets you focus on the test techniques.

Object-level testing uses two identities from the same role. A North user asking for a South invoice should be denied. This is API1. Function-level testing uses two roles. A normal user calling an admin route should be denied. This is API5. Property-level testing sends a field the client should not control. This is API3. Rate limit testing belongs to API4.

A finding must be reproducible. Record the token role, the exact path, the body, the status code, and the observation. Map it to one primary category and note secondary categories where relevant. Do not inflate severity; explain the impact in the context of the dummy data.

Fixes must remove root causes. Add an ownership predicate to object queries. Add a role check in a dependency. Replace mass assignment with an explicit schema. Add throttling in middleware. Re-run the identical workflow after each fix so you can prove the change.

## Security Analysis

The threat actor can be an authenticated low-privilege user or an anonymous caller. Prerequisites vary by test. Object and function tests need a valid token. Rate tests need only network access. The mechanism is direct calls to endpoints, often with a modified identifier or body. The impact in a real API is cross-tenant data loss, privilege escalation, and service degradation.

Detection uses a combination of schema review, traffic observation, and active tests. Logs should record the token identity, the route, and the decision. A rise in 404 responses to object routes can indicate enumeration.

Prevention is to enforce authorization at every boundary and keep an accurate inventory. API9 Improper Inventory Management is a common root cause of forgotten endpoints. Retire old versions and protect documentation. Apply input schemas to every write. Add rate limits at the gateway and at the application.

Limitations: this lab does not cover API2 Broken Authentication with real tokens, API6 business flow abuse, API7 Server-Side Request Forgery, or API10 unsafe consumption of third-party APIs. Those need dedicated scenarios. The fixed token map is not production authentication.

Inventory drift deserves more attention. APIs change quickly, and a documentation file is often stale. A shadow API is a route that exists in production but is absent from the official inventory. It may be an old version left running or a debugging endpoint added during development. Because nobody monitors it, it often lacks modern controls. Compare the generated schema against observed traffic and investigate any route that appears in traffic but not in documentation.

API6 concerns business flows rather than syntax. An attacker may use a legitimate feature in an unintended volume or order, such as buying every item of a limited stock or repeatedly triggering a free transfer. Testing this needs an understanding of what the business considers abuse. Automated scanners cannot infer it. Write abuse cases alongside normal use cases during design.

API7 covers Server-Side Request Forgery. In this pattern the API fetches a Uniform Resource Locator supplied by a client, and the attacker points it at an internal service. The web Top 10 folded this issue into A01:2025, but the API Top 10 2023 keeps it as API7. Both statements are accurate because they describe different lists. Testing needs a local target that records which addresses the server tries to reach.

API10 covers unsafe consumption of APIs. A service that trusts data from a third-party API without validation can import malicious values. Treat every response from another service as untrusted input. Validate types, lengths, and ranges before using it. This is the same principle as request validation, applied to outbound data.

Write findings with one primary category. Secondary categories are useful but should not inflate the count. A cross-tenant read is primarily API1. If it also succeeded because a role was missing, note API5 as secondary. Keep the evidence attached to the primary claim.

## Verification

Run the workflow in secure mode with assertions.

```python
# verify_api_workflow.py - confirms every fix
import httpx

base = "http://127.0.0.1:9800"
north = {"Authorization": "Bearer north-user"}

assert httpx.get(f"{base}/invoice/2", headers=north).status_code == 404
assert httpx.get(f"{base}/invoice/1", headers=north).status_code == 200
assert httpx.get(f"{base}/admin/invoices", headers=north).status_code == 403
r = httpx.post(f"{base}/invoice/1/update", headers=north, json={"status": "paid"})
assert r.json()["invoice"]["status"] == "open"

codes = [httpx.post(f"{base}/login", params={"username": "alice",
         "password": "wrong"}).status_code for _ in range(7)]
assert codes[-1] == 429
print("All API security assertions passed")
```

Restart the service in secure mode before running. The expected line is `All API security assertions passed`. Use a fresh process so the attempt counter is empty.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Cross-tenant read still 200 | Mode not changed | Restart after editing `MODE` |
| Admin call still 200 | Role check missing | Add role check in secure branch |
| Status still changes | Mass assignment fix missing | Use an explicit schema |
| No 429 appears | Counter empty or mode wrong | Restart and confirm secure mode |
| Path list missing routes | Old schema cached | Fetch the document again |

## Cleanup

Stop uvicorn with Ctrl+C. Deactivate the virtual environment. No database files were created. Restore your VM snapshot if you used one.

## Review Questions

1. List all ten OWASP API Security Top 10 2023 categories.
2. Is Server-Side Request Forgery a separate API category in 2023? Is it separate in the web Top 10 2025?
3. Why does discovery feed every other test family?
4. What is the difference between API1 and API5 tests?
5. Which category covers mass assignment?
6. Why must a finding include the token role?
7. Name one API category this lab does not cover.

## References

- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — OWASP. 2023 edition. Accessed 2026-11-26.
- [OWASP API Security Project](https://owasp.org/API-Security/) — OWASP. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html) — OpenAPI Initiative. Accessed 2026-11-26.
- [FastAPI Documentation: OpenAPI](https://fastapi.tiangolo.com/tutorial/metadata/) — FastAPI project. Accessed 2026-11-26.
- [Pydantic Documentation: Models](https://docs.pydantic.dev/latest/concepts/models/) — Pydantic project. Accessed 2026-11-26.
