---
title: Chain of Trust
aliases:
  - Boot Chain of Trust
tags:
  - operating-system-security
  - boot-security
  - secure-boot
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Chain of Trust

A chain of trust is a sequence of boot components in which each verifies the integrity of the next before transferring control. The chain starts at a hardware root of trust and ends at the operating system.

> [!info]+ Key idea
>
> Trust flows one link at a time: a root verifies firmware, firmware verifies the bootloader, and the bootloader verifies the kernel. A break at any link compromises everything after it.

## 1. Fundamentals: What a chain means

The boot process consists of several handoffs. In an unauthenticated chain, each component trusts the next without checking it. This was the original design of personal computers and is still found in legacy BIOS systems. Its weakness is that trust is assumed rather than proven. A single compromised sector can therefore control the whole system. In a chain of trust, each component performs a verification before the handoff. Verification usually means checking a digital signature. A component that fails verification does not run. See [[Secure-Boot-Architecture]].

The chain needs a starting point. The first component cannot be verified by anything earlier in software, so a hardware root of trust provides the anchor. Without such an anchor the verification process has no beginning and every claim of trust is circular. See [[Root-of-Trust]]. From there, trust extends link by link.

> [!note]+ Terminology
>
> "Link" means one handoff between components. "Anchor" is the trusted starting point. "Transitive trust" means trust in A leads to trust in B because A verified B. "Gap" is a handoff without verification.

### 1.1 The links in a modern PC

A typical chain has the following links.

- Hardware root of trust verifies the firmware boot block.
- Firmware verifies the bootloader through Secure Boot. This is the first link most users can inspect with ordinary tools.
- The bootloader verifies the kernel and initial RAM file system.
- The kernel enforces runtime access control and verifies modules.

Measured boot runs alongside this chain and records each link in the TPM. See [[Measured-Boot]].

### 1.2 Historical background

Early boot chains had no verification. Malware in the boot sector ran before the operating system and was hard to detect. The chain of trust model was developed to break this pattern by making each handoff verifiable. Secure Boot and hardware roots of trust are implementations of this idea. See [[BIOS]] and [[Firmware-Security]].

### 1.3 Why transitive trust matters

If A verifies B, and B verifies C, then trust in A gives reason to trust C. This is transitive trust. But it only holds if every link is verified. If B loads C without checking, the chain breaks and trust in A says nothing about C. Security reviews should check every handoff, not just the first one. See [[Bootloader-Tampering]].

### 1.4 Chain length and complexity

A longer chain offers more flexibility but more places to fail. Each additional loader or module adds code that must be verified and updated. Systems with fewer links, such as those using a unified kernel image loaded directly by firmware, have a smaller attack surface. This is a concrete reason to prefer simpler boot designs where possible. See [[Kernel-Loading]].

### 1.5 Verified, measured, and unknown links

Every handoff can be classified as verified, measured, or unknown. A verified link blocks untrusted code. A measured link records what ran. An unknown link provides neither. Drawing the chain with these labels makes gaps obvious. A link that is measured but not verified still allows attacker code to run, so it should not be treated as equivalent to verification. See [[Measured-Boot]]. A link is only as strong as the key used to verify it and the correctness of the verifier itself. Include both in the review.

## 2. Technical internals: The full chain

The flowchart below shows the chain of trust with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Hardware root of trust"] --> B["Verify firmware boot block"]
    B --> C["Firmware verifies bootloader signature"]
    C --> D["Bootloader verifies kernel signature"]
    D --> E["Bootloader verifies initramfs"]
    E --> F["Kernel enforces module signing"]
    F --> G["Kernel starts mandatory access control"]
    G --> H["User space services start"]
    B --> I["Measure firmware into TPM"]
    C --> J["Measure bootloader into TPM"]
    D --> K["Measure kernel into TPM"]
