---
title: Network Defense in Depth
aliases:
  - Layered Network Defense Implementation
  - Implementing Defense in Depth
tags:
  - network-security
  - defense
  - architecture
  - layers
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Defense in Depth

> [!info]+ Key idea
>
> Defense in depth means placing several independent controls along an attacker's path so that no single failure is fatal. This note is the implementation companion to the concept note `Defense-in-Depth-Networks.md` in Security-Fundamentals: it shows which device enforces which layer, how the layers are configured, and how to verify they actually work together.

## From concept to implementation

The concept note `Defense-in-Depth-Networks.md` in Security-Fundamentals explains why layers are better than a single barrier. This note answers the practical question: what do you configure, on which device, and in what order?

The short answer is that every layer must be assigned to a concrete enforcement point and a concrete policy. A layer with no device behind it is only a diagram. The table below maps the common layers to devices you can actually configure in a lab.

| Layer | Enforcement point | Concrete policy |
|---|---|---|
| Perimeter | Edge router or firewall | Permit only required inbound ports; default deny |
| Zone boundary | Firewall or layer 3 switch ACL | DMZ cannot initiate to LAN; LAN to DMZ restricted |
| Internal segmentation | Core switch ACLs or firewall | Users cannot reach server management ports |
| Host | Host firewall (ufw, Windows Firewall) | Only required local ports listening |
| Identity | RADIUS / 802.1X via [[NAC-Implementation]] | Only authenticated devices get network access |
| Detection | IDS/IPS and flow monitoring | Alert on scans and unusual east-west flows |
| Data | Encryption and access control | Sensitive data unreadable even if host is reached |

> [!tip]+ The golden rule of layering
>
> Each layer should assume the layer outside it has already failed. If the edge firewall is misconfigured, the host firewall must still block the port. If the host is compromised, segmentation must still prevent lateral movement.

## A layered reference topology

The diagram below shows a small organization with three trust zones and controls at each boundary. It is deliberately explicit so you can map every arrow to a device you could configure.

```mermaid
flowchart TD
    INET["Internet"]
    EDGE["Edge firewall<br/>inbound filtering + NAT"]
    DMZ["DMZ<br/>web server with host firewall"]
    CORE["Core switch<br/>inter-VLAN ACLs"]
    LAN["User LAN<br/>host firewalls + NAC"]
    SRV["Server VLAN<br/>restricted management access"]
    MON["Monitoring<br/>IDS + flow collector"]

    INET --> EDGE
    EDGE -->|"HTTP/HTTPS only"| DMZ
    EDGE -.->|"SPAN / mirror"| MON
    DMZ -->|"narrow DB flow"| SRV
    LAN --> CORE
    CORE -->|"ACL permits web, denies SMB to servers"| SRV
    CORE --> EDGE
    DMZ --> MON
    LAN --> MON
```

Three things to notice in the diagram. First, the monitoring system receives copies of traffic from more than one point, because a single sensor cannot see everything in a segmented network. Second, the DMZ-to-server flow is narrow, even though both are "internal" from a casual viewpoint. Third, user traffic to the server VLAN passes through a core ACL, so a compromised laptop cannot directly reach server management ports. These choices are the practical meaning of layered defense.

## Layer 1: perimeter filtering

The perimeter is the first place to reduce noise. The policy is almost always default deny inbound, with a small allowlist for publicly needed services. On a Linux edge firewall using nftables, a minimal starting policy looks like this.

```bash
# Purpose: establish a default-deny inbound policy on a lab edge firewall (Ubuntu 24.04, nftables 1.0.x)
sudo nft add table inet filter
sudo nft add chain inet filter input '{ type filter hook input priority 0; policy drop; }'
sudo nft add chain inet filter forward '{ type filter hook forward priority 0; policy drop; }'
sudo nft add rule inet filter input ct state established,related accept
sudo nft add rule inet filter input iif lo accept
sudo nft add rule inet filter input tcp dport 22 ct state new accept
```

Each line matters. The `input` chain handles traffic to the firewall itself, while `forward` handles traffic passing through it. The policy `drop` is the default-deny posture. The `ct state established,related accept` rule implements stateful behavior, allowing replies to connections the firewall already knows about. Loopback is allowed so local services keep working. SSH is permitted so you retain management access.

> [!warning]+ Access-affecting rule set
>
> Applying a default-drop policy can immediately cut off SSH and remote access. Before running anything like the above: keep an existing console or out-of-band session open, take a VM snapshot, and schedule a short auto-rollback. On UFW the rollback is `sudo ufw disable`; on iptables it is `sudo iptables -F` followed by restoring your saved policy; on Cisco IOS, reload from configuration mode with `reload in 5` before committing.

Equivalent logic with UFW on an Ubuntu host is shorter:

```bash
# Purpose: set sane host defaults and allow SSH (Ubuntu 24.04)
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp comment 'lab SSH management'
sudo ufw enable
sudo ufw status verbose
```

Expected output of `ufw status verbose` includes `Default: deny (incoming), allow (outgoing)` and the SSH rule. If you are connected by SSH, `sudo ufw allow 22/tcp` must come before `sudo ufw enable`, or you will disconnect yourself.

## Layer 2: zone boundaries and segmentation

A perimeter firewall protects the edge; it does nothing about an attacker already inside. The second layer divides the internal network. This is implemented with VLANs (see [[VLAN-Fundamentals]]), subnets (see [[Subnet-Masks]]), and ACLs on a layer 3 switch or firewall.

A Cisco IOS ACL that prevents the user VLAN from reaching server management ports might be:

```cisco
! Purpose: deny users access to server management, permit other traffic (Cisco IOS 15.x, lab only)
ip access-list extended USER-TO-SRV
 deny tcp 10.0.0.0 0.0.0.255 any eq 22
 deny tcp 10.0.0.0 0.0.0.255 any eq 3389
 permit ip 10.0.0.0 0.0.0.255 any
!
interface Vlan20
 ip access-group USER-TO-SRV in
```

The ACL is applied inbound on the user VLAN interface. Because Cisco ACLs are evaluated top-down and end with an implicit deny, the final `permit ip` is required to avoid blocking everything else. If you omit it, all user traffic dies. The rollback is to remove the access group and then the ACL, and to have console access ready.

On a pfSense firewall the same idea is expressed as firewall rules on the LAN interface: a rule with source `10.0.0.0/24`, destination `Server VLAN`, port `22`, action `Block`, placed above a general `Allow LAN to any` rule. Rule order matters there too; pfSense evaluates top-down and stops at the first match.

## Layer 3: host firewalls

The host layer is the last control before the application. On Linux, ufw or nftables limits which ports are reachable. On Windows, Defender Firewall with PowerShell does the same.

```powershell
# Purpose: allow only lab SSH from the management subnet on a Windows host (Windows 11 23H2)
New-NetFirewallRule -DisplayName "Lab SSH from Mgmt" `
  -Direction Inbound -Protocol TCP -LocalPort 22 `
  -RemoteAddress 192.168.56.0/24 -Action Allow
Get-NetFirewallRule -DisplayName "Lab SSH from Mgmt" | Format-List Name,Enabled,Direction,Action
```

`New-NetFirewallRule` creates a rule scoped to a source subnet; `Get-NetFirewallRule` verifies it exists and is enabled. Note that Windows Defender Firewall is stateful by default, so return traffic is handled automatically. The rollback command is `Remove-NetFirewallRule -DisplayName "Lab SSH from Mgmt"`.

The layered result is that a public web service is filtered at the edge, restricted to the DMZ by a zone rule, protected by a local host firewall, and monitored by an IDS. An attacker must defeat all four.

## Layer 4: identity and detection

Controls that identify users and devices are a separate layer from controls that filter packets. [[NAC-Implementation]] explains 802.1X and RADIUS, which prevent an unknown device from joining the LAN at all. [[Zero-Trust-Network-Architecture]] goes further by removing the idea that network location alone grants trust.

Detection is a layer because prevention is never perfect. An IDS sensor on a mirror port can alert on scanning or unusual east-west traffic even when no firewall rule fired. The key design decision is sensor placement: in a segmented network you need multiple sensors or a flow collector that sees every segment. This is covered in the IDS/IPS and monitoring sections of this module.

## Verification: proving the layers work

A layer is only real if you have tested it. A simple verification matrix for the lab is:

| Test | From | To | Expected result | Layer verified |
|---|---|---|---|---|
| curl to public web | internet VM | DMZ web | success | perimeter allow |
| curl to internal host | internet VM | LAN host | timeout or refused | perimeter deny |
| SSH from user LAN to server | user VM | server VLAN | refused | segmentation |
| nmap of web host | external VM | DMZ web | only 80, 443 open | host firewall |
| ping sweep to server VLAN | compromised lab VM | server VLAN | blocked + IDS alert | segmentation + detection |

Use tools only against your own lab hosts. A successful test is one where the expected result matches the observed result; anything else is a misconfiguration to investigate with [[Firewall-Troubleshooting]].

## Failure scenarios and trade-offs

Layered defense is not free. Every additional control adds latency, configuration surface, and a place for mistakes.

- Overlapping controls can conflict. A host firewall that blocks the health-check port makes a load balancer mark the server dead even though the network firewall allows it. Fix by documenting which layer owns each rule.
- Stateful devices can disagree. Asymmetric routing, where the return path bypasses the firewall that saw the outbound packet, causes a stateful firewall to drop legitimate replies. Design routing so both directions cross the same device, or accept the need for state synchronization.
- More layers mean more logs. Without correlation, investigation becomes slow. Plan a collector and a retention policy from the start.
- Encryption reduces visibility. If TLS is terminated at the DMZ, the WAF can inspect requests; if it is passed through, only the endpoint can see content. Choose deliberately.

## Enterprise deployment and automation

At enterprise scale, layers are deployed through templates rather than by hand. Infrastructure as code tools push identical ACLs and firewall rules to many devices, and a review pipeline checks them before deployment. The idea is to make the secure configuration the easy configuration.

Automation also helps verification. A scheduled script can compare the running configuration with the approved baseline and flag drift. The notes [[Firewall-Auditing]] and `Firewall-Rule-Validation.md` in the automation section of this module develop this further. NIST SP 800-41 Rev. 1 emphasises that firewall policy must be centrally managed and regularly reviewed; layering without governance decays over time.

## Limitations to remember

Defense in depth reduces probability and impact; it does not create perfect security. A determined attacker with valid credentials, zero-day exploit, and time can still succeed. The goal is to raise cost, shorten detection time, and contain the blast radius. Measure those outcomes rather than counting the number of controls.

## References

- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, September 2009. Accessed 2026-11-23.
- [NIST SP 800-207: Zero Trust Architecture](https://doi.org/10.6028/NIST.SP.800-207) — NIST, August 2020. Accessed 2026-11-23.
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, February 2007. Accessed 2026-11-23.
- [Cisco IOS Security Configuration Guide: ACLs](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_data_acl/configuration/15-mt/sec-data-acl-15-mt-book.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
- [nftables Wiki: Quick Start](https://wiki.nftables.org/wiki-nftables/index.php/Quick_start/nftables_examples) — nftables project, current. Accessed 2026-11-23.
- [Ubuntu Server Guide: Uncomplicated Firewall](https://documentation.ubuntu.com/server/how-to/security/firewall/) — Canonical, current. Accessed 2026-11-23.
