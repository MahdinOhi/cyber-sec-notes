---
title: Wildcard Origin Risks
aliases:
  - CORS Wildcard Risks
  - Wildcard CORS
tags:
  - web-security
  - browser
  - cors
  - misconfiguration
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Wildcard Origin Risks

The wildcard value `*` in CORS headers is convenient and often misunderstood. It is safe only for genuinely public data. When an endpoint returns authenticated or sensitive information, a wildcard origin allows any site to read that data through a victim's browser. This note explains where the wildcard is allowed, where it is rejected, and how misuse leads to data theft.

> [!info]+ Key idea
>
> A wildcard origin means every site may read the response. That is fine for public resources and dangerous for private ones. Credentialed requests can never use the wildcard because the browser rejects the combination.

## Fundamentals

### Where wildcard is valid

The wildcard appears in `Access-Control-Allow-Origin` for non-credentialed requests. The browser accepts it and exposes the response body to script from any origin. It also appears in preflight responses for allowed methods and headers in some configurations.

> [!important]+ Verified rule
>
> When a request includes credentials, `Access-Control-Allow-Origin: *` is not accepted. The browser requires a specific origin even if `Access-Control-Allow-Credentials: true` is present. See [[Access-Control-Credentials]].

### When wildcard is safe

Use the wildcard only when all of the following are true.

1. The data is already public to anyone.
2. The endpoint does not depend on cookies or authorization.
3. The response contains no per-user or per-tenant information.
4. There is no state change triggered by the request.

Examples include public documentation, static assets, and open data feeds.

### Terminology

- Wildcard (the `*` value that matches all origins).
- Public resource (data available to any caller).
- Private resource (data that requires identity or authorization).
- Reflection (copying the request origin into a response header).

## Technical internals

### Why wildcard is dangerous with private data

A browser attaches cookies based on the target domain, not the requesting page. If a victim is logged into a private application and visits an attacker page, the attacker can make a cross-origin request. The browser sends the victim's cookies. If the application returns `Access-Control-Allow-Origin: *`, the attacker's script can read the authenticated response.

Even when the request is not credentialed, a wildcard can expose data that the application considered protected by network location or by client-side checks. Non-browser clients already ignore CORS, so CORS was never an access control.

### Wildcard versus reflection

A wildcard grants access to everyone explicitly. Reflection grants access to whoever asks. Both are dangerous for private data, but reflection is worse because it also bypasses any assumption that the origin list is controlled. [[Origin-Reflection-and-Null-Origin]] explains reflection in detail.

The diagram below shows the two failure modes.

```mermaid
flowchart TD
  A["Attacker page"] --> B["Request to private API"]
  B --> C["Browser attaches victim cookies"]
  C --> D["Server returns wildcard origin"]
  C --> E["Server reflects attacker origin"]
  D --> F["Browser exposes private data"]
  E --> F
  F --> G["Attacker reads data"]
```

Read the diagram as two paths to the same outcome. Wildcard and reflection both end with exposed data. The fix is an exact allowlist and server-side authorization.

### Preflight and wildcard

A preflight response may include a wildcard origin for non-credentialed requests. If the actual request becomes credentialed, the wildcard fails at the response stage. Designers should not rely on a wildcard in preflight as a sign that credentials are supported.

### Wildcard in other headers

`Access-Control-Allow-Methods` and `Access-Control-Allow-Headers` may use wildcards in some contexts, but browser support varies. For methods, the wildcard is treated literally in some implementations, so list the methods you actually allow. Explicit values are clearer and safer.

## Security analysis

### Threat model

The attacker controls a page and wants to read a private response. Prerequisites are that the victim visits the attacker page and that the target server uses a wildcard or reflected CORS policy.

### Impact

- Theft of personal or financial data.
- Exposure of internal API responses.
- Leakage of tokens embedded in responses.
- Loss of trust and regulatory consequences.

### Detection

1. Inspect responses from private endpoints for `Access-Control-Allow-Origin: *`.
2. Check whether any credentialed endpoint uses a wildcard.
3. Try a local test origin and confirm whether the body becomes readable.
4. Review framework CORS defaults, which often allow all origins.
5. Verify that caches do not store wildcard responses for private data.

