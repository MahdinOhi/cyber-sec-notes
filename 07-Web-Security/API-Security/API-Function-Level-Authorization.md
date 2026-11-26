---
title: API Function-Level Authorization
aliases:
  - Function Level Authorization
  - Broken Function Level Authorization
tags:
  - web-security
  - api
  - authorization
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Function-Level Authorization

> [!info]+ Key idea
>
> Function-level authorization decides whether a caller may perform an operation at all. Hiding an administrative button in the interface does not protect the endpoint. An attacker calls the function directly. Every privileged operation must check the caller's role or permission on the server before any work happens.

## 1. Fundamentals: functions and permissions

A function is an operation that an API exposes. Creating a user, exporting all records, approving a payment, and deleting a tenant are functions. Some functions are available to every authenticated user. Others require a specific role or permission.

Function-level authorization asks whether the caller may invoke this operation. This is different from object-level authorization, which asks whether the caller may access a specific object. An administrator may be allowed to delete any user, which is a function permission. A normal user may be allowed to read only their own profile, which is an object permission. The note [[API-Object-Level-Authorization]] explains the object dimension.

The OWASP API Security Top 10 2023 ranks Broken Function Level Authorization at API5. It is a common flaw because developers often enforce permissions in the user interface rather than on the endpoint.

> [!note]+ Terminology
>
> A function is an API operation. A role is a named set of permissions, such as admin or reader. A permission is a specific allowed action, such as `user:delete`. Vertical escalation means gaining a higher privilege than assigned. Forced browsing means requesting a URL directly instead of following the interface. Least privilege means granting only the permissions needed for a task.

### 1.1 How the flaw appears

A web application shows an "Admin" panel only to administrators. The browser hides the link for normal users. The API endpoint behind the panel, such as `POST /admin/users`, has no role check. An attacker who knows the path calls it directly and creates an administrative account.

The same pattern appears with HTTP methods. A route may allow GET for everyone and POST for administrators in the interface, but the server registers POST without a check. An attacker sends POST. The note [[HTTP-Methods]] explains method semantics.

### 1.2 Interface hiding is not a control

Anything delivered to the browser can be inspected. A hidden button is still present in code or inferred from network traffic. An attacker does not need the interface to call an endpoint. The only reliable control is a server-side check on every request.

## 2. Architecture and technical internals

### 2.1 The permission decision

```mermaid
flowchart TD
  A["Request to privileged function"] --> B["Verify token and identity"]
  B --> C["Read permissions from trusted source"]
  C --> D{"Required permission present?"}
  D -- "No" --> E["Return 403 Forbidden"]
  D -- "Yes" --> F["Run function"]
```

The figure shows that permissions must come from a trusted source. A permission claimed in a client header is not trusted. Permissions may come from a verified token claim, a server-side user record, or a policy engine. The note [[REST-API-Authentication]] explains token verification.

### 2.2 Central policy enforcement

A secure design applies permission checks in middleware or a shared decorator. Each route declares the permission it requires. A missing declaration should deny access, not allow it. This is deny by default.

Express.js middleware, FastAPI dependencies, and Django REST Framework permission classes all support this pattern. A common error is to check permissions inside the handler after doing expensive work. The check must happen first.

### 2.3 Role checks versus permission checks

A role check asks whether the caller has the `admin` role. A permission check asks whether the caller has the `user:delete` permission. Permission checks are finer grained and adapt better to complex organisations. Roles are simpler and common in smaller systems. Either works if applied consistently.

Avoid string comparisons that can be confused by naming. An attacker may create a role called `administrator` when the code checks for `admin`. Keep role values in an enum or a controlled list.

### 2.4 Distinguishing authentication, object, and function checks

| Question | Control | Failure name |
|---|---|---|
| Who is the caller? | Authentication | Broken authentication, API2 |
| May they access this object? | Object authorization | BOLA, API1 |
| May they run this operation? | Function authorization | BFLA, API5 |
| May they read or change this field? | Property authorization | API3 |

All four checks are separate. A secure request passes all of them. The note [[REST-API-Authorization]] brings them together.

## 3. Security analysis

### 3.1 Attack surface

The function-level surface includes:

- Administrative paths such as `/admin` and `/internal`.
- State-changing methods on ordinary paths.
- Export, import, and bulk operation endpoints.
- Debug and maintenance functions.
- Hidden or undocumented routes.
- Older API versions with weaker checks.

