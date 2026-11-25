---
title: TPM Status Lab
aliases:
  - TPM Status Lab
  - TPM Inspection Lab
tags:
  - operating-system-security
  - boot-security
  - tpm
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# TPM Status Lab

> [!info]+ Key idea
>
> A Trusted Platform Module stores measurement hashes and cryptographic keys in hardware. This lab shows how to confirm that a TPM is present, read its version and platform configuration registers, and explain how those registers support measured boot and disk encryption.

## Title and Objective

This lab is called TPM Status Lab. The objective is to understand how Linux exposes a TPM and how to read its state without changing any key or register. You will check for the device, query the TPM version, read platform configuration registers, and run a simple quote-style operation in a disposable virtual machine. All steps are read-only or use a temporary test key that you delete.

The theory behind this lab is in [[TPM-2.0]], [[TPM-Architecture]], [[Platform-Configuration-Registers]], and [[TPM-Measurements]].

## Difficulty

Intermediate to advanced. You should understand basic cryptography terms and the boot chain from [[BIOS-UEFI-Inspection-Lab]].

## Learning Outcomes

After you finish this lab you can:

1. Explain what a TPM provides and how it differs from a normal key store.
2. Confirm whether a TPM is present and which version it implements.
3. Read platform configuration registers and explain how they change.
4. Describe how a TPM quote supports remote attestation.
5. Explain how disk encryption can seal a key to boot measurements.

## Prerequisites

- An Ubuntu 24.04 virtual machine named `tpm-vm` with a snapshot named `tpm-clean`.
- A virtual TPM 2.0 enabled in the hypervisor, such as a vTPM device.
- The `tpm2-tools` package installed.
- The concept notes [[TPM-2.0]] and [[Platform-Configuration-Registers]].

## Required Tools

- One Ubuntu 24.04 LTS virtual machine, `tpm-vm`, with a virtual TPM 2.0.
- The `tpm2-tools` package: `sudo apt install tpm2-tools`.
- `dmesg`, `ls`, and `grep` for device detection.
- Hypervisor support for a virtual TPM.
- Snapshot support in the hypervisor.

## Lab Environment

You work inside one Linux VM. The lab reads TPM state and creates only a temporary test object that is deleted in cleanup. Take the `tpm-clean` snapshot before you begin. No network access is needed.

The diagram shows how measurements flow into the TPM during boot.

```mermaid
flowchart TD
    A["Boot component measured"] --> B["Hash computed"]
    B --> C["Extend operation into a PCR"]
    C --> D["PCR now reflects the history of measurements"]
    D --> E["Quote signs the PCR values with a TPM key"]
    E --> F["Verifier compares the quote to known good values"]
```

The extend operation combines a new hash with the old register value, so a PCR records an ordered history rather than a single value.

## Initial Configuration

Install the tools and confirm that a TPM device exists.

```bash
# Purpose: install TPM 2.0 command line tools.
sudo apt update
sudo apt install -y tpm2-tools

# Purpose: detect TPM devices exposed by the kernel.
ls -l /dev/tpm* 2>/dev/null
dmesg | grep -i tpm | head -20

# Purpose: read the TPM version through the sysfs interface.
cat /sys/class/tpm/tpm0/device/description 2>/dev/null
```

`ls -l /dev/tpm*` lists device nodes such as `/dev/tpm0` and `/dev/tpmrm0`. `dmesg | grep -i tpm` shows kernel messages about the TPM driver. The sysfs description often names the manufacturer. These reads need no privilege; installation needs `sudo`.

If no device node appears, enable a virtual TPM in the hypervisor and reboot. If `tpm2-tools` is missing, install it. Some systems require a reboot after adding a vTPM.

## Safety Requirements

> [!warning]+ Read-only TPM operation
>
> Do not clear the TPM, change ownership, or modify the owner, endorsement, or lockout hierarchies. Do not write to platform configuration registers; they are designed to be extended only by the boot process. Create only one temporary test object in the VM and delete it during cleanup. Work only inside `tpm-vm`.

- Do not run `tpm2_clear`, `tpm2_changeauth`, or any command that alters hierarchy state.
- Do not extend PCRs manually as part of this lab.
- Do not export or share real keys.
- If the VM reports no TPM, stop and enable a virtual TPM rather than skipping the checks.

## Step-by-Step Procedure

