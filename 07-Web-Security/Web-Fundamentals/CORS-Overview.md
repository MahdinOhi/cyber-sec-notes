---
title: CORS Overview
aliases:
  - Cross-Origin Resource Sharing
  - CORS
tags:
  - web-security
  - web-fundamentals
  - browser
  - cors
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# CORS Overview

> [!info]+ Key idea
>
> Cross-Origin Resource Sharing, abbreviated CORS, is a browser mechanism that lets a server permit script from one origin to read responses from another. The server declares allowed origins in response headers, and the browser enforces the rule. CORS is a deliberate exception to the Same-Origin Policy, not a protection for the server.

## 1. Introduction and Fundamentals

The Same-Origin Policy blocks script from reading cross-origin responses. Modern applications often need to relax that rule. A frontend at `app.example.com` may call an API at `api.example.com`. CORS provides the controlled exception.

The mechanism works through response headers. When the browser makes a cross-origin request, it includes an `Origin` header naming the calling origin. The server responds with `Access-Control-Allow-Origin` if it wishes to permit that origin. If the header is missing or does not match, the browser hides the response from script.

A crucial point is that CORS protects the user's browser, not the server. The request usually reaches the server and may even change state before the browser decides to hide the response. Therefore CORS does not replace authentication, authorization, or CSRF defenses.

Key terms include origin (scheme, host, and port), preflight (a preliminary request that asks permission before the real request), simple request (a request that does not require preflight), credential (a cookie or authorization header sent with a request), and wildcard (the `*` value that allows any origin without credentials).

## 2. Simple Requests and Preflight

The following diagram shows how the browser decides whether to preflight.

```mermaid
flowchart TD
  A["Cross-origin request from script"] --> B{"Simple method and headers?"}
  B -->|"Yes"| C["Send request with Origin header"]
  B -->|"No"| D["Send OPTIONS preflight"]
  D --> E{"Server grants permission?"}
  E -->|"No"| F["Block real request"]
  E -->|"Yes"| C
  C --> G{"Allow-Origin matches?"}
  G -->|"Yes"| H["Script can read response"]
  G -->|"No"| I["Request sent but response hidden"]
```

In the diagram, a simple request goes directly with an Origin header. A request that uses a non-simple method or header triggers a preflight OPTIONS request. If the server approves, the real request goes. Even when the response is hidden, the request may have been sent.

### 2.1 Simple Requests

A request is simple if it uses GET, HEAD, or POST and only certain headers and content types. A form-style `application/x-www-form-urlencoded` body is simple. A JSON content type is not, so a JSON POST triggers preflight.

### 2.2 Preflight

A preflight is an OPTIONS request with `Access-Control-Request-Method` and `Access-Control-Request-Headers`. The server replies with allowed methods, allowed headers, and allowed origins. The browser caches the result for a period set by `Access-Control-Max-Age`.

### 2.3 Credentialed Requests

Cookies are not sent in cross-origin requests by default. Script must set `credentials: 'include'`. The server must respond with `Access-Control-Allow-Credentials: true` and a specific origin; a wildcard is not allowed with credentials.

### 2.4 Response Headers

The main headers are `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers`, `Access-Control-Allow-Credentials`, `Access-Control-Expose-Headers`, and `Vary: Origin`. The last one prevents caches from serving an origin-specific response to another origin.

## 3. Technical Internals

### 3.1 Origin Verification on the Server

The server should compare the incoming `Origin` value against an allowlist. Reflecting any origin is equivalent to allowing every site to read responses. When credentials are used, a reflected origin is especially dangerous.

### 3.2 Vary and Caches

If a shared cache stores a response that includes `Access-Control-Allow-Origin` for one origin, it must not serve that response to a different origin. `Vary: Origin` instructs caches to key on the Origin header. Without it, a permission intended for one site may be reused elsewhere.

### 3.3 Exposed Headers

By default script can read only a small set of response headers. `Access-Control-Expose-Headers` lists additional ones. A server should not expose internal headers unnecessarily.

### 3.4 Preflight and Non-Simple Headers

Custom headers such as `Authorization` or `X-API-Key` trigger preflight. The server must list them in `Access-Control-Allow-Headers`. A misconfiguration that allows all headers is convenient but broadens the surface.

## 4. Security Analysis

### 4.1 Threat Model

The attacker controls a site the user visits. They attempt to read private data from the target API using the user's browser and cookies. If the API reflects arbitrary origins with credentials, the attacker succeeds.

### 4.2 Common Misconfigurations

Reflecting the Origin header without an allowlist is the most serious mistake. Using a wildcard with credentials is invalid but sometimes configured incorrectly. Omitting `Vary: Origin` causes cache confusion. Allowing all methods and headers broadens what attacker script can do.

### 4.3 Detection and Prevention

Detection sends requests with a test origin and inspects the headers. Prevention uses an explicit allowlist, `Vary: Origin`, minimal methods and headers, and no wildcard with credentials. State-changing requests still need CSRF defenses because CORS does not block sending.

## 5. Practical Implementation

### 5.1 An Express.js CORS Configuration

