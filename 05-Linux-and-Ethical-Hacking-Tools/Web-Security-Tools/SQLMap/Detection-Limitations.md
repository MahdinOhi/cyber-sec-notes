---
title: SQLMap Detection Limitations
aliases:
  - SQLMap False Positives and Negatives
  - Detection-Limitations
tags:
  - web-security
  - sqlmap
  - accuracy
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SQLMap Detection Limitations

> [!info]+ Key idea
>
> SQLMap infers injection from differences in responses, timing, and callbacks. Because those differences can have other causes, automated detection inevitably produces false positives and false negatives. Confirmation by replaying the exact payload and understanding the application is mandatory.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Why automated detection cannot be perfect

A scanner observes outputs, not server-side code. It asks whether a modified input changes the response in a way consistent with SQL evaluation. But many application behaviours can produce the same observation: a rotating token changes response length, a cache serves a stale page, a rate limiter changes status, a random recommendation changes content. No rule can distinguish these causes with certainty from outside the process.

The design consequence is a trade-off. A detector that raises an alert on any suspicious difference will catch most vulnerabilities and many false positives. A detector that requires overwhelming evidence will have few false positives and miss subtle cases. SQLMap sits between, with options that let the tester move along this trade-off.

> [!note]+ The general rule
>
> A scanner produces evidence, not conclusions. The tester's job is to decide whether the evidence is explained by injection or by something else.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## False positives: causes

Dynamic content is the most common cause. A page containing a CSRF token, a timestamp, a greeting, or a random identifier changes between requests regardless of the payload.

Custom error pages can look like successful injection if a rule interprets a distinctive error body as a database error.

Caching and proxies can serve different versions of a page to different requests.

Reflection is not injection. An application that echoes user input into HTML can make a payload appear to work even though no query is involved.

Rate limiting can change status codes after many requests, which a comparator may interpret as a true-condition difference.

Session expiry can make later responses uniformly different from the baseline.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Detecting a false positive

Apply these checks:

Replay the exact payload through a proxy and read the request and response.

Send the same logical condition twice and check that the signal is stable.

Send a harmless value with similar syntax and check whether the signal also appears.

Change the condition and confirm the signal changes in the predicted way.

Use a database-specific expression whose result could not come from simple reflection.

Use `--string`, `--not-string`, `--regexp`, or `--code` to give the comparator a stable true and false marker.

If the signal follows randomness rather than the condition, the finding is a false positive.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## False negatives: causes

Coverage gaps are the largest source. If the parameter was never sent to SQLMap, or the injection point is in a cookie at level 1, or the endpoint was never discovered, no test applies.

Authentication failures cause every probe to hit the login page.

A wrong `--dbms` generates payloads with unavailable functions, so all tests fail silently.

A wrong prefix or suffix means the payload never becomes valid syntax.

Input transformations require a tamper script; without it the payload arrives altered.

The working technique was excluded by `--technique`, or the comparator markers are too strict.

A session file replays cached answers from an earlier, different configuration.

Blind extraction may exceed the available time, so data is partially recovered or not at all.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Detecting a false negative

A clean result is meaningful only if the test had a positive control. In a lab, keep one deliberately vulnerable page and confirm the expected finding before trusting a clean run on another page. Verify that requests reached the authenticated application with `-v 4`, that the target parameter was in those requests, and that the DBMS was correctly identified. Then try raising level, adding cookies, using `--skip-heuristics`, or changing technique families.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Confidence in SQLMap results

Unlike ZAP, SQLMap does not expose a separate risk and confidence pair for each finding. Its output is a statement that injection was detected by a technique. The strength of that statement varies: error-based and UNION results that display computed data are strong; timing-only results are weaker because of noise. Treat the technique as a confidence indicator and record it in the report.

See [[Risk-and-Confidence]] in the ZAP series for the general two-axis model.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## The role of manual replay

Manual replay is the single most effective control. It converts a black-box inference into an observed fact:

Copy a payload from a verbosity-3 run.

