---
title: Document Isolation
aliases:
  - Frame Isolation
  - Browsing Context Isolation
tags:
  - web-security
  - browser
  - frames
  - isolation
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Document Isolation

Document isolation is the set of browser rules that separate browsing contexts such as tabs, windows, and iframes. It works together with the Same-Origin Policy and process isolation to keep one document from controlling another. This note explains browsing contexts, frame access, sandboxed frames, navigation rules, and safe communication between documents.

> [!info]+ Key idea
>
> Each frame is a separate document with its own origin. Cross-origin frames cannot inspect each other's Document Object Model. The browser provides `postMessage` as the controlled channel for communication across that boundary.

## Fundamentals

### What a browsing context is

A browsing context is the environment in which a document is presented. A tab, a browser window, an iframe, and a popup are browsing contexts. Each has a document, a history, and a relationship to other contexts. The top-level browsing context is the main page; nested contexts are frames.

The Document Object Model (DOM) of a document is a tree of nodes. Script in one document can normally access the DOM of its own browsing context. Access to another context's DOM depends on origin comparison; see [[Same-Origin-Policy]].

> [!note+] Related notes
>
> [[Origin-Definition]] defines the origin used in comparisons. [[Site-Isolation]] explains where frames are placed in processes. [[DOM-Security-Browser]] covers dangerous document interfaces.

### Frame relationships

Frames form a tree. A parent frame contains child frames. A frame that opens another window becomes its opener. These relationships grant limited access even across origins.

- A parent can navigate a cross-origin child frame's location in some cases.
- A child can read `window.parent` and `window.top` as restricted proxies.
- An opener and an opened window can reference each other with limited properties.
- Same-origin frames have full access to each other's documents.

These rules are deliberate. They allow useful behaviour such as embedding a payment frame while preventing the host page from reading it.

### Terminology

- Top-level browsing context (the main document of a tab or window).
- Nested browsing context (a frame embedded in another document).
- Opener (the window that created another window).
- Sandboxed frame (an iframe with the `sandbox` attribute).
- Opaque origin (an origin that cannot be compared by value).
- Framebusting (script that tries to leave a frame; unreliable and discouraged).

## Technical internals

### Cross-origin frame access rules

When origins differ, a frame exposes only a small set of properties. The `WindowProxy` object allows access to `window`, `self`, `location` in limited write form, `close`, `focus`, `blur`, `frames`, `length`, `postMessage`, and a few others. Attempting to read `document` throws a security error.

The diagram below shows a page with a cross-origin frame and the allowed paths.

```mermaid
flowchart TD
  Parent["Parent document origin A"] --> Frame["Cross-origin frame origin B"]
  Frame --> Proxy["Limited WindowProxy"]
  Proxy --> Allowed["postMessage and navigation"]
  Proxy --> Blocked["document access blocked"]
  Parent --> Msg["postMessage with target origin"]
  Msg --> Child["Child validates event.origin"]
  Child --> Reply["Child replies with postMessage"]
  Parent --> Sandbox["iframe sandbox attribute"]
  Sandbox --> Opaque["Opaque origin and capability limits"]
```

Read the diagram as a boundary with a controlled door. Direct document access is blocked. Messaging is allowed when both sides specify and validate origins. The sandbox attribute can further restrict the frame's capabilities.

### The sandbox attribute

The `sandbox` attribute on an iframe applies restrictions to the embedded document. With no value, it blocks scripts, forms, popups, navigation of the top frame, and more. Specific tokens relax individual restrictions.

Common tokens include:

- `allow-scripts` permits JavaScript execution.
- `allow-forms` permits form submission.
- `allow-same-origin` lets the document keep its origin instead of receiving an opaque origin.
- `allow-top-navigation` permits navigation of the top-level context.
- `allow-popups` permits popup windows.

Combining `allow-scripts` and `allow-same-origin` on a same-origin frame effectively removes the sandbox, because the script can remove the attribute. Do not use that combination for untrusted content.

### Secure messaging with postMessage

The `postMessage` API sends a message to another window. The caller supplies a target origin. The receiver gets an event with `origin`, `source`, and `data`. Both sides must validate.

Rules for safe messaging:

1. Use an exact target origin, not `"*"`.
2. In the receiver, check `event.origin` against an allowlist.
3. Validate the shape and types of `event.data`.
4. Use `event.source.postMessage` with `event.origin` for replies.
5. Treat all message data as untrusted input.

### Navigation and frame control

A page can set `iframe.src` to navigate a child frame even when origins differ. This can be abused for clickjacking or unexpected navigation. Defenses include the `X-Frame-Options` response header and the Content Security Policy `frame-ancestors` directive. See [[A02-2025-Security-Misconfiguration]] for header configuration.

