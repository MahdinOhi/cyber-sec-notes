---
title: CORS Simple Requests
aliases:
  - Simple CORS Requests
  - CORS-safelisted Requests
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

# CORS Simple Requests

A simple request is a cross-origin request that meets a specific set of constraints. The browser sends it directly without a preflight. The response is still hidden from script unless CORS headers allow the origin. This note defines the criteria, explains why they exist, shows examples, and describes the risks that simple requests create. The broader protocol is in [[CORS-Architecture]].

> [!info]+ Key idea
>
> A simple request skips preflight but does not skip CORS. The browser sends the request, then checks the response headers before exposing the result to script. Forms are simple requests, which is why cross-site request forgery exists.

## Fundamentals

### The criteria

A request is simple when all of the following hold.

1. The method is GET, HEAD, or POST.
2. The only headers set by script are CORS-safelisted request headers.
3. The `Content-Type` value is one of `application/x-www-form-urlencoded`, `multipart/form-data`, or `text/plain`.
4. No readable stream is used in a way that triggers preflight.
5. Certain other conditions from the Fetch Standard, such as restrictions on `Range`, are satisfied.

If any condition fails, the request is not simple and the browser performs a preflight; see [[CORS-Preflight-Requests]].

### CORS-safelisted headers

The safelisted request headers are a small set that browsers allow without preflight. They include `Accept`, `Accept-Language`, `Content-Language`, `Content-Type` with the restricted values, `Range` in limited forms, and a few others defined by the specification. Custom headers such as `X-API-Key` or `Authorization` are not safelisted and trigger preflight.

> [!important]+ Verified criteria
>
> The exact list of safelisted headers and conditions is defined in the Fetch Standard. Implementations may add new entries over time. Always check the current specification before relying on a header being safelisted.

### Why the category exists

The criteria historically matched requests that a browser could already send through simple mechanisms such as HTML forms and image tags. Because those requests were possible before CORS, allowing them directly did not introduce a new capability. More powerful requests require explicit permission through preflight.

### Terminology

- CORS-safelisted method (GET, HEAD, or POST).
- CORS-safelisted request header (a header allowed without preflight).
- Direct request (a request sent without a preliminary OPTIONS call).
- Preflight (the OPTIONS exchange used for non-simple requests).
- Form submission (a simple request that can change server state).

## Technical internals

### Request flow

The browser adds an `Origin` header to a cross-origin fetch even for simple requests. It sends the request immediately. The server processes it and returns a response. The browser then checks `Access-Control-Allow-Origin`. If the value matches the page's origin or is the wildcard for a non-credentialed request, the body is exposed to script. Otherwise, script receives an error while the server has already processed the request.

The diagram below shows the sequence.

```mermaid
sequenceDiagram
  participant P as Page script
  participant B as Browser
  participant S as Server
  P->>B: fetch GET cross-origin
  B->>B: Classify as simple
  B->>S: GET with Origin header
  S->>B: Response with CORS headers
  B->>B: Check Allow-Origin
  B->>P: Expose body or raise error
```

Read the sequence as one round trip. There is no preflight. The server sees the real request before any permission decision about reading is enforced.

### Examples of simple and non-simple requests

| Request | Simple | Reason |
|---|---|---|
| `fetch(url)` with GET | Yes | GET is safelisted |
| `fetch(url, {method: "POST"})` with text/plain body | Yes | Method and content type allowed |
| HTML form POST with urlencoded body | Yes | Legacy-compatible form |
| `fetch(url, {method: "PUT"})` | No | PUT is not safelisted |
| `fetch(url, {headers: {"X-Token": "1"}})` | No | Custom header not safelisted |
| `fetch(url, {headers: {"Authorization": "Bearer x"}})` | No | Authorization not safelisted |
| JSON POST with `Content-Type: application/json` | No | Content type not safelisted |

The JSON case surprises many learners. A typical application programming interface (API) call with JSON triggers preflight because `application/json` is not one of the three allowed values.

### Forms are simple requests

An HTML form can submit a cross-origin POST with a urlencoded body. The browser sends cookies for the target site if cookie rules allow. The response is not readable by the attacker's script, but the state change occurs on the server. This is cross-site request forgery. Defenses include SameSite cookies, synchronizer tokens, and origin checks. [[Cross-Origin-Requests]] explains why CORS cannot fix this.

