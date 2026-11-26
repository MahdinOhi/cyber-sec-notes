---
title: Access-Control Credentials
aliases:
  - Access-Control-Allow-Credentials
  - CORS Credentials Header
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

# Access-Control Credentials

The Access-Control-Allow-Credentials response header tells the browser that a cross-origin response may be exposed when the request includes credentials. Credentials include cookies, authorization headers, and client certificates. This note explains the exact rule, why the wildcard origin is forbidden with credentials, and how to configure the header safely. The request side is in [[Credentialed-Requests]].

> [!info]+ Key idea
>
> A credentialed cross-origin response is exposed only when the server returns a specific origin and `Access-Control-Allow-Credentials: true`. The wildcard origin never works with credentials. Reflection of arbitrary origins becomes critical when credentials are involved.

## Fundamentals

### Valid values

The header accepts one meaningful value: `true`. Any other value, including `false`, is treated as not allowing credentials. The simplest valid response omits the header entirely when credentials are not needed.

> [!important]+ Verified rule
>
> For a credentialed request, the browser requires both an exact `Access-Control-Allow-Origin` value matching the requester and `Access-Control-Allow-Credentials: true`. A wildcard origin with the credentials header true is rejected by the browser.

### What counts as a credential

- Cookies, including session cookies.
- HTTP authorization headers, such as a bearer token.
- Client certificates in mutual TLS.
- Authentication entries in a browser's credential store.

The `fetch` option `credentials` controls whether the browser sends cookies. Its values are `omit`, `same-origin`, and `include`. The default is `same-origin`.

### Terminology

- Credentialed request (a request that carries identity material).
- Preflight response (the OPTIONS reply that must also include the credentials header when needed).
- Specific origin (a serialized origin, not a wildcard).
- Reflection (copying the request origin into a response header).

## Technical internals

### The approval rule

For a credentialed cross-origin request, the browser checks three things.

1. The request was sent with credentials mode `include` or an equivalent form submission.
2. `Access-Control-Allow-Origin` contains the exact requesting origin.
3. `Access-Control-Allow-Credentials` is exactly `true`.

If any check fails, the body is hidden. The request may still have reached the server and changed state.

The diagram below shows the decision.

```mermaid
flowchart TD
  A["Credentialed cross origin response"] --> B{"Allow Origin exact"}
  B -->|no| C["Hide body"]
  B -->|yes| D{"Allow Credentials true"}
  D -->|no| C
  D -->|yes| E["Expose body to script"]
  C --> F["Server may still have processed request"]
  E --> G["Script reads data"]
```

Read the diagram as two required checks. Both must succeed. The note at the bottom reminds us that hiding the response does not undo server actions.

### Preflight requirements

A credentialed non-simple request performs a preflight. The preflight response must include the credentials header as well as the exact origin, allowed methods, and allowed headers. A common failure is adding the credentials header only to the real response.

### Why wildcard is forbidden

The wildcard origin means any site may read the response. If credentials were allowed with it, any site could make the browser attach a victim's cookies and read the authenticated result. That would effectively allow universal cross-origin data theft. The specification therefore rejects the combination.

### Reflection becomes critical

A server that reflects arbitrary origins while also setting the credentials header grants any site access to authenticated data. The attacker does not need to know the victim's credentials because the browser attaches them. This is one of the most damaging CORS misconfigurations. See [[Origin-Reflection-and-Null-Origin]].

## Security analysis

### Threat model

The attacker controls a page at an origin the server should not trust. The victim is logged into the target application. The attacker makes a credentialed request and reads the response if CORS allows it.

### Impact

- Theft of authenticated data such as profiles, messages, or financial records.
- Exposure of tokens returned by APIs.
- Cross-origin reads from internal applications reachable by the browser.
- Combined with weak CSRF defenses, unauthorized state changes.

### Detection

1. Send a credentialed request from a local origin and inspect the headers.
2. Confirm the origin is a specific value, not `*`.
3. Verify that the credentials header is `true` only where needed.
4. Check the preflight response for the same policy.
5. Try a disallowed origin and confirm the body is hidden.

> [!warning]+ Safety boundary
>
> Test only with local servers and dummy accounts. Do not attempt credentialed cross-origin reads against real services.

### Prevention principles

