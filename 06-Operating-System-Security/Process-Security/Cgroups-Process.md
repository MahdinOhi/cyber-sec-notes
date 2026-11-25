---
title: Control Groups in Linux Process Isolation
aliases:
  - Cgroups Process
  - Linux cgroups
tags:
  - operating-system-security
  - process-security
  - isolation
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Control Groups in Linux Process Isolation

> [!info]+ Key idea
>
> A control group, abbreviated cgroup, limits and accounts for the resources a set of processes may use. Cgroups protect availability rather than confidentiality, and they are a core part of container isolation alongside namespaces.

## Introduction

A namespace hides resources from a process; a cgroup limits how much of a resource the process can consume. The two mechanisms solve different problems. Without cgroups, a single process could consume all CPU time or memory and starve everything else on the host. This is a denial-of-service risk even when no data is stolen.

Cgroups also provide accounting. System administrators can see how much CPU, memory, and input and output each group used. Container runtimes use this data for billing and for enforcing limits. Systemd uses cgroups to track services, which is why a service's processes appear in a cgroup named after the unit.

This note explains cgroup versions, the controllers available, how limits are set, how to inspect them, and the security implications. Related notes cover [[Linux-Namespaces-Process]] and [[Seccomp-Process]].

## Cgroup Versions

Linux has two cgroup versions, numbered v1 and v2.

Cgroup v1 uses one hierarchy per controller. A controller is a kernel component that manages one resource type, such as memory or CPU. Because each controller has its own tree, a process can belong to different groups for different resources. This is flexible but complex, and it allows inconsistent arrangements.

Cgroup v2 uses a single unified hierarchy. All controllers attach to one tree, and a process belongs to one cgroup that controls all enabled resources. This simplifies management and makes nested containers easier to reason about. Most modern distributions use cgroup v2 by default. Some systems still use v1 or a hybrid of both.

```bash
stat -fc %T /sys/fs/cgroup
```

`stat -fc %T` reports the filesystem type of the cgroup mount. The expected output is `cgroup2fs` on a v2 system or `tmpfs` on a v1 or hybrid system. Reading needs no privilege.

## Controllers

Common controllers include:

- CPU limits the share of processor time. The `cpu.max` file in v2 sets a quota and period.
- CPUSET pins processes to a set of CPU cores and memory nodes. Useful for real-time workloads and isolation.
- MEMORY limits memory usage and optionally swap. When a cgroup exceeds its limit, the kernel invokes the out-of-memory killer for a process inside it.
- IO limits input and output bandwidth or weight on block devices.
- PID limits the number of processes and threads in the group. This stops fork bombs, described in [[Process-Creation-OS]].
- RDMA limits remote direct memory access resources.
- MISC handles miscellaneous resources such as certain device drivers.
- DEVICE in v1 controls access to devices; in v2 this is handled by eBPF programs attached to the cgroup.

Each controller exposes files inside a cgroup directory. Writing a value applies the limit; reading shows the current setting. Only privileged processes can usually change limits.

## The Cgroup Tree

Cgroups form a hierarchy. A child cgroup cannot use more than its parent allows. This property is called resource delegation and is what makes nested containers safe: a container runtime can hand a subtree to a container, which can then create subgroups within its allocation.

```mermaid
flowchart TD
    A["Root cgroup"] --> B["system.slice"]
    A --> C["user.slice"]
    A --> D["container.slice"]
    B --> E["ssh service cgroup"]
    B --> F["audit service cgroup"]
    C --> G["user session cgroup"]
    D --> H["container one cgroup"]
    D --> I["container two cgroup"]
    H --> J["worker subgroup"]
```

The diagram shows a typical v2 tree. Systemd places services under `system.slice`, user sessions under `user.slice`, and a container runtime may create its own slice. Each leaf holds processes. Limits set higher in the tree apply to all descendants, which prevents a container from exceeding its allocation by creating subgroups.

## Inspecting Cgroups

Find the cgroup of the current process:

```bash
cat /proc/self/cgroup
```

In cgroup v2 the expected output is a single line with a hierarchy number of zero, a list of controllers, and a path. In v1 there are several lines, one per controller. This file is the starting point for tracing resource ownership.

View limits and usage:

```bash
cat /sys/fs/cgroup/memory.max
cat /sys/fs/cgroup/memory.current
cat /sys/fs/cgroup/cpu.max
```

`memory.max` shows the memory limit, with `max` meaning unlimited. `memory.current` shows current usage in bytes. `cpu.max` shows a quota and period such as `100000 100000`, meaning one full core of quota per period. These paths refer to the root cgroup; to inspect a specific group, append its path. Reading needs no privilege; writing requires ownership of the cgroup or root.

