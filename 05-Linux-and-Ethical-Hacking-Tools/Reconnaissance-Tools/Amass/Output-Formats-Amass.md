---
title: Amass Output Formats
aliases:
  - Amass JSON Output
  - Amass Export Formats
tags:
  - linux
  - ethical-hacking
  - reconnaissance
  - amass
  - automation
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Amass Output Formats

> [!info]+ Key idea
>
> Amass can export its findings as plain name lists, structured JSON or CSV, and graph formats such as GraphML or DOT, and choosing the right format at the start determines whether the results can be fed to another tool, parsed by a script, or explored visually.

## Why output format matters

The same enumeration can be useful in very different ways depending on how it is saved. A plain list of names is perfect for piping into another command. JSON preserves evidence and relationships for programmatic analysis. A graph export lets you see connections visually. If you choose the wrong format, you may have to re-run the enumeration later, which wastes time and, for active runs, generates unnecessary traffic.

Because all Amass output handlers read from the same graph, the formats are consistent: the names in a text file correspond to the nodes in a JSON file. What changes is how much detail is preserved. Plain text usually keeps only names; JSON keeps names plus evidence, addresses, sources, and timestamps; graph formats keep nodes and edges.

## The main formats

### Plain text

Plain text is the default style for many runs. With an output flag, Amass writes one discovered name per line. This is the simplest format and the most interoperable with shell tools.

```bash
amass enum -d lab.example -o /tmp/amass-names.txt
```

Purpose: save discovered names to a text file. Syntax: `amass enum -d <domain> -o <file>`. Required privileges: none. Expected output: one name per line in the file. Practical example: generate an input list for a controlled Nmap scan in your lab. Common errors: writing to an unwritable path, or an empty file when no names were found. Security implications: the file may contain information about authorized assets; store it appropriately. Verification: count lines with `wc -l` and inspect a few with `head`.

Plain text loses evidence. If you need to know which source reported a name or when it was seen, use JSON.

### JSON

JSON is the preferred format for automation. A structured record can include the name, the sources that reported it, the addresses it resolved to, timestamps, and relationship information. The exact schema differs between Amass versions, so always inspect a small export before writing a parser against it.

```bash
amass enum -d lab.example -o /tmp/amass.json -oJ
```

This illustrative command assumes a `-oJ` flag for JSON output in your version; confirm the exact flag with `amass enum -h`. Purpose: export structured data. Expected output: a JSON file containing records rather than a plain name list. Verification: validate with `python -m json.tool /tmp/amass.json` to confirm it parses.

Inspecting the top-level structure before parsing is a good habit:

```bash
python -m json.tool /tmp/amass.json | head -n 60
```

Purpose: pretty-print the first part of a JSON export. Prerequisites: Python 3.11 or newer. Expected output: indented JSON showing field names. Common error: a file that is actually plain text because the wrong flag was used. This step tells you which keys exist so your parser matches reality instead of assumptions.

### CSV

CSV produces rows and columns that open in spreadsheet software. It is convenient for manual review and for building tables in a report. Each row typically represents an asset with columns for name, address, source, and other attributes. Because column layouts vary by version, read the header before using the data.

### Graph formats

GraphML and DOT are graph serialization formats. GraphML is an XML-based format supported by graph visualization tools; DOT is the text format used by Graphviz. Exporting one of these preserves nodes and edges, which is what you need for the relationship analysis described in [[Asset-Relationships]].

```bash
dot -Tpng /tmp/amass.dot -o /tmp/amass-graph.png
```

Purpose: render a DOT graph export into a PNG image. Prerequisites: Graphviz installed with `sudo apt install graphviz`. Syntax: `dot -Tpng <input.dot> -o <output.png>`. Expected output: an image showing the asset graph. Common errors: a malformed DOT file or a graph so large that the image is unreadable. Verification: open the image and confirm nodes and edges are visible. Security note: use only graphs built from authorized data.

Large graphs are rarely useful as a single image. Filter to one domain or a few relationships before rendering, and label the result clearly as a lab example.

## Choosing a format by task

Match format to the next step. If you are feeding a list into another command-line tool, use plain text. If you are writing Python, use JSON. If you are producing a spreadsheet or a human-reviewed table, use CSV. If you are demonstrating infrastructure relationships or investigating shared certificates and addresses, use a graph format. Many analysts export more than one format in a single run, which is efficient because all handlers read the same stored graph.

## Parsing JSON in Python

Python is the most common way to consume Amass JSON. The following illustrative script counts how many times each data source appears in an export. Adapt the field names to your version's schema after inspecting the file.

