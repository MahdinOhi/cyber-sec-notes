---
title: HTTP Caching and Conditional Requests
aliases:
  - HTTP Caching
  - Conditional Requests and Validators
tags:
  - web-security
  - web-fundamentals
  - http
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HTTP Caching and Conditional Requests

> [!info]+ Key idea
>
> HTTP caching stores responses so later requests can be answered faster. Freshness rules decide when a stored response may be reused, and conditional requests use validators to check whether it is still current. Incorrect cache rules can serve one user's private data to another or store an attacker's response for everyone.

## What HTTP Caching Is

A cache is a store of responses that can answer future requests without contacting the origin server. Caching reduces latency, bandwidth, and server load. It appears in several places:

- Browser cache: private to one user's browser.
- Proxy cache: shared by users of a forward proxy.
- Gateway or reverse proxy cache: shared by visitors to a site.
- Content delivery network (CDN): distributed shared caches near users. See [[Content-Delivery-Networks]].

A private cache may store user-specific responses safely. A shared cache serves many users, so a response containing personal data must not be stored there unless the cache key includes identity. See [[HTTP-History-and-Versions]] and [[HTTP-Headers]].

> [!note]+ Key terms
>
> A cache hit means a stored response was used. A cache miss means the request went to the origin. Freshness describes whether a stored response is still valid. Validation is the process of asking whether a stale response changed.

## Freshness Rules

The origin server controls freshness with headers. The main header is `Cache-Control`, defined in RFC 9111.

| Directive | Meaning |
|---|---|
| max-age=N | Response is fresh for N seconds |
| s-maxage=N | Freshness for shared caches, overriding max-age |
| no-cache | May be stored but must be revalidated before reuse |
| no-store | Must not be stored at all |
| private | Only a private cache may store it |
| public | A shared cache may store it |
| must-revalidate | Once stale, must be validated before use |
| immutable | Response will not change during its freshness lifetime |

`Expires` gives an absolute expiry time and is largely replaced by `max-age`. The `Age` header reports how long a response has been in a cache. Heuristic freshness may be applied when no explicit directives exist, often using `Last-Modified`, but explicit directives are safer.

## Validators and Conditional Requests

A validator is metadata that identifies a version of a resource. Two validators are common:

- `Last-Modified` gives the time the resource was last changed.
- `ETag` gives an opaque token, often a hash of the content or a version number.

A client that has a stored but stale response can make a conditional request:

- `If-Modified-Since` sends the stored timestamp.
- `If-None-Match` sends the stored ETag.

If the resource has not changed, the server returns `304 Not Modified` with no body. The client reuses its stored body. This saves bandwidth. If it changed, the server returns the full `200 OK` response.

```mermaid
sequenceDiagram
    participant C as Client cache
    participant S as Server
    C->>S: Request with If-None-Match validator
    S->>S: Compare validator to current version
    S->>C: 304 Not Modified if unchanged
    C->>C: Reuse stored body
```

The diagram shows a revalidation exchange. A 304 response has no body, so the client must already have a stored copy.

> [!important]+ 304 is not a new representation
>
> The browser combines the 304 headers with its stored response. If the stored response was wrong or poisoned, a 304 keeps it alive.

## Vary and Cache Keys

A cache key identifies a stored response. It usually includes the request method and target URI. The `Vary` response header lists request headers that also affect the choice. For example, a response that changes with `Accept-Encoding` must send `Vary: Accept-Encoding`. A response that changes with `Accept-Language` must include that header. See [[Content-Negotiation]] and [[HTTP-Compression]].

```http
HTTP/1.1 200 OK
Cache-Control: public, max-age=3600
Vary: Accept-Encoding, Accept-Language
ETag: "v3-lab"
Content-Type: text/html; charset=utf-8
```

This illustrative response may be cached for one hour, with separate variants for encoding and language.

## Security Analysis

Caching attacks are powerful because a single poisoned response reaches many users.

Threats and root causes:

- Cache poisoning. An attacker causes a shared cache to store a malicious response under a key that other users will request. This often relies on a request header or query parameter being reflected into the response but not included in the cache key.
- Cache deception. An attacker tricks a cache into treating a dynamic, personalized page as a static asset, often by appending a static-looking path or extension. If the cache stores it, other users receive private content.
- Private data in shared caches. A response with account details that lacks `Cache-Control: private` or `no-store` may be stored by a CDN or proxy.
- Missing Vary. If a response varies by language, encoding, or custom headers but does not declare them, users receive the wrong variant. This can leak content or break security decisions.
- Stale security data. Cached key sets, policy documents, or configuration files may remain old after rotation. Plan invalidation for such resources.
- Query string cache splitting. Some caches ignore or normalize query strings differently. An attacker may use this to bypass controls or poison a key.
- 304 misuse. A cache that stores a 304 incorrectly or applies it to the wrong stored response can serve stale or mismatched content.
- Caching of POST responses. POST responses are normally not cached, but some configurations allow it. This can expose submitted data.

