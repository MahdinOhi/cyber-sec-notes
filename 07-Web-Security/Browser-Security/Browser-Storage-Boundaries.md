---
title: Browser Storage Boundaries
aliases:
  - Browser Storage
  - Web Storage Boundaries
tags:
  - web-security
  - browser
  - storage
  - cookies
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Browser Storage Boundaries

Browsers give web applications several places to store data. Each mechanism has its own scope, lifetime, and security rules. Understanding those boundaries explains what one site can read and what it cannot. This note covers cookies, Web Storage, IndexedDB, the Cache API, and modern partitioning. The origin rules are in [[Origin-Definition]] and the policy is in [[Same-Origin-Policy]].

> [!info]+ Key idea
>
> Storage is scoped by origin or by domain and path, depending on the mechanism. Script from one origin cannot read another origin's storage. Cookies are the exception with domain and path rules, and that is why they matter for cross-site attacks.

## Fundamentals

### Storage mechanisms

The browser offers several storage areas.

- Cookies are small name-value pairs sent with HTTP requests. They have domain, path, expiry, `Secure`, `HttpOnly`, and `SameSite` attributes.
- Web Storage includes `localStorage` and `sessionStorage`. They hold strings scoped to an origin.
- IndexedDB is a structured database scoped to an origin.
- The Cache API stores request and response pairs for service workers.
- Credential managers and autofill stores hold credentials under browser control.
- The file system access API can grant file handles with explicit user permission.

Each mechanism has different persistence and access rules. Choose the one that matches the data and the lifetime needed.

> [!note+] Cross-domain link
>
> Cookie-based sessions and secure cookie attributes are covered in the Authentication Security folder. This note focuses on browser boundaries rather than session design.

### Scope rules

Web Storage and IndexedDB are scoped to origins. A page at `https://example.com` cannot read `localStorage` from `https://api.example.com` or from `http://example.com`. Cookies are scoped to a domain and path. A cookie set for `example.com` can be sent to `www.example.com` unless the `Domain` attribute restricts it. This difference explains why cookies participate in cross-site request forgery while `localStorage` does not get attached automatically.

### Terminology

- Partitioning (splitting storage so that a third-party context gets a separate area).
- First-party context (storage accessed in a top-level site context).
- Third-party context (storage accessed from an embedded cross-site context).
- HttpOnly (a cookie attribute that blocks JavaScript access).
- Secure (a cookie attribute that limits transmission to HTTPS).
- SameSite (a cookie attribute that limits cross-site sending).

## Technical internals

### Comparison of storage mechanisms

| Mechanism | Scope | Lifetime | Sent with requests | Script access |
|---|---|---|---|---|
| Cookies | Domain and path | Session or explicit expiry | Yes, automatically | Yes unless HttpOnly |
| localStorage | Origin | Until cleared by user or script | No | Yes |
| sessionStorage | Origin and tab | Until tab closes | No | Yes |
| IndexedDB | Origin | Until cleared | No | Yes |
| Cache API | Origin | Until cleared or evicted | No | Via service worker |
| Credential store | Browser managed | User controlled | No | Permission-gated |

The table shows why cookies are special. They are the only common store that is automatically attached to requests. That makes them useful for sessions and dangerous for cross-site attacks.

### Origin partitioning in practice

Storage abstraction hides partitions. A page calls `localStorage.setItem`, and the browser writes to the partition for that origin and top-level site. Two tabs from the same origin share the partition. A cross-site iframe may get a different partition even though it uses the same API.

The diagram below shows storage partitions for a page with a third-party frame.

```mermaid
flowchart TD
  Top["Top level site example.com"] --> LS["localStorage origin example.com"]
  Top --> IDB["IndexedDB origin example.com"]
  Top --> Cookie["Cookies for example.com"]
  Top --> Frame["Third party frame tracker.net"]
  Frame --> P1["Partitioned storage key"]
  P1 --> P2["Top level site plus frame origin"]
  Cookie --> Req["Automatic cookie on requests"]
  LS --> NoReq["Not sent with requests"]
  Req --> SameSite["SameSite attribute decides cross site send"]
```

Read the diagram as a set of separate buckets. Top-level storage belongs to the top-level origin. A third-party frame receives a partitioned bucket keyed by both the frame origin and the top-level site. Cookies still travel with requests, subject to SameSite rules.

### Cookie attributes and boundaries

- `Secure` prevents transmission over plain HTTP.
- `HttpOnly` prevents JavaScript from reading the cookie, which limits cross-site scripting impact.
- `SameSite=Strict` blocks sending on cross-site requests.
- `SameSite=Lax` allows sending on top-level navigations but not on many subrequests.
- `SameSite=None` allows cross-site sending and requires `Secure`.
- `Domain` broadens scope to subdomains.
- `Path` limits scope to a path prefix.

