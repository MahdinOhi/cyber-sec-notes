---
title: Linux Secure Boot
aliases:
  - Secure Boot on Linux
tags:
  - operating-system-security
  - boot-security
  - linux
  - secure-boot
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Secure Boot

Linux Secure Boot is the use of UEFI signature verification to boot Linux. It involves signed bootloaders, signed kernels, the shim bootloader, machine owner keys, and module signing.

> [!info]+ Key idea
>
> Linux boots under Secure Boot through a chain of signed components. The shim bootloader is signed by a key firmware trusts, and machine owner keys let users add their own trust without disabling Secure Boot.

## 1. Fundamentals: How Linux fits Secure Boot

UEFI firmware verifies the first EFI application against the `db` database. Linux distributions solve this by signing their bootloader with a key enrolled in firmware. Many distributions use shim, a small signed bootloader that then verifies the distribution's GRUB and kernel. This lets one Microsoft-signed shim work across distributions. It was introduced because early firmware carried Microsoft keys but not Linux distribution keys. The shim carries its own list of distribution certificates, so a firmware update is not needed when a distribution changes its signing key. See [[UEFI-Secure-Boot-Keys]] and [[Secure-Boot-Architecture]].

A machine owner key is a user-created key enrolled through shim. It lets a user sign a custom kernel or module. Enrollment requires confirmation at the console, which provides physical presence. A machine owner key is stored separately from the firmware key databases, so it does not replace a Platform Key. It adds trust at the shim and kernel level only. This avoids disabling Secure Boot to run custom code. See [[Signature-Verification]].

> [!note]+ Terminology
>
> "Shim" is a small bootloader signed by a widely trusted key that then trusts additional keys. "MOK" means Machine Owner Key. "Enrollment" is adding a key to shim's trust store.

### 1.1 Distribution approaches

Distributions differ. Some use shim and GRUB. Others use a directly signed bootloader or a unified kernel image. Fedora and Ubuntu sign their kernels and modules and support machine owner keys. Debian signs its bootloaders and can sign modules. Understanding the chosen approach is necessary before troubleshooting a verification failure. A command that works on one distribution may report a missing key or an unsupported state on another. Record the distribution and version when seeking support. See [[Bootloaders]].

### 1.2 Historical context

Secure Boot was initially a concern for Linux users because firmware shipped with only Microsoft keys. The shim approach resolved the compatibility problem. Today most major distributions boot with Secure Boot enabled without user action. See [[UEFI]].

## 2. Technical internals: The Linux signed chain

The flowchart below shows the Linux Secure Boot chain with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Firmware verifies shim signature"] --> B["Shim verifies GRUB signature"]
    B --> C["GRUB verifies kernel signature"]
    C --> D["Kernel checks module signatures"]
    D --> E{"Module signed by trusted key"}
    E -->|No| F["Reject module"]
    E -->|Yes| G["Load module"]
    G --> H["System runs with Secure Boot active"]
    A --> I["MOK enrolled by user adds trust"]
    I --> B
```

Firmware verifies shim. Shim verifies GRUB. GRUB verifies the kernel. The kernel checks module signatures. A machine owner key enrolled by the user adds trust at the shim and kernel levels. See [[Chain-of-Trust]].

### 2.1 Shim operation

Shim is an EFI application. It reads the signature databases and the machine owner key list. It verifies the next bootloader before executing it. Shim also provides a simple user interface for enrolling machine owner keys. This interface appears during boot and requires a console, which is why enrollment cannot be completed by software alone. It must be rebooted after a key change. See [[Boot-Managers]].

### 2.2 GRUB verification

GRUB can verify kernel signatures using a built-in verifier that reads the same key databases as firmware. This step is needed because firmware only verified shim, not the kernel. Without it, an attacker with write access to `/boot` could replace the kernel. See [[Kernel-Loading]].

### 2.3 Module signing

The Linux kernel can require modules to be signed with a key compiled into the kernel. Distribution kernels include a public key and sign their modules with the private key. Machine owner keys can be added to the kernel's trusted keyring so locally built modules load. See [[Signature-Verification]].

### 2.4 Unified kernel images

A unified kernel image packages the kernel, initial RAM file system, and command line into one signed EFI application. Firmware verifies it directly, which can remove the need for shim and GRUB. This approach gives the shortest verified chain and covers configuration data. It also removes the need for a separate initial RAM file system file, which is a common weak link. See [[Initramfs]].

### 2.5 Measuring the chain

Linux can extend the chain with measured boot. Shim and GRUB can measure components into the TPM. Each measurement is added to a Platform Configuration Register, where it becomes part of the evidence used for attestation and key release. The measurements support key sealing and attestation. See [[TPM-Measurements]].

## 3. Security analysis: Linux Secure Boot threats

- Disabled enforcement. Secure Boot reported as disabled provides no verification.
- Unsigned kernels. A custom kernel that is not signed or covered by a MOK will fail to boot.
- Unverified initramfs. A separate unsigned archive can be modified. See [[Initramfs]].
- Broad machine owner keys. A MOK trusts anything signed by the user's key, so it must be protected.
- Module signing disabled. An attacker with root can load arbitrary kernel code. See [[Rootkits-Boot]].

> [!warning]+ Check more than the state flag
>
> Secure Boot can be enabled while the kernel chain is not fully signed. Verify that the bootloader checks the kernel and that modules are signed.

Root cause: Linux has many boot components, and each must be covered. Detection includes hashing boot files and reviewing enrolled machine owner keys. Mitigation includes signed kernels, verified bootloaders, module signing, unified images, and measured boot. See [[Boot-Hardening]].

### 3.1 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| Unsigned kernel | Custom build without MOK | Boot failure or bypass | Sign kernel or enroll MOK |
| Initramfs tampering | Write access to /boot | Passphrase capture | Unified image and measurement |
| Module loading abuse | Root with permissive config | Kernel code execution | Module signing enforcement |
| MOK misuse | Enrolled key compromise | Custom code trusted | Protect private key |

### 3.2 Real-world pattern

A common support case is a machine that fails to boot after an NVIDIA or virtualisation driver installation. The driver built a kernel module that was not signed, and the kernel rejected it. The user may disable Secure Boot as a workaround, which weakens the whole chain. This is a common real-world trade-off between convenience and security. The safer path is to sign the module and keep verification active. A better fix is to sign the module with a machine owner key. See [[Secure-Boot-Troubleshooting]].

## 4. Practical implementation: Checking Linux Secure Boot

### 4.1 Check state

```bash
# Report Secure Boot state
mokutil --sb-state

