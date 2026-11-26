---
title: Content Security Policy Overview
aliases:
  - Content Security Policy
  - CSP
tags:
  - web-security
  - web-fundamentals
  - browser
  - csp
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Content Security Policy Overview

> [!info]+ Key idea
>
> Content Security Policy, abbreviated CSP, is a browser header that restricts which resources a page may load and execute. A strict policy blocks inline scripts and untrusted script origins, so many cross-site scripting attacks fail even when output encoding has a mistake.

## 1. Introduction and Fundamentals

A web page normally loads scripts, styles, images, and fonts from many places. A browser will happily execute a script tag injected by an attacker. CSP changes this by giving the browser an allowlist of sources for each resource type.

The policy is delivered as an HTTP response header or a meta element. The header form is preferred because it can cover the whole response and supports all directives. When the policy is active, the browser blocks resources that do not match the allowlist and can report violations to a configured endpoint.

CSP is a defense in depth control. It does not fix the underlying injection bug, but it can prevent the injected content from executing. It works best with output encoding and safe DOM APIs.

Key terms include directive (a rule for a resource category), source expression (a value in a directive such as a URL or keyword), nonce (a random value that marks a specific inline script), hash (a digest of an inline script), and report-only mode (a mode that logs violations without blocking).

## 2. Directives

The following diagram groups the main directive families.

```mermaid
flowchart TD
  A["Content Security Policy"] --> B["script-src: scripts"]
  A --> C["style-src: styles"]
  A --> D["img-src: images"]
  A --> E["connect-src: fetch targets"]
  A --> F["frame-ancestors: who may embed"]
  A --> G["default-src: fallback"]
  A --> H["object-src and base-uri"]
```

In the diagram, `script-src` is the most important directive for XSS defense. `connect-src` limits where script may send data. `frame-ancestors` replaces older clickjacking defenses. `default-src` supplies fallbacks for directives that are not named.

### 2.1 Important Directives

`script-src` controls script execution. `style-src` controls styles. `img-src` controls images. `connect-src` controls fetch, WebSocket, and similar connections. `font-src` controls fonts. `frame-src` controls nested frames. `frame-ancestors` controls who may embed the page. `base-uri` restricts base tags. `form-action` restricts form destinations. `object-src` controls plugin content and should usually be set to `none`.

### 2.2 Source Expressions

`'self'` allows resources from the same origin. A full URL allows a specific origin. `https:` allows any HTTPS origin. `'none'` allows nothing. `'unsafe-inline'` allows inline code, which weakens the policy. `'unsafe-eval'` allows `eval`, which also weakens it. Nonces and hashes allow specific inline content without a blanket allowance.

### 2.3 Strict Policies

A strict policy typically includes `default-src 'self'`, `script-src 'self'`, `object-src 'none'`, and `base-uri 'self'`. It avoids `'unsafe-inline'` and `'unsafe-eval'`. Inline scripts are either removed or given a nonce that changes per response.

### 2.4 Report-Only Mode

`Content-Security-Policy-Report-Only` logs violations without blocking them. This lets a team discover legitimate resources before enforcing the policy. Reports include the blocked URI, the directive, and the document URI.

## 3. Technical Internals

### 3.1 How the Browser Enforces

When the parser encounters a resource, the browser checks the relevant directive. If the source is not allowed, the resource is not fetched or executed. For inline script, the browser checks for a valid nonce or hash.

### 3.2 Nonces

A nonce is generated freshly for each response and placed both in the header and on the script tag. An attacker who injects markup cannot know the nonce, so the injected script is blocked. Nonces must not be reused across responses.

### 3.3 Hashes

A hash is the digest of a specific inline script. If the script content changes, the hash changes. Hashes are useful for small static inline snippets but difficult to maintain for large scripts.

### 3.4 Reporting

The `report-uri` or `report-to` directive tells the browser where to send violation reports. Reports help teams find mistakes and detect attacks. They may contain sensitive URLs, so the endpoint must be protected.

## 4. Security Analysis

### 4.1 Threat Model

The attacker injects markup or script into a page. Without CSP, the browser executes it. With a strict CSP, execution requires a source the policy allows, which the attacker usually cannot control.

### 4.2 Limitations

CSP does not stop injection into a script that is already allowed. If an attacker can modify the content of an allowed external script, CSP will not help. It does not sanitize data or fix server-side flaws. Policies with `'unsafe-inline'` or broad origins provide weak protection.

### 4.3 Detection and Prevention

Detection uses report-only mode and browser console messages. Prevention builds a strict policy, removes inline scripts, uses nonces where needed, and monitors reports. JSONP endpoints on allowed origins can undermine a policy, so allowed origins must be reviewed.

## 5. Practical Implementation

