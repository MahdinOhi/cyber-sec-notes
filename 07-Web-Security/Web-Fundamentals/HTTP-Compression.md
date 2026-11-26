---
title: HTTP Compression
aliases:
  - HTTP Content Encoding
  - Gzip and Brotli
tags:
  - web-security
  - web-fundamentals
  - http
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HTTP Compression

> [!info]+ Key idea
>
> HTTP compression reduces response size by applying an encoding such as gzip or Brotli to the body. The client advertises support with Accept-Encoding and the server names the chosen algorithm with Content-Encoding. Compression saves bandwidth but creates side channels, decompression denial-of-service risk, and cache errors when Vary is missing.

## What HTTP Compression Is

HTTP compression applies a compression algorithm to a response body before transmission. The client decompresses it after receipt. Compression is negotiated with the `Accept-Encoding` request header and reported with the `Content-Encoding` response header. See [[Content-Negotiation]] and [[HTTP-Headers]].

> [!note]+ Content-Encoding versus Transfer-Encoding
>
> `Content-Encoding` is an end-to-end transformation of the representation. The final recipient must decode it. `Transfer-Encoding` describes hop-by-hop framing, such as chunked encoding. Confusing the two leads to incorrect processing. See [[Chunked-Transfer-Encoding]].

## Common Algorithms

| Encoding | Description | Typical use |
|---|---|---|
| gzip | DEFLATE algorithm with a gzip wrapper | Widely supported general compression |
| deflate | Raw DEFLATE format | Less common due to historical ambiguity |
| br | Brotli | High compression ratio, common in modern browsers |
| zstd | Zstandard | Fast compression, growing support |
| identity | No transformation | Explicitly states no compression |

The `Accept-Encoding` header may include quality values to express preference, for example `gzip, br;q=1.0, *;q=0.1`. The server selects one and sends `Content-Encoding: br` or another value.

## How Negotiation Works

```mermaid
flowchart TD
    C["Client sends Accept-Encoding"] --> S["Server picks an algorithm"]
    S --> R["Server compresses body"]
    R --> H["Response includes Content-Encoding and Vary"]
    H --> P["Cache stores variant by Vary key"]
    P --> D["Client decompresses body"]
```

The diagram shows that `Vary: Accept-Encoding` is essential. Without it, a cache may store a gzip response and serve it to a client that only understands Brotli, or the reverse. See [[HTTP-Caching-and-Conditional-Requests]].

## Security Analysis

Compression changes both performance and security behavior.

Threats and root causes:

- Compression side channels. When a response contains a secret and attacker-controlled text, compression can leak the secret through response size. The CRIME attack targeted TLS compression, and BREACH targeted HTTP compression combined with reflected input. An attacker who can cause many requests and observe sizes can guess secret characters one at a time.
- Decompression bombs. A small compressed body can expand to a huge size, exhausting memory or disk. Servers that accept compressed request bodies are vulnerable if they decompress without limits.
- Compression ratio attacks. Even without an extreme bomb, a high ratio can consume CPU. Attackers send many small compressed payloads that expand moderately.
- Cache errors. A missing or wrong `Vary: Accept-Encoding` header lets a cache serve the wrong encoding to a client.
- Content type confusion. A compressed response with a wrong `Content-Type` or missing `nosniff` may be interpreted incorrectly by the browser after decompression. See [[MIME-Types-and-Character-Encoding]].
- Double compression. Applying compression twice wastes CPU and can break client decoding. It also complicates size-based security checks.
- Range request problems. Byte ranges apply to the compressed representation. A client that expects ranges over the uncompressed data will get incorrect results. See [[Range-Requests]].
- Request body compression. Some clients compress request bodies. Servers must limit decompressed size and validate content after decompression.

Prerequisites for side channels include a reflected secret in a compressed response and a way to observe response sizes. Decompression attacks need a crafted compressed payload.

Impact includes secret disclosure, outages, and incorrect content delivery.

Detection includes monitoring decompression ratios, response sizes, CPU use during decompression, and cache variant correctness.

Prevention and mitigation:

- Do not place secrets in responses that also contain attacker-controlled input and are compressed. This is the core BREACH defense.
- Use per-request or per-session randomness in compressed responses so repeated guesses do not produce stable sizes.
- Disable compression for sensitive endpoints where practical.
- Enforce strict limits on decompressed size for any compressed data you accept.
- Send `Vary: Accept-Encoding` on every compressed response.
- Set correct `Content-Type` and `X-Content-Type-Options: nosniff`.
- Avoid double compression.
- Patch compression libraries, because they can contain memory-safety bugs.

> [!warning]+ Compression plus secrets plus attacker input is dangerous
>
> If a response compresses a CSRF token and also reflects attacker text, the response length becomes an oracle. Separate secrets from compressed attacker-controlled content.

Limitations include compatibility. Some intermediaries modify `Accept-Encoding`, so the origin may compress differently from what the client expects. Correct `Vary` handling covers this.

## Practical Examples

