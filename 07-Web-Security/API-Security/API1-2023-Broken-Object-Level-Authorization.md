---
title: "API1:2023 Broken Object Level Authorization"
aliases:
  - BOLA
  - Broken Object Level Authorization
tags:
  - web-security
  - api-security
  - owasp-api-top-10
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API1:2023 Broken Object Level Authorization

> [!info]+ Key idea
>
> Broken Object Level Authorization (BOLA) happens when an API confirms who the caller is but fails to check whether that caller may access the specific object named in the request. An attacker changes an object identifier and reads, changes, or deletes another user's record. OWASP ranks this as API1 in the 2023 API Security Top 10.

## 1. Fundamentals

### What the term means

Object level authorization is a decision made inside an API handler. The handler receives an identifier for a record. It must decide whether the authenticated caller is allowed to perform the requested action on that exact record. "Object" here means a stored thing: a user profile, an invoice, a document, a vehicle, an order, a bank account, or a row in a database table. "Level" means the check happens at the level of that single record, not at the level of the endpoint as a whole.

Broken Object Level Authorization is the failure of that decision. The API allows the endpoint to be used by a legitimate, logged-in user. The violation occurs when the user supplies an identifier for an object that belongs to somebody else, and the API does not compare the object's owner with the caller.

A closely related term is Insecure Direct Object Reference (IDOR). IDOR is the older, broader name for the symptom: a reference to an internal object is exposed to the user and can be manipulated. BOLA is the precise API Security Top 10 name for the authorization failure that makes the manipulation successful. See also [[API-Object-Level-Authorization]] and [[BOLA-Testing]] in this domain.

### Why the category exists

APIs are built differently from traditional server-rendered web pages. A server-rendered page often derives the current user from a session cookie and builds a page from that session. An API is intentionally stateless. The client sends the identity of the object it wants in the path, the query string, a header, or the request body. The API looks up that identifier and returns a representation of the object.

That design is efficient and easy to scale. It also moves a security decision into every single handler. If a developer writes one handler that fetches a record by identifier and forgets to add an ownership check, that handler becomes a data breach. Because the server does not track client state, it cannot assume the identifier arrived from a trusted screen. It must treat every identifier as attacker-controlled.

OWASP placed BOLA at rank one in 2023 because it is widespread and easy to exploit. The official category page describes exploitability as easy, prevalence as widespread, and detectability as easy. Attackers do not need special tools. They need two accounts and a way to change a number or a string.

### The simple mental model

Imagine a library where every book has a shelf number. You are allowed to read only the books you borrowed. You ask the librarian for book number 1042. The librarian checks that you have a library card, then hands you book 1042 without checking whether you borrowed it. The card check is authentication. The "did you borrow this book" check is object level authorization. BOLA is the missing second check.

The model has three parts that must be kept separate:

1. Authentication answers "who are you?"
2. Function level authorization answers "may you use this endpoint at all?"
3. Object level authorization answers "may you touch this particular record?"

Confusing these three is the most common design mistake. A developer may correctly require a valid token (step 1) and correctly restrict an endpoint to paying customers (step 2), yet still allow any paying customer to read any other paying customer's invoice (step 3).

### Terminology you will meet

| Term | Meaning in this context |
|---|---|
| Object identifier | The value that names a record, such as an integer, a UUID (Universally Unique Identifier), or a slug. |
| Principal | The authenticated identity making the request, usually derived from a token or session. |
| Owner | The principal recorded on the object as the entity allowed to use it. |
| Tenant | A customer organisation whose data must be isolated from other tenants. |
| Direct reference | A real database key sent to the client, as opposed to an opaque handle. |
| Horizontal escalation | Accessing a peer user's object at the same privilege level. |
| Vertical escalation | Accessing an object reserved for a higher privilege level, which is usually API5. |

### Where BOLA appears in practice

BOLA appears in almost every API style. REST paths such as `/api/orders/12847` carry identifiers in the URL. GraphQL mutations such as `deleteDocument(id: "...")` carry them in variables. gRPC messages carry them as fields. Mobile applications send device identifiers and vehicle identification numbers. File sharing services send document keys. Webhooks send event identifiers. Any place a client can name a server-side thing is a place where object level authorization must exist.

> [!warning]+ BOLA is not fixed by unpredictable identifiers
>
> Using random UUIDs makes guessing harder. It does not create an authorization decision. If an identifier leaks through a log, a shared link, an error message, a referrer header, or another endpoint that lists objects, the random value is just as usable as a sequential number. Treat unpredictability as defence in depth, never as the control itself.

