---
title: Content Security Policy Directives
aliases:
  - CSP Directives
  - CSP Source Lists
tags:
  - web-security
  - browser-security
  - content-security-policy
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Content Security Policy Directives

> [!info]+ Key idea
>
> A Content Security Policy is a set of directives. Each directive controls one resource type or behavior, and `default-src` provides a fallback for most fetch directives. Knowing which directives exist, which ones fall back, and which source expressions they accept is the core skill of writing a safe policy.

## 1. Introduction and Fundamentals

A directive is one instruction inside a Content Security Policy. The browser reads the policy as a list of directives and applies each one to a different part of page behavior. The analogy of a building access system is useful. One rule controls who may enter the front door, another controls who may use the lift, another controls who may access the server room. The policy is the complete rulebook, and each directive is one rule.

Directives fall into families. Fetch directives decide where subresources such as scripts, styles, images, and fonts may come from. Document directives impose restrictions on the document itself, such as `base-uri` and `sandbox`. Navigation directives control where the page may send users or forms, such as `form-action` and `frame-ancestors`. Reporting directives decide where violation notices go. A few directives, such as `upgrade-insecure-requests`, change how requests are made rather than where they may go.

The most important directive for a beginner is `default-src`. It is the fallback for most fetch directives. If a policy contains only `default-src 'self'`, then scripts, styles, images, fonts, media, and workers are all restricted to the same origin. Adding a more specific directive overrides the fallback for that resource type only. This is why a sound policy starts with a restrictive `default-src` and then adds narrow exceptions.

Not every directive falls back to `default-src`. The directives `base-uri`, `form-action`, `frame-ancestors`, and the reporting directives do not use the fallback. If these are omitted, no restriction is applied. A policy that looks strict but omits `base-uri` still allows an injected base tag to rewrite relative URLs.

Directives are separated by semicolons. A source list follows the directive name. A source list may contain keywords in single quotes, host expressions, scheme expressions, nonces, and hashes. The exact set of accepted expressions varies by directive. For example, `frame-ancestors` does not accept nonces or hashes, while `script-src` does.

> [!note]+ Keywords need single quotes
>
> In a policy value, keywords such as `self`, `none`, `unsafe-inline`, and `unsafe-eval` must be wrapped in single quotes. Writing `script-src self` is parsed as a hostname named "self" and does not have the intended effect.

## 2. Architecture of the Directive Set

### 2.1 Fetch Directives and Their Fallbacks

Fetch directives are evaluated when the browser requests a subresource. Each has a specific scope, and most fall back to `default-src` when absent.

| Directive | Controls | Falls back to `default-src` |
|---|---|---|
| `script-src` | JavaScript, including inline scripts and script workers | Yes |
| `style-src` | CSS stylesheets and inline styles | Yes |
| `img-src` | Images and favicons | Yes |
| `font-src` | Font files | Yes |
| `connect-src` | `fetch`, `XMLHttpRequest`, WebSockets, EventSource, beacons | Yes |
| `media-src` | Audio and video elements | Yes |
| `object-src` | Plug-in content such as `object`, `embed`, `applet` | Yes |
| `frame-src` | Nested browsing contexts loaded by `frame` and `iframe` | Yes |
| `worker-src` | Worker, SharedWorker, and ServiceWorker scripts | Yes |
| `manifest-src` | Web app manifest files | Yes |
| `child-src` | Deprecated; historically frames and workers | Yes |
| `default-src` | Fallback for the fetch directives above | Not applicable |

The fallback chain has an important exception in modern browsers. In Content Security Policy Level 3, `worker-src` falls back to `child-src`, then to `script-src`, then to `default-src`. `frame-src` falls back to `child-src`, then to `default-src`. This chain means a policy that sets `script-src` but not `worker-src` still restricts workers through `script-src` in supporting browsers. Older browsers may behave differently, so set explicit values for critical directives.

```mermaid
flowchart TD
  REQ["Browser requests a subresource"] --> TYPE{"What resource type?"}
  TYPE -->|"Script"| SS["Check script-src"]
  TYPE -->|"Style"| ST["Check style-src"]
  TYPE -->|"Image"| IM["Check img-src"]
  TYPE -->|"Other"| DS["Check the matching directive"]
  SS --> FB{"Is script-src present?"}
  FB -->|"No"| DEF["Fall back to default-src"]
  FB -->|"Yes"| EVAL["Evaluate source list"]
  DEF --> EVAL
  EVAL --> OK["Allowed"]
  EVAL --> DENY["Blocked and reported"]
```

