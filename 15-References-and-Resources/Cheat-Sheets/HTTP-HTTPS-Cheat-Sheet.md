---
title: HTTP and HTTPS Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: beginner
status: ACTIVE
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - networking
  - http
  - https
  - web
url: https://www.rfc-editor.org/rfc/rfc9110.txt
related_modules:
  - 01-Networking-Fundamentals/
  - 07-Web-Security/
  - 03-Network-Security/
  - 15-References-and-Resources/
---

# HTTP and HTTPS Cheat Sheet

> [!info]+ Key idea
>
> HTTP is a stateless request and response protocol for accessing resources identified by URIs. HTTPS is HTTP carried over TLS, which authenticates the server and protects the exchange with encryption and integrity checks.

## 1. Topic and Purpose

RFC 9110 defines HTTP semantics as shared by all versions of the protocol. It states that HTTP is a family of stateless, application-level, request and response protocols with a uniform interface. A client sends a request containing a method and a target URI. A server returns a response containing a status code, header fields, and optional content. Each message can be understood in isolation; the protocol does not require the server to remember previous requests.

HTTPS uses the `https` URI scheme. RFC 9110 says an `https` origin must establish a TLS connection secured for HTTP communication, meaning that the server is authenticated as acting for the identified authority and that the communication has confidentiality and integrity protection. HTTP/2 and HTTP/3 keep the same semantics but change the wire format; HTTP/3 runs over QUIC rather than TCP.

This cheat sheet gives the learner the method and status code tables, the header fields most often inspected, the `curl` flags used in labs, the response format, and the common errors. Detailed vulnerability theory belongs in `07-Web-Security/`. Certificate internals belong in [[TLS-Cheat-Sheet]].

> [!note]+ Stateless does not mean sessionless
>
> HTTP messages are independent, but applications add state with cookies, tokens, or server-side sessions. The protocol itself does not provide that state.

## 2. Prerequisites

- Basic URL structure: scheme, host, optional port, path, and query string.
- Understanding of TCP from [[TCP-IP-Cheat-Sheet]] and DNS from [[DNS-Cheat-Sheet]].
- A lab web server or an intentionally vulnerable application. Do not test arbitrary public sites.
- `curl` installed locally. `openssl` is useful for certificate checks.

## 3. Command Summary

| Command | Purpose | Basic syntax |
|---|---|---|
| `curl -I` | Fetch only response headers | `curl -I https://lab.example/` |
| `curl -v` | Show verbose request and response detail | `curl -v https://lab.example/` |
| `curl -X` | Use a specific method | `curl -X POST https://lab.example/api` |
| `curl -d` | Send data in a POST body | `curl -d "field=value" https://lab.example/api` |
| `curl -H` | Add a request header | `curl -H "Accept: application/json" https://lab.example/` |
| `curl -L` | Follow redirects | `curl -L https://lab.example/` |
| `curl -k` | Skip certificate validation, lab only | `curl -k https://lab.example/` |
| `curl --http1.1` | Force HTTP/1.1 | `curl --http1.1 https://lab.example/` |
| `openssl s_client` | Inspect the TLS connection | `openssl s_client -connect lab.example:443` |

All examples use `lab.example` or `www.example.com` as synthetic names. No request is sent by this document.

## 4. Syntax and Parameters

### Request and response structure

A request line contains a method, a request target, and an HTTP version. Header fields follow, one per line. A blank line ends the header section. Optional content follows the blank line.

```http
GET /hello.txt HTTP/1.1
Host: www.example.com
User-Agent: curl/8.0
Accept: */*
```

A response begins with a status line containing the version, status code, and reason phrase, followed by header fields and optional content. RFC 9110's own example uses `GET /hello.txt` and a `200 OK` response with `Content-Type: text/plain`.

### Methods

| Method | Purpose | Safe | Idempotent |
|---|---|---|---|
| GET | Retrieve a representation | Yes | Yes |
| HEAD | Retrieve headers only | Yes | Yes |
| POST | Submit content to a resource | No | No |
| PUT | Replace or create a resource at a target URI | No | Yes |
| DELETE | Remove a resource | No | Yes |
| PATCH | Apply a partial modification | No | No |
| OPTIONS | Discover supported methods and capabilities | Yes | Yes |
| CONNECT | Establish a tunnel, commonly used by proxies | No | No |
| TRACE | Echo the request for diagnostics | Yes | Yes |

