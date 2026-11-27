---
title: Python HTTP Header Checker Guide
module: References and Resources
category: Cheat Sheets
resource_type: script
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - python
  - http
  - headers
  - script
url: https://datatracker.ietf.org/doc/html/rfc9110
related_modules:
  - 15-References-and-Resources/Documentation
  - 07-Web-Security/Web-Fundamentals
  - 05-Linux-and-Ethical-Hacking-Tools/Web-Security-Tools
---

# Python HTTP Header Checker Guide

> [!info]+ Key idea
>
> This guide builds a script that requests a page from an authorized local web server and reports which security response headers are present, using the Python standard library.

> [!warning]+ Validation status
>
> Code in this guide is NOT_TESTED. It was not executed in this environment. All example responses are illustrative. Check only servers you own or have written permission to test.

---

## Purpose

HTTP response headers carry instructions from a server to a browser. Some headers restrict what a browser may do and can reduce the impact of common web vulnerabilities. A header checker records which of those headers a server sent.

The script sends one request per target, reads the response headers, and writes a CSV row for each checked header. It does not exploit anything. It does not attempt to bypass a control.

Header concepts are covered in `07-Web-Security/Web-Fundamentals/`. The OWASP Secure Headers Project is the reference list used here. RFC 9110 defines HTTP semantics and header field rules.

---

## Script Workflow

```mermaid
flowchart TD
  A["Confirm authorization"] --> B["Restrict target to loopback"]
  B --> C["Send one GET request"]
  C --> D["Compare response headers to list"]
  D --> E["Write one CSV row per header"]
```

The diagram shows that authorization and target checks happen before the request. The comparison is read-only. A redirect is not followed.

---

## Prerequisites

- Python 3.8 or newer.
- A local web server you control, such as one started with `python3 -m http.server` or a small custom server.
- Knowledge of whether the target uses HTTP or HTTPS. The script verifies TLS certificates by default.
- Written permission for the target if it is not your own machine.
- Understanding that a missing header is not automatically a vulnerability. Context matters.

The example target is `http://127.0.0.1:8000/`, which is the loopback address and safe for lab use.

---

## Dependencies and Installation

No third-party packages are required. The script imports `argparse`, `csv`, `datetime`, `ssl`, `sys`, and `urllib.request`.

Save the code as `lab_header_check.py`.

```bash
mkdir -p ~/lab/headers && cd ~/lab/headers
```

---

## Complete Code