The diagram shows the decision path. The browser identifies the resource type and selects the matching directive. If that directive is absent, it uses `default-src`. The source list is then evaluated. A match allows the resource. No match blocks it and can generate a report.

### 2.2 Document and Navigation Directives

Document directives impose restrictions that are not about loading a resource.

- `base-uri` restricts which URLs may appear in a `<base>` element. Setting `base-uri 'none'` prevents injected base tags from changing relative URLs.
- `sandbox` applies sandbox restrictions to the protected page itself, similar to a sandboxed iframe. It can disable scripts, forms, pop-ups, and same-origin access.
- `plugin-types` is obsolete and should not be used.

Navigation directives control where the page may go.

- `form-action` restricts the targets of form submissions. It does not fall back to `default-src`. Setting it to `'self'` prevents an injected form from posting data to an attacker host.
- `frame-ancestors` restricts which ancestors may embed the page in a frame, iframe, object, or similar element. It does not fall back to `default-src` and is covered in detail in `[[frame-ancestors]]`.
- `navigate-to` was proposed but was removed from the specification. Do not rely on it.

### 2.3 Reporting Directives

The `report-uri` directive names one or more endpoints that receive violation reports. It is deprecated in favor of `report-to` but is still widely supported. The `report-to` directive references a group defined by a `Reporting-Endpoints` or `Report-To` header. Reporting is described in `[[CSP-Reporting]]`. Neither directive falls back to `default-src`.

### 2.4 Source Expression Semantics in Detail

The source expressions accepted by a directive deserve closer study because small mistakes change the policy substantially.

A host source such as `https://cdn.example.com` matches that exact host over the named scheme. If no scheme is written, the browser uses the scheme of the protected document, then applies scheme upgrades. A host source with a leading wildcard, `*.example.com`, matches subdomains but not the apex domain itself. To cover both, list both expressions. A port may be appended; if omitted, the default port for the scheme is assumed, and a source written without a port also matches the default port of the upgraded scheme.

A scheme source such as `https:` matches any host using that scheme. This is extremely broad and is appropriate only for resource types where the origin of the content is not security sensitive, such as images. In `script-src`, a scheme source is effectively equivalent to no script restriction at all, because any HTTPS host may serve a script.

The keyword `'self'` matches the origin of the protected document. It includes the scheme, host, and port exactly. A page served from `https://app.example.com` cannot load scripts from `https://api.example.com` under `'self'`, even though both belong to the same organization. Teams often assume subdomains are included; they are not.

The keyword `'none'` matches nothing and must be the only expression in the source list. Writing `script-src 'none' 'self'` is invalid. The browser ignores the whole directive in that case, which may leave scripts unrestricted. Use `object-src 'none'` and `base-uri 'none'` as single-expression directives.

Nonce and hash sources are discussed in `[[CSP-Nonces]]` and `[[CSP-Hashes]]`. They are only meaningful in `script-src` and `style-src`, and in the element and attribute variants of those directives. A nonce in `img-src` has no effect.

The wildcard `*` matches every origin except the `data:`, `blob:`, and `filesystem:` schemes. Those must be listed explicitly if needed. Listing `data:` in `script-src` is dangerous because data URLs can carry executable script. Listing `blob:` is sometimes necessary for media or worker URLs but should be avoided for scripts unless the application controls all blob creation.

### 2.5 Special Directives

The `upgrade-insecure-requests` directive tells the browser to rewrite insecure HTTP subresource URLs to HTTPS before fetching them. It is useful during migration from HTTP to HTTPS. It does not guarantee that the destination serves HTTPS correctly, so it must be paired with correct server configuration.

The `block-all-mixed-content` directive blocks mixed content, meaning HTTP resources loaded by an HTTPS page. It is largely superseded by `upgrade-insecure-requests` and browser default behavior.

The `require-trusted-types-for` directive and the `trusted-types` directive form the Trusted Types feature, explained in `[[Trusted-Types-CSP]]`. They restrict dangerous DOM sinks so they accept only typed objects rather than arbitrary strings.

## 3. Security Analysis

Directive choice determines the strength of the policy. Three directives carry disproportionate weight.

The first is `script-src`. It is the primary control against XSS. A value of `'self'` allows any script served from the same origin. If an application hosts user-uploaded files on the same origin, or has a JSONP endpoint, that trust can be abused. A nonce or hash based value is stronger because it trusts specific scripts rather than an entire origin. The weakest setting is `'unsafe-inline'`, which permits inline scripts and removes most of the protection.

