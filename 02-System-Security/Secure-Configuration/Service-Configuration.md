---
title: Service Configuration
aliases:
  - systemd Unit Hardening
  - Windows Service Security
tags:
  - system-security
  - secure-configuration
  - services
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Service Configuration

> [!info]+ Key idea
>
> Services are long-running processes that often hold significant privileges and start automatically. Secure service configuration reduces what a compromised service can do by confining it at the unit or service level, restricting its filesystem and capabilities, and controlling recovery and permissions so failures and tampering are handled safely.

## Version assumptions

Assume Ubuntu 24.04 LTS with systemd 255, or Windows Server 2022. systemd directive names are stable but their enforcement depends on kernel features and the unit's settings; some directives need the service to be restarted. Check with `systemd --version`, `systemctl --version`, and `Get-ComputerInfo`.

> [!warning]+ Options differ by version
>
> A directive such as `ProtectKernelTunables` requires a recent kernel and systemd. Unsupported directives are ignored with a warning rather than failing, so a unit can look hardened without actually being protected. Always inspect the effective unit with `systemctl show` and check `systemd-analyze security`.

## Why services need confinement

A service that runs as root or LocalSystem and is exposed to untrusted input is a high-value target. If an attacker exploits a vulnerability in such a service, they inherit its privileges. Service hardening applies least privilege and isolation so the blast radius is small.

The two platforms express this differently. Linux uses systemd unit directives that configure kernel features such as namespaces, seccomp, and capabilities. Windows uses service accounts, service security descriptors, and recovery actions.

The diagram shows the layers applied to a service at start.

```mermaid
flowchart TD
    A["Service unit or service definition"] --> B["Run as least-privilege account"]
    B --> C["Apply filesystem protections"]
    C --> D["Drop capabilities and syscalls"]
    D --> E["Apply network and namespace restrictions"]
    E --> F["Service starts confined"]
    F --> G["Recovery actions on failure"]
    G --> H["Logs and audit events"]
```

The important point is that confinement happens at startup. Changing a unit file requires a reload and restart to take effect, which is why a test plan is essential.

## Linux: systemd unit hardening

A systemd unit is an INI-style file under `/etc/systemd/system/` or `/usr/lib/systemd/system/`. Hardening directives go in the `[Service]` section.

INSECURE example, a service running as root with no restrictions:

```ini
# /etc/systemd/system/labapp.service (insecure)
[Unit]
Description=Lab Application

[Service]
ExecStart=/usr/local/bin/labapp
Restart=always

[Install]
WantedBy=multi-user.target
```

SECURE replacement:

```ini
# /etc/systemd/system/labapp.service (secure)
[Unit]
Description=Lab Application

[Service]
Type=simple
User=labsvc
Group=labsvc
ExecStart=/usr/local/bin/labapp
Restart=on-failure
RestartSec=5
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectControlGroups=true
RestrictSUIDSGID=true
RestrictAddressFamilies=AF_INET AF_INET6
CapabilityBoundingSet=
AmbientCapabilities=
ReadOnlyPaths=/
ReadWritePaths=/var/lib/labapp
UMask=0077
LimitNOFILE=4096
TasksMax=256

[Install]
WantedBy=multi-user.target
```

What changed and why:

- `User` and `Group` switch the service from root to a dedicated unprivileged account, so a compromise does not give root.
- `NoNewPrivileges=true` prevents privilege elevation through setuid binaries or file capabilities.
- `PrivateTmp=true` gives the service an isolated `/tmp`, stopping it from interfering with other processes' temporary files.
- `ProtectSystem=strict` mounts most of the filesystem read-only for the service; `ReadWritePaths` re-enables only the directory it truly needs.
- `ProtectHome=true` hides home directories, limiting access to user data.
- `ProtectKernelTunables`, `ProtectKernelModules`, and `ProtectControlGroups` block changes to kernel settings, module loading, and cgroup configuration.
- `RestrictSUIDSGID=true` blocks creation of setuid or setgid files.
- `RestrictAddressFamilies` limits which network protocol families can be used; remove or adjust if the app needs Unix sockets.
- `CapabilityBoundingSet=` and `AmbientCapabilities=` drop all Linux capabilities, which is safe for a service that does not need raw sockets or binding to low ports.
- `ReadOnlyPaths=/` plus `ReadWritePaths` implements a default-deny filesystem posture.
- `UMask=0077` makes files created by the service private by default.
- `LimitNOFILE` and `TasksMax` bound resource use, complementing `limits.conf` from [[Linux-Security-Configuration]].
- `Restart=on-failure` avoids restarting a service that was deliberately stopped.

Apply and verify:

```bash
sudo systemctl daemon-reload
sudo systemctl restart labapp
systemctl show labapp -p User -p NoNewPrivileges -p ProtectSystem -p CapabilityBoundingSet
systemd-analyze security labapp
systemctl status labapp --no-pager
```

