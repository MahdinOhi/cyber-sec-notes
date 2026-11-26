---
title: Content Security Policy Architecture
aliases:
  - CSP Architecture
  - Content Security Policy Model
tags:
  - web-security
  - browser-security
  - content-security-policy
  - xss
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Content Security Policy Architecture

> [!info]+ Key idea
>
> Content Security Policy (CSP) is a browser enforcement layer that limits which resources a page may load and which scripts may run. The server declares a policy, and the browser applies it while parsing and executing the page. CSP is a defense in depth control against cross-site scripting (XSS), not a replacement for safe output encoding.

## 1. Introduction and Fundamentals

A modern web page is a mixture of content from many places. The HTML may come from an application server. The scripts may come from a content delivery network (CDN, a distributed network of servers that serves copies of files close to users). The images, fonts, styles, and analytics beacons may come from yet other hosts. The browser loads all of these resources and executes the scripts with the full authority of the page's origin (the combination of scheme, host, and port that identifies a security principal). If an attacker can inject a script tag into the page, that script inherits the same authority. It can read the document, call the application with the user's cookies, and send data to an attacker-controlled server.

Cross-site scripting (XSS, the injection of attacker-controlled script into a trusted page) is one of the oldest and most common web vulnerabilities. The primary defense is correct output encoding and safe handling of untrusted data. Yet history shows that a single missed encoding point is enough to create a exploit. Content Security Policy exists to reduce the damage when such a mistake happens.

CSP is a declarative security policy delivered from the server to the browser. It answers questions such as: which hosts may supply JavaScript, which hosts may supply styles, may inline scripts run, may `eval` be used, which hosts may be framed, and where should violation reports be sent. The browser enforces these answers at the moment it tries to load or execute each resource. A resource that does not match the policy is blocked before it can execute.

> [!important]+ CSP is a second line of defense
>
> CSP does not fix the underlying injection bug. It limits what injected code can do. Treat output encoding, framework auto-escaping, and safe DOM APIs as the primary defense, and CSP as the control that catches the mistake.

CSP has evolved through three levels. Level 1 introduced the basic fetch directives such as `script-src` and `style-src`. Level 2 added source list keywords, `child-src`, `frame-ancestors`, and report-only mode. Level 3 added hashes and nonces with `strict-dynamic`, `worker-src`, `manifest-src`, the `report-to` directive, and dynamic fetch directives. Each level is supported to a different degree by different browsers, so a working policy must account for the deployed browser family.

The relationship to the same-origin policy (SOP, the browser rule that restricts how a document from one origin interacts with resources from another origin) is often confused. SOP controls reading across origins, for example whether JavaScript on one site can read the response body from another site. CSP controls loading and execution within a single document, for example whether a script from any host may be fetched and run at all. SOP is always on and is defined by the browser. CSP is opted into by the site and is defined by the site owner.

## 2. Architecture and Enforcement Pipeline

The CSP architecture has three parts: policy authoring and delivery, policy parsing, and enforcement. Understanding the flow explains where each control applies and where gaps can appear.

```mermaid
flowchart TD
  DEV["Developer writes a policy"] --> SERVER["Server stores policy"]
  SERVER --> HEADER["Server sends Content-Security-Policy header"]
  HEADER --> BROWSER["Browser receives response"]
  BROWSER --> PARSE["Browser parses directives into an internal policy"]
  PARSE --> CHECK["Browser checks each resource against the policy"]
  CHECK --> ALLOW["Allowed resource loads and executes"]
  CHECK --> BLOCK["Blocked resource is dropped"]
  BLOCK --> REPORT["Violation report sent to reporting endpoint"]
  ALLOW --> RENDER["Page renders"]
  REPORT --> RENDER
```

In the diagram, the developer writes a policy and the server stores it. On each response the server emits an `Content-Security-Policy` HTTP response header. The browser parses the header into an internal representation. As the page loads, the browser checks every resource request and every script execution against that representation. Allowed resources proceed. Blocked resources are dropped and, if reporting is configured, generate a violation report.

The delivery mechanism is normally an HTTP response header. A policy can also be placed in an HTML `<meta>` element, but that form has important limits described in `[[CSP-Delivery]]`. The authoritative and complete form is the HTTP header, because it applies to the whole document from the first byte and supports directives that `<meta>` cannot.

