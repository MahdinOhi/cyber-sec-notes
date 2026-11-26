---
title: HSTS
aliases:
  - HTTP Strict Transport Security
  - Strict-Transport-Security
tags:
  - web-security
  - web-fundamentals
  - https
  - headers
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HSTS

> [!info]+ Key idea
>
> HTTP Strict Transport Security, abbreviated HSTS, is a response header that tells a browser to use only HTTPS for a hostname for a defined period. It prevents downgrade attacks by making the browser upgrade requests before they leave the device, but it depends on one initial secure visit to take effect.

## 1. Introduction and Fundamentals

A server that offers HTTPS commonly accepts plain HTTP only to redirect visitors to the secure version. This redirect works in the normal case, but it leaves a window of vulnerability. An attacker who can intercept that first HTTP request can remove the redirect and keep the user on an insecure connection. This is a downgrade attack, an attempt to force a secure connection back to an insecure one.

HSTS closes that window. It is defined in RFC 6797. When a browser receives the `Strict-Transport-Security` response header over a secure connection, it records the hostname and remembers to use HTTPS only for that host. Future requests to the same host are upgraded locally by the browser, so there is no HTTP request for an attacker to intercept.

An important detail is that browsers honor the header only when it arrives over HTTPS. An attacker cannot inject HSTS by sending the header over plain HTTP, because the browser ignores it in that context. This is the bootstrapping problem: the policy must first be learned on a secure connection.

Key terms include downgrade attack (forcing a secure connection to a weaker one), max-age (the number of seconds the policy remains in effect), includeSubDomains (a directive that extends the policy to all subdomains), and preload list (a built-in browser list of HTTPS-only domains).

## 2. Header Syntax and Directives

The header has a simple structure. The following example sets a one-year policy for the host and its subdomains.

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

The `max-age` directive is required. It states how many seconds the browser should remember the policy. A value of 31536000 is approximately one year. The `includeSubDomains` directive is optional and applies the policy to every subdomain. A third directive, `preload`, signals that the site owner intends to submit the domain to the browser preload list.

The following diagram shows how the policy changes a future request.

```mermaid
flowchart TD
  A["User types example.com"] --> B{"HSTS policy stored?"}
  B -->|"Yes"| C["Browser upgrades to HTTPS locally"]
  B -->|"No"| D["Browser sends plain HTTP request"]
  D --> E["Server redirects to HTTPS"]
  E --> F["Secure response sets HSTS header"]
  F --> G["Browser stores policy for max-age seconds"]
  C --> H["Attacker has no HTTP request to intercept"]
```

In the diagram, a first visit without a stored policy goes out as HTTP and receives a redirect. The secure response stores the policy. On later visits, the browser upgrades the request before sending anything, so an attacker sees only HTTPS traffic.

## 3. Technical Internals

### 3.1 Browser Storage of the Policy

The browser keeps an HSTS list keyed by hostname. When a user types a URL or follows a link, the browser consults this list. If the host is present and the policy has not expired, the browser replaces `http://` with `https://` before performing DNS resolution and connection setup. The upgrade happens inside the browser, so no insecure network traffic is generated.

### 3.2 Interaction with Certificate Errors

HSTS makes certificate errors stricter. When a policy is active, a certificate problem becomes a hard failure; the browser does not offer the user an option to proceed. This prevents an attacker with a bad certificate from luring the user past a warning. It also means a legitimate certificate misconfiguration causes a complete outage until fixed.

### 3.3 The Preload List

The bootstrapping gap means a first visit can still be attacked. The preload list addresses this by shipping a list of HTTPS-only domains inside the browser. A site owner submits a domain that meets requirements, including a long max-age and the includeSubDomains directive. Once preloaded, even the very first request is upgraded. Removal from the list is slow, which is why submission must be considered carefully.

## 4. Security Analysis

### 4.1 Threats Addressed

HSTS primarily addresses an active network attacker who can modify plain HTTP traffic. Such an attacker might strip the redirect, rewrite page content, or inject scripts. HSTS removes the plain HTTP request from future visits, so the attacker has no opportunity.

HSTS also addresses accidental use of HTTP links. A page that contains an `http://` link to the same host will be upgraded by the browser when a policy is active.

### 4.2 Threats Not Addressed

HSTS does not protect the first request before the policy is learned. It does not protect subdomains unless `includeSubDomains` is set. It does not fix a compromised server or a server misconfiguration. It does not hide the hostname from observers. Students should treat HSTS as one control among several, alongside secure cookies and correct TLS configuration.

### 4.3 Risks of Deployment

Enabling HSTS with a long max-age is a strong commitment. If the certificate later expires or the site cannot serve HTTPS, users are locked out for the duration of the policy. Starting with a short max-age and increasing it gradually is a common practice. Subdomain coverage must be audited before setting `includeSubDomains`, because an internal subdomain that only supports HTTP will break.

