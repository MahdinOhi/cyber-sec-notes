---
title: Dynamic Routing
aliases:
  - Dynamic Routing Protocols
  - Routing Protocol Overview
tags:
  - networking
  - routing
  - protocols
  - convergence
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Dynamic Routing

> [!info]+ Key idea
>
> Dynamic routing lets routers discover reachable networks and adapt to changes automatically. Neighboring routers exchange routing information, each router calculates its own best paths, and the network reconverges after a failure without human intervention.

## Why dynamic routing exists

[[Static-Routing]] works when a network is small and stable. It breaks down when there are many routers, when links can fail, or when networks are added and removed often. In a network with 50 routers, a single new subnet might require edits on dozens of devices, and a failed link would leave traffic flowing into a dead end until someone noticed.

Dynamic routing protocols automate this work. Each router runs a protocol process that talks to neighboring routers, learns which destinations they can reach, chooses the best path to each destination, and installs those paths in the routing table. When a link or router fails, the neighbors detect the change, pass the news on, and the network finds new paths.

The trade-off is complexity. A dynamic protocol consumes bandwidth for updates, memory for topology data, and CPU for path calculations. It also introduces a convergence period during which routers may briefly disagree. The design goal is to keep that period short and loop-free.

## How routers exchange reachability information

The exact mechanism depends on the protocol family, but the general pattern is similar.

1. A router identifies neighboring routers on its attached networks. This is usually done with Hello messages, small packets sent periodically to a multicast address. Neighbors must agree on parameters such as timers, area or autonomous system, and authentication before they become adjacent.
2. Routers advertise the networks they can reach. A distance-vector protocol sends a list of destinations and distances. A link-state protocol describes its own links and their costs. A path-vector protocol advertises destinations together with the sequence of autonomous systems the advertisement has passed through.
3. Each router stores what it learns in a routing database and runs an algorithm to choose the best path to each destination.
4. The chosen paths are installed in the routing table described in [[Routing-Tables]]. If a better path appears or an existing one disappears, the table is updated.
5. Changes are propagated. Some protocols send periodic full updates, some send only changes (triggered updates), and some send incremental updates with sequence numbers and acknowledgements.

> [!note]+ Control plane and data plane
>
> These exchanges happen in the control plane, the part of a router that builds the routing table. The data plane is the part that forwards user packets using that table. A routing protocol failure affects the control plane; packets already on their way are forwarded based on the table that exists at that moment.

## Convergence

Convergence is the state in which all routers in a routing domain agree on the reachable destinations after a change. The time from the change to that agreement is convergence time.

Consider a simple chain: R1 connected to R2 connected to R3, with R1 learning about a network behind R3. If the R2-to-R3 link fails, R2 notices first. It must tell R1 that the path is gone or that a new path exists. Until R1 updates its table, it keeps sending traffic toward R2, which no longer has a valid onward route. That interval is divergence, and it can cause dropped traffic or loops.

Factors that affect convergence time:

- Failure detection speed, often controlled by Hello and dead timers or by hardware link-down signals.
- How quickly the change is advertised and propagated through the network.
- How long the path calculation takes, which depends on the algorithm and the size of the topology.
- Whether the protocol uses mechanisms such as triggered updates, hold-down timers, or incremental calculations.

The diagram below shows the same three-router chain before and after a link failure.

```mermaid
flowchart LR
    subgraph BEFORE["Before failure — converged"]
        A1["R1"] --- B1["R2"] --- C1["R3"] --- N1["Network N"]
    end
    subgraph AFTER["After R2–R3 link fails — reconverging"]
        A2["R1"] --- B2["R2"]
        C2["R3"] --- N2["Network N"]
        B2 -. "path withdrawn" .-> X["No route via R2"]
    end
```

Link-state protocols such as [[OSPF]] generally converge quickly because every router has a full map and can recalculate independently. Distance-vector protocols such as [[RIP]] converge more slowly because information travels one neighbor at a time. [[BGP]] may converge slowly by design because it carries policy decisions across a very large table.

## Metrics

A metric is the value a routing protocol uses to rank paths to the same destination. Lower is usually better, though a protocol can define the rules however it needs.

- Hop count counts routers along the path. [[RIP]] uses this simple metric and caps it at 15, so it cannot distinguish a fast link from a slow one.
- Cost based on bandwidth is used by [[OSPF]]. A high-bandwidth link gets a low cost, so fast paths are preferred.
- Composite metrics combine bandwidth, delay, reliability, and load, as EIGRP does.
- Path attributes are used by [[BGP]]. AS_PATH length, local preference, and MED (Multi Exit Discriminator) are examples; policy often matters more than raw speed.

A metric is meaningful only inside one protocol. You cannot compare a RIP hop count of 3 with an OSPF cost of 30. When routes to the same prefix arrive from different protocols, a router uses administrative distance instead, which is a local trust ranking described in [[Routing-Tables]].

## Routing protocol categories

### Distance-vector protocols

A distance-vector router knows only two things about a destination: the direction (the next-hop neighbor) and the distance (the metric). It learns these from its neighbors, which is why the approach is sometimes called routing by rumor. The underlying algorithm is associated with Bellman and Ford.

Routers send periodic updates containing their whole table to directly connected neighbors. When a neighbor advertises a destination with a distance of N, the receiving router adds its own cost to reach that neighbor, giving N + 1 in hop-count terms. Over time, this propagates reachability through the network.

