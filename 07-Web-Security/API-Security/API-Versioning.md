---
title: API Versioning
aliases:
  - REST API Versioning
  - API Version Strategy
tags:
  - web-security
  - api
  - design
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Versioning

> [!info]+ Key idea
>
> API versioning lets a service change its contract without breaking existing clients. Common strategies place the version in the path, a header, or a media type. Versioning is a compatibility tool, not a security control. Old versions often keep weaker controls, so every version needs the same authentication, authorization, validation, and limits.

## 1. Fundamentals: why APIs need versions

An API is a contract between a server and its clients. Clients are built by other teams and cannot be updated instantly. If the server changes a field name or removes an endpoint, those clients break. Versioning solves this by keeping more than one contract available at the same time.

A version is an identifier that tells the server which contract the client expects. The server routes the request to the matching implementation. Clients migrate at their own pace. Once no client uses an old version, it can be retired.

Versions change when a breaking change is needed. A breaking change removes a field, renames a field, changes a type, changes a method, or changes semantics. Adding an optional field is usually not breaking. Removing authentication from an endpoint is a breaking change in security terms and should never happen silently.

> [!note]+ Terminology
>
> A breaking change is a modification that makes existing clients fail. Backward compatible means existing clients keep working. A version identifier is a value that selects a contract. Deprecation is the announcement that a version will be retired. Sunset is the date when a version stops working.

### 1.1 Common versioning strategies

| Strategy | Example | Advantage | Disadvantage |
|---|---|---|---|
| URI path | `/api/v1/users` | Easy to see and route | Exposes version, clutters URLs |
| Query parameter | `/api/users?version=1` | Simple | Confuses caching and filtering |
| Custom header | `X-API-Version: 1` | Clean URLs | Hard to discover and test |
| Accept header media type | `Accept: application/vnd.api.v1+json` | Follows content negotiation | Complex for clients |

Path versioning is the most common. Header and media type versioning keep URLs stable but require clients to set headers correctly. The notes [[API-Versioning-Risks]] and [[Content-Negotiation]] discuss the trade-offs.

### 1.2 Semantic versioning versus API versioning

Semantic versioning uses a three-part number such as 2.4.1 for software releases. API versioning usually uses a single major number such as v1 or v2. The difference matters. A minor library release should not change the API contract. A new API version means the contract changed in a way clients must notice. Mixing the two confuses clients and testers.

## 2. Architecture and technical internals

### 2.1 Routing by version

A gateway or application router selects the implementation based on the version identifier.

```mermaid
flowchart TD
  A["Request arrives"] --> B{"Version in path?"}
  B -- "v1" --> C["Route to v1 handlers"]
  B -- "v2" --> D["Route to v2 handlers"]
  B -- "Missing or unknown" --> E["Return 400 or default version"]
  C --> F["Apply shared auth and validation"]
  D --> F
  F --> G["Run version-specific logic"]
  G --> H["Serialize with version-specific schema"]
```

The figure shows a good pattern. Authentication and core validation are shared. Only business logic and response shape differ by version. A bad pattern duplicates the whole control stack per version, so a security fix applied to v2 is forgotten in v1.

### 2.2 Shared middleware and version-specific handlers

The secure design places cross-cutting controls in shared middleware. Authentication, rate limiting, logging, and baseline validation apply to every version. Version-specific handlers add fields or change formats. This reduces the chance that one version lacks a control.

In FastAPI, an APIRouter with a prefix can group versioned routes. In Django REST Framework, URL configuration can map both versions to views that share base classes. In Express.js, a router mounted at `/api/v1` and one at `/api/v2` can use the same authentication middleware.

### 2.3 Deprecation headers

A server can announce a deprecation with response headers. The `Deprecation` header indicates that a version is obsolete. The `Sunset` header gives a date when it will stop working. Clients and monitoring tools can read these headers. They do not enforce anything, so the server must still track usage before removing a version.

### 2.4 Documentation per version

Each version needs its own OpenAPI document, covered in [[OpenAPI-Specifications]]. A single document that mixes versions misleads clients and testers. Automated testing should read each document separately and check that every declared endpoint still behaves as described. The note [[OpenAPI-Based-Testing]] explains the process.

## 3. Security analysis

### 3.1 Attack surface

Versioning expands the attack surface because it multiplies endpoints. A service with two versions has two copies of every route. An old version may lack a check that was added later. Attackers actively probe older versions for exactly this reason.

