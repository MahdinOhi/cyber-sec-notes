---
title: Cross-Origin Opener Policy
aliases:
  - COOP
  - Cross-Origin-Opener-Policy header
tags:
  - web-security
  - browser-security
  - http-headers
  - isolation
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Cross-Origin Opener Policy

> [!info]+ Key idea
>
> Cross-Origin-Opener-Policy lets a document cut its browsing context group away from cross-origin documents. It prevents other sites from keeping a `window.opener` handle to the page and is one half of cross-origin isolation.

## 1. Introduction and Fundamentals

When a page opens another with `window.open`, the new page receives a reference to the opener in `window.opener`. If the two pages are cross-origin, that reference is limited but still dangerous. The opened page can change `window.opener.location` and navigate the original page to a phishing site. This is a classic tabnabbing technique, covered in `[[Tabnabbing]]`.

Browsers group related documents into a browsing context group (a set of windows that can reference each other). Cross-Origin-Opener-Policy, abbreviated COOP, controls whether a document can remain in the same group as cross-origin documents it opens or that open it. A strict value causes the browser to sever those references by placing the document in a new group.

COOP also matters for a different reason. Certain processor-level attacks, such as Spectre, rely on a page sharing an address space with other origins. Cross-origin isolation requires two headers: COOP set to `same-origin` and Cross-Origin-Embedder-Policy set to a restrictive value. Together they enable powerful features such as SharedArrayBuffer while reducing cross-origin data leakage. The companion header is described in `[[Cross-Origin-Embedder-Policy]]`.

Three values exist. `unsafe-none` is the default and keeps documents in shared groups. `same-origin` keeps only same-origin documents in the group and blocks cross-origin openers and openees. `same-origin-allow-popups` keeps same-origin documents together and allows the page to retain a reference to popups it opens, but severs references from popups back to the opener.

> [!important]+ COOP is not a CSP directive
>
> It is a standalone response header. It does not decide which scripts run. It decides which documents can hold references to each other.

## 2. Technical Internals

### 2.1 Header Syntax

```http
Cross-Origin-Opener-Policy: same-origin
```

Purpose: isolate the document from cross-origin openers and openees. A page opened from another origin gets no usable `window.opener`. The opening page loses the ability to script the new window.

```http
Cross-Origin-Opener-Policy: same-origin-allow-popups
```

Purpose: isolate from cross-origin openers while allowing the page to keep a reference to popups it opens. This is useful for OAuth popup flows that rely on `window.opener` to deliver a result.

### 2.2 Browsing Context Groups

```mermaid
flowchart TD
  A["Site A opens Site B"] --> POLICY{"COOP on B"}
  POLICY -->|"unsafe-none"| SHARE["Same group and opener reference exists"]
  POLICY -->|"same-origin"| NEWGROUP["New group and opener reference severed"]
  POLICY -->|"same-origin-allow-popups"| PARTIAL["Opener from popup severed and popup reference kept"]
```

The diagram shows the effect of each value on the relationship between two documents.

### 2.3 Cross-Origin Isolation

A page is cross-origin isolated when `self.crossOriginIsolated` is true. That requires COOP `same-origin` and COEP `require-corp` or `credentialless`, delivered with appropriate headers and served in a secure context. Isolation enables `SharedArrayBuffer`, high-resolution timers, and other features. It also reduces some cross-origin data leakage channels described in `[[Cross-Origin-Data-Leakage]]`.

```javascript
console.log(self.crossOriginIsolated);
```

Purpose: check whether the page is isolated. Dependencies: both headers and HTTPS. Expected output: `true` when correctly configured. Verification: remove one header and confirm the value becomes false.

### 2.4 Verification Header

The `Cross-Origin-Opener-Policy-Report-Only` header allows monitoring without enforcement. Reports describe would-be violations through the reporting pipeline described in `[[CSP-Reporting]]`.

## 3. Security Analysis

COOP addresses tabnabbing by severing the opener reference across origins. An attacker page that opens the target can no longer navigate it. The prerequisite for the attack is that the target is opened by a cross-origin page, which happens through links with `target="_blank"` and `window.open`.

