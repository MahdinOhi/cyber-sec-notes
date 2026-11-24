---
title: Reconnaissance Reporting
aliases:
  - Reconnaissance Reporting
  - Recon Report Structure
tags:
  - reconnaissance
  - reporting
  - documentation
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Reconnaissance Reporting

> [!info]+ Key idea
>
> A reconnaissance report turns a pile of observations into a decision document. It states what was found, how confident the tester is, what was in scope, and what should happen next, with enough evidence that another person can reproduce or review the work.

> [!warning]+ Authorized use only
>
> Reports in this domain describe only lab work on `192.168.56.0/24` or authorized systems. Never include real personal data, credentials, or findings about systems outside the written scope.

## Introduction

The best reconnaissance is worthless if nobody can use the result. A report is the interface between the collection work and the decisions that follow: which hosts to scan next, which exposures to fix, and which findings need verification. It also protects the tester, because it records what was done, when, and under which authorization.

Many beginners treat reporting as an administrative task to be done at the end. In practice, a good report is built during collection. Commands, timestamps, and source URLs are recorded as work proceeds. If they are not captured at the time, they cannot be reconstructed reliably later.

This note explains what a useful reconnaissance report contains, how to structure it, how to express uncertainty, and how to keep the evidence traceable. It applies equally to an offensive assessment and to a defensive external asset review.

## Purpose and Audience

A report serves several audiences, and each needs something slightly different.

- The client or system owner wants to know what is exposed and what to fix first.
- The testing team wants to know what was covered and what remains to be examined.
- A defender wants indicators and context that can be turned into monitoring.
- An auditor wants evidence that the work was authorized, repeatable, and accurately recorded.

A single document can serve all of these if it separates findings from evidence and states scope clearly. Mixing them produces a document that is hard to use and easy to misunderstand.

## Core Principles

Four principles make a report useful.

First, every finding has a source. A hostname without a source is an assertion; a hostname with a source and timestamp is evidence. Second, confidence is stated explicitly. A certificate log entry and a live scan are not equally strong. Third, scope is stated at the beginning so that readers know what the document covers and what it deliberately excludes. Fourth, findings are prioritised rather than merely listed.

> [!important]+ Negative results matter too
>
> Record what was tested and found absent. A statement that no hosts responded in a particular range is valuable because it defines the boundary of the work. Omitting negative results makes coverage impossible to judge.

## Recommended Structure

A reconnaissance report does not need a rigid template, but a reliable structure helps. The following sections work well for most exercises.

- Scope and authorization, naming the exact domains, ranges, window, and permitted techniques.
- Executive summary, with a short statement of the most important observations.
- Methodology, describing the sources and tools used and the order of work.
- Findings, each with evidence, confidence, impact, and a recommended next step.
- Coverage and limitations, stating what was and was not examined.
- Appendices, containing raw command lists, tool versions, and full evidence files.

The executive summary should be short and free of jargon. A reader who stops after the first page should still understand the main exposure. Detailed evidence belongs later.

## Writing Findings

A finding is a single observation with context. A weak finding says that a subdomain exists. A strong finding says that a subdomain was discovered in a certificate log on a given date, resolved to an address in the lab range when checked, and should be verified because the owner is unknown.

Each finding should contain:

- A clear title that names the asset or issue.
- The observation stated in plain language.
- The evidence, including the command or source and the time.
- A confidence label of high, medium, or low.
- The reason it matters, such as unexpected exposure or unclear ownership.
- A recommended action, such as verification, removal, or escalation.

Avoid presenting a hypothesis as a confirmed fact. If a technology fingerprint suggests a particular framework, say that the headers and cookies suggest it, not that the framework is certainly in use.

## Confidence and Provenance

Confidence is a practical tool for managing uncertainty. A simple scale is enough.

| Level | Meaning | Example |
| --- | --- | --- |
| High | Confirmed by direct observation or two independent primary sources | A host answered a scan and the address is in the lab range |
| Medium | One primary source, or several agreeing secondary sources | A hostname appears in a certificate log but was not resolved |
| Low | A single secondary source or conflicting data | A technology inferred from one header |

