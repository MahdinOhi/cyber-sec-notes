---
title: Volatility Output Interpretation
aliases:
  - Interpreting Volatility Results
  - Volatility Result Analysis
tags:
  - digital-forensics
  - memory-forensics
  - volatility
  - analysis
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Forensics
difficulty: advanced
---

# Volatility Output Interpretation

> [!info]+ Key idea
>
> A Volatility result table is an observation about captured state, not a conclusion about human behavior. Read the columns, preserve missing-value markers, name the data source, and write interpretation separately from fact. Corroborate before asserting.

## Introduction

Running a plugin is easy. Reading its output responsibly is harder. This note explains the structure of Volatility output, the meaning of missing-value markers, and the discipline of separating observation from interpretation from assumption. It applies to every verified plugin used in this vault: `windows.pslist`, `windows.pstree`, `windows.hashdump`, `linux.pslist`, `linux.pstree`, `linux.bash`, `linux.malfind`, `linux.ip.Addr`, `linux.ip.Link`, `mac.pslist`, `mac.pstree`, and `mac.ifconfig`. See [[Volatility-Plugin-Architecture]] for why output has a uniform structure and [[Volatility-Plugin-Selection]] for choosing a plugin.

> [!warning]+ Never fabricate output
>
> Illustrative column names in this note are schemas, not captured results. Do not copy them into a report as if they were observed. Only values produced by a documented run may be reported.

## Depth 1 — Fundamentals

### What a result table is

Every Volatility 3 plugin returns a TreeGrid. A TreeGrid has named columns, typed values, and an indentation level for tree-shaped output. A renderer turns it into text, CSV, JSON, or a database table. The columns are the plugin's declared output contract. They can change between builds, so an analyst reads the header of each actual run before interpreting values.

Tree-shaped plugins such as `windows.pstree`, `linux.pstree`, and `mac.pstree` use the indentation level to show parent-child relationships. A flat list plugin such as `windows.pslist` usually has indentation zero for all rows. A parser must preserve this structure rather than flattening it blindly.

### Reading a row

A responsible reading of a row follows four steps.

1. Identify the plugin and its data source.
2. Identify the column names and types in this run.
3. Note any missing-value markers.
4. State what the row observes before stating what it might mean.

For example, a row from `linux.bash` observes that a history structure existed in memory at capture time. It does not observe that a person typed the command, that the command succeeded, or that the timestamp reflects the person's local clock.

### Missing-value markers

The framework defines four reasons a cell may be empty.

| Marker | Meaning |
|---|---|
| Unreadable | The bytes could not be read from a layer |
| Unparsable | The bytes were read but could not be interpreted |
| NotApplicable | The field does not make sense for this row |
| NotAvailable | The value cannot be provided in this run |

These markers are evidence of a limitation. Replace them with a blank or zero only if the report explicitly explains the substitution, and preferably not at all. A cell marked unreadable may indicate a swapped page, an uncaptured region, or a deliberately invalid pointer.

### Observation, interpretation, assumption

This vault requires the three to stay separate. A useful report labels them.

- Observation: the plugin returned a row with these values from this source.
- Interpretation: the values are consistent with a given explanation.
- Assumption: a person acted in a particular way.

The first is supported by the tool. The second needs corroboration. The third needs evidence outside memory, such as logs, account records, or witness information.

## Depth 2 — Technical internals

### Column types and format hints

TreeGrid columns declare simple types: integers, strings, bytes, floats, and booleans. Format hints such as hexadecimal display advise the renderer how to show a value. A hexadecimal identifier and a decimal identifier may represent the same number. Always record the representation used in the run.

### Why values can be wrong

Three mechanisms produce wrong values.

1. Symbol mismatch. A field is read from the wrong offset. The value looks plausible but belongs to a different member.
2. Missing pages. A read fails and produces a marker, or partially succeeds with stale bytes.
3. Structure tampering. An attacker altered the structure that the plugin reads.

A fourth mechanism is analyst error: hard-coded column positions, incorrect timezone conversion, or silent replacement of markers. All four must be considered before a conclusion.

### Tree indentation

Plugins that return trees yield rows with an indentation level. The command-line renderer displays this as indentation or branching characters. CSV exports may include the level as a column or omit it. Before interpreting a tree from CSV, check whether the export preserved hierarchy. If it did not, reconstruct relationships from the parent identifier column instead.

