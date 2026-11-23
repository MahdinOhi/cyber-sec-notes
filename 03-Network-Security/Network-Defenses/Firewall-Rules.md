---
title: Firewall Rules
aliases:
  - Firewall Rule Writing
  - Firewall Rule Syntax and Design
tags:
  - network-security
  - firewalls
  - rules
  - configuration
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Firewall Rules

> [!info]+ Key idea
>
> A firewall rule is a single statement in a policy: match certain traffic, then take an action. Good rules are specific, ordered, documented, and tested. This note covers rule anatomy and before-and-after configurations on Linux, Windows, Cisco IOS, and pfSense.

## Anatomy of a rule

Every firewall rule answers five questions:

1. Where does traffic come from? (source)
2. Where is it going? (destination)
3. What protocol and service? (protocol, port)
4. Which direction and interface or zone? (context)
5. What happens? (action: allow, deny, log, or a combination)

A rule also has a position in an ordered list. Most firewalls use first-match evaluation: the first rule whose pattern matches decides the packet's fate. If no rule matches, an implicit default applies, normally deny. The implication is that rule content and rule order are inseparable. [[Firewall-Rule-Ordering]] examines ordering in depth.

A well-written rule is narrow. It names a specific source, a specific destination, a specific port, and a specific action. A rule that says "allow any from any to any" is almost always a mistake or a temporary measure that became permanent.

## Rule design principles

Before writing commands, write the rule in plain language:

- "Allow the management subnet `192.168.56.0/24` to SSH to the lab host on port 22."
- "Deny the user subnet `10.0.0.0/24` from reaching the server subnet on port 3389."
- "Allow internal clients to reach HTTPS anywhere."
- "Deny everything else and log it."

This habit makes the intent reviewable and maps directly to test cases. It also prevents the most common error: implementing a rule that is broader or narrower than intended.

The principles that follow from this are:

- Least privilege: allow only what is required.
- Specific before general: narrow rules appear above broad ones.
- Explicit deny for important flows, so they generate clear log entries.
- Default deny at the end of every policy.
- Comment every rule with its purpose and owner where the platform supports comments.
- Verify with traffic, not by reading the configuration alone.

## Rule fields across platforms

| Concept | iptables | nftables | UFW | Windows PowerShell | Cisco IOS | pfSense |
|---|---|---|---|---|---|---|
| Source | `-s` | `ip saddr` | `from` | `-RemoteAddress` | source address | Source |
| Destination | `-d` | `ip daddr` | `to` | `-LocalAddress` | destination address | Destination |
| Protocol | `-p tcp` | `tcp` | `proto tcp` | `-Protocol TCP` | `tcp` | Protocol |
| Port | `--dport 443` | `dport 443` | `port 443` | `-LocalPort 443` | `eq 443` | Destination Port |
| Action | `-j ACCEPT/DROP` | `accept/drop` | `allow/deny` | `-Action Allow/Block` | `permit/deny` | Pass/Block |
| Direction | chain | hook | in/out | `-Direction` | `in/out` | interface tab |

Understanding this table lets you translate a rule from one platform to another without relearning the concept.

## Before and after: the running example

Throughout this note we improve a lab firewall whose initial policy is too permissive. The environment uses three networks:

- management: `192.168.56.0/24`;
- users: `10.0.0.0/24`;
- servers: `10.0.30.0/24`, with a web server at `10.0.30.20`.

The goal is a policy that permits management SSH, permits users to reach web services, denies users from reaching server management ports, and denies everything else.

### iptables: before

```bash
# BEFORE: permissive host policy (Ubuntu 24.04)
sudo iptables -P INPUT ACCEPT
sudo iptables -P FORWARD ACCEPT
sudo iptables -P OUTPUT ACCEPT
sudo iptables -F
sudo iptables -L -n -v
```

This accepts everything. It is typical of a fresh system or one where someone flushed rules during troubleshooting and never restored them. The output of `iptables -L -n -v` shows empty chains with ACCEPT policies. This is a lab-only starting point.

### iptables: after

```bash
# AFTER: default-deny with explicit allows (Ubuntu 24.04)
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -m conntrack --ctstate INVALID -j DROP
sudo iptables -A INPUT -s 192.168.56.0/24 -p tcp --dport 22 -m conntrack --ctstate NEW -j ACCEPT
sudo iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A FORWARD -s 10.0.0.0/24 -p tcp --dport 443 -m conntrack --ctstate NEW -j ACCEPT
sudo iptables -A FORWARD -s 10.0.0.0/24 -d 10.0.30.0/24 -p tcp --dport 3389 -j DROP
sudo iptables -L -n -v --line-numbers
```

