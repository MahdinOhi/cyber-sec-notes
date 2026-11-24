---
title: GRUB
aliases:
  - GRand Unified Bootloader
  - grub2
tags:
  - linux
  - boot
  - bootloader
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# GRUB

> [!info]+ Key idea
>
> GRUB is the bootloader used by most Linux distributions. It presents a menu of boot options, passes parameters to the kernel, and loads the kernel image and initial RAM filesystem from disk into memory.

## What GRUB does

GRUB, short for GRand Unified Bootloader, occupies the step between firmware and the kernel in the boot sequence described in [[Linux-Boot-Process]]. Its tasks are to find bootable kernels, present a menu so the user can choose one, supply kernel parameters, load the chosen kernel and initramfs into memory, and jump to the kernel entry point.

Most systems use GRUB 2, a rewrite of the original GRUB. The name `grub2` appears in package names on some distributions, while the installed command may simply be `grub-install`. This note assumes GRUB 2 with UEFI on an x86-64 lab VM, and notes where BIOS differs.

## Bootloader stages

On UEFI systems, firmware loads an EFI application directly, so GRUB does not need the multi-stage boot process that BIOS required. On legacy BIOS systems, the first 446 bytes of the disk contain a tiny stage-one loader whose only job is to load a larger stage from the following sectors. That larger stage then reads the GRUB configuration and presents the menu.

UEFI installs place the GRUB EFI file in the EFI System Partition, typically mounted at `/boot/efi`. The boot entry is stored in firmware variables and can be listed with `efibootmgr`. BIOS installs write a stage to the disk's master boot record or a partition's boot sector.

## Configuration files

GRUB's configuration is split between files that administrators edit and a generated file that GRUB reads at boot.

- `/etc/default/grub` contains global settings such as the default menu entry, timeout, and kernel parameters in `GRUB_CMDLINE_LINUX_DEFAULT`.
- Files under `/etc/grub.d/` are scripts that generate menu entries, including the script that scans installed kernels.
- `/boot/grub/grub.cfg` or `/boot/efi/EFI/<distro>/grub.cfg` is the generated configuration that GRUB actually reads. It should not be edited directly because regeneration overwrites changes.

After editing the settings, regenerate the configuration with `update-grub` on Debian family systems or `grub2-mkconfig` on Fedora family systems. Installing a new kernel normally triggers this automatically.

```bash
# Show the current default settings
cat /etc/default/grub 2>/dev/null | head -n 25

# Show the generated menu entries
grep -E '^menuentry' /boot/grub/grub.cfg 2>/dev/null | head -n 10

# Show the kernel command line stored in a menu entry
grep -m1 'linux ' /boot/grub/grub.cfg 2>/dev/null

# List UEFI boot entries if applicable
sudo efibootmgr -v 2>/dev/null | head -n 15
```

The first command reads the global settings. Grepping `menuentry` lists available boot choices. The third shows a `linux` line containing parameters. `efibootmgr -v` lists firmware boot entries on UEFI systems. Some files require root to read fully.

> [!warning]+ Distribution differences
>
> Debian and Ubuntu provide `update-grub`; Fedora and RHEL use `grub2-mkconfig -o /boot/grub2/grub.cfg` on BIOS systems or a path under `/boot/efi` on UEFI systems. Check the distribution documentation before regenerating configuration.

## Kernel parameters and GRUB

The strings in `GRUB_CMDLINE_LINUX` and `GRUB_CMDLINE_LINUX_DEFAULT` become the kernel command line visible in `/proc/cmdline` after boot. They can select the root device, choose the console, set the system run level, and toggle security features. Examples include `quiet`, which suppresses most boot messages, `splash`, which shows a graphical splash screen, and `init=/bin/sh`, which replaces the init system with a shell.

Because parameters shape the boot, they are security relevant. Booting with `single` or `init=/bin/sh` can grant root access to a person with physical control of the machine. Bootloader password protection and Secure Boot limit this. Recovery procedures intentionally use such parameters, so they must be protected.