```javascript
const ALLOWED = new Set(['https://app.example.com']);

app.use((req, res, next) => {
  const origin = req.headers.origin;
  if (origin && ALLOWED.has(origin)) {
    res.setHeader('Access-Control-Allow-Origin', origin);
    res.setHeader('Access-Control-Allow-Credentials', 'true');
    res.setHeader('Vary', 'Origin');
  }
  next();
});
```

Purpose: grant CORS access only to a listed origin. The `Set` holds approved origins. Headers are added only on a match. `Vary: Origin` protects caches. Dependencies: Express.js. Expected behavior: a request from `app.example.com` receives the headers; others do not. Security implication: reflecting arbitrary origins would expose data. Verification: send requests from allowed and disallowed origins and compare headers.

### 5.2 A Vulnerable and Secure Flask Configuration

The vulnerable case reflects every origin.

```python
@app.after_request
def cors(resp):
    resp.headers["Access-Control-Allow-Origin"] = request.headers.get("Origin", "*")
    return resp
```

The secure case uses an allowlist.

```python
ALLOWED = {"https://app.example.com"}

@app.after_request
def cors(resp):
    origin = request.headers.get("Origin")
    if origin in ALLOWED:
        resp.headers["Access-Control-Allow-Origin"] = origin
        resp.headers["Vary"] = "Origin"
    return resp
```

Purpose: eliminate arbitrary origin reflection. Dependencies: Flask. Expected behavior: only the listed origin receives the header. Verification: use curl with different Origin values.

### 5.3 A Browser Fetch with Credentials

```javascript
fetch('https://api.example.com/profile', {
  credentials: 'include',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ id: 1 }),
  method: 'POST'
});
```

Purpose: show a request that triggers preflight and needs credential support. `credentials: 'include'` sends cookies. The JSON content type and POST method require preflight. Dependencies: a browser and a CORS-enabled API. Expected behavior: the browser sends OPTIONS first. Security implication: a CSRF token is still needed because the request changes state. Verification: inspect the network panel for two requests.

### 5.4 Checking CORS with curl

```bash
curl -sSI -H "Origin: https://app.example.com" https://127.0.0.1:8443/profile | grep -i "access-control"
```

Purpose: inspect the CORS headers returned for a test origin. Dependencies: curl and a lab server. Expected output is illustrative header lines. Verification: repeat with an unlisted origin and confirm the headers are absent.

## 6. Advanced Topics

### 6.1 CORS and Private Network Access

Browsers are adding checks for requests from public sites into private networks. This reduces the risk that a malicious page probes internal devices. Developers of internal tools may need to adapt.

### 6.2 CORS versus JSONP

JSONP was an older workaround that loaded data as script, which allowed execution of attacker-influenced code. CORS is safer because responses are parsed as data. JSONP should not be used in new applications.

### 6.3 Credentialless Fetch

Some browsers support fetching without credentials even with a wildcard origin. This allows public data to be shared broadly without the risks of credentialed access.

## 7. Common Mistakes and Misconceptions

Believing CORS protects the server is the primary mistake. It protects the browser's reading of responses.

Reflecting any origin allows any site to read data.

Using a wildcard with credentials is invalid and often misconfigured.

Assuming a blocked response means the request was not sent is wrong.

Omitting CSRF defenses because CORS is configured is dangerous.

## 8. Worked Example: Reviewing an API Configuration

### 8.1 The Questions

- Which origins are allowed?
- Are credentials permitted?
- Is the origin reflected safely?
- Is `Vary: Origin` present?
- Are methods and headers minimal?

### 8.2 A Secure Policy

```http
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Credentials: true
Access-Control-Allow-Methods: GET, POST
Access-Control-Allow-Headers: Content-Type, X-CSRF-Token
Access-Control-Max-Age: 600
Vary: Origin
```

Purpose: show a narrow policy. Only one origin, two methods, and two headers are allowed. Dependencies: an API server. Expected behavior: other origins and methods are refused. Verification: test with a disallowed method and confirm preflight failure.

### 8.3 Layer Checklist

| Layer | Control |
|---|---|
| CORS | Explicit origin allowlist |
| Authentication | Token or session verified |
| Authorization | Object-level decision |
| CSRF | Token or SameSite cookie |
| Cache | Vary: Origin |

> [!important+] CORS is a read policy
>
> Always pair it with server-side controls that decide whether the action itself is allowed.

## 9. Applied CORS Testing

### 9.1 Testing with curl

```bash
for origin in https://app.example.com https://evil.example.com; do
  echo "== $origin"
  curl -sSI -H "Origin: $origin" https://127.0.0.1:8443/data | grep -i "access-control"
done
```

Purpose: compare CORS headers for an allowed and a disallowed origin. Dependencies: curl and a lab server. Expected output is illustrative. Interpretation: only the allowed origin should receive a matching header. Verification: confirm that the disallowed case returns no grant.

### 9.2 Preflight Inspection

```bash
curl -sS -X OPTIONS https://127.0.0.1:8443/data \
  -H "Origin: https://app.example.com" \
  -H "Access-Control-Request-Method: POST" \
  -H "Access-Control-Request-Headers: content-type" -i
```

