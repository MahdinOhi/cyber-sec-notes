---
title: "Source Record Lab"
aliases:
  - Source Record Practical
  - Building a Source Register Lab
tags:
  - osint
  - reporting
  - lab
  - sources
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Source Record Lab

> [!info]+ Key idea
>
> In this lab you build a source register from observations of an owned target. Each record captures the origin, location, time, claim, and reliability. You then export the register to JSON and CSV and check that every finding cites a real source.

This lab practises the habits in [[Source-Documentation-Reporting]] and [[Evidence-Records]]. It uses a synthetic domain and offline data by default, so no network access is required. Do not document sources about private individuals.

> [!warning]+ Authorised sources only
>
> Use owned or synthetic material. If you collect from a real page, keep it passive, respect rate limits, and store the record with restricted access. Never include private personal data in a source record.

## Objective

By the end of this lab you will be able to do five things. First, write source records with a stable ID and a UTC observation time. Second, rate reliability with a reason tied to a claim. Third, distinguish an origin from a relay. Fourth, export the register to JSON and CSV. Fifth, verify that every finding references an existing source ID.

The deliverable is a source register that another person can read and check.

## Difficulty

Beginner to intermediate. You need basic Python and the ability to read a JSON file. No API keys are needed.

Estimated time: 60 to 90 minutes.

## Prerequisites

Confirm the following.

1. Python 3.11 or newer with the standard library.
2. A lab folder outside personal cloud sync.
3. You have read [[Source-Documentation-Reporting]], [[Source-Reliability-Reporting]], and [[URL-and-Timestamp-Records]].
4. You have a research question with an identifier. See [[Research-Questions-Reporting]].
5. You understand the reserved `.example` suffix and can use synthetic data if you prefer.

## Required Tools

| Tool | Purpose | Notes |
|---|---|---|
| Python 3 | Build and export the register | Standard library only |
| A text editor | Review records | Any editor works |
| A terminal | Run scripts | Bash or PowerShell |
| SHA-256 tool | Hash exported files | `sha256sum` or `Get-FileHash` |

All examples use synthetic values and contact no network service.

## Environment Setup

Create a lab folder.

```bash
mkdir -p ~/osint-lab/source-lab/{data,exports}
chmod 700 ~/osint-lab/source-lab
```

Activate a research virtual environment if you have one. On Windows, set folder permissions through the file properties dialog. Keep the folder outside personal sync services. See [[Account-Separation]].

## Scope and Authorization

Write a scope statement with four parts.

1. Target: `osint-lab.example`, a synthetic domain, or a domain you own.
2. Activity: record source observations with identifiers and times.
3. Forbidden activity: collecting private personal data, contacting people, and adding a source you cannot lawfully access.
4. Stop condition: stop if a record would contain personal data beyond the question.

> [!important+] Synthetic default
>
> The records below are invented for practice. Their URLs use the reserved `.example` suffix. Their digests are placeholders. Never present a placeholder as a real captured value.

## Procedure

1. Write the research question and give it an ID.
2. Decide the record schema before creating records. Use the fields in [[Source-Documentation-Reporting]].
3. Create at least four source records, including one second-hand source that quotes another source.
4. For each record, write the origin, the publisher, the location, the observed UTC, the publication time, the claim, the reliability, and the reason.
5. Mark the second-hand record as a relay, not an independent origin.
6. Export the register to JSON and CSV.
7. Hash both exported files and record the digests.
8. Create two findings that cite source IDs.
9. Run a check that every cited source ID exists in the register.
10. Write a short note on how a source claim differs from an observed fact in your register.

Keep raw values unchanged. If a URL redirects, record both the raw and final address. See [[URL-and-Timestamp-Records]].

## Commands and Code

### Build source records

Objective: create a register of source records with explicit fields.

Dependencies: Python 3.11 or newer, standard library only, no network access.

