---
title: Boot Managers
aliases:
  - Boot Manager
tags:
  - operating-system-security
  - boot-security
  - boot-chain
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Boot Managers

A boot manager is the component that selects which operating system or boot option starts. It presents a menu, applies configuration, and transfers control to a bootloader or directly to an operating system kernel.

> [!info]+ Key idea
>
> The boot manager is the decision point of startup. Whoever controls it controls which code runs next, so boot manager configuration and protection are central to boot security.

## 1. Fundamentals: What a boot manager does

A modern computer can hold several operating systems, recovery environments, and diagnostic tools. A boot manager lets a user choose between them. It runs after firmware and before the operating system kernel. Its tasks are to discover available boot options, present them, apply a selection, and start the chosen option.

The terms boot manager and bootloader are often used interchangeably, but they describe different roles. A boot manager chooses what to start. A bootloader loads an operating system kernel into memory and prepares it to run. Some programs perform both roles. The UEFI firmware itself acts as a boot manager when it reads boot entries from NVRAM. GRUB and the Windows Boot Manager are examples of dedicated boot managers that also load kernels. See [[Bootloaders]] and [[UEFI-Variables]].

> [!note]+ Terminology
>
> A "boot entry" is a named option that points to bootable code. A "device path" describes the exact location of that code. "Chain loading" means one boot manager starts another. "Boot Configuration Data" (BCD) is the Windows database of boot options.

### 1.1 Types of boot managers

Boot managers appear at several layers.

- Firmware boot manager. UEFI reads boot entries and starts an EFI application. It is the first boot manager in the chain.
- Operating system boot manager. GRUB, systemd-boot, rEFInd, and the Windows Boot Manager present menus and load kernels.
- Secondary boot managers. A chain-loaded manager such as the Windows Boot Manager started from GRUB handles options for one operating system.

Each layer adds flexibility and complexity. Each layer is also a place where an attacker can redirect the boot. See [[Chain-of-Trust]].

### 1.2 Configuration sources

A boot manager reads its options from configuration stored outside the operating system being started. UEFI boot managers read NVRAM variables. GRUB reads a configuration file from the EFI System Partition or the boot partition. Windows reads the Boot Configuration Data store. This separation is necessary because the operating system is not running yet. It also means that boot configuration is a sensitive target: an attacker with write access can change what boots without changing the operating system. See [[EFI-System-Partition]].

### 1.3 Evolution of boot managers

Early personal computers had no boot manager. BIOS booted the first bootable disk directly. As multiple operating systems became common, boot managers appeared. The Linux Loader (LILO) was an early example, followed by GRUB. GRUB 2 added support for UEFI, scripting, and themes. Windows changed from `boot.ini` in older versions to the Boot Configuration Data store in Vista and later. macOS uses the bless tool and a boot picker. Understanding this evolution explains why modern systems have several layers and why each layer has its own configuration format.

### 1.4 Why the menu matters

The menu is the user-visible part of the boot manager, but it is also a security boundary. A person who reaches the menu can choose a different kernel, edit parameters, or start a recovery shell. This is intentional for administrators, but it means an attacker with brief physical access can bypass operating system controls. Menu passwords, short timeouts, and locked firmware settings limit this. Disk encryption provides the final protection: even if an attacker changes the boot chain, the operating system volume cannot be read without the key.

## 2. Technical internals: Boot manager operation

The flowchart below shows boot manager decisions with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Firmware selects a boot entry"] --> B["Boot manager loads its configuration"]
    B --> C["Boot manager discovers boot options"]
    C --> D["Present menu or apply default"]
    D --> E{"Timeout or user choice"}
    E -->|Default| F["Select configured default option"]
    E -->|User choice| G["Select chosen option"]
    F --> H["Resolve option to kernel or loader"]
    G --> H
    H --> I{"Secure Boot verification required"}
    I -->|Yes| J["Verify signature before transfer"]
    I -->|No| K["Transfer control"]
    J --> K
    K --> L["Kernel or next loader executes"]
