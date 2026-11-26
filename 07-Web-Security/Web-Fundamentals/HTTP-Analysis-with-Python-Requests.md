---
title: HTTP Analysis with Python Requests
aliases:
  - Python requests HTTP Analysis
  - Requests Library for HTTP
tags:
  - web-security
  - web-fundamentals
  - tool
type: tool
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HTTP Analysis with Python Requests

> [!info]+ Key idea
>
> The Python requests library provides a simple interface for sending HTTP requests and inspecting responses. It handles connections, cookies, redirects, and decompression automatically. That convenience hides details, so security analysis requires deliberate use of timeouts, certificate verification, safe URL handling, and explicit response checks.

## Tool Overview

requests is a third-party Python library for HTTP. It is built on the trusted urllib3 library. It supports methods, headers, query parameters, request bodies, cookies, sessions, redirects, proxies, and Transport Layer Security (TLS) verification. It is widely used in scripts, tests, and lab tools. See [[HTTP-Analysis-with-curl]] for the command-line counterpart.

> [!note]+ requests and HTTP versions
>
> requests uses HTTP/1.1. It does not support HTTP/2 or HTTP/3. Use httpx with the h2 extra or curl for those versions. Do not assume a requests test covers all protocol versions. See [[HTTP-2]] and [[HTTP-3]].

## Installation and Requirements

Install with `python -m pip install requests`. Python 3.11 or later is recommended. Import with `import requests`. No system-wide privileges are needed. Run all examples against localhost or an authorized lab service.

## Basic Request and Response

```python
import requests

r = requests.get("http://127.0.0.1:8000/", timeout=5)
print("Status:", r.status_code)
print("Headers:", dict(r.headers))
print("Body:", r.text[:200])
```

Purpose: `requests.get` sends a GET request. The `timeout` value sets a maximum wait in seconds and prevents indefinite stalls. `r.status_code` is the numeric result, `r.headers` is a dictionary-like object of response headers, and `r.text` is the decoded body.

Prerequisites: Python 3.11, requests, and a local server on port 8000.

Expected output is illustrative: `Status: 200`, a header dictionary, and the first part of a page.

Security implications: an unbounded wait can hang automation. Always set a timeout. Do not print full bodies that may contain secrets.

Common errors: `ConnectionError` means no service is listening. `ReadTimeout` means the server did not respond in time.

Verification: compare the status and headers with `curl -i`.

## Query Parameters and Bodies

```python
import requests

params = {"page": 1, "lang": "en"}
data = {"name": "lab item", "price": 5}

r = requests.post(
    "http://127.0.0.1:8000/items",
    params=params,
    data=data,
    timeout=5,
)
print("URL:", r.url)
print("Status:", r.status_code)
```

Purpose: `params` builds the query string, and `data` sends a form-encoded body. requests sets the correct `Content-Type` for the body. `r.url` shows the final URL after any redirects. See [[HTTP-Request-Structure]].

Prerequisites: Python 3.11, requests, and a local endpoint accepting POST.

Expected output is illustrative: `URL: http://127.0.0.1:8000/items?page=1&lang=en` and `Status: 201`.

Security implications: never place secrets in query strings, because URLs appear in logs and browser history. Use headers or bodies for sensitive values.

Common errors: a 415 status means the server rejects the content type. Use `json=` for JSON bodies.

Verification: capture the request in a lab proxy and inspect the query and body.

## JSON and Headers

```python
import requests

payload = {"name": "lab item", "price": 5}
headers = {
    "Accept": "application/json",
    "X-Lab-Token": "demo-token",
}

r = requests.post(
    "http://127.0.0.1:8000/api/items",
    json=payload,
    headers=headers,
    timeout=5,
)
print(r.status_code, r.json())
```

Purpose: the `json` argument serializes the dictionary and sets `Content-Type: application/json`. `r.json()` parses the response body as JSON and raises an error if it is invalid. See [[MIME-Types-and-Character-Encoding]].

Prerequisites: Python 3.11, requests, and a local JSON API.

