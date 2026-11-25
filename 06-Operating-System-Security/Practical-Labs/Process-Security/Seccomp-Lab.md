---
title: Seccomp Lab
aliases:
  - Secure Computing Mode Lab
  - Syscall Filter Exercise
tags:
  - operating-system-security
  - process-security
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Seccomp Lab

> [!info]+ Key idea
>
> Secure computing mode, called seccomp, limits which system calls a process may make. In this lab you compile a small C program that installs a filter denying one call, watch a normal file operation fail with a permission error, and inspect the kernel's record of the filter.

## Title and Objective

This lab is titled "Restricting system calls with a seccomp filter". Its objective is to demonstrate least privilege at the system-call boundary. You will allow most calls, deny `openat` with an errno result, and confirm that the rest of the program continues to run.

By the end of this lab you will be able to:

1. Explain what a system call is and why restricting them reduces attack surface.
2. Build a libseccomp filter that returns a chosen error for a named call.
3. Explain the role of `PR_SET_NO_NEW_PRIVS` before loading a filter.
4. Verify filter state in `/proc/<pid>/status`.
5. Describe how seccomp is used by browsers, containers, and sandboxed services.

The theory behind this lab is in [[Seccomp-OS]], [[Seccomp-Process]], [[System-Calls-OS]], and [[Application-Sandboxing]].

## Difficulty

Advanced. The code uses a library API and requires careful reading of return values.

## Learning Outcomes

After this lab you can write and compile a minimal seccomp filter, distinguish an errno action from a terminate action, explain why a filter cannot be removed once installed, and list limitations such as argument filtering and architecture dependence.

## Prerequisites

- An Ubuntu 24.04 LTS VM with snapshot support.
- `gcc` 13.x and the `libseccomp-dev` package.
- Basic C knowledge: return codes, `errno`, and `perror`.
- Completion of [[Namespace-Isolation-Lab]] is helpful for the sandboxing context.

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `gcc` | Compile the filter program against libseccomp | `gcc --version` |
| `libseccomp` | Library that builds Berkley Packet Filter programs | `pkg-config --modversion libseccomp` |
| `grep` | Read the `Seccomp` field from `/proc` | `grep --version` |
| `seccomp-tools` | Optional inspector for installed filters | `command -v seccomp-tools` |

Install the required package inside the VM with `sudo apt install libseccomp-dev pkg-config`. `seccomp-tools` is optional and can be skipped.

## Lab Environment

> [!warning+] Filter applies only to the lab process
>
> Take a snapshot named `seccomp-clean`. The program installs a filter in its own process only. It denies one harmless call and never terminates the machine. Do not adapt it into a kill filter for shared processes. All output is illustrative and was not generated in the writing environment; messages and identifiers will differ.

Work in `~/oslabs/seccomp-lab`. The lab produces one source file and one binary.

## Initial Configuration

Create the workspace and confirm the library:

```bash
# Purpose: prepare the directory and check the seccomp library version.
mkdir -p ~/oslabs/seccomp-lab
cd ~/oslabs/seccomp-lab
pkg-config --modversion libseccomp
gcc --version | head -n 1
grep Seccomp /proc/self/status
```

## Safety Requirements

- Run the program only inside the VM as an ordinary user.
- Use the `SCMP_ACT_ERRNO` action, not a kill action, so the process remains controlled.
- Do not install the filter into a shell or a service.
- Do not write directly to `/proc` or `/sys` settings.
- Treat all sample messages and identifiers as illustrative.

## Step-by-Step Procedure

1. Create `seccomp_demo.c` from the Commands and Scripts section.
2. Compile it with `gcc -O0 -Wall -Wextra -o seccomp_demo seccomp_demo.c -lseccomp`.
3. Run it once in the foreground and record the message that follows filter installation.
4. Run it in the background so the twenty-second pause lets you inspect its status from another shell.
5. Read the `Seccomp` field from `/proc/<pid>/status` and note the value.
6. Confirm that the failed file operation did not stop the program, because the allowed `write` call still works.
7. Modify the rule action to `SCMP_ACT_ALLOW` in a copy of the source and confirm the file operation then succeeds.
8. Add a second rule that denies `socket` with `EPERM` and verify that a socket creation attempt fails while file access succeeds.
9. Explain in your notes why the filter cannot be removed without restarting the process.
10. Stop the background process and confirm it exits cleanly.

