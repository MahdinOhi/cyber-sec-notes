---
title: Plaso
aliases:
  - Plaso Super Timeline
  - log2timeline Plaso
tags:
  - digital-forensics
  - log-analysis
  - tool
  - timeline
  - super-timeline
type: tool
category: log-analysis
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Plaso

> [!info]+ Key idea
>
> Plaso is a Python framework that parses many evidence sources into one super timeline. In forensics it converts filesystem metadata, logs, registry data, and browser artefacts into normalised events stored in a plaso file for later sorting and filtering.

## 1. Fundamentals

### Definition and purpose

Plaso is a forensic timeline framework, not a single command. The name comes from Icelandic and is often rendered as "Plaso Langar Að Safna Öllu", meaning roughly "Plaso wants to collect everything". The project is maintained by the log2timeline team and is released as open source.

The core purpose is to collect timestamped events from many sources into one place. A disk image contains filesystem timestamps, registry last-write times, browser history, event logs, and application databases. Each source has its own format and time semantics. Plaso uses parsers to read them and produces events with common fields such as timestamp, timestamp description, source, source type, and parser name.

Plaso supports two styles of timeline. A super timeline includes all timestamped events from an image. A targeted timeline includes selected parsers or selected artefacts. Targeted timelines are faster and easier to read when the question is narrow.

### Why the tool exists

An investigation rarely depends on one artefact. A process creation event in a Windows log must be read beside the executable's filesystem metadata, a registry key, and a network connection. Without a common timeline, an analyst compares spreadsheets by hand and risks time errors. Plaso solves the formatting problem: every event becomes a row with the same core columns.

The framework design also matters. New parsers can be added without changing the storage format or the output tools. One-off scripts can reuse the same storage layer. That extensibility is why Plaso appears in both GUI front ends and automated pipelines.

### Terminology defined at first use

- Parser: a Plaso component that reads one artefact type and emits events.
- Parser plugin: a parser that handles a specific file within a broader format.
- Event: one timestamped observation emitted by a parser.
- plaso storage file: the intermediate container that holds parsed events and metadata. Sometimes called a Plaso storage container.
- `log2timeline.py`: the command that creates a plaso file from evidence.
- `psort.py`: the command that reads, filters, and exports a plaso file.
- `pinfo.py`: the command that shows metadata about a plaso file.
- Super timeline: a timeline that combines all supported timestamped sources.
- Working copy: a verified duplicate of the evidence. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

### Supported operating systems and evidence formats

Plaso is written in Python and is distributed as a packaged release for Windows, macOS, and Linux. Installation details vary by platform, so the official installation guide should be followed for the chosen version.

| Evidence category | Examples | Parser family |
|---|---|---|
| Filesystem metadata | NTFS, ext4, HFS+, APFS, FAT | Filesystem parsers using The Sleuth Kit or native libraries |
| Windows event logs | EVTX files | Event log parsers |
| Windows registry | NTUSER.DAT, SYSTEM, SOFTWARE, SAM | Registry parsers |
| Browser artefacts | Chrome, Firefox, Edge history and cache | Browser parsers |
| Application artefacts | LNK files, prefetch, jump lists, office documents | Application parsers |
| Email and chat | Mailboxes and message stores | Mail parsers |
| Android and iOS artefacts | SQLite databases and plists | Mobile parsers (coverage varies) |
| Body files | A text list of files to parse | `body` parser |

Plaso accepts a disk image, a mounted volume path, or a directory of files. For casework, use a verified working copy or an image rather than a live system.

### A simple example

An analyst has a raw image of a workstation. They run `log2timeline.py` with a specific parser list and write a plaso file into an output directory. They inspect it with `pinfo.py`, then use `psort.py` to export CSV. They filter the CSV to events around the suspected incident window and compare them with [[Hayabusa]] alerts.

## 2. Technical internals

### Architecture and components

Plaso separates acquisition of events from presentation of events. The diagram shows the two-stage design.

```mermaid
flowchart TD
  A["Verified evidence image or directory"] --> B["log2timeline.py"]
  B --> C["Parser selection"]
  C --> D["Individual parser plugins"]
  D --> E["Event objects with timestamps"]
  E --> F["plaso storage file"]
  F --> G["pinfo.py metadata view"]
  F --> H["psort.py filtering and sorting"]
  H --> I["CSV JSON JSONL or timeline output"]
  I --> J["Analytical output directory"]
```

