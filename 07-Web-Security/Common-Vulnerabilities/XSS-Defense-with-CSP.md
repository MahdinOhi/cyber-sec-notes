---
title: XSS Defense with CSP
aliases:
  - Content Security Policy XSS Defense
  - CSP XSS
tags:
  - web-security
  - xss
  - csp
  - browser
  - defense
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# XSS Defense with CSP

> [!info]+ Key idea
>
> A Content Security Policy tells the browser which sources may run script and load resources. It limits the damage of XSS even when an injection escapes output encoding. It is a secondary control, not a replacement for correct encoding.

## 1. Fundamentals

A Content Security Policy, often shortened to CSP, is a browser security mechanism. The server sends a response header. The header contains directives. Each directive controls a category of resource. The browser follows the policy when rendering the page.

CSP matters for XSS because it can prevent injected script from running. An attacker may find a way to place script in a page. If the policy forbids inline script and untrusted sources, the browser refuses to execute it.

### 1.1 What CSP does not do

CSP does not clean data. It does not repair a template that writes raw HTML. It does not stop a markup injection that adds a form. It does not hide a secret that is already in the page. It is a browser-side restriction with a clear scope. Teams sometimes treat a CSP as proof that XSS is fixed. That is a mistake.

### 1.2 Comparison with output encoding

| Property | Output encoding | CSP |
|---|---|---|
| Where it runs | Server or client code | Browser |
| Fixes root cause | Yes | No |
| Blocks inline script | Indirectly | Directly |
| Requires per-context choice | Yes | No |
| Can be bypassed by allowed sources | Not applicable | Yes |

Use both. Encoding prevents the injection. CSP limits the damage if encoding fails.

### 1.3 Directives

Common directives include the following.

- `default-src` sets a fallback for many resource types.
- `script-src` controls JavaScript sources.
- `style-src` controls stylesheets.
- `img-src` controls images.
- `connect-src` controls fetch and WebSocket destinations.
- `frame-ancestors` controls who may embed the page.
- `report-uri` or `report-to` sends violation reports.

Each directive has a list of source expressions. A URL, a scheme, a keyword, or a nonce can appear in the list.

### 1.4 A short history

CSP was proposed in the late 2000s and implemented in major browsers soon after. Early policies relied on host allowlists. Attackers found ways to abuse allowed hosts. Nonces and hashes were added to allow specific scripts. Strict dynamic policies were added later. Current guidance favours nonces or hashes over broad host allowlists.

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy data. Do not test CSP on any site you do not own or have written permission to assess.

## 2. Technical internals

### 2.1 How the browser enforces a policy

The browser reads the CSP header before it processes the page body. It builds a set of rules. When the parser encounters a script, the browser checks the policy. An inline script needs a nonce or a hash. An external script needs an allowed source. A script that fails the check does not run.

A violation report can be sent to the server. The report includes the blocked resource and the directive. Reports are valuable for deployment and monitoring.

### 2.2 Nonces and hashes

A nonce is a random value generated per response. The server puts the same value in the header and on the script tag. The browser runs the script only if the values match. An attacker cannot guess a fresh nonce.

A hash is a digest of the script contents. The header lists the hash. The browser computes the hash of the script and compares. A change to the script changes the hash. Hashes are useful for static inline script. They are awkward for script that changes per response. Nonces are more flexible.

A nonce must be unique for every response. A reused nonce can be learned by an attacker and placed in injected markup. Generate it with a cryptographic random source. Do not derive it from a timestamp or a counter.

### 2.3 Strict dynamic

`strict-dynamic` allows a script that passed a nonce or hash to create other script elements. The trust propagates from the trusted script. Host allowlists are ignored for script when this keyword is present. This closes a gap where an attacker uses an allowed host.

The keyword requires at least one nonce or hash in `script-src`. Without it, the policy has no trusted starting point. Include `'unsafe-inline'` as a fallback for older browsers alongside a nonce. Modern browsers ignore that keyword when a nonce is present. This is a compatibility technique, but it must be used carefully.

### 2.4 Request and response flow

The browser requests a page. The server returns HTML with a CSP header. The browser parses the HTML under the policy. Injected script is blocked.

```mermaid
flowchart TD
    A["Browser requests page"] --> B["Server sends CSP header and HTML"]
    B --> C["Browser builds policy"]
    C --> D["Parser encounters script"]
    D --> E{"Allowed by policy?"}
    E -- "Yes" --> F["Script runs"]
    E -- "No" --> G["Script blocked, report sent"]
    B -. "Injected script" .-> D
```