```python
#!/usr/bin/env python3
"""Check security response headers on an authorized lab server."""
import argparse
import csv
import datetime
import ssl
import sys
import urllib.error
import urllib.request

CHECK_HEADERS = [
    "Strict-Transport-Security",
    "Content-Security-Policy",
    "X-Content-Type-Options",
    "X-Frame-Options",
    "Referrer-Policy",
    "Cache-Control",
    "Permissions-Policy",
    "X-XSS-Protection",
]


class NoRedirect(urllib.request.HTTPRedirectHandler):
    """Keep the original response instead of following redirects."""
    def redirect_request(self, req, fp, code, msg, headers, newurl):
        return None


def fetch(url, timeout):
    """Return status and headers for one URL."""
    opener = urllib.request.build_opener(NoRedirect)
    request = urllib.request.Request(url, method="GET",
                                     headers={"User-Agent": "LabHeaderCheck/1.0"})
    context = ssl.create_default_context()
    with opener.open(request, timeout=timeout, context=context) as response:
        return response.status, dict(response.headers.items())


def main():
    parser = argparse.ArgumentParser(description="Authorized lab header checker")
    parser.add_argument("url", help="URL on a server you own or may test")
    parser.add_argument("--timeout", type=float, default=5.0,
                        help="request timeout in seconds")
    parser.add_argument("--lab-confirm", action="store_true",
                        help="required confirmation of authorization")
    parser.add_argument("--output", default="headers.csv", help="CSV output path")
    args = parser.parse_args()

    if not args.lab_confirm:
        parser.error("pass --lab-confirm only for servers you own or may test")
    if not args.url.startswith(("http://127.0.0.1", "http://localhost",
                                "https://127.0.0.1", "https://localhost")):
        parser.error("this teaching script accepts only local loopback targets")

    try:
        status, headers = fetch(args.url, args.timeout)
    except (urllib.error.URLError, OSError, ssl.SSLError) as error:
        print("Request failed: {}".format(error), file=sys.stderr)
        return 2

    checked_at = datetime.datetime.now(datetime.timezone.utc).isoformat()
    with open(args.output, "w", newline="", encoding="utf-8") as handle:
        writer = csv.writer(handle)
        writer.writerow(["url", "checked_at_utc", "status", "header",
                         "present", "value"])
        for name in CHECK_HEADERS:
            value = headers.get(name, "")
            writer.writerow([args.url, checked_at, status, name,
                             "yes" if value else "no", value])

    print("url={} status={} output={}".format(args.url, status, args.output))
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

---

## Code Explanation

`CHECK_HEADERS` lists the response headers of interest. `Strict-Transport-Security`, shortened to HSTS, tells browsers to use HTTPS. `Content-Security-Policy`, shortened to CSP, restricts resource sources. `X-Content-Type-Options` prevents MIME sniffing. `X-Frame-Options` limits framing. `Referrer-Policy` controls referrer information. `Cache-Control` controls caching. `Permissions-Policy` restricts browser features. `X-XSS-Protection` is a legacy header and is included only so the report can note its absence or presence.

`NoRedirect` overrides the redirect handler. Returning `None` means the original response is kept. Without this, a redirect to another host could be followed silently.

`fetch` builds an opener with that handler, creates a `GET` request with a fixed user agent, and creates a default SSL context. `ssl.create_default_context()` enables certificate verification. The response status and headers are returned as a tuple.

The `main` function requires `--lab-confirm` and restricts targets to the loopback addresses. This guard keeps the teaching script inside a lab. It is a safety aid, not permission.

Errors from `urllib` or SSL are caught and reported. The CSV contains one row per checked header, with `present` set to `yes` or `no`. The value is recorded verbatim but should be treated as untrusted text.

---

## Execution

Start a simple lab server in one terminal.

```bash
cd ~/lab/headers && python3 -m http.server 8000 --bind 127.0.0.1
```

In a second terminal, run the checker.

```bash
python3 lab_header_check.py http://127.0.0.1:8000/ --lab-confirm --output headers.csv
```

The built-in server emits few security headers, so most rows will show `no`. That is a useful negative test. For a positive test, use a server you configured to send the headers.

---

## Output Format

The console prints one line.

```text
url=http://127.0.0.1:8000/ status=200 output=headers.csv
```

The CSV has this shape.

```csv
url,checked_at_utc,status,header,present,value
http://127.0.0.1:8000/,2026-11-01T09:30:00+00:00,200,Strict-Transport-Security,no,
http://127.0.0.1:8000/,2026-11-01T09:30:00+00:00,200,Content-Security-Policy,no,
http://127.0.0.1:8000/,2026-11-01T09:30:00+00:00,200,X-Content-Type-Options,no,
```

These rows are illustrative synthetic data. The timestamp format comes from Python's `isoformat` method with UTC time zone.

HSTS applies only to HTTPS responses. A missing HSTS header on a plain HTTP lab server is expected, not a defect. Record the scheme beside every result.

---

## Error Handling

The script handles missing confirmation and out-of-scope targets with `argparse` errors before any request. Network, timeout, and TLS errors are caught and printed to standard error with exit code 2.

Common failures are listed below.

| Failure | Cause | Response |
|---|---|---|
| Connection refused | Server not running | Start the lab server and retry |
| TLS certificate error | Self-signed certificate | Use a locally trusted certificate or plain HTTP in the lab |
| Every header shows `no` | Server sends no security headers | Confirm with a positive test server |
| Redirect target lost | Server redirects | The checker intentionally keeps the original response |
| Empty CSV | Request failed | Read the error message before inspecting output |

Do not disable TLS verification to make an error disappear. If you need a trusted local certificate, configure one in the lab.

---

## Security Considerations

- The loopback restriction prevents accidental scanning of third parties. Do not remove it for a beginner exercise.
- Certificates are verified by default. Keep that behavior.
- Do not send credentials, cookies, or Authorization headers. The script sends only a user agent.
- Responses are untrusted data. Do not evaluate header values as code or pass them to a shell.
- Repeated requests can look like scanning. Keep the request count low and notify the server owner.
- A header can be present but incorrectly configured. The script reports presence, not correctness.
- Some headers only matter over HTTPS. Interpret results in context.

---

## API Limits

The script uses no external API and needs no key. It makes one HTTP request per run. There is no published rate limit in the tool itself, but the server owner may set one. Do not loop the script rapidly against a shared service.

If you extend the tool to use a scanning service, load any key from an environment variable such as `HEADER_API_KEY` and follow that provider's terms and rate limits.

---

## Limitations

The script checks a fixed list of headers on one URL. It does not follow redirects, does not test multiple pages, and does not evaluate whether a header value is correct. A present but weak CSP is reported the same as a strong CSP.

It accepts only loopback targets in this version. That keeps the teaching example safe but limits real use. Extend the target guard only after you have written authorization and a scope document.

It does not check request headers, cookies, TLS versions, or cipher suites. Those require different tools.

---

## Testing Method

Validation is NOT_TESTED in this environment. To test the checker in your lab, follow these steps.

First, confirm the script rejects requests without confirmation.

```bash
python3 lab_header_check.py http://127.0.0.1:8000/
```

It must stop with an `argparse` error and make no request.

Second, confirm it rejects a non-loopback target.

```bash
python3 lab_header_check.py http://192.0.2.10/ --lab-confirm
```

It must stop before connecting.

Third, start the built-in server as shown above and run the checker. The CSV must contain eight rows, one per checked header, and the status should be 200.

Fourth, create a positive test server with a small script that sends one header.

```python
from http.server import BaseHTTPRequestHandler, HTTPServer


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.send_header("Content-Type", "text/plain")
        self.send_header("X-Content-Type-Options", "nosniff")
        self.end_headers()
        self.wfile.write(b"lab")


