---
title: Boot Failure Troubleshooting
aliases:
  - Boot Failure Lab
  - Boot Chain Diagnostics Exercise
tags:
  - operating-system-security
  - troubleshooting
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Boot Failure Troubleshooting

> [!info]+ Key idea
>
> Boot failures are diagnosed by locating the broken link in the chain from firmware to kernel to user space. In this lab you break a bootloader inside a disposable VM, observe the failure, and repair it from a recovery environment, then explain each stage of the boot chain.

## Title and Objective

This lab is titled "Diagnosing and repairing boot failures". Its objective is to practice a stage-by-stage method without risking a real machine. You will simulate one common failure in a Linux VM and one in a Windows VM, record the symptom, and restore boot using recovery tools.

By the end of this lab you will be able to:

1. Map symptoms to stages of the UEFI and legacy BIOS boot chains.
2. Diagnose a missing or damaged boot loader file.
3. Use a live environment to repair a Linux bootloader in a VM.
4. Use Windows recovery commands to rebuild boot configuration data.
5. Explain why snapshots make destructive experiments safe.

The theory behind this lab is in [[Computer-Startup-Process]], [[UEFI]], [[Linux-Boot-Process]], [[Windows-Boot-Process]], and [[Secure-Boot-Troubleshooting]].

## Difficulty

Advanced. The lab deliberately breaks boot in a VM, so snapshot discipline is essential.

## Learning Outcomes

After this lab you can follow a structured boot diagnostic path, choose the correct recovery tool for the firmware and operating system, and explain the difference between a firmware problem, a loader problem, and a kernel problem.

## Prerequisites

- An Ubuntu 24.04 LTS VM and a Windows 11 or Server 2022 evaluation VM.
- Hypervisor snapshot support and installation media or recovery images for both VMs.
- Completion of [[Secure-Boot-Verification-Lab]] in Chapter 7 is helpful.
- Familiarity with basic disk and partition concepts.

## Required Tools

| Platform | Tool | Purpose |
|---|---|---|
| Both | Hypervisor snapshots | Rollback after intentional damage |
| Linux | Live USB or installer ISO | Provide a recovery shell |
| Linux | `grub-install`, `efibootmgr`, `chroot` | Reinstall the bootloader |
| Windows | Windows Recovery Environment | Provide startup repair and a command prompt |
| Windows | `bcdedit`, `bootrec`, `bcdboot` | Rebuild boot configuration |

All tools are standard in installation media. No third-party recovery tool is required.

## Lab Environment

> [!warning+] Destructive experiment in VMs only
>
> Take verified snapshots named `bootfix-linux-clean` and `bootfix-win-clean` before starting. Confirm you can restore each snapshot before breaking anything. Never perform these steps on the host or on a machine that holds data you need. All output shown is illustrative and was not generated in the writing environment; device names and identifiers will differ.

## Initial Configuration

Prepare and verify the rollback path:

```bash
# Purpose: confirm Linux firmware mode and EFI partition before any change.
[ -d /sys/firmware/efi ] && echo "UEFI mode" || echo "BIOS mode"
lsblk -f
sudo efibootmgr -v
```

```powershell
# Purpose: confirm Windows firmware mode and current boot configuration.
Confirm-SecureBootUEFI
bcdedit /enum {current}
Get-Partition | Select-Object DriveLetter, Type, Size
```

Write down the original boot entries and partition layout so you can compare after repair.

## Safety Requirements

- Verify snapshots before each destructive step.
- Use only VMs created for this lab.
- Do not modify the host firmware or host boot configuration.
- Do not store important data inside the lab VMs.
- If a repair fails twice, restore the snapshot and document the failed attempt rather than guessing further.

## Step-by-Step Procedure

