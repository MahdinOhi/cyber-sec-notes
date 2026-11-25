---
title: Secure Boot on Windows
aliases:
  - Windows Secure Boot
tags:
  - operating-system-security
  - windows-security
  - boot-security
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Secure Boot on Windows

> [!info]+ Key idea
> Secure Boot is a UEFI firmware feature that verifies the digital signature of each boot component, from the Windows Boot Manager through the kernel and drivers, before allowing it to run.

## 1. Fundamentals

Secure Boot protects the early boot process. It runs in UEFI firmware and checks that each component in the boot chain carries a valid signature. If a component is modified by malware, the signature check fails and firmware refuses to load it.

The feature depends on keys stored in firmware. The Platform Key establishes trust for firmware updates. Key Exchange Keys allow updates to the signature databases. The signature database, called db, contains allowed signatures. The revoked signature database, called dbx, contains hashes and signatures that must be rejected.

Windows Boot Manager is signed by Microsoft and trusted through these keys. The Boot Manager loads the Windows loader, which loads the kernel and boot-critical drivers. Each step is verified before execution. This chain of trust prevents bootkits from replacing the loader or injecting a malicious driver at startup.

Secure Boot must be enabled in firmware setup. On many modern systems it is enabled by default. In virtual machines it depends on the hypervisor exposing UEFI firmware with Secure Boot support. Generation 2 Hyper-V virtual machines and UEFI-enabled VMware VMs support it.

> [!note]+ Secure Boot versus measured boot
> Secure Boot prevents untrusted code from running. Measured Boot records hashes of what did run into a TPM. Secure Boot is preventive, measured boot is evidence-based. Both matter and are described together in [[Trusted-Boot-Windows]].

## 2. Technical Internals

At power on, firmware runs from a root of trust in read-only memory. It verifies its own modules and then examines the EFI System Partition. The firmware looks for the EFI boot application whose path is stored in a UEFI boot variable.

The Windows Boot Manager binary carries an Authenticode signature. Firmware checks the signature against the db database and confirms that it is not in dbx. If valid, control transfers to the Boot Manager.

The Boot Manager loads the Windows loader, winload.efi. On modern systems the loader is signed by Microsoft and validated through the same mechanism. winload.efi loads the kernel image and boot drivers. Driver signatures are checked against the policy, which includes the dbx revocations.

Boot variables are protected. The boot order and Secure Boot keys are stored in non-volatile firmware memory. An attacker with operating system privilege cannot normally change them. Physical access or a firmware vulnerability is required.

Microsoft updates the revocation database through Windows Update. When a vulnerable boot component is discovered, its hash or signature is added to dbx so that firmware will no longer load it. This is how bootkits that were previously trusted can be retired.

Linux distributions participate through a Microsoft-signed shim loader. This allows Secure Boot to remain enabled on dual-boot systems. The shim then validates the Linux bootloader with distribution keys. This topic is covered in `06-Operating-System-Security/Boot-Security/Windows-Secure-Boot.md` by path text.

```mermaid
flowchart TD
    A["Firmware root of trust starts"] --> B["UEFI reads Secure Boot keys"]
    B --> C["Boot Manager signature verified"]
    C --> D{"Signature trusted"}
    D --> E["Boot denied and error shown"]
    D --> F["Windows Boot Manager loads"]
    F --> G["winload.efi signature verified"]
    G --> H["Kernel and boot drivers verified"]
    H --> I["Windows kernel starts"]
    I --> J["Boot trust chain complete"]
```

The diagram shows a chain where each stage validates the next. A failure at any point stops the boot before untrusted code runs.

## 3. Security Analysis

Secure Boot blocks a major class of persistent malware. Bootkits that replace the master boot record or the EFI boot application cannot load when signature verification is enforced. It also prevents unsigned boot drivers from loading.

The main limitation is scope. Secure Boot protects boot components, not applications loaded later. It does not stop malware that runs after the kernel starts unless driver signature enforcement is also active. See [[Driver-Signing]].

A second limitation is key management. If dbx is not updated, a known-vulnerable signed component can still load. Keeping firmware and Windows updated matters. An attacker with physical access may be able to clear keys or disable Secure Boot if firmware does not protect setup access.

