---
title: Secure CORS Configuration
aliases:
  - CORS Hardening
  - Secure Cross-Origin Configuration
tags:
  - web-security
  - browser
  - cors
  - configuration
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Secure CORS Configuration

Secure CORS configuration means granting cross-origin reads only where they are needed, to exactly the origins that need them, with the narrowest headers. This note turns the earlier CORS notes into a practical checklist. It also restates the most important lesson: CORS is not authentication and never replaces server-side authorization. Protocol details are in [[CORS-Architecture]].

> [!info]+ Key idea
>
> Use an exact origin allowlist, separate public from private endpoints, avoid credentials unless required, never trust null or reflection, add Vary, and enforce authorization on the server. CORS controls browser reads, not identity.

## Fundamentals

### Goals of a secure policy

A secure CORS policy has four goals.

1. Public resources remain usable by legitimate cross-origin applications.
2. Private resources are readable only by the origins that genuinely need them.
3. Credentialed responses use the strictest rules.
4. Caches never mix policies derived from different origins.

These goals are achieved with configuration, not with client-side checks.

### The non-authentication rule

CORS headers are public instructions from a server to a browser. They do not identify the caller. A command-line client ignores them. A browser page from a disallowed origin can still send a request; it simply cannot read the response. Therefore every endpoint must authenticate and authorize the caller on the server. [[Cross-Origin-Requests]] explains this in detail.

> [!important]+ Verified principle
>
> Removing CORS does not secure an endpoint, and adding CORS does not authenticate a caller. Authorization must be enforced by server-side session or token checks before any protected data is returned.

### Terminology

- Allowlist (an explicit set of permitted serialized origins).
- Public endpoint (a resource available to any caller).
- Private endpoint (a resource requiring identity or authorization).
- Exact match (equality of serialized origin strings).
- Vary (the cache header that keys responses by request headers).

## Technical internals

### A decision framework

Use the following questions for each endpoint.

1. Is the data public? If yes, a wildcard origin is acceptable for non-credentialed requests.
2. Does the response depend on a session or token? If yes, it is private.
3. Must a browser page read the response? If no, omit CORS headers entirely.
4. Is the request credentialed? If yes, use an exact origin and the credentials header.
5. Does the request use non-simple methods or headers? If yes, implement OPTIONS handling.
6. Does the response vary by Origin? If yes, add `Vary: Origin`.

The diagram below summarizes the decision.

```mermaid
flowchart TD
  A["Endpoint"] --> B{"Public data"}
  B -->|yes| C["Wildcard origin allowed"]
  B -->|no| D{"Browser read needed"}
  D -->|no| E["No CORS headers"]
  D -->|yes| F{"Credentialed"}
  F -->|yes| G["Exact origin plus credentials true"]
  F -->|no| H["Exact origin allowlist"]
  G --> I["Add Vary Origin"]
  H --> I
  C --> J["Server authorization still required"]
  E --> J
  I --> J
```

Read the diagram as a gate sequence. Every path ends at server authorization. That final node is the most important part of the framework.

### Header checklist

| Header | Safe configuration |
|---|---|
| Access-Control-Allow-Origin | Exact origin, or wildcard only for public data |
| Access-Control-Allow-Credentials | `true` only when credentials are required |
| Access-Control-Allow-Methods | Only methods actually used |
| Access-Control-Allow-Headers | Only headers actually used |
| Access-Control-Expose-Headers | Only response headers the client needs |
| Access-Control-Max-Age | Reasonable duration, not excessive |
| Vary | Include Origin when the response depends on it |
| Cache-Control | `private` or `no-store` for authenticated responses |

### Framework configuration

Most frameworks provide CORS middleware. Use explicit configuration.

```javascript
// Secure Express CORS configuration for a local lab.
const express = require("express");
const app = express();

const ALLOWED = new Set(["http://127.0.0.1:8000"]);

app.use((req, res, next) => {
  const origin = req.headers.origin;
  if (origin && ALLOWED.has(origin)) {
    res.setHeader("Access-Control-Allow-Origin", origin);
    res.setHeader("Access-Control-Allow-Credentials", "true");
    res.setHeader("Vary", "Origin");
  }
  if (req.method === "OPTIONS") {
    res.setHeader("Access-Control-Allow-Methods", "GET, POST");
    res.setHeader("Access-Control-Allow-Headers", "Content-Type");
    return res.status(204).end();
  }
  next();
});
```

Explain the code. The allowlist is a set of exact origins. The credentials header is set only for allowed origins. Vary protects caches. OPTIONS is answered directly. Dependencies are Node.js 20 and Express. Expected output is the headers for the trusted local origin. Security implication: centralized middleware reduces route-level mistakes. A common error is using `origin: "*"` in a CORS package default. Verify with a disallowed local origin.

