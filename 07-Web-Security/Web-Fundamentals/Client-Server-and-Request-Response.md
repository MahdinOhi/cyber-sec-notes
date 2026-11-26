---
title: Client-Server and Request-Response
aliases:
  - Client Server Model
  - Request Response Cycle
tags:
  - web-security
  - web-fundamentals
  - architecture
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Client-Server and Request-Response

> [!info]+ Key idea
>
> In the client-server model, a client asks for a resource and a server answers with that resource or an error. On the Web, the client is usually a browser and the server is a web application. Every interaction follows a request and response pattern, and every message crosses a trust boundary where an attacker may interfere.

## What the Client-Server Model Is

The client-server model is a way of organizing computing work between two roles. A client is a program that requests a service. A server is a program that provides the service. The client initiates contact. The server waits for requests and replies. This split of roles is called a division of responsibilities.

On the Web, the most common client is a web browser such as Chrome, Firefox, or Edge. The browser runs on the user's device. It sends a request over the network to a web server. The web server runs on a remote machine and returns a response, often an HTML document. The browser then parses and renders that document into a page the user can see.

> [!note]+ Client does not always mean browser
>
> A command-line tool such as curl is also a client. A mobile application is a client. A server can even be a client of another server, as when an application server asks a database server for data. The roles describe who asks and who answers, not the type of machine.

The request-response pattern is the basic unit of web communication. The client sends a message called a request. The server processes it and sends back a message called a response. This pair of messages is one interaction. A single web page may require dozens or hundreds of interactions, because the page loads images, stylesheets, scripts, and data separately.

## History and Evolution

Early computing used a centralized model. A large mainframe did all the work, and users interacted through simple terminals that displayed text. The terminals were called dumb terminals because they had little processing power. This was efficient for sharing expensive hardware but inflexible for user interfaces.

Personal computers changed the picture. A client could now do useful work on its own, such as rendering graphics and running applications. The server held shared data and heavy logic. This client-server model became the standard for business applications in the 1990s. The Web adopted it naturally: browsers became rich clients and web servers became the source of documents.

Later, a competing model called peer-to-peer (P2P) emerged. In P2P, each machine can act as both client and server. File-sharing systems used this model. P2P is resilient but harder to secure and manage, because no central point controls the data. The Web remained mostly client-server, though browser features such as WebRTC reintroduce peer-to-peer patterns for voice and video.

Today the model has become layered. A browser talks to a content delivery network (CDN), which talks to a reverse proxy, which talks to an application server, which talks to a database. Each hop is still a client-server relationship. The chain is sometimes called a multi-tier architecture. See [[Web-Application-Deployment-Architecture]] for the full picture.

## How Request and Response Work Internally

The sequence below shows a single interaction. It includes the transport connection setup and the application-layer exchange. The browser is the client and the origin server is the server. An origin server is the machine that holds the original copy of the resource.

```mermaid
sequenceDiagram
    participant B as Browser
    participant N as Network
    participant S as Origin server
    B->>N: Open TCP connection to server port 443
    N->>S: Forward connection request
    S->>N: Accept connection
    N->>B: Connection established
    B->>S: Send HTTP GET request with headers
    S->>S: Route and run application logic
    S->>B: Send HTTP response with status headers and body
    B->>B: Parse and render response
```

The diagram shows seven steps. The browser first opens a Transmission Control Protocol (TCP) connection. TCP is a transport protocol that provides reliable delivery. Then the browser sends an HTTP request. The server runs application logic, such as looking up a record in a database, and returns an HTTP response. The browser then renders the result.

The request and response are plain text in HTTP/1.1, which makes them easy to study. The structure of a request is:

- A request line with a method, a path, and an HTTP version.
- A set of header fields, each with a name and a value.
- An empty line that marks the end of the headers.
- An optional message body.

The structure of a response is:

- A status line with an HTTP version, a status code, and a reason phrase.
- A set of header fields.
- An empty line.
- An optional message body.

Here is an illustrative request and response pair. These values are examples, not captured traffic.

```http
GET /index.html HTTP/1.1
Host: www.example.test
User-Agent: LabClient/1.0
Accept: text/html

```

```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Content-Length: 84

<!doctype html><html><body><h1>Lab page</h1></body></html>
```

The `GET` method asks the server to send a resource. The `Host` header names the target host, which lets one server serve many websites. The `Accept` header tells the server which content types the client can handle. The `200 OK` status code means the request succeeded. The `Content-Type` header says the body is HTML with UTF-8 character encoding. The `Content-Length` header gives the body size in bytes. See [[HTTP-Request-Structure]], [[HTTP-Response-Structure]], [[HTTP-Methods]], and [[HTTP-Status-Codes]] for full treatment of each part.