A policy is a list of directives separated by semicolons. Each directive has a name and a source list. For example:

```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://cdn.example.com; object-src 'none'
```

This header says: by default, load resources only from the page's own origin; allow scripts from the same origin and one named CDN; and allow no plug-in objects at all. The single quotes around `'self'` and `'none'` are required syntax. They are keywords, not host names.

The browser resolves each resource type through a fallback chain. If a specific directive such as `script-src` is present, it controls scripts. If it is absent, the browser falls back to `default-src`. This makes `default-src` the foundation of a sound policy. A few directives do not fall back to `default-src`, notably `base-uri`, `form-action`, `frame-ancestors`, and `report-uri`.

When a server sends more than one CSP header, or a header with more than one policy separated by a comma, the browser enforces all of them. A resource must satisfy every policy to load. Policies intersect; they do not merge into a looser union. This matters because a CDN or reverse proxy may add a policy on top of the application's own policy.

### 2.1 Source List Grammar

Each directive value is a source list (a space-separated set of expressions that describe allowed origins or behaviors). The browser matches a resource against every expression in the list, and a match on any one expression permits the resource. Understanding the expression types is essential before reading any real policy.

| Expression type | Example | Meaning |
|---|---|---|
| Keyword | `'self'` | The origin of the protected document, including scheme and port |
| Keyword | `'none'` | No sources at all; must appear alone |
| Keyword | `'unsafe-inline'` | Inline scripts or styles are allowed |
| Keyword | `'unsafe-eval'` | String evaluation functions such as `eval` are allowed |
| Host source | `https://cdn.example.com` | That host over HTTPS, using the default port |
| Scheme source | `https:` | Any host over HTTPS, subject to browser upgrade rules |
| Wildcard | `*.example.com` | Any subdomain of the named host |
| Port | `https://api.example.com:8443` | A specific host and port |
| Nonce source | `'nonce-rAnD0m...'` | Scripts or styles carrying the matching nonce attribute |
| Hash source | `'sha256-...'` | Inline content whose digest matches exactly |

Host sources can include a path, but the path is ignored for most fetch directives. They can also be written with a leading wildcard to cover subdomains. The `*` expression alone matches any origin except `data:`, `blob:`, and `filesystem:` schemes, which require explicit listing. Because `*` is broad, its use in `script-src` is a known weakness discussed in `[[CSP-Bypass-Concepts]]`.

The browser applies a matching algorithm. It compares the resource's origin scheme, host, and port against each expression. Scheme upgrades are permitted: a source of `http://example.com` also matches `https://example.com`. This reflects the fact that a site available over both schemes is the same administrative entity, though modern policy should simply require HTTPS.

Enforcement happens at several points. Fetch directives are checked when the browser issues a request for a subresource. Inline scripts and styles are checked before execution. Navigation directives are checked when the page submits a form or is embedded in a frame. The sandbox directive imposes restrictions on the page itself, similar to a sandboxed iframe.

> [!note]+ Policy scope is per document
>
> CSP is delivered with a response and applies to that document. A frame with its own response carries its own policy. A navigation to a new page replaces the policy with the new response's policy. This is why `frame-ancestors` belongs to the framed document, not the framing one.

## 3. Security Analysis

CSP targets a specific threat: attacker-controlled content reaching a position where the browser treats it as code or as a loadable resource. The root cause of XSS is untrusted data being interpreted as script. Output encoding fixes the root cause. CSP changes the execution environment so that even if untrusted data becomes a script tag, the browser refuses to run it.

The main threat CSP mitigates is script execution from an unexpected source. Without a policy, a page may load scripts from any host, run inline scripts, and call `eval`. An injected `<script src="https://attacker.example/x.js">` therefore works. With `script-src 'self'`, that tag is blocked. With a nonce-based or hash-based policy, even same-origin inline scripts are blocked unless they carry the correct nonce or match an approved hash.

CSP also limits data exfiltration. The `connect-src` directive controls where JavaScript may send network requests through `fetch`, `XMLHttpRequest`, or WebSockets. If an injected script cannot run, data theft is already blocked. If a legitimate script is compromised, `connect-src` can still restrict where stolen data may go. The `img-src` directive similarly blocks exfiltration through image beacons.

