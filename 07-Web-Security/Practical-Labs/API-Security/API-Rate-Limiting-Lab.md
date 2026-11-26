---
title: API Rate Limiting Lab
aliases:
  - REST Rate Limiting Laboratory
  - Throttling and Quota Lab
tags:
  - web-security
  - api-security
  - rate-limiting
  - lab
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Rate Limiting Lab

> [!info]+ Key idea
>
> An API without rate limits lets one caller consume unlimited resources. That enables credential brute force, data scraping, and denial of service. In this lab you send a burst of requests to a local service, observe the missing limit, then add a token bucket that returns HTTP 429 with a retry hint.

Rate limiting is the control that caps how many requests a caller may make in a period. It belongs to API4 Unrestricted Resource Consumption in the OWASP API Security Top 10 2023. Read [[Rate-Limiting-APIs]], [[Gateway-Rate-Limiting]], and [[API4-2023-Unrestricted-Resource-Consumption]] before starting.

## Title

API Rate Limiting Lab: measuring and controlling request volume on a local REST service.

## Objective

You will build a local endpoint, flood it with requests, and observe that no limit exists. You will then implement a token bucket limiter, verify that excess requests receive status 429, and explain the algorithm and its trade-offs.

## Difficulty

Intermediate. You need basic Python and the ability to read HTTP status codes. The maths is explained step by step.

## Learning Outcomes

After this lab you can:

1. Explain why unrestricted request volume is a security problem.
2. Describe fixed window, sliding window, and token bucket algorithms.
3. Implement a token bucket limiter in FastAPI middleware.
4. Return status 429 with a `Retry-After` header.
5. Distinguish rate limiting from account lockout and from quota management.
6. Explain why in-memory counters fail across multiple workers.
7. Test a limiter with a burst and with a slow, steady stream.
8. Map the flaw to the correct API Security Top 10 2023 category.

## Prerequisites

- Python 3.11+ with a virtual environment.
- FastAPI, uvicorn, and `httpx`.
- The `slowapi` package for the optional comparison implementation.
- Familiarity with `curl` status output.
- A local machine with ports 8300 and 8301 free.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Runs the service and test script |
| FastAPI | Declares routes and middleware |
| uvicorn | Local ASGI server |
| `httpx` | Sends bursts of requests from Python |
| `slowapi` | Reference rate-limiting library for comparison |
| Redis (optional) | Shared counter store for multi-worker tests |

`slowapi` is a maintained Python rate-limiting library built for Flask and FastAPI. Redis is an in-memory data store often used to share counters between processes. Both are optional here; the main lab uses the standard library only.

## Software Versions

- Python 3.11.8 or newer.
- FastAPI 0.110 or newer.
- uvicorn 0.27 or newer.
- httpx 0.27 or newer.
- slowapi 0.1.9 or newer, if used.
- Redis 7.2 or newer, if used.

## Lab Architecture

One client script sends a burst of requests to a local endpoint. The vulnerable service has no limiter. The secure service places a limiter in middleware, which runs before any route handler. The limiter keeps a counter or bucket per client identifier.

```mermaid
flowchart TD
  A["Client sends burst"] --> B{"Limiter middleware"}
  B -- "tokens available" --> C["Route handler runs"]
  B -- "bucket empty" --> D["Return 429 and Retry-After"]
  C --> E["Return 200"]
```

The diagram shows the decision point. Middleware is the right location because it sees every request. A limiter placed inside one handler would be skipped by every other route.

## Environment Setup

1. Activate your virtual environment and install packages.

```bash
cd ~/websec-lab/rest-api
source .venv/bin/activate
pip install "fastapi>=0.110" "uvicorn>=0.27" "httpx>=0.27" "slowapi>=0.1.9"
```

2. No database is needed. The limiter keeps state in process memory. Create a file named `rate_api.py` in the next section.

## Safety Requirements