## 2. Technical Internals

### Request anatomy and the trust boundary

Consider a local mock API running on `127.0.0.1`. A client sends:

```http
GET /api/orders/1042 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer eyJhbGciOi...
Accept: application/json
```

The request crosses a trust boundary at the API handler. Inside the handler, three values exist: the principal extracted from the token, the raw identifier `1042` from the path, and the order record that the database returns. A correct handler joins these three. It loads the record, reads the record's owner field, and compares that owner with the principal. A broken handler uses the identifier alone:

```python
# Vulnerable local mock handler - DO NOT USE
from fastapi import FastAPI, Depends

app = FastAPI()

@app.get("/api/orders/{order_id}")
def get_order(order_id: int, user=Depends(current_user)):
    # The token is validated, but the record owner is never compared.
    return database.fetch_order(order_id)
```

This is illustrative code for a lab, not a captured result. It depends on a `current_user` dependency and a `database` object supplied by the lab. The output is whatever the mock database stores for order `1042`. The security problem is the missing comparison, not the syntax.

### The correct decision flow

A secure handler adds an explicit authorization step between lookup and response. The step must happen before any data is serialised into the response:

```python
# Secure local mock handler
from fastapi import FastAPI, Depends, HTTPException

app = FastAPI()

@app.get("/api/orders/{order_id}")
def get_order(order_id: int, user=Depends(current_user)):
    order = database.fetch_order(order_id)
    if order is None:
        raise HTTPException(status_code=404, detail="Not found")
    if order.owner_id != user.id:
        # Same response as a missing record avoids an oracle.
        raise HTTPException(status_code=404, detail="Not found")
    return order
```

Key details in this block. The `Depends(current_user)` call performs authentication. `database.fetch_order` reads the record. The `order.owner_id != user.id` comparison is the object level authorization decision. Returning `404` for both a missing record and a forbidden record prevents an attacker from using the response to enumerate which identifiers exist. Many teams prefer `403` for a known-but-forbidden object; that choice leaks existence and should be a deliberate decision recorded in the design.

### Where identifiers enter a request

Identifiers are not limited to the path. Attackers look in four places:

1. Path segments: `/users/731/profile`.
2. Query parameters: `?account=731`.
3. Headers: `X-Document-Id: 731`.
4. Body fields: `{"invoiceId": 731}` in REST or `variables: {"id": 731}` in GraphQL.

A security review must cover all four. A common failure is an authorization check on the path parameter while a different handler accepts the same identifier in the body and skips the check.

### Database interaction and the join problem

The cleanest implementation pushes the ownership condition into the query itself. Instead of loading a record and then checking it, the query filters by both identifier and owner:

```sql
-- Secure query for a local lab database
SELECT id, total, created_at
FROM orders
WHERE id = :order_id AND owner_id = :principal_id;
```

If no row comes back, the handler returns `404`. This pattern, sometimes called a scoped query or a tenant filter, removes a whole class of mistakes because the database never returns a record the caller may not see. It relies on every query being written that way. A framework-level row filter or a mandatory scope on the repository object makes the rule harder to forget.

The join problem appears in related resources. An order may contain line items, and a line item may have its own endpoint. If `/api/orders/1042/items/9` checks the order owner but `/api/items/9` does not, the second endpoint bypasses the first. Every endpoint that reaches a record must perform its own check against the principal.

### Execution flow diagram

```mermaid
flowchart TD
  C["Client sends request with object ID"] --> G["Gateway validates token"]
  G --> H["API handler extracts principal"]
  H --> Q["Handler queries record by ID"]
  Q --> D{"Does record owner equal principal?"}
  D -- "No" --> E["Return 404 and log decision"]
  D -- "Yes" --> A["Apply requested action"]
  A --> R["Serialize response"]
  R --> C
```

The diagram shows the decision point as a diamond between the database query and the action. In a vulnerable API the diamond is absent: the flow goes directly from `Handler queries record by ID` to `Apply requested action`. Notice that the gateway validates the token, but the gateway cannot make the object level decision because it does not know which records belong to which users. That knowledge lives in the application data model.

## 3. Security Analysis

### Root cause

The root cause is a missing or ineffective authorization decision at the object level. The decision is missing when a handler uses a client supplied identifier without binding it to the principal. It is ineffective when the check relies on a value the attacker controls, such as comparing a `userId` from the request body with a `userId` from the token only on some endpoints, or when the check uses a role that is too broad.