What changed and why:

- Default policies moved from ACCEPT to DROP for INPUT and FORWARD, creating default deny.
- Loopback and established traffic are allowed so the machine functions and replies work.
- Invalid packets are dropped early.
- SSH is allowed only from the management subnet.
- Users are allowed HTTPS, which creates state entries for replies.
- RDP from users to servers is explicitly denied so it is logged and easy to spot; because it appears after the HTTPS allow it does not affect port 443, and because the default is DROP it would be blocked anyway, but the explicit rule makes intent visible.

Verification: from `192.168.56.10`, SSH succeeds; from `10.0.0.50`, SSH to the firewall fails; from a user host, `curl https://10.0.30.20` succeeds; RDP to `10.0.30.0/24` fails. Re-run `iptables -L -n -v` and confirm counters increase on the expected lines.

> [!warning]+ Access-affecting rule set
>
> Changing INPUT to DROP before adding the SSH rule disconnects remote sessions. Always keep console access or an existing session, snapshot the VM, and save the current rules with `sudo iptables-save > ~/rules.backup`. Roll back with `sudo iptables-restore < ~/rules.backup` or, as a last resort, `sudo iptables -F` followed by resetting policies to ACCEPT from the console. Flushing removes all protection, so restore the intended policy immediately afterward.

### nftables: before

```bash
# BEFORE: permissive nftables table (Ubuntu 24.04, nftables 1.0.x)
sudo nft add table inet filter
sudo nft add chain inet filter input '{ type filter hook input priority 0; policy accept; }'
sudo nft add chain inet filter forward '{ type filter hook forward priority 0; policy accept; }'
sudo nft list ruleset
```

### nftables: after

```bash
# AFTER: default-deny with role-based allows (Ubuntu 24.04, nftables 1.0.x)
sudo nft flush table inet filter
sudo nft add chain inet filter input '{ type filter hook input priority 0; policy drop; }'
sudo nft add chain inet filter forward '{ type filter hook forward priority 0; policy drop; }'
sudo nft add rule inet filter input ct state established,related accept
sudo nft add rule inet filter input ct state invalid drop
sudo nft add rule inet filter input iif lo accept
sudo nft add rule inet filter input ip saddr 192.168.56.0/24 tcp dport 22 ct state new accept
sudo nft add rule inet filter forward ct state established,related accept
sudo nft add rule inet filter forward ip saddr 10.0.0.0/24 ip daddr 10.0.30.20 tcp dport 443 ct state new accept
sudo nft add rule inet filter forward ip saddr 10.0.0.0/24 ip daddr 10.0.30.0/24 tcp dport 3389 drop
sudo nft -a list ruleset
```

What changed and why: the chain policies moved to drop; state and loopback rules were added; SSH was restricted to management; web access was limited to one server rather than any destination; RDP was explicitly dropped. Using `nft -a list ruleset` prints rule handles, which you can use to delete a specific rule with `sudo nft delete rule inet filter forward handle <number>`.

Verification and rollback: `sudo nft list ruleset` shows the active rules; generate test traffic and confirm behaviour. Roll back the entire experiment with `sudo nft delete table inet filter`.

> [!warning]+ Access-affecting rule set
>
> A policy of drop on the input chain will sever remote access if the SSH rule is missing or the source is wrong. Keep console access, snapshot the VM, and stage the change: add the allows before switching the policy to drop.

### UFW: before

```bash
# BEFORE: UFW inactive or permissive (Ubuntu 24.04)
sudo ufw status verbose
# Example output (illustrative): Status: inactive
```

### UFW: after

```bash
# AFTER: explicit defaults and scoped allows (Ubuntu 24.04)
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.56.0/24 to any port 22 proto tcp comment 'lab SSH management'
sudo ufw allow 443/tcp comment 'lab web'
sudo ufw deny from 10.0.0.0/24 to 10.0.30.0/24 port 3389 proto tcp comment 'deny user RDP to servers'
sudo ufw enable
sudo ufw status numbered
```

What changed and why: the defaults create a default-deny inbound posture; the SSH rule is limited to the management subnet; HTTPS is allowed; a specific deny documents the RDP restriction. `ufw status numbered` shows rule numbers for deletion with `sudo ufw delete <number>`.

