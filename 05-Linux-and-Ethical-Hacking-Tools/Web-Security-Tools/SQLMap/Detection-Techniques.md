---
title: SQLMap Detection Techniques
aliases:
  - SQLMap Detection Techniques
  - Detection-Techniques
tags:
  - web-security
  - sqlmap
  - detection
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SQLMap Detection Techniques

> [!info]+ Key idea
>
> SQLMap detects injection by asking the database questions and interpreting observable differences in responses, timing, or out-of-band callbacks. Each technique trades speed against reliability, and choosing the right one depends on what the local application reveals.

## The detection problem

Given a parameter, SQLMap must decide whether attacker-controlled input reaches a SQL query as syntax. It cannot see the server-side code. It can only send requests and observe responses. The detection problem is therefore an inference problem: find an input whose effect on the response cannot be explained by normal application behaviour.

The canonical probe is to send a logically true condition and a logically false condition for the same parameter and compare. If the application reliably treats them differently, that is strong evidence the condition is evaluated by the database. For example, `id=1 AND 1=1` versus `id=1 AND 1=2`. The first should return the original row; the second should return nothing. See [[SQL-Injection-Fundamentals]] for the parse-tree explanation.

> [!warning]+ Authorized use only
>
> All detection examples apply to local intentionally vulnerable applications only. Do not send detection payloads to public systems. Snapshot the lab VM before a run and restore it afterwards.

## The technique families

The `--technique` option selects letters: B for boolean-based blind, E for error-based, U for UNION query, S for stacked queries, T for time-based blind, and Q for inline queries. The default combines several so SQLMap can use whichever works.

Each family answers the same underlying question in a different way:

Boolean-based blind uses a difference in returned content as the signal.

Error-based uses a database error message that contains computed data.

UNION-based uses an appended query whose rows appear in the result.

Stacked queries use a second, separate statement after a semicolon.

Time-based blind uses response delay as the signal.

Inline queries inject a subquery into an existing expression that the application already evaluates.

```bash
# Select specific techniques for a local lab page
python3 sqlmap.py -u 'http://127.0.0.1/vulnerabilities/sqli/?id=1' \
  --technique=BEU --batch
```

This limits the run to boolean, error, and UNION techniques, avoiding stacked and time-based tests on a fragile local container. See [[Boolean-Based-Blind]], [[Error-Based-SQLi]], [[UNION-Based-SQLi]], [[Stacked-Queries]], and [[Time-Based-Blind]].

## Heuristics before payloads

SQLMap first tries to determine whether a parameter is dynamic and worth deeper testing. It compares responses to modified values, observes error behaviour, and looks for signs of escaping. `--smart` performs thorough tests only when heuristics are positive; `--skip-heuristics` tests everything.

Heuristics exist to save time on large parameter sets, but they can miss unusual injection points. In a lab exercise, run once with heuristics and once with `--skip-heuristics` on the same deliberately vulnerable page and compare which parameters are reported.

## Baselines and comparison

For every test, SQLMap needs a reference. It sends a benign request and records status, length, headers, body, and sometimes timing. Later responses are compared against that baseline.

The comparison can be steered explicitly:

`--string` names text that appears when a condition is true.

`--not-string` names text that appears when it is false.

`--regexp` supplies a regular expression to match.

`--code` selects an HTTP status code that indicates true.

`--titles` compares only page titles.

`--text-only` compares only textual content.

`--lengths` compares based on content length.

These options matter when a page contains random tokens or personalised content. Without explicit markers, the comparator may interpret a benign change as a successful injection, producing a false positive.

```bash
# Tell SQLMap how to recognise true and false on a custom local app
python3 sqlmap.py -r /tmp/lab-request.txt \
  --string='Welcome back' \
  --not-string='Access denied' \
  --batch
```

The strings are illustrative; use text that genuinely appears in the lab application.

## Why detection gives false positives

A false positive occurs when the comparator sees a difference and attributes it to injection when another cause is responsible. Common causes in a lab:

A rotating anti-CSRF token changes response length between requests.

A personalised greeting changes the body for every request.

A page shows a random recommendation or timestamp.

A rate limiter changes the status code after several requests.

A custom error page returns a distinctive body for malformed input but the application still handles the input safely.

A cache serves an older version of the page for one request.