OWASP explicitly warns that comparing the session user ID with the vulnerable ID parameter is not a complete solution. That comparison covers only the case where the identifier is directly the owner's identifier. It does not cover shared objects, team-owned objects, objects with delegated access, or objects reached through a chain of relations.

### Attack prerequisites

An attacker needs three things:

1. A valid account on the API, or any way to make an authenticated request.
2. An endpoint that accepts an object identifier.
3. A second identifier that belongs to another principal.

The third item is easier to obtain than many developers expect. Sequential integers can be incremented. Identifiers leak in list endpoints, search results, WebSocket messages, notification payloads, public profiles, error messages, and client-side code. A GraphQL response may include the identifiers of related objects even when those fields are not rendered on screen.

### Exploitation mechanism

The attacker captures one legitimate request, changes the identifier, and replays it. A browser proxy such as Burp Suite Community or an intercepting proxy in OWASP ZAP makes this trivial. A script does the same thing faster. The response tells the attacker whether the attempt worked. A `200` with a JSON body means success. A `404` or `403` means the check held.

Horizontal escalation means reading or changing a peer's object. Vertical escalation means reaching an object that requires a different role, which is normally categorised as [[API5-2023-Broken-Function-Level-Authorization]]. The two often appear together in one endpoint.

### Impact

The official OWASP page lists unauthorized disclosure, data loss, data manipulation, and in some cases full account takeover. Concrete consequences include:

- Reading another customer's invoices, medical records, or messages.
- Changing the delivery address or bank details on another customer's order.
- Deleting documents, which the OWASP GraphQL example shows directly.
- Taking over an account when the object is a session, a reset token, or an API key.
- Crossing tenant boundaries in a multi-tenant software as a service product, which is the most severe business case.

Technical impact may look moderate in isolation. Business impact depends on the data. A single crossed tenant boundary can end a company.

### Detection

Detection works at two levels.

At the code level, reviewers search every handler for a database read keyed by a request supplied value and ask one question: where is the ownership comparison? Static analysis rules can flag repository calls that take a raw request parameter, but they cannot prove the comparison exists.

At the traffic level, testers use two accounts. They authenticate as account A, capture a request for an A-owned object, then replay it with a token for account B or with B's object identifier. [[BOLA-Testing]] describes this workflow in detail. Logs can support detection when they record the principal, the object identifier, and the authorization decision. A spike in `404` responses from one principal often means someone is probing identifiers.

> [!note]+ Detection limits
>
> A `404` does not prove a control is correct. Some APIs return `404` for a forbidden object while still performing a side effect such as a password reset email. Verify the effect, not only the status code.

### Prevention and mitigation

1. Implement a central authorization layer that evaluates a policy for every object access. Do not rely on each developer remembering a check.
2. Write the ownership condition into the query so the database returns only rows the principal may see.
3. Bind the object to the principal as early as possible, before any action or serialization.
4. Deny by default. An object with no recorded owner is not public unless a policy says so.
5. Use opaque, random identifiers as an extra layer, never as the control.
6. Write automated tests that use two accounts and assert that the second account cannot read, change, or delete the first account's objects. Block deployment when a test fails.
7. Log each decision with principal, object identifier, action, and outcome, without logging sensitive payload values.

### Common mistakes and misconceptions

- "The endpoint requires a token, so it is safe." Authentication is not authorization.
- "The identifier is a UUID." Predictability is not the issue; missing ownership is.
- "The frontend hides the button." Client-side hiding is not a security boundary.
- "We check the owner on update but not on read." Every action needs its own check.
- "We check the parent object." A child endpoint must check the child or verify the chain.

## 4. Practical Implementation

### A local lab you can run

Use a local FastAPI application bound to `127.0.0.1`. Install the dependencies in an isolated virtual environment:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This block creates a virtual environment, installs FastAPI and Uvicorn, and starts the mock API on the loopback interface only. The file `mock_api.py` must contain the handlers shown earlier plus a small in-memory database. Do not bind to `0.0.0.0` on a shared network. Expected output is a local server log with a line such as `Uvicorn running on http://127.0.0.1:8000`. That line is illustrative; the actual version string depends on the installed package.

### Reproducing the flaw safely

With two mock users, `alice` and `bob`, each holding a token for their own account, the tester asks Alice's token for order `1042`, which belongs to Bob:

```bash
curl -s -i -X GET "http://127.0.0.1:8000/api/orders/1042" \
  -H "Authorization: Bearer $ALICE_TOKEN"
```

The `-s` flag suppresses the progress meter, `-i` includes response headers, and `-X GET` sets the method. The `Authorization` header carries Alice's bearer token. In the vulnerable variant the response is `200 OK` with Bob's order. In the corrected variant the response is `404 Not Found`. These are illustrative outcomes for the local mock, not captured output from a real system. Record what your own lab returns.