### Credentialed simple requests

A simple request may include cookies when the `credentials` option is set to `include` or when a form submits. To expose the response, the server must return a specific `Access-Control-Allow-Origin` value and `Access-Control-Allow-Credentials: true`. The wildcard is not accepted with credentials. See [[Credentialed-Requests]].

## Security analysis

### Threat model

The attacker wants to send a state-changing request from a victim's browser or to read a cross-origin response. Simple requests make the first goal easy because forms and scripted GET requests need no preflight. The second goal requires a permissive CORS response.

### Impact

- State changes through cross-site request forgery.
- Data reads when a server returns a broad CORS policy.
- Information leakage through side effects that the server performs even when the response is hidden.
- Cache poisoning when a reflected CORS response is cached without `Vary: Origin`.

### Detection

1. Inspect the browser network panel for an OPTIONS request. Its absence indicates a simple request.
2. Check the `Origin` header on cross-origin requests.
3. Review response headers for `Access-Control-Allow-Origin`.
4. Test whether state-changing GET endpoints exist. They are especially dangerous because an image tag can trigger them.
5. Verify that `Vary: Origin` is set when reflection is used.

> [!warning]+ Safety boundary
>
> Test only local servers. Do not send forged form posts to real applications.

### Prevention principles

1. Do not change state on GET requests.
2. Require CSRF tokens for state-changing simple requests.
3. Use SameSite cookies to limit cross-site sending.
4. Configure CORS with an exact origin allowlist.
5. Add `Vary: Origin` for reflected responses.
6. Validate the Origin header as a secondary defense, not as authentication.

## Practical implementation

### A simple request from a local page

```javascript
// Page at http://127.0.0.1:8000 sends a simple GET.
fetch("http://localhost:8100/message")
  .then((response) => response.text())
  .then((text) => console.log("body", text))
  .catch((error) => console.log("read blocked", error));
```

Explain the code. GET is safelisted, so no preflight occurs. The browser adds the Origin header and sends the request. The body is exposed only if the server allows the origin. Dependencies are two local servers. Expected output is the text or a blocked-read error. Security implication: the server processed the request either way. A common error is assuming no preflight means no CORS check. Verify by checking the target server log.

### A non-simple JSON request for contrast

```javascript
// This triggers a preflight because of Content-Type.
fetch("http://localhost:8100/api", {
  method: "POST",
  headers: {"Content-Type": "application/json"},
  body: JSON.stringify({value: 1}),
});
```

Purpose: the `application/json` content type is not safelisted, so the browser sends OPTIONS first. Dependencies are the local servers. Expected output is a preflight exchange in the network panel followed by the real request if approved. Security implication: the server must handle OPTIONS correctly. A common error is omitting `Access-Control-Allow-Headers: Content-Type`. Verify by inspecting the network requests in the lab.

### A CORS response for a simple request

```http
HTTP/1.1 200 OK
Content-Type: application/json
Access-Control-Allow-Origin: http://127.0.0.1:8000
Vary: Origin
```

Explain the response. The header names one exact origin. `Vary: Origin` prevents cache confusion. The browser exposes the body to script from that origin only. Expected output is readable data from the allowed page. Security implication: reflecting an arbitrary origin would expose data to any site. A common error is using a wildcard with credentials. Verify with a second local origin and confirm the body is hidden.

## Advanced topics

### Legacy compatibility

The simple request category exists because browsers could already send these requests before CORS. Changing them would break existing sites. This historical reason explains why the rules look arbitrary. It also explains why form-based cross-site request forgery remains possible.

### Range requests and newer headers

The Fetch Standard has adjusted the safelist over time, including limited handling of the `Range` header. Because the list evolves, developers should not build security around a header being safelisted. Treat any custom header as preflighted.

### Relationship to security headers

Cross-Origin Resource Policy and Cross-Origin Read Blocking can prevent a simple request from delivering certain cross-origin bodies to a renderer, even before CORS is considered. These are defense-in-depth mechanisms described in [[Site-Isolation]].

## Common mistakes and misconceptions

