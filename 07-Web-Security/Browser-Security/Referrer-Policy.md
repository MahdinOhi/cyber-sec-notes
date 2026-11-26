---
title: Referrer Policy
aliases:
  - Referrer-Policy header
tags:
  - web-security
  - browser-security
  - http-headers
  - privacy
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Referrer Policy

> [!info]+ Key idea
>
> Referrer-Policy controls how much of the previous page's URL the browser sends in the `Referer` header. A restrictive value prevents full URLs, which may contain tokens or identifiers, from leaking to other sites.

## 1. Introduction and Fundamentals

When a user follows a link or loads a resource, the browser often sends a `Referer` header (the misspelling is part of the HTTP standard) containing the URL of the page that initiated the request. This helps site owners understand traffic sources. It also leaks information. A URL may contain a session token, a password reset code, a search term, or a customer identifier. Sending the full URL to another site discloses that data.

Referrer-Policy is a response header that tells the browser how much referrer information to send. The policy can also be set per element with the `referrerpolicy` attribute, per document with a meta element, or through the `rel="noreferrer"` link relationship.

The values form a spectrum. `no-referrer` sends nothing. `origin` sends only the scheme, host, and port. `same-origin` sends full URLs for same-origin requests and nothing cross-origin. `strict-origin` sends only the origin on secure downgrades. `origin-when-cross-origin` sends full URLs same-origin and only the origin cross-origin. `strict-origin-when-cross-origin` sends full URLs same-origin, only the origin cross-origin, and nothing on downgrade from HTTPS to HTTP. `unsafe-url` sends the full URL everywhere.

Modern browsers commonly default to `strict-origin-when-cross-origin`, but relying on a default is fragile. Set the policy explicitly.

> [!important]+ The header protects outgoing links
>
> Referrer-Policy controls what your page sends to others. It does not stop another site from receiving a referrer through other means, and it does not protect data in the URL from browser history or server logs. Avoid placing secrets in URLs in the first place.

## 2. Technical Internals

### 2.1 Setting the Policy

```http
Referrer-Policy: strict-origin-when-cross-origin
```

Purpose: send full URLs within the same origin, only the origin to other sites, and nothing when navigating from HTTPS to HTTP. This is a balanced default for most applications. A stricter option is:

```http
Referrer-Policy: no-referrer
```

Purpose: never send a referrer. This maximizes privacy but can break analytics that depend on referrer data.

### 2.2 Decision Logic

```mermaid
flowchart TD
  NAV["A navigation or resource request occurs"] --> DOWN{" HTTPS to HTTP downgrade?"}
  DOWN -->|"Yes"| NOREF["Send no referrer"]
  DOWN -->|"No"| SAME{"Same origin?"}
  SAME -->|"Yes"| FULL["Send full URL, depending on value"]
  SAME -->|"No"| ORIGIN_ONLY["Send origin only, depending on value"]
```

The diagram shows the typical logic for a strict policy. Downgrades send nothing. Same-origin requests may include the full URL. Cross-origin requests include only the origin.

### 2.3 Element and Document Controls

An individual link can override the document policy.

```html
<a href="https://partner.example.test/" rel="noreferrer">Partner site</a>
<img src="https://cdn.example.test/logo.png" referrerpolicy="no-referrer">
```

Purpose: suppress the referrer for one link or resource. `rel="noreferrer"` also opens the link without a `window.opener` relationship in some browsers. The `referrerpolicy` attribute applies to the element that carries it. Dependencies: browser support. Verification: inspect the outgoing request in a local proxy.

A meta element can set the document policy.

```html
<meta name="referrer" content="no-referrer">
```

Purpose: apply a policy without a header. The HTTP header takes precedence when both are present.

### 2.4 Interaction with Other Features

Referrer-Policy interacts with `window.opener` and link behavior. A link with `rel="noopener"` prevents the new page from accessing the opener, which is related to tabnabbing defenses in `[[Tabnabbing]]`. Referrer-Policy is about the URL sent, not the opener relationship.

