---
title: Header and CRLF Injection
aliases:
  - CRLF Injection
  - HTTP Header Injection
  - Response Splitting
tags:
  - web-security
  - injection
  - http
  - crlf
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Header and CRLF Injection

> [!info]+ Key idea
>
> CRLF injection happens when untrusted input is placed into an HTTP header. The attacker adds a carriage return and line feed to create a new header or a new response. The fix is to reject control characters and use framework APIs that set headers safely.

## 1. Fundamentals

HTTP messages are text. A request or response has a start line, header lines, a blank line, and a body. Header lines end with a carriage return followed by a line feed. That pair is called CRLF. It is written as the escape sequence `\r\n`.

CRLF injection is the insertion of those characters into a value that will be written as a header. The attacker can end the current header and start another. If two CRLF pairs are inserted, the attacker can start a new body or even a new response.

The related term "header injection" describes adding unauthorized headers. The related term "response splitting" describes creating two responses from one. Both come from the same root cause: trusting input that becomes message structure.

### 1.1 Why header structure matters

Headers carry security decisions. A redirect location, a cookie, or a content type can change how a browser behaves. An attacker who can add a header can change those decisions. For example, adding a cookie can set a session identifier. Adding a content type can cause a browser to interpret content differently.

Security response headers are also carried in this section. A header such as Content Security Policy restricts what a page may execute. An attacker who can add or override such a header can weaken the browser's defences. This is why header integrity matters even when no data is stolen directly.

### 1.2 Comparison with other injection types

The pattern matches the rest of this chapter.

| Property | SQL injection | Header injection |
|---|---|---|
| Interpreter | Database parser | HTTP parser |
| Attacker adds | SQL syntax | Header lines |
| Structure | Query statement | Message headers |
| Primary fix | Bound parameters | Framework APIs and validation |

The lesson is the same. A parser owns the grammar. Never let a request write the grammar.

### 1.3 A short history

Response splitting was widely studied in the early 2000s. Researchers showed that a redirect parameter containing CRLF could produce two responses. A cache in front of the application could then serve the attacker's response to other users. Modern frameworks block raw CRLF in headers, but hand-written responses and proxies can reintroduce the flaw.

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy data. Do not test header handling on any system you do not own or have written permission to assess.

## 2. Technical internals

### 2.1 How a response is built

An application creates a status line and a set of headers. A server serialises them into text. Each header is a name, a colon, a value, and a CRLF. A blank CRLF line ends the header section. The body follows.

If an attacker controls part of a header value, they can insert a CRLF. The server writes it as part of the message. The next line becomes a new header. Two CRLF pairs end the headers early. The attacker's text after that becomes the body. This is response splitting.

### 2.2 Control characters

| Character | Hex value | Meaning |
|---|---|---|
| Carriage return | 0x0D | Moves to the start of the line |
| Line feed | 0x0A | Starts a new line |
| Null | 0x00 | Can truncate strings in native code |
| Horizontal tab | 0x09 | Can be used to obfuscate header names |

Reject control characters in any value that will be placed in a header. Encoding schemes such as URL encoding may hide them. Decode first, then validate.

### 2.3 Request and response flow

The attacker sends a value in a parameter. The application places it in a header. The server serialises the response. A proxy or browser parses the extra lines.

```mermaid
flowchart TD
    A["Browser sends crafted parameter"] --> B["Application places value in header"]
    B --> C["Server serialises response text"]
    C --> D["Proxy or browser parses headers"]
    D --> E["Extra header or response interpreted"]
    B -. "Injection point" .-> F["Attacker text becomes CRLF"]
    F --> C
```

The injection point is the header assignment. Framework APIs that reject control characters remove it.

### 2.4 Vulnerable and secure code in Flask

Flask sets headers through a response object. Hand-built header strings are unsafe.

```python
# Label: deliberately vulnerable Flask handler, lab use only.
from flask import Flask, request, Response

app = Flask(__name__)

@app.route("/redirect-vulnerable")
def redirect_vulnerable():
    target = request.args.get("url", "/home")
    # Mistake: raw input becomes part of a header value.
    return Response("", headers={"Location": target}, status=302)

# Label: secure Flask handler with validation and a fixed redirect.
from urllib.parse import urlparse

SAFE_PATHS = {"/home", "/notes"}

@app.route("/redirect-safe")
def redirect_safe():
    target = request.args.get("url", "/home")
    if target not in SAFE_PATHS:
        return {"error": "invalid target"}, 400
    return Response("", headers={"Location": target}, status=302)
```

