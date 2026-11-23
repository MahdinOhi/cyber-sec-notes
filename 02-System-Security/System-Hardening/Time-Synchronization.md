---
title: Time Synchronization
aliases:
  - NTP Hardening
  - System Clock Security
  - Chrony and w32tm
tags:
  - system-security
  - hardening
  - logging
  - ntp
  - linux
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Time Synchronization

> [!info]+ Key idea
>
> Accurate time is a security control, not just a convenience. Logs from different hosts can only be correlated if their clocks agree, certificates are only valid within their time window, and authentication protocols reject tickets outside an acceptable skew. Hardening time synchronisation means using a trusted source, an authenticated or otherwise protected path where possible, monitoring drift, and keeping the service resilient.

## Why time matters for security

Consider an incident that spans a firewall, a Linux server, a Windows domain controller, and an endpoint. Each records events locally. If the clocks differ by minutes or hours, an investigator cannot reconstruct the order of events, and an attacker can exploit the confusion to hide the sequence. Correlating logs across hosts is impossible without a common time reference; this is why [[Logging-and-Auditing]] depends on this note.

Time also affects security mechanisms directly:

- X.509 certificates have a validity period. A host whose clock is wrong may reject a valid certificate or accept one that has expired. The configuration side is covered in Module 3's [[Certificate-Management]] and the networking domain's TLS notes.
- Kerberos and similar ticket systems reject authentication requests outside a small time skew, typically five minutes. A drifting clock can deny users access or, in a domain, break trust relationships.
- Log-based detection rules that look for sequences of events fail when timestamps are inconsistent.
- Backup retention, audit record freshness, and legal evidence all rely on defensible timestamps.

> [!warning]+ Time changes can affect authentication
>
> Forcing a large clock correction on a domain-joined host can break Kerberos authentication and cause logins to fail. Prefer gradual slewing over stepping for large offsets, and change time-source configuration in a lab first. Keep an administrative session available for rollback.

## How network time works

The Network Time Protocol (NTP) synchronises clocks over a network using a hierarchy of strata. Stratum 0 devices are reference clocks such as atomic clocks or GPS receivers. A stratum 1 server is directly connected to a stratum 0 device; a stratum 2 server synchronises to stratum 1, and so on. A client chooses among several servers and uses algorithms to filter network delay and jitter.

Key concepts:

- Offset is the difference between the local clock and the reference.
- Drift is the rate at which the local clock gains or loses time.
- Slew adjusts the clock gradually; step jumps immediately. Slewing is safer for security protocols because it avoids discontinuous time.
- Authentication: NTP can use symmetric keys or Network Time Security (NTS) to authenticate the time source, preventing an attacker from feeding false time.
- Multiple sources provide resilience: a client with three or more sources can detect a faulty one.

An attacker who can control a host's time source can cause certificate validation failures, break log ordering, or manipulate time-based security decisions. That is why the choice of time source is a hardening decision.

## Linux: `timedatectl`

On systemd-based Linux, `timedatectl` is the primary interface for clock and time-zone settings.

```bash
# Syntax: timedatectl [OPTIONS] COMMAND
# Purpose: query and configure system time settings. Privileges: root for changes.
timedatectl status

# Enable automatic synchronisation:
sudo timedatectl set-ntp true

# Set the time zone:
sudo timedatectl set-timezone UTC

# Disable NTP before setting the clock manually (rarely needed):
sudo timedatectl set-ntp false
sudo timedatectl set-time '2026-11-23 09:30:00'
```

Illustrative output:

```text
# Example output on Ubuntu 24.04 (illustrative)
               Local time: Mon 2026-11-23 09:32:11 UTC
           Universal time: Mon 2026-11-23 09:32:11 UTC
                 RTC time: Mon 2026-11-23 09:32:10
                Time zone: UTC (UTC, +0000)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
```

Interpretation: `System clock synchronized: yes` means the time daemon reports successful sync; `NTP service: active` means the service is running. `RTC in local TZ: no` is the recommended setting because it avoids ambiguity during daylight-saving changes; keeping hardware clock in UTC is simpler.

Possible errors: `Failed to set time: Automatic time synchronization is enabled` means NTP must be disabled before a manual set. Verification: re-run `timedatectl status` and `timedatectl timesync-status` to see the current source and offset.

