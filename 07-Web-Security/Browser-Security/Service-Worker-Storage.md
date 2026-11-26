---
title: Service Worker Storage
aliases:
  - Service Worker Caching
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

# Service Worker Storage

> [!info]+ Key idea
>
> A service worker is a persistent script that intercepts requests for an origin. It uses Cache Storage and IndexedDB to keep data available offline. Because it survives page loads and can answer requests without the network, it is a powerful component that needs careful security handling.

## 1. Introduction and Fundamentals

A service worker (a script that the browser installs and runs separately from web pages) acts as a network proxy for pages within its scope. It can intercept fetch events, serve cached responses, and receive push messages. It continues to exist after the page closes and is restarted when needed.

The storage a service worker uses belongs to the origin, not to the worker. A service worker opens Cache Storage for offline responses and IndexedDB for structured data, as described in `[[Cache-Storage]]` and `[[IndexedDB]]`. Any script on the origin can open the same stores. The worker is a privileged consumer of that data, not an owner with exclusive access.

Registration is the act of telling the browser where the worker script lives and which paths it controls. The script must be same-origin and served over HTTPS, except on localhost. The scope determines which pages the worker controls; by default it is the directory of the script. A script at `/sw.js` has scope `/`.

The lifecycle has distinct stages. Registration installs the worker. Installation can pre-cache resources. Activation cleans old caches and takes control of clients. The worker then handles fetch and message events. Updates are detected when the browser notices a byte change in the script.

> [!important]+ A service worker is part of the origin's trust boundary
>
> Any script that can register a service worker can install persistent request interception. Cross-site scripting that reaches `navigator.serviceWorker.register` is therefore more serious than ordinary script execution. See `[[Service-Worker-Abuse]]`.

## 2. Technical Internals

### 2.1 Registration

```javascript
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js', { scope: '/' })
    .then((registration) => console.log('Registered:', registration.scope))
    .catch((error) => console.error('Registration failed:', error));
}
```

Purpose: register a worker at `/sw.js` with root scope. The `scope` option cannot broaden beyond the script's directory unless a `Service-Worker-Allowed` header permits it. Dependencies: HTTPS or localhost. Expected result: the worker installs. Verification: open the Application tab and confirm the worker is active. Common error: requesting a scope broader than allowed, which fails registration.

### 2.2 Lifecycle and Storage Use

```mermaid
flowchart TD
  REG["Page calls register"] --> INSTALL["Install event"]
  INSTALL --> CACHE["Pre-cache assets in Cache Storage"]
  CACHE --> ACTIVATE["Activate event"]
  ACTIVATE --> CLEAN["Delete old caches"]
  CLEAN --> CONTROL["Worker controls clients"]
  CONTROL --> FETCH["Fetch events use cached data"]
```

The diagram shows the lifecycle. Installation pre-caches assets. Activation cleans old caches. Once active, the worker controls client pages and answers fetch events using its storage.

### 2.3 Update Mechanism

The browser checks for updates on navigation and periodically. A single byte change in the worker script triggers a new install. The new worker waits until all clients using the old worker are closed, unless `self.skipWaiting()` is called. Activation with `self.clients.claim()` lets it take control immediately.

The `updateViaCache` registration option controls whether the browser uses the HTTP cache for the worker script. Setting it to `none` forces a network check, which reduces the chance of a stale worker.

### 2.4 Persistence and Quota

A registered worker persists until unregistered. Its caches and database entries persist until deleted or evicted. The origin's storage quota is shared among all storage mechanisms. A worker can be stopped and restarted at any time, so it must not rely on in-memory state.

## 3. Security Analysis

The central risk is persistent request interception. An attacker who registers a malicious worker on an origin can serve altered responses to every controlled page, including after the injection point is fixed. This makes a service worker a persistence mechanism. The defensive treatment is in `[[Service-Worker-Abuse]]`.

