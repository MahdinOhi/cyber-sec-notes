---
title: Initramfs
aliases:
  - Initial RAM File System
  - initrd
tags:
  - operating-system-security
  - boot-security
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Initramfs

The initial RAM file system is a temporary root file system loaded into memory during boot. It contains the drivers and scripts the kernel needs before it can mount the real root file system.

> [!info]+ Key idea
>
> The initial RAM file system runs early with full privileges and often handles encryption passphrases. It is a sensitive boot component: modifying it can capture secrets before the operating system is fully up.

## 1. Fundamentals: Why a temporary root is needed

When the kernel starts, it may not have drivers for the disk that holds the root file system. Storage drivers can be compiled into the kernel or supplied as modules. Many distributions keep them as modules to keep the kernel small. The initial RAM file system provides those modules in a small root file system held in memory. The kernel unpacks it, loads the needed drivers, finds the real root device, and switches to it. See [[Kernel-Loading]].

The term "initramfs" refers to a cpio archive unpacked into a temporary file system in RAM. Older systems used "initrd", a disk image mounted as a block device. Modern Linux uses initramfs. The init process inside the archive runs with root privileges and prepares the real root. See [[Linux-Boot-Process]].

> [!note]+ Terminology
>
> "cpio" is an archive format used to package the initial RAM file system. "Pivot root" is the operation that switches the root file system from the temporary one to the real one. "Dracut" is a tool that generates initial RAM file systems on many distributions.

### 1.1 What the archive contains

A typical initial RAM file system contains the following items.

- Kernel modules for storage controllers, file systems, and encryption.
- Firmware files needed by some devices.
- Scripts that assemble software RAID, configure logical volumes, and unlock encrypted volumes.
- A minimal init program and a small set of utilities.
- On some systems, a minimal systemd instance.

### 1.2 Generation and storage

Distribution tools generate the archive when a kernel is installed or updated. The file lives in `/boot` and is referenced by the bootloader configuration. A mismatch between the kernel and its initial RAM file system is a common boot failure, because modules inside the archive may not match the running kernel. See [[Bootloaders]].

## 2. Technical internals: Initramfs operation

The flowchart below shows the initial RAM file system flow with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Bootloader loads initramfs archive"] --> B["Kernel unpacks archive into RAM"]
    B --> C["Kernel starts init from archive"]
    C --> D["Init loads storage and filesystem modules"]
    D --> E{"Root device encrypted"}
    E -->|Yes| F["Prompt for passphrase and unlock"]
    E -->|No| G["Mount real root filesystem"]
    F --> G
    G --> H["Pivot root to real filesystem"]
    H --> I["Start real init or systemd"]
    I --> J["Continue normal boot"]
