---
title: Partitioned Cookies
aliases:
  - CHIPS
  - Cookies Having Independent Partitioned State
tags:
  - web-security
  - browser-security
  - cookies
  - privacy
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Partitioned Cookies

> [!info]+ Key idea
>
> A partitioned cookie is stored in a separate jar for each top-level site. The `Partitioned` attribute gives an embedded service a working session on each site without letting that session follow the user across sites.

## 1. Introduction and Fundamentals

Third-party cookies were useful because one cookie followed a user across many sites. That same property enabled cross-site tracking. Blocking them outright broke legitimate embedded services such as payment widgets, chat tools, and embedded video players. Partitioned cookies, known by the full name Cookies Having Independent Partitioned State or CHIPS, were designed to keep the useful behavior while removing the cross-site link.

The idea is simple. When a cookie is marked `Partitioned`, the browser stores it under a key made of the cookie's own site plus the top-level site. On `news.example` the widget at `widget.example` gets one cookie. On `sports.example` the same widget gets a different cookie. The widget works on both sites, but neither site can learn that the same browser visited the other.

Partitioning changes the unit of state from "browser plus third-party site" to "browser plus top-level site plus third-party site." That is a privacy boundary enforced by the browser.

The attribute is used with `Secure` and usually `SameSite=None`, because the cookie is meant to be sent in a third-party context.

```http
Set-Cookie: widget-session=abc123; Path=/; Secure; HttpOnly; SameSite=None; Partitioned
```

> [!important]+ Partitioning is not isolation from the application
>
> A partitioned cookie is still sent with requests from the embedded context. Any script running in that context can trigger requests that carry it. Partitioning limits cross-site correlation, not ordinary session security.

## 2. Technical Internals

### 2.1 The Partition Key

The browser derives the partition key from the top-level site at the time the cookie is set. The key normally includes the scheme and registrable domain of the top-level site. A cookie set while embedded on `https://news.example` is stored under a partition for that site. When the user visits `https://sports.example`, the widget cannot read the cookie from the news partition.

The cookie's own domain rules still apply. A partitioned cookie set by `widget.example` is only sent to requests going to `widget.example`, and only when the top-level site matches the partition. Both conditions must hold.

```mermaid
flowchart TD
  REQ["Iframe from widget.example on news.example"] --> KEY["Browser derives partition key from top-level site"]
  KEY --> LOOKUP["Look up cookie jar for news.example partition"]
  LOOKUP --> FOUND{"Cookie for widget.example in this jar?"}
  FOUND -->|"Yes"| SEND["Send cookie to widget.example"]
  FOUND -->|"No"| NONE["No cookie sent"]
  NONE --> SET["Widget may set a new partitioned cookie in this jar"]
```

The diagram shows the lookup. The partition key is derived first. Only cookies in the matching jar are considered. A new site creates a new jar.

### 2.2 Attribute Requirements

`Partitioned` must be accompanied by `Secure`. The cookie must be set from a secure origin. `SameSite=None` is normally required so the cookie is eligible for cross-site sending; without it the browser may withhold the cookie regardless of partitioning.

The `__Host-` prefix can be combined with partitioning in browsers that support it. Because `__Host-` forbids `Domain` and requires `Path=/`, it gives a host-only cookie in a per-site partition. Verify support before relying on the combination.

### 2.3 Storage Quotas

Partitioning multiplies the number of cookie jars. Browsers apply per-partition limits so that a single embedded service cannot consume unlimited storage. Teams should keep partitioned cookies small and few. Store session identifiers, not application data.

## 3. Security Analysis

Partitioned cookies address cross-site tracking by removing the shared identifier. They do not provide origin isolation for the embedded service, and they do not protect against cross-site request forgery within a partition. The embedded service still needs standard defenses.

A key security benefit is containment. If a user's widget session on one site is compromised, it cannot be used on another site, because the cookie values are different. This limits the blast radius of a token leak.

The prerequisites are browser support and a service that genuinely needs per-site state. Applications that need a single identity across sites are not a good fit; those flows should use redirects between first-party contexts instead.

Detection of a partitioning problem appears as repeated session creation. If the widget creates a new session on every page load, the cookie is probably not being stored. Check the attributes and confirm the top-level site is stable.

Partitioning does not stop all tracking. Fingerprinting, storage partitioning in other APIs, and server-side correlation remain possible. It is a targeted control for cookies.

## 4. Practical Implementation

### 4.1 Setting a Partitioned Cookie

```http
Set-Cookie: widget-session=s%3Aabc123; Path=/; Secure; HttpOnly; SameSite=None; Partitioned
```

Purpose: set a cookie usable in a third-party iframe and isolated per top-level site. Dependencies: HTTPS and browser support. Expected result: the widget maintains a session on each site independently. Verification: embed the widget on two local top-level hosts and compare the cookie values. Common error: omitting `Secure` or `SameSite=None`, which prevents the cookie from working.

### 4.2 Express Configuration