Registration requires a same-origin script. Therefore the prerequisites are script execution on the origin and the ability to fetch a worker script, or the ability to host one. Cross-site scripting is the common path. A strict CSP with a nonce can block an injected registration script, and Trusted Types can block DOM sinks that lead to it.

Data exposure follows from storage access. A worker can read every response cached by the origin and every IndexedDB record. Sensitive data stored by other scripts is visible to it. Do not cache tokens or personal data.

Scope is a boundary. A worker at `/admin/sw.js` cannot control `/public/`. Teams should place workers at the narrowest scope that satisfies the application. A broad root-scope worker has power over the entire origin.

Updates can be used defensively. A repaired worker that calls `skipWaiting` and `clients.claim` can replace a malicious one. Teams should also unregister unknown workers during incident response and clear caches.

Detection includes inspecting the Application tab for registered workers, monitoring for unexpected worker script requests in server logs, and alerting on a worker registered from a path that is not part of a release.

## 4. Practical Implementation

### 4.1 A Minimal Safe Worker

```javascript
const VERSION = 'v1';
const ASSETS = ['/', '/app.js', '/style.css'];

self.addEventListener('install', (event) => {
  event.waitUntil(caches.open(VERSION).then((cache) => cache.addAll(ASSETS)));
});

self.addEventListener('fetch', (event) => {
  if (event.request.mode === 'navigate') {
    event.respondWith(
      fetch(event.request).catch(() => caches.match('/'))
    );
  }
});

self.addEventListener('activate', (event) => {
  event.waitUntil(
    caches.keys().then((names) =>
      Promise.all(names.filter((n) => n !== VERSION).map((n) => caches.delete(n)))
    )
  );
});
```

Purpose: register a worker that pre-caches public assets and serves an offline fallback for navigations. The fetch handler only intercepts navigation requests, limiting its reach. Activation removes old caches. Dependencies: HTTPS or localhost. Expected result: offline navigation works. Verification: use developer tools to go offline and navigate. Common error: intercepting all requests including authenticated APIs, which can expose or stale data.

### 4.2 Verifying the Scope

Open the Application tab and inspect the Service Workers section. The scope and script URL are shown. Confirm the scope matches the intended path. Verification: navigate to a path outside the scope and confirm the worker does not control it.

### 4.3 Unregistering During a Lab Reset

```javascript
navigator.serviceWorker.getRegistrations().then((registrations) =>
  Promise.all(registrations.map((registration) => registration.unregister()))
);
```

Purpose: remove all workers for the origin. Dependencies: a page on the origin. Expected result: no active workers. Verification: inspect the Application tab. Common error: forgetting to clear caches after unregistering, which leaves stale data behind.

### 4.4 A Vulnerable and a Secure Registration

Vulnerable code accepts a worker URL from a URL parameter and passes it to `register`. An attacker can supply a same-origin path they control. Secure alternative uses a fixed constant path and validates it against a known list. Verification: confirm only the fixed path is accepted.

## 5. Advanced Topics

### 5.1 Storage Design for Workers

Keep cached data public and replaceable. Use versioned cache names and delete old versions during activation. Store structured offline data in IndexedDB and treat it as a cache, not a source of truth. Validate server data whenever the network is available.

### 5.2 Deployment by Architecture

A static progressive web application installs a root-scope worker for offline support. A server-rendered application may use a worker only for a specific subdirectory. A multi-tenant platform should avoid workers at a shared parent scope because one tenant's worker could control another tenant's pages.

### 5.3 Detection and Monitoring

Log every request for a worker script on the server. Alert on paths that are not part of a release. In the browser, periodically list registrations in a health check. During incident response, unregister unknown workers and clear their caches.

### 5.4 Worked Example: Recovering From an Unwanted Worker

A lab application is found to have a worker at root scope that was registered by an injected script. The team deploys a repaired worker at the same script URL with a new version. The repaired worker deletes all caches except a known list during activation. It calls `skipWaiting` and `clients.claim` to replace the old worker immediately. They also unregister the worker through a maintenance page as a fallback and clear storage. A subsequent check confirms only the repaired worker remains. No external system is affected.

