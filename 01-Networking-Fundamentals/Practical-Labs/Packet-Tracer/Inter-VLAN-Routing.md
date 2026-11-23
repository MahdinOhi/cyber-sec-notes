---
title: Inter-VLAN Routing
aliases:
  - Router on a Stick
  - Inter-VLAN Lab
tags:
  - networking
  - packet-tracer
  - lab
  - routing
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Inter-VLAN Routing

> [!info]+ Key idea
>
> Router-on-a-stick lets one router interface carry several VLANs by using subinterfaces and 802.1Q tags. This lab connects VLAN 10 and VLAN 20 through R1 so that hosts in different VLANs can finally communicate.

The previous lab split one switch into two isolated groups. Read [[VLAN-Fundamentals]] for that setup and [[Routing-Fundamentals]] for how a router forwards between networks. [[Subnetting-Fundamentals]] explains why the two VLANs need separate subnets.

## Objective

Configure a trunk between SW1 and R1, create 802.1Q subinterfaces on R1, and verify that PC1 in VLAN 10 can ping PC2 in VLAN 20 through the router.

## Prerequisites

Theory notes already read:

- [[VLAN-Fundamentals]] — access ports and the isolation created by VLANs.
- [[Switch]] and [[Router]] — the two device roles being combined.
- [[Routing-Fundamentals]] and [[Routing-Tables]] — forwarding based on IP destination.
- [[Subnetting-Fundamentals]] — 192.168.10.0/24 and 192.168.20.0/24.
- [[Data-Encapsulation-and-Decapsulation]] — how frames and packets change as they cross devices.

Software needed: Cisco Packet Tracer 8.x with the NetAcad account described in [[Introduction-to-Cisco-Packet-Tracer]]. Have `PT-Lab07.pkt` ready to extend.

## Lab Environment

All devices and links are simulated locally. The 802.1Q tags and subinterfaces exist only inside Packet Tracer and cannot affect real network equipment.

> [!note]+ Simulator note
>
> Packet Tracer supports 802.1Q trunking and router subinterfaces. Real routers also support other encapsulation types on serial or ATM links, but `encapsulation dot1q` is the standard for Ethernet trunks and is what this lab uses.

Addressing table:

| Device | Interface or port | VLAN | IP address | Gateway |
|---|---|---|---|---|
| R1 | GigabitEthernet0/0.10 | 10 | 192.168.10.1/24 | not applicable |
| R1 | GigabitEthernet0/0.20 | 20 | 192.168.20.1/24 | not applicable |
| SW1 | FastEthernet0/4 (trunk) | 10, 20 | none | not applicable |
| PC1 | FastEthernet0/1 (access) | 10 | 192.168.10.10/24 | 192.168.10.1 |
| PC3 | FastEthernet0/2 (access) | 10 | 192.168.10.11/24 | 192.168.10.1 |
| PC2 | FastEthernet0/3 (access) | 20 | 192.168.20.10/24 | 192.168.20.1 |

The physical parent interface GigabitEthernet0/0 has no IP address of its own. All Layer 3 addressing lives on the subinterfaces.

```mermaid
flowchart LR
    PC1["PC1<br/>VLAN 10<br/>192.168.10.10/24"] -->|"access"| SW1["SW1 2960<br/>Fa0/4 = trunk<br/>802.1Q tags 10 and 20"]
    PC2["PC2<br/>VLAN 20<br/>192.168.20.10/24"] -->|"access"| SW1
    SW1 -->|"trunk, straight-through"| R1["R1 2911<br/>Gi0/0.10 = 192.168.10.1<br/>Gi0/0.20 = 192.168.20.1"]
```

One physical cable carries both VLANs. The switch adds an 802.1Q tag to each frame on the trunk, and the router removes the tag when it receives the frame on the matching subinterface.

## Step-by-Step Procedure

1. Open `PT-Lab07.pkt` and save it as `PT-Lab08.pkt`.

2. Drag a 2911 router onto the workspace and label it R1.

3. Connect SW1 FastEthernet0/4 to R1 GigabitEthernet0/0 using a copper straight-through cable. This is correct because a switch and a router are different device types; the trunk carries the VLAN tags over that single link.

4. On SW1, enter global configuration mode and configure FastEthernet0/4 as a trunk with `interface fastEthernet 0/4`, then `switchport mode trunk`, then `exit`. Optionally restrict the trunk with `switchport trunk allowed vlan 10,20`.

5. Set the gateways on the PCs. On PC1 and PC3, set the default gateway to `192.168.10.1`. On PC2, set it to `192.168.20.1`. Keep the addresses and masks from the previous lab.

6. On R1, enter privileged mode and global configuration mode. Enter the physical parent interface with `interface gigabitEthernet 0/0`. Type `no ip address` and `no shutdown`, then `exit`. The parent interface must be up but unnumbered.

7. Create the first subinterface with `interface gigabitEthernet 0/0.10`. The prompt becomes `(config-subif)#`.

8. Tell the subinterface which VLAN it represents with `encapsulation dot1q 10`, then assign `ip address 192.168.10.1 255.255.255.0`. Exit.

9. Create the second subinterface with `interface gigabitEthernet 0/0.20`, use `encapsulation dot1q 20`, and assign `ip address 192.168.20.1 255.255.255.0`. Exit to privileged mode.

