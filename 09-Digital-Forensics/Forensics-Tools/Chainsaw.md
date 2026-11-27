---
title: Chainsaw
aliases:
  - Chainsaw DFIR Tool
  - Chainsaw EVTX Hunter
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

# Chainsaw

> [!info]+ Key idea
>
> Chainsaw is a fast triage tool that searches Windows forensic artefacts for strings and applies Sigma and native detection rules. In forensics it turns a working copy of event logs into a short list of leads that an analyst must verify against the original evidence.

## 1. Fundamentals

### Definition and purpose

Chainsaw is a command-line tool written in Rust by WithSecure Countercept, now published under the WithSecureOpenSource organisation. It is released under the GNU General Public License version 3. The project describes itself as a rapid first-response capability for Windows forensic artefacts.

The tool has three main jobs. The first job is keyword and regular expression search across event logs and other artefacts. The second job is threat hunting with Sigma rules (a portable YAML detection format) and with Chainsaw's own rule format. The third job is analysis of specific artefacts such as Shimcache, the SRUM (System Resource Usage Monitor) database, and event log gaps.

In digital forensics, Chainsaw is a triage tool. It reduces a large evidence set to candidate events. It does not replace full parsing with [[EvtxECmd]] or timeline building with [[Plaso]]. The analyst records what the tool searched, which rules it loaded, and which output was kept. That record supports repeatability and is part of [[Forensic-Documentation]].

### Why the tool exists

A responder often arrives before a full forensic pipeline is available. Event logs may hold months of records. Standing up a search platform takes hours. A single binary that scans a log folder in seconds gives direction while the detailed examination is planned.

Chainsaw also addresses a gap in rule portability. Sigma rules describe detections in a vendor-neutral form. To apply them to EVTX (Windows Event Log binary format) files, a mapping must tell the tool which event fields correspond to which Sigma field names. Chainsaw ships a mapping file for common event types and allows custom mappings.

Version 2, released in July 2022, rewrote the tool. It improved Sigma mapping, simplified commands, added filtering by rule status and level, and split native rules into separate files. Version 1 is no longer maintained. When reading older notes, check which version is described.

### Terminology defined at first use

- EVTX: the binary file format used by Windows to store event records. See [[Windows-Event-Logs]].
- Sigma rule: a YAML detection rule with a title, log source, detection block, and level.
- Mapping file: a YAML file that maps event fields to Sigma field names.
- Chainsaw rule: a native rule file in Chainsaw's own format, used for detections not covered by Sigma.
- Tau expression: a field-level query used by the underlying rule engine, for example `Event.System.EventID: =4104`.
- SRUM: a Windows database that records application resource and network usage over time.
- Shimcache: a registry artefact that can record executable paths.
- Working copy: a verified duplicate of evidence used for examination. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

### Supported operating systems and evidence formats

The binary runs on Windows, macOS, and Linux. It needs no runtime. On macOS and Linux it reads copied artefacts; it does not collect from a live Windows host.

| Evidence type | Chainsaw function | Notes |
|---|---|---|
| EVTX files | `search`, `hunt`, `analyse gaps` | Accepts a file or a directory |
| EVTX in JSON or XML form | `search`, `hunt` | Support added in version 2 |
| MFT (Master File Table) | `dump` | Raw content extraction |
| Registry hives | `analyse shimcache`, `dump` | SYSTEM hive for Shimcache; SOFTWARE hive for SRUM |
| SRUM database | `analyse srum` | Requires the SOFTWARE hive as a mandatory argument |
| Amcache hive | `analyse shimcache --amcache` | Enriches Shimcache timelines |

Output formats include an ASCII table for the terminal, CSV, JSON, and a log-like format. Choose CSV or JSON for casework so that the result can be archived and re-read.

### A simple example

An analyst has a folder of EVTX files collected from a compromised workstation. They copy the folder into a working directory, hash it, and run `chainsaw hunt` with a Sigma rule directory and the supplied mapping file. They write CSV output into a separate results folder. They then run `chainsaw analyse gaps` on the same logs to look for record ID holes. Both outputs are leads. Each lead is verified in the original event record.

## 2. Technical internals

### Architecture and components

Chainsaw wraps a fast EVTX parser library in a rule engine and an output layer. The diagram shows the hunt path.

```mermaid
flowchart TD
  A["Working copy of artefacts"] --> B["Artefact identifier"]
  B --> C["EVTX parser or artefact parser"]
  C --> D["Document model"]
  D --> E["Sigma rules plus mapping"]
  D --> F["Chainsaw native rules"]
  D --> G["Search patterns and Tau expressions"]
  E --> H["Detection engine"]
  F --> H
  G --> I["Match list"]
  H --> I
  I --> J["Table CSV or JSON output"]
```

