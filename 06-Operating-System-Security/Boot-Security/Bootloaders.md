---
title: Bootloaders
aliases:
  - Boot Loader
tags:
  - operating-system-security
  - boot-security
  - boot-chain
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Bootloaders

A bootloader is the program that loads an operating system kernel into memory and prepares it to run. It runs after firmware and the boot manager, and it is the last component before the kernel takes control.

> [!info]+ Key idea
>
> The bootloader handles the kernel and initial RAM disk. It is a critical trust boundary: a modified bootloader can load a modified kernel and defeat every operating system defense.

## 1. Fundamentals: What a bootloader does

When firmware or a boot manager selects an operating system, it transfers control to a bootloader. The bootloader must find the kernel image on disk, load it into memory, prepare a starting environment, and jump to the kernel's entry point. It may also pass command line parameters and load an initial RAM disk, a temporary file system the kernel uses before mounting the real root file system. See [[Kernel-Loading]] and [[Initramfs]].

Common bootloaders include GRUB 2 and systemd-boot for Linux, the Windows Boot Manager and Windows loader for Windows, and U-Boot for embedded systems. Some function as boot managers as well. On modern UEFI systems, the bootloader is an EFI application stored in the EFI System Partition. On legacy BIOS systems, it lives in the Master Boot Record and subsequent boot sectors. See [[Boot-Managers]], [[EFI-System-Partition]], and [[MBR]].

> [!note]+ Terminology
>
> A "kernel image" is the compressed executable file containing the operating system kernel. The "kernel command line" is a string of parameters passed to the kernel at startup. The "initial RAM disk" is a temporary root file system loaded into memory.

### 1.1 Stages of booting

Bootloading is often split into stages because early code is tiny. Stage 1 fits in a boot sector and loads stage 2. Stage 2 understands file systems and presents a menu. Stage 3 may load the kernel directly. On UEFI, firmware reads an EFI application that can be much larger, so the stage split is simpler. Understanding stages helps when diagnosing a boot failure: each stage has a distinct location and failure mode.

### 1.2 Kernel selection and parameters

A bootloader chooses which kernel to load and with which parameters. Parameters control many behaviors, including the root device, whether security modules are enabled, and the initial RAM disk. An attacker who can edit parameters can disable protections at boot. For example, adding a parameter that starts a single-user shell can give access without authentication. This is why menu passwords and signed kernel verification matter. See [[Boot-Hardening]].

### 1.3 Common bootloaders compared

The table below compares common bootloaders and where they are used.

| Bootloader | Typical use | Notable feature |
|---|---|---|
| GRUB 2 | Linux desktops and servers | Rich menu, modules, file system support |
| systemd-boot | UEFI Linux systems | Simple, supports unified kernel images |
| Windows Boot Manager | Windows systems | Reads BCD, integrates with Trusted Boot |
| U-Boot | Embedded and ARM systems | Many architectures, serial console |
| rEFInd | UEFI boot manager | Automatic boot entry discovery |

Choosing a bootloader affects the attack surface. A simpler loader has less code and fewer features to exploit. A feature-rich loader offers flexibility but needs more configuration care. See [[Boot-Managers]].

### 1.4 Why verification at load time matters

A signed bootloader proves that firmware loaded trusted code. It does not prove that the kernel is trusted. Unless the bootloader verifies the kernel, an attacker with write access to `/boot` can replace the kernel while leaving the bootloader intact. Verification closes this gap. GRUB can check kernel signatures through the shim mechanism, and systemd-boot can load signed unified kernel images. Windows verifies the kernel as part of Trusted Boot. Each approach ensures the chain continues. See [[Signature-Verification]].

## 2. Technical internals: The bootloader flow

The flowchart below shows bootloader operation with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Boot manager transfers control"] --> B["Bootloader reads its configuration"]
    B --> C["Locate kernel image on disk"]
    C --> D["Load kernel into memory"]
    D --> E["Load initial RAM disk into memory"]
    E --> F["Build kernel command line"]
    F --> G{"Signature verification enabled"}
    G -->|Yes| H["Verify kernel signature"]
    G -->|No| I["Skip verification"]
    H --> J{"Signature valid"}
    J -->|No| K["Halt with error"]
    J -->|Yes| L["Jump to kernel entry point"]
    I --> L
    L --> M["Kernel begins initialization"]
