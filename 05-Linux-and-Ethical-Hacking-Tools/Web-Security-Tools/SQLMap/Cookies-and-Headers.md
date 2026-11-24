---
title: Cookies and Headers in SQLMap
aliases:
  - SQLMap Cookies and Headers
  - Cookies-and-Headers
tags:
  - web-security
  - sqlmap
  - request
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Cookies and Headers in SQLMap

> [!info]+ Key idea
>
> SQLMap can carry and test cookies, user agents, referers, Host headers, and custom headers. These values matter both for keeping a lab session alive and because applications sometimes concatenate them into SQL, making them genuine injection points.

## Why headers matter

A web application reads many values from an HTTP request, not only the visible form fields. A developer might log the `User-Agent` into a database, use the `Referer` to choose a template, or store a custom header in a session record. If any of those values is concatenated into SQL, it becomes an injection point.

Even when headers are not injectable, they are operationally essential. A request without the right cookie will be redirected to the login page, and every SQLMap probe will then test the login form instead of the target. Correct session handling is a correctness requirement, not a convenience.

> [!warning]+ Authorized use only
>
> Use only dummy cookies and tokens from a local intentionally vulnerable application. Never paste a real session cookie into a command or report. Clear lab sessions during cleanup.

## Cookie options

`--cookie` supplies a cookie header value. Cookie values are separated by semicolons, and SQLMap treats them as parameter sets. `--cookie-del` changes the separator when an application uses something else. `--load-cookies` reads a Netscape or wget format cookie file; `--live-cookies` rereads a file before each request so rotating values stay current. `--drop-set-cookie` tells SQLMap to ignore `Set-Cookie` headers from responses.

```bash
python3 sqlmap.py -u 'http://127.0.0.1/items?id=1' \
  --cookie='lab-session=local-dummy-value' \
  --level=2 \
  --batch
```

Purpose:

- `--cookie` attaches the lab session so requests reach the authenticated area.
- `--level=2` makes SQLMap test cookie values for injection as well as URL parameters.
- Dummy values only; the real value must come from the local application.

By default SQLMap adopts `Set-Cookie` values from responses and uses them in later requests. If both a supplied cookie and a response cookie exist, SQLMap asks which to use; `--batch` picks a default, which is why a teaching run should omit `--batch` and observe the decision.

## User agent and referer

`--user-agent` sets a fixed client string. `--random-agent` chooses one from SQLMap's bundled list for each run. `--referer` sets the Referer header. Both user agent and referer are tested for injection when `--level` is 3 or higher.

```bash
python3 sqlmap.py -u 'http://127.0.0.1/items?id=1' \
  --user-agent='lab-browser' \
  --referer='http://127.0.0.1/' \
  --level=3 \
  --batch
```

A server that rejects unknown user agents will produce confusing results unless a realistic value is supplied. This is a frequent cause of false negatives in lab applications that check the client string.

## Host and arbitrary headers

`--host` sets the Host header, which is tested at level 5. It matters when several applications share an address. `--headers` adds arbitrary headers separated by newlines; the official documentation shows an example with multiple headers. `-H` adds a single header, and `-A` is an alias for the user agent.

```bash
python3 sqlmap.py -r /tmp/lab-request.txt \
  --headers='X-Lab-Token: local-test-value\nAccept-Language: en' \
  --batch
```

The escape sequence is interpreted as a newline in the documented usage, which is why this option is often easier to supply from a configuration file. Check the installed help.

## CSRF tokens

Many applications require an anti-CSRF token on state-changing requests. SQLMap attempts to recognise and handle common token patterns automatically. `--csrf-token` names the parameter holding the token, `--csrf-url` gives a URL from which to fetch a fresh token, `--csrf-method` and `--csrf-data` control that fetch, and `--csrf-retries` sets how many times to retry.

```bash
python3 sqlmap.py -r /tmp/lab-request.txt \
  --csrf-token='csrf_token' \
  --csrf-url='http://127.0.0.1/form' \
  --csrf-retries=3 \
  --batch
```

If token retrieval is unreliable, the scan will repeatedly fail with invalid token responses. Verify by capturing one request through [[Proxy-ZAP|ZAP]] and confirming the token changes as expected.

## Keeping a session alive

Some applications or inspection devices invalidate a session after many suspicious requests. `--safe-url` gives a harmless URL to visit periodically, `--safe-post` supplies POST data for it, `--safe-req` loads such a request from a file, and `--safe-freq` sets how many test requests occur between visits.

