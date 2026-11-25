---
title: Windows Secure Boot
aliases:
  - Secure Boot on Windows
tags:
  - operating-system-security
  - boot-security
  - windows
  - secure-boot
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Secure Boot

Windows Secure Boot is the use of UEFI signature verification to protect the Windows boot chain. It works with Trusted Boot, driver signing, BitLocker, and device health attestation.

> [!info]+ Key idea
>
> Firmware verifies the Windows Boot Manager. The Boot Manager and loader verify the kernel and boot drivers. Windows therefore extends verification beyond the first component, rather than relying only on firmware.

## 1. Fundamentals: Windows and Secure Boot

Windows requires UEFI firmware for Secure Boot. The firmware verifies `bootmgfw.efi`, the Windows Boot Manager, against the `db` database. The Boot Manager then starts the Windows loader, which verifies the kernel, the hardware abstraction layer, and boot drivers. This internal verification is called Trusted Boot. See [[Windows-Boot-Process]] and [[Trusted-Boot]].

Microsoft signs Windows boot components with keys whose certificates are present in `db` on most systems. Device manufacturers add their own keys. An organisation can add its own certificates to `db` to trust internal components, which broadens the set of code firmware accepts. Replacing the keys entirely requires careful provisioning. See [[UEFI-Secure-Boot-Keys]].

> [!note]+ Terminology
>
> "Trusted Boot" is the Windows verification of kernel and boot drivers. "Device health attestation" is a service that reports boot state to a central verifier. "Boot Configuration Data" is the Windows boot option database.

### 1.1 What Windows Secure Boot covers

It covers the Boot Manager, bootloader, kernel, hardware abstraction layer, and boot drivers. It does not cover user-mode applications, data files, or the Boot Configuration Data store itself. Those are handled by other Windows controls such as Defender and file permissions. A boot chain can be fully verified while user-mode malware is present. The BCD is protected by file permissions instead. This separation is important: a change to the BCD is a configuration change that verification does not detect. See [[Boot-Managers]].

### 1.2 Historical background

Windows 8 introduced Secure Boot support. Windows 10 and 11 require UEFI on new systems and integrate Trusted Boot and measured boot. This means a modern Windows deployment can use the same boot verification model across hardware from many vendors. Group Policy lets organisations require Secure Boot and report compliance. See [[UEFI]].

## 2. Technical internals: The Windows verification chain

The flowchart below shows the Windows chain with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Firmware verifies bootmgfw.efi"] --> B["Boot Manager reads BCD"]
    B --> C["Boot Manager starts winload.efi"]
    C --> D["Loader verifies kernel signature"]
    D --> E["Loader verifies boot drivers"]
    E --> F{"All signatures valid"}
    F -->|No| G["Recovery screen with error"]
    F -->|Yes| H["Kernel initializes"]
    H --> I["Measurements recorded in TPM"]
    I --> J["BitLocker key unsealed if policy matches"]
    J --> K["Login screen appears"]
```

Firmware verifies the Boot Manager. The Boot Manager reads configuration and starts the loader. The loader verifies the kernel and boot drivers. A failure produces a recovery screen. A success continues to kernel initialization, measurement, key release, and login. The diagram shows why Windows needs both firmware verification and internal verification: each covers components loaded at a different time. See [[BitLocker-Integration]].

### 2.1 Verification of boot drivers

Boot drivers are needed to access the system disk. Windows checks their signatures before loading them. A driver without a trusted signature is rejected. Driver signing enforcement extends into runtime for newly installed drivers. This reduces the risk of a malicious driver running with kernel privileges. See [[Signature-Verification]].

### 2.2 Failure behavior

A failed verification stops boot and displays a recovery message. The message often names the file that failed and a status code. These messages appear before the operating system fully loads, so later logs may not contain them. Photographing the screen preserves the status code and the file name for later analysis. Record the screen during an incident. See [[Boot-Log-Analysis]].

### 2.3 Measured Boot and attestation

Windows records boot components in the TPM. A device health attestation service compares measurements with expected values. A device that does not match can be denied access to corporate resources. This is a strong enforcement point because it applies even when the device appears to be running normally. This gives organisations a way to detect boot changes even when signatures were valid. It is the main reason attestation is deployed alongside Secure Boot rather than instead of it. See [[TPM-Attestation]].

### 2.4 BitLocker interaction

BitLocker can seal its key to the measured boot state. If the boot chain changes, the key does not unseal and the machine asks for a recovery key. This protects data when an attacker modifies the boot path. If the measurement differs, the machine asks for a recovery key that the attacker does not have. See [[BitLocker-Integration]].

### 2.5 Group Policy controls

Group Policy can require Secure Boot, configure UEFI variables, and report status. Administrative templates provide settings for Secure Boot state and key management. Compliance reporting collects state from managed devices. This lets an organisation find machines that booted in legacy mode or had verification disabled. It also supports audits because the reported state is evidence. See [[Boot-Hardening]].

## 3. Security analysis: Windows Secure Boot threats

- Disabled Secure Boot. The chain is not verified and bootkits can load.
- Vulnerable signed component. A signed loader with a flaw can be abused until revoked.
- Boot Configuration Data tampering. An attacker with administrative rights can add a boot option.
- Recovery environment abuse. An attacker at the console may reach recovery tools.
- Stale revocations. A machine that missed updates still accepts a vulnerable loader. See [[PK-KEK-db-dbx]].

> [!warning+] Secure Boot plus Trusted Boot still has limits
>
> A valid signature does not prove the code is safe. Revocations, updates, and measurement are still required.

Root cause: verification depends on keys and on the operating system continuing the check. Detection includes checking Secure Boot state, reviewing BCD entries, and collecting attestation results. Mitigation includes enforced policy, current revocations, driver signing, BitLocker with TPM, and restricted physical access. See [[Boot-Hardening]].

### 3.1 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| Bootkit in boot chain | Write access or vulnerability | Persistent privileged code | Secure and Trusted Boot |
| BCD tampering | Administrative rights | Malicious boot option | Permissions and baselines |
| Vulnerable signed loader | Valid signature | Verification bypass | Revocation updates |
| Recovery console abuse | Physical access | Unauthenticated tools | Firmware password and encryption |

### 3.2 Real-world pattern

A common finding is a machine where Secure Boot is enabled but a third-party boot option chain-loads an unsigned loader. Because firmware only verified the Windows Boot Manager, the chain depends on Windows continuing verification. If the third-party loader is started directly through a boot entry, that continuation may not happen. See [[Bootloader-Tampering]].

## 4. Practical implementation: Checking Windows Secure Boot

### 4.1 Check state

```powershell
# Confirm Secure Boot is active
Confirm-SecureBootUEFI