```python
from dataclasses import dataclass, asdict
from datetime import datetime, timezone
import json
from pathlib import Path

@dataclass(frozen=True)
class SourceRecord:
    source_id: str
    source_type: str
    publisher: str
    title: str
    raw_url: str
    final_url: str
    observed_utc: str
    publication_time: str
    claim: str
    reliability: str
    reason: str
    origin_or_relay: str

observed = datetime.now(timezone.utc).isoformat()

records = [
    SourceRecord("SR-001", "certificate log", "public log operator",
                 "Lab certificate entry", "https://crt.sh/?q=osint-lab.example",
                 "https://crt.sh/?q=osint-lab.example", observed, "2026-06-01",
                 "A certificate was issued for a lab host", "high",
                 "Public log with entry identifier and timestamp", "origin"),
    SourceRecord("SR-002", "public DNS", "public resolver operator",
                 "Lab A record answer", "locator: query lab host A record",
                 "locator: query lab host A record", observed, "not stated",
                 "The resolver returned an address", "high",
                 "First-hand response saved with a digest", "origin"),
    SourceRecord("SR-003", "blog post", "lab writer",
                 "Summary of lab records",
                 "https://osint-lab.example/blog/summary",
                 "https://osint-lab.example/blog/summary", observed, "2026-10-01",
                 "The lab host is described as old", "low",
                 "Self-published summary quoting SR-001, no independent data", "relay"),
    SourceRecord("SR-004", "archive capture", "archive operator",
                 "Captured lab status page",
                 "https://archive.example/capture/2026-01-15/lab-status",
                 "https://archive.example/capture/2026-01-15/lab-status",
                 observed, "2026-01-15",
                 "The page listed the lab host in January", "moderate",
                 "Archive capture has a time but no original publication date", "origin"),
]

work = Path.home() / "osint-lab" / "source-lab" / "data"
work.mkdir(parents=True, exist_ok=True)
path = work / "sources.json"
path.write_text(json.dumps([asdict(r) for r in records], indent=2, sort_keys=True), encoding="utf-8")
print("records:", len(records))
print("wrote", path.name)
```

Key functions: `dataclass(frozen=True)` prevents accidental edits, `timezone.utc` makes the observed time unambiguous, and `json.dumps` writes a stable file. The URL `archive.example` is a synthetic locator, not a real service. Code validation for this example is NOT_TESTED in this environment.

Input: the literal records. Output: `sources.json` with four records. Common errors: using a naive datetime, and leaving the reason field blank. Limit: the dataclass does not verify that a URL is reachable.

### Export to CSV

Objective: produce a table for the report appendix.

```python
import csv
from io import StringIO

buffer = StringIO()
writer = csv.DictWriter(buffer, fieldnames=list(asdict(records[0]).keys()))
writer.writeheader()
for rec in records:
    writer.writerow(asdict(rec))
csv_path = work.parent / "exports" / "sources.csv"
csv_path.parent.mkdir(parents=True, exist_ok=True)
csv_path.write_text(buffer.getvalue(), encoding="utf-8")
print("wrote", csv_path.name)
```

`DictWriter` uses the record fields as columns. The CSV is a view of the same records as the JSON. Do not edit the CSV and the JSON separately. See [[Report-Writing]].

### Hash the exports

```bash
sha256sum ~/osint-lab/source-lab/data/sources.json ~/osint-lab/source-lab/exports/sources.csv
```

On Windows PowerShell, use `Get-FileHash -Algorithm SHA256`. Record both digests, the file sizes, and the UTC time in your notebook. See [[Hashing-Collected-Files]].

### Link findings to sources and check them

Objective: ensure each finding cites a real source ID.

```python
findings = [
    {"finding_id": "F-001", "sources": ["SR-001", "SR-002"]},
    {"finding_id": "F-002", "sources": ["SR-003", "SR-004"]},
]
known = {r.source_id for r in records}
for finding in findings:
    missing = [sid for sid in finding["sources"] if sid not in known]
    print(finding["finding_id"], "missing:", missing)
```

An empty list means the citations resolve. A non-empty list means a finding cites a source that does not exist. Fix the finding or add the record.

### Count independent origins

```python
origins = {r.source_id for r in records if r.origin_or_relay == "origin"}
print("origins:", len(origins), "relays:", len(records) - len(origins))
```

