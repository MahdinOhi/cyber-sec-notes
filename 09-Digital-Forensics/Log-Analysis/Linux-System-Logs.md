---
title: Linux System Logs
aliases:
  - Linux /var/log Analysis
  - Linux Host Logs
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

# Linux System Logs

> [!info]+ Key idea
>
> Linux system logs are timestamped records written by the kernel, system services, and applications. They show what the host observed, not what a person necessarily did. An investigator reads them from verified copies and separates observation from interpretation.

## 1. Fundamentals

### What Linux system logs are

A Linux system log is a line of text that records an event observed by the operating system. The event may come from the kernel, a daemon (a background service process), or a user program. A logger writes the line to a file, to a socket, or to the systemd journal. Each line usually carries a time, a hostname, a process name, a process identifier, and a message.

The directory `/var/log/` is the traditional home of these files. Many files are plain text. Plain text matters in forensics because an investigator can read them with simple tools. It also matters because an attacker with write access can edit them.

Consider one line from an authentication log:

```text
Nov 27 09:14:22 labhost sshd[1842]: Failed password for invalid user admin from 192.0.2.55 port 51234 ssh2
```

This line states that a process named `sshd` with process identifier 1842 wrote a message at 09:14:22. The message reports a failed password for a user name that does not exist on the host. The source address is `192.0.2.55`. This is an observation. It is not proof that a person typed a password at that second. The clock may be wrong. The address may be spoofed in a different protocol. Another process may have forged the line.

### Historical background

Early Unix systems wrote messages to a single file through the `syslog` facility developed at Berkeley in the 1980s. The protocol was later documented as RFC 3164. That format was simple and had no year field. It became the default on most Unix-like systems. In 2009, the IETF published RFC 5424. The newer format added structured data and a full timestamp with a timezone. Both formats are still in use. A forensic examiner will meet both on the same case.

The systemd project introduced the journal in the 2010s. The journal stores events in a structured binary format and supports querying by field. Many distributions now run systemd-journald alongside rsyslog. That means one event may exist in two places. An investigator who collects only text files may miss fields stored in the journal.

### Why these logs exist

Linux needs a durable record of system behavior. Operators use logs to diagnose failures. Security teams use logs to detect attacks. Developers use logs to trace errors. The design goal is simple: a program writes a short message, and a logging service stores it with a timestamp.

Logging serves three purposes in an investigation. First, it extends memory. A host forgets most events once a process ends. A log keeps a small summary. Second, it supplies context. A file found on disk gains meaning when a log shows when it appeared. Third, it enables correlation. One host may show a login while another host shows a connection at the same time.

### Core terminology

A facility is a category assigned to a message. Classic facilities include `auth`, `authpriv`, `daemon`, `kern`, `mail`, `user`, and `local0` through `local7`. A severity is a level of urgency. RFC 5424 defines eight severities from 0 (emergency) to 7 (debug). A syslog daemon is a service that receives messages and writes them to destinations. Rsyslog and syslog-ng are common examples. The kernel ring buffer is a fixed-size in-memory buffer that holds kernel messages. The command `dmesg` reads it.

Rotation is the process of closing a log file and starting a new one. The tool `logrotate` performs rotation on many distributions. Retention is the policy that decides how long logs stay before deletion.

### A simple example

A service starts and fails. The service writes to the syslog socket. Rsyslog receives the message, adds a timestamp and hostname, and appends the line to `/var/log/syslog` on Debian or `/var/log/messages` on Red Hat families. Later, `logrotate` renames the file to `syslog.1` and starts a fresh file. An investigator finds the failure in `syslog.1`. The renamed file still contains evidence, but it is older evidence.

> [!warning]+ Absence is not proof
>
> The absence of a log event does not prove that an action did not occur. Logging may have been disabled. Rotation may have removed the file. An attacker may have deleted the record. The event may have gone to a remote collector. Always state gaps as uncertainty.

## 2. Technical Internals

### The classic syslog architecture

