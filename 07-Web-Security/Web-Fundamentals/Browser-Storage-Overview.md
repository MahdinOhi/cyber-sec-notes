---
title: Browser Storage Overview
aliases:
  - Web Browser Storage
  - Client-Side Storage
tags:
  - web-security
  - web-fundamentals
  - browser
  - storage
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Browser Storage Overview

> [!info]+ Key idea
>
> Browsers offer several places to store data on the client: cookies, localStorage, sessionStorage, IndexedDB, and caches. Each has different lifetime, scope, and script access rules. Session identifiers belong in HttpOnly cookies; anything placed in script-readable storage can be stolen by injected script.

## 1. Introduction and Fundamentals

A browser can keep data on the user's device. This enables features such as remembering a login, saving a draft, or working offline. The available mechanisms differ in how long data lasts, which origins can read it, and whether JavaScript can access it.

Cookies are small text values sent automatically with requests to a matching origin. They can be read by script unless marked HttpOnly, and they can be restricted to HTTPS with the Secure attribute. localStorage stores larger amounts of text per origin with no automatic expiry. sessionStorage is similar but lasts only for the tab session. IndexedDB is a structured database for larger data. The Cache Storage API stores network responses for offline use.

Security depends on choosing the right mechanism. A session identifier in localStorage is readable by any script running in the origin, including injected script. The same identifier in an HttpOnly cookie is hidden from script but still sent with requests. Neither choice removes the need for server-side validation.

Key terms include origin (the combination of scheme, host, and port), attribute (a cookie option such as Secure), persistence (whether data survives a browser restart), quota (a storage size limit), and eviction (automatic removal of stored data under pressure).

## 2. Storage Mechanisms

The following diagram groups the mechanisms by lifetime and access.

```mermaid
flowchart TD
  A["Browser storage"] --> B["Cookies: sent with requests"]
  A --> C["localStorage: persistent per origin"]
  A --> D["sessionStorage: per tab session"]
  A --> E["IndexedDB: structured database"]
  A --> F["Cache Storage: response objects"]
  B --> G["HttpOnly hides from script"]
  C --> H["Readable by script in origin"]
  D --> H
  E --> H
  F --> H
```

In the diagram, cookies are unique because they are automatically attached to requests and can be hidden from script. The other mechanisms are script-readable and do not travel with requests unless code explicitly sends their contents.

### 2.1 Cookies

A cookie has a name, a value, and attributes. `Domain` controls which hosts receive it. `Path` limits which paths. `Secure` restricts it to HTTPS. `HttpOnly` blocks JavaScript access. `SameSite` limits cross-site sending. `Max-Age` and `Expires` set lifetime.

### 2.2 localStorage and sessionStorage

Both are key-value text stores accessed through JavaScript. localStorage persists until cleared. sessionStorage is tied to a browsing context and disappears when the tab closes. Neither is available to server code directly, so an application must send values explicitly.

### 2.3 IndexedDB

IndexedDB stores structured data with indexes and transactions. It suits offline applications. Its API is asynchronous and more complex than localStorage. It is still script-readable within the origin.

### 2.4 Cache Storage

The Cache Storage API stores Request and Response pairs for service workers. It enables offline behavior. Cached responses may contain sensitive data, so service worker code must check before serving them.

## 3. Technical Internals

### 3.1 Origin Scoping

Storage is partitioned by origin. A page from `https://a.example.com` cannot read storage belonging to `https://b.example.com`. Scheme matters too, so an HTTP origin has separate storage from HTTPS. Ports also form part of the origin in most browsers.

### 3.2 Cookie Attributes in Detail

The `SameSite` attribute has values `Strict`, `Lax`, and `None`. `None` requires `Secure`. `Lax` sends the cookie on top-level navigations but not on cross-site subrequests, which reduces CSRF risk. `Strict` withholds it on cross-site navigation entirely.

### 3.3 Quotas and Eviction

Browsers limit storage per origin. When space is low, the browser may evict data. Applications must handle missing values gracefully. A service worker that assumes a cached response exists will fail after eviction.

### 3.4 Storage and Privacy

Browsers may partition storage further to limit tracking. Third-party cookies are being restricted or removed. Developers should not depend on cross-site storage for core behavior.

## 4. Security Analysis

### 4.1 Threat Model

An attacker who achieves script execution in an origin can read all script-readable storage for that origin. They can also write to it, which enables persistence across visits. An attacker on the network can capture cookies that lack the Secure attribute.

### 4.2 Common Vulnerabilities

Storing a token in localStorage turns XSS into token theft. A cookie without HttpOnly is readable by injected script. A cookie without Secure leaks over HTTP. A broad Domain attribute allows a subdomain to set or read cookies for the parent. Cached responses may expose data to another user on a shared device.

### 4.3 Detection and Prevention

Detection inspects cookies and storage in developer tools and reviews code for storage API usage. Prevention puts session identifiers in HttpOnly, Secure, SameSite cookies, avoids storing secrets in script-readable storage, validates ownership of cached data, and clears sensitive data on logout.

