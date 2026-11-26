---
title: Secure Cookie Attributes
aliases:
  - Cookie Security Attributes
  - HttpOnly Secure SameSite
tags:
  - web-security
  - authentication
  - cookies
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Secure Cookie Attributes

> [!info]+ Key idea
>
> Cookie attributes control how a browser stores and sends a cookie. `HttpOnly`, `Secure`, and `SameSite` limit script access, transport exposure, and cross-site sending. Correct scoping prevents a sibling site from receiving the session cookie.

## 1. Fundamentals

A cookie is more than a name and a value. A `Set-Cookie` header carries attributes that tell the browser when and where to send the cookie. Getting these attributes right is one of the simplest and highest-value security tasks in a web application.

The three most important attributes for a session cookie are `HttpOnly`, `Secure`, and `SameSite`. `HttpOnly` prevents JavaScript from reading the cookie through `document.cookie`. This limits the damage from cross-site scripting (XSS), because script cannot steal the identifier directly. `Secure` tells the browser to send the cookie only over HTTPS. This prevents exposure on plain HTTP. `SameSite` tells the browser whether to send the cookie on cross-site requests. This reduces cross-site request forgery (CSRF).

Scope attributes control where the cookie is sent. `Domain` selects which hosts receive it. Omitting `Domain` scopes the cookie to the exact host that set it. `Path` selects which paths receive it. A narrow scope reduces exposure to other applications on the same domain.

Lifetime attributes control how long the browser keeps the cookie. `Max-Age` sets a lifetime in seconds. `Expires` sets an absolute date. A session cookie without either disappears when the browser closes. For a session identifier, a short lifetime is appropriate; the server record is authoritative.

Cookie prefixes add browser-enforced rules. A cookie name beginning with `__Secure-` must be set with the `Secure` attribute over HTTPS. A name beginning with `__Host-` must be `Secure`, have a path of `/`, and have no `Domain` attribute. A browser rejects a cookie that violates these rules. Prefixes prevent a weaker subdomain from setting an overlapping cookie.

Other attributes exist. `Priority` hints to the browser which cookies to keep under pressure. `Partitioned` opts a cookie into partitioned storage for third-party contexts. These are less central to session security than the core attributes.

Attributes are set by the server and enforced by the browser. The browser can ignore a cookie that violates a prefix rule. It can also decline a `Secure` cookie set over plain HTTP. Developers should verify the actual `Set-Cookie` header with a tool such as `curl`, because framework configuration can be wrong in subtle ways.

A helpful analogy is a sealed envelope. The value is the message. `HttpOnly` means only the postal service can open it, not scripts on the page. `Secure` means it can travel only on a protected road. `SameSite` means it cannot be handed to a stranger. Scope attributes decide which addresses can receive it.

## 2. Architecture and Technical Internals

A typical secure session cookie looks like this:

```http
Set-Cookie: __Host-lab.sid=9f3c...; Path=/; Secure; HttpOnly; SameSite=Lax; Max-Age=1800
```

Each attribute has a precise effect. `HttpOnly` sets a flag that hides the cookie from script. It does not prevent script from causing requests that carry the cookie. XSS defenses such as output encoding and Content Security Policy are still required. `Secure` controls transport. It does not encrypt the cookie at rest in the browser profile.

`SameSite` has three values. `Strict` sends the cookie only in same-site contexts. `Lax` sends it on top-level navigations to the site, which preserves most links while blocking many cross-site POST requests. `None` sends it everywhere and requires `Secure`. A session cookie for a normal web application usually uses `Lax`.

Same-site is defined by the registrable domain and scheme, not by the exact host. A subdomain is same-site with its parent. This is why scope and prefixes matter. A `SameSite` cookie does not protect against a malicious subdomain.

The following diagram shows how the browser decides whether to attach a cookie.

```mermaid
flowchart TD
  A["Outgoing request"] --> B{"Secure required and HTTPS"}
  B -->|No| C["Do not send"]
  B -->|Yes| D{"Domain and path match"}
  D -->|No| C
  D -->|Yes| E{"SameSite rule allows"}
  E -->|No| C
  E -->|Yes| F["Attach cookie"]
```