The decision happens in the browser. The application still needs to encode output.

### 2.5 Vulnerable and secure configuration

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Security-Policy: script-src * 'unsafe-inline' 'unsafe-eval'
```

This policy is ineffective. It allows any host, inline script, and eval. It provides no XSS protection.

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Security-Policy: default-src 'self'; script-src 'nonce-RANDOMVALUE'; object-src 'none'; base-uri 'none'
```

This policy is strong. It restricts resources to the same origin. It allows only a script with the matching nonce. It blocks plugins and base tag manipulation. Replace `RANDOMVALUE` with a fresh random value per response.

### 2.6 Flask implementation

```python
# Label: insecure header, lab use only.
@app.after_request
def weak_csp(response):
    response.headers["Content-Security-Policy"] = "script-src * 'unsafe-inline'"
    return response

# Label: secure per-response nonce in Flask.
import secrets

@app.after_request
def strong_csp(response):
    nonce = secrets.token_urlsafe(16)
    response.headers["Content-Security-Policy"] = (
        "default-src 'self'; "
        "script-src 'nonce-" + nonce + "'; "
        "object-src 'none'; base-uri 'none'"
    )
    response.headers["X-Nonce"] = nonce
    return response
```

The secure handler generates a fresh nonce. A template must place the same nonce on allowed script tags. Exposing the nonce in a response header is convenient for a lab. In production, pass it to the template directly.

The `secrets` module provides a cryptographically strong random generator. Do not use the older `random` module for security values. The `token_urlsafe` method returns a string that is safe in an attribute.

The `object-src 'none'` directive blocks plug-in content. The `base-uri 'none'` directive prevents a page from changing the base URL for relative links. Both close old attack paths. Add them to every policy.

### 2.7 Express implementation with Helmet

```javascript
// Label: Express setup with Helmet and CSP.
const helmet = require("helmet");
const crypto = require("crypto");

app.use((req, res, next) => {
  res.locals.nonce = crypto.randomBytes(16).toString("base64");
  next();
});

app.use(
  helmet.contentSecurityPolicy({
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: [(req, res) => `'nonce-${res.locals.nonce}'`],
      objectSrc: ["'none'"],
      baseUri: ["'none'"],
    },
  })
);
```

Helmet is a maintained security middleware for Express. It builds CSP headers. The nonce function supplies a fresh value per request. Templates must use `res.locals.nonce` on their script tags.

Middleware order matters. The nonce must be generated before the CSP middleware runs. The example uses one middleware to set `res.locals.nonce` and a second to build the header. Reversing the order would produce an empty nonce. Confirm the order in your application.

A template renders the nonce as an attribute. The value must be escaped normally. A nonce contains only safe characters, but the template engine handles it consistently. Do not mark the whole script tag as safe HTML.

## 3. Security analysis

### 3.1 Root cause addressed

CSP does not fix the output flaw. It reduces what injected code can do. A blocked script cannot steal a session. This is defense in depth.

### 3.2 Affected component

CSP is enforced by the browser. The server only sends the header. This means every response must carry it. A single page without the header is unprotected.

### 3.3 Prerequisites

The browser must support the directives used. The policy must be present on the vulnerable page. The attacker must not have a way to bypass it.

### 3.4 Impact of correct use

A strong CSP can stop inline script execution. It can block external script from hostile hosts. It can limit where script sends data. It can also reduce the impact of a compromised third-party script.

### 3.5 Limitations

CSP does not stop markup injection without script. It does not fix a flaw in an allowed script source. A nonce that leaks to an attacker defeats the policy. A policy with `unsafe-inline` offers no script protection.

## 4. Implementation guidelines

### 4.1 Deployment process

Start in report-only mode. Use `Content-Security-Policy-Report-Only`. Collect violation reports. Fix legitimate violations. Then enforce the policy. Keep reporting on during enforcement.

### 4.2 Strong policy pattern

Use `default-src 'self'`. Use a nonce or hash for `script-src`. Set `object-src 'none'`. Set `base-uri 'none'`. Avoid `unsafe-inline` and `unsafe-eval`. Add `frame-ancestors` to prevent embedding.

### 4.3 Common mistakes

