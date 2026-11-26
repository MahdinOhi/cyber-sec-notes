---
title: Broken Access Control on the Web
aliases:
  - Broken Access Control
  - Authorization Failures
tags:
  - web-security
  - access-control
  - owasp-a01
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Broken Access Control on the Web

> [!info]+ Key idea
>
> Broken access control lets a user do something they are not allowed to do. Authentication proves who the user is; authorization decides what they may do. In the OWASP Top 10 2025 this risk is category A01 Broken Access Control, the highest-ranked category.

## 1. Definition and purpose

Access control is the set of rules that limits what an authenticated user can see and change. A broken access control flaw means those rules are missing, incomplete, or enforced in the wrong place.

A simple example: a URL such as `/invoice/1042` shows an invoice. User Alice may view invoice 1042. If the server does not check that the invoice belongs to Alice, any logged-in user can change the number and read someone else's invoice. The user is authenticated, but authorization is broken.

> [!note+] Two related terms
>
>Authentication answers "who are you?" Authorization answers "what may you do?" This note covers authorization. See [[Broken-Authentication-Web]] for identity proof.

### Why it ranks first

OWASP placed Broken Access Control at A01 in both the 2021 and 2025 Top 10. It stays at the top because it is common, easy to exploit, and often high impact. Automated scanners struggle to find it because a request from an attacker looks like a normal request from a valid user.

## 2. Fundamentals: the access control model

Most web applications use one of two models.

- Role-based access control (RBAC): permissions are attached to roles such as `user`, `manager`, and `admin`. A user holds one or more roles.
- Attribute-based access control (ABAC): decisions use attributes such as the user's department, the object owner, the time, and the request context.

Both models need two kinds of checks.

1. Vertical checks: does this user have the role or level required for this function? An ordinary user must not reach an administrator function.
2. Horizontal checks: does this user own or have permission for this specific object? Alice must not read Bob's record even though both are ordinary users.

```mermaid
flowchart TD
  A["Request arrives"] --> B["Authentication middleware identifies user"]
  B --> C["Function-level check: role allowed?"]
  C -->|No| D["Return 403"]
  C -->|Yes| E["Object-level check: user owns object?"]
  E -->|No| D
  E -->|Yes| F["Execute action"]
  F --> G["Log the decision"]
```

The diagram shows two gates. Many applications implement only the first gate, or neither. Both are required.

### Deny by default

A strong access control system denies access unless a rule explicitly allows it. This is called default deny. A weak system allows access unless a rule blocks it. Default deny is safer because a new endpoint or object type is protected until someone grants access.

## 3. Technical internals: where checks belong

Access control belongs at a trust boundary, close to the resource. In a typical application the layers are:

1. Gateway or reverse proxy: coarse checks, such as requiring a token for any `/api/` path.
2. Application middleware: role checks and route protection.
3. Controller or handler: object-level checks against the requested record.
4. Data layer: row-level security or queries scoped to the current tenant.

Checks at the outer layers are convenience. Checks near the data are the real defence. A handler that relies only on a hidden button in the interface has no access control at all, because an attacker can call the endpoint directly. See [[Missing-Authorization-Checks]].

### Common failure patterns

- Relying on client-side checks such as hiding a link or disabling a button.
- Checking a role once at login and storing it in a cookie that the user can edit.
- Using a sequential identifier and assuming nobody will change it. See [[IDOR]] and [[BOLA-Web]].
- Forgetting to check a new endpoint added in a later release.
- Trusting a parameter such as `isAdmin=true` supplied by the client.
- Enforcing tenancy only in the user interface, not in queries. See [[Multi-Tenant-Isolation-Failures]].

## 4. Root cause and affected components

The root cause is making an authorization decision at the wrong layer or not making one at all. Developers often assume that if a user reached a page, they must be allowed to be there. Attackers do not follow the intended navigation.

Affected components:

- Routing and middleware: no central policy enforcement.
- Handlers: object identifiers used directly in queries without ownership checks.
- Data access layer: queries that select by identifier alone.
- Administrative endpoints: reachable by ordinary users. See [[Insecure-Administrative-Endpoints]].
- Frontend: permissions used only for display.
- Caching: a response cached for one user served to another.