These examples use localhost.

### Example 1: Requesting compressed responses with curl

```bash
curl -s -D - -o /dev/null -H "Accept-Encoding: gzip, br" \
  http://127.0.0.1:8000/
```

Purpose: the `-D -` flag prints response headers to standard output. The Accept-Encoding header offers gzip and Brotli. The output shows whether the server chose one.

Prerequisites: curl and a local server with compression enabled.

Expected output is illustrative: `Content-Encoding: gzip`, `Vary: Accept-Encoding`, and a `Content-Length` smaller than the uncompressed page.

Security implications: confirm `Vary` is present. Without it, caches can mix encodings.

Common errors: no `Content-Encoding` means the server did not compress. Check its configuration.

Verification: request with `Accept-Encoding: identity` and compare the content length.

### Example 2: Decompressing in Python requests

```python
import requests

r = requests.get(
    "http://127.0.0.1:8000/",
    headers={"Accept-Encoding": "gzip, deflate, br"},
    timeout=5,
)
print("Encoding:", r.headers.get("Content-Encoding", "none"))
print("Vary:", r.headers.get("Vary", "not set"))
print("Body bytes after decode:", len(r.content))
```

Purpose: requests automatically decompresses recognized encodings and sets `r.content` to the decoded bytes. It also removes the `Content-Encoding` header field from the processed response object in some versions, so the script prints raw headers via `r.headers`.

Prerequisites: Python 3.11, requests, and a local compressed server.

Expected output is illustrative: `Encoding: gzip`, `Vary: Accept-Encoding`, and a decoded length.

Security implications: automatic decompression hides the wire size. Use a low-level client when studying compression side channels.

Common errors: an unrecognized encoding is returned as raw bytes. Check the server response.

Verification: compare `len(r.content)` with the `Content-Length` header value.

### Example 3: Enforcing a decompression limit

```python
import gzip

MAX_OUTPUT = 1_000_000

def safe_gunzip(data: bytes) -> bytes:
    decompressor = gzip.decompress
    output = decompressor(data)
    if len(output) > MAX_OUTPUT:
        raise ValueError("decompressed data too large")
    return output
```

Purpose: this function decompresses data and rejects output above a fixed limit. Real streaming decompressors should enforce the limit while decompressing, not afterward, to avoid allocating huge memory first.

Prerequisites: Python 3.11 standard library.

Expected output is illustrative: a small payload returns bytes; a bomb raises a ValueError.

Security implications: post-decompression checks are too late for memory safety. Use a streaming API with a byte cap for untrusted data.

Common errors: catching the error without logging loses detection signal.

Verification: create a small compressed file with repetitive data and confirm the limit works.

## Advanced Topics

Brotli and Zstandard offer better ratios or speeds than gzip. They also have different decoder complexities, so support should be chosen deliberately. More algorithms mean more code paths to test.

Header compression in HTTP/2 and HTTP/3 is separate from body compression. HPACK and QPACK compress header fields, not the body. A response can use both body compression and header compression at the same time. Security review must cover both. See [[HTTP-2]] and [[HTTP-3]].

Compression interacts with caching in another way. A cache key that includes `Accept-Encoding` stores separate variants. If a server varies by other headers too, `Vary` must list all of them. See [[Content-Negotiation]].

Trade-offs include CPU cost and latency. Higher compression ratios require more processing. Servers often compress only responses above a minimum size and skip already-compressed formats such as JPEG and MP4.

## Common Misconceptions

- Misconception: gzip encrypts data. Correction: compression is reversible by anyone and provides no confidentiality.
- Misconception: Content-Encoding and Transfer-Encoding are the same. Correction: one transforms the representation, the other frames the message.
- Misconception: compression always improves performance. Correction: it can waste CPU on small or incompressible data.
- Misconception: Vary is optional for compressed responses. Correction: it is required for correct caching.

## Worked Scenario: Evaluating Compression on a Sensitive Endpoint

A team considers enabling Brotli compression on an API that returns account data. Before enabling it, they run a structured evaluation.

The first question is what the response contains. The account response includes a CSRF token and a search term drawn from a query parameter. Because the token is a secret and the search term is attacker-controlled, the response has the exact shape needed for a compression side channel. The team decides not to compress this endpoint and documents the reason. Compression remains enabled for static assets and public pages where no secret is present.

The second question is whether random separators can break the oracle. For an endpoint that must remain compressed and also reflect input, the team adds a random value to each response. This changes the compressed size in a way the attacker cannot predict, so size comparisons yield no reliable information. They confirm with repeated requests that sizes vary even when the input is identical.

The third question is input compression. A file upload feature accepts gzip-compressed request bodies. The team tests a small compressed payload that expands to a very large output. The server rejects it based on a decompressed size limit applied during streaming, not after buffering. The engineer confirms that memory use stays flat during the test.

The fourth question is cache correctness. The team compares responses with gzip and Brotli and checks that `Vary: Accept-Encoding` is present. They place a cache in the lab path and confirm that each encoding is stored separately. Without this check, a client that supports only gzip could receive a Brotli body.

