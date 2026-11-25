---
title: Memory Protection Audit Lab
aliases:
  - Memory Protection Compliance Lab
  - Binary Hardening Audit Exercise
tags:
  - operating-system-security
  - security-auditing
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Memory Protection Audit Lab

> [!info]+ Key idea
>
> Memory protections are only useful when they are actually enabled. In this lab you audit a Linux VM and a Windows VM for evidence of address randomisation, non-executable stacks, RELRO, stack canaries, and system-level exploit protection settings.

## Title and Objective

This lab is titled "Auditing memory protection settings". Its objective is to verify protection state rather than assume it. You will read kernel and compiler-level settings on Linux, inspect ELF binaries with `readelf`, then read Windows system and per-process exploit protection settings with PowerShell.

By the end of this lab you will be able to:

1. Check the Linux address randomisation mode.
2. Determine whether a binary is PIE and whether it has RELRO, BIND_NOW, canaries, and a non-executable stack.
3. Read Windows system DEP and ASLR related settings.
4. Explain the difference between a compiler protection and an operating-system protection.
5. Report gaps without claiming that a setting guarantees safety.

The theory behind this lab is in [[Memory-Protection-Comparison]], [[Windows-Memory-Protection]], [[NX-Bit]], and [[DEP-ASLR-Windows]].

## Difficulty

Advanced. The lab spans ELF metadata and Windows registry and boot settings.

## Learning Outcomes

After this lab you can produce a memory-protection evidence table, explain what each marker proves, identify a binary missing a protection, and describe how to verify per-process settings on Windows. You can also state why these protections are mitigations rather than fixes.

## Prerequisites

- An Ubuntu 24.04 LTS VM and a Windows 11 or Server 2022 evaluation VM, each with snapshot support.
- `gcc`, `readelf`, and `file` in the Linux VM.
- PowerShell and `bcdedit` in the Windows VM.
- Completion of [[Secure-C-Compilation-Lab]] and [[ASLR-Verification-Lab]] is helpful.

## Required Tools

| Platform | Tool | Purpose |
|---|---|---|
| Linux | `sysctl` | Read address randomisation mode |
| Linux | `readelf`, `file` | Inspect ELF protection markers |
| Linux | `gcc` | Build a fresh binary for the audit |
| Windows | `bcdedit` | Read boot-level no-execute policy |
| Windows | `Get-ItemProperty` | Read registry exploit protection settings |
| Windows | `Get-Process` | Observe running process modules |

Install `binutils` in the Linux VM if `readelf` is missing. All Windows tools are built in.

## Lab Environment

> [!warning+] Read-only audit in VMs
>
> Take a snapshot named `memaudit-clean` on each VM. The lab reads settings and builds one binary in the Linux VM. Do not change boot configuration or system-wide exploit protection on a host. All output shown is illustrative and was not generated in the writing environment; values and paths will differ.

Create `~/oslabs/memory-audit` on Linux and `C:\Lab\MemoryAudit` on Windows.

## Initial Configuration

Prepare both workspaces:

```bash
# Purpose: prepare the Linux audit directory and check tool versions.
mkdir -p ~/oslabs/memory-audit
cd ~/oslabs/memory-audit
gcc --version | head -n 1
readelf --version | head -n 1
sysctl kernel.randomize_va_space
```

```powershell
# Purpose: prepare the Windows audit directory and confirm tools.
New-Item -ItemType Directory -Force -Path C:\Lab\MemoryAudit | Out-Null
Set-Location C:\Lab\MemoryAudit
Get-Command bcdedit
$PSVersionTable.PSVersion
```

## Safety Requirements

- Run every command inside the VMs.
- Do not use `bcdedit /set` during this lab; read only.
- Do not disable protections to make a result look different.
- Mark settings you cannot verify as review.
- Treat all sample values and paths as illustrative.

## Step-by-Step Procedure

