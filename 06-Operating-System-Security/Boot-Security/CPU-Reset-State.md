---
title: CPU Reset State
aliases:
  - Processor Reset State
  - Reset Vector
tags:
  - operating-system-security
  - boot-security
  - hardware
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# CPU Reset State

The CPU reset state is the known, minimal condition a processor is placed in when power is first applied or a hardware reset signal is asserted. It defines exactly where the CPU starts executing instructions and which capabilities are available before any software has configured them.

> [!info]+ Key idea
>
> On reset the CPU knows only one thing: fetch the first instruction from a fixed address called the reset vector. Everything else, including memory mapping and protection, is set up by firmware afterwards.

## 1. Fundamentals: Why a defined starting state is required

A processor is a complex machine with many internal settings: registers (small storage locations inside the CPU), caches, mode bits, and memory translation tables. When power is applied, these settings could be random. A defined reset state solves this by forcing the CPU into a predictable configuration. Firmware authors can then rely on guarantees such as "interrupts are off" and "the CPU starts in 16-bit real mode."

The reset state answers three questions for firmware.

- Where do I begin execution? The reset vector gives a fixed address.
- What mode am I in? The processor starts in a limited compatibility mode.
- What is available? Only a small, directly mapped region of memory and a few registers can be trusted.

The phrase "reset vector" means a pointer stored at a fixed location that points to the first instruction. On x86 processors the reset vector is near the top of the address space at physical address `0xFFFFFFF0`. The instruction there is typically a jump to the firmware's actual startup code. On ARM processors the reset vector is usually at address `0x00000000` or a vendor-defined location, and the first item may be a stack pointer followed by the reset handler address in a vector table.

> [!note]+ Terminology
>
> "Real mode" is the original 16-bit operating mode of x86 processors. It has no memory protection and uses segmented addressing (an address formed from a segment and an offset). "Protected mode" is the 32-bit mode with memory protection. "Long mode" is the 64-bit mode used by modern operating systems. The CPU boots in real mode and firmware or the OS switches modes later.

### 1.1 Why the state is deliberately minimal

A modern CPU contains billions of transistors and dozens of subsystems. If reset left those subsystems in arbitrary states, firmware could not reliably start the machine. The reset state is therefore narrowly defined. Only the resources needed to fetch the first instruction are guaranteed. Everything else must be configured explicitly by firmware before use. This design has a security benefit: there is no hidden configuration carried over from a previous boot that an attacker could exploit. Each boot starts from a known baseline.

A consequence is that firmware must perform a long initialization sequence before an operating system can run. It must program the memory controller with the correct timing for the installed memory modules, configure the chipset, set up the interrupt controller, and enable higher processor modes. The time spent here is part of firmware startup and is invisible to the operating system. See [[POST]].

### 1.2 Reset sources

A reset can be triggered in several ways. A power-on reset happens when power is first applied. A hardware reset happens when a reset pin is asserted, for example by a watchdog timer (a hardware timer that resets the machine if software stops responding). A software reset is requested by writing to a specific hardware register. Each source leads to the same defined CPU state, but firmware can read a reset-status register to learn why the reset happened. That information is useful for diagnostics and for detecting repeated unexplained resets, which can indicate an attack or failing hardware.

## 2. Technical internals: What the CPU actually does at reset

The hardware reset sequence follows a fixed path. The following flowchart uses node IDs and quoted labels so it renders correctly in Obsidian.

```mermaid
flowchart TD
    A["Power or reset signal asserted"] --> B["CPU clears internal registers to defined values"]
    B --> C["CPU sets code segment base and instruction pointer"]
    C --> D["CPU fetches first instruction from reset vector"]
    D --> E["Jump instruction transfers control to firmware entry point"]
    E --> F["Firmware configures chipset and memory controller"]
    F --> G["Firmware creates temporary memory mapping"]
    G --> H["Firmware copies itself into RAM and continues startup"]
```

When the reset signal is asserted, internal registers take defined values. The code segment base (a register that selects a memory region for instructions) and the instruction pointer (a register holding the address of the next instruction) are set so that the first fetch lands on the reset vector. The instruction at that address is a jump. Firmware uses the jump because the reset vector itself is only a few bytes long, not enough for real code. The jump transfers control to the firmware entry point.

Firmware then configures the chipset (the set of chips that connect the CPU to memory and peripherals) and the memory controller. At reset, RAM is not yet usable as normal memory, so firmware creates a temporary mapping. On x86 this is often the Cache-As-RAM (CAR) technique, which uses the CPU cache as temporary memory until the memory controller is initialized. Firmware copies itself into real RAM and continues startup. See [[POST]] and [[BIOS]].

### 2.1 Key register values on x86