A common mistake is to add `unsafe-inline` to make a policy work. This removes most of the benefit. Another is to allow a broad host such as a content delivery network that hosts user content. A third is to reuse a nonce across responses. A fourth is to place the policy in a meta tag. Use the HTTP header.

A fifth mistake is to forget the policy on error pages. An attacker can trigger an error page that reflects input. If that page has no CSP, the protection is gone. Apply security headers in central middleware so every response receives them.

## 5. Practical implementation in the lab

### 5.1 Environment

Run Flask on `127.0.0.1`. Add the secure CSP header. Create a page with a benign inline script that uses the nonce. Use a local browser.

```http
Content-Security-Policy: default-src 'self'; script-src 'nonce-abc123'; object-src 'none'; base-uri 'none'
```

This header is a lab example. The nonce is a placeholder. In production it must be random per response.

### 5.2 Verifying enforcement

Open the browser developer tools. Confirm the header is present. Confirm the nonce matches the script tag. Confirm an unauthorised inline script is blocked. Read the console message. Record the result.

### 5.3 Verification checklist

1. Confirm the header is on every response.
2. Confirm the nonce is fresh per response.
3. Confirm `unsafe-inline` is absent.
4. Confirm `object-src` is `none`.
5. Confirm reports are collected.

### 5.4 Recording evidence

Record the browser version and the exact header. Note which script was allowed and which was blocked. Include the console message. State that the header example is illustrative if you did not capture it. A precise record helps when deploying the policy.

### 5.5 Troubleshooting the lab

- If scripts are blocked, check the nonce match.
- If reports are missing, check the report endpoint.
- If the policy seems ignored, confirm the header name.

## 6. Advanced topics

### 6.1 Nonce hygiene

A nonce must be unpredictable and unique per response. Generate it with a cryptographic random source. Never reuse it. Do not place it in a cached page. Cache control must prevent a page with a nonce from being stored and served later. A leaked nonce lets an attacker run script.

### 6.2 Third-party scripts

A policy with strict dynamic lets a trusted loader add scripts. This is useful for tag managers. It also means a compromised loader can add anything. Limit the number of trusted loaders. Review their behaviour.

### 6.3 Relationship to other XSS notes

CSP is a secondary control for [[XSS-Overview]]. Output encoding is the primary control in [[Context-Sensitive-Output-Encoding]]. Trusted Types complement CSP in [[Trusted-Types-and-Sanitization]].

### 6.4 Secure development practices

Add CSP to the deployment checklist. Test it in continuous integration. Monitor reports. Review any exception that adds `unsafe-inline`. Keep the policy in one place.

### 6.5 Defense in depth summary

Output encoding is the primary control. CSP limits execution. Trusted Types block dangerous sinks. HttpOnly cookies reduce theft. Only encoding removes the root cause.

CSP is part of the browser security family in the OWASP Top 10 2025 context. See [[XSS-Overview]] for the XSS family. Trusted Types are in [[Trusted-Types-and-Sanitization]]. Cookie behaviour is in [[Browser-Cookie-Behavior-CSRF]].

### 6.6 Directive reference in detail

`default-src` is the fallback. If a directive is missing, the browser uses this value. Set it to `'self'` so that a forgotten directive is still restrictive.

`script-src` controls script. Use a nonce or hash. Add `'strict-dynamic'` when a trusted loader creates other scripts. Avoid host allowlists when strict dynamic is active. Avoid `'unsafe-eval'` and `'unsafe-inline'`.

`style-src` controls styles. Inline styles are often used by libraries. A nonce can allow them. `img-src` controls images. Allow only the hosts you need. `connect-src` controls fetch and WebSocket. Restrict it to your API hosts to limit data exfiltration.

`frame-ancestors` replaces the older `X-Frame-Options` header. It controls who may embed the page. Set it to `'none'` unless embedding is required. `base-uri 'none'` prevents a base tag from changing relative URLs. `form-action` controls where forms may submit.

### 6.7 Report-only deployment

A report-only policy does not block anything. It sends reports when a resource violates the policy. This lets an operator learn what would break. Start with a broad policy and tighten it.

A report endpoint must handle untrusted data. A report can contain a URL with attacker content. Sanitize before logging. See [[Log-Injection]]. Do not echo reports into a page without encoding.

### 6.8 CSP and data exfiltration

A strong `connect-src` limits where script can send data. This reduces the value of a successful XSS. An attacker may still use an image request to leak data. An `img-src` restriction helps. No CSP can guarantee that data cannot leave the page. The browser can always navigate or load a resource in some way. Encoding remains primary.

