---
title: KAPE
aliases:
  - Kroll Artifact Parser and Extractor
  - KAPE Triage
tags:
  - digital-forensics
  - log-analysis
  - tool
  - triage
  - collection
type: tool
category: log-analysis
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# KAPE

> [!info]+ Key idea
>
> KAPE is a Windows triage tool that collects selected forensic artefacts and optionally parses them with configured modules. In forensics it produces a fast, targeted collection for analysis while the original system remains the source of record.

## 1. Fundamentals

### Definition and purpose

KAPE stands for Kroll Artifact Parser and Extractor. It is a configurable triage program developed by Kroll with Eric Zimmerman. The binary is obtained from Kroll's official download page, and the community Targets and Modules live in a public GitHub repository. Usage permissions for commercial work are clarified in the official documentation and should be read before use.

KAPE has two phases. The collection phase uses a Target file to locate and copy artefacts such as event logs, registry hives, prefetch files, and browser data. The parsing phase uses a Module file to run a parser against the collected data. The two phases can run together or separately.

The purpose is speed with scope control. A full disk image may take hours and produce terabytes. KAPE collects a defined artefact set in minutes. The result is not a substitute for a full image when the case requires complete coverage. See [[Physical-Acquisition]] and [[Logical-Acquisition]] for the acquisition models.

### Why the tool exists

Incident responders often need answers before a full forensic acquisition is practical. They need the Security log, Sysmon log, registry hives, prefetch files, and a few application databases. KAPE gives a repeatable way to collect exactly that set. Targets are text files that describe which files to copy. Modules are text files that describe which parser to run and how to name its output.

Because Targets and Modules are community maintained, the tool adapts quickly when new artefacts become important. That strength is also a risk: a Target or Module can change. Record the Target and Module files used in each run.

### Terminology defined at first use

- Target: a text file that tells KAPE which files or folders to collect.
- Module: a text file that tells KAPE which external parser to run and with which arguments.
- Compound Target or Module: a file that combines several Targets or Modules.
- Triage: rapid, focused examination to guide further work.
- Parse: conversion of a collected artefact into a readable report by an external tool.
- Working copy: a verified duplicate of evidence. See [[Original-vs-Forensic-Image-vs-Working-Copy]].
- gkape.exe: the graphical front end for KAPE.

### Supported operating systems and evidence formats

KAPE is primarily a Windows tool. The collection phase reads Windows files and registry data. The parsing phase invokes external Windows binaries. A collection can later be moved to another platform for analysis, but the collection step itself is Windows-oriented.

| Artefact category | Examples | Typical Target |
|---|---|---|
| Event logs | Security, System, Application, Sysmon, PowerShell | EventLogs |
| Registry hives | SAM, SYSTEM, SOFTWARE, NTUSER.DAT | RegistryHives |
| Execution artefacts | Prefetch, Shimcache, Amcache | Prefetch, Shimcache |
| Browser artefacts | History and cache databases | Browser |
| Application data | Jump lists, LNK files, recent files | Various community Targets |
| Memory pagefile | pagefile.sys | Pagefile |

Output is a structured folder tree of collected files and optional parser reports. KAPE itself creates ZIP archives of collected data when configured to do so.

### A simple example

An analyst responds to an alert on a workstation. With permission, they run KAPE against the live system using the `EventLogs` Target, writing to an external drive. They then run the ` EvtxECmd` Module against the collected logs in a second pass. The result is a collection folder plus parsed CSV files. The original workstation logs are untouched by the copy operation, though the live system continues to write new events.

## 2. Technical internals

### Architecture and components

KAPE separates collection from parsing. The diagram shows both phases.

```mermaid
flowchart TD
  A["Target definition file"] --> B["Collection engine"]
  B --> C["Source drive or live Windows system"]
  C --> D["Collected artefact tree"]
  D --> E["Module definition file"]
  E --> F["Parser invocation layer"]
  D --> F
  F --> G["External parser binaries"]
  G --> H["Parsed reports directory"]
  D --> I["Optional ZIP archive"]
  H --> J["Analytical output"]
```

The collection engine reads a Target and copies matching files into a destination tree. The parser invocation layer reads a Module and runs the named external parser with the configured arguments. Reports go into a separate directory. Keeping collection and parsing separate lets an analyst re-parse the same collection with a different Module later.

### Targets and Modules