A third limitation is misconfiguration. Installing a custom driver or dual-boot configuration can require adding keys or disabling Secure Boot. Administrators sometimes disable it permanently instead of managing keys. Track Secure Boot state in the baseline and alert on changes.

> [!warning+] Secure Boot is not enough alone
> It protects the path from firmware to kernel. It does not protect running applications, user data or the network stack. Combine it with BitLocker, driver signing and endpoint protection.

## 4. Practical Implementation

These commands check Secure Boot state. They are read-only.

```powershell
Confirm-SecureBootUEFI
```

Confirm-SecureBootUEFI returns True when Secure Boot is enabled and supported, False when it is disabled, and may error on legacy BIOS systems. It takes no parameters. This is the primary check.

```powershell
Get-SecureBootUEFI -Name SetupMode
```

Get-SecureBootUEFI reads a UEFI variable. The Name parameter selects SetupMode. A value of 0 means keys are provisioned and Secure Boot can be enforced. A value of 1 means setup mode is active. Requires administrative privilege. Read only.

```powershell
Get-SecureBootUEFI -Name SecureBoot
```

This reads the SecureBoot variable directly. The output is a byte value that represents the state. It is useful when Confirm-SecureBootUEFI is unavailable. Requires administrative privilege.

```powershell
Get-CimInstance -ClassName Win32_ComputerSystem | Select-Object Manufacturer, Model, PCSystemType
```

Get-CimInstance reads hardware facts. Select-Object prints manufacturer, model and system type. Use this to confirm that the machine is UEFI-capable before interpreting Secure Boot results.

```powershell
Get-Command Confirm-SecureBootUEFI -Syntax
```

Get-Command prints syntax for the cmdlet. Confirm parameters before scripting.

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, BuildNumber
```

This reads the operating system version. Secure Boot support and revocation behaviour vary by build, so record the version with the result.

> [!important]+ No key changes
> Do not delete or modify UEFI keys in this exercise. Changing keys can prevent the machine from booting. Perform key management only in a disposable lab with recovery media available.

## 5. Advanced Topics

User mode and kernel mode drivers have different policy. Secure Boot combined with driver signature enforcement blocks unsigned kernel drivers. On systems without Secure Boot, an administrator can sometimes load test-signed drivers. Hypervisor-Protected Code Integrity strengthens this by validating kernel code from an isolated environment. See [[Driver-Signing]].

PCR 7 in the TPM records the state of Secure Boot policy and keys. BitLocker can seal its volume master key to PCR 7, so the disk unlocks only when Secure Boot is in the expected state. This links Secure Boot to [[BitLocker-OS]] and [[Trusted-Boot-Windows]].

Attacks against Secure Boot have targeted firmware implementations and key provisioning. A flaw in firmware that allows a variable to be written from the operating system can bypass verification. Firmware updates are therefore part of boot security.

For auditors, Secure Boot state belongs in the baseline. [[Windows-Security-Config-Audit-PS]] collects it across hosts. A machine that reports False should be investigated for bootkits and for intentional exceptions.

## Summary

Secure Boot uses UEFI keys and signature verification to build a chain of trust from firmware through the Windows Boot Manager and loader to the kernel and boot drivers. It blocks bootkits but has limited scope and depends on maintained revocation databases and correct firmware configuration.

## Cross-Links

- [[Trusted-Boot-Windows]] adds measured boot and TPM evidence.
- [[BitLocker-OS]] seals keys to boot state.
- [[Driver-Signing]] extends trust to kernel drivers.
- Boot theory: `06-Operating-System-Security/Boot-Security/Windows-Secure-Boot.md`.

## References

- [Secure Boot](https://learn.microsoft.com/en-us/windows/security/hardware-security/boot/secure-boot) — Microsoft. 2026. Accessed 2026-11-25.
- [Confirm-SecureBootUEFI](https://learn.microsoft.com/en-us/powershell/module/securitycmdlets/confirm-securebootuefi) — Microsoft. 2026. Accessed 2026-11-25.
- [UEFI Secure Boot keys](https://uefi.org/specs/UEFI/2.10/32_Secure_Boot_and_Driver_Signing.html) — UEFI Forum. 2025. Accessed 2026-11-25.
- [BitLocker and Secure Boot](https://learn.microsoft.com/en-us/windows/security/information-protection/bitlocker/bitlocker-countermeasures) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
