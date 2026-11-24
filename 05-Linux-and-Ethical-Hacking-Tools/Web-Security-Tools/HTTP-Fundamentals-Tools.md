---
title: HTTP Fundamentals for Security Testing
aliases:
  - HTTP Fundamentals Tools
  - HTTP Basics for Testers
tags:
  - web-security
  - http
  - tools
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# HTTP Fundamentals for Security Testing

> [!info]+ Key idea
>
> HTTP is a text-based request and response protocol that carries almost every web interaction. A security tester must be able to read, create, and change those messages by hand, because the browser hides most of what actually crosses the network.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## What HTTP is and why it exists

HTTP stands for Hypertext Transfer Protocol. It is the set of rules that a web browser (the client) and a web server use to talk to each other. The client sends a request message that says what it wants. The server sends a response message that contains the result. Each message is mostly readable text, which is the single most important fact for a tester. Because the messages are text, you can inspect them, edit them, and replay them without needing to understand the application's source code.

The first version of HTTP was defined in 1991 by Tim Berners-Lee at CERN. HTTP/0.9 was extremely simple: a client sent a single word, GET, followed by a path, and the server replied with an HTML document. HTTP/1.0, formalised in RFC 1945 in 1996, added headers, status codes, and support for many content types. HTTP/1.1, defined in RFC 2616 in 1999 and later refreshed by RFC 9112 in 2022, added persistent connections, chunked transfer encoding, and better caching rules. HTTP/2, standardised in RFC 7540 in 2015, changed the wire format to binary and added multiplexing. HTTP/3, defined in RFC 9114 in 2022, runs over QUIC instead of TCP. A tester meets all of these in real environments, but the message model stays the same, so this note focuses on the model rather than on each wire format.

> [!note]+ Where the deeper theory lives
>
> This note explains only the parts of HTTP that a tool user needs. The authoritative protocol theory belongs in `01-Networking-Fundamentals/` and the vulnerability theory belongs in `07-Web-Security/ (see 07-Web-Security/README.md)`. Read this note as the practical bridge between those domains and the tools in this module.

## The request and response model

Every HTTP exchange has the same shape. The client opens a connection, writes a request, and waits. The server reads the request, decides what to do, and writes a response. The client then reads the response and closes the connection or reuses it for another request.

A request contains three parts. The first line is the request line, made of a method, a target path, and a protocol version. Then come zero or more headers, each a name and a value. An empty line marks the end of the headers. Finally there may be a message body, which carries data such as form fields or JSON.

A response also has three parts. The first line is the status line, made of a protocol version, a numeric status code, and a short reason phrase. Then come response headers. An empty line follows. Then comes the response body, usually HTML, JSON, an image, or a file.

The empty line is not decoration. It is the delimiter that tells a parser where the headers stop and the body begins. When a tester edits a request in an intercepting proxy, accidentally deleting that blank line is a common cause of malformed messages.

## Following one request end to end

It helps to see the whole path a message takes. The diagram below shows a single request from a browser to a local application and back.

```mermaid
flowchart TD
    A["User clicks a link in a local lab app"] --> B["Browser builds an HTTP request"]
    B --> C["DNS resolves the hostname to an address"]
    C --> D["TCP connection opens to the server port"]
    D --> E["Request bytes travel over the network"]
    E --> F["Server parses the request"]
    F --> G["Application code reads parameters"]
    G --> H["Server builds an HTTP response"]
    H --> I["Response bytes travel back"]
    I --> J["Browser parses and renders the result"]
```

Each step is a chance to observe or interfere. DNS can be redirected in a lab. The TCP connection can be terminated or delayed. The request bytes can be captured by a proxy. The application's view of the parameters depends on exactly what the proxy sent, not on what the browser intended. That gap between intent and reality is where web security testing lives.

## Methods and what they mean

The method, sometimes called the HTTP verb, tells the server what action the client wants. The most common methods are listed below.

| Method | Intended purpose | Typical security relevance |
|---|---|---|
| GET | Retrieve a resource | Parameters appear in the URL and in logs and history |
| POST | Submit data to be processed | Parameters usually travel in the body |
| PUT | Replace or create a resource at a known location | Often exposed by careless API configuration |
| PATCH | Partially update a resource | Needs careful server side validation |
| DELETE | Remove a resource | Dangerous if access control is weak |
| HEAD | Retrieve headers only | Useful for fast existence checks |
| OPTIONS | Ask which methods are allowed | Reveals the server's supported verbs |
| TRACE | Echo the request back | Historically linked to header reflection issues |

Methods are a convention, not a guarantee. A server can be configured to accept a parameter from a GET request even when the application expects POST. That is why testers change methods and parameter locations deliberately, a topic covered in [[Request-Manipulation]].

