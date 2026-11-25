---
title: Linux Boot Integrity Lab
aliases:
  - Linux Boot Integrity Lab
  - Kernel Signature Verification Lab
tags:
  - operating-system-security
  - boot-security
  - linux
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Boot Integrity Lab

> [!info]+ Key idea
>
> Secure Boot ends at the bootloader, so Linux adds its own checks for kernel modules and kernel images. This lab shows how to verify a kernel signature, inspect module signing enforcement, and confirm that the kernel was loaded through the verified boot path.

## Title and Objective

This lab is called Linux Boot Integrity Lab. The objective is to understand the checks Linux performs after the firmware hands off to the bootloader. You will inspect kernel signature information, verify a signed kernel image, check whether module signature enforcement is active, and confirm that the boot used the verified path rather than a kexec load. All work is read-only in a disposable UEFI virtual machine.

The theory behind this lab is in [[Linux-Secure-Boot]], [[Kernel-Loading]], and [[Measured-Boot]]. It follows [[Secure-Boot-Verification-Lab]].

## Difficulty

Intermediate to advanced. You need shell skills and the UEFI concepts from the previous lab.

## Learning Outcomes

After you finish this lab you can:

1. Explain why firmware Secure Boot does not cover every Linux boot path.
2. Verify the signature of a kernel image with `sbverify`.
3. Check whether the kernel enforces signed modules and read the key ring.
4. Explain how `kexec` can bypass the firmware verification chain.
5. Describe how measured boot records the kernel and initramfs for later attestation.

## Prerequisites

- A UEFI Ubuntu 24.04 virtual machine named `bootintel-vm` with a snapshot named `bootintel-clean`.
- Secure Boot enabled and confirmed with [[Secure-Boot-Verification-Lab]].
- The `efitools`, `openssl`, and `sbsigntool` packages installed.
- The concept notes [[Kernel-Loading]] and [[Initramfs]].

## Required Tools

- One Ubuntu 24.04 LTS virtual machine, `bootintel-vm`, with Secure Boot enabled.
- The `sbsigntool` package providing `sbverify`.
- `openssl`, `journalctl`, and `grep`.
- Access to `/boot` and `/sys/kernel` inside the VM.
- Snapshot support in the hypervisor.

## Lab Environment

You work inside one Linux VM. The lab reads kernel images, signatures, and kernel parameters. It does not replace the kernel or load modules. Take the `bootintel-clean` snapshot before you begin.

The diagram shows where different verification mechanisms apply in the boot chain.

```mermaid
flowchart TD
    A["UEFI verifies shim and bootloader"] --> B["Bootloader loads kernel image"]
    B --> C["Bootloader verifies kernel signature"]
    C --> D["Kernel starts and enforces module signatures"]
    D --> E["Measured boot records components in TPM"]
    E --> F["User space extends the chain with integrity tools"]
```

The important point is that verification continues in stages, each with its own mechanism.

## Initial Configuration

Install the tools and record the running kernel.

```bash
# Purpose: install signature verification tools.
sudo apt update
sudo apt install -y sbsigntool openssl efitools

# Purpose: record the running kernel and boot mode.
uname -a
cat /proc/cmdline
mokutil --sb-state
```

`uname -a` prints the kernel version and build information. `/proc/cmdline` shows the parameters passed to the kernel at boot. `mokutil --sb-state` confirms that Secure Boot is active. These commands need `sudo` only for installation.

If the VM is not in UEFI mode with Secure Boot enabled, complete the verification lab first. If `sbsigntool` is missing, install it before continuing.

## Safety Requirements

> [!warning]+ Read-only verification
>
> Do not replace the kernel image, edit bootloader configuration, load unsigned modules, or invoke `kexec` in this lab. Do not change kernel command-line parameters. Work only in `bootintel-vm` and restore the snapshot if the VM fails to boot.

- Use only commands that print or verify existing files.
- Do not write to `/boot` or to EFI variables.
- Do not attempt to disable module signature enforcement to make a test pass.
- If the VM becomes unusable, restore the `bootintel-clean` snapshot.

## Step-by-Step Procedure

