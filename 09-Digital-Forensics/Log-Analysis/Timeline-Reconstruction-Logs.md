---
title: Timeline Reconstruction from Logs
aliases:
  - Log Timeline Analysis
  - Event Timeline Reconstruction
tags:
  - digital-forensics
  - log-analysis
  - timeline
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Analysis and Correlation
---

# Timeline Reconstruction from Logs

> [!info]+ Key idea
>
> A log timeline places events from many sources in time order. It shows sequence, not certainty. Every event needs a timezone, a clock confidence, and a source label.

## 1. Fundamentals

### What a log timeline is

A log timeline is an ordered list of events. Each row carries a normalized time, a source, an event type, and key fields. The timeline may include Linux syslog lines, Windows events, firewall records, and application logs. The goal is to see the order of events across sources.

A timeline is derived evidence. It is not the original evidence. An investigator must keep the source records and document the parsing rules.

### Why timelines matter

An investigation often begins with questions about order. Did the login happen before the firewall flow? Did a file appear before a process started? A timeline answers these questions. It also exposes gaps. A two hour gap in a busy log may show that logging stopped.

Timelines support hypothesis testing. An investigator forms a hypothesis, checks the timeline, and revises it. See `03-Forensics-Fundamentals/` for scientific method concepts.

### Terminology

A timestamp is a time value attached to an event. Normalization means converting timestamps to a common timezone and format. Clock drift is the difference between a host clock and true time. An event key is a value used to join records. Confidence is a label for how much trust an investigator places in a time value.

### A simple example

| Time UTC | Source | Event | Confidence |
|---|---|---|---|
| 09:14:22 | Linux auth.log | SSH public key accepted | High |
| 09:14:25 | Firewall | Allowed flow to 198.51.100.10 | Medium |
| 09:14:31 | Windows Security | Process created | High |
| 09:15:02 | Web server | GET /export | Medium |

The table is a small timeline. The confidence column reflects clock synchronization. A high value means the host used a trusted time source. A medium value means the source was not verified.

> [!important]+ Order is not causation
>
> An event that appears first did not necessarily cause the next event. A timeline supports sequence. Causation requires more evidence.

## 2. Technical Internals

### Timestamp types

Sources carry different timestamp forms. Syslog lines use a month, day, and time with no year. Windows events use UTC with fractional seconds. Web logs use a day/month/year format with an offset. Auditd uses epoch seconds with milliseconds. Cloud logs use ISO 8601 with a timezone.

An investigator must recognize each form. A parser that assumes one form will misread others. Keep the raw timestamp in the timeline.

### Normalization procedure

1. Identify the timezone of each source.
2. Convert each timestamp to Coordinated Universal Time.
3. Preserve the raw timestamp in a separate column.
4. Record the conversion rule in the case notes.
5. Sort by normalized time.
6. Use a secondary sort key such as record identifier.

A secondary sort key matters when two events share a timestamp. A record identifier gives a stable order within one log. Across sources, no such key exists. State that uncertainty.

### Clock confidence

Assign a confidence label to each source. High means the host used a synchronized time source. Medium means the timezone is known but synchronization is unverified. Low means the clock or timezone is unknown. A timeline can mix confidence levels. Filter by confidence before drawing conclusions.

### Data model

A common timeline schema helps. Use columns for normalized time, raw time, source, event type, host, user, address, process, description, and confidence. Add columns as needed. Keep the same schema for all sources. A varying schema breaks sorting and joins.

```mermaid
flowchart TD
  A["Collect logs from sources"] --> B["Identify timestamp format and timezone"]
  B --> C["Normalize to UTC"]
  C --> D["Map fields to common schema"]
  D --> E["Assign clock confidence"]
  E --> F["Sort by time and secondary key"]
  F --> G["Timeline CSV or JSON"]
  G --> H["Analyze sequences and gaps"]
```

The diagram shows the normalization pipeline. Each step changes the data. Keep the source logs for verification.

### Super timelines

A super timeline combines file system metadata, registry data, memory artifacts, and logs. Tools such as Plaso build them. A log timeline is a subset. A super timeline gives more context. See `05-File-System-Analysis/` for file timestamps. Avoid duplicating those explanations here.

## 3. Forensic Analysis

### Observable evidence

The investigator observes the ordered list. Useful observations include a burst of events, a gap, a repeated action, and a sequence across sources. Each observation is separate from interpretation.

### Artifact creation and storage

The timeline is created by a parser. The parser reads source files and writes derived output. A parser bug creates a false order. Validate with samples. Keep the parser version in the case notes.

### Recovery method

Collect all relevant logs. Normalize fields. Build the timeline. Review rejected rows. Check for duplicate events. A collector and a host may hold the same event. Mark duplicates rather than deleting them. A duplicate may be the only surviving copy.

### Supported and unsupported conclusions

A timeline supports statements about order. It does not prove causation. It does not prove that missing events did not occur. It does not prove that the normalized time is correct. Confidence labels communicate these limits.

### Alternative explanations

Two events close in time may be unrelated. A gap may be logging policy. A duplicate may be forwarding. State alternatives.

### Reliability and limitations

