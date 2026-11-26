---
title: HTTP Headers
aliases:
  - HTTP Header Fields
  - Request and Response Headers
tags:
  - web-security
  - web-fundamentals
  - http
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HTTP Headers

> [!info]+ Key idea
>
> HTTP headers are name-and-value fields that carry metadata about a request or response. They control content negotiation, caching, authentication, framing, and browser security behavior. Because many headers are supplied by clients or written by intermediaries, header handling is a major trust boundary where injection, spoofing, and disclosure occur.

## What Headers Are

An HTTP header field has a case-insensitive name, a colon, and a value. Headers appear after the start line and before an empty line that ends the header section. They describe the message, the body, the connection, or the desired behavior of the client or server. The syntax is defined in RFC 9112 and the meaning in RFC 9110. See [[HTTP-Request-Structure]] and [[HTTP-Response-Structure]].

```http
GET /profile HTTP/1.1
Host: lab.example.test
Accept: text/html
Accept-Encoding: gzip
Authorization: Bearer lab-token
Cookie: session=lab-id
```

This illustrative request includes headers for the target host, content preferences, authentication, and session state.

> [!note]+ End-to-end and hop-by-hop
>
> An end-to-end header applies to the final recipient, such as `Authorization` or `Content-Type`. A hop-by-hop header applies only to the current connection, such as `Connection` and `Transfer-Encoding`. A proxy must remove hop-by-hop headers before forwarding. Confusing the two categories causes bugs and security gaps.

## Important Request Headers

| Header | Purpose |
|---|---|
| Host | Names the target host and port; required in HTTP/1.1 |
| Accept | Lists media types the client can process |
| Accept-Encoding | Lists compression algorithms the client supports |
| Accept-Language | Lists preferred natural languages |
| User-Agent | Identifies the client software |
| Referer | Names the page that led to this request |
| Origin | Names the origin that initiated a cross-site request |
| Authorization | Carries credentials, often a bearer token |
| Cookie | Sends stored cookies to the server |
| Content-Type | Describes the body media type |
| Content-Length | Gives the body size in bytes |
| Transfer-Encoding | Describes chunked framing |
| Expect | Requests 100 Continue before a body |
| Range | Requests part of a resource |

## Important Response Headers

| Header | Purpose |
|---|---|
| Server | Names the server software |
| Location | Names a redirect target |
| Content-Type | Describes the body media type |
| Content-Encoding | Names compression applied to the body |
| Cache-Control | Controls caching behavior |
| ETag | Provides a validator for conditional requests |
| Last-Modified | Provides a timestamp validator |
| Vary | Lists request headers that affect the response |
| Set-Cookie | Asks the browser to store a cookie |
| WWW-Authenticate | Challenges the client for authentication |
| Retry-After | Suggests when to retry after 429 or 503 |
| Via | Records proxies in the path |
| Content-Security-Policy | Restricts scripts and resources in the browser |
| Strict-Transport-Security | Requires HTTPS for future requests |
| X-Content-Type-Options | Prevents content type guessing |
| X-Frame-Options | Reduces framing and clickjacking risk |
| Referrer-Policy | Controls how much referrer data is sent |

See [[Content-Negotiation]], [[HTTP-Compression]], [[HTTP-Caching-and-Conditional-Requests]], [[HTTP-Redirects]], [[Cookies-and-Sessions-HTTP]], [[HSTS]], and [[Content-Security-Policy-Overview]].

## Header Flow Through Intermediaries

The diagram shows how headers change as a request passes through a proxy.

```mermaid
flowchart TD
    C["Client sends request with headers"] --> P["Proxy removes hop-by-hop headers"]
    P --> F["Proxy adds forwarding headers"]
    F --> O["Origin reads end-to-end headers"]
    O --> R["Origin sends response headers"]
    R --> X["Proxy adds Via and caches if allowed"]
    X --> C
```

The proxy removes hop-by-hop headers, adds forwarding information such as `Via` and `X-Forwarded-For`, and forwards the rest. On the return path, it may add headers and decide whether to cache. See [[Reverse-Proxies]] and [[HTTP-Proxy-Behavior]].

### Forwarding Headers

`Via` records each proxy. `Forwarded` is a standardized header defined in RFC 7239 that records the original address, host, and scheme. `X-Forwarded-For`, `X-Forwarded-Proto`, and `X-Forwarded-Host` are older de facto alternatives. These headers are trustworthy only if every proxy in the path overwrites them. If a proxy appends to a client-supplied value, an attacker can choose part of the value. This affects access control and logs.

## Security Analysis

Headers are a rich attack surface because clients, proxies, and applications all write them.

Threats and root causes:

- Header injection and response splitting. If an application writes untrusted data into a header without removing carriage return and line feed characters, an attacker can add headers or a second response. See [[HTTP-Request-Structure]].
- Forwarded header spoofing. A client that supplies `X-Forwarded-For` may fool an application into reading a false address, bypassing IP allowlists or rate limits.
- Host header injection. An unvalidated Host value can poison generated links and password reset messages.
- Information disclosure. `Server`, `X-Powered-By`, and `X-AspNet-Version` reveal versions. Some frameworks add headers that reveal internal paths.
- Missing security headers. Without `nosniff`, HSTS, CSP, and framing protections, browsers have fewer defenses.
- Overstated trust in Origin and Referer. Both headers can be absent or suppressed by browsers and privacy tools. Use them as supporting checks, not sole proof.
- Oversized headers. Large header blocks can exhaust parser memory. See [[HTTP-Request-Structure]].
- Header-based authorization. A custom header that asserts an identity is worthless unless the server verifies it cryptographically.

Prerequisites for injection include a feature that places input into headers. Spoofing needs only header control. Disclosure needs a simple request.

Impact includes session theft, cache poisoning, access control bypass, and reconnaissance.

Detection includes scanning responses for version banners, verifying security headers on all routes, and testing whether forwarding headers from a client survive to the application.

Prevention and mitigation:

- Reject or encode control characters in header values.
- Overwrite forwarding headers at the edge and trust them only from known intermediaries.
- Validate Host against an allowlist.
- Remove version banners and unnecessary headers.
- Set security headers centrally on every response.
- Set limits on header count and size.
- Authenticate any header that carries identity, using signatures or tokens.
- Treat Origin and Referer as hints and combine them with stronger checks such as CSRF tokens.

> [!warning]+ A header that says who you are proves nothing
>
> Anyone can send `X-User-Id: admin`. Only a verified token or a server-side session can establish identity. See [[Authentication-and-Authorization-Layers]].

Limitations include browser support and intermediary behavior. Some proxies strip security headers, so test the deployed path and not only the application.

## Practical Examples

These examples use localhost.

### Example 1: Setting and viewing headers with curl

```bash
curl -i http://127.0.0.1:8000/ \
  -H "X-Lab-Id: demo" \
  -H "Accept-Language: en"
```

Purpose: each `-H` flag adds a request header. The `-i` flag prints response headers. This demonstrates client-controlled headers.

Prerequisites: curl and a local server.

Expected output is illustrative: a status line, response headers, and a body.

Security implications: any header a client sets is untrusted. Never use `X-Lab-Id` for authorization without verification.

Common errors: a malformed header with a missing colon causes curl to fail.

Verification: have the local server echo the received headers and compare them with what you sent.

### Example 2: Auditing security headers with requests

```python
import requests

r = requests.get("http://127.0.0.1:8000/", timeout=5)
for name in (
    "Content-Type",
    "X-Content-Type-Options",
    "Strict-Transport-Security",
    "Content-Security-Policy",
    "Referrer-Policy",
    "X-Frame-Options",
    "Server",
    "X-Powered-By",
):
    print(f"{name}: {r.headers.get(name, 'not set')}")
```

Purpose: the script prints key headers from a response. It is a quick audit of a lab service.

Prerequisites: Python 3.11, requests, and a local server.

Expected output is illustrative: `Content-Type: text/html`, security headers marked `not set` for a default server, and a `Server` value.

Security implications: missing security headers do not create a flaw by themselves, but they remove useful layers. Add them deliberately.

Common errors: header lookups are case-insensitive in requests, so spelling differences are handled.

Verification: add headers with middleware and rerun the script.

### Example 3: Testing a spoofed forwarding header

```bash
curl -s http://127.0.0.1:8000/whoami \
  -H "X-Forwarded-For: 203.0.113.9"
```

Purpose: this sends a forged forwarding header. A well-configured edge overwrites it before the application sees it.

Prerequisites: a local proxy and an application endpoint that echoes the header.

Expected output is illustrative: the application should show the real client address, not 203.0.113.9, once the proxy is configured correctly.

Security implications: if the forged value survives, IP-based controls can be bypassed. Fix the proxy configuration.

Verification: compare the value with and without the proxy in the path.

## Advanced Topics

Structured field values are a modern way to define complex header syntax, using lists, dictionaries, and typed values. They make parsing more consistent across implementations. Poorly defined header syntax is a source of parser differences, so structured fields improve security over time.

HTTP/2 and HTTP/3 replace the request line with pseudo-headers such as `:method`, `:path`, `:scheme`, and `:authority`. These fields are not ordinary headers and must appear before regular headers. A gateway that copies them incorrectly can create host confusion. See [[HTTP-2]].

Trailers are headers sent after the body in chunked encoding. They are announced by a `Trailer` header. Some intermediaries drop them. Security-relevant values should not depend on trailers.

Header compression in HTTP/2 and HTTP/3 changes the security model. Compressed state is shared across a connection, so an attacker who can influence one header may infer information about another through size changes. Implementations avoid compressing highly sensitive values together. See [[HTTP-2]] and [[HTTP-3]].

