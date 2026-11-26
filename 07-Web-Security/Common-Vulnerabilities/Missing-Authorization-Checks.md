---
title: Missing Authorization Checks
aliases:
  - Missing Function Level Access Control
  - Missing Authorization
tags:
  - web-security
  - access-control
  - authorization
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Missing Authorization Checks

> [!info]+ Key idea
>
> A missing authorization check means a route performs an action without verifying that the caller is allowed to perform it. Authentication may be present, but the permission decision is absent. The fix is a default-deny policy applied to every route, including new ones.

## 1. Definition and purpose

Authorization is the decision that a request may proceed. A missing check means the application skips that decision. A logged-in user can then call a function meant for administrators, or an unauthenticated user can call a function meant for any registered user.

This is one of the simplest access control flaws and one of the most common. In older OWASP material it was called Missing Function Level Access Control. In the OWASP Top 10 2025 it falls under A01 Broken Access Control, covered in [[Broken-Access-Control-Web]].

> [!note+] Function versus object
>
>A function-level check asks whether the user may call this endpoint. An object-level check asks whether the user may act on this record. This note covers the first. [[IDOR]] covers the second.

### A simple example

A route `/api/reports/export` builds a report of all users. The developer tests it while logged in as an administrator and forgets to add a role check. Any authenticated user who learns the path can export the data.

## 2. Fundamentals: how checks go missing

Checks disappear in predictable ways.

1. A new route is added quickly and copied from a public route without the policy decorator.
2. A route is first built for internal use and later exposed publicly without a review.
3. Authorization is applied in the frontend only, by hiding a button.
4. A "temporary" bypass added during testing is left in production.
5. A route accepts several HTTP methods but the check covers only one.
6. A middleware order mistake means the check runs after the action.

```mermaid
flowchart TD
  A["Request arrives"] --> B["Router selects handler"]
  B --> C{"Policy applied?"}
  C -->|No| D["Handler runs"]
  C -->|Yes| E{"Policy allows?"}
  E -->|No| F["Return 403"]
  E -->|Yes| D
```

The dangerous path is the one where no policy exists. A default-deny design removes that path because every route requires an explicit policy to be reachable.

## 3. Technical internals: enforcement points

### Framework middleware

Many frameworks let developers attach authorization middleware to routes or groups. This is a convenient enforcement point because new routes inside a protected group inherit the policy.

### Decorators and annotations

Python and Java frameworks often use decorators such as `@login_required` or annotations such as `@PreAuthorize`. They are easy to forget on a new function. A central registry or base class reduces omissions.

### API gateways

A gateway can require a token for a path prefix. This is a coarse check. It cannot usually decide object ownership or fine-grained roles, so application code still needs checks.

### Data layer

Row-level security in a database can enforce tenant or owner filters. It is a strong last line of defence because it applies even if application code forgets. It requires careful policy design.

### Frontend controls

Disabling a button or hiding a menu item improves user experience. It is never an authorization control. The server must independently check every request.

## 4. Root cause and affected components

The root cause is relying on developers to remember a check for each route. Human memory is unreliable at scale. The more routes a system has, the more likely an omission becomes.

Affected components:

- Route definitions and controllers.
- Middleware ordering and registration.
- API gateway configuration.
- Frontend code that falsely appears to enforce permissions.
- Test suites that only use administrator accounts.

## 5. Prerequisites and impact

The attacker needs to know or guess the endpoint and, where required, hold any account. No special privilege is needed to find the flaw.

Impact depends on the function. Missing checks on export or administrative routes can expose all data. Missing checks on state-changing routes let users perform actions such as approving records or deleting content.

## 6. Request and response flow

Illustrative vulnerable request:

```http
POST /api/reports/export HTTP/1.1
Host: 127.0.0.1:3000
Cookie: sid=ordinary-user-session
Content-Type: application/json

{"format": "csv"}
```

If the handler builds and returns the report without a role check, authorization is missing. A corrected handler denies before doing any work. These examples are illustrative and use a lab host.

## 7. Detection

Testing in an authorized lab:

1. Enumerate every route from the framework route table and client bundles.
2. Call each route without a session and with a low-privilege session.
3. Record which routes respond with data or perform actions.
4. Repeat with each HTTP method the route accepts.
5. Check middleware order to confirm the policy runs before the handler.
6. Confirm the frontend is not the only place a permission appears.
7. Add a continuous integration test that walks the route table and asserts a policy exists.

