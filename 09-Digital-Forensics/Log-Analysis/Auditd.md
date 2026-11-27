---
title: Auditd
aliases:
  - Linux Audit Daemon
  - auditd Log Analysis
tags:
  - digital-forensics
  - log-analysis
  - linux
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Log Sources
---

# Auditd

> [!info]+ Key idea
>
> auditd is the Linux audit daemon. It records system calls, file access, and administrative actions in structured records. It can show which process opened a file. Its coverage depends on rules loaded at the time.

## 1. Fundamentals

### What auditd is

The Linux audit framework provides a system call audit trail. The daemon `auditd` writes records from the kernel to `/var/log/audit/audit.log`. Rules define what to record. A rule may watch a file, a directory, or a system call. Records carry a timestamp, an event identifier, a process identifier, a user identifier, and fields specific to the event.

Auditd differs from syslog. Syslog records messages that programs choose to send. Auditd records kernel observed events that match rules. This makes auditd stronger for file access and system calls.

### Why auditd matters

Auditd can answer questions that other logs cannot. Which process read a sensitive file? Which process changed a configuration? Which user executed a command? A shell history can be edited. An audit record written by the kernel is harder to alter.

Auditd also supports compliance requirements. Many standards expect an audit trail for privileged actions. An investigator can use those records during an incident.

### Terminology

A rule is a condition that selects events. A watch monitors a file or directory. A syscall rule monitors a system call. An event identifier groups records from one event. A record type is a string such as `SYSCALL`, `PATH`, or `USER_AUTH`. A login identifier, abbreviated `auid`, is a login user identifier preserved across privilege changes. A subject is the process that caused the event.

### A simple example

```text
type=SYSCALL msg=audit(1764218062.123:1842): arch=c000003e syscall=2 success=yes exit=3 a0=... pid=1842 uid=0 auid=1000 exe="/usr/bin/cat" comm="cat"
type=PATH msg=audit(1764218062.123:1842): item=0 name="/etc/shadow" inode=12345
```

Two records share the event identifier `1842`. The first is a `SYSCALL` record. The second is a `PATH` record. Together they show that a process opened `/etc/shadow`. The `auid` field shows the login user as 1000. The `uid` field shows the effective user as root. The observation is a kernel record. It does not prove who typed the command.

> [!warning]+ Rules define coverage
>
> Auditd records only what the loaded rules select. A file with no rule produces no access record. Check the rules before calling a gap suspicious.

## 2. Technical Internals

### Architecture

The kernel audit subsystem collects events. The `auditd` daemon reads them from the kernel and writes them to disk. Rules are loaded with `auditctl` or stored in `/etc/audit/rules.d/`. The daemon can send records to a remote collector with `audispd` plugins.

```mermaid
flowchart TD
  K["Kernel audit subsystem"] --> A["auditd daemon"]
  R["Rules in /etc/audit/rules.d"] --> K
  A --> L["/var/log/audit/audit.log"]
  A --> N["Remote audit collector"]
  L --> X["Parser groups records by event identifier"]
  N --> X
  X --> T["Correlated timeline"]
```

The diagram shows rules feeding the kernel. The daemon writes records locally and remotely. The parser groups records by event identifier. A remote copy may survive local tampering.

### Record structure and grouping

A single event may produce many records. A `SYSCALL` record carries the process and user context. A `PATH` record names a file. A `CWD` record names the working directory. A `EXECVE` record lists arguments. All records share an event identifier in the form `timestamp:serial`. An investigator must group records before interpreting them. A `PATH` record alone does not name the process.

### Rule types

A filesystem watch uses a path and permissions such as `r`, `w`, `x`, or `a`. A syscall rule names a system call such as `openat` or `execve`. A rule may filter by user, by architecture, or by success. A rule may add a key string for identification. Keys help an investigator find related events.

```bash
# Watch a file for writes with a key in an authorized lab
auditctl -w /etc/passwd -p wa -k identity_change
```