```javascript
app.get('/widget/session', (req, res) => {
  res.cookie('widget-session', 'illustrative-value', {
    secure: true,
    httpOnly: true,
    sameSite: 'none',
    partitioned: true,
    path: '/',
    maxAge: 3600000
  });
  res.send('ok');
});
```

Purpose: configure the partitioned cookie through Express. The `partitioned` option emits the attribute in recent versions of the underlying cookie library. Dependencies: a recent Express and cookie library. Expected result: the header includes `Partitioned`. Verification: inspect with curl. Common error: an older library that drops the unknown option; upgrade or set the header directly.

### 4.3 Local Lab Setup

Map two hostnames to `127.0.0.1` in the local hosts file. Serve a top-level page at `site-a.lab.test` and another at `site-b.lab.test`, each embedding an iframe from `widget.lab.test`. Have the widget set a partitioned cookie. Navigate between the two top-level pages and observe that the widget receives different cookie values. All names are local. No external service is contacted.

### 4.4 Inspecting the Cookie in Developer Tools

Open the Application tab and inspect the cookie store. Partitioned cookies show a partition key in supporting browsers. If the key is absent, the browser may not support the feature. Verification: confirm the cookie is present once per top-level site. This local observation confirms the mechanism.

## 5. Advanced Topics

### 5.1 Choosing Between Partitioned Cookies and Alternatives

Use a partitioned cookie when the embedded service needs a persistent session per site. Use the Storage Access API when the service needs its first-party identity after explicit user interaction. Use a postMessage handshake when the top-level site can pass a short-lived token. Use a BFF when the application can move token handling to a server. The choice depends on whether identity must be shared across sites.

### 5.2 Deployment by Architecture

An analytics service uses partitioned cookies to count sessions per site without cross-site identifiers. A payment provider uses them to keep a merchant-specific widget session. A chat service uses them for a guest session and requests storage access when the user signs in. A single sign-on system avoids them entirely and uses first-party redirects.

### 5.3 Detection and Monitoring

Track the number of new widget sessions per top-level site. A sudden increase suggests the cookie is no longer persisting. Check console messages for attribute errors. Test on each supported browser because support and behavior differ.

### 5.4 Worked Example: Two Merchants

A payment widget is embedded by two merchants. Before partitioning, a single third-party cookie identified the browser across both. After partitioning, the widget sets a different session for each merchant. The widget's backend keys sessions by the partition rather than by a global cookie. No functionality is lost because sessions were never shared between merchants. A test confirms that a session created on merchant A is invisible on merchant B.

### 5.5 Limitations

Partitioning is not available in every browser. An application needs a fallback, such as a first-party redirect flow. Partitioned cookies also do not remove the need for SameSite, Secure, HttpOnly, and server-side session validation. They are one attribute in a larger design.

### 5.6 Detailed Lifecycle of a Partitioned Cookie

A partitioned cookie is created when the embedded service responds to a request that originates from a third-party frame. The browser notes the top-level site and stores the cookie under a key combining the cookie's host and that top-level site. On a later request from the same frame on the same top-level site, the browser finds the cookie in that partition and sends it. A request from the same frame on a different top-level site looks in a different partition and finds nothing.

This lifecycle means the embedded service must be prepared to create a fresh session on every new top-level site. Session identifiers should be generated per partition and stored in the service's backend keyed by a partition identifier. A global session table keyed only by a cookie value will treat each site as a new user, which is usually the desired outcome for widgets but not for identity systems.

Expiry works normally within a partition. A `Max-Age` bounds the lifetime of that cookie in that partition. Deleting the cookie through a response header affects only the current partition.

### 5.7 Configuration Recipes

For a widget that needs a session in a third-party frame, set `Set-Cookie: widget=s123; Path=/; Secure; HttpOnly; SameSite=None; Partitioned`. For a widget that does not need persistence, omit the cookie entirely and use a short-lived token passed per request. For a service that must share identity across sites, do not use partitioned cookies; use top-level redirects through a first-party authentication domain.

A fallback for browsers without support is a first-party redirect flow or a Storage Access request after user interaction. Implement the fallback by feature detection where possible and by graceful degradation otherwise: the widget should still render in a reduced mode when its session is absent.

### 5.8 Testing Matrix

Test four cases in a local lab. First, set a partitioned cookie in a frame on site A and confirm it is sent on a later request from that frame. Second, open the same frame on site B and confirm a different cookie is used. Third, check that a cookie set on site A is not sent on site B. Fourth, repeat in a browser without support and confirm the fallback works. All hosts are local lab names and no external service is contacted.

### 5.9 Detection and Governance

Monitor how many distinct partitions the service sees. A sudden increase may indicate that cookies are not persisting and a new session is created on every load. Verify the attributes on every response that sets a widget cookie. Document the reason for each partitioned cookie and review the list when browser support changes.

### 5.10 Detailed Backend Design

A service that uses partitioned cookies should key its session records by a partition identifier rather than by the cookie value alone. The identifier can be derived from the top-level site supplied by the browser or stored alongside the session when it is created. If the service keys only by cookie value, two sites with the same randomly generated value would share a session, which is a rare but avoidable collision.

