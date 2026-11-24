---
title: Cross Origin Resource Sharing
aliases:
  - CORS
  - Cross-Origin-Resource-Sharing
tags:
  - web-security
  - cors
  - browser-security
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Cross Origin Resource Sharing

> [!info]+ Key idea
>
> CORS is a browser mechanism that lets a server permit selected other origins to read its responses. It works by adding response headers, and misconfiguration can turn a browser protection into a data exposure problem.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## What CORS solves

The same origin policy normally blocks JavaScript on one origin from reading a response from another origin. That is safe but inconvenient: modern applications often have a frontend on one domain and an API on another. Cross Origin Resource Sharing, shortened to CORS, is the standard way for the API to say that a particular origin is allowed.

CORS was standardised as a W3C Recommendation in 2017 and is now documented as part of the Fetch standard. It is implemented by browsers, not by proxies or servers alone. The server sends headers, and the browser decides whether to expose the response to script. This is why a CORS problem appears in the browser console while the raw request and response look perfectly normal in Burp.

> [!note]+ Domain boundaries
>
> The same origin rule itself is explained in [[Same-Origin-Policy]]. The attack scenarios are in `07-Web-Security/ (see 07-Web-Security/README.md)`. This note concentrates on the headers and the test workflow.

## The main CORS headers

Several response headers make up the mechanism.

Access-Control-Allow-Origin names the origin that may read the response. It can contain a single origin, the wildcard `*` for no credentials, or a reflected value. The wildcard is not permitted when the request includes credentials such as cookies.

Access-Control-Allow-Credentials with the value true tells the browser that cookies may be included in a cross origin request. When this is true, the Allow-Origin header must name a specific origin and must not be the wildcard.

Access-Control-Allow-Methods lists the methods permitted in a cross origin request. Access-Control-Allow-Headers lists the request headers that may be sent. These two often appear in response to a preflight request.

Vary: Origin tells caches that the response depends on the Origin request header. Without it, a cache may serve a response built for one origin to a different origin.

Origin is a request header added by the browser. It contains the scheme, host, and port of the page that initiated the request. It is not something a normal page can freely set, which is why servers often use it as a rough check, though a tester can change it in a proxy.

## Simple requests and preflight

Browsers divide cross origin requests into two categories.

A simple request uses an allowed method such as GET, HEAD, or POST, and only a limited set of headers with simple values. The browser sends it directly and checks the response headers afterwards. If Allow-Origin does not match, the request still reaches the server but the script cannot read the answer.

A request that uses another method such as PUT or DELETE, or a header such as Content-Type with application/json, triggers a preflight. The browser first sends an OPTIONS request to the target with Origin and Access-Control-Request-Method headers. The server replies with the allowed methods and headers. Only if the preflight succeeds does the browser send the real request.

The diagram below shows the two paths.

```mermaid
flowchart TD
    A["Script on origin A calls API on origin B"] --> B{"Is the request simple"}
    B -->|yes| C["Browser sends the real request"]
    B -->|no| D["Browser sends an OPTIONS preflight"]
    D --> E["Server replies with allowed methods and headers"]
    E --> F{"Preflight accepted"}
    F -->|no| G["Browser blocks the real request"]
    F -->|yes| C
    C --> H["Server returns the response with CORS headers"]
    H --> I{"Allow-Origin matches"}
    I -->|yes| J["Script can read the response"]
    I -->|no| K["Script receives an error"]
```

The important testing point is that G and K are browser side outcomes. Burp sees the requests and responses in both cases. A tester who only reads the console may wrongly conclude that the server rejected the request.

## Testing CORS in Burp

The lab workflow is straightforward.

1. Browse the local application in Burp's browser and find an API request in HTTP history.
2. Send the request to Repeater.
3. Add an Origin header with a value from another origin you control, such as `http://127.0.0.1:9090`.
4. Send the request and read the response headers.
5. Look specifically at Access-Control-Allow-Origin and Access-Control-Allow-Credentials.
6. Repeat with a clearly unrelated origin and compare.

How the request moves through Burp matters. The Origin header is just text in the message editor. Burp forwards it to the application, which may reflect it into the response. The response comes back through Burp and is stored in HTTP history before the browser applies any CORS decision. That means the tester sees the server's true answer.

> [!warning]+ Reflection is not safety
>
> A server that copies the Origin header into Allow-Origin for any value is effectively allowing every site to read authenticated responses. When Allow-Credentials is also true, this can expose user data. Test only against your local lab application.

## Command line checks

Curl does not implement CORS, so it shows the raw server behaviour.

```bash
# Request with a benign cross origin value
curl -i -H "Origin: http://127.0.0.1:9090" http://127.0.0.1:8080/api/profile

# Request with an arbitrary origin to test reflection
curl -i -H "Origin: http://attacker.example" http://127.0.0.1:8080/api/profile

# Send an OPTIONS preflight manually
curl -i -X OPTIONS \
  -H "Origin: http://127.0.0.1:9090" \
  -H "Access-Control-Request-Method: PUT" \
  -H "Access-Control-Request-Headers: content-type" \
  http://127.0.0.1:8080/api/profile
```

