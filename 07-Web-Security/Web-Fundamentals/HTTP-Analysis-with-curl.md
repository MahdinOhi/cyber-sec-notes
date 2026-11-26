---
title: HTTP Analysis with curl
aliases:
  - curl for HTTP Analysis
  - curl HTTP Inspection
tags:
  - web-security
  - web-fundamentals
  - tool
type: tool
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HTTP Analysis with curl

> [!info]+ Key idea
>
> curl is a command-line client that speaks many protocols and exposes HTTP details that browsers hide. It lets you see exact request and response headers, test methods and versions, follow redirects, manage cookies, and measure timing. Use it against lab hosts you control to learn protocol behavior and verify security headers.

## Tool Overview

curl is a command-line tool for transferring data with URLs. It supports HTTP, HTTPS, and many other protocols. In web security work, curl is used to inspect raw messages, reproduce requests, and test server behavior without browser automation. It is maintained by the curl project and is installed by default on many systems. See [[HTTP-Request-Structure]] and [[HTTP-Response-Structure]].

> [!note]+ curl versus a browser
>
> A browser parses HTML, runs JavaScript, and loads subresources. curl sends the requests you specify and shows the responses. This makes curl ideal for studying one exchange at a time.

## Installation and Requirements

- Linux Debian family: `sudo apt install curl`
- Linux Red Hat family: `sudo dnf install curl`
- Windows: curl is included in modern Windows versions, or install via a package manager.
- macOS: curl is preinstalled.

Check the version and supported features with `curl --version`. HTTP/3 support depends on how curl was built. No special privileges are needed for lab use.

## Important Options

| Option | Purpose |
|---|---|
| `-v` | Verbose output showing connection and headers |
| `-i` | Include response headers in output |
| `-I` | Send HEAD and show only headers |
| `-X METHOD` | Choose the request method |
| `-H "Name: value"` | Add or replace a request header |
| `--data-binary` | Send a body without processing |
| `-c FILE` | Write received cookies to a file |
| `-b FILE` | Send cookies from a file |
| `-L` | Follow redirects |
| `-x URL` | Use a proxy |
| `--http1.1`, `--http2`, `--http3` | Request a specific version |
| `-k` | Disable certificate verification, lab only |
| `--resolve HOST:PORT:IP` | Pin a hostname to an address |
| `-w FORMAT` | Print timing and status information |
| `-o FILE` | Write the body to a file |
| `--compressed` | Ask for compression and decode the response |

## Inspecting a Request and Response

The most useful learning command combines verbose output with a discarded body.

```bash
curl -v http://127.0.0.1:8000/ -o /dev/null
```

Purpose: verbose mode prints name resolution, connection setup, the request lines, and the response headers. `-o /dev/null` discards the body so the output stays readable.

Prerequisites: curl and a local server on port 8000.

Expected output is illustrative: lines such as `Trying 127.0.0.1:8000`, `Connected to 127.0.0.1`, `GET / HTTP/1.1`, `Host: 127.0.0.1:8000`, and `HTTP/1.0 200 OK`.

Security implications: the same detail is available to attackers during reconnaissance. Remove version banners and unnecessary headers from production services.

Common errors: a connection refused error means nothing is listening. Check the local server.

Verification: run `curl -I` and confirm the headers match.

## Testing Methods

```bash
for m in GET HEAD OPTIONS POST PUT DELETE TRACE; do
  printf '%s ' "$m"
  curl -s -o /dev/null -w '%{http_code}\n' -X "$m" \
    http://127.0.0.1:8000/resource
done
```

Purpose: the loop sends each method and prints the status. This reveals which methods a local server accepts. See [[HTTP-Methods]].

Prerequisites: curl and a local server.

Expected output is illustrative: `GET 200`, `HEAD 200`, `OPTIONS 200`, `POST 405`, `PUT 405`, and so on.

Security implications: unused methods should return 405. A method that works unexpectedly may need authorization.

Verification: compare results before and after server hardening.

## Viewing and Setting Headers

```bash
curl -i http://127.0.0.1:8000/ \
  -H "Accept: application/json" \
  -H "X-Lab-Test: demo"
```

Purpose: `-i` prints response headers. Each `-H` adds a request header. This shows how request headers influence responses.

Prerequisites: curl and a local server.

Expected output is illustrative: response headers including `Content-Type` and possibly `Vary`.

Security implications: verify that security headers such as `X-Content-Type-Options` and `Cache-Control` appear on every response. See [[HTTP-Headers]].

Common errors: a header without a colon causes curl to fail.

Verification: use `-v` to see the exact request headers curl sent.

## Cookies and Sessions

```bash
curl -c lab-jar.txt -s -o /dev/null -D - \
  -X POST http://127.0.0.1:8000/login
curl -b lab-jar.txt -s http://127.0.0.1:8000/account
```

Purpose: `-c` saves cookies after login and `-b` sends them later. This simulates a browser session. See [[Cookies-and-Sessions-HTTP]].

Prerequisites: curl and a local login route.

