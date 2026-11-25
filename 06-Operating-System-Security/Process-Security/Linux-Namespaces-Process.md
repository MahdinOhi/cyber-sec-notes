---
title: Linux Namespaces for Process Isolation
aliases:
  - Linux Namespaces Process
tags:
  - operating-system-security
  - process-security
  - isolation
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Namespaces for Process Isolation

> [!info]+ Key idea
>
> A namespace is a kernel feature that gives a set of processes a private view of a system resource. Namespaces are the foundation of containers: a process can believe it is the only one on a machine while sharing the host kernel.

## Introduction

Process isolation, covered in [[Process-Isolation]], relies on virtual memory and credentials. Those mechanisms protect memory and files but do not hide the wider system. A process can still see every other process, every mount point, and every network interface. Namespaces change that. They partition kernel resources so different sets of processes see different views.

The Linux kernel implements several namespace types. Each type isolates one category of resource. A process belongs to one namespace of each type. Processes in the same namespace share that view; processes in different namespaces do not. A container runtime combines several namespace types to create a convincing illusion of a separate machine.

This note explains the namespace types, how they are created and entered, what isolation each provides, and where the boundaries are weak. Commands use safe lab examples. Related notes cover [[Cgroups-Process]] and [[Seccomp-Process]].

## Namespace Types

Linux currently supports these namespace types.

- PID namespace isolates the process identifier space. Processes inside see identifiers starting at one, and a process can be the first process in its namespace.
- Mount namespace isolates the filesystem mount table. Processes inside see a different set of mounted filesystems and can mount and unmount without affecting others.
- Network namespace isolates network interfaces, addresses, routing tables, and firewall rules. A process inside sees only its own interfaces.
- IPC namespace isolates System V IPC objects and POSIX message queues. Processes inside cannot see queues in other namespaces.
- UTS namespace isolates the hostname and domain name returned by system calls.
- User namespace isolates user and group identifiers. A process can be root inside its namespace while being an ordinary user on the host.
- Cgroup namespace isolates the view of the cgroup hierarchy. It hides the host paths above the process's own cgroup.
- Time namespace allows a process to see a different clock offset, used mainly for checkpoint and restore.

Each type solves a specific problem. A container needs a PID namespace so it cannot see host processes, a mount namespace so it sees its own root filesystem, a network namespace so it has its own interfaces, and a user namespace so it can have a root user without host root.

## Creating and Entering Namespaces

The kernel provides three main system calls.

`clone` creates a new process and can place it in new namespaces. Flags such as `CLONE_NEWPID`, `CLONE_NEWNET`, and `CLONE_NEWUSER` request new namespaces. Container runtimes use `clone` for the initial container process. See [[Fork-and-Exec-OS]].

`unshare` moves the calling process into new namespaces without creating a child. It is often used by shell tools and setup scripts.

`setns` attaches the calling process to an existing namespace through a file descriptor. This is how a tool enters a namespace created by another process. The file descriptors live in `/proc/<pid>/ns/`.

```bash
unshare --pid --fork --mount-proc /bin/bash
ps -eo pid,ppid,comm | head -20
exit
```

`unshare --pid` creates a new PID namespace, `--fork` is required because a process cannot change its own PID namespace, and `--mount-proc` remounts `/proc` so tools inside show the new view. The expected output of `ps` is a small process list starting at identifier one. Exiting returns to the original namespace. Run this in a lab virtual machine; some distributions require privilege for these operations.

To inspect the namespaces of the current shell:

```bash
ls -l /proc/self/ns
```

The expected output is a list of symbolic links such as `pid`, `net`, and `mnt`, each with a number in brackets. The number identifies the namespace instance. Two processes with the same number share that namespace.

## User Namespaces and Root Mapping

User namespaces are the most subtle type. A process inside a user namespace can have user identifier zero, which gives it full privilege within that namespace. On the host, the same process may be user identifier 100000. The kernel maps identifiers between levels.

This enables rootless containers. A user can create a container in which they are root, without becoming root on the host. The mapping is defined through files such as `/proc/<pid>/uid_map`. A typical lab mapping assigns one inside identifier to a high outside identifier so there is no overlap with real users.

The security trade-off is real. User namespaces give unprivileged users a form of privilege inside a boundary. If a kernel bug allows escape from that boundary, the attacker gains power they would not otherwise have. Some distributions restrict user namespaces for this reason, allowing them only to privileged processes or to specific applications.

```bash
cat /proc/self/uid_map
cat /proc/self/gid_map
```

