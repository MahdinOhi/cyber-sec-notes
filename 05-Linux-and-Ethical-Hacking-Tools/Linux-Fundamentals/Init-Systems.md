---
title: Init Systems
aliases:
  - init system overview
  - process 1
tags:
  - linux
  - boot
  - services
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Init Systems

> [!info]+ Key idea
>
> An init system is the first user-space process started by the kernel. It brings the system to a usable state by mounting filesystems and starting services. systemd is the most common today, but SysV init, OpenRC, runit, and BusyBox init remain in use.

## What an init system does

After the kernel mounts a root filesystem, it executes a single program as process identifier 1. That program is the init system, and everything else in user space descends from it. Its responsibilities include mounting filesystems, configuring the host, starting daemons, providing a login prompt, reaping orphaned processes, and shutting the system down cleanly.

The init system defines how services are described, ordered, and supervised. Different init systems make different design choices, and those choices affect how an administrator configures a machine and how an analyst looks for persistence. See [[Linux-Boot-Process]] and [[systemd]].

## Why process 1 is special

Process 1 has several unique properties. It is the direct or indirect ancestor of all user processes. If a process is orphaned when its parent exits, it is reparented to process 1 or to a designated subreaper, which must reap it. If process 1 exits, the kernel panics, because there is no parent left for the system's processes. Process 1 also ignores certain signals by default, so it cannot be accidentally terminated.

These properties make init a natural place to implement supervision: if a service dies, its supervisor can restart it, and the service's parent relationship is clear.

## A brief history

The original Unix init used a script that ran commands in sequence, with each daemon responsible for putting itself into the background. This evolved into System V init, abbreviated SysV init, which introduced runlevels and init scripts under `/etc/init.d` with symbolic links in `/etc/rc*.d` directories. A tool called `service` or `chkconfig` managed them. Ordering was encoded in script names such as `S20ssh`, and startup was sequential, which was slow.

Upstart, introduced by Ubuntu, replaced scripts with event-based job definitions. It was used for a time before being superseded. systemd, introduced in 2010, built a dependency graph and started services in parallel, dramatically reducing boot time, and added a journal, timers, and socket activation. It is now the default in most major distributions. OpenRC, used by Gentoo and Alpine, keeps a script-based model with dependency handling. runit and s6 are minimal supervisor suites. BusyBox init is common in embedded systems.

## Comparison of init systems

| Init system | Configuration model | Where used | Notable feature |
|---|---|---|---|
| systemd | Declarative unit files and dependency graph | Most major distributions | Parallel startup, journal, timers, socket activation |
| SysV init | Shell scripts and runlevel directories | Older systems and some embedded | Simple and widely understood, but sequential |
| OpenRC | Scripts with dependency metadata | Gentoo, Alpine | Lightweight, retains familiar scripts |
| runit | One supervision directory per service | Some servers and containers | Very small, reliable supervision |
| BusyBox init | Single inittab file | Embedded and minimal systems | Extremely small footprint |
| Upstart | Event-based job files | Historical Ubuntu releases | Event-driven, now largely retired |

## Identifying the init system

```bash
# Show process 1 and its executable
ps -p 1 -o pid,comm,args

# Check for systemd-specific directories
test -d /run/systemd/system && echo 'systemd is running' || echo 'systemd not detected'

# Look for SysV init scripts
ls /etc/init.d 2>/dev/null | head -n 10

# Show the default target on systemd or the default runlevel on SysV
systemctl get-default 2>/dev/null || runlevel 2>/dev/null || true
```

`ps -p 1` reveals which program is process 1. The test for `/run/systemd/system` is a reliable indicator of a running systemd instance. Listing `/etc/init.d` shows legacy scripts, which may coexist even when systemd is in use. The final line tries the systemd command first and falls back to the SysV command.

## Runlevels and targets

SysV init defined seven runlevels. Runlevel 0 halts, runlevel 1 is single-user recovery, runlevels 2 through 5 are multi-user variants, and runlevel 6 reboots. systemd replaced these with targets, which are named groups of units. `rescue.target` corresponds roughly to single-user mode, `multi-user.target` to a headless server, and `graphical.target` to a desktop. Targets are more flexible because they express desired state rather than a numbered level.

Booting into recovery is a common administrative task. On systemd systems, adding `systemd.unit=rescue.target` to the kernel command line or using the bootloader's recovery menu entry achieves this. On SysV systems, passing `single` or `1` does. These parameters are visible in `/proc/cmdline`.

## Service management across systems

```bash
# systemd
systemctl status ssh 2>/dev/null || true

# SysV style
service ssh status 2>/dev/null || true

# OpenRC on Alpine or Gentoo
rc-service sshd status 2>/dev/null || true

# runit on systems that use it
sv status sshd 2>/dev/null || true
```

Only one of these will match the system in use. Trying several is a reasonable way to discover the environment, but each command should be checked before use. These are read-only status queries.

## Security analysis

