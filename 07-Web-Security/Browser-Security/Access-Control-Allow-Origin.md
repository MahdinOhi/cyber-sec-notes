---
title: Access-Control-Allow-Origin
aliases:
  - ACAO header
  - Access Control Allow Origin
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

# Access-Control-Allow-Origin

The Access-Control-Allow-Origin response header is the central CORS control. It tells the browser which requesting origin may read the response. This note explains the exact values, how the browser compares them, when the wildcard is safe, why caching requires Vary, and how misconfiguration exposes data. The protocol context is in [[CORS-Architecture]].

> [!info]+ Key idea
>
> Access-Control-Allow-Origin names one origin or uses the wildcard. The browser exposes a cross-origin response only when the value matches the requesting origin. A reflected or wildcard value can turn a private API into a public one for script.

## Fundamentals

### Valid values

The header accepts a small set of values.

- A single serialized origin, such as `https://app.example.com`.
- The wildcard `*` for responses that do not use credentials.
- The literal `null`, which is dangerous and should never be used as a trusted value.

The header does not accept a list of origins. To allow several origins, a server must compute the value based on the request and return one matching origin.

> [!important]+ Verified rule
>
> The wildcard `*` cannot be combined with credentialed requests. When `Access-Control-Allow-Credentials` is true, the browser requires a specific origin in this header. See [[Access-Control-Credentials]].

### How the browser decides

The browser compares the header value with the serialized origin of the page. For a non-credentialed request, an exact match or `*` exposes the body. For a credentialed request, only an exact match works. Any other value causes the browser to hide the body from script.

### Terminology