### 6.9 Detection engineering

Monitor CSP violation reports. A sudden increase can indicate an attack. Group reports by directive and page. Investigate reports that involve an unexpected script source. Keep the report volume manageable by fixing legitimate violations first.

### 6.10 Testing matrix

Use a small matrix when testing your own policy.

| Test | Expected result |
|---|---|
| Inline script without nonce | Blocked |
| Inline script with correct nonce | Runs |
| External script from allowed origin | Runs |
| External script from hostile origin | Blocked |
| eval call | Blocked |
| Form to external host | Blocked by form-action |

Record console messages and reports. A secure policy blocks the cases that should be blocked.

### 6.11 Remediation workflow

Add the header in report-only mode. Fix legitimate violations. Move inline script to external files or add nonces. Remove unsafe keywords. Enforce the policy. Keep monitoring reports. Review any new exception.

## 7. Summary

CSP limits what script can run. It reduces XSS impact but does not fix the flaw. Use a strong policy with nonces and no unsafe keywords. Deploy in report-only mode first. Test only in a local lab.

> [!important]+ Key takeaway
>
> A CSP is a safety net. Keep output encoding as the primary control.

## 8. Operational Notes

### 8.1 Header coverage

Apply security headers in central middleware. A page without the header is unprotected. Error pages are a common gap. Confirm the header on every response, including redirects and 404 pages.

### 8.2 Report analysis

Group violation reports by directive and page. Fix legitimate violations before enforcement. Keep reporting enabled afterwards. A sudden increase can indicate an attack. A steady low count is normal.

### 8.3 Lab evidence

Record the exact header and the browser version. Note which script was allowed and which was blocked. State that the header example is illustrative if you did not capture it.

## 9. Review and Response

### 9.1 Policy maintenance

Treat the policy as code. Store it in version control. Review changes like any other security control. Add a test that asserts the header on every response. A policy that drifts loses value quietly. Regular review keeps it strong.

### 9.2 Deployment pitfalls

A strict policy can break a site that relies on inline script. Move script to external files. Add nonces where inline script is unavoidable. Test in report-only mode. Enforce only when violations are understood. A rushed rollout often ends with unsafe keywords added back.

### 9.3 Response sequence

When XSS is found, add a strict policy as a bridge while the output fix is deployed. Keep reporting enabled. Confirm the policy blocks the reported payload. Then fix the encoding. Then review the policy for exceptions that could be removed.

### 9.4 Residual risk

A nonce that appears in a cached page can be reused. An allowed script source can be compromised. A policy that allows inline script offers little protection. Review these weaknesses periodically. A CSP reduces risk; it never removes the need for encoding.

## 9. Deployment Checklist

1. Confirm every response carries the Content Security Policy header.
2. Confirm error pages and redirects carry the header.
3. Confirm a nonce is fresh and random for each response.
4. Confirm the nonce appears on the intended script tags only.
5. Confirm the nonce is not stored in a shared cache.
6. Confirm `unsafe-inline` is absent unless a documented compatibility need exists.
7. Confirm `unsafe-eval` is absent.
8. Confirm `object-src` is set to none.
9. Confirm `base-uri` is set to none.
10. Confirm `frame-ancestors` is configured to prevent unwanted embedding.
11. Confirm `connect-src` limits where script may send data.
12. Confirm the policy is tested in report-only mode before enforcement.
13. Confirm violation reports are collected and triaged.
14. Confirm reports are sanitized before logging.
15. Confirm the lab records the exact header and browser version.
16. Confirm a regression test asserts the header on every route.
17. Confirm any new exception is reviewed rather than added automatically.
18. Confirm the policy is reviewed after framework upgrades.

## References

- [MDN: Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) — Mozilla. Version: current. Accessed 2026-11-26.
- [W3C Content Security Policy Level 3](https://www.w3.org/TR/CSP3/) — W3C. Version: 3. Accessed 2026-11-26.
- [OWASP Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [Google Web Fundamentals: CSP](https://web.dev/articles/csp) — Google. Version: current. Accessed 2026-11-26.
- [Helmet: contentSecurityPolicy](https://helmetjs.github.io/#content-security-policy) — Helmet project. Version: current. Accessed 2026-11-26.
- [PortSwigger CSP](https://portswigger.net/web-security/cross-site-scripting/content-security-policy) — PortSwigger. Version: current. Accessed 2026-11-26.
