---
title: API Endpoints and Resources
aliases:
  - REST Endpoints
  - API Resources
tags:
  - web-security
  - api
  - design
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Endpoints and Resources

> [!info]+ Key idea
>
> An endpoint is the address where an API operation is available. A resource is the thing the operation acts on. Well-designed resources make an API predictable, but predictable identifiers also make it easy for an attacker to enumerate objects. Security depends on treating every endpoint as a public decision point and every identifier as untrusted input.

## 1. Fundamentals: endpoints and resources

An endpoint is a combination of a uniform resource locator (URL) path and an HTTP method. For example, `GET /users/42` is an endpoint that reads a user. `DELETE /users/42` is a different endpoint on the same resource. The path identifies what, and the method states the action.

A resource is a named thing that the API manages. Common resources include users, orders, products, and documents. A collection resource groups individual resources. The path `/users` names the collection. The path `/users/42` names one member.

Good resource design follows a few rules.

- Use nouns, not verbs. Prefer `/orders` over `/getOrders`.
- Use plural names for collections. Prefer `/users/42` over `/user/42`.
- Nest related resources carefully. `/users/42/orders` reads as orders that belong to user 42.
- Keep identifiers opaque where enumeration is a risk.
- Use query parameters for filtering, sorting, and pagination, covered in [[Pagination-Filtering-Sorting]].

These rules improve clarity and tooling. They do not provide security. An attacker does not care that a path uses a noun. The attacker cares that the endpoint changes data or returns private information.

> [!note]+ Terminology
>
> An endpoint is a path and method pair. A resource is a named entity in the API model. An identifier is a value that names one resource, such as `42`. A collection is a resource that contains other resources. A subresource is a resource nested under another, such as `/users/42/orders`. A parameter is a value supplied in the path, query string, header, or body.

### 1.1 Why resource design matters for security

Design shapes the attack surface. A single endpoint with a sequential identifier invites enumeration. An attacker who sees `/invoices/100` will try `/invoices/99` and `/invoices/101`. If the server checks only that the caller is logged in, the attacker reads other people's invoices. This is broken object level authorization, covered in [[API-Object-Level-Authorization]].

Nested resources can reduce some mistakes. A path like `/users/42/orders` tells the server which user owns the orders. The server can derive ownership from the parent path instead of trusting a query parameter. But the server must still verify that the authenticated user matches `42`. A well-shaped path is not a check.

### 1.2 Direct object references

A direct object reference is a value in a request that names a database object. REST APIs use them constantly. The identifier may be an integer, a universally unique identifier (UUID), or a hash. Any of them can be stolen from logs, shared links, or error messages.

A UUID is harder to guess than an integer, but it is not authorization. If a UUID leaks through a shared link or a log, the attacker can use it. The secure control is still an ownership check on every request. Treat obscurity as a small layer of defence, not the main control.

## 2. Architecture and technical internals

### 2.1 Anatomy of an endpoint

A request to an endpoint contains several parts.

```http
GET /api/v1/users/42/orders?status=open&limit=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer dummy-token
Accept: application/json
```

This request targets the orders of user 42. It filters by status and limits the result. It carries a bearer token and asks for JSON. Each part is input.

- The path segment `42` names the user and must be authorised.
- The query parameter `status` controls filtering and must be validated against allowed values.
- The query parameter `limit` controls pagination and must be bounded.
- The token must be verified before any data is read.
- The `Accept` header chooses a representation and must be handled safely.

An insecure server may trust the path to imply ownership. A secure server verifies that the token belongs to user 42 and returns 404 if it does not. The note [[REST-API-Authentication]] explains token verification.

### 2.2 Routing and parameter binding

A web framework matches the request path to a handler through routing. Framework routing extracts parameters from the path and binds them to handler arguments. Binding is a trust boundary because values arrive as strings from the client.

```mermaid
flowchart TD
  A["Request arrives"] --> B["Router matches path template"]
  B --> C["Router extracts path parameters"]
  C --> D["Type conversion and validation"]
  D --> E["Authentication middleware"]
  E --> F["Ownership check on parent resource"]
  F --> G["Handler queries data"]
  G --> H["Response filtering"]
  H --> I["Response returns"]
```

The figure shows that type conversion and authorization happen before the handler reads data. A common error is to convert the identifier to an integer and immediately query the database without a permission check. Another error is to place authentication after the handler, so the handler runs even for unauthenticated callers.

