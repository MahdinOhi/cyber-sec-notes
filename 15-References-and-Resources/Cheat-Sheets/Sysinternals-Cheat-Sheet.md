---
title: Sysinternals Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: advanced
status: UNVERIFIED
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - windows
  - sysinternals
  - process-analysis
url: https://learn.microsoft.com/en-us/sysinternals/
related_modules:
  - 02-System-Security/
  - 06-Operating-System-Security/
  - 09-Digital-Forensics/
  - 10-Malware-Analysis/
  - 15-References-and-Resources/
---

# Sysinternals Cheat Sheet

> [!info]+ Key idea
>
> Sysinternals is a Microsoft-published suite of Windows diagnostic tools. It exposes processes, handles, registry activity, autostart locations, and permissions at a depth that built-in tools do not provide.

## 1. Topic and Purpose

The Sysinternals suite addresses questions that Task Manager and Event Viewer cannot answer easily: which process holds a file handle, which program wrote a registry value, which executables start automatically, and who can access a sensitive object. The tools are widely used for troubleshooting, hardening, and incident response in authorized environments.

This cheat sheet introduces Process Explorer, Process Monitor, Autoruns, TCPView, Handle, PsList, PsInfo, AccessChk, Sigcheck, WinObj, and BGInfo. It gives command-line flags for the tools that support them, explains output, and notes common errors. PsExec is mentioned only as an administrative tool for owned lab hosts; no lateral movement or evasion workflow is described.

Deeper malware analysis belongs in `10-Malware-Analysis/`. Formal evidence work belongs in `09-Digital-Forensics/`.

> [!warning]+ Trust and authorization
>
> Download Sysinternals tools only from Microsoft. Run them on lab systems you own. Some tools require elevated privileges and can change system state when misused.

## 2. Prerequisites

- A Windows lab machine with an account that can run diagnostic tools.
- The Sysinternals suite from the official Microsoft site. Many tools can run without installation.
- Basic Windows process and registry concepts.
- Familiarity with [[Windows-Administration-Cheat-Sheet]] and [[Windows-Event-Logs-Cheat-Sheet]].

## 3. Command Summary

| Tool | Purpose | Basic syntax or launch |
|---|---|---|
| Process Explorer | Process tree, DLLs, handles | `procexp.exe` |
| Process Monitor | Real-time file, registry, process activity | `procmon.exe` |
| Autoruns | Autostart locations | `autoruns.exe` |
| Autoruns command line | Export autostart entries | `autorunsc.exe -a -c` |
| TCPView | Sockets and owning processes | `tcpview.exe` |
| Handle | Find open handles | `handle.exe -p 1234` |
| PsList | List process details | `pslist.exe` |
| PsInfo | System information | `psinfo.exe` |
| AccessChk | Audit effective permissions | `accesschk.exe -w -u "Users" C:\Lab` |
| Sigcheck | Verify signatures and hashes | `sigcheck.exe -v -h lab.exe` |
| WinObj | Object Manager namespace | `winobj.exe` |
| BGInfo | Desktop system information | `bginfo.exe` |
| PsExec | Remote administration on owned lab hosts | `psexec.exe \\LABHOST -i cmd` |

## 4. Syntax and Parameters

### Process Explorer

Process Explorer shows a process tree, CPU and memory usage, loaded DLLs, handles, and threads. The lower pane can display handles or DLLs for the selected process. The Verify Image Signatures option checks digital signatures. The Find menu can locate a handle or DLL by name, which helps identify which process locks a file.

Use the process properties dialog to inspect the image path, command line, parent process, and environment. A process with an unusual parent or an image path in a writable user directory is an indicator that needs corroboration.

### Process Monitor

Process Monitor captures file system, registry, process, thread, and network activity in real time. Each row includes time, process name, PID, operation, path, result, and detail. Filters narrow the view; a filter on a synthetic path such as `C:\Lab\test.txt` makes a lab experiment readable.

```text
Operation is RegSetValue
Path contains Lab
Result is SUCCESS
```

This is a filter description, not a script. In the graphical tool, use the Filter menu and add rules. Right-click a row and choose Exclude to remove noise. `Ctrl+E` pauses capture, and `Ctrl+X` clears the display. Boot logging records activity across a restart, which requires careful lab use.

### Autoruns

