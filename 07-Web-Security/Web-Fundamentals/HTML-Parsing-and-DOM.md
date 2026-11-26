---
title: HTML Parsing and DOM
aliases:
  - HTML Parsing and Document Object Model
  - DOM Construction
tags:
  - web-security
  - web-fundamentals
  - browser
  - dom
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HTML Parsing and DOM

> [!info]+ Key idea
>
> The browser parses HTML into a Document Object Model, a tree of nodes that script can read and change. The parser follows detailed rules for broken markup, so the tree can differ from the source text. Security bugs often come from that difference.

## 1. Introduction and Fundamentals

HTML (HyperText Markup Language) describes the structure of a web page using elements such as headings, paragraphs, and links. A browser receives HTML as text and must build an internal representation. That representation is the Document Object Model, abbreviated DOM.

The DOM is a tree. Each element becomes a node, and text becomes text nodes. Script can navigate the tree, change nodes, add new ones, and listen for events. The DOM is therefore the interface between the document and JavaScript.

Parsing is the process of converting text into the tree. HTML parsing is deliberately forgiving. If a tag is unclosed or nested incorrectly, the specification defines how the browser repairs the document. This tolerance made the web robust but creates security challenges, because a sanitizer that reasons about strings may disagree with the parser about the final tree.

Key terms include element (a named part of the document, such as `div`), attribute (a name-value pair on an element), node (an item in the DOM tree), text node (a node containing character data), tokenizer (the component that splits text into tokens), and insertion mode (a parser state that determines where a token is placed).

## 2. How Parsing Works

The following diagram shows the main stages of HTML parsing.

```mermaid
flowchart TD
  A["Character stream"] --> B["Tokenizer produces tokens"]
  B --> C["Tree builder places nodes"]
  C --> D["DOM tree"]
  D --> E["Script can modify the tree"]
  E --> F["Browser renders the result"]
  B --> G["Error recovery rules apply"]
  G --> C
```

In the diagram, the tokenizer converts characters into tokens such as start tags, end tags, and text. The tree builder places them into nodes according to insertion modes. When markup is invalid, error recovery rules decide placement. Script can then modify the tree before rendering.

### 2.1 Tokenization

The tokenizer reads characters and emits tokens. A start tag such as `<div>` produces a tag token with a name and attributes. Text between tags produces character tokens. The tokenizer handles quoted attributes and entity references such as `&amp;`.

### 2.2 Tree Construction

The tree builder uses a stack of open elements. Insertion modes change the rules depending on context, such as whether the parser is inside a table or a script. Some tags are automatically closed or moved. For example, a `<b>` tag inside a table may be moved outside the table by the parser.

### 2.3 Implicit Closure

Certain elements close automatically. A `<p>` element closes when a new block element begins. A list item closes when the next list item starts. A developer who writes code assuming explicit closure may be surprised by the resulting tree.

### 2.4 The DOM API

JavaScript accesses the tree through APIs such as `document.getElementById` and `querySelector`. Properties such as `innerHTML` return serialized markup, while `textContent` returns plain text. The difference matters for security because assigning to `innerHTML` invokes the parser again.

## 3. Technical Internals

### 3.1 Entities and Character References

HTML supports named entities such as `&lt;` and numeric references such as `&#60;`. The tokenizer decodes them into characters. An encoding mismatch between a sanitizer and the browser can allow an entity to be decoded at a different stage, changing the meaning.

### 3.2 Foreign Content

HTML documents can contain SVG and MathML, which have different parsing rules. A sanitizer that does not understand foreign content may allow markup that the browser interprets differently. This is a common source of mutation XSS.

### 3.3 Fragments and innerHTML

Assigning a string to `innerHTML` creates a document fragment using the HTML fragment parsing algorithm. The context element matters. Parsing `<td>` inside a `div` behaves differently from parsing it inside a `table`. A secure library accounts for context.

### 3.4 Mutation Observers

A `MutationObserver` reports changes to the DOM. It can detect when a third-party script inserts nodes. Observers are useful for debugging and for security tooling that watches for unexpected changes, though they run after the change has occurred.

## 4. Security Analysis

### 4.1 Threat Model

The attacker supplies markup that will be parsed. They may exploit error recovery to move content into a different context, use foreign content to bypass a filter, or rely on entity decoding differences. The goal is to have script execute where the application expected text.

### 4.2 Mutation XSS

Mutation XSS occurs when content that is safe before parsing becomes dangerous after the browser repairs it. A sanitizer may remove a script tag but leave markup that the browser restructures into a script context. Defenses include using sanitizers that follow browser parsing rules and re-parsing output before use.

### 4.3 DOM Clobbering

DOM clobbering uses named elements to overwrite global JavaScript properties. An element with `id="x"` can create `window.x`, which a script may mistake for a configuration object. The impact depends on how the application uses globals. Defenses include validating types and avoiding reliance on global names.

### 4.4 Detection and Prevention

Detection uses DOM inspection in developer tools rather than source review. Prevention includes contextual encoding, safe DOM APIs such as `textContent`, Trusted Types, and strict Content Security Policy.