Expected output is illustrative: `201` and a JSON object with an identifier.

Security implications: treat response data as untrusted. Validate its shape before using it. Do not echo JSON values into HTML without encoding.

Common errors: a `JSONDecodeError` means the response was not JSON. Check the Content-Type.

Verification: compare with `curl -H "Content-Type: application/json" -d ...`.

## Sessions and Cookies

```python
import requests

with requests.Session() as s:
    s.headers.update({"X-Lab-Token": "demo-token"})
    login = s.post(
        "http://127.0.0.1:8000/login",
        data={"user": "lab", "password": "lab-password"},
        timeout=5,
    )
    print("Login:", login.status_code)
    print("Cookies:", dict(s.cookies))
    page = s.get("http://127.0.0.1:8000/account", timeout=5)
    print("Account:", page.status_code)
```

Purpose: a `Session` reuses connections and stores cookies. `s.headers.update` applies a header to every request in the session. See [[Cookies-and-Sessions-HTTP]].

Prerequisites: Python 3.11, requests, and a local login route.

Expected output is illustrative: `Login: 200`, a cookie dictionary, and `Account: 200`.

Security implications: a session holds identity state. Do not share one session across unrelated users in a server process. Verify that the application rotates the session identifier on login.

Common errors: a 401 on the account route means cookies were not stored or were invalid.

Verification: print the cookie value before and after login to check rotation.

## Redirects

```python
import requests

r = requests.get("http://127.0.0.1:8000/old", timeout=5)
print("Final:", r.status_code, r.url)
for hop in r.history:
    print("Hop:", hop.status_code, "->", hop.headers.get("Location"))

raw = requests.get(
    "http://127.0.0.1:8000/old",
    allow_redirects=False,
    timeout=5,
)
print("First status:", raw.status_code)
```

Purpose: requests follows redirects by default and records earlier responses in `r.history`. Setting `allow_redirects=False` shows the first response. See [[HTTP-Redirects]].

Prerequisites: Python 3.11, requests, and a local redirect route.

Expected output is illustrative: `Final: 200`, `Hop: 302 -> /new`, `First status: 302`.

Security implications: check every hop for HTTPS and validate targets in your applications. A script that forwards Authorization headers across origins can leak tokens.

Verification: set a crafted redirect target in your own server and confirm the application rejects it.

## TLS Verification and Errors

```python
import requests

try:
    r = requests.get("https://www.example.com/", timeout=10, verify=True)
    print("Status:", r.status_code)
except requests.exceptions.SSLError as exc:
    print("TLS validation failed:", exc)
```

Purpose: `verify=True` validates the certificate chain and hostname. It is the default, but stating it makes intent clear. See [[TCP-and-TLS-Connection]] and [[Certificate-Validation]].

Prerequisites: Python 3.11, requests, and network access.

Expected output is illustrative: `Status: 200` or an explicit error message.

Security implications: never set `verify=False` in production. It disables authentication and enables man-in-the-middle attacks. For a private certificate authority, pass the path to your CA bundle instead.

Common errors: an SSLError with hostname mismatch means the certificate does not cover the URL host.

Verification: point the script at a local TLS service with a self-signed certificate and confirm that verification fails by default.

## Proxies

```python
import requests

proxies = {
    "http": "http://127.0.0.1:8888",
    "https": "http://127.0.0.1:8888",
}
r = requests.get(
    "http://127.0.0.1:8000/whoami",
    proxies=proxies,
    timeout=5,
)
print("Status:", r.status_code, "Body:", r.text[:120])
```

Purpose: the `proxies` dictionary maps schemes to proxy addresses. The request goes through the local proxy. See [[HTTP-Proxy-Behavior]] and [[Forward-Proxies]].

Prerequisites: Python 3.11, requests, and a lab proxy on port 8888.

Expected output is illustrative: `Status: 200` and a body showing headers the backend received.

Security implications: proxy settings can come from environment variables. An attacker who controls the environment may redirect traffic to their own proxy. Set explicit values in sensitive automation.

Verification: compare requests with and without the `proxies` argument.

