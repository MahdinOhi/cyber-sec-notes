---
title: postMessage Vulnerabilities
aliases:
  - Cross-Origin Messaging Flaws
  - Window Message Hijacking
tags:
  - web-security
  - browser-security
  - postmessage
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# postMessage Vulnerabilities

> [!info]+ Key idea
>
> The postMessage API lets windows from different origins exchange messages. It bypasses the Same-Origin Policy by design. Vulnerabilities appear when the sender targets the wrong origin or the receiver trusts a message without checking its source and shape.

## 1. Fundamentals

`window.postMessage` is a browser API for cross-origin communication. A page can send a JavaScript object to another window, including a window from a different origin. The receiving page listens for a `message` event and reads the data. This capability is essential for widgets, embedded payments, and single sign-on helpers.

The Same-Origin Policy blocks direct reads across origins but does not block these messages. The API moves a trust boundary into application code. The developer must decide which origins may send and receive data. Mistakes in that decision create cross-origin vulnerabilities.

Related concepts appear in [[Cross-Origin-Requests]] and [[Cross-Origin-Data-Leakage]]. This note focuses on the messaging API itself.

### Key terms

- Sender. The window that calls `postMessage`.
- Target origin. The origin the sender expects to receive the message.
- Receiver. The window that handles the `message` event.
- Source origin. The origin of the window that sent a message, available as `event.origin`.
- Wildcard. The string `"*"` used as a target origin, meaning any origin.

## 2. Technical internals

### Sending a message

```javascript
// Vulnerable send: any origin can receive the data.
otherWindow.postMessage({ token: "secret123" }, "*");
```

The second argument is the target origin. With `"*"`, the browser delivers the message to whatever origin currently occupies `otherWindow`. If navigation moved that window to an attacker page, the attacker receives the secret.

```javascript
// Secure send: name the exact expected origin.
otherWindow.postMessage(
  { token: "dummy-token" },
  "https://partner.example"
);
```

If the window is not at that origin, the browser does not deliver the message. The origin string must be exact, including scheme and port. Do not build it from user input.

### Receiving a message

```javascript
// Vulnerable receive: no origin check, data trusted blindly.
window.addEventListener("message", (event) => {
  document.getElementById("out").innerHTML = event.data.html;
});
```

An attacker page can obtain a reference to this window, for example by opening it as a popup or embedding it in a frame, then send a message containing markup. The receiver writes that markup to `innerHTML`, producing cross-site scripting in the receiver's origin. See [[DOM-Sinks]].

```javascript
// Secure receive: check origin and validate the shape of the data.
window.addEventListener("message", (event) => {
  if (event.origin !== "https://partner.example") return;
  if (typeof event.data !== "object" || event.data === null) return;
  if (event.data.type !== "theme") return;
  const allowed = ["light", "dark"];
  if (!allowed.includes(event.data.value)) return;
  document.body.dataset.theme = event.data.value;
});
```

The secure version checks three things: the sender origin, the data type, and the value against an allowlist. It also avoids `innerHTML` by writing to a data attribute.

### The source window check

`event.source` is a reference to the window that sent the message. For higher assurance, compare it with an expected window reference and compare `event.origin` with a stored expected origin.

```html
<!-- Reference an embedded partner frame instead of a popup. -->
<iframe id="partner" src="https://partner.example/helper"></iframe>
<script>
  const partnerWindow = document.getElementById("partner").contentWindow;

  window.addEventListener("message", (event) => {
    if (event.source !== partnerWindow) return;
    if (event.origin !== "https://partner.example") return;
    // Process the message only after both checks pass.
  });
</script>
```

The `contentWindow` property gives the expected window object. Comparing `event.source` with it rejects messages from other windows, even from the same origin. Keep the origin check as well, because a frame can navigate away.

### The null origin

A message from a sandboxed iframe without `allow-same-origin` has `event.origin` equal to the string `"null"`. An attacker can often obtain such a document, so accepting `"null"` is dangerous. Reject it unless your design specifically requires it and no alternative exists.

### Schemas and structured clone

`postMessage` uses the structured clone algorithm. It can carry objects, arrays, and typed arrays, but not functions. Attackers can still send objects with unexpected properties. Treat the data as untrusted input and validate a schema. Use a library such as Zod or a hand-written allowlist for small cases.

### Cross-origin confusion

