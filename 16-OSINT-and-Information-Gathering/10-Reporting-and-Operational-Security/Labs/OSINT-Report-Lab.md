---
title: "OSINT Report Lab"
aliases:
  - OSINT Report Practical
  - Final Report Lab
tags:
  - osint
  - reporting
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# OSINT Report Lab

> [!info]+ Key idea
>
> In this lab you turn a small set of owned-source observations into a complete OSINT report. You write findings with evidence IDs and confidence, separate assessments from facts, state limitations, and hash the finished file.

This is the final reporting lab. It uses only synthetic or owned material. If you do not own a domain, use the offline dataset in the Python section. Do not investigate a private person. The report you produce should follow [[OSINT-Report-Template]] and the guidance in [[Report-Writing]].

> [!warning]+ Authorised material only
>
> Use a domain you own, an explicitly authorised target, or the synthetic dataset supplied here. Keep the research inside a dedicated browser profile and store the report with restricted access. Do not include personal data that the question does not need.

## Objective

By the end of this lab you will be able to do five things. First, define a bounded research question about an owned target. Second, build source records and evidence records from a small collection. Third, write findings with evidence citations and confidence levels. Fourth, write assessments, limitations, and open questions in separate sections. Fifth, generate the report from structured data and hash the saved file.

The deliverable is one short report. The point is not volume. The point is that every statement can be traced back to a record.

## Difficulty

Intermediate. You need basic Python and familiarity with the earlier notes in this module. You should already understand the five evidence classes in [[Evidence-Records]] and the confidence scale in [[Confidence-Assessment]].

Estimated time: 90 to 120 minutes.

## Prerequisites

Confirm the following before you begin.

1. You have a research question about a domain you own, or you use the synthetic dataset below.
2. You have read [[Investigation-Planning-Reporting]], [[Research-Questions-Reporting]], and [[OSINT-Report-Template]].
3. You have a research browser profile with no personal sign-ins. See [[Browser-Isolation]].
4. You have an access-controlled lab folder that is not inside a personal sync directory.
5. You have Python 3.11 or newer with the standard library.

You do not need API keys or live collection for this lab. The synthetic dataset is enough to practise the writing discipline.

## Required Tools

| Tool | Purpose | Notes |
|---|---|---|
| Python 3 | Generate records and report text | Standard library only |
| A text editor | Review and refine the report | Any editor works |
| A terminal | Run the scripts | Bash or PowerShell |
| SHA-256 tool | Hash the saved report | `sha256sum` or `Get-FileHash` |
| ExifTool | Optional metadata check on exported files | https://exiftool.org/ |

All examples use synthetic values and contact no network service.

## Environment Setup

Create a dedicated folder for the lab.

```bash
mkdir -p ~/osint-lab/report-lab/{data,reports}
chmod 700 ~/osint-lab/report-lab
```

The braces create two subfolders. `chmod 700` restricts access on Linux and macOS. On Windows, set folder permissions through the file properties dialog. Do not place the folder inside a cloud sync directory.

Activate the research virtual environment you created in an earlier tool lab, or create a new one.

```bash
python3 -m venv ~/osint-venv
source ~/osint-venv/bin/activate
```

On Windows PowerShell, use `C:\osint-venv\Scripts\Activate.ps1`. Record the date and UTC time when you start.

## Scope and Authorization

Write a scope statement with four parts.

1. Target: your owned domain, or the synthetic dataset in this lab using the reserved `.example` suffix.
2. Activity: passive observation and report writing from the supplied records.
3. Forbidden activity: active scanning, login attempts, contacting people, collecting private data, and identifying private individuals.
4. Stop condition: stop if any record contains personal data beyond the question, or if you cannot keep the report inside an access-controlled folder.

> [!important+] Synthetic option
>
> If you use the supplied dataset, the target is `osint-lab.example`, a domain reserved for documentation. All values are invented for practice. No network request is needed. Label the report as a synthetic exercise.

