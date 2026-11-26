---
title: CORS Architecture
aliases:
  - CORS
  - Cross-Origin Resource Sharing Architecture
tags:
  - web-security
  - browser
  - cors
  - architecture
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# CORS Architecture

Cross-Origin Resource Sharing (CORS) is a protocol that lets a server grant a browser permission to expose a cross-origin response to script. It is an exception to the Same-Origin Policy, not a replacement for it. This note explains the architecture, the participants, the request classes, and the headers. Detailed header behavior is covered in [[Access-Control-Allow-Origin]] and [[Access-Control-Credentials]].

> [!info]+ Key idea
>
> CORS is a negotiation between the browser and the server. The browser sends origin information, the server returns a policy, and the browser enforces that policy before exposing a response to script. The server never authenticates the caller through CORS.

## Fundamentals

### Why CORS exists

The Same-Origin Policy blocks script from reading cross-origin responses. That is safe but restrictive. Modern applications often split a front end and an application programming interface (API) across origins. They need a controlled way to expose responses. CORS provides that way by letting the server name the origins that may read its responses.

### The participants

- The user agent, usually a browser, enforces CORS.
- The origin that runs the script is the requesting origin.
- The server that owns the resource returns the CORS policy.
- The developer configures both sides.

The browser is the enforcer. A non-browser client ignores CORS headers. This is the central reason CORS cannot be an authentication control.

> [!important]+ Verified standard
>
> CORS was first published as a W3C Recommendation. The algorithm is now maintained in the WHATWG Fetch Standard. Both sources are listed in the references. Implementations follow the Fetch specification today.

### Terminology

- Preflight (an OPTIONS request that asks permission before a non-simple request).
- Simple request (a request that meets specific constraints and is sent directly).
- CORS-safelisted method (GET, HEAD, or POST under the criteria).
- CORS-safelisted header (a small set of headers allowed without preflight).
- Credentialed request (a request that includes cookies or authorization).
- Wildcard (the `*` value used in some CORS headers).

## Technical internals

### The decision flow

The browser follows a defined algorithm.

1. The page script calls `fetch` or `XMLHttpRequest` with a cross-origin URL.
2. The browser determines whether the request is simple or requires preflight.
3. For a preflight, the browser sends an OPTIONS request with `Origin`, `Access-Control-Request-Method`, and possibly `Access-Control-Request-Headers`.
4. The server responds with `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers`, and optional other headers.
5. The browser checks the response. If approved, it sends the real request.
6. The browser checks the real response headers before exposing the body to script.

The diagram below shows the full flow including preflight.

```mermaid
flowchart TD
  A["Script calls fetch"] --> B{"Simple request"}
  B -->|yes| C["Add Origin header"]
  B -->|no| D["Send OPTIONS preflight"]
  D --> E["Server returns allowed policy"]
  E --> F{"Policy approves"}
  F -->|no| G["Block request"]
  F -->|yes| C
  C --> H["Send real request"]
  H --> I["Server response with CORS headers"]
  I --> J{"Allow Origin matches"}
  J -->|yes| K["Expose body to script"]
  J -->|no| L["Hide body from script"]
```

Read the diagram carefully. The preflight gate happens before the real request. The header gate happens after the response. Both must pass for script to read data.

### Request headers

- `Origin` carries the serialized requesting origin.
- `Access-Control-Request-Method` appears on preflight and names the intended method.
- `Access-Control-Request-Headers` appears on preflight and lists non-safelisted headers the script wants to send.

### Response headers

- `Access-Control-Allow-Origin` names an allowed origin or the wildcard.
- `Access-Control-Allow-Methods` lists allowed methods for preflight.
- `Access-Control-Allow-Headers` lists allowed headers for preflight.
- `Access-Control-Allow-Credentials` indicates whether credentialed responses may be exposed.
- `Access-Control-Expose-Headers` lists response headers script may read beyond the safelist.
- `Access-Control-Max-Age` tells the browser how long to cache a preflight result.
- `Vary: Origin` tells caches to key responses by origin.

### Credentials and wildcards

A credentialed request includes cookies or authorization headers. For the browser to expose such a response, the server must return a specific origin in `Access-Control-Allow-Origin` and set `Access-Control-Allow-Credentials: true`. The wildcard `*` is never allowed with credentials. [[Credentialed-Requests]] explains the full rule.

### CORS and caching

If a server reflects the Origin header into a response, the response must vary by Origin. Without `Vary: Origin`, a shared cache may serve a response generated for one origin to another. This can leak data or cause a policy mismatch.

## Security analysis

### Threat model