The browser checks the scheme, the scope, and the SameSite rule before adding the cookie. A failure at any step means the cookie is not sent. This ordering explains why a misconfigured `Secure` attribute can make login appear broken in a local HTTP lab.

Cookie parsing on the server must be strict. The `Cookie` header is controlled by the client. An application should read only the expected name, check its format, and ignore unknown cookies. A duplicate cookie with the same name should be rejected rather than resolved by guessing.

Cookie size is limited to roughly 4 kilobytes per cookie in common browsers. A session identifier is far smaller. Putting roles or user data into a cookie consumes space and exposes values to the client. Keep the session cookie as a pointer.

Framework defaults vary. Django sets `HttpOnly` by default and offers settings for `Secure` and `SameSite`. Express session middleware requires the application to set each cookie option. A developer must review the effective header, not assume the framework chose safely.

> [!important]+ Local lab exception
>
> In a plain HTTP localhost lab, `Secure` prevents the browser from storing the cookie. Set `Secure=False` only for the local test and set it to true in every HTTPS deployment. Never carry the lab setting into production.

## 3. Security Analysis

Cross-site scripting is limited by `HttpOnly`. Without it, a script can read `document.cookie` and send the value to an attacker. With it, the script cannot read the value. The script can still make requests that carry the cookie, so XSS is not fully mitigated. Output encoding and CSP remain necessary.

Cross-site request forgery is reduced by `SameSite`. A `Lax` cookie is not sent on a cross-site POST, which blocks the classic form-based attack. A `Strict` cookie is stronger but can break legitimate links from other sites. `SameSite` is not a complete CSRF defense; a synchronizer token is stronger. The CSRF notes in Chapter 2 cover this.

Transport capture is prevented by `Secure` combined with HSTS. Without `Secure`, a cookie can be sent over plain HTTP if the user follows an HTTP link. An observer on the network can read it. HSTS reduces the chance of a downgrade. `Web-Fundamentals/HSTS.md` covers the protocol side.

Subdomain exposure is limited by scope. A cookie set with `Domain=example.test` is sent to every subdomain. If one subdomain is compromised or controlled by another team, the cookie is exposed. Omitting `Domain`, or using the `__Host-` prefix, limits the cookie to one host.

Cookie tossing involves setting a cookie from a sibling subdomain that overlaps the application's cookie. A server that accepts the first matching value may use the attacker's value. Use a unique name, a narrow scope, the `__Host-` prefix, and strict server parsing.

Session fixation through a planted cookie is prevented by rotation at login, not by attributes alone. A `Secure` cookie set over HTTPS can still be planted through a subdomain. Rotation is the definitive control. [[Session-Creation-and-Renewal]] covers it.

Logging leakage occurs when a proxy records the `Cookie` header. Configure scrubbing. Attributes do not help once the value is written to a log. Log a hash if correlation is needed.

The table below maps attributes to the threats they limit.

| Attribute | Limits | Does not limit |
|---|---|---|
| HttpOnly | Script reading the value | Script making requests |
| Secure | Plain HTTP transport | Theft from device storage |
| SameSite | Many cross-site requests | Same-site subdomain attacks |
| Narrow Domain | Subdomain exposure | Compromise of the exact host |
| Cookie prefix | Weak overlapping cookies | All fixation attacks |

Detection includes verifying headers in tests and monitoring for duplicate session cookies. Alert when a session is used from an unexpected context. Track the number of cookies rejected by prefix rules in the browser if telemetry is available.

Impact analysis is clear. A missing `HttpOnly` turns XSS into session theft. A missing `Secure` exposes the cookie on HTTP. A weak `SameSite` setting enables CSRF. Each attribute closes a specific path to account takeover.

Limitations matter. Attributes reduce the value of other flaws; they do not fix those flaws. They do not replace rotation, expiry, or authorization checks. Defense remains layered.

## 4. Practical Implementation

Examples use localhost and dummy data. Production differences are noted.

### Django

Django configures session and CSRF cookie attributes in settings.

