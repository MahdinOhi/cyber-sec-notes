---
title: Nikto Output Formats
aliases:
  - Nikto Output Formats
  - Output-Formats-Nikto
tags:
  - web-security
  - nikto
  - reporting
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Nikto Output Formats

> [!info]+ Key idea
>
> Nikto can write findings as plain text, HTML, CSV, JSON, XML, or SQL. The format is chosen with `-Format`, the destination with `-output`, and the format can be inferred from the file extension. Choosing the right format turns a scan into evidence that a person can read or a script can parse.

## Why output format matters

A scan is only useful if its results reach the right audience. A human reader wants a readable summary with clear descriptions. A script wants structured data with stable fields. A database wants rows that can be queried over time. Nikto's multiple formats serve these different needs from a single scan.

The reporting phase formats findings that earlier phases already produced. Changing the format never changes the findings themselves. This is an important conceptual point: if a result is missing, changing from text to JSON will not recover it. The problem lies in the scan configuration, not the report.

> [!warning]+ Authorized use only
>
> Output files can contain internal URLs, paths, headers, and response fragments. Treat them as sensitive lab artefacts, redact secrets before sharing, and delete them during cleanup according to the lab policy.

## Choosing a format

The documented formats are:

`txt` plain text, the default and the most readable in a terminal.

`json` structured data, ideal for scripts and dashboards.

`xml` structured data used by older integration tooling.

`csv` comma-separated values, convenient for spreadsheets.

`htm` HTML, suitable for sharing with a human reader.

`sql` a file of generic INSERT statements for a chosen database schema.

`sqld` SQL direct, inserting findings into MySQL or PostgreSQL through DBI, with no `-output` required.

```bash
# Write one plain text file
nikto -h 127.0.0.1 -Format txt -output /tmp/nikto-lab.txt -nolookup -nocheck -nointeractive

# Write both text and JSON from one scan
nikto -h 127.0.0.1 -Format txt,json -output /tmp/nikto-lab -nolookup -nocheck -nointeractive

# Let the extension decide the format
nikto -h 127.0.0.1 -output /tmp/nikto-lab.json -nolookup -nocheck -nointeractive
```

Purpose of each form: the first is for reading, the second produces `nikto-lab.txt` and `nikto-lab.json` from one run, and the third shows the inferred-format behaviour documented in the wiki. When no format is given, Nikto derives it from the extension passed to `-output`.

## Plain text output

Plain text is the default and the format most learners see first. A typical report contains a header with the target address, hostname, port, and start time, followed by a sequence of findings and a closing line reporting how many hosts were tested. Each finding normally includes a path, a status line, and a description drawn from the message database.

No specific output is reproduced here because every finding depends on the target. When learning, open the generated file and identify its structural parts: the target block, the findings list, and the summary. That structure is what parsers for other formats replicate in data form.

Text is appropriate for a terminal session, a lab notebook, or a quick manual review. It is a poor choice for automation because the descriptions are human-readable prose that changes when the message database changes.

## JSON output

JSON is the best format for scripts. A Python parser using only the standard library can summarise a lab result:

```python
import json

with open('/tmp/nikto-lab.json', encoding='utf-8') as handle:
    data = json.load(handle)

# The exact keys depend on the Nikto version, so inspect the file first.
print('top-level keys:', sorted(data.keys()))
```

Explanation:

- `json.load` reads the file into Python objects.
- Printing the top-level keys is a safe first step because the schema can change between releases.
- A real script should inspect the structure once, then write field-specific parsing with a clear failure if the shape changes.

A lab exercise is to run Nikto in JSON, open the file, identify where findings are stored, and write a five-line script that counts them. This teaches both the tool and the habit of validating a data schema before depending on it.

## CSV and spreadsheets

CSV is convenient when a reviewer wants to sort and filter findings in a spreadsheet. It is less suitable for nested data because a finding may have several values. Use it for a simple lab list of path and description, and remember that commas inside descriptions are quoted by the format.

## HTML output

HTML is useful when sharing a result with someone who will open it in a browser. It is human-readable and can be attached to a lab report. The same caveats as text apply: it is not a stable machine interface. Check the generated page for secrets before sharing it, because request details may appear in the body.

## XML output

XML provides structured data for older tools that do not consume JSON. It is more verbose than JSON and less convenient in modern Python. Use it only when a downstream system requires it.

