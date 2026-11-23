---
title: Basic Network Design
aliases:
  - Small Office Design Lab
  - Network Design Capstone
tags:
  - networking
  - packet-tracer
  - lab
  - design
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Basic Network Design

> [!info]+ Key idea
>
> Network design is the practice of choosing addresses, device roles, links, and boundaries before configuring anything. This capstone combines VLANs, trunking, router-on-a-stick, and static routing into one small office network with a remote branch.

Design decisions made early determine how easily a network can grow and be secured. Read [[Network-Topologies]], [[Subnetting-Fundamentals]], [[VLAN-Fundamentals]], [[Inter-VLAN-Routing]], and [[Static-Routing]] before starting this lab.

## Objective

Build a two-site network in which a headquarters switch carries two VLANs through a router-on-a-stick, and a branch office reaches the headquarters over a routed link. Verify that every PC can ping every other PC.

## Prerequisites

Theory notes already read:

- [[Network-Topologies]] — how devices are arranged and why hierarchy matters.
- [[Subnetting-Fundamentals]] and [[CIDR-Notation]] — the addressing plan.
- [[VLAN-Fundamentals]] and [[Inter-VLAN-Routing]] — access ports, trunks, and subinterfaces.
- [[Static-Routing]] — connecting remote networks.
- [[Default-Gateway]] — where hosts send off-network traffic.
- Earlier Packet Tracer labs [[Introduction-to-Cisco-Packet-Tracer]] through [[Static-Routing]].

Software needed: Cisco Packet Tracer 8.x with the NetAcad account described in [[Introduction-to-Cisco-Packet-Tracer]]. Start from an empty file so that the design is yours.

## Lab Environment

The whole two-site network is simulated locally. The "headquarters" and "branch" are just two areas of the same workspace; the link between them is a modelled cable, not an internet connection.

> [!note]+ Simulator note
>
> Packet Tracer does not model real WAN services such as MPLS or internet latency. The router-to-router link here is a direct crossover cable. Treat it as a stand-in for a leased line or VPN in a real design.

Addressing table:

| Site | Device / interface | IP address | VLAN or network | Role |
|---|---|---|---|---|
| HQ | PC1 | 192.168.10.10/24 | Staff, VLAN 10 | end host |
| HQ | PC2 | 192.168.20.10/24 | Guest, VLAN 20 | end host |
| HQ | R1 Gi0/0.10 | 192.168.10.1/24 | Staff, VLAN 10 | gateway |
| HQ | R1 Gi0/0.20 | 192.168.20.1/24 | Guest, VLAN 20 | gateway |
| HQ | R1 Gi0/1 | 172.16.2.1/24 | site link | next hop |
| HQ | SW1 VLAN 10 (SVI) | 192.168.10.253/24 | management | switch access |
| Branch | R2 Gi0/0 | 172.16.2.2/24 | site link | next hop |
| Branch | R2 Gi0/1 | 172.16.3.1/24 | branch LAN | gateway |
| Branch | PC3 | 172.16.3.10/24 | branch LAN | end host |

The 172.16.1.0/24 network is reserved in the plan for a future server segment. Reserving address space before it is needed is good design practice.

```mermaid
flowchart LR
    subgraph HQ [Headquarters]
    PC1["PC1<br/>VLAN 10<br/>192.168.10.10/24"] -->|"access"| SW1["SW1 2960<br/>Fa0/1 VLAN 10<br/>Fa0/2 VLAN 20<br/>Fa0/3 trunk"]
    PC2["PC2<br/>VLAN 20<br/>192.168.20.10/24"] -->|"access"| SW1
    SW1 -->|"trunk"| R1["R1 2911<br/>Gi0/0.10 .10.1<br/>Gi0/0.20 .20.1<br/>Gi0/1 172.16.2.1"]
    end
    R1 -->|"crossover<br/>172.16.2.0/24"| R2["R2 2911<br/>Gi0/0 172.16.2.2<br/>Gi0/1 172.16.3.1"]
    R2 -->|"straight-through"| PC3["PC3 Branch<br/>172.16.3.10/24"]
```