A Target is a plain text file with directives that name source paths and destination paths. A Module is a plain text file that names an executable, its arguments, and where to put output. Compound files combine several of each. The community repository provides a guide and template for each type.

Because Targets and Modules are external files, the KAPE binary alone does not define what is collected. The case record must include the exact Target and Module files, their hashes, and their source. Use `kape.exe --sync` or the `Sync with GitHub` button in gkape.exe to update the local copies, then record the update date.

### Installation and dependencies

Download KAPE from the official Kroll page and read the licence terms. Extract it to a tools directory on the collection system. Download Targets and Modules from the KapeFiles repository and keep them in the expected folder. External parsers referenced by Modules must also be present; a Module that points to a missing parser will fail.

The graphical front end gkape.exe exposes the same functions as the command line. It is useful for reviewing Targets before a run. Verify the download hash before execution and run only with authorisation.

### Interface

KAPE is driven by command-line flags or by gkape.exe. The officially documented flags include those below. Check `kape.exe --help` for the installed version, because flag sets can change.

| Flag | Meaning | Phase |
|---|---|---|
| `--tsource` | Source drive or folder for collection | Collection |
| `--tdest` | Destination folder for collected files | Collection |
| `--target` | Target or compound Target name | Collection |
| `--tflush` | Clear the destination before collection | Collection |
| `--msource` | Source folder for parsing | Parsing |
| `--mdest` | Destination folder for parser output | Parsing |
| `--module` | Module or compound Module name | Parsing |
| `--mflush` | Clear the parser output directory | Parsing |
| `--sync` | Synchronise Targets and Modules from GitHub | Maintenance |
| `--debug`, `--trace`, `--co` | Diagnostics and console logging | Troubleshooting |

Forgetting the distinction between `--tsource` and `--msource` is a common error. The first is where evidence lives. The second is where collected copies live.

### Evidence integrity behaviour

KAPE copies files from a source. It does not alter the original files during collection, but reading a live Windows system can cause access timestamps to change through normal operating system behaviour. Record the acquisition method and note that live collection is not the same as a dead acquisition with write blocking.

Use `--tdest` pointing to an external drive or a separate output folder. Never point it at the evidence tree. Hash the collected files after the run and compare with source hashes where the source is accessible. A collection hash supports integrity of the copy; it does not prove that the copy is complete.

## 3. Forensic analysis

### Observable evidence

Collected files are observations from the source system. Parser reports are derived observations produced by external tools. KAPE does not interpret them. A log file in the collection folder is evidence; a CSV produced by EvtxECmd from that log is analytical output.

Analysis begins after collection. Use [[EvtxECmd]] or [[Hayabusa]] for logs, [[Chainsaw]] for triage, and [[Plaso]] for timelines. Keep the collection tree intact so that another analyst can re-parse it.

### Artifact creation and storage location

Artefacts are created by Windows and applications. Event logs reside under `%SystemRoot%\System32\winevt\Logs`. Registry hives reside under `%SystemRoot%\System32\config` and in user profiles. Prefetch files reside under `%SystemRoot%\Prefetch` when enabled.

KAPE creates its own artefacts: the collection tree, ZIP archives, parser reports, and logs. These live under the destination directories chosen at run time. Record those paths.

### Supported and unsupported conclusions

Supported conclusions include which files were present at collection time and what the configured parsers found in them. A collection supports statements about the state of the system at the moment of collection.

Unsupported conclusions include what existed before collection and whether an artefact was deliberately removed. Live collection can miss files that were locked, deleted, or excluded by the Target. A Target that does not include a file type produces no evidence of that type. See [[Missing-Log-Analysis]].

### Reliability and limitations

- Coverage is defined by Targets. A narrow Target misses evidence.
- Live collection is subject to ongoing system writes and file locks.
- External parsers must be present and correctly configured.
- `--tflush` and `--mflush` delete destination content; use them only on output folders.
- Targets and Modules change over time; record versions.
- Commercial use has licence conditions; read the official FAQ.

### Correlation

KAPE collection feeds the rest of the toolset. Parse event logs with [[EvtxECmd]], hunt with [[Chainsaw]], and build timelines with [[Plaso]]. Add registry and prefetch parsing to correlate process execution with file activity. See [[Event-Correlation]] and [[Timeline-Reconstruction]].

### Alternative explanations

A missing log file can mean it was never collected, was locked, or was removed before collection. A parser error can mean a missing dependency or a damaged artefact. A small collection can mean a narrow Target rather than a quiet system. State these alternatives before drawing conclusions.

