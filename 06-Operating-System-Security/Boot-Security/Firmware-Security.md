---
title: Firmware Security
aliases:
  - BIOS Security
  - UEFI Firmware Security
tags:
  - operating-system-security
  - boot-security
  - firmware
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Firmware Security

Firmware security is the set of controls that protect the code running before the operating system. It covers firmware updates, write protection, configuration locks, and verification of the first boot components.

> [!info]+ Key idea
>
> Firmware runs before every operating system defense. If firmware is compromised, no later control can be trusted, so firmware security is the foundation of the boot chain.

## 1. Fundamentals: Why firmware needs protection

Firmware is software stored in flash memory on the motherboard. The CPU executes it immediately after reset. Firmware performs hardware checks, initializes devices, and starts the bootloader. It also holds Secure Boot keys and boot variables. Because all of this happens before the operating system loads, firmware has more privilege than any later component. See [[CPU-Reset-State]], [[POST]], and [[UEFI]].

Firmware security addresses three properties. Integrity means firmware has not been modified without authorisation. Authenticity means an update comes from the vendor. Configuration integrity means boot settings have not been changed by an attacker. These properties are achieved through signed updates, write protection, hardware roots of trust, and measured boot.

> [!note]+ Terminology
>
> "Flash memory" is non-volatile memory that can be rewritten electrically. "Boot block" is a small protected region that runs first. "Firmware capsule" is a package containing a firmware update. "Write protection" prevents modification of a memory region.

### 1.1 Threat model

Firmware attacks require one of three capabilities. An attacker may have administrative privileges inside the operating system and use a vendor flashing utility. They may have physical access and a hardware programmer. Or they may exploit a vulnerability in firmware to write to flash. Each path leads to code that runs before the operating system and survives reinstallation. See [[Firmware-Persistence]].

### 1.2 Security properties in order

A secure firmware implementation should provide the following properties.

- The boot block cannot be overwritten by ordinary software.
- Updates are signed and verified before being written.
- Configuration changes require authorisation.
- The first boot code is verified by hardware before execution.
- Each later component is verified before it runs.
- All boot components are measured into a TPM for later verification.

### 1.3 Historical background

Early firmware had no update mechanism and no protection. Updates, when they existed, were performed by utilities that wrote flash directly. Attackers discovered that they could use these utilities to install persistent firmware malware. Vendors responded with signed updates and write protection. Hardware vendors then added roots of trust that verify firmware before the main CPU runs it. This evolution parallels the broader move from unauthenticated boot to verified boot.

### 1.4 Where firmware security fits

Firmware security is one layer in a chain. Hardware root of trust protects firmware. Firmware verifies the bootloader through Secure Boot. The bootloader verifies the kernel. The kernel enforces access control. The TPM records measurements across these steps. A weakness early in the chain undermines everything after it, which is why the order matters. Reading this note together with [[Chain-of-Trust]] and [[Root-of-Trust]] makes the full model clear.

### 1.5 Firmware and the operating system boundary

Firmware and the operating system share responsibility for boot security but in different ways. Firmware controls the first instructions, boot variables, and the initial verification. The operating system controls file permissions on boot partitions, key enrollment within policy, and monitoring of boot state. Neither layer alone is sufficient. A secure firmware with a writable unmonitored boot partition is still vulnerable. A hardened operating system on firmware that can be reflashed without verification is also vulnerable. See [[Boot-Hardening]].

## 2. Technical internals: Firmware protection mechanisms

The flowchart below shows a verified firmware boot with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Power applied"] --> B["Hardware root of trust starts"]
    B --> C["Verify boot block signature"]
    C --> D{"Signature valid"}
    D -->|No| E["Halt or recover from backup"]
    D -->|Yes| F["Release main CPU from reset"]
    F --> G["Firmware runs POST"]
    G --> H["Measure firmware components into TPM"]
    H --> I["Verify bootloader signature"]
    I --> J{"Bootloader valid"}
    J -->|No| K["Boot failure"]
    J -->|Yes| L["Start bootloader"]
