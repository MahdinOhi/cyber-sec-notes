---
title: A01 2025 Broken Access Control
aliases:
  - A01 Broken Access Control
  - Broken Access Control
tags:
  - web-security
  - owasp
  - access-control
  - ssrf
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# A01:2025 Broken Access Control

Broken access control is the most serious web application risk in the OWASP Top 10 2025. It stays at position one, holds 40 Common Weakness Enumerations (CWEs), and appears in about 3.73 percent of tested applications. In 2025 it also absorbs Server-Side Request Forgery (SSRF), which was A10:2021. This note explains what access control is, how it fails, how to test it safely, and how to design it correctly.

> [!info]+ Key idea
>
> Access control decides who may do what. It fails when an application trusts a request to state its own permissions. In 2025, SSRF is part of A01 because it also lets a caller reach a resource that should be off limits.

## Fundamentals

### What access control means

Access control is the set of rules that grants or denies a request. Three questions drive it:

1. Authentication: who is the caller?
2. Authorization: what may that caller do?
3. Enforcement: where is the decision applied?

This note focuses on the second and third questions. Authentication failures belong to [[A07-2025-Authentication-Failures]]. A user may be correctly identified and still be denied an action. For example, a valid customer should not read another customer's invoice.

A subject is the entity making a request, such as a user, a service, or a process. An object is the resource being accessed, such as a record, a file, or an endpoint. An action is the operation, such as read, write, delete, or approve. Authorization answers whether the subject may perform the action on the object.

### Common failure patterns

- Insecure Direct Object Reference (IDOR, CWE-639): the application uses a client-supplied identifier to fetch an object without checking ownership.
- Missing function-level authorization: a route has no check at all, so any authenticated user can call an administrative action.
- Privilege escalation: a user gains rights beyond their role, either vertically (lower to higher role) or horizontally (one tenant to another).
- Forced browsing: a user reaches a hidden page or file by guessing its path.
- Metadata manipulation: a user changes a parameter, a cookie, or a JSON field to alter a decision.
- Cross-Site Request Forgery (CSRF, CWE-352): a browser is tricked into sending a state-changing request with the victim's credentials. CSRF is an access control failure because the server cannot distinguish the victim from an attacker-induced request.
- Path traversal (CWE-22): a user supplies a path that escapes the intended directory.
- SSRF (CWE-918): the server makes a request to an attacker-chosen destination, often an internal service.

> [!important]+ Verified fact
>
> SSRF is not a standalone category in 2025. It was A10:2021. OWASP folded it into A01:2025 Broken Access Control. See [[OWASP-Top-10-2021-to-2025-Comparison]] for the full mapping.

### Why this category ranks first

Access control mistakes are easy to make and easy to exploit. A developer may add an endpoint quickly and forget the ownership check. An attacker only needs to change a number in a URL. The impact is often high because the exposed objects are customer records, documents, or administrative functions. Automated tools find many instances, and the contributed data shows broad prevalence.

## Technical internals

### Where enforcement belongs

A web request passes through layers. Access control can be applied at several points, but it must be applied at the point where the protected resource is used. The diagram below shows a typical flow.

```mermaid
flowchart TD
  R["Incoming request"] --> G["Gateway and rate limit"]
  G --> A["Authentication middleware"]
  A --> Z["Authorization decision"]
  Z --> C["Controller or resolver"]
  C --> O["Object lookup by identifier"]
  O --> chk{"Owner matches session"}
  chk -->|yes| S["Return resource"]
  chk -->|no| D["Deny with 403 or 404"]
  C --> SSRF["Server side outbound URL"]
  SSRF -->Allow["Allowlist and egress filter"]
```

Two checks matter most. The authorization decision asks whether the role may perform the action. The ownership check asks whether this specific object belongs to the caller. A role check alone is not enough. A user with the `customer` role should still not read a different customer's record.

The diagram also shows the SSRF path. When a controller fetches a remote URL, the destination must be validated with an allowlist and an egress filter. Otherwise, the server becomes a proxy into internal networks.

### Trust boundaries and the confused deputy

Access control failures often involve a confused deputy. A deputy is a program that holds more privilege than the caller. The server is the deputy. It holds database credentials and network access. If it accepts a caller-supplied identifier or URL without checking authority, the caller borrows the server's privilege. IDOR borrows database access. SSRF borrows network position.

