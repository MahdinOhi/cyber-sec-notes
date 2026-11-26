---
title: Secure Token Storage
aliases:
  - Token Storage in the Browser
tags:
  - web-security
  - browser-security
  - tokens
  - authentication
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Secure Token Storage

> [!info]+ Key idea
>
> The safest place for a browser-held session credential is an HttpOnly, Secure, SameSite cookie set by the server. Local Storage, Session Storage, and IndexedDB are readable by any script on the origin and should not hold tokens.

## 1. Introduction and Fundamentals

After a user signs in, the application needs a credential it can present on later requests. Where that credential lives in the browser is a security decision with two competing risks. If it is stored where JavaScript can read it, cross-site scripting can steal it. If it is stored where the browser sends it automatically, cross-site request forgery can use it.

Cookies with `HttpOnly` remove the first risk: script cannot read the value. They retain the second risk: the browser attaches the cookie to matching requests. SameSite, origin checks, and CSRF tokens address that side. The combination is the standard choice for session identifiers.

Local Storage, Session Storage, and IndexedDB remove the automatic transmission risk because their values are not attached to requests. But they are fully readable by any script on the origin, so cross-site scripting becomes a direct token theft path. This trade-off is why major guidance recommends against storing tokens there.

A third option keeps tokens only in memory, in a JavaScript variable. This limits exposure to the lifetime of the page and to script execution, but it breaks on reload and does not survive a new tab. Applications using this pattern pair it with a refresh mechanism and often a backend for frontend.

> [!important]+ The core rule
>
> If a credential can be read by JavaScript, a cross-site scripting flaw can steal it. Prefer credentials that JavaScript never sees. Handle CSRF separately with SameSite, tokens, and origin checks.

## 2. Technical Internals

### 2.1 Options Compared

| Location | Readable by script | Sent automatically | Survives reload | Main risk |
|---|---|---|---|---|
| HttpOnly cookie | No | Yes | Yes | CSRF if defenses missing |
| Local Storage | Yes | No | Yes | Token theft via XSS |
| Session Storage | Yes | No | No, per tab | Token theft via XSS |
| IndexedDB | Yes | No | Yes | Token theft via XSS |
| Memory only | Yes, while page lives | No | No | XSS and loss on reload |

The table makes the trade-off visible. No browser-side location is risk free. Cookie-based sessions plus CSRF defenses are the most mature combination.

### 2.2 The Cookie-Based Flow

```mermaid
flowchart TD
  LOGIN["User submits credentials"] --> SERVER["Server validates and creates session"]
  SERVER --> SET["Server sets HttpOnly Secure cookie"]
  SET --> REQ["Later request carries cookie automatically"]
  REQ --> CSRF["Server checks SameSite, origin, and CSRF token"]
  CSRF --> OK["Authorized response"]
```

The diagram shows the flow. The server issues a cookie that script cannot read. On later requests the browser attaches it. The server still performs CSRF checks before acting.

### 2.3 Memory-Only Access Tokens

A single-page application may keep an access token in a module-scoped variable and send it in an `Authorization` header. The token disappears on reload. A refresh token, if used, must be stored somewhere; placing it in an HttpOnly cookie at a dedicated path is a common design. The refresh endpoint checks CSRF because the browser sends the cookie automatically.

### 2.4 Backend for Frontend

A backend for frontend (a server-side component that sits between the browser and downstream APIs) holds tokens on the server. The browser has only a first-party session cookie. This removes tokens from the browser entirely and centralizes validation. It adds server complexity but gives the strongest posture for browser-held credentials.

## 3. Security Analysis

Cross-site scripting is the dominant threat to token storage. An injected script that can read Local Storage can send the token to an attacker, who can then call the API from anywhere. HttpOnly cookies block that read. Even a strict CSP may not prevent DOM-based injection inside an approved script, which is why Trusted Types in `[[Trusted-Types-CSP]]` matter.

Cross-site request forgery is the threat that cookies introduce. SameSite limits cross-site sending. For state-changing requests, servers should also require a CSRF token or an origin check, described in `[[Browser-CSRF-Defenses]]`. Relying on SameSite alone is not enough for all flows.

