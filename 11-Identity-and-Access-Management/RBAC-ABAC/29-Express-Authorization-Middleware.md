---
title: Express Authorization Middleware
module: Identity and Access Management
category: Implementation
difficulty: Intermediate
tags:
  - identity-and-access-management
  - express
  - javascript
  - middleware
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://expressjs.com/en/guide/using-middleware.html
  - https://owasp.org/Top10/A01_2021-Broken_Access_Control/
---

# Express Authorization Middleware

> [!info]+ Key idea
>
> Express middleware is a natural enforcement point for authorization. A middleware function can require authentication, check a role or permission, verify object ownership, and terminate the request before it reaches a handler. Every protected route must include the middleware.

> [!warning]+ Route coverage
> >
> Middleware protects only the routes where it is registered. A single route added without the check creates an open endpoint. Group protected routes under a shared router so that coverage is visible.

## Introduction

Express applications handle requests through a chain of middleware functions. Each function may modify the request, send a response, or call the next function. Authorization fits this model well. A middleware function runs before a route handler, evaluates the request, and either calls `next()` or returns a denial.

Using middleware as the enforcement point has advantages. The check is centralised, consistent, and hard to forget when routes share a router. It runs before business logic, so a denial never reaches the handler. It can attach the decision context to the request for logging.

The main risk is incomplete coverage. Express allows many ways to define routes, and a developer can add one without the middleware. A small application may attach checks route by route. A larger application should create a protected router and mount all sensitive routes under it.

This note uses JavaScript with synthetic users and permissions. Run the examples in a local project with Node.js. Never hardcode secrets or real user data.

## Prerequisites and Installation

The example requires Node.js and Express.

```bash
mkdir iam-express-lab
cd iam-express-lab
npm init -y
npm install express
```

No authentication library is included because the focus is authorization. A production application must use a maintained authentication library and validate tokens properly. A decoded token is not a validated token.

## Authentication Middleware

Authorization assumes that identity is known. The first middleware establishes an authenticated principal from a validated session or token.

```javascript
const express = require("express");
const app = express();

function authenticate(req, res, next) {
  const sessionId = req.cookies && req.cookies.session_id;
  if (!sessionId) {
    return res.status(401).json({ error: "authentication required" });
  }
  const session = SESSION_STORE.get(sessionId);
  if (!session || session.expiresAt < Date.now()) {
    return res.status(401).json({ error: "invalid session" });
  }
  req.principal = session.principal;
  req.tenantId = session.tenantId;
  return next();
}
```

The example assumes a server-side session store. A missing or expired session produces an explicit denial. The authenticated principal is attached to the request for later middleware. Never take a role list from a request header. It must come from the trusted session.

## Role and Permission Middleware

A requireRole middleware checks that the principal holds a role.

```javascript
function requireRole(role) {
  return (req, res, next) => {
    if (!req.principal) {
      return res.status(401).json({ error: "authentication required" });
    }
    const roles = req.principal.activeRoles || [];
    if (!roles.includes(role)) {
      return res.status(403).json({ error: "forbidden" });
    }
    return next();
  };
}
```

The factory returns a middleware configured for one role. It denies when no principal exists, which protects against ordering mistakes. A generic 403 message avoids leaking the role structure to clients. The detailed reason belongs in the server log.

A permission-based version is often better because it decouples checks from role names.

```javascript
function requirePermission(permission) {
  return (req, res, next) => {
    const permissions = req.principal ? req.principal.permissions : [];
    if (!permissions.includes(permission)) {
      return res.status(403).json({ error: "forbidden" });
    }
    return next();
  };
}
```

Use exact string comparison. Accepting a prefix or a case-insensitive match creates a bypass. Permission values should come from a controlled vocabulary.

## Object Ownership Middleware

Function-level checks are not enough. A user with permission to read invoices must still be limited to invoices they own or that belong to their tenant.

```javascript
function requireOwnership(loadInvoice) {
  return async (req, res, next) => {
    const invoice = await loadInvoice(req.params.invoiceId, req.tenantId);
    if (!invoice || invoice.tenantId !== req.tenantId) {
      return res.status(404).json({ error: "not found" });
    }
    if (invoice.ownerId !== req.principal.id) {
      return res.status(404).json({ error: "not found" });
    }
    req.invoice = invoice;
    return next();
  };
}
```

Returning 404 for both a missing object and a forbidden object avoids leaking existence. The loader must filter by tenant in the database query, not after fetching. The tenant check is repeated in the middleware as defence in depth.

## Applying Middleware to Routes