### Time representation

Timestamps in memory are numeric values interpreted according to the operating system and symbol definitions. Converting them to human-readable form requires a timezone decision. State the timezone used and note clock drift uncertainty. Never claim that a timestamp proves when a person acted. It records when a system event was recorded by a clock that may be wrong.

### Plugin source map

| Plugin | Source read | Typical columns by role |
|---|---|---|
| `windows.pslist` | Kernel process structures | process identifier, parent identifier, image name, times |
| `windows.pstree` | Parent pointers in process structures | hierarchy level, process and parent identifiers, image name |
| `windows.hashdump` | Sampled registry data | account name, hash material |
| `linux.pslist` | Kernel task structures | task identifier, parent identifier, command name |
| `linux.pstree` | Parent pointers in task structures | hierarchy level, task and parent identifiers |
| `linux.bash` | Shell history structures | task identifier, command text |
| `linux.malfind` | Page protection and header patterns | task identifier, region address, protection, detection reason |
| `linux.ip.Addr` | Interface address structures | interface name, address, family |
| `linux.ip.Link` | Link configuration structures | interface name, link-layer address, flags |
| `mac.pslist` | Kernel process structures | process identifier, parent identifier, name |
| `mac.pstree` | Parent pointers in process structures | hierarchy level, process and parent identifiers |
| `mac.ifconfig` | Interface configuration structures | interface name, address information |

The column roles are generic descriptions, not captured output. Exact names and order depend on the installed build. Read the actual header before writing a report.

```mermaid
flowchart TD
  A["Plugin output file"] --> B["Read header and column types"]
  B --> C["Check missing-value markers"]
  C --> D["State observation"]
  D --> E["Name data source"]
  E --> F["Form interpretation with support"]
  F --> G["List alternative explanations"]
  G --> H["Corroborate with another source"]
  H --> I["Write finding with limits"]
```

The diagram shows that interpretation is a staged process. Skipping the marker check or the alternatives step produces a weak finding. Corroboration is the bridge between interpretation and a reportable conclusion.

## Depth 3 — Forensic analysis

### What each result supports

Process enumeration supports a statement about structures present in the sampled kernel view. A process tree supports a statement about recorded parent relationships. Hash output supports a statement about hash material in sampled data. Shell history supports a statement about history structures in memory. Network output supports a statement about interface configuration. Suspicious-region output supports a statement about page protection and header patterns, not a malware verdict.

### Artifact creation and storage

These artifacts are created by operating system and user-space activity and stored in volatile memory. They are captured only if the acquisition included the pages. The plugin reads the captured copy. This is why absence of a row is weak evidence: the structure may never have existed, may have exited, may have been swapped out, or may have been removed from the enumeration source.

### Reliability

Reliability depends on symbol accuracy, page availability, and structure integrity. A result is more reliable when the symbol match is verified, the verbose log is preserved, and a second source agrees. A result is less reliable when markers are frequent, the image is partial, or the plugin depends on a single enumeration structure.

### Supported and unsupported conclusions

Supported: "The captured kernel view recorded a process with identifier X and parent identifier Y." Unsupported: "Person P launched process X at time T." The second needs identity evidence, a trustworthy clock, and corroboration. State what the data cannot show even when it supports part of a claim.

### Alternative explanations

Every finding needs alternatives. For process trees, alternatives include service managers and container runtimes. For shell history, alternatives include stale buffers and administrative activity. For suspicious regions, alternatives include just-in-time compilation, packed software, and memory reuse. For network addresses, alternatives include dynamic assignment and network address translation.

## Depth 4 — Practical implementation

### Parsing CSV output safely

The script below reads a plugin export, preserves the header, and counts missing-value markers per column. It writes a quality report into the analysis directory. Validation status: NOT_TESTED. Adjust file names after inspecting real output.

```python
import csv
from pathlib import Path

analysis = Path("/cases/MEM-0008/analysis")
source = analysis / "pslist.csv"
target = analysis / "pslist_quality.txt"

markers = ("unreadable", "unparsable", "notapplicable", "notavailable")

with source.open(newline="", encoding="utf-8") as handle:
    reader = csv.DictReader(handle)
    header = reader.fieldnames or []
    rows = list(reader)

counts = {name: 0 for name in header}
for row in rows:
    for column, value in row.items():
        text = str(value).lower()
        if any(marker in text for marker in markers):
            counts[column] += 1

with target.open("w", encoding="utf-8") as handle:
    handle.write("columns: " + ", ".join(header) + "\n")
    handle.write("rows: " + str(len(rows)) + "\n")
    for column in header:
        handle.write(f"{column} markers: {counts[column]}\n")
```

