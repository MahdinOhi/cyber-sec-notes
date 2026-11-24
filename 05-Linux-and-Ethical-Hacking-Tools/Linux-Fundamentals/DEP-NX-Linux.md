---
title: DEP NX Linux
aliases:
  - Data Execution Prevention Linux
  - Non-Executable stack
tags:
  - linux
  - security
  - exploit-mitigation
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# DEP NX Linux

> [!info]+ Key idea
> Data Execution Prevention, abbreviated DEP, is implemented on Linux as the NX bit, a page-table flag that marks memory as non-executable. A stack or heap page marked NX cannot run injected shellcode, so an attacker who overflows a buffer must reuse existing executable code instead. Verify a binary with `readelf -l` and a running process with `/proc/1234/maps`.

## Fundamentals: separating data from code

Many classic exploits work by placing attacker-controlled bytes on the stack or heap and then causing the processor to jump there. If that memory is executable, the bytes run as instructions. The NX bit, short for no-execute, lets the kernel mark a memory page as data only. The CPU raises a fault if the instruction pointer enters such a page.

The idea existed in other operating systems under names such as DEP and W^X, meaning write and execute are not both allowed on the same page. On x86, hardware NX support arrived through AMD's No-Execute page bit and Intel's Execute Disable bit. On 32-bit x86 systems, NX required Physical Address Extension, abbreviated PAE, because the original 32-bit page table format lacked the bit. Modern 64-bit systems always support it.

Linux began using the NX bit for the stack in the early 2000s through patches and distributions, and the feature is now standard. Executable-stack protections are a baseline expectation, not an advanced option.

> [!important]+ NX stops shellcode, not code reuse
> If a stack page is non-executable, an attacker can still use return-oriented programming, which chains together small pieces of code already present in executable memory. That is why NX is combined with [[ASLR-Linux]] and [[Stack-Canaries]].

## Technical internals: the GNU_STACK header and page flags

### How a binary declares stack executability

An ELF executable contains program headers that describe memory segments. The `PT_GNU_STACK` header carries flags for the stack. It is created by the linker and can be set to executable or non-executable. The GNU linker toolchain defaults to a non-executable stack for modern builds.

Inspect it with:

```bash
readelf -l /bin/ls | grep -A1 GNU_STACK
```

Output typically shows:

```text
GNU_STACK      0x0000000000000000 0x0000000000000000 0x0000000000000000
               0x0000000000000000 0x0000000000000000  RW     0x10
```

The flags column `RW` means read and write but not execute. If it shows `RWE`, the program requests an executable stack.

Check a whole directory:

```bash
for f in /usr/bin/ls /bin/bash /usr/bin/id; do
  printf '%s ' "$f"
  readelf -l "$f" | grep GNU_STACK | awk '{print $NF}'
done
```

The final field in this simplified command is the alignment, so for a reliable check use the flags field directly:

```bash
readelf -lW /bin/ls | awk '/GNU_STACK/ {print $6}'
```

A result of `RW` is desirable; `RWE` is a finding.

### Runtime mappings

The kernel applies NX at page level. Inspect a running process:

```bash
grep -E '\[stack\]|libc|rw-p|r-xp' /proc/self/maps | head -n 20
```

Each line shows an address range and permission string such as `r--p`, `rw-p`, or `r-xp`. The characters mean read, write, execute, and private. A stack line should be `rw-p`, never `rwxp`. A shared library typically has a read-only executable mapping for code and a read-write non-executable mapping for data.

Scan for dangerous writable and executable mappings:

```bash
grep -E 'rwx' /proc/self/maps
```

No output is the healthy result on a typical application. Some programs, especially those with just-in-time compilers, legitimately create `rwx` mappings.

### mprotect and executability changes

A program can change page permissions with the `mprotect` syscall and the `PROT_EXEC` flag. This is how JIT compilers and some language runtimes work. A security policy can restrict this behaviour through [[SELinux]] with the `execmem` permission, or through systemd's `MemoryDenyWriteExecute=` property.

Check a systemd service:

```bash
systemctl show ssh.service -p MemoryDenyWriteExecute
```