List processes in a cgroup:

```bash
cat /sys/fs/cgroup/system.slice/ssh.service/cgroup.procs
```

The expected output is a list of process identifiers. The exact path depends on the distribution and the services running. This is how systemd ties processes to units.

## Setting a Limit in a Lab

In an isolated Linux virtual machine with cgroup v2, create a small group and set a memory limit.

```bash
sudo mkdir /sys/fs/cgroup/labgroup
echo $$ | sudo tee /sys/fs/cgroup/labgroup/cgroup.procs
echo 100M | sudo tee /sys/fs/cgroup/labgroup/memory.max
cat /sys/fs/cgroup/labgroup/memory.current
```

`mkdir` creates a cgroup directory. Writing a process identifier to `cgroup.procs` moves that process into the group. Writing `100M` sets a memory limit. Reading `memory.current` shows usage. The shell may be killed if it exceeds the limit, so use a disposable session and a generous value. Clean up with `sudo rmdir /sys/fs/cgroup/labgroup` after moving the process out.

> [!warning]+
>
> Never experiment with cgroup limits on a production host. A too-small memory limit can invoke the out-of-memory killer and terminate important processes.

## Security Analysis

Cgroups protect availability, not confidentiality. A process in a limited cgroup can still read any data its credentials allow. This is why cgroups must be paired with namespaces and seccomp in container designs.

Denial-of-service containment. A PID limit stops a fork bomb from filling the host process table. A memory limit stops a leaking process from consuming all RAM. These are practical, high-value controls.

The out-of-memory killer. When a cgroup exceeds its memory limit, the kernel selects a process inside it to kill. An attacker who can influence which process is chosen may cause a targeted denial. Understanding this behaviour helps explain unexpected process terminations.

Device access. In cgroup v1 the devices controller provided a simple allow and deny list. In v2 device control moved to eBPF programs attached to the cgroup. This is more powerful but also more complex to audit. A misconfigured eBPF program can grant unintended device access.

Cgroup escape. If a process can write to a parent cgroup's control files, it can change limits applied to it. Container runtimes must delegate carefully and must not give a container write access to paths above its subtree. Cgroup namespaces help by hiding the upper paths.

> [!important]+
>
> Cgroup limits are enforced by the kernel at the resource layer. They hold even if the application tries to ignore them, provided the hierarchy is configured correctly.

## Common Mistakes and Misconceptions

A cgroup is not a namespace. It does not hide processes; it limits resources. Confusing the two leads to incorrect assumptions about what a container protects.

A limit on a parent applies to children. Setting a generous limit on a child does not override a smaller parent limit. This is a common source of confusion when a container still hits a limit it appears not to have.

Cgroup v1 and v2 have different file names. Instructions written for one version often fail on the other. Check the mounted version before following a procedure.

## Advanced Perspective

Systemd is built around cgroups. Each unit gets a cgroup, and systemd uses the unified hierarchy to apply properties such as `MemoryMax` and `CPUQuota`. This means service-level resource control is really cgroup control presented through a friendlier interface. Understanding cgroups explains why a service can be limited without modifying its code.

Kubernetes maps container requests and limits to cgroup settings. A container's memory limit becomes a cgroup memory limit, and its CPU limit becomes a quota. Engineers who understand cgroups can predict what happens when a container exceeds a limit, which is essential for debugging production incidents.

Research and hardening guidance recommend combining cgroup limits with PID limits to contain fork bombs, with read-only root filesystems to limit writes, and with seccomp to reduce the system call surface. No single mechanism is sufficient; the value comes from stacking them.

## Historical Background

Cgroups began as a Google project called process containers, proposed in 2006. The goal was to control resource use in large server farms where many jobs shared a machine. The name changed to control groups to avoid confusion with the word container in other contexts, and the feature merged into the Linux kernel in 2008.

The original implementation used one hierarchy per controller. That design reflected how engineers thought about resources at the time: memory limits and CPU limits seemed independent. Experience showed the problems. A process could be in different groups for different controllers, which made delegation confusing and made it hard to reason about nested containers.

Cgroup v2 was developed over several years and stabilised around Linux 4.5. It introduced a single unified hierarchy, a thread mode for fine-grained control, and a clearer delegation model. Modern distributions adopted it gradually because changing the cgroup layout affects systemd and container runtimes. Understanding which version is active is the first step in any resource-limit investigation.

The security role of cgroups also grew. Early users cared mostly about fairness. Later, container platforms relied on cgroups to stop one tenant from starving others. Hardening guides now recommend PID limits as a direct defence against fork bombs, and memory limits as a defence against exhaustion attacks.

## Common Mistakes and Misconceptions

