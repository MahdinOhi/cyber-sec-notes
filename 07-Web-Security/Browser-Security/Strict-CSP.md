---
title: Strict Content Security Policy
aliases:
  - Strict CSP
  - Nonce-based Strict CSP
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

# Strict Content Security Policy

> [!info]+ Key idea
>
> A strict Content Security Policy trusts specific scripts through nonces or hashes instead of trusting whole hosts, and uses `strict-dynamic` so those scripts can create further scripts. The result resists the host allowlist bypasses that weaken traditional policies.

## 1. Introduction and Fundamentals

Traditional CSP uses host allowlists. The policy says which hosts may supply scripts. The problem is that a host is a coarse unit of trust. If any page on an allowed host has a JSONP endpoint, an open redirect, or an injectable script, an attacker can sometimes make that host deliver attacker-controlled JavaScript. Angular gadget endpoints and similar reflection points have been used in the same way. A host allowlist therefore often provides less protection than its authors expect.

Strict CSP changes the trust unit from a host to a script instance. The browser allows scripts that carry a valid nonce or match a hash. Scripts on allowed hosts are not automatically trusted. The `strict-dynamic` keyword extends this trust along a chain: a script that was approved by nonce or hash may create additional script elements, and those children are trusted without their own nonces. This matches how modern applications work, because frameworks and bundlers create script elements at runtime.

The recipe is compact. Use `script-src` with a nonce or hash and `strict-dynamic`. Do not use `'unsafe-inline'`. Include a fallback host source such as `https:` for older browsers that do not understand `strict-dynamic`. Always set `object-src 'none'` and `base-uri 'none'`. This combination was popularized by Google and is documented in their web fundamentals guidance.

> [!important]+ Strict CSP does not mean strict syntax
>
> The word strict describes the trust model, not the header format. A policy can be long and detailed yet weak if it uses `'unsafe-inline'` and broad host lists. A short policy with a nonce, `strict-dynamic`, `object-src 'none'`, and `base-uri 'none'` is strict in the meaningful sense.

Two variants exist. A nonce-based strict policy generates a fresh random value per response, as described in `[[CSP-Nonces]]`. A hash-based strict policy lists digests of approved inline scripts, as described in `[[CSP-Hashes]]`. Nonce-based policies are common in server-rendered applications; hash-based policies suit static builds.

Strict CSP is not a separate specification. It is a deployment pattern built from standard directives. The browser treats it as an ordinary policy. That makes it usable today without waiting for new features.

## 2. Technical Internals

### 2.1 How strict-dynamic Changes Trust

Normally, a script element must independently satisfy `script-src`. A dynamically created script with no nonce would be blocked under a nonce-only policy. With `strict-dynamic`, the browser tracks provenance. If a script was allowed because of a nonce or hash, any script element it creates inherits trust. The child can have a `src` pointing to any host, provided other restrictions such as `connect-src` do not interfere.

```mermaid
flowchart TD
  HEADER["Policy: script-src nonce strict-dynamic"] --> ROOT["Script with matching nonce is approved"]
  ROOT --> CREATE["Approved script calls createElement script"]
  CREATE --> CHILD["Child script inherits trust"]
  CHILD --> GRANDCHILD["Further scripts also inherit trust"]
  ROOT --> INJECT["Attacker injects a script tag directly"]
  INJECT --> BLOCK["No nonce and no trusted parent: blocked"]
```

The diagram shows the trust chain. The root script is approved by the nonce. Scripts it creates are trusted transitively. A script injected directly into the markup has no nonce and no trusted creator, so it is blocked. This distinction is the core of strict CSP.

### 2.2 Why Host Fallbacks Remain

`strict-dynamic` is ignored by browsers that do not support it. In those browsers, the policy needs a host source so that legitimate scripts still load. The conventional fallback is `https:`. This looks dangerously broad, but in a browser that understands `strict-dynamic`, host sources are ignored for scripts when a nonce or hash is present. The fallback therefore only matters for older browsers.

The practical consequence is that the effective policy differs by browser generation. Modern browsers get precise per-script trust. Older browsers get a broad HTTPS allowlist, which still blocks plain HTTP scripts and is better than no policy. Teams accept this trade-off because supporting legacy browsers with perfect precision is not possible.