### 5.1 A Strict Header

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'; report-uri /csp-report
```

Purpose: allow only same-origin resources and report violations. `object-src 'none'` blocks plugin content. `base-uri 'self'` prevents base tag tricks. `frame-ancestors 'none'` blocks embedding. Dependencies: a server that sends the header. Expected behavior: injected inline scripts are blocked. Verification: check the console and the report endpoint.

### 5.2 A Vulnerable and Secure Policy

The vulnerable policy allows inline script.

```http
Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline'
```

The secure policy uses a nonce.

```http
Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-RANDOM123'
```

Purpose: show why `'unsafe-inline'` defeats most of CSP's XSS benefit. An injected script tag without the nonce is blocked. Dependencies: a server that generates a fresh nonce per response. Expected behavior: legitimate scripts run and injected ones do not. Verification: inject a harmless test tag and confirm it is blocked.

### 5.3 Adding a Nonce in Django

```python
import secrets

def render_with_csp(request):
    nonce = secrets.token_urlsafe(16)
    response = render(request, "page.html", {"nonce": nonce})
    response["Content-Security-Policy"] = f"script-src 'self' 'nonce-{nonce}'"
    return response
```

Purpose: generate a fresh nonce and place it in both the header and template. `secrets.token_urlsafe` produces a random value. Dependencies: Django. Expected behavior: each response has a different nonce. Security implication: reusing a nonce allows an attacker who saw one response to inject script into another. Verification: request the page twice and compare nonces.

```html
<script nonce="{{ nonce }}">console.log('allowed');</script>
```

Purpose: mark the legitimate inline script with the nonce. Dependencies: a Django template. Verification: confirm the inline script runs while an injected one is blocked.

### 5.4 Report-Only Deployment

```http
Content-Security-Policy-Report-Only: default-src 'self'; report-uri /csp-report
```

Purpose: collect violations without breaking the site. Dependencies: a server and a report endpoint. Expected behavior: legitimate blocked resources appear in reports. Verification: review reports for several days before switching to enforcing mode.

## 6. Advanced Topics

### 6.1 Strict Dynamic

`'strict-dynamic'` allows scripts loaded by a trusted script to execute, while ignoring host allowlists. It reduces maintenance for applications with many script hosts. It requires nonces or hashes on the initial scripts.

### 6.2 Trusted Types Integration

Trusted Types make DOM sinks reject plain strings. Combined with CSP, they close many DOM XSS paths. A policy can require trusted values for `innerHTML` and similar APIs.

### 6.3 CSP and Third-Party Widgets

Analytics and advertising scripts complicate policies because they load additional resources. Isolating them in frames on separate origins reduces the need to weaken the main policy.

## 7. Common Mistakes and Misconceptions

Believing any CSP stops XSS is wrong. A policy with `'unsafe-inline'` offers little protection.

Using a static nonce defeats the mechanism because an attacker can learn it.

Forgetting `object-src 'none'` leaves plugin content available.

Omitting `base-uri` allows base tag tricks.

Ignoring reports hides mistakes and attacks.

## 8. Worked Example: Hardening a Reporting Dashboard

### 8.1 The Scenario

A dashboard loads its own scripts and one analytics script. The team wants a strict policy without breaking analytics.

### 8.2 The Policy

```http
Content-Security-Policy: default-src 'self'; script-src 'nonce-RANDOM123' https://analytics.example.com; object-src 'none'; base-uri 'self'; frame-ancestors 'none'
```

Purpose: allow same-origin resources, the analytics origin, and scripts with the current nonce. Dependencies: nonce generation and a trusted analytics host. Expected behavior: legitimate scripts run; injected inline scripts fail. Verification: use report-only mode first and review violations.

### 8.3 Review Checklist

- Is `'unsafe-inline'` absent?
- Is `'unsafe-eval'` absent?
- Are nonces fresh per response?
- Is `object-src 'none'` present?
- Is reporting enabled?
- Are allowed origins reviewed for JSONP endpoints?

> [!note+] CSP is a second layer
>
> Keep output encoding and safe DOM APIs. CSP reduces the chance that a mistake becomes exploitable.

## 9. Applied CSP Engineering

### 9.1 Building a Policy Incrementally

A safe rollout follows a fixed order. Start in report-only mode with a restrictive baseline. Review reports and add only the sources the application truly needs. Fix inline scripts by moving them to files or adding nonces. Switch to enforcing mode after the report volume is acceptable.

```http
Content-Security-Policy-Report-Only: default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'self'; report-uri /csp-report
```

Purpose: observe violations without breaking the site. Dependencies: a report endpoint. Expected behavior: violations appear in the report log. Verification: confirm reports arrive before switching modes.

### 9.2 Nonce Generation Requirements

A nonce must be unpredictable, unique per response, and present only once in the policy. A static nonce can be learned by an attacker and reused in injected markup. A nonce that appears in multiple responses is equally unsafe.

```python
import secrets
nonce = secrets.token_urlsafe(18)
```

Purpose: generate a strong nonce. `secrets` uses a cryptographically strong random source. Dependencies: Python 3.6 or newer. Expected output is a random string. Verification: request the page twice and confirm different values.

### 9.3 Directive Reference

| Directive | Controls |
|---|---|
| default-src | Fallback for many categories |
| script-src | Script execution |
| style-src | Stylesheets and inline styles |
| connect-src | Fetch and WebSocket targets |
| img-src | Image sources |
| frame-ancestors | Who may embed the page |
| form-action | Form submission targets |

### 9.4 Reporting Endpoint

```javascript
app.post('/csp-report', express.json({ type: 'application/csp-report' }), (req, res) => {
  console.log(JSON.stringify(req.body));
  res.status(204).end();
});
```

Purpose: receive CSP violation reports. Express.js parses the special media type. The handler logs the report and returns no content. Dependencies: Express.js. Security implication: reports may contain URLs with sensitive parameters, so restrict log access. Verification: trigger a violation and confirm a report arrives.

### 9.5 Common Bypasses to Check

Allowed origins that host JSONP endpoints can turn a script source into an execution path. A wildcard in `default-src` weakens many categories at once. An `'unsafe-inline'` in `script-src` defeats the main benefit. Review allowed origins for user-controlled content.

> [!warning]+ CSP is not a sanitizer
>
> Keep output encoding and safe DOM APIs. A policy is a second layer that reduces impact, not a fix for injection.

## 10. Cross-Cutting Considerations

### 10.1 CSP and Defense in Depth

CSP reduces the chance that an injection becomes code execution. It does not remove the injection. Output encoding, safe DOM APIs, and framework autoescaping still do the primary work. A team that adopts CSP and relaxes encoding has traded one control for a weaker one.

### 10.2 Policy Maintenance

Policies rot when new resources are added. A new analytics script or font source may be blocked in production. Report-only mode and a monitored report endpoint reveal these changes before they become outages. Treat a policy change as a code change with review and testing.

### 10.3 Strict Dynamic Trade-offs

`strict-dynamic` reduces the need to list every script origin but depends on a trusted loader. If the loader accepts a URL from user input, the policy can be bypassed because it will load that script as trusted. Validate URLs passed to script loaders even under a strict policy.

### 10.4 Interaction with Frames

A CSP applies to the document that sends it. A framed document needs its own policy. `frame-ancestors` controls who may embed the document and is not affected by `default-src`. Confusing these scopes leads to policies that appear stronger than they are.

### 10.5 Review Checklist

- Is the policy enforced, not only report-only?
- Are unsafe-inline and unsafe-eval absent?
- Are nonces fresh per response?
- Is object-src set to none?
- Is base-uri restricted?
- Are reports monitored?
- Are allowed origins free of user-controlled JSONP endpoints?

| Weak policy element | Effect |
|---|---|
| unsafe-inline | Injected inline scripts run |
| unsafe-eval | Dynamic code execution allowed |
| Wildcard script source | Any origin may supply scripts |
| Missing report endpoint | Violations go unnoticed |

> [!important+] A policy is only as strong as its exceptions
>
> One broad source expression can undo the value of the rest of the policy.

### 10.6 Closing Notes

A Content Security Policy is a living artifact. It reflects the application's current resource graph, and that graph changes whenever a library, font, or analytics provider is added. Teams that treat the policy as a one-time task end up with either a stale policy that blocks legitimate resources or a relaxed policy that provides little benefit. Monitoring reports closes that gap.

There is also a human factor. A strict policy can create friction during development, which tempts developers to add broad exceptions. Providing a clear path for legitimate additions, such as a nonce-based build step, reduces that pressure. The goal is a policy that developers can work with rather than one they routinely weaken.

Finally, measure the policy rather than assuming it works. Use a scanner to grade it, check reports for violations, and test injection payloads in a lab. A policy that blocks a harmless test script is good evidence that it will block a harmful one.

Keep a record of deliberate exceptions and the reason for each one, so a future reviewer can remove them when the need ends. Review that record on a fixed schedule and confirm that each exception still corresponds to a resource the application actually loads today.

## 11. Summary

Content Security Policy restricts which resources a page may load and execute. Key directives cover scripts, styles, images, connections, and framing. Strict policies avoid inline code and use nonces or hashes. Report-only mode supports safe rollout. CSP does not fix injection bugs, so it complements encoding and safe DOM practices.

## References

- [Content Security Policy Level 3](https://www.w3.org/TR/CSP3/) — W3C Web Application Security Working Group. Accessed 2026-11-26.
- [MDN: Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) — Mozilla. Accessed 2026-11-26.
- [OWASP Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Google CSP Evaluator](https://csp-evaluator.withgoogle.com/) — Google. Accessed 2026-11-26.
