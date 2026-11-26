---
title: CORS Preflight Requests
aliases:
  - CORS Preflight
  - OPTIONS Preflight
tags:
  - web-security
  - browser
  - cors
  - http
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# CORS Preflight Requests

A preflight request is an OPTIONS request that a browser sends before a non-simple cross-origin request. It asks the server whether the intended method and headers are allowed. Only after a positive response does the browser send the real request. This note explains when preflight occurs, the exact headers exchanged, caching, failure modes, and security considerations. The overall protocol is in [[CORS-Architecture]].

> [!info]+ Key idea
>
> Preflight is a browser-side permission check. The browser sends OPTIONS with the intended method and headers, the server answers with a policy, and the browser either sends the real request or blocks it. CORS still does not authenticate the caller.

## Fundamentals

### When preflight happens

A cross-origin request triggers preflight when it uses a method outside GET, HEAD, or POST, or when it includes headers outside the safelist, or when its `Content-Type` is outside the three allowed values. A JSON request with `Content-Type: application/json` is the most common trigger. A request with an `Authorization` header also triggers preflight.

> [!important]+ Verified behavior
>
> The preflight request is sent by the browser, not by page script. The script sees only the final result. This is why a server must explicitly handle the OPTIONS method for any route that accepts non-simple cross-origin requests.

### Terminology

- Preflight request (the OPTIONS exchange).
- Actual request (the real request sent after approval).
- `Access-Control-Request-Method` (a preflight header naming the intended method).
- `Access-Control-Request-Headers` (a preflight header listing intended custom headers).
- `Access-Control-Max-Age` (a response header that caches the preflight result).
- Safelisted header (a header that does not trigger preflight).

## Technical internals

### The preflight exchange

The browser sends OPTIONS to the target URL. The request includes:

- `Origin`: the serialized requesting origin.
- `Access-Control-Request-Method`: the intended method, such as PUT.
- `Access-Control-Request-Headers`: a comma-separated list of non-safelisted headers.

The server responds with:

- `Access-Control-Allow-Origin`: an allowed origin or wildcard.
- `Access-Control-Allow-Methods`: a list of allowed methods.
- `Access-Control-Allow-Headers`: a list of allowed headers.
- `Access-Control-Allow-Credentials`: true if credentialed requests are allowed.
- `Access-Control-Max-Age`: the number of seconds to cache the result.

The diagram below shows the full exchange.

```mermaid
sequenceDiagram
  participant P as Page script
  participant B as Browser
  participant S as Server
  P->>B: fetch with PUT and custom header
  B->>S: OPTIONS with Origin and Request headers
  S->>B: 204 with Allow Origin Methods Headers
  B->>B: Check policy against intent
  B->>S: Actual PUT request
  S->>B: Response with CORS headers
  B->>P: Expose response to script
```

Read the diagram as two round trips. The first asks permission. The second carries the operation. Both responses must carry correct headers.

### Approval checks

The browser verifies several things.

1. The requesting origin is allowed by `Access-Control-Allow-Origin`.
2. The intended method appears in `Access-Control-Allow-Methods`.
3. Every requested header appears in `Access-Control-Allow-Headers`.
4. If credentials are involved, the origin is specific and `Access-Control-Allow-Credentials` is true.

If any check fails, the browser does not send the actual request. The script sees a network-style error. The server may never see the operation.

### Caching preflight results

`Access-Control-Max-Age` tells the browser how long it may reuse a preflight result. A longer value reduces OPTIONS traffic. A short value accommodates frequently changing policies. Browsers cap the value, so extremely large numbers have no effect. When the policy changes, clients may continue using a cached decision until it expires.

### Preflight and redirects

A preflight response that is a redirect is not followed for CORS purposes. The browser treats it as a failure. Servers should answer preflight directly with a successful status, commonly 204 No Content.

### Common failure modes

- The server returns 405 Method Not Allowed for OPTIONS.
- `Access-Control-Allow-Headers` omits a header the script sets.
- The allowed methods list omits the intended method.
- The response lacks `Vary: Origin` and a cache mixes policies.
- A credentialed request receives a wildcard origin.

## Security analysis

### Threat model

The attacker wants a browser to send a non-simple request with the user's credentials or to read a response. Preflight blocks many such requests unless the server approves them. A permissive preflight policy approves them.

### Impact

- Cross-origin writes with custom headers when policy is too broad.
- Exposure of responses when origin reflection is used.
- State changes performed with a victim's credentials if CSRF tokens are missing.
- Cache confusion when reflected responses lack `Vary: Origin`.

