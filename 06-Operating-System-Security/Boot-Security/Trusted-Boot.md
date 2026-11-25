---
title: Trusted Boot
aliases:
  - Windows Trusted Boot
tags:
  - operating-system-security
  - boot-security
  - windows
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Trusted Boot

Trusted Boot is the Windows mechanism that verifies the kernel, the hardware abstraction layer, and boot drivers before they load. It extends the chain of trust beyond the first component verified by firmware.

> [!info]+ Key idea
>
> Firmware verifies only the Windows Boot Manager. Trusted Boot continues the verification inside Windows, checking the kernel and boot drivers so a verified bootloader cannot load unverified components.

## 1. Fundamentals: Extending verification

Secure Boot verifies the first EFI application that firmware loads. On Windows this is the Boot Manager. Everything loaded after that is outside firmware's view. Trusted Boot fills the gap by having Windows verify its own kernel and boot drivers. Without it, a verified Boot Manager could load any kernel file, and the firmware check would provide little protection. See [[Windows-Secure-Boot]] and [[Secure-Boot-Architecture]].

A failure in this verification stops the boot and shows a recovery screen. The screen names the file that failed and a status code. These details identify the component that was rejected and the reason. They are the first evidence to collect. The system does not silently fall back to an unverified component. This fail-closed behaviour is deliberate: a broken boot is preferable to running unverified kernel code. See [[Secure-Boot-Troubleshooting]].

> [!note]+ Terminology
>
> The "hardware abstraction layer" is a layer that hides hardware differences from the kernel. "Boot drivers" are drivers needed to access the system disk. "Early launch anti-malware" is a driver that loads early to scan other boot drivers.

### 1.1 What Trusted Boot checks

Trusted Boot checks the Windows kernel image, the hardware abstraction layer, and boot drivers. It also checks the boot manager that starts the loader. Components that are not part of this set are not covered. Configuration files and user-mode applications are handled by other controls. See [[Boot-Security-Comparison]]. See [[Kernel-Loading]].

### 1.2 Historical background

Trusted Boot was introduced with Windows 8 alongside Secure Boot. It addressed the fact that firmware verification alone could not cover components loaded later. Later Windows versions added measured boot and driver signing enforcement, which extended the model into runtime. This evolution reflects the fact that a boot-time check alone cannot protect a system that runs for weeks. See [[Windows-Boot-Process]].

## 2. Technical internals: The verification chain

The flowchart below shows Trusted Boot with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Firmware verifies Boot Manager"] --> B["Boot Manager verifies Windows loader"]
    B --> C["Loader verifies kernel signature"]
    C --> D["Loader verifies HAL signature"]
    D --> E["Loader verifies boot drivers"]
    E --> F{"All signatures valid"}
    F -->|No| G["Recovery screen with error"]
    F -->|Yes| H["Load early anti-malware driver"]
    H --> I["Scan remaining boot drivers"]
    I --> J["Kernel starts"]
    J --> K["Measurements extend into TPM"]
```

Firmware verifies the Boot Manager. The Boot Manager verifies the loader. The loader verifies the kernel, hardware abstraction layer, and boot drivers. An early anti-malware driver can then scan others. Measurements extend into the TPM. See [[Measured-Boot]].

### 2.1 Boot driver verification

Boot drivers are loaded before the disk is fully available. Windows checks their signatures as part of the boot process. A driver that fails verification is not loaded. If the driver is essential to starting the system, the machine may enter recovery instead. This is why driver updates should be tested before wide deployment. Administrators should never solve the problem by turning off verification. This prevents an attacker from using a malicious driver to gain kernel privileges. It also prevents an unsigned driver from causing a boot failure by accident. See [[Signature-Verification]].

### 2.2 Early launch anti-malware

Windows supports an early launch anti-malware driver. It loads before other boot drivers and can decide whether a driver is safe. A driver flagged as malicious can be blocked. This is separate from signature verification: a signed driver can still be flagged. See [[Boot-Hardening]].

### 2.3 Measurement alongside verification

Windows measures boot components into the TPM as well as verifying them. The measurements support attestation and BitLocker key release. Verification prevents known bad components; measurement records what actually ran. A component can be verified and still differ from the expected build, which is a gap only measurement covers. The two mechanisms are implemented in separate parts of Windows but produce a combined result. See [[TPM-Measurements]].

### 2.4 Failure handling

A verification failure produces a recovery screen and a status code. The machine does not continue with an unverified component. This is different from measured boot, which would record the change and continue. An organisation choosing between models is choosing between availability and strict integrity. Windows uses verification first and measurement alongside it. See [[Windows-Secure-Boot]].

## 3. Security analysis: Trusted Boot threats

- Disabled Secure Boot. Trusted Boot still runs but the first component could be malicious.
- Vulnerable signed driver. A signed driver with a flaw can be abused until revoked.
- Boot Configuration Data tampering. An attacker can add an option that bypasses the expected path.
- Physical access. Recovery tools can be reached at the console. See [[Evil-Maid-Attack]].

> [!warning]+ Trusted Boot verifies, it does not measure behaviour
>
> A signed component with a vulnerability passes verification. Revocations, updates, and attestation remain necessary.

Root cause: firmware cannot verify components it does not load. Detection includes reviewing boot events and attestation results. Mitigation includes Secure Boot, driver signing, revocation updates, and BitLocker with TPM. See [[Boot-Hardening]].

### 3.1 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| Unsigned boot driver | Write access or install rights | Boot failure or bypass | Driver signing enforcement |
| Vulnerable signed driver | Valid signature | Kernel code execution | Revocation and updates |
| BCD tampering | Administrative rights | Wrong boot path | Permissions and baselines |
| Recovery tool abuse | Physical access | Unauthenticated access | BitLocker and firmware password |

### 3.2 Real-world pattern

A common issue is a third-party driver that is not properly signed. Trusted Boot rejects it and the machine enters recovery. The safe fix is to obtain a signed version, not to disable verification. Disabling verification would remove protection across the whole boot chain for a problem in one driver, which is a disproportionate response. See [[Boot-Hardening]]. See [[Secure-Boot-Troubleshooting]].

## 4. Practical implementation: Inspecting Trusted Boot

### 4.1 Check Secure Boot and TPM

```powershell
# Confirm Secure Boot is active
Confirm-SecureBootUEFI