In every case the response differs but the parameter is not injectable. The mitigation is to set explicit true and false markers, replay the exact payload manually, and check that the signal follows the logical condition rather than happening randomly. See [[Detection-Limitations]].

## Why detection gives false negatives

A false negative occurs when a real injection is not reported. Causes include:

The technique that would work was excluded with `--technique`.

Heuristics skipped a parameter that behaves oddly for harmless values.

Fingerprinting failed, so payloads for the wrong DBMS were generated.

The application encodes input in a way the generated payload does not satisfy, which is what tamper scripts address.

Authentication expired and every request returned the login page.

The comparator's markers were too strict, so true conditions were interpreted as false.

Data extraction would take longer than the allowed time.

A clean result is therefore not proof of safety. State which techniques and parameters were tested.

## Choosing techniques for a lab exercise

Different deliberately vulnerable applications expose different techniques. A practical order:

Start with UNION and error-based techniques on a page that displays database results, because they are fast and produce clear evidence.

Use boolean-based blind on a page that shows different content for existing and nonexistent records.

Use time-based blind when the application hides all content differences but still executes the query.

Avoid stacked queries unless the local application is known to support multiple statements.

Limit `--level` and `--risk` initially, then increase them if the first run is clean but a vulnerability is expected.

```bash
# A bounded first pass on a local app
python3 sqlmap.py -r /tmp/lab-request.txt \
  --level=2 --risk=1 --technique=BEU --batch
```

## Verification of a detected injection

A detection result should be confirmed before it is written into a report:

Run with `-v 3` to see the exact payloads sent.