### Detection

1. Open browser developer tools and inspect the OPTIONS request.
2. Verify that each requested header is returned in the allow list.
3. Check that the server returns a success status for OPTIONS.
4. Test with a disallowed local origin and confirm the actual request is not sent.
5. Review `Access-Control-Max-Age` for excessive values.

> [!warning]+ Safety boundary
>
> Inspect only local servers and local pages. Do not send preflight probes to third-party APIs.

### Prevention principles

1. Implement OPTIONS handling for routes that need CORS.
2. Use an exact origin allowlist.
3. List only the methods and headers the application actually needs.
4. Never combine credentials with wildcard origins.
5. Add `Vary: Origin` when reflecting origins.
6. Keep preflight cache durations reasonable.

## Practical implementation

### Triggering a preflight locally

```javascript
// Page at http://127.0.0.1:8000 triggers preflight.
fetch("http://localhost:8100/api/item", {
  method: "PUT",
  headers: {
    "Content-Type": "application/json",
    "X-Lab-Token": "dummy",
  },
  body: JSON.stringify({id: 1}),
})
  .then((r) => console.log("status", r.status))
  .catch((e) => console.log("blocked", e.name));
```

Explain the code. PUT is not safelisted, and both the JSON content type and the custom header trigger preflight. Dependencies are two local servers. Expected output is an OPTIONS request followed by the PUT if approved. Security implication: a missing allow header blocks the request before it reaches application logic. A common error is assuming the server can ignore OPTIONS. Verify by inspecting the network panel.

### Handling preflight in Flask

```python
# Illustrative preflight handler for a local lab.
from flask import Flask, make_response, request

app = Flask(__name__)
ALLOWED = {"http://127.0.0.1:8000"}

@app.route("/api/item", methods=["OPTIONS", "PUT"])
def item():
    if request.method == "OPTIONS":
        origin = request.headers.get("Origin")
        if origin not in ALLOWED:
            return make_response("", 403)
        response = make_response("", 204)
        response.headers["Access-Control-Allow-Origin"] = origin
        response.headers["Access-Control-Allow-Methods"] = "PUT"
        response.headers["Access-Control-Allow-Headers"] = "Content-Type, X-Lab-Token"
        response.headers["Access-Control-Max-Age"] = "600"
        response.headers["Vary"] = "Origin"
        return response
    return {"status": "updated"}
```

Explain the code. The handler checks the origin against an exact allowlist. It returns 204 with the required headers. The header list matches what the script actually sends. `Max-Age` caches the decision for ten minutes. `Vary` protects caches. Dependencies are Flask 3.x. Expected output is a successful preflight and PUT. Security implication: a narrow policy reduces exposure. A common error is using `*` for allowed headers. Verify by adding a new custom header and confirming the preflight fails until it is listed.

### Inspecting the preflight with curl

```bash
curl -sS -i -X OPTIONS http://localhost:8100/api/item \
  -H "Origin: http://127.0.0.1:8000" \
  -H "Access-Control-Request-Method: PUT" \
  -H "Access-Control-Request-Headers: content-type,x-lab-token"
```

Purpose: the command simulates a preflight exchange. Prerequisites are the local Flask server. Expected output is a 204 status with allow headers. Security implication: this makes the browser's hidden request visible for debugging. A common error is testing only the real request. Verify that each header appears in the response.

## Advanced topics

### Preflight and API gateways

API gateways often handle CORS centrally. Configure the gateway to answer OPTIONS before requests reach backend services. Ensure that the gateway's policy matches the backend's expectations. A mismatch can cause a preflight to succeed while the real request is rejected by the backend.

### Performance considerations

Preflight adds a round trip. For high-volume applications, this matters. Reduce it by designing requests that are simple where appropriate, by using a reasonable `Access-Control-Max-Age`, and by handling OPTIONS efficiently at the edge. Do not weaken the policy only to avoid preflight.

### Relationship to credentialed requests

A credentialed non-simple request needs both a valid preflight and a valid credentialed response policy. The preflight response must include a specific origin and `Access-Control-Allow-Credentials: true`. [[Access-Control-Credentials]] covers the response header.

## Common mistakes and misconceptions

1. Believing the script sends OPTIONS. The browser sends it.
2. Returning 405 for OPTIONS and wondering why fetch fails.
3. Listing only some of the custom headers used by the client.
4. Allowing all headers to avoid debugging.
5. Following a redirect in a preflight response.

## Summary

