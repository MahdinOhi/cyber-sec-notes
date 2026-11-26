---
title: Same-Origin Policy
aliases:
  - SOP
  - Same Origin Policy
tags:
  - web-security
  - browser
  - origin
  - isolation
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Same-Origin Policy

The Same-Origin Policy is the browser rule that limits how a document from one origin can interact with resources from another origin. It is one of the oldest and most important browser security mechanisms. This note explains what the policy protects, how it is applied, which actions it allows, and how Cross-Origin Resource Sharing (CORS) relaxes it in a controlled way.

> [!info]+ Key idea
>
> The Same-Origin Policy lets a page read data only from its own origin by default. It protects confidential data from one site being read by another site. CORS is the controlled exception that lets a server grant specific cross-origin access.

## Fundamentals

### What the policy protects

A browser visits many sites in one session. A page from one site might try to read the document, cookies, or storage of another site. Without a rule, that would be trivial. The Same-Origin Policy blocks script from one origin when it tries to read content from a different origin.

The policy protects confidentiality of data between origins. It does not stop a browser from sending a request to another origin. It stops the page from reading the response. This distinction is essential and often misunderstood.

> [!note+] Related notes
>
> The exact definition of origin is in [[Origin-Definition]]. The comparison procedure is in [[Origin-Comparison]]. The request rules are in [[Cross-Origin-Requests]], and the exception mechanism is in [[CORS-Architecture]].

### What counts as the same origin

Two documents share an origin when their scheme, host, and port are identical. For example, `https://example.com:443/a` and `https://example.com/b` are the same origin because the default port for HTTPS is 443. `http://example.com` and `https://example.com` are different origins because the scheme differs. `https://example.com` and `https://api.example.com` are different origins because the host differs. See [[Origin-Definition]] for a detailed table.

### A short history

The policy was introduced in early browsers to separate documents from different sites. It grew organically, so some details are unusual. Over time, browsers added controlled exceptions such as CORS, cross-origin `postMessage`, and specific allowances for images, scripts, and stylesheets. These exceptions exist because the web needs cross-origin resources to function.

### Terminology

