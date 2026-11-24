---
title: SQLMap Request Files
aliases:
  - SQLMap Raw Request
  - Request-Files
tags:
  - web-security
  - sqlmap
  - practical
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SQLMap Request Files

> [!info]+ Key idea
>
> A request file is a saved raw HTTP exchange that SQLMap loads with `-r`. It preserves cookies, headers, method, and body exactly as a proxy captured them, which makes it the most reliable way to test an authenticated or unusual request from a local lab application.

## Why use a saved request

Supplying only a URL with `-u` loses information. A real request may carry a session cookie, a CSRF token, a custom header, a JSON body, or a non-default method. Reconstructing all of that through command-line flags is tedious and error prone. Saving the exact request from a proxy and giving it to SQLMap preserves the original context.

The workflow is simple: browse the local vulnerable application through [[Proxy-ZAP|ZAP]], find the request that contains the parameter of interest, copy the raw request text into a file, and pass that file to SQLMap with `-r`. SQLMap parses it into a request object with parameters in their correct places.

> [!warning]+ Authorized use only
>
> A saved request may contain a valid session cookie for the lab application. Treat the file as a credential-bearing artefact, keep it in a protected local directory, and delete it during cleanup. Never use a captured request for a public or third-party system.

## Obtaining a raw request

Most intercepting proxies offer a "copy as raw request" or equivalent action on a message. The saved text is an HTTP request with a request line, headers, a blank line, and an optional body. A minimal illustrative shape is:

```text
GET /vulnerabilities/sqli/?id=1 HTTP/1.1
Host: 127.0.0.1
Cookie: lab-session=local-dummy-value
User-Agent: lab-browser
Accept: text/html
```

This example is a structural illustration only. Use the real request captured from the local application; do not copy token values from a tutorial.

For HTTPS targets, add `--force-ssl` if the saved request does not already indicate TLS, or append the port to the Host header as described in the official usage documentation.

## Running SQLMap with a request file

```bash
# Test the exact saved request
python3 sqlmap.py -r /tmp/lab-request.txt --batch

# Show payloads while testing
python3 sqlmap.py -r /tmp/lab-request.txt -v 3 --batch

# Log all traffic for the lab report
python3 sqlmap.py -r /tmp/lab-request.txt -t /tmp/sqlmap-traffic.log --batch
```

Explanation:

- `-r` loads the request. SQLMap parses parameters from the query string, body, and cookies according to `--level`.
- `-v 3` prints injected payloads, which is the best setting for learning.
- `-t` records all HTTP traffic to a file, which can be attached to a lab report after redaction.

If the request body uses a non-default separator, `--param-del` sets it. If cookies use a different separator, `--cookie-del` sets it. `--skip-urlencode` sends payloads without URL encoding for servers that require raw values. `--force-ssl` forces HTTPS.

## Cookie handling with request files

SQLMap automatically uses `Set-Cookie` values from responses in later requests and tests those values for injection when `--level` is 2 or higher. `--drop-set-cookie` disables that behaviour. `--load-cookies` reads a Netscape-format cookie file, and `--live-cookies` rereads a file before each request to pick up rotating values.

```bash
python3 sqlmap.py -r /tmp/lab-request.txt \
  --level=2 \
  --drop-set-cookie \
  --batch
```

Use `--drop-set-cookie` when the application issues cookies that would destroy the session during testing. See [[Cookies-and-Headers]].

## Request files from proxy logs

`-l` reads a Burp or WebScarab proxy log and treats the requests in it as targets. `--scope` filters which hosts from the log are used, with a Python regular expression. This is convenient when many requests were captured during browsing.

```bash
python3 sqlmap.py -l /tmp/proxy.log \
  --scope='127\.0\.0\.1' \
  --batch
```

The scope expression is illustrative. Keep it anchored to the local lab host so no captured third-party request is tested.

## Bulk target files

`-m` reads a file containing many targets, one per line. The official documentation shows that path parameters can be marked with an asterisk to indicate the injectable position. Use bulk mode only with local lab URLs.

## Common errors

A request file with no trailing blank line before the body may be parsed incorrectly. Check the raw text.

A saved request from a browser may contain compression or encoding headers that no longer match the body after editing. Remove stale `Content-Length` and encoding headers when modifying a captured request manually.

Authentication fails during the run means the cookie expired. Use `--safe-url` and `--safe-freq` to keep the session alive, or re-authenticate and save a fresh request.