The vulnerable handler accepts any target. A value containing control characters can alter the header. The secure handler uses an allowlist. A target outside the list is rejected. An allowlist is the strongest control for redirect destinations. See [[Open-Redirects]].

Even with an allowlist, validate that no control character appears. Defense in depth matters because an allowlist could be widened later.

### 2.5 Express.js example

Node.js sets headers through the response object.

```javascript
// Label: deliberately vulnerable Express handler, lab use only.
app.get("/redirect-vulnerable", (req, res) => {
  res.setHeader("Location", req.query.url || "/home");
  res.status(302).end();
});

// Label: secure Express handler with validation.
const SAFE_PATHS = new Set(["/home", "/notes"]);

app.get("/redirect-safe", (req, res) => {
  const target = String(req.query.url || "/home");
  if (!SAFE_PATHS.has(target)) {
    return res.status(400).json({ error: "invalid target" });
  }
  res.setHeader("Location", target);
  res.status(302).end();
});
```

Modern versions of Node.js reject CRLF in header values. Do not rely on that. Validate anyway, because a proxy or older runtime may not.

### 2.6 Python socket example

A hand-written HTTP server has no protection.

```python
# Label: deliberately vulnerable hand-built response, lab use only.
def vulnerable_response(target):
    return (
        "HTTP/1.1 302 Found\r\n"
        "Location: " + target + "\r\n"
        "Content-Length: 0\r\n"
        "\r\n"
    )

# Label: secure response builder that rejects control characters.
def safe_response(target):
    if "\r" in target or "\n" in target or "\x00" in target:
        raise ValueError("control character in header value")
    if target not in {"/home", "/notes"}:
        raise ValueError("invalid target")
    return (
        "HTTP/1.1 302 Found\r\n"
        "Location: " + target + "\r\n"
        "Content-Length: 0\r\n"
        "\r\n"
    )
```

Never build raw HTTP responses in production code. Use a server framework. The example exists to show what the framework does for you.

## 3. Security analysis

### 3.1 Root cause

The root cause is treating a header value as text that can contain structure. Control characters create structure. Reject them and validate the value against an allowlist.

### 3.2 Affected component

The affected component is any code that sets response headers or writes raw responses. Redirect handlers, cookie setters, download filename headers, and custom headers are common. Reverse proxies that copy request headers into responses are also affected.

### 3.3 Prerequisites

The attacker needs input that reaches a header value. The server or framework must allow control characters through. Many modern stacks reject them, which reduces risk but does not remove the need to validate.

### 3.4 Impact

The impact includes cache poisoning, session fixation through injected cookies, cross-site scripting through a changed content type, and open redirects. Response splitting can affect other users if a shared cache stores the attacker's response. This makes the flaw more serious than a simple redirect issue.

A second impact is security header weakening. If an attacker can add a permissive Content Security Policy header, the browser may choose one policy over another. The exact behaviour depends on the browser. Avoid sending duplicate security headers. A third impact is log corruption when the injected value is written to a log file. See [[Log-Injection]].

### 3.5 Detection

Static analysis flags raw header strings and concatenation near header APIs. Code review finds redirect handlers without allowlists. Dynamic testing sends a control character and checks the response. Runtime detection watches for malformed responses in server logs.

> [!note]+ Illustrative response
>
> Any HTTP response shown here is illustrative. It was not captured from a live service.

## 4. Prevention and mitigation

### 4.1 Primary control

Use framework APIs to set headers. Validate that values contain no control characters. Use allowlists for redirect destinations. Decode encoded values before validating so that obfuscation cannot bypass the check.

### 4.2 Secondary controls

- Keep frameworks and proxies patched.
- Configure caches to strip unexpected headers.
- Send security headers from a central middleware.
- Monitor for malformed responses.
- Hide server error details.

### 4.3 Common mistakes

A common mistake is to strip only `\r\n` without decoding first. A value can encode a newline as a percent sequence. Another is to validate a redirect but forget a custom header. Audit every header assignment. A third is to trust that the runtime blocks control characters. Older runtimes may not.

