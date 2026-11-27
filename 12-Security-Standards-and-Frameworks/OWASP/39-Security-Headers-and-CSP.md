---
title: Security Headers and Content Security Policy
module: Security Standards and Frameworks
category: Practice and Labs
difficulty: Intermediate
tags:
  - owasp
  - http-headers
  - csp
  - browser-security
  - python
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html
  - https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html
---

# Security Headers and Content Security Policy

> [!info]+ Key idea
>
> Security headers are instructions sent with an HTTP response. They tell the browser to restrict what the page can do. They add defence in depth but do not replace correct application code.

## Introduction

A browser will generally trust what a server sends. Security headers narrow that trust. They can prevent the page from being framed, stop MIME sniffing, require HTTPS, and restrict which scripts may run.

Headers are attractive because they are often a small configuration change with a large effect. They are also easy to get wrong. A content security policy that is too strict breaks the application. A policy that is too loose provides little benefit. A strict transport security header applied before HTTPS is ready can lock users out.

This note explains the important headers, shows before and after configurations, and gives a local verification script. See [[06-A02-2025-Security-Misconfiguration]] for the related risk and [[29-Cheat-Sheet-Series]] for the guidance source.

## The Important Headers

| Header | Purpose | Key value or setting |
|---|---|---|
| Content-Security-Policy | Restricts resource sources and page behaviour | Directive list |
| Strict-Transport-Security | Requires HTTPS for later requests | `max-age` and optional includeSubDomains |
| X-Content-Type-Options | Stops the browser from guessing content types | `nosniff` |
| X-Frame-Options | Legacy protection against framing | `DENY` or `SAMEORIGIN` |
| Referrer-Policy | Controls referrer information sent with requests | `strict-origin-when-cross-origin` or stricter |
| Cache-Control | Controls caching of responses | `no-store` for sensitive pages |
| Permissions-Policy | Restricts powerful browser features | Feature allowlists |
| Cross-Origin-Opener-Policy | Isolates the browsing context | `same-origin` |
| Cross-Origin-Resource-Policy | Limits which origins may load a resource | `same-origin` |

### Strict-Transport-Security

HTTP Strict Transport Security (HSTS) tells the browser to use HTTPS only for this host. It protects against downgrade attacks after the first successful HTTPS visit. Start with a small `max-age`, confirm that HTTPS works everywhere, and then increase the value. A long `max-age` set too early is difficult to undo, because browsers remember it.

### X-Content-Type-Options

Browsers may try to guess a content type from the body. If a file uploaded as text is interpreted as HTML, a script can execute. The value `nosniff` disables this guessing. It is a one-line change with few side effects.

### X-Frame-Options and Frame Ancestors

Framing a page inside another site can enable clickjacking. `X-Frame-Options` is the older header. The content security policy directive `frame-ancestors` is the modern replacement and is more flexible. Use `frame-ancestors 'none'` when the page should never be framed.

### Referrer-Policy

By default, browsers may send the full URL of the referring page to other sites. A URL can contain identifiers or search terms. `strict-origin-when-cross-origin` sends only the origin for cross-site requests while preserving more detail within the same origin.

### Cache-Control

Authenticated pages should not be stored in shared caches. Use `Cache-Control: no-store` for responses that contain personal data. This prevents a later user of the same machine or a proxy from reading the content.

## Content Security Policy in Detail

A content security policy is a list of directives. Each directive controls a category of resources.

| Directive | Controls |
|---|---|
| `default-src` | Fallback for most resource types |
| `script-src` | JavaScript sources |
| `style-src` | CSS sources |
| `img-src` | Image sources |
| `connect-src` | Fetch, WebSocket, and XMLHttpRequest destinations |
| `font-src` | Font sources |
| `object-src` | Plug-in content |
| `frame-ancestors` | Who may frame this page |
| `base-uri` | Allowed base element URLs |
| `form-action` | Allowed form submission targets |
| `upgrade-insecure-requests` | Rewrite HTTP subresource requests to HTTPS |

