---
title: Token Theft and Storage
aliases:
  - Storing Authentication Tokens
  - Token Theft Prevention
tags:
  - web-security
  - authentication
  - tokens
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Token Theft and Storage

> [!info]+ Key idea
>
> Tokens are bearer credentials, so storing them safely is part of authentication security. Prefer storage the client cannot read from script, keep tokens out of logs and URLs, and limit lifetime.

## 1. Fundamentals

Token theft is the capture of a credential by an unauthorized party. Because a bearer token grants access to whoever holds it, theft leads directly to account access until the token expires or is revoked. [[Bearer-Tokens]] explains the bearer property.

Tokens are stolen in several ways. Cross-site scripting (XSS) can read a token from JavaScript-accessible storage. Malware on a device can read browser profiles. A proxy or application can write a token into a log. A token placed in a URL spreads through history, referrers, and server logs. A phishing page can trick a user into pasting a token. Each source needs a different control.

Storage is the main decision. Browser clients can use local storage, session storage, memory, or cookies. Each has different exposure. Local storage is readable by any script on the page and persists across restarts. Session storage is similar but cleared when the tab closes. Memory disappears on reload but is harder for script to exfiltrate if kept in a closure. Cookies with `HttpOnly` cannot be read by script. [[Secure-Cookie-Attributes]] covers cookie attributes.

Native clients have platform storage. Keychains and keystores provide encrypted storage with access controls. They are the appropriate place for long-lived refresh tokens. Server-to-server clients use secret managers.

Lifetime limits the damage from theft. A short-lived access token is useful to an attacker for only minutes. A long-lived refresh token is more valuable, so it needs stronger storage and rotation. [[Access-and-Refresh-Tokens]] explains the split.

Logging is a frequent source of leaks. HTTP frameworks often log request headers, including `Authorization`. Reverse proxies may log full URLs. An application that prints a token during debugging may leave it in a production log. Scrub these sources and log a hash when correlation is needed.

URLs are never safe for tokens. A token in a query string appears in browser history, server logs, and the `Referer` header sent to external resources. Even a password reset link has this problem, which is why those tokens are short-lived and single-use. [[Account-Recovery-and-Password-Reset]] covers that flow.

A helpful analogy is a house key. Leaving it in a locked safe is better than leaving it on the doorstep. Changing the lock often reduces the value of a copied key. Not telling strangers where you live reduces the chance of theft in the first place. Storage, rotation, and secrecy work together.

## 2. Architecture and Technical Internals

The following diagram shows common storage locations and their exposure.

```mermaid
flowchart TD
  A["Token issued"] --> B["Browser memory"]
  A --> C["Local storage"]
  A --> D["HttpOnly cookie"]
  A --> E["Platform keychain"]
  B --> F["Lost on reload"]
  C --> G["Readable by script"]
  D --> H["Hidden from script"]
  E --> I["Protected by OS controls"]
```

Browser memory is the safest place for an access token during use, but it disappears on reload. The client then uses a refresh token to obtain a new one. Local storage is convenient but readable by script, so any XSS flaw becomes token theft. An `HttpOnly` cookie hides the value but is sent automatically, adding CSRF risk. A platform keychain is the strongest option for native clients.

Cookie-based token storage needs CSRF protection. Because the browser attaches the cookie automatically, a cross-site request can carry it. Use `SameSite` and a synchronizer token on state-changing endpoints. The CSRF notes in Chapter 2 cover the mechanism.

Header-based storage needs XSS protection. A token in memory can still be read by script running in the same context. Output encoding, Content Security Policy, and Trusted Types reduce XSS risk. These topics are covered in Chapter 2 and Chapter 6.

Log scrubbing happens at several layers. The application should avoid logging token variables. The web server should exclude the `Authorization` and `Cookie` headers from access logs. The proxy should strip query parameters that carry sensitive values. Each layer must be configured; relying on one leaves gaps.

Hashing tokens for logs uses a fast hash such as SHA-256. The token is high-entropy, so a slow KDF is unnecessary. The same hash across services supports correlation. Use a keyed hash if log readers should not be able to test candidate tokens.