Framebusting scripts that try to break out of frames are unreliable. Use the standard headers instead.

## Security analysis

### Threat model

The attacker controls a document in one context and wants to read or control another context. Prerequisites are that the user loads both documents, such as through an embedded frame. Common attacks include clickjacking, frame-based phishing, and cross-frame script injection.

The attack surface includes frame navigation, messaging handlers, sandbox configuration, and opener relationships.

### Impact

- Clickjacking through transparent overlays.
- Theft of data from a same-origin frame if a page is embedded incorrectly.
- Unauthorized actions through messages accepted from any origin.
- Escape from a weak sandbox into the parent context.
- Tabnabbing through manipulation of an opener.

### Detection

1. Check that messaging handlers validate `event.origin`.
2. Search for `postMessage` calls with `"*"` as the target.
3. Confirm that untrusted frames use a sandbox without `allow-same-origin`.
4. Verify that sensitive pages set `X-Frame-Options` or `frame-ancestors`.
5. Review opener handling and set `noopener` on external links.

> [!warning]+ Safety boundary
>
> Test frame behaviour only in local pages. Do not frame or message real sites without authorization.

### Prevention principles

1. Keep sensitive documents out of cross-origin frames.
2. Use exact origins in all messaging.
3. Validate message data with a schema.
4. Apply the strictest sandbox that still allows the frame to work.
5. Set framing defenses on responses.
6. Use `rel="noopener"` for external links that open new windows.

## Practical implementation

### Vulnerable and secure message handlers

```javascript
// Vulnerable illustrative message handler for a local lab.
window.addEventListener("message", (event) => {
  document.getElementById("result").textContent = event.data.message;
});
```

```javascript
// Secure alternative with origin and schema validation.
const TRUSTED = "http://127.0.0.1:8000";

window.addEventListener("message", (event) => {
  if (event.origin !== TRUSTED) return;
  const data = event.data;
  if (!data || data.kind !== "update" || typeof data.message !== "string") return;
  if (data.message.length > 200) return;
  document.getElementById("result").textContent = data.message;
});
```

Explain the code. The vulnerable handler accepts data from any sender and writes it into the page. The secure handler checks the exact origin, validates the message shape and type, and limits length. Dependencies are a browser and a local page. Expected output is an update from the trusted origin and silence from others. Security implication: a message handler is an input boundary like any other. A common error is checking `event.source` instead of `event.origin`. Verify by sending a message from another local port.

### A safe sandboxed frame

```html
<iframe
  src="/untrusted-widget.html"
  sandbox="allow-scripts"
  referrerpolicy="no-referrer">
</iframe>
```

Explain the markup. The frame may run scripts but cannot access its parent, submit forms, or navigate the top page. It receives an opaque origin because `allow-same-origin` is absent. The referrer policy avoids leaking the parent URL. Expected output is a working widget with restricted capabilities. Security implication: sandboxing reduces what a compromised widget can do. A common error is adding `allow-same-origin` unnecessarily. Verify by attempting parent access from the widget and observing a block.

### Sending a message with an exact target

```javascript
// Parent page at http://127.0.0.1:8000.
const frame = document.getElementById("widget");
frame.postMessage({kind: "update", message: "hello"}, "http://localhost:8100");
```

Purpose: the call targets a specific origin. If the frame navigates elsewhere, the message is not delivered to the new origin. Dependencies are the parent and child pages. Expected output is a received message in the child. Security implication: exact targeting prevents leaking data to a navigated frame. A common error is using `"*"` for convenience. Verify by navigating the frame to another origin and confirming delivery stops.

## Advanced topics

### Out-of-process frames and isolation

Cross-site frames may run in separate renderer processes. The visual page is composited by the browser, but the documents do not share memory. Messaging still works through browser-mediated channels. [[Site-Isolation]] explains the process model.

### Clickjacking defenses

An attacker can overlay a transparent frame over a button and trick a user into clicking. The primary defense is to prevent framing. `X-Frame-Options: DENY` or `SAMEORIGIN` works in many browsers. The modern Content Security Policy directive `frame-ancestors 'none'` or `frame-ancestors 'self'` is preferred. Use both during migration.

### Tabnabbing and opener safety

A page opened with `target="_blank"` can sometimes navigate its opener to a fake login page. Add `rel="noopener noreferrer"` to external links. Modern browsers imply noopener for many cases, but explicit attributes remain good practice.

### Relationship to other categories

Document isolation supports [[A05-2025-Injection]] defense because cross-site scripting in one frame does not automatically spread to others. It supports [[A01-2025-Broken-Access-Control]] by limiting cross-site interaction. It is a browser layer, not a substitute for server authorization.