## 4. Practical implementation

### Preparing an authorised workspace

Obtain written permission for live collection. Connect a clean external drive. Create a destination folder and confirm it does not hold prior case data. Validation status: NOT_TESTED; flags checked against official documentation but not executed here.

```powershell
mkdir E:\KAPE_CASE01\collected
mkdir E:\KAPE_CASE01\parsed
kape.exe --sync
kape.exe --tsource C: --tdest E:\KAPE_CASE01\collected --target EventLogs --tflush
```

`--sync` updates Targets and Modules from the official repository. The collection command copies the `EventLogs` Target from drive C to the external destination. `--tflush` clears the destination first; use it only on the newly created output folder. Expected console output lists the Target, files copied, and errors. Exact counts depend on the system.

### Parsing the collection

```powershell
kape.exe --msource E:\KAPE_CASE01\collected --mdest E:\KAPE_CASE01\parsed --module EvtxECmd --mflush
```

This runs the `EvtxECmd` Module against the collected tree. `--mdest` must be a parser output folder, not the evidence location. `--mflush` clears that output folder first. Check that the required external parser is installed before the run.

### Verifying the collection

```powershell
Get-ChildItem -Path E:\KAPE_CASE01\collected -Recurse -File |
  Get-FileHash -Algorithm SHA256 |
  Export-Csv -Path E:\KAPE_CASE01\hashes.csv -NoTypeInformation
```

This produces a SHA-256 manifest for collected files. Compare it with source hashes where possible. Archive the manifest with the case record.

### Interpreting output

Illustrative collected folder layout, not captured output:

```text
collected/
  EventLogs/
    Security.evtx
    System.evtx
    Microsoft-Windows-Sysmon-Operational.evtx
```

The folder names depend on the Target definition. Do not assume a file exists because it is listed in documentation. Verify the actual tree.

### Common errors and troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| Target not found | Wrong Target name or stale local files | Run `--sync` and list available Targets |
| Parser fails | Missing external parser binary | Install the parser named in the Module |
| Access denied on a log | File locked or rights required | Use an elevated session with authorisation |
| Destination cleared unexpectedly | `--tflush` or `--mflush` used on wrong path | Stop and verify paths before re-run |
| No files collected | Wrong `--tsource` | Confirm the source drive letter or folder |

### Validation procedure

Record the KAPE version, Target and Module hashes, source and destination paths, start and end times, and operator. Compare the collected file list with the Target description. Parse one log manually with [[EvtxECmd]] and compare with the KAPE Module output.

## 5. Advanced techniques

### Combining collection and parsing

KAPE can collect and parse in one invocation when both sets of flags are supplied. This saves time but reduces separation between phases. For casework, run the phases separately so that the collection can be preserved and re-parsed.

### Compound Targets

A compound Target combines several Targets into one collection. Use it when a standard artefact set is needed repeatedly. Validate the compound file in a laboratory before case use, then freeze its hash. A community Target that changes between cases can make two collections non-comparable.

### Remote collection

KAPE can target mapped drives or administrative shares when credentials and authorisation exist. Remote collection depends on network conditions and file locks. Record the share path and the account used. Prefer a documented remote acquisition workflow over improvised commands.

### Large-scale triage

For many hosts, standardise the Target set and output naming. Store one collection per host. Hash each collection tree. Track which hosts produced errors; a failed host is a coverage gap. Feed parsed logs into [[Hayabusa]], [[Chainsaw]], or [[Timesketch]] after normalisation.

### Anti-forensic considerations

KAPE only collects what exists. An attacker who cleared a log leaves an empty or new log file. Look for event ID 1102 and 104 with [[Hayabusa]], check [[Log-Tampering-Indicators]], and consider Volume Shadow Copies where policy and authorisation allow. Do not interpret a small KAPE collection as proof that activity did not occur.

## Related notes

- [[EvtxECmd]] —parser commonly invoked by KAPE Modules for event logs.
- [[Hayabusa]] —detection engine for collected logs.
- [[Chainsaw]] —triage hunting over collected artefacts.
- [[Plaso]] —timeline building from collected data.
- [[FTK-Imager]], [[The-Sleuth-Kit]] —full acquisition and analysis alternatives.
- [[Logical-Acquisition]], [[Evidence-Collection-Documentation]].

### Worked example: a two-phase triage collection

