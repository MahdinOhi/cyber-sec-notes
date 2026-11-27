---
title: Timeline Utilities
aliases:
  - Timeline Tooling Overview
  - Super Timeline Utilities
  - Timeline Analysis Tools
tags:
  - digital-forensics
  - log-analysis
  - tool
  - timeline
type: tool
category: log-analysis
status: reviewed
created: 2026-11-27
updated: 2026-11-27
difficulty: intermediate
---

# Timeline Utilities

> [!info]+ Key idea
>
> Timeline utilities convert timestamped artefacts from many sources into a common sequence that an examiner can sort, filter, and correlate. The plumbing matters more than any single tool: parse once into a stable intermediate form, normalise time, export a reviewable format, and keep observation separate from interpretation.

This note is a map of the timeline toolbox and the workflow that connects its parts. The dedicated notes for [[Plaso]] and [[Timesketch]] explain those two tools in depth. This note does not repeat their option tables, installation steps, or worked examples. It explains why both are needed, how their outputs fit together, which other utilities in this domain feed or consume a timeline, and where the limits lie. The underlying method is in [[Timeline-Reconstruction]] and [[Timeline-Reconstruction-Logs]].

---

## 1. Fundamentals

### What a timeline utility does

A timeline utility reads timestamped records, converts them into a common structure, and presents them in time order. The input may be filesystem metadata, event logs, registry keys, browser history, memory artefacts, or network records. Each source uses different field names and time semantics. The utility reduces them to rows that share a timestamp, a description, a source, and an event type.

The word "timeline" is used in two ways in this domain. A narrow timeline covers one artefact type, such as process creation events from a Windows log. A super timeline combines all supported timestamped sources from an evidence set. A super timeline is broad and noisy. A targeted timeline answers a specific question with fewer events and less effort. Both are legitimate; the choice follows the investigative question. See [[Timeline-Reconstruction]].

### The four tool roles

Timeline work uses utilities in four roles. A single product may cover more than one role, but keeping the roles distinct makes the workflow easier to audit.

| Role | Function | Examples in this domain |
|---|---|---|
| Collection | Select and copy source artefacts | [[KAPE]], [[FTK-Imager]], [[The-Sleuth-Kit]] |
| Parsing | Convert source artefacts into events | [[Plaso]], [[EvtxECmd]], [[Event-Log-Explorer]], [[Chainsaw]], [[Hayabusa]] |
| Storage and export | Hold parsed events and produce review formats | [[Plaso]] storage file and `psort.py` |
| Review and correlation | Search, label, annotate, and combine events | [[Timesketch]], [[Autopsy]] |

Memory and network tools also contribute. [[Volatility-3]] produces process and socket events. [[Zeek]], [[TShark]], and [[Wireshark]] produce connection and protocol events. The correlation step brings these streams onto one time axis. See [[Memory-Timeline-Analysis]] and [[Network-Timeline-Analysis]].

### Why several tools are needed

No single utility reads every artefact well. A parser that handles EVTX records may not handle APFS metadata. A review platform that indexes millions of events may not decode a vendor-specific registry value. A super timeline parser may produce a wide net that needs triage by a detection tool. A practical investigation therefore uses a chain of tools, each with a defined input and output. The chain is only as strong as its weakest conversion, so record each step.

### Terminology defined at first use

- Event: one timestamped observation emitted by a parser.
- Timestamp description: a label stating what the timestamp means, such as last written or created.
- Parser: a component that reads one artefact type and emits events.
- Storage file: an intermediate container that holds parsed events before export.
- Body file: a pipe-delimited list of filesystem metadata used by The Sleuth Kit's `mactime` tool.
- Sketch: a Timesketch case container holding timelines, labels, and notes.
- Normalisation: converting timestamps and field names into a consistent form.
- Timezone: an offset or named region used to interpret a local clock value.
- Working copy: a verified duplicate of evidence. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

### A simple example

An examiner has a verified image of a workstation. They parse it with [[Plaso]] into a storage file, export JSONL, and import that file into a [[Timesketch]] sketch. They import a separate alert file from [[Hayabusa]] as a second timeline. After confirming that both imports use the same timezone assumption, they search the sketch for a process name and compare nearby network events from [[Zeek]]. The observation is temporal proximity. The interpretation is a possible relationship. Attribution to a person requires additional evidence.

