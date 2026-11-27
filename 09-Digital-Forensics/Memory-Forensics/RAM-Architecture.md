---
title: RAM Architecture
aliases:
  - Random Access Memory Architecture
  - DRAM Organization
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

# RAM Architecture

> [!info]+ Key idea
>
> Random access memory (RAM) is built from tiny capacitors arranged in grids and organized into ranks and channels. Understanding this hardware explains why memory is fast, why it fades after power loss, and what a forensic capture can and cannot recover.

Memory forensics begins with the physical medium. To interpret a memory image, an examiner should understand what the bytes represent at the hardware level, how the processor reaches them, and why data vanishes. This note explains dynamic random access memory (DRAM), the dominant technology for main memory, and the surrounding architecture that connects it to the processor. It connects hardware behavior to forensic consequences such as cold-boot decay, acquisition timing, and the difference between physical and virtual views of memory.

## 1. Fundamentals: What RAM Is and Why It Exists

### 1.1 A working definition

Random access memory is working storage that the processor can read and write quickly. The phrase "random access" means the processor can reach any location in roughly the same amount of time, unlike a tape that must be wound to a position. Main memory in modern computers is almost always dynamic random access memory (DRAM), so the two terms are often used loosely as synonyms.

DRAM stores each bit as electrical charge in a tiny capacitor controlled by a transistor. A charged capacitor represents one value and a discharged capacitor represents another. Because charge leaks away, DRAM must be refreshed thousands of times per second. This need for refresh is the reason memory is volatile: when power stops, refresh stops, and charge drains. The residence time of data after power loss is called remanence, and it is the physical basis for cold-boot attacks and forensic urgency.

### 1.2 Why a computer needs RAM

A processor is much faster than a disk. If every instruction had to wait for a disk, the machine would crawl. RAM bridges the gap. It holds the instructions and data that the processor is using right now. Programs are loaded from disk into RAM before they run. The operating system keeps its own structures in RAM. Everything an examiner finds in a memory capture exists there because the system needed it close at hand.

RAM is also the boundary between the software view and the hardware view. Programs use virtual addresses, while the memory chips use physical addresses. A hardware unit translates between them. This translation is the subject of [[Virtual-Memory]] and [[Page-Tables]]. The hardware view is covered in [[Physical-Memory]].

### 1.3 The memory hierarchy in plain terms

A computer has several kinds of storage, and each one trades speed for capacity and cost:

- Registers are tiny storage cells inside the processor. They hold the values an instruction is using now and disappear on reset.
- Cache levels (L1, L2, L3) are small, fast memory close to the processor. They hold copies of recently used RAM locations.
- Main memory (DRAM) holds the operating system, applications, and data in active use.
- Persistent storage (solid-state drives and hard disks) holds data across power cycles.

A forensic capture of RAM does not include registers or cache in any complete way. It captures the contents of DRAM as exposed through physical address space. Some tools can also collect CPU register state through a crash mechanism, but that is a separate and more complex acquisition path. An examiner should state clearly which layers a capture covers.

> [!note]+ Why hierarchy matters to forensics
>
> A value may exist in a register, in several cache levels, and in DRAM at the same time. A capture sees the DRAM copy. The register copy may be newer. This is one reason a snapshot is not a perfect record of the last instruction.

### 1.4 A simple analogy

Think of a desk and a filing cabinet. The desk is RAM: it holds the papers you are working on, and you can reach them instantly. The filing cabinet is the disk: it holds everything, but retrieving a paper takes time. When you leave work, the desk is cleared; the cabinet stays. A memory forensic examiner photographs the desk before it is cleared. The photograph is the memory image.

## 2. Technical Internals: How DRAM Is Built and Reached

### 2.1 The DRAM cell and array

A single DRAM bit is one capacitor and one transistor, often called a one-transistor one-capacitor cell. The transistor acts as a switch that connects the capacitor to a bit line. The array is arranged in rows and columns. To read a bit, the memory controller activates a row, which connects every capacitor in that row to its bit line. Sense amplifiers detect the small charge differences and hold the row data temporarily.

Activating a row destroys the charge in that row, so reading is also a refresh operation. Writing charges or discharges selected capacitors. Because the charge is small and leaks, the controller refreshes every row at regular intervals. Typical refresh windows are on the order of tens of milliseconds, though exact values depend on the device. The examiner does not need the exact number; the practical point is that data decays quickly without power and refresh.

### 2.2 Ranks, banks, chips, and modules

DRAM chips are grouped into modules that plug into the motherboard. Common forms include dual in-line memory modules (DIMMs) and small outline DIMMs (SODIMMs) used in laptops. Inside a module, chips are organized into ranks. A rank is a set of chips that together provide the full data width the processor requests, often 64 bits. Multiple ranks let the controller interleave accesses.

Each rank contains banks, and each bank contains rows and columns. The memory controller selects a channel, a rank, a bank, a row, and a column to reach a location. This organization allows many operations to overlap, which raises bandwidth. Errors in one chip can be corrected if the module supports error-correcting code (ECC), which stores extra bits and uses them to detect and fix single-bit errors.

