---
title: Physical Memory
aliases:
  - RAM
  - Main Memory
  - Physical Address Space
tags:
  - operating-system-security
  - memory-protection
  - hardware
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Physical Memory

> [!info]+ Key idea
>
> Physical memory is the actual random-access memory (RAM) chips installed in a computer, addressed by the CPU through real hardware addresses. The operating system and memory management unit turn these raw addresses into the protected, isolated address spaces that processes see.

## 1. Fundamentals of Physical Memory

Physical memory is the set of memory chips that hold data and instructions the CPU is currently using. It is called "physical" because each byte has a real, tangible location in hardware. The CPU reaches that location by placing a number on the address bus. That number is a physical address (a value that selects a specific byte in the RAM chips).

Think of physical memory as a very large array of numbered slots. If a machine has 8 gigabytes of RAM, it has roughly 8 billion byte-sized slots. Each slot has a unique physical address starting at zero. The memory controller (the hardware that manages data flow to and from RAM) maps those addresses to electrical signals on the memory chips.

Physical memory is volatile. When power is removed, the data disappears. This is different from a hard drive or solid-state disk, which keeps data without power. Volatility matters in security because encrypted keys that live only in RAM may vanish on shutdown, a property that some defences rely on.

Two properties of physical memory shape everything else in this chapter:

- It is finite. There is never enough RAM for all the data all programs want to hold at once.
- It is shared. Every running program, the operating system kernel, and device hardware all compete for the same physical storage.

Because physical memory is shared and finite, the operating system cannot simply give each program the whole RAM. It must divide, protect, and sometimes pretend. The "pretending" is virtual memory, covered in [[Virtual-Memory-OS]].

### 1.1 Types of Physical Memory

Not all physical memory is the same. The main categories you will meet are:

- Dynamic random-access memory (DRAM): the standard main memory in most computers. It stores each bit in a tiny capacitor that must be refreshed constantly. It is cheap and dense but relatively slow compared with the CPU.
- Static random-access memory (SRAM): faster and used for CPU caches. It does not need refreshing but is expensive and takes more space per bit.
- Read-only memory (ROM) and flash: non-volatile memory used for firmware. It is technically physical memory but is not the working RAM this note focuses on.
- Memory-mapped device memory: hardware registers that the CPU accesses using the same address mechanism as RAM. Writing to these addresses controls a device rather than storing ordinary data.

The CPU cache deserves a special mention. It is a small, fast SRAM store that keeps copies of recently used RAM locations. Caches sit between the CPU and main memory. They greatly improve speed but create a subtle security issue: because caches are shared between processes and cores, they can leak timing information. Cache-based side channels are an advanced topic covered later in [[Memory-Protection-Limitations]].

### 1.2 The Physical Address Space

The physical address space is the full range of addresses the CPU can generate for main memory. Its size depends on the address bus width and the memory controller. A 64-bit processor does not necessarily support 2 to the power of 64 bytes of physical memory; real CPUs implement fewer address bits, often 48 to 52. The maximum supported physical memory is therefore far less than the theoretical 64-bit limit.

Physical addresses are not always contiguous. The firmware and operating system describe the usable regions through a map. On x86 systems this map is the advanced configuration and power interface (ACPI) table. Regions reserved for firmware or devices are marked unavailable, so the operating system never tries to store ordinary data there.

The translation from virtual addresses used by programs to physical addresses is the job of the memory management unit (MMU), described in [[MMU]]. Understanding physical memory is the foundation for that translation.

## 2. Technical Internals: How the CPU Reaches Physical Memory

### 2.1 The Memory Access Path

When the CPU needs to read a byte of data, a fixed sequence of events happens. The following diagram shows the path at a simplified level.

```mermaid
flowchart TD
    A["CPU core requests a virtual address"] --> B["MMU checks translation cache"]
    B --> C["Translation found"]
    C --> D["Physical address placed on address bus"]
    D --> E["Memory controller selects RAM chip"]
    E --> F["Data returned to CPU through data bus"]
    B --> G["Translation missing"]
    G --> H["Page table walked in physical memory"]
    H --> D
```

In this diagram the CPU first issues a virtual address. The MMU tries to translate it using a small hardware cache of recent translations called the translation lookaside buffer (TLB). If the translation is present, the physical address is placed on the address bus almost immediately. If not, the MMU performs a page table walk, which reads translation tables from physical memory. That walk is slower, which is why the TLB exists.

Notice that the page tables themselves live in physical memory. The MMU reads them using physical addresses. This is one reason memory protection must be set up carefully from the moment the kernel boots.

### 2.2 DIMMs, Channels, and Ranks

On a real machine, physical memory is organised into dual inline memory modules (DIMMs) plugged into slots. The memory controller groups slots into channels. Using multiple channels in parallel increases bandwidth. Within a DIMM, chips are arranged into ranks, and each rank contains banks. The address is decoded by the memory controller into channel, DIMM, rank, bank, row, and column.