---

## 2. Technical internals

### Architecture: parse once, export many times

The dominant design separates event extraction from event presentation. Parsing a large image is slow. Exporting from an intermediate storage file is fast. An examiner can therefore create a storage file once and produce several filtered views without reading the evidence again. The diagram shows the chain from verified evidence to a reviewed finding.

```mermaid
flowchart TD
  A["Verified working copy or image"] --> B["Collection tool selects artefacts"]
  B --> C["Parser reads artefacts"]
  C --> D["Event objects with timestamps"]
  D --> E["Storage file or exported JSONL"]
  E --> F["Review platform indexes events"]
  E --> G["CSV or JSON for spreadsheet review"]
  F --> H["Search labels and annotations"]
  G --> H
  H --> I["Correlated timeline and finding"]
  I --> J["Report with cited sources"]
```

The diagram shows why the intermediate form matters. Both the review platform and the spreadsheet path read the same export. An annotation added in review is interpretation stored beside observations. It is not new evidence. Any finding must cite the export and the source artefact.

### The event model

A useful event row carries several fields. The timestamp is the clock value from the source. The timestamp description states what that value means. The event type names the artefact class. The source path identifies which file or record produced the event. Parser-specific fields preserve details that do not fit the common columns.

The timestamp description is the most important field for interpretation. A file modification time and a registry last-write time both appear as timestamps, but they describe different system events. Neither proves when a person acted. Clock drift and manual changes remain possible. See [[File-Timestamps]], [[Clock-Synchronization]], and [[Timezones]].

### Output formats

Output formats differ in fidelity and purpose. Choose one that preserves the fields needed for the question and archive the original storage file where possible.

| Format | Produced by | Strength | Limit |
|---|---|---|---|
| Plaso storage file | `log2timeline.py` | Retains parser metadata and full event detail | Tool-specific; needs the Plaso toolchain to read |
| CSV | `psort.py -o csv` | Readable in spreadsheets | Weak structure; field order varies |
| JSON | `psort.py -o json` | Preserves structure | Larger files |
| JSONL | `psort.py -o jsonl` | One object per line; good for import | Requires a line-oriented reader |
| Timeline output | `psort.py -o timeline` | Compact text view | Limited fields |
| TSK body file | Filesystem tools and `mactime` | Efficient filesystem time listing | Filesystem metadata only |
| Sketch export | [[Timesketch]] | Preserves annotations and stories | Only as complete as the import |

Output module names and their exact fields change between releases. Check `psort.py --help` on the installed version before writing a procedure. Never invent sample rows and present them as captured output. Illustrative field names are acceptable when clearly labelled.

### Time normalisation

Events from different sources often use different time representations. Some carry a timezone offset. Some carry only local time. Some use epoch values. Before correlation, convert every timestamp to a stated common reference, usually Coordinated Universal Time, and record the assumption used for any value that lacked a zone. A wrong zone shifts events by hours and can invert their apparent order. See [[Timestamp-Formats]] and [[Timezones]].

Normalisation does not repair a wrong source clock. If a host clock drifted, the events stay shifted even after correct zone conversion. Treat a consistent offset across many independent sources as a lead about clock configuration, not as proof of an attacker changing time.

### Version sensitivity

Timeline tools change quickly. Parser sets grow and shrink. Output module names change. Option syntax changes between major releases. A procedure written for one version can fail or, worse, run with a different meaning in another. Record the tool name, version, parser list, timezone option, and full command for every run. Keep parser logs so that coverage is visible. [[Plaso]] and [[Timesketch]] document their own version behaviour in detail; this note states the general rule.

A storage file is also version-sensitive. A file created by an older release may not open in a newer one, or may open with different field names. Archive the export alongside the storage file. A durable export reduces dependence on a single tool version.

### Collection boundaries

A timeline shows only what was collected and parsed. If a log source rotated out before collection, its events will not appear. If a parser lacks support for a file system, its metadata will be missing. A gap in a timeline is ambiguous: it can mean anti-forensic activity, a parser gap, a collection gap, or a quiet period. Confirm the parser list and the collection log before calling a gap suspicious. See [[Log-Rotation]], [[Log-Retention]], and [[Missing-Log-Analysis]].