Source expressions include `'self'`, `'none'`, explicit origins, nonces, and hashes. `'self'` means the same origin. `'none'` blocks the category entirely.

### Nonces and Hashes

A nonce is a random value generated for each response. The server includes it in the header and on the script tag. Only scripts with the matching nonce run. The nonce must be unpredictable and must never be reused across responses.

A hash is the digest of a specific script. If the script changes, the hash changes. Hashes work well for small inline scripts; nonces work better for larger applications.

Both approaches avoid `unsafe-inline`, which allows all inline scripts and defeats much of the policy's value. Likewise, `unsafe-eval` allows string evaluation, which is common in older frameworks but weakens the policy.

### Report-Only Mode

A report-only policy does not block anything. It sends violation reports to a configured endpoint. This is how you learn what your application actually loads before enforcing a policy.

```http
Content-Security-Policy-Report-Only: default-src 'self'; script-src 'self'; report-uri /csp-report
```

Explanation: the browser evaluates the policy and sends JSON reports to `/csp-report` without blocking resources. Collect reports for a defined period, fix the application or adjust the policy, then switch to the enforcing header.

> [!important]+ Do not enforce an untested policy
>
> A strict policy applied without report-only testing can break login, analytics, or payment widgets. Test first, then enforce. A broken application is a security failure of a different kind.

```mermaid
flowchart TD
  A["Draft policy"] --> B["Deploy in report-only mode"]
  B --> C["Collect violation reports"]
  C --> D["Fix application or adjust policy"]
  D --> E{"Violations resolved?"}
  E -->|no| C
  E -->|yes| F["Deploy enforcing policy"]
  F --> G["Continue monitoring"]
```

The diagram shows the safe rollout. Report-only mode is an observation phase, not a final state. Some teams keep a report-only policy alongside an enforced one to detect drift while enforcing a stable baseline.

## Before and After Configuration

The following Flask application sends no security headers. Run it only on loopback.

Purpose: show a default response with no defensive headers.
Prerequisites: Python 3.9 or later. Dependencies: Flask. Installation: `pip install flask`.

```python
from flask import Flask

app = Flask(__name__)

@app.get("/")
def index():
    return "<html><body>Local lab page</body></html>"
```

Explanation: the response contains only the headers that Flask adds by default. There is no policy, no transport requirement, and no framing protection. Code status: NOT_TESTED.

The corrected version adds headers centrally so that every response receives them.

```python
import secrets
from flask import Flask

app = Flask(__name__)
NONCE = secrets.token_urlsafe(16)

@app.after_request
def add_headers(response):
    response.headers["Content-Security-Policy"] = (
        "default-src 'self'; "
        f"script-src 'self' 'nonce-{NONCE}'; "
        "style-src 'self'; "
        "object-src 'none'; "
        "base-uri 'self'; "
        "frame-ancestors 'none'; "
        "form-action 'self'; "
        "upgrade-insecure-requests"
    )
    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["Referrer-Policy"] = "strict-origin-when-cross-origin"
    response.headers["Cache-Control"] = "no-store"
    return response

@app.get("/")
def index_corrected():
    return f"<html><body nonce=\"{NONCE}\">Local lab page</body></html>"
```

Explanation: `after_request` applies headers to all responses. A nonce is generated once at startup for this simple example. A real application must generate a fresh nonce per response. `frame-ancestors 'none'` replaces the need for `X-Frame-Options`. `upgrade-insecure-requests` asks the browser to upgrade subresource requests.

Expected output format: a response whose headers include the policy and other values. Error handling: none needed for header assignment. Limitations: the nonce is not per-response, and HSTS is deliberately omitted because the example runs over plain HTTP. Code status: NOT_TESTED.

> [!warning]+ Nonces must be per response
>
> Reusing a nonce across many responses allows an attacker who learns it from one response to use it in another. Generate a fresh random nonce for every response and place it only in that response's header and markup.

## Web Server Configuration

Headers can also be set at the reverse proxy. The following nginx snippet is illustrative.