Illustrative route sweep:

```python
# Illustrative only. Local lab route list.
import requests
routes = ["/api/reports/export", "/api/admin/users", "/api/settings"]
s = requests.Session()
s.post("http://127.0.0.1:3000/login", data={"u": "labuser", "p": "labpass"})
for path in routes:
    r = s.get("http://127.0.0.1:3000" + path)
    print(path, r.status_code)
```

Expected results are `403` or `404` for administrative paths. The values are illustrative lab data.

## 8. Prevention and mitigation

### Prevention

- Adopt default deny: a route is unreachable until a policy allows it.
- Group protected routes under shared middleware.
- Use base classes or decorators consistently, and check them in code review.
- Enforce authorization in the data layer for sensitive records.
- Test every route with an unauthenticated and a low-privilege account.
- Keep frontend permission checks only for display.
- Log authorization decisions and alert on denials for sensitive routes.
- Review middleware ordering after framework upgrades.

### Mitigation

Patch the missing check immediately, audit logs for past calls to the endpoint, undo unauthorised changes from trusted records, and notify users if data was exposed.

## 9. Practical implementation

### Vulnerable Express.js route

```javascript
// VULNERABLE - lab demonstration only.
app.post("/api/reports/export", async (req, res) => {
  const rows = await db.users.findAll();
  res.csv(rows);
});
```

### Corrected Express.js route with a policy group

```javascript
// CORRECTED - protected router and explicit policy.
const adminRouter = express.Router();

adminRouter.use((req, res, next) => {
  if (!req.auth) return res.status(401).send("login required");
  if (!req.auth.roles.includes("admin")) return res.status(403).send("forbidden");
  next();
});

adminRouter.post("/reports/export", async (req, res) => {
  const rows = await db.users.findAll({ attributes: ["id", "username"] });
  audit(req.auth.userId, "export_users");
  res.csv(rows);
});

app.use("/api", adminRouter);
```

Routes added to `adminRouter` inherit the policy. This reduces the chance of omission.

### Vulnerable Django view

```python
# VULNERABLE - lab demonstration only.
from django.http import HttpResponse

def export_report(request):
    return HttpResponse(build_all_user_report())
```

### Corrected Django view

```python
# CORRECTED - decorators and a staff check.
from django.contrib.auth.decorators import login_required, user_passes_test
from django.http import HttpResponseForbidden, HttpResponse

def is_admin(user):
    return user.is_authenticated and user.is_staff

@login_required
@user_passes_test(is_admin)
def export_report(request):
    return HttpResponse(build_all_user_report())
```

Django applies decorators from the bottom up, so `user_passes_test` runs before the view body after `login_required`. For larger systems, use class-based views with `AccessMixin` and a central policy.

### Default deny middleware outline

```javascript
// CORRECTED - require an explicit policy marker on protected routes.
const protectedPaths = new Set(["/api/admin", "/api/reports"]);

app.use((req, res, next) => {
  const needsPolicy = [...protectedPaths].some(p => req.path.startsWith(p));
  if (needsPolicy && !req.policyChecked) {
    return res.status(403).send("forbidden");
  }
  next();
});
```

This is a teaching outline. In production, use a mature policy library rather than a hand-written map, so new paths are covered by a convention.

## 10. Testing method

1. Start the local app with an admin and a low-privilege dummy account.
2. Run the route sweep above.
3. Confirm admin routes deny the low-privilege account.
4. Confirm an unauthenticated request is denied.
5. Try each HTTP method on a protected route.
6. Add a new route in a test branch and confirm protection is inherited.
7. Check the audit log after a successful admin action.

Illustrative command:

```bash
curl -s -o /dev/null -w "%{http_code}\n" -X POST \
  -b lab-low-privilege-cookies.txt \
  -H "Content-Type: application/json" \
  -d '{"format":"csv"}' \
  http://127.0.0.1:3000/api/reports/export
```

Expect `403`. The cookie belongs to a dummy low-privilege user.

## 11. Advanced considerations