One mistake is thinking that a cgroup hides processes. It does not. Namespaces handle that. A process limited by a cgroup can still see other processes if it shares a PID namespace.

A second mistake is assuming that a memory limit prevents all memory problems. The limit applies to anonymous memory and page cache charged to the cgroup. Some kernel memory may be charged elsewhere. An application can still fail because of fragmentation even when usage is below the limit.

A third mistake is setting a CPU limit when the goal is pinning. CPU limits throttle a process after it uses its quota. CPUSET restricts which cores a process may run on. They solve different problems, and using the wrong one produces confusing performance results.

A fourth mistake is writing to cgroup files on a production host to fix a temporary problem. Changes made by hand are often lost on reboot and may conflict with systemd. Use the service manager's properties instead where possible.

> [!note]+
>
> Resource limits express a policy. They do not detect an attacker. Collect cgroup events and out-of-memory records to learn when limits are hit.

## Additional Lab Exercises

In an isolated virtual machine, practise three exercises. First, create a cgroup with a small PID limit and run a script that tries to create many children. Confirm that creation fails with a resource error and that the host remains responsive. Remove the group afterwards.

Second, create a cgroup with a memory limit and allocate memory in a small program until it is killed. Read the kernel log to see the out-of-memory report. Confirm that the kill was limited to the cgroup. Restore normal settings.

Third, compare cgroup v1 and v2 layouts if your distribution offers both. Note how many hierarchies exist in each case and how the file names differ. This comparison prevents confusion when reading documentation written for the other version.

## Defensive Checklist

- Apply a PID limit to services that can spawn children.
- Set memory limits on any workload that handles untrusted input.
- Review CPU limits against expected workload rather than copying values.
- Keep cgroup namespaces enabled for containers so upper paths are hidden.
- Monitor out-of-memory events and correlate them with process creation.
- Ensure that container runtimes cannot write to parent cgroup directories.

## Comparison with Windows Resource Controls

Windows does not use cgroups, but it offers similar controls through different mechanisms. Job objects group processes and apply limits on CPU, memory, and process count. This is the closest equivalent to a cgroup for process groups. Rate-based scheduling in a Windows job resembles the weight-based controls in cgroup v2.

The scopes differ. A cgroup is part of a single hierarchy that covers all processes on the system, including services and user sessions. A job object is created explicitly and assigned to selected processes. Many Windows processes are not in a job unless someone put them there. On Linux, every process is always in a cgroup, which makes accounting complete by default.

Delegation also differs. Cgroup v2 is designed so a parent can hand a subtree to a container runtime, which can then create child groups within its allocation. Windows nesting provides a similar capability but with a different set of flags and rules. Both systems enforce limits cumulatively down the hierarchy.

For a student comparing platforms, the useful conclusion is that the need is universal: any system that runs multiple workloads must control resource consumption. The mechanisms differ because the operating systems evolved from different designs. Linux built resource control into the process model; Windows added it as a separate object that can be applied to a group.

## Troubleshooting Resource Limits

When a process is killed unexpectedly, check the kernel log for an out-of-memory report that names its cgroup. If the report shows the process's group, the cause is a memory limit. If no report appears, look for an external supervisor or a job object on Windows.

When a container hits a CPU limit despite low usage, examine the quota and period values. A quota expressed over a long period allows short bursts but throttles sustained work. This behaviour is often mistaken for a bug in the application.

When a process cannot create children, check the PID limit first. The error is usually a resource exhaustion message rather than a permission error. This distinction helps separate resource policy from access control.

## Summary

Cgroups limit and account for resources used by a set of processes. Version 2 uses a unified hierarchy; version 1 uses one tree per controller. Controllers cover CPU, memory, input and output, process count, and devices. Limits are inherited down the tree, which supports safe delegation to containers. Inspect cgroups through `/proc/self/cgroup` and `/sys/fs/cgroup`. Cgroups protect availability, not confidentiality, so they must be combined with namespaces and seccomp. Experiment only in an isolated virtual machine.

## References

- [cgroups(7) — Linux manual page](https://man7.org/linux/man-pages/man7/cgroups.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [Control Group v2 — Linux kernel documentation](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Control Groups v1 — Linux kernel documentation](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v1/index.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [systemd.resource-control — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html) — freedesktop.org. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [Kubernetes resource management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) — Kubernetes. Accessed 2026-11-25.
- [Docker security — Docker documentation](https://docs.docker.com/engine/security/) — Docker. Accessed 2026-11-25.
- [MITRE ATT&CK: T1499 Endpoint Denial of Service](https://attack.mitre.org/techniques/T1499/) — MITRE. Accessed 2026-11-25.
