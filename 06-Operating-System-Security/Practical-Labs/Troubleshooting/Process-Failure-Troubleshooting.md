---
title: Process Failure Troubleshooting
aliases:
  - Process Crash Lab
  - Service Failure Diagnostics Exercise
tags:
  - operating-system-security
  - troubleshooting
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process Failure Troubleshooting

> [!info]+ Key idea
>
> A process that crashes or hangs leaves clues in service state, journals, exit codes, and dumps. In this lab you generate a controlled failure in a Linux service and a Windows process, then use a staged method to find why it stopped and what to fix.

## Title and Objective

This lab is titled "Diagnosing process crashes and hangs". Its objective is to build a workflow that separates exit reasons from root causes. You will inspect a failed Linux service with `systemctl` and `journalctl`, trace a child process with `strace`, and read Windows Application Error events for a controlled process failure.

By the end of this lab you will be able to:

1. Read service status, exit codes, and journal entries on Linux.
2. Distinguish a clean exit, a signal termination, and a crash.
3. Use `strace` to see the last calls before a failure.
4. Read Windows Event ID 1000 Application Error records.
5. Explain how to verify a fix rather than assume one.

The theory behind this lab is in [[Process-States-and-Lifecycle-OS]], [[Signals-OS]], [[Windows-Event-Logs-OS]], and [[Process-Monitoring-Architecture]].

## Difficulty

Intermediate to advanced. The lab uses two platforms and several evidence sources.

## Learning Outcomes

After this lab you can follow a staged process-failure workflow, interpret exit codes and signals, correlate a journal entry with a process action, and document a verified fix.

## Prerequisites

- An Ubuntu 24.04 LTS VM and a Windows 11 or Server 2022 evaluation VM, each with snapshot support.
- `systemd`, `journalctl`, `strace`, and Python 3 on Linux.
- PowerShell and Event Viewer on Windows.
- Completion of [[Linux-Process-Monitoring-Lab]] is helpful.

## Required Tools

| Platform | Tool | Purpose |
|---|---|---|
| Linux | `systemctl`, `journalctl` | Service state and logs |
| Linux | `strace`, `gdb` | Last system calls and backtrace |
| Linux | `ps`, `/proc` | Process state and zombie detection |
| Windows | `Get-WinEvent` | Application Error events |
| Windows | `Get-Process`, Task Manager | Live process state |

Install `strace` inside the Linux VM with `sudo apt install strace`. All Windows tools are built in.

## Lab Environment

> [!warning+] Controlled failures in VMs
>
> Take snapshots named `procfix-clean` and `procfix-win-clean` before starting. Do not stop real services on the host. Use only the lab service and lab process created here. All output shown is illustrative and was not generated in the writing environment; identifiers and messages will differ.

Create `~/oslabs/process-trouble` on Linux and `C:\Lab\ProcessTrouble` on Windows.

## Initial Configuration

Create a lab service on Linux:

```bash
# Purpose: create a lab service that exits with a controlled error.
mkdir -p ~/oslabs/process-trouble
cat > ~/oslabs/process-trouble/fail_service.py <<'PY'
import sys
import time

print("lab service starting", flush=True)
time.sleep(5)
print("lab service failing", flush=True)
sys.exit(3)
PY
sudo tee /etc/systemd/system/labfail.service > /dev/null <<'INI'
[Unit]
Description=Lab failing service

[Service]
Type=simple
ExecStart=/usr/bin/python3 /home/lab/oslabs/process-trouble/fail_service.py
Restart=no

[Install]
WantedBy=multi-user.target
INI
sudo systemctl daemon-reload
```

Prepare Windows:

```powershell
# Purpose: prepare the directory and record the current log state.
New-Item -ItemType Directory -Force -Path C:\Lab\ProcessTrouble | Out-Null
Set-Location C:\Lab\ProcessTrouble
Get-WinEvent -FilterHashtable @{LogName='Application'; Id=1000; StartTime=(Get-Date).AddHours(-2)} -MaxEvents 3 -ErrorAction SilentlyContinue
```