1. Install tools and detect the TPM device as shown above.
2. Read the TPM version with `tpm2_getcap`.
3. List the available PCRs and their current values with `tpm2_pcrread`.
4. Save a baseline of the PCR values for comparison.
5. Read the algorithms and commands supported by the TPM.
6. Create a temporary primary key in the owner hierarchy under a test context, without changing hierarchy authorisation.
7. Read the key handle and explain why the key is bound to the TPM.
8. Flush the temporary handle so no resident object remains.
9. Explain how a quote would use a key and the PCR values.
10. Delete all temporary files and restore the snapshot.

## Commands and Scripts

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `tpm2_getcap properties-fixed` | Read fixed TPM properties | `properties-fixed` selects the group | User with device access | Manufacturer, vendor string, and specification version |
| `tpm2_getcap algorithms` | List supported algorithms | `algorithms` selects the group | User with device access | A list such as `RSA`, `ECC`, `SHA256` |
| `tpm2_getcap commands` | List supported TPM commands | `commands` selects the group | User with device access | A list of command names |
| `tpm2_pcrread` | Print all platform configuration registers | `-o FILE` writes values to a file | User with device access | Indexed hash values for each PCR |
| `tpm2_pcrread sha256:0,1,2` | Print selected PCRs | `sha256:0,1,2` selects banks and indices | User with device access | Three hash values |
| `tpm2_createprimary -C o -c ctx.out` | Create a primary key in the owner hierarchy | `-C o` owner hierarchy, `-c` context file | User with device access | No output; writes a context file |
| `tpm2_flushcontext ctx.out` | Remove a transient object | Takes a context file or handle | User with device access | No output |
| `ls -l /dev/tpmrm0` | Check the resource manager device | None | User | A character device node or an error if absent |

A short script collects a read-only TPM report. Save it as `~/tpm-report.sh`.

```bash
#!/bin/bash
# Purpose: print a read-only summary of TPM properties and PCRs.
# Authorized lab use only, inside tpm-vm.
set -euo pipefail
echo "Device nodes:"
ls -l /dev/tpm* 2>/dev/null || echo "  none"
echo "Fixed properties:"
tpm2_getcap properties-fixed 2>/dev/null | head -20 || echo "  TPM not accessible"
echo "Selected PCR values:"
tpm2_pcrread sha256:0,1,2 2>/dev/null || echo "  PCRs not readable"
```

Run it with `bash ~/tpm-report.sh`. The resource manager device `/dev/tpmrm0` is preferred because it handles multiple users.

## Expected Output

Illustrative device listing:

```text
crw-rw---- 1 root tss 10, 223 Nov 25 12:00 /dev/tpm0
crw-rw---- 1 root tss 10, 224 Nov 25 12:00 /dev/tpmrm0
```

Illustrative `tpm2_getcap properties-fixed` excerpt:

```text
TPM2_PT_VENDOR_STRING_1:
  value: "Microsoft"
TPM2_PT_FIRMWARE_VERSION_1:
  value: 0x00000001
```

Illustrative `tpm2_pcrread sha256:0,1,2` excerpt:

```text
  sha256:
    0 : 0x3D458CFE55CC03EA76FEE641C7E3C28472CD98B89FFD67A2030624A532BACEB5
    1 : 0x71450C5B8D3A75E1D8B8F9E0F3C5A1D2E4F60718293A4B5C6D7E8F9012345678
    2 : 0x0000000000000000000000000000000000000000000000000000000000000000
```

Illustrative createprimary result is a context file with no standard output. All values here are illustrative. PCR values depend on the firmware and boot components and will differ in your VM.

## Technical Explanation

A TPM is a dedicated secure processor. It provides three main services: a secure key store, a random number generator, and measurement registers called platform configuration registers. Keys created inside a TPM are bound to that hardware, so they cannot be copied as plain data to another machine.

A PCR is a hash accumulator. The extend operation computes a new value from the old PCR contents and a new measurement, typically `PCR = SHA256(PCR || measurement)`. This creates an ordered history. To reset a PCR you must reset the platform, which prevents software from hiding earlier measurements. During measured boot, firmware and the bootloader extend hashes of each component into specific PCRs.

A quote is a signed statement of selected PCR values. The TPM signs the values with a key whose public part is known to a verifier. The verifier compares the values to a known-good set and decides whether the boot state is trusted. This is remote attestation, covered in [[TPM-Attestation]].