## Status codes

Status codes are grouped by their first digit. A 2xx code means the request succeeded. A 3xx code means the client must do something else, usually follow a redirect. A 4xx code means the client made a mistake or lacks permission. A 5xx code means the server failed while trying to respond.

Common codes include 200 OK, 201 Created, 204 No Content, 301 Moved Permanently, 302 Found, 304 Not Modified, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 405 Method Not Allowed, 429 Too Many Requests, 500 Internal Server Error, and 503 Service Unavailable. During testing, a change in status code is often the first sign that a modified request had an effect. A 200 that becomes a 403 may mean an access control check fired. A 500 may mean your input reached a fragile code path.

> [!warning]+ A status code is a hint, not proof
>
> Applications frequently return 200 for errors and 302 for success. Never decide that a test succeeded or failed from the status code alone. Compare the full response body, headers, and length. This habit is developed further in [[Response-Analysis]].

## Headers in brief

Headers carry metadata about the request or response. Request headers describe the client, the accepted formats, cookies, caching preferences, and the referrer. Response headers describe the server, the content type, caching rules, and security policies. A full treatment is in [[HTTP-Headers]]. For now, the important practical point is that headers are attacker controlled input from the server's point of view. A tester can change any request header, and some applications trust them, for example when deciding a user's role from a custom header.

## Practical inspection with command line tools

Before using a graphical proxy, it is worth learning to see raw HTTP. The curl command is installed on most Linux distributions and is available in Kali Linux.

```bash
# Show only the response headers from a local lab application
curl -i http://127.0.0.1:8080/

# Show the full request that curl would send, without sending it
curl -v http://127.0.0.1:8080/index.html

# Send a GET request with a custom header and a query parameter
curl -H "X-Lab-Role: user" "http://127.0.0.1:8080/profile?id=1"

# Send a POST request with form data
curl -X POST -d "username=test&password=test" http://127.0.0.1:8080/login
```

The `-i` flag asks curl to include the response headers in the output. The `-v` flag turns on verbose mode, which prints the request lines and headers that curl sends and receives. The `-H` flag adds or replaces a header. The `-X` flag sets the method. The `-d` flag sends data as a request body and automatically switches to POST in most cases.

> [!tip]+ Use a local target only
>
> Every example in this note assumes a deliberately vulnerable application running on your own machine or on an isolated lab network such as 192.168.56.0/24. Never point these commands at a system you do not own or have written permission to test. Use dummy credentials such as test and test, never real ones.

A second useful tool is netcat, which opens a raw TCP connection and sends exactly the bytes you type.

```bash
# Open a raw connection and send a hand written HTTP request
nc 127.0.0.1 8080
GET / HTTP/1.1
Host: 127.0.0.1
Connection: close

```

After the blank line, the server's raw response appears. Typing the Host header by hand teaches you that HTTP/1.1 requires it and that the server, not the browser, decides how to interpret it. Remember to finish with an empty line, otherwise the server keeps waiting for the end of the headers.

## Capturing HTTP in a proxy

A graphical intercepting proxy such as Burp Suite makes the same messages visible without typing them. How a request moves through Burp is a core skill and is explained fully in [[Burp-Suite-Overview]] and [[Proxy-Burp]]. In short, the browser is configured to send traffic to a listener on the loopback interface, commonly 127.0.0.1 port 8080. Burp accepts the connection, presents its own certificate if the traffic is HTTPS, shows the request in the Intercept tab, and then forwards it to the real server after you press Forward. The response passes back through Burp on the way to the browser and is recorded in HTTP history.

To modify a request, you edit the text in the intercept view or in Repeater before forwarding it. To modify a response before the browser sees it, you use intercept rules for responses or the match and replace feature. The exact steps are in [[Request-Manipulation]] and [[Match-and-Replace]]. Community Edition supports the proxy, intercept, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a deliberately slow demo Intruder. Automated scanning, Collaborator, the full Intruder, project files, and the global search function are Professional features. Do not assume a Pro-only feature exists in your edition.

## Security analysis of the protocol itself

HTTP was designed for a cooperative environment, so it trusts the client to report things honestly. Several security consequences follow directly.

First, requests are independent from the server's point of view. The server does not inherently know that two requests came from the same user. Applications solve this with cookies and sessions, which are covered in [[Cookies]] and [[Sessions-Web]]. Second, the client controls the method, path, headers, and body. Any value that the application trusts without checking becomes a possible injection point. Third, HTTP has no built in confidentiality or integrity. Anyone who can observe the connection can read and change the traffic. TLS, discussed in [[HTTPS-Tools]], fixes that at the transport layer, but an intercepting proxy with an installed certificate is still able to see the messages inside the encrypted tunnel.