The second is `object-src`. Plug-in content has historically provided rich attack surfaces. Setting `object-src 'none'` is a low-cost, high-value protection. Many strict policies include it as a baseline.

The third is `base-uri`. Without a restriction, an attacker who can inject a `<base href="https://attacker.example/">` tag can redirect every relative script and image URL to their own host. Because `base-uri` does not fall back to `default-src`, it must be written explicitly.

Connectivity controls matter for data protection. `connect-src` limits where script code may send data. `form-action` limits where forms may submit. `img-src` limits where images may be loaded, which also blocks a simple exfiltration channel through image requests. Together these directives reduce the chance that a successful injection can move data out of the page.

Frame controls belong to two different directives with opposite directions. `frame-ancestors` controls who may embed this page, defending against clickjacking. `frame-src` controls what this page may embed, limiting the damage from injected iframe tags. Confusing the two is a common error.

Every directive has limitations. A source list that names a host trusts all content at that host. A scheme source such as `https:` trusts any host on HTTPS. A wildcard `*` is broader still. Reporting directives inform but do not prevent. `upgrade-insecure-requests` rewrites URLs but does not fix a server that cannot serve HTTPS. Understanding these limits prevents a policy from being stronger on paper than in reality.

The interaction with browsers that ignore unknown directives also matters. A policy that relies solely on a new directive may be inert in older browsers. Layering an origin restriction under a modern control provides a safety net.

## 4. Practical Implementation

### 4.1 Reading a Realistic Policy Piece by Piece

Consider the following header used by a hypothetical application.

```http
Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-A1B2C3D4E5F6'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; connect-src 'self' https://api.example.com; object-src 'none'; base-uri 'none'; form-action 'self'; frame-ancestors 'none'; report-uri /csp-report
```

Read it directive by directive. `default-src 'self'` restricts all fetch types not otherwise named to the same origin. `script-src` allows same-origin scripts plus scripts carrying the given nonce. `style-src` allows same-origin styles and inline styles; the `'unsafe-inline'` here is a deliberate concession that weakens style protection. `img-src` allows same-origin images and data URLs, which are inline encoded images. `connect-src` allows requests to the same origin and one API host. `object-src 'none'` blocks plug-ins. `base-uri 'none'` blocks base tag injection. `form-action 'self'` restricts form targets. `frame-ancestors 'none'` prevents framing. `report-uri` sends reports to a local path.

### 4.2 Testing Source List Matching with curl

A local server can return a policy and a page that requests several resources. The following Python Flask application serves the policy and a small HTML page.

```python
from flask import Flask

app = Flask(__name__)

POLICY = (
    "default-src 'self'; "
    "script-src 'self'; "
    "img-src 'self' data:; "
    "object-src 'none'; "
    "base-uri 'none'"
)

@app.after_request
def add_csp(response):
    response.headers['Content-Security-Policy'] = POLICY
    return response

@app.route('/')
def index():
    return '''
      <h1>Directive lab</h1>
      <img src="/logo.png">
      <img src="data:image/png;base64,AAAA">
      <script src="/app.js"></script>
    '''

app.run(host='127.0.0.1', port=8000)
```

Purpose: serve a page that uses a same-origin image, a data URL image, and a same-origin script. The policy allows all three. Dependencies: Flask installed in a virtual environment. Expected result: all resources load with no CSP console messages. Verification: change `img-src` to `'self'` only and reload; the data URL image is now blocked and the console names `img-src`. Common error: forgetting the semicolon between directives, which merges them into one broken directive. No output is captured from a real deployment.

### 4.3 Defining Reporting Endpoints

The following header defines a named endpoint and references it in the policy.

```http
Reporting-Endpoints: csp-endpoint="https://app.example.test/reports"
Content-Security-Policy: default-src 'self'; script-src 'self'; report-to csp-endpoint
```

Purpose: route violation reports to a named group. The `Reporting-Endpoints` header defines the group name and URL. The `report-to` directive refers to that name. Dependencies: the endpoint must exist and accept POST requests with JSON. Security implication: reports can contain document URLs and may include sensitive query values, so the endpoint must be protected and the data handled carefully. Verification: trigger a violation locally and check that the endpoint receives a request. Common error: a name mismatch between the header and the directive, which causes reports to be dropped.

### 4.4 A Policy That Separates Element and Attribute Scripts

Content Security Policy Level 3 allows a finer split between script elements and inline event handlers. The following policy permits a same-origin script file but forbids inline handlers.

```http
Content-Security-Policy: default-src 'self'; script-src-elem 'self'; script-src-attr 'none'; object-src 'none'; base-uri 'none'
```