## Procedure

1. Write the research question with an identifier, using [[Research-Questions-Reporting]].
2. Define the scope and stop condition before creating records.
3. Create two source records from the synthetic dataset. Use [[Source-Documentation-Reporting]].
4. Create three evidence records, each with an evidence ID, source ID, observed UTC, method, class, and digest. Use [[Evidence-Records]].
5. Classify each statement as observed fact, source claim, corroborated finding, analytical assessment, or unverified assumption.
6. Rate source reliability with a reason. Use [[Source-Reliability-Reporting]].
7. Assign confidence to each finding using the rule set in [[Confidence-Assessment]].
8. Write one analytical assessment with at least two alternatives and a disconfirming condition. See [[Analytical-Assessments]].
9. Write limitations linked to findings and a small open questions section.
10. Generate the report from the records, save it, hash it, and review it as a sceptic.

Keep the records as the source of truth. Generate the report from them instead of writing it by hand.

## Commands and Code

### Create the synthetic dataset

Objective: write source records, evidence records, and findings to a JSON file.

Dependencies: Python 3.11 or newer, standard library only, no network access.

```python
import json
from pathlib import Path

work = Path.home() / "osint-lab" / "report-lab" / "data"
work.mkdir(parents=True, exist_ok=True)

sources = [
    {
        "source_id": "SR-001",
        "source_type": "certificate log",
        "publisher": "public log operator",
        "url": "https://crt.sh/?q=osint-lab.example",
        "observed_utc": "2026-11-27T12:00:00+00:00",
        "publication_date": "2026-06-01",
        "claim": "A certificate was issued for a lab host name",
        "reliability": "high",
        "reason": "Public log with entry identifier and timestamp",
    },
    {
        "source_id": "SR-002",
        "source_type": "public DNS",
        "publisher": "public resolver operator",
        "url": "locator: public DNS query for lab host, A record",
        "observed_utc": "2026-11-27T12:05:00+00:00",
        "publication_date": "not stated",
        "claim": "The resolver returned an address for the lab host",
        "reliability": "high",
        "reason": "First-hand response captured and recorded",
    },
]

evidence = [
    {
        "evidence_id": "EV-001",
        "source_id": "SR-001",
        "observed_utc": "2026-11-27T12:00:00+00:00",
        "method": "passive log query",
        "class": "source claim",
        "value": "Certificate entry for lab host",
        "digest": "synthetic-placeholder-not-a-real-digest",
    },
    {
        "evidence_id": "EV-002",
        "source_id": "SR-001",
        "observed_utc": "2026-11-27T12:01:00+00:00",
        "method": "local save of log entry",
        "class": "observed fact",
        "value": "Log entry viewed and saved",
        "digest": "synthetic-placeholder-not-a-real-digest",
    },
    {
        "evidence_id": "EV-003",
        "source_id": "SR-002",
        "observed_utc": "2026-11-27T12:05:00+00:00",
        "method": "passive DNS query",
        "class": "observed fact",
        "value": "Resolver returned address for lab host",
        "digest": "synthetic-placeholder-not-a-real-digest",
    },
]

findings = [
    {
        "finding_id": "F-001",
        "question_id": "Q1",
        "statement": "A lab host name appears in both a certificate log and a public DNS answer",
        "class": "corroborated finding",
        "evidence_ids": ["EV-001", "EV-003"],
        "confidence": "moderate",
        "reason": "Two independent source types agree but show records rather than live service",
        "limits": "No source establishes current service or ownership",
    }
]

dataset = {"sources": sources, "evidence": evidence, "findings": findings}
path = work / "dataset.json"
path.write_text(json.dumps(dataset, indent=2, sort_keys=True), encoding="utf-8")
print("wrote", path.name)
```

Key functions: `mkdir` creates the lab folder, `json.dumps` writes a stable file, and `write_text` saves it. The digest values are explicit placeholders, not real hashes. Never present a placeholder as a real digest. In a live exercise, replace them with digests from your own files. See [[Hashing-Collected-Files]].

