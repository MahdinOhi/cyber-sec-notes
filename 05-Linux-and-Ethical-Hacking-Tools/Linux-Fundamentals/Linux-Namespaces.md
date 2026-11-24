---
title: Linux Namespaces
aliases:
  - Linux namespaces
  - unshare and nsenter
tags:
  - linux
  - security
  - isolation
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Namespaces

> [!info]+ Key idea
> Namespaces split a single kernel's global resources into separate views, so processes in one namespace see their own process IDs, filesystems, network interfaces, and users while sharing the same underlying kernel. They are the isolation primitive behind containers: `unshare` creates a new namespace, and `nsenter` steps into one that already exists.

## Fundamentals: one kernel, many views

A normal Linux host has one global set of resources. There is one process tree numbered from PID 1, one network interface list, one mount table, and one set of user identifiers. A namespace wraps a subset of those resources so that processes inside it see a private instance.

The idea was introduced gradually. Mount namespaces arrived in kernel 2.4.19, IPC and PID namespaces in 2.6.19, network namespaces in 2.6.24, user namespaces in 3.8, cgroup namespaces in 4.6, and time namespaces in 5.6. This staged history explains why tools use different flags for different namespace types.

There are eight namespace types:

- Mount namespaces isolate the filesystem mount table. A process in a new mount namespace can mount and unmount filesystems without affecting the host.
- PID namespaces isolate the process ID number space. The first process in a new PID namespace becomes PID 1 and acts as init for that namespace.
- Network namespaces isolate network devices, addresses, routing tables, firewall rules, sockets, and protocol stacks.
- IPC namespaces isolate System V IPC objects and POSIX message queues.
- UTS namespaces isolate the hostname and NIS domain name.
- User namespaces isolate user and group identifier mappings, allowing a process to be root inside a namespace while remaining an ordinary user outside.
- Cgroup namespaces virtualise the cgroup root directory.
- Time namespaces virtualise the system clock and monotonic clock readings.

> [!important]+ Namespaces isolate views, not resource limits
> A namespace does not stop a process from consuming all CPU or memory. That job belongs to [[Control-Groups]]. Namespace isolation and cgroup limits are used together in containers.

## Technical internals: creation, joining, and representation

### The three syscalls

Namespace behaviour is built on three kernel operations:

- `clone` creates a new process and can place it in new namespaces at the same time. Flags such as `CLONE_NEWNET` and `CLONE_NEWPID` request new instances.
- `unshare` moves the calling process into newly created namespaces without necessarily forking. The shell command `unshare` wraps this syscall.
- `setns` joins an existing namespace. The shell command `nsenter` wraps it.

A process may hold a file descriptor for a namespace, which keeps that namespace alive even after all its member processes exit. This is how tools such as `ip netns` maintain named network namespaces using bind mounts under `/var/run/netns`.

### Namespace identifiers

Each namespace instance has an inode number visible through `/proc/1234/ns`. For example:

```bash
ls -l /proc/self/ns
```

Each entry is a symbolic link whose target contains the namespace type and inode number, such as `net:[4026531840]`. Two processes sharing the same inode number are in the same namespace. This is the most reliable way to confirm isolation or detect that a container shares a namespace with the host.

### Nesting and inheritance

Namespaces form a hierarchy. A child PID namespace cannot see processes in its parent, but the parent can see all processes in its children. A process can only be a member of one namespace of each type.

New children inherit their parent's namespaces unless a syscall requests new ones. This is why a shell started inside a container stays inside that container's namespaces.

### User namespaces and ID mapping

User namespaces are the most subtle type. A user namespace contains a mapping from inside UIDs and GIDs to outside UIDs and GIDs. A process can have UID 0 inside the namespace while being UID 1000 on the host.

The mapping is configured through files such as `/proc/1234/uid_map` and `/proc/1234/setgroups`. A simplified mapping looks like this:

```text
0 1000 1
```

This means inside UID 0 maps to outside UID 1000 for one identifier. A range such as `0 100000 65536` maps 65536 inside identifiers starting at 0 to outside identifiers starting at 100000, which is a common container pattern.

