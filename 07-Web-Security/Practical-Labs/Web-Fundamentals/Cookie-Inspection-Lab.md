---
title: Cookie Inspection Lab
aliases:
  - Browser Cookie Attributes Lab
tags:
  - web-security
  - practical-lab
  - cookies
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Cookie Inspection Lab

> [!info]+ Key idea
>
> A cookie is a small piece of state the browser stores and sends back automatically. Its attributes decide when it is sent and who can read it. In this lab you set cookies with different attributes on a local server and observe the browser's behavior.

## Title

Cookie Inspection Lab. A local study of `Set-Cookie` attributes, scope, and client-side visibility.

## Objective

You will set cookies with different attributes from a server on `127.0.0.1`. You will inspect them in `curl` and browser devtools. You will compare a plain cookie with one that uses `HttpOnly`, `Secure`, `SameSite`, `Path`, and `Max-Age`. You will show which cookies JavaScript can read and which it cannot.

## Difficulty

Beginner to intermediate.

## Learning Outcomes

After finishing this lab, you can:

1. Explain how `Set-Cookie` creates a cookie and how the `Cookie` header sends it back.
2. Explain the effect of `HttpOnly`, `Secure`, `SameSite`, `Path`, and `Max-Age`.
3. Use browser devtools to inspect cookie attributes.
4. Show that `document.cookie` cannot read an HttpOnly cookie.
5. Distinguish session cookies from persistent cookies.
6. Explain why cookie scope and attributes matter for session security.

## Prerequisites

- Python 3.11 or newer.
- `curl` 8 or newer.
- A browser with Application or Storage developer tools.
- Basic HTTP knowledge from [[HTTP-Request-Response-Lab]].

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Runs the local cookie server. |
| `curl` | Sends requests and displays `Set-Cookie` headers. |
| Browser devtools | Shows stored cookies and their attributes. |
| Text editor | Edits the server script. |

## Software Versions

Use Python 3.11, `curl` 8.x, and any current browser. Record your versions.

```bash
python --version
curl --version
```

These commands print versions. The lab uses only the Python standard library.

## Lab Architecture

The server sets several cookies in one response. The browser stores them and sends matching cookies on later requests. `curl` stores cookies in a file when asked. You inspect all three views: header, browser store, and JavaScript view.

```mermaid
flowchart LR
  S["Local server 127.0.0.1 8092"] --> H["Set-Cookie headers"]
  H --> B["Browser cookie store"]
  H --> F["curl cookie jar file"]
  B --> J["document.cookie view"]
  B --> R["Cookie header on next request"]
  R --> S
```

The diagram shows one server and two clients. The browser applies attribute rules. `curl` with a cookie jar follows the same store-and-send pattern. Comparing the two makes the behavior visible.

## Environment Setup

```python
# cookie_server.py - local server on 127.0.0.1:8092.
from http.server import BaseHTTPRequestHandler, HTTPServer
from urllib.parse import urlparse, parse_qs

PAGE = b"<!doctype html><html><body><h1>Cookie lab</h1><pre id='out'></pre></body></html>"

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        cookies = self.headers.get("Cookie", "none")
        body = PAGE + ("<p>Server saw: " + cookies + "</p>").encode()
        self.send_response(200)
        self.send_header("Content-Type", "text/html; charset=utf-8")

        # Plain cookie, readable by JavaScript.
        self.send_header("Set-Cookie", "guest=dummy1; Path=/")

        # HttpOnly cookie, not readable by JavaScript.
        self.send_header("Set-Cookie",
                         "session=dummy2; Path=/; HttpOnly; SameSite=Lax")

        # Persistent cookie with an expiry.
        self.send_header("Set-Cookie",
                         "prefs=theme=light; Path=/; Max-Age=3600; SameSite=Lax")

        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

HTTPServer(("127.0.0.1", 8092), Handler).serve_forever()
```

The server sets three cookies. `guest` has no security attributes. `session` is HttpOnly and SameSite=Lax. `prefs` is persistent with a one-hour lifetime. The page echoes the `Cookie` header so you can see which cookies the client sends back.

