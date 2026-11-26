---
title: Background Jobs and Caching
aliases:
  - Background Jobs and Cache Architecture
  - Queues and Caches
tags:
  - web-security
  - web-fundamentals
  - architecture
  - performance
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Background Jobs and Caching

> [!info]+ Key idea
>
> Background jobs move slow work out of the request path, and caching stores computed results for reuse. Both improve performance, but both create new trust boundaries: jobs consume untrusted parameters from a queue, and caches can serve stale or sensitive data to the wrong user.

## 1. Introduction and Fundamentals

A web request should return quickly. Some work is too slow for that path: sending email, processing an image, generating a report, or calling a third-party service. A background job is a unit of work queued for later execution by a separate worker process. The request returns immediately, and the worker completes the task.

A cache is a temporary store of computed results. When the application needs the same result again, it reads from the fast cache instead of recomputing from a slower source such as a database. Caches improve latency and reduce load.

Both patterns are common, and both introduce security concerns. A job may receive parameters from a queue that an attacker influenced. A cache key may collide between users and leak private data. A stale cache may serve content after permissions change. A poisoned cache may store an attacker's value and serve it to many users.

Key terms include queue (a buffer that holds jobs until a worker takes them), worker (a process that executes queued jobs), broker (the service that stores and delivers jobs), cache key (the identifier used to store and retrieve a cached value), time to live, abbreviated TTL (the lifetime of a cached entry), and invalidation (removing stale cached data).

## 2. Architecture

The following diagram shows how requests, workers, and caches relate.

```mermaid
flowchart TD
  A["HTTP request"] --> B["Application server"]
  B --> C["Cache lookup"]
  C -->|"Hit"| D["Return cached result"]
  C -->|"Miss"| E["Database or computation"]
  E --> F["Store result in cache"]
  B --> G["Enqueue background job"]
  G --> H["Broker queue"]
  H --> I["Worker process"]
  I --> E
  I --> J["External service or email"]
```

In the diagram, a request first checks the cache. A hit returns quickly. A miss reads from the database and stores the result. The same request may enqueue a job. A worker takes the job from the broker and performs the slow work. The worker may update the same data sources.

### 2.1 Job Lifecycle

A job is created with a task name and parameters. The broker stores it. A worker claims it, executes the task, and marks it complete or failed. Failed jobs may be retried. A retry must be safe; if a job sends email, a duplicate retry can send twice. Idempotency keys prevent this.

### 2.2 Cache Layers

Caches may live in process memory, in a shared service such as Redis, or at the CDN and browser. In-process caches are fast but inconsistent across servers. Shared caches are consistent but add a network hop. Browser and CDN caches are outside the application's full control, which makes header configuration important.

### 2.3 Invalidation

When data changes, cached copies must be removed or updated. Strategies include a short TTL, explicit deletion on write, and versioned keys. A short TTL is simple but leaves a window of stale data. Explicit deletion is precise but easy to forget on one write path.

## 3. Technical Internals

### 3.1 Serializing Job Parameters

Queues store jobs as serialized data. Use data-only formats such as JSON and validate parameters again in the worker. The worker should not assume the enqueuing code was the only producer, because an attacker with queue access could inject a job.

### 3.2 Cache Keys

A cache key must include every dimension that changes the result. A response that depends on the user must include the user identifier. A response that depends on language must include the language. A key that omits a dimension causes cross-user leakage.

### 3.3 Cache Poisoning

If an attacker can control part of a cache key or the data stored under it, they may serve a harmful value to other users. Unvalidated headers used in keys are a common cause. Cache poisoning differs from request smuggling but both can corrupt shared caches.

### 3.4 Stampede and Resource Limits

When a popular entry expires, many requests may recompute it at once, a cache stampede. Techniques include locking and background refresh. Workers also need concurrency limits so a flood of jobs does not exhaust resources.

## 4. Security Analysis

### 4.1 Threat Model

The attacker may enqueue jobs with crafted parameters, poison a shared cache, exploit a key collision to read another user's data, or consume resources with expensive jobs. They may also rely on stale cached authorization decisions after a privilege change.

### 4.2 Common Vulnerabilities

Cross-user cache leakage occurs when the key omits identity. Stale authorization occurs when permissions change but cached decisions remain. Job parameter injection occurs when a worker trusts queued data. Denial of service occurs when jobs or cache misses trigger unbounded work.

### 4.3 Detection and Prevention

Detection includes cache hit metrics, job failure rates, and tests that fetch another user's cached resource. Prevention includes identity-scoped keys, short TTLs, explicit invalidation, parameter validation in workers, rate limits, and strict cache headers.

## 5. Practical Implementation

### 5.1 Celery with Django