Modern browsers treat cookies without a SameSite attribute as Lax by default. A cookie that needs cross-site sending must set `SameSite=None; Secure`.

### Storage eviction and limits

Browsers limit storage size and may evict data under pressure. Applications must handle quota errors. Service workers and the Cache API are subject to eviction. Do not assume stored data is permanent. Critical state belongs on the server.

## Security analysis

### Threat model

The attacker wants to read or write storage belonging to another site, or to abuse automatic cookie sending. Prerequisites for direct reads are a same-origin script flaw or a browser bug. Prerequisites for cookie abuse are simply that the user visits the attacker's page.

The attack surface includes cookie scope, cross-site requests, injected script, and shared devices.

### Impact

- Session theft through cookies readable by script.
- Cross-site request forgery through automatic cookie sending.
- Data leakage through overly broad cookie domains.
- Persistent malicious data in `localStorage` after a page compromise.
- Tracking through unpartitioned third-party storage.

### Detection

1. Inspect cookie attributes in browser developer tools.
2. Check that session cookies are `HttpOnly` and `Secure`.
3. Review `SameSite` settings for cross-site needs.
4. Search code for sensitive data stored in `localStorage`.
5. Verify that storage access from a different origin fails.
6. Check that logout clears client-side stores.

> [!warning]+ Safety boundary
>
> Inspect only your own lab browser and local applications. Do not read storage from real sites.

### Prevention principles

1. Keep sessions in server-side state referenced by an HttpOnly cookie.
2. Do not store tokens or passwords in `localStorage` unless the design requires it and the risk is accepted.
3. Set `Secure`, `HttpOnly`, and appropriate `SameSite` on cookies.
4. Use narrow `Domain` and `Path` values.
5. Clear sensitive client data on logout.
6. Treat all stored data as untrusted when reading it back.

## Practical implementation

### Reading storage from a local page

```javascript
// Lab demonstration of origin-scoped Web Storage.
localStorage.setItem("labKey", "labValue");
console.log(localStorage.getItem("labKey"));

try {
  const value = window.localStorage.length;
  console.log("entries in this origin", value);
} catch (error) {
  console.log("Storage blocked:", error.name);
}
```

Explain the code. The script writes and reads a value in the current origin. It then reads the number of entries. Prerequisites are a local page. Expected output is the stored value and a count. Security implication: the same call from a different origin reaches a different store. A common error is assuming all tabs share all data; only same-origin partitions are shared. Verify by opening a page on another port and confirming the key is absent.

### Setting a secure cookie in Python

```python
# Secure cookie attributes in a local Flask lab.
from flask import Flask, make_response

app = Flask(__name__)

@app.get("/set")
def set_cookie():
    response = make_response("ok")
    response.set_cookie(
        "session",
        "LAB_DUMMY_VALUE",
        httponly=True,
        secure=True,
        samesite="Lax",
        max_age=1800,
    )
    return response
```

Explain the code. The cookie is HttpOnly so script cannot read it. Secure limits it to HTTPS. SameSite Lax reduces cross-site sending. The lifetime is 30 minutes. Prerequisites are Flask 3.x and a local HTTPS setup for `Secure` to work. Expected output is a `Set-Cookie` header with the attributes. Security implication: these attributes are the core cookie defenses. A common error is setting `SameSite=None` without `Secure`. Verify with `curl -I` on the local lab.

### Checking storage isolation with two origins

```javascript
// Page at http://127.0.0.1:8000 tries to reach another origin's frame storage.
const frame = document.getElementById("other");
try {
  console.log(frame.contentWindow.localStorage.length);
} catch (error) {
  console.log("Cross-origin storage blocked:", error.name);
}
```

Purpose: the script tries to read the storage of a cross-origin frame. The Same-Origin Policy blocks it. Dependencies are two local servers and an iframe. Expected output is a console error name. Security implication: storage boundaries follow origin rules. A common error is assuming a shared registrable domain grants access. Verify by loading a same-origin frame and observing success.

## Advanced topics

### Storage Access API

Some browsers expose a Storage Access API that lets an embedded cross-site frame request access to its first-party storage after a user interaction. This is a controlled relaxation designed to balance privacy and functionality. Treat it as an explicit permission, not a default.

### Third-party cookie deprecation

Browser vendors have been limiting third-party cookies. This changes tracking and some authentication flows. Applications that relied on cross-site cookies for single sign-on need to migrate to approaches that use top-level navigation and token exchange. Plan for continued change rather than a fixed state.

### Relationship to CORS and credentials

