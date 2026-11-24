---
title: Troubleshooting SQLMap
aliases:
  - SQLMap Troubleshooting
  - Troubleshooting-SQLMap
tags:
  - web-security
  - sqlmap
  - troubleshooting
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Troubleshooting SQLMap

> [!info]+ Key idea
>
> Most SQLMap problems are configuration problems: parameters were not discovered, authentication failed, the DBMS was forced incorrectly, the comparator markers were wrong, a session is stale, or a system proxy intercepted local traffic. Check those causes in order before changing technique options.

## A diagnostic order

Work through the request pipeline introduced in [[SQLMap-Architecture]]:

Did a request reach the target? Check with a proxy or traffic log.

Did SQLMap discover any parameters? Check verbose output.

Was the request authenticated? Check for cookies and authenticated content.

Was the DBMS identified correctly? Check fingerprinting against local evidence.

Were payloads generated for the right dialect and context? Check verbosity 3.

Was the comparator given stable true and false markers? Check the page behaviour.

Is a session file replaying old results? Check with `--flush-session`.

This order avoids the common mistake of changing `--technique` when the real problem is that requests never reached the application.

> [!warning]+ Authorized use only
>
> Diagnose only against a local intentionally vulnerable application. Do not test connectivity by scanning a public host.

## No parameters found

Symptoms: SQLMap reports that it could not find any testable parameter.

Causes and fixes:

The URL has no query string. Add a parameter-bearing endpoint discovered by browsing, or use `--forms` on a page with a form.

POST data was not supplied. Add it with `--data`.

Cookies are not tested at level 1. Raise `--level` to 2.

The request file was malformed and parameters were not parsed. Open it and check the request line, headers, blank line, and body.

```bash
python3 sqlmap.py -u 'http://127.0.0.1/form.php' --forms --batch
python3 sqlmap.py -u 'http://127.0.0.1/item.php' --data='id=1' --batch
```

## Target unreachable

Symptoms: connection errors, timeouts, or empty responses.

Checks:

Confirm the application is running and listening with `ss -ltnp`.

Confirm the address is correct for the environment. In Docker, `127.0.0.1` is the container itself; use a shared network and the target container name.

Check a system proxy with `env | grep -i proxy`. A corporate proxy can intercept lab traffic; use `--ignore-proxy` for a local target.

```bash
python3 sqlmap.py -u 'http://127.0.0.1/items?id=1' --ignore-proxy --batch
```

## Authentication failures

Symptoms: every response is a login page or an error; no injection is detected on a known vulnerable page.

Fixes:

Use a saved request captured after login with `-r`.

Supply a lab cookie with `--cookie` and raise `--level` to test it.

Use `--auth-type` and `--auth-cred` for HTTP authentication.

Configure `--csrf-token` and `--csrf-url` when tokens are required.

Use `--safe-url` and `--safe-freq` when the session expires during a long run.

Verify with `-v 4` that generated requests contain the session cookie and return application content. See [[Authentication-Handling]].

## Fingerprinting failures

Symptoms: SQLMap cannot determine the DBMS, or all payloads fail on a known vulnerable page.

Causes: errors are suppressed, a proxy rewrites error text, or the DBMS is unusual.

Fix: verify the database locally and force `--dbms` with the correct name. A wrong forced value is worse than no fingerprint because it guarantees payloads for the wrong dialect.

```bash
python3 sqlmap.py -u 'http://127.0.0.1/items?id=1' \
  --dbms=SQLite --batch
```

## Technique fails on a known vulnerable page

Work through these possibilities:

The technique that works was excluded by `--technique`; try `BEU` for a page that displays results.

The payload context is wrong; set `--prefix` and `--suffix` to close quotes or parentheses.

The application encodes input; add one tamper script and verify with `-v 3`.

The comparator cannot distinguish true from false; set `--string` and `--not-string`.

A session file is replaying earlier answers; use `--flush-session` or `--fresh-queries`.

Risk and level are too low for the injection point; raise level to test cookies and headers.

## All parameters flagged as injectable

Symptoms: an implausible number of findings on a dynamic page.

Cause: the comparator interprets normal page variation as a true condition.

Fix: set explicit markers, replay the payload, and check that the signal follows the condition. See [[Detection-Limitations]].

## Session and stale results

Symptoms: findings persist after the application was fixed, or results differ between runs with no target change.

Cause: a session file stored earlier answers.

```bash
python3 sqlmap.py -r /tmp/lab-request.txt --flush-session --batch
python3 sqlmap.py -r /tmp/lab-request.txt --fresh-queries --batch
```

`--flush-session` discards the whole session; `--fresh-queries` re-runs queries while keeping other session data. Use the former for verification after remediation.

## Slow runs

