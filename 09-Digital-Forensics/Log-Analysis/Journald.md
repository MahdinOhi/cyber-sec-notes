---
title: Journald
aliases:
  - systemd-journald Analysis
  - systemd Journal Forensics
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

# Journald

> [!info]+ Key idea
>
> systemd-journald collects structured events from the kernel, services, and applications. It stores them in a binary journal that an analyst queries with journalctl. The journal may be persistent or volatile. A volatile journal disappears at shutdown.

## 1. Fundamentals

### What journald is

systemd-journald is a system service that collects log data. It receives messages from the kernel, from services, and from applications. It stores them in a structured format. The tool `journalctl` reads the journal and renders entries as text or JSON.

The journal differs from text logs in `/var/log/`. Entries carry structured fields such as the unit name, the process identifier, the user identifier, and the boot identifier. A query can filter on any field. This makes the journal useful when an investigator knows a process name but not a file path.

### Why journald matters

Many modern Linux distributions ship with no traditional syslog text files. All events stay in the journal. An investigator who collects only `/var/log/` misses them. The journal also captures standard output and standard error from services. A program that prints to the console leaves no file elsewhere.

The journal supports boot IDs. Each boot has a unique identifier. An investigator can separate events from different boots. This helps when a host rebooted during an incident.

### Terminology

A unit is a systemd object such as a service, a socket, or a timer. A boot identifier is a unique value for one boot. The journal field `_BOOT_ID` holds it. A field is a named value in an entry. A priority in the journal follows syslog severities. Persistent storage lives under `/var/log/journal/`. Volatile storage lives under `/run/log/journal/`.

### A simple example

```text
Nov 27 09:14:22 labhost sshd[1842]: Accepted publickey for alice from 192.0.2.55 port 51234 ssh2
```

The same event from `journalctl` can be rendered with fields.

```json
{
  "_BOOT_ID": "a1b2c3d4e5f6",
  "_SYSTEMD_UNIT": "ssh.service",
  "_PID": "1842",
  "_UID": "0",
  "MESSAGE": "Accepted publickey for alice from 192.0.2.55 port 51234 ssh2",
  "__REALTIME_TIMESTAMP": "2026-11-27T09:14:22.123456Z"
}
```

The observation is a structured entry. It does not prove who used the key. The `_UID` field shows the effective user of the process that wrote the message.

> [!warning]+ Volatile journals vanish
>
> If `/var/log/journal/` does not exist, the journal is volatile under `/run/log/journal/`. It disappears at shutdown. Collect it from a live system before powering down.

## 2. Technical Internals

### Journal storage

Journal files are binary. They use a format documented by systemd. Each file has a header and a sequence of objects. Entries carry fields. The journal may be compressed. An investigator should not edit the files. Use `journalctl` or a library to read them.

Two directories matter. `/var/log/journal/` holds persistent entries. `/run/log/journal/` holds volatile entries. The systemd configuration file `journald.conf` controls the mode. The setting `Storage=` may be persistent, volatile, auto, or none.

### Fields and trusted fields

Each entry has fields. Fields beginning with an underscore are trusted fields added by journald. The `_PID`, `_UID`, `_GID`, `_COMM`, `_EXE`, `_SYSTEMD_UNIT`, and `_BOOT_ID` fields are examples. Fields added by the application do not have the underscore. An application can forge its own fields. Trusted fields come from journald.

This distinction matters. A message that claims a process name can be forged. The `_EXE` field comes from the kernel and is harder to forge. Prefer trusted fields for attribution.

### Boot identifiers and sequence numbers

Each boot has a `_BOOT_ID`. Entries also carry a monotonic timestamp and a realtime timestamp. The realtime timestamp is wall clock time. The monotonic timestamp counts from boot. A clock change affects only the realtime value. An investigator can use monotonic time to order events within a boot.

```mermaid
flowchart TD
  K["Kernel messages"] --> J["systemd-journald"]
  S["Services and applications"] --> J
  J --> F{"Storage mode"}
  F -->|Persistent| P["/var/log/journal files"]
  F -->|Volatile| V["/run/log/journal files"]
  P --> Q["journalctl queries by field"]
  V --> Q
  Q --> T["Structured timeline"]
```

