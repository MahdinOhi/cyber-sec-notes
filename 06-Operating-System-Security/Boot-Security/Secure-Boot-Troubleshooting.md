---
title: Secure Boot Troubleshooting
aliases:
  - Secure Boot Failure Diagnosis
tags:
  - operating-system-security
  - boot-security
  - troubleshooting
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Secure Boot Troubleshooting

Secure Boot troubleshooting is the structured diagnosis of failures caused by signature verification, key configuration, or boot component changes. The goal is to restore a trusted boot without disabling verification, because an available but unverified machine is not a resolved problem. This note is written for administrators and responders who need a repeatable method that preserves security while restoring availability.

> [!info]+ Key idea
>
> Diagnose in layers: confirm firmware mode using the directory test or environment variable, check Secure Boot state, inspect boot entries, verify signatures, then examine logs. Disabling Secure Boot should be a last resort in a lab, not the default fix. Each layer has a command that gives a concrete answer. Write down that answer before moving on, so a later change can be compared with it.

## 1. Fundamentals: Common failure categories

Secure Boot failures fall into several categories. A boot component may be unsigned or changed. A signature may be revoked after a vendor advisory. A key database may be missing or malformed, which can silently disable enforcement. The platform may be in setup mode with no Platform Key enrolled. A firmware update may have reset keys to vendor defaults, changing the trust set. A boot entry may point to the wrong file. A changed command line can also alter behaviour without changing code, so review parameters as well as paths. See [[Secure-Boot-Architecture]] and [[PK-KEK-db-dbx]].

Each category produces different evidence and needs a different response. Treating them as one problem leads to unnecessary changes and can weaken security. A methodical approach is faster in the long run and produces a record that supports later review. An unsigned component usually stops the boot with a verification error. A missing key may leave Secure Boot apparently enabled but not enforced. A wrong boot entry may cause a generic "no boot device" message. See [[Boot-Log-Analysis]].

> [!note]+ Terminology
>
> "Setup mode" means no Platform Key is enrolled and keys can be changed freely. "User mode" means keys are enrolled and enforced. "Revoked" means a signature is listed in `dbx` and rejected. "Fallback path" is the default EFI application firmware tries.

### 1.1 Symptoms

Common symptoms include a machine that will not start after an update, a recovery screen naming a file, a boot menu that no longer lists the operating system after a disk change, a system that boots only when Secure Boot is disabled, which indicates an unsigned component, and a BitLocker recovery prompt after a firmware change that altered measured boot values. Each symptom points to a different layer and should be matched to the diagnostic flow below. See [[BitLocker-Integration]].

### 1.2 Historical background

Early Secure Boot implementations caused widespread boot failures when users installed alternative operating systems. The shim mechanism and machine owner keys were developed to resolve this without disabling verification. Modern systems are more compatible, but configuration errors and revocation updates remain common causes of failures that require careful diagnosis. See [[Linux-Secure-Boot]].

## 2. Technical internals: Diagnostic flow

The flowchart below shows a diagnostic sequence with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Boot failure reported"] --> B{"Firmware mode UEFI"}
    B -->|No| C["Enable UEFI and reinstall bootloader"]
    B -->|Yes| D{"Secure Boot state"}
    D -->|Disabled| E["Check why it was disabled"]
    D -->|Enabled| F{"Setup mode is 0"}
    F -->|No| G["Enroll keys and return to user mode"]
    F -->|Yes| H{"Boot entry points to expected file"}
    H -->|No| I["Repair boot entry"]
    H -->|Yes| J{"Component signature valid"}
    J -->|No| K["Restore signed component or sign it"]
    J -->|Yes| L["Review logs and measurements"]
