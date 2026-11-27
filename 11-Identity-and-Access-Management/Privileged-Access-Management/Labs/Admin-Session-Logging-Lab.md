---
title: Admin Session Logging Lab
module: Identity and Access Management
category: Privileged Access Management
difficulty: advanced
tags:
  - privileged-access-management
  - lab
  - logging
  - audit
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn
  - Linux man-pages
---

# Admin Session Logging Lab

> [!info]+ Key idea
>
> This lab configures administrative logging on a Linux lab host and a Windows lab host, then verifies that privileged actions appear in a central view. The exercise shows why command-level logs, protected storage, and secret redaction matter.

> [!warning]+ Authorized practice only
>
> Use disposable lab hosts you own and synthetic accounts. Do not record real user sessions or capture personal data. Restrict access to any logs you create.

## Lab Title

Admin Session Logging Lab: Capturing and Reviewing Privileged Actions

## Objective

By the end of this lab you will be able to:

1. Configure sudo logging on a Linux lab host and locate events in the journal.
2. Add an auditd watch for changes to sudoers files.
3. Enable PowerShell transcription on a Windows lab host and review a transcript.
4. Explain why logs must be forwarded to a protected central store.
5. Identify secrets that a log might capture and describe how to redact them.
6. Write a detection idea from a privileged action pattern.

## Difficulty

Advanced. You should be comfortable with Linux shell commands, systemd, and Windows PowerShell. Review [[41-Administrative-Session-Logging|Administrative Session Logging]] first.

## Estimated Duration

90 to 120 minutes, including configuration on both hosts, review, and cleanup.

## Prerequisites

- One disposable Linux host with sudo and systemd.
- One disposable Windows host or VM with PowerShell.
- A lab user with sudo rights on Linux and a local admin account on Windows.
- A directory for logs that only the lab administrator can read.
- Optional: a SIEM or a simple central collector for the forwarding exercise.

## Environment

Use isolated virtual machines on a host-only network. No production systems are reachable.

| Item | Value |
|---|---|
| Linux host | `lab-log-linux`, Ubuntu 24.04 or similar |
| Windows host | `lab-log-win`, Windows 11 or Server 2022 |
| Linux synthetic users | `labadmin`, `alice` |
| Windows synthetic account | `lab_admin` |
| Linux log source | systemd journal, auditd |
| Windows log source | Security event log, PowerShell transcript |

> [!note+] Illustrative hosts
>
> Host names and accounts are examples. Substitute your own lab values. Nothing in this lab contacts an external service.

## Required Tools

- On Linux: `sudo`, `journalctl`, `auditd`, and `ausearch`.
- On Windows: PowerShell 5.1 or 7, Group Policy or local policy access, and a writable log directory.
- Optional: a log collector to receive forwarded events.

Install auditd on the Linux lab host if needed:

```bash
sudo apt-get update
sudo apt-get install -y auditd
```

Explanation: the command installs the audit daemon. Expected output is package manager progress. Code validation: `NOT_TESTED`.

## Setup Instructions

### Linux

1. Confirm sudo logs reach the journal.

```bash
sudo -l
journalctl -t sudo --since "today" --no-pager
```

Explanation: the first command lists current rules and produces a sudo log entry. The second reads sudo-tagged journal entries. Expected output is a list of recent sudo invocations. Code validation: `NOT_TESTED`.

2. Add an auditd watch on the sudoers directory.

```bash
sudo sh -c 'echo "-w /etc/sudoers.d -p wa -k lab_sudoers_change" > /etc/audit/rules.d/lab_admin.rules'
sudo augenrules --load
```

Explanation: the first command writes a rule that watches writes and attribute changes on the sudoers drop-in directory. `augenrules --load` compiles and loads rules. Expected output is no errors. Common errors include a missing auditd package. Code validation: `NOT_TESTED`.

3. Trigger the watch by touching a file in the watched directory, then search the audit log.

```bash
sudo touch /etc/sudoers.d/lab_probe
sudo ausearch -k lab_sudoers_change | head -20
```

Explanation: `touch` creates a file and triggers the watch. `ausearch -k` finds events with the assigned key. Expected output is at least one audit event. Code validation: `NOT_TESTED`.

### Windows

4. Create a restricted log directory.

```powershell
New-Item -ItemType Directory -Path "C:\LabLogs" -Force
```

Explanation: the command creates the transcript directory. Expected output is a directory info line. Code validation: `NOT_TESTED`.

5. Start a transcript, run sample commands, and stop it.

```powershell
Start-Transcript -Path "C:\LabLogs\transcript_$(Get-Date -Format yyyyMMdd_HHmmss).txt"
Get-LocalUser | Select-Object Name, Enabled
Get-Date
Stop-Transcript
```

Explanation: the transcript records all input and output to a timestamped file. The two commands are harmless samples. Expected output includes confirmation messages for start and stop. Code validation: `NOT_TESTED`.

## Test Identities

| Identity | Platform | Role |
|---|---|---|
| `labadmin` | Linux | Lab administrator with sudo |
| `alice` | Linux | Standard user used for a denied command |
| `lab_admin` | Windows | Local administrator used for transcription |