The objective is to document data quality before interpretation. Dependencies are Python standard library. Installation is not needed. The script reads evidence-derived output and writes only to the analysis directory. Key functions are `csv.DictReader`, list comprehension, and string matching. Expected output is a small text report. An error such as `FileNotFoundError` means the export step did not run. A limitation is that marker text can vary by renderer; adapt the marker list after inspecting real output. This script never modifies the memory image.

### Building a simple timeline

The script below combines timestamp fields from a CSV export into a sorted list. It expects the analyst to identify which column holds a timestamp and what timezone the plugin used. Validation status: NOT_TESTED.

```python
import csv
from datetime import datetime, timezone
from pathlib import Path

source = Path("/cases/MEM-0008/analysis/pslist.csv")
time_column = "<name of the timestamp column in the actual run>"

rows = []
with source.open(newline="", encoding="utf-8") as handle:
    for row in csv.DictReader(handle):
        raw = row.get(time_column, "")
        if raw:
            # Replace this conversion with one verified for the plugin's format.
            rows.append((raw, row))

# Sort by raw text only when the format is known to be lexically ordered.
rows.sort(key=lambda item: item[0])
for raw, row in rows:
    print(raw, row.get("PID", "<name from actual header>"))
```

The objective is a transparent first pass at ordering events. Dependencies are Python standard library. The placeholder column names are intentional and must be replaced with names from the real header. Expected output is ordered lines. Error handling is minimal by design. Limitations are significant: raw text is not a reliable sort key for all timestamp formats, and no timezone conversion is performed. A production timeline must normalize to Coordinated Universal Time and document clock drift. This script is read-only.

### Writing the finding

A short finding template:

1. Question asked.
2. Plugin and installed build version.
3. Image identifier, hash reference, and symbol match status.
4. Observation with exact values and column names.
5. Interpretation with supporting sources.
6. Alternative explanations considered.
7. Limits and unresolved uncertainty.

Keep each item in its own paragraph. Do not merge observation and interpretation.

## Depth 5 — Advanced topics

### Cross-source correlation

Compare memory observations with disk and network evidence. A process name can be matched with an executable file. A shell command can be matched with file timestamps. An interface address can be matched with a packet capture. Record which source supplied each fact and where the sources disagree. [[Memory-Disk-Correlation-Lab]] demonstrates this workflow.

### Timelines and clock drift

Normalize all timestamps to Coordinated Universal Time. Record the original timezone and the conversion rule. Note that system clocks can drift or be changed. A timeline is an analytical construct, not evidence in its own right. Preserve the raw values alongside the normalized ones.

### Large-scale interpretation

Batch processing produces many output files. Use a structured store with columns for image identifier, plugin, run manifest, and output hash. Flag any run with a high density of missing-value markers for human review. Do not treat a clean-looking table as reviewed merely because it parsed successfully.

### Anti-forensic indicators

An attacker can alter the structures that plugins read. Compare list and tree output. Investigate disagreement. A suspicious region report alone is not a malware verdict; look for corroboration such as injected code indicators or matching disk artifacts. State uncertainty when corroboration is absent.

### Encrypted and cloud evidence

Encrypted pages and cloud-sourced snapshots can produce partial output. A high marker count may reflect capture limitations rather than attack activity. Record the acquisition method and the container format in the interpretation section so that a reviewer understands the limits.

## Common mistakes

- Copying illustrative column names into a report as observed values.
- Treating a missing-value marker as a zero.
- Claiming human action from a timestamp.
- Reporting a suspicious region as confirmed malware.
- Ignoring the plugin's data source.
- Omitting alternatives from a finding.

## Worked example: reading one process row carefully

A text export from `windows.pslist` shows a row with an identifier, a parent identifier, an image name, and two time values. The analyst begins by recording the plugin name, the framework version, and the symbol match status. Then the analyst reads the actual header in this run rather than relying on a remembered column order.

