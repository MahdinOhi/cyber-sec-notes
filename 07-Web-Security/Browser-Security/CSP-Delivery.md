---
title: Content Security Policy Delivery
aliases:
  - CSP Delivery
  - Delivering Content Security Policy
tags:
  - web-security
  - browser-security
  - content-security-policy
  - http-headers
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Content Security Policy Delivery

> [!info]+ Key idea
>
> A Content Security Policy reaches the browser through an HTTP response header or an HTML meta element. The header is the complete and authoritative form. Delivery choice affects which directives work, when enforcement starts, and how multiple policies combine.

## 1. Introduction and Fundamentals

A policy is only useful if the browser receives it before it needs to make a decision. The question "where does the policy come from" has two answers in practice. The first is an HTTP response header named `Content-Security-Policy`. The second is an HTML element of the form `<meta http-equiv="Content-Security-Policy" content="...">`. Both carry the same policy grammar, but they are not equivalent.

The HTTP header is attached to the response by the server, a reverse proxy, a content delivery network (CDN, a distributed network that serves cached copies of content), or a web application firewall. Because headers arrive with the response before the body is parsed, the browser knows the policy before it encounters any script tag. This gives the header complete coverage of the document.

The meta element lives inside the document body or head. The browser can only apply it after it has parsed that element. Anything that appears before the meta element is not governed by it. For this reason, a meta policy must be placed as early as possible inside `<head>`, and even then it cannot protect content in the head that precedes it.

Several directives are not honored in a meta element at all. The specification excludes `report-uri`, `frame-ancestors`, and `sandbox` from meta policies. A browser ignores those directives when they appear in a meta element. This is a frequent source of confusion, because the page appears to have a policy while the framing control silently does nothing.

> [!important]+ Prefer the HTTP header
>
> Use the HTTP response header for production policies. Reserve the meta element for cases where you cannot control server headers, such as a static file hosted on a platform that does not allow header configuration.

## 2. Technical Internals

### 2.1 Header Syntax and Placement

The header uses the standard HTTP field format. A simple example:

```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://cdn.example.com; object-src 'none'
```

The field name is case insensitive. The value is a semicolon-separated list of directives. Each directive has a name followed by source expressions separated by spaces. Whitespace around semicolons is ignored.

The header may appear more than once in a single response. It may also contain multiple comma-separated policies in a single field value. Both forms are valid. The browser treats each policy independently. A resource must satisfy all policies. This intersection behavior means that adding a second policy can only tighten, never loosen, the effective restrictions.

### 2.2 Meta Element Syntax

The meta form uses the `http-equiv` attribute to name the header and the `content` attribute to carry the value.

```html
<meta http-equiv="Content-Security-Policy"
      content="default-src 'self'; script-src 'self'">
```

The browser parses the `content` value with the same grammar as the header. The crucial difference is timing and the excluded directives listed above. A meta element cannot deliver a report-only policy either, because the `Content-Security-Policy-Report-Only` header has no meta equivalent.

### 2.3 Where Delivery Happens in the Stack

```mermaid
flowchart LR
  APP["Application code"] --> FRAMEWORK["Framework middleware"]
  FRAMEWORK --> WEB["Web server or reverse proxy"]
  WEB --> EDGE["CDN or edge layer"]
  EDGE --> CLIENT["Browser"]
  APP --> META["HTML meta element"]
  META --> CLIENT
```

The diagram shows two delivery paths. On the left, the application or its framework sets the header, a web server or reverse proxy may add or override it, a CDN or edge layer may add another, and the browser receives the combined set of headers. On the bottom, the application writes a meta element into the HTML, which reaches the browser as part of the document. In a layered deployment the same header can be set at several layers, and the browser enforces all copies that survive to the client.

### 2.4 Server and Framework Examples

Nginx is a web server and reverse proxy. The `add_header` directive writes a response header.

```nginx
server {
    listen 443 ssl;
    server_name app.example.test;

    add_header Content-Security-Policy "default-src 'self'; object-src 'none'; base-uri 'none'" always;
    add_header X-Content-Type-Options "nosniff" always;

    location / {
        proxy_pass http://127.0.0.1:3000;
    }
}
```

