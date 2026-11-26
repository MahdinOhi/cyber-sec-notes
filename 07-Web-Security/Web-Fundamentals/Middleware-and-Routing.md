---
title: Middleware and Routing
aliases:
  - Web Middleware and Routing
  - Request Pipeline
tags:
  - web-security
  - web-fundamentals
  - architecture
  - framework
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Middleware and Routing

> [!info]+ Key idea
>
> Middleware is code that runs on the way into a request handler and often on the way back out. Routing decides which handler receives a request. Together they form a pipeline where security checks such as authentication, validation, and headers are applied, and where a single ordering mistake can leave a route unprotected.

## 1. Introduction and Fundamentals

When a web server receives a request, it must decide what code should run. Routing is the process of matching the request method and path to a handler function. A route such as `GET /users/5` maps to a function that reads user number five.

Before the handler runs, a framework usually passes the request through a chain of small functions called middleware. Each middleware can inspect or modify the request, return a response early, or call the next function in the chain. Common middleware handles logging, parsing, authentication, compression, and security headers.

The pipeline model is powerful because it centralizes cross-cutting concerns. Instead of writing authentication code in every handler, a developer registers one middleware that guards a group of routes. The risk is that the model depends on order. A handler that responds before a middleware executes will skip that middleware's control.

Key terms include handler (the function that produces a response), route (a pattern that maps requests to handlers), pipeline (the ordered chain of middleware), next (the call that passes control onward), and short-circuit (returning a response before calling next).

## 2. The Request Pipeline

The following diagram shows a typical pipeline in both directions.

```mermaid
flowchart TD
  A["Request arrives"] --> B["Logging middleware"]
  B --> C["Body parsing middleware"]
  C --> D["Authentication middleware"]
  D --> E["Authorization middleware"]
  E --> F["Route handler"]
  F --> G["Response passes back through middleware"]
  G --> H["Security headers added"]
  H --> I["Response sent"]
```

In the diagram, the request moves downward through logging, parsing, authentication, and authorization before reaching the handler. The response then moves back upward, where headers are added before it is sent. A middleware that returns early, such as one that rejects an unauthenticated request, stops the downward flow and may still send a response.

### 2.1 Routing Fundamentals

A router matches the HTTP method and path. Many frameworks also support path parameters, such as `/users/:id`, which capture part of the path into a variable. Route order matters when patterns overlap. A general route registered before a specific one can shadow it.

### 2.2 Middleware Scope

Middleware may be global, applied to every request, or scoped to a group of routes. Global middleware suits logging and header setting. Scoped middleware suits authentication for a protected area. An explicit scope reduces the chance of accidental coverage gaps.

### 2.3 Error Handling Middleware

Error middleware runs when a handler throws an exception. It converts the error into a response. In development it may show a stack trace; in production it should return a generic message and log details internally. Verbose production errors are a common source of information disclosure.

## 3. Technical Internals

### 3.1 Express.js Middleware Order

Express.js executes middleware in registration order. A call to `next()` passes control onward. If a middleware never calls `next()`, the chain stops. This is both a feature and a source of bugs.

### 3.2 Django Middleware

Django middleware classes wrap the request and response. The framework calls them in the order listed in the `MIDDLEWARE` setting on the way in and in reverse order on the way out. SecurityMiddleware adds several headers and should be placed early.

### 3.3 Flask Hooks

Flask provides hooks such as `before_request` and `after_request`. These functions run before and after the handler for every request. Blueprints allow hooks to be scoped to a group of routes, which is useful for applying authentication to an API section.

### 3.4 Parameter Parsing

Path parameters and query parameters are strings unless a framework converts them. Validation should check types explicitly. A route that expects an integer id but receives arbitrary text may produce an error or, worse, be passed into a query unchecked.

## 4. Security Analysis

### 4.1 Threat Model

The attacker looks for routes that skip security middleware, patterns that match unexpectedly, and handlers that trust unparsed values. They may send requests with unusual paths, encoded characters, or trailing slashes to reach a different handler than intended.

### 4.2 Common Failures

A route registered before an authentication middleware is unprotected. A generic error handler reveals stack traces. A path pattern with a wildcard exposes file-like routes. A parser that accepts duplicate parameters may be confused by conflicting values. These failures are configuration and design issues rather than exotic attacks.

### 4.3 Detection and Prevention

Detection includes route inventory from framework introspection and negative tests against every route. Prevention includes global deny-by-default middleware, explicit allowlists for public routes, consistent error handling, and route tests that assert authentication behavior.

## 5. Practical Implementation

### 5.1 An Express.js Pipeline

```javascript
const express = require('express');
const helmet = require('helmet');
const app = express();

app.use(helmet());
app.use(express.json({ limit: '100kb' }));

function authenticate(req, res, next) {
  if (!req.headers.authorization) return res.status(401).end();
  next();
}

app.use('/api', authenticate);

app.get('/api/data', (req, res) => res.json({ ok: true }));
app.get('/health', (req, res) => res.json({ status: 'ok' }));
```

