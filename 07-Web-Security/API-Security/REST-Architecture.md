---
title: REST Architecture
aliases:
  - Representational State Transfer
  - RESTful API
tags:
  - web-security
  - api
  - rest
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# REST Architecture

> [!info]+ Key idea
>
> REST is an architectural style for web services that uses resources, standard HTTP methods, and stateless requests. It became the default shape of public APIs because it maps naturally to the web. Its constraints are helpful for scale, but they do not provide security by themselves. Every REST endpoint must still enforce authentication, authorization, validation, and limits.

## 1. Fundamentals: what REST means

Representational State Transfer (REST) is an architectural style for distributed systems. Roy Fielding described it in his 2000 doctoral dissertation. REST is not a protocol and not a standard with a version number. It is a set of constraints. A service that follows the constraints is called RESTful.

The central idea is the resource. A resource is a thing with an identity, such as a user, an order, or a photo. Each resource has a address called a uniform resource identifier (URI). A client interacts with a resource by sending an HTTP request to its URI. The request includes a method that states the desired action.

REST uses the vocabulary of HTTP. This is a deliberate choice. HTTP already defines methods, status codes, headers, and caching. A RESTful API reuses them instead of inventing a new language. A client that understands HTTP can often understand a REST API without a special library.

### 1.1 The six constraints

Fielding defined six constraints. Understanding them helps explain both the benefits and the limits of REST.

1. Client-server separation. The client handles presentation and the server handles data and logic. The two can evolve independently.
2. Statelessness. Each request from a client contains all the information needed to understand it. The server does not store client context between requests. This is detailed in [[Stateless-Communication]].
3. Cacheability. Responses must declare whether they can be cached. Caching reduces network traffic and load.
4. Uniform interface. Resources are identified consistently, methods have standard meanings, and messages are self-describing.
5. Layered system. A request may pass through proxies, gateways, and load balancers without the client knowing. This is the basis of [[API-Gateways]].
6. Code on demand, which is optional. The server may send executable code, such as JavaScript, to the client.

The first five constraints are widely applied. The sixth is rare in APIs because it introduces risk and complexity.

> [!note]+ Terminology
>
> A resource is a named thing, such as `/users/42`. A representation is a particular format of that thing, such as a JSON document. An identifier is the URI that names the resource. A method is the action, such as GET or PUT. A collection is a resource that groups other resources, such as `/users`.

### 1.2 Why REST became popular

REST won because it fits the web. Early web services used SOAP, which is examined in [[RPC-and-SOAP]]. SOAP required complex envelopes and a separate description language. REST used ordinary HTTP and readable URLs. Developers could test a REST endpoint with a browser or curl. The lower barrier led to wide adoption.

REST also scales. Statelessness means a load balancer can send each request to any server. Caching reduces repeated work. These properties matter for large public APIs.

## 2. Architecture and technical internals

### 2.1 Resources and URIs

A well-designed REST API uses nouns for resources and HTTP methods for actions. The URI identifies what, and the method states what to do.

| Method | Meaning | Example | Safe | Idempotent |
|---|---|---|---|---|
| GET | Read a representation | GET `/users/42` | Yes | Yes |
| POST | Create a resource or trigger an action | POST `/users` | No | No |
| PUT | Replace a whole resource | PUT `/users/42` | No | Yes |
| PATCH | Partially update a resource | PATCH `/users/42` | No | No |
| DELETE | Remove a resource | DELETE `/users/42` | No | Yes |

Safe methods do not change server state. Idempotent methods produce the same result no matter how many times they are repeated. These properties matter for retries and caching. A client may safely retry a GET or a PUT. A client should not blindly retry a POST, because it may create duplicate records. The note [[HTTP-Methods]] in the web fundamentals chapter explains method semantics in detail.

Identifiers should be opaque and unpredictable where possible. A sequential integer identifier invites enumeration. An attacker who sees `/users/42` will try `/users/41` and `/users/43`. This flaw is called broken object level authorization and is covered in [[API-Object-Level-Authorization]].

### 2.2 Status codes and responses

