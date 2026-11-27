---
title: Python CSV Report Generator Guide
module: References and Resources
category: Cheat Sheets
resource_type: script
difficulty: beginner
status: ACTIVE
last_verified: 2026-11-27
tags:
  - python
  - csv
  - reporting
  - script
url: https://datatracker.ietf.org/doc/html/rfc4180
related_modules:
  - 15-References-and-Resources/Documentation
  - 09-Digital-Forensics/Log-Analysis
  - 08-Penetration-Testing/Reporting
---

# Python CSV Report Generator Guide

> [!info]+ Key idea
>
> This guide builds a script that reads synthetic findings from one CSV file and writes a filtered detail file plus a summary file grouped by severity and host.

> [!warning]+ Validation status
>
> Code in this guide is NOT_TESTED. It was not executed in this environment. Every finding in the examples is synthetic lab data. Do not present generated reports as real results.

---

## Purpose

After a lab exercise you often have a flat list of findings. A report generator turns that list into two useful views. The detail file keeps rows that meet a chosen severity. The summary file counts findings by severity and by host.

The script uses the Python standard library. It reads with `csv.DictReader` and writes with `csv.DictWriter`. It also includes a mitigation for spreadsheet formula injection, which is a real risk when CSV files are opened in spreadsheet software.

Report structure is covered in `08-Penetration-Testing/Reporting/`. Log-derived findings belong in `09-Digital-Forensics/Log-Analysis/`.

---

## Script Workflow

```mermaid
flowchart TD
  A["Read source CSV"] --> B["Validate required columns"]
  B --> C["Skip malformed rows"]
  C --> D["Apply severity threshold"]
  D --> E["Write detail and summary CSV"]
```

The diagram shows that validation comes before filtering. Bad rows are counted and reported. Both output files describe the same kept rows.

---

## Prerequisites

- Python 3.8 or newer.
- A source CSV with the columns `timestamp`, `host`, `severity`, and `finding`.
- A writable output directory.
- Understanding that CSV has no formal type system. Values are strings until your script interprets them.

The source file in this guide is synthetic. It uses lab host names and documentation addresses only.

---

## Dependencies and Installation

No third-party packages are required. The script imports `argparse`, `csv`, `datetime`, `sys`, and `collections.Counter`.

Save the code as `lab_report.py`.

```bash
mkdir -p ~/lab/report && cd ~/lab/report
```

---

## Complete Code