The table below lists representative reset values for a typical x86 processor. Exact values vary by vendor and generation; they are defined in the processor manuals.

| Item | State at reset | Meaning |
|---|---|---|
| Instruction pointer | `0xFFF0` | Offset within the reset code segment |
| Code segment base | `0xFFFF0000` | Combined with offset gives `0xFFFFFFF0` |
| Code segment limit | `0xFFFF` | 64 KiB segment limit |
| CR0 control register | `0x60000010` | Protected mode disabled, paging disabled, caches restricted |
| Interrupts | Disabled | The IF flag in the flags register is clear |
| Floating point unit | Not initialized | Must be initialized before use |
| Cache | Disabled or cache-as-RAM | Depends on platform |

The important security fact is that paging (the hardware mechanism that translates virtual addresses to physical addresses and enforces permissions) is off. There is no isolation. Any code that runs at this point can read or write any physical address the hardware allows.

Understanding the control register values matters for security analysis. CR0 contains bits that enable protected mode and paging. At reset, the protection bit is clear, so the CPU runs in real mode where any program can access any address. The "no-execute" and "write-protect" features that operating systems rely on later are not active. Interrupts are disabled, so no device can interrupt the CPU until firmware explicitly enables interrupts. This means firmware startup is a single-threaded, predictable sequence at first. Firmware must later build page tables and switch to protected mode before it can use modern features such as large memory addressing. The operating system repeats this setup when it takes control from firmware.

### 2.2 The reset vector and firmware ownership

The reset vector points into firmware flash memory. Flash is memory that keeps its contents without power and can be rewritten electrically. The firmware image stored there is the first code the CPU runs. This makes the reset vector a critical trust anchor: if an attacker can change the contents at the reset vector or in firmware flash, they control the machine before any operating system defense exists. Firmware write protection and hardware roots of trust address this. See [[Firmware-Security]] and [[Root-of-Trust]].

## 3. Security analysis: Threats at reset

The reset state is attractive to attackers because no defense software is active. The relevant threats are listed below.

- Firmware modification. An attacker with physical access or a vulnerable update mechanism writes a malicious firmware image. The malicious code executes from the reset vector on every boot. See [[Firmware-Persistence]].
- Reset vector hijack. If firmware flash is writable and unprotected, the jump at the reset vector can be redirected to attacker code.
- Malicious reset injection. Some hardware allows a reset signal to be triggered externally. An attacker who can manipulate hardware may force a reset at a useful moment.
- Cold-boot attacks. After a reset, residual data in RAM may persist briefly. If memory is not cleared, an attacker with physical access can recover keys. This is relevant to disk encryption keys held in memory. See [[BitLocker-Integration]].

> [!warning]+ No operating system protections exist here
>
> At reset there is no address space randomization, no stack protector, no access control, and no signature verification beyond whatever the firmware itself performs. The only protection is hardware configuration and the integrity of firmware flash.

Detection and mitigation focus on preventing unauthorized writes to firmware and verifying firmware integrity. Mechanisms include boot block write protection, hardware-secured boot (such as Intel Boot Guard), firmware signature checks during updates, and measured boot that records firmware hashes in the TPM. See [[Firmware-Integrity-Monitoring]] and [[Measured-Boot]].

### 3.1 Impact of a compromised reset path

If an attacker controls the code at the reset vector, the impact is total and persistent. The attacker's code runs before Secure Boot policy is loaded, before disk encryption keys are requested, and before any security agent starts. It can modify the operating system kernel as it loads, install a bootkit (malware that infects the boot chain), or capture encryption keys as the user types them. Reinstalling the operating system does not remove it because the malicious code lives in firmware flash, not on the disk. Recovery may require a firmware reflash with a clean image or hardware replacement. See [[Bootkits]] and [[Firmware-Persistence]].

A practical mitigation is to combine hardware root of trust with Secure Boot. Hardware root of trust verifies the first firmware code before the main CPU executes it. Secure Boot then verifies the bootloader and kernel. Measured boot records all of it for later attestation. Together these close the gap at reset where no software defense exists.

## 4. Practical implementation: Observing reset-related state

There is no ordinary user command that reads the CPU registers at reset, because those values are gone once firmware starts. However, you can inspect the firmware that owns the reset vector and the resulting boot mode. The examples below are read-only and use illustrative output.

### 4.1 Identify the CPU and firmware interface

```bash
# Show CPU vendor and family information
lscpu

# Show firmware interface version if exposed
cat /sys/class/dmi/id/bios_version
cat /sys/class/dmi/id/bios_vendor
```