HTTPServer(("127.0.0.1", 8010), Handler).serve_forever()
```

Run it, then check `http://127.0.0.1:8010/`. The `X-Content-Type-Options` row must show `yes` with value `nosniff`. Record the Python version and date in your lab notes.

---

## Interpretation Guide

Read the CSV one header at a time and keep the scheme in mind.

A missing HSTS header on `http://localhost` is expected. HSTS only applies to HTTPS. Do not report it as a defect on a plain HTTP lab server. Check the HTTPS version of the same service before drawing a conclusion.

A present `X-Content-Type-Options` with value `nosniff` is a simple, low-risk setting. A missing value is a note, not an incident. The header reduces a class of browser mistakes but does not stop a server from sending a wrong content type.

CSP needs careful reading. The presence of a policy says very little. A policy that allows scripts from any source offers little protection. This script records the raw value, so a human must assess it against the application's needs.

`X-Frame-Options` and the framing directives in CSP overlap. A modern application often uses the CSP directive. Treat a missing legacy header as context rather than an automatic failure.

`Referrer-Policy` and `Cache-Control` depend on the application. A cached response may be intentional for a static page and harmful for a private page. Ask what the page does before writing a recommendation.

The legacy `X-XSS-Protection` header is included for completeness. Modern guidance does not treat it as a primary defense. A missing value should not drive a fix on its own.

Finally, remember that one response is one observation. Headers can differ by path, by user agent, and by authentication state. The report should say exactly which URL was checked at which time.

---

## Related Notes

- [[HTTP-Headers-Cheat-Sheet]] for header syntax and meaning.
- [[CSP-Cheat-Sheet]] for policy details.
- [[Python-DNS-Lookup-Utility]] for another standard-library network script pattern.
- Path text: `07-Web-Security/Web-Fundamentals/`, `05-Linux-and-Ethical-Hacking-Tools/Web-Security-Tools/`.

---

## References

- RFC 9110, HTTP Semantics, June 2022. https://datatracker.ietf.org/doc/html/rfc9110 — Accessed 2026-11-27.
- OWASP Secure Headers Project, official project page. https://owasp.org/www-project-secure-headers/ — Accessed 2026-11-27.
- Python `urllib.request` documentation. https://docs.python.org/3/library/urllib.request.html — status REVIEW_REQUIRED, not fetched during this pass.
- Python `ssl` documentation. https://docs.python.org/3/library/ssl.html — status REVIEW_REQUIRED, not fetched during this pass.
