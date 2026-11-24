---
title: ASLR Linux
aliases:
  - Address Space Layout Randomization Linux
  - kernel.randomize_va_space
tags:
  - linux
  - security
  - exploit-mitigation
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ASLR Linux

> [!info]+ Key idea
> Address Space Layout Randomization, abbreviated ASLR, places a program's stack, heap, shared libraries, and memory mappings at randomly chosen addresses so an attacker cannot reliably predict where useful code or data lives. On Linux it is controlled by `kernel.randomize_va_space`, value 2 giving full randomisation, and its strength depends on the binary being position independent.

## Fundamentals: why randomising addresses helps

Many memory corruption exploits need to know where something is in memory. A return-oriented programming payload may need the address of a library function. A stack smash may need the address of the return address. If those addresses are fixed, an attacker can hard-code them and write a reliable exploit.

ASLR changes the starting addresses of major memory regions at process startup. The same program run twice places its stack and libraries in different locations. An exploit that guesses an address now has a low probability of success, and a wrong guess usually crashes the process.

Linux ASLR developed gradually. Early kernels randomised only the stack and mmap base. Support for position-independent executables, abbreviated PIE, extended randomisation to the main program itself. The sysctl `kernel.randomize_va_space` became the single control with three levels.

> [!important]+ ASLR is not a bug fix
> ASLR makes exploitation harder but does not remove the memory corruption flaw. It is most effective alongside [[DEP-NX-Linux]], [[Stack-Canaries]], and control-flow protections. A separate information leak that reveals an address can defeat ASLR entirely.

## Technical internals: what is randomised

### The three modes

`kernel.randomize_va_space` accepts three values:

- 0 disables ASLR. All regions use fixed addresses. This is useful only for debugging.
- 1 provides partial ASLR. The stack, heap, and mmap regions are randomised, but the main executable's text segment is placed at a fixed address.
- 2 provides full ASLR by also randomising the main executable when it is built as a PIE.

Check the current value:

```bash
sysctl kernel.randomize_va_space
cat /proc/sys/kernel/randomize_va_space
```

Most current distributions ship value 2 by default. A result of 0 or 1 is a finding worth investigating.

### Memory regions and randomisation sources

A typical process address space contains:

- The program text and read-only data from the executable.
- The heap, grown through `brk` and `mmap`.
- Shared library mappings such as libc.
- The stack, one per thread.
- The vDSO, a small kernel-provided library mapped into userspace.

The kernel derives random offsets from entropy gathered at boot and per-process state. The mmap base receives a random offset, the stack top receives another, and the brk region gets a separate random gap. PIE executables are loaded at a randomly chosen base address.

### PIE and why it matters

A non-PIE executable is linked at a fixed address. Even with ASLR level 2, its own code stays at that address. A PIE executable is linked as an shared-object-style binary and can be loaded anywhere. Check a binary with:

```bash
file /bin/ls
readelf -h /bin/ls | grep 'Type:'
```

Output showing `Type: DYN` indicates a PIE or shared object. `Type: EXEC` indicates a fixed-address executable. On Ubuntu 24.04 and Fedora, nearly all system binaries are PIE by default.

Compile a small comparison in a lab:

```c
#include <stdio.h>

int main(void) {
    printf("hello\n");
    return 0;
}
```

```bash
gcc -o nonpie demo.c
gcc -pie -fPIE -o pie demo.c
readelf -h nonpie | grep 'Type:'
readelf -h pie | grep 'Type:'
```

The default build on modern Ubuntu compilers is often already PIE, so `nonpie` may also show `DYN`. Use `gcc -no-pie -o nonpie demo.c` to force the fixed-address form.

### Observing ASLR in action

```bash
for i in 1 2 3; do
  grep -E 'libc|\[stack\]' /proc/self/maps | head -n 2
  echo "---"
done
```

Purpose: print the mapped addresses of libc and the stack for three separate processes. Each iteration uses a new `grep` process, so the addresses should differ. If they are identical every time, ASLR is disabled or the process is running under a tool that disabled it.