> [!warning+] Only flood your own service
>
> Send bursts exclusively to `127.0.0.1`. Do not run this script against any shared or public host. A burst against a system you do not own is an attack and is outside the scope of this lab.

- Bind servers to loopback.
- Keep burst sizes small, such as 20 requests.
- Use a dummy login route; never real credentials.
- Stop the services after the lab.
- If you test on a VM, take a snapshot first.

## Step-by-Step Procedure

1. Start the vulnerable service on port 8300.
2. Run the burst script against it and record how many requests return 200.
3. Start the secure service on port 8301.
4. Run the same burst and record how many return 200 and how many return 429.
5. Wait for the bucket to refill and send one more request.
6. Change the client identifier and confirm that a different bucket applies.
7. Compare with the `slowapi` version.

## Commands and Code

The vulnerable service has a dummy login route with no limit.

```python
# vulnerable_rate.py - no throttling at all
from fastapi import FastAPI

app = FastAPI()

@app.post("/login")
def login(username: str, password: str):
    # Dummy comparison only. Never compare real passwords this way.
    if username == "alice" and password == "dummy-password":
        return {"ok": True}
    return {"ok": False}
```

This route accepts unlimited attempts. An attacker can try many passwords in a loop. The dummy comparison is for demonstration only; real password verification uses a slow hash such as Argon2id, which is covered in [[Password-Hashing]].

The secure service adds a token bucket in middleware.

```python
# secure_rate.py - token bucket limiter in middleware
import time, threading
from fastapi import FastAPI, Request, Response
from fastapi.responses import JSONResponse

app = FastAPI()

CAPACITY = 5          # maximum tokens per client
REFILL_PER_SEC = 0.5  # tokens added each second

class TokenBucket:
    def __init__(self, capacity, rate):
        self.capacity = capacity
        self.rate = rate
        self.tokens = capacity
        self.updated = time.monotonic()
        self.lock = threading.Lock()

    def take(self):
        # Thread lock prevents two simultaneous requests from racing
        with self.lock:
            now = time.monotonic()
            elapsed = now - self.updated
            self.tokens = min(self.capacity, self.tokens + elapsed * self.rate)
            self.updated = now
            if self.tokens >= 1:
                self.tokens -= 1
                return True, self.tokens
            return False, self.tokens

buckets = {}
buckets_lock = threading.Lock()

def bucket_for(key):
    with buckets_lock:
        if key not in buckets:
            buckets[key] = TokenBucket(CAPACITY, REFILL_PER_SEC)
        return buckets[key]

@app.middleware("http")
async def limit_requests(request: Request, call_next):
    # Client identity comes from a header in this local lab
    key = request.headers.get("x-client-id", "anonymous")
    bucket = bucket_for(key)
    allowed, remaining = bucket.take()
    if not allowed:
        # 429 means Too Many Requests
        retry = int((1 - remaining) / REFILL_PER_SEC) + 1
        return JSONResponse(
            status_code=429,
            content={"detail": "Rate limit exceeded"},
            headers={"Retry-After": str(retry), "X-RateLimit-Remaining": "0"},
        )
    response = await call_next(request)
    response.headers["X-RateLimit-Remaining"] = str(int(remaining))
    return response

@app.post("/login")
def login(username: str, password: str):
    if username == "alice" and password == "dummy-password":
        return {"ok": True}
    return {"ok": False}
```

The token bucket starts full with five tokens. Each request consumes one token. Tokens refill at half a token per second, so a sustained rate of one request every two seconds is allowed indefinitely. A burst of more than five requests is denied. The thread lock prevents a race where two requests both see one token. `Retry-After` tells the client how many seconds to wait. The `X-RateLimit-Remaining` header gives the client visibility into its budget.

Start the services.

```bash
uvicorn vulnerable_rate:app --host 127.0.0.1 --port 8300
uvicorn secure_rate:app --host 127.0.0.1 --port 8301
```

