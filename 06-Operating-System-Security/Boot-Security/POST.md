---
title: Power On Self Test
aliases:
  - POST
  - Power-On Self-Test
tags:
  - operating-system-security
  - boot-security
  - firmware
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Power On Self Test

The Power On Self Test (POST) is the first diagnostic routine firmware runs after the CPU leaves its reset state. It checks that essential hardware exists and works before firmware tries to start an operating system.

> [!info]+ Key idea
>
> POST decides whether the machine is healthy enough to boot. If a critical component fails, firmware stops and reports an error through beeps, lights, or a display message. POST does not check software integrity; that is the job of Secure Boot.

## 1. Fundamentals: What POST is and why it exists

When a computer powers on, memory is empty and hardware is unconfigured. Before firmware can load a bootloader, it must know that the CPU, memory, and basic input and output paths work. POST provides that check. It is a sequence of small tests stored in firmware. Each test sets hardware to a known state and checks the result.

POST exists because hardware can fail. A memory module can be loose, a keyboard controller can be dead, or a graphics chip can be missing. Starting an operating system on broken hardware leads to crashes that are hard to diagnose. POST catches the problem early and reports it before software hides the cause.

Two categories of tests are used. A "non-destructive" test does not change hardware state permanently. A "destructive" test writes to memory or registers and must be followed by restoration. Memory tests often write patterns and read them back, then restore the original contents.

> [!note]+ Terminology
>
> A "beep code" is a pattern of short and long tones from the motherboard speaker that identifies a failure category. A "POST code" is a hexadecimal number that firmware writes to a debug port or displays on a two-digit board LED. Both are vendor-specific; consult the motherboard manual.

### 1.1 History of POST

Early IBM PCs used a small speaker to report failures because they had no graphics display during startup. A single beep meant success; repeated beeps meant a memory or video error. Modern firmware still supports beep codes for compatibility, but most systems display a logo or a text message. Server firmware often writes POST codes to a baseboard management controller (a separate small computer on the motherboard that manages the server) so administrators can read them remotely.

### 1.2 What POST checks

The table below lists common POST checks and what each one verifies.

| Check | What it verifies | Typical failure sign |
|---|---|---|
| CPU presence and identification | Processor responds and reports its features | No display, repeated beeps |
| Memory presence and size | Installed RAM is detected and addressable | Memory beep code or halting |
| Memory data integrity | Writes and reads back test patterns | Parity or ECC error report |
| Chipset initialization | Core logic chip responds to configuration | System stops early |
| Video subsystem | Graphics adapter responds | Video beep code |
| Keyboard controller | Input device controller responds | Keyboard error message |
| Storage controllers | Disk controllers are detected | No boot device found |
| Real-time clock | Battery-backed clock works | Date and time reset |

### 1.3 How POST reports failures

Firmware reports POST results through several channels, and understanding them helps during troubleshooting. A modern desktop typically shows a vendor logo and, on failure, a text message such as "No boot device found" or a memory error. A server with a management controller records detailed entries in a system event log that can be read over the network. Motherboards with a two-digit diagnostic display show a hexadecimal code that maps to a stage in the manual. Motherboards with a speaker emit beep codes. Some firmware writes codes to an industry standard I/O port, which a debug card can display.

These channels all run before an operating system exists, so they are the only way to observe early failures. A defender should learn the meaning of the codes for their hardware. A change in reported memory size or a repeated reset reason can indicate tampering as well as hardware failure. See [[Boot-Log-Analysis]].

### 1.4 The role of configuration

POST uses stored configuration to decide what to test. Boot order determines which devices are tried. Memory training values determine how the memory controller is set up. If configuration is corrupted or changed by an attacker, POST may skip a device or accept weaker settings. Firmware passwords protect configuration changes, but they are a weak barrier against physical access. Some firmware can detect configuration changes and log them, which is a useful integrity signal.

## 2. Technical internals: The POST flow

POST runs in stages. The flowchart below shows the general flow with node IDs and quoted labels.

```mermaid
flowchart TD
    A["CPU leaves reset state"] --> B["Execute firmware boot block"]
    B --> C["Initialize CPU cache as temporary memory"]
    C --> D["Check CPU and chipset identity"]
    D --> E["Detect and size system memory"]
    E --> F["Run memory integrity test"]
    F --> G["Initialize video and basic input output"]
    G --> H{"Any critical failure"}
    H -->|Yes| I["Report error by beep or display"]
    H -->|No| J["Configure boot devices"]
    J --> K["Hand off to bootloader"]
```

The boot block is a small section of firmware flash that is mapped to the reset vector. It is kept small so it can be write-protected. It initializes the CPU cache as temporary memory, because RAM is not usable until the memory controller is programmed. It then reads configuration from complementary metal oxide semiconductor (CMOS) memory or non-volatile storage, identifies the CPU and chipset, and programs the memory controller with timing values.

