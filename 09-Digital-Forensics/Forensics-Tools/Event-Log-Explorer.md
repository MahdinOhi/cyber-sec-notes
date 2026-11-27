---
title: Event-Log-Explorer
aliases:
  - Event Log Explorer GUI
  - FSPro Event Log Explorer
tags:
  - digital-forensics
  - log-analysis
  - tool
  - windows-event-logs
  - gui
type: tool
category: log-analysis
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Event-Log-Explorer

> [!info]+ Key idea
>
> Event Log Explorer is a commercial Windows graphical viewer for EVTX files. In forensics it is used to inspect individual records, verify parsed output, and review event context on a working copy rather than on original evidence.

## 1. Fundamentals

### Definition and purpose

Event Log Explorer is a Windows application from FSPro Labs for viewing and analysing Windows event logs. It is a graphical tool, unlike the command-line parsers in this module. It opens EVTX (Windows Event Log binary format) files, displays records in a table, shows the full event properties, and supports filtering and searching.

The purpose is visual verification. A parser such as [[EvtxECmd]] produces thousands of rows quickly. An analyst often needs to see one event exactly as Windows presents it, including the rendered message and all event data. Event Log Explorer provides that view. It also helps an analyst understand the sequence of events around a finding.

The tool is commercial. Licence terms and current pricing must be checked before use, especially in organisational environments. This note does not assume a free licence.

### Why the tool exists

Command-line output is efficient but abstract. Field names may be mapped by a third-party tool, and a CSV row cannot show the full rendered message with all details. A graphical viewer closes that gap. It lets an analyst scroll through adjacent records, apply a filter, and inspect the raw XML where needed.

A forensic workflow benefits from two kinds of tools. Bulk tools reduce a large evidence set. Verification tools confirm specific observations. Event Log Explorer belongs to the second group. It complements [[Hayabusa]], [[Chainsaw]], and [[Plaso]] rather than replacing them.

### Terminology defined at first use

- EVTX: the binary file format used by Windows for event records. See [[Windows-Event-Logs]].
- Event record: one entry in an EVTX file with a timestamp, provider, event ID, and event data.
- Rendered message: the human-readable text produced from the event template and its values.
- Filter: a rule that displays only matching records without modifying the file.
- Bookmark: a saved reference to a record or filter for later review.
- Channel: the named log, such as `Security` or `Microsoft-Windows-Sysmon/Operational`.
- Working copy: a verified duplicate of evidence. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

### Supported operating systems and evidence formats

The application runs on Windows. It opens EVTX files from collected evidence. It can also access the local Windows Event Log when the analyst has permission, but for casework an acquired working copy is preferred.

| Evidence type | Support | Notes |
|---|---|---|
| EVTX file | Native | Primary forensic use |
| Local Windows logs | Native | Live view; changes as the system runs |
| Saved EVTX from another host | Native | Normalise timezone during interpretation |
| EVTX in Volume Shadow Copies | After extraction | Extract with an authorised tool first |
| CSV or JSON parser output | Not the primary role | Use a spreadsheet or [[Timesketch]] instead |

### A simple example

An analyst reviews a Hayabusa alert for a suspicious process creation event. They open the collected Sysmon EVTX file in Event Log Explorer, filter to the event ID and record ID from the alert, and read the full message and event data. They confirm the command line and parent image. They then scroll to neighbouring records to see what happened before and after. The finding records the event ID, record ID, source file, and hash of that file.

## 2. Technical internals

### Architecture and components

The application is a viewer over the EVTX format. The diagram shows the read path.

```mermaid
flowchart TD
  A["Collected EVTX working copy"] --> B["File reader"]
  B --> C["Event record parser"]
  C --> D["Template and message renderer"]
  D --> E["Record list view"]
  D --> F["Event properties view"]
  D --> G["Raw XML view"]
  E --> H["Filter and search controls"]
  H --> E
  F --> I["Analyst verification"]
  G --> I
```

The file reader opens an EVTX copy. The parser extracts records. The renderer uses event templates to produce messages. The record list, properties pane, and raw XML view are three views of the same record. Filters operate on the view and do not change the file. That non-destructive behaviour is important for evidence handling.

