---
title: "API4:2023 Unrestricted Resource Consumption"
aliases:
  - Unrestricted Resource Consumption
  - API Rate Limiting Failures
tags:
  - web-security
  - api-security
  - owasp-api-top-10
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API4:2023 Unrestricted Resource Consumption

> [!info]+ Key idea
>
> Unrestricted Resource Consumption happens when an API does not limit how much work or paid capacity a single request or client can consume. An attacker sends cheap requests that exhaust bandwidth, CPU, memory, storage, or third-party services, causing denial of service or a large bill. OWASP ranks this as API4 in the 2023 API Security Top 10.

## 1. Fundamentals

### What resource consumption means

Every API request costs something. The server parses bytes, runs code, reads memory, queries a database, and writes a response. Some requests also trigger paid external operations: sending an email, an SMS, or a phone call, running a biometric check, generating an image, or calling a third-party service that charges per request. A resource is any finite capacity that a request can consume.

Unrestricted consumption means the API accepts a request without bounding that cost. The bound can be missing entirely, set too high, applied at the wrong layer, or applied only to some clients. The result is that one caller can consume a share of capacity far larger than their fair share.

The official OWASP description lists network bandwidth, CPU, memory, and storage, plus resources such as emails, SMS, phone calls, and biometric validation that are paid for per request. It notes that successful attacks can lead to denial of service or increased operational costs.

### Why APIs are especially exposed

APIs are designed for automation. That is their purpose. A legitimate partner may send thousands of requests per minute. An attacker can do the same with a script. Unlike a browser page, an API endpoint has no natural rate limit from human clicking speed. If the server does not impose a limit, the request rate is bounded only by the network and the attacker's budget.

APIs also accept structured inputs that can expand in cost. A GraphQL query can request hundreds of fields in one HTTP request. A file upload can declare a huge size. A pagination parameter can request one million records. A search string can trigger an expensive regular expression. A nested JSON body can be thousands of levels deep. Each of these turns a small request into large work.

### Simple examples

A local mock API exposes three endpoints:

1. `/api/search?q=...` performs a full table scan for every request. An attacker sends 500 requests per second and exhausts the CPU.
2. `/api/sms` sends a text message. It has no per-account limit. An attacker sends 10,000 messages and creates a large bill.
3. `/api/users?limit=1000000` returns every row. An attacker requests the whole database in one call and exhausts memory.

Each example is a different resource: CPU, a paid external service, and memory. The common failure is the absence of a limit tied to the caller.

> [!warning]+ A gateway limit is not the whole answer
>
> A gateway can cap requests per second, but it cannot see that one permitted request asks for a million rows or triggers ten paid SMS calls inside the application. Limits belong at several layers. See [[Gateway-Rate-Limiting]] and [[API-Request-Limits]].

### Terminology

| Term | Meaning |
|---|---|
| Rate limiting | Restricting the number of requests a client may make in a time window. |
| Quota | A total allowance over a longer period, such as a monthly call budget. |
| Throttling | Delaying or rejecting requests once a limit is reached. |
| Denial of service (DoS) | Making a service unavailable to legitimate users by exhausting capacity. |
| Amplification | A small request causing disproportionately large work or output. |
| Cost attack | An attack whose main impact is financial, often through paid APIs. |
| Token bucket | An algorithm that refills a bucket of tokens at a fixed rate and consumes one per request. |

## 2. Technical Internals

### Where limits belong

A layered design places different limits at different points:

1. Network edge: connection limits, request size limits, timeouts.
2. Gateway: requests per second per API key, burst limits, quotas.
3. Application: pagination maxima, query depth, field count, payload size.
4. Data layer: query timeouts, row limits, connection pool bounds.
5. External services: per-account caps on email, SMS, and paid calls.

A limit at one layer does not replace the others. A gateway that allows 100 requests per second is still vulnerable when each request asks for 100,000 rows.

### The token bucket algorithm

A token bucket holds a number of tokens, up to a capacity. Tokens are added at a fixed refill rate. Each request consumes one token. If the bucket is empty, the request is rejected or delayed. The algorithm allows bursts up to the bucket capacity while enforcing an average rate.

