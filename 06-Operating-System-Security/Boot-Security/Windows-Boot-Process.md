---
title: Windows Boot Process
aliases:
  - Windows Boot Sequence
tags:
  - operating-system-security
  - boot-security
  - windows
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Boot Process

The Windows boot process is the sequence from firmware handoff to the login screen. It includes the Windows Boot Manager, the Windows loader, kernel and hardware initialization, the Session Manager, and the login subsystem.

> [!info]+ Key idea
>
> Windows boot is controlled by the Boot Configuration Data store and verified by Secure Boot and Trusted Boot. Each stage checks the next so that a modified kernel cannot start unnoticed.

## 1. Fundamentals: Stages of a Windows boot

On a UEFI system, firmware starts `bootmgfw.efi`, the Windows Boot Manager, from the EFI System Partition. The Boot Manager reads the Boot Configuration Data store, presents options if needed, and starts `winload.efi`, the Windows loader. The loader loads the Windows kernel, the hardware abstraction layer, and boot drivers. The kernel initializes, and the Session Manager starts user space. Winlogon then presents the login screen. See [[Boot-Managers]] and [[Bootloaders]].

A legacy BIOS system uses `bootmgr` and `winload.exe` instead of the EFI versions. The rest of the sequence is similar. Modern Windows versions require UEFI for some features, so UEFI is the expected path. See [[BIOS]] and [[UEFI]].

> [!note]+ Terminology
>
> "Hardware abstraction layer" is a layer that hides hardware differences from the kernel. "Boot drivers" are drivers needed to access the disk. "Session Manager" is the process that initializes the Windows session. "Winlogon" is the component that handles interactive login.

### 1.1 Key components

The table below lists the main Windows boot components.

| Component | Role |
|---|---|
| Windows Boot Manager | Reads BCD and selects the boot option |
| Windows loader | Loads kernel, HAL, and boot drivers |
| Kernel and HAL | Core operating system and hardware abstraction |
| Session Manager | Starts the Windows session and subsystems |
| Winlogon | Displays login and manages authentication |
| Local Security Authority | Handles authentication policy and credentials |

### 1.2 Boot Configuration Data

The Boot Configuration Data store replaces the older `boot.ini` file. It holds objects for the boot manager and boot loaders, with elements such as device, path, description, and parameters. The store resides in the EFI System Partition on UEFI systems. The `bcdedit` command reads and edits it. Because the BCD controls what starts, protecting it is a security requirement. See [[EFI-System-Partition]].

### 1.3 Evolution of Windows boot

Older Windows versions used `ntldr` and `boot.ini`. Windows Vista introduced the Boot Configuration Data store and `bootmgr`. Windows 8 added Secure Boot integration, and later versions added Trusted Boot and measured boot. This evolution moved Windows from an unauthenticated boot chain to one where each component can be verified. Understanding it explains why modern guidance insists on UEFI mode and why legacy boot paths are discouraged.

### 1.4 The role of the registry

During boot, Windows reads configuration from registry hives on disk before the full operating system is running. The Session Manager uses these hives to decide which subsystems and drivers to start. Boot drivers are marked with a start value that tells the loader to load them early. An attacker who can change these hives can influence startup. Boot configuration is protected by file permissions and, on modern systems, by measured boot and driver signing. See [[Firmware-Security]].

## 2. Technical internals: The Windows boot flow

The flowchart below shows the Windows boot sequence with node IDs and quoted labels.

```mermaid
flowchart TD
    A["UEFI firmware starts bootmgfw.efi"] --> B["Boot Manager reads Boot Configuration Data"]
    B --> C["Boot Manager selects default or chosen option"]
    C --> D["Windows loader winload.efi starts"]
    D --> E["Loader verifies kernel and boot drivers"]
    E --> F["Kernel and HAL load into memory"]
    F --> G["Kernel initializes core subsystems"]
    G --> H["Boot drivers initialize storage"]
    H --> I["Session Manager starts user space"]
    I --> J["Winlogon displays login screen"]
    J --> K["User authenticates and shell starts"]
```

