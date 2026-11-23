---
title: Network Time Synchronization
aliases:
  - Time Synchronization
  - NTP Services
tags:
  - networking
  - network-services
  - ntp
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Network Time Synchronization

Computers keep time with their own hardware clocks, but those clocks drift. Left alone, a machine's clock can gain or lose seconds, minutes, or more over weeks. A time service corrects that drift by distributing an accurate reference across the network.

> [!info]+ Key idea
>
> Time synchronization is a network service that keeps device clocks aligned using a hierarchy of servers. Almost every security mechanism that involves timestamps, logs, certificates, or authentication depends on it. [[NTP]] explains the protocol; this note explains how the service is deployed, configured, checked, and secured.

## Why Synchronized Time Matters

Accurate time is easy to overlook until it is wrong. Many systems assume that clocks agree.

- Logs and forensics: when an incident spans many machines, investigators order events by timestamp. If clocks differ, the timeline is unreliable and an attack path cannot be reconstructed. This connects directly to the Digital Forensics domain.
- Certificates and TLS: certificates are valid only between a start and end time. A client whose clock is far off may reject a valid certificate or accept the wrong one, causing failures that look mysterious.
- Kerberos and directory authentication: Kerberos tickets include timestamps and require clocks to be within a small tolerance, often about five minutes. A machine outside that window cannot authenticate, which is why time problems commonly break domain logins.
- Financial and regulatory records: transaction records must carry trustworthy timestamps, and many regulations require synchronized time sources.
- Scheduled tasks and coordination: backups, jobs, and distributed systems rely on a shared notion of time.

> [!warning]+ Wrong time is a security problem
>
> An attacker who can change a system's clock can interfere with log evidence, expire or extend the apparent lifetime of credentials, and disrupt authentication. That is why time sources must be protected, not merely configured.

## The NTP Service Hierarchy

The Network Time Protocol organizes time sources into levels called strata. The term is defined in the protocol note [[NTP]]; the service view is about how the hierarchy is arranged.

- Stratum 0: reference clocks themselves, such as atomic clocks or GPS receivers. These are not network servers; they are devices connected to servers.
- Stratum 1: servers directly connected to a stratum 0 reference clock. They are the most accurate network time sources.
- Stratum 2: servers that synchronize with stratum 1 servers. Strata continue upward, with higher numbers indicating more hops from the reference.
- Stratum 16: convention indicates an unsynchronized device.

Clients synchronize with a server at a higher stratum number than their own. The hierarchy prevents loops and gives a measure of how far a clock is from the reference. Stratum is not the same as accuracy in every case, but it is a useful indicator of distance from the source.

In a typical organization, a small number of internal time servers synchronize with external sources and then serve all other devices. This gives one controlled point for firewall rules and monitoring, and it lets internal devices keep consistent time even if the external link is briefly unavailable.

## pool.ntp.org

pool.ntp.org is a large, volunteer-run cluster of time servers used by millions of systems. Instead of relying on one address, a client uses a pool name such as `pool.ntp.org` or a regional name such as `0.pool.ntp.org`, `1.pool.ntp.org`, and so on. DNS returns several servers, and the client can synchronize with multiple sources for robustness.

Using a pool spreads load across many volunteers and provides redundancy. For a production environment, it is common to combine a pool with a few reliable dedicated sources, such as a local reference clock or a provider's time service. When using any external service, follow its usage guidelines; large organizations should consider joining the pool or running their own stratum sources rather than placing heavy load on a public volunteer service.

## Configuration Examples

The commands below are for systems you administer. They make configuration changes on the local machine only. Verify the result with the status commands shown afterward.

### Linux with chrony

chrony is a modern NTP implementation common on Linux distributions. Its main configuration file is typically `/etc/chrony.conf`. A minimal set of time sources looks like this:

```text
pool pool.ntp.org iburst
driftfile /var/lib/chrony/chrony.drift
```

Explanation:

- `pool pool.ntp.org iburst` uses the public pool as a source. The `iburst` option sends a burst of initial packets so the clock synchronizes quickly at startup.
- `driftfile` tells chrony where to record the measured rate at which the local clock gains or loses time, so it can compensate after a restart.

Start or enable the service:

```bash
sudo systemctl enable --now chronyd
```

`systemctl enable --now` both enables the service at boot and starts it immediately. On some distributions the service is named `chrony` rather than `chronyd`; check your system if the name is not found.

Check synchronization status:

```bash
chronyc tracking
chronyc sources -v
```

`chronyc tracking` shows the current reference, the system time offset, the last offset, the frequency (drift), and the leap status. `chronyc sources -v` lists the configured sources with their state, stratum, and measured offset. A leading asterisk in the source list indicates the source currently selected as the reference. Expected result: the system reports a small offset and a synchronized leap status after a few minutes.

### Linux with systemd-timesyncd

Many distributions use the simpler systemd-timesyncd by default. Enable it with:

```bash
sudo timedatectl set-ntp true
```

This enables network time synchronization through the systemd service. Check the result with:

```bash
timedatectl status
timedatectl timesync-status
```

