---
title: frame-ancestors Directive
aliases:
  - frame-ancestors
  - CSP frame ancestors
tags:
  - web-security
  - browser-security
  - http-headers
  - clickjacking
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# frame-ancestors Directive

> [!info]+ Key idea
>
> The `frame-ancestors` Content Security Policy directive controls which pages may embed the protected page in a frame. It is the modern replacement for X-Frame-Options and is the primary defense against clickjacking.

## 1. Introduction and Fundamentals

Clickjacking (also called UI redressing) occurs when an attacker loads a target page in a transparent or disguised iframe and tricks the user into interacting with it. The user thinks they are clicking a harmless control, but the click reaches the embedded page and performs an action such as changing a setting or approving a payment. The defense is to prevent the page from being embedded by an untrusted site.

The older control was the `X-Frame-Options` header with values `DENY`, `SAMEORIGIN`, and `ALLOW-FROM`. It had limitations: it did not support multiple origins well, and `ALLOW-FROM` was inconsistently implemented. The `frame-ancestors` directive in Content Security Policy supersedes it.

`frame-ancestors` belongs to the framed page, not the framing page. The page that must be protected sends the directive. It lists the origins allowed to embed it. A value of `'none'` forbids all framing. `'self'` allows only the page's own origin. A list of host sources permits specific embedders.

```http
Content-Security-Policy: frame-ancestors 'none'
```

```http
Content-Security-Policy: frame-ancestors 'self' https://partner.example.test
```

> [!important]+ frame-ancestors does not fall back to default-src
>
> This directive must be written explicitly. A policy with only `default-src 'self'` does not restrict framing. Teams often assume the fallback applies, and it does not.

## 2. Technical Internals

### 2.1 Directive Values

The accepted values are `'none'`, `'self'`, scheme sources, host sources, and wildcards. `'none'` must appear alone. Each ancestor in the chain must match an allowed source. If a page is embedded in a frame that is itself embedded, every ancestor must be permitted.

```mermaid
flowchart TD
  TOP["Top-level page requests an iframe"] --> CHECK["Browser checks the framed page policy"]
  CHECK --> EACH{"Every ancestor allowed?"}
  EACH -->|"Yes"| LOAD["Frame loads"]
  EACH -->|"No"| BLOCK["Frame is blocked"]
```

The diagram shows that the check applies to the whole ancestor chain, not just the immediate parent.

### 2.2 Delivery Restrictions

`frame-ancestors` is only enforced when delivered through the `Content-Security-Policy` HTTP response header. A meta element carrying this directive is ignored. Report-only mode does not generate violation reports for it. These exceptions are documented in the CSP specification and were noted in `[[CSP-Delivery]]` and `[[CSP-Report-Only]]`.

Because report-only cannot measure it, teams must test framing enforcement directly. Create a local parent page with an iframe pointing to the protected page and confirm the frame is blocked.

### 2.3 Relationship to X-Frame-Options

Browsers that support both prefer `frame-ancestors` and ignore `X-Frame-Options`. Keeping both headers provides coverage for older browsers, but they must not contradict each other. A CSP that allows framing while X-Frame-Options denies it produces inconsistent behavior across browsers. Prefer alignment.

### 2.4 Direction of Control

It is easy to confuse `frame-ancestors` with `frame-src`. The first controls who may embed this page. The second controls what this page may embed. A complete framing posture usually sets both.

## 3. Security Analysis

The threat is clickjacking. An attacker needs to embed the target page and overlay or disguise it. If the browser refuses to create the frame, the attack fails. This is a clean, effective control with little application impact for pages that are not meant to be embedded.

The prerequisite is identifying which pages legitimately need framing. A payment page may be embedded by a merchant. An administrative console probably should never be framed. A single application may need different policies on different routes.

`frame-ancestors` does not protect against all UI attacks. Same-origin framing is allowed under `'self'`, so a page on the same origin can still frame another. It does not stop script from making requests directly. It does not stop an attacker who convinces the user to navigate normally.

