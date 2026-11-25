---
title: Computer Startup Process
aliases:
  - Boot Sequence
  - System Startup
tags:
  - operating-system-security
  - boot-security
  - fundamentals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Computer Startup Process

The computer startup process is the complete sequence of steps a machine performs from the moment electrical power is applied until a user session or login prompt is ready. Understanding this sequence is the foundation of boot security, because every later defense (Secure Boot, measured boot, TPM attestation) attaches to a specific step in this chain.

> [!info]+ Key idea
>
> Startup is a chain of handoffs: hardware starts firmware, firmware starts a bootloader, the bootloader starts the kernel, and the kernel starts user space. Security depends on each step trusting the one before it.

## 1. Fundamentals: What "startup" really means

When you press the power button, the operating system does not exist yet. There is no Linux kernel, no Windows NT kernel, no file system driver, and no memory manager. The only software that can run is code stored permanently in non-volatile memory on the motherboard or in firmware chips. Non-volatile memory keeps its contents when power is off. The central processing unit (CPU, the chip that executes instructions) begins in a simple, predictable state and fetches its first instruction from a fixed location.

The startup process solves a bootstrap problem. A computer needs software to load software. It begins with a tiny, trusted, fixed piece of code and progressively loads larger and more capable pieces. Each piece is called a stage. The word "boot" comes from "bootstrap," the idea of pulling yourself up by your own bootstraps.

Three ideas explain the whole process.

- Handoff. Each stage finds the next stage, loads it into memory, verifies it if a check is configured, and transfers control to it.
- Trust. A stage is trusted if the previous stage decided it was safe to run. If any stage is malicious, every stage after it is compromised.
- State. Early stages run with the CPU in a limited mode. Later stages enable more features such as virtual memory and multi-core execution.

> [!note]+ Type distinctions
>
> A "cold boot" starts from a fully powered-off machine. A "warm boot" or restart re-runs parts of the sequence without fully clearing electrical state. A "resume from hibernate" restores a saved memory image and skips most of the firmware-to-kernel handoff.

### 1.1 A short history of the boot sequence

Early personal computers used only firmware based on the Basic Input Output System (BIOS). BIOS was designed in the 1980s for small disks and simple hardware. It reads the first sector of a boot disk, a 512-byte structure called the Master Boot Record (MBR), and transfers control to code in that sector. That code then finds the operating system. The design has hard limits: it addresses disks through the Basic Input Output System interrupt services, which cannot reach beyond roughly 2 terabytes, and it performs little verification of what it loads.

The Unified Extensible Firmware Interface (UEFI) was developed to remove those limits. UEFI defines a standard interface between firmware and the operating system, supports large disks through the GUID Partition Table (GPT), and can verify signatures before running code. Most computers sold after the mid-2010s use UEFI, often with a compatibility module that emulates BIOS for older operating systems. The security features discussed throughout this chapter depend on UEFI.

### 1.2 The stages at a glance

The table below summarises each stage, what it does, and what can go wrong at it. It is a map for the rest of this note.

| Stage | Runs from | Main job | Security concern |
|---|---|---|---|
| Reset | Firmware flash | Fetch first instruction | Unprotected flash lets attacker code run first |
| Firmware | Motherboard flash | Test hardware, choose boot device | Malicious firmware survives OS reinstall |
| Bootloader | Disk or EFI partition | Load the kernel | Tampered loader can load a fake kernel |
| Kernel | RAM after decompression | Own hardware and memory | Modified kernel hides intrusions |
| User space | Root file system | Start services and login | Untrusted services run with user privileges |

## 2. Technical internals: The boot sequence step by step

The following flowchart shows the classic sequence for a modern personal computer. It combines both legacy BIOS-style and UEFI-style paths because both are still found in real machines. Node IDs are included so the diagram renders correctly in Obsidian.