`timedatectl status` reports whether network time synchronization is active. `timedatectl timesync-status` shows the selected server, stratum, and offset on newer systemd versions. The server list can be configured in `/etc/systemd/timesyncd.conf` under the `[Time]` section with a `NTP=` line. Expected result: "System clock synchronized: yes" after a short period.

### Windows Time Service

Windows uses the Windows Time service (W32Time). To configure a manual peer and query status, run these in an elevated PowerShell or Command Prompt:

```powershell
w32tm /config /manualpeerlist:"pool.ntp.org,0x8" /syncfromflags:manual /update
Restart-Service w32time
w32tm /query /status
w32tm /query /peers
```

Explanation of each command:

- `w32tm /config` changes the time service configuration.
- `/manualpeerlist:"pool.ntp.org,0x8"` sets the peer. The `0x8` flag tells Windows to use the peer in both directions in a way suitable for syncing; other flags exist, and `0x8` is the commonly used client flag for NTP.
- `/syncfromflags:manual` makes the service synchronize from the manual peer list.
- `/update` applies the changes without requiring a reboot.
- `Restart-Service w32time` restarts the service so the new configuration takes effect. In Command Prompt the equivalent is `net stop w32time` followed by `net start w32time`.
- `w32tm /query /status` shows the current source, stratum, and last successful synchronization time.
- `w32tm /query /peers` lists the configured peers and their state.

Expected result: status reports a source and a recent successful sync time. A common error is a firewall blocking UDP 123, which leaves the last sync time old or absent.

## Stratum, Drift, and Verification

Two ideas matter when checking a time service.

Stratum tells you how far the source is from a reference clock. A server reporting a stratum that is unexpectedly high, or rising over time, may have lost its upstream source and be falling back to a less reliable one.

Drift is the rate at which a clock gains or loses time, usually expressed in parts per million. A stable system has a small, relatively constant drift that the daemon learns and corrects. A sudden change in drift can indicate a hardware problem or a virtual machine being suspended and resumed.

Verification should include:

- Confirming the daemon is running and enabled at boot.
- Reading tracking or status output for offset and stratum.
- Checking that more than one source is available.
- Monitoring for alerts when the offset grows beyond a threshold.
- Testing after a reboot, since synchronization should recover automatically.

In virtual machines, timekeeping can be affected by the hypervisor. Many hypervisors offer a paravirtualized clock or host synchronization; using one source consistently avoids two mechanisms fighting over the clock.

## Security

### Time Spoofing

If an attacker can influence a time source, they can shift a victim's clock. Because NTP traditionally has weak built-in authentication, an attacker who can spoof packets may be able to move a client's time, affecting logs, certificate validation, and authentication. Protecting the path to time sources and using authenticated time where possible reduces this risk.

### Authenticated NTP

Network Time Security (NTS), defined in RFC 8915, adds cryptographic protection to NTP. It uses a key-establishment phase over TLS on TCP port 4460 and authenticates the NTP exchanges that follow on UDP 123, while avoiding per-client state on servers. chrony supports NTS with an `nts` option on a server line. Older mechanisms such as symmetric keys and Autokey exist but are less widely used; Autokey in particular has known weaknesses and should not be relied on.

For internal networks, a simpler approach is to run your own controlled time servers and restrict which clients can reach external sources, reducing exposure without requiring cryptographic time.

### Firewalling UDP 123

NTP uses UDP port 123. Internal clients only need to reach their internal time servers; those servers need to reach upstream sources. Firewalls should:

- Permit internal clients to reach the designated time servers.
- Permit the time servers to reach approved external sources.
- Block unsolicited NTP from the internet to internal devices that should not be time sources.
- Rate limit or restrict NTP service on public-facing devices.

> [!warning]+ NTP amplification
>
> Historically, some NTP server implementations answered small queries with large responses, making them useful for amplified denial-of-service attacks. The `monlist` feature of older ntpd versions was a well-known example. Keep NTP software updated, disable or restrict monitoring features, and do not expose an open time server to the internet unnecessarily. This misconfiguration is listed in [[Common-Network-Service-Misconfigurations]].

## Summary

Time synchronization is a foundational service: logs, certificates, Kerberos, forensics, and financial records all assume clocks agree. NTP arranges sources in strata from reference clocks downward, and pool.ntp.org provides a distributed public source. chrony, systemd-timesyncd, and Windows Time each offer configuration and status commands that let you verify offset, stratum, and drift. Security requires protecting time sources against spoofing, considering authenticated NTP with NTS, and firewalling UDP 123 while avoiding amplification exposure. The final note of this module catalogues these and other service misconfigurations together.

## References

- [RFC 5905: Network Time Protocol Version 4](https://www.rfc-editor.org/rfc/rfc5905)
- [RFC 8915: Network Time Security for the Network Time Protocol](https://www.rfc-editor.org/rfc/rfc8915)
- [chrony documentation](https://chrony-project.org/documentation.html)
- [systemd-timesyncd documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd-timesyncd.service.html)
- [Microsoft Learn: Windows Time Service Tools and Settings](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings)
- [pool.ntp.org: How to use the pool](https://www.ntppool.org/en/use.html)