No parameters are found means the request has no testable values at the current `--level`; increase the level or add `--forms`.

Requests go to the wrong host means the Host header in the file does not match the destination; check it carefully.

## Verification

Before a long run:

Open the file and confirm the method, path, Host, cookies, and body are correct.

Confirm the target parameter is present and has its original value.

Send the request once through the proxy to confirm it still returns the expected page.

Start SQLMap with `-v 4` briefly to see the exact requests it generates from the file.

Check that the session remains valid during the first few requests.

## Redaction and cleanup

A saved request can contain a session cookie or a CSRF token. Do not attach the raw file to a report without redacting those values. Store request files in a temporary lab directory with restricted permissions. Delete them at the end of the exercise along with SQLMap output containing dumped data.

## Summary

A request file is the faithful way to hand a real HTTP exchange to SQLMap. Capture it from a local lab proxy with ZAP, pass it with `-r`, adjust cookie and encoding options only as needed, verify the parsed request with verbose output, and treat the file as sensitive because it may contain a live lab session.

## Capturing a clean request

The quality of a request file determines the quality of the scan. A clean capture has a correct request line, headers that match the target, a blank line separating headers from body, and a body whose length matches its `Content-Length` header. Copying a request from a proxy usually preserves all of this. Editing it by hand can break it.

Before scanning, open the file and check it line by line. Confirm the Host header matches the lab application. Confirm the cookie is the one from the current session. Confirm the parameter of interest is present with its original value. If the request used HTTPS, plan to add `--force-ssl` or adjust the Host header as documented.

## A practical example of request evolution

A learner might first capture a GET request with a query parameter. After observing that the application rejects requests without a cookie, they add `--cookie` to SQLMap. Later they discover that the application uses POST for the actual query, so they capture a second request and use `-r` instead. Finally they find that a CSRF token is required and add `--csrf-token` and `--csrf-url`. Each step is driven by evidence from the proxy, not by guessing flags. This is the normal learning path.

## Saving requests from different sources

ZAP can copy a request as raw text from its message view. A proxy log can be used with `-l` and filtered with `--scope`. A browser's developer tools can copy a request as cURL, which is not the same as a raw HTTP request and must be converted before use with `-r`. Burp Suite can save a request from the proxy or repeater. Use the format SQLMap expects: request line, headers, blank line, body.

## Bulk files and target markers

`-m` reads a file of targets. The official usage documentation shows that a path parameter can be marked with an asterisk to indicate where injection should be attempted. This is useful for REST-style URLs such as `/api/item/1`. Keep bulk files limited to local lab hosts and avoid mixing third-party addresses into a scan accidentally.

## Request files and sessions

A request file freezes the session at capture time. If the lab application rotates tokens rapidly, the file becomes stale quickly. Use `--live-cookies` with an externally maintained cookie file, or recapture and restart with a retained SQLMap session. Do not assume a request captured an hour ago is still valid.

## Encoding and body details

If the body is form-encoded, SQLMap parses it using the `&` separator by default. `--param-del` changes that. If the body is JSON, SQLMap parses JSON properties when the content type and structure are recognised. If the server requires raw unencoded values, `--skip-urlencode` helps. Chunked encoding is available with `--chunked`. Each of these is a response to an observed mismatch, not a general improvement, and should be applied one at a time.

## Troubleshooting request files

No parameters found means the file was not parsed as expected. Check the blank line and the body.

Requests go to the wrong host means the Host header or URL is wrong.

Every request returns a login page means the cookie is stale.

The server reports a bad request means a header such as `Content-Length` or `Content-Encoding` no longer matches the edited body.

Payloads appear URL encoded when the server wants raw values means `--skip-urlencode` is needed.

## Redaction and cleanup

A saved request is sensitive. Redact cookies and tokens before attaching it to a report. Store it in a temporary lab directory. Delete it, along with traffic logs and SQLMap output, at the end of the exercise.

## Understanding what SQLMap does with a saved request

When SQLMap loads a request with `-r`, it does not simply replay the bytes. It parses them into a structured object: a method, a path, a set of headers, cookies, and parameters in their respective places. Each parameter becomes a target for payload generation according to the configured level. This distinction explains why a malformed request file can produce a scan that runs but tests nothing. The tool may successfully send requests while silently failing to identify any testable parameter.

A useful diagnostic is to run briefly with verbosity 4. The generated requests show which parameters were mutated. If none of them contain SQL syntax, the parser did not recognise a testable parameter, and the problem is in the request file or level setting rather than in the application.

