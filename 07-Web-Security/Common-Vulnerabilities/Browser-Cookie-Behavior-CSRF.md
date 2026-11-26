---
title: Browser Cookie Behavior CSRF
aliases:
  - Cookie Behavior and CSRF
  - Ambient Cookie Authority
tags:
  - web-security
  - csrf
  - cookies
  - browser
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Browser Cookie Behavior CSRF

> [!info]+ Key idea
>
> A browser sends cookies automatically based on domain, path, and SameSite rules. This automatic behaviour creates the condition for CSRF. Understanding cookie scope and attributes explains both the flaw and the controls.

## 1. Fundamentals

A cookie is a small piece of data stored by the browser. A server sets it with the `Set-Cookie` response header. The browser stores it and sends it with later requests. The browser decides when to send it based on rules. The application does not send the cookie explicitly. This is why cookies are called ambient credentials.

The rules matter for CSRF. If a cookie is sent on a cross-site request, that request carries the user's session. The server may act on it. See [[CSRF-Fundamentals]].

### 1.1 Cookie attributes

Important attributes include the following.

- `Name=Value` sets the data.
- `Expires` and `Max-Age` control lifetime.
- `Domain` controls which hosts receive the cookie.
- `Path` controls which paths receive it.
- `Secure` requires HTTPS.
- `HttpOnly` blocks JavaScript access.
- `SameSite` controls cross-site sending.

Each attribute changes behaviour. A mistake in one can weaken security.

The browser stores cookies per site. A user can have many cookies for one site. The server reads the values it needs. A cookie is not encrypted by default. It should not contain sensitive data unless the value is a random session identifier. See `04-Cryptography/` for token design concepts.

### 1.2 Comparison of security attributes

| Attribute | Protects against | Does not protect against |
|---|---|---|
| HttpOnly | Script reading the cookie | CSRF |
| Secure | Network interception | CSRF |
| SameSite | Cross-site sending | XSS |
| Domain scope | Unnecessary sharing | CSRF within the site |

The table shows why CSRF needs its own control. No cookie attribute alone proves intent.

### 1.3 A short history

Cookies were introduced in the 1990s to keep state on the web. Their automatic behaviour was useful. Security issues appeared later. HttpOnly and Secure were added. SameSite was added to address CSRF. Modern browsers apply defaults that improve safety, but the application should still set attributes explicitly.

Browsers now treat a cookie without SameSite as Lax in many cases. This default reduces risk. It does not remove the need for a token. A top-level navigation still carries a Lax cookie. An attacker can use a link or a form to trigger such a navigation. Explicit configuration also documents the intent.

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy cookies. Do not test cookie behaviour on any site you do not own or have written permission to assess.

## 2. Technical internals

### 2.1 Domain and path matching

A cookie has a domain. The browser sends it to that domain and its subdomains if the domain attribute is set. A cookie without a domain attribute is a host-only cookie. It is sent only to the exact host. Host-only is safer.

A cookie has a path. The browser sends it only to matching paths. Path matching is not a security boundary. A subdomain can often override a cookie for a parent domain. Do not rely on path or domain alone to protect a session.

The browser also applies rules for secure origins. A cookie set over HTTPS with the Secure flag is not sent over HTTP. This prevents a network attacker from reading it. A cookie set without Secure can be sent over both. Always set Secure for a session cookie.

A cookie can be overwritten by a response from the same site. The browser keeps only one cookie with a given name, domain, and path. A response can replace the value. This is why a subdomain with a broad Domain attribute can interfere with a session. Keep the scope narrow.

### 2.2 Automatic sending

The browser attaches cookies before the request leaves. Script does not need to add them. An image element, a form, or a fetch call all trigger cookie sending. The Same-Origin Policy does not stop the request. It only limits reading the response.

This is the core of CSRF. The attacker does not need the cookie value. They only need the browser to send it.

### 2.3 First-party and third-party context

A request is same-site when the top-level site matches the target site. It is cross-site otherwise. The `SameSite` attribute uses this distinction. A subdomain of the same registrable domain is usually same-site. See [[SameSite-Cookies-CSRF]].

### 2.4 Request and response flow

The server sets a cookie. The browser stores it. A request to the target site carries it automatically.