A related command for a specific binary:

```bash
setarch "$(uname -m)" -R /bin/cat /proc/self/maps | head -n 5
```

The `-R` flag of `setarch` sets the `ADDR_NO_RANDOMIZE` personality flag for that process, disabling ASLR for it only. This is a debugging technique and must not be used as a security configuration.

## Security analysis: effectiveness and bypass

ASLR defends against exploits that need fixed addresses. Common bypass techniques include:

- Information leaks that reveal a library address in a log, error message, or memory disclosure. Once one address is known, relative offsets within the library give all others.
- Brute force on systems with low entropy, especially 32-bit processes where the address space is small. Repeated attempts may eventually hit the correct address, though crashes and rate limits hinder this.
- Partial ASLR when the main executable is non-PIE. Code in the fixed text region can still be used in a return-oriented programming chain.
- JIT spraying, where an attacker causes the program to generate predictable code at a chosen address.
- Side channels that expose memory layout through timing or page tables.

Detection and remediation focus on configuration and build properties.

Scenario one: ASLR disabled at runtime. Detection uses `sysctl kernel.randomize_va_space` and comparing `/proc/self/maps` across runs. Remediation sets value 2 persistently in `/etc/sysctl.d/`.

Scenario two: critical binaries are non-PIE. Detection uses `readelf -h` across a directory of binaries. Remediation rebuilds the application with `-fPIE -pie`.

Scenario three: a launcher disables ASLR for a service. Detection uses audit rules on `setarch` execution and checking `/proc/1234/personality`. Remediation removes the launcher flag.

Scenario four: an information leak exists. Detection requires code review, fuzzing, and crash analysis rather than a sysctl check. Remediation patches the leak; ASLR cannot compensate for it.

> [!warning]+ Authorized practice only
> ASLR experiments use benign programs you compiled yourself in a local VM. Do not build exploit payloads or test bypass techniques against systems you do not own. Keep all work on private lab networks and synthetic data.

### Detection engineering

Audit execution of tools that disable randomisation:

```bash
sudo auditctl -w /usr/bin/setarch -p x -k aslr_toggle
sudo auditctl -a always,exit -F arch=b64 -S personality -k aslr_toggle
sudo ausearch -k aslr_toggle -i
```

The `personality` syscall is how a process requests `ADDR_NO_RANDOMIZE`. Unexpected use on a stable server is a useful signal.

## Practical: verify and configure ASLR

Commands assume Ubuntu 24.04 or Kali 2025.x.

### Check the kernel setting

```bash
sysctl kernel.randomize_va_space
```

Expected output is `kernel.randomize_va_space = 2`. If the value is 0 or 1, set it:

```bash
sudo sysctl -w kernel.randomize_va_space=2
```

Persist it:

```bash
echo 'kernel.randomize_va_space = 2' | sudo tee /etc/sysctl.d/98-aslr.conf
sudo sysctl --system
```

### Verify address changes empirically

```bash
for i in 1 2 3 4 5; do
  awk '/libc/ {print $1; exit}' /proc/self/maps
done
```

Each line should differ. If all five lines are identical, either ASLR is off or the shell is running in an environment with randomisation disabled.

### Check binary build properties

```bash
readelf -h /usr/bin/id | grep 'Type:'
readelf -l /usr/bin/id | grep -A1 GNU_STACK
readelf -d /usr/bin/id | grep -E 'BIND_NOW|FLAGS_1'
```

`Type: DYN` indicates PIE. A `GNU_STACK` line without the `E` flag means the stack is non-executable, which relates to [[DEP-NX-Linux]]. `BIND_NOW` with `FLAGS_1` full RELRO indicates that the Global Offset Table is read-only after relocation, which reduces overwrite attacks.

Check many binaries at once:

```bash
for f in /usr/bin/id /usr/bin/ls /bin/bash; do
  printf '%s ' "$f"
  readelf -h "$f" | grep 'Type:' | awk '{print $2}'
done
```

### Compare with ASLR disabled

