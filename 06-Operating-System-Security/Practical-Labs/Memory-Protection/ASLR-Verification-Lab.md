---
title: ASLR Verification Lab
aliases:
  - Address Space Randomisation Verification Lab
  - ASLR Check Exercise
tags:
  - operating-system-security
  - memory-protection
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ASLR Verification Lab

> [!info]+ Key idea
>
> Address Space Layout Randomisation moves code, stack, heap, and library mappings to different virtual addresses on each run. In this lab you measure that movement from inside a lab VM, change the kernel's randomisation setting, and explain what the results do and do not prove about security.

## Title and Objective

This lab is titled "Verifying address space randomisation". Its objective is to turn ASLR from a claim into an observation. You will build a small program that reports the address of its main function, a heap object, a stack object, and a library function. You will run it repeatedly with randomisation enabled and disabled, compare the distributions, and check how the executable type affects the result.

By the end of this lab you will be able to:

1. Describe what ASLR randomises and what it does not randomise.
2. Read and interpret `/proc/sys/kernel/randomize_va_space` values 0, 1, and 2.
3. Explain the difference between a PIE and a non-PIE executable for ASLR.
4. Verify randomisation by comparing repeated address samples.
5. State the limitations of ASLR as a standalone defence.

The theory behind this lab is in [[ASLR-OS]], [[KASLR]], and [[Memory-Protection-Limitations]].

## Difficulty

Intermediate. The commands are simple, but interpreting the results requires care because a single address sample is not proof of either safety or weakness.

## Learning Outcomes

After this lab you can measure address variation with a short C program, use `setarch -R` safely inside a VM, identify a PIE binary with `file` or `readelf`, and explain why entropy matters more than the fact that addresses change. You can also describe how ASLR combines with non-executable memory and stack canaries.

## Prerequisites

- An Ubuntu 24.04 LTS VM with snapshot support.
- `gcc` 13.x and `binutils`.
- Completion of [[Memory-Layout-Lab]] is recommended.
- Understanding of virtual addresses from [[Virtual-Memory-OS]].

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `gcc` | Build PIE and non-PIE samples | `gcc --version` |
| `file` | Identify ELF type such as `pie executable` | `file ./aslr-probe` |
| `readelf` | Read the ELF header type field | `readelf -h ./aslr-probe` |
| `setarch` | Disable randomisation for one process in the VM | `setarch --help` |
| `sysctl` | Read the kernel randomisation setting | `sysctl kernel.randomize_va_space` |

Do not write to kernel parameters on the host. Reading them is safe everywhere; changing them is lab-only.

## Lab Environment

> [!warning]+ Lab-only configuration changes
>
> Use a dedicated VM and take a snapshot named `aslr-clean`. If you temporarily set `kernel.randomize_va_space` to `0`, do so only inside this VM and restore it afterwards. Never change this setting on the host or on a production system. All output shown is illustrative and was not generated in the writing environment; verify shape and flags against your installed tools.

The lab directory is `~/oslabs/aslr-check`. It contains two binaries and a set of text files with address samples.

## Initial Configuration

Record the kernel setting and build both binaries:

```bash
# Purpose: create the workspace and inspect the kernel randomisation mode.
mkdir -p ~/oslabs/aslr-check
cd ~/oslabs/aslr-check
sysctl kernel.randomize_va_space
cat /proc/sys/kernel/randomize_va_space
gcc --version | head -n 1
```

On a standard Ubuntu 24.04 system the value is `2`. The meanings are summarised in the next table.

| Value | Name | Effect |
|---|---|---|
| `0` | Off | No randomisation of mmap base, stack, or heap |
| `1` | Conservative | Randomises stack, mmap base, and heap but not the main executable |
| `2` | Full | Adds randomisation of the main executable when it is PIE |

## Safety Requirements

- Keep all kernel writes inside the VM and restore the original value at the end.
- Prefer `setarch -R` for the per-process test because it has no global effect.
- Do not build exploit code. The program only prints addresses it already owns.
- Disable core dumps with `ulimit -c 0`.
- Treat all printed values as illustrative examples; your numbers will differ.

## Step-by-Step Procedure

1. Create `aslr_probe.c` from the Commands and Scripts section.
2. Compile a PIE binary with `gcc -g -O0 -o aslr-pie aslr_probe.c`.
3. Compile a non-PIE binary with `gcc -g -O0 -fno-pie -no-pie -o aslr-nopie aslr_probe.c`.
4. Confirm the ELF types with `file aslr-pie aslr-nopie` and `readelf -h`.
5. Run the PIE binary five times with randomisation enabled and save each line.
6. Run the PIE binary five times under `setarch -R` and save each line.
7. Compare the two sets. Expect variation in the first set and near-identical values in the second.
8. Run the non-PIE binary five times with randomisation enabled. Expect the `main` address to stay the same while stack and heap addresses vary.
9. Optional: inside the VM only, set the global value to `1` with `sudo sysctl -w kernel.randomize_va_space=1`, repeat the non-PIE test, then restore `2`.
10. Count how many distinct values appear in each column and record the result.

