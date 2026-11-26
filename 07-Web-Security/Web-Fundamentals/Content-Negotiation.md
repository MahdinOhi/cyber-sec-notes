---
title: Content Negotiation
aliases:
  - HTTP Content Negotiation
  - Accept Headers
tags:
  - web-security
  - web-fundamentals
  - http
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Content Negotiation

> [!info]+ Key idea
>
> Content negotiation lets a client and server choose the best representation of a resource. The client sends Accept headers describing what it can handle, and the server selects a variant. If caches are not told which request headers affected the choice, they can serve the wrong variant to another user, which is both a correctness and a security problem.

## What Content Negotiation Is

A resource can have several representations. An article may exist as HTML, JSON, and PDF. A page may be available in English and French. A file may be stored uncompressed, gzip compressed, or Brotli compressed. Content negotiation is the process of selecting one representation for a particular request. The mechanism is defined in RFC 9110. See [[HTTP-Headers]].

> [!note]+ Representation versus resource
>
> The resource is the abstract thing identified by a URL. A representation is one concrete form of it. Negotiation chooses among representations; the resource identity does not change.

## Three Approaches

1. Server-driven negotiation uses request headers. The server examines `Accept`, `Accept-Language`, and `Accept-Encoding`, then chooses a variant. This is the most common approach on the Web.
2. Agent-driven negotiation sends a list of variants to the client and lets the client choose, sometimes using a 300 Multiple Choices response. This is rare.
3. Transparent negotiation uses an intermediary that rewrites requests on behalf of the client. This is uncommon and complex.

## The Accept Headers

### Accept

`Accept` lists media types the client can process, with optional quality values. A quality value, or q-value, ranges from 0 to 1 and expresses preference. A value of 0 means unacceptable.

```http
Accept: text/html, application/json;q=0.9, */*;q=0.1
```

This illustrative header prefers HTML, accepts JSON slightly less, and accepts anything else only as a last resort. See [[MIME-Types-and-Character-Encoding]].

### Accept-Encoding

`Accept-Encoding` lists compression algorithms the client supports, such as gzip, deflate, and br for Brotli. The server responds with `Content-Encoding` naming the algorithm it used. See [[HTTP-Compression]].

### Accept-Language

`Accept-Language` lists preferred natural languages, such as `en-GB, en;q=0.8, fr;q=0.5`. The server may respond with `Content-Language` naming the language used.

### Vary

`Vary` is a response header that lists request headers which can change the response. A response that varies by compression must send `Vary: Accept-Encoding`. A response that varies by language must include `Accept-Language`. A shared cache uses `Vary` as part of its cache key. See [[HTTP-Caching-and-Conditional-Requests]].

```mermaid
flowchart TD
    C["Client sends Accept headers"] --> S["Server selects a representation"]
    S --> R["Response includes Content-Type and Vary"]
    R --> P{"Does Vary list the deciding headers?"}
    P -->|Yes| K["Cache stores variants separately"]
    P -->|No| X["Cache may serve the wrong variant"]
```

The diagram shows why `Vary` matters. When the server chooses a variant based on a request header but does not declare it, the cache cannot distinguish variants.

## Selection Process

A server typically follows these steps:

1. Parse the `Accept` header into media ranges with quality values.
2. List available representations of the resource.
3. Match each representation against the accepted ranges.
4. Choose the representation with the highest quality score.
5. If none is acceptable, return 406 Not Acceptable.
6. Send `Content-Type`, `Content-Language`, and `Content-Encoding` describing the choice.
7. Send `Vary` listing the deciding request headers.

> [!important]+ Vary is part of security
>
> A missing `Vary` on a personalized or localized response can cause one user's content to be served to another. It is not merely a performance header.

## Security Analysis

Content negotiation creates subtle risks because the response depends on client-supplied headers.

Threats and root causes:

- Cache leaks through missing Vary. If a response differs by `Accept-Language`, `Accept-Encoding`, or a custom header but the cache key ignores it, users receive the wrong variant. For personalized data this becomes disclosure.
- Content type confusion. If a server chooses a representation based on `Accept` but sets the wrong `Content-Type`, a browser may render data in an unexpected context. Combined with disabled sniffing protections, this can lead to script execution.
- Compression side channels. Attacks such as BREACH exploit compression combined with reflected secrets in responses. Content negotiation that enables compression on responses containing sensitive data increases this risk. See [[HTTP-Compression]].
- Language-based reflection. If a localization layer reflects an unrecognized language tag into a page without encoding, it can produce cross-site scripting.
- User-Agent based differences. Serving different content to different clients can hide security defenses from testers or deliver weaker pages to older browsers. Security controls should not depend on the User-Agent string.
- 406 error handling. A generic 406 page that echoes the Accept header without encoding can reflect attacker input.
- Over-permissive wildcards. A server that honors `*/*` too broadly may serve a format the client cannot safely handle.

Prerequisites for cache leaks include a shared cache and a response that varies. For compression side channels, the attacker needs a way to cause the victim's browser to send crafted requests and observe sizes.