User namespaces matter for security because they let unprivileged users create containers, but they also expand attack surface. A bug in a kernel subsystem that trusts namespace-local root can become a host privilege escalation. Some distributions therefore restrict unprivileged user namespace creation.

### Interaction with capabilities

Capabilities are scoped to user namespaces. A process with `CAP_SYS_ADMIN` inside a user namespace can perform administrative operations on resources owned by that namespace, such as mounting a tmpfs in its own mount namespace, but not on host resources. This means `capsh --print` inside a container shows a capability set that looks powerful yet is limited in scope. See [[Linux-Capabilities]] for the set mechanics.

## Security analysis: containment, escape, and misconfiguration

Namespaces reduce the visibility and reach of a compromised process. A network namespace limits which interfaces and sockets the process can see. A mount namespace can hide host files. A PID namespace prevents the process from listing or signalling host processes.

What namespaces do not provide is a complete security boundary on their own. The kernel is shared, so a kernel vulnerability can cross every namespace boundary. A misconfigured bind mount can expose host paths inside the container. Sharing the host PID namespace allows a process to inspect host processes. Running with a privileged mount namespace allows mounting host devices.

Common failure scenarios and their detection follow.

Scenario one: a container runs with `pid: host`. Detection uses `docker inspect --format '{{.HostConfig.PidMode}}' labctr` or checking whether the container's PID 1 shares the host PID namespace inode with host PID 1. Remediation removes the setting.

Scenario two: a container is privileged or holds `CAP_SYS_ADMIN`. Detection uses `docker inspect --format '{{.HostConfig.Privileged}}' labctr` and `capsh --print` inside the container. Remediation removes the flag and drops the capability.

Scenario three: sensitive host paths are bind-mounted into a container. Detection uses `docker inspect --format '{{json .Mounts}}' labctr` and reviewing orchestration manifests for `/`, `/var/run/docker.sock`, or `/proc/sys`. Remediation removes unnecessary mounts. Mounting the Docker socket effectively grants host control.

Scenario four: user namespaces are unrestricted on a host where no workload needs them. Detection uses `sysctl kernel.unprivileged_userns_clone` where available, or a test `unshare --user --map-root-user id`. Remediation sets `kernel.unprivileged_userns_clone=0` on distributions that expose it, accepting that unprivileged container tools will stop working.

Scenario five: a process escapes its mount namespace through a writable bind mount. Detection is an audit watch on mount syscalls and review of mount options. Remediation uses read-only mounts, `nodev`, `nosuid`, and `noexec` where practical.

> [!warning]+ Authorized practice only
> Namespace exercises belong in a disposable virtual machine or an unprivileged lab container on a private network such as `192.168.56.0/24`. Do not attempt namespace escapes against a host you do not own. Do not mount real host directories containing credentials into test containers. Use synthetic data.

### Detection engineering

Audit rules can record namespace manipulation:

```bash
sudo auditctl -a always,exit -F arch=b64 -S unshare,setns -k namespace_change
sudo auditctl -a always,exit -F arch=b64 -S clone -F a1=0x40000000 -k namespace_change
sudo ausearch -k namespace_change -i
```

The `clone` flag value shown is illustrative of a `CLONE_NEWNS` request; exact filter values vary by architecture and kernel, so verify with a controlled `unshare` test before relying on the rule. Alerting on `unshare` or `setns` executed by unexpected binaries is a useful signal on a stable server.

## Practical: creating and inspecting namespaces

Commands assume Ubuntu 24.04 or Kali 2025.x. Where root is required, it is stated.

### Observe the current namespace set

```bash
ls -l /proc/self/ns
readlink /proc/self/ns/net
readlink /proc/1/ns/net
```

If the two `readlink` outputs match, the shell and PID 1 share a network namespace.

### Create a UTS namespace and change the hostname

```bash
sudo unshare --uts
hostname labnode
hostname
exit
```

