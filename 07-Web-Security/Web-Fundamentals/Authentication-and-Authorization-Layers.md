---
title: Authentication and Authorization Layers
aliases:
  - Authentication and Authorization Architecture
  - AuthN and AuthZ Layers
tags:
  - web-security
  - web-fundamentals
  - architecture
  - authentication
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Authentication and Authorization Layers

> [!info]+ Key idea
>
> Authentication answers who a caller is. Authorization answers what that caller may do. A secure web application performs both on the server before business logic runs, and it repeats authorization for every object because knowing a user is logged in does not mean they may see a particular record.

## 1. Introduction and Fundamentals

Authentication, often shortened to authn, is the process of establishing an identity. A user presents credentials, such as a password and a one-time code, and the application verifies them. The result is a session or a token that the client sends on later requests.

Authorization, often shortened to authz, is the process of deciding whether an authenticated identity may perform an action. An employee may be allowed to read their own profile but not another employee's salary. Authorization happens after authentication in the request flow, but the two are separate concerns. Confusing them is a common source of design errors.

These are layered controls. Authentication creates a trusted identity for the request. Authorization uses that identity to make decisions. Business logic then acts on the decision. If any layer is missing or skipped, the application exposes data.

The importance in web security is high. Broken access control and authentication failures appear prominently in the OWASP Top 10 2025. A01 is Broken Access Control and A07 is Authentication Failures. Both map directly to mistakes in these layers.

Key terms include credential (a proof of identity, such as a password), session (a server-side record of a logged-in user), token (a signed value that carries identity claims), claim (a statement inside a token), role (a named set of permissions), and permission (an allowed action on a resource).

## 2. The Layer Model

The following diagram shows where authentication and authorization sit in a request.

```mermaid
flowchart TD
  A["Incoming request with cookie or token"] --> B["Authentication layer establishes identity"]
  B --> C{"Identity valid?"}
  C -->|"No"| D["Return 401"]
  C -->|"Yes"| E["Authorization layer checks permission"]
  E --> F{"Allowed?"}
  F -->|"No"| G["Return 403"]
  F -->|"Yes"| H["Business logic runs"]
  H --> I["Response"]
```

In the diagram, an invalid identity produces a 401 status, which means unauthenticated. A valid identity without permission produces a 403 status, which means forbidden. Only an allowed request reaches business logic. The distinction between the two statuses is useful to clients but should not leak sensitive details.

### 2.1 Authentication Mechanisms

Session-based authentication stores state on the server. The browser receives a cookie containing a random session identifier. On each request the server looks up the identifier and finds the user. Token-based authentication puts the identity in a signed token, commonly a JWT (JSON Web Token, a compact signed format for claims). The server verifies the signature and reads the claims without a database lookup.

Each approach has trade-offs. Sessions are easy to revoke by deleting server state. Tokens scale well across services but are harder to revoke and must be verified carefully. Many systems combine them: a short-lived access token and a longer-lived refresh token.

### 2.2 Authorization Models

Role-based access control, abbreviated RBAC, grants permissions through roles such as admin or editor. It is simple and widely used. Attribute-based access control, abbreviated ABAC, makes decisions from attributes such as department, region, and time. It is flexible but harder to reason about. Object-level authorization checks ownership of a specific record, which is essential when users share an endpoint.

### 2.3 Where the Layer Lives

Authentication may be implemented in framework middleware, an API gateway, or application code. Authorization should always be enforced close to the resource it protects, because a gateway cannot understand every object relationship. A layered design can use the gateway for coarse checks and the service for fine checks.

## 3. Technical Internals

### 3.1 Session Cookies

A secure session cookie carries attributes. `HttpOnly` prevents JavaScript from reading it, which reduces the impact of XSS. `Secure` sends it only over HTTPS. `SameSite` limits when a browser attaches it to cross-site requests, which reduces CSRF risk. A session identifier should be long, random, and rotated after login.

### 3.2 Token Verification

A signed token must be verified before its claims are trusted. Verification checks the signature, the algorithm, the expiry, the issuer, and the audience. A common flaw is accepting the algorithm named in the token without restriction, which can allow a signature bypass. Token verification is covered in `[[Authentication-and-Authorization-Layers]]` and in the Authentication Security module.

### 3.3 Middleware Order

Authentication middleware must run before authorization middleware, which must run before the handler. In many frameworks, middleware executes in the order it is registered. A route that responds before the middleware runs will skip the check. This is why framework documentation emphasizes registration order.

### 3.4 Failure Handling

An unauthenticated request should not reveal whether an account exists. Generic messages avoid account enumeration. Error responses should be logged with enough detail for defenders but not exposed to attackers. Rate limiting slows guessing attacks.

## 4. Security Analysis

### 4.1 Threat Model

The attacker may steal a session identifier, forge a token, modify a role claim, or request another user's object. They may also exploit a route that forgot to include the authentication middleware. Because authorization decisions are repeated on many endpoints, a single omission creates a vulnerability.