Expected output is illustrative: a Set-Cookie header, then the account page.

Security implications: inspect the jar for Secure, HttpOnly, and SameSite flags. Avoid writing real session cookies to disk.

Common errors: a 401 on the account route means the cookie was not saved or was invalid.

Verification: print the jar file and check attributes.

## Redirects

```bash
curl -s -D - -o /dev/null http://127.0.0.1:8000/old
curl -L -w 'final=%{url_effective} status=%{http_code}\n' \
  -o /dev/null http://127.0.0.1:8000/old
```

Purpose: the first command shows the redirect without following it. The second follows it and prints the final URL and status. See [[HTTP-Redirects]].

Prerequisites: curl and a local redirect route.

Expected output is illustrative: `302` with a Location header, then `final=http://127.0.0.1:8000/new status=200`.

Security implications: check every hop for HTTPS and validate redirect targets in your applications.

Verification: use `-v` with `-L` to see each hop.

## HTTP Versions and TLS

```bash
curl -v --http1.1 https://www.example.com/ -o /dev/null
curl -v --http2 https://www.example.com/ -o /dev/null
```

Purpose: these commands negotiate specific HTTP versions. Verbose output shows the ALPN result. See [[HTTP-History-and-Versions]] and [[HTTP-2]].

Prerequisites: curl built with HTTP/2 support and access to a site you may query.

Expected output is illustrative: `ALPN, server accepted to use h2` for the second command.

Security implications: verify that security headers are consistent across versions.

Common errors: if the server does not support a version, curl falls back. Read the ALPN line to confirm what was used.

Verification: compare headers from both commands.

```bash
curl -v --tlsv1.2 --tls-max 1.3 https://www.example.com/ -o /dev/null
```

Purpose: this constrains the TLS version range. Verbose output shows the negotiated version and cipher suite. Do not use `-k` outside a lab, because it disables certificate validation. See [[TCP-and-TLS-Connection]].

## Timing and Performance

```bash
curl -s -o /dev/null -w \
  'dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} total=%{time_total}\n' \
  https://www.example.com/
```

Purpose: the write-out format prints timing stages. This helps identify where latency occurs in the request journey. See [[Browser-Request-Journey]].

Prerequisites: curl and network access.

Expected output is illustrative: `dns=0.010 connect=0.020 tls=0.060 total=0.140` in seconds.

Security implications: unusual timing differences between known and unknown users can reveal information through side channels.

Verification: run several times and compare medians.

## Proxies

```bash
curl -v -x http://127.0.0.1:8888 \
  -H "X-Forwarded-For: 203.0.113.9" \
  http://127.0.0.1:8000/whoami -o /dev/null
```

Purpose: `-x` sends the request through a local forward proxy. The crafted header tests whether the proxy overwrites client values. See [[HTTP-Proxy-Behavior]].

Prerequisites: a lab proxy on port 8888 and a backend that echoes headers.

Expected output is illustrative: the backend should see the real address, not the forged one.

Security implications: never route real credentials through an untrusted proxy.

Verification: compare direct and proxied requests.

## Security Analysis of Tool Use

curl is powerful and can expose secrets if used carelessly.

- Command line arguments may be visible in process listings and saved in shell history. Do not place real tokens in commands.
- The `-k` flag disables certificate validation and enables man-in-the-middle attacks. Use it only with a lab certificate you control.
- Redirect following with `-L` can send credentials to another origin if you supply them in headers. Check each hop.
- Sending crafted requests to shared systems can affect other users. Use localhost or authorized targets.
- Output may contain sensitive data. Store it carefully and clean up files.

> [!warning]+ Treat curl output as untrusted data
>
> Response bodies and headers come from a remote system. Do not execute them as shell commands without inspection.

Limitations include output readability for binary data and the lack of a rendering engine. curl shows one exchange at a time; it does not execute JavaScript or load subresources automatically.

## Verification Checklist

1. Confirm the target is a lab host or an authorized system.
2. Check the negotiated HTTP and TLS versions with `-v`.
3. Inspect response headers for security directives.
4. Test methods and confirm unused ones are rejected.
5. Verify cookies carry protective attributes.
6. Check redirect targets and HTTPS usage.
7. Remove any cookie jar files after the lab.

## Common Errors

- Connection refused: no service is listening on the target port.
- Certificate verification failed: the chain or hostname is wrong. Fix trust settings rather than using `-k` in production checks.
- 405 Method Not Allowed: the method is not accepted on that path.
- Empty output with `-I`: some servers return no headers for HEAD. Use `-i` with GET.
- HTTP/3 unsupported: curl was built without QUIC support.

## Advanced Usage

Use `--resolve` to pin a hostname to a lab address without editing DNS. Use `--write-out` with custom variables to collect structured measurements. Combine curl with a local intercepting proxy to capture exact bytes. Use a configuration file with `-K` for complex repeated requests, but protect it if it contains secrets.

For automation, prefer scripting libraries when many requests are needed, but keep curl for quick verification because its output is easy to read. See [[HTTP-Analysis-with-Python-Requests]].

