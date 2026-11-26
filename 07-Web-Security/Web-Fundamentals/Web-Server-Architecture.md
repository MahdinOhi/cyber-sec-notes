---
title: Web Server Architecture
aliases:
  - HTTP Server Architecture
  - Web Server Internals
tags:
  - web-security
  - web-fundamentals
  - architecture
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Web Server Architecture

> [!info]+ Key idea
>
> A web server is a program that listens for HTTP requests and returns responses. It manages connections, parses request messages, applies configuration rules, serves static files or forwards dynamic work, and records what happened. Its architecture determines which attacks are possible at the boundary between the network and the application.

## What a Web Server Is

A web server is a program that implements the server side of HTTP. It waits for incoming connections on a network port, usually port 80 for HTTP or port 443 for HTTPS, reads the request, and sends a response. Common web servers include nginx, Apache HTTP Server, Microsoft Internet Information Services (IIS), and lightweight servers such as the one built into Python.

It is important to separate the web server from the application server. The web server is good at connection handling, TLS, static files, and request routing. The application server runs business logic, such as validating a login or calculating a price. Many deployments use a web server in front of an application server, with the web server acting as a reverse proxy. See [[Application-Server-Architecture]] and [[Reverse-Proxies]].

> [!note]+ Static and dynamic content
>
> Static content is a file that is returned exactly as stored, such as an image or a stylesheet. Dynamic content is generated for each request, such as a page that shows the current user's name. The web server often serves static content directly and forwards dynamic requests to an application.

## History and Evolution

The first web servers were simple programs that accepted one connection, read a request, and returned a file. The HTTP daemon, known as HTTPd, appeared in the early 1990s. Apache HTTP Server, released in 1995, became dominant because it was flexible and extensible through modules.

As traffic grew, server designers needed better concurrency. A concurrency model is the method a server uses to handle many requests at once. Apache originally used a process-per-request model, where each request got its own process or thread. This was reliable but consumed memory under heavy load. Nginx, released in 2004, used an event-driven asynchronous model, where a small number of worker processes handle many connections through event loops. This approach scales well for many simultaneous connections.

Modern servers combine both ideas and support HTTP/2 and HTTP/3, persistent connections, and TLS termination. They also include security features such as request size limits, header limits, and rate limiting.

## Internal Architecture

The diagram below shows the typical path of a request through a web server.

```mermaid
flowchart TD
    C["Client connection on port 80 or 443"] --> L["Listener and accept queue"]
    L --> T["TLS layer if HTTPS"]
    T --> P["HTTP parser"]
    P --> R["Router and configuration rules"]
    R --> S["Static file handler"]
    R --> X["Reverse proxy to application server"]
    S --> G["Response generator"]
    X --> G
    G --> O["Output filter and logging"]
    O --> C
```

The listener waits for connections. The TLS layer decrypts messages when HTTPS is used. The HTTP parser reads the request line and headers and determines where the body ends. The router applies configuration rules, such as which path belongs to which application. The response generator builds the status line, headers, and body. The output filter may compress the body or add security headers, and logging records the result.

### Request Processing in Steps

1. The server accepts a TCP connection from a client.
2. If the connection uses HTTPS, the server performs a TLS handshake and decrypts the bytes into HTTP text.
3. The parser reads the request line, for example `GET /logo.png HTTP/1.1`, and each header.
4. The parser finds the body length using `Content-Length` or chunked transfer encoding. Chunked encoding sends the body in pieces, each with a size prefix. See [[Chunked-Transfer-Encoding]].
5. The router matches the path and method against configuration rules.
6. The server either reads a static file or forwards the request to an application over a local socket or network connection.
7. The server builds a response with a status code, headers, and a body.
8. The server writes the response and logs the outcome.

Each step is a potential failure point. A parser that disagrees with another component about where one request ends and the next begins creates the condition for request smuggling. See [[HTTP-Request-Smuggling-Concepts]].

### Concurrency Models

The table below compares common concurrency approaches.

| Model | How it works | Strength | Weakness |
|---|---|---|---|
| Process per request | A new process handles each request | Strong isolation | High memory use |
| Thread per request | Threads share memory in one process | Lower memory than processes | Shared state bugs and locking |
| Event driven | One or few processes multiplex many connections with an event loop | High connection capacity | Complex code, blocking calls stall loop |
| Hybrid | Event loop plus a pool of worker threads or processes | Balanced | More configuration to tune |

## Security Analysis

The web server sits at the network edge, so it is both a shield and a target. Attacks against it often exploit configuration mistakes or parser differences.

Threats and root causes include the following:

- Information disclosure through version banners. Many servers send a `Server` header with exact software versions. Attackers use this to select known exploits.
- Directory listing. If directory indexing is enabled, a request to a folder returns a list of files instead of a 403 error. This can expose backups and configuration files.
- Path traversal. If the server or application builds a file path from user input without checking it, a request containing `../` segments can escape the intended directory. See the file and path vulnerabilities notes in the Common Vulnerabilities chapter.
- Header and response splitting. If untrusted data is placed into a header without removing carriage return and line feed characters, an attacker can inject extra headers or a second response.
- Slowloris denial of service. The attacker opens many connections and sends headers slowly, keeping server resources occupied. Rate limits and timeouts reduce this risk.
- Request smuggling and desynchronization. Two components disagree about request boundaries, letting an attacker prepend a request to another user's traffic. This can poison caches or bypass access controls.
- Unsafe methods. Methods such as PUT and DELETE can modify resources if enabled without authentication. See [[HTTP-Methods]].

Prerequisites vary. Banner grabbing needs only a request. Path traversal needs a writable or readable path and a vulnerable handler. Smuggling needs a chain with two parsers that differ, such as a proxy and an origin server.

Impact ranges from leakage of file contents to full cache poisoning and credential theft. Detection includes monitoring for unusual paths, repeated slow connections, and conflicting `Content-Length` and `Transfer-Encoding` headers. Many web application firewalls flag these patterns, but a correctly configured origin is the real fix.

Prevention and mitigation:

- Remove or genericize version banners.
- Disable directory listing unless it is required.
- Set strict timeouts and limits on header size, body size, and connection count.
- Normalize paths and serve files from a fixed root with a canonical path check.
- Keep the server patched.
- Terminate TLS with valid certificates and redirect HTTP to HTTPS.
- Add security headers such as `X-Content-Type-Options`, `Referrer-Policy`, and a Content Security Policy where appropriate.
- Ensure that every component in a chain parses requests identically, or block ambiguous requests at the edge.

> [!warning]+ A proxy is not a patch for a broken origin
>
> A web application firewall can block many malicious patterns, but it cannot reliably repair an application that trusts user input. Fix the root cause in the application and use the edge as an additional layer.

Limitations include encrypted traffic after TLS termination. Once decrypted inside the network, messages can be modified by any component that holds the keys. This is why TLS termination points must be protected and why end-to-end designs such as mutual TLS between services are used in advanced deployments.

## Practical Examples

The examples use localhost only.

### Example 1: Inspecting the server header with curl

```bash
curl -I http://127.0.0.1:8000/
```

Purpose: the `-I` flag sends a HEAD request, which asks for headers without a body. The output shows the status line and response headers.

Prerequisites: curl 7.0 or later and a local server on port 8000.

Expected output is illustrative. You may see `HTTP/1.0 200 OK`, `Server: SimpleHTTP/0.6 Python/3.11`, and `Content-Type: text/html`.

Security implications: the `Server` header can reveal exact versions. Attackers use this detail. Production servers should set a generic value or remove the header.

Common errors: a 405 status means the server does not allow HEAD. A connection error means nothing is listening.

Verification: compare the output with `curl -v http://127.0.0.1:8000/` to see the full exchange.

### Example 2: Reading headers in Python requests

```python
import requests

response = requests.get("http://127.0.0.1:8000/", timeout=5)
sensitive = ["Server", "X-Powered-By", "X-AspNet-Version"]
for header in sensitive:
    value = response.headers.get(header)
    if value:
        print(f"Information disclosure risk: {header} = {value}")
```

Purpose: the script checks for headers that reveal the technology stack. `X-Powered-By` and `X-AspNet-Version` are common examples. Removing them reduces easy reconnaissance.

Prerequisites: Python 3.11, requests, and a local server.

Expected output is illustrative: a line about `Server` for the default Python server. Other headers may be absent.

Security implications: header removal is defense in depth. It slows reconnaissance but does not fix application vulnerabilities.

Common errors: a missing header simply prints nothing. That is expected and not an error.

Verification: configure a production-like server to remove these headers and rerun the script to confirm no output.

### Example 3: A minimal nginx server block

```text
server {
    listen 80;
    server_name lab.example.test;
    root /var/www/lab;
    autoindex off;
    server_tokens off;
    add_header X-Content-Type-Options "nosniff" always;
    location / {
        try_files $uri $uri/ =404;
    }
}
```

Purpose: this configuration serves static files from a fixed root. `autoindex off` disables directory listing. `server_tokens off` hides the nginx version. `add_header` sends a security header on every response. `try_files` returns a 404 when a file does not exist.

Prerequisites: nginx installed in a lab container. Place the file in the nginx sites-enabled directory and reload nginx.