Input: the literal synthetic data. Output: `dataset.json`. Code validation for this example is NOT_TESTED in this environment.

### Generate the report

Objective: produce a markdown report from the dataset.

```python
from datetime import datetime, timezone

data = json.loads((work / "dataset.json").read_text(encoding="utf-8"))

lines = [
    "# OSINT Report: Lab Domain Public Host Audit (Synthetic Exercise)",
    "",
    f"Generated: {datetime.now(timezone.utc).isoformat()}",
    "Version: 1",
    "Author role: OSINT lab student",
    "",
    "> [!info]+ Key idea",
    ">",
    "> A lab host name appears in two independent public sources. Confidence is moderate because the sources show records rather than live service.",
    "",
    "## Research Question",
    "Q1: Which host names appear in public records for the lab domain?",
    "",
    "## Scope",
    "Target: osint-lab.example (synthetic). Activity: passive record review. Forbidden: active scanning, private data, contact with people. Stop condition: any personal data or loss of access control.",
    "",
    "## Method and Sources",
    "Passive observation only. Source types: certificate log, public DNS. No network request was made in this synthetic exercise.",
    "",
    "## Findings",
]
for finding in data["findings"]:
    lines.append(
        f"- {finding['statement']} ({', '.join(finding['evidence_ids'])}). "
        f"Class: {finding['class']}. Confidence: {finding['confidence']}, "
        f"because {finding['reason']}. Limit: {finding['limits']}."
    )
lines += [
    "",
    "## Analytical Assessments",
    "Assessment A-001: the name is consistent with a legacy test host. Alternatives: the host is a current service with an unusual name; the certificate is stale. Best fit reason: both sources show records only. Confidence: low. Would change if a current response from the host were observed.",
    "",
    "## Limitations",
    "- Source (L-001): certificate records show issuance, not live service. Affects F-001. Effect: cannot claim the host answers today.",
    "- Coverage (L-002): two source types only. Affects Q1. Effect: other public names may exist.",
    "- Method (L-003): no direct testing. Affects Q2. Effect: current state is unknown.",
    "",
    "## Open Questions",
    "- Would an archive capture show the name earlier? Evidence needed: an archive query with capture time. Status: unanswered question.",
    "- Is the name a current service? Evidence needed: an authorised live response. Status: unverified assumption.",
    "",
    "## Appendix A: Source Records",
    "| ID | Type | Observed UTC | Reliability | Reason |",
    "|---|---|---|---|---|",
]
for src in data["sources"]:
    lines.append(f"| {src['source_id']} | {src['source_type']} | {src['observed_utc']} | {src['reliability']} | {src['reason']} |")
lines.append("")
report_dir = Path.home() / "osint-lab" / "report-lab" / "reports"
report_dir.mkdir(parents=True, exist_ok=True)
report_path = report_dir / "report.md"
report_path.write_text("\n".join(lines), encoding="utf-8")
print("wrote", report_path.name)
print("bytes:", report_path.stat().st_size)
```

Key functions: the loop builds findings and source tables from the dataset, `write_text` saves the report, and `stat().st_size` shows the size. The report sections follow [[OSINT-Report-Template]]. If a dataset field changes, regenerate the whole report rather than editing cells.

Input: `dataset.json`. Output: `report.md`. Common errors: an empty evidence list, which produces a finding with no citation, and a missing time zone. Limit: this generated report is a skeleton. A human must still write careful assessment prose.

### Hash the saved report

```bash
sha256sum ~/osint-lab/report-lab/reports/report.md
```

On Windows PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 .\report.md
```

Record the digest in your notebook with the version and date. The digest is the value for the saved bytes on your machine. Do not copy an illustrative digest from this note.

### Validate citations

Objective: confirm that every cited evidence ID exists.

```python
registered = {e["evidence_id"] for e in data["evidence"]}
for finding in data["findings"]:
    missing = [eid for eid in finding["evidence_ids"] if eid not in registered]
    print(finding["finding_id"], "missing:", missing)
