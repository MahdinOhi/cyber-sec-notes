---
title: Fork and Exec on Unix-Like Systems
aliases:
  - Fork and Exec OS
  - fork exec
tags:
  - operating-system-security
  - process-security
  - linux-internals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Fork and Exec on Unix-Like Systems

> [!info]+ Key idea
>
> On Unix-like systems a new program is started in two steps: fork duplicates a process and exec replaces its program image. This split lets the kernel and the programmer adjust the child's identity and resources before untrusted code runs.

## Introduction

Unix designed process creation around two separate system calls. `fork` creates a child process that is a near copy of the caller. `execve` replaces the current program image with a new executable. A shell combines them: it forks a child, then the child execs the command you typed.

This separation is one of the most important ideas in Unix security. Because the child exists for a short time before exec, a program can change the child's user identity, close file descriptors, change its working directory, install a restricted environment, and apply resource limits. Those changes apply to the new program when exec loads it. This is how login programs drop privilege, how web servers isolate workers, and how containers set up a sandbox.

This note explains fork, the exec family, copy-on-write, the security checks around them, and how to observe them. It covers Linux behaviour primarily, with notes on differences in other Unix-like systems.

## Fork in Detail

`fork` is a system call (a controlled entry into the kernel) with no arguments. It creates a new process whose memory, file descriptors, and credentials initially mirror the caller's. The call returns twice: once in the parent with the child's process identifier, and once in the child with zero. On failure it returns minus one in the parent and sets an error code.

The near-copy nature of fork has consequences:

- The child gets its own copy of the address space eventually, but the kernel starts by sharing pages. See copy-on-write below.
- The child inherits open file descriptors. Both parent and child refer to the same underlying open file description, so they share the file offset. A program that forgets to close a sensitive descriptor can leak it to a child.
- The child inherits the user and group identifiers, the working directory, the environment, and signal dispositions.
- The child gets a new process identifier and a parent link to the caller.
- Resource usage and accounting counters are reset or divided according to kernel rules.

A common mistake is assuming the child starts from the beginning of `main`. It does not. The child continues executing at the exact point where `fork` returned. Programmers use the return value to branch into parent and child code paths.

```c
#include <unistd.h>
#include <stdio.h>
#include <sys/wait.h>

int main(void) {
    pid_t pid = fork();
    if (pid < 0) {
        perror("fork");
        return 1;
    }
    if (pid == 0) {
        printf("child sees pid=0\n");
        _exit(0);
    }
    printf("parent sees child pid=%d\n", pid);
    wait(NULL);
    return 0;
}
```

Compile with `gcc -Wall fork_demo.c -o fork_demo` and run in an isolated lab directory. The expected output is the child line and the parent line, in an order that depends on scheduling. This is safe and does not need privilege.

## Copy-on-Write

Copying a whole address space at fork would be slow. Linux uses copy-on-write (a technique where parent and child share the same physical memory pages until one writes to a page). The kernel marks the shared pages read-only in both page tables (the data structures that map virtual addresses to physical memory). If either process writes, the CPU raises a fault, the kernel allocates a fresh page for the writer, updates the mapping, and resumes.

This design has two benefits. Fork is fast because no memory is copied immediately. Memory is saved because pages that are never written remain shared. This is why forking a large server process is cheap in practice.

The security angle is subtle. Because pages are shared until written, secrets in memory are present in both processes until one modifies them. A child that inherits a parent's memory can read passwords or keys that the parent loaded. That is exactly why programs that exec a less trusted program should scrub or close sensitive state before the exec, and why set-user-identification programs must be careful about inherited descriptors.

Linux provides the `/proc/<pid>/smaps_rollup` file to inspect memory usage, but it does not show sharing directly. The `smaps` file shows fields such as `Shared_Clean` and `Private_Dirty` that reveal copy-on-write effects. Reading your own process is safe.

## The Exec Family

The exec family replaces the current process image with a new program. The variants differ in how they take arguments and how they search for the executable.

- `execve(path, argv, envp)` is the kernel system call. It takes an exact path, an argument array, and an environment array.
- `execv(path, argv)` uses the caller's environment.
- `execvp(file, argv)` searches the `PATH` environment variable if the name has no slash.
- `execl`, `execle`, `execlp` take arguments as a variable list rather than an array.
- `execvpe` adds environment control with `PATH` search.

The C library functions are wrappers that end in the `execve` system call. Security reviewers prefer the `e` variants because they make the environment explicit. An attacker who controls `PATH` can influence `execvp` to run a different program. This is a known weakness in scripts and set-user-identification programs.