## Commands and Scripts

Save this as `seccomp_demo.c`:

```c
#define _GNU_SOURCE
#include <stdio.h>
#include <string.h>
#include <errno.h>
#include <unistd.h>
#include <sys/prctl.h>
#include <seccomp.h>

int main(void)
{
    scmp_filter_ctx ctx;
    FILE *handle;
    int rc;

    ctx = seccomp_init(SCMP_ACT_ALLOW);
    if (ctx == NULL) {
        fprintf(stderr, "seccomp_init failed\n");
        return 1;
    }

    rc = seccomp_rule_add(ctx, SCMP_ACT_ERRNO(EPERM), SCMP_SYS(openat), 0);
    if (rc < 0) {
        fprintf(stderr, "seccomp_rule_add failed: %d\n", rc);
        seccomp_release(ctx);
        return 1;
    }

    rc = prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0);
    if (rc < 0) {
        perror("prctl PR_SET_NO_NEW_PRIVS");
        seccomp_release(ctx);
        return 1;
    }

    rc = seccomp_load(ctx);
    if (rc < 0) {
        fprintf(stderr, "seccomp_load failed: %d\n", rc);
        seccomp_release(ctx);
        return 1;
    }
    printf("filter installed, attempting to open /etc/hostname\n");
    fflush(stdout);

    handle = fopen("/etc/hostname", "r");
    if (handle == NULL) {
        printf("fopen blocked: %s\n", strerror(errno));
    } else {
        printf("fopen succeeded\n");
        fclose(handle);
    }

    printf("pausing 20 seconds, inspect /proc status now\n");
    fflush(stdout);
    sleep(20);

    seccomp_release(ctx);
    return 0;
}
```

Compile and run:

```bash
# Purpose: build the filter program with warnings enabled.
gcc -O0 -Wall -Wextra -o seccomp_demo seccomp_demo.c -lseccomp

# Purpose: run once in the foreground to see the result.
./seccomp_demo

# Purpose: run in the background and inspect the kernel recorded filter state.
./seccomp_demo > seccomp-run.txt &
PID=$!
sleep 2
cat seccomp-run.txt
grep -E '^(NoNewPrivs|Seccomp):' "/proc/$PID/status"
wait "$PID"
```

## Expected Output

Illustrative foreground output:

```text
filter installed, attempting to open /etc/hostname
fopen blocked: Operation not permitted
pausing 20 seconds, inspect /proc status now
```

Illustrative `/proc/<pid>/status` excerpt:

```text
NoNewPrivs:     1
Seccomp:        2
```

`Seccomp: 2` means filter mode. A value of `0` means no seccomp, and `1` means strict mode, which allows only a small fixed set of calls.

If you change the action to allow, the illustrative result becomes:

```text
filter installed, attempting to open /etc/hostname
fopen succeeded
```

The difference proves the denial came from the filter rather than from file permissions.

## Technical Explanation

A system call is the controlled entry point from user space into the kernel. Programs request file access, process creation, networking, and memory operations through system calls. Each call is an opportunity for the kernel to enforce policy. Seccomp uses the kernel's filter mechanism to decide, for each call, whether to allow it, return an error, kill the thread, or notify a supervisor.

libseccomp builds a small filter program and loads it through the `seccomp` system call. `seccomp_init(SCMP_ACT_ALLOW)` sets the default action to allow everything. Each rule then overrides the default for one call. The lab denies `openat` with `EPERM`, which is the errno form of "Operation not permitted". Modern glibc uses `openat` for `fopen`, so the rule blocks the file operation while leaving `write` and `sleep` available.

Before loading a filter, an unprivileged process must set the no-new-privs flag with `prctl`. This prevents the process from gaining privileges through set-user-ID or file-capability execution after the filter is in place. Without it, a filter could be bypassed by executing a more privileged binary. Once loaded, a seccomp filter cannot be removed; it persists for the life of the process and is inherited by children created with `fork`.