A window's origin can change through navigation. If you check the origin at registration time but the window later navigates, a stored reference may point to an attacker page. Check `event.origin` on every message, not once. Also check `targetOrigin` on every send.

## 3. Security analysis

### Threat model

The attacker controls a page that can obtain a reference to a target window, through a popup, an iframe, or a frame chain. The attacker sends a crafted message to trigger an action in the receiver, or lures a trusted page into sending a message to the attacker's origin.

### Root cause

The API transfers data across origins, but application code does not verify who sent or received it. Trust is placed in the message rather than in the identity of the peer.

### Prerequisites for exploitation

- A reachable message handler, or a send call that uses a wildcard target.
- Missing or incorrect origin checks.
- A handler action with security impact, such as writing to the DOM, changing settings, or forwarding a token.
- For send-side attacks, a way to navigate the target window to the attacker origin.

### Impact

Cross-site scripting in the receiver, data leakage of tokens or messages, unauthorized actions triggered by forged messages, and confusion in single sign-on flows. When the receiver is a privileged page, the impact can be account takeover.

### Detection

- Search code for `postMessage` calls and list each target origin.
- Search for `message` listeners and verify that each checks `event.origin`.
- Test locally by sending a message from a different origin and observing whether it is accepted.
- Review uses of `"*"` and `"null"` in both send and receive paths.
- Check that handlers validate the shape of `event.data`.

### Defense layers

1. Always specify an exact target origin on send. Never use `"*"` for sensitive data.
2. Always check `event.origin` on receive, and reject `"null"` unless explicitly required.
3. Compare `event.source` with an expected window reference when possible.
4. Validate the message schema and use allowlists for values.
5. Never pass message data into dangerous sinks such as `innerHTML` or `eval`.
6. Use `targetOrigin` values stored as constants, never built from user input.
7. Prefer specialized APIs such as postMessage with MessageChannel for same-origin work and well-defined cross-origin protocols for partners.

### Limitations

Origin checks can be fooled if the origin string is compared loosely, for example with `includes` or `startsWith`. Use strict equality. A check on `event.origin` does not validate the data itself, so schema validation is still needed. Some legacy code uses `document.domain` tricks to relax origin boundaries; avoid this pattern.

## 4. Practical implementation

This local demo uses two ports on loopback so the origins differ. It shows a leak and a fix.

```html
<!-- receiver.html served on 127.0.0.1:8060 -->
<!doctype html><html><body>
<h1>Receiver</h1>
<pre id="out"></pre>
<script>
  // Vulnerable handler: accepts any origin and writes raw markup.
  window.addEventListener("message", (e) => {
    if (location.hash === "#vuln") {
      document.getElementById("out").innerHTML = e.data;
      return;
    }
    // Secure handler.
    if (e.origin !== "http://127.0.0.1:8061") return;
    if (typeof e.data !== "string") return;
    if (e.data.length > 100) return;
    document.getElementById("out").textContent = e.data;
  });
</script>
</body></html>
```

With `#vuln`, the handler accepts any message and uses `innerHTML`. Without the fragment, it checks the sender origin, the data type, and a length limit, then uses `textContent`.

```html
<!-- sender.html served on 127.0.0.1:8061 -->
<!doctype html><html><body>
<button id="send">Send message</button>
<script>
  const target = window.open("http://127.0.0.1:8060/receiver.html", "recv");
  document.getElementById("send").onclick = () => {
    // Secure target origin, no wildcard.
    target.postMessage("dummy message", "http://127.0.0.1:8060");
  };
</script>
</body></html>
```

The sender names the exact target origin. If the receiver window moves to another origin, the message is not delivered.

```bash
python -m http.server 8060 --bind 127.0.0.1 --directory ./lab_receiver
python -m http.server 8061 --bind 127.0.0.1 --directory ./lab_sender
```

Run the commands in two terminals. Open the sender page and click the button. Then add `#vuln` to the receiver URL and send again to see the unsafe path.

> [!note]+ Illustrative result
>
> The receiver prints a dummy string. No real secret is used. The markup path is shown only to explain the mechanism; do not aim it at any site you do not own.

## 5. Advanced topics

### PostMessage and single sign-on

Many embedded identity flows use messages to pass codes or tokens between an iframe and its parent. These handlers are high-value targets. Bind the expected origin to a configuration value, validate the message type and nonce, and never accept messages from `"null"`. OAuth implementation issues are covered in [[OAuth-Implementation-Mistakes]].

### MessageChannel

