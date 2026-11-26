---
title: Cache Storage
aliases:
  - Cache API
  - CacheStorage
tags:
  - web-security
  - browser-security
  - storage
  - service-worker
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Cache Storage

> [!info]+ Key idea
>
> Cache Storage is a script-managed store of HTTP Request and Response pairs. Service workers use it to serve an application offline. It is origin-scoped and readable by any script on the origin, so cached responses must not contain secrets.

## 1. Introduction and Fundamentals

Browsers have more than one cache. The HTTP cache is managed automatically by the browser according to response headers such as `Cache-Control`, described in `[[Cache-Control-Headers]]`. Cache Storage, exposed through the Cache API, is managed by application code. A service worker decides what to store and what to serve.

A cache entry pairs a `Request` object with a `Response` object. The request is typically a URL. The response is the full HTTP response, including headers and body. This lets a service worker return a cached response when the network is unavailable.

Cache Storage is the foundation of offline progressive web applications. During installation, a service worker can pre-cache the application shell: HTML, scripts, styles, and images. During normal operation it can use a cache-first or network-first strategy for data.

The store is scoped to an origin. Different origins have separate caches. Within an origin, caches are named, which lets an application keep several logical groups, such as `shell-v1` and `data-v1`. Versioning names is the standard way to retire old entries.

> [!important]+ Cache Storage is not the HTTP cache
>
> The HTTP cache follows server headers and the browser decides when to reuse a response. Cache Storage follows explicit JavaScript calls and the application decides. A response can exist in both, with different rules.

Any script on the origin can open caches and read responses. There is no access control and no HttpOnly equivalent. A cached response containing a session token or personal data is exposed to every script on the origin.

## 2. Technical Internals

### 2.1 The API

The `caches` property on the window or service worker global scope provides `open`, `keys`, `delete`, `has`, and `match`. A `Cache` object provides `add`, `addAll`, `put`, `match`, `delete`, and `keys`.

```javascript
const CACHE_NAME = 'shell-v1';

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) =>
      cache.addAll(['/', '/app.js', '/style.css'])
    )
  );
});

self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request).then((cached) =>
      cached || fetch(event.request)
    )
  );
});
```

Purpose: pre-cache an application shell and serve cached responses first. `event.waitUntil` keeps the service worker alive until installation completes. `cache.addAll` fetches and stores the listed URLs. `caches.match` looks for a stored response; if none exists, `fetch` goes to the network. Dependencies: a service worker context and HTTPS or localhost. Expected result: the application loads offline after installation. Verification: go offline in developer tools and reload. Common error: caching a response to a request with credentials without considering the data it contains.

```mermaid
flowchart TD
  REQ["Page requests a resource"] --> SW["Service worker intercepts fetch"]
  SW --> MATCH{"Response in cache?"}
  MATCH -->|"Yes"| SERVE["Serve cached response"]
  MATCH -->|"No"| NET["Fetch from network"]
  NET --> STORE["Optionally store response"]
  STORE --> SERVE
```

The diagram shows a cache-first strategy. The service worker intercepts the request and checks the cache before going to the network.

### 2.2 Cache Versioning and Cleanup

When a new version of the application ships, the service worker uses a new cache name. During activation it deletes caches whose names are not in the allowed list.

```javascript
const KEEP = new Set(['shell-v2', 'data-v2']);

self.addEventListener('activate', (event) => {
  event.waitUntil(
    caches.keys().then((names) =>
      Promise.all(names.filter((name) => !KEEP.has(name)).map((name) => caches.delete(name)))
    )
  );
});
```

Purpose: remove stale caches during activation. `caches.keys` lists all cache names. Names outside `KEEP` are deleted. Dependencies: an activated service worker. Expected result: old caches disappear. Verification: inspect the Cache Storage section of developer tools. Common error: deleting a cache still in use by an old page, which breaks that page until reload.

### 2.3 Storage Quotas