Autoruns enumerates autostart locations: Run keys, startup folders, services, drivers, scheduled tasks, browser helpers, and more. It can hide signed Microsoft entries so that third-party items stand out. The `Logon`, `Services`, and `Scheduled Tasks` tabs are the most commonly reviewed.

```cmd
autorunsc.exe -a -c
```

`-a` includes all autostart locations, and `-c` prints CSV output. Additional options control scanning scope and signature verification; check `autorunsc.exe -?` in the lab for the exact list. Entries should be researched before disablement.

### TCPView

TCPView shows endpoints, state, and owning process. It updates live and colour-codes state changes. It is the graphical equivalent of combining `netstat -ano` with `tasklist`. Use it to confirm which lab process owns a listener.

### Handle

`handle.exe` lists open handles by process or finds handles to a named object. `-p PID` restricts output to one process. Searching a file path shows which process holds it open, which is useful when a lab file cannot be renamed or deleted.

```cmd
handle.exe -p 1234
handle.exe C:\Lab\synthetic.txt
```

Output includes handle type and name. Handle identifiers are process-specific and change between runs.

### PsList and PsInfo

`pslist.exe` prints process details including CPU time, memory, threads, and priority. `-d` shows thread detail and `-m` shows memory detail. `psinfo.exe` reports OS version, computer name, uptime, and hotfix information.

```cmd
pslist.exe
pslist.exe -d
psinfo.exe
```

### AccessChk

`accesschk.exe` reports effective permissions on files, registry keys, services, and objects. `-w` shows which users or groups have write access. `-u` suppresses errors. Specifying a principal restricts output to that account.

```cmd
accesschk.exe -w -u "Users" C:\Lab
accesschk.exe -w "LabUser" HKLM\SOFTWARE\Lab
```

This is one of the most useful tools for finding overly permissive ACLs in a lab hardening exercise.

### Sigcheck

`sigcheck.exe` verifies digital signatures and can compute hashes. `-v` prints detailed version information, and `-h` computes hashes. A missing or invalid signature is an indicator, not proof of malicious intent; unsigned internal tools are common.

```cmd
sigcheck.exe -v -h lab.exe
```

### WinObj and BGInfo

WinObj displays the Object Manager namespace, including devices, drives, and synchronization objects. BGInfo writes system information to the desktop wallpaper, which is useful for labelling lab machines. Neither tool changes core system configuration by itself.

### PsExec administrative use

`psexec.exe \\LABHOST -i cmd` opens an interactive command prompt on an owned lab host. It is a remote administration tool and must be used only with explicit authorization. Do not use it for lateral movement, credential capture, or evasion. Prefer PowerShell remoting where policy permits.

## 5. Practical Examples

### Example 1 — Find the process holding a lab file

```cmd
handle.exe C:\Lab\synthetic.txt
```

The output names the owning process and PID. Confirm with Process Explorer before taking action.

### Example 2 — Monitor a synthetic registry write

1. Start Process Monitor.
2. Add a filter: `Path contains Lab`.
3. Start capture.
4. Change a lab-only registry value with `reg add HKCU\Software\Lab /v Test /d synthetic /f`.
5. Stop capture and locate the `RegSetValue` row.

The row shows the process name, operation, path, and result. This is a lab demonstration of registry monitoring.

### Example 3 — Export autostart entries

```cmd
autorunsc.exe -a -c > C:\Lab\autoruns.csv
```

Purpose: create a baseline of autostart entries. Prerequisites: permission to read the locations. Output: CSV with one entry per line. Error handling: some entries may be inaccessible without elevation. Security: store the baseline with synthetic data only. Code validation: `NOT_TESTED`.

### Example 4 — Audit write access in a lab folder

```cmd
accesschk.exe -w -u "Users" C:\Lab
```

Any group with write access should be intentional. Unexpected write access is a hardening finding.

### Example 5 — Verify a lab executable

```cmd
sigcheck.exe -v -h C:\Lab\labtool.exe
```

Record the signer, hash, and version in the lab report. Compare against a known baseline in later exercises.

## 6. Output Format

Illustrative `handle.exe` output:

```text
labapp.exe         pid: 1234   type: File   C:\Lab\synthetic.txt
```

Illustrative `autorunsc.exe -a -c` line:

```text
"HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run","LabHelper","C:\Lab\helper.exe","","",""
```

Illustrative `sigcheck.exe` fields:

```text
Product:     Lab Tool
Version:     1.0.0.0
Company:     Synthetic Lab
Verified:    Signed
SHA256:      synthetichashvalue
```

All values are synthetic and shown for format only. No tool was executed in this environment.

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| Access denied | Insufficient privilege | Run an elevated lab session |
| Process Monitor shows too many events | No filter | Add path or process filters immediately |
| Autoruns shows unsigned entries | Normal third-party software | Verify each entry before acting |
| `handle.exe` finds no handle | File not open or wrong path | Open the file in a lab application and retry |
| `accesschk` output is empty | Wrong principal spelling | Use an exact group name or SID |
| Sigcheck reports unverified | Unsigned or corrupt file | Investigate; do not assume malware |
| PsExec connection fails | Remote administration disabled or credentials wrong | Configure the lab host and use authorized credentials |
| Process Explorer symbols missing | Symbol configuration | Configure symbols in Options if needed |

## 8. Troubleshooting

1. Run the simplest query first, such as `pslist.exe`.
2. Elevate only when the tool requires it.
3. Apply filters before long captures in Process Monitor.
4. Use Process Explorer to cross-check a handle or DLL finding.
5. Confirm suspicious autostart entries against the file path and signature.
6. Check ACLs with AccessChk when access behaves unexpectedly.
7. Save reports with timestamps and hashes in the lab.
8. Record tool version because output fields change between releases.

## 9. Security Considerations

- Download tools only from Microsoft. A modified Sysinternals binary is a supply-chain risk.
- The tools are powerful diagnostic utilities. Run them only on authorized lab hosts.
- Process Monitor can capture sensitive paths and registry values. Redact before saving.
- Autoruns can disable startup entries, which can break a lab machine. Research before acting.
- PsExec is an administrative remote execution tool. Use it only with explicit authorization.
- A signature check is one signal. Unsigned software may be legitimate; signed software may be misused.
- Treat tool findings as observations to corroborate with event logs and baseline data.
- Remove downloaded tools from the lab when the exercise ends if they are no longer needed.

## 10. Related Notes

- [[Windows-Administration-Cheat-Sheet]] — built-in administrative tools.
- [[Windows-Event-Logs-Cheat-Sheet]] — event log correlation.
- [[Process-Management-Cheat-Sheet]] — Linux process comparison.
- [[Windows-Event-Logs-Cheat-Sheet]] — Sysmon event source when installed.
- `Cheat-Sheets/Volatility-Cheat-Sheet.md` — memory analysis comparison when that note is available.

## 11. Building a Lab Baseline

A baseline is a record of normal state. With Sysinternals, a useful baseline includes autoruns output, a list of listening ports, a process list with image paths, and the signature status of key executables. Collect these on a clean lab machine before running any experiment. Later comparisons show what changed.

```cmd
autorunsc.exe -a -c > C:\Lab\baseline-autoruns.csv
pslist.exe > C:\Lab\baseline-processes.txt
sigcheck.exe -v C:\Windows\System32\svchost.exe > C:\Lab\baseline-sigcheck.txt
```

Purpose: capture a small baseline. Prerequisites: permission to write to `C:\Lab`. Dependencies: Sysinternals tools in the working directory or on `PATH`. Output: three text files. Error handling: some entries require elevation. Security: store baselines with synthetic data and restrict access. Code validation: `NOT_TESTED`.

Compare files with `fc` in Command Prompt or `Compare-Object` in PowerShell. A difference is a lead to investigate, not a finding by itself. Software installation, updates, and lab exercises legitimately change autoruns and process lists.

When using Process Monitor for an investigation, start with a narrow filter and a short capture. A broad capture produces hundreds of thousands of events and becomes unusable. Save captures with a descriptive name and record the filter rules used, because the filter is part of the evidence context.

Sysmon, another Sysinternals tool, writes detailed process, network, and file events into the Windows event log. It is a producer of evidence rather than an interactive viewer. Query its events with `Get-WinEvent` as described in [[Windows-Event-Logs-Cheat-Sheet]]. Sysmon configuration is version-sensitive, so record the configuration file hash in the lab notes.

## References

- [Sysinternals documentation](https://learn.microsoft.com/en-us/sysinternals/) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Process Monitor documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/procmon) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Autoruns documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Sigcheck documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sigcheck) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Windows Sysinternals Suite download](https://learn.microsoft.com/en-us/sysinternals/downloads/sysinternals-suite) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
