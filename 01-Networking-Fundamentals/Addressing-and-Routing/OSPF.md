---
title: OSPF
aliases:
  - Open Shortest Path First
  - OSPFv2
  - OSPFv3
tags:
  - networking
  - routing
  - link-state
  - igp
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# OSPF

> [!info]+ Key idea
>
> OSPF is a link-state interior routing protocol. Every router in an area builds the same map of links, then runs Dijkstra's algorithm to calculate the shortest path to each destination, using a cost based on interface bandwidth.

## Overview and standards

OSPF stands for Open Shortest Path First. It is the most widely used Interior Gateway Protocol (IGP) in enterprise networks. The current version for IPv4 is OSPFv2, specified in RFC 2328. The version for IPv6 is OSPFv3, specified in RFC 5340; later work (RFC 5838) extends OSPFv3 to carry multiple address families, including IPv4.

OSPF belongs to the link-state family introduced in [[Dynamic-Routing]]. Instead of learning distances from neighbors, each router describes its own links and floods that description to every other router in its area. All routers therefore construct an identical link-state database (LSDB). Each router then calculates paths independently, using itself as the root of the calculation.

> [!important]+ OSPF uses IP protocol 89
>
> OSPF does not use a TCP or UDP port. It runs directly over IP using IP protocol number 89, as registered with IANA. This is different from [[RIP]], which uses UDP port 520, and [[BGP]], which uses TCP port 179. A firewall rule that only allows TCP and UDP will not permit OSPF.

## Core concepts

- Link. A network segment or a point-to-point connection between two routers. OSPF describes links with an IP address, a mask or prefix, a cost, and the neighboring router.
- Link-state advertisement (LSA). A data structure that describes part of the topology. Routers flood LSAs throughout an area and store them in the LSDB.
- Link-state database. The collection of all LSAs for an area. Routers in the same area must have synchronized databases.
- Area. A logical group of routers and links that share the same LSDB. Areas reduce the size of the database and contain the impact of topology changes.
- Adjacency. A negotiated relationship between neighboring routers through which LSAs are exchanged. Not every neighbor becomes adjacent; on a broadcast network, routers form full adjacencies only with the designated router and backup designated router.
- Shortest-path tree. The result of running Dijkstra's algorithm over the LSDB. The tree lists the best path from the local router to every destination in the area.

> [!note+] LSA and LSP terminology
>
> OSPF calls its topology messages Link-State Advertisements (LSAs). The term Link-State PDU (LSP) refers to the equivalent messages in IS-IS, a different link-state protocol. You may see both terms in documentation; they are not interchangeable.

## Areas and the backbone

Large OSPF domains are divided into areas. Area 0, also called the backbone area, is the center. Every other area must connect to area 0 through an Area Border Router (ABR). Traffic between two non-backbone areas passes through the backbone.

Areas provide three benefits:

- Smaller LSDBs. A router in area 1 only stores the full topology of area 1, plus summarized information about other areas.
- Faster convergence. A link flap in one area causes recalculation mainly in that area.
- Summarization. The ABR can advertise a range of prefixes as a single summary route, reducing the table size elsewhere.

Special area types include stub areas, which block external routes and receive a default route from the ABR, and not-so-stubby areas (NSSA), which allow limited external route injection. These relate to the default-route discussion in [[Default-Routes]].

```mermaid
flowchart LR
    subgraph AREA1["Area 1"]
        R4["R4 internal"]
        ABR1["R2 ABR"]
        R4 --- ABR1
    end
    subgraph AREA0["Backbone Area 0"]
        ABR1 --- R1["R1 internal"]
        R1 --- ABR2["R3 ABR"]
    end
    subgraph AREA2["Area 2"]
        ABR2 --- R5["R5 internal"]
    end
```

R2 and R3 are ABRs: they have interfaces in area 0 and in another area. A router that injects external routes, for example redistributing static or BGP routes, is an Autonomous System Boundary Router (ASBR).

## Designated router and backup designated router

On a broadcast multi-access network such as Ethernet, every pair of routers would otherwise form an adjacency, producing a full mesh of adjacencies. With N routers that is N times (N-1) divided by 2 relationships, which wastes resources.

OSPF solves this by electing a Designated Router (DR) and a Backup Designated Router (BDR) on each broadcast segment. All other routers (DROthers) form full adjacencies only with the DR and BDR. The DR is responsible for originating a network LSA that represents the segment and for coordinating LSA flooding on it.

The election happens after neighbors reach the 2-Way state. It compares, in order, the OSPF interface priority (default 1; a priority of 0 means the router cannot become DR) and then the router ID. The highest priority wins; if priorities tie, the highest router ID wins. The election is non-preemptive: a new router with a higher priority does not take over an existing DR until the DR fails. Setting a priority of 0 on routers that should never become DR is a common design choice.