A fourth mistake is to build a header value from a filename. A download endpoint may place a user-supplied name in a Content-Disposition header. Validate that name as strictly as a redirect target. A fifth mistake is to copy request headers into responses. A proxy that reflects a header verbatim can create the same flaw.

## 5. Practical implementation in the lab

### 5.1 Environment

Create a Flask app and an Express app on `127.0.0.1`. Use dummy paths. Record framework and runtime versions.

```bash
curl -s -D - -o /dev/null "http://127.0.0.1:5000/redirect-safe?url=%2Fhome"
```

Explain the command. `-D -` prints response headers. `-o /dev/null` discards the body. The URL uses an encoded slash. Illustrative output:

```http
HTTP/1.1 302 FOUND
Location: /home
Content-Length: 0
```

This output is illustrative. It was not captured from a live service.

### 5.2 Testing the header boundary

In your own lab, send a value containing an encoded newline to both handlers. Compare the number of headers in the response. The vulnerable handler may add a line. The secure handler should reject the value. Record the requests and responses.

### 5.3 Testing the secure route

Send valid and invalid targets to `/redirect-safe`. Valid targets should produce a redirect. Invalid targets should produce status 400. Confirm no extra header appears.

### 5.4 Verification checklist

1. Confirm no header value is built by concatenation.
2. Confirm control characters are rejected after decoding.
3. Confirm redirects use an allowlist.
4. Confirm no malformed response appears.
5. Confirm frameworks are patched.

### 5.5 Recording evidence

Write down the framework version and runtime version. List each request with its decoded value. Note the number of headers in each response. State that the output is illustrative if you did not capture it. This record supports a later remediation report.

### 5.6 Troubleshooting the lab

- If the response has no headers, check the `-D` flag usage.
- If validation rejects valid paths, check the allowlist.
- If encoded characters still pass, decode before validation.
- If the app errors, confirm the framework version.

## 6. Advanced topics

### 6.1 Cache poisoning

If a cache stores a split response, every user who requests that URL receives the attacker's content. This turns a single request into a wide breach. Disable caching for responses that depend on user input. Configure the cache to reject responses with unexpected headers.

### 6.2 Host header and request smuggling

Header injection is related to [[Host-Header-Injection]] and [[HTTP-Request-Smuggling]]. All three involve message structure. The defences are similar: keep structure under framework control and validate inputs. Read those notes for the request-side variants.

### 6.3 Log injection

A header value often ends up in logs. If it contains control characters, it can forge log lines. Sanitize before logging. See [[Log-Injection]].

### 6.4 Secure development practices

Add a lint rule for raw header strings. Centralize redirects in one helper with an allowlist. Write tests that send control characters to every header input. Train reviewers to check decoding order.

### 6.5 Defense in depth summary

Use framework APIs and allowlists as the primary control. Patch runtimes and proxies. Monitor for malformed responses. Only input validation removes the root cause.

Header injection is related to the A05 Injection category in the OWASP Top 10 2025. Read [[A05-2025-Injection]] for the category context. Response-side structure attacks also appear in [[HTTP-Response-Splitting]] and [[Cache-Poisoning-and-Deception]].

### 6.6 HTTP message anatomy in detail

A response begins with a status line. It contains the protocol version, a numeric code, and a reason phrase. Header lines follow. Each header has a name and a value separated by a colon. The header section ends with an empty line. The body starts after that line.

A parser reads until it sees the empty line. It treats everything before as headers. When an attacker inserts CRLF into a value, the parser sees a line break where the developer expected none. The text after the break becomes a new header line. If the attacker inserts two breaks, the parser ends the header section. Everything after becomes body content.

This is why the attack is called response splitting. One response becomes two logical messages. A cache or a downstream parser may treat the second part as a fresh response. The attacker controls its headers and body.

### 6.7 Encoding and decoding order

Validation must happen after decoding. A value can arrive percent-encoded. A slash may appear as `%2F`. A newline may appear as `%0D%0A`. A framework may decode the value before the application sees it, but not always. A double-encoded value can survive one decoding pass.

The safe order is simple. Decode the value the same way the downstream consumer will. Then check for control characters. Then check against an allowlist. Then set the header through the framework. Never validate before decoding.

Different layers may decode differently. A proxy may decode a path while the application decodes a query parameter. Keep the transformation chain short and documented. If you cannot predict how a value is decoded, reject anything that is not a plain allowed token.

### 6.8 Redirect safety in depth