Purpose: attach a policy to every response, including error responses. The `always` parameter tells Nginx to add the header even on 4xx and 5xx responses. Without it, headers are omitted on error responses. `proxy_pass` forwards requests to a local application on port 3000. Dependencies: Nginx with a TLS certificate. Common error: placing `add_header` only inside a `location` block, which can cause inheritance problems. Verification: run `curl -sS -D - -o /dev/null https://app.example.test/` in a lab and confirm the header appears on both success and error responses.

Express is a Node.js web framework. The `helmet` middleware sets security headers with sensible defaults.

```javascript
const express = require('express');
const helmet = require('helmet');
const app = express();

app.use(helmet({
  contentSecurityPolicy: {
    useDefaults: true,
    directives: {
      'default-src': ["'self'"],
      'script-src': ["'self'"],
      'object-src': ["'none'"],
      'base-uri': ["'none'"]
    }
  }
}));

app.listen(3000, '127.0.0.1');
```

Purpose: install a CSP header through a maintained middleware rather than hand-writing strings. `useDefaults: true` keeps helmet's other safe defaults. The `directives` object overrides selected directives. Dependencies: `express` and `helmet` installed with npm. Security implication: relying on a maintained library reduces the chance of syntax errors. Verification: inspect response headers with curl. Common error: writing directive values with double quotes around keywords, which breaks the source expression; keywords need single quotes inside the header value.

Django is a Python web framework with built-in middleware.

```python
# settings.py
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    # ... other middleware ...
]

SECURE_CONTENT_TYPE_NOSNIFF = True
CONTENT_SECURITY_POLICY = {
    'DIRECTIVES': {
        'default-src': ("'self'",),
        'script-src': ("'self'",),
        'object-src': ("'none'",),
        'base-uri': ("'none'",),
    }
}
```

Purpose: configure CSP through Django settings so the framework emits the header consistently. The tuple values are source expressions. Dependencies: a Django version that supports the `CONTENT_SECURITY_POLICY` setting; older versions used the `django-csp` package instead. Verification: request a page and inspect headers. Common error: assuming the setting exists in an old Django version; check the installed version first.

### 2.5 Delivery Through Static HTML and Object Storage

When a site is served as static files from object storage, the origin may not allow custom response headers. The two options are a CDN rule that injects the header at the edge, or a meta element in the HTML. The edge rule is preferable because it restores complete coverage and supports all directives. The meta element is a fallback that loses `frame-ancestors`, `sandbox`, and reporting.

An edge injection rule typically matches a path pattern and appends the header to responses. The rule should apply to error documents as well as successful pages. If it applies only to HTML, API responses may carry no policy; that is usually acceptable, but it must be a deliberate decision because JSON endpoints often have different security needs.

### 2.6 Delivery in Development Versus Production

A common operational gap appears when the development server sets a policy but the production reverse proxy does not, or the other way around. This happens because different teams own different layers. To avoid it, store the intended policy in a single configuration source and have each environment read from it. Add an automated check that requests a representative page from each environment and asserts the presence of the expected header. Treat a missing header as a build failure rather than a warning.

### 2.7 Precedence and Conflicts

When a header and a meta element are both present, the browser applies both policies. They intersect. A resource must satisfy the header policy and the meta policy. This means a meta element cannot be used to loosen a header policy. It can only tighten it further.

When multiple layers emit the same header, the final set of headers on the wire determines the result. A proxy that appends a policy may surprise the application team. Conversely, a proxy that removes headers can silently disable CSP. Delivery must therefore be verified on the final response as seen by the browser, not at the application layer alone.

## 3. Security Analysis

Delivery choices create real security consequences. The most important is coverage. A meta element placed after a script tag does not protect that script. An attacker who can inject content into the head before the meta element can execute unrestricted script. The header avoids this gap because it is available before parsing begins.

The second consequence is directive loss. `frame-ancestors` delivered only in a meta element is ignored, so clickjacking protection disappears even though the page appears to carry a policy. A team may believe it is protected. The misuse is described further in `[[frame-ancestors]]` and in browser defense material such as `[[Clickjacking-Defenses]]`.

The third consequence is policy intersection. Multiple policies are often unintended. An application team sets one policy, and a platform team adds another. The result is stricter than either. This usually breaks resources rather than creating a vulnerability, but it can push teams to weaken policies until the page works, which can remove protections.