Token lifetime affects exposure. A short-lived access token limits the window after theft. Rotation, described in `[[Token-Revocation-and-Rotation]]`, detects reuse of a stolen refresh token. Server-side revocation allows an administrator to end a session.

Other storage types have distinct issues. IndexedDB and Local Storage persist on disk and may be readable by someone with device access. Session Storage is per tab but still script-readable. A token in memory is lost on reload, which may push developers to persist it in an unsafe place.

Detection of poor storage includes inspecting browser storage in a test account, scanning code for token writes to storage APIs, and checking that session cookies carry `HttpOnly`. A security review should identify where every credential lives.

## 4. Practical Implementation

### 4.1 A Safe Session Cookie

```http
Set-Cookie: __Host-session=s%3Aabc123; Path=/; Secure; HttpOnly; SameSite=Lax; Max-Age=3600
```

Purpose: set a session credential that script cannot read and that is limited to HTTPS and safe cross-site contexts. The `__Host-` prefix enforces host-only scope. Verification: confirm `document.cookie` does not include it. Common error: using `SameSite=None` without a genuine cross-site requirement.

### 4.2 A Vulnerable Token Pattern

```javascript
localStorage.setItem('access_token', token);
fetch('/api/data', {
  headers: { Authorization: 'Bearer ' + localStorage.getItem('access_token') }
});
```

Vulnerable because any script on the origin can read the token. Secure alternative:

```javascript
fetch('/api/data', { credentials: 'same-origin' });
```

The secure version relies on an `HttpOnly` cookie and requires the server to perform CSRF checks. Verification: confirm no token appears in storage and that a cross-site request is rejected.

### 4.3 Flask Session Configuration

```python
app.config.update(
    SESSION_COOKIE_NAME='__Host-session',
    SESSION_COOKIE_HTTPONLY=True,
    SESSION_COOKIE_SECURE=True,
    SESSION_COOKIE_SAMESITE='Lax',
    SESSION_COOKIE_PATH='/',
    PERMANENT_SESSION_LIFETIME=3600
)
```

Purpose: configure the session cookie to hold only a server-side session identifier. The actual session data stays on the server. Dependencies: Flask and HTTPS. Expected result: the cookie contains an opaque identifier, not user data. Verification: decode the cookie value in a lab and confirm it is not meaningful to an attacker. Common error: putting sensitive claims in the cookie itself.

### 4.4 Inspecting Storage in Developer Tools

Open the Application tab and inspect Local Storage, Session Storage, IndexedDB, and cookies for the lab origin. Confirm that no token appears anywhere. This local observation confirms the design. No external system is involved.

## 5. Advanced Topics

### 5.1 Choosing a Pattern by Application Type

A server-rendered application should use server-side sessions with `HttpOnly` cookies. A single-page application should use a backend for frontend or an `HttpOnly` refresh cookie with in-memory access tokens. A mobile or desktop client is outside this note's scope; it uses platform secure storage.

An embedded widget in a third-party frame may need `SameSite=None; Secure; Partitioned` cookies and should avoid storing tokens in script-readable storage.

### 5.2 Deployment by Architecture

A monolith can keep sessions in a shared store and set cookies from one host. A microservices architecture should centralize authentication at a dedicated host and use a backend for frontend for browser clients. A multi-tenant platform should use host-only session cookies per tenant to avoid cross-tenant exposure.

### 5.3 Detection and Governance

Add automated tests that assert session cookies carry `HttpOnly` and that no token appears in storage after login. Review any code that writes to storage APIs. Maintain a document listing where each credential lives. Review it when adding a new client type.

### 5.4 Worked Example: Migrating an SPA Off Local Storage

A single-page application stores an access token in Local Storage. A security review flags it. The team introduces a backend for frontend that holds tokens server-side and sets a first-party `HttpOnly` session cookie to the browser. The client calls the backend for frontend with `credentials: 'same-origin'`. Local Storage is cleared of the old token. A cross-site scripting test that reads all storage finds no credential. CSRF defenses are added because the cookie is sent automatically.