When exec succeeds, the old program code, heap, and stacks are discarded. New memory maps are created for the executable and its libraries. File descriptors marked close-on-exec are closed; others remain open. Signal handlers are reset to default because the handler code no longer exists. Ignored signals remain ignored. The process identifier and parent link stay the same, so from the kernel's view the process continues while its program changes.

> [!note]+
>
> The phrase "exec replaces the process" is a useful simplification. More precisely, exec replaces the program image inside the same process. The identity and identifier survive.

## Security Checks and Privilege

The kernel checks several things during exec.

First, it verifies that the file is executable and readable as required. The permission bits and any mandatory access control policy are applied. On Linux, an executable file that is writable by others is often refused when executed with elevated identity, because an attacker could change the code after it was approved.

Second, it honours the set-user-identification and set-group-identification bits on the executable. A set-user-identification program runs with the identity of the file owner rather than the caller. This is how `sudo` and `su` work. The kernel carefully records real, effective, and saved identifiers. See [[Process-Credentials-Process]].

Third, Linux security modules can deny the exec. SELinux checks whether the caller's context may execute the file's context. AppArmor checks the executable's profile. These checks happen inside the kernel at the moment of exec, so a denial cannot be bypassed by user code.

Fourth, capabilities may be recalculated. Linux capabilities (fine-grained privileges that split root power into named units) are adjusted when a process changes identity. A set-user-identification root program usually gains full capabilities, which is why such programs are heavily audited.

A classic safe pattern is to use fork and exec to drop privileges before running untrusted work:

```c
#include <unistd.h>
#include <sys/wait.h>
#include <stdio.h>

int main(void) {
    pid_t pid = fork();
    if (pid == 0) {
        if (setgid(65534) != 0 || setuid(65534) != 0) {
            _exit(1);
        }
        char *args[] = {"/usr/bin/id", NULL};
        execv(args[0], args);
        _exit(1);
    }
    wait(NULL);
    return 0;
}
```

This lab program forks, and the child changes its group and user identifiers to the nobody account (commonly numeric 65534) before exec. The `id` command then reports the unprivileged identity. Compile with `gcc -Wall drop.c -o drop` and run as a normal user. The expected output is an `id` line showing uid and gid 65534. Running as root first is not required and is not recommended outside a lab.

## The Fork and Exec Diagram

```mermaid
flowchart TD
    A["Parent running"] --> B["fork system call"]
    B --> C["Child created with copied state"]
    C --> D["Optional setup in child"]
    D --> E["close descriptors, drop privileges, set limits"]
    E --> F["execve system call"]
    F --> G["Kernel checks file and policy"]
    G --> H["New program image loaded"]
    H --> I["Child runs new program"]
```

The diagram highlights the setup window between fork and exec. That window is where a programmer can make the child safer. It is also where mistakes happen. A descriptor left open becomes a channel into the new program. A privilege not dropped gives the new program more power than intended.

## Observing Fork and Exec

Linux exposes exec through the audit subsystem and through tracing.

```bash
sudo auditctl -a always,exit -F arch=b64 -S execve
sudo ausearch -sc execve -i | head -20
```

The first command installs a rule for the `execve` system call. The second searches the audit log for exec events and interprets fields. `head` limits output. The expected output is a list of audit records with fields such as `exe`, `cmdline`, `uid`, and `ppid`. Root privilege is required. Some distributions use a different audit backend; verify availability first.

For interactive tracing of a single program and its children:

```bash
strace -f -e trace=execve,fork,vfork,clone /bin/ls
```

`strace` traces system calls. The `-f` flag follows forks, `-e trace` names the calls of interest, and the final argument is the program to run. The expected output is a series of system call lines on standard error. This is safe for a harmless command. See [[strace]].

Windows has no fork. Its equivalent flow is `CreateProcess`, sometimes with `CREATE_SUSPENDED` so the parent can modify the child before it runs. Sysmon event identifier 1 records the creation with command line and hash. See [[Process-Creation-OS]].

## Advanced Perspective

Linux implemented `fork` efficiently over decades. Early kernels copied page tables and pages eagerly. The introduction of copy-on-write made fork practical for servers. `vfork` was an optimisation that shared the address space and suspended the parent until the child execed or exited; it is now mostly historic and documented as unsafe for general use. `clone` generalised creation with flags that choose which resources to share, and it underpins both threads and containers.

The `posix_spawn` library call offers another path. It combines creation and exec inside a single library function, often using `clone` with a flag that avoids copy-on-write overhead. Applications that only want to start a program, not reconfigure a child, prefer `posix_spawn` for performance.

