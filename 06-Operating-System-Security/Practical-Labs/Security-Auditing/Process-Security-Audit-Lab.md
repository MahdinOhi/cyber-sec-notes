---
title: Process Security Audit Lab
aliases:
  - Process Security Audit Exercise
  - Cross Platform Process Audit Lab
tags:
  - operating-system-security
  - security-auditing
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process Security Audit Lab

> [!info]+ Key idea
>
> A process audit asks whether the running workload matches what the host is supposed to do. In this lab you inventory processes on a Linux VM and a Windows VM, record parent relationships, users, command lines, and network connections, and compare each observation with an expected baseline.

## Title and Objective

This lab is titled "Auditing process security on Linux and Windows". Its objective is to build a defensible process inventory. You will collect process evidence with native tools on both platforms, identify unexplained entries, and document how to verify them before treating them as findings.

By the end of this lab you will be able to:

1. Define a process baseline for a simple lab host.
2. Collect identifiers, parents, owners, command lines, and listeners on Linux and Windows.
3. Compare observed processes with the baseline.
4. Explain why an unexplained process is a lead, not a conclusion.
5. Describe how durable telemetry improves a point-in-time audit.

The theory behind this lab is in [[Process-Security-Comparison]], [[Process-Inventory-Python]], and [[Windows-Process-Inventory-PS]].

## Difficulty

Intermediate to advanced. The lab spans two platforms and requires careful evidence handling.

## Learning Outcomes

After this lab you can produce a process inventory report, explain each field's evidentiary value, distinguish expected from unexpected processes, and recommend follow-up checks such as Sysmon or audit logs when the snapshot is inconclusive.

## Prerequisites

- An Ubuntu 24.04 LTS VM and a Windows 11 or Server 2022 evaluation VM, each with snapshot support.
- Python 3.11 on Linux and PowerShell on Windows.
- Completion of [[Linux-Process-Monitoring-Lab]] and [[PowerShell-Process-Lab]] is helpful.

## Required Tools

| Platform | Tool | Purpose |
|---|---|---|
| Linux | `ps`, `pstree`, `ss` | Snapshot, tree, and socket evidence |
| Linux | `/proc` | Credentials, command line, and thread data |
| Windows | `Get-Process`, `Get-CimInstance` | Process objects and WMI data |
| Windows | `Get-NetTCPConnection` | Listening ports and owning processes |
| Both | Python or PowerShell | Export structured inventory |

All tools are native to the respective VMs.

## Lab Environment

> [!warning+] Read-only audit in VMs
>
> Take a snapshot named `procaudit-clean` on each VM. Do not stop or alter processes during the audit. Do not collect credentials from command lines into a shared report. All output shown is illustrative and was not generated in the writing environment; identifiers and paths will differ.

Create `~/oslabs/process-audit` on Linux and `C:\Lab\ProcessAudit` on Windows.

## Initial Configuration

Prepare both workspaces:

```bash
# Purpose: prepare the Linux audit directory and confirm tools.
mkdir -p ~/oslabs/process-audit
cd ~/oslabs/process-audit
command -v ps
command -v pstree
command -v ss
```

```powershell
# Purpose: prepare the Windows audit directory and confirm tools.
New-Item -ItemType Directory -Force -Path C:\Lab\ProcessAudit | Out-Null
Set-Location C:\Lab\ProcessAudit
Get-Command Get-CimInstance
Get-Command Get-NetTCPConnection
```

## Safety Requirements

- Use both VMs only; never audit the host without authorisation.
- Keep all commands read-only.
- Do not record passwords or secrets that may appear in command lines.
- Mark unexplained processes as review until verified.
- Treat all sample identifiers and paths as illustrative.

## Step-by-Step Procedure

1. Define a simple baseline for each VM: the expected services, the expected administrative shell, and the expected listeners.
2. On Linux, collect a full process list with identifiers, parents, users, and commands.
3. On Linux, inspect a chosen process's `/proc` status and command line.
4. On Linux, list listening sockets and map them to process identifiers.
5. On Windows, collect `Win32_Process` data including parents, paths, and command lines.
6. On Windows, list listening TCP connections and owning process identifiers.
7. Compare both inventories with the baselines and mark unexplained entries.
8. For one unexplained entry, list three follow-up checks that could verify it.
9. Explain how Sysmon or Linux audit data would add historical context.
10. Remove any sensitive report data during cleanup.

## Commands and Scripts

Linux inventory:

```bash
# Purpose: capture a full process snapshot with parent and user fields.
ps -eo pid,ppid,user,stat,lstart,cmd > process-list.txt

# Purpose: show the tree for the current shell.
pstree -ap $$

# Purpose: inspect one process's credentials and command line.
SELF=$$
grep -E '^(Name|State|Uid|Gid|Threads):' "/proc/$SELF/status"
tr '\0' ' ' < "/proc/$SELF/cmdline"; echo

# Purpose: list listening sockets and their owning processes.
ss -ltnp
```

Windows inventory:

```powershell
# Purpose: collect process identifier, parent, path, and command line.
$procs = Get-CimInstance Win32_Process |
    Select-Object ProcessId, ParentProcessId, Name, ExecutablePath, CommandLine
$procs | Export-Csv -Path .\process-inventory.csv -NoTypeInformation
$procs | Format-Table -AutoSize | Out-String -Width 220

# Purpose: list listening TCP connections with owning processes.
Get-NetTCPConnection -State Listen |
    Select-Object LocalAddress, LocalPort, OwningProcess, State

# Purpose: resolve an owning process identifier to a name.
Get-Process -Id (Get-NetTCPConnection -State Listen | Select-Object -First 1 -ExpandProperty OwningProcess) |
    Select-Object Id, ProcessName, Path
```

