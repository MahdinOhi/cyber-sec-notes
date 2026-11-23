---
title: Rootkit Detection
aliases:
  - Rootkits
  - Kernel Rootkit Detection
tags:
  - system-security
  - endpoint-security
  - rootkit
  - malware
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Rootkit Detection

> [!info]+ Key idea
>
> A rootkit is malware that hides its own presence and activity by subverting the operating system's normal reporting. Because it can make a tool lie, detection cannot rely on the infected host alone: you need cross-view comparison, trusted boot, external memory analysis, or a scan from clean media.

## What a rootkit is

The term combines "root" (the traditional superuser account on Unix) with "kit" (a set of tools). Historically, rootkits were collections of modified system utilities installed after an attacker gained root access. Modern rootkits are stealth components that hide files, processes, network connections, and drivers, often as part of a broader intrusion.

The defining property is not what a rootkit does but how it hides. A backdoor that listens on a port is just a backdoor; the same backdoor plus a component that removes that port from the OS's own listing is a rootkit.

> [!note]+ Relationship to other notes
>
> Rootkits are one malware class among many in [[Malware-Detection-Fundamentals]]. The persistence mechanisms they protect are covered in [[Persistence-Detection]]. Boot-chain defences are introduced in Module 2's [[Secure-Boot-Fundamentals]] and [[BIOS-and-UEFI-Security]]; this note focuses on detecting rootkits on a running or suspect endpoint.

## Types of rootkit

### User-mode rootkits

A user-mode rootkit operates at the privilege level of ordinary applications. Typical techniques:

- Replacing system utilities (the historical approach): `ls`, `ps`, or `netstat` are swapped for versions that omit the attacker's files and processes.
- Library interposition: setting `LD_PRELOAD` on Linux so a malicious shared library is loaded before system libraries and intercepts calls such as `readdir` or `open`.
- API hooking: patching functions in a process's imported address table (IAT hook) or overwriting the first bytes of a function with a jump (inline hook), so calls are redirected to attacker code.
- DLL injection: loading a malicious DLL into other processes to hook their behaviour.

User-mode rootkits are comparatively easy to detect because they do not control the kernel. A static binary, a different tool, or a live response utility can see what the hooked utility hides.

### Kernel-mode rootkits

A kernel-mode rootkit runs with the highest privilege (ring 0) and can modify the operating system itself. Techniques include:

- Hooking the system service dispatch table (SSDT on Windows) or the syscall table on Linux, so system calls are intercepted before the OS answers them.
- Filtering device or file-system drivers to hide files and directories.
- Direct Kernel Object Manipulation (DKOM): unlinking a process from the kernel's process list so it keeps running but disappears from `ps` or Task Manager. The process still consumes CPU and responds to its own handles.
- Modifying network protocol data structures to hide connections.

Kernel rootkits are dangerous because any detector running in the same kernel can be fooled. They are also fragile: a bad driver can crash the host, and modern Windows enforces kernel-mode code signing and features such as Hypervisor-Protected Code Integrity (HVCI, which uses virtualisation to isolate code-integrity checks) that make unsigned drivers harder to load.

### Bootkits and firmware rootkits

A bootkit infects the boot chain: the Master Boot Record (MBR), the EFI System Partition, or UEFI firmware. It loads before the operating system and can therefore subvert the kernel from the moment it starts. Firmware rootkits are especially persistent because reinstalling the OS or replacing the disk does not remove them. Defences include Secure Boot (which verifies the signature of boot components), measured boot with TPM (Trusted Platform Module) attestation, and firmware updates.

### Fileless and memory-only variants

Some rootkit functionality lives only in memory or in registry/script configuration. These avoid a scannable driver file but still need to intercept calls or modify kernel structures. They are detected mainly through behaviour and memory analysis rather than file scanning.

## How rootkits hide: hooking and hidden processes

Hooking means redirecting a function call. If a tool asks the OS "list the files in this directory," a hooked function can filter out the attacker's files before returning the answer. The tool believes the answer is complete.

```mermaid
flowchart LR
    A["Application calls e.g. NtQueryDirectoryFile"] --> B{"Function patched?"}
    B -->|"No hook"| C["OS returns full list"]
    B -->|"IAT or inline hook"| D["Rootkit filter removes attacker entries"]
    B -->|"Kernel hook or DKOM"| E["Modified kernel data omits process or file"]
    D --> F["Tool shows incomplete view"]
    E --> F
```