```python
import json
from collections import Counter

with open("amass-output.json", encoding="utf-8") as handle:
    records = json.load(handle)

source_counts = Counter()
for record in records:
    for source in record.get("sources", []):
        name = source.get("name", "unknown")
        source_counts[name] += 1

for source, count in source_counts.most_common():
    print(f"{source}: {count}")
```

Purpose: summarize which data sources contributed findings. Prerequisites: Python 3.11 or newer and a JSON export. The code loads the file, iterates over records, counts source names, and prints them in descending order. Expected output: one line per source with a count. Common errors: a different field name in your version, or a records structure that is a dictionary rather than a list. Verification: compare total counts with the number of names in a text export from the same run. Security note: process only authorized data and avoid printing personal information from registration records.

For very large exports, loading everything into memory may be costly. Consider a streaming parser or process the file in chunks. On a lab-sized domain, the simple approach is fine.

## Shell processing of text output

Text output composes well with standard Linux tools. Useful operations include sorting, removing duplicates, counting, and filtering by suffix.

```bash
sort -u /tmp/amass-names.txt | grep '\.lab\.example$' | wc -l
```

Purpose: count unique discovered names ending in the lab domain. Syntax: `sort -u` removes duplicates, `grep` filters by suffix, and `wc -l` counts lines. Required privileges: none. Expected output: a single number. Practical example: verify that scope filtering worked by counting only in-scope names. Common errors: a regex that does not match because of trailing dots in DNS names, or an empty file. Security implications: none. Verification: run the command without `wc -l` to inspect the matching names.

## Output, evidence, and honesty

Whatever format you choose, preserve the link between a finding and its evidence. A name list with no provenance is weak documentation. JSON that includes sources and timestamps is stronger, and it supports the important distinction between "seen in a source" and "confirmed live." When writing a report, state which format you analyzed and whether findings were validated by DNS. Never present a passive data-source observation as a verified live service, and never present a contact address as a verified account.

Store raw exports alongside your analysis. Recomputing results later from raw data is far more credible than trusting a summary that someone typed by hand.

## Troubleshooting output

An empty output file usually means no findings or a scope filter that is too strict; check verbose output to see whether sources produced events. A file that looks like text when you expected JSON means the format flag was missing or unsupported in your version. A parser that fails on a JSON file often reflects a schema change between versions, so inspect the actual keys. Graph rendering that produces an unreadable image means the graph is too large; filter before rendering. More general diagnostics are in [[Troubleshooting-Amass]].

## Performance and storage

JSON and graph exports are larger than text files because they carry evidence and relationships. On a big engagement, plan disk space and avoid exporting every format if only one will be used. Writing several formats in one run is cheaper than re-running enumeration, but it still multiplies output size. Compress archived exports with `gzip` if you need to keep them long term.

## Automation

Automation should choose a stable format and validate it. A scheduled job can export JSON, check that the file parses, extract names, and compare them with the previous run. Because schemas may change when the tool is upgraded, include a small schema check in the pipeline so a version change fails visibly rather than producing silently wrong results. These patterns are part of [[Automation-Amass]].

## Limitations

Plain text discards evidence, so it cannot support provenance claims. JSON schemas are not guaranteed stable across major versions, so parsers need maintenance. CSV columns vary and are awkward for nested data such as multiple sources per name. Graph exports are hard to read at scale. None of these formats can turn a weak finding into a strong one; they only preserve what the collection stage observed.

## Summary

Output format determines what you can do with an Amass result. Text is simple and composable, JSON preserves evidence for automation, CSV suits manual review, and graph formats reveal relationships. Decide the format based on the next step, inspect a sample before writing a parser, and keep raw exports with your analysis. Above all, preserve provenance so each finding can be described accurately as an observation from a named source, validated or not.

## Worked example: one run, three consumers

To see why format choice matters, consider a single authorized enumeration whose results feed three different consumers: a shell pipeline, a Python inventory script, and a visual report for a lab instructor. Running collection once and exporting three formats is efficient because all writers read the same graph.

```bash
amass enum -d lab.example -o /tmp/lab-names.txt -oJ -o /tmp/lab-data.json
```

Purpose: produce a text name list and a JSON export in one pass. The exact format flags vary by version; confirm with help. Expected output: two files describing the same discoveries. You then process each for its consumer.

For the shell pipeline, a simple count and suffix filter verifies scope:

```bash
sort -u /tmp/lab-names.txt | grep '\.lab\.example$' | wc -l
```

For the Python script, load the JSON and extract names plus their evidence so the inventory records where each finding came from:

```python
import json
from pathlib import Path

with Path("/tmp/lab-data.json").open(encoding="utf-8") as handle:
    records = json.load(handle)

inventory = []
for record in records:
    name = record.get("name")
    if not name:
        continue
    sources = [s.get("name", "unknown") for s in record.get("sources", [])]
    inventory.append((name.rstrip("."), ",".join(sources)))

for name, sources in sorted(inventory):
    print(f"{name}\t{sources}")
```

Purpose: build a tab-separated inventory of names and their sources. Prerequisites: Python 3.11 or newer and a JSON export. The script reads records, extracts a name and source names, and prints them. Expected output: one line per name with a source list. Common errors: a schema where sources are stored differently, or no evidence field. Verification: compare the name count with the text export. Security note: keep the inventory with authorized data only. Because schemas differ between releases, inspect your file first and adapt field names.

For the visual report, export a graph format and render a filtered slice, as described earlier. The three consumers now agree because they all came from one graph. Had you re-run collection for each format, the results might differ because sources and DNS change between runs, making your report internally inconsistent.

## Preserving evidence through format conversions

When you convert between formats, you usually lose information. Text keeps names only. CSV keeps flat columns. JSON can keep evidence and relationships. A sound rule is to keep the richest format as your raw record and derive other formats from it. If you start from a text list, you can never reconstruct which source reported a name, so you cannot write a precise provenance statement later.

Apply the same rule to reports. Store the raw export with a timestamp, tool version, and configuration identifier. Write summaries from it rather than from memory. If a colleague questions a finding, you can point to the exact record and its source.

## Common mistakes and misconceptions

A common mistake is assuming the output flag name is stable across versions. It is not. Always check help. A flag that silently does nothing produces a text file where you expected JSON, which then breaks your parser.

Another misconception is that a larger file means better data. A graph export is larger because it carries relationships, not because it found more assets. Choose by consumer, not by size.

A third mistake is parsing a JSON export without inspecting it. Schema changes between major versions are common, and a parser written against a remembered structure will produce empty or wrong results. Validate with a schema check and fail loudly.

## Knowledge check

1. Which format is best for programmatic automation? Answer: JSON, because it preserves structured evidence.
2. What does a plain text export discard? Answer: sources, timestamps, and relationships.
3. Why export all needed formats in one run? Answer: sources and DNS change over time, so separate runs may disagree.
4. What should you do before writing a parser? Answer: inspect the actual export structure with a JSON pretty-printer.
5. What does GraphML preserve that text does not? Answer: nodes and edges representing relationships.

## Comparing the formats at a glance

The following table summarizes the trade-offs so you can pick a format quickly. It is a guide rather than a specification, because exact capabilities depend on the installed version.

| Format | Human readable | Machine readable | Keeps evidence | Keeps relationships | Best use |
|---|---|---|---|---|---|
| Text | Yes | Via shell tools | No | No | Piping names to another command |
| JSON | Partly | Yes | Yes | Yes | Python automation and diffing |
| CSV | Yes | Yes | Partly | No | Spreadsheet review and tables |
| GraphML or DOT | With a viewer | Yes | Partly | Yes | Visual relationship analysis |

Reading the table, the practical rule is that text is for pipelines, JSON is for programs, CSV is for people with spreadsheets, and graph formats are for questions about connections. A professional engagement often keeps JSON as the raw record and produces one human-facing format from it.

## Archiving and reproducibility

Keep raw exports for the duration of the engagement and beyond if your policy requires it. Store them with the configuration, version string, and a short note describing the command used. A result without that context cannot be reproduced, and a reader cannot tell whether a finding came from a broad source set or a narrow one. Compress old exports to save space, and protect them because they describe an organization's external footprint.

## References

- [Amass Documentation](https://owasp-amass.github.io/docs/) — OWASP Amass contributors, current. Accessed 2026-11-25.
- [Amass Source Repository](https://github.com/owasp-amass/amass) — OWASP Amass contributors, version 5.1.3, 2026-10-25. Accessed 2026-11-25.
- [JSON.org](https://www.json.org/) — JSON specification community, current. Accessed 2026-11-25.
- [Graphviz DOT Language](https://graphviz.org/doc/info/lang.html) — Graphviz contributors, current. Accessed 2026-11-25.
- [GraphML XML Format](https://graphml.graphdrawing.org/) — GraphML community, current. Accessed 2026-11-25.
- [Python json Module Documentation](https://docs.python.org/3/library/json.html) — Python Software Foundation, current. Accessed 2026-11-25.