```

A hardware root of trust runs before the main CPU. It verifies the boot block signature. If valid, it releases the CPU from reset. Firmware then runs POST, measures components into the TPM, and verifies the bootloader. A failure at any verification step halts the boot.

### 2.1 Signed firmware updates

A firmware update is delivered as a capsule containing the new image and a signature. Firmware verifies the signature with a public key fused into the hardware or stored in a protected region. If verification fails, the update is rejected. This prevents an attacker from flashing a malicious image through the normal update path. Some systems also prevent downgrades by storing a monotonic counter in flash, so an older vulnerable image cannot be reinstalled.

### 2.2 Boot block write protection

The boot block is the first code the CPU executes. Many chipsets allow a region of flash to be write-protected so that only hardware-level operations or authorised updates can change it. Protection is configured through chipset registers and can be enforced by hardware signals. On some systems a physical jumper controls it. A write-protected boot block limits the damage from an attacker who has operating system privileges.

### 2.3 Hardware roots of trust

Intel Boot Guard and AMD Platform Secure Processor verify the initial firmware before the main CPU executes it. The verification engine is separate from the CPU and has its own immutable code and keys. A mismatch prevents the platform from starting or enters a recovery mode. ARM TrustZone provides a similar isolated secure world. These mechanisms address the gap where no software defense exists. See [[Root-of-Trust]].

### 2.4 Firmware configuration locks

Firmware setup settings such as boot order and Secure Boot state are stored in NVRAM. A setup password can restrict changes through the firmware interface. Some systems allow boot order to be locked so that only authenticated operating systems can change it. Physical access can sometimes bypass these controls, so they are a barrier rather than a guarantee. See [[UEFI-Variables]].

### 2.5 Measured firmware

Measured boot records firmware components and configuration in Platform Configuration Registers. The records cannot be forged by software. A verifier can compare them with expected values. This detects a firmware change even when the attacker bypassed signature checks. See [[Measured-Boot]] and [[TPM-Measurements]].

### 2.6 Verified boot versus authenticated boot

Two models appear in firmware. Verified boot blocks code that fails a signature check. Authenticated boot allows code to run but records what ran. Secure Boot is verified boot. Measured boot is authenticated boot. Using both gives defence in depth: Secure Boot blocks most changes, and measured boot detects changes that slip through. An organisation should not treat either as a complete answer by itself. See [[Secure-Boot-Architecture]].

### 2.7 Recovery and fallback

Firmware must recover when verification fails. A common approach is to boot a backup image stored in a separate flash region. Another is to require a physically present administrator to approve recovery. Recovery mechanisms must themselves be protected; an attacker who can trigger recovery and supply an unverified image defeats the design. Test recovery on a lab machine before relying on it. See [[Secure-Boot-Troubleshooting]].

## 3. Security analysis: Firmware threats

The main threats to firmware are listed below.

- Firmware implant. Malicious code in flash runs before every operating system defense and survives disk replacement.
- Unsigned update abuse. A vendor utility that accepts unsigned images lets an attacker flash arbitrary code.
- Configuration tampering. Changing boot order or disabling Secure Boot weakens later verification.
- Downgrade attack. Installing an older signed but vulnerable firmware version.
- Supply chain compromise. A device arrives with modified firmware from the factory or during shipping.
- Management controller attack. A separate management processor with network access runs its own firmware outside operating system control.

> [!warning]+ Firmware compromise is hard to detect from inside the OS
>
> An attacker in firmware can hide from security agents that run after it. Detection relies on hardware measurement, TPM attestation, and comparison with trusted firmware images. Endpoint tools should report the measured firmware values so a central service can compare them across a fleet. A machine whose firmware measurement differs from its peers is a candidate for investigation even when no local alert appears.

Root cause: firmware is powerful, persistent, and often lacks strong verification. Detection includes firmware integrity scanning, TPM attestation, and monitoring for unexpected firmware versions. Mitigation includes applying signed updates, enabling hardware root of trust, write-protecting flash, setting setup passwords, and using measured boot. See [[Firmware-Integrity-Monitoring]].

### 3.1 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| Firmware implant | Flash write access | Persistent pre-OS code | Hardware root of trust and measurement |
| Unsigned update | Vendor utility access | Arbitrary firmware | Signature verification |
| Configuration tampering | Physical or setup access | Boot defense weakened | Setup password and attestation |
| Downgrade | Flash write access | Vulnerable firmware restored | Monotonic counters |
| Management controller attack | Network or physical access | Out-of-band control | Firmware updates and network isolation |

### 3.2 Real-world pattern

A typical firmware incident is discovered not by an endpoint agent but by a boot measurement that differs from the baseline. Investigators reflash the firmware with a clean vendor image and find malicious code in the old image. The original entry point was an unpatched firmware vulnerability exploited through a management interface. The lesson is that firmware must be treated as patchable software with its own vulnerability management. The team also discovered that the management controller had an outdated firmware version and an exposed network interface, which was the likely entry point. They isolated the management network and added it to the patch cycle. A firmware incident rarely has a single cause; reviewing the whole platform prevents recurrence. They documented the exact steps used to verify the update signature before flashing, because that verification is what separates a trusted recovery from a second compromise. See [[Firmware-Persistence]].

## 4. Practical implementation: Inspecting firmware security

The commands below are read-only and illustrative.

### 4.1 Report firmware version

```bash
# Show firmware version and vendor from DMI
sudo dmidecode -t 0