## Expected Output

Illustrative Linux output:

```text
  PID  PPID USER    STAT STARTED              CMD
 1910     1 root    S    Tue Nov 25 12:00:02  /usr/lib/systemd/systemd-journald
 2340  1910 labuser S    Tue Nov 25 12:31:10  python3 workload.py
```

```text
LISTEN 0 128 127.0.0.1:631 0.0.0.0:* users:(("cupsd",pid=780,fd=10))
```

Illustrative Windows output:

```text
ProcessId ParentProcessId Name           ExecutablePath
--------- --------------- ----           --------------
 7412       6180          notepad.exe    C:\Windows\System32\notepad.exe
 4820       5120          svchost.exe    C:\Windows\System32\svchost.exe
```

```text
LocalAddress LocalPort OwningProcess State
------------ --------- ------------- -----
0.0.0.0      135       1240          Listen
127.0.0.1    5357       4             Listen
```

All values are examples. A process owned by PID 4 on Windows is the System process, which normally owns kernel-mode listeners.

## Technical Explanation

A point-in-time process snapshot is a list of current state. It answers what is running now, but not what ran earlier. Each field has different value. The executable path is strong evidence because it identifies the file that was loaded. The command line adds intent but can be changed by a process after launch. The parent identifier gives lineage but changes if the parent exits. The start time helps compare with known events.

Listeners are important because they show which processes accept inbound connections. On Linux `ss -ltnp` reports the address, port, and owning process. On Windows `Get-NetTCPConnection` reports similar data with an `OwningProcess` field. A listener on a high port owned by an unexpected binary deserves follow-up.

Durable telemetry solves the history problem. Sysmon records process creation with command lines and parent images. Linux audit rules can record executions. Central collection protects evidence from local clearing. This is why a process audit is usually paired with log review, as shown in [[Event-Log-Analysis-Lab]] and [[Sysmon-Process-Lab]].

```mermaid
flowchart TD
    A["Define expected process baseline"] --> B["Collect Linux process evidence"]
    A --> C["Collect Windows process evidence"]
    B --> D["Compare and classify"]
    C --> D
    D --> E["Unexplained entry"]
    E --> F["Verify with logs sockets and file path"]
    F --> G["Confirm benign or escalate"]
```

## Security Analysis

Process auditing is a detection activity with a high false-positive rate. Systems legitimately start short-lived helpers, installers, and update processes. A process list may miss a malicious process that ran and exited before the snapshot. An attacker can rename a process or inject code into a legitimate one, making the listing look normal.

A good workflow starts with a baseline and then investigates deviations. Checks include the executable path, signature or package ownership, command line, parent, user, working directory, and network connections. On Windows, Sysmon hashes and integrity levels add strength. On Linux, package verification can confirm whether a binary belongs to an installed package.

Evidence handling matters. Command lines can contain credentials, tokens, or personal data. Reports should be stored with restricted permissions and deleted after assessment. Findings should be described as leads until corroborated by independent evidence.

## Verification

- A complete process list is captured on both VMs.
- Parent identifiers are present for every process except the root of the tree.
- The `/proc` status and command line of a chosen process are readable.
- Listening sockets are mapped to owning process identifiers.
- The Windows CSV contains the expected columns.
- Each unexplained entry has at least three proposed follow-up checks.
- No process was stopped or modified by the audit.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `ss` shows no owner column | Running without sufficient privileges | Inspect as the same user or use `sudo ss -ltnp` inside the VM |
| Windows `CommandLine` is empty | Protected process or privilege gap | Note the gap and rely on Sysmon or audit data |
| `Get-NetTCPConnection` shows PID 4 | System process owns kernel listener | Record it as expected rather than suspicious |
| `pstree` not found | `psmisc` not installed | Install it inside the Linux VM |
| CSV contains only headers | Property names differ by PowerShell version | Check `Get-CimInstance Win32_Process` output and adjust |
| Too many processes to review | Baseline undefined | Define the expected workload first and filter by user or parent |

## Cleanup

1. Remove the Linux inventory: `rm -rf ~/oslabs/process-audit`.
2. Remove the Windows inventory: `Remove-Item -Recurse -Force C:\Lab\ProcessAudit`.
3. Confirm no process was changed during the audit.
4. Shut down both VMs and restore their `procaudit-clean` snapshots.

## Review Questions

1. Which process field is strongest evidence of what was executed?
2. Why can a parent identifier change over time?
3. Why does a point-in-time snapshot miss some malicious activity?
4. How does Sysmon improve a Windows process audit?
5. Give three follow-up checks for an unexplained listener.
6. Why should process reports be handled as sensitive data?

## References

- [proc(5) — Linux man-pages](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [ss(8) — Linux man-pages](https://man7.org/linux/man-pages/man8/ss.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Get-CimInstance — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/cimcmdlets/get-ciminstance) — Microsoft, current. Accessed 2026-11-25.
- [Get-NetTCPConnection — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection) — Microsoft, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Process Discovery](https://attack.mitre.org/techniques/T1057/) — MITRE, current. Accessed 2026-11-25.
- [NIST SP 800-61 Rev. 2: Computer Security Incident Handling Guide](https://doi.org/10.6028/NIST.SP.800-61r2) — NIST, 2012. Accessed 2026-11-25.
