---
title: SQLMap Output Analysis
aliases:
  - SQLMap Output
  - Output-Analysis-SQLMap
tags:
  - web-security
  - sqlmap
  - reporting
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SQLMap Output Analysis

> [!info]+ Key idea
>
> SQLMap reports what it inferred, not what is certainly true. Reading its output means understanding the verbosity levels, the session and traffic files, and the difference between an injectable parameter, a confirmed technique, and enumerated data.

## The output surfaces

SQLMap produces several kinds of output:

Console messages describing targets, parameters, tests, and results.

A verbosity-controlled stream that can include payloads, requests, response headers, and response bodies.

A session file holding learned information so a run can resume.

A traffic log written with `-t` containing all HTTP exchanges.

An output directory containing logs, dumped data, and result files in formats such as CSV, HTML, SQLite, and JSONL.

`--output-dir` selects the directory, `--results-file` records multi-target results, `--dump-file` names a dump, and `--dump-format` selects CSV, HTML, SQLite, or JSONL.

> [!warning]+ Authorized use only
>
> SQLMap output can contain lab credentials, session tokens, and database rows. Treat all artefacts as sensitive, redact before sharing, and delete them during cleanup.

## Verbosity levels

The documented `-v` levels are:

0 shows only Python tracebacks and critical or error messages.

1 is the default, adding informational and warning messages.

2 adds debug messages, useful for understanding the detection phase.

3 adds injected payloads, the best level for learning.

4 adds HTTP requests.

5 adds response headers.

6 adds response page content.

```bash
# Learning run that shows payloads
python3 sqlmap.py -r /tmp/lab-request.txt -v 3 --batch

# Traffic log for a lab report
python3 sqlmap.py -r /tmp/lab-request.txt -t /tmp/sqlmap-traffic.log --batch
```

Level 3 is the most educational: you see the exact payload SQLMap chose, which connects directly to the technique notes in this series. Level 4 and above produce large output and should be used briefly and deliberately.

## Reading a detection result

A report that a parameter is injectable means SQLMap observed a difference consistent with a technique. It does not by itself prove impact. The useful details are:

Which parameter was tested and in which place.

Which technique produced the evidence.

Which DBMS dialect was assumed.

The payload that succeeded, visible at verbosity 3.

The response difference that was treated as the signal.

To turn this into a trustworthy finding, replay the payload through a proxy and confirm the signal follows the logical condition. See [[Detection-Techniques]] and [[Detection-Limitations]].

## Reading an enumeration result

Enumeration output lists databases, tables, columns, and rows. A learner should check:

That the enumerated names correspond to the local application's actual database, verified locally.

That the row counts are plausible.

That dumped values are dummy lab data, not anything sensitive.

That the format chosen is suitable for the report.

`--count` returns row counts without dumping values, which is a good first step in a lab because it limits data volume.

## Session files

A session file allows a long blind extraction to resume. It also causes a common verification error: after remediation, old results are replayed from the session and the tool appears to still find injection. Use `--flush-session` to discard them or `--fresh-queries` to ignore stored query answers.

```bash
# Re-verify after a fix without stale results
python3 sqlmap.py -r /tmp/lab-request.txt \
  --flush-session \
  --batch
```

Record whether a run used a fresh or existing session in the lab notes.

## Traffic logs

`-t` writes all HTTP traffic to a text file. This is the best artefact for a lab report because it shows exactly what was sent and received. Redact cookies and tokens before sharing. A short excerpt with a payload and its response teaches more than a summary line.

## Parsing result files

A JSONL result file can be summarised with a small Python script:

```python
import json

count = 0
with open('results.jsonl', encoding='utf-8') as handle:
    for line in handle:
        line = line.strip()
        if line:
            json.loads(line)
            count += 1
print('records:', count)
```

Explanation:

- JSONL stores one JSON object per line, so it can be processed incrementally.
- Parsing each line validates that the file is well formed.
- Printing only a count avoids exposing lab data in the terminal.

Inspect the actual keys before writing field-specific analysis because the schema can change between releases.

## False signals in output

A parameter reported injectable because a page length changed may be a false positive if the page contains a rotating token. A technique reported successful may have relied on a timing difference caused by server load. An enumerated value may be a cached answer from a session. Each of these is caught by replaying the evidence, comparing with a baseline, and using a fresh session.

## Verification workflow

