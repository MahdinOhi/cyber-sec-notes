---
title: HTTP Response Structure
aliases:
  - HTTP Response Format
  - Response Message Anatomy
tags:
  - web-security
  - web-fundamentals
  - http
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HTTP Response Structure

> [!info]+ Key idea
>
> An HTTP response contains a status line, header fields, an empty line, and an optional body. The status tells the client what happened, headers carry metadata and security instructions, and the body holds the representation. Untrusted data placed into headers or bodies without care can split responses, leak data, or execute script in the browser.

## What a Response Contains

A response message has three parts in order:

1. A status line with the HTTP version, a numeric status code, and a reason phrase.
2. Header fields, followed by an empty line.
3. An optional message body.

The format is defined in RFC 9112, and the meaning is defined in RFC 9110. See [[HTTP-Status-Codes]] and [[HTTP-Request-Structure]].

```http
HTTP/1.1 200 OK
Date: Thu, 26 Nov 2026 12:00:00 GMT
Content-Type: text/html; charset=utf-8
Cache-Control: no-store
Set-Cookie: session=lab-id; HttpOnly; Secure; SameSite=Lax
X-Content-Type-Options: nosniff
Content-Length: 84

<!doctype html><html><body><h1>Lab page</h1></body></html>
```

This illustrative response shows a successful HTML page with a session cookie and two security-related headers. The values are examples, not captured traffic.

## The Status Line

The status line has three tokens: the version, a three-digit code, and a short reason phrase. The reason phrase is human-readable and clients should not depend on its exact text. The code carries the meaning. Codes are grouped into five classes:

- 1xx informational: the request was received and processing continues.
- 2xx success: the request succeeded.
- 3xx redirection: further action is needed, usually a new request to another URL.
- 4xx client error: the request was bad or cannot be fulfilled.
- 5xx server error: the server failed while processing a valid request.

See [[HTTP-Status-Codes]] for the full set.

## Response Headers

Headers are grouped by purpose. The table lists important examples.

| Category | Headers | Purpose |
|---|---|---|
| General | Date, Connection, Via | Describe the message or path |
| Response | Server, Location, Retry-After | Give server context or redirect targets |
| Representation | Content-Type, Content-Encoding, Content-Language | Describe the body |
| Caching | Cache-Control, Expires, ETag, Last-Modified, Age, Vary | Control storage and validation |
| Authentication | WWW-Authenticate, Set-Cookie | Challenge the client or set state |
| Security | Content-Security-Policy, X-Content-Type-Options, Strict-Transport-Security, X-Frame-Options, Referrer-Policy | Instruct the browser to apply protections |
| Framing | Content-Length, Transfer-Encoding, Trailer | Define where the body ends |

### Location

`Location` appears with 3xx responses to name the new target. It may use an absolute URL or a relative path. An attacker who can control this value may create an open redirect. Validate redirect targets against an allowlist. See [[HTTP-Redirects]].

### Set-Cookie

`Set-Cookie` asks the browser to store a cookie. Attributes such as `HttpOnly`, `Secure`, and `SameSite` limit how the cookie can be used. `HttpOnly` blocks JavaScript access, `Secure` restricts the cookie to HTTPS, and `SameSite` limits cross-site sending. See [[Cookies-and-Sessions-HTTP]].

### Security Headers

Security headers are instructions the server sends to the browser. `X-Content-Type-Options: nosniff` prevents the browser from guessing a content type that differs from the declared one. `Strict-Transport-Security` tells the browser to use HTTPS only. `Content-Security-Policy` limits which scripts and resources may load. `X-Frame-Options` or the frame directives of CSP reduce clickjacking. See [[HSTS]], [[Content-Security-Policy-Overview]], and the browser security notes.

> [!note]+ Headers are instructions, not enforcement by the server
>
> The server sends a header, and the browser decides whether to honor it. Older browsers may ignore newer headers. Application-side controls remain necessary.

## Parsing Flow

The diagram shows how a client processes a response.

```mermaid
flowchart TD
    A["Receive response bytes"] --> B["Parse status line and code"]
    B --> C["Read headers until empty line"]
    C --> D{"Interim response?"}
    D -->|Yes| E["Handle 100 or 103 then wait for final response"]
    D -->|No| F["Determine body framing"]
    F --> G["Read body using length or chunks or close"]
    G --> H["Check redirects and caching rules"]
    H --> I["Apply security headers"]
    I --> J["Pass body to renderer or application"]
```

Interim responses such as `100 Continue` and `103 Early Hints` do not complete the exchange. The client must wait for a final response. Confusing an interim response for a final one is a source of bugs in clients and proxies.

## Security Analysis

Response construction is a trust boundary where server data becomes browser behavior.

Threats and root causes:

- Response splitting. If untrusted input is placed into a header without removing carriage return and line feed characters, an attacker can create extra headers or a second response. This can poison caches or deliver malicious content to other users.
- Information disclosure. Headers such as `Server`, `X-Powered-By`, and `X-AspNet-Version` reveal exact versions. Error pages may include stack traces, file paths, or queries.
- Missing security headers. Without `nosniff`, a browser may interpret a text file as HTML. Without HSTS, a user may be downgraded to HTTP. Without CSP, injected script can run.
- Incorrect cache directives. A personalized response without `no-store` may be stored by a shared cache and served to another user. See [[HTTP-Caching-and-Conditional-Requests]].
- Open redirect. An unvalidated `Location` value sends users to an attacker-controlled site, often after a login flow.
- Content type confusion. A response declared as one type but interpreted as another can lead to cross-site scripting or file execution. See [[MIME-Types-and-Character-Encoding]].
- Body reflection. If request data is written into the body without context-aware encoding, cross-site scripting results.
- Trailer abuse. Trailer fields arrive after the body. Components that ignore them may disagree about headers with a proxy.

Prerequisites for response splitting include a feature that writes input into headers. Information disclosure needs only a request. Cache issues need a shared cache in the path.

Impact includes session theft, cache poisoning, phishing, and script execution.

Detection includes scanning responses for version banners, checking security headers across all routes and versions, reviewing cache directives, and testing redirect targets.

Prevention and mitigation:

- Remove carriage return and line feed characters from any value placed in a header, or reject the input entirely.
- Remove version banners and disable debug error pages in production.
- Set security headers consistently at a central point, such as middleware or the edge.
- Use explicit cache directives, with `no-store` for personalized responses.
- Validate redirect targets against an allowlist of relative paths or trusted origins.
- Set correct `Content-Type` values and `nosniff`.
- Encode body data for its destination context.
- Treat trailers as untrusted and normalize them at the edge.

> [!warning]+ A security header on the home page is not enough
>
> Headers must appear on every response, including error pages, redirects, and API responses. Central middleware prevents omissions.

Limitations include browser support and intermediaries. Some proxies strip headers, and some browsers ignore older directives. Test the deployed system, not only the application code.

## Practical Examples

These examples use localhost and lab data.

### Example 1: Inspecting a full response with curl

```bash
curl -i http://127.0.0.1:8000/
```

Purpose: the `-i` flag prints response headers together with the body. It shows the status line and every header the server sent.

Prerequisites: curl and a local server on port 8000.

Expected output is illustrative: `HTTP/1.0 200 OK`, a `Server` header, a `Content-Type` header, and the page body.

Security implications: look for missing security headers and version disclosure. Add them in the application or at the edge.

Common errors: a 404 means the path is wrong. Check the server root.

Verification: compare with `curl -I`, which sends HEAD and shows only headers.

### Example 2: Auditing headers with Python requests

```python
import requests

r = requests.get("http://127.0.0.1:8000/", timeout=5)
expected = {
    "X-Content-Type-Options": "nosniff",
    "Cache-Control": "no-store",
    "Referrer-Policy": "no-referrer",
}
for name, value in expected.items():
    actual = r.headers.get(name)
    print(name, "OK" if actual == value else f"MISSING or wrong: {actual}")

print("Version banners:", r.headers.get("Server"), r.headers.get("X-Powered-By"))
```

Purpose: the script checks for three security headers and prints version banner headers. It is a simple audit tool for a lab service.

Prerequisites: Python 3.11, requests, and a local server.

Expected output is illustrative: each header marked OK or missing, plus any banner values.

Security implications: consistent headers reduce entire classes of browser-side issues. Automate this check in a pipeline.

Common errors: header names are case-insensitive, so requests handles lookups correctly.

Verification: add the headers in Flask using an after-request hook and rerun the script.

### Example 3: Adding security headers centrally

```python
from flask import Flask, Response

app = Flask(__name__)

@app.after_request
def harden(response: Response) -> Response:
    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["Referrer-Policy"] = "no-referrer"
    response.headers["Cache-Control"] = "no-store"
    response.headers.pop("Server", None)
    return response
```

Purpose: this Flask hook adds headers to every response and removes the Server header. A central hook avoids differences between routes.

Prerequisites: Flask and a local app.

Expected output is illustrative: every response includes the three headers and no Server header.

Security implications: static assets may need a long cache time instead of `no-store`. Apply rules by path where needed.

Verification: fetch several routes, including a 404, and confirm the headers are present.

## Advanced Topics

Interim responses extend the basic structure. `100 Continue` tells a client to send a large body. `103 Early Hints` lets a server send link headers before the final response, so the browser can start fetching resources early. Clients must treat them as informational and wait for the final status.

Trailers are headers sent after the body when chunked encoding is used. They are announced by a `Trailer` header. Some proxies drop trailers, which can cause disagreement. Security-relevant values should not be placed only in trailers.