A value of `yes` prevents the service from creating writable and executable memory mappings, which blocks many JIT and exploit techniques but breaks runtimes that need them.

### mount noexec

Filesystem mounts can be marked `noexec`, which prevents executing binaries stored on that filesystem even if the file mode includes execute bits.

```bash
findmnt -no OPTIONS /tmp
sudo mount -o remount,noexec /tmp
findmnt -no OPTIONS /tmp
```

Purpose: reduce the risk of an attacker uploading and running a binary in a world-writable directory. Use carefully: some installers and scripts expect to execute files from `/tmp`.

## Security analysis: failure modes and mitigation

Common NX-related findings include the following.

Executable stack in a binary. Detection uses `readelf -lW /usr/bin/id | grep GNU_STACK`. Remediation rebuilds the program with a non-executable stack. Legacy assembly code may need `.note.GNU-stack` section declarations to avoid forcing `RWE`.

Writable and executable mappings at runtime. Detection uses `grep rwx /proc/1234/maps`. Remediation disables unnecessary JIT features, applies `MemoryDenyWriteExecute=yes`, or uses a MAC policy that denies `execmem`.

32-bit system without PAE. Detection uses `grep -E 'pae|nx' /proc/cpuinfo` and checking the kernel build. Remediation runs a 64-bit kernel, where NX is always available.

Kernel or module memory exposure. Detection uses `kernel.kptr_restrict` and `kernel.dmesg_restrict` checks described in [[Kernel-Hardening]]. Remediation restricts kernel address disclosure, which otherwise assists code-reuse attacks against NX.

> [!warning]+ Authorized practice only
> NX experiments use self-compiled demo programs in a disposable VM. Do not attempt to exploit real systems or to bypass protections on hosts you do not own. Keep all testing on private lab networks with synthetic data.

### Detection engineering

Audit rules can watch tools that alter executable memory properties:

```bash
sudo auditctl -w /usr/bin/execstack -p x -k nx_change
sudo auditctl -a always,exit -F arch=b64 -S mprotect -k memory_protect
sudo ausearch -k nx_change -i
```

High rates of `mprotect` calls with `PROT_EXEC` from an unexpected process are worth investigating. SELinux can also emit `execmem` denial records:

```bash
sudo ausearch -m avc -ts recent | grep -i execmem
```

## Practical: check and enforce NX

Commands assume Ubuntu 24.04 or Kali 2025.x with `binutils` installed.

### Check the kernel's NX capability

```bash
grep -E '\b(nx|pae)\b' /proc/cpuinfo | head -n 3
uname -m
```

On a 64-bit system, `uname -m` returns `x86_64` and NX is supported. On 32-bit systems, the `pae` flag indicates the required page-table extension.

### Verify binary stack flags

```bash
readelf -lW /bin/ls | grep GNU_STACK
readelf -lW /bin/bash | grep GNU_STACK
```

Expected result is `RW` flags. An `RWE` flag means the stack is executable and should be corrected.

### Create a demo with an executable stack

This is educational and should be done only in the lab:

```c
#include <stdio.h>

int main(void) {
    printf("nx demo\n");
    return 0;
}
```

```bash
sudo apt-get install -y execstack
gcc -o nx_demo nx_demo.c
execstack -q ./nx_demo
execstack -s ./nx_demo
execstack -q ./nx_demo
readelf -lW ./nx_demo | grep GNU_STACK
execstack -c ./nx_demo
readelf -lW ./nx_demo | grep GNU_STACK
```

`execstack -q` queries the executable stack flag. `-s` sets it, producing an `RWE` stack. `-c` clears it, restoring `RW`. Do not install or run a program with an executable stack in a production environment.

### Inspect runtime permissions

```bash
cat /proc/self/maps | grep -E 'rw-p|r-xp' | head -n 10
grep rwx /proc/self/maps || echo 'no writable-executable mappings'
```

Purpose: confirm that data mappings are not executable and that no writable-executable regions exist in a simple process.

### Apply MemoryDenyWriteExecute in systemd

```bash
sudo systemd-run --unit=labnx \
  --property=MemoryDenyWriteExecute=yes \
  /usr/bin/python3 -c 'print("jit test")'
systemctl show labnx -p MemoryDenyWriteExecute
```

