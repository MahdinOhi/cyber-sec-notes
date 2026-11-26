---
title: Content Security Policy Bypass Concepts
aliases:
  - CSP Bypasses
  - CSP Weaknesses
tags:
  - web-security
  - browser-security
  - content-security-policy
  - xss
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Content Security Policy Bypass Concepts

> [!info]+ Key idea
>
> Most CSP bypasses do not break the browser. They exploit trust that the policy places in a host, a scheme, or an unsafe keyword. Understanding the mechanism lets engineers write policies that close the gap rather than chase individual payloads.

## 1. Introduction and Fundamentals

A policy is only as strong as the trust it expresses. A host allowlist says that everything served by a host is acceptable as a script. If that assumption is false, the policy can be satisfied by content the site owner did not intend. This is the root idea behind nearly every CSP bypass.

This note explains the classes of weakness at a conceptual level so that engineers can recognize and remove them. It describes mechanisms and mitigations. It does not provide payloads or instructions for attacking any system. All experiments belong in an authorized local lab with pages and hosts you control.

The main classes are broad source lists, script-capable endpoints on trusted hosts, unsafe keywords, scheme allowlisting, base tag injection, dangling markup, and nonce leakage. Each is examined below with the condition that enables it and the change that removes it.

> [!warning]+ Authorized environments only
>
> Study these concepts in a local lab, a virtual machine, or an authorized test environment. Never apply the techniques to systems you do not own or have written permission to test.

## 2. Technical Internals

### 2.1 How a Bypass Satisfies a Policy

The browser does not judge intent. It evaluates a resource against a source list. If the resource matches any expression, it is allowed. A bypass arranges for attacker-influenced content to arrive from a source the policy permits. The policy then behaves exactly as written.

```mermaid
flowchart TD
  INJECT["Attacker influences content on a page"] --> SOURCE{"Where does the content come from?"}
  SOURCE -->|"Trusted host"| TRUST["Host allowlist accepts it"]
  SOURCE -->|"Inline"| INLINE["unsafe-inline accepts it"]
  SOURCE -->|"nonce"| NONCE["Matching nonce accepts it"]
  TRUST --> RUN["Content executes"]
  INLINE --> RUN
  NONCE --> RUN
  RUN --> MITIGATE["Fix by narrowing trust"]
```

The diagram shows that the browser's decision is purely mechanical. The mitigation is always to change the trust expression, not to filter a specific payload.

### 2.2 Trusted Hosts With Reflection Points

A JSONP endpoint returns JavaScript that wraps a caller-supplied callback name. If such an endpoint exists on an allowed host, an attacker may be able to place attacker-chosen script text in the response. The browser sees a script from an allowed host and runs it.

An open redirect on an allowed host has a similar effect. A script tag points to a URL on the allowed host that redirects elsewhere. Depending on browser behavior, the final response may be treated as coming from the original allowed host. This is why strict policies remove host trust for scripts entirely.

A file upload endpoint on the same origin can also be abused if it serves uploaded content with a script MIME type. The resource genuinely comes from the allowed origin. The flaw is the assumption that everything on that origin is safe.

### 2.3 Unsafe Keywords

The keyword `'unsafe-inline'` permits inline scripts and, in its style context, inline styles. With it present, an injected `<script>` element executes. The same is true for inline event handlers when attribute scripts are allowed.

The keyword `'unsafe-eval'` permits `eval`, `new Function`, and similar string execution. An attacker who can influence a string passed to these functions can execute code even without injecting a script tag.

The keyword `'strict-dynamic'`, when used correctly, is protective rather than unsafe. It becomes risky only if an approved script can be influenced to create a script with attacker-controlled content.

### 2.4 Scheme and Wildcard Sources

The expression `https:` permits scripts from any HTTPS host. In `script-src`, that is almost equivalent to no restriction. The wildcard `*` behaves similarly for network schemes. These expressions are acceptable for low-risk resource types such as images, but not for scripts.

The `data:` scheme permits inline encoded resources. In a script context, a data URL can carry executable code. The `blob:` scheme can hold script created by page code. Both should be excluded from `script-src` unless the application has a controlled reason.

### 2.5 Base Tag Injection