HTTP/2 and HTTP/3 responses use a `:status` pseudo-header instead of a status line. The meaning of status codes is unchanged. See [[HTTP-2]] and [[HTTP-3]].

Response compression changes the body bytes but not the header meaning. Servers must set `Content-Encoding` correctly and use `Vary: Accept-Encoding` so caches store the right variant. See [[HTTP-Compression]].

## Common Misconceptions

- Misconception: the reason phrase carries the meaning. Correction: the numeric code does. Reason phrases are advisory.
- Misconception: every response has a body. Correction: responses to HEAD and many 204 or 304 responses have no body.
- Misconception: security headers are enforced by the server. Correction: the browser enforces them.
- Misconception: adding a header to the home page protects the site. Correction: apply headers to all responses.

## Worked Scenario: Auditing Every Response Path

An engineer audits a lab application before release. The first step is to collect responses from five different paths: the home page, a JSON API route, a redirect, a 404 page, and a 500 page generated by a deliberate lab error. The engineer saves the full headers for each.

The first finding is inconsistency. Security headers appear on the home page and the API route but not on the 404 or 500 responses. Investigation shows that headers were added inside a controller function, and error handlers never call it. The team moves header setting into a framework hook that runs for every response. The audit is repeated and all five paths now carry the same headers.

The second finding is version disclosure. The 500 response includes a stack trace with a framework version and a full file path. The team replaces the production error body with a generic message and writes details only to the server log. The log entry includes a correlation identifier so the error can be found without exposing it to users.

The third finding is a cache directive gap. The account page has `Cache-Control: no-store`, but the redirect sent after login does not. A shared cache could store the redirect and replay it for another user. The team applies no-store to authentication-related responses centrally.

The fourth finding is content type handling. A text file containing HTML-like content is served as `text/plain` without `X-Content-Type-Options: nosniff`. The engineer confirms with a local test page that a browser may sniff the content as HTML. Adding nosniff prevents this.

The fifth finding is a redirect target built from a query parameter. The engineer supplies an external URL to the lab service and confirms that the Location header contains it. The team changes the code to accept only relative paths from a fixed list.

The engineer records the before and after headers for each path. This evidence shows that the fix covers all responses, not just the happy path. It also demonstrates an important principle: response construction is a trust boundary. Anything derived from a request and written into a status, header, or body must be treated as untrusted data.

## Interim Responses and Trailers in Practice

Most responses are final: one status, one header section, and one body. Two special cases matter in security review. Interim responses carry information before the final response. `100 Continue` tells a client to send a body, and `103 Early Hints` lets a browser start fetching resources early. A client or proxy that mistakes an interim response for the final one can mis-handle caching or security headers. When testing a service, check that each interim response is followed by a final status and that only the final status is recorded in logs.

Trailers are header fields sent after the body in a chunked message. They are announced by a Trailer header in the initial section. A common use is a checksum computed after the body is generated. The security concern is consistency: one component in a chain may keep trailers and another may drop them. If an application makes a decision using a trailer that a proxy removed, behavior changes depending on the path. Treat trailers as untrusted input and avoid using them for security decisions unless the entire path is controlled and tested.

A third detail is body framing on responses. A HEAD response has no body even though its headers describe one. A 204 response has no body. A 304 response has no body and instructs the client to reuse stored content. A parser that reads a body where none exists will consume the start of the next response on a reused connection. This is the response-side counterpart of request smuggling. Locking down a response means reading exactly the right number of bytes according to the status and headers.

In HTTP/2 and HTTP/3, the status line becomes a `:status` pseudo-header and trailers arrive in a separate HEADERS frame after DATA frames. The same principles apply: identify the final response, respect framing, and treat all metadata as untrusted.

## Summary

A response consists of a status line, headers, an empty line, and a body. Headers describe content, caching, authentication, and security instructions for the browser. Weaknesses include response splitting, version disclosure, missing security headers, wrong cache directives, and open redirects. Central header middleware, strict input handling, explicit cache rules, and correct content types reduce these risks. The next note examines status codes in detail.

## References

- [HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — R. Fielding et al., RFC 9110 — RFC Editor. Accessed 2026-11-26.
- [Hypertext Transfer Protocol — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — R. Fielding et al., RFC 9112 — RFC Editor. Accessed 2026-11-26.
- [Early Hints](https://www.rfc-editor.org/rfc/rfc8297) — K. Oku, RFC 8297 — RFC Editor. Accessed 2026-11-26.
- [MDN Web Docs: HTTP headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers) — Mozilla. Accessed 2026-11-26.
- [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/) — OWASP. Accessed 2026-11-26.
- [Flask Documentation](https://flask.palletsprojects.com/) — Pallets Projects. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