```mermaid
flowchart TD
    A["Power applied to motherboard"] --> B["CPU exits reset state"]
    B --> C["CPU executes reset vector in firmware"]
    C --> D["Firmware runs Power On Self Test"]
    D --> E{"Firmware type"}
    E -->|Legacy BIOS| F["BIOS scans boot devices"]
    E -->|UEFI| G["UEFI loads boot entries from NVRAM"]
    F --> H["Read Master Boot Record from disk"]
    G --> I["Load EFI application from EFI System Partition"]
    H --> J["Bootloader loads operating system kernel"]
    I --> J
    J --> K["Kernel initializes hardware and memory"]
    K --> L["Kernel mounts root filesystem"]
    L --> M["Kernel starts init or systemd"]
    M --> N["User services and login prompt appear"]
```

Read the diagram top to bottom. Power is applied and the CPU leaves its reset state (its known starting condition). It jumps to the reset vector (a fixed memory address containing the first instruction). That instruction belongs to firmware (permanent software stored on the motherboard). The firmware runs the Power On Self Test (POST), a hardware check. Then the path splits. A legacy Basic Input Output System (BIOS) scans disks for a Master Boot Record (MBR). A Unified Extensible Firmware Interface (UEFI) reads boot entries stored in non-volatile random access memory (NVRAM) and loads an EFI application from the EFI System Partition. Both paths converge at the bootloader, which loads the kernel. The kernel initializes hardware, mounts the root file system, starts the first user-space process, and finally presents a login prompt.

### 2.1 What each stage does

The firmware stage has three jobs. It tests and initializes hardware, it provides a way to choose a boot device, and it hands control to the next stage. On UEFI systems the firmware also holds Secure Boot keys and boot variables.

The bootloader stage has two jobs. It locates the operating system kernel on disk and it prepares the kernel's starting environment. Bootloaders such as GRUB (Grand Unified Bootloader) for Linux and the Windows Boot Manager can present a menu, pass parameters to the kernel, and chain to another bootloader.

The kernel stage owns the machine. It sets up virtual memory (a system that gives each process its own address space), loads drivers, mounts file systems, and starts user space. From this point the operating system, not firmware, controls security.

The user-space stage starts services and the login process. On Linux this begins with `init` or `systemd` (a service manager). On Windows it begins with the Session Manager and `winlogon` (the component that displays the login screen).

### 2.2 Where security checks sit

Security checks can be inserted at three handoffs.

- At the firmware-to-bootloader handoff, Secure Boot verifies a digital signature on the bootloader.
- At the bootloader-to-kernel handoff, the bootloader can verify the kernel signature and the kernel can verify the initial RAM file system.
- At the kernel-to-user-space handoff, the kernel can enforce a mandatory access control policy such as SELinux or AppArmor (systems that restrict what processes may do).

Measured boot records a cryptographic hash (a fixed-length fingerprint of data) of each stage into the Trusted Platform Module (TPM, a dedicated security chip) instead of blocking an untrusted stage. The two models solve different problems. Secure Boot prevents unauthorized code from running. Measured Boot records what ran so a verifier can decide later.

### 2.3 What the kernel does before user space

Once the bootloader hands control to the kernel, several steps occur before any login screen appears. The kernel decompresses itself if it was stored in compressed form. It sets up early console output so messages can be seen. It parses the command line passed by the bootloader. It probes the CPU and memory, builds page tables (structures that map virtual addresses to physical addresses), and initializes the scheduler (the component that decides which process runs). It then discovers storage controllers and mounts a temporary root file system from the initial RAM file system, followed by the real root file system. Finally it starts the first process, which on Linux has process identifier 1. That process starts all other services. See [[Kernel-Loading]] and [[Initramfs]].

The kernel also applies security policy during this window. It can enter a mandatory access control enforcement phase, drop unnecessary privileges, and seal or unseal encryption keys based on the measured boot state. On Windows, the kernel starts the Session Manager and the Local Security Authority (the component that handles authentication) before presenting the login interface. See [[Windows-Boot-Process]].

## 3. Security analysis: Why the sequence matters

An attacker who controls any stage controls all later stages. This is the central security property of startup. If malware replaces the bootloader, it can load a modified kernel that hides files and processes. If malware replaces firmware, it runs before every operating system defense and survives reinstallation and disk replacement.