Token transmission requires TLS. A token sent over plain HTTP can be captured by any observer. Servers should reject token-authenticated requests on non-TLS connections. HSTS helps browsers avoid downgrade. The TLS notes in Chapter 1 cover the protocol.

DevTools and browser extensions can expose tokens. An extension with broad permissions may read page storage. A developer may paste a token into a console. Treat the client device as part of the trust boundary and document what the application assumes about it.

> [!important]+ No storage option is perfect
>
> Every client-side location has a trade-off. The goal is to raise the cost of theft and reduce the value of a stolen token. Short lifetimes and rotation matter as much as the storage choice.

## 3. Security Analysis

XSS is the most direct theft path. If a token is in local storage, a script can read `localStorage` and send it to an attacker. An `HttpOnly` cookie blocks that read. Memory storage is also harder to exfiltrate, though script can still make authenticated requests while the page is open. [[Secure-Cookie-Attributes]] explains the protection.

Log leakage is common and easy to miss. A framework may log all headers during development, and the configuration may carry into production. A debugging statement may print a token. Review logging configuration on every endpoint that accepts credentials. Add a test that sends a dummy token and confirms it does not appear in the log.

URL leakage is severe because it spreads passively. Browser history, proxy logs, and referrer headers all capture URLs. A token in a URL cannot be recalled. Never place tokens there. For flows that require a link, use a short-lived, single-use token.

Malware and physical access change the threat model. A compromised device can read any storage the application uses. Platform keychains raise the cost but do not make a rooted device safe. Document the assumption and require reauthentication for sensitive actions.

Phishing can capture a token if the user can be tricked into pasting it. A well-designed client never shows the raw token in the interface. Keep it hidden and avoid features that encourage copying. Phishing-resistant authentication with WebAuthn removes the reusable secret entirely. [[WebAuthn]] covers that design.

Refresh token theft is more serious than access token theft. A refresh token can mint new access tokens. Store it with stronger protection and rotate it on every use. Replay detection can reveal theft. [[Token-Revocation-and-Rotation]] covers rotation.

Denial of service through token flooding is possible if a verifier performs expensive operations before rate limiting. Apply limits before signature verification where practical, and cap token size.

The table below compares storage options.

| Location | Script readable | Persistent | Main risk | Best use |
|---|---|---|---|---|
| Memory | Harder | No | Lost on reload | Access tokens |
| Local storage | Yes | Yes | XSS theft | Avoid for secrets |
| HttpOnly cookie | No | Yes | CSRF | Refresh tokens in browsers |
| Platform keychain | No | Yes | Device compromise | Native clients |
| Secret manager | No | Yes | Misconfiguration | Server clients |

Detection includes monitoring for a token used from a new location and for replay events. Alert on a token submitted after revocation. Never log the raw value. [[Session-Revocation-and-Monitoring]] covers the general monitoring design.

Impact analysis is direct. A stolen token gives access until expiry or revocation. A stolen refresh token gives prolonged access. Strong storage and short lifetimes are the two main controls.

Limitations matter. Storage cannot fix XSS or a compromised device. It does not stop phishing that returns a legitimate token. It does not fix authorization bugs. Treat it as one layer.

## 4. Practical Implementation

Examples use localhost and dummy values.

### Django

A Django REST Framework view can return tokens in the response body and set a refresh cookie.

```python
# views.py — local lab example
from rest_framework_simplejwt.views import TokenObtainPairView
from rest_framework.response import Response

class LabTokenView(TokenObtainPairView):
    def post(self, request, *args, **kwargs):
        response = super().post(request, *args, **kwargs)
        refresh = response.data.pop("refresh", None)
        if refresh:
            response.set_cookie(
                "lab.refresh", refresh,
                httponly=True, secure=False, samesite="Lax",
                path="/api/token/refresh", max_age=86400
            )
        return response
```

