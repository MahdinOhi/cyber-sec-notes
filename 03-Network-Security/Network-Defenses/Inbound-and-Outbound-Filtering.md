---
title: Inbound and Outbound Filtering
aliases:
  - Ingress and Egress Filtering
  - Directional Firewall Policy
tags:
  - network-security
  - firewalls
  - ingress
  - egress
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Inbound and Outbound Filtering

> [!info]+ Key idea
>
> Firewalls filter traffic in both directions: inbound (ingress) controls who can reach your systems, and outbound (egress) controls what your systems can reach. Good designs apply least privilege to both, because egress filtering stops malware from calling home and prevents your network from being used to attack others.

## Two directions, two jobs

Inbound filtering protects resources from untrusted sources. It is the direction people think of first: allow HTTPS to the DMZ, deny everything else from the internet. Outbound filtering controls traffic leaving your network. Its purposes are less obvious but equally important.

- Prevent data exfiltration by limiting where internal hosts can send data.
- Block command-and-control traffic from malware, which often uses unusual ports or destinations.
- Stop compromised hosts from participating in attacks on others (ingress filtering by your provider and egress filtering by you are complementary; see RFC 2827).
- Enforce policy such as blocking peer-to-peer or unauthorized cloud services.

Many organizations filter inbound carefully and leave outbound open. That gap is why malware can often communicate freely once it gets in. [[Zero-Trust-Network-Architecture]] and [[Network-Defense-in-Depth]] both argue for controlling both directions.

## How direction is represented

| Platform | Inbound | Outbound | Through traffic |
|---|---|---|---|
| iptables | INPUT chain | OUTPUT chain | FORWARD chain |
| nftables | input hook | output hook | forward hook |
| UFW | `deny incoming` / `allow in` | `allow outgoing` | routed traffic via policy |
| Windows | `-Direction Inbound` | `-Direction Outbound` | not applicable on host |
| Cisco IOS | `ip access-group ... in` | `ip access-group ... out` | applied per interface |
| pfSense | Rules on WAN/DMZ interfaces | Rules on LAN interface | governed by interface rules |

The host firewalls (iptables, nftables on a host, Windows) distinguish traffic destined for the machine from traffic passing through it. Network firewalls (Cisco, pfSense) attach rules to interfaces and directions. Understanding the mapping prevents applying a rule to the wrong chain.

```mermaid
flowchart LR
    EXT["External network"]
    FW["Firewall"]
    INT["Internal network"]
    LOCAL["Firewall itself"]

    EXT -->|"inbound: WAN in / INPUT"| FW
    FW -->|"outbound: WAN out / OUTPUT"| EXT
    EXT -->|"forward: through traffic"| FW
    FW -->|"forward: through traffic"| INT
    INT -->|"egress from LAN"| FW
    FW --> LOCAL
```

The diagram separates three kinds of traffic: traffic to the firewall itself, traffic passing through it, and traffic from internal hosts leaving. A rule for one kind does not affect the others. A common mistake is writing an INPUT rule expecting it to filter traffic being routed through the device; that traffic uses FORWARD.

## Inbound filtering in practice

### iptables

```bash
# Purpose: inbound policy on a lab host (Ubuntu 24.04)
sudo iptables -P INPUT DROP
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -s 192.168.56.0/24 -p tcp --dport 22 -m conntrack --ctstate NEW -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -m conntrack --ctstate NEW -j ACCEPT
```

Only management SSH and HTTPS are accepted; everything else inbound is dropped. Verify with `sudo iptables -L INPUT -n -v`.

### Windows

```powershell
# Purpose: inbound rule scoped to management subnet (Windows Server 2022)
New-NetFirewallRule -DisplayName "Lab Inbound SSH" `
  -Direction Inbound -Protocol TCP -LocalPort 22 `
  -RemoteAddress 192.168.56.0/24 -Action Allow
Get-NetFirewallRule -DisplayName "Lab Inbound SSH" | Format-List DisplayName,Direction,Action
```

`-Direction Inbound` is the key parameter. Rollback: `Remove-NetFirewallRule -DisplayName "Lab Inbound SSH"`.

## Outbound filtering in practice

### nftables

```bash
# Purpose: restrict outbound destinations on a lab host (Ubuntu 24.04, nftables 1.0.x)
sudo nft add table inet egress
sudo nft add chain inet egress output '{ type filter hook output priority 0; policy accept; }'
sudo nft add rule inet egress output ct state established,related accept
sudo nft add rule inet egress output ip daddr 10.0.30.0/24 tcp dport 5432 accept
sudo nft add rule inet egress output tcp dport 25 drop
```