Provenance is the record of where a datum came from. It includes the source name, the exact query, the retrieval time, and the file that holds the raw response. A finding without provenance cannot be audited and should be treated as a note rather than evidence.

## Practical: Generating a Finding Table

The report can be assembled from structured files produced during collection. The script below reads a tab-separated inventory and produces a Markdown table with a confidence field.

```python
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "inventory.tsv"
rows = []

for line in path.read_text().splitlines():
    parts = line.split("\t")
    if len(parts) < 3:
        continue
    name, source, state = parts[0].strip(), parts[1].strip(), parts[2].strip()
    confidence = "high" if state == "resolved" else "medium"
    rows.append((name, source, state, confidence))

report = Path.home() / "recon-lab" / "outputs" / "findings.md"
lines = ["| Asset | Source | State | Confidence |",
         "| --- | --- | --- | --- |"]
lines += [f"| {n} | {s} | {t} | {c} |" for n, s, t, c in rows]
report.write_text("\n".join(lines) + "\n")
print(f"Wrote {len(rows)} findings to {report}")
```

The script uses only `pathlib`. It assigns high confidence only when the inventory records a resolved state, and medium confidence otherwise. Expected output is a Markdown table that can be pasted into a report. The logic is deliberately simple so that it can be checked by eye; a more complex scoring system would need tests.

## Recording Commands and Versions

A reproducibility appendix lists the exact commands used and the versions of the tools. This is especially important because Nmap output changes between releases and third-party APIs change without notice.

```bash
# Capture tool versions at the start of an engagement
nmap --version | head -n 2
python3 --version
curl --version | head -n 1

# Record every command executed during collection
script -q -c 'nmap -sn -T3 192.168.56.0/24' \
  ~/recon-lab/evidence/session-typescript.txt
```

The `script` command records a terminal session, including the commands and their output, into a typescript file. It is a simple way to preserve evidence without copying text manually. In the lab, the recorded session contains only authorized activity.

Expected result is a file showing the commands and their output. Keep this file with the report so that a reviewer can see exactly what happened.

## Prioritisation

Not every finding deserves the same attention. A useful prioritisation combines exposure and impact. Exposure describes how easily an asset can be reached. Impact describes what a compromise would affect. A high-exposure, high-impact asset is urgent; a low-exposure, low-impact asset can wait.

A third factor is confidence. A low-confidence finding should be verified before it drives a costly remediation. Presenting an unverified item as urgent wastes effort and damages trust. The recommended next step for a low-confidence finding is usually verification rather than remediation.

> [!tip]+ State the next step, not just the problem
>
> A finding that ends with "investigate ownership before scanning" is more useful than one that ends with "possible exposure". Give the reader an action they can take.

## Coverage and Limitations

This section is often omitted and should not be. It states which techniques were used, which ranges were examined, and which were not. It also names the factors that limit confidence: cached DNS answers, incomplete certificate data, hosts that block ICMP, and public sources that may be stale.

A clear limitations section prevents a reader from concluding that the inventory is complete. It also protects the tester from being held responsible for assets that were outside the agreed boundary. Be specific: say that word-list enumeration used a small lab list, not that enumeration was exhaustive.

## Detection and Defensive Value

A reconnaissance report is useful to defenders as well as testers. It shows what an outside observer can learn, which is the same information an adversary would use. Defensive recommendations follow naturally: reduce unnecessary public records, monitor certificate logs for new names, maintain an asset inventory, and investigate assets with unclear ownership.

Where an active technique was used, note the likely observable traces. A port scan produces connection attempts and firewall logs. A DNS word-list attack produces queries for nonexistent names. Recording this helps the blue team understand what to look for and demonstrates that the test considered detection.

## Common Errors

One error is writing the report only at the end, when details have been forgotten. Another is including raw output without explanation, which buries the reader. A third is using absolute language such as "proves" for evidence that only suggests.

A fourth is failing to separate observation from interpretation. The observation is that a header contains a particular value. The interpretation is that a specific framework is in use. Keep them in separate sentences so that a reader can disagree with the interpretation without rejecting the evidence.