The key insight is that the detector and the rootkit may share the same observation path. If both ask the same hooked function, both receive the same filtered answer. Detection therefore requires a second, independent path.

## Detection principles

1. Cross-view comparison: compare what different layers report. `ps` (user utility) versus `/proc` entries, Task Manager versus kernel process callbacks, or an API listing versus a raw disk parse. A difference is suspicious.
2. Trusted source: boot from clean media and scan the disk while the suspect OS is offline, so its hooks cannot run.
3. Integrity checking: compare files and drivers against known-good hashes or a baseline. See [[Signature-Based-Detection]] for hash methods.
4. Memory forensics: acquire physical memory and analyse it externally, where the rootkit's hooks in the live OS cannot alter your tooling.
5. Boot-chain verification: check Secure Boot state, firmware versions, and the integrity of boot configuration.
6. Behavioural context: rootkits still need to hide something, and the activity being hidden (a service, a connection, a driver load) may be visible in telemetry from a different source. [[Endpoint-Telemetry]] explains how diverse data sources help.

## Detection tools and what they can do

| Tool | Platform | Approach | Limit |
|---|---|---|---|
| Sysinternals Autoruns | Windows | Enumerates many autostart locations, including drivers and WMI | Does not detect kernel DKOM |
| Process Explorer / Process Hacker | Windows | Shows processes, DLLs, handles, verifies signatures | Shares OS view unless using additional techniques |
| `fltmc`, `driverquery`, `Get-WindowsDriver` | Windows | Lists filter drivers and installed drivers | A rootkit can hide its own driver |
| Microsoft Defender / EDR | Windows | Signature, behaviour, tamper protection, kernel callbacks | Depends on agent integrity |
| `rkhunter` | Linux | Checks file hashes, rootkit signatures, suspicious strings and permissions | Can be fooled by a replaced binary or modified config |
| `chkrootkit` | Linux | Signature and behavioural checks from user space | Limited against kernel-level rootkits |
| `auditd`, `lsmod`, `modinfo` | Linux | Auditing and module inspection | Kernel modules can manipulate listings |
| Memory forensics (for example Volatility concepts) | Cross-platform | Offline analysis of a memory image | Requires an acquisition you can trust |

> [!warning]+ Tool integrity matters
>
> If you run a rootkit checker on a compromised host, the rootkit may already control that checker's inputs. For high-confidence results, use statically linked or freshly copied tools from trusted media, or analyse offline. Treat a "clean" result from a questionable environment as inconclusive.

## Practical checks in a lab

All commands below are read-only inspections of a lab VM. They assume Ubuntu 24.04 or Windows 11 23H2 / Server 2022. Do not change kernel modules, boot configuration, or security settings on a production host while experimenting.

### Linux: baseline module and process views

```bash
# Requires: root or sudo for full visibility
# Purpose: list loaded kernel modules and compare process views
lsmod | head -n 20                         # modules as reported by the kernel
ls /proc | grep -E '^[0-9]+$' | wc -l      # numeric directories = processes
ps -e --no-headers | wc -l                 # process count from ps
```

`lsmod` reads loaded-module information; `head` keeps the output readable. `/proc` contains one numeric directory per process, which is an independent-ish view from `ps`. Comparing the two counts can reveal DKOM-style hiding, though benign differences exist because of timing and threads. A substantial, persistent discrepancy deserves investigation.

Expected output (illustrative):

```text
Module                  Size  Used by
nf_tables             323584  0
...
80
81
```

Errors: `lsmod` may be absent in minimal containers (install `kmod`); `/proc` access is restricted in some hardened environments. Verify with `cat /proc/self/status` that the filesystem behaves normally.

### Linux: run rkhunter and interpret results

```bash
# Requires: sudo apt install rkhunter; update its data first
sudo rkhunter --update
sudo rkhunter --check --sk
sudo tail -n 40 /var/log/rkhunter.log
```

`--update` refreshes the signature database; `--check` runs the scan; `--sk` skips interactive keypresses so it can run unattended. Results go to `/var/log/rkhunter.log` by default; `tail` shows the end of the report, including warnings.

