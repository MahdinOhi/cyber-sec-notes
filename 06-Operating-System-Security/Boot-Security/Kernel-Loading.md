---
title: Kernel Loading
aliases:
  - Kernel Image Loading
tags:
  - operating-system-security
  - boot-security
  - kernel
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Kernel Loading

Kernel loading is the process of placing the operating system kernel into memory and transferring control to it. It is the final bootloader action before the kernel owns the machine.

> [!info]+ Key idea
>
> The kernel is the most privileged software on the system. Loading a modified kernel gives an attacker control over everything, which is why signature verification and measurement focus on this handoff.

## 1. Fundamentals: What is loaded

A kernel image is an executable file containing the kernel code and static data. It is usually compressed to save disk space. Alongside it, the bootloader loads an initial RAM disk and passes a command line. The kernel image is placed at a known memory address, and the bootloader jumps to its entry point. See [[Bootloaders]] and [[Initramfs]].

The kernel differs from ordinary programs. Once it starts, it does not rely on firmware for most operations. It manages memory, processes, devices, and files itself. It runs at the highest privilege level and can bypass any access control it later enforces. This is why the integrity of the loaded kernel is the foundation of system security.

> [!note]+ Terminology
>
> "Kernel image" means the file containing the kernel. "Entry point" is the address where execution begins. "Hardware abstraction layer" is a Windows layer that hides hardware differences. "Unified kernel image" combines kernel, initial RAM disk, and command line into one file.

### 1.1 What the image contains

A Linux kernel image contains the kernel code, built-in drivers, and a setup header. The setup header describes how the image should be loaded. Loadable modules are separate files on disk and are loaded later. A Windows kernel image is the executable that contains the kernel, paired with a hardware abstraction layer and boot drivers. Both systems rely on early files that must be trusted. See [[Windows-Boot-Process]].

### 1.2 Compression and decompression

Kernel images are often compressed with gzip, xz, or zstd. The first code to execute is a small decompressor that expands the image into memory. It then jumps to the real kernel entry point. The compression choice affects boot time and image size. Faster decompression reduces boot time but produces larger files. This is a performance trade-off, not a security control, but it matters for embedded systems.

### 1.3 How loading differs across systems

On Linux, GRUB or systemd-boot loads the kernel as a file from `/boot` or a unified image. On Windows, the loader reads the kernel and hardware abstraction layer according to the Boot Configuration Data. On embedded systems, U-Boot may load a kernel from flash or a network. In each case the same principle applies: a more privileged component copies a kernel image into memory and transfers control.

## 2. Technical internals: The loading process

The flowchart below shows kernel loading with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Bootloader selects kernel image"] --> B["Read kernel file from disk"]
    B --> C["Place kernel at target memory address"]
    C --> D["Load initial RAM disk"]
    D --> E["Prepare command line and memory map"]
    E --> F{"Verify kernel signature"}
    F -->|Enabled| G["Check signature against trusted keys"]
    F -->|Disabled| H["Proceed without verification"]
    G --> I{"Signature valid"}
    I -->|No| J["Halt with verification error"]
    I -->|Yes| K["Jump to kernel entry point"]
    H --> K
    K --> L["Kernel decompresses and initializes"]
