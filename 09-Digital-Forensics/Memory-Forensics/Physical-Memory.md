---
title: Physical Memory
aliases:
  - Physical Address Space
  - System RAM Layout
tags:
  - digital-forensics
  - memory-forensics
  - architecture
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Architecture
difficulty: intermediate
---

# Physical Memory

> [!info]+ Key idea
>
> Physical memory is the actual addressable memory of a machine, including RAM and reserved regions used by firmware and devices. A raw memory capture mirrors this physical address space, so understanding its layout is essential to judging what an image contains and what it misses.

When an examiner opens a raw memory image, the bytes are arranged by physical address. That space is not a single block of RAM. It contains system RAM, gaps, firmware regions, memory-mapped device registers, and reserved areas that vary by hardware and boot configuration. This note explains how physical memory is laid out, how firmware describes it, how tools collect it, and what a forensic examiner can honestly conclude from a physical capture. It complements [[Virtual-Memory]], which explains the per-process view, and [[RAM-Architecture]], which explains the hardware underneath.

## 1. Fundamentals: What Physical Memory Means

### 1.1 A working definition

Physical memory is the set of memory locations that the processor can address directly on the system bus. Each location has a physical address. The collection of valid physical addresses forms the physical address space. On a modern 64-bit system this space is far larger than the installed RAM, because address values are wide but only some ranges are populated or mapped to devices.

Physical memory includes more than main memory. It contains:

- System RAM, which is the DRAM available to the operating system.
- Firmware regions such as the Basic Input/Output System (BIOS) or Unified Extensible Firmware Interface (UEFI) code mapped into the address space.
- Memory-mapped input/output (MMIO) ranges, where device registers appear as addresses.
- Reserved ranges used by platform firmware, such as Advanced Configuration and Power Interface (ACPI) tables.
- Gaps where no device answers to an address.

A capture that reads physical memory typically captures the RAM portions. Reading MMIO ranges can have side effects, so responsible tools avoid or carefully handle them. An examiner should know that a dump labeled "physical memory" usually means the RAM regions exposed through a physical interface, not every address in the space.

### 1.2 Why the physical view matters

Programs never see physical addresses directly. They see virtual addresses translated by the memory management unit. A forensic tool that wants to interpret a process must find that process's page tables and translate virtual addresses into physical ones. Without the physical view, the tool cannot locate the bytes that belong to a process. This is why acquisition tools produce physical images and analysis tools build translation layers on top, as described in [[Volatility-Layer-Architecture]].

The physical view also determines completeness. If the capture tool skips a region, any evidence in that region is absent. If the machine uses more RAM than the tool can address, the image is partial. Recording the reported memory size and comparing it with the image size is a basic validation step.

### 1.3 Physical versus virtual in plain terms

A useful analogy is a city. Physical addresses are the actual street addresses of buildings. Virtual addresses are like a private map given to each resident, where the same name can refer to different buildings for different people. The translation system converts a name on a private map into a street address. A memory image is a photograph of the buildings; it does not include every private map, but it contains the maps that the operating system stored in the buildings.

### 1.4 Core terminology

- A physical address is a location in the system's addressable memory.
- The physical address space is the full range of physical addresses the processor can generate.
- A memory map is a description of which physical ranges are RAM, reserved, or device space.
- The Extended BIOS Data Area (EBDA) is a small region reserved by firmware in legacy systems.
- The Advanced Configuration and Power Interface (ACPI) is a firmware specification that describes hardware and power state through tables in memory.
- The System Management Mode (SMM) is a hidden processor mode used by firmware, with its own memory not visible in a normal capture.
- Unified Memory Access is a design where a device shares the same physical memory as the processor, common in integrated graphics.

> [!note]+ Hidden memory
>
> Some memory is not visible in an ordinary capture. System management memory and memory inside devices are examples. An examiner should state that a capture covers the operating system's visible physical address space, not every byte of storage in the machine.

## 2. Technical Internals: Layout, Firmware Tables, and Access

### 2.1 The physical address map

During boot, firmware builds a map of physical memory. On legacy BIOS systems this is the E820 map, named after the BIOS interrupt used to query it. On UEFI systems the equivalent information is delivered through UEFI memory descriptors. The operating system reads this map and uses it to decide which ranges are usable RAM and which are reserved.

A typical map contains entries such as usable RAM, reserved, ACPI reclaim, ACPI non-volatile, and bad memory. RAM ranges may not be contiguous; there are holes between them. The operating system loads into one of these ranges and manages the rest. A capture tool that reads `/proc/iomem` on Linux sees a kernel view of this map. Windows exposes similar information through kernel structures that tools can decode from a dump.

### 2.2 Address space size and limits

The width of a physical address determines how much memory can be addressed. Older 32-bit systems could address 4 gigabytes without extensions, which forced techniques such as Physical Address Extension (PAE) to reach more memory. A 32-bit operating system with PAE uses larger page table entries and can address more physical memory, though a single process may still be limited. This matters when analyzing an old image: a process may show 32-bit virtual addresses while the system had more than 4 gigabytes of RAM.