An attacker discovers functions through documentation, error messages, JavaScript files, and fuzzing. The note [[Endpoint-Enumeration]] explains discovery in a lab.

### 3.2 Root causes

Function-level failures come from four causes.

1. The interface hides the function but the server does not check permission.
2. A route is registered without a permission requirement.
3. The permission check uses a client-supplied value.
4. A security fix is applied to one version but not older ones.

The fixes are server-side checks, deny-by-default route registration, trusted permission sources, and consistent fixes across versions.

> [!warning]+ Common mistake
>
> A frequent mistake is to rely on a web application firewall to block administrative paths. A path like `/admin/users` is indistinguishable from a legitimate administrative request. Only application logic that knows the caller can decide. Infrastructure cannot replace permission checks.

### 3.3 Impact

A function-level flaw lets a normal user perform privileged actions. This may create administrator accounts, export all customer data, change system settings, or delete records. It is a direct path to privilege escalation and is often more damaging than an object-level flaw.

### 3.4 Detection and prevention

Detection includes logging all privileged function calls with caller identity, alerting on denied attempts, and monitoring requests to administrative paths from ordinary accounts. Prevention follows these steps.

1. Deny by default and declare required permissions explicitly.
2. Check permissions in middleware before the handler runs.
3. Read permissions from a verified token or server record.
4. Use exact permission strings from a controlled list.
5. Protect every method on a route, not just the expected one.
6. Apply fixes to all versions.
7. Test every function with a low-privilege account.

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 Insecure function access in Express.js and the secure version

```javascript
// INSECURE: no role check on an administrative function
app.post('/admin/users', requireUser, (req, res) => {
  createUser(req.body);
  res.status(201).json({ created: true });
});
```

Any authenticated user can create an account through this endpoint. The secure version adds a permission check.

```javascript
// SECURE: permission middleware before the handler
function requirePermission(permission) {
  return (req, res, next) => {
    if (!req.user || !req.user.permissions.includes(permission)) {
      return res.status(403).json({ error: 'forbidden' });
    }
    next();
  };
}

app.post('/admin/users', requireUser, requirePermission('user:create'), (req, res) => {
  createUser(req.body);
  res.status(201).json({ created: true });
});
```

The permission comes from the verified `req.user` object. An insecure alternative reads a role from `req.headers` and trusts it. Install with `npm install express`. Illustrative response for a denied call is status 403 with `{"error":"forbidden"}`. This output is not captured evidence.

### 4.2 FastAPI dependency with role requirement

```python
from fastapi import FastAPI, Depends, HTTPException

def require_role(role: str):
    def dependency(user=Depends(require_user)):
        if role not in user.roles:
            raise HTTPException(status_code=403, detail='forbidden')
        return user
    return dependency

@app.post('/admin/export', dependencies=[Depends(require_role('admin'))])
def export_all(user=Depends(require_user)):
    return build_full_export()
```

The dependency factory creates a role check that can be reused. The handler runs only if the check passes. A common error is to place the role check inside the handler after building the export. Install FastAPI and Uvicorn locally and bind to `127.0.0.1`.

### 4.3 Django REST Framework permission class

```python
from rest_framework.permissions import BasePermission
from rest_framework.views import APIView

class HasExportPermission(BasePermission):
    def has_permission(self, request, view):
        return request.user.is_authenticated and 'export:all' in request.user.permissions

class ExportView(APIView):
    permission_classes = [HasExportPermission]

    def post(self, request):
        return Response(build_full_export())
```

Django REST Framework calls `has_permission` before the handler. An insecure alternative uses `AllowAny` or checks permission in the `post` method after generating data. A common error is to define the permission class but forget to attach it to the view.

## 5. Advanced topics

### 5.1 Policy engines

Large organisations use a central policy engine with a declarative language. Each service asks the engine whether an action is allowed. This gives consistent decisions across many endpoints. The cost is an extra network dependency and a policy language to maintain. The note [[Service-to-Service-Authorization]] explains identity propagation between services.

### 5.2 Function-level checks in GraphQL

A GraphQL mutation is a function. Each mutation must check permissions. A client can call a mutation directly even if the interface hides it. Some operations may be exposed as queries that have side effects, which should be avoided. The note [[GraphQL-Queries-and-Mutations]] explains the model.

### 5.3 Administrative endpoint exposure

Administrative endpoints should not be reachable from the public network where possible. Place them behind a separate interface or a private network. This is defence in depth, not a replacement for permission checks. The note [[Insecure-Administrative-Endpoints]] explains the pattern in the vulnerabilities chapter.

