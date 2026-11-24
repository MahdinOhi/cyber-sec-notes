---
title: SQLMap Risk and Level
aliases:
  - SQLMap Risk and Level
  - Risk-and-Level
tags:
  - web-security
  - sqlmap
  - configuration
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SQLMap Risk and Level

> [!info]+ Key idea
>
> `--level` controls how many and which parameters are tested, while `--risk` controls how potentially disruptive the payloads are. Raising them increases coverage and false positives, and can change application state, so they belong in a controlled local lab.

## The two dimensions

SQLMap separates breadth from aggressiveness:

`--level` is an integer from 1 to 5, default 1. A higher level adds more payload variations and includes more places: cookies from level 2, user agent and referer from level 3, and the Host header from level 5.

`--risk` is an integer from 1 to 3, default 1. A higher risk enables payloads that may be heavier or have side effects, such as time-based delays or statements that can update data.

This separation matters because a test can be broad without being destructive, or aggressive on a single parameter. Choosing both carelessly on a lab application can produce misleading results or change data.

> [!warning]+ Authorized use only
>
> Increase risk only on a disposable local intentionally vulnerable application with a snapshot ready. Never raise risk on a system you do not own. Higher-risk payloads can insert, update, or delay operations.

## Level in detail

At level 1, SQLMap tests the URL query parameters and any POST parameters supplied with `--data`, using a moderate set of payloads.

At level 2, cookies are added to the test set. This catches applications that place session-derived values into SQL.

At level 3, the user agent and referer are added. Some applications log or query these values.

At level 4 and 5, more payload variations are added, and at level 5 the Host header is tested.

```bash
# Broad test of a local lab request including cookies and headers
python3 sqlmap.py -r /tmp/lab-request.txt \
  --level=5 \
  --risk=1 \
  --batch
```

This is broad in coverage but not aggressive in payload effect. It is still slow and should be bounded.

## Risk in detail

Risk 1 uses safe payloads suitable for most authorised lab work.

Risk 2 adds heavier queries that can affect performance, including larger time-based tests.

Risk 3 adds payloads that may modify data, such as OR-based updates in some dialects.

```bash
# Aggressive test only on a disposable local VM
python3 sqlmap.py -r /tmp/lab-request.txt \
  --level=2 --risk=3 \
  --time-sec=2 \
  --batch
```

Use this only after taking a snapshot and confirming the application is disposable. Restore the snapshot immediately after the exercise.

## Effect on false positives and negatives

Raising level increases the number of parameters and payloads tested. This reduces false negatives, because a cookie or header injection becomes visible, but increases false positives, because more comparisons mean more chances for a dynamic page to produce a coincidental difference.

Raising risk can improve detection of applications whose behaviour changes only under heavier payloads, but it increases the chance of side effects and noisy signals. A time-based payload at high risk with long delays can be confused with a slow server.

The balanced approach is to start with defaults, record the result, then increase one dimension at a time and record again. Comparing the three runs teaches what each setting contributes.

## Choosing settings for a lab exercise

A sensible progression:

Run with level 1, risk 1 to find obvious injection in visible parameters.

If a vulnerability is expected but not found, raise level to 2 or 3 to include cookies and headers.

If the application uses unusual encodings, add a tamper script rather than raising risk.

If the page hides all differences, select time-based technique with a short delay instead of raising risk globally.

Use risk 3 only for a specific, disposable exercise where data modification is acceptable.

Record every setting in the report so results are reproducible.

## Interaction with other options

`--skip-heuristics` tests everything regardless of heuristics, which effectively raises breadth without changing level. `--smart` lowers breadth by testing thoroughly only where heuristics are positive. `--technique` restricts families, which can make a high level irrelevant if the working family is excluded. `--time-sec` controls delay duration, so raising risk without adjusting it can make a run extremely slow.

`--level` also interacts with `--dbms`: a forced wrong dialect can cause all extra payloads at high level to fail, producing a false negative.

## Verification and remediation

For each setting change, replay one payload through a proxy and confirm the signal. If a higher level reports injectable cookies, verify that the cookie value actually reaches a SQL query rather than being reflected into HTML.

Remediation is unchanged: parameterise all inputs at every place, including headers and cookies. A high-level scan is a verification that the fix covers all those inputs.

## Detection in logs

