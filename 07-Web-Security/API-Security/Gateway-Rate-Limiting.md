---
title: "Gateway Rate Limiting"
aliases:
  - Gateway Rate Limits
tags:
  - web-security
  - api-security
  - availability
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Gateway Rate Limiting

> [!info]+ Key idea
>
> Gateway rate limiting caps how many requests a client may make in a time window. It protects availability and cost at the edge. It does not replace application limits on page size, query complexity, or paid operations.

## 1. Fundamentals

### What a rate limit does

A gateway counts requests from a client and rejects those above an allowed rate. The response is normally `429 Too Many Requests` with a `Retry-After` header. The client identity may be an API key, an authenticated subject, a source address, or a combination. Counting by authenticated identity is usually fairer than counting by address, because many users can share one public address.

A rate limit has two parameters: a sustained rate and a burst allowance. A client may send a burst up to the allowance, then must stay within the sustained rate. The token bucket algorithm described in [[API4-2023-Unrestricted-Resource-Consumption]] is a common implementation.

### Why it belongs at the gateway

Placing the limit at the gateway catches abuse before it consumes application or database resources. The gateway also sees all routes, so one policy covers every service behind it. Teams can change limits in one place without redeploying services. The drawback is that a gateway cannot see the cost of a request inside the application, so a small request may still do large work.

### Simple examples

1. An API key may make one hundred requests per minute with a burst of twenty.
2. Anonymous traffic receives a stricter limit than authenticated traffic.
3. A mobile client retries a `429` after the number of seconds in `Retry-After`.
4. A client rotates API keys to stay under a per-key limit.
5. A gateway instance uses a local counter, so ten instances multiply the effective limit by ten.

> [!warning]+ Request counts are not cost
>
> A GraphQL document or a large page request can consume far more capacity than a simple request. Combine rate limits with application bounds. See [[GraphQL-Query-Depth-and-Complexity]] and [[API-Request-Limits]].

### Terminology

| Term | Meaning |
|---|---|
| Quota | A total allowance over a longer period. |
| Burst | A short-term allowance above the sustained rate. |
| Token bucket | An algorithm that refills a bucket and consumes a token per request. |
| Sliding window | A count over a moving time interval. |
| Fixed window | A count over a fixed interval such as one minute. |
| Distributed limiter | A limiter whose state is shared across instances. |

## 2. Technical Internals

### Algorithms

A fixed window counter resets at the start of each minute. It is cheap but allows a burst at the boundary: a client can send the limit at the end of one minute and again at the start of the next. A sliding window tracks timestamps and avoids that boundary effect at higher cost. A token bucket allows bursts up to capacity and refills at a steady rate. A leaky bucket smooths output at a fixed rate.

```python
# Local illustration of a fixed window counter
import time

WINDOW = 60
LIMIT = 100

class FixedWindow:
    def __init__(self):
        self.start = time.monotonic()
        self.count = 0

    def allow(self):
        now = time.monotonic()
        if now - self.start >= WINDOW:
            self.start = now
            self.count = 0
        if self.count >= LIMIT:
            return False
        self.count += 1
        return True
```

This class resets a counter every sixty seconds. `time.monotonic` avoids clock jumps. Expected behaviour is that the first one hundred calls succeed and later calls fail until the window resets. This is illustrative per-process code; a real gateway needs a shared store.

### Identity selection

The limit key determines who is limited. Options include an API key, a validated subject from a token, a source address, or a combination. A client-controlled header must never be used as the key, because the attacker can change it to get a fresh bucket. If token validation has not run yet, the gateway can only use the source address; that is a weaker but still useful limit.

```mermaid
flowchart TD
  C["Request arrives"] --> A{"Token present and valid?"}
  A -- "No" --> K["Key by source address"]
  A -- "Yes" --> U["Key by validated subject or API key"]
  K --> B["Read shared counter"]
  U --> B
  B --> X{"Below limit?"}
  X -- "No" --> R["Return 429 with Retry-After"]
  X -- "Yes" --> P["Forward to upstream"]
```

The diagram shows that the identity used for the limit must be verified. A client-supplied key would let the attacker reset the counter at will.

