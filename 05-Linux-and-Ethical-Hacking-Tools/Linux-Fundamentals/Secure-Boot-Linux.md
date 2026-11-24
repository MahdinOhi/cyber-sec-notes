---
title: Secure Boot Linux
aliases:
  - UEFI Secure Boot
  - Linux secure boot
tags:
  - linux
  - security
  - boot
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Secure Boot Linux

> [!info]+ Key idea
> UEFI Secure Boot verifies the digital signature of each boot component before executing it, creating a chain of trust from firmware to bootloader to kernel. On Linux this works through a small Microsoft-signed shim that hands off to a distribution-signed GRUB and kernel, and its status can be checked with `mokutil --sb-state` and UEFI variables under `/sys/firmware/efi/efivars`.

## Fundamentals: trust before the kernel starts

The operating system kernel cannot protect itself during the earliest moments of boot. If firmware or the bootloader is modified, it can load a malicious kernel that disables every security control described in [[Linux-Security-Architecture]]. Secure Boot addresses this by requiring each stage to be signed by a key the firmware trusts.

Secure Boot is part of the Unified Extensible Firmware Interface, abbreviated UEFI. It does not encrypt the disk; that is the job of [[LUKS]]. It also does not verify userspace programs. Its scope ends once the kernel has started, although kernel lockdown continues some protections at runtime.

The typical Linux chain is:

1. Firmware verifies the shim bootloader using a key in its database.
2. The shim verifies GRUB or another boot loader using a distribution key.
3. GRUB verifies the kernel using a distribution key.
4. The kernel verifies signed modules if module signature enforcement is active.

> [!important]+ Secure Boot and encryption solve different problems
> Secure Boot protects the boot chain from unsigned code. LUKS protects data at rest if the disk is stolen. Use both for laptops and systems in physically exposed locations.

## Technical internals: UEFI key databases

UEFI defines several key databases stored as variables:

- PK, the platform key, is the root of trust owned by the hardware manufacturer or administrator.
- KEK, the key exchange key, signs updates to the signature databases.
- db contains allowed signatures or certificates for bootloaders and drivers.
- dbx contains revoked signatures that must be rejected.
- MOK, the machine owner key, is a Linux-specific mechanism managed by the shim for locally built modules or kernels.

Variables are visible on a booted UEFI system:

```bash
ls /sys/firmware/efi/efivars/ | grep -E 'SecureBoot|PK-|KEK|db|dbx'
```

The `SecureBoot-*` variable contains a byte indicating whether enforcement is active. The presence of the directory itself confirms UEFI mode; on a legacy BIOS boot the directory does not exist.

Check the state with user-space tools:

```bash
sudo mokutil --sb-state
sudo mokutil --list-enrolled
```

`mokutil --sb-state` prints `SecureBoot enabled` or `SecureBoot disabled`. `--list-enrolled` shows Machine Owner Keys enrolled on the system. Install `mokutil` on Debian-family systems with `sudo apt-get install -y mokutil`.

Inspect a signed binary:

```bash
sudo sbverify --list /boot/vmlinuz-$(uname -r)
```

`sbverify` comes from `opensb` tooling and prints signature information. Absence of a signature on the running kernel suggests Secure Boot cannot validate it.

### The shim and distribution keys

Most Linux distributions do not sign their bootloaders directly with a Microsoft key. Instead they use shim, a small first-stage bootloader signed by Microsoft, which contains the distribution's own public key. Shim then validates the distribution-signed GRUB, which validates the kernel.

This design allows one Microsoft-signed binary to boot many distributions. It also explains why revoking a shim version in `dbx` can break older installation media. Kernel and shim updates are therefore security-relevant.

Machine Owner Keys allow an administrator to sign custom kernel modules or a custom kernel. Enrolment requires physical presence or a password-protected prompt at boot, which prevents remote silent trust addition.

```bash
sudo mokutil --import /var/lib/shim-signed/mok/MOK.der
```

After running this, reboot and complete the enrolment in the MOK management screen. This is a lab-only illustration; enrolment on production hardware requires an approved change process.

### Kernel lockdown

When Secure Boot is active, many distributions enable kernel lockdown. Check with:

