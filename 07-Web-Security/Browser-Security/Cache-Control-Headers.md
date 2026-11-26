---
title: Cache-Control Headers
aliases:
  - HTTP Cache-Control
  - Caching Security Headers
tags:
  - web-security
  - browser-security
  - http-headers
  - caching
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Cache-Control Headers

> [!info]+ Key idea
>
> The `Cache-Control` response header decides whether browsers and intermediaries may store a response and for how long. Correct settings improve performance. Wrong settings can leave sensitive data on shared disks or serve stale authorization decisions.

## 1. Introduction and Fundamentals

Caching is a performance technique. A browser or proxy stores a copy of a response and reuses it for later requests, avoiding a trip to the server. HTTP caching is governed by response headers, primarily `Cache-Control`. The rules are defined by RFC 9111, which updated the earlier RFC 7234.

The security stakes are straightforward. A response containing personal data should not be stored by a shared proxy. A response containing a session token should not be written to disk at all. A response that changes with user permissions should not be served from a cache after those permissions change.

`Cache-Control` carries directives separated by commas. Directives such as `max-age` set a freshness lifetime in seconds. `no-store` forbids storage. `no-cache` allows storage but requires revalidation before reuse. `private` limits storage to a browser. `public` permits shared caches. `must-revalidate` requires revalidation after expiry.

> [!important]+ no-cache does not mean no storage
>
> `no-cache` means "store, but check with the server before reuse." `no-store` means "do not store at all." For sensitive responses, use `no-store`.

Legacy headers such as `Pragma: no-cache` and `Expires` still appear. `Cache-Control` takes precedence in modern caches. Teams should set `Cache-Control` explicitly rather than relying on defaults.

## 2. Technical Internals

### 2.1 Core Directives

| Directive | Meaning |
|---|---|
| `max-age=3600` | Fresh for one hour in a browser or shared cache |
| `s-maxage=600` | Fresh for ten minutes in a shared cache only |
| `no-store` | Do not store the response anywhere |
| `no-cache` | Store but revalidate before every reuse |
| `private` | Only a browser may store; shared caches may not |
| `public` | Shared caches may store, including for authenticated responses |
| `must-revalidate` | After expiry, revalidate before use |
| `immutable` | The response will not change; skip revalidation |
| `stale-while-revalidate=60` | Serve stale for up to a minute while refreshing |

A typical configuration for hashed static assets uses a long lifetime and immutability.

```http
Cache-Control: public, max-age=31536000, immutable
```

A typical configuration for authenticated API responses uses no storage.

```http
Cache-Control: no-store
```

### 2.2 Decision Flow

```mermaid
flowchart TD
  RESP["Server sends a response"] --> DIR{"Cache-Control directives"}
  DIR -->|"no-store"| NONE["Do not store"]
  DIR -->|"private"| BROWSER["Browser may store only"]
  DIR -->|"public with max-age"| SHARED["Browser and shared caches may store"]
  DIR -->|"no-cache"| REVAL["Store but revalidate before reuse"]
```

The diagram shows how the directive set determines cache behavior.

### 2.3 Validators and Revalidation

Responses can carry validators such as `ETag` or `Last-Modified`. On revalidation the browser sends `If-None-Match` or `If-Modified-Since`. The server answers 304 Not Modified if the resource is unchanged. This saves bandwidth while ensuring freshness. These mechanisms are covered in `[[HTTP-Caching-and-Conditional-Requests]]`.

### 2.4 Interaction With Other Storage

The HTTP cache is separate from Cache Storage described in `[[Cache-Storage]]`. A service worker can store a response in Cache Storage even if HTTP caching says `no-store`. Applications must configure both. A sensitive response should be excluded from service worker caches as well as from the HTTP cache.

## 3. Security Analysis

The main risk is storing sensitive responses. A shared proxy that caches a page containing personal data can serve it to another user. A browser that writes an authenticated response to disk leaves it available to later users of the same profile. `no-store` prevents both.