### Event rendering and templates

Windows event messages are generated from templates stored in the event metadata or in the provider's message resource. A viewer can render a message correctly only when the necessary provider information is available. When viewing a log collected from another machine, some messages may appear as event IDs with placeholder strings. This is a display limitation, not missing evidence. The raw event data remains present.

An analyst should prefer raw event data for firm conclusions. A rendered message is a convenience. [[EvtxECmd]] captures both raw data and map-based descriptions, which makes it a useful cross-check.

### Installation and dependencies

Download the application from the vendor site and follow the licence terms. Installation on Windows typically requires administrative rights. No separate runtime is normally needed. Keep the installer and licence record with the tool inventory.

Dependencies are minimal at run time. The main dependency for interpretation is access to the collected EVTX file and, ideally, a Windows environment with comparable event templates. If messages do not render, use the raw XML and a dedicated parser.

### Interface

The interface has three main areas.

| Area | Content | Forensic use |
|---|---|---|
| Record list | Timestamp, event ID, provider, level, computer | Scan and filter events |
| Event details | Rendered message and named event data fields | Read full event content |
| Raw XML | Underlying event XML | Verify exact values and structure |
| Filter and search panes | Criteria builders and keyword search | Narrow without modifying the file |
| Export functions | Save selected records or views | Create derived analytical output |

Menu names and exact features vary by version. Record the application version used for verification.

### Important options and controls

| Control | Purpose | Caution |
|---|---|---|
| Filter by event ID | Isolate a type such as 4624 or Sysmon 1 | A filter can hide context; review unfiltered neighbours |
| Filter by time range | Focus on an incident window | Check timezone and clock drift |
| Search text | Find a keyword in event content | A hit is a lead, not a conclusion |
| Bookmark | Mark a record of interest | Bookmarks are analyst annotations, not evidence |
| Export selected records | Preserve a view | Export is derived output; hash it |
| Open live log | View current system log | Live view changes; avoid for casework |

### Evidence integrity behaviour

Filtering and searching do not modify the EVTX file. Opening a live log does not modify older records but the log continues to change as new events arrive. Export functions create new files. Choose export paths outside the evidence directory.

Record the source EVTX hash before opening the file. Record the viewer version and the export path. A verification step leaves a small audit trail, which supports [[Forensic-Documentation]].

## 3. Forensic analysis

### Observable evidence

The viewer shows one event at a time. Observations include the timestamp, event ID, provider, channel, computer name, level, and event data fields. The raw XML view shows the exact values recorded by Windows.

Interpretation remains separate. Seeing a logon event with a given username is an observation. Saying that the user logged in interactively at a console requires checking the logon type and other fields. Event Log Explorer does not make that decision.

### Artifact creation and storage location

Event records are created by Windows providers and stored in EVTX files under `%SystemRoot%\System32\winevt\Logs`, including provider subdirectories. The viewer creates no system artefacts. It creates derived exports and, possibly, configuration files that store bookmarks or filters.

### Supported and unsupported conclusions

Supported conclusions include the exact content of a specific event, the presence of adjacent events, and the consistency between a parser's output and the source event. Visual verification supports or refutes a derived row.

Unsupported conclusions include completeness and accuracy of the entire log. A viewer shows what is in the file. It cannot show records that were cleared before acquisition or never collected.

### Reliability and limitations

- Rendering can fail for logs from another system with different providers.
- A graphical tool is slow for bulk analysis.
- Manual review is subject to analyst bias; use systematic filters.
- Live log viewing changes as the system writes events.
- Commercial licensing must be respected.
- The interface can truncate long fields in list view; use the details or XML view.

### Correlation

Use Event Log Explorer to verify events selected by [[Hayabusa]], [[Chainsaw]], or [[EvtxECmd]]. For broader context, place verified events into a timeline with [[Plaso]] and [[Timesketch]]. Compare with [[Sysmon-Tool]] configuration findings when interpreting Sysmon events. See [[Event-Correlation]].

### Alternative explanations

An event that appears out of order can result from time zone display settings, clock drift, or log merging. A message with placeholders can result from missing provider information. A missing event can result from filtering, rotation, or clearing. State these alternatives before concluding.