```python
# settings.py — local lab configuration
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_SECURE = False   # True in production with HTTPS
SESSION_COOKIE_SAMESITE = "Lax"
SESSION_COOKIE_NAME = "lab.sid"
CSRF_COOKIE_HTTPONLY = False    # frontend may need it; see note below
CSRF_COOKIE_SECURE = False
CSRF_COOKIE_SAMESITE = "Lax"
```

The session cookie is `HttpOnly`. The CSRF cookie is deliberately readable by script in many designs, because JavaScript must attach the token to requests. Setting `CSRF_COOKIE_HTTPONLY=True` requires a different token delivery pattern. Dependencies are Django. Expected output is a `Set-Cookie` header with the stated flags. A common error is setting `SESSION_COOKIE_SECURE=True` in a plain HTTP lab, which prevents login. Verify locally with `curl -i`.

A production configuration uses HTTPS settings:

```python
# settings.py — production pattern, not used in the local lab
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
SECURE_SSL_REDIRECT = True
SESSION_COOKIE_SAMESITE = "Lax"
```

`SECURE_SSL_REDIRECT` redirects HTTP to HTTPS. Dependencies include a TLS-terminating proxy. Expected behavior is that cookies travel only over HTTPS. A common error is enabling the redirect behind a proxy that does not forward the scheme, causing a loop. Verify in staging.

### Express.js

Express session middleware sets cookie options explicitly.