```

An empty missing list means citations resolve. A non-empty list must be fixed before sharing. Limit: this check does not verify that the evidence supports the statement.

## Expected Output

Produce five artefacts.

1. A scope statement and a research question with an identifier.
2. The `dataset.json` file with two sources, three evidence records, and one finding.
3. The generated `report.md` with findings, assessments, limitations, open questions, and a source appendix.
4. A digest of the saved report recorded in your notebook.
5. A short self-review note listing any statement you softened or any evidence you added.

A finding in the report should follow this shape. The text is illustrative structure, not captured output.

| Part | Content |
|---|---|
| Statement | A lab host name appears in two independent public sources |
| Citation | EV-001, EV-003 |
| Class | Corroborated finding |
| Confidence | Moderate, with reason |
| Limit | No source establishes current service or ownership |

All values in this lab are synthetic. Any digest shown here is a placeholder and must never be reported as a real hash. Code validation is NOT_TESTED in this environment.

## Interpretation

Interpretation starts with the five classes. The certificate entry and the DNS answer are source claims and observed facts about records. Their agreement is a corroborated finding. The statement about a legacy test host is an analytical assessment with low confidence. The idea that someone forgot to remove the host is an unverified assumption and belongs only in open questions. See [[Evidence-Records]] and [[Findings-Writing]].

Confidence is moderate, not high. The sources are independent and agree, but they show records, not live service, and a reasonable alternative fits the evidence. If a live response were observed, confidence in the finding about records would not change, but a new finding about service could be added. That distinction shows why confidence belongs to a specific statement. See [[Confidence-Assessment]].

The limitations are not decoration. The coverage limit tells the reader that other names may exist. The method limit tells the reader that current state was not tested. Together they prevent the report from being read as a complete picture. See [[Limitations-Reporting]].

## Limitations

This lab uses invented values. It does not prove that any domain, certificate, or address exists. It does not test a live system. It does not verify a tool output, because no tool was run against a real target.

The generated report is a skeleton. It will not win a prize for prose. The analyst must still write careful assessments and choose the right words. A template cannot supply judgment. See [[Report-Writing]].

The digest check proves only that the saved file has not changed since hashing. It does not prove that the synthetic data was true. See [[Hashing-Collected-Files]].

Privacy remains a limit. If you repeat the lab with a real owned domain, any personal data in the records must be redacted before sharing. See [[Metadata-Leakage-OSINT]] and [[Privacy-Protection-OSINT]].

## Cleanup

1. Keep the report and dataset only as long as your retention rule requires.
2. Delete synthetic files if they are no longer needed, or archive them in the access-controlled folder.
3. Confirm the digest of the final report matches the recorded value if you keep it.
4. Close the research browser profile if you opened one.
5. Note any errors or confusing fields in your notebook for the next report.
6. Do not copy the report into a personal cloud folder.

## Review Questions

1. Why did every finding cite an evidence ID?
2. Which statement in your report was an assessment, and how did you label it?
3. What unverified assumption did you place in open questions instead of findings?
4. Why was confidence moderate rather than high?
5. What alternative explanation did you consider, and what would disconfirm your assessment?
6. How did the limitations prevent a reader from over-reading the finding?
7. What does the report digest prove, and what does it not prove?

## References

- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [Admiralty code](https://en.wikipedia.org/wiki/Admiralty_code) — Wikipedia. Accessed 2026-11-27.
- [RFC 3339 — Date and Time on the Internet: Timestamps](https://www.rfc-editor.org/rfc/rfc3339) — IETF. Accessed 2026-11-27.
- [Python 3 documentation — json](https://docs.python.org/3/library/json.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python 3 documentation — pathlib](https://docs.python.org/3/library/pathlib.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python 3 documentation — hashlib](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
