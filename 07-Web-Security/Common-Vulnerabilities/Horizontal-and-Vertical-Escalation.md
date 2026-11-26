---
title: Horizontal and Vertical Privilege Escalation
aliases:
  - Horizontal Escalation
  - Vertical Escalation
tags:
  - web-security
  - access-control
  - authorization
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Horizontal and Vertical Privilege Escalation

> [!info]+ Key idea
>
> Horizontal escalation means acting as another user at the same permission level. Vertical escalation means reaching a higher permission level. Both are access control failures, but they need different checks: horizontal requires object ownership, vertical requires a role or function check.

## 1. Definition and purpose

Privilege escalation has two directions, and naming them helps choose the right defence.

- Horizontal escalation: Alice uses a feature on Bob's data while both are ordinary users. The permission level is unchanged; the target object is wrong.
- Vertical escalation: Alice, an ordinary user, reaches an administrator function. The level changes.

> [!note]+ Remember the two gates
>
>Horizontal escalation is stopped by object-level authorization. Vertical escalation is stopped by function-level authorization. A secure request passes both gates, as shown in [[Broken-Access-Control-Web]].

### Why the distinction matters

Teams often fix one direction and miss the other. Adding an admin role check stops vertical escalation but does not stop Alice from reading Bob's invoice. Adding an ownership check stops horizontal escalation but does not stop Alice from calling an admin export route. Testing must cover both.

## 2. Fundamentals: permissions as a matrix

Access control can be pictured as a matrix. Rows are users or roles. Columns are objects and functions. Each cell says allow or deny.

- Horizontal movement goes along a row, from one object to another at the same level.
- Vertical movement goes down a column, from a low-level user to a higher role.

```mermaid
flowchart TD
  A["Authenticated user"] --> B{"Function level allowed?"}
  B -->|No| C["Vertical escalation blocked"]
  B -->|Yes| D{"Object owned by user?"}
  D -->|No| E["Horizontal escalation blocked"]
  D -->|Yes| F["Request allowed"]
```

The diagram shows that both decisions are independent. A failure in either branch permits escalation.

## 3. Technical internals: horizontal escalation

Horizontal escalation almost always involves an object identifier.

### Changing an identifier

Alice requests `/profile/514` when her own profile is `/profile/513`. If the server queries by identifier alone, she sees Bob's profile. This is the pattern described in [[IDOR]] and [[BOLA-Web]].

### Reusing a shared link

Random identifiers slow scanning but a link shared in a chat or a log still reveals the object. The server must check ownership even when the identifier is unguessable.

### Acting on relationships

An endpoint such as `/teams/7/members/19` may check that member 19 is valid but not that team 7 belongs to the caller. The relationship itself is the object to authorize.

### Writing, not just reading

Horizontal escalation can change data. If Alice can send `PATCH /orders/902` for Bob's order, she may change a delivery address. Write paths deserve the same tests as read paths.

## 4. Technical internals: vertical escalation

Vertical escalation targets functions or roles.

### Hidden administrative routes

A route exists without a role check because the interface hides it. An attacker calls it directly. See [[Forced-Browsing]] and [[Insecure-Administrative-Endpoints]].

### Client-controlled role values

A `role` or `isAdmin` field in a request is accepted. See [[Mass-Assignment]] and [[Privilege-Escalation-Web]].

### Stale role claims

A token issued before a demotion still carries an administrator role. The application trusts the token without checking current server state. See [[JWT-Implementation-Mistakes]].

### Method confusion

A `GET` request is blocked but the same action through `POST` or a different content type is allowed. Check authorization for every method and route variant.

### Admin features in ordinary endpoints

An endpoint may expose privileged behaviour only when a flag is set, such as `?debug=true` or a body field `internal=true`. Treat every parameter as untrusted.

## 5. Root cause and affected components

The root cause is an incomplete authorization model. The application checks identity but not the full permission matrix for each request.

Affected components:

- Object handlers that query by identifier alone.
- Route middleware that checks only "logged in".
- Token verification that ignores role freshness.
- Role management endpoints without strong protection.
- Frontend permission flags used as server-side controls.

## 6. Prerequisites and impact

The attacker needs an authenticated account. Horizontal escalation additionally needs a target identifier. Vertical escalation may need only knowledge of a route or a parameter.