## Common Misconceptions

- Misconception: header names are case-sensitive. Correction: they are case-insensitive.
- Misconception: X-Forwarded-For always shows the real client. Correction: it is trustworthy only when a trusted proxy overwrites it.
- Misconception: security headers fix application bugs. Correction: they add browser-side defense layers only.
- Misconception: Referer always contains the previous URL. Correction: browsers may omit or reduce it for privacy.

## Worked Scenario: Auditing Headers Across a Full Request Path

An engineer audits a lab deployment with a browser, a forward proxy, a reverse proxy, and an origin. The goal is to learn what each component adds, removes, and preserves.

The first step is a baseline. The engineer makes a request from the browser and captures headers at the browser, at the forward proxy, at the reverse proxy, and at the origin. The comparison shows that hop-by-hop headers are removed at each proxy and that Via entries accumulate. This is expected.

The second step tests forwarded headers. The browser sends a crafted `X-Forwarded-For` value. At the origin, the value is the real client address because the reverse proxy overwrote it. The engineer then sends the same crafted value directly to the origin and sees it accepted. The origin is not exposed publicly, so this is acceptable, but the team adds a rule that ignores forwarding headers unless the connection comes from the proxy address.

The third step tests security headers. The origin sets a Content Security Policy and nosniff. The reverse proxy strips one header because of an outdated rewrite rule. The engineer detects this by comparing headers at the browser with headers at the origin and fixes the rule. This is a common failure mode that application-only testing misses.

The fourth step tests information disclosure. The origin sends a Server header with a precise version. The reverse proxy replaces it with a generic value. The engineer verifies that error pages generated at the proxy also use the generic value, while errors generated directly at the origin still disclose. The team removes the banner at the origin too.

The fifth step tests size limits. A request with thousands of headers is rejected at the edge with 431 before it reaches the origin. A response with an unusually large header block is also rejected by the client. Limits are active in both directions.

The engineer records a header map showing which fields appear at each hop. This map becomes a reference for future changes. When a proxy is upgraded, the same captures are repeated. Differences are investigated before release. The scenario demonstrates that header behavior is a property of the whole chain, not of one application.

## Header Design Guidelines for Applications

When an application defines a custom header, use a clear and stable name, document its meaning, and treat every received value as untrusted. A header that carries identity must include a verifiable signature or point to a server-side record. A header that carries a version or feature flag must be validated against an allowlist. A header that controls caching or routing must be included in the cache key or normalized at the edge.

Keep security headers in one place. Teams that set them in individual controllers forget some routes. A framework hook or edge configuration applies them to error pages, redirects, and API responses. Test several different response types to confirm. Include Content-Type, nosniff, a cache directive, a referrer policy, and a Content Security Policy where appropriate. HSTS belongs on HTTPS responses and must be verified with a version check.

Avoid putting sensitive values in headers that intermediaries log. Authorization headers and cookies often appear in proxy logs. Redact them before storage. Custom headers that carry internal identifiers can leak through the same path. If a value must cross a boundary, prefer a short-lived token with limited scope.

Normalize header names and values at trust boundaries. Reject duplicate security-relevant headers rather than choosing one arbitrarily. Strip control characters before writing a value into a response header. Convert forwarding headers to a canonical form. These steps remove the parser differences that enable smuggling and injection.

Document which headers are added by each component. A deployment may include a CDN, a load balancer, a reverse proxy, and an application, each adding fields. Without a map, no one knows whether a value came from a trusted hop or from a client. A short table in the deployment documentation, backed by captured request and response headers, prevents this confusion. It also makes incident review possible when a suspicious header appears in logs.

## Summary

HTTP headers carry metadata for content negotiation, framing, authentication, caching, and browser security. End-to-end headers reach the final recipient; hop-by-hop headers apply to one connection. Proxies add forwarding headers that must be overwritten rather than appended. Injection, spoofing, version disclosure, and missing security headers are the main risks. Validate control characters, restrict forwarded headers, remove banners, and set security headers centrally. The next note explains content negotiation, which uses headers to choose a representation.

## References

- [HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — R. Fielding et al., RFC 9110 — RFC Editor. Accessed 2026-11-26.
- [Hypertext Transfer Protocol — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — R. Fielding et al., RFC 9112 — RFC Editor. Accessed 2026-11-26.
- [Forwarded HTTP Extension](https://www.rfc-editor.org/rfc/rfc7239) — A. Petersson and M. Nilsson, RFC 7239 — RFC Editor. Accessed 2026-11-26.
- [Structured Field Values for HTTP](https://www.rfc-editor.org/rfc/rfc8941) — M. Thomson and H. Ruellan, RFC 8941 — RFC Editor. Accessed 2026-11-26.
- [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/) — OWASP. Accessed 2026-11-26.
- [MDN Web Docs: HTTP headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers) — Mozilla. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
