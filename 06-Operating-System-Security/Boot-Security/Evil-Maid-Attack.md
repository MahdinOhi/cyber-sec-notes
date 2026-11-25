---
title: Evil Maid Attack
aliases:
  - Evil Maid Scenario
tags:
  - operating-system-security
  - boot-security
  - threat-model
  - detection
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Evil Maid Attack

An evil maid attack is a scenario where an attacker with brief physical access to a device modifies it while the owner is absent. This note covers the topic defensively, focusing on threat modelling, detection, and mitigation.

> [!info]+ Key idea
>
> Brief physical access is enough to modify boot code or hardware. Defenses include full disk encryption, Secure Boot, TPM-backed key sealing, tamper evidence, and never leaving devices unattended.

## 1. Fundamentals: The threat model

The scenario gets its name from a hotel maid who has brief access to a room. In security terms, it means any attacker who can get alone with a device for a short time. That access is enough to boot from external media, modify boot files, attach hardware, or install a keylogger. Minutes can be sufficient, especially when the attacker has prepared tools in advance and knows the device model. See [[Bootkits]] and [[Firmware-Persistence]].

The attacker may not need to keep the device. Returning it unchanged avoids suspicion and lets the owner continue using it. The attacker relies on the owner trusting a familiar device, which is why procedural checks matter. The modification may remain dormant until a useful moment, such as the next passphrase entry. They can modify it and return it so the owner continues using it unaware. The modification captures credentials or data later. The owner may not notice until those credentials are used elsewhere. That delay makes attribution difficult and allows the attacker to leave the area. This is different from theft, where the device is taken. The attacker wants continued access through the owner. See [[BitLocker-Integration]].

> [!note]+ Terminology
>
> "Physical access" means the attacker can touch the device. "Tamper evidence" is a sign that someone opened or changed hardware. "Pre-boot authentication" means entering a secret before the operating system starts. "Cold boot" refers to starting a powered-off machine.

### 1.1 What the attacker can do

With brief access, an attacker can replace the bootloader, modify the kernel or initial RAM file system, attach a hardware keylogger, boot from a USB device, change firmware settings, or steal the device entirely. Boot order changes are detectable with a baseline captured before travel. Each requires different defenses, so a single control cannot address the whole scenario. A layered approach is necessary. See [[Bootloader-Tampering]].

### 1.2 Historical background

The term became popular in discussions about full disk encryption. It demonstrated that encryption alone does not protect a device that can be modified while unattended. The passphrase is entered into a boot environment the attacker may control. The scenario shaped the design of TPM-backed key sealing and Secure Boot. See [[Measured-Boot]].

### 1.3 Defensive scope

This note describes the threat conceptually so defenders can design controls. It does not provide instructions for carrying out such an attack. All examples are defensive and assume authorised testing. The goal is to help a reader recognise the risk and build layered protection that does not rely on any single control. See [[Boot-Hardening]].

## 2. Technical internals: Attack paths and defenses

The flowchart below shows the scenario with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Owner leaves device unattended"] --> B["Attacker gains brief physical access"]
    B --> C["Modify boot component or attach hardware"]
    C --> D["Device returned to owner"]
    D --> E["Owner boots device normally"]
    E --> F["Modified component runs first"]
    F --> G["Credentials or keys captured"]
    G --> H["Attacker recovers data later"]
    I["Secure Boot and TPM sealing"] --> J["Modified component rejected or key withheld"]
    J --> E