```python
# Local lab illustration of a token bucket - simplified
import time

class TokenBucket:
    def __init__(self, capacity, refill_per_second):
        self.capacity = capacity
        self.refill = refill_per_second
        self.tokens = capacity
        self.updated = time.monotonic()

    def allow(self):
        now = time.monotonic()
        self.tokens = min(self.capacity,
                          self.tokens + (now - self.updated) * self.refill)
        self.updated = now
        if self.tokens < 1:
            return False
        self.tokens -= 1
        return True
```

This class refills tokens based on elapsed time and consumes one per call. `capacity` sets the burst size and `refill_per_second` sets the sustained rate. `time.monotonic()` avoids clock jumps. The expected behaviour is that a burst of `capacity` calls succeeds, then calls fail until tokens refill. This is illustrative lab code, not a production limiter: it is per-process and not safe across multiple workers. A distributed limiter uses a shared store such as Redis (an in-memory data store).

### Request flow with limits

```mermaid
flowchart TD
  C["Client sends request"] --> E["Edge checks size and timeout"]
  E --> G["Gateway checks token bucket"]
  G --> A{"Bucket has token?"}
  A -- "No" --> R1["Return 429 with Retry-After"]
  A -- "Yes" --> B["Application checks pagination and depth"]
  B --> D{"Within application limits?"}
  D -- "No" --> R2["Return 400"]
  D -- "Yes" --> P["Run handler and external calls"]
  P --> O["Return response"]
```

The diagram shows two rejection points. `429 Too Many Requests` belongs to rate limiting; `400 Bad Request` belongs to application level bounds. A `Retry-After` header tells a well-behaved client when to try again.

### Bounded pagination

A secure list endpoint clamps the requested page size:

```python
# Corrected local mock pagination
from fastapi import HTTPException

MAX_PAGE_SIZE = 100

@app.get("/api/users")
def list_users(limit: int = 20, offset: int = 0):
    if limit < 1 or limit > MAX_PAGE_SIZE:
        raise HTTPException(status_code=400, detail="Invalid limit")
    if offset < 0:
        raise HTTPException(status_code=400, detail="Invalid offset")
    return database.list_users(limit=limit, offset=offset)
```

The check rejects a `limit` above 100 and a negative `offset`. A vulnerable version passes the raw `limit` to the database. The corrected version depends only on a lab `database` object. Expected output is at most 100 records.

### Cost accounting for paid operations

Paid operations need a separate budget from HTTP requests. A client may be allowed 100 requests per minute but only three SMS messages per hour. The application must decrement an account-level counter inside the same transaction that triggers the send, so a concurrent burst cannot spend the budget twice.

## 3. Security Analysis

### Root cause

The root cause is a missing or misapplied bound on work or cost. The bound may be absent, too high, keyed to the wrong identity, applied after the expensive work instead of before, or applied only at a layer the attacker can bypass. Bypass happens when an attacker can reach the application directly through another hostname, an internal address, or a different route that skips the gateway.

### Prerequisites

For a volumetric attack, the attacker needs request-sending capacity, which botnets and cloud instances make cheap. For a cost attack, the attacker needs access to an endpoint that triggers a paid action. For an amplification attack, the attacker needs one request that expands into many operations, such as a deeply nested GraphQL query or a large page size.

### Exploitation mechanism

The attacker first measures normal limits by increasing request rate or size until a rejection appears. Then the attacker stays just below the detection threshold if one exists, or distributes traffic across many source addresses and accounts to stay under per-client limits. A GraphQL batched query can place many operations in one HTTP request, bypassing a naive request counter. Aliases can repeat the same expensive field many times. See [[GraphQL-Batching-and-Aliasing]] and [[GraphQL-Query-Depth-and-Complexity]].

### Impact

Impact splits into availability and cost. Availability impact includes slow responses, timeouts, exhausted connection pools, and a service that appears down to legitimate users. Cost impact includes bills from email, SMS, compute, and third-party API providers. OWASP explicitly names both. A less obvious impact is data corruption when a rate limited write is retried repeatedly, which links this category to business logic flaws.

### Detection

Useful signals include a sharp rise in request rate, response time, error rate, and payload size. Gateway logs should record the client identity and the limit decision. Application logs should record page sizes, query depths, and paid operation counts. Billing dashboards are a detection source for cost attacks: an unexpected spike in SMS or email spend is often the first sign.

