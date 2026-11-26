---
title: Client-Side Request Forgery
aliases:
  - CSR
  - Browser-Side Request Forgery
tags:
  - web-security
  - browser-security
  - csrf
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Client-Side Request Forgery

> [!info]+ Key idea
>
> Client-side request forgery makes a victim's browser send a request the user did not intend, using JavaScript that runs in a page. It is CSRF expressed through fetch and XHR rather than a plain HTML form. CORS blocks reading the response, not sending the request.

## 1. Fundamentals

Client-side request forgery is often shortened to CSR or called client-side CSRF. An attacker causes script in a page to issue a request with the user's credentials. The request may target the same site or another site the user trusts. Because the browser attaches cookies automatically, the target treats the request as authenticated.

This topic differs from classic CSRF in the delivery mechanism. Classic CSRF uses a form, image, or link that the browser submits without script. Client-side request forgery uses `fetch`, `XMLHttpRequest`, WebSocket, or a script that builds a request from attacker-controlled data. The server-side foundation is in [[CSRF-Fundamentals]] and browser controls in [[Browser-CSRF-Defenses]].

### Why this deserves its own note

Modern single-page applications make many requests from JavaScript. Each request is a place where untrusted data can influence the URL, method, body, or headers. A flaw that changes a request destination is easy to miss in a code review that only looks at HTML forms. Attackers also use this technique to turn a same-site XSS into a request against an internal service.

### Key terms

- Fetch. The `fetch` JavaScript API that sends network requests and returns a promise.
- XHR. XMLHttpRequest, the older request API.
- Ambient credential. A credential the browser attaches automatically, such as a cookie.
- Preflight. A CORS check that the browser performs before certain cross-origin requests.
- Same-site. A relationship based on scheme and registrable domain, not on full origin.

## 2. Technical internals

### A request built from attacker data

```javascript
// Vulnerable: the path comes from the URL fragment.
const action = location.hash.slice(1);
fetch("/api/" + action, { method: "POST", credentials: "include" });
```

If an attacker can set the fragment to `deleteAccount`, the page sends an authenticated POST to that endpoint when the victim opens the crafted link. The script runs in the trusted origin, so the request carries the victim's cookies. The `credentials: "include"` option tells fetch to send cookies for cross-origin calls; same-origin calls send them by default.

### Why CORS does not stop this

A common misconception is that CORS prevents cross-origin requests. CORS is a read control. The browser uses it to decide whether JavaScript may see a response. It does not ask permission before sending a simple request. The Same-Origin Policy blocks reading, but state change happens on the server regardless. See [[CORS-Architecture]] and [[Same-Origin-Policy]].

```javascript
// A cross-site form can be submitted with no preflight at all.
// The target may change state even when the response is unreadable.
fetch("https://target.example/transfer", {
  method: "POST",
  mode: "no-cors",
  credentials: "include",
  body: "amount=100"
});
```

With `mode: "no-cors"`, the browser sends a simple request and returns an opaque response. The attacker cannot read it, but if the endpoint changes state, the attack succeeds.

### JSON-based requests

Many APIs accept JSON in the body. A simple cross-site form cannot set the `Content-Type` header to `application/json`, so servers often assume JSON requests are safe from CSRF. That assumption fails when a page in the trusted origin is tricked into making the request through XSS or a client-side flaw. It also fails when CORS misconfiguration allows a custom content type.

```javascript
// Request from script running in the trusted origin.
fetch("/api/transfer", {
  method: "POST",
  credentials: "include",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ to: "attacker", amount: 100 })
});
```

The server sees a valid session cookie and a correct JSON body. Only an anti-CSRF token or an origin check distinguishes this from a legitimate user action.

### Preflight and what it does

A cross-origin request with a custom header or a non-simple content type triggers a preflight `OPTIONS` request. The browser sends `Origin` and `Access-Control-Request-Method`. The server responds with allowed origins, methods, and headers. If the response does not allow the request, the browser does not send the real request. This can stop some client-side forgeries, but it only applies to cross-origin fetch. Same-origin requests never preflight. See [[CORS-Preflight-Requests]].

### Fetch metadata and origins

The browser adds `Sec-Fetch-Site`, `Sec-Fetch-Mode`, and `Sec-Fetch-Dest` headers to requests. Server code can reject state-changing requests where `Sec-Fetch-Site` is `cross-site`. These headers cannot be set by page script, so they are a reliable signal. See [[Browser-CSRF-Defenses]].

### Service workers as amplifiers

