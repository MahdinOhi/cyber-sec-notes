---
title: Rate Limiting APIs
aliases:
  - API Rate Limiting
  - Throttling APIs
tags:
  - web-security
  - api
  - availability
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Rate Limiting APIs

> [!info]+ Key idea
>
> Rate limiting caps how many requests a client may make in a period. It protects availability, reduces credential attacks, and controls cost. A limit is only useful if the server identifies clients correctly and applies it before expensive work. Weak client identity and limits applied too late are the two most common failures.

## 1. Fundamentals: why limits matter

An API is a shared resource. Without limits, one client can consume all capacity. This may be accidental, such as a buggy client in a retry loop, or deliberate, such as an attacker sending thousands of requests per second. Rate limiting caps the rate so that service remains available.

Rate limiting also supports security goals beyond availability.

- It slows brute force and credential stuffing at login.
- It limits enumeration of object identifiers.
- It reduces the speed of data scraping.
- It controls cost when an API calls paid external services.

A rate limit is usually expressed as a number of requests per time window, such as 100 requests per minute. When the client exceeds the limit, the server returns status 429 Too Many Requests and may include a `Retry-After` header.

> [!note]+ Terminology
>
> A rate limit is a cap on requests per time window. A quota is a longer-term cap, such as a monthly total. A throttle is the act of slowing or rejecting requests. A burst is a short spike above the average rate. A token bucket is an algorithm that allows bursts up to a stored capacity. A sliding window counts requests in a moving time interval.

### 1.1 What to count

The server must decide what a client is. Common identifiers include:

- An authenticated user identifier, which is precise but requires authentication first.
- An Internet Protocol (IP) address, which is easy but shared by many users behind network address translation.
- An API key, which identifies an application rather than a person.
- A combination of user and IP for sensitive endpoints.

The choice matters. An attacker can rotate IP addresses, so an IP-only limit is weak. An attacker with a stolen account can still hit the user limit. Layered limits work best. The note [[API-Keys]] explains application identity.

## 2. Architecture and technical internals

### 2.1 Where to apply the limit

```mermaid
flowchart TD
  A["Request arrives"] --> B["Gateway IP rate limit"]
  B --> C["TLS termination"]
  C --> D["Authentication"]
  D --> E["User or API key rate limit"]
  E --> F["Authorization"]
  F --> G["Expensive business logic"]
  G --> H["Response"]
  E -- "Limit exceeded" --> I["Return 429"]
  B -- "Limit exceeded" --> I
```

The figure shows two limits. The gateway applies a broad IP limit before authentication, which protects the server from floods. The application applies a precise identity limit after authentication, which stops an authenticated attacker. The limit must appear before expensive work. A limit applied after a database query does not protect the database.

### 2.2 Algorithms

| Algorithm | How it works | Strength | Weakness |
|---|---|---|---|
| Fixed window | Count requests in a calendar window | Simple, low memory | Boundary spike can double the rate |
| Sliding window log | Store timestamps of recent requests | Accurate | Memory grows with requests |
| Sliding window counter | Weighted average of two windows | Balanced | Approximate |
| Token bucket | Refill tokens at a steady rate | Allows controlled bursts | Needs state per client |
| Leaky bucket | Process requests at a fixed rate | Smooth output | Adds queueing delay |

Token bucket is widely used. Each client has a bucket with a maximum token count. Tokens refill over time. Each request consumes a token. When the bucket is empty, the request is rejected. This allows a short burst up to the bucket capacity while enforcing an average rate.

### 2.3 Shared state

A limit that applies across several servers needs shared storage. Redis is a common choice because it supports atomic increment and expiry operations. A local in-memory counter works only for one server instance. In a load-balanced deployment, local counters multiply the effective limit by the number of instances.

An atomic operation is important. A read followed by a separate write creates a race condition that lets a client exceed the limit under concurrency. The storage layer must increment and check in one step.

### 2.4 Response headers

A helpful implementation returns limit information to clients. Common headers include `RateLimit-Limit`, `RateLimit-Remaining`, and `RateLimit-Reset`. On rejection, `Retry-After` tells the client when to try again. These headers are informational. The server must still enforce the limit.

