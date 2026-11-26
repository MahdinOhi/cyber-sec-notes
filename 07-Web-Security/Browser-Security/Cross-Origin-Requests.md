---
title: Cross-Origin Requests
aliases:
  - Cross Origin Requests
  - Cross-Origin Fetch
tags:
  - web-security
  - browser
  - cors
  - http
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Cross-Origin Requests

A cross-origin request is a request whose target origin differs from the origin of the page that initiated it. Browsers send many such requests every day. Some are readable by script, and some are not. This note explains how requests are classified, what headers the browser adds, how responses are exposed, and why CORS is not authentication.

> [!info]+ Key idea
>
> A browser may send a cross-origin request while still hiding its response from script. CORS is a server opt-in that lets the browser expose the response. It controls what script can read, not what the server should allow.

## Fundamentals

### Kinds of cross-origin requests

Cross-origin requests appear in several forms.

- Embedded resources loaded by `img`, `script`, `link`, `video`, and `font` tags.
- Form submissions with a `action` pointing to another origin.
- Navigation to another origin through links or redirects.
- Fetch and XMLHttpRequest calls initiated by script.
- WebSocket connections.
- Requests made by service workers.

Each form has different rules. Embedded resources are usually allowed but exposed as opaque data. Fetch calls are subject to CORS. Navigations are allowed but the new document becomes a separate origin.

> [!note+] Related notes
>
> [[CORS-Architecture]] explains the decision process. [[CORS-Simple-Requests]] and [[CORS-Preflight-Requests]] explain the two request classes. [[Same-Origin-Policy]] gives the underlying rule.

### The Origin header

For cross-origin requests, the browser adds an `Origin` header that contains the serialized origin of the initiator. The server can use it to decide whether to allow the request. The header is not a proof of identity because non-browser clients can set arbitrary values. It is useful as a hint and for browser-driven defenses.

Some requests omit the `Origin` header, including same-origin GET requests in some cases and certain navigations. Servers must handle absence safely.

### Terminology

- Initiator origin (the origin of the page that started the request).
- Target origin (the origin of the resource).
- Simple request (a request that meets specific method and header constraints).
- Preflight (a preliminary request that asks permission before the real one).
- Opaque response (a response the browser can use but script cannot inspect).
- Credentialed request (a request that includes cookies or authorization credentials).

## Technical internals

### Request classification

The browser classifies a fetch request as simple or as requiring preflight. The classification depends on the method, the headers, and the request body content type. Simple requests are sent directly. Non-simple requests trigger a preflight request first. [[CORS-Simple-Requests]] gives the exact criteria.

The diagram below shows the decision path.

```mermaid
flowchart TD
  Script["Script calls fetch"] --> Class{"Simple request"}
  Class -->|yes| Direct["Send direct request"]
  Class -->|no| Preflight["Send OPTIONS preflight"]
  Preflight --> Check{"Server approves"}
  Check -->|no| Block["Block real request"]
  Check -->|yes| Real["Send real request"]
  Direct --> Resp["Receive response"]
  Real --> Resp
  Resp --> Header{"Allow Origin matches"}
  Header -->|yes| Expose["Expose to script"]
  Header -->|no| Opaque["Hide response body"]
```

Read the diagram as two gates. The first gate decides whether a preflight is needed. The second gate decides whether the response is readable. A request can reach the server and still be hidden from script.

### What the server sees

The server receives the real request for a simple cross-origin fetch. For a non-simple request, it first receives an OPTIONS method request with headers such as `Access-Control-Request-Method` and `Access-Control-Request-Headers`. It responds with allowed methods, headers, and origins. Only then does the browser send the real request.

This means a server must implement CORS responses for the OPTIONS method. A common error is returning a 405 for OPTIONS, which blocks every non-simple request.

### What script sees

For a same-origin request, script can read status, headers, and body. For a cross-origin request without a matching CORS policy, script receives a network-like error when it tries to read the body. The response may still be present in the browser cache or used as an image. For a request with credentials, additional rules apply; see [[Credentialed-Requests]].

### Embedded resources

An `img` element can load an image from any origin. The browser displays it. Script cannot read the image pixels unless CORS is enabled with the `crossorigin` attribute and the server allows the origin. This is why a tracking pixel works without CORS: the request is sent, and the server records it. The page cannot inspect the response body.