```

Firmware selects a boot entry and transfers control to the boot manager. The boot manager loads its configuration, discovers boot options, and presents a menu or applies a default after a timeout. The selection is resolved to a kernel or a next-stage loader. If Secure Boot is active, the boot manager verifies the signature before transferring control. The final step hands control to the kernel or to another loader.

### 2.1 UEFI boot entries in detail

A UEFI boot entry is stored in a `Boot####` variable. It contains a friendly name, a device path, and optional data. The device path can include a disk, a partition identified by GUID, and a file path. The `BootOrder` variable lists entries in priority order. `BootNext` selects one entry for a single boot. `BootCurrent` records the entry used for the current boot. An administrator manages entries with `efibootmgr` on Linux or `bcdedit` on Windows. Because entries are authenticated variables on a Secure Boot system, an ordinary privileged attacker cannot easily change them. See [[UEFI-Variables]].

### 2.2 GRUB configuration

GRUB stores its menu configuration in `grub.cfg`, usually generated from files in `/etc/grub.d` and `/etc/default/grub` by `grub-mkconfig`. On UEFI systems the resulting file lives in the EFI System Partition. GRUB can read Linux file systems, which lets it find kernels on a separate `/boot` partition. It supports password protection for menu editing and for entering rescue mode. Without a password, anyone with physical access can edit kernel parameters at the menu, which can disable security features. Setting a GRUB password is a standard hardening step. See [[Boot-Hardening]].

### 2.3 Windows Boot Configuration Data

The Boot Configuration Data store is a database of boot options for Windows. It replaces the older `boot.ini` file. Each object in the store is either a boot manager or a boot loader, and each has elements such as the device, the path, and the description. The `bcdedit` command reads and edits the store. The store lives in the EFI System Partition on UEFI systems. Securing it means controlling write access to the ESP and limiting who can run `bcdedit` with elevation. See [[Windows-Boot-Process]].

### 2.4 Timeout and default behavior

Boot managers use a timeout. If the user does not choose, the default option starts. This behavior is convenient but security relevant. A short timeout reduces the window in which someone at the console can choose an alternative option. An attacker with physical access can sometimes interrupt startup to reach a menu, so a password should protect that menu. Some organisations set the timeout to zero and require a recovery key for changes.

### 2.5 Boot options and recovery entries

Boot managers keep recovery and diagnostic options alongside normal options. These entries often start a minimal environment with elevated privileges. They are necessary for maintenance but attractive to attackers. An attacker who can select a recovery entry may gain a shell that bypasses normal authentication. Protect recovery entries with passwords where the boot manager supports it, and avoid placing them first in the boot order. Review them when building a baseline. Firmware sometimes exposes a one-time boot menu that bypasses the boot manager entirely, so physical access controls remain important.

### 2.6 Verification at handoff

When Secure Boot is enabled, firmware verifies the first EFI application. Later handoffs depend on the software performing them. GRUB can verify Linux kernels when configured to do so, and it has a module that checks signatures using the same key database as firmware. Windows verifies its kernel and critical boot components as part of its boot process. A boot manager that does not verify what it loads creates a gap in the chain, even if the boot manager itself was verified. See [[Signature-Verification]].

## 3. Security analysis: Boot manager threats

The boot manager is a high-value target because it decides what runs next.

- Menu editing. An attacker at the console edits kernel parameters to disable security features such as SELinux or to start a single-user shell. See [[Bootloader-Tampering]].
- Configuration file tampering. An attacker with write access changes the default option to a malicious kernel or loader.
- Boot entry redirection. An attacker who can write NVRAM variables points a boot entry to attacker code.
- Chain-load abuse. A malicious option chain-loads a bootloader that bypasses expected verification.
- Recovery mode misuse. Recovery or single-user mode may give root access without authentication if the boot manager does not require a password.