- Origin (scheme, host, and port triple).
- Cross-origin request (a request whose target origin differs from the page's origin).
- Read access (the ability of script to inspect response content).
- Embedded resource (a resource loaded by a tag such as `img`, `script`, or `link`).
- Opaque response (a response that the browser can use but script cannot inspect).

## Technical internals

### Dimensions of the policy

The Same-Origin Policy is not a single check. It applies differently depending on the action.

1. DOM access is blocked across origins. Script cannot read `iframe.contentDocument` of a cross-origin frame.
2. Network read access is blocked by default. A `fetch` response from another origin cannot be inspected unless CORS allows it.
3. Network write access is often allowed. A page can submit a form or load an image from another origin.
4. Storage is partitioned by origin. Cookies, localStorage, and IndexedDB are scoped to origins with specific rules.

The diagram below shows the decision points.

```mermaid
flowchart TD
  Page["Page script"] --> Action{"What action"}
  Action -->|DOM access| DOM["Compare origins"]
  Action -->|Fetch read| Fetch["Check CORS headers"]
  Action -->|Form submit| Form["Allowed, response not readable"]
  Action -->|Embedded resource| Embed["Allowed as opaque resource"]
  Action -->|Storage| Store["Origin partition"]
  DOM --> Same{"Same origin"}
  Same -->|yes| Allow["Allow access"]
  Same -->|no| Block["Block access"]
  Fetch --> Allowed{"Server allows origin"}
  Allowed -->|yes| Allow
  Allowed -->|no| Block
```

Read the diagram as four separate paths. Only DOM access and fetch reads are gated by origin comparison or CORS. Form submission and embedded resources proceed but their responses are not readable. Storage is partitioned rather than blocked.

### DOM access rules

A document can access the DOM of another document only when origins match. Access includes reading properties, calling methods, and modifying nodes. Cross-origin frames expose a limited `WindowProxy` object with a few properties such as `postMessage` and `location` in restricted ways. Attempting to read `contentDocument` throws a security error.

This is why [[Document-Isolation]] and [[Site-Isolation]] matter. Frame boundaries are logical; process boundaries are physical. Both enforce separation at different layers.

### Network rules and CORS

A browser sends many cross-origin requests automatically. Images, scripts, stylesheets, and forms can target other origins. The Same-Origin Policy prevents script from reading the response body of a cross-origin request. CORS changes that. When a server returns an `Access-Control-Allow-Origin` header that matches the page's origin, the browser exposes the response to script. The full header set is explained in [[Access-Control-Allow-Origin]] and [[CORS-Architecture]].

### Storage partitioning

Cookies are scoped to domain and path, not only origin, and they have a `SameSite` attribute. Web Storage (localStorage and sessionStorage) is scoped to origin. IndexedDB is scoped to origin. The Cache API is scoped to origin. Browsers increasingly partition storage by top-level site to reduce cross-site tracking. See [[Browser-Storage-Boundaries]].

### Exceptions and special cases

- `document.domain` once allowed relaxing the origin for same-site subdomains. Modern browsers have largely removed this behaviour.
- Sandboxed iframes receive opaque origins, which almost never match another origin.
- The `null` origin appears for local files, sandboxed documents, and data URLs. See [[Origin-Reflection-and-Null-Origin]].
- WebSockets use origin information during the handshake; servers must validate it.

## Security analysis

### Threat model

The attacker controls a page at one origin and wants to read data from a victim origin where the user is authenticated. Prerequisites are that the victim browser visits the attacker's page while the user has a session with the victim site. The attack is blocked when the Same-Origin Policy holds.

The attack surface includes any server endpoint that relies on the browser to enforce secrecy. A bank balance returned by an endpoint is safe from cross-origin reads only because the browser hides the response. If CORS is misconfigured, the protection disappears.

### Impact when the policy is bypassed

- Theft of cross-origin data such as account details or messages.
- Reading internal services reachable from the browser.
- Access to data in cross-origin frames.
- Exposure of tokens returned by APIs.

### Impact when the policy holds

The attacker can still trigger requests, which is why cross-site request forgery exists. The attacker cannot inspect responses. This is the key reason CSRF and cross-origin data theft are different problems.

### Detection and testing

Authorized testing uses two local origins. A page on origin A tries to fetch a resource from origin B. Without CORS, the browser blocks reading the response. With a permissive CORS header on B, the response becomes readable. The CORS notes cover this procedure in detail.

> [!warning]+ Safety boundary
>
> Keep all cross-origin tests on localhost ports or local host names. Do not probe CORS configurations of systems you do not own.

### Prevention principles

1. Rely on the Same-Origin Policy as a browser-side layer, not as the only server control.
2. Configure CORS with an explicit origin allowlist.
3. Do not use credentialed wildcard CORS.
4. Validate origin headers for state-changing requests.
5. Use CSRF tokens and SameSite cookies for cookie-authenticated actions.
6. Set security headers that reduce cross-origin embedding.

## Practical implementation

### Demonstrating blocked DOM access

```html
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Lab SOP page</title></head>
<body>
  <iframe id="victim" src="http://localhost:8100/private.html"></iframe>
  <script>
    const f = document.getElementById("victim");
    try {
      console.log(f.contentDocument.body.textContent);
    } catch (error) {
      console.log("Blocked by origin rules:", error.name);
    }
  </script>
</body>
</html>
```

Explain the code. The page loads a frame from a different host and port. Script tries to read its document. The browser throws a security error because the origins differ. Prerequisites are two local servers on different origins. Expected output is a console message naming the error. Security implication: the browser enforces the boundary regardless of server intent. A common error is using the same host with different ports and assuming it is allowed. Verify by changing the port to match and observing success.

### Demonstrating blocked response reads

```javascript
// Page at http://127.0.0.1:8000 tries to read another origin.
fetch("http://localhost:8100/data.json")
  .then((response) => response.json())
  .then((data) => console.log(data))
  .catch((error) => console.log("Fetch blocked or CORS denied:", error));
```

Purpose: the fetch reaches the other origin, but the browser hides the response unless CORS allows it. Dependencies are two local servers. Expected output is a TypeError or a CORS console message. Security implication: the request still reaches the server, so server-side authorization remains necessary. A common error is assuming a blocked fetch means no request was sent. Verify by checking the target server's local access log.

### Server-side validation of origin

```python
# Illustrative origin validation for a local lab server.
ALLOWED = {"http://127.0.0.1:8000"}

def handle(request):
    origin = request.headers.get("Origin")
    if origin in ALLOWED:
        return {"ok": True}
    return {"ok": False}
```

Explain the code. The server reads the `Origin` header and compares it with an allowlist. This is useful for state-changing requests where browser-side rules are not enough. Dependencies are Python 3.11 and a local framework. Expected output is a boolean result. Security implication: origin headers help but can be absent or spoofed by non-browser clients, so pair with tokens. A common error is trusting `Referer` alone. Verify with local requests carrying different origins.

## Advanced topics

### Relationship to CORS

CORS is a protocol that lets a server opt in to cross-origin reads. It does not weaken the policy for everyone; it creates a narrow exception. A server that returns a broad CORS policy effectively makes its responses public to script from allowed origins. The risks of reflection and wildcard configuration are covered in [[Wildcard-Origin-Risks]] and [[Origin-Reflection-and-Null-Origin]].

### Relationship to CSRF

Because cross-origin writes are often allowed, the Same-Origin Policy does not stop cross-site request forgery. Cookies are attached automatically, and a form can post to another origin. Defenses include SameSite cookies, synchronizer tokens, and origin checks. The browser behaviour behind this is in [[Cross-Origin-Requests]].

### Modern changes

Browsers have tightened storage partitioning and introduced response policies such as CORP, COOP, and Cross-Origin-Embedder-Policy. These changes address tracking and side channels that the original policy did not anticipate. Developers should expect continued tightening rather than relaxation.

## Common mistakes and misconceptions

1. Believing the Same-Origin Policy blocks requests. It blocks reading responses in many cases.
2. Assuming same site means same origin. Ports and subdomains matter.
3. Treating CORS as an authentication mechanism. It is a browser read permission; see [[Secure-CORS-Configuration]].
4. Assuming server-side data is safe because a browser blocks the response. Other clients can call the endpoint directly.
5. Ignoring storage rules. Storage is partitioned, but cookies have their own domain rules.

## Summary

The Same-Origin Policy restricts cross-origin DOM access and response reads while allowing many cross-origin writes and embedded resources. Origins are scheme, host, and port triples. CORS provides a controlled exception for reads. The policy is a browser layer and must be paired with server-side authorization, CSRF defenses, and careful CORS configuration.


## Review questions with worked answers

Question one. What does the Same-Origin Policy block? Cross-origin DOM reads and many cross-origin response reads by script.

Question two. Does it block requests? Usually no. Embedded resources and forms can target other origins. The response is hidden, not the request.

Question three. Which three values define an origin? Scheme, host, and port.

Question four. Why can a page submit a form cross-origin? Because that capability predates CORS. The response is not readable by script.

Question five. Is CORS a weakening of the policy? It is a controlled exception granted by the server, not a general removal.

Question six. Why is storage partitioned by origin? So that one site cannot read another site's local data.

## Extended scenario: a frame-based comparison

A page loads a frame from another origin. Script tries to read the frame's document and fails. Script tries to navigate the frame's location and may succeed because the policy permits limited navigation. Script sends a message with postMessage, and the frame validates the sender origin before acting. Three different outcomes follow from three different rules.

The lesson is that the policy is not a single on-off switch. Each operation has its own rule. A developer who assumes all cross-origin interaction is blocked will be surprised by navigation. A developer who assumes all cross-origin interaction is allowed will be surprised by document access errors.

```javascript
// Lab page demonstrating three outcomes.
const frame = document.getElementById("child");
try { frame.contentDocument; } catch (e) { console.log("read blocked"); }
frame.location.href = "http://127.0.0.1:8100/other.html";
frame.postMessage({kind: "ping"}, "http://127.0.0.1:8100");
```

Explain the code. Reading fails, navigation may work, and messaging requires an exact target origin. Dependencies are two local servers. Expected output includes a blocked read and a delivered message. Security implication: use messaging for deliberate communication, not DOM access. A common error is using a wildcard target. Verify in the lab.

## Extended scenario: a hidden response with a side effect

A page fetches a cross-origin endpoint that increments a counter. The response is hidden because CORS is absent. The counter still increments. A tester who sees only the browser error may conclude nothing happened. Check the server state. This distinction separates read control from write control.

## Extended scenario: CORS and storage

A response becomes readable through CORS. That does not grant access to the target origin's localStorage or cookies. Storage boundaries are separate. A script can read the data the server chose to expose, not the browser's private stores. Keep these mechanisms distinct in reports.

## Extended scenario: exceptions in practice

Local files, sandboxed frames, and data URLs can have opaque origins. Their serialization is null. Do not assume normal origin rules produce a familiar value. Servers must reject null in CORS allowlists. Test locally to see how your browser handles file documents.

## Extended scenario: layering with site isolation

The Same-Origin Policy controls logical access. Site isolation controls physical placement in renderer processes. When both hold, a page from one site cannot read another site's document and does not share a process with it. When one is misconfigured, the other still provides partial protection. Never remove either.

## Final notes

The policy is a browser rule about cross-origin reads and DOM access. It is not a rule about sending requests, and it is not server authorization. Use CORS for controlled reads, CSRF defenses for writes, and server authorization for data. Keep the origin definition exact.


## Final review notes

The Same-Origin Policy is a base rule with many exceptions. Embedded resources load across origins. Forms submit across origins. Navigation crosses origins freely. What the policy restricts is script access to another origin's document and many response bodies. A clear report states which of these happened.

CORS is a controlled exception granted by the server. It does not change the policy for everyone. It exposes a response to script from a named origin. Storage is partitioned separately. Cookies follow domain rules and are sent automatically, which is why cross-site request forgery exists.

The policy is a browser layer. It does not protect an endpoint from a command-line client. Server authorization is the real control. Pair the policy with CSRF defenses, careful CORS configuration, and output encoding. When a reader says the Same-Origin Policy protects data, refine the statement to what it actually does.


## Extended Q&A for the policy

Does the policy block an image from another origin? No. The image loads and displays. Script cannot inspect the pixels unless CORS is enabled and the server allows the origin.

Does the policy block a form submission? No. A form can post to another origin. The response is not readable by script. This is why cross-site request forgery defenses are necessary.

Can script read a cross-origin frame's title? No in general. It receives a limited proxy with a few properties. Reading the document throws an error.

What is an opaque response? A response the browser can use as an image or script but cannot expose to script. A cross-origin image without CORS is opaque to read.

Why is CORS described as an exception? Because it lets a server grant read access to a specific origin. It does not change the rule for other origins.

Does the policy protect cookies? Cookies are protected by their own attributes. The policy limits which documents can access a cookie through script when HttpOnly is absent. It does not control cookie sending.

Can server authorization rely on the policy? No. A non-browser client ignores it. Enforce identity and authorization on the server.

## Extended scenario: three outcomes in one page

A page embeds a cross-origin image, submits a form to another origin, and fetches JSON from a third. The image displays. The form changes state on the target. The JSON body is hidden unless CORS allows it. One page, three different results, all consistent with the policy.

A tester records the server logs for all three. Every request arrived. Only the JSON response was gated by CORS. This demonstration prevents the common misconception that the policy blocks requests. Keep it in training material for new developers.


## Final note on what the policy actually does

The Same-Origin Policy restricts script access to cross-origin documents and many response bodies. It does not generally block requests. Images load, forms submit, and navigation crosses origins. The response is hidden rather than the request being prevented. This distinction explains cross-site request forgery and why server authorization remains necessary.

CORS is a controlled exception granted by a server to a specific origin. Storage boundaries are separate. Cookies use domain rules. Site isolation controls physical placement. None of these controls authenticate a caller. Cite MDN, the WHATWG HTML Standard, the W3C CORS document, and OWASP, and record the access date for each. This closes the browser security architecture group of notes.

## References

- [MDN: Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) — Mozilla. Accessed 2026-11-26.
- [WHATWG HTML Living Standard: origins](https://html.spec.whatwg.org/multipage/origin.html) — WHATWG. Accessed 2026-11-26.
- [W3C Cross-Origin Resource Sharing specification](https://www.w3.org/TR/cors/) — W3C. Accessed 2026-11-26.
- [Fetch Standard](https://fetch.spec.whatwg.org/) — WHATWG. Accessed 2026-11-26.
- [MDN: Cross-Origin Resource Sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) — Mozilla. Accessed 2026-11-26.
- [OWASP Cross-Origin Resource Sharing Misconfiguration](https://owasp.org/www-community/attacks/CORS_Misconfiguration) — OWASP. Accessed 2026-11-26.
- [PortSwigger: Same-origin policy](https://portswigger.net/web-security/cors/same-origin-policy) — PortSwigger. Accessed 2026-11-26.
- [Chromium Site Isolation](https://www.chromium.org/Home/chromium-security/site-isolation/) — Google. Accessed 2026-11-26.