### Redirects

A cross-origin fetch that follows a redirect may change origin. Browsers re-run CORS checks at each step. A redirect to an origin that does not allow CORS causes the response to be hidden. Servers should avoid relying on redirect chains for CORS-sensitive flows.

## Security analysis

### Threat model

The attacker wants to read a cross-origin response or to cause a state change using the user's credentials. The first is a CORS misconfiguration problem. The second is a cross-site request forgery problem. Browsers treat them differently.

### Impact

- Data theft when a server allows an attacker origin through CORS.
- Unauthorized state changes when cookies are sent automatically.
- Information leakage through response status or timing even when the body is hidden.
- Bypass of client-side controls when a server trusts the Origin header.

### Detection

1. Inspect responses to cross-origin requests for CORS headers.
2. Confirm that sensitive endpoints require authorization beyond origin checks.
3. Test simple and non-simple requests from a local page.
4. Check that CSRF tokens are required for state changes.
5. Verify that credentialed CORS uses an explicit origin.

> [!warning]+ Safety boundary
>
> Use local servers on different ports. Do not send cross-origin probes to systems you do not own.

### CORS is not authentication

CORS is a browser mechanism that controls read access by script. It is not a server-side access control decision.

Three reasons demonstrate this.

1. A non-browser client such as `curl` ignores CORS entirely and can read any response it is authorized to receive.
2. The Origin header is supplied by the client and can be forged outside a browser.
3. CORS headers are returned by the server to the browser; they do not authenticate the caller.

Therefore, every endpoint must enforce authentication and authorization on the server. CORS only decides whether the browser shares a response with page script. A permissive CORS policy can expose data that the server would otherwise return only to legitimate browser contexts, but removing CORS does not make an endpoint secure. See [[Secure-CORS-Configuration]].

### Prevention principles

1. Enforce authorization on the server for every endpoint.
2. Configure CORS with an explicit origin allowlist.
3. Do not rely on the Origin header as the only check.
4. Use CSRF tokens and SameSite cookies for state changes.
5. Avoid exposing sensitive data in responses to unauthenticated callers.

## Practical implementation

### A simple cross-origin fetch in the browser

```javascript
// Page at http://127.0.0.1:8000.
fetch("http://localhost:8100/public.json")
  .then((response) => response.json())
  .then((data) => console.log("received", data))
  .catch((error) => console.log("read blocked", error));
```

Explain the code. The request reaches the server at a different origin. The browser hides the body unless the server returns a matching `Access-Control-Allow-Origin` header. Dependencies are two local servers. Expected output is either parsed data or a read error. Security implication: the request still occurred, so server logging shows it. A common error is assuming a browser error means the server saw nothing. Verify by checking the target server's local log.

### A CORS-enabled response in Flask

```python
# Illustrative explicit CORS response for a local lab.
from flask import Flask, jsonify, request

app = Flask(__name__)
ALLOWED = "http://127.0.0.1:8000"

@app.get("/public.json")
def public_data():
    response = jsonify({"status": "ok"})
    origin = request.headers.get("Origin")
    if origin == ALLOWED:
        response.headers["Access-Control-Allow-Origin"] = ALLOWED
        response.headers["Vary"] = "Origin"
    return response
```

Explain the code. The server adds the CORS header only for the exact allowed origin. The `Vary: Origin` header tells caches to key responses by origin, which prevents one origin's response from being served to another. Dependencies are Flask 3.x. Expected output is a JSON response with the header for the allowed origin. Security implication: reflecting arbitrary origins is dangerous; see [[Wildcard-Origin-Risks]]. A common error is omitting `Vary` when using caching. Verify with two different local origins.

### Server-side enforcement regardless of CORS

```python
# Secure authorization check independent of browser CORS.
def read_account(account_id: int, session_user: int):
    owner = lookup_owner(account_id)
    if owner != session_user:
        raise PermissionError("not authorized")
    return fetch_account(account_id)
```

Purpose: the function checks authorization from server-side identity, not from the Origin header. A `curl` client or a browser both fail the same check. Dependencies are Python 3.11 and a local data stub. Expected output is the account or an error. Security implication: this is the real security boundary. A common error is treating a CORS header as an authorization decision. Verify by calling the endpoint with a local script and a mismatched identity.