Firmware starts the Windows Boot Manager. It reads the BCD and selects an option. The Windows loader starts, verifies the kernel and boot drivers, and loads them. The kernel initializes and boot drivers enable storage access. The Session Manager starts user space, Winlogon displays the login screen, and the user authenticates.

### 2.1 Signature verification in Windows boot

Windows performs several verification steps. With Secure Boot enabled, firmware verifies the Boot Manager's signature. The Windows loader verifies the kernel, the hardware abstraction layer, and boot drivers. This is called Trusted Boot. If a component fails verification, Windows displays a recovery error instead of starting. See [[Windows-Secure-Boot]] and [[Trusted-Boot]].

### 2.2 Kernel and driver initialization

The kernel initializes memory management, the scheduler, and the object manager. It uses boot drivers to access the system disk. Drivers are loaded according to their start values in the registry. The Session Manager process reads registry configuration to start subsystems. It launches the Local Security Authority and the Windows logon environment. Errors at this stage produce a blue screen with a stop code, which is recorded for later analysis. See [[Boot-Log-Analysis]].

### 2.3 Winlogon and authentication

Winlogon manages the secure attention sequence, normally Control Alt Delete, and hosts logon user interface components. It works with the Local Security Authority to authenticate users. After authentication, the user's shell starts. Credential Guard and other protections isolate authentication secrets. See [[BitLocker-Integration]] for how boot state relates to key release.

### 2.4 Fast Startup and hibernate

Windows Fast Startup saves a kernel image to disk when shutting down and restores it on the next start. This skips parts of the normal boot. Hibernate saves the full memory contents. Both modes mean the boot chain is not fully re-executed, so measurements and some startup checks do not run in the same way. Security tooling should treat resume as a distinct state. Disabling Fast Startup is a common step when troubleshooting boot integrity.

### 2.5 Boot status and error reporting

When a required boot component fails verification, Windows does not silently continue. It displays a recovery screen and records an error. Common messages reference a file such as `winload.efi` and a status code. These messages are useful evidence. They appear before the operating system fully loads, so later logs may not contain them. Photographing or recording the screen during an incident preserves information that would otherwise be lost. Windows also writes boot diagnostics to the System event log where available. See [[Boot-Log-Analysis]].

### 2.6 Secure Boot and boot policy

Windows integrates Secure Boot policy with its own boot checks. Firmware verifies the Boot Manager. The Boot Manager and loader verify the kernel and boot drivers. A boot driver that is not properly signed is rejected. This layered model is called Trusted Boot. Group Policy can require Secure Boot and report its state through device health attestation. An organisation can then refuse access to machines whose boot state does not match policy. See [[Trusted-Boot]].

## 3. Security analysis: Windows boot threats

The Windows boot chain faces several threats.

- Boot Configuration Data tampering. An attacker with administrative rights adds or changes a boot option. See [[Bootloader-Tampering]].
- Boot manager replacement. A modified `bootmgfw.efi` loads attacker code before Windows defenses. See [[Bootkits]].
- Kernel or driver tampering. A modified kernel or boot driver can hide processes and files. See [[Rootkits-Boot]].
- Bootkit persistence. Malware in the boot chain survives reinstallation in some cases. See [[Firmware-Persistence]].
- Physical access attacks. An attacker can boot from external media or reach recovery options. See [[Evil-Maid-Attack]].

> [!warning]+ Verification must be enabled
>
> Trusted Boot only helps when Secure Boot is active and the machine is in user mode. If Secure Boot is disabled or in setup mode, the chain is not verified. Check state with `Confirm-SecureBootUEFI` or `Get-SecureBootUEFI`.

Root cause: boot components run before antivirus and access control are active. Detection includes verifying Secure Boot state, reviewing BCD entries, checking file hashes in the EFI System Partition, and analyzing Windows event logs. Mitigation includes Secure Boot, Trusted Boot, measured boot, BitLocker with TPM protection, driver signing enforcement, and restricted physical access. See [[Boot-Hardening]].