1. Record the boot mode and boot entries for both VMs.
2. In the Linux VM, rename the EFI bootloader file in the EFI system partition and reboot.
3. Record the firmware or loader message you see.
4. Boot from the installation media into a live session.
5. Mount the EFI system partition and the root filesystem, then reinstall the bootloader with `grub-install`.
6. Reboot and confirm the VM starts normally.
7. In the Windows VM, rename the BCD store in the EFI system partition and reboot.
8. Record the error message shown by the firmware or Windows boot manager.
9. Boot into Windows Recovery Environment and rebuild the store with `bcdboot`.
10. Reboot and confirm Windows starts, then restore the snapshots.

## Commands and Scripts

Linux repair from a live session. Adjust device names to match `lsblk -f` output in your VM.

```bash
# Purpose: identify the EFI and root partitions from the live environment.
lsblk -f
sudo mkdir -p /mnt/root /mnt/root/boot/efi

# Purpose: mount the root filesystem and EFI system partition.
sudo mount /dev/sda2 /mnt/root
sudo mount /dev/sda1 /mnt/root/boot/efi

# Purpose: prepare chroot mounts and reinstall GRUB.
sudo mount --bind /dev /mnt/root/dev
sudo mount --bind /proc /mnt/root/proc
sudo mount --bind /sys /mnt/root/sys
sudo chroot /mnt/root /bin/bash -c 'grub-install /dev/sda && update-grub'

# Purpose: leave the chroot and reboot into the repaired system.
exit
sudo umount /mnt/root/boot/efi /mnt/root/dev /mnt/root/proc /mnt/root/sys /mnt/root
sudo reboot
```

Windows repair from the Recovery Environment command prompt:

```powershell
# Purpose: identify the Windows partition and EFI partition.
diskpart
# Inside diskpart: list volume, then note the FAT32 EFI volume and Windows volume.
# exit

# Purpose: assign a temporary letter to the EFI partition if needed.
# Assume S: is the EFI partition after assignment in diskpart.

# Purpose: rebuild the boot configuration files.
bcdboot C:\Windows /s S: /f UEFI

# Purpose: confirm the rebuilt store is readable.
bcdedit /store S:\EFI\Microsoft\Boot\BCD /enum {current}
```

## Expected Output

Illustrative Linux symptom after renaming the loader:

```text
GNU GRUB version 2.12
Minimal BASH-like line editing is supported.
grub>
```

A GRUB prompt means the firmware found the boot medium but the loader configuration could not be read. Another common symptom is a firmware message such as "No bootable device".

Illustrative repair output:

```text
Installing for x86_64-efi platform.
Installation finished. No error reported.
Generating grub configuration file ...
Found linux image: /boot/vmlinuz-6.8.0-generic
Done
```

Illustrative Windows symptom:

```text
Bootmgr is missing. Press Ctrl+Alt+Del to restart.
```

Some UEFI systems instead show the firmware boot menu or report that no boot device was found.

Illustrative `bcdboot` output:

```text
Boot files successfully created.
```

All device names, version strings, and messages are examples. Your firmware may present different text.

## Technical Explanation

The boot chain has several stages. Firmware runs first and initialises hardware. UEFI firmware reads boot entries from non-volatile variables and loads an EFI application from the EFI system partition. Legacy BIOS instead reads the master boot record and transfers control to a bootloader. The bootloader loads the kernel and initial RAM filesystem, then the kernel mounts the root filesystem and starts user-space services.

Secure Boot adds signature verification before the firmware runs an EFI application. Measured boot records hashes in TPM platform configuration registers. If a bootloader file is missing, the firmware cannot load it and falls back to another entry or reports no bootable device. If the file is present but its configuration is broken, the loader may start and then fail to find a kernel.

A staged diagnosis works from the outside in. First check firmware settings and boot order. Then check that the EFI system partition is present and contains the expected loader. Then check the loader configuration. Finally check the kernel and initial RAM filesystem. The lab simulates the second stage, which is why recovery media and a chroot are sufficient.