## Advanced topics

### Timing and side channels

Even when the body is hidden, an attacker may infer information from response timing, status codes, or cache behavior. Server logs can also leak through error differences. Treat hidden responses as only a partial defense. Avoid placing sensitive differences in observable metadata.

### Service workers

A service worker can intercept requests from its origin and respond with cached data. Cross-origin requests intercepted by a service worker still follow CORS rules for the page. A compromised service worker is powerful within its origin, so registration must be controlled.

### WebSocket origin checks

WebSocket handshakes include an `Origin` header. Browsers do not apply CORS to WebSocket data frames. Servers must validate the `Origin` header and authenticate the connection themselves. Treat the header as a hint, not proof.

## Common mistakes and misconceptions

1. Believing CORS protects an endpoint from non-browser clients.
2. Assuming a blocked fetch means the server never received the request.
3. Treating the Origin header as authentication.
4. Forgetting that embedded resources can be sent without CORS.
5. Ignoring redirects that change origin mid-request.

## Summary

Cross-origin requests are common and fall into embedded, navigational, and scripted categories. The Origin header identifies the initiator. CORS decides whether the browser exposes a response to script. It is not authentication and not server-side access control. Enforce authorization on the server, configure CORS precisely, and pair cookie-based state changes with CSRF defenses.


## Review questions with worked answers

Question one. Does the Same-Origin Policy block cross-origin requests? Usually no. It blocks script from reading many cross-origin responses. Requests from tags and forms are common and allowed.

Question two. What is the difference between a blocked response and a blocked request? A blocked response means the server processed the request and the browser hid the result. A blocked request means a preflight failed and the operation was never sent.

Question three. Why can a tracking pixel work without CORS? Because the image request is sent and the server records it. The page does not need to read the response body.

Question four. Why is the Origin header not proof of identity? Because non-browser clients can set it arbitrarily. It is useful as a hint for browser-driven defenses, not for authentication.

Question five. What is a credentialed request? One that carries cookies, authorization headers, or client certificates. It has stricter CORS rules.

Question six. What does CORS not protect? It does not protect against state changes, non-browser clients, or broken server authorization.

## Extended scenario: an unexpected data leak

A tester observes that an endpoint returns user data to any caller with a valid session cookie. The endpoint has no CORS headers. The tester concludes that the data is safe from cross-origin script. That conclusion is wrong if the server returns a permissive header on a different route that proxies the same data, or if a cache is misconfigured. Review the whole path: front end, gateway, proxy, and origin.

Now suppose the endpoint does return a wildcard header. A page at an attacker origin can fetch it while the victim is logged in. The browser attaches the cookie and exposes the body. The finding maps to A01 Broken Access Control in the 2025 Top 10 because the practical effect is an authorization exposure. Fix both the header and any missing server-side check.

```python
# Illustrative safe endpoint pattern for a local lab.
def read_profile(session_user, requested_user):
    if session_user != requested_user:
        raise PermissionError("not authorized")
    return fetch_profile(requested_user)
```

Explain the code. The function enforces ownership from server-side identity. Dependencies are Python 3.11 and a data stub. Input is the session user and the requested user. Output is the profile or an error. Security implication: this check works regardless of browser headers. A common error is trusting an origin or a client-supplied user identifier. Verify with local dummy sessions.

## Extended scenario: observing hidden responses

A fetch from a disallowed origin produces a console error about CORS. The developer assumes no request was sent. Check the server access log. Most likely the request arrived and was processed. This matters for state-changing endpoints and for side effects such as logging, counters, or webhooks.

To observe this in a lab, run a local server that logs each request and a local page that fetches it cross-origin. Compare the browser console with the server log. The lesson is durable: hide the response does not mean prevent the action.

## Extended scenario: WebSockets and other protocols

CORS applies to fetch and XMLHttpRequest, not to WebSocket data frames. A WebSocket handshake includes an Origin header, but the browser does not enforce a CORS policy on the connection. Servers must validate the origin themselves and authenticate the connection. Treat the origin value as a hint that can be forged by non-browser clients.