The observation is written first: the captured kernel view recorded a process structure with those values. The identifier is recorded as a decimal or hexadecimal value exactly as displayed. The time values are copied in raw form before conversion. The parent identifier is noted without interpretation.

The interpretation comes second: the parent identifier matches another row in the export, which is consistent with a child relationship in the recorded view. The analyst states that this is consistent, not proven, because both values came from the same enumeration source.

The assumption comes third: a person launched this process. The analyst explicitly marks this as unsupported by memory alone. Account data, logs, or witness information would be needed. Alternatives are listed: automated startup, a service manager, or a stale structure. The resulting paragraph is longer than a bare claim but defensible.

## Worked example: a row full of markers

A row from another plugin contains three missing-value markers and one readable name. A quick analyst might report the name and ignore the rest. A careful analyst reports the marker pattern. Unreadable fields may indicate pages that were not captured. Unparsable fields may indicate a structure layout mismatch. Not-applicable fields may be normal for that row type. Not-available fields may become available with better symbols.

The analyst checks verbose output and the symbol manifest. If the symbol match is verified and auxiliary sources are documented, the remaining markers are attributed to capture gaps. If the symbol match is uncertain, the whole row is treated as unreliable. The report states which fields were readable and which were not, and it does not fill gaps with estimates.

## Column-name traps

Column names vary between builds and renderers. An analyst who hard-codes `PID` in a parser may silently read the wrong column when a build uses a different name. The safe pattern is to read the header, identify candidate columns by name, print them, and confirm by inspection before parsing values.

A second trap is the representation of addresses. A hexadecimal string and an integer may represent the same value. Sorting or joining on text without normalizing representation produces false mismatches. Normalize only after recording the raw value, and document the normalization rule.

A third trap is the tree indentation level. A CSV export may include it as a column or drop it. If it is dropped, hierarchy must be reconstructed from parent identifiers, and the reconstruction must be described.

## Time handling in detail

A timestamp in a memory structure is a number interpreted under a system clock and a timezone. Three separate issues arise.

1. Representation: the plugin may display a raw number, an ISO-like string, or a localized value. Record what the run produced.
2. Timezone: converting to Coordinated Universal Time requires knowing the source timezone. Record the rule used.
3. Clock drift: the system clock may be wrong or may have been changed. A converted timestamp is still only a claim by that clock.

A finding should say that a structure recorded a value, not that a person acted at that time. Keep raw and normalized values side by side in the timeline. If two sources disagree, do not silently prefer one. List timezone error, clock drift, and timestamp semantics as alternatives.

## Corroboration standards

A result is corroborated when an independent source supports the same statement. Two plugins that read the same kernel structures are not fully independent. A memory process compared with a disk file is more independent, but a name match is weak. A shell history entry compared with a disk-resident history file is stronger if timestamps and content agree, while still requiring clock caveats.

State the strength of corroboration in the finding. Describe a source as independent only when it was produced by a different mechanism. Record which source supplied which fact. This prevents the common error of treating two views of the same structure as two witnesses.

## Reviewer checklist

A reviewer should confirm the following.

1. The actual header from the run was read before interpretation.
2. Missing-value markers were preserved and explained.
3. Observation, interpretation, and assumption are in separate paragraphs.
4. Raw timestamp values are preserved with a documented timezone rule.
5. The plugin's data source is named for each finding.
6. Alternatives are listed for every important interpretation.
7. Corroborating sources are genuinely independent and described as such.
8. Illustrative schemas from training material were not reported as observed values.

These checks make interpretation reviewable and keep uncertainty visible.

## Frequently asked questions

### Can I trust a column name from a tutorial?

No. Column names and types can change between builds. Read the header of the actual export, print it in the parser, and confirm it by inspecting a few rows. Hard-coded names cause silent misreads.

### Why keep raw values in a timeline?

Because conversion is an analytical step that can be wrong. Keeping the raw value lets a reviewer check the conversion rule. Normalize to Coordinated Universal Time for ordering, but do not discard the original representation.

### What does an unreadable value mean?

It means the bytes could not be read from a layer. Common causes include swapped pages, uncaptured pages, and invalid pointers. It is a limitation of the capture or the structure, not a value of zero. Report it as a marker.

### Does a timestamp prove when a person acted?