## 4. Practical implementation

### Preparing an authorised workspace

Copy the EVTX file into a working directory and hash it. Validation status: NOT_TESTED; the workflow describes documented tool behaviour but was not executed here.

```powershell
New-Item -ItemType Directory -Force -Path C:\case\output\viewer
Copy-Item "C:\case\working\Security.evtx" -Destination "C:\case\output\viewer\Security-copy.evtx"
Get-FileHash -Algorithm SHA256 "C:\case\output\viewer\Security-copy.evtx" | Format-List
```

The copy creates a second working file for viewing. The hash records its state. Opening a copy leaves the primary working copy untouched, which is useful when several analysts verify the same event.

### Opening and filtering a log

Open the application, choose File, Open Log, and select the EVTX copy. Use the filter builder to set the channel and event ID. For a logon event, filter to event ID 4624. For process creation from Sysmon, filter to event ID 1. Expected result is a record list containing only matching events. The exact number depends on the dataset and must not be invented.

### Verifying a parser row

Take one row from an [[EvtxECmd]] CSV. Note its `EventRecordId` and `TimeCreated`. In the viewer, search for that record ID, open the event details, and compare the event data and raw XML with the CSV fields. If they differ, treat the parser row as unreliable and investigate the mapping or the viewer rendering.

### Exporting a verified record

Use the export function to save the selected records to a new file in the output directory. Then hash the export.

```powershell
Get-FileHash -Algorithm SHA256 "C:\case\output\viewer\verified-records.evtx" | Format-List
```

The export is derived output. Name it clearly so that it is not confused with the collected evidence.

### Illustrative event detail fields

```text
Event ID: 4624
Provider: Microsoft-Windows-Security-Auditing
Logon Type: 3
TargetUserName: LABUSER
```

These values are illustrative, not captured output. They show the kind of fields an analyst records. Real values must come from the evidence.

### Common errors and troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| Message shows placeholders | Provider message resource unavailable | Use raw XML and a dedicated parser |
| No events in filter | Wrong log or wrong event ID | Confirm the file and channel |
| Times look wrong | Timezone display setting | Record the setting and compare with UTC output |
| File locked | Another process holds the EVTX | Close the process; never force a write to evidence |
| Fields truncated in list view | Display width | Open the event details or XML view |

### Validation procedure

Record the source file hash, viewer version, filter criteria, and export hash. Compare at least three verified events with a command-line parse. If the two agree, record that the parser row was verified. If they disagree, document the discrepancy and prefer the raw XML for the specific field.

## 5. Advanced techniques

### Systematic verification sampling

Do not verify only dramatic events. Select a random sample of rows from each event type and compare with the viewer. This detects systematic mapping errors. Record the sample size and method in the case notes.

### Teaching and laboratory use

Use a Windows laboratory virtual machine to generate known events, collect the EVTX file, and let students compare parser output with the viewer. This builds the skill of separating observation from interpretation. Use synthetic accounts and data only.

### Reviewing log clearing

Filter for event ID 1102 in the Security log and event ID 104 in the System log. These can indicate log clearing or service shutdown. Read neighbouring events for context. Combine with [[Chainsaw]] gap detection and [[Log-Tampering-Indicators]]. A clearing event may itself be absent, so absence is not proof of a clean log.

### Cross-tool agreement

Compare the viewer with [[Hayabusa]] detections and [[EvtxECmd]] maps. Agreement across three tools increases confidence in a specific field value. Disagreement usually comes from mapping, timezone, or rendering. Resolve it before writing a finding.

### Report integration

Include a short verification statement in the report: which events were opened, which tool produced the candidate row, and whether the raw event supported it. Attach exports or screenshots only when policy permits and when they add information. Never use a screenshot as a substitute for the source hash and record ID.

## Related notes

- [[EvtxECmd]] —command-line parser to cross-check against the viewer.
- [[Hayabusa]] —detections whose rows can be verified.
- [[Chainsaw]] —hunt results and gap findings to verify.
- [[Sysmon-Tool]] —configuration context for Sysmon events.
- [[Windows-Event-Logs]], [[Event-Records]], [[Forensic-Documentation]].

