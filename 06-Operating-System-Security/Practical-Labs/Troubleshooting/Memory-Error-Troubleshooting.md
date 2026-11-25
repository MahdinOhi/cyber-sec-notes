---
title: Memory Error Troubleshooting
aliases:
  - Memory Error Lab
  - Crash and OOM Diagnostics Exercise
tags:
  - operating-system-security
  - troubleshooting
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Memory Error Troubleshooting

> [!info]+ Key idea
>
> Memory problems appear as kernel out-of-memory kills, application crashes, silent corruption, or system checks. In this lab you generate each class inside VMs, collect the diagnostic evidence, and explain which tool answers which question.

## Title and Objective

This lab is titled "Diagnosing memory errors and crashes". Its objective is to build a layered diagnostic workflow. You will trigger an out-of-memory condition and a local program crash in a Linux VM, inspect kernel and debugger evidence, then read Windows bugcheck records from a controlled VM crash.

By the end of this lab you will be able to:

1. Distinguish kernel out-of-memory events from application memory errors.
2. Read OOM messages from the kernel log.
3. Use AddressSanitizer or Valgrind to locate an invalid memory access.
4. Inspect a core dump with `gdb` and read a backtrace.
5. Read Windows System log Event ID 1001 and explain what a minidump contains.

The theory behind this lab is in [[Memory-Corruption-Detection]], [[AddressSanitizer]], [[Valgrind]], [[GDB-Basics]], and [[Memory-Protection-Limitations]].

## Difficulty

Advanced. The lab combines kernel logs, debuggers, and crash dumps across two platforms.

## Learning Outcomes

After this lab you can classify a memory symptom, collect the right evidence, explain what a backtrace shows, and avoid common mistakes such as blaming memory size for a software bug.

## Prerequisites

- An Ubuntu 24.04 LTS VM and a Windows 11 or Server 2022 evaluation VM, each with snapshot support.
- `gcc`, `gdb`, `valgrind`, and `coredumpctl` in the Linux VM where available.
- PowerShell and Event Viewer in the Windows VM.
- Completion of [[AddressSanitizer-Lab]] is helpful.

## Required Tools

| Platform | Tool | Purpose |
|---|---|---|
| Linux | `dmesg`, `journalctl` | Read kernel OOM messages |
| Linux | `free`, `vmstat`, `/proc/meminfo` | Observe memory pressure |
| Linux | `coredumpctl`, `gdb` | Inspect a saved core dump |
| Linux | `valgrind`, ASan | Detect invalid accesses and leaks |
| Windows | `Get-WinEvent` | Read bugcheck event 1001 |
| Windows | WinDbg | Analyse a minidump with `!analyze -v` |

Install Linux tools inside the VM with `sudo apt install gdb valgrind systemd-coredump`. WinDbg is installed from the Windows SDK inside the Windows VM.

## Lab Environment

> [!warning+] Crash generation in disposable VMs
>
> Take snapshots named `memdiag-clean` and `memdiag-win-clean` before starting. The Linux OOM test starves a process inside the VM, and the Windows test may trigger a controlled bugcheck. Do not run these steps on a host. All output shown is illustrative and was not generated in the writing environment; addresses, times, and identifiers will differ.

## Initial Configuration

Prepare the Linux workspace and record the memory baseline:

```bash
# Purpose: create the lab directory and record the starting memory state.
mkdir -p ~/oslabs/memory-trouble
cd ~/oslabs/memory-trouble
free -h
head -n 8 /proc/meminfo
ulimit -c unlimited
```

Prepare the Windows workspace:

```powershell
# Purpose: prepare the directory and confirm crash dump settings.
New-Item -ItemType Directory -Force -Path C:\Lab\MemoryTrouble | Out-Null
Set-Location C:\Lab\MemoryTrouble
Get-ChildItem C:\Windows\Minidump -ErrorAction SilentlyContinue
Get-WinEvent -FilterHashtable @{LogName='System'; Id=1001} -MaxEvents 3 -ErrorAction SilentlyContinue
```

## Safety Requirements

- Run all tests inside the VMs with verified snapshots.
- Do not change host memory settings or host registry values.
- Do not use `verifier` on a production machine; if used at all, keep it inside the VM and remove it immediately.
- Keep `ulimit -c unlimited` scoped to the lab shell.
- Treat all sample addresses and events as illustrative.