# Read setup mode
Get-SecureBootUEFI -Name SetupMode
```

Purpose and options. `Confirm-SecureBootUEFI` returns a Boolean. `Get-SecureBootUEFI` reads the variable. Reading needs no elevation. Expected output is `True` and a setup mode value of 0. A common error is an object-not-found message on legacy systems. See [[UEFI-Variables]].

### 4.2 Check boot configuration and encryption

```powershell
# List boot entries
bcdedit /enum all

# Show BitLocker protection status
manage-bde -status
```

Purpose and options. `bcdedit /enum all` lists boot objects. `manage-bde -status` shows encryption status. Reading needs no elevation in most cases. Expected output is a set of BCD sections and volume status including key protectors. Review for unexpected boot entries. See [[Windows-Boot-Process]].

### 4.3 Review boot events

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Microsoft-Windows-Kernel-Boot'} -MaxEvents 20 |
    Format-Table TimeCreated, Id, Message -AutoSize
```

Purpose and options. `Get-WinEvent` filters System events by provider. Reading may need Event Log Readers membership. Expected output is boot-related events. An empty result means no recent events from that provider. See [[Boot-Log-Analysis]]. Record the status code and file name together, since either alone may be ambiguous.

> [!note]+ Safety
>
> Do not edit BCD settings or disable Secure Boot on a host. Use a virtual machine with a snapshot.

## 5. Advanced topics: Enterprise enforcement

Enterprises enforce Windows boot security through Group Policy and device management. They require Secure Boot, enable Trusted Boot, deploy BitLocker with TPM protectors, and collect boot measurements. A device that fails attestation is quarantined. Driver signing policies block unsigned drivers. These controls address both theft and malware persistence. They also support compliance reporting because each control produces a state that can be collected centrally.

Key management at scale requires planning. Replacing vendor keys narrows trust but requires a signed entry for every boot component used in the fleet. Some organisations keep vendor keys and rely on measurement for detection. This is a policy choice with different operational costs. Key replacement gives tighter control but more work. Keeping vendor keys with attestation gives visibility with less work but less prevention. See [[UEFI-Secure-Boot-Keys]].

Research topics include bootkit detection through hardware telemetry, attestation of Windows boot state to cloud services, and measurement of configuration data. See [[Measured-Boot]].

### 5.1 Troubleshooting checklist

Confirm UEFI mode and Secure Boot state. Confirm setup mode is 0. Review BCD entries for unexpected options. Check BitLocker protection status. Review boot events. Use the recovery environment to repair configuration rather than disabling verification. See [[Secure-Boot-Troubleshooting]].

## More depth: Windows boot integrity in practice

### 5.2 The role of the Boot Configuration Data

The Boot Configuration Data store is central to Windows boot security because it decides which loader starts. It is not covered by Secure Boot signatures. Protection comes from file permissions on the EFI System Partition and from administrative access control. An attacker who gains administrative rights can add an entry that points to a different loader. If that loader is signed by a trusted key, Secure Boot will not stop it. The chain depends on the option that was actually selected, not on the one the administrator assumes was selected. Reviewing BCD entries against a baseline is therefore a required check, not an optional one. See [[Boot-Managers]].

