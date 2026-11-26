---
title: Cookies and Sessions in HTTP
aliases:
  - HTTP Cookies
  - Cookie and Session Basics
tags:
  - web-security
  - web-fundamentals
  - http
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Cookies and Sessions in HTTP

> [!info]+ Key idea
>
> HTTP is stateless, so applications use cookies to carry small pieces of data between requests. A session cookie often holds an identifier that points to server-side state for a logged-in user. Cookie attributes such as HttpOnly, Secure, and SameSite decide how browsers handle that data, and mistakes enable session theft, fixation, and cross-site request forgery.

## What Cookies Are

A cookie is a small piece of data that a server asks a browser to store. The server sends a `Set-Cookie` response header. The browser stores the cookie and sends it back in a `Cookie` request header on later requests that match its scope. Cookies are defined in RFC 6265bis, the ongoing update to RFC 6265. See [[HTTP-Headers]].

```http
HTTP/1.1 200 OK
Set-Cookie: session=lab-id-123; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=3600
```

This illustrative response asks the browser to store a cookie named `session` with several protective attributes.

> [!note]+ Cookie versus session
>
> A cookie is a storage mechanism in the browser. A session is server-side state associated with a user. A common design puts a random session identifier in a cookie and keeps the user's data on the server. The cookie itself is not the session.

## How Cookies Work

1. The server sends `Set-Cookie` in a response.
2. The browser stores the cookie with its attributes.
3. On a later matching request, the browser adds a `Cookie` header.
4. The server reads the value and uses it as needed.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    B->>S: POST /login with credentials
    S->>B: 200 with Set-Cookie session identifier
    B->>S: GET /account with Cookie header
    S->>S: Look up session and identify user
    S->>B: 200 with account page
```

The diagram shows a login flow. After authentication, the server issues a cookie. The browser includes it automatically on later requests, so the server can identify the user without asking for credentials again. See [[Authentication-and-Authorization-Layers]].

## Cookie Attributes

| Attribute | Meaning | Security effect |
|---|---|---|
| HttpOnly | JavaScript cannot read the cookie | Reduces theft through cross-site scripting |
| Secure | Sent only over HTTPS | Prevents exposure on plain HTTP |
| SameSite | Restricts cross-site sending | Reduces cross-site request forgery |
| Domain | Hosts that may receive the cookie | Broad domains increase exposure to sibling subdomains |
| Path | URL paths that match | Limits scope within a host |
| Max-Age | Lifetime in seconds | Limits how long a stolen cookie stays useful |
| Expires | Absolute expiry date | Older lifetime mechanism |
| Priority | Hint about eviction under pressure | Affects reliability, not security directly |

### SameSite

`SameSite` has three common values:

- `Strict`: the cookie is not sent on any cross-site request. Strongest protection but can break legitimate links.
- `Lax`: the cookie is sent on top-level safe navigations, such as following a link, but not on cross-site POST or subresource requests. This is the common default in modern browsers when no value is set.
- `None`: the cookie is sent on all cross-site requests. It requires `Secure`.

See [[Client-Server-and-Request-Response]] for how browsers build requests.

### Cookie Prefixes

Prefixes encode security requirements into the name. A cookie named `__Secure-` must be set with Secure over HTTPS. A cookie named `__Host-` must be set with Secure, have a Path of `/`, and have no Domain attribute. Browsers reject cookies that violate these rules, which prevents a subdomain from overriding a host-only cookie.

### Partitioned Cookies

Partitioned cookies, associated with the CHIPS specification, tie a third-party cookie to the top-level site. The browser stores a separate copy per top-level context. This limits cross-site tracking and changes how embedded third-party sessions work.

## Sessions

A server-side session stores user data on the server under a random identifier. The browser holds only that identifier in a cookie. Benefits include easy revocation and no exposure of user data to the browser. Costs include server memory and the need for shared storage in multi-server deployments. Distributed session storage is covered in the Authentication Security chapter at `07-Web-Security/Authentication-Security/`.

An alternative is a client-side token, such as a JSON Web Token (JWT), stored in a cookie or browser storage. It can carry claims and avoid server lookup, but revocation is harder and the token is visible to the client. The Authentication Security chapter covers these designs in depth.

## Security Analysis

Cookies are among the most attacked pieces of web state.

Threats and root causes:

- Session hijacking. An attacker steals the session identifier and reuses it. Theft can occur through cross-site scripting, network sniffing on HTTP, or logs that record cookies.
- Session fixation. The attacker sets or knows a session identifier before the victim logs in. If the server does not issue a new identifier on login, the attacker can reuse the known value afterward.
- Cross-site request forgery. A browser sends cookies automatically on cross-site requests. Without SameSite, tokens, or origin checks, an attacker can trigger state-changing requests.
- Subdomain cookie injection. A cookie set with a broad Domain attribute can be read or overwritten by sibling subdomains. An attacker who controls one subdomain may session-fix the main site.
- Cookie tossing. An attacker sets many cookies with the same name on a parent domain to push a target cookie out of the browser's size limit.
- Missing Secure attribute. A cookie without Secure can be sent over HTTP, exposing it to a network attacker or a downgrade redirect.
- Missing HttpOnly. Script can read the cookie, turning any cross-site scripting flaw into session theft.
- Overly long lifetime. A stolen cookie remains useful for weeks or months.
- Cached responses with Set-Cookie. A shared cache that stores a response containing Set-Cookie may leak a session to other users. See [[HTTP-Caching-and-Conditional-Requests]].

Prerequisites for hijacking include a way to read or intercept the value. Fixation needs a way to set a cookie in the victim's browser. CSRF needs the victim to visit an attacker-controlled page while logged in.

Impact includes account takeover and unauthorized actions.

Detection includes auditing Set-Cookie headers, testing that login rotates the identifier, and checking whether state-changing endpoints accept cross-site requests.

Prevention and mitigation:

- Set HttpOnly, Secure, and an appropriate SameSite value on every session cookie.
- Use the `__Host-` or `__Secure-` prefix where possible.
- Generate a new session identifier on login and after privilege changes.
- Keep lifetimes short and expire sessions on logout.
- Use a strict Domain scope, ideally host-only.
- Add CSRF tokens and origin checks for state-changing requests.
- Do not place session identifiers in URLs, which are logged and shared.
- Mark authenticated responses `Cache-Control: no-store`.
- Store sessions in a protected server-side store with access control.

> [!important]+ SameSite helps but is not a complete CSRF defense
>
> Use SameSite together with tokens or origin checks. Older browsers and unusual flows may not provide the expected behavior.

Limitations include third-party embeds, which need `SameSite=None; Secure`, and the complexity of migration to partitioned cookies.

## Practical Examples

These examples use localhost and lab cookies.

### Example 1: Setting and reusing a cookie with curl

```bash
curl -c lab-cookies.txt -s -D - -o /dev/null \
  -X POST http://127.0.0.1:8000/login
