---
title: Secure Boot Verification Lab
aliases:
  - Secure Boot Verification Lab
  - UEFI Secure Boot State Lab
tags:
  - operating-system-security
  - boot-security
  - uefi
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Secure Boot Verification Lab

> [!info]+ Key idea
>
> Secure Boot makes firmware verify the signature of each EFI application before it runs. This lab shows how to confirm that Secure Boot is active, how to read the signing keys and databases, and how to check that the kernel accepted the chain of trust.

## Title and Objective

This lab is called Secure Boot Verification Lab. The objective is to verify the state of UEFI Secure Boot in a disposable Linux virtual machine. You will query firmware variables, read the signature databases with `sbverify` and `efitools`, confirm the kernel's view of Secure Boot, and inspect the certificate that signed the boot loader. All steps are read-only.

The theory behind this lab is in [[Secure-Boot-Architecture]], [[UEFI-Secure-Boot-Keys]], and [[Signature-Verification]].

## Difficulty

Intermediate. You should understand UEFI basics from [[BIOS-UEFI-Inspection-Lab]].

## Learning Outcomes

After you finish this lab you can:

1. Explain how Secure Boot validates the boot chain with public-key signatures.
2. Check whether Secure Boot is active and whether it is in setup or user mode.
3. List the contents of the signature databases with `sbexport` or `efitools`.
4. Verify the signature of an EFI application from the ESP.
5. Explain the roles of the platform key, key exchange key, and signature database.

## Prerequisites

- A UEFI Ubuntu 24.04 virtual machine named `secureboot-vm` with a snapshot named `secureboot-clean`.
- Secure Boot enabled in the VM firmware settings.
- The `efitools`, `openssl`, and `mokutil` packages installed.
- The concept notes [[UEFI]] and [[Secure-Boot-Architecture]].

## Required Tools

- One Ubuntu 24.04 LTS virtual machine, `secureboot-vm`, with Secure Boot enabled.
- The `efitools` package providing `sbexport` and `sbverify`.
- The `mokutil` tool for reading Secure Boot state.
- `openssl` for reading certificates.
- Hypervisor support for UEFI Secure Boot, if available.

## Lab Environment

You work inside one Linux VM. All commands read firmware variables and files on the EFI System Partition. You do not enroll, delete, or change any key. Take the `secureboot-clean` snapshot before you begin.

The diagram shows the signature check performed by the firmware.

```mermaid
flowchart TD
    A["Firmware loads an EFI application"] --> B["Read the embedded signature"]
    B --> C["Look up the signing certificate in db"]
    C --> D["Signature valid"]
    C --> E["Signature missing in db"]
    D --> F["Check dbx revocation list"]
    F --> G["Run the application"]
    E --> H["Boot rejected"]
```

The revocation list `dbx` can block a certificate even if the signing key is in `db`. This matters when old boot loaders have known vulnerabilities.

## Initial Configuration

Install the tools and confirm that the firmware interface is UEFI.

```bash
# Purpose: install signature and Secure Boot inspection tools.
sudo apt update
sudo apt install -y efitools openssl mokutil

# Purpose: confirm the firmware interface exists.
test -d /sys/firmware/efi && echo "UEFI available" || echo "UEFI not available"

# Purpose: ask the firmware whether Secure Boot is active.
mokutil --sb-state
```

`efitools` provides utilities for working with UEFI signature variables. `mokutil --sb-state` reports whether Secure Boot is enabled. `test -d` checks for the sysfs EFI directory. These commands need `sudo` for installation; reading state needs no privilege.

If the VM was created without UEFI, enable UEFI and Secure Boot in the hypervisor before continuing. If `mokutil` reports that Secure Boot is disabled, check the firmware setting and reboot.

## Safety Requirements

> [!warning]+ Read-only key inspection
>
> Do not enroll keys, toggle Secure Boot, or write EFI variables in this lab. Do not run `mokutil --enable`, `--disable`, `--import`, or `--delete`. Do not modify files under `/boot/efi`. Work only in `secureboot-vm` and restore the snapshot if anything unexpected happens.

- Use only commands that print state or export keys to your home directory.
- Do not copy private keys into the VM or elsewhere.
- Do not disable Secure Boot to make a failing check pass.
- If the VM fails to boot, restore the `secureboot-clean` snapshot from the hypervisor.

## Step-by-Step Procedure

