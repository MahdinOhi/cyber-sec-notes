---
title: Network Security Architecture
aliases:
  - Security Architecture Overview
  - Layered Network Architecture
tags:
  - network-security
  - fundamentals
  - architecture
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Security Architecture

> [!info]+ Key idea
>
> Network security architecture is the map of zones, paths, trust decisions, and control placements that decides how traffic may move. A good architecture makes the desired behaviour obvious and the undesired behaviour impossible, even when individual devices are imperfect.

## What an architecture is, and what it is not

An architecture is a description of structure: the parts of the system, their responsibilities, the connections between them, and the rules that govern those connections. It is not a rack diagram, a list of IP addresses, or a copy of a firewall configuration. Those are implementations of an architecture. The architecture answers why a control exists and what it protects; a configuration answers how the device enforces it.

The distinction matters because a network can be configured correctly against a bad architecture and still be insecure. If the design places accounting, guest Wi-Fi, and server management in one broadcast domain, no amount of careful ACL entry will create containment that the structure never provided. Conversely, a strong architecture can be defeated by a single misapplied rule. Both layers need their own review, as set out in [[Introduction-to-Network-Security]].

This note is the overview. The detailed design treatment lives in Module 3's [[Secure-Network-Architecture]], which this note deliberately does not duplicate.

## A layered reference model for security

Students already know the OSI model from [[OSI-Model]] and the TCP/IP model from [[TCP-IP-Model]]. Those models describe how data is encapsulated and moved. A security architecture adds a second, orthogonal layering: not "which layer of the packet" but "which layer of trust".

| Security layer | Typical location | Typical controls | Notes that develop it |
|---|---|---|---|
| Physical and link | Cable, fibre, Wi-Fi radio, switch port | Port security, 802.1X, physical access control, WPA3, MACsec | [[Network-Access-Control]], Module 4 |
| Network and routing | Router, Layer 3 switch, VRF | ACLs, default-deny routing, route filtering, segmentation | [[Network-Segmentation]], [[Routing-Tables]] |
| Transport and session | Firewall, load balancer, VPN gateway | Stateful filtering, NAT, TLS termination, IPsec | [[North-South-Traffic]], [[TLS]] |
| Application and identity | Proxy, WAF, RADIUS, directory | Authentication, authorisation, application inspection | [[Network-Security-Policies]], [[Zero-Trust-Architecture]] |
| Visibility and response | Taps, SPAN, collectors, SIEM | IDS, flow records, log correlation, baselines | [[Network-Monitoring]], [[Network-Security-Assessment]] |
| Governance | Process and people | Policy hierarchy, change control, lifecycle review | [[Network-Security-Policies]], [[Network-Security-Lifecycle]] |

Each layer can fail independently. A strong identity layer does not rescue a flat network if the identity decision is made only at login and never enforced per flow. A strong perimeters does not rescue a network where an attacker can join a port and speak ARP to neighbours. Architecture is the practice of choosing how these layers complement rather than duplicate one another.

> [!important]+ Controls should be placed where the traffic is
>
> A control placed at the wrong point cannot see the traffic it is meant to judge. An ACL on a router interface only affects packets crossing that interface; a host firewall only affects packets entering or leaving that host; an IDS on a SPAN port only sees traffic forwarded to that port. Placement is an architectural decision, not a configuration detail.

## Control placement in a protected network

The following diagram shows a reference architecture with control points. It is a teaching model, not a vendor blueprint, but the placements correspond to real practice.

```mermaid
flowchart LR
    Internet["Internet"]
    Edge["Edge router<br/>ACLs, rate limiting"]
    FW["Perimeter firewall<br/>stateful rules, NAT, egress policy"]
    IDS1["Edge IDS sensor<br/>copy of edge traffic"]
    DMZ["DMZ<br/>web, DNS, mail relay"]
    Core["Core / distribution<br/>inter-VLAN routing, ACLs"]
    IDS2["Internal sensor<br/>east-west visibility"]
    Users["User VLANs"]
    Servers["Server VLANs"]
    Mgmt["Management VLAN<br/>out-of-band preferred"]
    RAD["RADIUS / 802.1X<br/>admission decision"]
    Log["Log and flow collector"]

    Internet --> Edge --> FW
    FW --> DMZ
    FW --> Core
    Core --> Users
    Core --> Servers
    Core --> Mgmt
    Edge -.-> IDS1
    Core -.-> IDS2
    Users -.-> RAD
    FW -.-> Log
    Core -.-> Log
    IDS2 -.-> Log
```