Higher levels produce many more requests, including unusual headers and cookie values. Higher risk adds delays and potentially data-changing statements. Defenders should alert on both, but code fixes remain primary.

## Summary

Level controls breadth of parameters and payloads; risk controls payload aggressiveness. Raise level to find hidden injection points, raise risk only on disposable local VMs, and record both settings. Both increases trade false negatives for false positives and side effects, so verify every new finding manually.

## What higher level actually adds

The documented behaviour is that level increases both the number of payload variations and the set of parameter places. Understanding the difference prevents a common mistake: raising level to test a cookie that is not injectable, then concluding the application is safe because nothing was found.

At level 1 the tool concentrates on the visible parameters in the request supplied. For a URL, that is the query string. For `--data`, it is the POST fields. A simple lab exercise with a deliberately vulnerable cookie value will be missed at this level, which is a useful demonstration of coverage limits.

At level 2 cookies join the test set. This catches applications that place a value from a cookie into a query, a pattern that appears in applications using client-side state for filters. It also increases payload variety, so a run takes longer.

At level 3 the user agent and referer are added. These values are often logged and sometimes queried. An application that builds a report of visitor referrers by concatenating them into SQL would be vulnerable here and invisible at level 2.

At level 4 more variations are added. At level 5 the Host header is tested. Host-based injection is unusual but realistic in multi-tenant applications that choose a schema from the Host value.

## What higher risk actually adds

Risk concerns the effect of the payload, not where it is applied. Risk 1 uses payloads that are unlikely to change data. Risk 2 adds heavier tests that can slow the application or produce long delays. Risk 3 adds forms of attack that may modify data on some databases.

The distinction matters for lab safety. Raising level broadens observation; raising risk changes state. A learner should be comfortable raising level on a local application but should treat risk 3 as a separate decision requiring a snapshot and a clear intent.

## A controlled comparison exercise

Use one deliberately vulnerable local page and run the same target four times, changing only level and risk:

```bash
# Run A - baseline
python3 sqlmap.py -r /tmp/lab-request.txt --level=1 --risk=1 --flush-session --batch

# Run B - broader places
python3 sqlmap.py -r /tmp/lab-request.txt --level=3 --risk=1 --flush-session --batch

# Run C - heavier payloads
python3 sqlmap.py -r /tmp/lab-request.txt --level=1 --risk=2 --flush-session --batch

# Run D - both increased, on a disposable VM only
python3 sqlmap.py -r /tmp/lab-request.txt --level=3 --risk=3 --flush-session --batch
```

For each run, record the number of parameters tested, the techniques that succeeded, the elapsed time, and any state changes in the application. The comparison teaches more than any description of the flags.

## Interaction with heuristics and techniques

`--smart` reduces thorough testing to parameters that pass heuristics, effectively narrowing level. `--skip-heuristics` removes that narrowing. `--technique` limits families, so a high level with only time-based techniques enabled will not test UNION even though level increased. Options compose; changing one does not override the others.

`--dbms` also interacts: a forced wrong database makes the extra payloads at high level fail, producing a clean result that looks like a successful hardening. Verify the DBMS locally before raising level for a comparison.

## Session effects

Always use `--flush-session` when comparing settings. Without it, results from an earlier run are reused and the comparison is meaningless. This is one of the most common experimental errors in SQLMap labs.

## Choosing settings in a real authorised engagement

Start with defaults. If a vulnerability is expected but not found, first verify reachability and authentication, then confirm DBMS and comparator markers, then raise level. Raise risk only when the rules of engagement permit the possible side effects and the target is prepared. Record every setting in the report so another tester can reproduce the result.

## False results from setting changes

Raising level can create false positives because more comparisons mean more chances for a dynamic page to produce a coincidental difference. Raising risk can create false positives through long delays and heavier queries. Both can create false negatives when a forced DBMS or wrong markers make the extra payloads fail silently. Manual replay remains the deciding step.

## Remediation context

After fixing the application, verify with the same level and risk used in the original detection. A clean result at level 1 does not prove a cookie-based vulnerability was fixed. Use the highest level that was used in detection, with a fresh session.

## A table of test outcomes by setting

The following table summarises what typically changes when settings are raised on a local lab application. It describes tendencies, not guarantees.