Deny by default is the core design rule. A request is allowed only when a specific rule grants it. Never rely on the absence of a deny rule. Never assume that a hidden link means a protected route. Attackers do not use your links.

### SSRF mechanics inside A01

An SSRF flaw appears when a server fetches a URL built from user input. Common features that create this risk include image fetchers, webhook testers, PDF generators, import-from-URL functions, and link previews. The attacker supplies an internal address such as `http://127.0.0.1:8080/admin` or a cloud metadata address. The server makes the request from a trusted network position and returns the response.

Defenses include:

- Parse the URL and validate scheme, host, and port.
- Resolve the hostname and reject private, loopback, link-local, and reserved ranges.
- Use an allowlist of destinations where possible.
- Disable redirects or revalidate each hop.
- Apply network egress rules so the application cannot reach internal services.
- Block cloud metadata endpoints at the network layer.

The deeper mechanics are in the Common Vulnerabilities folder under SSRF. Treat it as an access control problem because the root cause is a missing boundary check.

### CSRF as an access control failure

A browser automatically attaches cookies to cross-site requests. If a state-changing endpoint relies only on the cookie, a malicious page can submit a form on the victim's behalf. The server sees a valid session and performs the action. Defenses include SameSite cookies, synchronizer tokens, double-submit cookies, and origin checks. The browser behavior is explained in the Same-Origin Policy and CORS notes in the Browser Security folder.

## Security analysis

### Threat model

The attacker is usually an authenticated low-privilege user or an unauthenticated visitor who can guess identifiers. Prerequisites vary. IDOR needs a valid account and a predictable identifier. Administrative route access may need no account if the route is simply hidden. SSRF needs a feature that fetches a URL. CSRF needs the victim to visit an attacker-controlled page while logged in.

The attack surface includes every parameter that selects an object, every route that changes state, every outbound URL, and every file path built from input.

### Impact

- Disclosure of other users' data.
- Modification or deletion of records.
- Vertical escalation to administrator functions.
- Tenant crossing in multi-tenant systems.
- Internal network probing and credential theft through SSRF.
- Fraud through CSRF-driven state changes.

### Detection and testing in a lab

Authorized testing uses local services only. Never test identifiers on a system you do not own. Useful approaches include:

1. Enumerate identifiers with two local test accounts and compare responses.
2. Change role or tenant fields in a request and observe behavior.
3. Request administrative paths directly, without following the user interface.
4. Send a state-changing request with a missing or invalid token to test CSRF defenses.
5. Submit internal URLs to a local fetch feature to test SSRF defenses.

Use a local intercepting proxy and record each request and response. Label output as illustrative unless captured in your own lab.

> [!warning]+ Safety boundary
>
> Keep every test on `127.0.0.1`, a local container network, or an explicitly authorized lab. Do not point SSRF payloads at real cloud metadata services or third-party hosts.

### Prevention principles

1. Enforce authorization on every request at the server, never only in the client.
2. Use centralized policy so no route can forget the check.
3. Deny by default and allow explicitly.
4. Check object ownership, not just role.
5. Make identifiers hard to guess where feasible, but never treat obscurity as control.
6. Combine CSRF tokens with SameSite cookies.
7. Validate and constrain every outbound URL and file path.
8. Log denials and alert on patterns.

## Practical implementation

### Vulnerable and secure code, side by side

The example uses Python with Flask. The vulnerable version fetches an invoice by an identifier from the query string and returns it without checking the owner. The secure version checks ownership and returns a generic denial.

```python
# Vulnerable illustrative code for a local lab only.
from flask import Flask, request

app = Flask(__name__)

@app.get("/invoice")
def invoice_vulnerable():
    invoice_id = request.args.get("id")
    row = db_fetch_invoice(invoice_id)  # No ownership check.
    return row["body"]  # Any caller can read any invoice.
```

```python
# Secure alternative using session identity and object ownership.
from flask import Flask, request, session, abort

app = Flask(__name__)

@app.get("/invoice")
def invoice_secure():
    invoice_id = request.args.get("id", "")
    if not invoice_id.isdigit():
        abort(400)
    row = db_fetch_invoice(invoice_id)
    if row is None or row["owner_id"] != session.get("user_id"):
        abort(404)  # Generic response avoids leaking existence.
    return row["body"]
```