```

Diagnosis proceeds from firmware mode through state, keys, boot entries, and signatures. A failure at each step points to the next action. The diagram prevents skipping a layer and fixing the wrong problem. See [[Boot-Hardening]].

### 2.1 Confirm firmware mode

A system in legacy BIOS mode cannot use Secure Boot. Check for `/sys/firmware/efi` on Linux or the `$env:firmware_type` variable on Windows. If the system is in legacy mode, UEFI must be enabled and the bootloader reinstalled. Secure Boot cannot work in legacy mode. See [[BIOS]].

### 2.2 Check state and setup mode

`mokutil --sb-state` or `Confirm-SecureBootUEFI` reports whether Secure Boot is active. These commands need no elevation and are the first check to run on an affected machine. `Get-SecureBootUEFI -Name SetupMode` or the `SetupMode` variable shows whether keys are enrolled. A system in setup mode is not protected even if the enabled flag is set. Checking both values is essential. A single Boolean cannot describe the trust state. See [[UEFI-Variables]].

### 2.3 Inspect boot entries

`efibootmgr -v` and `bcdedit /enum all` show boot entries with their full device paths and parameters. Confirm the entry points to a file that exists and that the path matches the approved build. A changed device path can result from disk replacement or partition changes. Repair the entry from trusted media rather than guessing a new path. See [[Boot-Managers]].

### 2.4 Verify signatures

`sbverify --cert` checks a Linux EFI application offline. `Get-AuthenticodeSignature` checks a Windows file. Confirm the certificate matches the key in `db` and the signature is not in `dbx`. A wrong certificate produces a false failure. See [[Signature-Verification]].

### 2.5 Review logs

Journal and Windows event logs may record the failure. A recovery screen often names the rejected file and a status code. Collect this evidence before rebooting because it may not reappear. Photograph the screen if you cannot copy the text, because the message may not appear again. See [[Boot-Log-Analysis]].

## 3. Security analysis: Safe troubleshooting principles

The central risk is disabling verification to fix a boot problem. That restores availability but removes protection. Safer options include restoring a signed file, signing a legitimate custom component with an enrolled key, applying current revocations, and repairing boot entries. Each preserves verification while fixing the fault. See [[Boot-Hardening]].

> [!warning]+ Do not disable Secure Boot as a routine fix
>
> Disabling verification may let a malicious boot component load before any defense is active. Treat it as a temporary lab-only step with a plan to re-enable it.

### 3.1 Threat summary

| Symptom | Likely cause | Safe response |
|---|---|---|
| Recovery screen naming a file | Signature failure | Restore signed file |
| Extra boot entry | Tampering or update | Review and remove if unexpected |
| Enabled but setup mode | Missing keys | Enroll trusted keys |
| Boot works only when disabled | Unsigned component | Sign or replace component |
| Recovery key prompt | Measurement change | Verify change then use key |

### 3.2 Real-world pattern

A kernel update fails and the machine boots an older kernel. The new kernel file exists but was not signed because the signing step failed during installation after a power interruption. The safe fix is to reinstall or sign the kernel with an enrolled key, not to disable Secure Boot. A temporary disablement would leave every later boot unverified. See [[Kernel-Loading]].

## 4. Practical implementation: Commands

### 4.1 Linux diagnostics

```bash
# Confirm UEFI mode
test -d /sys/firmware/efi && echo "UEFI" || echo "Legacy"

# Check Secure Boot state
mokutil --sb-state

# List boot entries
efibootmgr -v

# Verify an EFI application
sbverify --cert /path/to/cert.pem /boot/efi/EFI/BOOT/bootx64.efi

# Review the previous boot
journalctl -b -1 --no-pager | grep -i "signature\|efi\|boot" | head -40
```

Purpose and options. Each command checks one layer. Root may be needed for some files. Expected output includes a mode, a state, boot paths, a verification result, and log lines. A common error is a wrong certificate, which produces a false verification failure. Confirm the certificate before changing any files, since a wrong certificate makes a valid file look invalid. See [[Linux-Secure-Boot]].

### 4.2 Windows diagnostics

```powershell
# Confirm Secure Boot and setup mode
Confirm-SecureBootUEFI
Get-SecureBootUEFI -Name SetupMode

# List boot entries
bcdedit /enum all

# Check BitLocker status
manage-bde -status

# Review boot events
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Microsoft-Windows-Kernel-Boot'} -MaxEvents 20 |
    Format-Table TimeCreated, Id, Message -AutoSize
