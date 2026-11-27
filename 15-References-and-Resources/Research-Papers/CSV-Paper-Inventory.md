---
title: CSV Paper Inventory Guide
module: References and Resources
category: Research Papers
resource_type: script-guide
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - script
  - python
  - csv
  - inventory
  - metadata
url: https://docs.python.org/3/library/csv.html
related_modules:
  - 13-Security-Research-and-Case-Studies
  - 15-References-and-Resources
---

# CSV Paper Inventory Guide

> [!info]+ Key idea
>
> This guide provides a Python script that validates, normalizes, and deduplicates a CSV inventory of research papers. It turns a hand-maintained list into a stable table with clear required fields and explicit errors.

> [!warning]+ NOT_TESTED
>
> The code below was written but not executed in this session. It is marked `NOT_TESTED`. Run it on a small synthetic CSV file before using it on a real inventory.

---

## 1. Purpose

A paper inventory is a table with one row per source. It supports a literature review, a comparison matrix, and a bibliography. Such tables are often maintained by hand. Over time, columns get renamed, rows get duplicated, and fields stay blank without explanation.

The script in this guide fixes the structure. It defines a required header, checks every row, normalizes simple fields, removes exact duplicates by DOI, and writes a clean CSV. It also writes a summary to stderr so that problems are visible without contaminating the data.

The script does not verify metadata against an external service. It checks shape, not truth. Use `[[DOI-Lookup-with-Python]]` before a row enters the inventory, and `[[Citation-Management-Guide]]` for the verification rule.

---

## 2. Prerequisites

- Python 3.8 or newer.
- A CSV file encoded in UTF-8 with a header row.
- No third-party packages. The script uses only the standard library.
- No API key and no network access.

Check the Python version as follows.

```bash
python3 --version
```

Use `python --version` on systems where that is the correct command.

---

## 3. Dependencies and Installation

No installation is needed beyond Python. Save the code below as `csv_inventory.py` in a working folder.

The inventory file must use the following header. Column order is not important, but the names are.

```csv
doi,title,authors,year,venue,type,status,url,notes
```

A reader can add extra columns. The script preserves them after the required columns. Missing required columns cause an error, because a silent guess would produce an unreliable inventory.

The `status` column uses the values defined in the module style guide, such as `ACTIVE`, `UNVERIFIED`, or `REVIEW_REQUIRED`. The script does not enforce the vocabulary. It only checks that the field is present.

---

## 4. Complete Code

