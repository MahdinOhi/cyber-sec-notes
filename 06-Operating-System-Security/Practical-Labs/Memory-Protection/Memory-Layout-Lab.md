---
title: Memory Layout Lab
aliases:
  - Process Address Space Lab
  - ELF Memory Layout Exercise
tags:
  - operating-system-security
  - memory-protection
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Memory Layout Lab

> [!info]+ Key idea
>
> A running process sees a private virtual address space divided into regions with different purposes and permissions. In this lab you map a small C program's text, data, BSS, heap, mapping, and stack regions to what the Linux kernel reports in `/proc/self/maps` and what the ELF executable declares in its program headers.

## Title and Objective

This lab is titled "Exploring the Linux process address space". Its objective is to make the abstract idea of a memory layout visible with ordinary user-space tools. You will compile a small C program, print the addresses of its functions, global variables, heap allocation, and stack variables, then compare those addresses with the kernel's own map of the process. You will also read the executable's ELF program headers to learn which parts of the file become which memory regions.

By the end of this lab you will be able to:

1. Name the main regions of a Linux process address space and state their purpose.
2. Read `/proc/<pid>/maps` and explain each column of a mapping line.
3. Relate ELF program headers such as `LOAD` and `GNU_STACK` to runtime regions.
4. Explain why a non-PIE and a PIE build place the same code at different addresses.
5. Identify which regions are executable, which are writable, and why the distinction matters.

The theory behind this lab is in [[Virtual-Memory-OS]], [[Process-Address-Space]], [[Memory-Segments]], and [[proc-Memory-Inspection]].

## Difficulty

Beginner to intermediate. You need basic C syntax and comfort with a Linux shell. No kernel programming is required, and no exploit development is involved.

## Learning Outcomes

After finishing this lab you can describe how the kernel turns an ELF file into a set of virtual memory areas, interpret a maps entry such as `rw-p` or `r-xp`, and predict the effect of compiler and linker options on where code and data land. You can also explain the security value of separating writable data from executable code.

## Prerequisites

- An Ubuntu 24.04 LTS virtual machine with snapshot support.
- `gcc` 13.x and the `binutils` package (`readelf`, `objdump`).
- Basic C knowledge: variables, functions, `printf`, and pointers.
- Familiarity with `cat`, `grep`, and shell redirection.
- Completion of the theory notes [[Virtual-Memory-OS]] and [[Memory-Segments]].

## Required Tools

| Tool | Minimum version | Purpose in this lab | Install or check command |
|---|---|---|---|
| `gcc` | 13.x | Compile the demonstration program | `gcc --version` |
| `readelf` | 2.4x | Show ELF headers and program headers | `readelf --version` |
| `objdump` | 2.4x | Show section headers and symbols | `objdump --version` |
| `/proc` filesystem | kernel 6.x | Expose the live process map | `cat /proc/self/maps` |
| `setarch` | util-linux 2.39 | Disable ASLR for stable addresses in the VM | `setarch --help` |

All tools are standard in an Ubuntu 24.04 desktop or server installation. If a tool is missing, install it with `sudo apt install build-essential binutils util-linux` inside the VM.

## Lab Environment

> [!warning]+ Isolated lab only
>
> Work inside a dedicated Ubuntu VM. Take a snapshot named `layout-clean` before you begin. Do not change kernel settings on the host, and do not run the demonstration programs outside the VM. All commands and output shown in this lab are illustrative baselines prepared for the textbook. They were not executed in the writing environment, so verify syntax against your installed versions before use.

The VM needs no network access and no elevated privileges beyond `sudo` for installing packages. The whole exercise lives in one directory, `~/oslabs/memory-layout`, and produces ordinary files that can be deleted at the end.

## Initial Configuration

Create the workspace, take a snapshot, and confirm the toolchain:

```bash
# Purpose: create an isolated workspace and record the tool versions.
mkdir -p ~/oslabs/memory-layout
cd ~/oslabs/memory-layout
gcc --version | head -n 1
readelf --version | head -n 1
uname -m
cat /proc/sys/kernel/randomize_va_space
```

`gcc --version` prints the compiler release, for example `gcc (Ubuntu 13.2.0-... ) 13.2.0`. `uname -m` prints the machine architecture, usually `x86_64`. The last command prints `2` on a typical Ubuntu system, meaning full address-space randomisation is active. If it prints `0`, randomisation is disabled; that is fine for this lab because you will explicitly disable it anyway when you want stable numbers.

