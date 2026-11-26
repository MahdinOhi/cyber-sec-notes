---
title: Content Security Policy Misconfigurations
aliases:
  - CSP Misconfigurations
  - CSP Mistakes
tags:
  - web-security
  - browser-security
  - content-security-policy
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Content Security Policy Misconfigurations

> [!info]+ Key idea
>
> Most failed CSP deployments are configuration mistakes, not browser bugs. Missing directives, unsafe keywords, broad source lists, and incorrect delivery turn a policy that looks protective into one that provides little defense.

## 1. Introduction and Fundamentals

A policy can be syntactically valid and still weak. This is what makes misconfiguration dangerous: automated checks may pass, a header may be present, and a scanner may report success, while the effective protection is minimal. The gap between appearance and reality is the subject of this note.

Misconfigurations fall into three groups. The first is omission: a directive needed for protection is absent. The second is over-permission: a directive is present but its source list is too broad. The third is delivery error: the policy is sent in a form or at a time that limits its effect.

The consequence of a misconfiguration is usually silent. The page works, which reinforces the belief that the policy is correct. Only a targeted test or a careful review reveals the weakness. This is why policy review belongs in the secure development lifecycle and why report-only monitoring matters.

> [!note]+ A valid header is not a strong header
>
> Valid syntax means the browser can parse the policy. It says nothing about whether the policy blocks an injected script. Evaluate the source expressions, not just the presence of the header.

## 2. Technical Internals

### 2.1 Omission Errors

The most common omission is `default-src`. Without it, every fetch directive that is not explicitly written is unrestricted. A policy containing only `script-src` leaves styles, images, fonts, media, connections, and workers unconstrained.

The second common omission is `base-uri`. This directive does not fall back to `default-src`, so its absence permits any base tag. The third is `object-src`, which does fall back to `default-src`; teams that set a broad `default-src` may unintentionally allow plug-in content. The fourth is `frame-ancestors`, which does not fall back and must be written explicitly for clickjacking protection.

The fifth omission is reporting. A policy with no reporting directive gives no feedback when it blocks a legitimate resource. Teams then discover problems only from user complaints.

### 2.2 Over-Permission Errors

Over-permission usually comes from a source expression that is broader than intended.

| Misconfiguration | Effect | Corrective action |
|---|---|---|
| `'unsafe-inline'` in `script-src` | Inline scripts and handlers run | Use a nonce or hash |
| `'unsafe-eval'` in `script-src` | String execution is allowed | Avoid eval-based builds |
| `*` in `script-src` | Any network host may supply scripts | Name specific hosts or use nonces |
| `https:` in `script-src` | Any HTTPS host may supply scripts | Narrow to specific hosts |
| `data:` in `script-src` | Encoded inline scripts run | Remove the expression |
| Host with JSONP endpoint | Reflection point can deliver script | Remove the host or use nonces |
| `style-src 'unsafe-inline'` with nonces | Style-based nonce leakage possible | Give styles their own nonces |
| Missing `object-src 'none'` | Plug-in content remains available | Add the directive |

A subtle over-permission is a nonce that is reused or predictable. The syntax is correct but the security property is absent. Freshness and randomness are part of the configuration, not an implementation detail.

### 2.3 Delivery Errors

Delivery mistakes were examined in `[[CSP-Delivery]]` and include using a meta element for `frame-ancestors`, placing the meta element late in the document, and allowing a proxy to strip the header. Another delivery error is sending a report-only header when enforcement was intended. The two headers differ by one word, and a typo silently disables protection.

Multiple policies are another delivery issue. Two policies intersect, so a broad one does not loosen a strict one, but a strict one can break resources allowed by the broad one. Teams sometimes add a policy at the edge that contradicts the application policy. The result is functional breakage, followed by pressure to weaken the application policy.

### 2.4 How Misconfigurations Are Introduced

```mermaid
flowchart TD
  START["New third-party script needed"] --> QUICK["Add a broad source expression"]
  QUICK --> WORKS["Page works"]
  WORKS --> FORGET["Broad expression stays"]
  FORGET --> REVIEW["Review finds weak source"]
  REVIEW --> FIX["Replace with nonce or narrow host"]
```

