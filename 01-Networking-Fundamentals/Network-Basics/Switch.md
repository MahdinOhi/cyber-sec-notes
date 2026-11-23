---
title: Switch
aliases:
  - Network Switch
  - Layer 2 Forwarding Device
tags:
  - networking
  - devices
  - layer2
  - security
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Switch

> [!info]+ Key idea
>
> A switch is a layer-2 device that connects many devices in one local network and forwards frames only to the port where the destination device lives. It learns those locations from MAC addresses and can divide a LAN into VLANs.

[[Network-Devices]] located the switch at the data-link layer. This note explains MAC address learning, forwarding and flooding, VLANs, the loop problem and Spanning Tree, common layer-2 attacks, and basic Cisco IOS commands. The addressing background is in [[MAC-Addressing]] and the VLAN deep dive is in [[VLAN-Fundamentals]].

## Purpose and OSI layer

A switch connects devices on the same network. It received frames on one port and sends them out the correct port toward the destination. Because it reads the MAC address (the hardware address in the Ethernet frame) to make that decision, a switch operates at layer 2 of the OSI model.

The great improvement over a hub is that a switch creates a separate collision domain per port. Each port can send and receive at full duplex without colliding with other ports, so the total capacity of the switch is far higher than that of a shared cable. A switch does not, by default, separate broadcast domains: broadcasts still reach every port. That is what VLANs change.

## MAC address learning

A switch builds a MAC address table (also called a content-addressable memory table or CAM table) that maps each learned MAC address to a physical port. It learns automatically by watching traffic.

1. When a frame arrives on a port, the switch reads the source MAC address and records that this address is reachable through that port.
2. It then reads the destination MAC address and looks it up in the table.
3. If the destination is known, the switch forwards the frame only out that port. This is forwarding.
4. If the destination is not known, or the frame is a broadcast or multicast, the switch sends the frame out every port except the one it arrived on. This is flooding.
5. The switch also filters: it never sends a frame back out the port it arrived on.

If a device moves to a different port, the switch relearns its address from new traffic and updates the table. Entries are aged out after a period of inactivity so the table does not grow forever.

```mermaid
flowchart TD
    A["Frame arrives on port"] --> B["Learn source MAC to port mapping"]
    B --> C{"Destination MAC known?"}
    C -->|"Yes"| D["Forward only to known port"]
    C -->|"No"| E["Flood to all other ports"]
    D --> F["Filter: never send back to source port"]
    E --> F
```

This learn-forward-flood-filter behavior is the core of switching and is worth memorizing as a sequence.

## VLANs and segmentation

A virtual LAN (VLAN) is a logical grouping of ports that behaves as if those ports were on a separate physical switch, even though they share the same hardware. VLANs are defined by IEEE 802.1Q, which adds a tag (a small header field) to Ethernet frames to identify which VLAN they belong to. Ports configured as trunks carry tagged frames for multiple VLANs between switches.

VLANs matter for two reasons. They improve performance by limiting broadcasts to a smaller group, and they improve security by separating traffic. A finance VLAN and a guest Wi-Fi VLAN cannot reach each other at layer 2 without a router or a layer-3 switch, which becomes a natural place to apply firewall policy. The full configuration and design of VLANs is in [[VLAN-Fundamentals]].

## Loops and Spanning Tree Protocol

Redundant links improve reliability, but in a layer-2 network they create a serious problem. Because switches flood unknown and broadcast frames out every port, a loop lets those frames circulate endlessly and multiply. The result is a broadcast storm that can consume all bandwidth and CPU on the switches. Loops also confuse the MAC learning process, because a switch sees the same source MAC arriving on different ports in rapid succession.

Spanning Tree Protocol (STP, IEEE 802.1D) solves this. Switches running STP exchange special frames to discover loops, then deliberately block one or more redundant paths. If an active path fails, STP unblocks a backup path. Modern networks use faster variants such as Rapid STP (802.1w). The practical detail is that STP keeps the benefits of redundancy without the storm.