Purpose: build a pipeline with security headers, a bounded body parser, scoped authentication, and one public route. `helmet` sets several protective headers. `express.json` limits body size to reduce resource abuse. `app.use('/api', authenticate)` applies authentication only to API routes. Dependencies: Express.js and the `helmet` package. Expected behavior: `/health` is public and `/api/data` requires a token. Security implication: the scope of authentication is explicit. Common error: registering a public route under `/api` after the guard by mistake. Verification: call both routes without a token and confirm the different results.

### 5.2 Django Middleware Setting

```python
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
]
```

Purpose: order middleware so security headers and sessions are available before authentication-dependent code runs. `SecurityMiddleware` adds headers. `SessionMiddleware` attaches the session. `CsrfViewMiddleware` enforces CSRF tokens. `AuthenticationMiddleware` attaches the user. Dependencies: Django. Security implication: placing authentication before session handling would fail because the session is not yet available. Common error: removing CSRF middleware for an API without an alternative protection. Verification: run `python manage.py check --deploy`.

### 5.3 Flask Blueprint Hook

```python
from flask import Blueprint, session, jsonify

api = Blueprint('api', __name__)

@api.before_request
def require_login():
    if 'user_id' not in session:
        return jsonify(error='authentication required'), 401
```

Purpose: apply authentication to all routes in a blueprint. `before_request` runs before each handler in the blueprint. Dependencies: Flask. Expected behavior: unauthenticated requests to blueprint routes return 401. Security implication: scoping the hook prevents accidental coverage of public routes. Common error: registering public routes inside the protected blueprint. Verification: add a test route and confirm the guard runs.

### 5.4 A Vulnerable and Secure Error Handler

The vulnerable Express handler returns internal details.

```javascript
app.use((err, req, res, next) => {
  res.status(500).send(err.stack);
});
```

The secure handler logs details and returns a generic message.

```javascript
app.use((err, req, res, next) => {
  console.error(err);
  res.status(500).json({ error: 'internal server error' });
});
```

Purpose: avoid information disclosure through error responses. A stack trace reveals file paths and library versions. The secure version writes details to server logs and sends a generic message. Dependencies: Express.js. Expected behavior: clients see a generic error. Security implication: logs must be access-controlled because they may contain sensitive context. Common error: forgetting the four-argument signature that marks error middleware in Express. Verification: trigger an error and inspect both the response and the log.

## 6. Advanced Topics

### 6.1 Route Inventory and Testing

Frameworks can list registered routes. A test can iterate over them and assert that protected routes return 401 without credentials. This catches a route added later without a guard. It is a practical form of regression testing for access control.

### 6.2 Middleware in Serverless Functions

Serverless platforms provide their own routing and middleware layers. The same ordering principles apply. A shared wrapper can enforce authentication and validation before the function body runs.

### 6.3 Reverse Proxy Layers

A reverse proxy may add or remove headers before a request reaches the application. Application middleware must know which headers it can trust. Trusting a user identity header from an untrusted client allows impersonation.

## 7. Common Mistakes and Misconceptions

Assuming middleware order does not matter is wrong. Registration order defines behavior in most frameworks.

Believing one global guard covers every route is risky. Explicitly list public routes and test them.

Returning stack traces in production leaks internal information.

Using unbounded body parsers allows large payloads to consume memory.

Trusting identity headers without verifying the proxy that set them allows spoofing.

## 8. Worked Example: Finding a Middleware Gap

### 8.1 The Route List

| Route | Registered guard | Intended protection |
|---|---|---|
| GET /api/profile | authenticate | Yes |
| GET /api/orders | authenticate | Yes |
| POST /api/export | None after refactor | Yes, missing |
| GET /health | None | No, public |

### 8.2 The Test

```javascript
const routes = ['/api/profile', '/api/orders', '/api/export', '/health'];
for (const path of routes) {
  const res = await fetch('https://127.0.0.1:8443' + path);
  console.log(path, res.status);
}
```

Purpose: probe every route without credentials and print status codes. `fetch` sends each request. Dependencies: Node.js 18 or newer and a lab server. Expected output is illustrative statuses. Interpretation: a 200 on `/api/export` reveals a missing guard. Common error: following redirects, which can hide the real status. Verification: compare with the intended protection table.

### 8.3 The Fix

Register the guard before the affected route and re-run the probe.

```javascript
app.use('/api', authenticate);
app.post('/api/export', (req, res) => res.json({ exported: true }));
```

Purpose: move the guard so it applies to the export route. Dependencies: Express.js. Expected behavior: `/api/export` returns 401 without a token. Security implication: deny by default is safer than remembering to guard each route. Verification: repeat the probe and confirm the status changes.

> [!important]+ Test after every route change
>
> A refactor that moves route registration can silently change which middleware applies. Automated route probes catch this class of regression.