## Safety Requirements

- Run all failures inside the VMs.
- Do not set `Restart=always` on a service that loops, because it can flood logs.
- Do not kill system processes to create a failure.
- Treat all sample exit codes and event values as illustrative.
- Restore the clean snapshots at the end.

## Step-by-Step Procedure

1. Start the lab service and wait for it to fail.
2. Read `systemctl status labfail.service` and record the exit code.
3. Read the journal for the unit and identify the last message before exit.
4. Run the Python script directly under `strace` and inspect the final calls.
5. Explain the difference between exit code 3 and termination by a signal.
6. Check for zombie processes with `ps -eo pid,ppid,stat,cmd | grep defunct`.
7. On Windows, start a process that exits with a non-zero code and read Event ID 1000 if an unhandled exception occurs.
8. Use a small PowerShell script that throws an exception to generate an Application Error record.
9. Correlate the event's exception code with the observed behaviour.
10. Apply a fix in the lab source and verify the service now exits cleanly.

## Commands and Scripts

Linux diagnosis:

```bash
# Purpose: start the lab service and let it fail.
sudo systemctl start labfail.service
sleep 7
systemctl status labfail.service --no-pager

# Purpose: read the journal for the failed unit.
journalctl -u labfail.service --since '5 minutes ago' --no-pager

# Purpose: trace the script directly and inspect the ending.
strace -f -tt -e trace=write,exit_group -o trace.txt python3 ~/oslabs/process-trouble/fail_service.py
tail -n 10 trace.txt

# Purpose: check for zombies and read the exit status.
ps -eo pid,ppid,stat,cmd | grep '[d]efunct' || echo "no zombies"
systemctl show labfail.service -p ExecMainStatus -p ExecMainCode
```

Windows diagnosis:

```powershell
# Purpose: create a script that stops with an unhandled exception.
Set-Content -Path .\crash.ps1 -Value 'throw "lab failure"'
powershell.exe -ExecutionPolicy Bypass -File .\crash.ps1

# Purpose: read Application Error events after the failure.
Get-WinEvent -FilterHashtable @{LogName='Application'; Id=1000; StartTime=(Get-Date).AddMinutes(-10)} -MaxEvents 3 |
    Select-Object TimeCreated, Id, Message | Format-List

# Purpose: observe a running process and its state.
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5 Id, ProcessName, Responding
```

## Expected Output

Illustrative Linux service status:

```text
● labfail.service - Lab failing service
     Loaded: loaded (/etc/systemd/system/labfail.service; disabled)
     Active: failed (Result: exit-code) since Tue 2026-11-25 14:20:03 UTC
    Process: 32210 ExecStart=/usr/bin/python3 /home/lab/.../fail_service.py (code=exited, status=3)
```

Illustrative journal output:

```text
labfail.service[32210]: lab service starting
labfail.service[32210]: lab service failing
systemd[1]: labfail.service: Main process exited, code=exited, status=3/FAILURE
```

Illustrative trace ending:

```text
14:20:03.112310 write(1, "lab service failing\n", 20) = 20
14:20:03.112520 exit_group(3) = ?
```

Illustrative Windows event fragment:

```text
Faulting application name: powershell.exe
Exception code: 0xe0434352
```

Exception code `0xe0434352` is a .NET exception marker. The exact record depends on how the process handles the throw; record what the VM shows.

## Technical Explanation

Process termination has several forms. A clean exit returns a numeric status chosen by the program. Termination by signal is reported by systemd as a signal name such as `SIGSEGV`. A crash from an invalid memory access is a signal-based termination and may produce a core dump. A zombie is a process that has exited but whose parent has not reaped it.