### Server-side authorization remains mandatory

```python
# Secure authorization independent of CORS configuration.
def get_account(account_id: int, session_user: int):
    if lookup_owner(account_id) != session_user:
        raise PermissionError("not authorized")
    return fetch_account(account_id)
```

Explain the code. The function checks ownership from server-side identity. It never reads the Origin header. This control protects against browsers, scripts, and command-line clients alike. Dependencies are Python 3.11 and a local data stub. Expected output is the account or an error. Security implication: this is the real security boundary. A common error is assuming CORS already blocked the request. Verify with a local script calling the endpoint directly.

## Security analysis

### Threat model

The attacker wants to read private data through a victim's browser. They rely on misconfiguration: reflection, wildcard, null acceptance, broad method lists, or missing Vary. The defense is exact configuration plus server authorization.

### Impact of misconfiguration

- Cross-origin data theft.
- Cross-origin privileged operations after permissive preflight.
- Cache leakage across origins.
- False confidence that CORS protects an endpoint.

### Detection and verification

1. List every endpoint and classify it as public or private.
2. Inspect response headers for each class.
3. Test allowed, disallowed, lookalike, and null origins.
4. Confirm preflight responses match the real policy.
5. Verify `Vary: Origin` on any reflected response.
6. Confirm that a direct client cannot read private data without credentials.
7. Add automated tests that fail on wildcard or null in private endpoints.

> [!warning]+ Safety boundary
>
> Verify only in local labs or authorized environments. Do not probe third-party CORS policies.

### Prevention principles

1. Default to no CORS headers.
2. Add CORS only where a browser client needs it.
3. Use exact serialized origins.
4. Keep public and private endpoints separate.
5. Avoid credentials unless required.
6. Never allow null.
7. Add Vary when responses depend on Origin.
8. Keep authorization on the server.

## Practical implementation

### A verification script for local responses

```python
# Illustrative CORS policy checker for a local lab.
import requests

TARGET = "http://127.0.0.1:8100/api/data"
ORIGINS = ["https://app.lab.test", "https://evil.lab.test", "null"]

for origin in ORIGINS:
    response = requests.get(TARGET, headers={"Origin": origin}, timeout=5)
    allow = response.headers.get("Access-Control-Allow-Origin", "none")
    print(origin, "->", allow)
```

Explain the code. The script sends a local request with several origins and prints the resulting allow header. Dependencies are Python 3.11 and the `requests` library. Expected output is illustrative lines showing the exact origin allowed and others denied. Security implication: automated checks make drift visible. A common error is testing only the trusted origin. Verify that the null and attacker values are denied.

### Testing with curl

```bash
for o in "https://app.lab.test" "https://evil.lab.test" "null"; do
  echo "Origin $o"
  curl -sS -I http://127.0.0.1:8100/api/data -H "Origin: $o" |
    grep -i "access-control-allow-origin\|vary"
done
```

Purpose: the loop checks several origins against a local endpoint. `-I` requests headers only. Prerequisites are the local server and bash. Expected output is a header block per origin. Security implication: only the trusted origin should receive an allow header. A common error is quoting the header incorrectly. Verify that Vary is present when reflection is used.

## Advanced topics

### CORS and API gateways

Api gateways can enforce CORS centrally for many services. Configure the gateway with exact origins and handle OPTIONS there. Ensure backend services do not add conflicting headers. Duplicate or contradictory CORS headers can confuse the browser.

### Continuous integration checks

Add tests that assert CORS headers for each endpoint class. A private endpoint test should assert that disallowed origins receive no allow header and that null is rejected. A public endpoint test should confirm wildcard use. These checks catch accidental changes when middleware configuration is edited.

### Relationship to other browser controls

CORS works alongside the Same-Origin Policy, site isolation, storage partitioning, and security headers. [[Same-Origin-Policy]] gives the base rule. [[Site-Isolation]] explains process separation. [[Browser-Storage-Boundaries]] explains storage scope. None of these controls authenticate a user.

## Common mistakes and misconceptions

1. Believing CORS is a server-side access control.
2. Leaving development wildcard settings in production.
3. Reflecting origins with credentials enabled.
4. Allowing null for local files.
5. Omitting Vary on reflected responses.
6. Forgetting OPTIONS handling for JSON APIs.

## Summary

Secure CORS configuration grants cross-origin reads narrowly. Classify endpoints as public or private, use exact origin allowlists, allow credentials only when required, never trust null, handle preflight, add Vary, and keep server-side authorization for every endpoint. CORS is not authentication. Verify the policy with automated local tests.