Preflight is an OPTIONS request that checks whether a non-simple cross-origin request is allowed. It carries the intended method and headers. The server returns a policy with allowed origins, methods, and headers. The browser sends the real request only after approval. Handle OPTIONS correctly, use exact allowlists, and cache decisions carefully.


## Review questions with worked answers

Question one. Which component sends the preflight request? The browser sends it. Page script only calls fetch or XMLHttpRequest. This matters because a developer cannot inspect the preflight from JavaScript; they must use the browser network panel or a server log.

Question two. When does preflight occur? When the method is not GET, HEAD, or POST, when a non-safelisted header is set, or when the content type is outside the three allowed values. A JSON POST is the most common example because application/json is not safelisted.

Question three. What does Access-Control-Request-Method contain? The method the script intends to use, such as PUT. The server should compare it with its own allowlist of methods rather than echoing it.

Question four. What does Access-Control-Request-Headers contain? A comma-separated list of the non-safelisted headers the script wants to send. The server must return each allowed header in Access-Control-Allow-Headers. A missing header causes the browser to reject the preflight.

Question five. Why should the server return a success status for OPTIONS? Because a redirect or an error status causes the browser to treat the preflight as failed. A 204 No Content response is common. The server should answer directly without forwarding the request.

Question six. Does the preflight request include credentials? Normally no. The browser omits credentials from the OPTIONS request. However, the response must still indicate that credentialed requests are supported if the actual request will use them. This asymmetry causes many configuration mistakes.

Question seven. What does Access-Control-Max-Age do? It tells the browser how long it may reuse the preflight answer. A longer value reduces traffic. A short value lets policy changes take effect quickly. Browsers cap the value.

Question eight. What happens if the preflight response lacks Allow-Origin? The browser blocks the actual request. The server never sees the operation. This is different from a simple request, where the server sees the request but the browser hides the response.

## Extended scenario: adding a custom header to an API call

A team adds a header named X-Request-Id to every request from a single-page application. Immediately, all cross-origin calls fail. The cause is preflight: the new header is not safelisted. The browser sends OPTIONS listing the header. The server does not include it in Access-Control-Allow-Headers, so the actual request is never sent.

The fix has two parts. The server adds the specific header to its allow list. The client confirms that it does not include other unnecessary custom headers. A broader fix that allows every header would work but increases exposure. Prefer the narrow list.

```python
# Illustrative narrow preflight policy for a local lab.
ALLOWED_HEADERS = {"content-type", "x-request-id"}

def preflight_headers(requested):
    names = {h.strip().lower() for h in requested.split(",")} if requested else set()
    if not names.issubset(ALLOWED_HEADERS):
        return None
    return ", ".join(sorted(names))
```

Explain the code. The function lowercases header names because HTTP header names are case-insensitive. It rejects any requested header outside the allowlist. Dependencies are Python 3.11. Expected output is a comma-separated list or None. Security implication: a narrow list prevents a client from smuggling unexpected headers through CORS. A common error is comparing with original case. Verify with mixed-case input in the lab.

## Extended scenario: preflight at an API gateway

An API gateway terminates CORS handling for many backend services. The gateway answers OPTIONS and returns a broad policy. Backend services do not emit CORS headers. This works until one backend changes its accepted headers. The gateway policy now allows a header the backend rejects, producing a confusing failure.

Keep the gateway policy in sync with backend capabilities. Generate it from the same API description that defines routes, or add a contract test. The gateway should return exact origins and methods. Where possible, answer OPTIONS at the edge and never forward it. This reduces load and gives one place to audit.

## Extended scenario: caching preflight decisions

A long Max-Age improves performance but delays policy changes. If a trusted origin is removed from the allowlist, clients that cached the preflight result may continue sending requests until the cache expires. Choose a duration that balances traffic and responsiveness. During an incident, reduce the value and redeploy so that revoked origins stop working quickly.

Browsers cap the maximum value, so an extremely large number gives no benefit. It can also mislead operators who assume the cache lasts that long. Document the effective cap in your platform notes and verify with the browser in a lab.

## Final notes

Preflight is a permission step, not an authentication step. The server returns a public policy that the browser enforces. The actual request still needs normal authentication and authorization. Treat a passing preflight as evidence of correct configuration only. It says nothing about whether the caller may perform the operation.


## Extended scenario: narrowing a permissive policy

A preflight handler returns allow methods for every method and allow headers for every requested header. A review finds this after a penetration test. The fix narrows both lists to the methods and headers the front end actually uses. The team adds a test that sends an unexpected header and asserts the preflight fails.