A protected router makes coverage clear.

```javascript
const protectedRouter = express.Router();
protectedRouter.use(authenticate);

protectedRouter.get(
  "/invoices/:invoiceId",
  requirePermission("billing.view_invoice"),
  requireOwnership(loadInvoice),
  (req, res) => res.json(req.invoice)
);

protectedRouter.post(
  "/invoices/:invoiceId/approve",
  requirePermission("billing.approve_invoice"),
  requireOwnership(loadInvoice),
  (req, res) => res.json({ approved: true })
);

app.use("/api", protectedRouter);
```

Every route under the router passes through authentication. Each handler adds the permission and ownership checks it needs. A reviewer can inspect one router to see the protected surface.

An unprotected route mounted elsewhere bypasses all of this. Keep sensitive handlers inside the protected router and review any route registered outside it.

## Hybrid Attribute Checks

A middleware can also evaluate contextual attributes. The example below requires multi-factor authentication and a corporate network for an export.

```javascript
function requireStrongContext(contextProvider) {
  return async (req, res, next) => {
    const ctx = await contextProvider(req);
    if (ctx.authenticationStrength !== "mfa" ||
        ctx.network !== "corporate" ||
        ctx.deviceManaged !== true) {
      return res.status(403).json({ error: "context requirements not met" });
    }
    return next();
  };
}
```

The context provider must derive values from trusted components. A client-supplied header that claims a corporate network is not acceptable. Take network information from the connection or a trusted proxy, and device state from a management service.

## Security Considerations

Fail closed. Every middleware must deny when required data is missing. A check that calls `next()` when a principal is absent is a fail-open path.

Use 401 for missing authentication and 403 for insufficient authorization. Use 404 to hide object existence. Consistent status codes help clients and tests.

Do not trust request headers for roles or tenant identifiers. Derive them from the validated session.

Log denials with a reason and a correlation identifier. Repeated denials from one principal may indicate probing.

Keep permission strings stable and centralised. Scatter constants across a codebase and mismatches will appear.

## Common Errors

Forgetting `return` before `res.status(...).json(...)` can let execution continue to `next()` in some code paths. Always return the response.

Registering authorization middleware after the handler has no effect. Middleware order matters.

Applying a check to a router but mounting sensitive routes outside it leaves them exposed.

Comparing role names case-insensitively or by prefix creates a bypass.

Trusting a decoded token without verifying signature, issuer, audience, and expiry is not authorization.

## Limitations

Middleware protects requests that pass through it. Background jobs, internal scripts, and direct database access do not. Those paths need their own controls.

Express middleware does not provide role hierarchy, constraints, or policy versioning. A dedicated authorization service is needed for those features.

## Summary

> [!important]+ Key points to remember
> >
> Use middleware as the enforcement point. Group protected routes under a shared router. Check authentication, then permissions, then object ownership and tenant scope. Derive attributes from trusted sources, fail closed, and test every route directly.

## Related Notes

- [[28-Django-Permission-Decorators]] — the equivalent in Django.
- [[01-RBAC-Fundamentals]] — the model behind role checks.
- [[32-Multi-Tenant-Access-Checks]] — tenant scoping.
- [[31-Authorization-Unit-Tests]] — testing middleware.

## Detailed Middleware Design

Authorization middleware in Express should be small and composable. Each middleware answers one question: is there a session, is the required permission present, does the object belong to the caller. Combining small functions is easier to test and reuse than one large function with many branches. A shared protected router applies authentication once, and each route adds the checks it needs.

A fail-closed middleware denies whenever required data is missing. If the session is absent, return 401. If the principal lacks the permission, return 403. If the object is missing or belongs to another tenant, return 404. Do not return different messages for a missing object and a forbidden object, because that leaks existence. Write the detailed reason to the server log with a correlation identifier.

Action attributes must be derived from the real operation. A route that deletes a record must construct a delete action in the context, regardless of what the client claims. A route that exports data must include the destination and record count in the action attributes so that a policy can enforce a threshold. The enforcement point knows these values, which is why it is the correct place to build the context.

## Contextual Checks in Middleware

A middleware can require strong context before a sensitive operation. It asks a trusted provider for authentication strength, network zone, and device posture. Values from request headers are claims, not facts. Network information should come from the connection or a trusted proxy. Device posture should come from a management service. Authentication strength should come from the authentication service.

The middleware should deny when the provider fails. A provider that returns an empty value must be treated as unavailable, not as unrestricted. Cache only stable values with short lifetimes, and include the tenant and principal in the cache key.

