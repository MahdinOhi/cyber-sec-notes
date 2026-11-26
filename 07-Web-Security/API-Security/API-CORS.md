---
title: API CORS
aliases:
  - CORS for APIs
  - Cross-Origin Resource Sharing for APIs
tags:
  - web-security
  - api
  - browser
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API CORS

> [!info]+ Key idea
>
> Cross-Origin Resource Sharing (CORS) is a browser rule that decides whether a web page may read a response from another origin. It is a browser control, not a server authorization control. A permissive CORS policy can expose API responses to malicious sites, but CORS never stops a non-browser client. The same-origin policy is the default, and CORS is the controlled exception.

## 1. Fundamentals: origins and sharing

An origin is the combination of scheme, host, and port. For example, `https://app.example.local:443` is one origin and `https://api.example.local:443` is another, because the host differs. The same-origin policy (SOP) is a browser security rule that blocks a page from reading data from a different origin. It prevents a malicious site from reading your session data from another site.

Cross-Origin Resource Sharing (CORS) is a mechanism that relaxes the same-origin policy in a controlled way. A server can state which origins may read its responses. The browser enforces the rule. The note [[Same-Origin-Policy-Overview]] explains SOP, and [[CORS-Overview]] explains browser behaviour in the fundamentals chapter.

For APIs, CORS matters when a browser client calls an API on a different origin. A single-page application hosted at `app.example.local` may call an API at `api.example.local`. Without CORS headers, the browser blocks the response even though the server answered it. With CORS headers, the browser allows it.

> [!note]+ Terminology
>
> An origin is scheme plus host plus port. A simple request uses a safe method and limited headers and needs no preflight. A preflight is a preliminary OPTIONS request that asks permission before the real request. `Access-Control-Allow-Origin` is the response header that names an allowed origin. Credentials are cookies or authorization headers included in a cross-origin request.

### 1.1 Why CORS is often misunderstood

Two misconceptions cause most problems. The first is that CORS protects the server. It does not. CORS is enforced by the browser to protect the user. A script running outside a browser, such as curl or a Python program, ignores CORS entirely. An attacker can call the API directly and read the response.

The second misconception is that blocking an origin stops an attack. A malicious site can still send requests; it just cannot read the response. State-changing requests may still execute. Other defences such as cross-site request forgery tokens, covered in [[API-CSRF-Risks]], are still needed.

### 1.2 CORS and credentials

A cross-origin request may include credentials such as cookies. The browser sends credentials only if the client sets `credentials: 'include'` and the server replies with `Access-Control-Allow-Credentials: true`. When credentials are allowed, the server must return a specific origin, not the wildcard `*`. Browsers reject the combination of wildcard origin and credentials.

## 2. Architecture and technical internals

### 2.1 Simple requests and preflight

A request is "simple" if it uses GET, HEAD, or POST with a limited set of headers and content types. The browser sends it directly and checks the CORS headers in the response. A request that uses PUT, DELETE, or a custom header triggers a preflight.

```mermaid
sequenceDiagram
  participant B as Browser
  participant S as API Server
  B->>S: OPTIONS preflight with Origin and requested method
  S->>B: Allow origin, methods, headers, credentials
  B->>S: Actual request with Origin and credentials
  S->>B: Response with CORS headers
  B->>B: Deliver response to page if allowed
```

The figure shows the preflight flow. The browser sends an OPTIONS request before the real request. The server must answer it correctly. A common error is to implement CORS only on GET handlers and forget OPTIONS, so legitimate browser clients fail.

### 2.2 Response headers

| Header | Purpose | Risk if wrong |
|---|---|---|
| `Access-Control-Allow-Origin` | Names the allowed origin | Wildcard with credentials exposes data |
| `Access-Control-Allow-Credentials` | Allows cookies in cross-origin requests | Enables authenticated cross-origin reads |
| `Access-Control-Allow-Methods` | Lists allowed methods | Blocks valid clients or allows unexpected ones |
| `Access-Control-Allow-Headers` | Lists allowed request headers | Blocks clients that send tokens |
| `Access-Control-Max-Age` | Preflight cache duration | Long values slow policy updates |
| `Vary: Origin` | Tells caches responses differ by origin | Missing value can cause cross-origin caching bugs |

