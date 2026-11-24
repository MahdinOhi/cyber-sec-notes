---
title: Injection Points in SQLMap
aliases:
  - SQLMap Injection Points
  - Injection-Points
tags:
  - web-security
  - sqlmap
  - technique
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Injection Points in SQLMap

> [!info]+ Key idea
>
> An injection point is any parameter whose value reaches a SQL query. SQLMap can test query strings, POST bodies, cookies, headers, path segments, and JSON fields, but only values it knows about. Finding the complete set of inputs is a prerequisite for complete testing.

## What counts as an injection point

The obvious injection points are URL query parameters and form fields. Real applications pass many more values into queries: cookies, session identifiers, `User-Agent` and `Referer` headers, custom headers, path segments, JSON properties, XML elements, and values embedded in SOAP requests. Any of them can be concatenated into SQL unsafely.

SQLMap models each input as a parameter with a place: GET, POST, cookie, header, path, or JSON. The place determines the payload syntax and the `--level` threshold at which it is tested. A parameter placed in a cookie is tested from level 2, user agent and referer from level 3, and Host from level 5. See [[Risk-and-Level]] and [[Cookies-and-Headers]].

> [!warning]+ Authorized use only
>
> Test only a local intentionally vulnerable application. Do not send payloads to public systems. Use dummy values and snapshot the lab VM before a run.

## How SQLMap discovers parameters

`-u` provides a URL whose query string is parsed into GET parameters. `--data` adds POST parameters. `-r` loads a raw request from a proxy, which preserves all headers and cookies. `--forms` parses forms on the target page and tests their fields. `--crawl` follows links from the target to find more endpoints. `--openapi` derives operations from a specification.

```bash
# Test form fields on a local lab page
python3 sqlmap.py -u 'http://127.0.0.1/login.php' \
  --forms \
  --batch
```

Explanation:

- `--forms` tells SQLMap to parse HTML forms on the page and include their inputs.
- The target must be reachable and the page must contain a form.
- Without this option, only the URL's query parameters are tested.

## Selecting and excluding parameters

`-p` names parameters to test, which focuses a long run. `--skip` excludes named parameters, which is useful for anti-CSRF tokens and session identifiers that should not be mutated. `--skip-static` ignores parameters that do not appear to vary. `--param-exclude` takes a regular expression to exclude names. `--param-filter` selects parameters by place, such as only POST.

```bash
# Test only two named parameters on the local target
python3 sqlmap.py -r /tmp/lab-request.txt \
  -p 'id,category' \
  --skip='csrf_token' \
  --batch
```

This is a precise way to study one injection point without generating unnecessary traffic.

## Path and REST-style parameters

Some applications put values in the path: `/product/1/details`. SQLMap can test path parameters when the target string includes them, often using the asterisk marker in bulk files to indicate the injectable position. The official usage documentation describes the marker syntax for bulk targets. Check the installed help rather than guessing.

REST APIs frequently accept JSON bodies. SQLMap can test JSON parameters when they are present in a saved request, and `--skip-urlencode` or `--skip-xmlencode` may be needed when a server expects raw payloads.

## Second-order injection points

A second-order injection appears when input is stored safely and later used unsafely. The initial request carries no obvious payload. SQLMap supports this through `--second-url` and `--second-req`, which tell it where to look for the result of a stored value. This is an advanced lab topic; use a deliberately vulnerable local application that implements a stored-name workflow.

## Prefix and suffix

An injection point may be inside quotes, parentheses, or a function call. The payload must first close that context before the injected expression becomes valid. `--prefix` and `--suffix` supply the closing and opening syntax. Getting them wrong is a common cause of false negatives even when the parameter is genuinely injectable.

## Finding missed points with a proxy

The most reliable way to enumerate injection points is to browse the local application through [[Proxy-ZAP|ZAP]] and inspect every request. Open each message and list its parameters and cookies. Export interesting requests to files with `-r`. This combines human understanding of the application with SQLMap's automation.

```bash
# Export a request from a proxy and test it
python3 sqlmap.py -r /tmp/lab-request-from-zap.txt --batch
```

## False positives and negatives

A header that appears injectable may simply be echoed by the application into an HTML comment, not into a query. Confirm by checking whether the payload appears in the response as text and whether a database-specific expression produces database-specific behaviour.

