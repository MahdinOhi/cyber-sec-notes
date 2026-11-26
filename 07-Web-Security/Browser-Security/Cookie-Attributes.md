---
title: Cookie Attributes
aliases:
  - Set-Cookie Attributes
  - Secure Cookie Attributes
tags:
  - web-security
  - browser-security
  - cookies
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Cookie Attributes

> [!info]+ Key idea
>
> Cookie attributes control lifetime, scope, transport, script access, and cross-site sending. A secure baseline uses `Secure`, `HttpOnly`, `SameSite`, a narrow domain, and a bounded lifetime on every session cookie.

## 1. Introduction and Fundamentals

The `Set-Cookie` response header carries a name, a value, and a set of attributes. The attributes are instructions to the browser about how to store and send the cookie. They are not sent back to the server. Getting them right is one of the highest-value security configuration tasks in web development.

A minimal cookie looks like `Set-Cookie: theme=dark`. The browser stores it as a session cookie for the current host and current path. That default is often unsafe for a session identifier because it allows JavaScript access, permits HTTP transport, and sends the cookie on cross-site requests.

The full set of widely used attributes is: `Expires`, `Max-Age`, `Domain`, `Path`, `Secure`, `HttpOnly`, `SameSite`, `Partitioned`, and `Priority`. Prefixes such as `__Host-` and `__Secure-` are not attributes but name patterns that imply requirements, described in `[[Cookie-Prefixes]]`.

Each attribute answers a question. `Expires` and `Max-Age` answer how long the cookie lives. `Domain` and `Path` answer where it is sent, covered in `[[Cookie-Scope]]`. `Secure` answers whether HTTPS is required. `HttpOnly` answers whether JavaScript may read it. `SameSite` answers whether cross-site requests may carry it. `Partitioned` answers whether it is isolated per top-level site, covered in `[[Partitioned-Cookies]]`.

> [!important]+ Baseline for a session cookie
>
> Set `Secure`, `HttpOnly`, `SameSite=Lax` or `Strict`, a host-only domain, `Path=/`, and a bounded lifetime. Add a `__Host-` prefix where browser support allows it.

## 2. Technical Internals

### 2.1 Lifetime Attributes

`Expires` takes an HTTP date. `Max-Age` takes a number of seconds and takes precedence when both are present. A negative or zero value deletes the cookie. A session cookie has neither attribute and is removed when the browser session ends.

A long-lived session cookie increases the window in which a stolen value can be used. A short lifetime limits that window but harms usability. Applications often pair a short-lived access token with a refresh mechanism. Token lifetime is covered in `[[Session-Lifecycle]]`.

### 2.2 Transport and Script Access

The `Secure` attribute tells the browser to send the cookie only over HTTPS. It does not encrypt the cookie in storage; it prevents transmission over plain HTTP. A site should also redirect HTTP to HTTPS and use HSTS, described in `[[Strict-Transport-Security]]`.

The `HttpOnly` attribute prevents JavaScript from reading the cookie through `document.cookie`. It does not prevent the browser from sending it. This is the single most effective control against token theft by cross-site scripting, because injected script cannot read the value. It does not stop cross-site request forgery, because the browser still attaches the cookie automatically.

### 2.3 SameSite Values

`SameSite` has three values. `Strict` never sends the cookie on cross-site requests, including links from other sites, which can break single sign-on returns. `Lax` sends it on top-level safe navigations such as following a link, but not on cross-site POSTs or subresource requests. `None` sends it everywhere and requires `Secure`.

Browsers apply a default of `Lax` when the attribute is absent in most modern implementations, but relying on a default is fragile. Set it explicitly. The cross-site request forgery implications are examined in `[[SameSite-Cookies-CSRF]]`.

### 2.4 The Full Attribute Set in Practice

```http
Set-Cookie: __Host-session=VALUE; Path=/; Secure; HttpOnly; SameSite=Lax; Max-Age=3600
```

Purpose: define a session cookie with all recommended controls. The `__Host-` prefix requires `Secure`, `Path=/`, no `Domain`, and a secure origin. The other attributes bound lifetime and script access. Dependencies: HTTPS and a browser that supports cookie prefixes. Verification: inspect the cookie in developer tools and confirm the prefix and attributes are present.