# Show firmware-related kernel messages
journalctl -b -k --no-pager | grep -i "firmware\|efi" | head -30
```

Purpose and options. `dmidecode -t 0` reads BIOS information. The journal search finds firmware messages. Root is needed for DMI. Expected output includes vendor, version, and release date. Compare with the vendor's latest version. A common error is permission denied without root.

### 4.2 Check firmware update capability on Linux

```bash
# List available firmware update tools
command -v fwupdmgr || echo "fwupd not installed"

# Show device firmware information if available
fwupdmgr get-devices 2>/dev/null | head -40
```

Purpose and options. `command -v` checks for `fwupdmgr`. `get-devices` lists update-capable devices. No root is needed for listing; applying updates needs root. Expected output is a list of devices with versions. An empty result means the hardware does not expose firmware information through fwupd. See [[Firmware-Integrity-Monitoring]].

### 4.3 Windows firmware status

```powershell
# Report firmware details
Get-ComputerInfo -Property BiosVersion, BiosManufacturer, BiosReleaseDate

# Confirm Secure Boot and TPM state
Confirm-SecureBootUEFI
Get-TPM
```

Purpose and options. `Get-ComputerInfo` reports firmware version. `Confirm-SecureBootUEFI` and `Get-TPM` report boot protections. Reading needs no elevation. Expected output includes firmware details, a Boolean result, and TPM status. These values show whether firmware-level protections are active.

> [!note]+ Safety
>
> Do not flash firmware on a host as part of inspection. Firmware updates are destructive if interrupted. Use a lab machine with recovery options available.

## 5. Advanced topics: Firmware resilience

Modern firmware includes recovery mechanisms. A dual-image design keeps a backup firmware copy. If the primary image fails verification, the system boots the backup. Some firmware supports automatic recovery from a capsule delivered on a USB device. These features improve availability but require careful management so that the backup image is also current and signed.

Management controllers such as Intel Management Engine and baseboard management controllers run separate firmware with their own privilege. They can access the network independently of the operating system. Keeping their firmware updated and restricting network access is part of firmware security. Some systems allow disabling these controllers where the feature is not needed.

Research topics include firmware fuzzing, formal verification of boot blocks, hardware attestation of firmware state, and secure update protocols. Each aims to reduce the trusted code base and make tampering detectable.

### 5.1 Deployment checklist

A practical firmware hardening checklist includes the following steps. Apply current firmware from the vendor. Enable Secure Boot and verify user mode. Enable hardware root of trust where available. Set a firmware setup password. Disable unused boot paths and the Compatibility Support Module. Enable measured boot with a TPM. Record the firmware version and Secure Boot state in the build baseline. Review firmware updates on a regular schedule. Include management controller firmware in the same inventory, since it runs outside the operating system and often has network access. Verify after each update that Secure Boot remains enabled and that boot variables still match the baseline. Firmware updates can reset configuration on some platforms, so the post-update check is not optional. See [[Boot-Hardening]].

## Case study: Firmware update that restored a clean boot chain

### Background

A workstation was suspected of having a firmware implant after repeated reinfections that survived disk replacement. Endpoint tools reported clean operating system images each time.

### Investigation

The team compared the firmware version with the vendor's latest release and found an older version with a known vulnerability. TPM measurements of firmware components did not match a known-good baseline. They concluded that firmware had been modified. They downloaded a signed firmware update from the vendor, verified the package signature, and reflashed the machine in a controlled environment with recovery media available.

### Outcome and lesson

After the reflash, the firmware measurements matched the baseline and the reinfections stopped. The team added firmware version and firmware measurements to their baseline and scheduled regular firmware reviews. The incident showed that persistence below the operating system requires a response below the operating system: reinstalling the disk alone was never going to fix it. See [[Firmware-Persistence]] and [[Firmware-Integrity-Monitoring]].

## Related notes

- [[BIOS]] and [[UEFI]] — firmware implementations.
- [[Root-of-Trust]] — hardware verification of firmware.
- [[Secure-Boot-Architecture]] — verification after firmware.
- [[Firmware-Persistence]] — the attacker's counterpart.
- [[Firmware-Integrity-Monitoring]] — detection.
- [[Boot-Hardening]] — defensive configuration.

## References

- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [NIST SP 800-147B: BIOS Protection Guidelines for Servers](https://doi.org/10.6028/NIST.SP.800-147B) — NIST. Accessed 2026-11-25.
- [Linux kernel documentation: EFI boot](https://www.kernel.org/doc/html/latest/admin-guide/efi.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [fwupd documentation](https://fwupd.org/) — fwupd Project. Accessed 2026-11-25.
- [Microsoft Learn: Secure Boot](https://learn.microsoft.com/en-us/windows/security/operating-system-security/system-security/secure-the-windows-10-boot-process) — Microsoft. Accessed 2026-11-25.
- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