curl -b lab-cookies.txt -s http://127.0.0.1:8000/account
```

Purpose: `-c` writes received cookies to a file, and `-b` sends cookies from that file. This simulates a browser cookie jar.

Prerequisites: curl and a local server with a login route that sets a cookie.

Expected output is illustrative: the first command shows a Set-Cookie header; the second returns the account page.

Security implications: inspect the jar file for attributes. A cookie without Secure or HttpOnly is weaker.

Verification: run `cat lab-cookies.txt` and check the flags curl recorded.

### Example 2: Inspecting cookies with requests

```python
import requests

with requests.Session() as s:
    login = s.post("http://127.0.0.1:8000/login", timeout=5)
    print("Set-Cookie:", login.headers.get("Set-Cookie"))
    print("Stored cookies:", dict(s.cookies))
    account = s.get("http://127.0.0.1:8000/account", timeout=5)
    print("Account status:", account.status_code)
```

Purpose: a `Session` object keeps cookies automatically. The script prints the raw Set-Cookie header and the cookies it stored.

Prerequisites: Python 3.11, requests, and a local login route.

Expected output is illustrative: a Set-Cookie value with attributes and an account status of 200.

Security implications: verify that the session identifier rotates after login. Compare the value before and after authentication.

Common errors: a 401 on the account route means the cookie was not stored or was invalid.

Verification: print the cookie value before and after login to check rotation.

### Example 3: A vulnerable and safe cookie set

```python
from flask import Flask, make_response

app = Flask(__name__)

@app.get("/unsafe-cookie")
def unsafe_cookie():
    r = make_response("ok")
    r.set_cookie("session", "lab-id")
    return r

@app.get("/safe-cookie")
def safe_cookie():
    r = make_response("ok")
    r.set_cookie(
        "session",
        "lab-id",
        httponly=True,
        secure=True,
        samesite="Lax",
        max_age=3600,
        path="/",
    )
    return r