## 5. Practical Implementation

### 5.1 Setting a Secure Cookie

```http
Set-Cookie: sessionid=random-value; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=1800
```

Purpose: define a session cookie with protective attributes. `HttpOnly` blocks script access. `Secure` requires HTTPS. `SameSite=Lax` limits cross-site sending. `Max-Age` bounds lifetime. Dependencies: a server over HTTPS. Expected behavior: the browser stores the cookie and sends it on same-site requests. Verification: inspect the Applications panel in developer tools.

### 5.2 A Vulnerable and Secure Token Location

The vulnerable example stores a token in localStorage.

```javascript
localStorage.setItem('access_token', token);
```

The secure example relies on a cookie that script cannot read.

```http
Set-Cookie: sessionid=random-value; HttpOnly; Secure; SameSite=Lax
```

Purpose: contrast script-readable and script-hidden storage. An injected script can read the first value with one line. It cannot read the HttpOnly cookie. Security implication: the cookie is still sent automatically, so CSRF defenses remain necessary. Verification: run `document.cookie` in the console and confirm the session cookie is absent.

### 5.3 Reading Storage in DevTools

```javascript
console.log('localStorage keys:', Object.keys(localStorage));
console.log('sessionStorage keys:', Object.keys(sessionStorage));
console.log('cookies visible to script:', document.cookie);
```

Purpose: inventory what an injected script could read. Dependencies: a browser console. Expected output is illustrative lists. Security implication: any secret in these lists is exposed to XSS. Verification: compare with the application's intended storage policy.

### 5.4 Django Secure Session Settings

```python
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_SECURE = True
SESSION_COOKIE_SAMESITE = "Lax"
SESSION_EXPIRE_AT_BROWSER_CLOSE = False
```

Purpose: apply cookie protections in Django. The first three settings map to the attributes above. The last sets a session cookie lifetime behavior. Dependencies: Django. Expected behavior: responses carry the attributes. Verification: inspect Set-Cookie headers.

## 6. Advanced Topics

### 6.1 Storage Partitioning

Browsers increasingly partition storage by top-level site to prevent cross-site tracking. A third-party iframe may get a separate store. This changes how embedded applications behave and reduces some tracking risks.

### 6.2 Service Worker Caches

A service worker can serve cached responses before network requests. If a cached response contains user-specific data, another user of the same browser profile might see it. Key caches by user or clear them on logout.

### 6.3 Storage and Incident Response

After an XSS incident, stored data may be poisoned. Clearing localStorage, IndexedDB, and caches for the affected origin is part of recovery. Cookies should be rotated server-side rather than merely deleted in the browser.

## 7. Common Mistakes and Misconceptions

Believing localStorage is private because it is per origin ignores XSS.

Assuming HttpOnly prevents all cookie abuse ignores CSRF.

Using a broad Domain attribute exposes the cookie to subdomains.

Assuming cached data is current ignores eviction and staleness.

Treating storage clearing as session revocation is wrong; the server must invalidate the session.

## 8. Worked Example: Auditing Storage

### 8.1 The Inventory

| Mechanism | Content | Script readable | Decision |
|---|---|---|---|
| Cookie sessionid | Session identifier | No, HttpOnly | Keep |
| localStorage token | Access token | Yes | Move to cookie |
| localStorage theme | Theme name | Yes | Acceptable |
| IndexedDB drafts | Text drafts | Yes | Acceptable |
| Cache Storage | API responses | Yes | Scope by user |

### 8.2 The Migration

```javascript
localStorage.removeItem('access_token');
```

Purpose: remove a token from script-readable storage during migration. Dependencies: a browser. Expected behavior: the value is gone. Security implication: removal alone does not revoke a token; the server must invalidate it. Verification: confirm the key is absent and the application still authenticates via the cookie.

### 8.3 Review Checklist

- Are session identifiers in HttpOnly cookies?
- Are cookies Secure and SameSite?
- Is any secret in localStorage or IndexedDB?
- Are cached responses scoped by user?
- Is sensitive storage cleared on logout?

> [!important+] Script-readable storage is public to the origin
>
> Any script that runs in the origin, including injected script, can read it. Plan storage with that assumption.

## 9. Applied Storage Review

### 9.1 Inventory Script

```javascript
function inventory() {
  return {
    cookies: document.cookie,
    localStorage: Object.keys(localStorage),
    sessionStorage: Object.keys(sessionStorage)
  };
}
console.table(inventory());
```

Purpose: list all script-readable storage for the current origin. `console.table` formats the result. Dependencies: a browser console. Expected output is illustrative keys. Security implication: any secret in this list is available to injected script. Verification: compare the list with the application's data policy.

### 9.2 IndexedDB Considerations

IndexedDB stores structured records and can hold larger data than localStorage. It is asynchronous and scoped by origin. A service worker and a page in the same origin share it. Sensitive records should be encrypted or avoided, because script in the origin can read them.

### 9.3 Cache Storage and Users

```javascript
caches.keys().then(keys => console.log(keys));
```

