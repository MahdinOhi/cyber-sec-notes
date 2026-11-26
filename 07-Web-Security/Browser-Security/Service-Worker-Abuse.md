---
title: Service Worker Abuse
aliases:
  - Malicious Service Worker
  - Service Worker Hijacking
tags:
  - web-security
  - browser-security
  - service-worker
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Service Worker Abuse

> [!info]+ Key idea
>
> A service worker is a script the browser keeps to control requests for a site, even after the page closes. Abuse happens when an attacker registers a worker, poisons its cache, or changes its behavior. The worker runs with the site's origin and can persist across visits.

## 1. Fundamentals

A service worker is a background script that sits between a page and the network. It can intercept fetch events, serve cached responses, and send notifications. Sites use workers for offline support, fast loading, and push messages. The worker is registered from a page with `navigator.serviceWorker.register()` and lives in the browser until it is unregistered.

Service worker abuse is the use of this power for malicious purposes. An attacker may register a worker on a vulnerable origin, serve altered content, sniff credentials, or keep access after the original flaw is patched. Because the worker controls requests, it is a strong position for an attacker.

Basic storage concepts appear in [[Service-Worker-Storage]] and [[Browser-Storage-Overview]]. This note covers the attack and defense side.

### Why workers are powerful

Three properties matter:

- Persistence. A worker stays registered across page loads and browser sessions until removed.
- Interception. It sees fetch events for pages in its scope and can respond with cached data.
- Origin authority. It runs as a script from the site's origin, so same-origin rules apply to it.

A user can close the tab and return days later. If a malicious worker is still active, the attacker's code still controls parts of the page.

### Key terms

- Scope. The set of URLs a worker controls, determined by the script path and an optional scope option.
- Registration. The act of installing a worker for an origin and scope.
- Cache Storage. An API that stores request and response pairs for offline use.
- Update. The browser's process of checking the worker script for changes and installing a new version.
- Fetch event. The event a worker handles to intercept a network request.

## 2. Technical internals

### Registration and scope

```javascript
// Normal registration from a page.
navigator.serviceWorker.register("/sw.js", { scope: "/" })
  .then(() => console.log("worker registered"));
```

The worker script is `/sw.js`. Its default scope is the directory of the script, here the root. The `scope` option can narrow it but not widen it beyond the script path unless the server sends a `Service-Worker-Allowed` header. This rule limits where a worker can act.

```http
Service-Worker-Allowed: /
```

This header permits a script in a subdirectory to control a broader scope. It is useful for real applications and dangerous if an attacker can upload a file to that directory.

### Interception

```javascript
// Worker script that answers every navigation from the cache.
self.addEventListener("fetch", (event) => {
  event.respondWith(
    caches.match(event.request).then((cached) => cached || fetch(event.request))
  );
});
```

This is a normal offline pattern. A malicious worker can reverse the logic and always return attacker-controlled content for selected URLs. Because the response comes from the worker, the page believes it came from the site.

### Cache poisoning

If an attacker can write to Cache Storage through a script they control in the same origin, they can place a fake response under a URL the worker later serves. A common scenario is an XSS that registers a worker and fills the cache. Even after the XSS is fixed, the worker keeps serving the poisoned response until it is removed.

```javascript
// Poisoning step inside an attacker-controlled script in the origin.
const cache = await caches.open("v1");
await cache.put("/account", new Response("<h1>Fake page</h1>", {
  headers: { "Content-Type": "text/html" }
}));
```

The `put` method stores a response for a request. Later, a worker that prefers cache over network serves the fake page.

### Registration hijacking

An attacker can register a worker if they can place a script file on the target origin and run registration code there. Possible causes include an unrestricted file upload, a JSONP endpoint that reflects script content, or a cross-site script inclusion that returns attacker text with a JavaScript content type. Browsers require the worker script to be same-origin and served with a JavaScript MIME type. Those checks stop many attempts, but misconfigured endpoints can satisfy them.

A `Service-Worker-Allowed` header on a broad path increases the impact because a worker in a narrow directory can control the whole site.

### Update hijacking and lifetime

Browsers check for worker updates on navigation and periodically. If the attacker keeps a poisoned worker script on the origin, updates preserve the attack. Removing the injection point is not enough. Defenders must unregister the worker and clear the cache.

### Secure context requirement