A second risk is stale authorization. If a response that depends on user permissions is cached and reused after permissions change, the user may see data they should no longer have. Short lifetimes and `no-store` on authorization-dependent responses reduce this risk. Authorization must still be enforced by the server on every request.

Cache poisoning is a separate class where an attacker causes a cache to store a malicious response that is then served to others. `Cache-Control` alone does not prevent it. Request handling and key construction matter. Cache poisoning is described in `[[Cache-Poisoning-and-Deception]]`.

The prerequisite for sound caching is classifying each response. Public immutable assets can be cached aggressively. User-specific HTML should be `private` or `no-store`. Authentication and API responses should be `no-store`. Error pages should not be cached with user data.

Detection includes inspecting headers with curl and checking what a shared cache stores. A review should ask what happens if a response is seen by a different user.

## 4. Practical Implementation

### 4.1 Nginx Configuration

```nginx
server {
    listen 443 ssl;
    server_name app.example.test;

    location /static/ {
        add_header Cache-Control "public, max-age=31536000, immutable" always;
    }

    location /api/ {
        add_header Cache-Control "no-store" always;
        proxy_pass http://127.0.0.1:8000;
    }

    location / {
        add_header Cache-Control "private, no-store" always;
        proxy_pass http://127.0.0.1:8000;
    }
}
```

Purpose: cache hashed static assets aggressively, forbid storage of API responses, and prevent storage of user-specific HTML. Dependencies: Nginx. Expected result: headers vary by route. Verification: request each path with curl. Common error: applying a long `max-age` to authenticated routes.

### 4.2 Express Configuration with helmet

```javascript
const express = require('express');
const app = express();

app.use((req, res, next) => {
  res.setHeader('Cache-Control', 'no-store');
  next();
});

app.use('/static', express.static('static', {
  setHeaders: (res) => res.setHeader('Cache-Control', 'public, max-age=31536000, immutable')
}));

app.listen(3000, '127.0.0.1');
```

Purpose: default to no storage and override for static assets. Dependencies: Express. Expected result: API and HTML responses carry `no-store`, static responses carry the long policy. Verification: inspect headers. Common error: setting the default after the static middleware, which overwrites the static header.

### 4.3 Checking Headers with curl

```bash
curl -sS -D - -o /dev/null https://127.0.0.1:8443/api/data | Select-String -Pattern 'Cache-Control'
```

Purpose: confirm the cache policy on a local endpoint. The `-k` flag may be needed for a self-signed lab certificate and must never be used on a real site. Expected output: `Cache-Control: no-store`. Verification: compare with the intended policy.

### 4.4 A Lab Test of Storage Behavior

Serve a harmless page with `Cache-Control: no-store` and another with `public, max-age=3600`. Reload each in a local browser and inspect the Network tab for "from disk cache" indicators. The no-store page is fetched again; the public page may be served from cache. All hosts are local lab names. No external system is contacted.

## 5. Advanced Topics

### 5.1 Policy by Response Type

Hashed assets with names such as `app.8f3a2b.js` can use `immutable` because a change produces a new name. Unhashed assets need shorter lifetimes. HTML documents that contain user-specific data should use `no-store` or short `private` lifetimes with revalidation. API responses with personal data should use `no-store`. Public API data can use a short `max-age`.

### 5.2 Deployment by Architecture

A content delivery network may override origin cache headers, so verify at the edge. A single-page application must ensure the HTML shell is not cached with a stale nonce if CSP nonces are used, as described in `[[CSP-Nonces]]`. A microservice architecture should set cache policy at the gateway for consistency.

### 5.3 Detection and Governance

Add a check that requests representative routes and asserts `Cache-Control`. Include login, account, and API routes. Review the policy after adding a cache layer. Confirm that service worker caches align with HTTP caching decisions.

### 5.4 Worked Example: Removing a Sensitive Cache

An authenticated dashboard response is served with no `Cache-Control` header. A shared proxy caches it for a short default period. A review finds that one user's dashboard could be served to another behind the same proxy. The team sets `Cache-Control: no-store` on all authenticated routes, verifies with curl, and confirms the proxy no longer stores those responses. They also exclude those URLs from the service worker cache.

