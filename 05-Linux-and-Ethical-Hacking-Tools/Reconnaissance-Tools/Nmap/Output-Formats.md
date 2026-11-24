---
title: Nmap Output Formats
aliases:
  - Nmap Output Formats
  - Nmap Output Options
tags:
  - nmap
  - output
  - reporting
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Nmap Output Formats

> [!info]+ Key idea
>
> Nmap can write the same scan in several formats: human-readable text, structured XML, a deprecated greppable form, and a terse script-kiddie style. Choosing the right format determines whether results are easy to read, easy to parse, or both.

> [!warning]+ Authorized use only
>
> All examples write output under `~/recon-lab/` from scans of `192.168.56.10`. Output files contain evidence about authorized lab systems and should be handled carefully.

## Introduction

A scan that exists only on a terminal screen is difficult to report and impossible to compare later. Nmap writes results to files in several formats, and a single run can produce more than one at the same time. Understanding the formats matters because some are designed for people, some for machines, and one is deprecated.

The output system writes from a common internal result model, so the different formats describe the same run. That consistency is why XML is the correct source for automation and why normal text is the right format for a quick review.

This note explains each format, the flags that select it, verbosity levels, and how to choose combinations. XML is described in depth in [[XML-Output]].

## The Output Pipeline

```mermaid
flowchart TD
    A["Internal result model"] --> B["Normal output writer"]
    A --> C["XML writer"]
    A --> D["Greppable writer, deprecated"]
    A --> E["Script kiddie writer"]
    B --> F["Files in recon-lab outputs"]
    C --> F
    D --> F
    E --> F
```

The diagram shows that the writers are parallel consumers of the same model. Selecting several flags does not repeat the scan; it writes several views of one scan.

## Format Reference

| Flag | Format | Intended use | Status |
| --- | --- | --- | --- |
| `-oN <file>` | Normal | Human reading and reports | Current |
| `-oX <file>` | XML | Machine parsing and evidence | Current |
| `-oG <file>` | Greppable | Text processing with grep | Deprecated |
| `-oS <file>` | Script kiddie | Terse stylised output | Current but niche |
| `-oA <base>` | All major formats | Writes normal, XML, and greppable | Current |

The greppable format is deprecated in current Nmap releases. New automation should use XML instead. The `-oA` option still includes it for compatibility, but a pipeline that reads `-oA` output should ignore the greppable file.

## Normal Output

Normal output is the default when no file is specified. With `-oN`, it is written to a file while the terminal still shows progress.

```bash
# Write a human-readable report
nmap -sS -T3 -p 22,80 192.168.56.10 \
  -oN ~/recon-lab/outputs/normal.txt
```

Normal output includes host summaries, port tables, service information, and any script output. It is the format most people read first. It is not a reliable input for a parser because spacing and wording change between versions.

## XML Output

XML output is structured and versioned. It is the correct format for automation and for evidence that must survive tool upgrades.

```bash
# Write structured XML output
nmap -sS -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/structured.xml
```

The file contains elements for hosts, ports, states, services, OS matches, and scripts. A Python parser can read it with `xml.etree.ElementTree`. The structure is described in [[XML-Output]].

## Combining Formats

Writing two formats from one scan is useful because a person can read one and a script can read the other.

```bash
# Write both normal and XML output from one scan
nmap -sS -T3 -p 22,80 192.168.56.10 \
  -oN ~/recon-lab/outputs/combined.txt \
  -oX ~/recon-lab/outputs/combined.xml
```

Because both files come from the same run, they cannot disagree about the scan. This is better than running the scan twice and trying to reconcile two separate executions.

The `-oA` option writes several files with a shared base name.

```bash
# Write all formats with a shared base name
nmap -sS -T3 -p 22,80 192.168.56.10 \
  -oA ~/recon-lab/outputs/all-formats
```

This produces files with `.nmap`, `.xml`, and `.gnmap` extensions. Ignore the greppable file in new work.

## Verbosity and Debugging

Verbosity changes how much information is printed and stored. `-v` adds detail; `-vv` adds more. `-d` enables debugging output, and `-d1` or higher increases the level.

```bash
# Verbose scan with normal output
nmap -v -sS -T3 -p 22,80 192.168.56.10 \
  -oN ~/recon-lab/outputs/verbose.txt

# Debug level one for learning
nmap -d1 -sT -T3 -p 80 192.168.56.10
```

Verbosity is useful for seeing which hosts and ports are processed. Debugging is useful for understanding timing decisions. Neither changes the packets sent.

## Appending and Resuming