```python
#!/usr/bin/env python3
"""Validate, normalize, and deduplicate a CSV paper inventory."""

import argparse
import csv
import sys

REQUIRED = [
    "doi",
    "title",
    "authors",
    "year",
    "venue",
    "type",
    "status",
    "url",
    "notes",
]


def normalize_doi(raw):
    """Lowercase a DOI and strip whitespace and resolver prefixes."""
    value = (raw or "").strip()
    lowered = value.lower()
    for prefix in ("https://doi.org/", "http://doi.org/", "http://dx.doi.org/"):
        if lowered.startswith(prefix):
            value = value[len(prefix):]
            break
    return value.strip().lower()


def load_rows(path):
    """Read a CSV file and return rows plus any extra column names."""
    with open(path, "r", encoding="utf-8-sig", newline="") as handle:
        reader = csv.DictReader(handle)
        header = reader.fieldnames or []
        missing = [name for name in REQUIRED if name not in header]
        if missing:
            raise ValueError("missing columns: " + ", ".join(missing))
        extras = [name for name in header if name not in REQUIRED]
        rows = []
        for line_number, row in enumerate(reader, start=2):
            clean = {key: (row.get(key) or "").strip() for key in header}
            clean["_line"] = line_number
            rows.append(clean)
    return rows, extras


def deduplicate(rows):
    """Keep the first row for each non-empty DOI and drop exact duplicates."""
    seen = set()
    kept = []
    dropped = 0
    for row in rows:
        doi = normalize_doi(row.get("doi"))
        if doi:
            if doi in seen:
                dropped += 1
                continue
            seen.add(doi)
        kept.append(row)
    return kept, dropped


def report_issues(rows):
    """Print rows with missing title or DOI to stderr."""
    issues = 0
    for row in rows:
        problems = []
        if not row.get("title"):
            problems.append("empty title")
        if not row.get("doi"):
            problems.append("empty DOI")
        if problems:
            issues += 1
            print(
                "line " + str(row["_line"]) + ": " + ", ".join(problems),
                file=sys.stderr,
            )
    return issues


def main(argv=None):
    parser = argparse.ArgumentParser(
        description="Validate and clean a CSV paper inventory."
    )
    parser.add_argument("input", help="path to the input CSV file")
    parser.add_argument(
        "--allow-empty-doi",
        action="store_true",
        help="do not report rows with an empty DOI",
    )
    args = parser.parse_args(argv)

    try:
        rows, extras = load_rows(args.input)
    except FileNotFoundError:
        print("file not found: " + args.input, file=sys.stderr)
        return 1
    except (OSError, UnicodeDecodeError) as exc:
        print("cannot read file: " + str(exc), file=sys.stderr)
        return 1
    except ValueError as exc:
        print(str(exc), file=sys.stderr)
        return 1

    rows, dropped = deduplicate(rows)

    if args.allow_empty_doi:
        issues = 0
        for row in rows:
            if not row.get("title"):
                issues += 1
                print("line " + str(row["_line"]) + ": empty title",
                      file=sys.stderr)
    else:
        issues = report_issues(rows)

    columns = REQUIRED + extras
    writer = csv.DictWriter(
        sys.stdout,
        fieldnames=columns,
        extrasaction="ignore",
    )
    writer.writeheader()
    for row in rows:
        writer.writerow({key: row.get(key, "") for key in columns})

    print("rows written: " + str(len(rows)), file=sys.stderr)
    print("duplicate rows dropped: " + str(dropped), file=sys.stderr)
    print("rows with issues: " + str(issues), file=sys.stderr)
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

---

## 5. Explanation

### Constants and helpers

`REQUIRED` is the list of column names that must exist. `normalize_doi` strips resolver prefixes, whitespace, and case differences. Lowercasing a DOI is safe for comparison because DOI matching is case-insensitive. The original DOI in the row is not changed, so the output preserves what the reader entered.

### `load_rows`

The file is opened with `utf-8-sig` so that a byte order mark from a spreadsheet export does not become part of the first column name. `newline=""` is the recommended setting for CSV reading. `csv.DictReader` uses the first row as the header.

The function checks for missing required columns. It collects extra columns so they can be preserved. Each row value is stripped of leading and trailing whitespace. A private `_line` key records the source line number for error messages. It is excluded from output by `extrasaction="ignore"`.

### `deduplicate`

Rows with the same normalized DOI are considered duplicates. The first row is kept. Rows with an empty DOI are kept, because an empty DOI is a data quality issue, not proof of duplication. The drop count is reported.

### `report_issues`

Rows with no title or no DOI are printed to stderr with their line number. This helps a reader fix the source file. The script still writes output, because a report of issues is more useful than a hard failure.

### `main`

Arguments are parsed. Read errors are reported with clear messages. The CSV is written to stdout, and counts go to stderr. This separation allows a clean redirect to a file while still seeing diagnostics in the terminal.

---

## 6. Execution

Run the script on an inventory file.

```bash
python3 csv_inventory.py inventory.csv > clean_inventory.csv
```

Run it with rows that legitimately have no DOI, such as standards or web pages.

```bash
python3 csv_inventory.py --allow-empty-doi inventory.csv > clean_inventory.csv
```

On Windows, replace `python3` with `python`. The script never writes to the input path, so the original file is preserved.

> [!note]+ Synthetic input
>
> Create a small CSV with three or four rows for testing. Do not publish a real private bibliography as test data.

---

## 7. Output Format

The output is CSV with the required columns first, followed by any extra columns from the input. The header is always written, even when the inventory is empty.

| Column | Expected content |
|---|---|
| `doi` | DOI value as entered in the source |
| `title` | Verified paper title |
| `authors` | Author list as entered |
| `year` | Publication year of the version cited |
| `venue` | Conference or journal name |
| `type` | Source type, such as preprint or peer-reviewed paper |
| `status` | Verification status from the module style guide |
| `url` | Official landing page |
| `notes` | Short reader notes, not copied paper text |

Diagnostics on stderr report rows written, duplicates dropped, and rows with issues.

> [!warning]+ No sample output is shown
>
> The script was not executed. This guide does not display a fabricated CSV result. Generate your own output and inspect it.

---

## 8. Error Handling

The script handles the following conditions.

- Missing file: reports the path and exits with code 1.
- Unreadable file or bad encoding: reports the exception and exits with code 1.
- Missing required columns: lists the names and exits with code 1.
- Duplicate DOI: keeps the first row and counts the drop.
- Missing title or DOI: prints a line-numbered warning but still writes output.
- Extra columns: preserves them in the output.

The script does not attempt to repair bad values. It does not guess a year from a DOI or fill a venue from memory. That restraint is deliberate.

---

## 9. Limitations

1. Deduplication uses DOI only. Two rows for the same paper with different DOI strings will not be merged.
2. Rows with empty DOIs are not deduplicated. Two different papers with no DOI can both remain.
3. The script does not check that a DOI resolves.
4. The script does not validate the status vocabulary.
5. The script does not parse author strings into separate names.
6. The script uses a simple CSV dialect. Files with unusual quoting may need adjustment.
7. The script writes to stdout only. The caller controls the destination.
8. It was not executed during writing and is marked `NOT_TESTED`.

> [!note]+ Shortcut note
>
> shortcut: duplicate detection is limited to exact DOI equality after normalization. Upgrade to fuzzy matching only when you have reviewed false merges.

---

## 10. Testing Method

Create a synthetic CSV with the required header and four rows.

1. A complete row with a bare DOI.
2. A duplicate of that row using a resolver URL for the DOI.
3. A row with a title but no DOI.
4. A row with an extra column named `priority`.

Run the script and check the following.

- The duplicate row is dropped and the count shows one drop.
- The resolver URL row is the one dropped, because the bare DOI row appears first.
- The row with no DOI produces a warning with its line number.
- The `priority` column appears in the output.
- The private `_line` column does not appear in the output.

Then run with `--allow-empty-doi` and confirm that the DOI warning disappears. Then run with a header missing the `status` column and confirm the error message.

Record the test outcome locally. Do not publish fabricated output.

---

## 11. Relation to Vault Notes

- `[[DOI-Lookup-with-Python]]` provides metadata for new rows.
- `[[BibTeX-Parser]]` produces a CSV that can be fed into this script.
- `[[JSON-Metadata-Storage]]` stores the cleaned records in structured form.
- `[[Literature-Review-Template]]` uses the inventory during screening.
- `[[Paper-Comparison-Matrix]]` uses the verified rows as its source list.

The folder `13-Security-Research-and-Case-Studies/` is referenced by path because it belongs to another module.

---

## 12. Security Considerations

CSV content is data. Open a CSV from an untrusted source in a text editor before processing it. Spreadsheet applications may interpret cells beginning with certain characters as formulas. This script does not evaluate cell content. It does not write files, so it cannot overwrite an existing inventory. The caller chooses the redirect target.

---

## Design Rationale and Alternatives

The script validates shape rather than truth. That choice is deliberate. A CSV file can be checked locally and quickly. A network lookup for every row would be slower, would need rate-limit handling, and would still not prove that the paper says what the row claims. Shape validation is the part that can be done reliably in a small script.

Three alternatives were considered.

1. Edit the CSV by hand in a spreadsheet. This works for a few rows but scales poorly. It also hides the rules, because each editor applies their own judgment.
2. Use a general data framework. It would add a dependency and a learning curve for a task that needs only string checks.
3. Use a small standard-library script. It is readable, portable, and easy to extend. This is the chosen option.

The script preserves extra columns. That matters because different reviews need different fields. A column named `priority` or `screening_note` should not disappear during cleanup. The output schema is therefore stable at the front and flexible at the back.

### Why the header check is strict

A missing required column causes an error. A more forgiving script could create an empty column and continue. That would be convenient and dangerous. An empty `status` column would look like a valid inventory. A reader might assume the status had been checked. The strict check forces the problem to be fixed at the source.

> [!note]+ Own guidance
>
> This design reasoning is written by the vault author. It is not quoted from a standard.

---

## Troubleshooting

| Symptom | Likely cause | Action |
|---|---|---|
| `missing columns` error | Header names differ from the required list | Rename the columns in a copy of the file |
| First column name starts with unusual characters | Byte order mark from a spreadsheet export | The script already uses `utf-8-sig`; recheck the header text |
| `file not found` | Wrong path or working directory | Check the path and current folder |
| Many duplicate rows dropped | Several URL forms of the same DOI | Normalize DOIs in the source file before rerunning |
| Many DOI warnings | Rows for standards or web pages | Use `--allow-empty-doi` and set a clear status value |
| Output has a private column | Input contained a `_line` column | Rename the input column before cleanup |
| Quoting looks wrong | Input uses a nonstandard delimiter | Convert a copy to comma-separated text |

---

## Safe Extension Ideas

1. Validate status values against the set in the module style guide. Print a warning for unknown values.
2. Add a `verified_on` column and check that it is a date-like string. Do not invent a date for missing values.
3. Detect duplicate titles when the DOI is empty. Report them, but do not remove them automatically.
4. Add a title normalization step that lowercases and removes punctuation. Use it only for reporting, not for rewriting the source.
5. Export a summary count by status to stderr.
6. Feed the cleaned CSV into `[[JSON-Metadata-Storage]]` after manual review.

Keep each extension small. Add one at a time and rerun the synthetic test from section 10. A script that grows without tests becomes harder to trust than the hand-maintained table it replaced.

---

## Notes on Data Discipline

An inventory is only as good as the habit behind it. Adding a row without a verified identifier creates a record that looks trustworthy and is not. The strict header check in this script addresses the structure, but the reader must supply the discipline. Use `[[DOI-Lookup-with-Python]]` before adding each paper, and record the verification date in the notes column.

A second habit is to keep the source file and the cleaned output separate. The script writes to stdout, which makes accidental overwrite impossible. A reader who redirects output to the same path as the input would destroy the original. Always write to a new file name.

> [!note]+ Own guidance
>
> This note is written by the vault author. It is general practice, not a claim about the CSV format.

---

## References

- [Python csv documentation](https://docs.python.org/3/library/csv.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python argparse documentation](https://docs.python.org/3/library/argparse.html) — Python Software Foundation. Accessed 2026-11-27.
- [Crossref REST API documentation](https://www.crossref.org/documentation/retrieve-metadata/rest-api/) — Crossref. Accessed 2026-11-27.