The `Vary: Origin` header matters when the server returns different responses per origin. Without it, a shared cache may serve a response intended for one origin to another. The note [[HTTP-Caching-and-Conditional-Requests]] explains caching.

### 2.3 Reflection of Origin

Some servers reflect the `Origin` header into `Access-Control-Allow-Origin`. This accepts any origin and is effectively a wildcard. If credentials are also allowed, any site can read authenticated responses. A secure server checks the origin against an allowlist and returns only values on that list.

```mermaid
flowchart TD
  A["Request with Origin header"] --> B{"Origin in allowlist?"}
  B -- "Yes" --> C["Return that origin in Allow-Origin"]
  B -- "No" --> D["Return no Allow-Origin header"]
  C --> E["Browser allows response"]
  D --> F["Browser blocks response"]
```

The figure shows allowlist behaviour. The server returns a CORS header only for trusted origins. A common error is to use a prefix check such as `startsWith('https://trusted')`, which may accept `https://trusted.attacker.local`. Compare full origin strings exactly.

## 3. Security analysis

### 3.1 Attack surface

The CORS surface includes:

- The origin allowlist and how it is compared.
- Wildcard origins combined with credentials.
- OPTIONS handling on every route.
- Caching of responses that vary by origin.
- Subdomains that an attacker can control.
- Development origins left in production configuration.

An attacker looks for a misconfiguration that lets their site read authenticated data. A common find is `http://localhost` left in the allowed list, which may be usable in some attack chains. Another is a dynamic origin check that accepts any subdomain of the trusted domain.

### 3.2 Root causes

CORS failures come from four causes.

1. The server reflects any origin.
2. The server combines a wildcard origin with credentials.
3. The server uses a weak prefix or suffix comparison.
4. The server forgets `Vary: Origin` on cached responses.

Each cause has a control. Use an exact allowlist, never combine wildcard with credentials, compare full strings, and add `Vary: Origin`.

> [!warning]+ Common mistake
>
> A frequent mistake is to treat CORS as an access control for the API. A non-browser client ignores it. An attacker with a stolen token can call the API directly. CORS only controls which web pages may read responses. Authentication and authorization remain mandatory on every endpoint.

### 3.3 Impact

A permissive CORS policy can let a malicious site read private data from a user's authenticated session. The browser sends cookies if credentials are allowed, and the server returns data that the malicious page can read. This can expose messages, account details, or administrative information.

### 3.4 Detection and prevention

Detection includes testing the API with unexpected origins and checking whether CORS headers are returned. Automated tests can send a request with `Origin: https://attacker.local` and verify that no allow header appears. Prevention follows these steps.

1. Maintain an explicit allowlist of exact origins.
2. Never combine wildcard origin with credentials.
3. Return `Vary: Origin` when responses differ by origin.
4. Implement OPTIONS handling for every route that browsers use.
5. Remove development origins from production configuration.
6. Keep CORS policy separate from authorization.
7. Test CORS behaviour in the pipeline.

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 Insecure CORS in Express.js and the secure version

```javascript
// INSECURE: reflect any origin and allow credentials
const express = require('express');
const app = express();

app.use((req, res, next) => {
  res.set('Access-Control-Allow-Origin', req.headers.origin);
  res.set('Access-Control-Allow-Credentials', 'true');
  next();
});
```

This middleware accepts any origin and allows credentials. Any site can read authenticated responses from a user's browser. The secure version uses an exact allowlist.