### 5.4 Research and current practice

Research on function-level authorization uses two accounts with different roles and replays every request as the low-privilege user. Any successful privileged action is a finding. The note [[API-Authorization-Testing]] describes the method. OWASP ranks the flaw at API5 in the API Security Top 10 2023, reflecting its prevalence.

> [!important]+ Key takeaway
>
> Function-level authorization checks whether the caller may run an operation. Interface hiding is not a control. Deny by default, require explicit permissions on every privileged route, check in middleware before work, and read permissions from trusted sources. Test every function with a low-privilege account and apply fixes to all versions.

## 6. Summary

Function-level authorization decides whether an authenticated caller may invoke an operation. Missing checks let ordinary users perform administrative actions. The OWASP API Security Top 10 2023 places the flaw at API5. Secure design uses deny-by-default permissions, middleware checks before handlers, trusted permission sources, and consistent tests with low-privilege accounts. Express.js, FastAPI, and Django REST Framework examples show reusable permission checks.

## 7. Auditing privileged functions

A practical audit begins with a list of every operation that changes system state or exposes broad data. For each, record the required permission and where the check happens. Any function without a check is a finding. Any check that reads a client-controlled value is a finding.

Next, call each privileged endpoint with a low-privilege token and confirm a denial. Then try alternate methods on the same path, because a permission may be attached only to the expected method. Finally, repeat the tests on every deployed version. This process is slow but reliable and finds flaws that automated scanners miss.

## 7. Extended analysis: privileged operations in practice

A privileged operation is any function whose misuse causes disproportionate harm. Exporting all records, creating a user, changing a role, deleting a tenant, and triggering a payment are examples. These operations deserve a stricter review than ordinary CRUD endpoints because a single unauthorized call can cause a major incident.

The review begins with a list. Walk through the route inventory and mark every operation that changes system-wide state or exposes broad data. For each, record the required permission and where the check happens. If the answer to where is "in the browser", the operation is unprotected. If the check reads a role from a request header, it is unprotected. If the check happens after the operation has already started, it is too late.

A second question is method coverage. A route may be protected for POST but not for PUT or DELETE. A framework that registers a catch-all handler on the same path can expose the operation through another method. The note [[API-Request-Limits]] is not about methods, but the same principle of explicit registration applies. Register only the methods each route needs and deny the rest with 405.

> [!warning]+ Hidden administrative routes
>
> A debug route that creates an administrator may be left in the code for testing. It often has no permission check because it was never meant to be reachable. An attacker finds it by fuzzing common paths. Remove it from production builds rather than relying on obscurity. The note [[Insecure-Administrative-Endpoints]] explains the pattern.

A third question is parameter-driven privilege. An endpoint that accepts a `role` field may let a caller choose the role of the created user. A normal user who can create a user may set the role to administrator. This combines function-level and property-level failures. The note [[API-Property-Level-Authorization]] explains the field policy. A secure implementation restricts the allowed roles based on the caller's own permission.

```bash
curl -s -X POST http://127.0.0.1:8000/admin/users \
  -H 'Content-Type: application/json' \
  -d '{"name":"mallory","role":"admin"}'
curl -s -X POST http://127.0.0.1:8000/admin/export \
  -H 'Authorization: Bearer dummy-local-token'
```

These commands call privileged endpoints on a local service. The first has no credential and should be denied. The second uses a dummy token that a verifying service should reject or deny on permission. Illustrative outcomes are 401 and 403. This output is not captured evidence. Verify against the running service. A useful variation is a low-privilege token, which should also be denied.

The test matrix uses four callers: anonymous, ordinary user, privileged user, and administrator. For each privileged operation, only the last should succeed. A result that differs is a finding. Repeat on every version. The note [[API-Authorization-Testing]] describes how to build the test. Keep the results in a matrix so that a reviewer can see coverage at a glance.

Logging completes the control. Every denied privileged call should produce a log entry with the caller and operation. A normal user repeatedly calling administrative paths is a strong signal. The note [[API-Logging]] explains which fields to record. A service that logs only successful operations misses this signal entirely.

## 8. Final note on role design

A role system becomes unsafe when roles are treated as a single string with no central definition. A developer may check for `admin` while another part of the system uses `administrator`. A caller who can influence that string may gain privileges. Keep role values in a controlled enumeration and validate them when they are issued. A permission check based on a specific action is more robust than a broad role check because it expresses the exact operation.

