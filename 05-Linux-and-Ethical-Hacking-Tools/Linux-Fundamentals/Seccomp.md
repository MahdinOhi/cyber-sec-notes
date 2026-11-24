---
title: Seccomp
aliases:
  - seccomp-bpf
  - secure computing mode
tags:
  - linux
  - security
  - syscall-filtering
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Seccomp

> [!info]+ Key idea
> Seccomp, short for secure computing mode, lets a process install a kernel-enforced filter that decides which system calls it may make. Once installed the filter cannot be removed, so a compromised service that never needs `socket()` or `execve()` can be prevented from calling them at all, even with full user privileges.

## Fundamentals: shrinking the kernel interface

A Linux userspace program interacts with the kernel almost entirely through system calls, abbreviated syscalls. There are more than three hundred on a modern 64-bit system. Most programs use a small fraction of them. A web server might need perhaps forty.

A buffer overflow that gives an attacker control of instruction pointer often works by invoking a system call such as `execve("/bin/sh", ...)` or `socket(...)`. Seccomp removes those options by making the kernel reject the call before it performs any work.

Seccomp was introduced in Linux 2.6.12 in a very limited form called strict mode, which allowed only `read`, `write`, `exit`, and `sigreturn`. That mode was too restrictive for general applications. The practical version, merged in Linux 3.5, is seccomp-BPF, which uses a small bytecode program to decide what to do with each syscall.

Two filters can be applied at different times:

- A seccomp filter installed before `execve` is inherited by the program that runs. This is how a launcher can restrict a child.
- A filter installed by the program itself after startup can be narrower, because the program knows which syscalls it needs after initialisation.

> [!important]+ Seccomp is not a sandbox by itself
> Seccomp filters system call numbers, not file paths, network destinations, or data content. A process allowed to call `openat` can still open any file that ordinary permissions and [[SELinux]] or [[AppArmor]] allow. Use seccomp together with namespaces, capabilities, and MAC.

## Technical internals: BPF program execution

### Modes

A thread's seccomp mode is reported in `/proc/1234/status` as a number:

- 0 means disabled.
- 1 means strict mode.
- 2 means filter mode, meaning a seccomp-BPF program is attached.

Check your shell with:

```bash
grep Seccomp /proc/self/status
```

### The filter program

A seccomp filter is a classic Berkeley Packet Filter, abbreviated cBPF, program. Despite the name, it is not only for networking. The kernel runs the program with a `seccomp_data` structure as input:

- `nr` is the syscall number.
- `arch` identifies the architecture and ABI.
- `instruction_pointer` is the address of the syscall instruction.
- `args` contains up to six arguments as 64-bit values.

The filter returns an action. Common actions are:

- `SECCOMP_RET_ALLOW` permits the call.
- `SECCOMP_RET_ERRNO` fails the call with a chosen errno value.
- `SECCOMP_RET_TRAP` delivers a SIGSYS signal so the program can handle or log it.
- `SECCOMP_RET_KILL_THREAD` kills the calling thread.
- `SECCOMP_RET_KILL_PROCESS` kills the whole process.
- `SECCOMP_RET_TRACE` forwards the decision to a tracing process such as a sandbox supervisor.
- `SECCOMP_RET_USER_NOTIF` delegates the decision to a user-space listener, available since kernel 5.0.

When multiple filters are attached, the kernel evaluates all of them and applies the most severe action. Filters can only reduce allowed behaviour; none can grant a call that another filter denies.

### Architecture checks

Syscall numbers differ between architectures. A robust filter first checks the `arch` field and then compares syscall numbers. Without an architecture check, a filter written for x86-64 may behave incorrectly on a 32-bit process or the historic x32 ABI. Filters should explicitly deny unknown architectures rather than allow by default.

### The no-new-privileges requirement

To install a seccomp filter, a process normally needs `CAP_SYS_ADMIN` in its user namespace or must set the no-new-privileges flag. Setting no-new-privileges is the standard approach because it costs no privilege. When the flag is set, the process and its children cannot gain privileges through setuid or file-capability executables.

In systemd, `NoNewPrivileges=true` sets this flag. In Docker it is enabled by default for seccomp to work for unprivileged container processes.

### Filters are irreversible

A filter persists for the lifetime of the thread and is inherited across `fork`, `clone`, and `execve`. There is no syscall to remove it. This is a deliberate security property and also the main operational hazard: a filter that is too strict can break the application with no way to relax it at runtime.

The decision path looks like this:

```mermaid
flowchart TD
    A["Program calls syscall"] --> B["Kernel checks seccomp mode"]
    B -->|"Mode 0"| G["Proceed to normal syscall handling"]
    B -->|"Mode 1 or 2"| C["Build seccomp_data structure"]
    C --> D["Run BPF filter program"]
    D --> E{"What action was returned"}
    E -->|"Allow"| G
    E -->|"Errno or trap"| F["Call fails with chosen result"]
    E -->|"Kill"| H["Process terminated"]
```

The diagram shows why seccomp is efficient. The decision happens at the syscall entry point, before the kernel opens files, allocates memory, or touches the network.

## Security analysis: what seccomp stops

Seccomp is strong against exploitation techniques that need a specific syscall. Common examples:

- Blocking `execve` prevents a shell payload after memory corruption.
- Blocking `socket` and `connect` prevents a reverse shell.
- Blocking `ptrace` and `process_vm_readv` prevents inspection of other processes.
- Blocking `mount`, `unshare`, and `setns` prevents container escape steps that reconfigure namespaces.
- Blocking `keyctl` reduces access to kernel keyrings.

Docker's default seccomp profile is a allow-list of roughly three hundred syscalls with a small deny list for dangerous operations such as `clone` with `CLONE_NEWUSER`, `keyctl`, and `mount`. Kubernetes applies seccomp profiles through pod security context settings.

### Limitations and bypass considerations

Seccomp filters syscall numbers and simple argument values. They cannot inspect pointed-to memory. A filter that tries to check the pathname passed to `openat` by examining the pointer value will not see the string, because strings live in userspace memory. A program can also change memory between the check and use. For path-level control use [[AppArmor]] or [[SELinux]].

Other limitations:

- A filter that allows a broad syscall such as `io_uring_setup` may expose indirect access to operations that were intended to be blocked. This is an active area of kernel and runtime research. Keep runtimes updated and review new syscall families when tightening profiles.
- Seccomp does not limit CPU or memory. Use [[Control-Groups]].
- A process may make allowed syscalls in harmful sequences. Seccomp cannot detect malicious intent.
- `SECCOMP_RET_TRACE` and user notification shift decisions to user space, which can become a bottleneck or a new attack surface if the supervisor is buggy.

### Misconfiguration scenarios

Scenario one: a filter is too strict and the application dies at startup with `SIGSYS`. Detection uses `journalctl`, `dmesg`, and `ausearch -m SECCOMP`. Remediation adds the missing syscall to the allow list and retests.

Scenario two: a filter misses an architecture check, so a 32-bit binary bypasses intended restrictions. Detection uses `auditctl -F arch=b32` rules and reviewing the filter source. Remediation adds an explicit architecture guard.

Scenario three: a container runs with `--security-opt seccomp=unconfined`. Detection uses `docker inspect --format '{{json .HostConfig.SecurityOpt}}' labctr` and looking for `seccomp=unconfined` in orchestration manifests. Remediation removes the override.

Scenario four: a process is expected to be confined but `/proc/1234/status` shows `Seccomp: 0`. Detection is a simple inventory check. Remediation is to restore the launcher's filter configuration.

> [!warning]+ Authorized practice only
> Build and test seccomp profiles in a disposable virtual machine or lab container. Use synthetic applications you control. Do not remove seccomp from production containers to fix a compatibility issue without a documented risk decision. Never test filter bypass against systems you do not own.

## Practical: observing and applying seccomp

Commands assume Ubuntu 24.04 or Kali 2025.x with systemd and Docker where mentioned.

### Check the current filter state

```bash
grep Seccomp /proc/self/status
grep -E '^(NoNewPrivs|Seccomp):' /proc/1/status
```

Expected output on an ordinary shell is `Seccomp: 0`. Inside a default Docker container it is typically `Seccomp: 2`.

### Apply a syscall filter with systemd-run

```bash
sudo systemd-run --unit=labseccomp \
  --property=NoNewPrivileges=yes \
  --property=SystemCallFilter=~@mount \
  --property=SystemCallFilter=~@debug \
  --property=SystemCallErrorNumber=EPERM \
  /bin/sleep 120
systemctl show labseccomp -p SystemCallFilter -p NoNewPrivileges
```

Purpose: start a transient service that blocks the systemd-defined `mount` and `debug` syscall groups. The `~` prefix means deny the group. `SystemCallErrorNumber=EPERM` makes blocked calls fail with a permission error instead of killing the process, which is easier to debug.

Verify the effect with a follow-up transient unit that tries a blocked call:

```bash
sudo systemd-run --unit=labmount \
  --property=NoNewPrivileges=yes \
  --property=SystemCallFilter=~@mount \
  /bin/mount -t tmpfs tmpfs /mnt
sudo journalctl -u labmount -n 20
```

The mount fails with a permission error. Common error: omitting `NoNewPrivileges=yes` causes systemd to refuse to install the filter for an unprivileged service.

### Use Docker profiles

```bash
docker run --rm -it alpine sh -c 'grep Seccomp /proc/self/status'
docker run --rm -it --security-opt seccomp=unconfined alpine sh -c 'grep Seccomp /proc/self/status'
docker inspect "$(docker run -d --name labctr alpine sleep 300)" \
  --format '{{json .HostConfig.SecurityOpt}}'
docker rm -f labctr
```

The first run shows `Seccomp: 2` because the default profile applies. The second shows a lower value because filtering is disabled. The third displays the security options for the created container. Clean up the container as shown.

To use a custom profile:

```bash
docker run --rm -it --security-opt seccomp=/path/to/profile.json alpine sh
```

The profile is JSON and is loaded by the runtime through `libseccomp`.

### Detect blocked calls with audit

```bash
sudo auditctl -a always,exit -F arch=b64 -S execve -k exec_monitor
sudo ausearch -m SECCOMP -ts recent
sudo ausearch -k exec_monitor -i | head -n 20
```

`ausearch -m SECCOMP` finds records generated when a filter blocks a call. The exact record type depends on kernel and audit configuration; on some systems blocked calls appear only in `journalctl -k` as `audit: type=1326`. Verify on the lab host with a deliberate denied call before relying on the rule.

### A minimal C example with libseccomp

This educational program allows only `write`, `exit_group`, and `rt_sigreturn`, then attempts to open a file. It is a demonstration, not a production filter.

```c
#define _GNU_SOURCE
#include <seccomp.h>
#include <stdio.h>
#include <unistd.h>
#include <fcntl.h>

int main(void) {
    scmp_filter_ctx ctx = seccomp_init(SCMP_ACT_ERRNO(EPERM));
    if (!ctx) return 1;

    seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(write), 0);
    seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(exit_group), 0);
    seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(rt_sigreturn), 0);

    if (seccomp_load(ctx) != 0) {
        seccomp_release(ctx);
        return 2;
    }

    int fd = open("/etc/hostname", O_RDONLY);
    if (fd < 0) {
        write(STDOUT_FILENO, "open blocked by seccomp\n", 24);
    }
    seccomp_release(ctx);
    return 0;
}
```

Compile on a lab host with the development package installed:

```bash
sudo apt-get install -y libseccomp-dev
gcc -o seccomp_demo seccomp_demo.c -lseccomp
./seccomp_demo
```

`seccomp_init` sets the default action to return `EPERM` for anything not explicitly allowed. Each `seccomp_rule_add` permits one syscall. `seccomp_load` installs the filter and is irreversible for that process. The expected result is the line `open blocked by seccomp`.

> [!tip+] Start with ERRNO, not KILL
> During development use `SCMP_ACT_ERRNO` or systemd's `SystemCallErrorNumber=EPERM`. A filter that returns kill makes debugging hard because the process disappears without a useful error. Switch to kill actions only after the profile is proven.

## Advanced: user notification and profile engineering

Seccomp user notification lets a supervisor process decide whether a syscall should proceed. This enables fine-grained policies such as allowing file access only after checking a path in user space. It is used by some sandbox runtimes and container tools.

Profile engineering for real applications follows a repeatable process:

1. Run the application with a permissive tracing profile that logs calls.
2. Exercise representative workflows.
3. Build an allow list from observed syscalls and add architecture guards.
4. Apply the profile with errno actions in staging.
5. Review audit and journal output for blocked calls.
6. Switch to a stricter default action only after a full test cycle.

Tools such as `strace -c -f` help identify the syscall set:

```bash
strace -f -c -o /tmp/syscalls.txt /usr/local/bin/labdaemon
awk 'NR>2 {print $NF}' /tmp/syscalls.txt | sort -u
```

`strace -c` counts syscalls; `-f` follows child processes. The output guides the allow list. Note that tracing changes timing and may not capture rarely used code paths.

### Performance and limitations

Seccomp evaluation cost grows with the number of rules because the BPF program runs on every syscall. Well-designed filters put the most common syscalls early and use architecture guards first. For most services the overhead is small compared with the work the syscalls perform.

## Summary