## SQL output and direct reporting

The `sql` format writes a file of INSERT statements using one of the documented schemas, such as `nikto_schema_mysql.sql` or `nikto_schema_postgresql.sql` found in the project documentation. This lets a tester import results into a local database and query trends over time.

The `sqld` format performs direct insertion into MySQL or PostgreSQL through DBI and does not require `-output`. This is an advanced feature that needs database credentials and a prepared schema. Keep it in a lab environment and never point it at a production database.

```bash
# Generate a SQL statement file for local import
nikto -h 127.0.0.1 -Format sql -output /tmp/nikto-lab.sql -nolookup -nocheck -nointeractive
```

## Saving positive responses

`-Save` writes the responses that produced findings into a directory, using a dot for automatic naming. This is valuable for learning: you can open the saved response and see exactly why a check matched. It is also sensitive, because saved responses can contain tokens, personal data, and configuration details. Store them in a protected lab directory and delete them during cleanup.

```bash
mkdir -p /tmp/nikto-evidence
nikto -h 127.0.0.1 -Save /tmp/nikto-evidence -nolookup -nocheck -nointeractive
```

## Display controls during a run

`-Display` controls what appears on screen, with documented values for showing redirects, received cookies, all successful responses, URLs requiring authentication, debug output, HTTP errors, progress, and verbose output. Progress display is useful in a long lab scan; debug output is useful when a plugin is not behaving as expected.

```bash
nikto -h 127.0.0.1 -Display P -nolookup -nocheck -nointeractive
```

Note that `-Display` controls the console, not the contents of an output file. A common mistake is expecting a display option to add fields to JSON output.

## Verifying an output file

After a run, confirm:

The file exists and has nonzero size.

The number of findings in the file matches what the console reported, allowing for format-specific grouping.

The target address and port in the header match the intended lab target.

No credentials or tokens appear in the file.

The file can be parsed or opened by the intended consumer.

The plugin and database versions used were recorded separately with `-Version`, because the output file may not include them.

## Common errors

An empty output file means the scan found nothing or the target was unreachable. Check the console summary first.

A file in the wrong format means `-Format` was omitted and the extension was not recognised. Set the format explicitly.

Two formats requested but only one file written usually means the base name or path was not writable, or the version handles multiple formats differently. Check the directory and the installed documentation.

A JSON parser fails means the file contains an error message rather than JSON, often from a failed scan. Inspect the first lines.

A SQL import fails means the wrong schema was used. Use the schema file shipped with the installed Nikto version.

A report shared with a colleague contains a session token means the output included raw request or response data. Redact before sharing.

## Comparison with ZAP reporting

ZAP's report generation is template-driven and exports a model of messages and alerts. Nikto's output formats are simpler and describe a flat list of findings from one scan. Neither replaces the other: ZAP gives context and evidence for application behaviour, Nikto gives a compact deployment-hygiene list. A complete lab report can attach both.

## Summary

Choose `-Format` for the audience: text or HTML for people, JSON or XML for programs, CSV for spreadsheets, and SQL for trend tracking. Use `-output` to name the file, `-Save` to retain evidence, and `-Display` to control the console. Verify the file, redact secrets, and record the database version alongside it.

## Verification and evidence for Nikto work

A Nikto result is a list of candidates derived from a general database. Turning that list into trustworthy findings requires a short, repeatable verification process. The first step is to establish what a negative response looks like on the target. Request a path that certainly does not exist and record its status code, body text, and length. Applications that return a custom error page with status 200 will otherwise make almost every guess look like a successful find. The documented options that define negative responses should be set from this observation rather than copied from a tutorial.

The second step is to record the scanner's own versions. Plugin and database revisions change what Nikto detects, so a result without a version record cannot be reproduced. The third step is to open each candidate manually through a browser or a proxy such as ZAP and read the actual response. A finding is supported when the content matches what the path name claims and differs meaningfully from the negative baseline. A custom error page, a single-page application shell, or a catch-all redirect is not evidence of an exposed file.

The fourth step is classification. Configuration findings such as a missing header or a directory listing are directly observable. Dangerous-file findings require content inspection. Version findings require confirmation against authoritative sources and, in a lab, against the local machine. Injection-style hints require a dedicated tool. Each class gets a different level of trust and a different verification method.

