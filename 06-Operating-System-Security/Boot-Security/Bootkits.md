---
title: Bootkits
aliases:
  - Boot Kit Malware
tags:
  - operating-system-security
  - boot-security
  - malware
  - detection
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Bootkits

A bootkit is malware that infects the boot chain so it runs before the operating system and its security controls. This note describes bootkits defensively, focusing on how they work, how to detect them, and how to prevent them.

> [!info]+ Key idea
>
> A bootkit runs before the kernel, so it can hide from security tools that start later. Detection relies on integrity checks, Secure Boot, measured boot, and evidence collected outside the compromised system.

## 1. Fundamentals: What makes a bootkit different

Ordinary malware runs as a program inside the operating system. A bootkit runs earlier. It modifies a boot component such as the Master Boot Record, the bootloader, or the kernel image. When the machine starts, the infected component loads the malware into memory before the kernel establishes protections. The malware can then hide files, disable security agents, and capture credentials. See [[MBR]], [[Bootloaders]], and [[Rootkits-Boot]].

The key property is timing. Because the bootkit runs first, it can subvert any control that starts afterwards. It can also intercept the loading of security agents and alter what they see. This is why a bootkit is harder to detect and remove than ordinary malware. See [[Firmware-Persistence]] for malware that runs even earlier.

> [!note]+ Terminology
>
> A "bootkit" is malware in the boot chain. A "rootkit" is malware that hides its presence using privileged access. A "boot sector" is the first sector of a disk. "Persistence" means surviving reboots and reinstallation.

### 1.1 Historical background

Boot sector viruses appeared in the era of floppy disks. They infected the boot sector so they ran whenever the machine started. Modern bootkits target MBRs, EFI applications, and kernel images. The technique has persisted because the boot chain remains a powerful place to run code before every defense. It also persists because recovery often overlooks boot components outside the operating system partition. See [[BIOS]].

### 1.2 Why this note is defensive

Understanding a bootkit's mechanism helps defenders find and prevent it. This note does not provide instructions for creating or deploying malware. All examples are detection and hardening steps for authorised systems. See [[Boot-Hardening]].

## 2. Technical internals: Where bootkits attach

The flowchart below shows common bootkit locations with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Firmware starts"] --> B{"Boot chain component"}
    B -->|MBR| C["Infected boot sector"]
    B -->|EFI application| D["Replaced bootloader"]
    B -->|Kernel image| E["Modified kernel"]
    B -->|Initramfs| F["Modified early scripts"]
    C --> G["Bootkit runs before OS"]
    D --> G
    E --> G
    F --> G
    G --> H["Security tools start later"]
    H --> I["Bootkit hides artifacts"]
```

A bootkit can attach to the MBR, an EFI application, the kernel image, or the initial RAM file system. In each case it runs before the operating system's security tools. See [[Firmware-Security]].

### 2.1 MBR bootkits

An MBR bootkit replaces the boot code in the first sector of a disk. BIOS executes it without verification. The malware then loads the legitimate operating system but keeps control. The user sees a normal boot, which makes the infection difficult to notice. Only indirect signs such as unexplained network traffic appear later. Detection involves comparing the MBR with a known-good image and checking for raw disk writes. Both require a trusted baseline collected before the incident. See [[MBR]].

### 2.2 EFI bootkits

An EFI bootkit replaces or modifies an EFI application in the EFI System Partition. With Secure Boot disabled or weak keys, firmware executes it. A machine reporting Secure Boot enabled can still be exposed when the platform is in setup mode. Check the setup mode variable as well. A signed but vulnerable loader can also be abused. Detection involves hashing EFI applications and checking boot entries. Firmware variables survive reinstallation, so they are valuable evidence. See [[EFI-System-Partition]].

### 2.3 Kernel and initramfs bootkits

A modified kernel or initial RAM file system runs with the highest privilege. A modified initramfs can capture an encryption passphrase before the real root mounts. This is why unified kernel images and TPM sealing are valuable defenses. Detection involves hashing boot files and verifying signatures. A signature check catches modification only if the attacker cannot sign the changed file. See [[Initramfs]] and [[Kernel-Loading]].

### 2.4 Persistence mechanisms

Bootkits persist because the infected boot component remains on disk. Reinstalling the operating system may leave it if the boot partition is not rebuilt. Firmware bootkits persist even beyond disk replacement, which requires a firmware reflash. Distinguishing the two determines the recovery plan. Recovery requires rebuilding boot components from trusted media and sometimes reflashing firmware. See [[Firmware-Persistence]].

### 2.5 Evasion techniques

A bootkit may hide its files, intercept system calls, or present a clean view of the boot chain to security tools. This is why analysis from inside a running compromised system can be unreliable. Offline inspection from trusted media gives better evidence. See [[Boot-Log-Analysis]].

## 3. Security analysis: Defensive model

The root cause of bootkits is that early code runs before verification. Defenses fall into three groups.

- Prevention. Secure Boot blocks unsigned boot components. Hardware roots of trust protect firmware. Write permissions limit changes to boot files. Together these remove the common paths a bootkit needs.
- Detection. Hashes of boot files, PCR measurements, and boot entries reveal changes. Endpoint tools can alert on raw disk writes. Such writes are rare in normal operation and are a strong signal.
- Recovery. Trusted reinstallation, boot component rebuilding, and firmware reflashing remove the infection. See [[Boot-Hardening]].

> [!warning]+ Do not trust a compromised system to investigate itself
>
> A bootkit can hide files and processes. Collect evidence from trusted media or another machine before rebooting the suspect system. Rebooting can destroy volatile evidence and let the bootkit re-establish itself.

### 3.1 Threat summary

| Location | Prerequisite | Detection | Mitigation |
|---|---|---|---|
| MBR | Raw disk write | MBR hash comparison | Secure Boot and encryption |
| EFI application | Write to ESP | EFI file hashes and boot entries | Secure Boot and permissions |
| Kernel image | Write to /boot | File hashes and signatures | Signed kernels |
| Initramfs | Write to boot files | Archive hashes | Unified image and sealing |

### 3.2 Real-world pattern

A common pattern begins with an attacker gaining administrative access. They modify a boot component for persistence. Reinstalling the operating system appears to fix the problem, but the boot component is untouched and reinfects the new install. Investigators find it by comparing the MBR or EFI files with a trusted baseline. Without such a baseline, the infection can remain hidden for months. See [[Bootloader-Tampering]].

## 4. Practical implementation: Detecting bootkits

### 4.1 Linux boot file baseline

```bash
# Hash kernel and initrd files
sha256sum /boot/vmlinuz-* /boot/initrd.img-*

