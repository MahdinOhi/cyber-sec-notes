---
title: API Resource Limits Lab
aliases:
  - REST Resource Consumption Lab
  - API Payload and Pagination Limits Lab
tags:
  - web-security
  - api-security
  - resource-limits
  - lab
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Resource Limits Lab

> [!info]+ Key idea
>
> Every request costs central processing unit time, memory, storage, and bandwidth. If an API accepts unlimited payloads, unlimited page sizes, and unlimited concurrent work, one caller can exhaust the service. This lab adds explicit caps and proves them with local requests.

Unrestricted Resource Consumption is API4 in the OWASP API Security Top 10 2023. It covers large payloads, unbounded pagination, expensive queries, and unlimited uploads. This lab runs a local service with dummy data and applies limits at several layers. Read [[API-Request-Limits]], [[Pagination-Filtering-Sorting]], and [[API4-2023-Unrestricted-Resource-Consumption]] first.

## Title

API Resource Limits Lab: enforcing payload, pagination, upload, and concurrency limits on a local REST service.

## Objective

You will send oversized requests to a service with no limits, then restart it with caps and observe controlled rejections. You will explain which layer enforces each limit and why several layers are better than one.

## Difficulty

Intermediate. You need basic Python and familiarity with HTTP status codes. No system administration experience is required.

## Learning Outcomes

After this lab you can:

1. List the resource classes an API consumes per request.
2. Explain why status 413 is the correct reply for an oversized body.
3. Enforce a maximum request body size in middleware.
4. Cap pagination arguments inside a handler.
5. Limit upload size and validate file type.
6. Bound concurrency with a semaphore.
7. Describe the role of a reverse proxy and a timeout in resource control.
8. Map the weakness to the correct API Security Top 10 2023 category.

## Prerequisites

- Python 3.11+ with a virtual environment.
- FastAPI, uvicorn, and `httpx`.
- `curl` for manual requests.
- Basic knowledge of HTTP headers such as `Content-Length`.
- A local machine with port 8600 free.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Runs the service and test client |
| FastAPI and uvicorn | Serve endpoints and middleware |
| `httpx` | Sends oversized and paginated requests |
| `curl` | Inspects raw status codes |
| nginx (optional) | Shows proxy-level body limits |
| `asyncio` semaphore | Bounds concurrent work |

`asyncio` is the Python standard library module for asynchronous programming. A semaphore is a counter that allows only a fixed number of tasks to proceed at once.

## Software Versions

- Python 3.11.8 or newer.
- FastAPI 0.110 or newer.
- uvicorn 0.27 or newer.
- httpx 0.27 or newer.
- nginx 1.25 or newer, if you use the optional section.

## Lab Architecture

One local service exposes three endpoints: a search route with pagination, an upload route, and a compute route. In vulnerable mode each endpoint accepts whatever the client sends. In secure mode middleware rejects large bodies, handlers clamp arguments, and a semaphore bounds concurrency.

```mermaid
flowchart TD
  A["Incoming request"] --> B{"Body size check"}
  B -- "too large" --> C["Return 413"]
  B -- "acceptable" --> D{"Argument caps"}
  D -- "invalid" --> E["Return 400"]
  D -- "valid" --> F{"Concurrency slot"}
  F -- "none free" --> G["Return 429"]
  F -- "slot free" --> H["Handler returns data"]
```

The diagram shows three gates. Each gate protects a different resource. Body size protects memory and bandwidth. Argument caps protect database work. The concurrency slot protects central processing unit time.

## Environment Setup

Activate the virtual environment.

```bash
cd ~/websec-lab/rest-api
source .venv/bin/activate
pip install "fastapi>=0.110" "uvicorn>=0.27" "httpx>=0.27"
```

No database is required. The service uses a small in-memory list of dummy records.

## Safety Requirements

> [!warning+] Local load only
>
> Send oversized requests only to `127.0.0.1:8600`. Keep payloads modest, such as a few megabytes. Do not run a load test against any system you do not own.

- Use dummy records and dummy file content.
- Keep concurrency bursts small and bounded.
- Stop the service after the lab.
- Take a VM snapshot first if you use one.

## Step-by-Step Procedure

1. Start the service in vulnerable mode.
2. Request a page with `limit=1000000` and observe that the handler tries to honour it.
3. Post a body of about two megabytes and observe that it is accepted.
4. Start several concurrent compute requests and observe that all run at once.
5. Restart in secure mode.
6. Repeat the same three tests and record the rejections.
7. Inspect which header or status code communicates each limit.
8. Optionally add an nginx proxy limit and compare.

## Commands and Code

The service file with both modes follows.