Copy one payload and replay it through [[Proxy-ZAP|ZAP's proxy]] with the same cookies.

Send the logically true and logically false versions and compare the responses manually.

Confirm that the difference follows the condition rather than appearing randomly.

If possible, inspect the local application's source to see the concatenation that makes injection possible.

Apply the parameterised-query fix and rerun the identical SQLMap command to confirm detection disappears.

This cycle is the practical core of the SQLMap labs.

## Detection and defence

From a defender's side, detection attempts appear as repeated requests with SQL keywords, quotes, comment markers, and tautologies such as `OR 1=1`. Logging these patterns helps triage, and a web application firewall can add friction. Neither is a fix. Parameterised queries and least privilege remain the durable controls. See [[Remediation-SQLMap]].

## Common errors

The tool reports that the parameter is not injectable on a known vulnerable page means the technique or markers are wrong, or authentication was lost.

Every parameter is flagged as injectable means the comparator is misconfigured for a dynamic page.

The run is extremely slow means a blind technique was selected; try UNION or error-based on a page that displays results.

Fingerprinting fails means errors are suppressed; verify the DBMS locally and use `--dbms`.

Results differ between runs with no target change means a session file was reused or the target data changed.

## Summary

SQLMap detection is inference from observable differences. Boolean, error, UNION, stacked, inline, and time-based families encode the same question in different signals. Explicit true and false markers reduce false positives, technique selection reduces time, and manual replay of a payload is the only reliable confirmation. Detection produces leads; understanding produces conclusions.

## How a probe becomes an enumeration channel

Detection and enumeration are not separate worlds. Once SQLMap finds a payload that changes the response in a controlled way, that same payload shape becomes a channel for asking questions. A UNION that returns two marker strings can return a subquery result instead. An error-based wrapper that leaks one expression can leak a different expression. A boolean condition that distinguishes two pages can encode a comparison about a character.

This is why the technique you choose during detection determines the cost of every later question. An in-band technique returns many bits per request; a blind technique returns one. Understanding this makes the rest of SQLMap's behaviour predictable: blind runs are slow not because the tool is inefficient but because the channel is narrow.

## Worked comparison of true and false responses

Consider a lab page that returns `User found: alice` when a row exists and `No such user` otherwise. A tester can construct two requests by hand:

```text
GET /check?id=1 AND 1=1
GET /check?id=1 AND 1=2
```

The first should return the user row; the second should not. If both return the same page, the condition is not being evaluated by the database, and boolean techniques will not work. If the difference appears but disappears when the ID is changed, the difference may come from the ID rather than the condition, which is a sign of a dynamic page.

SQLMap automates this comparison but uses many variations to avoid relying on one particular syntax. At verbosity 3, a learner can watch the pairs of requests and responses and identify the pair that produced the signal. That pair is the evidence to record in a lab report.

## Comparison strategy and its limits

SQLMap typically compares status code, response length, content, and sometimes timing. A robust signal is one where the true and false responses are both stable and different. A fragile signal is one where either response changes for unrelated reasons.

Stability can be tested by sending the same request twice. If the responses differ, the page is dynamic and the comparator needs explicit markers. `--string` and `--not-string` are the most useful options in this situation because they reduce a complex comparison to a simple presence check.

The limit is that a dynamic page may not contain any stable string tied to the condition. In that case a different technique is needed. A UNION that returns a distinctive marker in a fixed position is often more reliable than trying to stabilise a chaotic page.

## Heuristics in more detail

Heuristics exist because testing every parameter with every payload would take too long on a large site. SQLMap sends benign variations to see whether a parameter is dynamic and whether the application reacts to escaping. A parameter that returns an identical page for all values may be static or may be vulnerable in a way that only a specific payload reveals.

`--smart` is conservative: it runs thorough tests only where heuristics are positive. This is good for large local applications with many parameters but can miss unusual cases. `--skip-heuristics` removes the filter and tests everything, which is slower and noisier. A lab exercise comparing the two on the same vulnerable page shows exactly what the heuristic decided.

## Technique selection as a search strategy

The default technique string combines families so SQLMap can find whichever works. Restricting with `--technique` is useful for three reasons: it speeds up a lab exercise, it avoids intrusive tests, and it produces clearer evidence of which family works on a particular application.

A sensible exploration order for a local target is UNION first on pages that display results, error-based second if errors are visible, boolean third if content differs, and time-based last. Stacked queries are a special case that depends on driver support.

## Custom markers and how to choose them

A good `--string` value is short, appears only in the true response, and does not change between requests. A good `--not-string` value appears only in the false response. Text such as a user name or a status word is usually better than a number, because numbers change with data.

Test markers manually before starting SQLMap: send the true and false requests and search the response bodies. If a candidate string appears in both, it is useless. If it appears in neither, choose another or use `--code`, `--titles`, or `--regexp`.

## Interaction with DBMS fingerprinting

Payload syntax depends on the database. A boolean condition using a substring function that exists in one DBMS may fail in another. If fingerprinting is uncertain, force a verified value with `--dbms` after checking the local database. A forced wrong value usually presents as all detection attempts failing with no clear error, which is easy to misdiagnose as a non-injectable parameter.

## Practical lab plan

Use a local application with two pages: one that renders query rows and one that hides them. On the first, run with `--technique=UE` and observe fast detection. On the second, run with `--technique=BT` and observe the slower request pattern. Record the payloads and the response differences. Write a paragraph explaining why the same underlying application code produces different technique requirements on two pages.

After applying parameterised queries to both, rerun each command with `--flush-session`. Both should be clean. This ties detection back to remediation.

## Recording technique evidence in a lab report

For each technique that succeeds, record four items: the payload, the response that indicated success, the DBMS function or construct used, and the manual replay result. This structure makes the finding defensible. A reader can see that the payload was not simply echoed, that the construct is meaningful for the identified database, and that the behaviour was reproduced independently.

## Selecting techniques for different local targets

A local application that prints query rows supports UNION and error-based tests. One that only says whether a record exists supports boolean. One that always returns the same page supports time-based. This mapping is worth writing down before a scan, because it predicts which families should work. If the predicted family fails, the fault is likely configuration rather than the application being safe.

## A short comparison table of technique cost

| Family | Requests per value | Needs output | Main noise source |
| --- | --- | --- | --- |
| UNION | One or few | Displayed rows | Reflection and type mismatch |
| Error | One or few | Error text | Generic error pages |
| Boolean | About n times log2(k) | Content difference | Dynamic content |
| Time | About n times log2(k), plus delay | Timing difference | Server load |
| Stacked | One | Observable side effect | Driver support |

This table is a planning aid, not a guarantee; real applications vary.

## References

- [SQLMap Usage Wiki](https://github.com/sqlmapproject/sqlmap/wiki/Usage) â€” SQLMap developers, revised 2026. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) â€” OWASP, current. Accessed 2026-11-25.
- [CWE-89](https://cwe.mitre.org/data/definitions/89.html) â€” MITRE, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