# List EFI applications
sudo find /boot/efi/EFI -type f -name "*.efi"

# Check the MBR of the first disk
sudo dd if=/dev/sda of=./mbr-check.bin bs=512 count=1 status=none
sha256sum ./mbr-check.bin
```

Purpose and options. `sha256sum` produces fingerprints. `find` lists EFI applications. `dd` reads the first sector without writing. Root is needed for raw disk access. Expected output includes hashes and a file list. Store baselines offline and compare after updates. An unexpected change after an update may mean the update was not the only modification. A common error is choosing the wrong disk; verify with `lsblk`. See [[Firmware-Integrity-Monitoring]].

### 4.2 Check Secure Boot state

```bash
mokutil --sb-state
```

Purpose and options. `mokutil --sb-state` reports enforcement. No root is needed. Expected output is an enabled or disabled state. A disabled state means boot components are not verified. See [[Linux-Secure-Boot]].

### 4.3 Windows boot inspection

```powershell
# Confirm Secure Boot and TPM
Confirm-SecureBootUEFI
Get-TPM

# List boot entries
bcdedit /enum all

# List EFI applications in the ESP
Get-ChildItem -Path 'S:\EFI' -Recurse -Filter *.efi |
    Select-Object FullName, Length, LastWriteTime |
    Format-Table -AutoSize
