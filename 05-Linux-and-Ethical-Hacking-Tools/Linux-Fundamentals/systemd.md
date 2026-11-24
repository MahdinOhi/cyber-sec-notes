---
title: systemd
aliases:
  - systemd service manager
  - systemctl
tags:
  - linux
  - boot
  - services
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# systemd

> [!info]+ Key idea
>
> systemd is the init system and service manager used by most modern Linux distributions. As process 1 it starts services, mounts filesystems, manages dependencies, and collects logs, all described by declarative unit files.

## What systemd is

systemd is a suite of tools whose central component runs as process identifier 1 after the kernel finishes booting. It replaces the older SysV init and upstart systems on the majority of distributions, including Ubuntu, Debian, Fedora, RHEL, and Arch Linux. It is not part of the kernel; it is an ordinary user-space program with a special role because it is the ancestor of all other processes.

systemd does more than start services. It mounts filesystems, sets the hostname and locale, configures networking through components, handles timers, manages user sessions, and provides a central journal. This breadth makes it powerful and sometimes controversial, but it is the reality an administrator or analyst must understand.

> [!note]+ Current status
>
> systemd is the default init system on nearly all mainstream distributions as of late 2026. Some distributions and embedded projects use alternatives such as OpenRC, runit, or BusyBox init, which are covered in [[Init-Systems]].

## Units and targets

systemd manages resources called units. Each unit is described by a plain text file with a type suffix. The most common types are:

- service units, ending in `.service`, describe a daemon or a one-shot task.
- target units, ending in `.target`, group other units and represent a system state, similar to a runlevel.
- timer units, ending in `.timer`, schedule tasks as a replacement for cron.
- mount and automount units describe filesystem mounts.
- socket units describe a socket that activates a service when traffic arrives.
- path units start a service when a file or directory changes.

A unit file has sections such as `[Unit]`, `[Service]`, and `[Install]`, containing directives that describe dependencies, the command to run, and when the unit should be enabled. This declarative model means the administrator describes the desired state and systemd works out the order.

## Common systemctl commands

```bash
# Show the status of a service
systemctl status ssh 2>/dev/null || true

# List all active services
systemctl list-units --type=service --state=active | head -n 20

# List services enabled to start at boot
systemctl list-unit-files --state=enabled | head -n 20

# Show the default target
systemctl get-default

# Show failed units
systemctl --failed

# Start, stop, enable, and disable a service in a lab
sudo systemctl start ssh 2>/dev/null || true
sudo systemctl stop ssh 2>/dev/null || true
sudo systemctl enable ssh 2>/dev/null || true
sudo systemctl disable ssh 2>/dev/null || true
```

`systemctl status` shows whether a unit is active, its recent log lines, and its process identifier. `list-units --type=service --state=active` shows currently running services; `list-unit-files --state=enabled` shows those configured to start at boot. These are different concepts: a service can be enabled but not running, or running but not enabled. `get-default` prints the target reached at boot, commonly `graphical.target` or `multi-user.target`. The start, stop, enable, and disable commands change state and should only be run in a lab with the service verified first.

## Anatomy of a service unit

A minimal service unit looks like this:

```ini
[Unit]
Description=Lab demo service
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/lab_daemon
Restart=on-failure
User=labuser
WorkingDirectory=/opt/lab

[Install]
WantedBy=multi-user.target
```

`Description` is a human-readable label. `After` orders startup relative to another unit but does not require it. `Type=simple` means the process started by `ExecStart` is the main process. `Restart=on-failure` restarts it after an abnormal exit, which is useful for resilience but can hide crashes. `User` sets the account the service runs as, a key security control. `WorkingDirectory` sets its starting directory. `WantedBy` in the install section determines which target pulls the unit in when it is enabled.

After editing a unit file, run `sudo systemctl daemon-reload` and then restart the service. Skipping the reload is a common cause of changes appearing to have no effect.

## The journal

systemd's journal collects logs from the kernel, services, and applications in a binary format that can be queried with `journalctl`.

```bash
# Show all entries from the current boot
journalctl -b --no-pager | head -n 20

# Follow a specific service's logs
journalctl -u ssh -f 2>/dev/null || true

# Filter by priority and time
journalctl -p warning --since '1 hour ago' --no-pager | head -n 20

# Show kernel messages only
journalctl -k -b --no-pager | head -n 15

# Show disk usage of the journal
journalctl --disk-usage
```

The `-b` option limits output to the current boot. `-u` selects a unit. `-f` follows new entries. `-p warning` shows warnings and more severe messages, and `--since` limits by time. `-k` shows kernel messages. The journal replaces many traditional text log files but often coexists with them.

## Boot and dependency handling

At boot, systemd reads unit files, builds a dependency graph, and starts units in an order that satisfies `After`, `Before`, `Requires`, and `Wants` relationships. It reaches a default target, usually `multi-user.target` for a server or `graphical.target` for a desktop. The `systemctl list-dependencies` command shows the graph for a unit, which is useful for understanding why something starts.