Purpose: start a transient service that cannot create writable-executable memory. A simple print statement works. A JIT runtime that needs executable memory would fail, illustrating the trade-off.

## Advanced: SELinux execmem and JIT trade-offs

SELinux policy can deny three related permissions:

- `execmem` covers anonymous writable and executable memory.
- `execstack` covers an executable stack.
- `execheap` covers executable heap memory.

A denial appears as an AVC record and can be searched with:

```bash
sudo ausearch -m avc -ts recent | grep -E 'execmem|execstack|execheap'
```

This allows a fine-grained decision: permit `execmem` for a trusted JVM or browser runtime while keeping `execstack` denied everywhere.

The trade-off is real. Just-in-time compilers improve performance for JavaScript, Java, and regular-expression engines. Blocking executable memory breaks them or forces an interpreter fallback. On servers that do not run untrusted code, `MemoryDenyWriteExecute=yes` is often safe and valuable. On developer workstations it is usually too restrictive.

## Summary

DEP on Linux is the NX bit, a page-table flag that prevents execution of data pages such as the stack and heap. Verify a binary's stack policy with `readelf -lW` and look for `RW` rather than `RWE`. Inspect a running process with `/proc/1234/maps` and search for `rwx` mappings. NX blocks direct shellcode but not code-reuse attacks, so pair it with [[ASLR-Linux]] and [[Stack-Canaries]]. Consider `noexec` mounts and systemd's `MemoryDenyWriteExecute=`, but account for legitimate JIT requirements before applying them.

## Worked example: auditing memory permissions end to end

A complete NX review looks at the build artifact, the loader, and the running process. The following sequence uses only read-only commands and is safe on production hosts.

Inspect the ELF program headers:

```bash
readelf -lW /usr/bin/id | grep -E 'GNU_STACK|LOAD'
```

The `GNU_STACK` line should show `RW`. The `LOAD` lines describe loadable segments. An executable segment normally shows `R E`, and a writable data segment shows `RW`.

Inspect the running process:

```bash
awk '{print $1, $2}' /proc/self/maps | sort | uniq -c
```

This counts distinct permission strings. Look for `rwx` or `rwxs` entries. A healthy simple process has none.

Compare a compiler-created binary before and after setting an executable stack:

```bash
gcc -o nx_demo nx_demo.c
readelf -lW nx_demo | grep GNU_STACK
execstack -s nx_demo
readelf -lW nx_demo | grep GNU_STACK
execstack -c nx_demo
readelf -lW nx_demo | grep GNU_STACK
```

The middle check shows `RWE`, demonstrating that a post-build tool can weaken a correct compiler default. This is why supply-chain checks should verify final artifacts, not just compiler flags.

### Interpreting a denial

When a program attempts to execute code on a non-executable page, the kernel delivers a segmentation fault. In the journal this often appears as a `segfault` line from the process name, sometimes with an instruction pointer that falls inside a stack address range.

```bash
sudo journalctl -k --since today | grep -i segfault
```

A low instruction pointer that resembles a stack address is consistent with an attempted stack execution. This is a signal to investigate the binary and its input, not evidence that NX failed. NX worked; the program tried something it should not.

## Troubleshooting NX-related failures

Some legitimate programs fail when executable memory is denied:

- Java virtual machines and .NET runtimes use JIT compilation and need writable-executable mappings. Allow them selectively or use interpreter mode.
- Browsers use JIT for JavaScript. Do not apply `MemoryDenyWriteExecute=yes` to a desktop browser profile.
- Some graphics drivers use executable memory for shader compilation.
- Legacy programs with hand-written assembly may request an executable stack through missing `.note.GNU-stack` declarations.

When a service fails after enabling `MemoryDenyWriteExecute=`, check the journal for `Operation not permitted` on `mmap` or `mprotect`. The correct response is a narrow exception for that workload, not disabling the setting globally.

Common errors when inspecting permissions include reading `/proc/self/maps` from a shell rather than the target process. Use the target PID:

```bash
PID=$(pgrep -n labdaemon)
grep rwx "/proc/$PID/maps"
```

