---
title: Credentialed Requests
aliases:
  - Credentialed Cross-Origin Requests
  - CORS with Credentials
tags:
  - web-security
  - browser
  - cors
  - credentials
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Credentialed Requests

A credentialed request carries identity material such as cookies, authorization headers, or client certificates. Cross-origin credentialed requests receive the strictest CORS rules because they can expose authenticated data. This note explains how credentials are attached, what the browser requires to expose a response, the role of SameSite, and how to test safely. The response header is in [[Access-Control-Credentials]].

> [!info]+ Key idea
>
> A cross-origin request with cookies can change server state even when the response is hidden. To let script read that response, the server must return a specific origin and allow credentials. CORS controls reading; SameSite and CSRF tokens control unwanted sending.

## Fundamentals

### What makes a request credentialed

For CORS purposes, a request is credentialed when it includes:

- Cookies.
- HTTP authorization credentials.
- Client certificates.

The `fetch` option `credentials` has three values.

- `omit`: never send credentials.
- `same-origin`: send credentials only to the same origin. This is the default.
- `include`: send credentials to cross-origin targets as well.

XMLHttpRequest uses the `withCredentials` property. HTML forms send cookies according to cookie rules without a fetch option.

> [!important]+ Verified rule
>
> A credentialed response is exposed to script only when the server returns an exact `Access-Control-Allow-Origin` value and `Access-Control-Allow-Credentials: true`. A wildcard origin is rejected.

### Why the rules are strict

Imagine a victim logged into a bank. An attacker page makes a credentialed cross-origin request. The browser attaches the bank cookie. If the bank returned a wildcard CORS policy, the attacker could read the victim's account data. The strict rule prevents this combination.

### Terminology

- Credentials mode (the fetch setting that controls credential attachment).
- SameSite (a cookie attribute that limits cross-site sending).
- Bearer token (a token presented in an Authorization header).
- Session cookie (a cookie that identifies a logged-in session).

## Technical internals

### The three browser checks

For a credentialed cross-origin response to be readable, all of the following must hold.

1. The request actually included credentials.
2. `Access-Control-Allow-Origin` equals the requesting origin exactly.
3. `Access-Control-Allow-Credentials` is `true`.
4. For non-simple requests, preflight also passed with the same policy.

The diagram below shows how cookies and CORS interact.

```mermaid
flowchart TD
  Page["Attacker page at evil.test"] --> Req["Credentialed fetch to bank.test"]
  Req --> Cookie["Browser attaches bank cookies"]
  Cookie --> Server["Bank server processes request"]
  Server --> Resp["Response with CORS headers"]
  Resp --> Check{"Exact origin and credentials true"}
  Check -->|yes| Read["Attacker script reads data"]
  Check -->|no| Hidden["Browser hides body"]
  Server --> State["State change may already occur"]
  Hidden --> State
```

Read the diagram as two outcomes. Reading depends on CORS. State change does not. This is the key security lesson of credentialed requests.

### SameSite cookie behavior

Cookies carry a `SameSite` attribute with values Strict, Lax, or None. Strict blocks sending on cross-site requests. Lax allows sending on top-level safe navigations. None allows cross-site sending and requires Secure. Modern browsers treat missing SameSite as Lax.

SameSite reduces cross-site request forgery. It does not replace CORS because it controls cookie sending, not response reading. It also does not help bearer tokens in headers, which are not cookies.

### Preflight with credentials

A credentialed request with custom headers or a non-safelisted method triggers preflight. The OPTIONS request itself does not include credentials, but the response must still allow credentials and the exact origin. The browser caches the preflight result according to `Access-Control-Max-Age`.

### Authorization headers

A bearer token in the `Authorization` header is a credential. It also triggers preflight because the header is not safelisted. The server must list `Authorization` in `Access-Control-Allow-Headers` and return the credentials header on the real response.

## Security analysis

### Threat model

The attacker wants to exploit a victim's authenticated session from a page at another origin. Two distinct attacks exist.

1. Read attack: make a credentialed request and read the response through a permissive CORS policy.
2. Write attack: make a credentialed state-changing request without reading the response. This is cross-site request forgery.

### Impact

- Theft of authenticated data when CORS is misconfigured.
- Unauthorized state changes when CSRF defenses are missing.
- Exposure of internal applications reachable from the browser.
- Bypass of client-only origin checks.

### Detection

1. Inspect fetch code for `credentials: "include"` and `withCredentials = true`.
2. Check that credentialed endpoints use exact CORS origins.
3. Verify SameSite attributes on session cookies.
4. Confirm that state-changing endpoints require CSRF tokens.
5. Test from a local origin with a dummy account.