CORS controls whether script can read a cross-origin response. Credentialed requests control whether cookies are sent on cross-origin calls. Storage boundaries control where data lives. These are three different mechanisms that are often confused. See [[Credentialed-Requests]] and [[Access-Control-Credentials]].

## Common mistakes and misconceptions

1. Storing session tokens in `localStorage` without accepting cross-site scripting risk.
2. Assuming a cookie set for `example.com` is unavailable to `api.example.com`.
3. Believing SameSite blocks all cross-site requests. It controls cookie sending, not request sending.
4. Treating Web Storage as permanent. Browsers can clear it.
5. Assuming third-party frames share first-party storage. Partitioning prevents this.

## Summary

Browser storage is divided into origin-scoped stores and domain-scoped cookies. Web Storage and IndexedDB follow origin rules. Cookies are sent automatically with requests and use domain, path, Secure, HttpOnly, and SameSite attributes. Modern browsers partition third-party storage. Keep sessions in HttpOnly cookies and treat all stored data as untrusted on read.


## Review questions with worked answers

Question one. Which storage is scoped by origin? localStorage, sessionStorage, IndexedDB, and the Cache API.

Question two. How are cookies scoped? By domain and path, with attributes for transport and cross-site behavior.

Question three. Why are cookies attached to requests automatically? They were designed as a state mechanism for HTTP, which has no built-in session.

Question four. What does HttpOnly do? It prevents JavaScript from reading the cookie. It limits cross-site scripting impact.

Question five. What does SameSite Lax do? It allows sending on top-level safe navigations but blocks many cross-site subrequests.

Question six. Does partitioning give a third-party frame its first-party storage? No. It receives a separate bucket keyed by both origins.

## Extended scenario: choosing a storage mechanism

A team needs to store a theme preference. localStorage is appropriate because it is origin-scoped and persistent. A session identifier should be in an HttpOnly cookie, not localStorage, because script should not read it. A large structured dataset belongs in IndexedDB. Temporary request caches belong in the Cache API with a service worker.

Sensitive data should not be stored in the browser at all if it can be kept on the server. Every stored value is a target for injected script or a compromised device. Minimize what leaves the server.

## Extended scenario: clearing state on logout

A logout handler removes the server-side session and expires the cookie. It also clears localStorage keys that held user data. It unregisters the service worker and deletes caches. Without these steps, a shared device retains data after logout. Test in a local browser by logging out and inspecting storage.

```javascript
// Illustrative local cleanup for a lab logout flow.
async function localLogout() {
  localStorage.removeItem("labProfile");
  sessionStorage.clear();
  if ("caches" in window) {
    const keys = await caches.keys();
    await Promise.all(keys.map((k) => caches.delete(k)));
  }
}
```

Explain the code. The function removes a known key, clears session storage, and deletes cache stores. Dependencies are a browser. Expected output is empty local stores. Security implication: server logout alone does not clear client data. A common error is forgetting caches created by a service worker. Verify in the lab.

## Extended scenario: third-party access

An embedded frame requests access to its first-party storage through the Storage Access API. The browser may prompt the user or apply a policy. The application must work when access is denied. Treat the permission as optional. Never design a flow that breaks completely without it.

## Extended scenario: cookie domain breadth

A cookie set for example.com is sent to all subdomains. A compromised or user-controlled subdomain can read or influence that cookie unless it is HttpOnly. Narrow the Domain attribute where possible. Audit subdomains that could become untrusted.

## Extended scenario: quota handling

A browser may evict stored data under pressure. An application that assumes permanent storage will fail. Handle quota errors, keep critical state on the server, and treat cached data as reconstructible. Test with a deliberately small quota in a lab browser if the platform allows it.

## Final notes

Storage boundaries follow origin rules except for cookies, which use domain and path. Cookies are sent automatically and therefore affect cross-site attacks. Partitioning limits third-party storage. Keep sessions in HttpOnly cookies, avoid sensitive local data, and clear state on logout.


## Final review notes

Storage boundaries matter because browsers remember state across requests. Web Storage and IndexedDB follow origin rules. Cookies follow domain and path rules and are sent automatically. That automatic behavior is why cookies are central to cross-site attacks and why SameSite exists.

Keep session state on the server behind an HttpOnly cookie. Avoid storing tokens in localStorage unless the threat model accepts cross-site scripting risk. Clear local data, caches, and service worker registrations on logout. Narrow the cookie Domain attribute. Partitioning limits third-party access but is not a substitute for careful design.

Storage is not permanent. Browsers clear it under pressure or by user action. Applications must handle quota errors and treat cached data as reconstructible. Test storage isolation with two local origins and verify that a cross-origin frame cannot read the first-party store.


## Extended Q&A for storage scope