REST APIs communicate outcomes with HTTP status codes. Using the right code helps clients and monitoring tools.

```mermaid
flowchart TD
  R["Client sends request"] --> V{"Is input valid?"}
  V -- "No" --> E400["Return 400 Bad Request"]
  V -- "Yes" --> A{"Is caller authenticated?"}
  A -- "No" --> E401["Return 401 Unauthorized"]
  A -- "Yes" --> Z{"Is action allowed?"}
  Z -- "No" --> E403["Return 403 Forbidden"]
  Z -- "Yes" --> X{"Does object exist?"}
  X -- "No" --> E404["Return 404 Not Found"]
  X -- "Yes" --> OK["Return 2xx with representation"]
```

The figure shows a typical decision flow. Security professionals should note the order. Authentication comes before authorization, and both come before object access. Returning 404 instead of 403 for a hidden object can reduce information leakage, but the application must still perform the authorization check internally. The note [[API-Error-Handling]] explains how to balance useful errors with secrecy.

Common status groups are:

- 2xx for success. 200 means a successful read, 201 means a created resource, and 204 means success with no body.
- 3xx for redirection. 304 means the cached copy is still valid.
- 4xx for client errors. 400 means bad input, 401 means missing credentials, 403 means denied action, 404 means not found, and 429 means too many requests.
- 5xx for server errors. 500 means an unexpected fault, and 503 means the service is unavailable.

### 2.3 Headers and content negotiation

REST messages carry metadata in headers. Important request headers include `Authorization`, which carries credentials, `Content-Type`, which describes the body, and `Accept`, which states the desired response format. Important response headers include `Content-Type`, `Cache-Control`, and `ETag`.

Content negotiation lets a client ask for a particular representation. A client may send `Accept: application/json` or `Accept: application/xml`. The server chooses a supported format. A mismatch can cause parser differences, which attackers study. The note [[Content-Negotiation]] explains the mechanism.

Caching headers deserve security attention. A response that contains private data must not be cached by shared proxies. The header `Cache-Control: no-store` prevents storage. The note [[API-Output-Filtering]] explains how to keep sensitive fields out of responses.

### 2.4 HATEOAS and discoverability

Hypermedia as the engine of application state (HATEOAS) is the idea that a response includes links to related actions. A client discovers what it can do next by following links instead of hard-coding URIs. This is the strictest form of the uniform interface constraint. Many APIs skip it because clients find it complex. The security benefit is that a client cannot guess an action that the server did not offer. The security cost is that link generation must be authorized too, or links leak the existence of hidden resources.

## 3. Security analysis

### 3.1 Attack surface of a REST API

The attack surface includes every resource URI, every method, every parameter, and every header. A particular risk is that REST exposes object identifiers directly in the path. If the server checks only that the caller is logged in and not that the caller owns the object, an attacker can read another user's data by changing the identifier. This is broken object level authorization, the number one risk in the OWASP API Security Top 10 2023.

A second risk is function level authorization. A REST API often has administrative endpoints such as `POST /admin/users`. If the server hides the button in the interface but does not check the role on the request, an attacker can call the endpoint directly. See [[API-Function-Level-Authorization]].

A third risk comes from methods. A poorly configured server may accept an unexpected method on a route. An attacker who changes GET to PUT may modify data. Framework routing must be explicit about allowed methods.

### 3.2 Root causes

REST failures usually come from three assumptions.

1. The developer assumes that an obscuring interface is an authorization control. Hiding a button is not a control.
2. The developer assumes that a valid token grants access to every object. A token proves identity, not ownership.
3. The developer trusts query parameters for filtering without binding the filter to the caller. A request for `/users?tenant=5` lets the attacker choose another tenant.

Each assumption is corrected by an explicit server-side check on every request.

> [!warning]+ Common mistake
>
> A frequent mistake is to rely on a web application firewall to stop object level attacks. A request to `/users/43` looks identical to a legitimate request. Only application logic that knows the caller and the ownership relation can decide. Infrastructure cannot replace object level authorization.

### 3.3 Impact

