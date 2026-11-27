---
title: Broken Function Level Authorization
module: Identity and Access Management
category: Authorization
difficulty: Intermediate
tags:
  - authorization
  - vulnerability
  - bfla
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Broken Function Level Authorization

> [!info]+ Key idea
>
> Broken function level authorization happens when an application allows a user to call a function that belongs to a higher role. The check is missing on the endpoint, not on the object. OWASP calls this BFLA in the API Security Top 10.

## Introduction

Object-level authorization answers "may this user access this record?". Function-level authorization answers "may this user call this operation at all?". Both are required. A system can have perfect object checks and still fail if an administrative endpoint has no role check.

OWASP lists Broken Function Level Authorization as API5 in the 2023 API Security Top 10. The common weakness identifier is CWE-862, Missing Authorization.

> [!warning+] Authorized practice only
>
> Use a lab application you own. Never probe administrative endpoints on a production system without written permission.

## How BFLA differs from IDOR

| Aspect | IDOR / BOLA | BFLA |
|---|---|---|
| Missing check | On the object | On the function or route |
| Attacker changes | Object identifier | Endpoint path, method, or parameter |
| Typical result | Read or edit another user's record | Perform an admin action |
| Example | `/api/invoices/999` | `POST /api/admin/users` |

A single endpoint can suffer both flaws. An admin export route may lack a role check and also accept any document identifier.

## Common patterns

1. Administrative routes with no role check.
2. Hidden endpoints discovered through JavaScript bundles, documentation, or error messages.
3. HTTP method substitution. A route checks GET but accepts PUT or DELETE.
4. Alternate content types. A JSON endpoint has a protected path but a CSV export path is open.
5. Internal API versions left exposed, such as `/api/v1/admin` and `/api/v2/admin`.
6. Debug or maintenance endpoints in production builds.
7. Client-side role checks with no server counterpart.

> [!important]+ Hiding UI elements is not a security control
>
> Removing an admin link from the menu does not remove the route. An attacker can read the client bundle, guess conventional paths, or use the application as a normal user and replay a captured request with a modified path. Enforce the role on the server for every handler.

## Attack flow

```mermaid
flowchart TD
  A["Attacker signs in as a normal user"] --> B["Session is valid"]
  B --> C["Attacker discovers an admin route"]
  C --> D["Send request directly with the normal session"]
  D --> E["Server checks session only"]
  E --> F{"Role check present"}
  F -- No --> G["Function executes with admin effect"]
  F -- Yes --> H{"Role is admin"}
  H -- No --> I["Return 403"]
  H -- Yes --> G
```

Explanation: the session check is necessary but not sufficient. The role check must apply to the function. A correct design adds the missing gate.

## Discovery techniques used by attackers

In an authorized test, an engineer may:

- Review client-side JavaScript for route strings.
- Read public API documentation and OpenAPI specifications.
- Try conventional paths such as `/admin`, `/api/admin`, and `/internal`.
- Change HTTP methods on a known route.
- Inspect error messages that reveal route names.
- Compare responses between low-privilege and high-privilege accounts.

These are valid in a lab. They are not valid against systems without permission.

## Root causes

1. Security through obscurity. The team assumes hidden routes are safe.
2. Middleware applied to some routers but not others.
3. Role checks placed in the client.
4. New endpoints added without a security review.
5. Shared route prefixes with inconsistent protection.
6. Default allow when a role lookup fails.
7. Missing method restrictions on handlers.

## Engineering fix: central function-level authorization

The safest approach applies authorization in middleware before handlers run. A central deny rule catches new routes by default.

### Express example

```javascript
// Synthetic Express function-level check, no real secrets
const ROLE_FOR_ACTION = Object.freeze({
  "GET /api/reports": "reader",
  "POST /api/admin/users": "admin",
  "DELETE /api/admin/users/:id": "admin",
});

function requireFunctionRole(req, res, next) {
  const key = `${req.method} ${getRoutePattern(req)}`;
  const required = ROLE_FOR_ACTION[key];

  // Deny by default: unknown routes are not automatically allowed.
  if (required === undefined) {
    return res.status(403).json({ error: "route not authorized" });
  }
  if (!req.ctx || !req.ctx.roles.includes(required)) {
    return res.status(403).json({ error: "role required" });
  }
  return next();
}
```

Purpose: require an explicit role mapping for protected routes.

Prerequisites: Node.js with Express and earlier authentication middleware that sets `req.ctx`.

Dependencies and installation: `npm install express`.

Explanation: `getRoutePattern` stands for a helper that returns the matched route pattern rather than the raw path. The map states the required role for each action. An unmapped route is denied. This default protects new admin routes if developers forget to add them, though it will also block new public routes until they are mapped.

Expected output: 403 for missing role or unmapped route; handler execution for an allowed role.