Common weaknesses at each stage are listed below.

- Firmware weaknesses. Outdated firmware with known vulnerabilities, weak or absent update signing, and unlocked configuration let an attacker write malicious firmware.
- Bootloader weaknesses. An unsigned bootloader, a bootloader menu that allows editing kernel parameters without a password, or a writable boot partition lets an attacker change how the kernel starts.
- Kernel weaknesses. An unsigned or tampered kernel image or initial RAM file system can load arbitrary code at the highest privilege level.

> [!warning]+ Attack surface
>
> Physical access dramatically increases risk. An attacker with the machine in hand can often boot from a USB device, change firmware settings, or modify disks. Secure Boot and TPM-backed encryption exist mainly to limit what physical access can achieve.

The root cause of many boot attacks is that early code runs with full privileges and no operating system protections. There is no address space randomization, no stack protector, and no access control. That is why the industry developed a chain of trust, where each stage cryptographically verifies the next one before transferring control. See [[Chain-of-Trust]] and [[Secure-Boot-Architecture]].

### 3.1 Defense models compared

Three defense models apply to the startup sequence. Secure Boot blocks code that fails signature verification. Measured Boot records code in the TPM without blocking it. Verified boot, common on Android and ChromeOS, both verifies and falls back to a known-good image if verification fails. The table below compares them.

| Model | Acts before running code | Stores evidence | Typical user |
|---|---|---|---|
| Secure Boot | Yes, blocks unsigned code | No persistent measurement | Windows and most Linux distributions |
| Measured Boot | No, allows code to run | Yes, hashes in TPM | Enterprises using remote attestation |
| Verified boot | Yes, falls back if bad | Sometimes | Android, ChromeOS |

A key limitation is that Secure Boot depends on key management. If an attacker can add a key or disable enforcement, the protection disappears. Measured Boot depends on a verifier actually checking the recorded values. Neither helps if a user ignores warnings. These limits are explored further in [[Secure-Boot-Troubleshooting]] and [[TPM-Attestation]].

## 4. Practical implementation: Observing the sequence

You can observe parts of the startup sequence on a running system. The commands below are read-only inspection commands. They are safe on a host, but the examples show illustrative output only. Output varies by hardware, distribution, and firmware version.

### 4.1 Linux firmware and boot mode

```bash
# Check whether the system booted in UEFI mode
[ -d /sys/firmware/efi ] && echo "UEFI mode" || echo "Legacy BIOS mode"

# Show UEFI boot entries and the current boot order
efibootmgr -v
```

Purpose and options. The first line tests for the directory `/sys/firmware/efi`. The Linux kernel exposes this directory only when it was started through UEFI, so its presence is a reliable UEFI indicator. The `efibootmgr` tool manages UEFI boot entries. With no options it lists entries. The `-v` (verbose) flag prints the full boot path and the GUID (a globally unique identifier) of each entry. Running it needs no special privilege for listing, but changing entries needs root. Expected output is a `BootCurrent` line, a `Timeout` line, and a list of `Boot0000`-style entries. A common error is "Could not open file" when efivars are not mounted; check that `/sys/firmware/efi/efivars` exists.

### 4.2 Linux boot messages

```bash
# Show kernel messages from the current boot
journalctl -b -k --no-pager

# Show messages from the previous boot
journalctl -b -1 --no-pager
```

Purpose and options. `journalctl` reads the systemd journal. `-b` limits output to the current boot. `-k` shows only kernel messages. `-1` after `-b` means the previous boot, useful after a crash. `--no-pager` prints directly instead of using a pager. No root is needed for public messages, but some kernel lines require root or membership in the `systemd-journal` group. Expected output is timestamped kernel lines beginning with the kernel version and hardware initialization messages. An empty result usually means the journal is not persisted or the system did not boot with systemd. See [[Boot-Log-Analysis]].

### 4.3 Windows boot configuration

```powershell
# Show the current boot configuration
bcdedit /enum all

# Show Secure Boot state
Confirm-SecureBootUEFI
```