A service worker that intercepts requests can turn one client-side flaw into a persistent one. If an attacker registers a malicious service worker or poisons a cache, the worker can rewrite future requests from the page. Scope rules limit workers to a path, but an overlooked upload endpoint can host a worker script. See [[Service-Worker-Abuse]].

## 3. Security analysis

### Threat model

The attacker controls data that influences a request built in client-side code, or controls a page that can cause such code to run in a victim's browser. The attacker wants a state change on a target where the user is authenticated.

### Root cause

The application treats ambient credentials as proof of intent and builds requests from untrusted data without an explicit intent check.

### Prerequisites for exploitation

- A victim with an active session on the target.
- Client code that builds a request from attacker-influenced input, or script execution in the page.
- A state-changing endpoint reachable with cookies.
- No token, origin check, or fetch metadata check that rejects the forged request.

### Impact

Unauthorized state changes such as transfers, password resets, data deletion, configuration changes, and silent enrollment of the victim into attacker-controlled settings. When the target is an internal service reachable from the browser, the impact can include access to resources not exposed on the public internet.

### Detection

- Review client code for `fetch` and `XMLHttpRequest` calls that concatenate user input into URLs.
- Check that state-changing APIs require a token or origin validation.
- Inspect server logs for unexpected `Origin` and `Sec-Fetch-Site` values.
- Test with a local page that sends a harmless request and confirm the server rejects it.
- Use browser devtools network tab to see which headers the browser adds automatically.

### Defense layers

1. Require a synchronizer token on every state-changing request, including JSON APIs.
2. Validate `Origin` and `Referer` on the server.
3. Apply fetch metadata checks through a resource isolation policy.
4. Set `SameSite=Lax` or `Strict` on session cookies.
5. Build request URLs from a fixed allowlist of endpoints, never from raw user strings.
6. Avoid `credentials: "include"` for cross-origin calls that do not need it.
7. Keep GET safe and free of state changes.
8. Protect the page against XSS, because XSS defeats most client-side request controls. See [[Browser-XSS-Defenses]].

### Limitations

SameSite cookies do not stop requests made from the same site. A compromised sibling subdomain can still forge requests. Tokens stored in page JavaScript can be read by XSS. Fetch metadata headers are present in modern browsers but not in older ones, so a fallback is needed. CORS preflight cannot be relied on as a security boundary.

## 4. Practical implementation

The demo below uses a local server and dummy data. It shows a vulnerable request builder and a secured version with an allowlist and token.

```javascript
// client.js - loaded by a local page on 127.0.0.1:8040.
// Vulnerable: any path from the fragment is accepted.
function vulnerableSend() {
  const path = location.hash.slice(1);
  return fetch("http://127.0.0.1:8040/api/" + path, {
    method: "POST",
    credentials: "include"
  });
}

// Secure: fixed endpoints and a token from a meta tag.
const ALLOWED = new Set(["profile", "preferences"]);

function secureSend(action) {
  if (!ALLOWED.has(action)) {
    throw new Error("Action not allowed");
  }
  const token = document.querySelector('meta[name="csrf-token"]').content;
  return fetch("http://127.0.0.1:8040/api/" + action, {
    method: "POST",
    credentials: "same-origin",
    headers: {
      "Content-Type": "application/json",
      "X-CSRF-Token": token
    },
    body: JSON.stringify({ value: "dummy" })
  });
}
```

The vulnerable function concatenates a string into the URL. The secure function checks the action against a set, reads a token from a meta tag, and uses `same-origin` credentials. The token must be generated per session on the server.

```html
<!doctype html><html><head>
<meta name="csrf-token" content="dummy-token-from-server">
</head><body>
<button onclick="vulnerableSend()">Send vulnerable request</button>
<button onclick="secureSend('profile')">Send secure request</button>
<script src="client.js"></script>
</body></html>
```

Save the HTML and JavaScript in one folder and serve it with `python -m http.server 8040 --bind 127.0.0.1`. Open the page with a fragment such as `#deleteAccount` and call `vulnerableSend()` from the console. Then call `secureSend("deleteAccount")` and observe that it throws.

```python
# server.py - minimal local receiver with an origin check.
from http.server import BaseHTTPRequestHandler, HTTPServer

class Handler(BaseHTTPRequestHandler):
    def do_POST(self):
        origin = self.headers.get("Origin")
        site = "http://127.0.0.1:8040"
        if self.headers.get("Sec-Fetch-Site") == "cross-site" or \
           (origin and origin != site):
            data = b"rejected"
        else:
            data = b"accepted"
        self.send_response(200)
        self.send_header("Content-Type", "text/plain; charset=utf-8")
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)

HTTPServer(("127.0.0.1", 8040), Handler).serve_forever()
```