By default, an output file is overwritten on each run. `--append-output` appends instead, which is useful for a log of repeated scans. `--resume` continues an interrupted scan from a file written in greppable format, but that format is deprecated, so a new pipeline should restart the scan instead.

```bash
# Append a second run to an existing output file
nmap -sn -T3 192.168.56.0/24 \
  --append-output -oN ~/recon-lab/outputs/discovery-log.txt
```

Appending is convenient for a simple log but makes parsing harder because the file may contain several runs. Dated separate files are a better choice for automation.

## Practical: A Dated Output Directory

```bash
# Create a dated directory and write several formats
STAMP=$(date -u +%Y%m%dT%H%M%SZ)
OUT=~/recon-lab/outputs/$STAMP
mkdir -p "$OUT"

nmap -sS -T3 -p 1-1024 192.168.56.10 \
  -oN "$OUT/scan.txt" -oX "$OUT/scan.xml"

printf '%s\n' "$OUT" > ~/recon-lab/latest-run.txt
ls -l "$OUT"
```

This pattern keeps each run separate and records where the latest one can be found. It is the foundation of the automation described in [[Reconnaissance-Automation]].

## Python: Reading Normal and XML Output

```python
import xml.etree.ElementTree as ET
from pathlib import Path

latest = Path.home() / "recon-lab" / "latest-run.txt"
run = Path(latest.read_text().strip())
root = ET.parse(run / "scan.xml").getroot()

text_report = (run / "scan.txt").read_text()
print("Normal output has", len(text_report.splitlines()), "lines")
print("XML reports", len(root.findall("host")), "hosts")
```

`ET.parse` loads the XML and `findall("host")` counts hosts. The normal file is read as text and counted by lines. Expected output is two numbers describing the same scan. This is a simple consistency check between formats.

## Detection and Remediation

Output files stay on the scanner, not the target, so they do not affect detection. Their handling matters for evidence quality. Store files with restricted permissions, keep them dated, and record the command and version alongside them.

## Limitations

Normal output is not stable enough for parsing. Greppable output is deprecated. XML is stable but verbose. `-oA` includes the deprecated format, so a pipeline should select files explicitly.

## Common Errors

One error is parsing normal output with regular expressions instead of reading XML. Another is relying on the greppable format in new automation. A third is overwriting a previous run and losing the ability to compare.

## Historical Context

Greppable output was created when shell pipelines were the main automation tool. As XML support matured and Python became common, the greppable format became unnecessary and was deprecated. The transition is a good example of a tool adapting to new automation practices.

## Advanced Considerations

A mature pipeline writes XML only, stores the raw file, and generates any human-readable view from it. This avoids format divergence and keeps a single source of truth. See [[Nmap-Automation]].

## Extended Discussion: Evidence Reproducibility

A report should point to the exact output file that supports each finding. Dated directories make this straightforward. Appending to a single file makes it difficult because a finding may refer to one run among several. Choose a storage layout that makes evidence unambiguous.

## Summary

Use normal output for reading, XML for parsing, and dated directories for storage. Avoid the deprecated greppable format in new work. Write several formats from one scan rather than repeating the scan.

## Historical Context

Early Nmap automation relied on the greppable format because shell tools such as grep, awk, and cut were the standard way to process text. As Python became common and XML support matured, the greppable format became unnecessary and was deprecated. The normal and XML formats remain because they serve distinct needs: reading and parsing.

Understanding that history explains why older tutorials recommend `-oG` and why current guidance does not. The format still exists for compatibility with existing scripts, but new work should use XML.

## Detailed Format Comparison

Normal output is designed for a reader. It uses headings, indentation, and tables. Its layout changes between versions because the presentation improves over time. That flexibility makes it pleasant to read and unsuitable for a parser.

XML output is designed for programs. It has a declared version, a root element, and nested elements with attributes. Fields such as port state and service name are stored as attributes rather than prose. A parser can locate them without guessing about spacing.

The deprecated greppable format puts each host and port on a single line with fixed delimiters. It was convenient for shell pipelines but fragile. The script kiddie format is a stylised variant of normal output with little practical value in professional work.

```bash
# Compare the size of formats produced from one scan
ls -l ~/recon-lab/outputs/all-formats.*
```

Expected output is several files of different sizes describing the same scan. The XML file is usually the largest because it carries the most structure.

## Verification of Output Consistency

When two formats are written from one scan, a simple check confirms consistency.