> [!warning]+ Physical access defeats weak boot manager protection
>
> If an attacker can reboot the machine and reach an unprotected menu, they can change kernel parameters or start a shell. Physical security, menu passwords, and firmware passwords are the defenses. Disk encryption protects data even when the boot chain is manipulated.

Root cause: boot configuration must be writable by administrators and readable before the operating system loads. Detection includes monitoring configuration files and NVRAM variables for changes, reviewing boot entries against a baseline, and checking that menu password protection is enabled. Mitigation includes Secure Boot, menu passwords, short timeouts, restricted physical access, and measured boot. See [[Measured-Boot]] and [[Firmware-Integrity-Monitoring]].

### 3.1 Attack prerequisites and impact

Most boot manager attacks require either physical access or administrative privileges. An attacker with administrative rights inside the operating system can edit GRUB configuration or run `bcdedit` to add an option. Physical access allows menu editing even without credentials. The impact is persistence before operating system defenses: a modified boot option can load a kernel that ignores access control, giving the attacker full control on every boot. Recovery usually requires reinstalling or repairing the boot configuration and investigating how the attacker gained access.

### 3.2 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| Menu parameter editing | Physical access | Security features disabled | Menu password and encryption |
| Configuration file change | Write access to boot files | Malicious default boot | File permissions and hashing |
| Boot entry redirection | UEFI variable write | Attacker code starts | Authenticated variables |
| Recovery entry misuse | Physical or privileged access | Unauthenticated shell | Password and boot order control |

### 3.3 Real-world pattern

A common finding during incident response is a machine whose boot option points to an unexpected kernel or loader. The attacker gained administrative access, added a boot entry, and rebooted. The new entry loaded a kernel that hid the attacker's files. The defenders noticed only because a baseline of boot entries showed an extra option. This illustrates that boot manager state is durable evidence: it survives reboots and often survives operating system repairs. Recording it during build and comparing it during investigations is a practical detection method.

## 4. Practical implementation: Inspecting boot managers

The commands below are read-only. Output is illustrative and varies by system.

### 4.1 List UEFI boot entries

```bash
# Show current boot and full device paths
efibootmgr -v
```

Purpose and options. `efibootmgr` reads UEFI boot variables. `-v` prints full device paths and GUIDs. Listing needs no privilege. Expected output includes `BootCurrent`, `Timeout`, `BootOrder`, and `Boot####` entries such as `Boot0001* Ubuntu HD(1,GPT,...)/File(\EFI\ubuntu\grubx64.efi)`. An entry marked with an asterisk is active. A common error is an empty list when efivars are unavailable. Check the boot order against policy: unexpected entries are a review trigger. See [[EFI-System-Partition]].

### 4.2 Inspect GRUB configuration

```bash
# Show the generated GRUB configuration
sudo grep -n "menuentry\|linux\|initrd" /boot/grub/grub.cfg | head -40

# Show the timeout and default settings
sudo grep -R "GRUB_TIMEOUT\|GRUB_DEFAULT" /etc/default/grub
```

Purpose and options. `grep -n` numbers matching lines. The pattern finds menu entries and kernel lines. `head -40` limits output. Root is needed because configuration files are restricted. Expected output shows menu titles, the kernel path passed to `linux`, and the initial RAM disk path. The `/etc/default/grub` file shows configured timeout and default. A common error is looking at the wrong path on UEFI systems where the file is under `/boot/efi/EFI/<distro>/`. Review kernel lines for unexpected parameters.

### 4.3 Inspect Windows boot options

```powershell
# List all boot configuration objects
bcdedit /enum all

# Show the default boot entry and timeout
bcdedit /enum "{bootmgr}"
```

Purpose and options. `bcdedit /enum all` lists every object. `/enum "{bootmgr}"` shows the boot manager object. Reading needs no elevation; editing requires an elevated prompt. Expected output includes a Windows Boot Manager section with `default`, `timeout`, and `displayorder`, and one or more Windows Boot Loader sections with `device` and `path`. A common error is "The store tried to open an unknown object" on non-Windows systems. Review the `default` and `displayorder` values for unexpected entries. See [[Windows-Boot-Process]].

