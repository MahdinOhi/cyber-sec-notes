---
title: Same Origin Policy
aliases:
  - Same-Origin-Policy
  - SOP
tags:
  - web-security
  - browser-security
  - http
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Same Origin Policy

> [!info]+ Key idea
>
> The same origin policy is a browser rule that stops a page from reading data belonging to a different origin. It is the default security boundary of the web, and most cross origin attacks are attempts to work around it rather than break it directly.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## What an origin is

An origin is the combination of a scheme, a host, and a port. Two URLs have the same origin only when all three match. For example, `http://lab.local:8080/a` and `http://lab.local:8080/b` share an origin because the scheme, host, and port are identical. The URL `https://lab.local:8080/a` is a different origin because the scheme changed. The URL `http://lab.local:8081/a` is also different because the port changed.

This definition is stricter than people expect. A subdomain is a different origin, so `lab.local` and `admin.lab.local` are separated. A change from HTTP to HTTPS is a different origin even though the host is the same. A path never affects the origin.

> [!note]+ Where the theory lives
>
> The formal definition appears in the web origin concepts documented by the WHATWG and in `01-Networking-Fundamentals/`. The attack classes that depend on it are in `07-Web-Security/ (see 07-Web-Security/README.md)`. This note explains how a tester observes the policy in tools.

## Why the policy exists

Without a same origin policy, any page on the internet could read the contents of any other page a user had open. A malicious site could load your webmail in a hidden frame and read your messages, or submit requests to your bank using your cookies. The browser's cookie jar would make every request authenticated automatically.

The policy was introduced in the mid 1990s as part of early browser security work. It is not a single written standard but a family of related rules that evolved over time. Different operations are governed by slightly different rules, which is why web security has so many exceptions and subtleties.

The key idea is separation of reading. A page may send a request to another origin, for example by loading an image or submitting a form, but it may not read the response unless the other origin permits it. This asymmetry explains a lot of web behaviour that otherwise seems inconsistent.

## What the policy allows and blocks

It helps to separate three kinds of cross origin activity.

Cross origin embedding is generally allowed. A page can include an image, a script, a stylesheet, or an iframe from another origin. The resource loads, but the page cannot inspect the bytes of an image or read the document inside a cross origin iframe.

Cross origin writing is generally allowed with restrictions. A form can be submitted to another origin, and a link can navigate there. This is why cross site request forgery is possible: the browser will send the request with the victim's cookies even though the attacking page cannot read the answer.

Cross origin reading is generally blocked. JavaScript cannot use fetch or XMLHttpRequest to read a response from another origin unless that origin opts in. The opt in mechanism is Cross Origin Resource Sharing, covered in [[CORS]].

The diagram below summarises the decision.

```mermaid
flowchart TD
    A["Page from origin A wants data from origin B"] --> B{"Is the target the same origin"}
    B -->|yes| C["The browser allows the read"]
    B -->|no| D{"Did B send permissive CORS headers"}
    D -->|yes| E["The browser allows the read"]
    D -->|no| F["The browser blocks the response from script"]
    F --> G["The request may still have reached the server"]
```

The last node is important for testing. A blocked response in the browser does not mean the server never processed the request. Burp records the request and response regardless of what the browser later allowed, because the proxy sits below the browser's policy enforcement.

## Observing the policy in Burp

A tester observes same origin behaviour by comparing two views of the same interaction. In the browser, a fetch to another origin may fail with a console error. In Burp HTTP history, the request and the full response are present. This difference is not a tool bug; it is the policy being enforced after the response arrives.

The workflow for a lab test is as follows.

1. Open the local lab application in Burp's browser and log in.
2. Use the browser console to make a fetch request to a different origin under your control, such as another local virtual machine.
3. Observe the console error in the browser.
4. Look in Burp HTTP history for the same request and read the response headers.
5. Compare the Origin request header with the Access-Control-Allow-Origin response header.

If the response lacks a permissive header, the browser blocks the read and the console reports it. The server nevertheless saw the request. This distinction is central to understanding both cross site request forgery and cross origin data leaks.