> [!important]+ UFW rule order
>
> UFW evaluates rules in the order displayed. A broad allow placed above a specific deny will win. Place deny rules before broad allows, or avoid the broad allow. Confirm with `sudo ufw status numbered`.

Verification: use `curl`, `ssh`, and connection attempts from lab hosts. Rollback: `sudo ufw disable`, then delete the unwanted rules and re-enable. If you are connected over SSH, the SSH rule must exist before `ufw enable`.

### Windows Defender Firewall: before

```powershell
# BEFORE: list existing rules matching the lab name (Windows Server 2022)
Get-NetFirewallRule -DisplayName "Lab*" | Select-Object DisplayName,Enabled,Direction,Action
```

A fresh lab host may have no rules matching "Lab", so the output is empty. That does not mean the firewall is off; the operating system has many built-in rules.

### Windows Defender Firewall: after

```powershell
# AFTER: scoped host rules (Windows Server 2022)
New-NetFirewallRule -DisplayName "Lab SSH from Mgmt" `
  -Direction Inbound -Protocol TCP -LocalPort 22 `
  -RemoteAddress 192.168.56.0/24 -Action Allow
New-NetFirewallRule -DisplayName "Lab Web HTTPS" `
  -Direction Inbound -Protocol TCP -LocalPort 443 -Action Allow
New-NetFirewallRule -DisplayName "Lab Block User RDP" `
  -Direction Inbound -Protocol TCP -LocalPort 3389 `
  -RemoteAddress 10.0.0.0/24 -Action Block
Get-NetFirewallRule -DisplayName "Lab*" |
  Select-Object DisplayName,Enabled,Direction,Action
```

What changed and why: three rules now express the policy. `-Direction Inbound` makes them apply to incoming traffic. `-LocalPort` names the service. `-RemoteAddress` scopes SSH and the RDP block to specific networks. `-Action Allow` or `Block` sets the decision. Windows is stateful, so replies to allowed outbound traffic are automatic. Verify with `Get-NetFirewallRule` and with connection tests from lab hosts. Rollback: `Remove-NetFirewallRule -DisplayName "Lab SSH from Mgmt"` (and the others).

> [!warning]+ Access-affecting rule set
>
> A Block rule covering your management port or source address will disconnect you. Keep console access or an out-of-band management path, and roll back by removing the rule. Check which firewall profile (Domain, Private, Public) applies to your current network before relying on a rule.

### Cisco IOS ACL: before

```cisco
! BEFORE: broad permit on a lab interface (Cisco IOS 15.x)
ip access-list extended LAB-POLICY
 permit ip any any
!
interface Vlan20
 ip access-group LAB-POLICY in
```

The rule permits everything, so the ACL provides no security despite looking like a control.

### Cisco IOS ACL: after

```cisco
! AFTER: explicit, ordered policy (Cisco IOS 15.x, lab only)
no ip access-list extended LAB-POLICY
ip access-list extended LAB-POLICY
 remark Allow users to web services
 permit tcp 10.0.0.0 0.0.0.255 host 10.0.30.20 eq 443
 remark Deny users to server management ports
 deny tcp 10.0.0.0 0.0.0.255 10.0.30.0 0.0.0.255 eq 22
 deny tcp 10.0.0.0 0.0.0.255 10.0.30.0 0.0.0.255 eq 3389
 remark Permit remaining user traffic
 permit ip 10.0.0.0 0.0.0.255 any
 deny ip any any log
!
interface Vlan20
 no ip access-group LAB-POLICY in
 ip access-group LAB-POLICY in