Cache Storage shares the origin's quota with IndexedDB and Web Storage. Browsers may evict entries under pressure. Applications must handle a missing cached response by going to the network, as the example does.

## 3. Security Analysis

The main risk is caching sensitive responses. A page that fetches `/api/profile` with a session cookie and stores the response in a cache makes the profile readable by any script on the origin. If the response contains a token, the token is exposed. Do not cache authenticated responses unless the data is harmless and the application accepts the exposure.

A second risk is cache poisoning through a service worker. An attacker who can register a service worker on an origin can intercept requests and serve arbitrary responses. Registering a service worker requires a same-origin script, so a cross-site scripting flaw can enable it. The attack is covered in `[[Service-Worker-Abuse]]`.

A third risk is stale data. A cached authorization response may grant access after permissions change. Authorization must always be decided by the server. Cached data is a performance technique.

Cross-origin resources in the cache are still subject to cross-origin policy when read by JavaScript, but the response bytes are stored. Sensitive third-party content should not be cached unnecessarily.

Detection includes inspecting the Cache Storage section of developer tools and reviewing `cache.put` and `cache.addAll` calls in service worker code. A security review should ask what would happen if every cached response were disclosed.

## 4. Practical Implementation

### 4.1 Caching Only Public Assets

```javascript
const PUBLIC_ASSETS = ['/', '/app.js', '/style.css', '/logo.png'];

self.addEventListener('install', (event) => {
  event.waitUntil(caches.open('shell-v3').then((c) => c.addAll(PUBLIC_ASSETS)));
});
```

Purpose: restrict pre-caching to public static assets. The list excludes API endpoints and authenticated pages. Dependencies: a service worker. Expected result: the shell works offline and no personal data is cached. Verification: inspect the cache contents. Common error: adding a URL that returns user-specific data.

### 4.2 Network-First for Data

```javascript
self.addEventListener('fetch', (event) => {
  if (event.request.url.includes('/api/')) {
    event.respondWith(
      fetch(event.request).catch(() => caches.match(event.request))
    );
  }
});
```

Purpose: try the network first for API data and fall back to a cached copy only when offline. This reduces stale authorization data. Dependencies: a service worker and an existing cached response. Expected result: fresh data when online. Verification: change server data and reload online. Common error: caching responses that contain personal data without a clear need.

### 4.3 Inspecting Caches in Developer Tools

Open the Application tab and expand Cache Storage. Each cache name and its entries are visible, including response headers. This shows why sensitive data should not be stored here. All entries here are local lab assets.

### 4.4 Clearing Caches Programmatically

```javascript
caches.keys().then((names) => Promise.all(names.map((name) => caches.delete(name))));
```

Purpose: remove all caches for the origin during a lab reset or a logout flow. Dependencies: a page on the origin. Expected result: the cache list becomes empty. Verification: inspect developer tools. Common error: deleting caches on logout when offline support is required for the login page.

## 5. Advanced Topics

### 5.1 Cache Strategies

Cache-first suits immutable assets with hashed filenames. Network-first suits data that changes. Stale-while-revalidate serves a cached response immediately and updates it in the background. Choose per resource type rather than globally.

### 5.2 Deployment by Architecture

A static single-page application pre-caches its shell. A server-rendered application may use a service worker only for offline error pages. An application with a content delivery network must ensure cached responses do not bypass the CDN's intended cache rules.

### 5.3 Detection and Governance

Scan service worker code for URLs added to caches. Classify each as public or sensitive. Alert on any authenticated endpoint. Review cache names when releasing a new version.

### 5.4 Worked Example: Removing a Leak

A service worker cached `/api/me` to make the profile available offline. The response contained the user's email and a refresh token. A review found both in Cache Storage. The team removed the endpoint from the cache list, added network-first handling for API requests, and deleted old caches during activation. A test confirmed that no authenticated response remained in storage.

### 5.5 Interaction with HTTP Caching