The diagram shows two tiers at HQ: an access switch for end devices and a router for inter-VLAN and inter-site forwarding. That separation is a simple example of hierarchical design.

## Step-by-Step Procedure

1. Decide the addressing plan from the table above before dragging any devices. Write it down or keep this note open; design first, configure second.

2. Place SW1, R1, PC1, and PC2 in an area labelled Headquarters. Place R2 and PC3 in a second area labelled Branch.

3. Cable HQ: PC1 to SW1 FastEthernet0/1, PC2 to SW1 FastEthernet0/2, and SW1 FastEthernet0/3 to R1 GigabitEthernet0/0. All three use straight-through cable.

4. Cable the site link: R1 GigabitEthernet0/1 to R2 GigabitEthernet0/0 with a crossover cable, because both ends are routers.

5. Cable the branch: R2 GigabitEthernet0/1 to PC3 with a straight-through cable. Wait for all link lights to turn green.

6. On SW1, create VLAN 10 named Staff and VLAN 20 named Guest. Assign FastEthernet0/1 to VLAN 10 and FastEthernet0/2 to VLAN 20 as access ports. Make FastEthernet0/3 a trunk allowing VLANs 10 and 20. Create a VLAN 10 switch virtual interface with the management address 192.168.10.253 and set the switch default gateway to 192.168.10.1.

7. On R1, configure the two subinterfaces on GigabitEthernet0/0 with `encapsulation dot1q` for VLANs 10 and 20 and the addresses 192.168.10.1 and 192.168.20.1. Configure GigabitEthernet0/1 with 172.16.2.1/24 and `no shutdown`.

8. Add the static route on R1 for the branch LAN: `ip route 172.16.3.0 255.255.255.0 172.16.2.2`.

9. On R2, configure GigabitEthernet0/0 with 172.16.2.2/24 and GigabitEthernet0/1 with 172.16.3.1/24, both with `no shutdown`. Add static routes back to both HQ VLANs: `ip route 192.168.10.0 255.255.255.0 172.16.2.1` and `ip route 192.168.20.0 255.255.255.0 172.16.2.1`.

10. Set gateways on the PCs: PC1 gateway 192.168.10.1, PC2 gateway 192.168.20.1, PC3 gateway 172.16.3.1. Keep the addresses and masks from the table.

11. Verify with `show vlan brief` and `show interfaces trunk` on SW1, and `show ip interface brief` and `show ip route` on both routers.

12. Test from PC1: ping PC2 (192.168.20.10) and PC3 (172.16.3.10). Then test from PC2 to PC3. All pings should succeed. Save the file as `PT-Lab10.pkt`.

## Commands and Configuration

The complete configuration is shown below in compressed form. Each command is explained in the earlier labs that introduced it: [[VLAN-Fundamentals]], [[Inter-VLAN-Routing]], and [[Static-Routing]].

On SW1:

```bash
SW1(config)# vlan 10
SW1(config-vlan)# name Staff
SW1(config-vlan)# exit
SW1(config)# vlan 20
SW1(config-vlan)# name Guest
SW1(config-vlan)# exit
SW1(config)# interface fastEthernet 0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# exit
SW1(config)# interface fastEthernet 0/2
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 20
SW1(config-if)# exit
SW1(config)# interface fastEthernet 0/3
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20
SW1(config-if)# exit
SW1(config)# interface vlan 10
SW1(config-if)# ip address 192.168.10.253 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# ip default-gateway 192.168.10.1
SW1(config)# exit
SW1# show vlan brief
SW1# show interfaces trunk
```

On R1:

```bash
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# no ip address
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# interface gigabitEthernet 0/0.10
R1(config-subif)# encapsulation dot1q 10
R1(config-subif)# ip address 192.168.10.1 255.255.255.0
R1(config-subif)# exit
R1(config)# interface gigabitEthernet 0/0.20
R1(config-subif)# encapsulation dot1q 20
R1(config-subif)# ip address 192.168.20.1 255.255.255.0
R1(config-subif)# exit
R1(config)# interface gigabitEthernet 0/1
R1(config-if)# ip address 172.16.2.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# ip route 172.16.3.0 255.255.255.0 172.16.2.2
R1(config)# exit
R1# show ip route
```

