---
title: Hayabusa
aliases:
  - Hayabusa Windows Event Log Timeline
  - Hayabusa DFIR Tool
tags:
  - digital-forensics
  - log-analysis
  - tool
  - windows-event-logs
  - sigma-rules
type: tool
category: log-analysis
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Hayabusa

> [!info]+ Key idea
>
> Hayabusa is a fast Windows event log timeline generator and threat hunting tool written in Rust. It applies Sigma detection rules to event logs and produces a CSV, JSON, or JSONL timeline from a verified working copy of the evidence.

## 1. Fundamentals

### Definition and purpose

Hayabusa is a command-line tool that reads Windows event log files and converts them into a sorted forensic timeline. The name means "peregrine falcon" in Japanese. The project is maintained by Yamato Security and is released under the GNU Affero General Public License version 3. The detection rules are released separately under the Detection Rule License 1.1.

The tool has two linked purposes. The first purpose is timeline creation. It collects events from one computer or from thousands of computers into one CSV, JSON, or JSONL file. The second purpose is threat hunting. It compares each event against Sigma rules (a community rule format that describes suspicious behaviour in a portable YAML structure) and gives each match a level such as informational, low, medium, high, or critical.

In a forensic examination the tool is a parser and a filter. It does not decide what happened. It produces rows that an analyst must interpret. This distinction follows the separation of observation, interpretation, and assumption required in [[Digital-Evidence]] and [[Forensic-Examination-vs-Analysis]].

### Why the tool exists

Windows event logs are verbose. A single Security log can hold hundreds of thousands of records, most of which are routine. An investigator needs two things at once: a chronological view of all events, and a short list of events that match known suspicious patterns. Building both by hand is slow and easy to get wrong.

Hayabusa was designed to do both in one pass. It is multi-threaded, so it uses several processor cores at once. It reads the EVTX (Windows Event Log) binary format directly. It can also read collected logs in JSON or JSONL form. Because it accepts a directory of logs, it scales from one host to a large collection.

The tool also standardises the output. Every row has the same columns. That consistency makes the result importable into spreadsheet applications, Timeline Explorer, the Elastic Stack, and [[Timesketch]]. A second analyst can repeat the same command on the same working copy and compare the result.

### Terminology defined at first use

- EVTX: the binary file format used by the Windows Event Log service to store records. See [[Windows-Event-Logs]].
- Sigma rule: a YAML file that describes a detection condition using field names and values. See [[Event-Correlation]] for how rules fit into analysis.
- Channel: the named log to which Windows writes an event, such as `Security` or `Microsoft-Windows-Sysmon/Operational`.
- Event ID (EID): a number assigned by the event provider that identifies the event type.
- Profile: a predefined set of output columns. Hayabusa ships with profiles such as `standard`, `verbose`, and `super-verbose`.
- Alert level: the severity attached to a rule match. Levels are informational, low, medium, high, and critical.
- Working copy: a verified duplicate of the evidence. The original is never parsed directly. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

### Supported operating systems and evidence formats

Hayabusa is a Rust binary. Pre-built releases exist for Windows and for other platforms that can compile or run Rust binaries. Most documentation and field use is on Windows, because the target evidence is Windows event logs. The tool can also run against collected logs on Linux or macOS.

| Evidence type | Input form | Notes |
|---|---|---|
| Single EVTX file | `-f <file>` | One log file from a working copy |
| Directory of EVTX files | `-d <dir>` | Recursively scans a collected log folder |
| Live local logs | `-l` | Reads `C:\Windows\System32\winevt\Logs` on the running system |
| JSON or JSONL logs | `-J` with `-d` | For logs already converted by another parser |
| VHDX image | `--vhdx` | Scans a virtual disk read-only to a limited directory depth |
| E01 or Ex01 image | `--e01` | Scans an Expert Witness Format image read-only without extraction |