## 3. Security Analysis

The main risk is disclosure through the `Referer` header. A password reset link such as `https://app.example.test/reset?token=abc` contains a secret in the URL. If the page loads an image from a third-party host, the browser may send the full URL as the referrer to that host, leaking the token. This is a realistic data leak.

A restrictive policy reduces the leak to the origin or nothing. `strict-origin-when-cross-origin` keeps useful analytics within the same origin while preventing cross-site disclosure of paths and query strings. `no-referrer` is stronger but may break integrations.

Referrer-Policy does not remove secrets from URLs. Tokens in URLs still appear in browser history, server logs, and proxy logs. The correct design keeps secrets out of URLs and uses a short-lived token in a POST body or a fragment. Referrer-Policy is a layer that limits additional spread.

The prerequisite for a strict policy is understanding which features need referrer data. Internal analytics may need full same-origin referrers. Cross-site single sign-on may need an origin referrer for validation. Test these flows in report or staging before enforcing.

Detection includes sending a test link to a local endpoint and inspecting the `Referer` header. Browser developer tools show outgoing headers. A security review should search for secrets in URLs regardless of the policy.

## 4. Practical Implementation

### 4.1 Nginx Configuration

```nginx
server {
    listen 443 ssl;
    server_name app.example.test;

    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
}
```

Purpose: apply the policy to all responses including errors. Dependencies: Nginx. Expected result: the header on every response. Verification: request a page and navigate to a local external endpoint that logs headers. Common error: setting the header only on successful responses.

### 4.2 Express Configuration

```javascript
const express = require('express');
const helmet = require('helmet');
const app = express();

app.use(helmet.referrerPolicy({ policy: 'strict-origin-when-cross-origin' }));

app.listen(3000, '127.0.0.1');
```

Purpose: set the header through helmet. The `policy` option takes a valid value string. Dependencies: Express and helmet. Expected result: the header appears. Verification: inspect with curl. Common error: passing an invalid value, which helmet rejects.

### 4.3 Inspecting the Referer Header Locally

Create a page at `origin-a.lab.test` that links to an endpoint at `origin-b.lab.test`. The endpoint logs the `Referer` header. Navigate with different policies and observe the values: full URL with `unsafe-url`, origin only with `strict-origin-when-cross-origin`, and absent with `no-referrer`. All hosts are local lab names. No external site is contacted.

### 4.4 A Vulnerable and a Secure Link

Vulnerable code places a token in a URL and links to a third-party site from that page.

```html
<a href="https://third.example.test/">Leave</a>
```

Secure alternative suppresses the referrer and keeps the token out of the URL.

```html
<a href="https://third.example.test/" rel="noreferrer">Leave</a>
```

Purpose: show a targeted control. The secure version does not send the page URL to the third party. The deeper fix is to avoid the token in the URL entirely.

## 5. Advanced Topics

### 5.1 Choosing a Value

Use `no-referrer` when the site has no need for referrer data and wants maximum privacy. Use `strict-origin` when cross-site partners need only the origin. Use `strict-origin-when-cross-origin` as a balanced default. Avoid `unsafe-url` and `no-referrer-when-downgrade` in new deployments because they disclose more than necessary.

### 5.2 Deployment by Architecture

A server-rendered application can set the header in middleware. A single-page application served from static hosting needs a header rule at the host or edge. A microservice architecture should set the policy at a central gateway so every response carries it. An application with embedded third-party frames should consider that those frames have their own policies.

### 5.3 Detection and Governance

Add a check that requests representative pages and asserts the header. Include a test that navigates to a local logging endpoint and verifies the sent value. Review code for secrets in URLs. Treat any token in a query string as a finding regardless of the referrer policy.

### 5.4 Worked Example: A Password Reset Leak