Memory detection reads the serial presence detect (SPD) data on each memory module. SPD is a small chip on the module that records size, speed, and timing. Firmware uses this data to configure the memory controller. A memory integrity test writes a pattern to a sample of addresses and reads it back. If the values differ, POST reports a memory error. Full memory tests can take a long time and are often performed by the operating system or a separate bootable utility rather than every startup.

After memory works, firmware initializes video so it can display messages. It initializes input and storage controllers. If a critical test fails, firmware halts and signals the error. If all critical tests pass, firmware enumerates boot devices and begins the handoff described in [[Computer-Startup-Process]].

### 2.1 Memory testing in detail

Memory testing is the most time-consuming part of POST. A simple test writes a known pattern such as alternating ones and zeros to each address and reads it back. A mismatch indicates a bad bit. More thorough tests use patterns that stress the memory controller, such as walking a single one through every bit position. Error-correcting code (ECC) memory can detect and correct single-bit errors. Firmware may read ECC status registers to learn whether corrections occurred during the test. A high correction count suggests failing hardware.

Because a full memory test can take minutes, desktop firmware often tests only a sample. Dedicated tools run a longer test from a bootable environment. This distinction matters for security: a quick POST does not prove memory is fully healthy, and an attacker who can cause memory errors might hope to go unnoticed. Measuring ECC error counts over time through the operating system provides continuing evidence. See [[Firmware-Integrity-Monitoring]].

### 2.2 The boot device scan

After hardware checks, POST configures boot devices. On a BIOS system, firmware tries devices in configured order and checks each for a valid Master Boot Record. On a UEFI system, firmware reads boot entries and starts the first valid one. The device scan is where an attacker may insert a malicious USB device that firmware tries before the real disk. Physical security and boot order protection therefore belong to this stage. Firmware that supports "boot once from this device" should require authentication for that choice.

### 2.3 POST and firmware modes

Legacy BIOS firmware performs POST through interrupt services and stores results in a small area of memory called the BIOS Data Area. UEFI firmware performs a similar sequence but uses a more structured approach defined by the UEFI specification. UEFI drivers are small modules that initialize specific hardware. The firmware's boot services (interfaces available before the operating system loads) manage these drivers. Security checks can be inserted at this stage: UEFI can verify driver signatures before loading them. See [[UEFI]] and [[Firmware-Security]].

### 2.4 POST results and logs

Firmware may record POST results in non-volatile storage. Server firmware keeps a system event log that includes POST errors. Desktop firmware often discards the results after boot. On Linux, the kernel exposes some firmware-provided tables through the Advanced Configuration and Power Interface (ACPI), which the operating system can read. On Windows, firmware errors may appear in the System event log under sources such as "BugCheck" or vendor-specific entries.

## 3. Security analysis: POST as a trust and attack surface

POST is not a security check, but it matters for security in three ways.

- It establishes the hardware state that later security mechanisms depend on. If memory initialization is manipulated, later isolation can be weakened.
- It runs before any operating system defense. Code executing during POST has full hardware access.
- It can be disrupted. An attacker who damages or reconfigures hardware can cause a denial of service that looks like a hardware failure.

Common weaknesses include outdated firmware with vulnerable drivers, unlocked firmware configuration, and physical access to the motherboard. An attacker with physical access can remove memory modules, change jumpers, or attach hardware that emulates a device. Firmware that does not verify its own drivers can load malicious code during POST. See [[Firmware-Persistence]].

> [!warning]+ POST does not detect malware
>
> POST checks hardware, not software integrity. A bootkit (malware in the boot chain) can pass POST normally. Do not treat a successful POST as evidence that the boot chain is clean. Use Secure Boot and measured boot for that.

Detection focuses on hardware health indicators and firmware logs. Repeated unexplained POST failures, changed memory size, or unexpected reset reasons can indicate tampering or hardware faults. Mitigation includes physical security, firmware write protection, Secure Boot, and measured boot that records the firmware configuration in the TPM. See [[Firmware-Integrity-Monitoring]].

### 3.1 Attack mechanisms at POST

An attacker who can modify firmware can inject code that runs during POST, before Secure Boot keys are read. This code can disable Secure Boot, install a persistent bootkit, or capture secrets later in the boot. Defenses against this rely on hardware root of trust, which verifies the boot block before the CPU executes it. Intel Boot Guard and AMD Platform Secure Processor implement this for x86 systems. ARM TrustZone provides a similar isolated environment. See [[Root-of-Trust]].

## 4. Practical implementation: Observing POST results

POST itself finishes before an operating system loads, so commands run inside the operating system can only read leftover evidence. The examples below are read-only and use illustrative output.

### 4.1 Linux firmware and memory information

