---
title: MIME Types and Character Encoding
aliases:
  - MIME Types
  - Character Encoding in HTTP
tags:
  - web-security
  - web-fundamentals
  - http
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# MIME Types and Character Encoding

> [!info]+ Key idea
>
> A MIME type tells a browser what kind of data a response body contains, and a character encoding tells it how to turn bytes into text. When either is wrong or guessed differently by two components, text can be interpreted as code. That is the root of content-sniffing and charset-based cross-site scripting attacks.

## What MIME Types Are

A Multipurpose Internet Mail Extensions (MIME) type is a label that describes the kind of data in a message. Although the name comes from email, MIME types are used widely on the Web. A type has a top-level type and a subtype, separated by a slash, such as `text/html`, `application/json`, or `image/png`. Optional parameters follow, such as `charset=utf-8` or `boundary=...`. See [[HTTP-Headers]] and [[Content-Negotiation]].

```http
Content-Type: text/html; charset=utf-8
Content-Type: application/json
Content-Type: multipart/form-data; boundary=LabBoundary123
```

These illustrative headers show three common content types.

> [!note]+ Top-level types
>
> Common top-level types include `text`, `image`, `audio`, `video`, `application`, and `multipart`. The subtype names the specific format. A structured syntax suffix such as `+json` indicates a format based on JSON, as in `application/problem+json`.

## What Character Encoding Is

A character encoding is a rule for converting bytes into characters. ASCII maps bytes 0 through 127 to Latin letters, digits, and basic symbols. UTF-8 is a variable-length encoding that can represent all Unicode characters and is the dominant encoding on the Web. ISO-8859-1 is a single-byte encoding used in older systems.

The `charset` parameter on `Content-Type` declares the encoding of a text body. HTML documents may also declare an encoding inside a meta tag. HTTP headers take precedence over in-document declarations in most browsers.

```mermaid
flowchart TD
    A["Server sends bytes"] --> B["Content-Type declares MIME type"]
    B --> C{"Text type?"}
    C -->|Yes| D["Charset parameter maps bytes to characters"]
    C -->|No| E["Browser handles binary format"]
    D --> F["Browser renders text or parses markup"]
    B --> G{"nosniff present?"}
    G -->|Yes| H["Browser obeys declared type"]
    G -->|No| I["Browser may guess a different type"]
```

The diagram shows that a missing `nosniff` header may let a browser guess a type that differs from the declaration. That is content sniffing.

## Where Types Are Declared

- The `Content-Type` response header declares the media type of the body.
- The `Accept` request header lists media types the client prefers.
- The `Content-Disposition` header can suggest a filename and whether content is inline or an attachment.
- The `Content-Encoding` header describes compression, not media type. See [[HTTP-Compression]].
- The `Content-Type` header on a multipart part describes that part.

## Security Analysis

MIME and encoding handling is a frequent source of browser-side vulnerabilities.

Threats and root causes:

- Content sniffing cross-site scripting. A response declared as `text/plain` but sniffed as HTML can execute script. The `X-Content-Type-Options: nosniff` header blocks this.
- Charset mismatch. A page interpreted as a different charset than intended can turn harmless byte sequences into script characters. Historical UTF-7 attacks exploited pages whose encoding was inferred incorrectly.
- Double encoding. A value decoded twice at different layers can bypass filters that decoded it once. For example, `%253C` may become `%3C` and then `<` after a second decode.
- Overlong UTF-8 sequences. Invalid encodings of a character can bypass naive filters while a decoder normalizes them to meaningful characters.
- Unicode normalization. Visually similar characters, called homoglyphs, can confuse users and filters in domain names and identifiers.
- Upload MIME confusion. If a server trusts a client-supplied `Content-Type` for an uploaded file, an attacker can upload a script with a harmless declared type. Validate content by inspecting bytes, not only headers. See the file upload notes in the Common Vulnerabilities chapter.
- Multipart boundary confusion. A crafted boundary string in multipart form data can confuse parsers. Different parsers may extract different field values.
- Filename injection. A filename placed into Content-Disposition without removing newlines or quotes can produce header injection.
- Polyglot files. A file that is valid in two formats, such as both an image and HTML, can be interpreted differently by different components.

Prerequisites for sniffing attacks include a response with attacker-controlled content and a missing `nosniff`. Charset attacks need a way to influence encoding detection.

Impact includes script execution, filter bypass, and unauthorized file execution.

Detection includes inspecting Content-Type headers across all responses, checking for `nosniff`, testing uploads with mismatched declared types, and fuzzing multipart boundaries.

Prevention and mitigation:

- Set accurate `Content-Type` values and always include `X-Content-Type-Options: nosniff` for text responses.
- Declare `charset=utf-8` explicitly for text bodies.
- Decode input once, in one known location, and validate after decoding.
- Reject invalid or overlong UTF-8 sequences.
- Do not trust client-supplied MIME types for uploads. Inspect content and store files outside the web root with safe names.
- Sanitize filenames and quote parameters correctly.
- Use a maintained multipart parser and enforce field and part limits.
- Avoid reflecting raw bytes into HTML without encoding for the destination context.