```python
# resource_api.py - local service with switchable resource limits
import asyncio
from fastapi import FastAPI, Request, UploadFile, File
from fastapi.responses import JSONResponse

MODE = "vulnerable"  # change to "secure"
MAX_BODY = 1_000_000      # one megabyte
MAX_PAGE = 50
MAX_WORKERS = 2

app = FastAPI()
slots = asyncio.Semaphore(MAX_WORKERS)
DUMMY = [{"id": i, "name": f"dummy-{i}"} for i in range(200)]

@app.middleware("http")
async def body_limit(request: Request, call_next):
    if MODE == "secure":
        declared = int(request.headers.get("content-length", "0"))
        if declared > MAX_BODY:
            # 413 means Payload Too Large
            return JSONResponse(
                status_code=413,
                content={"detail": "Request body too large"},
            )
    return await call_next(request)

@app.get("/search")
async def search(limit: int = 10):
    if MODE == "secure" and (limit < 1 or limit > MAX_PAGE):
        return JSONResponse(
            status_code=400,
            content={"detail": f"limit must be between 1 and {MAX_PAGE}"},
        )
    return {"items": DUMMY[:limit]}

@app.post("/upload")
async def upload(file: UploadFile = File(...)):
    data = await file.read()
    if MODE == "secure":
        if len(data) > MAX_BODY:
            return JSONResponse(status_code=413, content={"detail": "File too large"})
        if file.content_type not in ("text/plain", "application/json"):
            return JSONResponse(status_code=400, content={"detail": "Unsupported type"})
    return {"bytes": len(data), "type": file.content_type}

@app.get("/compute")
async def compute():
    if MODE == "secure":
        if not slots.locked() and slots._value <= 0:
            return JSONResponse(status_code=429, content={"detail": "Busy"})
        async with slots:
            await asyncio.sleep(0.2)
            return {"ok": True}
    await asyncio.sleep(0.2)
    return {"ok": True}
```

The middleware checks `Content-Length`, a header that states the body size in bytes. A client can lie about this header, so the upload handler also checks the actual bytes read. That is defence in depth. The search handler clamps the page size. The compute route uses a semaphore so only two requests run their simulated work at once.

> [!note]+ Implementation note
>
> The semaphore check in this teaching example uses a private attribute for clarity. Production code should acquire the semaphore with a short timeout instead of inspecting internals. The pattern shown here is not a library recommendation.

Start the service.

```bash
uvicorn resource_api:app --host 127.0.0.1 --port 8600
```

Send an oversized pagination request.

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  "http://127.0.0.1:8600/search?limit=1000000"
```

Create a large dummy body and upload it.

```bash
python3 -c 'open("big.txt","w").write("x"*2000000)'
curl -s -o /dev/null -w "%{http_code}\n" \
  -F "file=@big.txt;type=text/plain" \
  http://127.0.0.1:8600/upload
```

The `-F` flag builds a multipart form upload. The `type` parameter sets the declared media type.

Send concurrent requests with `httpx`.

```python
# concurrent.py - small bounded burst to the local service
import asyncio, httpx

async def one(client):
    r = await client.get("http://127.0.0.1:8600/compute")
    return r.status_code

async def main():
    async with httpx.AsyncClient() as client:
        codes = await asyncio.gather(*(one(client) for _ in range(6)))
        print(codes)