### 2.3 Required Companion Directives

A strict policy always includes:

- `object-src 'none'` to block plug-in content.
- `base-uri 'none'` to prevent base tag injection that rewrites relative URLs.
- No `'unsafe-inline'` or `'unsafe-eval'` in `script-src` unless a documented exception exists.
- A reporting directive so violations are visible.

`unsafe-eval` deserves special attention. Some frameworks use `eval` internally. Adding `'unsafe-eval'` reopens string-based code execution, which weakens the policy. Prefer a framework build that avoids eval. If eval is unavoidable, confine the exception to a separate policy on the affected page rather than weakening the whole site.

### 2.4 Strict CSP and Trusted Types

Strict CSP controls which script elements execute. It does not control what already-approved code does with dangerous DOM sinks. A script with a valid nonce can still read a URL parameter and assign it to `innerHTML`, producing DOM-based XSS. Trusted Types closes that gap by restricting sinks to typed values. The combination of strict CSP and Trusted Types is examined in `[[Trusted-Types-CSP]]`.

## 3. Security Analysis

Strict CSP addresses the main bypass classes of host allowlists. A JSONP endpoint on an allowed host no longer helps, because the policy does not trust that host for scripts. An open redirect on an allowed host also stops being useful. Dangling markup attacks that inject a partial script tag fail because the completed tag has no nonce. These bypasses are described in more detail in `[[CSP-Bypass-Concepts]]`.

The mechanism also limits injected inline scripts. Without `'unsafe-inline'`, an injected `<script>` tag with no nonce is blocked. With a nonce-based policy, the attacker would need to learn the nonce for the current response. Secure generation, described in `[[CSP-Nonces]]`, makes that impractical. With a hash policy, the attacker would need injected content whose digest matches an approved digest, which requires finding a collision in a strong hash function.

`strict-dynamic` introduces its own trust consideration. If an attacker can make an approved script call `createElement` with attacker-controlled content, the created script is trusted. This is why strict CSP must be paired with safe coding inside approved scripts. Trusted Types and careful use of DOM APIs reduce this risk. The approved script is part of the trusted computing base of the page.

Prerequisites for a successful deployment include a way to add nonces at server or edge, an inventory of scripts that are created dynamically, and a reporting pipeline. Applications that rely heavily on tag managers need special handling. A tag manager loaded with a nonce can create its own scripts under `strict-dynamic`, so the pattern works, but the tag manager itself becomes a highly trusted component and must be protected accordingly.

Strict CSP has limits. It does not protect the server. It does not stop a trusted script with a vulnerability. It does not prevent data from being sent to an allowed destination if a trusted script chooses to do so. `connect-src` can restrict destinations but cannot judge intent. Defense in depth remains essential.

> [!warning]+ Test before enforcing
>
> Enabling `strict-dynamic` without first verifying that every needed script is covered will break the application. Deploy in report-only mode and review violations first. See `[[CSP-Report-Only]]`.

## 4. Practical Implementation

### 4.1 A Nonce-Based Strict Policy

The following header is a representative strict policy.

```http
Content-Security-Policy: script-src 'nonce-kR9pQ2vL7mT4xW8s' 'strict-dynamic' https:; object-src 'none'; base-uri 'none'; report-uri /csp-report
```

Purpose: trust one nonce-approved script and scripts it creates, while keeping a broad HTTPS fallback for older browsers. The nonce changes on every response. `https:` is ignored by browsers that honor `strict-dynamic`. The reporting directive sends violations to a local endpoint. Dependencies: a server that generates the nonce. Verification: load a page with one nonce-bearing script that creates a second script element; both should run. An injected script without the nonce should be blocked.

### 4.2 Implementing the Root Script in Express

```javascript
const crypto = require('crypto');
const express = require('express');
const app = express();

app.use((req, res, next) => {
  const nonce = crypto.randomBytes(16).toString('base64');
  res.setHeader('Content-Security-Policy',
    `script-src 'nonce-${nonce}' 'strict-dynamic' https:; object-src 'none'; base-uri 'none'`);
  res.locals.nonce = nonce;
  next();
});

app.get('/', (req, res) => {
  res.type('html').send(`
    <script nonce="${res.locals.nonce}">
      const s = document.createElement('script');
      s.src = '/dynamic.js';
      document.head.appendChild(s);
    </script>
  `);
});

app.listen(8000, '127.0.0.1');
```