Timelines depend on clock accuracy. A host that is five minutes fast distorts the order. A source with no year needs inference. A parser that drops fields loses context. Validate and document.

### Correlation

A timeline is the basis for correlation. Join events by user, address, process, and session. See `[[Event-Correlation]]`.

## 4. Practical Implementation

### Command-line construction

```bash
# Merge two normalized CSV timelines and sort by the first column
tail -n +2 auth_timeline.csv > merged.csv
tail -n +2 fw_timeline.csv >> merged.csv
sort -t, -k1,1 merged.csv > sorted_merged.csv
```

`tail -n +2` skips headers. `sort` orders by the first field. Expected output is a combined file. Limitation: fields must share a schema. Validation status: NOT_TESTED.

### Python timeline builder

```python
import csv
from datetime import datetime, timezone


SCHEMA = ['time_utc', 'raw_time', 'source', 'event_type',
          'host', 'user', 'address', 'process',
          'description', 'confidence']


def add_rows(rows, path, source, time_field, confidence):
    with open(path, 'r', encoding='utf-8', errors='replace') as handle:
        for record in csv.DictReader(handle):
            raw = record.get(time_field, '')
            rows.append({
                'time_utc': normalize(raw),
                'raw_time': raw,
                'source': source,
                'event_type': record.get('event_type', ''),
                'host': record.get('host', ''),
                'user': record.get('user', ''),
                'address': record.get('address', ''),
                'process': record.get('process', ''),
                'description': record.get('description', ''),
                'confidence': confidence,
            })


def normalize(raw):
    try:
        return datetime.fromisoformat(
            raw.replace('Z', '+00:00')).astimezone(timezone.utc).isoformat()
    except ValueError:
        return ''


def write_timeline(rows, output_path):
    rows.sort(key=lambda r: (r['time_utc'], r['source']))
    with open(output_path, 'w', newline='', encoding='utf-8') as handle:
        writer = csv.DictWriter(handle, fieldnames=SCHEMA)
        writer.writeheader()
        writer.writerows(rows)
    return len(rows)
```

Objective: merge normalized event files into one sorted timeline. Dependencies: Python 3 standard library. Installation: none. Structure: `add_rows` reads a CSV and maps fields. `normalize` converts ISO 8601 to UTC. `write_timeline` sorts and writes. Execution: call `add_rows` for each source, then `write_timeline`. Expected output: a row count. Interpretation: rows with an empty time need manual review. Limitations: input files must already carry a common set of fields. Validation status: NOT_TESTED.

### Gap detection

```python
from datetime import datetime

def find_gaps(rows, threshold_seconds):
    gaps = []
    previous = None
    for row in rows:
        if not row['time_utc']:
            continue
        current = datetime.fromisoformat(row['time_utc'])
        if previous and (current - previous).total_seconds() > threshold_seconds:
            gaps.append((previous, current))
        previous = current
    return gaps
```

The function returns pairs of times separated by more than a threshold. Expected output is a list of gaps. A gap is a lead. Check logging policy before calling it tampering. Validation status: NOT_TESTED.

### JSON output

```python
import json

def write_jsonl(rows, output_path):
    with open(output_path, 'w', encoding='utf-8') as handle:
        for row in rows:
            handle.write(json.dumps(row, sort_keys=True) + '\n')
```

JSON Lines keeps the timeline in a form that indexing tools accept. Keep source files separate.

## 5. Advanced Topics

### Automation and reproducibility

A timeline builder should be repeatable. Store the script, the source hashes, and the configuration. A later analyst should reproduce the same timeline. Version the parser with the case.

### Cross-source confidence

Do not average confidence values. A low confidence event stays low even beside high confidence events. Filter by confidence for each question. A conclusion based only on low confidence events should be labeled weak.

### Anti-forensic indicators

A gap in a high volume log is a lead. A cluster of events with identical timestamps may show clock manipulation. See `[[Log-Tampering-Indicators]]`.

### Large-scale processing

Large timelines need an index. Stream parsing avoids memory limits. Split by day or by host. Keep a master timeline for overview. Use filtered views for analysis.

### Research and validation

Read tool documentation for timeline formats. Validate parsers on synthetic data. Record validation results. An unvalidated timeline is preliminary.

## Common mistakes to avoid

Do not discard the raw timestamp. Do not use local time in a mixed timeline. Do not delete duplicates without recording them. Do not treat order as causation. Do not ignore rejected rows.

## Summary

A log timeline orders normalized events from many sources. Convert times to UTC, map fields to a common schema, and assign a clock confidence. Keep raw timestamps and rejected rows. A timeline supports sequence, not causation. Absence of an event does not prove that no action occurred.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [NIST SP 800-92, Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
- [Plaso documentation](https://plaso.readthedocs.io/) — Plaso Project. Accessed 2026-11-27.
- [Python datetime documentation](https://docs.python.org/3/library/datetime.html) — Python Software Foundation. Accessed 2026-11-27.
- [RFC 3339 — Date and Time on the Internet](https://www.rfc-editor.org/rfc/rfc3339) — IETF. July 2002. Accessed 2026-11-27.