```mermaid
flowchart TD
    A["Server sends Set-Cookie"] --> B["Browser stores cookie"]
    B --> C["User visits another site"]
    C --> D["Other site triggers request"]
    D --> E["Browser attaches cookie by rules"]
    E --> F["Server sees session"]
    D -. "No user intent" .-> G["CSRF condition"]
    G --> E
```

The automatic attachment is the key step. SameSite changes the rules that lead to it.

### 2.5 Cookie examples

```http
Set-Cookie: session=dummy-session-id; Path=/; HttpOnly; Secure; SameSite=Lax
```

This cookie is host-only if no domain is set. It is sent for all paths. Script cannot read it. It requires HTTPS. It is sent on same-site requests and top-level navigations from other sites. It is not sent on cross-site subrequests.

```http
Set-Cookie: session=dummy-session-id; Domain=example.test; Path=/; SameSite=None; Secure
```

This cookie is sent to subdomains. `SameSite=None` allows cross-site sending. It requires `Secure`. This is the configuration most exposed to CSRF. It may be needed for third-party integrations. It requires a strong CSRF token.

### 2.6 Django and Express cookie settings

```python
# Label: secure Django session cookie settings.
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_SECURE = True
SESSION_COOKIE_SAMESITE = "Lax"
CSRF_COOKIE_HTTPONLY = False  # The token must be readable by the form.
CSRF_COOKIE_SAMESITE = "Lax"
```

```javascript
// Label: secure Express session cookie settings.
app.use(
  session({
    secret: process.env.SESSION_SECRET,
    cookie: {
      httpOnly: true,
      secure: true,
      sameSite: "lax",
    },
  })
);
```

The token cookie may need to be readable by script in a double-submit design. The session cookie should be HttpOnly. Keep the two separate.

Django sets the session cookie with HttpOnly by default. The settings above make the other attributes explicit. The CSRF cookie is readable by default because a form script may need it. If the application uses the `X-CSRFToken` header, the token must be available to script. Do not make both cookies HttpOnly unless the token is rendered into the page another way.

Express session middleware does not enable all attributes by default. The `cookie` object in the example sets them. Confirm the `trust proxy` setting when the app runs behind a proxy. Without it, the middleware may not detect HTTPS and may refuse to set Secure cookies.

## 3. Security analysis

### 3.1 Root cause

The root cause is that credential transmission is automatic. The browser cannot know user intent. The server must require an additional signal.

### 3.2 Affected component

The affected component is the session cookie and the browser's cookie jar. Any endpoint that relies on the cookie is affected.

### 3.3 Prerequisites

The cookie must be sent with the forged request. A cookie without SameSite protection is sent. A `SameSite=None` cookie is always sent. A `Lax` cookie is sent on top-level navigations.

### 3.4 Impact

The impact is unauthorized state changes. The victim's session is used. The server logs show a legitimate session. This complicates detection.

### 3.5 Detection

Browser developer tools show cookie attributes and request attachment. Code review finds missing attributes. Monitoring can look for state changes from unexpected origins.

## 4. Prevention and mitigation

### 4.1 Primary controls

Set `SameSite=Lax` or `Strict` on session cookies. Use CSRF tokens. Do not use `Domain` unless subdomains need the cookie. See [[SameSite-Cookies-CSRF]] and [[Synchronizer-Tokens]].

### 4.2 Secondary controls

- Set `HttpOnly` and `Secure`.
- Keep session lifetimes short.
- Use token rotation.
- Re-authenticate for sensitive actions.
- Monitor state changes.

### 4.3 Common mistakes

A common mistake is to think HttpOnly prevents CSRF. It does not. Another is to rely on `Secure` for CSRF. It only protects transport. A third is to set `Domain` broadly.

A fourth mistake is to assume the browser default for SameSite will never change. Defaults evolve. Set the attribute explicitly so behaviour is predictable. A fifth is to put the session identifier in a URL. URLs are logged and shared. Keep credentials in cookies.

## 5. Practical implementation in the lab

### 5.1 Environment

Run a local service on `127.0.0.1`. Set the cookie attributes above. Use a browser to inspect the cookie store. Use dummy values.

```http
Set-Cookie: session=dummy-session-id; Path=/; HttpOnly; Secure; SameSite=Lax
```

This header is a lab example. HTTPS is needed for `Secure`; use a local certificate in the lab.

### 5.2 Observing cookie attachment