1. Thinking simple requests are safe requests. They can change state.
2. Assuming no preflight means no CORS check. The response is still gated.
3. Believing `application/json` is simple. It is not.
4. Using GET for state changes because it is easy to call.
5. Reflecting every Origin header into the allow header.

## Summary

Simple cross-origin requests use safelisted methods and headers and are sent without preflight. The browser adds the Origin header and checks the response before exposing it to script. Forms are simple requests, which is the basis of cross-site request forgery. Use CSRF tokens, SameSite cookies, exact CORS allowlists, and `Vary: Origin`.


## Review questions with worked answers

Question one. What are the three safelisted methods? GET, HEAD, and POST. Other methods trigger preflight. A server that accepts only these methods still needs CORS headers for cross-origin reads.

Question two. Which content types keep a request simple? application/x-www-form-urlencoded, multipart/form-data, and text/plain. A JSON body uses application/json and triggers preflight.

Question three. Is a simple request safe from cross-site request forgery? No. HTML forms are simple requests and can change server state with the victim's cookies. CSRF tokens and SameSite cookies are the defenses.

Question four. Does a simple request skip the CORS check? No. It skips preflight. The response is still hidden unless the allow-origin header matches.

Question five. Can a simple request expose data? Only if the server returns a permissive CORS header. Without one, script cannot read the body, though the server has processed the request.

Question six. What does the Origin header contain on a form submission? The serialized origin of the page that submitted the form. Servers may use it as a secondary CSRF signal but must not treat it as authentication.

## Extended scenario: a legacy form endpoint

A legacy application exposes a POST endpoint that accepts form-encoded data. It changes state and returns a small acknowledgement. A cross-origin page can submit a form to it. The response is not readable by the attacker, but the state change occurs. The application has no CSRF token.

The fix has two parts. Add a synchronizer token to the form and validate it on the server. Set the session cookie to SameSite Lax or Strict where compatibility allows. CORS configuration is not the fix. If another origin legitimately needs to call the endpoint, add an exact CORS policy after the CSRF control is in place.

```python
# Illustrative CSRF-protected form endpoint for a local lab.
from flask import Flask, request

app = Flask(__name__)

@app.post("/form/action")
def form_action():
    token = request.form.get("csrf")
    if token != expected_token(request.cookies.get("session")):
        return {"error": "invalid token"}, 403
    apply_change(request.form)
    return {"status": "ok"}
```

Explain the code. The handler requires a token tied to the session before applying any change. Dependencies are Flask 3.x and a local session stub. Input is a form-encoded body. Output is a status object or a 403. Security implication: the token blocks a cross-origin form even though the browser sends cookies. A common error is placing the token in a cookie without a separate secret. Verify by submitting a form without the token in the lab.

## Extended scenario: JSON API migration

A team converts a form endpoint to a JSON API. The new requests trigger preflight. Developers sometimes interpret the browser error as a backend failure. Inspect the network panel for an OPTIONS request. If it fails, check Allow-Methods and Allow-Headers. If the real request fails with a CORS read error, check Allow-Origin.

The migration is an opportunity to strengthen security. Require an exact origin, add CSRF protection where cookies remain, and scope authentication carefully. Do not reuse a wildcard header from the old public endpoint. The new API returns structured data that may be more sensitive than the old acknowledgement.

## Extended scenario: simplified requests in practice

Some applications deliberately keep requests simple to avoid preflight latency. They use POST with form encoding instead of JSON. This can be reasonable for a small public integration but is a poor trade for a private API. A simple request still needs CSRF protection and an exact CORS policy. The saved round trip does not justify weaker controls.

Where latency matters, prefer tuning the preflight cache with a reasonable Max-Age. Keep the request expressive with JSON and custom headers. Handle OPTIONS at the edge so the cost is small. Correctness is more valuable than avoiding a standards-defined step.

## Final notes

Simple is a protocol classification, not a safety label. These requests are sent directly because browsers could always send them. That historical reason is why cross-site request forgery exists. Protect writes on the server and configure reads with CORS. Record which requests in your application are simple so that a reviewer knows where CSRF defenses matter most.

## Note on verification

Examples use localhost addresses and dummy values in an authorized lab. They were not executed against production systems.


## Extended scenario: inventorying simple requests