asyncio.run(main())
```

## Expected Output

The following output is illustrative.

In vulnerable mode the pagination request returns status 200 with up to 200 dummy records. The upload returns status 200 with a byte count near two million. The concurrent burst prints six entries of 200.

```text
[200, 200, 200, 200, 200, 200]
```

In secure mode the pagination request returns status 400, the upload returns status 413, and the concurrency burst includes 429 replies.

```text
[200, 200, 429, 429, 429, 429]
```

The exact mix depends on timing. The important observation is that some requests are denied instead of all being accepted.

## Technical Explanation

Resource consumption is a security concern because availability is part of security. An API that accepts any input can be forced to spend unbounded effort. The four resources at risk are central processing unit time, memory, storage, and bandwidth.

Request body limits protect memory and bandwidth. The `Content-Length` header lets the server reject a body early, before reading it. Because a client can omit or falsify the header, the handler must also count bytes after reading. A reverse proxy can add a third layer with a directive such as `client_max_body_size` in nginx, which rejects the request before it reaches the application.

Pagination caps protect database and serialization work. A single request that returns a million records can exhaust memory on both server and client. A cap such as fifty items per page bounds the work. Clients that need more data should follow links across pages. This is covered in [[Pagination-Filtering-Sorting]].

Upload limits protect storage. A cap on bytes must be paired with a check of the media type. In this lab the dummy upload accepts only plain text and JSON. A real service should also store uploads outside the web root, scan them, and rename them, as described in the file handling notes of the Common Vulnerabilities chapter.

Concurrency limits protect central processing unit time. Even a cheap handler becomes expensive when thousands run at once. A semaphore grants a limited number of slots. Requests that cannot get a slot are rejected quickly with 429. This is distinct from rate limiting: a rate limit controls how many requests arrive over time, while a concurrency cap controls how many run at the same instant.

Timeouts are another layer. A handler that waits on a slow downstream service can hold a worker indefinitely. Setting a request timeout releases the worker after a fixed period. The proxy and the application should both have timeouts.

## Security Analysis

The weakness maps to API4 Unrestricted Resource Consumption in the OWASP API Security Top 10 2023. If exhaustion produces raw errors or stack traces, A10 Mishandling of Exceptional Conditions in the OWASP Top 10 2025 also applies.

The threat actor can be one client or a distributed set of clients. The prerequisite is only network access. The mechanism is sending requests that are larger, broader, or more concurrent than the service can sustain. The impact is degraded service for honest users, increased cost, and sometimes a full outage.

Detection uses metrics. Track request size distributions, page sizes, active concurrent requests, and latency percentiles. A rising tail in latency often precedes exhaustion. Log rejected requests with their identifier so you can distinguish an attack from a misconfigured client.

Prevention is layered. Set body limits at the proxy and in the application. Cap pagination and validate the argument type. Limit upload size and type. Bound concurrency. Add timeouts. Combine these with the request rate limits from [[API-Rate-Limiting-Lab]] and the query controls from [[GraphQL-Security-Lab]].

Limitations: this lab uses a small in-memory list, so the performance effects are mild. It does not cover streaming bodies that arrive slowly, nor compression bombs where a small compressed body expands hugely. Both need dedicated controls in production.

Slow bodies deserve a closer look because the `Content-Length` check can be bypassed with chunked transfer encoding. In chunked encoding the sender streams pieces of a body without declaring a total size. A server that only trusts the header sees zero bytes and may accept an endless stream. A robust proxy enforces a maximum buffered body size and a read timeout, so a client that dribbles bytes cannot hold a connection open forever. FastAPI and uvicorn provide some protection by default, but you should confirm the behaviour of the exact stack you deploy.

Compression bombs are the opposite case. A small compressed file can expand to gigabytes when decompressed. A limit on the compressed size does not bound the expanded size. Defences include counting bytes during decompression, capping the decompression ratio, and refusing nested archives. File upload handling in the Common Vulnerabilities chapter covers this class in more detail.

Another resource that is easy to forget is response size. A cap on returned records helps, but a single record can contain a very large text field. Apply limits to both the number of items and the total serialized size. Scanning a response before sending it is expensive, so many teams rely on schema design and database column limits instead.

Finally, record the limits you chose in an API contract. Clients behave better when they know the maximum page size and the maximum upload size. Return the limits in error messages, as this lab does, and document them in the OpenAPI specification described in the API Security chapter. Clear limits reduce accidental abuse by honest clients as much as deliberate abuse by attackers.

## Verification

Use assertions in secure mode.

```python
# verify_limits.py - confirms the resource caps hold
import httpx

base = "http://127.0.0.1:8600"

big_page = httpx.get(f"{base}/search", params={"limit": 1000000})
assert big_page.status_code == 400

big_body = httpx.post(
    f"{base}/upload",
    files={"file": ("big.txt", b"x" * 2_000_000, "text/plain")},
)
assert big_body.status_code in (413, 400)

normal = httpx.get(f"{base}/search", params={"limit": 5})
assert normal.status_code == 200
assert len(normal.json()["items"]) == 5
print("All resource-limit assertions passed")
```

Run `python3 verify_limits.py`. The expected line is `All resource-limit assertions passed`. Note that multipart uploads may be rejected by proxy-level limits with a different status, so the assertion accepts either 413 or 400.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Upload always 413 | `MAX_BODY` too small for multipart overhead | Raise it slightly for the lab |
| Pagination still returns many rows | Service still in vulnerable mode | Restart after changing `MODE` |
| Concurrency all 200 | Burst too small or timing | Increase to ten requests |
| 422 on search | `limit` not an integer | Pass a numeric query value |
| Semaphore error | Private attribute changed in Python version | Use an acquire-with-timeout pattern |

## Cleanup

Stop uvicorn with Ctrl+C. Deactivate the virtual environment. Remove the large dummy file.

```bash
rm -f big.txt
```

On Windows use `del big.txt`. If you started nginx for the optional test, stop it with `nginx -s stop` on your local instance. Restore your VM snapshot if you used one.

## Review Questions

1. Which API Security Top 10 2023 category covers resource consumption?
2. Why check both `Content-Length` and the bytes actually read?
3. Why is a pagination cap a security control?
4. How does a concurrency cap differ from a rate limit?
5. What role does a proxy play in enforcing body limits?
6. Why add a timeout on downstream calls?
7. Name one resource risk this lab does not cover.

## References

- [OWASP API Security Top 10 2023: API4 Unrestricted Resource Consumption](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/) — OWASP. 2023 edition. Accessed 2026-11-26.
- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html) — OWASP Cheat Sheet Series. Accessed 2026-11-26.
- [FastAPI Documentation: Request Body and Upload Files](https://fastapi.tiangolo.com/tutorial/request-files/) — FastAPI project. Accessed 2026-11-26.
- [nginx Documentation: client_max_body_size](https://nginx.org/en/docs/http/ngx_http_core_module.html#client_max_body_size) — nginx. Accessed 2026-11-26.
- [Python asyncio Documentation: Semaphore](https://docs.python.org/3/library/asyncio-sync.html#asyncio.Semaphore) — Python Software Foundation. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics, Status 413](https://www.rfc-editor.org/rfc/rfc9110) — IETF. Accessed 2026-11-26.