For a security student, the important point is that the operating system sees a flat range of physical addresses, while the hardware scatters those addresses across chips. Software does not normally control that scattering. However, the physical placement can matter for row-hammer attacks, a hardware fault discussed in [[Memory-Protection-Limitations]].

### 2.3 NUMA: Non-Uniform Memory Access

On multi-socket servers, memory attached to one CPU socket is faster for that socket than memory attached to another socket. This is non-uniform memory access (NUMA). The operating system tries to place a process's memory on the same socket where the process runs. NUMA affects performance more than security, but it shows that "physical memory" is not always a single uniform pool.

### 2.4 Kernel Structures That Describe Physical Memory

The Linux kernel tracks physical memory using a structure called the page. Each physical page frame has a metadata structure. The kernel groups contiguous physical memory into zones, such as the direct memory access (DMA) zone and the normal zone. These zones exist because some hardware can only address low physical memory.

When you run the command `free -h`, you see summary information about physical memory and swap. Let us explain that command carefully because it appears throughout this chapter.

```bash
free -h
```

Purpose: display the amount of free and used physical memory and swap space. Syntax: `free` followed by options. The `-h` option means human-readable, so values are shown in units such as GiB rather than raw kilobytes. Privileges: none are required. Expected output: a table with columns named total, used, free, shared, buff/cache, and available, plus a swap row. Common errors: there are effectively none for this simple command; on a very minimal container the `free` utility may not be installed, producing "command not found". Security implication: the values reveal the host's memory size, which is minor information disclosure but useful when deciding whether a workload fits.

You can verify the physical layout more precisely by reading the kernel's memory report.

```bash
cat /proc/meminfo | head -n 5
```

Purpose: print the first five lines of the kernel's memory information. Syntax: `cat` reads a file, and the pipe sends its output to `head`, which keeps the first five lines. Privileges: none. Expected output: lines beginning with MemTotal, MemFree, MemAvailable, Buffers, and Cached. MemTotal is the usable physical memory the kernel sees. This file is part of the proc filesystem described in [[proc-Memory-Inspection]].

## 3. Security Analysis: Threats and Protection

Physical memory is both a resource to protect and a source of risk.

### 3.1 Confidentiality Risks

Anyone who can read physical memory can potentially see secrets held by other programs. In a naive system without virtual memory, a program could scan all of RAM and read another program's passwords. Virtual memory and process isolation prevent this by giving each process its own address space, as explained in [[Process-Address-Space]].

Even with virtual memory, physical memory can leak data in several ways:

- Memory remnants: freed memory is often not erased. A new allocation may still contain the previous owner's data. This is the basis of use-after-free and uninitialised-memory vulnerabilities, covered in [[Use-After-Free]].
- Cold boot attacks: RAM contents persist briefly after power loss. An attacker with physical access can cool the chips and read them. Full-disk encryption keys are the usual target.
- Direct memory access (DMA): devices can read physical memory without going through the CPU. An attacker who plugs in a malicious device could read memory. Input/output memory management units (IOMMUs) defend against this by restricting devices to specific physical regions.

### 3.2 Integrity and Availability Risks

If an attacker can write arbitrary physical memory, they can change kernel data structures or code and gain full control. This is why modern systems enforce memory permissions at the hardware level. The no-execute bit, described in [[NX-Bit]], marks physical pages as non-executable. Supervisor/user bits, described in [[User-and-Supervisor-Permissions]], stop user programs from touching kernel pages.

Availability attacks exhaust physical memory so that legitimate programs cannot allocate. This is a denial-of-service condition. Container and cgroup limits help contain such attacks; that topic belongs to `03-Linux-Security/` and is only mentioned here.

### 3.3 The Trust Boundary

Physical memory is a trust boundary. Everything above it in software must assume that the hardware enforces the rules. If the MMU is misconfigured, or if a hardware bug breaks the rules, software protections fail. This dependency on hardware is a recurring theme in hardware-assisted security such as [[Intel-CET]] and [[ARM-Pointer-Authentication]].

## 4. Practical Implementation: Inspecting Physical Memory on Linux

The following lab steps are safe to run on your own machine or a virtual machine. They only read information.

### 4.1 Reading the Physical Memory Map

The kernel exposes the physical memory map through a file.

```bash
sudo cat /proc/iomem | head -n 20
```

Purpose: show how physical address ranges are assigned to system RAM and devices. Syntax: `sudo` runs the command as root because the file is readable only by privileged users on many systems. `cat` prints the file. `head -n 20` limits the output. Privileges: root or sudo required. Expected output: lines such as `00000000-0009fbff : System RAM` followed by ranges for reserved regions and devices. These exact ranges vary by machine, so treat any sample as illustrative rather than guaranteed. Common errors: permission denied if run without sudo; "No such file" on non-Linux systems. Security implication: the map reveals firmware and device layout, useful for understanding DMA protection.

### 4.2 Checking NUMA Layout

```bash
cat /sys/devices/system/node/possible
```

