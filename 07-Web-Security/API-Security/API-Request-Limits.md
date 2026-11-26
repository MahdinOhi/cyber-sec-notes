---
title: API Request Limits
aliases:
  - API Size Limits
  - Resource Consumption Limits
tags:
  - web-security
  - api
  - availability
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Request Limits

> [!info]+ Key idea
>
> API request limits cap the size and cost of individual requests. They bound body size, nesting depth, array length, field lengths, and the number of related operations. Without them, one request can exhaust memory, processing time, or database capacity. Request limits complement rate limits, which cap the number of requests over time.

## 1. Fundamentals: bounding a single request

Rate limiting, covered in [[Rate-Limiting-APIs]], controls how many requests a client may send. Request limits control how large or expensive one request may be. Both are needed. A client can stay under a rate limit and still send one enormous request that exhausts the server.

Common dimensions to limit include:

- Request body size in bytes.
- JSON or XML nesting depth.
- Array and collection length.
- String field length.
- Number magnitude and precision.
- Number of items in a batch operation.
- Timeout for external calls.
- Size of a generated response.

The OWASP API Security Top 10 2023 places these issues under API4 Unrestricted Resource Consumption. The note [[API4-2023-Unrestricted-Resource-Consumption]] explains the category.

> [!note]+ Terminology
>
> A request limit is a cap on one aspect of a single request. A rate limit caps requests over time. A payload is the body of a request. Nesting depth is how many levels of objects or arrays appear. A batch operation processes many items in one call. A timeout stops a call that takes too long. A quota is a longer-term total allowance.

### 1.1 Why per-request limits matter

A server has finite memory, processing power, and database connections. A request that asks for a million rows or a ten-megabyte nested document consumes a share of those resources. An attacker can repeat such requests to deny service to others. Even a buggy client can cause the same effect by accident.

Limits also control cost. An API that calls a paid external service on each field can be exploited to create charges. A query depth limit in GraphQL, covered in [[GraphQL-Query-Depth-and-Complexity]], is a form of request limit.

## 2. Architecture and technical internals

### 2.1 Where limits apply

```mermaid
flowchart TD
  A["Request arrives"] --> B["Gateway body size limit"]
  B --> C["Framework parser depth and size limits"]
  C --> D["Schema field length and range limits"]
  D --> E["Business batch and pageSize limits"]
  E --> F["Database query and timeout limits"]
  F --> G["Handler runs"]
```

The figure shows limits at several layers. The gateway stops huge bodies early. The parser stops deeply nested documents. The schema stops oversized fields. Business logic limits batch sizes. The database limits query time. Each layer protects the next.

### 2.2 Body size

A gateway or web server can reject a request whose `Content-Length` exceeds a threshold. This is cheap because it happens before parsing. A framework-level limit provides a second check. Express.js uses `express.json({ limit: '16kb' })`. FastAPI and Uvicorn can be configured with request size limits through middleware. Django settings include `DATA_UPLOAD_MAX_MEMORY_SIZE`.

The limit should match the endpoint. A login endpoint needs only a few hundred bytes. An upload endpoint needs more and should have a separate, carefully chosen limit. A common error is to set one large global limit for convenience.

### 2.3 Depth and collection limits

A JSON document with thousands of nested objects can exhaust the parser stack. A parser with a depth limit rejects it. An array with a million elements can exhaust memory. A schema with a `maxItems` constraint rejects it. The note [[JSON-and-XML]] explains parser risks.

Batch endpoints deserve special attention. A request with an array of ten thousand identifiers may trigger ten thousand database lookups. Limit the array length and process items with bounded concurrency.

### 2.4 Timeouts and external calls

An API that fetches a remote resource must set a connection and read timeout. Without a timeout, a slow external service holds server resources indefinitely. An attacker can trigger many such calls. The note [[API7-2023-Server-Side-Request-Forgery]] explains how URLs in requests can drive server-side calls.

## 3. Security analysis

### 3.1 Attack surface

The request-limit surface includes:

- Endpoints with no body size cap.
- Parsers with no depth limit.
- Arrays with no length limit.
- Fields with no length or range limit.
- Batch endpoints that accept large arrays.
- External calls with no timeout.
- Response generation with no size cap.

An attacker tests each dimension with an oversized value. The note [[API-Rate-Limit-Testing]] and [[API-Fuzzing]] describe lab techniques.