A successful REST attack can expose another user's records, create objects in another tenant, escalate a normal user to administrator, or delete data. Because REST APIs often return complete objects, a single flaw can leak many fields at once. The note [[API-Output-Filtering]] explains how field level filtering reduces the damage.

### 3.4 Detection

Detection relies on request logs and anomaly signals. Useful signals include many requests with changing object identifiers, a spike in 403 responses, calls to administrative paths from ordinary accounts, and unexpected methods. The note [[API-Logging]] describes the log schema. The note [[API-Traffic-Inspection]] describes how to inspect traffic in a lab.

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 A vulnerable FastAPI endpoint and the secure version

The vulnerable handler below checks only that the caller is logged in. It does not check ownership.

```python
from fastapi import FastAPI, HTTPException, Header

app = FastAPI()

@app.get("/orders/{order_id}")
def get_order(order_id: int, x_user: str = Header(...)):
    # INSECURE: any authenticated user can read any order
    return lookup_order(order_id)

def lookup_order(order_id):
    return {"id": order_id, "owner": "alice", "total": 99.5}
```

In this code the `x_user` header is accepted but never used for authorization. An attacker who sends `X-User: bob` can read Alice's order by requesting `/orders/1`. A header supplied by the client is not proof of identity in a real system. Authentication must come from a verified token, which is covered in [[REST-API-Authentication]].

The secure version checks ownership against a trusted source.

```python
@app.get("/orders/{order_id}")
def get_order_secure(order_id: int, user=Depends(require_user)):
    order = lookup_order(order_id)
    if order is None:
        raise HTTPException(status_code=404, detail="not found")
    if order["owner"] != user.id:
        raise HTTPException(status_code=404, detail="not found")
    return order
```

This version uses a dependency `require_user` that validates a token and returns a trusted user object. It compares the owner field to the authenticated user. It returns 404 for both a missing object and a forbidden object, which avoids revealing whether the identifier exists. The comparison uses data from the server-side token, not a client-supplied header.

> [!note]+ Prerequisites
>
> The secure example assumes a `require_user` dependency that verifies a signed token. That dependency is described in [[REST-API-Authentication]]. Running the snippets requires FastAPI and Uvicorn installed in a local virtual environment. Bind the server to `127.0.0.1` with `uvicorn main:app --host 127.0.0.1 --port 8000`.

### 4.2 Django REST Framework with object permissions

Django REST Framework includes object level permissions through `get_object`.

```python
from rest_framework.permissions import BasePermission
from rest_framework.viewsets import ModelViewSet

class IsOwner(BasePermission):
    def has_object_permission(self, request, view, obj):
        return obj.owner_id == request.user.id

class OrderViewSet(ModelViewSet):
    serializer_class = OrderSerializer
    permission_classes = [IsOwner]

    def get_queryset(self):
        return Order.objects.filter(owner=self.request.user)
```

This code applies two layers. The queryset filters orders to those owned by the caller, so enumeration fails at the database. The `IsOwner` permission checks the specific object for detail views. The combination prevents both list and detail leakage. A common error is to define only `has_object_permission` and forget to filter the queryset, which leaves the list endpoint exposed.

### 4.3 Express.js with explicit method and role checks

```javascript
const express = require('express');
const app = express();

// INSECURE: no role check on the route
app.post('/admin/users', (req, res) => {
  createUser(req.body);
  res.status(201).json({ created: true });
});

// SECURE: role check before any work
function requireAdmin(req, res, next) {
  if (!req.user || req.user.role !== 'admin') {
    return res.status(403).json({ error: 'forbidden' });
  }
  next();
}

app.post('/admin/users', requireAdmin, (req, res) => {
  createUser(req.body);
  res.status(201).json({ created: true });
});

app.listen(3000, '127.0.0.1');
```

The first route accepts any caller. The second route inserts a middleware that checks the role from a trusted `req.user` object set by authentication middleware. Both routes are shown to contrast the flaw and the fix. In a real application only the secure route should exist. The `listen` call binds to the loopback address for local testing. Illustrative output for a forbidden request is a 403 response with the JSON body `{"error":"forbidden"}`.

## 5. Advanced topics

