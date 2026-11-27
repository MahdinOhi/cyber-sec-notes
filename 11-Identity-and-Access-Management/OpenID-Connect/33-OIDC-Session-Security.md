---
title: OIDC Session Security
module: Identity and Access Management
category: OpenID Connect
difficulty: advanced
tags:
  - oidc
  - session
  - cookies
  - logout
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://openid.net/specs/openid-connect-core-1_0.html
  - https://openid.net/specs/openid-connect-rpinitiated-1_0.html
  - https://www.rfc-editor.org/rfc/rfc9700
---

# OIDC Session Security

> [!info]+ Key idea
>
> OpenID Connect creates two independent sessions: one at the provider and one at the application. The application session must be created from a validated token, stored on the server, and protected by a hardened cookie. Ending one session does not automatically end the other.

## Introduction

A successful OpenID Connect login does not by itself create a web session. It produces an ID token that proves an authentication event. The relying party must then create its own session, which is a local record saying that this browser is signed in as a particular user. The security of that session determines what happens after the token is discarded.

Two sessions exist in every login. The provider has a session that lets the user visit several applications without signing in again. The relying party has a session that lets the user keep using one application. They are independent. A user can sign out of the application while remaining signed in at the provider, and can sign out at the provider while an application session remains.

This note explains how to create and protect the relying party session, how it relates to the validated token, and how logout coordinates the two sides. [[38-OIDC-Session-Creation]] shows a complete implementation, and [[39-OIDC-Logout-Implementation]] covers the logout flow.

## The Two Session Boundaries

The diagram below shows the two sessions and the token that links them at login time.

```mermaid
flowchart TD
  B["User browser"] --> P["Provider session cookie"]
  B --> R["Application session cookie"]
  P --> OP["Provider session store"]
  R --> RS["Application session store"]
  OP --> T["ID token issued at login"]
  T --> V["Application validates token"]
  V --> RS
  L["Logout at one side"] --> X["Other side may remain active"]
```

The provider session and the application session have separate stores and separate cookies. The ID token crosses between them once, at login. After that, each side uses its own session. A logout on one side does not necessarily affect the other, which is why logout protocols exist.

## Creating the Application Session

### When to Create It

Create the session only after the ID token passes every validation check. That includes signature, algorithm, issuer, audience, time, nonce, and any assurance requirements. Creating a session earlier, for example as soon as a response arrives, lets an unvalidated token grant access.

The session record should contain the local account identifier, the issuer and subject pair, the authentication time, the assurance level, and creation and expiry timestamps. Store the minimum needed for the application to work. Do not store the ID token or the access token in the session cookie, and avoid storing them in the server-side record unless the application needs them for a specific purpose.

### Regenerating the Identifier

Generate a new session identifier at the moment of login. If the browser arrived with an existing anonymous session identifier, discard that record and create a fresh one. This prevents session fixation, where an attacker sets a known identifier before the victim logs in.

The identifier must come from a cryptographically secure random source and contain at least 128 bits of entropy. Many web frameworks provide this function in their session module. Use the framework rather than generating identifiers by hand.

### Cookie Attributes

The session cookie carries only the random identifier. Set the following attributes.

- `HttpOnly` prevents JavaScript from reading the cookie, which limits the impact of cross-site scripting.
- `Secure` prevents the cookie from being sent over plain HTTP.
- `SameSite=Lax` or `SameSite=Strict` limits cross-site sending. The right value depends on whether your login flow needs the cookie on a cross-site redirect.
- `Path=/` scopes the cookie to the application.
- A short maximum age and an idle timeout limit the lifetime of a stolen cookie.

For high-value applications, use the `__Host-` cookie name prefix. The browser enforces additional rules for that prefix, including Secure transport, a host-only scope, and a path of `/`.

## Session Lifetime

A session has two distinct limits. An idle timeout ends the session after a period of inactivity. An absolute timeout ends it after a fixed period regardless of activity. Both are needed. An idle timeout alone lets an attacker who stays active keep a stolen session alive indefinitely; an absolute timeout alone signs users out in the middle of work.

A typical business application uses an idle timeout of fifteen to thirty minutes and an absolute timeout of eight to twelve hours. The ID token lifetime is much shorter, often five minutes. That difference is intentional: the token is a short-lived proof, and the session is the practical work period.

When the application needs stronger assurance for a sensitive action, it checks the authentication time stored in the session. If the login is too old, it starts a new OpenID Connect request with `max_age` and `acr_values`. After successful validation, it updates the session's authentication time and assurance level. [[25-Nonce-and-Auth-Time]] explains those claims.

## Session Store Designs

A server-side store holds session records in memory, a database, or a shared cache. The browser receives only an identifier. This design allows immediate revocation, which is essential for logout. In a multi-server deployment the store must be shared so that a request to any server finds the session.