A password reset page uses a URL with a token in the query string and loads a font from a third-party content delivery network. With a permissive referrer policy, the font request carries the full reset URL to the CDN. The team changes the token to a short-lived value delivered in a POST body, sets `strict-origin-when-cross-origin`, and adds `referrerpolicy="no-referrer"` to third-party resources. A local test confirms that no path or query value is sent to the CDN.

### 5.5 Limitations

The policy applies to outgoing requests from the document. It does not control what a browser sends before the policy is known on the first response, though responses are parsed before subresources load. It does not protect URLs from history or logs. It is one privacy layer among many.

### 5.6 Detailed Value Selection Guide

Start from the data the application puts in URLs. If URLs never contain sensitive values, `strict-origin-when-cross-origin` preserves useful analytics while limiting disclosure. If URLs sometimes contain identifiers that are sensitive, move them out of the URL first and then use the same policy. If the site has no need for cross-site referrer data, `no-referrer` is the simplest choice.

`origin` sends only scheme, host, and port even to same-origin requests, which may break internal analytics. `same-origin` sends full URLs internally and nothing externally. `strict-origin` sends only the origin and nothing on downgrade. `unsafe-url` sends full URLs everywhere and should not be used in new designs.

### 5.7 Detailed Testing Procedure

Create a local logging endpoint that records the `Referer` header. From a test page, link to the endpoint in three ways: same-origin, cross-origin, and HTTPS to HTTP. Log the observed value for each policy. With `strict-origin-when-cross-origin`, the same-origin case should include the full path, the cross-origin case should include only the origin, and the downgrade case should send nothing. Repeat with `no-referrer` and confirm no header reaches the endpoint in any case.

Also test subresource requests such as images, because the policy applies to them as well as to navigations. All hosts are local lab names and no external service is contacted.

### 5.8 Deployment by Architecture

A server-rendered application can set the header in middleware for every response. A static site needs a host or edge rule. A single-page application that calls third-party APIs should combine the header with element-level attributes on links to external sites. An application with a single sign-on redirect should verify that the identity provider still receives the origin it expects.

### 5.9 Worked Example of a Search Term Leak

An internal search page uses a URL containing the search phrase. The page loads a font from a third-party host. With a permissive referrer policy, the font request carries the search phrase to that host. The team sets `strict-origin-when-cross-origin`, which sends only the origin to the font host, and adds `referrerpolicy="no-referrer"` to the font element. A local test confirms the path is absent from the outgoing request. They also consider whether the search phrase needs to be in the URL at all.

### 5.10 Summary

Referrer-Policy limits the URL information sent to other sites. Choose a value based on what URLs contain, set it explicitly, and test with a local logging endpoint. It reduces disclosure but does not remove secrets from URLs. Combine it with element-level controls and a design that keeps sensitive values out of addresses.

### 5.11 Detailed Interaction With CORS

A cross-origin request made with CORS may carry a `Referer` header depending on the policy. A server that uses the referrer for authorization decisions is making a fragile choice, because the value can be withheld. Authorization should use explicit tokens or headers. Referrer data is suitable for analytics, not access control.

### 5.12 Detailed Example of a Multi-Domain Flow

An application at `app.example.test` redirects to an identity provider at `login.example.test`, then back with a code. With `strict-origin-when-cross-origin`, the provider receives the origin of the application but not the path. That is sufficient for validating the request source. When the provider redirects back, the application receives the provider's origin. Neither side needs full paths. A stricter `no-referrer` would also work if both sides validate state parameters instead of referrers.

### 5.13 Summary of Trade-offs

A stricter policy improves privacy but can reduce analytics detail. A looser policy preserves detail but can leak URLs. Choose based on the data in URLs: if URLs contain anything sensitive, move it out first and then choose a strict policy. Set the header explicitly, test the outgoing values, and keep element-level overrides only where needed.

### 5.14 Detailed Audit of URLs

A referrer audit starts by listing every URL in the application that carries data in the path or query. Password reset tokens, invitation codes, search phrases, and object identifiers are common. For each, decide whether the value is sensitive. If it is, move it out of the URL into a POST body or a server-side session. Then set a referrer policy that would be safe even if a URL remained sensitive.