Service workers require a secure context. In practice they work on HTTPS and on `localhost`. This reduces the risk on plain HTTP sites but does not help an HTTPS site with a file upload flaw.

## 3. Security analysis

### Threat model

The attacker wants to place or control a service worker on a trusted origin, or to poison the cache that a legitimate worker reads. The attacker may start from XSS, a file upload flaw, or a misconfigured endpoint that reflects JavaScript.

### Root cause

The origin gives a background script long-lived control over network responses. If untrusted code can register that script or write its cache, the trust boundary breaks.

### Prerequisites for exploitation

- A way to place a script on the target origin or to run script there once.
- A registration call with a useful scope.
- A worker that prefers cached or attacker-shaped responses.
- A victim who visits the origin while the worker is active.

### Impact

Persistent content manipulation, credential phishing through fake pages, data exfiltration from requests the worker observes, denial of service by serving broken responses, and survival of the attack after the original bug is fixed. The impact is similar to a persistent man-in-the-middle inside the browser.

### Detection

- Audit `navigator.serviceWorker.register` calls in application code.
- List registered workers in browser devtools under Application, then Service Workers.
- Review file upload endpoints for paths that can serve JavaScript with a script MIME type.
- Check for unexpected `Service-Worker-Allowed` headers.
- Monitor Cache Storage for entries that do not match expected assets.
- Watch for worker script changes in source control and deployment logs.

### Defense layers

1. Serve worker scripts from a dedicated, fixed path with a strict MIME type and no user content.
2. Restrict uploads so user files cannot land in the worker scope or in any path that serves JavaScript.
3. Do not send `Service-Worker-Allowed` unless a specific feature requires it.
4. Use a strict CSP that limits `worker-src` and `script-src` to trusted sources.
5. Prevent XSS with encoding, sanitization, and Trusted Types, because XSS enables registration.
6. Use Subresource Integrity for the worker script where the delivery model allows it.
7. Add an incident step to unregister workers and delete caches after a client-side compromise.
8. Prefer network-first strategies for sensitive pages such as login and account settings.

### Limitations

CSP does not help if the worker script is served from an allowed origin but contains attacker content. A strict scope limits reach but does not stop abuse inside it. Browsers cache worker scripts aggressively, so a fix may not take effect until the worker updates or is unregistered.

## 4. Practical implementation

This local demo requires a page and a worker on `127.0.0.1`. It shows registration, a benign interception, and how to remove the worker.

```javascript
// sw.js - benign local worker that adds a header to a dummy response.
self.addEventListener("install", (event) => {
  self.skipWaiting();
});

self.addEventListener("activate", (event) => {
  event.waitUntil(self.clients.claim());
});

self.addEventListener("fetch", (event) => {
  // Only handle one dummy path so the rest of the site is untouched.
  if (event.request.url.includes("/dummy")) {
    event.respondWith(new Response("worker served this response", {
      headers: { "Content-Type": "text/plain" }
    }));
  }
});
```

`skipWaiting` and `clients.claim` make the new worker take control quickly. The fetch handler responds only to URLs containing `/dummy`. In a malicious worker, this handler could respond to account pages instead.

```html
<!-- index.html on 127.0.0.1:8050 -->
<!doctype html><html><body>
<h1>Service worker lab</h1>
<button id="reg">Register</button>
<button id="unreg">Unregister and clear caches</button>
<script>
  document.getElementById("reg").onclick = () =>
    navigator.serviceWorker.register("/sw.js", { scope: "/" });

  document.getElementById("unreg").onclick = async () => {
    const regs = await navigator.serviceWorker.getRegistrations();
    for (const reg of regs) { await reg.unregister(); }
    const names = await caches.keys();
    for (const name of names) { await caches.delete(name); }
    console.log("workers and caches cleared");
  };
</script>
</body></html>
```

The first button registers the worker. The second button is the recovery step: it unregisters every worker for the origin and deletes all caches. This is also the step you take after an incident.

```bash
python -m http.server 8050 --bind 127.0.0.1
```

Because the origin is `localhost` or `127.0.0.1`, the browser treats it as a secure context and allows service workers. Open the page, register, then visit `/dummy` and observe the plain text response. Use the second button to clean up.

> [!note]+ Illustrative output
>
> The response string is produced by the local worker you wrote. It is not captured browser evidence. Verify in your own browser before relying on it.

