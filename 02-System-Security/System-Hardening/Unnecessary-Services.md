---
title: Unnecessary Services
aliases:
  - Removing Unused Services
  - Service Inventory and Removal
  - Finding Unnecessary Daemons
tags:
  - system-security
  - hardening
  - services
  - linux
  - windows
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Unnecessary Services

> [!info]+ Key idea
>
> An unnecessary service is software that accepts work on behalf of the system but has no legitimate role on that host. It is still code, still running with some privilege, and often still listening on a port. Finding and removing such services is the most direct form of attack surface reduction; the work is discovery, verification of non-use, removal, and proof that it stays gone.

## Why unused services are dangerous

A service, also called a daemon on Unix-like systems, is a program that runs in the background and responds to requests rather than being driven by an interactive user. Web servers, SSH servers, print spoolers, and discovery daemons are all services. They are attractive targets because they often:

- Listen on a network socket, which makes them reachable without any local access.
- Run with elevated privileges so they can bind ports or access devices.
- Contain more code than the rest of the installed base, and therefore more defects.
- Are forgotten after the installation that needed them is removed.

An unused service has no upside. The security benefit of removing it is permanent, and it reduces the number of things that must be patched and monitored. For this reason, every major baseline includes controls that disable or remove default services. The trade-offs and measurement approach are explained in [[Attack-Surface-Reduction]].

> [!warning]+ Stopping the wrong service causes an outage
>
> The commands in this note can stop, disable, or remove software. Always confirm a service is genuinely unused by checking its owner, its logs, and its dependencies before acting. Take a VM snapshot or restore point, keep console access, and write the reverse command before you begin. Work on a lab network such as `192.168.56.0/24`, never on production.

## Step 1: Build a service inventory on Linux

Linux distributions using systemd (Ubuntu 24.04, RHEL 9) manage services as units. The primary discovery command is `systemctl list-units`.

```bash
# Purpose: list service units that systemd currently has loaded and active.
# Syntax: systemctl list-units --type=service [options]
# Privileges: none to list.
systemctl list-units --type=service

# Narrow to services that are running right now:
systemctl list-units --type=service --state=running

# List every installed service unit file and whether it starts at boot:
systemctl list-unit-files --type=service
```

Important flags:

- `--type=service` restricts output to service units, excluding sockets, timers, and mounts.
- `--state=running` (or `--state=active`) filters to units in that state.
- `--all` includes inactive and not-found units that are normally hidden.
- `--no-pager` sends output straight to the terminal, useful in scripts.

Illustrative output:

```text
# Example output on Ubuntu 24.04 (illustrative)
  UNIT                     LOAD   ACTIVE SUB     DESCRIPTION
  avahi-daemon.service     loaded active running Avahi mDNS/DNS-SD Stack
  cron.service             loaded active running Regular background program processing daemon
  dbus.service             loaded active running D-Bus System Message Bus
  ssh.service              loaded active running OpenBSD Secure Shell server
```

To see which services are enabled at boot:

```bash
# Purpose: show installed service unit files and their enablement state.
systemctl list-unit-files --type=service --state=enabled
```

Possible errors: `systemctl` fails with "System has not been booted with systemd as init system" inside some containers and WSL; use `service --status-all` or process inspection there. On systems without systemd, the equivalent is `chkconfig --list` or `service --status-all`.

Security implication: an enabled service starts again after reboot, so stopping it alone is not hardening. Verification: the inventory is complete when every running or enabled service has a documented owner and role.

## Step 2: Find what is actually listening with `ss`

A service can be stopped yet another process may still hold a port, or a service may be running but bound only to loopback. `ss` (socket statistics) from the `iproute2` package shows listening sockets and the process that owns them.

```bash
# Purpose: show all listening TCP and UDP sockets with process and user.
# Syntax: ss [options]
# Privileges: root or sudo needed to display process names and UIDs for other users' sockets.
sudo ss -tulpen
```

Flags explained:

- `-t` shows TCP sockets.
- `-u` shows UDP sockets.
- `-l` shows only listening sockets, not established connections.
- `-p` shows the process using each socket.
- `-e` shows extended information, including the user ID.
- `-n` shows numeric addresses and ports instead of resolving names, which is faster and avoids DNS traffic.

Illustrative output:

```text
# Example output on Ubuntu 24.04 (illustrative)
Netid State  Recv-Q Send-Q Local Address:Port  Peer Address:Port Process
tcp   LISTEN 0      128          0.0.0.0:22     0.0.0.0:*     users:(("sshd",pid=612,fd=3)) uid:0
tcp   LISTEN 0      4096       127.0.0.1:3306    0.0.0.0:*     users:(("mysqld",pid=701,fd=30)) uid:112
udp   UNCONN 0      0            0.0.0.0:5353    0.0.0.0:*     users:(("avahi-daemon",pid=420,fd=12)) uid:0
```