> [!warning]+ A declared type is a claim, not proof
>
> A client can send any Content-Type it wants. Inspect actual content when the type affects a security decision.

Limitations include legacy browsers that sniff despite headers and applications that must accept a wide range of file types. Defense in depth is needed.

## Practical Examples

These examples use localhost.

### Example 1: Inspecting content types with curl

```bash
curl -s -D - -o /dev/null http://127.0.0.1:8000/page
```

Purpose: the `-D -` flag prints response headers. Check that Content-Type includes a charset and that `X-Content-Type-Options` is present.

Prerequisites: curl and a local server.

Expected output is illustrative: `Content-Type: text/html; charset=utf-8` and `X-Content-Type-Options: nosniff`.

Security implications: a missing charset or nosniff header increases ambiguity and browser guessing.

Verification: request a JSON endpoint and confirm `application/json` with nosniff.

### Example 2: Handling encoding in Python requests

```python
import requests

r = requests.get("http://127.0.0.1:8000/page", timeout=5)
print("Declared encoding:", r.encoding)
print("Apparent encoding:", r.apparent_encoding)
print("First text:", r.text[:60])
```

Purpose: `r.encoding` comes from headers, while `r.apparent_encoding` is a library guess based on bytes. Differences between them reveal potential encoding confusion.

Prerequisites: Python 3.11, requests, and a local server.

Expected output is illustrative: `Declared encoding: utf-8` and an apparent encoding of utf-8.

Security implications: relying on guesses creates inconsistency. Declare encoding explicitly and set `r.encoding` when you know the correct value.

Common errors: a wrong declared encoding produces garbled text. Set it explicitly in that case.

Verification: serve a Latin-1 page with a utf-8 declaration and observe the mismatch.

### Example 3: Safe filename handling

```python
import os
import re

def safe_filename(name: str) -> str:
    base = os.path.basename(name)
    base = re.sub(r"[^A-Za-z0-9._-]", "_", base)
    return base[:100] or "upload.bin"
```

Purpose: `basename` removes path components, the regular expression keeps only safe characters, and the length is capped. This prevents traversal and header injection through filenames.

Prerequisites: Python 3.11 standard library.

Expected output is illustrative: `../../evil.html` becomes `evil.html`.

Security implications: also generate a new random storage name to avoid collisions and overwriting existing files.

Verification: test dot-dot sequences, absolute paths, and long names.

## Advanced Topics

Multipart form data uses a boundary string to separate parts. A parser must find the boundary exactly. If the parser is lenient about extra whitespace or line endings, two parsers may extract different values. This is a form of parser differential and can bypass validation. Use a maintained parser and set strict limits on part count and size.

MIME sniffing algorithms in browsers examine the first bytes of a response. A file beginning with HTML tags may be treated as HTML even if declared otherwise. The nosniff header disables this behavior for scriptable types. See [[Browser-Architecture]] for the browser side.

Unicode normalization forms, abbreviated NFC and NFD, define canonical ways to represent equivalent characters. Identifiers that look the same but have different byte representations can bypass string comparisons. Normalize before comparison and display carefully.

Trade-offs include compatibility with old clients and diverse file formats. Strict validation may reject legitimate files. Use allowlists of expected types and inspect content rather than trying to accept everything.

## Common Misconceptions

- Misconception: MIME types are enforced by browsers. Correction: browsers use them as hints and may sniff unless nosniff is set.
- Misconception: UTF-8 is the same as Unicode. Correction: UTF-8 is an encoding of the Unicode character set.
- Misconception: a filename with a .png extension is a PNG file. Correction: the extension is a claim. Inspect the bytes.
- Misconception: Content-Encoding describes the file format. Correction: it describes compression. Content-Type describes the format.

## Worked Scenario: Auditing an Upload and Download Path

A lab application lets users upload a profile image and download it later. A reviewer tests the handling of types and encodings at each boundary.

The first test is upload. The reviewer submits a text file with a `.png` extension and a `Content-Type` of `image/png`. The application accepts it based only on the declared type. Later, when the file is served with `Content-Type: text/html`, the browser can render its contents as a page. The team changes validation to inspect the file signature, generate a new random storage name, store files outside the web root, and serve them with a fixed type based on the verified format.

The second test is content disposition. A filename containing a double quote and a newline is submitted. The server places it directly into a Content-Disposition header. The reviewer observes that the value can break out of the quoted string. The team sanitizes the filename to a safe character set and controls the quoting.

The third test is encoding declaration. A page is served as `text/html` without a charset parameter. The reviewer sends bytes that can be interpreted as different characters under different encodings. The browser guesses, producing inconsistent rendering and a potential script path in older configurations. The team declares `charset=utf-8` explicitly and also sets an HTTP header rather than relying only on a meta tag.