Expected output is illustrative: a request to the lab host returns a page, and a request to a folder without an index file returns 403 or 404 rather than a listing.

Security implications: this is a safe starting point, not a complete hardening guide. TLS, rate limiting, and access logging must be added for real deployments.

Common errors: a permissions error on `/var/www/lab` causes 403 responses. Check that the nginx user can read the files.

Verification: run `nginx -t` to check syntax before reloading.

## Advanced Topics

Zero-copy transfer lets a server send a file without copying it into user space first, improving performance. Sendfile and similar system calls support this. Performance work matters for security because denial of service can exploit inefficient paths.

TLS termination at the web server is common. The server decrypts traffic and forwards plain HTTP to backend services. This simplifies certificate management but creates a plaintext segment inside the network. In high-security environments, teams use mutual Transport Layer Security (mTLS) between services, where both sides present certificates. This is covered in the API Security chapter.

HTTP/2 and HTTP/3 change server internals. HTTP/2 uses one connection with many streams, so the server must manage per-stream flow control. HTTP/3 uses the QUIC transport protocol over UDP and moves connection handling partly into user space. These changes alter how servers schedule responses and how intermediaries observe traffic. See [[HTTP-2]] and [[HTTP-3]].

> [!important]+ Parser agreement
>
> Every component that reads HTTP must agree on message boundaries. Ambiguity is a security defect, not merely a compatibility issue. When in doubt, reject ambiguous messages at the edge.

## Common Misconceptions

- Misconception: a web server is the same as an application server. Correction: the web server handles HTTP and static files; the application server runs business logic.
- Misconception: hiding the version header stops attacks. Correction: it only slows reconnaissance. Patch the software.
- Misconception: HTTPS removes the need for server hardening. Correction: TLS protects transport while configuration mistakes still expose files and headers.
- Misconception: more concurrency always means better security. Correction: complex concurrency can introduce race conditions and parser bugs.

## Worked Scenario: Diagnosing a Suspicious Server Response

An analyst in a lab sees a response with the header `Server: ExampleWeb/2.4.49`. The analyst wants to know whether the server is misconfigured. The first step is to request a directory that should not be browsable, such as `/backup/`. If the server returns a listing of files, directory indexing is enabled and configuration must be corrected. The second step is to send a request with a HEAD method to an administrative path. A 200 status with a login page means the path is reachable from the network. The third step is to send a request with a very long header value. A 431 status shows that limits are active; a crash or a 200 response suggests weak limits.

The analyst then checks framing. A POST request is sent with both `Content-Length: 5` and `Transfer-Encoding: chunked`. A hardened edge returns 400. If the response is 200, the server or the chain has ambiguous framing, which could enable request smuggling. The analyst repeats the same request directly against the origin and through the proxy. If the two answers differ, the chain is inconsistent even though each component may appear correct alone.

Finally, the analyst checks security headers on a 404 page and a redirect, not only on the home page. Missing headers on error paths are common because teams apply headers in a controller that errors never reach. The fix is to add headers in server configuration or a framework hook that runs for every response.

This scenario shows that server hardening is a set of concrete tests, not a checklist of product names. Each test maps to a specific configuration setting. Directory indexing maps to an autoindex directive. Version disclosure maps to a tokens setting. Header limits map to buffer sizes. Framing maps to proxy and origin agreement. Security headers map to a central response hook. Recording the observed status for each test gives evidence that can be compared after changes.

## Summary

A web server listens for connections, parses HTTP, applies routing rules, serves static or forwards dynamic content, and logs results. Its concurrency model and parser behavior shape both performance and security. Edge controls such as header limits, path normalization, and security headers reduce risk, but the root fix for application flaws belongs in the application. The next note examines that application layer.

## References

- [HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — R. Fielding et al., RFC 9110 — RFC Editor. Accessed 2026-11-26.
- [Hypertext Transfer Protocol — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — R. Fielding et al., RFC 9112 — RFC Editor. Accessed 2026-11-26.
- [nginx documentation](https://nginx.org/en/docs/) — NGINX and F5. Accessed 2026-11-26.
- [Apache HTTP Server Documentation](https://httpd.apache.org/docs/) — The Apache Software Foundation. Accessed 2026-11-26.
- [OWASP Secure Configuration Guide](https://owasp.org/www-project-secure-configuration/) — OWASP. Accessed 2026-11-26.
- [The C10K problem](https://www.kegel.com/c10k.html) — Dan Kegel. Accessed 2026-11-26.
- [MDN Web Docs: X-Content-Type-Options](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Content-Type-Options) — Mozilla. Accessed 2026-11-26.
