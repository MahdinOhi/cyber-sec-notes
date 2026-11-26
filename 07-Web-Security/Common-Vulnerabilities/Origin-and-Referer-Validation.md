---
title: Origin and Referer Validation
aliases:
  - Origin Header CSRF Check
  - Referer Check CSRF
tags:
  - web-security
  - csrf
  - http
  - headers
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Origin and Referer Validation

> [!info]+ Key idea
>
> The Origin and Referer headers tell the server where a request came from. Checking them can reject cross-site requests. The headers can be absent or spoofed in some contexts, so they support CSRF tokens rather than replace them.

## 1. Fundamentals

A browser sends metadata with a request. The `Origin` header names the scheme, host, and port of the page that initiated the request. The `Referer` header names the full URL of that page. A server can compare these values with its own origin. A mismatch suggests a cross-site request.

The check is simple. It works for many browsers. It is not complete. A check that accepts a missing header is weaker than one that requires a token. Use both controls together.

A state-changing endpoint should validate the token even when the origin is correct. The origin check can reject a request early. The token check decides whether to act. Layering the checks gives defense in depth. The Origin header can be absent for some navigations. The Referer header can be stripped by privacy settings. Neither header is a substitute for a CSRF token. See [[CSRF-Fundamentals]].

### 1.1 Difference between the headers

Origin contains only the scheme, host, and port. It has no path or query string. This makes it cleaner for security checks. Referer contains a full URL. It may include a path and parameters. It can leak information. Many sites reduce or remove it.

A header check is a comparison, not a cryptographic proof. The browser normally controls the value. A non-browser client can set it freely. An API that accepts direct clients must not rely on the header alone.

### 1.2 A short history

Referer checking was one of the first CSRF defences. Researchers found that the header could be missing. The Origin header was added later with a simpler format. Modern guidance treats both as supplemental checks.

The history explains why tokens are still recommended. A defence that depends on browser metadata has gaps. A token depends on a secret the attacker cannot read. That is a stronger foundation.

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy origins. Do not test header behaviour on any site you do not own or have written permission to assess.

## 2. Technical internals

### 2.1 When the headers appear

A browser sends Origin on many cross-origin requests. It sends it on POST requests. It may omit it on GET navigations. Referer is sent for most requests unless the policy removes it. A `Referrer-Policy` response header controls how much is sent.

An attacker cannot change these headers from a browser page. A direct HTTP client can set any header. This matters when an API accepts non-browser clients. A missing Origin may be normal for those clients.

A browser sends Origin on a POST request even when the page is same-origin. This makes the header useful for form submissions. A GET navigation may omit it. A defence that accepts a missing header on GET is weaker. Keep GET free of state changes.

### 2.2 The validation rule

The server compares the header value with an allowlist. The allowlist contains the application's own origin. A subdomain may be added if needed. A request whose origin is not on the list is rejected. A missing header can be rejected for browser-facing endpoints.

The comparison must be exact. A suffix match is dangerous. An attacker can register a host that ends with the allowed string.

An allowlist can contain more than one origin. A site may use two domains for different regions. List each full origin. Do not use a wildcard. A wildcard that matches a subdomain may allow a hostile tenant.

The value from the header should be parsed before comparison. Compare the scheme, host, and port as separate fields. This avoids tricks with encoded characters or unusual casing.

### 2.3 Request and response flow

The browser sends a state-changing request. The server reads the headers. It compares them with the allowlist. It rejects a mismatch.

```mermaid
flowchart TD
    A["State-changing request arrives"] --> B["Read Origin and Referer"]
    B --> C{"Header present?"}
    C -- "No" --> D["Reject or require token"]
    C -- "Yes" --> E["Parse origin"]
    E --> F{"In allowlist?"}
    F -- "Yes" --> G["Continue to token check"]
    F -- "No" --> H["Reject request"]
```

The header check runs before the handler. It does not replace the token check.

A request that passes the header check still needs a token. The header says where the request came from. The token says the user intended it. These are different facts. A same-origin request can be forged by script running on the page, such as XSS. Only a token that script cannot guess helps.

### 2.4 Vulnerable and secure code in Flask