The fourth test is decoding. A parameter value is double-encoded. The proxy decodes it once and the application decodes it again, so a filter that saw the first form misses the final characters. The team changes the design so decoding happens once at a known boundary and validation runs on the decoded result.

The fifth test is multipart parsing. A crafted boundary string causes two parsers in the chain to extract different field values. The reviewer uses a maintained parser and enforces limits on part count and size. A difference between proxy and application parsing is treated as a defect even if both behave legally.

The sixth test is response headers. Every text response should include nosniff. The reviewer checks error pages and redirects as well as normal pages. Missing headers on paths handled by error code are added centrally.

The reviewer records the exact bytes submitted and the resulting headers. The scenario shows that type and encoding decisions are security decisions whenever they determine whether data becomes code or whether a file is treated as executable content.

## Encoding Pitfalls in Multilingual and Legacy Systems

Modern web applications handle text from many languages. UTF-8 should be the default everywhere: in source files, in databases, in HTTP headers, and in HTML meta tags. Mixing encodings creates bugs that are hard to reproduce because the wrong bytes may look correct in one viewer and wrong in another. A string that passes validation in one encoding may contain characters that become meaningful after a different decoding. This is why validation should happen after decoding, on the Unicode characters, not on raw bytes.

Legacy systems sometimes use single-byte encodings such as ISO-8859-1 or Windows-1252. When a modern browser interprets bytes from such a system as UTF-8, invalid sequences may be replaced with a replacement character. When the reverse happens, valid UTF-8 bytes may become nonsense. A migration should declare the encoding explicitly at every boundary and convert at the edge rather than relying on guessing.

Normalization matters for identifiers. Unicode provides more than one way to represent some characters. A domain name or username that looks identical to a user may have different byte sequences. Security decisions based on string equality can be bypassed with visually similar characters. Normalize text to a standard form before comparison and display the original carefully.

URL encoding and HTML entity encoding are different mechanisms that are often confused. Percent encoding applies to URLs, HTML entities apply to markup, and JavaScript escaping applies to script strings. Each context needs its own rules. A filter that removes a raw angle bracket but leaves an encoded one may be bypassed when the browser decodes later. This is the reason context-aware output encoding libraries exist; use them instead of custom replacements.

Testing should include non-ASCII input in every field, mixed-case encodings in headers, and multipart bodies with non-ASCII filenames. Confirm that the stored value matches what the user entered and that no encoding artifact appears in error messages or logs.

## File Signatures and Safe Serving

A file signature is a known byte sequence at the start of a file that identifies its format. A PNG begins with a fixed eight-byte pattern. A PDF begins with a fixed marker. Checking the signature is more reliable than trusting the filename or a client-supplied Content-Type, though a determined attacker can craft a file that satisfies several formats at once. Use signature checks as one input to a decision, not as the only one.

Safe serving adds more controls. Store uploaded files outside the document root so a direct URL cannot reach them. Serve them through a handler that sets a fixed Content-Type based on the verified format and adds Content-Disposition as an attachment when the file could be active content. Set nosniff so the browser cannot reinterpret the response. Use a random storage name so an attacker cannot overwrite another file by choosing the same name.

Multipart parsing deserves the same care. Enforce limits on the number of parts, the size of each part, and the total request size. Reject parts with unexpected headers. A parser that is lenient about boundary syntax may extract different fields than another component in the chain. Use a maintained parser and treat its output as untrusted.

For verification, submit files with mismatched extensions and declared types, then inspect the stored file and the response headers. Confirm that the served type is the verified type and that no active content executes. This small lab exercise covers a large share of real upload flaws.

## Summary

MIME types describe the kind of data in a response, and character encodings map bytes to text. They are declared mainly through Content-Type, with charset parameters for text. Ambiguity enables content sniffing, charset confusion, double encoding, upload bypasses, and multipart parser attacks. Set accurate types, use nosniff, declare UTF-8, decode once, inspect uploaded content, and handle filenames safely. The next note explains HTTP request smuggling, which combines framing ambiguity with proxy behavior.

## References

- [Media Types](https://www.rfc-editor.org/rfc/rfc9110#section-8.3) — RFC 9110 section 8.3 — RFC Editor. Accessed 2026-11-26.
- [Multipurpose Internet Mail Extensions](https://www.rfc-editor.org/rfc/rfc2045) — N. Freed and N. Borenstein, RFC 2045 — RFC Editor. Accessed 2026-11-26.
- [UTF-8: A Transformation Format of ISO 10646](https://www.rfc-editor.org/rfc/rfc3629) — F. Yergeau, RFC 3629 — RFC Editor. Accessed 2026-11-26.
- [HTML Living Standard: Character encodings](https://html.spec.whatwg.org/multipage/parsing.html#character-encodings) — WHATWG. Accessed 2026-11-26.
- [MDN Web Docs: X-Content-Type-Options](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Content-Type-Options) — Mozilla. Accessed 2026-11-26.
- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