The classic model has three parts. A producer writes a message. A transport carries it. A collector stores it. On a local Linux host, the producer often writes to the Unix domain socket `/dev/log`. The syslog daemon reads that socket. The daemon applies rules. Each rule matches a facility and severity. The rule selects a destination such as a file, a remote host, or a pipe.

The kernel uses a different path. Kernel messages enter the kernel ring buffer. The daemon `klogd` historically read `/proc/kmsg` and forwarded messages to syslog. Modern systems often let systemd-journald read the kernel buffer directly.

```mermaid
flowchart TD
  K["Kernel ring buffer"] --> J["systemd-journald"]
  A["Applications and daemons"] --> S["/dev/log socket"]
  S --> R["rsyslog or syslog-ng rules"]
  J --> R
  R --> F["Files in /var/log"]
  R --> N["Remote collector over network"]
  F --> L["logrotate rotation"]
  L --> A2["Archived .1 .gz files"]
```

The diagram shows two entry paths. Kernel messages pass through the journal. Application messages pass through the `/dev/log` socket. Rsyslog rules route both paths to files and to remote collectors. Rotation converts active files into archives. An investigator must examine the active file and every archive.

### Line format

Older syslog lines follow RFC 3164. The format is a timestamp, a hostname, a process name with optional process identifier, a colon, and the message. The timestamp uses the format `Mmm dd hh:mm:ss` with no year. This absence of a year causes real forensic problems. An investigator must infer the year from file metadata or from surrounding records.

Newer lines follow RFC 5424. The format adds a version, a year-bearing timestamp, a hostname, an application name, a process identifier, a message identifier, and structured data. The timestamp includes a timezone offset. This reduces ambiguity. Many Linux hosts still emit the older format, so both appear in practice.

### Storage layout across distributions

Distribution differences matter because the same event type lands in different files. The table below shows common defaults. Administrators can change these paths, so the table is a starting point, not a rule.

| Distribution family | General messages | Authentication | Kernel | Package activity |
|---|---|---|---|---|
| Debian and Ubuntu | `/var/log/syslog` | `/var/log/auth.log` | `/var/log/kern.log` | `/var/log/dpkg.log`, `/var/log/apt/history.log` |
| RHEL, CentOS, Fedora | `/var/log/messages` | `/var/log/secure` | `/var/log/messages` | `/var/log/yum.log`, `/var/log/dnf.log` |
| SUSE | `/var/log/messages` | `/var/log/messages` | `/var/log/messages` | `/var/log/zypp/history` |
| Arch Linux | journal only by default | journal only by default | journal only by default | `/var/log/pacman.log` |

Debian family hosts also use `/var/log/auth.log` for sudo, `sshd`, and Pluggable Authentication Modules messages. Red Hat family hosts use `/var/log/secure` for the same events. An analyst who only checks `/var/log/syslog` on a Debian host misses authentication evidence. An analyst who only checks `/var/log/messages` on a Red Hat host also misses it.

Package manager logs deserve attention. An attacker who installs a tool leaves a package record. Debian records package actions in `dpkg.log` and in apt history. Red Hat records them in `yum.log` or `dnf.log`. These files can reveal when a package appeared on the host.

### Rotation mechanics

Logrotate reads configuration from `/etc/logrotate.conf` and from files under `/etc/logrotate.d/`. A typical rule names a log, sets a rotation count, sets a frequency, and defines what happens after rotation. The directive `rotate 7` keeps seven old files. The directive `daily` rotates once per day. The directive `compress` gzip-compresses older files. The directive `missingok` allows the tool to continue when a log is absent.

When rotation runs, `syslog.1` becomes `syslog.2.gz`, and the active file becomes `syslog.1`. A new empty `syslog` file appears. This means the newest events live in the active file, and older events live in numbered files. An investigator must sort all versions by time.