```mermaid
flowchart TD
  RESP["Server sends Set-Cookie"] --> PARSE["Browser parses attributes"]
  PARSE --> STORE["Browser stores cookie with metadata"]
  STORE --> REQ["Later request to matching host"]
  REQ --> CHECKS{"Secure and SameSite checks pass?"}
  CHECKS -->|"No"| OMIT["Cookie not sent"]
  CHECKS -->|"Yes"| ATTACH["Cookie attached to request"]
```

The diagram shows that attributes are parsed once and enforced on every later request. The browser re-evaluates the rules at send time.

### 2.5 Priority and Partitioned Attributes

`Priority` hints to the browser which cookies to evict first under pressure, with values `Low`, `Medium`, and `High`. It is not a security control. `Partitioned` enables CHIPS, which isolates the cookie per top-level site, described in `[[Partitioned-Cookies]]`.

## 3. Security Analysis

Missing `Secure` allows a cookie to travel over HTTP, where a network observer can read it. Missing `HttpOnly` lets injected script read a session token and send it away. Missing `SameSite` allows cross-site requests to carry the cookie, enabling cross-site request forgery. Each attribute removes a distinct attack path, so they must all be present.

Overly long lifetime increases exposure. A token that lives for a year can be used for a year after theft. Short lifetimes with refresh reduce that exposure. A session cookie should also be invalidated server-side on logout, because deleting a client cookie does not guarantee the session is gone.

The prerequisite for `Secure` is a fully HTTPS site. Mixed content or a redirect from HTTP can cause the cookie to be omitted, breaking login. Teams sometimes remove `Secure` to fix this, which is the wrong direction. Fix the transport instead.

`SameSite=Strict` can break legitimate cross-site navigation into an authenticated page. `Lax` is a practical default. `None` should be reserved for cookies needed in third-party contexts and must be paired with `Secure` and, increasingly, `Partitioned`.

Cookie attributes do not protect against server-side flaws. An application that accepts a session identifier from a URL parameter or a header defeats the design. Server-side session validation remains necessary.

## 4. Practical Implementation

### 4.1 Reading Attributes with curl

```bash
curl -sS -D - -o /dev/null http://127.0.0.1:8000/login | Select-String 'Set-Cookie'
```

Purpose: inspect the attributes on a local login response. Dependencies: PowerShell, curl, and a local server. Expected output: a `Set-Cookie` header. Verification: check for `Secure`, `HttpOnly`, `SameSite`, and `Max-Age`. Common error: inspecting a response after a redirect that sets a different cookie.

### 4.2 Flask Configuration

```python
from flask import Flask

app = Flask(__name__)
app.config.update(
    SESSION_COOKIE_HTTPONLY=True,
    SESSION_COOKIE_SECURE=True,
    SESSION_COOKIE_SAMESITE='Lax',
    SESSION_COOKIE_NAME='__Host-session',
    PERMANENT_SESSION_LIFETIME=3600
)

@app.route('/login')
def login():
    session['user'] = 'lab-user'
    return 'ok'
```

Purpose: configure Flask's session cookie with safe attributes. `SESSION_COOKIE_HTTPONLY` and `SECURE` set the corresponding flags. `SESSION_COOKIE_SAMESITE` sets the cross-site rule. The `__Host-` name requires a secure origin, `Path=/`, and no domain. Dependencies: Flask. Expected result: a `Set-Cookie` header with these attributes. Verification: inspect with curl over HTTPS. Common error: using the `__Host-` name on plain HTTP; the browser rejects it.

