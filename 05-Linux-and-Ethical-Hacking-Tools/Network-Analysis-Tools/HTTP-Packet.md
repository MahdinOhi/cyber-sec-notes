---
title: HTTP Packet
aliases:
  - HTTP Message Format
  - HTTP Request and Response
  - RFC 9112
tags:
  - packet-analysis
  - http
  - application-layer
  - rfc-9112
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# HTTP Packet

> [!info]+ Key idea
>
> HTTP messages are plain text in version 1.1: a request or status line, a set of headers, a blank line, and an optional body. That readability makes HTTP the most instructive protocol to analyse, but it also creates a large attack surface because anything in a header or URL may be interpreted by a server, proxy, or application as commands or data.

## Standards and purpose

The HTTP/1.1 message syntax is defined in RFC 9112, with general semantics in RFC 9110. Earlier documents such as RFC 7230 and the original RFC 2616 are superseded but still referenced in older material. HTTP is the application protocol of the web. A client sends a request describing a method and a target resource, and a server returns a response with a status code and the requested representation.

HTTP/1.1 runs over TCP, normally port 80, and the encrypted form HTTPS runs over TLS on port 443, described in [[TLS-Packet]]. The notable point for analysis is that in HTTPS the HTTP messages are encrypted; an observer sees the TLS records but not the URLs or headers unless they control an endpoint. This is why web proxies terminate TLS, a topic explored in the web security tools module.

The message is carried as the payload of a TCP segment. Because HTTP messages can be longer than one segment, an analyser usually reassembles the TCP stream rather than reading individual packets. The encapsulation chain is shown below.

```mermaid
flowchart TD
    APP["Application content such as HTML or JSON"]
    HTTP["HTTP message with request line or status line and headers"]
    TCP["TCP segment with sequence numbers"]
    IP["IPv4 or IPv6 packet"]
    APP --> HTTP
    HTTP --> TCP
    TCP --> IP
```

## The HTTP request message

A request consists of a start line, header fields, a blank line, and an optional body. The table below lists the components of the start line and common header fields from RFC 9112 and RFC 9110.

| Component | Example | Purpose |
|---|---|---|
| Method | GET | The action the client wants the server to perform |
| Request target | /index.html?q=test | The resource being requested, often a path with a query string |
| HTTP version | HTTP/1.1 | The protocol version used by the message |
| Host header | Host: www.example.com | The authority the request is directed to, required in HTTP/1.1 |
| User-Agent | User-Agent: Mozilla/5.0 | A string identifying the client software |
| Accept | Accept: text/html | Content types the client is willing to receive |
| Cookie | Cookie: session=abc123 | Name-value pairs stored by the server and returned by the client |
| Content-Type | Content-Type: application/json | The media type of the request body |
| Content-Length | Content-Length: 348 | The size of the body in bytes |
| Authorization | Authorization: Bearer token | Credentials for the requested resource |
| Referer | Referer: https://example.com/ | The previous page, spelled as in the standard |

> [!note]+ Header names are case-insensitive
>
> HTTP header field names are case-insensitive, so `Host`, `host`, and `HOST` are equivalent. Values may be case-sensitive depending on the field. An analyser normalises names, but a raw parser must handle any casing.

## The HTTP response message

A response begins with a status line containing the version, a three-digit status code, and a reason phrase. The table below shows common status codes and selected response headers.

| Component | Example | Purpose |
|---|---|---|
| Status code | 200 | A numeric result category: 1xx informational, 2xx success, 3xx redirection, 4xx client error, 5xx server error |
| Reason phrase | OK | A human-readable description, not interpreted by clients |
| Server | Server: nginx/1.24 | Identifies server software, often inaccurate or deliberately obscured |
| Set-Cookie | Set-Cookie: session=abc; HttpOnly | Sets a cookie in the client |
| Content-Type | Content-Type: text/html | The media type of the response body |
| Content-Length | Content-Length: 1520 | The size of the body in bytes |
| Transfer-Encoding | Transfer-Encoding: chunked | The body is sent in chunks, so no Content-Length is present |
| Cache-Control | Cache-Control: max-age=3600 | Caching directives |
| Location | Location: /login | The target of a redirect |

Common status codes include 200 OK, 301 Moved Permanently, 302 Found, 304 Not Modified, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, and 500 Internal Server Error. An analyst uses the distribution of codes to understand application behaviour: a spike in 404 responses may indicate scanning, and a spike in 500 responses may indicate an attack that is breaking the application.

## Methods and their meaning

The methods defined in HTTP include the following.

- GET retrieves a representation of a resource and should not change server state.
- HEAD is like GET but returns headers only, with no body.
- POST submits data, often creating a resource or triggering an action.
- PUT replaces a resource with the request content.
- DELETE removes a resource.
- OPTIONS asks which methods and capabilities the server supports.
- PATCH applies a partial modification.
- TRACE echoes the request back, useful for debugging but dangerous if enabled because it can expose headers.

