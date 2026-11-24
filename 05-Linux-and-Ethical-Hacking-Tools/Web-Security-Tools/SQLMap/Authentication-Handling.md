---
title: Authentication Handling in SQLMap
aliases:
  - SQLMap Authentication
  - Authentication-Handling
tags:
  - web-security
  - sqlmap
  - authentication
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Authentication Handling in SQLMap

> [!info]+ Key idea
>
> SQLMap must keep a valid lab session while it probes a parameter. If authentication fails, every request tests the login page instead of the application, producing a clean but meaningless result. Saved requests, cookies, HTTP auth, and safe URLs are the tools that keep the session alive.

## Why authentication is a correctness issue

An unauthenticated scanner sees a narrow surface: the login form, password reset, and public pages. SQLMap sends thousands of requests. If the session is lost after the first few, the remaining probes return redirects or error pages, and the comparator sees no meaningful differences. The tool may report no injection even though the target parameter is vulnerable behind the login.

This is a false negative with high consequence because the result looks reassuring. Verifying that requests reach the authenticated area is therefore the first step in any authenticated lab test.

> [!warning]+ Authorized use only
>
> Use only dummy credentials created in a local intentionally vulnerable application. Never supply real usernames, passwords, or tokens. Do not use captured credentials from any other system.

## Method one: saved authenticated request

The most reliable approach is to log in with a lab browser through [[Proxy-ZAP|ZAP]], capture a request to the vulnerable page, save it, and pass it with `-r`. The request already contains the session cookie and any CSRF token.

```bash
python3 sqlmap.py -r /tmp/lab-authenticated-request.txt \
  --batch
```

Verification: run briefly with `-v 4` and confirm that generated requests contain the cookie and return the expected authenticated page. If they redirect to login, authentication is not working.

## Method two: cookie option

For a simple application with a stable session cookie, `--cookie` supplies the value directly:

```bash
python3 sqlmap.py -u 'http://127.0.0.1/items?id=1' \
  --cookie='lab-session=local-dummy-value' \
  --batch
```

Cookie values are semicolon separated. `--cookie-del` changes the separator. `--load-cookies` reads a Netscape-format file, and `--live-cookies` re-reads a file before each request to pick up rotating values. See [[Cookies-and-Headers]].

## Method three: HTTP authentication

For Basic, Digest, Bearer, or NTLM authentication at the HTTP layer, SQLMap provides `--auth-type` and `--auth-cred` with a `name:password` value, and `--auth-file` for a client certificate.

```bash
python3 sqlmap.py -u 'http://127.0.0.1/protected?id=1' \
  --auth-type=Basic \
  --auth-cred='labuser:lab-only-password' \
  --batch
```

This handles transport-level authentication, not a form login that creates an application session. Confusing the two is a common error.

## Method four: CSRF token handling

A form login or state-changing request may require a token. SQLMap tries to recognise common token fields. `--csrf-token` names the field, `--csrf-url` gives a page from which to request a fresh token, and `--csrf-retries` controls retry count.

```bash
python3 sqlmap.py -r /tmp/lab-request.txt \
  --csrf-token='csrf_token' \
  --csrf-url='http://127.0.0.1/form' \
  --batch
```

If token retrieval fails, responses will consistently indicate an invalid token. Confirm by replaying one request through a proxy and reading the response body.

## Session expiry during a run

A long blind extraction can outlast a short session lifetime. `--safe-url` visits a harmless page periodically, `--safe-freq` sets the interval, and `--safe-post` or `--safe-req` supplies the details of that harmless request.

```bash
python3 sqlmap.py -r /tmp/lab-request.txt \
  --safe-url='http://127.0.0.1/home' \
  --safe-freq=10 \
  --batch
```

If the application invalidates sessions when it sees suspicious parameters, a web application firewall or custom rule may still end the session. In that case reduce `--level` and `--risk`, or use a deliberately vulnerable lab application without such controls.

## Multi-step and browser-based login

Some applications require a login flow that SQLMap cannot reproduce from a single request: multiple redirects, JavaScript-generated values, or one-time tokens. SQLMap does not drive a browser. The practical lab approach is to use a deliberately vulnerable application with a simple login, or to capture a request after login with a proxy and rely on the session cookie.

An advanced alternative is to keep the login alive externally and re-capture a fresh request when it expires, restarting SQLMap with a retained session file. This is tedious and is mainly a lesson in why authentication design matters for testing.

## Verification checklist

Before a long run:

Confirm the lab user can log in manually with the browser.

Capture a request to the vulnerable page after login and verify it returns application content.

Run SQLMap for a few requests with `-v 4` and confirm the same cookie and content.