## Security Analysis

requests is safe when used carefully, but common mistakes create risk.

Threats and root causes:

- Disabled verification. `verify=False` removes server authentication.
- Missing timeouts. A slow or malicious server can stall a script indefinitely.
- Server-side request forgery. A script that fetches a URL supplied by a user can be pointed at internal services or metadata endpoints. See the SSRF notes in the Common Vulnerabilities chapter.
- Credential leakage. Tokens placed in URLs, logs, or printed responses can be exposed.
- Redirect token leakage. An Authorization header may be forwarded to a different origin when a redirect is followed.
- Unvalidated response parsing. Calling `r.json()` or rendering `r.text` without validation can propagate malicious content.
- Oversized responses. Downloading an unbounded body can exhaust memory.
- Insecure configuration from environment. Proxy and certificate settings may be inherited unexpectedly.

Prevention and mitigation include strict URL allowlists, always-on verification, explicit timeouts, response size limits, careful logging, and treating all response data as untrusted.

> [!important]+ User-controlled URLs are dangerous in server code
>
> A function that fetches any URL supplied by a request can reach internal networks. Validate the scheme, host, and resolved address before connecting.

## Vulnerable and Safe Examples

```python
import requests
from flask import Flask, request

app = Flask(__name__)

@app.get("/fetch-unsafe")
def fetch_unsafe():
    url = request.args.get("url", "")
    return requests.get(url, timeout=5).text

ALLOWED_HOSTS = {"127.0.0.1:9001"}

@app.get("/fetch-safe")
def fetch_safe():
    url = request.args.get("url", "")
    parsed = urlparse(url)
    if parsed.scheme != "http" or parsed.netloc not in ALLOWED_HOSTS:
        return {"error": "target not allowed"}, 400
    r = requests.get(url, timeout=5)
    return {"body": r.text[:1000]}
```

Purpose: the unsafe route fetches any URL, which is an SSRF flaw. The safe route allows only HTTP to a fixed host from an allowlist and caps the returned body size. Import `urlparse` from `urllib.parse` in real code.

Prerequisites: Flask, requests, and a local service on port 9001 for the allowed target.

Expected output is illustrative: the unsafe route can reach internal paths; the safe route returns 400 for unexpected targets.

Security implications: allowlists must also handle DNS rebinding and redirects. Disable redirects and validate each hop in high-risk code.

Verification: try an internal address against both routes on your own lab and confirm the safe route rejects it.

## Verification Checklist

1. Confirm the target is localhost or an authorized lab.
2. Set a timeout on every request.
3. Keep certificate verification enabled.
4. Inspect status codes, headers, and redirects.
5. Validate all response data before use.
6. Check that cookies carry protective attributes.
7. Confirm no secrets appear in URLs or logs.
8. Remove captured files and cookies after the lab.

## Common Errors

- `MissingSchema`: the URL lacks http or https.
- `ProxyError`: the proxy is unreachable or refused the request.
- `SSLError`: certificate validation failed.
- `JSONDecodeError`: the response body was not valid JSON.
- `TooManyRedirects`: a redirect loop exists. Check the server.
- `ChunkedEncodingError`: the response body framing was malformed. See [[Chunked-Transfer-Encoding]].

## Limitations

requests does not support HTTP/2 or HTTP/3, does not render pages, and does not execute JavaScript. It does not expose raw socket bytes, so parser-level tests need a lower-level tool. Its automatic redirect and decompression behavior hides details that matter in side-channel analysis. Use curl or a raw socket when those details matter.

## Common Misconceptions

- Misconception: requests verifies certificates by default. Correction: it does, but many examples online disable it.
- Misconception: requests tests all HTTP versions. Correction: it uses HTTP/1.1 only.
- Misconception: a Session is thread-safe. Correction: sharing one across threads can mix cookies and state.
- Misconception: r.text is always correct. Correction: encoding detection can be wrong. Set `r.encoding` explicitly when needed.

## Worked Scenario: Building a Safe Reusable Test Client