1. Install tools and record the boot state as shown above.
2. List the files in `/boot` and identify the kernel image and initramfs.
3. Use `sbverify --list` on the kernel image to check for an embedded signature.
4. Export the signing certificate from the `db` variable and verify the image with `sbverify --cert`.
5. Check whether module signature enforcement is active with `cat /sys/module/module/parameters/sig_enforce`.
6. List the trusted and blacklisted keys from `/proc/keys` or the key ring tools.
7. Read the kernel log for signature verification messages.
8. Determine whether this boot used kexec by inspecting the boot log and `systemd` output.
9. Explain how a measured boot record would capture the kernel and initramfs.
10. Confirm nothing changed and restore the snapshot.

## Commands and Scripts

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `sbverify --list /boot/vmlinuz-VERSION` | List signatures in a kernel image | `--list` prints digest and certificate | User | A signature block or `No signature found` |
| `sbverify --cert CERT.der /boot/vmlinuz-VERSION` | Verify the image against a certificate | `--cert` selects the certificate | User | `Signature verification ok` |
| `cat /sys/module/module/parameters/sig_enforce` | Check module signature enforcement | None | User | `Y` when enforcement is active |
| `journalctl -k | grep -i signature` | Read kernel signature messages | `-k` kernel log, `-i` ignore case | User | Lines about module or kernel signatures |
| `ls -l /boot` | List boot files | `-l` long format | User | `vmlinuz-...`, `initrd.img-...`, and configuration files |
| `cat /proc/cmdline` | Show kernel boot parameters | None | User | A single line of parameters |
| `grep -i tpm /sys/kernel/security/* 2>/dev/null` | Look for securityfs entries | `-i` ignore case | root | Entries if a TPM is present |
| `sudo cat /sys/kernel/security/ima/ascii_runtime_measurements` | Read IMA measurements | None | root | Measurement lines or a file-not-found error |

A small script records the integrity state. Save it as `~/boot-integrity-report.sh`.

```bash
#!/bin/bash
# Purpose: print a read-only summary of kernel and module verification state.
# Authorized lab use only, inside bootintel-vm.
set -euo pipefail
echo "Kernel: $(uname -r)"
echo "Secure Boot state: $(mokutil --sb-state 2>/dev/null)"
echo "Module signature enforcement:"
cat /sys/module/module/parameters/sig_enforce 2>/dev/null || echo "  parameter not present"
echo "Kernel command line:"
cat /proc/cmdline
echo "Boot files:"
ls -1 /boot | grep -E 'vmlinuz|initrd' || echo "  none found"
```

Run it with `bash ~/boot-integrity-report.sh`. This baseline lets you confirm that the lab changed nothing.

## Expected Output

Illustrative `sbverify --list` output for a signed Ubuntu kernel:

```text
signature 1
Image digest : sha256
Certificate subject: Canonical Ltd. Secure Boot Signing 2019
```

Illustrative verification result:

```text
Signature verification ok
```

Illustrative module enforcement value:

```text
Y
```

Illustrative `ls -1 /boot` excerpt:

```text
config-6.8.0-xx-generic
initrd.img-6.8.0-xx-generic
vmlinuz-6.8.0-xx-generic
```

Certificate names and version numbers are illustrative. Your VM will show the certificate and kernel version from its own distribution.

## Technical Explanation

Firmware Secure Boot verifies the shim and bootloader but does not itself verify the Linux kernel image unless the bootloader passes it through the same verification path. Most distributions sign the kernel image with the same signing infrastructure and have the bootloader verify it before transfer. The signature is embedded in the kernel image in a format that `sbverify` can read, so the same check can be reproduced in userspace.

After the kernel starts, it enforces module signatures when the `sig_enforce` parameter is enabled. Kernel modules are pieces of code loaded into the kernel at runtime. An attacker who can load an unsigned module gains kernel-level code execution, so requiring a signature from a trusted key ring prevents this. The key ring holds public keys built into the kernel or supplied by the firmware.

Measured boot is a different mechanism from Secure Boot. Secure Boot blocks untrusted code, while measured boot records hashes of boot components in the TPM's platform configuration registers. The records can later be quoted to show what was loaded. The kernel can extend measurements into the TPM through the Integrity Measurement Architecture, or IMA, which also measures files at runtime.