## 5. Practical Implementation

### 5.1 Setting HSTS in Nginx

The following configuration adds the header to HTTPS responses.

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```

Purpose: instruct browsers to remember the HTTPS-only policy for one year and apply it to subdomains. The `always` parameter ensures the header is added even on error responses. Dependencies: Nginx with an HTTPS server block. Security implication: audit all subdomains first. Common error: placing the directive only in the HTTP server block, where browsers ignore it. Verification: use `curl -I https://localhost/` in a lab and look for the header.

### 5.2 Setting HSTS in Express.js

Express.js is a web framework for Node.js. A small middleware function can set the header on every response.

```javascript
const express = require('express');
const app = express();

app.use((req, res, next) => {
  if (req.secure) {
    res.setHeader('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');
  }
  next();
});
```

Purpose: add the HSTS header only when the request arrived over HTTPS. The `req.secure` property is true for HTTPS connections. `res.setHeader` writes the header. Dependencies: Express.js and a TLS-enabled server. Expected behavior: HTTPS responses carry the header; HTTP responses do not. Security implication: setting the header on HTTP responses has no effect and should be avoided. Common error: running Express behind a proxy without trusting proxy headers, so `req.secure` is false. Verification: inspect response headers with curl in the lab.

### 5.3 Setting HSTS in Django

Django is a Python web framework with built-in security settings.

```python
SECURE_HSTS_SECONDS = 31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True
```

Purpose: enable HSTS through Django's security middleware. `SECURE_HSTS_SECONDS` sets max-age. `SECURE_HSTS_INCLUDE_SUBDOMAINS` adds the subdomain directive. `SECURE_HSTS_PRELOAD` adds the preload directive. Dependencies: Django with `SecurityMiddleware` enabled and `DEBUG = False`. Expected behavior: responses include the header when the request is secure. Common error: enabling these settings with `DEBUG = True` causes Django to skip them. Verification: use Django's `check --deploy` command and inspect a lab response.

### 5.4 A Vulnerable and Secure Header

The vulnerable case sets a very short max-age, so the policy expires quickly and downgrade protection disappears.

```http
Strict-Transport-Security: max-age=10
```

The secure case uses a long duration and explicit subdomain coverage after auditing.

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

Purpose: contrast weak and strong policies. A short max-age gives little lasting protection. The secure value covers subdomains and signals preload intent. Security implication: only add `preload` when ready for permanent inclusion. Verification: use browser developer tools to confirm the header and its value.

## 6. Advanced Topics

### 6.1 HSTS and Mixed Content

HSTS upgrades navigation to HTTPS but does not automatically fix mixed content, where an HTTPS page loads resources over HTTP. Browsers block active mixed content such as scripts. Site owners must update resource URLs to HTTPS. This topic connects to the rendering and security header discussions in `[[Content-Security-Policy-Overview]]`.

### 6.2 HSTS in Enterprises

Large organizations sometimes preload internal domains or distribute HSTS policies through browser management. A mistake can break many applications at once. Rollout plans usually start in monitoring mode, then move to short max-age, then to long max-age.

### 6.3 Interaction with Cookies

Cookies marked with the `Secure` attribute are sent only over HTTPS. HSTS and the Secure attribute reinforce each other. Session security is covered in `[[Authentication-and-Authorization-Layers]]`.

## 7. Common Mistakes and Misconceptions

Assuming HSTS protects the very first visit is wrong unless the domain is preloaded.

Setting the header over HTTP is ineffective because browsers ignore it in that context.

Enabling `includeSubDomains` without auditing every subdomain can cause outages.

Treating preload as easily reversible is a mistake; removal is deliberately slow.

## 8. Worked Example and Safe Rollout

Deploying HSTS safely is a process, not a single line of configuration. This section shows how to roll it out in stages, how to verify each stage, and how frameworks differ in their handling of the header.

### 8.1 A Staged Rollout

The table below shows a common progression. Each stage increases the duration so that a mistake is discovered before the policy becomes hard to reverse.

| Stage | max-age | includeSubDomains | Purpose |
|---|---|---|---|
| 1 | 300 | No | Confirm the header is present and HTTPS works |
| 2 | 86400 | No | Verify for one day across all clients |
| 3 | 31536000 | No | Commit to long-term HTTPS for the host |
| 4 | 31536000 | Yes | Extend to subdomains after a full audit |

At stage 1 a mistake expires in five minutes. At stage 4 a mistake can lock users out for a year. Never jump directly to the final stage on a domain you have not audited.

### 8.2 Verifying the Header with curl

The following command checks the header on a local HTTPS server.

```bash
curl -sSI https://localhost:8443/ | grep -i strict-transport-security
```