### Worked example: verifying a detection visually

This example demonstrates the role of a graphical viewer in a verification workflow. A rule engine has produced an alert on a Sysmon process creation event. The question is whether the raw event supports the fields used by the rule. The analyst has the collected operational log and the rule output.

The analyst opens a working copy of the EVTX file and uses the record identifier from the rule output to find the event. They switch to the raw XML view and read the event data directly. The rendered message is useful for orientation, but the raw data is the control. If the log came from another machine, some message strings may show placeholders because provider resources are unavailable. That display issue does not mean the event data is missing.

The next step is a comparison table. Each value used by the rule is checked against the raw event. The table records agreement or discrepancy. A discrepancy is not automatically a false positive; it can come from a mapping file that renamed a field or from a viewer that rendered a value differently.

| Rule field | Raw event field | Agreement | Follow-up |
|---|---|---|---|
| Image | `EventData.Image` | Check exact path | Compare with file evidence |
| CommandLine | `EventData.CommandLine` | Check full value | Beware truncated display |
| ParentImage | `EventData.ParentImage` | Check path | Correlate with parent process |
| Timestamp | `System.TimeCreated` | Check timezone | Normalise to UTC |

The analyst then reads neighbouring records. Events immediately before and after the alert can show the parent process, a related file creation, or a later network connection. This is context, not proof. Reading neighbours is a systematic way to avoid treating one event as the whole story.

The report states the verification result. If all fields agree, the finding says that the rule output was verified against the raw event. It does not say the activity was malicious. If one field disagrees, the finding records the discrepancy and withholds the conclusion until the mapping is checked with [[EvtxECmd]]. [[Hayabusa]] and [[Chainsaw]] can then be re-run with the corrected understanding.

A final discipline is sample selection. Do not verify only the most dramatic alert. Select one high-level alert, one low-level alert, and one event that produced no alert. This reduces confirmation bias and gives a more honest view of tool reliability. Record the sample method in the case notes. Visual verification is a qualitative check; it does not measure overall parser accuracy.

### Avoiding visual verification errors

A graphical viewer invites shortcuts. The first mistake is trusting the rendered message instead of the raw event data. Messages come from templates that may be unavailable for logs from another machine. The second mistake is filtering too narrowly before understanding the log. A filter can hide the context that explains an event. The third mistake is using the viewer on the live system log while new events are written. The view changes during examination.

| Habit | Risk | Better practice |
|---|---|---|
| Read message only | Placeholder values misread | Check raw XML fields |
| Filter first, explore later | Context lost | Scan unfiltered neighbours |
| Open live log | Ongoing writes | Open a working copy |
| Trust grid truncation | Long values hidden | Open details or XML |
| Skip version record | Result not reproducible | Record application version |

A fourth mistake is saving changes to the opened file. Some editors offer editing functions. Do not use them on evidence. Keep a separate synthetic file if you want to experiment with editing behaviour.

A verification checklist:

1. Record source EVTX hash and viewer version.
2. Open a working copy in read-only mode where possible.
3. Search by `EventRecordId` from the parser output.
4. Compare raw event data with the parser row.
5. Read at least three neighbouring records.
6. Record the timezone displayed by the viewer.
7. If exporting, write to a case output directory and hash it.
8. Verify the source hash is unchanged at the end.

Consider a forwarded event where the rendered message names the collector rather than the source computer. The viewer is displaying the message template available locally. The raw event data still carries the source computer name. An analyst who reads only the message may attribute the event to the wrong host. The correction is to read the raw fields and compare with [[EvtxECmd]] output before writing the finding.

## References

- [Event Log Explorer Product Page](https://www.eventlogxp.com/) — FSPro Labs. Accessed 2026-11-27.
- [Microsoft Event Log Documentation](https://learn.microsoft.com/en-us/windows/win32/eventlog/event-logging) — Microsoft. Accessed 2026-11-27.
- [MS-EVEN6 Specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-even6/) — Microsoft. Accessed 2026-11-27.
- [EvtxECmd Repository](https://github.com/EricZimmerman/evtx) — Eric Zimmerman. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006, historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