### A scripted two-account check

```python
import requests

BASE = "http://127.0.0.1:8000"

token_alice = "dummy-alice-token"
token_bob_order_id = 1042

headers = {"Authorization": f"Bearer {token_alice}"}
response = requests.get(f"{BASE}/api/orders/{token_bob_order_id}",
                        headers=headers, timeout=5)

if response.status_code == 200:
    print("FAIL: object accessible without ownership check")
else:
    print("PASS: request rejected")
```

This script uses the `requests` library against the loopback mock. It sends Alice's token for an order owned by Bob. A `200` is a finding; any rejection is a pass for this single check. The token string is a placeholder for a lab-issued value. Install `requests` with `pip install requests`. The print statements are the expected output classes; the actual line depends on your mock's behaviour. Never aim this script at a system you do not own.

### Framework support

Django REST Framework offers object level permissions through `get_object()` and permission classes. A custom permission can compare `obj.owner` with `request.user`. Express applications typically place the check in middleware or in a policy layer such as a CASL (Declarative Authorization) rule set. FastAPI depends on explicit code in the handler or a dependency. None of these frameworks make the decision for you; they give you a place to put it.

Related notes in this domain cover the surrounding controls: [[API-Object-Level-Authorization]] explains the general mechanism, [[API-Function-Level-Authorization]] covers endpoint level checks, [[API-Property-Level-Authorization]] covers field level checks, and [[API-Authorization-Testing]] shows the test plan.

## 5. Advanced Topics

### Multi-tenant isolation

In a multi-tenant product, the object level decision becomes a tenant isolation decision. Every query must carry a tenant scope derived from the authenticated principal, never from a request parameter. The scope should be injected by a trusted component after token validation. If the client can set the tenant identifier, the entire isolation model collapses. A good design stores tenant membership server-side and rejects a token whose tenant claim does not match the tenant recorded on the object.

### Authorization as code, not scattered checks

Mature teams model authorization as a policy: a set of rules that take a principal, an action, and an object and return allow or deny. The handler asks the policy instead of implementing its own logic. This centralisation makes tests possible. A policy engine can evaluate rules such as "a user may read an order if the order owner is the user or the user is an accountant in the same tenant." Changing the rule changes one place, and the automated test suite proves the new rule.

### Relationship graphs and indirect access

Real systems have chains: a user belongs to a team, the team owns a project, the project contains a document. Authorization must traverse the chain. A naive check that compares document owner with user id fails for team-owned documents. A policy engine solves this by resolving the chain from server-side data. The cost is more queries, which is why caching and batch resolution matter. [[GraphQL-Authorization]] discusses a similar problem in a GraphQL resolver tree.

### Automation in continuous integration

BOLA tests belong in the deployment pipeline. A test harness creates two users, creates one object for each, and then tries every action from both users against both objects. The matrix is small: two users times two objects times a handful of actions. It catches regressions when a new endpoint forgets the check. Authorization Testing Automation guidance from OWASP recommends generating these matrices from the API specification so that new endpoints enter the suite automatically.

### Trade-offs and research directions

Returning `404` for forbidden objects prevents enumeration but makes debugging harder and can hide genuine authorization bugs from logs. Returning `403` is clearer for legitimate users but confirms that an identifier exists. A middle ground is to return `403` and record the decision, while rate limiting repeated `404` responses from one principal. Research in this area focuses on static analysis that can prove an ownership check exists on every path from request to database, and on runtime policy enforcement that intercepts object access at the data layer. Neither removes the need for tests with two accounts.

> [!important]+ What to remember
>
> BOLA is a missing decision, not a missing secret. Every handler that accepts an object identifier must compare that object's owner with the authenticated principal before any action. Random identifiers help only after the decision exists.

## References

- [OWASP API Security Top 10 2023 — API1:2023 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — OWASP API Security Project. 2023. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP API Security Project. 2023. Accessed 2026-11-26.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Authorization Testing Automation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Testing_Automation_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [CWE-639: Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html) — MITRE. Accessed 2026-11-26.
- [CWE-285: Improper Authorization](https://cwe.mitre.org/data/definitions/285.html) — MITRE. Accessed 2026-11-26.
- [FastAPI Security — Dependencies](https://fastapi.tiangolo.com/tutorial/security/) — FastAPI documentation. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide — Testing for Insecure Direct Object References](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References) — OWASP. Accessed 2026-11-26.
