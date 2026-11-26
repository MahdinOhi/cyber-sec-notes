---
title: Server-Side and Client-Side Rendering
aliases:
  - SSR and CSR
  - Server Rendering vs Client Rendering
tags:
  - web-security
  - web-fundamentals
  - architecture
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Server-Side and Client-Side Rendering

> [!info]+ Key idea
>
> Server-side rendering builds the HTML page on the server and sends it ready to display. Client-side rendering sends a small HTML shell and JavaScript that builds the page in the browser. The choice changes where data is exposed, where output encoding must happen, and which cross-site scripting defenses are needed.

## What Rendering Means

Rendering is the process of turning data and templates into the HTML that a browser displays. The question is where that process runs.

Server-side rendering (SSR) runs the rendering on the server. The server combines data with templates, produces complete HTML, and sends it. The browser can display the page as soon as the HTML arrives. Examples include Django templates, Jinja2, Ruby on Rails views, and server-rendered PHP.

Client-side rendering (CSR) runs the rendering in the browser. The server sends an HTML shell with little content and JavaScript files. The JavaScript fetches data through an application programming interface (API) and builds the page using the Document Object Model (DOM). Examples include React, Angular, and Vue single-page applications.

> [!note]+ Hydration
>
> Many modern applications combine both approaches. The server renders an initial page, and the browser then runs JavaScript that attaches behavior to the existing HTML. This step is called hydration. It aims to give fast first paint and rich interactions.

## History and Evolution

The early Web was entirely server-rendered. A request returned a full HTML document, and clicking a link loaded another document. Each navigation contacted the server.

As JavaScript engines improved, developers built richer interfaces. Ajax, which stands for Asynchronous JavaScript and XML, let a page fetch data without a full reload. Single-page applications (SPAs) took this further: the server sent one page, and JavaScript handled all navigation and rendering. This reduced latency after initial load but created new problems with search engine indexing, initial load time, and security.

The industry then moved toward hybrid approaches. Frameworks added server rendering, static generation, and hydration. Newer patterns such as islands architecture render most content as static HTML and hydrate only interactive components. React Server Components move some component rendering to the server. These designs try to balance performance, developer experience, and security.

## Architecture Comparison

The diagram shows the two request paths.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    participant API as API
    B->>S: Request page
    S->>S: Query data and render HTML
    S->>B: Complete HTML page
    B->>B: Display page

    B->>S: Request app shell
    S->>B: HTML shell and JavaScript
    B->>API: Fetch data
    API->>B: JSON data
    B->>B: Build DOM and display
```

In the SSR path, data is combined with templates on the server and the browser receives finished HTML. In the CSR path, the browser receives code, then fetches data and builds the page itself. Both paths can end with the same visible result, but the trust boundaries differ.

### Comparison Table

| Aspect | Server-side rendering | Client-side rendering |
|---|---|---|
| Where HTML is built | Server | Browser |
| Initial content | Present in first response | Absent until JavaScript runs |
| Data exposure | Data appears in HTML response | Data appears in API response |
| Main XSS risk | Unsafe template output | Unsafe DOM insertion |
| Caching | Full pages can be cached | APIs and shell cached separately |
| Search indexing | Straightforward | Requires prerendering or special handling |
| Server load | Higher rendering cost | Lower per page, higher API calls |

## Security Analysis

Rendering choices change the location of the output encoding boundary. Output encoding means converting data so it is treated as text rather than code in its destination context.

Server-side rendering risks:

- Template injection. If user input is inserted into a template as code rather than data, an attacker can execute server-side template expressions. This can lead to remote code execution in some frameworks.
- Unsafe template output. If a template disables automatic escaping, user data can become active HTML. This produces stored or reflected cross-site scripting (XSS).
- Data leakage in HTML. Because the server renders data into the page, private fields included in the template are visible in the response even if the user interface hides them.
- Server-side request forgery during rendering. Some server components fetch data from URLs supplied by configuration or input. If an attacker controls that URL, the server may contact internal services. See the SSRF notes in the Common Vulnerabilities chapter.

Client-side rendering risks:

- DOM-based XSS. JavaScript that writes untrusted data into dangerous sinks such as `innerHTML` can execute script. See [[JavaScript-Execution]] and the DOM sink notes in the Common Vulnerabilities chapter.
- Token exposure. If an application places access tokens in JavaScript-readable storage, any script on the page can read them.
- Over-trusting API responses. The browser assumes the API is honest. If the API reflects attacker input, the client must still encode it.
- Hydration mismatches. If server-rendered HTML and client-rendered output differ, the browser may repair the DOM in unexpected ways, sometimes enabling mutation-based XSS.

Prerequisites for SSR template injection include a template built from user input. For DOM XSS, the attacker needs input that reaches a dangerous sink. For data leakage, no exploit is needed; the data is simply present in the response.

Impact includes script execution in users' browsers, theft of cookies and tokens, and disclosure of private data.

Detection includes reviewing templates for disabled escaping, scanning JavaScript for dangerous sinks, and inspecting page source and API responses for sensitive fields.

Prevention and mitigation:

- Use template engines with automatic contextual escaping and keep escaping enabled.
- Never build templates from user input.
- Encode output for its context: HTML body, attribute, JavaScript, URL, and CSS each require different rules.
- Use safe DOM APIs such as `textContent` instead of `innerHTML` for untrusted data.
- Apply a Content Security Policy that restricts script sources. See [[Content-Security-Policy-Overview]].
- Avoid placing secrets in client-rendered pages or JavaScript-readable storage.
- Validate API responses as untrusted data even when they come from your own backend.

> [!warning]+ Framework escaping is contextual
>
> A template engine that escapes for HTML text may not be safe inside a JavaScript string or a URL attribute. Always check the context and use the framework's dedicated encoder.

Limitations include performance trade-offs. Server rendering consumes server CPU and can make caching harder when pages are personalized. Client rendering shifts work to the user's device, which varies widely in power.

## Practical Examples

The examples use local services and lab data.

### Example 1: Vulnerable and safe Jinja2 templates

```python
from jinja2 import Environment, select_autoescape