### 4.4 Review boot manager logs

```bash
# Show boot-related journal entries from the current boot
journalctl -b --no-pager | grep -i "grub\|efi\|boot" | head -40
```

Purpose and options. `journalctl -b` shows the current boot, and `grep` filters for boot terms. No root is needed for public entries. Expected output includes firmware and bootloader messages if they were passed to the kernel log. Empty output is common because firmware messages rarely reach the journal. See [[Boot-Log-Analysis]].

> [!note]+ Safety
>
> Do not modify boot entries or GRUB configuration on a host. Use a virtual machine with a snapshot. A mistake can make the system unbootable and require recovery media.

## 5. Advanced topics: Boot managers in complex environments

Dual-boot systems use several boot managers in sequence. UEFI firmware starts a Linux boot manager, which may chain-load the Windows Boot Manager. Each handoff is a trust decision. Secure Boot verifies each EFI application at the boundary where firmware is involved, but a chain-loaded application started by another loader may not be verified by firmware. The chain must be designed deliberately. See [[Chain-of-Trust]].

Enterprises centralise boot configuration. They set a standard boot order, disable unused entries, password-protect menus, and record expected boot entries. Changes to boot entries trigger alerts. On Windows, Group Policy can enforce Secure Boot and restrict boot options. On Linux, configuration management tools deploy a known GRUB configuration and verify its hash.

In virtual machines, boot managers run inside the guest. A hypervisor may provide its own boot management through a virtual firmware interface. Snapshots make it safe to experiment with menu settings and kernel parameters.

Research topics include verified boot configuration, automatic detection of boot entry changes, and integration of boot manager state into remote attestation. Each aims to make the decision point measurable and tamper-evident.

### 5.1 Common mistakes

A common mistake is assuming that Secure Boot protects kernel parameters edited at the GRUB menu. It does not; parameters are data, not code, and a signed loader can pass arbitrary parameters to a signed kernel. Another mistake is leaving a long timeout on a laptop that is often unattended. A third is forgetting that changing a disk or partition GUID can break a device path in a boot entry. Recognising these prevents false confidence and unexplained failures.

### 5.2 Troubleshooting boot manager failures

When a boot manager fails, start with firmware. Confirm the boot mode is UEFI if the system expects UEFI, and that the intended disk is first in boot order. Check the boot entry path with `efibootmgr -v` or `bcdedit /enum` and confirm the target file exists. If Secure Boot is enabled, verify the EFI application signature with `sbverify` on a trusted system. On Linux, rebuild `grub.cfg` from known configuration files rather than editing it directly. On Windows, use the recovery environment to rebuild the BCD store. Take a snapshot or full image before making changes. See [[Secure-Boot-Troubleshooting]].

## Related notes

- [[Bootloaders]] — the components boot managers start.
- [[UEFI-Variables]] — boot entry storage.
- [[EFI-System-Partition]] — where boot manager files live.
- [[Linux-Boot-Process]] and [[Windows-Boot-Process]] — OS-specific flows.
- [[Bootloader-Tampering]] — a threat to boot managers.
- [[Boot-Hardening]] — defensive configuration.

## References

- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [GNU GRUB manual](https://www.gnu.org/software/grub/manual/grub/) — Free Software Foundation. Accessed 2026-11-25.
- [systemd-boot documentation](https://www.freedesktop.org/software/systemd/man/latest/bootctl.html) — freedesktop.org. Accessed 2026-11-25.
- [efibootmgr manual](https://www.man7.org/linux/man-pages/man8/efibootmgr.8.html) — man7.org. Accessed 2026-11-25.
- [Microsoft Learn: bcdedit](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bcdedit) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Boot Configuration Data](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/bcdedit--set) — Microsoft. Accessed 2026-11-25.
