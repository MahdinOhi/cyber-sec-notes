---
title: VLAN Fundamentals
aliases:
  - VLAN Basics Lab
  - Switch VLAN Lab
tags:
  - networking
  - packet-tracer
  - lab
  - switching
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# VLAN Fundamentals

> [!info]+ Key idea
>
> A VLAN is a logical network built inside one physical switch. Ports in the same VLAN behave as if they share a dedicated switch, while ports in different VLANs cannot talk at Layer 2 even though they are wired to the same device.

A single switch creates one broadcast domain by default. This lab splits it into two using VLAN 10 and VLAN 20. Read [[Switch]], [[Data-Link-Layer]], and [[Subnetting-Fundamentals]] before starting, then continue to [[Inter-VLAN-Routing]] to connect the two groups.

## Objective

Create VLAN 10 and VLAN 20 on SW1, assign switch ports to them, and verify that hosts in the same VLAN can ping each other while hosts in different VLANs cannot.

## Prerequisites

Theory notes already read:

- [[Switch]] — MAC address learning and frame forwarding inside a broadcast domain.
- [[Data-Link-Layer]] — Ethernet frames and MAC addresses.
- [[Subnetting-Fundamentals]] — the 192.168.10.0/24 and 192.168.20.0/24 networks.
- [[Basic-Switch-Configuration]] — the switch CLI and `show vlan brief`.
- [[Network-Devices]] and [[Introduction-to-Cisco-Packet-Tracer]] — device roles and tool skills.

Software needed: Cisco Packet Tracer 8.x with the NetAcad account described in [[Introduction-to-Cisco-Packet-Tracer]].

## Lab Environment

The switch, VLANs, and PCs exist only in the simulation. No VLAN configuration here affects a real switch or a real network.

> [!note]+ Simulator note
>
> Packet Tracer's 2960 switch supports VLAN creation, access ports, and trunks. Real switches also support advanced features such as VLAN Trunking Protocol and private VLANs that are outside this lab. The core commands `vlan`, `switchport mode access`, and `switchport access vlan` behave the same in both.

This lab uses FastEthernet ports on a 2960. If your device uses GigabitEthernet ports, substitute `gigabitEthernet` in the interface commands.

Addressing table:

| Device | Switch port | VLAN | IP address | Subnet mask | Gateway |
|---|---|---|---|---|---|
| PC1 | FastEthernet0/1 | 10 (Staff) | 192.168.10.10 | 255.255.255.0 | none yet |
| PC3 | FastEthernet0/2 | 10 (Staff) | 192.168.10.11 | 255.255.255.0 | none yet |
| PC2 | FastEthernet0/3 | 20 (Guest) | 192.168.20.10 | 255.255.255.0 | none yet |

The `.1` address in each VLAN is deliberately left free. It becomes the router's subinterface address in [[Inter-VLAN-Routing]], so this lab leads directly into the next one.

```mermaid
flowchart LR
    PC1["PC1<br/>Fa0/1<br/>VLAN 10<br/>192.168.10.10/24"] --> SW1["SW1 2960<br/>VLAN 10: Fa0/1, Fa0/2<br/>VLAN 20: Fa0/3"]
    PC3["PC3<br/>Fa0/2<br/>VLAN 10<br/>192.168.10.11/24"] --> SW1
    PC2["PC2<br/>Fa0/3<br/>VLAN 20<br/>192.168.20.10/24"] --> SW1
```

All three PCs are wired to the same physical switch, but the VLAN tags inside the switch keep the two groups logically separate.

## Step-by-Step Procedure

1. Open Packet Tracer and create a new file. Drag one 2960 switch and three PCs onto the workspace. Label them SW1, PC1, PC2, and PC3.

2. Connect each PC to SW1 using copper straight-through cable: PC1 to FastEthernet0/1, PC3 to FastEthernet0/2, PC2 to FastEthernet0/3. Wait for green link lights.

3. Configure static addresses with Desktop > IP Configuration: PC1 `192.168.10.10`, PC3 `192.168.10.11`, PC2 `192.168.20.10`, all with mask `255.255.255.0` and no gateway.

4. Before creating VLANs, ping PC3 from PC1. The ping should succeed because all ports currently belong to VLAN 1. This gives you a baseline.

5. Click SW1, open the CLI, and enter privileged mode with `enable`, then `configure terminal`.

6. Create VLAN 10 with `vlan 10` and give it the name `Staff` with `name Staff`. IOS moves you into VLAN configuration mode, `(config-vlan)#`. Type `exit`.

7. Create VLAN 20 with `vlan 20`, name it `Guest`, and exit.

8. Assign the first two ports to VLAN 10. Use `interface range fastEthernet 0/1 - 2`, then `switchport mode access`, then `switchport access vlan 10`. The `interface range` command configures both ports at once.

9. Assign PC2's port to VLAN 20 with `interface fastEthernet 0/3`, `switchport mode access`, and `switchport access vlan 20`.

10. Exit to privileged mode and run `show vlan brief`. Confirm the port assignments shown in the table above.

11. From PC1, ping PC3 at 192.168.10.11. It should still work. Then ping PC2 at 192.168.20.10. It should fail.

