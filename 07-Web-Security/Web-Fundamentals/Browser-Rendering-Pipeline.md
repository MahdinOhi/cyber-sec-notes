---
title: Browser Rendering Pipeline
aliases:
  - Rendering Pipeline
  - Critical Rendering Path
tags:
  - web-security
  - web-fundamentals
  - browser
  - rendering
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Browser Rendering Pipeline

> [!info]+ Key idea
>
> A browser turns HTML, CSS, and JavaScript into pixels through a sequence of stages: parsing, style calculation, layout, paint, and compositing. JavaScript can interrupt this pipeline, and security controls such as Content Security Policy act on what the parser is allowed to load.

## 1. Introduction and Fundamentals

When a browser receives an HTML document, it cannot display it directly. It must build internal models, calculate how elements fit on the screen, draw them into layers, and combine those layers into the final image. This sequence is the rendering pipeline, sometimes called the critical rendering path when discussing performance.

The main stages are parsing HTML into a Document Object Model, abbreviated DOM; parsing CSS into a CSS Object Model, abbreviated CSSOM; combining them into a render tree; computing geometry in a layout stage; drawing pixels in a paint stage; and combining layers in a compositing stage. JavaScript can run during and after these stages and can modify the DOM, which forces parts of the pipeline to run again.

Understanding the pipeline matters for security because many browser attacks target its stages. Cross-site scripting introduces script that the parser accepts. Style-based attacks can leak data through layout timing. Content Security Policy restricts which resources the parser may fetch, which stops many injections from becoming executable code.

Key terms include parser (a component that reads markup and builds a model), DOM (the tree representation of a document), CSSOM (the tree representation of styles), render tree (the subset of the DOM that will be displayed), layout (the calculation of positions and sizes), and reflow (repeating layout after a change).

## 2. The Pipeline Stages

The following diagram shows the flow from bytes to pixels.

```mermaid
flowchart TD
  A["HTML bytes"] --> B["Tokenizer and parser"]
  B --> C["DOM tree"]
  D["CSS bytes"] --> E["CSS parser"]
  E --> F["CSSOM tree"]
  C --> G["Render tree"]
  F --> G
  G --> H["Layout: compute geometry"]
  H --> I["Paint: draw into layers"]
  I --> J["Composite: combine layers"]
  J --> K["Pixels on screen"]
  L["JavaScript"] --> C
  L --> G
```

In the diagram, HTML and CSS are parsed separately into two trees. They are combined into a render tree, which is laid out, painted, and composited. JavaScript can modify the DOM and the render tree, causing later stages to repeat.

### 2.1 Parsing HTML

The browser reads bytes, decodes them into characters, and tokenizes them into tags and text. A tree builder converts tokens into DOM nodes. Parsing is tolerant of errors; the specification defines how broken markup is repaired. This tolerance is important for security because two parsers that repair differently can produce different trees.

### 2.2 Building the CSSOM

CSS rules are parsed into a tree of styles. The browser resolves which rules apply to each element through selector matching and the cascade. The result is a computed style for every element.

### 2.3 Render Tree and Layout

The render tree contains only nodes that will be displayed. Elements with `display: none` are omitted. Layout computes the size and position of each node based on the viewport and the box model. Changing a size can force a reflow of related elements.

### 2.4 Paint and Composite

Painting records the operations needed to draw each layer, such as filling a rectangle or drawing text. Compositing combines layers in the correct order, which allows the browser to reuse unchanged layers when only one part of the page moves.

## 3. Technical Internals

### 3.1 Blocking Behavior

CSS is render-blocking: the browser delays painting until the CSSOM is ready. JavaScript is parser-blocking when it is a synchronous script without `async` or `defer`, because the script may modify the DOM. External scripts also require a network fetch. These behaviors affect performance and create windows where the page is not yet interactive.

### 3.2 Speculative Parsing

While a script is blocked, the browser may scan ahead for other resources and start downloading them. This is a performance optimization. It does not execute the script early, so document order still matters.

### 3.3 Repaint and Reflow

Changing a color triggers a repaint. Changing a dimension triggers a reflow and then a repaint. Frequent reflows from JavaScript are expensive. Security implications appear when an attacker can force repeated layout work, causing denial of service in the tab.

### 3.4 Parser Differences

The HTML parser has detailed error recovery rules. A browser may move a malformed tag to a different position than a server-side sanitizer expects. This difference is the basis of mutation XSS, where content that looks safe before parsing becomes dangerous after the browser repairs it.

## 4. Security Analysis

### 4.1 Threat Model

The attacker controls part of the markup, CSS, or script that the browser parses. They may inject a script tag, use CSS to read values through timing, or craft markup that a sanitizer and browser parse differently. The impact ranges from script execution to data leakage.

### 4.2 Common Vulnerabilities

Cross-site scripting occurs when attacker data becomes script during parsing. DOM-based XSS occurs when script writes untrusted data into a sink such as `innerHTML`, causing the parser to run again on new markup. CSS injection can leak data when an attacker controls style attributes that select values through attribute selectors and network requests.

