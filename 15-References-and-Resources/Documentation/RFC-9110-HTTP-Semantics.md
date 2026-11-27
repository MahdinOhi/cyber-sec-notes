---
title: "RFC 9110 — HTTP Semantics"
module: References and Resources
category: Documentation
resource_type: rfc
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - rfc
  - http
  - web
  - internet-standard
  - semantics
url: https://www.rfc-editor.org/rfc/rfc9110
related_modules:
  - 07-Web-Security
  - 01-Networking-Fundamentals
---

# RFC 9110 — HTTP Semantics

> [!info]+ Key idea
>
> RFC 9110 defines the core concepts shared by every version of HTTP: resources, representations, methods, status codes, fields, caching inputs, and the http and https URI schemes. It separates semantics from the wire syntax used by individual HTTP versions.

## Verified identification

Metadata was checked on the RFC Editor info page and the RFC text on 2026-11-27.

| Field | Verified value |
|---|---|
| RFC number | 9110 |
| Exact title | HTTP Semantics |
| Publication date | June 2022 |
| Editors | R. Fielding, M. Nottingham, J. Reschke |
| Standardization status | Internet Standard (STD 97) |
| Obsoletes | RFC 2818, RFC 7231, RFC 7232, RFC 7233, RFC 7235, RFC 7538, RFC 7615, RFC 7694, and portions of RFC 7230 |
| Updates | RFC 3864 |
| Official text | https://www.rfc-editor.org/rfc/rfc9110 |
| Official info page | https://www.rfc-editor.org/info/rfc9110 |

> [!note]+ Why the split matters
>
> RFC 9110 deliberately holds the meaning of HTTP messages, while [[RFC-9113-HTTP-2]] and [[RFC-9114-HTTP-3]] define how those messages are encoded on a connection. A request method such as GET has the same meaning in all versions. Only the framing changes.

## Why HTTP needed a semantics document

HTTP began in 1990 as a simple mechanism with one method, GET, and a pathname. Over time it gained messages, media types, intermediaries, conditional requests, caches, and range requests. The specification was revised several times: RFC 2068 in 1997, RFC 2616 in 1999, and the RFC 7230 through RFC 7235 series in 2014.

The 2022 revision reorganized the material. Semantics and caching moved into separate documents, and HTTP/1.1 message syntax moved into its own specification. All three major HTTP versions rely on the semantics in RFC 9110. The document states that the versions have not obsoleted each other because each has benefits and limitations depending on context.

This is the first idea a beginner should take away. When someone says "HTTP does not allow that," ask which part of HTTP. The answer may be about semantics, about caching, or about the syntax of one version. Citing the right document prevents confusion.

## Core concepts

The target of a request is called a resource. HTTP does not limit what a resource can be. Most resources are identified by a Uniform Resource Identifier, abbreviated URI. A representation is information that reflects a past, current, or desired state of a resource, in a format that can be communicated. The representation consists of metadata plus a stream of data.

A key design choice is information hiding. HTTP transfers a representation of a resource, not the resource itself. This allows a URI to identify something dynamic, such as the current weather in a location, while the response carries a representation generated at the time of the request.

The document defines the roles that appear in an exchange:

- Client: a program that establishes a connection to send requests.
- Server: a program that accepts connections and sends responses.
- User agent: the client that initiates a request, such as a browser or a background script.
- Origin server: the program that can originate authoritative responses for a target resource.
- Intermediary: a proxy, gateway, or tunnel that forwards or transforms messages.
- Cache: a local store of previous responses plus the system that manages it.

The same program can act as a client on one connection and a server on another. Roles describe behavior for a particular message, not permanent identity.

## Messages

A request message carries a method and a request target. It may also carry header fields, content, and trailer fields. A response message carries a status code and may carry header fields, content, and trailers. HTTP is stateless: each request can be understood in isolation, and the relationship between messages on a connection does not change their meaning.