The `base-uri` directive controls which URLs may appear in a `<base>` element. Without a restriction, an injected `<base href="https://attacker.example/">` rewrites every relative URL on the page. Scripts, images, and form actions may then resolve to the attacker host. This bypass does not depend on `script-src` at all, which is why `base-uri 'none'` is mandatory.

### 2.6 Dangling Markup

Dangling markup attacks inject an incomplete tag, such as an unclosed attribute quote. The browser consumes subsequent markup until it finds a closing quote, swallowing legitimate content in between. If the swallowed region contains a script tag from an allowed host, the attacker can manipulate surrounding content to change behavior. A narrow script source list and a nonce remove the value of this technique.

### 2.7 Nonce Leakage

A nonce authorizes a specific element. If an attacker can read it, they can place it on their own script tag. Browsers hide nonce attributes from CSS attribute selectors for this reason. Allowing `'unsafe-inline'` in `style-src` reopens the channel, because injected style rules can probe attribute values. Nonces must also be fresh per response; a reused nonce becomes public knowledge after one observation.

## 3. Security Analysis

Each bypass class has a prerequisite. Reflection points require a host in the allowlist with a script-capable endpoint. Unsafe keywords require the policy author to include them. Scheme bypasses require a broad expression in a sensitive directive. Base tag injection requires a missing `base-uri` rule and a markup injection point. Nonce leakage requires either a style injection channel or a predictable nonce.

Removing the prerequisite is the defense. Replace host allowlists with nonces or hashes. Remove `'unsafe-inline'` and `'unsafe-eval'`. Replace scheme expressions with specific hosts. Set `base-uri 'none'` and `object-src 'none'`. Generate nonces with a secure random source per response.

The impact of a successful bypass is the same as ordinary XSS: the injected code runs with the page's authority. It can read the document, call application endpoints with the user's cookies, and send data out. CSP is designed to prevent that execution, so a bypass is a direct failure of the control.

Detection relies on reporting and on validation tooling. A report whose blocked URI is unexpected may show a probe. The CSP Evaluator flags unsafe expressions before deployment. Review policies after every release that adds a third-party script, because new integrations are the most common source of widening.

Strict CSP, described in `[[Strict-CSP]]`, addresses these classes together. Trusted Types, described in `[[Trusted-Types-CSP]]`, covers DOM injections that a script policy cannot see. Neither replaces secure coding.

## 4. Practical Implementation

### 4.1 Contrasting Weak and Strong Policies

A weak policy might be:

```http
Content-Security-Policy: default-src 'self'; script-src 'self' https: 'unsafe-inline'; object-src 'none'
```

It trusts every HTTPS host for scripts and permits inline scripts. The `default-src` looks reassuring but does not help for scripts because `script-src` overrides it.

A strong policy removes those expressions:

```http
Content-Security-Policy: script-src 'nonce-RANDOMVALUE' 'strict-dynamic' https:; object-src 'none'; base-uri 'none'; report-uri /csp-report
```

Purpose: show the direction of the change. The strong policy trusts one script instance and its descendants, blocks plug-ins, and blocks base tags. Dependencies: server-side nonce generation. Verification: attempt to add a script tag without a nonce in a local lab and confirm it is blocked.

### 4.2 A Local Base Tag Injection Demonstration

```html
<!-- Vulnerable local page: no base-uri restriction -->
<!doctype html>
<html>
<head><title>Base lab</title></head>
<body>
  <base href="http://attacker.local/">
  <script src="app.js"></script>
</body>
</html>
```

Vulnerable version: the injected base tag redirects the relative script URL. Secure version: add `base-uri 'none'` to the header and confirm the injected base tag is ignored while the script loads from the same origin. Dependencies: a local server and a local hostname mapping for `attacker.local`. Expected result: with the restriction, the console reports a `base-uri` violation. No external system is contacted. This is an authorized lab demonstration only.

### 4.3 Checking a Policy with CSP Evaluator

Paste a candidate policy into the public CSP Evaluator tool and read its findings. It flags `'unsafe-inline'`, missing `object-src`, and broad wildcards. Use it as a lint step before enabling a header. Do not paste proprietary URLs into a public tool; use a redacted copy. Verification: compare the findings with the intended policy design.