Impact includes disclosure of localized or personalized content, script execution, and leakage of secrets through compression behavior.

Detection includes comparing responses with different Accept headers, checking that Vary covers all deciding headers, and auditing responses that contain secrets and compression.

Prevention and mitigation:

- Send correct `Vary` headers for every deciding request header.
- Set explicit `Content-Type` values and `X-Content-Type-Options: nosniff`.
- Encode any request header value reflected into a response.
- Avoid placing secrets in responses that are compressed with attacker-influenced input.
- Do not base security decisions on User-Agent or Accept-Language alone.
- Use `no-store` for personalized responses instead of relying on negotiation rules.
- Test all supported variants with curl and automated checks.

> [!warning]+ Negotiation is client-controlled input
>
> Accept headers come from the client. Treat them as untrusted values, especially when they appear in logs, error messages, or generated content.

Limitations include inconsistent browser headers and intermediary rewriting. Some proxies modify `Accept-Encoding`, so the origin may see a different value than the client sent. This strengthens the case for correct `Vary` handling.

## Practical Examples

These examples use localhost and read-only requests.

### Example 1: Requesting different representations

```bash
curl -s -H "Accept: application/json" http://127.0.0.1:8000/article
printf '\n'
curl -s -H "Accept: text/html" http://127.0.0.1:8000/article
```

Purpose: the two requests ask for different media types. A negotiating server returns JSON for the first and HTML for the second.

Prerequisites: curl and a local server that implements negotiation.

Expected output is illustrative: a JSON object and an HTML snippet.

Security implications: both variants need the same authorization and output encoding. Do not assume the JSON path is safe because the HTML path is checked.

Verification: add `-i` and confirm that `Content-Type` and `Vary` are correct for each response.

### Example 2: Inspecting Vary with requests

```python
import requests

headers_sets = [
    {"Accept-Encoding": "gzip"},
    {"Accept-Encoding": "br"},
    {"Accept-Language": "fr"},
]
for headers in headers_sets:
    r = requests.get("http://127.0.0.1:8000/article", headers=headers, timeout=5)
    print(headers, "->", r.headers.get("Vary", "not set"), r.headers.get("Content-Type"))
```

Purpose: the script sends requests with different negotiation headers and prints `Vary` and `Content-Type`. It checks whether the server declares what affected the response.

Prerequisites: Python 3.11, requests, and a local server.

Expected output is illustrative: `Vary: Accept-Encoding, Accept-Language` for a well-configured server.

Security implications: a missing `Vary` value means caches can mix variants. Add it wherever the response changes.

Common errors: an empty response means the route is missing. Check the server logs.

Verification: place a cache in front and confirm that each variant is stored separately.

### Example 3: Setting negotiation headers in curl

```bash
curl -s -o /dev/null -w '%{content_type}\n' \
  -H 'Accept: application/xml;q=0.9, text/html;q=0.5' \
  http://127.0.0.1:8000/article
```

Purpose: the `%{content_type}` format string prints the response content type. The weighted Accept header prefers XML but allows HTML.

Prerequisites: curl and a local server.

Expected output is illustrative: `application/xml` for a server that supports it.

Security implications: XML processing can introduce parser risks such as external entities if the server later parses the request. Validate and configure parsers safely. See the parser notes in the Common Vulnerabilities chapter.

Verification: remove the XML option and confirm the server falls back to HTML.

## Advanced Topics

Quality values combine across multiple headers in a defined order. `Accept` chooses media type, `Accept-Language` chooses language, and `Accept-Encoding` chooses compression. A server may multiply scores or apply priorities. Complexity here can produce surprising results, so simple deterministic rules are easier to secure and test.

Content negotiation interacts with Cross-Origin Resource Sharing (CORS). A cross-site request that uses custom Accept values may trigger a preflight. The `Access-Control-Allow-Headers` response must list them if the client needs to send them. See [[CORS-Overview]].

Content negotiation also matters for APIs. A single endpoint may return HTML for a browser and JSON for a script, based on `Accept`. Security checks must apply to both. Attackers sometimes change Accept to reach a less-tested code path.

Trade-offs include caching efficiency. More variants reduce cache hits. Teams often simplify by using separate URLs for distinct formats, such as `/api/article.json`, which makes caching and security review clearer.

## Common Misconceptions

- Misconception: Accept headers are authoritative statements of client identity. Correction: they are preferences and can be forged.
- Misconception: Vary is only for compression. Correction: it must list every request header that changes the response.
- Misconception: content negotiation changes the resource. Correction: it changes the representation.
- Misconception: a 406 response is harmless. Correction: it can reflect input and should be encoded like any other response.

## Worked Scenario: Auditing a Localized API Behind a Cache

A lab application serves an article in English and French based on `Accept-Language`. It also supports gzip and Brotli compression based on `Accept-Encoding`. A shared cache sits in front of the application. A reviewer audits the setup with a series of controlled requests.