```javascript
// SECURE: exact allowlist and Vary header
const ALLOWED = new Set([
  'http://127.0.0.1:5173',
  'https://app.local'
]);

app.use((req, res, next) => {
  const origin = req.headers.origin;
  if (origin && ALLOWED.has(origin)) {
    res.set('Access-Control-Allow-Origin', origin);
    res.set('Access-Control-Allow-Credentials', 'true');
    res.set('Vary', 'Origin');
  }
  if (req.method === 'OPTIONS') {
    res.set('Access-Control-Allow-Methods', 'GET,POST');
    res.set('Access-Control-Allow-Headers', 'Content-Type,Authorization');
    return res.status(204).end();
  }
  next();
});
```

This version returns CORS headers only for exact matches and adds `Vary: Origin`. It answers preflight requests with 204. An insecure alternative uses `res.set('Access-Control-Allow-Origin', '*')` with credentials, which browsers reject but some developers then disable other checks to work around. Install with `npm install express`.

### 4.2 FastAPI with explicit CORS configuration

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

app.add_middleware(
    CORSMiddleware,
    allow_origins=['http://127.0.0.1:5173', 'https://app.local'],
    allow_credentials=True,
    allow_methods=['GET', 'POST'],
    allow_headers=['Content-Type', 'Authorization']
)
```

This configuration lists two exact origins and enables credentials only for them. FastAPI handles preflight requests automatically. An insecure alternative sets `allow_origins=['*']` together with `allow_credentials=True`. Install with `pip install fastapi uvicorn` and bind to `127.0.0.1`.

### 4.3 Testing CORS with curl

```bash
curl -i -H "Origin: https://attacker.local" http://127.0.0.1:8000/data
```

This command sends an untrusted origin to the local service. The `-i` flag shows response headers. For a correctly configured server, the illustrative response contains no `Access-Control-Allow-Origin` header. This output is not captured evidence. Repeat with an allowed origin and confirm the header appears. Do not send such requests to systems you do not own.

## 5. Advanced topics

### 5.1 CORS in gateways

An API gateway can apply CORS policy centrally. The note [[API-Gateways]] explains gateway roles. If both gateway and application set CORS headers, duplicate or conflicting headers can appear. Choose one place to set policy and remove the other.

### 5.2 CORS and token-based APIs

An API that uses bearer tokens in the `Authorization` header does not need cookies. In that case `allow_credentials` can be false. The browser will still send the token if the client adds it and the header is allowed. This reduces risk because cross-origin pages cannot rely on ambient cookies. The note [[Bearer-Tokens]] explains token usage.

### 5.3 Subdomain trust

An allowlist that accepts any subdomain of a trusted domain is risky. An attacker who controls a subdomain, for example through a misconfigured DNS record or a hosted service, can then read responses. Exact origin matching avoids this. If a pattern is necessary, validate the full host name against a strict regular expression.

### 5.4 Research and current practice

Research on CORS misconfigurations shows that reflected origins and weak comparisons are common in real applications. Browser behaviour also evolves, so teams should test with current browser versions. The OWASP WSTG includes tests for CORS policy. The note [[API-Security-Automation]] explains how to add such tests to a pipeline.

> [!important]+ Key takeaway
>
> CORS is a browser rule that controls which pages may read cross-origin responses. It is not server authorization. Use exact origin allowlists, never combine wildcard with credentials, add `Vary: Origin`, and handle preflight on every browser-facing route. Keep authentication and authorization independent of CORS.

## 6. Summary

Cross-Origin Resource Sharing relaxes the same-origin policy for selected origins. A browser sends a preflight for non-simple requests and enforces the returned headers. An API should allow only exact trusted origins, avoid wildcard with credentials, and add `Vary: Origin`. CORS does not protect the server from non-browser clients. Express.js and FastAPI examples show secure configuration with an allowlist.

## 7. Common CORS failures to test

A short test matrix catches most mistakes. Send a request with no Origin header and confirm normal behaviour. Send an allowed origin and confirm the response includes that exact origin. Send a disallowed origin and confirm no CORS headers. Send a preflight with a disallowed method and confirm it is rejected. Send a request with credentials and confirm the server returns a specific origin, not a wildcard. Finally, check that a cached response for one origin is not served to another by inspecting `Vary`.

## 7. Extended analysis: browser behaviour in detail

CORS is easy to misconfigure because the browser, not the server, enforces it. Understanding what the browser does with each header makes the policy predictable. A cross-origin request begins with a check of the page origin against the target origin. If they differ, the browser attaches an `Origin` header. The server decides whether to allow the read by returning `Access-Control-Allow-Origin`. If the response lacks that header, the browser blocks the JavaScript from reading it. The request itself may still have reached the server and changed state.

This distinction is crucial for state-changing requests. A simple cross-origin POST with a content type of `application/x-www-form-urlencoded` can be sent without a preflight. The browser blocks the response, but the server has already processed the write. A CORS policy therefore does not prevent cross-site writes. The note [[API-CSRF-Risks]] explains the defences: same-site cookies, tokens, and origin checks. A secure API combines strict CORS with these controls.

A preflight is sent when the request uses a non-simple method or a header that the browser considers non-simple. The browser sends OPTIONS with `Access-Control-Request-Method` and `Access-Control-Request-Headers`. The server answers with the allowed values. The browser then sends the real request only if the preflight succeeds. A server that answers OPTIONS with a 405 blocks legitimate clients entirely. A server that answers OPTIONS too permissively may allow methods it would otherwise reject.

The following commands test preflight and actual responses against a local service.

```bash
curl -i -X OPTIONS http://127.0.0.1:8000/data \
  -H 'Origin: http://127.0.0.1:5173' \
  -H 'Access-Control-Request-Method: PUT' \
  -H 'Access-Control-Request-Headers: authorization'