### Distributed state

Multiple gateway instances need one shared counter. A local counter makes the effective limit equal to the per-instance limit multiplied by the number of instances, which an attacker can exploit by spreading requests through a load balancer. A shared store such as Redis with an atomic increment keeps one global count. A slight overcount under failure is acceptable; an undercount is not.

### Response behaviour

A `429` response should include `Retry-After` and a consistent body. Clients that retry immediately without waiting create more load, so a clear value helps. Some gateways add a `RateLimit-Limit` and `RateLimit-Remaining` header, which helps clients self-regulate. Avoid revealing internal details about the policy in the response.

## 3. Security Analysis

### Root causes

1. No rate limit on an endpoint that performs expensive work.
2. A limit keyed to a client-controlled header.
3. Per-instance counters in a multi-instance deployment.
4. A single limit for anonymous and authenticated traffic.
5. Limits applied only to HTTP requests, not to operations inside them.
6. No limit on paid operations such as email and SMS.
7. A limit that fails open when its store is unavailable.

### Prerequisites

The attacker needs request-sending capacity. Cloud instances and botnets make that cheap. If the limit key can be changed, a single host can hold many buckets.

### Exploitation mechanism

The attacker measures the limit by increasing rate until rejections appear. Then the attacker rotates keys, addresses, or paths to stay under each bucket. A batch or aliased document multiplies operations inside one counted request. A paid operation inside a permitted request creates cost without exceeding the request limit.

### Impact

Impact includes denial of service, increased infrastructure cost, and financial loss from paid integrations. A rate limit bypass can also accelerate credential guessing and object enumeration, connecting to [[API2-2023-Broken-Authentication]] and [[BOLA-Testing]].

### Detection and prevention

Log the limit key, decision, and remaining quota. Alert on a high rate of `429` responses and on many distinct keys from one network. Enforce limits at the edge with shared state, keyed to verified identity. Apply operation-aware limits where possible. Fail closed for authenticated clients. See [[API-Rate-Limit-Testing]] for the test workflow.

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn requests
uvicorn gateway_mock:app --host 127.0.0.1 --port 8080
```

This starts a loopback gateway with a bucket capacity of five and a refill of one per second. Expected output is a local startup line, which is illustrative.

### Testing the limit

```bash
for i in 1 2 3 4 5 6 7; do
  curl -s -o /dev/null -w "%{http_code} " \
    "http://127.0.0.1:8080/api/ping" \
    -H "X-API-Key: lab-key"
done
```

The loop sends seven requests and prints status codes. With a capacity of five, the expected pattern is five `200` values followed by `429`, depending on timing. These are illustrative lab outcomes, not captured output.

### Checking Retry-After

```bash
curl -s -i "http://127.0.0.1:8080/api/ping" \
  -H "X-API-Key: lab-key" | grep -i retry
```

After the bucket is empty, the response should include a numeric `Retry-After`. The `grep` filters the headers. Run the loop first to exhaust the bucket.

### A verification script

```python
import requests

for i in range(10):
    r = requests.get("http://127.0.0.1:8080/api/ping",
                     headers={"X-API-Key": "lab-key"}, timeout=5)
    print(i, r.status_code, r.headers.get("Retry-After"))