Prerequisites for poisoning include a cacheable response and a mismatch between the cache key and the inputs that change the response. Deception needs a URL that the cache classifies as static. Private data leaks need only a missing directive and a shared cache.

Impact includes mass disclosure of personal data, distribution of malicious script, and bypassed security updates.

Detection includes inspecting cache headers on sensitive responses, testing whether variants are separated correctly, monitoring unusual cache hits on dynamic paths, and reviewing CDN rules.

Prevention and mitigation:

- Set explicit `Cache-Control` on every response. Use `no-store` for authenticated and personalized pages.
- Use `private` for responses that a browser may cache but a shared cache must not store.
- Send correct `Vary` headers for every deciding request header.
- Include all influential inputs in the cache key, or avoid caching the resource.
- Disable caching for endpoints that reflect untrusted input unless the key includes it.
- Purge caches after security changes and key rotations.
- Normalize URLs consistently across cache and origin.
- Do not cache POST responses unless explicitly designed and reviewed.

> [!warning]+ A cached secret becomes everyone's secret
>
> Once a shared cache stores a personalized response, fixing the origin does not remove the stored copy. Purge it immediately and correct the headers.

Limitations include intermediaries that override cache headers and clients that ignore them. Test the deployed path, not only the application.

## Practical Examples

These examples use localhost and a local proxy.

### Example 1: Inspecting cache headers with curl

```bash
curl -I http://127.0.0.1:8000/account
```

Purpose: the `-I` flag prints response headers. The goal is to confirm that an account page sends `Cache-Control: no-store` or `private`.

Prerequisites: curl and a local server.

Expected output is illustrative: `Cache-Control: no-store`, `Vary: not set`, and `Set-Cookie` for an account page.

Security implications: a missing directive on a personalized page is a real risk when a shared cache exists. Add it centrally.

Verification: request a static asset and confirm it uses a long `max-age` instead.

### Example 2: Making a conditional request

```bash
curl -s -D - -o /dev/null \
  -H 'If-None-Match: "v3-lab"' \
  http://127.0.0.1:8000/page
```

Purpose: this sends a validator from a presumed stored copy. A server that supports conditional requests may answer 304.

Prerequisites: curl and a local server that sends ETags.

Expected output is illustrative: `HTTP/1.1 304 Not Modified` with no body.

Security implications: ensure the validator changes whenever security-relevant content changes. A stale ETag can keep old content alive.

Common errors: if the server ignores the header, it returns 200. Check that ETags are enabled.

Verification: change the resource and confirm the server returns 200 with a new ETag.

### Example 3: Conditional GET with requests

```python
import requests

url = "http://127.0.0.1:8000/page"
first = requests.get(url, timeout=5)
etag = first.headers.get("ETag")

second = requests.get(
    url,
    headers={"If-None-Match": etag} if etag else {},
    timeout=5,
)
print("First:", first.status_code, "ETag:", etag)
print("Second:", second.status_code, "Length:", len(second.content))
```

Purpose: the script fetches a page, extracts its ETag, and sends it back. A 304 response has an empty body, so the script prints a small length.

Prerequisites: Python 3.11, requests, and a local server with ETags.

Expected output is illustrative: `First: 200`, `Second: 304`, `Length: 0`.

Security implications: do not cache a 304 as if it contained a body. Combine it only with the exact stored response it validates.

Common errors: a missing ETag means the server does not send validators. Check configuration.

Verification: modify the resource between requests and confirm a 200 response.

## Advanced Topics

Cache partitioning is a privacy technique where browsers divide caches by top-level site. This reduces cross-site leakage through cache timing. It does not replace correct server headers.

Heuristic freshness applies when no explicit directives exist. A cache may assume a resource is fresh for a fraction of the time since `Last-Modified`. This is unpredictable and can store data longer than intended. Always send explicit directives.

`Vary: *` tells caches that the response depends on factors not described by headers, effectively preventing reuse. It is safe but reduces caching.

Invalidation is the process of removing stale stored responses. CDNs support purging by URL or by tag. Plan invalidation for security-sensitive files such as JSON web key sets and policy documents.

Trade-offs include performance versus confidentiality. Long cache times speed up sites but increase the window in which a poisoned or stale response affects users. Personalized data should favor safety with `no-store`.

## Common Misconceptions

