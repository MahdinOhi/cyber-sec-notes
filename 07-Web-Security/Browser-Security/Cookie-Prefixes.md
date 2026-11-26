---
title: Cookie Prefixes
aliases:
  - __Secure- and __Host- Prefixes
  - Cookie Name Prefixes
tags:
  - web-security
  - browser-security
  - cookies
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Cookie Prefixes

> [!info]+ Key idea
>
> Cookie prefixes are reserved name patterns that make the browser reject a cookie unless specific attributes are present. The `__Secure-` prefix requires HTTPS and `Secure`. The `__Host-` prefix also requires `Path=/` and forbids `Domain`.

## 1. Introduction and Fundamentals

Cookie attributes are instructions from the server, but a weaker subdomain can sometimes set cookies that affect the main application. Prefixes address this by making the name itself carry requirements. If a cookie name begins with `__Secure-`, the browser checks the attributes before storing it. If the checks fail, the cookie is rejected. An attacker who controls a sibling subdomain cannot bypass the requirements by setting a broad cookie, because the name is reserved and the requirements are enforced by the browser.

Two widely deployed prefixes are covered here. `__Secure-` requires the `Secure` attribute and a secure origin. `__Host-` requires `Secure`, a secure origin, `Path=/`, and no `Domain` attribute. The second is stronger because it forces a host-only cookie with a site-wide path. Newer specifications also define `__Http-` and `__Host-Http-`, which add an `HttpOnly` requirement so the cookie can only be set by a server through `Set-Cookie`. Check current browser support before relying on those newer prefixes.

The mechanism was designed to stop cookie tossing and session fixation through subdomains. In a cookie tossing attack, an attacker on a sibling subdomain sets a cookie at a parent domain with the same name as the application's session cookie. The browser sends both. The server may use the wrong one. With `__Host-`, a domain cookie with that name is rejected, so the attack fails.

> [!important]+ Prefixes are enforced by the browser
>
> A prefix is not a naming convention. The browser actively validates the attributes. A cookie named `__Host-session` without `Secure` is simply not stored.

Support is broad in modern browsers. Older browsers that do not implement prefixes treat the names as ordinary cookies, which is why prefixes are an additional control rather than a replacement for correct attributes.

## 2. Technical Internals

### 2.1 The Rules in Detail

For `__Secure-`, the browser requires that the cookie be set from a secure origin, usually HTTPS, and that the `Secure` attribute be present. Localhost is often treated as a secure context for development.

For `__Host-`, the browser requires all of the following: the cookie is set from a secure origin; the `Secure` attribute is present; the `Path` attribute is `/`; and no `Domain` attribute is present. If any rule fails, the cookie is rejected.

The rules apply to setting, not only to sending. A server that emits an invalid prefixed cookie sees it never appear in later requests. The failure is silent from the server's perspective unless the team inspects the browser's storage.

### 2.2 Why Path and Domain Rules Matter

Requiring `Path=/` prevents an attacker from setting a more specific cookie that shadows the real one through path precedence. Requiring no `Domain` prevents a domain-scoped cookie from being shared with sibling subdomains. Together these rules pin the cookie to exactly one host and all paths on it.

```mermaid
flowchart TD
  SET["Server sends Set-Cookie with a prefix"] --> NAME{"Name begins with __Host-?"}
  NAME -->|"No"| SECURE{"Begins with __Secure-?"}
  SECURE -->|"No"| NORMAL["Store with normal rules"]
  SECURE -->|"Yes"| SCHECK["Require Secure and secure origin"]
  NAME -->|"Yes"| HCHECK["Require Secure, secure origin, Path=/, no Domain"]
  SCHECK --> VALID{"Rules satisfied?"}
  HCHECK --> VALID
  VALID -->|"Yes"| STORE["Store cookie"]
  VALID -->|"No"| REJECT["Reject cookie"]
```

The diagram shows the validation flow. The browser identifies the prefix and applies the matching rule set. A failure results in rejection, not a warning to the user.

### 2.3 Correct and Incorrect Examples

A valid host-prefixed cookie:

```http
Set-Cookie: __Host-session=abc123; Path=/; Secure; HttpOnly; SameSite=Lax
```

An invalid host-prefixed cookie:

```http
Set-Cookie: __Host-session=abc123; Path=/app; Domain=example.com; Secure
```