## Neighbor adjacencies and states

Neighbors are discovered with Hello packets sent to the multicast address `224.0.0.5` (all OSPF routers) or `224.0.0.6` (all DR and BDR routers). Before two routers can become neighbors, several values must match: area ID, Hello and dead intervals, authentication settings, stub-area flag, and on broadcast networks the subnet mask and MTU.

The neighbor relationship progresses through states:

```mermaid
stateDiagram-v2
    [*] --> Down
    Down --> Attempt: NBMA only — manual neighbor
    Down --> Init: Hello received
    Init --> 2Way: Two-way communication confirmed
    2Way --> ExStart: DR/BDR elected and master/slave chosen
    ExStart --> Exchange: Database description packets exchanged
    Exchange --> Loading: Link-state requests sent
    Loading --> Full: Databases synchronized
    Full --> Down: Neighbor lost or dead timer expired
```

- Down is the initial state; no Hellos have been received recently.
- Attempt applies only to Non-Broadcast Multi-Access (NBMA) networks where neighbors must be configured manually.
- Init means a Hello has been received, but the router has not yet seen itself listed in that Hello.
- 2-Way means bidirectional communication is confirmed. The DR and BDR election happens at this point.
- ExStart sets up the database exchange and selects which router is the master.
- Exchange sends database description packets, which are summaries of each router's LSDB.
- Loading requests any missing or newer LSAs.
- Full means the two LSDBs are synchronized. This is the normal steady state.

If a neighbor is stuck in Init, check for one-way communication or an ACL blocking Hellos. If it is stuck in ExStart, suspect an MTU mismatch or duplicate router IDs.

## LSA types

| Type | Name | Originated by | Purpose |
|---|---|---|---|
| 1 | Router LSA | Every router | Describes the router's links and costs within its area |
| 2 | Network LSA | DR | Describes all routers attached to a broadcast segment |
| 3 | Summary LSA | ABR | Advertises a prefix from another area |
| 4 | ASBR summary LSA | ABR | Tells other areas where to find the ASBR |
| 5 | External LSA | ASBR | Advertises a route learned from outside OSPF |
| 7 | NSSA external LSA | ASBR in an NSSA | Carries external routes inside a not-so-stubby area |

LSA 1 and 2 stay within an area. LSAs are sequenced and aged so that routers can tell which copy is newest, and they are refreshed periodically. Flooding ensures that all routers in an area receive every LSA.

## Dijkstra's algorithm and OSPF cost

Dijkstra's algorithm builds a shortest-path tree. Starting with the local router, it repeatedly selects the neighboring router with the lowest cumulative cost, adds that router's links to the tree, and continues until every reachable destination has been placed. The result is a loop-free set of paths.

OSPF's metric is a cost derived from interface bandwidth:

```text
cost = reference bandwidth / interface bandwidth
```

The result is rounded down to an integer with a minimum of 1. Cisco IOS historically used a default reference bandwidth of 100 Mbit/s. With that default, a 100 Mbit/s FastEthernet interface and a 1 Gbit/s interface both get cost 1, because 100/1000 is less than 1 and the minimum applies. This means the default cannot distinguish fast links from very fast ones.

To fix this, labs often set a common reference bandwidth on every router:

```text
R1(config)# router ospf 1
R1(config-router)# auto-cost reference-bandwidth 1000
```

With a 1000 Mbit/s reference, a 1 Gbit/s link costs 1, a 100 Mbit/s link costs 10, and a 10 Mbit/s link costs 100. The value must match on all routers in the domain, or paths will be calculated inconsistently. An administrator can also set an explicit interface cost with `ip ospf cost <value>`.

If R1 reaches a destination through R2 (cost 10) and then R3 (cost 1), the total path cost from R1 is 11. A second path with costs 5 and 5 would total 10 and be preferred, even though it has more hops. This is the key difference from [[RIP]]'s hop count.

## Authentication

OSPFv2 supports three authentication types:

- Type 0, none. The default.
- Type 1, simple password. A cleartext password is sent in the Hello and LSA headers. It offers little protection against an observer.
- Type 2, cryptographic authentication using MD5. A keyed hash protects the exchange and is the reasonable choice when OSPFv2 authentication is required.

Configuration is done per interface and per area:

```text
R1(config)# interface GigabitEthernet0/1
R1(config-if)# ip ospf authentication message-digest
R1(config-if)# ip ospf message-digest-key 1 md5 lab-secret
R1(config-if)# exit
R1(config)# router ospf 1
R1(config-router)# area 0 authentication message-digest
```

All routers on the segment and in the area must use the same settings. OSPFv3 was designed to rely on IPsec for authentication; RFC 7166 later defined an Authentication Trailer mechanism for OSPFv3. Check the exact support in the platform you are using.

## Configuration in a lab

