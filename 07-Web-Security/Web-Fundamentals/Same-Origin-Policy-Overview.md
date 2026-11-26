---
title: Same-Origin Policy Overview
aliases:
  - Same Origin Policy
  - SOP
tags:
  - web-security
  - web-fundamentals
  - browser
  - origin
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Same-Origin Policy Overview

> [!info]+ Key idea
>
> The Same-Origin Policy is the browser rule that lets a document read data only from its own origin. It is the default isolation mechanism that stops one site from reading another site's responses. Cross-Origin Resource Sharing is the controlled way to grant an exception.

## 1. Introduction and Fundamentals

A browser can load resources from many sites at once. A page from one site may show an image from another and load a script from a third. Without isolation, script on the first page could read the responses from the others, including private data.

The Same-Origin Policy, abbreviated SOP, prevents this. It states that script in a document may read data from another origin only if the origins match. An origin is the combination of scheme, host, and port. Two URLs have the same origin only when all three match.

SOP applies to reading, not necessarily to loading. A page can include an image from another origin, but it cannot inspect that image's pixels through script. It can send a request to another origin, but it cannot read the response unless permitted.

Key terms include origin (scheme, host, and port), site (a related concept that usually groups subdomains under one registrable domain), cross-origin request (a request to a different origin), and opaque response (a response whose contents script cannot read).

## 2. What SOP Protects

The following diagram shows allowed and blocked reading.

```mermaid
flowchart TD
  A["Page at https://a.example.com"] --> B["Request to same origin"]
  A --> C["Request to https://b.example.com"]
  B --> D["Script may read response"]
  C --> E["Script cannot read response by default"]
  E --> F["CORS header can grant access"]
  C --> G["Image or script may still load"]
  G --> H["But content is opaque to script"]
```

In the diagram, a same-origin response is readable. A cross-origin response is not readable unless the target sends a Cross-Origin Resource Sharing header. Resources such as images may still load, but their content is opaque to script.

### 2.1 Same-Origin Definition

The tuple of scheme, host, and port defines the origin. `http://example.com` and `https://example.com` are different origins. `https://example.com` and `https://example.com:8443` are different origins. `https://a.example.com` and `https://b.example.com` are different origins, though they may be the same site.

### 2.2 Read versus Write

SOP primarily restricts reading. Sending a request is often allowed. A form can post to another origin, and an image tag can request another origin. This is why Cross-Site Request Forgery is possible even with SOP in place. Defenses against CSRF include SameSite cookies and tokens.

### 2.3 Embedded Content

Frames, images, scripts, and stylesheets from other origins can be embedded. The parent document cannot generally read inside a cross-origin frame. This isolation protects framed applications from their hosts.

### 2.4 Exceptions

Cross-Origin Resource Sharing, abbreviated CORS, lets a server permit reading from specific origins. Document.domain could historically relax origin checks for subdomains but is deprecated and restricted. PostMessage provides an explicit channel for cross-origin communication.

## 3. Technical Internals

### 3.1 Opaque Responses

When a cross-origin response is not readable, the browser may still expose a limited status. For a `fetch` request without CORS, the response type is `opaque`, and its body and most headers are hidden. Script can know that a request completed but cannot read the data.

### 3.2 CORS as an Opt-In

A server grants reading permission with the `Access-Control-Allow-Origin` header. A value of `*` allows any origin for requests without credentials. A specific origin must be named when credentials are used. The browser enforces the decision; the server cannot detect the origin from a simple image request.

### 3.3 Site versus Origin

Some protections use site rather than origin. A site groups subdomains under a registrable domain plus scheme. SameSite cookies use this broader notion. Confusing site and origin leads to mistakes in configuration.

### 3.4 Subdomain Trust and Cookie Scope

A subdomain may be able to set cookies for a parent domain if the Domain attribute allows it. This can affect SOP-related assumptions, because a compromised subdomain can influence requests made to the parent. Keeping sensitive applications on separate registrable domains reduces this risk.

## 4. Security Analysis

### 4.1 Threat Model

The attacker controls a site the user visits. They attempt to read data from another site, such as a private API response. SOP blocks the read. They may instead try to send a state-changing request, which SOP does not block, leading to CSRF.

### 4.2 Common Misunderstandings

A frequent misconception is that SOP prevents all cross-site interaction. It does not block navigation, embedding, or simple requests. Another is that CORS is a security control for the client; it is actually a server decision about who may read.

### 4.3 Detection and Prevention

Detection checks response headers and browser behavior in developer tools. Prevention relies on SOP by default, adds CORS only where needed, uses SameSite cookies and CSRF tokens for state-changing requests, and applies Cross-Origin Embedder Policy and Cross-Origin Opener Policy where isolation is needed.

