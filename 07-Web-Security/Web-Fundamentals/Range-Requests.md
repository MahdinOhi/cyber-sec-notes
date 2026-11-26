---
title: Range Requests
aliases:
  - HTTP Range Requests
  - Partial Content Requests
tags:
  - web-security
  - web-fundamentals
  - http
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Range Requests

> [!info]+ Key idea
>
> A range request asks a server for part of a resource instead of the whole thing. The client sends a Range header and the server answers with 206 Partial Content and a Content-Range header. Ranges support download resumption and video streaming, but they also create denial-of-service, cache, and parsing risks when combined with compression or weak validation.

## What Range Requests Are

A range request is an HTTP request that specifies a subset of a representation. A browser may use one to resume a download after a connection breaks. A video player uses ranges to fetch only the part of a file it needs. A PDF viewer may request individual pages. Range support is defined in RFC 9110. See [[HTTP-Methods]] and [[HTTP-Status-Codes]].

> [!note]+ Byte ranges
>
> HTTP ranges are measured in bytes, not characters or lines. Byte positions start at zero. A range of `bytes=0-1023` asks for the first 1024 bytes.

## Range Syntax

A client sends a `Range` header with one or more specifications:

- `bytes=0-499` asks for bytes 0 through 499 inclusive.
- `bytes=500-` asks for bytes 500 to the end.
- `bytes=-500` asks for the last 500 bytes, using a suffix range.
- `bytes=0-99,200-299` asks for two separate ranges.

A server that supports ranges sends `Accept-Ranges: bytes` in responses. A successful range response uses status `206 Partial Content` and includes `Content-Range: bytes 0-499/1000`, where the denominator is the total size. If the range is unsatisfiable, the server returns `416 Range Not Satisfiable`.

```http
GET /video.mp4 HTTP/1.1
Host: lab.example.test
Range: bytes=0-1023
```

```http
HTTP/1.1 206 Partial Content
Content-Type: video/mp4
Content-Range: bytes 0-1023/500000
Content-Length: 1024

[binary data]
```

These values are illustrative, not captured traffic.

### Multipart Responses

When a client requests several ranges, the server may return them in a single body using the `multipart/byteranges` media type. Each part carries its own `Content-Type` and `Content-Range`. Parsing this format is complex and can be a source of bugs. See [[MIME-Types-and-Character-Encoding]].

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: GET with Range bytes=0-1023
    S->>S: Check range against representation
    S->>C: 206 with Content-Range and partial body
```

## Conditional Ranges

A client can combine a range with a validator using `If-Range`. If the resource still matches the validator, the server returns the requested range. If it changed, the server returns the whole new representation with 200. This prevents mixing parts of two different versions. See [[HTTP-Caching-and-Conditional-Requests]].

## Security Analysis

Range requests have several security implications.

Threats and root causes:

- Range amplification denial of service. A single request can ask for thousands of small, overlapping ranges. The server must generate many parts, consuming CPU and bandwidth out of proportion to the request size.
- Range exhaustion with compression. If a server expands a compressed resource for every range request, an attacker can force repeated decompression of a large file. See [[HTTP-Compression]].
- Cache poisoning with ranges. If a cache stores a partial response without including the Range header in the key, another user may receive incomplete content.
- Header reflection. If a server echoes the Range value into an error page without encoding, it can produce cross-site scripting.
- 416 information disclosure. A 416 response may reveal the total resource size through `Content-Range`. Size information can help an attacker map resources, though it is often low impact.
- Parser disagreement. If a proxy and origin parse multi-range syntax differently, the response may not match what the client expected. This can contribute to request smuggling when combined with other ambiguities. See [[HTTP-Request-Smuggling-Concepts]].
- Authorization bypass. If a proxy handles range requests from cache but the origin would have required authorization, a user may receive protected content. Authorization must apply to partial responses too.
- Suffix range confusion. A negative range such as `bytes=-500` is interpreted relative to the end. Incorrect arithmetic can expose unintended bytes.

Prerequisites for amplification include a server that accepts multi-range requests without limits. Cache issues need a shared cache that ignores Range in the key.

Impact includes outages, data leakage, and inconsistent content delivery.

Detection includes monitoring requests with many ranges, repeated range requests for large files, and cache hits on partial responses.

Prevention and mitigation:

- Limit the number of ranges accepted per request and reject excessive counts.
- Reject overlapping ranges or merge them efficiently.
- Avoid decompressing full resources for each range; use precomputed offsets where possible.
- Include Range in cache keys or disable caching of partial responses.
- Encode any reflected Range value in error pages.
- Apply authorization before range processing.
- Normalize range syntax strictly at the edge.

> [!warning]+ A partial response is still a response
>
> It needs the same authorization and encoding checks as a full response. Do not treat 206 as less sensitive than 200.

Limitations include client behavior. Some clients request ranges speculatively, so strict limits should be tuned to avoid breaking legitimate use.

## Practical Examples

These examples use a local server.

### Example 1: Requesting a byte range with curl

```bash
curl -s -D - -o /dev/null -H "Range: bytes=0-99" \
  http://127.0.0.1:8000/large-file.bin
