---
title: Service Management
aliases:
  - Managing Services and Daemons
  - systemctl and sc.exe
  - Service Control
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

# Service Management

> [!info]+ Key idea
>
> Service management is the set of operations that control what runs in the background and whether it starts at boot. On Linux, systemd units are controlled with `systemctl`; on Windows, the Service Control Manager is controlled through PowerShell, the Services console, and `sc.exe`. Understanding the difference between stopping, disabling, and masking a service is essential for hardening that survives a reboot and can be reversed safely.

## Services as a security boundary

A service is a long-running process managed by the operating system rather than by an interactive user session. The operating system starts it, watches it, restarts it if it fails, and gives it an identity and a set of permissions. That management relationship is a security boundary: controlling which services exist and how they start controls a large part of the host's attack surface, as described in [[Attack-Surface-Reduction]].

Two states must be distinguished clearly:

- The current state: is the service running right now?
- The enablement state: will it be started automatically at boot or on demand?

A service can be stopped but enabled, which means it returns after reboot. It can be running but disabled, which means it will not return. Hardening requires both to be considered, and the commands differ for each.

> [!warning]+ Service operations can interrupt the host
>
> Stopping a service can end sessions, break applications, or cut network access. Disabling or masking can prevent a needed service from returning. Before any change: take a snapshot or restore point, confirm console or out-of-band access, identify dependencies, and write the reverse command. Use an isolated lab on `192.168.56.0/24` with dummy credentials such as `labuser` / `P@ssw0rd-Lab-Only`.

## Linux: systemd units

Most current distributions use systemd as the init system (process 1). A unit is a configuration file that describes a resource systemd manages. Service units end in `.service`; other types include `.socket`, `.timer`, `.target`, `.mount`, and `.path`.

A unit file has sections. A simplified example for a lab daemon looks like this:

```ini
# /etc/systemd/system/lab-daemon.service (illustrative lab example)
[Unit]
Description=Lab demonstration daemon
After=network.target

[Service]
Type=simple
User=labsvc
Group=labsvc
ExecStart=/usr/local/bin/lab-daemon --config /etc/lab-daemon.conf
Restart=on-failure
NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

Reading it as a security document:

- `User` and `Group` run the daemon as a dedicated unprivileged account rather than root.
- `NoNewPrivileges=true` prevents the process from gaining new privileges through executable files, such as setuid binaries.
- `PrivateTmp=true` gives the service a private temporary directory, so it cannot clash with or read another service's temporary files.
- `Restart=on-failure` improves availability but means a misbehaving service restarts repeatedly, which is worth monitoring.
- `WantedBy=multi-user.target` decides which target pulls the unit in at boot, which is what enablement manipulates.

Unit files live in `/etc/systemd/system/` for local changes and `/lib/systemd/system/` (or `/usr/lib/systemd/system/`) for package-provided defaults. Local files override package defaults. Inspect the effective unit with `systemctl cat <unit>` and check for drop-in overrides with `systemctl status <unit>`.

## Linux: the `systemctl` command

`systemctl` is the primary tool for inspecting and controlling systemd units.

```bash
# Syntax: systemctl [OPTIONS] COMMAND [UNIT...]
# Privileges: listing needs none; changing state needs root or sudo.

# Inspect:
systemctl status ssh.service
systemctl cat ssh.service
systemctl list-units --type=service --state=running
systemctl list-unit-files --type=service

# Change current state:
sudo systemctl start lab-daemon.service
sudo systemctl stop lab-daemon.service
sudo systemctl restart lab-daemon.service
sudo systemctl reload lab-daemon.service