```nginx
server {
    listen 443 ssl;
    server_name lab.example.test;

    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Strict-Transport-Security "max-age=300" always;
    add_header Content-Security-Policy "default-src 'self'; object-src 'none'; frame-ancestors 'none'" always;

    location / {
        proxy_pass http://127.0.0.1:5000;
    }
}
```

Explanation: the `always` parameter makes nginx add headers even on error responses. The HSTS `max-age` starts small for a lab. The policy is deliberately simple. Prerequisites: nginx with a TLS certificate for the local name. Verify the syntax with `nginx -t` on your own machine. Code status: NOT_TESTED.

## Verification Script

The following script checks headers on a local endpoint. It uses `requests`.

Purpose: verify that required security headers are present on a local response.
Prerequisites: Python 3.9 or later and a running local application. Dependencies: `requests`. Installation: `pip install requests`.

```python
import requests

BASE = "http://127.0.0.1:5000"
REQUIRED = [
    "Content-Security-Policy",
    "X-Content-Type-Options",
    "Referrer-Policy",
    "Cache-Control",
]

response = requests.get(BASE, timeout=5)
print(f"status: {response.status_code}")
for header in REQUIRED:
    value = response.headers.get(header)
    print(f"{header}: {'present' if value else 'MISSING'}")
```

Explanation: the script requests a local page and checks that each expected header exists. It does not judge whether the values are correct; that needs human review.

Expected output format: a status line followed by one line per header. This note does not print results because it was not executed. Error handling: connection errors raise exceptions from `requests`. Limitations: the script does not validate the policy syntax or the nonce. Code status: NOT_TESTED.

Testing method: run the script against the default Flask version and then the corrected version. The default version should show missing headers. The corrected version should show them present.

## Common Mistakes

1. Enforcing a policy without a report-only phase.
2. Generating a nonce once and reusing it.
3. Setting HSTS with a long duration before HTTPS is fully working.
4. Keeping `unsafe-inline` and `unsafe-eval` in the final policy.
5. Setting `X-Frame-Options` and a conflicting `frame-ancestors` directive.
6. Forgetting error responses; headers should be added centrally.
7. Adding headers at the proxy but not on direct application access.
8. Treating headers as a fix for injection or broken authorization.

## Mapping to Standards

| Header or policy | ASVS area | WSTG area | Risk |
|---|---|---|---|
| Content-Security-Policy | Configuration | Client-side tests | Cross-site scripting |
| HSTS | Communication security | Configuration tests | Downgrade |
| X-Content-Type-Options | Configuration | Configuration tests | MIME confusion |
| Referrer-Policy | Data protection | Configuration tests | Information disclosure |
| Cache-Control | Data protection | Session tests | Data exposure |

## Building a Policy Step by Step

A policy that starts strict and narrows over time is easier to maintain than one that starts loose. The following sequence works in a local lab.

1. Begin with `default-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'`. Deploy in report-only mode.
2. Observe which resources the application loads. Add the smallest necessary origins for images, fonts, and styles.
3. Handle scripts last. Move inline scripts to external files, or add a per-response nonce.
4. Remove `unsafe-inline` and `unsafe-eval` once the application no longer needs them.
5. Add `connect-src` to restrict where JavaScript may send requests.
6. Add `form-action` to restrict form destinations.
7. Turn on `upgrade-insecure-requests` once HTTPS is ready.
8. Switch from report-only to enforcing.

Each step should be a separate change. If something breaks, you know which directive caused it. Keep the old report-only policy active after enforcement to see attempts that would have been blocked.

> [!tip]+ Treat the policy as code
>
> Store the policy in your repository and review changes like any other code. A policy pasted into a server console has no history and no owner.

## Cross-Origin Isolation Headers

Three headers help isolate a page from other origins.

- `Cross-Origin-Opener-Policy` with `same-origin` prevents other origins from keeping a reference to your window. This reduces some cross-window attacks.
- `Cross-Origin-Embedder-Policy` with `require-corp` requires embedded resources to opt in to being loaded. It is used when a page needs stronger isolation, for example for certain browser features.
- `Cross-Origin-Resource-Policy` with `same-origin` tells browsers that the resource should not be loaded by other sites.