The fifth question is content type. A compressed text response is served without nosniff. The team adds the header and confirms that a crafted text file containing HTML is displayed as text rather than rendered.

The sixth question is CPU cost. The team measures response time for small, medium, and large bodies and sets a minimum compression threshold so tiny responses are not compressed. Already-compressed formats such as JPEG are excluded from compression because recompressing them wastes CPU with little benefit.

The final output of the exercise is a compression policy that names enabled algorithms, excluded endpoints, size limits, and cache rules. Each rule has a corresponding test. When the team later upgrades the compression library, the tests are rerun. The scenario shows that compression is a security decision because it changes both what observers can infer and how much work the server performs.

## Compression in the Browser and at the Edge

Browsers advertise compression in every request, usually with a long Accept-Encoding value. They decompress responses before JavaScript sees the body, so a script works with decoded text. This means a compressed response looks identical to an uncompressed one at the application level. Security analysis that relies only on the browser view will miss compression-specific behavior, including side channels and decoder errors.

At the edge, a CDN or reverse proxy may compress responses on behalf of the origin. It may also decompress and recompress when modifying a body. Each transformation is a chance to introduce a mismatch. If the edge compresses a response but the origin declared a different Content-Encoding, the client may fail to decode. If the edge adds compression to a response that already contains compressed binary data, the result wastes CPU. If the edge ignores Vary, caches mix encodings.

Compression also interacts with range requests. Byte ranges apply to the transmitted representation. If a server compresses a file and then serves a range of the compressed bytes, the client cannot decode a partial compressed stream. Clients that need ranges over a large file generally expect the file to be stored uncompressed or served with precomputed ranges. A reviewer should test a range request on a compressed resource and confirm the result is usable.

From a defensive standpoint, the most effective rule is to avoid compressing responses that contain both secrets and attacker-controlled input. If compression must be used on such a response, add unpredictable separators so an attacker cannot compare sizes reliably. Enforce decompression limits for any data accepted from a client. Use current compression libraries and patch them, because decoders process untrusted input and have a history of memory-safety bugs.

Finally, record which encodings a service supports and test each one. A security header added only in the gzip path will be absent for Brotli users. A cache rule that works for gzip may fail for another encoding. A small matrix of encodings, endpoints, and observed headers catches these gaps before users do.

## Compression Algorithms and Implementation Risk

Gzip uses the DEFLATE algorithm with a wrapper and is supported almost everywhere. Deflate in its raw form had historical ambiguity about the wrapper, so some implementations disagree. Brotli offers better ratios for text and is supported by modern browsers. Zstandard is fast and increasingly available. Each algorithm has a different decoder implementation, and decoders process untrusted input. Memory-safety bugs in decoders have led to security advisories, so library choice and patching matter.

A compressed body can be crafted to expand far beyond its transmitted size. This is a compression bomb. Servers that accept compressed request bodies must limit the decompressed size while decoding, not after. A post-decompression check is too late because the large output has already been allocated. Streaming decoders with byte caps are the correct tool.

Compression ratios also create side channels. If a response contains a secret and attacker-controlled text, the compressed length depends on how similar the attacker's guess is to the secret. This is the basis of BREACH. The defense is to avoid that combination, add randomness, or disable compression on the affected endpoint.

For verification, record the encoding offered, the encoding chosen, the Content-Length, and the decoded length. Test each supported algorithm and confirm Vary lists Accept-Encoding. A compressed response with a missing Vary header is a cache defect even if it renders correctly today.

## Summary

HTTP compression negotiates an encoding such as gzip or Brotli through Accept-Encoding and reports it with Content-Encoding. It reduces bandwidth but adds compression side channels, decompression bombs, cache variant errors, and content type risks. Separate secrets from compressed attacker-controlled input, enforce decompression limits, send Vary, and test all supported encodings. The next note explains caching and conditional requests, which determine when responses can be reused.

## References

- [HTTP Semantics — Content Codings](https://www.rfc-editor.org/rfc/rfc9110#section-8.4.1) — RFC 9110 section 8.4.1 — RFC Editor. Accessed 2026-11-26.
- [GZIP file format specification](https://www.rfc-editor.org/rfc/rfc1952) — P. Deutsch, RFC 1952 — RFC Editor. Accessed 2026-11-26.
- [Brotli Compressed Data Format](https://www.rfc-editor.org/rfc/rfc7932) — J. Alakuijala and Z. Szabadka, RFC 7932 — RFC Editor. Accessed 2026-11-26.
- [BREACH attack](https://breachattack.com/) — Yoel Gluck, Neal Hebert, and John Kelsey. Accessed 2026-11-26.
- [CRIME attack details](https://www.iacr.org/cryptodb/data/paper.php?pubkey=18607) — Juliano Rizzo and Thai Duong. Accessed 2026-11-26.
- [MDN Web Docs: Accept-Encoding](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Accept-Encoding) — Mozilla. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