## Review questions with worked answers

Question one. What is the default CORS policy of a web server? No headers at all. The browser then hides cross-origin response bodies from script. Adding headers is an explicit opt-in and should be limited to routes that need it.

Question two. Is a wildcard origin ever acceptable? Yes, for a response that is public, identical for every caller, and not credentialed. Static assets and open data are examples. If the body changes by user, the wildcard is wrong.

Question three. What must accompany a computed allow-origin header? Vary: Origin. Without it a cache can serve a response generated for one origin to another. For authenticated responses, also add Cache-Control: private or no-store.

Question four. Should null ever be accepted? No. It identifies no site and can be produced by sandboxed documents and data URLs. Reject it explicitly in code.

Question five. Does CORS authenticate a caller? No. The headers are public instructions to the browser. A command-line client ignores them. Authentication and authorization must be enforced by the server from credentials and policy.

Question six. What should a preflight response contain? A success status, the exact origin, the allowed methods, the allowed headers, and the credentials flag if needed. It should not be a redirect or an error.

Question seven. Which origins belong in an allowlist? Exact serialized origins that a real browser client needs. Not suffixes, not patterns, not development aliases that no longer exist.

## Extended scenario: adding a new client application

A new partner application needs to call an existing API from a browser. The team adds its origin to the CORS allowlist. Before release, run through a checklist. Confirm that the data returned to that origin is appropriate. Confirm that the request is not credentialed unless the partner is trusted with session data. Confirm that preflight covers the methods and headers the partner uses. Confirm that caching is safe. Record the origin and its owner.

Set a review date for the entry. Partner integrations change, and an origin that is valid today may be retired tomorrow. An allowlist with no owner and no review date tends to grow indefinitely. Each extra origin is another site that can read responses from victim browsers.

```python
# Illustrative allowlist entry with ownership for a local lab.
ALLOWLIST = {
    "https://app.lab.test": {"owner": "web-team", "review": "2027-01-01"},
    "https://partner.lab.test": {"owner": "integrations", "review": "2027-03-01"},
}

def active(origin, today="2026-11-26"):
    entry = ALLOWLIST.get(origin)
    return bool(entry and entry["review"] > today)
```

Explain the code. Each origin carries an owner and a review date. The active function returns true only while the review date is in the future. Dependencies are Python 3.11. Expected output is a boolean per origin. Security implication: stale entries become inactive automatically. A common error is storing only the origin string. Verify by passing a past review date in the lab.

## Extended scenario: responding to a CORS scanner result

A scanner reports that an endpoint allows all origins. The first step is classification. If the endpoint is public, the result is expected and should be documented. If the endpoint is private, the result is a finding. Check whether the request was credentialed and whether credentials were allowed. Determine from logs whether cross-origin requests from unknown origins returned data.

Remediation replaces the wildcard with an exact allowlist. Add Vary and private caching. Retest with trusted, unknown, lookalike, and null origins. Update the regression test suite. Record the category mapping using the verified 2025 names: A01 Broken Access Control for a data exposure, A02 Security Misconfiguration for a deployment default.

## Extended scenario: layered defenses

CORS is one layer among several. The Same-Origin Policy provides the base rule. Site isolation limits cross-site data in renderer memory. Storage boundaries partition cookies and Web Storage. Security headers such as Content Security Policy limit what injected script can do. Server-side authorization decides whether data is returned at all.

A weakness in one layer does not automatically cause a breach if the others hold. A permissive CORS policy is dangerous precisely because the browser side of the boundary is gone. The remaining control is server authorization, so it must be correct. Treat CORS configuration as part of a defense-in-depth design rather than as an independent fix.

## Final checklist summary

Default to no headers, add exact origins only where needed, separate public and private endpoints, use credentials only when required, never trust null, handle preflight, add Vary, mark authenticated responses private, and test four origin cases. Keep server authorization independent of every browser control. Record the OWASP edition when mapping findings. These steps turn CORS from a common source of findings into a predictable configuration.

## Note on verification

All code and commands in this note are illustrative lab examples using localhost addresses and dummy values. They were not executed against production systems. Verify behavior in your own isolated environment before relying on it.


## Extended scenario: a release gate

A team adds CORS checks to the release pipeline. The first test asserts that no private endpoint returns a wildcard. The second asserts that null is rejected. The third asserts that a lookalike origin is rejected. The fourth asserts that credentialed responses carry a specific origin and the credentials flag. The fifth asserts that Vary is present on computed responses. A failure blocks release.