The flag `-w` names a path. `-p wa` selects write and attribute changes. `-k` assigns a key. Expected output is a confirmation. This command changes the audit configuration. Use it in a lab only and record the change.

### Log rotation and retention

Auditd rotates its own log. The configuration in `auditd.conf` sets file size and rotation count. A busy host may fill the log. The daemon can be configured to halt the system when the audit log is full. An investigator should collect all rotated files.

### Timestamps

Audit records use epoch time with milliseconds. The `msg=audit(1764218062.123:1842)` field carries seconds and milliseconds. Convert to UTC during parsing. Preserve the raw value. A clock change affects the realtime value. Some records carry a monotonic clock value.

## 3. Forensic Analysis

### Observable evidence

The investigator observes groups of records. Useful patterns include a watch event on a sensitive file, a command execution with arguments, a change to user accounts, and a process that runs as root from a nonroot login. The `auid` field is especially valuable because it survives privilege changes.

### Artifact creation and storage

The kernel creates the event. The daemon writes records. Rotation archives files. A remote collector copies records. Each step may drop a record. A parser must group records before concluding.

### Recovery method

Collect `audit.log` and all rotated files. Collect the rule set. Parse records and group by event identifier. Normalize timestamps to UTC. Filter by key, by `auid`, or by executable. Build a process timeline.

If the log is missing, check the remote collector. The absence of an audit record does not prove that no action occurred. The rule may not have covered it.

### Supported and unsupported conclusions

A group of records supports a statement about a kernel observed system call. A `SYSCALL` record with `EXECVE` supports a statement about a process execution. It does not prove that a person typed the command. It does not prove that the command completed as intended.

### Alternative explanations

A write to `/etc/passwd` may be a user management tool. A root process from a nonroot login may be sudo. A missing record may be an unloaded rule. State alternatives.

### Reliability and limitations

Auditd is strong for kernel observed events. It is weak where rules are absent. It depends on the daemon running. An attacker with root access may stop it. Remote collection improves survival. A rule set changed during the incident changes coverage.

### Correlation

Join audit events with shell history and process listings. Join with syslog authentication records. See `[[Event-Correlation]]` and `[[Linux-System-Logs]]`.

## 4. Practical Implementation

### Command-line inspection

```bash
# Search audit records for a key
grep -h 'identity_change' /var/log/audit/audit.log*
```

`grep` selects records with the key. `head` can limit output. Expected output is a set of records. Interpret grouped records together.

```bash
# List loaded audit rules in a lab
auditctl -l
```

`auditctl -l` lists rules. It requires privileges. Expected output is the active rule set. Record it with the case notes.

```bash
# Generate a summary report from audit logs
aureport --summary -i
```

`aureport` summarizes audit records. The flag `-i` interprets numeric values as text where possible. Expected output is a report of counts by type. Interpret it as derived evidence.

### Parsing audit logs with Python

```python
import csv
import re
from datetime import datetime, timezone
from collections import defaultdict

PAIR_RE = re.compile(r'(\w+)=("[^"]*"|\([^)]*\)|\S+)')
EVENT_RE = re.compile(r'audit\((\d+\.\d+):(\d+)\)')


def parse_line(line):
    fields = dict(PAIR_RE.findall(line.strip()))
    event_match = EVENT_RE.search(line)
    if not event_match:
        return None
    seconds, serial = event_match.groups()
    stamp = datetime.fromtimestamp(float(seconds), tz=timezone.utc).isoformat()
    return {
        'type': fields.get('type', ''),
        'event_id': f'{seconds}:{serial}',
        'time_utc': stamp,
        'syscall': fields.get('syscall', ''),
        'success': fields.get('success', ''),
        'pid': fields.get('pid', ''),
        'uid': fields.get('uid', ''),
        'auid': fields.get('auid', ''),
        'exe': fields.get('exe', '').strip('"'),
        'name': fields.get('name', '').strip('"'),
    }


def group_events(paths, output_path):
    groups = defaultdict(list)
    for path in paths:
        with open(path, 'r', encoding='utf-8', errors='replace') as handle:
            for line in handle:
                row = parse_line(line)
                if row:
                    groups[row['event_id']].append(row)
    flat = []
    for event_id, records in groups.items():
        for record in records:
            record['record_count'] = len(records)
            flat.append(record)
    flat.sort(key=lambda r: r['time_utc'])
    with open(output_path, 'w', newline='', encoding='utf-8') as handle:
        writer = csv.DictWriter(handle, fieldnames=list(flat[0].keys()))
        writer.writeheader()
        writer.writerows(flat)
    return len(flat)


if __name__ == '__main__':
    print(f'Wrote {group_events(["audit.log"], "audit_timeline.csv")} rows')
```