Safe methods are not expected to cause side effects. Idempotent methods can be repeated with the same intended effect. PATCH is defined in a separate specification, and its inclusion here reflects common practice rather than RFC 9110's core list.

### Status codes

| Code | Meaning | Typical lab interpretation |
|---:|---|---|
| 200 | OK | Request succeeded |
| 201 | Created | A resource was created, often after POST or PUT |
| 204 | No Content | Success with no response body |
| 206 | Partial Content | A range request succeeded |
| 301 | Moved Permanently | Resource has a new permanent URI |
| 302 | Found | Temporary redirect |
| 304 | Not Modified | Cache validation succeeded, use the stored copy |
| 307 | Temporary Redirect | Redirect that preserves the method |
| 308 | Permanent Redirect | Permanent redirect that preserves the method |
| 400 | Bad Request | The request could not be parsed or was invalid |
| 401 | Unauthorized | Authentication is required |
| 403 | Forbidden | Access is denied |
| 404 | Not Found | No resource at the target URI |
| 405 | Method Not Allowed | The method is not supported for the resource |
| 409 | Conflict | The request conflicts with current state |
| 413 | Content Too Large | Request content exceeds a server limit |
| 418 | Unused | Reserved by the specification as unused |
| 429 | Too Many Requests | Rate limiting, defined in a separate specification |
| 500 | Internal Server Error | The server failed unexpectedly |
| 502 | Bad Gateway | An upstream response was invalid |
| 503 | Service Unavailable | The server is overloaded or in maintenance |
| 504 | Gateway Timeout | An upstream server did not answer in time |

### Important header fields

| Header | Direction | Purpose |
|---|---|---|
| Host | Request | Identifies the authority, required in HTTP/1.1 |
| User-Agent | Request | Describes the client |
| Accept | Request | Lists acceptable media types |
| Accept-Encoding | Request | Lists acceptable content codings |
| Authorization | Request | Carries credentials |
| Cookie | Request | Sends stored cookies |
| Content-Type | Both | Describes the media type of content |
| Content-Length | Both | Gives content size in bytes |
| Location | Response | Gives a target URI for redirects |
| Set-Cookie | Response | Stores a cookie in the client |
| Cache-Control | Both | Controls caching behaviour |
| ETag | Response | Provides a validator for conditional requests |
| Strict-Transport-Security | Response | Requests HTTPS-only access, defined separately |
| Content-Security-Policy | Response | Restricts resource loading, defined separately |

### `curl` flags

`curl` is a client that transfers data with a URL. `-I` sends HEAD and prints only headers. `-v` prints verbose connection information including DNS resolution, TCP connection, TLS handshake, and headers. `-X` sets the method explicitly. `-d` sends data with the chosen method, defaulting to POST. `-H` adds a header. `-L` follows redirects. `-o` writes the body to a file. `-w` prints a formatted summary after completion.

```bash
curl -v -I https://www.example.com/
curl -X POST -H "Content-Type: application/json" -d '{"lab":"value"}' https://lab.example/api
curl -L -o response.txt -w "status=%{http_code} time=%{time_total}\n" https://lab.example/
```

The JSON body in the second command is synthetic. Use a lab endpoint only.

### HTTPS and certificates

A browser or `curl` validates the server certificate against its trust store, checks that the certificate name matches the host, and checks validity dates. Failure produces an error and stops the request unless verification is disabled. `-k` disables verification and is acceptable only against a lab service with a self-signed certificate. See [[TLS-Cheat-Sheet]] for the handshake.

## 5. Practical Examples

### Example 1 — Read response headers

```bash
curl -I https://www.example.com/
```

Expected illustrative output includes a status line, `content-type`, `content-length`, `date`, and `server`. Header names are case-insensitive, but servers often use lowercase in HTTP/2 and HTTP/3.

### Example 2 — Send a POST with JSON in the lab

```bash
curl -X POST -H "Content-Type: application/json" -d '{"item":"synthetic"}' https://lab.example/api/items
```

The server should return `201 Created` or `200 OK`. An illustrative response body is `{"id":42,"item":"synthetic"}`. This is a lab-only example.

### Example 3 — Test a redirect

```bash
curl -s -o /dev/null -w "%{http_code} %{redirect_url}\n" https://lab.example/old
```

`-s` silences progress output. `-o /dev/null` discards the body. `-w` prints the status code and redirect target. Without `-L`, a `302` is shown rather than followed.

### Example 4 — Inspect TLS details from curl