### 5.5 Relationship to Isolation Headers

Cross-origin isolation headers, covered in `[[Cross-Origin-Opener-Policy]]` and `[[Cross-Origin-Embedder-Policy]]`, affect the environment in which a worker runs but do not restrict registration. CSP and Trusted Types remain the controls for unauthorized registration.

### 5.6 Detailed Lifecycle Management

A new worker installs while the old one still controls pages. It waits until those pages close unless it calls `skipWaiting`. During installation it may pre-cache assets into a new cache name. During activation it deletes caches that are no longer needed and can call `clients.claim` to control existing pages. This transition is where most bugs appear: deleting a cache too early breaks a page still using the old worker, and failing to delete leaves stale data.

Test the transition in a lab by opening two tabs, deploying an updated worker, and observing when each tab switches. Confirm that no request fails during the change. Add a version string to the cache name so the two generations never share entries.

### 5.7 Detailed Incident Procedure

When an unauthorized worker is discovered, take four steps. First, unregister it through a maintenance page that calls `getRegistrations` and `unregister` for all registrations. Second, delete all caches with `caches.delete`. Third, deploy a repaired worker at the same script URL with a new version and known cache names. Fourth, review server logs for requests to the worker script to determine how it was registered.

If the worker was registered through an injection flaw, fix that flaw before deploying the repair. Otherwise a second injection can install another worker. Track the incident as a persistence case, not a one-time defacement.

### 5.8 Testing and Governance

Add a browser smoke test that lists registrations and asserts that only the expected script URL and scope exist. Include a check that `crossOriginIsolated` matches the configured headers. Review the worker code whenever a cache list changes. Maintain a documented allowlist of cache names.

### 5.9 Summary

A service worker is a persistent, origin-scoped interceptor with access to Cache Storage and IndexedDB. Its power makes unauthorized registration a persistence risk. Register at the narrowest scope, cache only public data, manage versions carefully, clean stale caches, and monitor registrations. Combine with CSP and Trusted Types to prevent injection-led registration.

### 5.10 Detailed Event Model

A service worker responds to events rather than running continuously. The `install` event fires once per version and is the place for pre-caching. The `activate` event fires when the worker takes control and is the place for cleanup. The `fetch` event fires for controlled requests and can return a cached response or a network response. The `message` event receives data from pages through `postMessage`.

Because the worker can be stopped at any time, data must be stored in Cache Storage or IndexedDB rather than in module variables. Any in-memory state is lost between events. This constraint is easy to miss when a worker is tested with a single long-running debug session.

### 5.11 Detailed Registration Controls

Registration requires a same-origin script path. An application should register only a fixed path and reject any URL derived from user input. The scope should be the narrowest directory that covers the feature. A `Service-Worker-Allowed` response header can broaden scope, but broadening should be deliberate. A content delivery network must not serve a worker script from a path an attacker can influence.

CSP can block unauthorized registration by preventing injected script from running. Trusted Types can block DOM sinks that lead to registration. Both are described in `[[Strict-CSP]]` and `[[Trusted-Types-CSP]]`.

### 5.12 Governance

Maintain a list of expected worker script URLs and scopes. Add a browser smoke test that lists registrations and fails on unknown entries. Review the worker code when any cache list changes. Log worker script requests on the server and alert on unexpected paths. During incident response, unregister, clear caches, repair, and fix the registration path.

### 5.13 Detailed Threat Scenario

An attacker finds a DOM injection in a page. The injected script registers a worker at a path the application does not use. Because the worker is same-origin and served over HTTPS, the browser accepts it. The worker intercepts all fetch requests in its scope and can serve altered content or capture request data. Even after the injection is fixed, the worker persists.

The defense has layers. A strict CSP described in `[[Strict-CSP]]` prevents the injected script from loading. Trusted Types described in `[[Trusted-Types-CSP]]` blocks the DOM sink used for injection. A registration allowlist in application code rejects unknown paths. Server logs of worker script requests reveal the unexpected registration. Monitoring registrations in a health check catches it after the fact.

