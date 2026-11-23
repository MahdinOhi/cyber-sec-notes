---
title: Persistence Detection
aliases:
  - Detecting Persistence Mechanisms
  - Autostart Detection
tags:
  - system-security
  - endpoint-security
  - persistence
  - auditing
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Persistence Detection

> [!info]+ Key idea
>
> Persistence is how malware makes sure it runs again after a reboot, a logoff, or an application restart. Because almost every legitimate program also needs autostart, the detection problem is not "is there an autostart entry?" but "is this autostart entry new, unusual, and pointing at something unexpected?"

## What persistence means and why it matters

An attacker who compromises a host wants to keep access. Reboots, password changes, and incident-response actions can evict a process that has no persistence. So attackers create an autostart mechanism: a registry value, a service, a scheduled task, a cron job, a systemd unit, a modified profile, or an SSH key.

Persistence matters for detection for three reasons:

1. It is a precondition for most long-term intrusions, so it is a high-value detection target.
2. It leaves durable artifacts, which are easier to find than a transient process.
3. Attackers rely on the noise of legitimate autostart entries to hide. A typical Windows host has dozens of them.

> [!note]+ Scope
>
> This note lists mechanisms and shows how to audit them. The underlying detection methods are in [[Signature-Based-Detection]], [[Heuristic-Detection]], and [[Behavioral-Detection]]; the telemetry needed is in [[Endpoint-Telemetry]], especially Sysmon Events 11, 12, 13, 19, 20, and 21 (see [[Sysmon]]). Rootkit-enabled concealment is in [[Rootkit-Detection]].

## Windows persistence mechanisms

MITRE ATT&CK groups many of these under Boot or Logon Autostart Execution (T1547), Create or Modify System Process (T1543), Scheduled Task/Job (T1053), and Event Triggered Execution (T1546).

### Run keys and startup folders

Registry Run keys under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` and the HKLM equivalent cause a program to run at user logon. The `RunOnce` variants run a single time. The Startup folder achieves the same result with a shortcut file. These are favourite targets because no administrator privilege is needed for the per-user locations.

Detection focus: a newly added value whose data points to an executable in a user-writable directory such as `AppData`, `ProgramData`, or `Temp`.

### Services

A malicious service gives an attacker automatic startup with SYSTEM-level privileges. Attackers create a new service or modify an existing one's `ImagePath` to point at their binary.

Detection focus: new services, services whose binary path is unusual or unsigned, and changes to an existing service's path. Windows Security Event ID 7045 records service installation; Sysmon Event ID 13 records registry value writes to the service configuration key.

### Scheduled tasks

Tasks can run at logon, at a fixed time, or in response to an event. Attackers use them because they are flexible and can run with high privileges. Task definitions are stored as XML under `C:\Windows\System32\Tasks` and in the registry.

Detection focus: tasks created by non-administrative processes, tasks pointing to script interpreters with encoded arguments, and tasks created around the time of an initial alert.

### WMI event subscriptions

Windows Management Instrumentation (WMI) can register an event filter (a condition, such as "a process named `outlook.exe` started"), a consumer (an action, such as "run this command"), and a binding between them. Because this lives in the WMI repository rather than a file or Run key, it is less familiar to many defenders. Sysmon Events 19, 20, and 21 are designed specifically for this: filter registration, consumer registration, and filter-consumer binding.

Detection focus: any new subscription in `root\subscription`, especially one whose consumer runs a command or script.

### Other mechanisms worth auditing

- Winlogon helper DLLs and the `Userinit`/`Shell` registry values.
- AppInit DLLs and application shims (used for DLL injection and compatibility abuse).
- Print monitor and LSA security packages (both load DLLs into privileged processes).
- Logon scripts and Group Policy startup/shutdown scripts.
- Browser helper objects and extensions.
- Account creations, new local administrators, and SSH authorized keys on Windows OpenSSH.

## Windows auditing commands

All commands below are read-only. Run them in an isolated lab VM first. Elevated PowerShell gives the most complete results.

### Enumerate Run keys and startup commands

```powershell
# Requires: PowerShell 5.1 or 7
# Purpose: list common autostart locations for the current user and the machine
$paths = @(
  'HKCU:\Software\Microsoft\Windows\CurrentVersion\Run',
  'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run',
  'HKCU:\Software\Microsoft\Windows\CurrentVersion\RunOnce',
  'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce'
)
foreach ($p in $paths) {
  if (Test-Path $p) {
    "--- $p"
    Get-ItemProperty -Path $p | Select-Object * -ExcludeProperty PS* | Format-List
  }
}

Get-CimInstance Win32_StartupCommand |
  Select-Object Name, Command, Location, User |
  Format-Table -Wrap -AutoSize
