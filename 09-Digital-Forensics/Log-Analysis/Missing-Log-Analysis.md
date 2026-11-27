---
title: Missing Log Analysis
aliases:
  - Log Gap Analysis
  - Absence of Evidence
tags:
  - digital-forensics
  - log-analysis
  - limitations
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Analysis and Correlation
---

# Missing Log Analysis

> [!info]+ Key idea
>
> A missing log record is a gap, not proof that an action did not occur. An investigator must explain the gap before drawing conclusions from it.

## 1. Fundamentals

### What missing log analysis is

Missing log analysis is the study of gaps in log coverage. A gap may be a period with no records. It may be a source that never produced records. It may be a record type that was not enabled. The goal is to understand why the evidence is absent.

This topic is central to forensic reasoning. Absence of a log event does not prove an action did not occur. A log is a record by a system, not a perfect witness. An investigator who treats absence as proof makes a serious error.

### Why gaps matter

A gap affects conclusions. A finding that says no logon occurred is weak if the logon audit policy was disabled. A finding that says no connection occurred is weak if the firewall logged only denied traffic. Gaps define the limits of a report.

Gaps are also leads. A host that stops reporting may be offline or compromised. A collector that stops receiving may have a network problem. A gap during an incident window deserves attention.

### Terminology

Coverage is the set of events a source is configured to record. A gap is a period or category with no records. A retention limit removes old records. A filter excludes events. A reporting gap is a source that stops sending. An inference is a conclusion drawn from limited evidence.

### A simple example

A host has no failed logon records for a day. An investigator might say no failures occurred. That conclusion is unsupported. The audit policy may have been set to success only. The log may have wrapped. The collector may have dropped records. State the gap first.

> [!important]+ The core rule
>
> Absence of a log event does not prove an action did not occur. State gaps as uncertainty. Do not convert absence into a negative finding.

## 2. Technical Internals

### Causes of missing records

- Logging was disabled by policy or by an attacker.
- The audit subcategory did not cover the event.
- A filter excluded the event at the host or collector.
- Rotation removed the file.
- A size limit overwrote old records.
- Transport failed and messages were lost.
- The host was off or the service was stopped.
- The source wrote to a different location.
- The event was cached and never reached the collector.
- The record was deleted.

Each cause has a different indicator. Configuration review separates them.

### Coverage mapping

An investigator should build a coverage table. Rows are sources. Columns are event types and time ranges. Fill each cell with present, absent expected, or absent explained. This makes gaps visible.

| Source | Logons | Process creation | Network flows | Incident window |
|---|---|---|---|---|
| Host Security log | Present | Present | Not collected | 08:00 to 10:00 |
| Firewall collector | Not applicable | Not applicable | Present | 08:00 to 10:00 |
| DNS resolver | Not applicable | Not applicable | Present | 08:30 to 09:30 only |

The table shows that DNS coverage starts at 08:30. A query at 08:20 would not appear. State that limit.

```mermaid
flowchart TD
  A["Logs are missing"] --> B{"Was logging enabled"}
  B -->|No| C["Configuration gap"]
  B -->|Yes| D{"Did transport deliver"}
  D -->|No| E["Transport or collector gap"]
  D -->|Yes| F{"Did retention remove records"}
  F -->|Yes| G["Retention gap"]
  F -->|No| H["Investigate possible deletion"]
  H --> I["Compare independent sources"]
```

The diagram shows a decision path. Configuration is checked before tampering. This prevents false conclusions.

### Policy and configuration review

Check audit policy on Windows. Check rsyslog rules and journald storage mode on Linux. Check subscription queries on a collector. Check provider logging settings in cloud. Record each setting with the case notes. A configuration that explains a gap is a limitation.

### Retention and rotation

Rotation renames files. Retention deletes them. A size limit overwrites them. Collect the configuration. Ask for backups. A log in a backup may fill the gap. Document the request and the result.

## 3. Forensic Analysis

### Observable evidence

The investigator observes an absence. Absence is not an artifact in itself. It becomes meaningful only when compared with an expectation. The expectation comes from configuration or from normal volume.

### Artifact creation and storage

No record is created. The investigator documents the query that established absence. Record the source, the time range, the search terms, and the result. This makes the negative observation repeatable.

### Recovery method

