---
title: Network Trust Boundaries
aliases:
  - Trust Zones in Networks
  - Trust Boundary Design
tags:
  - network-security
  - fundamentals
  - trust
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Trust Boundaries

> [!info]+ Key idea
>
> A trust boundary is a line where the assumptions about data, identity, or authority change. Every crossing must be checked by a control; where no check exists, the two sides are effectively one system no matter how the diagram labels them.

## Trust versus trustworthy

The host-side treatment in [[Security-Boundaries-and-Trust-Boundaries]] makes an important distinction: "trusted" means a component has been placed inside the security assumption, not that it deserves trust. A trusted router that is compromised is more dangerous than an untrusted one, because the rest of the network relies on it. The same applies to network zones. Calling the internal LAN "trusted" does not make it safe; it means the design has decided not to check traffic there.

A trusted computing base (TCB) is the set of components that must be correct for the system's security to hold. In a host, it is the kernel and security-critical code. In a network, the TCB includes devices whose compromise defeats the entire design: the perimeter firewall, core router, RADIUS server, certificate authority, management platform, and any device that can rewrite policy. Keeping the TCB small and well defended is a design goal. A network where every switch can alter ACLs has a large TCB; a network where only two hardened devices can do so has a smaller one.

## Kinds of network boundary

| Boundary type | Where it appears | Typical enforcement |
|---|---|---|
| Physical | Building, rack, cable, console port | Locks, port security, tamper seals |
| Link / Layer 2 | VLAN, switch port, wireless SSID | VLAN tagging, 802.1Q trunk limits, WPA3, 802.1X |
| Network / Layer 3 | Subnet, interface, VRF | ACL, firewall, routing policy |
| Administrative | Management network versus data network | Separate interfaces, jump host, source restrictions |
| Protocol | Between a client and a server protocol exchange | TLS, IPsec, DNSSEC, routing authentication |
| Identity | Between an unknown device and an admitted device | 802.1X, MAB, certificate validation |
| Organisational | Between company and third party or cloud | Site-to-site VPN, peering policy, contract controls |

A single physical cable can carry several logical boundaries. A trunk port may carry staff, guest, and management VLANs; unless trunk allowed lists and native VLAN handling are correct, those boundaries can be crossed at Layer 2. See [[Network-Segmentation]] for the mechanisms.

## Implicit trust

Implicit trust exists when a component accepts information without verification because of where it came from. Networks are full of it:

- ARP accepts reply mappings without proof ([[ARP]]).
- DHCP clients initially accept offers from any server on the link ([[DHCP]]).
- Hosts accept a default gateway advertised by a router or DHCP server ([[Default-Gateway]]).
- Many internal services accept any source address on the local subnet.
- Management interfaces trust connections from "internal" addresses.
- Routing protocols may accept adjacencies from any reachable neighbour ([[BGP]], [[OSPF]]).

Implicit trust is not always a mistake. It is a reasonable simplification inside a tightly controlled lab. It becomes dangerous at a boundary that an adversary can reach. The design task is to find every implicit trust that crosses a boundary and either verify the information or narrow the boundary.

> [!important]+ The boundary is where verification must happen
>
> If a guest device can send ARP replies into the staff VLAN, the ARP trust assumption has crossed a boundary without a check. The fix is either to enforce the boundary (Dynamic ARP Inspection) or to make the assumption safe (cryptographic peer authentication). Adding more logging does not fix the crossing.

## Boundary violations

A boundary violation is any path that bypasses the intended check. Common examples:

- A rogue device plugged into an unused switch port that is still in the data VLAN.
- A guest SSID accidentally bridged to the staff VLAN instead of its own VLAN.
- A trunk carrying all VLANs to an access switch where a user port can reach them.
- A second, undocumented default route that sends traffic around the firewall.
- A VPN client that becomes a bridge into the internal network without policy enforcement.
- A management interface bound to `0.0.0.0` instead of the management VLAN address.
- A firewall rule written as `permit ip any any` that was meant to be temporary.
- A shared administrative account that makes identity meaningless across zones.

Each violation has a design cause and an implementation cause. The design may have failed to state that unknown ports are denied; the implementation may have left a port enabled. [[Network-Security-Policies]] covers the rule discipline that prevents the last two examples.

## A reference diagram

The diagram shows two trust zones and several crossings. Solid lines are data paths; dashed lines are control or verification paths.

```mermaid
flowchart TD
    Internet["Untrusted: Internet"]
    Edge["Boundary 1: edge firewall<br/>stateful policy and egress filter"]
    DMZ["Trust zone: DMZ<br/>public services"]
    Boundary2["Boundary 2: internal firewall<br/>DMZ to server policy"]
    Users["Trust zone: users<br/>staff and guest separated"]
    Servers["Trust zone: servers<br/>application and database"]
    Mgmt["Trust zone: management<br/>jump host and NMS"]
    RAD["Identity service<br/>RADIUS and certificates"]

    Internet --> Edge
    Edge --> DMZ
    Edge --> Boundary2
    Boundary2 --> Users
    Boundary2 --> Servers
    Boundary2 --> Mgmt
    DMZ -->|"narrow, logged"| Servers

    Edge -.->|"logs and alerts"| Mgmt
    Users -.->|"802.1X decision"| RAD
    Mgmt -.->|"administrative session"| Servers
```

