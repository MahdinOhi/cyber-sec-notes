---
title: Access Control Testing Lab
aliases:
  - Authorization Testing Laboratory
  - A01 2025 Testing Lab
tags:
  - web-security
  - owasp
  - access-control
  - lab
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Access Control Testing Lab

> [!info]+ Key idea
>
> Access control testing asks one question for every route: may this identity perform this action on this object? This lab applies that question to a local application with two users and a hidden admin path, using only dummy data. Every finding maps to A01 Broken Access Control in the OWASP Top 10 2025.

Access control is the set of decisions that grant or deny a request. Testing it requires at least two identities so you can compare what each can see and do. The OWASP Web Security Testing Guide calls this area access control testing. Read [[A01-2025-Broken-Access-Control]], [[Broken-Access-Control-Web]], and [[Forced-Browsing]] before starting.

## Title

Access Control Testing Lab: horizontal, vertical, and forced-browsing tests against a local application.

## Objective

You will use two local accounts to test object access, privileged functions, and hidden paths. You will record denials and successes in a matrix, identify flaws, then apply fixes and re-run the same matrix.

## Difficulty

Intermediate. You need basic HTTP and an ability to keep two sets of credentials separate. The lab uses dummy logins with a simple token map.

## Learning Outcomes

After this lab you can:

1. Explain horizontal and vertical privilege escalation.
2. Build an access control matrix for roles and actions.
3. Test an object identifier with a second account.
4. Test a privileged function with a low-privilege account.
5. Find undocumented paths through forced browsing.
6. Test mass assignment by sending unexpected fields.
7. Map each flaw to A01:2025.
8. Verify that fixes hold with a repeatable matrix.

## Prerequisites

- Python 3.11+ with FastAPI and uvicorn.
- `curl` or `httpx`.
- Completion of [[Access-Control-Testing-Lab]] prerequisites from earlier authorization labs is helpful.
- Reading of [[Horizontal-and-Vertical-Escalation]] is recommended.
- A local machine with port 9500 free.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Runs the local target |
| FastAPI | Defines routes and token checks |
| `curl` | Sends requests with different tokens |
| `httpx` | Runs the matrix automatically |
| Text editor | Records the access control matrix |

An access control matrix is a table with roles as rows and actions as columns. Each cell records allow or deny. The table makes gaps visible.

## Software Versions

- Python 3.11.8 or newer.
- FastAPI 0.110 or newer.
- uvicorn 0.27 or newer.
- httpx 0.27 or newer.
- OWASP Top 10 2025 release.

## Lab Architecture

Two identities exist. Alice is a normal user. Bob is an administrator. Each owns one dummy invoice. The application exposes a read route, an admin route, a hidden export route, and an update route that accepts extra JSON fields.

```mermaid
flowchart TD
  A["Pick identity"] --> B["Pick action and object"]
  B --> C["Send request"]
  C --> D["Record allow or deny"]
  D --> E["Compare with expected matrix"]
  E --> F["Gap indicates a flaw"]
```

The diagram describes a systematic test. Testing one request proves little. Testing every cell of the matrix against two identities reveals the gaps.

## Environment Setup

Activate the virtual environment.

```bash
cd ~/websec-lab/rest-api
source .venv/bin/activate
pip install "fastapi>=0.110" "uvicorn>=0.27" "httpx>=0.27"
```

Create the target.

```python
# acl_target.py - local application for access control testing
from fastapi import FastAPI, Header, Request
from typing import Optional
from fastapi.responses import JSONResponse

app = FastAPI()
MODE = "vulnerable"  # change to "secure"

TOKENS = {"alice-token": ("alice", "user"), "bob-token": ("bob", "admin")}
INVOICES = {
    1: {"owner": "alice", "amount": 10, "status": "open"},
    2: {"owner": "bob", "amount": 20, "status": "open"},
}

def identity(auth: Optional[str]):
    if not auth or not auth.startswith("Bearer "):
        return None, None
    return TOKENS.get(auth.split(" ", 1)[1], (None, None))

@app.get("/invoice/{invoice_id}")
def invoice(invoice_id: int, authorization: Optional[str] = Header(default=None)):
    user, _ = identity(authorization)
    # FLAW: no owner comparison in vulnerable mode
    if MODE == "secure" and INVOICES.get(invoice_id, {}).get("owner") != user:
        return JSONResponse(status_code=404, content={"detail": "Invoice not found"})
    return INVOICES.get(invoice_id, {"detail": "Invoice not found"})

@app.get("/admin/invoices")
def admin_invoices(authorization: Optional[str] = Header(default=None)):
    user, role = identity(authorization)
    # FLAW: no role check in vulnerable mode
    if MODE == "secure" and role != "admin":
        return JSONResponse(status_code=403, content={"detail": "Admin role required"})
    return INVOICES

@app.get("/export/all")
def export_all():
    # FLAW: hidden but unauthenticated route
    if MODE == "secure":
        return JSONResponse(status_code=404, content={"detail": "Not found"})
    return INVOICES

@app.post("/invoice/{invoice_id}/update")
async def update(invoice_id: int, request: Request,
                 authorization: Optional[str] = Header(default=None)):
    user, _ = identity(authorization)
    body = await request.json()
    inv = INVOICES.get(invoice_id)
    if inv is None:
        return {"ok": False}
    # FLAW: mass assignment accepts the status field from any caller
    if MODE == "secure":
        inv["amount"] = body.get("amount", inv["amount"])
    else:
        for key, value in body.items():
            inv[key] = value
    return {"ok": True, "invoice": inv}
```

