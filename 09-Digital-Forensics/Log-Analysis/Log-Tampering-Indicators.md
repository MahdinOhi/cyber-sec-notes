---
title: Log Tampering Indicators
aliases:
  - Log Manipulation Detection
  - Anti-Forensic Log Indicators
tags:
  - digital-forensics
  - log-analysis
  - anti-forensics
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Analysis and Correlation
---

# Log Tampering Indicators

> [!info]+ Key idea
>
> Log tampering leaves indicators such as gaps, time discontinuities, and conflicting copies. An indicator is a lead. It does not prove that tampering occurred.

## 1. Fundamentals

### What log tampering is

Log tampering is any action that changes, deletes, disables, or falsifies log evidence. An attacker may clear a log, edit lines, stop a service, or change a filter. An administrator may do the same by mistake. An investigator must separate the action from the intent.

Tampering differs from normal log behavior. Rotation renames files. Vacuuming removes old journal entries. A size limit overwrites old events. These are expected actions. Tampering is an unexpected change that defeats the record.

### Why indicators matter

Logs are often the only independent record of an intrusion. An attacker who controls a host can edit local logs. Indicators help an investigator decide whether to trust a source. A collector copy may survive when the local file does not.

### Terminology

A gap is a missing range of time. A discontinuity is a jump in record identifiers or timestamps. An inconsistency is a conflict between two sources. Anti-forensics is the practice of hiding evidence. A clear operation removes records. A filter change reduces which events are written.

### A simple example

A Security log contains event 1102, which records that the audit log was cleared. Microsoft notes that an administrator normally has no reason to clear the Security log. The event is an indicator. It does not prove who cleared the log or why.

> [!warning]+ Do not teach destruction
>
> This note describes indicators for detection. It does not provide instructions to alter evidence. Never modify original evidence in a case.

## 2. Technical Internals

### How logs can be altered

An attacker with sufficient privileges may edit a text file, stop a logging service, delete a file, clear an event log channel, disable audit policy, change a filter, or alter a clock. Each action produces different indicators. A text edit may leave formatting changes. A clear may produce a clear event. A filter change may leave a configuration record.

### Indicator categories

| Category | Indicator | Possible benign cause |
|---|---|---|
| Missing records | Gap in timestamps | Rotation or retention |
| Sequence | Jump in record identifiers | Log reset or new file |
| Time | Clock step | Time synchronization correction |
| Format | Changed line format | Software upgrade |
| Conflict | Collector has events local log lacks | Delivery loss |
| Configuration | Filter or policy changed | Planned change |
| Service | Logging service stopped | Maintenance |

Every indicator has a benign explanation. Collect configuration and change records before concluding.

### Technical checks

Check file modification times against the last event time. A file modified after its last record may have been edited. Check record identifier sequences for jumps. Check timestamps for backward steps. Check the number of events per hour for a sudden drop. Compare local and collector copies.

```mermaid
flowchart TD
  A["Collect multiple log sources"] --> B["Check record sequences"]
  B --> C["Check timestamp continuity"]
  C --> D["Compare local and collector copies"]
  D --> E["Review configuration history"]
  E --> F{"Indicator found"}
  F -->|Yes| G["Form hypothesis and test alternatives"]
  F -->|No| H["Record no indicator observed"]
  G --> I["Report with confidence label"]
```

The diagram shows a check sequence. An indicator leads to a hypothesis. The hypothesis is tested against alternatives. The report states confidence.

### Integrity limits

A hash supports integrity of a copy. It does not prove that the source log was accurate when written. A matching hash between local and collector copies means both match, not that both are truthful. State this limit in reports.

## 3. Forensic Analysis

### Supported and unsupported conclusions

An indicator supports a statement about a discrepancy. It does not prove tampering. It does not identify an actor. A clear event names an account, but the account may have been compromised. A gap may be a configuration choice.

### Alternative explanations

Always list alternatives. A missing record may be rotation. A clock step may be a time synchronization correction. A format change may be an upgrade. A service stop may be maintenance. Ask the owner and check change records.

### Recovery method