Horizontal impact is privacy loss and data modification for one or many peers. Vertical impact is broader: an elevated user can reach administrative functions, export all data, and create persistence. Both can violate regulations when personal data is exposed.

## 7. Detection and testing

Testing horizontal escalation:

1. Create two dummy users with objects.
2. Log in as user one and use user two's identifiers across read, write, and delete.
3. Confirm denial for each.
4. Test nested resources and bulk endpoints.
5. Confirm a random identifier still requires ownership.

Testing vertical escalation:

1. Log in as a low-privilege user.
2. Call every administrative route directly.
3. Send role fields in registration and profile updates.
4. Try route variants and HTTP methods.
5. Demote a user in the lab and confirm their next request loses elevated access.

Illustrative Python test covering both:

```python
# Illustrative only. Local lab with alice, bob, and an admin route.
import requests
alice = {"Authorization": "Bearer alice-lab-token"}

bob_object = 903
h = requests.get(f"http://127.0.0.1:3000/api/notes/{bob_object}", headers=alice)
v = requests.get("http://127.0.0.1:3000/admin/users", headers=alice)
print("horizontal:", h.status_code)   # expect 403 or 404
print("vertical  :", v.status_code)   # expect 403
```

The values are illustrative lab tokens and identifiers.

## 8. Prevention and mitigation

### Prevention

- Apply object ownership checks to every object endpoint for horizontal defence.
- Apply role or function checks to every privileged route for vertical defence.
- Derive identity and role from verified server-side state.
- Refresh or revoke tokens after role changes.
- Deny by default for new routes and parameters.
- Use allowlists for fields that may be updated.
- Add two-user and two-role tests to continuous integration.
- Log and alert on repeated authorization denials.

### Mitigation

Patch the missing gate, invalidate affected sessions, audit actions taken with the wrong permission, and notify users if data was exposed.

## 9. Practical implementation

### Vulnerable Express.js pair

```javascript
// VULNERABLE - lab demonstration only.
app.get("/api/notes/:id", async (req, res) => {
  res.json(await db.notes.findByPk(req.params.id));       // horizontal gap
});

app.get("/admin/users", async (req, res) => {
  res.json(await db.users.findAll());                     // vertical gap
});
```

### Corrected Express.js pair

```javascript
// CORRECTED - both gates.
app.get("/api/notes/:id", async (req, res) => {
  const note = await db.notes.findOne({
    where: { id: req.params.id, ownerId: req.auth.userId }
  });
  if (!note) return res.status(404).send("not found");
  res.json(note);
});

function requireAdmin(req, res, next) {
  if (!req.auth) return res.status(401).send("login required");
  if (!req.auth.roles.includes("admin")) return res.status(403).send("forbidden");
  next();
}

app.get("/admin/users", requireAdmin, async (req, res) => {
  res.json(await db.users.findAll());
});
```

The first route fixes horizontal escalation with an owner filter. The second fixes vertical escalation with a role gate. Roles must come from a verified token or server session.

### Django pattern

```python
# CORRECTED - object and role gates in Django REST Framework.
from rest_framework.generics import RetrieveAPIView, ListAPIView
from rest_framework.permissions import IsAdminUser

class NoteDetailView(RetrieveAPIView):
    serializer_class = NoteSerializer

    def get_queryset(self):
        return Note.objects.filter(owner=self.request.user)

class AdminUserListView(ListAPIView):
    serializer_class = UserSerializer
    permission_classes = [IsAdminUser]
    queryset = User.objects.all()
```

`get_queryset` stops horizontal escalation. `IsAdminUser` stops vertical escalation.

## 10. Testing method

1. Deploy the local app on `127.0.0.1` with three dummy users: two ordinary and one admin.
2. Run the cross-user and admin-route probes above.
3. Confirm both print forbidden or not-found codes.
4. Repeat with different HTTP methods.
5. Demote the admin in the lab and confirm the token loses access quickly.
6. Review code for any route that lacks a shared authorization decorator.

Illustrative command:

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  -H "Authorization: Bearer alice-lab-token" \
  http://127.0.0.1:3000/admin/users
