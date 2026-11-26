---
title: Cookie-Based Sessions
aliases:
  - Session Cookies
  - Cookie Sessions
tags:
  - web-security
  - authentication
  - sessions
  - cookies
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Cookie-Based Sessions

> [!info]+ Key idea
>
> A cookie-based session stores the session identifier in a browser cookie. The browser sends it automatically with matching requests, so the server can load the session state without asking the user to log in again.

## 1. Fundamentals

A cookie is a small piece of data that a server asks a browser to store. The browser sends it back on later requests that match the cookie's scope. Cookies are the standard mechanism for carrying a session identifier in a web application. The cookie itself does not hold the full session; it holds the pointer described in [[Session-Identifiers]].

The server sets a cookie with a `Set-Cookie` response header. The header contains a name, a value, and attributes that control scope and protection. On later requests, the browser places the name and value in the `Cookie` request header. This happens automatically, without JavaScript, which is why cookies are convenient and why they create cross-site request forgery (CSRF) risk.

A session cookie has no explicit expiry date in its simplest form. It lives in browser memory and disappears when the browser closes. A persistent cookie has an expiry or a maximum age and survives restarts. Session identifiers for sensitive applications usually use short-lived cookies with a server-side expiry as well. The browser copy is only a pointer; the server record is authoritative.

Cookies have several attributes that matter for security. `HttpOnly` prevents JavaScript from reading the cookie. `Secure` prevents the browser from sending it over plain HTTP. `SameSite` limits when the browser sends it on cross-site requests. `Domain` and `Path` control which hosts and paths receive it. [[Secure-Cookie-Attributes]] explains each attribute in detail.

Because the browser sends cookies automatically, a malicious page can cause a request that includes the session cookie. If the application changes state based only on the presence of the cookie, the request succeeds. This is CSRF. SameSite cookies reduce the risk, and a synchronizer token provides a stronger defense. The CSRF notes in Chapter 2 cover the mechanism.

Cookies are scoped to a site, not to a single page in the way a variable is scoped to a function. `Domain` controls which hosts receive the cookie. Setting `Domain=example.test` sends it to all subdomains, which increases exposure. Omitting `Domain` scopes it to the exact host. A narrow scope is safer.

Cookie size is limited. Browsers typically allow about 4 kilobytes per cookie and a limited number per domain. A session cookie holding only an identifier is far below the limit. Putting user data, roles, or a full token in a cookie wastes space and exposes data. Keep the value small and opaque.

Cookies interact with modern browser privacy changes. Browsers have restricted third-party cookies and introduced partitioning. A first-party session cookie used by the application itself remains standard. A session that relies on a third-party context needs a different design. [[Stateless-and-Stateful-Authentication]] discusses alternatives.

## 2. Architecture and Technical Internals

A cookie is created by a response header and stored by the browser. The following diagram shows the flow.

```mermaid
sequenceDiagram
  participant B as Browser
  participant S as Server
  S-->>B: Set-Cookie sid=value with attributes
  B->>B: Store cookie in jar by domain and path
  B->>S: Request with Cookie sid=value
  S->>S: Look up session record
  S-->>B: Response
```

The server sets the cookie after login. The browser stores it in its cookie jar, indexed by domain and path. On every matching request, the browser attaches the cookie. The server looks up the identifier and loads the state.

A typical `Set-Cookie` header looks like this:

```http
Set-Cookie: lab.sid=9f3c...; Path=/; HttpOnly; Secure; SameSite=Lax; Max-Age=1800
```

The value is the session identifier. `Path=/` sends the cookie to all paths on the host. `HttpOnly` blocks script access. `Secure` restricts it to HTTPS. `SameSite=Lax` limits cross-site sending. `Max-Age` sets a lifetime in seconds. In a local HTTP lab, `Secure` must be omitted or the browser will not store the cookie; production must set it.

The browser applies matching rules before sending a cookie. It checks the scheme for `Secure`, the domain, the path, and the SameSite rule. An attacker who controls a subdomain may still receive a cookie scoped to a parent domain. This is why a narrow `Domain` is safer. Cookie prefixes such as `__Host-` and `__Secure-` add enforcement: a `__Host-` cookie requires `Secure`, a path of `/`, and no `Domain` attribute.