Each partition should have its own expiry and rotation policy. A short session on a high-traffic site and a longer one on a low-traffic site are both acceptable because they are independent. Rotation on sensitive actions should replace the cookie within the current partition only.

The service must also handle a missing cookie gracefully. On first load in a new partition there is no session. The widget should render a reduced state and create a session only if needed. This avoids creating throwaway sessions for users who never interact.

### 5.11 Privacy Properties and Their Limits

Partitioning removes the shared identifier that made cross-site tracking simple. It does not make the browser anonymous. A service can still correlate activity within one partition, and other techniques can link partitions through user actions such as logging in. The control should be described accurately in privacy documentation: it limits cross-site correlation through this cookie, not all tracking.

### 5.12 Comparison With Storage Partitioning

Cookies are not the only storage that browsers partition. Local Storage and IndexedDB used in third-party contexts are also keyed by top-level site in many browsers. A widget that moves its state from cookies to Local Storage to avoid partitioning will find the same boundary there. Design for per-site state rather than trying to escape the boundary.

### 5.13 Summary

Partitioned cookies are a targeted tool for embedded services that need a session per top-level site. They require `Secure` and normally `SameSite=None`, they create a separate jar for each site, and they must be backed by a partition-aware session store. They do not provide shared identity and do not replace other cookie security attributes.

### 5.14 Detailed Browser Support Handling

Support for the `Partitioned` attribute differs across browsers. A browser without support treats the cookie as an ordinary third-party cookie, which may be blocked entirely. An application should detect this by setting a probe cookie and checking whether it is returned in the third-party context. If it is not, the widget should use a fallback flow rather than repeatedly creating sessions.

A fallback can be a first-party redirect, a storage access request, or a reduced mode that does not require a session. The important property is graceful degradation. A widget that spins or shows an error on every load is worse than one that works in a limited way.

### 5.15 Detailed Privacy Documentation

Describe the behavior accurately to users and reviewers. A partitioned cookie prevents the service from recognizing the same browser across different top-level sites through that cookie. It does not make the service anonymous within one site. It does not prevent other forms of correlation. Clear documentation avoids overstating the privacy property and helps reviewers understand why the attribute was chosen.

### 5.16 Summary of Design Rules

Use partitioned cookies only for services that need a session per top-level site. Set `Secure`, `SameSite=None`, and `Partitioned`. Key backend sessions by partition. Handle browsers without support. Do not use partitioning for shared identity. Document the purpose and review the list periodically.

### 5.17 Final Review Sequence

Inspect the `Set-Cookie` header from the widget endpoint and confirm `Secure`, `SameSite=None`, and `Partitioned` are all present. Confirm the browser stores the cookie in two local top-level sites as two separate values. Confirm the backend keys sessions by partition. Confirm a fallback exists for browsers without support. Record the purpose of the cookie in the inventory.

### 5.18 Final Design Note

Partitioning is a deliberate trade: the service gains a working session on each site and loses the ability to recognize a browser across sites. For widgets, analytics, and embedded tools that is exactly the right trade. For identity systems it is not, and those should use first-party redirects. State the trade in the design record so a future engineer does not try to "fix" the separation.

### 5.20 Detailed Scenario: A Chat Widget on Two Sites

A chat widget is embedded on a news site and a sports site. On the news site it creates a guest session cookie in the news partition. On the sports site it creates a different session. The backend keys sessions by top-level site, so the two conversations are independent. A user who chats on both sites sees two separate histories, which is acceptable for guest support. A test confirms that the cookie value on one site is not sent on the other.

### 5.21 Detailed Scenario: A Fallback for Unsupported Browsers

A browser does not support partitioned cookies and blocks the third-party cookie entirely. The widget detects that its session request returns no cookie and switches to a reduced mode: it shows a contact form that posts to a first-party page rather than an interactive chat. Users still reach support, and the application does not generate an endless stream of failed session requests. This graceful degradation is part of the design, not an afterthought.

## 6. Common Mistakes and Misconceptions

Omitting `Secure` or `SameSite=None` makes the attribute useless.

Expecting one identity across sites from partitioned cookies is wrong by design.

Assuming all browsers support partitioning leads to silent failures.

Storing large data in a partitioned cookie wastes a multiplying quota.

Treating partitioning as a CSRF defense is wrong.

## 7. Summary

Partitioned cookies give an embedded service a separate cookie jar per top-level site. The `Partitioned` attribute requires `Secure` and normally `SameSite=None`. The design preserves widget functionality while preventing cross-site correlation. It suits per-site sessions, not shared identity, and needs a fallback for browsers without support. The next note covers Local Storage and Session Storage.

## References

- [CHIPS (Cookies Having Independent Partitioned State)](https://github.com/privacycg/CHIPS) — Privacy Community Group. Accessed 2026-11-26.
- [Set-Cookie: Partitioned attribute](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie#partitioned) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Set-Cookie: Partitioned attribute](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie#partitioned) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Third-party cookies](https://developer.mozilla.org/en-US/docs/Web/Privacy/Third-party_cookies) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Storage Access API](https://developer.mozilla.org/en-US/docs/Web/API/Storage_Access_API) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
