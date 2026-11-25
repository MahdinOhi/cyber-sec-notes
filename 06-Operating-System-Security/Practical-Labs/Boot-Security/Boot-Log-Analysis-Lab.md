---
title: Boot Log Analysis Lab
aliases:
  - Boot Log Analysis Lab
  - Boot Failure Log Lab
tags:
  - operating-system-security
  - boot-security
  - forensics
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Boot Log Analysis Lab

> [!info]+ Key idea
>
> Boot problems leave traces in logs. This lab shows how to read Linux boot messages with `journalctl` and how to prepare a Windows VM so the boot event log is populated, then analyse a prepared capture for signs of boot tampering.

## Title and Objective

This lab is called Boot Log Analysis Lab. The objective is to understand which logs record the boot process and how to read them during an investigation. You will inspect kernel messages for driver and mounting events, list firmware-related messages, and examine Windows boot events in a disposable VM. All analysis uses the local VM and a prepared capture, never a live production system.

The theory behind this lab is in [[Boot-Log-Analysis]] and [[Journald]]. You may also consult [[Bootkits]] for the attacker view.

## Difficulty

Intermediate. Basic log reading skills help, and every field is explained.

## Learning Outcomes

After you finish this lab you can:

1. List the main Linux log sources that record boot activity.
2. Use `journalctl -b` to read the current boot and earlier boots.
3. Identify messages about firmware, disk mounting, and driver loading.
4. Read Windows boot-related events from the System and Security logs.
5. Explain how boot logs can reveal tampering or a failed boot.

## Prerequisites

- One Ubuntu 24.04 virtual machine named `bootlog-vm` with a snapshot named `bootlog-clean`.
- One Windows 11 evaluation virtual machine named `bootlog-win` with a checkpoint named `bootlogwin-clean`.
- Basic familiarity with text search tools.
- The concept notes [[Journald]] and [[Boot-Log-Analysis]].

## Required Tools

- The Ubuntu VM with `journalctl` and `dmesg` available by default.
- The Windows VM with Event Viewer and PowerShell.
- Shell tools: `grep`, `less`, and `head`.
- Optional: a prepared text capture of boot messages supplied by the instructor for offline practice.
- Hypervisor snapshot support for both VMs.

## Lab Environment

You work in two isolated VMs. The Linux VM is used for kernel and journal analysis. The Windows VM is used for event log analysis. No network target is involved. Take a snapshot of each VM before you begin. If you use a prepared capture, store it in a local folder inside the VM, never on a shared drive.

The diagram shows where boot events are written in each operating system.

```mermaid
flowchart TD
    A["Firmware and kernel start"] --> B["Linux kernel ring buffer"]
    B --> C["systemd journal"]
    C --> D["journalctl analysis"]
    A --> E["Windows boot process"]
    E --> F["System event log"]
    E --> G["Security event log"]
    F --> H["Event Viewer or PowerShell"]
    G --> H
```

Both paths preserve a record that survives a reboot, which is what makes retrospective analysis possible.

## Initial Configuration

On the Linux VM, confirm that journald has stored at least one boot.

```bash
# Purpose: list recorded boots on the Linux VM.
journalctl --list-boots

# Purpose: show the most recent boot identifier and the kernel message count.
journalctl -b -1 --no-pager | head -20
```

`journalctl --list-boots` prints an index, a boot identifier, and a time range for each stored boot. `journalctl -b -1` reads the previous boot. `head -20` limits the output. These commands need user privileges; adding `sudo` shows all messages.

If only one boot is listed, reboot the VM once inside the lab to create a second entry. On the Windows VM, open Event Viewer and confirm the System log has entries from the current boot.

## Safety Requirements

> [!warning]+ Read-only log analysis
>
> Do not clear logs, delete journal files, or change logging configuration in this lab. Do not modify boot configuration to create interesting messages. Work only inside the two VMs. Use only a prepared capture that you trust, and never analyse logs from a system you do not own or administer.

- Use only read commands such as `journalctl`, `dmesg`, `Get-WinEvent`, and Event Viewer filters.
- Do not rotate, clear, or truncate logs.
- Do not copy logs containing real credentials or personal data out of the VM.
- Restore the snapshots if the VM state changes unexpectedly.

## Step-by-Step Procedure

