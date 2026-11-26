---
title: Cross-Origin Embedder Policy
aliases:
  - COEP
  - Cross-Origin-Embedder-Policy header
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

# Cross-Origin Embedder Policy

> [!info]+ Key idea
>
> Cross-Origin-Embedder-Policy requires cross-origin subresources to opt in before they can be loaded. Together with Cross-Origin-Opener-Policy, it creates a cross-origin isolated environment where powerful features such as SharedArrayBuffer are available.

## 1. Introduction and Fundamentals

A page can load images, scripts, fonts, and frames from other origins. Some cross-origin data can be inferred through timing and memory behavior even when the same-origin policy prevents direct reading. Processor-level attacks such as Spectre made this a practical concern. Browsers responded with cross-origin isolation, an opt-in environment that blocks or requires opt-in for cross-origin resources.

Cross-Origin-Embedder-Policy, abbreviated COEP, is the resource side of that environment. It requires every cross-origin subresource to declare that it can be embedded, either through Cross-Origin-Resource-Policy or through CORS. Resources that do not opt in are blocked. The document side is handled by Cross-Origin-Opener-Policy, described in `[[Cross-Origin-Opener-Policy]]`.

Three values exist. `unsafe-none` is the default and imposes no requirement. `require-corp` requires each cross-origin resource to have a `Cross-Origin-Resource-Policy` header or a CORS configuration that permits the request. `credentialless` allows cross-origin no-cors requests without credentials, reducing the data available to an attacker.

A page is cross-origin isolated when `self.crossOriginIsolated` is true. That requires COOP `same-origin` and COEP `require-corp` or `credentialless`.

> [!important]+ COEP breaks unopted resources
>
> Enabling it on a page that loads third-party images, scripts, or frames without CORP or CORS will break those resources. Inventory and fix them in a lab before enforcing.

## 2. Technical Internals

### 2.1 Header Syntax

```http
Cross-Origin-Embedder-Policy: require-corp
```

Purpose: require every cross-origin subresource to opt in. A resource from another origin must carry `Cross-Origin-Resource-Policy: cross-origin` or be requested with CORS enabled and an appropriate `Access-Control-Allow-Origin` response.

```http
Cross-Origin-Embedder-Policy: credentialless
```

Purpose: allow cross-origin no-cors requests without credentials. This is a migration aid for resources that cannot be given CORP headers.

### 2.2 Decision Flow

```mermaid
flowchart TD
  PAGE["Page requests a cross-origin resource"] --> COEP{"COEP value"}
  COEP -->|"unsafe-none"| LOAD["Load normally"]
  COEP -->|"require-corp"| OPT{"Resource has CORP or CORS?"}
  OPT -->|"Yes"| LOAD
  OPT -->|"No"| BLOCK["Resource blocked"]
  COEP -->|"credentialless"| NOCRED["Send request without credentials"]
  NOCRED --> LOAD
```

The diagram shows that `require-corp` blocks resources that do not opt in, while `credentialless` sends a request without credentials.

### 2.3 Working With CORP and CORS

Cross-Origin-Resource-Policy is a header set by the resource owner, described in `[[Cross-Origin-Resource-Policy]]`. CORS is a protocol that lets a resource declare which origins may read it, covered in `[[CORS-Architecture]]`. Under COEP, either mechanism can satisfy the requirement depending on how the resource is requested.

An image can be made COEP-compatible by adding `crossorigin` to the element and configuring CORS on the server, or by having the server send `Cross-Origin-Resource-Policy: cross-origin`. A script loaded with a normal script tag needs CORP. A fetch request can use CORS mode.

### 2.4 Verification Header

`Cross-Origin-Embedder-Policy-Report-Only` allows monitoring without blocking. Reports identify resources that would be blocked. This is the recommended first step in a migration.

## 3. Security Analysis

COEP addresses cross-origin data leakage through embedded resources. By requiring opt-in, it ensures that the page only loads resources whose owner has explicitly allowed cross-origin embedding. This reduces the surface for processor-level attacks and enables isolation.