Note that `Secure` is intentionally omitted. On `http://127.0.0.1`, browsers accept Secure cookies on localhost in many cases, but to keep the demonstration simple we test the attribute separately in the procedure.

```bash
python cookie_server.py
```

Run it in one terminal.

## Safety Requirements

> [!warning]+ Authorized use only
>
> Contact only `127.0.0.1:8092`. Use dummy cookie values such as `dummy1`. Never place a real session token in this lab.

- Do not set cookies for public domains from this lab.
- Do not reuse a real application cookie value here.
- Clear the local cookies at the end so later labs start clean.
- Keep the server bound to loopback.

## Step-by-Step Procedure

1. Start the server.
2. Use `curl -i` once and locate the three `Set-Cookie` headers.
3. Use a cookie jar: `curl -c jar.txt -b jar.txt http://127.0.0.1:8092/` twice. The second request should echo the stored cookies.
4. Open the page in a browser and inspect cookies in devtools. Read the attributes column.
5. In the browser console, run `document.cookie`. Confirm that `guest` and `prefs` appear but `session` does not.
6. Try `document.cookie = "injected=dummy3"` and reload. Confirm the browser sends the new cookie back.
7. Add a `Secure` attribute to the `session` cookie in the server file, restart, and reload. Confirm whether the browser stores it over plain HTTP on localhost.
8. Change `SameSite=Lax` to `SameSite=Strict` and note the attribute in devtools.
9. Delete all cookies for `127.0.0.1` in devtools and stop the server.

## Commands and Code

```bash
curl -i http://127.0.0.1:8092/
```

This shows the three `Set-Cookie` headers. Read each attribute. `Path=/` makes the cookie available to all paths on the host.

```bash
curl -c jar.txt -b jar.txt http://127.0.0.1:8092/
curl -c jar.txt -b jar.txt http://127.0.0.1:8092/
```

`-c jar.txt` saves received cookies to a file. `-b jar.txt` loads cookies from that file for the request. Run the command twice. The echoed header on the second run shows the stored cookies. This is a cookie jar, the same idea the browser uses.

```javascript
// Browser console: see which cookies JavaScript can read.
console.log(document.cookie);
// Expected: guest=dummy1; prefs=theme=light
// The HttpOnly session cookie is absent.
```

This command reads cookies visible to script. HttpOnly cookies are excluded by the browser. This is the single most important attribute for session cookies.

```javascript
// Add a client-side cookie to observe the round trip.
document.cookie = "injected=dummy3; Path=/; SameSite=Lax";
console.log(document.cookie);
```

A page can create cookies through `document.cookie`. If a session cookie is not HttpOnly, XSS can steal it. See [[Browser-XSS-Defenses]].

```python
# Secure attribute variant to add in the server file.
self.send_header("Set-Cookie",
                 "session=dummy2; Path=/; HttpOnly; Secure; SameSite=Lax")
```

Adding `Secure` tells the browser to send the cookie only over HTTPS. On localhost, browsers often treat `http://localhost` as trustworthy for Secure cookies. Confirm the exact behavior in your browser rather than assuming.

## Expected Output

Illustrative output, not captured evidence.

```text
Set-Cookie: guest=dummy1; Path=/
Set-Cookie: session=dummy2; Path=/; HttpOnly; SameSite=Lax
Set-Cookie: prefs=theme=light; Path=/; Max-Age=3600; SameSite=Lax
```

On the second `curl` run, the echoed line is similar to:

```text
Server saw: guest=dummy1; session=dummy2; prefs=theme=light
```

In the browser console, `document.cookie` shows only the non-HttpOnly cookies. The exact order depends on the browser.

## Technical Explanation

A cookie is a name-value pair stored by the browser. The server creates it with `Set-Cookie`. The browser sends matching cookies back in the `Cookie` header on each request. Matching depends on domain, path, and scheme. This automatic behavior is called ambient authority: the credential travels without the user doing anything.

Attributes control the rules:

- `Path` limits which request paths carry the cookie.
- `Domain` broadens the scope to a parent domain. An absent Domain means host-only.
- `HttpOnly` hides the cookie from `document.cookie`.
- `Secure` allows the cookie only over HTTPS.
- `SameSite` controls cross-site sending. `Lax` is the modern default when the attribute is absent.
- `Max-Age` and `Expires` make the cookie persistent. Without them, it is a session cookie.
- `Priority` gives the browser a hint about which cookie to keep when storage is full.

Cookie prefixes add further rules. A name beginning with `__Host-` requires Secure, Path=/, no Domain, and HTTPS. A name beginning with `__Secure-` requires Secure. See [[Cookie-Prefixes]].

SameSite is central to cross-site attack defense. `Strict` sends the cookie only for same-site requests. `Lax` also sends it on top-level GET navigations. `None` sends it everywhere but requires Secure. The word "site" groups schemes and registrable domains, so `a.example.com` and `b.example.com` are the same site. See [[SameSite-Cookies-CSRF]] and [[Cookie-Scope]].

The browser also partitions cookies by top-level site in modern versions. This limits cross-site tracking and changes some attack conditions.

### Extended Cookie Reference

A cookie has a name, a value, and a set of attributes. The browser stores it and selects which requests receive it. Selection depends on domain, path, and scheme. A cookie with `Domain=example.com` is sent to all subdomains, while a host-only cookie is sent only to the exact host. A cookie with `Path=/account` is not sent to `/public`. These rules are match rules, not access controls. A script on a matching path can still read a non-HttpOnly cookie.

The `Expires` attribute uses a date, while `Max-Age` uses seconds from now. If both are present, `Max-Age` takes precedence. If neither is present, the cookie is a session cookie and is removed when the browser session ends, although session restoration can bring it back. Persistent cookies survive restarts.

Cookie prefixes add requirements that the browser enforces. `__Host-` requires a secure origin, `Path=/`, no Domain attribute, and the Secure flag. `__Secure-` requires a secure origin and the Secure flag. A server that sets a prefixed cookie incorrectly will find that the browser drops it. See [[Cookie-Prefixes]].

### Cookies and Cross-Site Attacks

Cross-site request forgery depends on the browser attaching cookies to foreign-origin requests. `SameSite=Lax` blocks cookies on most cross-site subrequests but allows them on top-level GET navigations. `SameSite=Strict` blocks those too but can break legitimate entry flows. `SameSite=None` allows all cross-site sending and requires `Secure`. The choice is a trade-off between usability and attack surface. See [[SameSite-Cookies-CSRF]].

Third-party cookies are increasingly blocked or partitioned by browsers. Partitioning gives each top-level site its own cookie jar for embedded content. This reduces tracking but also changes analytics and single sign-on behavior. Test your flows in current browsers.

### Cookie Size and Limits

Browsers limit cookie count and size per domain, often around 180 cookies and 4096 bytes per cookie, though exact values differ. Exceeding the limit causes the browser to drop older cookies. An application that stores large state in cookies can lose session data unpredictably. Use cookies for identifiers and keep the state on the server.

### Self-Check Questions

1. Which attribute hides a cookie from JavaScript? `HttpOnly`.
2. Which attribute requires HTTPS? `Secure`.
3. What does `SameSite=Lax` still allow? Top-level GET navigations.
4. What is the difference between host-only and domain-scoped cookies? Domain-scoped cookies are shared with subdomains.
5. Why should cookie values be identifiers rather than data? Size limits and exposure risk.

### Adding Evidence to Your Notes

Record the attribute table exactly as devtools shows it. Add a line stating which cookies your script could read. Add another line for the cookie the server saw on the second request. These three pieces form a complete round-trip record for a session credential.

## Security Analysis

Cookies are the most common session credential on the web. Their attributes decide how strong that credential is.

- Without HttpOnly, XSS can read the cookie. See [[Browser-XSS-Defenses]].
- Without Secure, the cookie can travel over HTTP and be observed on a network.
- Without SameSite, cross-site requests can carry the cookie, enabling CSRF. See [[Browser-CSRF-Defenses]].
- A broad `Domain` lets a sibling subdomain influence the cookie.
- A long `Max-Age` increases the window in which a stolen cookie is valid.
- A cookie without `Path=/` may not be sent where the application expects, causing inconsistent behavior.