Reading the diagram:

- The edge router handles coarse controls and rate limits before traffic reaches the firewall. This reduces load on the more expensive stateful device.
- The perimeter firewall makes the north-south policy: which external clients reach which published services, and which internal hosts may initiate outbound sessions. See [[North-South-Traffic]].
- The DMZ holds systems that must be reachable from untrusted networks. It is a separate zone so a compromise there does not place the attacker on the internal LAN. See [[Security-Zones]].
- The core or distribution layer makes inter-VLAN decisions. This is the main east-west control point; without it, user VLANs can reach server VLANs directly. See [[East-West-Traffic]].
- Management has its own path, ideally out-of-band, so administrative traffic does not compete with user traffic and is not exposed to user VLANs.
- Identity (RADIUS) gates admission at the access layer, while sensors and collectors provide evidence. Neither replaces the other.

## Interaction of devices, protocols, services, and controls

Architecture becomes concrete when you trace one flow. Assume a lab user at `192.168.56.20` opens a browser to an internal web service at `10.0.0.30`.

1. The application creates an HTTP request. [[TCP]] opens a connection to destination port 80 and [[IP]] addresses it. The source and destination are in different subnets, so the host sends the frame to its default gateway; see [[Default-Gateway]] and [[Routing-Tables]].
2. [[ARP]] resolves the gateway's MAC address on the local link. A switch on the access layer forwards the frame only within the user VLAN; see [[VLAN-Fundamentals]].
3. The Layer 3 interface for the user VLAN applies its ACL. The rule set permits `192.168.56.0/24` to reach `10.0.0.30` on TCP 80 and denies other server ports.
4. A firewall between the user and server zones performs a stateful check, creates a session entry, and logs the flow. NAT is not needed because both addresses are private lab ranges; see [[NAT]].
5. A SPAN copy of the traffic reaches an IDS sensor, which compares it with signatures and a baseline.
6. The server's host firewall also permits port 80 from the user subnet. Response traffic follows the reverse path, and stateful devices allow it because it belongs to the existing session.

Notice that four things judged the same packets: switch VLAN membership, router ACL, firewall policy, and host firewall. Notice also that a failure at any one of them can be caught by another. That redundancy is deliberate and is the essence of [[Defense-in-Depth-Networks]].

## Design guidance versus implementation evidence

The table below is a compact way to separate the two activities that this module keeps contrasting.

| Question | Design artefact | Implementation evidence |
|---|---|---|
| Which zones exist? | Zone diagram and data-flow description | `show vlan` output, interface assignments, VRF list |
| What is allowed between zones? | Zone-to-zone policy matrix | Running ACL and firewall rulesets |
| Where are controls placed? | Architecture diagram with control points | Device inventory and interface configuration |
| How is identity established? | Admission and authentication design | RADIUS server config, 802.1X status |
| How is traffic observed? | Visibility plan | SPAN/tap configuration, sensor health, log counts |
| How does the network fail? | Failure-mode analysis | Failover test results, routing reconvergence logs |

Two commands illustrate the evidence side. On a Cisco IOS 15.x switch in the lab:

```cisco
show vlan brief
show ip interface brief
```

`show vlan brief` lists VLAN IDs, names, status, and the ports assigned to each; it answers whether the physical port is actually in the VLAN the design calls for. `show ip interface brief` lists Layer 3 interfaces with their IP addresses and administrative/operational status; it answers whether the intended gateway interfaces are up and addressed correctly. Neither command changes configuration. Output formatting varies by IOS version, so treat any printed table as illustrative. A common error is a port shown in VLAN 1 when the design assigned VLAN 10, which usually means the interface configuration was never applied or was overwritten.