A fourth issue is header stripping. Reverse proxies and content delivery networks may be configured to drop response headers. If the CSP header is stripped, the page has no policy at all. Verification must happen at the client edge. This is why the practical section stresses inspecting the final response.

CSP delivery is also tied to caching. A cached response carries the headers it was stored with. If a policy is added but cached pages are served with old headers, users continue to receive the old policy until the cache expires. Cache behavior is covered in `[[Cache-Control-Headers]]`.

There is a fifth risk worth naming: misinterpretation of a stripped header as a working control. Security reviews often check application source code and find a CSP string there. Unless the final response is inspected, a configuration in the code may never reach the browser. This gap is especially likely when a content delivery network is configured to cache and rewrite responses. The only reliable verification point is the response as observed by the client, either through browser developer tools or a request from a machine outside the application network.

Delivery also interacts with service workers. A service worker can synthesize responses from its own cache, and those responses may carry headers different from the ones the network would have returned. For a page controlled by a service worker, verify the policy on both network responses and cache-derived responses. Service worker storage is examined in `[[Service-Worker-Storage]]`.

> [!warning]+ Report-only delivery is header only
>
> There is no meta element form for `Content-Security-Policy-Report-Only`. A report-only rollout must use the HTTP header. See `[[CSP-Report-Only]]`.

## 4. Practical Implementation

### 4.1 Comparing Header and Meta Policies in a Lab

Start a local Express server from the earlier example that sets a header policy of `default-src 'self'`. Add the following page served from the same server.

```html
<!doctype html>
<html>
<head>
  <meta http-equiv="Content-Security-Policy"
        content="default-src 'self'; script-src 'none'">
  <title>Delivery lab</title>
</head>
<body>
  <script src="/allowed.js"></script>
</body>
</html>
```

Purpose: observe that a meta policy with `script-src 'none'` blocks a same-origin script even though the header policy would allow it. The two policies intersect, so the stricter meta policy wins. Dependencies: a server that sets the header and serves this page. Expected result: the browser console reports that the script was blocked. Verification: remove the meta element and reload; the script now loads. This confirms intersection behavior.

### 4.2 Demonstrating the Meta Limitation

Create a page that uses only a meta element and attempts to forbid framing.

```html
<meta http-equiv="Content-Security-Policy" content="frame-ancestors 'none'">
```

Purpose: show that this directive is ignored in a meta element. Expected result: the page can still be framed. Verification: create a local parent page with an iframe pointing to the test page. The iframe loads successfully. Then deliver the same policy as an HTTP header and reload; the iframe is blocked. All pages are local files or localhost routes. No output is captured from a real deployment.

### 4.3 Inspecting Headers at the Edge

Use curl to see exactly what the client receives.

```bash
curl -sS -D - -o /dev/null https://app.example.test/ | Select-String -Pattern 'Content-Security'
```

Purpose: filter the response headers to show CSP headers. `Select-String` is a PowerShell cmdlet that matches text; it is used here because the environment is Windows. Dependencies: PowerShell and curl. Expected output: one or more `Content-Security-Policy` lines. Common error: seeing no output because a proxy stripped the header, or because the request went to the wrong host. Verification: compare with headers from the application server directly on `127.0.0.1`.

### 4.4 Verifying Meta Element Timing

Create two local pages. The first places a meta policy after a script tag. The second places it before.

```html
<!doctype html>
<html>
<head>
  <title>Meta timing lab</title>
</head>
<body>
  <script src="/probe.js"></script>
  <meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'none'">
</body>
</html>
```

Purpose: demonstrate that a meta element only affects content parsed after it. In this first page the script appears before the meta element, so it loads. In the second page the meta element is moved into the head before the script, so the script is blocked. Dependencies: a localhost server that serves `/probe.js`. Expected result: the console shows a CSP violation only for the second page. Verification: swap the order and reload. Common error: assuming the meta element is applied retroactively. It is not. This is a strong reason to prefer the response header. No output is captured from a real deployment.

### 4.5 Verifying Intersection with Multiple Headers

A test server can emit two headers.