These headers can break integrations. Deploy them in a lab first and check that legitimate embeds still work. They are not substitutes for a content security policy; they address different aspects of origin isolation.

## Reporting and Monitoring CSP Violations

A violation report tells you that the browser blocked something. The old `report-uri` directive is widely supported; the newer `report-to` mechanism uses a reporting endpoint configuration. Support differs across browsers, so check current documentation for your target browsers.

A useful report endpoint records the following fields: the document URL, the blocked URI, the violated directive, the effective policy, and a timestamp. Do not record full cookies or personal data. Reports can contain URLs with identifiers, so apply the same data handling rules as for logs.

Monitor reports after enforcement. A sudden increase can mean one of two things: a deployment changed the application, or someone is probing the page. Investigate both.

> [!note]+ Not every violation is an attack
>
> Browser extensions, outdated bookmarks, and third-party widgets generate reports. Group by violated directive and blocked URI before treating a report as malicious.

## Testing with ZAP and Browser Tools

A passive scan in [[32-ZAP]] will observe these headers and may report missing ones. That is a useful first pass. Then open the browser developer tools and inspect the response headers directly. Confirm that headers appear on error pages and redirected responses as well as the home page.

For content security policy, open the console and look for violation messages. In report-only mode, messages describe what would have been blocked. In enforcing mode, blocked resources produce errors and the page may look different. Compare the page before and after enforcement in a lab.

The lab [[Security-Headers-Lab]] walks through this loop with a local application. Use [[43-Security-Testing-Script]] for a reusable checker.

## Limitations

Headers have real limits.

- A browser that does not support a header gains no protection from it.
- A policy can be bypassed if the application allows user-controlled JSONP endpoints or open redirects on allowed origins.
- Headers do not fix output encoding, authorization, or session management.
- A policy applied only at the proxy is missing when the application is reached directly.
- Strict transport security helps only after the browser has seen the header over HTTPS at least once, unless the site is on a preload list.

Keep headers as one layer in a defence-in-depth design. The primary controls remain secure code and correct configuration.

## Header Reference Examples

The following response shows a reasonable set of headers for a simple lab application served over HTTPS.

```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Cache-Control: no-store
Referrer-Policy: strict-origin-when-cross-origin
X-Content-Type-Options: nosniff
Strict-Transport-Security: max-age=300
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'
```

Explanation: the policy allows only same-origin scripts and styles, blocks plug-in content, restricts the base element, and prevents framing. HSTS uses a short duration suitable for initial testing. `Cache-Control: no-store` protects authenticated content.

A stricter response for an application with third-party resources might look different.

```http
Content-Security-Policy: default-src 'none'; script-src 'self' 'nonce-LOCALNONCE'; style-src 'self'; img-src 'self' data:; connect-src 'self'; font-src 'self'; object-src 'none'; base-uri 'none'; frame-ancestors 'none'; form-action 'self'
```

Explanation: `default-src 'none'` blocks everything not explicitly allowed. `img-src` permits data URLs for small local images. The nonce value is a placeholder; generate a fresh random value per response. Code status: NOT_TESTED.

## Deployment Patterns

Where you add headers matters as much as what you add.

- Application middleware applies headers to every route and keeps the setting close to the code. This is a good default.
- Reverse proxy configuration applies headers centrally and can cover several applications. Ensure that direct access to the application cannot bypass the proxy.
- Cloud platform rules apply headers at the edge. Check whether the rules also apply to error pages and cache misses.

A common failure is duplication. If both the application and the proxy add the same header with different values, the browser may see two headers. Behaviour can be inconsistent. Choose one owner for each header and document it.

## Review Checklist

1. Confirm that every response class receives headers, including redirects and errors.
2. Confirm that the content security policy was tested in report-only mode.
3. Confirm that nonces are random and per response.
4. Confirm that `unsafe-inline` and `unsafe-eval` are absent unless explicitly justified.
5. Confirm that HSTS is served only over HTTPS.
6. Confirm that sensitive responses are not cached.
7. Confirm that only one layer sets each header.
8. Confirm that a verification script runs in the deployment pipeline.