Create a helper alias for the stable-address run. It only affects the command it prefixes:

```bash
# Purpose: run one program without address randomisation for repeatable output.
setarch "$(uname -m)" -R ./layout
```

The `-R` option asks `setarch` to disable ASLR for the child process. This works only inside the lab VM and only for unprivileged programs.

## Safety Requirements

- Use a VM snapshot. Never modify `/proc/sys/kernel/randomize_va_space` with `sudo sysctl -w` on the host; use the per-process `setarch -R` form instead.
- Run programs as a normal user. No root access is needed after package installation.
- Disable core dumps for the session with `ulimit -c 0` so a crash cannot leave large files.
- This lab contains no exploit code. It reads addresses that the operating system already exposes to the process itself.
- All output in this lab is labelled illustrative. Treat exact addresses as examples, not as values you should expect to match.

## Step-by-Step Procedure

1. Create the source file `layout.c` from the code in the Commands and Scripts section.
2. Compile two versions: a non-PIE build with fixed addresses, and a normal PIE build. Use `gcc -g -O0 -fno-pie -no-pie` for the first and `gcc -g -O0` for the second.
3. Run the non-PIE build under `setarch -R` and record the six printed addresses.
4. Run it again and confirm the addresses are identical. This shows that removing randomisation produces stable positions.
5. Run the PIE build twice without `setarch` and confirm the addresses change. This shows ASLR in action.
6. Compare the printed addresses with the selected `/proc/self/maps` lines printed by the program itself.
7. Run `readelf -lW layout` and locate the `LOAD` segments. Match the `R E` segment to text, the `RW` segment to data and BSS, and the `GNU_STACK` line to the stack permission.
8. Run `objdump -h layout` and note how sections such as `.text`, `.rodata`, `.data`, and `.bss` are grouped into segments.
9. Run `size layout` to see the sizes of text, data, and BSS in bytes.
10. Write a short note in `observations.txt` explaining which region each printed address belongs to.

## Commands and Scripts

Save this as `layout.c`. The program prints addresses of representative objects and then prints the kernel's own view of its mappings.

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int global_init = 42;
int global_uninit;
const char rodata_msg[] = "lab read-only data";

static void show_stack_frame(int depth)
{
    int local = depth;
    printf("stack local at depth %d: %p\n", depth, (void *)&local);
    if (depth < 2) {
        show_stack_frame(depth + 1);
    }
}

int main(void)
{
    int stack_var = 7;
    char *heap_buf = malloc(64);
    FILE *maps;
    char line[512];

    printf("text   main:           %p\n", (void *)&main);
    printf("rodata message:        %p\n", (void *)rodata_msg);
    printf("data   global_init:    %p\n", (void *)&global_init);
    printf("bss    global_uninit:  %p\n", (void *)&global_uninit);
    printf("heap   malloc(64):     %p\n", (void *)heap_buf);
    printf("stack  stack_var:      %p\n", (void *)&stack_var);
    show_stack_frame(0);

    maps = fopen("/proc/self/maps", "r");
    if (maps == NULL) {
        perror("fopen /proc/self/maps");
        return 1;
    }
    printf("\n--- selected /proc/self/maps lines ---\n");
    while (fgets(line, sizeof line, maps) != NULL) {
        if (strstr(line, "[heap]") != NULL ||
            strstr(line, "[stack]") != NULL ||
            strstr(line, "layout") != NULL) {
            printf("%s", line);
        }
    }
    fclose(maps);
    free(heap_buf);
    return 0;
}
```

Compile and run it with these commands. Each comment states the purpose and the expected result.

```bash
# Purpose: build a non-PIE binary with symbols and no optimisation.
# -g adds debug symbols, -O0 keeps code simple, -fno-pie -no-pie fix the load address.
gcc -g -O0 -fno-pie -no-pie -o layout layout.c

# Purpose: build the distribution default PIE binary for comparison.
gcc -g -O0 -o layout-pie layout.c

# Purpose: run twice with randomisation disabled and capture both outputs.
ulimit -c 0
setarch "$(uname -m)" -R ./layout > run-fixed-1.txt
setarch "$(uname -m)" -R ./layout > run-fixed-2.txt