All names are synthetic. Use lab-only passwords entered interactively.

## Step-by-Step Procedure

1. On Linux, as `labadmin`, run a sudo command and confirm it appears in the journal.

```bash
sudo /usr/bin/true
journalctl -t sudo -n 5 --no-pager
```

2. On Linux, as `alice`, run a command that is not allowed and confirm the denial is logged.

```bash
su - alice
sudo /usr/bin/apt-get update
exit
journalctl -t sudo -n 10 --no-pager
```

3. On Linux, verify the audit watch recorded the earlier probe.

```bash
sudo ausearch -k lab_sudoers_change | findstr SYSCALL
```

Note: use `grep` instead of `findstr` if you are working from a Windows shell into a Linux source. On the Linux host itself, use:

```bash
sudo ausearch -k lab_sudoers_change | grep SYSCALL
```

4. On Windows, open PowerShell as `lab_admin` and run the transcription sequence from setup step 5.

5. Open the transcript file and confirm the sample commands appear.

```powershell
Get-ChildItem "C:\LabLogs" | Sort-Object LastWriteTime -Descending | Select-Object -First 1
Get-Content "C:\LabLogs\<transcript-file-name>" | Select-Object -First 30
```

Explanation: the first command finds the newest transcript and the second reads its first lines. Replace the placeholder with the actual file name. Expected output includes the commands and their output. Code validation: `NOT_TESTED`.

6. Create a detection idea: a privileged command followed within five minutes by a local user account creation. Document it in your notes using the concept form in [[41-Administrative-Session-Logging|Administrative Session Logging]].

## Commands and Code

A simple Python analyzer can summarize sudo events from a text export of journal lines. It is a defensive tool with synthetic data.

```python
# Purpose: summarize sudo journal lines by user and command.
# Prerequisites: Python 3.11+; a text export of sudo journal lines.
# Dependencies: standard library only.
# Security: does not print secret values; journal lines may contain commands.
import re
from collections import Counter
from pathlib import Path

source = Path("lab_sudo_journal.txt")
if not source.exists():
    raise SystemExit("lab_sudo_journal.txt not found")

user_pattern = re.compile(r"USER=(\w+)")
cmd_pattern = re.compile(r"COMMAND=(.*)")
counts = Counter()
for line in source.read_text(encoding="utf-8", errors="ignore").splitlines():
    user = user_pattern.search(line)
    command = cmd_pattern.search(line)
    if user and command:
        counts[(user.group(1), command.group(1).strip())] += 1
for (user, command), count in counts.most_common():
    print(f"{user} | {command} | {count}")
```

Explanation: the script reads a text export, extracts `USER` and `COMMAND` fields with regular expressions, and counts them. Expected output is ranked lines with user, command, and count. Common errors include a missing file or a different journal format. Limitations: the export format varies by syslog configuration. Code validation: `NOT_TESTED`.

## Expected Results

- Linux step 1 shows a sudo entry for the `true` command by `labadmin`.
- Linux step 2 shows a denial for `alice`.
- Linux step 3 shows an audit event with the `lab_sudoers_change` key.
- Windows step 5 shows the sample commands inside the transcript.
- The Python analyzer prints ranked user and command pairs.
- The detection idea describes a correlation between a privileged command and a subsequent account creation.

> [!note+] Illustrative output
>
> Exact log formats differ by version and configuration. The results described here are illustrative. Record your own observations and label them as your own.

## Technical Explanation

sudo logs the invoking user, the run-as user, the working directory, and the command. That attribution is what makes elevated actions auditable. A shared root account would not provide this separation. See [[35-Linux-Sudo-Configuration|Linux Sudo Configuration]] for the configuration that produces these records.

auditd works at the kernel level. A watch on `/etc/sudoers.d` produces an event whenever someone writes to or changes attributes of files in that directory. This catches changes that sudo itself might not report, such as a direct file edit by a process with root rights.

PowerShell transcription captures an entire session, including output. It is more complete than event logging but can capture sensitive data displayed on screen. Store transcripts in a directory that the recorded users cannot modify, and redact secrets before retention.

Forwarding events to a central collector is essential. If logs stay only on the host, an attacker with administrative rights can delete them. The collector should accept logs from a dedicated service account and should alert if forwarding stops. A stopped forwarder is itself an indicator of compromise.

Redaction is a security requirement. Command lines and transcripts can contain passwords or tokens. Define patterns to remove these values before storage. Never place real secrets in a lab log in the first place.

The two platforms in this lab log different things. sudo records the elevated command and the identity that requested it. auditd records kernel-level changes to watched files. PowerShell transcription records the full text of a session. None of these is complete alone. Together they give a timeline: who elevated, what they changed, and what they saw.

The attribution property of sudo is worth emphasizing. Because the user authenticates with their own password, the log names the person rather than a shared root account. This is what makes an investigation possible. A shared administrative account would produce logs that all look the same. This is one practical reason for separate administrative accounts in [[36-Windows-Privileged-Account-Management|Windows Privileged Account Management]].