The init system is a high-value target. Because it starts every service, changing its configuration can create persistence or disable security controls. Attackers add service units, alter existing unit files, create cron or timer entries, or modify init scripts so their code runs at boot. Defenders inventory enabled units and timers, verify file integrity, and look for entries with unusual paths or commands.

Service configuration also sets the privilege context of daemons. A service running as root with a weak unit file is a larger risk than one confined to a dedicated user with restricted capabilities. Reviewing `User`, `CapabilityBoundingSet`, and filesystem hardening directives is core hardening work.

In an authorized lab, record a baseline of process 1, enabled services, and scheduled tasks. After an exercise, compare. Detection consists of noticing a new or changed service; remediation consists of disabling and removing it and identifying how it was added. Never modify init configuration on a system you do not own.

## Practical troubleshooting

Boot failures often occur when a service unit is malformed or a required mount fails. On systemd, `systemctl --failed` and `journalctl -b` identify the failing unit and reason. On SysV systems, boot messages printed to the console or written to logs show which script failed. A rescue boot lets an administrator edit configuration without the failing service starting. Because a bad edit to process 1's configuration can prevent boot, take a snapshot before changes.

## Advanced topics

Container environments complicate init: a container usually runs one application as its main process, so a full init system is unnecessary, but multi-process containers may use a minimal supervisor to reap children. systemd offers user units for per-session services, and socket activation starts services on demand. Modern supervisors integrate with cgroups to track all children of a service, which is more reliable than process groups alone.

## Common misconceptions

A common misconception is that init is part of the kernel; it is user space. Another is that all Linux systems use systemd. A third is that a service enabled at boot is currently running, or vice versa. A fourth is that runlevels and targets are the same mechanism; targets are a different, more flexible model.

## Related notes

See [[Linux-Boot-Process]], [[systemd]], [[GRUB]], [[Processes]], [[Linux-Server-Environments]], and [[Linux-Distributions]].

## The initramfs to init handoff

The final step of the kernel's startup is to execute the init program. On systemd systems the initramfs contains a minimal systemd that performs early setup, then switches to the host system and re-execs systemd as process 1. On SysV systems the initramfs runs a script that mounts root and then executes `/sbin/init`. Understanding that process 1 may start inside the initramfs and then replace itself explains why boot logs can show two startup phases.

```bash
# Show process 1 and its start time
ps -p 1 -o pid,lstart,comm,args

# Confirm the boot identifier
cat /proc/sys/kernel/random/boot_id
```

`lstart` shows when process 1 began, and `boot_id` changes each boot. These are read-only observations useful for distinguishing the current boot from earlier ones.

## Service supervision and restart policies

An init system supervises services so they do not remain dead after a crash. systemd supports restart policies such as `on-failure`, `always`, and `on-abnormal`. runit and s6 supervise one process per directory and restart it automatically. SysV init historically did not supervise; a service that died stayed dead until restarted manually. This difference is a reliability and security feature: supervision reduces the window in which a security agent is absent.

```bash
# Show restart settings for a service
systemctl show ssh -p Restart -p RestartSec 2>/dev/null

# Check whether any units have failed
systemctl --failed 2>/dev/null | head -n 10
```

A service configured with `Restart=always` that repeatedly fails can indicate a persistent problem worth investigating rather than simply restarting.

## Shutdown and reboot paths

Shutdown is the reverse of boot. The init system stops services in an order determined by dependencies, unmounts filesystems, and asks the kernel to halt or reboot through a system call. A clean shutdown matters for data integrity because dirty pages must be written back. An unclean reset can leave filesystems needing recovery and can lose logs.

```bash
# Show the configured default target and shutdown targets
systemctl get-default 2>/dev/null || true
systemctl list-unit-files --type=target --no-pager 2>/dev/null | grep -E 'halt|reboot|poweroff' | head -n 6
```

These commands are read-only. Do not reboot a lab VM from a script unless the exercise requires it and data is saved.

## Security analysis continued

The init system is a persistence and privilege locus. Attackers add units, timers, scripts, or run entries to survive reboot. Defenders inventory enabled units, scripts, and scheduled work, verify file integrity, and review which account each service runs as. A service running as root without hardening directives deserves attention.

Different init systems place configuration in different locations, so identification comes first. Use `ps -p 1` to find process 1, then inspect the relevant directories. A mixed system may have legacy SysV scripts alongside systemd units; both are valid places to look.

## Summary and study path

An init system is process 1 and brings the kernel to a usable state. systemd dominates modern distributions, while SysV init, OpenRC, runit, and BusyBox init remain relevant. Its configuration determines which services run and under what privileges. Continue with [[Linux-Boot-Process]], [[systemd]], [[Processes]], and [[Linux-Server-Environments]].

## Comparing boot time and startup behaviour

One of the practical motivations for replacing SysV init was boot speed. SysV scripts ran sequentially, and each script often waited for its daemon to start. systemd builds a dependency graph and starts independent units in parallel, which reduces boot time. runit and s6 also start services quickly because each is supervised independently. OpenRC retains scripts but adds parallel startup.

```bash
# Measure boot time on a systemd system
systemd-analyze time 2>/dev/null | head -n 6

# Show which units consumed the most time
systemd-analyze blame 2>/dev/null | head -n 10
```

