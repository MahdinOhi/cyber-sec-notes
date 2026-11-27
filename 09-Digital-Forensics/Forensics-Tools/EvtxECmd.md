---
title: EvtxECmd
aliases:
  - EvtxECmd Event Log Parser
  - Zimmerman EVTX Parser
tags:
  - digital-forensics
  - log-analysis
  - tool
  - windows-event-logs
type: tool
category: log-analysis
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# EvtxECmd

> [!info]+ Key idea
>
> EvtxECmd is a Windows event log parser that converts EVTX records into CSV, JSON, or XML using event maps. In forensics it provides a complete, field-level view of a working copy, including record recovery, that can be verified against the original log.

## 1. Fundamentals

### Definition and purpose

EvtxECmd is a command-line tool by Eric Zimmerman that parses Windows event log files and exports them into a standard layout. It is released under the MIT licence. The tool is part of a wider set of forensic utilities that includes registry and database parsers.

The purpose is detailed extraction rather than detection. Where [[Hayabusa]] and [[Chainsaw]] apply rules to find suspicious events, EvtxECmd converts every selected event into rows with named columns. Those columns include record numbers, timestamps, event IDs, providers, channels, computer names, and mapped payload fields. An analyst uses the output to read exactly what an event contains.

The tool supports logs collected with Windows Event Forwarding. It can process logs in use when run with administrative rights and can read Volume Shadow Copies on Windows. Output formats are CSV, JSON, and XML. Current documentation lists version 2026.11.0 and a .NET 10 build as recommended.

### Why the tool exists

EVTX is a binary format based on BinXml. Reading it by hand is impractical. Windows Event Viewer shows a rendered message but is slow for bulk exports and does not provide a consistent set of columns across event types. EvtxECmd fills that gap with one layout for all events.

The tool also uses event maps. A map is a YAML file named for a channel, provider, and event ID. It uses XPath expressions to pull values out of an event and place them into common columns such as `UserName`, `RemoteHost`, and `ExecutableInfo`. The `MapDescription` column states what the event means. Maps make different event types comparable in one table.

### Terminology defined at first use

- EVTX: the binary file format used by the Windows Event Log service. See [[Windows-Event-Logs]].
- BinXml: the binary XML representation inside EVTX records, specified in MS-EVEN6.
- Map: a YAML file that extracts named values from an event using XPath.
- Chunk: a fixed-size container inside an EVTX file that holds records.
- Slack: unused space inside a chunk after a record was removed or shortened.
- Record ID: the `EventRecordId`, a per-log identifier assigned by the Event Log service.
- VSS: Volume Shadow Copy Service, a Windows snapshot mechanism.
- Working copy: a verified duplicate of the evidence. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

### Supported operating systems and evidence formats

The .NET Framework 4.7.2 build runs on Windows only. The .NET 10 build runs on Windows and on any other system with the .NET 10 runtime. Features that depend on Windows internals, namely `--vss` and reading logs in use, remain Windows-only.

| Evidence type | Support | Notes |
|---|---|---|
| Single EVTX file | `-f <file>` | Required for one log |
| Directory of EVTX files | `-d <dir>` | Processed recursively |
| Forwarded events | Native | Maps preserve source computer information in `RenderingInfo` |
| Logs currently in use | Windows, elevated | Read raw; skipped if not readable |
| Volume Shadow Copies | `--vss` | Windows only; dedupe with `--dedupe` |
| Non-EVTX files | Reported and skipped | Exit code remains 0 if other logs parse |

### A simple example

An analyst has a `Security.evtx` file in a working directory. They run EvtxECmd with `-f` and write CSV to an output folder. They then open the CSV and filter on event ID 4624 to review successful logons. For each interesting row they compare `EventRecordId` with the original event in Event Viewer. The original log is never opened for writing.

## 2. Technical internals

### Architecture and components

The parser reads EVTX chunks, converts BinXml records into events, applies maps, and writes output. The diagram shows that flow.