### 4.3 Detection and Prevention

Detection includes browser developer tools, which show the parsed DOM rather than the source. Prevention uses contextual output encoding, a strict Content Security Policy, Trusted Types for dangerous sinks, and sanitizers that follow the same parsing rules as browsers.

## 5. Practical Implementation

### 5.1 Observing the Parsed DOM

```html
<!doctype html>
<html>
  <body>
    <table><b>hello</b><tr><td>cell</td></tr></table>
    <script>console.log(document.body.innerHTML)</script>
  </body>
</html>
```

Purpose: demonstrate that the browser repairs invalid markup. A bold tag inside a table is moved by the parser. The script logs the resulting DOM. Dependencies: a browser and a local HTML file. Expected output is a console message showing the repaired structure. This output is illustrative. Security implication: server-side string checks may not match the final DOM. Verification: compare the source with the Elements panel in developer tools.

### 5.2 Measuring Pipeline Stages

```javascript
const observer = new PerformanceObserver(list => {
  for (const entry of list.getEntries()) {
    console.log(entry.name, Math.round(entry.duration));
  }
});
observer.observe({ type: 'paint', buffered: true });
```

Purpose: log paint timing entries from the browser. `PerformanceObserver` receives performance entries. The `paint` type reports first paint and first contentful paint. Dependencies: a browser with the Paint Timing API. Expected output is two entries with durations. Security implication: unexpected timing changes may indicate heavy script work. Verification: load a lab page and inspect the console.

### 5.3 A Vulnerable and Secure Script Tag

The vulnerable page inserts user data into a script block.

```html
<script>var name = "USER_DATA";</script>
```

The secure page loads a static script and passes data through a data attribute.

```html
<script src="/app.js" defer></script>
<div id="profile" data-name="Ada"></div>
```

Purpose: avoid mixing untrusted data into executable script. A static script file can be cached and protected by a Content Security Policy. Data is read from an attribute as text. Dependencies: a static script file. Security implication: a strict CSP can allow `/app.js` while blocking injected inline scripts. Verification: attempt to inject a script tag and confirm it is blocked.