```bash
cat /sys/kernel/security/lockdown
```

The output is `[none] integrity confidentiality` or similar, with the active mode in brackets. In integrity mode, root is prevented from writing to `/dev/mem`, loading unsigned modules, and using kexec to start an unverified kernel. Confidentiality mode adds stronger restrictions on direct memory access.

This means Secure Boot changes what root can do after boot, which surprises many administrators. Modules such as VirtualBox host drivers or proprietary GPU drivers may fail until signed with a MOK.

## Security analysis: attacks and misconfiguration

Secure Boot is not invulnerable. Relevant scenarios include the following.

Secure Boot disabled in firmware. Detection uses `mokutil --sb-state` and `/sys/firmware/efi/efivars`. Remediation enables it in firmware setup and verifies the kernel signature. Note that disabling is sometimes required for custom kernels or certain drivers, which should be documented as an accepted risk.

Unsigned or self-built kernel present. Detection uses `sbverify --list /boot/vmlinuz-*` and reviewing bootloader entries. Remediation signs the kernel with a MOK or installs the distribution-signed package.

Revoked components still in use. Detection uses firmware update logs and `dbx` contents where readable. Remediation applies firmware and bootloader updates from the distribution.

Weak firmware password or physical access. Secure Boot can be disabled by someone with physical access to firmware settings unless administrative passwords are set. Detection is a physical security review. Remediation sets firmware passwords and enables measured boot with a TPM.

Custom modules unsigned under lockdown. Detection uses `journalctl -k | grep -i lockdown` and `modprobe` failures. Remediation signs modules with a MOK or uses in-tree alternatives.

Boot chain verified but disk unprotected. Detection uses `lsblk` and `cryptsetup status`. Remediation combines Secure Boot with [[LUKS]].

> [!warning]+ Authorized practice only
> Secure Boot changes belong on hardware or VMs you own, with firmware access and a recovery plan. Do not enrol keys or modify boot entries on shared systems. Keep installation media and recovery keys safe. Never disable protections on a system you do not administer.

### Detection engineering

Audit checks for bootloader and EFI changes:

```bash
sudo auditctl -w /boot/ -p wa -k boot_files
sudo auditctl -w /boot/efi/ -p wa -k boot_files
sudo ausearch -k boot_files -i
```

Monitor lockdown denials:

```bash
sudo journalctl -k --since today | grep -i -E 'lockdown|signature|module verification'
```

Unexpected signature failures are high-value alerts because they indicate an attempt to load unsigned code.

## Practical: verify a lab system

Commands assume Ubuntu 24.04 in UEFI mode. Fedora and RHEL use the same UEFI mechanisms with different package names.

### Confirm UEFI mode

```bash
[ -d /sys/firmware/efi ] && echo 'UEFI mode' || echo 'BIOS mode'
uname -m
```

If the system is in BIOS mode, Secure Boot is unavailable. Virtual machines must be created with UEFI firmware rather than legacy BIOS.

### Check Secure Boot state

```bash
mokutil --sb-state
sudo mokutil --list-enrolled
cat /sys/kernel/security/lockdown 2>/dev/null
```

Expected output on a typical UEFI Ubuntu VM is `SecureBoot enabled`. In many virtual machines Secure Boot is available but disabled by default; enable it in VM firmware settings if the hypervisor supports it.

### Verify kernel signature

```bash
ls -l /boot/vmlinuz-$(uname -r)
sudo sbverify --list /boot/vmlinuz-$(uname -r)
```

A valid signature is evidence that the kernel matches a trusted build. If `sbverify` is not installed, use `sudo apt-get install -y sbverify` where available; package names vary by release.

### Check module signature enforcement

```bash
cat /proc/cmdline | tr ' ' '\n' | grep module
sysctl kernel.modules_disabled
```

The boot parameter `module.sig_enforce=1` requires signed modules. Under Secure Boot, distributions normally enable this automatically.

### Test signed module behaviour in a lab

Building a module requires kernel headers:

```bash
sudo apt-get install -y build-essential linux-headers-$(uname -r)
```

Attempting to load an out-of-tree unsigned module under lockdown produces a `Required key not available` error in `journalctl -k`. This is expected behaviour and demonstrates enforcement. Do not install unsigned modules on a production host.