## Roles and Responsibilities

A clear split of duties makes the model easier to secure. The table below assigns responsibilities to each role.

| Role | Main duties | Data it controls | Typical security duty |
|---|---|---|---|
| Client or browser | Build requests, render responses, store cookies | User input and local storage | Validate input, isolate sites, honor security headers |
| Network and intermediaries | Forward messages, cache, filter | Headers and cached copies | Terminate TLS, enforce policy, prevent smuggling |
| Web server | Accept connections, route requests | Configuration and TLS keys | Harden configuration, limit methods, log decisions |
| Application | Run business logic, enforce access control | Sessions and application state | Authenticate, authorize, validate, encode output |
| Database | Store and query data | Persistent records | Parameterize queries, apply least privilege |

Each role must treat data from the previous role as untrusted. The browser cannot trust a web page to be harmless. The server cannot trust a request parameter. The application cannot trust a value read from the database if that value originally came from a user. This chain of suspicion is the foundation of web security.

## Security Analysis

The request-response pattern creates several attack opportunities. Understanding them helps you place controls correctly.

Trust boundary failures are the root cause of most web flaws. A trust boundary exists wherever data crosses from a component an attacker may influence into a component that makes a security decision. If the receiving component treats the data as trusted, the attacker can shape the decision.

Common threats include the following:

- Parameter tampering: the attacker changes a value in the request, such as a price or an account number, and the server accepts it without checking.
- Cross-site request forgery (CSRF): an attacker causes a victim's browser to send a request to a site where the victim is logged in. The server sees a valid session cookie and performs the action.
- Replay attacks: the attacker captures a valid request and sends it again. Unique tokens and timestamps limit this risk.
- Response splitting: the attacker injects carriage return and line feed characters into a header so that the response is interpreted as two responses. Modern frameworks block this, but old code may not. See [[HTTP-Request-Smuggling-Concepts]] for related parser confusion.
- Man-in-the-middle attacks: an attacker on the network reads or modifies messages. Transport Layer Security (TLS) prevents this when certificate validation is correct.

Prerequisites for most attacks are modest. The attacker needs to send requests to the target and observe responses. For CSRF, the attacker also needs the victim to visit an attacker-controlled page while logged in. For a man-in-the-middle attack, the attacker needs a position on the network path or a way to falsify a certificate.

Impact ranges from data disclosure to account takeover to full server compromise. Detection relies on logs that record decisions, not just traffic. A useful log entry records who made a request, which object was accessed, and whether authorization passed. Prevention follows from validating input at each trust boundary, encoding output for its destination context, and enforcing authorization on the server for every request.

> [!warning]+ The client cannot be trusted
>
> JavaScript validation in the browser improves user experience but provides no security. An attacker can bypass it with a proxy or a script. Always repeat validation on the server.

Limitations matter too. Server-side validation protects the server, but it cannot stop a browser from storing malicious content that harms another user. Browser controls such as the Same-Origin Policy and Content Security Policy handle that side. See [[Same-Origin-Policy-Overview]] and [[Content-Security-Policy-Overview]].

## Practical Examples

These examples use a local lab server on `127.0.0.1`. They show how to construct requests and inspect responses. They do not contact public systems.

### Example 1: Sending a request with curl

```bash
curl -i -X GET http://127.0.0.1:8000/items/42 \
  -H "Accept: application/json" \
  -H "X-Lab-Token: demo-token"
```

Purpose: `-i` tells curl to print response headers together with the body. `-X GET` selects the GET method. Each `-H` flag adds a request header. The backslash continues the command onto the next line.

Prerequisites: curl 7.0 or later and a local service listening on port 8000.

Expected output is illustrative. It begins with `HTTP/1.1 200 OK`, followed by headers such as `Content-Type: application/json`, then a JSON body.

Security implications: custom headers such as `X-Lab-Token` are often used for authentication. Never place real secrets in a shell command, because the command may be saved in shell history and process listings. Use a lab token only.

Common errors: an HTTP 404 means the path does not exist. A connection refused error means no service is listening.

Verification: run `curl -v` to see the exact request lines curl sends.

### Example 2: Sending requests with Python requests

```python
import requests

base = "http://127.0.0.1:8000"

with requests.Session() as session:
    session.headers.update({"X-Lab-Token": "demo-token"})
    created = session.post(
        f"{base}/items",
        json={"name": "lab item", "price": 5},
        timeout=5,
    )
    fetched = session.get(f"{base}/items/{created.json()['id']}", timeout=5)

print("Create status:", created.status_code)
print("Fetch status:", fetched.status_code)
print("Body:", fetched.text)
```

