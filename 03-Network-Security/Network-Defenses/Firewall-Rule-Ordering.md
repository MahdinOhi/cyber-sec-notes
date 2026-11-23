---
title: Firewall Rule Ordering
aliases:
  - Rule Evaluation Order
  - Firewall Rule Precedence
tags:
  - network-security
  - firewalls
  - rules
  - troubleshooting
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Firewall Rule Ordering

> [!info]+ Key idea
>
> Most firewalls evaluate rules from top to bottom and stop at the first match. Rule order therefore decides the outcome: a broad rule placed above a specific rule makes the specific rule unreachable. This note explains evaluation order on every platform in this module and how to verify it.

## First-match evaluation

When a packet arrives, the firewall compares it with the first rule. If it matches, the rule's action is applied and evaluation stops. If it does not match, the firewall tries the next rule, and so on. If no rule matches, the implicit default applies, usually deny.

This behaviour has a counter-intuitive consequence: adding a rule is not enough. You must add it at the right position. A deny rule appended below a broad allow will never match, because the allow wins first. This is called a shadowed rule.

```mermaid
flowchart TD
    P["Packet arrives"] --> R1["Rule 1:<br/>Allow 10.0.0.0/24 to any 443"]
    R1 -->|"matches"| A1["ALLOW - evaluation stops"]
    R1 -->|"no match"| R2["Rule 2:<br/>Deny 10.0.0.0/24 to 10.0.30.25 443"]
    R2 -->|"would match but never reached"| SH["Shadowed rule"]
    R2 -->|"no match"| R3["Rule 3:<br/>Implicit deny"]
    R3 --> D["DROP"]

    style SH fill:#ffe6e6
    style A1 fill:#e6ffe6
```

In the diagram, a user request to `10.0.30.25` port 443 matches rule 1 and is allowed; rule 2 was meant to deny that host but is never evaluated. The fix is to place the specific deny above the broad allow.

## General ordering principles

A reliable rule order follows this pattern:

1. Established and related traffic (stateful devices) so replies work.
2. Explicit denies for traffic that must never be allowed and should be logged.
3. Specific allows for required services, narrowest first.
4. Broader allows, if any are genuinely needed.
5. Implicit default deny (or an explicit log-and-deny rule as the last line).

The position of the established/related rule is especially important. If a broad drop appears above it, replies to legitimate connections are dropped and outbound communication breaks.

## Ordering on each platform

### Linux iptables

iptables evaluates rules in the order they appear in a chain. `-A` appends to the end; `-I` inserts at a position.

```bash
# Purpose: demonstrate insertion order with iptables (Ubuntu 24.04)
sudo iptables -A FORWARD -s 10.0.0.0/24 -p tcp --dport 443 -j ACCEPT
sudo iptables -I FORWARD 1 -s 10.0.0.0/24 -d 10.0.30.25 -p tcp --dport 443 -j DROP
sudo iptables -L FORWARD -n -v --line-numbers
```

The second command inserts the deny at line 1, ahead of the broad allow. The listing shows the new order with line numbers. `-I FORWARD 1` means "insert into the FORWARD chain at position 1". To delete a rule by line number: `sudo iptables -D FORWARD 1`.

> [!warning]+ Access-affecting rule set
>
> Inserting a DROP or REJECT at the top of the INPUT chain can block your management session immediately. Keep console access, snapshot the VM, and roll back with `sudo iptables -D INPUT <line>` or restore from `iptables-save`. Check `--line-numbers` before deleting so you remove the correct rule.

### nftables

nftables rules in a chain are evaluated in the order added. Insertion uses `insert` with a `handle` or `position`.

```bash
# Purpose: insert a rule before an existing one by handle (Ubuntu 24.04, nftables 1.0.x)
sudo nft -a list ruleset
# Suppose the broad allow has handle 7:
sudo nft insert rule inet filter forward position 7 \
  ip saddr 10.0.0.0/24 ip daddr 10.0.30.25 tcp dport 443 drop
sudo nft list ruleset
```

The `nft -a` flag prints handles, which are stable identifiers for rules. `insert ... position 7` places the new rule before handle 7; `add ... position 7` would place it after. Using handles avoids relying on line numbers that shift. Rollback: `sudo nft delete rule inet filter forward handle <new-handle>`.

### UFW

UFW numbers its rules and evaluates them in that order. `ufw status numbered` shows the list.

```bash
# Purpose: place a deny before a broad allow in UFW (Ubuntu 24.04)
sudo ufw status numbered
sudo ufw insert 1 deny from 10.0.0.0/24 to 10.0.30.25 port 443 proto tcp
sudo ufw status numbered
```

`ufw insert 1` adds the rule at position 1. To delete, use `sudo ufw delete <number>` and confirm the number again, because deletion shifts the list.

> [!warning]+ Access-affecting rule set
>
> Inserting a deny at position 1 can block management traffic. Add a rule permitting your management source above it, keep console access, and roll back with `sudo ufw delete <number>` or `sudo ufw disable`.

### Cisco IOS ACLs