Illustrative output:

```text
[10:22:41]   Checking for rootkits...  [ OK ]
[10:22:42]   Checking '/usr/bin/ps'    [ OK ]
[10:22:43] Warning: Hidden files found in directory /tmp
```

Warnings are not proof of a rootkit — `/tmp` often contains legitimate hidden files. Investigate each warning by checking file ownership, hashes, and timestamps. A changed system binary warning is far more serious than a hidden temporary file. Note that `rkhunter` maintains a property database; on a freshly installed system run `rkhunter --propupd` to establish the baseline, otherwise file-change warnings are expected.

### Windows: enumerate drivers and autostart locations

```powershell
# Requires: elevated PowerShell
# Purpose: list unsigned or unusual drivers and check Secure Boot state
Get-WindowsDriver -Online -All |
  Where-Object { $_.SignerName -notmatch 'Microsoft|Intel|NVIDIA|Realtek' } |
  Select-Object Driver, ProviderName, SignerName, Date |
  Format-Table -AutoSize

Confirm-SecureBootUEFI
```

`Get-WindowsDriver -Online -All` lists drivers in the online image. The filter looks for signers outside common hardware vendors — this is a triage heuristic, not evidence of malice. `Confirm-SecureBootUEFI` returns `True` if Secure Boot is enabled.

Expected output (illustrative):

```text
Driver                     ProviderName   SignerName        Date
------                     ------------   ----------        ----
oem27.inf                  LabVendor      LabVendor Inc.    11/2/2026 12:00:00 AM

True
```

If `Confirm-SecureBootUEFI` throws "cmdlet not supported on this platform," the machine uses legacy BIOS or the cmdlet is unavailable in that PowerShell host. Verify Secure Boot in firmware settings or with `msinfo32` (System Information → Secure Boot State). Unknown drivers should be checked against the asset inventory and the vendor's signature, using Sysinternals `sigcheck` where available. For broader autostart enumeration, use Autoruns from Sysinternals; see [[Persistence-Detection]].

## Limits and common mistakes

- A rootkit checker that shares the compromised OS view cannot prove absence. Offline or memory-based analysis is the gold standard.
- User-mode rootkits are common and detectable; kernel and firmware rootkits are rarer and much harder. A scan that finds nothing does not rule them out.
- Rootkits are a hiding technique, not the whole intrusion. Removing the rootkit without addressing persistence, stolen credentials, and the initial access vector leads to reinfection. See [[Endpoint-Security-Incident-Response]].
- False positives are frequent: legitimate security software and performance tools use hooks and filters. Verify with signatures, vendors, and behaviour before concluding.
- Antivirus alone is not a rootkit solution. This is another concrete instance of the limitations described in [[Malware-Detection-Fundamentals]].
- Prevention is cheaper: enforce signed drivers, enable Secure Boot, restrict administrative privileges, and keep firmware current (Module 2's [[Firmware-Updates]] in the patching domain covers the update process).

## Summary

Rootkits hide by hooking APIs, intercepting system calls, manipulating kernel objects, or infecting the boot chain. User-mode variants can be found by cross-view comparison; kernel and boot variants require trusted boot, external memory analysis, or offline scanning. Tools such as rkhunter, chkrootkit, Autoruns, and driver enumerators are useful triage aids with real limits. Treat a clean result from a live, suspect host as inconclusive, and always investigate the intrusion the rootkit was hiding.

## References

- [MITRE ATT&CK: Rootkit (T1014)](https://attack.mitre.org/techniques/T1014/) — MITRE, current. Accessed 2026-11-23.
- [Sysinternals Autoruns](https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns) — Microsoft, current. Accessed 2026-11-23.
- [rkhunter documentation](http://rkhunter.sourceforge.net/) — rkhunter project, current. Accessed 2026-11-23.
- [chkrootkit](https://www.chkrootkit.org/) — chkrootkit project, current. Accessed 2026-11-23.
- [Secure Boot](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/oem-secure-boot) — Microsoft Learn, current. Accessed 2026-11-23.
- [NIST SP 800-83 Rev. 1: Guide to Malware Incident Prevention and Handling](https://doi.org/10.6028/NIST.SP.800-83r1) — National Institute of Standards and Technology, 2013. Accessed 2026-11-23.