Important parts of the diagram:

- Boundary 1 is the internet edge. Both inbound and outbound traffic are checked; egress filtering is part of the boundary, not an afterthought.
- Boundary 2 separates the DMZ and user zones from servers. The DMZ-to-server path is deliberately narrow and logged because a compromised public server must not have free access to databases.
- Management is a separate zone. Administrative sessions cross an explicit boundary and originate from a jump host, not from arbitrary user devices.
- Identity is a control path: the 802.1X decision at the access layer depends on RADIUS. If RADIUS fails, policy must define whether the port fails closed or fails into a quarantine state; see [[Network-Access-Control]].

## Small office example

The office has three trust zones: staff, guest, and management. The boundary between guest and staff is the router's inter-VLAN ACL; the boundary between staff and management is a second ACL allowing only the designated admin workstation. The NAS management interface lives in the management zone. An implicit trust remains: staff devices accept DHCP offers from any server on the staff VLAN. Since only the router is connected there and the switch has DHCP snooping enabled, the assumption is acceptable. A user plugging a personal router into a spare wall socket would violate it; port security and an 802.1X policy address that.

## Enterprise example

An enterprise adds zone pairs for partners, remote users, payment systems, and cloud workloads. The trust boundary between the on-premises network and a cloud virtual network runs through a site-to-site tunnel; the design states which prefixes are accepted from the cloud and whether cloud workloads can initiate connections back. The management zone is reachable only through a jump host with multifactor authentication, and all management traffic is logged.

The TCB is explicit: two perimeter firewalls, two core routers, the RADIUS cluster, the certificate authority, and the network management platform. Every other device is treated as potentially compromiseable. That assumption drives segmentation: a compromised access switch should not be able to change core ACLs. [[Zero-Trust-Architecture]] takes the same assumption further by removing implicit trust from zone membership itself.

## Verifying boundaries in the lab

Commands reveal whether the boundaries in the diagram match reality. On Cisco IOS 15.x:

```cisco
show vlan brief
show ip interface brief
show ip access-lists
```

`show vlan brief` shows which ports belong to which VLAN; `show ip interface brief` shows Layer 3 interfaces and status; `show ip access-lists` shows configured ACL entries and hit counts. Read-only commands, no rollback needed. An unexpected port in the management VLAN or an ACL with zero hits on a rule that should be busy is a finding.

On Linux, the routing table shows where traffic actually goes:

```bash
ip route show
ip route get 10.0.0.30
```

`ip route get` reports the source address and output interface for a destination without sending a packet, which is useful for proving that a second route is not sending traffic around a firewall. Full options are in the ip-route manual page.

On Windows, a service bound to every interface crosses a boundary it should not:

```powershell
Get-NetTCPConnection -State Listen | Where-Object LocalAddress -eq '0.0.0.0'
```

This filters listening sockets bound to all interfaces. Expected output is a list of ports and process IDs; an empty result means no such sockets. Privileges: normal user for listing; elevation may be needed for process names. No state is changed.

> [!warning+] Access-affecting changes
>
> Moving a port between VLANs, adding an ACL, or changing a default route can cut your own connection. In a lab, save the running configuration, keep a console or out-of-band path, and prepare a rollback before making changes. Never test on a shared network.

## Design versus implementation

The design states where boundaries exist and what may cross them. The implementation must enforce them on the exact interfaces and protocols involved. A design that says "management is isolated" is satisfied only when the management interface is addressed on the correct VLAN, the ACL source list is correct, the rule order is correct, and verification from a user VLAN fails. [[Network-Security-Architecture]] gives the reference layout; [[Security-Zones]] turns boundaries into zone policies; [[Network-Security-Assessment]] provides the evidence checklist.

## References

- "Security Boundaries and Trust Boundaries" — vault companion series, `02-System-Security/System-Security-Fundamentals/`, 2026. Local note. Accessed 2026-11-23.
- "The Protection of Information in Computer Systems" — Jerome H. Saltzer and Michael D. Schroeder, Proceedings of the IEEE, 63(9), 1975. https://doi.org/10.1109/PROC.1975.9939. Accessed 2026-11-23.
- "Guidelines on Firewalls and Firewall Policy" (SP 800-41 Rev. 1) — NIST, 2009. https://doi.org/10.6028/NIST.SP.800-41r1. Accessed 2026-11-23.
- "ip-route(8) — Linux manual page" — man-pages project, 2026. https://man7.org/linux/man-pages/man8/ip-route.8.html. Accessed 2026-11-23.
- "Get-NetTCPConnection (NetTCPIP)" — Microsoft, PowerShell reference, updated 2025. https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection. Accessed 2026-11-23.
- "Zero Trust Architecture" (SP 800-207) — NIST, 2020. https://doi.org/10.6028/NIST.SP.800-207. Accessed 2026-11-23.
