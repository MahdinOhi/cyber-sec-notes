---
title: Default Deny Policies
aliases:
  - Default Deny Firewall Policy
  - Implicit Deny Posture
tags:
  - network-security
  - firewalls
  - policy
  - least-privilege
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Default Deny Policies

> [!info]+ Key idea
>
> A default-deny policy blocks all traffic unless a rule explicitly permits it. It turns a firewall into an allowlist, so the permitted set is visible, reviewable, and limited to what the organization actually needs.

## Default deny versus default allow

A firewall must decide what to do with a packet that matches no rule. Two postures are possible.

- Default allow (implicit permit): everything not explicitly denied is permitted. New services, new ports, and new vulnerabilities are allowed by default. This is convenient during setup and unsafe in production.
- Default deny (implicit deny): everything not explicitly permitted is blocked. The allowed set is exactly the rules you wrote. This is the recommended posture in NIST SP 800-41 Rev. 1 and throughout this module.

The difference is dramatic. On a default-allow firewall, an administrator who forgets a deny rule leaves a service exposed. On a default-deny firewall, an administrator who forgets an allow rule causes a service to fail, which is noticed and fixed. Failure that causes an outage is safer than failure that causes a breach.

## How default deny is expressed

Different platforms implement the same idea differently.

| Platform | Default deny mechanism |
|---|---|
| iptables | Chain policy `DROP` with `-P` |
| nftables | Chain declaration `policy drop` |
| UFW | `ufw default deny incoming` |
| Windows Defender | Block all inbound rule plus explicit allows, or firewall profile defaults |
| Cisco IOS ACL | Implicit deny at the end of every ACL |
| pfSense | Implicit deny at the bottom of the rule list |

In all cases the principle is the same: unmatched traffic is dropped. Some platforms log implicit denials; many do not, which is why an explicit log rule at the bottom can be useful.

## Building a default-deny policy safely

The safest sequence is:

1. Start with a working policy and console access.
2. Add explicit allow rules for required traffic, including management.
3. Test the allows while the old policy is still permissive.
4. Switch the default to deny.
5. Test allowed and denied traffic again.
6. Verify rollback.

Switching the default before adding the allows is the classic mistake that locks administrators out. The warnings in this note repeat because the consequence is immediate loss of access.

## Before and after: iptables

```bash
# BEFORE: default allow
sudo iptables -P INPUT ACCEPT
sudo iptables -P FORWARD ACCEPT
sudo iptables -P OUTPUT ACCEPT
```

```bash
# AFTER: default deny with essential allows (Ubuntu 24.04)
sudo iptables -P OUTPUT ACCEPT
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -m conntrack --ctstate INVALID -j DROP
sudo iptables -A INPUT -s 192.168.56.0/24 -p tcp --dport 22 -m conntrack --ctstate NEW -j ACCEPT
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
```

What changed and why: the essential allows were added before the policies changed to DROP. Loopback keeps local services working, established traffic preserves replies, invalid packets are discarded, and SSH is limited to the management subnet. Note that the policy change comes last. Verify with `sudo iptables -L -n -v --line-numbers` and test SSH from the management host and from another subnet.

> [!warning]+ Access-affecting rule set
>
> Setting `INPUT DROP` without a working SSH rule will end your remote session. Keep console access, snapshot the VM, and back up rules with `sudo iptables-save > ~/rules.backup`. Roll back with `sudo iptables-restore < ~/rules.backup` or, from the console, `sudo iptables -P INPUT ACCEPT` and `sudo iptables -P FORWARD ACCEPT`.

## Before and after: nftables

```bash
# BEFORE: permissive chains (Ubuntu 24.04, nftables 1.0.x)
sudo nft add table inet filter
sudo nft add chain inet filter input '{ type filter hook input priority 0; policy accept; }'
sudo nft add chain inet filter forward '{ type filter hook forward priority 0; policy accept; }'
```

```bash
# AFTER: default-deny chains (Ubuntu 24.04, nftables 1.0.x)
sudo nft flush table inet filter
sudo nft add chain inet filter input '{ type filter hook input priority 0; policy drop; }'
sudo nft add chain inet filter forward '{ type filter hook forward priority 0; policy drop; }'
sudo nft add rule inet filter input ct state established,related accept
sudo nft add rule inet filter input iif lo accept
sudo nft add rule inet filter input ip saddr 192.168.56.0/24 tcp dport 22 ct state new accept
sudo nft add rule inet filter forward ct state established,related accept
sudo nft add rule inet filter forward ip saddr 10.0.0.0/24 tcp dport 443 ct state new accept
sudo nft list ruleset
```

The policy is declared directly in the chain. Because nftables applies rules as soon as they are added, the order of commands still matters: if you are connected by SSH, ensure the input allow is in place before switching the policy to drop. Here the flush and chain re-creation happen together, so keep console access. Rollback: `sudo nft delete table inet filter`.

## Before and after: UFW

```bash
# BEFORE: defaults are permissive or UFW is inactive
sudo ufw status verbose
```

```bash
# AFTER: default deny inbound (Ubuntu 24.04)
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.56.0/24 to any port 22 proto tcp comment 'lab SSH'
sudo ufw enable
sudo ufw status verbose
```

Expected output includes `Default: deny (incoming), allow (outgoing)` and the SSH rule. Rollback: `sudo ufw disable`. Add your source address before enabling.

## Before and after: Windows