```python
# Label: deliberately vulnerable Flask view, lab use only.
@app.route("/transfer-vulnerable", methods=["POST"])
def transfer_vulnerable():
    move_dummy_funds(request.form["to"], request.form["amount"])
    return "ok"

# Label: secure Flask view with an Origin check.
from urllib.parse import urlparse

ALLOWED_ORIGINS = {"http://127.0.0.1:5000"}

@app.route("/transfer-safe", methods=["POST"])
def transfer_safe():
    origin = request.headers.get("Origin")
    if origin is None:
        # Fall back to a token check when Origin is absent.
        if not valid_csrf_token(request):
            return "forbidden", 403
    elif origin not in ALLOWED_ORIGINS:
        return "forbidden", 403
    move_dummy_funds(request.form["to"], request.form["amount"])
    return "ok"
```

The allowlist is exact. A request from another origin is rejected. A missing Origin falls back to the token.

The `urlparse` function is not used in this short example. A production handler should parse the header and compare fields. The string comparison shown here is enough for a controlled lab where the value is simple. A hostile value with extra characters would not match the allowlist, so the lab check is safe.

The fallback matters. A direct client such as `curl` may omit Origin. Rejecting every missing header would break legitimate automation. The token check covers that case.

### 2.5 Express implementation

```javascript
// Label: secure Express origin check middleware.
const ALLOWED = new Set(["http://127.0.0.1:3000"]);

function checkOrigin(req, res, next) {
  const origin = req.get("Origin");
  if (!origin) {
    // Require a token when the header is absent.
    if (!validCsrfToken(req)) {
      return res.status(403).json({ error: "missing intent signal" });
    }
    return next();
  }
  if (!ALLOWED.has(origin)) {
    return res.status(403).json({ error: "origin not allowed" });
  }
  next();
}

app.post("/transfer-safe", checkOrigin, async (req, res) => {
  await moveDummyFunds(req.body.to, req.body.amount);
  res.json({ ok: true });
});
```

The middleware runs before the handler. A missing header triggers the token fallback. This handles non-browser clients.

The `validCsrfToken` helper stands for a token check. Use a maintained library. Do not write a partial check. A fallback that accepts every missing header would reopen the flaw.

The allowlist is a `Set`. Membership testing is clear and exact. A `Set` also avoids a substring match. Keep the values in configuration so that deployment can change them without a code edit.

### 2.6 Django middleware

Django includes an Origin check in its CSRF middleware for HTTPS requests. The middleware compares the Origin with the Host. This is an additional layer. The token check remains primary. Do not disable it.

## 3. Security analysis

### 3.1 Root cause addressed

The header gives a clue about the request source. A mismatch suggests a forged request. The check is useful but incomplete.

### 3.2 Affected component

The affected component is request-handling middleware. It applies to state-changing endpoints.

### 3.3 Prerequisites

The browser must send the header. The application must have a correct allowlist. The check must run before any state change.

### 3.4 Impact of correct use

A cross-site request is rejected early. This reduces load on the token check. It also provides a signal for monitoring.

### 3.5 Limitations

Headers can be absent. Privacy settings can remove Referer. A non-browser client can set any value. A suffix match can be bypassed. These limits make the check supplemental.

## 4. Prevention and mitigation

### 4.1 Primary rules

- Compare exactly with an allowlist.
- Reject a missing header or require a token.
- Use Origin before Referer when both exist.
- Run the check before any state change.
- Keep tokens as the primary control.

### 4.2 Secondary controls

- Set SameSite on cookies.
- Use a strict Referrer-Policy.
- Log rejected origins.
- Keep GET side-effect free.

### 4.3 Common mistakes

A common mistake is a suffix comparison. Another is to trust Referer when it is absent. A third is to treat a same-origin request as safe without a token. A fourth is to accept a missing header for browser endpoints.

A fifth mistake is to build the allowlist from the Host header. A sixth is to compare only the host and ignore the scheme. A seventh is to run the check after the state change. Each mistake reduces the value of the control.

## 5. Practical implementation in the lab

### 5.1 Environment

Run Flask on `127.0.0.1`. Use a second local page as a different origin. Use dummy transfers. Record the framework version.