```

Purpose: the first cookie has no protections. The second sets HttpOnly, Secure, SameSite, a lifetime, and a path.

Prerequisites: Flask and a local app over HTTPS for the Secure cookie to be stored.

Expected output is illustrative: the safe route returns a Set-Cookie header with all attributes.

Security implications: a Secure cookie will not be stored over plain HTTP. Use HTTPS in the lab or the browser will drop it.

Verification: inspect both headers with `curl -I` and confirm the attributes.

## Advanced Topics

Session rotation is the practice of issuing a new identifier at authentication and privilege changes. It defeats fixation. Rotation should invalidate the old identifier immediately. Some systems also rotate periodically to limit the value of a stolen cookie.

Cookie size limits vary by browser, often around 4 kilobytes per cookie. Attackers have used many cookies to push targets out of the store. Applications should keep cookies small and put data on the server.

Third-party cookie deprecation is changing browser behavior. Browsers now block or partition many third-party cookies. Applications that relied on them for tracking or embedded sessions must adapt. This is a privacy and compatibility issue with security consequences for session design.

Trade-offs include usability. Strict cookies can break legitimate cross-site flows, such as returning from a payment provider. Teams balance SameSite values with explicit tokens and state parameters.

## Common Misconceptions

- Misconception: a cookie is encrypted. Correction: it is plain data unless the application encrypts it.
- Misconception: HttpOnly prevents all cookie theft. Correction: it blocks JavaScript access, but network interception and server-side logs can still expose it.
- Misconception: SameSite=Lax blocks all cross-site requests. Correction: it still sends cookies on top-level safe navigations.
- Misconception: deleting the cookie logs the user out. Correction: the server-side session may remain valid until it expires. Invalidate it on the server.

## Worked Scenario: Reviewing a Session Configuration

A reviewer examines a lab application's session behavior. The first step is to inspect the Set-Cookie header after login. Initially it contains only the name and value, with no attributes. The reviewer lists the consequences: script can read it, it can be sent over HTTP, it can be sent on cross-site requests, and it never expires. Each consequence maps to an attack path.

The team sets HttpOnly, Secure, SameSite=Lax, a path of `/`, and a one-hour lifetime. They also rename the cookie with the `__Host-` prefix. Because that prefix requires no Domain attribute, the cookie becomes host-only, which prevents a sibling subdomain from overriding it. The reviewer confirms that the browser stores the cookie only when the connection uses HTTPS.

The second step tests rotation. The reviewer records the cookie value before login, after login, and after a privilege change to administrator. The value must change at each step. Initially it does not change on login, which means session fixation is possible. The team adds rotation and invalidates the old identifier.

The third step tests logout. After logout, the browser cookie is cleared, but the server-side session record remains valid. The reviewer uses the old value directly with curl and gains access. The team changes logout to delete the server-side record as well as expiring the cookie.

The fourth step tests cross-site behavior. A local HTML page on another origin submits a form to the application. With SameSite=Lax, the cookie is not sent on that cross-site POST, and the request is rejected. The team still keeps a CSRF token because older clients and top-level navigations are not covered by Lax.

The fifth step tests cache interaction. The account response has no cache directive and passes through a shared cache. The team adds `Cache-Control: no-store` and purges the cache.

The reviewer records the header before and after each change, along with the observed behavior of the old cookie value. This evidence shows that the session controls work together rather than independently. A secure cookie attribute cannot compensate for a session identifier that never rotates on login.

## Cookies in a Changing Browser Landscape

Browser behavior around cookies has changed substantially. Many browsers now apply SameSite=Lax by default when a site sets a cookie without an explicit value. They also block or partition many third-party cookies. This improves privacy but changes how embedded applications work. A widget that relied on a third-party cookie to keep a user signed in may see no cookie at all. Teams must test in current browsers rather than assuming older behavior.

Partitioned cookies store a separate copy for each top-level site. If an embedded service is used on two different sites, it sees two different cookies. This reduces cross-site tracking but can split sessions. Applications that need a shared session across embeddings must use a different design, such as a token passed through a controlled flow.

Cookie prefixes help enforce intent. A name beginning with __Host- requires Secure, a path of /, and no Domain attribute. A name beginning with __Secure- requires Secure. A browser that sees a violation rejects the cookie. This protects against a subdomain overriding a more important cookie, a technique used in session fixation attempts.

Session storage also evolves. Server-side sessions remain easy to revoke. Signed tokens avoid a central store but require careful key management and revocation design. Hybrid designs keep a short-lived token in a cookie and a refresh token in a more protected location. The Authentication Security chapter covers these patterns in detail; this note focuses on the HTTP cookie that carries them.

For verification, inspect the Set-Cookie header with curl, confirm the attributes, and test behavior in a current browser with developer tools. Check the Application tab to see how the browser stored the cookie. Change the site context and observe whether the browser sends it. These observations are more reliable than assumptions about defaults.

## Summary

Cookies are browser-stored data sent back on matching requests. Session cookies usually carry a random identifier for server-side state. Attributes such as HttpOnly, Secure, SameSite, Domain, Path, and prefixes control scope and exposure. Main risks are hijacking, fixation, cross-site request forgery, subdomain injection, and caching leaks. Rotate identifiers on login, set protective attributes, keep cookies small, and invalidate sessions on logout. The next note explains MIME types and character encoding, which determine how response bodies are interpreted.

## References

- [HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265) — A. Barth, RFC 6265 — RFC Editor. Accessed 2026-11-26.
- [Cookies HTTP State Management draft](https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/) — HTTP Working Group, IETF. Accessed 2026-11-26.
- [Same-site Cookies](https://www.rfc-editor.org/rfc/rfc6265bis) — IETF draft, current revision. Accessed 2026-11-26.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [MDN Web Docs: Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies) — Mozilla. Accessed 2026-11-26.
- [Flask Documentation](https://flask.palletsprojects.com/) — Pallets Projects. Accessed 2026-11-26.