```mermaid
flowchart TD
  A["EVTX file in working copy"] --> B["Chunk and record reader"]
  B --> C["BinXml to XML converter"]
  C --> D["Event object"]
  D --> E["Map loader from Maps folder"]
  E --> F["Mapped columns"]
  D --> G["RenderingInfo extraction"]
  F --> H["CSV JSON or XML writer"]
  G --> H
  H --> I["Output directory"]
  B --> J["Error and recovery report"]
```

The chunk reader locates records, including damaged chunks that it reports and skips. The converter turns BinXml into XML. The map loader reads YAML maps and applies XPath expressions. `RenderingInfo` carries the message and the level, task, opcode, and keyword names forwarded from the source computer. The writer emits the chosen format. Errors and dropped records go to the console and, with `--co`, to a saved console log.

### Record recovery and deduplication

Current versions support `--rr` to recover records left in chunk slack and in chunks emptied when a log was cleared. Recovered rows appear after live rows and carry a `Recovered` column with values `Slack`, `ClearedChunk`, or `AfterError`. Each recovered record is checked against the templates and names it uses. A record whose template was overwritten is not shown with wrong field names. Copies of live records are left out.

Recovery is useful but lower confidence. A recovered record may be incomplete, and its position in the timeline may not reflect its original order. Treat it as a lead and state the recovery status in any finding.

`--dedupe` compares files and Volume Shadow Copies by SHA-1, keeping the first copy found. This reduces repeated rows but can hide the fact that the same log existed at several points in time. Decide deliberately whether repetition is evidence.

### Installation and dependencies

Download the ZIP from the official download site or use `Get-ZimmermanTools`, which fetches and updates the full tool set. The .NET 10 build needs the .NET 10 runtime. The .NET Framework build needs .NET Framework 4.7.2 or later on Windows. Maps are supplied in a `Maps` folder next to the executable.

Maps can be updated with `--sync`, which downloads the latest map files from the project repository. A map update can change descriptions and extracted columns. Record whether `--sync` was used and the date of the map folder before a case run.

### Interface

EvtxECmd has no graphical interface. It is driven entirely by command-line options and writes console diagnostics.

| Option | Meaning | Forensic relevance |
|---|---|---|
| `-f <f>` | File to process | Single evidence file |
| `-d <d>` | Directory to process recursively | Bulk collection |
| `--csv <dir>` / `--csvf <name>` | CSV directory and file name | Primary tabular output |
| `--json <dir>` / `--jsonf <name>` | JSON output | Structured output; `--fj` exports all data |
| `--xml <dir>` / `--xmlf <name>` | XML output | Preserves event structure |
| `--inc` / `--exc` | Include or exclude event IDs | Scopes the parse; record filters |
| `--sd` / `--ed` | Start and end date in UTC | Time window |
| `--dt` | Custom date and time format | Controls displayed timestamps |
| `--maps <dir>` | Map folder path | Locks the map set |
| `--sync` | Update maps from the repository | Changes interpretation; record use |
| `--vss` | Process Volume Shadow Copies | Windows only |
| `--dedupe` | Deduplicate by SHA-1 | Affects repetition evidence |
| `--rr` | Recover records from slack and cleared chunks | Lower-confidence rows |
| `--tdt` | Time discrepancy detection window in seconds | Default is 1 |
| `--met` | Show event ID metrics | On by default |
| `--co` | Save console messages to a log | On by default; use `--co false` to disable |
| `--debug` / `--trace` | Diagnostic detail | Troubleshooting only |

Short options use one dash; long options use two. Exit code 0 means success even when some logs were damaged or skipped. Exit code 1 means the tool failed. Always read the console output rather than relying only on the exit code.

### Evidence integrity behaviour