Common errors: using the raw URL path in the key, which breaks with identifiers; returning `next()` when the map has no entry; trusting roles from a request header.

Security considerations: log the action, subject, and decision. Alert on repeated 403 responses to admin routes by one subject.

Limitations: this example protects function-level access only. Object-level checks remain in handlers.

Testing: assert 403 for a reader calling the admin route and handler execution for an admin. Add a test that a newly registered unmapped route is denied.

### Django REST Framework example

DRF permission classes enforce function-level rules. Use a default permission class so every view is protected unless explicitly marked public.

```python
# Synthetic DRF default permission, no real credentials
from rest_framework.permissions import BasePermission


class RequireMappedRole(BasePermission):
    message = "Your role may not call this function."

    def has_permission(self, request, view):
        required = getattr(view, "required_role", None)
        if required is None:
            return False
        return required in request.user.roles


class AdminUsersView:
    permission_classes = [RequireMappedRole]
    required_role = "admin"
```

Explanation: a view without `required_role` is denied. Purpose: deny by default for function access.

Expected output: 403 for users without the mapped role.

Common errors: setting permission classes to `AllowAny` on admin views; placing the role check in the serializer.

Limitations: object-level checks need `has_object_permission`. See [[18-IDOR-and-BOLA]].

## Verification checklist

For every endpoint in the application, answer these questions.

1. What function does it perform?
2. Which role may call it?
3. Where is that role checked on the server?
4. What happens if the role lookup fails?
5. Are all HTTP methods restricted?
6. Is there an alternate path, version, or content type?
7. Is the route denied by default when no rule exists?

A route that cannot answer question three is a finding.

## Detection and monitoring

Log every administrative action with subject, action, object, and outcome. Alert on:

- Calls to admin routes by subjects without admin roles.
- A spike in 403 responses on a single route.
- Use of deprecated API versions.
- Access to debug or maintenance endpoints.

See [[31-Authorization-Audit-Logging]]. Pair monitoring with scheduled route inventories so new endpoints are reviewed.

## Summary

Broken function level authorization lets a user call an operation reserved for a higher role. It differs from IDOR because the missing check is on the function, not the object. Hidden buttons and links do not help. Apply role checks in server middleware, deny unmapped routes by default, restrict HTTP methods, and keep deprecated versions out of production. Inventory every route and test each with low-privilege and high-privilege synthetic accounts.

## Standards Mapping

OWASP API Security Top 10 lists Broken Function Level Authorization as API5. CWE-862 covers missing authorization. The failure is at the function boundary, not the object boundary.

## Endpoint Discovery

Attackers find hidden functions through client bundles, API specifications, error messages, and conventional paths. A documented endpoint is not safe merely because it is documented. It still needs a role check.

In an authorized test, enumerate routes from the application itself. Compare the route inventory with the permission map. Any protected route without a mapping is a finding.

## HTTP Method Handling

A route may restrict GET but accept PUT or DELETE through a different handler. Test every method on every protected path. Also test alternate content types and alternate API versions.

> [!warning+] Deprecated versions
>
> An old API version often lacks newer checks. Remove it or apply the same middleware.

## Design Rules for Administrative Functions

Administrative functions deserve separate protection. Use a distinct role, require step-up authentication, log every use, and alert on use by unexpected subjects. Keep administrative routes in a separate router with mandatory middleware.

## Common Mistakes and Misconceptions

Mistake one: placing the role check in the client.

Mistake two: applying middleware to one router but not another.

Mistake three: allowing unmapped routes.

Mistake four: forgetting custom actions on a viewset.

Mistake five: treating a hidden route as protected.

## Review Questions

1. How does BFLA differ from IDOR?
2. How do attackers discover hidden endpoints?
3. Why test every HTTP method?
4. What extra controls do administrative functions need?
5. Why should unmapped routes deny?

## Additional Practical Example: Route Map Test

```python
# Synthetic route map test, no real credentials
def unmapped_protected_routes(routes, permission_map):
    return [r for r in routes if r.protected and r.key not in permission_map]
```

Explanation: the function lists protected routes without a permission mapping.

Expected output: a list of routes.

Testing: add a synthetic unmapped route and assert it is returned.

## References

- [OWASP API Security Top 10: API5 Broken Function Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa5-broken-function-level-authorization/) — OWASP. 2023. Accessed 2026-11-27.
- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [OWASP REST Security Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/REST_Security_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [CWE-862: Missing Authorization](https://cwe.mitre.org/data/definitions/862.html) — MITRE. Accessed 2026-11-27.
- [Express middleware guide](https://expressjs.com/en/guide/using-middleware.html) — OpenJS Foundation. Accessed 2026-11-27.
- [Django REST Framework permissions](https://www.django-rest-framework.org/api-guide/permissions/) — DRF. Accessed 2026-11-27.