### 5.5 Limitations

An `HttpOnly` cookie does not protect against CSRF, session fixation, or server-side flaws. It does not prevent a compromised browser extension from reading network requests. Memory-only tokens are lost on reload. Every pattern has trade-offs and must be combined with other controls.

### 5.6 Detailed Threat Modeling Exercise

List every place a credential exists after login: the server session store, the cookie, JavaScript memory, browser storage, logs, and proxy headers. For each, ask who can read it. A server-side session store is readable by the application and its operators. An `HttpOnly` cookie is readable by the browser and the server but not by page script. A token in JavaScript memory is readable by any script in the page. A token in Local Storage is readable by script and recoverable from disk.

Then ask what an attacker needs to reach each location. Cross-site scripting reaches script-readable locations. Network observation reaches tokens in URLs or headers without TLS. A compromised host reaches everything. The goal is to place the credential where the cheapest plausible attack cannot reach it.

### 5.7 Detailed Comparison of Refresh Designs

A refresh token in an `HttpOnly` cookie at a dedicated path is a common design. The client calls the refresh endpoint with `credentials: 'same-origin'`. The endpoint must enforce CSRF defenses because the browser sends the cookie automatically. Rotate the refresh token on every use and detect reuse of an old value as a theft signal.

A refresh token in memory only requires a full re-login after reload. This is simpler and removes persistent exposure but harms usability. A backend for frontend removes tokens from the browser entirely and is the strongest option when the added server component is acceptable.

### 5.8 Testing and Governance

After login, inspect every browser store and confirm that no token appears. Scan the code for writes to storage APIs. Add a test that attempts to read credentials from script and expects failure. Review the design when adding a new client, because a mobile client may legitimately use platform storage while a browser client should not.

### 5.9 Incident Response

Treat any token found in script-readable storage as exposed. Revoke it server-side, identify the code that wrote it, and add a regression test. Do not rely on clearing the browser value as remediation. Review nearby code for the same pattern. Update the credential inventory with the corrected location.

### 5.10 Summary

Browser token storage is a choice between two risks: script theft and cross-site request forgery. `HttpOnly` cookies plus CSRF defenses are the mature answer for session credentials. Script-readable stores expose tokens to XSS and should not hold them. Memory-only tokens and backend-for-frontend designs are alternatives with clear trade-offs. Document where each credential lives and verify it in tests.

### 5.11 Detailed Cookie and CSRF Interaction

Moving a token into an `HttpOnly` cookie removes script theft but introduces automatic transmission. For a state-changing request the server must verify intent. SameSite `Lax` blocks most cross-site POSTs. A synchronizer token or origin check adds a second layer. The token itself should be derived from the session and validated server-side. These mechanisms are covered in `[[Browser-CSRF-Defenses]]`.

A cookie-based design should also rotate the session identifier on login and privilege change. Rotation limits session fixation and reduces the value of an old cookie. Server-side revocation allows an administrator to end a session. These controls are described in `[[Session-Lifecycle]]`.

### 5.12 Detailed Example of a Backend for Frontend

A single-page application calls a backend for frontend on the same origin with `credentials: 'same-origin'`. The backend holds the access and refresh tokens in a server-side store keyed by the session cookie. It attaches the access token when calling downstream APIs. The browser never sees a token. Cross-site request forgery is handled at the backend for frontend with SameSite and origin checks. This design moves the hard part to the server, where ordinary access controls and logging apply.

### 5.13 Governance

Maintain a credential inventory that lists where each token lives in the browser and on the server. Review it when adding a client. Add a test that logs in and checks all browser stores for token-shaped values. Treat any exception as a finding with a documented rationale. Review token lifetime and rotation settings on a regular schedule.

### 5.11 Detailed Server-Side Responsibilities

A secure browser design shifts work to the server. The server must validate the session on every request, rotate identifiers, revoke sessions, and bound lifetimes. It must check CSRF defenses because cookies are sent automatically. It must avoid placing session data in the cookie itself where possible, so a leaked cookie reveals only an opaque identifier. These responsibilities are described in `[[Session-Fundamentals]]`.