`MessageChannel` creates a dedicated port for communication between two windows. It does not remove the need for origin checks, because a port can be transferred to another document. It helps structure protocols with explicit message shapes.

### Cross-origin isolation effects

Cross-origin isolated pages have stricter rules for which documents can share a browsing context group. This can stop some messaging scenarios but also reduces exposure to cross-window attacks. See [[Cross-Origin-Opener-Policy]] and [[Cross-Origin-Data-Leakage]].

## Summary

postMessage is a deliberate hole in the Same-Origin Policy. Specify exact target origins, check `event.origin` and `event.source` on receive, reject `"null"`, and validate every message. Never route message data into dangerous sinks. Test with two local origins.

## Worked Case Study: The Payment Widget That Leaked a Token

A checkout page embeds a payment widget from a partner origin. The widget sends a message containing a one-time token to the parent page. The parent uses a wildcard target origin when replying because the partner URL contains a variable port during testing. Later, the widget frame navigates to an attacker page through an open redirect on the partner domain. The attacker receives the reply with the token.

```mermaid
sequenceDiagram
  participant P as Parent checkout page
  participant W as Partner widget frame
  participant A as Attacker page
  W->>P: Message with one-time token
  P->>W: Reply with wildcard origin
  W->>A: Frame navigates via open redirect
  P->>A: Reply now delivered to attacker
```

The fix is to store the exact partner origin as a constant and check `event.origin` on every message. The open redirect must also be fixed, but removing the wildcard removes the leak even if the redirect remains.

### Safe protocol design

Define a small message schema with a type field and a version. Validate both on receipt. Use an allowlist for type values and strict types for fields. Ignore unknown types instead of logging them into application logic. Keep the expected origin in configuration, never in a query string.

```javascript
const EXPECTED = "https://partner.example";

window.addEventListener("message", (event) => {
  if (event.origin !== EXPECTED) return;
  const data = event.data;
  if (!data || typeof data !== "object") return;
  if (data.version !== 1 || data.type !== "token") return;
  if (typeof data.value !== "string" || data.value.length > 64) return;
  handleToken(data.value);
});
```

This handler rejects a message at four points. Each check is cheap and independent. A payload that passes one check still fails the next.

## Detection and Testing

Add a local test that sends a message from a different origin and asserts that no handler action fires. Add a second test that sends the correct origin with an unexpected type and asserts that it is ignored. A third test should verify that a send call uses a constant origin and never `"*"`.

In production, log rejected messages with the observed origin and type, but do not log message values because they may contain secrets. Alert on a sudden variety of origins, which often indicates scanning.

### Common mistakes

- Comparing origins with `startsWith` or `includes`. Use strict equality.
- Accepting the `"null"` origin from a sandboxed frame.
- Checking `event.origin` once during setup instead of on every message.
- Building `targetOrigin` from a URL parameter.
- Assuming a trusted partner can never be navigated away.
- Passing message data into `innerHTML` or `eval`.

## Comparison With Other Cross-Origin APIs

|API|Reads other origin|Sender control|Main risk|
|---|---|---|---|
|postMessage|No, sends data|Target origin|XSS or data leak|
|CORS|Reads with permission|Allowed origins|Unauthorized data access|
|COOP|Removes references|n/a|Legacy popup flows|
|Same-Origin Policy|Blocks direct reads|n/a|None, it is the baseline|

postMessage is an intentional exception to the Same-Origin Policy. Treat every exception as a place where application code must re-create the boundary.

## Summary Table

|Check|Stops foreign sender|Stops malformed data|
|---|---|---|
|event.origin equality|Yes|No|
|event.source equality|Yes|No|
|Schema validation|No|Yes|
|Constant target origin|Yes for send|No|
|Safe sink choice|No|Yes for DOM sinks|

Use all five where the message carries security-relevant data.

## Extended Discussion

### Structured Clone Details

The structured clone algorithm copies data between realms. It supports most primitive types, plain objects, arrays, dates, regular expressions, maps, sets, and typed arrays. It does not clone functions, DOM nodes, or objects with prototype chains that carry behavior. A cloned object loses its prototype identity, so `instanceof` checks behave differently across origins.

Security validation must be explicit because the receiver cannot rely on a class to enforce shape. Check `typeof` for each field, check lengths, and compare values against allowlists. A payload with an unexpected extra property is not automatically dangerous, but it may indicate a probing attempt.

### Origin String Comparison