Another error is assuming a `noexec` mount prevents all code execution. It blocks direct execution of files on that mount but does not stop a process from reading a script and interpreting it, nor does it prevent executable memory mappings.

## Comparison of memory-protection mechanisms

| Mechanism | What it blocks | What it does not block | Verification |
|---|---|---|---|
| NX bit | Execution of data pages | Code reuse from existing executable pages | `readelf -lW`, `/proc/1234/maps` |
| ASLR | Predictable addresses | Information leaks, low entropy | `sysctl`, repeated map reads |
| Stack canary | Sequential stack overwrite reaching return address | Heap overflow, arbitrary write, pointer overwrite | `readelf -sW` |
| Full RELRO | GOT overwrite | Other memory corruption | `readelf -d` |
| Seccomp | Unneeded syscalls | Malicious use of allowed syscalls | `/proc/1234/status` |

These mechanisms overlap but are not interchangeable. A strong posture checks all of them for every internet-facing binary.

> [!note]+ NX on 32-bit systems
> A 32-bit x86 kernel without PAE cannot enforce the NX bit. Verify with `grep pae /proc/cpuinfo`. Running a 64-bit kernel is the practical solution, and 64-bit systems also provide far better ASLR entropy.

## Common mistakes checklist

- Checking only the compiler flags and not the final binary. Post-build tools can mark a stack executable again.
- Assuming `noexec` prevents all code execution from a directory. It blocks direct execution of files but not interpretation by an interpreter.
- Applying `MemoryDenyWriteExecute=yes` to a service that uses a JIT compiler without testing. Verify the journal for mmap failures after the change.
- Reading `/proc/self/maps` from the wrong process. Use the target PID when assessing a service.
- Ignoring 32-bit systems without PAE. The NX bit cannot be enforced there.
- Treating a segmentation fault as proof that NX failed. It is usually evidence that NX stopped an invalid execution attempt.

A compact verification command records the important facts:

```bash
printf 'gnu_stack=%s rwx_maps=%s\n' \
  "$(readelf -lW /usr/bin/id | awk '/GNU_STACK/ {print $6}')" \
  "$(grep -c rwx /proc/self/maps)"
```

Expected values are `RW` and 0. This does not prove every library is hardened, but it catches the most common regression.

### Where to go next

For a complete memory-protection assessment, follow [[Stack-Canaries]] for overwrite detection, [[ASLR-Linux]] for address unpredictability, and [[Seccomp]] for syscall reduction. Each one addresses a different stage of an exploit chain, and none replaces secure coding.

## Final assessment notes

Report NX status with two pieces of evidence: a build-time check on the binary and a runtime check on the process. The build-time check confirms what the linker requested; the runtime check confirms what the kernel actually mapped. These can differ when a loader, a post-build tool, or a JIT runtime changes permissions after startup.

Explain the consequence of a finding in plain language. An executable stack means injected data could be executed as instructions if another flaw allows control of execution flow. A writable-executable mapping in a browser is expected because of just-in-time compilation, while the same mapping in a small network daemon is suspicious. Context matters more than the raw permission string.

Where a writable-executable mapping is found, identify who created it before recommending removal. Use `lsof` on the mapped file, review the service unit for `MemoryDenyWriteExecute=`, and check SELinux `execmem` denials in audit output. A recommendation to block executable memory without understanding the application will break it and will probably be reverted.

## References

- [readelf man page](https://man7.org/linux/man-pages/man1/readelf.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [execstack man page](https://man7.org/linux/man-pages/man8/execstack.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [mprotect man page](https://man7.org/linux/man-pages/man2/mprotect.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [systemd.exec man page](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html) — systemd project, current. Accessed 2026-11-25.
- [mount man page](https://man7.org/linux/man-pages/man8/mount.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux kernel ELF documentation](https://docs.kernel.org/admin-guide/abi-testing.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [SELinux policy documentation on execmem](https://selinuxproject.org/page/ObjectClassesPerms) — SELinux Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1203 Exploitation for Client Execution](https://attack.mitre.org/techniques/T1203/) — MITRE, current. Accessed 2026-11-25.
