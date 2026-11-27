---
title: curl for Website OSINT
aliases:
  - curl OSINT
  - curl Web Inspection
tags:
  - osint
  - tool
  - web
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# curl for Website OSINT

> [!info]+ Key idea
>
> `curl` transfers data using URLs and prints responses to the terminal. An analyst uses it to read headers, follow redirects, inspect certificates and download public pages in a controlled way. Every request is direct collection and may appear in the target's logs.

`curl` is a command-line client for HTTP, HTTPS and many other protocols. It is available on most systems and is the most common way to inspect a web response without a browser. For OSINT work, `curl` supports [[Website-Technology-Identification]], [[Website-Metadata]], [[robots-txt]] and [[sitemap-xml]]. This note explains its options, its output and the limits of what it can observe. The TLS-specific use is developed further in [[openssl-for-Certificates]].

## 1. Fundamentals: definition, purpose and importance

The name `curl` means client for URL. The tool takes one or more URLs and transfers the data they identify. By default it writes the response body to standard output. Options change the request method, add headers, follow redirects and control how output is displayed.

The purpose of `curl` in OSINT is precise observation. A browser hides much of the response. `curl` shows headers, status codes and raw HTML. An analyst can save a response for later review, compare it with an archived copy from [[Public-Web-Archives]] and record the exact bytes with a hash.

Why does this matter? A header may reveal a framework. A redirect chain may reveal domain consolidation. A status code may show that a public page moved. A response body may contain structured metadata. Each is an observation that can be recorded and corroborated.

Terminology. A request method describes the action: GET retrieves a resource and HEAD asks for headers only. A redirect is a response that points to another URL. A user agent is a string identifying the client. A status code is a three-digit result, such as 200 for success or 404 for not found. A header is a name-value pair sent before the body.

A basic request:

```bash
curl https://example.test/
```

Expected output is the page HTML. Common errors include a connection failure and a certificate verification error.

## 2. Technical internals: options and what they change

The most useful options for web inspection follow. `-I` sends a HEAD request. `-L` follows redirects. `-sS` silences progress but keeps errors. `-D -` writes response headers to standard output. `-o /dev/null` discards the body. `-A` sets the user agent. `-w` writes a formatted summary after the transfer. `--max-time` sets a total time limit. `-k` disables certificate verification, which should be avoided except in a controlled lab. `--compressed` asks for compressed transfer and decodes it.

A HEAD request is not identical to a GET request. Some applications generate different headers for the two methods. When accuracy matters, use a GET with `-D - -o /dev/null` to see the headers of the real response.

Redirect chains deserve attention. The `-L` option makes `curl` follow each `Location` header in turn. Adding `-w '%{url_effective}'` shows the final address. An analyst should record both the original and final URLs, because the chain itself is evidence of a policy.

TLS inspection is possible through `curl`. The `-v` option prints connection details including the certificate subject and issuer. This is a quick check; full certificate parsing belongs in [[openssl-for-Certificates]]. The `--tlsv1.2` and `--tlsv1.3` options can force a protocol version in a lab.

Cookies and sessions add complexity. `-c` saves cookies to a file and `-b` sends them. An analyst should avoid sending cookies from a personal browser profile. Use a dedicated research profile and a clean cookie jar.

The following flowchart shows a safe inspection sequence.

```mermaid
flowchart TD
  A["Define owned or authorized URL"] --> B["HEAD request for headers"]
  B --> C{"Redirect present"}
  C -->|Yes| D["Follow with -L and record chain"]
  C -->|No| E["GET with header dump"]
  D --> E
  E --> F["Save body and hash"]
  F --> G["Record method and timestamp"]
```

The diagram emphasizes recording. A response without a timestamp and source URL is difficult to use later.

## 3. Verification and analysis: reliability and false positives

A `curl` response is a view from one client at one time. Content delivery networks may serve different content by geography or device type. A site may show a different page to a known crawler. A HEAD response may differ from a GET response. A cached response may be stale.

Common false positives include reading a generic security header as proof of a specific product, treating a redirect to a www host as a change of ownership, and interpreting a 403 status as evidence of a hidden resource. A 403 often means the server blocked the particular client or method.

Corroboration improves reliability. Repeat the request against the archive version in [[Public-Web-Archives]]. Compare headers with a fingerprinting tool from [[Website-Technology-Identification]]. Compare the final URL with canonical metadata from [[Website-Metadata]]. Compare the certificate name with the requested host.

Confidence labels apply. Observed fact: the server returned a specific header at a stated time. Source claim: the page text asserts something. Corroborated finding: two sources agree. Analytical assessment: the site probably uses a particular provider. Unverified assumption: the provider owns the domain. Avoid the last one.

Ethical boundaries are firm. Use `curl` only on owned or authorized public material. Do not use it to probe hidden paths, brute-force credentials or bypass rate limits. Respect robots.txt and service terms. Keep request volumes low.

## 4. Practical implementation: commands and code

Examples use an owned or authorized domain. All output shown is illustrative and was not captured in this environment. Commands are `NOT_TESTED`.

Inspect headers only:

```bash
curl -sS -I -L --max-time 10 https://example.test/
```

The `--max-time` flag bounds the wait. Expected output is a header block. Common errors include a timeout and a partial redirect chain.

See headers from a normal GET without printing the body:

```bash
curl -sS -D - -o /dev/null --max-time 10 https://example.test/
```

The `-D -` flag writes headers and `-o /dev/null` discards the body. This shows headers that a HEAD request might not produce.

Record the final URL after redirects:

```bash
curl -sS -L -o /dev/null -w 'final=%{url_effective} code=%{http_code}\n' https://example.test/
```

The `%{url_effective}` variable gives the last URL. `%{http_code}` gives the final status. Expected output is one summary line.

Read robots.txt and a sitemap:

```bash
curl -sS -L https://example.test/robots.txt
curl -sS -L https://example.test/sitemap.xml
```

Both files are public and small. Save them to disk rather than repeating requests.

Set a clear user agent for a lab request:

```bash
curl -sS -A 'OSINT-lab/1.0' https://example.test/
```

The `-A` flag changes the user agent. In a real investigation, use a truthful identification that matches local policy. Do not impersonate another client to bypass a block.

A Python script can read a saved response and produce a record. It performs no network access.

```python
from pathlib import Path
from hashlib import sha256

body = Path("response.html").read_bytes()
record = {
    "source": "owned-lab",
    "url": "https://example.test/",
    "bytes": len(body),
    "sha256": sha256(body).hexdigest(),
}
for key, value in record.items():
    print(f"{key}: {value}")
```

The objective is to preserve evidence. `read_bytes` keeps the exact content. `sha256` produces a hash for later comparison. Expected output is four labelled lines. Common errors include a truncated file and a line-ending change. The limit is that the script does not save headers; a full record should include them.

## 5. Advanced: automation, OPSEC and enterprise self-audit

Automation should save raw responses, headers and timestamps. Keep a small local cache and avoid repeating identical requests. Use `curl`'s configuration file feature to store safe defaults such as a timeout and a user agent.

Multi-source workflows use `curl` for the current view and archives for the past view. Combine with [[Website-Technology-Identification]] for fingerprints and [[openssl-for-Certificates]] for certificate detail. Any conclusion about change needs two time points.

Operational security matters because every request is direct. The target and any analytics script can log the address, user agent and time. Use a dedicated research profile and network where policy allows. Do not send personal cookies. Keep a low request rate.

Enterprise self-audit uses `curl` to verify public pages and redirects. Check that old domains redirect to the canonical host, that public files have correct content types, and that test pages are not exposed. A common error is a development host that answers with a production certificate and stale content.

Common mistakes and misconceptions. `-k` hides certificate problems instead of solving them. HEAD is not always equivalent to GET. A 200 status does not mean the content is current. A short response does not mean the site is small. Record these limits.

## Supplementary discussion

### Building a repeatable request record

A useful request record contains the exact command, the URL, the final URL after redirects, the HTTP status, the response headers, a hash of the body and the retrieval time. `curl` can produce most of this in one invocation. Save the body to a file and the headers to a second file. Compute a hash of each.

This practice makes later analysis reproducible. A reader can see exactly what the server returned without contacting it again. It also supports evidence handling in a report.

### Status codes and interpretation

| Status | Common meaning | Caution |
|---|---|---|
| 200 | Success | Content may be personalized |
| 301 or 302 | Redirect | Record both URLs |
| 403 | Forbidden | May be client-specific |
| 404 | Not found | May be temporary |
| 429 | Too many requests | Slow down immediately |

### A longer worked case

An analyst inspects an owned domain. A HEAD request returns a 301 redirect. The analyst repeats with `-L` and records the final URL. A GET with a header dump shows the same headers, which confirms that HEAD was representative. The body is saved to a file and hashed.

The response contains a canonical link that matches the final URL. The analyst records the redirect chain as an observation. A later archived capture shows that the redirect was introduced six months earlier. The report states both facts and makes no claim about why the redirect was added.

The analyst deliberately avoids `-k`. A certificate warning would be recorded as a finding rather than suppressed.

### Defensive perspective

Use `curl` to verify that public pages behave as intended. Check that redirects use the correct status code, that content types are accurate and that security headers are present. A HEAD request that differs from GET may reveal a configuration issue.

Never use `curl` to test credentials, probe hidden paths or bypass a block. Those activities exceed public inspection and require explicit authorization.

## Glossary
- GET: A request method that retrieves a resource.
- HEAD: A request method that asks for headers without a body.
- Redirect: A response that points to another URL.
- User agent: A string that identifies the client to the server.
- Status code: A three digit result such as 200 or 404.
- Header dump: The response headers written to output for inspection.
- Final URL: The address reached after following all redirects.

## Review questions
1. Why prefer GET with a header dump over HEAD?

   Answer: Some applications generate different headers for the two methods.
2. What does -L do?

   Answer: It follows redirects and can reveal a domain policy.
3. Why avoid -k?

   Answer: It hides certificate verification errors instead of resolving them.

## References

- [curl documentation](https://curl.se/docs/) — curl project. Accessed 2026-11-27.
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. Accessed 2026-11-27.
- [MDN Web Docs — HTTP headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers) — Mozilla. Accessed 2026-11-27.
- [RFC 9309 — Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309) — IETF. September 2022. Accessed 2026-11-27.
- [OpenSSL documentation](https://docs.openssl.org/master/) — OpenSSL Project. Accessed 2026-11-27.
- [Python documentation — hashlib](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation. Accessed 2026-11-27.