```bash
python3 sqlmap.py -r /tmp/lab-request.txt \
  --safe-url='http://127.0.0.1/home' \
  --safe-freq=10 \
  --batch
```

This is useful in a lab application with a short session lifetime. It does not fix a broken authentication configuration; it only reduces expiry during a long run.

## Level determines what is tested

The relationship between `--level` and header testing is important:

Level 2 adds cookies.

Level 3 adds user agent and referer.

Level 5 adds the Host header.

Higher levels also add more payload variations generally. See [[Risk-and-Level]]. A test at level 1 will ignore a genuine injection in a cookie, which is a classic false negative.

## False positives and negatives

An application that echoes a header into the page can make it look injectable even though no query is involved. Confirm by using a database-specific expression and checking that the result is computed, not reflected.

A header injection can be missed when the level is too low, when the application requires an exact header format that SQLMap changes, when a proxy strips the header, or when the session expires. Verify with a proxy capture.

## Verification and remediation

Capture one generated request with `-v 4` and confirm the cookie and header values are present and correct. Replay a payload through a proxy and confirm the header reaches the application.

Remediation requires treating all request data as untrusted: parameterise any query that uses a header or cookie value, validate expected formats, and avoid logging untrusted values into databases with string concatenation.

## Summary

Cookies and headers are both session plumbing and potential injection points. Supply them with `--cookie`, `--user-agent`, `--referer`, `--host`, `--headers`, or a request file, raise `--level` to test them, manage CSRF tokens explicitly, and keep sessions alive with safe URLs. Verify with a proxy and treat captured values as sensitive.

## Treating headers as first-class inputs

A beginner often thinks of a request as a URL plus a form. A proxy view quickly corrects that: a browser sends many headers, and the application can read all of them. A security testing habit worth building is to list every value in a captured request and ask, for each, whether it could reach a database query. This is how cookie and header injection points are found.

The `--level` option encodes the same idea as a testing policy. Level 1 covers the obvious inputs. Level 2 adds cookies, level 3 adds user agent and referer, and level 5 adds Host. Raising the level is not a sign of aggression; it is an expansion of the input set.

## Cookie lifecycle during a scan

Cookies arrive in `Set-Cookie` response headers and are stored by the client. SQLMap mimics this by default: it adopts received cookies and uses them in later requests. That behaviour is useful when the application rotates a session token, but it can be harmful if a test payload causes the application to issue a logout cookie. `--drop-set-cookie` stops adoption, which keeps the original session stable during a test.

When a supplied cookie and a response cookie conflict, SQLMap asks which to use. Interactive runs let the tester decide; `--batch` picks a default. For learning, omit `--batch` once and observe the question, because it reveals how the tool models session state.

`--live-cookies` is for applications whose cookie value changes frequently and is maintained outside SQLMap by another process. `--load-cookies` reads a Netscape format file. Both are advanced lab features and require careful handling of the file containing the value.

## Custom headers and API applications

Modern single-page applications often authenticate with a bearer token in an `Authorization` header. `--headers` can add that header, or a saved request with `-r` preserves it automatically. `--auth-type=Bearer` and `--auth-cred` are an alternative for HTTP-level bearer authentication.

A custom header used for routing, tenancy, or feature selection is also a candidate injection point. If the application uses it to choose a database schema, concatenating it into a query would be especially serious. Test such headers at an appropriate level and verify the result by replay.

## Encoding quirks

Some servers reject standard URL encoded payloads and require raw values. `--skip-urlencode` sends the payload without that encoding. `--skip-xmlencode` does the analogous thing for SOAP or XML bodies. `--chunked` uses chunked transfer encoding for POST requests. These options are responses to observed behaviour, not general improvements. Apply only one at a time and verify with a traffic log.

## CSRF token handling in practice

An anti-CSRF token is a random value tied to a session. SQLMap tries to recognise common field names and extract tokens automatically. Explicit configuration helps when the application uses an unusual name or stores the token in a header.

```bash
python3 sqlmap.py -r /tmp/lab-request.txt \
  --csrf-token='lab_csrf' \
  --csrf-url='http://127.0.0.1/form' \
  --csrf-retries=2 \
  --batch
```

Verify by capturing one token-bearing request through a proxy and confirming that SQLMap's generated requests carry a fresh token rather than a stale copy. A stale token produces a consistent invalid-token response, which the comparator may mistake for a stable false condition.

## Session keepalive

Some applications or protection devices invalidate a session after a run of suspicious requests. `--safe-url` names a benign page, and `--safe-freq` sets how many test requests happen between visits. `--safe-post` and `--safe-req` allow a POST or a full saved request for the benign visit. This keeps the session alive without probing the vulnerable parameter.