---

## 3. Forensic analysis

### Observation and interpretation

A timeline row is an observation that a parser emitted a value from a source. A cluster of rows near one time is an observation about temporal proximity. The interpretation is that activity occurred on the host in that period. The assumption is that the activity relates to the reported incident. The third statement needs corroboration from an independent source before it can be promoted. Keep all three in separate sections of a report.

### Artifact creation and storage location

Application artefacts are created by operating systems and applications on the examined system. Timeline tools create their own artefacts: storage files, exports, indexes, labels, and reports. These are derived evidence and analytical output, not original evidence. Keep them in a case output area. See [[Evidence-Classification]] and [[Original-vs-Forensic-Image-vs-Working-Copy]].

### Supported and unsupported conclusions

Supported conclusions include which events a chosen parser set produced, their normalised timestamps, their source artefacts, and their relative order. A review platform also supports statements about which labels were applied and by whom.

Unsupported conclusions include certainty about clock accuracy, user identity, and intent. A timeline cannot show events that were never collected or parsed. A label produced by a rule is a judgement, not a property of the original artefact. See [[Evidence-Authenticity]] and [[Limitations-of-Digital-Forensics]].

### Reliability and limitations

- Coverage depends on parser support for the artefact type and file system.
- Missing timezone information requires a recorded assumption.
- A super timeline is large and noisy; targeted timelines are often clearer.
- Parser errors may be recorded in logs that are easy to overlook.
- Deduplication behaviour differs between output modules; repeated events may be genuine.
- Index-based review depends on server availability until an export is archived.
- Correlation across sources is valid only after timezone and clock checks.
- A timeline shows order, not causation.

### Correlation

Correlation is the point of timeline work. Import events from independent sources and look for agreement rather than a single dramatic artefact. Combine filesystem events from [[Plaso]] with detections from [[Hayabusa]], process data from [[Volatility-3]], and connection metadata from [[Zeek]]. Add a source label to every import so that each event can be traced. Use [[Event-Correlation]] and [[Incident-Reconstruction]] for the reasoning method. A correlation is a hypothesis until it is tested against alternative explanations.

### Alternative explanations

Several events near one time can result from an installer, an antivirus scan, a backup job, or a user action. A file creation time can reflect copying rather than authorship. A registry last-write time can change during maintenance. A missing event can be absent from the source or lost in import. An analyzer label can be a false positive. State these alternatives and identify the evidence that would separate them.

---

## 4. Practical implementation

### Preparing an authorised workspace

Use an authorised image or working copy. Create separate folders for evidence, parse output, exports, and logs. Never write tool output into the evidence tree. All commands below are illustrative and were not executed during preparation of this note. Validation status: NOT_TESTED.

```bash
mkdir -p /case/evidence /case/output/timeline /case/logs
sha256sum /case/evidence/ws01.img > /case/output/timeline/ws01-image.sha256
```

The first line creates separate directories. The second records the image digest before parsing. The command does not modify the image.

### Checking the installed version

```bash
log2timeline.py --help > /case/logs/l2t-help.txt
psort.py --help > /case/logs/psort-help.txt
log2timeline.py --version >> /case/logs/l2t-help.txt 2>&1
```

These commands capture the options available in the installed release. Option names and output modules must be read from this output, not copied from a older procedure. Archive the help text with the case record. The exact text depends on the version and is not reproduced here.

### Creating a storage file and exports

```bash
log2timeline.py --storage-file /case/output/timeline/ws01.plaso \
  --zone UTC /case/evidence/ws01.img > /case/logs/l2t-ws01.log 2>&1
psort.py -o csv /case/output/timeline/ws01.plaso > /case/output/timeline/ws01.csv
psort.py -o jsonl /case/output/timeline/ws01.plaso > /case/output/timeline/ws01.jsonl
```

The first command parses the image into a storage file and records console output. `--zone` supplies a zone for timestamps that lack one; record that choice as an assumption. The second and third commands export the same events into two review formats. The CSV supports quick inspection. The JSONL supports import into [[Timesketch]]. One parse supports both exports. See [[Plaso]] for the detailed parser and option description.

