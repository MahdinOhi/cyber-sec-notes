---
title: Network Topologies
aliases:
  - Network Topology Types
  - Physical and Logical Layouts
tags:
  - networking
  - fundamentals
  - topology
  - design
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Network Topologies

> [!info]+ Key idea
>
> A topology is the pattern in which devices are connected. Each pattern — bus, star, ring, mesh, tree, hybrid, or point-to-point — has a different cost, failure domain, and security character. Physical layout and logical layout need not be the same.

[[Types-of-Networks]] classified networks by size. This note classifies them by shape. The shape matters because it determines what happens when a cable breaks, how expensive the cabling is, and where an attacker can observe or interrupt traffic.

## Physical versus logical topology

Physical topology is the actual arrangement of cables and devices. Logical topology is the way data appears to flow through the network, regardless of the physical wiring. These can differ. A network physically wired as a star (all devices connected to a central switch) can behave logically as a bus if that switch is a hub: every frame is seen by every device. Understanding both views prevents confusion when reading documentation.

## Bus topology

In a bus topology, every device shares one central communication line, called the backbone or segment. Each device taps into the shared line, and a signal from one device travels along the whole cable. Special terminators at each end absorb the signal so it does not reflect back.

```mermaid
flowchart LR
    T1["Terminator"] --- A["Node A"] --- B["Node B"] --- C["Node C"] --- D["Node D"] --- T2["Terminator"]
```

- Cost: very low; one cable serves all devices.
- Failure domain: a break anywhere in the main cable splits the network. A faulty terminator disrupts everything.
- Operation: only one device can transmit at a time. Shared medium means collisions are possible.
- Security: every node can see every transmission, so confidentiality depends on higher layers. There is no natural isolation between devices.
- Status: largely historical. Early Ethernet used a bus; modern Ethernet uses a star of switches even though it can behave logically like a shared bus when hubs are involved. See [[Hub]].

## Star topology

In a star topology, every device connects to a central device — a switch in modern networks, formerly a hub. The central device forwards traffic between the outer nodes.

```mermaid
flowchart TB
    S["Central switch"]
    A["Node A"] --- S
    B["Node B"] --- S
    C["Node C"] --- S
    D["Node D"] --- S
```

- Cost: moderate; each node needs its own cable to the center.
- Failure domain: a failed node or its cable affects only that node. Failure of the central switch takes down the whole network.
- Operation: easy to add, remove, and troubleshoot devices. With a switch, each connection is its own collision domain and the switch learns which port leads to which device (see [[Switch]]).
- Security: the central device is a natural choke point for monitoring, access control, and VLAN segmentation. It is also a high-value target.
- Status: the dominant topology in modern LANs.

## Ring topology

In a ring topology, each device connects to exactly two neighbors, forming a closed loop. Data travels around the ring in one direction until it reaches its destination, with each device regenerating and passing on the signal.

```mermaid
flowchart LR
    A["Node A"] --> B["Node B"] --> C["Node C"] --> D["Node D"] --> A
```

- Cost: moderate; each node needs two links.
- Failure domain: in a simple ring, a single break or device failure stops the whole loop. Dual rings or bypass switches improve resilience.
- Operation: traffic delays grow with the number of nodes because data may pass through many devices.
- Security: a node in the ring can observe traffic passing through it. Token-based rings avoid collisions but add complexity.
- Status: Token Ring and FDDI are historical. The logical ring idea survives in protocols such as Spanning Tree and in some metropolitan and optical networks.

## Mesh topology

In a mesh topology, devices are interconnected with many paths. A full mesh connects every device to every other device. A partial mesh connects only some pairs, balancing resilience against cost.

```mermaid
flowchart TB
    A["Router A"] --- B["Router B"]
    A --- C["Router C"]
    A --- D["Router D"]
    B --- C
    B --- D
    C --- D
```

- Cost: high. A full mesh with n nodes needs n(n-1)/2 links, so it grows quickly.
- Failure domain: very small. Many alternate paths mean the network survives multiple link or device failures.
- Operation: routing protocols can choose among paths and reroute around failures. This is the standard design in the core of large networks and on the internet.
- Security: multiple paths can make traffic interception harder, but they also enlarge the attack surface and complicate firewall placement.
- Status: full mesh is used where resilience is critical and links are few, such as between a small set of core routers. Partial mesh is the practical compromise.