```

The bootloader reads the kernel file, places it in memory, loads the initial RAM disk, and prepares the command line and memory map. If verification is enabled, it checks the kernel signature. A failure halts the boot. A success transfers control to the kernel entry point, which begins decompression and initialization.

### 2.1 The x86-64 Linux handoff

On x86-64 Linux, the bootloader fills a setup header at the start of the kernel image. It records the address of the command line and the initial RAM disk. It also passes a memory map from firmware. The kernel reads these during its earliest phase. Common errors include a corrupted command line pointer or a memory map that marks usable memory as reserved. The kernel prints the received memory map early, which helps diagnosis.

### 2.2 Loading the initial RAM disk

The initial RAM disk is placed in memory as a compressed archive. The kernel unpacks it into a temporary root file system. It runs the init script from the archive, which loads drivers and prepares the real root. Once the real root is ready, the kernel pivots to it. A corrupted initial RAM disk leads to a kernel panic because the kernel cannot find its root device. See [[Initramfs]].

### 2.3 Kernel command line

The command line is a string of parameters. It controls the root device, console, security modules, and many other options. Because parameters can disable security features, the command line is security-relevant data. It is not covered by kernel signature verification. Protect it by controlling boot menu access and by recording it as a baseline. Inspect it at runtime with `cat /proc/cmdline`. See [[Linux-Boot-Process]].

### 2.4 Verification of the kernel

Linux verifies kernels through the shim and machine owner key mechanism or through a bootloader that checks signatures. Windows verifies the kernel as part of Trusted Boot. A unified kernel image lets firmware verify the kernel, initial RAM disk, and command line together with one signature. Verification prevents an unsigned or modified kernel from loading. See [[Signature-Verification]] and [[Linux-Secure-Boot]].

### 2.5 Measurement of the kernel

Measured boot records a hash of the kernel image into a Platform Configuration Register before control transfers. The record does not block loading. It allows a verifier to detect later that a different kernel ran. This complements signature verification: signatures enforce policy at boot, measurements support detection and attestation. See [[TPM-Measurements]].

## 3. Security analysis: Kernel loading threats

Kernel loading is a high-value target because the kernel is the trusted computing base.

- Modified kernel image. An attacker replaces the kernel with one that hides files or disables security. See [[Bootkits]].
- Modified initial RAM disk. Scripts in the initial RAM disk can capture encryption passphrases. See [[Evil-Maid-Attack]].
- Command line tampering. Parameters can disable mandatory access control or start a privileged shell.
- Unsigned module loading. Even with a verified kernel, an unsigned module can introduce malicious kernel code if module signing is not enforced.
- Downgrade attacks. An attacker loads an older signed kernel with a known vulnerability. Revocation lists and measured boot help detect this.

> [!warning]+ A verified kernel is only part of the chain
>
> A signed kernel can still load an unsigned module if module signing is not enforced. Enforce signed modules and keep revocation lists current. Verify the command line as configuration, since signatures do not cover it.

Root cause: the kernel runs at the highest privilege and can bypass every later control. Detection includes hashing the kernel image, verifying signatures, checking the command line, and reviewing measured boot records. Mitigation includes Secure Boot, signed kernels and modules, unified kernel images, menu passwords, and TPM-backed key sealing. See [[Boot-Hardening]].

### 3.1 Attack prerequisites and impact

Replacing a kernel image requires root or write access to the boot partition. Physical access can also let an attacker boot alternative media. The impact is complete compromise: a malicious kernel can disable security agents, intercept credentials, and hide its presence. Recovery requires reinstalling from trusted media and investigating how the attacker gained access. Disk encryption protects data at rest but not code executing at the passphrase prompt.

### 3.2 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| Kernel replacement | Write access to boot | Arbitrary privileged code | Signature verification and hashing |
| Initrd modification | Write access to boot | Passphrase capture | Signed images and TPM sealing |
| Command line tampering | Menu access | Security features disabled | Menu password and baseline |
| Unsigned module load | Root with permissive config | Kernel code execution | Module signing enforcement |

## 4. Practical implementation: Inspecting kernel loading

The commands below are read-only and illustrative.

### 4.1 Identify the running kernel

```bash
# Show the running kernel version
uname -r

# Show the exact command line used to start it
cat /proc/cmdline

# Show the kernel image currently booted where available
ls -l /boot/vmlinuz-$(uname -r)
```

Purpose and options. `uname -r` prints the kernel release. `/proc/cmdline` prints parameters. `ls -l` shows the matching image. No root is needed. Expected output is a version string, a parameter line, and a file listing. Comparing the running version with the newest installed version reveals a failed update. See [[Linux-Boot-Process]].

### 4.2 Verify a kernel or EFI binary signature

```bash
# Verify an EFI application against a certificate
sbverify --cert /path/to/cert.pem /boot/efi/EFI/BOOT/bootx64.efi
```

Purpose and options. `sbverify` checks embedded signatures. `--cert` provides the trusted certificate. No root is needed for reading. Expected output is a verification success or failure message. A common error is a mismatch between the certificate and the signing key. On many systems the public certificate is available under `/etc/ssl/certs` or in a distribution package. See [[Signature-Verification]].

### 4.3 Inspect module signing policy

```bash
# Check whether the kernel requires signed modules
cat /proc/sys/kernel/modules_disabled

# List loaded modules
lsmod | head -20
```

Purpose and options. `modules_disabled` is 1 when module loading is disabled entirely. `lsmod` lists loaded modules. No root is needed. Expected output is a value and a module list. A value of 0 does not by itself prove signatures are enforced; check the kernel configuration for `CONFIG_MODULE_SIG_FORCE`. Review loaded modules for unexpected names.

### 4.4 Windows kernel and boot status

```powershell
# Show the kernel and HAL files selected by the current boot entry
bcdedit /enum "{current}"