Collect local logs, collector copies, configuration files, and change records. Normalize and compare. Document each discrepancy with times. Do not modify sources. Work on copies.

### Reliability and limitations

Indicators are more reliable when multiple sources agree. A single gap is weak. A gap plus a clear event plus a collector mismatch is strong. Confidence grows with independent sources.

### Correlation

Use `[[Event-Correlation]]` joins to compare sources. Use `[[Timeline-Reconstruction-Logs]]` to see time discontinuities. Use `[[Missing-Log-Analysis]]` for gaps.

## 4. Practical Implementation

### Checking sequence gaps

```python
def sequence_gaps(rows, field):
    values = []
    for row in rows:
        try:
            values.append(int(row[field]))
        except (ValueError, KeyError):
            continue
    gaps = []
    for previous, current in zip(values, values[1:]):
        if current > previous + 1:
            gaps.append((previous, current))
    return gaps
```

The function compares consecutive numeric values. It returns pairs where a jump occurs. Expected output is a list of gaps. Interpretation: a jump may be a rotation boundary. Check file boundaries before calling tampering. Validation status: NOT_TESTED.

### Checking timestamp order

```python
from datetime import datetime

def backward_steps(rows):
    steps = []
    previous = None
    for row in rows:
        if not row.get('time_utc'):
            continue
        current = datetime.fromisoformat(row['time_utc'])
        if previous and current < previous:
            steps.append((previous, current))
        previous = current
    return steps
```

The function finds rows where time moves backward. Expected output is a list of pairs. Interpretation: a backward step may be clock correction. Check time synchronization records. Validation status: NOT_TESTED.

### Comparing copies

```python
def compare_sources(local_rows, collector_rows, key):
    local = {row[key] for row in local_rows if row.get(key)}
    collector = {row[key] for row in collector_rows if row.get(key)}
    return {
        'only_local': len(local - collector),
        'only_collector': len(collector - local),
        'shared': len(local & collector),
    }
```

The function builds sets of keys and compares them. Expected output is a dictionary of counts. Interpretation: events only in the collector may be missing locally. Events only local may not have been forwarded. Validation status: NOT_TESTED.

### JSON output

```python
import json

def write_jsonl(rows, output_path):
    with open(output_path, 'w', encoding='utf-8') as handle:
        for row in rows:
            handle.write(json.dumps(row, sort_keys=True) + '\n')
```

JSON Lines keeps indicator details for review. Keep the output separate from source evidence.

## 5. Advanced Topics

### Verified indicator events

Event 1102 records that the Security audit log was cleared. Microsoft documents it and recommends investigation. Sysmon event 4 records a service state change. Sysmon event 2 records a file creation time change. Verify identifiers for the target version before reporting.

### Clock manipulation

A clock change creates discontinuities. Compare event time with receipt time. A constant offset suggests misconfiguration. A sudden step suggests intervention. Check time synchronization logs.

### Selective deletion

An attacker may delete only certain events. Counts by event type reveal the pattern. A log with successes but no failures may be edited. Check audit policy first. A policy that records only successes explains the gap.

### Cloud tampering

A provider trail disabled or deleted is an indicator. An immutable bucket resists deletion. Compare exports taken at different times. See `[[Cloud-Audit-Logs]]`.

### Reporting indicators

State the observation, the alternative explanations, and the confidence. Do not label an indicator as proof. A strong case combines several independent indicators.

## Common mistakes to avoid

Do not equate a gap with tampering. Do not ignore rotation and retention. Do not claim a hash proves authenticity. Do not identify an actor from a clear event alone. Do not modify original evidence.

## Summary

Log tampering indicators include gaps, sequence jumps, time discontinuities, format changes, and source conflicts. Each has benign explanations. Compare local and collector copies. Check configuration and change records. Report observations and alternatives with confidence. Absence of an indicator does not prove that logs are trustworthy.

## References

- [Event 1102 — The audit log was cleared](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-1102) — Microsoft. Accessed 2026-11-27.
- [Sysmon documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-92, Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [python-evtx parser](https://github.com/williballenthin/python-evtx) — Willi Ballenthin. Apache License 2.0. Accessed 2026-11-27.