A signed cookie store keeps the session data in the browser with a keyed integrity tag. The browser cannot change it without detection, but the application cannot revoke it before expiry unless it keeps a separate revocation list. It also exposes attribute values to the browser, although not to script when `HttpOnly` is set. Use this design only when server-side storage is impractical.

A hybrid design keeps a small server-side record and a signed cookie with the identifier. This is what most web frameworks implement by default. Confirm the framework's behaviour before relying on it for revocation.

## Threats and Controls

### Session Hijacking

An attacker who obtains the session identifier can impersonate the user. Transport security, `HttpOnly`, and `Secure` reduce the chance of theft. Detecting a change in network or device characteristics can help, but must not be the only control because those characteristics change legitimately.

### Cross-Site Request Forgery

A browser may send the session cookie with a request initiated by another site. State-changing operations need their own CSRF defence, typically a per-session token included in forms or headers. The login flow also needs the `state` parameter, which protects the authentication response.

### Cross-Site Scripting

Script running in the page can read tokens from browser storage but not an `HttpOnly` cookie. Keeping tokens out of the browser and in the server-side session limits the damage. Output encoding and a content security policy reduce the chance of script injection in the first place.

### Logout Gaps

If logout clears only the provider session, the application session remains valid. If it clears only the application session, the user can silently sign in again because the provider session is still active. OpenID Connect defines RP-initiated logout, front-channel logout, and back-channel logout to coordinate these events. [[19-RP-Initiated-Logout]] and [[20-Front-Channel-and-Back-Channel-Logout]] cover the flows.

## Practical Examples

### Python: Creating a Hardened Session

Purpose: create a session after successful token validation. Prerequisites: Python 3.9 or later and a web framework with a session module. Dependencies: `secrets` from the standard library. No secret is stored in source; the signing key comes from an environment variable supplied to the framework.

```python
import os
import secrets
import time

SESSION_IDLE = 1800
SESSION_ABSOLUTE = 28800

def create_session(store, claims):
    session_id = secrets.token_urlsafe(32)
    now = int(time.time())
    store[session_id] = {
        "account": claims["sub"],
        "issuer": claims["iss"],
        "subject": claims["sub"],
        "auth_time": int(claims.get("auth_time", claims["iat"])),
        "created": now,
        "last_seen": now,
        "idle_expiry": now + SESSION_IDLE,
        "absolute_expiry": now + SESSION_ABSOLUTE,
    }
    return session_id
```

Expected output is a random session identifier. The store is a server-side dictionary for illustration; use a shared store in production. Security considerations: regenerate the identifier on login, set the cookie attributes in the framework configuration, and never place claims in the cookie. Limitations: the example does not implement expiry enforcement; add a middleware that checks `idle_expiry` and `absolute_expiry` on every request.

### Node.js: Express Session Configuration

Purpose: configure a hardened session store in Express. Prerequisites: Node.js 18 or later. Dependencies: `express-session` and a supported store adapter. Installation: `npm install express-session`.

```javascript
import session from "express-session";

app.use(session({
  name: "__Host-oidc.sid",
  secret: process.env.SESSION_SIGNING_KEY,
  resave: false,
  saveUninitialized: false,
  cookie: {
    httpOnly: true,
    secure: true,
    sameSite: "lax",
    path: "/",
    maxAge: 30 * 60 * 1000,
  },
}));

app.post("/login/callback", (req, res) => {
  req.session.regenerate((err) => {
    if (err) throw err;
    req.session.account = validatedClaims.sub;
    req.session.authTime = validatedClaims.auth_time;
    res.redirect("/dashboard");
  });
});
```

`regenerate` creates a fresh identifier at login and prevents session fixation. The cookie attributes follow the guidance above. Expected behaviour is a new cookie value after login and a session record containing only the account identifier and assurance data. Security considerations: the signing key comes from an environment variable; never commit it. Limitations: the snippet assumes token validation happened before the callback. Testing: log in twice and confirm the cookie value changes each time.

## Monitoring

Log session creation, expiry, and logout with the session identifier replaced by a short hash. Track sessions per account, idle expiries, and absolute expiries. Alert on many concurrent sessions for one account from different networks, on sessions that remain active beyond the absolute limit, and on logout requests that do not clear a session.

A useful check is to confirm that the cookie attributes are present in real responses. Inspect the `Set-Cookie` header in the local provider lab and verify `HttpOnly`, `Secure`, and `SameSite`. A missing attribute is a configuration bug that a unit test may not catch.

## Session Cookie Deep Dive

A cookie is a small piece of data stored by the browser and sent with matching requests. The session cookie holds only an identifier. Its attributes determine how it is protected.

`HttpOnly` blocks script access through the document cookie interface. It does not stop cross-site request forgery, because the browser still attaches the cookie to requests. A separate CSRF token is needed for state-changing operations.