1. Run with `-v 3` and record the payload.
2. Capture one request and response through [[Proxy-ZAP|ZAP]].
3. Replay the payload manually and confirm the signal.
4. Send a harmless value and confirm the signal disappears.
5. Check the local application source for the concatenation.
6. Apply the fix, run with `--flush-session`, and confirm no injection is reported.
7. Attach a redacted traffic excerpt to the lab report.

## Common errors

"No injectable parameters" on a known vulnerable page means authentication, technique selection, tampering, or comparator markers are wrong.

Old findings after remediation mean the session was reused.

Huge output files mean verbosity was too high or `--dump-all` was used.

A JSON result file fails to parse means it contains an error message rather than JSON.

Traffic logs contain a session token means they were not redacted before sharing.

## Summary

SQLMap output spans console, verbosity levels, session, traffic log, and result files. Verbosity 3 is the learning setting, the traffic log is the evidence artefact, and a fresh session is essential for verification. Read a finding as an inference, replay the payload, and never share unredacted output.

## Reading a verbosity-3 trace

A verbosity-3 run prints the payload before it is sent. This is the most educational output mode. A learner should read a trace in three passes. First, identify the parameter being tested and the place it occupies. Second, read the payload and work out what syntactic context it assumes: does it close a quote, add a comment, or append a UNION? Third, find the response that followed and identify the exact signal the comparator used.

When a test fails, the trace shows why. A payload that produces a database error about syntax has the wrong prefix or suffix. A payload that produces a generic page has the wrong comparator marker. A payload that never appears in the traffic log means the parameter was not selected. This is much faster than guessing options.

## Structure of a lab evidence bundle

A useful evidence bundle for a lab report contains:

The saved request with secrets redacted.

The exact command line, including verbosity, level, risk, technique, and session options.

A short traffic log excerpt showing one true and one false payload with their responses.

The version of SQLMap and the verified database version.

The vulnerable code snippet and the corrected snippet.

The verification command after remediation and its outcome.

A coverage statement listing what was not tested.

Keeping these together means a reader can reproduce the finding without guessing.

## Interpreting enumeration output carefully

Enumeration output is a list of names and values from the lab database. It is tempting to treat it as authoritative, but it comes from the same inference channel as detection. If the DBMS was forced incorrectly, system-table queries may return partial or misleading results. If a session was reused, values may come from an earlier database state.

Cross-check with the local machine: list the database from the lab host and compare names and row counts. A mismatch is worth explaining in the report rather than ignoring.

## Working with the output directory

SQLMap creates a directory per target containing logs, session data, and dumps. `--output-dir` selects its parent. In a lab this directory can grow quickly when a dump is performed. Use `--dump-file` to write a dump to a chosen location and `--dump-format` to select CSV, HTML, SQLite, or JSONL. CSV is easy to read but may mangle special characters; SQLite preserves structure; JSONL is easy to parse line by line.

Protect this directory. It can contain test rows that look like real personal data even though they are dummy values. Delete it during cleanup.

## Result formats and multi-target runs

`--results-file` records a summary when several targets are scanned from a bulk file. `--crawl` discovers additional links from the target, and `--crawl-exclude` avoids paths such as logout. `--scope` filters hosts from proxy logs. These options expand coverage, which is useful in a local application with many pages, but they also expand the volume of output and the chance of testing unintended endpoints. Keep the scope anchored to the lab host.

## A small parser for a JSONL result

The following script prints a compact summary without exposing values:

```python
import json
from collections import Counter

kinds = Counter()
with open('results.jsonl', encoding='utf-8') as handle:
    for line in handle:
        if line.strip():
            record = json.loads(line)
            kinds[record.get('type', 'unknown')] += 1
for kind, count in sorted(kinds.items()):
    print(kind, count)
```

Explanation: each line is parsed independently, unknown shapes are counted rather than crashing, and only aggregate counts are printed. Inspect the file's keys once before writing a field-specific parser.

## Redaction procedure

Before sharing any SQLMap artefact:

Search for the lab password and session cookie values and replace them.

Check request headers in the traffic log for tokens.

Check dumped rows for anything that resembles personal data, even if it is dummy data.

Remove local file paths that identify the test machine if the report is shared outside the lab.

Keep an unredacted copy only in a protected lab location if it is needed for remediation.

## Verification checklist

Confirm that the report's command matches the one actually run. Confirm that the session state is described. Confirm that a positive control was executed. Confirm that findings were manually replayed. Confirm that filtered or rejected findings have reasons. Confirm that the limitations section matches the coverage register.