EvtxECmd opens input files for reading. It writes output to the directories given by `--csv`, `--json`, or `--xml`. Choose output paths outside the evidence tree. When reading logs in use, the tool reads raw data with administrative rights; the operating system may write new records during the run. A working copy avoids that change.

A hash of the input log confirms that the working copy has not changed. It does not confirm that the log was complete when acquired. Completeness depends on the collection method and on whether the log was cleared before acquisition.

## 3. Forensic analysis

### Observable evidence

Each CSV row is one event. Observations include `RecordNumber`, `EventRecordId`, `TimeCreated`, `EventId`, `Level`, `Provider`, `Channel`, `ProcessId`, `ThreadId`, `Computer`, `ChunkNumber`, `UserId`, `MapDescription`, `UserName`, `RemoteHost`, `PayloadData1` through `PayloadData6`, `ExecutableInfo`, `HiddenRecord`, `SourceFile`, `Keywords`, `ExtraDataOffset`, `Payload`, and `RenderingInfo`.

The `HiddenRecord` column can indicate a record hidden in the slack of another record. The `Recovered` column appears only with `--rr`. Both are observations about file structure. They are not proof of intent.

### Artifact creation and storage location

Windows providers publish events to the Event Log service, which writes records into EVTX files under `%SystemRoot%\System32\winevt\Logs` and provider-specific subdirectories. EvtxECmd does not create event records. It creates derived CSV, JSON, or XML output.

A map is not evidence from the system. It is an interpretive aid maintained by the tool project. If a map description seems to explain an event, verify the interpretation against Microsoft's event documentation before relying on it.

### Supported and unsupported conclusions

Supported conclusions include the set of records present in a supplied file, their `EventRecordId` values, their timestamps as recorded, and the field values extracted by the loaded maps. With `--rr`, the conclusion can include that a record was found in slack or a cleared chunk.

Unsupported conclusions include who created an event, whether a timestamp is accurate, and whether a hidden record was deliberately concealed. A hidden record can result from normal record resizing. A timestamp can be wrong because the system clock was wrong. See [[Clock-Synchronization]].

### Reliability and limitations

- Records in damaged chunks are skipped and reported. The remaining log is still read.
- A file that is not an event log is reported and skipped.
- `--inc`, `--exc`, `--sd`, and `--ed` drop events. Record every filter.
- Maps may not exist for unusual providers or custom event IDs.
- `RenderingInfo` is present for forwarded events and may not appear in local logs.
- Recovered records can have uncertain ordering and incomplete templates.
- CSV display timestamps use `--dt`; JSON timestamps use ISO 8601 UTC with a trailing `Z`.

### Correlation

Use EvtxECmd to prepare a clean, complete event table. Feed selected events into [[Plaso]] timelines, compare with [[Hayabusa]] detections, and verify with [[Event-Log-Explorer]] for a visual check. Correlate logon events with network evidence from [[Zeek]] and process events from [[Sysmon-Tool]]. Normalise all timestamps to UTC. See [[Timeline-Reconstruction-Logs]].

### Alternative explanations

A missing `EventRecordId` range can mean log rotation, a cleared log, a damaged file, or incomplete collection. A record in slack can mean normal deletion after record resizing or deliberate concealment. A forwarded event with an unexpected computer name can mean a collector configuration issue. State the alternatives and identify the evidence needed to distinguish them.

## 4. Practical implementation

### Preparing an authorised workspace

Create the output folder before the run. Work on a verified copy. Validation status: NOT_TESTED; commands checked against official documentation but not executed here.

```powershell
New-Item -ItemType Directory -Force -Path C:\case\output\evtx
Get-FileHash -Algorithm SHA256 C:\case\working\Security.evtx | Format-List
EvtxECmd.exe -f "C:\case\working\Security.evtx" --csv "C:\case\output\evtx" --csvf security.csv
```

The first line creates the output directory. The second records the input hash. The third parses one log and writes a named CSV file. Expected console output lists the log details, records included, events dropped by filters, unreadable record numbers, and an event ID count table. Exact values depend on the dataset.