1. Set the credentials header only for endpoints that require it.
2. Pair it with an exact origin allowlist.
3. Never use wildcard origin with credentials.
4. Never reflect arbitrary origins.
5. Add `Vary: Origin` when the header depends on the request.
6. Keep server-side authorization independent of CORS.

## Practical implementation

### Secure credentialed CORS in Flask

```python
# Illustrative credentialed CORS policy for a local lab.
from flask import Flask, request, make_response

app = Flask(__name__)
ALLOWED = {"http://127.0.0.1:8000"}

@app.get("/api/account")
def account():
    origin = request.headers.get("Origin")
    response = make_response({"status": "ok"})
    if origin in ALLOWED:
        response.headers["Access-Control-Allow-Origin"] = origin
        response.headers["Access-Control-Allow-Credentials"] = "true"
        response.headers["Vary"] = "Origin"
    return response
```

Explain the code. The origin is checked exactly. The credentials header is true only for allowed origins. `Vary: Origin` protects caches. Dependencies are Flask 3.x. Expected output is both headers for the allowed local origin. Security implication: this permits a browser page at that origin to read an authenticated response. A common error is adding the credentials header globally. Verify with a disallowed origin and confirm both headers are absent.

### A client credentialed request

```javascript
// Page at http://127.0.0.1:8000.
fetch("http://localhost:8100/api/account", {
  credentials: "include",
})
  .then((r) => r.json())
  .then((data) => console.log("account", data))
  .catch((e) => console.log("blocked", e.name));
```

Explain the code. The `credentials: "include"` option tells the browser to send cookies for the target origin on this cross-origin request. Dependencies are two local servers and a dummy session. Expected output is the account data if the CORS policy allows it, otherwise a block. Security implication: credentials mode is a client choice, but exposure still depends on server headers. A common error is omitting the option and wondering why cookies are absent. Verify by checking the request headers in the lab.

### A dangerous reflected policy

```python
# Vulnerable illustrative policy for a local lab only.
@app.get("/api/admin")
def admin():
    response = make_response({"secret": "lab-Only"})
    response.headers["Access-Control-Allow-Origin"] = request.headers.get("Origin", "*")
    response.headers["Access-Control-Allow-Credentials"] = "true"
    return response
```

Explain the flaw. The server reflects any origin and allows credentials. Any site the victim visits can read the admin data. There is also no `Vary` header. Expected output is a matching header for arbitrary origins. Security implication: this is a critical finding. A common error is copying this pattern from a development example. Verify by requesting from a disallowed local origin and observing the exposed header.

## Advanced topics

### Authorization headers and bearer tokens

A request with an `Authorization` header is credentialed for CORS purposes and also triggers preflight because the header is not safelisted. The server must allow the header in preflight and return the credentials header on the real response. Token-based applications often do not need cookies, but CORS still treats the authorization header as a credential.

### Same-origin default

The default credentials mode is `same-origin`, so ordinary cross-origin fetches do not send cookies. This reduces accidental credential exposure. A developer must explicitly opt in with `include`. Forms are different: they send cookies according to SameSite rules automatically.

### Relationship to cross-site request forgery

CORS controls reading, not sending. A credentialed form submission can change state even if the response is hidden. Pair CORS configuration with SameSite cookies and CSRF tokens. [[Cross-Origin-Requests]] explains this distinction.

## Common mistakes and misconceptions

1. Combining wildcard origin with the credentials header.
2. Adding the credentials header to all responses by default.
3. Forgetting it on the preflight response.
4. Reflecting arbitrary origins while allowing credentials.
5. Assuming the header authenticates the caller.

## Summary

Access-Control-Allow-Credentials must be exactly `true` to expose credentialed cross-origin responses. It requires a specific origin in Access-Control-Allow-Origin; wildcard never works. Add it only where needed, include it on preflight responses, use exact allowlists, and never reflect arbitrary origins. Server-side authorization remains mandatory.


## Historical background and evolution

Credential support was added to CORS because early browsers could not expose cookie-authenticated cross-origin responses. Applications needed a way to call an authenticated API from a page on a different origin. The specification introduced a boolean response header and a strict rule: credentials require a specific origin. That rule has remained stable while other parts of CORS changed from a W3C Recommendation to the WHATWG Fetch Standard.

The strict rule was motivated by real attacks. Researchers showed that a wildcard origin combined with ambient credentials allowed any site to read authenticated data. Browsers closed the combination rather than relying on developers to configure it correctly. This is a good example of a platform making an unsafe configuration impossible.