## Report Templates and Reuse

Consistency helps readers. A template defines the headings and the minimum content for each section, so that an urgent finding is not skipped in one report and a limitations section is not forgotten in another. The vault provides a reconnaissance report template in `09-Tool-Usage-Templates/`; use it as a starting point and adapt it to the engagement.

A template should not turn the report into a rigid form. Different exercises need different depth. A short lab report may contain only scope, findings, and evidence, while a professional assessment needs a full executive summary, methodology, and appendices. The rule is to omit empty sections rather than fill them with placeholders.

When reports are generated from scripts, keep the prose sections written by a person. Automated tables and inventories are useful, but narrative judgements about impact and priority require human reasoning. Mixing the two cleanly is easier when the generated parts live in clearly marked appendices.

## Handling Sensitive Findings

Some reconnaissance findings are sensitive even in a lab context. A public record may contain a personal name, a configuration file may contain a token, and a discovered service may be clearly out of scope. A report should record enough to explain the observation without reproducing the sensitive value.

The standard approach is to redact. Show that a token was found and where, but do not include the token itself. Show that a personal contact appeared, but do not copy the full contact details. If an out-of-scope system was observed, note the observation and state explicitly that it was not tested.

> [!warning]+ Never include real secrets
>
> A report is circulated more widely than a working notebook. Never paste real credentials, session tokens, or private keys into one. In this domain, use only dummy values created for the lab.

## Advanced Considerations

Mature reporting is generated from structured data. Collection writes JSON or XML files, a transformation step produces a findings table, and a template fills the report. This makes reports consistent and reduces transcription errors. The automation patterns are covered in [[Reconnaissance-Automation]].

Another advanced practice is change reporting. Instead of describing a single snapshot, the report describes what changed since the previous assessment. New assets, removed services, and changed records are often more important than the static inventory. This requires stable identifiers and careful deduplication.

## Presenting Evidence Without Overwhelming the Reader

Raw output belongs in appendices, not in the main body. The body should contain a short statement of each finding and a pointer to the evidence file that supports it. A finding that needs three pages of XML to understand is usually a finding that has not been interpreted properly. The tester's job is to read the evidence and explain it.

A good compromise is to include a small excerpt in the finding and the full file in an appendix. For example, a finding about an open port may quote the single relevant line from an Nmap text report and refer to the complete XML file by name and date. This keeps the narrative readable while preserving the ability to check the claim.

Tables work well for inventories because they compress many similar facts. They work poorly for explanations. Do not put a long technical argument in a table; use a paragraph instead. This distinction is the same one applied throughout the vault notes: tables compare, paragraphs explain.

## Reviewing Your Own Report

Before a report is delivered, read it as if you knew nothing about the exercise. Ask whether the scope is clear, whether each finding states its source, and whether the priority recommendations follow from the evidence. Check that negative results and limitations are present. Verify that every command shown is one that was actually run and that no illustrative output is presented as observed output.

A second review should check consistency between the main body and the appendices. A common error is a finding that cites an evidence file that was never created, or a version number that does not match the tool used. These mistakes are easy to fix before delivery and damaging afterwards.

A final habit is to keep a short change log with the report. Note when the draft was written, what was added after review, and which evidence files were regenerated. This is especially useful in longer engagements where findings evolve as more scans are run. It prevents the report from quietly drifting away from the evidence it cites.

## Knowledge Check

- Why should scope be stated at the beginning of a report?
- What four fields should every finding contain?
- Why is a negative result worth recording?
- How does confidence differ from impact in prioritisation?

## References

- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [NIST SP 800-115: Technical Guide to Information Security Testing](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-25.
- [MITRE ATT&CK: Reconnaissance Tactic](https://attack.mitre.org/tactics/TA0043/) — MITRE, current. Accessed 2026-11-25.
- [OWASP Testing Guide: Reporting](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [Python pathlib Documentation](https://docs.python.org/3/library/pathlib.html) — Python Software Foundation, current. Accessed 2026-11-25.
- [Nmap XML Output](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
