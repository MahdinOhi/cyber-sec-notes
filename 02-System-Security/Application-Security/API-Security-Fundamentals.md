---
title: API Security Fundamentals
aliases:
  - API Security
  - OWASP API Top 10
tags:
  - application-security
  - api
  - owasp
  - authorization
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# API Security Fundamentals

> [!info]+ Key idea
>
> APIs expose data and functions directly, often without the page-level safeguards a web UI has. Most API breaches are not exotic: they are broken authorization on object identifiers, weak authentication, uncontrolled resource use, and excessive data exposure. The OWASP API Security Top 10 is the reference list of these failures.

## Why APIs need their own security thinking

An application programming interface (API) is a machine-to-machine contract: a client sends a request to a defined endpoint and receives structured data, usually JSON. REST (representational state transfer) APIs use HTTP methods such as GET, POST, PUT, and DELETE on resource paths like `/api/orders/42`.

APIs differ from traditional web pages in ways that change the threat model:

- There is no rendering layer to hide data; the raw object often goes straight to the client.
- Identifiers such as `/users/123` are visible and enumerable, inviting attackers to try other numbers.
- Clients are not just browsers; scripts and tools call APIs directly, so rate limits and input validation matter more.
- APIs are frequently the backend for single-page apps and mobile apps, so the same endpoints serve many clients with different trust levels.

Because of this, the web application risks in `07-Web-Security/` still apply, but API authorization deserves its own focus.

> [!warning]+ Scope and safety
>
> All examples are for an authorized lab: a local VM, an isolated container, or a local instance of an intentionally vulnerable API such as OWASP Juice Shop or crAPI. Take a snapshot first. Use dummy accounts and tokens only. Never enumerate or test APIs you do not own or have permission to assess.

> [!note]+ Relationship to other notes
>
> Authorization fundamentals are in [[Authorization-Security]]; authentication in [[Authentication-Security]]; session and token handling in [[Session-Management]]; schema validation relates to [[Input-Validation]]; rate limiting relates to availability concepts in [[Availability]]. Web-specific exploitation lives in `07-Web-Security/`.

---

## Level 1: the OWASP API Security Top 10 (2023)

The OWASP API Security Top 10 lists the ten most critical API risks. The 2023 edition (the current version as of this writing) is:

| ID | Risk | Plain-language meaning |
|---|---|---|
| API1:2023 | Broken Object Level Authorization (BOLA) | Any user can access another user's record by changing an ID in the URL. |
| API2:2023 | Broken Authentication | Weak tokens, exposed credentials, or flawed login/session logic let attackers impersonate users. |
| API3:2023 | Broken Object Property Level Authorization | Users can read or change fields they should not, often via mass assignment or excessive data exposure. |
| API4:2023 | Unrestricted Resource Consumption | No limits on requests, payload size, or expensive operations; enables denial of service and cost abuse. |
| API5:2023 | Broken Function Level Administration | Admin endpoints lack role checks, so ordinary users can call privileged functions. |
| API6:2023 | Unrestricted Access to Sensitive Business Flows | Automated abuse of legitimate flows, such as buying out stock or scraping, without rate controls. |
| API7:2023 | Server Side Request Forgery (SSRF) | The server fetches a URL supplied by the user, letting attackers reach internal services. |
| API8:2023 | Security Misconfiguration | Debug endpoints, verbose errors, permissive CORS, missing TLS, or default accounts. |
| API9:2023 | Improper Inventory Management | Undocumented, old, or test API versions remain exposed ("shadow APIs"). |
| API10:2023 | Unsafe Consumption of APIs | The application trusts data from third-party APIs without validation, importing their weaknesses. |

BOLA is consistently the most common and most damaging. The reason is structural: once you authenticate a user, you must still decide, for every object access, whether that user is allowed to see or change that specific object. Authentication answers "who are you?" Authorization answers "may you touch this?" BOLA is a failure of the second question.

## Level 2: authentication and authorization in APIs

### Authentication

Common API authentication mechanisms include:

- Bearer tokens: an `Authorization: Bearer <token>` header carrying an opaque token or a JSON Web Token (JWT). The server validates the token's signature, expiry (`exp`), issuer (`iss`), and audience (`aud`) before trusting it.
- API keys: a static secret identifying a client. They identify applications, not users, and are easily leaked. Never use an API key as a substitute for user authentication.
- OAuth 2.0 and OpenID Connect: a framework where an authorisation server issues scoped access tokens. Appropriate when third-party access or delegated permission is needed (RFC 6749).