Symptoms: extraction takes a very long time.

Causes and fixes:

A blind technique is in use; try UNION or error-based on a page that displays results.

The delay is too long; reduce `--time-sec` to the smallest reliable value.

The character set is large; use `--charset` when values are numeric or hexadecimal.

Too much data is requested; use `--start`, `--stop`, `--first`, and `--last`.

Use `-o` and a modest `--threads` value if the local target can handle concurrency.

## Verbosity and traffic logs

Use `-v 3` to see payloads, `-v 4` to see requests, and `-t` to write a traffic log. These are the primary diagnostic tools.

```bash
python3 sqlmap.py -r /tmp/lab-request.txt -v 3 -t /tmp/sqlmap-debug.log --batch
```

Read the generated payloads and compare them with the injection context in the local source. If the payload cannot possibly close the expression, fix the prefix and suffix rather than raising risk.

## Python and installation issues

Symptoms: the command does not start, or import errors appear.

Fixes:

Use Python 3 and confirm with `python3 --version`.

Run from the official repository directory with `python3 sqlmap.py` to ensure local modules and data files are found.

Check `--dependencies` to report missing optional packages.

Update from the official repository only; do not run code from unknown forks.

## Cleanup

After troubleshooting:

Stop any running scan.

Delete saved request files containing lab cookies.

Delete traffic logs and dumps containing test data.

Remove the temporary session directory or use `--purge` carefully on a lab installation.

Restore the lab VM snapshot if any data changed.

## Quick reference table

| Symptom | First check | Likely fix |
| --- | --- | --- |
| No parameters | URL, data, level | Add `--data`, `--forms`, or level 2 |
| Unreachable | Service and proxy | Start app, use `--ignore-proxy` |
| Login page only | Cookie in requests | Use `-r` or `--cookie` |
| Unknown DBMS | Local evidence | Force verified `--dbms` |
| All payloads fail | Verbosity 3 | Fix prefix, suffix, tamper |
| Everything injectable | Page dynamics | Set `--string` and `--not-string` |
| Old findings | Session | Use `--flush-session` |
| Very slow | Technique | Use in-band or narrow extraction |

## Summary

Diagnose SQLMap along its pipeline: reachability, parameters, authentication, fingerprinting, payload context, comparator, and session. Verbosity 3 and a traffic log show what actually happened. Keep every diagnostic run inside the local lab and clean up cookies, logs, and snapshots afterwards.

## Diagnosing with a traffic log

A traffic log written with `-t` is the single most useful diagnostic artefact. It shows the exact requests SQLMap generated and the responses that came back. When a scan behaves unexpectedly, read the log rather than guessing options.

If no parameter values in the log vary, SQLMap did not select any parameter for testing. Check the target form and `--level`.

If cookies are missing from the log, authentication will fail. Use a saved request or `--cookie`.

If payloads do not contain SQL syntax, heuristics or technique selection suppressed them. Check `--technique` and `--smart`.

If every response is a redirect to login, the session is not valid. Re-capture the request.

If responses contain a syntax error mentioning a missing function, the DBMS dialect is wrong.

If responses are identical for all payloads, the comparator has no signal; check page markers.

## Reconstructing the final query

At verbosity 3, copy one payload and place it back into the original parameter value on paper or in the proxy request editor. Reconstruct the full SQL text the application would build. Ask whether the result is syntactically valid. Many false negatives are explained by a missing quote, an unclosed parenthesis, or a comment that swallows the remainder of the statement. Fixing `--prefix` and `--suffix` is often more effective than changing techniques.

## Distinguishing tool problems from application behaviour

A proxy or web application firewall in the lab can interfere: it may block suspicious input, add its own delay, or replace error pages. Test by sending a payload with the proxy bypassed, if the lab setup allows, and comparing. If the behaviour changes, the intermediary is part of the problem, not the application.

A cache can hide injected responses. `--randomize` changes selected parameter values to defeat caching. A load balancer can send requests to different backends, which makes baselines unstable; use a single local instance during learning.

## Python and environment problems

Run `python3 sqlmap.py --dependencies` to see missing optional packages. Run from the official repository directory so data files and payload templates are found. Verify Python 3 with `python3 --version`. Avoid mixing a packaged installation and a clone in one investigation: record which executable is used.

## Slow runs and how to bound them

A long blind extraction is expected behaviour, not a hang. Confirm by watching verbosity 3 for character-by-character progress. If progress is absent, the run may be stuck on a slow endpoint. `--time-sec`, `--start`, `--stop`, `--charset`, and technique selection are the practical controls. A lab exercise should extract one short value, not a full table.

## After troubleshooting