```

Purpose and options. These commands report boot state and configuration. Reading needs no elevation. Expected output includes a Boolean, variable values, boot entries, encryption status, and events. A setup mode value of 1 is a finding even when Secure Boot reports enabled. See [[Windows-Secure-Boot]].

> [!note]+ Safety
>
> Do not change keys or disable Secure Boot on a production host. Use a virtual machine with a snapshot for experiments. Keep recovery keys available and verified before any key operation.

## 5. Advanced topics: Key and revocation problems

A missing Platform Key places the platform in setup mode, where changes are accepted without a signature. Re-enrolling keys must use vendor tools and trusted key material. A failed enrollment can make the machine unable to boot any component, because no accepted signature remains. Plan recovery before starting and test it on a lab device. See [[UEFI-Secure-Boot-Keys]].

A revoked loader may fail after a `dbx` update. The fix is to use a current signed loader, not to remove the revocation. Removing a revocation restores trust in a component that was deliberately rejected because it was unsafe. Removing a revocation restores a known-bad component. See [[PK-KEK-db-dbx]].

A firmware update that resets keys requires re-provisioning with the organisation's trusted key material. Verify key state after every firmware update. Include this in change management because some firmware silently resets configuration. See [[Firmware-Security]].

Research topics include automated boot failure analysis and recovery tools that restore trusted boot configuration without weakening policy. Each aims to reduce the pressure to disable verification during an outage. See [[Boot-Hardening]].

### 5.1 Troubleshooting checklist

Confirm UEFI mode. Confirm Secure Boot enabled and setup mode 0 on every affected machine. Review boot entries against the documented baseline. Verify component signatures. Check revocations against the vendor's published list. Review logs from the failed boot. Restore signed components from trusted media. Re-enable verification after any temporary change and confirm it is active with a fresh check. See [[Boot-Log-Analysis]].

## More depth: Safe diagnostic practice

### 5.2 Work from the outside in

Start with the layer closest to hardware and move toward the operating system. This mirrors the boot chain and avoids chasing symptoms. Firmware mode and key state come first. Boot entries come next. File signatures and logs come last. This order matches the way the boot chain works and avoids fixing a symptom at the wrong layer. It also makes the diagnosis repeatable. A signature failure reported in a log is not useful if the platform is in setup mode, because enforcement may not be active. State comes before signatures. See [[Chain-of-Trust]].

### 5.3 Document before changing

Record every value before making a change and keep the record outside the machine. Capture Secure Boot state, setup mode, boot entries, key variables, file hashes, and log messages. A change made without a record makes later diagnosis harder. Store the record outside the machine so it survives a failed repair or a reimage. See [[Firmware-Integrity-Monitoring]].

### 5.4 Test on a lab machine

Key provisioning and revocation changes are destructive when done incorrectly. Test the exact procedure on a virtual machine or spare device first. Confirm that the machine boots after the change and that Secure Boot remains enabled. Then apply it to production with recovery media available. See [[UEFI-Secure-Boot-Keys]].

### 5.5 Temporary disablement

Sometimes a machine cannot boot at all and verification must be suspended temporarily to recover data. Treat this as an exception with a documented reason and a time limit. Re-enable verification before returning the machine to service. Check that keys and boot entries were not changed during the exception. Record who authorised it and what changed during the window. See [[Boot-Hardening]].

### 5.6 Dual-boot complications

Dual-boot systems add complexity because several loaders share the EFI System Partition. A boot entry may point to a loader signed by a different key or stored on another disk. Updating one operating system may change shared boot files. Review all entries and confirm each loader is signed by a key the platform trusts. A loader signed by a different trusted key is valid but may not be approved by organisational policy. See [[Boot-Managers]].

### 5.7 Common misconceptions

A common misconception is that Secure Boot failures always mean malware. Most are caused by updates, revocations, or misconfiguration rather than an attack. Another is that disabling Secure Boot is harmless if the machine works afterwards. It removes a critical defense that protects the machine before any security agent runs. A third is that an enabled flag proves keys are correct. Setup mode and key databases must be checked. See [[Boot-Security-Comparison]].

### 5.8 Recovery planning

Keep vendor recovery media for each hardware model. Store BitLocker or disk encryption recovery keys in an accessible location with controlled access. Know the vendor procedure for re-enrolling Platform Keys. Test the procedure on a lab device. Test these resources before an incident. A machine that will not boot is stressful enough without hunting for keys or media. See [[BitLocker-Integration]].

### 5.9 Escalation criteria

Escalate when keys appear changed without authorisation, when a boot component cannot be explained, or when the same failure affects many machines at once. The first suggests an attack. The second suggests a supply or build problem. The third suggests a bad update. Each calls for a different response, from incident response to change management. See [[Bootkits]].

## Case study: Kernel update that would not boot

### Background

A Linux server failed to start after a kernel update. The bootloader offered the new kernel but the machine stopped with a verification error. The older kernel still worked.

### What happened

The team checked `mokutil --sb-state` and found Secure Boot enabled. `efibootmgr -v` showed a valid boot entry. `journalctl -b -1` showed a signature rejection for the new kernel image, naming the exact file that failed verification. The package installation had been interrupted and left an incomplete file with a broken signature.

### Response and lesson

The team reinstalled the kernel package from the distribution repository and verified the file with `sbverify` before rebooting. The machine started normally. They added a post-update verification step and avoided disabling Secure Boot. The incident shows that a precise diagnosis leads to a safe fix. The team also recorded the failed file hash so a similar failure could be recognised quickly on other servers updated in the same window. See [[Signature-Verification]].

Documenting each observed value before changing anything makes a safe and reversible repair possible.

## Related notes

- [[Secure-Boot-Architecture]] — how verification works.
- [[UEFI-Variables]] — state and key variables.
- [[PK-KEK-db-dbx]] — revocations.
- [[Signature-Verification]] — checking signatures.
- [[Boot-Log-Analysis]] — evidence.
- [[Boot-Hardening]] — prevention.

## References

- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [Microsoft Learn: Secure Boot](https://learn.microsoft.com/en-us/windows/security/operating-system-security/system-security/secure-the-windows-10-boot-process) — Microsoft. Accessed 2026-11-25.
- [Linux kernel documentation: EFI boot](https://www.kernel.org/doc/html/latest/admin-guide/efi.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [mokutil manual](https://www.man7.org/linux/man-pages/man1/mokutil.1.html) — man7.org. Accessed 2026-11-25.
- [efibootmgr manual](https://www.man7.org/linux/man-pages/man8/efibootmgr.8.html) — man7.org. Accessed 2026-11-25.
- [sbsigntool documentation](https://git.kernel.org/pub/scm/linux/kernel/git/jejb/sbsigntools.git) — Linux Kernel Organization. Accessed 2026-11-25.