Purpose and options. `bcdedit` edits the Boot Configuration Data (BCD), a database that describes Windows boot options. `/enum all` lists every boot entry. Reading needs no elevation; editing needs an elevated Administrator prompt. `Confirm-SecureBootUEFI` is a PowerShell cmdlet that returns `True` or `False`. It requires Windows 8 or later and UEFI firmware. Expected output from `bcdedit /enum all` includes a Windows Boot Manager section and one or more Windows Boot Loader sections with `device` and `path` values. See [[Windows-Boot-Process]].

> [!note]+ Scope of observation
>
> These commands show the state after startup. They cannot show the exact order of firmware instructions before the operating system loaded. For that level of detail, use a hardware debugger or a TPM event log, which is discussed in [[TPM-Measurements]].

## 5. Advanced topics: Firmware, virtualization, and research

Modern startup has extra paths that change the simple model. Understanding them prevents incorrect assumptions.

Unified Extensible Firmware Interface (UEFI) replaced legacy BIOS on most hardware. UEFI runs a small operating system-like environment before the bootloader. It supports larger disks, faster startup, and Secure Boot. It stores boot entries in NVRAM rather than only on disk. See [[UEFI]].

Virtual machines add a layer. A hypervisor (software that runs other operating systems) presents virtual firmware to the guest. The guest still performs a full startup sequence, but its "firmware" is code running on the host. Secure Boot can be enabled for virtual machines, and some hypervisors can virtualize a TPM so guests can use measured boot.

Fast Startup and hibernate blur the sequence. Windows Fast Startup saves a kernel image to disk and restores it, skipping parts of firmware initialization. Linux hibernate restores a saved memory image. These paths can bypass some checks because the kernel is restored rather than freshly loaded. Security tools should treat resume as a separate trust decision.

Research directions include firmware fuzzing (automatically feeding malformed input to firmware to find crashes), hardware roots of trust such as Intel Boot Guard and AMD Platform Secure Processor, and confidential computing that extends trust from boot into runtime. Each aims to shrink the amount of untrusted code that runs before the operating system.

### 5.1 Startup in the enterprise

Enterprises treat startup as a policy problem. They require Secure Boot to be enabled, deploy a known set of signing keys, and use a TPM with disk encryption so data is protected if a device is stolen. They collect boot measurements and compare them to expected values through a remote attestation service. A device whose measurements do not match is quarantined until investigated. Microsoft Windows Defender Device Guard and Linux integrity measurement tools implement parts of this model. See [[TPM-Attestation]] and [[BitLocker-Integration]].

### 5.2 Performance considerations

Security checks add time to startup. Signature verification of a large boot chain and hash measurement of firmware components take milliseconds to seconds depending on hardware. Secure Boot has negligible impact after the first verification because it happens once per boot. Measured boot adds one hash per measured component. The cost is small compared with the time the operating system takes to load drivers and services. The main performance concern is not speed but management overhead: maintaining keys and responding to attestation failures requires staff time.

## Related notes

- [[CPU-Reset-State]] — the CPU state at the instant power is applied.
- [[POST]] — the firmware hardware check.
- [[BIOS]] and [[UEFI]] — the two firmware families.
- [[Bootloaders]] and [[Boot-Managers]] — the handoff to the kernel.
- [[Linux-Boot-Process]] and [[Windows-Boot-Process]] — OS-specific sequences.
- [[Chain-of-Trust]] and [[Measured-Boot]] — security models built on this sequence.

## References

- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [Linux kernel documentation: boot parameters](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [systemd journalctl manual](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) — freedesktop.org. Accessed 2026-11-25.
- [efibootmgr manual](https://linux.die.net/man/8/efibootmgr) — man7.org mirror. Accessed 2026-11-25.
- [Microsoft Learn: bcdedit](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bcdedit) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Confirm-SecureBootUEFI](https://learn.microsoft.com/en-us/powershell/module/security/support/confirm-securebootuefi) — Microsoft. Accessed 2026-11-25.
- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
