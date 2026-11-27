---
title: Permission Middleware
module: Identity and Access Management
category: Authorization
difficulty: Intermediate
tags:
  - authorization
  - engineering
  - middleware
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Permission Middleware

> [!info]+ Key idea
>
> Permission middleware enforces function-level authorization before a handler runs. It centralizes checks on the request path, so new routes inherit protection instead of relying on each developer to remember a check.

## Introduction

Middleware is code that runs between the web server and the handler. It can inspect the request, build a security context, and stop the request before business logic executes. Authorization middleware is the natural place for function-level checks.

Middleware solves a practical problem. Handlers multiply over time. If every developer must remember a role check, someone will forget. Middleware with deny-by-default behavior means a route is protected unless a developer explicitly opts out.

> [!important]+ Middleware does not solve object-level authorization
>
> Middleware knows the route and action. It usually does not know which record the request targets. Object-level checks still belong in handlers or data queries. See [[26-Resource-Ownership-Checks]] and [[18-IDOR-and-BOLA]].

## What middleware should do

A well-designed authorization middleware performs these steps.

1. Verify the session or token. This establishes the subject.
2. Load current attributes from trusted stores.
3. Build an immutable security context.
4. Determine the required permission for the matched route.
5. Evaluate the decision.
6. Deny with a clear status when the decision is deny.
7. Attach the decision and reason for later logging.

Order matters. Verification must run before attribute loading. Attribute loading must run before evaluation. Handlers must not be able to mutate the context.

## Placement in the request pipeline

```mermaid
flowchart TD
  A["HTTP request"] --> B["TLS and parsing middleware"]
  B --> C["Authentication middleware"]
  C --> D{"Credential valid"}
  D -- No --> E["Return 401"]
  D -- Yes --> F["Context building middleware"]
  F --> G["Permission middleware"]
  G --> H{"Permission present"}
  H -- No --> I["Return 403 and log"]
  H -- Yes --> J["Handler with object-level check"]
  J --> K["Response"]
```

Explanation: permission middleware runs after context building and before the handler. A denial never reaches business logic.

## Design rules

1. Deny by default. An unmapped route is denied.
2. Use explicit permission names, such as `invoice.approve`.
3. Map routes to permissions in one place.
4. Keep the context immutable.
5. Fail closed when attribute stores are unavailable.
6. Return 401 for missing authentication and 403 for insufficient permission.
7. Log the decision with subject, action, route, and reason.
8. Do not log tokens, cookies, or personal data.

> [!note+] Status code choice
>
> 401 means authentication is missing or invalid. 403 means identity is known but permission is missing. Some APIs return 404 for both to avoid revealing resource existence. Choose one policy and apply it consistently.

## Django middleware example

Purpose: create middleware that requires a permission for mapped paths.

Prerequisites: a Django 5.x project with the auth app and server-side sessions.

Dependencies: Django. Install with `pip install "Django>=5.0,<6.0"`.

```python
# Synthetic Django permission middleware, no real credentials
from django.http import JsonResponse


PERMISSION_FOR_PREFIX = {
    "/api/admin/": "admin.access",
    "/api/reports/": "report.read",
}


class PermissionMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        path = request.path
        required = None
        for prefix, permission in PERMISSION_FOR_PREFIX.items():
            if path.startswith(prefix):
                required = permission
                break

        if required is not None:
            user = getattr(request, "user", None)
            if user is None or not user.is_authenticated:
                return JsonResponse({"error": "authentication required"}, status=401)
            if required not in user.permissions:
                return JsonResponse({"error": "permission denied"}, status=403)

        return self.get_response(request)
```

Explanation: the middleware maps path prefixes to permissions. It denies anonymous and unauthorized callers before the view runs. Purpose: function-level enforcement in one place.

Expected output: 401 for anonymous callers on mapped paths; 403 for users without the permission; normal view response otherwise.

Common errors: using `startswith` with an overly broad prefix such as `/api`; skipping the authentication check; allowing unmapped paths by default when they should be protected.

Security considerations: keep the map under version control and review it when routes are added. Log denials with the path and subject.

Limitations: prefix matching is coarse. Use framework route names where possible. Object-level checks remain in views.

Testing: use Django's test client with synthetic users. Assert each status code.

## DRF permission classes

DRF permission classes are the framework-native form of middleware for API views.

```python
# Synthetic DRF permission class, no real credentials
from rest_framework.permissions import BasePermission


class HasMappedPermission(BasePermission):
    message = "You may not call this function."

    def has_permission(self, request, view):
        required = getattr(view, "required_permission", None)
        if required is None:
            return False
        return required in request.user.permissions
```

Explanation: a view without `required_permission` is denied. Purpose: deny by default for function access.

Expected output: 403 when the permission is missing.

Common errors: setting default permission to `AllowAny`; forgetting to set `required_permission` on a new view.

