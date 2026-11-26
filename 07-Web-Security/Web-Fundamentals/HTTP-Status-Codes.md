---
title: HTTP Status Codes
aliases:
  - HTTP Status
  - Response Codes
tags:
  - web-security
  - web-fundamentals
  - http
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HTTP Status Codes

> [!info]+ Key idea
>
> An HTTP status code is a three-digit number that tells the client the result of a request. Codes are grouped into five classes covering informational, success, redirection, client error, and server error outcomes. Clients and attackers both react to these codes, so incorrect or inconsistent status handling can reveal data, break caching, or weaken access control.

## What Status Codes Are

The status code appears in the first line of an HTTP response. RFC 9110 defines the codes and their meanings. The accompanying reason phrase, such as `Not Found`, is advisory and may be translated or omitted. Clients must rely on the number. See [[HTTP-Response-Structure]].

```http
HTTP/1.1 404 Not Found
Content-Type: text/html; charset=utf-8
Content-Length: 42
```

This illustrative response says the requested resource was not found. The exact body may vary.

> [!note]+ Classes
>
> The first digit names the class: 1 for informational, 2 for success, 3 for redirection, 4 for client error, and 5 for server error. The last two digits identify a specific outcome within the class.

## The Five Classes

| Class | Range | Meaning |
|---|---|---|
| Informational | 100 to 199 | Request received, continue processing |
| Success | 200 to 299 | Request completed successfully |
| Redirection | 300 to 399 | Further action is needed to complete the request |
| Client error | 400 to 499 | The request was bad or cannot be fulfilled |
| Server error | 500 to 599 | The server failed while processing |

```mermaid
flowchart TD
    A["Request received"] --> B{"Headers complete?"}
    B -->|No| C["100 Continue or wait"]
    B -->|Yes| D{"Processing succeeded?"}
    D -->|Yes| E["200 or 201 or 204"]
    D -->|Needs another URL| F["301 or 302 or 307 or 308"]
    D -->|Client mistake| G["400 to 499"]
    D -->|Server failure| H["500 to 599"]
```

## Important Codes

### Informational

- 100 Continue tells the client to send the body after `Expect: 100-continue`.
- 101 Switching Protocols confirms a protocol upgrade, such as a WebSocket handshake.
- 103 Early Hints lets the server send resource hints before the final response.

### Success

- 200 OK is the general success code.
- 201 Created means a new resource was created, usually with a `Location` header.
- 202 Accepted means the request was accepted for processing but not completed. This is common for background jobs.
- 204 No Content means success with no body.
- 206 Partial Content is returned for a range request. See [[Range-Requests]].

### Redirection

- 301 Moved Permanently indicates a lasting move. Clients and search engines update their records.
- 302 Found indicates a temporary move. Historically, many clients changed POST to GET when following it.
- 303 See Other explicitly tells the client to use GET for the new target. It is common after form submissions.
- 304 Not Modified means the cached copy is still valid. It has no body. See [[HTTP-Caching-and-Conditional-Requests]].
- 307 Temporary Redirect preserves the method and body when following.
- 308 Permanent Redirect preserves the method and body for a lasting move.

### Client Errors

- 400 Bad Request means the request could not be understood.
- 401 Unauthorized means authentication is required or failed. It includes a `WWW-Authenticate` header.
- 403 Forbidden means the server understood the request but refuses it. Authentication may be valid but insufficient.
- 404 Not Found means the resource does not exist or is hidden.
- 405 Method Not Allowed means the method is not supported for that resource. An `Allow` header lists valid methods.
- 409 Conflict means the request conflicts with current state.
- 410 Gone means the resource was intentionally removed and will not return.
- 413 Content Too Large means the body exceeds a server limit.
- 415 Unsupported Media Type means the `Content-Type` is not accepted.
- 422 Unprocessable Content means the syntax was correct but the content failed validation.
- 429 Too Many Requests means the client exceeded a rate limit. A `Retry-After` header may give a wait time.
- 431 Request Header Fields Too Large means the headers exceeded a limit.

### Server Errors

- 500 Internal Server Error is a general server failure.
- 501 Not Implemented means the method or feature is not supported.
- 502 Bad Gateway means an upstream server returned an invalid response, often seen at proxies.
- 503 Service Unavailable means the server is temporarily unable to handle requests.
- 504 Gateway Timeout means an upstream server did not respond in time.
- 511 Network Authentication Required indicates that a network gateway requires login, often in captive portals.

## Security Analysis

Status codes affect both security decisions and attacker behavior.

Threats and root causes:

- Information disclosure through status differences. If a login endpoint returns 404 for unknown users and 401 for known users, an attacker can enumerate accounts. Password reset flows with different codes or timing have the same flaw.
- Verbose error bodies. A 500 response may include a stack trace, framework version, database query, or file path. This gives attackers a map of the system.
- Open redirects. A 302 or 303 response with an unvalidated `Location` value can send users to an attacker-controlled site. See [[HTTP-Redirects]].
- Method change on redirect. Some clients change POST to GET when following 301, 302, or 303. If a security check assumes the method stays the same, a redirect can bypass it. Use 307 or 308 when preserving the method matters.
- Cache confusion. A 304 response tells a client to reuse a cached body. If cache keys are wrong, a user may receive another user's data.
- Rate limit bypass. A 429 response that lacks consistent enforcement across servers allows an attacker to spread requests.
- Upgrade abuse. A 101 response can switch protocols. If origin checks are weak, an attacker may use an upgrade to bypass filters.
- Custom codes. Applications that invent codes outside the registered ranges may confuse clients and proxies.

Prerequisites for enumeration are modest: the attacker needs to compare responses. For verbose errors, only a triggering request is needed.

Impact includes account discovery, data disclosure, phishing, and access control bypass.

Detection includes comparing response codes and timing across known and unknown identifiers, scanning error pages for stack traces, and testing redirects with different methods.

Prevention and mitigation:

- Return the same status and similar timing for unknown and known users in authentication flows.
- Replace error details with generic messages in production and log details server-side.
- Validate all redirect targets against an allowlist.
- Choose 307 or 308 when the method must be preserved.
- Set correct cache headers, especially `no-store` on personalized responses.
- Apply rate limits consistently across all instances.
- Restrict protocol upgrades and validate WebSocket origins.
- Use registered status codes only.

> [!important]+ Errors are part of the attack surface
>
> A carefully chosen error response can reveal as much as a successful response. Treat error handling as a security feature. See [[Logging-and-Error-Handling-Web]].

Limitations include client behavior. Browsers and libraries treat some codes differently, especially when following redirects. Test with the clients your users actually employ.

## Practical Examples

These examples use localhost and a public read-only query.

### Example 1: Printing only the status code with curl

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8000/
```

Purpose: the `-w` flag writes a formatted string after the request. `%{http_code}` prints the numeric status. `-o /dev/null` discards the body.

Prerequisites: curl and a local server.

Expected output is illustrative: `200` for a working page.

Security implications: attackers automate this to map endpoints. Defenders should ensure status codes do not leak sensitive distinctions.

Common errors: `000` means no response was received. Check connectivity.

Verification: request a missing path and confirm `404`.

### Example 2: Handling statuses with requests

```python
import requests

for path in ("/", "/missing", "/admin"):
    r = requests.get(f"http://127.0.0.1:8000{path}", timeout=5, allow_redirects=False)
    print(path, r.status_code, len(r.content))
```

Purpose: the script prints the status and body length for several paths. Comparing codes and lengths can reveal inconsistent error handling.

Prerequisites: Python 3.11, requests, and a local server.

Expected output is illustrative: `/ 200`, `/missing 404`, `/admin 403`.

Security implications: if `/admin` returns 404 for one user and 403 for another, that difference can reveal permission information. Decide deliberately what to expose.

Common errors: a `ConnectionError` means the server is down.

Verification: add `r.raise_for_status()` and confirm it raises only for 4xx and 5xx codes.

### Example 3: Inspecting a redirect chain

```bash
curl -s -o /dev/null -w '%{http_code} -> %{redirect_url}\n' \
  http://127.0.0.1:8000/old-page
```

Purpose: `%{redirect_url}` prints the target of a redirect without following it. This lets you inspect whether the target is safe.

Prerequisites: curl and a local server with a redirect route.

Expected output is illustrative: `302 -> http://127.0.0.1:8000/new-page`.

Security implications: if the target is built from a query parameter without validation, the endpoint is an open redirect. Validate targets.

Verification: add a crafted target parameter to your own test server and confirm the application rejects it.

## Advanced Topics

421 Misdirected Request tells a client that the request was sent to a server that cannot produce a response for that origin. It matters when TLS and origin routing use different configurations. 451 Unavailable For Legal Reasons indicates a resource blocked for legal reasons. These codes are less common but defined by the specification.

Status codes interact with caching. A 200 response can be cached under rules from `Cache-Control`. A 404 can also be cached, which means a page that later appears may remain missing for users. Security teams sometimes prefer a short cache time on negative responses.

Error codes also drive alerting. A spike in 401 responses may indicate a password spraying attempt. A spike in 500 responses may indicate an outage or an attack that triggers errors. Rate-limit decisions depend on 429 responses. Good logging records the code, the path, and the user.