## 5. Practical Implementation

### 5.1 A Vulnerable and Secure DOM Write

The vulnerable example assigns a string to `innerHTML`.

```javascript
document.getElementById("output").innerHTML = userInput;
```

The secure example writes text.

```javascript
document.getElementById("output").textContent = userInput;
```

Purpose: contrast parsing with text insertion. `innerHTML` invokes the HTML parser, so markup in `userInput` becomes nodes. `textContent` creates a single text node. Dependencies: a browser DOM. Expected behavior: a tag in the input is displayed literally in the secure version. Security implication: prefer text APIs unless rich markup is required. Verification: set `userInput` to a harmless tag string and inspect the DOM.

### 5.2 Inspecting the Parsed Tree

```javascript
const div = document.createElement('div');
div.innerHTML = '<table><b>test</b><tr><td>x</td></tr></table>';
console.log(div.innerHTML);
```

Purpose: observe how the browser moves a tag that is invalid inside a table. Dependencies: a browser console. Expected output is a serialized string with the bold element relocated. This output is illustrative. Verification: compare with the input string.

### 5.3 Using a Sanitizer

```javascript
import DOMPurify from 'dompurify';

const clean = DOMPurify.sanitize(untrustedHtml);
document.getElementById('body').innerHTML = clean;
```

Purpose: sanitize rich HTML with a maintained library before inserting it. `DOMPurify` removes dangerous elements and attributes. Dependencies: the DOMPurify package. Expected behavior: script tags are removed. Security implication: sanitizers must be kept updated because parser behavior evolves. Common error: writing a custom regex filter. Verification: pass a harmless script tag and confirm removal.

### 5.4 A Trusted Types Policy

```javascript
if (window.TrustedTypes && TrustedTypes.createPolicy) {
  const policy = TrustedTypes.createPolicy('default', {
    createHTML: value => DOMPurify.sanitize(value)
  });
}
```

Purpose: require that HTML sinks receive values created by a policy. Trusted Types makes `innerHTML` reject plain strings in enforcing mode. Dependencies: a browser with Trusted Types support. Expected behavior: an unlabeled string assignment is blocked. Security implication: this turns many DOM XSS sinks into hard failures. Verification: check console reports in report-only mode first.

## 6. Advanced Topics

### 6.1 Parser Differentials

A server-side sanitizer and a browser parser may disagree. Attackers exploit the gap by crafting input whose interpretation changes between stages. The reliable fix is to use the same parsing model or to re-parse sanitized output.

### 6.2 Shadow DOM

Shadow DOM attaches an isolated tree to an element. Styles and selectors do not cross the boundary by default. It helps component encapsulation but adds another tree that security tools must inspect.

### 6.3 Templates

The `template` element holds inert markup that is parsed but not rendered. Cloning its content inserts nodes without re-parsing strings, which is a safe pattern for repeated structures.

## 7. Common Mistakes and Misconceptions

Assuming the source equals the DOM is wrong. The parser repairs markup.

Believing `innerHTML` with a filter is safe invites parser differentials.

Thinking entities are decoded only once ignores contexts where decoding is repeated.

Overlooking DOM clobbering misses a subtle way to influence script behavior.

## 8. Worked Example: Reviewing a Comment Widget

### 8.1 The Data Path

A comment is sanitized on the server, stored, and inserted with `innerHTML` in the browser. The review checks whether the sanitizer's output is stable after parsing.

### 8.2 The Test

```javascript
const probe = '<svg><p><style><!--</style><img src=x onerror=alert(1)>';
console.log(DOMPurify.sanitize(probe));
```

Purpose: test a known class of mutation payload in a lab. The string mixes SVG, style, and comment syntax that parsers may treat differently. Dependencies: DOMPurify and a browser. Expected behavior: dangerous attributes are removed. This is illustrative; exact output depends on the library version. Security implication: sanitizer versions matter, so pin and update them. Verification: insert the sanitized output and inspect the DOM for script-capable nodes.

### 8.3 Review Checklist

- Is the output encoded for its context?
- Are HTML sinks limited to sanitized values?
- Is a parser-compatible sanitizer used?
- Is a CSP present as a second layer?
- Does testing inspect the DOM rather than the source?

> [!important+] Parse once, safely
>
> Every time a string is assigned to `innerHTML`, the parser runs again. Minimize re-parsing and use text APIs where possible.

## 9. Applied DOM Analysis

### 9.1 Observing Fragment Parsing

The fragment parsing algorithm depends on the context element. The following example shows that placing the same string in different elements produces different trees.

```javascript
const contexts = ['div', 'table', 'select'];
for (const tag of contexts) {
  const host = document.createElement(tag);
  host.innerHTML = '<option>x</option><td>y</td>';
  console.log(tag, '=>', host.innerHTML);
}
```

Purpose: compare how the parser handles the same markup inside different context elements. Dependencies: a browser console. Expected output is three different serialized strings. This output is illustrative. Security implication: a sanitizer that ignores context may produce output that becomes dangerous when inserted elsewhere. Verification: repeat with a tag that a sanitizer previously accepted.

