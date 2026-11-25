---
title: Secure Boot Architecture
aliases:
  - UEFI Secure Boot Architecture
tags:
  - operating-system-security
  - boot-security
  - secure-boot
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Secure Boot Architecture

Secure Boot is a UEFI feature that verifies the digital signature of each boot component before executing it. It builds a chain of trust from firmware keys through the bootloader and kernel.

> [!info]+ Key idea
>
> Secure Boot turns the boot chain into a verification chain: firmware trusts keys, keys verify the bootloader, and the bootloader verifies the kernel. A component that fails verification does not run.

## 1. Fundamentals: The idea of verified boot

A signature is a cryptographic value produced with a private key and verified with a public key. It proves that data came from the holder of the private key and was not changed. Secure Boot stores trusted public keys in firmware and uses them to check boot components. An EFI application whose signature matches a trusted key is allowed to run. One whose signature is missing or invalid is rejected. See [[Signature-Verification]].

The need for Secure Boot comes from a simple problem: firmware cannot tell whether a boot file is legitimate just by reading it. A malicious bootloader can look like a normal file. Signature verification provides an objective test. Without it, any attacker with write access to boot storage can install code that runs before the operating system. See [[Bootkits]] and [[Bootloader-Tampering]].

> [!note]+ Terminology
>
> "Chain of trust" means a sequence where each component verifies the next. "Platform Key" is the top-level key that establishes ownership. "Signature database" is a list of trusted keys or signatures. "Revocation database" is a list of signatures that must be rejected.

### 1.1 What Secure Boot protects

Secure Boot protects the boot path from firmware handoff to the operating system loader. It does not protect the operating system after startup, and it does not encrypt data. It also does not verify kernel command line parameters, which are data rather than code. Understanding the boundary prevents overestimating the protection. See [[Measured-Boot]] for the complementary recording model.

### 1.2 Historical background

Secure Boot was defined in the UEFI specification and became widely deployed with Windows 8. Its introduction was controversial because it could prevent alternative operating systems from booting. The Linux community addressed this with a shim bootloader and machine owner keys, which let users enroll their own trust. Modern distributions support Secure Boot out of the box. See [[Linux-Secure-Boot]].

### 1.3 Cryptographic basis

Secure Boot relies on public key cryptography. The private key stays with the signer and never reaches the machine. The public key is stored in firmware. A signature is created over a hash of the boot component. Verification recomputes the hash and checks the signature with the public key. This proves that the exact bytes were signed. A single-bit change breaks the signature. The strength depends on the key size and the protection of the private key, not on secrecy of the boot file. See [[Signature-Verification]].

### 1.4 What trust means here

In Secure Boot, trust means "signed by a key the platform owner accepts". It does not mean the code is free of bugs or safe. A signed bootloader with a vulnerability is still trusted by the firmware. This is why revocation is necessary and why organisations must track the components they accept. The model is a policy mechanism, not a guarantee of correctness. See [[PK-KEK-db-dbx]].

### 1.5 Models compared

| Model | Decision | Evidence | Main benefit |
|---|---|---|---|
| Secure Boot | Blocks unsigned code | No persistent record | Prevents unauthorized boot code |
| Measured Boot | Allows code to run | TPM measurements | Detects what ran later |
| Verified boot with fallback | Blocks and restores known-good | Sometimes | Recovers from tampering |

## 2. Technical internals: The Secure Boot chain

The flowchart below shows the chain of trust with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Platform Key establishes ownership"] --> B["KEK signs database updates"]
    B --> C["db holds trusted signatures"]
    C --> D["dbx holds revoked signatures"]
    D --> E["Firmware selects EFI application"]
    E --> F{"Signature in db and not in dbx"}
    F -->|No| G["Reject application and halt"]
    F -->|Yes| H["Execute bootloader"]
    H --> I["Bootloader verifies kernel signature"]
    I --> J{"Kernel signature valid"}
    J -->|No| K["Boot failure"]
    J -->|Yes| L["Kernel starts"]
    L --> M["OS enforces runtime policy"]