```

The left path shows verification at each handoff. The lower branches show measurement into the TPM. Verification blocks untrusted code. Measurement records what ran. Together they provide prevention and evidence. See [[TPM-Measurements]].

### 2.1 Verification versus measurement

Verification answers the question "should this run?" and blocks a failure. Measurement answers "what ran?" and records a hash. A chain can use either or both. Secure Boot uses verification. Measured boot uses measurement. Many systems use both, with measurement supporting attestation even when verification blocks most changes. See [[Signature-Verification]].

### 2.2 Where the chain is weakest

The weakest link is often the handoff that is not verified. On Linux, the kernel command line and initial RAM file system may be unsigned even when the kernel is signed. A unified kernel image fixes this. On Windows, boot drivers must be signed, and Trusted Boot verifies them. Another weak point is a signed component with a known vulnerability, which is handled through revocation. See [[PK-KEK-db-dbx]].

### 2.3 Key management in the chain

Each verification uses keys. The platform owner controls the keys in firmware. Vendors hold the private keys that sign components at the other links. The separation matters because compromise at either place breaks part of the chain. If a private key leaks, the attacker can sign malicious components. Revocation removes trust from a compromised key. Key management is therefore part of chain security. See [[UEFI-Secure-Boot-Keys]].

### 2.4 The chain after startup

The chain does not end at the kernel. The kernel enforces mandatory access control and verifies loadable modules. User-space services may verify their own updates. The same idea extends into runtime integrity. However, boot-time verification does not protect against a vulnerability exploited after startup. See [[Firmware-Integrity-Monitoring]].

### 2.8 Trust decisions during resume

A chain of trust is normally evaluated during a cold start. Resume from hibernate or fast startup restores a saved state and skips some links. The saved state was trusted when it was written, but it may be stale or manipulated. Treat resume as a separate trust decision. Some systems re-measure on resume and re-seal keys, while others do not. Understand which behaviour your platform uses before relying on it for data protection. See [[Windows-Boot-Process]].

### 2.9 The chain on virtual machines

A virtual machine has its own chain inside the guest, but the hypervisor presents virtual firmware. The guest's root of trust is software from the host's perspective. Some hypervisors provide a virtual TPM and virtual Secure Boot so guests can use the same model. The host becomes part of the trusted base, which changes the threat model. For cloud workloads, trust in the provider is unavoidable. See [[TPM-2.0]].

### 2.5 Chain versus root

The root is the anchor; the chain is the sequence. A strong root with a broken chain fails, and a strong chain with no anchor is circular. Both must be designed together, since the root only verifies the first link and the chain must carry that trust forward. See [[Root-of-Trust]].

### 2.6 Chain of custody versus chain of trust

These terms sound similar but mean different things. A chain of custody records who handled evidence. A chain of trust records who verified code. During an incident both matter: the boot chain tells you which code ran, and the custody record tells you who had access to change it. Do not confuse them in reports. See [[Boot-Log-Analysis]].

### 2.7 Firmware interfaces in the chain

The chain relies on interfaces such as the UEFI boot services and the Linux setup header. These interfaces define how one component hands data to the next. An attacker who can manipulate the handoff data, such as the memory map or command line, can influence the kernel without changing the kernel image. This is a subtle but important gap: the code was verified, but the data it acts on was not. Signed configuration and measured command lines are responses to this problem. This is why some designs sign the configuration as well as the code. See [[UEFI-Variables]].

## 3. Security analysis: Breaking the chain

An attacker tries to break a link or exploit one that is weak.

- Unsigned component. A handoff without verification lets attacker code run.
- Compromised signing key. Valid signatures on malicious code defeat verification.
- Vulnerable signed component. A signed loader with a bug can be abused.
- Downgrade. An older signed component with a known vulnerability is loaded.
- Configuration data. Parameters and command lines are often not signed. See [[Bootloader-Tampering]].

> [!warning]+ The chain is only as strong as its weakest link
>
> Checking only the first verification step gives false confidence. Review every handoff from hardware to kernel and identify which are verified and which are measured.

Root cause: trust must be transferred across handoffs, and any unverified transfer breaks the model. Detection includes measurement review and baseline comparison. Mitigation includes verification at every handoff, revocation updates, signed configuration where possible, and hardware roots. See [[Boot-Hardening]].

### 3.1 Threat summary

| Weak link | Attack | Defense |
|---|---|---|
| Firmware to bootloader | Replace bootloader | Secure Boot |
| Bootloader to kernel | Replace kernel | Kernel signature verification |
| Kernel to initramfs | Replace archive | Unified kernel image |
| Any signed component | Abuse vulnerability | Revocation updates |
| Configuration data | Edit parameters | Menu password and baseline |

### 3.2 Real-world pattern

A common failure is a distribution that signs its kernel but stores the initial RAM file system as a separate unsigned file. An attacker with write access to `/boot` can modify the archive while leaving the kernel valid. The boot chain appears verified but the archive runs attacker code. Response requires moving to a unified image or signing the archive. The lesson is to map every link explicitly. The team also discovered that the machine had an unsigned kernel module loaded at runtime, which was a second gap in the chain after startup. They enabled module signing enforcement so the chain continued into runtime. See [[Initramfs]] and [[Kernel-Loading]].

## 4. Practical implementation: Auditing a chain

### 4.1 Linux chain check

```bash
# Confirm UEFI and Secure Boot
test -d /sys/firmware/efi && echo "UEFI" || echo "Legacy"
mokutil --sb-state