## Handling form and JSON bodies

Form-encoded bodies use `&` to separate pairs and `=` between name and value. SQLMap recognises this by default. An application that uses a different separator needs `--param-del`. A JSON body requires the content type to be recognised; SQLMap then treats JSON properties as parameters. If the application expects raw, unencoded values in a JSON field, `--skip-urlencode` may be required.

A multipart file upload is a different case. SQLMap can test parameters in multipart bodies, but a file field is not a normal parameter. Test the text fields rather than the file content in a lab exercise.

## Cookies, tokens, and session state

A saved request captures a moment in time. If the lab application rotates session identifiers or anti-CSRF tokens on each response, the captured values become stale after one use. Options `--live-cookies`, `--load-cookies`, `--csrf-token`, and `--csrf-url` exist to keep values current. Each requires an understanding of where the value originates, which is best obtained by watching the login flow in a proxy.

`--drop-set-cookie` prevents SQLMap from adopting new cookies from responses. Use it when a test response issues a cookie that would end the session. Otherwise the tool faithfully adopts it and subsequent requests may be unauthenticated.

## Building a small library of lab requests

A productive lab habit is to keep a directory of saved requests, one for each endpoint of the local application, with descriptive filenames and a short note describing what each does. Store them locally and delete them at cleanup. When investigating a suspected vulnerability, choose the relevant request rather than reconstructing one from command-line flags. This reduces errors and makes repeated tests comparable.

## Bulk mode and target derivation

`-m` reads many targets from a file. `--openapi` derives targets from a local specification, which is useful for an API lab. `--crawl` discovers links from a starting URL. In all three cases the resulting targets should be checked against the intended scope before scanning. A specification may include endpoints that delete data; a crawler may follow a logout link. Keep the target set local and bounded.

## Troubleshooting request files systematically

If the scan reports no parameters, check the blank line between headers and body. If the target seems unreachable, check the Host header. If every response is a login page, check the cookie. If the server returns a bad request error, check `Content-Length` and encoding headers after editing. If payloads are encoded unexpectedly, check `--skip-urlencode`. Work through these in order and verify each with a traffic log.

## Redaction before sharing

A saved request is effectively a credential in a lab. Before including one in a report, replace cookie values and tokens with a descriptive word. Keep the redacted copy separate from the working file. Never paste a live lab session into a shared document, even a private one, because habits formed in the lab carry into professional work.

## Final lab checklist

Before scanning, read the saved request line by line: method, path, Host, cookie, content type, blank line, body. Confirm the target parameter is present. Confirm the file came from the current lab session. Run briefly with verbosity 4 and verify the generated requests match the original apart from the injected values. Redact cookies before sharing any excerpt and delete the file at cleanup. A few minutes spent on the request file prevents most of the confusing failures described in this note.

## Verification mindset for SQLMap work

Every SQLMap exercise should end with a short, explicit verification record. The first element is a positive control: a deliberately vulnerable local page that must produce the expected result with the chosen settings. If the positive control fails, the configuration is broken and every other result from that run is unreliable. The second element is a negative control: a harmless page with dynamic content that should produce no finding. If it does, the comparator markers are unsuitable for the application. The third element is a manual replay of the exact payload through a proxy, confirming that the observed signal follows the logical condition and is not produced by randomness, reflection, caching, or rate limiting.

The fourth element is session hygiene. After any change to the application, rerun with a fresh session so stored answers cannot mask the new state. The fifth is an honest coverage statement naming the parameters, places, techniques, and endpoints that were actually tested, together with those that were not. A clean result supported by these five elements is meaningful; a clean result without them is only an absence of output.

This discipline applies whether the note you are reading is about a technique family, a command option, or a troubleshooting procedure. The tool automates a pipeline of inferences, and each inference can fail silently. Verification is how a tester converts the tool's output into a claim that another person can check. Record the command, the payload, the response, the manual replay, and the conclusion, and keep the evidence in a protected local directory until the lab is cleaned up.
## References

- [SQLMap Usage Wiki](https://github.com/sqlmapproject/sqlmap/wiki/Usage) â€” SQLMap developers, revised 2026. Accessed 2026-11-25.
- [ZAP Desktop User Guide](https://www.zaproxy.org/docs/desktop/) â€” ZAP Dev Team, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) â€” OWASP, current. Accessed 2026-11-25.