The invalid example is rejected because it has a `Domain` attribute and a path other than `/`. A secure-prefixed cookie that omits `Secure` is also rejected.

## 3. Security Analysis

The threat is an attacker who can set cookies for a sibling domain or a shared parent domain. This can happen through a subdomain takeover, a vulnerable application on a subdomain, or a domain that hosts user-controlled content. Without prefixes, that attacker can set a cookie with the same name as the application's session cookie. Because the browser orders cookies by path and creation time, the injected value may be sent first.

Prefixes remove the attack by restricting the space of valid cookies. A prefixed session cookie must be host-only. An attacker on a different host cannot set a cookie with that name and the required attributes for the application host, because the browser attributes a cookie to the host that set it. Cookie tossing fails.

The prerequisites are a fully HTTPS estate and a session cookie that does not need to be shared across subdomains. Applications with a dedicated single sign-on host may need a domain cookie for that host, in which case `__Host-` cannot be used for the shared cookie. Use `__Secure-` for a cookie that must cross subdomains but still needs HTTPS enforcement.

Prefixes do not fix other cookie problems. They do not add `HttpOnly` or `SameSite`. A prefixed cookie without those attributes is still readable by script and sent cross-site. They also do not protect against an attacker who controls the application host itself.

Detection of a prefix problem is straightforward: the cookie never appears. Inspect the response header and the browser cookie store. A missing cookie with a valid-looking header usually means a rule was violated.

## 4. Practical Implementation

### 4.1 Express Configuration

```javascript
const express = require('express');
const session = require('express-session');

app.use(session({
  secret: process.env.SESSION_SECRET,
  name: '__Host-session',
  cookie: {
    secure: true,
    httpOnly: true,
    sameSite: 'lax',
    path: '/',
    maxAge: 3600000
  },
  resave: false,
  saveUninitialized: false
}));
```

Purpose: configure a session cookie that satisfies all `__Host-` requirements. The name carries the prefix, and the cookie options include `Secure`, `path: '/'`, and no `domain`. Dependencies: Express, express-session, and HTTPS. Expected result: the browser stores the cookie. Verification: inspect the cookie store. Common error: adding a `domain` option, which causes the browser to reject the cookie.

### 4.2 Flask Configuration

```python
app.config.update(
    SESSION_COOKIE_NAME='__Host-session',
    SESSION_COOKIE_SECURE=True,
    SESSION_COOKIE_HTTPONLY=True,
    SESSION_COOKIE_SAMESITE='Lax',
    SESSION_COOKIE_PATH='/'
)
```

Purpose: apply the same rules in Flask. Flask does not set a domain by default, which satisfies the `__Host-` requirement. Dependencies: Flask and HTTPS. Expected result: the cookie is stored. Verification: inspect headers. Common error: setting `SESSION_COOKIE_DOMAIN`, which invalidates the prefix.

### 4.3 Demonstrating Rejection in a Lab

Serve a page from a local HTTPS test host that sets three cookies: a valid `__Host-` cookie, a `__Host-` cookie with `Path=/app`, and a `__Secure-` cookie without `Secure`. Inspect the browser cookie store. Only the first should be present. All names and hosts are local lab values. No external system is contacted. This observation confirms browser-side enforcement.

### 4.4 Inspecting Prefixes with curl

```bash
curl -sSk -D - -o /dev/null https://127.0.0.1:8443/login | Select-String 'Set-Cookie'
```

Purpose: inspect the header on a local HTTPS server. The `-k` flag allows a self-signed lab certificate and must never be used against a real site. Expected output: the `Set-Cookie` header. Verification: confirm the name and attributes match the prefix rules. Common error: using plain HTTP, which prevents a prefixed cookie from being stored.

## 5. Advanced Topics

### 5.1 Migration Strategy

Migrating from a plain session cookie to a prefixed one changes the cookie name. The server must set the new cookie and accept it on subsequent requests. A common approach is to set both names during a transition, with the new one taking precedence, and then remove the old one after a release cycle. During the transition the old cookie remains vulnerable, so keep the window short.

Existing sessions may break if the name changes without a migration path. A server that accepts either name avoids logging users out. Document the transition and verify it in staging.

### 5.2 Deployment Across Architectures