Cookie parsing must be strict on the server. The `Cookie` header is client-controlled. A server should read only the expected cookie name, validate its format, and ignore everything else. Do not parse a cookie into a complex object. Do not trust a cookie value to carry a role or a user identifier.

Session cookies commonly have the same name across an application. A distinct name reduces collisions with other applications on the same host. Django uses `sessionid` by default; Express examples often use a custom name. Choose a name that does not reveal the framework.

Logout requires two actions. The server deletes the session record. It also sends a `Set-Cookie` header with an expired date or a `Max-Age=0` to clear the browser copy. If only one action is performed, a copied identifier may still work or the browser may keep presenting an invalid value.

Cookie rotation sends a new `Set-Cookie` with the new identifier. The old record is invalidated. Because browsers update the cookie when they receive the same name for the same scope, rotation is simple. A mobile client that stores the identifier separately must be updated too.

> [!important]+ Cookie is client-controlled storage
>
> The browser can modify, delete, or replay a cookie. Treat every cookie value as untrusted input. Validate it and derive all decisions from server-side state.

## 3. Security Analysis

Session hijacking through cookie theft is the primary threat. An attacker may read the cookie through cross-site scripting if `HttpOnly` is missing, observe it on plain HTTP if `Secure` is missing, or find it in logs and referrers. Controls are the cookie attributes, TLS, short lifetime, and rotation. [[Secure-Cookie-Attributes]] develops each.

Cross-site request forgery exploits automatic sending. A malicious site can submit a form to the application, and the browser attaches the cookie. SameSite reduces this. A synchronizer token remains the stronger defense because it requires a value the attacker cannot read. Do not rely on SameSite alone for sensitive state changes.

Subdomain exposure is a frequent issue. A cookie scoped to a parent domain is sent to every subdomain. If a subdomain has a weakness or is controlled by another team, the cookie is exposed. Use `__Host-` prefix rules or omit `Domain`. Avoid hosting untrusted content on a sibling subdomain.

Cookie tossing involves setting a cookie from a sibling subdomain that overlaps the application's cookie. The browser may send both, and the server may pick the wrong one. Strict naming, the `__Host-` prefix, and rotation at login reduce the risk. Reject duplicate session cookies rather than choosing the first.

Session fixation through a client-set cookie is prevented by rotation at login. A server that reads a pre-existing identifier and attaches the authenticated user to it is vulnerable. Create a fresh record and identifier after login.

Transport exposure occurs when the cookie is sent over plain HTTP. `Secure` prevents the browser from sending it on HTTP requests. HSTS reduces the chance of a downgrade. The TLS notes in Chapter 1 cover the protocol side.

Logging mistakes leak cookies. A proxy that logs full request headers will record the `Cookie` header. Configure scrubbing. If correlation is needed, log a hash of the identifier. A log that contains raw session cookies is a credential store.

The table below maps threats to controls.

| Threat | Root cause | Control |
|---|---|---|
| Script theft | Missing HttpOnly | Set HttpOnly |
| Transport capture | Missing Secure | Set Secure and TLS |
| CSRF | Automatic sending | SameSite plus token |
| Subdomain exposure | Broad Domain | Narrow scope and prefix |
| Cookie tossing | Duplicate cookies | Strict name and rotation |
| Log leakage | Header logging | Scrubbing and hashing |

Detection includes monitoring for a session used from a new device or location. Alert on duplicate session cookies, which suggest tossing. Track the rate of invalid identifiers as a sign of probing.

Impact analysis is direct. A stolen cookie gives full access to the victim's session until revocation. For an administrator, that is application-wide compromise. Cookie flaws often combine with XSS or a misconfigured proxy.

Limitations matter. Cookie attributes do not fix XSS or CSRF by themselves. They reduce the value of a successful exploit. They do not make authorization correct. Defense must be layered.

## 4. Practical Implementation

Examples use localhost and dummy data. Production settings are noted explicitly.

### Django

Django configures cookie behavior in settings.

```python
# settings.py — local lab configuration
SESSION_COOKIE_NAME = "lab.sid"
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_SECURE = False   # set True in production with HTTPS
SESSION_COOKIE_SAMESITE = "Lax"
SESSION_COOKIE_PATH = "/"
SESSION_COOKIE_AGE = 1800
```