### 4.4 Verifying Nonce Freshness

```bash
for i in 1 2 3; do curl -sS -D - -o /dev/null http://127.0.0.1:8000/ | Select-String 'nonce-'; done
```

Purpose: confirm that a nonce changes across responses. Dependencies: PowerShell and curl. Expected output: three different nonce values. Verification: identical values mean caching or a weak generator. Common error: reading a cached browser response rather than a fresh request. No output is captured from a real deployment.

## 5. Advanced Topics

### 5.1 Reflection Risk Assessment

Inventory every endpoint on an allowed host that reflects input into a response with a JavaScript content type. JSONP endpoints are the classic case, but file upload endpoints, error pages, and template debuggers can also serve script. If any exists, remove that host from the script allowlist. A nonce-based policy avoids the question entirely.

### 5.2 Redirect Chains in Trusted Origins

An open redirect on a trusted host is dangerous because the initial URL satisfies the allowlist. Modern browsers have tightened behavior around redirects in script requests, but relying on that is fragile. Prefer a policy that does not trust hosts for scripts. If a redirect is necessary for application reasons, validate the destination server-side and restrict it to a fixed set.

### 5.3 Style Injection and Nonce Protection

Style injection can be used to probe page content through attribute selectors. Browsers hide nonce attributes from CSS selectors specifically to block this channel. Keeping `style-src` free of `'unsafe-inline'` preserves the protection. If an application needs inline styles, give them their own nonces rather than a blanket keyword.

### 5.4 Plug-in and Object Content

Plug-in content is a separate execution environment outside the script policy. `object-src 'none'` removes it. If a legacy application requires a plug-in, isolate it on a separate origin with its own restrictive policy and treat it as a distinct trust zone.

### 5.5 Browser Compatibility Considerations

Some bypasses work only in older browsers. A policy should be tested in every browser the organization supports. Unknown directives are ignored, so a modern control may not be present in an old browser. Layer a same-origin fallback under nonce or hash sources so that older browsers still receive some restriction.

### 5.6 Detection Through Reporting

A policy that blocks an attempted bypass generates a report. Alert on blocked URIs on hosts that are not part of the asset inventory, on `inline` sources on pages that should not use them, and on bursts from a single client. Reporting is described in `[[CSP-Reporting]]`.

### 5.7 Operational Checklist

Review policies against a short checklist. Is `default-src` restrictive? Is `object-src 'none'` present? Is `base-uri 'none'` present? Does `script-src` contain `'unsafe-inline'` or `'unsafe-eval'`? Are host sources limited to hosts without reflection points? Are nonces fresh and secret per response? Is reporting configured? Each question maps to one of the classes in this note.

### 5.8 Worked Example: Tightening a Policy

An application has `script-src 'self' https://cdn.example.com`. The CDN hosts a legacy JSONP endpoint. The team moves to a nonce-based policy with `strict-dynamic`, removes the CDN from the script allowlist, and self-hosts the library. A report-only period confirms no legitimate script breaks. The new policy closes the reflection path without needing to change the CDN. This demonstrates that changing the trust expression is simpler and more durable than filtering payloads.

### 5.9 Detailed Walkthrough of a Reflection Point

To understand why a host allowlist can fail, consider a hypothetical application that allows scripts from `https://cdn.example.com`. The CDN team runs a legacy service that takes a parameter named `callback` and returns JavaScript that calls the named function with a data object. This pattern was common before CORS existed. The service is still reachable because a deprecated product depends on it.

From the browser's perspective, a script element pointing at that service is a script from an allowed host. The policy is satisfied. The browser does not know that the response body is influenced by a URL parameter. If the callback parameter can contain arbitrary JavaScript tokens, the response becomes a script chosen by whoever supplied the URL. The site owner's policy has been satisfied by content the site owner did not write.

The defensive analysis is straightforward. The assumption "everything on this host is safe script" is false. The fix is not to filter the callback parameter, because that service is owned by another team and may be used by other clients. The fix is to stop trusting the host for scripts. A nonce-based policy authorizes only the specific script elements the application marks. The legacy service is no longer reachable as a script, regardless of what it returns.

