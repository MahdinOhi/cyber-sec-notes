---
title: Full Duplex Half Duplex and Simplex
aliases:
  - Duplex Modes
  - Simplex Half-Duplex Full-Duplex
tags:
  - networking
  - physical-layer
  - ethernet
  - security
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Full Duplex, Half Duplex, and Simplex

> [!info]+ Key idea
>
> Duplex describes how data flows between two devices: simplex is one way only, half-duplex is both ways but one direction at a time, and full-duplex is both ways at once. Modern switched Ethernet is full-duplex; hubs and Wi-Fi are the common half-duplex examples.

[[Hub]] and [[Switch]] introduced collision domains, and [[Access-Point]] mentioned that Wi-Fi transmits in one direction at a time. This note defines the three communication modes precisely, explains collisions and CSMA/CD, and covers autonegotiation and duplex mismatches. [[Bandwidth-Throughput-Latency-and-Jitter]] explains how duplex affects achievable performance.

## The three modes defined

Simplex is one-way communication. One device transmits and the other only receives; there is no return path for data. A classic example is a radio broadcast station sending to receivers, or a keyboard sending keystrokes to a computer. The receiving device cannot send information back over that channel.

Half-duplex is two-way communication, but only one device can transmit at a time. Both parties can send and receive, but not simultaneously. A walkie-talkie is the familiar example: you press to talk and release to listen, and two people speaking at once results in neither being understood. A hub-based Ethernet network and traditional Wi-Fi operate this way.

Full-duplex is two-way communication in both directions at the same time. A telephone conversation is full-duplex: both people can speak and hear simultaneously. Switched Ethernet provides separate transmit and receive paths, so a device can send and receive at once without collisions.

| Mode | Direction | Simultaneous? | Example |
|---|---|---|---|
| Simplex | One direction only | Not applicable | Radio broadcast, keyboard to computer |
| Half-duplex | Both directions | No, one at a time | Walkie-talkie, hub Ethernet, Wi-Fi |
| Full-duplex | Both directions | Yes | Telephone, switched Ethernet |

## Collisions and CSMA/CD

In a half-duplex shared medium, two devices that transmit at the same time cause a collision: their electrical signals overlap and the data is corrupted. Early Ethernet solved this with CSMA/CD — Carrier Sense Multiple Access with Collision Detection.

The process works like polite conversation on a shared channel:

1. A device listens to the medium (carrier sense) before transmitting. If it hears traffic, it waits.
2. If the medium is idle, it begins transmitting (multiple access: all devices share the medium).
3. While transmitting, it listens for a collision (collision detection). If two devices started at nearly the same time, their signals collide and both notice.
4. On detecting a collision, both devices send a short jam signal to ensure everyone knows, then wait a random amount of time before trying again. This random backoff reduces the chance of repeated collisions.

CSMA/CD only makes sense when collisions can happen — that is, in half-duplex operation on a shared medium. In a modern switched network with point-to-point full-duplex links, there are no collisions, and CSMA/CD is effectively unused. Wireless cannot use collision detection because a radio cannot reliably listen for a collision while transmitting, so Wi-Fi uses CSMA/CA (Collision Avoidance) with acknowledgements instead; see [[Access-Point]].

```mermaid
flowchart TD
    A["Device wants to transmit"] --> B{"Medium idle?"}
    B -->|"No"| C["Wait (defer)"]
    C --> B
    B -->|"Yes"| D["Transmit and listen"]
    D --> E{"Collision detected?"}
    E -->|"No"| F["Transmission complete"]
    E -->|"Yes"| G["Send jam signal, random backoff"]
    G --> B
```

The diagram shows why half-duplex wastes capacity: time is spent waiting, backing off, and retransmitting.

## Collision domains

A collision domain is a region where simultaneous transmissions collide. A hub creates one collision domain shared by all its ports (see [[Hub]]). A bridge or switch gives each port its own collision domain (see [[Bridge]] and [[Switch]]). A router separates collision domains too, and also separates broadcast domains. The smaller the collision domain, the less time is wasted on contention.

## Autonegotiation

Autonegotiation is a mechanism defined in the Ethernet standards that lets two connected devices automatically agree on speed and duplex. Each device advertises the modes it supports, and both select the highest mode they share. This removes the need to set speed and duplex manually on every port.

Autonegotiation can fail in two common ways. If one side is set manually (for example, forced to 100 Mbit/s full-duplex) while the other side negotiates, the negotiator may fall back to half-duplex using a technique called parallel detection. If one side is full-duplex and the other half-duplex, a duplex mismatch occurs.

Symptoms of a duplex mismatch are distinctive: the full-duplex side sends freely, but the half-duplex side sees collisions and discards frames, so it sends TCP acknowledgements slowly or not at all. The result is low throughput, late collisions, CRC errors, and intermittent performance that is often mistaken for a bad cable. Because modern networks expect full-duplex, forcing a port to half-duplex is almost always a mistake. The fix is to let both sides autonegotiate or set both ends consistently.

> [!warning]+ Duplex mismatch is a classic troubleshooting trap
>
> A link can show "up" and still perform terribly if one side is half-duplex and the other full-duplex. Check the duplex setting and interface error counters on both ends. This is one of the first things a network professional checks when a link is slow.

## Modern switched full-duplex

In a modern LAN, each device connects to a switch port with its own transmit and receive pairs. Because the path is point-to-point and each direction has its own channel, full-duplex operation is possible with no collisions. This means a device can send and receive at the full link rate simultaneously, and CSMA/CD is no longer needed. Switched Ethernet at 1 Gbit/s and above is full-duplex by design.

The physical medium still matters. Copper Ethernet uses separate wire pairs for each direction, while fibre uses separate strands or wavelengths. Wireless remains half-duplex in nature because all devices share the air, which is one reason Wi-Fi's real throughput is well below its nominal rate. Newer Wi-Fi generations improve efficiency but do not change the fundamental half-duplex constraint.

## Security and performance notes

Performance. Full-duplex roughly doubles the potential capacity of a link compared with half-duplex, because both directions can be active at once. Half-duplex and CSMA/CD waste bandwidth on waiting, collisions, and retransmissions. A duplex mismatch can cut throughput dramatically even when bandwidth and latency look fine.

Security. Collisions and retransmissions can be exploited or abused. An attacker on a shared half-duplex medium can deliberately generate traffic to cause collisions and degrade service — a form of denial of service. In half-duplex shared environments, a device can observe all traffic on the segment, which is why hubs are insecure ([[Hub]]). Full-duplex switching isolates conversations per port, improving confidentiality, but it also means a defender cannot passively sniff another device's traffic without port mirroring or a network tap. Wireless, being shared, reintroduces the eavesdropping concern regardless of negotiated speed.

Diagnostic value. Interface counters for collisions, CRC errors, and late collisions are useful evidence during troubleshooting and incident response. A sudden rise in collisions on a switch port can indicate a duplex mismatch, a faulty cable, or malicious traffic. Module 06 labs let you observe these conditions in a safe environment.

## Where this leads

This completes Module 01's core concepts. Return to [[Network-Devices]] for the device comparison table, [[Switch]] for how switching eliminates collisions, and [[Bandwidth-Throughput-Latency-and-Jitter]] for how duplex affects measured throughput.

## References

- [IEEE 802.3-2018: IEEE Standard for Ethernet](https://standards.ieee.org/standard/802_3-2018.html)
- [IEEE 802.11-2020: IEEE Standard for Information Technology — Wireless LAN Medium Access Control and Physical Layer Specifications](https://standards.ieee.org/standard/802_11-2020.html)
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