```

What changed and why: the permissive rule was replaced with specific allows and denies. `remark` lines document intent. Wildcard masks such as `0.0.0.255` match a `/24`. The final `permit ip` keeps other user traffic working; the last `deny ip any any log` logs anything unexpected, though with the broad permit above it will rarely match. `show access-lists LAB-POLICY` shows match counters for each line.

> [!warning]+ Access-affecting rule set
>
> Applying an ACL to the interface that carries your management session can disconnect you. Keep console access, use `reload in 5` before committing on real hardware, and cancel with `reload cancel` after verification. Rollback: `no ip access-group LAB-POLICY in` on the interface, then restore the previous ACL.

### pfSense: before

Before: the LAN interface has a single rule "Allow LAN to any", source any, destination any, action Pass. This lets users reach every internal subnet, including server management.

### pfSense: after

After, on the LAN interface rules tab, in this order:

1. Block, source `10.0.0.0/24`, destination `10.0.30.0/24`, port `22`, description "Deny user SSH to servers".
2. Block, source `10.0.0.0/24`, destination `10.0.30.0/24`, port `3389`, description "Deny user RDP to servers".
3. Pass, source `10.0.0.0/24`, destination `10.0.30.20`, port `443`, description "Allow user web access".
4. Pass, source `10.0.0.0/24`, destination any, description "Allow other user traffic".

What changed and why: the two deny rules were moved above the broad pass so they actually match. The web allow targets one host. pfSense evaluates top-down and stops at the first match, so the order above is essential. Because pfSense is stateful, return traffic is automatic. Verify in Diagnostics > State Table and the firewall log. Rollback: disable the new rules or restore a saved configuration.

## Rule evaluation and implicit deny

The examples above share one behaviour: evaluation is top-down and stops at the first match. The implicit deny then catches anything unmatched.

```mermaid
flowchart TD
    P["Packet arrives"] --> R1["Evaluate rule 1"]
    R1 -->|"match"| ACT["Apply rule 1 action"]
    R1 -->|"no match"| R2["Evaluate rule 2"]
    R2 -->|"match"| ACT2["Apply rule 2 action"]
    R2 -->|"no match"| RN["Evaluate remaining rules"]
    RN -->|"match found"| ACTN["Apply matched action"]
    RN -->|"no match"| ID["Implicit deny<br/>drop and usually no log"]
```

The figure explains why a rule placed too low can be ineffective and why the final default matters. It also explains a subtle point: an explicit deny at the bottom is useful mainly because it can log, while the implicit deny drops silently on many platforms. See [[Default-Deny-Policies]] and [[Firewall-Logging]].

## State in rule sets

State changes how rules are written. On a stateful device, a NEW connection needs an allow rule; replies are handled by a general `ct state established,related accept` rule near the top. On a stateless device, every direction needs its own rule, which is why Cisco ACLs often have paired rules for request and reply.

A practical rule of thumb: put the established/related accept first, then invalid drop, then your new-connection allows, then explicit denies where you want logging, then the default. The exact order varies by platform, but the logic is consistent. [[Stateful-Inspection]] and [[Stateless-Filtering]] explain the difference in depth.

## Testing rule logic with packets

Before applying rules, test them on paper. Use a table like this:

| Packet | Source | Destination | Port | Expected action | Rule that decides |
|---|---|---|---|---|---|
| A | `192.168.56.10` | firewall | 22 | Allow | management SSH |
| B | `10.0.0.50` | firewall | 22 | Deny | no matching rule; default |
| C | `10.0.0.50` | `10.0.30.20` | 443 | Allow | web allow |
| D | `10.0.0.50` | `10.0.30.25` | 3389 | Deny | explicit RDP deny |
| E | `203.0.113.99` | firewall | 80 | Deny | default |

After applying, generate each packet from a lab host and compare the observed result with the expectation. Use `nc -vz -w 3 <address> <port>` for TCP reachability and `curl` for HTTP. Then check counters: `iptables -L -v`, `nft list ruleset`, `show access-lists`, or pfSense diagnostics. A rule that never shows matches may be shadowed or aimed at the wrong interface.

## Common rule mistakes

- Broad allow above a specific deny, making the deny unreachable.
- Forgetting the implicit deny on a Cisco ACL, so all traffic stops.
- Allowing SSH from any source instead of the management subnet.
- Placing the established/related rule below a drop rule, breaking replies.
- Writing filter rules against pre-NAT addresses when NAT rewrites them first; see [[NAT-and-Firewall-Interaction]].
- Applying a rule to the wrong interface or direction.
- Leaving temporary troubleshooting rules in place.
- No comments, so nobody knows why a rule exists.

Each mistake is prevented by the write-test-document workflow described here.

## Rule lifecycle and governance

Rules should have an owner, a purpose, and a review date. Changes go through a staged process: write the intent, implement in a lab, test with traffic, deploy, then review periodically. Over time, rules accumulate; [[Firewall-Auditing]] explains how to find shadowed, duplicate, and stale rules. Automation can validate that every rule matches an approved template before deployment, which is developed in the automation section of this module.

## Translating one rule across platforms

The fastest way to build fluency is to express the same rule in several syntaxes. Take the requirement "allow TCP 443 from the management subnet `192.168.56.0/24` to the host `10.0.30.20`":

```bash
# iptables
sudo iptables -A INPUT -s 192.168.56.0/24 -d 10.0.30.20 -p tcp --dport 443 -j ACCEPT

# nftables
sudo nft add rule inet filter input ip saddr 192.168.56.0/24 ip daddr 10.0.30.20 tcp dport 443 accept