Modern 64-bit systems use far wider physical addresses, though implementations limit the actual bits. Large amounts of installed RAM are common in servers. A capture tool must be built to handle images larger than 4 gigabytes; older tools often fail. The examiner records image size and tool capability together.

### 2.3 Firmware structures in memory

Physical memory contains tables that describe the machine. Common examples include:

- The Root System Description Pointer (RSDP), which leads to ACPI tables.
- The Root System Description Table (RSDT) or Extended System Description Table (XSDT), which list other tables.
- The Fixed ACPI Description Table (FADT), which holds hardware register addresses.
- The System Management BIOS (SMBIOS) tables, which describe hardware components.

These tables are structured data that a tool can parse from a physical image. They help identify the machine, its memory layout, and firmware details. They are not usually the target of an investigation, but they support validation of the image and environment.

### 2.4 Memory-mapped input and output

Devices can appear in the physical address space through memory-mapped input/output. Writing to an address may send a command to a device; reading may return status. These ranges are not ordinary storage. A tool that blindly reads every physical address can trigger device side effects. Forensic tools therefore use the memory map to read only RAM ranges, or they use an operating system interface that abstracts the hardware.

Some architectures use a separate input/output space rather than memory-mapped ranges. The x86 family supports both. The examiner rarely needs to distinguish them, but should know that not every address in a dump is necessarily RAM.

### 2.5 How acquisition reaches physical memory

Acquisition tools obtain physical memory through one of several paths:

- A kernel driver that maps physical pages into a readable interface.
- A documented operating system interface such as a crash dump mechanism.
- A hypervisor that exposes a virtual machine's memory to the host.
- A hardware interface using direct memory access.

Each path has a different trust model. A kernel driver runs with high privilege and can be detected or blocked by security software. A hypervisor-based capture sees the guest from outside and may miss state hidden inside the guest. A hardware interface bypasses the operating system but may be limited by hardware protections. These trade-offs are examined in [[Memory-Acquisition-Workflow]].

The following diagram shows the main ways a capture reaches physical memory. The branches illustrate that the image is shaped by the path used.

```mermaid
flowchart TD
  A["Running system with RAM"] --> B{"Capture path"}
  B -->|Kernel driver| C["Map physical pages to file"]
  B -->|OS crash interface| D["Write crash or hibernation dump"]
  B -->|Hypervisor| E["Read guest frames from host"]
  B -->|Hardware DMA| F["Read RAM through device interface"]
  C --> G["Raw physical image"]
  D --> G
  E --> G
  F --> G
  G --> H["Validate size and hash"]
```

The diagram emphasizes that different paths converge on the same kind of output. An examiner must record which path was used because it affects completeness and trust. The validation step at H must never be skipped.

### 2.6 Working sets, standby lists, and modified pages

The operating system does not keep every page of a process in RAM at all times. Pages may be active, on a standby list, modified, or written to a paging file. The working set is the set of pages currently resident for a process. Page states are managed by the memory manager and described in [[Memory-Pages]]. For physical memory analysis, the consequence is that a process's memory may be partly absent from the capture, with the missing parts stored on disk in a paging file. An examiner who needs those parts must acquire the paging file as a separate source and treat it as derived from a different time.

## 3. Forensic Analysis: Reading the Physical View

### 3.1 Observable evidence

From a physical image an examiner observes the structures that the operating system left in RAM. With correct symbol data, a tool can locate process objects, kernel modules, and other structures. Firmware tables can be parsed to identify the hardware. Observables also include the image size and the presence of a header that identifies a dump format. Raw images have no header, so the examiner relies on size and content checks.

### 3.2 Artifact creation and location

Artifacts are created where the operating system allocates memory for them. Process objects live in kernel pools. Page tables live in kernel memory. User data lives in process pages. None of these locations are fixed across boots; address space layout randomization moves them. This is why tools use symbol data and scanning rather than hardcoded addresses. An examiner should treat any claim about a fixed physical address as suspect unless it is tied to a documented structure for that exact build.

### 3.3 Recovery methods and cross-checks

Recovery combines two methods. Symbol-based decoding reads known structures at locations found through pointers and signatures. Scanning searches for object patterns across the image. The first is precise but depends on intact links; the second is broader but noisier. A robust analysis runs both and compares. A process found only by scanning may be a leftover object rather than a running process, a point explored in [[Process-Enumeration]].

### 3.4 Supported and unsupported conclusions

The examiner can conclude that a structure existed in memory at capture time. The examiner cannot conclude that the structure was active, that it was created by a particular person, or that bytes now present were present earlier. Reserved and stale regions may hold old data. A value found in RAM might be a current credential or a remnant of a previous one. Statements must be tied to the live structure that contained the value.

### 3.5 Alternative explanations and reliability

A region that looks like a process object may be a freed object not yet overwritten. A table that looks like a memory map may be a leftover from an earlier boot. Reliability increases when independent structures agree. Record the alternative explanation for each important artifact and state which evidence favors one interpretation over another.