### 3.1 Attack prerequisites and impact

Boot attacks require administrative privileges, physical access, or a vulnerability in a boot component. The impact is privileged code execution before defenses start. A bootkit can disable security agents, hide files, and capture credentials. Because it runs before the kernel, it is hard to detect from inside the compromised system. Recovery requires reflashing firmware or reinstalling from trusted media, plus investigating the original entry point.

### 3.3 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| BCD tampering | Administrative rights | Malicious boot option | Permissions and BCD auditing |
| Boot manager replacement | Write access to ESP | Arbitrary pre-OS code | Secure Boot and Trusted Boot |
| Boot driver tampering | Administrative rights | Persistent privileged code | Driver signing and measurement |
| Recovery console abuse | Physical access | Unauthenticated shell | Firmware password and BitLocker |

### 3.2 Real-world pattern

A common incident involves a machine that continues to boot normally after a malware cleanup but shows unusual network traffic. Investigators find an extra BCD entry that chain-loads a nonstandard loader. Secure Boot did not block it because the loader was signed by a vulnerable certificate. The fix involved applying a revocation update, removing the entry, and reinstalling from trusted media. The lesson is that boot configuration and signing keys must both be managed, not just enforced once.

## 4. Practical implementation: Inspecting a Windows boot

The commands below are read-only and illustrative. Output varies by Windows version and hardware.

### 4.1 Check Secure Boot state

```powershell
# Confirm Secure Boot is active
Confirm-SecureBootUEFI

# Read the SecureBoot UEFI variable
Get-SecureBootUEFI -Name SecureBoot
```

Purpose and options. `Confirm-SecureBootUEFI` returns `True` or `False` and needs Windows 8 or later with UEFI. `Get-SecureBootUEFI -Name SecureBoot` returns the raw variable. Reading needs no elevation. Expected output is `True` or a variable object. A common error is an "object not found" message on legacy BIOS systems. See [[Windows-Secure-Boot]].

### 4.2 Inspect boot configuration

```powershell
# List all boot configuration objects
bcdedit /enum all

# Show the Windows boot loader entry
bcdedit /enum "{current}"
```

Purpose and options. `bcdedit /enum all` lists all objects, and `/enum "{current}"` shows the current loader. Reading needs no elevation; editing needs an elevated prompt. Expected output includes a Windows Boot Manager section with `default`, `timeout`, and `displayorder`, and a loader section with `device` and `path`. Review for unexpected entries or paths.

### 4.3 Check BitLocker and TPM status

```powershell
# Show BitLocker status for all volumes
manage-bde -status

# Show TPM status
Get-TPM
```

Purpose and options. `manage-bde -status` reports encryption status for each volume. `Get-TPM` reports Trusted Platform Module status. These commands need no elevation for reading in most cases. Expected output includes protection status, encryption method, and key protectors. A common error is "access denied" on some systems; run from an elevated prompt if needed. See [[BitLocker-Integration]].

### 4.4 Review boot logs

```powershell
# Show boot-related events from the System log
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Microsoft-Windows-Kernel-Boot'} -MaxEvents 20 |
    Format-Table TimeCreated, Id, Message -AutoSize
```

Purpose and options. `Get-WinEvent` filters the System log by provider. `-MaxEvents 20` limits output. Reading the log needs membership in Event Log Readers on some systems. Expected output lists kernel boot events. Empty output means the provider has no recent entries. See [[Boot-Log-Analysis]].

> [!note]+ Safety
>
> Do not edit BCD settings or disable Secure Boot on a host. Use a virtual machine with a snapshot for changes.

## 5. Advanced topics: Windows boot in the enterprise

Enterprises enforce Windows boot security with Group Policy and device management. They require UEFI Secure Boot, enable Trusted Boot, deploy BitLocker with TPM key protectors, and collect boot measurements through a device health attestation service. A device that fails attestation can be denied access to corporate resources. Driver signing policies block unsigned boot drivers. These controls address both physical theft and malware persistence.