```

Purpose and options. `Confirm-SecureBootUEFI` reports state. `Get-TPM` reports TPM status. `bcdedit` lists entries. `Get-ChildItem` lists EFI files; identify the ESP drive first. Reading needs no elevation. Expected output shows state, boot entries, and EFI files. Review unexpected entries or recent timestamps. A file with a recent timestamp that does not match an approved update deserves investigation. See [[Windows-Secure-Boot]].

> [!note]+ Authorised use only
>
> Inspect systems you own or are authorised to analyse. Use a lab machine for hands-on experiments. Never test boot modification on a host system. Do not modify boot components on a production host.

## 5. Advanced topics: Bootkit analysis

Analysis of a suspected bootkit starts with a trusted environment. Boot from trusted media, image the disk, and inspect boot components offline. Compare hashes with a known-good build of the same version. Review UEFI variables for unexpected boot entries. Collect TPM measurements if available. A measurement log can identify the component that changed without relying on the compromised system. Document findings before remediation.

Memory analysis can reveal injected code, but a bootkit may interfere with acquisition. Collect memory early using a trusted tool, because rebooting destroys the evidence. Work from a separate boot device. Compare the on-disk boot component with the loaded one. A difference can indicate that the running system was modified after boot. See [[Boot-Log-Analysis]].

Research topics include bootkit detection through hardware telemetry, automated comparison of firmware images, and behaviour-based detection of early boot anomalies. See [[Firmware-Integrity-Monitoring]].

### 5.1 Recovery guidance

Recovery requires rebuilding from trusted media. For an MBR bootkit, rebuild the boot code and partition table from known-good installation media. For an EFI bootkit, rebuild the EFI System Partition and boot entries. For a firmware bootkit, reflash firmware from the vendor using a verified image. A disk-only rebuild cannot remove firmware malware. Rotate credentials because the bootkit may have captured them. Rotation should happen from a trusted device, not from the recovered machine. See [[Boot-Hardening]].

## More depth: Defensive analysis techniques

### 5.2 Building a trusted baseline

A baseline is a set of expected values for boot components. It should include hashes of the MBR, EFI applications, kernel, and initial RAM file system, plus the boot order and Secure Boot state. Build it during provisioning from trusted installation media. Store it outside the machine. Compare after updates and during investigations. A baseline without a clear owner quickly becomes stale. Assign responsibility for updating it after every approved boot change. See [[Firmware-Integrity-Monitoring]].

### 5.3 Offline inspection

Offline inspection means examining the disk from a separate trusted system. Attach the suspect disk as a read-only device, or boot the machine from trusted media. This avoids relying on the possibly compromised operating system. Copy the boot components and hash them. Compare with the baseline. Review file timestamps for recent changes. Timestamps alone are weak evidence because they can be altered, but they focus the investigation. See [[Boot-Log-Analysis]].

### 5.4 Memory considerations

A bootkit may be resident in memory even after its file is restored. Rebooting from trusted media clears memory. Collecting memory before reboot can preserve evidence of injected code. Use a trusted acquisition tool and store the image separately. Analyse the image on another machine. See [[Rootkits-Boot]].

### 5.5 The role of Secure Boot

Secure Boot blocks unsigned boot components. A bootkit that modifies an EFI application without a valid signature will be rejected. This raises the cost of an EFI bootkit substantially. It does not stop a bootkit that exploits a signed vulnerable loader, which is why revocations must be current. A revoked loader stops being accepted at the next boot. See [[UEFI-Secure-Boot-Keys]].

### 5.6 The role of measured boot

Measured boot records boot components in PCRs. A modified component changes the measurement. A verifier that compares values can detect the change even when verification was bypassed. Measurement is especially useful because it is hard for a bootkit to forge. See [[TPM-Measurements]].

### 5.7 Limitations of detection

A bootkit that is never activated on a given boot may leave no runtime evidence. Baseline comparison is the most reliable detection method. A bootkit that restores the original boot component after loading would evade hash comparison, so combine it with behavioural monitoring. No single signal is sufficient. Combine integrity baselines, boot logs, and endpoint telemetry. See [[Firmware-Integrity-Monitoring]].

### 5.8 Common misconceptions

A common misconception is that reinstalling the operating system removes all malware. It does not remove bootkits in the boot chain or firmware. Another is that antivirus inside the operating system will find a bootkit. A bootkit runs before the antivirus and can prevent it from loading correctly. A third is that Secure Boot prevents all boot malware. It prevents unsigned components but not abuse of signed ones. Key management and revocation are part of the defense. See [[Boot-Security-Comparison]].

### 5.9 Review checklist

Confirm Secure Boot is enabled and in user mode. Confirm revocations are current. Record hashes of boot components from a trusted build, not from a machine already in production. Record boot entries and EFI file lists. Compare with baselines after updates. Investigate unexpected raw disk writes. Use trusted media for analysis. See [[Boot-Hardening]].

## Case study: Reinstallation that did not remove a bootkit

### Background

A workstation was repeatedly reinfected after the operating system was reinstalled. Security tools reported a clean system after each reinstall, but malicious network traffic returned within days.

### What happened

Investigators booted from trusted media and compared the MBR with a known-good image for that operating system version. The comparison took minutes and immediately showed the difference. The boot code differed. The attacker had modified the MBR before the first reinstallation, so each new operating system inherited the infected boot component. The malware loaded before the security agent and reintroduced itself. Each reinstallation therefore restored the environment the bootkit expected.

### Response and lesson

The team rebuilt the boot component from trusted installation media, reinstalled the operating system, and rotated credentials. They enabled Secure Boot and added an MBR hash to their build baseline. They also restricted who could write raw disk devices. The incident shows that recovery must include every layer of the boot chain, not only the operating system partition. See [[MBR]] and [[Boot-Hardening]].

A baseline that covers the entire boot chain, not only the operating system partition, is the most useful tool for finding an infection that survives reinstallation.

Verification at boot is the most effective defense because it acts before the malware can load.

## Related notes

- [[Rootkits-Boot]] — concealment techniques.
- [[Firmware-Persistence]] — deeper persistence.
- [[Bootloader-Tampering]] — modification of boot components.
- [[Secure-Boot-Architecture]] — prevention.
- [[Measured-Boot]] — detection evidence.
- [[Boot-Hardening]] — recovery and defenses.

## References

- [MITRE ATT&CK: Boot or Logon Autostart Execution](https://attack.mitre.org/techniques/T1547/) — MITRE. Accessed 2026-11-25.
- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [Microsoft Learn: Secure Boot](https://learn.microsoft.com/en-us/windows/security/operating-system-security/system-security/secure-the-windows-10-boot-process) — Microsoft. Accessed 2026-11-25.
- [Linux kernel documentation: EFI boot](https://www.kernel.org/doc/html/latest/admin-guide/efi.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
- [NIST SP 800-147B: BIOS Protection Guidelines for Servers](https://doi.org/10.6028/NIST.SP.800-147B) — NIST. Accessed 2026-11-25.