## Step-by-Step Procedure

1. On Linux, run a small allocation loop under a strict virtual memory limit until `malloc` fails.
2. Read kernel and application evidence for the failure.
3. Compile a program with a deliberate invalid write and run it under AddressSanitizer.
4. Compile the same program without ASan, allow a core dump, and open the core with `gdb`.
5. Run the program under Valgrind and compare the report with the ASan report.
6. Classify which tool found the bug earliest and with the most context.
7. On Windows, read existing Event ID 1001 records and, if present, open a minidump with WinDbg.
8. Run `!analyze -v` in WinDbg and record the bugcheck code and probable cause.
9. Explain the difference between an application crash and a system bugcheck.
10. Restore both VMs to their clean snapshots.

## Commands and Scripts

Linux OOM and application diagnostics:

```bash
# Purpose: compile a small program with an out of bounds write.
printf '#include <stdlib.h>\nint main(void){char *p=malloc(8);p[9]=1;return p[9];}\n' > invalid.c
gcc -g -O0 -fsanitize=address -o invalid-asan invalid.c
gcc -g -O0 -o invalid-plain invalid.c

# Purpose: run the instrumented build and capture the report.
ASAN_OPTIONS=detect_leaks=1 ./invalid-asan 2> asan-report.txt
grep -E 'ERROR: AddressSanitizer|SUMMARY' asan-report.txt

# Purpose: run the plain build and inspect the core with gdb.
./invalid-plain
coredumpctl list
coredumpctl info invalid-plain | head -n 20

# Purpose: run under Valgrind for a second independent report.
valgrind --leak-check=full ./invalid-plain 2> valgrind-report.txt
grep -E 'Invalid write|definitely lost|ERROR SUMMARY' valgrind-report.txt

# Purpose: read kernel memory pressure messages.
dmesg -T | grep -i -E 'oom|out of memory|killed process' | tail -n 10
journalctl -k --since '1 hour ago' | grep -i oom | tail -n 10
free -h
```

Windows dump analysis:

```powershell
# Purpose: read bugcheck records from the System log.
Get-WinEvent -FilterHashtable @{LogName='System'; Id=1001; StartTime=(Get-Date).AddDays(-7)} -MaxEvents 5 |
    Select-Object TimeCreated, Id, Message | Format-List

# Purpose: list minidump files for WinDbg analysis.
Get-ChildItem C:\Windows\Minidump -Filter *.dmp |
    Select-Object Name, Length, LastWriteTime
```

In WinDbg, open a `.dmp` file and run:

```text
!analyze -v
lm
!thread
```

`!analyze -v` summarises the bugcheck. `lm` lists loaded modules. `!thread` shows the current thread stack. WinDbg commands are entered in its graphical interface; they are not PowerShell commands.

## Expected Output

Illustrative ASan report excerpt:

```text
ERROR: AddressSanitizer: heap-buffer-overflow on address 0x60200000001a
WRITE of size 1 at 0x60200000001a thread T0
SUMMARY: AddressSanitizer: heap-buffer-overflow invalid.c:2 in main
```

Illustrative `coredumpctl` excerpt:

```text
TIME                            PID   UID  GID SIG COREFILE  EXE
Tue 2026-11-25 14:02:11 UTC     31240 1000 1000  11 present   /home/lab/oslabs/memory-trouble/invalid-plain
```

Illustrative Valgrind excerpt:

```text
Invalid write of size 1
ERROR SUMMARY: 1 errors from 1 contexts
```

Illustrative Windows bugcheck record:

```text
TimeCreated : 11/25/2026 2:10:14 PM
Id          : 1001
Message     : The computer has rebooted from a bugcheck. The bugcheck was: 0x0000003a.
```

Bugcheck `0x3A` is `SYSTEM_SERVICE_EXCEPTION`. The code varies by scenario; record what the VM actually shows rather than expecting this value.

## Technical Explanation

Memory failures fall into three classes. Resource exhaustion happens when the kernel cannot allocate memory for a process and invokes the out-of-memory killer. Application memory errors are invalid accesses inside a process, such as writes past an allocation or use after free. System crashes are kernel or driver failures that stop the whole machine and produce a bugcheck on Windows or a panic on Linux.

