---
title: HTTP Response Splitting
aliases:
  - Response Splitting
  - CRLF Injection in Responses
tags:
  - web-security
  - http
  - injection
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HTTP Response Splitting

> [!info]+ Key idea
>
> HTTP response splitting occurs when an application places untrusted input into a response header without removing carriage return and line feed characters. The attacker injects extra headers or a whole second response. The fix is to reject control characters and avoid writing user input into headers at all.

## 1. Definition and purpose

HTTP headers are lines separated by carriage return and line feed, written as CRLF (the two control characters that end a header line). If an application copies user input into a header, the input may contain those characters. The attacker can then add a new header or start a new response body.

This is a form of CRLF injection. The related note [[Header-and-CRLF-Injection]] in the injection section covers the general technique. This note focuses on splitting a response.

> [!note+] Header versus body
>
>Response splitting targets headers. When the injected content appears in the body instead, the result is usually cross-site scripting, covered in [[XSS-Overview]]. The same input can cause both if the application is weak in several places.

### Why it matters

An injected header can set a cookie, change a redirect target, or add a cache control directive. An injected second response can poison a cache so that other users receive attacker-controlled content. The combination of caching and splitting is especially dangerous.

## 2. Fundamentals: how a header is built

A response looks like this:

```http
HTTP/1.1 302 Found
Location: /dashboard
Set-Cookie: sid=abc; HttpOnly
Content-Length: 0

```

Each header ends with CRLF. A blank CRLF line ends the header block. If user input is placed into `Location` and contains CRLF, the attacker can add a new header after it.

```mermaid
flowchart TD
  A["User input placed into header"] --> B["Input contains CRLF characters"]
  B --> C["Server writes raw header line"]
  C --> D["Browser or proxy sees extra header"]
  D --> E["Session or cache manipulation"]
```

The diagram shows the single failure: raw control characters crossing into a structured header.

## 3. Technical internals: injection points

### Redirect parameters

The classic location is a redirect built from a `next` or `url` parameter. See [[Open-Redirects]]. The attacker adds CRLF followed by a `Set-Cookie` header.

### Cookie values

A name or value copied from input may contain control characters, allowing extra cookies to be set.

### Content-Type and Content-Disposition

A filename placed into `Content-Disposition` may carry CRLF. This can add headers or affect downloads. File handling is covered in the file and path section of this chapter.

### Custom headers

Any header built from user input is a candidate, including application-specific tokens and tracing headers.

### Encoded forms

Control characters may be encoded as `%0d%0a` or Unicode equivalents. If the framework decodes them after validation, the check is bypassed. Validate after decoding, or better, reject control characters at every layer.

## 4. Root cause and affected components

The root cause is constructing structured output from unstructured input without encoding or validation. A header line is not a plain string; it has grammar.

Affected components:

- Redirect helpers that concatenate user input.
- Cookie-setting code.
- File download handlers that build `Content-Disposition`.
- Reverse proxies that add headers based on request data.
- Logging systems that write headers, which leads to log injection instead.

## 5. Prerequisites and impact

The attacker needs an endpoint that copies input into a header and a way to include control characters in that input. Some frameworks strip them automatically, so the flaw is less common in modern stacks, but custom code and proxies still introduce it.

Impact includes session fixation through injected cookies, cache poisoning, cross-site scripting through injected content types, and bypass of security headers. When combined with a cache, one poisoned response can affect many users.

## 6. Request and response flow

An illustrative vulnerable input value:

```text
/dashboard%0d%0aSet-Cookie:%20sid=attacker-value
```

An illustrative vulnerable response:

```http
HTTP/1.1 302 Found
Location: /dashboard
Set-Cookie: sid=attacker-value
```

An illustrative corrected response:

```http
HTTP/1.1 302 Found
Location: /dashboard
```

These are illustrative lab examples, not payloads for a real system.

## 7. Detection

Testing in an authorized lab:

1. Identify endpoints that place input into headers.
2. Submit values containing encoded carriage return and line feed.
3. Inspect the raw response with a tool that shows headers.
4. Confirm no extra header appears.
5. Confirm control characters are rejected or removed.
6. Repeat with Unicode and double-encoded forms.
7. Check whether a cache stores a poisoned response.

Illustrative raw inspection:

```bash
curl -s -i "http://127.0.0.1:3000/redirect?next=%2Fdashboard%0d%0aX-Test%3A%20yes" \
  | head -n 12
```