`systemd-analyze time` reports firmware, loader, kernel, and user-space portions where available. `blame` ranks units by initialization time. These are read-only checks useful when a lab VM feels slow to start.

## Runlevel compatibility and aliases

Many systemd systems retain runlevel aliases such as `runlevel1.target` pointing to `rescue.target`, so older documentation still works. SysV scripts may still exist under `/etc/init.d` and can be invoked through compatibility tools. This mixture explains why a system can show both systemd units and init scripts. When investigating a service, check both representations.

```bash
# Show runlevel target aliases
systemctl list-unit-files --type=target --no-pager 2>/dev/null | grep -i runlevel | head -n 10

# List legacy init scripts if present
ls /etc/init.d 2>/dev/null | head -n 10
```

Aliases and legacy scripts are normal on many systems. Knowing they exist prevents an analyst from missing a service configured the old way.

## Process 1 and signal semantics

Process 1 has special signal behaviour: signals for which it has no handler are ignored. This prevents an accidental signal from terminating the system's ancestor. For an init system, supervision and shutdown must therefore be driven through its own interfaces rather than generic signals. This is why `systemctl` and service commands exist instead of simply killing process 1.

```bash
# Show process 1 and its ignored signals
ps -p 1 -o pid,comm,args
grep -E '^(SigIgn|SigCgt)' /proc/1/status 2>/dev/null
```

The signal masks show what process 1 ignores and handles. Understanding this explains why conventional termination attempts do not work on the init process.

## Containers and minimal init

A container runs one main process by default, so a full init system is unnecessary. However, a container that spawns multiple children needs a reaper; otherwise orphaned children accumulate. Minimal init programs such as tini or dumb-init run as process 1 inside the container, forward signals, and reap children. This is a practical reason to understand init behaviour even in container environments.

```bash
# Show process 1 inside the current environment
ps -p 1 -o pid,ppid,comm,args

# Show cgroup membership
cat /proc/self/cgroup
```

If process 1 is a shell, a custom binary, or a minimal init rather than systemd, you are likely inside a container. This changes where logs and services are found.

## Summary continued

Init systems bring a booted kernel to a usable state and supervise services. systemd is dominant, but legacy and minimal alternatives remain relevant, especially in containers. Its configuration, aliases, and signal semantics matter for administration and security. Continue with [[Linux-Boot-Process]], [[systemd]], [[Processes]], and [[Linux-Server-Environments]].

## Verification checklist

Identify process 1 first, then inspect the configuration locations that match it. Check enabled services and scheduled work, and look at signal masks to understand why process 1 behaves specially.

```bash
ps -p 1 -o pid,comm,args
systemctl get-default 2>/dev/null || runlevel 2>/dev/null || true
ls /etc/init.d 2>/dev/null | head -n 8
grep -E '^(SigIgn|SigCgt)' /proc/1/status 2>/dev/null
systemctl --failed 2>/dev/null | head -n 8
```

A common mistake is assuming all distributions use systemd. Another is assuming that an enabled service is currently running. A third is trying to terminate process 1 with an ordinary signal, which is ignored by design.

## Study path

See [[Linux-Boot-Process]], [[systemd]], [[Processes]], and [[Linux-Server-Environments]] for the surrounding topics.

## Summary and further context

An init system is the first user-space process and the ancestor of everything that follows. Its job is to turn a booted kernel into a usable machine by mounting filesystems, starting services, and providing a login environment. The choice of init system determines how services are described, ordered, supervised, and stopped, which is why it matters for both administration and security.

The dominant model today is systemd, with declarative units, a dependency graph, parallel startup, socket activation, timers, and a central journal. Older systems used SysV scripts and runlevels, and lighter alternatives such as OpenRC, runit, and BusyBox init remain in embedded systems and containers. A host may show traces of more than one model, so identifying process 1 is always the first step.

From a security standpoint, init configuration is a place where persistence lives. Units, timers, and legacy scripts can all start code at boot, and the account a service runs as determines its privilege. Inventory enabled units and scheduled work, verify file integrity, and review privilege settings. In containers, a minimal init may exist only to reap children and forward signals; recognising that case prevents confusion when process 1 is not systemd.

## References

- [systemd documentation](https://www.freedesktop.org/software/systemd/man/) — systemd project, current. Accessed 2026-11-25.
- [Linux init process documentation](https://docs.kernel.org/admin-guide/init.html) — Linux kernel community, current. Accessed 2026-11-25.
- [OpenRC documentation](https://wiki.gentoo.org/wiki/OpenRC) — Gentoo community, current. Accessed 2026-11-25.
- [runit documentation](http://smarden.org/runit/) — Gerrit Pape, current. Accessed 2026-11-25.
- [BusyBox documentation](https://busybox.net/downloads/BusyBox.html) — BusyBox project, current. Accessed 2026-11-25.
- [Debian init system discussion](https://www.debian.org/doc/manuals/debian-faq/) — Debian Project, current. Accessed 2026-11-25.