Limitations include the report-only exception and meta element exclusion. A policy delivered incorrectly provides no protection. Verification must use the enforcing header and a real iframe test.

Detection includes checking the header on sensitive pages and attempting to frame them from an external local host. Browser developer tools show a console message when a frame is refused.

## 4. Practical Implementation

### 4.1 Express Configuration

```javascript
const express = require('express');
const helmet = require('helmet');
const app = express();

app.use(helmet({
  frameguard: false,
  contentSecurityPolicy: {
    directives: {
      'default-src': ["'self'"],
      'frame-ancestors': ["'none'"],
      'object-src': ["'none'"]
    }
  }
}));

app.listen(3000, '127.0.0.1');
```

Purpose: set `frame-ancestors 'none'` and disable helmet's X-Frame-Options middleware to avoid conflicting rules. `frameguard: false` turns off the older header. Dependencies: Express and helmet. Expected result: the CSP header contains the directive. Verification: try to frame the page from a local parent and confirm it is blocked. Common error: leaving both controls with different values.

### 4.2 Nginx Configuration

```nginx
server {
    listen 443 ssl;
    server_name app.example.test;

    add_header Content-Security-Policy "default-src 'self'; frame-ancestors 'self'; object-src 'none'" always;
}
```

Purpose: allow framing only by the same origin. Dependencies: Nginx. Expected result: same-origin frames load, cross-origin frames are blocked. Verification: use two local hosts to test both cases.

### 4.3 Local Frame Test

Create a parent page at `attacker.lab.test` with an iframe pointing to `app.lab.test`. All names are local lab hosts. With `frame-ancestors 'none'`, the frame is refused and the console reports a violation. With `'self'`, the frame from another host is still refused. With a list naming `https://attacker.lab.test`, the frame loads. No external system is contacted.

### 4.4 Verifying with curl

```bash
curl -sS -D - -o /dev/null https://127.0.0.1:8443/ | Select-String -Pattern 'Content-Security-Policy'
```

Purpose: confirm the directive is present in the delivered header. The `-k` flag may be needed for a self-signed lab certificate and must never be used on a real site. Verification: confirm `frame-ancestors` appears and that the page is not relying on a meta element.

## 5. Advanced Topics

### 5.1 Policy by Page Type

Administrative and account pages should use `'none'`. Pages that must be embedded by partners should list only those partners. A site that embeds its own pages in frames can use `'self'`. Avoid wildcards and scheme sources because they permit broad embedding.

### 5.2 Deployment by Architecture

A monolithic application can set the directive in middleware. A microservices architecture should set it at the gateway for all responses, with exceptions for specific routes. A static site needs an edge header rule because a meta element will not work.

### 5.3 Detection and Governance

Add a check that asserts the header on sensitive routes. Test framing from an external local host in a staging environment. Review the policy when adding a partner integration that requires embedding.

### 5.4 Worked Example: Protecting a Settings Page

A settings page allows changing an email address. A review finds no framing restriction. The team adds `frame-ancestors 'none'` to the CSP header on that route and confirms with a local parent page that framing is refused. They keep X-Frame-Options `DENY` for older browsers. A clickjacking test that previously worked now fails. The page's other CSP directives remain unchanged.

### 5.5 Limitations

Browsers that do not support CSP Level 2 fall back to X-Frame-Options if present. Same-origin framing is permitted under `'self'`. The directive does not stop a page from being opened in a normal top-level navigation. It is a specific control for embedding.

### 5.6 Detailed Policy Selection

Start with the most restrictive value and widen only for a documented need. An administrative interface should use `'none'`. A public application that never embeds itself should also use `'none'`. A page that is legitimately embedded by its own application can use `'self'`. A page embedded by a named partner should list only that partner's origin, including the scheme.

Avoid scheme sources and wildcards. They permit any host on that scheme to embed the page, which defeats the purpose. If a partner uses several origins, list each one explicitly and review the list when the partner changes infrastructure.

### 5.7 Detailed Test Matrix

