---
title: Routing Fundamentals
aliases:
  - Routing Basics
  - Packet Forwarding Fundamentals
  - Introduction to Routing
tags:
  - networking
  - routing
  - fundamentals
  - layer-3
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Routing Fundamentals

> [!info]+ Key idea
>
> Routing is the process of moving packets between different IP networks. A router reads the destination address in each packet, looks up the best matching path in its routing table, and hands the packet to the next router along that path.

## What routing is and why it exists

An IP network is not one giant flat space. It is many smaller networks joined together. A host (a computer, phone, or server) can usually reach devices on its own local network directly, using Layer 2 addresses. It cannot reach devices on a remote network by itself, because a local network's broadcast does not cross a router.

Routing exists to solve this problem. Routing is the process of choosing a path (a route) through an interconnected set of networks and forwarding packets along that path. A router (a device that operates at Layer 3, the Network Layer) connects multiple IP networks and forwards packets between them.

Without routing, the internet would not work. Every time you open a website, your packet passes through several routers, each making a small local decision. None of them knows the entire path from start to finish. They only know which neighboring router is closer to the destination.

> [!note]+ Routing versus forwarding
>
> These terms are often used together but mean different things. Routing is the control-plane process of building and maintaining the map of reachable destinations. Forwarding is the data-plane process of moving an individual packet from an incoming interface to an outgoing interface based on that map. This note focuses on the ideas behind both; [[Routing-Tables]] looks at the map in detail.

## The router's job

A router has three main responsibilities.

- Learn which destination networks are reachable and through which neighbor. Directly connected networks are learned automatically because the router has an interface in them. Remote networks are learned from a configuration ([[Static-Routing]]) or from other routers ([[Dynamic-Routing]]).
- Maintain a routing table, also called a Routing Information Base (RIB), that stores the best known path to each destination prefix (a network address plus its mask length, for example `192.168.1.0/24`).
- Forward packets by looking up the destination IP address in that table, selecting the best match, and sending the packet out the indicated interface toward the next hop (the next router on the path).

A router also performs two important housekeeping tasks while forwarding. It decrements the Time to Live (TTL) field in the IP header and discards the packet if the value reaches zero, sending an ICMP Time Exceeded message back to the source. It also replaces the Layer 2 frame header at every hop, because the next router has a different MAC address. Both mechanisms are explained in [[Traceroute-and-Packet-Forwarding]].

## Hop-by-hop forwarding

Routing is a hop-by-hop process. A hop is one router along the path. When a packet arrives, the router does not plan the whole journey. It asks a simpler question: which of my neighboring routers is on the best path to this destination?

The diagram below shows two local networks joined by one router. PC-A is on `192.168.1.0/24` and PC-B is on `192.168.2.0/24`. Router R1 has one interface in each network.

```mermaid
flowchart LR
    subgraph LAN1["LAN A — 192.168.1.0/24"]
        PCA["PC-A 192.168.1.10"]
        SW1["Switch A"]
    end
    subgraph LAN2["LAN B — 192.168.2.0/24"]
        SW2["Switch B"]
        PCB["PC-B 192.168.2.10"]
    end
    PCA --- SW1
    SW1 ---|"G0/0 192.168.1.1"| R1["Router R1"]
    R1 ---|"G0/1 192.168.2.1"| SW2
    SW2 --- PCB
```

When PC-A sends a packet to PC-B, the destination address `192.168.2.10` is not on PC-A's own network. PC-A therefore sends the frame to its default gateway (the router), using the router's MAC address as the Layer 2 destination. R1 receives the frame, removes it, examines the IP destination, and finds a directly connected route for `192.168.2.0/24` out of its G0/1 interface. It builds a new frame addressed to PC-B's MAC address and sends it on LAN B. The IP source and destination addresses never change; only the Layer 2 addresses change at the router.

If a third network were added beyond another router, R1's table would contain a route saying "to reach that network, send to router R2 at this next-hop address." R1 would forward the packet to R2, and R2 would repeat the decision. That is hop-by-hop forwarding.

## The routing table's purpose

The routing table is the router's decision list. Each entry says, in effect, "for destinations in this prefix, use this exit interface and/or this next-hop router, learned from this source, with this cost."

A router consults the table for every packet. The most specific matching entry wins, a rule called longest prefix match. For example, a route for `192.168.1.0/24` is preferred over a route for `192.168.0.0/16` when the destination is `192.168.1.10`, because `/24` is more specific than `/16`. If no specific route matches, the router uses the default route (`0.0.0.0/0`), which matches every destination. If there is no route at all, the packet is dropped and an ICMP Unreachable message may be returned.

The fields, route sources, and worked examples are covered in [[Routing-Tables]]; the last-resort path is covered in [[Default-Routes]].

## Routing domains and autonomous systems