A subtle signal is a high ratio of rejected to accepted requests. Probing usually produces many rejections before an attack. Alert on that ratio per client.

### Prevention and mitigation

1. Apply rate limits at the edge and at the application, keyed to a stable identity such as an API key or authenticated subject.
2. Return `429` with `Retry-After` and a consistent response body.
3. Bound every input that controls work: page size, depth, field count, file size, and batch size.
4. Set timeouts on database queries and outbound calls.
5. Cap paid operations per account, separate from HTTP limits, with transactional counters.
6. Use a shared distributed limiter so multiple application instances enforce one budget.
7. Monitor spend and set provider-side hard limits as a final guard.
8. Test limits in continuous integration. See [[API-Rate-Limit-Testing]].

> [!important]+ Deny before doing the work
>
> A limit checked after the database query or the SMS call is not a limit. Check before the expensive operation and fail closed.

### Common mistakes

- Limiting by source address only, which penalises shared networks and fails against distributed sources.
- Using a per-process counter in a multi-instance deployment.
- Applying a single limit to all endpoints, so a cheap endpoint and a paid endpoint share a budget.
- Forgetting that a single request can contain multiple operations.
- Returning different status codes on different layers, which makes client retries unpredictable.
- Trusting a client-supplied cost hint.

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This creates a loopback mock API. The lab includes a list endpoint with the bounded pagination code above and a limiter with a capacity of five and a refill of one per second. Expected output is a local Uvicorn startup line, which is illustrative.

### Testing the limit with curl

```bash
for i in 1 2 3 4 5 6 7; do
  curl -s -o /dev/null -w "%{http_code}\n" \
    "http://127.0.0.1:8000/api/ping" \
    -H "X-API-Key: $LAB_KEY"
done
```

The loop sends seven rapid requests. `-o /dev/null` discards the body and `-w "%{http_code}\n"` prints only the status. With a bucket capacity of five, the expected pattern is five `200` lines followed by `429` lines, subject to timing. This is an illustrative expectation for the local mock, not captured output. Run it in your own lab to record real values.

### Verifying pagination bounds

```bash
curl -s -i "http://127.0.0.1:8000/api/users?limit=1000000"
```

A vulnerable endpoint attempts a huge read. The corrected endpoint returns `400` before touching the database. Do not run the vulnerable variant against a shared database.

### A Python load probe

```python
import requests

url = "http://127.0.0.1:8000/api/ping"
for i in range(10):
    r = requests.get(url, timeout=5)
    print(i, r.status_code, r.headers.get("Retry-After"))
```

This script sends ten requests to the loopback mock and prints the status and any `Retry-After` value. Install `requests` first. A working limiter produces `429` responses with a numeric `Retry-After`. The printed lines are expected classes, not captured output. Keep the target local.

### Framework support

Express applications often use middleware such as `express-rate-limit`. Django applications use a rate limiting package or a gateway policy. FastAPI has no built-in limiter; a dependency can call a shared store. In all cases, the limiter must identify the caller from an authenticated value, not from a header the client can forge.

Related notes include [[API-Request-Limits]], [[Gateway-Rate-Limiting]], and [[API-Rate-Limit-Testing]] in this domain.

## 5. Advanced Topics

### Distributed limiting

A multi-instance API needs one shared counter. A Redis sorted set or a Lua script can implement an atomic token bucket across workers. Local counters cause the effective limit to multiply by the number of instances, which an attacker can exploit by spreading requests through a load balancer. Consistency is more important than perfect precision: a slight overcount is acceptable, a multiplied limit is not.

### GraphQL cost analysis

GraphQL requires static analysis of the query before execution. The server computes a complexity score by walking the query tree and multiplying field costs by expected list sizes. Queries above a threshold are rejected. Depth limits stop deep nesting; complexity limits stop wide nesting with aliases. See [[GraphQL-Query-Depth-and-Complexity]] and [[GraphQL-Security-Testing]].

### Cost attacks and business flows

A paid endpoint such as SMS verification is a business flow as well as a resource. [[API6-2023-Unrestricted-Access-to-Sensitive-Business-Flows]] covers excessive automated use of a flow. The two categories overlap: a hard cap on SMS is both a resource limit and a business-flow control. Teams often implement both a technical quota and a behavioural check such as a device signal.

