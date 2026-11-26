---
title: Cookie Scope
aliases:
  - Cookie Domain and Path
  - Cookie Scope
tags:
  - web-security
  - browser-security
  - cookies
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Cookie Scope

> [!info]+ Key idea
>
> A cookie is attached to requests based on its domain, path, and SameSite rules. Scope determines which sites and paths can send a cookie. Overly broad scope is a common cause of session theft and cross-site request forgery.

## 1. Introduction and Fundamentals

A cookie (a small piece of data stored by the browser and sent back to the server with matching requests) is the traditional way web applications remember state. HTTP itself is stateless: each request stands alone. Cookies supply the memory. A login response sets a cookie containing a session identifier. On later requests the browser attaches that cookie, and the server looks up the session.

Cookies are governed by attributes carried in the `Set-Cookie` response header. The most important for scope are `Domain`, `Path`, and `SameSite`. Together they answer three questions: which hosts may receive the cookie, which paths may receive it, and in which cross-site contexts it is sent.

A cookie without a `Domain` attribute is a host-only cookie. It is sent only to the exact host that set it. A cookie with `Domain=example.com` is a domain cookie and is sent to that host and all its subdomains. This distinction is a major security decision. A session cookie scoped to `example.com` is sent to `evil.example.com` if an attacker controls that subdomain.

The `Path` attribute limits which URL paths receive the cookie. The browser compares the request path with the cookie path using a prefix rule, not an exact match. A cookie with `Path=/app` is sent for `/app`, `/app/page`, and even `/application`, because the comparison is character based. This surprises many developers.

The `SameSite` attribute controls cross-site sending. It is examined in the context of cross-site request forgery in `[[Browser-CSRF-Defenses]]` and in the attribute note `[[Cookie-Attributes]]`.

> [!important]+ Scope is decided by the browser
>
> The server sets attributes, but the browser decides whether to attach a cookie to a request. The application cannot assume a cookie "belongs" to a particular page. Every matching request carries it.

## 2. Technical Internals

### 2.1 The Set-Cookie and Cookie Headers

A server sets a cookie with a response header.

```http
Set-Cookie: session=abc123; Path=/; Domain=example.com; Secure; HttpOnly; SameSite=Lax
```