A team lists every cross-origin request its front end makes and marks which ones are simple. The list reveals that a state-changing POST uses text/plain, which is simple and therefore does not preflight. The reviewer asks why the endpoint is not using JSON. The answer is that the team avoided preflight. The reviewer points out that the request can be forged by a form, so CSRF protection is essential.

The team adds a CSRF token header. That header is not safelisted, so the request now triggers preflight. This is a good outcome: the security improvement is enforced by the browser, and the server must handle OPTIONS. The team updates the gateway configuration.

## Extended scenario: safelist evolution

The list of safelisted headers has changed over time. A team assumed a header was safelisted based on an old article. The browser began preflighting it and the integration broke. Treat the safelist as a standard-defined set that can change. Check the current Fetch Standard when diagnosing a new preflight.

## Extended scenario: range requests

A media application sends a Range header. Some implementations treat a simple range as safelisted and a complex one as preflighted. The behavior depends on the current specification. Verify with the target browser. Do not design a security boundary around the classification.

## Extended scenario: no CORS on form responses

A page submits a form to another origin and receives a response. The browser does not expose the body to script, regardless of CORS headers. This is by design. A developer who wants to read the result must use fetch with an appropriate CORS policy. The form path remains a write path that needs CSRF defense.

## Extended scenario: mapping findings

A wildcard CORS header on a private endpoint returned to a simple request maps to A01 Broken Access Control when data is exposed. A missing CSRF token on a simple form post also maps to A01. A wrong content type that causes unexpected preflight is a configuration issue that may map to A02 when it is a deployment setting. Explain the root cause.

## Final checklist

Simple means no preflight, not no CORS and not safe. Check method, headers, and content type. Protect state changes with tokens and SameSite cookies. Configure exact origins for reads. Test both the simple and non-simple paths in a local lab.


## Final note on the classification

Simple means a request meets the method, header, and content type criteria and skips preflight. It does not mean safe. HTML forms are simple requests, which is why cross-site request forgery exists. The response is still gated by CORS even though preflight was skipped.

Protect state changes with CSRF tokens and SameSite cookies. Configure exact origins for reads. Test both simple and non-simple paths in a local lab. Cite the Fetch Standard safelist, the W3C CORS document, MDN, and OWASP, and record the access date for each.


## Closing paragraph

The word simple describes a protocol classification, not a safety property. Simple requests skip preflight because browsers could already send them before CORS existed. That history is why form-based cross-site request forgery is possible. Protect state changes on the server. Configure exact origins for reads. Check the current Fetch Standard when deciding whether a header is safelisted, because the list can change. Cite the sources above and record the access date for each. This completes the simple request description.


## Last note on the simple classification

Simple is a protocol classification, not a safety label. A request is simple when it uses GET, HEAD, or POST, only safelisted headers, and one of the three allowed content types. It skips preflight because browsers could already send these requests before CORS existed. That historical reason is why HTML forms can change state cross-site and why cross-site request forgery remains possible.

The response is still gated by CORS. Skipping preflight does not mean skipping the read check. A tester who sees no OPTIONS request should inspect the Allow-Origin header on the response. A developer who wants script to read the result must configure an exact origin. A developer who only needs to send a state change must add CSRF protection, because CORS does not stop the request.

The safelist can change as the Fetch Standard evolves. Check the current specification before relying on a header being safelisted. A JSON body uses application/json and is not simple, so it triggers preflight. That is a good thing because it forces an explicit policy. Cite the Fetch Standard safelist, the W3C CORS document, MDN, and OWASP above. Record the access date for each source.

## References

- [Fetch Standard: CORS-safelisted request-header](https://fetch.spec.whatwg.org/#cors-safelisted-request-header) — WHATWG. Accessed 2026-11-26.
- [W3C CORS specification](https://www.w3.org/TR/cors/) — W3C. Accessed 2026-11-26.
- [MDN: Cross-Origin Resource Sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) — Mozilla. Accessed 2026-11-26.
- [MDN: Simple requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS#simple_requests) — Mozilla. Accessed 2026-11-26.
- [MDN: Origin header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Origin) — Mozilla. Accessed 2026-11-26.
- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [PortSwigger: CORS](https://portswigger.net/web-security/cors) — PortSwigger. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. 2022. Accessed 2026-11-26.