JWT pitfalls include accepting the `alg: none` algorithm, failing to verify the signature, trusting `exp` without a small clock-skew allowance, and not checking `iss`/`aud`. Use a maintained library and configure all validations explicitly. Store tokens away from JavaScript where possible, mirroring the cookie guidance in [[Session-Management]].

### Authorization: object level and function level

Object-level authorization means checking ownership on every request that names an object. If the URL is `/api/orders/42`, the server must verify that the authenticated user owns order 42. Checking only that the user is logged in is not enough.

Function-level authorization means checking the user's role before exposing a function. An endpoint such as `/api/admin/export` must verify an administrator role on the server; hiding a button in the UI is not a control.

The request pipeline should apply these checks in a consistent order:

```mermaid
flowchart TD
    A["API request"] --> B["TLS terminated / parse request"]
    B --> C["Authenticate token or key"]
    C --> D{Valid identity?}
    D -->|no| E["401 Unauthorized"]
    D -->|yes| F["Function-level check: role allowed?"]
    F -->|no| G["403 Forbidden"]
    F -->|yes| H["Object-level check: owns resource?"]
    H -->|no| G
    H -->|yes| I["Schema validation of body/params"]
    I --> J{Rate limit OK?}
    J -->|no| K["429 Too Many Requests"]
    J -->|yes| L["Handler runs; return minimal data"]
```

Each gate is independent. Skipping any one produces a distinct API risk in the table above. The final "return minimal data" step addresses excessive data exposure: serialise only the fields the client needs, not the entire database object.

## Level 2: schema validation and rate limiting