## Linux: chrony

chrony is a modern NTP implementation that performs well on machines that are not always online, such as laptops and VMs. It consists of `chronyd` (the daemon) and `chronyc` (the control tool). Many current distributions use it by default.

```bash
# Purpose: install and check chrony on Ubuntu. Root required.
sudo apt install chrony
sudo systemctl enable --now chrony

chronyc tracking          # current time source, offset, and drift
chronyc sources -v        # configured sources and their state
chronyc sourcestats       # offset and frequency statistics
```

Configuration lives in `/etc/chrony/chrony.conf` (Debian/Ubuntu) or `/etc/chrony.conf` (RHEL family). Important directives:

```text
# /etc/chrony/chrony.conf (illustrative lab example)
pool 0.ubuntu.pool.ntp.org iburst
pool 1.ubuntu.pool.ntp.org iburst
driftfile /var/lib/chrony/chrony.drift
makestep 1.0 3
rtcsync
logdir /var/log/chrony
```

- `pool` specifies a pool of servers; `iburst` sends a burst of packets at start for faster synchronisation.
- `driftfile` stores the measured clock drift so the daemon can compensate after a restart.
- `makestep 1.0 3` allows a step if the offset exceeds one second during the first three updates, then uses slewing only.
- `rtcsync` periodically syncs the hardware clock.
- For an internal lab, replace public pool addresses with a local time server, for example `server 192.168.56.50 iburst`, so the lab does not depend on internet access.

Illustrative `chronyc tracking` output:

```text
# Example output on Ubuntu 24.04 (illustrative)
Reference ID    : 0A000032 (192.168.56.50)
Stratum         : 3
Ref time (UTC)  : Mon Nov 23 09:31:59 2026
System time     : 0.000034123 seconds slow of NTP time
Last offset     : -0.000012004 seconds
Frequency       : 12.345 ppm slow
Leap status     : Normal
```

Possible errors: `chronyc: command not found` means the client is not installed; sources marked with `^` or `?` in `chronyc sources` have not been selected, often due to firewall blocking UDP port 123. Verification: the selected source is marked with `*`, and `System time` offset is small.

chrony supports NTS authentication using `ntsserver` directives and keys stored securely; this is a hardening option where supported. The exact syntax varies by version, so verify against the installed documentation before deploying.

## NTPsec

NTPsec is a security-focused fork of the reference NTP implementation. It was created after a series of vulnerabilities in the legacy NTP code, with goals including a smaller codebase, safer defaults, and removal of obsolete features. It is available in some distributions as `ntpsec`.

```bash
# Purpose: check whether NTPsec is installed and its status (Debian/Ubuntu package name).
dpkg -l | grep ntpsec
systemctl status ntpsec
```

Configuration uses files such as `/etc/ntpsec/ntp.conf`. The commands `ntpq -p` (peer status) and `ntpd -gq` style one-shot syncing are familiar from legacy NTP, but NTPsec has changed some tooling, so check the installed version's documentation. The hardening decision is not which implementation to prefer universally, but to run a maintained implementation, restrict who can query or modify the daemon, and avoid the unauthenticated `mode 6` and `mode 7` control packets that were historically abused for amplification attacks.

> [!note]+ Implementation choice
>
> Ubuntu commonly ships chrony, while some other distributions use systemd-timesyncd or NTPsec. The commands differ, but the requirements are the same: a trusted source, monitored offset, restricted control interface, and resilient configuration. Check which daemon is active with `timedatectl` or `systemctl status` before editing configuration.

## Windows: `w32tm` and domain time

Windows uses the Windows Time service (`W32Time`). In a domain, clients synchronise with domain controllers, and the domain controller with a reliable source; this hierarchy matters because Kerberos depends on it.

```cmd
:: Purpose: display Windows Time configuration and status.
:: Privileges: administrator for changes; reading is generally allowed.
w32tm /query /status
w32tm /query /configuration
w32tm /query /peers
```

Illustrative output:

```text
# Example output on Windows Server 2022 (illustrative)
Leap Indicator: 0(no warning)
Stratum: 4 (secondary reference - syncd by (S)NTP)
Precision: -23 (119.209ns per tick)
Root Delay: 0.045s
ReferenceId: 0x0A003632 (source IP: 10.0.54.50)
Last Successful Sync Time: 11/23/2026 9:30:00 AM
Source: time.lab.internal
Poll Interval: 10 (1024s)
```

Configure a lab source and resynchronise:

```cmd
:: WARNING: confirm the source address before applying. Run elevated.
w32tm /config /manualpeerlist:"192.168.56.50,0x8" /syncfromflags:manual /reliable:yes /update
net stop w32time && net start w32time
w32tm /resync
```

Explanation: `/manualpeerlist` names the source and `0x8` marks it as a peer rather than a broadcast mode; `/syncfromflags:manual` uses that list; `/reliable:yes` marks this host as a reliable source for others, which should only be set on a genuine time server; `/update` applies changes to the registry and notifies the service. `w32tm /resync` forces an immediate synchronisation.

Possible errors: "Access is denied" without elevation; "The service has not been started" means start W32Time first; a large offset may prevent resync until the clock is stepped with appropriate flags. Verification: `w32tm /query /status` should show a recent successful sync and a reasonable stratum. Group Policy can enforce time settings across a domain; see [[Secure-System-Baselines]].

PowerShell can read the service state:

```powershell
Get-Service W32Time | Select-Object Name, Status, StartType
```

## Hardening decisions and monitoring

A time-synchronisation baseline should specify:

- The approved source or pool, preferably internal and redundant.
- Whether authentication (NTS or symmetric keys) is required.
- The maximum acceptable offset, so drift triggers an alert.
- Who may change the configuration, enforced with file permissions and privileged-account controls.
- How time is monitored, through `chronyc tracking`, `timedatectl timesync-status`, or `w32tm /query /status`, and through alerts on the time service stopping.

Monitoring matters because a silently drifting host still appears healthy until an authentication failure or an unusable log. Alerting on loss of synchronisation is a small, high-value control.

## Security analysis and common mistakes

The main threat is manipulation or loss of time. An attacker with network access can spoof NTP responses if authentication is absent, making a host accept an expired certificate or misorder logs. Loss of time source can also be caused by misconfigured firewalls blocking UDP 123.

Common mistakes:

- Using a single public pool address with no internal fallback.
- Blocking UDP 123 at the host firewall while wondering why the clock drifts; see [[Firewall-Configuration]].
- Setting the clock manually with a large step on a domain member, breaking Kerberos temporarily.
- Confusing local time and UTC for the hardware clock.
- Not monitoring the time service, so drift persists unnoticed.
- Assuming time synchronisation is only an operations concern and omitting it from the security baseline.

## Advanced considerations

Virtual machines add complexity: hypervisors may also synchronise guest clocks, and two mechanisms fighting each other can cause instability. Choose one authoritative mechanism per host. Containers usually inherit the host clock and should not run their own time daemon. High-security environments use dedicated time appliances, GPS disciplined clocks, or PTP (Precision Time Protocol) where sub-millisecond accuracy is needed.

## Summary

Accurate time underpins log correlation, certificate validity, and ticket-based authentication. Use `timedatectl` to manage the systemd view, chrony or NTPsec on Linux, and `w32tm` on Windows, with trusted and preferably redundant sources. Monitor offset and synchronisation status as security signals, and include time configuration in the baseline.

## References

- [timedatectl(1) manual page](https://www.freedesktop.org/software/systemd/man/latest/timedatectl.html) — freedesktop.org, current. Accessed 2026-11-23.
- [chrony documentation](https://chrony-project.org/documentation.html) — chrony project, current. Accessed 2026-11-23.
- [NTPsec documentation](https://docs.ntpsec.org/) — NTPsec project, current. Accessed 2026-11-23.
- [Windows Time Service Tools and Settings](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings) — Microsoft Learn, current. Accessed 2026-11-23.
- [RFC 5905: Network Time Protocol Version 4](https://www.rfc-editor.org/rfc/rfc5905) — IETF, 2010. Accessed 2026-11-23.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://doi.org/10.6028/NIST.SP.800-92) — NIST, 2006. Accessed 2026-11-23.