Seccomp installs an irreversible kernel filter that decides which system calls a thread may make. Filters are BPF programs evaluated at syscall entry using syscall number, architecture, instruction pointer, and arguments. Modes are reported as 0, 1, or 2 in `/proc/1234/status`. Use `SystemCallFilter=` with `NoNewPrivileges=true` in systemd, Docker's default profile or custom JSON profiles for containers, and `libseccomp` for direct integration. Because seccomp cannot inspect pointed-to data or limit resources, combine it with MAC and cgroups. Develop filters with errno actions, verify blocked calls with journal and audit, and check that confined processes really report filter mode 2.

## Worked example: derive a profile from strace output

Profile development is easier when it starts from evidence. The following loop runs on a lab host with a simple program you control.

Record the syscalls the program uses:

```bash
strace -f -c -o /tmp/syscalls.txt /usr/local/bin/labdaemon
head -n 30 /tmp/syscalls.txt
```

Purpose: `strace -c` counts each syscall and reports time spent. `-f` follows child processes. Use the output as a starting allow list, not a complete one, because rarely used code paths may not run during the test.

Convert names to a reviewable list:

```bash
awk 'NR>2 && NF>3 {print $NF}' /tmp/syscalls.txt | sort -u \
  > /tmp/syscall-allowlist.txt
wc -l /tmp/syscall-allowlist.txt
```

Apply a systemd profile that blocks two high-risk syscall groups while the application is exercised:

```bash
sudo systemd-run --unit=labseccomp \
  --property=NoNewPrivileges=yes \
  --property=SystemCallFilter=~@mount \
  --property=SystemCallFilter=~@debug \
  --property=SystemCallErrorNumber=EPERM \
  /usr/local/bin/labdaemon
sudo journalctl -u labseccomp -n 50
```

Any `EPERM` failure identifies a needed adjustment. Repeat with representative workloads until no new denials appear.

### Confirm inheritance and irreversibility

```bash
sudo systemd-run --unit=labcheck --property=NoNewPrivileges=yes \
  --property=SystemCallFilter=~@mount /bin/sh \
  -c 'grep Seccomp /proc/self/status'
```

The child shell reports filter mode 2, proving the filter survived `execve`. A process cannot later remove it, which is why a too-strict filter requires a service restart.

## Troubleshooting seccomp failures

The service dies immediately with SIGSYS. Switch the default action to `EPERM` during development so the failing syscall is visible in logs. Add the missing syscall and retest.

systemd refuses to apply the filter. `NoNewPrivileges=yes` is required for unprivileged services. Add it and reload.

A container behaves differently from the host. Check the runtime security options with `docker inspect` and read `Seccomp` from `/proc/1/status` inside the container. A custom profile may be missing entries present in the default profile.

A 32-bit process bypasses the filter. Ensure the filter includes an architecture guard. Test with `auditctl -F arch=b32` rules during development.

> [!important]+ Filter scope
> Seccomp restricts syscalls, not paths. A process allowed to call `openat` can still open any file permitted by DAC and MAC. Combine seccomp with [[AppArmor]] or [[SELinux]] for path-level control.

## Comparison of filter actions

| Action | Effect | Best use |
|---|---|---|
| `SECCOMP_RET_ALLOW` | Permits the call | Explicit allow list |
| `SECCOMP_RET_ERRNO` | Returns an error | Development and tuning |
| `SECCOMP_RET_TRAP` | Delivers SIGSYS | Custom handling and logging |
| `SECCOMP_RET_KILL_THREAD` | Kills calling thread | Production hardening after testing |
| `SECCOMP_RET_TRACE` | Delegates decision | Supervisor-based sandboxes |
| `SECCOMP_RET_USER_NOTIF` | User-space decision | Fine-grained policy with a broker |

Start with `ERRNO`, move to `TRAP` or kill actions only after observation is complete.

## References

- [Seccomp BPF documentation](https://docs.kernel.org/userspace-api/seccomp_filter.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [seccomp man page](https://man7.org/linux/man-pages/man2/seccomp.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [libseccomp documentation](https://github.com/seccomp/libseccomp) — libseccomp project, current. Accessed 2026-11-25.
- [systemd.exec man page](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html) — systemd project, current. Accessed 2026-11-25.
- [Docker seccomp security profiles](https://docs.docker.com/engine/security/seccomp/) — Docker, current. Accessed 2026-11-25.
- [Kubernetes seccomp documentation](https://kubernetes.io/docs/tutorials/security/seccomp/) — Kubernetes, current. Accessed 2026-11-25.
- [strace man page](https://man7.org/linux/man-pages/man1/strace.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1611 Escape to Host](https://attack.mitre.org/techniques/T1611/) — MITRE, current. Accessed 2026-11-25.