From a security research view, the fork and exec split has been used both for defence and for attack. Defensively, it enables privilege dropping and sandbox setup. Offensively, an attacker who can influence the arguments of `execve` can choose what runs. This is why command injection (a flaw where untrusted input becomes part of a command) is dangerous: the shell or program calls exec with attacker-shaped arguments. The fix is to avoid shells, pass arguments as separate array elements, and validate input. That topic belongs to web and application security; the process-level lesson is that exec is the moment untrusted data turns into execution.

> [!important]+
>
> A command line is data until exec turns it into a program. Treat every path and argument that reaches exec as a potential control point. This is why defenders log command lines and why developers avoid string-concatenated shell commands.

## Historical Background

The fork and exec split came from early Unix at Bell Labs in the 1970s. The designers wanted a small kernel and a flexible shell. Instead of building one large call that created and loaded a program, they provided two simple primitives. The shell could then combine them and adjust the child in between. This design has survived for decades because it is simple and composable.

Copy-on-write was added later as machines gained virtual memory. The first implementations copied the parent's pages eagerly, which was correct but slow. Designers observed that most children called exec almost immediately, so copying was wasted work. Sharing pages until a write solved the problem. Later optimisations such as `posix_spawn` addressed cases where a program only wants to start another program and needs no setup window.

The security meaning of the design also evolved. Early Unix had simple permission bits and set-user-identification executables. Modern systems add mandatory access control, capabilities, and seccomp filters that can be applied in the window between fork and exec. The original split turned out to be an ideal hook point for layered security, which is one reason it remains central.

## Common Mistakes and Misconceptions

A frequent mistake is expecting the child to start at the beginning of the program. It resumes at the point where `fork` returned. New learners often write code that runs parent logic in the child by accident. The return value must be checked immediately.

Another mistake is forgetting that file descriptors survive exec unless marked close-on-exec. A program that opens a secret file, forks, and execs a helper has leaked that file to the helper even if the helper never opens it by name. The fix is to set the close-on-exec flag on sensitive descriptors or to close them explicitly before exec.

A third mistake is assuming that exec creates a new process. It does not. The identifier stays the same, and the parent relationship stays the same. Only the program image changes. This matters for logs: an exec event refers to a process that already existed.

A fourth mistake is trusting the `PATH` variable in a privileged program. The `execvp` family searches directories listed in `PATH`. If an attacker controls that variable, the program may load a different executable. Privileged code should call `execve` with an absolute path and a sanitised environment.

> [!important]+
>
> Treat the window between fork and exec as a security boundary. Every descriptor, variable, and privilege that survives into the new program is part of that boundary.

## Additional Lab Exercise

In an isolated Linux virtual machine, write a small program that forks a child, closes all descriptors above two, changes to a safe working directory, sets a restrictive resource limit, and then execs a harmless command. Verify with `strace -f` that the expected calls occur in order. Then modify the program to omit the descriptor cleanup and observe that the child still holds the inherited descriptor. This exercise makes the setup window concrete without touching real systems.

## Review Checklist

When reviewing code that uses fork and exec, ask these questions.

- Is the return value of fork checked before any other work?
- Does the child close descriptors that the new program does not need?
- Does the child sanitise environment variables before exec?
- Is an absolute path passed to exec rather than a name that depends on PATH?
- Are privileges dropped before untrusted data is processed?
- Are resource limits set where they are needed?
- Is the parent collecting the child's exit status?

A no answer to any question marks a place where the setup window is being wasted or misused.

## Summary

Fork duplicates a process; exec replaces its image. Between the two, a program can close descriptors, drop privileges, change identity, and apply limits. Copy-on-write makes fork fast but briefly shares memory. The kernel checks file permissions, set-user-identification bits, and security-module policy at exec. Audit rules, `strace`, and Sysmon reveal these events. The fork and exec split is a security tool when used carefully and a control point that attackers target when input is untrusted.

## References

- [fork(2) — Linux manual page](https://man7.org/linux/man-pages/man2/fork.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [execve(2) — Linux manual page](https://man7.org/linux/man-pages/man2/execve.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [clone(2) — Linux manual page](https://man7.org/linux/man-pages/man2/clone.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [credentials(7) — Linux manual page](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [Linux kernel documentation: copy-on-write and memory management](https://www.kernel.org/doc/html/latest/) — Linux Kernel Organization. Accessed 2026-11-25.
- [auditctl(8) — Linux manual page](https://man7.org/linux/man-pages/man8/auditctl.8.html) — Linux man-pages project. Accessed 2026-11-25.
- [strace(1) — Linux manual page](https://man7.org/linux/man-pages/man1/strace.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [MITRE ATT&CK: T1059 Command and Scripting Interpreter](https://attack.mitre.org/techniques/T1059/) — MITRE. Accessed 2026-11-25.