1. On Linux, record `kernel.randomize_va_space` and explain its three modes.
2. Compile a fresh binary with a hardened flag set and another with a weak set.
3. Use `file` and `readelf -h` to determine whether each binary is PIE.
4. Use `readelf -lW` to check `GNU_STACK` and `GNU_RELRO`.
5. Use `readelf -dW` to check `BIND_NOW`.
6. Use `readelf -sW` to check for `__stack_chk_fail`.
7. Fill a table that records each protection and the evidence for it.
8. On Windows, run `bcdedit /enum {current}` and locate the no-execute boot setting.
9. Read the system DEP policy and a per-process DEP setting from the registry.
10. Explain which protections are system-wide and which are per binary or per process.

## Commands and Scripts

Linux audit commands:

```bash
# Purpose: build two binaries with different hardening levels.
printf '#include <stdio.h>\nint main(void){char b[32];snprintf(b,sizeof b,"%%s","ok");puts(b);return 0;}\n' > audit_app.c
gcc -O0 -o weak_app audit_app.c
gcc -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=3 -fPIE -pie \
  -Wl,-z,relro,-z,now -Wl,-z,noexecstack -o strong_app audit_app.c

# Purpose: identify the ELF type and protection markers.
file weak_app strong_app
readelf -h strong_app | grep Type
readelf -lW strong_app | grep -E 'GNU_STACK|GNU_RELRO'
readelf -dW strong_app | grep -E 'BIND_NOW|FLAGS'
readelf -sW strong_app | grep -i stack_chk
readelf -lW weak_app | grep GNU_STACK

# Purpose: read the kernel randomisation mode.
sysctl kernel.randomize_va_space
```

Windows audit commands:

```powershell
# Purpose: read the boot no-execute policy without changing it.
bcdedit /enum {current} | Select-String 'nx'

# Purpose: read the system DEP setting from the registry.
Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management' |
    Select-Object DataExecutionPrevention_SupportPolicy

# Purpose: read a per-process DEP setting if the image is registered.
Get-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\notepad.exe' `
    -ErrorAction SilentlyContinue | Select-Object DisableExceptionChainValidation

# Purpose: observe a running process and its modules.
Get-Process -Name explorer -ErrorAction SilentlyContinue |
    Select-Object Id, ProcessName, Path
```

## Expected Output

Illustrative Linux output:

```text
weak_app:   ELF 64-bit LSB executable, x86-64
strong_app: ELF 64-bit LSB pie executable, x86-64
  Type:                              DYN (Position-Independent Executable file)
  GNU_STACK      0x000000 ... RW 0x10
  GNU_RELRO      0x002db0 ... R 0x1
 0x000000000000001e (FLAGS) BIND_NOW
     6: 0000000000000000 0 FUNC GLOBAL DEFAULT UND __stack_chk_fail@GLIBC_2.4
kernel.randomize_va_space = 2
```

Illustrative Windows output:

```text
nx                              AlwaysOn
```

```text
DataExecutionPrevention_SupportPolicy : 2
```

A support policy of `2` commonly means DEP is enabled for essential Windows programs and services, while `3` means enabled for all programs. Confirm the enumeration for your Windows build before interpreting it.

```text
   Id ProcessName Path
   -- ----------- ----
 4820 explorer    C:\Windows\explorer.exe
```

## Technical Explanation

Memory protection exists at several layers. The kernel randomises virtual addresses. The compiler inserts canaries and fortified library calls. The linker emits metadata such as `GNU_STACK`, `GNU_RELRO`, and `BIND_NOW`. The CPU enforces page permissions through the NX bit. Windows expresses similar ideas through DEP, ASLR, and exploit protection settings.

`GNU_STACK` with `RW` and no `E` requests a writable but non-executable stack. `GNU_RELRO` marks a region to be made read-only after relocation. `BIND_NOW` forces all symbols to be resolved at startup, which enables full RELRO. `__stack_chk_fail` in the dynamic symbol table indicates that stack canary checks were inserted.

Windows boot configuration carries the no-execute policy, with values such as `AlwaysOn` or `OptIn`. The registry value `DataExecutionPrevention_SupportPolicy` expresses the system DEP mode. Image File Execution Options can carry per-image settings. Some protections are reported through tools such as the Windows Security app or the Exploit Protection settings page rather than a single registry value.

```mermaid
flowchart TD
    A["Kernel settings"] --> B["Address randomisation"]
    C["Compiler and linker"] --> D["PIE, canary, FORTIFY, RELRO, NX stack"]
    E["CPU and boot policy"] --> F["DEP and no execute enforcement"]
    B --> G["Evidence table"]
    D --> G
    F --> G