`unshare --uts` creates a new UTS namespace and starts a shell inside it. Changing the hostname inside affects only that namespace. After `exit`, the host hostname is unchanged. Root is generally required to create a UTS namespace because it is not owned by a user namespace in this form.

### Create a mount namespace with a private /tmp

```bash
sudo unshare --mount
mount -t tmpfs tmpfs /tmp
df -h /tmp
exit
```

The new tmpfs exists only in the new mount namespace. Mount propagation must be considered: if the mount is shared, it can leak back to the parent. Use `unshare --mount --propagation private` to prevent that.

### Create a user namespace as an unprivileged user

```bash
unshare --user --map-root-user
id
whoami
cat /proc/self/uid_map
exit
```

This command works without root on most current Ubuntu systems. Inside the namespace, `id` reports UID 0 and `whoami` reports root, while the host still sees the original unprivileged UID. The `uid_map` file shows the mapping. Some hardened distributions disable this, in which case the command fails with an operation-not-permitted error.

### Create an isolated network namespace

This sequence uses root and creates a small private network with a virtual Ethernet pair:

```bash
sudo unshare --net --mount
ip link set lo up
ip link add veth0 type veth peer name veth1
ip addr add 192.168.56.10/24 dev veth0
ip link set veth0 up
ip link show
```

Purpose: create a network namespace with no interfaces except loopback, then add a virtual pair. `ip link add veth0 type veth peer name veth1` creates two connected virtual interfaces. The peer can be moved into another namespace with `ip link set veth1 netns labctr`. Verify isolation from another terminal with `ip link show`, which does not display `veth0` because it lives in the other namespace.

Clean up by exiting the shell, which destroys the namespace and its interfaces.

### Join an existing namespace with nsenter

```bash
sudo nsenter --target 1 --uts --mount --net --pid
```

`--target 1` selects PID 1 as the source process. The following flags choose which namespaces to join. This is a powerful administrative operation: it grants the caller the same view as PID 1, so use it only on systems you control.

A common container debugging pattern is:

```bash
PID=$(pgrep -n labdaemon)
sudo nsenter -t "$PID" -n ip addr
```

This runs `ip addr` inside the target's network namespace without entering its filesystem or PID namespace.

### Use systemd-run for transient scoped services

```bash
sudo systemd-run --unit=labns \
  --property=PrivateNetwork=yes \
  --property=PrivateTmp=yes \
  --property=ProtectSystem=full \
  /bin/sleep 300
systemctl status labns
```

`systemd-run` creates a transient service unit with sandbox properties. `PrivateNetwork=yes` gives the service a private network namespace, `PrivateTmp=yes` a private `/tmp`, and `ProtectSystem=full` mounts most of the filesystem read-only. This is often the simplest way to apply namespace isolation without writing a unit file. Verify with `systemctl show labns -p PrivateNetwork -p PrivateTmp`.

Common error: a service that needs network access fails with `PrivateNetwork=yes`. Remove the property or add explicit socket activation.

> [!tip]+ Verify isolation with the namespace inode
> Comparing `readlink /proc/1234/ns/net` between two processes is definitive. Command output such as `hostname` can be misleading if the tool reads a cached value.

## Advanced: container internals and automation

Container runtimes combine namespaces with cgroups, capabilities, seccomp, and a MAC profile. A typical container setup creates a mount namespace with a private root filesystem, a PID namespace with the application as PID 1, a network namespace with a virtual interface, an IPC namespace, and a UTS namespace. User namespaces may or may not be used.

A simple Bash function can report whether a process shares namespaces with PID 1:

```bash
compare_ns() {
  local pid="$1" type
  for type in net mnt pid ipc uts user cgroup; do
    local a b
    a=$(readlink "/proc/1/ns/$type")
    b=$(readlink "/proc/$pid/ns/$type")
    if [ "$a" = "$b" ]; then
      printf '%s shared\n' "$type"
    else
      printf '%s isolated\n' "$type"
    fi
  done
}
compare_ns 1
```