## Worked example: an authenticated account page

A local application serves account data at `http://localhost:8100/api/account`. A first-party page at `http://127.0.0.1:8000` needs to display it. The developer sets `credentials: "include"` in the fetch call and adds the credentials header on the server. Everything works. A second developer later changes the allow header to a wildcard to support a new partner. The request now fails in the browser because credentials and wildcard origins are incompatible. The error is useful: it prevents the partner from reading account data.

The safe configuration keeps an exact origin for each first-party page and adds the credentials header only on endpoints that need it. The diagram of the decision is simple. If the request carries a session cookie, the response needs a specific origin. If it does not, a wildcard may be acceptable for public data.

```python
# Secure conditional credentials header for a local lab.
from flask import Flask, request, make_response

app = Flask(__name__)
FIRST_PARTY = {"http://127.0.0.1:8000"}

@app.get("/api/account")
def account():
    origin = request.headers.get("Origin")
    response = make_response({"status": "ok"})
    if origin in FIRST_PARTY:
        response.headers["Access-Control-Allow-Origin"] = origin
        response.headers["Access-Control-Allow-Credentials"] = "true"
        response.headers["Vary"] = "Origin"
        response.headers["Cache-Control"] = "private"
    return response
```

Purpose: the response is readable only by the first-party origin and is not stored in a shared cache. Dependencies are Flask 3.x. Input is the request origin. Output is the account object with headers. Security implication: the credentials header is a permission to expose an authenticated body, so it must be paired with an exact origin and server-side authorization. A common error is adding it to every response in middleware. Verify with two local origins and confirm the second receives neither header.

## Comparison table

| Configuration | Browser result | Security result |
|---|---|---|
| Exact origin plus credentials true with cookie | Body exposed to that origin | Acceptable if data is scoped to the user |
| Wildcard plus credentials true with cookie | Rejected by browser | Safe by accident, still misconfigured |
| Reflected origin plus credentials true with cookie | Body exposed to any site | Critical data theft |
| No CORS headers with cookie | Body hidden from script | Server still processed request |

The table shows that a browser rejection is not the same as a secure design. The wildcard combination fails closed, but the configuration still signals a misunderstanding. Reflection fails open and is the dangerous case.

## Pitfalls seen in real deployments

A common pitfall is adding the credentials header only to the final response and forgetting it on the preflight response. A non-simple authenticated request then fails before reaching the application. Developers often respond by loosening the preflight policy to all methods and headers. The better fix is to return the same exact policy on both responses.

A second pitfall is treating bearer tokens as outside the credential rules. A request with an Authorization header is credentialed for CORS purposes. It also triggers preflight because the header is not safelisted. A third pitfall is caching. Authenticated responses that carry CORS headers must be marked private. Otherwise a reverse proxy may serve one user's body to another.

## Research and current practice

Third-party cookie restrictions are changing how cross-origin authentication works. Browsers block or partition cookies in embedded contexts. Applications that relied on hidden cross-site cookie calls are moving to top-level navigation and explicit token exchange. This reduces the number of credentialed CORS responses needed at all.

Security research continues to find reflection bugs in production APIs. The common pattern is a framework default that echoes origins combined with a credentials setting added later. Review both settings together. Automated tests should assert that no response combines a wildcard with the credentials header and that null origins are rejected. Keep those tests in continuous integration so a framework upgrade cannot reintroduce the issue.


## Extended discussion: credentials in different client types

Different clients attach credentials in different ways, and CORS treats them consistently. A browser fetch with `credentials: "include"` attaches cookies for the target origin. A browser fetch with an Authorization header attaches a token and is credentialed even without cookies. An XMLHttpRequest sets `withCredentials` to achieve the same effect. A command-line client attaches whatever the script chooses and ignores the CORS response entirely.

This consistency has an important consequence. A server cannot use CORS headers to decide whether a request is legitimate. The headers are returned after the server has already processed the request. They only influence whether the browser reveals the response to page script. Authentication must be checked from the cookie or token itself, using a vetted library and a server-side policy.

For bearer tokens, the preflight exchange is part of the flow. The browser asks whether the Authorization header is allowed before sending it. If the server does not list the header, the token never reaches the endpoint. This can look like an authentication failure even though the problem is CORS configuration. Inspect the network panel for an OPTIONS request before debugging token validation.

