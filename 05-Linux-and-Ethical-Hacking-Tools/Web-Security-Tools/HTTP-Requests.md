---
title: HTTP Requests for Security Testing
aliases:
  - HTTP Requests
  - Request Messages in Web Testing
tags:
  - web-security
  - http
  - requests
  - tools
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# HTTP Requests for Security Testing

> [!info]+ Key idea
>
> An HTTP request is the complete set of instructions a client sends to a server. Every part of it is under the tester's control in a proxy, and changing one part at a time is the most reliable way to learn how an application behaves.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## The structure of a request

An HTTP request has a request line, a set of headers, a blank line, and an optional body. The request line comes first and contains three fields separated by spaces: the method, the target, and the protocol version. A typical line reads `GET /index.html HTTP/1.1`. The method says what the client wants to do. The target is usually a path with an optional query string. The version tells the server which rules to follow.

Headers follow, one per line, in the form `Name: value`. Header names are case insensitive, though tools usually preserve whatever case the client used. Values may contain parameters separated by semicolons, which is why a semicolon inside a Mermaid label is dangerous but a semicolon in a real header is normal. The blank line after the last header is required by the grammar. The body, when present, begins immediately after that line.

> [!note]+ Where this fits
>
> The general protocol theory is in `01-Networking-Fundamentals/`. This note concentrates on what a tester reads and edits. The vulnerabilities that request manipulation can reveal are documented in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## The request target and where parameters live

The target in the request line is not the full URL. It is normally the path and query portion. When a browser requests `http://lab.local:8080/search?q=test`, the request line contains `GET /search?q=test HTTP/1.1` and a separate `Host: lab.local:8080` header supplies the host and port. A tester who edits only the visible URL in a browser may miss the fact that the request target is derived from it.

Parameters can appear in several locations, and each has different properties.

- Query string parameters follow a question mark in the request target. They are easy to see in browser history, server logs, and referrer headers.
- Body parameters appear after the blank line, commonly encoded as form data or JSON. They are less visible in logs but just as controllable.
- Path parameters are portions of the path itself, such as a numeric identifier in `/user/42/profile`.
- Cookie parameters travel in the Cookie header and are often used for sessions and preferences.
- Header parameters are custom headers such as `X-Forwarded-For` that some applications read.

The same logical value can sometimes be moved between locations. A server that accepts an identifier only from the query string but also reads it from the body may be vulnerable to parameter pollution, a topic covered in the web security domain. Testing this requires editing the raw request rather than filling in a form.

## Request methods in practice

The method tells the server which operation the client intends. GET and POST dominate normal traffic, but a tester should understand the others because misconfigured servers often accept them unexpectedly.

| Method | Body normally present | Idempotent by design | Testing note |
|---|---|---|---|
| GET | No | Yes | Parameters in the URL, frequently logged |
| POST | Yes | No | Most form submissions and API writes |
| PUT | Yes | Yes | Replaces a resource at the given path |
| PATCH | Yes | No | Applies a partial change |
| DELETE | Optional | Yes | Removes a resource |
| OPTIONS | No | Yes | Lists methods the server allows |
| HEAD | No | Yes | Same as GET but without a body |

Idempotent means that repeating the request should have the same effect as sending it once. This is a design promise, not a guarantee; an application can implement GET in a way that changes state, and testers should watch for that. Changing a GET to a POST or PUT is a common way to discover that an action is available through a method that the interface does not expose.

## Reading a request in Burp

Burp Suite presents requests in a message editor with two main views. The raw view shows the exact text with the request line, headers, blank line, and body. The pretty view formats structured content such as JSON or XML so that it is easier to read. A third view in many tools shows parameters as a grid, where each parameter has a name, a value, and a location.

How a request moves through Burp is worth repeating because it explains what you are editing. The browser sends to the proxy listener. Burp shows the request in the Intercept tab and stops it. At this point the bytes exist only inside Burp, and the server has seen nothing. You edit the text, then press Forward. Burp sends your edited version to the application. The application's response comes back through Burp, is recorded in HTTP history, and is forwarded to the browser unless a response intercept rule stops it again.