curl -i http://127.0.0.1:8000/data -H 'Origin: https://attacker.local'
```

The first command simulates a preflight from an allowed local origin. The second sends a request from an untrusted origin. The `-i` flag prints headers. Illustrative outcomes are a 204 with allow headers for the first and a 200 with no CORS headers for the second. These outcomes are not captured evidence. Verify against the running service. A common error is to test only the actual request and never the preflight.

> [!warning]+ Wildcard with credentials
>
> The combination of `Access-Control-Allow-Origin: *` and `Access-Control-Allow-Credentials: true` is rejected by browsers. A developer who sees a broken client may then reflect the origin instead, which accepts every site. The correct fix is to list exact trusted origins.

Caching interacts with CORS in a subtle way. If a response varies by origin, the server must say so with `Vary: Origin`. Without it, a shared cache may store the response for one origin and serve it to another. If the response is private, `Cache-Control: private` or `no-store` is also needed. The note [[HTTP-Caching-and-Conditional-Requests]] explains both headers.

A final review question is whether the API needs CORS at all. A server-to-server API used only by programs has no browser clients and can omit CORS entirely. A browser-facing API needs a small, exact list. Removing unnecessary CORS configuration reduces both complexity and attack surface. The note [[Backend-for-Frontend]] explains a pattern where browser clients call a same-origin backend that holds credentials, avoiding cross-origin API calls altogether.

## 8. Final considerations

CORS policy should be tested in every environment. A development configuration often allows all origins for convenience, and a deployment script may copy that configuration to production. A build check can read the deployed configuration and assert that the wildcard is absent. A runtime test can send an untrusted origin and assert that no allow header appears. The note [[API-Security-Automation]] explains how to add such checks to a pipeline.

A second consideration is the difference between reading and writing. CORS controls whether JavaScript can read a response. It does not stop a request from reaching the server. A state-changing endpoint therefore needs independent protection against cross-site requests. Same-site cookies, synchronizer tokens, and origin checks are described in the common vulnerabilities chapter. A team that relies on CORS alone for write protection has a gap.

The final question is whether the allowlist is still correct. Origins change as applications are reorganised. An old origin left in the list becomes a forgotten entry point. Review the list on a schedule and remove entries that no longer serve a client. A short list is easier to reason about and easier to test.

## Closing analysis

CORS is often described as a security feature, which leads to the wrong expectations. It is a browser policy that protects users by limiting which pages may read a response. It does not protect the server, and it does not stop non-browser clients. A correct implementation reduces a specific risk; it does not replace authentication, authorization, or cross-site request forgery defences.

A final review asks whether CORS is needed at all. A server-to-server API has no browser clients and can omit it. A browser-facing API needs an exact allowlist, no wildcard with credentials, a `Vary: Origin` header when responses differ, and correct preflight handling. The list should be short and reviewed on a schedule. An old development origin left in production is a forgotten entry point.

A test matrix should cover four cases. An allowed origin receives the expected header. A disallowed origin receives none. A preflight with an unexpected method is rejected. A credentialed request receives a specific origin rather than a wildcard. The note [[Same-Origin-Policy-Overview]] explains the browser default that CORS relaxes, and [[API-CSRF-Risks]] explains why cross-site writes need separate controls.

## Final deep dive: cross-origin requests in practice

A developer debugging CORS often sees a response in the network tool but an error in the JavaScript console. This happens because the browser received the response and then chose not to expose it to the page. The server did its job and the browser enforced the policy. Understanding this sequence prevents a common mistake: weakening the server policy to fix a client problem that has a different cause.

The first thing to check is the exact origin string. A scheme, host, and port must all match. A request from `http://localhost:5173` is not the same origin as one from `http://127.0.0.1:5173`. A request from `https://app.local` is not the same as one from `https://app.local:443` in some browser comparisons because normalisation differs. An allowlist that contains one spelling will reject the other. Use exact strings taken from observed requests rather than assumed ones.