Check that the target parameter is present in those generated requests.

Check that no `Set-Cookie` response is overwriting the session unexpectedly; use `--drop-set-cookie` if needed.

Check that a safe URL keeps the session alive during a longer run.

## Failure scenarios

Every request returns the login page means the cookie is missing, expired, or wrong. Re-capture the request.

Requests fail with invalid token means `--csrf-token` and `--csrf-url` are not configured correctly.

Authentication works briefly then fails means session lifetime is short; add safe URL options.

HTTP auth fails means the auth type is wrong for the server; confirm with `curl --auth-type` behaviour on the local target.

No injection detected on a known vulnerable authenticated page means the scan was effectively unauthenticated; verify with verbose output before changing technique options.

## Security notes

A session cookie in a request file or command line is sensitive even in a lab. Do not place it in a shared document, a repository, or a report. Delete request files and SQLMap sessions during cleanup. In a report, say that testing was performed with a lab user and that dummy credentials were used.

From a defensive perspective, applications should rotate session identifiers on login, expire them reasonably, and bind CSRF tokens to sessions. These properties affect both security and testability.

## Summary

Authentication in SQLMap is about ensuring probes reach the real target. Use a saved authenticated request for the best fidelity, cookies or HTTP auth for simpler cases, explicit CSRF handling where needed, and safe URLs to prevent expiry. Verify with verbose output and a proxy before trusting a negative result.

## Why authenticated testing changes the result

An authenticated scan is not the same as an unauthenticated scan with a cookie added. Once logged in, the application exposes different endpoints, different parameters, and different database queries. A finding behind a login may have far greater impact than a public one because it can affect other users' data or administrative functions. Conversely, a vulnerability found only on a public login page may be low impact.

For a lab report, state which identity was used and what it could see. A dummy low-privilege user and a dummy administrator will expose different surfaces. Using both in a local application is an excellent way to learn about authorisation as well as injection. Never use real accounts or real data in any part of this exercise.

## Reconstructing the login flow by hand

Before asking SQLMap to maintain a session, understand the login flow yourself. Use the lab browser through [[Proxy-ZAP|ZAP]] and record:

The URL that displays the login form.

The URL that receives the submitted credentials, which may differ from the form page.

The names of the username and password fields.

The response on success, including any redirect and `Set-Cookie` header.

The response on failure, which helps distinguish a lost session from a rejected payload.

The name and source of any CSRF token.

Writing these down prevents the most common configuration errors. A value taken from the rendered page rather than the captured request is a frequent cause of authentication failure in scanners.

## Session lifetime and token rotation

Applications with short session lifetimes will expire during a long blind extraction. `--safe-url` periodically requests a harmless page; `--safe-freq` sets the number of test requests between visits. If the application rotates the session token on every response, `--live-cookies` can re-read a cookie file before each request, though this requires an external process to keep that file current.

Some applications bind the session to additional properties such as the user agent or source address. SQLMap's `--user-agent` can keep the client string stable, and `--random-agent` should be avoided during an authenticated run. Changing proxy or network path mid-scan will also break such bindings.

## HTTP authentication versus form authentication

HTTP Basic, Digest, and NTLM are handled by the web server or a gateway and are configured with `--auth-type` and `--auth-cred`. They do not create an application session. Form authentication creates a session cookie that must be carried in every request. Treating a form login as HTTP authentication is a classic mistake: the scanner authenticates to the transport layer but still receives the application login page.

Client certificate authentication uses `--auth-file` with a PEM file containing a certificate and private key. In a lab this is appropriate only with a locally generated test certificate.

## Second-order effects

Some applications store a value safely and use it unsafely later. A login flow may write a display name to a table, and a later page may concatenate that name into a query. SQLMap's second-order options let the tester point at the page where the stored value is used. This is an advanced lab exercise, but it demonstrates that authentication and injection interact in subtle ways.

## Verification in a lab run

A short checklist before a long run:

Capture a fresh request after login and confirm it returns application content.

Run SQLMap with `-v 4` for a few requests and confirm the cookie is present.

Check that the target parameter appears in those requests.

Check that no `Set-Cookie` response replaces the session with an anonymous one.

Set `--safe-url` if the session expires within the expected run time.

For a before-and-after comparison, reuse the same saved request and `--flush-session`.

## Failure scenarios in detail

If every response is the login page, the cookie is missing, stale, or not being sent. Re-capture the request rather than editing the old one.

If responses say the token is invalid, check `--csrf-token` and `--csrf-url` and confirm the token page is reachable.

If authentication works briefly then fails, look at the application's session timeout and add a safe URL.