## 5. Advanced topics

### Worker-specific CSP

The `worker-src` directive controls which URLs may be used as workers. When it is absent, the browser falls back to `child-src` and then `script-src`. Setting it explicitly removes that fallback chain. See [[CSP-Directives]].

```http
Content-Security-Policy: default-src 'self'; worker-src 'self'; script-src 'self'
```

### Cross-origin isolation

A worker can share a browsing context group with its clients. Cross-origin isolation headers affect which documents can join that group and which APIs are available. This matters for attacks that use high-resolution timers inside a worker. See [[Spectre-and-Browser-Isolation]].

### Incident response checklist

After a confirmed client-side compromise, remove the injection point, unregister workers, delete caches, rotate sessions, and force a rebuild of assets. Test with a fresh browser profile because an old profile may still hold a worker registration. Record each step in your lab notes.

## Summary

A service worker is a long-lived script that can control requests. Abuse needs a registration point or cache write, often from XSS or an upload flaw. Defend with fixed script paths, strict MIME types, careful scope, CSP, XSS prevention, and a cleanup procedure that unregisters workers and clears caches.

## Worked Case Study: An Upload Endpoint That Served JavaScript

A site lets users upload files to `/uploads/` and serves them with a JavaScript content type. An attacker uploads a file that contains a worker script. A separate reflected-script endpoint lets the attacker call `navigator.serviceWorker.register('/uploads/payload.js', {scope: '/'})` in the site's origin. The worker takes control of the root scope. Months later the upload bug is fixed, but the worker remains and still serves altered pages.

```mermaid
flowchart TD
  U["Attacker uploads script file"] --> R["Reflected script call registers worker"]
  R --> C["Worker controls root scope"]
  C --> F["Fetch events return altered content"]
  F --> P["Victims see fake pages"]
  U -.-> MT["Strict MIME type blocks script serving"]
  R -.-> XSS["XSS prevention blocks registration"]
  C -.-> SWA["Remove Service-Worker-Allowed header"]
  F -.-> IC["Incident cleanup unregisters worker"]
```

The last dotted arrow is important. Removing the original bug does not remove an existing worker. Incident response must unregister workers and delete caches explicitly.

### Local reproduction limits

This lab does not reproduce file upload abuse. It registers a benign worker from a fixed path. To study the attack safely, use a disposable container with a dummy upload endpoint and no outside network. Never point a registration payload at a real site.

## Detection and Response

Detection signals include a new worker script at an unexpected path, a `Service-Worker-Allowed` header on a broad path, and cache entries that do not match deployed asset hashes. Browser devtools lists all registrations for an origin. Add a startup assertion in your application that checks for unexpected registrations and logs them.

Response steps:

1. Remove the registration point, such as the upload flaw or reflected script.
2. Unregister every worker for the origin.
3. Delete Cache Storage entries for the origin.
4. Rotate sessions because the worker may have observed requests.
5. Test with a fresh browser profile.

Skipping step five can leave a worker alive in an old profile.

## Advanced Considerations

### Update behavior

Browsers check the worker script on navigation and on a periodic timer. A byte-for-byte identical script does not trigger an update. If an attacker controls the script file, they can keep a malicious version active by preventing changes. Defenders should treat the worker script as a critical asset with deployment review and integrity checks.

### Scope arithmetic

The maximum scope of a worker is the directory of its script path, unless the server sends `Service-Worker-Allowed`. A script at `/assets/sw.js` cannot normally control `/account`. If you find a broad `Service-Worker-Allowed` header, confirm that the script location is trusted and immutable.

### Interaction with CSP

The `worker-src` directive limits worker script URLs. When it is missing, the browser falls back to other directives, which may be broader. Set it explicitly on pages that register workers. Combine with Trusted Types where the registration URL comes from data. See [[Trusted-Types-CSP]].

### Common mistakes

- Serving user uploads from a path inside the worker scope.
- Assuming HTTPS alone prevents registration. It does not.
- Forgetting to clear caches during incident response.
- Registering a worker from a content delivery network that you do not control.
- Using a network-first strategy for a login page and serving a cached fake form.

## Summary Table