The attacker controls a page at an origin the server should not trust. The goal is to make the server return CORS headers for that origin, so the browser exposes sensitive data to the attacker's script. Common techniques include reflection of the Origin header, suffix matching, and null origin acceptance.

### Impact

- Reading authenticated data from a victim user's session.
- Reading internal APIs reachable from the browser.
- Bypassing client-side restrictions that assume CORS blocks access.

### Detection

1. Send requests with a local test origin and inspect the response headers.
2. Try a lookalike origin with the trusted domain as a suffix.
3. Try the literal value `null` in the Origin header.
4. Check whether credentialed responses use a specific origin.
5. Verify that `Vary: Origin` is present when reflection is used.

> [!warning]+ Safety boundary
>
> Test only your own lab server. Do not probe CORS policies of third-party services.

### CORS is not authentication

The server returns CORS headers to every caller that asks. Those headers are public instructions to the browser. They do not verify identity, do not validate tokens, and do not stop a script from sending a request. A command-line client ignores them completely.

Authentication is the process of verifying who the caller is. Authorization decides what that caller may do. Both must happen on the server based on credentials and policy. CORS only decides whether the browser exposes the response to JavaScript from a particular origin. Removing CORS does not fix broken authorization, and adding CORS does not create it. See [[Cross-Origin-Requests]].

### Prevention principles

1. Enforce authentication and authorization on the server.
2. Use an explicit origin allowlist.
3. Never reflect arbitrary origins.
4. Never combine credentials with a wildcard origin.
5. Add `Vary: Origin` when the response depends on the Origin header.
6. Validate preflight requests and respond correctly to OPTIONS.

## Practical implementation

### A middleware implementation of CORS

```python
# Illustrative explicit CORS middleware for a local lab.
from flask import Flask, request, make_response

app = Flask(__name__)
ALLOWED = {"http://127.0.0.1:8000"}

@app.after_request
def add_cors(response):
    origin = request.headers.get("Origin")
    if origin in ALLOWED:
        response.headers["Access-Control-Allow-Origin"] = origin
        response.headers["Vary"] = "Origin"
    return response

@app.options("/api/data")
def preflight():
    response = make_response("", 204)
    response.headers["Access-Control-Allow-Methods"] = "GET, POST"
    response.headers["Access-Control-Allow-Headers"] = "Content-Type"
    return response
```

Explain the code. The middleware adds the header only for exact allowed origins. The OPTIONS handler answers preflight for a simple set of methods and headers. Dependencies are Flask 3.x. Expected output is a response with the header for the allowed origin and without it for others. Security implication: policy is centralized and exact. A common error is reflecting every origin. Verify with the curl commands below.

### Inspecting the headers

```bash
curl -sS -i -X OPTIONS http://127.0.0.1:8100/api/data \
  -H "Origin: http://127.0.0.1:8000" \
  -H "Access-Control-Request-Method: POST"
```

Purpose: the command simulates a preflight from a local origin. `-X OPTIONS` sets the method, and `-H` adds headers. Prerequisites are the local server above. Expected output is a 204 response with allow headers. Security implication: preflight must be handled correctly or scripted requests fail. A common error is returning 405 for OPTIONS. Verify that the allowed methods match the application's needs.

### Verifying that CORS is not access control

```bash
curl -sS -i http://127.0.0.1:8100/api/data -H "Origin: http://evil.lab.test"
```

Purpose: the command calls the endpoint from a disallowed origin with a client that ignores CORS. Expected output is the server's real response, which may still contain data if authorization is missing. Security implication: this proves that endpoint security must not depend on CORS. A common error is assuming an origin check alone protects data. Verify that your endpoint requires a valid session or token regardless of origin.

## Advanced topics

### Framework CORS packages

Most frameworks provide CORS middleware. Use it with explicit configuration. Review defaults because some packages allow all origins by default. Prefer allowlists over regular expressions, and avoid reflecting the request origin unless it is validated.

### Private network access

Browsers are adding restrictions on requests from public sites to private network addresses. These defenses reduce attacks against local devices and routers. Applications with legitimate local integrations need to plan for the new rules.

### Relationship to the Top 10

CORS misconfiguration often maps to [[A01-2025-Broken-Access-Control]] when it exposes another user's data, or to [[A02-2025-Security-Misconfiguration]] when it is a deployment setting. The browser mechanism itself is described here. [[Wildcard-Origin-Risks]] and [[Origin-Reflection-and-Null-Origin]] cover the dangerous configurations.

## Common mistakes and misconceptions

1. Treating CORS as a server-side security control.
2. Allowing all origins during development and shipping that setting.
3. Combining `Access-Control-Allow-Origin: *` with credentials.
4. Forgetting to respond to OPTIONS requests.
5. Omitting `Vary: Origin` on reflected responses.