### 5.3 Trusted Boot in detail

Trusted Boot begins after firmware verifies the Boot Manager. The Boot Manager verifies the Windows loader. The loader verifies the kernel, the hardware abstraction layer, and boot drivers. A failure at any step stops the boot and produces a recovery message. This layered design matters because firmware cannot verify components that are loaded later by the operating system itself. Without Trusted Boot, a firmware-level check would protect only the first file. See [[Trusted-Boot]].

### 5.4 Driver signing enforcement

Windows requires drivers to be signed for kernel-mode use on 64-bit systems. Boot drivers are checked during startup. Runtime driver installation is also checked. An unsigned driver is rejected. This protects against a common persistence technique where an attacker installs a malicious driver to gain kernel privileges. This closes a path where an attacker with administrative rights could load arbitrary kernel code. organisations can tighten policy further with Hypervisor-protected Code Integrity, which moves driver validation into an isolated environment. See [[Signature-Verification]].

### 5.5 Secure Boot and recovery tools

Recovery tools can bypass normal boot verification because they are started from trusted media. An attacker with physical access may use them to access files or repair boot configuration. BitLocker protects data in this scenario because the recovery tools cannot read the encrypted volume without a key. Firmware passwords and physical security reduce the chance that an attacker reaches these tools. See [[Evil-Maid-Attack]].

### 5.6 Device health attestation

Device health attestation collects boot measurements and compares them with expected values. The service can require Secure Boot, Trusted Boot, and specific measured components. A device that fails can be denied access to corporate resources. This makes boot state part of an access decision. It also creates a record that supports investigations. The record is useful because boot state is difficult to reconstruct after a machine has been running for weeks. See [[TPM-Attestation]].

### 5.7 Interaction with Fast Startup

Fast Startup saves a kernel image and restores it on the next start. Parts of the normal boot chain are skipped, so verification and measurement may not run in the usual way. Security tooling should treat resume as a separate state. Disabling Fast Startup is a common step when investigating boot integrity issues. See [[Windows-Boot-Process]].

### 5.8 Common misconceptions

A common misconception is that Secure Boot encrypts the disk. It does not; BitLocker does that. Another is that Secure Boot protects the Boot Configuration Data store. It does not; permissions do. A third is that all signed boot components are safe. A signed component with a vulnerability remains trusted until its signature is revoked. Understanding these boundaries prevents false confidence. See [[Boot-Security-Comparison]].

### 5.9 Review checklist

Record Secure Boot state, setup mode, BCD entries, BitLocker status, and key database values for each device. Confirm Trusted Boot is active. Confirm driver signing is enforced. Confirm revocation updates are applied. Review attestation results. Investigate any event where Secure Boot was disabled. These checks cover the layers that work together to protect Windows boot. See [[Boot-Hardening]].

## Case study: Attestation caught a boot change

### Background

An organisation used device health attestation to check Windows boot state. A laptop reported a measurement that differed from the expected value after a routine update.

### What happened

The attestation service quarantined the device. Investigators found that an update had installed a third-party boot component that was signed but not part of the approved build. Signatures were valid, so Secure Boot reported no failure. Only the measurement revealed the change. The team removed the component, rebuilt the device, and updated the approved measurement baseline after verifying the update was legitimate. They also reviewed other devices that received the same update to see whether the component was present.

### Response and lesson

The organisation learned that signature verification and measurement answer different questions. They added a process to review attestation differences before approving new boot components. The incident showed that attestation is valuable precisely when a change is technically trusted but operationally unexpected. It also showed that a baseline must be maintained deliberately; an outdated baseline produces false alarms. See [[TPM-Attestation]] and [[Measured-Boot]].

A device health attestation service gives organisations a way to detect boot changes even when every signature is valid.

Checking setup mode in addition to the enabled flag prevents a false sense of security.

## Related notes

- [[Windows-Boot-Process]] — the full sequence.
- [[Trusted-Boot]] — Windows component verification.
- [[Secure-Boot-Architecture]] — the firmware layer.
- [[BitLocker-Integration]] — TPM-backed encryption.
- [[Linux-Secure-Boot]] — the Linux comparison.
- [[TPM-Attestation]] — reporting boot state.

## References

- [Microsoft Learn: Secure Boot](https://learn.microsoft.com/en-us/windows/security/operating-system-security/system-security/secure-the-windows-10-boot-process) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Secure Boot key management](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/secure-boot-key-creation-and-management-guidance-using-powershell) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: bcdedit](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bcdedit) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: manage-bde status](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/manage-bde-status) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Get-SecureBootUEFI](https://learn.microsoft.com/en-us/powershell/module/security/support/get-securebootuefi) — Microsoft. Accessed 2026-11-25.
- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