`log2timeline.py` reads evidence and writes the storage file. `pinfo.py` reports what the file contains. `psort.py` reads the storage file and produces output in the requested format. The separation matters: parsing an image can take hours, while re-exporting from the storage file is fast. An analyst can produce several filtered views from one parse.

### Event model and time semantics

Each event has a timestamp, a description of what the timestamp means, a parser name, and source information. The timestamp description is essential. File timestamps include modification, access, creation, and metadata change times. Windows registry keys have last-write times. A log record has a creation time. These timestamps do not all mean "when a person acted". See [[File-Timestamps]] for the underlying semantics.

Plaso normalises timestamps into a common form, usually UTC epoch microseconds internally. Output can be formatted for display. Normalisation does not correct a wrong source clock. Clock drift and manual changes remain the analyst's responsibility. See [[Clock-Synchronization]].

### Installation and dependencies

The recommended route is a packaged release from the project's releases page, following the official installation guide. Building from source needs Python, build tools, and a set of Python dependencies. Several native libraries support filesystem and image access. Because dependencies change between versions, use a virtual environment or the packaged release rather than a hand-built environment.

Plaso depends on The Sleuth Kit for some filesystem access. The Sleuth Kit is documented in [[The-Sleuth-Kit]]. This dependency explains why filesystem parsing quality depends on support for the file system in the image.

### Interface

Plaso is command-line oriented. Graphical front ends exist, but the core workflow is three commands.

| Command | Purpose | Key arguments |
|---|---|---|
| `log2timeline.py` | Parse evidence into a plaso file | `--storage-file`, `--parser`, `--parsers`, `--zone`, output path |
| `pinfo.py` | Show storage file metadata | storage file path |
| `psort.py` | Filter and export events | `-o`, `--output`, `-w` or `--timeframe`, `--placeholders` |
| `image_export.py` | Export files from an image | image path, output path, filters |

Options change between releases. Check `log2timeline.py --help` and `psort.py --help` for the installed version before writing a case procedure.

### Important options

| Option | Meaning | Forensic relevance |
|---|---|---|
| `--storage-file` | Path to the plaso file | Keep in an output directory |
| `--parser` / `--parsers` | Select parsers | A targeted timeline; record the list |
| `--zone` | Timezone for timestamps without zone information | Must be recorded; wrong zone shifts events |
| `-o, --output` | Output module for `psort.py` | `csv`, `json`, `jsonl`, `timeline`, and others |
| `-w, --timeframe` | Time slice around a date | Focuses on an incident window |
| `--slice` | Size-based slicing for large output | Controls file size |

### Evidence integrity behaviour

Plaso reads evidence. It writes plaso files and exports to separate output paths. Use write blocking or a working copy for disk images. Record the image hash before parsing and after the run. A plaso file is derived evidence, not a replacement for the image. Its hash proves only that the derived file has not changed since it was created.

## 3. Forensic analysis

### Observable evidence

A Plaso event row shows a timestamp, a description, an event type, a source file path, and parser-specific fields. The description tells what the timestamp represents. The source path tells which artefact produced the event. Those two fields prevent a common error: treating every timestamp as a user action time.

Analysis begins by grouping events by source and description, then narrowing to the incident window. A cluster of filesystem changes near a log event is an observation about time proximity. It is not proof of causation.

### Artifact creation and storage location

Plaso reads artefacts created by the operating system and applications. It does not create them. Its own artefacts are the storage file and the exported timelines. These live in the analytical output area. Keep them separate from original evidence, forensic images, working copies, and derived evidence, as described in [[Original-vs-Forensic-Image-vs-Working-Copy]].

### Supported and unsupported conclusions

Supported conclusions include which events a chosen parser set found, their normalised timestamps, their source artefacts, and their relative order. A super timeline supports statements about co-occurrence within the evidence set.

Unsupported conclusions include certainty about clock accuracy, user identity, and intent. Timestamps can be forged by applications and by users with sufficient rights. Filesystem timestamps can change through normal operations such as antivirus scans. See [[Anti-Forensic-Concepts]].

### Reliability and limitations

- Coverage depends on parser availability for the file system and application.
- Missing time zone information requires an assumption; record the `--zone` value.
- A super timeline is large and noisy. Targeted timelines are often better.
- Parser errors are reported in logs; read them before reporting completeness.
- Deduplication is not automatic in every output module. Repeated events may be genuine.
- Output formats differ in fidelity. CSV is readable; JSON keeps more structure.

### Correlation