### 5.1 REST at scale

Large REST deployments use gateways, caching, and replication. A gateway terminates TLS, enforces rate limits, and routes requests. Caching reduces load on read-heavy endpoints. Replication spreads requests across servers. Each layer adds a trust boundary. The note [[Reverse-Proxies-API]] explains the proxy role.

A subtle risk arises with caching and personalized responses. If a shared cache stores a response that includes user-specific data, another user may receive it. The `Vary` header and `Cache-Control: private` help. The note [[HTTP-Caching-and-Conditional-Requests]] explains caching semantics.

### 5.2 Versioning REST APIs

APIs evolve. A breaking change requires a new version. Common strategies put the version in the path, in a header, or in media types. Path versioning such as `/v1/users` is simple but exposes version information. Header versioning keeps URLs clean but is harder to discover. The notes [[API-Versioning]] and [[API-Versioning-Risks]] compare the options and explain how old versions become security liabilities.

### 5.3 REST compared with other styles

| Style | Strength | Weakness |
|---|---|---|
| REST | Simple, cacheable, uses HTTP vocabulary | Over-fetching or under-fetching data, many round trips |
| GraphQL | Client selects exact fields, one round trip | Complex authorization and query cost control |
| gRPC | Fast binary transport, strong typing | Harder to inspect, needs HTTP/2 and client stubs |
| SOAP | Formal contracts and enterprise tooling | Verbose, complex, less common in new public APIs |

The choice affects security. GraphQL needs query depth limits, covered in [[GraphQL-Query-Depth-and-Complexity]]. gRPC needs careful transport security, covered in [[gRPC-Fundamentals]]. SOAP needs XML parser hardening, covered in [[RPC-and-SOAP]].

### 5.4 Research and current practice

Researchers have studied how real REST APIs fail in practice. A recurring finding is that documentation often disagrees with implementation. Attackers exploit the gap by sending requests that are valid for one version but unexpected for another. Automated schema testing, covered in [[API-Schema-Testing]], checks agreement. The OpenAPI Specification, covered in [[OpenAPI-Specifications]], provides a machine-readable contract that tools can test.

> [!important]+ Key takeaway
>
> REST maps resources to URIs and actions to HTTP methods. Its constraints of statelessness and uniform interface improve scale and clarity. They do not authorize anything. Every endpoint must authenticate the caller, authorize the specific object and function, validate input, filter output, and limit use. Frameworks help with routing and validation, but the checks belong in application code on every request.

## 6. Summary

Representational State Transfer is a set of constraints that shape APIs around resources, URIs, HTTP methods, and status codes. Its benefits are simplicity, cacheability, and horizontal scale. Its risks come from direct object identifiers, exposed methods, and the temptation to treat interface hiding as authorization. The main defences are object level authorization, function level authorization, strict input validation, output filtering, correct status codes, and careful cache headers. Secure examples in FastAPI, Django REST Framework, and Express.js show the same rule in three frameworks. Old versions and shared caches require ongoing attention.

## 7. Extended analysis: designing and testing a REST contract

A REST API succeeds or fails at its contract. The contract is the set of resources, methods, parameters, status codes, and representations that the server promises to support. A clear contract helps clients and testers. An ambiguous contract creates room for attacks, because an attacker can send requests that the contract does not describe and then observe how the server reacts. Contract-first design means writing that description before code. The OpenAPI Specification, covered in [[OpenAPI-Specifications]], is the usual format. A team that writes the contract first can review the security requirements before implementation begins.

The most important part of the contract is the mapping between methods and state changes. A method is safe when it does not change server state. A method is idempotent when repeating it has the same effect as calling it once. These properties are defined in RFC 9110 and they matter for retry logic. A client may retry a GET or a PUT without fear of duplicate effects. A client must not blindly retry a POST, because each retry may create another record. An attacker who understands this can amplify a single POST into many records by intercepting and replaying it.