The prerequisite is control or cooperation over every cross-origin resource. A page that loads images from many unrelated hosts may struggle. Options include self-hosting the resources, asking providers to add CORP, using credentialless mode, or removing the resource.

COEP does not stop cross-site scripting. It does not validate the content of allowed resources. It does not replace CSP, which decides which scripts may execute. It is one part of the isolation set.

The impact of a wrong configuration is functional breakage: images, fonts, and frames disappear. This is usually visible in the browser console. A staged rollout with report-only mode limits disruption.

Detection includes checking `self.crossOriginIsolated` and reviewing report-only violations. An application that expects isolation but reports false is missing one of the two headers.

## 4. Practical Implementation

### 4.1 Express Configuration

```javascript
const express = require('express');
const helmet = require('helmet');
const app = express();

app.use(helmet.crossOriginEmbedderPolicy({ policy: 'require-corp' }));

app.listen(3000, '127.0.0.1');
```

Purpose: set COEP through helmet. Dependencies: Express and helmet. Expected result: the header appears. Verification: inspect with curl. Common error: enabling it before fixing cross-origin resources, which breaks the page.

### 4.2 Nginx Configuration

```nginx
server {
    listen 443 ssl;
    server_name app.example.test;

    add_header Cross-Origin-Opener-Policy "same-origin" always;
    add_header Cross-Origin-Embedder-Policy "require-corp" always;
}
```

Purpose: set both isolation headers together. Dependencies: Nginx and HTTPS. Expected result: `self.crossOriginIsolated` is true. Verification: check in the browser console. Common error: setting only COEP and expecting isolation.

### 4.3 Making a Resource Compatible

On the resource server, add:

```http
Cross-Origin-Resource-Policy: cross-origin
```

In the embedding page, use a CORS-enabled image element:

```html
<img src="https://cdn.example.test/logo.png" crossorigin="anonymous">
```

Purpose: show two ways to satisfy COEP. The resource owner can opt in with CORP, or the embedder can use CORS with a compatible server. Dependencies: control of one side. Expected result: the image loads under COEP. Verification: observe the Network tab for a successful response. Common error: adding `crossorigin` when the server does not send CORS headers, which fails the request.

### 4.4 Lab Verification

Serve a local page with both headers and an image from another local host. First omit CORP on the image response and observe it is blocked. Then add `Cross-Origin-Resource-Policy: cross-origin` and observe it loads. All hosts are local lab names. No external system is contacted.

## 5. Advanced Topics

### 5.1 Migration Strategy

Deploy `Cross-Origin-Embedder-Policy-Report-Only` first. Collect reports listing blocked resources. For each, choose self-hosting, CORP, CORS, or removal. When reports are clean, enforce COEP alongside COOP `same-origin`. Verify `crossOriginIsolated` in the browser. An application that does not need isolation features should consider whether the migration cost is justified.

### 5.2 Deployment by Architecture

A single-page application that controls all its assets can adopt COEP easily. An application that embeds third-party widgets faces difficulty because those resources need opt-in. A content delivery network can add CORP headers to assets it serves. A microfrontend architecture should apply COEP at the gateway and require each team to make its resources compatible.

### 5.3 Detection and Governance

Add a check for `self.crossOriginIsolated` in a browser smoke test. Monitor report-only violations during migration. Review any new cross-origin resource before release.

### 5.4 Worked Example: Enabling SharedArrayBuffer

An application wants to use a library that requires `SharedArrayBuffer`. The team sets COOP `same-origin` and COEP `require-corp`. Three images from a third-party host break. The provider adds `Cross-Origin-Resource-Policy: cross-origin` to those images. The team verifies that `self.crossOriginIsolated` is true and that the library works. A fallback message is added for browsers without support.

### 5.5 Limitations

COEP is not supported in every browser. Unknown values are ignored. The migration can be expensive for sites with many third-party resources. Isolation does not remove the need for ordinary application security controls.

### 5.6 Detailed Resource Audit

List every subresource the page loads and its origin. For each, record whether it is same-origin or cross-origin and whether the response carries `Cross-Origin-Resource-Policy` or CORS headers. Same-origin resources need no change. Cross-origin resources need one of the opt-in mechanisms. Common problem cases are third-party images, fonts from a public content delivery network, analytics scripts, and embedded frames.