### 2.3 Verbs and side effects

Methods have semantics. GET should be safe and should not change state. PUT should be idempotent. POST may create resources or trigger actions. A security problem arises when a service exposes a state-changing action through GET. A browser can trigger a GET request from an image tag or a link, so a state-changing GET is vulnerable to cross-site request forgery. The note [[API-CSRF-Risks]] explains the risk.

Action endpoints are sometimes necessary. A password reset or an approval step does not fit cleanly into create, read, update, delete (CRUD) shapes. A common pattern is a verb in the path, such as `POST /orders/42/approve`. This is acceptable if the method is POST and authorization is strict. The note [[API6-2023-Unrestricted-Access-to-Sensitive-Business-Flows]] explains how business flows can be abused.

### 2.4 Versioning in the path

Many APIs place a version in the path, such as `/api/v1/users`. This makes routing simple and version discovery easy. It also exposes which version is old, so an attacker will probe `v1` when `v2` exists. The notes [[API-Versioning]] and [[API-Versioning-Risks]] discuss the trade-off.

## 3. Security analysis

### 3.1 Attack surface

The attack surface created by endpoints and resources includes:

- Every path and method combination, including undocumented ones.
- Path identifiers that can be enumerated.
- Nested paths that may skip a parent ownership check.
- Query parameters that control data volume or access scope.
- Action endpoints that perform sensitive business steps.
- Old versions that remain deployed.

An attacker begins by enumerating endpoints. The note [[Endpoint-Enumeration]] explains how this is done in an authorised lab. Discovery often reveals administrative or debug endpoints that were never removed.

### 3.2 Root causes

Endpoint and resource failures come from four causes.

1. The developer checks identity but not ownership of the identifier.
2. The developer derives ownership from a client-supplied query parameter instead of the token.
3. The router allows methods that the handler was not written for.
4. Old versions keep the old path alive after security fixes were applied only to the new version.

Fixes follow directly. Check ownership from a trusted identity. Bind ownership to the token, not to a parameter. Declare allowed methods explicitly. Retire old versions or apply the same controls to them.

> [!warning]+ Common mistake
>
> A frequent mistake is to guard the collection endpoint but not the detail endpoint. A list at `/users` may filter to the caller's own records, while `/users/42` returns any record. An attacker skips the list and calls the detail endpoint directly. Test every endpoint independently.

### 3.3 Impact

A flaw in one endpoint can expose objects from every user. A nested resource flaw can leak an entire tenant's orders. An unprotected action endpoint can let a normal user perform an administrative step. The note [[API5-2023-Broken-Function-Level-Authorization]] describes function level failures in detail.

### 3.4 Detection and prevention

Detection includes logging endpoint paths after normalising identifiers, alerting on high identifier entropy or many 404 responses, and monitoring access to old versions. Prevention follows these steps.

1. Enumerate every endpoint in the OpenAPI Specification, covered in [[OpenAPI-Specifications]].
2. Require authentication on every endpoint except an explicit public list.
3. Authorize the object named in the path against the authenticated identity.
4. Bind nested resources to a parent that the caller owns.
5. Declare allowed methods on each route and reject the rest.
6. Apply fixes to every deployed version and remove dead versions.

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 An insecure nested endpoint and the secure version in FastAPI

```python
# INSECURE: parent id from path is trusted without an ownership check
from fastapi import FastAPI

app = FastAPI()

@app.get('/users/{user_id}/orders')
def list_orders(user_id: int):
    return query_orders(user_id)
```

This handler returns orders for any user identifier. A caller who changes `user_id` sees another user's orders. The secure version reads the identity from a verified token dependency.

```python
# SECURE: parent id must match the authenticated user
from fastapi import FastAPI, HTTPException, Depends

app = FastAPI()

@app.get('/users/{user_id}/orders')
def list_orders_secure(user_id: int, user=Depends(require_user)):
    if user.id != user_id:
        raise HTTPException(status_code=404, detail='not found')
    return query_orders(user_id)
```

The `require_user` dependency verifies a token and returns a trusted user object. A common error is to read a `user_id` from a query parameter or header instead of the token. That would let the attacker choose an identity. Install FastAPI and Uvicorn locally and bind to `127.0.0.1`. The illustrative response for an authorised call is a JSON array of orders. This output is not captured evidence.

### 4.2 Django REST Framework nested routes with a queryset filter