Authorization policy languages such as Open Policy Agent (OPA) centralise decisions outside application code. Services ask a policy engine whether an action is allowed. This reduces drift between teams but adds an availability dependency.

Policy testing should be part of the build. A table of actor, action, object, and expected result can generate hundreds of checks cheaply. This is more reliable than manual review of every route.

Legacy systems are the hardest case. When a codebase has many undocumented routes, start by logging calls and building an inventory. Then add a default-deny gateway rule and grant access route by route, watching for legitimate traffic that breaks.

> [!important]+ Key takeaway
>
>A missing check is usually an omission, not a clever bypass. Make denial the default, attach policies to route groups rather than individual handlers, and sweep every route with two accounts in continuous integration.

## 12. Summary

Missing authorization checks let routes run without a permission decision. Causes include forgotten decorators, public exposure of internal routes, frontend-only controls, and method variants. Detect by sweeping every route with unauthenticated and low-privilege sessions. Prevent with default deny, shared policy groups, data-layer filters, and automated tests. Patch and audit logs if a flaw is found.

## Background and how omissions happen

Missing authorization is usually an omission rather than a clever bypass. A developer adds a new route by copying an existing one and forgets the policy decorator. A route built for internal use becomes public after a configuration change. A refactor moves the check to a place that no longer runs.

The problem grows with the number of routes. A small application with ten endpoints can be reviewed by hand. A large application with hundreds cannot. Framework conventions and automated tests become the only reliable defences.

OWASP places this under A01 Broken Access Control in the 2025 Top 10. The older name was Missing Function Level Access Control. The API Security Top 10 2023 covers the API version as API5.

## Worked example in a local lab

A lab application has a report export route with no check. A student calls it with a low-privilege session and receives all users. After the fix, the route lives inside a protected router with a shared middleware gate. The student repeats the call and gets a denial.

The student then adds a new route in a test branch and confirms it inherits protection from the group. A route sweep lists all routes and checks each with an unauthenticated and a low-privilege session.

Illustrative protected router:

```javascript
// CORRECTED - policy attached to a group.
const admin = express.Router();
admin.use((req, res, next) => {
  if (!req.auth || !req.auth.roles.includes("admin")) {
    return res.status(403).send("forbidden");
  }
  next();
});
admin.get("/reports/export", exportHandler);
app.use("/api/admin", admin);
```

New routes added to the group inherit the gate.

## Default deny architecture

Default deny means a route is unreachable until a policy allows it. Some frameworks support this through a central guard that runs before routing. Others require a convention such as a base class with permission checks. Either approach is better than relying on each developer to remember a decorator.

A route inventory helps legacy systems. Log requests for a period, build a list of paths, and classify each one. Then apply a gateway rule that denies everything and allow the classified paths one by one while watching for legitimate breakage.

Policy engines centralise decisions further. Services ask a policy engine whether an action is allowed. This reduces drift but adds a dependency that must be available. Choose the approach that fits the scale of the system.

## Testing strategy

A route sweep is the core test. Read the framework route table, call each route without a session and with a low-privilege session, and record which ones respond with data or perform actions. Repeat for each supported HTTP method.

Add a test that asserts every route has an authorization marker. This can be a static check in continuous integration. Combine it with a dynamic test, because a marker may be present but attached in the wrong order.

## Common mistakes and misconceptions

- Applying a check after the handler has already acted.
- Protecting only the GET method.
- Relying on the frontend to hide the action.
- Assuming a gateway token check covers fine-grained roles.
- Forgetting middleware order after a framework upgrade.
- Testing only with an administrator account.

## Defence in depth checklist

1. Deny by default.
2. Attach policies to route groups rather than individual handlers where possible.
3. Apply checks before any state change.
4. Cover every HTTP method.
5. Sweep all routes with two sessions in continuous integration.
6. Keep frontend checks for display only.
7. Log authorization decisions.
8. Review middleware order after upgrades.

## Deployment and operational notes

Attach policies to route groups rather than individual handlers. New routes then inherit protection. A base class or permission mixin serves the same purpose in class-based frameworks.

A route inventory helps legacy systems. Log requests for a period, build a list of paths, classify each, then deny by default at the gateway and allow the classified paths one by one.

Apply checks before any state change. A middleware that runs after the handler is too late. Verify order after framework upgrades.

## Trade-offs and residual risk