```mermaid
flowchart TD
    A["Firmware initialises hardware"] --> B{"Boot entry found?"}
    B -->|"no"| C["No bootable device message"]
    B -->|"yes"| D{"Loader file present?"}
    D -->|"no"| E["Fallback prompt or error"]
    D -->|"yes"| F["Loader reads configuration"]
    F --> G{"Kernel found?"}
    G -->|"no"| H["Loader error"]
    G -->|"yes"| I["Kernel starts user space"]
```

## Security Analysis

Boot integrity matters because malware that runs before the operating system can bypass its defences. Bootkits and rootkits target this stage. Secure Boot reduces the risk by requiring signed EFI applications. Measured boot can detect changes through attestation. Bootloader tampering is a high-severity finding because it undermines every later control.

Recovery procedures are also a security concern. Booting from external media and mounting the installed filesystem gives full access to its data. Recovery environments should be trusted media, and forensic cases should avoid writing to evidence disks. In this lab the disks contain only generated test data, so repair is safe.

Operational lessons include keeping recovery media current, documenting the boot layout, and verifying backups before a failure. A snapshot is the fastest rollback in a VM, but a physical device needs tested recovery media and a known-good configuration record.

## Verification

- Original boot entries and partition layouts are recorded.
- The intentional failure produces a predictable boot symptom.
- The Linux VM boots normally after `grub-install` and `update-grub`.
- The Windows VM boots normally after `bcdboot`.
- `efibootmgr -v` and `bcdedit /enum` show valid entries after repair.
- Both VMs are restored to their clean snapshots.
- No host boot setting was changed.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Cannot boot from installation media | Boot order or secure boot policy | Change the VM boot order or disable secure boot inside the VM only |
| `grub-install` cannot find the EFI directory | Wrong mount point for the EFI partition | Confirm with `lsblk -f` and mount it at `/boot/efi` under the chroot |
| `chroot` fails with a shell error | Architecture mismatch or missing bind mounts | Repeat the bind mounts and use the correct live image |
| `bcdboot` reports access denied | Recovery command prompt not elevated | Use the Advanced options command prompt in Windows Recovery |
| Windows still fails after `bcdboot` | Firmware boot entry missing | Add an entry with `bcdedit /fw` settings or use firmware boot menu inside the VM |
| Repair loop repeats | Snapshot was not clean | Stop and restore the verified clean snapshot |

## Cleanup

1. Confirm both VMs boot normally after repair.
2. Shut down both VMs and restore the `bootfix-linux-clean` and `bootfix-win-clean` snapshots.
3. Remove any recovery ISO files that were added only for the lab.
4. Keep a written timeline of symptom, diagnosis, action, and result for assessment.

## Review Questions

1. What is the role of the EFI system partition?
2. Which stage fails when the firmware reports no bootable device?
3. Why does a missing loader file produce a different symptom from a bad loader configuration?
4. How does Secure Boot change the boot chain?
5. Why is recovery media a security consideration?
6. What is the value of a staged diagnostic method?

## References

- [UEFI Specifications — UEFI Forum](https://uefi.org/specifications) — UEFI Forum, current. Accessed 2026-11-25.
- [GRUB manual — GNU](https://www.gnu.org/software/grub/manual/grub/) — GNU Project, current. Accessed 2026-11-25.
- [bcdboot — Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bcdboot) — Microsoft, current. Accessed 2026-11-25.
- [bootrec — Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bootrec) — Microsoft, current. Accessed 2026-11-25.
- [Windows Boot Configuration Data — Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bcdedit) — Microsoft, current. Accessed 2026-11-25.
- [Linux boot process — kernel documentation](https://www.kernel.org/doc/html/latest/admin-guide/) — Linux Kernel Organization, current. Accessed 2026-11-25.
- [NIST SP 800-147: BIOS Protection Guidelines](https://doi.org/10.6028/NIST.SP.800-147) — NIST, 2011. Accessed 2026-11-25.
