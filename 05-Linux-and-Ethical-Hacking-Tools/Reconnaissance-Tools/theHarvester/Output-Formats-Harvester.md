---
title: theHarvester Output Formats
aliases:
  - theHarvester Reports
  - theHarvester JSON CSV XML
tags:
  - linux
  - ethical-hacking
  - reconnaissance
  - theharvester
  - automation
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# theHarvester Output Formats

> [!info]+ Key idea
>
> theHarvester writes results as HTML, XML, JSON, CSV, or text reports, usually selected by the output filename extension, and choosing a structured format from the start is what makes automated parsing, diffing, and defensible reporting possible.

## Why the output format matters

A theHarvester run can produce hundreds of findings across several categories. How those findings are saved determines what you can do next. A human-readable report is good for review. A structured file is good for scripts, for comparing runs, and for attaching evidence to a report. If you collect in a format you cannot parse, you may have to repeat the queries, which wastes time and may annoy providers.

Because all writers consume the same aggregated dataset, the formats describe the same findings. What differs is fidelity and convenience. HTML presents grouped lists for a reader. JSON and XML preserve structure for machines. CSV suits spreadsheets. Text is the simplest and least informative.

## Selecting a format

The output filename, supplied with the `-f` or equivalent flag, typically determines the format through its extension. Supplying a name without an extension may cause the tool to write default files, often both HTML and XML; confirm behavior with your installed version. To be explicit, include the extension you want.

```bash
theHarvester -d example.com -l 100 -b all -f /tmp/harvest.json
```

Purpose: write a JSON report for an authorized domain. Syntax: `-d` domain, `-l` limit, `-b` sources, `-f` path with extension. Required privileges: none. Expected output: a JSON file plus the usual console summary. Common errors: an extension the tool does not recognize, an unwritable directory, or a report that is empty because no sources responded. Security implications: the file contains findings about authorized assets and possibly personal-style strings; store it appropriately. Verification: validate with `python -m json.tool /tmp/harvest.json`.

A handy validation step before parsing anything is:

```bash
python -m json.tool /tmp/harvest.json | head -n 60
```

Purpose: pretty-print the beginning of a JSON report to inspect its structure. Prerequisites: Python 3.11 or newer. Expected output: indented JSON showing top-level keys. Common errors: the file is actually HTML because the extension was ignored, or the JSON is truncated. This step is essential because field names have changed across theHarvester versions; write your parser against the file you actually have.

## Format-by-format guidance

### HTML

HTML is the most readable format for a person. Findings are grouped into sections such as emails, hosts, and URLs, often with links. Use it for manual review and as a human-friendly attachment. It is awkward to parse programmatically, so keep a structured format alongside it when automation is involved.

### JSON

JSON is the preferred automation format. A structured report typically groups findings into arrays or objects by category. The exact schema varies by release, so inspect a sample before writing code. JSON is easy to load in Python, store in a database, or compare across runs.

### XML

XML is an older structured format that some reporting pipelines prefer. It is more verbose than JSON and less convenient in modern Python, but it remains useful for interoperability with tools that expect XML. Validate it with an XML parser before relying on it.

### CSV

CSV produces rows and columns that open directly in spreadsheet software. It is convenient for reviewing and sorting findings manually, and for building tables in reports. Nested information such as multiple sources per finding does not fit CSV well, so some detail may be lost.

### Text

A plain text report is simple and portable. It is useful for a quick look or for piping names into another tool, but it usually lacks the structured categories and metadata that JSON preserves.

## Parsing JSON in Python

The following illustrative script loads a JSON report and prints unique hostnames. Adapt the category names to the structure you observe in your own file.

```python
import json
from pathlib import Path

with Path("harvest.json").open(encoding="utf-8") as handle:
    report = json.load(handle)

hosts = set()
for host in report.get("hosts", []):
    if isinstance(host, str):
        hosts.add(host)
    elif isinstance(host, dict):
        value = host.get("host") or host.get("name")
        if value:
            hosts.add(value)

for name in sorted(hosts):
    print(name)
```

Purpose: extract and print unique hostnames from a JSON report. Prerequisites: Python 3.11 or newer and a valid JSON export. The code handles two common shapes: a list of strings and a list of dictionaries with a host or name field. Expected output: one hostname per line. Common errors: a different top-level category name, or findings nested more deeply. Verification: compare the count with the HTML report from the same run. Security note: process only authorized results and avoid displaying personal-style strings unnecessarily.