A browser-side design cannot compensate for missing server checks. A token in memory is still sent with a request that the server must authorize. A cookie that cannot be read by script is still attached to a cross-site request that the server must reject. Storage choice is one part of a larger session design.

### 5.12 Detailed Test Cases

Create four tests in a lab. After login, confirm `document.cookie` does not contain the session value. Confirm no token appears in Local Storage, Session Storage, or IndexedDB. Confirm a cross-site POST is rejected by CSRF defenses. Confirm a session revoked on the server is no longer accepted. These four tests cover the main failure modes of token storage.

### 5.13 Summary

Place session credentials in `HttpOnly` cookies, handle CSRF separately, keep tokens out of script-readable stores, and keep authorization on the server. Alternatives exist for specific architectures but each has a clear cost. A credential inventory and automated tests keep the design honest over time.

### 5.12 Detailed Checklist for a New Application

Decide where the session credential lives before writing login code. Choose server-side sessions with an `HttpOnly` cookie unless a specific requirement says otherwise. Configure `Secure`, `SameSite`, a prefix, and a bounded lifetime. Add CSRF defenses because the cookie is sent automatically. Add server-side rotation and revocation. Write a test that asserts no token appears in browser storage. Document the decision in the design record.

For a single-page application that cannot use server-side sessions, choose a backend for frontend or an `HttpOnly` refresh cookie with in-memory access tokens. Record the trade-off explicitly.

### 5.13 Final Design Note

Token storage is a decision about which attacks the application can tolerate. Script-readable storage trades XSS resistance for simplicity, and the trade is almost always bad. `HttpOnly` cookies plus CSRF defenses are the mature default. When an architecture needs something else, write down the reason and the compensating controls. Verify the design with the four tests in section 5.11.

### 5.14 Detailed Scenario: A Single-Page Application Migration

A single-page application stores an access token in Local Storage. The team introduces a backend for frontend that holds tokens server-side and sets a first-party `HttpOnly` session cookie. The client calls the backend for frontend with `credentials: 'same-origin'`. The old token is removed from Local Storage. A cross-site scripting test that reads all storage finds no credential. The team adds CSRF defenses at the backend for frontend because the cookie is sent automatically. The migration is verified with the four tests in section 5.11.

### 5.15 Detailed Scenario: A Refresh Token Rotation

An application uses an `HttpOnly` refresh cookie and keeps the access token in memory. After a reload the access token is gone, so the client calls the refresh endpoint. The endpoint checks CSRF defenses, issues a new access token, and rotates the refresh token. An old refresh token presented later is detected as reuse and the session is revoked. The browser never holds a long-lived credential in script-readable storage, and theft of the refresh cookie is detectable.

### 5.16 Review cadence

Review the credential inventory whenever a new client or authentication flow is added. A mobile client may use platform storage legitimately, but a browser client should not follow that pattern. Re-run the storage inspection test after each release that touches login. A token found in a browser store is a finding with a documented remediation, not a cosmetic issue.

## 6. Common Mistakes and Misconceptions

Storing JWTs in Local Storage is a well-known but dangerous pattern.

Assuming SameSite alone stops CSRF is wrong. Add tokens or origin checks.

Believing HttpOnly prevents all theft ignores server-side exposure and extensions.

Keeping a refresh token in script-readable storage defeats the design.

Treating a token in memory as persistent leads to unsafe persistence hacks.

## 7. Summary

Store browser-held session credentials in `HttpOnly`, `Secure`, `SameSite` cookies, and handle CSRF separately. Script-readable stores expose tokens to cross-site scripting and should not hold credentials. Memory-only tokens and backend-for-frontend designs are alternatives with their own trade-offs. Review where every credential lives and test that no token appears in browser storage. The next note begins the security headers section with HTTP Strict Transport Security.

## References

- [Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [OWASP HTML5 Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Set-Cookie: HttpOnly](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie#httponly) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