Plaso is the hub for cross-source correlation. Import its output into [[Timesketch]] together with [[Hayabusa]] detections, [[Wireshark]] packet metadata, and [[Volatility-3]] memory findings. Normalise time zones first. Use [[Timeline-Reconstruction]] and [[Incident-Reconstruction]] for the method. A correlation is a hypothesis about relationships, not a conclusion by itself.

### Alternative explanations

Several events near one time can result from a single installer, an antivirus scan, a backup job, or a user action. A file creation time can reflect copy operations rather than authorship. A registry last-write time can change during system maintenance. List these alternatives and identify the evidence that would separate them.

## 4. Practical implementation

### Preparing an authorised workspace

Use an authorised image or working directory. Create separate folders for evidence, output, and logs. Validation status: NOT_TESTED; commands checked against official documentation but not executed here.

```bash
mkdir -p /case/evidence /case/output/plaso /case/logs
sha256sum /case/evidence/workstation.img > /case/output/plaso/image-hash.txt
log2timeline.py --storage-file /case/output/plaso/case.plaso \
  /case/evidence/workstation.img > /case/logs/l2t.log 2>&1
```

The first line creates directories. The second records the image hash. The third parses the image into a storage file and captures console output. This is a super timeline run; it can take a long time on a large image. Expected console output includes parser selection, progress, and warnings. Do not guess counts.

### Inspecting the storage file

```bash
pinfo.py /case/output/plaso/case.plaso
```

This reports storage file metadata such as parsers used, event counts, and processing details. Read it before exporting. If a parser you expected is absent, the evidence was not parsed and must not be reported as examined.

### Exporting a focused timeline

```bash
psort.py -o json -w '2026-01-15 09:00:00,2026-01-15 10:00:00' \
  /case/output/plaso/case.plaso > /case/output/plaso/window.json
```

`-o json` selects JSON output. `-w` limits events to a time window around the stated range, according to the installed version's timeframe syntax. Check `--help` because options differ between releases. The result is a smaller file focused on the incident period. Keep the full storage file for later questions.

### Targeted parsing with a body file

```bash
cat > /case/output/plaso/body.txt <<'EOF'
/tmp/workcopy/evidence.txt
/tmp/workcopy/evidence.db
EOF
log2timeline.py --storage-file /case/output/plaso/targeted.plaso \
  --parser body /case/output/plaso/body.txt
```

A body file lists specific paths. `--parser body` limits the run to those files. This is useful when the question is narrow and time is limited. Record the body file in the case notes because it defines the scope.

### Interpreting output

Illustrative JSON fields, not captured output:

```json
{"timestamp": "...", "timestamp_desc": "...", "source": "...", "parser": "..."}
```

The `timestamp_desc` field is the most important. It tells what the time means. An event described as "Last Written" supports a statement about metadata change, not about when a user typed content.

### Common errors and troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| Parser not available | Unsupported file system or missing dependency | Check the installation guide and parser list |
| Timezone warnings | Missing zone information | Set `--zone` and record the assumption |
| Very large storage file | Super timeline on a big image | Use targeted parsers or a body file |
| Export fails | Wrong output module name | Check `psort.py --help` for the installed version |
| Empty timeline | Wrong input path or no supported artefacts | Verify the image and read parser logs |

### Validation procedure

Compare the event count in `pinfo.py` with the exported row count for the full output. Sample five events and verify each against the source artefact with a dedicated tool, such as [[ExifTool]] for metadata or [[EvtxECmd]] for event logs. Archive the image hash, storage file hash, parser list, timezone setting, and command lines.

## 5. Advanced techniques

### Automation

```bash
#!/usr/bin/env bash
set -euo pipefail
IMG=/case/evidence/workstation.img
OUT=/case/output/plaso
log2timeline.py --storage-file "$OUT/case.plaso" "$IMG" > "$OUT/l2t.log" 2>&1
pinfo.py "$OUT/case.plaso" > "$OUT/pinfo.txt"
psort.py -o jsonl "$OUT/case.plaso" > "$OUT/all.jsonl"
sha256sum "$IMG" "$OUT/case.plaso" "$OUT/all.jsonl" > "$OUT/hashes.txt"
```

The script parses once, records metadata, exports JSONL, and hashes all key files. It never writes into the evidence directory. Validation status: NOT_TESTED.

### Large-scale processing

For many images, parse each into its own plaso file, then merge exports in [[Timesketch]] with a per-host source field. Do not merge storage files unless the version's tooling explicitly supports it. Keep parser logs per host so that coverage differences are visible.