### 3.2 Root causes

Request-limit failures come from four causes.

1. Framework defaults are permissive.
2. A limit is applied only at the gateway, so an internal client can bypass it.
3. A new field or endpoint is added without a matching limit.
4. Batch operations are treated like single operations.

The fixes are explicit limits in code, consistent limits at gateway and application, schema-driven limits, and special rules for batches.

> [!warning]+ Common mistake
>
> A frequent mistake is to set a body size limit but forget array length and nesting depth. A small document can still be expensive if it contains a deeply nested structure or a long array. Limit every dimension that affects work.

### 3.3 Impact

Unbounded requests cause denial of service, memory exhaustion, long database queries, and unexpected cost. In a shared environment, one client can degrade service for everyone. The note [[API4-2023-Unrestricted-Resource-Consumption]] explains the impact in the Top 10 context.

### 3.4 Detection and prevention

Detection includes monitoring response times, memory use, and rejected requests. Alerts on unusually large bodies or long arrays help. Prevention follows these steps.

1. Cap body size at the gateway and in the framework.
2. Limit parser depth and array length.
3. Constrain field lengths and numeric ranges in schemas.
4. Limit batch size and response size.
5. Set timeouts on all external calls.
6. Limit database query time and result size.
7. Test limits with boundary values in the pipeline.

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 Insecure body handling in Express.js and the secure version

```javascript
// INSECURE: large body and no depth control
app.use(express.json({ limit: '50mb' }));

app.post('/analyze', (req, res) => {
  res.json(analyze(req.body));
});
```

This code accepts a 50 megabyte body and processes it without limits. The secure version reduces the limit and validates depth and array length.

```javascript
// SECURE: bounded body and explicit checks
const { z } = require('zod');

const AnalyzeSchema = z.object({
  items: z.array(z.string().max(200)).max(100)
}).strict();

app.use(express.json({ limit: '16kb' }));

app.post('/analyze', (req, res) => {
  const parsed = AnalyzeSchema.safeParse(req.body);
  if (!parsed.success) return res.status(400).json({ error: 'invalid input' });
  res.json(analyze(parsed.data.items));
});
```

The body limit is 16 kilobytes. The schema caps the array at 100 items and each string at 200 characters. Install with `npm install express zod`. A common error is to rely only on the body limit, which does not cap the number of items within a small document.

### 4.2 FastAPI middleware for body size

```python
from fastapi import FastAPI, Request, HTTPException

app = FastAPI()
MAX_BYTES = 16384

@app.middleware('http')
async def limit_body(request: Request, call_next):
    length = request.headers.get('content-length')
    if length and int(length) > MAX_BYTES:
        raise HTTPException(status_code=413, detail='payload too large')
    return await call_next(request)
```

This middleware rejects requests whose declared length exceeds 16 kilobytes. A missing `Content-Length` header needs a separate stream-based check in production. Install FastAPI and Uvicorn locally and bind to `127.0.0.1`. Illustrative response for a large body is status 413. This output is not captured evidence.

### 4.3 Django settings and serializer limits

```python
# settings.py
DATA_UPLOAD_MAX_MEMORY_SIZE = 16384
FILE_UPLOAD_MAX_MEMORY_SIZE = 16384

# serializer
class BatchSerializer(serializers.Serializer):
    ids = serializers.ListField(
        child=serializers.IntegerField(min_value=1),
        max_length=100
    )
```

Django limits upload memory globally. The serializer caps the list of identifiers at 100. An insecure alternative accepts an unbounded list. A common error is to set the global limit high to accommodate one upload endpoint, which weakens every other endpoint. Use a separate route with its own limit for uploads.

## 5. Advanced topics

### 5.1 Cost-based limits

Request count and body size do not capture all cost. A GraphQL query can be small but expensive. A complexity score assigns a weight to fields and rejects queries above a threshold. The note [[GraphQL-Query-Depth-and-Complexity]] explains the approach. A similar score can be applied to search endpoints where some filters are more expensive than others.

### 5.2 Limits in gateways

A gateway can enforce body size and rate limits before traffic reaches services. The note [[Gateway-Rate-Limiting]] explains the role. Application-level limits remain necessary because internal clients may bypass the gateway. Consistent limits at both layers avoid gaps.

### 5.3 Resource isolation