Other risks include:

- A default version chosen when the header is missing, which may be the oldest.
- A version value that is parsed loosely and maps to an unintended handler.
- Documentation that lists only the current version while old ones remain live.
- Deprecated versions that still accept administrative endpoints.

### 3.2 Root causes

Versioning failures come from three causes.

1. Security fixes are applied to one version only.
2. Old versions are never removed because a client might still use them.
3. The version selector is untrusted input that chooses a code path without validation.

The fixes are to share controls in middleware, track usage and retire versions, and validate the version value against an allowlist.

> [!warning]+ Common mistake
>
> A frequent mistake is to fix a broken object level authorization flaw in v2 and leave v1 running. An attacker simply calls the v1 path. The fix must be applied to every live version, or the old version must be shut down. This is a form of improper inventory management, covered in [[API9-2023-Improper-Inventory-Management]].

### 3.3 Impact

An old version with weaker controls can expose the same data as the current version. Because attackers know that old versions are neglected, they are often the first target. A single forgotten version can undo an otherwise strong security programme.

### 3.4 Detection and prevention

Detection includes logging version usage, alerting on traffic to deprecated versions, and scanning all versions in the inventory. Prevention follows these steps.

1. Keep one shared control stack for all versions.
2. Allowlist version values and reject unknown ones.
3. Apply every security fix to every live version.
4. Publish deprecation and sunset headers.
5. Track usage per version before retirement.
6. Remove dead versions and their routes from deployment.
7. Test all versions with the automated checks described in [[API-Security-Automation]].

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 Insecure version routing in Express.js and the secure version

```javascript
// INSECURE: unknown version silently falls back to old handlers
const express = require('express');
const app = express();

app.use('/api/v1', oldRoutes);   // old check missing
app.use('/api/v2', newRoutes);
app.use('/api', oldestRoutes);   // fallback exposes v1 again
app.listen(3000, '127.0.0.1');
```

This code mounts a fallback that routes any unknown version to the oldest handlers. An attacker can reach weak controls through `/api/anything`. The secure version allowlists versions and applies shared middleware.

```javascript
// SECURE: allowlisted versions with shared controls
const allowed = new Set(['v1', 'v2']);

app.use('/api/:version', (req, res, next) => {
  if (!allowed.has(req.params.version)) {
    return res.status(404).json({ error: 'unknown version' });
  }
  next();
}, sharedAuthMiddleware);

app.use('/api/v1', oldRoutes);
app.use('/api/v2', newRoutes);
```

The middleware checks the version against an allowlist before any route runs. It then applies authentication for both versions. A common error is to place the version check after the route handlers. Install with `npm install express`. Illustrative response for an unknown version is `{"error":"unknown version"}` with status 404. This output is not captured evidence.

### 4.2 FastAPI with versioned routers and shared dependencies

```python
from fastapi import FastAPI, APIRouter, Depends

app = FastAPI()
shared = [Depends(require_user)]

v1 = APIRouter(prefix='/api/v1', dependencies=shared)
v2 = APIRouter(prefix='/api/v2', dependencies=shared)

@v1.get('/users/{user_id}')
def get_user_v1(user_id: int, user=Depends(require_user)):
    return {'id': user_id, 'name': 'Alice'}

@v2.get('/users/{user_id}')
def get_user_v2(user_id: int, user=Depends(require_user)):
    return {'id': user_id, 'name': 'Alice', 'email': 'alice@example.local'}

app.include_router(v1)
app.include_router(v2)
```

Both routers share the `require_user` dependency, so authentication cannot be omitted from one version. The handlers differ only in response shape. Install FastAPI and Uvicorn locally and bind to `127.0.0.1`. The illustrative v2 response includes an email field, while v1 does not. This output is not captured evidence.

### 4.3 Deprecation headers in Django REST Framework

```python
from rest_framework.response import Response

class VersionedView(APIView):
    def get(self, request):
        response = Response({'status': 'ok'})
        response['Deprecation'] = 'true'
        response['Sunset'] = 'Wed, 31 Mar 2027 23:59:59 GMT'
        return response
```

This view marks itself as deprecated and announces a sunset date. Clients can detect the headers and plan migration. The headers do not remove the flaw. The team must still track usage and delete the route after the sunset date. A common error is to set deprecation headers but never retire the endpoint.

## 5. Advanced topics

### 5.1 Versioning in microservices