Cisco ACLs evaluate top-down and end with an implicit deny. By default, new lines are appended at the end. Sequence numbers let you insert lines in the middle.

```cisco
! Purpose: insert a deny above a broad permit using sequence numbers (Cisco IOS 15.x, lab only)
ip access-list extended LAB-ORDER
 5 permit tcp 10.0.0.0 0.0.0.255 any eq 443
 10 deny tcp 10.0.0.0 0.0.0.255 host 10.0.30.25 eq 443
!
! To insert between them:
ip access-list extended LAB-ORDER
 7 deny tcp 10.0.0.0 0.0.0.255 host 10.0.30.25 eq 443
```

Here sequence 10 is shadowed by sequence 5, so sequence 7 corrects the order. Sequence numbers can be renumbered with `ip access-list resequence LAB-ORDER 10 10` if you run out of room between entries. Verify with `show access-lists LAB-ORDER` and match counters.

> [!warning]+ Access-affecting rule set
>
> Editing an ACL that is currently applied can temporarily remove filtering while lines are replaced. Keep console access and roll back with `no ip access-group LAB-ORDER in` on the interface. On real equipment use `reload in 5` before committing and `reload cancel` after verification.

### Windows Defender Firewall

Windows rules are not a simple ordered list in the same way; when multiple rules match, a Block rule generally takes precedence over an Allow rule, and more specific rules can override broader ones depending on profile and scope. The practical lesson is to avoid conflicting rules and to check all rules that match a flow.

```powershell
# Purpose: find all rules that could affect port 443 (Windows Server 2022)
Get-NetFirewallRule -Direction Inbound |
  Where-Object { $_.Enabled -eq $true } |
  Get-NetFirewallPortFilter |
  Where-Object { $_.LocalPort -eq 443 } |
  Select-Object InstanceID,LocalPort
```

This pipeline lists enabled inbound rules affecting port 443, helping you spot a conflicting Block rule. Rollback of a newly created rule is `Remove-NetFirewallRule -DisplayName "..."`. Keep console access when changing rules that affect administration.

### pfSense

pfSense evaluates interface rules top-down and stops at the first match. It numbers rules and offers drag-and-drop reordering in the graphical interface.

Before:

1. Pass, source `10.0.0.0/24`, destination any, port any.
2. Block, source `10.0.0.0/24`, destination `10.0.30.25`, port 443.

The block is shadowed. After:

1. Block, source `10.0.0.0/24`, destination `10.0.30.25`, port 443.
2. Pass, source `10.0.0.0/24`, destination any, port any.

Verify by connecting to `10.0.30.25:443` from a user host; it should now fail, while other destinations still work. Rollback: restore the original rule order or saved configuration.

## Packet test for ordering

Given the after configurations above, predict results:

| Packet | Source | Destination | Port | First matching rule | Action |
|---|---|---|---|---|---|
| A | `10.0.0.50` | `10.0.30.25` | 443 | specific deny (now first) | Deny |
| B | `10.0.0.50` | `10.0.30.20` | 443 | broad allow | Allow |
| C | `10.0.0.50` | `10.0.30.25` | 22 | implicit deny | Deny |
| D | management | firewall | 22 | management allow | Allow |

The point is that packet A changes outcome purely by reordering; no rule content changed.

## Diagnosing shadowed rules

A rule with zero match counters may be shadowed, aimed at the wrong interface, or simply unused. Investigate in this order:

1. List rules in evaluation order with counters.
2. Find the first rule that would match your test packet.
3. Confirm whether an earlier rule also matches.
4. Generate test traffic and watch which counter increments.
5. Move the intended rule above the earlier match.

This process is part of [[Firewall-Troubleshooting]] and [[Firewall-Auditing]].

## Limitations and edge cases

- Some platforms process NAT before filtering, so rule order interacts with address translation; see [[NAT-and-Firewall-Interaction]].
- Windows precedence is not a simple first-match list, so rely on testing rather than assumptions.
- Merging rule sets from different sources can reorder entries unexpectedly; always review the final list.
- Automatic rules generated by VPN or service software may be inserted ahead of your rules.

## Verification checklist

1. List the rules in evaluation order on the device.
2. Identify the first match for each test packet on paper.
3. Generate the traffic and confirm the observed action.
4. Check counters to confirm which rule matched.
5. Confirm management access remains available after reordering.

## References

- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, September 2009. Accessed 2026-11-23.
- [iptables Manual](https://www.man7.org/linux/man-pages/man8/iptables.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [nftables Manual](https://www.man7.org/linux/man-pages/man8/nft.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Ubuntu Server Guide: Firewall](https://documentation.ubuntu.com/server/how-to/security/firewall/) — Canonical, current. Accessed 2026-11-23.
- [Cisco: Configuring IP Access Lists](https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
- [pfSense Documentation: Firewall Rule Methodology](https://docs.netgate.com/pfsense/en/latest/firewall/rule-methodology.html) — Netgate, current. Accessed 2026-11-23.
- [Microsoft Learn: Get-NetFirewallRule](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallrule) — Microsoft, current. Accessed 2026-11-23.