```

Purpose: the script asks for the first 100 bytes and prints response headers. A supporting server returns 206 with a Content-Range header.

Prerequisites: curl, a local server, and a file named `large-file.bin` larger than 100 bytes.

Expected output is illustrative: `HTTP/1.1 206 Partial Content`, `Content-Range: bytes 0-99/...`, and `Content-Length: 100`.

Security implications: confirm that authorization is checked before the range is served.

Verification: request an impossible range and confirm a 416 response.

### Example 2: Resuming a download in Python

```python
import requests

url = "http://127.0.0.1:8000/large-file.bin"
r = requests.get(url, headers={"Range": "bytes=100-199"}, timeout=5)
print("Status:", r.status_code)
print("Content-Range:", r.headers.get("Content-Range"))
print("Received bytes:", len(r.content))
```

Purpose: the script requests a specific slice and prints metadata. It shows how a client can resume or fetch a chunk.

Prerequisites: Python 3.11, requests, and a local file.

Expected output is illustrative: `Status: 206`, a Content-Range header, and `Received bytes: 100`.

Security implications: a server that ignores authorization for ranges leaks file content in slices.

Common errors: a 200 response means the server ignored the Range header.

Verification: compare bytes received with the requested range size.

### Example 3: Testing many ranges safely

```bash
curl -s -o /dev/null -w '%{http_code} %{time_total}\n' \
  -H "Range: bytes=0-0,2-2,4-4,6-6,8-8" \
  http://127.0.0.1:8000/large-file.bin