The image options are useful but bounded. Official documentation states that image scanning searches a limited number of subdirectory levels. For a complex examination, extract logs with a tool such as [[KAPE]] or [[FTK-Imager]] into a working directory first.

### A simple example

An analyst receives a folder of EVTX files collected from one workstation. They copy the folder to a working directory, record its hash, and run Hayabusa with the `dfir-timeline` command. They choose JSONL output and a fixed UTC offset. The result is one file that can be searched with `jq` or imported into [[Timesketch]]. The original collection folder is not changed.

## 2. Technical internals

### Architecture and components

Hayabusa processes data in a clear sequence. The diagram shows the read path from evidence to analytical output.

```mermaid
flowchart TD
  A["Verified working copy of EVTX files"] --> B["Input reader"]
  B --> C["EVTX record parser"]
  C --> D["Field mapping layer"]
  D --> E["Sigma rule engine"]
  D --> F["Timeline profile formatter"]
  E --> G["Alert level assignment"]
  F --> H["CSV JSON or JSONL writer"]
  G --> H
  H --> I["Analytical output in separate directory"]
```

The input reader accepts a file, a directory, a live log path, or an image. The EVTX parser converts binary records into named fields. The field mapping layer translates Windows field names into the names used by Sigma rules. The Sigma rule engine evaluates rules against each event. Matched events receive a rule name and a level. The timeline profile formatter selects which columns to write. The writer creates the output file. Output must go to a separate directory so that the working copy stays clean.

### Parsing and rule matching

The EVTX format stores events as binary XML. Hayabusa uses a Rust EVTX parser library to read records, including records in used chunks. An optional recovery mode (`-x`) carves records from slack space. Recovered records are valuable but less reliable, because their templates may be partly overwritten. Treat them as leads, not as established facts.

Rule matching uses compiled Sigma rules. The rule set is shipped in a `rules` folder next to the binary. Rules have statuses such as stable, test, and experimental. Filtering by status, category, tag, or level is possible. Documentation states support for Sigma correlation rules in version 2 format, which can link several events into one detection.

The tool applies a channel filter by default. That means it only loads rules relevant to the log channels it sees. Options such as `-A` (enable all rules) and `-a` (scan all EVTX files) disable these filters. Disabling filters increases coverage but also runtime and false positives.

### Installation and dependencies

The recommended installation is a signed binary from the project releases page. Download the archive, verify its published hash, and place it in a tools directory. No language runtime is needed for a binary release. Building from source needs a current Rust toolchain and `cargo`.

The rule set is a separate repository. Early releases bundled rules; current documentation recommends keeping rules current with the `update-rules` command. A rule update changes detection behaviour, so record the rule repository version or date in the case notes.

Dependencies are minimal. For offline work no network connection is needed after download. If an analyst uses [[Timesketch]] or the Elastic Stack for review, those systems are separate dependencies and are not part of Hayabusa itself.

### Interface

Hayabusa has a single executable with subcommands. Current documentation groups commands into analysis, configuration, DFIR timeline, and general commands.

| Command group | Examples | Purpose |
|---|---|---|
| DFIR timeline | `dfir-timeline`, `list-profiles`, `set-default-profile`, `level-tuning`, `update-rules` | Build timelines and manage output profiles |
| Analysis | `search`, `logon-summary`, `eid-metrics`, `computer-metrics`, `log-metrics`, `pivot-keywords-list`, `extract-base64` | Explore events without writing a full timeline |
| Configuration | `config-critical-systems` | Identify critical hosts such as domain controllers |
| General | `help`, `list-contributors` | Documentation and attribution |

Earlier releases used `csv-timeline`, `json-timeline`, and `jsonl-timeline` as separate commands. Current documentation uses `dfir-timeline` with `-t` to select the format. Always check `hayabusa.exe --help` for the installed version before writing a procedure.

### Important options