The diagram shows two storage paths. Persistent files survive reboot. Volatile files do not. An investigator must check the mode before assuming history exists.

### Forwarding to syslog

Journald can forward messages to a syslog daemon. The setting `ForwardToSyslog=` controls this. A host may keep only the journal, only text logs, or both. A message may appear in both with different fields. Compare them. A difference may reveal a filter.

### Rotation and vacuuming

The journal rotates by size and time. The commands `journalctl --vacuum-time` and `journalctl --vacuum-size` remove old entries. The configuration sets limits such as `SystemMaxUse`. Vacuuming is normal maintenance. A gap that matches the policy is a limitation. A gap that contradicts it needs explanation.

## 3. Forensic Analysis

### Observable evidence

The investigator observes entries with fields. Useful fields include the unit, the executable path, the user identifier, the boot identifier, and the message. A service start appears as a unit message. A kernel module load appears as a kernel message. A process output appears with the owning unit.

### Artifact creation and storage

The kernel or application sends a message. Journald adds trusted fields. The service writes an entry to a journal file. Rotation and vacuuming remove old entries. A collector may export entries. Each step changes the evidence.

### Recovery method

Copy the journal directory from a working image. Use `journalctl` with a directory option to read the copy. Export to JSON for parsing. Normalize the realtime timestamps. Group by boot identifier. Sort by monotonic time within a boot.

Deleted journal entries may be recoverable from disk images. Success depends on file system behavior. See `05-File-System-Analysis/`. Do not promise recovery.

### Supported and unsupported conclusions

An entry supports a statement about what a process reported to journald. The trusted fields support a statement about which process wrote it. The message text is a claim. A program can write false text. An entry does not prove that an external event happened as described.

### Alternative explanations

A gap may be vacuuming. It may be volatile storage lost at reboot. It may be a service that logs elsewhere. A forged field may come from the application. State alternatives before concluding.

### Reliability and limitations

The journal is stronger than text logs for field integrity. Trusted fields come from the kernel. The message text is still self-reported. The journal depends on storage mode and vacuuming. A compromised root user can delete journal files.

### Correlation

Join journal entries with auditd records and with text logs. See `[[Auditd]]` and `[[Event-Correlation]]`. A unit start in the journal can be joined with a process event in auditd.

## 4. Practical Implementation

### Command-line inspection

```bash
# Show entries for one unit since a date in UTC
journalctl -u ssh.service --since "2026-11-27 00:00:00" -o short-utc
```

The flag `-u` filters by unit. `--since` bounds the range. `-o short-utc` prints UTC times. Expected output is a list of entries. Interpret each as a report by the unit.

```bash
# Export journal entries as JSON Lines from a working copy
journalctl --directory=/mnt/work/var/log/journal -o json > journal.jsonl
```

`--directory` reads a copy instead of the live journal. `-o json` writes JSON objects. The redirect writes to a working directory. Expected output is a JSON Lines file. Keep the original journal files separate.

```bash
# List all boots recorded in a journal copy
journalctl --directory=/mnt/work/var/log/journal --list-boots
```

The command lists boot identifiers with times. Expected output is a table. Use a boot identifier to isolate one boot.

### Parsing journal JSON with Python