Methods are classified as safe if they do not modify state and idempotent if repeating them has the same effect as doing them once. GET, HEAD, and OPTIONS are safe; PUT and DELETE are idempotent; POST is neither by default. Confusion here causes real vulnerabilities, which is why the distinction matters to an analyst.

## Normal versus abnormal behaviour

Normal HTTP/1.1 traffic has a well-formed start line, a Host header, sensible header values, and a body whose size matches Content-Length when that header is used. A browser request includes a typical User-Agent, Accept, Accept-Language, and Cookie pattern. Responses have appropriate status codes and content types. A TLS-wrapped request is invisible in the HTTP layer unless decrypted.

Abnormal behaviour includes the following.

- Malformed request lines, such as extra spaces or a missing HTTP version, which may indicate a scanner or an exploit attempt.
- Conflicting headers, such as both Content-Length and Transfer-Encoding, which is the foundation of request smuggling attacks.
- A Host header that does not match the destination IP, which may indicate virtual host enumeration or a malicious proxy setup.
- Unusual or missing User-Agent values, which may indicate a script or an attack tool.
- URLs containing encoded characters, SQL syntax, script tags, or path traversal sequences such as `../`, which suggest injection attempts.
- A high rate of 404 responses, which suggests directory or vulnerability scanning.
- Large request bodies to endpoints that do not normally accept them, which may be an upload attack or data exfiltration.
- Responses with a status code inconsistent with the request, which may indicate a proxy or an application error.

> [!important]+ Read the decoded stream
>
> Percent-encoded characters in a URL, such as `%2e%2e%2f` for `../`, are decoded by the server. Wireshark can show the raw bytes, but the analyst must mentally decode them or use a tool that does. A payload that looks harmless in raw form can be a traversal or injection attempt once decoded.

## How attackers abuse HTTP

Web attacks are too broad to enumerate fully here; the web module covers them in depth. The packet-level view of the most common patterns is what matters in this note.

SQL injection appears as SQL syntax in a URL parameter or request body, for example a value containing `' OR 1=1--`. Cross-site scripting appears as script tags or event handlers in parameters. Command injection appears as shell metacharacters. Path traversal appears as encoded dot-dot-slash sequences. An analyst detects these by decoding parameters and matching against known patterns, while remembering that legitimate applications may contain similar strings.

HTTP request smuggling exploits disagreement between a front-end proxy and a back-end server about where one request ends and the next begins. The classic forms use conflicting Content-Length and Transfer-Encoding headers. A successful attack lets a smuggled request bypass security controls or poison a connection used by other users. Detection requires inspecting the raw headers of every request on a front-end capture, not just the decoded application data.

Header injection and response splitting occur when an application reflects user input into a header, allowing an attacker to inject extra headers or an entire new response. Cookie manipulation can lead to session hijacking if a session identifier is predictable or transmitted without the HttpOnly and Secure flags.

Directory and vulnerability scanning generate many requests to guessed paths, producing a characteristic pattern of 404 responses interspersed with occasional 200 or 403 responses. The tool that performs the scan is less important than the pattern in the capture.

> [!warning]+ Authorized lab only
>
> Send attack payloads only against intentionally vulnerable local applications such as DVWA or Juice Shop running on a lab VM, reached through an address on 192.168.56.0/24. Never test a public website, never use real credentials, and never include sensitive data in a payload. Capture the traffic, identify each pattern in the stream, verify that the application or WAF blocks it where expected, and clean up any created records or accounts.

## Detection and remediation

Defence is mostly an application and web-server responsibility, but packet analysis provides evidence and detection inputs. Use a web application firewall to block known patterns, validate and encode all input on the server side, set HttpOnly and Secure on cookies, disable TRACE, keep servers and frameworks patched, and normalise conflicting headers at the proxy. Detection engineering turns the patterns above into rules; see [[Anomaly-Detection-Packets]] and `07-Web-Security/`.

The following commands inspect HTTP traffic in a prepared capture.

```bash
# List HTTP requests with method host and URI
tshark -r lab.pcap -Y http.request -T fields -e frame.number -e http.request.method -e http.host -e http.request.uri

# Find requests with a SQL-looking payload in the URI
tshark -r lab.pcap -Y "http.request.uri contains \"OR\" || http.request.uri contains \"%27\"" -T fields -e frame.number -e http.request.uri

# Show response status codes and their counts
tshark -r lab.pcap -Y http.response -T fields -e http.response.code | sort | uniq -c | sort -rn
```

The first command prints the basic request triple: method, host, and URI. The second is a deliberately simple heuristic for suspicious URIs; it will produce false positives and should be refined with decoded parameters. The third pipes status codes through standard Unix tools to count them, which quickly reveals a scanning spike. Filter syntax and the distinction between capture and display filters are explained in [[Packet-Filtering-Fundamentals]].

