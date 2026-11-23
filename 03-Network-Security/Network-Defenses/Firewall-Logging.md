---
title: Firewall Logging
aliases:
  - Firewall Log Management
  - Firewall Event Logging
tags:
  - network-security
  - firewalls
  - logging
  - monitoring
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Firewall Logging

> [!info]+ Key idea
>
> Firewall logging records what the firewall saw and decided. Good logs turn a policy into evidence: they support incident investigation, rule tuning, and audits. Logs that are too noisy, unstructured, or unreadable provide no value.

## Why log

A firewall that silently drops traffic hides both attacks and mistakes. Logging serves four purposes:

- detection, by revealing scans, denied inbound attempts, and unusual outbound destinations;
- investigation, by showing what a host did before and during an incident;
- tuning, by showing which rules are never used and which legitimate flows are being blocked;
- compliance, by providing an audit trail of policy enforcement.

NIST SP 800-41 Rev. 1 emphasises that firewall logs are a critical part of management and that log review must be built into operations.

## What to log

Useful firewall log entries contain:

- timestamp with timezone;
- device and interface;
- rule identifier or name;
- source and destination address and port;
- protocol;
- action (allow or deny);
- direction;
- connection state where relevant;
- NAT translation, if the platform records it;
- bytes or packets, for long connections.

Logging every allowed packet is usually excessive and can fill disks. A common balance is to log all denies, log the start and end of allowed connections rather than every packet, and log administrative changes. Some platforms let you log only the first packet of a connection or sample traffic.

> [!important]+ Log the decision, not just the packet
>
> A record that says "packet dropped" is less useful than one that says "rule 12 dropped packet from 10.0.0.50 to 10.0.30.25 port 3389". Include the rule identifier so you can trace the decision back to policy.

## Logging on each platform

### nftables

The `log` statement records matching packets.

```bash
# Purpose: log denied traffic with a prefix (Ubuntu 24.04, nftables 1.0.x)
sudo nft add table inet filter
sudo nft add chain inet filter input '{ type filter hook input priority 0; policy drop; }'
sudo nft add rule inet filter input ct state established,related accept
sudo nft add rule inet filter input ip saddr 192.168.56.0/24 tcp dport 22 ct state new accept
sudo nft add rule inet filter input log prefix "fw-input-drop " drop
```

`log prefix` adds a recognizable string to kernel log messages. If you add a rule with `log` before the allow, you will log allowed traffic too, so place it last. View logs with `sudo dmesg -w` or `sudo journalctl -k -f`. Example output (illustrative, nftables 1.0.x):

```text
[1234.567] fw-input-drop IN=eth0 OUT= MAC=... SRC=203.0.113.99 DST=10.0.0.5 \
  LEN=60 TOS=0x00 TTL=54 ID=1234 PROTO=TCP SPT=45678 DPT=22 SYN
```

The prefix makes the line easy to filter. For structured logging to a collector, use `nft` with the `log` statement options for group and snaplen, and forward kernel logs via rsyslog or systemd-journal-upload. Rollback: `sudo nft delete table inet filter`.

### iptables

The LOG target writes to the kernel log and then continues evaluation, so you often follow it with DROP.

```bash
# Purpose: log then drop denied input (Ubuntu 24.04)
sudo iptables -A INPUT -p tcp --dport 22 -s 203.0.113.0/24 \
  -m limit --limit 5/min -j LOG --log-prefix "fw-ssh-deny " --log-level 4
sudo iptables -A INPUT -p tcp --dport 22 -s 203.0.113.0/24 -j DROP
```

The `-m limit --limit 5/min` module prevents log flooding, which is important during a scan or flood. `--log-prefix` tags the message. Without the limit, an attack can fill the disk with logs, turning a probing attempt into an outage. Verify with `journalctl -k | grep fw-ssh-deny`. Rollback: delete the rules by line number with `iptables -D INPUT <line>`.

### UFW

UFW logs to the system log with a `UFW BLOCK` prefix when logging is enabled.

```bash
# Purpose: enable UFW logging (Ubuntu 24.04)
sudo ufw logging on
sudo ufw logging medium
sudo tail -f /var/log/ufw.log
```