The browser stores the name, value, and attributes in its cookie jar (the browser's persistent cookie store). On later matching requests it sends a request header.

```http
Cookie: session=abc123
```

Multiple cookies are separated by semicolons in the request header. Attributes are never sent back; only the name and value are.

### 2.2 Domain Matching

Domain matching follows rules defined by the cookie specification and the Public Suffix List (a community-maintained list of domain suffixes that cannot be set as cookie domains). A host-only cookie matches exactly one host. A domain cookie matches the specified domain and its subdomains, but only if the setting host is itself within that domain.

A host at `app.example.com` may set `Domain=example.com`, but not `Domain=com`. The Public Suffix List prevents a site from setting a cookie for a broad suffix such as `.co.uk`, which would allow one site to shadow cookies for unrelated sites.

Cookies with the same name can coexist at different scopes. A host-only cookie at `app.example.com` and a domain cookie at `example.com` may both be named `session`. The browser sends both, ordered by path specificity and then by creation time. The server may see two values for one name, which is a source of confusing bugs and of cookie shadowing attacks.

```mermaid
flowchart TD
  REQ["Browser prepares a request"] --> HOST{"Does host match cookie domain?"}
  HOST -->|"No"| SKIP["Cookie not sent"]
  HOST -->|"Yes"| PATH{"Does path match?"}
  PATH -->|"No"| SKIP
  PATH -->|"Yes"| SITE{"Does SameSite allow this context?"}
  SITE -->|"No"| SKIP
  SITE -->|"Yes"| SEND["Cookie added to request"]
```

The diagram shows the decision sequence. All three checks must pass. A failure at any point means the cookie is not sent.

### 2.3 Path Matching and Shadowing

Path matching uses the request path and the cookie path as strings. A request to `/app/page` matches cookie paths `/`, `/app`, and `/app/page`. It does not match `/app/pages`. Because the comparison is a prefix match with a slash rule, `/app` matches `/application` in some implementations. Avoid relying on path as a security boundary. Use different hostnames for different trust zones instead.

Cookie shadowing occurs when an attacker controls a subdomain and sets a domain cookie with the same name as a more specific cookie. The broad cookie can be sent alongside the specific one. The server may pick the wrong value. Cookie prefixes, described in `[[Cookie-Prefixes]]`, were designed to prevent this.

### 2.4 Lifetime Scope

Cookies may be session cookies, which the browser deletes when the session ends, or persistent cookies with an `Expires` or `Max-Age` attribute. A persistent session identifier remains on disk and can be recovered by someone with access to the device. Session lifetime is therefore part of scope: how long the cookie remains available.

## 3. Security Analysis

Overly broad domain scope is the classic cookie flaw. A session cookie set with `Domain=example.com` is sent to every subdomain. If a marketing subdomain runs third-party JavaScript, that script can send requests that include the session cookie. If a subdomain is compromised or controlled by an attacker through a subdomain takeover, the cookie is exposed.

Path scope is weaker than many teams believe. It is not an authorization boundary. A sensitive endpoint under a different path may still receive a cookie intended for one application. Host separation is a stronger control.

SameSite scope addresses cross-site request forgery. A cookie with `SameSite=Strict` is not sent on cross-site navigations. `Lax` allows top-level safe navigations. `None` allows all cross-site sending and requires `Secure`. Choosing the right value depends on the application's flows.

Cookie shadowing and tossing attacks exploit scope rules. An attacker who controls a sibling subdomain can set a cookie at a broad domain that a victim's browser sends to the application. Prefixes and host-only cookies prevent it.

Detection includes reviewing `Set-Cookie` headers in browser developer tools and checking that session cookies are host-only whenever possible. A cookie with `Domain` set on a parent domain should be justified in writing. Automated scanners can flag missing `Secure`, `HttpOnly`, and `SameSite` attributes.

## 4. Practical Implementation

### 4.1 Setting a Host-Only Session Cookie

The safest default for a session cookie is host-only.

```http
Set-Cookie: session=s%3Aabc123; Path=/; Secure; HttpOnly; SameSite=Lax
```

Purpose: scope the session to the exact host, all paths, HTTPS only, no JavaScript access, and no cross-site sending except safe top-level navigation. The value shown is illustrative. Verification: inspect the cookie in browser developer tools and confirm the Domain column is empty. Common error: adding `Domain=example.com` without a cross-subdomain requirement.

### 4.2 Observing Scope with curl

```bash
curl -sS -D - -o /dev/null http://127.0.0.1:8000/login | Select-String 'Set-Cookie'
```

Purpose: inspect the attributes the server sets. Dependencies: PowerShell, curl, and a local server. Expected output: the `Set-Cookie` header. Verification: confirm `Domain` is absent and `Path` is `/`. Common error: looking at the browser's cookie store after a redirect, which may show a different cookie. No output is captured from a real deployment.

### 4.3 Express Cookie Configuration

```javascript
const express = require('express');
const app = express();

app.get('/login', (req, res) => {
  res.cookie('session', 'illustrative-value', {
    httpOnly: true,
    secure: true,
    sameSite: 'lax',
    path: '/',
    maxAge: 3600000
  });
  res.send('logged in');
});

app.listen(443, '127.0.0.1');
```

Purpose: set a session cookie with safe attributes. `httpOnly` blocks JavaScript access. `secure` restricts to HTTPS. `sameSite: 'lax'` limits cross-site sending. `path: '/'` scopes to all paths on the host. `maxAge` sets a one-hour lifetime. Dependencies: Express and HTTPS in the lab. Expected result: a `Set-Cookie` header with these attributes. Verification: inspect with curl. Common error: using `secure: true` on a plain HTTP lab server, which prevents the cookie from being stored.

### 4.4 Demonstrating Domain Scope Locally

Run two localhost hosts in a lab using different hostnames mapped in the hosts file. Set a cookie from `app.lab.test` with `Domain=lab.test` and observe that a request to `other.lab.test` carries it. Then set a host-only cookie and observe that it does not. All names are local lab names. No external site is involved.

## 5. Advanced Topics

### 5.1 Scope Design Across Architectures

A monolithic application on one hostname can keep cookies host-only. A microservices architecture that uses a shared authentication domain needs a domain cookie scoped to that parent, accepted by all services that must read it. The parent domain should be dedicated to authentication and should not host untrusted content.

A multi-tenant platform often gives each tenant a subdomain. Session cookies must be host-only for the tenant host, or an attacker who obtains another tenant subdomain could send cookies broadly. A central login domain may use a separate cookie for the single sign-on session.

An application behind a content delivery network must ensure the cookies are set at the correct host. If the CDN terminates TLS and forwards requests, the `Set-Cookie` header must still name the public host.

### 5.2 Detecting Scope Problems

A scope problem appears as unexpected cookies on requests. Use browser developer tools to inspect which cookies are attached on a request to a subdomain. Use a local proxy to view raw headers. Review the Public Suffix List when setting a broad domain. Alert on any `Set-Cookie` header with a `Domain` attribute that covers a parent of the application host.

### 5.3 Worked Example: A Subdomain Takeover Scenario

A company uses `app.example.com` for its application and `blog.example.com` for a marketing site. The session cookie is set with `Domain=example.com`, so both hosts receive it. The marketing site loads a script from a third-party provider. That script runs on `blog.example.com` and can issue requests to `app.example.com` with the session cookie attached. Depending on the application's defenses, this can enable cross-site request forgery.

The fix has two parts. First, make the session cookie host-only so `blog.example.com` never receives it. Second, add SameSite and origin checks as described in `[[Browser-CSRF-Defenses]]`. The domain cookie is retained only for a dedicated single sign-on host that is tightly controlled.

### 5.4 Interaction with Storage Boundaries

Cookies are scoped by domain and path, while Web Storage and IndexedDB are scoped by origin. The boundary does not align: a subdomain shares the cookie domain but not the origin. This difference is explored in `[[Storage-Isolation]]` and `[[Browser-Storage-Boundaries]]`.

### 5.5 Public Suffix List and Modern Rules

Browsers use the Public Suffix List to reject cookie domains that are too broad. This prevents a site from setting a cookie for a registry suffix. Teams should not try to work around the list. If a cookie must be shared across many unrelated domains, a centralized authentication service with explicit redirects is the sound design.

### 5.6 Governance

Record the purpose of every cookie with a `Domain` attribute. Review the list quarterly. Remove broad cookies when they are no longer needed. Include cookie scope in the design review for any new subdomain or integration.

### 5.7 Detailed Cookie Matching Examples

Work through concrete cases to make scope rules precise. A cookie set by `www.example.com` with no `Domain` attribute is host-only. A request to `www.example.com` carries it. A request to `example.com` does not, and neither does one to `shop.example.com`. This is the default and often the right choice.

The same cookie with `Domain=example.com` is sent to all three hosts. Adding `Path=/shop` restricts it to requests whose path begins with `/shop`. It is still sent to `shop.example.com` only if that host also matches the domain, and to `www.example.com/shop/items`. The path does not restrict which host receives the cookie.

A cookie set by `www.example.com` with `Domain=other.example.com` is rejected. A cookie cannot be set for a domain that does not contain the setting host. A cookie set with `Domain=com` is rejected because of the Public Suffix List.

When two cookies share a name, the browser orders them by path length, with longer paths first, and then by creation time for equal paths. A server reading a single named value may receive the broad one instead of the specific one. This behavior is exploited in cookie tossing, where an attacker sets a broad cookie to interfere with a specific one.

### 5.8 Detailed Example of Scope in a Multi-Application Estate

An organization runs three applications: `mail.example.com`, `docs.example.com`, and `admin.example.com`. A single sign-on service at `login.example.com` issues a session cookie. If that cookie is set with `Domain=example.com`, all three applications and the login service receive it. This is often intended, because each application needs to know the user is authenticated.

The security condition is that every host under `example.com` must be trusted with that cookie. If the organization later launches `demo.example.com` and lets customers upload content there, that host now receives the authentication cookie. Scripts running on it can issue requests to the other applications and the browser will attach the cookie. The fix is to move the shared cookie to a dedicated parent such as `sso.example.net`, keep application session cookies host-only, and use a redirect protocol for authentication.

This example shows that scope decisions must be revisited when the domain estate changes. A scope that was acceptable three years ago can become dangerous after a new subdomain is added. Include a domain inventory review in change management for new hosts.

### 5.9 Testing Scope in a Local Lab

Map several hostnames to `127.0.0.1` in the local hosts file. Serve a page from `app.lab.test` that sets a host-only cookie and another that sets a cookie with `Domain=lab.test`. Create a page at `other.lab.test` that displays `document.cookie` for non-HttpOnly cookies and a page that triggers a request to a local endpoint that logs received cookies. Observe which cookies reach which host. Then add `HttpOnly` to make a cookie invisible to script but still sent to the server. All names are local and no external service is contacted.

### 5.7 Quick Reference for Scope Decisions

Choose host-only cookies unless there is a documented need to cross subdomains. Choose a narrow `Path` for routing convenience only, never for security. Choose `SameSite=Lax` for sessions, `Strict` for high-value flows with no cross-site entry, and `None` with `Secure` only for genuinely third-party contexts. Choose a short lifetime for credentials and a longer one only for harmless preferences. Record the decision and its reason in the cookie inventory.

### 5.8 Effects of Browser Privacy Changes

Browsers increasingly restrict third-party cookies and apply partitioning to their storage. A cookie that used to follow a user across sites may now be isolated per top-level site. Applications that share a session across several sites should move to redirect-based authentication rather than relying on broad cookie scope. This change is a trend, not a one-time event, so designs should tolerate further restrictions.

### 5.9 Summary of Scope Rules

A cookie matches a request only when the host matches its domain rule, the path matches its prefix rule, and SameSite permits the context. Host-only is the default and the safest choice. Domain cookies should be rare and documented. Path is a routing hint, not a boundary. Lifetime determines how long a stolen value remains useful. Review all four dimensions together, because a weakness in any one can defeat the others.

### 5.10 Final Review Questions

Ask four questions about every cookie. Which hosts can receive it? Which paths can receive it? In which cross-site contexts is it sent? How long does it remain valid? A correct answer to all four means the scope is understood. An unknown answer means the cookie needs investigation before it can be considered secure.

## 6. Common Mistakes and Misconceptions

Treating `Path` as an authorization boundary is wrong. It is a request routing hint, not access control.

Setting `Domain` to a parent domain without a requirement exposes cookies to sibling subdomains.

Believing SameSite replaces other CSRF defenses is wrong. It reduces risk but does not remove the need for tokens or origin checks.

Forgetting that cookies are sent automatically leads to overlooking them in request design.

Using a persistent session cookie on a shared device leaves a recoverable credential behind.

## 7. Summary

Cookie scope is determined by domain, path, SameSite, and lifetime. Host-only cookies are the safest default. Domain cookies reach subdomains and require justification. Path matching is prefix based and weak as a boundary. Scope mistakes enable session theft and cross-site request forgery. Design scope deliberately, review broad cookies, and combine with prefixes and SameSite. The next note covers the full set of cookie attributes.

## References

- [RFC 6265: HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265) — IETF. 2011. Accessed 2026-11-26.
- [draft-ietf-httpbis-rfc6265bis](https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/) — IETF HTTP Working Group. Accessed 2026-11-26.
- [Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Set-Cookie header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Public Suffix List](https://publicsuffix.org/) — Mozilla Foundation. Accessed 2026-11-26.
- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
