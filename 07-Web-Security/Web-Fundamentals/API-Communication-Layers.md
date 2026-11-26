---
title: API Communication Layers
aliases:
  - Web API Layers
  - API Communication Architecture
tags:
  - web-security
  - web-fundamentals
  - architecture
  - api
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Communication Layers

> [!info]+ Key idea
>
> An API (Application Programming Interface) is a defined way for programs to talk to each other. Web applications expose APIs over HTTP, and those APIs sit in layers that handle transport, authentication, validation, business logic, and data access. Each layer is a place where a control can be added or accidentally omitted.

## 1. Introduction and Fundamentals

An API defines the requests a program can make and the responses it will receive. In web systems, the most common style is REST (Representational State Transfer), which uses HTTP methods and URLs to identify resources. Other styles include GraphQL, a query language that lets a client request exactly the fields it needs, and gRPC, a high-performance framework that uses binary messages.

APIs are used in three places. A public API serves external customers. An internal API lets one service call another. A browser-facing API supplies data to the frontend. All three need the same security discipline, but the threats differ. A browser-facing API must handle cross-site requests; an internal API must handle service identity; a public API must handle abuse and rate limits.

The term layer refers to a distinct stage in processing a request. A request passes through transport, gateway, authentication, validation, logic, and data layers before a response returns. Thinking in layers helps developers place controls consistently.

Key terms include endpoint (a URL that accepts requests), resource (the thing an endpoint represents, such as a user), method (the HTTP verb describing the action), payload (the body of a request or response), schema (a formal description of allowed data), and versioning (a scheme for evolving an API without breaking clients).

## 2. The Layer Model

The following diagram shows a typical request path through API layers.

```mermaid
flowchart TD
  A["Client: browser or service"] --> B["Transport layer with TLS"]
  B --> C["Gateway: routing and rate limits"]
  C --> D["Authentication layer"]
  D --> E["Authorization layer"]
  E --> F["Validation layer"]
  F --> G["Business logic"]
  G --> H["Data access layer"]
  H --> I["Response serialization"]
  I --> A
```

In the diagram, a client reaches the service over TLS. A gateway routes the request and may enforce rate limits. Authentication establishes who is calling. Authorization decides whether the action is allowed. Validation checks the shape and content of input. Business logic performs the work. Data access reads or writes storage. The response is serialized and returned.

### 2.1 Transport Layer

The transport layer uses HTTPS so that data cannot be read or changed in transit. It also negotiates the HTTP version. Without TLS, every later control can be bypassed by an observer on the network.

### 2.2 Gateway Layer

A gateway is a single entry point for many services. It can terminate TLS, route requests, apply rate limits, and block obvious abuse. It should not be the only place authorization happens, because a request that reaches an internal service still needs a decision at that service.

### 2.3 Identity Layers

Authentication answers "who is calling?" Authorization answers "may they do this?" Both must run before business logic. A frequent mistake is to authenticate once at the gateway and assume internal services can trust the request. If internal traffic can be forged, that assumption fails.

### 2.4 Validation and Logic Layers

Validation checks types, lengths, formats, and business rules. It must happen on the server. Business logic then performs the operation using identifiers derived from the authenticated identity, not from a client-supplied field.

## 3. Technical Internals

### 3.1 REST Conventions

REST maps resources to URLs and actions to methods. GET reads a resource, POST creates one, PUT replaces one, PATCH changes part of one, and DELETE removes one. A well-designed API is predictable. A GET request should not change state, which matters for caching and for the safety of prefetching.

### 3.2 Request and Response Format

JSON is the dominant format. A request might carry a header `Authorization: Bearer <token>` and a body such as `{"name": "Ada"}`. A response carries a status code and a JSON body. Schema validation tools check that incoming JSON matches an expected structure before logic sees it.

### 3.3 Versioning

APIs evolve. Versioning can use a URL prefix such as `/v1/`, a header, or a media type. Each approach has trade-offs. URL prefixes are simple and visible; headers keep URLs clean but are harder to discover. A breaking change requires a new version; an additive field usually does not.

### 3.4 Idempotency

An operation is idempotent if repeating it has the same effect as doing it once. PUT is expected to be idempotent; POST usually is not. Clients may retry requests after a timeout, so a non-idempotent operation can run twice. APIs often accept an idempotency key from the client to deduplicate retries.

## 4. Security Analysis

### 4.1 Attack Surface

An API exposes every endpoint to anyone who can reach it. Attackers enumerate endpoints, send malformed payloads, and test whether one user can access another user's objects. Object-level authorization failures are among the most common API flaws and appear as BOLA in the OWASP API Security Top 10 2023.

### 4.2 Common Threats

Broken authentication occurs when tokens are accepted without proper validation. Excessive data exposure occurs when a response includes fields the client should not see. Unrestricted resource consumption occurs when a request can trigger expensive work without limits. Security misconfiguration appears when debug endpoints or verbose errors are exposed in production.