```

The bootloader reads configuration, finds the kernel image, and copies it into memory. It loads the initial RAM disk and constructs the command line. If signature verification is enabled, it checks the kernel before transferring control. A failed verification halts startup. A successful verification leads to a jump to the kernel entry point.

### 2.1 GRUB 2 internals

GRUB 2 is modular. A small core image loads modules for file systems, encryption, and signature checking. Its configuration file `grub.cfg` defines menu entries, each with `linux` and `initrd` lines. On UEFI systems GRUB is an EFI application; on BIOS systems it is installed in the MBR and the gap after it. GRUB supports password protection through `grub.password` and can be configured to verify kernel signatures using the shim and machine owner key mechanism. See [[Linux-Secure-Boot]].

### 2.2 systemd-boot

systemd-boot is a simpler UEFI boot manager and bootloader. It reads boot entries from files under the EFI System Partition and can load a unified kernel image. It does not support legacy BIOS and has fewer features than GRUB, which reduces its attack surface. It integrates with Secure Boot and can automatically update entries when a new kernel is installed. Its simplicity makes it a common choice for systems that do not need complex boot menus.

### 2.3 Windows bootloader

On UEFI systems, the Windows Boot Manager loads `winload.efi`, which loads the Windows kernel and hardware abstraction layer. The Boot Configuration Data store describes the options. On legacy BIOS systems, the equivalent is `bootmgr` and `winload.exe`. The Windows loader verifies its own integrity and, when Secure Boot is enabled, firmware verifies the boot manager first. See [[Windows-Boot-Process]].

### 2.4 Handoff state

Before jumping to the kernel, the bootloader must leave the machine in the state the kernel expects. On x86 this includes a specific CPU mode, a valid memory map describing usable RAM, and the address of the command line and initial RAM disk. Errors in this handoff cause boot failures that are difficult to diagnose. The kernel's early output often reveals whether the handoff was correct.

### 2.5 Memory layout and the handoff

Before jumping, the bootloader leaves the kernel image, initial RAM disk, and command line at known memory addresses. On x86-64 Linux, these are often described by a setup header inside the kernel image. The kernel reads this header to learn where things are. If the memory map passed by firmware is wrong, the kernel may use memory that is not usable. The early message "BIOS-provided physical RAM map" shows what the kernel received. Reviewing this output helps diagnose boot failures on unusual hardware.

### 2.6 Bootloader configuration storage

GRUB reads `grub.cfg`, which is generated from templates rather than edited directly. It lives in `/boot/grub/` on BIOS systems or in the EFI System Partition on UEFI systems. systemd-boot reads entry files from `loader/entries/` in the ESP and boot binaries from `EFI/`. Windows stores its configuration in the BCD binary hive. In all cases the configuration is data that an attacker with write access can change. Protect it with file permissions and record hashes. See [[Boot-Managers]].

## 3. Security analysis: Bootloader threats

Bootloaders are targeted because they run before kernel protections.

- Bootloader replacement. An attacker replaces the bootloader with malicious code that loads a modified kernel. See [[Bootloader-Tampering]].
- Kernel parameter tampering. An attacker edits parameters to disable security features or start a privileged shell.
- Initial RAM disk tampering. The initial RAM disk contains drivers and scripts that run early. Modifying it can capture encryption passphrases. See [[Initramfs]].
- Vulnerable signed loaders. A signed bootloader with a known vulnerability can be abused even under Secure Boot. Revocation through `dbx` is the remedy.
- Missing verification. A bootloader that does not verify the kernel creates a gap in the chain of trust. See [[Chain-of-Trust]].

> [!warning]+ Secure Boot covers the bootloader, not everything it loads
>
> Firmware verifies the bootloader, but a bootloader that loads an unsigned kernel without checking it breaks the chain. Use a bootloader that verifies kernels, and keep the machine in Secure Boot user mode with current revocation lists.

Root cause: bootloaders run with full privileges before the kernel establishes protections. Detection includes hashing kernel and initial RAM disk files, verifying signatures, and monitoring changes to boot configuration. Mitigation includes Secure Boot, signed kernels, a locked boot menu, restricted write access to boot partitions, and measured boot. See [[Signature-Verification]] and [[Measured-Boot]].

### 3.1 Attack prerequisites

Replacing a bootloader requires write access to the EFI System Partition or boot sector, which usually means administrative privileges or physical access. Editing parameters at a menu needs only physical access if the menu is unprotected. Because these prerequisites are significant, bootloaders are a target mainly for attackers who already have some access and want persistence that survives reinstallation. This is why boot security is a defense-in-depth layer rather than a barrier against every compromise.

### 3.1 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| Loader replacement | Write access to ESP or boot sector | Arbitrary code before OS | Secure Boot and permissions |
| Kernel parameter change | Menu or config access | Security features disabled | Menu password and hashing |
| Initrd tampering | Write access to boot files | Passphrase capture | Signed images and encryption |
| Vulnerable signed loader | Valid signature exists | Verification bypassed | Revocation through dbx |

### 3.2 Real-world pattern

A recurring incident involves an attacker who gains administrative access, replaces a kernel image, and reboots. The malicious kernel loads a rootkit that hides files and processes. The system appears normal. Defenders detect it only because a stored hash of `/boot/vmlinuz` no longer matches. The lesson is that boot files are durable and rarely change in normal operation, which makes them excellent integrity checkpoints. Record their hashes during build and compare them during reviews and incident response.

## 4. Practical implementation: Inspecting bootloaders

The commands below are read-only and illustrative.

### 4.1 Identify the active bootloader

```bash
# Show UEFI boot entries and the EFI application path
efibootmgr -v