A team writes a small test client in Python for a lab API. The engineer reviews the design before accepting it into the test suite.

The first rule is a single configured Session factory. Every request uses a timeout. Every request keeps certificate verification enabled. The engineer wraps calls in a helper so no test can forget these settings. A test that disables verification for convenience is rejected in review.

The second rule is URL control. The helper accepts only relative paths and combines them with a fixed base address. A test that needs a full URL must pass an allowlisted host. This prevents a lab test from accidentally targeting an external system and models the SSRF defense that server code should use.

The third rule is response validation. The helper checks the status code against an expected value and parses JSON only when the Content-Type indicates JSON. It caps the response size by reading a stream and stopping at a limit. A test never renders a response body as HTML or logs it in full.

The fourth rule is credential handling. Tokens are read from a protected environment variable at runtime, sent in headers, and never printed. Redirects are disabled when a token is present, and a test that needs to follow redirects checks each hop for an origin change before proceeding.

The fifth rule is cookie behavior. Each simulated user gets its own Session, so cookies cannot leak between test cases. The helper prints cookie attributes after login so tests can assert that Secure, HttpOnly, and SameSite are present.

The sixth rule is evidence. Each test records the method, path, status, and a short description of what was verified. Failures include the response headers but not secrets.

The engineer then adds three security tests to the suite: a request without a token must be rejected, a request for another user's object must be rejected, and a crafted redirect target must be rejected. These tests run on every build. The scenario shows that requests is easy to use but also easy to misuse. A shared helper that enforces safe defaults turns convenience into a consistent security control.

## When to Use a Lower-Level Tool

requests hides details on purpose. That is helpful for application code and a limitation for protocol study. Use a lower-level tool when the question concerns exact bytes, framing, or version negotiation. A raw socket in Python reveals line endings and lets you send malformed messages. curl with verbose mode shows connection setup and ALPN. nghttp displays HTTP/2 frames. These tools answer questions that requests cannot.

A practical workflow combines them. Use curl first to inspect a response quickly. Use requests when building a repeatable test with sessions, cookies, and assertions. Use a raw socket or frame-level tool when a defect appears to depend on framing or version behavior. If the same endpoint behaves differently in two tools, the difference is usually in what the client sends automatically. Compare the captured request lines before blaming the server.

Another limitation is concurrency. requests is synchronous. A script that needs many parallel requests should use a thread pool or an asynchronous library, but concurrency introduces rate limits and shared state. Each thread should have its own Session if cookies are involved. Token values should be immutable. Results should be collected with the request that produced them, so evidence remains attributable.

Error handling deserves attention in any script. Catch specific exceptions rather than a broad generic error, and record the exception type. A Timeout, a TLS error, and a connection refusal indicate different conditions and require different responses. Do not retry unsafe requests blindly. An idempotency key or a check for existing state prevents duplicate actions.

Finally, treat scripts as code that needs review. A test script that disables verification or prints secrets can become a liability. Keep it in version control with clear documentation, and run it only against allowlisted lab hosts. The same discipline applied to application code should apply to the tools used to test it.

## Summary

Python requests simplifies HTTP work while still exposing status codes, headers, cookies, redirects, proxies, and TLS behavior. Safe use means always setting timeouts, keeping verification enabled, controlling redirects, validating URLs and responses, and avoiding secrets in URLs or logs. For version-specific and parser-level testing, pair requests with curl. This completes the HTTP Protocol Internals group.

## References

- [Requests documentation](https://requests.readthedocs.io/en/latest/) — Kenneth Reitz and contributors. Accessed 2026-11-26.
- [urllib3 documentation](https://urllib3.readthedocs.io/en/latest/) — urllib3 contributors. Accessed 2026-11-26.
- [Python documentation: urllib.parse](https://docs.python.org/3/library/urllib.parse.html) — Python Software Foundation. Accessed 2026-11-26.
- [HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — RFC 9110 — RFC Editor. Accessed 2026-11-26.
- [OWASP Server-Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
- [MDN Web Docs: HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP) — Mozilla. Accessed 2026-11-26.
