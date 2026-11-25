---
title: Namespace Isolation Lab
aliases:
  - Linux Namespaces Lab
  - unshare Isolation Exercise
tags:
  - operating-system-security
  - process-security
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Namespace Isolation Lab

> [!info]+ Key idea
>
> Linux namespaces let one kernel present separate views of system resources to different groups of processes. In this lab you use `unshare` to create user, mount, PID, and network namespaces, then prove the isolation by listing processes and interfaces from inside and outside the new view.

## Title and Objective

This lab is titled "Creating and observing Linux namespaces". Its objective is to show what isolation looks like from the inside. You will enter a new PID namespace and see a different process tree, enter a network namespace and see an empty interface list, and identify namespace identifiers with `lsns` and `/proc/<pid>/ns`.

By the end of this lab you will be able to:

1. Name the main Linux namespace types and the resource each one isolates.
2. Use `unshare` to create an unprivileged user namespace and nested PID and mount namespaces.
3. Explain why a process in a new PID namespace can believe it is PID 1.
4. Create a network namespace and bring up its loopback interface.
5. List namespace identifiers and explain how they reveal shared context.

The theory behind this lab is in [[Linux-Namespaces-OS]], [[Linux-Namespaces-Process]], [[Process-Isolation]], and [[Cgroups-OS]].

## Difficulty

Intermediate to advanced. The commands are short, but the mental model of nested namespaces takes practice.

## Learning Outcomes

After this lab you can build an isolated shell for experimentation, explain the role of user namespaces in allowing unprivileged isolation, distinguish namespace isolation from resource limits, and recognise that containers are built from these primitives plus cgroups and image layers.

## Prerequisites

- An Ubuntu 24.04 LTS VM with snapshot support.
- `util-linux` for `unshare` and `lsns`, and `iproute2` for `ip`.
- A normal unprivileged account with user namespaces enabled.
- Completion of [[Process-Tree-Lab]] is helpful.

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `unshare` | Create new namespace types for a child command | `unshare --help` |
| `lsns` | List namespaces visible on the system | `lsns --version` |
| `ip` | Inspect and configure network namespaces | `ip -V` |
| `/proc/<pid>/ns` | Show namespace identifiers for a process | `ls -l /proc/self/ns` |
| `readlink` | Print a namespace identifier such as `pid:[4026531836]` | `readlink /proc/self/ns/pid` |

Install missing tools with `sudo apt install util-linux iproute2` inside the VM.

## Lab Environment

> [!warning+] Isolation is inside the VM
>
> Take a snapshot named `ns-lab-clean`. Namespace commands create isolated views but do not protect the host from misconfiguration. Do not create bridges, change host interfaces, or mount real host directories. All output is illustrative and was not generated in the writing environment; namespace identifiers will differ on every system.

Work from a normal shell in the VM. Each `unshare` command affects only the child process and its descendants, so closing the child shell returns you to the original view.

## Initial Configuration

Record the baseline namespace identifiers and confirm tools:

```bash
# Purpose: create a workspace and capture the current namespace set.
mkdir -p ~/oslabs/namespace-lab
cd ~/oslabs/namespace-lab
unshare --help | head -n 5
lsns -t pid,net,mnt,user
ls -l /proc/self/ns
readlink /proc/self/ns/pid
```

## Safety Requirements

- Run all commands inside the VM and as an ordinary user.
- Do not mount host directories or delete files from inside a mount namespace.
- Do not create veth pairs or bridges that touch the host network.
- Exit each isolated shell before starting the next exercise.
- Treat all namespace identifiers in sample output as illustrative.

## Step-by-Step Procedure