# Report TPM status
Get-TPM
```

Purpose and options. `Confirm-SecureBootUEFI` returns a Boolean. `Get-TPM` reports TPM readiness. Reading needs no elevation. Expected output is a Boolean and a TPM status table. These show whether the prerequisites for Trusted Boot are present. See [[TPM-2.0]].

### 4.2 Review boot events

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Microsoft-Windows-Kernel-Boot'} -MaxEvents 20 |
    Format-Table TimeCreated, Id, Message -AutoSize
```

Purpose and options. `Get-WinEvent` filters the System log. Reading may need Event Log Readers membership. Expected output is boot events. A common error is no events from the provider. See [[Boot-Log-Analysis]].

### 4.3 Check driver signing policy

```powershell
# Show code integrity policy status where available
Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard |
    Select-Object CodeIntegrityPolicyEnforcementStatus, VirtualizationBasedSecurityStatus |
    Format-List
```

Purpose and options. `Get-CimInstance` reads Device Guard status.  Expected output shows enforcement status. An empty result means the feature is not configured. Check the feature on a representative device before assuming it is active across the fleet. See [[Boot-Hardening]].

> [!note]+ Safety
>
> Do not change boot configuration or driver signing policy on a host. Use a virtual machine for experiments.

## 5. Advanced topics: Trusted Boot and enterprise policy

Enterprises combine Trusted Boot with Group Policy, BitLocker, and attestation. Device Guard can enforce a code integrity policy that limits which binaries run. Hypervisor-protected Code Integrity moves driver validation into an isolated environment. These controls address attacks that might bypass ordinary kernel checks. They also give the organisation a policy that can be reported centrally, rather than relying on each machine's local state. See [[Windows-Secure-Boot]]. See [[BitLocker-Integration]].

Recovery planning matters because a rejected driver can prevent boot. Keep recovery media and a documented process. Store recovery keys where they are available to authorised staff but not on the affected device. Test the process before relying on it during an incident. Test policy changes on a pilot group before fleet deployment. A driver or policy change that blocks boot on one machine will block it on every machine with the same build. See [[Secure-Boot-Troubleshooting]].

Research topics include verified boot of virtual machines, attestation of driver state, and hardware enforcement of code integrity. See [[Measured-Boot]].

### 5.1 Review checklist

Confirm Secure Boot is enabled. Confirm Trusted Boot is active. Confirm boot drivers are signed. Confirm early launch anti-malware is configured where required. Review boot events. Confirm revocations are current. See [[Boot-Hardening]].

## More depth: How Trusted Boot fits Windows security

### 5.2 The complete verification sequence

The full Windows verification sequence has three owners. Firmware verifies the Boot Manager using the key databases. The Boot Manager and Windows loader verify the kernel, hardware abstraction layer, and boot drivers. Windows then enforces driver signing for later loads. Each owner covers a different part of the chain. A gap in any one layer leaves a path for an attacker. This is why guidance always pairs Secure Boot with Trusted Boot rather than treating them as alternatives. See [[Chain-of-Trust]].

### 5.3 Early launch anti-malware in detail