```

`$paths` holds the registry locations. `Test-Path` avoids errors on missing keys. `Get-ItemProperty` reads the values; `-ExcludeProperty PS*` hides PowerShell's own metadata properties. `Get-CimInstance Win32_StartupCommand` provides a wider view, including Startup folders, with the command line and the user it runs as.

Illustrative output:

```text
--- HKCU:\Software\Microsoft\Windows\CurrentVersion\Run
OneDrive       : "C:\Users\labuser\AppData\Local\Microsoft\OneDrive\OneDrive.exe" /background
LabUpdater     : C:\Users\labuser\AppData\Roaming\labupdater.exe

Name        Command                                      Location     User
----        -------                                      --------     ----
LabUpdater  C:\Users\labuser\AppData\Roaming\labupdater.exe  HKCU\...\Run  LABVM\labuser
```

`LabUpdater` is the suspicious entry: a user-writable path with a generic name. Investigate its hash, signature, creation time, and parent process using [[Sysmon]] Event ID 1 and 11. Errors: access denied on HKLM values without elevation; `Get-CimInstance` may be blocked by host firewall or DCOM policy in hardened environments.

### Enumerate services, tasks, and WMI subscriptions

```powershell
# Requires: elevated PowerShell for full visibility
# Purpose: audit services, scheduled tasks, and WMI event subscriptions
Get-CimInstance Win32_Service |
  Where-Object { $_.PathName -match 'AppData|Temp|ProgramData' } |
  Select-Object Name, DisplayName, PathName, StartMode |
  Format-Table -Wrap -AutoSize

Get-ScheduledTask |
  Where-Object { $_.State -ne 'Disabled' } |
  Select-Object TaskName, TaskPath, State, Author |
  Format-Table -AutoSize

Get-CimInstance -Namespace root\subscription -ClassName __EventFilter |
  Select-Object Name, Query, EventNamespace |
  Format-List
Get-CimInstance -Namespace root\subscription -ClassName CommandLineEventConsumer |
  Select-Object Name, CommandLineTemplate |
  Format-List
Get-CimInstance -Namespace root\subscription -ClassName __FilterToConsumerBinding |
  Select-Object Filter, Consumer |
  Format-List
```

The first query flags services whose binary path is in a user-writable tree — a common attacker choice. `Get-ScheduledTask` lists enabled tasks with their author. The three WMI queries inspect the filter, the consumer, and the binding: a real malicious subscription appears in all three. An empty WMI result on a clean lab is expected.

If `Get-ScheduledTask` is unavailable (older PowerShell), use `schtasks /query /fo LIST /v`. If the WMI namespace query fails, verify WMI health with `Get-CimInstance Win32_OperatingSystem`. For a comprehensive, vendor-supported view of all autostart locations, use Sysinternals Autoruns ([[Rootkit-Detection]] lists it) and enable its option to verify signatures.

## Linux persistence mechanisms

### cron and anacron

Cron runs scheduled commands. User crontabs live in `/var/spool/cron/crontabs/`, system-wide entries in `/etc/crontab` and `/etc/cron.d/`, and periodic scripts in `/etc/cron.hourly`, `daily`, `weekly`, and `monthly`. Attackers add an entry that re-downloads or restarts their tool periodically.

### systemd units and timers

Systemd units under `/etc/systemd/system/` (system-wide) and `~/.config/systemd/user/` (per-user) can start services at boot or on a timer. A malicious unit is a clean, supported way to run code persistently.

### Shell profiles

Files such as `~/.bashrc`, `~/.bash_profile`, `~/.profile`, and `/etc/profile` run commands when a shell starts. A single appended line can launch a payload every time a user opens a terminal or logs in.

### SSH authorized keys

Adding an attacker's public key to `~/.ssh/authorized_keys` (or `/root/.ssh/authorized_keys`) grants passwordless remote access that survives password changes. This is identity persistence rather than autostart, but it is often the most valuable foothold.

### Other mechanisms

- `/etc/ld.so.preload` to inject a shared library into every process.
- Modified init scripts or `rc.local` on non-systemd systems.
- User-owned systemd user units and `systemd --user` timers.
- Package manager hooks, Git hooks, and application plugins.

## Linux auditing commands

```bash
# Requires: root for full visibility; read-only checks on Ubuntu 24.04
# 1. User and system cron entries
for u in $(cut -d: -f1 /etc/passwd); do
  crontab -l -u "$u" 2>/dev/null | sed "s/^/$u: /"
done
ls -la /etc/cron.d /etc/cron.hourly /etc/cron.daily 2>/dev/null

