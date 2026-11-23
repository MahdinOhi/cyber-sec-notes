---
title: Network Devices
aliases:
  - Network Hardware Overview
  - Devices by OSI Layer
tags:
  - networking
  - fundamentals
  - devices
  - hardware
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Network Devices

> [!info]+ Key idea
>
> A network device is hardware that connects, directs, or manages the flow of data on a network. Devices are best understood by the OSI layer at which they operate: repeaters and hubs at layer 1, bridges and switches at layer 2, routers and gateways at layer 3 and above.

[[Network-Topologies]] showed the shapes networks take. This note introduces the hardware that builds those shapes. Each device has its own note; this overview gives you the map and the comparison table so you can see how they relate.

## What makes something a network device

A network device is any piece of hardware whose job is to move data between other devices or to manage that movement. End devices such as computers and phones use network devices to reach each other. What distinguishes one network device from another is the kind of information it reads to make decisions.

A device that works at the physical layer deals only with electrical, optical, or radio signals and does not understand addresses. A device at the data-link layer reads MAC addresses (hardware addresses) to decide where a frame goes. A device at the network layer reads IP addresses (logical addresses) to choose a path across networks. This single idea — what information a device can read — explains almost every difference between them. The layer framework itself is introduced in [[OSI-Model]].

> [!important]+ Layer position is everything
>
> When you meet a new device, ask two questions: which layer does it operate at, and what information does it use to make forwarding decisions? The answers tell you what it can and cannot do, where it must be placed in a design, and what attacks it is vulnerable to.

## The devices at a glance

Repeater (layer 1). Regenerates a weakened signal so it can travel farther. It does not interpret addresses or data. See [[Repeater]].

Hub (layer 1). A multiport repeater. It sends every incoming signal out every other port, so all connected devices share one collision domain and one broadcast domain. See [[Hub]].

Bridge (layer 2). Connects two network segments and forwards frames between them based on MAC addresses, filtering out traffic that does not need to cross. See [[Bridge]].

Switch (layer 2, with layer-3 features on modern devices). A multiport bridge. It learns which MAC address is on which port and forwards frames only where needed. Managed switches also support VLANs, link aggregation, and security features. See [[Switch]].

Router (layer 3). Connects different networks and forwards packets based on IP addresses using a routing table. It separates broadcast domains and is the device that makes the internet work. See [[Router]].

Gateway (layer 3 and above, often called a default gateway). The device a host uses to reach networks outside its own. More generally, a gateway can translate between different protocols at different layers. See [[Gateway]].

Modem (layer 1 and 2). Modulates and demodulates signals to carry digital data over an analog or carrier line such as DSL, cable, or fiber. It converts between the digital world of your equipment and the signal format of the service provider. See [[Modem]].

Access point (layers 1 and 2 for Wi-Fi). Bridges a wireless network onto a wired network by connecting wireless clients to a wired LAN. See [[Access-Point]].

## Comparison table

| Device | OSI layer | Decision basis | Separates collision domains? | Separates broadcast domains? | Typical role |
|---|---|---|---|---|---|
| Repeater | 1 (Physical) | None; regenerates bits | No | No | Extend distance |
| Hub | 1 (Physical) | None; repeats to all ports | No | No | Legacy shared LAN |
| Bridge | 2 (Data link) | MAC addresses | Yes | No | Join two LAN segments |
| Switch | 2 (Data link) | MAC addresses | Yes (per port) | No, unless VLANs | Build modern LANs |
| Router | 3 (Network) | IP addresses and routing table | Yes | Yes | Connect different networks |
| Gateway | 3+ (and higher for translation) | IP route or protocol rules | Yes | Yes | Exit to other networks; protocol translation |
| Modem | 1-2 | Signal conversion | Varies | Varies | Connect to provider line |
| Access point | 1-2 | MAC addresses (wireless framing) | Yes per client on modern APs | No, unless VLANs | Extend LAN wirelessly |

> [!note]+ Modern devices blur the boundaries
>
> A home "router" is usually a combined device: a modem, a router, a switch, a wireless access point, a DHCP server, and a firewall in one box. Security professionals still reason about the logical functions separately because each function has its own configuration and its own vulnerabilities.

## How the devices work together

Consider traffic leaving a laptop for a website. The laptop's NIC sends a frame to its local switch. The switch uses MAC addresses to forward the frame only to the port leading toward the router. The router removes the layer-2 framing, reads the destination IP address, consults its routing table, and sends the packet toward the next network. On the way it may pass through a modem that converts the digital signal into the provider's format. If the laptop is wireless, an access point performed the bridge from radio to wired Ethernet at the first hop. Each device did one job at its own layer.

This division of labor is why a failure can be localized. A broken switch port affects one device; a failed default gateway affects every device trying to leave the network. It is also why security controls are placed at specific layers. Switch-port security limits who can join the LAN at layer 2; a router/firewall filters traffic between networks at layer 3.

## Choosing the right device

- Need to extend a signal distance without interpreting data: a repeater (rarely used now; fiber or a switch is usually better).
- Need to connect many devices in one LAN with good performance: a switch.
- Need to connect two or more IP networks and control the boundary between them: a router.
- Need to let wireless clients join a wired LAN: an access point.
- Need to carry digital data over a provider's analog or carrier line: a modem.
- Need to translate between different protocols or define the exit path from a network: a gateway.

## Where this leads

Read the individual notes next: [[Router]], [[Switch]], [[Hub]], [[Bridge]], [[Repeater]], [[Gateway]], [[Modem]], and [[Access-Point]]. For the deeper treatment of forwarding across networks, continue to [[Routing-Fundamentals]] and [[MAC-Addressing]].

## References

- [ITU-T Recommendation X.200: OSI Basic Reference Model](https://www.itu.int/rec/T-REC-X.200-199407-I/en)
- [IEEE 802.1D-2004: IEEE Standard for Local and Metropolitan Area Networks — Media Access Control Bridges](https://standards.ieee.org/standard/802_1D-2004.html)
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