No. It records what a system clock reported for an event. Timezone settings and clock drift affect it. Human attribution requires separate evidence such as account records, logs, or witness information.

### Are two plugins from the same family independent sources?

Not fully. They often read related kernel structures through the same context. Their agreement supports internal consistency, not independent confirmation. A disk file or a packet capture is a more independent source.

### How do I report a suspicious-region result?

As a lead. State the observed protection and header characteristics, name the plugin and symbol status, then list legitimate explanations such as just-in-time compilation and packed software. Do not write a malware verdict from one plugin.

### What if a row disagrees with another source?

Report the disagreement first. Then list explanations: deletion before capture, rename, incomplete export, capture gap, symbol mismatch, or timestamp semantics. Do not choose the source that supports a preferred narrative.

### How much of the output should I preserve?

All of it. Preserve full unfiltered output, error logs, the exact command, and the derived scripts. A reviewer needs the whole record to test an interpretation. Filtering is allowed on a copy.

### What separates observation from interpretation?

Observation is a statement about what the tool returned from a named source. Interpretation is a claim that the observation is consistent with an explanation. Assumption is a claim about human action. Write them in separate paragraphs.

### When is a finding ready for review?

When the record includes the question, tool version, plugin list, symbol status, raw output, missing-value checks, timezone rule, alternatives, and explicit uncertainty. A clean-looking table alone is not enough.

### A four-paragraph finding template

Paragraph one states the observation: plugin name, build, source, and exact values. Paragraph two states the interpretation with support and names the source of each supporting fact. Paragraph three states the assumption and what evidence would be needed to support it. Paragraph four lists alternatives and unresolved uncertainty. Four short paragraphs are more useful than a long narrative because a reviewer can locate each level quickly.

### Handling disagreement between exports

When two exports disagree, begin by checking mechanics. Are the column names equivalent? Are identifiers represented in the same base? Did a renderer drop hierarchy? Do both plugins use the same symbol table? Only after these checks should an analyst consider substantive explanations such as stale structures or tampering. This order prevents a formatting difference from becoming a false finding.

### Preserving the audit trail

An audit trail contains the exact commands, the plugin list from the installed build, the version string, the symbol manifest, the full exports, the error logs, and the parsing scripts. Any derived timeline or joined report references these files. If a value in a report cannot be traced to a row in an export, the report is incomplete. Traceability is the practical test of interpretation quality.

### Avoiding narrative drift

Narrative drift happens when an analyst starts with a cautious observation and gradually writes a confident story. Guard against it by rereading the finding after a break and asking whether each claim still points to a specific row. Remove any sentence that cannot be traced. Keep alternatives visible even when they seem unlikely. A finding that survives this check is defensible.

### Closing reminder

A table of values is not a finding. It becomes a finding only when an examiner names the source, states the limits, separates what was observed from what is inferred, and lists what could explain the observation besides the preferred story. That work takes longer than running the plugin, and it is the part that makes the result useful to someone else.

Before closing a case, reread the first paragraph of each finding. If it sounds like a conclusion rather than an observation, rewrite it. The discipline is small but it protects the entire analysis from drifting beyond what the image can support.

### Final note on confidence

Confidence in a finding comes from three things: a verified symbol match, a complete export with preserved markers, and an independent corroborating source. Missing any one of them reduces confidence but does not erase the observation. State the level of confidence in words rather than numbers, and explain what would raise it. A reader can then decide how much weight to give the result.

## Summary

Interpretation begins with the actual header, continues through missing-value markers, and separates observation from interpretation from assumption. Each plugin reads a specific source and supports a narrow statement about captured state. Corroboration, timezone discipline, and explicit alternatives turn a result table into a defensible finding. Preserve raw output and write the interpretation as a separate analytical product.

## References

- [Volatility 3 Basics](https://volatility3.readthedocs.io/en/latest/basics.html) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [How to Write a Simple Plugin](https://volatility3.readthedocs.io/en/latest/simple-plugin.html) — Volatility Foundation. Accessed 2026-11-27.
- [Windows Getting Started Tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-windows-tutorial.html) — Volatility Foundation. Accessed 2026-11-27.
- [Linux Getting Started Tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-linux-tutorial.html) — Volatility Foundation. Accessed 2026-11-27.
- [macOS Getting Started Tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-mac-tutorial.html) — Volatility Foundation. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