```

The Platform Key establishes ownership. Key Exchange Keys sign updates to the databases. The `db` database holds allowed signatures and `dbx` holds revoked ones. Firmware checks the bootloader against both. A valid signature allows execution. The bootloader then verifies the kernel. See [[PK-KEK-db-dbx]] and [[Chain-of-Trust]].

### 2.1 The four key variables

Secure Boot uses four authenticated variables. The Platform Key (`PK`) has one or more entries and establishes the owner. The Key Exchange Key (`KEK`) can update the signature databases. The signature database (`db`) holds allowed certificates or signatures. The forbidden signature database (`dbx`) holds revoked ones. Writes to these variables require signatures, which prevents a privileged attacker from changing trust. See [[UEFI-Secure-Boot-Keys]].

### 2.2 Setup mode and user mode

A platform in setup mode has no Platform Key enrolled. It accepts arbitrary keys and does not enforce verification. A platform in user mode has a Platform Key and enforces Secure Boot. The `SetupMode` and `SecureBoot` variables report the state. A production system should be in user mode with Secure Boot active. Checking only `SecureBoot` is insufficient because an attacker might set it while leaving the system in setup mode. See [[UEFI-Variables]].

### 2.3 Verification at each handoff

Firmware verifies the first EFI application. That application, usually a bootloader, must verify the kernel if the chain is to remain trusted. Linux achieves this through signed kernels and shim. Windows verifies its kernel and boot drivers as part of Trusted Boot. A gap occurs when a verified bootloader loads an unverified component. Unified kernel images close this gap by signing the kernel, initial RAM file system, and command line together. See [[Windows-Secure-Boot]] and [[Linux-Secure-Boot]].

### 2.4 Revocation

When a signing key is compromised or a bootloader has a serious vulnerability, its signature is added to `dbx`. Firmware then refuses to load it even if it is in `db`. Revocation updates are distributed by vendors and operating system updates. Keeping them current is part of Secure Boot operations. An attacker with an old signed but vulnerable loader can otherwise bypass verification. See [[PK-KEK-db-dbx]].

### 2.5 Interaction with measured boot

Secure Boot and measured boot can operate together. Secure Boot blocks untrusted code. Measured boot records what was loaded into the TPM. A system can use both: verification at boot and attestation afterward. Some enterprises allow unsigned code to boot but detect it through measurement, while others block it. The choice depends on operational needs. See [[Measured-Boot]].

### 2.6 How a signature check happens

Firmware locates the signature in the EFI application according to the Authenticode format. It identifies the signing certificate or signature and compares it with entries in `db`. It also checks `dbx` for a match. A component that is both allowed and not revoked passes. A component that is revoked fails even if it is also in `db`. The revocation check takes precedence. Understanding this order explains why an old signed loader stops working after a `dbx` update. See [[PK-KEK-db-dbx]].

### 2.7 Boot policy in Windows

Windows aligns its boot policy with Secure Boot. The Boot Manager verifies the Windows loader, and the loader verifies the kernel and boot drivers. A failure produces a recovery message rather than an silent boot. Group Policy can require Secure Boot and report compliance. This layered design is called Trusted Boot. See [[Trusted-Boot]] and [[Windows-Secure-Boot]].

## 3. Security analysis: Secure Boot threats

Secure Boot is strong but has limits.

- Key compromise. A leaked private key lets an attacker sign malicious components. Revocation is the response.
- Vulnerable signed components. A signed loader with a bug can be abused without breaking signatures.
- Setup mode left open. Any key can be enrolled, so verification is meaningless.
- Wrong trust configuration. Enrolling a broad certificate can accept more code than intended.
- Physical access with firmware tools. Some systems allow key changes through a password or physical presence; weak credentials undermine this.
- Parameter tampering. Kernel command line data is not signed. See [[Bootloader-Tampering]].

> [!warning]+ Secure Boot is not anti-malware
>
> It verifies boot components against keys. It does not scan for malware, protect data, or verify configuration data. A compromised system with valid signatures will boot normally. It also does not protect the operating system from vulnerabilities that are exploited after startup, and it does not prevent a user from authorised changes to keys. Treat it as one control among many.

Root cause: trust is expressed through keys, so key management is the real security problem. Detection includes checking state, reviewing key databases, and monitoring revocation updates. Mitigation includes strong key protection, user mode, current revocations, signed kernels, and measured boot. See [[Boot-Hardening]].

### 3.1 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| Key compromise | Access to private signing key | Arbitrary signed code | Key protection and revocation |
| Vulnerable signed loader | Valid signature exists | Verification bypassed | dbx updates |
| Setup mode open | Configuration state | Any key trusted | Enforce user mode |
| Parameter tampering | Menu access | Security features disabled | Menu password |

### 3.2 Real-world pattern

A common incident involves a machine that boots a vulnerable third-party loader signed by a certificate that was later revoked. Secure Boot reported enabled, but the revocation list was old. Attackers used the loader to load a modified kernel. Response required applying the revocation update, removing the loader, and reinstalling. The lesson is that Secure Boot is a managed system, not a one-time setting. The team also found that the loader was signed by a development certificate that had been added for a previous project and never removed. They tightened enrolment procedures and required review for any new signing certificate. See [[UEFI-Secure-Boot-Keys]].

## 4. Practical implementation: Checking Secure Boot

The commands below are read-only and illustrative.

### 4.1 Linux state

```bash
# Report Secure Boot state
mokutil --sb-state