Windows uses profiles and an inbound default. The PowerShell approach is to set the inbound default to Block, then add explicit allows.

```powershell
# BEFORE: inspect the current profile defaults (Windows Server 2022)
Get-NetFirewallProfile | Select-Object Name,DefaultInboundAction,DefaultOutboundAction
```

```powershell
# AFTER: block inbound by default, allow lab SSH (Windows Server 2022)
Set-NetFirewallProfile -Profile Domain,Private -DefaultInboundAction Block
New-NetFirewallRule -DisplayName "Lab SSH from Mgmt" `
  -Direction Inbound -Protocol TCP -LocalPort 22 `
  -RemoteAddress 192.168.56.0/24 -Action Allow
Get-NetFirewallProfile | Select-Object Name,DefaultInboundAction
Get-NetFirewallRule -DisplayName "Lab SSH from Mgmt" | Select-Object Enabled,Action
```

What changed and why: the profile default became Block, and an explicit SSH allow was added. Note that built-in Windows rules may already permit some traffic; a default of Block does not override explicit Allow rules. Verify with `Get-NetFirewallProfile` and connection tests. Rollback: `Set-NetFirewallProfile -Profile Domain,Private -DefaultInboundAction Allow` and remove the rule if desired.

> [!warning]+ Access-affecting configuration
>
> Changing the inbound default to Block can cut off remote administration if no explicit allow covers your session. Keep console access, verify which profile is active with `Get-NetFirewallProfile`, and roll back the default if access is lost.

## Before and after: Cisco IOS

Cisco ACLs always end with an implicit deny, so the mistake is usually forgetting to permit legitimate traffic rather than failing to set a default.

```cisco
! BEFORE: an ACL that only denies, unintentionally dropping everything else
ip access-list extended LAB-IN
 deny tcp any any eq 23
!
interface GigabitEthernet0/0
 ip access-group LAB-IN in
```

The implicit deny at the end drops all other traffic, including management.

```cisco
! AFTER: explicit permits followed by the implicit deny (Cisco IOS 15.x, lab only)
no ip access-list extended LAB-IN
ip access-list extended LAB-IN
 permit tcp 192.168.56.0 0.0.0.255 any eq 22
 permit tcp any host 203.0.113.10 eq 443
 deny tcp any any eq 23 log
 permit ip any any
!
interface GigabitEthernet0/0
 no ip access-group LAB-IN in
 ip access-group LAB-IN in
```

The final `permit ip any any` is deliberate: it keeps other traffic working while the specific deny is logged. A truly default-deny design would omit that line, but only after confirming all required flows are permitted. Verify with `show access-lists LAB-IN` and counters. Rollback: `no ip access-group LAB-IN in` from console.

## Before and after: pfSense

Before: a single Pass rule on WAN from any to any, which permits everything inbound.

After: on the WAN interface, in order:

1. Pass TCP 443 to the DMZ web address.
2. Pass established VPN traffic to the gateway.
3. Block private and reserved source ranges (anti-spoofing).
4. The implicit deny at the bottom, which pfSense applies automatically.

Remove the broad Pass rule. Because pfSense evaluates top-down, the specific allows must precede the blocks. Verify from an external lab VM that only the intended port is reachable. Rollback: re-enable the saved configuration or disable the new rules.

## What to allow in a default-deny policy

A practical allowlist for a lab host or firewall includes:

- loopback or local traffic;
- established and related traffic on stateful devices;
- SSH from the management subnet;
- the specific application ports the host provides;
- necessary discovery protocols such as DHCP and DNS where relevant;
- NTP for time synchronization, which matters for logs.

Each allow should be as narrow as possible. Avoid permitting a whole protocol range when one port suffices.

## Detection and operational implications

Default deny improves security but changes failure behaviour. Legitimate traffic that was never documented will be blocked, so a monitoring plan is essential.

- Log explicit denies for important flows even if the default already drops them.
- Watch for a spike in denied traffic after a policy change; it often indicates a forgotten allow.
- Correlate denies with change records to distinguish misconfiguration from attack.
- Review the allowlist quarterly; services change and old rules become obsolete.

## Verification checklist

1. Confirm a known allowed flow works.
2. Confirm a random port from an unauthorized source is denied.
3. Confirm management access survives the policy change.
4. Confirm the default action is visible in configuration (`policy drop`, `DefaultInboundAction Block`, implicit deny).
5. Confirm rollback restores the original behaviour.

## References

- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, September 2009. Accessed 2026-11-23.
- [iptables Manual](https://www.man7.org/linux/man-pages/man8/iptables.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [nftables Wiki: Quick Start](https://wiki.nftables.org/wiki-nftables/index.php/Quick_start/nftables_examples) — nftables project, current. Accessed 2026-11-23.
- [Ubuntu Server Guide: Firewall](https://documentation.ubuntu.com/server/how-to/security/firewall/) — Canonical, current. Accessed 2026-11-23.
- [Microsoft Learn: Set-NetFirewallProfile](https://learn.microsoft.com/en-us/powershell/module/netsecurity/set-netfirewallprofile) — Microsoft, current. Accessed 2026-11-23.
- [Cisco: Configuring IP Access Lists](https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
- [pfSense Documentation: Firewall Rule Methodology](https://docs.netgate.com/pfsense/en/latest/firewall/rule-methodology.html) — Netgate, current. Accessed 2026-11-23.