> [!warning]+ Safety boundary
>
> Test only your own lab server. Do not inspect the CORS policy of third-party private services.

### Prevention principles

1. Use wildcard only for public data.
2. Replace wildcard with an exact origin allowlist on private endpoints.
3. Never combine wildcard with credentials.
4. Enforce server-side authorization on every endpoint.
5. Review framework defaults before deployment.

## Practical implementation

### A dangerous wildcard response

```python
# Vulnerable illustrative wildcard policy for a local lab only.
from flask import Flask, make_response

app = Flask(__name__)

@app.get("/api/private")
def private_data():
    response = make_response({"balance": 1000})
    response.headers["Access-Control-Allow-Origin"] = "*"
    return response
```

Explain the flaw. The response contains account data and is marked readable by any origin. Any page the victim visits can fetch it and read the body. Expected output is a response with the wildcard header. Security implication: this is a critical misconfiguration when the data is private. A common error is applying a global wildcard CORS policy to all routes. Verify by fetching from a local attacker page and observing readable data.

### The secure replacement

```python
# Secure exact-origin replacement for a local lab.
ALLOWED = {"https://app.lab.test"}

@app.get("/api/private")
def private_data_secure():
    from flask import request
    origin = request.headers.get("Origin")
    response = make_response({"balance": 1000})
    if origin in ALLOWED:
        response.headers["Access-Control-Allow-Origin"] = origin
        response.headers["Vary"] = "Origin"
    return response
```

Explain the fix. The header is added only for the exact allowed origin. `Vary: Origin` protects caches. Dependencies are Flask 3.x. Expected output is a header only for the trusted origin. Security implication: other origins receive the response body over the network but the browser hides it from script. Server-side authorization still decides whether the request should succeed. Verify from two local origins.

### Detecting wildcard with curl

```bash
curl -sS -i http://127.0.0.1:8100/api/private \
  -H "Origin: http://evil.lab.test" | grep -i "access-control-allow-origin"
```

Purpose: the command checks whether a private endpoint returns a wildcard for an untrusted origin. Prerequisites are the local server. Expected output in the vulnerable case is the wildcard line. Security implication: a wildcard on a private endpoint is a finding. A common error is testing without an Origin header, which may hide the behavior. Verify by repeating with several local origin values.

## Advanced topics

### Framework defaults

Many CORS libraries default to allowing all origins. This accelerates development but creates a deployment trap. Set explicit configuration before release and add a test that fails when the wildcard appears on a private route.

### Public data and caching

For public resources, wildcard CORS enables legitimate cross-origin applications. Combine it with long cache lifetimes and no credentials. Ensure the response truly is public, because a cached public response can be served widely.

### Relationship to other categories

Wildcard CORS that exposes user data maps to [[A01-2025-Broken-Access-Control]] because the root cause is an authorization exposure. When it comes from a deployment default, it also maps to [[A02-2025-Security-Misconfiguration]]. The browser mechanics are here; the full defense is in [[Secure-CORS-Configuration]].

## Common mistakes and misconceptions

1. Believing wildcard CORS protects a private endpoint because it is a header.
2. Combining wildcard with credentials and expecting it to work.
3. Applying a global wildcard policy to every route.
4. Assuming a blocked browser response means no data was returned.
5. Forgetting that non-browser clients ignore CORS entirely.

## Summary

The wildcard origin exposes a response to every origin. It is safe only for public, non-credentialed data. On private endpoints it enables cross-origin data theft, and the browser rejects it for credentialed requests. Use exact origin allowlists, enforce server authorization, and audit framework defaults.


## Historical background and evolution

When cross-origin resource sharing was first added to browsers, developers needed a simple way to opt in to sharing. The wildcard value was the simplest option. Early documentation showed it in examples because examples used public test data. Over time, single-page applications moved more private data behind APIs, and the same examples were copied into authenticated endpoints. That copy step is the origin of most wildcard findings today.

Browsers later tightened the rules around credentials. The combination of wildcard origin and credentials was rejected, which prevented one class of incident. The wildcard itself remained valid for public data. This history explains why the header is not deprecated: it has a legitimate use, but that use is narrower than many teams assume.