# Purpose: run the PIE build twice with normal randomisation.
./layout-pie > run-pie-1.txt
./layout-pie > run-pie-2.txt

# Purpose: show the first run and compare the two fixed runs.
cat run-fixed-1.txt
diff run-fixed-1.txt run-fixed-2.txt && echo "fixed addresses match"

# Purpose: inspect ELF program headers, section headers, and sizes.
readelf -lW layout
objdump -h layout
size layout
```

The `diff` command prints nothing and `echo` reports a match when the two fixed runs are identical. When you compare the two PIE runs, expect differences on most address lines.

## Expected Output

Illustrative output from `setarch "$(uname -m)" -R ./layout` on an x86_64 Ubuntu 24.04 VM:

```text
text   main:           0x401186
rodata message:        0x402010
data   global_init:    0x403010
bss    global_uninit:  0x40302c
heap   malloc(64):     0x4052a0
stack  stack_var:      0x7fffffffe01c
stack local at depth 0: 0x7fffffffdff0
stack local at depth 1: 0x7fffffffdfe0
stack local at depth 2: 0x7fffffffdfd0

--- selected /proc/self/maps lines ---
00400000-00401000 r--p 00000000 08:01 131080  /home/lab/oslabs/memory-layout/layout
00401000-00402000 r-xp 00001000 08:01 131080  /home/lab/oslabs/memory-layout/layout
00402000-00403000 r--p 00002000 08:01 131080  /home/lab/oslabs/memory-layout/layout
00403000-00404000 rw-p 00003000 08:01 131080  /home/lab/oslabs/memory-layout/layout
00404000-00425000 rw-p 00000000 00:00 0       [heap]
7ffff7dc0000-7ffff7de0000 rw-p 00000000 00:00 0
7ffffffde000-7ffffffff000 rw-p 00000000 00:00 0 [stack]
```

These addresses and offsets are examples. Real values depend on the compiler, linker, kernel, and randomisation state. The structural facts are what matter: text is readable and executable but not writable, data is readable and writable but not executable, the heap follows the file mappings, and the stack sits near the top of the user address space.

Illustrative excerpt from `readelf -lW layout`:

```text
Program Headers:
  Type           Offset   VirtAddr           PhysAddr           FileSiz  MemSiz   Flags  Align
  LOAD           0x000000 0x0000000000400000 0x0000000000400000 0x0005e0 0x0005e0  R E    0x1000
  LOAD           0x002e10 0x0000000000403e10 0x0000000000403e10 0x000260 0x000268  RW     0x1000
  GNU_STACK      0x000000 0x0000000000000000 0x0000000000000000 0x000000 0x000000  RW     0x10
```

The first `LOAD` segment carries `R E` flags and becomes the executable mapping. The second carries `RW` and becomes the writable data mapping. `GNU_STACK` records stack permissions; a modern toolchain normally emits `RW` here and relies on separate mechanisms for non-executable stacks.

## Technical Explanation

A process does not address physical memory directly. The CPU's memory management unit (MMU) translates each virtual address to a physical frame using page tables maintained by the kernel. Each process has its own page tables, so the same virtual address in two processes refers to different physical memory. This private view is the process address space.

The kernel groups contiguous virtual pages with similar properties into virtual memory areas. The file `/proc/<pid>/maps` lists those areas. Each line has the form `start-end perms offset dev inode pathname`. The `perms` field contains four characters: `r` for readable, `w` for writable, `x` for executable, and `p` for private or `s` for shared. A mapping labelled `r-xp` can be executed but not written, which blocks many forms of code injection.

The following diagram shows the regions from low to high addresses on a typical x86_64 Linux process. Real gaps are large and randomisation shifts the positions.

```mermaid
flowchart TB
    H["High addresses near 0x7fff"] --> ST["Stack, grows downward"]
    ST --> MM["Mapping region for libraries and mmap"]
    MM --> GP["Unmapped gap"]
    GP --> HE["Heap, grows upward"]
    HE --> BS["BSS, zero filled globals"]
    BS --> DA["Data, initialized globals"]
    DA --> RO["Rodata, string constants"]
    RO --> TX["Text, executable instructions"]
    TX --> LO["Low addresses near 0x400000 for non PIE"]