```

Brief access lets an attacker modify the boot path. When the owner boots, the modified component runs first. Secure Boot and TPM sealing can reject the change or withhold the key. See [[Secure-Boot-Architecture]].

### 2.1 Bootloader modification

An attacker can replace a bootloader with one that captures the disk encryption passphrase. Secure Boot blocks unsigned replacements. A signed vulnerable loader can still be abused until revoked. Keeping revocations current is therefore part of travel readiness. See [[Bootloader-Tampering]].

### 2.2 Initial RAM disk modification

The initial RAM file system handles encryption passphrases on Linux. A modified version can record the passphrase. A unified kernel image covers the archive with a signature, and TPM sealing withholds the key if the archive changes. Together they address both modification and passphrase capture. See [[Initramfs]].

### 2.3 Hardware keyloggers

A physical keylogger can capture keystrokes before software sees them. This defeats software-based passphrase protection. Pre-boot authentication with a TPM and PIN reduces risk, but a hardware keylogger still captures the PIN. Physical inspection is the main defense. Users should check for unexpected devices before entering secrets, especially after a device has been out of sight. See [[Boot-Hardening]].

### 2.4 Cold boot and memory attacks

An attacker may attempt to recover keys from memory shortly after shutdown. Full disk encryption combined with a locked system reduces exposure. Shutting down fully is safer than leaving a device in sleep mode. Fast Startup and hibernate can preserve memory contents, so treat those states carefully. A device that resumes may not re-run boot verification. See [[BitLocker-Integration]].

### 2.5 Firmware modification

An attacker with enough time can reflash firmware. Hardware roots of trust and signed updates make this difficult. Firmware measurements can reveal a change after the fact. A verifier must compare them with a baseline collected before travel, since a value alone has no meaning. See [[Firmware-Persistence]].

## 3. Security analysis: Defensive model

Defenses address three goals.

- Make modification hard through Secure Boot, signed updates, and write protection. These raise the time and skill needed for an attack.
- Make modification detectable through tamper evidence, measurements, and baselines.
- Limit the value of modification through encryption keys sealed to measurements and strong passphrases. Even if code runs, it may not obtain the key. See [[Boot-Hardening]].

> [!warning]+ Encryption alone is not enough
>
> A modified bootloader can capture the passphrase when the user types it. Combine encryption with Secure Boot and measured boot.

### 3.1 Threat summary

| Attack path | Defense | Residual risk |
|---|---|---|
| Bootloader replacement | Secure Boot and hashing | Signed vulnerable loaders |
| Initramfs modification | Unified image and sealing | Weak PCR policy |
| Hardware keylogger | Physical inspection | Determined attacker |
| Firmware reflash | Hardware root of trust | Vendor key compromise |
| Theft | Encryption with PIN | Recovery key exposure |

### 3.2 Real-world pattern

A laptop is left unattended in a hotel room. It is returned apparently untouched. Weeks later, credentials are used from another location. Investigation finds a modified boot component that captured the passphrase. See [[Bootkits]].

## 4. Practical implementation: Reducing exposure

### 4.1 Linux checks

```bash
# Check Secure Boot state
mokutil --sb-state

# Hash boot files for comparison
sha256sum /boot/vmlinuz-* /boot/initrd.img-*

# List UEFI boot entries
efibootmgr -v
```

Purpose and options. `mokutil --sb-state` reports enforcement. `sha256sum` produces hashes. `efibootmgr -v` lists entries. No root is needed for most checks. Expected output includes a state, hashes, and boot paths. Compare after travel with the baseline collected before departure. See [[Linux-Secure-Boot]].

### 4.2 Windows checks

```powershell
# Confirm Secure Boot and TPM
Confirm-SecureBootUEFI
Get-TPM

# Check BitLocker protection
manage-bde -status

