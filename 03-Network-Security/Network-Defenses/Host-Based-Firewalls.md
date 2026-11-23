---
title: Host Based Firewalls
aliases:
  - Host Firewall
  - Local Firewall Implementation
tags:
  - network-security
  - firewalls
  - linux
  - windows
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Host Based Firewalls

> [!info]+ Key idea
>
> A host-based firewall runs on an individual machine and filters traffic to and from that machine. It protects the host even when the attacker is already inside the network, and it travels with laptops that leave the office.

## Why filter on the host

Network firewalls protect boundaries, but they cannot see traffic between two hosts on the same segment, and they cannot protect a laptop that is used in a hotel or home network. A host firewall fills those gaps. It is the last control before traffic reaches an application, which makes it valuable for containment.

Host firewalls are also useful for server hardening: a web server needs port 443 from the internet and port 22 from the management subnet, and nothing else. Even if the network firewall is misconfigured, the host firewall still enforces that narrow set. This is a concrete example of [[Network-Defense-in-Depth]].

The main downside is management. Thousands of hosts each need a correct policy, and a mistake on one machine can break an application or lock out remote access. Centralized management tools and configuration templates reduce this risk.

## What a host firewall controls

A host firewall usually operates at the network and transport layers:

- inbound traffic to local ports, scoped by source address;
- outbound traffic to remote addresses and ports;
- traffic to loopback and local services;
- per-application or per-process rules on some platforms.

On Linux, the kernel's netfilter framework provides the engine, configured through nftables (modern) or iptables (legacy). UFW is a simpler front end. On Windows, Defender Firewall with Advanced Security provides host filtering, configured through the graphical console or PowerShell.

## Architecture

```mermaid
flowchart LR
    NET["Network interface"]
    HF["Host firewall<br/>netfilter or Defender"]
    APP["Local application<br/>listening socket"]
    POL["Local policy rules"]
    MGT["Central management<br/>templates and monitoring"]

    NET --> HF
    POL --> HF
    MGT -->|"push policy"| POL
    HF -->|"allowed traffic"| APP
    HF -->|"denied traffic dropped"| LOG["Local log"]
```

The host firewall sits between the network stack and local applications. Policy may be configured locally or pushed from a management system. Denied traffic should be logged so that a central collector can see attempts against the host.

## Linux: UFW

UFW (Uncomplicated Firewall) is the simplest option on Ubuntu.

```bash
# Purpose: default-deny host policy with SSH and web (Ubuntu 24.04)
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.56.0/24 to any port 22 proto tcp comment 'lab SSH'
sudo ufw allow 443/tcp comment 'lab web service'
sudo ufw enable
sudo ufw status numbered
```

Explanation: the defaults deny inbound and allow outbound. The SSH rule is restricted to the management subnet. The web rule permits HTTPS from any source, appropriate for a DMZ host. `ufw status numbered` shows rule numbers, which you can use to delete a rule with `sudo ufw delete <number>`.

> [!warning]+ Access-affecting rule set
>
> Enabling UFW without an SSH rule from your current source will disconnect a remote session. Keep console access, snapshot the VM, and roll back with `sudo ufw disable`. Add your management subnet before enabling.

## Linux: nftables on a single host

For more control, nftables expresses the same policy directly:

```bash
# Purpose: host firewall with nftables (Ubuntu 24.04, nftables 1.0.x)
sudo nft add table inet hostfw
sudo nft add chain inet hostfw input '{ type filter hook input priority 0; policy drop; }'
sudo nft add chain inet hostfw output '{ type filter hook output priority 0; policy accept; }'
sudo nft add rule inet hostfw input ct state established,related accept
sudo nft add rule inet hostfw input iif lo accept
sudo nft add rule inet hostfw input ip saddr 192.168.56.0/24 tcp dport 22 ct state new accept
sudo nft add rule inet hostfw input tcp dport 443 ct state new accept
sudo nft list ruleset
```

The input chain is default drop; output is default accept. Established traffic and loopback are allowed, then SSH from management and HTTPS from anywhere. `nft list ruleset` verifies the configuration. Rollback: `sudo nft delete table inet hostfw`. Do not run UFW and a custom nftables policy simultaneously without understanding how they interact; they both write to the same kernel framework.

## Windows: Defender Firewall with PowerShell