Other protections follow from specific directives. `object-src 'none'` disables plug-in content such as old Flash objects, which historically provided rich exploitation surfaces. `base-uri 'none'` prevents an attacker from injecting a `<base>` tag that rewrites all relative URLs to an attacker host. `frame-ancestors 'none'` prevents clickjacking by forbidding the page from being embedded. `form-action` limits where forms may be submitted, reducing the value of injected forms.

CSP has clear limits. It does not stop server-side vulnerabilities. It does not validate input. It does not protect data that a legitimate, already-authorized script chooses to expose. If a policy allows `'unsafe-inline'` in `script-src`, the core protection against injected inline script disappears. If it uses a host allowlist that includes a host with a JSONP endpoint or an open redirect, an attacker can sometimes turn an allowed host into a script delivery mechanism. These bypass classes are examined in `[[CSP-Bypass-Concepts]]`.

Another limitation is browser support and version drift. A directive unknown to a browser is ignored, not treated as a denial. This is by design so that new directives do not break old browsers, but it means a policy relying only on a new directive may protect modern browsers and do nothing for older ones. A sound policy combines modern nonce or hash controls with fallback directives such as `script-src 'self'` and `object-src 'none'`.

CSP also creates operational risk. A policy that is too strict can break legitimate scripts, styles, or embedded widgets. This is why rollout uses report-only mode first, described in `[[CSP-Report-Only]]`. The reporting pipeline is described in `[[CSP-Reporting]]`.

> [!warning]+ CSP is not a substitute for secure coding
>
> A strict policy cannot make an application safe if the server trusts client-side input, returns other users' data, or performs unauthorized actions on behalf of an attacker. Server-side authorization and output encoding remain mandatory.

## 4. Practical Implementation

This section shows how to read, write, and verify a basic policy in a local lab. All examples use localhost and dummy content. No output is presented as captured from a real system.

### 4.1 Reading a Policy with curl

`curl` is a command-line tool that sends HTTP requests and prints responses. The following command inspects the headers of a local page.

```bash
curl -sS -D - -o /dev/null http://127.0.0.1:8000/
```

Purpose: print only the response headers. The `-sS` combination suppresses progress but keeps errors. `-D -` writes response headers to standard output. `-o /dev/null` discards the body. Expected output is a status line and headers such as `Content-Type` and `Content-Security-Policy`. Common errors include "Connection refused" when no server listens on port 8000. Verification: start a local server with `python3 -m http.server 8000` first. A header containing `default-src 'self'` confirms the policy is delivered.

### 4.2 A Minimal Node.js Express Policy

Express is a Node.js web framework. The `helmet` middleware sets several security headers, including CSP. The following example sets a simple policy by hand so the mechanism is visible.

```javascript
const express = require('express');
const app = express();

app.use((req, res, next) => {
  res.setHeader(
    'Content-Security-Policy',
    "default-src 'self'; script-src 'self'; style-src 'self'; object-src 'none'; base-uri 'none'"
  );
  next();
});

app.get('/', (req, res) => {
  res.type('html').send('<h1>Lab page</h1><script src="/app.js"></script>');
});

app.listen(8000, '127.0.0.1');
```

Purpose: attach a CSP header to every response. `res.setHeader` writes the named header. `next()` passes control to the next handler. The route returns a small page that loads a same-origin script, which the policy allows. Dependencies: Node.js and Express installed in the lab. Security implication: a script from any other host would be blocked. Common error: writing the header with `res.send` instead of `setHeader` after the body has already been sent. Verification: run the server, then use the curl command from 4.1 and confirm the header is present, then add an external script tag and watch the browser console report a CSP violation.

### 4.3 A Python Flask Policy

Flask is a lightweight Python web framework. The same policy can be set through an after-request hook.

```python
from flask import Flask

app = Flask(__name__)

@app.after_request
def add_csp(response):
    response.headers['Content-Security-Policy'] = (
        "default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'none'"
    )
    return response

@app.route('/')
def index():
    return '<h1>Lab page</h1>', 200, {'Content-Type': 'text/html'}
```

Purpose: set CSP on every response. The `@app.after_request` decorator runs the function after a route returns, so the header is applied uniformly. Dependencies: Flask installed in a virtual environment. Expected behavior: every response carries the header. Verification: request the page with curl and inspect the headers. Common error: setting the header inside a route, which leaves other routes unprotected.

### 4.4 Observing Enforcement in Developer Tools