## Tree topology

A tree topology is a hierarchy: a root node branches into child nodes, which branch further. It combines features of star and bus, and is the natural shape of hierarchical network design.

```mermaid
flowchart TB
    ROOT["Core / root"]
    ROOT --> D1["Distribution 1"]
    ROOT --> D2["Distribution 2"]
    D1 --> A1["Access switch 1"]
    D1 --> A2["Access switch 2"]
    D2 --> A3["Access switch 3"]
    D2 --> A4["Access switch 4"]
```

- Cost: moderate and predictable.
- Failure domain: failure of an upper node disconnects everything beneath it; lower failures are localized.
- Operation: hierarchical addressing, routing, and management become possible, which is why large networks use it. See [[Network-Architectures]].
- Security: natural place to enforce policy at each layer of the hierarchy.
- Status: the standard pattern for campuses and data centers.

## Hybrid topology

A hybrid topology combines two or more basic topologies. A campus might use a tree of stars, with full mesh between core routers and rings in a metropolitan link. Most real networks are hybrid. The advantage is flexibility; the cost is complexity in design, documentation, and troubleshooting.

## Point-to-point topology

A point-to-point topology is the simplest case: a dedicated link between exactly two devices. Two routers connected by a fiber strand, or a computer connected directly to another computer, form a point-to-point link. There is no shared medium, so there are no collisions and no ambiguity about who receives the signal. It is the building block from which all other topologies are assembled.

## Comparing the topologies

| Topology | Cabling cost | Failure impact | Collision or contention | Typical modern use |
|---|---|---|---|---|
| Bus | Very low | Whole segment fails on a break | Shared medium, collisions | Historical Ethernet |
| Star | Moderate | Central device is single point of failure | None with a switch | Modern LANs |
| Ring | Moderate | Break can stop the loop | Ordered access (token) | Historical tokens, some optical rings |
| Full mesh | Very high | Very resilient | None | Small core router groups |
| Partial mesh | High | Resilient with alternate paths | None | WAN and internet core |
| Tree | Moderate | Upper failure disconnects a branch | None with switches | Campus and data center |
| Hybrid | Varies | Depends on the mix | Depends on the mix | Most real networks |
| Point-to-point | Low per link | Only that link | None | Router interconnects |

## Operational and security implications

Topology shapes three practical concerns.

Failure domains are the parts of a network affected by one failure. Smaller failure domains mean better availability. Stars and trees localize endpoint failures; buses and simple rings spread them. Redundancy — extra links and devices — shrinks failure domains further, but redundancy combined with layer-2 loops can create broadcast storms unless a loop-prevention protocol such as STP is running (see [[Switch]]).

Observability is shaped by the layout. A central switch in a star is an ideal place to mirror traffic to a monitoring tool. A mesh gives many paths to watch. A shared bus lets any node sniff all traffic on the segment, which is why hubs are insecure.

Attack surface follows connections. Every link and every device is a potential entry point. A designer places firewalls, segmentation, and access controls at the natural boundaries created by the topology — between branches of a tree or at the edge where the network meets a WAN. The goal is to limit how far an attacker can move after compromising one device.

> [!warning]+ Layer-2 loops
>
> Adding redundant links in a switched (layer-2) network creates loops. Frames can circulate endlessly and multiply, producing a broadcast storm that can overwhelm the network. Spanning Tree Protocol blocks redundant paths until needed. This is a direct consequence of topology choice.

## Where this leads

[[Network-Devices]] introduces the hardware that builds these topologies, with a link to each individual device note. [[Network-Architectures]] then shows how the tree and mesh ideas are applied in real campus and data center designs.

## References

- [IEEE 802.1D-2004: IEEE Standard for Local and Metropolitan Area Networks — Media Access Control Bridges](https://standards.ieee.org/standard/802_1D-2004.html)
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
- [Cisco: Campus Network Design Overview](https://www.cisco.com/c/en/us/td/docs/solutions/Enterprise/Campus/campover.html)