Check backups. Check collector copies. Check secondary sources. A host log may be missing while a network log survives. A local file may be gone while a forwarded copy exists. Ask the owner for exports taken earlier.

### Supported and unsupported conclusions

A gap supports the statement that no records were found in the searched source. It does not prove that no event occurred. It does not prove that tampering occurred. A negative finding must be phrased narrowly.

### Alternative explanations

List every plausible cause. Policy, transport, retention, and deletion are common. A source that never collected that event type is also common. State which alternatives were tested.

### Reliability and limitations

A negative observation is weaker than a positive one. A positive record proves that a source wrote something. A missing record has many causes. Confidence in a negative finding is usually low.

### Correlation

Use independent sources to reduce uncertainty. A firewall flow with no host log still supports network activity. A host process event with no firewall log supports local activity. See `[[Event-Correlation]]`.

## 4. Practical Implementation

### Documenting absence

```python
def record_negative(source, time_range, query, result_count, notes):
    return {
        'source': source,
        'time_range': time_range,
        'query': query,
        'result_count': result_count,
        'notes': notes,
        'conclusion': 'no records found in this source',
    }
```

The function returns a structured negative observation. Expected output is a dictionary. Interpretation: the conclusion is narrow by design. It does not say that no event occurred. Validation status: NOT_TESTED.

### Coverage comparison

```python
def coverage_by_hour(rows, expected_hours):
    seen = set()
    for row in rows:
        value = row.get('time_utc', '')
        if value:
            seen.add(value[:13])
    return sorted(set(expected_hours) - seen)
```

The function returns hours with no records. `expected_hours` is a list of hour strings. Expected output is a sorted list. Interpretation: an empty hour is a gap. Check configuration before calling it tampering. Validation status: NOT_TESTED.

### Checking configuration

```powershell
# Check effective Windows audit policy in a lab
auditpol /get /category:*
```

The command is read only. Expected output is a table of audit categories and settings. Interpret it to learn which events can appear. Use the output with the case notes.

```bash
# Show journal storage mode on a Linux lab host
grep -i '^Storage' /etc/systemd/journald.conf
```

`grep` finds the storage setting. Expected output is a line such as `Storage=auto`. Interpret it to decide whether the journal survives reboot.

### JSON output

```python
import json

def write_jsonl(rows, output_path):
    with open(output_path, 'w', encoding='utf-8') as handle:
        for row in rows:
            handle.write(json.dumps(row, sort_keys=True) + '\n')
```

JSON Lines keeps negative observations with the positive ones. Keep them in a working directory.

## 5. Advanced Topics

### Reporting negative findings

Use careful wording. Say that the searched source contained no records for the event in the window. Add that the audit policy was enabled, if verified. Add that no collector copy was found. Then state that the evidence does not support the claim, not that the claim is false.

### Multiple independent sources

A negative finding is stronger when several sources agree. No host log, no collector copy, and no network record together support a stronger statement. Each source must be checked. State which sources were searched.

### Cloud gaps

A provider log may not cover data events. A region may not have been queried. A trail may have been disabled. See `[[Cloud-Audit-Logs]]`. State the configuration in the report.

### Anti-forensic gaps

A gap with a known configuration is a limitation. A gap that contradicts configuration is a lead. A clear event plus a gap is stronger. See `[[Log-Tampering-Indicators]]`.

### Research and validation

Read configuration documentation for each source. Test the search that established absence on a synthetic positive sample. A search that cannot find known records is invalid. Record the validation.

## Common mistakes to avoid

Do not say no event occurred. Do not say tampering occurred from a gap alone. Do not skip configuration review. Do not ignore backups and collector copies. Do not use the word proof for a negative finding.

## Summary

Missing log analysis explains gaps before drawing conclusions. A gap may come from policy, filters, retention, transport, or deletion. Document the search that established absence. Use independent sources to reduce uncertainty. Absence of a log event does not prove an action did not occur.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [NIST SP 800-92, Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
- [Event 1102 — The audit log was cleared](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-1102) — Microsoft. Accessed 2026-11-27.
- [journald.conf documentation](https://www.freedesktop.org/software/systemd/man/latest/journald.conf.html) — freedesktop.org. Accessed 2026-11-27.
- [RFC 3164 — The BSD syslog Protocol](https://www.rfc-editor.org/rfc/rfc3164) — IETF. August 2003. Accessed 2026-11-27.