# 2. systemd units modified in the last 30 days
find /etc/systemd/system ~/.config/systemd/user -type f -mtime -30 2>/dev/null

# 3. Recently modified shell profiles
find /etc/profile /etc/profile.d /etc/bash.bashrc /home/*/.bashrc \
     /home/*/.profile /root/.bashrc -mtime -30 2>/dev/null

# 4. SSH authorized keys with ownership and timestamps
find /home /root -path '*/.ssh/authorized_keys' -exec ls -la {} \; 2>/dev/null

# 5. Preload library configuration
ls -la /etc/ld.so.preload 2>/dev/null && cat /etc/ld.so.preload
```

Line by line: the cron loop reads every account name from `/etc/passwd` and lists its crontab, prefixing the username; `2>/dev/null` hides errors for users without crontabs. `ls -la /etc/cron*` shows system schedules and periodic directories. The three `find` commands look for recently modified units and profiles, which is where a newly added persistence entry will appear; `-mtime -30` means "modified less than 30 days ago." The SSH `find` locates authorized-key files and prints their permissions and timestamps. The last check reveals `ld.so.preload`, whose presence is unusual and worth investigating.

Illustrative output:

```text
labuser: */15 * * * * /home/labuser/.local/bin/labupdate.sh
-rw-r--r-- 1 root root 312 Nov 10 09:12 /etc/systemd/system/lab-monitor.service
-rw------- 1 labuser labuser 402 Nov 20 16:45 /home/labuser/.ssh/authorized_keys
```

The cron entry and the new systemd unit deserve investigation: check the referenced scripts, their hashes, and the processes they spawn. A recently modified `authorized_keys` must be compared against the organisation's inventory of legitimate keys.

Errors: `crontab -l -u` requires root for other users; missing directories produce `find` warnings that are suppressed with `2>/dev/null`. Verify results by inspecting the actual files with `cat` and `systemctl status <unit>` or `systemctl cat <unit>`.

## Building a repeatable audit

Manual checks are useful for learning, but real detection compares current state with a known baseline. A practical audit script should:

1. Inventory autostart locations on both platforms and write them to a timestamped file.
2. Record hashes and modification times of each entry's target binary or script.
3. Compare with the previous run and report new or changed entries.
4. Flag entries pointing to user-writable directories, script interpreters with encoded arguments, or unsigned binaries.
5. Run with least privilege, and protect its output from the host it audits (forward it to the SIEM).

This is the same "collect, compare, alert" pattern used in [[Endpoint-Monitoring]]. Note that a rootkit may hide entries from a host-based audit; [[Rootkit-Detection]] covers that case.

## Common mistakes

- Assuming a signed binary is safe. Attackers sign malware with stolen or purchased certificates, and legitimate tools can be abused (living off the land).
- Looking only at Run keys. Services, tasks, WMI, and systemd are equally common and often more powerful.
- Deleting the persistence entry without finding the process it launched. The running malware remains active.
- Ignoring user-writable paths. Anything under `AppData`, `ProgramData`, `/home`, or `/tmp` deserves extra scrutiny.
- Treating all new entries as malicious. Software installation and updates create legitimate autostart entries; correlate with change records.

## Summary

Persistence detection is an inventory-and-diff problem. On Windows, audit Run keys, services, scheduled tasks, WMI subscriptions, and the less common helpers, using PowerShell CIM queries and Sysmon Events 11–13 and 19–21. On Linux, audit cron, systemd units, shell profiles, SSH keys, and preload configuration. Focus on entries that are new, point to user-writable paths, or use script interpreters, and always investigate the process behind the entry. Combine with baseline comparison and external log collection so a compromised host cannot hide its own configuration.

## References

- [MITRE ATT&CK: Boot or Logon Autostart Execution (T1547)](https://attack.mitre.org/techniques/T1547/) — MITRE, current. Accessed 2026-11-23.
- [MITRE ATT&CK: Scheduled Task/Job (T1053)](https://attack.mitre.org/techniques/T1053/) — MITRE, current. Accessed 2026-11-23.
- [MITRE ATT&CK: Event Triggered Execution: WMI Event Subscription (T1546.003)](https://attack.mitre.org/techniques/T1546/003/) — MITRE, current. Accessed 2026-11-23.
- [Sysinternals Autoruns](https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns) — Microsoft, current. Accessed 2026-11-23.
- [Sysmon - Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft, updated 2026-09-10. Accessed 2026-11-23.
- [systemd.unit(5) manual page](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html) — freedesktop.org, current. Accessed 2026-11-23.
- [crontab(5) manual page](https://man7.org/linux/man-pages/man5/crontab.5.html) — Linux man-pages project, current. Accessed 2026-11-23.