# Confirm UEFI mode
test -d /sys/firmware/efi && echo "UEFI" || echo "Legacy"
```

Purpose and options. `mokutil --sb-state` reports enforcement and needs no root. The directory test confirms UEFI. Expected output is a state and a mode. A common error is a missing `mokutil` command on distributions that do not use shim; read the SecureBoot variable instead. See [[UEFI-Variables]].

### 4.2 Verify boot files

```bash
# List kernel and initrd files
ls -l /boot/vmlinuz-* /boot/initrd.img-*

# List enrolled machine owner keys
mokutil --list-enrolled

# Verify a signed EFI application
sbverify --cert /path/to/cert.pem /boot/efi/EFI/BOOT/bootx64.efi
```

Purpose and options. `ls` lists boot files. `mokutil --list-enrolled` shows enrolled keys. `sbverify` checks a signature. Expected output includes files, certificates, and a verification result. Review unexpected keys or files. See [[Signature-Verification]].

### 4.3 Review boot logs

```bash
# Show kernel messages from current and previous boot
journalctl -b -k --no-pager | head -40
journalctl -b -1 --no-pager | grep -i "signature\|module" | head -20
```

Purpose and options. `journalctl -b -k` shows kernel messages. `-b -1` shows the previous boot. Filtering finds signature or module errors. No root is needed for public messages. See [[Boot-Log-Analysis]].

> [!note]+ Safety
>
> Do not enroll or delete machine owner keys on a host without a documented reason. Use a virtual machine with a snapshot for experiments.

## 5. Advanced topics: Linux boot policy

Enterprises standardise Linux boot. They enable Secure Boot, use distribution-signed kernels, and avoid machine owner keys unless a specific workload needs them. They record boot file hashes and enrolled keys. Measured boot with TPM-backed encryption protects data when the chain changes. See [[TPM-Attestation]].

Custom kernel builds require a signing process. The private key should be stored offline and used only in a controlled build environment. The public certificate is enrolled as a machine owner key. Document the key and its holder. A leaked key lets an attacker sign a malicious kernel. See [[UEFI-Secure-Boot-Keys]].

Research topics include unified kernel images, measured boot of the full Linux chain, and attestation of Linux systems to enterprise services. See [[Measured-Boot]].

### 5.1 Troubleshooting checklist

Confirm UEFI mode and Secure Boot state. Check that the boot entry points to a signed loader. Confirm the kernel and initrd exist and match. Check enrolled machine owner keys. Review journal messages from the previous boot. Reinstall boot files from trusted packages rather than copying them from another machine. See [[Secure-Boot-Troubleshooting]].

## More depth: How shim manages trust

### 5.2 The shim trust model

Shim is deliberately small. Its job is to verify the next component and to provide enrollment for machine owner keys. It does not have a file system implementation of its own beyond what firmware provides. It relies on the signature databases in firmware and on a database built into the shim binary for distribution keys. When a new distribution key is needed, a new shim is signed and distributed. This design keeps the trust decision close to firmware while allowing distribution keys to change. See [[UEFI-Secure-Boot-Keys]].

### 5.3 Enrollment and physical presence

Enrolling a machine owner key requires a confirmation at the console. The user runs a tool that creates a request, reboots, and selects an enrollment option in shim's interface. This sequence provides evidence that a person with physical access approved the key. A remote attacker with root cannot complete it alone. This is a meaningful barrier because it prevents silent trust changes over a network. After reboot the key is stored in a UEFI variable managed by shim. Removing a key requires a similar process. This is a deliberate barrier against silent trust changes. See [[UEFI-Variables]].

### 5.4 Module signing in practice

Distribution kernels contain a public key used to verify modules. Modules shipped by the distribution are signed with the matching private key. Locally built modules are rejected unless signed with an enrolled machine owner key. The `modinfo` command can show whether a module carries a signature. A module without a signature is not necessarily malicious, but it will not load when signature enforcement is active. Enforcing module signing closes the runtime gap that follows a verified boot chain. Without it, a verified kernel could still load attacker code as a module. See [[Signature-Verification]].

### 5.5 Kernel lockdown

Some distributions implement kernel lockdown when Secure Boot is active. Lockdown restricts features that let user space modify the running kernel, such as certain debug interfaces and direct memory access. It is a separate mechanism from signature verification but complements it. A signed kernel that allows unrestricted kernel memory access would undermine boot trust. Lockdown levels vary by distribution and kernel version, so verify the behavior on your system. See [[Kernel-Loading]].

### 5.6 Interaction with disk encryption

Linux systems that seal an encryption key to the measured boot state depend on the boot chain being recorded. If shim or GRUB fails to measure a component, the key may not unseal. A change to the boot chain should prevent automatic unlock and require manual recovery. This is a useful security property because it turns a boot change into a visible event. See [[BitLocker-Integration]] for the analogous Windows design and [[TPM-Measurements]].

### 5.7 Common misconceptions

A common misconception is that disabling Secure Boot is the only way to run a custom kernel. Signing the kernel with a machine owner key is the safer alternative. Another is that Secure Boot protects the root file system. It does not; it verifies boot code only. A third is that all Linux distributions use shim. Some use a directly signed bootloader or a unified kernel image. Check the actual chain on the machine rather than relying on general knowledge. See [[Boot-Security-Comparison]].

### 5.8 Review checklist

Record Secure Boot state, the boot entry path, kernel and initrd hashes, enrolled machine owner keys, and the module signing policy. Compare after updates. Confirm that the bootloader verifies the kernel. Confirm that module signing is enforced. Confirm that measured boot records the chain. Review any event where Secure Boot was disabled. These steps turn a complex chain into a manageable set of checks. See [[Boot-Hardening]].

## Case study: Secure Boot disabled for a driver

### Background

A workstation needed a proprietary driver for a specialised device. The driver build produced a kernel module that was not signed. The user disabled Secure Boot to load it, which allowed the system to boot.

### What happened

Several weeks later, malware was discovered in the boot chain. Investigation showed that the machine had been booting without verification since the driver installation. No signature failures were reported because enforcement was off. The malware had modified a boot component and the change went unnoticed.

### Response and lesson

The team signed the driver module with a machine owner key, re-enabled Secure Boot, and rebuilt the machine from trusted media. They added a policy requiring review whenever Secure Boot is disabled. They also recorded boot file hashes so future changes would be detected. The policy required the driver team to provide a signed module before any production deployment. This moved the security decision from the individual user to the change process. The incident shows that a temporary workaround can become a lasting weakness. See [[Bootloader-Tampering]] and [[Kernel-Loading]].

Administrators should verify that the kernel actually checks signatures, since Secure Boot at the firmware boundary alone does not cover the kernel.

## Related notes

- [[UEFI-Secure-Boot-Keys]] — keys used by Linux.
- [[Secure-Boot-Architecture]] — the verification model.
- [[Bootloaders]] — shim, GRUB, and systemd-boot.
- [[Kernel-Loading]] — kernel signatures.
- [[Initramfs]] — unsigned archive risk.
- [[Windows-Secure-Boot]] — the Windows comparison.

## References

- [Linux kernel documentation: EFI boot](https://www.kernel.org/doc/html/latest/admin-guide/efi.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Linux kernel documentation: module signing](https://www.kernel.org/doc/html/latest/admin-guide/module-signing.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [mokutil manual](https://www.man7.org/linux/man-pages/man1/mokutil.1.html) — man7.org. Accessed 2026-11-25.
- [GNU GRUB manual](https://www.gnu.org/software/grub/manual/grub/) — Free Software Foundation. Accessed 2026-11-25.
- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [Microsoft Learn: Secure Boot](https://learn.microsoft.com/en-us/windows/security/operating-system-security/system-security/secure-the-windows-10-boot-process) — Microsoft. Accessed 2026-11-25.