Each class has a different evidence source. OOM events appear in the kernel log with the selected process and its memory score. Application errors are invisible in kernel logs but can be caught by ASan or Valgrind during testing, or by a core dump after a crash. A core dump is a snapshot of a process's memory and register state at the moment of failure. A debugger reads it and reconstructs the call stack.

Windows bugchecks write a dump file and an Event ID 1001 record with the stop code and parameters. WinDbg uses symbol files to map addresses to function names. The `!analyze -v` command summarises the stop code and suggests a probable cause, which may be a driver or a module. Like all automated analysis, it is a starting point rather than proof.

```mermaid
flowchart TD
    A["Memory symptom observed"] --> B{"Whole system stopped?"}
    B -->|"yes"| C["Read kernel panic or Windows bugcheck"]
    B -->|"no"| D{"Process terminated by kernel?"}
    D -->|"yes"| E["Read OOM log and memory pressure"]
    D -->|"no"| F["Use ASan Valgrind or core dump"]
    C --> G["Analyse dump with debugger"]
    E --> H["Check process limits and workload"]
    F --> G
```

## Security Analysis

Memory bugs are both reliability and security issues. An out-of-bounds write can corrupt data, crash a process, or become an execution path. The same bug that produces a benign crash in testing can be exploitable under different conditions. Fixing the root cause in code is more valuable than increasing memory or restarting a service.

Diagnosis should avoid common mistakes. A high memory reading does not prove an OOM kill; the kernel log must show it. A crash does not prove a driver fault; application bugs are more common. A debugger's suggested cause can be wrong if symbols are missing or the dump is truncated. Correlate multiple sources.

Prevention combines testing and runtime protections. ASan and Valgrind find bugs before release. Compiler protections and operating-system mitigations raise the cost of exploitation. Monitoring memory trends catches leaks that slowly degrade a service. These layers are complementary, and none removes the need for careful code.

## Verification

- The baseline memory state is recorded.
- ASan reports the deliberate out-of-bounds write with a source line.
- `coredumpctl` lists the plain build crash and `gdb` can open it.
- Valgrind reports an invalid write.
- Kernel logs are checked for OOM messages even if none were generated.
- Windows System log is queried for Event ID 1001.
- Minidump files are listed and, if present, analysed with `!analyze -v`.
- Both VMs are restored to clean snapshots.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| ASan produces no report | Access removed by optimisation or not executed | Compile with `-O0` or `-O1` and ensure the write runs |
| `coredumpctl` lists no entry | Core dumps disabled or systemd-coredump missing | Check `ulimit -c` and install `systemd-coredump` in the VM |
| `gdb` shows no symbols | Binary compiled without `-g` | Rebuild with `-g -O0` |
| Valgrind reports no error | Program path not executed | Confirm the same input is used for both tools |
| No Event ID 1001 records | VM has never crashed | Record as not observed and skip dump analysis |
| WinDbg cannot resolve module names | Symbol path not configured | Set the symbol path to the Microsoft symbol server inside the VM |

## Cleanup

1. Remove the Linux directory: `rm -rf ~/oslabs/memory-trouble`.
2. Remove any core files created outside the lab directory.
3. Remove `C:\Lab\MemoryTrouble` and any copied dumps.
4. Shut down both VMs and restore the `memdiag-clean` and `memdiag-win-clean` snapshots.

## Review Questions

1. What evidence proves an OOM kill rather than a high-memory reading?
2. What does a core dump contain?
3. Why is ASan more useful than a core dump for finding an out-of-bounds write?
4. What information does Windows Event ID 1001 provide?
5. What does `!analyze -v` do in WinDbg?
6. Why is a debugger's suggested cause not conclusive?

## References

- [AddressSanitizer — official documentation](https://github.com/google/sanitizers/wiki/AddressSanitizer) — Google, current. Accessed 2026-11-25.
- [Valgrind documentation](https://valgrind.org/docs/manual/manual.html) — Valgrind project, current. Accessed 2026-11-25.
- [gdb(1) — Linux man-pages](https://man7.org/linux/man-pages/man1/gdb.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [coredumpctl(1) — Linux man-pages](https://man7.org/linux/man-pages/man1/coredumpctl.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Bug Check Code Reference — Microsoft Learn](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/bug-check-code-reference2) — Microsoft, current. Accessed 2026-11-25.
- [WinDbg — Microsoft Learn](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/) — Microsoft, current. Accessed 2026-11-25.