```python
from rest_framework.viewsets import ModelViewSet
from rest_framework.exceptions import NotFound

class UserOrdersViewSet(ModelViewSet):
    serializer_class = OrderSerializer

    def get_queryset(self):
        user_id = self.kwargs['user_id']
        if int(user_id) != self.request.user.id:
            raise NotFound()
        return Order.objects.filter(owner_id=user_id)
```

This view checks that the parent identifier matches the authenticated user before building the queryset. It returns 404 for a mismatch, which avoids revealing whether the parent exists to another caller. A common error is to filter only by the parent identifier and skip the match check. The note [[API-Object-Level-Authorization]] explains the broader pattern.

### 4.3 Express.js explicit method registration

```javascript
const express = require('express');
const app = express();

// SECURE: only declared methods are registered on the path
const router = express.Router();

router.get('/users/:userId/orders', requireUser, (req, res) => {
  if (req.user.id !== Number(req.params.userId)) {
    return res.status(404).json({ error: 'not found' });
  }
  res.json(queryOrders(req.params.userId));
});

router.post('/users/:userId/orders', requireUser, (req, res) => {
  if (req.user.id !== Number(req.params.userId)) {
    return res.status(404).json({ error: 'not found' });
  }
  res.status(201).json(createOrder(req.body, req.user.id));
});

app.use('/api/v1', router);
app.all('*', (req, res) => res.status(405).json({ error: 'method not allowed' }));
app.listen(3000, '127.0.0.1');
```

This code registers only GET and POST on the nested path. The final `app.all` returns 405 for any other method. An insecure alternative would register a catch-all handler that accepts every method. The secure version reduces the method attack surface. Install with `npm install express`. Illustrative response for a mismatched user is `{"error":"not found"}` with status 404. This output is not captured evidence.

## 5. Advanced topics

### 5.1 Resource models in microservices

In a microservice architecture, a resource may be assembled from several services. An order resource may combine data from an order service, a payment service, and a shipping service. Each service owns part of the representation. Authorization must be applied at each service. A gateway cannot assume that one check covers all parts. The note [[Service-to-Service-Authorization]] explains how services pass identity safely.

### 5.2 HATEOAS and link safety

Hypermedia as the engine of application state (HATEOAS) adds links to responses. Links tell a client what actions are available. If a server generates a link to an administrative action for a normal user, the link reveals the endpoint. The server should generate only links that the caller is allowed to follow. Link generation is therefore an authorization decision.

### 5.3 Identifier design

Random identifiers reduce casual enumeration. UUID version 4 values are 122 random bits, so guessing one is impractical. Hash identifiers can hide sequence but may collide or leak through length. The secure rule is unchanged. An identifier is a reference, not a secret, and authorization must stand on its own.

### 5.4 Research and current practice

Studies of real APIs show that endpoint documentation drifts from deployed routes. An old route remains live after a new version is released. Attackers find it through fuzzing and documentation diffs. Automated schema testing, covered in [[API-Schema-Testing]], compares declared routes with observed behaviour. A complete inventory, covered in [[API-Inventory-and-Shadow-APIs]], is the long-term control.

> [!important]+ Key takeaway
>
> Endpoints are path and method pairs. Resources are the named things they act on. Predictable paths help developers and attackers equally. Authenticate every endpoint, authorize every identifier against a trusted identity, bind nested resources to an owned parent, declare methods explicitly, and retire old versions. A well-designed path is clarity, not security.

## 6. Summary

An endpoint combines a path and an HTTP method. A resource is the named object that the endpoint manages. Good design uses nouns, plural collections, careful nesting, and bounded query parameters. Security requires more. Every identifier must be checked against the authenticated identity, nested resources must bind to an owned parent, methods must be explicit, and old versions must be patched or removed. FastAPI, Django REST Framework, and Express.js examples show insecure handlers and their secure versions.

## 7. Extended analysis: modelling a resource hierarchy

A resource hierarchy is the map of what an API owns. Drawing this map before writing routes exposes authorization decisions early. Consider a local library service. It has authors, books, loans, and members. A book belongs to an author. A loan connects a book to a member. The hierarchy suggests paths such as `/authors/{authorId}/books`, `/books/{bookId}/loans`, and `/members/{memberId}/loans`. Each path implies a parent that the caller must be allowed to access.