## 3. Security analysis

### 3.1 Attack surface

The rate limit mechanism itself has an attack surface.

- Client identity can be spoofed if derived from a trusted-looking header such as `X-Forwarded-For`.
- Limits can be applied after expensive work, so the attack still succeeds.
- Distributed attacks can stay under a per-client limit while overwhelming the service.
- A limit based on account may be bypassed by creating many accounts.
- A rejected request that still performs a database lookup wastes resources.

Header spoofing deserves attention. A framework that trusts `X-Forwarded-For` from any client lets an attacker choose a new identity for each request. Only a trusted reverse proxy should set that header, and the application should read it only from a known proxy address.

> [!warning]+ Common mistake
>
> A frequent mistake is to trust client-supplied identity headers for rate limiting. An attacker sends a different `X-Forwarded-For` value on every request and never hits the limit. Derive identity from the authenticated token or from the network address observed by the server, and strip untrusted forwarding headers at the edge.

### 3.2 Root causes

Failures come from four causes.

1. No limit on sensitive endpoints such as login and password reset.
2. Limit applied too late in the request chain.
3. Client identity that the attacker can change at will.
4. No shared state across server instances.

The fixes are to cover sensitive endpoints, move the check early, bind identity to verified data, and use shared atomic counters.

### 3.3 Impact

Without limits, an attacker can exhaust central processing unit (CPU), memory, database connections, or external service budgets. Credential attacks become fast and cheap. Data scraping can copy a whole dataset. The note [[API4-2023-Unrestricted-Resource-Consumption]] covers resource exhaustion as an API Security Top 10 category.

### 3.4 Detection and prevention

Detection includes alerting on 429 spikes, unusual request patterns, and high traffic from a single identity. Prevention follows these steps.

1. Apply a broad IP limit at the gateway.
2. Apply a stricter identity limit after authentication.
3. Use atomic shared counters for distributed deployments.
4. Set tighter limits on login, reset, search, and export endpoints.
5. Return 429 with `Retry-After` and useful limit headers.
6. Reject before expensive work.
7. Monitor and adjust limits from real traffic data.

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 Insecure per-request check in Express.js and the secure middleware

```javascript
// INSECURE: identity from a client-controlled header, check after work
const express = require('express');
const app = express();

app.get('/search', (req, res) => {
  const key = req.headers['x-forwarded-for']; // attacker can change this
  const result = expensiveSearch(req.query.q); // work happens first
  res.json(result);
});
```

This code trusts a header and performs the expensive work before any limit. The secure version uses a fixed-window counter keyed by authenticated identity and applied before the handler.

```javascript
// SECURE: atomic counter, verified identity, check before work
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 60 * 1000,
  limit: 100,
  standardHeaders: 'draft-7',
  legacyHeaders: false,
  keyGenerator: (req) => req.user ? `u:${req.user.id}` : `ip:${req.ip}`,
  handler: (req, res) => {
    res.set('Retry-After', '60');
    res.status(429).json({ error: 'too many requests' });
  }
});

app.get('/search', requireUser, limiter, (req, res) => {
  res.json(expensiveSearch(req.query.q));
});
```

The limiter uses a 60-second window and a limit of 100 requests. The key comes from the authenticated user when available, otherwise from the observed address. The check runs before the handler. Install with `npm install express express-rate-limit`. For multiple servers, configure a Redis store so counters are shared. Illustrative response after exceeding the limit is status 429 with `{"error":"too many requests"}`. This output is not captured evidence.

### 4.2 FastAPI rate limiting with SlowAPI

```python
from fastapi import FastAPI, Request
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

app = FastAPI()
limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

@app.get('/login')
@limiter.limit('10/minute')
def login(request: Request):
    return {'status': 'ok'}
```

This code limits the login endpoint to ten requests per minute per observed address. The `request: Request` argument is required by SlowAPI. Install with `pip install slowapi`. A stricter design keys on a value derived from the submitted username only after a generic response policy, to avoid account enumeration. Bind the server to `127.0.0.1`.

### 4.3 Django REST Framework throttle classes