A central policy engine reduces drift but adds an availability dependency. Fail closed for security decisions and design for availability. A short decision cache can help but must expire after role changes.

Static route checks catch missing markers; dynamic tests catch markers in the wrong order. Use both.

## Worked observation

Sweep every route with no session and a low-privilege session. Record which routes return data or change state. After adding group policies, repeat the sweep. All protected routes should deny. Add a new route in a test branch and confirm it inherits protection.

## Review checklist

1. Deny by default.
2. Attach policies to route groups.
3. Apply checks before state changes.
4. Cover every HTTP method.
5. Sweep all routes with two sessions.
6. Keep frontend checks for display only.
7. Log authorization decisions.

## Detailed review notes

A missing authorization check is usually an omission. A developer copies a public route and forgets the policy decorator. A route built for internal use becomes public after a configuration change. A refactor moves the check to a place that no longer executes. The result is a handler that performs an action without deciding whether the caller is allowed to perform it.

The problem scales with the number of routes. A small application can be reviewed by hand. A large one cannot. Framework conventions become the defence. Attach policies to route groups so new routes inherit protection. Use base classes or decorators consistently, and verify them in code review.

Default deny is the guiding principle. A route should be unreachable until a policy allows it. Some frameworks support a central guard that runs before routing. Others need a convention that every route declares its policy. A static check in continuous integration can assert that the convention is followed.

Middleware order matters. A check that runs after the handler has already changed state is useless. Verify order after framework upgrades, because defaults change. Test with both unauthenticated and low-privilege sessions, not only with an administrator account.

A route inventory helps legacy systems. Log requests for a period, build a list of paths, and classify each one. Then apply a gateway rule that denies everything and allow the classified paths one by one while watching for legitimate breakage. This turns an undocumented system into a manageable one.

Policy engines centralise decisions across services. Handlers ask whether an actor may perform an action on an object. This reduces drift but adds an availability dependency. Fail closed on security decisions and design the engine for high availability.

Log authorization decisions with actor, action, object, and result. Alert on clusters of denials rather than individual events. A burst of denials from one account is often the first sign of an attack.

## Detailed final review

An authorization check is missing when a handler performs an action without deciding whether the caller may perform it. The cause is usually an omission under time pressure. A route copied from a public handler keeps no policy. An internal endpoint becomes public after a configuration change. A refactor moves the check to a place that no longer runs.

Scale makes manual review unreliable. A small application can be inspected endpoint by endpoint. A large one needs conventions that apply by default. Attach policies to route groups so a new route inherits protection. Use base classes or permission mixins where the framework supports them. A static check in the build can assert that every protected route declares a policy.

Default deny is the principle. A route should be unreachable until something explicitly allows it. Framework guards that run before routing are useful where available. Where they are not, a gateway rule that denies unknown paths provides a second layer.

Middleware order is part of the control. A check that runs after the handler has already changed state is too late. Verify order after a framework upgrade, because defaults change between versions. Test with an unauthenticated session and a low-privilege session, not only with an administrator.

Legacy systems need an inventory. Log requests for a period, list the paths, and classify each one. Then deny by default at the gateway and allow the classified paths one by one while watching for legitimate breakage. This converts an undocumented surface into a managed one.

Policy engines centralise decisions across services and reduce drift. They add an availability dependency, so security decisions should fail closed. A short decision cache can improve latency but must expire promptly after a role change.

Logging completes the design. Record actor, action, object, and result for each decision. Alert on clusters of denials from one source. A burst of denials is often the first evidence that someone is mapping the application.

## References

- [OWASP Top 10 2025: A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Access Control Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Access_Control_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023: API5 Broken Function Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa5-broken-function-level-authorization/) — OWASP. 2023. Accessed 2026-11-26.
- [Django Authentication documentation](https://docs.djangoproject.com/en/5.2/topics/auth/) — Django Software Foundation. 2025. Accessed 2026-11-26.
- [Express.js middleware guide](https://expressjs.com/en/guide/using-middleware.html) — Express.js project. Accessed 2026-11-26.
- [Open Policy Agent documentation](https://www.openpolicyagent.org/docs/latest/) — OPA project. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Access control](https://portswigger.net/web-security/access-control) — PortSwigger. Accessed 2026-11-26.