```bash
# Show firmware version reported through DMI
sudo dmidecode -t 0
sudo dmidecode -t memory

# Show memory hardware errors reported by the kernel
sudo journalctl -b -k --no-pager | grep -i -E "ECC|EDAC|mce"
```

Purpose and options. `dmidecode` reads Desktop Management Interface tables that firmware provides. `-t 0` shows BIOS information. `-t memory` shows memory devices and sizes. It needs root because the tables are in restricted firmware memory. Expected output includes vendor, version, release date, and a list of memory devices. The `journalctl` pipeline searches kernel messages for memory error terms: ECC (error-correcting code memory), EDAC (error detection and correction), and MCE (machine check exception). Empty output means no such messages were recorded; it does not prove memory is healthy. A common error is `dmidecode: /dev/mem: Permission denied`, which means it was run without root.

### 4.2 Windows firmware and boot status

```powershell
# Show firmware information
Get-ComputerInfo -Property BiosVersion, BiosManufacturer, BiosReleaseDate

# Show system event log entries from firmware and hardware sources
Get-WinEvent -FilterHashtable @{LogName='System'; Level=1,2,3} -MaxEvents 30 |
    Format-Table TimeCreated, ProviderName, Id, Message -AutoSize
```

Purpose and options. `Get-ComputerInfo` reports firmware version, manufacturer, and release date. `Get-WinEvent` reads the System event log. The hash table filters to Error, Warning, and Information levels and limits the result to 30 events. Formatting to a table makes it readable. Reading the event log normally needs no elevation, but some providers require membership in the Event Log Readers group. Expected output is firmware details and a list of recent system events. Firmware or hardware errors may appear with provider names such as "BugCheck" or vendor tools. See [[Boot-Log-Analysis]].

### 4.3 Firmware setup inspection

On many systems you can enter firmware setup by pressing a key during POST, such as Delete or F2. In setup you can view firmware version, Secure Boot state, and boot order. This is a visual procedure, not a command, and it varies by vendor. Record what you observe rather than assuming defaults.

> [!note]+ Safety
>
> Do not change firmware settings on a production machine without authorisation. Changing boot order or disabling Secure Boot can prevent the operating system from starting or weaken security. Use a virtual machine for experiments.

## 5. Advanced topics: POST in servers and virtualization

Server firmware often runs POST through a baseboard management controller and provides a remote console. This lets administrators see POST codes and errors without physical access. It also creates a remote attack surface: the management controller runs its own firmware and has network access. Keeping that firmware updated is important because it runs before the main CPU and outside the operating system's control.

Virtual machines emulate POST. A hypervisor presents virtual firmware to the guest, which runs its own POST sequence and reports success through virtual hardware. Because the "hardware" is software, POST in a virtual machine detects little. Security researchers use this to study boot behavior safely, but it means POST in a guest is not evidence of real hardware integrity.

Research topics include faster POST through parallel hardware checks, cryptographic measurement of POST configuration into the TPM, and firmware resilience against faulty hardware. The goal is to shorten startup while preserving the diagnostic value that POST provides.

### 5.1 Measurement of early state

Trusted boot treats POST configuration as data worth recording. A firmware component can hash boot order, memory settings, and firmware version into a Platform Configuration Register in the TPM before the operating system loads. A verifier can later compare those values with a known-good baseline. If an attacker changed boot order or flashed different firmware, the measurement differs. This approach complements Secure Boot: Secure Boot blocks unsigned code, while measured boot detects configuration changes even when the code is signed. See [[TPM-Measurements]] and [[Platform-Configuration-Registers]].

### 5.2 Troubleshooting POST failures safely

When a machine fails POST, work methodically and avoid destructive steps. Check external power and cables first. reseat memory modules only with the device powered off and unplugged. Remove recently added hardware to isolate a fault. Consult the vendor manual for beep and diagnostic codes rather than guessing. Record the exact code and timing. If malware is suspected, keep the machine off and preserve evidence rather than repeatedly rebooting, because each boot may overwrite volatile evidence. For suspected firmware infection, reflash with a clean vendor image using a trusted machine, or replace the hardware. These steps belong in an authorised lab or repair environment.

## Related notes

- [[Computer-Startup-Process]] — where POST fits in the sequence.
- [[CPU-Reset-State]] — the state before POST begins.
- [[BIOS]] and [[UEFI]] — firmware that implements POST.
- [[Firmware-Security]] — protecting firmware code.
- [[Firmware-Integrity-Monitoring]] — detecting tampering.
- [[Boot-Log-Analysis]] — reading firmware and OS logs.

## References

- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [dmidecode manual](https://www.man7.org/linux/man-pages/man8/dmidecode.8.html) — man7.org. Accessed 2026-11-25.
- [Linux kernel documentation: EDAC](https://www.kernel.org/doc/html/latest/driver-api/edac.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Microsoft Learn: Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: BIOS and UEFI overview](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/uefi) — Microsoft. Accessed 2026-11-25.
- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