Run a burst with `httpx`.

```python
# burst.py - sends a small burst to a local service
import sys, httpx

port = sys.argv[1]
url = f"http://127.0.0.1:{port}/login"
headers = {"X-Client-Id": "lab-client-one"}
counts = {}
for _ in range(12):
    r = httpx.post(url, params={"username": "alice", "password": "wrong"}, headers=headers)
    counts[r.status_code] = counts.get(r.status_code, 0) + 1
print(counts)
```

This script sends twelve login attempts with a wrong dummy password. It counts status codes instead of printing every body. Run `python3 burst.py 8300` and then `python3 burst.py 8301`.

For comparison, here is the same control with a trusted library.

```python
# slowapi_version.py - reference implementation with a maintained library
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

app = FastAPI()
limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

@app.post("/login")
@limiter.limit("5/minute")
def login(request: Request, username: str, password: str):
    return {"ok": username == "alice" and password == "dummy-password"}
```

The decorator applies a limit of five requests per minute per client IP address. `get_remote_address` is the library's helper for reading the caller address. Using a library removes the need to maintain your own counter logic.

## Expected Output

The following output is illustrative.

Against the vulnerable service the burst script prints a single bucket.

```text
{200: 12}
```

Against the secure service it prints two buckets.

```text
{200: 5, 429: 7}
```

The 429 reply includes `Retry-After: 2` or similar, depending on timing. After waiting about two seconds, one more request should return 200 because a token has refilled. Changing `X-Client-Id` to `lab-client-two` resets the budget for the new identifier.

## Technical Explanation

Rate limiting protects availability and slows abuse. Without it, one client can send thousands of requests per second. That can exhaust central processing unit (CPU) time, memory, database connections, or bandwidth. It also makes credential brute force practical, because an attacker can try many guesses quickly.

Three common algorithms exist. A fixed window counts requests in a clock-aligned interval such as one minute. It is simple but allows a burst at the boundary: 100 requests just before the minute ends and 100 just after. A sliding window tracks timestamps and gives a smoother result but needs more memory. A token bucket keeps a bucket of tokens that refills at a fixed rate. A request consumes one token. Bursts up to the bucket capacity are allowed, and the average rate is bounded.

The lab uses a token bucket because it balances burst tolerance with a long-term cap. The capacity is five and the refill rate is half a token per second. After a full burst, the client must wait two seconds per token. The `Retry-After` header converts that wait into a seconds value.

Middleware is a FastAPI feature that wraps every request. Placing the limiter there means no route can accidentally skip it. The alternative, a decorator on each route, is easier to read but easy to forget on a new endpoint. The `slowapi` version shows that pattern for comparison.

A critical limitation appears in the in-memory design. Each process has its own buckets. If you run four uvicorn workers, each has five tokens, so the effective limit is twenty. A shared store such as Redis fixes this by keeping one counter set that every worker reads.

## Security Analysis

The weakness is unrestricted resource consumption, API4:2023. Related web impacts include brute force under A07 Authentication Failures in the OWASP Top 10 2025 and denial of service conditions under A10 Mishandling of Exceptional Conditions when exhaustion causes errors.

The threat actor can be a single user with a script or a distributed set of clients. The prerequisite is network access to the endpoint. The mechanism is repetition. The impact ranges from slow service for everyone to complete account compromise through password guessing.

Detection uses monitoring. Track requests per client, status 429 counts, and latency. A sudden rise in requests from one identifier is a signal. Logs should record the identifier, route, and decision without storing passwords.

Prevention combines several layers. Apply a coarse limit at an API gateway or reverse proxy. Apply a finer limit at the application for sensitive routes such as login and password reset. Add account lockout or exponential backoff for authentication specifically; see [[Account-Lockout-and-Rate-Limiting]]. Use a shared counter store when you run multiple workers.