- Misconception: no-cache means do not store. Correction: no-cache permits storage but requires validation. no-store forbids storage.
- Misconception: only browsers cache. Correction: proxies, gateways, and CDNs also cache.
- Misconception: HTTPS prevents caching. Correction: HTTPS protects transport. Shared caches can still store responses if headers allow it.
- Misconception: a 304 response contains the body. Correction: it has no body and instructs the client to reuse its stored copy.

## Worked Scenario: Preventing a Cross-User Cache Leak

A team runs a lab application behind a shared cache. A user reports receiving a page with another user's name. An engineer investigates with controlled requests.

The first test uses two lab accounts. The engineer requests the account page as user A, then as user B, using the same URL. The second response contains user A's name. The response headers show no `Cache-Control` directive, so the cache stored the page as a public resource. The team adds `Cache-Control: no-store` in a central response hook and purges the cache. A repeat of the test returns the correct name for each user.

The second test checks a localized page. The engineer requests English with gzip and French with Brotli. The response declares `Vary: Accept-Encoding` but omits `Accept-Language`. The cache stores one variant for both languages. A user requesting French may receive English. The team adds the missing Vary value and verifies that four variants are now stored separately.

The third test checks validation. The origin sends an ETag. The engineer sends `If-None-Match` with a current value and receives 304 with no body. Then the resource is changed and the same validator produces a full 200 response. This confirms that the validator changes with content. A stale validator that never changes would keep old content alive.

The fourth test checks conditional range requests. The engineer sends `If-Range` with an old validator. The server returns the full representation rather than a partial one, which is the correct behavior when the resource changed. See [[Range-Requests]].

The fifth test checks error responses. A 404 page has a long cache lifetime. A resource that later appears remains missing for users because the cached 404 is still fresh. The team shortens negative caching and repeats the test.

The final test checks purge procedures for security files. A key set used to verify tokens is cached. The engineer rotates the key, purges the cached file, and confirms that clients fetch the new version. Without this step, clients would trust old keys.

The engineer records each header set and the observed response body. The fixes are applied centrally so new routes inherit them. This scenario shows that caching is not a background optimization. Its rules determine who sees what data, and a single missing directive can turn a shared cache into a disclosure channel.

## Cache Controls by Content Type

Different kinds of content need different rules. Static assets with content-based filenames can use a long max-age and the immutable directive, because the filename changes when the content changes. HTML documents that act as navigation entry points should use a short lifetime so users receive updates. Personalized pages must use no-store or private. API responses that return data tied to a session should use no-store unless the cache is private to that user.

Error responses deserve explicit rules. A 404 cached for a long time hides a resource that later appears. A 500 response cached by a shared cache can spread an outage to many users. A redirect that contains a session identifier must not be stored. Apply no-store to these categories centrally rather than relying on each handler.

Conditional requests reduce bandwidth but must be consistent with the cache rules. If a resource sends an ETag, the ETag must change whenever the representation changes. If it does not, clients keep stale content. If a resource is computed fresh on every request, an ETag based on the current time will never match and will provide no benefit. Choose validators that reflect meaningful versions.

Caches also store negative results. A cached NXDOMAIN lookup is a DNS situation, but HTTP caches can store 404 responses too. These entries expire according to freshness rules. Plan the lifetime deliberately and provide a purge mechanism.

The practical habit is to write a cache policy table for the application. List each content category, the directive, the validators, and the Vary headers. Then verify the table with curl against the deployed system, including through the CDN or proxy. A policy that exists only in documentation is likely to drift. A policy backed by automated checks stays accurate as routes are added and frameworks change.

## Summary

HTTP caching improves speed by reusing stored responses. Freshness comes from Cache-Control directives, and validators such as ETag and Last-Modified support conditional requests that return 304 when content is unchanged. Vary tells caches which request headers affected the response. Security risks include cache poisoning, deception, private data in shared caches, and stale security files. Set explicit directives, declare Vary correctly, invalidate after changes, and test the full delivery path. The next note covers range requests, which let clients fetch part of a resource.

## References

- [HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111) — R. Fielding et al., RFC 9111 — RFC Editor. Accessed 2026-11-26.
- [HTTP Semantics — Cache-Control](https://www.rfc-editor.org/rfc/rfc9110#section-13.2) — RFC 9110 section 13.2 — RFC Editor. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide: Cache Testing](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/04-Authentication_Testing/06-Testing_for_Browser_Cache_Weaknesses) — OWASP. Accessed 2026-11-26.
- [PortSwigger: Web cache poisoning](https://portswigger.net/web-security/web-cache-poisoning) — PortSwigger. Accessed 2026-11-26.
- [MDN Web Docs: Cache-Control](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control) — Mozilla. Accessed 2026-11-26.
- [MDN Web Docs: Conditional requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Conditional_requests) — Mozilla. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