The audit also covers third-party resources loaded on those pages. A single font or image request can carry the full page URL to another host. Removing the third-party resource or adding an element-level `referrerpolicy` attribute limits that path.

### 5.15 Detailed Example of a Strict Configuration

A site with no analytics needs sets `Referrer-Policy: no-referrer` globally. A payment provider requires the origin for fraud checks, so the redirect link carries `referrerpolicy="origin"` on the element that initiates it. All other links and subresources send nothing. A local logging endpoint confirms that no path reaches any external host. The design is simple and easy to review.

### 5.16 Summary

Referrer-Policy controls outgoing URL disclosure. Set it explicitly, prefer strict values, and keep sensitive data out of URLs in the first place. Use element-level overrides only where a specific flow needs them. Test with a local logging endpoint in each supported browser.

### 5.17 Final Design Note

Referrer-Policy is a small header that limits a subtle but real leak. Set it globally, prefer strict values, and remove sensitive data from URLs so the policy is not the only defense. Test the outgoing header with a local endpoint. A design that does both is robust against both browser default changes and application mistakes.

### 5.18 Detailed Scenario: A Query Token Leak

A password reset page uses a URL with a token in the query string. It loads a stylesheet from a third-party host. With a permissive referrer policy, the stylesheet request carries the full URL and therefore the token. The team moves the token to a short-lived value in a POST body, sets `strict-origin-when-cross-origin`, and adds `referrerpolicy="no-referrer"` to the third-party stylesheet link. A local logging endpoint confirms that no path or query reaches the external host.

### 5.19 Detailed Scenario: An Analytics Requirement

An analytics provider needs the full referring URL within the same site to attribute campaigns. The team sets `strict-origin-when-cross-origin`, which preserves full same-origin URLs and sends only the origin elsewhere. The provider still receives what it needs on same-site pages. For cross-site traffic the team accepts coarser data in exchange for privacy. They document the trade so a future request to use `unsafe-url` is evaluated against it.

### 5.20 Review cadence

Review the policy when the application adds URLs that carry data. A new password reset or invitation flow must not reintroduce secrets into addresses. Re-test the outgoing header after an edge configuration change, because a proxy can drop or override it. Keep the chosen value and its justification in the header checklist.

### 5.21 Closing note

The Referer header was designed for analytics and has become a privacy liability. Referrer-Policy lets a site choose how much to reveal. A strict value plus clean URLs is a small change with a clear benefit. Test the outgoing header rather than trusting the documentation of a browser default.

### 5.22 Final reminder

Keep secrets out of URLs and set a strict referrer policy. The first fix removes the data; the second limits what remains. Both are small changes that pay off every time a user follows a link.

### 5.23 Closing summary

Set the header, clean the URLs, and test the outgoing value. Three small steps that turn a subtle leak into a controlled behavior.

## 6. Common Mistakes and Misconceptions

Assuming modern browser defaults are enough. Set the header explicitly.

Using `unsafe-url` defeats the purpose of the header.

Believing the header removes tokens from URLs is wrong. Fix the URLs.

Expecting the header to control `window.opener` is wrong. Use `rel="noopener"`.

Setting the header only on HTML pages leaves other responses inconsistent.

## 7. Summary

Referrer-Policy limits the URL information sent in the `Referer` header. `strict-origin-when-cross-origin` is a balanced default; `no-referrer` is the strictest. The header can be set globally or per element. It prevents path and query leakage to other sites but does not remove secrets from URLs. The next note covers Permissions-Policy.

## References

- [Referrer Policy specification](https://www.w3.org/TR/referrer-policy/) — W3C. Accessed 2026-11-26.
- [Referrer-Policy header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referrer-Policy) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Referer header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referer) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Helmet referrerPolicy middleware](https://helmetjs.github.io/#referrer-policy) — Helmet contributors. Accessed 2026-11-26.
- [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/) — OWASP. Accessed 2026-11-26.