This example generalizes. Any endpoint that reflects input into a JavaScript response, any file upload served with a script MIME type, and any page on the host with an injectable script can play the same role. Removing host trust removes the entire class at once.

### 5.10 Detailed Walkthrough of Base Tag Injection

A second example makes the `base-uri` directive concrete. A page uses relative URLs for its scripts, styles, and images, such as `/app.js`. An attacker finds a way to insert markup into a comment field, specifically `<base href="https://attacker.example/">`. The browser applies the base URL to all relative references. The script `/app.js` now resolves to `https://attacker.example/app.js`.

A policy with `default-src 'self'` and `script-src 'self'` does not stop this in every case. The browser checks the resolved URL, and the resolved URL is on a different host, so a well-formed policy may actually block it. The danger appears when the policy is weaker, when the attacker uses a host that is allowed, or when only some resource types are restricted. The base tag also affects form actions and links, which may not be covered by fetch directives.

The reliable control is `base-uri 'none'`, which rejects any injected base tag. Because this directive does not fall back to `default-src`, it must be written explicitly. Teams that test only `script-src` often miss it.

### 5.11 Why Payload Filtering Fails as a Strategy

A common reaction to a bypass is to filter the specific input that produced it. That approach is fragile. The injection point may be reachable through another parameter, another encoding, or another browser behavior. The set of possible script-capable endpoints on a trusted host changes as other teams deploy services.

Policy design that removes the underlying trust assumption is stable. It does not matter how the attacker shapes the URL if the browser refuses to run any script without a nonce. This is the reason strict CSP is recommended over iteratively patching host lists.

### 5.12 Review Checklist for Bypass Resistance

A review that focuses on bypass resistance asks a short set of questions. Does the policy rely on host trust for scripts? If so, list every reflection point on those hosts. Does `script-src` contain `'unsafe-inline'` or `'unsafe-eval'`? Are `object-src 'none'` and `base-uri 'none'` present? Are nonces fresh and unpredictable per response? Can style injection expose a nonce? Is `frame-ancestors` set to the intended value? Is reporting configured and monitored? Each question maps to one of the classes in this note. A 'no' answer is a finding that needs a written justification.

### 5.13 Why Layering Matters

No single control removes every bypass. A nonce policy can be undermined by an approved script that writes to a dangerous DOM sink. Trusted Types can block that sink but cannot stop an injected script tag. `base-uri 'none'` blocks base injection but not an inline handler. Output encoding fixes the injection point but a missed location remains. Layered defenses mean an attacker must defeat several independent controls. This is the principle behind the browser defense set described in `[[Browser-XSS-Defenses]]`.

## 6. Common Mistakes and Misconceptions

Believing a long policy is strong is wrong. Length is not strength; the source expressions are.

Assuming a trusted host is safe because it belongs to the organization ignores reflection points and uploads.

Treating CSP as a payload filter misses the point. The policy grants or denies sources.

Subtracting a single payload from a bypass does not fix the class. Narrow the trust expression instead.

Ignoring `base-uri` leaves a bypass outside `script-src` entirely.

## 7. Summary

CSP bypasses exploit trust that the policy grants, not flaws in the browser. Host allowlists with reflection points, unsafe keywords, broad schemes, missing base restrictions, dangling markup, and nonce leakage are the main classes. Each is removed by narrowing the trust expression: nonces or hashes instead of hosts, no unsafe keywords, `object-src 'none'`, and `base-uri 'none'`. Strict CSP and Trusted Types provide structural defenses. The next note catalogs common misconfigurations that create these weaknesses.

## References

- [Content Security Policy Level 3](https://www.w3.org/TR/CSP3/) — W3C. Accessed 2026-11-26.
- [CSP Evaluator](https://csp-evaluator.withgoogle.com/) — Google. Accessed 2026-11-26.
- [Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Strict CSP](https://web.dev/articles/strict-csp) — Google Web Fundamentals. Accessed 2026-11-26.
- [CSP script-src](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/script-src) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Dangling markup injection](https://portswigger.net/web-security/cross-site-scripting/dangling-markup) — PortSwigger. Accessed 2026-11-26.