1. List the recorded boots on the Linux VM as shown above.
2. Read the current boot with `journalctl -b` and identify the kernel version line.
3. Search for storage messages about detecting and mounting the root filesystem.
4. Search for firmware and Secure Boot messages with `journalctl -b | grep -i`.
5. Identify driver load failures or warnings and record their timestamps.
6. Compare the current boot with the previous boot to find differences.
7. On the Windows VM, open Event Viewer and filter the System log for boot-related sources.
8. Use `Get-WinEvent` to list events from the Kernel-Boot and Kernel-General providers.
9. Look for events that record an unclean shutdown or a boot failure.
10. Explain which findings would suggest boot tampering, then restore both snapshots.

## Commands and Scripts

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `journalctl --list-boots` | List stored boots | None | User | Indexed boot identifiers with time ranges |
| `journalctl -b` | Show messages from the current boot | `-b -1` previous boot, `-k` kernel only | User or `sudo` | Timestamped messages |
| `journalctl -b -k` | Show only kernel messages for this boot | `-k` kernel messages | User | Lines tagged with a kernel identifier |
| `dmesg -T` | Print kernel ring buffer with timestamps | `-T` human readable time | User | Kernel messages in chronological order |
| `journalctl -b | grep -i secureboot` | Find Secure Boot messages | `-i` ignore case | User | Matching lines or no output |
| `journalctl -b | grep -i 'mount\|ext4'` | Find filesystem mount messages | `-i` ignore case | User | Lines about mounting filesystems |
| `Get-WinEvent -LogName System -MaxEvents 20` | Read recent System log events | `-LogName`, `-MaxEvents` | Administrator | A table of events with time, provider, and ID |
| `Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Microsoft-Windows-Kernel-Boot'}` | Filter boot provider events | `-FilterHashtable` selects criteria | Administrator | Kernel-Boot events with identifiers |
| `wevtutil qe System /c:10 /f:text` | Query the System log from a command prompt | `/c` count, `/f` format | Administrator | Ten text-formatted events |

A small Linux script pulls a focused boot report. Save it as `~/boot-report.sh`.

```bash
#!/bin/bash
# Purpose: print a focused read-only boot log summary.
# Authorized lab use only, inside bootlog-vm.
set -euo pipefail
echo "Recorded boots:"
journalctl --list-boots
echo "Kernel version for this boot:"
journalctl -b -k 2>/dev/null | grep -i 'Linux version' | head -1
echo "Secure Boot references:"
journalctl -b 2>/dev/null | grep -i secureboot | head -5 || echo "  none"
echo "Mount references:"
journalctl -b 2>/dev/null | grep -i 'mounted\|filesystem' | head -5 || echo "  none"
```

Run it with `bash ~/boot-report.sh`. Each section is a separate filter so you can see which layer produced which message.

## Expected Output

Illustrative `journalctl --list-boots` output:

```text
-1  a1b2c3d4e5f6... Tue 2026-11-25 11:30:00 UTC—Tue 2026-11-25 11:45:00 UTC
 0  f6e5d4c3b2a1... Wed 2026-11-25 12:00:00 UTC—Wed 2026-11-25 12:20:00 UTC
```

Illustrative `journalctl -b -k` excerpt:

```text
Nov 25 12:00:05 bootlog-vm kernel: Linux version 6.8.0-xx-generic
Nov 25 12:00:05 bootlog-vm kernel: Secure Boot enabled
Nov 25 12:00:06 bootlog-vm kernel: EXT4-fs (sda2): mounted filesystem with ordered data mode
```

Illustrative Windows event excerpt from the Kernel-Boot provider:

```text
Event ID 25: The boot process has completed
Event ID 27: The boot application has started
```

Timestamps, boot identifiers, and event identifiers are illustrative. Your VMs will show their own values, so interpret patterns rather than expecting exact text.

## Technical Explanation

On Linux, the kernel writes early messages into an in-memory ring buffer that `dmesg` reads. Systemd's journald captures those messages and adds structured metadata, storing them on disk so they survive a reboot. `journalctl -b` filters to one boot, which is essential when several boots are stored. The `-k` option limits output to kernel messages, and `--list-boots` provides the identifiers for earlier boots.

Storage messages show when the kernel discovered disks and mounted the root filesystem. Driver messages show which hardware was detected and whether any driver failed. Firmware and Secure Boot messages confirm the boot path. Comparing two boots can reveal a new driver, a failed mount, or a change in firmware state.

On Windows, boot activity is recorded by providers such as Kernel-Boot and Kernel-General in the System log. Event Viewer can filter by provider and identifier. The Security log records authentication and audit events that occur during startup. `Get-WinEvent` provides the same data from PowerShell using a filter hash table, which is efficient for large logs.