1. List the baseline namespaces with `lsns` and record the PID namespace identifier.
2. Enter a combined namespace shell with `unshare --user --map-root-user --mount --pid --fork --mount-proc bash`.
3. Inside, run `id` and confirm the shell appears as root while the real user is unchanged on the outside.
4. Inside, run `ps -ef` and confirm that only a small process tree is visible.
5. Inside, run `readlink /proc/self/ns/pid` and compare with the baseline identifier.
6. Exit the shell and confirm the original process list and identifier return.
7. Enter a network namespace with `unshare --user --map-root-user --net --fork bash`.
8. Inside, run `ip link show` and `ip addr show`, then bring up loopback with `ip link set lo up`.
9. Confirm the host interface list is unchanged from outside.
10. Exit and use `lsns` again to confirm the temporary namespaces are gone.

## Commands and Scripts

Baseline and combined namespace shell:

```bash
# Purpose: record the original namespace identifiers.
readlink /proc/self/ns/user
readlink /proc/self/ns/pid
readlink /proc/self/ns/mnt
lsns -t user,pid,mnt

# Purpose: create user, mount, and PID namespaces and a fresh procfs.
unshare --user --map-root-user --mount --pid --fork --mount-proc bash

# Commands to run inside that shell:
#   id
#   ps -ef
#   readlink /proc/self/ns/pid
#   ls -l /proc/self/ns
#   exit
```

Network namespace exercise:

```bash
# Purpose: create an isolated network view.
unshare --user --map-root-user --net --fork bash

# Commands to run inside that shell:
#   ip link show
#   ip addr show
#   ip link set lo up
#   ip addr show lo
#   readlink /proc/self/ns/net
#   exit

# Purpose: confirm the host still sees its original interfaces.
ip link show
lsns -t net
```

If unprivileged user namespaces are disabled, check the setting inside the VM only:

```bash
# Purpose: read the kernel policy for unprivileged user namespaces.
sysctl kernel.unprivileged_userns_clone
```

## Expected Output

Illustrative baseline identifiers:

```text
$ readlink /proc/self/ns/pid
pid:[4026531836]
$ lsns -t pid
        NS TYPE NPROCS   PID USER COMMAND
4026531836 pid     142     1 root /sbin/init
```

Illustrative inside the combined namespace:

```text
$ id
uid=0(root) gid=0(root) groups=0(root)

$ ps -ef
UID        PID  PPID  C STIME TTY          TIME CMD
root         1     0  0 12:10 pts/0    00:00:00 bash
root        12     1  0 12:10 pts/0    00:00:00 ps -ef

$ readlink /proc/self/ns/pid
pid:[4026532981]
```

The shell believes it is root and sees only its own small process tree. The parent process outside still sees the shell as an ordinary user's child. The new PID namespace identifier differs from the baseline.

Illustrative network namespace output:

```text
$ ip link show
1: lo: <LOOPBACK> mtu 65536 qdisc noop state DOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00

$ ip link set lo up
$ ip addr show lo
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
```

The new network namespace contains only a down loopback device. Bringing it up does not affect the host's loopback interface.

## Technical Explanation

A namespace wraps a global resource so that processes inside it see their own instance. Linux implements namespaces in the kernel task structure; each task holds pointers to its namespace objects. System calls that touch the wrapped resource consult the task's namespace, which is why two processes on the same kernel can see different process lists or network devices.

The main types are:

- User namespace: maps user and group identifiers, allowing an unprivileged user to appear as root inside the namespace.
- PID namespace: isolates the process number space, so the first process inside can be PID 1.
- Mount namespace: isolates the set of mounted filesystems.
- Network namespace: isolates interfaces, addresses, routes, and firewall rules.
- IPC namespace: isolates System V IPC and POSIX message queues.
- UTS namespace: isolates hostname and domain name.
- Cgroup namespace: isolates the view of control groups.
- Time namespace: isolates certain clock readings.

`unshare` creates new namespaces for a child command. The `--fork` option is needed for PID namespaces because the process that calls `unshare` cannot change its own PID; a child must enter the new namespace. `--mount-proc` remounts `/proc` so tools such as `ps` show the new PID view. `--map-root-user` sets up a user namespace mapping so the current user appears as UID 0 inside.