The expected output is one or more lines with three fields: first identifier inside, first identifier outside, and the length of the range. A single line with zeros means no mapping and no user namespace. Reading needs no privilege.

## The Namespace Diagram

```mermaid
flowchart TD
    A["Host kernel"] --> B["PID namespace A"]
    A --> C["PID namespace B"]
    B --> D["Container one processes"]
    C --> E["Container two processes"]
    A --> F["Network namespace A"]
    A --> G["Network namespace B"]
    F --> D
    G --> E
    D --> H["Shared kernel resources"]
    E --> H
```

The diagram shows two containers with separate PID and network namespaces but a shared kernel. Each container sees its own process identifiers and interfaces. The kernel still manages all real resources. This is why a kernel vulnerability can affect every container: the isolation is provided by kernel code, not by a separate kernel per container.

## Security Analysis

Namespaces provide strong isolation for names and views, but they do not provide everything.

Not a security boundary by themselves. A container confined only by namespaces and cgroups still shares the host kernel. A kernel exploit can escape. Defence in depth adds seccomp filters, capability dropping, read-only root filesystems, and mandatory access control.

Inconsistent adoption. Some resources are not fully namespaced. Kernel keyrings, certain device nodes, and some sysctl settings can leak across boundaries. Hardening guides maintain lists of these gaps.

Privileged containers. Running a container with the privileged flag disables most isolation. It should be avoided outside controlled lab work. A privileged container is close to running a process directly on the host.

Namespace sharing. Containers that share a namespace intentionally, such as sharing the host network, give up the corresponding isolation. Kubernetes pods often share network namespaces between containers, which means those containers can see each other's network traffic.

> [!warning]+
>
> Do not run privileged containers or mount the host filesystem into a container on a system you care about. Use a disposable virtual machine for experiments.

## Practical Lab Exercise

In an isolated Linux virtual machine, perform these steps.

1. Create a new PID and mount namespace with `unshare --pid --fork --mount-proc /bin/bash`.
2. Confirm with `ps` that only a few processes are visible.
3. Create a network namespace with `ip netns add labns` and list interfaces inside it with `ip netns exec labns ip link`.
4. Remove the namespace with `ip netns delete labns`.

`ip netns` manages network namespaces. The `add` operation creates one; `exec` runs a command inside it; `delete` removes it. The expected output of `ip link` is a loopback interface and no others. These commands require root or the `CAP_NET_ADMIN` capability. Clean up all namespaces afterwards.

## Common Mistakes and Misconceptions

A namespace is not a virtual machine. There is no separate kernel and no separate hardware emulation. The kernel partitions its own resources. This makes namespaces fast but means kernel flaws affect all partitions.

A process inside a PID namespace does not have a different PID on the host. It has a different number in each namespace. Security tools on the host and inside a container may report different numbers for the same process. Record which view you are using.

Changing a namespace does not change credentials automatically. A user namespace must be paired with identifier maps. Without them, processes inside may have no valid identity.

## Advanced Perspective

Namespaces are implemented with a generic namespace structure in the kernel. Each namespace type provides operations for creation, destruction, and file descriptor export. The `/proc/<pid>/ns` directory exposes these as symbolic links, which allows tools to hold a namespace alive by opening the link.

Checkpoint and restore tools use namespaces to freeze and resume containers. The CRIU project relies on the fact that a namespace is a self-contained set of kernel state. Time namespaces were added to support restoring applications that depend on clocks.

Research into container escape focuses on the boundary between namespace code and the rest of the kernel. Bugs in setns, capability handling, and filesystem mounting have produced escapes. Defenders respond with seccomp filters that block dangerous system calls and with mandatory access control profiles that confine the container runtime.

## Historical Background

Namespaces grew out of the need to isolate processes without running a separate kernel. Early attempts such as Linux-VServer and OpenVZ patched the kernel to provide containers, but patches were hard to maintain. The namespace framework merged into the mainline kernel gradually: mount namespaces appeared first, followed by PID, IPC, network, UTS, and user namespaces. Cgroup and time namespaces came much later.

The design philosophy was to isolate one resource at a time. Each namespace type has a narrow contract, and programs combine them as needed. This composability is why containers can be lightweight. Docker and later runtimes assembled namespaces, cgroups, seccomp, and capabilities into a convenient package rather than inventing a new isolation mechanism.

User namespaces were the most controversial addition. They let unprivileged users become root inside a boundary, which created new attack surface in the kernel. Distributions debated whether to enable them. The spread of rootless containers settled the question in favour of enabling them with restrictions, because the operational benefits were large.