```javascript
const express = require('express');
const app = express();

app.use((req, res, next) => {
  res.append('Content-Security-Policy', "default-src 'self'; script-src 'self'");
  res.append('Content-Security-Policy', "img-src 'none'");
  next();
});

app.get('/', (req, res) => res.type('html').send('<img src="/logo.png">'));
app.listen(8000, '127.0.0.1');
```

Purpose: show that two headers combine. `res.append` adds another value for the same header name instead of replacing it. The first policy allows same-origin scripts; the second forbids all images. Because policies intersect, the image is blocked. Verification: load the page and check the console. Remove the second header and the image loads. Common error: using `res.setHeader` twice, which replaces the first value; use `res.append` to keep both.

## 5. Advanced Topics

### 5.1 Delivery in Static and Serverless Deployments

Static sites hosted on object storage may not allow custom response headers at the origin. In that case teams use a CDN or edge worker to inject headers. The worker runs a small script at the edge that adds the header before the response reaches the browser. This restores complete coverage but introduces a new place where configuration can drift from the source repository. Store the header rule in version control alongside the site content.

### 5.2 Nonce Delivery and Caching

A nonce-based policy requires a fresh unpredictable value per response, described in `[[CSP-Nonces]]`. That conflicts with full-page caching: a cached HTML page carries a stale nonce, and scripts with the new nonce are blocked. Solutions include marking HTML as `no-store`, generating the nonce at the edge on each response, or moving to a hash-based policy that does not depend on per-response values. Cache-Control choices are discussed in `[[Cache-Control-Headers]]`.

### 5.3 Header Injection by Reverse Proxies

Reverse proxies such as Nginx and Envoy can inject headers centrally. This is useful for large estates where changing every application is slow. The proxy adds the header to every response in a defined route. The benefit is uniform enforcement. The cost is that the policy becomes detached from application code, so an application change that adds a new script may break without the proxy team knowing. Track the policy in version control and require coordination between the two teams when resources change.

A subtle problem arises with error pages generated by the proxy itself. These pages do not pass through the application, so an application-level header is absent. Ensure the proxy adds the header on error paths as well.

### 5.4 Migration Path

A safe migration moves through stages. First, set a permissive monitoring policy with the report-only header. Second, fix or remove resources that generate violations. Third, add the enforcing header while keeping the monitoring header. Fourth, remove reporting once violations are rare. Throughout, verify the final headers from the client side. This staged approach is covered in `[[CSP-Report-Only]]`.

## 6. Common Mistakes and Misconceptions

Assuming a meta element is equivalent to a header is the most common mistake. It is not, because of timing and excluded directives.

Placing a meta element late in the head is a related error. Any content parsed before the element is unprotected.

Expecting a second policy to loosen a first is wrong. Policies intersect. Teams sometimes add a broad policy hoping to allow a resource, but only the stricter policy takes effect.

Forgetting to verify at the edge allows a proxy or CDN to strip the header unnoticed. Always inspect the response the browser actually receives.

Using `res.setHeader` twice in Express replaces the earlier value. Use `res.append` when multiple policies are intended.

## 7. Summary

CSP is delivered primarily through the `Content-Security-Policy` HTTP response header, which gives complete coverage from the start of parsing. A meta element is a limited fallback that cannot carry `report-uri`, `frame-ancestors`, or `sandbox`, and applies only after it is parsed. Multiple policies intersect, so every delivered policy must be satisfied. Delivery can happen in application code, framework middleware, web servers, or edge layers, and must be verified on the final client response. The next notes explain the directive catalog and how to build a sound policy.

## References

- [Content Security Policy Level 3](https://www.w3.org/TR/CSP3/) — W3C. Accessed 2026-11-26.
- [Content-Security-Policy header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [The meta element and CSP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy#content_security_policy_in_a_meta_element) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Helmet middleware](https://helmetjs.github.io/) — Helmet contributors. Accessed 2026-11-26.
- [Django security middleware](https://docs.djangoproject.com/en/stable/ref/middleware/#module-django.middleware.security) — Django Software Foundation. Accessed 2026-11-26.
- [Nginx add_header directive](https://nginx.org/en/docs/http/ngx_http_headers_module.html#add_header) — Nginx. Accessed 2026-11-26.
- [Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