```bash
curl -v -I https://www.example.com/ 2>&1 | grep -E "SSL connection|subject:|issuer:|ALPN"
```

The `2>&1` expression merges standard error into standard output so `grep` can filter verbose lines. This shows the negotiated TLS version, certificate subject and issuer, and the application-layer protocol negotiated by ALPN.

### Example 5 — Force a version for comparison

```bash
curl --http1.1 -I https://lab.example/
```

Forcing a version helps determine whether a problem is specific to one HTTP version. Do not treat a header difference as a vulnerability without understanding the server configuration.

## 6. Output Format

Illustrative response to `curl -I`:

```text
HTTP/2 200
content-type: text/html; charset=UTF-8
content-length: 1256
date: Fri, 27 Nov 2026 10:00:00 GMT
server: lab-server
strict-transport-security: max-age=31536000
```

Illustrative verbose summary lines:

```text
* Connected to www.example.com (192.0.2.10) port 443
* ALPN: offers h2,http/1.1
* SSL connection using TLSv1.3 / AEAD-AES256-GCM-SHA384
* subject: CN=www.example.com
* issuer: C=US, O=Synthetic Lab CA
```

All values are synthetic and shown for format only. No live request was made.

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| `curl: (6) Could not resolve host` | DNS failure | Check [[DNS-Cheat-Sheet]] and the spelling |
| `curl: (7) Failed to connect` | No listener or firewall | Check the service and port in the lab |
| `curl: (60) SSL certificate problem` | Untrusted or expired certificate | Use a trusted lab certificate; `-k` only in lab |
| `curl: (35) TLS connect error` | Protocol or cipher mismatch | Check the TLS configuration in the lab |
| `403 Forbidden` | Authorization or policy denied access | Check credentials, headers, and application rules |
| `405 Method Not Allowed` | Method unsupported for the resource | Use `OPTIONS` to discover allowed methods |
| Empty response body from `-I` | HEAD intentionally omits the body | Use a GET without `-I` |
| Redirect loop with `-L` | Misconfigured redirects | Inspect each `Location` value with `-I` |

## 8. Troubleshooting

1. Confirm DNS resolution with `dig +short A` for the host.
2. Confirm a listener with `ss -tln` on the lab server.
3. Use `curl -v` to see where the request fails: DNS, TCP, TLS, or HTTP.
4. Check the status code before the body. A `2xx` code means the request reached application logic.
5. Inspect `Location` on `3xx` responses. A redirect to HTTP from HTTPS is a security concern in a real deployment.
6. For `4xx`, check request headers, authentication, and method.
7. For `5xx`, inspect server logs. See [[Linux-Logs-Cheat-Sheet]] or [[Windows-Event-Logs-Cheat-Sheet]].
8. Compare with `--http1.1` if the problem appears version-specific.
9. Record the full verbose exchange with synthetic data only; remove any real tokens before saving.

## 9. Security Considerations

- HTTPS protects the channel, not the endpoint. A compromised server can still return malicious content.
- A `301` or `302` can move a client to a different origin. Read the entire hostname, not just the suffix.
- Cookies and authorization headers are secrets. Never paste them into a note or share a verbose capture containing them.
- `curl -k` removes protection against interception. Use it only with a self-signed lab certificate.
- Status codes are hints, not proof. A `200` response can contain an error page.
- Header fields such as `Server` and `X-Powered-By` reveal product information; RFC 9110 discusses the privacy concern.
- Do not enumerate directories or send automated requests to systems without authorization.
- Respect rate limits and robots policies when using any public service for learning.

## 10. Related Notes

- [[TLS-Cheat-Sheet]] — certificate validation and handshake messages.
- `Cheat-Sheets/HTTP-Headers-Cheat-Sheet.md` covers response headers in more depth when that note is written.
- [[DNS-Cheat-Sheet]] — name resolution before the request.
- [[TCP-IP-Cheat-Sheet]] — transport underneath HTTP.
- [[Nmap-Cheat-Sheet]] — service detection often reports HTTP versions.

## References

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.txt) — IETF, June 2022, STD 97. Fetched 2026-11-27. Confirmed the method list, status code list, URI schemes, and the example request and response.
- [RFC 9112: HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112.txt) — IETF, June 2022. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.txt) — IETF, June 2022. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [curl documentation](https://curl.se/docs/manpage.html) — curl project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Foundation. Fetched 2026-11-27. The `http` and `http2` protocol families are listed.