## Extended discussion: safe defaults for an API

A safe default is to emit no CORS headers at all. Most server-to-server APIs do not need browser cross-origin reads. Adding a header only when a specific client requires it keeps the policy small. When a browser client is added, record the reason and the exact origin in configuration. Review the entry when the client is retired.

For APIs that do need credentialed browser calls, wrap the header logic in a single function used by every route. The function should reject missing origins, reject null, check exact allowlist membership, and add Vary. It should never read a wildcard from configuration for a private route. A test can assert that the function is the only place where the header is set.

```python
# Illustrative central CORS decision function for a local lab.
ALLOWED = {"https://app.lab.test"}

def apply_credentialed_cors(response, origin):
    if not origin or origin == "null":
        return response
    if origin not in ALLOWED:
        return response
    response.headers["Access-Control-Allow-Origin"] = origin
    response.headers["Access-Control-Allow-Credentials"] = "true"
    response.headers["Vary"] = "Origin"
    response.headers["Cache-Control"] = "private"
    return response
```

Explain the function. It returns the response unchanged for untrusted origins. For a trusted origin it sets the exact allow header, the credentials flag, Vary, and private caching. Dependencies are a Python web framework response object. Expected output is a response with four headers for the trusted origin and none otherwise. Security implication: centralising the decision prevents a route from forgetting a check. A common error is applying the function before authentication so that unauthenticated responses also carry the headers. Verify order of execution in the lab.

## Extended discussion: incident response considerations

If a credentialed CORS misconfiguration is discovered in production, treat it as a potential data exposure. Determine which origins were allowed during the exposure window. Review access logs for requests carrying those origins. Identify whether authenticated responses were returned. If so, notify the appropriate response team and follow the organisation's disclosure process.

Rotation of session cookies may be appropriate if tokens could have been read. A CORS exposure reveals response bodies but not the cookie value itself, because HttpOnly cookies are not readable by script. Bearer tokens returned in a response body are different; those are exposed directly. Distinguish the two cases when assessing impact.

After remediation, retest with four cases: the trusted origin, an unknown origin, a lookalike origin, and null. Confirm that only the trusted origin receives the header. Then add the cases to continuous integration. A configuration error that was found once should never be possible to reintroduce silently.


## Final review points

Always evaluate the credentials header and the allow-origin header together. Either one alone tells you little. A specific origin without the credentials flag will not expose an authenticated body. The credentials flag with a reflected origin is a critical exposure. The credentials flag with a wildcard is rejected by the browser but still indicates a design error.

Include the preflight response in every review. A policy applied only to the real response produces client failures that tempt developers to loosen settings. The same exact origin and credentials flag should appear on both responses. Add a local test that sends an OPTIONS request with a custom header and asserts all expected headers before the real call is attempted.


## Closing summary for reviewers

The credentials header is a permission to expose an authenticated body. It never grants identity. Check it together with Allow-Origin: a specific origin is mandatory, a wildcard is invalid, and a reflected origin is critical. Check the preflight response as well as the real one. Check cache headers so that an authenticated response is not shared.

If a finding is confirmed, determine whether tokens were present in the body. HttpOnly cookies are not readable by script, but a bearer token returned in JSON is. That distinction drives the incident response. Rotate exposed tokens and keep session cookies HttpOnly. Retest with trusted, unknown, lookalike, and null origins after remediation.

## References

- [MDN: Access-Control-Allow-Credentials](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Allow-Credentials) — Mozilla. Accessed 2026-11-26.
- [Fetch Standard: CORS and credentials](https://fetch.spec.whatwg.org/#cors-protocol-and-credentials) — WHATWG. Accessed 2026-11-26.
- [W3C CORS specification](https://www.w3.org/TR/cors/) — W3C. Accessed 2026-11-26.
- [MDN: Request.credentials](https://developer.mozilla.org/en-US/docs/Web/API/Request/credentials) — Mozilla. Accessed 2026-11-26.
- [MDN: SameSite cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie#samesitesamesite-value) — Mozilla. Accessed 2026-11-26.
- [OWASP Cross-Origin Resource Sharing Misconfiguration](https://owasp.org/www-community/attacks/CORS_Misconfiguration) — OWASP. Accessed 2026-11-26.
- [PortSwigger: CORS vulnerabilities](https://portswigger.net/web-security/cors) — PortSwigger. Accessed 2026-11-26.
- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