Events that matter in an investigation include an unclean shutdown, a filesystem check at boot, a driver that failed to load, and any change to boot configuration. A bootkit may hide its own messages, so absence of evidence is not proof of a clean boot. Correlating with file integrity and firmware state gives a stronger conclusion.

## Security Analysis

Boot logs are a forensic record of the earliest and most privileged phase of a system. They can show when a machine started, which kernel or boot application was used, and whether components reported errors. This makes them useful for timelines and for detecting tampering.

The defender looks for anomalies. A new boot entry that appears in firmware but not in the log, a kernel version that differs from the installed one, or repeated failed mounts can indicate a problem. A machine that boots into an older kernel after an update may have been redirected. On Windows, an unexpected event from a boot provider or a driver loaded from an unusual path is a finding.

Attackers know these logs exist and may clear them. This is why logs should be forwarded to a central collector and why journald's sealed, signed journal files are valuable. Local analysis still matters, but it should be treated as a starting point rather than the only source.

Mitigation is to enable persistent logging, forward events, and protect log integrity. Limitations include the ring buffer on Linux, which can lose early messages after a long uptime, and the fact that firmware events are often only summarised rather than fully recorded. Combining boot logs with TPM measurements and file integrity closes the gap; see [[TPM-Status-Lab]] and [[File-Integrity-Lab]].

## Verification

- `journalctl --list-boots` shows at least two boots after the practice reboot.
- `journalctl -b -k | grep -i 'Linux version'` prints the running kernel version.
- The boot report script prints all four sections without errors.
- `journalctl -b -1` returns messages from the earlier boot, not the current one.
- On Windows, `Get-WinEvent -LogName System -MaxEvents 20` returns events with timestamps from the current session.
- No log was cleared or rotated, confirmed by comparing event counts at the start and end.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `journalctl --list-boots` shows only one boot | The journal is not persistent or has not seen a reboot | Create `/var/log/journal` with `sudo mkdir -p` and reboot once inside the VM |
| `journalctl -b -k` prints nothing | Kernel messages are filtered by settings | Use `sudo journalctl -b -k` and check the journal configuration |
| `dmesg -T` shows a time discrepancy | Ring buffer timestamps use a different clock | Compare with `journalctl` timestamps and note the difference |
| `grep` finds no Secure Boot lines | Firmware did not report it | Confirm with `mokutil --sb-state` instead of assuming an error |
| `Get-WinEvent` returns access denied | PowerShell is not elevated | Start PowerShell as Administrator |
| Windows boot provider events are missing | Provider logging is disabled or filtered | Check the log with Event Viewer and note the limitation |

## Cleanup

1. Delete the report script with `rm ~/boot-report.sh`.
2. Delete any prepared capture from the VM with `rm` using its exact file name.
3. Confirm no logs were cleared by comparing event counts with the baseline.
4. Shut down `bootlog-vm` and `bootlog-win`.
5. Restore the `bootlog-clean` and `bootlogwin-clean` snapshots.

## Review Questions

1. Why is `journalctl -b` more useful than reading the whole journal?
2. What kind of information do storage and driver messages provide during boot analysis?
3. Which Windows providers record boot activity?
4. Why can an attacker clearing local logs still leave evidence?
5. Name two other data sources that strengthen a boot investigation.

## References

- [journalctl(1) — Linux man-pages project](https://man7.org/linux/man-pages/man1/journalctl.1.html), current. Accessed 2026-11-25.
- [systemd-journald.service(8) — Linux man-pages project](https://man7.org/linux/man-pages/man8/systemd-journald.service.8.html), current. Accessed 2026-11-25.
- [dmesg(1) — Linux man-pages project](https://man7.org/linux/man-pages/man1/dmesg.1.html), current. Accessed 2026-11-25.
- [Get-WinEvent — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent), current. Accessed 2026-11-25.
- [Windows Event Log — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/eventlog/event-logs), current. Accessed 2026-11-25.
- [MITRE ATT&CK, Technique T1070.002: Clear Linux or Mac System Logs — MITRE](https://attack.mitre.org/techniques/T1070/002/), current. Accessed 2026-11-25.
- [NIST SP 800-61 Rev. 2, Computer Security Incident Handling Guide — NIST](https://doi.org/10.6028/NIST.SP.800-61r2), 2012. Accessed 2026-11-25.