The artefact identifier decides whether an input is an EVTX file, a registry hive, a database, or an unknown file. A parser converts it into documents with named fields. Detection rules and search patterns are evaluated against those documents. Results are grouped by detection, so all matches for one rule appear together. The output layer renders the groups as a table, CSV, or JSON.

### Sigma mapping and rule loading

A Sigma rule refers to fields such as `Image` or `CommandLine`. An EVTX event stores its data in an EventData section whose element names vary by provider. The mapping file bridges the two. Chainsaw's repository includes `mappings/sigma-event-logs-all.yml`, which covers common event types including Sysmon process creation (event ID 1), network connection (3), image load (7), file creation (11), registry events (13), PowerShell script blocks (4104), process creation (4688), scheduled task creation (4698), and service creation (7045).

If a rule needs a field that the mapping does not define, the rule cannot match reliably. Extend the mapping for the environment under examination, and record the change. A rule count in the console, such as loaded rules and not-loaded rules, is a coverage indicator. A high not-loaded count should be investigated before drawing conclusions from an absence of alerts.

### Installation and dependencies

Download a pre-built binary from the releases page, or build from source with `cargo build --release`. Build with the release flag; the project warns that debug builds are much slower. Sigma rules and example EVTX files are no longer included as submodules in version 2, so clone them separately or download the all-in-one release archive. Chainsaw is also available as a Nix package.

Dependencies are limited to the binary and the rule and mapping files. Official documentation notes that some antivirus and endpoint detection products flag Chainsaw, often because example logs and rules contain malicious strings. Verify the download hash and run only in an authorised laboratory before raising an exception.

### Interface

Chainsaw uses subcommands. The main ones are `search`, `hunt`, `analyse`, and `dump`.

| Subcommand | Purpose | Typical arguments |
|---|---|---|
| `search` | Find strings, regular expressions, or Tau expressions | `<pattern>`, `-e`, `-t`, `--json`, `--from`, `--to` |
| `hunt` | Apply detection rules | `<rules>`, `-s`, `-m`, `-r`, `--level`, `--csv`, `--json` |
| `analyse shimcache` | Build an execution timeline from Shimcache | `<SHIMCACHE>`, `--regexfile`, `--amcache`, `--tspair` |
| `analyse srum` | Parse the SRUM database | `<SRUM_PATH>`, `--software` |
| `analyse gaps` | Detect record ID and time gaps in EVTX files | `[PATH]...`, `--min-time-gap-minutes`, `--no-time-gaps` |
| `dump` | Dump raw artefact content | artefact path and output options |

Check the installed version with `chainsaw --version` because flags changed between version 1 and version 2.

### Important options

| Option | Meaning | Forensic relevance |
|---|---|---|
| `-s, --sigma` | Directory of Sigma rules | Sets detection coverage |
| `-m, --mapping` | Mapping file | Decides which fields can match |
| `-r, --rule` | Additional native rules | Adds environment-specific detections |
| `--level` | Restrict to rule levels | Triage; reduces noise but hides context |
| `--status` | Restrict to rule statuses | Stable rules are more predictable |
| `--from` / `--to` | Time window | Limits scope to the incident period |
| `--json` / `--csv` | Machine-readable output | Required for archiving and correlation |
| `-o, --output` | Output path | Keep output outside evidence |
| `--skip-errors` | Continue after a read error | Useful for damaged logs; record every error |
| `--local` / `--timezone` | Timestamp display control | Must be recorded for interpretation |
| `--load-unknown` | Try to parse unidentified files | Can produce unreliable results |

### Evidence integrity behaviour

Chainsaw reads artefacts. It does not modify the EVTX files it parses. Analysis commands such as `analyse srum` read the SOFTWARE hive and SRUM database. `dump` writes extracted content to a chosen path, which must be outside the evidence tree.

Use a verified working copy. Record the hash of each input artefact, the binary version, the rule repository commit or date, the mapping file, and the exact command. A result file alone is not reproducible without those details.

## 3. Forensic analysis

### Observable evidence

A `hunt` result shows the detection name, timestamp, event ID, record ID, computer name, and event data fields. A `search` result shows the matching document and its source path. A `gaps` result shows candidate record ID holes or unusually long time gaps. Each of these is an observation produced by a defined rule or threshold.

