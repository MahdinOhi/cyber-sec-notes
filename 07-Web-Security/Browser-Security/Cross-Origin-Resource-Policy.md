---
title: Cross-Origin Resource Policy
aliases:
  - CORP
  - Cross-Origin-Resource-Policy header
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

# Cross-Origin Resource Policy

> [!info]+ Key idea
>
> Cross-Origin-Resource-Policy lets a resource owner declare which sites may load that resource. It is the resource-side control that makes Cross-Origin-Embedder-Policy possible and reduces cross-origin data leakage.

## 1. Introduction and Fundamentals

CORS (Cross-Origin Resource Sharing) lets a server decide which origins may read its responses through script. That decision applies to API reads made with CORS. It does not cover every way a resource can be loaded, such as an image or a script tag in no-cors mode. Cross-Origin-Resource-Policy, abbreviated CORP, fills that gap. It is a header set by the server that says which sites may load the resource at all.

CORP has three values. `same-origin` permits loading only by documents from the exact same origin. `same-site` permits same-origin and same-site documents, meaning the scheme and registrable domain match. `cross-origin` permits loading by any site. The last value is useful for public assets such as a CDN-hosted logo that must be embeddable everywhere.

A resource without a CORP header can be loaded by any site by default. That is convenient but contributes to cross-origin data leakage. Browsers may load a resource into a process shared with the embedding site, where timing and memory techniques can infer its contents. CORP lets the owner opt out of being loaded by others.

```http
Cross-Origin-Resource-Policy: same-origin
```

Purpose: allow the resource to be loaded only by the exact same origin. This is appropriate for API responses and private assets.

```http
Cross-Origin-Resource-Policy: cross-origin
```

Purpose: explicitly allow any site to load the resource. This is appropriate for public images and scripts. It is the value needed to satisfy a strict COEP policy on embedding pages.

> [!important]+ CORP is the owner's decision
>
> The header is set on the resource response, not on the page that embeds it. A site cannot use CORP to protect its own page from being framed; that is `frame-ancestors`. CORP protects resources from being loaded by others.

## 2. Technical Internals

### 2.1 Matching Rules

`same-origin` matches only the exact origin, including scheme, host, and port. `same-site` matches the same registrable domain and scheme, so `app.example.com` and `api.example.com` are same-site over HTTPS. `cross-origin` matches everything.

```mermaid
flowchart TD
  EMBED["A page loads a resource"] --> HEADER{"Resource has CORP?"}
  HEADER -->|"No"| DEFAULT["Default behavior: load allowed"]
  HEADER -->|"Yes"| VALUE{"Value"}
  VALUE -->|"same-origin"| CHECKO["Embedding origin equal to resource origin?"]
  VALUE -->|"same-site"| CHECKS["Embedding site equal to resource site?"]
  VALUE -->|"cross-origin"| ALLOW["Load allowed"]
  CHECKO -->|"Yes"| ALLOW
  CHECKO -->|"No"| BLOCK["Blocked"]
  CHECKS -->|"Yes"| ALLOW
  CHECKS -->|"No"| BLOCK
```

The diagram shows that the resource response's header determines the decision. A mismatch blocks the load.

### 2.2 Relationship to COEP

Cross-Origin-Embedder-Policy requires cross-origin subresources to declare that they can be embedded. CORP is one way to make that declaration. A resource served with `Cross-Origin-Resource-Policy: cross-origin` satisfies a strict COEP policy on an embedding page. A resource served with `same-origin` does not. The companion header is described in `[[Cross-Origin-Embedder-Policy]]`.

### 2.3 Relationship to CORS

CORS and CORP solve related but different problems. CORS controls whether script can read a response from another origin. CORP controls whether the response can be loaded at all. A resource can use both. An API response may set `Access-Control-Allow-Origin` for authorized clients and `Cross-Origin-Resource-Policy: same-origin` to prevent loading through no-cors techniques.

## 3. Security Analysis

CORP reduces the set of sites that can load a resource. The main benefit is limiting cross-origin data leakage, especially under isolation. A private API response marked `same-origin` cannot be pulled into a page on another site through an image tag or script tag.

