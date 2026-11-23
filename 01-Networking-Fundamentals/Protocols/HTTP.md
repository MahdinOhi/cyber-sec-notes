---
title: Hypertext Transfer Protocol
aliases:
  - HTTP
  - HTTP Protocol
tags:
  - networking
  - application-layer
  - web
  - protocol
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Hypertext Transfer Protocol

> [!info]+ Key idea
>
> HTTP is the Layer 7 request/response protocol of the web. A client sends a request message describing what it wants, and a server replies with a status code and a representation of the resource. It is stateless, text-based in HTTP/1.1, and normally runs over TCP port 80.

## Introduction and purpose

The Hypertext Transfer Protocol (HTTP) is the protocol that makes the World Wide Web work. When you type a web address, your browser sends an HTTP request to a web server, and the server sends back an HTTP response containing the page or data. HTTP was created around 1990 and has evolved through HTTP/1.0, HTTP/1.1, HTTP/2, and HTTP/3.

The current specifications are split by purpose: RFC 9110 defines HTTP semantics (methods, status codes, headers, and the general model), RFC 9111 defines caching, RFC 9112 defines the HTTP/1.1 message syntax, RFC 9113 defines HTTP/2, and RFC 9114 defines HTTP/3. This split, introduced in 2022, lets each version evolve while sharing the same core semantics.

HTTP operates at the application layer (Layer 7 of the OSI model) and traditionally runs over [[TCP]] on port 80. The secure variant, [[HTTPS]], adds [[TLS]] and uses port 443.

> [!note]+ Resource and representation
>
> HTTP does not transfer files or "pages" directly. It transfers representations of resources. A resource is anything with an identity, such as "the current weather in a city". A representation is the data that encodes the resource's state at a moment, such as a JSON document or an HTML page. This separation is why the same URL can return different content to different clients.

## How HTTP works: client and server

HTTP follows a client-server model. The client (usually a web browser, but it can be any program) opens a connection and sends a request message. The server listens for requests and sends a response message. Each exchange is independent: the server does not remember previous requests as part of the HTTP protocol itself.

```mermaid
sequenceDiagram
    participant B as Browser (client)
    participant S as Web server
    B->>S: TCP connect to port 80 (or 443 with TLS)
    B->>S: GET /index.html HTTP/1.1 + Host header
    S->>B: HTTP/1.1 200 OK + headers + HTML body
    Note over B: Browser renders HTML, may request more resources
    B->>S: GET /style.css HTTP/1.1
    S->>B: HTTP/1.1 200 OK + CSS
```

The diagram shows two requests on one conceptual connection. In HTTP/1.1 the connection can be reused (persistent connections, the default), so the TCP handshake from [[TCP-Three-Way-Handshake]] happens only once. Modern browsers typically open several parallel connections or use HTTP/2 multiplexing.

## Message structure

HTTP/1.1 messages are human-readable text. A message has three parts: a start line, header fields, and an optional body, with a blank line separating headers from body.

A request:

```text
GET /hello.txt HTTP/1.1
Host: www.example.com
User-Agent: curl/7.64.1
Accept-Language: en, mi

```

A response:

```text
HTTP/1.1 200 OK
Date: Mon, 27 Jul 2009 12:28:53 GMT
Server: Apache
Last-Modified: Wed, 22 Jul 2009 19:15:56 GMT
ETag: "34aa387-d-1568eb00"
Content-Length: 51
Content-Type: text/plain

Hello World! My content includes a trailing CRLF.
```

The first line of a request is the request line: method, request target, and HTTP version. The first line of a response is the status line: version, status code, and reason phrase. Header fields are `Name: value` pairs that carry metadata such as content type, length, caching rules, and cookies. The body holds the actual data, if any.

Important header categories include general headers (Date, Connection), request headers (Host, User-Agent, Accept, Authorization), response headers (Server, Set-Cookie, Location), representation headers (Content-Type, Content-Length, Content-Encoding), and conditional/caching headers (ETag, Last-Modified, Cache-Control).

> [!note]+ The Host header
>
> HTTP/1.1 requires the Host header. It tells a server which website the client wants, which allows many websites to share one IP address (virtual hosting). It is also part of what [[HTTPS]] certificates validate.

## Methods

A method (sometimes called an HTTP verb) describes the action the client wants performed on the target resource. Methods are defined in RFC 9110.

| Method | Purpose | Idempotent? | Typical use |
|---|---|---|---|
| GET | Retrieve a representation of the resource | Yes | Load a web page or API data |
| HEAD | Like GET but returns headers only, no body | Yes | Check whether a resource exists or has changed |
| POST | Submit data to be processed; may create a resource | No | Submit a form, upload a file, log in |
| PUT | Replace the target resource with the request content | Yes | Upload or overwrite a resource at a known URL |
| DELETE | Remove the target resource | Yes | Delete a resource via an API |
| OPTIONS | Ask which methods and options the server supports | Yes | CORS preflight requests |
| PATCH | Apply a partial modification | No | Update part of a resource |
| CONNECT | Establish a tunnel, commonly used for HTTPS through a proxy | No | Proxy tunneling |
| TRACE | Echo the request back for diagnostics; often disabled | Yes | Debugging (security risk if enabled) |

"Idempotent" means that repeating the same request has the same effect as making it once. GET and PUT are idempotent; POST is not, because repeating a submitted order could create two orders. Safe methods (GET, HEAD, OPTIONS, TRACE) are also expected not to modify the resource.