Because HTTP is stateless, a server must not assume that two requests on the same connection come from the same user agent unless the connection is secured and specific to that agent. The document cites non-standard extensions that violated this rule and caused security and interoperability problems.

Intermediaries add complexity. A proxy is chosen by the client. A gateway, also called a reverse proxy, acts as an origin server on the outbound side and forwards requests inward. A tunnel is a blind relay that does not change messages. The terms upstream and downstream describe message direction, while inbound means toward the origin server and outbound means toward the user agent.

## Methods

A method expresses the intent of a request. RFC 9110 defines the following methods and their properties:

| Method | Purpose | Safe | Idempotent |
|---|---|---|---|
| GET | Transfer a current representation of the target resource. | Yes | Yes |
| HEAD | Same as GET but without response content. | Yes | Yes |
| POST | Process content according to the resource's semantics. | No | No in general |
| PUT | Replace the target resource with the request content. | No | Yes |
| DELETE | Remove the target resource. | No | Yes |
| CONNECT | Establish a tunnel to the target resource. | No | No |
| OPTIONS | Describe communication options for the target. | Yes | Yes |
| TRACE | Perform a message loop-back test. | Yes | Yes |

Safe means the client does not request a state change. Idempotent means repeating the request has the same intended effect as one request. These properties matter for caching, retries, and browser behavior. A client may automatically retry an idempotent request after a connection failure, but it should not automatically retry a non-idempotent one.

## Status codes and fields

Status codes are grouped into five classes: 1xx informational, 2xx successful, 3xx redirection, 4xx client error, and 5xx server error. The document defines specific codes such as 200 OK, 206 Partial Content, 304 Not Modified, 308 Permanent Redirect, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, and 500 Internal Server Error.

Fields carry metadata. They are divided into representation metadata, request modifiers, response control data, and authentication information. Field names are case-insensitive. Senders must not generate protocol elements that do not match the defined grammar, and recipients should parse defensively.

Authentication uses challenge and response fields. A server sends a challenge in a 401 response, and the client supplies credentials in an Authorization field. The document frames authentication as part of semantics but leaves specific schemes to other specifications.

## URI schemes

RFC 9110 defines the http and https URI schemes. The http scheme assumes an origin server listening for TCP connections on the indicated port, with default port 80. The https scheme adds TLS protection, with default port 443. A client must ensure that https requests are secured before communication and must accept only secured responses.

The document deprecates userinfo in http and https URIs. A sender must not generate a userinfo subcomponent, and a recipient should treat its presence as an error because it is often used to obscure authority for phishing. It also defines normalization rules: default ports may be omitted, the scheme and host are case-insensitive, and an empty path is equivalent to a path of `/` except for OPTIONS.

## A typical exchange

The example below mirrors the one in the RFC, with a GET request and a 200 response.

```http
GET /hello.txt HTTP/1.1
Host: www.example.com
User-Agent: curl/7.64.1
Accept-Language: en, mi
```

```http
HTTP/1.1 200 OK
Date: Mon, 27 Jul 2009 12:28:53 GMT
Content-Type: text/plain
Content-Length: 51
ETag: "34aa387-d-1568eb00"
Accept-Ranges: bytes
Vary: Accept-Encoding
```

The ETag is a validator used in conditional requests. The Vary field tells a cache which request fields affect the selected representation. Both concepts are defined here but implemented according to the caching specification.

## Conditional requests and validators

A validator is metadata that lets a client ask whether a stored representation is still current. RFC 9110 defines two kinds: strong validators, typically an ETag that changes with every byte-level change, and weak validators, typically a Last-Modified timestamp. Conditional request fields include If-Match, If-None-Match, If-Modified-Since, If-Unmodified-Since, and If-Range.

The usual pattern is simple. A client stores an ETag from an earlier 200 response. On the next request it sends If-None-Match with that value. If the resource is unchanged, the server answers 304 Not Modified with no content. If the resource changed, the server sends a fresh 200 with the new representation. This saves bandwidth and lets caches avoid transferring data they already hold.

