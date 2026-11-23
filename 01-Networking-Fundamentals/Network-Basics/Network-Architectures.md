---
title: Network Architectures
aliases:
  - Hierarchical Network Design
  - Three-Tier Architecture
tags:
  - networking
  - architecture
  - design
  - security
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Network Architectures

> [!info]+ Key idea
>
> Large networks are designed in layers — commonly core, distribution, and access — so that failure, performance, and security can be controlled at each layer. This hierarchical pattern appears in campus and data-center designs and creates natural security zones.

[[Network-Topologies]] introduced the tree and mesh shapes. This note shows how those shapes become a practical design: the three-tier hierarchical model, its collapsed-core variant, campus and data-center patterns, redundancy, and the relationship between architecture and security zones.

## Why hierarchy

A flat network where every device connects to every other becomes impossible to manage, troubleshoot, and secure. Hierarchy solves this by dividing the network into layers with distinct jobs. Each layer has a bounded scope, so a change or failure in one area has limited impact. It also makes the network predictable: traffic follows known paths between layers, which is exactly what a defender wants when placing controls.

The classic Cisco design model identifies three layers: access, distribution, and core. This is a design framework, not a protocol or a mandatory standard, but it is widely taught and applied.

## The three-tier model

Access layer. This is where end devices connect: computers, phones, printers, cameras, and wireless access points. Access switches provide ports, enforce port-level security, and assign devices to VLANs. Because it touches users directly, the access layer is where many security controls begin.

Distribution layer. This layer aggregates access switches and makes policy decisions. It is where routing between VLANs often happens, where access control lists filter traffic, and where redundancy is concentrated. The distribution layer is the boundary between local workgroups and the rest of the network.

Core layer. The core is the high-speed backbone that carries traffic between distribution blocks and toward the internet or data center. Its job is fast, reliable transport. The core avoids expensive per-packet filtering so it can forward at maximum speed.

```mermaid
flowchart TB
    CORE["Core layer<br/>(high-speed backbone)"]
    D1["Distribution block 1"]
    D2["Distribution block 2"]
    A1["Access switches<br/>Floor 1"]
    A2["Access switches<br/>Floor 2"]
    A3["Access switches<br/>Floor 3"]
    A4["Access switches<br/>Floor 4"]
    U1["End devices<br/>+ APs"] --> A1
    U2["End devices<br/>+ APs"] --> A2
    U3["End devices<br/>+ APs"] --> A3
    U4["End devices<br/>+ APs"] --> A4
    A1 --> D1
    A2 --> D1
    A3 --> D2
    A4 --> D2
    D1 --> CORE
    D2 --> CORE
```

In the diagram, traffic from end devices rises through access switches, is aggregated and filtered at distribution, and crosses the core only when it must leave its block. The arrows show the normal path; redundancy adds alternative links between distribution and core.

## Collapsed core

Not every network needs three physical layers. In a small campus or a single building, the core and distribution functions can be combined into one layer, producing a two-tier design called a collapsed core. It reduces cost and complexity while keeping the benefits of separation between access and the rest of the network. Many small and medium organizations use this design.

| Design | Layers | Best for | Trade-off |
|---|---|---|---|
| Three-tier | Core, distribution, access | Large campuses, high traffic | More hardware and complexity |
| Collapsed core | Combined core/distribution, access | Small campuses, single buildings | Less scalability and separation |
| Flat | No hierarchy | Very small networks | Poor scalability and security |

## Campus and data-center patterns

Campus networks. A campus connects multiple buildings in a contained area (a CAN, see [[Types-of-Networks]]). A common pattern assigns a distribution block per building or per group of floors, with access switches in wiring closets. Wireless is integrated through access points at the access layer, often with a controller managing them. Users are grouped into VLANs by function rather than by physical location.

Data-center networks. Data centers carry heavy server-to-server and client-to-server traffic. A widely used pattern is the spine-leaf architecture: leaf switches connect servers at the edge, and spine switches interconnect all leaves. Every leaf connects to every spine, providing predictable paths and high bandwidth. This is a mesh-like design optimized for east-west traffic (between servers) as well as north-south traffic (in and out of the data center).

## Redundancy

Redundancy means having extra links or devices so the network survives failures. It is applied at multiple levels:

- Power: dual supplies, uninterruptible power supplies, and generators.
- Devices: redundant switches and routers, often paired.
- Links: multiple paths between layers, so one cable cut does not isolate a block.
- Protocols: spanning tree at layer 2 blocks redundant paths until needed; routing protocols at layer 3 find alternate paths automatically. See [[Switch]] and [[Routing-Fundamentals]].

Redundancy must be designed carefully. Redundant layer-2 links create loops unless STP is active, and redundant paths complicate firewall rule placement because traffic might take either route.

## Architecture and security zones

Hierarchy creates natural places to enforce security. A security zone is a group of systems that share a trust level and policy. Network architects place controls at the boundaries between zones.

- The access layer limits who can connect using port security and 802.1X authentication, and separates users with VLANs.
- The distribution layer applies access control lists between VLANs and filters traffic between workgroups.
- The edge between the campus and the internet is where firewalls, NAT, and intrusion prevention systems sit.
- A demilitarized zone (DMZ) holds public-facing servers such as web and mail servers, separated from the internal network so a compromise there does not give direct access to internal hosts.
- The data center has its own zones separating application, database, and management traffic.

This approach supports the principle of least privilege and defence in depth: even if an attacker compromises one device, the architecture limits how far they can move. The concept of segmentation is developed further in the network-security domain.

> [!tip]+ Architecture as a security tool
>
> A well-layered network turns vague security goals into concrete placement rules: "filter at distribution," "mirror traffic at access," "screen at the edge." A flat network offers no such structure, which is one reason architecture is a security decision, not just a performance one.

## Where this leads

Connect this back to [[Network-Topologies]] for the underlying shapes and [[Client-Server-Architecture]] for the traffic patterns the design must carry. [[Network-Characteristics-and-Components]] explains how redundancy and hierarchy affect reliability and scalability.

## References

- [Cisco: Campus Network Design Overview](https://www.cisco.com/c/en/us/td/docs/solutions/Enterprise/Campus/campover.html)
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
- [RFC 1812: Requirements for IP Version 4 Routers](https://www.rfc-editor.org/rfc/rfc1812)
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://csrc.nist.gov/pubs/sp/800/41/r1/final)