The function reads symbolic link targets and compares them. It performs no changes and is safe to use on production hosts for inventory.

### Performance and limitations

Namespace creation is cheap, which is why containers start quickly. Context switches between namespaces have negligible overhead. The main limitations are shared kernel attack surface, incomplete isolation of some resources such as the kernel keyring and device files, and configuration mistakes that expose host paths.

## Summary

Namespaces provide separate views of mount points, process IDs, network resources, IPC, hostname, users, cgroups, and time by wrapping kernel resources into instances. `clone`, `unshare`, and `setns` create and join them; `/proc/1234/ns` reports membership through inode numbers. User namespaces add UID mapping, which makes unprivileged containers possible but expands kernel attack surface. Combine namespaces with [[Control-Groups]] for resource limits, [[Linux-Capabilities]] for privilege scope, and [[Seccomp]] for syscall filtering. Verify isolation by comparing namespace identifiers, and avoid privileged or host-sharing container configurations.

## Worked example: build two isolated network namespaces

This exercise creates two network namespaces connected by a virtual Ethernet pair on a lab host. It needs root and a disposable VM.

Create named namespaces:

```bash
sudo ip netns add labns1
sudo ip netns add labns2
```

Verify they are distinct:

```bash
ip netns list
sudo ip netns exec labns1 readlink /proc/self/ns/net
sudo ip netns exec labns2 readlink /proc/self/ns/net
```

The two inode numbers differ, confirming isolation.

Create and attach a virtual pair:

```bash
sudo ip link add veth-a type veth peer name veth-b
sudo ip link set veth-a netns labns1
sudo ip link set veth-b netns labns2
sudo ip netns exec labns1 ip addr add 10.0.0.1/24 dev veth-a
sudo ip netns exec labns2 ip addr add 10.0.0.2/24 dev veth-b
sudo ip netns exec labns1 ip link set veth-a up
sudo ip netns exec labns2 ip link set veth-b up
```

Test connectivity:

```bash
sudo ip netns exec labns1 ping -c 2 10.0.0.2
```

Purpose: prove that the two private stacks can communicate through the virtual link while remaining invisible to the host's main namespace. Check the host with `ip link show`, which does not list `veth-a` or `veth-b`.

Clean up:

```bash
sudo ip netns del labns1
sudo ip netns del labns2
```

## Troubleshooting namespace operations

`unshare --user --map-root-user` fails with operation not permitted. The host may have unprivileged user namespaces disabled. Check `sysctl kernel.unprivileged_userns_clone` where available and the distribution policy.

Mounts leak back to the host. Default mount propagation may be shared. Use `unshare --mount --propagation private` and verify with `findmnt -o PROPAGATION /tmp`.

`nsenter` reports an invalid target. Confirm the PID exists and that you have permission to join its namespaces. Joining a namespace owned by another user requires appropriate capabilities.

A container appears to share host namespaces. Compare `/proc/1/ns/net` in the container with the host PID 1. Identical inode numbers confirm sharing, which is a significant finding for privileged containers.

> [!important]+ Namespaces and containers
> A process with `CAP_SYS_ADMIN` in the initial user namespace can create namespaces and mount devices, which may lead to host escape. Combine namespace isolation with [[Seccomp]], reduced [[Linux-Capabilities]], and a MAC profile.

## References

- [Namespaces man page](https://man7.org/linux/man-pages/man7/namespaces.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [unshare man page](https://man7.org/linux/man-pages/man1/unshare.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [nsenter man page](https://man7.org/linux/man-pages/man1/nsenter.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux kernel namespace documentation](https://docs.kernel.org/userspace-api/unshare.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [Docker container security documentation](https://docs.docker.com/engine/security/) — Docker, current. Accessed 2026-11-25.
- [systemd.exec man page](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html) — systemd project, current. Accessed 2026-11-25.
- [User namespaces documentation](https://man7.org/linux/man-pages/man7/user_namespaces.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1611 Escape to Host](https://attack.mitre.org/techniques/T1611/) — MITRE, current. Accessed 2026-11-25.