The journal has its own rotation. Systemd uses vacuuming by time and size. The commands `journalctl --vacuum-time` and `journalctl --vacuum-size` remove old entries. Persistent journal storage lives under `/var/log/journal/`. Volatile storage lives under `/run/log/journal/` and disappears at reboot.

### Rsyslog rule syntax

Rsyslog rules live under `/etc/rsyslog.d/`. A rule has a selector and an action. The selector names a facility and a severity. The action names a destination. A typical rule on a Debian host looks like this.

```text
auth,authpriv.*                 /var/log/auth.log
*.*;auth,authpriv.none          -/var/log/syslog
kern.*                          -/var/log/kern.log
```

The expression `auth,authpriv.*` selects every severity from the two authentication facilities. The target `/var/log/auth.log` stores those messages. The expression `*.*;auth,authpriv.none` selects all facilities except authentication. The minus sign before a path tells rsyslog not to sync after every write. That improves performance but increases the risk of losing the last messages during a crash. An investigator should know this when a log ends abruptly.

Rules can also forward messages to a remote collector. A rule such as `*.* @@collector.example.com:514` uses TCP. A single `@` uses UDP. TCP gives delivery confirmation. UDP does not. The configuration file records the trust relationship between host and collector.

### File permissions and ownership

System logs often belong to `root` and to an administrative group. Standard users cannot read some files, especially `auth.log` and `secure`. This protects sensitive data. It also means an investigator needs appropriate privileges. Copying logs with a root-owned process may change access times. Record the access before copying.

## 3. Forensic Analysis

### Observable evidence

An investigator observes lines in files. Each line has a timestamp, a source, and a message. The investigator also observes file metadata. File size, modification time, and inode number help identify rotation and truncation. A file with a recent modification time and very small size may have been cleared.

The following artifacts are common in Linux system logs.

- Authentication events from `sshd`, `sudo`, and login services. These appear in `auth.log` or `secure`.
- Kernel messages about hardware, drivers, and security modules. These appear in `kern.log`, `messages`, or the journal.
- Service start and stop messages. These appear in general logs and in the journal.
- Package installation and removal records. These appear in distribution-specific files.
- Application messages sent to the `local0` through `local7` facilities.

### Artifact creation and storage

A producer creates the message. The syslog daemon adds a timestamp and a hostname. The daemon writes the line to a file. Rotation renames the file. Compression changes the bytes on disk. Decompression restores readable text. The investigator should hash the original file before decompression and keep the hash with the evidence record.

The journal stores structured binary entries. The tool `journalctl` renders them as text. The underlying files use a format documented by systemd. An investigator should treat `journalctl` output as derived evidence. The original journal files remain the evidence.

### Recovery method

Start with a verified working copy. Never parse the original evidence. List all log files and archives. Decompress copies of `.gz` files into a working directory. Search across all versions. Normalize timestamps to a single timezone. Sort events. Filter by process, user, address, or keyword.

Deleted log files may sometimes be recovered from unallocated space on a disk image. See `05-File-System-Analysis/` for file recovery concepts and `04-Disk-Forensics/` for image handling. Recovery success depends on file system behavior and on whether the storage has been overwritten. On solid-state drives, TRIM may remove deleted data quickly.

### Supported and unsupported conclusions

A log line supports a narrow conclusion. A line that says `Failed password for invalid user admin from 192.0.2.55` supports the statement that `sshd` wrote that message at the recorded time. It does not prove who typed the password. It does not prove the source address belonged to a specific person. It does not prove that the attempt reached the network unmodified.

A log line does not prove the absence of other activity. If the logging service was stopped, no line appears. If a rule filtered the facility, no line appears. If an attacker removed the file, no line appears. Always describe gaps as gaps.

### Alternative explanations

Every artifact has more than one explanation. A failed login may be a typo by a legitimate user. It may be a password spray. It may be a monitoring tool testing an account. A gap in logs may mean logging was disabled. It may mean the disk filled. It may mean the events went to a different file after a configuration change. State the alternatives in the report.

### Reliability and limitations