These tests are small and deterministic. They catch the configurations that cause most CORS findings. Keep them close to the middleware configuration so a change to one is reviewed with the other.

## Extended scenario: documenting exceptions

Sometimes a private endpoint legitimately needs a partner origin. Record the business reason, the owner, the exact origin, and a review date. An exception without an owner becomes permanent. Review exceptions quarterly and remove stale ones. A short record is enough.

## Extended scenario: incident preparation

Prepare a procedure for a CORS incident. Identify allowed origins from configuration. Review logs for requests from unexpected origins. Determine whether authenticated data was returned. Rotate any tokens exposed in response bodies. Fix the policy, add regression tests, and retest. Keep the procedure ready before an incident occurs.

## Extended scenario: testing matrix

Build a matrix with endpoint classes in rows and origin values in columns. Classes are public, private non-credentialed, and private credentialed. Origin values are trusted, unknown, lookalike, and null. Fill each cell with the expected header behavior. Run the matrix in continuous integration. A visual matrix makes gaps obvious.

## Extended scenario: mapping to standards

Cite the Fetch Standard for the algorithm and the W3C CORS document for background. Cite MDN for header behavior and OWASP for misconfiguration guidance. Record the access date. When mapping a finding, use verified 2025 names. A data exposure is A01 Broken Access Control. A deployment default is A02 Security Misconfiguration.

## Final checklist

Default to no headers, add exact origins only where needed, keep public and private separate, use credentials only when required, reject null, handle preflight, add Vary, mark authenticated responses private, and run a four-origin test. Server authorization remains the real control.


## Final note on the complete checklist

Default to no CORS headers. Add exact origins only where a browser client needs them. Separate public from private endpoints. Use the wildcard only for public non-credentialed data. Require a specific origin and the credentials flag for authenticated responses. Never trust null. Handle preflight. Add Vary when the response depends on Origin. Mark authenticated responses private. Run a four-origin test in continuous integration.

CORS is not authentication. Server authorization is the real control and must be independent of every browser header. Cite MDN, the Fetch Standard, the W3C document, OWASP, and the 2025 category pages, and record the access date for each. This is the final note in the Same-Origin Policy and CORS group.


## Closing paragraph

Secure configuration is mostly a matter of defaults and discipline. Default to no headers, add exact origins where needed, keep public and private separate, require a specific origin for credentials, reject null, handle preflight, add Vary, mark authenticated responses private, and run a four-origin test. CORS never authenticates a caller. Server authorization is the control that protects data. Cite MDN, the Fetch Standard, the W3C document, OWASP, and the 2025 category pages above, and record the access date for each. This is the final note in the Same-Origin Policy and CORS group.


## Last note on the complete checklist

Secure configuration is mostly a matter of defaults and discipline. Default to no CORS headers. Add exact origins only where a real browser client needs them. Separate public endpoints from private ones. Use the wildcard only for public data with no credentials. Require a specific origin and the credentials flag for authenticated responses. Never trust null. Handle preflight with success and narrow methods and headers. Add Vary when the response depends on Origin. Mark authenticated responses private so a shared cache cannot store them.

Run a four-origin test in continuous integration. The cases are trusted, unknown, lookalike, and null. Record the expected header behavior for each endpoint class in a matrix. Assign an owner and a review date to every allowlist entry. Review exceptions quarterly and remove stale ones. During an incident, review logs for unexpected origins and rotate any token that appeared in an exposed response body.

CORS never authenticates a caller. Server authorization is the control that protects data, and it must be independent of every browser header. Cite MDN, the Fetch Standard, the W3C CORS document, OWASP misconfiguration guidance, and the 2025 category pages above. Record the access date for each source. This is the final note in the Same-Origin Policy and CORS group.

## References

- [MDN: Cross-Origin Resource Sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) — Mozilla. Accessed 2026-11-26.
- [MDN: Access-Control-Allow-Origin](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Allow-Origin) — Mozilla. Accessed 2026-11-26.
- [MDN: Access-Control-Allow-Credentials](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Allow-Credentials) — Mozilla. Accessed 2026-11-26.
- [W3C CORS specification](https://www.w3.org/TR/cors/) — W3C. Accessed 2026-11-26.
- [Fetch Standard](https://fetch.spec.whatwg.org/) — WHATWG. Accessed 2026-11-26.
- [OWASP Cross-Origin Resource Sharing Misconfiguration](https://owasp.org/www-community/attacks/CORS_Misconfiguration) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10:2025 A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. 2025. Accessed 2026-11-26.
- [Express CORS middleware documentation](https://expressjs.com/en/resources/middleware/cors.html) — OpenJS Foundation. Accessed 2026-11-26.