## Commands and Scripts

Save this program as `aslr_probe.c`:

```c
#include <stdio.h>
#include <stdlib.h>

static int static_value = 7;

int main(void)
{
    int stack_value = 11;
    char *heap_value = malloc(32);

    if (heap_value == NULL) {
        return 1;
    }
    printf("main=%p static=%p heap=%p stack=%p\n",
           (void *)&main,
           (void *)&static_value,
           (void *)heap_value,
           (void *)&stack_value);
    free(heap_value);
    return 0;
}
```

Build, identify, and sample addresses:

```bash
# Purpose: build one PIE and one non-PIE probe.
gcc -g -O0 -o aslr-pie aslr_probe.c
gcc -g -O0 -fno-pie -no-pie -o aslr-nopie aslr_probe.c

# Purpose: confirm which binary is relocatable.
file aslr-pie aslr-nopie
readelf -h aslr-pie | grep Type
readelf -h aslr-nopie | grep Type

# Purpose: collect five samples with randomisation active.
for i in 1 2 3 4 5; do ./aslr-pie; done > pie-on.txt

# Purpose: collect five samples with randomisation disabled per process.
for i in 1 2 3 4 5; do setarch "$(uname -m)" -R ./aslr-pie; done > pie-off.txt

# Purpose: collect non-PIE samples for comparison.
for i in 1 2 3 4 5; do ./aslr-nopie; done > nopie-on.txt

# Purpose: display the samples and count distinct main addresses.
cat pie-on.txt
cat pie-off.txt
cat nopie-on.txt
awk '{print $1}' pie-on.txt | sort -u | wc -l
awk '{print $1}' nopie-on.txt | sort -u | wc -l
```

The `awk` command extracts the first field, `sort -u` removes duplicates, and `wc -l` counts the unique values.

## Expected Output

Illustrative `file` output:

```text
aslr-pie:   ELF 64-bit LSB pie executable, x86-64, dynamically linked
aslr-nopie: ELF 64-bit LSB executable, x86-64, dynamically linked
```

Illustrative `pie-on.txt` lines:

```text
main=0x5b9d2a4a1189 static=0x5b9d2a4a6010 heap=0x5b9d3c1b12a0 stack=0x7ffd3a2b0abc
main=0x5566c1e91189 static=0x5566c1f50110 heap=0x5566d3aa12a0 stack=0x7ffc9187eabc
main=0x559a0d4b7189 static=0x559a0d533110 heap=0x559a1e0f22a0 stack=0x7ffe6d31aabc
main=0x55f8b3a2a189 static=0x55f8b3b61110 heap=0x55f8c4d112a0 stack=0x7ffb0a77babc
main=0x55c1e77d3189 static=0x55c1e8651110 heap=0x55c1f92e12a0 stack=0x7fff2b1ccabc
```

Illustrative `pie-off.txt` lines show the same address on every run:

```text
main=0x555555555189 static=0x555555558010 heap=0x5555555592a0 stack=0x7fffffffeabc
main=0x555555555189 static=0x555555558010 heap=0x5555555592a0 stack=0x7fffffffeabc
```

Illustrative `nopie-on.txt` lines show a fixed `main` and `static` address while heap and stack vary:

```text
main=0x401189 static=0x404010 heap=0x4052a0 stack=0x7ffd1a2b0abc
main=0x401189 static=0x404010 heap=0x1a3b12a0 stack=0x7ffc9187eabc
```

All numbers above are examples. The low twelve bits often stay constant because mappings are page aligned and the offset within a page is fixed by the linker. Do not mistake a constant low bits value for a failure of randomisation.

## Technical Explanation

ASLR changes the base address of selected memory regions at process start. On Linux the kernel uses the `mmap` base, the initial stack pointer, and the brk region as sources of entropy. A PIE executable is mapped like a shared library, so its text and data move too. A non-PIE executable has a fixed link-time address, so its text and initialised data stay put even though its stack and heap still move.

The kernel exposes its mode through `/proc/sys/kernel/randomize_va_space`. Mode `0` disables the feature. Mode `1` randomises stack, mmap, and heap but leaves a non-PIE executable fixed. Mode `2` also randomises the executable when it is position independent. Most desktop and server distributions ship mode `2`.