Linux logs are moderately reliable when the host is healthy and logging is centralized. They are weak when an attacker has root access. Root can edit text files, stop the daemon, and delete archives. A local log is not a tamper-evident record. Centralized collection to a separate server improves reliability because the attacker must also compromise the collector.

Timestamps carry risk. Older syslog lines omit the year. Hosts may use local time or UTC. Clock drift changes the apparent order of events. Network time synchronization reduces drift but does not remove it. Always record the timezone and the synchronization state. On Linux, the services `chronyd` and `systemd-timesyncd` maintain time. Their own logs can show a large step adjustment. A step during the incident window makes event order unreliable.

### Recording log evidence

Treat a log file like any other evidence. The table below shows the fields an investigator should record before analysis.

| Field | Example value | Why it matters |
|---|---|---|
| Evidence identifier | LOG-LINUX-001 | Links the file to the case record |
| Source path | `/var/log/auth.log.1` | Identifies where the file came from |
| Collector and date | Analyst A, 2026-11-27 | Documents who acquired it |
| Timezone | UTC+00:00 | Explains the timestamps |
| Acquisition method | Read-only copy to working directory | Shows that the original was not changed |
| Tool and version | `cp` from GNU coreutils | Supports repeatability |
| Hash algorithm and value | SHA-256 of the copy | Detects later changes to the copy |
| Verification status | Hash verified after copy | Separates integrity from authenticity |
| Storage location | Evidence locker path | Supports chain of custody |

A matching hash supports integrity of the copy. It does not prove that the original log was accurate when written. Keep the record with the note and with the chain-of-custody documentation described in `02-Chain-of-Custody/`.

### Correlation

Correlation means joining events from different sources. A login event on one host can be joined with a firewall event at the same second on another host. See `[[Event-Correlation]]` for methods and `[[Timeline-Reconstruction-Logs]]` for timeline building. On Linux, useful joins include `auth.log` with package logs, kernel messages with process events, and local logs with network flow records.

## 4. Practical Implementation

### Reading logs with command-line tools

The following commands are read-only. Run them on a working copy in an isolated analysis host.

```bash
# Show the last 50 lines of the active authentication log
tail -n 50 /var/log/auth.log
```

`tail` prints the end of a file. The flag `-n 50` selects fifty lines. This is useful for a quick view of recent activity. It does not show older rotated files.

```bash
# Search every authentication log for failed passwords, including compressed archives
zgrep -h "Failed password" /var/log/auth.log* | head -n 20
```

`zgrep` works on plain and gzip-compressed files. The flag `-h` suppresses filenames. The pipe to `head` limits output. Expected output is a set of lines with timestamps, process identifiers, user names, and source addresses. Interpret each line as a report from `sshd`, not as proof of a person's action.

```bash
# Preview rotation changes without applying them
logrotate -d /etc/logrotate.conf
```

The flag `-d` runs a debug dry run. It prints what logrotate would do. It changes no files. Use it to learn the rotation policy during an investigation.

```bash
# Read the persistent journal since a specific date, in UTC
journalctl --since "2026-11-27 00:00:00" --until "2026-11-28 00:00:00" -o short-utc
```

The flags `--since` and `--until` bound the time range. The option `-o short-utc` prints times in Coordinated Universal Time. This reduces timezone confusion.

### Python parsing of Linux system logs

The script below parses classic syslog lines. It extracts the timestamp, hostname, process, process identifier, and message. It normalizes the timestamp to UTC. It extracts IPv4 addresses with a regular expression. It writes a CSV timeline to a separate working directory.