```

The ELF file on disk and the memory image at runtime are related but not identical. The linker combines sections with similar permissions into segments. A program header of type `LOAD` tells the kernel to map a slice of the file at a given virtual address. Sections such as `.text` and `.rodata` land in a read-execute segment; `.data` and `.bss` land in a read-write segment. The `.bss` section occupies no file space because the kernel zero-fills its memory pages on demand.

Position-independent executables change this picture. When you compile without `-fno-pie`, the executable is an `ET_DYN` object and the loader chooses a base address at startup. That is why the two PIE runs print different addresses. The non-PIE build is an `ET_EXEC` object with a fixed base, which is useful for teaching but is not the modern default because it makes address prediction easier for an attacker.

## Security Analysis

The separation between writable and executable regions is a foundational defence. If a program never maps a page both writable and executable, an attacker who writes shellcode into a buffer cannot execute it there. This property is commonly called W^X, meaning write or execute but not both. The NX bit, also called DEP on Windows, is the hardware support that enforces the non-executable permission.

Address randomisation adds a second layer. Even if an attacker can write to memory, they must guess where useful code and data live. The lab shows that a PIE build changes addresses on every run while a non-PIE build does not. This is why modern distributions compile almost everything as PIE and use randomisation for the stack, heap, and library mappings.

The maps file is also a double-edged tool. It helps a developer debug memory problems and helps a defender verify that a process has the expected protections. The same information is available to the process itself, so it is not a secret. Defenders should not treat address hiding alone as a strong control; it raises the cost of exploitation but does not remove software bugs.

## Verification

- `run-fixed-1.txt` and `run-fixed-2.txt` are identical when diffed.
- The two PIE outputs differ on the text, heap, and stack address lines.
- Each printed address falls inside a plausible mapping line from the maps excerpt.
- `readelf -lW layout` shows at least two `LOAD` segments with `R E` and `RW` flags.
- `objdump -h layout` shows `.text`, `.rodata`, `.data`, and `.bss` sections.
- `size layout` reports non-zero text, data, and bss values.
- The stack addresses in successive nested calls decrease, showing downward growth.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `setarch: operation not permitted` | Running outside the VM or a restricted container | Run inside the full VM; use a normal unprivileged user |
| `diff` reports differences in fixed runs | The binary was built as PIE by default | Confirm `file layout` says `executable` not `shared object`, and rebuild with both `-fno-pie` and `-no-pie` |
| No `layout` lines in the maps excerpt | The program name filter does not match the binary path | Change the `strstr(line, "layout")` argument to the actual binary name |
| `bss` address equals `data` address | Optimiser removed the unused variable | Compile with `-O0` as shown and keep the variable printed |
| `GNU_STACK` shows `RWE` | An old toolchain or an assembly file requested an executable stack | Rebuild with a current GCC and check assembly sources for `.note.GNU-stack` |
| `fopen /proc/self/maps` fails | `/proc` is not mounted in the container | Use the full VM instead of a minimal container |

## Cleanup

1. Delete the workspace when the report is complete: `rm -rf ~/oslabs/memory-layout`.
2. Confirm no background process from the lab is running with `pgrep -a layout`.
3. Shut down the VM and restore the `layout-clean` snapshot.
4. Keep only your written observations and any screenshots needed for assessment.

## Review Questions

1. What does the `p` in `rw-p` mean, and how does it differ from `s`?
2. Why does `.bss` consume no file space but still occupy memory?
3. Explain why the non-PIE build has repeatable addresses and the PIE build does not.
4. Which mapping would you expect for a string literal, and why?
5. How does the combination of NX and address randomisation raise the cost of a memory-corruption attack?
6. What does the `VirtAddr` column in `readelf -lW` tell you about how the loader places a segment?

## References

- [proc(5) — Linux man-pages](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [ELF(5) — Linux man-pages](https://man7.org/linux/man-pages/man5/elf.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [readelf(1) — Linux man-pages](https://man7.org/linux/man-pages/man1/readelf.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [GCC Command-Line Options](https://gcc.gnu.org/onlinedocs/gcc/Command-Line-Options.html) — GNU Project, GCC 13.x. Accessed 2026-11-25.
- [Linux Insides: Where do the sections come from](https://0xax.gitbooks.io/linux-insides/content/MM/linux-mm-2.html) — Linux Insides project, current. Accessed 2026-11-25.
- [setarch(8) — Linux man-pages](https://man7.org/linux/man-pages/man8/setarch.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [NIST SP 800-153: Guidelines for Securing Local Area Networks](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-25.
