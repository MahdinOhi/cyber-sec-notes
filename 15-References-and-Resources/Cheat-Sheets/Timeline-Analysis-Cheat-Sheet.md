---
title: Timeline Analysis Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - forensics
  - timeline-analysis
  - cheat-sheet
  - super-timeline
url: https://github.com/log2timeline/plaso
related_modules:
  - 09-Digital-Forensics/Log-Analysis
  - 09-Digital-Forensics/Evidence-Collection
  - 09-Digital-Forensics/Forensics-Tools
---

# Timeline Analysis Cheat Sheet

> [!info]+ Key idea
>
> Timeline analysis places events from many sources on one time axis. The goal is to reconstruct what happened in order, while separating observed timestamps from your interpretation of them.

> [!warning]+ Scope of this note
>
> All commands are illustrative and were not executed in this environment. Use synthetic or authorized data only. A timeline is evidence work, so preserve the source and analyze a working copy.

---

## Topic and Purpose

Every file, log entry, registry key, and network record carries a time. Timeline analysis collects those times into a single ordered view called a super timeline. Investigators use it to answer questions such as when a file first appeared, which process ran before a connection, and whether an event repeats.

The purpose of this cheat sheet is to show the practical workflow. It covers source selection, timestamp collection, normalization, filtering, and reporting. It does not replace the deeper treatment of event reconstruction in `09-Digital-Forensics/Log-Analysis/` or the tool notes in `09-Digital-Forensics/Forensics-Tools/`.

A timeline is not a proof. It is an ordered set of observations. A file timestamp can be changed by an attacker, by a backup tool, or by a normal application. Always describe the source of a timestamp and state whether you trust it.

---

## Prerequisites

- A verified working copy of the evidence. Do not run timeline tools against the only copy.
- Written authorization and a defined time range for the investigation.
- Recorded time zones for the evidence host and the analyst workstation.
- Plaso, The Sleuth Kit, or another documented timeline tool installed in a lab.
- Enough disk space for extracted events and intermediate files.
- Basic knowledge of file systems, log formats, and the shell.

NIST SP 800-86 lists files, operating systems, network traffic, and applications as forensic data sources. All four can feed a timeline.

---

## Timestamp Basics

A timestamp is a recorded moment associated with an event. Common file timestamps on NTFS are created, modified, and changed. On Unix file systems the common set is access, modify, and change. The access time is often abbreviated atime, modify as mtime, and change as ctime. The ctime records metadata changes, not creation time. This distinction causes many mistakes.

UTC is the default reference for forensic work. UTC is the coordinated universal time scale. Local time depends on the configured time zone and daylight saving rules. Record the time zone of every source. Convert all values to UTC before merging them.

```mermaid
flowchart TD
  A["Select evidence sources"] --> B["Extract timestamps with trusted tools"]
  B --> C["Convert all times to UTC"]
  C --> D["Merge into one event list"]
  D --> E["Filter by case time range"]
  E --> F["Correlate events across sources"]
  F --> G["Write findings with source notes"]
```

The diagram shows the data flow. Conversion to UTC happens before merging. If you merge first, events from different zones appear in the wrong order.

---

## Commands and Syntax

### Simple file system timeline with The Sleuth Kit

```bash
fls -r -p -o 2048 /mnt/work/lab-disk-01.dd > /mnt/work/files-body.txt
```

`fls` lists file names recursively with `-r` and full paths with `-p`. The `-o` value is the partition offset in sectors from `mmls`. The output is a body file, a text format with pipe-separated fields including inode, timestamps, and path.

```bash
mactime -b /mnt/work/files-body.txt -d -z UTC > /mnt/work/files-timeline.csv
```

`mactime` converts a body file into a readable timeline. `-b` names the body file. `-d` requests CSV output. `-z UTC` sets the time zone. The result is a comma-separated list of events with one row per timestamp.

### Plaso super timeline

```bash
log2timeline.py /mnt/work/lab-case.plaso /mnt/work/lab-disk-01.dd
psort.py -o csv -w /mnt/work/lab-case.csv /mnt/work/lab-case.plaso
```

`log2timeline.py` extracts events from the evidence and stores them in a Plaso storage file. `psort.py` sorts the stored events and writes them out. `-o csv` selects the output format. `-w` names the output file. Check the installed version because command names and flags changed between releases.

### Filtering a timeline

```bash
psort.py -o l2tcsv /mnt/work/lab-case.plaso "date > '2026-11-01T00:00:00' and date < '2026-11-02T00:00:00'"
```

The quoted expression limits events to a one-day window in November 2026. The dates are synthetic and meant for a lab case. Filtering early reduces noise and makes correlation easier.

### Windows event log extraction

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; StartTime=(Get-Date '2026-11-01')} |
  Select-Object TimeCreated, Id, ProviderName, Message |
  Export-Csv -Path 'C:\lab\security-events.csv' -NoTypeInformation