The access token stays in the JSON body for memory storage. The refresh token goes into an `HttpOnly` cookie scoped to the refresh path. Dependencies are Django REST Framework and Simple JWT. `secure=False` is for the local HTTP lab only. Expected output is a JSON access token and a cookie. A common error is returning the refresh token in the body as well. Verify locally with `curl -i`.

Log scrubbing can be configured with a filter:

```python
# logging.py — local lab example
import logging

class TokenScrubber(logging.Filter):
    def filter(self, record):
        msg = record.getMessage()
        msg = msg.replace("Bearer ", "Bearer [redacted]")
        record.msg = msg
        record.args = ()
        return True
```

The filter removes token markers from messages. Dependencies are Python logging. Expected behavior is that a logged header shows the marker instead of the value. A common error is logging the token before the filter runs. Verify locally with a dummy token.

### Express.js

The server sets a refresh cookie and returns the access token.

```javascript
// auth.js — local lab example
app.post("/token", async (req, res) => {
  const { access, refresh } = await issueTokens(req.body);
  res.cookie("lab.refresh", refresh, {
    httpOnly: true,
    secure: false,   // true in production with HTTPS
    sameSite: "lax",
    path: "/token/refresh",
    maxAge: 86400000
  });
  res.json({ access_token: access });
});
```

The refresh token is hidden from script. Dependencies are the application token library. Expected output is a JSON body with only the access token. A common error is returning both tokens in the body. Verify locally with `curl -i`.

A client-side memory pattern keeps the access token in a module variable:

```javascript
// client.js — conceptual example
let accessToken = null;

export function setToken(token) { accessToken = token; }
export function clearToken() { accessToken = null; }

export async function apiFetch(url, options = {}) {
  const headers = { ...options.headers };
  if (accessToken) headers.Authorization = "Bearer " + accessToken;
  return fetch(url, { ...options, headers });
}
```

The token is held in a closure and never written to local storage. Dependencies are a browser environment. Expected behavior is that the token disappears on reload and must be renewed. A common error is writing the same token to local storage for convenience. Verify locally in a lab browser.

The vulnerable pattern stores the token where script can read it:

```javascript
// VULNERABLE — do not use
localStorage.setItem("access_token", token);
```

Any script on the page can read this value. The patterns above replace it.

## 5. Advanced Topics

Proof-of-possession tokens address theft directly. DPoP binds a token to a client key and requires a signed proof on each request. A stolen token without the key is useless. [[Bearer-Tokens]] introduces the concept. Client support is improving but not universal.

Browser isolation changes the storage discussion. A token used only in a worker or an isolated frame has a smaller exposed surface. These designs are complex and should follow established patterns rather than custom code.

Token binding to a device is another option. The refresh record stores a device identifier derived at issuance. A refresh from a different device is rejected or requires step-up. This raises the cost of theft but complicates device changes.

Secret scanning in source control prevents accidental commits of tokens. Configure a scanner to detect token formats and block commits. A developer who pastes a token into a configuration file is caught before it spreads.

Incident response for token theft needs a runbook. Revoke the affected token family, invalidate sessions, notify the user, and review logs for use of the stolen value. A prepared runbook is much faster than improvising. [[Token-Revocation-and-Rotation]] covers the revocation mechanics.

Compliance frameworks may require specific storage controls. Document the chosen location and the reason. Show that logs are scrubbed and tokens are not placed in URLs.

Research on browser storage continues as privacy rules change. The core advice is stable: avoid long-lived secrets in script-readable storage, use short lifetimes, and rotate. Follow browser documentation for new storage features.

> [!note]+ Not executed
>
> Code examples were not run during writing. Verify cookie attributes and log scrubbing locally. Do not use real tokens in a lab.

## Design Decisions and Trade-offs

The first decision is where to keep the access token. Memory is safest during use but disappears on reload. Local storage persists but is readable by script. Choose memory for browser clients and use a refresh cookie to restore access.

The second decision is where to keep the refresh token. An `HttpOnly` cookie is the best browser option. It needs CSRF protection on the refresh endpoint. A platform keychain is best for native clients.