```python
from rest_framework.throttling import UserRateThrottle, AnonRateThrottle
from rest_framework.settings import api_settings

api_settings.DEFAULT_THROTTLE_CLASSES = [UserRateThrottle, AnonRateThrottle]

# in settings.py
REST_FRAMEWORK = {
    'DEFAULT_THROTTLE_RATES': {
        'anon': '20/min',
        'user': '100/min'
    }
}
```

Django REST Framework separates anonymous and authenticated throttle rates. Anonymous callers get 20 per minute and authenticated users get 100. The throttle runs before the view. For distributed deployments, configure a cache backend such as Redis so that counts are shared. A common error is to rely on the default local memory cache in a multi-process deployment.

## 5. Advanced topics

### 5.1 Rate limiting in gateways and meshes

A gateway can apply limits for all services in one place, which is easier to operate. The note [[Gateway-Rate-Limiting]] explains the model. A gateway limit is usually broad, because the gateway may not know the user identity. Application limits remain necessary for precise control.

### 5.2 Cost-based limiting

Request count is a rough measure of cost. A search that scans a large table costs more than a health check. Advanced systems assign a weight to each operation and deduct tokens accordingly. GraphQL needs this approach because a single document can do the work of many REST calls. The note [[GraphQL-Query-Depth-and-Complexity]] explains complexity scoring.

### 5.3 Distributed denial of service

Rate limiting helps against application-layer floods but cannot stop volumetric network attacks. A content delivery network (CDN) and upstream provider absorb large traffic volumes. The note [[Content-Delivery-Networks]] explains the role. Rate limiting is one layer in a stack that includes filtering, caching, and capacity planning.

### 5.4 Research and current practice

Research on rate limiting studies fairness, bypass through identity rotation, and accuracy under distributed load. A known issue is that IP-based limits punish users behind shared network address translation while missing attackers with many addresses. Combining signals reduces both errors. The OWASP API Security Top 10 2023 places resource consumption at API4 and recommends limits on request rate, payload size, and external calls.

> [!important]+ Key takeaway
>
> Rate limiting protects availability and slows attacks. Identify clients from verified data, never from a header they control. Apply a broad limit at the gateway and a precise limit after authentication. Use shared atomic counters, check before expensive work, and return 429 with `Retry-After`. Tighten limits on login, search, and export endpoints.

## 6. Summary

Rate limiting caps requests per time window to protect availability, slow credential attacks, and control cost. Common algorithms include fixed window, sliding window, token bucket, and leaky bucket. Distributed deployments need shared atomic counters. The main risks are spoofable client identity, checks applied after expensive work, and missing limits on sensitive endpoints. Express.js, FastAPI, and Django REST Framework examples show secure implementations.

## 7. Extended analysis: choosing and tuning a limiter

Choosing a rate limiter is a trade-off between accuracy, memory, and behaviour under bursts. The right choice depends on the endpoint and on the threat. A login endpoint needs a strict limit that slows guessing. A read endpoint may allow a higher rate with a burst allowance. A search endpoint that performs expensive work may need a cost-based limit instead of a simple count.

A fixed window counter is the simplest design. It counts requests in intervals such as one minute. Its weakness is the boundary effect. A client can send the allowed number just before the boundary and the same number just after, producing twice the intended rate in a short span. A sliding window log stores timestamps and is accurate but uses memory proportional to traffic. A sliding window counter keeps two buckets and approximates the moving window with much less memory. A token bucket allows a burst up to a capacity and refills at a fixed rate. The note [[Gateway-Rate-Limiting]] explains where gateways apply these algorithms.

The identity used as the limit key is as important as the algorithm. A key based on the observed network address is available before authentication and stops anonymous floods. A key based on the verified user identifier is precise and stops an authenticated attacker. A key based on an API key identifies an application. A layered design uses all three at different stages. The earlier flow diagram in this note shows the arrangement.

> [!warning]+ Proxy header risk
>
> A framework that reads `X-Forwarded-For` from any client lets an attacker choose the limit key. Only a trusted reverse proxy should set that header, and the application should read it only when the connection comes from that proxy. Otherwise each request gets a fresh identity and never hits the limit.