env = Environment(autoescape=select_autoescape(["html"]))

unsafe = env.from_string(
    "{% autoescape false %}<p>{{ comment }}</p>{% endautoescape %}"
)
safe = env.from_string("<p>{{ comment }}</p>")

payload = "<script>alert(1)</script>"
print("UNSAFE:", unsafe.render(comment=payload))
print("SAFE:", safe.render(comment=payload))
```

Purpose: the first template disables autoescaping, so the script tag appears as active HTML. The second keeps autoescaping, so the characters become text. Both use the trusted Jinja2 library.

Prerequisites: Python 3.11 and Jinja2 installed with `python -m pip install jinja2`.

Expected output is illustrative. The unsafe render contains a literal script tag. The safe render contains escaped characters such as `&lt;script&gt;`.

Security implications: disabling escaping turns user data into code. In a real application this produces XSS. Keep escaping enabled for HTML contexts.

Common errors: marking a value as safe with a filter such as `|safe` bypasses escaping. Use it only for trusted, sanitized HTML.

Verification: open both outputs in a local test page and confirm that only the safe version displays text.

### Example 2: Safe and unsafe client-side DOM insertion

```javascript
const untrusted = location.hash.slice(1);

// Vulnerable: interprets the value as markup.
document.getElementById("out").innerHTML = untrusted;

// Secure: inserts the value as text.
document.getElementById("out-safe").textContent = untrusted;
```

Purpose: `innerHTML` parses its value as HTML, so a crafted URL fragment can inject a script or an event handler. `textContent` writes plain text and cannot create elements.

Prerequisites: an HTML page with elements whose identifiers are `out` and `out-safe`, opened locally.

Expected output is illustrative: the first element interprets markup, the second displays it as text.

Security implications: prefer `textContent` whenever possible. If markup is genuinely required, sanitize it with a maintained library and a strict allowlist.

Verification: load the page with a fragment containing a harmless tag such as `<b>test</b>` and compare the two elements.

### Example 3: Comparing SSR and CSR responses with requests

```python
import requests

ssr = requests.get("http://127.0.0.1:8000/page", timeout=5)
api = requests.get("http://127.0.0.1:8000/api/page-data", timeout=5)