The diagram shows the typical path. A short-term fix to unblock a feature becomes permanent. A periodic review catches it. Without the review, the policy slowly loosens over time.

## 3. Security Analysis

A misconfiguration defeats the security goal of CSP, which is to make XSS harder to exploit. An injected script under `'unsafe-inline'` runs exactly as it would with no policy. A host allowlist with a reflection point can be satisfied by attacker-influenced content. A missing `base-uri` permits a base tag attack that can redirect relative resources.

The prerequisites for exploitation vary. Some weaknesses, such as `'unsafe-inline'`, require only an injection point. Others, such as a JSONP endpoint on an allowed host, require a reachable reflection service. Broad schemes require the attacker to host content on any allowed scheme. All of them are easier to find than a browser vulnerability.

Detection starts with policy review. Read each directive and ask what it permits, not what it was intended to permit. Use a policy evaluator to flag known-bad expressions. Then test in a local lab by injecting a harmless marker script and confirming it is blocked.

Mitigation is to rewrite the policy around precise trust. Start with a restrictive `default-src`. Add `object-src 'none'` and `base-uri 'none'`. Use nonces or hashes for scripts. Set `frame-ancestors` explicitly. Add reporting. Verify with report-only mode before enforcing. These steps are developed in `[[Strict-CSP]]` and `[[CSP-Report-Only]]`.

The limitations of misconfiguration review are worth noting. A policy can be correct at review time and wrong after a deployment adds a script. Continuous validation in the build pipeline is necessary. Reporting provides the production-side check.

## 4. Practical Implementation

### 4.1 Reviewing a Weak Policy

Consider this header:

```http
Content-Security-Policy: script-src 'self' 'unsafe-inline' https:; style-src 'self'; img-src *
```

Problems: there is no `default-src`; `script-src` permits inline code and any HTTPS host; `object-src` and `base-uri` are absent; `img-src *` is broad but may be acceptable; `frame-ancestors` is absent; and there is no reporting.

A corrected version follows:

```http
Content-Security-Policy: default-src 'self'; script-src 'nonce-RANDOM' 'strict-dynamic' https:; style-src 'self'; img-src 'self' data:; object-src 'none'; base-uri 'none'; frame-ancestors 'none'; report-uri /csp-report
```

Purpose: contrast a typical weak policy with a sound one. The corrected version uses a nonce, blocks plug-ins and base tags, restricts framing, and enables reporting. Verification: inject a marker script in a local page and confirm it is blocked under the corrected policy. No external system is involved.

### 4.2 Detecting a Late Meta Element

A page that places the policy after a script is unprotected for that script.

```html
<script src="/app.js"></script>
<meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self'">
```

Secure alternative: deliver the policy through the HTTP header, or move the meta element to the first element in head. Verification: add a script from a disallowed host before the meta element and confirm it runs in the vulnerable version but is blocked with the header.

### 4.3 A Build-Time Policy Linter

```python
WEAK = ["'unsafe-inline'", "'unsafe-eval'", 'https:', '*']

def lint(policy: str) -> list[str]:
    findings = []
    for directive in policy.split(';'):
        parts = directive.strip().split()
        if not parts:
            continue
        name = parts[0]
        for token in WEAK:
            if token in parts[1:] and name in ('script-src', 'default-src'):
                findings.append(f'{name} contains weak source {token}')
    if 'default-src' not in policy:
        findings.append('default-src is missing')
    if "object-src 'none'" not in policy:
        findings.append('object-src none is missing')
    if "base-uri 'none'" not in policy:
        findings.append('base-uri none is missing')
    return findings
```

Purpose: flag common misconfigurations before deployment. `WEAK` lists expressions that are unsafe in a script context. The function splits the policy into directives and checks their tokens. It also checks for required directives. Dependencies: Python 3. Expected output: a list of findings for a weak policy. Verification: pass the weak header from 4.1 and confirm findings appear. Common error: treating this simple linter as complete; use a full evaluator as well.

### 4.4 Verifying the Final Header

```bash
curl -sS -D - -o /dev/null http://127.0.0.1:8000/ | Select-String -Pattern 'Content-Security'
```