Objective: parse audit records and group them by event identifier. Dependencies: Python 3 standard library. Installation: none. Structure: `PAIR_RE` extracts fields. `EVENT_RE` captures the timestamp and serial. `parse_line` builds a row. `group_events` groups rows and adds a record count. Execution: run in a working directory with audit log copies. Expected output: a row count. Interpretation: rows with the same event identifier belong to one event. The `record_count` shows how many records. Limitations: the regular expression does not handle every audit field format. Review rejected lines. Validation status: NOT_TESTED.

### Finding privileged execution

```python
def root_from_user(rows):
    return [r for r in rows if r['type'] == 'SYSCALL'
            and r['uid'] == '0' and r['auid'] not in ('', '4294967295', '0')]
```

The function finds root processes whose login user was not root. `4294967295` is the undefined audit identifier. Expected output is a list of rows. A match may be sudo. Read the full event. Validation status: NOT_TESTED.

### JSON output

```python
import json

def write_jsonl(rows, output_path):
    with open(output_path, 'w', encoding='utf-8') as handle:
        for row in rows:
            handle.write(json.dumps(row, sort_keys=True) + '\n')
```

JSON Lines keeps grouped records. Keep the source logs separate.

## 5. Advanced Topics

### Remote audit collection

A remote collector survives local tampering. The `audispd` daemon can forward records. Use a separate account. Record the transport. A comparison between local and remote copies can reveal deletion.

### Rule changes as evidence

A rule loaded during the incident may show an administrator reacting. A rule removed before the incident may show preparation. Collect rule files with modification times. Compare with audit records about configuration changes.

### Anti-forensic indicators

An attacker with root access may stop auditd. A gap in records suggests loss. See `[[Log-Tampering-Indicators]]`. Compare with remote copies.

### Large-scale processing

Audit logs are verbose. Group records before analysis. Count events by type and by key. Stream parsing avoids memory problems. Keep the raw record.

### Research and validation

Read the audit documentation for the distribution and kernel version. Test the parser on synthetic records. Record validation results. An unvalidated parser may drop the `auid` field. Label output as preliminary.

## Common mistakes to avoid

Do not read a single record as a complete event. Group by event identifier. Do not assume every file is watched. Check the rules. Do not treat `uid` as the login user. Use `auid`. Do not ignore rotation archives.

## Summary

Auditd records kernel observed events in structured records. Rules define coverage. Records share an event identifier and must be grouped. The `auid` field preserves the login user across privilege changes. Parse into a timeline and correlate with other sources. Absence of an audit record does not prove that no action occurred.

## References

- [Linux audit documentation](https://man7.org/linux/man-pages/man8/auditd.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [auditctl manual](https://man7.org/linux/man-pages/man8/auditctl.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [audit.rules manual](https://man7.org/linux/man-pages/man5/auditd.conf.5.html) — Linux man-pages project. Accessed 2026-11-27.
- [NIST SP 800-92, Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
- [Python collections documentation](https://docs.python.org/3/library/collections.html) — Python Software Foundation. Accessed 2026-11-27.
