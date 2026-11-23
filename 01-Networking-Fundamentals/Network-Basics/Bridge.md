---
title: Bridge
aliases:
  - Network Bridge
  - Transparent Bridge
tags:
  - networking
  - devices
  - layer2
  - legacy
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Bridge

> [!info]+ Key idea
>
> A bridge is a layer-2 device that connects two network segments and forwards frames between them based on MAC addresses, filtering out traffic that belongs on the same side. The modern switch is essentially a multiport bridge.

[[Network-Devices]] placed the bridge at the data-link layer, and [[Hub]] showed what happens when a device cannot read addresses. This note explains the bridge, the first common device that could. Its direct descendant is the [[Switch]].

## What a bridge is

A bridge connects two local network segments and forwards frames between them selectively. Unlike a repeater or hub, which blindly repeats bits, a bridge reads the MAC address in each frame and decides whether the frame needs to cross to the other segment. Because it reads layer-2 addresses, a bridge operates at layer 2 of the OSI model.

Historically, a bridge had just two ports. Its purpose was to split an overgrown shared network into two smaller collision domains while keeping them connected at layer 2. This reduced collisions and extended reach without involving a router.

## How a bridge filters and forwards

A bridge learns which MAC addresses live on each side by observing the source address of incoming frames. It keeps a filtering database — effectively a small MAC address table — mapping addresses to segments.

1. A frame arrives on one segment. The bridge notes the source MAC address and records that it is reachable on that side.
2. It reads the destination MAC address.
3. If the destination is known to be on the same segment the frame came from, the bridge filters it — it does not forward, because the intended receiver already has the frame on its own segment.
4. If the destination is known to be on the other segment, the bridge forwards the frame across.
5. If the destination is unknown, or the frame is a broadcast, the bridge floods it to the other segment.

```mermaid
flowchart LR
    SEG1["Segment A"] --> BR["Bridge<br/>(learns MACs on each side)"]
    BR -->|"destination on other side or unknown"| SEG2["Segment B"]
    BR -.->|"destination on same side: filtered"| X["not forwarded"]
```

This learn-filter-forward-flood behavior is the same core logic a switch uses. The difference is one of scale: a bridge has two ports, a switch has many.

## Transparent bridges

A transparent bridge is one that end devices do not need to know about. They are called transparent because hosts simply send frames as usual; the bridge works in the background without requiring any change to the devices or their software. The bridge is "transparent" to the protocols above layer 2.

Transparency is achieved by the learning and flooding behavior described above: the bridge discovers where devices are on its own, so no manual address configuration is needed. Almost all bridges used in Ethernet history were transparent bridges. This is also why a switch can be dropped into a network with no configuration and immediately start working.

## Bridging loops

Connecting multiple bridges between the same two segments creates a loop. Because bridges flood unknown and broadcast frames, a frame can travel around the loop indefinitely and multiply — the same broadcast-storm problem that switches face with redundant links. The larger danger is that bridges do not decrement any time-to-live field in an Ethernet frame, so nothing naturally stops a circulating frame.

Spanning Tree Protocol (STP, IEEE 802.1D) was created to solve exactly this problem for bridged networks. Bridges (and later switches) running STP exchange information to detect loops and block redundant paths, unblocking them if an active path fails. The protocol is described in [[Switch]] and in the topology note [[Network-Topologies]].

> [!warning]+ Loops are worse at layer 2 than layer 3
>
> Routers drop packets when their time-to-live reaches zero and use routing protocols that converge around loops. Bridges and switches have no equivalent TTL in an Ethernet frame, so a loop can persist until someone breaks it or STP blocks it. This is why STP is a foundational safety mechanism.

## How switches evolved from bridges

A switch is a bridge with more ports and hardware-accelerated forwarding. The conceptual leap was small — instead of two segments, connect many — but the impact was huge.

- A bridge has two ports; a switch typically has 8, 24, 48, or more.
- A bridge forwards in software; a switch uses dedicated hardware (ASICs) to forward at full wire speed.
- A switch adds features a simple bridge lacked: VLANs, link aggregation, port security, and per-port configuration.
- Both share the same foundation: MAC learning, filtering, forwarding, and flooding, plus STP for loop prevention.

Because of this lineage, early literature sometimes calls switches "layer-2 bridges," and the IEEE standards for bridges (802.1D and 802.1Q) still govern switch behavior. The term "bridge" survives in "network bridge" features on operating systems, in wireless bridge mode, and in the concept of bridging two network namespaces in Linux or virtual switches in a hypervisor.

## Current uses of bridging

Dedicated two-port Ethernet bridges are rare as physical boxes, but the concept is everywhere:

- Virtual switches inside virtualization platforms (such as VMware vSphere or Linux bridges) connect virtual machines to each other and to physical networks.
- A wireless bridge connects two wired networks over a wireless link, common in outdoor or hard-to-cable situations.
- Linux bridging (`brctl` or the `ip link` commands) connects virtual interfaces, containers, and physical NICs in one layer-2 domain.
- "Bridge mode" on a home router disables its routing/NAT functions so it behaves as a simple bridge, letting another device handle routing.

These uses all rely on the same principle: join two layer-2 domains while filtering by MAC address.

## Security considerations

A bridge, like a switch, separates collision domains but not broadcast domains. Broadcast and unknown-unicast traffic still crosses it, so any device on either segment can potentially observe broadcasts. Because a bridge learns from source addresses, it can be fooled by MAC flooding (filling its table with fake addresses to force flooding), just as a switch can. STP manipulation is another concern if a bridge is tricked into becoming the root of the spanning tree. In modern networks these concerns are managed with the same port-security and STP-protection features used on switches.

## Where this leads

Read [[Switch]] for the full modern device and its commands, [[Repeater]] for the simpler layer-1 ancestor, and [[MAC-Addressing]] for the addresses a bridge reads. [[Network-Topologies]] explains why loops arise and [[VLAN-Fundamentals]] covers the VLAN features that grew out of bridging.

## References

- [IEEE 802.1D-2004: IEEE Standard for Local and Metropolitan Area Networks — Media Access Control Bridges](https://standards.ieee.org/standard/802_1D-2004.html)
- [IEEE 802.1Q-2018: IEEE Standard for Local and Metropolitan Area Networks — Bridges and Bridged Networks](https://standards.ieee.org/standard/802_1Q-2018.html)
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
- [Linux `bridge` manual page](https://man7.org/linux/man-pages/man8/bridge.8.html)