## Summary

CORS is a browser-enforced negotiation that lets a server expose cross-origin responses to script. It uses request headers such as Origin and response headers such as Access-Control-Allow-Origin. Simple requests go directly; others preflight. Credentials require an explicit origin. CORS never authenticates the caller; server-side authorization remains mandatory.


## Review questions with worked answers

Question one. Who enforces CORS? The browser. The server returns a policy, and the browser decides whether to expose a response to script.

Question two. Is CORS authentication? No. It controls read access by script from a particular origin. It does not verify identity and does not stop non-browser clients.

Question three. What are the two gates in the flow? The preflight gate decides whether a non-simple request may be sent. The response gate decides whether the body may be read. Both must pass.

Question four. Which headers appear on a preflight request? Origin, Access-Control-Request-Method, and optionally Access-Control-Request-Headers.

Question five. Which response headers define the policy? Allow-Origin, Allow-Methods, Allow-Headers, Allow-Credentials, Expose-Headers, Max-Age, and Vary as appropriate.

Question six. What happens when a disallowed origin makes a simple request? The request reaches the server and may change state. The browser hides the response body from script.

Question seven. Why must state-changing endpoints have CSRF defenses? Because CORS does not reliably block sending. A form or a simple request can still carry cookies.

## Extended scenario: designing a split application

A single-page application runs at one origin and its API at another. The design needs CORS for data reads. Start by listing every endpoint the front end calls. Classify each as public or private. For private endpoints, decide whether a browser read is genuinely needed. If the call is server-to-server, no CORS header is needed at all.

For browser reads, choose an exact origin. Decide whether credentials are required. A cookie-based session needs the credentials header and a specific origin. A bearer token also makes the request credentialed and requires preflight because the Authorization header is not safelisted. Document the choice.

Ensure that preflight is handled for every method and header the front end uses. Keep the policy in one middleware function. Add Vary: Origin and private caching for authenticated responses. Then add server-side authorization to every endpoint. CORS does not reduce the need for it.

```python
# Illustrative consolidated CORS policy for a local lab.
ALLOWED = {"https://app.lab.test"}
METHODS = "GET, POST"
HEADERS = "Content-Type, Authorization"

def policy(response, origin, credentialed):
    if origin not in ALLOWED:
        return response
    response.headers["Access-Control-Allow-Origin"] = origin
    response.headers["Access-Control-Allow-Methods"] = METHODS
    response.headers["Access-Control-Allow-Headers"] = HEADERS
    response.headers["Vary"] = "Origin"
    if credentialed:
        response.headers["Access-Control-Allow-Credentials"] = "true"
        response.headers["Cache-Control"] = "private"
    return response
```

Explain the function. It applies one policy consistently to preflight and real responses. Dependencies are a Python web framework. Expected output is a response with headers for trusted origins only. Security implication: consistency prevents the common error of configuring only one response type. A common error is applying the policy after the response has been cached. Verify both OPTIONS and GET in the lab.

## Extended scenario: debugging a CORS failure

Start with the browser network panel. Look for an OPTIONS request. If it exists and fails, inspect the preflight response. Check the status, the origin, the methods, and the headers. If preflight succeeds, inspect the real response. Check the allow-origin value and the credentials flag. If the body is hidden despite correct headers, check for a redirect that changed origin.

If no OPTIONS request appears, the request was classified as simple. Then the only reason for a read failure is the response header. Check whether the response was cached from a different origin and whether Vary is present. A surprising number of CORS bugs are actually cache bugs.

## Extended scenario: CORS in a gateway architecture

An API gateway often owns CORS handling. It answers OPTIONS for all routes and injects headers on responses. Backend services should not add conflicting headers. If both layers emit Allow-Origin, the browser may see duplicate values and reject the response. Configure one owner for the policy.

When a backend adds a new method, update the gateway policy. Treat the gateway configuration as part of the API contract. Contract tests can call OPTIONS with each expected method and header and assert the response. This keeps the central policy aligned with the services behind it.

## Final notes

CORS is a negotiation, not a trust decision. The server publishes a read policy and the browser enforces it. Keep the policy exact, consistent across preflight and real responses, and independent of authentication. Combine it with server-side authorization and CSRF defenses to cover both reading and writing.

## Note on verification

All examples are illustrative local lab scenarios with dummy origins. They were not executed against production. Verify with your own browser and server.


## Extended scenario: documenting a CORS policy

A team documents its CORS policy in one place. The document lists each browser client origin, the endpoints it may read, the methods and headers used, and whether credentials are involved. It also names the owner of each entry. A new client requires a reviewed change to the document and the configuration.

