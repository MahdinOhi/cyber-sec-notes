---
title: Broken Link Report
module: References and Resources
category: Useful Links
resource_type: script-guide
difficulty: beginner
status: ACTIVE
last_verified: 2026-11-27
tags:
  - python
  - automation
  - reporting
  - markdown
  - maintenance
url: https://docs.python.org/3/library/csv.html
related_modules:
  - 15-References-and-Resources/
---

# Broken Link Report

> [!info]+ Key idea
>
> This script converts the URL checker's CSV into a Markdown report. It summarises counts and lists every item that needs human review.

## 1. Purpose

A raw CSV of link checks is hard to read. The report builder turns it into a document that a learner can paste into a maintenance note. It groups results by status and category, then lists the failing rows with their error text.

The script deliberately does not re-check URLs. It reads the output of `[[Python-URL-Checker]]`. That keeps the two jobs separate. One script gathers evidence. The other presents it.

The report never edits vault notes. A human reads the report and decides what to change. That protects against an automated tool rewriting verified metadata.

> [!note]+ Pipeline
>
> Run the checker first, then the report builder. Feed the checker CSV into the report script without manual editing.

## 2. Prerequisites and Dependencies

- Python 3.8 or newer.
- A CSV produced by the URL checker with columns `name`, `url`, `category`, `status`, `http_status`, `final_url`, `error`, and `checked_at`.
- Write access to the output Markdown file.

Dependencies are standard library only: `argparse`, `csv`, `sys`, `collections`, and `datetime`.

### 2.1 Installation

No package installation is needed. Check Python:

```bash
python3 --version
```

On Windows PowerShell:

```powershell
py -3 --version
```

Create a work folder and place `broken_link_report.py` there. No virtual environment is required for a standard library script, though one is harmless.

## 3. Complete Code

Save as `broken_link_report.py`.

```python
#!/usr/bin/env python3
"""Turn URL checker CSV results into a Markdown broken-link report."""

import argparse
import csv
import sys
from collections import Counter, defaultdict
from datetime import datetime, timezone

REQUIRED = {
    "name", "url", "category", "status",
    "http_status", "final_url", "error", "checked_at",
}


def load(path):
    with open(path, newline="", encoding="utf-8-sig") as fh:
        reader = csv.DictReader(fh)
        missing = REQUIRED - set(reader.fieldnames or [])
        if missing:
            raise ValueError("missing columns: " + ", ".join(sorted(missing)))
        return list(reader)


def build(rows, title):
    counts = Counter(row["status"] for row in rows)
    by_cat = defaultdict(Counter)
    for row in rows:
        by_cat[row["category"]][row["status"]] += 1

    failures = [row for row in rows if row["status"] != "ACTIVE"]
    stamp = datetime.now(timezone.utc).isoformat(timespec="seconds")
    lines = [
        "# " + title,
        "",
        "Generated " + stamp + ".",
        "",
        "## Summary",
        "",
        "| Status | Count |",
        "|---|---:|",
    ]
    for status, count in sorted(counts.items()):
        lines.append("| " + status + " | " + str(count) + " |")

    lines += [
        "",
        "## By category",
        "",
        "| Category | Active | Needs review |",
        "|---|---:|---:|",
    ]
    for category in sorted(by_cat):
        tally = by_cat[category]
        other = sum(value for key, value in tally.items() if key != "ACTIVE")
        lines.append(
            "| " + category + " | " + str(tally.get("ACTIVE", 0))
            + " | " + str(other) + " |"
        )

    lines += ["", "## Items needing review", ""]
    if failures:
        lines += ["| Name | URL | Status | HTTP | Error |", "|---|---|---|---|---|"]
        for row in failures:
            lines.append(
                "| " + row["name"] + " | " + row["url"] + " | "
                + row["status"] + " | " + row["http_status"] + " | "
                + row["error"] + " |"
            )
    else:
        lines.append("No items need review.")

    lines += [
        "",
        "## Method",
        "",
        "Input came from the URL checker. Each status was recorded on the date in the source CSV.",
        "A human must confirm every non-active item before changing a vault note.",
        "",
    ]
    return "\n".join(lines)


def main():
    ap = argparse.ArgumentParser(description=__doc__)
    ap.add_argument("input", help="CSV produced by url_checker.py")
    ap.add_argument("-o", "--output", required=True, help="Markdown report path")
    ap.add_argument("--title", default="Broken Link Report")
    args = ap.parse_args()

    try:
        rows = load(args.input)
    except (OSError, ValueError) as exc:
        print("Input error: " + str(exc), file=sys.stderr)
        return 2

    text = build(rows, args.title)
    try:
        with open(args.output, "w", encoding="utf-8", newline="\n") as fh:
            fh.write(text)
    except OSError as exc:
        print("Output error: " + str(exc), file=sys.stderr)
        return 3

    print("Wrote " + args.output + " with " + str(len(rows)) + " rows")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

## 4. Explanation

The `load` function opens the CSV with `utf-8-sig` so a byte order mark does not corrupt the first column name. It compares the header with the required set. If a column is missing, it raises a `ValueError` with the list. That fails early instead of producing a misleading report.

The `build` function creates three counters. `counts` tallies every status. `by_cat` nests a counter inside each category. `failures` holds every row whose status is not `ACTIVE`. It then assembles Markdown lines in order: title, timestamp, summary table, category table, review table, and method note.

The `main` function parses arguments, calls the two helpers, and writes the file with explicit UTF-8 and newline settings. Exit code 2 means bad input. Exit code 3 means the output could not be written. Success is 0.

The report treats `SKIPPED` as needing review. That is correct. A skipped URL has no verdict, so a human must decide whether to check it manually.

```mermaid
flowchart TD
  A["Checker CSV"] --> B["Validate columns"]
  B --> C["Count statuses"]
  C --> D["Group by category"]
  D --> E["List non-active rows"]
  E --> F["Markdown report"]