The interpretation is separate. A detection named after a known tool does not prove that the tool was present. It proves that field values satisfied a rule. A record ID gap does not prove deletion; rotation and corruption are alternatives. Write both parts in the finding.

### Artifact creation and storage location

EVTX records are created by the Windows Event Log service and stored under `%SystemRoot%\System32\winevt\Logs`. Sysmon records depend on Sysmon being installed and configured; see [[Sysmon]] and [[Sysmon-Tool]]. SRUM is stored in `%SystemRoot%\System32\SRUDB.dat` with its table metadata in the SOFTWARE hive. Shimcache data lives in the SYSTEM hive.

Chainsaw does not create these artefacts. It reads them. The only files it creates are analytical output. Keep that distinction explicit in the case record.

### Supported and unsupported conclusions

Supported conclusions include which events matched which rules under the loaded rule set, which strings appeared in the supplied files, and where record ID or time anomalies exist under the chosen thresholds.

Unsupported conclusions include who performed an action, whether an alert was malicious, and whether a gap was intentional. Rule matching uses known patterns. Novel behaviour will not match. A tool that produces no alerts on a clean-looking log does not prove that the system was clean.

### Reliability and limitations

- Detection quality depends on the rule set, mapping, and rule status filters.
- The terminal table truncates long values unless `--full` is used. Never interpret truncated output.
- `--skip-errors` can hide damaged sections; always read the error list.
- Shimcache analysis depends on regex patterns and produces timestamps with uncertain meaning.
- SRUM parsing requires the matching SOFTWARE hive; without it the table names are unknown.
- Gap detection uses a configurable threshold, by default 30 minutes. A busy host may legitimately be quiet.

### Correlation

Use Chainsaw for rapid leads and [[EvtxECmd]] for complete field extraction. Feed selected events into a broader timeline with [[Plaso]] and [[Timesketch]]. Compare process creation events with network connections from [[Wireshark]] or [[Zeek]] and with memory processes from [[Volatility-3]]. Normalise timestamps first; see [[Timezones]].

### Alternative explanations

For an antivirus detection, alternatives include a security scan during installation, a test file, or a false positive signature. For a PowerShell script block alert, alternatives include administration scripts and software installers. For a time gap, alternatives include log rotation, a host shutdown, and retention limits. List the alternatives and say what additional evidence would resolve them.

## 4. Practical implementation

### Preparing an authorised workspace

Work only on a system and dataset for which permission exists. Keep evidence, working copies, results, and rules in separate folders. Validation status: NOT_TESTED; commands were checked against official documentation but not executed here.

```bash
mkdir -p /case/evidence /case/working /case/output/chainsaw /case/rules
cp -R ./collected-evtx/. /case/working/
sha256sum /case/working/*.evtx > /case/output/chainsaw/input-hashes.txt
git clone https://github.com/SigmaHQ/sigma /case/rules/sigma
```

The first line creates the directory layout. The copy places logs in the working area. `sha256sum` records input hashes. The clone obtains Sigma rules from the official repository. On an offline system, transfer an approved rule set instead of cloning.

### Running a hunt

```bash
chainsaw hunt /case/working \
  -s /case/rules/sigma/rules \
  -m /case/rules/chainsaw/mappings/sigma-event-logs-all.yml \
  --csv -o /case/output/chainsaw/hunt.csv \
  --skip-errors
```

`hunt` applies rules. `-s` selects the Sigma rule folder. `-m` supplies the mapping file. `--csv` and `-o` write machine-readable output outside the working copy. `--skip-errors` keeps the scan going when a record is damaged; the console error list must be archived. Expected output is a console banner, counts of loaded rules and artefacts, a per-group table, and the CSV file. Exact counts depend on the dataset and are not reproduced here.

### Running a search

```bash
chainsaw search -i -e 'powershell|cmd\.exe' /case/working \
  --json -o /case/output/chainsaw/search.json \
  --from '2026-01-01T00:00:00' --to '2026-01-02T00:00:00'
```

`-i` ignores case. `-e` supplies a regular expression. `--json` writes structured results. `--from` and `--to` limit the time window. Expected output is JSON objects containing matched events and their source file paths. A search result is a lead; it is not a detection.

### Checking for gaps

```bash
chainsaw analyse gaps /case/working \
  --min-time-gap-minutes 30 \
  --json -o /case/output/chainsaw/gaps.json
```

This command reports record ID holes and long quiet windows. The threshold is explicit and must be recorded. Re-run with `--no-time-gaps` to isolate record ID holes when a host is known to be quiet.