12. Run `show interfaces fastEthernet 0/1 switchport` to inspect the access VLAN and mode of one port. Save the file as `PT-Lab07.pkt`.

## Commands and Configuration

Enter these commands on SW1:

```bash
Switch> enable
Switch# configure terminal
Switch(config)# vlan 10
Switch(config-vlan)# name Staff
Switch(config-vlan)# exit
Switch(config)# vlan 20
Switch(config-vlan)# name Guest
Switch(config-vlan)# exit
Switch(config)# interface range fastEthernet 0/1 - 2
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 10
Switch(config-if-range)# exit
Switch(config)# interface fastEthernet 0/3
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 20
Switch(config-if)# exit
Switch(config)# exit
Switch# show vlan brief
Switch# show interfaces fastEthernet 0/1 switchport
Switch# copy running-config startup-config
```

- `vlan 10` creates VLAN 10 if it does not exist and enters VLAN configuration mode, `(config-vlan)#`. VLAN numbers range from 1 to 4094.
- `name Staff` gives the VLAN a human-readable name. Names are local to the switch.
- `interface range fastEthernet 0/1 - 2` enters configuration mode for several ports at once. The prompt becomes `(config-if-range)#`.
- `switchport mode access` makes the port an access port, meaning it carries traffic for exactly one VLAN and connects to an end device.
- `switchport access vlan 10` assigns that port to VLAN 10. A port can belong to only one access VLAN.
- `show vlan brief` lists every VLAN with its name, status, and member ports. Expected output shows VLAN 10 with Fa0/1 and Fa0/2, and VLAN 20 with Fa0/3.
- `show interfaces fastEthernet 0/1 switchport` reports detailed port settings. Look for `Administrative Mode: static access` and `Access Mode VLAN: 10`.
- `copy running-config startup-config` saves the VLAN database and port assignments.

## Expected Observations

- Before VLAN configuration, PC1 pings PC3 successfully because all ports are in VLAN 1.
- After configuration, `show vlan brief` shows VLAN 10 named Staff with Fa0/1 and Fa0/2, and VLAN 20 named Guest with Fa0/3. Unused ports remain in VLAN 1.
- PC1 continues to ping PC3 at 192.168.10.11 because both are in VLAN 10 and the same subnet.
- PC1 cannot ping PC2 at 192.168.20.10. The result is typically `Destination host unreachable` or repeated timeouts.
- `show interfaces fastEthernet 0/1 switchport` confirms the port is a static access port in VLAN 10.
- In Simulation mode, an ARP broadcast from PC1 reaches PC3 but never leaves VLAN 10 toward PC2.

## Explanation of Results

A switch forwards frames based on MAC addresses, but it does so within a broadcast domain. By default a single switch is one broadcast domain, so every port sees every broadcast. A VLAN divides the switch into multiple logical switches. Frames entering an access port are marked internally as belonging to that port's VLAN, and the switch will only forward them out other ports in the same VLAN. This is why the ping between PC1 and PC3 succeeded while the ping to PC2 failed, even though all three PCs share one physical box.

The IP addressing follows the VLAN split. PC1 and PC3 are in 192.168.10.0/24, and PC2 is in 192.168.20.0/24. Two separate subnets match two separate VLANs, which is standard design. Notice that the VLAN separation did the blocking before IP was even considered: the ARP request from PC1 never reached PC2. ARP and its broadcast nature are explained in [[ARP]] and [[ARP-and-MAC-Resolution]].

VLANs matter for two practical reasons. They reduce broadcast traffic, because a broadcast in VLAN 10 is not delivered to VLAN 20. They also improve security, because a device in the Guest VLAN cannot directly observe or contact Staff VLAN traffic. This separation is a Layer 2 control and is widely used to isolate users, servers, and management traffic. Later, [[Inter-VLAN-Routing]] shows how to reconnect the VLANs in a controlled way through a router.

> [!important]+ A VLAN is not automatically a subnet
>
> In this lab each VLAN has its own subnet, which is the normal design, but the two concepts are separate. A VLAN is a Layer 2 broadcast domain; a subnet is a Layer 3 address range. You can place multiple subnets in one VLAN, though it is usually a bad idea, and you need a router to join separate VLANs.

## Learning Outcomes

- [ ] I can create and name VLANs on a Cisco switch.
- [ ] I can configure access ports and assign them to a VLAN, including with `interface range`.
- [ ] I can verify VLAN membership with `show vlan brief` and `show interfaces ... switchport`.
- [ ] I can explain why hosts in the same VLAN can communicate but hosts in different VLANs cannot.
- [ ] I can distinguish a Layer 2 VLAN from a Layer 3 subnet.
- [ ] I can describe how VLANs reduce broadcasts and improve isolation.

## References

- [Cisco Packet Tracer — Cisco Networking Academy](https://www.netacad.com/cisco-packet-tracer)
- [Cisco IOS Interface and Hardware Component Command Reference](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/interface/command/ir-cr-book.html)
- [Cisco IOS Configuration Fundamentals Command Reference](https://www.cisco.com/c/en/us/td/docs/ios/fundamentals/command/reference/cf_book.html)
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