COOP also reduces cross-origin data leakage. When documents share a group, they can sometimes observe each other's timing and memory behavior. Separating groups raises the cost of those attacks. Combined with COEP, it enables isolation.

The prerequisite for a strict value is that the application does not depend on cross-origin opener relationships. OAuth flows that use popups and call `window.opener.postMessage` may break under `same-origin`; use `same-origin-allow-popups` for the page that opens the popup, and consider a top-level redirect flow instead.

COOP does not protect against ordinary cross-site scripting, does not restrict resource loading, and does not replace postMessage origin validation described in `[[PostMessage-Vulnerabilities]]`. It is a document-group control.

Detection includes checking the header and testing a cross-origin popup in a local lab. A browser console message indicates when an opener was severed.

## 4. Practical Implementation

### 4.1 Express Configuration

```javascript
const express = require('express');
const helmet = require('helmet');
const app = express();

app.use(helmet.crossOriginOpenerPolicy({ policy: 'same-origin' }));

app.listen(3000, '127.0.0.1');
```

Purpose: set COOP through helmet. Dependencies: Express and helmet. Expected result: the header appears on responses. Verification: inspect with curl. Common error: choosing `same-origin` while the application uses cross-origin OAuth popups.

### 4.2 Nginx Configuration

```nginx
server {
    listen 443 ssl;
    server_name app.example.test;

    add_header Cross-Origin-Opener-Policy "same-origin" always;
}
```

Purpose: apply COOP at the server layer. Dependencies: Nginx. Verification: inspect headers. Common error: setting it on HTTP only; isolation requires a secure context.

### 4.3 Testing the Opener Relationship

Create a page at `origin-a.lab.test` that opens `origin-b.lab.test` with `window.open`. In the opened page, read `window.opener`. With COOP `same-origin` on the opened page, the reference is null. With `unsafe-none`, it exists. All hosts are local lab names. No external service is contacted.

### 4.4 Checking Isolation State

Use a local page with both COOP and COEP headers and log `self.crossOriginIsolated`. Confirm the value is true. Then remove COEP and observe it becomes false. This confirms that both headers are required.

## 5. Advanced Topics

### 5.1 Choosing a Value

Use `same-origin` for applications that do not need cross-origin opener relationships and want isolation. Use `same-origin-allow-popups` for applications that open popups and need to communicate with them. Keep `unsafe-none` only when a legacy integration requires cross-origin opener access, and document the reason.

### 5.2 Deployment by Architecture

A static application can set the header at the host or edge. A single-page application that uses popups for OAuth should test the flow under `same-origin-allow-popups`. A microfrontend architecture should apply the header at a central gateway so all documents have a consistent policy.

### 5.3 Detection and Monitoring

Use the report-only variant during migration. Once enforcing, monitor for broken popup flows and for `crossOriginIsolated` being false when it should be true. Add a build check for the header.

### 5.4 Worked Example: Fixing a Tabnabbing Path

An application opens a partner page with `target="_blank"` and no `rel` attribute. The partner page can change the opener's location. The team sets COOP `same-origin` on their own pages, which severs cross-origin opener relationships, and adds `rel="noopener"` to the link as an additional control. A local test confirms the opened page cannot navigate the opener. The partner page is not modified.

### 5.5 Limitations

COOP does not apply to same-origin documents. It does not block resource loading, which is COEP's role. Support varies, so it should be layered with link attributes and postMessage validation.

### 5.6 Detailed Browsing Context Explanation

A browsing context group is a set of documents that can hold references to one another. A top-level page and the popups it opens normally belong to the same group. Even when origins differ, each can hold a limited `window.opener` reference to the other. That reference is enough for an opened page to navigate the opener, which is the basis of reverse tabnabbing.

COOP changes group membership. With `same-origin`, a document that would join a group containing cross-origin documents is instead placed in a new group. The opener reference is severed. With `same-origin-allow-popups`, the document keeps references to popups it opens but popups cannot reference back. This asymmetry is useful for authorization flows that deliver results through `postMessage` from a popup to its opener.