# Verify an EFI binary against a certificate
sbverify --cert /path/to/cert.pem /boot/efi/EFI/BOOT/bootx64.efi
```

Purpose and options. `mokutil --sb-state` reports enforcement and needs no root. `sbverify --cert` checks a signature; the certificate must be the one used for signing. Expected output is an enabled or disabled state and a verification result. A common error is using the wrong certificate. See [[Linux-Secure-Boot]].

### 4.2 Windows state

```powershell
# Confirm Secure Boot
Confirm-SecureBootUEFI

# Read setup mode and key databases
Get-SecureBootUEFI -Name SetupMode
Get-SecureBootUEFI -Name db | Format-List
Get-SecureBootUEFI -Name dbx | Format-List
```

Purpose and options. `Confirm-SecureBootUEFI` returns a Boolean. `Get-SecureBootUEFI` reads variables by name. Reading needs no elevation. Expected output includes a Boolean and byte arrays. `SetupMode` should be 0. A common error is an object-not-found message on legacy systems. See [[Windows-Secure-Boot]].

### 4.3 Firmware setup review

Enter firmware setup during POST and confirm Secure Boot is enabled, the boot mode is UEFI, and a setup password exists. This is a visual check that varies by vendor. Record what you observe rather than assuming defaults.

> [!note]+ Safety
>
> Do not change keys or disable Secure Boot on a host. Use a virtual machine with a snapshot for experiments.

## 5. Advanced topics: Trust customization

Organisations may replace the vendor keys with their own, a process called key provisioning. This gives full control over what boots but requires careful key storage and recovery planning. A mistake can make the machine unbootable. Hardware vendors often provide a provisioning tool and a recovery path. Test the process on a pilot device before a fleet rollout. See [[UEFI-Secure-Boot-Keys]].

Linux machine owner keys let users trust custom kernels or modules without disabling Secure Boot. A machine owner key is enrolled through shim and requires physical presence or a user confirmation at the console. This is convenient but changes the trust set, so it should be documented and monitored. See [[Linux-Secure-Boot]].

Research topics include measured boot attestation, hardware-rooted key storage, and formal analysis of the Secure Boot chain. Each aims to reduce the chance that trust is silently changed.

### 5.1 Operational checklist

A Secure Boot operational checklist includes the following. Confirm user mode. Confirm Secure Boot enabled. Verify the boot entry points to a signed loader. Verify the kernel is signed. Confirm revocation lists are current. Record key variables in a baseline. Monitor for changes. Review firmware updates, since some reset keys. Include a test that tries to boot a known unsigned EFI application in a lab and confirms it is rejected. This positive control proves that enforcement is real rather than reported. Repeat the test after major updates. Record the key variables and compare them during incident response. See [[Secure-Boot-Troubleshooting]].

## Case study: Secure Boot passing while trust was weakened

### Background

A fleet of laptops was audited and every device reported Secure Boot enabled. The security team considered the boot chain protected. During a later incident, a malicious loader was found on several devices even though verification had not produced errors.

### What went wrong

Investigation showed that the devices had been left in setup mode after a firmware update. The `SecureBoot` variable was set to 1, but no Platform Key was enrolled, so no verification occurred. An attacker with administrative access had enrolled their own key and added a loader. Because the audit only checked the enabled flag, it missed the misconfiguration. The same weakness existed on devices that had received the same update.

### Response and lesson

The team enrolled vendor keys, returned all devices to user mode, and corrected the audit to check `SetupMode`, `PK`, `db`, and `dbx` in addition to the enabled flag. They added key variables to the build baseline and reviewed the firmware update process that reset the state. The incident shows that a single Boolean is not a security assessment. Trust must be verified at the level of the keys. They added a quarterly review of key databases and made firmware update validation part of their change process. The corrected audit became a template for other device types in the organisation. See [[UEFI-Variables]] and [[PK-KEK-db-dbx]].

## Related notes

- [[Chain-of-Trust]] — the verification sequence.
- [[UEFI-Secure-Boot-Keys]] — key roles.
- [[PK-KEK-db-dbx]] — key databases.
- [[Signature-Verification]] — how verification works.
- [[Measured-Boot]] — the complementary model.
- [[Secure-Boot-Troubleshooting]] — failures.

## References

- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [Microsoft Learn: Secure Boot](https://learn.microsoft.com/en-us/windows/security/operating-system-security/system-security/secure-the-windows-10-boot-process) — Microsoft. Accessed 2026-11-25.
- [Linux kernel documentation: EFI boot](https://www.kernel.org/doc/html/latest/admin-guide/efi.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [GNU GRUB manual](https://www.gnu.org/software/grub/manual/grub/) — Free Software Foundation. Accessed 2026-11-25.
- [sbverify documentation](https://git.kernel.org/pub/scm/linux/kernel/git/jejb/sbsigntools.git) — Linux Kernel Organization. Accessed 2026-11-25.
- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