```

This script records status and retry hints for ten local requests. Install `requests` first. Expected classes are `200` then `429` with a numeric hint. Printed values are illustrative.

## 5. Advanced Topics

### Cost-based limits

Counting complexity points instead of requests makes limits fair across clients with different document shapes. A GraphQL-aware gateway can compute a score from the document and deduct that score from a bucket. A batch deducts the total of all entries. This requires parsing, which adds latency but improves fairness.

### Tiered quotas

Different clients can have different limits stored in a policy table keyed by API key. Anonymous traffic gets a small bucket, registered users a larger one, and partners a negotiated quota. The policy should be version-controlled so a change is reviewable. A quota reset should be visible to the client through headers.

### Relationship to other controls

Rate limiting is one layer in [[API4-2023-Unrestricted-Resource-Consumption]]. Application limits on page size and depth, timeouts, and provider-side budget caps are the others. A gateway limit alone cannot stop a single expensive request.

> [!note]+ What was not tested
>
> The counter and commands are lab illustrations written for this note. They were not executed. Status patterns depend on timing and mock configuration.

### Applied context

This section applies the ideas above to gateway rate limiting. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses request quotas and identity keys, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

### Worked example in the local lab

Consider how this topic appears in an ordinary development task. A developer adds a small feature, runs it locally, and sees it work. The security question is what happens when a caller does something the developer did not intend. Build that unintended call in the lab: use a different principal, a different identifier, a larger value, or a field the user interface never sends. The mock exists so this question can be answered without risk.

Observe both the response and the server state. A denial is only meaningful if the positive control succeeded with the same setup. Confirm the positive control first. Then change one thing at a time so the cause of each difference is clear. A test that changes five values at once produces a result nobody can interpret.

After the behaviour is understood, write it down as a pair of cases: one expected to succeed and one expected to fail. Those two cases become the seed of an automated regression test. The effort of writing them is small compared with the cost of rediscovering the same defect later.

### What the client controls

A browser or mobile application is a convenient place to validate input, but it is not a trusted place. Every value it sends can be changed in transit. The server must treat each value as hostile even when it came from a well designed screen. This is why the same rule is often written twice: once to give the user a good experience and once to protect the API.

The distinction becomes important when two values are easy to confuse. A user identifier in the URL and a user identifier in a token are not equivalent. Only the token, after verification, is a trusted statement about who is calling. A value in a request body is a claim, not a fact.

Write the trust boundary explicitly in design documents. State which values are verified and where. A reviewer can then check the implementation against the statement. Without it, two teams can each assume the other validated a value, and the gap survives until an incident reveals it.

### Common mistakes in review

One recurring mistake is to test only the happy path. A request that succeeds with the right principal proves that the feature works. It says nothing about what happens with the wrong principal, the wrong object, or the wrong value. A security test is mostly a collection of negative cases.

Another mistake is to treat a status code as the whole result. A `200` response may hide a side effect, and a `403` may confirm that an object exists. Check the stored state and compare responses with a known missing case. Response differences are information even when access is denied.

A third mistake is to trust the labels in a request. An operation name, a client identifier, or a role claim that the client can set is a claim, not a verified fact. Derive security decisions from verified context. A reviewer who asks 'who chose this value' for each security relevant input will find most of the defects before they reach production.

### Operational checklist

Use these questions when a change touches this area. What new request values did the change introduce? Where are they validated? Which new operation or field became reachable? Who is allowed to use it? What happens when the value is missing, too large, or of the wrong type? Is the failure recorded with enough context to investigate?

Then ask about removal. When a version, route, or field is retired, is it removed from the running service and not only from the documentation? Is the sunset date enforced? Does a monitor report traffic to the retired path? Retirement is where many controls quietly expire, because attention moves to the new version.

Answer the questions in writing for significant changes. A short note attached to the change request is enough. The value is that a future reviewer can see the reasoning instead of reconstructing it.

### How this fails in production

Production differs from the lab in three ways: many clients, long lived credentials, and independent teams. A rule that works for one client may break another. A credential created for a migration may remain valid for years. A service added by one team may not be visible to another. Each difference widens the gap between what the design says and what runs.

Mitigate the gap with automation at creation time. Require an owner, a purpose, and a retirement date when an endpoint or credential is created. Generate tests from the deployed artifact so a new operation enters the suite automatically. Compare observed traffic with the declared inventory on a schedule.

Accept that some drift will happen. The goal is a short gap between deployment and detection, not a perfect static state. A drift that is found and corrected in a day is very different from one that survives for a year.

### Verification and regression tests

Write the expected decision before you send the request. If you decide afterwards, any response can be rationalised. A small policy file that lists principal, operation, object, and expected decision gives the test a clear oracle. Keep that file under review alongside the code.

Use two layers of testing. A fast unit level test checks the policy function directly. A slower integration test sends real requests through the running service and confirms the decision is actually enforced. The first catches logic errors; the second catches wiring errors. Skipping either leaves a common failure mode untested.

When a defect is found, add its exact request to the suite before fixing it. Watch it fail, then fix the code and watch it pass. This sequence proves the test detects the defect. A test added after the fix may pass for the wrong reason.

### Connecting the five depth levels

Beginners often want a rule to memorise. This subject rewards a different approach. Learn the definition, then learn where the decision happens, then learn how it fails, then practise the fix, and finally learn how the same idea behaves across services. Each level makes the next one easier.

The internals are the hinge. Without them, the security analysis looks like a list of unrelated attacks. With them, each attack is a specific decision that was skipped at a specific point. That is a much smaller thing to remember and much easier to recognise in code.

Use the advanced section as a map for later study. It points to identity systems, policy engines, distributed tracing, and automation. Those topics are easier once the single service case is understood.

### Questions for a threat model

Start with the assets. What data or capability does this feature expose? Who should never see it? Then list the entry points: routes, fields, methods, messages, and jobs. For each entry point, identify the principal and the object it can reach.

Follow the data backwards from the most sensitive field to every resolver or handler that can produce it. Each path needs a decision. A policy applied only at the first path leaves the others open. This backwards walk is more reliable than reading handlers in file order.

Finish with the failure cases. If a dependency is unavailable, does the system deny or allow? If a limit store cannot be reached, does the limit fail open? If a certificate expires, does the connection stop? Secure defaults in failure cases are a hallmark of a resilient design.

### Evidence and reporting

Keep raw evidence inside the authorised environment. A report is a summary with redacted snippets. This protects secrets and personal data and keeps the report readable. A reviewer who needs full detail can open the evidence by its identifier in the system that holds it.

Label anything you did not observe as illustrative. A status code you expect is not a status code you captured. Recording that distinction builds trust in the report. It also prevents a reader from treating a lab example as proof about a production system.

Write the root cause in one sentence. 'The handler did not compare the object owner with the authenticated principal' is useful. 'Access control was weak' is not. A precise root cause points to the fix and helps the reader recognise the same defect elsewhere.

### Change management

Security regressions are cheap to prevent and expensive to find. The cheapest prevention is a gate in the pipeline that fails when a declared expectation is violated. The next cheapest is a reviewer who asks the same four questions on every change. The most expensive is an incident response team discovering the gap months later.

Keep the expectations in a small, readable file. If the file grows large, split it by domain rather than removing detail. A test that cannot be read cannot be trusted. A reviewer should be able to see that the new endpoint has a decision without searching through code.

Track the age of exceptions. A temporary exception with no expiry becomes permanent. An exception that expires forces a fresh decision, which is exactly what a changing system needs.

### Relationship to adjacent controls

A useful exercise is to take one request and list every control that touches it, in order. Transport security protects the bytes. The gateway authenticates and counts. The application validates, authorises, and executes. The database scopes the query. The response is filtered, logged, and cached according to policy. Each control answers a different question.

A defect in one control can make another irrelevant. If identity can be forged, authorization cannot help. If a response is cached without identity in the key, field policy cannot help. Understanding the order tells you which fix has priority.

Keep this ordered list for your own system. Update it when architecture changes. A reviewer who can see the whole chain will notice when a new path skips a step.

## References

- [RFC 6585 — Additional HTTP Status Codes](https://www.rfc-editor.org/rfc/rfc6585) — IETF. 2012. Accessed 2026-11-26.
- [OWASP Rate Limiting Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Rate_Limiting_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023 — API4](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/) — OWASP. 2023. Accessed 2026-11-26.
- [Kong Gateway — Rate Limiting plugin](https://docs.konghq.com/hub/kong-inc/rate-limiting/) — Kong. Accessed 2026-11-26.
- [Envoy — Local rate limit filter](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/local_rate_limit_filter) — Envoy. Accessed 2026-11-26.
- [Redis documentation — INCR](https://redis.io/commands/incr/) — Redis. Accessed 2026-11-26.
- [CWE-770: Allocation of Resources Without Limits or Throttling](https://cwe.mitre.org/data/definitions/770.html) — MITRE. Accessed 2026-11-26.
- [MDN — Retry-After](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Retry-After) — Mozilla. Accessed 2026-11-26.