Purpose: simulate a preflight request and inspect the response. The OPTIONS method and request headers mirror what the browser sends. Dependencies: curl and a lab server. Expected output includes allowed methods and headers. Verification: request a method that is not allowed and confirm rejection.

### 9.3 Common Mistakes Table

| Mistake | Consequence |
|---|---|
| Reflecting any origin | Any site can read responses |
| Wildcard with credentials | Invalid or unsafe configuration |
| No Vary header | Cached grant reused across origins |
| Allowing all headers | Broadens attacker capability |
| CORS used as authorization | Sensitive data exposed |

### 9.4 Server-Side Check in Django

```python
ALLOWED = {"https://app.example.com"}

def add_cors(request, response):
    origin = request.headers.get("Origin")
    if origin in ALLOWED:
        response["Access-Control-Allow-Origin"] = origin
        response["Vary"] = "Origin"
    return response
```

Purpose: apply CORS headers through an explicit allowlist. Dependencies: Django. Expected behavior: only listed origins receive the header. Security implication: the decision is made on the server and cannot be influenced by the client. Verification: test with several origins.

### 9.5 Relationship to CSRF

CORS governs reading. A simple cross-origin form can still send a request that changes state. Cookies marked SameSite and CSRF tokens address that path. Configuring CORS correctly does not remove the need for those controls.

> [!important+] The browser enforces CORS for the user
>
> The server may never see a preflight for a simple request, so server-side logic must not assume that a request was authorized by CORS.

## 10. Cross-Cutting Considerations

### 10.1 CORS Is a Browser Rule

CORS is enforced by the browser for the user's protection. It does not restrict non-browser clients such as scripts, command-line tools, or server-to-server calls. An API that relies on CORS for access control is exposed to any client that ignores it. Authentication and authorization must be enforced independently.

### 10.2 Credentials Change the Risk

A request without credentials may expose public data. The same request with cookies may expose private data. This is why a wildcard origin is not allowed with `Access-Control-Allow-Credentials: true`. Any configuration that combines broad origins with credentials deserves immediate review.

### 10.3 Caching Interaction

A shared cache that stores a response with an origin-specific grant must vary by origin. Without `Vary: Origin`, a grant intended for one site may be served to another. Content delivery networks and reverse proxies need explicit configuration because they may strip or ignore the Vary header.

### 10.4 Testing Matrix

Test each combination of origin, method, headers, and credentials. Record whether preflight is required and which headers are returned. A small matrix catches most misconfigurations.

| Test | Expected result |
|---|---|
| Allowed origin, GET, no credentials | Header present |
| Disallowed origin | No grant |
| Allowed origin with credentials | Specific origin and credentials header |
| Custom header | Listed in allow-headers |
| Unlisted method | Preflight fails |

### 10.5 Review Checklist

- Is there an explicit origin allowlist?
- Is Vary present when the header depends on Origin?
- Are methods and headers minimal?
- Is the wildcard used only for public, credential-free data?
- Are CSRF defenses present for state-changing requests?

> [!note+] A hidden response is not a blocked request
>
> Assume the server processed the request even when the browser hid the response from script.

### 10.6 Closing Notes

Most CORS incidents are configuration errors rather than exotic attacks. A developer reflects an origin to make a local integration work, and the rule reaches production. A cache is configured without Vary, and a grant intended for one client is reused. A team assumes that a blocked response means the request never arrived, and skips server-side authorization.

Avoiding these errors requires a small amount of discipline. Keep the allowed origins in one place, review that list when integrations change, and test the negative case as carefully as the positive one. Document why each origin is present so that stale entries can be removed.

CORS also illustrates a broader lesson about browser security: many controls protect the user rather than the server. The browser hides a response; it does not refuse to send the request. Server-side controls must stand on their own regardless of what the browser decides to display.

Re-test CORS headers after any proxy or cache change, since those layers can alter or drop the response headers the browser relies on. A configuration that works in direct tests may fail when traffic passes through a content delivery network that strips unknown headers. Keep a small automated check in the deployment pipeline so this class of regression is caught before users notice a broken integration or an overly broad grant.

## 11. Summary

CORS lets servers grant specific origins permission to read cross-origin responses. Simple requests go directly; others require a preflight. Credentials require a specific origin and a credentials header. Common failures include reflecting arbitrary origins, missing Vary, and assuming CORS protects the server. Configure an allowlist and keep CSRF defenses.

## References

- [Fetch Standard: CORS protocol](https://fetch.spec.whatwg.org/#http-cors-protocol) — WHATWG. Accessed 2026-11-26.
- [MDN: Cross-Origin Resource Sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) — Mozilla. Accessed 2026-11-26.
- [OWASP CORS Misconfiguration](https://owasp.org/www-community/attacks/CORS_OriginHeaderScrutiny) — OWASP. Accessed 2026-11-26.
- [Express.js cors middleware](https://github.com/expressjs/cors) — Express.js. Accessed 2026-11-26.