Narrow lists reduce the chance that a compromised page can perform privileged operations with a victim's credentials. They also make the API contract explicit. When a legitimate new header is needed, it is added deliberately.

## Extended scenario: preflight and authentication

A preflight request does not carry credentials. Some developers add an authentication check to the OPTIONS handler and reject unauthenticated preflights. That breaks the flow because the browser does not send the token before approval. Allow preflight without authentication, but return a policy that only the intended origins can use. Authenticate the real request.

## Extended scenario: OPTIONS at the edge

A gateway answers OPTIONS for all routes. It returns the same policy for public and private endpoints. A private endpoint then receives a real request that fails authorization. The preflight success is not a vulnerability; the policy only concerns browser reads. Keep the edge policy aligned with which origins need access.

## Extended scenario: cache invalidation

A preflight result is cached for ten minutes. During an incident, an administrator removes a trusted origin. Clients that cached the result can continue for up to ten minutes. Lower Max-Age during the incident and redeploy. Plan the value with revocation in mind, not only performance.

## Extended scenario: verifying with curl

A tester sends an OPTIONS request with a method and header list. The response shows what the browser would see. This is more reliable than guessing from client behavior. Repeat with a disallowed origin and confirm the response lacks the required headers. Keep all tests on local hosts.

## Final checklist

Preflight is a permission step sent by the browser. Answer OPTIONS with success, exact origin, narrow methods and headers, and credentials when needed. Keep preflight and real responses consistent. Do not authenticate preflight. Cache with a revocable duration.


## Final note on the permission step

Preflight is an OPTIONS request sent by the browser. It carries the intended method and headers. The server returns a policy with an exact origin, allowed methods, allowed headers, and the credentials flag when needed. The browser sends the real request only after approval. A preflight is not authentication.

Answer OPTIONS with success rather than a redirect or an error. Do not authenticate the preflight because it carries no credentials. Keep methods and headers narrow and cache with a revocable duration. Cite the Fetch Standard, MDN for the preflight headers, RFC 9110 for OPTIONS, and OWASP, and record the access date for each.


## Closing paragraph

Preflight exists so a browser can ask before sending a request that has new capabilities. It is a permission step, never an authentication step. Answer OPTIONS with success, an exact origin, and narrow methods and headers. Do not authenticate the preflight because it carries no credentials. Keep the cache duration revocable. When a request fails, look for the OPTIONS exchange first. Cite the Fetch Standard, MDN, RFC 9110, and OWASP above, and record the access date for each. This completes the preflight description.


## Last note on the permission step

Preflight is a permission step that the browser performs on behalf of script. It sends OPTIONS with the intended method and headers. The server answers with an exact origin, allowed methods, allowed headers, and the credentials flag when needed. Only after that approval does the browser send the real request. A preflight is not authentication. It carries no credentials and it does not identify a caller.

Answer OPTIONS with a success status. A redirect or an error makes the browser treat the permission as denied. Do not put an authentication check on the preflight handler, because the token has not been sent yet. Keep the method and header lists narrow so a compromised page cannot use a victim's session for unexpected operations. Cache the result with a duration that can be revoked during an incident.

When debugging, inspect the OPTIONS exchange before the real request. A missing Allow-Headers entry for a custom header is one of the most common causes of a failing integration. A broader allow list fixes the symptom but weakens the policy. Add the specific header instead. Cite the Fetch Standard, MDN for the preflight headers, RFC 9110 for the OPTIONS method, and OWASP above. Record the access date for each source.

## References

- [Fetch Standard: CORS-preflight fetch](https://fetch.spec.whatwg.org/#cors-preflight-fetch) — WHATWG. Accessed 2026-11-26.
- [W3C CORS specification](https://www.w3.org/TR/cors/) — W3C. Accessed 2026-11-26.
- [MDN: Preflight request](https://developer.mozilla.org/en-US/docs/Glossary/Preflight_request) — Mozilla. Accessed 2026-11-26.
- [MDN: Access-Control-Allow-Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Allow-Methods) — Mozilla. Accessed 2026-11-26.
- [MDN: Access-Control-Allow-Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Allow-Headers) — Mozilla. Accessed 2026-11-26.
- [MDN: Access-Control-Max-Age](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Max-Age) — Mozilla. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics, OPTIONS method](https://www.rfc-editor.org/rfc/rfc9110) — IETF. 2022. Accessed 2026-11-26.
- [PortSwigger: CORS and preflight](https://portswigger.net/web-security/cors) — PortSwigger. Accessed 2026-11-26.