Schema validation (checking that a request's structure and value types match an expected definition) prevents mass assignment (API3) and malformed input attacks. Define the allowed fields explicitly and reject unexpected ones; do not bind incoming JSON directly to a database model. In Python, `pydantic` models or a JSON Schema validator can enforce this. Django REST Framework serializers serve the same role.

Rate limiting (API4/API6) restricts how many requests a client may make in a window, keyed by user, IP, or API key. It slows brute force, scraping, and resource-exhaustion attacks. Return HTTP 429 with a `Retry-After` header. Also cap request body size, pagination limits, and the cost of expensive operations.

## Level 3: attack surface and detection

Typical lab probes for each major risk:

- BOLA: log in as `labuser`, note your own order ID, then request another user's ID. If the data returns, authorization is broken.
- Broken authentication: replay a token after logout, or alter a JWT payload and see whether the server rejects it.
- Property-level: add an unexpected field such as `"role":"admin"` to a JSON body and see whether it is persisted (mass assignment).
- Resource consumption: send a query with `limit=100000` or a deeply nested GraphQL query and observe unbounded work.
- Function level: call an admin endpoint with a normal user token.
- SSRF: pass `http://169.254.169.254/...` (the cloud metadata address) to a URL-fetching endpoint; a real attack could steal cloud credentials. In the lab, point it at a local dummy service only.
- Inventory: check for `/api/v1/`, `/api/v2/`, and `/swagger` docs that expose unpatched versions.

Detection relies on logging denied authorization decisions and rate-limit triggers (see [[Logging-Security]]) and on API gateways that can enforce quotas centrally.

## Level 4: vulnerable and corrected code

### Vulnerable: Django REST Framework BOLA and mass assignment

```python
# VULNERABLE LAB EXAMPLE - do not use
from rest_framework.decorators import api_view, permission_classes
from rest_framework.permissions import IsAuthenticated
from rest_framework.response import Response
from .models import Order

@api_view(["GET"])
@permission_classes([IsAuthenticated])
def order_detail(request, order_id):
    # FLAW 1: no ownership check -> BOLA (API1)
    order = Order.objects.get(pk=order_id)
    return Response(OrderSerializer(order).data)   # FLAW 2: serialises all fields
```

Line by line: `@permission_classes([IsAuthenticated])` only proves the caller has a valid identity. `Order.objects.get(pk=order_id)` fetches any order by its numeric ID, so changing the URL from `/api/orders/42` to `/api/orders/43` returns someone else's data. The serializer returns every model field, potentially exposing internal columns.

### Corrected: ownership check, minimal serializer, throttling, schema

```python
# CORRECTED - object-level authorization and explicit fields
from rest_framework.decorators import api_view, permission_classes, throttle_classes
from rest_framework.permissions import IsAuthenticated
from rest_framework.throttling import UserRateThrottle
from rest_framework.response import Response
from rest_framework import status
from django.shortcuts import get_object_or_404
from .models import Order
from .serializers import OrderPublicSerializer

class OrderDetailThrottle(UserRateThrottle):
    rate = "60/min"

@api_view(["GET"])
@permission_classes([IsAuthenticated])
@throttle_classes([OrderDetailThrottle])
def order_detail(request, order_id):
    # Filter by owner at query time: a missing or foreign order returns 404.
    order = get_object_or_404(Order, pk=order_id, owner=request.user)
    return Response(OrderPublicSerializer(order).data)
```

Why this is correct, line by line:

- `get_object_or_404(Order, pk=order_id, owner=request.user)` makes ownership part of the lookup. Another user's order simply does not match, so the endpoint returns 404 rather than leaking that the record exists.
- `OrderPublicSerializer` lists only the safe fields the client needs, addressing excessive data exposure (API3).
- `@throttle_classes([OrderDetailThrottle])` with `rate = "60/min"` limits repeated enumeration (API4/API6).
- `@permission_classes([IsAuthenticated])` still verifies identity at the first gate.

### Mass assignment, vulnerable and corrected

```python
# VULNERABLE: incoming JSON bound directly to the model
def update_profile(request):
    data = request.json()
    user = request.user
    for key, value in data.items():
        setattr(user, key, value)    # FLAW: attacker sends {"role": "admin"}
    user.save()
```

```python
# CORRECTED: explicit allowlist of editable fields
def update_profile(request):
    data = request.json()
    allowed = {"display_name", "timezone"}
    for key in allowed:
        if key in data:
            setattr(request.user, key, data[key])
    request.user.save()
    return {"updated": sorted(allowed.intersection(data))}
```

The vulnerable loop trusts every key the client supplies, so a crafted `role` field can grant privileges. The corrected version iterates an allowlist and ignores everything else.

### Verifying the fix in the lab

1. Log in as `labuser`, capture your own order ID, then request another user's order ID. The corrected endpoint must return 404.
2. Send a body containing `"role":"admin"` to the profile endpoint and confirm the field is ignored and the stored role is unchanged.
3. Send 100 requests in a minute and confirm responses become 429 with `Retry-After`.
4. Call an admin endpoint with a normal token and confirm 403.
5. Inspect the response JSON and confirm it contains only the documented fields.
6. Check the server log for corresponding `authorization.deny` and `rate_limit` events.

## Level 5: advanced considerations

- Central policy enforcement. API gateways and service meshes can enforce authentication, quotas, and schema checks before traffic reaches services, reducing the chance that one service forgets a check.
- Consistent 404 versus 403. Prefer 404 for foreign objects so the API does not reveal that another user's record exists. Use 403 when the resource exists but the operation is categorically forbidden.
- GraphQL considerations. GraphQL's flexibility creates new forms of resource abuse (deeply nested queries, batching). Apply query depth limits, complexity budgets, and persisted queries.
- Inventory management (API9). Maintain a registry of every API version, its owner, and its deprecation date. Remove old versions and undocumented debug endpoints; use API discovery tooling to find shadow APIs.
- SSRF defences (API7). Allowlist destination hosts and IP ranges, disable redirects, block link-local and private ranges such as `169.254.0.0/16`, and use a dedicated egress proxy.
- Third-party trust (API10). Validate and sanitise data returned by upstream APIs as though it were untrusted; a compromised partner should not become your breach.
- Testing. Include authorization tests in CI that iterate over users and objects and assert deny behaviour. Automated BOLA regression tests are far more valuable than a single manual check because ownership bugs reappear as endpoints grow.

---

## References

- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP, 2023. Accessed 2026-11-23.
- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html) — OWASP Cheat Sheet Series. Accessed 2026-11-23.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF, October 2012. Accessed 2026-11-23.
- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF, May 2015. Accessed 2026-11-23.
- [Django REST Framework documentation: Permissions and Throttling](https://www.django-rest-framework.org/api-guide/permissions/) — Django REST Framework, current version. Accessed 2026-11-23.
- [OWASP Web Security Testing Guide: Testing for Authorization](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/04-Authorization_Testing/) — OWASP, current version. Accessed 2026-11-23.