```

The bootloader loads the archive. The kernel unpacks it into RAM and starts its init program. Init loads modules for storage and file systems. If the root device is encrypted, it prompts for a passphrase and unlocks the device. It mounts the real root, pivots to it, and starts the real init.

### 2.1 The init program inside the archive

The init program is usually a shell script. It creates essential device nodes, loads modules, and finds the root device using the command line parameter `root=` or a discovered UUID. It may start a systemd instance that runs early units. When the real root is ready, the script calls `switch_root` to pivot. Errors in this script produce a drop to a rescue shell, which is useful for recovery but also a security concern if reached without authentication. See [[Linux-Boot-Process]].

### 2.2 Encryption and passphrase handling

On systems with an encrypted root, the initial RAM file system contains the tools that prompt for the passphrase and unlock the volume. It may also read a key from a TPM. This makes the archive a sensitive component: a modified version can record the passphrase. Secure Boot protects it when the archive is included in a signed unified kernel image. Otherwise the archive may be unsigned even when the kernel is signed. See [[BitLocker-Integration]] for the Windows analogue and [[Evil-Maid-Attack]].

### 2.3 Dracut and mkinitcpio

Dracut and mkinitcpio are common tools for generating the archive. They read configuration from `/etc/dracut.conf.d` or `/etc/mkinitcpio.conf`, include selected modules and hooks, and write the output to `/boot`. They can include a TPM-based unlock hook or a dropbear SSH server for remote unlocking. Including extra hooks increases the code that runs early and should be done deliberately. See [[Boot-Hardening]].

### 2.4 Measurement and the initial RAM file system

A measured boot system can hash the initial RAM file system into a Platform Configuration Register. If an attacker modifies the archive, the measurement changes and a TPM-sealed key will not unseal. This is a strong defense against passphrase theft through a modified archive. A unified kernel image makes the measurement cover the kernel, archive, and command line together. See [[TPM-Measurements]].

## 3. Security analysis: Initramfs threats

The initial RAM file system is attractive to attackers because it handles secrets early.

- Passphrase capture. A modified init script records the encryption passphrase and stores it where the attacker can retrieve it later.
- Malicious modules. A module inside the archive can run kernel code with full privileges.
- Rescue shell abuse. A modified archive can start a shell that bypasses authentication.
- Missing verification. An unsigned archive can be replaced even when the kernel is signed. See [[Signature-Verification]].
- Downgrade. An older archive with a vulnerable unlock component can be substituted.

> [!warning]+ A signed kernel does not automatically protect the archive
>
> On many systems the kernel and the initial RAM file system are separate files. Verify that both are covered by Secure Boot, or use a unified kernel image that signs them together. Measure the archive into the TPM when using sealed keys.

Root cause: the archive runs before the operating system's access control and handles sensitive input. Detection includes hashing the archive, verifying signatures, and checking measured boot records. Mitigation includes unified kernel images, signed archives, TPM sealing of encryption keys, restricted write access to `/boot`, and careful control of extra hooks. See [[Measured-Boot]].

### 3.1 Attack prerequisites and impact

Modifying the archive requires root or write access to the boot partition, or physical access. The impact is credential theft and persistent privileged code execution. A captured passphrase gives access to data even if the disk is encrypted at rest. Recovery requires regenerating the archive from trusted configuration, reinstalling, and rotating any exposed keys.

### 3.2 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| Passphrase capture | Write access to archive | Encryption key compromise | Unified image and TPM sealing |
| Malicious module | Write access to archive | Kernel code execution | Signature verification |
| Rescue shell abuse | Menu or archive access | Unauthenticated shell | Menu password and hashing |
| Downgrade | Write access plus old file | Vulnerable unlock code | Measurement and revocation |

## 4. Practical implementation: Inspecting the initial RAM file system

The commands below are read-only and illustrative.

### 4.1 Locate and identify the archive

```bash
# List boot files including initramfs images
ls -lh /boot/initrd.img-* /boot/initramfs-*.img 2>/dev/null

# Show which initramfs the current boot entry references
sudo grep -n "initrd\|initramfs" /boot/grub/grub.cfg | head -20
```

Purpose and options. `ls -lh` lists files with human-readable sizes. `grep` finds references in GRUB configuration. Root may be needed to read configuration. Expected output shows one archive per installed kernel and menu lines naming them. A missing archive for the running kernel indicates a broken installation.

### 4.2 Inspect archive contents

```bash
# List the first entries of an initramfs archive
lsinitramfs /boot/initrd.img-$(uname -r) | head -40
```

Purpose and options. `lsinitramfs` lists archive contents without extracting them. `head -40` limits output. No root is needed if the file is readable. Expected output includes directories, modules, and scripts. Review for unexpected scripts or files. On distributions without this tool, use `zcat` piped to `cpio -t` for gzip archives. See [[Firmware-Integrity-Monitoring]].

### 4.3 Baseline the archive with a hash

```bash
# Compute a hash of the archive for later comparison
sha256sum /boot/initrd.img-$(uname -r)
```

Purpose and options. `sha256sum` produces a fingerprint. No root is needed. Expected output is a hash and a file name. Store the hash offline and compare after updates. A change is expected when the archive is regenerated, so record the reason. An unexplained change is a review trigger.

### 4.4 Check Secure Boot coverage

```bash
# Report Secure Boot state
mokutil --sb-state