> [!tip]+ Snapshot before touching boot configuration
> A wrong bootloader change can leave a VM unbootable. Take a snapshot, record current EFI variables, and keep installation media available before enrolling keys or changing firmware settings.

## Advanced: measured boot and TPM

Measured boot does not block unsigned code; it records hashes of boot components in a Trusted Platform Module, abbreviated TPM. A later system can attest that the boot chain matched an expected state and use that attestation to release disk encryption keys or secrets.

Check TPM presence:

```bash
ls /dev/tpm*
systemd-cryptenroll --tpm2-device=list
```

On a system with a TPM, `systemd-cryptenroll` can bind a LUKS passphrase slot to PCR values from measured boot. This means the disk unlocks automatically only when the boot chain is unchanged. Combining Secure Boot, measured boot, TPM, and LUKS gives both integrity and confidentiality.

Trade-offs include firmware complexity, vendor-specific implementations, and recovery difficulty after firmware or bootloader updates change PCR values.

## Summary

UEFI Secure Boot verifies signatures from firmware through shim, bootloader, and kernel, preventing unsigned code from running before the operating system can defend itself. Trust is anchored in PK, KEK, db, dbx, and optionally MOK variables visible under `/sys/firmware/efi/efivars`. Check state with `mokutil --sb-state` and kernel signatures with `sbverify`. Kernel lockdown extends integrity enforcement to runtime operations such as module loading. Watch for disabled firmware enforcement, unsigned kernels, revoked components, and unsigned modules. Combine Secure Boot with measured boot and [[LUKS]] for layered protection.

## Worked example: document a boot chain

A boot-chain review records each component and how it is verified. The following commands collect the evidence on a lab VM.

```bash
mokutil --sb-state
[ -d /sys/firmware/efi ] && echo 'UEFI active'
sudo efibootmgr -v | head -n 30
sudo sbverify --list /boot/vmlinuz-$(uname -r)
cat /sys/kernel/security/lockdown 2>/dev/null
cat /proc/cmdline | tr ' ' '\n' | grep -E 'lockdown|module|mitigations'
```

Interpretation:

- `efibootmgr -v` lists boot entries with their device paths, which reveals whether a network or removable device can be selected first.
- `sbverify --list` confirms a valid kernel signature.
- The lockdown file shows the active mode.
- `/proc/cmdline` shows boot parameters such as `module.sig_enforce=1`.

Record the shim and grub versions as well:

```bash
dpkg -l shim-signed grub-efi-amd64-signed 2>/dev/null
rpm -q shim grub2-efi-x64 2>/dev/null
```

The first command suits Debian-family systems, the second suits RHEL-family systems. Outdated shim versions may be affected by revoked signatures.

### Verify the boot order

```bash
sudo efibootmgr
```

The `BootOrder` value lists boot option numbers in priority order. If a removable device appears before the signed distribution entry, an attacker with physical access could boot another operating system. Secure Boot still requires signed code, but the wrong signed bootloader may be accepted if its key is in `db`. Set a firmware password and verify the order during a physical security review.

## Troubleshooting Secure Boot failures

A common failure is `Required key not available` when loading a kernel module. This means the module is not signed with a trusted key. Remediation options are to use an in-tree module, install the distribution-signed variant, or enrol a MOK and sign the module locally.

Another failure is a system that boots only with Secure Boot disabled. Check whether the kernel or bootloader is unsigned:

```bash
sudo sbverify --list /boot/vmlinuz-$(uname -r)
sudo efibootmgr -v | grep -i shim
```

A custom kernel must be signed or enrolled. In a lab, building the kernel without Secure Boot is acceptable; in production it is a documented exception.

Virtual machines behave differently across hypervisors. Some expose UEFI but not Secure Boot, others require enabling it in firmware settings, and others emulate it only in newer versions. A result of `SecureBoot disabled` on a VM may be a limitation of the virtual firmware rather than a misconfiguration. Verify the hypervisor documentation before treating it as a finding.

Dual-boot systems can complicate key management. Windows boot managers and Linux shim both appear in `db`; revoking one can break the other. Take a snapshot before updating `dbx`.