Purpose and options. `lscpu` prints CPU architecture, vendor, model, and flags. It needs no special privilege. `/sys/class/dmi/id/bios_version` and `bios_vendor` expose Desktop Management Interface (DMI) information reported by firmware. These files are readable by any user on most distributions, though some distributions restrict them. Expected output is a short string such as a version number and a vendor name. An empty result means the kernel was built without DMI support or the firmware did not provide the value.

### 4.2 Confirm the boot path chosen after reset

```bash
# Determine whether UEFI was used
test -d /sys/firmware/efi && echo "UEFI firmware path" || echo "Legacy firmware path"

# Show the kernel command line passed by firmware or bootloader
cat /proc/cmdline
```

Purpose and options. The directory test is the standard way to detect a UEFI boot. `/proc/cmdline` shows the exact kernel command line chosen by the bootloader. No root is needed. Expected output is a single line of parameters. A security-relevant check is whether parameters such as `init=` or `rd.break` are present, since they can change which code the kernel runs. See [[Linux-Secure-Boot]].

### 4.3 Windows firmware environment

```powershell
# Report whether the OS booted using UEFI
$env:firmware_type

# Show firmware-related system information
Get-ComputerInfo -Property BiosVersion, BiosManufacturer, OsArchitecture
```

Purpose and options. The `$env:firmware_type` environment variable is set by Windows to `UEFI` or `Legacy`. `Get-ComputerInfo` returns firmware version, manufacturer, and architecture. No elevation is required for reading. Expected output is a short table. These values confirm which firmware path the CPU took after reset.

> [!note]+ What cannot be observed
>
> The exact reset vector address and register values are hardware-specific and are documented in processor manuals, not exposed to the operating system. Commands here confirm the firmware that owns the reset path and the mode the OS eventually used, not the raw reset state.

## 5. Advanced topics: Multiple cores, secure reset, and research

Modern processors reset several cores at once. One core, the bootstrap processor, executes the reset vector while other cores, the application processors, wait in a parked state. The bootstrap processor initializes the system and then wakes the others. Firmware must coordinate this carefully, and errors here can cause subtle startup failures.

Some systems support a measured or verified reset. A hardware root of trust verifies the first firmware code before releasing the reset signal to the main CPU. Intel Boot Guard and AMD Platform Secure Processor implement variants of this idea. The verification happens in hardware outside the main CPU, so a compromised firmware flash cannot execute. See [[Root-of-Trust]].

 virtualization changes reset too. A hypervisor emulates the reset state for a guest virtual machine. The virtual CPU starts at a virtual reset vector inside the virtual firmware image. This lets security researchers study boot behavior safely in a virtual machine, and it lets cloud providers offer measured boot to guests through a virtual TPM.

Research topics include formal verification of reset and firmware handoff code, hardware attestation of reset state, and side-channel-resistant clearing of memory after reset. Each aims to reduce trust in code that runs before the operating system.

### 5.1 Reset on ARM systems

ARM-based systems differ from x86 in several ways. The reset vector is often at the start of address space, and the first entries of a vector table hold a stack pointer and the address of the reset handler. Trusted Firmware for ARM (a reference implementation of secure firmware) runs at a higher privilege level called EL3 before handing control to a normal world bootloader such as U-Boot. ARM TrustZone (a hardware isolation feature) creates a secure world separate from the normal operating system. This allows a small trusted firmware to verify the normal boot chain while remaining isolated. The concept mirrors x86 Boot Guard but is built into the processor architecture. See [[Root-of-Trust]].

### 5.2 Limitations of observation

No operating system command can display the raw register values at reset because those values are overwritten within microseconds. The commands in this note confirm the firmware that owned the reset path and the mode the operating system eventually used. To observe reset directly, engineers use a hardware logic analyzer, a joint test action group (JTAG) debugger, or firmware tracing output through a serial port. These tools require physical access and are used in firmware development labs, not on production systems.

## Related notes

- [[Computer-Startup-Process]] — where reset fits in the full sequence.
- [[POST]] — the first firmware task after reset.
- [[BIOS]] and [[UEFI]] — firmware that owns the reset vector.
- [[Firmware-Security]] and [[Firmware-Persistence]] — protecting and attacking firmware.
- [[Root-of-Trust]] — hardware that verifies the first instructions.
- [[TPM-Measurements]] — recording reset and firmware state.

## References

- [Intel 64 and IA-32 Architectures Software Developer's Manual, Volume 3A](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — Intel. Accessed 2026-11-25.
- [AMD64 Architecture Programmer's Manual, Volume 2](https://www.amd.com/en/support/tech-docs) — AMD. Accessed 2026-11-25.
- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
- [Linux kernel documentation: early boot and boot parameters](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Microsoft Learn: UEFI firmware and Windows](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/uefi) — Microsoft. Accessed 2026-11-25.