This allows established traffic and a specific database connection, but blocks outbound SMTP, a common path for spam and malware. A default-accept output policy keeps other traffic working; to enforce strict egress, change it to `policy drop` and add only required allows. Verification: attempt an SMTP connection from the host and confirm it fails, then check `nft list ruleset`. Rollback: `sudo nft delete table inet egress`.

> [!warning]+ Access-affecting rule set
>
> A default-drop output policy can break DNS updates, package downloads, NTP, and management callbacks. Build the allowlist while the policy is permissive, then switch to drop. Keep console access and snapshot the VM. Roll back by deleting the table or restoring the saved ruleset.

### Windows outbound rule

```powershell
# Purpose: block outbound SMTP from a lab host (Windows 11 23H2)
New-NetFirewallRule -DisplayName "Lab Block Outbound SMTP" `
  -Direction Outbound -Protocol TCP -RemotePort 25 -Action Block
Get-NetFirewallRule -DisplayName "Lab Block Outbound SMTP" | Select-Object DisplayName,Direction,Action
```

Rollback: `Remove-NetFirewallRule -DisplayName "Lab Block Outbound SMTP"`. Because Windows is stateful, allowed outbound connections still permit their inbound replies.

### Cisco IOS egress ACL

```cisco
! Purpose: egress filter preventing spoofed source addresses (Cisco IOS 15.x, lab only)
ip access-list extended EGRESS-FILTER
 permit ip 10.0.0.0 0.0.0.255 any
 deny ip any any log
!
interface GigabitEthernet0/1
 description LAB-LAN-FACING
 ip access-group EGRESS-FILTER in
```

Applied inbound on the LAN-facing interface, this permits only traffic sourced from the internal range and logs anything else, which implements anti-spoofing. Rollback: `no ip access-group EGRESS-FILTER in`. Keep console access.

## Packet test cases

| Packet | Direction | Source | Destination | Port | Expected |
|---|---|---|---|---|---|
| 1 | Inbound | `192.168.56.10` | firewall | 22 | Allow |
| 2 | Inbound | `203.0.113.99` | firewall | 22 | Deny |
| 3 | Outbound | firewall | `10.0.30.20` | 5432 | Allow |
| 4 | Outbound | firewall | mail server | 25 | Deny |
| 5 | Inbound | `10.0.0.50` | DMZ web | 443 | Allow (forward chain) |
| 6 | Outbound | internal host | internet | 443 | Allow |

Test each from lab hosts and confirm counters. Packet 3 succeeds because of the specific database allow; packet 4 fails because of the SMTP block.

## State and direction

Stateful firewalls relax direction rules: an outbound request automatically permits the inbound reply. This means you do not need an inbound rule for every outbound connection. However, state does not help when a connection is initiated inbound; that still requires an inbound allow.

An important subtlety: a default-drop INPUT with an established/related rule allows replies to outbound connections, but not new inbound connections. This is the desired behaviour. If you omit the established rule, all replies are dropped and outbound browsing breaks.

## Common mistakes

- Applying an inbound rule to the FORWARD chain, so it never filters through traffic.
- Filtering inbound but leaving outbound open, allowing exfiltration and C2.
- Blocking SMTP or DNS outbound without considering legitimate services such as mail relays.
- Forgetting that a default-drop output policy also blocks NTP and package updates.
- Allowing all high ports outbound from any host, which malware can use.

## Verification checklist

1. Identify which chain, hook, or interface direction each rule belongs to.
2. Test one allowed and one denied flow in each direction.
3. Confirm replies to allowed outbound connections work without explicit inbound rules.
4. Check counters and logs for both directions.
5. Confirm anti-spoofing: traffic with a source address that cannot be valid on an interface is dropped.

## References

- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, September 2009. Accessed 2026-11-23.
- [RFC 2827: Network Ingress Filtering](https://www.rfc-editor.org/rfc/rfc2827) — IETF, May 2000. Accessed 2026-11-23.
- [iptables Manual](https://www.man7.org/linux/man-pages/man8/iptables.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [nftables Wiki: Quick Start](https://wiki.nftables.org/wiki-nftables/index.php/Quick_start/nftables_examples) — nftables project, current. Accessed 2026-11-23.
- [Microsoft Learn: New-NetFirewallRule](https://learn.microsoft.com/en-us/powershell/module/netsecurity/new-netfirewallrule) — Microsoft, current. Accessed 2026-11-23.
- [Cisco: Configuring IP Access Lists](https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
- [pfSense Documentation: Firewall Rule Methodology](https://docs.netgate.com/pfsense/en/latest/firewall/rule-methodology.html) — Netgate, current. Accessed 2026-11-23.