Stronger protection comes from isolating workloads so that one expensive request cannot consume all capacity. Separate connection pools, queues, and worker processes limit the blast radius. The note [[Service-Meshes]] explains how meshes can enforce policy between services.

### 5.4 Research and current practice

Research on resource exhaustion highlights that small requests can be expensive when they trigger large computations. Deep nesting, alias amplification, and expensive filters are examples. OWASP API4 recommends limits on request rate, payload size, and external service calls. Automated fuzzing sends boundary values and measures response time. The note [[API-Fuzzing]] explains the technique.

> [!important]+ Key takeaway
>
> Limit every dimension that affects request cost: body size, nesting depth, array length, field length, batch size, response size, and external call timeouts. Apply limits at the gateway and in the application. Use schemas to express field and collection limits. Test boundary values so that a new field cannot silently remove a limit.

## 6. Summary

API request limits bound the size and cost of a single request. They complement rate limits, which bound request count. Key dimensions are body size, nesting depth, array length, field length, batch size, response size, and timeouts. The OWASP API Security Top 10 2023 covers failures under API4. Express.js, FastAPI, and Django REST Framework examples show bounded bodies and validated collection sizes.

## 7. Building a limit test

For each endpoint, list the dimensions that affect work and choose a safe boundary. Send a request just below the boundary and confirm it succeeds. Send a request just above and confirm a generic error. Repeat for body size, array length, string length, and batch count.

Pay attention to the status code. A body size rejection is usually 413 Payload Too Large. A schema rejection is usually 400 or 422. A timeout should produce a controlled error rather than a hung connection. Record each result and add the test to the pipeline so future changes cannot remove a limit unnoticed.

## 7. Extended analysis: a resource budget for every endpoint

A resource budget is a explicit statement of how much work one request may perform. A team that defines budgets can reason about capacity and detect abuse. A budget is more useful than a single global limit because endpoints differ. A health check costs almost nothing. A search that scans a table costs much more. A payment that calls an external service costs money. Each deserves its own ceiling.

A budget has several dimensions. The first is input size in bytes. The second is structural complexity, such as nesting depth and array length. The third is the number of database operations. The fourth is the number of external calls. The fifth is wall-clock time. A request should be rejected when any dimension exceeds its ceiling. The note [[Rate-Limiting-APIs]] explains how a separate rate limit caps the number of requests over time.

The following table shows a sample budget for three endpoints in a local service.

| Endpoint | Body limit | Max items | External calls | Time limit |
|---|---|---|---|---|
| POST /login | 1 kb | 1 | 0 | 1 s |
| POST /orders/search | 16 kb | 100 filters | 0 | 3 s |
| POST /orders/batch | 64 kb | 100 items | 0 | 10 s |
| POST /payments | 8 kb | 1 | 2 | 5 s |

These values are illustrative and must be chosen from real traffic. A budget that is too small breaks clients. A budget that is too large leaves room for abuse. Measure normal requests first, then set ceilings with a safety margin.

```mermaid
flowchart TD
  A["Request arrives"] --> B{"Body within limit?"}
  B -- "No" --> C["Return 413"]
  B -- "Yes" --> D{"Structure within limits?"}
  D -- "No" --> E["Return 400"]
  D -- "Yes" --> F{"Database and calls within budget?"}
  F -- "No" --> G["Cancel and return controlled error"]
  F -- "Yes" --> H["Complete request"]
```

The figure shows that a budget can be enforced at several points. Body and structure checks happen before parsing completes. Database and external call budgets require instrumentation in the handler. A timeout is the last backstop: it cancels a request that has exceeded its wall-clock allowance. A common error is relying only on a timeout, because a request can consume memory before the timeout fires.

External calls deserve special care. An API that fetches a URL from a request parameter can be driven toward internal services, which is server-side request forgery, covered in [[API7-2023-Server-Side-Request-Forgery]]. A budget that limits the number of calls reduces the damage but does not fix the underlying flaw. Combine an allowlist of destinations with a call limit and a short timeout.

Response size is part of the budget. A request that returns a million rows may be small but expensive. Pagination, covered in [[Pagination-Filtering-Sorting]], bounds the result. A serializer that streams results can further reduce memory. A test should verify that a maximal request produces a response below the expected size.

> [!warning]+ Global limit pitfall
>
> Setting one large body limit globally to accommodate a single upload endpoint weakens every other endpoint. Give the upload route its own limit and keep the global limit small. A common error is raising the global setting during debugging and leaving it raised.