The flow below shows how the setting and the executable type combine:

```mermaid
flowchart TD
    A["Read kernel.randomize_va_space"] --> B{"Mode is zero?"}
    B -->|"yes"| C["No randomisation of stack or heap"]
    B -->|"no"| D["Randomise stack and heap"]
    D --> E{"Binary is PIE?"}
    E -->|"yes"| F["Text and data also move"]
    E -->|"no"| G["Text and data stay at link address"]
    C --> H["Addresses repeat across runs"]
    F --> I["Addresses differ across runs"]
    G --> J["Only some addresses differ"]
```

`setarch -R` performs the equivalent of mode `0` for one child process without touching the global sysctl. It calls `personality` to set the `ADDR_NO_RANDOMIZE` flag. That is why it is the preferred teaching tool: the effect is scoped to the command you prefix.

## Security Analysis

ASLR is a probabilistic defence. It does not remove a bug, but it forces an attacker who needs a specific address to guess. The number of useful guesses depends on available entropy. On 64-bit systems the stack and mmap regions have far more entropy than the low-order bits shown in the sample. On 32-bit systems entropy is much smaller, which is one reason 32-bit exploitation is easier.

ASLR works best in combination. Non-executable memory stops an attacker from running code placed in data regions. Stack canaries detect a common overwrite before control is transferred. PIE makes code addresses unpredictable. Control-flow protections make corrupted pointers harder to use. Removing any one of these can make the others less effective, so a defence-in-depth view is essential.

There are known limitations. Information leaks can reveal a mapped address and collapse the guessing problem. Some attacks do not need an address at all, for example overwriting a function pointer with a value that is already known. Kernel ASLR is a separate feature from user ASLR, and verifying one does not prove the other. This lab measures user-space randomisation only; it does not claim to verify KASLR.

## Verification

- `file` identifies the default build as a PIE executable.
- `readelf -h` shows `DYN` for the PIE binary and `EXEC` for the non-PIE binary.
- The five `pie-on.txt` lines contain more than one distinct `main` address.
- The five `pie-off.txt` lines contain a single distinct `main` address.
- The non-PIE samples show a constant `main` and varying stack and heap values.
- The kernel setting is returned to `2` after any temporary change.
- No core files were produced during the lab.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| All addresses identical with randomisation on | Global setting is `0` inside the VM | Read the sysctl; set it to `2` inside the VM only |
| `setarch -R` has no effect | Binary is statically linked or personality flag ignored | Use a dynamically linked build and confirm with `file` |
| `readelf -h` shows `DYN` for both builds | `-no-pie` was omitted | Add both `-fno-pie` and `-no-pie` to the compile command |
| Low bits never change | Page alignment keeps offsets fixed | Compare full addresses, not the last three hex digits |
| `sysctl: permission denied` | Missing `sudo` or running outside the VM | Use `sudo` inside the VM, or skip the global change entirely |
| Non-PIE `main` address still varies | The binary was built as PIE | Rebuild with the two flags and recheck with `file` |

## Cleanup

1. Restore the kernel setting if you changed it: `sudo sysctl -w kernel.randomize_va_space=2`.
2. Confirm with `sysctl kernel.randomize_va_space`.
3. Remove sample files and binaries: `rm -rf ~/oslabs/aslr-check`.
4. Shut down the VM and restore the `aslr-clean` snapshot.

## Review Questions

1. What does mode `1` randomise that mode `0` does not, and what does mode `2` add?
2. Why does a non-PIE executable keep a fixed `main` address while its stack still moves?
3. What is the role of entropy in ASLR, and why is 32-bit ASLR weaker?
4. Name one attack class that ASLR does not stop by itself.
5. Explain how an information leak reduces the value of ASLR.
6. Why is `setarch -R` safer than editing `/proc/sys/kernel/randomize_va_space` for a teaching lab?

## References

- [ASLR — Kernel documentation](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/kernel.html) — Linux Kernel Organization, current. Accessed 2026-11-25.
- [setarch(8) — Linux man-pages](https://man7.org/linux/man-pages/man8/setarch.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [personality(2) — Linux man-pages](https://man7.org/linux/man-pages/man2/personality.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [file(1) — Linux man-pages](https://man7.org/linux/man-pages/man1/file.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Address Space Layout Randomization — MITRE ATT&CK](https://attack.mitre.org/techniques/T1622/) — MITRE, current. Accessed 2026-11-25.
- [GCC Code Generation Options](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html) — GNU Project, GCC 13.x. Accessed 2026-11-25.
- [NIST SP 800-153](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-25.