Celery is a distributed task queue for Python. The following task sends a notification.

```python
from celery import shared_task

@shared_task(bind=True, max_retries=3)
def send_notification(self, user_id, message):
    user = User.objects.get(id=user_id)
    if not user.active:
        return "skipped"
    deliver(user.email, message)
```

Purpose: define a retriable background task. `bind=True` gives access to the task instance. `max_retries` bounds retries. The task re-reads the user from the database instead of trusting an email supplied by the client. Dependencies: Celery, Django, and a broker. Expected behavior: the worker sends a notification. Security implication: validating state in the worker prevents a stale or forged parameter from causing harm. Common error: passing an email address from the request and trusting it later. Verification: enqueue a job for an inactive user and confirm it is skipped.

### 5.2 A Vulnerable and Secure Cache Key

The vulnerable key omits the user identifier.

```python
key = "profile:" + str(profile_id)
value = cache.get(key)
```

The secure key includes identity.

```python
key = "profile:" + str(request.user.id) + ":" + str(profile_id)
value = cache.get(key)
```

Purpose: show how a missing key dimension leaks data across users. In the vulnerable version, user A's cached profile may be returned to user B. Dependencies: Django cache framework. Expected behavior: each user sees only their own value. Security implication: every input that affects the response belongs in the key. Common error: adding identity to the value but not the key. Verification: fetch the same profile as two users and confirm different results.

### 5.3 Setting Cache Headers in Express.js

```javascript
app.get('/public/status', (req, res) => {
  res.setHeader('Cache-Control', 'public, max-age=60');
  res.json({ status: 'ok' });
});

app.get('/private/me', requireAuth, (req, res) => {
  res.setHeader('Cache-Control', 'private, no-store');
  res.json({ name: req.user.name });
});
```

Purpose: distinguish public and private responses. `public, max-age=60` allows shared caches to store the status for one minute. `private, no-store` prevents any cache from retaining personal data. Dependencies: Express.js. Expected behavior: shared caches store only the public response. Security implication: the default cache behavior may store sensitive responses; set headers explicitly. Common error: marking a personalized response as public. Verification: inspect response headers in the lab and through a proxy.

### 5.4 Redis with a Short TTL in Python

```python
import redis
import json

r = redis.Redis(host="127.0.0.1", port=6379, db=0)

def get_report(user_id):
    key = f"report:{user_id}"
    cached = r.get(key)
    if cached:
        return json.loads(cached)
    report = build_report(user_id)
    r.setex(key, 60, json.dumps(report))
    return report
```

Purpose: cache a per-user report for sixty seconds. `setex` sets the value and TTL together. The key includes the user id. Dependencies: the `redis` package and a local Redis server. Expected behavior: repeated reads within a minute use the cache. Security implication: the TTL bounds the window of stale authorization. Common error: using a global key for per-user data. Verification: change permissions and confirm the old value expires within the TTL.

## 6. Advanced Topics

### 6.1 Idempotent Job Design

A job may run more than once after a retry or duplicate delivery. Design it so repetition is harmless. Use an external identifier to deduplicate effects, such as a payment reference, and check it before performing the action.

### 6.2 Cache Versioning

Instead of deleting many keys on a change, include a version in the key. Incrementing the version abandons old entries at once. This simplifies invalidation but leaves stale data until TTL expiry, so combine it with a bounded lifetime.

### 6.3 Multi-Tenant Caches

In a multi-tenant system, the tenant identifier must be part of every key. A missing tenant dimension is a common cause of cross-tenant data exposure. Tenant isolation is examined in `[[Multi-Tier-Trust-Boundaries]]`.

## 7. Common Mistakes and Misconceptions

Believing a cache is transparent is wrong. It changes which data a user sees and when.

Using a global key for personalized data leaks between users.

Assuming workers are trusted ignores that queues can be influenced.

Setting a long TTL on authorization decisions delays privilege changes.

Allowing unbounded job creation enables resource exhaustion.

## 8. Worked Example: Reviewing a Report Cache

### 8.1 The Scenario

A report endpoint caches results in Redis. A role change must be reflected within one minute. The review checks key construction, TTL, and invalidation.

### 8.2 The Secure Version

```python
def build_key(user_id, role, report_id):
    return f"report:v2:{user_id}:{role}:{report_id}"

key = build_key(request.user.id, request.user.role, report_id)
value = r.get(key)
if value is None:
    value = compute_report(report_id, request.user.role)
    r.setex(key, 60, value)
```

Purpose: include identity, role, and version in the key, and bound freshness with a TTL. A role change produces a different key immediately. Dependencies: Redis and Python. Expected behavior: a promoted user sees the new report within one minute. Security implication: the role dimension prevents stale privilege data under an old key. Common error: relying only on TTL after a demotion. Verification: change the role and confirm the old cached value is not used.