Socket activation is a notable feature: systemd listens on a socket and starts a service only when a connection arrives, reducing resource use. Timers provide calendar and monotonic scheduling with more precise control than cron and integrate with the journal.

## Security analysis

systemd is part of the trusted computing base and a rich source of security configuration. Unit files control which user a service runs as, its working directory, its environment, its capabilities, and its filesystem view. Hardening directives can make a service much harder to exploit.

Common hardening directives include `NoNewPrivileges=yes`, which prevents privilege escalation through set-user-identifier binaries; `ProtectSystem=strict` and `ProtectHome=yes`, which make parts of the filesystem read-only or inaccessible; `PrivateTmp=yes`, which gives the service a private temporary directory; `RestrictAddressFamilies`, which limits socket types; and `CapabilityBoundingSet`, which restricts capabilities. Reviewing and applying these directives is a practical hardening exercise.

From an incident-response view, the journal is a key evidence source. An attacker who gains root may try to delete journal files, so forwarding logs to a separate system matters. Unexpected units, especially ones with `ExecStart` pointing to unusual paths or with timers that run frequently, can indicate persistence. An authorized lab exercise is to list enabled units and timers, record a baseline, and inspect any new entry.

## Practical troubleshooting

```bash
# Diagnose a failed unit
systemctl status --failed 2>/dev/null | head -n 30

# Show why a unit was pulled into the boot graph
systemctl list-dependencies multi-user.target | head -n 25

# Validate a unit file's syntax
systemd-analyze verify /etc/systemd/system/lab.service 2>/dev/null || true

# Measure boot time
systemd-analyze time
systemd-analyze blame | head -n 10
```

`systemctl status --failed` shows failed units and log excerpts. `list-dependencies` shows the graph. `systemd-analyze verify` checks a unit file for errors. `systemd-analyze time` and `blame` report boot duration and which units consumed time, useful for performance work.

## Advanced topics

systemd includes network management through systemd-networkd and resolved, device management through udev, and container support through systemd-nspawn. The `systemd-analyze security` command scores a service's exposure based on enabled hardening options. Sandboxing options can give a service a private `/dev`, a restricted syscall filter, and seccomp policies. User units let a non-root user manage services in their own session. These features make systemd both a service manager and a security framework.

## Common misconceptions

A common misconception is that enabling a service starts it immediately; enabling affects boot, and starting affects now. Another is that systemd is part of the Linux kernel; it is user space. A third is that the journal is plain text; it is binary and must be read with `journalctl`, though it can be exported as text. A fourth is that all distributions use systemd.

## Related notes

See [[Linux-Boot-Process]], [[Init-Systems]], [[GRUB]], [[Linux-Server-Environments]], [[Signals-Linux]], and [[Processes]].

## Unit dependencies and ordering

systemd builds a graph of units before starting them. Dependency directives have distinct meanings. `Requires` means that if the unit is started, the required unit must also be started, and failure of the required unit stops this one. `Wants` is a weaker form that starts the other unit if possible but does not fail if it cannot start. `After` and `Before` only order startup; they do not require the other unit. Confusing ordering with dependency is a common source of services that start too early.

```bash
# Show the dependencies of a target as a tree
systemctl list-dependencies multi-user.target 2>/dev/null | head -n 25

# Show a unit's declared relationships
systemctl show ssh -p Requires -p Wants -p After -p Before 2>/dev/null
```

`list-dependencies` prints the graph, and `show` prints the parsed directives. Reading both makes the relationships clear. This matters when a service fails because a filesystem or network unit was not ready.

## Drop-in overrides and configuration precedence

The correct way to change a package-provided unit is a drop-in file. Creating `/etc/systemd/system/name.service.d/override.conf` with the desired directives leaves the original unit intact and merges the change. Multiple drop-ins are applied in lexicographic order. After creating or editing one, run `systemctl daemon-reload` and restart the service. Skipping the reload is the most common reason a change seems to have no effect.

```bash
# Show the effective unit including all drop-ins
systemctl cat ssh 2>/dev/null | head -n 25

# List drop-in directories
find /etc/systemd/system -maxdepth 2 -type d -name '*.d' 2>/dev/null | head -n 10

# Verify configuration syntax before reloading
systemd-analyze verify /etc/systemd/system/ssh.service.d/override.conf 2>/dev/null || true
```

`systemctl cat` is the authoritative view because it includes overrides. `systemd-analyze verify` checks syntax. These are read-only checks that prevent configuration mistakes.

## Timers and scheduled work

Timer units provide a modern alternative to cron. A timer can be based on a calendar expression with `OnCalendar` or on a monotonic duration with `OnBootSec` and similar directives. Each timer has a matching service unit that it activates. Timers integrate with the journal and can be inspected with `systemctl list-timers`.

```bash
# List active timers and their next activation
systemctl list-timers --all --no-pager 2>/dev/null | head -n 20

# Show a timer unit if present
systemctl cat apt-daily.timer 2>/dev/null | head -n 20 || true
```

The list shows when each timer will next run, which is useful both for administration and for finding unexpected scheduled work during an investigation.

## Socket activation and path units