Auditd watches are precise but need care. A watch on a directory produces an event for writes and attribute changes. If you watches too many paths, the log volume becomes unmanageable and the useful events are buried. Choose paths that indicate a meaningful change, such as sudoers files, and tune from there. Search events by the key you assigned so a rule can find them quickly.

PowerShell transcription is richer than event logging but more dangerous if mishandled. It can capture a password typed at a prompt or a token printed by a command. Store transcripts in a directory the recorded users cannot modify, redact known secret patterns before retention, and set a deletion date. Recording everything without a retention policy creates a new sensitive data store.

The Python analyzer shows how raw logs become a useful view. Counting events by user and command surfaces patterns: a command that appears far more often than expected, or a user running commands outside their role. The analyzer is only a starting point. A production detector would parse structured fields, correlate across hosts, and apply a baseline.

Forwarding is the control that makes logs durable. If records remain only on the host, an attacker with administrative rights can delete them. A collector that accepts logs from a dedicated service account, and that alerts when a host stops sending, prevents this. A stopped forwarder is itself an indicator because an attacker often disables logging before acting.

Think about the detection idea from step 6. A privileged command followed by an account creation is stronger than either event alone because it describes a sequence. Add a time window and a source host match to reduce false positives. Write down the data sources, the window, and the response action. A detection that has no response plan is just an alert.

Finally, consider coverage. Logging Tier 2 workstations well but missing Tier 0 domain controllers is a dangerous inversion, because Tier 0 holds the most valuable credentials. Measure the percentage of hosts in each tier that forward events and fix the gaps before adding more rules.


Before you verify, consider what would happen if the hosts in this lab were compromised. If records remained only locally, an attacker with administrative rights could delete them. Forwarding to a collector that the recorded administrators cannot edit is what makes the evidence durable. A gap in forwarding is itself useful: an attacker often disables logging before acting, so the absence of events can be a lead. Time synchronization matters too. Events from the Linux host and the Windows host can be compared only if their clocks agree. In the lab, confirm that both hosts report the same time. These two properties, durability and comparable time, turn a collection of logs into evidence an investigator can trust.


## Verification

Confirm success by checking:

1. A sudo invocation appears in the Linux journal.
2. A denied sudo command appears in the Linux journal.
3. The audit watch produced an event with the assigned key.
4. The Windows transcript file exists and contains the sample commands.
5. The Python analyzer produced ranked output from the export.
6. Your detection idea names two events and a time window.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `journalctl -t sudo` empty | sudo logs to syslog instead | Check `/var/log/auth.log` or `/var/log/secure` |
| `ausearch` returns nothing | Rule not loaded | Run `augenrules --load` and check `auditctl -l` |
| Transcript file empty | Commands typed outside transcribed session | Start transcription before the commands |
| Cannot read transcript | Insufficient rights | Use the account that started the transcript |
| Python finds no matches | Export format different | Adjust the regular expressions to your format |

## Security Considerations

- Restrict the `C:\LabLogs` directory and any Linux log exports to the lab administrator.
- Do not record real users or personal data.
- Redact secrets from command text before storing logs.
- Forward logs to a collector the recorded administrators cannot edit.
- Set a retention period and delete lab logs during cleanup.
- Notify users according to policy before enabling recording in any real environment.

## Cleanup

1. Remove the Linux audit rule and probe file.

```bash
sudo rm -f /etc/audit/rules.d/lab_admin.rules
sudo rm -f /etc/sudoers.d/lab_probe
sudo augenrules --load
```

2. Remove the log export and the Python analyzer from the Linux host.

```bash
rm -f ~/lab_sudo_journal.txt
```

3. Remove Windows transcripts.

```powershell
Remove-Item -Path "C:\LabLogs\*" -Force
Remove-Item -Path "C:\LabLogs" -Force
```

4. Delete the disposable virtual machines. This is the preferred cleanup because it removes all lab artifacts.

Explanation: cleanup restores both hosts and removes recorded data. Deleting the VMs is stronger. Code validation: `NOT_TESTED`.

## Review Questions

1. Why is command-level logging better than sign-in logging alone?
2. Why must logs be forwarded to a protected central store?
3. What sensitive data might a transcript capture, and how should you handle it?
4. What does an auditd watch add beyond sudo logs?
5. Why is a stopped log forwarder an indicator of compromise?
6. Describe a detection rule that correlates two privileged events.
7. How does this lab support accountability in privileged access management?

## References

- [NIST SP 800-53 Rev. 5: AU-3 Content of Audit Records](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [Microsoft: Audit policy recommendations](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-policy-recommendations) — Microsoft. Accessed 2026-11-27.
- [Microsoft: PowerShell transcription](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_transcripts) — Microsoft. Accessed 2026-11-27.
- [Linux man-pages: auditd(8)](https://man7.org/linux/man-pages/man8/auditd.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [sudo project: sudoers manual](https://www.sudo.ws/docs/man/sudoers.man/) — sudo project. Accessed 2026-11-27.