Only OSPF-specific commands are shown; interfaces must already have IP addresses. This example places one interface in area 0 and another in area 1, making the router an ABR.

```text
R2# configure terminal
R2(config)# router ospf 1
R2(config-router)# router-id 2.2.2.2
R2(config-router)# network 10.0.12.0 0.0.0.3 area 0
R2(config-router)# network 192.168.1.0 0.0.0.255 area 1
R2(config-router)# passive-interface GigabitEthernet0/0
R2(config-router)# exit
R2(config)# interface GigabitEthernet0/1
R2(config-if)# ip ospf cost 10
R2(config-if)# end
R2# copy running-config startup-config
```

- `router ospf 1` starts an OSPF process. The number is a locally significant process ID, not the area number.
- `router-id 2.2.2.2` sets a stable 32-bit identifier, usually written like an IP address. Without it, IOS picks the highest loopback or active interface address, which can change.
- `network <address> <wildcard-mask> area <area-id>` enables OSPF on matching interfaces. The wildcard mask is the inverse of a subnet mask: `0.0.0.3` is the inverse of `255.255.255.252`, so it matches a `/30` link. `0.0.0.255` matches a `/24`.
- `passive-interface` stops Hellos on a segment where no neighbor is expected while still advertising that network.
- `ip ospf cost 10` overrides the automatic cost on an interface, useful for steering traffic in a lab.

To inject a default route into the OSPF domain from a router that has one:

```text
R2(config-router)# default-information originate
```

Add `always` if the router should advertise a default even when it has none of its own; use that option carefully because it can create a black hole.

## Verification and expected output

```text
R2# show ip ospf neighbor
R2# show ip ospf
R2# show ip ospf interface brief
R2# show ip ospf database
R2# show ip route ospf
```

- `show ip ospf neighbor` lists each neighbor, its router ID, priority, state, and the dead timer. A state of `FULL/ -` for a point-to-point neighbor or `FULL/DR`, `FULL/BDR`, or `FULL/DROTHER` on a broadcast segment is healthy. `2WAY/DROTHER` between two non-DR routers on Ethernet is normal.
- `show ip ospf` reports the process ID, router ID, area information, and the last SPF calculation time. Frequent SPF recalculations suggest an unstable link.
- `show ip ospf interface brief` shows which interfaces are in which area and their costs.
- `show ip ospf database` lists the LSAs in the LSDB by type and link-state ID.
- `show ip route ospf` shows OSPF-learned routes. Lines beginning with `O` are intra-area, `O IA` are inter-area, and `O E1` or `O E2` are external routes from an ASBR. Brackets such as `[110/11]` show AD 110 and total cost 11.

Expected neighbor output:

```text
R2# show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
1.1.1.1           1   FULL/DR         00:00:35    10.0.12.1       GigabitEthernet0/1
3.3.3.3           0   FULL/ -         00:00:31    10.0.23.2       GigabitEthernet0/2
```

The first neighbor is full with the DR on a broadcast link; the second is a point-to-point adjacency with no DR election.

## Security considerations

- Authenticate all OSPF adjacencies. Without authentication, any device on the segment can send Hellos and attempt to form an adjacency or inject LSAs. Use MD5 for OSPFv2.
- Make user-facing interfaces passive. A workstation has no reason to receive OSPF Hellos.
- Filter routes at area borders and at redistribution points. An ASBR should advertise only the external prefixes that are intended to be visible.
- Protect the control plane. A flood of crafted LSAs can force repeated SPF calculations and exhaust router CPU. Rate limiting, authentication, and correct area design reduce exposure.
- Watch for duplicate router IDs and mismatched area IDs or timers, which are common causes of adjacency failure and can be induced deliberately.
- OSPF gives a router a complete view of its area. That information is useful to an attacker mapping the network, so control who can access routing devices and their diagnostics.

## Related notes

- [[Dynamic-Routing]] — link-state versus distance-vector and path-vector protocols.
- [[RIP]] — the older distance-vector protocol compare with OSPF.
- [[BGP]] — the exterior protocol used between autonomous systems.
- [[Routing-Tables]] — how OSPF routes appear in the table and why AD 110 matters.
- [[Default-Routes]] — stub areas and default injection.

## References

- [RFC 2328: OSPF Version 2](https://www.rfc-editor.org/rfc/rfc2328)
- [RFC 5340: OSPF for IPv6](https://www.rfc-editor.org/rfc/rfc5340)
- [RFC 5838: Support of Address Families in OSPFv3](https://www.rfc-editor.org/rfc/rfc5838)
- [RFC 7166: Supporting Authentication Trailer for OSPFv3](https://www.rfc-editor.org/rfc/rfc7166)
- [IANA: Protocol Numbers](https://www.iana.org/assignments/protocol-numbers/protocol-numbers.xhtml)