A more robust pipeline should also deduplicate against a trailing dot and lowercase names, because DNS names are case-insensitive and may be written with a trailing dot.

## Parsing CSV in Python

CSV is useful when you want a quick spreadsheet-friendly inventory. The standard library handles it without extra dependencies:

```python
import csv

with open("harvest.csv", newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

print(f"Found {len(rows)} rows")
print("Columns:", ", ".join(rows[0].keys()) if rows else "none")
```

Purpose: read a CSV report and report its size and columns. Prerequisites: Python 3.11 or newer and a CSV export. Expected output: a row count and column names. Common errors: an empty file, or columns that differ between versions. Verification: open the CSV in a text editor and compare the header. Because the schema is version-dependent, always print the columns before writing code that depends on them.

## Evidence, provenance, and honest reporting

A report is only as credible as the context around it. Store the raw report alongside notes that record the domain, date, source selection, result limit, and tool version. If your report format preserves which source produced a finding, keep that information; it lets you say "this hostname was observed in a certificate log" instead of the vaguer "the tool found this hostname."

Be precise about what a finding means. A discovered email-style string is a published observation, not a verified account. A discovered hostname may not resolve. A resolved name does not prove a live service. These distinctions belong in the report, not just in the analyst's head. They are what make a recon deliverable defensible.

## Troubleshooting output

If a report is empty, the likely causes are no sources responding, an overly specific source selection, or an excessive limit that caused a provider to block the query; check the console output. If the file format is wrong, check the extension and the version's documented behavior. If a parser fails, inspect the actual structure with `python -m json.tool` or a text editor and adjust field names. If the same run produces multiple files, you may have omitted the extension and triggered defaults. More diagnostics are in [[Troubleshooting-Harvester]].

## Performance and storage

Structured reports are larger than text, and HTML can be surprisingly large if many results are included. On large domains, choose one structured format plus one readable format rather than all available options. Compress archives with `gzip` if you keep them long term. Parsing large JSON files into memory is fine for lab-sized results but may need a streaming approach for very large datasets.

## Automation

Automation should pick a stable structured format, validate the file, and compare findings across runs. Because schemas change between releases, include a schema check that fails clearly if expected fields are missing. A version upgrade then becomes a visible event rather than a silent source of empty reports. Full automation patterns are in [[Automation-Harvester]].

## Limitations

HTML is hard to parse. CSV loses nested detail. XML is verbose. JSON schemas are not guaranteed stable across versions. None of these formats can upgrade the epistemic status of a finding: a weak observation saved as JSON is still weak. The format preserves evidence; it does not create it.

## Summary

theHarvester's output formats range from human-readable HTML to machine-friendly JSON, XML, CSV, and text. Choose the format based on the next step, always include the extension to make the choice explicit, and inspect the actual structure before writing a parser because schemas vary by release. Preserve raw reports with scope, source, and version notes, and describe findings precisely so a published string is never mistaken for a verified account or a live service.

## A format selection matrix

The following table summarizes which format to choose for a given consumer. Treat it as guidance; the exact behaviour of extensions depends on your installed version.

| Consumer | Recommended format | Reason |
|---|---|---|
| Manual review | HTML | Grouped, readable sections |
| Python automation | JSON | Structured categories and metadata |
| Spreadsheet analysis | CSV | Rows and columns open directly |
| Interoperability with older pipelines | XML | Widely supported structured format |
| Quick shell inspection | Text | Simple to grep and count |

Keeping one structured format as the raw record and deriving others from it is a sound habit. If you only keep HTML, you lose the ability to parse reliably later. If you only keep JSON, a human reviewer may struggle. Most engagements benefit from one of each.

## Worked example: from report to inventory

Suppose a collection produced `harvest.json`. The following script turns it into a simple inventory with counts per category and a deduplicated host list. Adapt category names to your schema.

```python
import json
from pathlib import Path

with Path("harvest.json").open(encoding="utf-8") as handle:
    report = json.load(handle)

for key in ("emails", "hosts", "urls"):
    values = report.get(key, [])
    if isinstance(values, list):
        print(f"{key}: {len(values)} observations")

hosts = {h.rstrip(".").lower() for h in report.get("hosts", []) if isinstance(h, str)}
print(f"Unique hosts: {len(hosts)}")
with open("hosts.txt", "w", encoding="utf-8") as handle:
    handle.write("\n".join(sorted(hosts)) + "\n")
```