```python
import csv
import re
from datetime import datetime, timezone

# Classic RFC 3164 style: Nov 27 09:14:22 labhost sshd[1842]: message
LINE_RE = re.compile(
    r"^(?P<mon>[A-Z][a-z]{2})\s+(?P<day>\d{1,2})\s+"
    r"(?P<time>\d{2}:\d{2}:\d{2})\s+"
    r"(?P<host>\S+)\s+(?P<proc>[^\[:]+)"
    r"(?:\[(?P<pid>\d+)\])?:\s+(?P<msg>.*)$"
)
IP_RE = re.compile(r"\b(?:\d{1,3}\.){3}\d{1,3}\b")
MONTHS = {m: i for i, m in enumerate(
    ["Jan", "Feb", "Mar", "Apr", "May", "Jun",
     "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"], start=1)}


def parse_line(line, year):
    match = LINE_RE.match(line.rstrip("\n"))
    if not match:
        return None
    parts = match.groupdict()
    stamp = datetime(
        year, MONTHS[parts["mon"]], int(parts["day"]),
        *(int(x) for x in parts["time"].split(":")),
        tzinfo=timezone.utc
    )
    return {
        "timestamp_utc": stamp.isoformat(),
        "host": parts["host"],
        "process": parts["proc"].strip(),
        "pid": parts["pid"] or "",
        "ips": ",".join(IP_RE.findall(parts["msg"])),
        "message": parts["msg"],
    }


def build_timeline(input_paths, output_path, year):
    rows = []
    for path in input_paths:
        with open(path, "r", encoding="utf-8", errors="replace") as handle:
            for line in handle:
                row = parse_line(line, year)
                if row:
                    rows.append(row)
    rows.sort(key=lambda r: r["timestamp_utc"])
    with open(output_path, "w", newline="", encoding="utf-8") as handle:
        writer = csv.DictWriter(handle, fieldnames=list(rows[0].keys()))
        writer.writeheader()
        writer.writerows(rows)
    return len(rows)


if __name__ == "__main__":
    # Supply the year from case records. RFC 3164 lines do not carry it.
    count = build_timeline(["auth.log", "auth.log.1"], "timeline.csv", 2026)
    print(f"Parsed {count} events")
```

Objective: convert unstructured log lines into a sorted CSV timeline. Dependencies: Python 3 standard library only. Installation: no package install is needed. Structure: `LINE_RE` splits a line into named groups. `IP_RE` finds IPv4 addresses. `parse_line` builds a UTC timestamp and returns a dictionary. `build_timeline` reads several files, sorts rows, and writes CSV. Execution: place copies of the logs in the working directory and run `python parse_syslog.py`. Expected output: the text `Parsed N events`, where N is the number of matched lines. The CSV contains one row per event. Interpretation: each row is a derived artifact. Check unmatched lines separately, because the regular expression only covers one format. Error handling: `errors="replace"` prevents a crash on odd bytes. Limitations: the script assumes one year for all lines. Files that cross New Year need two passes. The script assumes the host clock was correct. It does not verify that assumption. Evidence integrity: the script reads files only. It writes to a separate working directory. Validation status: NOT_TESTED.

### JSON output for structured tools

Many collectors accept JSON Lines. The script below converts the parsed dictionaries to JSON Lines.

```python
import json

def write_jsonl(rows, output_path):
    with open(output_path, "w", encoding="utf-8") as handle:
        for row in rows:
            handle.write(json.dumps(row, sort_keys=True) + "\n")
```

The function `write_jsonl` writes one JSON object per line. `json.dumps` converts a dictionary to a JSON string. `sort_keys=True` gives stable field order. Each line can be indexed independently by tools such as `jq` or a SIEM. The output is derived evidence. Keep it separate from the source logs.

## 5. Advanced Topics

### Automation and large-scale processing

A single host produces thousands of lines per day. A fleet produces millions. Manual reading fails at that scale. Analysts use collectors, parsers, and indexes. Plaso and Timesketch convert many log types into a common timeline. Hayabusa and Chainsaw focus on Windows EVTX. For Linux, rsyslog can forward to a central server. The collector writes to write-once storage or to a system with separate credentials.

Automation has a cost. A parser that drops unknown lines loses evidence. Track the count of parsed lines and the count of rejected lines. Investigate a high rejection rate before trusting results.