# Change enablement state:
sudo systemctl enable lab-daemon.service
sudo systemctl disable lab-daemon.service
sudo systemctl mask lab-daemon.service
sudo systemctl unmask lab-daemon.service
```

### `start`, `stop`, `restart`, and `reload`

These affect only the current state. `start` launches the unit, `stop` terminates it, `restart` stops and starts it, and `reload` asks the daemon to re-read its configuration without dropping connections, which only works if the unit defines an `ExecReload` command. A `restart` is often the safe way to apply a configuration change after editing a file.

Command explanation, using `sudo systemctl restart ssh.service` as the example:

- Purpose: apply a changed SSH configuration by restarting the daemon.
- Syntax: `systemctl restart UNIT`.
- Privileges: root or sudo.
- Expected output: none on success; an error message on failure.
- Possible errors: "Job for ssh.service failed because the control process exited with error code" means the configuration is invalid; run `systemctl status ssh.service` and `journalctl -u ssh.service -n 50` to see why.
- Security implication: restarting SSH can drop existing sessions, so make sure another session or console is available; see the warning in [[SSH-Hardening]].
- Verification: `systemctl is-active ssh.service` should return `active`, and a new connection should succeed.

### `enable` and `disable`

These affect the boot state by creating or removing symbolic links in the target's wants directory. `enable` does not start the service now; `disable` does not stop it now. A common combined operation is:

```bash
# WARNING: verify the service is not required before disabling it.
sudo systemctl disable --now avahi-daemon.service
```

The `--now` flag applies the enablement change and the current-state change together, which avoids the common mistake of disabling a service that keeps running until reboot.

Illustrative verification output:

```text
# Example output on Ubuntu 24.04 (illustrative)
$ systemctl is-active avahi-daemon.service
inactive
$ systemctl is-enabled avahi-daemon.service
disabled
```

Possible errors: `enable` may report "Created symlink ..." on success and "Unit is masked" if a mask is in place; `disable` on a static unit has no effect because static units cannot be enabled. A unit that keeps returning to `enabled` after being disabled is usually being re-enabled by a package script or configuration management, which is a drift signal discussed in [[Configuration-Drift]].

### `mask` — the strongest local block

`mask` links the unit to `/dev/null`, which makes it impossible to start, even manually or as a dependency of another unit. This is stronger than `disable` and is appropriate for services that must never run on a host.

```bash
# WARNING: masking can break dependent software. Test in the lab first.
sudo systemctl stop avahi-daemon.service
sudo systemctl mask avahi-daemon.service

# Verify:
systemctl is-enabled avahi-daemon.service
# Example output (illustrative): masked

# Attempting to start a masked unit fails:
sudo systemctl start avahi-daemon.service
# Example error (illustrative):
# Failed to start avahi-daemon.service: Unit avahi-daemon.service is masked.
```

Recovery is explicit and should be written into the change record before masking:

```bash
# Rollback for a mask:
sudo systemctl unmask avahi-daemon.service
sudo systemctl enable --now avahi-daemon.service

systemctl is-enabled avahi-daemon.service    # expect: enabled
systemctl is-active avahi-daemon.service     # expect: active
```

Security implication: a mask survives package upgrades better than a disable, but a package can override it, so it must still be monitored. `systemctl list-unit-files --state=masked` gives a quick inventory of masked units.

## Linux: verification and troubleshooting commands

| Command | Purpose |
|---|---|
| `systemctl status <unit>` | Current state, recent log lines, process ID, and unit path |
| `systemctl is-active <unit>` | Prints `active`, `inactive`, `failed`, or `unknown` |
| `systemctl is-enabled <unit>` | Prints `enabled`, `disabled`, `static`, `masked`, or `generated` |
| `systemctl cat <unit>` | Shows the effective unit file including drop-ins |
| `systemctl list-dependencies <unit>` | Shows what the unit requires and what requires it |
| `systemctl daemon-reload` | Re-reads unit files after editing them; does not restart services |
| `systemctl show <unit> -p User -p NoNewPrivileges` | Reads specific effective properties |

Forgetting `daemon-reload` after editing a unit file is a common error: systemd keeps using the old definition until it reloads. The change is not applied until the unit is restarted as well.

## Windows: services and the Service Control Manager

Windows services are managed by the Service Control Manager. The Services console (`services.msc`) provides a graphical view, PowerShell provides `Get-Service`, `Start-Service`, `Stop-Service`, `Restart-Service`, and `Set-Service`, and `sc.exe` is the command-line interface to the same manager.

```powershell
# Purpose: inspect services and their startup configuration.
# Privileges: none to read; administrator to change.
Get-Service -Name Spooler | Format-List *

# Detailed configuration including the executable path and account:
Get-CimInstance Win32_Service -Filter "Name='Spooler'" |
    Select-Object Name, DisplayName, State, StartMode, PathName, StartName

# List dependent services before stopping anything:
Get-Service -Name Spooler -DependentServices
```

The `StartName` field is important for hardening: it shows the account the service runs as. A service running as `LocalSystem` has very high privilege, so a compromise of that service is serious. Where possible, use a dedicated low-privilege service account; this is the same principle as the `User=` directive in a systemd unit. Service accounts are covered in [[User-Account-Hardening]].

Common PowerShell operations:

```powershell
# WARNING: stopping and disabling a service is service-affecting.
# Run PowerShell as administrator.
Stop-Service -Name Spooler
Set-Service -Name Spooler -StartupType Disabled

# Alternatively, stop and disable in one pipeline:
Get-Service -Name Spooler | Stop-Service -PassThru | Set-Service -StartupType Disabled