## Common Misconceptions

- Misconception: curl is a browser. Correction: it is a transfer tool without rendering or script execution.
- Misconception: `-I` is identical to GET without a body. Correction: it sends HEAD, and some servers behave differently.
- Misconception: `-k` is harmless in a lab. Correction: it normalizes ignoring certificate errors, a habit that is dangerous in production.
- Misconception: curl follows redirects by default. Correction: it does not unless `-L` is used.

## Worked Scenario: Building a Repeatable curl Audit

An engineer creates a small audit script for a lab service. The script runs a fixed set of curl commands and stores the output with a date stamp. The first command uses verbose mode to record the negotiated HTTP and TLS versions. The engineer reads the ALPN line and the TLS version line rather than assuming a version.

The second command saves all response headers for the home page. The engineer checks for Content-Type with a charset, nosniff, a cache directive, a referrer policy, and a Content Security Policy. The third command repeats the header request for a 404 path and a redirect, because headers are often missing on those paths.

The fourth command cycles through methods with a loop and prints status codes. Unused methods should return 405. The fifth command sends a crafted forwarding header through the configured proxy and checks what the backend receives. The sixth command tests the cookie jar after login and prints the Set-Cookie attributes.

The seventh command uses write-out variables to record timing stages. The engineer stores several samples and compares medians rather than single runs. A sudden change in the TLS stage may indicate a configuration change or an interception point.

The engineer labels all output as illustrative lab evidence and avoids storing real credentials in the script. Tokens are read from a protected file at runtime and never echoed. Each command includes a comment explaining what it checks and what result is expected.

After a server change, the script is rerun and the new output is compared with the baseline. A missing header or a changed status is investigated before release. The engineer also keeps a separate raw-socket script for framing tests, because curl normalizes input and cannot express every malformed message.

This scenario shows how curl becomes a verification tool rather than an ad hoc command. A repeatable audit with clear expectations catches regressions that functional tests miss, and the stored evidence makes review possible.

## Extending curl for Deeper Analysis

Once the basic commands are comfortable, curl can support deeper investigation. The `--trace-ascii` option writes a detailed trace of the exchange, including timing markers for each phase. This is useful when a connection behaves oddly and verbose output is not enough. Use it only on lab traffic because the trace can include headers and bodies with sensitive data.

The `--request-target` option lets you send a crafted request target without curl interpreting it as a URL. This helps when testing path parsing and encoded characters on your own server. The `--path-as-is` option prevents curl from normalizing dot segments in a path, which is useful when testing traversal defenses. Both options deliberately bypass client-side safety behavior, so they belong in a lab.

For header testing, `--header` with an empty value can remove a header curl would normally add. This lets you observe how a server behaves when a field is absent. Repeating a header with different values tests how the server handles duplicates. The lab record should note the exact command, because small differences in quoting can change the bytes sent.

curl can also upload files and set form fields, which is useful for testing upload handling. Combine it with a local file containing known content and verify what the server stored. Check that the declared content type does not control how the server processes the file.

Finally, consider output handling. Redirect curl output to a file rather than pasting it into a document that others can read. Strip cookies and tokens before sharing. Label any captured output as illustrative unless it was actually recorded, and include the date and client version. These habits make curl evidence trustworthy and prevent accidental disclosure during collaboration.

## Combining curl with a Local Intercepting Proxy

For deeper study, curl can send traffic through a local intercepting proxy. Set `-x http://127.0.0.1:8080` and the tool displays the exact request. For HTTPS, install the proxy's certificate only in a lab trust store and pass the CA bundle with the appropriate curl option. This lets you observe TLS-protected messages without disabling verification against an unknown certificate.

The combination is useful for comparing what different clients send. A browser request contains many headers and subresource requests. A curl request contains only what you specify. Seeing both in the same proxy makes the differences clear and explains why server behavior can vary by client. It also helps verify that a proxy adds or removes the headers you expect.

Keep the lab isolated. Use a dedicated proxy profile, bind it to localhost, and remove the certificate after the session. Never point an intercepting proxy at a production service or at traffic belonging to other users. Record the observed request lines as illustrative evidence, including the client version and the date, so the record can be reproduced later.

## Summary

curl exposes HTTP details that browsers hide. Use verbose mode to inspect connections and headers, options to control methods and versions, cookie jars to simulate sessions, and write-out variables to measure timing. Keep all tests on lab hosts, avoid real secrets in commands, and never disable certificate validation outside a controlled environment. The next note covers the same analysis with Python requests.

## References

- [curl documentation](https://curl.se/docs/manpage.html) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
- [curl: Everything curl](https://everything.curl.dev/) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
- [HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — RFC 9110 — RFC Editor. Accessed 2026-11-26.
- [Hypertext Transfer Protocol — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — RFC 9112 — RFC Editor. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [MDN Web Docs: HTTP headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers) — Mozilla. Accessed 2026-11-26.
- [OpenSSL documentation](https://docs.openssl.org/) — The OpenSSL Project. Accessed 2026-11-26.