### Interpreting output

Illustrative CSV header fields, not captured output:

```text
timestamp,detections,count,Event.System.Provider,Event ID,Record ID,Computer,Event Data
```

A row is a match. The `detections` column may list more than one rule. Multiple rule matches on one event are still one event. Count unique event IDs and record IDs before reporting how many events were found.

### Common errors and troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| Zero rules loaded | Wrong `-s` path or empty rule folder | Verify the rule directory and re-run |
| Many rules not loaded | Missing mapping fields | Extend the mapping and document the change |
| "unable to identify file" | Unsupported artefact | Use `--load-unknown` only with a documented reason |
| Truncated table values | Default column width | Re-run with `--full` or use CSV |
| Antivirus alert on the binary | Heuristics or malicious strings in rules | Verify hash; run in an authorised lab |
| Gaps reported everywhere | Threshold too low for the host | Baseline the host and adjust with justification |

### Validation procedure

Re-run the same command with the same rule and mapping files and compare output hashes. Check that the loaded rule count matches the first run. Check a sample of detections against the source EVTX with [[Event-Log-Explorer]] or [[EvtxECmd]]. If the source event does not support the rule conclusion, record a false positive.

## 5. Advanced techniques

### Automating a triage sweep

```bash
#!/usr/bin/env bash
set -euo pipefail
RULES=/case/rules/sigma/rules
MAP=/case/rules/chainsaw/mappings/sigma-event-logs-all.yml
OUT=/case/output/chainsaw
for hostdir in /case/working/*/; do
  host=$(basename "$hostdir")
  chainsaw hunt "$hostdir" -s "$RULES" -m "$MAP" \
    --csv -o "$OUT/hunt-$host.csv" --skip-errors \
    > "$OUT/hunt-$host.log" 2>&1
done
sha256sum "$OUT"/* > "$OUT/sweep-hashes.txt"
```

The loop runs one hunt per collected host, keeps each log separate, and hashes all results at the end. It writes only to the output directory. Use it on an authorised collection. Validation status: NOT_TESTED.

### Large-scale processing

Chainsaw is fast enough for first-pass triage across many hosts. Use `--from` and `--to` to focus on the incident window. Store results per host so that a missing host is visible. Feed CSV results into [[Timesketch]] after normalising timestamps.

### Shimcache and SRUM analysis

`analyse shimcache` builds an execution timeline from the SYSTEM hive. Enrichment with Amcache and near timestamp pair detection can add insertion times, but those times remain uncertain. `analyse srum` needs the SOFTWARE hive because table identifiers are read from it rather than hardcoded. Record both hive hashes. Do not treat Shimcache timestamps as proof of program execution; see [[Timeline-Reconstruction]] for the broader method.

### Anti-forensic indicators

The `analyse gaps` command looks for record ID holes and long time gaps. A record ID hole inside one EVTX file, away from a rotation boundary, can indicate selective record deletion that does not trigger event ID 1102. This is a lead. Rotation, corruption, and incomplete collection are alternatives. Correlate with [[Log-Tampering-Indicators]] and [[Missing-Log-Analysis]].

### Research and rule development

Chainsaw supports custom rules and mappings. When developing a rule, build a synthetic test log in a laboratory, record the expected match, and keep the rule under version control. Never use private case data as a public rule fixture. The project's own contribution guidance makes the same point: only share data that may be made public.

## Related notes

- [[Hayabusa]] — Sigma-based timeline generation with correlation rules.
- [[EvtxECmd]] — complete EVTX field extraction and record recovery.
- [[Plaso]] — super timeline construction.
- [[Timesketch]] — collaborative timeline review.
- [[Sysmon-Tool]] — source of many matched events.
- [[Windows-Event-Logs]], [[Event-Correlation]], [[Log-Tampering-Indicators]].

## References

- [Chainsaw GitHub Repository](https://github.com/WithSecureOpenSource/chainsaw) — WithSecure OpenSource. Accessed 2026-11-27.
- [Chainsaw Wiki](https://github.com/WithSecureLabs/chainsaw/wiki) — WithSecure Labs. Accessed 2026-11-27.
- [SigmaHQ Sigma Rules](https://github.com/SigmaHQ/sigma) — SigmaHQ. Accessed 2026-11-27.
- [EVTX ATTACK SAMPLES](https://github.com/sbousseaden/EVTX-ATTACK-SAMPLES) — Samir Bousseaden. Accessed 2026-11-27.
- [MS-EVEN6 Specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-even6/) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006, historical guidance. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