### 3.6 Correlation

Physical memory findings should be checked against the memory map, installed RAM records, and the acquisition method. A raw image much smaller than installed RAM indicates a partial capture. An image with unexpected gaps may reflect a tool that skipped reserved ranges. [[Memory-Dump-Formats]] explains how some formats record this metadata, which helps validate the image.

## 4. Practical Implementation: Inspecting the Physical Map

### 4.1 Objective and dependencies

The goal is to read the physical address map on a Linux laboratory system and to parse a small raw image header in Python. Commands are read-only and run with authorization. No personal data is used.

Reading the kernel's view of physical ranges:

```bash
cat /proc/iomem | head -n 30
cat /sys/firmware/memmap/*/type 2>/dev/null | sort | uniq -c
```

The first command prints physical address ranges with labels such as System RAM and Reserved. The second attempts to read the firmware memory map exported by the kernel and counts the entry types. Both are read-only. Expected output is a list of ranges and a count of types. Interpretation: the System RAM ranges define what a raw capture should contain. A limitation is that these interfaces may be restricted by permissions, and the map reflects the current boot, not the image if analyzing a file from another machine.

### 4.2 Parsing a raw image for firmware markers

This Python script searches a raw image for the ACPI Root System Description Pointer signature. The signature is a well-documented marker used to locate firmware tables. The script uses standard library only.

```python
from pathlib import Path

image = Path("/lab/sample.mem")
signature = b"RSD PTR "
hits = []
with image.open("rb") as handle:
    offset = 0
    while True:
        chunk = handle.read(8 * 1024 * 1024)
        if not chunk:
            break
        start = 0
        while True:
            pos = chunk.find(signature, start)
            if pos == -1:
                break
            hits.append(offset + pos)
            start = pos + 1
        offset += len(chunk)

print("rsdp_offsets", [hex(h) for h in hits[:10]])
print("total_hits", len(hits))
```

The script opens the image read-only, scans in chunks for the eight-byte ACPI signature, and prints the first ten offsets in hexadecimal plus the total count. Expected output is a list of offsets and a count. Interpretation: one or a few hits at plausible low addresses support the presence of ACPI firmware tables. Many scattered hits may be stale copies. The script does not parse the table or validate checksums, so it proves only that the marker bytes exist. Validation label: `NOT_TESTED`.

### 4.3 Evidence-integrity implications

All reads are from a working copy. The original image is stored read-only and hashed. Parsing does not change the file. Every result is labeled with the tool and script version. If any write were needed, it would go to a separate output directory, never to the image.

## 5. Advanced: Complex Physical Environments

### 5.1 Virtualization and nested layers

In a virtual machine, the guest's physical memory is itself a file or region on the host. A capture from inside the guest sees the guest's physical view. A capture from the host sees the guest's frames as the hypervisor presents them. The two may differ because of ballooning, where the hypervisor reclaims guest memory, or because of transparent page sharing. An examiner must state which layer was captured. Virtual machine memory forensics is a distinct and active research area.

### 5.2 Non-uniform memory access and large servers

On a non-uniform memory access (NUMA) server, memory is attached to specific processors. The operating system tries to keep a process's memory near the processor running it. A raw image from such a system presents a combined physical address space, but the mapping to nodes is not obvious. Claims about which node held a value require hardware-specific data that an ordinary dump may not contain.

### 5.3 Memory with backup power

Non-volatile dual in-line memory modules retain data using backup power. They bridge the volatile and persistent categories. A machine with such modules may keep memory across a shutdown, changing the order of acquisition decisions. The examiner should document the memory technology and adjust the plan. Do not assume volatility without checking the hardware.

### 5.4 Anti-forensic considerations

An attacker with kernel privileges can manipulate physical memory, hide objects, or trigger a crash that changes what a later capture contains. Direct memory access attacks can read memory without the operating system's knowledge. Defenses such as input-output memory management units restrict such access. An examiner should treat a capture as evidence of state at one moment under a given acquisition method, not as an unquestionable record.

## Summary

Physical memory is the addressable memory of the machine, including RAM and reserved regions. Firmware describes its layout, the operating system manages it, and acquisition tools expose it as a raw image. A capture covers the RAM regions visible through the chosen path, not necessarily every byte in the system. Understanding this view lets an examiner validate an image, interpret translation structures, and state honest limits. The software view is developed in [[Virtual-Memory]].

## References

- [Intel 64 and IA-32 Architectures Software Developer's Manual](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — Intel. Accessed 2026-11-27.
- [Advanced Configuration and Power Interface Specification](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-27.
- [Linux Documentation: /proc/iomem](https://www.kernel.org/doc/Documentation/filesystems/proc.txt) — The Linux Kernel Organization. Accessed 2026-11-27.
- [UEFI Specification](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-27.
- [The Art of Memory Forensics](https://www.wiley.com/en-us/The+Art+of+Memory+Forensics-p-9781118825098) — Ligh, Case, Levy, and Richard. Wiley. 2014. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