```bash
setarch "$(uname -m)" -R sh -c "for i in 1 2 3; do awk '/libc/ {print \$1; exit}' /proc/self/maps; done"
```

Expected result: the same libc address printed three times, because all three `awk` processes inherit the no-randomize personality from the shell. This demonstrates the protective effect of ASLR clearly.

> [!tip]+ Combine ASLR with NX and stack canaries
> ASLR hides where code is, NX prevents executing code on the stack, and stack canaries detect overwrite attempts. Check all three when assessing a binary's exploit resistance.

## Advanced: entropy, containers, and performance

ASLR entropy depends on architecture. A 64-bit process has far more address space and therefore stronger randomisation than a 32-bit process. This is one reason 32-bit builds are considered weaker even on a 64-bit kernel.

Containers share the host kernel, so ASLR behaviour is determined by the host's `kernel.randomize_va_space`. A container cannot enable stronger ASLR than the host provides. Check from inside a container with `sysctl kernel.randomize_va_space`; some container runtimes restrict reading `/proc/sys`.

Performance impact is negligible. Randomisation happens at process creation and adds only a small amount of work to mapping setup. There is no reason to disable ASLR for performance on a general-purpose system.

Build-time integration is more important than runtime tuning. Distributions compile system packages as PIE with full RELRO and non-executable stacks. A custom application built without these properties weakens the overall posture even when the kernel setting is correct.

## Summary

ASLR randomises the locations of the stack, heap, libraries, and PIE executables so exploits cannot rely on fixed addresses. Linux uses `kernel.randomize_va_space` with values 0, 1, and 2, where 2 is the secure default. Verify it with `sysctl` and by comparing addresses from `/proc/self/maps` across repeated runs. Check that binaries are PIE with `readelf -h`, and note that ASLR is weakened by non-PIE builds, information leaks, and low entropy. Do not disable it with `setarch -R` outside debugging, and combine it with [[DEP-NX-Linux]] and [[Stack-Canaries]].

## Worked example: measuring randomisation in practice

A reliable way to understand ASLR is to measure it. The following procedure runs on any lab VM and needs no special privileges.

First confirm the kernel setting:

```bash
sysctl kernel.randomize_va_space
```

Then sample the load address of libc and the stack ten times:

```bash
for i in $(seq 1 10); do
  printf 'libc=%s stack=%s\n' \
    "$(awk '/libc/ {print $1; exit}' /proc/self/maps)" \
    "$(awk '/\[stack\]/ {print $1; exit}' /proc/self/maps)"
done
```

Each subshell is a new process, so both values should change. Count distinct values to quantify the effect:

```bash
for i in $(seq 1 20); do awk '/libc/ {print $1; exit}' /proc/self/maps; done | sort -u | wc -l
```

A result close to 20 indicates healthy randomisation. A result of 1 indicates ASLR is disabled or the process inherited `ADDR_NO_RANDOMIZE`.

Now repeat the experiment with randomisation disabled for one shell only:

```bash
setarch "$(uname -m)" -R sh -c 'for i in $(seq 1 5); do awk "/libc/ {print \$1; exit}" /proc/self/maps; done'
```

The five addresses should be identical. This comparison is a clear demonstration of the protection ASLR provides and is safe because it affects only the child shell.

### Compare PIE and non-PIE

Build two versions of the same program and compare their text segment addresses:

```bash
gcc -no-pie -o demo_fixed demo.c
gcc -pie -fPIE -o demo_pie demo.c
for f in demo_fixed demo_pie; do
  printf '%s: ' "$f"
  readelf -h "$f" | grep 'Type:' | awk '{print $2}'
done
```

`demo_fixed` reports `EXEC` and its code loads at a fixed address, so only libraries and the stack move. `demo_pie` reports `DYN` and its code also moves. An attacker targeting the fixed binary can still use its own code in a return-oriented programming chain regardless of ASLR, which is why PIE matters.

## Troubleshooting ASLR-related failures