### 4.2 Common Failures

Missing authorization on one endpoint is the classic object-level flaw. Trusting a client-supplied role in a request body allows privilege escalation. Accepting a token without checking expiry allows a stolen token to work forever. Using predictable session identifiers allows guessing.

### 4.3 Detection and Prevention

Detection uses negative tests that try a different user's object and automated scans for unauthenticated endpoints. Prevention includes centralized middleware, deny by default, object-level checks on every request, secure cookie attributes, strict token verification, and logging of authorization decisions.

## 5. Practical Implementation

### 5.1 Django Authentication and Permission Checks

Django provides an authentication system and decorators.

```python
from django.contrib.auth.decorators import login_required
from django.http import JsonResponse

@login_required
def order_detail(request, order_id):
    order = request.user.orders.filter(id=order_id).first()
    if order is None:
        return JsonResponse({"error": "not found"}, status=404)
    return JsonResponse({"id": order.id, "total": str(order.total)})
```

Purpose: require login and restrict the query to the current user's orders. `login_required` handles authentication. The filter by `request.user.orders` enforces object-level authorization, because another user's order will not appear. Dependencies: Django with authentication and an order model. Expected behavior: a user sees only their own orders. Security implication: querying by id alone would allow access to any order. Common error: returning a 403 that reveals the object exists; a 404 is often quieter. Verification: request another user's order id and confirm it is not returned.

### 5.2 Flask with a Decorator

Flask is a lightweight Python framework. The following example uses a decorator for authentication.

```python
from functools import wraps
from flask import session, jsonify

def login_required(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        if "user_id" not in session:
            return jsonify(error="authentication required"), 401
        return fn(*args, **kwargs)
    return wrapper
```

Purpose: build a reusable authentication guard. `wraps` preserves function metadata. The wrapper checks the session and returns 401 when absent. Dependencies: Flask and a session secret. Expected behavior: protected routes reject anonymous requests. Security implication: applying the decorator consistently is essential; one forgotten route is a hole. Common error: using a weak Flask secret key, which allows session forgery. Verification: request the route without a session and confirm 401.

### 5.3 Express.js with Session Middleware

```javascript
const session = require('express-session');

app.use(session({
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: { secure: true, httpOnly: true, sameSite: 'lax', maxAge: 1800000 }
}));

app.use((req, res, next) => {
  if (!req.session.userId) return res.status(401).json({ error: 'authentication required' });
  next();
});
```

Purpose: configure sessions with secure cookies and a global guard. `secret` signs the session cookie. `resave` and `saveUninitialized` reduce unnecessary writes. The cookie flags protect the identifier. The guard rejects unauthenticated requests. Dependencies: `express-session` and a TLS server. Expected behavior: all later routes require a session. Security implication: the secret must be strong and stored outside source control. Common error: enabling `secure: true` while testing over HTTP. Verification: inspect the Set-Cookie header in the lab.

### 5.4 A Vulnerable and Secure Authorization Check

The vulnerable handler trusts a client-supplied role.

```javascript
app.get('/admin', (req, res) => {
  if (req.query.role === 'admin') return res.json({ secret: true });
  res.status(403).json({ error: 'forbidden' });
});
```

The secure handler reads the role from verified server-side state.

```javascript
app.get('/admin', (req, res) => {
  if (!req.session || req.session.role !== 'admin') {
    return res.status(403).json({ error: 'forbidden' });
  }
  res.json({ secret: true });
});
```

Purpose: show that a role from the request cannot be trusted. A client can add `?role=admin` to the vulnerable URL. The secure version uses the session established after login. Dependencies: Express.js with sessions. Expected behavior: the query parameter has no effect. Security implication: authorization state must be derived from verified identity. Verification: call the secure route with the query parameter and confirm it is still forbidden.

## 6. Advanced Topics

### 6.1 Centralized Policy Decision

Large systems use a policy engine that receives the identity, action, and resource and returns a decision. This centralizes rules and makes auditing easier. The application still enforces the decision, so the engine is not a bypassable advisory service.

### 6.2 Step-Up Authentication

Sensitive actions may require a fresh authentication factor, such as a one-time code. This is called step-up authentication. The session records when the user last authenticated strongly, and the authorization check requires a recent timestamp.

### 6.3 Authorization in Distributed Systems

When services call each other, identity must travel with the request. Signed tokens or mutual TLS certificates carry it. Each service validates the identity and makes its own decision. Assuming that another service already authorized the action is a frequent design flaw.

## 7. Common Mistakes and Misconceptions

Believing that being logged in means being authorized is the central mistake. Authorization is a separate decision.

Trusting a role sent in a request body or query allows privilege escalation.

Using a weak session secret allows an attacker to forge session cookies.

Forgetting one middleware on one route creates an unauthenticated endpoint.

Confusing 401 and 403 is minor, but treating both as the same in logic can hide design errors.

## 8. Worked Example: Reviewing a Route Set

### 8.1 The Route Table