| Method | Safe | Idempotent | Retry guidance |
|---|---|---|---|
| GET | Yes | Yes | Safe to retry and cache |
| HEAD | Yes | Yes | Safe to retry, no body |
| OPTIONS | Yes | Yes | Safe to retry, used for preflight |
| PUT | No | Yes | Safe to retry with the same body |
| PATCH | No | No | Retry may apply a delta twice |
| POST | No | No | Retry may create duplicates |
| DELETE | No | Yes | Safe to retry, second call returns 404 |

A secure implementation registers only the methods that a route needs. A framework that automatically maps every method to one handler creates an unnecessary surface. Express.js allows explicit `router.get` and `router.post` registration. FastAPI declares methods on decorators. Django REST Framework uses view sets with explicit actions. The note [[API-Endpoints-and-Resources]] explains why explicit method registration reduces risk.

A second part of the contract is the meaning of each status code. A client uses the code to decide what to do next. A monitoring tool uses it to measure health. A developer who returns 200 for every outcome breaks both. A validation failure should return 400 or 422. A missing credential should return 401. A denied action should return 403. A missing or forbidden object should return 404. A rate limit should return 429. An unexpected fault should return 500 and nothing more. The note [[API-Error-Handling]] explains the details.

The following sequence exercises a complete lifecycle against a local service. It assumes a FastAPI application running on the loopback address with a token issued by a local test authority.

```bash
TOKEN="dummy-local-token"
curl -i -H "Authorization: Bearer $TOKEN" http://127.0.0.1:8000/orders
curl -i -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{"item":"lamp"}' http://127.0.0.1:8000/orders
curl -i -X PUT -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{"item":"lamp","qty":2}' http://127.0.0.1:8000/orders/1
curl -i -X DELETE -H "Authorization: Bearer $TOKEN" http://127.0.0.1:8000/orders/1
```

Each command has a purpose. The `-i` flag prints response headers so that status codes and headers such as `Retry-After` can be inspected. The `-X` flag selects the method. The `-H` flag adds a header. The `-d` flag supplies a JSON body. The `TOKEN` variable stands in for a real token; the value shown is a placeholder and will be rejected by a service that verifies signatures. Illustrative outcomes are 200 for the list, 201 for the create, 200 for the replace, and 204 for the delete. These outcomes are derived from the code, not captured evidence. Verify them against the running service.

A common error in this test is reusing the same object identifier after deletion and expecting 200. A correct implementation returns 404 because the object no longer exists. Another common error is sending a POST with a body that contains a client-controlled owner field. A correct implementation derives the owner from the verified token and ignores that field, as described in [[API-Mass-Assignment]].

Caching is a third part of the contract that deserves security review. A GET response may be cached if it is public. A response that contains private data must carry `Cache-Control: private` or `no-store`. A shared cache that stores a private response can serve it to another user. The `Vary` header is needed when the response depends on a header such as `Authorization`. The note [[HTTP-Caching-and-Conditional-Requests]] explains the mechanism in the fundamentals chapter.

> [!note]+ Practical checklist
>
> Register only the methods each route needs. Return precise status codes. Keep safe and idempotent methods semantically pure. Set cache headers that match the sensitivity of the data. Derive ownership from verified identity. Test the full lifecycle with a local client and record the actual responses.

A well-designed REST contract is not more secure because it is elegant. It is more secure because it removes ambiguity. Every unexpected request has an obvious place in the model and a predictable response. That predictability makes unusual traffic stand out in logs, which is where detection begins.

## References

- [Fielding, R. T. Architectural Styles and the Design of Network-based Software Architectures (2000)](https://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm) - University of California, Irvine. 2000. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) - Internet Engineering Task Force. 2022. Accessed 2026-11-26.
- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/) - OWASP. 2023. Accessed 2026-11-26.
- [FastAPI documentation](https://fastapi.tiangolo.com/) - FastAPI project. Accessed 2026-11-26.
- [Django REST Framework permissions](https://www.django-rest-framework.org/api-guide/permissions/) - Django Software Foundation. Accessed 2026-11-26.
- [Express.js routing documentation](https://expressjs.com/en/guide/routing.html) - Express.js project. Accessed 2026-11-26.
- [MDN Web Docs: HTTP status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) - Mozilla. Accessed 2026-11-26.