## 5. Prerequisites and impact

The attacker needs an authenticated account, often a low-privilege one. They may need to guess or enumerate object identifiers. In cloud and multi-tenant systems, they may need a valid token for a different tenant.

Impact includes reading or modifying another user's data, performing privileged actions, and accessing administrative functions. In severe cases, the attacker creates a new administrator account or exports the whole database. Broken access control can also violate privacy regulations because it exposes personal data.

## 6. Request and response flow

Illustrative vulnerable request:

```http
GET /api/orders/8812 HTTP/1.1
Host: 127.0.0.1:3000
Authorization: Bearer alice-token
```

If the server returns order 8812 without checking that Alice owns it, the control is broken. The correct server queries with both the order identifier and the owner:

```sql
SELECT * FROM orders WHERE id = %s AND user_id = %s;
```

The second bound parameter is the authenticated user's identifier. A query that returns no row produces a `404` or `403`. These examples are illustrative and use a local lab host.

## 7. Detection

Testing in an authorized lab:

1. Create two dummy users with separate objects.
2. Log in as user one and request an object identifier belonging to user two.
3. Confirm the server denies the request.
4. Log in as a low-privilege user and call each administrative endpoint directly.
5. Change role-related parameters in requests and confirm the server ignores them.
6. Try accessing a feature by its direct uniform resource locator (URL) rather than through the interface. See [[Forced-Browsing]].
7. Send fields that the interface does not expose and confirm the server rejects them. See [[Mass-Assignment]].

Illustrative Python check:

```python
# Illustrative only. Local lab with two dummy accounts.
import requests
alice = requests.Session()
bob = requests.Session()
alice.post("http://127.0.0.1:3000/login", data={"u": "alice", "p": "labpass"})
bob.post("http://127.0.0.1:3000/login", data={"u": "bob", "p": "labpass"})
bob_id = 8812                      # an object owned by bob
r = alice.get(f"http://127.0.0.1:3000/api/orders/{bob_id}")
print(r.status_code)               # expect 403 or 404
```

A `200` with Bob's data confirms a broken control. Use only objects you created in the lab.

## 8. Prevention and mitigation

### Prevention

- Enforce deny by default at every endpoint.
- Centralize authorization in middleware or a policy layer so new routes inherit it.
- Check object ownership in the data query, not only in application code.
- Never trust client-supplied role or owner parameters.
- Use opaque or random identifiers to make enumeration harder, while remembering that obscurity is not authorization.
- Separate administrative endpoints and protect them with a strong role check.
- Add tenant filters to every query in multi-tenant systems.
- Test authorization in continuous integration with a two-user test suite.
- Log authorization failures and alert on repeated denials.

### Mitigation

When a flaw is found, patch the check at the data layer first, invalidate cached responses that may hold another user's data, review logs for past access, and notify affected users if required.

## 9. Practical implementation

### Vulnerable Express.js handler

```javascript
// VULNERABLE - lab demonstration only.
app.get("/api/orders/:id", async (req, res) => {
  const order = await db.orders.findById(req.params.id);
  res.json(order);                   // no owner check
});
```

### Corrected Express.js handler

```javascript
// CORRECTED - scope the query to the authenticated user.
app.get("/api/orders/:id", async (req, res) => {
  const order = await db.orders.findOne({
    where: { id: req.params.id, userId: req.session.userId }
  });
  if (!order) return res.status(404).json({ error: "not found" });
  res.json(order);
});
```

The query includes the owner. Returning `404` avoids confirming that the object exists. A `403` is also acceptable when existence is not sensitive.

### Vulnerable Django view

```python
# VULNERABLE - lab demonstration only.
from django.http import JsonResponse

def order_detail(request, order_id):
    order = Order.objects.get(pk=order_id)
    return JsonResponse({"amount": order.amount})
```

### Corrected Django view

```python
# CORRECTED - owner-scoped lookup.
from django.http import JsonResponse
from django.shortcuts import get_object_or_404

def order_detail(request, order_id):
    order = get_object_or_404(Order, pk=order_id, owner=request.user)
    return JsonResponse({"amount": order.amount})
```

`get_object_or_404` builds the owner condition into the query. Add a class-based view with `LoginRequiredMixin` and permission mixins for larger projects.