### 4.3 Express Configuration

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
    maxAge: 3600000,
    path: '/'
  },
  resave: false,
  saveUninitialized: false
}));
```

Purpose: configure an Express session middleware with safe cookie attributes. The `cookie` object is passed to the underlying cookie library. `resave` and `saveUninitialized` reduce unnecessary writes. Dependencies: `express` and `express-session`. Expected result: safe session cookies. Verification: inspect headers. Common error: placing `secure`, `httpOnly`, or `sameSite` at the top level of the session options instead of inside `cookie`.

### 4.4 Verifying HttpOnly in Developer Tools

Open the Application tab of browser developer tools and inspect the cookie table. An HttpOnly cookie shows a checkmark in the HttpOnly column. In the console, `document.cookie` does not include it. This is a local observation confirming the attribute. No external system is involved.

## 5. Advanced Topics

### 5.1 Attribute Baselines by Cookie Purpose

Session cookies use the full baseline. CSRF tokens carried in a cookie may need `SameSite=Lax` and `HttpOnly` if the server reads them, or readable cookies if the client must attach the token to a header, in which case `HttpOnly` is intentionally omitted and the risk is documented. Tracking cookies in third-party frames need `SameSite=None; Secure; Partitioned`.

Preference cookies such as a theme choice can be non-HttpOnly if JavaScript must read them, but should still be `Secure` and given a bounded lifetime. Never place sensitive data in a cookie value, because the browser sends it on every matching request and it is visible in logs and developer tools.

### 5.2 Detecting Attribute Regressions

Add automated checks that parse every `Set-Cookie` header in a test suite and assert the required attributes for session cookies. A regression that drops `HttpOnly` is then caught before release. In production, monitor for cookies whose names match session patterns but lack the expected attributes.

### 5.3 Worked Example: Fixing a Login Cookie

A local application sets `Set-Cookie: sid=abc; Path=/`. The security review finds that the cookie is sent over HTTP, readable by script, and attached to cross-site requests. The team changes it to `Set-Cookie: __Host-sid=abc; Path=/; Secure; HttpOnly; SameSite=Lax; Max-Age=7200`. They also fix the login form to submit over HTTPS and add HSTS. In the lab they confirm that an injected script cannot read the cookie and that a cross-site POST does not carry it. A same-site navigation still carries it, so normal login works.

### 5.4 Interaction with Prefixes

Prefixes encode attribute requirements in the name. `__Secure-` requires `Secure` and a secure origin. `__Host-` additionally requires `Path=/` and no `Domain`. Using both the prefix and the attributes is redundant but harmless, and it protects against a server configuration that later drops an attribute. Prefixes are described in `[[Cookie-Prefixes]]`.

### 5.5 Governance

Maintain a cookie inventory with name, purpose, scope, attributes, and owner. Review it quarterly. Remove cookies no longer used. Require review for any new `SameSite=None` cookie, because it expands cross-site exposure.

### 5.6 Detailed Attribute Audit Procedure

An attribute audit begins by collecting every `Set-Cookie` header from a representative crawl of the application. Use browser developer tools, a local proxy, or a scripted request sequence in a lab. Normalize each header into a record with name, domain, path, secure, httpOnly, sameSite, and lifetime fields.

Compare each record against the expected baseline for its cookie purpose. Session cookies must have `Secure`, `HttpOnly`, an explicit `SameSite`, and a bounded lifetime. Cookies that JavaScript must read are the documented exception to `HttpOnly`. Third-party cookies must have `SameSite=None; Secure` and should be partitioned. Any deviation is either a bug or a decision that needs a written justification.

Pay particular attention to cookies set by redirects and error paths. A login flow often sets a cookie on a successful response but forgets to set attributes on a redirect response. Error pages generated by a proxy may set cookies with defaults. These paths are easy to miss in a normal functional test.

Record the audit results in a table and track remediation. Re-run the audit after every release that changes authentication or adds a subdomain.

### 5.7 Detailed Walkthrough of a SameSite Decision

A team must choose a SameSite value for a session cookie. They evaluate their flows. Users follow links from email and search engines into the application. A payment provider redirects back with a POST containing a form. A single sign-on provider redirects back with a GET carrying a code. An embedded widget loads in a third-party frame.

For the session cookie, `Strict` would break the link from email and the payment return. `Lax` allows the GET returns and top-level links but not the payment POST. The team handles the payment POST with a separate, short-lived cookie set specifically for that flow, scoped to the callback path and carrying its own CSRF token. `Lax` is chosen for the main session.

The single sign-on cookie is separate and uses `SameSite=None; Secure; Partitioned` because it must work in a cross-site context. The embedded widget receives its own cookie, also partitioned, so it is isolated per top-level site. The decision is documented with each flow that drove it.

This example shows that SameSite is not a single global choice. Different cookies in the same application may need different values, and the safest design separates flows rather than weakening one cookie for all of them.

### 5.8 Governance and Expiry

Maintain a cookie inventory with name, purpose, attributes, scope, owner, and expiry date. Review quarterly. Remove cookies whose purpose has ended. Require security review for any new cookie with `SameSite=None` or a lifetime longer than the session standard. These rules prevent the slow accumulation of unsafe cookies.

### 5.9 Detailed Attribute Reference by Scenario

Different scenarios call for different attribute sets. A login session uses `__Host-session` with `Secure`, `HttpOnly`, `SameSite=Lax`, `Path=/`, and a bounded `Max-Age`. A CSRF token cookie that the client must read to place in a header is intentionally not HttpOnly, but it is `Secure`, `SameSite=Strict` where possible, and documented. A remember-me token uses a long lifetime only when the threat model accepts a persistent credential, and it is rotated on use.

A third-party widget session uses `SameSite=None; Secure; Partitioned` and carries no sensitive data. A preference cookie may be readable by script, but it holds only harmless values such as a theme choice. An error-message cookie, if one exists, should be short-lived and `HttpOnly`, and should never hold attacker-controlled content that is later rendered as markup.

For every cookie, write down the reason for each attribute that deviates from the baseline. This makes review possible and prevents an unsafe value from spreading by copy and paste.

### 5.10 Testing Attribute Behavior in a Lab

Create a local HTTPS server and set four cookies: one complete baseline cookie, one without `HttpOnly`, one with `SameSite=Strict`, and one with `SameSite=None` but no `Secure`. Inspect the browser store. The first should be present and hidden from `document.cookie`. The second appears in `document.cookie`. The third is withheld on a cross-site navigation from another local host. The fourth is rejected. These observations confirm that the attributes are enforced by the browser rather than by the server.

### 5.11 Summary of the Baseline

The recommended baseline for a session cookie is a host-only name with `__Host-`, `Secure`, `HttpOnly`, `SameSite=Lax`, `Path=/`, and a bounded lifetime. Every attribute removes a specific attack path. The prefix enforces scope and transport, `HttpOnly` blocks script access, `SameSite` limits cross-site sending, and the lifetime bounds exposure after theft. Deviations should be rare, documented, and reviewed. A cookie inventory that records these values makes review practical.

### 5.12 Testing Matrix in Detail

Build a table with columns for cookie name, Secure, HttpOnly, SameSite, Domain, Path, lifetime, and purpose. Fill it from the actual response headers of a test login. Compare each row with the baseline. A row missing `HttpOnly` for a session cookie is a finding. A row with `SameSite=None` needs a documented cross-site reason. A row with a lifetime longer than the session standard needs approval.

Repeat the table after each release that touches authentication. This simple artifact is more effective than an informal review because it makes deviations visible at a glance.

### 5.13 Detailed Example of a Cross-Site Cookie Decision

An application embeds a widget from a payment provider in an iframe. The widget needs a session cookie. The team evaluates three designs. A domain cookie on the application host would be sent to the widget host only if the cookie were set for a shared parent, which would expose it to sibling subdomains. A `SameSite=None` cookie set by the widget is workable but must be `Secure` and should be `Partitioned` to avoid cross-site tracking. A top-level redirect to the provider makes the cookie first-party during checkout but adds a navigation.

They choose the partitioned cookie for routine widget sessions and the redirect for the final authorization step. Each cookie is documented with its purpose and attributes. A lab test confirms the widget works on two different top-level sites with different sessions.

### 5.14 Final Review Sequence

Read every `Set-Cookie` header from a fresh login. Check the name for a prefix. Check `Secure`, `HttpOnly`, `SameSite`, `Path`, `Domain`, and lifetime. Compare with the baseline for that cookie's purpose. Confirm the values in browser storage and confirm `document.cookie` behavior. Record any deviation with its justification. Repeat after any release that changes authentication. This sequence is short enough to apply consistently.

## 6. Common Mistakes and Misconceptions

Relying on browser defaults for SameSite is fragile. Set it explicitly.

Assuming HttpOnly prevents cross-site request forgery is wrong. The browser still sends the cookie.

Removing `Secure` to fix a mixed-content login is the wrong fix. Repair the transport.

Using `Path` as a security boundary is ineffective. Treat it as routing only.

Setting an extremely long lifetime increases the value of a stolen token.

## 7. Summary

Cookie attributes control lifetime, scope, transport, script access, and cross-site sending. Every session cookie should carry `Secure`, `HttpOnly`, an explicit `SameSite`, a narrow domain, and a bounded lifetime. Prefixes add browser-enforced requirements. Missing attributes open distinct attack paths, so review them as a set and automate checks. The next note explains cookie prefixes in detail.

## References

- [RFC 6265: HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265) — IETF. 2011. Accessed 2026-11-26.
- [Set-Cookie header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [SameSite cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie#samesitesamesite-value) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Flask session configuration](https://flask.palletsprojects.com/en/stable/config/#SESSION_COOKIE_SECURE) — Flask contributors. Accessed 2026-11-26.
- [express-session options](https://github.com/expressjs/session#options) — Express contributors. Accessed 2026-11-26.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