## 5. Practical Implementation

### 5.1 A Blocked Cross-Origin Read

```javascript
fetch('https://other.example.com/private')
  .then(r => r.text())
  .then(t => console.log(t))
  .catch(e => console.error('blocked', e));
```

Purpose: attempt to read a cross-origin response without CORS. Dependencies: a browser and a lab server that does not send CORS headers. Expected behavior: the promise rejects or returns an opaque response that cannot be read. Security implication: SOP protects the data even though the request was sent. Verification: inspect the console error message.

### 5.2 A CORS Grant

```http
Access-Control-Allow-Origin: https://trusted.example.com
Vary: Origin
```

Purpose: allow one origin to read the response. `Vary: Origin` tells caches that the response depends on the requesting origin, which prevents a cached grant from being served to the wrong origin. Dependencies: a server that reflects the origin safely. Expected behavior: `fetch` from `trusted.example.com` succeeds. Verification: try from a different origin and confirm failure.

### 5.3 PostMessage Communication

```javascript
frame.contentWindow.postMessage({ type: 'ping' }, 'https://trusted.example.com');
```

Purpose: send a message explicitly to a framed document. The target origin argument prevents delivery to an unexpected origin. The receiving document checks `event.origin`. Dependencies: a frame from the target origin. Security implication: never use `*` as the target when the message contains data. Verification: confirm the receiver rejects messages from other origins.

```javascript
window.addEventListener('message', event => {
  if (event.origin !== 'https://trusted.example.com') return;
  handle(event.data);
});
```

Purpose: validate the origin of an incoming message. Dependencies: a browser. Expected behavior: messages from other origins are ignored. Verification: send a message from a lab origin and confirm it is rejected.

### 5.4 A Vulnerable and Secure CORS Header

The vulnerable server reflects any origin.

```http
Access-Control-Allow-Origin: https://attacker.example.com
```

The secure server uses an allowlist.

```python
ALLOWED = {"https://trusted.example.com"}

def cors_header(origin):
    if origin in ALLOWED:
        return origin
    return None
```

Purpose: avoid granting read access to arbitrary origins. Dependencies: a Python web framework. Expected behavior: an unlisted origin receives no CORS header. Verification: send requests from listed and unlisted origins and compare headers.

## 6. Advanced Topics

### 6.1 Cross-Origin Embedder Policy

COEP requires embedded resources to opt in being loaded. Combined with Cross-Origin Opener Policy, it can place a document in a cross-origin isolated context, which enables certain powerful APIs and mitigates some side channels.

### 6.2 Spectre and Isolation

Speculative execution attacks showed that SOP alone does not stop all data leakage through timing. Browsers added isolation requirements for high-resolution timers and shared memory. This is an active area of browser security design.

### 6.3 Same-Origin Policy and Extensions

Browser extensions often have broader permissions than web pages. A compromised extension can bypass SOP within its granted scope. Extension permissions are therefore a significant part of the browser attack surface.

## 7. Common Mistakes and Misconceptions

Believing SOP blocks requests is wrong; it blocks reading.

Treating CORS as protection for the server ignores that the server decides who may read.

Using a wildcard origin with credentials is invalid and misconfigured.

Using `*` as the target origin in postMessage leaks messages.

Confusing site and origin causes SameSite mistakes.

## 8. Worked Example: Reviewing a Cross-Origin Feature

### 8.1 The Scenario

A dashboard loads data from `api.example.com` into a page at `app.example.com`. The API must allow only the dashboard origin.

### 8.2 The Secure Configuration

```http
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Credentials: true
Vary: Origin
```

Purpose: allow one origin with credentials and vary the response by origin. Wildcard is not permitted with credentials. Dependencies: an API server. Expected behavior: only the dashboard can read responses with cookies. Verification: request from another origin and confirm the header is absent.

### 8.3 Review Checklist

- Is the allowed origin an explicit allowlist?
- Is `Vary: Origin` present when the header depends on the origin?
- Are credentials combined only with specific origins?
- Are postMessage targets explicit?
- Are state-changing requests protected by CSRF defenses?

> [!note+] SOP plus CORS defines reading; CSRF defenses define writing
>
> Correctly configuring one does not remove the need for the other.

## 9. Applied Origin Analysis

### 9.1 Computing an Origin

```javascript
const parts = new URL('https://a.example.com:8443/path');
console.log(parts.origin);
```

Purpose: derive the origin from a URL. The `origin` property returns scheme, host, and port. Dependencies: a browser or Node.js. Expected output is `https://a.example.com:8443`. Security implication: two URLs that differ only in port are different origins. Verification: change the scheme to HTTP and compare.

### 9.2 Opaque Fetch

```javascript
fetch('https://other.example.com/data', { mode: 'no-cors' })
  .then(r => console.log(r.type, r.status));
```