For each cross-origin resource choose a fix. Self-host it if licensing permits. Ask the provider to add `Cross-Origin-Resource-Policy: cross-origin`. Add the `crossorigin` attribute and configure CORS if the provider supports it. Use `credentialless` mode if the resource does not need credentials. Remove the resource if none of these work.

### 5.7 Detailed Migration Walkthrough

A team enables the report-only variant of COEP. Reports list every resource that would be blocked. The first group is fonts from a provider that already sends CORP, so no change is needed. The second group is images from a host the team controls, so they add a CORP header there. The third group is a legacy widget that cannot be changed, so they move it into a sandboxed iframe on a separate origin, which places it outside the isolated document. When reports are clean, they enforce COEP with COOP `same-origin` and confirm `crossOriginIsolated` is true.

### 5.8 Testing and Governance

Create a local page with both isolation headers and load an image from another local host. First omit CORP and confirm the image is blocked. Then add `Cross-Origin-Resource-Policy: cross-origin` and confirm it loads. Repeat with a CORS-enabled element. Check `self.crossOriginIsolated` in the console. All hosts are local lab names and no external service is contacted.

Add a build check that asserts both headers on representative pages. Review the resource inventory when adding a new third-party integration.

### 5.9 Worked Example of a Broken Widget

An application enables COEP and finds that its chat widget disappears. The widget loads an image from a host that does not send CORP. The team asks the provider to add the header, but the timeline is long. As an interim measure they proxy the image through their own origin under a dedicated path, which makes it same-origin. The widget returns. When the provider adds CORP, the team removes the proxy. This shows that a migration can proceed without waiting for every external party.

### 5.10 Summary

COEP requires cross-origin subresources to opt in through CORP or CORS. With COOP it creates cross-origin isolation. Audit resources, use report-only mode, fix or remove unopted resources, then enforce. The migration cost is real, so decide whether the application needs the isolation features it enables.

### 5.11 Detailed Header Interaction

COEP requires resources to opt in, CORP is the opt-in declared by the resource owner, and COOP handles document groups. A resource without CORP can still be loaded under COEP if it is requested with CORS and the server returns an appropriate allow-origin header. In `credentialless` mode the request is sent without cookies, which changes what the resource server sees.

An application that uses both CORS and CORP should ensure the two do not conflict. A resource that sends `Cross-Origin-Resource-Policy: same-origin` cannot be loaded by a different origin even if CORS allows it through script. The more restrictive rule wins. Test the combination in a lab before release.

### 5.12 Detailed Example of a Functional Break

A page under `require-corp` loads a font from a public provider. The provider does not send CORP. The font request is blocked and the page falls back to a system font. The layout shifts but the application still works. A report-only rollout would have revealed this before enforcement. The team self-hosts the font under the application origin and removes the dependency. This is a small example of the broad class of breaks that COEP can cause.

### 5.13 Review Checklist

Is the desired outcome isolation or only resource control? Are COOP and COEP both configured if isolation is desired? Does `crossOriginIsolated` report true? Have all cross-origin resources been audited? Does each have CORP or CORS? Is a fallback available for browsers without support? Are report-only findings resolved before enforcement?

### 5.14 Detailed Reporting Workflow

Deploy the report-only variant and send reports to a collector as described in `[[CSP-Reporting]]`. Group findings by resource host. For each host decide whether it is internal, in which case add CORP, or external, in which case ask the provider or self-host. Remove findings that are false positives from a resource that is no longer used. Repeat until the report stream is empty for a defined period.

### 5.15 Summary

COEP requires cross-origin subresources to opt in through CORP or CORS. With COOP it creates cross-origin isolation. Audit resources, migrate with report-only mode, fix or remove unopted resources, then enforce. Decide whether the application needs the isolation features before paying the migration cost.

### 5.16 Detailed Comparison of the Two Values