A change in one service may force a version bump in several clients. Service meshes and gateways can route by version header so that internal services stay stable. The note [[API-Gateways]] explains gateway routing. Service-to-service calls often use the same versioning rules, covered in [[Service-to-Service-Authorization]]. A version mismatch between services can cause subtle authorization gaps if claims are interpreted differently.

### 5.2 GraphQL and versioning

GraphQL often avoids explicit versions. Clients request fields, and the schema evolves by adding fields. Removing a field is a breaking change, so teams use deprecation directives instead. The note [[GraphQL-Schema]] explains the schema model. Security still requires field-level authorization regardless of version.

### 5.3 Cost of long-lived versions

Every live version increases maintenance work. It also increases documentation, testing, and inventory size. A pragmatic policy sets a maximum support window, publishes it, and enforces it. Usage telemetry tells the team when a version is safe to retire. Without telemetry, old versions remain forever.

### 5.4 Research and current practice

Studies of public APIs show that old versions frequently leak data because controls are added only to the new version. Automated diffing of OpenAPI documents helps find routes that exist but are undocumented. The note [[API-Discovery]] explains discovery techniques. A complete inventory, covered in [[API-Inventory-and-Shadow-APIs]], is the long-term defence.

> [!important]+ Key takeaway
>
> Versioning protects compatibility, not security. Put authentication, authorization, validation, logging, and rate limits in shared middleware so every version inherits them. Allowlist version values, apply fixes to every live version, announce deprecation with headers, and retire old versions after measuring usage.

## 6. Summary

API versioning keeps multiple contracts alive so clients can migrate. Common strategies use the path, a header, or a media type. The security risk is that old versions keep weaker controls. Share controls in middleware, allowlist version values, apply fixes everywhere, publish deprecation headers, and remove dead versions. Express.js and FastAPI examples show shared authentication across versioned routes.

## 7. Extended analysis: a version migration in practice

A version migration is a security project as much as a compatibility project. The goal is to move clients to a new contract while keeping the same controls everywhere. A team that treats migration as only a feature change will leave a weak version behind. This section walks through a realistic migration for a local orders API and highlights the decisions that matter.

The first decision is what triggers a new version. A breaking change requires it. Removing a field, renaming a field, changing a type, changing a method, or changing the meaning of a status code are all breaking changes. Adding an optional field is usually not. A security fix is not a breaking change and must never be delivered only in a new version. If a flawed authorization check is corrected, the fix belongs in every live version immediately. Waiting for clients to migrate leaves a window of exposure. The note [[API-Versioning-Risks]] explains why old versions are targeted.

The second decision is where the version appears. Path versioning such as `/api/v2/orders` is simple and visible. Header versioning keeps URLs stable. Media type versioning uses content negotiation. Path versioning is easiest to test and route, but it tells an attacker which version is old. Whatever the choice, the value must be validated against an allowlist. A server that accepts any path segment and chooses a handler dynamically may load an unintended module.

The third decision is how to share controls. A new version should not duplicate authentication, authorization, validation, logging, and rate limiting. Those belong in shared middleware. In FastAPI, an `APIRouter` can carry dependencies that apply to every route in that version. In Django REST Framework, a base view class can hold permission classes. In Express.js, a router can mount shared middleware before version-specific handlers. The earlier examples in this note show the pattern.

```mermaid
flowchart TD
  A["Client requests /api/v2/orders"] --> B["Version allowlist"]
  B --> C["Shared authentication"]
  C --> D["Shared rate limit"]
  D --> E["v2 handler with new schema"]
  A2["Client requests /api/v1/orders"] --> B
  B --> C
  C --> D
  D --> E2["v1 handler with old schema"]
```

The figure shows one control plane feeding two contract handlers. A fix to authentication or logging applies to both. Only the schema and response shape differ. This is the property that makes migration safe.

The fourth decision is documentation. Each version needs its own OpenAPI document. A single document that describes only v2 hides v1 from defenders. Attackers do not read only the document; they probe both paths. An accurate inventory is a defensive asset. The note [[OpenAPI-Specifications]] explains the document structure, and [[API-Schema-Testing]] explains how to compare documents with behaviour.

A migration test plan covers both versions during the overlap. For every endpoint, call it on v1 and v2 with the same low-privilege account and the same object identifier. Both must deny unauthorized access. Send a body with a privileged field such as `is_admin` to both create endpoints. Both must ignore it. Send an oversized body to both. Both must reject it. Any difference is a finding unless it is explicitly documented as a contract difference.