> [!warning]+ Keep the lab isolated
>
> Use two local applications on your own machines or two ports on the same host. Never make cross origin requests to a real website. The Origin header you send is a request to a specific host you control.

## Practical commands

Curl does not enforce the same origin policy, which makes it useful for seeing the raw server behaviour.

```bash
# Show the response headers from a local application
curl -i http://127.0.0.1:8080/data

# Send a request with an explicit Origin header
curl -i -H "Origin: http://127.0.0.1:9090" http://127.0.0.1:8080/data

# Compare with a same origin request
curl -i -H "Origin: http://127.0.0.1:8080" http://127.0.0.1:8080/data
```

The `-H` flag sets the Origin header that a browser would add automatically for a cross origin request. By comparing the two responses, you can see whether the application changes its answer based on the origin. A wildcard Allow-Origin header means any site may read the response. A reflected origin header without validation is a misconfiguration because it allows any attacker controlled site.

A browser based check can be done from the developer console on a local page.

```javascript
fetch("http://127.0.0.1:9090/data")
  .then(function (response) { return response.text(); })
  .then(function (text) { console.log(text.slice(0, 100)); })
  .catch(function (error) { console.log("blocked", error); });
```

The exact error text depends on the browser. In Burp's browser the request still appears in HTTP history, which demonstrates the separation between sending and reading.

## Security analysis

The same origin policy protects confidentiality of data across sites. Its weaknesses are all about the things it does not cover.

It does not prevent a request from being sent. Cross site request forgery exploits this by causing a state changing request from another site. Defences use unpredictable tokens, SameSite cookies, and checking the Origin header on the server.

It does not protect data that a site deliberately makes public. A permissive CORS header can allow any origin to read an API response, which may expose sensitive data if the endpoint relies on cookies for authentication.

It does not stop script injection inside the same origin. If an attacker can run JavaScript on your origin, the policy treats it as trusted. This is why cross site scripting is so serious and why Content Security Policy is used as an additional boundary.

It does not apply in the same way to all content. Some legacy plugins and some browser features have their own rules. Modern browsers have removed many of these exceptions, but old applications may still depend on them.

Detection of policy problems is mostly configuration review. Look at the Access-Control-Allow-Origin header returned by your local application and check whether it is broader than needed. Defenders should use an explicit allow list, validate the Origin value on the server, and avoid wildcards on authenticated endpoints.

## Edition specific notes

Same origin behaviour is observed through the proxy and HTTP history, which are available in Burp Suite Community Edition. Repeater lets you change the Origin header and resend, also available in Community. Burp's browser is preconfigured to work with the proxy, and installing the CA certificate is described in [[Certificate-Installation]].

The global search function is listed as a Professional capability in the official edition comparison, so a Community user should find CORS related responses by browsing HTTP history. Active scanning for cross origin misconfigurations is part of the Professional scanner and is not available in Community.

## Advanced topics

The scheme, host, and port rule has an exception in the cookie world, where cookies can be shared across subdomains if the Domain attribute allows it. This mismatch is why a subdomain compromise can affect a session on the main site.

Document.domain was an older mechanism that allowed related subdomains to relax the policy. Modern browsers have removed or restricted it. Do not rely on it in a lab exercise.

Cross origin resource sharing handles reads, but cross origin embedding has separate rules for cookies. The SameSite cookie attribute controls whether cookies go with cross site requests. A request may therefore reach the server without authentication even though CORS would allow the read.

PostMessage provides an explicit way for frames to exchange messages across origins. It requires the receiving page to validate the origin of incoming messages. Testing it is a specialised topic in the web security domain.

WebSockets perform an HTTP upgrade handshake and then use a different model. The browser does not apply the same origin policy to WebSocket frames in the same way, so the server must validate the Origin header during the handshake.

## Common mistakes

A common error is assuming that a CORS error means the server rejected the request. It did not; the browser hid the response from script after receiving it. Another is treating a wildcard Allow-Origin header as harmless on an unauthenticated public endpoint while ignoring it on an authenticated API. A third is testing from a browser that has caching enabled, so an old response masks the current configuration.

## Cleanup