```

Expect `403`. This targets only the lab host.

## 11. Advanced considerations

Multi-tenant systems add a third dimension: tenant isolation. A user may be an administrator inside their own tenant but must not reach another tenant's objects. See [[Multi-Tenant-Isolation-Failures]]. The check combines user, role, and tenant.

Authorization drift happens when a new endpoint is added without the usual middleware. Use framework conventions that apply policies by default, and add a test that enumerates routes and asserts each has an authorization requirement.

Relationship-based access control, sometimes called ReBAC, decides access from graph relationships such as "member of team" or "owner of folder". It handles horizontal cases that simple roles miss, but it needs a consistent policy engine to avoid scattered checks.

> [!important]+ Key takeaway
>
>Name the direction to pick the check. Horizontal needs an object owner filter. Vertical needs a role gate. Both are required on every request. Test with two users at the same level and one user at a higher level in every release.

## 12. Summary

Horizontal escalation reaches another user's objects; vertical escalation reaches higher functions. Both are access control failures under OWASP Top 10 2025 A01. Detect with cross-user identifiers and direct admin probes. Prevent with owner-scoped queries, role gates, verified server-side state, and automated tests. Mitigate by patching the gate and auditing past actions.

## Background and conceptual history

Security researchers have long separated privilege escalation into two directions. The vertical direction moves up a hierarchy of roles. The horizontal direction moves sideways between peers. The distinction is useful because the controls differ. Vertical escalation is stopped by function-level authorization. Horizontal escalation is stopped by object-level authorization.

Early web applications often implemented only one of the two. An administrator role check on a dashboard protected the vertical direction while leaving object queries unscoped, so any user could read a peer's record. Later applications added owner filters but forgot role gates on export routes. The pattern repeats because the two decisions are made in different parts of the codebase.

OWASP places both under A01 Broken Access Control in the 2025 Top 10. The API Security Top 10 2023 separates them into API1 Broken Object Level Authorization and API5 Broken Function Level Authorization. [[BOLA-Web]] and [[Privilege-Escalation-Web]] in this section cover each side in depth.

## Worked example in a local lab

A lab system has two ordinary users, Alice and Bob, and one administrator. A student logs in as Alice and requests Bob's note by identifier. The vulnerable handler returns it, demonstrating horizontal escalation. The student then calls an administrative user list route with Alice's session and receives all users, demonstrating vertical escalation.

After the fix, the note query includes the owner and the admin route carries a role gate. Both requests are denied. The student repeats the test with a different HTTP method on the admin route and confirms the denial still holds.

Illustrative two-gate test:

```python
# Illustrative only. Local lab.
import requests
h = {"Authorization": "Bearer alice-lab-token"}
for url in ["http://127.0.0.1:3000/api/notes/903",
            "http://127.0.0.1:3000/admin/users"]:
    r = requests.get(url, headers=h)
    print(url, r.status_code)