## Testing Middleware Thoroughly

Unit tests call the middleware function with a fake request and assert whether it calls next or sends a denial. These tests verify logic. Integration tests start a local server and call the real routes. They verify that the middleware is actually registered. Both are needed. A correct middleware function that is not attached to a route provides no protection.

Create two synthetic tenants with the same user identifiers and role names but different objects. Assert that a request under tenant A cannot read tenant B's object. Assert that a role assigned in tenant A is not active in tenant B. Assert that a client-supplied tenant header is ignored. These tests catch the most serious multi-tenant defects.

## Operational Checklist

Confirm that every sensitive route is inside the protected router. Confirm that authentication runs before authorization checks. Confirm that each middleware returns explicitly so that the handler does not run after a denial. Confirm that role and permission strings are exact and centralised. Confirm that object loaders filter by tenant in the query. Confirm that denials are logged with a reason. Confirm that token validation is complete where tokens are used.

## Common Deployment Failures

A protected router mounted after a catch-all route may never be reached. A middleware that calls next after sending a response causes a second response. A check that reads roles from a request header allows privilege escalation. A tenant value taken from a query string allows cross-tenant access. A case-insensitive role comparison allows a variant to match. Each of these failures is small in code and large in consequence.


## Complete Request Walkthrough

A synthetic request arrives at the protected router with a session cookie. The authentication middleware looks up the session in a server-side store and confirms it has not expired. It attaches the principal, the active roles, the permission set, and the tenant to the request object. Every later middleware reads these values from the request, never from headers or query parameters. This is the foundation of the enforcement chain.

The permission middleware checks that the principal carries the exact string required by the route. A permission value of `billing.view_invoice` must match exactly. The check does not use case-insensitive comparison or prefix matching, because both create bypasses. If the permission is absent, the middleware returns 403 and writes a denial event with a correlation identifier. It does not call next, so the handler never runs.

The ownership middleware loads the invoice with a query that filters by identifier and tenant. If the row belongs to another tenant or does not exist, it returns 404. This single response avoids leaking existence. If the row belongs to the session tenant but the owner does not match the principal, it also returns 404. Only when both checks pass does it attach the object to the request and call next. The handler can then assume that the object is valid and authorised.

A contextual middleware may run before the handler for sensitive operations. It asks a trusted provider for authentication strength, network zone, and device posture. If any value is missing or fails a condition, it denies. The provider does not read client-supplied headers. Network information comes from the connection or a trusted proxy, device posture from a management service, and authentication strength from the authentication service.

## Building the Context for ABAC Decisions

When an Express application uses an ABAC decision service, the enforcement point constructs the request context. The subject attributes come from the validated session, which obtained them from an authoritative source. The object attributes come from the loaded resource. The action attributes come from the route itself: a delete handler constructs a delete action regardless of client input. The environment attributes come from the application host, the connection, and trusted providers.

The context must be complete before it is sent. A missing attribute produces an Indeterminate result in the decision engine, which the enforcement point treats as deny. This is safe but causes false denials if the context builder forgets a required value. Maintain a list of attributes required by each policy and verify that the builder supplies them. A test can compare the context keys against the policy registry.

Never accept a role list, a tenant identifier, or a clearance value from a request header. These are claims, and a client can set them to anything. The only values that may come from a request are the object identifier and the operation parameters, and even those must be validated. The tenant comes from the session, the roles come from the assignment store, and the attributes come from authoritative providers.

## Failure Behaviour at Every Step

Fail-closed behaviour must hold at every step. If the session store is unavailable, authentication fails and the request is denied. If the permission set cannot be loaded, the middleware denies. If the object loader fails, the middleware denies. If the decision service is unavailable, the middleware denies. If the context provider fails, the middleware denies. An exception handler that logs and calls next is a fail-open path and must be removed.

There is a temptation to fail open for availability, especially when a decision service is slow. The safer response is to reduce latency with short-lived caches of stable data and redundant service instances. A degraded mode may be defined for emergencies, but it must be explicit, narrow, logged, and time-limited. It must never be the default behaviour of an exception handler.

Return the correct status. A missing session produces 401. A present session with insufficient authority produces 403. A forbidden or missing object produces 404. A denied contextual check produces 403. Consistent status codes help clients and make tests meaningful. The detailed reason goes to the server log, not the response, so that the role and policy structure is not revealed.

## Testing Strategy in Practice

Unit tests call each middleware with a fake request object. They verify that a missing session produces a denial, that a wrong permission produces a denial, that a cross-tenant object produces 404, and that a successful check calls next. These tests are fast and cover the logic. They do not prove that the middleware is attached to a route.