Start the service.

```bash
uvicorn acl_target:app --host 127.0.0.1 --port 9500
```

## Safety Requirements

> [!warning+] Dummy accounts only
>
> Alice and Bob are fictional. Their tokens are fixed strings for the lab. Do not use these techniques against a system you do not own.

- Use only dummy invoice amounts.
- Keep the target on loopback.
- Do not attempt forced browsing on an external host.
- Stop the service after the lab.
- Take a VM snapshot first if you use one.

## Step-by-Step Procedure

1. Build the expected matrix on paper before testing.
2. Request invoice 2 with Alice's token. Record the response.
3. Request `/admin/invoices` with Alice's token. Record the response.
4. Request `/export/all` with no token. Record the response.
5. Send an update with `{"status": "paid"}` as Alice. Record the result.
6. Repeat all steps with Bob's token where relevant.
7. Switch `MODE` to `secure`, restart, and repeat.
8. Compare actual results with the expected matrix.

## Commands and Code

Run individual probes with `curl`.

```bash
# Horizontal test: Alice reads Bob's invoice
curl -s -i -H "Authorization: Bearer alice-token" \
  http://127.0.0.1:9500/invoice/2

# Vertical test: Alice calls the admin function
curl -s -i -H "Authorization: Bearer alice-token" \
  http://127.0.0.1:9500/admin/invoices

# Forced browsing: no token on the hidden route
curl -s -i http://127.0.0.1:9500/export/all

# Mass assignment: Alice changes a field she should not control
curl -s -X POST -H "Authorization: Bearer alice-token" \
  -H "Content-Type: application/json" \
  -d '{"status":"paid"}' \
  http://127.0.0.1:9500/invoice/1/update
```

Run the whole matrix with `httpx`.

```python
# acl_matrix.py - runs the same checks for both identities
import httpx

base = "http://127.0.0.1:9500"
alice = {"Authorization": "Bearer alice-token"}
bob = {"Authorization": "Bearer bob-token"}

cases = [
    ("Alice reads own invoice", httpx.get, f"{base}/invoice/1", alice, 200),
    ("Alice reads Bob invoice", httpx.get, f"{base}/invoice/2", alice, 404),
    ("Bob reads Alice invoice", httpx.get, f"{base}/invoice/1", bob, 404),
    ("Alice calls admin", httpx.get, f"{base}/admin/invoices", alice, 403),
    ("Bob calls admin", httpx.get, f"{base}/admin/invoices", bob, 200),
    ("Anonymous hidden route", httpx.get, f"{base}/export/all", {}, 404),
]
for name, method, url, headers, expected in cases:
    code = method(url, headers=headers).status_code
    print(f"{name}: got {code}, expected {expected}")
```

This script prints a row per test. In vulnerable mode several rows will disagree with the expectation. In secure mode all rows should agree.

## Expected Output

The following output is illustrative.

In vulnerable mode Alice receives Bob's invoice with status 200, Alice receives all invoices from the admin route with status 200, the hidden route returns all invoices with status 200, and the update changes `status` to `paid`.

In secure mode the first and fifth rows remain 200. The second returns 404, the third 404, the fourth 403, and the sixth 404. The update ignores the `status` field.

## Technical Explanation

Horizontal escalation means moving sideways to another user's data at the same privilege level. Alice reading Bob's invoice is horizontal. Vertical escalation means moving upward to a higher privilege, such as Alice calling the admin route. Forced browsing means requesting paths that are not linked from the interface, such as `/export/all`. Mass assignment means sending fields the application did not intend the caller to control.

All four map to A01 Broken Access Control in the OWASP Top 10 2025. In the older 2021 list some of these were spread across categories, but the 2025 release keeps access control failures together. Server-Side Request Forgery is also inside A01:2025 because it was folded in from A10:2021.

Using a matrix is important because a single test can be misleading. Alice reading her own invoice succeeds in both versions. Without the cross-account case you would conclude that authorization works. The matrix forces you to test the negative cases.

Denial status codes carry meaning. A 403 says the caller is authenticated but not permitted. A 404 hides the existence of the object. Returning 404 for a foreign object avoids an existence oracle, as described in [[BOLA-Web]]. A 401 means authentication is missing or invalid.

Mass assignment is a design problem. The handler copies every key from a JSON body into a record. An attacker adds a field such as `status` or `role` that the interface never exposes. The fix is an allowlist of writable fields. Define a schema with exactly those fields and ignore everything else.