This shows why SR-003 cannot be counted as independent support for the claim in SR-001. It is a relay that quotes the log. See [[Corroboration-Reporting]].

## Expected Output

Produce five artefacts.

1. A scope statement and a question with an ID.
2. `sources.json` with four records.
3. `sources.csv` with the same records as a table.
4. Digests for both files, recorded in your notebook.
5. A short note explaining which record was a relay and why it was not corroboration.

A source record should follow this shape. Values are illustrative structure only.

| Field | Meaning |
|---|---|
| Source ID | Stable label such as SR-001 |
| Origin or relay | Whether the source created or repeated the claim |
| Observed UTC | When the researcher saw it |
| Claim | Exact statement attributed to the source |
| Reliability | Level with a reason |

All URLs and timestamps in this lab are synthetic. Digests shown or printed must come from your own run. Code validation is NOT_TESTED in this environment.

## Interpretation

Start with the classes. A source record contains an observed fact about retrieval and a source claim about the world. The observed fact is that you saw this value at this time. The claim is what the source says. Those are different sentences and should stay separate in a report. See [[Evidence-Records]].

SR-003 is the teaching case. It quotes SR-001. It is a relay, not a second origin. If you count it as corroboration, you inflate confidence. The check you ran should show three origins and one relay. That is the correct count. See [[Corroboration-Reporting]].

Reliability is claim-specific. The certificate log is high reliability for the fact that a certificate entry exists. It is not reliable for a claim about current service. The blog is low reliability because it is self-published and quotes another source. Write the reason beside each level. See [[Source-Reliability-Reporting]].

The archive capture has a publication time of 2026-01-15 but an observed time of today. These are different fields. Mixing them would make the record misleading. See [[URL-and-Timestamp-Records]].

## Limitations

The dataset is synthetic. Nothing in it proves that a certificate, a DNS answer, or a page exists. The digests are placeholders in the source text and must be replaced by real values from a file you create.

The register does not verify claims. It records what a source says and how much trust it deserves. Verification requires independent evidence, which is a separate step. See [[Corroboration-Reporting]].

The CSV export can lose type information. All fields become strings. Use the JSON as the source of truth and treat the CSV as a view. See [[Report-Writing]].

Privacy matters. If you repeat the lab with real owned material, a source record may contain a personal email. Include it only if the question needs it, and redact before sharing. See [[Privacy-Protection-OSINT]] and [[Metadata-Leakage-OSINT]].

The register also does not decide which records matter. Four invented records are enough to learn the schema, but a real investigation may produce hundreds. Keep the same fields and generate the appendix from the register. A larger set makes the independence check more valuable, because repeated origins become easier to miss by eye.

## Cleanup

1. Delete the JSON and CSV files if no longer needed, or archive them in the access-controlled folder.
2. Confirm the recorded digests still match if you keep the files.
3. Remove the folder from any sync service if you added it by mistake.
4. Close the research profile if you opened one.
5. Record what surprised you about the relay source in your notebook.
6. Do not share the register with personal data intact.

## Review Questions

1. Why did you record both a raw URL and a final URL?
2. Which source was a relay, and why did it not count as corroboration?
3. How did you rate reliability for a claim rather than for a source in general?
4. What is the difference between publication time and observed time in your register?
5. Why is the CSV a view and the JSON the source of truth?
6. What did the citation check catch, and would you use it in a larger report?
7. What would you change if the target were a real owned domain?

## References

- [RFC 3986 — Uniform Resource Identifier (URI): Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986) — IETF. Accessed 2026-11-27.
- [RFC 3339 — Date and Time on the Internet: Timestamps](https://www.rfc-editor.org/rfc/rfc3339) — IETF. Accessed 2026-11-27.
- [Admiralty code](https://en.wikipedia.org/wiki/Admiralty_code) — Wikipedia. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [Python 3 documentation — json](https://docs.python.org/3/library/json.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python 3 documentation — csv](https://docs.python.org/3/library/csv.html) — Python Software Foundation. Accessed 2026-11-27.