Socket activation lets systemd listen on a socket and start a service when a connection arrives. The service unit does not need to bind the socket itself; it inherits the descriptor. This reduces resource use and can allow a service to be updated without dropping connections. Path units activate a service when a file or directory changes, which is useful for watchers.

```bash
# List socket units and their state
systemctl list-units --type=socket --no-pager 2>/dev/null | head -n 15

# Show which process owns a listening socket
sudo ss -xlap 2>/dev/null | head -n 10
```

Socket units appear as listening Unix sockets, often under `/run`. Understanding this explains why a service may not be running even though its socket is active.

## Security analysis continued

systemd's configuration is a high-value target for persistence. A malicious unit or timer with `ExecStart` pointing to an unusual path can run code at boot or on a schedule. An analyst should inventory enabled units, timers, and drop-ins, and compare against a baseline. File integrity monitoring of `/etc/systemd/system` catches many changes.

Service hardening directives reduce the damage a compromised service can do. `NoNewPrivileges`, `ProtectSystem`, `ProtectHome`, `PrivateTmp`, `RestrictAddressFamilies`, and capability bounding are all verifiable with `systemctl show` and `systemd-analyze security`. Applying them is a concrete hardening exercise with a measurable result.

## Summary and study path

systemd is process 1 on most modern distributions, managing units, dependencies, sockets, timers, and logs. Correct configuration uses drop-ins and requires a daemon reload. Its configuration is both an administrative tool and a security surface. Continue with [[Linux-Boot-Process]], [[Init-Systems]], [[Linux-Server-Environments]], and [[Signals-Linux]].

## User units and per-session services

systemd supports user units that run under a regular user account rather than process 1. They are managed with `systemctl --user` and described by unit files under `~/.config/systemd/user`. This is useful for user-level daemons and for persistent user services. From a security view, user units are a persistence location that should be included in a baseline, because they run with the user's privileges and can survive logout if lingering is enabled.

```bash
# List user units for the current account
systemctl --user list-units --type=service --no-pager 2>/dev/null | head -n 10 || true

# Show whether lingering is enabled for users
loginctl list-sessions --no-legend 2>/dev/null | head -n 5
```

`systemctl --user` requires a user bus, which may not exist in a non-interactive shell. The fallback keeps the command safe.

## Resource control and accounting

systemd can account for and limit CPU, memory, I/O, and tasks per service using control groups. This connects service management to the kernel's resource controllers. A service with a memory limit is terminated rather than starving the whole system, and a CPU weight controls its share under contention. These settings are part of both reliability and defence.

```bash
# Show resource properties of a service
systemctl show ssh -p MemoryMax -p CPUWeight -p TasksMax 2>/dev/null

# Show the cgroup of a running process
cat /proc/self/cgroup
```

The properties show configured limits; empty values mean defaults. Reading the cgroup path for a process tells you which service or scope contains it.

## Journal storage and retention

The journal stores entries in files under `/var/log/journal` when persistent storage is enabled, and under `/run/log/journal` otherwise. Retention can be limited by size or time. For security, persistent logging matters because evidence from the current boot disappears on reboot when only volatile storage is used.

```bash
# Show journal disk usage and files
journalctl --disk-usage 2>/dev/null
ls -l /var/log/journal 2>/dev/null | head -n 10 || true

# Show whether persistent journaling is configured
grep -R '^Storage=' /etc/systemd/journald.conf /etc/systemd/journald.conf.d/ 2>/dev/null || true
```

These are read-only checks. Enabling persistent storage is a straightforward hardening step.

## Summary continued

systemd unifies service management, dependencies, sockets, timers, logs, and resource control. Its configuration is declarative and inspectable, which makes it both manageable and a security surface. Continue with [[Init-Systems]], [[Linux-Boot-Process]], [[Linux-Server-Environments]], and [[Processes]].

## Verification checklist

Identify process 1, list active and enabled units, check failed units, and read the journal from the current boot. Inspect the effective configuration of a service with `systemctl cat` so overrides are included.

```bash
ps -p 1 -o pid,comm,args
systemctl list-units --type=service --state=running --no-pager | head -n 12
systemctl --failed
systemctl cat ssh 2>/dev/null | head -n 15
journalctl -b -n 12 --no-pager
```

A common mistake is confusing starting a service with enabling it. Another is editing a package unit directly instead of using a drop-in, which loses changes on upgrade. A third is forgetting `daemon-reload` after editing configuration.

## Study path

See [[Linux-Boot-Process]], [[Init-Systems]], [[Linux-Server-Environments]], and [[Processes]] for the boot and service context.

## References

- [systemd documentation](https://www.freedesktop.org/software/systemd/man/) — systemd project, current. Accessed 2026-11-25.
- [systemd.service manual](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html) — systemd project, current. Accessed 2026-11-25.
- [systemctl(1) manual](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) — systemd project, current. Accessed 2026-11-25.
- [journalctl(1) manual](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) — systemd project, current. Accessed 2026-11-25.
- [systemd security hardening documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html) — systemd project, current. Accessed 2026-11-25.
- [systemd-analyze manual](https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html) — systemd project, current. Accessed 2026-11-25.