The third decision is lifetime. Short access tokens reduce theft value. Long refresh tokens improve usability but need stronger storage and rotation. Ten minutes for access and a day for refresh is a common balance.

The fourth decision is logging. Scrub at the application, web server, and proxy. Log a hash for correlation. A single unscrubbed layer exposes the token.

The fifth decision is URL handling. Never place tokens in URLs. If a legacy flow needs a link, use a short-lived, single-use value and a restrictive referrer policy.

The final decision is proof of possession. It reduces theft value but adds client complexity. Adopt it for high-value APIs when clients support it.

## Practical Rules

- Keep access tokens in memory where possible.
- Put refresh tokens in `HttpOnly` cookies or platform keychains.
- Never place tokens in URLs.
- Scrub tokens from application, server, and proxy logs.
- Use TLS and reject tokens on plain HTTP.
- Keep access tokens short-lived and rotate refresh tokens.
- Add CSRF protection when a token travels in a cookie.
- Log a hash of the token, never the value.

A final rule is to test theft scenarios in a lab. Simulate XSS reading local storage, a log capturing a header, and a token appearing in a URL. Confirm the design prevents each. This makes the trade-offs concrete for the team.

## Threat Modeling Token Storage

A storage decision becomes clearer when written as a threat model. Start by listing what an attacker can read at each layer. A script running in the page reads local storage and session storage. It cannot read an `HttpOnly` cookie. A malicious browser extension may read both. Malware on the device may read browser profile files. A proxy on the network reads headers unless TLS protects them. A log reader sees whatever the application writes.

Next, list what each credential can do. An access token grants access to API resources until it expires. A refresh token grants new access tokens until revoked. A client secret grants tokens in a service-to-service flow. Rank them by impact. The most valuable credential deserves the strongest storage.

Then map controls to each path. XSS risk is reduced by output encoding and CSP. Script access to the cookie is blocked by `HttpOnly`. Network capture is blocked by TLS. Log leakage is blocked by scrubbing. URL leakage is avoided by using headers. Device compromise is raised in cost by platform keychains. No single control covers every path, which is why the layers matter.

Consider the user experience of each choice. A token in memory requires a refresh on every page reload. An `HttpOnly` cookie works automatically but needs CSRF protection. A platform keychain may prompt the user for unlock. A secret manager requires deployment configuration. A design that users find painful will be bypassed, so measure the friction.

Consider recovery from theft. Short access token lifetimes limit the window. Refresh rotation makes a copied token stale. Replay detection alerts the team. A deny list or version claim stops access tokens immediately. Family revocation removes all related refresh tokens. These mechanisms were covered in [[Token-Revocation-and-Rotation]] and should be tuned with the storage choice.

Consider observability. A stolen token may be used from a new location or device. Log claim metadata and a hash of the token. Alert on replay and on use after revocation. A team that cannot see token use cannot respond to theft.

Finally, write the assumptions down. State that the client device is trusted to a defined level, that TLS is enforced, and that XSS defenses are in place. A reviewer can then judge whether the storage choice is appropriate. If an assumption changes, the storage decision should be revisited. Add the assumptions to the same design record that holds token lifetimes and key policy, since a change to one often affects the others. A shorter access token lifetime, for example, makes memory storage more practical because the refresh cycle is already frequent and the user rarely notices the reload during normal work on the application across several tabs that share the same refresh credential through an HttpOnly cookie scoped to the refresh token endpoint.

## Summary

Token storage determines how easily a bearer credential can be stolen. Prefer `HttpOnly` cookies or platform keychains for long-lived tokens, keep access tokens in memory, scrub logs, and never use URLs. Short lifetimes and rotation limit the damage. The next note covers [[JWT-Mistakes]].

## References

- [OWASP Token Best Practices](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [MDN Web Docs: Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — Mozilla. Accessed 2026-11-26.
- [RFC 6750: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF, 2012. Accessed 2026-11-26.
- [OWASP OAuth 2.0 Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OAuth2_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