## 9. Worked Example: Building and Testing a Pipeline

### 9.1 A Layered Express Application

```javascript
const express = require('express');
const helmet = require('helmet');
const app = express();

app.disable('x-powered-by');
app.use(helmet());
app.use(express.json({ limit: '64kb' }));

app.use((req, res, next) => {
  res.setHeader('X-Request-Id', req.headers['x-request-id'] || 'local');
  next();
});

function requireAuth(req, res, next) {
  const token = req.headers.authorization;
  if (!token) return res.status(401).json({ error: 'unauthorized' });
  req.user = { id: 1 };
  next();
}

app.use('/api', requireAuth);
app.get('/api/me', (req, res) => res.json({ id: req.user.id }));
app.get('/health', (req, res) => res.json({ ok: true }));

app.use((err, req, res, next) => {
  console.error(err);
  res.status(500).json({ error: 'internal server error' });
});
```

Purpose: assemble a complete pipeline with header hardening, bounded parsing, a request identifier, scoped authentication, a public route, and safe error handling. `disable('x-powered-by')` removes a version-revealing header. `helmet` sets several headers. The identifier middleware demonstrates request-level work. The error handler is last. Dependencies: Express.js and `helmet`. Expected behavior: `/api/me` requires a token and `/health` does not. Security implication: each cross-cutting control appears once. Common error: adding routes after the error handler, which then cannot catch their errors. Verification: probe both routes with curl.

### 9.2 Testing the Pipeline

```bash
for path in /health /api/me; do echo "== $path"; curl -s -o /dev/null -w "%{http_code}\n" https://127.0.0.1:8443$path; done
```

Purpose: confirm that public and protected routes behave differently. The loop prints status codes only. Dependencies: a lab server. Expected output is illustrative: `/health` returns 200 and `/api/me` returns 401. Interpretation: a different result indicates an ordering or scope mistake. Verification: add a token header and confirm `/api/me` returns 200.

### 9.3 Common Ordering Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Auth middleware after a route | Route is public | Register guard first |
| Error handler before routes | Errors not caught | Register last |
| Body parser after a route | Body is undefined | Register parser first |
| Header middleware after a response | Header missing | Register before handlers |
| Broad wildcard before specific route | Wrong handler matches | Order specific first |

### 9.4 Review Questions for a Pipeline

- Which middleware runs on every request?
- Which routes are intentionally public?
- Where is the request body parsed and bounded?
- Where are security headers added?
- How are errors converted to responses?
- What test proves that a protected route rejects anonymous access?

> [!note+] Middleware is security-relevant code
>
> Treat middleware changes with the same review rigor as authentication changes, because a reordering can remove a control without changing any handler.

### 9.5 Duplicate Parameters and Parser Confusion

Some frameworks allow a query string to contain the same key more than once, such as `?role=user&role=admin`. Different parsers choose different values, and a downstream check may see one value while another component sees a different one. This is a form of parser differential and can undermine authorization decisions. A safe approach rejects duplicate keys at the parser boundary or uses a library with a single documented behavior.

```javascript
app.use((req, res, next) => {
  const keys = Object.keys(req.query);
  if (new Set(keys).size !== keys.length) {
    return res.status(400).json({ error: 'duplicate query key' });
  }
  next();
});
```

Purpose: reject query strings with duplicate keys before handlers run. `Object.keys` lists the parsed keys and `Set` removes duplicates. A size mismatch triggers a 400 response. Dependencies: Express.js with the default query parser. Expected behavior: a request with repeated keys is rejected. Security implication: consistent parsing removes ambiguity that attackers can exploit. Common error: placing this middleware after a handler that already read `req.query`. Verification: send a request with a duplicated key and confirm the 400 response.

When reviewing an unfamiliar application, start by listing the pipeline in execution order rather than reading handlers one by one. This reveals which global controls exist and where exceptions are introduced. Most middleware defects become obvious when the order is written down clearly.

## 10. Summary

Routing maps requests to handlers, and middleware processes them in order on the way in and out. Express.js, Django, and Flask implement the pattern differently but share the same risks. Security middleware must run before handlers that need it. Common failures include unprotected routes, verbose errors, and unbounded parsing. Route inventory tests reveal gaps after refactors.

## References

- [Express.js middleware documentation](https://expressjs.com/en/guide/using-middleware.html) — Express.js. Accessed 2026-11-26.
- [Django middleware documentation](https://docs.djangoproject.com/en/5.2/topics/http/middleware/) — Django Software Foundation. Accessed 2026-11-26.
- [Flask blueprints documentation](https://flask.palletsprojects.com/en/stable/blueprints/) — Pallets Projects. Accessed 2026-11-26.
- [Helmet.js documentation](https://helmetjs.github.io/) — Helmet.js contributors. Accessed 2026-11-26.
- [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/) — OWASP. Accessed 2026-11-26.