### Parsing a directory with recovery

```powershell
EvtxECmd.exe -d "C:\case\working" --csv "C:\case\output\evtx" --rr --co
```

`-d` processes all EVTX files in the working directory. `--rr` adds recovered records after live records. `--co` saves console messages. The CSV gains a `Recovered` column. Sort and review recovered rows separately; do not mix them into a count of live events.

### Filtering to logon events

```powershell
EvtxECmd.exe -f "C:\case\working\Security.evtx" --inc 4624,4625,4634 \
  --csv "C:\case\output\evtx" --csvf logons.csv --maps "C:\tools\EvtxECmd\Maps"
```

`--inc` limits processing to the listed event IDs. The comma-separated list accepts ranges such as `5500-5600`. `--maps` fixes the map folder. This produces a small CSV focused on logon and logoff activity. Record the filter in the case notes, because the output is intentionally incomplete.

### Interpreting output

Illustrative CSV header fields, not captured output:

```text
RecordNumber,EventRecordId,TimeCreated,EventId,Provider,Channel,Computer,MapDescription,UserName,RemoteHost,ExecutableInfo,Payload,SourceFile
```

`RecordNumber` is the parser's position; `EventRecordId` is the identifier assigned by Windows. Use `EventRecordId` when comparing with other tools. `TimeCreated` follows the chosen display format. `Payload` holds EventData or UserData as JSON and is the most faithful view of the raw event.

### Common errors and troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| Exit code 0 but missing records | Damaged chunks or filter options | Read console diagnostics and review filter list |
| "not an event log" message | Wrong file type | Verify the file signature and source path |
| Maps not applied | Missing or wrong `--maps` folder | Point to the supplied `Maps` directory |
| In-use log skipped | Insufficient rights on Windows | Use an acquired working copy instead |
| `--vss` produces nothing | No snapshots or non-Windows runtime | Confirm snapshot availability and platform |
| Recovered rows look mislabelled | Template overwritten | Exclude from firm conclusions; note the limitation |

### Validation procedure

Pick five rows from the CSV. Open the source EVTX in [[Event-Log-Explorer]] or Event Viewer and confirm `EventRecordId`, timestamp, event ID, and key field values. Check that the count of filtered events matches the console metric. Archive the input hash, output hash, tool version, map folder date, and console log.

## 5. Advanced techniques

### Scripting a repeatable parse

```powershell
$evtxDir = "C:\case\working"
$outDir = "C:\case\output\evtx"
$stamp = Get-Date -Format "yyyyMMdd-HHmmss"
EvtxECmd.exe -d $evtxDir --csv $outDir --csvf "all-$stamp.csv" --rr --co 2>&1 |
  Tee-Object -FilePath "$outDir\console-$stamp.txt"
Get-FileHash -Algorithm SHA256 "$outDir\all-$stamp.csv"
```

The script timestamps outputs, keeps the console log, and hashes the result. It reads only the working directory and writes only to the output directory. Validation status: NOT_TESTED.

### Large collections

For thousands of logs, use `-d` over a collected tree and write JSONL for ingestion into [[Timesketch]] or the Elastic Stack. Note that JSON output from EvtxECmd is one object per line. Use `--fj` only when full event data is needed; it increases file size substantially.

### Forwarded events

Windows Event Forwarding collects events from many hosts into `ForwardedEvents.evtx`. EvtxECmd preserves the source computer name and the `RenderingInfo` column for these events. Validate a sample against the original host log before attributing an event to a computer. Forwarding can duplicate or delay records.

### Anti-forensic indicators

The `--rr` option recovers records left in slack or cleared chunks. `HiddenRecord` can mark records hidden inside another record's slack. These are structural anomalies. Combine them with event ID 1102 and 104 findings from [[Hayabusa]] and with [[Log-Tampering-Indicators]]. A clearing event may itself be cleared, so absence of 1102 is not proof of a clean log.