The response must not contain an `X-Test` header. This targets only the lab host.

## 8. Prevention and mitigation

### Prevention

- Never place raw user input into a header. Use an allowlist or an indirection key.
- Reject carriage return, line feed, and other control characters in all input.
- Use framework header APIs that validate values instead of manual string concatenation.
- Validate after decoding, and avoid double decoding.
- Keep frameworks and proxies patched, because many strip control characters.
- Configure caches to key on the full URL and to avoid storing responses to unusual requests.
- Add tests with encoded control characters for every header-generating endpoint.

### Mitigation

If splitting is found, patch the header construction, purge caches, invalidate sessions that may have been set by injected cookies, and review logs for crafted values.

## 9. Practical implementation

### Vulnerable Express.js redirect

```javascript
// VULNERABLE - lab demonstration only.
app.get("/redirect", (req, res) => {
  res.set("X-Destination", req.query.next);
  res.redirect(req.query.next || "/dashboard");
});
```

If `req.query.next` contains control characters, extra headers may be emitted depending on the framework version and configuration.

### Corrected Express.js redirect

```javascript
// CORRECTED - control characters rejected and path validated.
function safePath(value) {
  if (typeof value !== "string") return "/dashboard";
  if (/[\r\n\u0000-\u001f\u007f]/.test(value)) return "/dashboard";
  if (!value.startsWith("/") || value.startsWith("//")) return "/dashboard";
  return value;
}

app.get("/redirect", (req, res) => {
  const target = safePath(req.query.next);
  res.set("X-Destination", target);       // value is now controlled
  res.redirect(target);
});
```

The regular expression rejects control characters before the value reaches a header. The path check also prevents an external redirect.

### Vulnerable Python Flask header

```python
# VULNERABLE - lab demonstration only.
from flask import Flask, Response
app = Flask(__name__)

@app.get("/download")
def download():
    name = request.args.get("name", "report.txt")
    return Response("data", headers={"Content-Disposition": f"attachment; filename={name}"})
```

### Corrected Python Flask header

```python
# CORRECTED - sanitise filename and use a safe value.
from flask import Flask, Response, abort
import re

@app.get("/download")
def download():
    name = request.args.get("name", "report.txt")
    if not re.fullmatch(r"[A-Za-z0-9._-]{1,64}", name):
        abort(400)
    return Response("data", headers={
        "Content-Disposition": f"attachment; filename={name}"
    })
```

The allowlist permits only safe filename characters. Control characters and path separators are rejected. Werkzeug, the library behind Flask, also rejects invalid header values, but explicit validation documents the requirement.

### Safe framework helper

```javascript
// CORRECTED - encode header values with a library.
const sanitizeFilename = require("sanitize-filename");

function disposition(name) {
  const safe = sanitizeFilename(String(name)).slice(0, 64);
  return `attachment; filename="${safe}"`;
}
```

Always prefer a maintained helper for complex formats such as filenames.

## 10. Testing method

1. Run the local app on `127.0.0.1`.
2. Submit encoded CRLF values to each header-generating endpoint.
3. Inspect raw headers with `curl -i`.
4. Confirm no injected header appears.
5. Confirm the application rejects the value or falls back safely.
6. Test double-encoded and Unicode variants.
7. Confirm a cache does not store a poisoned response.

Illustrative test loop:

```bash
for v in '%0d%0aX-Test%3A%20yes' '%250d%250aX-Test' '..%c0%af..'; do
  curl -s -i "http://127.0.0.1:3000/redirect?next=$v" | grep -i 'x-test' || echo clean
done
```

The expected result is `clean` for each value. The payload strings are illustrative test inputs for the lab only.

## 11. Advanced considerations

HTTP/2 forbids CRLF in header values at the protocol layer, which reduces risk when the whole chain uses HTTP/2. Conversion between HTTP/2 and HTTP/1.1 can reintroduce issues, so test the conversion path. See [[HTTP-Request-Smuggling]].

Response splitting and request smuggling are mirror images. The first manipulates response headers; the second manipulates request boundaries. Both come from inconsistent handling of structured HTTP data.

Modern frameworks often reject invalid header values, which is why this class is less common than it once was. Custom proxies, older servers, and hand-built headers keep it alive. Pin and patch components, and never rely solely on framework defaults.