Limitations: object-level checks need `has_object_permission`.

## Express middleware example

Purpose: enforce role checks before handlers.

Prerequisites: Node.js with Express and earlier authentication middleware.

Dependencies and installation: `npm install express`.

```javascript
// Synthetic Express permission middleware, no real secrets
const ROLE_FOR_ROUTE = Object.freeze({
  "GET /api/reports": "report.reader",
  "POST /api/admin/users": "admin",
});

function requirePermission(req, res, next) {
  const key = `${req.method} ${req.route ? req.route.path : req.path}`;
  const required = ROLE_FOR_ROUTE[key];

  if (required === undefined) {
    return res.status(403).json({ error: "route not authorized" });
  }
  if (!req.ctx || !req.ctx.roles.includes(required)) {
    return res.status(403).json({ error: "permission denied" });
  }
  return next();
}

app.use(requirePermission);
```

Explanation: the map uses the route path from Express rather than the raw URL. Purpose: central function-level enforcement.

Expected output: 403 for unmapped or unauthorized routes; handler execution otherwise.

Common errors: using the raw path so identifiers break the key; allowing unmapped routes.

Security considerations: apply the middleware before routers that contain protected endpoints. Keep a separate list of intentionally public routes.

Limitations: this example checks roles only. Add object checks in handlers.

Testing: assert 403 for a reader calling an admin route and 200 for an admin.

## Common pitfalls

1. Placing middleware after the handler.
2. Applying it to one router but not another.
3. Using a wildcard that excludes protected paths.
4. Trusting a role header set by the client.
5. Returning a helpful error that reveals internal route names.
6. Logging full request bodies.
7. Letting the context be mutated by downstream code.

## Testing strategy

Write tests that enumerate registered routes and assert each protected route denies a low-privilege subject. This catches routes added without permission mapping.

```python
# Synthetic route inventory test
def test_all_admin_routes_deny_reader(reader_client):
    admin_routes = ["/api/admin/users", "/api/admin/settings"]
    for path in admin_routes:
        response = reader_client.get(path)
        assert response.status_code in (403, 404)
```

Explanation: the test iterates admin routes. Purpose: prevent a new route from shipping without a check.

Expected output: all assertions pass.

Security considerations: keep routes synthetic and the client in a test environment.

## Summary

Permission middleware centralizes function-level authorization before handlers run. Verify identity, build an immutable context, map routes to permissions, deny unmapped routes, and log decisions. Use Django middleware, DRF permission classes, or Express middleware depending on the stack. Remember that middleware cannot check object ownership. Pair it with object-level checks in handlers and data queries.

## Design Patterns

Middleware can be implemented as a global filter, a router-level guard, or a framework permission class. A global filter catches more routes but needs an explicit public list. A router-level guard is simpler to reason about but can be missed on new routers.

Choose one primary pattern and apply it consistently. Mixed patterns create gaps.

> [!important+] Public routes must be explicit
>
> Keep a short, reviewed list of public routes. A route that is not on the list must be protected.

## Ordering Guarantees

Authentication must run before permission middleware. Context building must run before evaluation. Logging should record the decision even when a handler fails.

Document the order in code comments and tests. A reordering that seems harmless can bypass checks.

## Error Handling

A permission denial should produce a consistent response. Use 401 for missing authentication and 403 for insufficient permission. Return the same body shape across routes so clients can handle it.

Log the reason internally. Do not expose internal role names in the response.

## Common Mistakes and Misconceptions

Mistake one: applying middleware after the handler.

Mistake two: trusting a role header.

Mistake three: allowing unmapped routes.

Mistake four: logging full request bodies.

Mistake five: assuming middleware covers object ownership.

## Review Questions

1. What are the stages of authorization middleware?
2. Which pattern catches more routes?
3. Why must public routes be explicit?
4. What status code fits a missing role?

## Additional Practical Example: Public Route Guard

```python
# Synthetic public route guard, no real credentials
PUBLIC = frozenset({"/api/health", "/api/status"})


def requires_auth(path):
    return path not in PUBLIC
```

Explanation: the guard denies by default. Purpose: protect new routes automatically.

Expected output: a boolean.

Testing: assert a health path is public and an unknown path requires auth.

## References

- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [OWASP REST Security Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/REST_Security_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [Django middleware documentation](https://docs.djangoproject.com/en/5.2/topics/http/middleware/) — Django Software Foundation. Accessed 2026-11-27.
- [Django REST Framework permissions](https://www.django-rest-framework.org/api-guide/permissions/) — DRF. Accessed 2026-11-27.
- [Express middleware guide](https://expressjs.com/en/guide/using-middleware.html) — OpenJS Foundation. Accessed 2026-11-27.
- [CWE-862: Missing Authorization](https://cwe.mitre.org/data/definitions/862.html) — MITRE. Accessed 2026-11-27.