```mermaid
flowchart TD
    A["Host process view"] --> B["User namespace maps IDs"]
    B --> C["PID namespace with its own tree"]
    B --> D["Mount namespace with its own mounts"]
    B --> E["Network namespace with its own interfaces"]
    C --> F["Container style isolation"]
    D --> F
    E --> F
    G["Cgroups limit CPU and memory"] --> F
```

Namespaces provide isolation of view, not limits on consumption. A process can still use all available CPU or memory unless control groups constrain it. That is why containers combine namespaces with cgroups. Containers also add image layers, capabilities, seccomp filters, and orchestration policy.

## Security Analysis

Namespaces are a major building block of sandboxing. A process in a new PID namespace cannot see or signal processes outside it. A process in a new network namespace cannot see host interfaces unless you deliberately connect them. A user namespace lets an unprivileged user run with apparent root inside without gaining root on the host.

They are not a complete security boundary in every configuration. Sharing a user namespace with the host, mounting host directories writable, or attaching a new network namespace to host bridges can weaken isolation. Kernel bugs in namespace or capability code have historically allowed escapes, so keeping the kernel patched matters. The lab keeps the isolation simple and avoids cross-namespace connections for that reason.

Defensive analysis of a container host should record namespace identifiers and cgroup paths for running processes. Unexpected sharing of a namespace with the host can be a misconfiguration. Monitoring for new namespaces created by unusual processes can also reveal sandboxing or evasion behaviour, though it produces noise on systems that legitimately use containers.

## Verification

- The baseline PID namespace identifier differs from the identifier inside the new namespace.
- `ps -ef` inside the new PID namespace shows a small tree and PID 1 as bash.
- `id` inside the user namespace shows UID 0 while the outside shell still shows the original user.
- The network namespace shows only loopback at first.
- `ip link set lo up` changes only the inside view.
- `lsns` after exiting both shells no longer lists the temporary namespaces.
- Host interface and process lists are unchanged after the exercises.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `unshare: Operation not permitted` | User namespaces disabled by kernel policy | Check `kernel.unprivileged_userns_clone` inside the VM and enable it only there |
| `ps` inside shows host processes | `--mount-proc` omitted or PID namespace not created | Include `--pid --fork --mount-proc` together |
| `ip: command not found` inside shell | `iproute2` not installed | Install it in the VM before entering the namespace |
| Cannot bring loopback up | Missing user namespace mapping | Add `--user --map-root-user` to the network namespace command |
| `lsns` shows no new namespace | Shell already exited | Keep the shell open while running `lsns` from a second terminal |
| Host network changed unexpectedly | A bridge or veth was created | Restore the `ns-lab-clean` snapshot |

## Cleanup

1. Type `exit` in any remaining namespace shell and confirm you are back at the original prompt.
2. Confirm the original namespace identifiers are restored with `readlink /proc/self/ns/pid`.
3. Remove the workspace: `rm -rf ~/oslabs/namespace-lab`.
4. Shut down the VM and restore the `ns-lab-clean` snapshot.

## Review Questions

1. Which resource does a PID namespace isolate?
2. Why is `--fork` required when creating a PID namespace?
3. How does a user namespace allow an unprivileged user to appear as root?
4. Why do containers need cgroups in addition to namespaces?
5. What is the difference between isolation of view and a resource limit?
6. Give one example of a configuration that weakens namespace isolation.

## References

- [namespaces(7) — Linux man-pages](https://man7.org/linux/man-pages/man7/namespaces.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [unshare(1) — Linux man-pages](https://man7.org/linux/man-pages/man1/unshare.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [lsns(1) — Linux man-pages](https://man7.org/linux/man-pages/man1/lsns.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [user_namespaces(7) — Linux man-pages](https://man7.org/linux/man-pages/man7/user_namespaces.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [pid_namespaces(7) — Linux man-pages](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [network_namespaces(7) — Linux man-pages](https://man7.org/linux/man-pages/man7/network_namespaces.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [NIST SP 800-190: Application Container Security Guide](https://doi.org/10.6028/NIST.SP.800-190) — NIST, 2017. Accessed 2026-11-25.