> [!important]+ Key takeaway
>
>A header is structured output, not a string. Never copy raw input into one. Reject control characters after decoding, use framework header APIs, and test encoded variants for every header-generating endpoint.

## 12. Summary

HTTP response splitting injects extra headers or responses through CRLF characters in user input placed in a header. It enables cookie injection, redirect tricks, and cache poisoning. Detect with encoded control characters and raw header inspection in a lab. Prevent with allowlists, control-character rejection, safe framework APIs, and cache hygiene. Purge caches and invalidate cookies if exploited.

## Background and CRLF injection

HTTP headers are lines terminated by carriage return and line feed. Any application that copies user input into a header must ensure those characters cannot appear. When they do, the attacker can add headers or start a new response. This is response splitting, a form of CRLF injection.

The flaw was common in the early web when redirect scripts echoed a URL parameter into a Location header. Many frameworks now reject invalid header values, which has reduced the incidence. Custom code, older servers, and proxies reintroduce it.

Encoding complicates detection. A value may be percent-encoded, double-encoded, or expressed with Unicode characters that a decoder turns into CRLF. Validate after decoding and avoid decoding twice.

## Worked example in a local lab

A lab redirect endpoint copies a `next` parameter into a header. A student supplies an encoded carriage return and line feed followed by a test header. The vulnerable response contains the extra header. After the fix, the application rejects control characters and accepts only a local path.

The student then tries double-encoded and Unicode variants. All are rejected. A final check confirms a cache does not store a poisoned response.

Illustrative validation:

```javascript
// CORRECTED - reject control characters.
function safeHeaderValue(v) {
  if (typeof v !== "string") return "safe";
  if (/[\r\n\u0000-\u001f\u007f]/.test(v)) return "safe";
  return v;
}
```

The fallback value is chosen by the application, not the client.

## Header construction principles

Treat a header as structured output with a grammar. Use the framework header API, which validates values, rather than manual string concatenation. For complex formats such as filenames, use a maintained helper that handles quoting and encoding.

Never place raw input in Set-Cookie, Location, Content-Type, or Content-Disposition. Use an allowlist or an indirection key. If a filename must appear, restrict it to a small character set.

Response splitting and request smuggling are mirror images. One manipulates response headers; the other manipulates request boundaries. Both require careful handling of HTTP structure. See [[HTTP-Request-Smuggling]].

## Cache amplification

A poisoned response that adds a cache header can be stored and served to many users. Purge caches when a flaw is found. Avoid caching responses to requests with unusual headers or bodies, and include the full URL in cache keys.

## Comparison with related issues

| Issue | Injected content | Location |
|---|---|---|
| Response splitting | Headers or response | Server response |
| Log injection | Log lines | Log file |
| Open redirect | Destination | Location header value |
| XSS | Script | Response body |

The same input can cause several of these if the application uses it in multiple contexts. Fix each context with context-appropriate encoding.

## Common mistakes and misconceptions

- Validating before decoding.
- Decoding twice in different layers.
- Blocking only literal CRLF and missing encoded forms.
- Building headers with string concatenation.
- Placing filenames directly into Content-Disposition.
- Assuming the framework protects custom headers.

## Defence in depth checklist

1. Reject control characters in all input.
2. Use framework header APIs.
3. Use allowlists for header values.
4. Validate after decoding.
5. Use maintained helpers for filenames.
6. Configure caches conservatively.
7. Test encoded variants in continuous integration.
8. Purge caches and invalidate cookies during mitigation.

## Deployment and operational notes

Use framework header APIs and reject control characters before they reach a header. Validate after decoding so an encoded carriage return cannot slip through. Avoid decoding twice in different layers.

Review every place a request value becomes a header. Redirects, cookies, downloads, and custom tracing headers are common examples. A single missed location reintroduces the flaw.

Configure caches conservatively. Do not cache responses to requests with unusual headers or bodies, and include the full URL in keys.

## Trade-offs and residual risk

Modern frameworks often strip invalid header values, which reduces risk. Custom proxies and older servers may not. Pin versions and test the deployed path rather than relying on framework defaults.

Rejecting a request with a suspicious value may break a client that sends unusual encodings. Document the decision and monitor for legitimate breakage.

## Worked observation

Submit encoded carriage return and line feed to each header-generating endpoint in the lab. Inspect raw headers with a tool that shows them. After the fix, no extra header should appear and the value should be rejected or safely replaced.