A single-host application can adopt `__Host-` directly. A multi-subdomain application that shares a session must use `__Secure-` for the shared cookie because `__Host-` forbids `Domain`. Application-specific session cookies on each host can still use `__Host-`.

An application behind a content delivery network must ensure the prefixed cookie is set by the public host. A cookie set by an internal host will be host-only for that internal name and will not be sent to the public host.

### 5.3 Detection and Monitoring

Monitor for `Set-Cookie` headers whose names begin with a reserved prefix but whose attributes violate the rules. These are configuration errors. Alert on them because they indicate that a security control is silently absent. A build-time test that inspects headers catches most cases.

### 5.4 Worked Example: Stopping a Tossing Attempt

An application at `app.example.test` uses a session cookie named `session` with `Domain=example.test`. A separate marketing host at `promo.example.test` is compromised. An attacker there sets `session=attacker-value; Domain=example.test; Path=/`. The browser sends both cookies to `app.example.test`. The server reads the first one and may treat the attacker value as the session.

After migration, the application uses `__Host-session` with no `Domain`. The attacker cannot set a cookie with that name for `app.example.test` from `promo.example.test`, because a prefixed cookie set on the attacker host would be host-only for that host. The tossing attempt has no effect. The migration also required the application to stop sharing the session across subdomains, which was acceptable because each application has its own session.

### 5.5 Limitations

Older browsers ignore prefixes. The application must still set correct attributes. Prefixes also do not help when a top-level domain is shared with an untrusted party, because the rules still depend on the setting host. Use separate registrable domains for strongly separated trust zones.

### 5.6 Detailed Walkthrough of a Subdomain Attack and Its Prevention

Set the scene with a local lab. A main application runs at `app.lab.test`. A separate service runs at `demo.lab.test` and allows users to host content. The main application uses a session cookie named `session` with `Domain=lab.test`. Because the cookie is domain-scoped, the browser sends it to both hosts.

An attacker who controls content on `demo.lab.test` can set a cookie named `session` with `Domain=lab.test; Path=/`. The browser accepts it because the setting host is within the domain. Now both cookies match requests to `app.lab.test`. The browser orders them by path and age. If the attacker's cookie is sent first, a server that reads the first value sees the attacker's value.

The migration changes the session cookie name to `__Host-session` with no `Domain` and `Path=/`. The browser now stores it as host-only for `app.lab.test`. When the attacker sets a cookie with the same name from `demo.lab.test`, the browser rejects it if it carries a `Domain` attribute, and if it does not carry one it becomes host-only for `demo.lab.test` and never reaches the main application. The attack is neutralized by browser rules rather than by application parsing.

The lab exercise also shows a limitation. If the attacker can run script on `app.lab.test` itself through an XSS flaw, the prefix does nothing, because the cookie is set by the correct host. Prefixes address subdomain trust, not injection into the application.

### 5.7 Detailed Migration Steps

A migration from a plain cookie to a prefixed one needs care. First, define the new cookie with the required attributes and set it alongside the old one on login. Second, change the server to accept either name, preferring the prefixed one. Third, monitor how many requests still carry the old name. Fourth, stop setting the old cookie once that count approaches zero. Fifth, stop accepting the old name after a defined window.

During the transition, attack surface is unchanged because the old cookie still exists. Keep the window short and track it as a security task rather than a routine cleanup. Document the reason for the name change so future engineers do not revert it.

### 5.8 Prefixes in a Multi-Domain Identity Architecture

An identity provider at `login.example.net` serves several applications at `example.com`. The login session cannot be host-only for one application because all applications need it, so it uses `__Secure-sso` with `Domain=example.net`. Each application has its own `__Host-session` cookie scoped to its host. The identity cookie crosses subdomains under the identity domain; the application cookies do not cross at all.

This separation limits the impact of a compromise. A vulnerable subdomain under `example.com` receives only its own application cookie, not the identity cookie. The identity domain hosts no user content, so its broader cookie scope is acceptable.

### 5.9 Operational Verification

After deploying a prefix, verify three things in order. First, confirm the response header names the cookie with the prefix and carries `Secure`. Second, confirm the browser store contains the cookie. Third, confirm the server receives it on later requests. A failure at any step points to a specific cause: a header problem, a rule violation, or a scope mismatch.