```

This cmdlet reads the Security log from a defined start time and exports selected fields. Run it on a lab copy of the log, never on a live system you are trying to preserve.

---

## Output Format

A useful timeline row contains at least these fields.

| Field | Meaning |
|---|---|
| Timestamp | The observed time, converted to UTC |
| Source | File system, log, registry, or network capture |
| Event type | File modification, process start, logon, connection |
| Actor | User or process associated with the event |
| Path or identifier | File path, event ID, or socket |
| Description | Short factual statement |
| Confidence | High, medium, or low, with a reason |

Plaso output adds a parser name and a timestamp description. Keep those columns. They tell you where the value came from.

```text
2026-11-01T09:14:07Z,FILE,mtime,lab-user,/home/lab-user/notes.txt,file modified,HIGH
2026-11-01T09:15:22Z,NET,connection,lab-user,192.0.2.10:443,outbound connection,MEDIUM
```

The rows above are illustrative synthetic data. The address 192.0.2.10 belongs to documentation range TEST-NET-1 and is safe for examples.

---

## Common Errors

- Treating ctime as creation time. It is a metadata change time on many file systems.
- Mixing local time and UTC in one column.
- Forgetting that a copied file can inherit or reset timestamps.
- Trusting a single source when two sources tell different stories.
- Including every event in a report without filtering. Volume hides meaning.
- Recording an assumption as a fact. Write "consistent with" when you mean inference.
- Running tools against the original evidence and changing access times.
- Ignoring clock drift between systems.

---

## Troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| Timeline has duplicate events with different times | Same event parsed from two sources with different zones | Normalize to UTC and label each source |
| No events appear for a known file | Wrong partition offset or unsupported file system | Recheck `mmls` output and tool support |
| Events appear in the future | Host clock was wrong or time zone was applied twice | Record the anomaly and do not silently correct it |
| Plaso storage file will not open | Version mismatch between extraction and sorting tools | Use matching tool versions and record them |
| Log times disagree with file times | Different clocks or log forwarding delay | Document drift and avoid exact ordering claims |

When evidence conflicts, present both observations. Explain which source you consider more reliable and why.

---

## Security Considerations

- Analyze a working copy. Acquisition rules in [[Evidence-Acquisition-Cheat-Sheet]] still apply.
- Synthetic lab data keeps training work away from real personal information.
- Logs often contain user names, IP addresses, and message content. Restrict access to the timeline.
- A timeline can reveal behavior patterns. Treat it as sensitive even when it contains no passwords.
- Never claim an event proves intent. It shows order and association, not motive.
- Store tool versions in the report so another analyst can reproduce the result.

---

## Worked Example

Consider a lab case with one host named `lab-vm-01`. The question is whether a file appeared before or after an administrator logged on. The analyst has a disk image, a copy of the authentication log, and a memory image. All three were acquired from a machine the analyst owns.

The analyst first extracts file system events from the working copy with `fls` and `mactime`. The output shows that `/home/lab-user/report.txt` has a modify time of 2026-11-01T09:14:07Z. The authentication log shows a successful logon at 09:13:50Z from documentation address 192.0.2.10. The memory image shows a process start at 09:13:55Z for a text editor.

Reading the three sources together suggests that the administrator logged on, started the editor, and then the file was modified. That is an inference. It rests on three assumptions. The host clock must be reasonably accurate. All three sources should use the same time zone convention. The file timestamp must not have been deliberately changed.

The analyst writes the observation and the inference in separate sentences. The observation is that the log entry precedes the file modification by 17 seconds. The inference is that the logon session is associated with the file change. The report labels the second statement as an assessment with medium confidence. It also records that no independent clock source was available in the lab.

A super timeline becomes useful when more sources are added. A proxy log might show a download at 09:13:40Z. A shell history might show a command at 09:14:00Z. Each new source either strengthens the sequence or reveals a conflict. Conflicts are valuable because they point to clock drift, forwarded logs, or deliberate timestamp changes.

The analyst keeps the raw outputs from every tool. The CSV is only a view. If a colleague questions a row, the analyst can point to the exact command and the original file that produced it.

---

## Quality Checklist

Before you publish a timeline, work through this list.

- Every timestamp carries a time zone or is explicitly marked as UTC.
- The source of each event is named in the row, not just in the report introduction.
- Tool names and versions are recorded so the result can be reproduced.
- The source evidence hash is recorded and still matches.
- Assumptions about clock drift are written down.
- Observations and interpretations are in separate statements.
- Filtering criteria are stated, including the time window and any keyword.
- Empty results are reported as empty rather than silently omitted.
- Any event used as a key finding has been checked against a second source where possible.
- Synthetic lab data is labeled so it cannot be mistaken for a real case.

A checklist does not guarantee correctness. It reduces the chance of a basic mistake that a reviewer will notice immediately.

---

## Common Questions

Why not sort only by file modification time? Because different sources record different events. A log entry has no modification time. A process start appears in memory, not in a directory entry. A single-column view discards most of the case.

Why keep events that look irrelevant? Because relevance changes as the case develops. An event that seems noise today can explain a gap tomorrow. Keep the full extraction and apply filters to a copy of it.

Can a timestamp be trusted after a file was copied? Only if you know what the copy tool did. Some tools preserve source times, some set the current time, and some set only one of several timestamps. Record the tool before you interpret a copied file.

---

## Related Notes

- [[Evidence-Acquisition-Cheat-Sheet]] for the source of the evidence.
- [[Disk-Analysis-Cheat-Sheet]] for file system context.
- [[PCAP-Analysis-Cheat-Sheet]] for network events.
- [[Python-Log-Parser]] for scripted extraction of simple log formats.
- Path text: `09-Digital-Forensics/Log-Analysis/`, `09-Digital-Forensics/Forensics-Tools/`.

---

## References

- Plaso project, super timeline framework, official GitHub repository. https://github.com/log2timeline/plaso — Accessed 2026-11-27.
- The Sleuth Kit and Autopsy, official project site. https://www.sleuthkit.org/ — Accessed 2026-11-27.
- NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response, August 2006. https://csrc.nist.gov/pubs/sp/800/86/final — Accessed 2026-11-27.
- Plaso documentation site. https://plaso.readthedocs.io/ — status REVIEW_REQUIRED, not fetched during this pass.
- RFC 3227, Guidelines for Evidence Collection and Archiving. https://datatracker.ietf.org/doc/html/rfc3227 — Accessed 2026-11-27.