## Status codes

Status codes are three-digit numbers grouped into five classes:

| Class | Meaning | Common examples |
|---|---|---|
| 1xx | Informational; request received, continue | 100 Continue, 101 Switching Protocols |
| 2xx | Success | 200 OK, 201 Created, 204 No Content |
| 3xx | Redirection | 301 Moved Permanently, 302 Found, 304 Not Modified |
| 4xx | Client error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 429 Too Many Requests |
| 5xx | Server error | 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable |

A 401 means authentication is required; a 403 means the server understood the request but refuses it. A 304 tells a cache that its stored copy is still valid, which saves bandwidth.

## Statelessness and cookies

HTTP is stateless: each request is understood in isolation, and the protocol does not require the server to remember earlier requests. This makes HTTP easy to scale, because any server can handle any request and connections can be load balanced freely. The downside is that web applications need a way to remember who a user is across requests.

Cookies provide that memory. A server sends a `Set-Cookie` header in a response; the browser stores the cookie and sends it back in a `Cookie` header on later requests to the same site. Cookies commonly hold a session identifier, which the server uses to look up server-side session data (shopping carts, login state). Because cookies are sent with every request, they are a major security concern: they must be protected with encryption ([[HTTPS]]), the HttpOnly and Secure attributes, and protections against cross-site request forgery.

## HTTP/1.1, HTTP/2, and HTTP/3

| Version | Transport | Key feature | Specification |
|---|---|---|---|
| HTTP/1.1 | TCP | Persistent connections, Host header, chunked transfer | RFC 9112 |
| HTTP/2 | TCP | Binary framing, multiplexed streams, HPACK header compression, server push | RFC 9113 |
| HTTP/3 | QUIC over UDP | Multiplexing without TCP head-of-line blocking, faster handshake, built-in TLS | RFC 9114 |

HTTP/1.1 sends messages as text and processes them one at a time per connection, which leads to head-of-line blocking: a slow response holds up later requests on that connection. HTTP/2 keeps the same semantics (same methods, status codes, headers) but encodes messages into binary frames and allows many independent streams on one connection. It compresses headers with HPACK to reduce repetitive data.

HTTP/3 goes further by replacing TCP with QUIC (RFC 9000), which is built on [[UDP]]. Because QUIC handles streams independently, losing one packet does not block all other streams, and the handshake is faster. For the security angle, see [[HTTPS]] and [[TCP-vs-UDP]].

## Real-world use cases

- Web browsing: loading pages, images, scripts, and stylesheets.
- Web APIs: RESTful services use GET, POST, PUT, DELETE, and JSON representations.
- Mobile apps: most talk to backend services over HTTP/HTTPS.
- Webhooks and machine-to-machine communication: one service calls another with an HTTP request.
- Streaming and downloading: HTTP range requests allow resuming a partial download.

## Security implications

HTTP by itself has no confidentiality or integrity protection. It is plain text, so anyone on the path can read or modify traffic. This is why [[HTTPS]] is the default for real services.

### Man-in-the-middle attacks

Because HTTP is unencrypted, an attacker positioned between the client and server (on a hostile Wi-Fi network, for example) can read passwords and cookies, inject content, or redirect the user. Using HTTPS with valid certificates is the primary defense; HSTS (HTTP Strict Transport Security, RFC 6797) tells browsers to use HTTPS only.

### Header injection and response splitting

If an application copies untrusted input into an HTTP header without validation, an attacker can inject CRLF (carriage return, line feed) sequences to add headers or split a response. This can lead to cache poisoning, cross-site scripting, or session fixation. The defense is to validate or encode all input before placing it in headers, and to use modern frameworks that reject CR and LF in header values.

### CORS context

The Same-Origin Policy is a browser security rule that stops a page from reading responses from a different origin (scheme, host, and port). Cross-Origin Resource Sharing (CORS) is a controlled relaxation: a server sends `Access-Control-Allow-Origin` headers to permit specific cross-origin requests. Browsers use the OPTIONS method for a CORS preflight when a request could have side effects. A misconfigured CORS policy (for example, allowing all origins with credentials) can expose user data. CORS is a browser-enforced policy, not a protection of the protocol itself.

### Other concerns

- CSRF (cross-site request forgery) tricks a browser into sending authenticated requests; defenses include anti-CSRF tokens and SameSite cookies.
- Verb tampering and insecure methods such as TRACE can expose data; disable unnecessary methods.
- Verbose Server headers and error pages leak version information that helps attackers target known vulnerabilities.

## Inspecting HTTP in Wireshark

```text
http
http.request
http.response
http.request.method == "POST"
http.response.code == 404
http.host == "www.example.com"
tcp.port == 80
```

The display filter `http` shows HTTP messages with the method, URI, status code, and headers in the Info column. Right-click and choose "Follow > TCP Stream" to see the full request and response as text. Note that in HTTP/2 and HTTP/3 the traffic is binary and often encrypted, so the classic `http` dissector shows less; Wireshark uses `http2` and, with keys, can inspect decrypted HTTP/3. See the lab [[Inspecting-HTTP-and-HTTPS]].

## References

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111)
- [RFC 9112: HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112)
- [RFC 9113: HTTP/2](https://www.rfc-editor.org/rfc/rfc9113)
- [RFC 9114: HTTP/3](https://www.rfc-editor.org/rfc/rfc9114)
- [Wireshark: HTTP display filters](https://www.wireshark.org/docs/dfref/h/http.html)