Interpretation: `0.0.0.0:22` means SSH listens on every IPv4 interface; `127.0.0.1:3306` means the database is reachable only from the host itself. A port bound to `0.0.0.0` on a host with no firewall is exposed to its whole network segment. See [[Network-Service-Hardening]] for bind-address decisions.

Possible errors: without `sudo` the process column may be hidden; if `ss: command not found`, install `iproute2`. Verification: re-run the command after changes and confirm the unwanted socket is absent.

`lsof` is a complementary tool that maps open files (including sockets) to processes and is explained in [[Network-Service-Hardening]].

## Step 3: Find what is actually running with `ps`

A service can leave worker processes behind, and some software starts without a systemd unit. `ps` (process status) reveals these.

```bash
# Purpose: list every process with a full command line.
# Syntax: ps [options]
# Privileges: none to list all processes on the local system.
ps aux

# A tree view makes parent-child relationships visible:
ps auxf

# Search for a specific daemon:
ps aux | grep -i avahi
```

Flags: `a` shows processes for all users, `u` displays the owning user and resource usage, `x` includes processes not attached to a terminal, and `f` draws a forest (tree). Illustrative output:

```text
# Example output on Ubuntu 24.04 (illustrative)
USER   PID %CPU %MEM  VSZ   TTY  STAT START TIME COMMAND
avahi  420  0.0  0.3  1234  ?    Ss   09:12 0:00 avahi-daemon: running [ubuntu-lab-01.local]
root   612  0.0  0.5  5678  ?    Ss   09:12 0:00 sshd: /usr/sbin/sshd -D
root   701  0.1  2.1 98765  ?    Ssl  09:12 0:04 /usr/sbin/mysqld
```

The `STAT` column matters: `Ss` means a session leader sleeping, typical of a daemon. A full treatment of `ps` and `/proc` is in [[Process-and-Daemon-Security]].

## Step 4: Confirm the service is genuinely unused

Before removal, gather evidence:

- Check the unit description and documentation: `systemctl cat avahi-daemon.service` shows the unit file and where it came from.
- Check whether anything connects to it: `ss -tnp` shows established connections, and application logs may show usage.
- Check dependencies with `systemctl list-dependencies <unit>` and reverse dependencies with `systemctl list-dependencies --reverse <unit>`.
- Ask the system owner and check configuration management definitions. A service installed by Ansible will be re-enabled on the next run unless the playbook is changed, which is covered in [[System-Hardening-Automation]].

If a service has no owner, no connections, and no role in the host's purpose, it is a candidate for removal.

## Step 5: Stop, disable, mask, or remove

There are four strengths of action, from weakest to strongest:

| Action | Effect now | Effect after reboot | Reversibility |
|---|---|---|---|
| `systemctl stop` | Stops the running service | None; it starts again | Trivial: `start` |
| `systemctl disable` | No effect on running instance | Removes automatic start | Easy: `enable --now` |
| `systemctl mask` | Cannot be started, even manually or by dependencies | Stays blocked | Easy: `unmask` |
| Package removal | Deletes binaries and unit files | Gone until reinstalled | Requires reinstall |

Stopping a service without disabling it is not hardening. For a service that is definitely not needed, the typical sequence is:

```bash
# WARNING: stopping and disabling are service-affecting changes.
# Purpose: stop a service now, prevent it starting at boot, and verify.
sudo systemctl stop avahi-daemon.service
sudo systemctl disable avahi-daemon.service

systemctl is-active avahi-daemon.service     # expect: inactive
systemctl is-enabled avahi-daemon.service    # expect: disabled
```

Illustrative verification output:

```text
# Example output on Ubuntu 24.04 (illustrative)
inactive
disabled
```

If the unit is started by a socket, a timer, or D-Bus activation, disabling the service alone may not be enough; `systemctl mask` blocks all activation paths and is explained with its recovery procedure in [[Service-Management]].

To remove the software entirely on Debian/Ubuntu:

```bash
# WARNING: removing a package deletes its files. Confirm nothing depends on it.
sudo apt purge avahi-daemon
sudo apt autoremove
```

On RHEL-family systems use `sudo dnf remove avahi-daemon`. Package removal can remove dependencies that other software needs, so review the list apt or dnf prints before confirming.

Rollback for this example is reinstalling the package (`sudo apt install avahi-daemon`) and re-enabling it (`sudo systemctl enable --now avahi-daemon.service`). Test the rollback in the lab.