### Centralized logging and trust

Centralized logging improves integrity. The host sends a copy to a collector. An attacker who edits the local file cannot edit the collector copy. The collector must use a different account and a different trust domain. If the attacker controls both, the separation fails.

Forwarding also introduces gaps. Network outages drop messages. UDP forwarding provides no delivery guarantee. TCP or RELP improves delivery. Record the transport in the investigation notes.

### Anti-forensic indicators

An attacker with root access can tamper with logs. Indicators include a gap in timestamps, a sudden change in line format, a file with a modification time newer than its last line, a truncated file, and a syslog daemon that stopped and restarted. Kernel messages may show a module load at the same time. Package logs may show a new tool. Compare local logs with collector copies. A mismatch is a strong indicator of tampering. See `[[Log-Tampering-Indicators]]` for a full treatment.

### Encrypted and journal-only evidence

Some distributions ship without text logs. All events stay in the journal. The journal is binary and structured. Use `journalctl` with output options, or export to JSON with `-o json`. Preserve the original journal files by copying `/var/log/journal/`. Note that a volatile journal under `/run/log/journal/` disappears at shutdown. Collect it before powering down a live system.

### Filtering parsed events

A timeline is more useful when an analyst can filter it. The function below keeps rows that mention a chosen user or address. It writes a new CSV. The new file is derived evidence and must be labeled as such.

```python
def filter_rows(rows, term):
    lowered = term.lower()
    return [r for r in rows if lowered in r["message"].lower()
            or lowered in r["ips"].lower()]
```

The list comprehension tests the message and the extracted address list. It returns a new list. It does not change the original rows. An analyst can call it with a user name, an address, or a process name. Each call narrows the view while the full timeline remains available.

### Cross-source correlation

Linux logs gain value when joined with other sources. Join authentication lines with network flow records to confirm an external address. Join package logs with file system timestamps to date an installation. Join kernel messages with process listings from memory analysis. See `[[Incident-Reconstruction]]` for a worked method.

Correlation requires a common time base. Normalize every source to UTC before joining. Record the original timezone of each source. If one host was three minutes fast, a naive join will place its events at the wrong point. A confidence label on each event helps. Use high confidence when the clock was synchronized. Use low confidence when the clock was unknown.

## Common mistakes to avoid

New analysts often read only the active log file. They miss rotated archives that hold the events from the incident window. Another common mistake is assuming that one distribution's paths apply everywhere. A Debian `auth.log` and a Red Hat `secure` file hold similar events but sit at different paths. A third mistake is treating a syslog line as a statement of fact rather than a report by a process. Keep the wording of findings precise. Say that the log recorded an event. Do not say that the event certainly happened as described.

## Summary

Linux system logs are plain text records in `/var/log/` or structured entries in the systemd journal. Paths and formats differ across distributions. Rotation and compression create multiple files that an investigator must examine together. Parsing with Python turns lines into a sortable timeline. Every conclusion must stay narrow. Absence of a line never proves absence of an action.

## References

- [RFC 3164 — The BSD syslog Protocol](https://www.rfc-editor.org/rfc/rfc3164) — IETF. August 2003. Accessed 2026-11-27.
- [RFC 5424 — The Syslog Protocol](https://www.rfc-editor.org/rfc/rfc5424) — IETF. March 2009. Accessed 2026-11-27.
- [NIST SP 800-92, Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
- [rsyslog documentation](https://www.rsyslog.com/doc/) — Rsyslog Project. Accessed 2026-11-27.
- [logrotate manual](https://man7.org/linux/man-pages/man8/logrotate.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [systemd-journald.service documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd-journald.service.html) — freedesktop.org. Accessed 2026-11-27.
- [Red Hat: examining system logs](https://docs.redhat.com/) — Red Hat. Accessed 2026-11-27.
- [Debian: log files](https://www.debian.org/doc/manuals/debian-reference/ch03.en.html) — Debian Project. Accessed 2026-11-27.