```

Purpose: this sends a multi-range request against your own lab server and prints status and elapsed time. It helps measure how expensive range handling is.

Prerequisites: curl and a local server that supports multipart ranges.

Expected output is illustrative: `206 0.015`.

Security implications: if many small ranges cause large CPU or bandwidth use, add limits. Never run this against systems you do not own.

Verification: increase the number of ranges gradually and observe resource use on the lab server.

## Advanced Topics

HTTP/2 and HTTP/3 keep range semantics unchanged. Range requests travel in HEADERS frames rather than a text request line. A gateway translating to HTTP/1.1 must preserve the Range value correctly. See [[HTTP-2]] and [[HTTP-3]].

Content delivery networks often serve ranges directly from cached copies. This is efficient for video but requires careful cache keys. If partial responses are stored without the Range value, users can receive wrong segments.

Range requests interact with conditional requests through If-Range. The server compares the validator first. This avoids mixing parts of different versions, which is important for executable files and documents.

Trade-offs include efficiency versus complexity. Multi-range support helps some clients but increases attack surface. Many servers support only a single range per request for this reason.

## Common Misconceptions

- Misconception: ranges count characters. Correction: they count bytes.
- Misconception: a 206 response always contains the full resource. Correction: it contains only the requested part.
- Misconception: range requests bypass authorization. Correction: they should not. Check authorization first.
- Misconception: every server supports ranges. Correction: Accept-Ranges indicates support; some servers ignore Range.

## Worked Scenario: Hardening a Video Download Endpoint

A lab application serves a large video file and supports range requests so a player can seek. A reviewer tests the endpoint for abuse.

The first test measures a normal range. A request for bytes 0 through 1023 returns 206 with a Content-Range header and a body of 1024 bytes. The reviewer confirms that authorization is checked before the range is served. A request without a valid session is rejected even for a partial body.

The second test measures a multi-range request. The reviewer asks for one hundred separate one-byte ranges. The server returns a multipart body and takes noticeably longer than a single range. The reviewer repeats with one thousand ranges and observes a further increase. The team sets a limit of ten ranges per request and merges overlapping ranges before processing. Requests above the limit return 416 or 400 with a generic message.

The third test examines compression interaction. The server compresses the video on the fly for each range. Because each range request triggers a fresh decompression of a large file, CPU use rises sharply. The team precomputes range-aligned chunks and stores them, or disables compression for media types that are already compressed.

The fourth test examines cache keys. A cache stores a partial response under the URL alone. A client that requests a different range receives the cached segment. The team adds the Range header to the cache key. Where the cache cannot do this, caching of partial responses is disabled.

The fifth test checks conditional behavior. The reviewer sends `If-Range` with an old ETag after the file changes. The server correctly returns the full representation with 200 instead of a stale segment. The reviewer confirms that the ETag changes when the file changes.

The sixth test checks error handling. The reviewer supplies a crafted Range value containing script-like characters and confirms that any error page encodes the value. A reflected range string is a small but real injection path.

The reviewer writes the measured response times and body sizes into a table. After the limits are applied, the same tests are repeated and the times drop. The scenario shows that a feature intended to improve efficiency can become a denial-of-service vector when the number of requested pieces is unbounded. Range support should be limited, authorized, and careful about caching and compression.

## Range Requests in Media, Downloads, and APIs

Video playback is the most visible use of range requests. A player fetches the beginning of a file to start playback and then requests later segments as needed. When the user seeks, the player requests a range near the chosen position. The server must support suffix ranges and respond with accurate Content-Range values. If the server ignores the Range header and returns the whole file, playback still works but bandwidth increases. If the server returns an incorrect range, playback fails or shows corrupted frames.

Download managers use ranges to resume after a broken connection. The client sends If-Range with the validator it saw and a Range for the remaining bytes. If the file changed, the server returns the full new representation and the manager restarts. This behavior protects users from assembling a file from two different versions, which could produce a corrupted executable.

APIs sometimes expose range-like pagination through query parameters rather than the Range header. That is a different mechanism, but the security lessons are similar. The server must validate the requested window, cap its size, and apply authorization before returning data. A client that requests an enormous page can cause the same kind of resource exhaustion as a multi-range request.

Attackers may use ranges to probe a file without downloading it all. Repeated small range requests can reveal file size through Content-Range and can map contents in ways that a single large request would make obvious in logs. Treat range access as access to the resource and log it accordingly. If a resource is sensitive, authorization must apply to every range, and caching of partial responses must be disabled or keyed by identity.

Testing should include four cases: a valid single range, a suffix range, an unsatisfiable range producing 416, and a multi-range request with more parts than the configured limit. Record the status, Content-Range, and body length. After configuration changes, rerun the same cases. This small suite catches most range-related defects.

## Multipart Ranges and Parser Risk

When a client asks for several ranges, a server may answer with a multipart/byteranges body. Each part carries its own Content-Type and Content-Range header, separated by a boundary string. The format is flexible but complex to parse. A client must locate boundaries, respect line endings, and handle parts of different lengths. A malformed boundary can cause one parser to extract different parts than another.

This complexity creates two risks. First, an attacker can craft a body with many tiny parts to force expensive parsing. Second, a proxy that inspects a multipart range response may disagree with the client about where a part ends. If the proxy applies content filtering to only some parts, a malicious part may pass through. Treat multipart parsing as a trust boundary and use a maintained parser with strict limits on part count and size.

Many servers choose to support only a single range per request. This is a reasonable security decision because it removes multipart complexity while still supporting the common use case of seeking in media. If multiple ranges are required, test with a crafted boundary and confirm that the client and server agree on the number and content of parts.

A final detail is status behavior. A successful range response uses 206, while an unsatisfiable range uses 416 with a Content-Range that describes the full size. A server that returns 200 for a valid range is not wrong, but it wastes bandwidth. A server that returns 206 with no Content-Range is broken. Both cases are easy to catch with a small curl test.

## Summary

Range requests let a client fetch part of a representation using the Range header. Servers respond with 206 Partial Content and Content-Range, or 416 when the range cannot be satisfied. Conditional ranges use If-Range to avoid mixing versions. Security risks include amplification through many ranges, repeated decompression, cache key errors, reflected input, and inconsistent authorization. Limit range counts, include Range in cache keys, authorize before processing, and test parsing consistency. The next note explains redirects, which tell clients to fetch a resource elsewhere.

## References

- [HTTP Semantics — Range Requests](https://www.rfc-editor.org/rfc/rfc9110#section-14) — R. Fielding et al., RFC 9110 section 14 — RFC Editor. Accessed 2026-11-26.
- [HTTP/1.1 Range support](https://www.rfc-editor.org/rfc/rfc9112) — RFC 9112 — RFC Editor. Accessed 2026-11-26.
- [MDN Web Docs: Range requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Range_requests) — Mozilla. Accessed 2026-11-26.
- [MDN Web Docs: 206 Partial Content](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/206) — Mozilla. Accessed 2026-11-26.
- [OWASP Denial of Service Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Denial_of_Service_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
- [Requests documentation](https://requests.readthedocs.io/en/latest/) — Kenneth Reitz and contributors. Accessed 2026-11-26.