> [!warning]+ Safety boundary
>
> Use only local servers and dummy accounts. Do not send credentialed cross-origin requests to real services.

### Prevention principles

1. Use `credentials: "omit"` when credentials are not needed.
2. Configure exact origins for credentialed CORS.
3. Never combine wildcard origin with credentials.
4. Set session cookies to `HttpOnly`, `Secure`, and an appropriate SameSite value.
5. Require CSRF tokens for state changes.
6. Enforce authorization on the server.

## Practical implementation

### A credentialed request from a local page

```javascript
// Page at http://127.0.0.1:8000.
fetch("http://localhost:8100/api/account", {
  method: "GET",
  credentials: "include",
})
  .then((r) => r.json())
  .then((data) => console.log("data", data))
  .catch((e) => console.log("blocked", e.name));
```

Explain the code. The credentials option causes the browser to send cookies for `localhost:8100` if any exist. The response is exposed only if the CORS policy is correct. Dependencies are two local servers and a dummy session cookie. Expected output is account data or a block. Security implication: the request reaches the server even when the body is hidden. A common error is omitting credentials and seeing no cookie. Verify by inspecting the request in the lab.

### Setting a SameSite cookie

```python
# Secure cookie attributes for a local lab.
from flask import Flask, make_response

app = Flask(__name__)

@app.get("/set")
def set_cookie():
    response = make_response("ok")
    response.set_cookie(
        "session",
        "LAB_DUMMY",
        httponly=True,
        secure=True,
        samesite="Lax",
    )
    return response
```

Explain the code. HttpOnly blocks script access. Secure limits transmission to HTTPS. Lax permits top-level navigation with the cookie but blocks many cross-site subrequests. Prerequisites are a local HTTPS lab. Expected output is a `Set-Cookie` header. Security implication: SameSite reduces cross-site sending. A common error is using `None` without `Secure`. Verify by attempting a cross-site fetch and checking whether the cookie was sent.

### Server-side CSRF token check

```python
# Secure state-change check independent of CORS.
def transfer(amount: int, csrf_token: str, session_token: str):
    if csrf_token != expected_token_for(session_token):
        raise PermissionError("invalid csrf token")
    if amount <= 0 or amount > 1000:
        raise ValueError("invalid amount")
    return perform_transfer(amount)
```

Explain the code. The function requires a CSRF token tied to the session and validates the amount. It does not look at the Origin header or CORS. Dependencies are Python 3.11 and a local session stub. Expected output is a transfer or an error. Security implication: this blocks write attacks even when cookies are sent cross-site. A common error is checking the token only in client code. Verify with a local request missing the token.

## Advanced topics

### Third-party cookie restrictions

Browsers increasingly block or partition third-party cookies. This changes credentialed cross-origin flows, especially single sign-on. Applications should plan for top-level navigation flows and token exchange rather than hidden cross-site cookies.

### Credentialed requests and caches

Responses to credentialed requests must not be cached in a way that leaks one user's data to another. Use `Cache-Control: private` or `no-store` for authenticated responses. Combine with `Vary: Origin` when CORS depends on origin.

### Relationship to the Top 10

A credentialed CORS misconfiguration that exposes another user's data maps to [[A01-2025-Broken-Access-Control]]. A missing SameSite attribute maps to cross-site request forgery, also A01. Header deployment issues map to [[A02-2025-Security-Misconfiguration]]. See [[Secure-CORS-Configuration]] for a combined checklist.

## Common mistakes and misconceptions

1. Believing CORS blocks credentialed requests from being sent. It blocks reading.
2. Using wildcard origin with credentials.
3. Omitting credentials mode and expecting cookies.
4. Relying on SameSite instead of CSRF tokens.
5. Caching authenticated responses without privacy controls.

## Summary

Credentialed requests carry cookies or authorization material. Cross-origin credentialed responses are readable only with an exact origin and the credentials header true. SameSite cookies reduce unwanted sending, while CSRF tokens protect state changes. CORS controls reading, never authentication or authorization. Test only in local labs with dummy accounts.


## Historical background and evolution

Credentialed cross-origin requests were the hardest part of CORS to design. Cookies are attached automatically by the browser, so a permissive policy could expose authenticated data without any user action. The specification therefore required a specific origin and an explicit boolean header. That decision shaped modern single-page applications, which often avoid cookies in cross-origin calls and use tokens instead.

The introduction of SameSite cookies added a second control for the sending side. SameSite limits when a browser attaches a cookie to a cross-site request. It does not change the CORS read rule. Together the two mechanisms address the two halves of the problem: sending and reading.