```bash
for v in v1 v2; do
  curl -s -o /dev/null -w "$v unauth %{http_code}\n" "http://127.0.0.1:8000/api/$v/orders"
  curl -s -o /dev/null -w "$v enum %{http_code}\n" -H "Authorization: Bearer dummy-local-token" "http://127.0.0.1:8000/api/$v/orders/99"
done
```

This loop calls both versions without credentials and then with a dummy token against an object identifier. The `-o /dev/null` flag discards the body and `-w` prints a status label. Illustrative outcomes are 401 for the unauthenticated calls and 404 for the enumeration attempt in both versions. These outcomes are not captured evidence. Verify them against the running service.

The final decision is retirement. Publish deprecation and sunset headers through the documented mechanism in RFC 8594. Measure traffic to v1 for a full business cycle. Contact remaining clients. Then remove the routes, update documentation, and confirm with a local probe that the old prefix returns 404. A retirement that stops at the gateway is incomplete. The note [[API1-2023-Broken-Object-Level-Authorization]] gives an example of a fix that must reach every version.

> [!important]+ Migration rule
>
> Security fixes are backported immediately. Contract changes wait for a new version. If a fix changes the contract, treat that as an emergency and migrate all clients rather than leaving a vulnerable version alive.

## 8. Version metadata and tooling

Version information should be explicit in both code and documentation. The `info.version` field in an OpenAPI document describes the API contract, not the library version of the framework. A team that mixes the two confuses clients. Use a simple major number for the contract and keep library versions in the dependency manifest. The note [[OpenAPI-Specifications]] explains the document fields.

Tooling can enforce version discipline. A build step can validate every OpenAPI document, compare declared paths with the route table, and confirm that each version still has a matching document. A test can call a retired prefix and assert a 404. A test can call a deprecated prefix and assert that the deprecation header is present. These checks turn a manual policy into an automated gate.

A final consideration is client communication. A deprecation notice is useful only if clients see it. Response headers reach engineers who inspect traffic, but product owners may not. Publish a migration timeline in the documentation and in the developer portal. Keep the old version alive long enough for a realistic migration, then remove it. The security benefit of deletion is lost if the deletion is postponed indefinitely.

## 9. Final note on scope

Versioning is a compatibility mechanism. It should never be used as a reason to delay a security fix. A broken authorization check is not a contract change. Correct it everywhere at once and document it as a security release rather than a new API version. If a fix genuinely changes behaviour that clients depend on, coordinate the change and keep the vulnerable version offline during migration. The note [[API-Versioning-Risks]] explains what happens when an old version is left running with a known flaw.

## Closing analysis

Versioning is a trade between compatibility and risk. Every additional version is another set of routes to patch, document, test, and monitor. A team that treats versioning as a pure engineering convenience will accumulate weak endpoints. A team that treats it as a security programme will keep the surface small and controlled. The practical measures are simple: share controls in middleware, allowlist version values, backport fixes immediately, keep documentation for every live version, and delete versions after sunset.

A useful final check is to list every version prefix and ask three questions. Does this version have a documented owner? Does it receive the same security fixes as the current version? Is there a measured plan for its removal? A version that fails any question is a liability. Record the answer in the inventory so that the next reviewer sees the same information.

## References

- [Microsoft REST API Guidelines: Versioning](https://github.com/microsoft/api-guidelines/blob/vNext/Guidelines.md#versioning) - Microsoft. Accessed 2026-11-26.
- [RFC 8594: The Sunset HTTP Header Field](https://www.rfc-editor.org/rfc/rfc8594) - Internet Engineering Task Force. 2019. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) - Internet Engineering Task Force. 2022. Accessed 2026-11-26.
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html) - OpenAPI Initiative. Accessed 2026-11-26.
- [FastAPI documentation on API Routers](https://fastapi.tiangolo.com/tutorial/bigger-applications/) - FastAPI project. Accessed 2026-11-26.
- [Express.js routing documentation](https://expressjs.com/en/guide/routing.html) - Express.js project. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023: API9 Improper Inventory Management](https://owasp.org/API-Security/2023/en/9-improper-inventory-management/) - OWASP. 2023. Accessed 2026-11-26.
- [GraphQL schema documentation](https://graphql.org/learn/schema/) - GraphQL Foundation. Accessed 2026-11-26.