Purpose: confirm the exact headers the browser receives. Dependencies: PowerShell and curl. Expected output: the enforcing header, not the report-only header. Verification: confirm the header name is `Content-Security-Policy` and that no proxy altered it. Common error: checking application source rather than the delivered response.

## 5. Advanced Topics

### 5.1 Misconfigurations by Architecture

A server-rendered application often accumulates inline scripts over years. The team adds `'unsafe-inline'` to accommodate them, creating a permanent weakness. The remedy is an inventory of inline scripts and a migration to nonces.

A single-page application commonly uses a broad `connect-src` to reach several APIs. That is usually acceptable because connections do not execute code, but it can permit data exfiltration. Narrow `connect-src` to known API hosts.

A static site served from object storage often relies on a meta element. That works for fetch directives but silently loses framing and reporting. Move header configuration to the edge.

A microservice architecture may have several layers adding headers. Verify the final header from outside all layers and ensure exactly one policy is emitted.

### 5.2 Detecting Misconfiguration Through Reports

A high volume of violations naming `script-src` after a release indicates a new resource that the policy does not cover. Investigate whether it is legitimate. A steady stream of `inline` violations on a page that should have no inline script may be an attack attempt. Reporting is described in `[[CSP-Reporting]]`.

### 5.3 Review Checklist

Review each policy against a fixed list. Is `default-src` present and restrictive? Are `object-src 'none'` and `base-uri 'none'` present? Does `script-src` avoid unsafe keywords and broad sources? Are nonces fresh per response? Is `frame-ancestors` set to the intended value? Is reporting configured? Is the header delivered, not a meta element? Is there exactly one enforcing policy?

### 5.4 Worked Example: A Policy That Slowly Weakened

A team started with `default-src 'self'; script-src 'self'`. A marketing integration required a script from a third-party host, so the host was added. A later integration needed another host. Then a legacy widget used an inline handler, so `'unsafe-inline'` was added. Each change was small and locally justified. After two years the policy permitted inline scripts and several external hosts.

A security review used the evaluator and found the weak expressions. The team inventoried each external script and replaced the hosts with a nonce-based policy using `strict-dynamic`. The legacy widget was isolated in a sandboxed iframe. The final policy was deployed in report-only mode, validated for two weeks, and enforced. The lesson is that policies need periodic review because incremental changes accumulate.

### 5.5 Common Remediation Patterns

When a policy is too weak, the fastest safe path is to write the desired policy from the baseline rather than editing the weak one. Start with the minimal sound policy, then add only the exceptions that reports justify. This avoids carrying forward forgotten exceptions.

When a policy is too strict and breaks functionality, do not add broad expressions. Identify the specific blocked resource and add the narrowest possible exception, or change the application to avoid the resource.

### 5.6 Relationship to Other Controls

A correctly configured CSP still does not replace output encoding, safe DOM APIs, or server-side authorization. It is one layer among browser defenses described in `[[Browser-XSS-Defenses]]`. Treat its configuration with the same care as any security control.

### 5.7 Detailed Catalogue of Subtle Mistakes

Beyond the obvious errors, several subtle mistakes deserve attention.

A directive written twice in one policy is an error. Browsers typically apply the first occurrence and ignore the second. A team that adds a second `script-src` hoping to widen it may see no effect, or may see the opposite of what it expects. Linters catch duplicates.

A source written without single quotes around a keyword is treated as a hostname. `script-src self` refers to a host literally named "self," not the document origin. The policy then behaves unexpectedly. This mistake is easy to miss because the header still looks reasonable.

A trailing semicolon is harmless, but a missing semicolon between directives merges them into one directive with a combined source list. `script-src 'self' object-src 'none'` is parsed as a `script-src` whose sources include the literal tokens `object-src` and `'none'`. The object restriction never applies.

Host sources with paths are misleading. Most fetch directives ignore the path, so `script-src https://cdn.example.com/js/allowed.js` still trusts the entire host. Teams sometimes believe they have restricted a path when they have not.

A policy that lists `'self'` for `frame-src` while using `frame-ancestors 'none'` is not contradictory. The first controls what the page embeds, the second controls who embeds the page. Both are needed for a complete framing posture.