False negatives arise when a parameter is never sent to SQLMap, when its place requires a higher `--level`, when the prefix or suffix is wrong, when the application encodes values in a custom way that needs a tamper script, or when authentication is lost mid-run.

## Verification and remediation

For each candidate injection point, replay one payload through the proxy and confirm that the parameter value reaches the SQL layer. Inspect local source code where possible. Remediation is to parameterise every query that uses any of these inputs, including headers and cookies, which developers often overlook.

## Detection and defence

Server-side logging of parameter names and values reveals systematic probing of many inputs. Defenders should treat all request data as untrusted, including headers and cookies, and apply parameterisation consistently.

## Summary

Injection points are all inputs that reach a query, not just visible form fields. SQLMap discovers parameters from URLs, POST data, forms, saved requests, crawls, and specifications; `--level` controls which places are tested. Use a proxy to enumerate inputs, `-p` and `--skip` to focus, and replay payloads to confirm. Fix every input with parameterisation.

## Building a complete input inventory

The most reliable way to find injection points is to make a list. For a local lab application, open [[Proxy-ZAP|ZAP's]] history and choose one request per distinct endpoint. For each request, write down the method, the path, every query parameter, every POST field, every cookie, every custom header, and any JSON or XML properties. Mark which values look like they could reach a database: identifiers, search terms, filters, sort orders, language selections, and user preferences are common candidates.

This inventory serves three purposes. It tells SQLMap what to target through `-p`, `-r`, and `--data`. It tells the tester what was not tested, which is the basis of an honest limitations section. It also reveals design patterns: an application that puts a language code in a cookie and a sort order in a query string has two very different places where SQL might be assembled.

## Parameter places and their payload syntax

A value in a URL query string is usually concatenated after a `=` and terminated by `&`, so payloads must not introduce unencoded separators unless the tool handles encoding. A value in a POST body follows similar rules. A cookie value is separated by `;` and may be URL encoded by the framework. A header value is usually passed through with little transformation, which makes it attractive to an attacker but also easy to test. A JSON property has quoting rules that differ from form data, so a payload with raw quotes may break the outer JSON before it reaches the application.

SQLMap handles most of these details, but a custom application can break the assumptions. `--skip-urlencode`, `--skip-xmlencode`, `--param-del`, and `--cookie-del` exist for those cases. Verify with a traffic log: read the exact bytes sent, not the decoded representation in a report.

## Order-by and sort parameters

A sort parameter is a classic injection point because developers often build the ORDER BY clause from user input. Database systems generally do not allow binding a column name as a value, so developers sometimes concatenate it after validating against a list. If the validation is incomplete, injection follows. SQLMap can test such parameters, but the payload may need a suffix that closes a comment or restores syntax.

In a lab application, examine the sort control and try changing it to a column name. Then test with SQLMap at a modest level. Record whether the parameter is treated as a value or as syntax.

## Numeric identifiers in REST paths

A path such as `/api/users/42` has no query parameter. SQLMap can still test it when the target string marks the injectable position, as documented for bulk targets. The underlying principle is that the path segment is parsed by the framework into a parameter, which may then be concatenated into SQL. A tester who only looks at query strings will miss this class entirely.

## JSON APIs and saved requests

For an API that accepts JSON, the most reliable approach is a saved request from a proxy. SQLMap parses JSON properties as parameters and can inject into them. `--skip-urlencode` may be needed where the API expects raw JSON values. `--force-ssl` handles HTTPS when the saved request does not carry a scheme.

A lab exercise is to capture a JSON request to a deliberately vulnerable local API, save it, and run SQLMap against one property at a time with `-p`. Comparing the results across properties shows why selecting parameters matters.

## Second-order and stored inputs

A value that is stored and used later is an injection point even though the initial request carries no attack payload. SQLMap's `--second-url` and `--second-req` options point at the page where the stored value is used. The technique is advanced and works best with a simple lab workflow: create a record with a distinctive name, then view a page that uses that name in a query.

## Prefix and suffix as context repair

An injection point inside a quoted string or a function call requires the payload to close that context. `--prefix` and `--suffix` supply the closing and opening text. Getting them wrong is one of the most common causes of false negatives on otherwise valid targets. Verbosity 3 shows the generated payload; reconstruct the final query on paper and confirm it is syntactically plausible before changing any other option.

## Coverage bookkeeping

After a run, compare the tested parameter list with the inventory. Any parameter not tested is a potential false negative. Common reasons include level thresholds, exclusion with `--skip`, static parameters skipped by heuristics, and endpoints never discovered. Record the comparison in the report.

## Verification and remediation

For each candidate, replay one payload through a proxy and confirm the value reaches a query. Inspect local source where possible. Fix every input that reaches SQL, including headers and cookies, with parameter binding. Rerun with the same options and `--flush-session` to confirm.

## A worked inventory exercise

Take a local deliberately vulnerable application with a login, a search form, a product page, and a preferences page. Browse all four through a proxy. For each captured request, list every value that a user can influence. On the login page, that includes the username, password, any hidden token, and the cookie. On the search page, it includes the query term, a sort control, and a page number. On the product page, it includes the ID in the URL and any referer header the application logs. On the preferences page, it includes a language code stored in a cookie.

Now mark which of those values plausibly reach a database. A password may be hashed and compared; a language code may select a table; a sort control may build an ORDER BY clause. Each marked value is a candidate injection point. Feed the corresponding requests to SQLMap one at a time with `-r`, using `-p` to focus. The exercise turns an abstract list of parameter places into a concrete testing plan.

## Why some candidates are not testable

A value that is hashed before being used in a query cannot be injected through simple payloads. A value validated against a fixed allow-list may be genuinely safe. A value used only in a client-side script never reaches the database. A value that is signed or encrypted cannot be mutated without recomputing the signature. Recognising these cases saves effort and prevents misinterpretation of a clean result.

## Documenting the search

The lab report should list every candidate injection point, the request used to test it, the SQLMap options, and the outcome. This is a coverage register. It is especially valuable when a finding is absent, because it shows that the tester looked in the right places rather than simply running one command.

## Final lab checklist

Build the input inventory before the scan, not after. For each local endpoint, list every request value and mark the ones that plausibly reach a database. Choose a saved request for each candidate and test one parameter at a time with `-p`. Use the level that includes the relevant place. After the run, compare the tested list with the inventory and explain every gap. Replay any finding manually and inspect the local source. This habit turns a collection of commands into a coverage argument that a reader can evaluate.

## Verification mindset for SQLMap work

Every SQLMap exercise should end with a short, explicit verification record. The first element is a positive control: a deliberately vulnerable local page that must produce the expected result with the chosen settings. If the positive control fails, the configuration is broken and every other result from that run is unreliable. The second element is a negative control: a harmless page with dynamic content that should produce no finding. If it does, the comparator markers are unsuitable for the application. The third element is a manual replay of the exact payload through a proxy, confirming that the observed signal follows the logical condition and is not produced by randomness, reflection, caching, or rate limiting.

The fourth element is session hygiene. After any change to the application, rerun with a fresh session so stored answers cannot mask the new state. The fifth is an honest coverage statement naming the parameters, places, techniques, and endpoints that were actually tested, together with those that were not. A clean result supported by these five elements is meaningful; a clean result without them is only an absence of output.

This discipline applies whether the note you are reading is about a technique family, a command option, or a troubleshooting procedure. The tool automates a pipeline of inferences, and each inference can fail silently. Verification is how a tester converts the tool's output into a claim that another person can check. Record the command, the payload, the response, the manual replay, and the conclusion, and keep the evidence in a protected local directory until the lab is cleaned up.
## Recording assumptions in the lab notebook

A SQLMap run depends on assumptions that are easy to forget: which DBMS is in use, which identity is active, which request file was captured, which settings were chosen, and which session state was present. Write these down before the run rather than reconstructing them afterwards. When a result is surprising, the notebook lets you identify which assumption changed. This is especially important in a lab where several applications or databases may be running at once and where a snapshot restore can quietly return the target to an earlier state.

A short table with columns for the command, the target, the identity, the settings, the outcome, and the verification step is enough. Keep it with the redacted evidence bundle so a reader sees the claim and the conditions under which it was made. This habit is useful far beyond SQLMap and is one of the clearest differences between structured testing and simply running tools.
## References

- [SQLMap Usage Wiki](https://github.com/sqlmapproject/sqlmap/wiki/Usage) â€” SQLMap developers, revised 2026. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) â€” OWASP, current. Accessed 2026-11-25.