| Option | Meaning | Forensic relevance |
|---|---|---|
| `-d, --directory` | Directory of event logs | Input from a working copy |
| `-f, --file` | Single event log | Narrow, reproducible scope |
| `-l, --live-analysis` | Read local live logs | Changes the examined system; use only with authority |
| `-o, --output` | Output file path | Keep output out of the evidence directory |
| `-t, --output-type` | `csv`, `json`, or `jsonl` | Choose based on downstream tool |
| `-p, --profile` | Output profile | Controls detail level |
| `-r, --rules` | Custom rule directory or file | Locks the rule set for repeatability |
| `-m, --min-level` | Minimum alert level | Reduces noise but can hide low-level evidence |
| `-e, --exact-level` | One exact alert level | Focused hunting |
| `--include-eid` / `--exclude-eid` | Restrict EIDs | Faster scans, but may miss context |
| `--include-tag` / `--exclude-tag` | Restrict rule tags | Attack-technique-focused hunting |
| `--timeline-start` / `--timeline-end` | Time window | Scopes the analysis to an incident window |
| `-U, --utc` / `-O, --iso-8601` / `-Z, --timezone` | Time format and offset | Makes timezone handling explicit |
| `-x, --recover-records` | Carve records from slack | Recovers deleted data with lower confidence |
| `-s, --sort` | Sort results before writing | Uses more memory; needed for some summaries |

### Evidence integrity behaviour

Hayabusa reads its input. It does not rewrite EVTX files. Live analysis reads logs currently in use and may be affected by the operating system writing new records during the run. For casework, prefer an acquired working copy and record the acquisition method in the chain of custody. See [[Chain-of-Custody-Documentation]].

A matching hash on the output file shows that the output has not changed since it was written. It does not prove that the timeline is complete. Completeness depends on the input collection, the rule set, and the options used.

## 3. Forensic analysis

### Observable evidence

Hayabusa output shows observations. Each row represents one event that the tool selected. Observations include the event timestamp, channel, provider, computer name, event ID, and event data fields. When a rule matches, the row also carries the rule name, level, and matched fields.

The analyst must separate the observation from the interpretation. The observation is "a rule named `Process Creation` matched event ID 1 at a stated time". The interpretation is "a suspicious command ran". The interpretation needs support from other evidence, such as the parent process, command line, network connections, or disk artifacts.

### Artifact creation and storage location

The artifacts are Windows event log records. They are created by the Event Log service when a provider publishes an event. Their location is the `%SystemRoot%\System32\winevt\Logs` folder and its provider-specific subfolders. Sysmon events go to the `Microsoft-Windows-Sysmon/Operational` channel. See [[Sysmon]] and [[Sysmon-Tool]] for the distinction between the generator and the tool note.

Recovery of deleted or hidden records is limited. EVTX records live in fixed-size chunks. When a log is cleared, chunk content may remain until reused. Hayabusa's recovery mode looks for such records. A recovered record with an overwritten template may have incomplete field names. Record that limitation in the finding.

### Supported and unsupported conclusions

Supported conclusions from a Hayabusa timeline include which events were present in the supplied files, their order by the chosen timestamp field, and which rules matched under the recorded rule set. A time ordering supports a sequence of events, not proof of who acted.

Unsupported conclusions include attacker identity, intent, and exact wall-clock time without a timezone and clock-skew assessment. A timestamp in an event reflects the system clock of the source computer. Clock drift, manual changes, and timezone conversion can all change its meaning. See [[Timezones]] and [[Clock-Synchronization]].

### Reliability and limitations

The parser is fast and widely used, but several limits matter.

- Rules produce false positives. A high level is a triage signal, not a finding.
- Rule coverage is incomplete. Absence of an alert does not prove absence of activity.
- Filtering by level, tag, or EID removes context. Record every filter used.
- The channel filter may skip rules that would have matched an unusual log.
- Live analysis is affected by ongoing writes and by the analyst's own actions.
- Recovery mode reads slack data whose structure may be damaged.