1. Install tools and confirm Secure Boot state as shown above.
2. Read the kernel's view of Secure Boot from the kernel log and sysfs.
3. Export the signature databases `db`, `dbx`, and the key variables with `sbexport` or the sysfs files.
4. Inspect the exported variables with `openssl` and note the certificate subjects.
5. List the files on the EFI System Partition and locate the signed loader.
6. Verify the loader's signature with `sbverify` using the exported certificate.
7. Explain what would happen if the loader were changed and its signature no longer matched.
8. Record the boot mode and confirm it is user mode rather than setup mode.
9. Compare the first and last state readings to confirm you changed nothing.
10. Power off the VM and restore the snapshot.

## Commands and Scripts

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `mokutil --sb-state` | Report Secure Boot state | `--sb-state` prints enabled or disabled | User | `SecureBoot enabled` or `disabled` |
| `ls /sys/firmware/efi/efivars/` | List EFI variables | None | root for full access | Files such as `db-...`, `dbx-...`, `PK-...`, `KEK-...`, `SetupMode-...` |
| `od -An -t u1 /sys/firmware/efi/efivars/SetupMode-*` | Read setup mode value | `-t u1` prints unsigned bytes | root | `0` for user mode, `1` for setup mode |
| `sbexport --db db.esl` | Export the `db` signature database | `--db` selects the variable | root | A binary file in the current directory |
| `sbverify --list FILE.efi` | List signatures in an EFI application | `--list` prints signature info | User | Certificate subject and checksum |
| `sbverify --cert CERT.der FILE.efi` | Verify a signature with a certificate | `--cert` selects the certificate file | User | `Signature verification ok` or a failure message |
| `openssl x509 -in CERT.pem -noout -subject` | Show a certificate subject | `-in` input, `-noout` skips the certificate body | User | A subject line such as `CN=Microsoft Windows Production PCA` |
| `find /boot/efi -name '*.efi'` | Find EFI applications on the ESP | `-name` matches a pattern | root | Paths such as `shimx64.efi` and `grubx64.efi` |
| `dmesg | grep -i secureboot` | Read kernel Secure Boot messages | `-i` ignores case | User | A line confirming Secure Boot is active |

A small script gathers the state in one place. Save it as `~/secureboot-report.sh`.

```bash
#!/bin/bash
# Purpose: print a read-only Secure Boot state summary.
# Authorized lab use only, inside secureboot-vm.
set -euo pipefail
echo "Firmware interface:"
test -d /sys/firmware/efi && echo "  UEFI" || echo "  Legacy BIOS"
echo "Secure Boot state:"
mokutil --sb-state
echo "Kernel log references:"
dmesg 2>/dev/null | grep -i secureboot || echo "  none visible to this user"
echo "SetupMode value (0 means user mode):"
sudo od -An -t u1 /sys/firmware/efi/efivars/SetupMode-* 2>/dev/null || echo "  variable not readable"
```

Run it with `bash ~/secureboot-report.sh`. The SetupMode value of 0 means the firmware is in user mode and enforces the configured keys.

## Expected Output

Illustrative `mokutil --sb-state` output:

```text
SecureBoot enabled
```

Illustrative SetupMode output:

```text
   0
```

Illustrative `sbverify --list` output for a shim loader:

```text
signature 1
Image digest : sha256
Certificate subject: CN=Microsoft Corporation UEFI CA 2011
```

Illustrative `sbverify --cert` result:

```text
Signature verification ok
```

Illustrative `dmesg` excerpt:

```text
Secure Boot enabled
```

Certificate names, digests, and paths in this output are illustrative. Different distributions and firmware use different certificates. Treat the values as examples and confirm your own.

## Technical Explanation

UEFI Secure Boot uses public-key cryptography. The firmware stores a platform key, or PK, which establishes ownership. A key exchange key, or KEK, signs changes to the signature databases. The `db` database holds certificates and hashes of allowed EFI applications, and `dbx` holds revoked ones. When the firmware loads an EFI application, it verifies the digital signature with a public key from `db` and checks that the image is not listed in `dbx`. Only then does it run the application.

There are two firmware modes. In setup mode, no platform key is enrolled and the firmware does not enforce signatures. In user mode, a platform key is enrolled and signatures are checked. Reading SetupMode from sysfs tells you which mode is active. The value 0 means user mode, so the policy is enforced.

The kernel exposes the state through `/sys/firmware/efi/efivars` and prints a Secure Boot message at boot. Tools such as `mokutil` and `sbverify` read those variables. `sbverify` checks the signature stored in the PE/COFF image of the EFI application against a certificate you supply, which reproduces the firmware check in userspace.