The `kexec` system call boots a new kernel directly from the running kernel without firmware involvement. This bypasses the firmware signature check, so Linux provides its own signature verification for kexec images. Auditing a system should check whether kexec is restricted to signed images when Secure Boot is active.

## Security Analysis

Boot integrity matters because a malicious kernel can defeat every control above it. If an attacker can replace the kernel image or load an unsigned module, they can hide processes, bypass access checks, and disable logging. Signed kernels and signed modules close the most direct path.

The audit checks in this lab answer three questions. First, did the boot use a verified loader and signed kernel? Second, is the kernel refusing unsigned modules? Third, is there a measured record of what was loaded? A "no" to the first two on a production system is a finding that needs investigation.

Attackers target the weak links. A vulnerable but correctly signed bootloader can be exploited, which is why revocation lists are updated. A permissive module setting allows rootkits. A kexec-based attack can load a kernel that was never checked by firmware. Detection uses boot logs, firmware state, and TPM quotes; see [[TPM-Status-Lab]].

Mitigation is to keep Secure Boot enabled, enforce module signatures, restrict kexec, apply firmware and bootloader updates, and monitor measurements. A limitation is that signature verification proves origin, not safety. A legitimately signed component can contain a vulnerability, so patching remains essential.

## Verification

- `sbverify --list` on the kernel image prints a signature block with a certificate subject.
- `sbverify --cert` with the matching certificate prints `Signature verification ok`.
- `/sys/module/module/parameters/sig_enforce` contains `Y`.
- `journalctl -k` shows no module signature rejection during a normal boot.
- `/proc/cmdline` matches the baseline recorded at the start.
- Running the report script at the end produces the same output as at the start.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `sbverify` reports no signature | The image is unsigned or the wrong file was chosen | Select the installed `vmlinuz-...` file in `/boot` |
| Verification fails even with a certificate | Certificate from the wrong database | Export the certificate that matches the signing subject from `db` |
| `sig_enforce` parameter is absent | Kernel compiled without module signature enforcement | Check the kernel configuration inside the VM and note the limitation |
| `sig_enforce` reads N | Enforcement disabled by a parameter | Report the finding; do not change it to make the lab pass |
| IMA measurement file is missing | IMA not enabled or policy not loaded | Note that measured boot is unavailable in this VM |
| The VM fails to boot | Boot files were altered | Restore the `bootintel-clean` snapshot from the hypervisor |

## Cleanup

1. Delete exported certificates with `rm -f` using the exact file names you created.
2. Delete the report script with `rm ~/boot-integrity-report.sh`.
3. Confirm the kernel command line and boot files are unchanged.
4. Power off `bootintel-vm` and restore the `bootintel-clean` snapshot.

## Review Questions

1. Why does firmware Secure Boot not by itself verify the Linux kernel image?
2. What does module signature enforcement protect against?
3. How does measured boot differ from Secure Boot?
4. Why is kexec relevant to a boot integrity audit?
5. What does a valid signature prove, and what does it not prove?

## References

- [Secure Boot and kernel module signing — Linux Kernel Organization](https://www.kernel.org/doc/html/latest/admin-guide/module-signing.html), current. Accessed 2026-11-25.
- [sbverify(1) — Linux man-pages project](https://man7.org/linux/man-pages/man1/sbverify.1.html), current. Accessed 2026-11-25.
- [Linux kernel documentation — Linux Kernel Organization](https://www.kernel.org/doc/html/latest/), current. Accessed 2026-11-25.
- [kexec(8) — Linux man-pages project](https://man7.org/linux/man-pages/man8/kexec.8.html), current. Accessed 2026-11-25.
- [UEFI Secure Boot — UEFI Forum](https://uefi.org/specs/UEFI/2.10/32_Secure_Boot_and_Driver_Signing.html), UEFI Specification 2.10. Accessed 2026-11-25.
- [Ubuntu kernel signing documentation — Canonical](https://documentation.ubuntu.com/server/), current. Accessed 2026-11-25.