`require-corp` is the strict value. It requires every cross-origin subresource to carry CORP or be fetched with CORS. It gives the strongest isolation but the largest migration cost. `credentialless` relaxes the requirement for no-cors requests by sending them without credentials, which reduces the data a response can contain. It is useful for public images and scripts that do not need cookies.

Choose `require-corp` when the application needs the strongest isolation and controls its resources. Choose `credentialless` when a few third-party resources cannot be changed but do not need credentials. A migration can start with `credentialless` and move to `require-corp` once resources are fixed.

### 5.17 Detailed Example of an Isolation Check

A page sets COOP `same-origin` and COEP `require-corp`. In the console, `self.crossOriginIsolated` reports true. The application loads a library that uses `SharedArrayBuffer`, which now works. The team then removes COEP in a test build and observes that the value becomes false and the library fails. This confirms that the isolation is header-driven and that both headers are required.

### 5.18 Summary

COEP requires cross-origin resources to opt in. With COOP it creates cross-origin isolation and enables powerful features. Audit resources, use report-only mode, fix or remove unopted resources, then enforce. Choose the value that matches the migration cost and verify isolation in a smoke test.

### 5.19 Final Design Note

COEP is not a hardening header that can be enabled blindly. It changes which resources may load. Treat it as a project with an inventory, a migration, and a verification step. If the application does not need the isolation features it unlocks, the project may not be worth the cost. If it does, the report-only workflow makes the migration manageable.

### 5.20 Detailed Scenario: A Third-Party Image Host

An application wants isolation but loads user avatars from a public image host. The provider cannot add CORP quickly. The team sets COEP to `credentialless` initially, so the image requests are sent without cookies and are permitted. Later, the provider adds `Cross-Origin-Resource-Policy: cross-origin` and the team switches to `require-corp`. Throughout, a smoke test checks `crossOriginIsolated` and confirms the avatars render. The staged approach lets the project proceed without waiting on an external party.

### 5.21 Detailed Scenario: A Legacy Widget

A widget cannot be changed and does not send CORP. The team moves it into an iframe on a separate registrable domain, which places it outside the isolated document. The main page keeps strict COEP. The widget still works in its own context, and the isolated page is unaffected. Isolation applies to a document, so moving a resource out of that document is a valid design when it does not need isolation privileges.

### 5.22 Review cadence

Check `crossOriginIsolated` in a browser smoke test after every release. A value that changes from true to false means a header was dropped or a new resource broke the configuration. Review the resource inventory when adding any third-party integration, because a new cross-origin resource can break a page under strict COEP.

### 5.23 Closing note

COEP expresses a clear rule: a page that wants isolation may only load resources that agree to be loaded. That rule is simple to state and sometimes expensive to satisfy. When the cost is justified, the report-only workflow makes it achievable. When it is not, the application should say so explicitly rather than carrying a header that nobody understands.

### 5.24 Final reminder

An isolation project ends only when a browser reports `crossOriginIsolated` as true and the application still works. Configuration alone is not the goal; verified behavior is.

## 6. Common Mistakes and Misconceptions

Setting COEP without COOP does not produce isolation.

Enabling `require-corp` before fixing resources breaks the page.

Assuming `crossorigin` alone is enough ignores the need for CORS headers on the server.

Treating COEP as a replacement for CSP is wrong.

Expecting the header to work over HTTP is wrong; isolation needs a secure context.

## 7. Summary

Cross-Origin-Embedder-Policy requires cross-origin subresources to opt in through CORP or CORS. With COOP `same-origin`, it creates cross-origin isolation and enables features such as SharedArrayBuffer. Use report-only mode to inventory resources, fix or remove them, then enforce. The next note covers Cross-Origin-Resource-Policy, the resource owner's side of the arrangement.

## References

- [Cross-Origin-Embedder-Policy header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cross-Origin-Embedder-Policy) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Cross-origin isolation](https://developer.mozilla.org/en-US/docs/Web/API/Window/crossOriginIsolated) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [COOP and COEP explained](https://web.dev/articles/coop-coep) — Google Web Fundamentals. Accessed 2026-11-26.
- [Cross-Origin-Resource-Policy header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cross-Origin-Resource-Policy) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/) — OWASP. Accessed 2026-11-26.