Adding `upgrade-insecure-requests` does not remove the need to fix HTTP references. It rewrites subresource URLs, but a server that cannot serve HTTPS will fail. It also does not affect top-level navigation.

### 5.8 Validation Strategy

Validation has three layers. First, a build-time linter checks syntax and flags known-weak expressions. Second, report-only deployment measures real impact. Third, an enforcing test injects harmless marker content into a local copy of the page and confirms it is blocked. A policy that passes all three is ready.

Automate the first layer. A Python or Node script that parses the policy and asserts the presence of required directives is small and reliable. The second layer requires production traffic and patience. The third layer belongs in a lab or staging environment and must never target a system without permission.

### 5.9 Governance

Assign ownership of the policy to a named team. Record every change with its justification. Require review when a change widens a source list. Review the policy quarterly against the checklist. Governance prevents the slow weakening described earlier and makes it clear who is responsible when a policy breaks a feature.

### 5.10 Common Remediation Patterns in Detail

When a policy is too weak, rewrite it from the baseline rather than editing the weak one. Start with `default-src 'self'; object-src 'none'; base-uri 'none'`. Add exceptions only when a report justifies them. This avoids carrying forward forgotten exceptions that accumulated over years.

When a policy is too strict, identify the specific blocked resource. Add the narrowest exception, such as one hostname in one directive. If the resource is a third-party script with a reflection point, self-host it rather than trusting its origin. If it is an inline script, give it a nonce rather than adding `'unsafe-inline'`.

When delivery is the problem, move the policy to the HTTP header and verify from outside the estate. When duplication is the problem, consolidate to one header at one layer.

Each remediation should have a test that fails before the change and passes after. Store the test in the build pipeline so the policy cannot silently regress.

### 5.11 Measuring Policy Strength

A useful way to measure a policy is to ask what an injected script would need to succeed. Under a strong policy it needs a nonce from the current response, a hash collision, or code execution inside an approved script. Under a weak policy it needs only an injection point. Framing the question this way makes the effect of each directive concrete. A team that can answer it for every directive has understood its policy.

### 5.12 Final Validation Sequence

Before marking a policy as reviewed, perform five checks. Confirm the header name is the enforcing one. Confirm `default-src` is restrictive. Confirm `object-src 'none'` and `base-uri 'none'` are present. Confirm no unsafe keyword appears in a script source. Confirm reporting delivers a synthetic violation. A policy that fails any check is not ready, regardless of how long it is.

### 5.13 A Worked Audit

Take a policy from a running application and annotate it directive by directive. Mark each directive as protective, neutral, or weak. A directive is protective when it restricts a resource type that the application uses or could be injected. It is neutral when it restricts something harmless. It is weak when its source list permits broad or unsafe sources. Sum the findings. A policy with more weak than protective directives needs a rewrite, not an edit.

Repeat the audit after each release for one quarter. The changing results show whether the team is drifting toward looser policies. Store the audits in version control alongside the policy so the history is available during review.

## 6. Common Mistakes and Misconceptions

Checking only that a header exists is insufficient. Read the source expressions.

Assuming a meta element is equivalent to a header creates silent gaps.

Adding a broad expression as a temporary fix makes it permanent unless a review removes it.

Forgetting that `base-uri` and `frame-ancestors` do not fall back to `default-src` leaves those protections absent.

Using report-only mode in production and calling it enforcement is a configuration error.

## 7. Summary

CSP misconfigurations are omission, over-permission, and delivery errors. Missing `default-src`, `base-uri`, `object-src`, and `frame-ancestors` leave gaps. Unsafe keywords and broad sources defeat script protection. Meta elements and report-only headers can silently limit effect. Review source expressions, lint policies in the build, verify delivered headers, and monitor reports. The next note covers Trusted Types, which address DOM-based injections that script allowlisting cannot see.

## References

- [Content Security Policy Level 3](https://www.w3.org/TR/CSP3/) — W3C. Accessed 2026-11-26.
- [CSP Evaluator](https://csp-evaluator.withgoogle.com/) — Google. Accessed 2026-11-26.
- [Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Content-Security-Policy header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Strict CSP](https://web.dev/articles/strict-csp) — Google Web Fundamentals. Accessed 2026-11-26.