```python
import re
from pathlib import Path

base = Path.home() / "recon-lab" / "outputs" / "all-formats"
text = Path(str(base) + ".nmap").read_text()
open_ports = len(re.findall(r"^\d+/tcp\s+open", text, re.MULTILINE))

import xml.etree.ElementTree as ET
root = ET.parse(str(base) + ".xml").getroot()
xml_open = sum(
    1
    for port in root.findall(".//port")
    if port.find("state") is not None
    and port.find("state").get("state") == "open"
)

print(f"Normal output open ports: {open_ports}")
print(f"XML open ports: {xml_open}")
```

The script counts open TCP ports in both formats. Expected result is agreement. This is a useful teaching example but should not become a permanent parser; the XML file alone should be the source of truth in a pipeline.

## Evidence Handling

Output files are evidence. Store them in dated directories, restrict access, and record the command and Nmap version with them. A file that can be modified freely is weaker evidence than one kept alongside a record of how it was produced.

Appending to a single file creates a log but makes parsing harder. Separate dated files are better for automation. If a log is needed, generate it from the dated files rather than writing directly to one file.

## Security Analysis for Defenders

Output files remain on the scanner and are not visible to the target. They do not affect detection. Their risk is informational: an output file may contain version details, hostnames, and script results that should not be shared widely. Handle them according to the engagement's data handling rules.

## Extended Discussion: Choosing a Storage Layout

A simple layout uses a top-level outputs directory with one dated subdirectory per run. Each subdirectory holds the XML file, a normal text file, and a small metadata file with the command and version. A pointer file records the latest run. This layout is easy to compare and easy to back up.

A more complex layout groups runs by target. That is useful when many hosts are scanned repeatedly. The choice matters more than it seems, because a bad layout makes change detection difficult later.

## Additional Practical Notes

The terminal display and the output file are independent. A scan can write a file while still printing progress. Verbosity affects both. When capturing output for a report, prefer the file over copying text from the terminal.

## Summary of Practice

Write XML for parsing, normal text for reading, and keep files in dated directories. Avoid the greppable format in new automation. Use one scan to produce multiple formats.

## Common Errors in Practice

A common error is overwriting the previous scan's output by reusing a fixed filename. A second is parsing normal output with a regular expression that breaks when Nmap changes its formatting. A third is including the deprecated greppable file in a new pipeline.

## Final Note on Reproducibility

Every output file should be accompanied by the command that created it and the version of Nmap used. A small metadata file in each dated directory is enough. Without it, a file found months later cannot be interpreted with confidence.

## Extended Example: A Complete Output Set

The following sequence writes a dated output directory with XML, normal text, and a metadata record. It is a pattern that scales from a single lab exercise to a larger engagement.

```bash
STAMP=$(date -u +%Y%m%dT%H%M%SZ)
OUT=~/recon-lab/outputs/$STAMP
mkdir -p "$OUT"

nmap -sS -T3 -p 22,80 192.168.56.10 \
  -oX "$OUT/scan.xml" -oN "$OUT/scan.txt"

{
  echo "Command: nmap -sS -T3 -p 22,80 192.168.56.10"
  echo "Time: $STAMP"
  nmap --version | head -n 1
} > "$OUT/metadata.txt"

ls -l "$OUT"
```

Expected result is a directory with three files. The XML file supports parsing, the text file supports reading, and the metadata file supports reproducibility. This is the minimum output set a professional pipeline should produce.

## Final Note on Format Choice

A single scan can be written in several formats at once, which is usually the best approach. Read the normal file, parse the XML file, and ignore the deprecated greppable file. The small extra disk space is worth the convenience.

## Additional Discussion

The format a team chooses shapes its workflow. A team that reads reports will prefer normal output. A team that builds inventories will prefer XML. A mature team uses both from one scan and keeps the XML as the source of truth. The deprecated greppable format remains only for legacy scripts.

One more habit is to record which format a report used as evidence. A finding cited from a normal text file is acceptable for reading, but a finding cited from XML is reproducible by a parser. Professional reports should prefer XML as the cited source.

A final practical habit is to name output files after the scan type and port set. A filename such as syn-top1000.xml conveys more than scan1.xml and makes a directory of runs easier to navigate.

Choosing output formats is part of designing a workflow. A reader needs normal output, a parser needs XML, and the dated directory keeps them together as one record of the run.

Consistent naming and dated directories turn a folder of files into a usable evidence archive.

Write both formats from a single scan.

## Knowledge Check

- Which flag writes XML output?
- Which format is deprecated?
- What does `-oA` produce?
- Why is normal output unsuitable for a parser?

## References

- [Nmap Output Formats](https://nmap.org/book/man-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [Python xml.etree.ElementTree Documentation](https://docs.python.org/3/library/xml.etree.elementtree.html) — Python Software Foundation, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Active Scanning T1595](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