If HTTP auth fails, confirm the server's advertised scheme and use the matching type.

If no injection is reported on a known vulnerable authenticated page, verify authentication before changing technique options; this is the most common misdiagnosis.

## Cleanup and ethics

Delete saved request files containing cookies. Remove SQLMap sessions and traffic logs from shared directories. Restore the VM snapshot if a test changed data. Use only dummy credentials created for the lab and never reuse them elsewhere. In the report, describe the identity used and confirm that it was a lab account.

## Correlating authentication with coverage

A useful habit after an authenticated scan is to write down which parts of the application were actually reached. Compare the URLs in SQLMap's output with the URLs visible in the browser after login. If the scanner only reached a dashboard and a profile page, it did not test the administrative or reporting sections even though the login succeeded. This gap is a coverage limitation that belongs in the report.

The reason is often that SQLMap does not crawl in the way a browser does. Discovery must happen separately through browsing, spiders, or API definitions, and the resulting URLs must be fed to SQLMap one at a time with `-u`, `-r`, or a bulk file. Authentication gives access; it does not provide discovery.

## Multi-user testing in a lab

A local application with two dummy users of different privilege levels supports a valuable exercise. Scan the same vulnerable endpoint as each user and compare the results. The low-privilege user may be denied access to the data, which changes the observable signal and can cause a false negative. The administrator may see more data, which changes the impact of the finding.

This exercise teaches that authentication and authorisation are separate concerns. A scanner configured with valid credentials still cannot tell whether the application correctly restricts what those credentials may see. Manual authorisation testing with a proxy remains necessary.

## Handling login forms that change

Applications that randomise field names or add new hidden fields on each login require a fresh capture. SQLMap's automatic CSRF handling covers common patterns, but a custom application may need explicit `--csrf-token` and `--csrf-url` settings, or a script-driven login outside SQLMap followed by a fresh request file.

In a lab, keep the login simple at first. Add complexity only when the learning objective is specifically about authentication handling. A deliberately difficult login can consume the entire exercise without teaching injection.

## Recording the authentication method

The report should name the method used: saved request, cookie header, HTTP Basic, bearer token, or client certificate. It should state how the session was kept alive and how re-authentication was verified. This matters because a different method may produce different coverage in a future scan.

## Final verification

After remediation, use the same authenticated request and the same settings with `--flush-session`. Confirm that the payload no longer produces a signal. Then replay the payload manually while logged in as the lab user and confirm the application returns a normal response rather than an error or database output.

## Final lab checklist

Before beginning any authenticated SQLMap exercise, confirm the following in order. The local application is running on the expected private address. The lab user account exists and works in a normal browser. A proxy is capturing traffic from a dedicated lab browser profile. The captured request returns application content when replayed. The cookie or token in the request is current. The DBMS has been verified locally. The snapshot has been taken. The command line has been written down before running it. After the run, the session and request files are stored locally, findings are replayed manually, and the snapshot is restored. This checklist is short enough to use every time and prevents nearly all of the failures described in this note.

## Verification mindset for SQLMap work

Every SQLMap exercise should end with a short, explicit verification record. The first element is a positive control: a deliberately vulnerable local page that must produce the expected result with the chosen settings. If the positive control fails, the configuration is broken and every other result from that run is unreliable. The second element is a negative control: a harmless page with dynamic content that should produce no finding. If it does, the comparator markers are unsuitable for the application. The third element is a manual replay of the exact payload through a proxy, confirming that the observed signal follows the logical condition and is not produced by randomness, reflection, caching, or rate limiting.

The fourth element is session hygiene. After any change to the application, rerun with a fresh session so stored answers cannot mask the new state. The fifth is an honest coverage statement naming the parameters, places, techniques, and endpoints that were actually tested, together with those that were not. A clean result supported by these five elements is meaningful; a clean result without them is only an absence of output.

This discipline applies whether the note you are reading is about a technique family, a command option, or a troubleshooting procedure. The tool automates a pipeline of inferences, and each inference can fail silently. Verification is how a tester converts the tool's output into a claim that another person can check. Record the command, the payload, the response, the manual replay, and the conclusion, and keep the evidence in a protected local directory until the lab is cleaned up.
## References

- [SQLMap Usage Wiki](https://github.com/sqlmapproject/sqlmap/wiki/Usage) â€” SQLMap developers, revised 2026. Accessed 2026-11-25.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) â€” OWASP, current. Accessed 2026-11-25.
- [ZAP Authentication Documentation](https://www.zaproxy.org/docs/authentication/) â€” ZAP Dev Team, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) â€” OWASP, current. Accessed 2026-11-25.