The first request asks for English with gzip. The response body is in English, `Content-Encoding: gzip`, and `Vary: Accept-Language, Accept-Encoding`. The reviewer repeats with French and Brotli. The body and encoding both change. Because Vary lists both headers, the cache is expected to store four separate variants.

The reviewer then makes a deliberate mistake in a staging copy by removing `Accept-Language` from Vary. Requests for English and French now hit the same cache key. A second user receives the first user's language. This demonstrates that a missing Vary value is a correctness bug that can become a disclosure bug when content is personalized rather than merely localized.

The next test examines the Accept header. The API also supports JSON and HTML versions of the article. The reviewer confirms that both versions enforce the same authorization. A previous issue had left the JSON path without a check because only the HTML path was tested. The team adds a test that requests every supported media type for a protected resource.

The reviewer then checks compression safety. The JSON response contains a CSRF token and also reflects an attacker-controlled search term. Because the response is compressed and contains both a secret and attacker input, a compression side channel is possible. The team disables compression on that endpoint and adds randomness to responses where compression must remain.

Finally, the reviewer checks error behavior by sending an unsupported media type in Accept. The server returns 406. The error page echoes the Accept value, so the reviewer confirms it is HTML-encoded. Every finding is recorded with the exact request headers and the observed Vary value. This scenario shows that negotiation inputs are client-controlled data and that caches amplify any mistake in describing them.

## Alternatives and Design Trade-offs

Server-driven negotiation keeps logic on the server but makes behavior depend on headers the client controls. Because caches must track those headers with Vary, a complex negotiation policy can fragment the cache into many variants and reduce performance. Teams sometimes simplify by using separate URLs for each representation. A path such as `/article.json` makes caching explicit and security review straightforward, because the format is part of the identity of the resource.

Transparent negotiation moves selection to an intermediary that rewrites requests. This can help old clients but hides the true request from both client and server. It complicates debugging and can introduce header differences that lead to injection or cache errors. It is rarely used on the modern Web.

Agent-driven negotiation sends the client a list of choices and lets it pick. The 300 Multiple Choices status supports this, but browsers do not present a useful interface, so the approach is mostly theoretical for general websites. It appears in some API contexts where the client is a program that can parse the list.

Quality values are expressive but easy to misuse. A server that multiplies scores across several headers may produce an unexpected winner. Simple deterministic rules are easier to test and to secure. When a wrong variant could expose data, prefer an explicit URL or an explicit API parameter over implicit header interpretation.

From a security perspective, the most important habit is to treat every negotiation header as input. Log it carefully, encode it when reflecting it, include it in cache decisions, and apply the same authorization and output encoding to every variant. A team that tests only the default representation will miss flaws in alternates. A scanner that sends only one Accept value will not discover them either. Include negotiation variations in the test matrix so each supported format is checked for authorization, encoding, and headers.

## Negotiation in APIs and Content Type Security

APIs often use the Accept header to select between JSON, XML, and other formats. Each parser carries its own risk. An XML representation may invoke a parser that supports external entities if it is not configured safely. A YAML representation may reconstruct objects if a permissive loader is used. A JSON representation is usually safest, but a client that sends a crafted Content-Type can sometimes influence how the server parses the body. Treat the selected format as part of the attack surface.

A server should not choose a parser solely from a client header. Define a fixed set of supported formats and map them to reviewed handlers. Validate the body against a schema after parsing. Return 415 for unsupported types and 422 for content that fails validation. These codes tell the client exactly what went wrong without exposing internal detail.

On the response side, set the declared Content-Type to match the chosen representation and add nosniff. A mismatch between negotiation choice and declared type is a common source of browser confusion. Include the Accept header in Vary when the response is cached, otherwise users receive the wrong format. These few rules make negotiation predictable and secure.

## Summary

Content negotiation selects a representation using client-supplied Accept headers. Server-driven negotiation is the common form, with media type, language, and encoding preferences expressed as quality values. The Vary response header is essential because caches use it to separate variants. Missing Vary, wrong content types, compression side channels, and reflected headers are the main risks. Set Vary correctly, encode reflected values, and apply the same security checks to every variant. The next note explains persistent connections, which let many requests share one transport connection.

## References

- [HTTP Semantics — Content Negotiation](https://www.rfc-editor.org/rfc/rfc9110#section-12) — R. Fielding et al., RFC 9110 section 12 — RFC Editor. Accessed 2026-11-26.
- [HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111) — R. Fielding et al., RFC 9111 — RFC Editor. Accessed 2026-11-26.
- [BREACH attack](https://breachattack.com/) — Yoel Gluck, Neal Hebert, and John Kelsey. Accessed 2026-11-26.
- [MDN Web Docs: Accept](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Accept) — Mozilla. Accessed 2026-11-26.
- [MDN Web Docs: Vary](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Vary) — Mozilla. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
- [Requests documentation](https://requests.readthedocs.io/en/latest/) — Kenneth Reitz and contributors. Accessed 2026-11-26.