```javascript
// app.js — local lab example
const session = require("express-session");

app.use(session({
  name: "lab.sid",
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

The options mirror the Django example. Dependencies are installed with `npm install express-session`. Expected output is a cookie with `HttpOnly` and `SameSite=Lax`. A common error is relying on framework defaults without inspecting the header. Verify locally with `curl -i`.

A production configuration with a cookie prefix:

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

The `__Host-` prefix requires `Secure`, `Path=/`, and no `Domain`. `trust proxy` must be set only when the application sits behind a known proxy. Dependencies are a TLS-terminating proxy. Verify in staging.

The vulnerable configuration omits protection:

```javascript
// VULNERABLE — do not use
cookie: { httpOnly: false, secure: false, sameSite: "none" }
```

This allows script access, HTTP transport, and cross-site sending. The secure configuration above replaces it.

## 5. Advanced Topics

Cookie prefixes are underused. `__Host-` gives strong guarantees about scope and transport. Use it when the application is served from a single host over HTTPS and does not need a parent domain. `__Secure-` is weaker but still requires HTTPS. A browser that does not support prefixes ignores the special rules, so attributes must still be set correctly.

Third-party cookie restrictions affect embedded scenarios. A session cookie used inside an iframe on another site may be blocked. Prefer first-party flows. Where cross-site storage is necessary, browsers provide partitioned cookies, but these are not a general session solution. Test in current browsers.

Cookie partitioning isolates third-party storage by top-level site. It reduces tracking but changes behavior for embedded applications. A session that relied on a third-party cookie may disappear. Document the dependency and move to a first-party design where possible.

SameSite and single sign-on need thought. A callback from an identity provider is a cross-site navigation. `Lax` typically allows the cookie on a top-level GET callback. A POST callback may require `SameSite=None` with `Secure`. Test the full flow before tightening the setting.

Cookie rotation and prefixes interact. A new value under the same prefixed name is accepted by the browser. Changing the name requires a new cookie and a migration plan. Choose the name carefully at launch.

Compliance frameworks require secure attributes and scoped cookies. Show the effective header in tests, not just the configuration file. OWASP ASVS includes checks for cookie flags.

Research on cookies continues as browsers change privacy rules. The core attributes have been stable for years. Follow browser documentation for changes to SameSite, prefixes, and third-party access rather than older articles.

> [!note]+ Not executed
>
> Header examples were not run during writing. Confirm the actual `Set-Cookie` header with `curl -i` in a local lab. The `__Host-` prefix example requires HTTPS and is not used in the plain HTTP lab.

## Design Decisions and Trade-offs

The first decision is `SameSite`. `Lax` is a good default for most applications. `Strict` is stronger but can break links from email or other sites. `None` is required for some cross-site flows and mandates `Secure`. Test the user journeys before choosing. A secure setting that breaks password reset links is not a good outcome.

The second decision is cookie scope. Omitting `Domain` is safest. A parent domain supports cross-subdomain sessions but exposes the cookie to every subdomain. If a single sign-on design requires sharing, accept the risk and compensate with rotation and monitoring.

The third decision is cookie lifetime. A short lifetime reduces theft value but causes frequent re-login. Use a short idle window and rely on the server record for authority. A non-persistent cookie that disappears when the browser closes is appropriate for sensitive applications.

The fourth decision is whether to use a prefix. `__Host-` is strong but requires a narrow scope and HTTPS. If the application is served from one host, use it. If multiple subdomains must share, use `__Secure-` or a plain name with careful scope.

The fifth decision is CSRF cookie readability. Many applications set `CSRF_COOKIE_HTTPONLY=False` so JavaScript can read the token. This is a deliberate exception to the general rule that cookies should be `HttpOnly`. Keep the CSRF token separate from the session cookie so the valuable identifier remains protected.

The final decision is cookie name. A unique name avoids collisions with other applications on the same host. A generic name such as `session` may be overwritten by another app. Choose a name that is specific to the application.

## Practical Rules

- Set `HttpOnly` and `Secure` on the session cookie.
- Use `SameSite=Lax` unless the flow requires another mode.
- Omit `Domain` for the narrowest scope.
- Use the `__Host-` prefix when the constraints fit.
- Keep the cookie value small and opaque.
- Set a short lifetime and rely on the server record.
- Keep the CSRF token in a separate cookie from the session identifier.
- Verify the actual `Set-Cookie` header in tests.

A final rule is to check attributes after every framework upgrade. Defaults change between releases. A local `curl -i` check is quick and catches a silent regression. Add it to the release checklist.

## Attribute Interactions in Practice

Attributes do not act independently. A `Secure` cookie set over plain HTTP is rejected by the browser, which means a local lab with `Secure=True` produces no usable session. A `SameSite=None` cookie without `Secure` is also rejected in current browsers. A `__Host-` cookie without `Path=/` or with a `Domain` attribute is rejected. Understanding these combinations prevents confusing failures during development.

The browser stores cookies in a jar indexed by domain, path, and name. Two cookies with the same name but different paths can coexist. A server that reads a cookie by name without checking the path may pick the wrong value. Keep the session cookie path at `/` and use a unique name so ambiguity does not arise.

Cookie deletion has its own rules. To clear a cookie, the server sends a `Set-Cookie` with the same name, domain, and path, plus an expiry in the past or `Max-Age=0`. If any of those attributes differ, the browser treats it as a different cookie and the old one remains. Logout handlers must match the original attributes. This is a common source of sessions that appear to persist after logout.

Multiple cookies with the same name can be sent by the browser in an order that the server does not expect. The specification does not guarantee a useful order. A server that reads the first value may be influenced by an attacker who planted a duplicate from a sibling subdomain. Reject a request that contains more than one cookie with the session name.

Mobile and desktop clients that are not browsers may ignore SameSite and prefixes entirely. A native application that stores cookies in a custom jar must enforce transport security itself. Do not assume browser protections apply to every client. APIs consumed by scripts should use explicit authorization headers instead.

Cookie attributes are visible to anyone who inspects network traffic. They are not secrets. The value is the secret. Keep the attributes correct and focus secrecy on the identifier itself. A design that hides the attributes while leaving the value exposed has misunderstood the threat model. Review the effective header from the deployed application, not from a local development server, because a TLS-terminating proxy may add or rewrite attributes on the way out without the application team knowing, so test through the same path users take, including every proxy and gateway in the request path.

## Summary

Cookie attributes decide how the browser protects and sends the session identifier. `HttpOnly`, `Secure`, and `SameSite` address script access, transport exposure, and cross-site sending. Scope and prefixes prevent subdomain exposure. The next note covers [[Distributed-Session-Storage]].

## References

- [MDN Web Docs: Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — Mozilla. Accessed 2026-11-26.
- [MDN Web Docs: Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies) — Mozilla. Accessed 2026-11-26.
- [RFC 6265: HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265) — IETF, 2011. Accessed 2026-11-26.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Django Session Documentation](https://docs.djangoproject.com/en/stable/topics/http/sessions/) — Django Software Foundation. Accessed 2026-11-26.