Purpose: summarize category counts and write a normalized host list. Prerequisites: Python 3.11 or newer and a valid JSON report. Expected output: counts on screen and a `hosts.txt` file. Common errors: a schema where categories have different names or values are dictionaries. Verification: compare the unique host count with the HTML report. Security note: email-style strings in a report are published observations, not verified accounts; handle them minimally.

The normalized host list can then feed a controlled DNS check or be compared with an Amass export, as described in [[Host-Discovery]]. Because the script lowercases names and removes trailing dots, comparisons are less likely to produce false differences.

## Preserving provenance across conversions

Every conversion risks losing context. Text and CSV often discard which source reported a finding. JSON may preserve it if your version includes that metadata. Keep the raw file, record the tool version and source selection in a sidecar note, and write summaries from the raw file rather than retyping findings. This is what allows a reader to distinguish "published in a certificate" from "appeared in a search result," a distinction that matters for confidence.

## Common mistakes and misconceptions

One misconception is that the output format affects the quality of the findings. It does not; it affects what you can do with them. Collection determines quality.

Another mistake is assuming a missing extension still produces the format you want. Be explicit by including the extension, and validate the file after a run.

A third mistake is writing a parser without checking the schema. Versions differ, and an unvalidated parser can silently produce an empty inventory.

## Knowledge check

1. Which format is best for a human reviewer? Answer: HTML.
2. Which format is best for automation? Answer: JSON.
3. Why normalize hostnames before comparison? Answer: case and trailing dots otherwise create false differences.
4. What context is often lost when converting to text? Answer: the source and metadata for each finding.
5. Why validate a report after generation? Answer: to confirm the format and avoid parsing an empty or wrong file.

## Key terms

Serialization: converting in-memory results into a file format.
Extension: the suffix of a filename that often selects the output format in this tool.
Schema: the field names and structure of a structured report.
Pretty-printer: a tool that reformats JSON for human inspection.
Parser: code that reads a structured file and extracts values.
Normalization: converting values to a consistent form, such as lowercase hostnames.
Deduplication: removing repeated values from a dataset.
Provenance: information about where a finding came from.
Raw record: the unmodified output file kept as the authoritative source.
Fidelity: how much detail a format preserves from the original dataset.

## Study notes

The output format is the bridge between collection and use. Choose it based on who or what will read the result: a person, a script, or a spreadsheet. Keep the richest structured file as your raw record and derive other views from it, because you cannot recreate provenance once it has been discarded. Validate files after a run, inspect schemas before writing parsers, and store the version with the data so a future upgrade does not silently change your results.

## Quick reference: report handling checklist

1. Choose the format based on the next consumer before running collection.
2. Include the extension explicitly so the intended writer is selected.
3. Validate the file after a run with a JSON or XML tool as appropriate.
4. Inspect the schema before writing any parser; do not rely on remembered field names.
5. Normalize names by lowercasing and removing trailing dots before comparing datasets.
6. Keep the richest structured file as the raw record.
7. Store the tool version, source selection, and date alongside the report.
8. Derive human-facing views from the raw file rather than retyping findings.
9. Protect reports because they describe an organization's footprint and may contain personal-style strings.
10. Delete or archive reports according to policy when the engagement ends.

These steps are small but they compound. A report that is validated, versioned, and stored with its context can be reused months later to answer a question that was not asked at collection time. A report that is unvalidated and context-free is difficult to trust even a week later. The difference is not in the tool but in the handling discipline you apply around it.

## Closing perspective

The format you choose does not change what the tool found, but it determines whether you can use what it found. Keep the richest structured file as your raw record, derive other views from it, and store the context that makes the data reproducible. Those three habits turn a pile of output into evidence you can defend months later.

## References

- [theHarvester Documentation](https://theharvester.readthedocs.io/en/latest/) — theHarvester contributors, current. Accessed 2026-11-25.
- [theHarvester Source Repository](https://github.com/laramies/theHarvester) — theHarvester contributors, version 4.11.1, 2026-06-03. Accessed 2026-11-25.
- [JSON.org](https://www.json.org/) — JSON specification community, current. Accessed 2026-11-25.
- [Python csv Module Documentation](https://docs.python.org/3/library/csv.html) — Python Software Foundation, current. Accessed 2026-11-25.
- [Python json Module Documentation](https://docs.python.org/3/library/json.html) — Python Software Foundation, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Gather Victim Network Information (T1590)](https://attack.mitre.org/techniques/T1590/) — MITRE, current. Accessed 2026-11-25.