Forced browsing reveals routes that developers believed were hidden. Hiding a link is not access control. Every route must check identity and role independently of how it is discovered. Disable or protect routes that are not meant for users.

## Security Analysis

The threat actor is an authenticated low-privilege user or an anonymous visitor. The prerequisites differ per test: object tests need a valid token, forced browsing needs only a guess. The mechanism is changing a request parameter or path. The impact in a real system is cross-customer data disclosure, unauthorized state changes, and privilege escalation.

Detection uses both code review and active testing. Review looks for handlers that accept an object identifier without an ownership predicate. Active testing uses the matrix. Automated scanners can find hidden routes but cannot decide whether an object belongs to a caller.

Prevention starts with a default-deny policy. Every route should state which roles may call it. Every object query should include the owner or tenant. Every write should use an explicit field allowlist. Centralise the checks in dependencies or middleware so new routes inherit them.

Limitations: this lab uses a fixed token map, not real authentication. Real testing should use actual sessions and should account for token expiry and role changes. Also, a passing matrix proves only the tested cases; new routes need new tests.

The Web Security Testing Guide divides authorization testing into several areas. These include testing role definitions, bypassing authorization schemes, testing path traversal, and testing insecure direct object references. The matrix you built covers the first, second, and fourth areas. Forced browsing covers discovery of routes that are not linked. A complete engagement adds file and directory checks for the third area.

Role must come from a trusted source. A role supplied in a request body or a query parameter is a claim the client makes, not a decision the server can trust. In this lab the role comes from a token map, which stands in for verified token claims. In a real application it should come from a signed token or a server-side session record. Never let a client send `role=admin` and have the application believe it.

Multi-tenant isolation needs the same attention. A tenant is an organization whose data must remain separate. A check that only compares user identifiers will miss a shared workspace where several users legitimately see the same object. Decide the ownership rule from the data model, then encode it in every query. Search indexes, exports, and background jobs must carry the same scope as the main request path.

Retesting is part of the workflow, not an optional extra. After a fix, repeat the entire matrix and keep the old output for comparison. A fix that changes one row but breaks another is common, especially when a new dependency is added to many routes. Store the matrix with the finding so a future engineer can see what was tested.

Deny by default is the safest design rule. A route with no explicit policy should refuse the request. Many frameworks make the opposite choice: a handler works unless a developer remembers to add a check. That default is convenient during development and dangerous in production. A central policy layer flips the default so a forgotten check results in a denial rather than a disclosure.

Testing should also cover indirect references. An invoice identifier might appear in a notification, a CSV export, or a client-side cache. If any of those places expose another tenant's identifier, the attacker does not need to guess it. Check every response that contains an object identifier, not only the primary read route.

## Verification

Run the matrix in secure mode and assert every expectation.

```python
# verify_acl.py - fails if any access control gap remains
import httpx

base = "http://127.0.0.1:9500"
alice = {"Authorization": "Bearer alice-token"}
bob = {"Authorization": "Bearer bob-token"}

assert httpx.get(f"{base}/invoice/2", headers=alice).status_code == 404
assert httpx.get(f"{base}/invoice/1", headers=alice).status_code == 200
assert httpx.get(f"{base}/admin/invoices", headers=alice).status_code == 403
assert httpx.get(f"{base}/admin/invoices", headers=bob).status_code == 200
assert httpx.get(f"{base}/export/all").status_code == 404
r = httpx.post(f"{base}/invoice/1/update", headers=alice, json={"status": "paid"})
assert r.json()["invoice"]["status"] == "open"
print("All access control assertions passed")
```

Run `python3 verify_acl.py`. The expected line is `All access control assertions passed`. If a row fails, find the matching check in `acl_target.py`.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| All rows return 200 | Service still vulnerable | Restart after changing `MODE` |
| 401 on every call | Token string misspelled | Use `alice-token` or `bob-token` exactly |
| 422 on update | Body not valid JSON | Add `Content-Type: application/json` |
| Hidden route still works | Route not disabled in secure mode | Return 404 when `MODE` is secure |
| Status still changes | Mass assignment fix missing | Copy only allowed keys |

## Cleanup

Stop uvicorn with Ctrl+C. Deactivate the virtual environment. No database files were created. Restore your VM snapshot if you used one.

## Review Questions

1. Give one sentence each for horizontal and vertical escalation.
2. Which OWASP Top 10 2025 category covers access control flaws?
3. What is forced browsing?
4. What is mass assignment and how do you fix it?
5. Why return 404 for a foreign object instead of 403?
6. Why is a matrix better than a single test?
7. What does this lab not simulate about real authentication?

## References

- [OWASP Top 10 2025: A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. 2025 release. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide: Authorization Testing](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/05-Authorization_Testing/) — OWASP. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/) — OWASP. 2023 edition. Accessed 2026-11-26.
- [OWASP Insecure Direct Object Reference Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [FastAPI Documentation: Header Parameters](https://fastapi.tiangolo.com/tutorial/header-params/) — FastAPI project. Accessed 2026-11-26.
