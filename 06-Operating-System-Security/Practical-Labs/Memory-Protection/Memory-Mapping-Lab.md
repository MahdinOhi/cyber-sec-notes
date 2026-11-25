---
title: Memory Mapping Lab
aliases:
  - mmap Inspection Lab
  - File Backed Mapping Exercise
tags:
  - operating-system-security
  - memory-protection
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Memory Mapping Lab

> [!info]+ Key idea
>
> The `mmap` system call gives a process a virtual mapping that can be backed by a file or by anonymous memory. In this lab you create both kinds of mapping, inspect them in `/proc/<pid>/maps`, change their protection with `mprotect`, and see how the kernel turns file access into page access.

## Title and Objective

This lab is titled "Creating and inspecting memory mappings". Its objective is to connect the `mmap` system call to the mappings that appear in a process map. You will write a small C program that creates an anonymous private mapping and a file-backed shared mapping, pause it so you can inspect it from a second shell, and then attempt an illegal write to a read-only mapping.

By the end of this lab you will be able to:

1. Explain the difference between anonymous and file-backed mappings.
2. Distinguish `MAP_PRIVATE` from `MAP_SHARED` using copy-on-write behaviour.
3. Read a mapping entry and identify its permissions and backing file.
4. Use `mprotect` to change a region's protection and explain when it fails.
5. Describe how demand paging and page tables make a mapping efficient.

The theory behind this lab is in [[Paging-and-Memory-Mapping]], [[Virtual-Memory-OS]], [[Page-Tables]], and [[Memory-Mapping-Inspection]].

## Difficulty

Intermediate. The C code uses system calls directly, but each call is explained and the program is short.

## Learning Outcomes

After this lab you can create and release mappings, interpret the `s` and `p` flags in a maps line, predict when a write to a mapping faults, and explain how a shared library is loaded through the same mechanism. You can also use the Python `mmap` module for a quick file inspection.

## Prerequisites

- An Ubuntu 24.04 LTS VM with snapshot support.
- `gcc` 13.x, Python 3.11 or newer, and `strace` if you want the optional trace.
- Basic C knowledge: file descriptors, pointers, and `perror`.
- Completion of [[Memory-Layout-Lab]] is recommended.

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `gcc` | Compile the mapping program | `gcc --version` |
| `dd` | Create a fixed-size test file | `dd --version` |
| `python3` | Run the short `mmap` module example | `python3 --version` |
| `strace` | Optional system-call trace of mapping operations | `strace --version` |
| `/proc` | Show the live mappings | `cat /proc/self/maps` |

Install missing packages inside the VM with `sudo apt install build-essential strace python3`.

## Lab Environment

> [!warning+] Isolated lab only
>
> Take a snapshot named `mmap-clean` before you start. The program creates mappings in its own address space and writes to a file it creates itself. Do not point it at system files or shared files. All output shown is illustrative and was not generated in the writing environment; verify exact addresses and permissions on your system.

Work in `~/oslabs/mmap-lab`. The only persistent artefact is a small file named `labdata.bin`.

## Initial Configuration

Create the workspace and the test file:

```bash
# Purpose: prepare the directory and create a 4096-byte test file.
mkdir -p ~/oslabs/mmap-lab
cd ~/oslabs/mmap-lab
dd if=/dev/zero of=labdata.bin bs=4096 count=1 status=none
printf 'LABDATA-marker' | dd of=labdata.bin bs=1 conv=notrunc status=none
ls -l labdata.bin
python3 --version
```

`bs=4096 count=1` creates one page-sized block. `conv=notrunc` writes the marker without shrinking the file.

## Safety Requirements

- Use only the file created in this lab. Never map a device, a system configuration file, or another user's data.
- Run as an ordinary user inside the VM.
- Do not use `MAP_FIXED` in this lab, because it can replace an existing mapping at a chosen address.
- Keep `ulimit -c 0` active in case an illegal access terminates the process.
- Treat all printed addresses as illustrative.

## Step-by-Step Procedure

1. Create `map_demo.c` from the Commands and Scripts section.
2. Compile it with `gcc -g -O0 -o map_demo map_demo.c`.
3. Start it in the background and redirect its output to `run.txt`.
4. While it runs, use its printed process identifier to inspect `/proc/<pid>/maps`.
5. Identify the anonymous mapping and the `labdata.bin` mapping, and record their permission strings.
6. Read the program's own output to see the result of the protected write attempt.
7. Run the optional `strace` command and find the `mmap`, `mprotect`, and `munmap` calls.
8. Run the Python example and confirm it reads the same marker from the file.
9. Change `MAP_SHARED` to `MAP_PRIVATE` in a copy of the source, rebuild, and observe that the mapping flag becomes `p` instead of `s`.
10. Write a short explanation of why a shared library appears as a file-backed mapping.