A routing domain is a collection of routers under one administrative control that share a common routing policy and exchange routing information with each other. Inside a routing domain, the routers agree on how to reach destinations.

On the global internet, a routing domain is called an autonomous system (AS). An AS is a set of IP networks and routers controlled by one organization, such as an internet service provider (ISP), a university, or a large company. Each AS has a unique Autonomous System Number (ASN). Routing inside an AS uses an Interior Gateway Protocol (IGP) such as [[OSPF]] or [[RIP]]. Routing between ASes uses an Exterior Gateway Protocol (EGP), which on the modern internet means [[BGP]].

The distinction matters because the two jobs are different. An IGP optimizes for fast convergence and technical metrics such as bandwidth. An EGP optimizes for policy, such as which provider to use, which routes to advertise, and which business relationships to honor.

## Path selection

When a router has more than one possible path to the same destination, it must choose one. The decision uses several ideas in a fixed order.

1. Prefix specificity. Longest prefix match is applied when forwarding, so the most specific installed route always wins for a particular packet.
2. Administrative distance (AD). This is a local trust value assigned to a route source. Lower is more trusted. A connected route has AD 0, a static route 1, OSPF 110, and RIP 120. If two different protocols offer the same prefix, the router installs the one from the more trusted source. AD is local to the router and is never advertised to other routers.
3. Metric. Within one routing protocol, the metric decides between paths. [[RIP]] uses hop count, [[OSPF]] uses a cost based on bandwidth, and [[BGP]] uses attributes such as AS_PATH length and local preference.

Administrative distance and metrics are used to decide which routes go into the routing table. Longest prefix match is then used to decide which installed route forwards a given packet. Mixing these two stages is a common source of confusion; [[Routing-Tables]] separates them carefully.

## Convergence: convergent and divergent networks

Convergence is the state in which all routers in a routing domain have consistent, up-to-date information about reachable destinations after a change, such as a link failure or a new network appearing.

- A converged network has stable, agreeing routing tables. Traffic flows along valid paths.
- A divergent network has routers with inconsistent views. One router may believe a path is valid while another has already withdrawn it. Divergence can cause routing loops (packets circling between routers until TTL expires), black holes (traffic sent to a router that has no valid onward path), and temporary outages.

The time a network takes to converge after a change is a key measure of routing protocol quality. Link-state protocols such as OSPF usually converge faster than distance-vector protocols such as RIP. BGP can converge more slowly because it carries policy and a very large table.

> [!warning]+ Divergence is a normal transient state
>
> During a topology change, a short period of divergence is expected. The goal of a well-designed protocol is to minimize its duration and avoid loops while it lasts. Persistent divergence usually indicates a misconfiguration, a failing link, or a policy conflict.

## Static and dynamic routing

There are two broad ways to populate a routing table.

- Static routing means a person manually configures each route. It is predictable, uses no protocol overhead, and is simple on small networks. It does not adapt to failures; if a path disappears, the static route stays in the table until someone changes it. See [[Static-Routing]].
- Dynamic routing means routers exchange reachability information automatically using a routing protocol. They can discover new paths and react to failures. The cost is configuration complexity, protocol traffic, and a convergence period after changes. See [[Dynamic-Routing]].

Most real networks use both. Static routes handle simple cases such as a default route toward an ISP, while a dynamic protocol handles the internal network that changes more often.

## Security importance

Routing determines where traffic goes, so it is a security-relevant function. An attacker who can inject false routing information can redirect traffic through a system they control, creating an on-path position for observation or modification. This is the basis of route hijacking and route leak incidents on the internet, discussed in [[BGP]].

Defensive measures include authenticating routing protocol neighbors, filtering which prefixes are accepted and advertised, using passive interfaces where no routing neighbor is expected, and monitoring routing tables for unexpected changes. Understanding how a router decides where to send packets is a prerequisite for investigating network outages, man-in-the-middle attacks, and misconfigurations.

## Related notes

- [[Router]] — the device that performs routing.
- [[Routing-Tables]] — fields, longest prefix match, and administrative distance in detail.
- [[Static-Routing]] and [[Dynamic-Routing]] — the two ways to build routes.
- [[Default-Routes]] — the last-resort route.
- [[Traceroute-and-Packet-Forwarding]] — TTL, ARP, and frame rewrite at each hop.

## References

- [RFC 1812: Requirements for IP Version 4 Routers](https://www.rfc-editor.org/rfc/rfc1812)
- [Cisco: Understand Administrative Distance](https://www.cisco.com/c/en/us/support/docs/ip/border-gateway-protocol-bgp/15986-admin-distance.html)
- [RFC 4271: A Border Gateway Protocol 4 (BGP-4)](https://www.rfc-editor.org/rfc/rfc4271)
- [Cisco: IP Routing Troubleshooting TechNotes index](https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/7039-1.html)