### 5.5 Limitations

`Cache-Control` is advisory. A cache that ignores headers can still store responses, though well-behaved caches honor them. It does not provide authentication. It does not fix cache poisoning on its own. Combine it with correct key design and server-side authorization.

### 5.6 Detailed Directive Comparison

`no-store` is the strongest instruction and is appropriate for any response containing personal data or a credential. `private` allows a browser to store but forbids shared caches; it suits user-specific pages that benefit from back-button restoration. `no-cache` permits storage but forces revalidation, which suits resources that change unpredictably. `max-age` sets a freshness window during which no check is needed. `s-maxage` applies that window to shared caches only. `immutable` tells the browser that a response will never change, so it should not revalidate even after expiry.

`stale-while-revalidate` and `stale-if-error` improve resilience by allowing limited stale use while refreshing or when the origin fails. They should not be applied to authorization-dependent responses.

### 5.7 Detailed Caching Policy by Route

A hashed asset route uses `public, max-age=31536000, immutable`. An unhashed asset route uses a short `max-age` with `must-revalidate`. An HTML document route uses `no-store` when it contains user data, or `private, no-cache` when it can be revalidated cheaply. An API route with personal data uses `no-store`. A public API route uses a short `max-age` and validators. A login endpoint always uses `no-store`.

Document the policy for each route group in one place. A review that reads the table is faster than one that reads configuration scattered across files.

### 5.8 Testing and Governance

Use curl to request each route group and record the headers. Verify with browser developer tools whether responses come from cache after a reload. Test with a shared proxy in a lab if the deployment uses one, because proxy behavior may differ from browser behavior. Add a build check that asserts headers on representative routes. Review the policy after any change to the edge or content delivery network.

### 5.9 Worked Example of a Shared Cache Leak

A dashboard route has no `Cache-Control` header. A shared proxy applies a default freshness lifetime. One user's dashboard is served to a second user behind the same proxy. The team sets `no-store` on the route, purges the proxy cache, and adds a regression test. They also apply `no-store` to the API route that supplies the dashboard data, because caching that response would recreate the problem. A follow-up test confirms that neither the page nor its data is stored.

### 5.10 Summary

Cache-Control governs storage and reuse of responses. Use `no-store` for sensitive data, `private` for user-specific pages, and long immutable policies only for content-addressed assets. Understand the difference between `no-cache` and `no-store`. Align the HTTP cache with service worker caches and verify at the edge. This completes the security header set.

### 5.11 Detailed Header Interaction

`Cache-Control` interacts with `ETag` and `Last-Modified`. A response with `max-age` and a validator can be reused silently during the freshness window and revalidated afterward. A response with `no-cache` and a validator is revalidated on every reuse. A response with `no-store` should not carry validators, since storage is forbidden. A response with `immutable` should be content-addressed so a change produces a new URL.

The `Vary` header also matters. A cached response selected by `Accept-Encoding` or `Accept-Language` must include `Vary` so a cache does not serve the wrong variant. A response that varies by cookie should generally not be cached at all. Missing `Vary` on a compressed asset is a common source of broken pages.

### 5.12 Detailed Example of Edge Override

An application sets `Cache-Control: no-store` on a page, but a content delivery network rule overrides it with `max-age=3600`. The page contains user data and is now cached at the edge. The team discovers this by requesting the page through the edge from two test accounts and seeing the same content. They fix the CDN rule to honor origin headers and add a test that requests sensitive routes through the edge. This illustrates why verification must happen at the client side, not in application configuration.

### 5.13 Review Checklist

Is `default-src`-like central configuration present for caching, or is each route configured separately? Are sensitive routes explicitly `no-store`? Are hashed assets using `immutable`? Are validators present where revalidation is expected? Is `Vary` correct for negotiated resources? Do service worker caches follow the same decisions? Are edge overrides absent or justified? A yearly review catches drift as routing changes.

### 5.14 Detailed Checklist for Cache Review