To send the same request repeatedly without using the browser, right click it in HTTP history or the intercept view and choose Send to Repeater. Repeater keeps a copy that you can modify and resend. This is the safest way to test one parameter at a time. The workflow is detailed in [[Repeater]] and [[Request-Manipulation]].

> [!warning]+ Interception is a pause, not a filter
>
> When Intercept is on, every matching request waits for you. If you walk away from the keyboard, the browser appears frozen. Turn interception off when you are finished, or close the lab browser, to avoid confusing later work.

## Editing requests safely

A reliable editing routine has four habits.

First, save the original request. In Burp, sending it to Repeater preserves a copy. On the command line, write it to a file before changing it.

Second, change one thing at a time. If you alter a method, a parameter, and a cookie together, you cannot tell which change caused the result. Revert between tests or keep separate Repeater tabs.

Third, watch derived fields. If you lengthen the body, Content-Length must change. Burp updates it automatically in its message editor, but hand written requests in netcat do not. If you change the Host header, a virtual host based application may return a different site entirely.

Fourth, keep the session valid. Some applications bind a token to a request detail. If you remove a cookie that the server expects, you may see a login page instead of the response you wanted, and the test result becomes meaningless.

## Command line request construction

Curl builds requests quickly and is useful for confirming an idea before moving to a proxy.

```bash
# A GET request with two query parameters and a custom header
curl -i -H "X-Lab-Mode: test" "http://127.0.0.1:8080/search?q=demo&page=1"

# A POST request with JSON content
curl -i -X POST -H "Content-Type: application/json" -d '{"user":"test","role":"user"}' http://127.0.0.1:8080/api/update

# A request with an explicit method and no body
curl -i -X OPTIONS http://127.0.0.1:8080/api/update

# Save verbose request and response details to a file for study
curl -v "http://127.0.0.1:8080/search?q=demo" > lab-request.txt 2>&1
```

The `-i` flag includes response headers. `-X` selects the method. `-H` adds a header, and repeating it adds several. `-d` supplies the body. `-v` prints both sides of the conversation. All targets are local lab addresses and all values are dummy values.

For complete control, netcat sends exactly what you type.

```bash
nc 127.0.0.1 8080
POST /api/update HTTP/1.1
Host: 127.0.0.1:8080
Content-Type: application/json
Content-Length: 29
Connection: close

{"user":"test","role":"user"}
```

The Content-Length value must equal the number of bytes in the body. Counting by hand is error prone, so use this technique mainly for learning and use Burp or curl for real work.

## Security analysis of request handling

From the server's perspective, every request is hostile input until proven otherwise. The application cannot trust the method, the path, the headers, or the body. Vulnerabilities appear when a value crosses from the request into a sensitive operation without validation.

Common examples include SQL injection when a query parameter is placed into a database statement, command injection when a parameter becomes part of a shell command, and cross site scripting when a parameter is written into an HTML page without encoding. Access control flaws appear when a request for another user's identifier is accepted because the server trusts an identifier rather than checking the session owner. All of these are explored in `07-Web-Security/`.

Detection during testing means observing a response that differs in a meaningful way after a single controlled change. Mitigation means validating input on the server, using parameterised queries, encoding output, and checking authorization on every request. A proxy is equally useful to a defender who wants to confirm that a fix changed the server's behaviour.

## Advanced request topics

Content types change how a server parses the body. `application/x-www-form-urlencoded` uses name and value pairs separated by ampersands. `multipart/form-data` uses boundaries and is used for file uploads. `application/json` uses a structured object. Changing the Content-Type without changing the body is a classic way to discover parser differences, but it also produces many meaningless failures, so record each attempt.

Character encoding matters when a value contains non ASCII text or special bytes. Percent encoding represents a byte as a percent sign followed by two hexadecimal digits. A proxy may display a decoded form while sending the encoded form. If a test depends on an exact byte sequence, inspect the raw view.

HTTP/2 requests use pseudo headers such as `:method`, `:path`, and `:authority` instead of a request line. Burp shows these in a readable form. If a lab application only accepts HTTP/2, confirm that your proxy version supports it before blaming your technique.