Windows Defender Firewall is stateful by default and supports rich rules.

```powershell
# Purpose: host firewall rules for a lab web server (Windows Server 2022)
New-NetFirewallRule -DisplayName "Lab Web HTTPS" `
  -Direction Inbound -Protocol TCP -LocalPort 443 -Action Allow
New-NetFirewallRule -DisplayName "Lab SSH from Mgmt" `
  -Direction Inbound -Protocol TCP -LocalPort 22 `
  -RemoteAddress 192.168.56.0/24 -Action Allow
Get-NetFirewallRule | Where-Object { $_.DisplayName -like "Lab*" } |
  Select-Object DisplayName,Enabled,Direction,Action
```

`New-NetFirewallRule` creates inbound rules; the SSH rule is scoped to the management subnet. `Get-NetFirewallRule` lists them with their state. To see which profiles (Domain, Private, Public) a rule applies to, add `Get-NetFirewallRule -DisplayName "Lab Web HTTPS" | Format-List *Profile*`. Rollback: `Remove-NetFirewallRule -DisplayName "Lab Web HTTPS"` for each rule.

> [!warning]+ Access-affecting rule set
>
> Creating a broad block rule or disabling the wrong firewall profile can cut off remote administration. Keep console access or an out-of-band management path, and roll back by removing the rule or restoring the previous profile settings.

## Verification with test traffic

Test both allowed and denied flows from lab hosts:

| Test | From | To | Expected |
|---|---|---|---|
| SSH from management | `192.168.56.10` | host port 22 | success |
| SSH from other subnet | `10.0.0.50` | host port 22 | refused or timeout |
| HTTPS from anywhere | lab client | host port 443 | success |
| Unused port | lab client | host port 8080 | refused |

Confirm results with connection tools and local logs. On Linux, `sudo nft list ruleset` and connection attempts with `nc -vz -w 3 <host> <port>` suffice. On Windows, review the Firewall log under Windows Defender Firewall monitoring, or enable logging for dropped packets.

## Attack surface and limitations

- A compromised host with administrative rights can disable its own firewall; host firewalls assume the operating system is trustworthy.
- Local rules can drift from the standard, so audits matter. [[Firewall-Auditing]] covers review techniques.
- Host firewalls do not protect against attacks that use allowed ports, such as malicious HTTP requests; the application must be secured too.
- Laptops on untrusted networks benefit most, but their rules must adapt to different locations, which is why operating systems use network profiles.
- Outbound filtering on hosts can improve containment but often breaks legitimate software; plan carefully.

## Comparison with network firewalls

| Aspect | Host-based | Network-based |
|---|---|---|
| Scope | One host | Many hosts at a boundary |
| Sees same-segment traffic | Yes | No |
| Moves with laptop | Yes | No |
| Management effort | High per host | Centralized |
| Failure impact | One host | Many hosts |

Use both together, as described in [[Network-Based-Firewalls]] and [[Network-Defense-in-Depth]].

## Enterprise practice

Enterprises manage host firewalls through endpoint management platforms that push standard policies and report compliance. Rules are expressed by role: "web server", "domain member", "developer laptop". Regular audits compare the running rules with the approved baseline. The [[Firewall-Auditing]] note explains how to inspect rules on each platform.

## Verification checklist

1. Confirm the host firewall is enabled on the expected network profile.
2. Confirm only required ports are reachable from appropriate sources.
3. Confirm allowed services still work after enabling the policy.
4. Confirm dropped packets are logged where possible.
5. Confirm rollback works and restores access.

## References

- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, September 2009. Accessed 2026-11-23.
- [Ubuntu Server Guide: Firewall](https://documentation.ubuntu.com/server/how-to/security/firewall/) — Canonical, current. Accessed 2026-11-23.
- [nftables Wiki: Quick Start](https://wiki.nftables.org/wiki-nftables/index.php/Quick_start/nftables_examples) — nftables project, current. Accessed 2026-11-23.
- [Microsoft Learn: New-NetFirewallRule](https://learn.microsoft.com/en-us/powershell/module/netsecurity/new-netfirewallrule) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Get-NetFirewallRule](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallrule) — Microsoft, current. Accessed 2026-11-23.
- [iptables Manual](https://www.man7.org/linux/man-pages/man8/iptables.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