# Confirm whether a unified kernel image is used
ls -l /boot/efi/EFI/Linux/*.efi 2>/dev/null
```

Purpose and options. `mokutil --sb-state` reports enforcement. `ls` checks for unified images in the ESP. Expected output is a Secure Boot state and a list of unified images if present. If no unified image exists, the kernel and archive are likely signed separately or not signed. See [[Linux-Secure-Boot]].

> [!note]+ Safety
>
> Do not modify or regenerate boot archives on a host. Use a virtual machine with a snapshot. Keep a working kernel available when testing boot changes.

## 5. Advanced topics: Remote unlocking and measured secrets

Some systems decrypt the root volume by contacting a remote service during early boot. The initial RAM file system contains a network client and credentials. This adds a network attack surface before the firewall is active. Use a dedicated network, restrict the service, and authenticate the server. See [[TPM-Attestation]] for an alternative that uses hardware measurement rather than typed secrets.

TPM-based unlocking stores the disk key sealed to boot measurements. The initial RAM file system requests the key from the TPM. If the measured boot state matches policy, the key is released and the disk unlocks without a passphrase. This prevents an attacker who modifies the boot chain from obtaining the key, because the measurements would differ. See [[Platform-Configuration-Registers]].

Research topics include verified initramfs construction, reproducible builds of boot archives, and measurement of early scripts into the TPM. Each reduces the chance that a modified archive goes unnoticed.

### 5.1 Troubleshooting initramfs failures

Symptoms of a broken archive include a kernel panic about an unknown root device or a drop to a rescue shell. Confirm that the archive matches the running kernel version. Check the `root=` parameter in `/proc/cmdline`. Rebuild the archive from trusted configuration in a recovery environment. If encryption is used, confirm the unlock module is present. Record the original error before changing anything. See [[Secure-Boot-Troubleshooting]].

### 5.2 Reproducible builds

A reproducible build produces the same archive bytes from the same inputs every time. This lets a verifier rebuild the archive independently and compare hashes. Without reproducibility, a hash baseline can only show that something changed, not whether the change was expected. Distributions increasingly publish build instructions that support reproducibility. For a security-sensitive component that handles passphrases, this property is valuable. See [[Firmware-Integrity-Monitoring]].

### 5.3 Least privilege in early scripts

Scripts inside the initial RAM file system run as root. Keep them minimal and avoid including network services or shells unless required. Each additional tool increases the code that executes before the operating system's access controls. Include only modules needed for the storage and encryption used on that machine. A smaller archive is faster to verify and easier to review. When remote unlocking is required, isolate it and authenticate the remote service strictly. See [[Boot-Hardening]].

## Case study: Passphrase theft through a modified boot archive

### Background

A Linux laptop with an encrypted root volume was issued to a travelling employee. The employee sometimes left the laptop in a hotel room. The organisation required full disk encryption and believed the data was protected if the device was stolen.

### What went wrong

Investigators later learned that the initial RAM file system had been replaced with a version whose unlock script saved the typed passphrase to a file in the unencrypted EFI System Partition. The attacker then recovered the file at a later time. Because the kernel was signed but the archive was stored as a separate file, Secure Boot did not detect the change. The attacker could decrypt the volume without knowing the user's password and without triggering any operating system alert.

### Detection and response

The modification was found during a scheduled integrity review. A stored hash of the archive no longer matched the file in `/boot`. The team inspected the archive contents with `lsinitramfs` and found an unexpected script. They verified Secure Boot state and discovered that the kernel was signed but the archive was not covered. They rebuilt the archive from trusted configuration in a recovery environment, rotated the encryption key, and reviewed other machines with the same build. Because the passphrase had been captured, they treated the data as exposed.

### Lessons and hardening

The incident shows that a signed kernel does not protect a separate unsigned archive. The organisation moved to a unified kernel image that signs the kernel, archive, and command line together. It sealed the disk key to TPM measurements so a modified archive would prevent key release. It added archive hashes to the build baseline and restricted write access to `/boot`. It also briefed users on physical security. These changes addressed both the technical gap and the behaviour that enabled the attack. The team also added a check that verifies the archive hash at the end of each boot, comparing the running system against the build record. Any unexplained difference now triggers an investigation before the device is allowed back on the network. The incident became a standard example in their security training. See [[Measured-Boot]], [[Evil-Maid-Attack]], and [[Signature-Verification]].

Distributions that support measured boot can bind the encryption key to the archive measurement so a modified early script prevents automatic unlock.

Restricting write access to boot files limits the opportunity to modify the archive in the first place.

A simplified archive with fewer hooks is easier to review and presents less code that can run before the operating system.

A measured archive whose hash changes prevents the disk key from being released automatically. Keeping the archive minimal also shortens the time spent unpacking it during boot.

## Related notes

- [[Kernel-Loading]] — the handoff before initramfs.
- [[Linux-Boot-Process]] — the full sequence.
- [[BitLocker-Integration]] — Windows key protection.
- [[TPM-Measurements]] — measuring the archive.
- [[Signature-Verification]] — verifying boot files.
- [[Evil-Maid-Attack]] — a threat to passphrase entry.

## References

- [Dracut documentation](https://github.com/dracutdevs/dracut/wiki) — Dracut Project. Accessed 2026-11-25.
- [mkinitcpio documentation](https://wiki.archlinux.org/title/Mkinitcpio) — Arch Linux Wiki. Accessed 2026-11-25.
- [Linux kernel documentation: initramfs](https://www.kernel.org/doc/html/latest/admin-guide/initramfs.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Linux kernel documentation: kernel parameters](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