The boot chain on Ubuntu typically starts with a signed shim loader, which then loads the signed GRUB bootloader, which loads the kernel. Each stage verifies the next. If the kernel is loaded with `kexec` outside this chain, its signature is not checked by firmware, so additional kernel checks matter. This is covered in [[Linux-Boot-Integrity-Lab]].

## Security Analysis

Secure Boot protects against bootkits that replace the bootloader or inject code before the operating system loads. It is a root-of-trust mechanism. Without it, an attacker with administrative rights or physical access can modify the ESP and gain control of every later stage, including the kernel.

The strength of Secure Boot depends on key management. A firmware with no platform key is in setup mode and offers no protection. A `db` that trusts many certificates widens the set of accepted loaders. A compromised or obsolete loader must be added to `dbx` so the firmware refuses it. An audit should record the keys in `db` and `dbx` and alert on changes.

Detection uses the firmware variables and the kernel log. A transition from user mode to setup mode is a serious signal. Unexpected entries in `db` or `dbx` indicate an attempt to change trust. Centralised logging of boot state helps spot tampering across a fleet.

Mitigation is to keep Secure Boot enabled, protect firmware with a password, apply firmware updates, and monitor the signature databases. Limitations include the fact that Secure Boot does not validate the kernel after `kexec`, does not protect against a compromised signed loader, and depends on firmware correctness. It is one link in the chain, not a complete defence.

## Verification

- `mokutil --sb-state` reports SecureBoot enabled.
- The SetupMode variable reads 0, confirming user mode.
- `dmesg` contains a line confirming Secure Boot is active.
- `sbverify --list` on a loader from the ESP prints a signature and certificate subject.
- `sbverify --cert` reports `Signature verification ok` when given the matching certificate.
- Reading the state again at the end gives the same result as the start.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `mokutil` reports Secure Boot disabled | Firmware setting is off or VM lacks support | Enable Secure Boot in the VM settings and reboot |
| SetupMode reads 1 | No platform key is enrolled | This VM is not enforcing; use a VM with keys enrolled for this lab |
| `sbverify` reports no signature | The file is not a signed EFI application | Pick a `.efi` file from the ESP such as the shim loader |
| EFI variables are not readable | Permissions or kernel configuration | Use `sudo` and confirm `/sys/firmware/efi` exists |
| The certificate does not match | The loader was signed by a different certificate | Export the correct certificate from `db` and try again |
| The VM fails to boot | Firmware settings were changed outside the lab | Restore the `secureboot-clean` snapshot |

## Cleanup

1. Delete exported files from your home directory by name, for example `rm -f ~/db.esl ~/dbx.esl ~/db.cer ~/dbx.cer`. Use only the exact names you created.
2. Delete the report script with `rm ~/secureboot-report.sh`.
3. Confirm `mokutil --sb-state` is unchanged.
4. Power off `secureboot-vm` and restore the `secureboot-clean` snapshot.

## Review Questions

1. What is the role of the platform key, the key exchange key, `db`, and `dbx`?
2. Why does setup mode provide no signature enforcement?
3. How does `sbverify` reproduce the firmware check in userspace?
4. Why can a valid signature still be rejected at boot?
5. Give one limitation of Secure Boot as a boot defence.

## References

- [UEFI Secure Boot — UEFI Forum](https://uefi.org/specs/UEFI/2.10/32_Secure_Boot_and_Driver_Signing.html), UEFI Specification 2.10. Accessed 2026-11-25.
- [efitools — Linux Kernel Organization](https://www.kernel.org/pub/linux/kernel/people/jejb/efitools/), current. Accessed 2026-11-25.
- [mokutil(1) — Linux man-pages project](https://man7.org/linux/man-pages/man1/mokutil.1.html), current. Accessed 2026-11-25.
- [sbverify(1) — Linux man-pages project](https://man7.org/linux/man-pages/man1/sbverify.1.html), current. Accessed 2026-11-25.
- [Ubuntu Secure Boot documentation — Canonical](https://documentation.ubuntu.com/server/how-to/security/secure-boot/), current. Accessed 2026-11-25.
- [NIST SP 800-147B, BIOS Protection Guidelines — NIST](https://doi.org/10.6028/NIST.SP.800-147B), 2018. Accessed 2026-11-25.
- [Microsoft UEFI CA signing information — Microsoft Learn](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/windows-and-uefi-signing), current. Accessed 2026-11-25.