Integration tests start a local server with the real router and call endpoints with an HTTP client. They assert the exact status for each scenario. Create two synthetic tenants with the same user identifiers and role names but different objects. A request under tenant A must not read tenant B's object even when the identifier is valid in both. A client-supplied tenant header must be ignored. A role assigned in tenant A must not be active in tenant B.

Add a route inventory test that enumerates registered paths and confirms that each protected path is inside the protected router. This test catches the most common coverage defect: a new endpoint registered outside the middleware chain. Run all tests in continuous integration so that a change cannot remove a check silently.

## Operational Review Checklist

Review the router structure at least once a release. Confirm that every sensitive handler is behind authentication. Confirm that each handler declares the permission it needs. Confirm that object loaders filter by tenant in the query. Confirm that owner checks use the authenticated principal. Confirm that middleware returns explicitly after a denial. Confirm that permission strings are defined centrally and compared exactly. Confirm that no request header influences role, tenant, or attribute values. Confirm that denials are logged with a reason and correlation identifier. Confirm that token validation, where tokens are used, checks signature, issuer, audience, and expiry.

These checks are short enough to apply to a small application and important enough to apply to a large one. A single gap in the chain can expose every object in the system, so the review is worth the time.


## Additional Example: Approval Endpoint

A synthetic approval endpoint requires four checks. Authentication establishes the session. A permission check requires `billing.approve_invoice`. An ownership check confirms the invoice belongs to the session tenant. A separation check confirms the principal is not the creator of the invoice. Each check is a small middleware in the chain.

The separation check loads the invoice creator identifier and compares it with the principal identifier. A match produces a generic denial. The detailed reason goes to the log. This implements the same rule as an RBAC constraint, but at the request layer. A better design enforces it in the shared authorization service so that other endpoints inherit the rule, but the middleware pattern shows how enforcement is composed.

A test suite for this endpoint asserts five cases: missing session, wrong permission, wrong tenant, self-approval, and a valid approval. Each case has an exact expected status. The self-approval case is the one that protects against fraud, and it is the one most likely to be omitted by a team that only tests happy paths.

## Final Operational Note

Middleware is the enforcement point, not the policy store. Keep policy decisions in a shared service or a shared module so that changes apply everywhere. The middleware should be thin: build the context, ask for the decision, enforce it, and log. Authorization logic duplicated across ten middleware functions will drift. A thin enforcement layer with a central decision service scales better and is easier to audit.


## Final Review Scenario

A synthetic route returns customer records. It sits inside a protected router. Authentication produces a principal with a tenant and a permission set. The permission middleware requires the exact read permission. The object loader filters by identifier and tenant. The contextual middleware requires a managed device. The decision service returns Permit. The handler returns the record. The log records a correlation identifier, the principal, the tenant, the role, the policy version, and the decision.

Now remove the object loader's tenant filter. The route still passes every other check, but a user can read another customer's record by changing the identifier. A tenant test with two synthetic customers catches the defect. This scenario shows why each check must be tested independently: the other controls cannot compensate for a missing tenant predicate.

## Final Practical Rule

Keep enforcement thin and central. The middleware should build a context, ask for a decision, enforce it, and log. Policy decisions should live in one shared module or service so that a change applies everywhere. A thin enforcement layer with a central decision service is easier to test, easier to audit, and less likely to drift.


## Closing Note

Express middleware is a clean enforcement point when it is applied everywhere. Keep the router structure explicit, derive attributes from trusted sources, deny on every failure, and test both middleware logic and route coverage. A correct check that is not attached to a route is not a control.


## Additional Practice Note

Write a test that registers two routers: one protected and one unprotected with a deliberately harmless route. Assert that a request to the protected route without a session is denied and that the harmless route returns a normal response. The test documents which paths are sensitive and makes a future change to the router structure visible in the diff.


## Closing Reminder

A protected router is only as strong as its membership. Review the route inventory after every change. A new endpoint registered outside the chain is an open door, even when every existing endpoint is carefully checked. Keep authentication and authorization central, derive context from trusted sources, and verify tenant scope in the object loader.


## One Last Check

Confirm that each middleware returns explicitly after sending a denial, so that the handler cannot run. A missing return is a small mistake with a large consequence.

## References

- [Express middleware guide](https://expressjs.com/en/guide/using-middleware.html) — OpenJS Foundation. Accessed 2026-11-27.
- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. 2021. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020, errata 10 December 2020. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
- [OWASP Cheat Sheet Series: Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