Explain the code. `db_fetch_invoice` is a stand-in for a parameterized database query. The vulnerable version trusts the `id` parameter completely. The secure version validates the type, fetches the object, and compares `owner_id` to the session identity. Returning 404 on a failed ownership check avoids confirming that the object exists. Prerequisites are Flask 3.x and a local database stub. Expected output for the vulnerable version is another tenant's invoice body; for the secure version it is a 404. Security implication: the check must happen after the object is loaded and before the response. A common error is checking the role but not the owner. Verify in the lab with two local accounts.

### Centralized policy with FastAPI

A dependency-based design reduces the chance that a route forgets authorization.

```python
# Secure pattern with a reusable FastAPI dependency.
from fastapi import Depends, FastAPI, HTTPException

app = FastAPI()

def require_owner(user_id: int, owner_id: int) -> None:
    if user_id != owner_id:
        raise HTTPException(status_code=404, detail="Not found")

@app.get("/orders/{order_id}")
def read_order(order_id: int, user_id: int = 4):
    owner_id = lookup_owner(order_id)
    require_owner(user_id, owner_id)
    return fetch_order(order_id)
```

Purpose: `require_owner` centralizes the decision so every route can reuse it. Dependencies are Python 3.11, FastAPI, and a local `lookup_owner` stub. Input is an integer order path parameter. Output is the order or a 404. Security implication: a single shared function is easier to audit and test. A common error is accepting a `user_id` from the client as authoritative; in real code it must come from the verified session. Verify by calling the route with mismatched identifiers in the lab.

### Testing with curl on localhost

```bash
curl -sS -i -b "session=victim" "http://127.0.0.1:8000/invoice?id=1002"
```

Purpose: `-b` supplies a local session cookie and `-i` shows headers. Prerequisites are a local server with the vulnerable and secure routes. Expected output for the vulnerable route is a 200 with a body; for the secure route it is 404 when the invoice belongs to someone else. The security implication is that changing one digit crosses the boundary when ownership is not checked. Keep all values dummy. Verify by comparing both routes.

## Advanced topics

### Multi-tenant isolation

In a multi-tenant application, every query must be scoped to the tenant. A robust pattern is to include the tenant identifier in every row and to enforce it in a shared data-access layer. Row-level security in PostgreSQL can add a second barrier. Never rely on a single middleware to add a tenant filter, because a future query can bypass it.

Authorization tests should include cross-tenant cases for every object type. Automated tests can create two tenants, then assert that each token cannot read the other's resources. This turns an access control rule into a regression test.

### Secure design for SSRF at scale

Large systems place fetch services in a separate network zone with strict egress rules. They resolve hostnames before connecting and pin the resolved address, which reduces DNS rebinding risk. They reject redirects or revalidate each target. They block cloud metadata ranges at the host firewall. They log every outbound destination. These controls work together because no single check covers every parse edge case.

### CSRF in modern APIs

Single-page applications often use bearer tokens in headers instead of cookies. That removes automatic cookie attachment and reduces classic CSRF risk. However, APIs that still use cookies for authentication need CSRF tokens, SameSite attributes, and origin checks. Cross-origin requests are relevant here; see [[Cross-Origin-Requests]] and [[Access-Control-Credentials]]. Remember that CORS is not an access control mechanism for servers. It controls what a browser reveals to script, not what the server permits.

### Relationship to other categories

Broken access control overlaps with A02 when a default configuration exposes an admin route, with A05 when a query is built from an identifier, and with A07 when identity is spoofed. Map to the root cause. If the server failed to check authority, use A01. If the server failed to verify identity, use A07.

## Summary

A01:2025 Broken Access Control covers any failure to grant or deny actions correctly. It includes IDOR, missing function checks, privilege escalation, forced browsing, CSRF, path traversal, and now SSRF. The durable fix is centralized, deny-by-default authorization that checks both role and object ownership on the server, plus strict validation of outbound destinations and file paths.


## Review questions with worked answers

Question one. Why is broken access control first in 2025? It remains the most serious risk in the contributed data, with about 3.73 percent of applications affected and forty CWEs in the category.