### Research and map development

Maps are YAML files named `Channel_Provider_EventID.map`. The project includes a guide and template. When an event type has no map, create one in a test folder rather than editing the shipped maps in place. Record the XPath expressions used and test against synthetic events. Never commit case data as a public map fixture.

## Related notes

- [[Hayabusa]] — Sigma rule timeline generation from EVTX files.
- [[Chainsaw]] —rule hunting and gap detection over event logs.
- [[Plaso]] —super timeline that can ingest parsed log data.
- [[Timesketch]] —collaborative review of parsed timelines.
- [[Event-Log-Explorer]] —graphical verification of individual records.
- [[Windows-Event-Logs]], [[Event-Records]], [[Log-Integrity]].

### Worked example: verifying a logon event

The following example shows how a field-level parser supports a specific question. The question is narrow: did the supplied Security log contain a successful interactive logon for a generated laboratory account, and what fields support that statement? The analyst works on a verified copy of the log and writes all output to a separate directory.

The first step is to define the filter. Event ID 4624 records a successful logon. The analyst runs EvtxECmd with `--inc 4624` and a fixed map folder, then records the command, the map folder hash, and the input file hash. Using `--inc` means the output is intentionally incomplete. The report must say that only 4624 events were examined. Without that statement, a reader could wrongly assume the whole log was reviewed.

The CSV contains several columns that matter for this question. `EventRecordId` identifies the record inside the log. `TimeCreated` shows when the Event Log service recorded the event. `UserName` and `RemoteHost` come from the map. `Payload` holds the EventData as JSON, including the logon type. `SourceFile` identifies which log supplied the row. The analyst reads the JSON payload to find the logon type rather than relying only on the map description. Logon type 2 indicates an interactive logon at the console; type 3 indicates a network logon. Treating all 4624 events as interactive logons is a common mistake.

A second step tests the timezone. The analyst exports the same event with `--json`, which writes ISO 8601 UTC timestamps ending in `Z`. They compare that value with the CSV display time. If the two differ by the guest timezone offset, the difference is explained by display formatting. If they differ by an unexpected amount, the analyst checks the guest clock settings and records the uncertainty. No conclusion about a person's action is drawn from the timestamp alone.

The final step is verification. The analyst opens the same record in [[Event-Log-Explorer]] using the `EventRecordId` as the search key. They confirm the event ID, username, and logon type. They record that three views agree on the raw fields. The interpretation is then written separately: the log contains a successful interactive logon event for the stated account at the recorded time. The assumption that a specific human performed the logon remains unsupported until host or account evidence is added.

| Column | What it proves | What it does not prove |
|---|---|---|
| `EventRecordId` | Which record in the log was read | That the log was complete |
| `TimeCreated` | The time recorded by the service | That the system clock was correct |
| `UserName` | The value stored in event data | Who physically used the account |
| `Payload` | The raw EventData values | That the mapped description is correct |
| `SourceFile` | Which file supplied the row | That the file was acquired correctly |

This example illustrates a general rule. A parser gives precise fields, but precision is not the same as meaning. Record the filter, the map, and the timezone, then separate observation from interpretation in the report.

## References

- [EvtxECmd Repository and Documentation](https://github.com/EricZimmerman/evtx) — Eric Zimmerman. Accessed 2026-11-27.
- [Eric Zimmerman Tools Downloads](https://ericzimmerman.github.io/) — Eric Zimmerman. Accessed 2026-11-27.
- [MS-EVEN6 Specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-even6/) — Microsoft. Accessed 2026-11-27.
- [Get-ZimmermanTools](https://download.ericzimmermanstools.com/Get-ZimmermanTools.zip) — Eric Zimmerman. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006, historical guidance. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [Timesketch Import from JSON or CSV](https://timesketch.org/guides/user/import-from-json-or-csv/) — Timesketch Project. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