## Common mistakes and misconceptions

1. Treating `window.top` access as harmless. It enables navigation attacks.
2. Using `postMessage` without origin validation. This accepts messages from anyone.
3. Combining `allow-scripts` and `allow-same-origin` for untrusted content.
4. Relying on framebusting scripts instead of response headers.
5. Assuming cross-origin frames share a process. Site isolation often separates them.

## Summary

Document isolation separates browsing contexts so that cross-origin frames cannot inspect each other. Cross-origin frames expose a limited proxy. Secure messaging requires exact target origins and receiver validation. Sandbox attributes and framing headers add further protection. Process isolation complements these logical rules with physical separation.


## Review questions with worked answers

Question one. What is a browsing context? An environment that hosts a document, such as a tab, window, or iframe.

Question two. What can a parent do to a cross-origin frame? It can reference a limited proxy and in some cases navigate it. It cannot read the document.

Question three. What does an iframe sandbox without tokens block? Scripts, forms, popups, top navigation, and more. It also gives an opaque origin.

Question four. Why is combining allow-scripts and allow-same-origin dangerous? A same-origin script can remove the sandbox attribute from its parent, defeating the restriction.

Question five. What must a postMessage receiver check? The exact event.origin and the shape and types of the data.

Question six. Which header prevents a page from being framed? X-Frame-Options or the Content Security Policy frame-ancestors directive.

## Extended scenario: a widget integration

A page embeds a third-party widget in a sandboxed iframe. The widget needs script but not forms or top navigation. The developer sets sandbox to allow-scripts only. The widget receives an opaque origin. Communication happens through postMessage with exact origins on both sides. The page validates every message shape before acting.

A later change adds allow-same-origin because the widget needs storage. This expands the widget's power and should trigger a review. If the widget is same-origin with the parent, the combination effectively removes the sandbox. Use a separate origin for untrusted widgets.

```html
<iframe src="https://widget.lab.test/frame.html"
        sandbox="allow-scripts"
        referrerpolicy="no-referrer"></iframe>
```

Explain the markup. The sandbox permits script only. The referrer policy avoids leaking the parent URL. Expected output is a functioning restricted widget. Security implication: the narrowest sandbox is the safest. A common error is adding tokens to fix a symptom. Verify by attempting parent access from the widget.

## Extended scenario: clickjacking review

A sensitive page has no framing defense. An attacker overlays it in a transparent iframe and tricks a user into clicking. The fix is a response header. Use frame-ancestors in Content Security Policy and X-Frame-Options during migration. Test by attempting to frame the local page from another local origin.

## Extended scenario: opener safety

A link opens a new window with target blank. The new page can navigate its opener to a fake login. Add rel="noopener noreferrer". Modern browsers often imply noopener, but the explicit attribute is clearer. Review external links in templates.

## Extended scenario: messaging data validation

A message handler accepts any object with a message field and writes it to the DOM. Even with origin validation, a compromised trusted origin could send markup. Validate types and lengths, and use a safe sink. Treat messages as untrusted input from another context.

## Extended scenario: process placement

A cross-site frame may run in a different renderer process. The browser composes the visual page from several processes. Messaging crosses that boundary through browser-mediated channels. Direct object access is blocked both logically and physically. See Site Isolation for the process model.

## Final notes

Document isolation separates browsing contexts with logical rules and, for different sites, physical process boundaries. Use exact origins in messaging, narrow sandboxes, and framing headers. Do not rely on framebusting scripts.


## Final review notes

Frames are separate documents with their own origins. The parent can navigate some frames and send messages to them. It cannot read their documents when origins differ. These rules are logical and are reinforced by process separation for different sites.

The sandbox attribute adds capability restrictions. Use the narrowest set of tokens. Avoid combining allow-scripts with allow-same-origin for untrusted content. A same-origin script can remove the attribute and escape the restriction. Prefer a separate origin for untrusted widgets.

Messaging is the supported communication channel. Use an exact target origin and validate event.origin in the receiver. Validate the data shape and length. Use a safe sink when writing message data into the DOM. Add framing headers to sensitive pages so they cannot be embedded by an attacker.


## Extended Q&A for document boundaries

What is a top-level browsing context? The environment of the main document in a tab or window. It hosts nested contexts such as iframes. It has its own history and origin.

Can a parent read a cross-origin child's document? No. It receives a limited proxy object. Attempts to read the document throw a security error. This rule holds even when the frame is visually embedded in the same page.

Can a parent navigate a cross-origin child? In some cases yes. The policy permits limited location writes on a child frame. This is why framing defense headers matter. An attacker who can embed a page may try to navigate or overlay it.