Add a check to the test suite that performs a login and asserts that the prefixed cookie exists. This catches a framework upgrade that begins adding a `Domain` attribute or dropping `Path=/`. Prefix violations are silent, so an automated assertion is the reliable way to detect them.

### 5.10 Combining Prefixes With Other Controls

A prefix is one layer. The session cookie should also be `HttpOnly` so injected script cannot read it, `SameSite` to limit cross-site sending, and short-lived to bound the theft window. The server should validate the session on every request and rotate it on login. None of these controls replaces the others. A prefixed cookie without `HttpOnly` is still readable by script on the correct host; a prefixed cookie without `SameSite` is still sent on cross-site requests.

### 5.11 Summary of Prefix Rules

A prefix makes the name carry requirements that the browser enforces. `__Secure-` requires a secure origin and `Secure`. `__Host-` requires those plus `Path=/` and no `Domain`. Both reject invalid cookies silently, so verification matters. They stop subdomain-based cookie tossing for host-only session cookies and do not replace `HttpOnly`, `SameSite`, or lifetime controls. Adopt them with a migration plan and an automated check that the cookie still appears after login.

### 5.12 Compatibility Fallback

Older browsers that do not implement prefixes store the cookie with ordinary rules. The attributes still apply, so `Secure`, `HttpOnly`, and scope are enforced independently. This means the prefix is an additional layer, not a single point of failure. Verify the attributes even on browsers that support prefixes, because a future framework change could weaken them without changing the name.

### 5.13 Final Checklist

Confirm the name uses the correct prefix for the scope requirement. Confirm `Secure` is present. Confirm `HttpOnly` is present for session cookies. Confirm `Path=/` and no `Domain` for `__Host-`. Confirm the cookie appears after login in an automated test. Confirm the migration removed the old unprefixed name. Each item is quick to check and catches a silent failure.

### 5.14 Detailed Comparison of the Two Prefixes

`__Secure-` is the lighter control. It requires a secure origin and `Secure`, but it permits a `Domain` attribute and any path. It is appropriate for a cookie that must be shared across subdomains of a tightly controlled parent. `__Host-` is the stronger control. It forbids `Domain`, requires `Path=/`, and pins the cookie to one host. It is appropriate for a session cookie that should never leave its host.

Choosing the wrong prefix is a design error. A shared single sign-on cookie cannot use `__Host-` because it must cross subdomains. A per-application session cookie should use `__Host-` because there is no reason to share it. Document the choice in the cookie inventory.

### 5.15 Final Validation Sequence

After a prefix migration, request a login page and assert that the response sets the prefixed cookie with the required attributes. Confirm the cookie appears in the browser store. Perform a request and confirm the server receives it. Attempt to set a conflicting cookie from a sibling local host and confirm it does not affect the session. These four checks cover the main failure modes.

### 5.16 Final Design Note

A prefix is a small change to a cookie name with a large security effect. It converts a server instruction into a browser-enforced rule. Use `__Host-` for per-host session cookies and `__Secure-` for cookies that must cross a controlled parent domain. Combine with the rest of the cookie baseline and verify the cookie still appears after login. This closes the subdomain tossing path with almost no runtime cost.

## 6. Common Mistakes and Misconceptions

Using `__Host-` with a `Domain` attribute means the cookie is never stored.

Using `__Host-` with a path other than `/` has the same result.

Forgetting `Secure` invalidates both prefixes.

Assuming prefixes add HttpOnly or SameSite is wrong. Set those attributes separately.

Changing the cookie name without a migration plan logs users out.

## 7. Summary

Cookie prefixes turn reserved name patterns into browser-enforced requirements. `__Secure-` requires HTTPS and `Secure`. `__Host-` additionally requires `Path=/` and no `Domain`. They stop cookie tossing and subdomain shadowing for host-only session cookies. They do not replace other attributes and need a migration plan. The next note covers third-party cookies and their changing browser landscape.

## References

- [draft-ietf-httpbis-rfc6265bis: cookie prefixes](https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/) — IETF HTTP Working Group. Accessed 2026-11-26.
- [Set-Cookie: cookie name prefixes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie#cookie_prefixes) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [CHIPS (Cookies Having Independent Partitioned State)](https://github.com/privacycg/CHIPS) — Privacy Community Group. Accessed 2026-11-26.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265) — IETF. 2011. Accessed 2026-11-26.