## Keeping the evidence readable

A verbose trace can be thousands of lines. For a report, extract a small representative set: one baseline request, one true-condition payload, one false-condition payload, and their responses. Label each excerpt with what it demonstrates. A reader should be able to follow the logic without wading through every probe.

Redact session cookies and tokens in every excerpt. If a response contains a long database error, trim it to the part that carries the computed value. Keep the full log in a protected lab location in case a reviewer asks for it.

## Comparing before and after artefacts

Store the pre-fix and post-fix outputs with identical names apart from a stage marker. Use the same command in both cases and record it once. Diff the two outputs to show exactly what changed. A clean diff with no injection-related lines is stronger evidence than a narrative claim that the fix worked.

## Artefacts that should not be shared

A dump of application data, even dummy lab data, can teach bad habits if copied into a public document. A traffic log can contain session cookies. A session file can contain the full history of what was extracted. Keep all three local and delete them at cleanup. Share only redacted excerpts and the conclusions drawn from them.

## A complete evidence workflow

Start a lab run with a clear intention: detect injection on one parameter and enumerate one short value. Save the exact request. Run with verbosity 3 and a traffic log. When the run finishes, copy the successful payload and its response into a working note. Replay the payload through a proxy and record the same evidence independently. Apply the fix and rerun with a fresh session. Paste the before and after excerpts side by side. The result is a compact, defensible narrative.

This workflow is deliberately small. A common student mistake is to enumerate an entire database, producing a large file that is hard to reason about and hard to redact. One value proves the technique just as well.

## Understanding the session directory layout

SQLMap stores per-target data in a directory under its output location. It includes a SQLite session database, log files, and any dumped data. `--output-dir` changes the parent. Knowing the layout helps when a run must be paused and resumed or when a stale session is causing false results. `--purge` removes the entire local SQLMap data directory and should be used only on a lab installation where nothing valuable is stored.

## Reading result files safely

A CSV dump can be opened in a spreadsheet, but a dump containing dummy credentials should still be handled carefully. JSONL is convenient for scripts because each line is independent. SQLite preserves types and structure. HTML is easy to read but may embed request details. Choose the format based on the audience and redact accordingly.

## Verifying reproducibility

A result is reproducible when another person can run the same command against the same local application and see the same finding. This requires recording the tool version, the request, all options, the database version, and the application state. A lab report that omits these details cannot be reproduced, which limits its educational value.

## Final lab checklist

Keep one request file, one command line, one verbosity-3 trace, one redacted traffic excerpt, one manual replay record, and one before-and-after comparison. That small bundle is enough to support a finding and to prove remediation. Store it in a protected lab directory and delete it at cleanup. A larger bundle is harder to redact and harder for a reader to follow, so extract only the representative evidence that answers the question the report asks.

## Verification mindset for SQLMap work

Every SQLMap exercise should end with a short, explicit verification record. The first element is a positive control: a deliberately vulnerable local page that must produce the expected result with the chosen settings. If the positive control fails, the configuration is broken and every other result from that run is unreliable. The second element is a negative control: a harmless page with dynamic content that should produce no finding. If it does, the comparator markers are unsuitable for the application. The third element is a manual replay of the exact payload through a proxy, confirming that the observed signal follows the logical condition and is not produced by randomness, reflection, caching, or rate limiting.

The fourth element is session hygiene. After any change to the application, rerun with a fresh session so stored answers cannot mask the new state. The fifth is an honest coverage statement naming the parameters, places, techniques, and endpoints that were actually tested, together with those that were not. A clean result supported by these five elements is meaningful; a clean result without them is only an absence of output.

This discipline applies whether the note you are reading is about a technique family, a command option, or a troubleshooting procedure. The tool automates a pipeline of inferences, and each inference can fail silently. Verification is how a tester converts the tool's output into a claim that another person can check. Record the command, the payload, the response, the manual replay, and the conclusion, and keep the evidence in a protected local directory until the lab is cleaned up.
## References

- [SQLMap Usage Wiki](https://github.com/sqlmapproject/sqlmap/wiki/Usage) â€” SQLMap developers, revised 2026. Accessed 2026-11-25.
- [SQLMap Source Repository](https://github.com/sqlmapproject/sqlmap) â€” SQLMap developers, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: Reporting](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) â€” OWASP, current. Accessed 2026-11-25.