```bash
curl -s -X POST "http://127.0.0.1:5000/transfer-safe" \
  -H "Origin: http://127.0.0.1:5000" \
  -d "to=dummy&amount=1"
```

Explain the command. The Origin header matches the allowed value. The body is a dummy transfer. Illustrative output is `ok`. It was not captured from a live service.

### 5.2 Testing the rejection

In your own lab, send a request with a different Origin. Confirm rejection. Omit the header and confirm the token fallback. Record both status codes.

### 5.3 Verification checklist

1. Confirm exact allowlist comparison.
2. Confirm missing header triggers token fallback.
3. Confirm the check runs before state change.
4. Confirm tokens are still required.

### 5.4 Recording evidence

Record the headers you sent and the status code. Note whether a token was included. State that output is illustrative if you did not capture it. A short table supports a later report.

### 5.5 Troubleshooting the lab

- If the header is missing, check the client.
- If a valid origin is rejected, check the allowlist format.
- If a request succeeds without either signal, check middleware order.

## 6. Advanced topics

### 6.1 Referrer-Policy

A Referrer-Policy response header controls the Referer value. `strict-origin-when-cross-origin` is a common setting. It sends only the origin for cross-site requests. This reduces leakage while keeping some utility. A policy of `no-referrer` removes the header entirely. The application must then rely on Origin or tokens.

### 6.2 Host header confusion

An origin check compares against a trusted value. If the application derives that value from a Host header it does not trust, an attacker may influence it. Use a configured list of allowed origins. Do not build the list from request headers.

### 6.3 Choosing between Origin and Referer

Prefer Origin when it is present. It has a simpler format and is not reduced by Referrer-Policy. Use Referer as a fallback. Parse it and compare the origin portion. Do not compare the whole URL because the path can change legitimately.

A request with neither header is not automatically hostile. It may come from a direct client. Decide a policy for your endpoints. Browser-facing state-changing routes should require a token. APIs with bearer tokens may not need an origin check at all.

### 6.4 Relationship to other notes

This check supports [[Synchronizer-Tokens]] and [[Double-Submit-Cookies]]. The attack flow is in [[CSRF-Attack-Flow]]. API-specific issues are in [[API-CSRF-Risks]].

### 6.5 Secure development practices

Add origin checks in middleware. Add tests with missing and wrong origins. Log rejections. Keep the allowlist in configuration.

### 6.6 Defense in depth summary

Tokens are primary. Origin checks support them. SameSite reduces exposure. Only an intent signal removes the root cause.

Origin validation belongs to the CSRF defence family in the OWASP Top 10 2025 context. See [[CSRF-Framework-Protection]] for automated protection and [[Synchronizer-Tokens]] for the primary control.

### 6.7 Detailed header behaviour

The Origin header is sent on cross-origin requests and on POST requests. It is usually absent on a simple GET navigation. It contains a scheme, a host, and optionally a port. It does not contain a path. This makes it stable for comparison.

The Referer header contains a full URL. A browser may reduce it to the origin. A user can disable it. A proxy can strip it. A request from an HTTPS page to an HTTP page may omit it. These behaviours are why Referer is the weaker signal.

A request from a browser can carry both headers. A request from a script can carry neither. A server that accepts non-browser clients must define a policy for missing headers. A token fallback is usually the right answer.

### 6.8 Parsing pitfalls

A naive parser may split on the wrong character. A value such as `https://example.test.evil.test` ends with the allowed host but is not it. An allowlist comparison must be exact. Parse the value and compare the scheme and host separately.

A port can change the origin. `http://example.test:8080` is not the same origin as `http://example.test`. Include the port in the allowlist when it matters. Normalise default ports carefully.

### 6.9 Interaction with CORS

CORS uses the Origin header to decide whether to allow a read. A CSRF check uses the same header to decide whether to allow a write. They are separate decisions. A permissive CORS policy can let script set custom headers. That can weaken a custom-header CSRF signal. Keep CORS narrow.

### 6.10 Detection engineering

Log the Origin and Referer values on state-changing requests. Alert when a request has an unexpected origin. Alert when the headers are missing for browser endpoints. Alert when a suffix match would have accepted a value. These rules catch both attacks and mistakes.