## Windows: discovering and removing unnecessary services

Windows services are managed through the Services console (`services.msc`), PowerShell, and the `sc.exe` command. The primary discovery command is `Get-Service`.

```powershell
# Purpose: list all services with their status and startup type.
# Syntax: Get-Service [options]
# Privileges: none to list; administrator to change.
Get-Service | Select-Object Name, DisplayName, Status, StartType

# Services that are currently running:
Get-Service | Where-Object { $_.Status -eq 'Running' }

# Services set to start automatically, sorted by name:
Get-Service | Where-Object { $_.StartType -eq 'Automatic' } | Sort-Object Name
```

Illustrative output:

```text
# Example output on Windows 11 23H2 (illustrative)
Name                 DisplayName                    Status   StartType
----                 -----------                    ------   ---------
Dnscache             DNS Client                     Running  Automatic
LanmanServer         Server                         Running  Automatic
Spooler              Print Spooler                  Running  Automatic
SSH-SERVER           OpenSSH SSH Server             Stopped  Manual
```

Important notes on `Get-Service`:

- `StartType` values include Automatic, AutomaticDelayedStart, Manual, and Disabled.
- Some services do not expose their full configuration through `Get-Service`; use `Get-CimInstance Win32_Service` for details such as the executable path and the account the service runs as.
- A common hardening example is disabling the Print Spooler on hosts that do not print, because it has historically been the source of serious vulnerabilities. Verify no printing is required first.

Change and verify with `Set-Service` and `Stop-Service`:

```powershell
# WARNING: this stops a service and disables its automatic start.
# Privileges: run PowerShell as administrator.
Stop-Service -Name Spooler
Set-Service -Name Spooler -StartupType Disabled

# Verify:
Get-Service -Name Spooler | Select-Object Name, Status, StartType
```

Expected illustrative output:

```text
# Example output on Windows 11 23H2 (illustrative)
Name    Status  StartType
----    ------  ---------
Spooler Stopped Disabled
```

Possible errors: "Cannot stop service because it is required by another service" means a dependency exists; use `Get-Service -Name Spooler -DependentServices` to find it. "Access is denied" means PowerShell is not elevated. Verification: re-run `Get-Service`, and confirm the service does not return after a reboot.

`sc.exe` is the older command-line interface to the Service Control Manager and is documented in [[Service-Management]]. Group Policy can enforce service startup states across a domain; that mechanism and Local Security Policy are introduced in [[Secure-System-Baselines]].

## Security analysis and common mistakes

Attackers favour forgotten services because they are rarely patched or monitored. A discovery daemon broadcasting on UDP, an old FTP server, or a print spooler on a server are common findings. Removing them reduces both the chance of exploitation and the noise an investigator must sift through.

Typical mistakes:

- Stopping a service without disabling or masking it, so it returns at reboot.
- Removing a package without checking what else depends on it.
- Trusting a service's name rather than reading its unit file or executable path; malware often uses legitimate-looking names.
- Ignoring socket-activated services, where a unit is started on demand by a socket rather than at boot.
- Forgetting to update the configuration management definition, so the service is restored on the next run.
- Assuming a disabled Windows service cannot be started by a privileged user; it can, and only a deny policy or removal fully prevents that.

## Advanced considerations

In large environments, unnecessary services are removed at image-build time and their state is enforced by configuration management, so the number of running services becomes a compliance metric rather than a one-off cleanup. Containers change the picture: a container usually runs a single service, so host-level service counts fall, but the container image itself must be minimized.

Before removal, consider whether the service provides telemetry used by detection tooling. Coordinating with the security operations team avoids a situation where hardening blinds monitoring; see [[Logging-and-Auditing]].

## Summary

Finding unnecessary services is a four-step loop: inventory with `systemctl list-units --type=service` or `Get-Service`, confirm exposure with `ss -tulpen` and `ps`, verify the service is unused, then stop, disable, mask, or remove it with a tested rollback. Verify the result with `is-active`, `is-enabled`, and a fresh socket listing. Never treat stopping alone as hardening, and never change a service without knowing what depends on it.

## References

- [systemctl(1) manual page](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) — freedesktop.org, current. Accessed 2026-11-23.
- [ss(8) manual page](https://man7.org/linux/man-pages/man8/ss.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [ps(1) manual page](https://man7.org/linux/man-pages/man1/ps.1.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Get-Service (Microsoft.PowerShell.Management)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-service) — Microsoft Learn, current. Accessed 2026-11-23.
- [Set-Service (Microsoft.PowerShell.Management)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/set-service) — Microsoft Learn, current. Accessed 2026-11-23.
- [Ubuntu Server Documentation: Services and systemd](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-23.