Open the lab page in a browser and open developer tools, then the Console tab. Inject a script from a disallowed host through a temporary HTML edit. The console prints a message beginning with "Refused to load the script" and names the violated directive. This is a local observation only. The Network tab shows the request as cancelled. These messages confirm the browser is enforcing the policy.

## 5. Advanced Topics

### 5.1 Trust Boundaries in the CSP Model

CSP divides resources into those the site explicitly trusts and those it does not. A host allowlist expresses trust in an entire origin, which is coarse: every script served by that origin is trusted. Nonces and hashes express trust in a specific script instance rather than an origin, which is finer. Strict CSP, described in `[[Strict-CSP]]`, uses the finer model because host allowlists have known bypasses.

The trust boundary also moves with document structure. An iframe creates a new document with its own policy. A `srcdoc` iframe inherits the parent policy in some cases. A `blob:` URL inherits the policy of the creator. These subtleties matter when an application embeds user content.

### 5.2 CSP and Cross-Origin Isolation

CSP interacts with the cross-origin isolation headers Cross-Origin-Opener-Policy and Cross-Origin-Embedder-Policy, covered in `[[Cross-Origin-Opener-Policy]]` and `[[Cross-Origin-Embedder-Policy]]`. Those headers create an environment where powerful features such as SharedArrayBuffer are available. CSP remains the control that decides which scripts run inside that environment. A page can be cross-origin isolated and still be vulnerable to XSS if its CSP is weak.

### 5.3 Browser Compatibility and Unknown Directives

When a browser encounters a directive it does not recognize, it ignores that directive and continues parsing the rest of the policy. This forward-compatible behavior lets standards evolve without old browsers refusing entire policies. It also means a directive that is new to a specification provides no protection in browsers that predate it. A deployment must know which browser versions its users have and choose controls that are supported across that set.

Sources that are unknown are treated differently from unknown directives. An unrecognized keyword in a source list, such as a value the browser does not understand, is ignored while other sources remain valid. For this reason a policy combining a nonce with a same-origin fallback protects both old and new browsers: old browsers ignore the nonce concept and keep the origin restriction, while new browsers apply the nonce restriction. This layering is a standard technique in strict policies.

Compatibility data is maintained by public browser support tables. Verify against current data before relying on a new directive, because support changes between releases.

### 5.4 Policy Maintenance at Scale

Large applications deploy CSP through configuration management and continuous integration. The policy is versioned alongside code. A build step can compute hashes of bundled scripts and inject them into the header, or a per-response nonce can be generated by the server. Automated checks, such as the CSP Evaluator, flag unsafe source expressions before release. Reporting endpoints collect violations in production so drift can be detected. These practices turn CSP from a one-time header into a maintained control.

## 6. Common Mistakes and Misconceptions

Assuming CSP removes the need for output encoding is the most dangerous mistake. CSP is a backstop. Applications must still encode and validate.

Believing that any CSP is better than none is too broad. A policy with `script-src 'self' 'unsafe-inline' *` provides little script protection while giving a false sense of safety. A weak policy can also break legitimate features, causing teams to disable it entirely.

Confusing CSP with CORS is common. CORS decides whether one origin may read a response from another origin. CSP decides what a page may load and execute. They solve different problems and are configured independently.

Forgetting that `frame-ancestors` and `sandbox` do not fall back to `default-src` leads to policies that appear protective but leave framing unrestricted. These directives must be written explicitly.

## 7. Summary

Content Security Policy is a browser-enforced declaration of which resources a page may load and execute. It is delivered primarily as an HTTP response header, parsed by the browser, and applied at fetch and execution time. Its main value is limiting XSS impact, supported by directives that block inline scripts, plug-ins, base tag hijacking, and framing. It is a defense in depth control with real limits, so it must be paired with secure coding. The next notes examine delivery methods, directives, nonces, hashes, strict policies, reporting, bypass concepts, misconfigurations, and Trusted Types.

## References

- [Content Security Policy Level 3](https://www.w3.org/TR/CSP3/) — W3C. Accessed 2026-11-26.
- [Content Security Policy (CSP)](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Content-Security-Policy header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Strict CSP](https://web.dev/articles/strict-csp) — Google Web Fundamentals. Accessed 2026-11-26.
- [Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Cross-site scripting (XSS)](https://owasp.org/www-community/attacks/xss/) — OWASP. Accessed 2026-11-26.