### 9.2 Mutation Observer as a Diagnostic

```javascript
const observer = new MutationObserver(mutations => {
  for (const m of mutations) {
    if (m.type === 'childList') console.log('added nodes', m.addedNodes.length);
  }
});
observer.observe(document.body, { childList: true, subtree: true });
```

Purpose: record DOM changes after page load. `MutationObserver` reports changes asynchronously. Dependencies: a browser. Expected behavior: additions from script are logged. Security implication: unexpected additions may indicate injected script. Verification: add a node manually and confirm the log entry.

### 9.3 Safe Insertion Patterns

| Task | Unsafe API | Safer API |
|---|---|---|
| Add text | innerHTML | textContent |
| Add an element | innerHTML with string | createElement and appendChild |
| Clone markup | innerHTML from string | template.content.cloneNode |
| Rich HTML | raw innerHTML | Sanitizer then innerHTML |

### 9.4 Reviewing a DOM Sink

When reviewing code, search for assignments to `innerHTML`, `outerHTML`, `insertAdjacentHTML`, and `document.write`. Each is a parser invocation. Ask where the string came from and whether it was sanitized with a parser-compatible library.

```javascript
const name = decodeURIComponent(location.hash.slice(1));
document.getElementById('title').textContent = name;
```

Purpose: show a safe pattern for displaying URL-derived data. `decodeURIComponent` converts the encoded fragment to text. `textContent` inserts it as a text node. Dependencies: a browser. Expected behavior: markup in the fragment is displayed literally. Verification: set the hash to a harmless tag and inspect the DOM.

> [!warning+] Parsing is stateful
>
> The same token can produce different nodes depending on the open elements at that moment. Never reason about markup without its context.

## 10. Cross-Cutting Considerations

### 10.1 Why Error Recovery Exists

Early web pages were often malformed. Browsers that refused to render them lost users, so vendors developed tolerant parsers. The HTML specification later standardized that tolerance. As a result, the browser always produces a tree, even from broken input. Security tools that assume invalid input is rejected will disagree with the browser about what happened.

### 10.2 Sanitizer Design

A sanitizer must model the same tree the browser will build. A string-based filter that removes a known tag name can miss a variant that the parser reconstructs into the same node. The reliable approach parses input into a tree, removes disallowed nodes and attributes, serializes the result, and then parses again to confirm stability. If the second parse changes the tree, the output is not safe.

### 10.3 DOM Clobbering in Detail

An element with an `id` can create a named property on the window object. Code that reads a global variable may receive an element instead of the expected object. An attacker who can inject markup can set that id and influence later logic. The defense is to avoid relying on globals for configuration and to check types before using values.

### 10.4 Review Workflow

1. Identify every point where a string becomes nodes.
2. Record the context element for each fragment.
3. Trace the source of the string.
4. Confirm encoding or sanitization at that exact point.
5. Inspect the parsed DOM after a test input.
6. Repeat in a second browser engine.

### 10.5 Comparison of Insertion APIs

| API | Parses markup | Security note |
|---|---|---|
| textContent | No | Safe for plain text |
| insertAdjacentText | No | Safe for plain text |
| innerHTML | Yes | Requires sanitized input |
| insertAdjacentHTML | Yes | Requires sanitized input |
| createElement | No | Safe and explicit |

### 10.6 Template Safety

The template element holds inert content. Cloning its nodes inserts them without reparsing a string. This pattern is useful for repeated structures because it avoids a second parser invocation. It also makes the origin of each node explicit in code.

> [!note+] The DOM is the runtime truth
>
> Server-side checks operate on strings. The browser acts on the tree. Review both.

### 10.7 Practical Habits

Experienced developers treat every DOM write as a decision. They ask whether the destination expects text or markup, and whether the value has crossed a trust boundary. When markup is truly required, they use a library that parses and serializes with the same rules as the browser, then re-parse to confirm the result is stable.

Another habit is to minimize the number of times a string crosses into the parser. Building a tree with explicit element creation avoids reparsing and makes the code easier to review. It also removes ambiguity about context, because each node is created in a known parent.

These habits are small, but they compound. A codebase where DOM writes are rare and explicit is easier to audit than one where strings are concatenated into markup throughout the application.

## 11. Summary

HTML parsing converts text into a DOM tree using tokens, insertion modes, and error recovery. The resulting tree can differ from the source, which enables mutation XSS and DOM clobbering. Safe DOM APIs, maintained sanitizers, Trusted Types, and a strict Content Security Policy reduce risk. Inspection must focus on the parsed DOM.

## References

- [HTML Living Standard](https://html.spec.whatwg.org/multipage/) — WHATWG. Accessed 2026-11-26.
- [MDN: Document Object Model](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model) — Mozilla. Accessed 2026-11-26.
- [DOMPurify documentation](https://github.com/cure53/DOMPurify) — Cure53. Accessed 2026-11-26.
- [OWASP DOM-based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Trusted Types specification](https://w3c.github.io/trusted-types/dist/spec/) — W3C Web Application Security Working Group. Accessed 2026-11-26.