```

## Security Analysis

An audit of memory protections answers whether defences are present, not whether the software is safe. A binary with every marker can still contain an exploitable bug. A binary without markers may rely on a different protection or may be legacy code that needs attention. Findings should be reported as evidence with a clear explanation of what each marker means.

The two platforms handle verification differently. Linux exposes detailed ELF metadata that can be read directly. Windows often requires several sources: boot configuration, registry policy, and management tools. Per-process settings may be inherited from templates, so an auditor should check both systemwide and process-specific views.

Prioritise findings by exposure. An internet-facing service written in C without PIE, canaries, or non-executable stack deserves immediate attention. A small utility that never processes untrusted input is lower priority. Mitigations should be applied through reproducible build and deployment pipelines rather than by hand.

## Verification

- The Linux kernel randomisation mode is recorded as `0`, `1`, or `2`.
- `file` identifies the hardened binary as PIE.
- `readelf -lW` shows `GNU_STACK` without `E` and a `GNU_RELRO` segment.
- `readelf -dW` shows `BIND_NOW`.
- `readelf -sW` shows `__stack_chk_fail`.
- The weak binary lacks at least one of these markers.
- The Windows no-execute boot setting is recorded.
- The DEP support policy value is recorded and interpreted with its documented enumeration.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `readelf -sW` shows no canary | Function has no local array or FORTIFY did not trigger | Keep the sample source and rebuild with the shown flags |
| `GNU_STACK` shows `RWE` | An assembly object requested an executable stack | Remove that object or add a GNU-stack note |
| No `BIND_NOW` tag | Linker flags placed before the source file | Put `-Wl,-z,relro,-z,now` after the source |
| `bcdedit` needs elevation | Command run in a standard shell | Open PowerShell as Administrator inside the VM |
| DEP policy value unclear | Enumeration differs by Windows build | Record the numeric value and mark as review |
| Windows process path is empty | Protected process limits the field | Note the gap and rely on other evidence |

## Cleanup

1. Remove the Linux directory: `rm -rf ~/oslabs/memory-audit`.
2. Remove the Windows directory: `Remove-Item -Recurse -Force C:\Lab\MemoryAudit`.
3. Confirm no boot or registry setting was changed.
4. Shut down both VMs and restore their `memaudit-clean` snapshots.

## Review Questions

1. Which ELF marker shows that the stack is not executable?
2. What does `BIND_NOW` enable when combined with `GNU_RELRO`?
3. Why does `__stack_chk_fail` indicate a stack canary?
4. What does `kernel.randomize_va_space = 2` mean?
5. Name one system-wide Windows protection and one per-binary Linux protection.
6. Why does a fully hardened binary still require careful code review?

## References

- [ELF(5) — Linux man-pages](https://man7.org/linux/man-pages/man5/elf.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [readelf(1) — Linux man-pages](https://man7.org/linux/man-pages/man1/readelf.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [GCC Instrumentation Options](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html) — GNU Project, GCC 13.x. Accessed 2026-11-25.
- [bcdedit — Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bcdedit) — Microsoft, current. Accessed 2026-11-25.
- [Data Execution Prevention — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/memory/data-execution-prevention) — Microsoft, current. Accessed 2026-11-25.
- [Exploit protection — Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/exploit-protection) — Microsoft, current. Accessed 2026-11-25.