Question two. Is SSRF still a separate Top 10 category? No. It was A10:2021 and was folded into A01:2025. Report it as Broken Access Control.

Question three. What is the difference between a role check and an ownership check? A role check asks whether the caller belongs to a class of users. An ownership check asks whether the specific object belongs to the caller. Both are needed.

Question four. Why return 404 instead of 403 on a failed ownership check? To avoid confirming that the object exists. A 403 tells an attacker the identifier is valid.

Question five. Is an unguessable identifier a security control? No. It is obscurity. The server must still authorize every access.

Question six. How does CSRF relate to access control? The server cannot distinguish a victim-initiated request from an attacker-induced one. A missing token makes the authorization decision trust the browser instead of the caller.

## Extended scenario: an invoice endpoint review

A reviewer examines an endpoint that returns an invoice by identifier. The code checks that the caller has the customer role. It does not compare the invoice owner with the session user. The role check passes for every customer, so one customer can read another's invoice. The finding is CWE-639 and maps to A01:2025.

The fix is to load the object, compare its owner with the session identity, and deny on mismatch. Use a central function so that other endpoints cannot forget the check. Add a test that creates two local accounts and asserts that each cannot read the other's objects. This test becomes a regression guard.

```python
# Illustrative central ownership guard for a local lab.
def require_owner(session_user, owner):
    if owner != session_user:
        raise PermissionError("not owner")

@app.get("/api/invoice/<int:invoice_id>")
def invoice(invoice_id):
    row = db.fetch(invoice_id)
    if row is None:
        abort(404)
    require_owner(session["user_id"], row["owner_id"])
    return serialize(row)
```

Explain the code. The guard is shared and called before the response is built. Dependencies are Flask 3.x and a local database stub. Input is an invoice identifier and the session. Output is the invoice or a denial. Security implication: central guards are easier to audit than repeated checks. A common error is placing the check after serialization. Verify with two dummy accounts.

## Extended scenario: an SSRF fetch feature

A feature downloads an image from a URL supplied by a user. The server resolves the host and connects. An attacker supplies a loopback address and reaches an internal admin endpoint. This was A10:2021. In 2025 it belongs to A01 because the server accessed a resource it should not have been authorized to reach.

The fix has several layers. Parse the URL and allow only expected schemes. Resolve the address and reject private, loopback, link-local, and reserved ranges. Use an allowlist of hosts where possible. Disable redirects or revalidate each hop. Apply egress rules at the network layer so a missed check cannot reach internal services. Log every outbound destination.

## Extended scenario: multi-tenant isolation

A multi-tenant application stores all orders in one table with a tenant identifier. A new query written for a report forgets to filter by tenant. The report leaks one tenant's data to another. This is a design issue as well as an access control bug. Add the tenant key to every row and enforce it in a shared data layer. Consider database row-level security as a second barrier.

Automated tests should create two tenants and call every endpoint with each tenant's token. Assert that no response contains the other tenant's identifiers. This style of test finds missing checks that unit tests on individual functions miss.

## Extended scenario: reporting the finding

Write the CWE first, then the 2025 category, then the impact. State which request crossed the boundary and what the attacker obtained. Keep evidence separate from interpretation. Label sample output as illustrative. If the issue involves SSRF, explicitly note that it is now part of A01 so that a reader using 2021 material understands the mapping.

## Final notes

Access control fails when the server trusts a request to state its own authority. Enforce decisions on the server, deny by default, check both role and ownership, and validate outbound destinations. Centralize policy so a new route cannot silently skip it.

## References

- [OWASP Top 10:2025 A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Top 10:2025 Introduction](https://owasp.org/Top10/2025/0x00_2025-Introduction/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Cheat Sheet: Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Cheat Sheet: Cross-Site Request Forgery Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [CWE-639: Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html) — MITRE. Accessed 2026-11-26.
- [CWE-918: Server-Side Request Forgery](https://cwe.mitre.org/data/definitions/918.html) — MITRE. Accessed 2026-11-26.
- [Flask Documentation](https://flask.palletsprojects.com/) — Pallets. Accessed 2026-11-26.
- [FastAPI Security Documentation](https://fastapi.tiangolo.com/tutorial/security/) — FastAPI. Accessed 2026-11-26.