|Control|Blocks registration|Limits impact|
|---|---|---|
|Fixed script path|Yes|Yes|
|Strict MIME type|Yes|No|
|Narrow scope|No|Yes|
|worker-src CSP|Yes|No|
|XSS prevention|Yes|No|
|Cleanup procedure|No|Yes after compromise|

Use several rows. A worker is persistent, so recovery controls matter as much as prevention.

## Extended Discussion

### Worker Lifecycle in Detail

Registration creates a record that maps an origin and scope to a script URL. Installation runs the install event handler. Activation runs the activate handler, often with `clients.claim` to take control of existing pages. The fetch event then intercepts requests in scope. Updates check the script bytes and install a new version if they differ, but the old version keeps serving until the new one activates.

This lifecycle matters for defense. A page can be registered during one visit and controlled during a later visit. A fix to the page does not unregister the worker. A fixed script file does not activate until the browser detects the change. Recovery must be explicit and verified in a fresh profile.

### Cache Storage as a Persistence Layer

Cache Storage is separate from the HTTP cache and from localStorage. A worker can write responses under arbitrary request URLs. If a worker prefers cached responses, a poisoned entry controls what the page sees even when the network is healthy. Defenders should treat cache entries as part of the attack surface and delete them during incident response.

### Registration Prerequisites in Practice

To register a worker, an attacker needs same-origin script and a script URL that the browser accepts as JavaScript. Common enablers include file uploads that preserve script content types, JSONP endpoints that reflect text, and reflected XSS. The browser also requires a secure context, which means HTTPS or localhost. These checks stop many attempts but not a determined attacker with a same-origin flaw.

### Scope and Path Rules

A worker script at `/static/sw.js` has a default maximum scope of `/static/`. To control `/`, the server must send `Service-Worker-Allowed: /`. This header is a deliberate expansion of trust. Review every occurrence. If a worker only needs to cache static assets, keep its scope narrow so it cannot observe account requests.

### Testing Matrix

|Check|Expected safe result|
|---|---|
|Worker path is fixed and immutable|No user content can change it|
|Script response has a JavaScript MIME type|No HTML or JSON served as script|
|No broad Service-Worker-Allowed|Scope stays narrow|
|worker-src CSP set|Foreign worker URL blocked|
|Cleanup unregisters and clears caches|Fresh profile shows no worker|

Verify each row in devtools. Record the worker script URL and scope as evidence.

### Self-Check Questions

1. Why does fixing the injection point not remove a worker? The registration persists independently.
2. What does `clients.claim` do? It lets a new worker control pages that were already open.
3. Why is a narrow scope useful? It limits which requests the worker can observe.
4. Does HTTPS prevent malicious workers? No. It is a prerequisite, not a defense.
5. What does `worker-src` add? It restricts where worker scripts may be loaded from.

### Operational Guidance

Treat worker script files as critical assets with code review and deployment control. Add a check that alerts when a registration call appears in new client code. Document an incident runbook that includes unregistering workers, deleting caches, rotating sessions, and testing in a fresh profile. Rehearse the runbook once in a lab so the team knows the steps.

## Key Takeaways

A service worker is persistent code with request-interception power. Abuse needs a registration point and a script the browser accepts from the origin. Common enablers are upload flaws, reflected script, and cross-site script inclusion. The impact lasts after the original bug is fixed, because registrations and caches persist.

Defend with fixed worker paths, strict MIME types, narrow scopes, explicit `worker-src`, XSS prevention, and a reviewed incident runbook. Treat `Service-Worker-Allowed` as a deliberate expansion of trust. Delete caches and unregister workers during response, then verify in a fresh browser profile. Monitor for unexpected registrations and cache entries that do not match deployed assets.

Test the benign worker on `127.0.0.1` and record the scope shown in devtools. A narrow scope limits what the worker can observe, which reduces impact even if registration succeeds. The lab never uses a hostile payload against a real origin.

## References

- [Service Worker API](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [Service Workers](https://www.w3.org/TR/service-workers/) — World Wide Web Consortium. Accessed 2026-11-26.
- [Service Worker Security](https://www.w3.org/TR/service-workers/#security-considerations) — World Wide Web Consortium. Accessed 2026-11-26.
- [Using Service Workers](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API/Using_Service_Workers) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [Content Security Policy Level 3: worker-src](https://www.w3.org/TR/CSP3/#directive-worker-src) — World Wide Web Consortium. Accessed 2026-11-26.