This receiver rejects requests that the browser marks as cross-site or that carry a foreign `Origin`. Run it instead of the static server if you want to test server-side checks. Do not expose it beyond loopback.

> [!note]+ Illustrative output
>
> The strings "accepted" and "rejected" describe expected responses in this lab. They are not captured logs. Browser versions differ in which fetch metadata headers they send.

## 5. Advanced topics

### Single-page application tokens

Applications that keep tokens in memory and send them in an `Authorization` header remove ambient authority from the request. This stops classic request forgery because an attacker page cannot set the header for a cross-origin simple request. The trade-off is that XSS can steal the token, so script injection defense becomes even more important. See [[Token-Theft-and-Storage]].

### Business flow abuse

When an action is technically authorized but harmful, the issue is business logic rather than CSRF. For example, an attacker may force repeated purchases of a low-cost item. Rate limiting and anomaly detection help. See [[Business-Logic-Vulnerabilities]].

### WebSocket handshakes

WebSockets begin with an HTTP upgrade request that carries cookies. Cross-origin WebSocket connections are possible, so state changes over a socket need origin validation. See [[WebSocket-Security-Issues]].

## Summary

Client-side request forgery uses JavaScript to send unwanted authenticated requests. CORS does not prevent it, and JSON bodies are not a magic defense. Require tokens, validate origins, apply fetch metadata checks, build URLs from allowlists, and keep pages free of XSS. Verify with local requests only.

## Worked Case Study: The Fragment That Chose the Endpoint

A single-page application reads its next action from the URL fragment and passes it to `fetch`. An attacker crafts a link with a fragment that names a destructive endpoint. The victim opens the link while logged in. The app builds the request in its own origin, so cookies are attached automatically.

```mermaid
sequenceDiagram
  participant A as Attacker link
  participant V as Victim page
  participant S as Target API
  A->>V: Open URL with crafted fragment
  V->>V: Read fragment into action variable
  V->>S: fetch with session cookies
  S->>S: Validate token and origin
  S-->>V: Accept or reject
```

The server check is the decisive step. The browser cannot tell whether the user intended the action. The URL fragment never reaches the server, so a server-side check on the path alone cannot help.

### Applying defenses

1. Replace fragment-driven endpoints with a fixed allowlist of actions.
2. Add a synchronizer token to the request body or a custom header.
3. Check `Origin` and `Sec-Fetch-Site` on the server.
4. Set `SameSite=Lax` or `Strict` on the session cookie.
5. Remove the ability to read a token from the DOM with XSS prevention.

Run the local demo with both the vulnerable and secure functions. Compare the network tab entries. The difference is the presence of a token and the rejection of an unknown action.

## Comparison With Other Request Attacks

|Attack|Who sends the request|How credentials travel|Primary fix|
|---|---|---|---|
|Classic CSRF|Browser from a foreign page|Cookie attached automatically|Token and SameSite|
|Client-side forgery|Script in a trusted page|Cookie attached automatically|Allowlist and token|
|XSS|Attacker script in the page|Cookie or token available|Encoding and CSP|
|SSRF|Server process|Server credentials|Allowlist and egress filter|

Client-side forgery sits between classic CSRF and XSS. It needs the ambient credential of CSRF but uses the script position of XSS. Fixing XSS removes the most powerful version, while tokens and origin checks remove the basic version. See [[SSRF-Fundamentals]] for the server-side cousin.

## Detection Notes

Log the originating page for each state-changing API call. In a browser, that means recording `Origin` and `Sec-Fetch-Site`. Alert when a state-changing request comes from an unexpected origin or when the action name is not in the known set. A client-side flaw often produces requests with valid tokens but unusual action paths, so path allowlisting on the server is useful.

Add a test that calls the secure function with an unknown action and asserts that it throws before any network request. This catches regressions when developers add new actions quickly.

### Common mistakes

- Assuming JSON content type prevents cross-origin requests.
- Using `credentials: "include"` everywhere by habit.
- Building a URL from a query parameter without checking it against a set.
- Treating CORS as an authorization mechanism.
- Forgetting that a service worker can rewrite a request after it leaves the page.

## Summary Table