```python
from scapy.all import PcapReader, TCP, Raw
import re

pattern = re.compile(rb"(?i)(union\s+select|%27|<\s*script|%2e%2e%2f)")
with PcapReader("lab.pcap") as reader:
    for pkt in reader:
        if TCP in pkt and Raw in pkt:
            payload = bytes(pkt[Raw].load)
            if pattern.search(payload):
                print(payload[:160].decode(errors="replace"))
```

This Scapy script scans raw TCP payloads for simple attack signatures using a compiled regular expression over bytes. The patterns cover SQL union, an encoded quote, a script tag, and an encoded traversal. It is intentionally small and will miss obfuscated variants; a production detector would decode URLs first. Raw payload inspection is necessary because Scapy does not provide a full HTTP dissector for every case. dpkt has an HTTP module, described in [[PCAP-Analysis]], but it is minimal and also requires careful handling.

## Practical lab workflow

1. Browse a local web application through a capture and identify a complete request and response pair in the reassembled TCP stream.
2. Compare the fields with the tables above, including the blank line that separates headers from body.
3. Use `curl` from the command line to send a GET and a POST request, and observe the differences in the start line and headers.
4. Generate a request with a benign test payload containing a harmless encoded string and confirm that the heuristic script flags it.
5. Against the local vulnerable app only, send one safe injection test and observe both the request and the application's response.
6. Verify that the application or WAF blocks the test, and record the evidence.
7. Clean up any test records and stop the capture.

## Advanced considerations

HTTP/2, defined in RFC 9113, is a binary protocol. It uses frames with types such as HEADERS and DATA, and it compresses headers with HPACK. An analyser cannot read it as plain text, and Wireshark needs the TLS keys or a start of connection at a port it treats as HTTP/2 to decode it properly. HTTP/3 uses QUIC over UDP and is described in RFC 9114. The analyst should identify the version before choosing the decoding approach.

Chunked transfer encoding means there is no Content-Length header. The body is divided into chunks, each preceded by a size in hexadecimal. A parser that assumes Content-Length will misread the message, which is one reason request smuggling works.

Compression and content encoding can hide payloads from simple text signatures. A gzip-compressed response body appears as binary bytes unless the analyser decompresses it. Wireshark can do this with preferences enabled, and Python can do it with the standard library after extracting the body.

## Worked example: a request and response pair

The following messages are illustrative examples written for teaching; they are not captured output.

```text
GET /index.html?q=test HTTP/1.1
Host: www.example.test
User-Agent: LabBrowser/1.0
Accept: text/html
Cookie: session=demo
```

```text
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 42
Set-Cookie: prefs=light; HttpOnly
```

The request line names the method, the target, and the version. The Host header is required in HTTP/1.1 and tells a server with many virtual hosts which site is wanted. The blank line after the last header is not optional: it marks the end of the headers, and a parser that cannot find it will wait indefinitely. A GET request normally has no body, so the message ends there.

The response status line gives the version, a numeric code, and a reason phrase. A code of 200 means success. The Content-Type says the body is HTML, and Content-Length tells the client exactly how many bytes to read. Set-Cookie instructs the client to store a value, and the HttpOnly attribute tells the browser not to expose it to scripts. If Transfer-Encoding chunked were present instead of Content-Length, the body would be divided into sized chunks.

An analyst reads this pair by first finding the boundary between headers and body, then checking that the body length matches the declared length. A mismatch may indicate a proxy that modified the message, a truncated capture, or a request smuggling attempt of the kind described above. Because a TCP stream can span many packets, the analyst usually reassembles the stream before reading the message, as explained in [[TCP-Packet]].

Security-relevant information is spread across the message. The User-Agent can identify an automated tool, the Referer shows where a request came from, and the Authorization header carries credentials that must never appear in a report. Cookies often contain session identifiers, so a capture of HTTP traffic before TLS is highly sensitive. When writing a report, redact these values and describe their presence instead of reproducing them. Encrypted traffic hides all of this, which is why the TLS note describes what remains visible.

## Where to go next

Read [[TCP-Packet]] for the transport, [[TLS-Packet]] for HTTPS, [[DNS-Packet]] for how the server name is resolved, and [[Packet-Analysis-Automation]] for scaling HTTP analysis. Web application security is in `07-Web-Security/` and the Burp and ZAP tools live in the web security tools module.

## References

- [RFC 9112: HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — IETF, 2022. Accessed 2026-11-25.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF, 2022. Accessed 2026-11-25.
- [RFC 9113: HTTP/2](https://www.rfc-editor.org/rfc/rfc9113) — IETF, 2022. Accessed 2026-11-25.
- [RFC 9114: HTTP/3](https://www.rfc-editor.org/rfc/rfc9114) — IETF, 2022. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [Wireshark: HTTP Dissector](https://www.wireshark.org/docs/dfref/h/http.html) — Wireshark documentation team, current. Accessed 2026-11-25.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy contributors, current. Accessed 2026-11-25.