What does a sandbox token allow? Each token relaxes one restriction. allow-scripts permits script. allow-forms permits forms. allow-same-origin keeps the document's origin. allow-top-navigation permits navigation of the top context. Add only what the widget needs.

Why is allow-scripts with allow-same-origin risky? A same-origin script can access the parent and remove the sandbox attribute. The document then runs unrestricted. For untrusted content, use a separate origin so this combination cannot remove meaningful protection.

What must a message receiver validate? The exact event.origin, the event.source if relevant, and the shape and types of the data. Validate length and allowed values. Write the result with a safe sink. A handler is an input boundary like any other endpoint.

Why use an exact target origin in postMessage? So that a message is not delivered if the frame navigates elsewhere. A wildcard target sends the data to whatever origin currently occupies the frame. That is a common source of data leaks.

What does referrerpolicy on an iframe do? It limits the referrer information sent when the frame loads resources. Use no-referrer for untrusted widgets to avoid leaking the parent URL.

## Extended scenario: a widget threat model

A page embeds a chat widget from a partner. The widget needs script and network access. It does not need forms, popups, or top navigation. The team sets sandbox to allow-scripts and places the widget on a separate origin. Messaging uses exact origins. The parent validates each message type with a schema.

A later request asks the widget to store a preference locally. The team considers adding allow-same-origin. They reject it and instead have the parent store the preference on the widget's behalf after validation. This preserves the boundary. Document the decision so a future developer does not reintroduce the token.


## Final note on frame boundaries

Frames are separate documents. Cross-origin frames expose only a limited proxy and cannot be read by the parent. The sandbox attribute adds capability restrictions and can give an opaque origin. Messaging with postMessage is the controlled channel, and both sides must validate origins and data.

Use framing headers on sensitive pages to prevent clickjacking. Add rel noopener to external links that open windows. Review any combination of allow-scripts and allow-same-origin for untrusted content. Process isolation reinforces these rules for different sites but does not replace them. Cite the WHATWG browsing context section, MDN for sandbox and postMessage, the W3C CSP specification, and OWASP, and record the access date.


## Closing paragraph

Frames are boundaries, not conveniences. A cross-origin frame is a separate document with limited exposure to its parent. Sandbox attributes add capability limits, and the visual embedding of a frame says nothing about trust. Use exact origins in messaging, validate every message, and add framing headers to sensitive pages. Process isolation reinforces these logical rules for different sites but never replaces them. The WHATWG standard defines the behavior, MDN documents the APIs, and OWASP gives defensive guidance. Record the access date for each source cited above.


## Last note on frame boundaries in practice

Frames are boundaries that a page can see but not cross. A cross-origin frame appears in the layout, yet its document is protected by origin rules. The parent receives a limited proxy object. It can send a message with a precise target origin and, in some cases, navigate the frame. It cannot read the frame's content. These mixed permissions often surprise developers who expect all cross-origin interaction to be blocked.

The sandbox attribute narrows what a frame can do. With no tokens it blocks scripts, forms, popups, and top navigation, and gives the document an opaque origin. Each token relaxes one capability. Adding allow-scripts and allow-same-origin together for a same-origin frame effectively removes the sandbox, because script can remove the attribute from the parent. Use a separate origin for untrusted widgets so that this combination cannot grant meaningful power.

Messaging is the deliberate channel. Use an exact target origin in the sender. Check event.origin and the data shape in the receiver. A handler without these checks accepts commands from any page. Framing headers such as frame-ancestors in Content Security Policy stop an attacker from embedding a sensitive page at all. Add rel noopener to links that open new windows. Process isolation reinforces these rules for different sites but never replaces them.

Cite the WHATWG browsing context section, MDN for iframe sandbox and postMessage, the W3C Content Security Policy specification, and the OWASP clickjacking defense cheat sheet. Record the access date for each source in the references above.

## References

- [WHATWG HTML Living Standard: Browsing contexts](https://html.spec.whatwg.org/multipage/browsers.html#browsing-contexts) — WHATWG. Accessed 2026-11-26.
- [MDN: Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) — Mozilla. Accessed 2026-11-26.
- [MDN: iframe sandbox](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe#attr-sandbox) — Mozilla. Accessed 2026-11-26.
- [MDN: Window.postMessage](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage) — Mozilla. Accessed 2026-11-26.
- [MDN: X-Frame-Options](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options) — Mozilla. Accessed 2026-11-26.
- [W3C Content Security Policy Level 3](https://www.w3.org/TR/CSP3/) — W3C. Accessed 2026-11-26.
- [Chromium Site Isolation](https://www.chromium.org/Home/chromium-security/site-isolation/) — Google. Accessed 2026-11-26.
- [OWASP Clickjacking Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Clickjacking_Defense_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