```mermaid
flowchart TD
    A["Process calls fopen"] --> B["glibc issues openat system call"]
    B --> C{"Seccomp filter consulted"}
    C -->|"default allow"| D["Kernel performs open"]
    C -->|"rule returns EPERM"| E["Call fails with Operation not permitted"]
    E --> F["Program continues because write is allowed"]
```

## Security Analysis

Seccomp reduces attack surface by removing system calls a program does not need. A web browser renderer, a media decoder, or a containerised service rarely needs to create raw sockets or load kernel modules. Denying those calls limits what injected code can do even if it gains execution inside the process. This is defence in depth, not a repair for memory bugs.

Actions differ in severity. `SCMP_ACT_ERRNO` returns a controlled error and lets the program handle failure. `SCMP_ACT_KILL_PROCESS` terminates the process immediately, which is useful for high-assurance sandboxes but harsh for general applications. `SCMP_ACT_NOTIFY` delegates the decision to a supervisor process, enabling richer policy at the cost of complexity and latency.

Limitations matter. Filters are architecture specific because system call numbers differ. Argument filtering is possible but complex, and a rule that matches only a call number may still allow dangerous uses. Seccomp does not inspect user-space behaviour, file contents, or network payloads. A determined attacker may achieve goals using only allowed calls. Combine seccomp with namespaces, capabilities, non-executable memory, and careful input validation for a layered design.

## Verification

- The binary compiles without warnings using `-Wall -Wextra`.
- The first run prints the filter-installed message and the blocked `fopen` message.
- The background run shows `NoNewPrivs: 1` and `Seccomp: 2` in `/proc`.
- The program continues to print the pause message after the denied call.
- The allow variant opens the file successfully.
- A socket rule variant denies socket creation while file access still works.
- The background process exits with status zero after the pause.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `seccomp.h: No such file` | Development package missing | Install `libseccomp-dev` inside the VM |
| `undefined reference to seccomp_init` | Library not linked | Add `-lseccomp` at the end of the compile command |
| `seccomp_load failed: -1` | no-new-privs not set or an older kernel | Keep the `prctl` call and confirm the VM runs a current kernel |
| `fopen succeeded` unexpectedly | filter not loaded or wrong syscall name | Check `seccomp_load` return and use `SCMP_SYS(openat)` |
| `Seccomp: 0` in `/proc` | Inspecting the wrong process | Use the identifier printed by the background run |
| Program exits immediately | A kill action was substituted | Use `SCMP_ACT_ERRNO(EPERM)` as shown |

## Cleanup

1. Confirm no background demo is running with `pgrep -a seccomp_demo`.
2. Remove the lab directory: `rm -rf ~/oslabs/seccomp-lab`.
3. Shut down the VM and restore the `seccomp-clean` snapshot.
4. Keep only your comparison of allow and deny actions for assessment.

## Review Questions

1. What is a system call and why is it a useful policy point?
2. What does `SCMP_ACT_ALLOW` set as the default behaviour?
3. Why must `PR_SET_NO_NEW_PRIVS` be set before loading a filter as an unprivileged user?
4. What does `Seccomp: 2` mean in `/proc/<pid>/status`?
5. Compare `SCMP_ACT_ERRNO` with `SCMP_ACT_KILL_PROCESS`.
6. Name two limitations of seccomp as a sandboxing mechanism.

## References

- [seccomp(2) — Linux man-pages](https://man7.org/linux/man-pages/man2/seccomp.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [prctl(2) — Linux man-pages](https://man7.org/linux/man-pages/man2/prctl.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [libseccomp API documentation](https://github.com/seccomp/libseccomp) — libseccomp project, current. Accessed 2026-11-25.
- [Seccomp BPF — kernel documentation](https://www.kernel.org/doc/html/latest/userspace-api/seccomp_filter.html) — Linux Kernel Organization, current. Accessed 2026-11-25.
- [Docker seccomp profile documentation](https://docs.docker.com/engine/security/seccomp/) — Docker, current. Accessed 2026-11-25.
- [NIST SP 800-190: Application Container Security Guide](https://doi.org/10.6028/NIST.SP.800-190) — NIST, 2017. Accessed 2026-11-25.
- [CWE-250: Execution with Unnecessary Privileges](https://cwe.mitre.org/data/definitions/250.html) — MITRE, current. Accessed 2026-11-25.