A response in Cache Storage may also be governed by HTTP caching headers when fetched. Use `Cache-Control: no-store` on sensitive responses to reduce accidental caching by the browser. The two caches are independent, but both can hold a copy of the same response.

### 5.6 Detailed Cache Design

A robust offline design separates three groups. The shell contains HTML, scripts, styles, and icons that change only with a release. These are pre-cached during installation under a versioned name. Data that the user creates is stored in IndexedDB, described in `[[IndexedDB]]`, because it is structured and mutable. Network responses that are purely performance optimizations can be cached with a network-first strategy and a bounded size.

Never place an authenticated API response in the first two groups. A shell asset should be identical for every user. A user-specific response cached in Cache Storage is readable by any script on the origin and survives logout unless explicitly removed.

Cache names should include a version or content hash. During activation, delete every cache whose name is not in the current allowed list. This removes stale assets and any response that was cached under an older, less careful policy.

### 5.7 Detailed Walkthrough of a Stale Data Incident

An application cached an API response containing a user's role. When an administrator revoked that role, the cached response continued to show administrative controls. The server correctly rejected each privileged action, so there was no authorization bypass, but the experience was confusing and the logs filled with denied requests. The team changed the API handling to network-first, stopped storing role responses, and added a cache cleanup on permission-change events. They also added a test that changes the role and confirms the interface updates without a manual cache clear.

### 5.8 Testing and Governance

Inspect Cache Storage in developer tools after installing the worker and after a release. Confirm that only expected assets are present. Use a lab browser with the network disabled to verify that the shell still loads. Add a check to the build that lists cached URLs and flags any authenticated endpoint. Review the list when adding a new integration.

### 5.9 Incident Response

If a sensitive response is found in a cache, delete the cache name through a repair worker or a maintenance page that calls `caches.delete`. Fix the code that stored it. Revoke any token that may have been exposed, because deleting a local copy does not undo disclosure. Add a regression test that logs in and enumerates all cache entries.

### 5.10 Summary

Cache Storage is a script-managed HTTP response store used by service workers. It is versioned by name, scoped to the origin, and readable by any script there. Cache public assets, avoid authenticated responses, clean stale entries, and align with HTTP caching rules. Treat the contents as a performance cache, not as authoritative data.

### 5.11 Detailed API Reference

`caches.open(name)` returns a promise for a named cache. `cache.addAll(urls)` fetches each URL and stores the response; it fails the entire operation if any fetch fails. `cache.put(request, response)` stores one pair, with restrictions on request methods and response status. `cache.match(request)` finds a stored response using URL and header matching. `cache.delete(request)` removes one entry. `caches.keys()` lists cache names and `caches.delete(name)` removes a whole cache.

A common error is storing a response with a `Vary` header incorrectly, which causes later matches to miss. Another is storing an opaque response without understanding that its status is zero and its body is not readable. Prefer same-origin assets for the pre-cache list.

### 5.12 Detailed Comparison With IndexedDB

Cache Storage stores HTTP response objects keyed by requests and is designed for replaying network responses. IndexedDB stores arbitrary structured records and is designed for application data. Storing a JSON API response in Cache Storage makes it look like a network response and encourages replay semantics that may serve stale data. Storing it in IndexedDB makes the staleness explicit in application code. Use Cache Storage for assets and IndexedDB for data.

### 5.13 Review Checklist

List every URL added to a cache. Confirm each is public and safe to serve offline. Confirm cache names are versioned. Confirm activation deletes old names. Confirm no authenticated response is stored. Confirm a network fallback exists for every cache-first handler. Confirm the worker script itself is not served from a long-lived cache that prevents updates.

### 5.14 Detailed Checklist for Worker Caches

List every URL added to a cache. Confirm each is public and identical for all users. Confirm cache names are versioned and old names are deleted during activation. Confirm each cache-first handler has a network fallback. Confirm no authenticated endpoint is cached. Confirm the worker script itself is fetched with a policy that allows updates. Test offline loading in a lab after each release.