Create a local protected page and three local parent pages: same origin, different origin, and a listed partner origin. Test each value of `frame-ancestors` and record which parents can embed the page. With `'none'`, all fail. With `'self'`, only the same-origin parent succeeds. With a host list, only the listed parent succeeds. Check that a nested frame chain fails when an intermediate ancestor is not allowed. All hosts are local lab names and no external system is used.

Repeat the test with the directive in a meta element. The frame loads even though the page appears to have a policy. This confirms the delivery restriction.

### 5.8 Deployment by Architecture

A monolithic application can set the directive in middleware with route-specific values. A static site needs an edge header rule because a meta element will not work. A microservice architecture should set the header at the gateway for all sensitive routes. A site that uses both X-Frame-Options and CSP should align them so behavior is consistent across browsers.

### 5.9 Worked Example of a Partner Embed

A reporting dashboard is embedded by a partner portal. The team sets `frame-ancestors https://partner.example.test` on the dashboard route and `'none'` on all other routes. They test from a local parent page that mimics the partner origin and from an unrelated host. Only the listed parent succeeds. They keep X-Frame-Options `ALLOW-FROM` only for legacy browsers and document that CSP is authoritative.

### 5.10 Summary

`frame-ancestors` is the primary clickjacking defense. It must be delivered as an HTTP header, is not observable in report-only mode, and checks the entire ancestor chain. Use `'none'` by default and narrow exceptions for named partners. Align with legacy framing headers and verify with a local iframe test.

### 5.11 Detailed Ancestor Chain Behavior

The browser checks every document in the ancestor chain, not only the immediate parent. If a page allows `https://partner.example.test` but that page is itself embedded in `https://untrusted.example.test`, the chain fails because the top-level ancestor is not allowed. This prevents an attacker from wrapping an allowed embedder inside their own page. A lab test with nested local iframes confirms the behavior.

A source list can name several ancestors. Each ancestor must match at least one expression. Wildcards should be avoided. A scheme source permits any host on that scheme, which is rarely intended for a sensitive page.

### 5.12 Detailed X-Frame-Options Interaction

Browsers that support CSP ignore `X-Frame-Options` when `frame-ancestors` is present. Keeping both aligned avoids inconsistent behavior. A page that uses `frame-ancestors 'none'` can keep `X-Frame-Options: DENY` for older browsers. A page that allows a partner should use a CSP host list and the legacy `ALLOW-FROM` only if legacy support is actually needed. A conflict between the two creates a browser-dependent result that is hard to debug.

### 5.13 Governance

Set the directive at a central point and override only on routes with a documented embedding need. Include the value in the security header checklist. Test sensitive routes from an external local host after each release. Review partner allowlists when contracts end, because a former partner should lose embedding rights.

### 5.14 Detailed Example of a Clickjacking Test

Create a local parent page that loads the protected page in an iframe with zero opacity and positions a fake button over it. With no framing restriction, clicks on the fake button reach the embedded page. After adding `frame-ancestors 'none'`, the frame is refused and the attack fails. This lab test demonstrates the defense without any real target. It uses only local hosts.

### 5.15 Summary

`frame-ancestors` controls embedding and is the primary clickjacking defense. It is delivered only as an HTTP header, cannot be observed in report-only mode, and checks the full ancestor chain. Default to `'none'` and add narrow partner exceptions. Align with legacy framing headers and verify with a local iframe test after each release.

### 5.16 Detailed Relationship to Other Framing Controls

`frame-src` controls what the protected page may embed. `frame-ancestors` controls who may embed it. `sandbox` in CSP imposes restrictions on the protected page itself. `X-Frame-Options` is the legacy ancestor control. A complete framing design sets all relevant controls deliberately. A page that uses `frame-ancestors 'none'` and also uses `frame-src 'self'` prevents itself from being framed and limits what it frames.

A clickjacking defense also needs UI design. Sensitive actions should require a fresh confirmation, and important state changes should not be triggerable by a single click. These application-level controls remain useful even when framing is blocked.

### 5.17 Detailed Example of a Partner Integration