These settings produce a session cookie with the stated attributes. Dependencies are Django and the session middleware. Expected behavior is a `Set-Cookie` header with `HttpOnly` and `SameSite=Lax`. A common error is leaving `SECURE=False` in production. Verify locally with `curl -i` against `http://127.0.0.1:8000/login`.

A secure production configuration changes two values:

```python
# settings.py — production pattern, not used in the local lab
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
SECURE_SSL_REDIRECT = True
```

`SECURE_SSL_REDIRECT` sends HTTP requests to HTTPS. Dependencies include a TLS-terminating proxy. Expected behavior is that cookies are only sent over HTTPS. A common error is enabling these behind a proxy that does not set forwarding headers, which creates a redirect loop. Verify in a staging environment, not on a live service.

Logout clears the cookie and the record:

```python
# views.py — local lab example
from django.contrib.auth import logout
from django.http import JsonResponse

def demo_logout(request):
    logout(request)
    return JsonResponse({"detail": "logged out"})
```

Django sends a cookie with an expired date and deletes the session record. Dependencies are Django. Expected output is a cleared cookie. A common error is deleting the cookie in JavaScript only. Verify locally by reusing the old cookie after logout.

### Express.js

Express sets cookie options through the session middleware.

```javascript
// app.js — local lab example
const session = require("express-session");

app.use(session({
  name: "__Host-lab.sid",
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: {
    secure: false,   // true in production with HTTPS
    httpOnly: true,
    sameSite: "lax",
    path: "/",
    maxAge: 1800000
  }
}));
```

The `__Host-` prefix enforces strict rules in browsers that support it. With that prefix, `secure` must be true and `domain` must be absent. The local example sets `secure: false` for plain HTTP testing, so the prefix would not be honored by a strict browser; use a plain name in the lab and the prefix in production. Dependencies are `express-session`. A common error is setting a `domain` with the `__Host-` prefix. Verify locally with `curl -i`.

A production configuration for a trusted proxy:

```javascript
// production pattern — not used in the local lab
app.set("trust proxy", 1);
app.use(session({
  name: "__Host-lab.sid",
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: { secure: true, httpOnly: true, sameSite: "lax", path: "/" }
}));
```

`trust proxy` lets Express read `X-Forwarded-Proto` from the trusted proxy. Set it only when the application is behind a known proxy; otherwise an attacker can forge the header. Dependencies are a TLS-terminating proxy. Verify in staging.

The vulnerable pattern sets a readable cookie:

```javascript
// VULNERABLE — do not use
res.cookie("session", sid, { httpOnly: false, secure: false });
```

Script can read the value, and it can travel over plain HTTP. The secure configuration above replaces it.

## 5. Advanced Topics

SameSite behavior has three values. `Strict` sends the cookie only in same-site contexts, which gives the strongest CSRF protection but can break legitimate cross-site links. `Lax` sends it on top-level navigations, which is a useful default. `None` sends it everywhere and requires `Secure`. Choose based on the application's cross-site needs.

Cookie prefixes are a simple defense. `__Secure-` requires the `Secure` attribute and HTTPS. `__Host-` requires `Secure`, a path of `/`, and no `Domain`. A browser rejects a cookie that violates the prefix rules. This prevents a subdomain from setting an overlapping cookie with a weaker scope.

Third-party cookie restrictions change designs that rely on embedded contexts. An application framed inside another site may not receive its session cookie. Prefer first-party flows. Where an embedded context is necessary, browsers offer partitioned storage mechanisms, but these are not a substitute for a proper session design.

Cookie partitioning is a browser feature that isolates third-party storage by top-level site. It reduces tracking but also breaks some legacy session patterns. Test the application in current browsers. Do not assume a cookie set in one context will appear in another.

Cookie rotation across clients needs planning. A browser updates automatically, but a native mobile app, a desktop client, and a service-to-service caller may cache the identifier. Document every client that holds the cookie and how it receives updates. A rotation that ignores one client will log that client out.

Storage of session cookies in automated clients requires care. A script that stores cookies in a file must protect that file like a credential. Never commit it. Use a secret store and restrict permissions.