In your own lab, open developer tools and inspect the network requests. Confirm which requests carry the cookie. Confirm that a cross-site subrequest does not carry a Lax cookie. Record the observation.

### 5.3 Verification checklist

1. Confirm HttpOnly is set on the session cookie.
2. Confirm Secure is set.
3. Confirm SameSite is set.
4. Confirm the Domain attribute is as narrow as possible.
5. Confirm a CSRF token is required.

### 5.4 Troubleshooting the lab

- If Secure blocks the cookie, use HTTPS locally.
- If the cookie is missing, check the Domain and Path.
- If script cannot read the token, check HttpOnly on the token cookie.

## 6. Advanced topics

### 6.1 Cookie prefixes

Cookie prefixes such as `__Host-` and `__Secure-` add constraints. `__Host-` requires Secure, a path of `/`, and no Domain attribute. This makes the cookie host-only. Use prefixes to enforce good settings.

### 6.2 Subdomain trust

A subdomain can set a cookie for a parent domain. If a subdomain is compromised or controlled by another party, it can affect the session. Keep the Domain attribute narrow. Avoid hosting untrusted content on a sibling subdomain.

### 6.3 Relationship to other notes

Cookie behaviour is the basis of [[CSRF-Attack-Flow]]. Controls are in [[SameSite-Cookies-CSRF]]. Tokens are in [[Synchronizer-Tokens]].

### 6.4 Secure development practices

Set cookie attributes explicitly. Review session configuration. Test cross-site behaviour in a browser. Keep token cookies separate from session cookies.

### 6.5 Defense in depth summary

SameSite and tokens are the main controls. HttpOnly and Secure support them. Only an explicit intent signal removes the root cause.

### 6.6 Cookie lifetime and rotation

A session cookie usually has no explicit expiry. It lives until the browser closes. A persistent cookie has an expiry date. Persistent session cookies increase risk because the credential survives a restart. Use session cookies for authentication where possible.

Rotation means changing the session identifier after a privilege change. After login, issue a new identifier. This prevents session fixation and limits the value of a stolen token. CSRF does not steal the cookie, but rotation is still good practice.

### 6.7 Same-site and same-origin compared

Same-origin is stricter. Two URLs are same-origin when the scheme, host, and port match. Same-site is broader. It usually means the same registrable domain and scheme. A subdomain is same-site but not same-origin with the parent.

The Same-Origin Policy governs reading responses. The SameSite cookie attribute governs sending cookies. Confusing the two leads to mistakes. A request can be same-site but cross-origin, such as a request from a subdomain. A SameSite cookie may be sent even though the Same-Origin Policy blocks the response.

### 6.8 Cookie jars and ordering

The browser stores cookies in a jar. When a request is made, the browser selects matching cookies. It orders them by path length and creation time. A server should not assume a single cookie. A long path can take precedence. Keep cookie names unique and paths simple.

### 6.9 Detection engineering

Log cookie attributes at session creation. Alert when a session cookie lacks Secure or SameSite. Alert when a Domain attribute is broader than expected. In browser tests, inspect network requests and confirm attachment rules. These checks catch configuration drift.

### 6.10 Testing matrix

Use a small matrix when testing your own cookie configuration.

| Attribute | Expected value |
|---|---|
| HttpOnly | True on session cookie |
| Secure | True |
| SameSite | Lax or Strict |
| Domain | Host-only unless needed |
| Path | `/` for session |
| Prefix | `__Host-` where possible |

Record the actual values from the browser. Any deviation needs a reason.

### 6.11 Remediation workflow

Set attributes explicitly in the framework. Use a host-only cookie. Apply a prefix if the deployment supports it. Add SameSite. Keep a separate readable token cookie if needed. Add regression tests. Review configuration after framework upgrades.

### 6.12 Detailed attribute semantics

The `Expires` attribute takes a date. The cookie is deleted after that date. The `Max-Age` attribute takes a number of seconds. It takes precedence when both are present. A session cookie has neither. It is removed when the browser session ends.

The `Domain` attribute must be a suffix of the current host. A server cannot set a cookie for an unrelated domain. A value such as `example.test` allows `app.example.test` and `shop.example.test`. Without the attribute, the cookie is host-only. Host-only is the safer choice.

The `Path` attribute limits sending to matching paths. A cookie with path `/app` is sent for `/app` and `/app/settings`. It is not sent for `/other`. Path matching is not an authorization boundary. A page on the same host can often change a cookie path.