A redirect tells the browser to load a different URL. An unrestricted redirect can send a user to an attacker's site. That is an open redirect. When the redirect target also contains CRLF, the two flaws combine.

The strongest control is an allowlist of paths. A set of known paths cannot be turned into an external address. A weaker control is to accept only relative paths that start with a single slash and contain no backslash. Even then, check control characters. Some schemes such as `javascript:` must never appear.

Keep redirect logic in one helper. Use that helper everywhere. A single audited function is easier to defend than a dozen inline redirects.

Cookie headers deserve the same treatment. A cookie value that contains a newline can create a second cookie. An attacker may set a session identifier for another domain or override a security flag. Use the framework's cookie API, which sets attributes such as HttpOnly and Secure. Never build a Set-Cookie string by hand. See [[Browser-Cookie-Behavior-CSRF]] for cookie mechanics.

### 6.9 Detection engineering

Log the decoded value of any header that depends on user input. Alert when a control character is rejected. A burst of rejections from one source indicates probing. Alert when a response has an unexpected number of headers. Alert when a cache receives two responses for one request. These signals are more reliable than payload strings.

### 6.10 Testing matrix

Use a small matrix when testing your own handlers.

| Input | Expected secure result |
|---|---|
| Allowed path | Redirect with one Location header |
| External URL | Rejected by allowlist |
| Encoded newline | Rejected after decoding |
| Raw newline | Rejected |
| Null byte | Rejected |
| Unknown path | Rejected |

Record the response headers for each case. A secure handler produces exactly one Location header and no extra lines.

## 7. Summary

CRLF injection turns a header value into message structure. It can poison caches and change browser behaviour. Use framework APIs, reject control characters, and allowlist redirects. Test only in a local lab.

> [!important]+ Key takeaway
>
> A header value must never contain a request-controlled newline. Decode, validate, and then set the header through the framework.

## 8. Operational Notes

### 8.1 Central header helper

Route all header assignment through one helper. The helper decodes, validates, and sets the value. A single audited function is easier to defend than dozens of inline assignments. Add a test that passes a control character to the helper.

### 8.2 Cache configuration

Disable caching for responses that depend on user input. A poisoned cache affects many users. Configure the cache to drop unexpected headers. Verify the setting in a lab before deployment.

### 8.3 Lab evidence

Record the header name, the decoded value, and the number of headers in the response. State that output is illustrative if you did not capture it.

## 9. Deployment Checklist

1. Confirm every header is set through a framework API rather than a raw string.
2. Confirm no response is built by joining a request value into header text.
3. Confirm values are decoded before validation so encoded newlines are caught.
4. Confirm control characters are rejected in every header value.
5. Confirm redirect targets come from a fixed allowlist of paths.
6. Confirm external URLs are rejected unless a feature explicitly requires them.
7. Confirm cookie attributes are set through the framework cookie API.
8. Confirm no Set-Cookie header is assembled by hand.
9. Confirm download filenames are validated before placement in a header.
10. Confirm the runtime and framework versions are patched against header bugs.
11. Confirm reverse proxies do not reflect request headers into responses.
12. Confirm caches drop unexpected headers and do not store user-specific responses.
13. Confirm security headers are applied in central middleware on every response.
14. Confirm a regression test sends encoded control characters to every header input.
15. Confirm the test checks the number of headers in each response.
16. Confirm the lab records the exact response headers and the decoded values.
17. Confirm error pages carry the same header protections as normal pages.
18. Confirm monitoring alerts on malformed responses from the service.

## References

- [OWASP HTTP Response Splitting](https://owasp.org/www-community/attacks/HTTP_Response_Splitting) — OWASP. Version: current. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. Version: 2022. Accessed 2026-11-26.
- [PortSwigger HTTP request smuggling and response splitting](https://portswigger.net/web-security/request-smuggling) — PortSwigger. Version: current. Accessed 2026-11-26.
- [MDN: Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — Mozilla. Version: current. Accessed 2026-11-26.
- [Express response documentation](https://expressjs.com/en/5x/api.html#res.setHeader) — Express project. Version: 5.x. Accessed 2026-11-26.
- [CWE-113: Improper Neutralization of CRLF Sequences in HTTP Headers](https://cwe.mitre.org/data/definitions/113.html) — MITRE. Version: current. Accessed 2026-11-26.