The following commands test a local login endpoint with a strict limiter. They assume ten requests per minute and a server bound to the loopback address.

```bash
for i in $(seq 1 12); do
  code=$(curl -s -o /dev/null -w "%{http_code}" -X POST -H "Content-Type: application/json" -d '{"username":"alice","password":"wrong"}' http://127.0.0.1:8000/login)
  echo "$i $code"
done
```

This loop sends twelve login attempts and prints the status code for each. The `-s` flag silences progress, `-o /dev/null` discards the body, and `-w` prints the code. Illustrative output is 401 for the first ten attempts and 429 for the last two. This output is not captured evidence. Verify against the running service. A useful variation is to repeat the test with a different network address from a second local interface, which should produce a separate bucket.

Tuning requires data. Start with a limit that blocks obvious abuse without affecting normal clients. Measure how often real clients hit it. If legitimate users are rejected, the limit is too low or the identity key is too coarse. Users behind a shared network address may collectively exceed a per-address limit. A per-user limit after authentication reduces this problem. Combine the two rather than choosing only one.

Response headers complete the design. A `Retry-After` header tells a client when to try again. Standard rate limit headers report the limit, remaining allowance, and reset time. These are informational and must not be trusted by the server as enforcement. The note [[API-Error-Handling]] explains how a 429 body should look. A generic body with an error code is enough.

| Design question | Option A | Option B | Guidance |
|---|---|---|---|
| Key | Network address | Verified user | Use both at different stages |
| Window | Fixed | Sliding counter | Sliding counter avoids boundary spikes |
| Burst | None | Token bucket | Allow small bursts for interactive clients |
| Storage | Local memory | Shared store | Shared store is required for multiple servers |
| Scope | Global | Per endpoint | Tighter limits on sensitive endpoints |

Detection uses the same metrics. A spike in 429 responses may indicate an attack or a misconfigured client. A low but steady rate across many addresses may indicate a distributed attack that stays under per-client limits. The note [[API-Logging]] explains what to record. A global cap on total request rate provides a backstop when per-client limits are bypassed.

## 8. Closing considerations

A rate limit is a control only when it is enforced before the work it protects. A limit checked after a database query has already spent the database capacity. A limit checked after token verification still allows an anonymous attacker to force signature checks. Place a coarse limit at the edge and a precise limit after authentication. The note [[Gateway-Rate-Limiting]] explains how gateways and applications divide this work.

The identity key deserves a final review. An address-based key treats every user behind a shared network address as one client. A user-based key treats a stolen account as one client. An API-key-based key treats an application as one client. Each choice has a bypass. Layer the keys and keep a global backstop so that no single bypass removes all protection.

A last point is fairness. A strict global limit can punish a burst of legitimate traffic during an incident. A design that combines a small token bucket with a steady refill rate absorbs short bursts while bounding sustained load. Tune with observed traffic and keep the thresholds in configuration so they can be adjusted without a code change.

## 9. Final note

A rate limit should be tested from the same network path that real clients use. A limit that works in a unit test may fail in production because a proxy resets the observed address or strips the identity header. Verify the effective key in a local integration test before relying on the control.

## References

- [RFC 6585: Additional HTTP Status Codes](https://www.rfc-editor.org/rfc/rfc6585) - Internet Engineering Task Force. 2012. Accessed 2026-11-26.
- [RateLimit header fields draft](https://httpwg.org/http-extensions/draft-ietf-httpapi-ratelimit-headers.html) - HTTP Working Group. Accessed 2026-11-26.
- [express-rate-limit documentation](https://github.com/express-rate-limit/express-rate-limit) - Express community. Accessed 2026-11-26.
- [SlowAPI documentation](https://slowapi.readthedocs.io/) - SlowAPI project. Accessed 2026-11-26.
- [Django REST Framework throttling](https://www.django-rest-framework.org/api-guide/throttling/) - Django Software Foundation. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023: API4 Unrestricted Resource Consumption](https://owasp.org/API-Security/2023/en/4-unrestricted-resource-consumption/) - OWASP. 2023. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [NGINX rate limiting documentation](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html) - F5 Networks. Accessed 2026-11-26.