| Setting change | New inputs covered | New payloads | Typical effect |
| --- | --- | --- | --- |
| Level 1 to 2 | Cookies | More variations | Catches cookie-based injection |
| Level 2 to 3 | User agent, referer | More variations | Catches logging-related injection |
| Level 3 to 5 | Host header | Most variations | Broadest coverage, slowest run |
| Risk 1 to 2 | None | Heavier tests | Longer run, more timing noise |
| Risk 2 to 3 | None | Potentially data-changing | Requires disposable VM |

## Choosing settings for a specific learning objective

If the objective is to understand UNION injection, keep level and risk low and select `--technique=U`. The run will be fast and the evidence clear. If the objective is to discover hidden injection points, raise level but keep risk low. If the objective is to understand blind techniques, select B or T and keep risk low; the technique itself provides the challenge without adding destructive potential.

Matching settings to objectives is a professional habit. A scan with every option maximised is rarely the most informative one.

## Comparing runs fairly

A valid comparison changes one variable at a time and uses a fresh session for every run. Record the command, the elapsed time, the number of parameters tested, the techniques that succeeded, and any application state changes. A table of four runs with level and risk varied makes a compact lab artefact.

## Reconciling results with the application code

After a comparison, inspect the local source. If raising level to 2 found a cookie injection, find the line where the cookie value is concatenated into SQL. If raising risk did not change the result, check whether the application has any code path where a heavier payload would matter. Connecting each setting to a concrete code behaviour is the goal of the exercise.

## Reporting settings

The report should list level, risk, technique, tamper scripts, session mode, and the request source. A reader who wants to reproduce the result needs all of them. Omitting the settings is one of the most common reproducibility failures in student reports.

## Final lab checklist

Write the command before running it and include level, risk, technique, and session mode. Use a fresh session for every comparison. Change one setting at a time. Record elapsed time, parameters tested, and any state change. Verify any new finding by manual replay. Use low risk for ordinary exercises and reserve higher risk for a disposable VM with a clear purpose. These habits keep experiments comparable and safe, which is the main reason the two settings are separated in the tool.

## Verification mindset for SQLMap work

Every SQLMap exercise should end with a short, explicit verification record. The first element is a positive control: a deliberately vulnerable local page that must produce the expected result with the chosen settings. If the positive control fails, the configuration is broken and every other result from that run is unreliable. The second element is a negative control: a harmless page with dynamic content that should produce no finding. If it does, the comparator markers are unsuitable for the application. The third element is a manual replay of the exact payload through a proxy, confirming that the observed signal follows the logical condition and is not produced by randomness, reflection, caching, or rate limiting.

The fourth element is session hygiene. After any change to the application, rerun with a fresh session so stored answers cannot mask the new state. The fifth is an honest coverage statement naming the parameters, places, techniques, and endpoints that were actually tested, together with those that were not. A clean result supported by these five elements is meaningful; a clean result without them is only an absence of output.

This discipline applies whether the note you are reading is about a technique family, a command option, or a troubleshooting procedure. The tool automates a pipeline of inferences, and each inference can fail silently. Verification is how a tester converts the tool's output into a claim that another person can check. Record the command, the payload, the response, the manual replay, and the conclusion, and keep the evidence in a protected local directory until the lab is cleaned up.
## Recording assumptions in the lab notebook

A SQLMap run depends on assumptions that are easy to forget: which DBMS is in use, which identity is active, which request file was captured, which settings were chosen, and which session state was present. Write these down before the run rather than reconstructing them afterwards. When a result is surprising, the notebook lets you identify which assumption changed. This is especially important in a lab where several applications or databases may be running at once and where a snapshot restore can quietly return the target to an earlier state.

A short table with columns for the command, the target, the identity, the settings, the outcome, and the verification step is enough. Keep it with the redacted evidence bundle so a reader sees the claim and the conditions under which it was made. This habit is useful far beyond SQLMap and is one of the clearest differences between structured testing and simply running tools.
## References

- [SQLMap Usage Wiki](https://github.com/sqlmapproject/sqlmap/wiki/Usage) - SQLMap developers, revised 2026. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) - OWASP, current. Accessed 2026-11-25.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) - OWASP, current. Accessed 2026-11-25.
- [SQLMap Source Repository](https://github.com/sqlmapproject/sqlmap) - SQLMap developers, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