Disk encryption can use a TPM to seal a key. The key is released only when the PCR values match the expected boot state. If the bootloader or firmware is changed, the key stays sealed and the disk cannot be unlocked automatically. This is the basis of TPM-backed BitLocker, which you inspect in [[BitLocker-Inspection-Lab]].

The resource manager device `/dev/tpmrm0` manages transient objects and lets multiple processes share the TPM. Using `/dev/tpm0` directly requires careful handle management.

## Security Analysis

A TPM shifts trust from software to hardware. Even if an attacker controls the operating system, they cannot forge a quote that reflects a different boot state, because the signing key never leaves the TPM. This makes the TPM valuable for attestation and for protecting encryption keys against offline attacks.

The main limitation is that a TPM records what was loaded, not whether it was safe. A signed but vulnerable bootloader will still produce a measurement that matches the known-good value if the known-good value is not updated. Attestation also needs a verifier and a policy; a quote with no comparison has little value.

Attacks against TPM-backed systems often target the interfaces around the chip, not the chip itself. An attacker may capture the communication between firmware and the TPM, or modify early boot components and relock the measurement. Physical access and DMA-capable devices are relevant threats. Firmware updates and Secure Boot reduce these risks.

Detection uses PCR baselines and attestation results. A change in a PCR after a routine reboot deserves investigation. Key creation or clearing events in TPM logs are also significant. Mitigation is to protect physical access, keep firmware current, and combine the TPM with Secure Boot rather than treating it as a standalone defence.

## Verification

- `/dev/tpm0` or `/dev/tpmrm0` exists in the VM.
- `tpm2_getcap properties-fixed` returns a vendor string and a firmware version.
- `tpm2_pcrread` prints hash values for multiple PCR indices.
- The PCR baseline saved at the start matches a second read after the temporary key operations.
- `tpm2_flushcontext` removes the transient object, and no context file remains after cleanup.
- No hierarchy-changing command was used at any point.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No TPM device node | Virtual TPM not enabled | Add a vTPM in the hypervisor and reboot the VM |
| `tpm2_getcap` reports access denied | User not in the `tss` group | Run with `sudo` inside the VM or add the user to `tss` |
| PCRs read as all zeros | Firmware did not extend measurements | Check the virtual firmware support and note the limitation |
| `tpm2_createprimary` fails | Hierarchy auth changed or TPM locked | Do not clear the TPM; restore the snapshot instead |
| `tpm2_flushcontext` reports an error | Handle already flushed | Ignore if the handle is gone and confirm no context file remains |
| `tpm2-tools` commands are unknown | Package not installed | Install `tpm2-tools` and recheck the version |

## Cleanup

1. Flush any transient object with `tpm2_flushcontext` using the context file you created.
2. Delete the context file and the PCR baseline with `rm -f` using exact names.
3. Delete the report script with `rm ~/tpm-report.sh`.
4. Confirm the PCR values still match the baseline.
5. Power off `tpm-vm` and restore the `tpm-clean` snapshot.

## Review Questions

1. What three main services does a TPM provide?
2. Why does the extend operation create an ordered history rather than a single hash?
3. How does a quote support remote attestation?
4. How can a TPM seal a disk encryption key to the boot state?
5. What is a key limitation of relying on measured boot alone?

## References

- [TPM 2.0 Library Specification — Trusted Computing Group](https://trustedcomputinggroup.org/resource/tpm-library-specification/), version 2.0. Accessed 2026-11-25.
- [TPM 2.0 Tools documentation — tpm2-tools Project](https://tpm2-tools.readthedocs.io/), current. Accessed 2026-11-25.
- [tpm2_pcrread(1) — Linux man-pages project](https://man7.org/linux/man-pages/man1/tpm2_pcrread.1.html), current. Accessed 2026-11-25.
- [Linux TPM documentation — Linux Kernel Organization](https://www.kernel.org/doc/html/latest/security/tpm/), current. Accessed 2026-11-25.
- [TCG Attestation — Trusted Computing Group](https://trustedcomputinggroup.org/resource/attestation/), current. Accessed 2026-11-25.
- [NIST SP 800-193, Platform Firmware Resiliency Guidelines — NIST](https://doi.org/10.6028/NIST.SP.800-193), 2018. Accessed 2026-11-25.