### 2.3 Channels, bandwidth, and the memory controller

Modern processors include the memory controller on the processor die, a design that reduces latency. The controller connects to one or more memory channels. Each channel is an independent path to a set of modules. More channels increase bandwidth, which is the rate at which data moves between memory and processor.

The controller also handles refreshes, timing, and the mapping from physical addresses to the rank, bank, row, and column. Non-uniform memory access (NUMA) systems have memory attached to specific processors. Access to local memory is faster than access to memory attached to another processor. This matters in servers and affects where data lives, though a memory image usually presents a combined physical address space rather than exposed NUMA distance information.

### 2.4 Synchronous dynamic RAM generations

Main memory is synchronous dynamic random access memory (SDRAM), meaning it operates in step with a clock. Generations include DDR, DDR2, DDR3, DDR4, and DDR5, where DDR stands for double data rate, meaning data moves on both clock edges. Each generation changes voltage, signaling, and density. The examiner rarely needs generation details, but should know that types are not interchangeable and that timing and density vary widely across machines.

### 2.5 Static RAM and other memory types

Static random access memory (SRAM) uses a different design that holds a bit with a small circuit rather than a capacitor. It does not need refresh and is faster, but it is larger and more expensive, so it is used for processor cache rather than main memory. Read-only memory (ROM) and flash memory hold firmware and are non-volatile. Some systems use non-volatile dual in-line memory modules that behave like DRAM but retain data with backup power. These blur the line between volatile and persistent storage and require special handling during acquisition.

### 2.6 How the processor reaches memory

The processor does not usually address DRAM directly with the addresses programs use. It uses virtual addresses that are translated by the memory management unit (MMU) into physical addresses. The translation uses page tables held in memory and cached in a translation lookaside buffer (TLB). A memory capture sees physical memory. To interpret a process's virtual address, a tool must reconstruct the page tables for that process. Volatility 3 performs this through translation layers, described in [[Volatility-Translation-Layers]].

The following diagram shows the path from a program's address to a DRAM cell. Each step is a place where the view of memory changes.

```mermaid
flowchart TD
  A["Program uses virtual address"] --> B["MMU consults translation cache"]
  B --> C{"Translation found"}
  C -->|Yes| D["Physical address formed"]
  C -->|No| E["Page table walk in memory"]
  E --> D
  D --> F["Memory controller selects channel"]
  F --> G["Controller selects rank and bank"]
  G --> H["Row activated and sense amplifiers read"]
  H --> I["Data returned to processor"]
```

The diagram separates the software path (A through E) from the hardware path (F through H). A memory image contains the bytes at H and the page tables at E, but not the transient values in the translation cache. That distinction explains why a tool must rebuild translations instead of trusting cached state.

## 3. Forensic Analysis: What Hardware Behavior Means for Evidence

### 3.1 Observable evidence

An examiner observing a memory image sees bytes in physical address order. Observables include the size of the capture, the presence of an operating system signature or symbol match, and the presence of recognizable structures. Hardware details such as channel layout are not directly observable in an image. They influence how the image was produced and how fast data decayed, but they are not fields in the dump.

### 3.2 Volatility and decay

Dynamic random access memory remanence is the persistence of charge after power is removed. The time varies widely with temperature and device conditions. Cooling the chips slows leakage, a technique used in laboratory research known as cold-boot collection. In ordinary casework, the safe assumption is that data is gone quickly and that waiting makes capture worse. An examiner must not claim an exact decay time without a measured test on the same hardware under the same conditions.

> [!warning]+ Do not rely on cold-boot lore
>
> Remanence depends on temperature, hardware, and timing. Present it as a reason to act quickly, not as a guarantee that a powered-off machine can still be read. Any cold-boot procedure must be validated in a laboratory and authorized for the case.

### 3.3 Supported and unsupported conclusions

From RAM architecture an examiner can support statements about what a capture covers and how quickly it should be taken. The examiner cannot infer what a value was before the capture, cannot recover data that decayed, and cannot read processor registers from a plain memory dump. Claims about exactly when a process last ran require timestamps from structures, not from hardware assumptions.

### 3.4 Alternative explanations and reliability

Data in a memory image may be stale. A page that a process freed may still hold old bytes until the memory is reused. This is why strings and fragments must be treated cautiously. A password found in memory might be current, or it might be a leftover from a previous authentication. Reliability rises when a value appears in a live structure that the operating system is actively using.

### 3.5 Correlation with other sources

Hardware observations rarely stand alone. An examiner correlates the detected memory size with the system's installed memory from inventory records, and the operating system build with symbol tables. A mismatch may mean a partial capture or a wrong profile. [[Memory-Dump-Formats]] explains how format headers record size and layout. [[Memory-Acquisition-Workflow]] explains how the capture method affects completeness.

## 4. Practical Implementation: Observing Memory Size and Content