Detection and mitigation are mostly application responsibilities. Servers should validate methods, reject unexpected header values, enforce authentication on every sensitive endpoint, and set security headers. Defenders can look for unusual methods, abnormal header combinations, and repeated requests that suggest automated manipulation.

## Advanced topics worth knowing early

Persistent connections, also called keep-alive, let a client reuse one TCP connection for several requests. This reduces latency but means that multiple requests may share one connection, which matters when reading a packet capture. Pipelining lets a client send several requests without waiting, though most modern browsers avoid it. Chunked transfer encoding lets a server stream a body of unknown length by sending size delimited pieces. A tester who sees a chunked response should not assume the message is truncated.

HTTP/2 replaces the readable request line with binary frames and uses pseudo headers such as `:method` and `:path`. Burp presents HTTP/2 messages in a readable form in its message editor, but the underlying framing differs. Content discovery and crawling behave differently too. If a lab application offers HTTP/2 only, check your proxy's support before assuming a tool bug.

Compression is another practical concern.Servers may gzip a response body. A proxy usually decompresses it for display, but command line tools may need an explicit flag. Always confirm what layer you are observing before drawing conclusions from unreadable bytes.

## Common mistakes

New testers often confuse the URL with the request target. The URL includes the scheme and host, while the request line contains only the path and query. They also assume that a browser will never send a request that the application's JavaScript would not normally build. An intercepting proxy proves otherwise. A third mistake is editing a request but forgetting to remove a stale cookie or an old CSRF token, which makes the result impossible to interpret. Change one variable at a time and keep notes.

## A worked example of reading a raw exchange

It is worth practising on a complete, deliberately simple exchange. Imagine a local lab application at 127.0.0.1 on port 8080 with a login form. The browser sends a POST request. In raw form it looks like the example below. The values shown are invented for teaching and contain no real credentials.

```text
POST /login HTTP/1.1
Host: 127.0.0.1:8080
Content-Type: application/x-www-form-urlencoded
Content-Length: 27
Cookie: session=demo
Referer: http://127.0.0.1:8080/login

username=test&password=test
```

Several details matter. The Content-Type header tells the server how to parse the body. The Content-Length header tells it exactly how many bytes to read. If you change the body in a proxy but leave Content-Length unchanged, the server may read only part of your new data or wait for bytes that never arrive. Most proxies recalculate this automatically, but a hand written request in netcat does not. The Cookie header shows that this client already has a session, which the tester may choose to remove to see how the application responds.

A corresponding response might begin like this.

```text
HTTP/1.1 302 Found
Location: /dashboard
Set-Cookie: session=newvalue; HttpOnly; SameSite=Lax
Content-Length: 0

```

The 302 status tells the browser to request the Location target. The Set-Cookie header tells it to store a new session value. The body is empty. A tester who reads only the body would learn nothing from this response, while a tester who reads the headers sees that authentication succeeded and that a new session identifier was issued. This is why the full message matters.

## Choosing a tool for the job

Different tools expose different layers of the same exchange. The table below is a practical guide for a beginner working in a lab.

| Tool | What it shows | Best use |
|---|---|---|
| curl | Request and response text from the command line | Quick checks and scripting |
| netcat | Raw bytes with no interpretation | Learning the exact wire format |
| Browser developer tools | Rendered view with a network panel | Understanding what the app sends |
| Burp Proxy | Every request and response with editing | Systematic manual testing |
| Wireshark | Individual TCP and TLS packets | Debugging transport level problems |

Use the simplest tool that answers your question. If you want to know what a form submits, developer tools are enough. If you want to know how a parameter behaves when changed, use a proxy. If you want to know whether a request was actually retransmitted, use a packet capture. Mixing them is normal; a professional test often moves between all five in a single hour.

## Where to go next

Read [[HTTP-Requests]] and [[HTTP-Responses]] for the message structure in detail, then [[HTTP-Headers]] and [[Cookies]]. The methodology for turning these observations into a structured test is in [[Web-Security-Testing-Methodology]].

## References

- [HTTP/1.1 Semantics and Content, RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) — IETF, 2022. Accessed 2026-11-25.
- [HTTP/1.1 Message Syntax and Routing, RFC 9112](https://www.rfc-editor.org/rfc/rfc9112) — IETF, 2022. Accessed 2026-11-25.
- [curl Documentation](https://curl.se/docs/) — curl project, current. Accessed 2026-11-25.
- [Burp Suite Documentation: Getting started](https://portswigger.net/burp/documentation/desktop/getting-started) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [OWASP Testing Guide: HTTP Methods](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/02-Fingerprint_Web_Server) — OWASP, current. Accessed 2026-11-25.