```python
#!/usr/bin/env python3
"""Build filtered detail and summary CSV reports from synthetic lab findings."""
import argparse
import csv
import datetime
import sys
from collections import Counter

REQUIRED = ["timestamp", "host", "severity", "finding"]
SEVERITIES = ["INFO", "LOW", "MEDIUM", "HIGH", "CRITICAL"]
FORMULA_PREFIXES = ("=", "+", "-", "@")


def safe_cell(value):
    """Prefix spreadsheet formula characters with an apostrophe."""
    text = "" if value is None else str(value)
    if text.startswith(FORMULA_PREFIXES):
        return "'" + text
    return text


def read_findings(path):
    """Return rows and a list of problems found while reading."""
    rows = []
    problems = []
    with open(path, "r", encoding="utf-8-sig", newline="") as handle:
        reader = csv.DictReader(handle)
        missing = [name for name in REQUIRED if name not in (reader.fieldnames or [])]
        if missing:
            raise ValueError("missing columns: " + ", ".join(missing))
        for number, row in enumerate(reader, start=2):
            if not row.get("timestamp") or not row.get("host"):
                problems.append("line {}: empty required field".format(number))
                continue
            if row.get("severity") not in SEVERITIES:
                problems.append("line {}: unknown severity".format(number))
                continue
            rows.append(row)
    return rows, problems


def write_detail(rows, path):
    with open(path, "w", newline="", encoding="utf-8") as handle:
        writer = csv.writer(handle)
        writer.writerow(REQUIRED)
        for row in rows:
            writer.writerow([safe_cell(row[name]) for name in REQUIRED])


def write_summary(rows, path):
    by_severity = Counter(row["severity"] for row in rows)
    by_host = Counter(row["host"] for row in rows)
    with open(path, "w", newline="", encoding="utf-8") as handle:
        writer = csv.writer(handle)
        writer.writerow(["group", "key", "count"])
        for severity in SEVERITIES:
            if by_severity[severity]:
                writer.writerow(["severity", severity, by_severity[severity]])
        for host in sorted(by_host):
            writer.writerow(["host", safe_cell(host), by_host[host]])


def main():
    parser = argparse.ArgumentParser(description="Lab CSV report generator")
    parser.add_argument("source", help="input CSV of findings")
    parser.add_argument("--min-severity", default="INFO", choices=SEVERITIES,
                        help="include this severity and higher")
    parser.add_argument("--detail", default="detail.csv", help="detail output path")
    parser.add_argument("--summary", default="summary.csv", help="summary output path")
    args = parser.parse_args()

    try:
        rows, problems = read_findings(args.source)
    except (OSError, ValueError) as error:
        print("Cannot read source: {}".format(error), file=sys.stderr)
        return 2

    threshold = SEVERITIES.index(args.min_severity)
    kept = [row for row in rows if SEVERITIES.index(row["severity"]) >= threshold]

    try:
        write_detail(kept, args.detail)
        write_summary(kept, args.summary)
    except OSError as error:
        print("Cannot write report: {}".format(error), file=sys.stderr)
        return 2

    for problem in problems:
        print("skipped: " + problem, file=sys.stderr)
    generated = datetime.datetime.now(datetime.timezone.utc).isoformat()
    print("generated={} rows={} problems={}".format(generated, len(kept), len(problems)))
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

---

## Code Explanation

`REQUIRED` names the four input columns. `SEVERITIES` is ordered from least to most severe. The ordering matters because the script uses `index` to compare a row's severity with the threshold. A row at or above the threshold is kept.

`safe_cell` addresses spreadsheet formula injection. A cell that begins with `=`, `+`, `-`, or `@` can be interpreted as a formula when a CSV is opened in a spreadsheet. Prefixing an apostrophe forces text interpretation. This mitigation is applied to every written detail cell and to host names in the summary.

`read_findings` opens with `encoding="utf-8-sig"`. That handles a byte order mark that some spreadsheet exports add. `csv.DictReader` turns each row into a dictionary keyed by header names. A missing required column raises a `ValueError`. Rows with an empty timestamp or host, or an unknown severity, are skipped and counted as problems.

`write_detail` writes only the required columns in a fixed order. `write_summary` builds two counters. `Counter` is a standard library class that counts occurrences of each value. The summary uses one row group for severities and one for hosts.

The `try` and `catch` blocks in `main` convert file errors into clear messages and exit code 2. Problems are reported to standard error rather than hidden.

---

## Execution

Create a synthetic source file named `findings.csv`.

```csv
timestamp,host,severity,finding
2026-11-01T09:10:00Z,lab-vm-01,INFO,baseline captured
2026-11-01T09:12:00Z,lab-vm-01,MEDIUM,unexpected service listening
2026-11-01T09:15:00Z,lab-vm-02,HIGH,local admin added
2026-11-01T09:20:00Z,lab-vm-02,INFO,scan finished
```

Run the generator with a threshold of MEDIUM.

```bash
python3 lab_report.py findings.csv --min-severity MEDIUM --detail detail.csv --summary summary.csv
```

Inspect both outputs before using them.

```bash
cat detail.csv
cat summary.csv
```

Keeping the original `findings.csv` is essential. The generated files are derived views, not replacements.

---

## Output Format

The console prints a generation time, the number of kept rows, and the number of skipped rows.

```text
generated=2026-11-01T09:45:00+00:00 rows=2 problems=0
```

The detail CSV contains only rows at or above the threshold.

```csv
timestamp,host,severity,finding
2026-11-01T09:12:00Z,lab-vm-01,MEDIUM,unexpected service listening
2026-11-01T09:15:00Z,lab-vm-02,HIGH,local admin added
```

The summary CSV groups the same rows.

```csv
group,key,count
severity,MEDIUM,1
severity,HIGH,1
host,lab-vm-01,1
host,lab-vm-02,1
```

All rows are illustrative synthetic lab data. Real reports must come from real source files, and the source file hash should be recorded.

---

## Error Handling

The script reports a missing or unreadable source file with exit code 2. Missing columns produce the same treatment. Bad rows are skipped, counted, and reported on standard error. Write failures also return exit code 2.

Common failures are listed below.

| Failure | Cause | Response |
|---|---|---|
| `missing columns` | Header names differ from the expected set | Rename the source columns or update `REQUIRED` |
| `Cannot write report` | Output directory not writable | Choose a path in your home directory |
| All rows skipped | Severity values use different words | Map values to the five supported names |
| `unknown severity` line messages | Typo or custom label | Correct the source or extend `SEVERITIES` |
| Empty summary | Threshold excludes all rows | Lower `--min-severity` |

A skipped row is visible in the console output. Do not ignore a large skip count. It usually indicates a format mismatch.

---

## Security Considerations

- Use synthetic findings for learning. Real findings can reveal sensitive systems.
- The formula prefix mitigation reduces spreadsheet injection risk. Keep it when you extend the script.
- CSV has no access control. Store the generated files with the same restrictions as the source.
- Do not add executable content to finding text. The script treats every value as text.
- A report is a claim. Keep the source file so another analyst can reproduce it.
- Severity labels are judgments. Record who assigned them and on what basis.

---

## API Limits

The script makes no network calls and uses no external API. There is no key and no rate limit. It processes one source file per run.

Large files are held in memory as a list of dictionaries. A very large source can exhaust memory. For big datasets, stream rows and write the detail file during the first pass, then compute counts in a second pass.

---

## Limitations

The tool assumes a fixed header and five fixed severity labels. It does not merge multiple source files, does not deduplicate findings, and does not validate timestamps. A malformed timestamp passes as long as the field is not empty.

It writes CSV, not a formatted document. Narrative write-ups still need human analysis. The summary counts findings; it does not weigh their importance.

The formula prefix mitigation changes the stored text. If another program consumes the CSV, it must strip the leading apostrophe. Document that behavior for downstream users.

---

## Testing Method

Validation is NOT_TESTED in this environment. To test the generator in your lab, follow these steps.

First, create the synthetic `findings.csv` file shown above and run the script with `--min-severity INFO`. All four rows must appear in the detail file.

Second, rerun with `--min-severity MEDIUM`. The detail file must contain two rows and the summary must show counts of one for MEDIUM and one for HIGH.

Third, add a row whose finding starts with `=1+1`. The written detail cell must begin with an apostrophe, confirming the formula mitigation.

Fourth, add a row with severity `UNKNOWN`. The script must skip it and report one problem on standard error.

Fifth, add a unit test for the helper functions.

```python
import unittest