print("SSR contains title:", "Lab page" in ssr.text)
print("API content type:", api.headers.get("Content-Type"))
print("API body:", api.text[:120])
```

Purpose: the script fetches a server-rendered page and its data API. It checks that the HTML contains the title and that the API returns structured data.

Prerequisites: Python 3.11, requests, and a local application exposing both endpoints.

Expected output is illustrative: `SSR contains title: True`, `API content type: application/json`.

Security implications: inspect both responses for sensitive fields. Data present in either response is visible to the user, regardless of whether the interface shows it.

Common errors: a 404 means one of the endpoints is missing.

Verification: use browser developer tools to confirm that the same data appears in the Network tab.

## Advanced Topics

Streaming server rendering sends HTML in chunks as data becomes available. The browser can display parts of the page earlier. Security review must consider that headers and early HTML are committed before later errors occur, so an error cannot easily replace the whole response with a safe error page.

Islands architecture treats interactive components as small islands in a sea of static HTML. Only the islands need hydration, which reduces JavaScript and narrows the attack surface for DOM XSS. Static content remains ordinary escaped HTML.

React Server Components execute component code on the server and send a serialized description to the client. This reduces client JavaScript but introduces a new serialization boundary. Any data crossing it must be treated carefully, and server-only code must not be exposed to the browser.

Trade-offs include debugging complexity and framework churn. Security teams should focus on stable principles: encode output for context, treat all data crossing a boundary as untrusted, and enforce authorization on the server.

## Common Misconceptions

- Misconception: client-side rendering means the server does not need security checks. Correction: APIs need the same checks as pages.
- Misconception: server rendering prevents XSS. Correction: unsafe template output still produces XSS.
- Misconception: data hidden by CSS is secret. Correction: it is present in the response and visible to anyone who inspects it.
- Misconception: hydration changes the security model entirely. Correction: it adds a boundary but the same encoding rules apply.

## Worked Scenario: Adding a Comment Field Safely in Both Models

A team adds a comment feature to a lab application. A user submits a comment that contains `<script>` tags and a crafted URL. The team must handle it safely in two different rendering models.

In the server-rendered version, the comment is stored and later included in a Jinja2 template. The template uses `{{ comment }}` with automatic escaping enabled. The script tag is converted into text characters, so the browser displays it rather than executing it. A developer suggests using the safe filter because the comment seems harmless. The reviewer rejects this because stored data can change and because the same field may be rendered in different contexts. When the comment appears inside a JavaScript string in a script block, HTML escaping alone is insufficient. The team uses the framework's dedicated JavaScript encoder for that context.

In the client-rendered version, the API returns the comment as JSON. The React component inserts it with `{comment}`, which escapes by default. A developer tries to use `innerHTML` to preserve line breaks. The reviewer rejects this and suggests CSS whitespace handling or a sanitizer with a strict allowlist. The team also adds a Content Security Policy that disallows inline script, so even if a sink is introduced later, injected script cannot execute.

The team then checks data exposure. In the server-rendered page, the full comment object including the author's email is present in the HTML because the template iterates over all fields. The reviewer asks the template to select only the display name and body. In the client-rendered version, the API returns the same extra fields. Both paths are corrected, because hiding a field with CSS does not remove it from the response.

Finally, the team tests with curl and requests. They submit a benign tag such as `<b>test</b>` and confirm that both versions display it as text. They inspect the HTML and JSON responses for fields that should not be present. They reload with script disabled and confirm the server-rendered version still shows content while the client-rendered version does not. This difference is a performance and accessibility trade-off, and it also means the two versions have different security testing needs.

## Testing the Boundary in Both Models

A practical review treats rendering as a boundary test. The first question is where untrusted data enters. In server rendering, data arrives from request parameters, cookies, headers, and the database. Each value that reaches a template must be encoded for the template context. In client rendering, data arrives from API responses and browser locations such as the URL fragment. Each value that reaches the DOM must pass through a safe API or a dedicated encoder.

The second question is what the response contains before script runs. A server-rendered page contains the data in the initial HTML, so a reviewer can inspect it with curl. A client-rendered page contains little more than a shell, so the reviewer must inspect both the shell and the API response. Testing only the HTML shell of a client-rendered application misses the data entirely.

The third question is how errors behave. A template that throws an exception may include the offending value in an error page. A React component that receives an unexpected type may log it to the console. Both paths need the same care as the happy path. The reviewer checks a deliberately malformed parameter in each model and confirms that no active markup appears.

The fourth question is script execution policy. A Content Security Policy that disallows inline script blocks many injection paths in both models. In a server-rendered application it also blocks legitimate inline handlers, so the team may need to move them to external files. This is a worthwhile cost because it forces a clear separation of data and code.

The fifth question is progressive behavior. In server rendering, content is visible before JavaScript loads. In client rendering, content may not appear until script runs. This affects accessibility and also security testing: a scanner that does not execute script sees very little of a client-rendered page. Teams should use a browser-based tool for those parts and document the gap.

The reviewer records the same test payload in both models and compares where it is encoded. When the results differ, the difference is explained by context, not by assumption. This disciplined comparison prevents the common mistake of securing one rendering path while leaving the other open.

## Summary

Server-side rendering builds HTML on the server; client-side rendering builds it in the browser with data from APIs. Hybrid approaches combine both through hydration. The main security shift is where output encoding must happen and where data becomes visible. Keep template escaping enabled, avoid dangerous DOM sinks, enforce authorization on the server, and use a Content Security Policy. The next note covers static site generation, which moves rendering to build time.

## References

- [MDN Web Docs: Rendering](https://developer.mozilla.org/en-US/docs/Web/Performance/How_browsers_work) — Mozilla. Accessed 2026-11-26.
- [Jinja2 Documentation](https://jinja.palletsprojects.com/) — Pallets Projects. Accessed 2026-11-26.
- [React Documentation: DOM Components](https://react.dev/reference/react-dom/components) — Meta and React contributors. Accessed 2026-11-26.
- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [DOM-based XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based) — PortSwigger. Accessed 2026-11-26.
- [Astro: Islands architecture](https://docs.astro.build/en/concepts/islands/) — Astro. Accessed 2026-11-26.
- [Next.js: Server Components](https://nextjs.org/docs/app/getting-started/server-and-client-components) — Vercel. Accessed 2026-11-26.