### Correlation

Hayabusa works best as one source in a broader timeline. Correlate a process creation alert with [[Plaso]] filesystem timestamps, with [[Wireshark]] or [[TShark]] network evidence, and with [[Volatility-3]] memory processes. Use [[Event-Correlation]] for the method and [[Timeline-Reconstruction-Logs]] for the output structure. Timestamps must be normalised to a common timezone before comparison.

### Alternative explanations

A matched rule can have several explanations. Security tooling, software installers, and administrators can produce the same command line as an attacker. A log gap can result from rotation, retention limits, or deliberate clearing. An unexpected timezone offset can result from a host configured in another region. State these alternatives in the report and say which evidence would distinguish them.

## 4. Practical implementation

### Preparing an authorised workspace

Use an isolated laboratory or an authorised case workspace. Create separate folders for evidence, working copies, output, and logs. The commands below show a Windows command prompt workflow. Validation status: NOT_TESTED; commands were checked against official documentation but not executed in this environment.

```powershell
mkdir C:\case\evidence
mkdir C:\case\working
mkdir C:\case\output\hayabusa
mkdir C:\case\logs
Copy-Item .\collected-evtx\* -Destination C:\case\working -Recurse
Get-FileHash -Algorithm SHA256 C:\case\working\*.evtx | Format-Table -AutoSize
```

The first four lines create separate directories. The copy places the collected logs in the working area. The last line records SHA-256 values for the working copies. Compare these values with the collection manifest before analysis. If a value differs, stop and investigate.

### Running a timeline

The command below scans a directory of logs, writes JSONL, fixes the output timezone to UTC, and records a console log.

```powershell
hayabusa.exe dfir-timeline -d C:\case\working -t JSONL -U -o C:\case\output\hayabusa\timeline.jsonl -C --co
```

`-d` selects the working directory. `-t JSONL` chooses newline-delimited JSON. `-U` writes UTC timestamps. `-o` sets the output path outside the evidence tree. `-C` allows overwrite on a repeat run inside the output directory only. `--co` saves console messages for the record. Expected output is a message listing rules loaded, files scanned, alerts found, and the output path. The exact numbers depend on the dataset and must not be invented.

### Searching without a full timeline

For a quick triage question, use `search`.

```powershell
hayabusa.exe search -d C:\case\working -i "powershell" -o C:\case\output\hayabusa\search.txt
```

`-i` makes the match case-insensitive. The output lists events whose rendered fields contain the term. This is a keyword search, not a rule detection. Use it to find leads, then confirm by reading the full event.

### Interpreting output

Illustrative CSV header fields, not captured output:

```text
Timestamp,Computer,Channel,EventID,Level,RuleName,Details
```

A row with `Level` set to `high` and `RuleName` set to a process creation rule means that the rule condition was satisfied. It does not mean that a malicious process ran. Read the `Details` column, verify the event in the original EVTX with [[EvtxECmd]] or Event Viewer, and check the surrounding events.

### Common errors and troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| "rules directory not found" | Rule folder missing from the working directory | Download rules or point `-r` to the correct folder |
| No alerts on a known noisy log | Channel filter or high minimum level | Re-run with `-A` or `-m informational` and document the change |
| Output file exists error | Existing file at output path | Write to a new path or use `-C` deliberately |
| Timezone confusion | Local time output without a recorded offset | Re-run with `-U` or `-Z "+00:00"` |
| High memory use | `-s` sort on a large timeline | Sort in a downstream tool instead, or increase available memory |
| Parsing errors in console log | Damaged EVTX chunks | Preserve the file, record the error, and try recovery mode with caution |

### Validation procedure

Repeat the same command on the same working copy with the same rule folder. Compare output hashes. If the tool is deterministic for that option set, the hashes match. If they do not, investigate rule updates, live input, or sorting. Keep the command line, tool version, rule set version, and output hash in the case record.

## 5. Advanced techniques