The OWASP Top 10 2021 category A06 Vulnerable and Outdated Components did not cover this issue directly. The 2025 edition moved configuration concerns up to A02 Security Misconfiguration. A wildcard CORS policy on a private endpoint is a configuration mistake with an authorization consequence. Depending on the root cause, a report can cite either A01 Broken Access Control or A02 Security Misconfiguration. State which one you chose and why.

## Worked example: a partner dashboard

Consider a local application that exposes a dashboard endpoint at `http://127.0.0.1:8100/api/dashboard`. The response contains revenue figures for the logged-in user. A developer wants a partner page at `http://localhost:8200` to display a summary. The quickest change is to add a wildcard header to the response. Every site can now read the revenue figures whenever a victim visits it.

The corrected design has three parts. First, the server keeps an exact allowlist containing the partner origin only. Second, the response includes `Vary: Origin` so that a shared cache cannot mix the partner response with another. Third, the dashboard endpoint still checks the session identifier and scopes the data to that user. CORS decides whether the browser shares the response with the partner page. It does not decide whether the data belongs to the caller.

```python
# Secure dashboard response for a local lab.
from flask import Flask, request, make_response

app = Flask(__name__)
PARTNER = "http://localhost:8200"

@app.get("/api/dashboard")
def dashboard():
    session_user = current_user_from_session(request)
    data = build_dashboard(session_user)
    response = make_response(data)
    if request.headers.get("Origin") == PARTNER:
        response.headers["Access-Control-Allow-Origin"] = PARTNER
        response.headers["Vary"] = "Origin"
    return response
```

Purpose of the example: it shows that the origin check and the data scoping are separate decisions. Dependencies are Flask 3.x and a local session stub. Input is the request with its Origin header and session cookie. Output is the dashboard data with a header for the partner only. Security implication: removing CORS would hide the body from the partner page but would not protect the data from a direct client. A common error is treating the origin check as the authorization check. Verify by calling the endpoint with a different local origin and with a session belonging to another dummy user.

## Comparison with related mechanisms

| Mechanism | What it controls | Attacker outside a browser | Protects private data |
|---|---|---|---|
| Wildcard CORS origin | Which origins script may read | Ignored | No |
| Exact CORS origin | Which one origin script may read | Ignored | No, by itself |
| SameSite cookie | When a browser sends a cookie | Ignored | Partly, against cross-site writes |
| Server authorization | Whether the caller may see data | Enforced | Yes |

Read the table as a set of layers. CORS and SameSite are browser behaviors. A command-line client bypasses both. Only server authorization protects the data itself. A wildcard policy fails at the first layer and does not affect the others.

## Pitfalls seen in real deployments

A global CORS middleware is a frequent source of wildcard findings. A developer configures it once at application startup to make development easier. The setting is inherited by every route, including administrative endpoints. A private route that never needed CORS now exposes responses to every origin. The fix is to scope middleware to public routes and to add a test that fails when a private route returns a wildcard.

A second pitfall is the preflight response. An application may return a wildcard on OPTIONS but an exact origin on the real response. This is not a security failure, but it causes confusing behavior. Keep the two policies consistent. A third pitfall is caching. A wildcard response generated for one origin can be stored by a shared cache and served widely. For authenticated responses, add `Cache-Control: private` or `no-store` regardless of the CORS decision.

## Research and current practice

Browser vendors are adding restrictions on requests from public sites to private network addresses. These rules reduce the value of wildcard CORS for reaching local devices. Security researchers have also shown that response timing and cache behavior can leak information even when the body is hidden. The practical lesson is that CORS is a read-control layer, not a confidentiality guarantee.

Current guidance from OWASP treats permissive CORS as a configuration weakness with authorization impact. Automated scanners detect the header but cannot decide whether the data is sensitive. A human must classify the endpoint. Pair scanner output with a manual review of each route that returns a wildcard. Record the classification so future changes do not silently turn a public policy into a private-data exposure.


## Extended discussion: classifying a response before choosing a header