# Show the GRUB EFI applications present
sudo find /boot/efi/EFI -type f -name "*.efi"
```

Purpose and options. `efibootmgr -v` shows the boot path. `find` lists EFI applications. Root is used for the file listing because the ESP may be restricted. Expected output includes paths such as `EFI/ubuntu/grubx64.efi` or `EFI/Microsoft/Boot/bootmgfw.efi`. A common error is a wrong ESP mount point; confirm with `findmnt -t vfat`.

### 4.2 Inspect kernel and initrd files

```bash
# List kernel and initrd files in the boot directory
ls -l /boot/vmlinuz-* /boot/initrd.img-*

# Hash them for a baseline
sha256sum /boot/vmlinuz-* /boot/initrd.img-*
```

Purpose and options. `ls -l` shows file names, sizes, and dates. `sha256sum` produces fingerprints. No root is needed for readable files. Expected output is a list of kernel and initrd images with hashes. Store the baseline offline and compare after updates or suspected incidents. Unexpected new files or changed hashes warrant investigation. See [[Firmware-Integrity-Monitoring]].

### 4.3 Verify a signature with sbverify

```bash
# Verify an EFI application against a certificate
sbverify --cert /path/to/cert.pem /boot/efi/EFI/BOOT/bootx64.efi
```

Purpose and options. `sbverify` checks the Authenticode-style signature embedded in an EFI application. `--cert` supplies the certificate to verify against. No root is needed for reading. Expected output is a verification result such as "Signature verification OK" or a failure message. A common error is using the wrong certificate, which produces a failure even for a valid file. This command is part of the `sbsigntool` package. See [[Signature-Verification]].

### 4.4 Windows boot loader status

```powershell
# Show Windows boot loader entries
bcdedit /enum "{current}"
```

Purpose and options. `bcdedit /enum "{current}"` shows the current Windows boot loader object with its `device` and `path`. Reading needs no elevation. Expected output includes the path to `winload.efi` on UEFI systems. Review the path for unexpected values.

> [!note]+ Safety
>
> Do not replace bootloaders or edit boot files on a host. Use a virtual machine with a snapshot. Keep recovery media available.

## 5. Advanced topics: Bootloaders beyond the desktop

Embedded systems often use U-Boot, which supports many architectures and provides a command line over a serial port. U-Boot can verify kernel images with signatures and can boot from network or flash. Its flexibility makes it powerful and its configuration a security concern. ARM systems may chain Trusted Firmware, U-Boot, and a kernel, with verification at each stage.

Unified kernel images combine the kernel, initial RAM disk, and command line into one EFI application. This lets firmware verify the whole boot payload with one signature and simplifies measured boot. systemd-boot supports this pattern, and some Linux distributions offer it as an option. It reduces the number of separately verified files.

Research topics include formal verification of bootloader code, automatic measurement of kernel images into the TPM, and secure update mechanisms that sign bootloader packages. See [[Root-of-Trust]] and [[TPM-Measurements]].

### 5.1 Practical hardening

Keep the bootloader and kernel updated so known vulnerabilities are fixed. Enable Secure Boot and verify that the loader is signed by a trusted key. Set a boot menu password where supported. Restrict write access to the boot partition. Record hashes of the kernel and initrd as a baseline. Avoid unsigned third-party kernel modules that require disabling verification. These steps close the most common bootloader attack paths. See [[Boot-Hardening]].

### 5.2 Troubleshooting bootloader failures

When a bootloader fails, work from the outside in. Confirm firmware mode and boot order. Verify the boot entry points to a file that exists. Check that the kernel and initrd files are present and readable. If Secure Boot is enabled, verify the loader and kernel signatures with `sbverify` on a trusted system. Review the journal from the previous boot for early error messages. Reinstall the bootloader from recovery media rather than editing machine-generated configuration by hand. Take a snapshot or full image before any change. See [[Secure-Boot-Troubleshooting]].

## Related notes

- [[Boot-Managers]] — the component that starts the bootloader.
- [[Kernel-Loading]] — what happens after the bootloader jumps.
- [[Initramfs]] — the temporary root file system.
- [[Linux-Boot-Process]] and [[Windows-Boot-Process]] — OS-specific flows.
- [[Bootloader-Tampering]] — a major threat.
- [[Signature-Verification]] — verifying kernels.

## References

- [GNU GRUB manual](https://www.gnu.org/software/grub/manual/grub/) — Free Software Foundation. Accessed 2026-11-25.
- [systemd-boot documentation](https://www.freedesktop.org/software/systemd/man/latest/bootctl.html) — freedesktop.org. Accessed 2026-11-25.
- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [sbsigntool documentation](https://git.kernel.org/pub/scm/linux/kernel/git/jejb/sbsigntools.git) — Linux Kernel Organization. Accessed 2026-11-25.
- [Microsoft Learn: bcdedit](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bcdedit) — Microsoft. Accessed 2026-11-25.
- [Linux kernel documentation: kernel parameters](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html) — Linux Kernel Organization. Accessed 2026-11-25.