# Verify:
Get-Service -Name Spooler | Select-Object Name, Status, StartType
```

Windows startup types map roughly to Linux concepts: Automatic is like enabled, Manual is like a socket- or D-Bus-activated service (startable on demand but not at boot), and Disabled prevents normal automatic start. Delayed Automatic reduces boot contention but does not reduce attack surface.

Possible errors: `Stop-Service` returns "Access is denied" without elevation, and "Cannot stop service ... because other services depend on it" when dependencies exist. Check `Get-Service -DependentServices` and decide whether to stop those first. Verification: run `Get-Service` again and reboot the lab VM to confirm the service did not return.

## Windows: `sc.exe`

`sc.exe` (Service Control) is the traditional command-line tool and is useful in scripts and older automation. Note the deliberate space after `sc` in `sc qc` style commands is not required; the syntax uses subcommands.

```cmd
:: Purpose: query a service configuration. Privileges: none to query.
sc query Spooler
sc qc Spooler

:: Purpose: stop a service and change its start type. Privileges: administrator.
:: WARNING: verify dependencies and role before running these.
sc stop Spooler
sc config Spooler start= disabled

:: Verify the configuration:
sc qc Spooler
```

Illustrative output from `sc qc Spooler`:

```text
# Example output on Windows Server 2022 (illustrative)
[SC] QueryServiceConfig SUCCESS

SERVICE_NAME: Spooler
        TYPE               : 110  WIN32_OWN_PROCESS
        START_TYPE         : 4   DISABLED
        ERROR_CONTROL      : 1   NORMAL
        BINARY_PATH_NAME   : C:\Windows\System32\spoolsv.exe
        LOAD_ORDER_GROUP   : SpoolerGroup
        TAG                : 0
        DEPENDENCIES       : RpcSs
        SERVICE_START_NAME : LocalSystem
```

Important syntax detail: `start= disabled` needs a space after the equals sign in `sc config`; writing `start=disabled` is a common error that produces "The specified service does not exist" or an invalid argument message. Values include `auto`, `demand`, `disabled`, and `delayed-auto`.

Recovery (rollback) is the reverse:

```cmd
:: Rollback for the example above:
sc config Spooler start= auto
sc start Spooler
```

Security implication: the `BINARY_PATH_NAME` and `SERVICE_START_NAME` fields matter. A service pointing to an unexpected path or running as a highly privileged account should be investigated, because attackers commonly create or modify services for persistence. [[Process-and-Daemon-Security]] covers that detection angle.

## Recovery and failure scenarios

Recovery planning differs by failure type:

- Service fails to start after a configuration change: read `journalctl -u <unit> -n 100` on Linux or Event Viewer's System log on Windows, fix the configuration, and restart.
- Service keeps restarting in a loop: stop it, check `Restart` settings in the unit or recovery options in Windows, and find the root cause rather than repeatedly restarting.
- Service was masked and is now needed: `unmask`, then `enable --now`.
- A dependency breaks: re-enable the dependency, then the service.
- The host cannot be reached after a network-related service change: use console or out-of-band access, undo the change, and review the change plan.

The general rollback discipline and the role of change records are in [[Hardening-Methodology]]. Group Policy can enforce service states on domain hosts, which is why a manually disabled service may reappear; see [[Secure-System-Baselines]] and [[System-Hardening-Automation]].

## Security analysis of service management

From a defensive view, the goal is a small, documented set of services each running with the least privilege needed. From an attacker's view, services are valuable for three reasons: an exposed service may be exploitable, a service running as root or LocalSystem is a privilege target, and creating a new service is a common persistence technique. Managing services therefore includes both reducing them and monitoring changes to them.

Detection ideas include alerting on new service creation (Windows event 7045 in the System log), on unit files appearing in `/etc/systemd/system/`, and on changes to service startup types. These fit into the logging programme in [[Logging-and-Auditing]].

## Summary

Service management controls both the current state and the boot state of background software. On Linux use `systemctl` with `start`, `stop`, `enable`, `disable`, `mask`, and `unmask`, and remember `daemon-reload` after editing units. On Windows use PowerShell cmdlets or `sc.exe`, paying attention to startup type, executable path, and service account. Always write the reverse command before the forward command, verify with `is-active`/`is-enabled` or `Get-Service`, and never confuse stopping with disabling.

## References

- [systemctl(1) manual page](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) — freedesktop.org, current. Accessed 2026-11-23.
- [systemd.unit(5) manual page](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html) — freedesktop.org, current. Accessed 2026-11-23.
- [Get-Service (Microsoft.PowerShell.Management)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-service) — Microsoft Learn, current. Accessed 2026-11-23.
- [Set-Service (Microsoft.PowerShell.Management)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/set-service) — Microsoft Learn, current. Accessed 2026-11-23.
- [sc config](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sc-config) — Microsoft Learn, current. Accessed 2026-11-23.
- [Services overview (Windows Server)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/services-msc) — Microsoft Learn, current. Accessed 2026-11-23.