Request each route group and record its headers. Confirm sensitive routes carry `no-store`. Confirm public hashed assets carry a long `max-age` and `immutable`. Confirm unhashed assets carry a short lifetime and `must-revalidate`. Confirm `Vary` is present where content negotiation applies. Confirm an edge layer does not override origin headers. Confirm service worker caches follow the same classification. Repeat after any routing change.

### 5.15 Summary

Cache-Control governs whether responses are stored and reused. `no-store` prevents storage of sensitive data, `private` limits storage to browsers, and long immutable policies suit content-addressed assets. `no-cache` revalidates rather than forbidding storage. Align the HTTP cache with service worker caches, verify at the edge, and keep authorization on the server.

### 5.15 Detailed Checklist for Edge Verification

Request each route group through the public edge and record the headers. Compare with the origin's configuration. Confirm no edge rule overrides `no-store`. Confirm compressed and uncompressed variants carry the same policy. Confirm error responses carry the intended header. Confirm a second account does not receive the first account's cached response. Repeat after any cache rule change.

### 5.16 Detailed Note on Authorization

A cached response can display data but must never be the basis for an authorization decision. A page that shows an admin control from a cached flag may be confusing, but the server must still reject the action. Keep the server authoritative and treat client caching as a presentation optimization. This principle applies to HTTP caches, Cache Storage, and IndexedDB alike.

### 5.17 Final Design Note

Caching is a performance decision with a security boundary attached. Decide the classification of each response before writing the configuration, not after a leak. Public immutable assets can be cached aggressively. Anything derived from a user's identity should be `no-store`. Verify at the edge, because that is where the response is actually produced for the client.

### 5.18 Detailed Scenario: A Multi-Tenant Edge

A platform serves several tenants through one content delivery network. A developer adds a long `max-age` to a route that returns tenant-specific HTML. Because the cache key does not include the tenant, one tenant's page can be served to another. The fix has two parts: set `no-store` on the sensitive route and correct the cache key. The team adds a test that requests the route with two different session cookies and compares the bodies. This example shows that header configuration and cache key design must agree.

### 5.19 Detailed Scenario: A Release With Hashed Assets

An application publishes scripts with content hashes in filenames. The team sets `public, max-age=31536000, immutable` on the hashed directory. When a new release ships, filenames change and the new assets are fetched once. Old assets remain cached until evicted, which is harmless because no page references them. The HTML shell is set to `no-store` so it always points at the current filenames. This combination gives strong caching without stale code.

### 5.20 Review cadence

Review cache headers after every deployment that changes routing, because a new route may inherit a permissive default. Keep one table that maps route groups to their intended policy and compare it with the live headers once a month. A gap between the table and the live configuration is a finding even if no incident has occurred yet.

### 5.21 Closing note

A cache decision is a security decision whenever the response depends on who the user is. Treat the classification of a response as part of its design, not as an afterthought added during performance tuning. The directives are simple; the discipline of applying them consistently is what matters.

### 5.22 Final reminder

Every cache setting trades freshness for speed and exposure. Make that trade explicitly for each response class and record it. A default inherited from a framework is not a decision; a reviewed table is.

## 6. Common Mistakes and Misconceptions

Confusing `no-cache` with `no-store` leaves sensitive responses on disk.

Using `public` on authenticated responses lets shared caches store them.

Assuming hashed assets without hash-based names are immutable breaks updates.

Forgetting that service workers have a separate cache leaves data stored.

Relying on `Pragma` alone is obsolete.

## 7. Summary

`Cache-Control` governs whether responses are stored and reused. `no-store` prevents storage of sensitive data, `private` limits storage to browsers, and long `max-age` with `immutable` suits hashed assets. `no-cache` is not the same as `no-store`. Align HTTP caching with service worker caches and verify headers at the edge. This completes the security headers section.

## References

- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111) — IETF. 2022. Accessed 2026-11-26.
- [Cache-Control header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Nginx headers module](https://nginx.org/en/docs/http/ngx_http_headers_module.html) — Nginx. Accessed 2026-11-26.
- [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/) — OWASP. Accessed 2026-11-26.
