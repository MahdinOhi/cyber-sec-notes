---
title: Firewall Auditing
aliases:
  - Firewall Rule Audit
  - Firewall Policy Review
tags:
  - network-security
  - firewalls
  - auditing
  - governance
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Firewall Auditing

> [!info]+ Key idea
>
> A firewall audit checks whether the running rules match the intended policy. It finds shadowed, duplicate, overly broad, and stale rules before attackers do. Auditing is a repeatable review, not a one-time cleanup.

## What an audit answers

A firewall can be configured correctly on day one and drift into a risky state over months. People add temporary rules during incidents, applications move, and staff change. An audit asks:

- Does each rule have an owner, a purpose, and a current need?
- Are rules ordered so that specific denies are not shadowed?
- Are any rules overly broad, such as any-to-any permits?
- Are management ports exposed to untrusted sources?
- Are there duplicate or contradictory rules?
- Do logs show rules that never match or flows that are unexpectedly denied?
- Does the running configuration match the approved baseline?

NIST SP 800-41 Rev. 1 recommends regular review of firewall rules as part of firewall management.

## The audit process

1. Gather the approved policy, the running configuration, and recent logs.
2. Inventory every rule with its position, owner, purpose, and age.
3. Analyse order and overlap for shadowed or redundant rules.
4. Identify broad rules and quantify what they permit.
5. Check management exposure and NAT rules.
6. Compare with the baseline and list deviations.
7. Produce findings with risk ratings and remediation actions.
8. Apply changes through the normal change process and re-audit.

The output is a report, not just a list. Each finding should state the rule, the risk, the evidence, and the recommended fix.

## Collecting the configuration

### iptables

```bash
# Purpose: collect iptables rules with counters and line numbers (Ubuntu 24.04)
sudo iptables-save > ~/audit-iptables.txt
sudo iptables -L -n -v --line-numbers
sudo iptables -t nat -L -n -v
```

`iptables-save` captures all tables for offline review; `iptables -L -n -v` shows counters, which reveal unused rules. Look for rules with zero packets that have existed for months, and for ACCEPT policies on INPUT or FORWARD where default deny is expected.

### nftables

```bash
# Purpose: collect nftables ruleset with handles (Ubuntu 24.04, nftables 1.0.x)
sudo nft -a list ruleset > ~/audit-nft.txt
cat ~/audit-nft.txt
```

The `-a` flag prints handles, allowing precise remediation. Review chain policies first: any `policy accept` on an internet-facing chain deserves scrutiny.

### UFW

```bash
# Purpose: review UFW rules and defaults (Ubuntu 24.04)
sudo ufw status verbose
sudo ufw status numbered
```

Check the defaults and scan numbered rules for broad allows, especially port 22 from any source.

### Windows Defender Firewall

```powershell
# Purpose: collect enabled inbound firewall rules (Windows Server 2022)
Get-NetFirewallRule -Direction Inbound -Enabled True |
  Select-Object DisplayName,Profile,Action,Direction |
  Sort-Object Action,DisplayName | Format-Table -AutoSize
```

To find rules allowing a sensitive port:

```powershell
Get-NetFirewallRule -Direction Inbound -Enabled True -Action Allow |
  Get-NetFirewallPortFilter | Where-Object { $_.LocalPort -eq 3389 } |
  Select-Object InstanceID,LocalPort
```

Look for rules with no `-RemoteAddress` restriction on management ports, and rules enabled on the Public profile that should only apply to Domain.

### Cisco IOS

```cisco
show running-config | include access-list|access-group
show access-lists
show ip interface brief
```

`show access-lists` displays match counters. A deny line with a high counter may indicate real attack traffic; a permit line with zero hits may be obsolete. Compare ACLs with their interface application using `show ip interface`.

### pfSense

Export the configuration from Diagnostics > Backup & Restore, then review rules in the XML or graphical interface. Check for rules with source or destination any on WAN, disabled rules, and automatic rules created by port forwards.

## Analysing order and overlap

A rule is shadowed if an earlier rule matches all the packets the later rule was meant to catch. To find shadowing, walk the list in order and ask whether each packet class is already covered. [[Firewall-Rule-Ordering]] explains the mechanics.

Common audit findings:

| Finding | Risk | Example |
|---|---|---|
| Any-to-any permit | Very high | `permit ip any any` at top of ACL |
| Management port from any source | Very high | SSH allowed from `0.0.0.0/0` |
| Shadowed deny | High | Deny below a broad allow |
| Duplicate rules | Low to medium | Two identical allows; one is redundant |
| Stale rule | Medium | Contractor access left after project end |
| Missing log on important deny | Medium | No evidence of attempted access |
| Default allow posture | Very high | INPUT policy ACCEPT on internet-facing host |