Remove temporary logs and request files containing lab cookies. Restore the snapshot if state changed. Record the root cause in the lab notes: a misconfigured cookie, a wrong DBMS, a bad marker, or a stale session. That record is often more valuable than the successful command because it prevents repeating the same mistake.

## A full diagnostic example

Imagine a scan of a local lab page that is known to be vulnerable but reports no injection. The diagnostic sequence is concrete. First send the target request with `curl` and confirm the page returns content. Second, open the saved request file and confirm the parameter and cookie are present. Third, run SQLMap with `-v 4 -t /tmp/debug.log` for a few seconds and stop it. Fourth, read the generated requests in the log: do they contain the cookie, do they vary the parameter, and what status do they receive? Fifth, check whether the responses are the application page or a login redirect. Sixth, check the inferred DBMS against the local database. Seventh, set explicit true and false markers if the page is dynamic. Eighth, try a different technique family. At each step a specific observation either confirms or eliminates a cause.

This sequence is slow the first time and fast thereafter. It is the practical expression of the pipeline model in [[SQLMap-Architecture]].

## Diagnosing a false-positive result

When a harmless page is reported injectable, the cause is usually a dynamic response. Send the same payload twice and compare. If the signal is unstable, add `--string` and `--not-string`. If the signal is stable but unrelated to the condition, look for reflection: the application may be echoing the payload into the page. Use a database-specific expression whose output could not be reflected, and confirm the value appears as computed data.

## Diagnosing an authentication problem

A login redirect on every response means the cookie is absent or stale. Re-capture the request after a fresh login. If the application rotates tokens, configure the token options. If the session expires during the run, add a safe URL. Verify with `-v 4` that the generated requests contain a valid session before changing any injection options.

## Diagnosing a fingerprint problem

If all payloads fail and errors are suppressed, the tool may have inferred the wrong database. Check the local VM, force the verified `--dbms`, and rerun. A correct forced value often turns a completely clean result into a successful detection, which confirms the diagnosis.

## Keeping a troubleshooting log

Write down each hypothesis, the check performed, and the observation. This prevents repeating the same failed change and produces a useful appendix for a lab report. It also builds the systematic habit that distinguishes a tester from a button operator.

## Final lab checklist

Write down the symptom, then test in this order: reachability with curl, parameter discovery with verbosity 4, authentication from the generated requests, DBMS against local evidence, payload syntax from verbosity 3, comparator markers from the page behaviour, and session freshness. Record each observation. This sequence turns a vague problem into a located cause and prevents the common habit of changing several options at once. Restore the snapshot and delete diagnostic logs at the end.

## Verification mindset for SQLMap work

Every SQLMap exercise should end with a short, explicit verification record. The first element is a positive control: a deliberately vulnerable local page that must produce the expected result with the chosen settings. If the positive control fails, the configuration is broken and every other result from that run is unreliable. The second element is a negative control: a harmless page with dynamic content that should produce no finding. If it does, the comparator markers are unsuitable for the application. The third element is a manual replay of the exact payload through a proxy, confirming that the observed signal follows the logical condition and is not produced by randomness, reflection, caching, or rate limiting.

The fourth element is session hygiene. After any change to the application, rerun with a fresh session so stored answers cannot mask the new state. The fifth is an honest coverage statement naming the parameters, places, techniques, and endpoints that were actually tested, together with those that were not. A clean result supported by these five elements is meaningful; a clean result without them is only an absence of output.

This discipline applies whether the note you are reading is about a technique family, a command option, or a troubleshooting procedure. The tool automates a pipeline of inferences, and each inference can fail silently. Verification is how a tester converts the tool's output into a claim that another person can check. Record the command, the payload, the response, the manual replay, and the conclusion, and keep the evidence in a protected local directory until the lab is cleaned up.
## Recording assumptions in the lab notebook

A SQLMap run depends on assumptions that are easy to forget: which DBMS is in use, which identity is active, which request file was captured, which settings were chosen, and which session state was present. Write these down before the run rather than reconstructing them afterwards. When a result is surprising, the notebook lets you identify which assumption changed. This is especially important in a lab where several applications or databases may be running at once and where a snapshot restore can quietly return the target to an earlier state.

A short table with columns for the command, the target, the identity, the settings, the outcome, and the verification step is enough. Keep it with the redacted evidence bundle so a reader sees the claim and the conditions under which it was made. This habit is useful far beyond SQLMap and is one of the clearest differences between structured testing and simply running tools.
## References

- [SQLMap Usage Wiki](https://github.com/sqlmapproject/sqlmap/wiki/Usage) â€” SQLMap developers, revised 2026. Accessed 2026-11-25.
- [SQLMap Source Repository](https://github.com/sqlmapproject/sqlmap) â€” SQLMap developers, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) â€” OWASP, current. Accessed 2026-11-25.