The threat model includes processor-level side channels and drive-by loading of resources. An attacker who can cause a victim's browser to load a private resource into a shared process may infer its contents. CORP prevents the load when the origins do not match.

The prerequisite for a strict value is knowing who needs to load the resource. Public assets should be `cross-origin`. Private assets should be `same-origin` or `same-site`. Getting this wrong breaks legitimate integrations or leaves data exposed.

CORP does not protect against a same-origin script. It does not replace authentication on the resource. A resource that returns private data to any requester is still vulnerable when requested directly. Authentication and authorization remain mandatory.

Detection includes checking CORP headers on sensitive resources and verifying that cross-origin loads are blocked in a local lab. A page under strict COEP will also reveal resources that lack the header.

## 4. Practical Implementation

### 4.1 Nginx Configuration

```nginx
server {
    listen 443 ssl;
    server_name api.example.test;

    location /private/ {
        add_header Cross-Origin-Resource-Policy "same-origin" always;
        proxy_pass http://127.0.0.1:8000;
    }

    location /public/ {
        add_header Cross-Origin-Resource-Policy "cross-origin" always;
    }
}
```

Purpose: mark private API responses as same-origin and public assets as cross-origin. Dependencies: Nginx. Expected result: a page on another origin cannot load `/private/` responses but can load `/public/` assets. Verification: use two local hosts to test. Common error: applying `same-origin` to assets that public pages need, which breaks them under COEP.

### 4.2 Express Configuration

```javascript
const express = require('express');
const app = express();

app.use('/private', (req, res, next) => {
  res.setHeader('Cross-Origin-Resource-Policy', 'same-origin');
  next();
});

app.use('/public', express.static('public', {
  setHeaders: (res) => res.setHeader('Cross-Origin-Resource-Policy', 'cross-origin')
}));

app.listen(3000, '127.0.0.1');
```

Purpose: set CORP per route group using Express. Dependencies: Express. Expected result: appropriate headers on both groups. Verification: inspect with curl. Common error: setting `same-origin` on static assets that other sites embed.

### 4.3 Lab Verification

Serve an image from `assets.lab.test` with CORP `same-origin`. Embed it in a page at `app.lab.test`; it is blocked. Change the value to `cross-origin`; the image loads. All hosts are local lab names. No external service is contacted.

### 4.4 Checking with curl

```bash
curl -sS -D - -o /dev/null https://127.0.0.1:8443/private/data | Select-String -Pattern 'Cross-Origin-Resource-Policy'
```

Purpose: confirm the header on a local endpoint. The `-k` flag may be needed for a self-signed lab certificate and must never be used on a real site. Verification: confirm the value matches the intended policy.

## 5. Advanced Topics

### 5.1 Choosing a Value

Use `same-origin` for private API responses and user data. Use `same-site` when sibling subdomains within the same organization must load the resource. Use `cross-origin` for public assets such as logos, fonts, and scripts that other sites intentionally embed. Document the reason for `cross-origin` on any non-public-looking resource.

### 5.2 Deployment by Architecture

A content delivery network can add `cross-origin` to public assets centrally. An application server should add `same-origin` to authenticated endpoints. A microservice architecture must apply CORP consistently at the gateway, because a missing header on one route creates a gap.

### 5.3 Detection and Governance

Add CORP to the header review checklist. Test cross-origin loading of each resource class in a lab. When enabling COEP, use its report-only mode to find resources that need `cross-origin`.

### 5.4 Worked Example: Preparing Assets for COEP

An application wants to enable COEP. Its pages load fonts from `fonts.example.test` and images from `img.example.test`. Both hosts are controlled by the organization. The team sets `Cross-Origin-Resource-Policy: cross-origin` on those asset hosts. They set `same-origin` on API responses. After verifying with report-only COEP, they enforce COEP and COOP. All assets load and `crossOriginIsolated` becomes true.

### 5.5 Limitations

CORP is not supported in every browser. It does not authenticate requests. It does not replace CORS for script reads across origins. It is one part of the isolation toolkit.

### 5.6 Detailed Value Selection