Purpose: generate the nonce and demonstrate transitive trust. The approved inline script creates a script element pointing to `/dynamic.js`, which runs even though it has no nonce because `strict-dynamic` extends trust. Dependencies: Node.js and Express. Expected result: `/dynamic.js` executes. Verification: remove `strict-dynamic` and reload; the dynamically created script is blocked. Common error: assuming the child script inherits the nonce attribute; it does not, it inherits trust through provenance. No output is captured from a real deployment.

### 4.3 A Hash-Based Strict Policy in Django

```python
# settings.py
CSP_INLINE_DIGEST = "sha256-REPLACE_WITH_COMPUTED_DIGEST"

CONTENT_SECURITY_POLICY = {
    'DIRECTIVES': {
        'script-src': ("'sha256-" + CSP_INLINE_DIGEST + "'", "'strict-dynamic'", 'https:'),
        'object-src': ("'none'",),
        'base-uri': ("'none'",),
    }
}
```

Purpose: configure a hash-based strict policy through Django settings. The digest authorizes one inline bootstrap script; `strict-dynamic` covers the scripts it creates. Dependencies: a Django version supporting the CSP setting. Expected result: the bootstrap and its descendants run. Verification: change the bootstrap text by one character; the browser blocks it. Common error: forgetting that the digest must match the final rendered bytes.

### 4.4 Checking a Policy with CSP Evaluator

The CSP Evaluator is a public tool from Google that flags unsafe source expressions. Paste a policy from the local lab into the tool and read the findings. It identifies `'unsafe-inline'`, missing `object-src`, and broad wildcards. Treat the tool as a lint step, not a substitute for testing in the target browsers. No data from a real deployment is used.

## 5. Advanced Topics

### 5.1 Operational Deployment Across Architectures

Strict CSP fits different architectures in different ways. A server-rendered application can generate a nonce per response with minimal disruption, so nonce-based strict CSP is usually the first choice. A static single-page application served from a content delivery network cannot generate a fresh nonce, so a hash-based policy authorizes the inline bootstrap and `strict-dynamic` covers the bundle-loading code.

A microfrontend architecture, where several teams ship independent scripts into one page, needs a shared nonce bus. The host page generates the nonce and passes it to each microfrontend through a documented interface. A team that injects a script without the nonce will break its own module, so the failure is contained and visible.

An application using a tag manager should load the manager with a nonce and accept that the manager becomes part of the trusted chain. Access to the tag manager configuration should then be treated as a privileged operation with review and audit logging.

In all cases, keep the companion directives identical across pages. A strict policy on one page and a permissive one on another leaves an attacker a target of choice. Enforce the policy at a central layer where possible and verify it on every page template.

### 5.2 Monitoring and Detection

Reports from a strict policy are especially useful because any blocked script is either a legitimate script that was missed or an actual attack. Triage reports by source file and line number. A legitimate missed script appears repeatedly from many users. An injected script appears rarely and often carries an unexpected document URI or referrer.

Set an alert on reports whose blocked script originates from an unknown host. That pattern can indicate a real injection attempt. Correlate with application logs for XSS-related findings documented in `[[Browser-XSS-Defenses]]`.

### 5.3 Trade-offs and Limitations

Strict CSP reduces bypass risk but raises operational complexity. Nonce generation must be correct on every response, including error pages. Cached HTML breaks nonce matching. Hash policies break on formatting changes. `strict-dynamic` trusts anything created by an approved script, which concentrates risk in that script.

Teams sometimes respond by weakening the policy when a third-party widget breaks. A better approach is to isolate the widget in a sandboxed iframe with its own document and policy, so it does not need to be trusted by the main page. Framing controls are covered in `[[frame-ancestors]]`.

### 5.4 How Strict CSP Defeats Specific Bypass Classes