Debuggers often disable ASLR intentionally because breakpoints are easier to manage with stable addresses. If a debugging session shows fixed addresses, check whether the debugger sets `ADDR_NO_RANDOMIZE` rather than assuming the kernel is misconfigured.

A container may report `randomize_va_space = 2` but show repeated addresses if the host kernel has randomisation disabled, because containers share the host kernel. Check the host value as well.

Some performance profiling tools read `/proc/1234/maps` and expect stable addresses. They may need to run under `setarch -R` for repeatable traces. This is a debugging convenience and must not be applied to production services.

Common errors include running `sysctl -w` without root, which produces a permission error, and adding a setting to `/etc/sysctl.conf` that is overridden by a later file in `/etc/sysctl.d/`. Verify with `sysctl kernel.randomize_va_space` after reboot.

> [!note]+ What to record in an assessment
> Record three facts: the kernel sysctl value, whether critical binaries are PIE, and whether any launcher disables randomisation. A note that says only "ASLR enabled" is incomplete because a non-PIE binary receives much less benefit.

## Comparison of randomisation states

| State | Kernel value | Main binary | Practical effect |
|---|---|---|---|
| Disabled | 0 | Fixed or PIE | All major regions predictable |
| Partial | 1 | Fixed | Libraries, heap, and stack move |
| Full | 2 | PIE required | Code, libraries, heap, and stack move |
| Full but leaky | 2 | PIE | Randomisation defeated by an information leak |

The last row is a reminder that configuration alone cannot guarantee unpredictability. An application that prints a pointer value, exposes memory in an error response, or leaks data through an uninitialised buffer gives an attacker the address they need.

## Common mistakes checklist

- Reporting ASLR as enabled without checking the numeric sysctl value. Value 1 is partial and does not randomise the main executable.
- Testing address variation with a single long-running process. You must start a new process for each sample because mappings are chosen at startup.
- Assuming a PIE binary is fully protected when it leaks pointers through an error message. An information leak defeats randomisation regardless of build flags.
- Disabling randomisation globally to make a debugger work. Use `setarch -R` for that process instead.
- Ignoring 32-bit binaries. Their smaller address space gives substantially weaker randomisation even on a 64-bit kernel.
- Forgetting that containers share the host kernel. A container cannot have stronger ASLR than its host.

A final verification command captures the essentials in one line:

```bash
printf 'sysctl=%s pie=%s stack=%s\n' \
  "$(sysctl -n kernel.randomize_va_space)" \
  "$(readelf -h /usr/bin/id | grep -c 'Type:.*DYN')" \
  "$(readelf -lW /usr/bin/id | awk '/GNU_STACK/ {print $6}')"
```

Interpretation: a value of 2, PIE count of 1, and `RW` stack flags describe the expected hardened state. Record this output in the assessment rather than a general statement about ASLR.

## Final assessment notes

When documenting ASLR, include the command output that supports each claim. State the numeric sysctl value, the binary type reported by `readelf`, and at least two sampled mapping addresses. A conclusion based on a single observation is weak because randomisation is probabilistic and a repeated address can occur by chance. On a 64-bit system with healthy entropy, ten samples are normally enough to show clear variation.

## References

- [ASLR man page](https://man7.org/linux/man-pages/man2/personality.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux kernel sysctl documentation](https://docs.kernel.org/admin-guide/sysctl/kernel.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [setarch man page](https://man7.org/linux/man-pages/man8/setarch.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [readelf man page](https://man7.org/linux/man-pages/man1/readelf.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [GCC documentation on PIE](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html) — GNU Project, current. Accessed 2026-11-25.
- [Ubuntu compiler hardening documentation](https://wiki.ubuntu.com/ToolChain/CompilerFlags) — Canonical, current. Accessed 2026-11-25.
- [Red Hat enhancing system security with ASLR](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/security_hardening/assembly_protecting-system-integrity-with-mitigations) — Red Hat, RHEL 9. Accessed 2026-11-25.
- [MITRE ATT&CK T1203 Exploitation for Client Execution](https://attack.mitre.org/techniques/T1203/) — MITRE, current. Accessed 2026-11-25.
