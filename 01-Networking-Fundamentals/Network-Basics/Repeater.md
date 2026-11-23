---
title: Repeater
aliases:
  - Signal Repeater
  - Physical Layer Regenerator
tags:
  - networking
  - devices
  - layer1
  - physical-layer
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Repeater

> [!info]+ Key idea
>
> A repeater is a layer-1 device that receives a weakened signal and regenerates it so it can travel farther. It does not read addresses or data; it simply restores the signal, and in doing so it extends the collision domain rather than dividing it.

[[Network-Devices]] placed the repeater at the physical layer, and [[Hub]] described it as a multiport version of the same idea. This note explains why signal regeneration is needed, what a repeater does, and what replaced it.

## Why signals need regeneration

A signal travelling along a cable or through the air loses strength as it goes. This loss is called attenuation. It is caused by the resistance of the conductor, the imperfect insulating properties of the medium, and interference from nearby electrical noise. The farther a signal travels, the weaker and more distorted it becomes. Beyond a certain distance the receiving device can no longer reliably tell a 1 from a 0, and errors appear.

Every transmission medium has a maximum usable segment length. Traditional copper Ethernet, for example, has a limit of 100 metres for a cable segment. A repeater is placed at that limit to receive the weakened signal, clean it up, and send a fresh, full-strength copy onward. In effect it lets a network span more distance than a single cable would allow.

> [!note]+ Regeneration, not amplification
>
> A repeater does more than simply make a signal louder. It receives the incoming bits, retimes and reshapes them, and retransmits a clean copy. This is regeneration. A simple analogue amplifier would also boost the noise along with the signal. The distinction matters because digital networks need clean 1s and 0s, not just stronger ones.

## How a repeater operates

A repeater works entirely at layer 1, the physical layer. It has two ports. When a signal arrives on one port, the repeater reads the bit stream and retransmits it, bit for bit, on the other port. It has no concept of an address, a frame, or a destination. It does not know or care what the data means.

Because it does not interpret the data, a repeater cannot make forwarding decisions. It also does not reduce collisions. A collision domain is a group of devices in which simultaneous transmissions interfere. Since a repeater blindly passes every signal through, the segments on both sides remain one collision domain. The same is true of broadcast domains, which a repeater also does not separate.

```mermaid
flowchart LR
    A["Device A"] ---|"weakened signal"| R["Repeater<br/>(regenerates bits)"]
    R ---|"fresh full-strength signal"| B["Device B"]
```

The diagram captures the whole purpose: the signal arrives tired and leaves restored. Nothing else about the communication changes.

## Collision-domain effects

Extending a network with repeaters has a cost. Because all repeated segments share one collision domain, every device on every segment still competes for the same medium. Adding repeaters lets you cover more ground, but it does not let more devices talk at once. In half-duplex Ethernet using CSMA/CD (Carrier Sense Multiple Access with Collision Detection), a larger collision domain means more devices contending and more chances of collision.

There are also practical limits to how many repeaters can be placed in a chain, defined in Ethernet standards as the "5-4-3 rule" in older 10 Mbit/s networks (five segments, four repeaters, three populated segments). Modern switched networks avoid this constraint entirely, so the rule is mainly of historical interest. The duplex and collision concepts are developed in [[Full-Duplex-Half-Duplex-and-Simplex]].

## Modern equivalents

Physical repeaters are rare in modern networks. They have been replaced by better technologies:

- Switches. A switch regenerates the signal on each port as part of forwarding, and it separates collision domains per port. It does the regeneration job and adds intelligence. See [[Switch]].
- Fiber optic links. Fiber supports much longer distances than copper before attenuation becomes a problem, reducing the need for regeneration. Long-haul fiber links use optical amplifiers and regenerators, which are the professional descendants of the repeater.
- Wi-Fi range extenders and mesh systems. A wireless repeater receives and retransmits a radio signal to extend coverage. These work on the same principle, though they operate at the wireless physical and link layers. See [[Access-Point]].
- Signal boosters. Consumer "WiFi boosters" and cellular repeaters amplify or regenerate radio signals; their quality and security vary widely.

> [!warning]+ Repeaters and security
>
> A repeater extends a shared medium, so it also extends the reach of anyone sniffing traffic on that medium. It provides no isolation and no filtering. If you need to segment a network for security, use a switch with VLANs or a router — not a repeater. See [[Hub]] for why shared media exposes traffic.

## Where this leads

Continue to [[Hub]] for the multiport version of a repeater and [[Bridge]] for the first device that could filter by address. [[Network-Devices]] compares all of these devices in one table.

## References

- [IEEE 802.3-2018: IEEE Standard for Ethernet](https://standards.ieee.org/standard/802_3-2018.html)
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
- [ITU-T Recommendation X.200: OSI Basic Reference Model](https://www.itu.int/rec/T-REC-X.200-199407-I/en)
