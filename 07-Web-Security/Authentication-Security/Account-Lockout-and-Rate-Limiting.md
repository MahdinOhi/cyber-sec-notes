---
title: Account Lockout and Rate Limiting
aliases:
  - Login Rate Limiting
  - Account Lockout Policy
tags:
  - web-security
  - authentication
  - brute-force
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Account Lockout and Rate Limiting

> [!info]+ Key idea
>
> Lockout and rate limiting slow online guessing. Lockout restricts attempts against one account; rate limiting restricts requests from a source. Both are needed because attackers use both targeted and distributed strategies.

## 1. Fundamentals

Online guessing attacks send candidate passwords to the login endpoint. Unlike offline cracking, the server sees every attempt and can stop them. Two controls do this work. Account lockout limits attempts against a specific account. Rate limiting limits the number of requests from a source such as an internet protocol (IP) address or a subnet.

Account lockout works by counting failures for an account. After a threshold, the account is locked for a period or until an administrator unlocks it. A common policy allows five failures, then locks for 15 minutes. The delay stops a brute-force attack against one account. It also creates a denial-of-service risk: an attacker can deliberately lock many accounts by failing on purpose. Rate limiting reduces that risk.

Rate limiting works by counting requests from a source over a time window. A limit of ten login attempts per minute per address stops a single host from flooding the endpoint. A distributed attack uses many addresses, so application-level limits are combined with network-level controls and bot detection. The two controls are complementary rather than alternatives.

The distinction between brute force and password spraying matters here. Brute force targets one account with many passwords. Account lockout stops it well. Password spraying tries one common password against many accounts. Each account sees only one failure, so lockout does not trigger. Rate limiting by source and monitoring of many accounts failing together address spraying. [[Authentication-Logging]] covers the detection side.

Progressive delay is a gentler alternative to hard lockout. Each failure adds an increasing wait before the next attempt is accepted. After a few failures, the delay becomes long enough to make guessing impractical, but the account is never permanently locked. This reduces the denial-of-service risk while preserving the security benefit. Many systems combine a short hard lock with progressive delay.

Lockout must never reveal whether an account exists. If a nonexistent account never locks but a real one does, an attacker can enumerate users by observing lockout behavior. Apply the same counter logic to all identifiers, or use a generic response that gives no distinction. This is the same principle as generic error messages.

These controls sit in front of the expensive password hash. Rejecting a request before deriving a verifier saves server resources and prevents cost-based denial of service. The order of operations is therefore important: rate limit first, then look up the account, then hash. [[Password-Hashing]] discusses the cost side.

Lockout and rate limiting protect online guessing only. They do nothing about a stolen database, which is handled by strong hashing. They do not stop phishing, where the victim supplies the correct password. MFA addresses that. Keep the layers clear.

## 2. Architecture and Technical Internals

A rate limiter counts events and enforces a policy. The following diagram shows a typical login flow with both controls.

```mermaid
flowchart TD
  A["Login request"] --> B["Rate limit by source"]
  B --> C{"Within limit"}
  C -->|No| D["Return 429 with Retry-After"]
  C -->|Yes| E["Look up account state"]
  E --> F{"Account locked"}
  F -->|Yes| G["Generic failure"]
  F -->|No| H["Verify password with KDF"]
  H --> I{"Correct"}
  I -->|No| J["Increment failure count"]
  J --> K["Apply lockout or delay"]
  I -->|Yes| L["Reset failures and start session"]
```

The request first passes the rate limiter. A request over the limit receives HTTP status 429 with a `Retry-After` header. Within the limit, the server checks account state. A locked account returns the same generic failure as a wrong password. A successful verification resets the failure counter.

Counters need storage. A single-process application can keep them in memory, but a multi-process or multi-region service needs shared storage. Redis or a similar in-memory data store is common. The counter key must include both the scope and the identity. For per-account lockout, use a key derived from the account identifier. Do not store the plaintext password in the key. Hash the identifier if privacy requires it.

Common limiting algorithms include fixed window, sliding window, token bucket, and leaky bucket. A fixed window counts requests in a calendar window such as one minute. It is simple but allows a burst at a window boundary. A sliding window smooths this. Token bucket allows a burst up to a capacity and refills at a fixed rate. For login endpoints, a token bucket or sliding window is usually better than a fixed window.