### 5.7 Detailed Testing Matrix

Create a page at `origin-a.lab.test` that opens a page at `origin-b.lab.test` with `window.open`. In the opened page, log `window.opener` and whether it is null. Test three configurations: `unsafe-none`, `same-origin`, and `same-origin-allow-popups`. With the first the opener exists. With the second it is null. With the third, a page opened by the target retains its opener from the target's perspective but the opened page cannot reference back. All hosts are local lab names. No external system is contacted.

Also test `self.crossOriginIsolated` with and without the companion COEP header. This confirms that both are needed.

### 5.8 Deployment by Architecture

A static application can set COOP at the host or edge. A single-page application that uses OAuth popups should choose `same-origin-allow-popups` and test the login flow end to end. A microfrontend architecture should set the header at the gateway so all documents have the same policy. An application that needs SharedArrayBuffer must set both COOP and COEP and verify isolation in a browser smoke test.

### 5.9 Worked Example of a Broken Login

An application sets COOP `same-origin`. Its OAuth flow opens a popup that calls `window.opener.postMessage` with an authorization code. Under the strict value the popup has no opener reference, so the message fails and login hangs. The team changes the header to `same-origin-allow-popups` on the page that opens the popup, which keeps the forward reference. They also add origin validation in the message handler as described in `[[PostMessage-Vulnerabilities]]`. Login is restored and the tabnabbing protection remains for cross-origin pages that open the application.

### 5.10 Summary

COOP controls document group membership and severs cross-origin opener references. Use `same-origin` for isolation and tabnabbing defense, and `same-origin-allow-popups` when the application opens popups that need a forward reference. Combine with COEP for cross-origin isolation and test popup flows before enforcing.

### 5.11 Detailed Header Interaction

COOP affects document groups, COEP affects subresource loading, and CORP is declared by resource owners. They are independent controls that combine into isolation. A page can set COOP without COEP and gain tabnabbing protection without isolation. It can set COEP without COOP and block cross-origin resources without gaining isolation. Only the pair produces `crossOriginIsolated`. A review that asks which property is desired avoids enabling controls for the wrong reason.

### 5.12 Detailed Example of a Cross-Origin Probe

A page opens a cross-origin window and checks whether `window.opener` is accessible. With the default policy it is, and the opened page can navigate the opener. With COOP `same-origin` the reference is null. This is the concrete behavior behind the tabnabbing defense. A lab test with two local hosts confirms it without any external system.

A second test opens a popup from the protected page under `same-origin-allow-popups`. The popup can send a message back through `postMessage` to the page that opened it, but a page opened by an unrelated site cannot do the same. This asymmetry supports OAuth flows while blocking reverse tabnabbing.

### 5.13 Review Checklist

Which value is configured? Does any flow rely on a cross-origin opener reference? Are popup flows tested after the change? Is COEP configured if isolation is desired? Does `crossOriginIsolated` report true in a browser smoke test? Is the report-only variant used during migration? Are console messages about severed openers understood and accepted?

### 5.14 Detailed Relationship to Link Attributes

`rel="noopener"` on a link prevents the opened page from receiving an opener reference in most browsers. COOP provides a document-level guarantee that does not depend on every link being written correctly. Use both: link attributes protect links written before the header was added, and COOP protects programmatic `window.open` calls. The tabnabbing defense is described further in `[[Tabnabbing]]`.

### 5.15 Summary

COOP severs cross-origin opener relationships through document group separation. Use `same-origin` for strict isolation and `same-origin-allow-popups` when the application opens popups that need a forward reference. Combine with COEP for isolation, test popup flows, and verify `crossOriginIsolated` in a smoke test.

### 5.16 Detailed Value Comparison

`unsafe-none` is the default and offers no protection. `same-origin` gives the strongest isolation but breaks cross-origin opener relationships in both directions. `same-origin-allow-popups` keeps the forward reference from a page to its popups, which supports flows that deliver results with `postMessage`. A value should be chosen by examining the application's popup and linking behavior, not by copying a configuration from another project.

### 5.17 Detailed Example of a Tabnabbing Defense