### Cross-source correlation

Combine Plaso filesystem events with memory process data from [[Volatility-3]] and log detections from [[Hayabusa]]. Use the common timestamp field and a source label. Look for agreement across independent sources, not a single dramatic artefact. See [[Event-Correlation]].

### Encrypted and cloud evidence

Plaso can parse artefacts inside decrypted volumes, but it does not break encryption. BitLocker, LUKS, and APFS encryption must be handled before parsing with the appropriate keys and documented procedures. Cloud artefacts often arrive as exports rather than images; use targeted parsers and record the export method and provider.

### Anti-forensic indicators

Gaps in timeline coverage can result from anti-forensic activity, but also from parser gaps. Before calling a gap suspicious, confirm that the relevant parser ran and that the source file was present. Combine with [[Log-Tampering-Indicators]] and [[Missing-Log-Analysis]].

## Related notes

- [[Timesketch]] —collaborative timeline analysis of Plaso output.
- [[Hayabusa]] —Windows event log alerts to correlate with filesystem events.
- [[EvtxECmd]] —source-level verification of event log rows.
- [[The-Sleuth-Kit]] —filesystem access used by Plaso.
- [[ExifTool]] —metadata verification for selected files.
- [[File-Timestamps]], [[Timeline-Reconstruction]], [[Event-Correlation]].

### Worked example: a targeted timeline for one host

A super timeline is often too broad for the first question. This example uses a targeted approach. The investigative question is: which artefacts on one acquired workstation changed within a ten-minute window around a reported alert? The evidence is a verified raw image. The output is a small timeline that can be reviewed in [[Timesketch]] or a spreadsheet.

The analyst begins by confirming the image hash and the `--zone` setting. If the host timezone is unknown, the correct action is to record that uncertainty and run with an explicit assumption, not to accept a default silently. Plaso normalises timestamps internally, but it cannot repair a wrong source clock. The command below creates a storage file and sends console output to a log. Validation status: NOT_TESTED; check the installed version's help before use.

```bash
log2timeline.py --storage-file /case/output/plaso/ws01.plaso   --zone Europe/London /case/evidence/ws01.img > /case/logs/plaso-ws01.log 2>&1
pinfo.py /case/output/plaso/ws01.plaso > /case/output/plaso/ws01-info.txt
psort.py -o jsonl /case/output/plaso/ws01.plaso > /case/output/plaso/ws01.jsonl
```

The first command parses the image. The second records what parsers ran and how many events were produced. The third exports all events in JSONL. The analyst then filters to the incident window with a downstream tool or a version-appropriate `psort.py` timeframe option. Keeping the full export means a later question can be answered without reparsing the image.

The review table should include the timestamp, the timestamp description, the parser name, and the source path. The description is the critical field. A file modification time and a registry last-write time both appear as timestamps, but they describe different system events. Reporting them as interchangeable is a common error. A cluster of events close in time supports temporal proximity, not causation.

| Review question | Plaso field to inspect | Required caution |
|---|---|---|
| What happened near the alert time? | Normalised timestamp | Confirm source clock and zone |
| What does the time mean? | Timestamp description | Never assume user action |
| Which artefact produced the row? | Source path and parser | Verify parser ran successfully |
| Is the row unique? | Source plus event data | Repeated events may be genuine |
| Can it be attributed to a person? | Not available from Plaso alone | Add account and host evidence |

The analyst writes three statements. The observation is that filesystem and registry events appear within the window. The interpretation is that activity occurred on the host in that period. The assumption is that the activity relates to the reported alert. The third statement needs corroboration from [[Hayabusa]] events or network evidence before it can be promoted. See [[Incident-Reconstruction]] for the correlation method.

## References

- [Plaso GitHub Repository](https://github.com/log2timeline/plaso) — log2timeline Team. Accessed 2026-11-27.
- [Plaso Documentation](https://plaso.readthedocs.io/) — log2timeline Team. Accessed 2026-11-27.
- [Plaso Installation Guide](https://plaso.readthedocs.io/en/latest/sources/user/Users-Guide.html) — log2timeline Team. Accessed 2026-11-27.
- [Timesketch Documentation](https://timesketch.org/) — Timesketch Project. Accessed 2026-11-27.
- [The Sleuth Kit](https://www.sleuthkit.org/) — Brian Carrier and contributors. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006, historical guidance. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) — Digital Forensics Research Workshop. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