### 6.11 Testing matrix

Use a small matrix when testing your own checks.

| Test | Expected secure result |
|---|---|
| Exact allowed Origin | Accepted, then token checked |
| Suffix-matching hostile Origin | Rejected |
| Missing Origin with token | Accepted |
| Missing Origin without token | Rejected |
| Referer from other site | Rejected |
| Cross-site with valid token | Token still required |

Record each status code. A secure implementation rejects the negative cases.

### 6.12 Remediation workflow

Add origin middleware for state-changing routes. Build an exact allowlist from configuration. Add a token fallback for missing headers. Add tests for missing and wrong origins. Log rejections. Keep tokens enabled.

## 7. Summary

Origin and Referer checks can reject cross-site requests. They are incomplete because headers can be absent. Use them with tokens and SameSite. Test only in a local lab.

> [!important]+ Key takeaway
>
> An origin check is a filter, not proof of intent. Keep the token requirement.

## 8. Review and Response

### 8.1 Allowlist management

Keep the allowlist in configuration. Use exact values. Include the scheme and port. Do not derive it from the Host header. Review it when a new domain is added. A stale allowlist can either block legitimate users or accept hostile ones.

### 8.2 Missing header policy

Decide what a missing header means. For browser-facing routes, require a token. For machine clients, accept the request if the token is valid. Do not accept a missing header without another signal. Document the policy so it is applied consistently.

### 8.3 Response sequence

When a flaw is reported, add origin middleware. Build an exact allowlist. Add a token fallback. Write tests with a correct origin, a hostile origin, and no header. Confirm each result. Review other state-changing routes for the same check.

### 8.4 Residual risk

A header can be absent for legitimate reasons. A non-browser client can set any value. A suffix match can be bypassed. These gaps are why the check supports tokens. Keep the token requirement on every route.

## 9. Deployment Checklist

1. Confirm the allowlist contains exact origins with scheme and port.
2. Confirm the allowlist comes from configuration and not request headers.
3. Confirm comparison is exact and never a suffix match.
4. Confirm a missing header triggers a token fallback.
5. Confirm Referer is parsed to its origin before comparison.
6. Confirm the check runs before any state change.
7. Confirm tests use a correct origin, a hostile origin, and no header.
8. Confirm a permissive CORS policy does not undermine the check.
9. Confirm a Referrer-Policy is configured deliberately.
10. Confirm logging captures the origin and the outcome.
11. Confirm tokens remain required after the check passes.
12. Confirm the lab records each header and status code.
13. Confirm review happens after a domain or gateway change.

## 10. Extended Notes

### 10.1 Parsing details

A correct comparison uses scheme, host, and port. A value with extra characters must not match. A host that merely ends with the allowed name is hostile. Normalise case carefully. Keep the parsing in one helper so it is reviewed once.

### 10.2 When headers are absent

A navigation may omit Origin. A privacy setting may remove Referer. A direct client can omit both. A browser-facing write route should require a token in those cases. A machine client can authenticate with a header instead. Decide the policy per endpoint class.

### 10.3 Gateway behaviour

A proxy may strip or rewrite headers. A check that works in development can fail in production. Test through the deployed path. Confirm the gateway forwards Origin. Configure it to reject a request with a missing header where appropriate.

### 10.4 Reporting a finding

A report should name the header and the comparison flaw. A suffix match deserves a clear explanation. It should recommend an exact allowlist and a token fallback. It should note that a header check is supplemental. Clear wording prevents a false sense of safety.

## References

- [MDN: Origin header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Origin) — Mozilla. Version: current. Accessed 2026-11-26.
- [MDN: Referer header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referer) — Mozilla. Version: current. Accessed 2026-11-26.
- [MDN: Referrer-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referrer-Policy) — Mozilla. Version: current. Accessed 2026-11-26.
- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. Version: 2022. Accessed 2026-11-26.
- [Django CSRF protection](https://docs.djangoproject.com/en/5.1/ref/csrf/) — Django Software Foundation. Version: 5.1. Accessed 2026-11-26.