Distributed deployments need care. Each application instance must share the counter, or an attacker can rotate between instances. A central store solves this but adds latency and a dependency. If the store is unavailable, decide whether to fail open or closed. Failing open allows attacks during an outage; failing closed denies legitimate users. Many systems fail open for a short grace period and alert.

Key choice matters for the source dimension. An IP address is easy to spoof only with difficulty in a completed TCP connection, but it can be shared by many users behind network address translation. A /24 subnet key groups addresses and reduces rotation attacks but can penalize legitimate users. Combine keys: a per-account counter plus a per-address counter plus a global cap. Do not rely on a client-supplied header such as `X-Forwarded-For` unless a trusted proxy sets it.

Lockout state is stored with the account record. Fields include a failure count, a first-failure timestamp, and a locked-until timestamp. After a successful login, reset the count. After the lockout window expires, reset the count as well. An administrator unlock operation should clear the state and produce an audit record.

> [!warning]+ Do not lock permanently by default
>
> A permanent lock creates a support burden and an easy denial-of-service path. Prefer a long but temporary lock, progressive delay, or a combination. Reserve permanent locks for high-value accounts with a documented recovery procedure.

## 3. Security Analysis

Brute force against one account is the oldest threat. Lockout limits the number of guesses in a window. If the limit is five per 15 minutes, an attacker gets 20 guesses per hour, which is negligible for a strong password. The control works best when combined with a strong KDF and MFA.

Password spraying targets many accounts with a few common passwords. Per-account lockout does not trigger because each account sees one failure. The controls are per-source rate limits, global caps, and monitoring for a spike in failures across many accounts. A WAF or bot-management layer can help, but application-level limits remain necessary.

Credential stuffing uses breached pairs. It resembles spraying but with valid passwords on some accounts. Rate limiting slows it; MFA stops most of it. Breach password screening at creation reduces the number of reusable values. [[Account-Recovery-and-Password-Reset]] is also relevant because attackers may switch to reset flows when login is throttled.

Denial of service is the flip side. An attacker who knows the lockout policy can lock accounts deliberately. Mitigations include using progressive delay instead of permanent lock, applying rate limits before lockout, and never locking administrative accounts without an out-of-band recovery path. Monitor the number of locked accounts and alert on a spike.

Account enumeration through lockout is a subtle leak. If a nonexistent account never locks, an attacker can test which identifiers exist. Apply the failure counter to all identifiers, including unknown ones, with the same timing and response. A dummy hash derivation for unknown accounts also helps with timing.

Race conditions can defeat naive counters. Two simultaneous requests may both read a count below the threshold and both proceed. Use atomic increment operations in the shared store. In a database, use a conditional update that increments only when the current value is below the limit. Test with concurrent requests in a local lab.

Bypass through alternate endpoints is common. An application may rate limit `/login` but forget a mobile endpoint, an API route, or a password-reset handler that checks credentials. Inventory every endpoint that accepts a credential and apply the same policy. A single unprotected route makes the rest irrelevant.

The table below maps attacks to controls.

| Attack | Pattern | Best control |
|---|---|---|
| Brute force | Many guesses, one account | Per-account lockout or delay |
| Password spraying | One guess, many accounts | Per-source limits and monitoring |
| Credential stuffing | Breached pairs, many accounts | Limits plus MFA plus breach screening |
| Denial of service | Deliberate failures | Temporary locks and source limits |
| Enumeration | Probe lockout behavior | Uniform counters and responses |
| Race bypass | Concurrent requests | Atomic counter updates |

Detection relies on structured events. Log a failure with a timestamp, a source address, an account identifier, and a reason category. Never log the submitted password. Alert on a high failure count for one account, on many accounts failing from one source, and on a spike in locked accounts. Track the `Retry-After` responses issued as a signal of throttling activity.

Impact analysis is two-sided. Too little throttling leads to takeover. Too much throttling leads to lockouts and help-desk load. Tune with measurement. A well-designed system makes guessing impractical without making normal login painful.