On R2:

```bash
R2(config)# interface gigabitEthernet 0/0
R2(config-if)# ip address 172.16.2.2 255.255.255.0
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# interface gigabitEthernet 0/1
R2(config-if)# ip address 172.16.3.1 255.255.255.0
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# ip route 192.168.10.0 255.255.255.0 172.16.2.1
R2(config)# ip route 192.168.20.0 255.255.255.0 172.16.2.1
R2(config)# exit
R2# show ip route
```

- `ip default-gateway 192.168.10.1` on the switch lets the switch itself reach remote networks for management. It is not the same as a router's default route.
- The two static routes on R2 are needed because R1 has two distinct HQ subnets. Route summarisation could reduce these to one route, but explicit entries keep the design easy to read.
- `show ip route` on R1 should show four entries: connected Staff, connected Guest, connected site link, and static branch LAN. R2 should show connected site link, connected branch LAN, and two static HQ routes.

## Expected Observations

- All five links show green lights.
- `show vlan brief` on SW1 shows Fa0/1 in VLAN 10 and Fa0/2 in VLAN 20; `show interfaces trunk` shows Fa0/3 carrying VLANs 10 and 20.
- `show ip interface brief` on R1 shows both subinterfaces and GigabitEthernet0/1 as up with their addresses.
- `show ip route` on each router shows connected routes marked `C` and static routes marked `S`.
- PC1 pings PC2 across VLANs through R1, and PC1 pings PC3 across the site link through both routers.
- The two HQ VLANs remain separate at Layer 2 while being reachable at Layer 3, which is the goal of a controlled design.

## Explanation of Results

The design works because each device has one clear role. SW1 provides access-layer connectivity and VLAN separation. R1 terminates the trunk, provides gateways for both VLANs, and forwards between the HQ and the branch. R2 provides the branch gateway. This separation of roles makes troubleshooting easier: a VLAN problem is a switch problem, and a remote-network problem is a routing problem.

Addressing was chosen to match the logical boundaries. The two HQ VLANs use different 192.168 subnets so that a router can distinguish them, and the branch uses a separate 172.16 network so that it can be routed as one prefix. Reserving 172.16.1.0/24 for future servers means a new segment can be added without renumbering existing devices. Good addressing plans make growth predictable; see [[VLSM]] and [[CIDR-Notation]] for the tools used to plan them.

The trunk on one link is deliberate. Running two physical cables from the switch to the router would waste ports and would not scale to more VLANs. A single 802.1Q trunk carries all current and future VLANs, which is why trunking is a standard design choice. Its trade-off is that the trunk becomes a shared path, which is why production networks often use a multilayer switch instead, as discussed in [[Inter-VLAN-Routing]].

> [!tip]+ Design principles demonstrated here
>
> - Group users by function, not by physical location: Staff and Guest VLANs separate traffic even though both sit on one switch.
> - Place gateways close to the devices they serve: R1 for HQ VLANs, R2 for the branch LAN.
> - Use summarisation-friendly address blocks so static routes stay simple.
> - Document every interface and address before configuring, exactly as the table at the top of this lab does.

## Learning Outcomes

- [ ] I can plan an addressing scheme before building a topology.
- [ ] I can combine access ports, trunks, subinterfaces, and static routes in one design.
- [ ] I can explain why each device has a single clear role.
- [ ] I can verify a multi-site design with `show vlan brief`, `show interfaces trunk`, and `show ip route`.
- [ ] I can test connectivity between local VLANs and across a routed site link.
- [ ] I can describe how address reservations and trunks support future growth.

## References

- [Cisco Packet Tracer — Cisco Networking Academy](https://www.netacad.com/cisco-packet-tracer)
- [Cisco IOS IP Routing: Protocol-Independent Command Reference](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_pi/command/iri-cr-book.html)
- [Cisco IOS Interface and Hardware Component Command Reference](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/interface/command/ir-cr-book.html)
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