## Commands and Scripts

Save this as `map_demo.c`:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <errno.h>
#include <fcntl.h>
#include <unistd.h>
#include <sys/mman.h>

#define MAP_LEN 4096

int main(void)
{
    void *anon;
    void *filemap;
    int fd;
    char *text;

    anon = mmap(NULL, MAP_LEN, PROT_READ | PROT_WRITE,
                MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (anon == MAP_FAILED) {
        perror("mmap anonymous");
        return 1;
    }
    memset(anon, 0x41, MAP_LEN);

    fd = open("labdata.bin", O_RDONLY);
    if (fd < 0) {
        perror("open");
        return 1;
    }
    filemap = mmap(NULL, MAP_LEN, PROT_READ, MAP_SHARED, fd, 0);
    close(fd);
    if (filemap == MAP_FAILED) {
        perror("mmap file");
        return 1;
    }

    text = (char *)filemap;
    printf("pid=%d anon=%p filemap=%p marker=%.13s\n",
           getpid(), anon, filemap, text);

    if (mprotect(filemap, MAP_LEN, PROT_READ | PROT_WRITE) < 0) {
        printf("mprotect failed: %s\n", strerror(errno));
    } else {
        printf("mprotect succeeded\n");
    }

    printf("sleeping 20 seconds, inspect /proc/%d/maps now\n", getpid());
    fflush(stdout);
    sleep(20);

    munmap(filemap, MAP_LEN);
    munmap(anon, MAP_LEN);
    return 0;
}
```

Build and inspect:

```bash
# Purpose: compile the mapping demonstration.
gcc -g -O0 -o map_demo map_demo.c

# Purpose: start it in the background so maps can be read from another shell.
ulimit -c 0
./map_demo > run.txt &
PID=$!
sleep 1
cat run.txt

# Purpose: display the two new mappings and their permissions.
grep -E 'labdata|anon|\[heap\]|\[stack\]' /proc/$PID/maps

# Purpose: wait for the program to finish cleanly.
wait $PID

# Purpose: optional system-call trace of the mapping calls.
strace -e trace=mmap,mprotect,munmap,openat -o trace.txt ./map_demo > /dev/null 2>&1
grep -E 'mmap|mprotect|munmap' trace.txt | head -n 10
```

Save this as `map_read.py`:

```python
# Purpose: read the same file through Python's mmap module.
import mmap

with open("labdata.bin", "rb") as handle:
    with mmap.mmap(handle.fileno(), 0, access=mmap.ACCESS_READ) as region:
        print("python mmap marker:", region[:13].decode("ascii"))
```

Run it with `python3 map_read.py`.

## Expected Output

Illustrative `run.txt` content:

```text
pid=18422 anon=0x7f3a1c001000 filemap=0x7f3a1bfff000 marker=LABDATA-marker
mprotect failed: Permission denied
sleeping 20 seconds, inspect /proc/18422/maps now
```

`mprotect` fails because the file was opened read-only. The kernel checks whether the mapping is allowed to gain write access based on the file descriptor mode. A read-only descriptor cannot produce a writable shared mapping.

Illustrative filtered maps output:

```text
7f3a1bfff000-7f3a20000000 r--s 00000000 08:01 131211  /home/lab/oslabs/mmap-lab/labdata.bin
7f3a1c001000-7f3a1c002000 rw-p 00000000 00:00 0
```

The `r--s` line is the shared file-backed mapping. The `rw-p` line is the anonymous private mapping. The `s` means changes are shared with other processes mapping the same file; the `p` means changes are private to this process through copy-on-write.

Illustrative Python output:

```text
python mmap marker: LABDATA-marker
```

Illustrative trace excerpts:

```text
openat(AT_FDCWD, "labdata.bin", O_RDONLY) = 3
mmap(NULL, 4096, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0x7f3a1c001000
mmap(NULL, 4096, PROT_READ, MAP_SHARED, 3, 0) = 0x7f3a1bfff000
mprotect(0x7f3a1bfff000, 4096, PROT_READ|PROT_WRITE) = -1 EACCES (Permission denied)
munmap(0x7f3a1bfff000, 4096) = 0
```

## Technical Explanation

`mmap` asks the kernel to attach a range of virtual addresses to a backing store. For an anonymous mapping, the backing store is memory that starts as zeros. For a file-backed mapping, the backing store is the file. No data is copied at mapping time; the kernel creates page table entries lazily and loads file pages when a process first touches them. This is demand paging.

The flags control sharing. `MAP_SHARED` means writes through the mapping are visible in the file and to other processes that map the same pages. `MAP_PRIVATE` means writes create a private copy of the affected page through copy-on-write; the original file and other processes are unaffected. A shared library is a file-backed `MAP_PRIVATE` mapping because each process needs its own writable data pages while sharing the read-only code pages.

Protection flags are enforced by page table permissions. `PROT_READ` maps pages readable, `PROT_WRITE` maps them writable, and `PROT_EXEC` maps them executable. `mprotect` can change these permissions, but it cannot add write access to a shared file mapping created from a read-only descriptor. That check prevents a process from bypassing the file's open mode.

```mermaid
flowchart TD
    A["Process calls mmap"] --> B{"Backing store"}
    B -->|"anonymous"| C["Zero filled private pages"]
    B -->|"file"| D["Pages loaded from file on demand"]
    C --> E["MAP_PRIVATE copy on write"]
    D --> F{"Sharing flag"}
    F -->|"MAP_SHARED"| G["Writes update file and other mappers"]
    F -->|"MAP_PRIVATE"| H["Writes create private copy"]
    G --> I["Kernel enforces page permissions"]
    H --> I
```

## Security Analysis

Memory mapping is central to modern operating systems. Executables and shared libraries are mapped rather than read into buffers, which lets the kernel share read-only code pages across processes and enforce non-executable data pages. File mapping also enables efficient large-file processing because only touched pages are loaded.

The security properties come from permissions and backing-store checks. A writable and executable mapping is dangerous because it allows self-modifying code and simplifies injection. That is why linkers request `RW` stacks rather than `RWX`, and why hardening builds include `-Wl,-z,noexecstack`. A shared file mapping can be used as a communication channel, so sensitive data should not be placed in world-readable mapped files.

The `MAP_FIXED` flag is hazardous outside a lab because it replaces any mapping already at the chosen address. Safe code uses a hint address without `MAP_FIXED` and lets the kernel choose. `mprotect` is a legitimate tool for switching a region between writable and executable states, but such transitions are a common indicator in exploit chains and are worth monitoring in high-assurance systems.

## Verification

- `labdata.bin` is exactly 4096 bytes and contains the marker string.
- `run.txt` shows a process identifier and two distinct mapping addresses.
- The filtered maps output contains one `labdata.bin` line with `r--s`.
- The anonymous mapping line shows `rw-p` with no pathname.
- The `mprotect` attempt reports `Permission denied`.
- The Python example prints the same marker string.
- After `wait`, the process exits with status zero.
- Changing to `MAP_PRIVATE` produces a `p` flag instead of `s` for the file mapping.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `mmap file: Invalid argument` | File size is zero or not page aligned for the requested length | Recreate the file with `dd` as shown |
| `mprotect` unexpectedly succeeds | File was opened read-write | Confirm `O_RDONLY` in the source |
| No `labdata` line in maps | Program already exited before the grep | Increase the sleep or reduce the delay before inspection |
| `grep` finds many anonymous lines | Libraries also use anonymous mappings | Match the exact address printed in `run.txt` |
| `strace` shows no `mmap` calls | Trace attached to the wrong process | Run `strace` directly on the binary as shown |
| Python reports a different marker | File was modified by an earlier run | Recreate `labdata.bin` from the initial configuration |

## Cleanup

1. Confirm the demo process has exited with `pgrep -a map_demo`.
2. Delete the lab directory: `rm -rf ~/oslabs/mmap-lab`.
3. Shut down the VM and restore the `mmap-clean` snapshot.
4. Keep only your written comparison of shared and private mappings.

## Review Questions

1. Why does `mmap` not copy the whole file into memory when it is called?
2. What does the `s` in `r--s` mean and when is it useful?
3. Explain copy-on-write in a private file mapping using a shared library as an example.
4. Why did `mprotect` fail when the file was opened read-only?
5. What risk does `MAP_FIXED` introduce?
6. How do mapping permissions support the W^X principle?

## References

- [mmap(2) — Linux man-pages](https://man7.org/linux/man-pages/man2/mmap.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [mprotect(2) — Linux man-pages](https://man7.org/linux/man-pages/man2/mprotect.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [munmap(2) — Linux man-pages](https://man7.org/linux/man-pages/man2/munmap.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [proc(5) — Linux man-pages](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Python mmap module](https://docs.python.org/3/library/mmap.html) — Python Software Foundation, Python 3.11+. Accessed 2026-11-25.
- [Understanding the Linux Kernel, Chapter 8 — Memory Management](https://www.kernel.org/doc/html/latest/core-api/memory-allocation.html) — Linux Kernel Organization, current. Accessed 2026-11-25.
- [strace(1) — Linux man-pages](https://man7.org/linux/man-pages/man1/strace.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