# Show operating system version details
Get-ComputerInfo -Property OsName, OsVersion, OsBuildNumber
```

Purpose and options. `bcdedit /enum "{current}"` shows the loader path. `Get-ComputerInfo` reports the build. Reading needs no elevation. Expected output is a BCD section and a version table. Review the `path` value for the expected loader.

> [!note]+ Safety
>
> Do not replace kernel files or change boot configuration on a host. Use a virtual machine with a snapshot.

## 5. Advanced topics: Unified images and measured boot

A unified kernel image bundles the kernel, initial RAM disk, and command line into one signed EFI application. Firmware verifies it as one unit, which closes the gap where the command line and initial RAM disk were unsigned. It also simplifies measured boot because one hash covers the whole payload. The trade-off is that changing a parameter requires rebuilding the image. See [[Measured-Boot]].

Linux module signing uses a key compiled into the kernel. Modules must be signed with that key when `CONFIG_MODULE_SIG_FORCE` is enabled. Distributions sign their modules and protect the private key. This prevents an attacker with root from loading arbitrary kernel code, though it does not protect against exploiting a vulnerability in a signed module. See [[Linux-Secure-Boot]].

Research topics include verified measured boot of kernel components, hardware enforcement of kernel integrity, and attestation of running kernel state. Each extends boot-time trust into runtime.

### 5.1 Troubleshooting kernel load failures

When a kernel fails to load, check the bootloader menu for an older working kernel. Review the journal from the previous boot for decompression errors or missing driver messages. Confirm the initial RAM disk matches the kernel version. If Secure Boot is enabled, verify the kernel signature. Check free space in `/boot`. Record each observation before changing configuration. See [[Secure-Boot-Troubleshooting]].

### 5.2 Kernel images across architectures

The details of kernel loading vary by architecture. On x86-64 the bootloader fills a setup header and passes a memory map. On ARM systems the kernel is often loaded at a fixed address with a device tree blob that describes hardware. On RISC-V a similar device tree is used. The device tree replaces much of the hardware discovery that x86 performs through ACPI. Any security review must account for these differences: a device tree that an attacker can modify changes which hardware the kernel initializes. Protect firmware and boot files accordingly. See [[CPU-Reset-State]].

### 5.3 Secure update of kernel packages

Kernel packages should be signed by the distribution and verified by the package manager before installation. A repository that is not authenticated can deliver a malicious kernel. On UEFI systems the installed kernel must also carry a signature accepted by firmware when Secure Boot is enabled. Distribution keys are enrolled in the `db` variable during installation. Administrators who build custom kernels must sign them or enroll a machine owner key, which changes the trust base. Record these decisions because they affect what the system will accept at boot. See [[UEFI-Secure-Boot-Keys]].

## Case study: An older kernel kept after a failed update

### Background

A server received a kernel update during a scheduled maintenance window. The update installed new files but the system was not rebooted immediately. A later reboot loaded the previous kernel because the bootloader entry for the new kernel had a configuration error. The system appeared healthy and the monitoring agent reported normal operation.

### What went wrong

The security team discovered the problem during a vulnerability review. A scan reported that the running kernel was missing a fix for a known issue. The kernel version reported by `uname -r` was older than the newest installed version. The command line in `/proc/cmdline` matched the older entry. The bootloader configuration contained a new entry whose kernel path pointed to a missing file. The server had been running an unpatched kernel for several weeks.

### Detection and response

The team compared the running version with the installed versions and confirmed the mismatch. They reviewed the journal from the boot that followed the update and found an error about the missing file. They corrected the bootloader configuration from a trusted template and rebooted into the new kernel. They verified the running version and re-ran the vulnerability scan. They also reviewed other servers updated in the same window, since the same configuration error could affect them.

### Lessons and hardening

The incident shows that loading the expected kernel is a security property, not just a convenience. The organisation added a post-reboot check that compares `uname -r` with the newest installed kernel. It verified that kernel and initial RAM file system files exist before rebooting. It enabled signature verification and recorded hashes of boot files. It also added measured boot so the exact kernel loaded could be verified later. These steps made a silent downgrade visible. See [[Bootloader-Tampering]], [[TPM-Measurements]], and [[Linux-Boot-Process]].

## Related notes

- [[Bootloaders]] — the component that loads the kernel.
- [[Initramfs]] — the temporary root file system.
- [[Linux-Boot-Process]] and [[Windows-Boot-Process]] — full sequences.
- [[Signature-Verification]] — verifying kernel images.
- [[Measured-Boot]] — recording kernel hashes.
- [[Bootkits]] — threats targeting the kernel.

## References

- [Linux kernel documentation: boot parameters](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Linux kernel documentation: kernel module signing](https://www.kernel.org/doc/html/latest/admin-guide/module-signing.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [systemd-boot documentation](https://www.freedesktop.org/software/systemd/man/latest/bootctl.html) — freedesktop.org. Accessed 2026-11-25.
- [Microsoft Learn: bcdedit](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bcdedit) — Microsoft. Accessed 2026-11-25.
- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