On a Linux lab host with iproute2, the following confirms the path a packet would take:

```bash
ip route show
ip route get 10.0.0.30
```

`ip route show` lists the kernel routing table; `ip route get` resolves the route to a specific destination without sending a packet. The second command is especially useful for verifying policy routing: it reports the source address and output interface the kernel would choose. Full syntax, including `table`, `vrf`, and `fibmatch` options, is documented in the ip-route manual page. These are read-only commands; no rollback is needed.

> [!warning+] Access-affecting changes
>
> Commands that change VLAN membership, ACLs, or routing can cut your own access. In a lab, take a snapshot first, record the running configuration with `show running-config`, and keep a rollback plan (for example, restore the saved configuration and re-enable the management interface) before applying changes. Never experiment on a production device.

## Small office reference architecture

A twelve-person office with one router, one 24-port switch, one access point, and a NAS can use a three-zone architecture:

- VLAN 10 (staff): user devices, internet access, read/write access to the NAS.
- VLAN 20 (guest): internet only, no access to any internal device.
- VLAN 99 (management): router, switch management IP, NAS administration interface, reachable only from a designated admin workstation.

The architecture states that inter-VLAN routing is performed by the router with a default-deny ACL, that the management interface is not bound to all VLANs, and that the guest SSID maps to VLAN 20. The implementation must then match: correct port assignments, correct ACL order, and verification from a guest device. This example recurs in [[Security-Zones]] and [[Network-Segmentation]].

## Enterprise reference architecture

A two-site enterprise adds complexity without changing the principles:

- An internet edge with two routers and two firewalls for redundancy, with coarse filtering at the edge and stateful policy at the firewall.
- A DMZ holding public web, DNS, and mail relay services, with a separate path to the database tier that never traverses the internet.
- User zones separated by site and function, server zones separated by sensitivity, and a dedicated management zone reachable only from a jump host.
- A payment zone isolated to reduce PCI DSS scope; see [[Network-Security-Standards]].
- A monitoring fabric: taps at the edge and core, flow export from routers, and a central collector consumed by analysts.
- A remote-access gateway that terminates VPNs and subjects them to the same policy as internal zones.

The architecture explicitly forbids direct user-to-user VLAN traffic except through the core policy point, and forbids management traffic from user zones. Those two statements alone prevent whole classes of lateral movement discussed in [[Internal-Network-Security]].

## Relationship to Module 3

This note stops at principles and reference structure. Module 3's [[Secure-Network-Architecture]] turns the model into detailed design: specific device roles, high-availability options, routing design, and documented decision records. [[Network-Defense-in-Depth]] is the implementation counterpart to this module's [[Defense-in-Depth-Networks]]. Reading both in order prevents the common error of treating a diagram as a completed security control.

## References

- "Secure Network Architecture" (SP 800-207 related guidance and NIST network security publications) — NIST Computer Security Resource Center, current. https://csrc.nist.gov/. Accessed 2026-11-23.
- "Guidelines on Firewalls and Firewall Policy" (SP 800-41 Rev. 1) — NIST, 2009. https://doi.org/10.6028/NIST.SP.800-41r1. Accessed 2026-11-23.
- "Guide to Intrusion Detection and Prevention Systems" (SP 800-94) — NIST, 2007. https://doi.org/10.6028/NIST.SP.800-94. Accessed 2026-11-23.
- "ip-route(8) — Linux manual page" — Michael Kerrisk / man-pages project, 2026. https://man7.org/linux/man-pages/man8/ip-route.8.html. Accessed 2026-11-23.
- "The Protection of Information in Computer Systems" — Jerome H. Saltzer and Michael D. Schroeder, Proceedings of the IEEE, 63(9), 1975. https://doi.org/10.1109/PROC.1975.9939. Accessed 2026-11-23.
- "Cybersecurity Framework 2.0" — NIST, 2024. https://www.nist.gov/cyberframework. Accessed 2026-11-23.