Purpose: show what script can learn from a cross-origin response without CORS. With `mode: 'no-cors'`, the response type is `opaque` and the status is zero. Dependencies: a browser. Expected output is illustrative. Security implication: the request is sent but data cannot be read. Verification: compare with a CORS-enabled endpoint.

### 9.3 Origin versus Site

| Pair | Same origin | Same site |
|---|---|---|
| https://a.example.com and https://b.example.com | No | Yes |
| http://example.com and https://example.com | No | No |
| https://example.com and https://example.com:8443 | No | Yes |
| https://example.com/a and https://example.com/b | Yes | Yes |

### 9.4 Frame Boundaries

```javascript
const frame = document.querySelector('iframe');
try {
  console.log(frame.contentWindow.document.title);
} catch (e) {
  console.log('blocked by SOP');
}
```

Purpose: confirm that a cross-origin frame cannot be inspected. Dependencies: a page with a cross-origin iframe. Expected behavior: an error is logged. Verification: replace with a same-origin frame and confirm access is allowed.

### 9.5 Isolation Headers

Cross-Origin Embedder Policy and Cross-Origin Opener Policy place a page into a more isolated context. They reduce the risk of data leakage through side channels and cross-window access. They require careful configuration because they can break legitimate embeds.

> [!note+] SOP is the default, not a feature to enable
>
> It applies automatically. Problems arise when developers weaken it through broad CORS or careless postMessage handling.

## 10. Cross-Cutting Considerations

### 10.1 SOP as a Default Deny Rule

The Same-Origin Policy is applied without configuration. Developers do not enable it, and applications cannot turn it off from JavaScript. This is valuable because security that depends on remembering to configure something will eventually be forgotten. Exceptions such as CORS require explicit server action.

### 10.2 Requests versus Responses

A common source of confusion is that a cross-origin request may be sent even when its response cannot be read. This distinction explains cross-site request forgery. A form or image can cause a state-changing request with the user's cookies. SOP does not stop that, so SameSite cookies and CSRF tokens are necessary.

### 10.3 Embedding and Isolation

Frames, scripts, and images from other origins can be embedded. Each has different privileges. A script from another origin executes in the host origin, which is why third-party scripts are trusted code. A frame keeps its own origin, which is why the parent cannot read it. Confusing these two cases leads to incorrect security assumptions.

### 10.4 Modern Isolation Headers

Cross-Origin Embedder Policy requires embedded resources to opt in to being loaded. Cross-Origin Opener Policy prevents other origins from obtaining a reference to the window. Together they can create a cross-origin isolated environment that reduces some side channels. They require testing because they can break legitimate integrations.

### 10.5 Review Checklist

- Which origins does the application need to read from?
- Are CORS grants limited to those origins?
- Are state-changing requests protected by CSRF defenses?
- Are third-party scripts treated as trusted code?
- Are postMessage targets explicit and origins checked?
- Are isolation headers considered?

| Interaction | SOP result |
|---|---|
| Read same-origin response | Allowed |
| Read cross-origin response | Blocked by default |
| Send simple cross-origin request | Allowed |
| Read cross-origin frame | Blocked |
| Execute third-party script | Allowed in host origin |

> [!important+] Origin is the unit of trust
>
> Different hostnames, schemes, or ports are different origins even when they belong to the same organization.

### 10.6 Closing Notes

The Same-Origin Policy is simple to state and subtle in practice. The definition of origin depends on three parts of a URL, and small differences create separate trust domains. A port change, a scheme change, or a subdomain change can move data outside the boundary an application expected.

Security reviews should therefore list the origins an application uses and ask which data crosses between them. A page that embeds a script from another origin gives that script its own privileges. A frame keeps its own origin and cannot be read. These two cases look similar in markup but behave very differently.

Modern isolation headers add another layer on top of the basic rule. They are worth considering for applications that handle sensitive data, but they need testing because they can break legitimate embeds and popups. Start in a lab, observe the violations, then enforce.

## 11. Summary

The Same-Origin Policy restricts script from reading responses from other origins. An origin is scheme, host, and port. SOP limits reading but not sending or embedding. CORS grants explicit read permission, and postMessage provides explicit messaging. Cookies and CSRF defenses address state-changing cross-site requests.

## References

- [MDN: Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) — Mozilla. Accessed 2026-11-26.
- [Fetch Standard: CORS](https://fetch.spec.whatwg.org/#http-cors-protocol) — WHATWG. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. 2022. Accessed 2026-11-26.
- [OWASP Cross-Origin Resource Sharing Misconfiguration](https://owasp.org/www-community/attacks/CORS_OriginHeaderScrutiny) — OWASP. Accessed 2026-11-26.