WebSockets begin with an HTTP upgrade request and then switch to a framed message format. Burp records the handshake in HTTP history and shows the frames in a separate WebSockets history. The same editing principle applies, but the message format changes after the upgrade.

## A complete manipulation example

The following scenario shows how the ideas fit together. Assume a local lab application with a profile page that reads an account identifier from the query string. The original request is captured in Burp and sent to Repeater. The tester then performs a sequence of single changes.

The first test removes the identifier entirely. If the application returns an error, the parameter is probably required. The second test changes the identifier to a different number. If another user's details appear, an access control problem exists. The third test appends a second identifier with the same name. If the application behaves differently from the single parameter case, it may be reading the first or last occurrence, which matters for bypass techniques. The fourth test changes the method from GET to POST while moving the parameter into the body. If the application still returns the profile, it accepts parameters from more than one location.

Each step uses the same Repeater tab and changes one feature. The tester records the status code, response length, and a short description of the body after every send. That record becomes evidence for a report and prevents the classic error of misremembering which change produced which result.

None of these steps requires scanning or automation. They are manual, observable, and safe because the target is an intentionally vulnerable local application. If the same steps were run against a system without permission, they would be unauthorised access attempts, so scope discipline is part of the technique.

## Editing models in different tools

Each tool exposes a different editing model, and understanding the difference avoids confusion.

A browser developer console can change the page's JavaScript state and sometimes its network calls, but it is still bound by the application's own code. It is useful for understanding intent, not for bypassing client side controls.

A proxy intercept view edits the raw message just before it leaves the machine. This is the most direct model and the one that best matches what the server receives. Any change, including an impossible browser state, can be made.

Repeater edits a stored copy of a message and sends it on demand. This is the best model for careful comparison because the request does not depend on a browser session being in the right state.

Curl builds a request from flags. This is the best model for reproducibility because the command itself documents exactly what was sent. A command line can be pasted into a report.

A fuzzing tool such as Intruder substitutes values into positions in a template. This is the best model when many values must be tried, but it is the easiest to misuse because hundreds of requests are generated quickly. Always confirm the first request by hand before launching a large run.

## Common mistakes

The most frequent beginner error is testing through the browser's form only, which never leaves the application's intended path. The second is assuming that a response that looks normal means the request was ignored; always compare timing, headers, and length. The third is leaving a proxy rule enabled from an earlier exercise, so that every request is silently rewritten. Review match and replace rules before starting a new test.

## Keeping evidence of what you sent

A test is only as good as its record. In a proxy, every request is normally stored in HTTP history, so the exact bytes remain available. When working on the command line, redirect verbose output to a file as shown earlier. When using a script, log the request and response pair together with a timestamp and a short note about the hypothesis being tested.

Good evidence has three properties. It is exact, so another person can replay it. It is minimal, so the changed field is obvious. It is attributable, so the reader knows which test produced it. A file named `test-03-id-original.txt` is more useful than a screenshot of a browser window, because the file can be compared byte for byte.

Screenshots still have a place for showing the browser's rendered result, especially for visual issues, but they should accompany the raw message rather than replace it. The reporting workflow in [[Security-Testing-Reports]] explains how to organise this material.

## Where to go next

Read [[HTTP-Responses]] for the other half of the exchange, [[HTTP-Headers]] for the header fields, and [[Intruder]] when a value must be tried many times. The structured process is in [[Web-Security-Testing-Methodology]].

## References

- [HTTP Semantics, RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) — IETF, 2022. Accessed 2026-11-25.
- [HTTP Message Syntax, RFC 9112](https://www.rfc-editor.org/rfc/rfc9112) — IETF, 2022. Accessed 2026-11-25.
- [Burp Suite: Modifying requests](https://portswigger.net/burp/documentation/desktop/getting-started/modifying-http-requests) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Repeater documentation](https://portswigger.net/burp/documentation/desktop/tools/repeater) — PortSwigger, current. Accessed 2026-11-25.
- [curl Documentation](https://curl.se/docs/) — curl project, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