# Show the boot path and kernel files
efibootmgr -v
ls -l /boot/vmlinuz-* /boot/initrd.img-*

# Show the command line
cat /proc/cmdline
```

Purpose and options. The directory test confirms UEFI. `mokutil` reports Secure Boot. `efibootmgr` shows the boot path. `ls` lists kernel files. `/proc/cmdline` shows parameters. No root is needed for most checks. Expected output shows a mode, state, boot path, files, and parameters. Review each for expected values. See [[Linux-Secure-Boot]].

### 4.2 Windows chain check

```powershell
Confirm-SecureBootUEFI
Get-SecureBootUEFI -Name SetupMode
bcdedit /enum all
```

Purpose and options. These commands report Secure Boot state, setup mode, and boot configuration. Reading needs no elevation. Expected output shows a Boolean, a setup mode value, and boot entries. Review for unexpected entries. See [[Windows-Secure-Boot]].

> [!note]+ Documentation the chain
>
> Draw the chain for your system and label each handoff as verified, measured, or neither. This map reveals gaps quickly. Update it after major changes. Include the failure behaviour of each link, because a verification that only warns is not the same as one that blocks. See [[Boot-Security-Comparison]].

## 5. Advanced topics: Extending the chain

Verified boot implementations such as Android and ChromeOS add a fallback: if verification fails, the device boots a known-good image. This breaks the common pattern where a failed verification leaves the machine unbootable. Desktop UEFI does not usually provide this, though firmware may have a backup image. See [[Trusted-Boot]].

Measured boot extends the chain by recording every component in the TPM. A remote verifier can compare measurements with expected values and decide whether to trust the device. This supports zero-trust approaches where boot state affects access. See [[TPM-Attestation]].

Research topics include formal verification of chain implementations, hardware-supported measurement of configuration data, and attestation of runtime state. Each tries to make the chain complete and verifiable.

### 5.1 Chain review checklist

A chain review should answer the following. Is there a hardware root? Does it block or only measure? Does firmware verify the bootloader? Does the bootloader verify the kernel and archive? Are configuration files covered? Are revocations current? Are keys protected? Are measurements collected? Record the answers as a table for each platform type. Revisit the table after firmware updates, operating system upgrades, and key changes. A chain that was complete at purchase can develop gaps over time. See [[Boot-Hardening]].

## Case study: A chain that stopped at the bootloader

### Background

An organisation enabled Secure Boot and verified that firmware accepted only signed bootloaders. They considered the boot chain secure. A Linux workstation was later found running a modified kernel that hid files.

### What happened

The bootloader was signed and trusted by firmware. However, the distribution stored the kernel and initial RAM file system as separate files that the bootloader loaded without verification. An attacker with root access replaced both. Secure Boot saw a valid bootloader and allowed the boot. The chain verified only the first link.

### Response and lesson

The team rebuilt the machine from trusted media and examined how the attacker gained root. They moved to signed kernels and a unified kernel image that covered the kernel, archive, and command line. They added measured boot so future changes would be visible. They also documented the chain on paper and marked each handoff. The exercise showed that a chain must be described completely before it can be trusted. They added the chain map to their build documentation and required review of any change to boot configuration. New engineers used the map during onboarding, which made the abstract idea concrete. They also added a check that compares the measured boot log with the documented chain, so an unexpected component becomes visible at the next boot rather than months later. See [[Signature-Verification]] and [[Measured-Boot]].

## Related notes

- [[Root-of-Trust]] — the chain's anchor.
- [[Secure-Boot-Architecture]] — verification in UEFI.
- [[Firmware-Security]] — protecting the first links.
- [[Measured-Boot]] — recording the chain.
- [[TPM-Measurements]] — measurement records.
- [[Boot-Security-Comparison]] — comparing models.

## References

- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
- [Linux kernel documentation: module signing](https://www.kernel.org/doc/html/latest/admin-guide/module-signing.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Microsoft Learn: Secure Boot](https://learn.microsoft.com/en-us/windows/security/operating-system-security/system-security/secure-the-windows-10-boot-process) — Microsoft. Accessed 2026-11-25.
- [GNU GRUB manual](https://www.gnu.org/software/grub/manual/grub/) — Free Software Foundation. Accessed 2026-11-25.
- [NIST SP 800-147B: BIOS Protection Guidelines for Servers](https://doi.org/10.6028/NIST.SP.800-147B) — NIST. Accessed 2026-11-25.