class ReportTest(unittest.TestCase):
    def test_formula_prefix(self):
        self.assertEqual(safe_cell("=1+1"), "'=1+1")

    def test_normal_cell(self):
        self.assertEqual(safe_cell("service started"), "service started")

    def test_severity_order(self):
        self.assertTrue(SEVERITIES.index("HIGH") > SEVERITIES.index("LOW"))


if __name__ == "__main__":
    unittest.main()
```

The first test checks the injection mitigation. The second checks that ordinary text is unchanged. The third confirms threshold comparison works. Record the Python version and date in your lab notes.

---

## Interpretation Guide

The summary counts rows. It does not weigh evidence. A hundred INFO findings are not more important than one CRITICAL finding. Use the counts to see where to look, not to decide what to report.

The threshold is inclusive. `--min-severity MEDIUM` keeps MEDIUM, HIGH, and CRITICAL rows. It drops INFO and LOW. State the threshold in the report heading so a reader knows what is missing.

The host counts show distribution. One host with many findings may simply be the busiest lab machine. Compare against a baseline before calling it an outlier. A new host in the summary is more interesting than a busy one.

The detail file preserves the four source columns. Keep it as the evidence trail for every statement in a narrative report. A conclusion without a traceable row is an assertion.

The skipped-row count matters. A large number means the source format does not match the expected columns or severity labels. Fix the input rather than lowering standards in the script.

The apostrophe added by `safe_cell` is visible in the CSV. A reader opening the file in a spreadsheet sees the original text without a formula executing. A program reading the CSV must remove that prefix. Document this in any handoff.

The script does not sort rows. The detail file follows source order. If you need time ordering, sort the source file before running the generator or use a separate tool.

---

## Related Notes

- [[Python-Log-Parser]] for producing findings from raw logs.
- [[Timeline-Analysis-Cheat-Sheet]] for ordering findings by time.
- [[Hashing-Cheat-Sheet]] for recording the source file hash.
- Path text: `08-Penetration-Testing/Reporting/`, `09-Digital-Forensics/Log-Analysis/`.

---

## References

- RFC 4180, Common Format and MIME Type for Comma-Separated Values Files, October 2005. https://datatracker.ietf.org/doc/html/rfc4180 — Accessed 2026-11-27.
- Python `csv` module documentation. https://docs.python.org/3/library/csv.html — status REVIEW_REQUIRED, not fetched during this pass.
- Python `collections` module documentation. https://docs.python.org/3/library/collections.html — status REVIEW_REQUIRED, not fetched during this pass.
- OWASP CSV Injection guidance. https://owasp.org/www-community/attacks/CSV_Injection — status REVIEW_REQUIRED, not fetched during this pass.