```bash
# Confirm the parameters actually used by the running kernel
cat /proc/cmdline

# Show whether quiet mode is configured
grep 'GRUB_CMDLINE_LINUX_DEFAULT' /etc/default/grub 2>/dev/null
```

Comparing the configured parameters with `/proc/cmdline` confirms that changes took effect. A mismatch usually means the configuration was not regenerated or the boot entry was edited interactively at the menu.

## Interacting with the menu

At boot, GRUB shows a menu with a countdown. Pressing a key interrupts the countdown. On many systems holding Shift during BIOS boot or pressing Escape repeatedly during UEFI boot reveals the menu. The `e` key edits the selected entry, `c` opens a command shell, and Enter boots. The editing feature is powerful: a user can change kernel parameters for one boot without altering configuration. This is how recovery from a bad configuration often works.

The GRUB command shell supports commands such as `ls` to list devices, `set` to inspect variables, and `linux` and `initrd` to load a kernel manually. It is a rescue tool and, in the wrong hands, a way to bypass security, which is why a bootloader password is advisable where physical access is not trusted.

## Installing and repairing GRUB

GRUB is installed with `grub-install` and configured with the regeneration command. Repair is needed when a disk is replaced, a dual-boot setup is altered, or an update corrupts the EFI entry.

```bash
# Show the installed GRUB version
grub-install --version 2>/dev/null || true

# Check the EFI System Partition mount and contents
findmnt /boot/efi 2>/dev/null || true
ls /boot/efi/EFI 2>/dev/null

# Regenerate the configuration on a Debian family system
sudo update-grub 2>/dev/null || true
```

These commands are read-only except for `update-grub`, which rewrites the generated configuration. Run repair commands only on your own lab VM and take a snapshot first; a damaged bootloader can prevent the system from starting.

## Security analysis

The bootloader is part of the trusted computing base. If an attacker can modify it, they control the kernel that loads next and can bypass every higher-level security control. Threats include tampering with `grub.cfg`, adding a malicious kernel parameter, or replacing the EFI application. Defences include Secure Boot with trusted keys, filesystem permissions on `/boot`, a GRUB menu password, package verification, and physical access controls.

An attacker with physical access can often boot a live USB and modify files regardless of GRUB settings, so full-disk encryption is the defence for data at rest. In an authorized lab, record checksums of the GRUB configuration and EFI files and compare them after each exercise to detect unauthorised changes.

## Advanced topics

GRUB supports chainloading to start another operating system's bootloader, which is how dual-boot systems work. It can load kernels over the network using PXE for diskless installations. The configuration language supports conditionals and submenus. UEFI Secure Boot requires the GRUB EFI binary to be signed by a key in the firmware's database, and custom kernels or modules must be signed or enrolled. Some distributions use the Shim bootloader to bridge distribution keys with firmware trust.

## Common misconceptions

A common misconception is that editing `/boot/grub/grub.cfg` is the normal way to change settings; it is generated and will be overwritten. Another is that GRUB contains the kernel; it only loads it. A third is that GRUB is required on every Linux system; embedded and cloud systems may boot the kernel directly.

## Related notes

See [[Linux-Boot-Process]], [[systemd]], [[Init-Systems]], and [[Linux-Kernel]]. Secure Boot and boot hardening are covered in the security-mechanism notes later in this module.

## GRUB on BIOS and UEFI systems compared

The installation target changes where GRUB places its files. On a UEFI system, the GRUB EFI application is copied into the EFI System Partition and a boot entry is registered with firmware. On a legacy BIOS system, stage-one code is written to the master boot record or a partition boot sector, and later stages live in the gap after the partition table or under `/boot/grub`. Mixing installation modes produces a system that will not boot, which is why the installer reports the firmware mode.

```bash
# Determine firmware mode and bootloader location clues
test -d /sys/firmware/efi && echo 'UEFI mode' || echo 'BIOS mode'
findmnt /boot/efi 2>/dev/null || true
ls -l /boot/grub 2>/dev/null | head -n 10 || true
```

`test -d /sys/firmware/efi` is the standard check for a UEFI boot. Listing `/boot/grub` shows stage files on BIOS systems. These checks are read-only.