Limitations deserve emphasis. Rate limiting and lockout do not protect offline hashes. They do not stop phishing with correct credentials. They can be bypassed through unprotected endpoints or distributed sources. Treat them as one layer in a stack.

## 4. Practical Implementation

Examples use localhost and dummy data. They use maintained libraries where available.

### Django

`django-ratelimit` provides decorators for view-level limits.

```python
# views.py — local lab example
from django_ratelimit.decorators import ratelimit
from django.http import JsonResponse

@ratelimit(key="ip", rate="10/m", method="POST", block=True)
def login_view(request):
    if getattr(request, "limited", False):
        return JsonResponse({"detail": "Too many requests"}, status=429)
    return JsonResponse({"detail": "continue"})
```

The `key="ip"` setting counts per source address. `rate="10/m"` allows ten requests per minute. `block=True` marks the request as limited. Dependencies are installed with `pip install django-ratelimit`. Expected output is a 429 response after ten attempts in a minute. A common error is trusting a client-supplied forwarding header. Verify locally with a loop of `curl` requests to `http://127.0.0.1:8000/login`.

Account lockout can be implemented in the view with atomic updates:

```python
# lockout.py — local lab example
from django.contrib.auth import get_user_model
from django.utils import timezone
from datetime import timedelta

MAX_FAILURES = 5
WINDOW = timedelta(minutes=15)

def note_failure(user):
    now = timezone.now()
    if user.locked_until and user.locked_until > now:
        return
    if not user.first_failure or now - user.first_failure > WINDOW:
        user.failed_count = 0
        user.first_failure = now
    user.failed_count += 1
    if user.failed_count >= MAX_FAILURES:
        user.locked_until = now + WINDOW
    user.save(update_fields=["failed_count", "first_failure", "locked_until"])
```

This function resets the count after a window and sets a temporary lock. In production, wrap it in a transaction with a conditional update to avoid races. Dependencies are Django and the extra user fields. Expected behavior is a lock after five failures. A common error is storing a permanent lock without a recovery path. Verify locally with a loop of failed logins against a dummy account.

### Express.js

`express-rate-limit` handles per-source limits.

```javascript
// app.js — local lab example
const rateLimit = require("express-rate-limit");

const loginLimiter = rateLimit({
  windowMs: 60 * 1000,
  limit: 10,
  standardHeaders: "draft-7",
  legacyHeaders: false,
  message: { detail: "Too many requests" }
});

app.post("/login", loginLimiter, loginHandler);
```

This middleware allows ten requests per minute per source. `standardHeaders` emits rate-limit information to clients. Dependencies are installed with `npm install express-rate-limit`. Expected output is a 429 response after the limit. A common error is placing the middleware after the KDF call, which wastes resources. Verify locally with a loop of `curl` requests to `http://127.0.0.1:3000/login`.

A shared counter with Redis supports multi-process deployments:

```javascript
// distributed-limit.js — local lab example
const Redis = require("ioredis");
const redis = new Redis();

async function allowAttempt(key, limit, windowSeconds) {
  const n = await redis.incr(key);
  if (n === 1) await redis.expire(key, windowSeconds);
  return n <= limit;
}
```

This function increments a counter atomically and sets an expiry on first use. Dependencies are installed with `npm install ioredis` and a local Redis instance. Expected output is a boolean. A common error is setting the expiry on every increment, which extends the window indefinitely. Verify locally with a small script that calls the function repeatedly.

The vulnerable pattern is no limit at all:

```javascript
// VULNERABLE — do not use
app.post("/login", async (req, res) => {
  const ok = await verifyPassword(req.body.username, req.body.password);
  res.json({ ok });
});
```

This endpoint allows unlimited guesses. The middleware above replaces it.

## 5. Advanced Topics

Distributed rate limiting needs a shared store with low latency. Redis is common, but the store becomes a dependency of the login path. Decide what happens when it is unavailable. A short fail-open window with alerting avoids a total outage. A fail-closed choice is safer but can deny all users during a Redis restart. Document and test the choice.

Key design is subtle behind proxies. A client-supplied `X-Forwarded-For` header can be forged unless a trusted proxy overwrites it. Configure the application to read the header only from known proxy addresses. Otherwise an attacker can rotate the header and bypass the limit. Django and Express libraries both expose configuration for trusted proxies.