A second consideration is privilege accumulation. A user may gain a role temporarily for a task and retain it after the task ends. An expiry on elevated roles limits this. A regular review of role assignments finds stale privileges. The note [[Concurrent-Sessions]] in the authentication chapter discusses related lifecycle ideas.

Finally, apply the same checks to internal services. An internal endpoint that performs an administrative operation is still privileged. A compromised service can call it. Mutual TLS and service permissions, covered in [[Mutual-TLS]] and [[Service-to-Service-Authorization]], provide identity, but the function check remains application logic.

## Closing analysis

Function-level authorization is the decision that a caller may invoke an operation. It is separate from identity and separate from object ownership. An administrator may be allowed to delete any user, which is a function permission. A normal user may be denied the delete function entirely, regardless of which object is named. Both decisions must be made explicitly.

A final review lists every operation that changes system-wide state or exposes broad data. For each, it records the required permission and the location of the check. A check in the browser is not a check. A check after the work has begun is too late. A check on only one HTTP method leaves the others open. The note [[API-Authorization-Testing]] explains how to test each case with a low-privilege account.

The operational signal is a normal user calling administrative paths. A service that logs every privileged call with caller identity makes this visible. A service that logs only successes misses the probing stage. The note [[API-Logging]] explains the log fields. Because the flaw is ranked at API5 in the OWASP API Security Top 10 2023, it deserves the same automated coverage as object-level checks.

## Final deep dive: privilege models that scale

Small applications often use a single role string. A user is an admin or a reader. This works until the organisation needs a manager who can approve requests but cannot create users. Adding more role strings leads to combinations that nobody understands. A permission model scales better. A permission is a specific action such as `approval:grant`. A role is a bundle of permissions. A caller carries or resolves a set of permissions, and each function requires one.

The relationship between role and permission should be resolved on the server. A token that contains a role name must map to a current permission set through server-side configuration. If the token contains the permissions directly, a role change may not take effect until the token expires. A short lifetime reduces this problem. The note [[Access-and-Refresh-Tokens]] explains the trade-off.

A function check must cover every entry point. A privileged operation may be exposed through a REST route, a GraphQL mutation, a background job trigger, and an administrative script. Each entry point needs the same permission requirement. A common flaw is protecting the REST route while leaving the job trigger callable through an internal endpoint. The note [[Service-to-Service-Authorization]] explains how internal callers are authenticated.

The test matrix uses four callers. An anonymous caller should receive 401. An ordinary user should receive 403. A user with the required permission should succeed. A user with a similar but different permission should receive 403. The fourth case catches a check that accepts a prefix or a partial match. A permission string comparison must be exact and drawn from a controlled set.

```bash
for role in none reader approver admin; do
  code=$(curl -s -o /dev/null -w "%{http_code}" -X POST \
    -H "Authorization: Bearer token-$role" \
    http://127.0.0.1:8000/approvals/42/grant)
  echo "$role $code"
done
```

This loop calls a privileged operation with four placeholder tokens against a local service. Illustrative outcomes are 401, 403, 200, and 403. This output is not captured evidence. Verify against the running service. A useful variation is sending the same operation through a different path or method to confirm that all entry points are covered.

Logging makes the control observable. Record the caller, the operation, and the decision. A normal user calling an administrative function is a strong signal. A user calling a privileged function many times with different object identifiers is a stronger one. The note [[API-Logging]] explains the fields to capture.

## References

- [OWASP API Security Top 10 2023: API5 Broken Function Level Authorization](https://owasp.org/API-Security/2023/en/5-broken-function-level-authorization/) - OWASP. 2023. Accessed 2026-11-26.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [Django REST Framework permissions](https://www.django-rest-framework.org/api-guide/permissions/) - Django Software Foundation. Accessed 2026-11-26.
- [FastAPI dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/) - FastAPI project. Accessed 2026-11-26.
- [Express.js middleware documentation](https://expressjs.com/en/guide/using-middleware.html) - Express.js project. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide: Testing for Privilege Escalation](https://owasp.org/www-project-web-security-testing-guide/) - OWASP. Accessed 2026-11-26.
- [NIST Special Publication 800-162: Attribute Based Access Control](https://csrc.nist.gov/pubs/sp/800/162/final) - National Institute of Standards and Technology. Accessed 2026-11-26.
- [CWE-862: Missing Authorization](https://cwe.mitre.org/data/definitions/862.html) - MITRE. Accessed 2026-11-26.