## Editing a boot entry interactively

The GRUB menu allows temporary changes to a boot entry with the `e` key. This is how recovery is performed when a parameter or configuration change prevents boot. The change applies to one boot only; persistent changes are made in `/etc/default/grub` followed by regeneration. A user with physical access can use this feature to boot with parameters that grant root access, which is why bootloader protection and full-disk encryption matter.

Common recovery steps include removing `quiet` to see messages, adding `systemd.unit=rescue.target` to reach a minimal environment, or selecting an older kernel from the advanced options menu. After fixing the issue, regenerate the configuration if the change should persist.

```bash
# Confirm the parameters of the current boot after a recovery change
cat /proc/cmdline
```

Comparing this with the configured parameters reveals whether an interactive change was used.

## GRUB password protection

GRUB can require a username and password to edit entries or to boot restricted entries. This protects against a person with physical access changing kernel parameters, though it does not protect data on a stolen disk, which is what encryption is for. In GRUB 2, a password is stored as a hashed string in the configuration, generated with `grub-mkpasswd-pbkdf2`. Editing user and password definitions belongs in a file under `/etc/grub.d/` so it survives regeneration.

```bash
# Check whether GRUB configuration contains password settings
grep -Ril 'password_pbkdf2' /etc/grub.d /etc/default/grub 2>/dev/null | head -n 5 || true

# Show the tool used to generate a hashed password
command -v grub-mkpasswd-pbkdf2 2>/dev/null || true
```

These checks are read-only. If the tool is unavailable, the distribution may use a different mechanism; consult the official documentation.

## Troubleshooting bootloader failures

A failed bootloader usually presents a firmware message rather than a GRUB menu. On UEFI systems, check that the boot entry exists and points to the correct EFI file. On BIOS systems, check that the boot flag and stage files are present. A missing menu after a kernel update may mean the generated configuration is empty; regenerating it fixes that. A kernel that starts but cannot mount root points to the initramfs or root parameter rather than GRUB itself.

```bash
# Verify that menu entries are present and reference existing files
grep -E '^menuentry' /boot/grub/grub.cfg 2>/dev/null | head -n 10
grep -m2 'initrd\|linux ' /boot/grub/grub.cfg 2>/dev/null
ls -l /boot/vmlinuz-* /boot/initrd.img-* 2>/dev/null | head -n 8
```

The commands check that entries exist and that the referenced images are present. A mismatch explains many boot failures.

## Security analysis continued

The bootloader is a high-value target because it controls which kernel runs. Threats include tampering with configuration, replacing the EFI application, and adding entries that boot into a privileged environment. Defences include Secure Boot, signature enforcement, restricted permissions on `/boot` and the EFI partition, a bootloader password, and integrity monitoring of boot files.

In a lab, checksum the GRUB configuration and EFI files, record `/proc/cmdline`, and compare after exercises. Note that an attacker with kernel-level access can modify these files, so integrity checks are most useful when stored externally.

## Summary and study path

GRUB locates kernels, passes parameters, loads the kernel and initramfs, and transfers control. Its configuration is generated from editable sources on UEFI and BIOS systems alike, and it is a security-sensitive component. Continue with [[Linux-Boot-Process]], [[systemd]], [[Init-Systems]], and [[Kernel-Modules]].

## Environment variables and the superuser

GRUB maintains its own environment variables, separate from the shell environment. The `set` and `pager` commands in the GRUB shell control behaviour such as timeout and paging. An environment block can be stored in the EFI System Partition so that settings persist between boots. The `grub-editenv` tool manipulates this block from a running system.

```bash
# Show the GRUB environment block location and contents if present
sudo grub-editenv list 2>/dev/null || echo 'no environment block or tool unavailable'

# Show timeout-related settings in the configuration
grep -E 'GRUB_TIMEOUT|GRUB_DEFAULT' /etc/default/grub 2>/dev/null
```

These are read-only checks. A short timeout reduces the window in which someone can edit a boot entry physically, though it does not replace encryption.

## Chainloading and multiboot