The safest way to avoid a wildcard finding is to classify every response before adding any CORS header. Start with the data itself. Ask whether the response changes depending on who is calling. If two different users receive different bodies, the response is private. If every caller receives the same bytes, the response is public. This test is more reliable than looking at the route name, because an endpoint named `public.json` can still include per-user state in a cache or a personalised greeting.

Next ask whether the request requires identity. A session cookie, a bearer token, or a client certificate makes the request credentialed. Credentialed requests cannot use a wildcard origin, so the header choice is made for you. The browser enforces this rule even if the server sends an invalid combination. A configuration that depends on the browser to reject it is still a configuration error and should be corrected.

Finally ask whether the endpoint changes state. A GET request that writes to a database is dangerous under any CORS setting, because an image tag or a form can trigger it. The header does not protect the write. Correct the method first, then configure CORS. Teams sometimes try to fix a cross-site write problem by tightening CORS. That approach fails because the request is already processed when the response is hidden.

A practical classification record has four fields for each route: the data class, the credential requirement, the allowed methods, and the allowed origins. Keep the record beside the route definition so that it is reviewed with code changes. When a route changes from public to private, the record makes the required header change visible. Without such a record, a wildcard added for a public prototype survives into a private release.

```python
# Illustrative route classification record for a local lab.
ROUTES = {
    "/assets/logo.png": {"data": "public", "credentials": False, "origins": "*"},
    "/api/account": {"data": "private", "credentials": True,
                     "origins": {"http://127.0.0.1:8000"}},
}

def header_for(path, origin):
    rule = ROUTES[path]
    if rule["data"] == "public":
        return "*"
    if origin in rule["origins"]:
        return origin
    return None
```

Purpose of the code: it makes the classification explicit and derives the header from it. Dependencies are Python 3.11. Input is a path and a request origin. Output is a header value or None. Security implication: a single table is easier to audit than scattered header assignments. A common error is adding a new route without a record. Verify that an unlisted origin returns None in the lab.

## Extended discussion: responding to a wildcard finding

When a test report identifies a wildcard on a private endpoint, the remediation has three parts. First, remove the wildcard from that endpoint immediately. Second, determine whether any data was exposed during the time the setting was active. Logs may show cross-origin requests from unexpected origins. Third, find how the setting was introduced. A global middleware default, a copied example, and an environment-specific override are the usual causes.

Do not simply replace the wildcard with the origin used by the test. The test origin is usually a development address. Replace it with the exact production origins that need access. Record the source of those values. A configuration that is copied between environments often carries development addresses into production, which causes failures and encourages developers to restore the wildcard.

Add a regression test that asserts the private endpoint returns no allow header for an unknown origin. Add a second test that asserts the public endpoint still works with a wildcard. Keeping both tests prevents a future fix from overcorrecting. Review cache configuration at the same time. A response that was previously shared as public should be marked private after the endpoint is classified correctly.

The finding maps to A01 Broken Access Control when private data was readable by another origin, because the practical effect is an authorization exposure. It maps to A02 Security Misconfiguration when the root cause is a deployment default with no data exposure. Choose one and explain the choice in the report. Including both without explanation dilutes the finding.


## Final review point

A wildcard is a statement that the response is public. If you would not publish the body on an anonymous page, do not use the wildcard. Record that decision next to the route so that a future change in data sensitivity is visible.

## References

- [MDN: Access-Control-Allow-Origin](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Allow-Origin) — Mozilla. Accessed 2026-11-26.
- [Fetch Standard: CORS protocol](https://fetch.spec.whatwg.org/#cors-protocol) — WHATWG. Accessed 2026-11-26.
- [W3C CORS specification](https://www.w3.org/TR/cors/) — W3C. Accessed 2026-11-26.
- [OWASP Cross-Origin Resource Sharing Misconfiguration](https://owasp.org/www-community/attacks/CORS_Misconfiguration) — OWASP. Accessed 2026-11-26.
- [PortSwigger: Exploiting CORS misconfigurations](https://portswigger.net/web-security/cors) — PortSwigger. Accessed 2026-11-26.
- [OWASP Top 10:2025 A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. 2025. Accessed 2026-11-26.
- [MDN: Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) — Mozilla. Accessed 2026-11-26.
- [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/) — OWASP. Accessed 2026-11-26.