Purpose: list the NUMA nodes present in the system. Syntax: `cat` reads the sysfs file. Privileges: none. Expected output: a range such as `0` on a single-socket machine or `0-1` on a dual-socket machine. Security implication: minimal, but it confirms the memory architecture you are analysing.

### 4.3 A Small C Program That Reports a Pointer Address

This educational program prints the address of a local variable. It does not exploit anything. It simply shows what an address looks like.

```c
#include <stdio.h>

int main(void) {
    int value = 42;
    printf("address of value: %p\n", (void *)&value);
    return 0;
}
```

Compile and run it with gcc.

```bash
gcc -Wall -Wextra -O0 -o addr_demo addr_demo.c
./addr_demo
```

Purpose of the compile command: `gcc` invokes the GNU C compiler. `-Wall` and `-Wextra` enable extra warnings. `-O0` disables optimisation so the local variable is not optimised away. `-o addr_demo` names the output file. Expected output: a line such as `address of value: 0x7ffd3a4b1234`. That value is a virtual address, not a physical address. A normal user program can never learn the true physical address of its data. This distinction is essential and is explored fully in [[Virtual-Memory-OS]]. Common errors: forgetting the `(void *)` cast produces a compiler warning about an incompatible pointer type; the exact address changes every run when address space layout randomisation is enabled, covered in [[ASLR-OS]].

### 4.4 Safe Compilation Reminder

Even a harmless demo should be compiled with warnings enabled. For any real program, add the protection flags introduced in [[Secure-C-Compilation]]:

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o addr_demo addr_demo.c
```

Each flag adds a layer of defence. `-fstack-protector-strong` inserts stack canaries described in [[Stack-Canaries]]. `-D_FORTIFY_SOURCE=2` adds bounds checks to common library calls. `-Wl,-z,relro,-z,now` hardens the dynamic linking tables. None of these flags change the meaning of this demo, but building the habit early matters.

## 5. Advanced Topics: Hardware and Enterprise Perspectives

### 5.1 Memory Encryption

Some processors encrypt physical memory transparently. AMD calls this secure memory encryption and Intel calls it total memory encryption. The encryption engine sits between the CPU and the DIMMs. Data is encrypted when written to RAM and decrypted when read. This protects against a physical attacker who reads the DIMM contents directly. It does not protect against a program that reads memory through the CPU, because the CPU sees plaintext.

### 5.2 Error Correction and Security

Error-correcting code (ECC) memory detects and fixes bit flips caused by cosmic rays or electrical noise. Reliability is the main goal, but ECC also raises the bar for hardware fault attacks that try to flip a bit in memory to bypass a security check. Not all ECC implementations are equal, and some only detect errors without correcting them.

### 5.3 Physical Memory Forensics

Investigators capture physical memory to find running processes, network connections, and encryption keys. This is the domain of digital forensics, cross-referenced as `09-Digital-Forensics/`. Acquisition tools must access physical memory through a privileged interface because ordinary virtual addresses do not reveal the raw contents. The presence of encryption and IOMMU protections makes acquisition harder over time.

### 5.4 Limitations of Physical-Only Thinking

A common beginner mistake is to assume that a pointer value in a program is a physical address. It is not. It is a virtual address that the MMU translates. All the protections in this chapter operate on virtual addresses and on page metadata. Physical memory is the substrate, but the security boundary lives in the translation layer. Keeping this distinction clear will make [[Page-Tables]], [[MMU]], and [[Paging-and-Memory-Mapping]] much easier to understand.

### 5.5 Historical Note

Early operating systems, such as early versions of DOS, ran programs directly against physical memory with no protection. A buggy program could overwrite any part of memory, including the operating system. The move to protected mode on x86 and to virtual memory in general was driven by the need for stability and security. That history explains why modern CPUs devote so much silicon to memory management.

## Summary

Physical memory is the real RAM in a machine, addressed by physical addresses placed on the address bus. It is finite, volatile, and shared, which forces the operating system to virtualise and protect it. The CPU reaches it through the MMU, which translates virtual addresses using page tables held in physical memory itself. Security depends on hardware rules that mark pages as user or supervisor and readable, writable, or executable. You can inspect memory size and layout with `free`, `/proc/meminfo`, and `/proc/iomem`, and you can observe that user programs only ever see virtual addresses. The next note, [[Virtual-Memory-OS]], explains how those virtual addresses are created.

## References

- [Intel 64 and IA-32 Architectures Software Developer's Manual, Volume 3A: System Programming Guide](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — Intel Corporation. Accessed 2026-11-25.
- [AMD64 Architecture Programmer's Manual, Volume 2: System Programming](https://www.amd.com/en/support/tech-docs/amd64-architecture-programmers-manual) — AMD. Accessed 2026-11-25.
- [Linux kernel documentation: Memory Management](https://www.kernel.org/doc/html/latest/core-api/memory-attributes.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [man7.org: free(1)](https://man7.org/linux/man-pages/man1/free.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [man7.org: proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