Recovery tools such as Windows Recovery Environment can repair boot configuration. They are also an attack surface if an attacker can reach them at the console. Protecting firmware setup and limiting physical access reduce this risk. BitLocker recovery keys should be stored securely and not on the same device.

Research topics include bootkit detection through hardware telemetry, measured boot of Windows components, and attestation of boot state to cloud services. See [[TPM-Attestation]] and [[Measured-Boot]].

### 5.1 Common failure points

Common failures include a damaged BCD store, a missing boot manager file, a changed disk signature that breaks BCD references, and a Secure Boot policy that rejects a boot component after an update. Each produces a specific recovery error. Work from a recovery environment, inspect the EFI System Partition, and verify Secure Boot state before changing configuration. Record findings before repairs. See [[Secure-Boot-Troubleshooting]].

### 5.2 Building a Windows boot baseline

In a lab, record Secure Boot state, the full `bcdedit /enum all` output, BitLocker status, and hashes of the EFI System Partition files. Repeat after updates and compare. Legitimate changes occur during feature updates, so investigate differences rather than assuming malice. Centralising these records across a fleet makes unexpected changes visible. This practice supports both troubleshooting and incident response. Also record the Windows build number and the firmware version, because both affect which boot protections are available. After a feature update, repeat the capture and verify that Secure Boot is still enabled and that BitLocker protection is still on. Updates can change boot configuration in legitimate ways, so the record should show who made the change and when. See [[Boot-Log-Analysis]].

## Case study: A boot configuration change that survived cleanup

### Background

An organisation removed malware from a Windows workstation using an automated tool. The tool reported success and deleted the malicious files it recognised. The workstation continued to boot normally, but the security team noticed recurring outbound connections to an unfamiliar address. Reimaging the machine was considered, but the team wanted to understand the persistence mechanism first.

### What went wrong

Investigators checked the Boot Configuration Data with `bcdedit /enum all` and found an additional Windows Boot Loader entry that was not part of the standard build. The entry pointed to a nonstandard loader stored in the EFI System Partition. Secure Boot had not blocked it because the loader carried a signature that was valid at the time of infection. The malicious loader ran before Windows defenses and started components that were later recreated after cleanup. Removing the visible malware did not remove the boot entry, so the cycle repeated.

### Detection and response

The team recorded the unexpected BCD entry and the file hash of the loader. They verified Secure Boot state with `Confirm-SecureBootUEFI` and confirmed the machine was in user mode. They reviewed the System event log for boot events and the EFI System Partition for unexpected files and timestamps. They applied the current revocation updates so the signing certificate would no longer be trusted. They removed the boot entry from a recovery environment, reinstalled Windows from trusted media, and rotated credentials that might have been exposed.

### Lessons and hardening

The incident shows that boot configuration is durable evidence and a durable persistence mechanism. The organisation added `bcdedit /enum all` output and EFI System Partition file hashes to its build baseline. It enabled measured boot and BitLocker with TPM protection so an altered boot chain would prevent key release. It restricted physical access and required an elevated prompt for boot configuration changes. It also subscribed to firmware and revocation updates. These steps turned a hidden persistence mechanism into a visible change. See [[Bootloader-Tampering]], [[BitLocker-Integration]], and [[Firmware-Integrity-Monitoring]].

## Related notes

- [[Windows-Secure-Boot]] — signature verification on Windows.
- [[Trusted-Boot]] — Windows component verification.
- [[BitLocker-Integration]] — TPM-backed encryption.
- [[Boot-Log-Analysis]] — event log analysis.
- [[Linux-Boot-Process]] — the Linux comparison.
- [[Bootkits]] — Windows boot threats.

## References

- [Microsoft Learn: Secure Boot](https://learn.microsoft.com/en-us/windows/security/operating-system-security/system-security/secure-the-windows-10-boot-process) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: bcdedit](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bcdedit) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: manage-bde](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/manage-bde-status) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Get-SecureBootUEFI](https://learn.microsoft.com/en-us/powershell/module/security/support/get-securebootuefi) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent) — Microsoft. Accessed 2026-11-25.
- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