## Worked example: a split front end and API

A local API at `http://localhost:8100` issues a session cookie. A front end at `http://127.0.0.1:8000` calls the API. The developer sets credentials mode to include and configures the server with the exact front-end origin. The browser sends the cookie and exposes the response. A second page at another local port tries the same call. Its cookie is still sent if cookie rules allow, but the body is hidden because the CORS header does not match.

The important observation is that the second request reached the server. If it changed state, the state change happened. CORS cannot undo it. The defense for writes is a CSRF token or SameSite cookie.

```python
# Secure session and CSRF handling for a local lab.
from flask import Flask, request, make_response

app = Flask(__name__)

@app.post("/api/change")
def change():
    csrf = request.headers.get("X-CSRF-Token")
    if csrf != expected_csrf_for_session(request):
        return {"error": "invalid token"}, 403
    origin = request.headers.get("Origin")
    response = make_response({"status": "changed"})
    if origin == "http://127.0.0.1:8000":
        response.headers["Access-Control-Allow-Origin"] = origin
        response.headers["Access-Control-Allow-Credentials"] = "true"
        response.headers["Vary"] = "Origin"
    return response
```

Purpose: the endpoint requires a CSRF token for the write and sets credentialed CORS only for the known front end. Dependencies are Flask 3.x and a local session stub. Input is the request with cookie, origin, and token. Output is a status object. Security implication: the token blocks a write even when a cookie is attached cross-site. A common error is relying on SameSite alone for a sensitive operation. Verify by omitting the token in the lab and confirming a 403.

## Comparison table

| Request type | Cookie sent | Body readable by script | Main defense |
|---|---|---|---|
| Same-origin fetch | Yes by default | Yes | Server authorization |
| Cross-origin fetch, default credentials | No | Depends on CORS | None needed for reading |
| Cross-origin fetch, credentials include | Yes if cookie rules allow | Exact origin plus credentials header | CORS plus CSRF |
| Cross-origin form post | Yes if SameSite allows | No | SameSite plus CSRF token |

The table shows why cross-site request forgery remains possible even with correct CORS. Forms are a separate path.

## Pitfalls seen in real deployments

A common pitfall is setting credentials mode to include globally in a client library. Every request then tries to attach cookies, including calls to unrelated origins. This increases exposure and can create surprising preflight failures. Set credentials per request where needed.

A second pitfall is combining cookie authentication with a wildcard CORS policy on a public subdomain. If the cookie is scoped to a parent domain, the subdomain becomes a bridge. Keep cookie domains narrow. A third pitfall is caching. A credentialed response must not be stored in a shared cache. Add `Cache-Control: private` or `no-store` and `Vary: Origin`.

## Research and current practice

Browsers are reducing third-party cookies and adding storage partitioning. This changes credentialed cross-origin flows, especially single sign-on. Modern designs use top-level navigation and token exchange rather than hidden cookie calls. Where token calls remain, the Authorization header makes the request credentialed and preflighted. Servers must allow that header explicitly.

Current testing guidance checks both read and write paths. A tester verifies that a disallowed origin cannot read a response and that a state change requires a token. Record both results. A clean CORS result without a CSRF test is an incomplete assessment.


## Extended discussion: ambient authority and the confused deputy

A browser is a confused deputy for credentialed requests. It holds cookies that belong to the user and attaches them automatically when the target domain matches. It cannot tell whether the request came from a trusted first-party page or from an attacker page. The Same-Origin Policy limits what the attacker can read, but it does not stop the request. This is the root of cross-site request forgery.

CORS adds a read gate. The server tells the browser which origins may see the response. The browser enforces that gate after the fact. A credentialed cross-origin request therefore needs two defenses: a read gate for confidentiality and a write gate for integrity. The read gate is CORS. The write gate is a CSRF token, SameSite cookie, or a custom header that forces preflight and is checked on the server.

## Extended discussion: tokens versus cookies

Token-based authentication changes the picture. A bearer token is not attached automatically; script must add it. That removes classic ambient authority. However, a request carrying an Authorization header is credentialed for CORS purposes. A cross-origin token call needs a CORS policy that allows the origin, the Authorization header in preflight, and the credentials flag on the response.

Storing a token in localStorage creates a different risk. Cross-site scripting in the page can read it. An HttpOnly cookie is protected from script but reintroduces ambient authority. Neither choice is free. Teams choose based on their threat model and accept the corresponding controls. This trade-off is covered in the Authentication Security folder; this note only explains how the browser treats the request.

## Extended discussion: verifying cookie rules locally