GRUB can chainload another bootloader, which is how a machine with both Linux and Windows presents a choice. It can also load a multiboot-compliant kernel directly. In a lab, chainloading is mainly relevant when a second VM or disk image is attached. A misconfigured chainload entry produces a boot failure that can usually be fixed from the GRUB shell by locating the correct partition and invoking the chainloader manually.

```bash
# Show menu entries that chainload other systems
grep -n -i 'chainloader' /boot/grub/grub.cfg 2>/dev/null | head -n 10 || true
```

Finding such entries explains why a menu shows an option you did not expect.

## Recovery from a broken configuration

If regeneration produces an empty menu, the scripts under `/etc/grub.d` may have been changed or the kernel images may be missing from `/boot`. Check that scripts are executable, that kernel images exist, and that the generated configuration contains menu entries. Booting a live image lets you repair files from outside the broken installation.

```bash
ls -l /boot/vmlinuz-* 2>/dev/null | head -n 5
grep -c '^menuentry' /boot/grub/grub.cfg 2>/dev/null
ls -l /etc/grub.d/ 2>/dev/null | head -n 10
```

A zero menu entry count with present kernel images points to a configuration generation problem.

## Summary continued

GRUB sits between firmware and the kernel, loading images and passing parameters. Its files are security-sensitive and its configuration is generated from editable sources. Continue with [[Linux-Boot-Process]], [[systemd]], [[Init-Systems]], and [[Linux-Kernel]].

## Boot entry naming and discovery

Distribution installers create menu entries with names that include the kernel version and sometimes a recovery option. The scripts under `/etc/grub.d` generate these entries by scanning installed kernels. When a kernel is removed, its entries disappear after regeneration. When a kernel is installed manually, an entry may not be generated automatically, which explains why the new kernel does not appear in the menu.

```bash
# List menu entries with their exact titles
grep '^menuentry' /boot/grub/grub.cfg 2>/dev/null | head -n 12

# Show the generator scripts
ls -l /etc/grub.d/ 2>/dev/null | head -n 12
```

`grub.cfg` is generated, so edit the defaults and scripts instead. Recovery entries typically boot with a parameter that reaches a minimal environment, which is useful when repairing a system.

## Verifying boot files

A corrupted or missing kernel image produces a boot failure at the stage where GRUB tries to load it. Checking that the images referenced by the configuration exist is a quick diagnostic. Checksums recorded on a clean system detect tampering.

```bash
# Compare referenced images with files present
grep -o '/vmlinuz-[^ ]*' /boot/grub/grub.cfg 2>/dev/null | sort -u | head -n 5
ls -l /boot/vmlinuz-* 2>/dev/null | head -n 5

# Record checksums for a boot integrity baseline
sha256sum /boot/grub/grub.cfg 2>/dev/null
```

A referenced path with no matching file explains a load failure. Recording a checksum creates a baseline for later comparison.

## Summary continued

GRUB bridges firmware and the kernel, presenting boot choices and passing parameters. Its generated configuration, menu editing, and security options make it both an administrative tool and a trust boundary. Continue with [[Linux-Boot-Process]], [[systemd]], [[Init-Systems]], and [[Linux-Kernel]].

## References

- [GRUB manual](https://www.gnu.org/software/grub/manual/grub/) — GNU Project, current. Accessed 2026-11-25.
- [GRUB configuration documentation](https://www.gnu.org/software/grub/manual/grub/html_node/Configuration.html) — GNU Project, current. Accessed 2026-11-25.
- [Ubuntu GRUB2 documentation](https://help.ubuntu.com/community/Grub2) — Ubuntu community, current. Accessed 2026-11-25.
- [Fedora GRUB documentation](https://docs.fedoraproject.org/en-US/fedora/latest/system-administrators-guide/kernel-module-driver-configuration/Working_with_the_GRUB_2_Boot_Loader/) — Fedora Project, current. Accessed 2026-11-25.
- [efibootmgr manual](https://man7.org/linux/man-pages/man8/efibootmgr.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [UEFI Secure Boot documentation](https://docs.kernel.org/admin-guide/kernel-parameters.html) — Linux kernel community, current. Accessed 2026-11-25.