`Secure` stops the browser from sending the cookie over an unencrypted connection. In a development lab using plain HTTP this attribute prevents the cookie from being sent at all, so labs often disable it temporarily. Never carry that setting into production.

`SameSite` controls whether the browser sends the cookie on cross-site requests. `Strict` gives the strongest protection but may break legitimate redirect flows. `Lax` allows top-level navigation, which usually supports authorization redirects while blocking many cross-site POST requests. Test the login flow with the chosen value.

The `__Host-` prefix adds browser enforced rules. The cookie must be Secure, must not specify a Domain attribute, and must use a path of `/`. These rules make it harder for a subdomain to interfere with the session. Use it when all applications on the host can share the same path.

Cookie lifetime should match the session policy. A session cookie without a maximum age is removed when the browser closes, which may be desirable for a shared machine. A persistent cookie with a short maximum age supports remember-me behaviour. Choose deliberately and document the decision.

## Assurance and Step-Up State

The session record should carry the assurance information from the validated token. Store the authentication time and the ACR value, and record when the application last required step-up. That information lets the application make a local decision before starting a new provider flow.

When a sensitive action is requested, compare the session's authentication time with the policy for that action. If the login is too old or the ACR is too weak, start a new OpenID Connect request with `max_age` and `acr_values`. After validation succeeds, update the session record and set a step-up flag with its own short expiry.

The step-up flag must not be permanent. If it were, one strong login would authorize sensitive actions forever. A short timer forces re-authentication for each sensitive operation while avoiding repeated prompts during a single task.

Do not store the access token in the session to make these decisions. The token may expire or be revoked, and its presence would not prove current assurance. Use the validated claims recorded at login and refreshed during step-up.

## Distributed Session Design

An application that runs on several servers needs a shared session store. A local in-memory store causes requests to fail when they land on a different server. Use a managed cache or database with a bounded expiry and atomic operations.

The store must support immediate deletion for logout. When a user signs out, the application removes the record; subsequent requests find no session and redirect to login. If the store is eventually consistent, there may be a short window in which another server still sees the old record. Design the logout flow to minimise that window and to re-check on sensitive operations.

Replication across regions introduces more complexity. A session created in one region may not be visible in another immediately. Either keep a user pinned to a region or accept a short delay. For high-value applications, prefer a strongly consistent store even at higher cost.

A common mistake is storing the session signing key in each server image. The key must be supplied by a secret manager at deployment time and rotated through a documented procedure. If the key leaks, an attacker can forge session cookies.

## Testing the Session Boundaries

Purpose: verify that the application session behaves independently from the provider session. Prerequisites: the local provider and the application under test. Use synthetic users only.

Procedure. Sign in as `alice-test` and record the application cookie. Sign out of the application only. Confirm that the application session is gone but that signing in again does not require credentials at the provider, because the provider session remains. Then sign out at the provider and confirm that a new login attempt requires credentials.

Next, test session fixation. Capture a cookie before login, complete the login, and confirm the cookie value changed. Test expiry by setting a very short idle timeout and confirming that a request after the timeout redirects to login. Finally, inspect the `Set-Cookie` header and confirm all four attributes are present.

Expected output format is a series of observed behaviours recorded in a table. Error handling: a cookie that does not change after login means regeneration is missing. Security considerations: clear cookies between tests to avoid cross-contamination. Limitations: this exercise does not test back-channel logout; add that in [[OIDC-Logout-Lab]].

## Device and Network Binding

Some applications tie a session to device characteristics, such as a hash of the user agent and a network prefix. This can raise the bar for an attacker who steals only the cookie. It must never be the only control, because user agents change with browser updates and network addresses change with mobile connections.

If you use binding, compare values in a way that tolerates legitimate changes and log the decision. Do not include personal data or precise location in logs. A mismatch should require re-authentication rather than silently granting access.

## Logout Coordination in Detail

A correct logout has three parts. First, the relying party deletes its own session record and clears the cookie. Second, it revokes any tokens it holds, such as the access and refresh tokens obtained in the same flow. Third, it redirects the browser to the provider's end-session endpoint with an `id_token_hint` and a registered post-logout redirect address.

The local deletion is the part that guarantees the user cannot continue in the application. The provider logout ends the single sign-on session so that a new login requires credentials. Back-channel and front-channel logout let the provider notify other applications that share the session; each application then performs its own local deletion.

Order matters. Clear the application session before redirecting, so that a failure at the provider does not leave the application session alive. If the provider logout fails, the user still cannot use the application, although the provider session may remain. Log the failure and show a clear message.

State is also part of logout. RP-initiated logout supports a `state` parameter that the provider returns after the logout. The application stores it in the session before redirecting and checks it on return. Because the session is being deleted, store the expected value in a short-lived cookie or a separate record that survives until the callback.