Limitations: a client identifier taken from a header is spoofable. In production use an authenticated subject or a trusted network address behind a proxy that sets it correctly. IP-based limits also affect users behind a shared network address, so combine them with account-based limits.

Two further design choices deserve attention. First, decide what happens when the limiter store fails. A fail-open design lets requests through if Redis is down, which protects availability but removes the control. A fail-closed design denies requests, which protects the service but can cause an outage. Most teams choose fail-open for general endpoints and fail-closed for sensitive ones such as authentication. State that choice in your design notes.

Second, choose the right identity for the limit. An address-based limit stops a single host. An account-based limit stops one user across several devices. A route-based bucket protects an expensive endpoint separately from cheap reads. Using several dimensions together is common: a broad limit per address and a tighter limit per account on login. The combiner in middleware should be simple and predictable so you can explain why a request was denied.

## Verification

1. Run the burst against port 8300 and confirm no 429 appears.
2. Run the burst against port 8301 and confirm exactly five 200s and seven 429s.
3. Inspect one 429 reply for the `Retry-After` header.

```bash
curl -s -i -X POST "http://127.0.0.1:8301/login?username=alice&password=wrong" \
  -H "X-Client-Id: lab-client-one" | grep -i "retry-after\|HTTP/"
```

4. Assert the behaviour in code.

```python
# verify_rate.py - asserts the limiter denies excess requests
import httpx

url = "http://127.0.0.1:8301/login"
h = {"X-Client-Id": "verify-client"}
codes = [httpx.post(url, params={"username": "a", "password": "b"}, headers=h).status_code for _ in range(8)]
assert codes.count(200) == 5, codes
assert codes.count(429) == 3, codes
r = httpx.post(url, params={"username": "a", "password": "b"}, headers=h)
assert "retry-after" in r.headers
print("All rate-limit assertions passed")
```

Run `python3 verify_rate.py`. The expected line is `All rate-limit assertions passed`. Use a fresh client identifier each run so a previous burst does not drain the bucket.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| All requests return 200 | Wrong port or vulnerable file loaded | Check the uvicorn startup line |
| Every request returns 429 | Bucket drained by an earlier run | Use a new `X-Client-Id` |
| 422 on login | Missing query parameters | Include `username` and `password` |
| `Retry-After` missing | Response built outside middleware | Return the header in the 429 branch |
| Burst counts differ between runs | Timing jitter near refill | Allow a one-request tolerance |

## Cleanup

Stop both uvicorn processes with Ctrl+C. Deactivate the virtual environment. No database files were created. If you installed Redis for the extension, stop it with `redis-cli shutdown` on the local instance only. Restore your VM snapshot if you used one.

## Review Questions

1. Which API Security Top 10 2023 category covers unrestricted resource consumption?
2. Explain the difference between a fixed window and a token bucket.
3. Why does a `Retry-After` header help an honest client?
4. Why do multiple uvicorn workers weaken an in-memory limiter?
5. What is the difference between rate limiting and account lockout?
6. Why is a client identifier from a header spoofable?
7. Name one route that deserves a stricter limit than a normal read endpoint.

## References

- [OWASP API Security Top 10 2023: API4 Unrestricted Resource Consumption](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/) — OWASP. 2023 edition. Accessed 2026-11-26.
- [OWASP Rate Limiting Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Rate_Limiting_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [FastAPI Documentation: Middleware](https://fastapi.tiangolo.com/advanced/middleware/) — FastAPI project. Accessed 2026-11-26.
- [slowapi Documentation](https://slowapi.readthedocs.io/en/latest/) — slowapi project. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics, Status 429](https://www.rfc-editor.org/rfc/rfc9110) — IETF. Accessed 2026-11-26.
- [NIST SP 800-63B: Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST. Accessed 2026-11-26.
- [Redis Documentation: INCR and EXPIRE](https://redis.io/docs/latest/commands/incr/) — Redis. Accessed 2026-11-26.