Open [[Proxy-ZAP|ZAP's]] request editor and paste it into the original request with the same cookies.

Send it and read the response.

Send the logically opposite payload and compare.

Inspect the local application source if available, to see whether concatenation exists.

Apply the fix and replay the same request again.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Reporting honestly

A trustworthy lab report states:

The target and scope.

The tool version and options, including level, risk, technique, and tamper scripts.

Whether authentication was used and how it was verified.

The technique that detected the injection.

The manual verification steps and their outcome.

Findings judged false positives and the reasons.

Known gaps: parameters not tested, techniques not used, endpoints not discovered.

This is more useful than a raw tool transcript because it tells the reader how much weight to give each claim.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## A lab experiment in false results

1. Start a local deliberately vulnerable application and a second harmless page with random content.
2. Scan the vulnerable page and record the finding.
3. Scan the random page with the same options and observe whether any false finding appears.
4. Add explicit true and false string markers and compare the false-positive count.
5. Scan the vulnerable page at level 1 without cookies, then at level 2 with cookies, and compare coverage.
6. Write a short paragraph explaining the differences.

This makes the trade-off concrete and memorable.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Detection and defence

From a defender's side, the same limits apply in reverse: a WAF may miss encoded payloads and generate false alarms on harmless input. The durable fix is parameterised queries. Logging and rate limiting are useful for detection but are not controls.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Summary

False positives arise because response differences have multiple causes; false negatives arise because tests may never reach a real injection. SQLMap's options move the trade-off but cannot remove it. Use positive controls, explicit markers, manual replay, honest scope statements, and the same command after remediation.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## A formal view of the inference problem

Let `R0` be the baseline response to a benign request. Let `R1` be the response to a payload encoding condition `C = true` and `R2` the response to `C = false`. The scanner wants to decide whether the application's output function depends on `C`. It observes `D = compare(R1, R2)`, where compare may examine status, length, content, or time.

The problem is that `D` can be nonzero for reasons unrelated to `C`: a random token, a changed recommendation, a cache, a rate limiter, or a session change. In probability terms, the scanner observes `P(D â‰  0 | no injection)` greater than zero. Lowering this probability requires stronger comparison rules, but those same rules raise `P(D = 0 | injection)`, the false-negative rate. There is no setting that makes both zero without additional information about the application.

The only way to add information is to use the tester's knowledge: choose stable markers, replay the payload, inspect the local code, and verify against a positive control. This is why human validation is not a bureaucratic step but a mathematical necessity.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## How each technique fails differently

UNION injection fails structurally: column count, types, and display path. Its false positives come from reflection. Error-based injection depends on disclosure; its false positives come from generic errors. Boolean injection depends on a stable content difference; its false positives come from dynamic content. Time-based injection depends on timing separation; its false positives come from load. Stacked injection depends on driver support; its false positives come from misread error changes.

Knowing the failure mode tells you what to check. A UNION failure calls for column and type checks. A boolean failure calls for marker checks. A timing failure calls for baseline measurements.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Positive and negative controls in a lab

A positive control is a known vulnerable page that must produce the expected finding. A negative control is a page known to be harmless that should produce no finding. Run both with the same options before trusting any other result. If the positive control fails, configuration is broken. If the negative control produces a finding, the comparator markers are unsuitable.

This is standard experimental practice applied to security tooling, and it takes only a few minutes. It also makes a report much stronger because the reader knows the tool was calibrated.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Building a false-positive register

For each rejected finding, record: the URL and parameter, the technique, the payload, the reason it is false, and who decided. A register prevents the same finding from being re-investigated in every future scan and provides an audit trail. In automation, an alert filter can encode the decision, but the written reason must remain.

Do not record a finding as false simply because it is inconvenient. The decision must be supported by a replay or by local source inspection.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Building a coverage register

For each test run, record: parameters tested, places covered (GET, POST, cookie, header), techniques enabled, level and risk, authentication identity, DBMS, and endpoints discovered. Any difference between this register and the application's actual surface is a potential false negative. The register is what allows an honest limitations section in a report.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Interaction with other tools

ZAP can provide the positive control in the form of a known alert on the same page, and its proxy view makes manual replay easy. Nikto can independently confirm server-level issues. None of these tools removes the need for validation; they provide additional evidence sources that can corroborate or contradict a finding. When two tools disagree, investigate rather than choosing the one you prefer.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## A complete lab experiment

1. Configure a local vulnerable application and a harmless dynamic page with random content.
2. Establish positive and negative controls with a chosen command.
3. Scan the dynamic page and record any false findings.
4. Add explicit `--string` and `--not-string` markers and compare.
5. Scan the vulnerable page at level 1 and level 2, comparing coverage of cookie values.
6. Use `--flush-session` between runs to avoid cached answers.
7. Record a false-positive register and a coverage register.
8. Write a short conclusion about which settings changed which results.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Reporting guidance

A trustworthy report separates confirmed findings, rejected findings with reasons, and untested areas. It states the controls used and the settings. It never claims that a clean scan proves absence of injection. See [[Output-Analysis-SQLMap]] for the evidence artefacts that support these claims.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Practical habits that reduce both error types

Four habits improve reliability more than any single option.

Use a positive control on every run. A known vulnerable local page confirms that the tool and configuration work.

Use a negative control with dynamic content. A page full of rotating tokens should not produce findings; if it does, the markers are wrong.

Replay every finding manually through a proxy. This catches reflection, rate limiting, and caching effects that a comparator cannot distinguish.

Use a fresh session after any change to the application. Stored answers are a silent source of stale results.

These habits are cheap and turn a scanner from a black box into an instrument whose behaviour you can reason about.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## How to describe uncertainty in a report

A report should not say "the parameter is injectable" without qualification when the evidence is weak. Better phrasing names the evidence: "the parameter produced a stable difference consistent with a true condition across three replays, using the boolean technique, and the local source contains string concatenation at the query construction point." That statement is either true or false and can be checked. A bare claim of injectability cannot.

Similarly, a clean result should be described as "no injection detected in the tested parameters and places with the stated settings", not "the application is not vulnerable to SQL injection". The first is accurate; the second is not supported by any bounded test.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Learning from disagreements between tools

If ZAP reports a SQL injection alert but SQLMap does not, investigate rather than choosing one. ZAP's active rules may have detected an error message that SQLMap's comparator did not treat as a signal, or SQLMap may have been configured with the wrong DBMS. If SQLMap reports injection but ZAP does not, the payload may have used a construct ZAP's rules do not cover. Each disagreement is a chance to understand both tools better.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Final lab checklist

For every detection result, replay the payload manually through a proxy, confirm the signal is stable over repeated requests, confirm that a harmless value does not produce the same signal, and check that a database-computed value appears when the technique claims to extract data. Keep positive and negative controls in the same lab. Use a fresh session after every application change. Record evidence, rejected findings with reasons, and untested areas. A result that passes these checks is trustworthy; one that does not is a lead to investigate, not a finding to report.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Verification mindset for SQLMap work

Every SQLMap exercise should end with a short, explicit verification record. The first element is a positive control: a deliberately vulnerable local page that must produce the expected result with the chosen settings. If the positive control fails, the configuration is broken and every other result from that run is unreliable. The second element is a negative control: a harmless page with dynamic content that should produce no finding. If it does, the comparator markers are unsuitable for the application. The third element is a manual replay of the exact payload through a proxy, confirming that the observed signal follows the logical condition and is not produced by randomness, reflection, caching, or rate limiting.

The fourth element is session hygiene. After any change to the application, rerun with a fresh session so stored answers cannot mask the new state. The fifth is an honest coverage statement naming the parameters, places, techniques, and endpoints that were actually tested, together with those that were not. A clean result supported by these five elements is meaningful; a clean result without them is only an absence of output.

This discipline applies whether the note you are reading is about a technique family, a command option, or a troubleshooting procedure. The tool automates a pipeline of inferences, and each inference can fail silently. Verification is how a tester converts the tool's output into a claim that another person can check. Record the command, the payload, the response, the manual replay, and the conclusion, and keep the evidence in a protected local directory until the lab is cleaned up.
> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## References

- [SQLMap Usage Wiki](https://github.com/sqlmapproject/sqlmap/wiki/Usage) â€” SQLMap developers, revised 2026. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP False Positives Guidance](https://owasp.org/www-community/Vulnerability_Scanning_Tools) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) â€” OWASP, current. Accessed 2026-11-25.
