---
title: Hub
aliases:
  - Ethernet Hub
  - Multiport Repeater
tags:
  - networking
  - devices
  - layer1
  - legacy
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Hub

> [!info]+ Key idea
>
> A hub is a layer-1 device that repeats every incoming signal out of all its other ports. It cannot read addresses, so every connected device shares one collision domain and sees all traffic — which is why hubs are obsolete and insecure.

[[Network-Devices]] placed the hub at the physical layer. This note explains how it works, why it once mattered, and why it disappeared. For the device that replaced it, see [[Switch]]; for the device it is built from, see [[Repeater]].

## What a hub is

A hub is a multiport repeater. It has several ports, and when it receives an electrical signal on one port it regenerates that signal and sends it out every other port. It does not inspect the data, does not read MAC addresses, and does not know which device the data is for. It simply repeats bits. Because it works only with signals and bits, a hub operates at layer 1 (the physical layer) of the OSI model.

The term "hub" is also used loosely in modern marketing — a "USB hub" splits a USB connection, and a "smart home hub" is a different kind of device. This note is about the Ethernet hub used to build local area networks.

## How it operates

Imagine four computers connected to a hub. When computer A sends a frame intended only for computer B, the hub receives the bits on A's port and repeats them out the ports for B, C, and D. Every network interface on those ports receives the frame. Each machine's NIC checks the destination MAC address in the frame: B accepts it; C and D discard it because it is not addressed to them.

Several consequences follow directly from this behavior:

- All devices share one collision domain. A collision domain is a group of devices where a simultaneous transmission causes a collision. If two computers transmit at the same time, their signals collide and both transmissions are corrupted. The devices detect this using CSMA/CD (Carrier Sense Multiple Access with Collision Detection) and retry after a random delay.
- All devices share one broadcast domain. A broadcast frame (one addressed to everyone) reaches every port, which is fine — but so does all unicast traffic, because the hub cannot tell the difference.
- There is no learning or filtering. The hub has no MAC address table and never narrows where a frame goes.

```mermaid
flowchart LR
    A["Computer A sends frame"] --> H["Hub repeats bits"]
    H --> B["Computer B (intended)"]
    H --> C["Computer C (receives and discards)"]
    H --> D["Computer D (receives and discards)"]
```

The diagram shows the central problem: the hub cannot direct a frame, so it delivers everything to everyone and lets each machine decide.

## Why collision domains matter

In a hub-based network, the shared medium means only one device can transmit successfully at a time. As more devices are added, collisions increase and useful throughput falls sharply. With full duplex (simultaneous send and receive) impossible on a shared hub, the network is stuck in half-duplex operation (one direction at a time). This is the practical limit that made hubs unsuitable as networks grew. The duplex concepts are explained in [[Full-Duplex-Half-Duplex-and-Simplex]].

## Why hubs are obsolete

Hubs were common in the early days of Ethernet because they were cheap and simple. They were displaced by switches for several reasons:

- Performance: a switch gives each port its own collision domain and supports full duplex, so many conversations happen at once.
- Capacity: a hub's total bandwidth is shared among all ports; a switch's backplane supports far more aggregate traffic.
- Function: a switch learns MAC addresses and forwards selectively, reducing unnecessary traffic.
- Duplex mismatch: hubs force half-duplex operation, which modern equipment avoids.

Today a new hub is rarely encountered outside of very old installations, specialist test setups, or teaching labs. If you find one in a real network, it is usually a sign of legacy equipment that should be replaced.

## Security consequences of shared media

From a security viewpoint, a hub is a privacy disaster. Because every frame is repeated to every port, any device connected to the hub can passively observe all traffic on that segment. A user can run a packet sniffer (software that captures network traffic, such as Wireshark) and read other users' unencrypted communications without any active attack. There is no switching fabric to trick and no MAC table to poison — the hub does the eavesdropping work for you.

This has two lessons. First, shared media defeats the expectation that a device only sees its own traffic. Second, encryption at higher layers is what protects data when the lower layers are shared — a principle that is just as relevant on modern wireless networks, where the air is a shared medium, as it was on hub-based Ethernet.

The lab Wireshark exercises in Module 06 rely on this: to capture traffic not addressed to your machine, you need either a shared medium, a mirror port on a switch, or a network tap. A hub provides the first condition naturally.

## Hub versus switch

| Aspect | Hub | Switch |
|---|---|---|
| OSI layer | 1 (Physical) | 2 (Data link) |
| Reads addresses | No | Yes, MAC addresses |
| Delivery | All other ports | Only the destination port (known unicast) |
| Collision domains | One shared | One per port |
| Duplex | Half duplex only | Full duplex supported |
| Security | All traffic visible to all ports | Traffic isolated by MAC forwarding |
| Status | Obsolete | Standard |

> [!note]+ A hub is a repeater with more ports
>
> If you understand [[Repeater]], you already understand a hub. The only new idea is multiple ports that all receive the repeated signal. The contrast with [[Bridge]] and [[Switch]] is the ability to read MAC addresses and filter.

## Where this leads

Continue to [[Bridge]] to see the first device that could filter by MAC address, and to [[Switch]] for its modern multiport successor. [[Full-Duplex-Half-Duplex-and-Simplex]] explains the collision behavior in full.

## References

- [IEEE 802.3-2018: IEEE Standard for Ethernet](https://standards.ieee.org/standard/802_3-2018.html)
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/)