A practical lab verifies both sending and reading. The first test checks whether a cookie is attached to a cross-origin request. Inspect the server-side request log or echo a non-sensitive marker. The second test checks whether the response body is readable by script. These two tests can produce four combinations, and each has a different meaning.

| Cookie attached | Body readable | Interpretation |
|---|---|---|
| No | No | No credential exposure, correct CORS denial |
| No | Yes | Public response, no credentials involved |
| Yes | No | CSRF risk remains, read gate works |
| Yes | Yes | Intended for trusted origins only |

Record which combination your application produces. The third row is the one that surprises teams. A hidden response does not prevent a state change. Add a CSRF token to close that gap.

```python
# Illustrative marker endpoint for a local lab.
from flask import Flask, request, make_response

app = Flask(__name__)

@app.get("/api/marker")
def marker():
    has_cookie = bool(request.cookies.get("session"))
    response = make_response({"cookie_present": has_cookie})
    origin = request.headers.get("Origin")
    if origin == "http://127.0.0.1:8000":
        response.headers["Access-Control-Allow-Origin"] = origin
        response.headers["Access-Control-Allow-Credentials"] = "true"
        response.headers["Vary"] = "Origin"
    return response
```

Explain the code. The response reports whether a cookie arrived, which makes the sending side observable. Dependencies are Flask 3.x. Input is the request origin and cookies. Output is a small JSON object. Security implication: observing both sides prevents confusion between cookie sending and response reading. A common error is using real session data in the marker. Verify with a dummy cookie in the lab.

## Extended discussion: migration planning

Browsers are limiting third-party cookies. Applications that use cross-site cookies for single sign-on need a migration plan. The recommended pattern uses a top-level navigation to the identity provider and a redirect back with a code, followed by a token exchange in a suitable context. This avoids hidden cross-site cookie calls. Evaluate the new flow against both CORS rules and CSRF defenses.

During migration, keep the credentialed CORS policy narrow. Do not loosen it to make a broken flow work. A temporary relaxation often becomes permanent. If a relaxation is unavoidable, record an expiry date and an owner. Review it before the deadline.


## Final review points

Separate the sending decision from the reading decision in every diagram and report. Sending is controlled by cookie attributes and the client credentials mode. Reading is controlled by the CORS response headers. A state change can occur when sending succeeds even if reading fails. This distinction explains why CSRF defenses remain necessary in applications with correct CORS.

Keep a short record of each credentialed endpoint that needs browser access. List the exact origin, the headers used, the cookie attributes, and the CSRF protection. Review the record when the authentication stack changes. A new framework version can alter defaults, and the record makes the intended behavior explicit.


## Closing summary for reviewers

A credentialed request has two halves. Sending is governed by cookies and the client mode. Reading is governed by CORS. A state change can happen when only sending succeeds. Report both halves separately so that a developer does not fix a read problem and assume the write problem is gone.

Keep a small inventory of credentialed browser endpoints with their exact origins, headers, cookie attributes, and CSRF controls. Review it when authentication changes. Third-party cookie changes are likely to keep altering this area, so treat the inventory as a living document rather than a one-time artifact.


## Final note on the two halves

A credentialed request has a sending half and a reading half. Cookies and the client credentials mode control sending. CORS headers control reading. A state change can occur when only sending succeeds. Report both halves separately so a developer does not fix a read problem and assume the write problem is gone.

Keep an inventory of credentialed browser endpoints with exact origins, headers, cookie attributes, and CSRF controls. Review it when authentication changes. Third-party cookie restrictions will keep altering this area. Cite MDN for Request.credentials, the Fetch Standard, RFC 6265bis, and OWASP, and record the access date for each.

## References

- [MDN: Request.credentials](https://developer.mozilla.org/en-US/docs/Web/API/Request/credentials) — Mozilla. Accessed 2026-11-26.
- [Fetch Standard: credentials mode](https://fetch.spec.whatwg.org/#request-credentials-mode) — WHATWG. Accessed 2026-11-26.
- [MDN: Access-Control-Allow-Credentials](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Allow-Credentials) — Mozilla. Accessed 2026-11-26.
- [MDN: SameSite cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie#samesitesamesite-value) — Mozilla. Accessed 2026-11-26.
- [RFC 6265bis: Cookies](https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/) — IETF HTTP Working Group. Accessed 2026-11-26.
- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Cross-Origin Resource Sharing Misconfiguration](https://owasp.org/www-community/attacks/CORS_Misconfiguration) — OWASP. Accessed 2026-11-26.
- [PortSwigger: CORS vulnerabilities](https://portswigger.net/web-security/cors) — PortSwigger. Accessed 2026-11-26.