The `-H` flag adds the relevant headers. `-X OPTIONS` sends a preflight. The hostname attacker.example is used only as a label in a local request; no connection is made to that host. Compare the response headers between the first and second commands. If the reflected origin changes to match whatever you sent, the configuration is too permissive.

## Security analysis

CORS misconfigurations matter when the endpoint returns sensitive data and the browser has credentials for it. The main risky patterns are listed below.

A wildcard Allow-Origin on an authenticated API means any site can read the data, although browsers block the wildcard when credentials are explicitly requested. A request without cookies may still succeed if the application uses another authentication mechanism.

Reflecting any Origin value is equivalent to a wildcard and works with credentials. This is the most dangerous common pattern.

Trusting the Origin header alone is weak because a tester can change it in a proxy. However, in a real browser an attacker cannot set it arbitrarily, so the practical risk depends on whether an attacker can make a victim's browser send that value.

Missing Vary: Origin can cause cache poisoning. A response built for one origin may be served to another, sometimes with permissive headers attached.

Preflight misconfiguration can allow unsafe methods or headers. If Allow-Methods includes DELETE broadly, an attacker with script execution on an allowed origin may be able to perform destructive actions.

Mitigation means maintaining an explicit allow list, validating the Origin value on the server, avoiding the wildcard on authenticated endpoints, setting Vary: Origin, and restricting methods and headers to what the application really needs. Detection means reviewing responses for the patterns above and monitoring for unexpected Origin values in request logs.

## Edition specific capabilities

Community Edition can show and edit CORS headers through the proxy, HTTP history, and Repeater. These are all part of the Community toolkit. The global search function is a Professional capability, so finding all responses with a particular header across a large project must be done manually in Community. Automated scanning for CORS misconfigurations belongs to the Professional scanner and is not available in Community. Burp Collaborator is also Pro only and is not needed for the basic tests here.

## Advanced topics

Credentials and wildcards interact in ways that surprise people. A browser rejects the combination of Allow-Credentials true and Allow-Origin wildcard, but a server may still send both. A tester should report what the server sent and what the browser did separately.

Null origins appear for sandboxed documents, local files, and some data URLs. A server that allows the literal value null can be abused in some scenarios. Test it in a lab only.

Subdomain trust is common. A policy that allows any subdomain may be weakened if an attacker can take over an unused subdomain or exploit a cross site scripting issue on one. The origin definition in [[Same-Origin-Policy]] explains why subdomains are distinct.

WebSocket handshakes use an Origin header but do not use CORS response headers. The server must make its own decision during the upgrade. This is covered in `07-Web-Security/`.

## Common mistakes

The most common mistake is treating a browser CORS error as a server side denial. The server usually answered normally. The second is testing only the simple request path and forgetting to check the OPTIONS preflight. The third is assuming that the wildcard is always safe because credentials are required; always check how authentication is actually carried.

## Cleanup

Remove test pages and saved responses, clear the lab browser data, and restore the virtual machine snapshot. Do not leave a permissive CORS policy on a service bound to a reachable network interface.

## Background and standardisation

Cross Origin Resource Sharing grew out of the need to let web applications call APIs on other domains. Before it existed, developers used workarounds such as JSONP, which loaded script from another origin and relied on loose script loading rules. Those workarounds had security problems and could not support modern authentication. CORS was standardised by the W3C in 2017 and is now maintained as part of the Fetch standard by the WHATWG.

The design deliberately puts the decision in the server's response headers. The browser sends the Origin header, which a normal page cannot freely change, and the server decides whether to allow that origin. The browser then enforces the decision. This split is why a tester sees different results in the console and in Burp.

## A misconfiguration exercise

A useful lab exercise compares three configurations of the same local API.

In the first configuration the server returns Access-Control-Allow-Origin with the wildcard. A request from any origin can read an unauthenticated public response. This is acceptable for a genuinely public resource.

In the second configuration the server reflects whatever Origin value was sent. If the API also returns user data based on cookies and sets Access-Control-Allow-Credentials to true, any site can read that data when a victim visits it. This is the dangerous pattern.

In the third configuration the server compares Origin against a short allow list and only returns a matching value. Requests from other origins are still processed but the browser hides the response. This is the intended design.

The tester changes the Origin header in Repeater for each configuration and records the Allow-Origin value returned. The difference between the three cases is visible in raw headers, which makes this a clear teaching exercise.

## Preflight details

A preflight is an OPTIONS request sent before the real request when the method or headers are not simple. It carries Origin, Access-Control-Request-Method, and Access-Control-Request-Headers. The server responds with the allowed origin, methods, and headers.