10. Run `show ip interface brief` and `show ip route`. Confirm both subinterfaces are up and both subnets appear as connected routes.

11. On SW1, run `show interfaces trunk` to confirm Fa0/4 is trunking and carrying VLANs 10 and 20.

12. From PC1, ping `192.168.10.1` (its own gateway), then `192.168.20.1`, then `192.168.20.10` (PC2). All should succeed. Save the file.

## Commands and Configuration

On SW1:

```bash
SW1# configure terminal
SW1(config)# interface fastEthernet 0/4
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20
SW1(config-if)# exit
SW1(config)# exit
SW1# show interfaces trunk
```

On R1:

```bash
R1> enable
R1# configure terminal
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
R1(config)# exit
R1# show ip interface brief
R1# show ip route
R1# show interfaces gigabitEthernet 0/0.10
R1# copy running-config startup-config
```

- `switchport mode trunk` makes the port carry multiple VLANs using tags. An access port, by contrast, carries one VLAN without tags.
- `switchport trunk allowed vlan 10,20` limits the trunk to the two VLANs used here. This is optional but reduces unnecessary traffic.
- `interface gigabitEthernet 0/0.10` creates a logical subinterface. The number after the dot is locally significant but is conventionally set to the VLAN number.
- `encapsulation dot1q 10` binds the subinterface to VLAN 10 using the IEEE 802.1Q tagging standard. The router strips the tag on ingress and adds it on egress.
- `ip address` on a subinterface gives that VLAN its gateway address and creates a connected route.
- `no ip address` on the parent interface prevents it from competing with its subinterfaces.
- `show interfaces trunk` lists trunk ports and the VLANs allowed on them. Expected output shows Fa0/4 with VLANs 10 and 20.
- `show ip route` now shows connected routes for both 192.168.10.0/24 and 192.168.20.0/24 out their respective subinterfaces.
- `show interfaces gigabitEthernet 0/0.10` confirms the encapsulation and address of one subinterface.

## Expected Observations

- The link between SW1 and R1 turns green.
- `show interfaces trunk` on SW1 lists FastEthernet0/4 as trunking with VLANs 10 and 20 in the allowed list.
- `show ip interface brief` on R1 shows GigabitEthernet0/0 as up with no address, and subinterfaces .10 and .20 as up with their addresses.
- `show ip route` on R1 shows two connected routes, one for each VLAN subnet.
- PC1 pings its own gateway 192.168.10.1, the far gateway 192.168.20.1, and PC2 at 192.168.20.10. All succeed.
- In Simulation mode, frames crossing the SW1-to-R1 link carry an 802.1Q tag showing VLAN 10 or VLAN 20. Frames on the PC access links carry no tag.

## Explanation of Results

A switch access port adds no VLAN tag; it assumes all frames on that port belong to one VLAN. A trunk port must distinguish many VLANs on the same cable, so it inserts a four-byte 802.1Q header containing a VLAN identifier. The router subinterface configured with `encapsulation dot1q 10` accepts frames tagged with VLAN 10 and ignores others. This is how one physical router port behaves like two separate router interfaces, which is why the design is nicknamed router-on-a-stick.

Inter-VLAN forwarding is ordinary IP routing. PC1 compares the destination 192.168.20.10 with its own subnet mask, concludes the destination is remote, and sends the frame to its default gateway 192.168.10.1. R1 receives the frame on subinterface .10, removes the Layer 2 header, inspects the destination IP, finds the connected route for 192.168.20.0/24, and re-encapsulates the packet out subinterface .20 with a VLAN 20 tag. SW1 strips the tag and delivers the frame to PC2's access port. Each step is an example of encapsulation and decapsulation across layers, described in [[Data-Encapsulation-and-Decapsulation]] and [[Network-Layer]].

> [!tip]+ The modern alternative: multilayer switches
>
> Router-on-a-stick is easy to learn but sends every inter-VLAN packet across one link, which can become a bottleneck. Modern campus networks usually use a multilayer (Layer 3) switch instead. On such a switch you enable routing with `ip routing` and create switch virtual interfaces with `interface vlan 10` and `ip address ...`. Forwarding then happens in hardware inside the switch, which is much faster. The logic is identical to what you just observed; only the device changes.

The same design also creates a natural security boundary. Because all traffic between VLANs now passes through R1, that is where access control lists can be applied later to decide which VLANs may talk to each other.

## Learning Outcomes

- [ ] I can configure a trunk port on a switch and restrict its allowed VLANs.
- [ ] I can create router subinterfaces with `encapsulation dot1q`.
- [ ] I can explain why the parent router interface has no IP address.
- [ ] I can verify trunking with `show interfaces trunk` and routing with `show ip route`.
- [ ] I can trace a packet from one VLAN to another across a trunk and back.
- [ ] I can describe how a multilayer switch provides inter-VLAN routing in modern networks.

## References

- [Cisco Packet Tracer — Cisco Networking Academy](https://www.netacad.com/cisco-packet-tracer)
- [Cisco IOS IP Routing: Protocol-Independent Command Reference](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_pi/command/iri-cr-book.html)
- [Cisco IOS Interface and Hardware Component Command Reference](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/interface/command/ir-cr-book.html)
- [Cisco IOS Configuration Fundamentals Command Reference](https://www.cisco.com/c/en/us/td/docs/ios/fundamentals/command/reference/cf_book.html)