Levels are low, medium, high, and full; higher levels log more traffic. `medium` logs denied packets at a manageable rate. Verify by generating a denied connection and watching the log. Rollback: `sudo ufw logging off`.

### Windows Defender Firewall

PowerShell can enable logging for dropped and allowed packets.

```powershell
# Purpose: enable firewall logging on a lab host (Windows Server 2022)
Set-NetFirewallProfile -Profile Domain,Private `
  -LogFileName "%systemroot%\System32\LogFiles\Firewall\pfirewall.log" `
  -LogMaxSizeKilobytes 32768 -LogAllowed True -LogBlocked True
Get-NetFirewallProfile -Profile Domain,Private |
  Select-Object Name,LogBlocked,LogAllowed,LogFileName
```

`LogBlocked True` records dropped packets; `LogAllowed True` records allowed ones. `LogMaxSizeKilobytes` bounds disk use. Verify with a denied connection and inspect the log file. Rollback: set `LogBlocked` and `LogAllowed` back to False.

### pfSense

pfSense logs firewall events by default, visible under Status > System Logs > Firewall. Each entry includes interface, rule description, source, destination, and action. You can enable logging per rule and forward logs to a remote syslog server under Status > System Logs > Settings. Because pfSense is stateful, a blocked packet usually means no state entry matched, which is a useful diagnostic clue.

## Log volume and rate limiting

Uncontrolled logging is a real failure mode. A port scan can generate thousands of entries per minute. Mitigations include:

- rate limiting log rules, as with iptables `-m limit`;
- logging only the first packet of a connection where supported;
- logging denies but not routine allows;
- setting a maximum log file size and rotation policy;
- forwarding logs off the device so local disk cannot fill;
- aggregating and deduplicating in a SIEM.

## Structured logging and centralization

For enterprise use, logs should be structured and centralized. The usual pipeline is:

```mermaid
flowchart LR
    FW["Firewall"]
    SYS["Local syslog / journal"]
    FWD["Log forwarder"]
    SIEM["Central SIEM"]
    ALERT["Correlation rules"]

    FW --> SYS
    SYS --> FWD
    FWD --> SIEM
    SIEM --> ALERT
```

The firewall writes locally, a forwarder ships events to a central system, and correlation rules generate alerts. Centralization matters because a compromised host or firewall may have its local logs erased. Keeping a copy elsewhere preserves evidence.

## Detection use cases

Firewall logs support concrete detections:

- repeated denied connections to one port from one source: port scan;
- denied traffic from internal hosts to external high ports: possible C2 or scanning;
- allowed outbound connections to unusual countries: possible exfiltration;
- a sudden spike in denies after a rule change: misconfiguration;
- denied traffic to a management port from a user subnet: containment working.

These detections become detection engineering rules in the IDS/IPS and monitoring sections of this module. [[Firewall-Auditing]] uses the same data to review policy quality.

## Privacy and legal considerations

Logs can contain personal data such as IP addresses associated with individuals. Define retention periods, restrict access, and document the purpose. In many jurisdictions, logging employee traffic requires notice and policy coverage. Log the minimum needed for security, and protect log stores with access control and integrity monitoring.

## Verification checklist

1. Generate a denied connection and confirm a log entry appears.
2. Confirm the entry includes timestamp, rule, addresses, ports, and action.
3. Confirm rate limiting prevents flooding during a burst of denied traffic.
4. Confirm logs reach the central collector.
5. Confirm log rotation prevents disk exhaustion.

## References

- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, September 2009. Accessed 2026-11-23.
- [nftables Manual](https://www.man7.org/linux/man-pages/man8/nft.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [iptables Manual](https://www.man7.org/linux/man-pages/man8/iptables.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Ubuntu Server Guide: Firewall](https://documentation.ubuntu.com/server/how-to/security/firewall/) — Canonical, current. Accessed 2026-11-23.
- [Microsoft Learn: Set-NetFirewallProfile](https://learn.microsoft.com/en-us/powershell/module/netsecurity/set-netfirewallprofile) — Microsoft, current. Accessed 2026-11-23.
- [pfSense Documentation: Firewall Logs](https://docs.netgate.com/pfsense/en/latest/monitoring/logs/firewall.html) — Netgate, current. Accessed 2026-11-23.