An early launch anti-malware driver registers with Windows and loads before other boot drivers. It receives information about each driver as it is about to load and can classify it as good, bad, unknown, or critical. A bad driver can be prevented from loading. A driver classified as critical may be allowed because the system cannot start without it, even when it is flagged. Understanding this exception avoids surprise during incident review. A critical bad driver may be loaded in a safe mode because the system cannot start without it. This mechanism is independent of signature verification: a signed driver can be flagged as malicious. It gives endpoint security software a foothold before the operating system is fully running. See [[Boot-Hardening]].

### 5.4 Measured boot alongside verification

Windows measures boot components into the TPM while it verifies them. The measurement happens even when verification succeeds. A verifier can therefore detect a component that changed but is still signed by a trusted key. This is the practical reason organisations deploy attestation: a valid signature does not imply that the component matches the expected build. The measurement log records each event so a difference can be explained. See [[TPM-Measurements]].

### 5.5 Verification and key release

BitLocker can seal its key to the measured boot state. Trusted Boot and measured boot together determine whether the key is released. If a boot component fails verification, the boot stops. If a component changes but remains trusted, the measurement differs and the key may not unseal. The machine then asks for a recovery key. This is a deliberate trade-off: data protection is preferred over unattended startup when the boot state is uncertain. Users should understand that a recovery prompt after an update can be legitimate. This protects data even when signature verification alone would allow the boot. See [[BitLocker-Integration]].

### 5.6 Recovery behavior

When Trusted Boot rejects a component, Windows does not continue silently. It shows a recovery screen with a status code such as `0xc0000428` for a digital signature problem. The message usually names the file. Record the code and file name before rebooting because the next attempt may produce a different screen. A common fix is to restore the signed version of the file from trusted media. Disabling verification to bypass the error is unsafe. See [[Secure-Boot-Troubleshooting]].

### 5.7 Interaction with Fast Startup

Fast Startup can save a kernel image and restore it on the next start. In that path, some verification and measurement steps may be skipped because the saved image is restored rather than freshly loaded. Security investigations should account for this. Disabling Fast Startup gives a clearer boot sequence for analysis. See [[Windows-Boot-Process]].

### 5.8 Limitations

Trusted Boot verifies signatures but does not assess behaviour. A signature proves identity and integrity, not intent. This distinction explains why a compromised signing key is such a serious event. It does not protect against a vulnerability in a signed component until a revocation is issued. It does not verify configuration data such as the Boot Configuration Data store. It does not protect data, which is the role of BitLocker. It also does not stop an attacker who exploits a vulnerability in an approved driver after it loads. Runtime security tools remain necessary. Understanding these limits prevents overestimating what the mechanism provides. See [[Boot-Security-Comparison]].

### 5.9 Review checklist

Confirm Secure Boot is enabled and the platform is in user mode.   Confirm early launch anti-malware is enabled where policy requires it. Review boot events for verification failures.  Check that BitLocker recovery keys are stored securely. Test changes on a pilot group. See [[Boot-Hardening]].

## Case study: An unsigned driver blocked at boot

### Background

A company deployed a new storage controller driver through its standard software distribution. The driver package was internally built and had not been signed.

### What happened

After the update, several machines entered recovery because Trusted Boot rejected the unsigned boot driver. The update process had not tested a boot driver change. It had treated the driver like any other software package, which was incorrect because this driver loaded before the operating system was fully running. Administrators were tempted to disable Secure Boot to restore service.

### Response and lesson

The team signed the driver with an approved certificate, rebuilt the affected machines, and re-enabled verification. They added a rule that boot driver changes must be tested in a pilot group. The incident showed that Trusted Boot works as designed but that operational processes must account for it. They also added a verification step that checks every boot-critical file for a signature before release. See [[Secure-Boot-Troubleshooting]].

Trusted Boot extends verification beyond the first component, which is why firmware-level Secure Boot alone is not enough on Windows.

A driver that fails verification should be replaced with a signed version rather than allowed through by disabling the check.

Early launch anti-malware software can block a driver that is signed but known to be malicious.

Boot failures that occur before the event log starts are captured on the recovery screen.

## Related notes

- [[Windows-Secure-Boot]] — the firmware layer.
- [[Secure-Boot-Architecture]] — verification model.
- [[Measured-Boot]] — recording model.
- [[BitLocker-Integration]] — key protection.
- [[Boot-Log-Analysis]] — event analysis.
- [[Signature-Verification]] — how signatures are checked.

## References

- [Microsoft Learn: Secure Boot](https://learn.microsoft.com/en-us/windows/security/operating-system-security/system-security/secure-the-windows-10-boot-process) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Early Launch Antimalware](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/early-launch-antimalware) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Driver signing](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/driver-signing) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent) — Microsoft. Accessed 2026-11-25.
- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