## Review checklist

1. Reject control characters in all input.
2. Use framework header APIs.
3. Use allowlists for header values.
4. Validate after decoding.
5. Use maintained helpers for filenames.
6. Configure caches conservatively.
7. Test encoded variants.
8. Purge caches and invalidate cookies on incident.

## Detailed review notes

Response splitting is a form of CRLF injection. HTTP headers are lines separated by carriage return and line feed characters. If an application copies user input into a header without removing those characters, the attacker can add a new header or start a second response. The browser or proxy then interprets the injected bytes as part of the HTTP structure rather than as data.

The classic location was a redirect built from a URL parameter. A value containing the right control characters could add a Set-Cookie header or change the destination. Other locations include cookie values, Content-Type, and Content-Disposition filenames. Any header built from input is a candidate, including custom tracing headers added by middleware.

Encoding makes detection harder. Control characters can be percent-encoded, double-encoded, or written as Unicode sequences that a decoder converts. Validate after decoding and avoid decoding twice in different layers. A check that looks only for literal characters will miss these forms.

Use framework header APIs rather than manual string concatenation. Maintainers of frameworks add validation that rejects invalid values. Use allowlists for values where possible. For complex formats such as filenames, use a maintained helper that handles quoting and encoding correctly.

Modern frameworks reduce the incidence of this flaw, but custom code, older servers, and proxies still introduce it. Test the deployed path rather than assuming the framework protects every header. A local lab can confirm whether an injected header appears in the raw response.

Caches amplify the impact. A poisoned response that adds cache headers may be stored and served to many users. Configure caches conservatively, avoid caching responses to unusual requests, and include the full URL in keys. Purge caches if a flaw is found.

Response splitting and request smuggling are mirror images. One manipulates response headers; the other manipulates request boundaries. Both come from treating structured HTTP data as ordinary strings. The same discipline, using parsers and validators rather than concatenation, prevents both.

## Detailed review notes

Response splitting is possible because HTTP headers are lines. The line separator is a pair of control characters. If user input reaches a header without those characters being removed, the input can terminate the current header and introduce another one. The browser or proxy then treats the injected text as protocol structure rather than data.

The classic target was a redirect built from a parameter supplied by the user. A value containing the separator could add a cookie or change the response. Other targets include cookie names and values, Content-Type, and Content-Disposition filenames. Any custom header built from request data deserves review, including headers added by middleware for tracing.

Encoding complicates both attack and defence. Separator characters can be percent-encoded or expressed through Unicode that a decoder converts. Validate after decoding and avoid decoding the same value twice in different layers. A filter that checks only the literal characters will miss encoded forms.

Framework header APIs usually validate values and reject invalid characters. Use them instead of manual concatenation. For formats with quoting rules, such as filenames, use a maintained helper. Allowlists are stronger still: when the set of valid values is small, accept only those values.

Modern frameworks reduce how often this flaw appears, but custom code, older servers, and proxies still allow it. Test the deployed path by sending encoded separator characters to every header-generating endpoint and inspecting the raw response. A secure application either rejects the value or emits a safe replacement.

Caches make the impact larger. A poisoned response that adds cache directives may be stored and shown to many users. Configure caches to avoid storing responses to unusual requests, include the full URL in keys, and purge entries when a flaw is fixed.

The relationship to request smuggling is worth remembering. Request smuggling manipulates the boundary between requests; response splitting manipulates the structure of a response. Both arise when structured HTTP data is built from untrusted strings. Using parsers and validators rather than concatenation prevents both classes.

## References

- [OWASP CRSF (CRLF) Injection attack description](https://owasp.org/www-community/attacks/CRLF_Injection) — OWASP. Accessed 2026-11-26.
- [RFC 9112: HTTP/1.1, message parsing](https://www.rfc-editor.org/rfc/rfc9112) — IETF. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: HTTP request smuggling](https://portswigger.net/web-security/request-smuggling) — PortSwigger. Accessed 2026-11-26.
- [Express.js res.set documentation](https://expressjs.com/en/api.html#res.set) — Express.js project. Accessed 2026-11-26.
- [Flask Response documentation](https://flask.palletsprojects.com/en/stable/api/#flask.Response) — Pallets. Accessed 2026-11-26.
- [MDN Web Docs: Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — Mozilla. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