Close the lab browser, remove any test pages you created, clear site data, and restore the virtual machine snapshot. Do not leave a permissive CORS configuration running on a shared network interface.

## Historical background

The policy emerged in the mid 1990s when browsers first began supporting cookies, JavaScript, and frames together. Netscape recognised that a document from one site should not be able to read the contents of a document from another site, especially once authentication cookies made every request potentially sensitive. The rule was implemented incrementally rather than defined once, which is why related features such as frames, images, stylesheets, and fetch each have slightly different behaviour.

Later additions refined the model. Cross Origin Resource Sharing provided an opt in for reading. The SameSite cookie attribute restricted sending. PostMessage created an explicit channel for frames to exchange data. Content Security Policy added a separate, server supplied boundary inside an origin. Each addition solved a real problem but also added complexity that a tester must understand.

The history explains a useful principle. The policy protects reading between origins, but the web kept adding ways to send requests across origins because applications needed them. Cross site request forgery is the direct consequence of that design choice.

## Worked observation in the lab

Imagine two local applications, one on port 8080 and one on port 9090. The first serves a page with a script that calls the second. The tester opens the first page in Burp's browser and watches the developer console.

The console reports that the response was blocked. In Burp HTTP history, the tester sees the request to port 9090 and a full response with headers and body. This apparent contradiction is the policy in action: the browser sent the request and received the response, then refused to give the body to JavaScript because the second application did not send a permissive Access-Control-Allow-Origin header.

The tester then adds that header to the second application's response through a Burp match and replace rule and reloads the page. The console error disappears and the script can read the data. This demonstrates that the decision is made by the browser from response headers, not by the server rejecting the request.

A second experiment submits a form from the first application to the second. The request reaches the server even without CORS headers, because form submission is a cross origin write and is allowed. This is why cross site request forgery defences are necessary.

## Comparing the related mechanisms

Several mechanisms are easy to confuse. The table below separates them.

| Mechanism | Controls | Enforced by | Typical test |
|---|---|---|---|
| Same origin policy | Reading across origins | Browser | Console error versus history |
| CORS | Opt in to cross origin reads | Browser using server headers | Origin header and Allow-Origin |
| SameSite cookies | Sending cookies on cross site requests | Browser | Cookie attributes |
| Content Security Policy | Resources loaded by a page | Browser using server headers | Response header review |
| Server authorization | Access to data and actions | Application | Repeater with changed identifiers |

A tester who keeps these separate can explain exactly why a request behaved as it did. A tester who mixes them will report incorrect root causes.

## Limitations and misconceptions

The policy does not protect against a script running on the same origin. If an application has cross site scripting, the injected script is treated as trusted. This is why Content Security Policy is described as a second boundary rather than a replacement for output encoding.

The policy does not stop a request from being sent. This surprises learners who expect a blocked request to leave no trace on the server. Burp demonstrates the truth of the matter because it records the message regardless of the browser's later decision.

The policy is not applied uniformly to every browser feature. Loading an image, embedding a frame, and calling fetch follow different rules. Modern browsers have removed many legacy exceptions, but an older lab application may still depend on them.

## A note on browser differences

Modern browsers are consistent on the core origin rule but differ in the details of newer features such as SameSite defaults and third party cookie handling. If a lab exercise depends on a cross origin detail, record the browser and version. A result that changes between browsers is usually a policy detail rather than an application issue, and the report should say so clearly.

## Where to go next

Read [[CORS]], [[Content-Security-Policy]], [[HTTP-Headers]], and [[Request-Manipulation]]. The vulnerability theory is in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [Same Origin Policy, MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) — Mozilla, current. Accessed 2026-11-25.
- [PortSwigger Web Security Academy: Same origin policy](https://portswigger.net/web-security/cors/same-origin-policy) — PortSwigger, current. Accessed 2026-11-25.
- [Cross-Origin Resource Sharing, W3C Recommendation](https://www.w3.org/TR/cors/) — W3C, 2017. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [Burp Proxy HTTP history](https://portswigger.net/burp/documentation/desktop/tools/proxy/http-history) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