Session management adds rotation, expiration, and revocation on the server. Cookies alone are not a session system. See `04-Authentication-Security/` for the full lifecycle.

### Further Practice

Add a fourth cookie with a `Path=/lab` scope and confirm that it is not sent to a request outside that path. Add a cookie with `__Host-` as its name prefix over the plain HTTP localhost origin and observe whether the browser stores it; record the exact browser behavior instead of assuming. Set a cookie with `Max-Age=10`, wait, and watch it disappear from devtools. These three exercises cover scope, prefixes, and lifetime.

### Cookie Review Checklist

When you inspect a session cookie in a real assessment, ask the following questions. Is it HttpOnly? Is it Secure? What is its SameSite value? What Domain and Path are set? Is it persistent, and for how long? Does the name use a security prefix? Is the value a random identifier rather than readable data? Is the cookie sent over HTTP anywhere? Each answer changes the session's attack surface. See [[Secure-Cookie-Attributes]] for the full guidance.

### Triple-Site and Cross-Site Behavior

Browsers classify relationships as same-site and cross-site. A link from another registrable domain is cross-site. A link from a sibling subdomain is same-site but cross-origin. SameSite cookies treat both differently from Same-Origin Policy, which cares about origins. This distinction explains why a cookie can be sent in a same-site cross-origin request. Test with two local hostnames that map to loopback if your machine allows it, or record the limitation if it does not.

### Common Errors

A frequent mistake is believing `Path` is an access control. It is only a send rule. Script on the same origin can read a non-HttpOnly cookie regardless of path. Another mistake is setting Secure on an HTTP-only development site and assuming the cookie works everywhere. Localhost exceptions vary. A third mistake is using a domain-scoped cookie when a host-only cookie would do, which widens exposure to subdomains.

### Self-Check

State which attribute blocks script reads. State which attribute blocks HTTP transport. State what `SameSite=Lax` still allows. Explain the difference between persistent and session cookies. Explain why a broad Domain attribute increases risk. Keep your answers with the lab notes for later review.

## Verification

You completed the lab when:

1. `curl -i` shows three `Set-Cookie` headers.
2. A second `curl` with the same jar echoes all three cookies.
3. Devtools lists all three cookies with their attributes.
4. `document.cookie` omits the HttpOnly cookie.
5. A client-created cookie appears on the next request.
6. Changing `Max-Age` changes the persistence column in devtools.
7. All cookies were scoped to the local host and deleted at the end.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Cookie not stored | Invalid attribute combination | Check Path and Domain values. |
| HttpOnly cookie appears in console | Wrong cookie inspected | Confirm you read `session`, not `guest`. |
| Secure cookie missing on HTTP | Browser enforces HTTPS | Use the localhost exception or serve over HTTPS. |
| `curl` does not resend cookies | Missing `-b jar.txt` | Add both `-c` and `-b` with the same file. |
| Cookies from an old lab appear | Stale local state | Clear all cookies for the host in devtools. |

## Cleanup

1. In devtools, delete all cookies for `127.0.0.1`.
2. Delete `jar.txt` created by `curl`.
3. Stop the server with Ctrl+C.
4. Confirm no listener remains on port 8092.
5. Do not delete your notes about attribute effects.

## Review Questions

1. Which attribute prevents JavaScript from reading a cookie?
2. Which attribute prevents a cookie from being sent over HTTP?
3. What does `SameSite=Lax` allow that `Strict` does not?
4. What is the difference between a session cookie and a persistent cookie?
5. Why is a broad `Domain` attribute risky?
6. How does a cookie jar in `curl` resemble a browser cookie store?
7. Why are cookies described as ambient authority?

## References

- [RFC 6265: HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265) — Internet Engineering Task Force. Accessed 2026-11-26.
- [Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [SameSite cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie/SameSite) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [Secure Cookie Attributes](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