### A filesystem body file with The Sleuth Kit

For a narrow question about filesystem times, a body file is a lighter path than a full super timeline.

```bash
fls -r -m / /case/evidence/ws01.img > /case/output/timeline/ws01.body
mactime -b /case/output/timeline/ws01.body > /case/output/timeline/ws01-mactime.txt
```

`fls` from [[The-Sleuth-Kit]] lists filesystem entries, and `-m` produces a body-file style line. `mactime` sorts those lines into a human-readable time listing. The body file is derived evidence from a working copy or image. Its timestamps carry the same semantics and clock caveats as any filesystem event. Confirm option names with the installed Sleuth Kit version. Illustrative body-file fields include a digest, a name, identifiers, a size, and several time values; real values depend on the evidence.

### Importing into a review platform

An export from [[Plaso]] is imported into a sketch in [[Timesketch]] through the documented importer or application programming interface. Record the input file digest and the resulting sketch identifier.

```bash
sha256sum /case/output/timeline/ws01.jsonl > /case/output/timeline/ws01-jsonl.sha256
```

The command hashes the exact file that will be imported. After import, verify that the event count in the sketch matches the line count of the export. An unexplained difference means an import problem that must be resolved before analysis.

### Normalising timestamps with Python

When two exports use different timestamp representations, a small standard-library script can add a common field without changing the source files. The objective is to produce a new JSONL file with a UTC field and a source label. Dependencies are Python 3.11 or later and the standard library only. Validation status: NOT_TESTED.

```python
import json
from datetime import datetime, timezone

SOURCE = "ws01-plaso"
IN_PATH = "/case/output/timeline/ws01.jsonl"
OUT_PATH = "/case/output/timeline/ws01-normalised.jsonl"

with open(IN_PATH, "r", encoding="utf-8") as src, \
     open(OUT_PATH, "w", encoding="utf-8") as dst:
    for line in src:
        event = json.loads(line)
        raw = event.get("datetime")
        parsed = datetime.fromisoformat(raw) if raw else None
        if parsed is not None and parsed.tzinfo is None:
            parsed = parsed.replace(tzinfo=timezone.utc)
        event["utc_normalised"] = parsed.isoformat() if parsed else None
        event["source_label"] = SOURCE
        dst.write(json.dumps(event, sort_keys=True) + "\n")
```

The script reads one event per line, parses the `datetime` field, attaches UTC when no zone is present, writes a new field, and labels the source. It never modifies the input. The assumption that a zone-less value is UTC must be recorded in the case notes; a different assumption changes the result. Only the `utc_normalised` and `source_label` fields are added, so the original fields remain available for checking. Expected output is a new JSONL file with the same number of lines. Error handling is minimal; in casework, add validation and log malformed lines rather than skipping them silently. See [[Timezones]].

### Illustrative output fields

```text
datetime,timestamp_desc,source,parser,message
```

This line is an illustrative header, not captured output. Real field names depend on the output module and version. Do not present invented rows as evidence.

### Common errors and troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| Parser not available | Unsupported file system or missing dependency | Check parser list and installation guide |
| Events show wrong times | Timezone not applied or source clock wrong | Record assumption and verify clock evidence |
| Empty timeline | Wrong input path or no supported artefacts | Check image and parser logs |
| Import rejects the file | Missing timestamp field or wrong format | Check importer guide and field mapping |
| Export differs from storage count | Output module filtering or parse error | Read parser logs and re-export |
| Review platform unavailable | Service or resource problem | Use the archived export until service returns |

### Validation procedure

Compare the event count in the storage file with the row count of each export. Sample five events and verify each against the source artefact with a dedicated tool, such as [[EvtxECmd]] for event logs or [[ExifTool]] for metadata. Record the tool versions, parser list, timezone setting, command lines, and file digests. Archive both the storage file and at least one durable export. See [[Tool-Output-Evaluation-Lab]].

---

## 5. Advanced techniques

### Automation

A repeatable pipeline parses once, exports twice, and hashes every output. The script below writes all results into a case output directory.