Use `same-origin` for any response whose content is meaningful only to the application that produced it. API responses, account pages, and user uploads fall here. Use `same-site` when sibling subdomains within one organization must load a resource, such as an image shared between `app` and `docs` hosts under the same registrable domain. Use `cross-origin` for assets intended for public embedding, such as logos, icons, and public scripts.

A value of `cross-origin` is a deliberate statement that the resource is public. Document it. A resource that returns user-specific data should never carry it, because any site could load it.

### 5.7 Detailed Testing Matrix

Serve a harmless image from `assets.lab.test` under each CORP value. Embed it in pages at `app.lab.test`, `other.lab.test`, and `unrelated.test` mapped locally. With `same-origin`, only a page on the exact asset origin loads it. With `same-site`, same-registrable-domain pages load it. With `cross-origin`, all load it. Confirm that a page under strict COEP behaves consistently with these results. All names are local lab hosts and no external service is contacted.

### 5.8 Deployment by Architecture

A content delivery network can add `cross-origin` to assets it serves. An application gateway can add `same-origin` to API routes. A microservice architecture must apply CORP consistently, because a single missing header on one route creates a gap that an attacker can use. A static site hosting user content should use `same-origin` or serve content from a separate registrable domain.

### 5.9 Worked Example of a Private API

An API at `api.example.test` returns account data. A page on an attacker-controlled origin loads the response as an image to infer data through timing. The team adds `Cross-Origin-Resource-Policy: same-origin` to all API responses. The cross-origin load is blocked. They also require authentication on every endpoint, because CORP does not stop a direct request from the correct origin. The two controls address different paths.

### 5.10 Summary

CORP is a resource-owner control that limits which sites may load a response. Use `same-origin` for private data, `same-site` for internal sharing, and `cross-origin` for public assets. It supports COEP migration and reduces cross-origin leakage without replacing authentication or CORS.

### 5.11 Detailed Header Interaction

CORP is evaluated when another document loads the resource. COEP on the embedding page decides whether the load is attempted under restrictions. CORS decides whether script can read the response. These decisions are independent and layered. A resource that is private should carry `same-origin` even if its owner also implements CORS for authorized clients, because CORS applies only to script-initiated reads.

A resource served with `same-site` is readable by sibling subdomains over the same scheme. A change from HTTP to HTTPS changes the site, so a resource marked `same-site` may be blocked after a scheme migration. Review CORP values during TLS rollouts.

### 5.12 Detailed Example of a Mixed Configuration

An image host serves `Cross-Origin-Resource-Policy: cross-origin`, but an application under strict COEP still fails to load the image. Investigation shows that the image request carries credentials and the provider requires CORS for credentialed requests. Adding `crossorigin="use-credentials"` and configuring the provider's `Access-Control-Allow-Credentials` resolves it. This shows that CORP alone does not satisfy every COEP case; the request mode matters.

### 5.13 Review Checklist

Is CORP set on private API responses with `same-origin`? Are public assets explicitly `cross-origin`? Are any `same-site` values justified by a real sibling-domain need? Does any authenticated resource carry `cross-origin`? Are values consistent after a scheme change? Does the configuration satisfy COEP where it is enforced?

### 5.14 Detailed Checklist for Resource Owners

List every endpoint a resource server exposes. Mark which are public assets and which return user-specific data. Set `cross-origin` on the first group and `same-origin` on the second. Mark any endpoint that other internal subdomains must load and set `same-site`. Confirm that no authenticated endpoint carries `cross-origin`. Test from a local browser with COEP enabled to confirm the intended loads are allowed.

### 5.15 Summary

CORP is the resource owner's declaration of who may load a response. Use `same-origin` for private data, `same-site` for internal sharing, and `cross-origin` for public assets. It supports COEP migration and reduces cross-origin leakage. It does not authenticate requests and does not replace CORS.

### 5.16 Detailed Example of a Font and Image Setup

An application serves fonts and images from a dedicated asset host under the same organization. The team sets `Cross-Origin-Resource-Policy: cross-origin` on those assets because they are public and must be loadable by the application under COEP. They set `same-origin` on authenticated JSON responses. They verify in a local lab that the assets load under COEP while the JSON responses are refused from an unrelated origin. The configuration is recorded in the asset host's server template.