> [!warning]+ Loop prevention is a safety requirement
>
> Connecting two switch ports together, or building an unmanaged switch loop, can take down a network in seconds. STP is the default defense, but it must be enabled and correctly configured. Some attacks target STP deliberately.

## Security concerns at layer 2

Switches solve the eavesdropping problem of hubs, but they introduce their own attack surface.

MAC flooding (CAM table overflow). An attacker sends a flood of frames with thousands of fake source MAC addresses until the switch's CAM table fills. With no room for legitimate entries, the switch begins flooding frames to all ports, turning it temporarily into a hub and allowing the attacker to sniff traffic. The defense is port security, which limits the number of MAC addresses allowed on a port and defines what happens when the limit is exceeded.

VLAN hopping. An attacker crafts frames to escape their assigned VLAN and reach another. Two classic methods are switch spoofing (impersonating a trunk port by abusing the Dynamic Trunking Protocol) and double tagging (adding two 802.1Q tags so the outer tag is stripped and the inner tag is interpreted on the target VLAN). Defenses include disabling unused ports, setting user ports explicitly as access ports, disabling DTP, and using a native VLAN that carries no user traffic.

DHCP spoofing and ARP spoofing. A malicious device on a VLAN can hand out false DHCP addresses or forge ARP replies to redirect traffic. Defenses such as DHCP snooping and dynamic ARP inspection rely on the switch to validate traffic. These attacks are explored in the network-security domain.

Management-plane risk. Switches have an administrative interface. Default credentials, Telnet instead of SSH, and unpatched firmware are common findings.

## Basic commands in an authorized lab

These commands are for a Cisco IOS switch in Packet Tracer or a device you control. `show` commands are read-only.

```text
Switch> enable
Switch# show mac address-table
Switch# show vlan brief
Switch# show spanning-tree
Switch# show interfaces status
```

- `show mac address-table` lists learned MAC-to-port mappings with columns for VLAN, MAC address, type, and ports. Expect to see dynamic entries appear as devices communicate.
- `show vlan brief` lists defined VLANs and which ports belong to each. Expect a table with VLAN number, name, status, and ports.
- `show spanning-tree` shows STP status, including which ports are forwarding or blocking. Expect to see the root bridge and port roles.
- `show interfaces status` gives a compact table of each port's name, VLAN, duplex, speed, and status.

A common configuration example, lab only:

```text
Switch# configure terminal
Switch(config)# vlan 20
Switch(config-vlan)# name Guest
Switch(config-vlan)# exit
Switch(config)# interface gigabitethernet0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 20
Switch(config-if)# end
Switch# show vlan brief
```

This creates VLAN 20 named `Guest`, then assigns port `Gi0/1` to it as an access port. `show vlan brief` should now list VLAN 20 with `Gi0/1` under its ports. A frequent error is applying `switchport access vlan` before creating the VLAN; the port then sits in a nonexistent VLAN and passes no traffic.

> [!note]+ Library and vendor naming
>
> Cisco IOS calls the lookup table a MAC address table; many texts call it a CAM table. They refer to the same function. Command output and syntax shown here reflect Cisco IOS, which is what Packet Tracer uses.

## Where this leads

Read [[MAC-Addressing]] for the address format and [[VLAN-Fundamentals]] for VLAN configuration and trunking. Compare with [[Hub]] to see what switching improved, with [[Bridge]] to see its ancestor, and with [[Router]] for the layer-3 device that separates broadcast domains.

## References

- [IEEE 802.1D-2004: IEEE Standard for Local and Metropolitan Area Networks — Media Access Control Bridges](https://standards.ieee.org/standard/802_1D-2004.html)
- [IEEE 802.1Q-2018: IEEE Standard for Local and Metropolitan Area Networks — Bridges and Bridged Networks](https://standards.ieee.org/standard/802_1Q-2018.html)
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/)