## A Header Review Workflow

Review headers in three passes. The first pass checks presence. The second pass checks values. The third pass checks consistency across responses.

In the first pass, request the home page and confirm that each expected header exists. In the second pass, read each value. A content security policy that contains `*` in `script-src` is present but weak. A referrer policy of `unsafe-url` is present but discloses more than needed. Presence is not correctness.

In the third pass, check a redirect, a 404 page, and an error response. Headers added only in a success handler are a common mistake. A middleware or proxy rule that applies to every response avoids this problem.

| Response type | Why it matters |
|---|---|
| Home page | Most visible to users and scanners |
| Redirect | Can leak referrer information |
| Not found page | Often generated by a different handler |
| Server error | May disclose technology details |
| Static asset | Often served by a different component |

> [!tip]+ Test the deployed path
>
> If a proxy serves static files directly, application middleware will not add headers to those responses. Configure the proxy as well, or route all responses through the application.

## Browser Support and Progressive Enhancement

Not every browser supports every header. This is acceptable if headers are layered. An older browser that ignores `frame-ancestors` may still honour `X-Frame-Options`. A browser that ignores fetch metadata headers still benefits from a content security policy.

Send both modern and legacy headers during a transition period. Remove the legacy header only when you know your supported browser set no longer needs it. Record the decision in a compatibility note.

Progressive enhancement also applies to policy strictness. A policy that is slightly looser but deployed correctly is better than a perfect policy that nobody can maintain. Tighten it over time with evidence from reports.

## Documenting the Policy

A content security policy changes how the application behaves. Document it like an interface.

- Record the owner of the policy.
- Record the reason for each non-obvious source expression.
- Record the report endpoint and who reviews it.
- Record the procedure for adding a new external resource.
- Record the rollback step if enforcement breaks the application.

This documentation prevents the common pattern where a developer adds a third-party script, the page breaks, and someone adds `unsafe-inline` as a quick fix. With a documented process, the developer knows to request a policy change and a nonce.

## Building a Header Baseline

Record the headers sent by your application today, including the ones it does not send. Use a script to capture the values and store the result with the release version. This baseline is the reference for later changes.

When a deployment changes a header, the diff is a review item. Sometimes the change is intentional, such as tightening a policy. Sometimes it means a component was moved behind a different server. Both are worth knowing.

A baseline also supports incident response. If a vulnerability is announced that depends on a missing header, you can check your stored baseline instead of guessing. Keep the baseline in source control so that its history is available.

## Testing Matrix

Run header checks against a small matrix of responses. Include the home page, a login page, a redirect, a not found page, and a static asset. Each may be served by a different part of the stack.

| Response | Likely server | Common gap |
|---|---|---|
| Home page | Application | Policy missing |
| Login page | Application | Cache-Control missing |
| Redirect | Framework | Headers dropped |
| Not found page | Framework | Policy missing |
| Static asset | Web server | Headers not configured |

The matrix prevents the false conclusion that headers are configured everywhere because the home page looks correct.

## Final Checklist

A header review takes five minutes and answers five questions.

- Are the expected headers present on all response classes?
- Was the content security policy rolled out through report-only mode?
- Are nonces random per response and absent from logs?
- Is HSTS served only over HTTPS with a tested duration?
- Is one component the clear owner of each header?

Record the answers with the application version. The record becomes the baseline for the next release.

## Summary

Security headers are a low-cost, high-value layer. Roll out content security policy through report-only mode, generate nonces per response, add headers centrally, and verify them with a simple script. They strengthen a design; they do not replace it.

## References

- [OWASP HTTP Headers Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [MDN Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) — MDN. Accessed 2026-11-27.
- [MDN Strict-Transport-Security](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security) — MDN. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-27.
- [nginx add_header documentation](https://nginx.org/en/docs/http/ngx_http_headers_module.html) — nginx. Accessed 2026-11-27.