```

Expected results are 404 or 403 for both. Values are illustrative lab data.

## Access control matrices and policies

A permission matrix lists actors against actions and objects. Each cell says allow or deny. Horizontal movement crosses cells in the same row; vertical movement crosses rows. Writing the matrix down exposes gaps that code review misses.

A policy engine centralises these decisions. Handlers ask whether an actor may perform an action on an object. The engine returns allow or deny. This avoids scattered checks that drift as the application grows. Open Policy Agent is one example of a policy system; framework permission classes are a simpler alternative.

Default deny remains the guiding rule. A new route or object type should be inaccessible until a policy allows it. Group-based middleware helps because new routes inherit protection automatically.

## Testing both directions

A complete test suite needs three actors: two peers and one higher-privileged user. The peer test asserts that user one cannot reach user two's objects. The role test asserts that a peer cannot call administrative functions. A third test asserts that an administrator can perform legitimate actions, so the fix does not break normal work.

Include tests for every HTTP method and for nested resources. A mismatch between a parent owned by the caller and a child owned by someone else is a classic horizontal bypass. Add the suite to continuous integration.

## Comparison of the two directions

| Property | Horizontal | Vertical |
|---|---|---|
| Direction | Peer to peer | Low role to high role |
| Target | Object | Function or privilege |
| Main check | Ownership | Role or permission |
| Example | Reading another invoice | Calling admin export |
| Fix | Owner-scoped query | Role gate on route |

The table makes the distinct controls clear. Both are required on every request that touches data or performs an action.

## Common mistakes and misconceptions

- Fixing only one direction and assuming the other is covered.
- Hiding a privileged link instead of adding a role gate.
- Scoping reads but not writes or deletes.
- Trusting a role claim in a client-supplied token without verification.
- Using a cookie flag for role instead of server-side state.
- Forgetting to refresh roles after a demotion.

## Defence in depth checklist

1. Apply an object owner filter to every object endpoint.
2. Apply a role gate to every privileged route.
3. Derive identity and role from verified server state.
4. Refresh or revoke tokens after role changes.
5. Deny by default for new routes.
6. Test with two peers and one administrator in every release.
7. Check nested objects at each level.
8. Log and alert on repeated authorization denials.

## Deployment and operational notes

Write the permission matrix before implementing the checks. It exposes gaps that code review misses. Compare it with the route table after each release.

Tests need three actors: two peers and one higher-privileged user. The peer test covers object ownership. The role test covers privileged functions. A third test confirms legitimate administrative work still succeeds.

Nested resources need checks at each level. A parent owned by the caller with a child owned by someone else is a classic bypass.

## Trade-offs and residual risk

A central policy engine reduces drift but adds a dependency. Fail closed for security decisions and design for availability. A short decision cache can help performance but must expire after role changes.

Random identifiers slow enumeration but do not authorize. Keep the ownership and role checks as the controls.

## Worked observation

In the lab, request a peer's object and an administrative route with the same low-privilege token. Both should be denied after the fix. Then try a different method on the admin route and a mismatched parent and child. These four checks cover the common gaps.

## Review checklist

1. Apply owner filters to object endpoints.
2. Apply role gates to privileged routes.
3. Derive identity from verified state.
4. Refresh roles after changes.
5. Deny by default.
6. Test with two peers and one administrator.
7. Check nested objects at each level.
8. Log and alert on repeated denials.

## Detailed review notes

Privilege escalation has two directions, and naming them correctly leads to the right control. Horizontal escalation means a user reaches another user's object at the same permission level. Vertical escalation means a user reaches a higher permission level or a privileged function. Confusing the two leads to fixes that address only half the problem.

Horizontal escalation almost always involves an object identifier. The attacker changes a number or a token in a request and receives data that belongs to someone else. The fix is an ownership check in the query, so a foreign identifier returns no row. Nested resources need checks at each level, and bulk endpoints need the same filter applied to every item.

Vertical escalation targets functions. An administrative route may exist without a role check because the interface hides the link. A role field may be accepted from a request body. A token may carry a stale role after a demotion. Each of these lets a low-privilege user perform a high-privilege action. The fix is a server-side role gate on every privileged route and reliable role freshness.

A useful model is a matrix with actors as rows and actions and objects as columns. Each cell says allow or deny. Horizontal movement crosses cells in the same row; vertical movement crosses rows. Writing the matrix exposes gaps that a code review of individual handlers will miss. Compare it with the route table after each release.

Tests need three actors. Two peers at the same level test horizontal access. One higher-privileged user tests vertical access and confirms legitimate administrative work still succeeds. A fourth check uses a mismatched parent and child to cover nested resources. Together these four checks cover most regressions.

Central policy enforcement helps both directions. A policy layer answers whether an actor may perform an action on an object. Handlers ask the layer rather than implementing rules independently. Deny by default so a new route is inaccessible until a policy allows it. Fail closed if the policy service is unavailable.

Random identifiers slow enumeration but do not authorize anything. A leaked link or a log entry reveals them. Keep the ownership and role checks as the controls. Use random values only as a secondary measure to reduce casual scanning.

## Final note

Update the permission matrix when a new role is introduced. A role added without a matrix entry is likely to be missing checks in at least one handler. Review the diff alongside the route table.

## Final verification note

Keep the permission matrix next to the route table in the review checklist. A new route without a matrix entry is a strong signal that no authorization decision was made for it.

## References

- [OWASP Top 10 2025: A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/) — OWASP. 2023. Accessed 2026-11-26.
- [OWASP Access Control Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Access_Control_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Access control](https://portswigger.net/web-security/access-control) — PortSwigger. Accessed 2026-11-26.
- [Django REST Framework permissions documentation](https://www.django-rest-framework.org/api-guide/permissions/) — Django REST Framework project. Accessed 2026-11-26.
- [Express.js middleware guide](https://expressjs.com/en/guide/using-middleware.html) — Express.js project. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