The second thing to check is credentials. A cross-origin request that includes cookies or an authorization header needs both a client setting and a server header. The client must set credentials to include. The server must return a specific origin and set `Access-Control-Allow-Credentials` to true. A wildcard origin cannot be used in this case. A developer who omits one half of the pair will see a failure that looks like a server problem.

The third thing to check is the preflight. A request with a custom header such as `Authorization` or a method such as PUT triggers an OPTIONS request. The server must answer with `Access-Control-Allow-Methods` and `Access-Control-Allow-Headers` that include the requested values. A framework that returns 405 for OPTIONS breaks the client. A gateway that strips the preflight headers breaks it too. The note [[Reverse-Proxies-API]] explains how proxies forward headers.

A secure configuration can be tested with a small matrix. Send a simple GET without credentials from an allowed origin. Send a preflight from an allowed origin. Send a credentialed request from an allowed origin. Send each from a disallowed origin. Confirm that disallowed requests receive no allow header. Confirm that the response carries `Vary: Origin` when the header depends on the origin. Record the observed headers so that a future change can be compared.

The security boundary is worth repeating. CORS limits reads by JavaScript in a browser. It does not stop a script, a command-line tool, or a server from calling the API. It does not stop a cross-origin write from reaching the server. Authentication, authorization, and cross-site request forgery defences remain necessary. A team that treats a strict CORS policy as complete protection has misunderstood the mechanism.

## References

- [Fetch specification: CORS and HTTP-origin headers - WHATWG](https://fetch.spec.whatwg.org/#http-cors-protocol) - Web Hypertext Application Technology Working Group. Accessed 2026-11-26.
- [MDN Web Docs: Cross-Origin Resource Sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) - Mozilla. Accessed 2026-11-26.
- [FastAPI CORS middleware documentation](https://fastapi.tiangolo.com/tutorial/cors/) - FastAPI project. Accessed 2026-11-26.
- [Express cors middleware](https://github.com/expressjs/cors) - Express.js project. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide: Testing CORS](https://owasp.org/www-project-web-security-testing-guide/) - OWASP. Accessed 2026-11-26.
- [OWASP Cross-Origin Resource Sharing Misconfiguration](https://owasp.org/www-community/attacks/CORS_OriginHeaderScoping_issues) - OWASP. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) - Internet Engineering Task Force. 2022. Accessed 2026-11-26.
- [Google Web Fundamentals: CORS](https://developer.chrome.com/docs/web-platform/cors/) - Google Chrome Developers. Accessed 2026-11-26.