Service workers can intercept requests from their own origin. A cross-origin response delivered to a service worker context still follows CORS rules for the page. Keep registration of service workers controlled, because a worker with broad caching can extend the impact of a page compromise.

## Final notes

Cross-origin requests are a normal part of the web. The browser allows sending in many cases and controls reading. CORS is the controlled exception that exposes responses. Never treat it as a security boundary on the server. Enforce authorization, use exact origin policies, and protect state changes with tokens and SameSite cookies.

## Note on verification

Commands and code use localhost and dummy values in an authorized lab. They were not executed against production.


## Extended scenario: classifying browser traffic in a lab

A tester builds a local page that triggers four kinds of cross-origin traffic: an image tag, a form submission, a fetch with default credentials, and a fetch with credentials included. The server logs each request with its Origin header and cookie presence. The tester records which responses the page can read.

The image and form requests arrive without the page reading a body. The default fetch sends no cookies and cannot read the body without CORS. The credentialed fetch sends cookies but still cannot read without the correct headers. The result is a concrete demonstration that sending and reading are separate decisions.

## Extended scenario: redirects that change origin

A fetch to origin A returns a redirect to origin B. The browser re-evaluates CORS at the new origin. If B lacks an allow header, the body is hidden. A tester who inspects only A's response will misdiagnose the problem. Check the full redirect chain in the network panel.

## Extended scenario: server-side logging of hidden responses

An endpoint returns a response to a disallowed origin. The browser hides it. The server logged a 200. A report that says the request was blocked is wrong. State that the request was processed but the response was not exposed. This wording matters for state-changing endpoints and for incident response.

## Extended scenario: non-browser clients

A command-line client calls the same endpoint with no Origin header. It reads the body. CORS does nothing. This is the clearest proof that CORS is not authentication. The endpoint needs a session or token check. If a report cites CORS as the protection for data, correct it.

## Extended scenario: protocol differences

WebSocket connections are not governed by CORS frames. The handshake carries an Origin header that the server should validate. The server must also authenticate the connection. Service workers intercept requests for their own origin but do not bypass CORS for cross-origin fetches. Keep these differences in mind when designing tests.

## Final checklist

Classify each request by method, headers, credentials, and whether script reads the body. Check the Origin header in server logs. Check CORS headers on both preflight and real responses. Enforce server authorization for every endpoint. Protect writes with tokens and SameSite cookies.


## Final note on reading and sending

A browser can send a cross-origin request while hiding its response. This is the central fact of cross-origin security. Embedded resources work, forms submit, and fetch calls reach servers. CORS decides whether script reads the body. The Origin header is a hint, not proof of identity, because non-browser clients can set it.

Enforce authentication and authorization on the server for every endpoint. Protect state changes with SameSite cookies and CSRF tokens. Do not treat a browser error as evidence that no request occurred. Cite MDN, the Fetch Standard, the W3C CORS document, and OWASP, and record the access date for each.


## Closing paragraph

Cross-origin requests are normal. The browser sends them and decides what script may read. Confusing sending with reading causes most of the mistakes in this area. Check server logs to see what arrived. Check response headers to see what was exposed. Enforce authorization on the server regardless of either. Protect writes with tokens and SameSite cookies. Cite MDN, the Fetch Standard, the W3C CORS document, and OWASP above, and record the access date for each. This completes the cross-origin request description.

## References

- [MDN: Cross-Origin Resource Sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) — Mozilla. Accessed 2026-11-26.
- [Fetch Standard](https://fetch.spec.whatwg.org/) — WHATWG. Accessed 2026-11-26.
- [WHATWG HTML Living Standard: cross-origin text](https://html.spec.whatwg.org/multipage/) — WHATWG. Accessed 2026-11-26.
- [W3C CORS specification](https://www.w3.org/TR/cors/) — W3C. Accessed 2026-11-26.
- [MDN: Origin header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Origin) — Mozilla. Accessed 2026-11-26.
- [OWASP Cross-Origin Resource Sharing Misconfiguration](https://owasp.org/www-community/attacks/CORS_Misconfiguration) — OWASP. Accessed 2026-11-26.
- [PortSwigger: Cross-origin resource sharing](https://portswigger.net/web-security/cors) — PortSwigger. Accessed 2026-11-26.
- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