### 5.17 Detailed Review Checklist

List every response class from the resource host. Mark each as public or private. Set `cross-origin` only on public classes. Set `same-origin` on private classes. Check `same-site` values against actual sibling-domain needs. Confirm values after any scheme change. Test from a browser with COEP enabled. Confirm no authenticated response is declared public.

### 5.18 Summary

CORP is a resource-side declaration of loading scope. Use `same-origin` for private responses, `same-site` for internal sharing, and `cross-origin` for public assets. It supports COEP and reduces cross-origin leakage. It is not authentication and does not replace CORS.

### 5.19 Final Design Note

CORP is a declaration by the resource owner, so it belongs in the configuration of the host that serves the bytes. Set it narrowly for private data and explicitly broadly only for assets that are truly public. In an isolation project, CORP is the mechanism that lets a strict COEP page keep loading the resources it needs. Treat every `cross-origin` value as a reviewed decision.

### 5.20 Detailed Scenario: An Internal Dashboard

An internal dashboard at `admin.example.test` returns financial data. A page on `marketing.example.test` loads one of its images to infer information through timing. The team adds `Cross-Origin-Resource-Policy: same-origin` to every dashboard response. The cross-origin load is refused. They also move the dashboard to a separate registrable domain so cookies cannot cross from marketing at all. CORP blocks the load path; domain separation blocks the credential path.

### 5.21 Detailed Scenario: A Public Logo

A company publishes its logo for anyone to embed. The asset host sets `Cross-Origin-Resource-Policy: cross-origin` explicitly. This is necessary because a strict COEP page on a partner site would otherwise refuse the image. The value is documented as intentional for this asset group only. Private assets on the same host keep `same-origin`, which is possible because CORP is set per response.

### 5.22 Review cadence

Review CORP values when a resource host changes what it serves or when a scheme migration occurs. A value chosen for public assets may be wrong after the host begins serving user data. Keep the classification table next to the server configuration so a change to one prompts review of the other.

### 5.23 Closing note

CORP is a small header that makes a resource owner's intent explicit. In isolation projects it is the opt-in that keeps legitimate assets working. Elsewhere it is a low-cost way to reduce the number of sites that can load private data. Set it where the bytes are produced and verify the result from another origin.

### 5.24 Final reminder

CORP is set by the server that owns the bytes. An embedder cannot grant itself access by adding a header to its own page. Verify from a different origin to confirm the rule actually applies.

### 5.25 Practical takeaway

Set CORP per response class at the server that serves the bytes. Private data gets `same-origin`, public assets get `cross-origin`, and internal sharing gets `same-site`. Test from a second origin to confirm the rule is active.

### 5.26 Closing summary

CORP answers one question: who may load this response? Answer it narrowly for private data and explicitly for public assets. Verify from a browser that enforces the header. Keep the classification table beside the server configuration so the two change together.

## 6. Common Mistakes and Misconceptions

Setting CORP on the embedding page instead of the resource has no effect.

Using `same-origin` on public assets breaks integration and COEP migration.

Assuming CORP replaces CORS is wrong. They cover different access modes.

Treating CORP as an authorization control ignores direct requests.

Expecting CORP alone to create isolation ignores COOP and COEP.

## 7. Summary

Cross-Origin-Resource-Policy is set by resource owners to declare who may load the resource. `same-origin`, `same-site`, and `cross-origin` give three levels of restriction. CORP supports COEP migration and reduces cross-origin leakage. Set `same-origin` on private responses, `cross-origin` on public assets, and verify with local cross-origin tests. The final header note covers Cache-Control.

## References

- [Cross-Origin-Resource-Policy header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cross-Origin-Resource-Policy) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [COOP and COEP explained](https://web.dev/articles/coop-coep) — Google Web Fundamentals. Accessed 2026-11-26.
- [Cross-Origin-Embedder-Policy header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cross-Origin-Embedder-Policy) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Cross-Origin Resource Sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/) — OWASP. Accessed 2026-11-26.