Strong and weak comparison differ. If-Match uses strong comparison because it protects an update from overwriting a different representation. If-None-Match uses weak comparison because a semantically equivalent representation is good enough for a cache. Confusing the two can cause lost updates or unnecessary transfers.

Range requests operate on the same idea. A client sends a Range field to request part of a representation. A server that supports it answers 206 Partial Content with a Content-Range field. A server that ignores the field answers 200 with the whole representation. Range requests support resume of large downloads and media seeking.

## Content negotiation

A resource may have several representations. Content negotiation is the set of mechanisms that selects one for a request. RFC 9110 describes proactive negotiation, where the client sends preferences such as Accept, Accept-Encoding, Accept-Language, and Accept-Charset, and the server selects a representation. Reactive negotiation uses a 300 Multiple Choices response and lets the user agent choose.

The Vary field is essential to caching in this model. It lists the request fields that the server used to select the representation. A cache may reuse a stored response only for later requests whose fields match those listed in Vary. A server that forgets to send Vary can serve the wrong language or encoding to a different client, which is a frequent production bug.

## Practical observation

```bash
# Send a request and show only response headers
curl -sS -D - -o /dev/null https://example.com/

# Show the negotiation values a server sees
curl -sS -H 'Accept-Language: en' -H 'Accept: text/html' -D - -o /dev/null https://example.com/

# Inspect a GET response with verbose protocol detail
curl -v https://example.com/
```

These commands are safe for public documentation sites but should be aimed at a local lab server when experimenting with unusual methods or headers. In Wireshark, the filter `http.request.method == "GET"` isolates GET requests, and `http.response.code == 304` shows conditional responses.

## Security considerations

HTTP is an intermediated protocol, and the RFC is careful about trust boundaries. Network intermediaries that filter traffic without the sender's knowledge are indistinguishable from on-path attackers at the protocol level. Interception proxies can introduce security flaws by violating semantics.

Other important points include:

- Userinfo in URIs supports phishing and must not be generated.
- Message content is not protected by HTTP itself. Confidentiality and integrity come from TLS.
- Recipients may apply workarounds for known broken implementations, but only for those specific implementations.
- Automatic retry applies only to requests that are safe or idempotent.

These topics connect directly to `07-Web-Security/`, where header-based defenses, cross-origin rules, and authentication flows are studied in detail.

## Relationship to other RFCs

RFC 9110 obsoletes eight full RFCs and part of RFC 7230, and updates RFC 3864. It is the semantic base for [[RFC-9113-HTTP-2]] and [[RFC-9114-HTTP-3]]. Caching is defined in a companion specification that this document references by name. Within the vault, see [[RFC-Index]], [[IETF-RFC-Documentation]], and the automation guide [[Generate-Documentation-Index]].

## Limitations and common misconceptions

- RFC 9110 is not a wire-format specification for HTTP/1.1, HTTP/2, or HTTP/3.
- It is an Internet Standard, not a Proposed Standard. Verify status before writing a citation.
- The https scheme is defined here, but TLS itself is specified in [[RFC-9846-TLS-1-3]].
- Caching rules are referenced, not fully restated.

## Related vault notes

- `07-Web-Security/`: request smuggling, header injection, authentication, and cross-origin controls.
- `01-Networking-Fundamentals/`: TCP and TLS as the transport under HTTP/1.1 and HTTP/2.
- `15-References-and-Resources/Cheat-Sheets/HTTP-Headers-Cheat-Sheet.md`: field reference.

## References

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — RFC Editor, June 2022. Accessed 2026-11-27.
- [RFC 9110 info page](https://www.rfc-editor.org/info/rfc9110) — RFC Editor, status and obsoletes relationships. Accessed 2026-11-27.
- [RFC Editor home](https://www.rfc-editor.org/) — IETF. Accessed 2026-11-27.