### 5.4 Checking CSP Support in DevTools

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'
```

Purpose: show a policy that restricts scripts to the same origin. `default-src` is the fallback. `script-src` controls scripts. `object-src 'none'` blocks plugin content. Dependencies: a server that sends the header. Expected behavior: an injected inline script is blocked and logged in the console. Verification: check the console for a CSP violation report.

## 6. Advanced Topics

### 6.1 Render-Blocking and Security Trade-offs

Deferring scripts improves performance and reduces the window in which injected script can run during parsing. It is not a security control by itself, but it reinforces a CSP that disallows inline script.

### 6.2 Site Isolation and the Pipeline

Modern browsers isolate sites into separate renderer processes. The pipeline runs per frame within a process, and cross-site frames are separated. This limits the damage from a compromised renderer.

### 6.3 Cross-Origin Data Leaks

CSS and timing can leak information across origins in some conditions. Browsers add protections such as cross-origin resource policy and same-site cookie rules. These are examined in the Browser Security module.

## 7. Common Mistakes and Misconceptions

Believing the source matches the DOM is wrong. The parser repairs markup.

Assuming CSS is only cosmetic ignores its ability to trigger requests and leaks.

Thinking a script at the bottom of the page is always safe ignores that it still runs and can modify the DOM.

Treating CSP as a replacement for encoding is incorrect. It is a second layer.

## 8. Worked Example: Diagnosing an Injection

### 8.1 The Symptom

A page displays a user name, and a test string containing markup appears to be partially interpreted. The developer inspects the DOM.

### 8.2 The Diagnostic Steps

1. View the page source to see the raw response.
2. Open the Elements panel to see the parsed DOM.
3. Check the console for CSP or parser warnings.
4. Inspect the network panel for unexpected script requests.
5. Test the same input in a second browser to detect parser differences.

### 8.3 The Fix

Encode the value for HTML context and add a CSP.

```javascript
function escapeHtml(value) {
  return String(value).replace(/[&<>"']/g, ch => ({
    '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
  })[ch]);
}
```

Purpose: convert dangerous characters into entities so the parser treats them as text. Dependencies: JavaScript. Expected behavior: markup in a user name is displayed literally. Security implication: escaping must match the output context. Verification: repeat the original test string and confirm the DOM contains text nodes only.

> [!important+] Inspect the DOM, not the source
>
> The browser executes the parsed tree. Security review must look at what the parser produced.

## 9. Applied Pipeline Analysis

### 9.1 Tracing a Page Load

The following script records the timing of several pipeline stages. It uses browser performance APIs that are available in modern browsers.

```javascript
const observer = new PerformanceObserver(list => {
  for (const entry of list.getEntries()) {
    console.log(entry.name, Math.round(entry.startTime));
  }
});
observer.observe({ type: 'navigation', buffered: true });
observer.observe({ type: 'paint', buffered: true });
```

Purpose: log navigation and paint timing entries. `PerformanceObserver` receives entries as they are recorded. The `buffered` option includes entries from before the observer was created. Dependencies: a browser with the Navigation Timing and Paint Timing APIs. Expected output is illustrative timing values in milliseconds. Interpretation: a long gap between response end and first paint suggests heavy script or CSS work. Verification: load a lab page and inspect the console.

### 9.2 Layout Thrashing

Reading a layout property after writing a style forces the browser to recalculate layout synchronously. Repeating this in a loop is called layout thrashing.

```javascript
for (const el of elements) {
  el.style.width = '300px';
  const h = el.offsetHeight; // forces layout each iteration
  console.log(h);
}
```

Purpose: show a pattern that repeatedly forces layout. `offsetHeight` requires up-to-date geometry, so the browser must recompute after each write. Dependencies: a browser DOM. Expected behavior: slow execution on a large list. Security implication: an attacker who can trigger this pattern may degrade the page. Verification: compare timing with a batched version that reads all values before writing.

```javascript
const heights = elements.map(el => el.offsetHeight);
elements.forEach(el => { el.style.width = '300px'; });
```

Purpose: batch reads before writes so layout runs once. Dependencies: a browser DOM. Expected behavior: faster execution. Verification: compare with the previous loop.

### 9.3 Stages and Security Relevance

| Stage | Model produced | Security concern |
|---|---|---|
| Tokenizing | Tokens | Entity decoding differences |
| Tree building | DOM | Error recovery and mutation XSS |
| Style computation | Computed styles | Selector-based leakage |
| Layout | Geometry | Timing side channels |
| Paint and composite | Pixels | UI redressing |

### 9.4 Debugging Steps

1. View source to see the raw response.
2. Inspect the Elements panel for the parsed DOM.
3. Check the Network panel for unexpected resources.
4. Review the console for CSP and parser warnings.
5. Use performance recording to find long tasks.
6. Compare behavior in a second browser to detect parser differences.

> [!note+] Performance tools double as security tools
>
> The same measurements that find slow layout can reveal injected script or unexpected network activity.

## 10. Cross-Cutting Considerations

### 10.1 Frames and Independent Pipelines

Each frame in a page runs its own rendering pipeline. A parent document and a cross-origin iframe do not share a render tree, which is one reason isolation works. When a frame changes size, the parent may need to recompute layout. An attacker who controls framed content can trigger repeated resizes to force work in the parent. Browsers limit some of this behavior, but applications should avoid embedding untrusted content when it is not necessary.

### 10.2 Rendering and Trust

The pipeline assumes that the markup it receives is the markup the application intended. Injection breaks that assumption. When attacker-controlled text becomes a node, the browser treats it exactly like legitimate content. There is no marker that says a node came from a comment field rather than a template. This is why prevention must happen before the parser sees the data.

### 10.3 Denial of Service in the Tab

A page can be made unresponsive without network flooding. Large DOM trees, deeply nested elements, expensive selectors, and repeated layout reads all consume the main thread. An attacker who can inject markup may build a structure that is costly to lay out. Defenses include limiting the size and depth of user-generated content, avoiding unbounded nesting in rich text, and monitoring long tasks.

### 10.4 Observability Checklist

- Record first contentful paint and largest contentful paint.
- Watch for long tasks that delay input handling.
- Count DOM nodes after user content is inserted.
- Log CSP violations that block injected resources.
- Compare parsed DOM snapshots when a rendering bug is reported.

### 10.5 Relationship to Other Browser Controls

Same-Origin Policy determines which data a frame may read. Content Security Policy determines which resources the parser may fetch. Sandboxing limits what a compromised renderer can reach. The rendering pipeline sits beneath all three: it builds the page that those policies govern. A defect in parsing can undermine controls that assume a particular tree shape.

| Control | Acts on |
|---|---|
| Output encoding | Data before parsing |
| CSP | Resource loading during parsing |
| Same-Origin Policy | Reading across documents |
| Sandboxing | Process-level access |

> [!important+] The parser is a trust boundary
>
> Text crosses from data into structure at the parser. Encode before that crossing, and verify the result after it.

## 11. Summary

The rendering pipeline parses HTML and CSS into trees, combines them into a render tree, computes layout, paints layers, and composites them. JavaScript can modify the DOM and force stages to repeat. Browser error recovery can produce a DOM different from the source, which enables mutation XSS. Encoding, strict CSP, and DOM inspection are the practical defenses.

## References

- [HTML Living Standard: Parsing](https://html.spec.whatwg.org/multipage/parsing.html) — WHATWG. Accessed 2026-11-26.
- [MDN: Critical rendering path](https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/Critical_rendering_path) — Mozilla. Accessed 2026-11-26.
- [MDN: Paint Timing API](https://developer.mozilla.org/en-US/docs/Web/API/Paint_Timing_API) — Mozilla. Accessed 2026-11-26.
- [OWASP DOM-based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