Trade-offs include user experience versus information leakage. A precise error helps users but may help attackers. Choose the level of detail based on the audience and log full details internally.

## Common Misconceptions

- Misconception: 401 means the user is forbidden. Correction: 401 means authentication is required or failed; 403 means refusal despite a valid identity.
- Misconception: 302 always preserves the method. Correction: many clients change POST to GET. Use 307 or 308 when preservation matters.
- Misconception: 304 contains a cached body. Correction: it has no body; the client reuses its stored copy.
- Misconception: custom status codes are safe because clients ignore them. Correction: intermediate systems may behave unpredictably.

## Worked Scenario: Finding Information Leaks in Error Behavior

A tester examines the login and password reset flows of a lab application. The first test submits a username that does not exist and one that exists with a wrong password. The responses differ: unknown users return 404 while known users return 401. The timing also differs because the unknown path skips a password check. Both differences allow account enumeration. The team changes both flows to return the same generic status and to perform a comparable amount of work, such as verifying a dummy hash for unknown users.

The second test examines the 500 response. A deliberately malformed request produces a body containing a stack trace. The team replaces it with a generic page and writes details to a server log with a correlation identifier. The tester confirms that no framework name, file path, or query appears in the response.

The third test checks redirects after login. The response is a 302 to a path built from a query parameter. The tester supplies an external address and observes that the client is sent off origin. The team validates targets against a list of relative paths.

The fourth test checks rate limiting. After several failed attempts, the server returns 429 with a Retry-After header. The tester sends the same number of attempts to a second application instance and finds no limit, because each instance tracks counters locally. The team moves rate-limit state to a shared store so enforcement is consistent.

The fifth test checks cache behavior. A 404 response carries a long cache lifetime, so a resource that later appears remains missing for users. The team shortens negative caching and verifies with a conditional request.

The tester produces a table with each scenario, the observed code, the expected code, and the fix. This table becomes a regression suite. When a framework upgrade changes default error handling, the suite detects the change. The scenario shows that status codes are observable behavior. Attackers read them carefully, and a difference that seems minor to a developer can be a reliable oracle for enumeration.

## Status Codes in Clients and Automation

Status codes drive client behavior, so automation must treat them deliberately. The requests library raises an exception for 4xx and 5xx only when `raise_for_status()` is called. Without it, a script may treat a 503 response containing an error page as valid data. A robust script checks the status explicitly before parsing a body. It also caps the body size, because an error page can be large.

Redirect handling is another decision. A script that follows redirects automatically may send credentials to a new origin. Check `r.history` and inspect each Location value. When a token is present, the safest approach is to stop at the first redirect and validate the target before continuing. In browser code, the Same-Origin Policy and CORS rules constrain what a page can read, but server-side scripts have no such automatic protection.

Status codes also matter in monitoring. A rise in 401 responses may indicate password spraying. A rise in 404 responses may indicate scanning. A rise in 502 responses may mean an upstream service is failing. These signals are only useful if logs record the code, the path, the user, and a correlation identifier. Aggregating codes without context produces noise.

For application design, choose codes that match semantics. Return 201 with a Location header after creating a resource. Return 204 when there is no body. Return 405 with an Allow header for unsupported methods. Return 429 with Retry-After when rate limiting. Return 401 when authentication is missing and 403 when identity is known but permission is lacking. Consistent choices make clients predictable and make security tests easier to write.

Finally, avoid inventing codes. Custom values outside registered ranges may be ignored or mishandled by intermediaries. If an application needs extra detail, put it in a structured body or a custom header while keeping the standard status code.

## Summary

HTTP status codes communicate results in five classes: informational, success, redirection, client error, and server error. Common codes such as 200, 301, 304, 401, 403, 404, 429, and 500 each carry specific expectations. Security issues arise when codes differ between known and unknown users, when error bodies reveal internals, when redirects are unvalidated, or when method changes occur. Standardize error handling, validate targets, and monitor code patterns. The next note examines HTTP headers in depth.

## References

- [HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110#section-15) — R. Fielding et al., RFC 9110 section 15 — RFC Editor. Accessed 2026-11-26.
- [Hypertext Transfer Protocol — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — R. Fielding et al., RFC 9112 — RFC Editor. Accessed 2026-11-26.
- [RFC 8297: An HTTP Status Code to Report Future Information](https://www.rfc-editor.org/rfc/rfc8297) — K. Oku, RFC 8297 — RFC Editor. Accessed 2026-11-26.
- [MDN Web Docs: HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) — Mozilla. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
- [Requests documentation](https://requests.readthedocs.io/en/latest/) — Kenneth Reitz and contributors. Accessed 2026-11-26.