The security value of the hierarchy is that it makes ownership explicit. A request to `/members/42/loans` carries the parent identifier. The server can check that the authenticated user is member 42 before reading any loan. A request to `/loans/9` carries only the loan identifier. The server must load the loan and discover its member, then check ownership. The nested form gives the server a cheap early check. The flat form requires a deeper check. Both are valid if implemented correctly, but the nested form makes the decision obvious to a reviewer.

```mermaid
flowchart TD
  A["Member 42"] --> B["Books borrowed by member 42"]
  A --> C["Loans of member 42"]
  B --> D["Reviews of a book"]
  C --> E["Fines on a loan"]
  F["Attacker changes parent id"] --> G["Ownership check denies request"]
```

The figure shows how a hierarchy narrows access. An attacker who changes `42` to `43` reaches a different parent. The ownership check denies the request before child data is read. A common error is to check the parent but fetch the child by its own identifier without verifying that it belongs to that parent. A loan from another member could then appear under member 42. The note [[API-Object-Level-Authorization]] explains the general rule.

A second design question is where to place actions. Pure REST represents state changes as updates to resources. Real applications need operations such as renewing a loan or paying a fine. A common pattern is a controller resource with a verb in the path, such as `POST /loans/9/renew`. This is acceptable when the method is POST and the operation is authorized. The operation must not be reachable through GET, because a browser can trigger a GET from an image tag. The note [[API-CSRF-Risks]] explains the consequence.

The following commands exercise a local service that implements this hierarchy. They assume the server runs on the loopback address and a valid test token.

```bash
TOKEN="dummy-local-token"
curl -i -H "Authorization: Bearer $TOKEN" http://127.0.0.1:8000/members/42/loans
curl -i -H "Authorization: Bearer $TOKEN" http://127.0.0.1:8000/members/43/loans
curl -i -X POST -H "Authorization: Bearer $TOKEN" http://127.0.0.1:8000/loans/9/renew
```

The first command lists loans for the authenticated member. The second requests another member's loans and should be denied. The third attempts a state-changing action and requires a permission check. The `-i` flag shows headers, and `-X POST` selects the method. Illustrative outcomes are 200 for the first, 404 for the second, and 200 or 403 for the third depending on the caller's permission. These outcomes are not captured evidence.

A third design question is identifier format. A sequential integer reveals the size of a collection and invites enumeration. A UUID version 4 value is harder to guess but is still a reference, not a secret. A hash of an internal identifier can leak through length or collision behaviour. The secure rule is independent of format. Check ownership from verified identity on every request. Obscurity only slows casual probing.

| Design choice | Security effect | Recommendation |
|---|---|---|
| Nested path with parent | Enables an early ownership check | Use when a clear parent owns the child |
| Flat path with child id | Requires a deeper check | Use for global resources with explicit policy |
| Verb in path | Exposes a business action | Use POST and an explicit permission |
| Sequential identifier | Easy enumeration | Prefer random identifiers plus authorization |
| Query parameter for tenant | Client chooses scope | Bind tenant to the token instead |

Documentation closes the loop. Every path in the hierarchy should appear in the OpenAPI document, covered in [[OpenAPI-Specifications]]. A route that exists in code but not in the document is a shadow endpoint. Automated tests compare the two and report drift. The note [[Endpoint-Enumeration]] explains how an attacker finds undocumented routes by fuzzing. A defender should find them first.

> [!important]+ Design principle
>
> A resource hierarchy is a tool for reasoning, not a security boundary by itself. The boundary is the server-side check on every request. Use the hierarchy to make those checks obvious and consistent, then test every path with a second user account.

## References

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) - Internet Engineering Task Force. 2022. Accessed 2026-11-26.
- [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines) - Microsoft. Accessed 2026-11-26.
- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023: API1 Broken Object Level Authorization](https://owasp.org/API-Security/2023/en/1-broken-object-level-authorization/) - OWASP. 2023. Accessed 2026-11-26.
- [FastAPI documentation](https://fastapi.tiangolo.com/) - FastAPI project. Accessed 2026-11-26.
- [Django REST Framework routing](https://www.django-rest-framework.org/api-guide/routers/) - Django Software Foundation. Accessed 2026-11-26.
- [Express.js routing documentation](https://expressjs.com/en/guide/routing.html) - Express.js project. Accessed 2026-11-26.
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html) - OpenAPI Initiative. Accessed 2026-11-26.