Purpose: list cache names created by service workers. Dependencies: a browser with Cache Storage. Expected output is illustrative names. Security implication: a cache that stores user-specific responses may leak them to another user of the same profile. Verification: include the user identifier in cache names or clear caches on logout.

### 9.4 Mechanism Comparison

| Mechanism | Lifetime | Sent with requests | Script readable |
|---|---|---|---|
| Cookie | Configurable | Yes | Only without HttpOnly |
| localStorage | Persistent | No | Yes |
| sessionStorage | Tab session | No | Yes |
| IndexedDB | Persistent | No | Yes |
| Cache Storage | Persistent | No | Yes |

### 9.5 Logout Procedure

A complete logout clears server-side session state first. It then removes script-readable data such as tokens and drafts, and clears service worker caches that may hold private responses. Deleting a cookie in the browser is not enough, because a copied session identifier can still be replayed until the server invalidates it.

> [!important]+ Storage clearing is not revocation
>
> Only the server can end a session. Client cleanup reduces local exposure but does not stop replay.

## 10. Cross-Cutting Considerations

### 10.1 Storage as a Persistence Mechanism for Attackers

Injected script does more than read data. It can write to storage and remain after the page reloads. A token placed in localStorage by an attacker may be used later by other script. A poisoned IndexedDB record may change application behavior on the next visit. Recovery from XSS therefore includes clearing storage for the affected origin, not only removing the injected code.

### 10.2 Cookie Scope Pitfalls

A cookie set with `Domain=example.com` is sent to every subdomain. A compromised or poorly secured subdomain can set cookies that affect the parent application. Session cookies should use the narrowest practical domain and an explicit path. Where high isolation is needed, place the sensitive application on a separate registrable domain.

### 10.3 Storage and Privacy

Local storage can be used to track users across visits. Browser vendors are adding partitioning and restrictions on third-party storage. Applications should not depend on cross-site storage for core behavior and should document why each stored value exists.

### 10.4 Incident Response Steps

1. Invalidate server-side sessions for affected users.
2. Remove tokens from script-readable storage.
3. Clear IndexedDB records created during the incident.
4. Clear service worker caches containing private responses.
5. Rotate any credentials that may have been exposed.
6. Review permission grants for the origin.

### 10.5 Review Checklist

- Are session identifiers in HttpOnly cookies?
- Are cookies Secure and SameSite?
- Is any secret readable by script?
- Are caches scoped by user?
- Is storage cleared on logout?
- Are retention rules documented?

| Mechanism | Cleared by logout code | Invalidated by server |
|---|---|---|
| Session cookie | Yes | Yes |
| localStorage token | Yes | Must be |
| IndexedDB record | Yes | Not applicable |
| Cache Storage | Yes | Not applicable |

> [!important+] Client cleanup is hygiene, not revocation
>
> Only the server can make a copied session useless.

### 10.6 Worked Scenario: Migrating a Token

A legacy application stored an access token in localStorage. The security team decides to move to an HttpOnly cookie. The migration has several steps that must happen in order.

1. The server starts accepting the session cookie in addition to the token.
2. The client stops writing new tokens to localStorage.
3. A deployment clears existing tokens from localStorage on the next load.
4. The server stops accepting the token header after all clients are updated.
5. Logs confirm that no requests still carry the old token.

```javascript
localStorage.removeItem('access_token');
```

Purpose: remove the legacy value from script-readable storage. Dependencies: a browser. Expected behavior: the key is gone on the next load. Security implication: removal does not revoke the token; step four on the server is what ends its usefulness. Verification: confirm that requests still authenticate through the cookie.

### 10.7 Lessons from the Migration

The scenario shows why storage choices are architecture decisions. Changing where a value lives touches the client, the server, and the deployment process. A token in script-readable storage increases the impact of every future XSS finding, and removing it later costs more than choosing correctly at the start.

A related lesson is that client cleanup is never authoritative. A copied session identifier remains valid until the server invalidates it. Incident response therefore begins on the server and ends with browser cleanup, not the other way around.

Document each stored value with its purpose and owner. A value with no clear owner is a candidate for removal and a likely source of leaked data. Include an expiry expectation as well, because a value that should live for one session but persists for months is a common finding during privacy reviews. The documentation does not need to be long; a short table in the application's design notes is enough to keep the choices visible to the next reviewer.

## 11. Summary

Browsers provide cookies, localStorage, sessionStorage, IndexedDB, and Cache Storage. They differ in lifetime, scope, and script access. Session identifiers belong in HttpOnly, Secure, SameSite cookies. Script-readable storage is exposed to XSS. Quotas, eviction, and partitioning affect reliability. An audit inventory shows how to decide where each value belongs.

## References

- [RFC 6265bis: HTTP State Management Mechanism](https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/) — IETF HTTP Working Group. Accessed 2026-11-26.
- [MDN: Browser storage](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API) — Mozilla. Accessed 2026-11-26.
- [MDN: Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies) — Mozilla. Accessed 2026-11-26.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