Purpose: confirm that the server emits the HSTS header and read its exact value. The `-s` flag silences the progress meter, `-S` keeps errors visible, and `-I` requests headers only. `grep` filters the output. Dependencies: curl and a lab TLS server. Expected output is one line beginning with `Strict-Transport-Security:`. This output is illustrative. Common error: running the command over plain HTTP produces no result, because the header is only meaningful on HTTPS. Verification: change the max-age and confirm the output changes.

### 8.3 Verifying HSTS in Django

Django applies HSTS only under specific conditions. The following management command reports deployment issues.

```bash
python manage.py check --deploy
```

Purpose: list security settings that are missing or unsafe in a Django deployment. The check reports warnings such as `SECURE_HSTS_SECONDS` being unset or `DEBUG` being true. Dependencies: a Django project with Django 3.0 or newer. Expected output is a list of warning identifiers and explanations. Common error: running the check with `DEBUG = True` causes HSTS settings to be ignored even when present. Verification: set the HSTS variables, set `DEBUG = False`, and confirm the warnings disappear.

### 8.4 A Vulnerable and Secure Express Middleware Order

Middleware order matters because a header set after a redirect may never be sent. The vulnerable example sets HSTS only on a route that precedes the redirect handler.

```javascript
const express = require('express');
const app = express();

app.get('/', (req, res) => res.redirect('https://localhost:8443/'));
app.use((req, res, next) => {
  res.setHeader('Strict-Transport-Security', 'max-age=31536000');
  next();
});
```

The secure example installs the header middleware before any route can respond.

```javascript
const express = require('express');
const app = express();

app.use((req, res, next) => {
  res.setHeader('Strict-Transport-Security', 'max-age=31536000');
  next();
});
app.get('/', (req, res) => res.redirect('https://localhost:8443/'));
```

Purpose: show that header-setting middleware must run before handlers that end the response. In the vulnerable version the redirect handler responds before the header middleware executes, so the header is missing. In the secure version every response passes through the middleware first. Dependencies: Express.js. Expected behavior: all responses carry the header. Common error: forgetting `next()` in middleware, which leaves the request hanging. Verification: use `curl -I` on several routes and confirm the header on each.

> [!note]+ HSTS is not a substitute for redirects
>
> HSTS protects returning visitors and preloaded domains. You still need a redirect on the plain HTTP site for the first visit and for clients that have not stored the policy.

## 9. Deployment Checklist

Use this list before enabling HSTS on a production host.

- Confirm that every served hostname responds over HTTPS with a valid certificate.
- Audit all subdomains if `includeSubDomains` will be set, including internal and staging hosts.
- Start with a short max-age and increase it only after a monitoring period.
- Add `preload` only when the domain meets the public preload requirements.
- Verify the header on error responses, not only on the home page.
- Keep a plain HTTP listener that redirects, so first-time visitors still reach HTTPS.
- Document a rollback procedure, even though browsers will remember the policy until max-age expires.

> [!warning]+ A preloaded domain is hard to remove
>
> Browser preload lists are designed to be stable. Removing a domain takes months and requires coordination with browser vendors. Treat preload as a permanent commitment.

A final operational point is worth remembering. HSTS is remembered per host, not per site. A user who visits `shop.example.com` does not automatically get a policy for `example.com` unless the header was sent on that host or `includeSubDomains` was set. Testing must therefore cover each hostname that users can reach, including aliases that redirect to a canonical name.

The policy also interacts with browser privacy modes. Some browsers keep HSTS state only for the normal session, while others persist it. A site should not rely on HSTS alone for its security posture. Transport protection comes from correct TLS configuration; HSTS adds downgrade resistance on top of that foundation.

## 10. Summary

HSTS instructs browsers to use only HTTPS for a hostname, preventing downgrade attacks after the policy is learned. The header carries a max-age and optional directives for subdomains and preload. The first request remains vulnerable unless the domain is on the preload list. Deployment requires careful auditing because a long policy is hard to reverse. HSTS works alongside secure cookies, correct TLS, and other headers as part of a layered defense.

## References

- [RFC 6797: HTTP Strict Transport Security (HSTS)](https://www.rfc-editor.org/rfc/rfc6797) — IETF. 2012. Accessed 2026-11-26.
- [Strict-Transport-Security](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [HSTS Preload List Submission](https://hstspreload.org/) — Google. Accessed 2026-11-26.
- [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/) — OWASP. Accessed 2026-11-26.
- [Django Security Middleware](https://docs.djangoproject.com/en/5.2/ref/middleware/#module-django.middleware.security) — Django Software Foundation. Accessed 2026-11-26.
- [Express.js security best practices](https://expressjs.com/en/advanced/best-practice-security.html) — Express.js. Accessed 2026-11-26.