The `Secure` attribute prevents sending over plain HTTP. It is essential whenever the site uses HTTPS. The `HttpOnly` attribute hides the cookie from `document.cookie`. It does not prevent the browser from sending it. This distinction is central to CSRF.

### 6.13 Cookie prefixes in detail

A prefix is part of the cookie name. The browser enforces rules when it sees the prefix. `__Secure-` requires the `Secure` attribute. `__Host-` requires `Secure`, a path of `/`, and no `Domain` attribute. A cookie that fails the rules is rejected.

Prefixes prevent a subdomain from overriding a host-only cookie. They also prevent a developer from forgetting an attribute. Use `__Host-` for a session cookie when the deployment allows it. Some legacy clients do not support prefixes. Test the target browsers.

### 6.14 Third-party contexts

A third-party cookie is one set by a site other than the top-level site. Browsers are restricting these cookies. A site that depends on third-party cookies for authentication will break. A CSRF defence should not depend on them.

A same-site request can still be cross-origin. A subdomain may send a request to the main site. The cookie is attached because the site is the same. The Same-Origin Policy blocks reading the response but not the request. This is why an Origin check is useful in addition to SameSite.

### 6.15 Session fixation connection

Session fixation is a related flaw. An attacker sets a session identifier for the victim before login. After login, the server accepts the same identifier. The victim's session is now known to the attacker. Cookie scope matters because an attacker on a sibling subdomain may set a parent-domain cookie.

Rotating the identifier after login defeats fixation. Use a host-only cookie with a prefix. Combine rotation with SameSite. These controls address different paths to the same credential.

### 6.16 Detection engineering

Record cookie attributes at creation time. Alert when a session cookie lacks `Secure`, `HttpOnly`, or `SameSite`. Alert when `Domain` is set without a clear need. Alert when a cookie lacks a prefix in a environment that supports prefixes.

In browser tests, inspect each request. Confirm the cookie is attached only where expected. A cross-site subrequest should not carry a Lax session cookie. A top-level navigation may carry it. These details matter when you design the test.

### 6.17 Testing matrix

Use a small matrix when testing your own cookie configuration.

| Check | Expected secure result |
|---|---|
| HttpOnly on session | True |
| Secure on session | True |
| SameSite on session | Lax or Strict |
| Domain | Host-only unless needed |
| Path | `/` for session |
| Prefix | `__Host-` where supported |
| Cross-site subrequest | Cookie not sent with Lax |
| Token cookie | Separate, readable if needed |

Record the observed values from the browser. Any deviation needs a documented reason.

### 6.18 Remediation workflow

Set attributes explicitly in the framework. Use a host-only cookie. Apply a prefix if the browsers support it. Set SameSite to Lax or Strict. Keep a separate readable token cookie if the design requires it. Add regression tests. Review configuration after every framework upgrade.

## 7. Summary

Browsers send cookies automatically. This ambient authority enables CSRF. Configure cookie scope and attributes carefully. Combine SameSite with CSRF tokens. Test only in a local lab.

> [!important]+ Key takeaway
>
> A cookie proves that a browser holds a credential. It never proves that the user intended the request.

## 8. Review and Response

### 8.1 Configuration review

Review cookie attributes after every framework upgrade. Defaults change. A setting that was once explicit may be dropped. Confirm HttpOnly, Secure, and SameSite on the session cookie. Confirm the Domain attribute is narrow. Confirm the token cookie is separate. A short review prevents drift.

### 8.2 Browser differences

Cookie behaviour varies across browsers. A prefix may be ignored by an older client. A SameSite default may differ. Test in the browsers your users actually use. A configuration that works in one engine may fail in another. Record the versions you tested.

## References

- [MDN: Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies) — Mozilla. Version: current. Accessed 2026-11-26.
- [RFC 6265: HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265) — IETF. Version: 2011. Accessed 2026-11-26.
- [MDN: SameSite cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie/SameSite) — Mozilla. Version: current. Accessed 2026-11-26.
- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [Django session settings](https://docs.djangoproject.com/en/5.1/ref/settings/#sessions) — Django Software Foundation. Version: 5.1. Accessed 2026-11-26.
- [Express session middleware](https://github.com/expressjs/session) — Express project. Version: current. Accessed 2026-11-26.