This example shows why collection and parsing are kept separate. The question is whether a workstation contains evidence of a suspicious process execution. The examiner has written permission for a live triage collection. The workspace is an external drive with two folders: one for collected files and one for parser output.

The first phase collects artefacts. The examiner records the drive letter, the target name, the KAPE version, and the Target file hash. They run the collection with `--tsource` set to the live system drive and `--tdest` set to the external collection folder. `--tflush` is used only because that folder was created for this case. The console output lists copied files and errors. Any error is recorded, including locked files. A locked event log is a coverage gap.

The second phase parses the collected tree. The examiner uses `--msource` pointing to the collection folder and `--mdest` pointing to the parser output folder. The Module name and its hash are recorded. If the Module calls an external parser, that parser's version is recorded too. Parsing a copy rather than the live system means the examiner can repeat the step with a different Module without touching the source.

| Record field | Why it matters | Example of a poor record |
|---|---|---|
| Target file hash | Defines collection scope | "used EventLogs" with no version |
| Source and destination | Makes the run repeatable | Paths not recorded |
| Collection time | Fixes the state of a live system | Time omitted |
| Errors and locked files | Reveals coverage gaps | Console output discarded |
| Module hash | Fixes parser behaviour | "parsed with default" |

After collection, the examiner hashes the collected tree. They compare a sample of collected files with source hashes where the source is readable. A match supports the statement that the copy is identical. It does not prove that every needed artefact was included. The Target definition decides that.

The analysis phase uses [[EvtxECmd]] for log fields and [[Hayabusa]] for rule matches. A suspicious process event found by the rule engine is verified in the parsed log fields. If the event is absent, the examiner checks whether the Sysmon log was collected by the Target. Absence of a Sysmon log in the collection is a collection fact, not evidence that no process ran. See [[Log-Tampering-Indicators]] for the distinction between missing collection and cleared logs.

A final report states the method: live logical triage collection with a named Target, followed by offline parsing. It states what was not collected. A full disk image would have supported different questions. Being explicit about that limit prevents the reader from overinterpreting a fast triage result.

### Common mistakes in triage collection

Three mistakes recur in KAPE exercises. The first is confusing `--tsource` with `--msource`. The first flag names where evidence lives; the second names where collected copies live. Reversing them can collect the wrong tree. The second mistake is using `--tflush` or `--mflush` on a directory that holds case data. Those flags clear the destination before work begins. The third mistake is assuming that a successful console run means complete coverage. Locked files and unsupported paths are reported as errors and must be read.

| Mistake | Symptom | Prevention |
|---|---|---|
| Reversed source flags | Empty or wrong collection | Read flags aloud before running |
| Flush on wrong folder | Prior output disappears | Use new, empty destination folders |
| Ignored errors | Missing artefact categories | Archive console output |
| Stale Targets | Target name not found | Record `--sync` date and Target hash |

A fourth mistake is treating a triage collection as a full image. KAPE collects what the Target describes. It cannot recover deleted data from unallocated space and it may not include all application data. Say that in the report.

A short checklist supports repeatable work:

1. Record written authority and the collection time in UTC.
2. Verify the KAPE version and the licence terms.
3. Hash the Target and Module files.
4. Create empty collection and parsing folders on an external drive.
5. Run the collection phase and archive console output.
6. Hash the collected tree.
7. Run the parsing phase on the collected tree, not on the live source.
8. Hash all parser output.
9. Record every error, including locked files.
10. State the coverage limit in the report.

A useful scenario is a workstation where the Security log is locked by the Event Log service. KAPE reports the error and continues with other logs. The analyst must not conclude that no Security events existed. They note the error, and if policy allows they collect the log through a documented alternative. The report then states which logs were actually obtained. This is the difference between a tool result and an evidentiary conclusion.

## References

- [KAPE Download Page](https://www.kroll.com/en/insights/publications/cyber/kroll-artifact-parser-extractor-kape) — Kroll. Accessed 2026-11-27.
- [KAPE Documentation](https://ericzimmerman.github.io/KapeDocs/) — Eric Zimmerman and Kroll. Accessed 2026-11-27.
- [KapeFiles Repository](https://github.com/EricZimmerman/KapeFiles) — Eric Zimmerman and community. Accessed 2026-11-27.
- [EvtxECmd Repository](https://github.com/EricZimmerman/evtx) — Eric Zimmerman. Accessed 2026-11-27.
- [Eric Zimmerman Tools](https://ericzimmerman.github.io/) — Eric Zimmerman. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006, historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