## Verification and confirmation

For each header or cookie that SQLMap reports as injectable:

Replay the payload through a proxy with the same cookie.

Check that the value reaches the application, not just reflected in the page.

Use a database-specific expression whose result could not come from reflection.

Send a harmless value and confirm the signal disappears.

Inspect local source if available to confirm the concatenation.

Apply a parameter placeholder and confirm detection stops.

## False results

False positives arise when a header is echoed into the page. False negatives arise when the level is too low, the session expired, the token is stale, or the application requires an exact header format that SQLMap alters. Explicit markers and verbose output resolve most cases.

## Cleanup

Saved requests and traffic logs with cookies are sensitive. Redact them before attaching to a report, store them locally, and delete them at cleanup. Use only lab sessions and dummy values.

## Headers in API security testing

A local single-page application usually talks to an API with a bearer token and JSON bodies. In that environment the interesting inputs are often headers and JSON properties rather than query strings. A request file captured from a proxy preserves them all, and `--level` determines which ones SQLMap actually mutates.

A tenant identifier in a custom header is especially interesting. If the application uses it to choose a database schema by concatenation, injection could cross tenant boundaries. In a lab you can model this with two dummy schemas and a header that selects between them. Test the header explicitly with `-p` or by raising the level, and verify the result by checking which schema was queried.

## Cookie flags and their relationship to injection

A session cookie missing `HttpOnly` or `Secure` is a separate finding that ZAP's passive scanner can detect. It matters here because if a cookie can be stolen through cross-site scripting, an attacker can replay it and perform authenticated injection. The two findings compound. Remediation covers both: set the cookie flags and parameterise the queries.

## Maintaining a stable test environment

Changing headers between runs invalidates comparisons. Keep the user agent, accept language, and host header identical when comparing before and after a fix. A test that changes both the application code and the request headers cannot show which change caused the difference.

## Limitations of header testing

SQLMap cannot test a header that the application never reads. If a custom header is ignored, no signal will appear and the tester may wrongly conclude it is safe. Check the application's behaviour by changing the header manually and observing a response difference before including it in the test set.

Headers that must be signed or encrypted cannot be mutated meaningfully without recomputing the signature. `--eval` can recalculate dependent values before each request, but the official documentation notes that this option is guarded by an explicit safety setting in current releases. Check the installed help rather than copying an old example.

## Documentation for the lab report

Record the level used, the headers present in the saved request, the method used to keep the session alive, and the manual verification of any header-based finding. Redact token values. State which header places were not tested.

## Final lab checklist

For a header-focused SQLMap exercise, confirm that the saved request contains every header the application needs, that the cookie belongs to the current lab session, that any bearer token is still valid, and that the chosen level includes the place you intend to test. Capture one generated request with verbosity 4 and compare it with the original. Replay any reported header injection manually and confirm the value reaches a database query rather than being reflected into a page. Redact tokens before writing the report, and delete request files and traffic logs during cleanup. These steps are small but they are the difference between a repeatable experiment and a confusing transcript.

## Verification mindset for SQLMap work

Every SQLMap exercise should end with a short, explicit verification record. The first element is a positive control: a deliberately vulnerable local page that must produce the expected result with the chosen settings. If the positive control fails, the configuration is broken and every other result from that run is unreliable. The second element is a negative control: a harmless page with dynamic content that should produce no finding. If it does, the comparator markers are unsuitable for the application. The third element is a manual replay of the exact payload through a proxy, confirming that the observed signal follows the logical condition and is not produced by randomness, reflection, caching, or rate limiting.

The fourth element is session hygiene. After any change to the application, rerun with a fresh session so stored answers cannot mask the new state. The fifth is an honest coverage statement naming the parameters, places, techniques, and endpoints that were actually tested, together with those that were not. A clean result supported by these five elements is meaningful; a clean result without them is only an absence of output.

This discipline applies whether the note you are reading is about a technique family, a command option, or a troubleshooting procedure. The tool automates a pipeline of inferences, and each inference can fail silently. Verification is how a tester converts the tool's output into a claim that another person can check. Record the command, the payload, the response, the manual replay, and the conclusion, and keep the evidence in a protected local directory until the lab is cleaned up.
## References

- [SQLMap Usage Wiki](https://github.com/sqlmapproject/sqlmap/wiki/Usage) â€” SQLMap developers, revised 2026. Accessed 2026-11-25.
- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) â€” OWASP, current. Accessed 2026-11-25.