Understanding the bypass classes makes the design of strict CSP clearer. A JSONP endpoint works against a host allowlist because the attacker points a script tag at an allowed host whose response contains attacker-chosen JavaScript. Under a nonce policy that script tag has no nonce, so it is blocked. The endpoint's location is irrelevant.

An open redirect on an allowed host works similarly. The attacker uses a script tag whose source is a URL on an allowed host that redirects to an attacker host. The browser follows the redirect and executes the final response. A nonce policy ignores the redirect destination because the script tag itself lacks the nonce.

Dangling markup attacks inject a partial tag such as an unclosed quote that swallows the rest of the page until a matching quote appears in later content. If the swallowed region contains a script tag on an allowed host, the attacker can control script content. A nonce policy blocks the resulting script because it was not one the server marked.

Base tag injection rewrites all relative URLs to an attacker host. This bypass is not a script source problem, which is why `base-uri 'none'` is mandatory rather than optional. Plug-in content provided another bypass in older browsers, which is why `object-src 'none'` is mandatory.

`strict-dynamic` matters because modern applications create scripts at runtime. Without it, a nonce policy would break every framework that loads chunks dynamically. With it, the application keeps working and the attacker still cannot inject a root script. The security boundary moves to the code that runs with a valid nonce, which is why Trusted Types are recommended.

### 5.5 Worked Example: Introducing Strict CSP to a Legacy Application

A legacy application embeds dozens of inline scripts and loads several third-party libraries from public content delivery networks. Its first policy is `default-src 'self' 'unsafe-inline' https:`, which is permissive. The team wants to move to strict CSP without a risky big-bang change.

The first step is measurement. A report-only strict policy is deployed, and the reports are collected for two weeks. The reports show three groups of violations: the application's own inline scripts, which need nonces; a tag manager that creates scripts dynamically, which needs `strict-dynamic`; and one old analytics script loaded from a host that cannot be reached over HTTPS, which must be replaced.

The second step is server work. The application's template layer is changed to generate a nonce per response and add it to every inline script and style element. The header is generated from the same nonce. The old analytics script is removed and replaced with a same-origin endpoint that forwards the data.

The third step is enforcement on a single route. The enforcing header is applied to one low-traffic page while the rest of the site stays in report-only. After a day with no violations, enforcement expands to the whole site. The report-only header remains for another week as a safety net.

The final policy uses a nonce, `strict-dynamic`, `object-src 'none'`, `base-uri 'none'`, and a reporting endpoint. An attempted injection of a script tag during a later security test is blocked and reported. The team has not removed the underlying injection bug, but the exploit path is closed.

## 6. Common Mistakes and Misconceptions

Keeping `'unsafe-inline'` alongside a nonce is unnecessary and weakens the policy in browsers that do not ignore it.

Omitting `object-src 'none'` and `base-uri 'none'` leaves two well-known bypass paths open.

Assuming `strict-dynamic` trusts all scripts on the page is wrong. It trusts only scripts created by an approved script.

Using a broad host allowlist as the only script source while calling the policy strict is a naming error. The trust model is what matters.

Enforcing before monitoring breaks legitimate scripts and often leads to the policy being removed entirely.

## 7. Summary

Strict CSP replaces host trust with per-script trust through nonces or hashes and uses `strict-dynamic` to propagate trust to scripts created by approved code. It resists JSONP, open redirect, and dangling markup bypasses that defeat allowlists. A sound strict policy includes `object-src 'none'`, `base-uri 'none'`, no `'unsafe-inline'`, and a broad HTTPS fallback for legacy browsers. Combine it with Trusted Types for DOM-based XSS. The next note covers report-only mode, the safe way to introduce any policy.

## References

- [Strict CSP](https://web.dev/articles/strict-csp) — Google Web Fundamentals. Accessed 2026-11-26.
- [Content Security Policy Level 3: strict-dynamic](https://www.w3.org/TR/CSP3/) — W3C. Accessed 2026-11-26.
- [CSP Evaluator](https://csp-evaluator.withgoogle.com/) — Google. Accessed 2026-11-26.
- [Content-Security-Policy script-src](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/script-src) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Trusted Types specification](https://w3c.github.io/trusted-types/dist/spec/) — W3C. Accessed 2026-11-26.