```bash
#!/usr/bin/env bash
set -euo pipefail
IMG=/case/evidence/ws01.img
OUT=/case/output/timeline
log2timeline.py --storage-file "$OUT/ws01.plaso" --zone UTC "$IMG" > "$OUT/l2t.log" 2>&1
psort.py -o csv "$OUT/ws01.plaso" > "$OUT/ws01.csv"
psort.py -o jsonl "$OUT/ws01.plaso" > "$OUT/ws01.jsonl"
sha256sum "$IMG" "$OUT/ws01.plaso" "$OUT/ws01.csv" "$OUT/ws01.jsonl" > "$OUT/hashes.txt"
```

The script preserves one parse and two exports, then hashes the image and outputs together. The manifest records which versions of the files belong to the run. Validation status: NOT_TESTED. Add the tool version and parser list to the case record separately.

### Large-scale processing

For many hosts, parse each image into its own storage file and keep parser logs per host. Merge exports in [[Timesketch]] with a source field that names the host. Do not merge storage files unless the installed version explicitly supports it. Large sketches need adequate index storage. Export regularly; an index rebuild is not a substitute for an archived export. See [[Evidence-Prioritization]] for the decision about which sources to collect first.

### Detection-driven triage

A super timeline answers broad questions but produces noise. Detection tools such as [[Hayabusa]] and [[Chainsaw]] can highlight a small set of records that deserve timeline context. Import those detections as a separate source, then use time filters to find nearby filesystem and network events. Keep the rule set version in the case record, because a rule change alters labels on re-run.

### Cross-source correlation

Combine filesystem events from [[Plaso]], process events from [[Volatility-3]], and connection records from [[Zeek]] or [[TShark]]. Agreement across independent sources strengthens a finding. A single dramatic artefact does not. Use [[Event-Correlation]] for the method and [[Endpoint-Network-Correlation-Lab]] for a guided exercise. Always normalise time before comparing sources.

### Encrypted and cloud evidence

Timeline tools parse artefacts inside decrypted volumes but do not break encryption. Handle keys and decryption through documented procedures before parsing. Cloud evidence often arrives as provider exports rather than images. Use targeted parsers, and record the export method and provider. Metadata in a cloud export may reflect the export process rather than the original event. See [[Cloud-Audit-Logs]] and [[Cloud-Evidence-Collection]].

### Anti-forensic indicators

Gaps in coverage can indicate anti-forensic activity, but they can also result from parser gaps, log rotation, or collection limits. Before calling a gap suspicious, confirm that the relevant parser ran, that the source file was present, and that retention covered the period. Combine timeline review with [[Log-Tampering-Indicators]] and [[Missing-Log-Analysis]]. State uncertainty explicitly.

### Tool selection rule

Choose the smallest tool chain that answers the question. A narrow filesystem question may need only [[The-Sleuth-Kit]] and `mactime`. A cross-host incident may need [[Plaso]], [[Timesketch]], and several detection tools. Every added tool adds a conversion step and another place for time semantics to change. Record each step so that a reviewer can follow the path from artefact to finding. See [[Tool-Limitations-Lab]].

## Related notes

- [[Plaso]] — parser framework, storage file, and export commands in depth.
- [[Timesketch]] — collaborative review, labels, and stories in depth.
- [[Hayabusa]], [[Chainsaw]], [[EvtxECmd]], [[Event-Log-Explorer]] — log detection and parsing sources.
- [[KAPE]] — artefact collection before timeline work.
- [[Timeline-Reconstruction]], [[Event-Correlation]], [[Incident-Reconstruction]] — reasoning method.
- [[Timezones]], [[Clock-Synchronization]], [[File-Timestamps]] — time semantics.

## References

- [Plaso Documentation](https://plaso.readthedocs.io/) — log2timeline Team. Accessed 2026-11-27.
- [Plaso GitHub Repository](https://github.com/log2timeline/plaso) — log2timeline Team. Accessed 2026-11-27.
- [Timesketch Documentation](https://timesketch.org/) — Timesketch Project. Accessed 2026-11-27.
- [Timesketch Command Line Client Guide](https://timesketch.org/guides/user/cli-client/) — Timesketch Project. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and contributors. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006, historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) — Digital Forensics Research Workshop. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