### Cloud quotas and provider guards

Cloud providers let customers set budgets and hard quotas on services. These are a final guard, not a primary control: hitting a quota may still mean a large bill before the month ends. Combine provider limits with application-level caps and alerting.

### Trade-offs

Aggressive limits frustrate legitimate clients behind a shared address. A tiered model gives authenticated clients their own buckets and keeps a small shared bucket for anonymous traffic. Burst capacity improves user experience but enlarges the window an attacker can exploit. A documented, measured burst allowance is safer than an accidental one.

> [!note]+ Unverified items
>
> The token bucket and curl loop are lab illustrations written for this note. They were not executed against a live system. Status code patterns depend on timing and on the mock implementation.

### Four resources, four different limits

It is useful to see why one limiter cannot cover every case. The table below maps a resource to the layer that can measure it.

| Resource | Where it is visible | Typical bound |
|---|---|---|
| Network bandwidth | Edge proxy or gateway | Maximum request body size, connection timeout |
| CPU and memory | Application runtime | Query depth, field count, execution timeout |
| Database capacity | Data layer | Row limit, query timeout, connection pool cap |
| Paid third-party calls | Application business logic | Account counter per hour and per day |

A gateway can see bytes and request counts. It cannot see that a GraphQL query asks for the same field five hundred times through aliases, because that structure lives inside the request body and requires schema awareness. The application can see the query tree and the list sizes, but it may not know that a database query is about to scan a million rows unless it measures the query. The business logic is the only layer that knows an SMS costs money. Each layer enforces what it can see, and each layer reports rejections to a common log.

### Timeouts as a resource control

A timeout is a limit on time rather than count. Set a connect timeout and a read timeout on every outbound HTTP call, and a statement timeout on every database query. Without them, one slow dependency holds a worker thread indefinitely. Under an attack, all workers become occupied waiting, and the service stops responding even though request counts look normal. Timeouts turn a hang into a fast failure that the retry logic and the circuit breaker can handle. Choose values from measured normal latency plus a margin, and verify that the timeout fires before the client gives up.

### Measuring cost before calculating it

A mature system gives each operation a cost estimate and rejects requests whose estimated cost exceeds a budget. A search with a wildcard prefix costs more than an exact lookup. A report over a year costs more than one over a day. The estimator runs before the work, using only input parameters. It is approximate by nature, which is why it is paired with hard timeouts. The estimate also feeds monitoring: a client whose average estimated cost rises over time is probing expensive inputs even if its request rate is normal.

### Why limits must fail closed

A limiter that fails open when its backing store is unavailable gives an attacker a simple bypass. If the shared counter cannot be reached, the natural instinct is to allow the request so legitimate traffic is not interrupted. Under an attack, that choice turns a protected endpoint into an unprotected one at exactly the wrong moment. The safer design fails closed for authenticated clients with a known quota, and uses a conservative local fallback for anonymous traffic. The fallback should be stricter than the normal limit, not looser. Document the behaviour and test it by stopping the limiter's data store in a lab.

Every limit also needs an owner and a review date. A value chosen during design becomes wrong as traffic grows. A limit that is too low causes customer complaints; one that is too high stops protecting. Record the measurement that justified the number and revisit it when traffic patterns change.

## References

- [OWASP API Security Top 10 2023 — API4:2023 Unrestricted Resource Consumption](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/) — OWASP API Security Project. 2023. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP API Security Project. 2023. Accessed 2026-11-26.
- [RFC 6585 — Additional HTTP Status Codes, section 4: 429 Too Many Requests](https://www.rfc-editor.org/rfc/rfc6585) — IETF. 2012. Accessed 2026-11-26.
- [OWASP Rate Limiting Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Rate_Limiting_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [GraphQL Security — Depth and Complexity](https://www.graphql-java.com/documentation/advanced/security/) — GraphQL Java documentation. Accessed 2026-11-26.
- [CWE-770: Allocation of Resources Without Limits or Throttling](https://cwe.mitre.org/data/definitions/770.html) — MITRE. Accessed 2026-11-26.
- [Nginx rate limiting documentation](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html) — Nginx. Accessed 2026-11-26.
- [express-rate-limit documentation](https://github.com/express-rate-limit/express-rate-limit) — express-rate-limit maintainers. Accessed 2026-11-26.