| Route | Auth middleware | Object check | Verdict |
|---|---|---|---|
| GET /profile | login_required | Own record | Secure |
| GET /orders/:id | login_required | Filter by user | Secure |
| POST /admin/invite | None | None | Finding |
| GET /publicstatus | None | Not needed | Acceptable |

### 8.2 The Fix

The admin route needs both authentication and an admin role check. The fix adds a decorator that verifies server-side state before the handler runs.

```python
from django.contrib.auth.decorators import user_passes_test

@login_required
@user_passes_test(lambda u: u.is_staff)
def invite(request):
    return JsonResponse({"invited": True})
```

Purpose: require login and staff status. `user_passes_test` evaluates the predicate against the authenticated user. Dependencies: Django. Expected behavior: a non-staff user receives a forbidden response. Security implication: the check uses server-side user data, not request data. Common error: decorating in the wrong order, which can leave the login check outside the role check. Verification: test with a normal user and a staff user.

### 8.3 Decision Checklist

- Is authentication applied to every route that needs it?
- Is authorization repeated for each object?
- Are roles read from verified state?
- Are cookies marked Secure, HttpOnly, and SameSite?
- Are tokens verified for signature, expiry, issuer, and audience?
- Are decisions logged without leaking sensitive details?

> [!important]+ Deny by default
>
> New routes should require explicit permission to be added. A framework that allows access unless a check is written will eventually produce a forgotten route.

## 9. Worked Example: Cookie and Token Verification

### 9.1 Setting Cookie Attributes in Django

```python
SESSION_COOKIE_SECURE = True
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_SAMESITE = "Lax"
SESSION_COOKIE_AGE = 1800
CSRF_COOKIE_SECURE = True
```

Purpose: harden session cookies. `SESSION_COOKIE_SECURE` sends the cookie only over HTTPS. `HTTPONLY` blocks JavaScript access. `SAMESITE` reduces cross-site sending. `AGE` limits lifetime to thirty minutes. Dependencies: Django. Expected behavior: browser developer tools show all attributes. Security implication: a session without these attributes is more exposed to theft and cross-site abuse. Common error: setting `SESSION_COOKIE_SECURE` while testing over plain HTTP, which prevents login. Verification: inspect the Set-Cookie header in the lab.

### 9.2 Verifying a Token in Python

```python
import jwt
from datetime import datetime, timezone

token = "lab-token"
secret = "lab-secret"

claims = jwt.decode(
    token,
    secret,
    algorithms=["HS256"],
    audience="lab-api",
    issuer="lab-auth",
)
print(claims["sub"])
```

Purpose: decode and verify a JWT with explicit constraints. The `algorithms` list prevents algorithm confusion. `audience` and `issuer` ensure the token was meant for this service. `jwt.decode` checks the signature and expiry. Dependencies: the PyJWT package. Expected output is the subject claim. Security implication: omitting the algorithm restriction can allow a forged token. Common error: calling `jwt.decode` with `verify=False`. Verification: alter one character in the token and confirm verification fails.

### 9.3 Comparing Models

| Model | State location | Revocation | Scale |
|---|---|---|---|
| Server session | Server | Delete record | Needs shared store |
| Signed token | Client | Short expiry or deny list | Stateless |
| Opaque token | Server | Delete record | Lookup per request |

The table shows why many systems use both. A short-lived signed token reduces lookup cost, while a refresh token stored on the server allows revocation.

### 9.4 Decision Checklist

- Does every protected route run authentication?
- Is authorization repeated for each object?
- Are roles read from verified state?
- Are cookies marked Secure, HttpOnly, and SameSite?
- Are tokens verified for signature, expiry, issuer, and audience?
- Are authorization failures logged without exposing details?

> [!warning]+ Do not implement cryptography by hand
>
> Use maintained libraries for signing and verification. Hand-written token parsing and signature checks are a frequent source of critical flaws.

A final practical point concerns logging. Record the identity, the action, the resource, and the decision, but avoid writing tokens or passwords. Logs are read by defenders and by attackers who gain access to monitoring systems, so they must follow the same data minimization rules as responses.

## 10. Summary

Authentication establishes identity; authorization decides permission. Both belong on the server before business logic. Sessions and tokens each have trade-offs, and authorization must be repeated per object. Role-based and attribute-based models suit different needs. Secure cookies, strict token verification, middleware order, and deny-by-default design prevent the common failures. A route review shows how to find a missing control.

## References

- [OWASP Top 10 2025](https://owasp.org/Top10/2025/) — OWASP. 2025. Accessed 2026-11-26.
- [Django authentication documentation](https://docs.djangoproject.com/en/5.2/topics/auth/) — Django Software Foundation. Accessed 2026-11-26.
- [Flask sessions documentation](https://flask.palletsprojects.com/en/stable/api/#flask.session) — Pallets Projects. Accessed 2026-11-26.
- [express-session documentation](https://github.com/expressjs/session) — Express.js. Accessed 2026-11-26.
- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. 2015. Accessed 2026-11-26.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