## Before and after: a remediation example

### Before

```bash
# BEFORE: audit finding - broad SSH and unused permissive rule (Ubuntu 24.04)
sudo iptables -L INPUT -n -v --line-numbers
# Chain INPUT (policy ACCEPT)
# 1  ... ACCEPT  tcp  --  0.0.0.0/0  0.0.0.0/0  tcp dpt:22
# 2  ... ACCEPT  all  --  10.0.0.0/8  anywhere
```

The policy is ACCEPT, SSH is open from anywhere, and an old rule permits a whole private range with no purpose recorded.

### After

```bash
# AFTER: scoped SSH, default deny, documented rules (Ubuntu 24.04)
sudo iptables -P OUTPUT ACCEPT
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -s 192.168.56.0/24 -p tcp --dport 22 -m conntrack --ctstate NEW -j ACCEPT
sudo iptables -P INPUT DROP
sudo iptables -L INPUT -n -v --line-numbers
```

What changed and why: default policy moved to DROP, SSH is limited to management, and the vague `10.0.0.0/8` rule was removed. The old rules should be deleted explicitly with `iptables -D INPUT <line>` after saving a backup; the example above shows the intended final rules. Verify with a test SSH from management and a failed attempt from another subnet.

> [!warning]+ Access-affecting remediation
>
> Removing or tightening rules can disconnect administrators. Keep console access, snapshot the device, save the current configuration, and apply changes one at a time. Roll back with `sudo iptables-restore < ~/audit-iptables.txt` or the platform equivalent.

### Before and after: Windows rule

```powershell
# BEFORE: RDP allowed from any source
Get-NetFirewallRule -DisplayName "Allow RDP" | Select-Object DisplayName,Action
# AFTER: remove the broad rule, add a scoped one
Remove-NetFirewallRule -DisplayName "Allow RDP"
New-NetFirewallRule -DisplayName "Lab RDP from Mgmt" `
  -Direction Inbound -Protocol TCP -LocalPort 3389 `
  -RemoteAddress 192.168.56.0/24 -Action Allow
Get-NetFirewallRule -DisplayName "Lab RDP from Mgmt" | Select-Object DisplayName,Action
```

The broad rule is replaced by one limited to the management subnet. Rollback: recreate the original rule or restore the exported policy.

## Auditing NAT and logging

Review NAT rules alongside filters. A port forward to a management port from any source is a critical finding. Check that filter rules match the translated address, as explained in [[NAT-and-Firewall-Interaction]]. Confirm logging is enabled for denies and that logs reach a collector; an unlogged deny provides no audit evidence. [[Firewall-Logging]] covers log design.

## Automating the audit

Manual audits do not scale. Common automation approaches include:

- a script that exports rules and compares them with an approved baseline;
- a linter that flags any-to-any permits and unscoped management ports;
- a report that lists rules with zero hits over a defined period;
- version control for configuration files so changes are reviewed.

The automation section of this module develops these ideas in `Firewall-Rule-Validation.md` and `Network-Configuration-Auditing.md`. Automation should produce findings for humans, not automatically delete rules, because context matters.

## Reporting and risk rating

A useful audit report contains:

- scope and date;
- the approved policy used as the baseline;
- the inventory of rules reviewed;
- findings with severity, evidence, and remediation;
- rules recommended for removal with justification;
- confirmation of changes applied and re-tested;
- the next audit date.

Rate findings by the exposure they create: an any-to-any permit on an internet-facing device is critical; a duplicate rule is low. Prioritise remediation by risk, not by ease.

## Verification checklist

1. Confirm the running configuration was captured, not just the intended one.
2. Confirm every rule has an owner and purpose.
3. Confirm no any-to-any permits exist without justification.
4. Confirm management ports are restricted and logged.
5. Confirm shadowed and stale rules are removed.
6. Confirm changes were tested and the configuration backed up before editing.

## References

- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, September 2009. Accessed 2026-11-23.
- [iptables Manual](https://www.man7.org/linux/man-pages/man8/iptables.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [nftables Manual](https://www.man7.org/linux/man-pages/man8/nft.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Cisco: Configuring IP Access Lists](https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
- [Microsoft Learn: Get-NetFirewallRule](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallrule) — Microsoft, current. Accessed 2026-11-23.
- [pfSense Documentation: Configuration Backup](https://docs.netgate.com/pfsense/en/latest/backup/index.html) — Netgate, current. Accessed 2026-11-23.