Compliance frameworks require secure cookie attributes and logout invalidation. Show evidence from configuration and tests. OWASP ASVS includes relevant checks. A setting in documentation without enforcement is not a control.

Research on cookies continues as browsers change privacy rules. The core security attributes have been stable for years. Follow browser documentation for changes to SameSite, prefixes, and third-party access rather than relying on old articles.

> [!note]+ Not executed
>
> Header examples were not run during writing. Confirm actual `Set-Cookie` output with `curl -i` in a local lab. The `__Host-` prefix requires HTTPS, so the plain HTTP lab example uses a plain name.

## Design Decisions and Trade-offs

The first decision is cookie scope. Omitting `Domain` scopes the cookie to the exact host and is safest. Setting a parent domain shares the cookie across subdomains, which helps single sign-on but increases exposure. Choose the narrowest scope that works. If cross-subdomain login is required, accept the risk and compensate with rotation and monitoring.

The second decision is lifetime. A short cookie lifetime limits the value of theft but requires frequent re-login. A long lifetime improves usability but extends exposure. Use a short idle window and an absolute server-side limit. Make the cookie non-persistent for sensitive applications so it disappears when the browser closes.

The third decision is SameSite. `Lax` is a reasonable default for most applications. `Strict` is stronger but can break links from external sites. `None` is needed for some cross-site flows and requires `Secure`. Test the user journeys before choosing. A setting that breaks a password reset link is worse than a slightly weaker default.

The fourth decision is cookie name and prefix. A generic name such as `session` may collide with other applications on the same host. A unique name avoids that. The `__Host-` prefix adds browser-enforced rules but requires HTTPS and a narrow scope. Use it in production when the constraints fit.

The fifth decision is what to do on logout. Delete the server record and expire the browser cookie. Some systems also rotate a CSRF token. A complete logout leaves no usable value on either side of the boundary.

The final decision is how to handle multiple cookies with the same name. Reject ambiguous requests rather than choosing one. An attacker can plant a duplicate through a subdomain, and a server that picks the first value may be tricked. Strict parsing is a small cost for a meaningful defense.

## Practical Rules

- Set `HttpOnly` and `Secure` on session cookies.
- Use `SameSite=Lax` unless the application needs another mode.
- Scope the cookie to the exact host; avoid a broad `Domain`.
- Consider the `__Host-` prefix in HTTPS production.
- Keep the cookie value small and opaque.
- Never place the identifier in a URL or log.
- Invalidate the server record and expire the cookie on logout.
- Reject duplicate or malformed session cookies.

A final rule is to inspect real `Set-Cookie` headers in tests. Configuration files can be wrong in subtle ways. A local `curl -i` check confirms which attributes the server actually sends. Repeat it after framework upgrades.

Two more operational details help. First, cookies are subject to size and count limits that vary by browser. A session cookie with only an identifier is far below those limits, but an application that also stores preferences or feature flags in cookies can approach them. Keep the session cookie dedicated to the identifier. Second, cookie values are visible to anyone with physical access to the browser profile unless disk encryption is used. A session cookie in a shared or public computer is a real risk. Short idle timeouts and a clear logout reduce that exposure.

Cookie behavior also differs across clients. A browser enforces attributes, but a custom HTTP client may ignore `Secure` or `SameSite`. APIs consumed by scripts should use explicit authorization headers instead of relying on browser cookie rules. A mixed design that accepts both a cookie and a header must define precedence so an attacker cannot exploit the difference.

## Summary

Cookie-based sessions carry the identifier in a browser cookie that is sent automatically. Attributes such as `HttpOnly`, `Secure`, and `SameSite` limit theft and CSRF. Scope, lifetime, and rotation determine the remaining risk. The next note covers [[Session-Lifecycle]].

## References

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [MDN Web Docs: Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — Mozilla. Accessed 2026-11-26.
- [MDN Web Docs: Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies) — Mozilla. Accessed 2026-11-26.
- [RFC 6265: HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265) — IETF, 2011. Accessed 2026-11-26.
- [Django Session Documentation](https://docs.djangoproject.com/en/stable/topics/http/sessions/) — Django Software Foundation. Accessed 2026-11-26.
- [express-session Documentation](https://github.com/expressjs/session) — Express.js project. Accessed 2026-11-26.