Origin strings include scheme, host, and port. Compare them with strict equality. A check such as `origin.includes("partner.example")` also accepts `partner.example.attacker.test`. A check with `startsWith("https://partner.example")` accepts `https://partner.example.evil.test`. These are common bypasses in real findings.

Store the expected origin as a constant. If a partner uses multiple origins, store a `Set` and check membership. Avoid building the expected value from the current URL or from a message field.

### targetOrigin Semantics

The second argument of `postMessage` is not an allowlist. It is the exact origin the browser expects at delivery time. If the target window has navigated elsewhere, the message is silently dropped. This is a useful property: repeated sends to a stale reference do not leak data. Use `"*"` only for non-sensitive data such as a public theme preference, and even then prefer an exact origin.

### Sandbox and Null Origin

An iframe with the `sandbox` attribute and without `allow-same-origin` runs in an opaque origin. Messages from it have `event.origin` equal to `"null"`. An attacker can often obtain such a document by embedding a page in a sandboxed frame. Reject `"null"` unless your application has a specific, documented need. If you must accept it, bind the message to the expected `event.source` and a one-time nonce.

### Testing Matrix

|Case|Expected behavior after fix|
|---|---|
|Message from expected origin and type|Processed|
|Message from lookalike origin|Ignored|
|Message with `"null"` origin|Ignored|
|Message with wrong type|Ignored|
|Send to stale window reference|Dropped by browser|
|Send with `"*"`|Never used for sensitive data|

Run each case between two local ports. Record the console output and any handler action. A handler that fires for any row other than the first needs a fix.

### Self-Check Questions

1. Why is `"*"` risky for a token? The current occupant of the window receives it.
2. Why might `startsWith` fail as an origin check? It accepts lookalike hostnames.
3. What does a sandboxed frame send as its origin? The string `"null"`.
4. Why is `event.source` useful? It identifies the exact window, not just its origin.
5. Does structured clone preserve a custom class? No. Validate shape explicitly.

### Operational Guidance

Document every message protocol your application uses: sender, receiver, origin, type values, and field schema. Review the list when a partner changes domains. Add a lint rule that rejects `"*"` in `postMessage` calls that carry data marked sensitive. Keep rejected-message logs without values so a future incident has context without collecting secrets.

## Key Takeaways

postMessage is an intentional exception to the Same-Origin Policy. It moves the boundary into application code. Always name the exact target origin on send. Always check `event.origin` with strict equality on receive, compare `event.source` when you have an expected window, reject `"null"`, and validate a small message schema. Never route message data into HTML or script sinks. A trusted partner origin can navigate away through an open redirect, so check every message instead of trusting the initial setup.

Document each protocol with its sender, receiver, origin, type values, and field types. Add a lint rule against `"*"` for sensitive data and a test that sends messages from a second local origin. Keep rejected-message logs without message values so you have context without collecting secrets.

Remember that structured clone does not preserve custom classes. An object that looks like your application type is still plain data from another origin. Validate shape, length, and value. The combination of origin identity and schema validation is what turns a cross-origin channel into a safe one.

## Quick Review

Recall the four checks before moving on. On send, name the exact target origin and never use a wildcard for sensitive data. On receive, compare `event.origin` with strict equality, compare `event.source` with the expected window, reject the null origin, and validate the schema. Choose safe sinks so a valid message cannot become markup or code. Document each protocol. Test from a second local origin. Repeat the two-port lab with an origin that looks similar but is not equal and confirm the handler ignores it. This single experiment captures the most common real-world mistake in this topic.

## Final Review

Before you finish, trace one message end to end. The sender names an exact target origin. The browser checks the destination and either delivers or drops the message. The receiver checks `event.origin`, then `event.source`, then the message schema, then chooses a safe sink. Each step is a small boundary. Removing any one of them leaves a path for a forged message. Write this sequence in your own words and apply it to a message protocol you know.

## References

- [Window.postMessage](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [HTML Living Standard: Posting messages](https://html.spec.whatwg.org/multipage/web-messaging.html#posting-messages) — WHATWG. Accessed 2026-11-26.
- [postMessage Vulnerabilities](https://portswigger.net/web-security/dom-based/controlling-the-web-message-source) — PortSwigger. Accessed 2026-11-26.
- [Cross-document messaging and security](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy#cross-origin_script_api_access) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [MessageChannel](https://developer.mozilla.org/en-US/docs/Web/API/MessageChannel) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