### 4.1 Objective and dependencies

The goal is to confirm the physical memory size reported by a system and to inspect a small raw capture for structure. The example uses Linux because its interfaces are simple and documented. Commands are run in an authorized laboratory. No command modifies the source; reads are from public interfaces only.

Checking reported memory and mapping:

```bash
grep -E 'MemTotal|MemAvailable' /proc/meminfo
sudo cat /proc/iomem | head -n 20
```

The first command reads total and available memory from a kernel interface that reports memory statistics. Expected output is two lines with values in kilobytes. The second command lists the physical address map, including system RAM regions and reserved ranges. It needs elevated privileges. Expected output is a set of address ranges with labels. Interpretation: the map shows which physical address ranges correspond to RAM, which informs whether a raw image covers the full installed memory. A limitation is that the map reflects the running kernel's view, not the hardware's maximum.

### 4.2 A Python look at a raw capture

This script reads a raw memory file in chunks and reports its size and whether it contains a recognizable marker. It uses only the standard library.

```python
from pathlib import Path

image = Path("/lab/sample.mem")
marker = b"MZ"
count = 0
with image.open("rb") as handle:
    while True:
        chunk = handle.read(4 * 1024 * 1024)
        if not chunk:
            break
        start = 0
        while True:
            pos = chunk.find(marker, start)
            if pos == -1:
                break
            count += 1
            start = pos + 1

print("size_bytes", image.stat().st_size)
print("mz_markers", count)
```

The script opens the image read-only and scans for the two-byte sequence "MZ", which marks the start of a portable executable (PE) file format used by Windows. It counts occurrences but does not claim they are valid files. Expected output is the image size and a count. Interpretation: a nonzero count suggests executable images may be present as complete or partial files, but the count alone proves nothing. A limitation is that "MZ" also occurs by chance inside other data. Evidence integrity is preserved because the file is opened in binary read mode only. Validation label: `NOT_TESTED`.

### 4.3 Mermaid grammar note

All diagrams in this note use node identifiers with quoted labels, for example `A["Program uses virtual address"]`. No semicolons appear in diagram text. This follows the vault rule that keeps Mermaid parsing reliable.

## 5. Advanced: Hardware-Aware Acquisition and Research

### 5.1 Acquisition methods that depend on hardware

Some acquisition methods rely on hardware behavior. Direct memory access (DMA) lets a device read memory without the processor, which is the basis for certain forensic and attack tools. FireWire and Thunderbolt interfaces historically allowed DMA-based memory reading, though modern operating systems restrict this with input-output memory management units. Hypervisor-based capture reads a virtual machine's memory from outside the guest. Each method has a different trust boundary and produces a different image. [[Memory-Acquisition-Workflow]] compares them.

### 5.2 Error-correcting memory and hidden bits

ECC memory stores extra parity or check bits. A raw capture generally exposes the data bits, not the ECC bits. Some research examines ECC bits for residue, but this is not standard practice. An examiner should not claim to have recovered ECC information from an ordinary dump.

### 5.3 Encryption and memory

Encryption in memory interacts with hardware. Full disk encryption keys reside in DRAM while a volume is mounted. Self-encrypting drives handle keys inside the drive, changing what appears in memory. Hardware security modules and trusted platform modules protect keys outside ordinary addressable memory. Understanding the hardware boundary prevents overclaiming what a capture contains.

### 5.4 Research and validation

Hardware claims should be validated on the actual device. An examiner who needs to rely on remanence time, channel layout, or DMA behavior should run a controlled test with identical hardware and record the method and result. Published research provides starting points, not substitutes for validation. Record the operating system version, memory technology, and tool version in the case notes.

## Summary

RAM is volatile because DRAM stores bits as charge that leaks. It is organized into cells, arrays, banks, ranks, and channels, reached through a memory controller and a virtual-to-physical translation layer. These facts explain why memory must be captured early, why a dump shows a snapshot rather than a history, and why tools must rebuild translation structures. The next notes separate the physical view in [[Physical-Memory]] from the software view in [[Virtual-Memory]].

## References

- [DDR5 SDRAM Standard](https://www.jedec.org/standards-documents/docs/jesd79-5b/) — JEDEC Solid State Technology Association. 2024. Accessed 2026-11-27.
- [Intel 64 and IA-32 Architectures Software Developer's Manual](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — Intel. Accessed 2026-11-27.
- [AMD64 Architecture Programmer's Manual](https://www.amd.com/en/support/tech-docs.html) — Advanced Micro Devices. Accessed 2026-11-27.
- [The Art of Memory Forensics](https://www.wiley.com/en-us/The+Art+of+Memory+Forensics-p-9781118825098) — Ligh, Case, Levy, and Richard. Wiley. 2014. Accessed 2026-11-27.
- [Cold Boot Attacks on Encryption Keys](https://www.usenix.org/legacy/event/sec08/tech/full_papers/halderman/halderman.pdf) — Halderman et al. USENIX Security Symposium. 2008. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