Expected result: the `show` command prints the hardened values and the security analyzer reports a lower exposure score. Common errors: a `ReadWritePaths` that misses a required directory, causing the app to fail; or a service that needs a capability you removed, such as `CAP_NET_BIND_SERVICE` for low ports.

> [!tip+] Generate, then review
>
> `systemd-analyze security` scores a unit and lists the protections it lacks. Use it to drive improvements, but review each suggestion: a high score is not worth breaking the service.

## Windows: service accounts, permissions, and recovery

Windows services are configured through the Services console (`services.msc`), PowerShell, or the registry. Key security decisions are the account the service runs under, the permissions on the service (who can start, stop, or reconfigure it), and the recovery actions on failure.

INSECURE example, a service running as LocalSystem with full access to everyone in recovery:

```powershell
# Insecure concept: service runs as LocalSystem, broad SDDL, restart on failure
sc.exe config LabSvc obj= LocalSystem
sc.exe failure LabSvc reset= 0 actions= restart/5000/restart/5000/restart/5000
```

SECURE replacement:

```powershell
# Secure: use a low-privilege virtual account and narrow the service ACL
sc.exe config LabSvc obj= 'NT SERVICE\LabSvc' start= delayed-auto
# Set a restrictive service security descriptor using sc.exe sdset
$sd = 'D:(A;;CCLCSWRPWPDTLOCRSDRCWDWO;;;SY)(A;;CCDCLCSWRPWPDTLOCRSDRCWDWO;;;BA)(A;;CCLCSWLOCRRC;;;IU)'
sc.exe sdset LabSvc $sd
# Recovery: restart twice, then take no action, with a 1-day reset
sc.exe failure LabSvc reset= 86400 actions= restart/5000/restart/5000/none/0
# Verification
sc.exe qc LabSvc
sc.exe qfailure LabSvc
Get-CimInstance Win32_Service -Filter "Name='LabSvc'" | Select-Object Name, StartName, StartMode
```

What changed and why:

- A virtual or managed service account (`NT SERVICE\LabSvc`) has fewer privileges than LocalSystem and no interactive logon, reducing the impact of compromise.
- `sdset` applies a security descriptor that grants full service control to System and Administrators, and only read/query rights to interactive users. This stops ordinary users from stopping or reconfiguring the service.
- `reset= 86400` resets the failure counter after a day, and the final action is `none` so repeated failures do not loop forever. `reset= 0` means the counter never resets.
- `delayed-auto` reduces boot-time contention and slightly narrows the window for boot-time attacks.

Required privileges: administrator. Expected result: `qc` shows the new account and start mode, `qfailure` shows the recovery sequence, and the CIM query confirms the values. Common errors: a service account without the "Log on as a service" right, which prevents startup, or an SDDL that removes rights needed by the service itself.

> [!note+] Managed service accounts
>
> Group Managed Service Accounts (gMSAs) provide automatically managed passwords and are preferable to static service account passwords where the environment supports them. See Microsoft Learn on gMSA.

## Attack surface and misuse

Attackers frequently abuse services for persistence: creating a new service, changing an existing service's binary path, or exploiting weak service permissions to start or stop a service. Defensive measures include:

- Restrict who can change service configuration through the service ACL.
- Monitor for new services and changes to `ImagePath` in the registry.
- Run services with minimal accounts and no interactive logon.
- Apply application control so an attacker cannot drop a new binary and register it as a service.

Windows event IDs 7045 (service installed) and 4697 (service installed, security log) are useful signals. On Linux, monitor unit file changes with file-integrity monitoring and audit `systemctl` usage.

## Verification checklist

```bash
# Linux
systemctl list-units --type=service --state=running
systemctl show labapp -p User -p NoNewPrivileges -p ProtectSystem
systemd-analyze security labapp
```

```powershell
# Windows
Get-Service | Where-Object { $_.Status -eq 'Running' }
sc.exe qc LabSvc
sc.exe qfailure LabSvc
```

## Summary

Service configuration confines long-running, privileged processes. On Linux, systemd directives run the service as an unprivileged user, make the filesystem read-only, drop capabilities, isolate temporary files, and bound resources; effectiveness is checked with `systemctl show` and `systemd-analyze security`. On Windows, use low-privilege service accounts, restrict the service ACL with `sdset`, and set sensible recovery actions with `sc.exe failure`. In both cases, review each protection against the service's real needs and monitor for service changes that indicate tampering.

## References

- [systemd.exec manual page](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html) — freedesktop.org, current. Accessed 2026-11-23.
- [systemd-analyze manual page](https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html) — freedesktop.org, current. Accessed 2026-11-23.
- [Microsoft Learn — sc.exe config](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sc-config) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn — sc.exe failure](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sc-failure) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn — Group Managed Service Accounts](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-managed-service-accounts/group-managed-service-accounts-overview) — Microsoft, current. Accessed 2026-11-23.
- [MITRE ATT&CK — Create or Modify System Process: Windows Service](https://attack.mitre.org/techniques/T1543/003/) — MITRE, current. Accessed 2026-11-23.