# UFW
sudo ufw allow from 192.168.56.0/24 to 10.0.30.20 port 443 proto tcp
```

```cisco
! Cisco IOS extended ACL
permit tcp 192.168.56.0 0.0.0.255 host 10.0.30.20 eq 443
```

```powershell
# Windows Defender Firewall
New-NetFirewallRule -DisplayName "Lab Mgmt to Web" -Direction Inbound `
  -Protocol TCP -LocalPort 443 -RemoteAddress 192.168.56.0/24 -Action Allow
```

The concepts map exactly: source, destination, protocol, port, action. The syntax differs. Notice the Cisco wildcard mask `0.0.0.255`, which is the inverse of the `/24` subnet mask (see [[Subnet-Masks]]), and the fact that Windows expresses the destination as the local address of the host where the rule runs.

When translating rules, also translate the assumptions. A rule that works on a host firewall uses the INPUT chain; the same policy on a network firewall uses FORWARD or an interface access group. A stateful platform needs only the forward direction; a stateless one also needs a return rule.[[Stateless-Filtering]] explains that difference.

## Documenting rules

A rule without documentation is an unknown. Where the platform supports comments, use them; where it does not, keep a separate register. A good register records:

- rule identifier or line number;
- plain-language purpose;
- owner and contact;
- date added and last reviewed;
- associated change request or ticket;
- expected traffic pattern, so future auditors can tell if it is still needed.

On Cisco IOS, `remark` lines inside an ACL provide documentation. On UFW, the `comment` argument does the same. On nftables and iptables, comments can be added with the `comment` extension where supported; otherwise maintain the register externally. [[Firewall-Auditing]] uses this information to decide which rules can be removed.

## Common rule patterns

Several patterns recur in real policies.

- Management allowlist: permit SSH or RDP only from the management subnet, placed near the top and logged.
- Service publication: permit one port to one DMZ address, paired with NAT rules that match the translated address.
- Explicit deny with log: place before broad allows so it generates evidence, or at the bottom to catch the unexpected.
- Anti-spoofing: deny inbound packets whose source address could not legitimately arrive on that interface, using RFC 2827 principles.
- Egress restriction: permit only required destinations and ports outbound, blocking common abuse paths such as outbound SMTP from hosts that are not mail servers.
- Established traffic: a single stateful accept near the top that removes the need for per-service return rules.

Each pattern should be tested with a packet whose fields you wrote down in advance. A pattern that is never tested is an assumption.

## Advanced rule forms

Some platforms support rules beyond simple address and port matching.

- Time-based rules apply only during defined windows, useful for contractor access. They add complexity because policy behaviour changes with the clock.
- User or group rules tie policy to identity rather than address, as in NGFW and some Windows rules. This aligns with [[Zero-Trust-Network-Architecture]].
- Rate-limiting rules restrict how many connections a source may open, mitigating scanning and brute force. Rate limiting is a mitigation, not a fix, and must be tuned to avoid harming legitimate users.
- Content rules inspect application data, as in [[Web-Application-Firewalls]].

These forms increase expressiveness but also hide behaviour. Prefer the simplest rule that solves the problem; add advanced conditions only when a plain address-and-port rule cannot express the requirement.

## Verification checklist for any rule change

1. Save the current configuration and confirm rollback.
2. Write the rule in plain language and identify the first-match position.
3. Check that management access remains allowed.
4. Generate allowed and denied test traffic from lab hosts.
5. Check counters and logs.
6. Document what changed and why.

## References

- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, September 2009. Accessed 2026-11-23.
- [iptables Manual](https://www.man7.org/linux/man-pages/man8/iptables.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [nftables Wiki: Quick Start](https://wiki.nftables.org/wiki-nftables/index.php/Quick_start/nftables_examples) — nftables project, current. Accessed 2026-11-23.
- [Ubuntu Server Guide: Firewall](https://documentation.ubuntu.com/server/how-to/security/firewall/) — Canonical, current. Accessed 2026-11-23.
- [Microsoft Learn: New-NetFirewallRule](https://learn.microsoft.com/en-us/powershell/module/netsecurity/new-netfirewallrule) — Microsoft, current. Accessed 2026-11-23.
- [Cisco: Configuring IP Access Lists](https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
- [pfSense Documentation: Firewall Rule Methodology](https://docs.netgate.com/pfsense/en/latest/firewall/rule-methodology.html) — Netgate, current. Accessed 2026-11-23.