Why is localStorage scoped to an origin? So that one site cannot read another site's data. The browser keys the store by the serialized origin. A different port or scheme gets a different store.

Does sessionStorage differ? It is also origin-scoped but is tied to a tab session. A new tab does not share it. It is cleared when the tab closes.

Why are cookies sent automatically? HTTP is stateless, and cookies were designed to carry state between requests. The browser attaches them based on domain, path, and SameSite rules. Script does not need to add them.

What does HttpOnly protect against? Cross-site scripting reading the session cookie. It does not prevent the browser from sending the cookie. SameSite and CSRF tokens address sending.

What does SameSite=None require? The Secure attribute. A cookie without Secure is rejected when SameSite is None. Use it only when a cross-site flow genuinely needs the cookie.

What is storage partitioning? The browser keys third-party storage by both the frame origin and the top-level site. A tracker cannot use the same store across unrelated top-level sites. This limits cross-site tracking.

Should tokens be stored in localStorage? Only if the design accepts that cross-site scripting can read them. An HttpOnly cookie is safer for session identity. A short-lived access token in memory is another option. Choose based on the threat model.

What should happen on logout? Invalidate the server session, expire the cookie, clear local keys, delete caches, and unregister service workers. A partial logout leaves data on shared devices.

## Extended scenario: a storage audit

A team audits its application storage. It finds a session token in localStorage, a cookie without SameSite, and a cache created by a service worker that is not cleared on logout. It fixes all three. The token moves to an HttpOnly cookie. The cookie gets Secure, HttpOnly, and Lax. The logout flow clears caches.

The audit records where each value lives and why. New features must update the record. A quarterly review checks that the record matches the code. This is a small process that prevents sensitive data from accumulating in client storage.


## Final note on storage scope

Web Storage and IndexedDB follow origin rules. Cookies follow domain and path rules and are sent automatically. That automatic behavior is why cookies matter for cross-site attacks. Partitioning gives third-party frames a separate bucket. Storage can be cleared by the browser, so critical state belongs on the server.

Keep sessions in HttpOnly cookies with Secure and appropriate SameSite. Avoid sensitive values in localStorage. Clear local data, caches, and service worker registrations on logout. Narrow the cookie Domain attribute. Cite MDN for Web Storage and cookies, the WHATWG web storage section, RFC 6265, and OWASP, and record the access date for each.


## Closing paragraph

Storage is a record of trust decisions. Web Storage and IndexedDB follow origins. Cookies follow domains and paths and travel with requests. Partitioning limits third-party access. Every value left in the browser is available to script in that origin or to a user with device access. Keep sensitive state on the server, protect session cookies, clear local data on logout, and handle quota errors. The browser can clear storage at any time. Cite the WHATWG web storage section, MDN, RFC 6265, and OWASP above, and record the access date for each.


## Last note on storage decisions

Storage decisions are trust decisions. Web Storage and IndexedDB are keyed by origin, so a different scheme, host, or port gets a separate store. Cookies are keyed by domain and path and are sent with requests automatically. That automatic behavior is what makes cookies useful for sessions and dangerous for cross-site attacks. Partitioning gives third-party frames a separate bucket, which limits tracking across unrelated top-level sites.

Every value in browser storage is available to script running in that origin, or to a user with access to the device. Keep sensitive state on the server. Use an HttpOnly cookie for session identity so script cannot read it. Add Secure and a deliberate SameSite value. Avoid placing tokens in localStorage unless the threat model explicitly accepts cross-site scripting risk. Clear local keys, caches, and service worker registrations on logout. Narrow the Domain attribute so a compromised subdomain does not inherit a parent cookie.

Storage is not permanent. Browsers clear it under pressure and users clear it manually. Applications must handle quota errors and treat cached data as reconstructible. Test isolation with two local origins and confirm that a cross-origin frame cannot read the first-party store. Cite the WHATWG web storage section, MDN for Web Storage and cookies, RFC 6265, and the OWASP session management cheat sheet. Record the access date for each source above.

## References

- [MDN: Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API) — Mozilla. Accessed 2026-11-26.
- [MDN: Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies) — Mozilla. Accessed 2026-11-26.
- [MDN: IndexedDB API](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) — Mozilla. Accessed 2026-11-26.
- [WHATWG HTML Living Standard: Web storage](https://html.spec.whatwg.org/multipage/webstorage.html) — WHATWG. Accessed 2026-11-26.
- [RFC 6265: HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265) — IETF. 2011. Accessed 2026-11-26.
- [MDN: Storage Access API](https://developer.mozilla.org/en-US/docs/Web/API/Storage_Access_API) — Mozilla. Accessed 2026-11-26.
- [Chrome Privacy Sandbox documentation](https://privacysandbox.com/) — Google. Accessed 2026-11-26.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