Testing a budget is straightforward. Send a request just below each ceiling and confirm success. Send a request just above and confirm a controlled rejection. Then send a valid-looking request that triggers many database calls and confirm that the operation budget stops it. Record the response time in each case. A request that hangs instead of returning an error indicates a missing timeout.

Detection uses the same measurements. Log the body size, item count, and duration for each request. Alert on values near the ceiling and on requests that are cancelled. A client that repeatedly approaches the ceiling is either misconfigured or probing. The note [[API-Logging]] explains the log fields.

The OWASP API Security Top 10 2023 places these failures under API4 Unrestricted Resource Consumption. The category also covers rate limits and expensive operations. A complete defence uses rate limits, request budgets, and capacity planning together. The note [[API4-2023-Unrestricted-Resource-Consumption]] explains the category in detail.

## Final deep dive: measuring cost before setting limits

A limit that is chosen without measurement is a guess. Too small and it breaks real clients. Too large and it fails to stop abuse. The right way to set a budget is to measure the distribution of real requests, then place the ceiling above normal behaviour with a margin. This requires instrumentation that records body size, item count, database operations, external calls, and duration.

The measurement plan starts in a local environment that mirrors production shape. Generate realistic traffic from recorded examples that contain only dummy data. Record the distribution of each dimension. A percentile based approach works well. A ceiling set at a high percentile allows normal bursts while bounding outliers. A common error is using the average, which hides the tail where abuse lives.

The second step is to decide which dimensions to enforce. A body size limit is cheap and should always be present. A depth limit prevents parser exhaustion. An array length limit prevents large fan-out. A database operation limit requires application instrumentation. A wall-clock timeout is the final backstop. The note [[Pagination-Filtering-Sorting]] explains why result size also belongs in the budget.

A third step is to define the rejection behaviour. A request above the body limit should return 413. A request with too many items should return 400 with a short code. A request cancelled by a timeout should return a controlled error rather than a gateway timeout page with internal detail. The note [[API-Error-Handling]] explains the response format. A consistent error shape lets clients handle limits gracefully.

| Dimension | Where measured | Typical enforcement point |
|---|---|---|
| Body bytes | Proxy or framework | Before parsing |
| Nesting depth | Parser | During parsing |
| Array length | Schema validation | Before handler |
| Database operations | Application instrumentation | Inside handler |
| External calls | Application instrumentation | Inside handler |
| Duration | Middleware timer | Cancellation path |
| Response size | Serializer or gateway | Before sending |

The table shows that enforcement is distributed. No single component sees every dimension. A gateway can handle the first two. A schema library handles the third. Application code must instrument the rest. A team that assumes the gateway covers all limits will leave expensive operations unbounded.

Detection uses the same measurements. Log each dimension for every request and alert on values near the ceiling. A client that repeatedly approaches a limit is either misconfigured or probing. A request cancelled by a timeout is a strong signal. The note [[API-Logging]] explains the fields. The note [[API4-2023-Unrestricted-Resource-Consumption]] explains why the OWASP API Security Top 10 2023 treats resource consumption as a top risk.

A final operational point is that budgets need review. A feature that adds an external call changes the cost model. A traffic pattern that shifts toward larger requests changes the distribution. Revisit the measurements on a schedule and adjust the ceilings. A budget that is never reviewed will eventually be wrong in one direction or the other.

## References

- [OWASP API Security Top 10 2023: API4 Unrestricted Resource Consumption](https://owasp.org/API-Security/2023/en/4-unrestricted-resource-consumption/) - OWASP. 2023. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) - Internet Engineering Task Force. 2022. Accessed 2026-11-26.
- [Express.js body parser documentation](https://expressjs.com/en/api.html#express.json) - Express.js project. Accessed 2026-11-26.
- [Django settings: DATA_UPLOAD_MAX_MEMORY_SIZE](https://docs.djangoproject.com/en/5.2/ref/settings/) - Django Software Foundation. Accessed 2026-11-26.
- [FastAPI middleware documentation](https://fastapi.tiangolo.com/advanced/middleware/) - FastAPI project. Accessed 2026-11-26.
- [Zod documentation](https://zod.dev/) - Zod project. Accessed 2026-11-26.
- [GraphQL security guidance](https://graphql.org/learn/security/) - GraphQL Foundation. Accessed 2026-11-26.
- [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