The fifth step is to record rejected candidates with reasons. A finding that is false for a soft-404 application may be true for a different application, so the reason must name the evidence. Keeping a short register of rejected findings prevents repeated investigation and makes an audit trail. The sixth step is to state coverage limits: the tuning categories used, the plugin set, whether authentication was supplied, and the fact that the database is not exhaustive. A clean Nikto run says that the selected checks produced no findings; it does not say the server is secure.

The seventh step is remediation and re-verification. Remove the file, correct the configuration, or patch the component, then rerun the identical command and confirm the specific finding disappeared. Also request the URL manually after the change, because a finding can vanish from a report when the negative-response rule changes rather than when the issue is fixed.

These steps apply to every topic in this series, whether the scan targets dangerous files, default content, headers, or banners. They are quick in a small lab and they are the difference between a transcript and an assessment. Keep the evidence local, redact any sensitive values, and delete saved responses and output files during cleanup. All scans remain inside a local intentionally vulnerable application or a lab server you own on a private network.
## How this topic fits the wider web test

Nikto answers a narrower question than a proxy-based scanner. It asks whether a web server has predictable files, default content, misleading banners, and configuration weaknesses. It does not ask whether a parameter is injectable, whether a session can be bypassed, or whether a business workflow can be abused. Those questions belong to the proxy-based tools and to manual testing. Keeping the questions separate is what makes a test report readable.

A sensible lab sequence starts with Nikto because it is quick and finds deployment mistakes that would otherwise be overlooked. It continues with browsing through a proxy, passive analysis of the traffic, crawling to discover more of the application, and active scanning of the local target. Any injection lead is then investigated with a dedicated tool on a deliberately vulnerable page. Every finding is manually validated, remediated, and re-tested with the command that found it.

The comparison between tools is educational. When Nikto and ZAP both flag a missing security header, the evidence is corroborated. When Nikto reports a default file that ZAP never visited, that is a reminder that scanners discover different surfaces. When a version banner attracts a Nikto finding but the local package list shows a different version, that is a lesson about trusting banners. Recording these agreements and disagreements teaches more than the finding list itself.

Defensively, everything Nikto checks is available to an attacker who knows the same database. The remediation is concrete: remove default content, delete backups, hide version information, patch components, configure security headers, and keep administrative interfaces off public networks. Running the same bounded Nikto command against a lab server before and after those changes gives a clean before-and-after demonstration.

Keep the lab boundary visible. Use only a local intentionally vulnerable application or a lab server you own, on a private address range. Take a snapshot before any run that may change state. Use dummy credentials if authentication is required. Redact output before sharing, and delete request logs, saved responses, and reports during cleanup.
## Final lab checklist

Record the target address and port, confirm the service is reachable with a simple request, note the Nikto plugin and database versions from the version option, derive negative-response values from a known-nonexistent path, choose tuning categories deliberately, take a snapshot, and run a bounded scan first. For each candidate, compare the response with the negative baseline, open it in a browser or proxy, and record a verdict with a reason. Apply remediation to one confirmed issue, rerun the identical command, and confirm that specific finding disappeared. State the coverage limits in the report. Redact output, delete saved responses, and restore the snapshot during cleanup. This checklist is short enough to use on every exercise and prevents most of the confusion that arises from soft error pages, misleading banners, and stale database versions.
## Closing reminder

A scanner report is a starting point for investigation, not a final judgement. The value of a finding comes from the evidence behind it and from the clarity of the scope statement beside it. Keep the lab local, keep the records short, and verify each claim by replaying the request that produced it.
## References

- [Nikto Export Formats](https://github.com/sullo/nikto/wiki/Export-Formats) â€” Sullo and contributors, current. Accessed 2026-11-25.
- [Nikto SQL Direct Reporting](https://github.com/sullo/nikto/wiki/SQL-Direct-Reporting) â€” Sullo and contributors, current. Accessed 2026-11-25.
- [Nikto Saving Requests and Responses](https://github.com/sullo/nikto/wiki/Saving-Requests-Responses-%26-Replaying) â€” Sullo and contributors, current. Accessed 2026-11-25.
- [Nikto Annotated Option List](https://github.com/sullo/nikto/wiki/Annotated-Option-List) â€” Sullo and contributors, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