Purpose: a `Session` object reuses one connection and keeps headers for every request. `session.post` sends a POST request with a JSON body. The `json` argument makes requests serialize the dictionary and set the correct content type. `session.get` then fetches the new item. The `timeout` value avoids indefinite waits.

Prerequisites: Python 3.11, the requests package, and a local service that supports POST and GET on `/items`.

Expected output is illustrative: `Create status: 201`, `Fetch status: 200`, and a JSON body containing the item name.

Security implications: the script trusts the response from its own lab service. In real code, validate response shape before using it, and never echo untrusted response data into HTML without encoding.

Common errors: a `KeyError` for `id` means the response did not contain the expected field. A 405 status means the method is not allowed on that path.

Verification: capture the same exchange in a local intercepting proxy and compare the request lines with the script.

## Advanced Topics

Statelessness is a key property of HTTP. Each request is independent from the protocol's point of view. The server does not remember the previous request unless the application adds state. Applications add state with cookies, sessions, and tokens. See [[Cookies-and-Sessions-HTTP]].

Not all web traffic follows a single request-response pair. Server-sent events (SSE) let a server push updates to a browser over one long-lived connection. WebSockets provide full-duplex communication after an upgrade handshake. Both start as an HTTP request, which is why understanding the request-response pattern still matters. These topics are explored in [[API-Communication-Layers]] and in the vulnerabilities chapter.

Caching changes the pattern because a response can come from a cache rather than the origin server. The client may not know that an intermediary answered. This is why cache controls and the `Vary` header are security-relevant. See [[HTTP-Caching-and-Conditional-Requests]].

At enterprise scale, request-response traffic passes through several TLS termination points. Each termination creates a new security boundary where headers can be added or removed. The `Forwarded` and `Via` headers record these hops, but they can be spoofed unless the proxy overwrites them. See [[HTTP-Proxy-Behavior]].

> [!important]+ Design consequence
>
> Because every request is independent, authorization must be checked on every request. There is no protocol-level memory that a user was already approved. This is why missing authorization checks are a frequent and serious flaw.

## Common Misconceptions

- Misconception: HTTP keeps a conversation open and remembers earlier requests. Correction: HTTP is stateless by design. Applications add state explicitly.
- Misconception: one web page equals one request. Correction: a page usually triggers many requests for subresources.
- Misconception: the server trusts the browser because the connection is secure. Correction: TLS protects transport, not the meaning of the data.
- Misconception: a client must be a user-facing program. Correction: any program that sends a request and reads a response is a client.

## Worked Scenario: A Shopping Cart Interaction

Consider a lab store application. A student clicks Add to Cart on a product page. The browser sends a POST request to `/cart` with a body containing the product identifier and quantity, plus a session cookie. The web server forwards the request to the application. Middleware reads the cookie, finds the session record, and identifies the user. Validation checks that the quantity is a positive integer within an allowed range. Authorization checks that the user may modify this cart. The handler calls a service that updates the database. The service returns the new cart total. The application builds a response with status 200 and a JSON body, adds security headers, and sends it back. The browser receives the response and updates the page with JavaScript.

Now consider what an attacker tries. The attacker changes the quantity to a negative number. If validation is missing, the total may become negative, which could be exploited later. The attacker also changes the product identifier to another user's cart entry. If authorization checks only that a user is logged in and not which cart belongs to them, the attacker modifies someone else's data. Both flaws live in the application, not in the transport.

The same interaction also shows why HTTP is called stateless. The protocol sees a POST request and a response. It has no concept of a cart. The cart exists because the server stores it and the cookie identifies the session. If the cookie is stolen, the attacker can send the same POST request and the server will treat it as the victim. This is why cookie protection and per-request authorization matter as much as validation. A control that only checks the first request in a flow leaves later requests open.

## Summary

The client-server model assigns requests to clients and responses to servers. The exchange follows a fixed message structure with a start line, headers, an empty line, and an optional body. Every request crosses trust boundaries where an attacker may interfere. Security depends on validating data at each boundary, enforcing authorization on every request, and protecting transport with correctly validated TLS. The next notes examine the browser and server sides of this exchange in detail.

## References

- [Hypertext Transfer Protocol — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — R. Fielding et al., RFC 9112 — RFC Editor. Accessed 2026-11-26.
- [HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — R. Fielding et al., RFC 9110 — RFC Editor. Accessed 2026-11-26.
- [The TCP/IP Guide: Client/Server Model](http://www.tcpipguide.com/free/t_ClientServerNetworking.htm) — Charles M. Kozierok. Accessed 2026-11-26.
- [MDN Web Docs: Client-server overview](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Server-side/First_steps/Introduction) — Mozilla. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
- [Requests documentation](https://requests.readthedocs.io/en/latest/) — Kenneth Reitz and contributors. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