### 4.3 Detection and Prevention

Detection uses API inventory, automated schema testing, and log analysis. Prevention includes validating every request against a schema, enforcing authorization on each object, applying rate limits, returning only required fields, and keeping an accurate inventory of endpoints.

## 5. Practical Implementation

### 5.1 An Express.js API with Layered Checks

The following route shows authentication, validation, and authorization in order.

```javascript
const express = require('express');
const app = express();
app.use(express.json());

function authenticate(req, res, next) {
  const token = req.headers.authorization;
  if (!token) return res.status(401).json({ error: 'missing token' });
  req.userId = 1; // illustrative: real code verifies the token
  next();
}

function validate(req, res, next) {
  const name = req.body && req.body.name;
  if (typeof name !== 'string' || name.length > 80) {
    return res.status(400).json({ error: 'invalid name' });
  }
  next();
}

app.patch('/api/profile/:id', authenticate, validate, (req, res) => {
  if (Number(req.params.id) !== req.userId) {
    return res.status(403).json({ error: 'forbidden' });
  }
  res.json({ name: req.body.name });
});
```

Purpose: demonstrate ordered middleware layers. `authenticate` establishes identity. `validate` checks the payload. The final handler compares the resource id with the authenticated user and returns 403 on mismatch. Dependencies: Express.js 4.x. Expected output is a JSON response or an error status. Security implication: comparing with `req.userId` prevents a user from editing another user's profile. Common error: reading the id from the body instead of the authenticated identity. Verification: request another user's id and confirm the 403 response.

### 5.2 A Python Client Using the API

The `requests` library is a popular Python HTTP client.

```python
import requests

response = requests.patch(
    "https://127.0.0.1:8443/api/profile/1",
    json={"name": "Ada"},
    headers={"Authorization": "Bearer lab-token"},
    timeout=5,
    verify="/lab/ca.pem",
)
print(response.status_code, response.json())
```

Purpose: call the API with a JSON body, a bearer token, a timeout, and a trusted CA. `json=` serializes the body. `headers` supplies the token. `timeout` prevents an indefinite wait. `verify` pins the trusted certificate authority for the lab. Dependencies: the `requests` package and a lab server. Expected output is a status code and JSON. This output is illustrative. Security implication: never set `verify=False` outside a controlled test. Common error: omitting the timeout and hanging on an unresponsive service. Verification: confirm the server logs show the request.

### 5.3 A Vulnerable and Secure Response

The vulnerable response returns every database column.

```json
{"id": 1, "name": "Ada", "email": "ada@example.com", "password_hash": "..."}
```

The secure response returns only required fields.

```json
{"id": 1, "name": "Ada"}
```

Purpose: show excessive data exposure in a concrete form. A password hash must never leave the server. Even an email address may be unnecessary for a public profile. Security implication: build responses from an explicit allowlist of fields rather than serializing a whole object. Common error: returning an ORM object directly. Verification: inspect every response field and ask whether the client truly needs it.

## 6. Advanced Topics

### 6.1 GraphQL Considerations

GraphQL gives clients flexibility, which also creates risk. A deeply nested query can consume large resources, and a schema may expose fields that were not intended. Controls include query depth limits, complexity analysis, rate limiting, and field-level authorization. GraphQL is covered in the API Security module.

### 6.2 Service Meshes

A service mesh provides communication between services with mutual TLS, retries, and telemetry. It handles transport concerns but does not understand business authorization. Application code still decides whether an action is allowed.

### 6.3 API Inventory and Shadow Endpoints

Forgotten endpoints are a common source of breaches. An inventory built from gateway configuration, code scanning, and traffic analysis finds them. Any endpoint missing from the inventory should be investigated.

## 7. Common Mistakes and Misconceptions

Assuming a gateway makes services safe is wrong. Services must still authorize.

Believing that a REST API is automatically secure is incorrect. REST is a style, not a control.

Returning whole objects is convenient but leaks fields. Use explicit response shapes.

Treating internal APIs as trusted is dangerous. Internal networks are not safe by default.

## 8. Worked Example: Adding a Version and a Limit

### 8.1 The Scenario

An API must add a new field without breaking older clients and must limit expensive searches.

### 8.2 Versioned Route in Express.js

```javascript
app.get('/v2/products', authenticate, (req, res) => {
  const limit = Math.min(Number(req.query.limit) || 20, 100);
  res.json({ items: [], limit, version: 2 });
});
```

Purpose: expose a second version and cap the page size. `Math.min` bounds the requested limit so a client cannot ask for an enormous result. The response names the version. Dependencies: Express.js. Expected output is a JSON object with an empty list and a limit. Security implication: unbounded limits allow denial of service through large responses. Common error: trusting `req.query.limit` without conversion or bounds. Verification: request a limit of 10000 and confirm the response caps at 100.