# List boot entries
bcdedit /enum all
```

Purpose and options. These commands report boot and encryption state. Reading needs no elevation. Expected output includes a Boolean, TPM status, protection status, and boot entries. Review after travel against the pre-travel record. A changed boot entry or disabled protection is a review trigger. See [[Windows-Secure-Boot]].

### 4.3 Physical inspection

Inspect the device for signs of opening: disturbed screws, seals, or unusual cables. Check that peripherals are expected and that no unfamiliar cables or devices are attached. Do this before entering credentials after the device has been unattended. Compare boot files, boot entries, and measurements with the pre-travel baseline. See [[Firmware-Integrity-Monitoring]].

> [!note]+ Authorised use only
>
> Test these scenarios only in a lab or an authorised engagement. Do not leave modified devices for others to find.

## 5. Advanced topics: Travel and high-risk use

Travellers with sensitive data should carry a spare device, keep it with them, and use pre-boot authentication. A tamper-evident bag or seal can indicate whether a device was opened. Check it before using the device, not after. A broken seal should trigger a full rebuild rather than a visual check alone, because it indicates the device was opened. Store critical data separately and avoid entering credentials on a device that may have been modified. Use a trusted device for sensitive actions after travel. This reduces the value of a successful tampering attempt and limits exposure of credentials. See [[Boot-Hardening]].

Enterprises can issue travel devices with a known-good image and reissue them after travel. Boot measurements and logs can be reviewed on return. A device that reports an unexpected measurement is rebuilt from trusted media. Users are told that a recovery prompt after travel is a reason to contact support rather than a quick unlock. See [[TPM-Attestation]].

Research topics include tamper-detection hardware, secure enclaves for pre-boot input, and attestation-gated key release. See [[Root-of-Trust]].

### 5.1 Review checklist

Use full disk encryption with TPM and PIN where appropriate. Enable Secure Boot. Use signed kernels and unified images. Record boot file hashes before travel. Keep the device with you whenever possible. Inspect hardware after unattended periods. Rebuild devices after suspected tampering rather than trying to clean them in place. See [[Boot-Hardening]].

## More depth: Defensive design against physical access

### 5.2 What physical access defeats

Software controls assume the hardware is trustworthy. Brief physical access breaks that assumption. An attacker can boot alternative media, change boot order, remove disks, or attach devices. No amount of operating system hardening fully compensates, because the attacker operates before that hardening takes effect. Defenses must include hardware trust, encryption, and procedural controls. See [[Root-of-Trust]].

### 5.3 Layering defenses

A strong configuration uses several layers. Full disk encryption protects data at rest. Secure Boot blocks unsigned boot components. TPM sealing releases the key only for expected measurements. A PIN adds a secret the attacker must know. Physical inspection and tamper evidence detect hardware changes. Each layer covers a different part of the problem. If one layer fails, the others can still limit the damage. See [[BitLocker-Integration]].

### 5.4 Pre-boot input risks

Passphrase entry happens before the operating system is running. A modified boot component can capture it. A hardware keylogger can capture the PIN as it is typed, which is why physical inspection still matters. TPM-backed unlocking removes the need to type a long passphrase in some designs, replacing it with a short PIN that still has this risk. Secure Boot reduces the chance that the input path is modified. Users should still treat an unexpected passphrase prompt as suspicious. See [[Initramfs]].

### 5.5 Detection after the fact

After a suspected attack, compare boot components with a baseline collected before travel. Review boot entries, firmware versions, and TPM measurements. Check hardware for signs of opening. Review logs from the first boot after the device was returned. No single check proves safety, but a difference focuses the investigation. A clean result supports confidence but is not absolute proof, because an attacker may leave no artifacts. See [[Firmware-Integrity-Monitoring]].

### 5.6 Response to suspected tampering

Treat the device as untrusted. Do not enter production credentials on it, even for a quick check. Rebuild from trusted media, reflash firmware if needed, and rotate any credentials that may have been exposed during the unattended period. Conduct the rotation from a different device. Preserve evidence before rebuilding if an investigation is planned. Capture boot files, event logs, and measurements first. See [[Bootkits]].

### 5.7 Organisational policy

Organisations can reduce exposure with travel policies. Issue clean devices for travel. Require devices to stay with the user or be stored in a locked, tamper-evident container. Require post-travel boot checks and rebuilding when tampering is suspected. Train users not to ignore unexpected prompts, especially requests for encryption recovery keys after travel. See [[Boot-Hardening]].

### 5.8 Common misconceptions

A common misconception is that a strong passphrase alone protects against this scenario. A modified boot component can capture it because the passphrase is typed into an environment the attacker may control. Another is that Secure Boot prevents all physical attacks. It does not stop hardware keyloggers or firmware attacks without additional controls such as physical inspection and hardware roots of trust. A third is that a device that looks untouched is safe. Appearance is weak evidence because a skilled attacker can leave no visible trace. See [[Boot-Security-Comparison]].

### 5.9 Review checklist

Enable encryption, Secure Boot, and TPM protection. Use a PIN where risk warrants it. Record boot hashes before travel. Enable hardware root of trust.  Rebuild after suspected tampering. Rotate credentials from a trusted device. See [[Boot-Hardening]].

## Case study: Passphrase captured during travel

### Background

An employee travelled with an encrypted laptop. The device was left unattended in a hotel room for a short period. The encryption used a passphrase but Secure Boot had been disabled to allow a third-party driver.

### What happened

Weeks later, credentials from the laptop were used to access company resources. Investigators found that the initial RAM disk had been modified to record the passphrase. Because Secure Boot was off, no verification error appeared and the machine booted normally for weeks. The attacker had returned the device unchanged in appearance, so the user had no reason to suspect it.

### Response and lesson

The organisation rebuilt the laptop from trusted media, signed the required driver, and re-enabled Secure Boot. They added travel guidance requiring devices to remain with the user or be stored securely. They also added post-travel boot checks and required anyone handling a travel device to record its boot state before and after each trip. The incident shows that a temporary verification workaround can enable a physical attack. The driver was eventually signed properly and Secure Boot stayed enabled. The travel policy was updated in the same change. See [[Initramfs]].

Devices that handle sensitive data should be rebuilt from trusted media after any period of unattended access, even when inspection finds nothing unusual.

Physical security and layered technical controls together provide the strongest protection for mobile devices.

## Related notes

- [[Bootkits]] — malware in the boot chain.
- [[Firmware-Persistence]] — deeper persistence.
- [[BitLocker-Integration]] — key protection.
- [[Secure-Boot-Architecture]] — verification.
- [[TPM-Attestation]] — boot state evidence.
- [[Boot-Hardening]] — defenses.

## References

- [MITRE ATT&CK: Physical Access](https://attack.mitre.org/tactics/TA0001/) — MITRE. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5: Physical Access Control](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [Microsoft Learn: BitLocker overview](https://learn.microsoft.com/en-us/windows/security/information-protection/bitlocker/bitlocker-overview) — Microsoft. Accessed 2026-11-25.
- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [Linux kernel documentation: EFI boot](https://www.kernel.org/doc/html/latest/admin-guide/efi.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