Progressive delay deserves consideration. Instead of a hard lock after five failures, add one second after the first failure, two after the second, four after the third, and so on. The delay grows quickly enough to stop guessing but the account never becomes permanently unavailable. Combine with a cap so legitimate users are not delayed for hours. This pattern reduces the denial-of-service risk.

Bot detection and network controls add layers. A web application firewall can block obvious automation. A bot-management service can distinguish browsers from scripts using behavioral signals. These tools help but should not replace application-level limits, because they can be bypassed and may add privacy concerns.

Lockout for API tokens differs from user accounts. A token endpoint should be limited by client identifier and by source. A stolen client credential can be used from many addresses, so monitor global usage. [[Bearer-Tokens]] and [[Token-Theft-and-Storage]] cover token threats.

Compliance and auditing require records. Keep a log of lockout events, unlock actions, and the policy in effect. An auditor may ask how many accounts were locked in a period and why. A structured event log answers that question. Do not include the submitted password in the log.

Research on rate limiting is mostly operational. Studies of credential stuffing show that attackers rotate sources and use low rates to stay under thresholds. Defenses combine application limits with breach intelligence and MFA. A single threshold is rarely enough.

> [!note]+ Not executed
>
> Middleware examples were not run during writing. Verify option names against the installed library versions. Rate-limit headers and status codes should be confirmed with a local `curl` test.

## Design Decisions and Trade-offs

The first decision is scope. Per-account limits stop brute force but enable denial of service. Per-source limits stop flooding but miss distributed spraying. Global caps catch large campaigns but can affect legitimate traffic during peak events. A layered design uses all three with different thresholds. Document each threshold and the reason for it.

The second decision is lockout duration. A short lock of a few minutes frustrates an attacker only slightly. A long lock of an hour is effective but hurts users who mistype. Progressive delay is a middle path. Choose based on the value of the account and the cost of a support ticket. Administrative accounts can tolerate longer locks because users are few and can use an out-of-band recovery path.

The third decision is failure semantics. Counting only wrong passwords is insufficient if an attacker can distinguish unknown users. Count failures for unknown identifiers too. Apply the same delay and response. This removes an enumeration channel at a small cost in storage.

The fourth decision is what happens when the shared store fails. Failing open keeps the service available but removes protection during an outage, which an attacker may time deliberately. Failing closed protects the service but makes a dependency failure into a login outage. A short grace period with a hard cap and an alert is a common compromise.

The final decision is user communication. A generic error prevents enumeration. A `Retry-After` header tells a legitimate client when to try again without disclosing account state. A support page explains how to recover from a lock. Clear communication reduces the support load that aggressive throttling creates.

## Practical Rules

- Apply rate limits before any expensive password derivation.
- Use both per-account and per-source limits.
- Prefer temporary lock or progressive delay over permanent lock.
- Treat unknown identifiers the same as real ones for failure counting.
- Use atomic counter updates in shared storage.
- Only trust forwarding headers from known proxies.
- Cover every endpoint that accepts credentials.
- Log failures and lockout events without logging passwords.

A final rule is to test the limits under concurrency. A sequential test will not reveal a race in the counter. Use a local script that sends parallel requests and assert that the limit holds. This check is cheap and catches a bug that is otherwise easy to miss.

## Summary

Lockout limits attempts per account; rate limiting limits requests per source. Brute force, spraying, stuffing, and denial of service require different combinations of the two. Place limits before the KDF, use shared counters in distributed systems, and treat unknown accounts uniformly. The next note covers [[Account-Recovery-and-Password-Reset]].

## References

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Credential Stuffing Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-63B-4: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — National Institute of Standards and Technology, final July 2025. Accessed 2026-11-26.
- [RFC 6585: Additional HTTP Status Codes, 429 Too Many Requests](https://www.rfc-editor.org/rfc/rfc6585) — IETF, 2012. Accessed 2026-11-26.
- [django-ratelimit Documentation](https://django-ratelimit.readthedocs.io/) — django-ratelimit project. Accessed 2026-11-26.
- [express-rate-limit Documentation](https://github.com/express-rate-limit/express-rate-limit) — Express.js community. Accessed 2026-11-26.