### 8.3 Review Table

| Concern | Control |
|---|---|
| Key scope | User, tenant, role, and version included |
| Freshness | Short TTL plus explicit invalidation |
| Job input | Validated again in worker |
| Retry safety | Idempotency key on effects |
| Resource use | Queue limits and rate limits |

> [!important]+ Treat cached data as a copy
>
> A cached value is a snapshot. If the original data changes, the copy does not know. Plan how and when copies expire.

## 9. Worked Example: Hardening a Job Consumer

### 9.1 The Unsafe Consumer

A worker that trusts a queued email address can be abused if any component can write to the queue.

```python
def handle_job(payload):
    send_email(payload["email"], payload["body"])  # Vulnerable: trusts the queue
```

### 9.2 The Hardened Consumer

The worker re-reads the target from trusted storage and validates the body.

```python
def handle_job(payload):
    user_id = payload["user_id"]
    if not isinstance(user_id, int):
        raise ValueError("invalid user id")
    user = User.objects.get(id=user_id)
    if not user.active or not user.email_verified:
        return "skipped"
    body = payload["body"]
    if not isinstance(body, str) or len(body) > 2000:
        raise ValueError("invalid body")
    send_email(user.email, body)
```

Purpose: validate queued parameters and derive sensitive values from trusted state. The user id must be an integer. The user is re-read from the database. The body is checked for type and length. Dependencies: Django and a mail function. Expected behavior: a crafted payload cannot redirect email to an arbitrary address. Security implication: queue access must still be restricted; validation limits the damage. Common error: trusting a job simply because it came from an internal broker. Verification: enqueue a job with a string user id and confirm rejection.

### 9.3 Queue Access Controls

| Control | Reason |
|---|---|
| Broker authentication | Only known producers may enqueue |
| Per-queue permissions | Separate trusted and untrusted producers |
| Payload schema | Reject unexpected fields |
| Retry bounds | Avoid infinite loops |
| Dead letter queue | Isolate failing jobs for review |

### 9.4 Cache Header Reference

| Header | Meaning |
|---|---|
| Cache-Control: no-store | Do not retain the response |
| Cache-Control: private | Only the browser may cache |
| Cache-Control: public | Shared caches may store |
| Vary: Accept-Encoding | Key varies by encoding |

The `Vary` header matters when a response changes with a request header. If a compressed and uncompressed version differ but the cache key ignores that header, a client may receive the wrong encoding.

### 9.5 Testing Cache Isolation

Create two users with different roles, request the same URL as each, and compare responses. Then change one role and confirm the new view appears within the TTL. This test finds both key collisions and stale authorization.

> [!warning+] A cache is not an authorization layer
>
> Authorization must run before a value is cached and again when deciding whether a cached value may be returned to the current user.

### 9.6 Observability

Track queue depth, job duration, retry counts, and cache hit ratio. A sudden change in any of these may indicate abuse or a bug. A queue that grows without workers suggests worker failure; a cache hit ratio that collapses may indicate a key change that defeats reuse. Alerts should trigger on trends rather than single values.

Workers should emit structured logs with a job identifier so a single task can be traced across retries. Logs must not contain secrets from payloads. Since jobs may process sensitive records, restrict access to worker logs as carefully as application logs.

When an incident occurs, the first questions are which jobs ran, what parameters they received, and whether a cached value was served to the wrong user. Without job identifiers and cache metrics, these questions cannot be answered quickly. Building observability at design time is therefore a security investment, not only an operations concern.

A final practice is to review job definitions when a dependency changes, since serialization formats and library behavior can shift between versions. Likewise, cache keys should be revisited whenever a response begins to depend on a new input such as a locale or a feature flag. These small reviews prevent subtle isolation bugs that only appear after a release.

## 10. Summary

Background jobs move slow work off the request path, and caching stores results for reuse. Both add trust boundaries. Workers must validate queued parameters and be idempotent. Cache keys must include every dimension that changes the result, and TTLs bound staleness. Public and private responses need explicit cache headers. Django, Celery, Redis, and Express.js examples show practical controls.

## References

- [Celery documentation](https://docs.celeryq.dev/en/stable/) — Celery contributors. Accessed 2026-11-26.
- [Django cache framework](https://docs.djangoproject.com/en/5.2/topics/cache/) — Django Software Foundation. Accessed 2026-11-26.
- [Redis documentation](https://redis.io/docs/latest/) — Redis. Accessed 2026-11-26.
- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111) — IETF. 2022. Accessed 2026-11-26.
- [OWASP Caching Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Caching_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