Purpose: allow `<script src="/app.js">` while blocking `<button onclick="...">`. The `script-src-elem` directive controls script elements, and `script-src-attr` controls inline handlers. Dependencies: a browser that supports the Level 3 split directives. In older browsers the directives are ignored, so include `script-src 'self'` as a fallback if broad compatibility matters. Expected result: the external script runs, while an inline handler is refused with a console message naming `script-src-attr`. Verification: add a button with an `onclick` attribute and confirm it is blocked. Common error: assuming `script-src` still controls attributes once `script-src-attr` is present. It does not for supporting browsers.

### 4.5 Observing Directive Behavior in Developer Tools

Open browser developer tools and inspect the Network tab while loading the lab page. Each blocked resource shows a cancelled request. The Console tab states the violated directive and the blocked URL. Use these messages to confirm which directive controls a given resource. This is local observation only and does not involve any external system.

## 5. Advanced Topics

### 5.1 Directive Ordering and Redundancy

The order of directives does not affect enforcement. The browser collects all directives and applies them. Two directives of the same name in one policy are an error; the browser typically applies the first occurrence and ignores later ones. This makes a duplicate directive a silent mistake. Automated policy linters catch duplicates.

Redundant directives are common. A policy that sets `default-src 'self'` and also sets `script-src 'self'`, `style-src 'self'`, and `img-src 'self'` is not wrong, but the extra directives add no protection. Explicit directives are useful when documenting intent or when preparing to add an exception to one resource type later.

### 5.2 Dynamic Fetch Directives

Content Security Policy Level 3 introduced `script-src-elem`, `script-src-attr`, `style-src-elem`, and `style-src-attr`. These split element-based and attribute-based sources. `script-src-elem` controls script elements, while `script-src-attr` controls inline event handlers such as `onclick`. They fall back to `script-src`, then to `default-src`. This split lets a team allow stylesheets from a content delivery network while still forbidding inline style attributes.

Using these directives well requires understanding fallbacks in both directions. If `script-src` is present and `script-src-elem` is absent, element scripts use `script-src`. If `script-src-elem` is present, it controls element scripts and `script-src` no longer does for that context. Confusing this ordering leads to policies that appear stricter than they are.

### 5.3 Directive Sets for Common Architectures

A server-rendered application with no third-party scripts can use a compact policy: `default-src 'self'; object-src 'none'; base-uri 'nonce-based'`. A single-page application that calls a separate API needs `connect-src` to name the API host. An application that embeds a payment widget needs `frame-src` for the widget host and `frame-ancestors` to control its own embedding. Each architecture changes the source lists, but the baseline of restrictive `default-src`, `object-src 'none'`, and `base-uri 'none'` holds across all of them.

## 6. Common Mistakes and Misconceptions

Omitting `default-src` is a frequent mistake. Without it, any directive that is not explicitly written is unrestricted. A policy made only of `script-src` does nothing about images, styles, or connections.

Assuming every directive falls back to `default-src` is wrong. `base-uri`, `form-action`, `frame-ancestors`, and reporting directives do not. Write them explicitly.

Writing keywords without single quotes is a syntax mistake that silently changes meaning. Use a linter or a policy evaluator to catch it.

Using `frame-src` when `frame-ancestors` is intended reverses the protection. One controls what the page embeds; the other controls who embeds the page.

Relying on deprecated directives such as `plugin-types` or `navigate-to` creates a false sense of coverage. Remove them and use supported alternatives.

## 7. Summary

Directives are the building blocks of CSP. Fetch directives control resource loading and mostly fall back to `default-src`. Document and navigation directives such as `base-uri`, `form-action`, and `frame-ancestors` must be written explicitly. Reporting directives route violations. Source lists accept keywords, hosts, schemes, nonces, and hashes, and each directive accepts a subset. A sound policy begins with a restrictive `default-src`, adds `object-src 'none'` and `base-uri 'none'`, and narrows exceptions only where a real need exists. The next notes examine nonces and hashes as precise trust mechanisms.

## References

- [Content Security Policy Level 3](https://www.w3.org/TR/CSP3/) — W3C. Accessed 2026-11-26.
- [CSP directive reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy#directives) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [default-src directive](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/default-src) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [frame-ancestors directive](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/frame-ancestors) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [CSP Evaluator](https://csp-evaluator.withgoogle.com/) — Google. Accessed 2026-11-26.
- [Web Fundamentals: Content Security Policy](https://web.dev/articles/csp) — Google. Accessed 2026-11-26.