## Common Mistakes and Misconceptions

A namespace is not a virtual machine. There is no separate kernel, no separate hardware, and no separate set of drivers. Every container shares the host kernel. A kernel bug can therefore affect all containers at once.

A process belongs to one namespace of each type. It cannot be in two PID namespaces at once. Threads share namespace membership. This is why entering a namespace with `setns` affects the whole thread group unless flags are used.

A PID in one namespace is not the same number on the host. Tools disagree when they observe from different namespaces. Always state which view a number belongs to before acting on it.

New namespaces do not automatically include a new filesystem. Creating a mount namespace copies the mount table, but the process still sees the same files until mounts are changed. Container runtimes pivot the root filesystem as a separate step.

> [!important]+
>
> Namespaces isolate names and views. They do not limit resources or reduce privileges by themselves.

## Additional Lab Exercises

In an isolated Linux virtual machine, complete these exercises. First, create a UTS namespace with `unshare --uts /bin/bash`, change the hostname with `hostname labhost`, and confirm from a second terminal that the host name did not change. This demonstrates that a namespace can provide a private system identifier.

Second, create a mount namespace and mount a temporary filesystem on a directory. Confirm that a process outside the namespace does not see the mount. Unmount and exit.

Third, inspect `/proc/self/ns` before and after each exercise and record which numbers change. This reinforces the idea that each namespace type is independent. Clean up all mounts and namespaces afterwards.

## Defensive Checklist

- Run containers with separate PID, mount, network, and user namespaces.
- Avoid the privileged flag and avoid mounting host paths into containers.
- Keep cgroup namespaces enabled so upper hierarchy paths stay hidden.
- Apply seccomp filters and drop capabilities in addition to namespaces.
- Monitor setns and unshare usage on hosts that do not expect containers.
- Document identifier mappings when correlating host and container events.

## Comparison with Windows Isolation

Windows does not use Linux namespaces, but it provides related ideas. Job objects group processes and limit resources. Integrity levels and restricted tokens narrow what a process may access. AppContainers give applications a private view of certain resources. Hypervisor isolation goes further by running sensitive components in a separate virtual trust level.

The key difference is that Linux namespaces are composable and generic. A program chooses which namespace types to create and combines them freely. Windows mechanisms are more specialised: a job object does one job, a token does another, and an AppContainer does a third. Both approaches can produce strong isolation when configured correctly.

Container platforms on Windows use a hybrid model. A Windows container runs with a job object, an AppContainer or restricted token, and a separate filesystem view provided by the container runtime. It does not use Linux namespaces because the kernel is different. Understanding both models helps you read documentation from either ecosystem without assuming that the terms map one to one.

## Troubleshooting Namespace Problems

When a container cannot see a network interface, check whether it has a private network namespace and whether a virtual Ethernet pair was created. A network namespace with only a loopback interface is expected when nothing has connected it to the outside.

When a process inside a container sees host processes, the PID namespace was not created or the process joined the host namespace. Check `/proc/self/ns/pid` and compare it with the host value.

When a container appears to have root privileges, check the user namespace mapping and the capability set. Root inside a user namespace is not root on the host. This distinction matters when assessing the severity of a container compromise.

## Summary

Namespaces give processes private views of kernel resources. The main types are PID, mount, network, IPC, UTS, user, cgroup, and time. They are created with `clone`, `unshare`, and `setns`, and inspected through `/proc/<pid>/ns`. User namespaces map identifiers so a process can be root inside a container while unprivileged on the host. Namespaces are fast but share one kernel, so they must be combined with seccomp, capability dropping, and policy. Use `unshare` and `ip netns` only in isolated labs.

## References

- [namespaces(7) — Linux manual page](https://man7.org/linux/man-pages/man7/namespaces.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [pid_namespaces(7) — Linux manual page](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [user_namespaces(7) — Linux manual page](https://man7.org/linux/man-pages/man7/user_namespaces.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [unshare(1) — Linux manual page](https://man7.org/linux/man-pages/man1/unshare.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [setns(2) — Linux manual page](https://man7.org/linux/man-pages/man2/setns.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [Linux kernel documentation: namespaces](https://www.kernel.org/doc/html/latest/admin-guide/namespaces/index.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Container hardening — Docker documentation](https://docs.docker.com/engine/security/) — Docker. Accessed 2026-11-25.
- [MITRE ATT&CK: T1611 Escape to Host](https://attack.mitre.org/techniques/T1611/) — MITRE. Accessed 2026-11-25.