### 5.14 Summary

A service worker is powerful, persistent, and origin-scoped. It uses Cache Storage and IndexedDB for offline data and intercepts requests for its scope. Register it narrowly, cache only public data, manage versions and cleanup, and monitor for unauthorized registrations. Treat an unknown worker as a persistence incident.

### 5.15 Detailed Checklist for Worker Review

List the registered script URLs and scopes. Confirm each is part of a release. List the cache names and confirm only current versions exist. Confirm no authenticated response is cached. Confirm activation deletes old names. Confirm the fetch handler has a network fallback. Confirm registration uses a fixed path. Confirm CSP and Trusted Types reduce the chance of injected registration. Add a browser smoke test that asserts these properties.

### 5.16 Detailed Note on Scope Selection

A worker at the origin root controls every page on the host. A worker at `/app/` controls only that directory. Choose the narrower scope when the feature serves one part of the site. A broader scope requires a `Service-Worker-Allowed` header and a clear reason. A narrow scope limits the impact of a compromised worker and simplifies testing.

### 5.17 Final Design Note

A service worker is a persistent component of the origin's trust boundary, not just a caching helper. Register it narrowly, keep its data public, manage its lifecycle carefully, and monitor for registrations that are not part of a release. A compromised worker survives the fix of the injection that created it, so treat it as a persistence mechanism during incident response.

### 5.18 Detailed Scenario: A Version Transition

A worker at root scope is updated from `v1` to `v2`. The old worker controls two open tabs. The new worker installs, pre-caches `v2` assets, and waits. One tab closes, allowing activation to begin; the worker deletes the `v1` cache and claims the remaining client. The team watches the Network tab and confirms no request fails. A second run without proper versioning shows stale assets being served, which is why the cache name changed.

### 5.19 Detailed Scenario: An Unauthorized Registration

A lab application has an injection flaw that lets script register a worker from an unexpected path. The worker persists after the injection is fixed. The team unregisters all workers through a maintenance page, deletes all caches, fixes the injection, deploys a repaired worker at the expected path, and adds a browser smoke test that fails on unknown registrations. They review server logs to find how the script was fetched. The incident is treated as persistence, not defacement.

### 5.20 Review cadence

Run the registration smoke test after every release. An unknown worker is a finding that needs investigation before the release proceeds. Review the cache list when the offline feature changes. Keep the expected worker URL and scope in the deployment record so the test has a known value to compare against.

### 5.21 Closing note

Storage is what makes a service worker useful and what makes it dangerous. The same cache that makes an application work offline can serve altered content after an attack. Treat registration as a privileged operation and storage as public data, and the worker becomes a reliable feature rather than a hidden risk.

### 5.22 Final reminder

A worker outlives the page that registered it. That persistence is the reason to treat registration as privileged and its storage as public. Verify both in a browser smoke test, not only in code review.

## 6. Common Mistakes and Misconceptions

Assuming a worker is just a cache misses its persistent request interception power.

Registering at a broader scope than necessary increases impact.

Caching authenticated responses exposes them to the worker and to all scripts.

Forgetting to clean old caches leaves stale or sensitive data.

Treating cached authorization as authoritative creates access control flaws.

## 7. Summary

A service worker is a persistent, origin-scoped script that intercepts requests and uses Cache Storage and IndexedDB for offline data. Registration requires HTTPS or localhost and a same-origin script. Its power makes unauthorized registration a serious persistence risk. Use narrow scopes, cache only public data, clean old caches, and monitor registrations. The next note covers storage isolation boundaries.

## References

- [Service Worker API](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Service Worker specification](https://w3c.github.io/ServiceWorker/) — W3C. Accessed 2026-11-26.
- [Using Service Workers](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API/Using_Service_Workers) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Service worker registration scope](https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorkerRegistration/scope) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [OWASP HTML5 Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