> [!warning]+ Recovery planning
> Keep a signed kernel in the boot entries and maintain a recovery passphrase for [[LUKS]]. A failed bootloader update on an encrypted system can otherwise leave no usable path to the data.

## Comparison with related protections

| Protection | Operates when | Blocks | Does not block |
|---|---|---|---|
| Secure Boot | Before kernel starts | Unsigned bootloaders and kernels | Malicious code in userspace |
| Kernel lockdown | After kernel starts | Direct memory and module abuse | Application-level compromise |
| Measured boot | During boot | Nothing by itself | Uses TPM measurements for attestation |
| LUKS | At rest and during unlock | Offline data recovery from stolen disk | Reads on a running unlocked host |
| Signed modules | At module load | Unsigned kernel code | Signed but vulnerable modules |

Understanding this table prevents a common mistake: treating Secure Boot as a general malware defence. It protects integrity of the early boot chain, and its value depends on the rest of the stack.

## Common mistakes checklist

- Assuming Secure Boot is active because the machine boots UEFI. Verify with `mokutil --sb-state` and the UEFI variable.
- Treating Secure Boot as a defence against userspace malware. It protects only the pre-kernel boot chain.
- Signing a module with an unknown key and expecting lockdown to accept it. Enrol the MOK through the boot-time prompt first.
- Ignoring `dbx` revocations when updating firmware. A revoked shim may fail to boot older media.
- Forgetting to combine Secure Boot with [[LUKS]]. Boot integrity does not protect data on a stolen disk.
- Taking no snapshot before changing boot entries or firmware settings. Recovery planning is essential.

A compact health check:

```bash
mokutil --sb-state
cat /sys/kernel/security/lockdown 2>/dev/null
sudo sbverify --list /boot/vmlinuz-$(uname -r)
sudo efibootmgr | head -n 12
```

Purpose: confirm enforcement, show the active lockdown mode, verify the running kernel signature, and record boot order. A system that fails any of these checks needs investigation before it is described as hardened.

### Research direction

Measured boot and remote attestation are active areas of development. They allow a relying party to verify the boot state before releasing secrets or granting access. The underlying mechanisms, TPM PCR values, and attestation protocols are version sensitive, so consult current distribution documentation before designing such a system.

## Final assessment notes

A Secure Boot assessment should record the firmware mode, the enforcement state, the kernel signature status, the active lockdown mode, and the boot order. Each fact comes from a different command, and omitting one can change the conclusion. A kernel with a valid signature is not enough if the firmware allows a different signed bootloader to be selected first.

Distinguish a lab limitation from a security finding. Many virtual machines expose UEFI firmware but do not implement Secure Boot, so a disabled state may reflect the hypervisor rather than the guest configuration. Consult the virtualization platform documentation and record the platform version before reporting it as a weakness.

## References

- [UEFI Secure Boot documentation](https://uefi.org/specs/UEFI/2.10/32_Secure_Boot_and_Driver_Signing.html) — UEFI Forum, UEFI 2.10. Accessed 2026-11-25.
- [Linux kernel lockdown documentation](https://docs.kernel.org/security/lockdown.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [Ubuntu Secure Boot documentation](https://documentation.ubuntu.com/server/how-to/security/secure-boot/) — Canonical, current. Accessed 2026-11-25.
- [Fedora Secure Boot documentation](https://docs.fedoraproject.org/en-US/fedora/latest/system-administrators-guide/kernel-module-driver-configuration/working-with-kernel-modules/) — Fedora Project, current. Accessed 2026-11-25.
- [shim bootloader project](https://github.com/rhboot/shim) — Red Hat and contributors, current. Accessed 2026-11-25.
- [mokutil man page](https://man7.org/linux/man-pages/man1/mokutil.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [systemd-cryptenroll man page](https://www.freedesktop.org/software/systemd/man/latest/systemd-cryptenroll.html) — systemd project, current. Accessed 2026-11-25.
- [NIST SP 800-147 BIOS Protection Guidelines](https://csrc.nist.gov/pubs/sp/800/147/final) — NIST, 2011. Accessed 2026-11-25.