The main weakness is slow convergence and the risk of routing loops, especially the count-to-infinity problem. Mechanisms such as split horizon, poison reverse, and hold-down timers reduce these problems; [[RIP]] explains them.

### Link-state protocols

A link-state router builds a complete map of its area. Each router describes its own links, their costs, and its neighbors in a link-state advertisement (LSA). These advertisements are flooded to every router in the area, so all routers build an identical link-state database.

Each router then runs Dijkstra's algorithm to compute a shortest-path tree with itself as the root. Because everyone starts from the same map, loops are much less likely than with distance-vector routing, and convergence is usually faster. The cost is more memory and more CPU, plus design constraints such as areas. [[OSPF]] is the main link-state IGP in this series; IS-IS is a similar protocol often used by service providers.

### Path-vector protocols

A path-vector protocol advertises each destination with the full path of autonomous systems it has traversed. This is the approach used by [[BGP]], the routing protocol of the internet.

Because a router can see the AS path, it can detect loops by checking whether its own autonomous system number already appears in the path. It can also apply policy: prefer shorter paths, prefer one provider over another, or refuse to carry routes from a particular AS. Path-vector routing scales to the internet's huge routing table because it exchanges reachability between autonomous systems rather than every internal link.

## IGP, EGP, and autonomous systems

Routing protocols are divided by scope.

- An Interior Gateway Protocol (IGP) runs inside one autonomous system. Its job is to find efficient paths within an organization's network. RIP, OSPF, IS-IS, and EIGRP are IGPs.
- An Exterior Gateway Protocol (EGP) runs between autonomous systems. The original protocol literally named EGP is obsolete; the modern EGP is BGP.

An autonomous system (AS) is a network or group of networks under a single administrative control that presents a common routing policy to the internet. Each AS has a number. Public AS numbers are assigned by regional internet registries. The range 64512 to 65534 is reserved for private use, analogous to private IP addresses in [[Public-and-Private-IP-Addresses]]. AS numbers were originally 16 bits; four-octet AS numbers are supported under RFC 6793.

This split matters for security and stability. An IGP can assume a degree of trust among routers in the same organization. BGP cannot make that assumption, so it relies heavily on explicit policy, filtering, and validation.

## Comparison of common routing protocols

| Protocol | Category | Metric or decision basis | Specification | Scope | Transport | Default AD on Cisco IOS |
|---|---|---|---|---|---|---|
| RIP | Distance-vector | Hop count, maximum 15 | RFC 1058 (v1), RFC 2453 (v2) | IGP | UDP port 520 | 120 |
| OSPF | Link-state | Cost derived from interface bandwidth | RFC 2328 (v2), RFC 5340 (v3) | IGP | IP protocol 89 | 110 |
| IS-IS | Link-state | Configurable link cost | ISO/IEC 10589 | IGP | ISO CLNS, not TCP/UDP | 115 |
| EIGRP | Advanced distance-vector | Composite of bandwidth, delay, and other factors | Cisco-developed | IGP | IP protocol 88 | 90 internal, 170 external |
| BGP | Path-vector | AS_PATH, LOCAL_PREF, MED, and policy | RFC 4271 | EGP | TCP port 179 | 20 external, 200 internal |

Values such as administrative distance are vendor-specific conventions, not part of the RFCs. The table uses Cisco IOS defaults because those are the values commonly seen in lab output.

> [!important]+ Ports are not universal
>
> RIP uses UDP port 520 and BGP uses TCP port 179. OSPF does not use a TCP or UDP port; it runs directly over IP using protocol number 89. IS-IS does not use IP at all. This distinction is covered in the LEARNING-PLAN module on protocols and is a frequent exam trap.

## Security considerations

Dynamic routing creates a new attack surface: a router that accepts false routing information can be tricked into sending traffic to the wrong place.

- Authenticate routing neighbors where the protocol supports it. RIPv2 supports plain-text and MD5 authentication, OSPFv2 supports simple and MD5 authentication, and BGP sessions can use MD5 or TCP Authentication Option.
- Use passive interfaces so a router does not send routing Hellos onto user-facing networks where no legitimate neighbor exists.
- Filter prefixes at protocol boundaries. A router should not advertise or accept routes it has no business carrying.
- Limit the number of prefixes accepted from a peer to reduce the damage from a misconfiguration or attack.
- Monitor the routing table and protocol neighbor states for unexpected changes.

The internet-scale consequences of poor routing hygiene, including route leaks and hijacks, are discussed in [[BGP]].

## Related notes

- [[Routing-Fundamentals]] — the purpose of routing and the router's job.
- [[Routing-Tables]] — how learned routes are selected and displayed.
- [[RIP]], [[OSPF]], [[BGP]] — the three protocols studied in detail in this module.
- [[Static-Routing]] — the alternative to protocol-learned routes.
- [[Default-Routes]] — a special route that can be static or learned.

## References

- [RFC 4271: A Border Gateway Protocol 4 (BGP-4)](https://www.rfc-editor.org/rfc/rfc4271)
- [RFC 2453: RIP Version 2](https://www.rfc-editor.org/rfc/rfc2453)
- [RFC 2328: OSPF Version 2](https://www.rfc-editor.org/rfc/rfc2328)
- [RFC 6793: BGP Support for Four-Octet Autonomous System (AS) Number Space](https://www.rfc-editor.org/rfc/rfc6793)
- [Cisco: Understand Administrative Distance](https://www.cisco.com/c/en/us/support/docs/ip/border-gateway-protocol-bgp/15986-admin-distance.html)