```python
import csv
import json
from datetime import datetime, timezone


def parse_journal(paths, output_path):
    rows = []
    for path in paths:
        with open(path, 'r', encoding='utf-8', errors='replace') as handle:
            for line in handle:
                line = line.strip()
                if not line:
                    continue
                try:
                    event = json.loads(line)
                except json.JSONDecodeError:
                    continue
                micros = event.get('__REALTIME_TIMESTAMP')
                stamp = ''
                if micros:
                    try:
                        stamp = datetime.fromtimestamp(
                            int(micros) / 1_000_000,
                            tz=timezone.utc).isoformat()
                    except ValueError:
                        stamp = ''
                rows.append({
                    'time_utc': stamp,
                    'boot_id': event.get('_BOOT_ID', ''),
                    'unit': event.get('_SYSTEMD_UNIT', ''),
                    'exe': event.get('_EXE', ''),
                    'pid': event.get('_PID', ''),
                    'uid': event.get('_UID', ''),
                    'message': event.get('MESSAGE', ''),
                })
    rows.sort(key=lambda r: r['time_utc'])
    with open(output_path, 'w', newline='', encoding='utf-8') as handle:
        writer = csv.DictWriter(handle, fieldnames=list(rows[0].keys()))
        writer.writeheader()
        writer.writerows(rows)
    return len(rows)


if __name__ == '__main__':
    print(f'Wrote {parse_journal(["journal.jsonl"], "journal_timeline.csv")} rows')
```

Objective: turn journal JSON into a sorted CSV timeline. Dependencies: Python 3 standard library. Installation: none. Structure: `json.loads` decodes each line. The timestamp is in microseconds since the epoch. `datetime.fromtimestamp` converts it. `parse_journal` writes CSV. Execution: run in a working directory. Expected output: a row count. Interpretation: the `exe` field is trusted. The `message` field is self-reported. Limitations: some entries use `__REALTIME_TIMESTAMP` as a string with a decimal. Adjust if needed. Validation status: NOT_TESTED.

### Filtering by unit and executable

```python
def by_unit(rows, unit):
    return [r for r in rows if r['unit'] == unit]


def by_executable(rows, path):
    return [r for r in rows if r['exe'] == path]
```

`by_unit` filters on the trusted unit field. `by_executable` filters on the executable path. Both return new lists. Validation status: NOT_TESTED.

### JSON output

```python
import json

def write_jsonl(rows, output_path):
    with open(output_path, 'w', encoding='utf-8') as handle:
        for row in rows:
            handle.write(json.dumps(row, sort_keys=True) + '\n')
```

JSON Lines keeps all fields. Keep the output separate from source files.

## 5. Advanced Topics

### Persistent versus volatile collection

A live system with volatile storage must be collected before shutdown. A dead image of a volatile journal yields nothing. Record the storage mode at acquisition. If the journal is volatile, collect memory as well. See `03-Evidence-Collection/`.

### Field trust and forgery

Trusted fields come from journald. Application fields do not. A message can claim any text. An investigator should state which field supports a conclusion. A conclusion about the writing process can use `_EXE`. A conclusion about external events needs corroboration.

### Cross-source correlation

Join journal entries with `/var/log` files. A message may appear in both. Join with auditd for process context. See `[[Auditd]]`. A unit start followed by auditd process events supports a sequence.

### Anti-forensic indicators

Indicators include a journal directory removed, vacuum settings changed, a boot with no entries, and a gap between boots. See `[[Log-Tampering-Indicators]]`. Compare with collector copies.

### Large-scale processing

A fleet may export journals to a collector. Normalize fields into a common schema. Keep the boot identifier. A boot ID prevents confusion when hosts reboot during an incident.

## Common mistakes to avoid

Do not assume a persistent journal exists. Do not treat message text as verified. Do not ignore the boot identifier. Do not read the live journal without documenting the access. Do not assume vacuuming is tampering.

## Summary

systemd-journald stores structured events in a binary journal. Entries carry trusted fields such as the unit, executable, and boot identifier. Storage may be persistent or volatile. Read copies with journalctl and export JSON for parsing. Correlate with auditd and text logs. Absence of an entry does not prove that no event occurred.

## References

- [systemd-journald.service documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd-journald.service.html) — freedesktop.org. Accessed 2026-11-27.
- [journalctl documentation](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) — freedesktop.org. Accessed 2026-11-27.
- [journald.conf documentation](https://www.freedesktop.org/software/systemd/man/latest/journald.conf.html) — freedesktop.org. Accessed 2026-11-27.
- [NIST SP 800-92, Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
- [Python json module documentation](https://docs.python.org/3/library/json.html) — Python Software Foundation. Accessed 2026-11-27.