If the preflight fails, the browser never sends the real request. In Burp, the tester sees the OPTIONS request and its response, but no follow up. This is different from a simple request, where the real request is sent and only the response is hidden.

Testing the preflight manually with curl is useful because curl does not perform it automatically. The tester constructs the OPTIONS request with the same headers a browser would send and reads the answer. Any method listed in Allow-Methods is permitted by the policy, though the application may still enforce its own authorization.

## Detection and defence

CORS problems are configuration findings. A reviewer reads the response headers from every API endpoint and checks four things. The Allow-Origin value should be an explicit allowed origin on authenticated endpoints. Allow-Credentials should be used only when necessary. The wildcard should not appear with credentials. Vary: Origin should be present when the response depends on the Origin header.

Server logs can reveal abuse. Many requests with unusual Origin values may indicate an attacker probing the policy. An allow list and careful validation are the practical defences.

## Limitations and misconceptions

A CORS error in the browser is not a server error. The server usually answered normally. This is the single most common misunderstanding and it affects how findings are written.

A wildcard is not always wrong. On an unauthenticated public endpoint it may be intentional. The risk depends on what the endpoint returns and how authentication is carried.

CORS does not replace server authorization. A browser may block a read, but a direct script or command line client is not bound by the browser. Anything sensitive must still be protected by the application.

## Reporting a CORS observation

A CORS finding should state the endpoint, the Origin value sent, the Allow-Origin value returned, and whether Allow-Credentials was present. It should then explain what data the endpoint returns and how authentication is carried. A permissive header on a public unauthenticated endpoint is an observation, while the same header on an authenticated API that returns personal data is a significant issue. The impact depends on context, so describe the context rather than relying on a severity label alone.

A clear report also distinguishes the browser behaviour from the server behaviour. State that the server processed the request and returned the data, and that the browser would or would not expose it to script. This precision prevents a reader from assuming that the server rejected the request.

## Quick reference summary

A permissive CORS configuration on an authenticated endpoint is dangerous because any site can read the response with the victim's credentials. A wildcard on a public endpoint may be intentional. Reflecting an unvalidated Origin is unsafe. Vary: Origin prevents cache confusion. A browser error means the response was hidden from script, not that the server rejected the request.

## Final consolidation

The material in this note can be reduced to a small set of habits that are worth repeating. CORS header configuration is most useful when it is applied deliberately to a question that has been written down in advance. A tester who knows what they are trying to learn from a request is far less likely to waste time on random variations, and far more likely to notice the one response that matters.

The first habit is to keep a baseline. Capture a clean request before changing anything and preserve it in a separate tab or file. Every later experiment should be compared with that baseline, not with the most recent result. This prevents a slow drift in which each test is compared with a previously modified message and the original question is forgotten.

The second habit is to change one variable at a time. Whether the variable is a header, a parameter, a method, or a configuration setting, a single change makes the outcome attributable. If two things change together, the result cannot be interpreted and the test must be repeated. This feels slow at first but is faster overall because it avoids repeating ambiguous experiments.

The third habit is to record the result immediately. A short line with the timestamp, the request number, the change, and the observation is enough. It takes seconds to write and saves the much longer task of reconstructing a session from memory. It also becomes the raw material for the findings section of the report.

The fourth habit is to validate anything a tool reports. An automated result, a highlighted difference, or a statistical score is a lead rather than a conclusion. Replay the exact request by hand, read the full response, and confirm that the difference is caused by the change that was made. State clearly in the report what was observed and what is only suspected.

The fifth habit is to clean up. Disable rules, restore scope, close the lab browser profile, delete captured credentials, and return the virtual machine to its snapshot. Remove the CA certificate from the browser trust store when the course ends. These steps protect the next exercise and are especially important on a shared machine.

Edition awareness is part of the same discipline. Community Edition supplies the manual toolkit, while Professional adds automation, scanning, out of band testing, project files, search, and extensions. A lab instruction that assumes a Professional feature will fail for a Community user, so state the edition explicitly whenever a workflow is described.

Finally, keep the purpose in view. The objective is understanding how an application behaves when untrusted input changes, not collecting screenshots. A note or a report is successful when a reader can explain the mechanism, reproduce the observation, and describe the fix. If an explanation cannot be given in plain language, the work is not finished yet.

## Where to go next

## Where to go next

Read [[Same-Origin-Policy]], [[HTTP-Headers]], [[Request-Manipulation]], and [[API-Testing-Burp]]. Vulnerability theory is in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [Fetch Standard: CORS protocol](https://fetch.spec.whatwg.org/#http-cors-protocol) — WHATWG, current. Accessed 2026-11-25.
- [Cross-Origin Resource Sharing, W3C Recommendation](https://www.w3.org/TR/cors/) — W3C, 2017. Accessed 2026-11-25.
- [PortSwigger Web Security Academy: CORS](https://portswigger.net/web-security/cors) — PortSwigger, current. Accessed 2026-11-25.
- [MDN Web Docs: CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) — Mozilla, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