### Role check middleware

```javascript
// CORRECTED - central role gate for admin routes.
function requireRole(role) {
  return (req, res, next) => {
    if (!req.session.userId) return res.status(401).send("Login required");
    if (!req.session.roles.includes(role)) return res.status(403).send("Forbidden");
    next();
  };
}
app.use("/admin", requireRole("admin"));
```

Roles must come from the server-side session or a verified token, never from a request parameter.

## 10. Testing method

1. Start the local app with two dummy accounts and objects.
2. Run the cross-user request above.
3. Confirm each administrative route rejects the low-privilege user.
4. Add a new route in a test branch and confirm it inherits protection by default.
5. Confirm role claims in tokens are verified and not editable.
6. Confirm cached responses are keyed by user or not cached for private data.

Illustrative administrative probe:

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  -b lab-cookies.txt http://127.0.0.1:3000/admin/users
```

The cookie belongs to a low-privilege dummy user. Expect `403`. The value is illustrative.

## 11. Advanced considerations

Access control in microservices is harder because a request crosses several services. Propagate a verified identity and scopes with each call, and enforce checks in every service that owns data. Never assume an upstream service checked everything.

Object-level authorization is the API Security Top 10 2023 category API1 BOLA. Function-level authorization is API5. Both are detailed in `05-API-Security/` of this vault. Broken access control at the web layer and BOLA at the API layer are the same underlying problem seen from different angles.

Authorization tests belong in continuous integration. A small suite with two users and a handful of objects catches regressions when a developer adds a new endpoint. This is cheaper than finding the flaw in production.

> [!important]+ Key takeaway
>
>Authentication is not authorization. Check both the function and the object on every request, close to the data. Deny by default, centralize the policy, scope queries to the caller, and test with two accounts in every release.

## 12. Summary

Broken access control allows actions beyond a user's permissions. It is OWASP Top 10 2025 A01. Root causes include missing checks, client-side enforcement, unscoped queries, and trusting client parameters. Detect with two-account tests and direct endpoint calls. Prevent with default deny, centralized policy, owner-scoped queries, and role gates. Test locally with dummy users.

## Background and standards context

Access control has been a core security concept since the earliest multi-user systems. The web initially underdeveloped it because early sites mostly served public content. As applications began to hold personal and financial data, authorization became essential. It remains the most common serious web flaw.

OWASP ranked Broken Access Control first in both the 2021 and 2025 Top 10. In the 2025 release it is A01. The ranking reflects frequency and impact: a single missing check can expose every record in a system. The OWASP Access Control Cheat Sheet and the API Security Top 10 2023 provide complementary guidance for web and API implementations.

The term covers several related failures. Missing checks, insecure direct object references, forced browsing, and privilege escalation all appear under this umbrella. [[IDOR]], [[BOLA-Web]], [[Privilege-Escalation-Web]], and [[Forced-Browsing]] in this section describe each pattern in detail.

## Worked example in a local lab

A lab application has two users and a set of order records. A student logs in as the first user and requests an order identifier belonging to the second. The vulnerable handler returns the order. The student then calls an administrative export route with the same account and gets the full user list.

After the fix, the order query includes the owner and the administrative route carries a role gate. Both requests are denied. The student repeats the test with a changed HTTP method and confirms the denial still holds.

Illustrative cross-user test:

```python
# Illustrative only. Local lab.
import requests
h = {"Authorization": "Bearer alice-lab-token"}
for url in ["http://127.0.0.1:3000/api/orders/8812",
            "http://127.0.0.1:3000/admin/users"]:
    print(url, requests.get(url, headers=h).status_code)