### Scripting repeated hunts

A small PowerShell wrapper keeps commands consistent and records each run.

```powershell
$rules = "C:\tools\hayabusa\rules"
$inputDir = "C:\case\working"
$outDir = "C:\case\output\hayabusa"
$stamp = Get-Date -Format "yyyyMMdd-HHmmss"
& hayabusa.exe dfir-timeline -d $inputDir -r $rules -t JSONL -U -o "$outDir\timeline-$stamp.jsonl" --co 2>&1 |
  Tee-Object -FilePath "$outDir\run-$stamp.log"
Get-FileHash -Algorithm SHA256 "$outDir\timeline-$stamp.jsonl"
```

The script fixes the rule path, stamps outputs with time, captures console messages, and hashes the result. It writes only to the output directory. Use it inside an authorised case workspace. Do not point it at the original evidence folder.

### Large-scale processing

For many hosts, collect logs centrally with [[KAPE]] or Windows Event Forwarding, then run Hayabusa over the collected tree. Use `--include-computer` to isolate one host during triage. Use JSONL output for ingestion into [[Timesketch]] or the Elastic Stack. Record which hosts contributed files; a missing host is a gap in coverage, not evidence of no activity.

### Anti-forensic indicators

Hayabusa can surface signs of log tampering through rule matches on event ID 1102 (log cleared) and 104 (log service stopped). Chainsaw has a dedicated gap detection command for selective record deletion. A gap in events or record IDs has several explanations, including rotation and crash. Correlate with [[Log-Tampering-Indicators]] and [[Missing-Log-Analysis]] before concluding.

### Cross-source correlation

Build a super timeline by combining Hayabusa JSONL with Plaso output and network metadata. Normalise timestamps to UTC, add a source field to every row, and keep a record of each parser version. [[Timeline-Reconstruction]] and [[Incident-Reconstruction]] describe the correlation method. A correlation is a hypothesis about relationships between events, not proof of causation.

### Emerging practice

Current Hayabusa documentation includes Sigma correlation rules, GeoIP enrichment, and direct scanning of VHDX and E01 images. These features reduce preprocessing but narrow the audit trail. For casework, prefer explicit extraction with a documented tool, then parse the extracted working copy. That choice makes every step repeatable.

## Related notes

- [[Chainsaw]] — rule-based hunting over Windows event logs and other artefacts.
- [[EvtxECmd]] — detailed EVTX field extraction and record recovery.
- [[Plaso]] — cross-source super timelines.
- [[Timesketch]] — collaborative timeline review.
- [[KAPE]] — collection of the logs that Hayabusa parses.
- [[Sysmon-Tool]] — the event generator behind many Sigma rules.
- [[Event-Log-Explorer]] — graphical validation of individual events.
- [[Windows-Event-Logs]], [[Event-Correlation]], [[Log-Integrity]].

## References

- [Hayabusa Documentation](https://yamato-security.github.io/hayabusa/) — Yamato Security. Accessed 2026-11-27.
- [Hayabusa Command List](https://yamato-security.github.io/hayabusa/commands/) — Yamato Security. Accessed 2026-11-27.
- [Hayabusa dfir-timeline Command](https://yamato-security.github.io/hayabusa/commands/dfir-timeline/) — Yamato Security. Accessed 2026-11-27.
- [Hayabusa GitHub Repository](https://github.com/Yamato-Security/hayabusa) — Yamato Security. Accessed 2026-11-27.
- [SigmaHQ Sigma Rules](https://github.com/SigmaHQ/sigma) — SigmaHQ. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006, historical guidance. Accessed 2026-11-27.
- [Timesketch Import from JSON or CSV](https://timesketch.org/guides/user/import-from-json-or-csv/) — Timesketch Project. Accessed 2026-11-27.
- [Eric Zimmerman Tools](https://ericzimmerman.github.io/) — Eric Zimmerman. Accessed 2026-11-27.