An application is embedded in a partner portal at `https://portal.example.test`. The team sets `frame-ancestors https://portal.example.test` on the relevant route and `'none'` everywhere else. They test from a local parent mimicking the partner origin and from an unrelated host. The partner succeeds and the unrelated host fails. They also verify that a nested frame inside the partner page is blocked, because the chain includes an ancestor not in the list.

### 5.18 Summary

`frame-ancestors` is a precise control for embedding. Deliver it as an HTTP header, default to `'none'`, add narrow partner exceptions, check the full ancestor chain, align with legacy headers, and verify with a local iframe test. It is the primary clickjacking defense but works best with application-level confirmation steps.

### 5.19 Final Design Note

Framing is a trust decision: the page decides who may wrap it. Default to refusing everyone, and name exceptions deliberately. Because the directive is delivered as a header and cannot be monitored in report-only mode, verify it with a real local frame test. Keep legacy framing headers aligned so behavior is consistent across browsers.

### 5.20 Detailed Scenario: A Nested Chain

A partner portal at `https://partner.example.test` embeds the application. The application's policy lists only that partner. An attacker creates a page at `https://attacker.example.test` that embeds the partner portal. Because the top-level ancestor is not in the allowlist, the application refuses to load in the inner frame. The browser checks every ancestor, so wrapping an allowed embedder does not bypass the control. A local test with three nested hosts confirms this.

### 5.21 Detailed Scenario: A Meta Element Mistake

A team adds `frame-ancestors 'none'` to a meta element and considers the page protected. A local parent page loads it in an iframe successfully. The team moves the directive to the HTTP header and repeats the test; the frame is now refused. The exercise demonstrates that delivery method determines whether the directive exists at all. It is a common reason a page that appears to have a policy remains clickjackable.

### 5.22 Review cadence

Test framing of sensitive routes after each release from an external local host. Review the partner allowlist when contracts change. Confirm the legacy framing header still matches the CSP value. Keep the list of embeddable routes short and documented so nobody adds a broad exception casually.

### 5.23 Closing note

Clickjacking depends on embedding, so refusing embedding is a direct and reliable defense. `frame-ancestors` expresses that refusal precisely. Deliver it as a header, keep it on every sensitive route, and verify with a frame test. A few lines of configuration remove an entire attack class.

### 5.24 Final reminder

Deliver the directive as an HTTP header and test with a real frame. A policy in a meta element is not a policy for framing. Verify from a host you control and repeat after each release.

### 5.25 Practical takeaway

Put `frame-ancestors 'none'` in the baseline CSP header for all routes, then add a named exception only for a route with a documented partner embed. Keep X-Frame-Options aligned for legacy browsers and confirm with a local iframe test after each release.

### 5.26 Closing summary

Use the header, default to `'none'`, add narrow exceptions, and test with a frame. The directive is small and the clickjacking defense is direct. Remember that it is not observable in report-only mode and that a meta element carries no weight for framing, so the enforcing header is the only proof that the control exists.

## 6. Common Mistakes and Misconceptions

Putting the directive in a meta element has no effect.

Expecting it to appear in report-only reports is wrong.

Confusing it with `frame-src` reverses the protection.

Assuming `default-src` covers framing is wrong.

Leaving X-Frame-Options with a conflicting value creates cross-browser inconsistency.

## 7. Summary

`frame-ancestors` controls which ancestors may embed a page and is the primary clickjacking defense. `'none'` forbids all framing, `'self'` allows same-origin framing, and host sources permit named partners. It must be delivered as an HTTP header and cannot be measured in report-only mode. Check the whole ancestor chain and align it with any legacy X-Frame-Options header. The next note covers Cross-Origin-Opener-Policy.

## References

- [frame-ancestors directive](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/frame-ancestors) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Content Security Policy Level 3](https://www.w3.org/TR/CSP3/) — W3C. Accessed 2026-11-26.
- [Clickjacking Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Clickjacking_Defense_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [X-Frame-Options header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/) — OWASP. Accessed 2026-11-26.