Linux services are managed by systemd. `systemctl status` shows the current state and the last result. `journalctl -u` shows records emitted by the unit. `systemctl show -p ExecMainStatus` exposes the raw exit status. `strace` reveals the final system calls and helps confirm whether the program reached its exit path or died earlier.

Windows writes Application Error events when an application terminates unexpectedly. Event ID 1000 includes the process name, exception code, and faulting module. These records complement the Security log's process-creation events and Sysmon telemetry. A process that simply returns a non-zero exit code may not generate Event ID 1000, which is an important limitation.

```mermaid
flowchart TD
    A["Process stops unexpectedly"] --> B{"Managed by systemd?"}
    B -->|"yes"| C["Read systemctl status and journal"]
    B -->|"no"| D["Check parent and exit code"]
    C --> E{"Signal or exit status?"}
    E -->|"signal"| F["Check crash dump and memory error"]
    E-->|"exit code"| G["Read application log and trace"]
    D --> G
    G --> H["Apply fix and verify"]
```

## Security Analysis

A process failure can be a bug, a configuration error, a dependency outage, or an attack. Repeated crashes of a security tool may indicate an attacker disabling it. A service that exits because a required file is missing may reveal a permission problem. Diagnosing the cause from status alone is unreliable; logs and traces provide the context.

Exit codes are conventions, not universal truth. Many programs use zero for success and non-zero for failure, but the meaning of a specific value depends on the program. Systemd's `Result: exit-code` tells you the process returned normally with a failure status, not that the kernel killed it. Confusing these leads to the wrong fix.

Verification is essential. After changing a script or configuration, restart the service and confirm it stays in the active state. Check the journal for a new success message. On Windows, confirm that no new Event ID 1000 records appear after the corrected code runs.

## Verification

- The lab service fails with a recorded exit status of 3.
- The journal shows the last application message before exit.
- The trace shows the final `write` and `exit_group` calls.
- No zombies remain after the test.
- Windows Application Error events are read or recorded as not observed.
- The process state is checked with `Get-Process`.
- After the fix, the Linux service reaches active state and stays running.
- Both VMs are restored to clean snapshots.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `systemctl status` shows `not found` | Unit file not reloaded | Run `sudo systemctl daemon-reload` and retry |
| Service fails before logging | Python path or permissions wrong | Check `ExecStart` and run the script directly |
| `strace` file is empty | Program not executed or trace filter too narrow | Run the script directly and widen the filter |
| Zombie persists | Parent did not reap the child | Note the parent identifier and restore the snapshot |
| No Event ID 1000 record | Process handled the exception or returned normally | Record as not observed; do not invent a crash |
| Fix does not hold | Old script cached or service not restarted | Reload the daemon and restart the service |

## Cleanup

1. Stop and disable the lab service inside the Linux VM.
2. Delete `/etc/systemd/system/labfail.service` and reload the daemon.
3. Remove `~/oslabs/process-trouble` and `C:\Lab\ProcessTrouble`.
4. Shut down both VMs and restore the `procfix-clean` and `procfix-win-clean` snapshots.

## Review Questions

1. What does `Result: exit-code` tell you about a failed service?
2. How does a signal termination differ from a clean non-zero exit?
3. What can `strace` reveal that `systemctl status` cannot?
4. What is a zombie process and why does it persist?
5. Which fields does Windows Event ID 1000 provide?
6. Why must a fix be verified with a fresh run?

## References

- [systemctl(1) — Linux man-pages](https://man7.org/linux/man-pages/man1/systemctl.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [journalctl(1) — Linux man-pages](https://man7.org/linux/man-pages/man1/journalctl.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [strace(1) — Linux man-pages](https://man7.org/linux/man-pages/man1/strace.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [wait(2) — Linux man-pages](https://man7.org/linux/man-pages/man2/wait.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Event ID 1000 — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/wer/windows-error-reporting) — Microsoft, current. Accessed 2026-11-25.
- [Get-Process — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-process) — Microsoft, current. Accessed 2026-11-25.