- Reflection (copying the request's Origin header into a response header).
- Wildcard (the `*` value that matches any origin for non-credentialed requests).
- Vary (a response header that tells caches which request headers affect the response).
- CORS misconfiguration (a policy that exposes data to unintended origins).

## Technical internals

### Safe and unsafe configurations

The table below compares common configurations.

| Configuration | Non-credentialed | Credentialed | Risk |
|---|---|---|---|
| `ACAO: *` | Allowed | Rejected by browser | Public data only |
| `ACAO: https://app.example.com` | Allowed | Allowed if credentials header true | Low |
| Reflect any Origin value | Allowed | Allowed | Critical if data is private |
| Allow origins ending in `example.com` | Allowed for lookalikes | Allowed | High |
| `ACAO: null` | Allowed for null-origin documents | Allowed | High |

Reflection is the most common serious error. If the server copies whatever Origin it receives, then any attacker-controlled page can read authenticated responses from a victim's browser. The attacker only needs the victim to visit the attacker's page.

### Reflection and Vary

When the response depends on the Origin header, the server must send `Vary: Origin`. Without it, a shared cache may store a response generated for one origin and serve it to another. If the cached response contains a specific origin or sensitive data, the cache can leak information. This applies even when the origin allowlist is correct.

### The `null` origin problem

Sandboxed documents, data URLs, and local files can send `Origin: null`. If the server reflects that value or treats null as allowed, those documents can read responses. This is covered in [[Origin-Reflection-and-Null-Origin]].

### Multiple origins

A server that needs to allow several origins must check the request origin against an allowlist and return that exact value. The response must vary by origin. A static wildcard is simpler but exposes the resource to every origin, which is acceptable only for genuinely public data.

### Preflight interaction

For non-simple requests, the preflight response must also carry Access-Control-Allow-Origin. A correct header on the real response is not enough if the preflight response fails the check. [[CORS-Preflight-Requests]] explains the preflight headers.

## Security analysis

### Threat model

The attacker controls a page at an untrusted origin. The goal is to make the server return a CORS header that matches that origin. Techniques include reflection, suffix matching, null origin, and trusting a subdomain of a trusted name.

### Impact

- Reading authenticated API responses from a victim browser.
- Exposure of personal data, tokens, or messages.
- Bypass of client-origin restrictions that developers mistakenly treat as security.
- Cache leakage when Vary is missing.

### Detection

1. Send a request with a local test origin and inspect the header.
2. Try a lookalike domain such as `app.example.com.attacker.test`.
3. Try `Origin: null`.
4. Verify that `Vary: Origin` is present when the header is computed.
5. Check that credentialed responses use a specific origin.

> [!warning]+ Safety boundary
>
> Inspect only your own lab server. Do not test the CORS policy of a third-party service.

### Prevention principles

1. Use an explicit allowlist of exact serialized origins.
2. Never reflect arbitrary origins.
3. Never allow `null`.
4. Use the wildcard only for public, non-credentialed resources.
5. Add `Vary: Origin` when the value depends on the request.
6. Enforce server-side authorization regardless of CORS.

## Practical implementation

### Secure header generation

```python
# Illustrative exact CORS policy for a local lab.
from flask import Flask, request, make_response

app = Flask(__name__)
ALLOWED = {"http://127.0.0.1:8000", "https://app.lab.test"}

@app.get("/api/profile")
def profile():
    origin = request.headers.get("Origin")
    response = make_response({"status": "ok"})
    if origin in ALLOWED:
        response.headers["Access-Control-Allow-Origin"] = origin
        response.headers["Vary"] = "Origin"
    return response
```

Explain the code. The allowlist contains exact origins. Only a matching request receives the header. `Vary: Origin` protects caches. Dependencies are Flask 3.x. Expected output is a header for allowed origins and none for others. Security implication: exact matching prevents lookalike domains. A common error is using `origin.startswith(ALLOWED)` or a substring check. Verify with a lookalike origin in the lab.

### Vulnerable reflection for contrast

```python
# Vulnerable illustrative reflection for a local lab only.
@app.get("/api/secret")
def secret():
    response = make_response({"balance": 1000})
    response.headers["Access-Control-Allow-Origin"] = request.headers.get("Origin", "*")
    return response
```

Explain the flaw. The server copies any origin, so any page can read the response. It also has no `Vary` header. If credentials are accepted, the impact is severe. Expected output is a matching header for every test origin. Security implication: the browser will expose this data to any site the victim visits. A common error is using reflection only in development and forgetting to remove it. Verify by requesting from a disallowed local origin and observing the header.

### Inspecting the header with curl

```bash
curl -sS -i http://127.0.0.1:8100/api/profile \
  -H "Origin: http://evil.lab.test" | grep -i "access-control-allow-origin\|vary"
```

Purpose: the command checks whether a disallowed origin receives the header. Prerequisites are the local server. Expected output is no allow-origin line for the denied case. Security implication: a missing header means the browser hides the body from that origin. A common error is assuming the server rejected the request; it may still have processed it. Verify by checking the server's local log.

## Advanced topics

### Wildcard with public data

For a public endpoint with no cookies or authorization, `Access-Control-Allow-Origin: *` is safe and simple. The data is already public to any client. Adding credentials to such an endpoint changes the requirement to a specific origin.

### CORS and multi-tenant applications

A multi-tenant application hosted under one registrable domain may have several origins by port or subdomain. Use exact allowlists per tenant. Avoid broad suffix rules that let one tenant read another's data. Consider origin-based clustering for stronger process separation.

### Relationship to other categories

A permissive CORS policy that exposes another user's data maps to [[A01-2025-Broken-Access-Control]] at the Top 10 level, or to [[A02-2025-Security-Misconfiguration]] when it is a deployment setting. The header mechanics are described here. See [[Secure-CORS-Configuration]] for the full defensive checklist.

## Common mistakes and misconceptions

1. Returning a list of origins in one header. The browser does not accept it.
2. Reflecting the Origin header without validation.
3. Using suffix matching on host names.
4. Omitting `Vary: Origin` on reflected responses.
5. Combining wildcard origin with credentials and expecting it to work.

## Summary

Access-Control-Allow-Origin is the response header that controls cross-origin reads. Use an exact serialized origin for private data, the wildcard only for public non-credentialed resources, never `null`, and always add Vary when the value depends on the request. Enforce authorization on the server regardless of CORS.


## Historical background and evolution

The allow-origin header was the first CORS response header implemented in browsers. Early implementations accepted a single origin or the wildcard. Lists of origins were never part of the design, which surprises developers who expect a comma-separated value. The workaround is to compute the answer from the request and return one matching value. That computation is where reflection bugs appear.

Over time, browsers added strict rules for credentials and caching. The `Vary` requirement was not optional in practice: caches that ignored it mixed responses across origins. Modern guidance treats reflection without Vary as two findings, one for access control and one for caching.

## Worked example: an origin allowlist service

A local application has two trusted browser clients. One runs at `http://127.0.0.1:8000` and one at `http://localhost:8200`. The API returns order summaries. A developer needs to allow both clients. The correct approach stores both serialized origins in a set and returns the one that matches the request.

```python
# Secure multi-origin CORS response for a local lab.
from flask import Flask, request, make_response

app = Flask(__name__)
ALLOWED = {"http://127.0.0.1:8000", "http://localhost:8200"}

@app.get("/api/orders")
def orders():
    origin = request.headers.get("Origin")
    response = make_response({"orders": []})
    if origin and origin in ALLOWED:
        response.headers["Access-Control-Allow-Origin"] = origin
        response.headers["Vary"] = "Origin"
    return response
```

Purpose: the code returns exactly one matching origin and tells caches that the response depends on the Origin header. Dependencies are Flask 3.x. Input is the request origin. Output is an order list with headers. Security implication: set membership is exact, so a lookalike host is rejected. A common error is using a regular expression that matches a suffix. Verify by sending `http://127.0.0.1:8000.evil.test` in the lab and confirming no header is returned.

## Comparison of configuration styles

| Style | Example value | Suitable for | Main risk |
|---|---|---|---|
| Static single origin | `https://app.example.com` | One first-party client | Needs update when client changes |
| Computed allowlist | origin from set | Several known clients | Reflection bugs if validation is weak |
| Wildcard | `*` | Public data only | Exposes private data if reused |
| Reflection | echo request origin | Nothing safe | Critical with credentials |
| Null acceptance | `null` | Nothing safe | Reaches sandboxed documents |

Use the table during design reviews. If a private endpoint uses any row except the first two, treat it as a finding. If a public endpoint uses a wildcard, confirm that no cookie or authorization is involved.

## Pitfalls seen in real deployments

A frequent mistake is returning multiple origins in one header, such as `https://a.test, https://b.test`. Browsers do not accept a list, so the page fails to read the response. Developers then switch to reflection to make it work. The correct fix is computed single-origin selection.

A second mistake is normalizing origins with custom code. Lowercasing the scheme is safe, but removing a port or truncating a host changes the security decision. Use the platform URL parser to serialize origins. A third mistake is forgetting the header on error responses. An error page that omits CORS headers produces confusing client behavior. Apply the policy consistently to success and error responses of the same endpoint.

## Research and current practice

Private network access rules in browsers add a new consideration. A public page that calls a local service may be blocked before CORS is evaluated. Applications that legitimately do this need to plan for the new checks. Research on cache poisoning also shows that reflected headers without Vary can be exploited even when the origin allowlist is correct.

OWASP guidance places permissive CORS under configuration and access control categories. Current testing guides recommend checking allowed, disallowed, lookalike, and null origins. Keep those four cases as automated tests. When a framework is upgraded, rerun them because middleware defaults can change.


## Extended discussion: why a list of origins is not accepted

Developers often expect the allow-origin header to accept several values because other headers do. The CORS protocol does not. The browser compares a single value with the requesting origin. Returning a comma-separated list fails the comparison and the body stays hidden. This design forces the server to make a decision per request, which in turn makes reflection bugs possible. Understanding the constraint helps explain why exact allowlist code must exist on the server.

The computation is straightforward. Parse the Origin header, compare it with a set of serialized origins, and return the matching value. If there is no match, return no header. Add Vary so caches do not mix the results. The response body itself is unchanged. A browser from a disallowed origin still receives the bytes over the network; it simply cannot expose them to script. This is why server authorization is the real control.

## Extended discussion: subdomains and multi-tenant risk

A common design hosts several tenants under subdomains of one registrable domain. A team may allow any origin ending with the registrable domain, reasoning that all subdomains are trusted. That reasoning fails in two ways. First, lookalike domains can end with the trusted string without being subdomains. Second, a compromised or user-controlled subdomain becomes a bridge into every tenant's data.

Use explicit origins for multi-tenant applications. If the set is large, generate it from a registry of known tenant domains and review changes to that registry. Combine this with origin-based process isolation where supported. The browser defense and the server allowlist then agree about which origins are distinct.

```python
# Illustrative tenant origin registry for a local lab.
TENANT_ORIGINS = {
    "https://tenant-a.lab.test",
    "https://tenant-b.lab.test",
}

def allow_header(origin):
    if origin in TENANT_ORIGINS:
        return origin
    return None
```

Explain the code. The registry is an explicit set. There is no suffix rule. Output is the origin itself or None. Dependencies are Python 3.11. Security implication: adding a tenant is a deliberate reviewed change. A common error is deriving trust from the host suffix. Verify with a lookalike host in the lab.

## Extended discussion: cache interaction in detail

A shared cache keys responses by URL by default. If the response body or headers depend on the Origin request header, the cache must include Origin in its key. The Vary header communicates this. Without it, a response generated for tenant A may be served to tenant B. The body may be identical, but the allow-origin header will be wrong. In some applications the body itself is personalised, which makes the leak worse.

For authenticated responses, add `Cache-Control: private` to prevent shared caching altogether. Use `no-store` for highly sensitive data. The CORS header and the cache header solve different problems and both are needed. A response with an exact allow origin but no Vary is still a finding.

## Extended discussion: reviewing a CORS header in a report

When reviewing a report, first identify which origin was sent and which value was returned. A match for a trusted origin is expected. A match for an attacker-controlled origin is a finding. A wildcard is acceptable only if the data is public and the request is not credentialed. A null match is always a finding.

Next check whether credentials were involved. A credentialed response with reflection is critical. A non-credentialed response with reflection is still a configuration weakness because it signals that the allowlist is not enforced. Record the exact request and response headers as evidence. Do not infer the policy from a single request; test the four cases described above.

Finally map the finding to a current category. Use the verified 2025 names. A data exposure caused by permissive CORS maps to A01 Broken Access Control. A deployment default maps to A02 Security Misconfiguration. Reference the official OWASP introduction for the names and the edition. Never write an old category number for a 2025 report.


## Final review points

A report writer should cite the current Fetch Standard when describing the comparison rule, because the W3C CORS document is older and the algorithm is now maintained in Fetch. Record the access date. The verified 2025 OWASP names must be used when mapping the finding to a category. A CORS exposure of private data belongs to A01 Broken Access Control. A deployment default belongs to A02 Security Misconfiguration. Avoid the older 2021 numbers in a 2025 report.

Keep the allowlist beside the route definition so that both change together. When a client is retired, remove its origin. When a client changes host or port, update the exact value. Every change should trigger the four-origin test: trusted, unknown, lookalike, and null. That small test set catches the majority of configuration regressions and makes the policy auditable.


## Closing summary for reviewers

When you read this header in a response, ask three questions in order. Is the value the exact origin of the requesting page? Is the response public if the value is a wildcard? Is Vary present when the value was computed? A yes on the first question is expected for a trusted first-party client. A yes on a wildcard for a private response is a finding. A missing Vary is a separate caching finding even when the origin is correct.

Record the evidence as request and response header pairs. State the OWASP edition used in the mapping. The 2025 names are required. Use A01 Broken Access Control for a private data exposure and A02 Security Misconfiguration for a deployment default. This keeps the report clear and actionable.


## Diagram: the header decision

The diagram below shows how the browser decides whether to expose a response.

```mermaid
flowchart TD
  A["Cross-origin response"] --> B{"Allow Origin present"}
  B -->|no| C["Hide body from script"]
  B -->|yes| D{"Matches requesting origin"}
  D -->|no| E{"Is it wildcard"}
  E -->|no| C
  E -->|yes| F{"Request credentialed"}
  F -->|yes| C
  F -->|no| G["Expose body to script"]
  D -->|yes| H{"Request credentialed"}
  H -->|yes| I{"Credentials header true"}
  I -->|no| C
  I -->|yes| G
  H -->|no| G
```

Read the diagram as a gate with several branches. An exact origin works for both credentialed and non-credentialed requests when the credentials header is correct. A wildcard works only when no credentials are involved.

## References

- [MDN: Access-Control-Allow-Origin](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Allow-Origin) — Mozilla. Accessed 2026-11-26.
- [Fetch Standard: Access-Control-Allow-Origin](https://fetch.spec.whatwg.org/#http-access-control-allow-origin) — WHATWG. Accessed 2026-11-26.
- [W3C CORS specification](https://www.w3.org/TR/cors/) — W3C. Accessed 2026-11-26.
- [MDN: Vary header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Vary) — Mozilla. Accessed 2026-11-26.
- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111) — IETF. 2022. Accessed 2026-11-26.
- [OWASP Cross-Origin Resource Sharing Misconfiguration](https://owasp.org/www-community/attacks/CORS_Misconfiguration) — OWASP. Accessed 2026-11-26.
- [PortSwigger: Exploiting CORS misconfigurations](https://portswigger.net/web-security/cors) — PortSwigger. Accessed 2026-11-26.
- [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/) — OWASP. Accessed 2026-11-26.