|Control|Stops basic forgery|Stops XSS-driven forgery|
|---|---|---|
|SameSite cookie|Yes|No|
|Synchronizer token|Yes|No if XSS can read it|
|Origin check|Yes|No if script runs in origin|
|Allowlist of actions|Yes|Partly|
|XSS prevention|Indirect|Yes|

Use controls from both columns. The first column handles foreign pages, and the last row handles hostile script in your own page.

## Extended Discussion

### Request Context as a First-Class Signal

Modern browsers give servers more than a URL and a cookie. They describe the context of a request through fetch metadata headers. `Sec-Fetch-Site` tells whether the request came from the same origin, the same site, or a cross-site page. `Sec-Fetch-Mode` tells whether it is a navigation, a CORS request, or a no-cors request. `Sec-Fetch-Dest` tells where the result will go, such as a document, an image, or a worker.

These headers are generated by the browser, not by page script. A server can use them to build a resource isolation policy that rejects state-changing cross-site requests. This closes many client-side forgery paths without changing every endpoint. Roll out the policy in monitoring mode first because legitimate cross-site partners exist.

### Why JSON Is Not a Shield

Many teams believe a JSON content type stops cross-site requests because a form cannot set `Content-Type: application/json`. That is true for a plain form, but it fails in three situations. First, a page with script execution in the trusted origin can send JSON with fetch. Second, a CORS misconfiguration may allow a foreign origin to send the custom content type after a successful preflight. Third, an endpoint that accepts multiple content types may fall back to form parsing.

The robust rule is to require an intent token on every state-changing request, regardless of content type. Content type checks belong in the input validation layer, not in the authorization layer.

### Token Placement

A token can live in a hidden form field, a response header that client script reads, or a custom request header. Each has trade-offs. A hidden field works for classic forms but requires the page to carry it. A meta tag works for single-page applications, but XSS can read it. A custom header works well for APIs and is not sent by simple cross-site forms.

The token must be bound to the user session and compared in constant time. A global token shared by all users is weak because an attacker can obtain it by creating an account. See [[Synchronizer-Tokens]].

### Relationship to Browser Storage

Where a token is stored affects which flaws can steal it. An HttpOnly cookie cannot be read by script, but it travels automatically. A token in memory is not persisted, but a page reload loses it. A token in localStorage is convenient and dangerous because any script on the origin can read it. Choose storage based on the threat model, not on convenience. See [[Secure-Token-Storage]].

### Testing Matrix

Create a local table with these rows:

|Sender|Request type|Expected result after fix|
|---|---|---|
|Same-origin page|JSON POST with token|Accepted|
|Same-origin page|JSON POST without token|Rejected|
|Foreign page|Form POST|Rejected|
|Foreign page|no-cors fetch|Rejected or no state change|
|Foreign page|CORS preflight|Rejected by server policy|

Run each row against your local server and record the status code and the server-side state change. A request that returns an error but still changes state is a failed fix.

### Self-Check Questions

1. Does CORS stop a cross-site form submission? No. It controls reading responses, not sending requests.
2. What does `credentials: "include"` change? It allows a cross-origin fetch to send cookies.
3. Why is a custom header useful? Simple cross-site forms cannot set one.
4. What happens if a token is global instead of per session? An attacker can fetch it from their own session and reuse it.
5. Why must GET remain safe? A top-level navigation or image tag can trigger it without script.

## Key Takeaways

Client-side request forgery is a request problem with a client-side entry point. The browser sends credentials automatically, and the server must add proof of intent. Keep GET safe, require tokens on every write, validate origins, and build request URLs from fixed sets. CORS controls reading and cannot stop a write. Fetch metadata gives the server a browser-generated signal that page script cannot forge. XSS defeats tokens because script on the origin can read them, so script injection defense is part of request forgery defense. Test both the vulnerable and secure paths on loopback with dummy accounts, and record which headers the browser added for you.

When you review a single-page application, trace each `fetch` call from its source to the server check. If any part of the URL comes from a URL parameter, fragment, or message, treat it as untrusted. If a state-changing call lacks a token, file a finding. If credentials are sent cross-origin without a specific need, remove `credentials: "include"`. These reviews take minutes and catch the most common flaws.

## References

- [Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [Cross-Origin Resource Sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [Fetch Metadata Request Headers](https://www.w3.org/TR/fetch-metadata/) — World Wide Web Consortium. Accessed 2026-11-26.
- [CSRF](https://portswigger.net/web-security/csrf) — PortSwigger. Accessed 2026-11-26.