### 5.15 Summary

Cache Storage is a script-managed response store used by service workers for offline behavior. It is name-versioned, origin-scoped, and readable by any script on the origin. Cache public assets, avoid authenticated responses, clean stale entries, and keep authorization on the server. Align with HTTP caching decisions.

### 5.15 Detailed Checklist for Cache Contents

Open Cache Storage in developer tools after a full user journey. List each cache name and its entries. Confirm every entry is a public asset. Confirm no API response containing user data appears. Confirm old cache versions are removed after activation. Confirm the offline fallback works with the network disabled. Repeat after each release and after a service worker update.

### 5.16 Detailed Note on Response Headers in Caches

A response stored in Cache Storage keeps the headers it had when fetched. If a sensitive response is accidentally stored, it retains its original `Cache-Control` value, but that does not undo the storage. Removing it requires an explicit `caches.delete` from a repair worker or maintenance page. This is another reason to prevent storage in the first place.

### 5.17 Final Design Note

Cache Storage gives a service worker a durable response store. Its power is offline behavior; its risk is storing data that belongs to one user in a store shared by every script on the origin. Keep the cache public, version it, clean it, and let the network decide authorization. This makes the offline feature safe without weakening the online one.

### 5.18 Detailed Scenario: A Versioned Release

An application uses cache name `shell-v1`. A release changes the script bundle. The new worker installs with cache name `shell-v2` and pre-caches the new assets. During activation it deletes every name other than `shell-v2`. A page still running the old worker finishes its current requests, then reloads into the new version. The team tests this transition with two open tabs and confirms no request fails. Had they reused one cache name, the new worker would have served stale assets from the old cache.

### 5.19 Detailed Scenario: An Accidentally Cached API

A developer adds `/api/me` to the pre-cache list to make a profile page available offline. The response contains the user's email and a refresh token. A security review finds both in Cache Storage. The team removes the URL, adds network-first handling for API requests, and deletes all caches during activation. A follow-up test logs in and enumerates cache entries, confirming that no authenticated response remains.

### 5.20 Review cadence

Inspect Cache Storage after each release and list every entry. Compare with the intended public asset list. A single unexpected entry deserves investigation, because the cache is readable by every script on the origin. Keep the list of cached URLs in version control next to the worker source so a code review covers both.

### 5.21 Closing note

The Cache API is deliberately simple, which makes it easy to use and easy to misuse. Its security property follows from the origin boundary: everything on the origin can read the cache. Design with that in mind and the rest follows. Offline support does not require storing user data in a shared store.

### 5.22 Final reminder

Service workers and Cache Storage are a pair: the worker decides what is stored, and the origin determines who can read it. Keep both in the design review whenever offline behavior changes.

## 6. Common Mistakes and Misconceptions

Caching authenticated responses exposes them to all script on the origin.

Treating Cache Storage as the HTTP cache leads to incorrect assumptions about freshness.

Forgetting to clean old caches leaves stale assets and sensitive data behind.

Assuming storage never gets evicted breaks offline behavior.

Caching cross-origin responses without considering their content increases exposure.

## 7. Summary

Cache Storage is a script-managed store of Request and Response pairs used by service workers for offline behavior. It is name-versioned, origin-scoped, and readable by any script on the origin. Cache only public assets, avoid authenticated responses, clean stale caches, and keep authorization on the server. The next note covers service worker storage and lifecycle.

## References

- [Cache API](https://developer.mozilla.org/en-US/docs/Web/API/Cache) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [CacheStorage](https://developer.mozilla.org/en-US/docs/Web/API/CacheStorage) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Service Worker specification](https://w3c.github.io/ServiceWorker/) — W3C. Accessed 2026-11-26.
- [Using Service Workers](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API/Using_Service_Workers) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Using Service Workers](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API/Using_Service_Workers) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