```

The diagram shows the data flow. No network request occurs in this script. That makes it safe to run offline.

## 5. Execution

Use the output from the URL checker:

```bash
python3 broken_link_report.py results.csv -o report.md
```

On Windows PowerShell:

```powershell
py .\broken_link_report.py .\results.csv -o .\report.md --title "Useful Links Audit"
```

To preview without a file is not supported. The output flag is required so that the report is explicit and easy to find.

## 6. Output Format

The Markdown report has four sections.

The Summary table lists each status and its count. Example statuses are `ACTIVE`, `HTTP_ERROR`, `ERROR`, and `SKIPPED`.

The By category table shows active and needs-review counts for each category from the input CSV.

The Items needing review table lists name, URL, status, HTTP code, and error text.

The Method section records that the data came from the checker and that a human must confirm findings.

Illustrative excerpt, not captured from a real run:

```text
# Broken Link Report

Generated 2026-11-27T18:10:00+00:00.

## Summary

| Status | Count |
|---|---:|
| ACTIVE | 2 |
| SKIPPED | 1 |
```

The excerpt is labelled illustrative. No real command output is claimed.

## 7. Error Handling

- Missing required columns produce a message and exit code 2.
- A missing input file produces an `OSError` message and exit code 2.
- An unwritable output path produces exit code 3.
- An empty CSV produces a report with zero rows and no failures.
- A row with an unexpected status still appears in the summary and review table.

The script does not guess. If a column is empty, the cell is empty in the report.

## 8. Security Considerations

- The script only reads and writes local files. It does not send network requests.
- Markdown table cells can contain `|`. A URL with a pipe character may break a column. Inspect the report before publishing it.
- Treat the input CSV as untrusted. A cell containing Markdown syntax is rendered as Markdown. Do not paste untrusted reports into a public document.
- Do not write the report into the vault root. Place it in a temporary folder until a human reviews it.
- No credentials are used. No environment variable is required.

## 9. Rate Limits and Service Terms

There are no remote requests, so service rate limits do not apply. The script is bounded by local disk speed.

If a future version adds live checking, it must inherit the delay and robots behaviour of `[[Python-URL-Checker]]`. Do not remove those controls.

## 10. Limitations

- It does not verify that a URL is still correct, only reports the checker's result.
- It does not parse Markdown notes or extract links from them.
- It does not edit vault notes.
- Markdown table escaping is minimal. Special characters need review.
- Status labels are copied as-is. A new checker status appears automatically in the summary.
- Code validation is `NOT_TESTED`. The script was written for this note but was not executed here.

> [!note]+ Testing status
>
> `NOT_TESTED`. No execution evidence exists. The report excerpt above is illustrative.

## 11. Testing Method

1. Create a synthetic CSV with four rows using the checker's header.
2. Set two rows to `ACTIVE`, one to `SKIPPED`, and one to `HTTP_ERROR`.
3. Run the report script with an output path in a temporary folder.
4. Confirm the summary counts are 2, 1, and 1.
5. Confirm the review table contains exactly the two non-active rows.
6. Run again with a CSV missing the `status` column. Confirm exit code 2.
7. Run with an output path in a read only folder to check the error path.
8. Confirm the report contains no network derived data.

All test data should be synthetic. Do not use real incident URLs in a test fixture.

## Extended Explanation

### Why Reporting Is Separate From Checking

The report builder does not fetch anything. That separation makes the pipeline easy to reason about. The checker collects evidence. The report presents it. A learner can run the report offline, on a train, or on a machine with no network. The report is also repeatable. Given the same input CSV, the counts are stable apart from the generation timestamp.

The Markdown output is a working document, not a published page. It is meant to be read, annotated, and then discarded or archived. That keeps the vault clean. A human decides whether a note should change. No automated step rewrites metadata.

### Walkthrough of a Mixed Input

Imagine a CSV with six rows. Four are `ACTIVE`, one is `SKIPPED`, and one is `HTTP_ERROR`. The summary table shows three status rows. The category table shows how the failures distribute. The review table lists exactly two rows. That layout answers three questions in order: how bad is it, where is it, and what specifically failed.

If a category has no failures, it still appears in the category table with a zero in the needs review column. That is useful. It shows that the category was checked, not forgotten.

If the input is empty, the script writes a report with headers and no rows. The review section says no items need review. That is correct. An empty input is not an error if the source list was empty.

### Field Handling Notes

| Input column | Used for | Risk |
|---|---|---|
| `name` | Review table label | May contain Markdown syntax |
| `url` | Review table link text | A pipe character can break a cell |
| `category` | Grouping key | Inconsistent names split groups |
| `status` | Summary counts | A new status appears automatically |
| `error` | Review detail | May be long |

### Security Checklist

1. Treat every CSV cell as untrusted text.
2. Escape pipes before publishing a report.
3. Keep the report in a temporary folder until reviewed.
4. Do not embed credentials in names or categories.
5. Do not let a script edit vault notes.

### Frequently Asked Questions

Why is the output flag required? It makes the destination explicit and prevents accidental noise in a terminal session.

Does the script re-check URLs? No. It reports what the checker recorded.

What happens to a new status label? It appears in the summary and in the review table. No code change is needed.

Can the report be used as a final verdict? No. It is a triage list for a human.

### Practice Exercises

1. Create a six row CSV with three status values.
2. Run the report and confirm the counts.
3. Add a row with a pipe character in the URL and observe the table.
4. Remove a required column and confirm exit code 2.
## Additional Reference Material

### Why the Report Is Deliberately Simple

The script produces tables and a short method note. It does not produce charts, scores, or a colour coded dashboard. That is a design choice. A report that a learner can read in one screen is more useful than a report that needs explanation. The status counts answer the first question. The category table answers the second. The review table answers the third. Everything else is noise.

A health score would be tempting. It would also hide information. One skipped row and one broken row would collapse into a single percentage. The vault needs to know the difference. The report keeps the raw status labels visible.

### Extending the Report Safely

A future version could sort failures by error text, group by status, or include the checker timestamp in each row. Each change should be small and tested with synthetic data. Do not add a network call. Do not add a write back to the source notes. Those two changes would turn a safe reporting tool into a risky one.

If a learner needs a different layout, write a second report script. That is cheaper than adding options to this one. The pipeline stays understandable: one checker, one report, one human decision.

### Comparison With the Other Scripts

| Script | Input | Output | Network access |
|---|---|---|---|
| `[[Python-URL-Checker]]` | CSV of URLs | CSV of results | Yes |
| `[[Broken-Link-Report]]` | Checker CSV | Markdown report | No |
| `[[Resource-Metadata-Validator]]` | Markdown notes | CSV of problems | No |

The three scripts form a small maintenance toolkit. One gathers evidence. One presents evidence. One checks document structure. Keeping them separate makes each one easy to understand.

### Final Review Questions

1. Does the report re-check URLs? No. It reads recorded results.
2. Why is the output flag required? It makes the destination explicit.
3. What does an empty input produce? A report with headers and no failures.
4. Why is a skipped row in the review table? It has no verdict, so a human must decide.
5. Why should table cells be inspected before publishing? A pipe character can break a Markdown column.
6. Why must a human confirm every non-active item? Because the script reports responses, not resource quality.

### Final Verification Note

The report script was written for this note and was not executed here. Code validation is NOT_TESTED. All example output is illustrative. Use synthetic CSV files for the first run and keep the report in a temporary folder until a human has reviewed it. Never let this script rewrite a vault note.
## Final Reminder

The report is a triage document. It does not make a resource decision. A human reads the review table, opens the site in a browser, and then edits the vault note. If the site blocks automated clients, the status in the note becomes REVIEW_REQUIRED. If a domain has moved, the canonical address replaces the old one in frontmatter. If a fetch genuinely failed, the note states the failure and the date.

Keep the report in a temporary folder. Do not let it sit in the vault root where it could be mistaken for a maintained index. When a review is complete, archive the report or delete it. The vault note is the durable record. The report is the working paper that led to it. That separation is deliberate and worth preserving.

The script was written for this note and was not executed here. Code validation is NOT_TESTED. All example output is illustrative. Use synthetic CSV files for the first run.

## 12. References

- [csv module documentation](https://docs.python.org/3/library/csv.html) — Python Software Foundation. Accessed 2026-11-27.
- [collections module documentation](https://docs.python.org/3/library/collections.html) — Python Software Foundation. Listed in official documentation. Accessed 2026-11-27.
- [datetime module documentation](https://docs.python.org/3/library/datetime.html) — Python Software Foundation. Listed in official documentation. Accessed 2026-11-27.

## References

- [RFC Editor](https://www.rfc-editor.org/) — IETF. Accessed 2026-11-27.
- [OWASP](https://owasp.org/) — OWASP Foundation. Accessed 2026-11-27.
- [NIST](https://www.nist.gov/) — NIST. Accessed 2026-11-27.