```

Expected results are 404 or 403 for both. Values are illustrative lab data.

## Policy architecture

A scalable design centralises authorization. A policy layer answers questions such as "may this user read this object?" and "may this user call this function?". Handlers ask the policy layer rather than implementing rules independently. This reduces drift when new endpoints are added.

Deny by default is the guiding principle. A new route should be inaccessible until a policy allows it. Frameworks that apply policies to route groups help because new routes inherit protection. Base classes with permission mixins serve the same purpose in Django.

Roles come from server-side state. A role stored in an editable cookie or an unverified token is not a control. Reload roles after changes so a demoted user loses access promptly. Reference `Authentication-Security/Session-Revocation-and-Monitoring.md` in this vault.

## Testing strategy

Authorization tests need two accounts at minimum. One test asserts that a user can access their own object. A second asserts that the same user cannot access another user's object. A third asserts that a low-privilege user cannot call an administrative route. These three tests catch most regressions.

Include tests for every HTTP method supported by a route. A GET may be protected while a DELETE is not. Include tests for nested resources and bulk endpoints, where checks are often forgotten.

Run these tests in continuous integration. Manual review is unreliable at scale. A small matrix of user, action, and object can generate dozens of checks cheaply.

## Common mistakes and misconceptions

- Treating authentication as authorization.
- Hiding a link and assuming the endpoint is protected.
- Checking a role once at login and never refreshing it.
- Trusting a role parameter in the request body.
- Scoping only the parent object in a nested resource.
- Forgetting bulk, export, and search endpoints.

## Defence in depth checklist

1. Deny by default on every route.
2. Centralise policy decisions in middleware or a policy service.
3. Scope data queries to owner and tenant.
4. Check both function-level and object-level permission.
5. Derive identity and role from verified state.
6. Cover every method and nested resource in tests.
7. Log denials and alert on repeated attempts.
8. Review new routes for inherited protection in code review.

## Deployment and operational notes

Authorization failures often appear when a new endpoint is added. A policy that applies by default to a route group is the most reliable defence. A developer who copies an existing route into the group inherits protection without remembering a decorator.

Automated tests should encode the permission matrix. A small set of actors, actions, and objects can generate dozens of checks. Run them on every change. Manual review of hundreds of routes is not reliable.

Logging decisions helps incident response. Record the actor, action, object, and result for denials. A burst of denials from one account may be an attack in progress.

## Trade-offs and residual risk

A central policy engine reduces drift but adds a dependency. If the engine is unavailable, does the system fail open or closed? Choose fail closed for security-sensitive decisions and design for availability.

Random object identifiers reduce casual scanning but do not authorize. A shared link or a log entry reveals them. Keep the ownership check as the control and treat randomness as a secondary measure.

## Review checklist

1. Deny by default on all routes.
2. Centralize policy decisions.
3. Scope queries to owner and tenant.
4. Check function and object permission separately.
5. Derive identity from verified state.
6. Cover every method and nested resource in tests.
7. Log and alert on repeated denials.
8. Review new routes for inherited protection.

## Deployment and operational notes

Authorization regressions are usually introduced by new code. A change that adds a route, a field, or a service is the highest-risk moment. Require an authorization section in every code review and a test in every pull request that touches routing or data access.

A permission matrix written in plain language helps reviewers. List actors, actions, and objects and mark allowed cells. Compare the matrix with the route table periodically. Gaps often reveal endpoints that were added without a decision.

Denials should be logged with enough context to investigate. Record the actor, action, object, and source address, but avoid logging sensitive object contents. Alert on clusters of denials rather than individual events.

## Trade-offs and residual risk

Central policy enforcement reduces drift but adds an availability dependency. Fail closed on security decisions and design the policy service for high availability. A short cache of decisions can reduce latency but must expire quickly after role changes.

Object checks cost a query on many requests. The cost is acceptable. A cross-user breach is far more expensive than an extra indexed lookup.

## Review checklist

1. Deny by default for new routes.
2. Apply policies to route groups.
3. Scope queries to owner and tenant.
4. Test with at least two actors.
5. Cover all methods and nested resources.
6. Log denials with context.
7. Compare the matrix with the route table.

## References

- [OWASP Top 10 2025: A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Access Control Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Access_Control_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/) — OWASP. 2023. Accessed 2026-11-26.
- [Django Authentication documentation](https://docs.djangoproject.com/en/5.2/topics/auth/) — Django Software Foundation. 2025. Accessed 2026-11-26.
- [Express.js middleware guide](https://expressjs.com/en/guide/using-middleware.html) — Express.js project. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Access control](https://portswigger.net/web-security/access-control) — PortSwigger. Accessed 2026-11-26.
- [NIST Special Publication 800-53: Access Control family](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — National Institute of Standards and Technology. Accessed 2026-11-26.