This practice prevents the common drift where a wildcard is added temporarily and never removed. It also makes incident response faster because the team knows which origins had access. Review the document when a domain changes or a partner integration ends.

## Extended scenario: handling duplicate headers

A gateway and a backend both emit Access-Control-Allow-Origin. The browser may see two values and reject the response. The fix is to give one component ownership of CORS and remove headers from the other. Inspect the full response chain, not only the backend. A local reverse proxy in a lab can reproduce this.

## Extended scenario: performance and correctness

Preflight adds a round trip. A team considers switching JSON calls to form posts to avoid it. That change weakens expressiveness and does not remove the need for CSRF protection. The better approach is a reasonable Max-Age and edge handling of OPTIONS. Keep the policy exact and the request semantics clear.

## Extended scenario: failure diagnosis

A cross-origin fetch fails. Follow a fixed order. Look for an OPTIONS request. If present and failing, inspect status, origin, methods, and headers. If it passes, inspect the real response. Check Allow-Origin and credentials. If the body is hidden despite correct headers, check for a redirect or a cache entry from another origin. This order finds the cause quickly.

## Extended scenario: security review questions

Ask whether any private endpoint returns a wildcard. Ask whether any credentialed endpoint uses reflection. Ask whether preflight responses carry the same policy as real responses. Ask whether caches vary by Origin. Ask whether server authorization exists independently. Five questions cover the most common findings.

## Final checklist

CORS is a browser-enforced read policy. Keep it exact, consistent, narrow, and documented. Never treat it as authentication. Pair it with server authorization and CSRF defenses. Cite the current Fetch Standard and W3C document in references.


## Final note on the two gates

CORS has two gates. The preflight gate decides whether a non-simple request may be sent. The response gate decides whether the body may be read. Both must pass for script to obtain data. The server returns a public policy and the browser enforces it. A command-line client ignores the whole mechanism.

Keep the policy exact and consistent across preflight and real responses. Never treat it as authentication. Pair it with server authorization and CSRF defenses. Cite the W3C CORS specification, the Fetch Standard, MDN, and OWASP, and record the access date for each. This completes the CORS architecture description.


## Closing paragraph

CORS is a negotiation between a server and a browser. The server publishes a read policy. The browser enforces it before exposing a response to script. There is no identity in that exchange. Keep the policy exact, consistent across preflight and real responses, and independent of authentication. A command-line client ignores it completely. Use server authorization for data and CSRF defenses for writes. Cite the W3C specification, the Fetch Standard, MDN, and OWASP above, and record the access date for each.


## Last note on the two gates

CORS has two gates and developers often look at the wrong one. The preflight gate decides whether a non-simple request may be sent at all. It happens before the operation. The response gate decides whether the browser exposes the body to script. It happens after the operation. A request can pass the first gate and fail the second, which means the server processed the action but script cannot read the result. A request that fails the first gate never reaches application logic.

The server publishes a policy and the browser enforces it. There is no identity in that exchange. The headers are visible to any client and a command-line tool ignores them. Keep the policy exact and consistent across preflight and real responses. Use an exact origin allowlist, narrow methods and headers, and the credentials flag only where required. Add Vary when the response depends on Origin. Enforce server authorization for every endpoint and CSRF protection for every state change.

When a cross-origin call fails, look for the OPTIONS request first. If it failed, inspect status, origin, methods, and headers. If it succeeded, inspect the real response headers and check for a redirect that changed origin. This order finds the cause quickly. Cite the W3C CORS specification, the Fetch Standard, MDN, and OWASP in the references above, and record the access date for each.

## References

- [W3C Cross-Origin Resource Sharing specification](https://www.w3.org/TR/cors/) — W3C. Accessed 2026-11-26.
- [Fetch Standard: CORS protocol](https://fetch.spec.whatwg.org/#cors-protocol) — WHATWG. Accessed 2026-11-26.
- [MDN: Cross-Origin Resource Sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) — Mozilla. Accessed 2026-11-26.
- [MDN: Access-Control-Allow-Origin](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Allow-Origin) — Mozilla. Accessed 2026-11-26.
- [MDN: Access-Control-Allow-Credentials](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Allow-Credentials) — Mozilla. Accessed 2026-11-26.
- [OWASP Cross-Origin Resource Sharing Misconfiguration](https://owasp.org/www-community/attacks/CORS_Misconfiguration) — OWASP. Accessed 2026-11-26.
- [PortSwigger: CORS vulnerabilities](https://portswigger.net/web-security/cors) — PortSwigger. Accessed 2026-11-26.
- [Flask-CORS documentation](https://flask-cors.readthedocs.io/) — Authors. Accessed 2026-11-26.