## Session Inventory and Governance

Every application should be able to answer how many active sessions exist, which accounts they belong to, and when they were created. A session inventory supports incident response and helps detect abnormal patterns. Record the local account identifier, the issuer, the creation time, the last seen time, and the assurance level.

Define a retention policy for session records. Expired records should be removed promptly, both to reduce storage and to limit the value of a database disclosure. Do not keep validated ID tokens in the inventory after the login decision is made.

Include sessions in access reviews. An account that should no longer have access may still hold an active session until it expires. A deprovisioning process must delete sessions as well as disable the account. [[17-Joiner-Mover-Leaver]] in the IAM Fundamentals folder covers the wider lifecycle.

## Common Mistakes

The first mistake is putting the ID token in a browser cookie and using it as the session. The second is keeping the same session identifier across login. The third is omitting `HttpOnly` or `Secure`. The fourth is relying only on an idle timeout.

The fifth mistake is assuming that provider logout ends the application session. The sixth is storing every ID token claim in the cookie. The seventh is using a client-side signed cookie when immediate revocation is required. Each mistake leaves a path to continued access after a logout or a token theft.

## Final Review Points

Before shipping a session implementation, review five files. Check the session configuration for cookie attributes and timeouts. Check the login callback for identifier regeneration. Check the logout handler for local deletion. Check the store adapter for shared deployment behaviour. Check the logging configuration for accidental capture of cookie values.

Then run the boundary tests from this note and the validation tests from [[27-ID-Token-Validation-Steps]] together. A session is only as trustworthy as the token that created it, and a validated token is only as useful as the session that follows.

### Session Store Security

The session store is a high-value target. An attacker who reads it can impersonate every active user. Restrict network access to the application servers, authenticate any service that reads it, and encrypt traffic to it. Do not expose the store to the public network.

Set an expiry on every record. A record without an expiry remains usable indefinitely if an application bug skips cleanup. Use the store's native time-to-live feature where available, and verify that deletion actually removes the record rather than marking it inactive.

Protect the mapping from session identifier to record. The identifier is a random value, but it is still a credential while the session is active. Do not use it as a cache key that appears in external telemetry. Store a short hash of it in logs if correlation is needed.

### Cross-Device and Concurrent Sessions

A user may sign in on a phone, a laptop, and a shared workstation. Each login creates a separate application session. The application should let the user view and end those sessions. A session inventory keyed by account supports that feature and supports incident response.

Concurrent sessions on one account are not automatically an attack. They become suspicious when the device or network characteristics differ sharply. Use such signals to prompt step-up rather than to deny access outright, because legitimate travel and browser updates create false positives.

When a password or external identity is compromised, revoke all sessions for the account. The store needs an index from account to session identifiers for this to be fast. Without it, an operator must scan every record, which may be too slow during an incident.

### Session Expiry and User Experience

A short idle timeout limits exposure on shared machines. A long absolute timeout avoids repeated logins during a working day. When the session expires, redirect to login with a safe return address that is validated against an allow-list. An unvalidated return parameter becomes an open redirect.

Warn the user before expiry when the application supports it. A small notice with a one-minute timer lets a user save work. The warning must not extend the timeout by itself; only genuine activity should do that.

After re-authentication, restore the user to the requested page only if the local account is the same. If a different account signs in, discard the saved destination. Otherwise the new user could see content that belonged to the previous session's context.

### Cookie Recovery and Deletion

A cleared cookie must use the same name, domain, and path as the original. Confirm with browser developer tools that logout removes it. A stale cookie may be sent again on the next request and cause confusing behaviour.

If a cookie is suspected of theft, rotate the signing key and invalidate all sessions signed with the old key. A framework with client-side session cookies requires this step; a server-side store only needs the affected records deleted.

### Reviewing Framework Defaults

Framework defaults vary. Some set `Secure` only behind a proxy, some regenerate identifiers automatically, and some store session data in the cookie. Confirm each behaviour in the configuration and with real HTTP responses. A default that is safe in one version may change in another.

Pin the framework version and review its session documentation when upgrading. Add a test that inspects the `Set-Cookie` header and asserts the expected attributes. That single test catches several configuration regressions.

## Summary

The provider session and the application session are separate. Create the application session only after full ID token validation, regenerate the session identifier at login, store only minimal data on the server, and protect the cookie with `HttpOnly`, `Secure`, and `SameSite`. Apply both idle and absolute timeouts. Coordinate logout across both sessions, and monitor session events without logging raw identifiers.

## References

- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [OpenID Connect RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [MDN: Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — MDN. Accessed 2026-11-27.
- [express-session documentation](https://github.com/expressjs/session) — Express contributors. Accessed 2026-11-27.