### 8.3 Layer Checklist

| Layer | Control |
|---|---|
| Transport | TLS 1.2 or 1.3 |
| Gateway | Routing, rate limits, inventory |
| Authentication | Token signature and expiry |
| Authorization | Object-level decision |
| Validation | Schema and type checks |
| Logic | Identity-derived identifiers |
| Data | Parameterized queries |
| Response | Explicit field allowlist |

> [!note+] Order matters
>
> Validation before authorization can leak information through different error messages. Authenticate first, authorize next, then validate details.

## 9. Worked Example: Testing Authorization Boundaries

### 9.1 The Scenario

A local API has two users. Each user may read only their own orders. The tester uses curl to prove that the boundary works. All addresses are on localhost and the data is synthetic.

```bash
curl -s -H "Authorization: Bearer user-a-token" https://127.0.0.1:8443/api/orders/1
```

Purpose: request an order belonging to user A with user A's token. Dependencies: a lab API and a trusted CA. Expected output is a JSON object for that order. This output is illustrative. Verification: confirm the response contains only fields intended for that user.

```bash
curl -s -o /dev/null -w "%{http_code}\n" -H "Authorization: Bearer user-a-token" https://127.0.0.1:8443/api/orders/2
```

Purpose: request an order belonging to user B with user A's token. The `-o /dev/null` flag discards the body. `-w "%{http_code}\n"` prints only the status. Expected output is `403`. This is illustrative. Interpretation: a `200` would be a broken object-level authorization finding. Common error: returning `404` for an existing object can still leak existence through timing; many designs prefer a uniform response. Verification: repeat with user B's token and confirm access is granted.

### 9.2 Adding a Schema Check

The following Python example validates a payload before it reaches logic.

```python
from pydantic import BaseModel, Field

class ProfileUpdate(BaseModel):
    name: str = Field(min_length=1, max_length=80)

data = {"name": "Ada"}
update = ProfileUpdate(**data)
print(update.name)
```

Purpose: enforce a shape and length rule with a schema model. `BaseModel` defines the expected fields. `Field` adds constraints. Invalid data raises a validation error before business logic runs. Dependencies: the `pydantic` package. Expected output is the validated name. Security implication: schema validation rejects unexpected fields by default, which helps prevent mass assignment. Common error: accepting the whole request body and copying it into an object. Verification: pass an overlong name and confirm validation fails.

### 9.3 Rate Limiting in Middleware

A simple rate limiter tracks requests per identity. Production systems use a shared store such as Redis so limits apply across instances.

```javascript
const attempts = new Map();

function rateLimit(req, res, next) {
  const key = req.userId || req.ip;
  const now = Date.now();
  const prior = attempts.get(key) || { count: 0, reset: now + 60000 };
  if (now > prior.reset) { prior.count = 0; prior.reset = now + 60000; }
  prior.count += 1;
  attempts.set(key, prior);
  if (prior.count > 100) return res.status(429).json({ error: 'too many requests' });
  next();
}
```

Purpose: cap requests to one hundred per minute per identity. The map stores counts in memory. A 429 status tells the client to slow down. Dependencies: Express.js. Expected behavior: the 101st request in a minute is rejected. Security implication: an in-memory map is per-process, so it is only suitable for a single lab instance. Common error: using the raw IP without considering proxies. Verification: send 101 local requests and confirm the last returns 429.

### 9.4 Layer Review Table

| Layer | Question to ask |
|---|---|
| Transport | Is TLS enforced and current? |
| Gateway | Are routes inventoried and limits applied? |
| Authentication | Is the token signature and expiry checked? |
| Authorization | Is the object owner compared with the caller? |
| Validation | Is the payload checked against a schema? |
| Logic | Are identifiers derived from identity? |
| Data | Are queries parameterized? |
| Response | Are fields explicitly allowed? |

> [!important+] Test the negative case
>
> A positive test only proves the happy path. Security tests must try a different user's object, a malformed payload, and an excessive request rate.

## 10. Summary

API communication is organized into layers: transport, gateway, authentication, authorization, validation, logic, data, and response. Each layer owns a control. REST, GraphQL, and gRPC are different styles over the same layered model. Common failures include broken object-level authorization, excessive data exposure, and missing rate limits. An Express.js example shows the layers in code, and a Python client shows safe calling practices.

## References

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. 2022. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/) — OWASP. 2023. Accessed 2026-11-26.
- [Express.js routing documentation](https://expressjs.com/en/guide/routing.html) — Express.js. Accessed 2026-11-26.
- [requests documentation](https://requests.readthedocs.io/en/latest/) — Python Software Foundation community. Accessed 2026-11-26.
- [GraphQL security](https://graphql.org/learn/authorization/) — GraphQL Foundation. Accessed 2026-11-26.