A user clicks a link that opens a new tab. With the default policy the opened page can set the opener's location to a fake login page. With COOP `same-origin` on the opener, the opened page has no usable opener and cannot navigate it. Adding `rel="noopener"` to the link provides the same protection for browsers that do not support COOP. Both changes are small and complementary.

### 5.18 Summary

COOP is a document-group control that severs cross-origin opener references. Choose `same-origin` for isolation, `same-origin-allow-popups` for popup-based flows, and never rely on the permissive default for a sensitive page. Combine with COEP for isolation and with link attributes for broad coverage.

### 5.19 Final Design Note

COOP is a small header that changes a fundamental browser behavior: which documents can hold references to each other. Choose the value by testing real flows, especially popups and links to external sites. Combined with COEP it creates isolation; on its own it still blocks reverse tabnabbing. Verify in a browser rather than assuming from configuration.

### 5.20 Detailed Scenario: A Multi-Step Login

An application's login opens a provider popup that returns a code through `postMessage` to its opener. Under COOP `same-origin`, the popup cannot see its opener and the login stalls. The team changes only the page that opens the popup to `same-origin-allow-popups`. The forward reference is preserved, the message arrives, and origin validation rejects messages from unexpected sources. The rest of the application keeps `same-origin`. This shows that COOP values can differ by page when flows require it.

### 5.21 Detailed Scenario: A Link to a Partner Site

A page links to a partner with `target="_blank"`. Under the default policy the partner page can navigate the opener. The team sets COOP `same-origin` on their pages and adds `rel="noopener"` to the link. A local test with two hosts confirms the opened page has no usable opener. The two controls cover both programmatic popups and markup links.

### 5.22 Review cadence

Re-test popup and external link flows after any change to the header or to login. A flow that relies on an opener reference can break silently until a user reports it. Add the `window.opener` check to a browser smoke test so the behavior is verified automatically rather than discovered in production.

### 5.23 Closing note

COOP shows that a reference as small as `window.opener` can have security consequences. By controlling document groups, the browser can remove a whole class of navigation attacks. The configuration is one header, but the decision behind it requires understanding the application's popup and linking behavior.

### 5.24 Final reminder

Verify opener behavior in a browser after setting COOP. A reference that should be null but is not means the header did not reach that document. Configuration without verification is an assumption.

### 5.25 Practical takeaway

Start with `same-origin`, change to `same-origin-allow-popups` only if a tested popup flow requires it, and never leave a sensitive document at the permissive default. Keep the value in the same header set as COEP so isolation decisions stay together.

### 5.26 Closing summary

The policy has three values and one clear goal: decide which documents may hold references to this one. Choose deliberately, test real flows, and verify the effect in a browser. A reference that should be severed but is not means the header did not reach the document, so confirmation in developer tools is part of the work, not an optional check.

## 6. Common Mistakes and Misconceptions

Expecting COOP alone to enable cross-origin isolation is wrong. COEP is also required.

Using `same-origin` when an OAuth popup needs an opener reference breaks login.

Treating COOP as a script control confuses it with CSP.

Setting the header over HTTP does not create a secure context.

Assuming `window.opener` is always null when `rel="noopener"` is used ignores browsers where COOP is the stronger control.

## 7. Summary

Cross-Origin-Opener-Policy controls document group membership. `same-origin` severs cross-origin opener references, `same-origin-allow-popups` preserves the page's reference to popups, and `unsafe-none` is the permissive default. Combined with COEP, it enables cross-origin isolation. Test popup flows before enforcing. The next note covers Cross-Origin-Embedder-Policy.

## References

- [Cross-Origin-Opener-Policy header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cross-Origin-Opener-Policy) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Cross-origin isolation](https://developer.mozilla.org/en-US/docs/Web/API/Window/crossOriginIsolated) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [COOP and COEP explained](https://web.dev/articles/coop-coep) — Google Web Fundamentals. Accessed 2026-11-26.
- [HTML Living Standard](https://html.spec.whatwg.org/multipage/) — WHATWG. Accessed 2026-11-26.
- [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/) — OWASP. Accessed 2026-11-26.
