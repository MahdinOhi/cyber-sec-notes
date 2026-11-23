---
title: Routing Tables
aliases:
  - Routing Table
  - Route Selection
  - Longest Prefix Match
tags:
  - networking
  - routing
  - troubleshooting
  - layer-3
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Routing Tables

> [!info]+ Key idea
>
> A routing table is a router's list of reachable destinations and the next hop to use for each. A router picks the route with the longest matching prefix when forwarding a packet, and administrative distance decides which source's route is installed when several protocols advertise the same prefix.

## What a routing table is

A routing table, often called the Routing Information Base (RIB), is the data structure a router uses to decide where to send packets. Each row describes one destination prefix and how to reach it.

It helps to separate two stages that are often confused:

- Route installation is a control-plane process. The router collects candidate routes from connected interfaces, static configuration, and routing protocols, then chooses which ones to put in the RIB.
- Packet forwarding is a data-plane process. When a packet arrives, the router searches the table for the most specific matching entry and sends the packet out the indicated path. On high-performance routers the installed routes are copied into a Forwarding Information Base (FIB) optimized for lookup.

Administrative distance and protocol metrics affect the first stage. Longest prefix match affects the second. Administrative distance does not override longest prefix match.

## Anatomy of a routing table entry

A typical entry contains these fields:

| Field | Meaning |
|---|---|
| Destination prefix | The network address and prefix length, for example `192.168.1.0/24`. This defines the group of destination addresses the route covers. |
| Next hop | The IP address of the neighboring router to send the packet to. For a directly connected network there is no next hop; the destination is on the link. |
| Outgoing interface | The local interface (for example `GigabitEthernet0/1` or `eth0`) through which the packet leaves the router. |
| Administrative distance | A local trust ranking of the route source. Lower is more trusted. |
| Metric | A cost assigned by the routing protocol. Lower is usually better, but the meaning depends on the protocol. |
| Age or timer | How long ago the route was learned or since the last update. |
| Route code/protocol | A short label showing how the route was learned, such as `C` for connected or `O` for OSPF. |

Cisco IOS displays administrative distance and metric together in brackets, in the form `[AD/metric]`. The entry `O 192.168.2.0/24 [110/2] via 10.0.12.2, 00:03:21, GigabitEthernet0/1` means: learned by OSPF, administrative distance 110, OSPF metric 2, next hop 10.0.12.2, learned 3 minutes 21 seconds ago, exiting GigabitEthernet0/1.

## Cisco IOS output explained

Here is representative output from a lab router with a connected LAN, a connected point-to-point link, a static default route, and routes learned from OSPF and RIP:

```text
R1# show ip route
Codes: L - local, C - connected, S - static, R - RIP, O - OSPF, B - BGP

Gateway of last resort is 10.0.12.2 to network 0.0.0.0

      10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C        10.0.12.0/30 is directly connected, GigabitEthernet0/1
L        10.0.12.1/32 is directly connected, GigabitEthernet0/1
S*       0.0.0.0/0 [1/0] via 10.0.12.2
O        192.168.2.0/24 [110/2] via 10.0.12.2, 00:03:21, GigabitEthernet0/1
R        192.168.4.0/24 [120/1] via 10.0.12.2, 00:00:07, GigabitEthernet0/1
      192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.168.1.0/24 is directly connected, GigabitEthernet0/0
L        192.168.1.1/32 is directly connected, GigabitEthernet0/0
```

Line by line:

- The `Codes` legend defines the one-letter route sources. The real command prints many more codes; this is an abbreviated version.
- `Gateway of last resort` identifies the default route currently in use.
- `10.0.0.0/8 is variably subnetted...` is a heading, not a route. It means the router has more specific entries inside that range with different mask lengths.
- `C 10.0.12.0/30 is directly connected, GigabitEthernet0/1` is the link to the neighbor. `C` means the router has an interface in this network.
- `L 10.0.12.1/32` is the local route for the router's own interface address. Cisco creates these automatically. A `/32` matches exactly one host.
- `S* 0.0.0.0/0 [1/0] via 10.0.12.2` is a static default route. The asterisk marks it as a candidate default. AD 1 and metric 0 are the static defaults. It matches any destination not covered by a more specific route.
- `O 192.168.2.0/24 [110/2] via 10.0.12.2, 00:03:21, GigabitEthernet0/1` is an OSPF route. AD is 110, OSPF metric is 2, and the age field shows when it was learned.
- `R 192.168.4.0/24 [120/1] via 10.0.12.2, 00:00:07, ...` is a RIP route. AD 120, metric 1 hop, last refreshed 7 seconds ago, consistent with RIP's roughly 30-second update cycle.
- The final `C` and `L` lines describe the LAN interface and its own address.

Useful Cisco variants:

```text
R1# show ip route static
R1# show ip route 192.168.2.0
R1# show ip route 192.168.2.10
R1# show ip protocols
```

`show ip route static` filters to one source. `show ip route <network>` shows the entry for that prefix; passing a host address such as `192.168.2.10` shows the route that would be used to reach that host, which is a convenient way to verify longest prefix match. `show ip protocols` reports active routing processes, timers, and neighbors.

## Linux output explained

Linux uses the `iproute2` toolset. The modern command is `ip route` (or `ip -4 route` to restrict output to IPv4):

```bash
$ ip -4 route show
default via 192.168.1.1 dev eth0 proto dhcp src 192.168.1.50 metric 100
10.0.12.0/30 dev eth1 proto kernel scope link src 10.0.12.1
172.16.0.0/16 via 10.0.12.2 dev eth1 proto static metric 50
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.50 metric 100
```

Field meanings:

- The first column is the destination prefix. `default` is shorthand for `0.0.0.0/0`.
- `via` is the next-hop router. It is absent for directly connected routes.
- `dev` names the outgoing interface.
- `proto` shows how the kernel learned the route: `kernel` for addresses assigned to interfaces, `dhcp` from DHCP, `static` from administrator configuration, or a routing daemon name.
- `scope link` means the destination is reachable on the local link. `scope global` means it is reachable beyond the link.
- `src` is the preferred source address the kernel uses when sending traffic along that route.
- `metric` is a local preference value used when several routes match; lower is preferred.
- `proto kernel` routes are created automatically when an IP address is assigned to an interface; they correspond roughly to Cisco's connected and local routes.

To ask the kernel which route it would use for a specific destination:

```bash
$ ip route get 8.8.8.8
8.8.8.8 via 192.168.1.1 dev eth0 src 192.168.1.50 uid 1000
    cache
```

This says a packet to `8.8.8.8` leaves via `eth0`, uses next hop `192.168.1.1`, and gets source address `192.168.1.50`. IPv6 equivalents are `ip -6 route show` and `ip -6 route get <address>`; the default route is written `default via <gateway>` or `::/0`.

## Route sources and administrative distance

Administrative distance (AD) is a number from 0 to 255 that expresses how trustworthy a route source is, from the local router's point of view. Lower is better. AD is local to the router and is never sent in routing updates.

These are the Cisco IOS defaults:

| Route source | Default AD |
|---|---|
| Connected interface | 0 |
| Static route | 1 |
| EIGRP summary route | 5 |
| External BGP | 20 |
| Internal EIGRP | 90 |
| IGRP (legacy) | 100 |
| OSPF | 110 |
| IS-IS | 115 |
| RIP | 120 |
| EGP (obsolete) | 140 |
| On-Demand Routing (ODR) | 160 |
| External EIGRP | 170 |
| Internal BGP | 200 |
| Unknown or untrusted | 255 |

A value of 255 means the route is not considered reliable and is not installed.

> [!important]+ AD is not a metric
>
> A metric compares paths inside one protocol. AD compares different sources when they advertise the same prefix. If a router is running both OSPF and RIP and both offer `192.168.2.0/24`, the OSPF route wins because 110 is lower than 120, regardless of the metrics. Changing AD inconsistently across routers can produce asymmetric routing, loops, or black holes, so treat it as a design decision.

A floating static route deliberately uses a high AD so it is ignored while a better route exists. For example, `ip route 192.168.2.0 255.255.255.0 10.0.12.9 200` creates a backup that appears only if the OSPF and RIP routes are withdrawn. See [[Static-Routing]].

## How a route is installed

The router processes candidates in stages:

1. Each routing protocol runs its own algorithm and selects its best path for a prefix. For example, OSPF uses Dijkstra's shortest-path tree, and RIP uses the lowest hop count.
2. If several protocols offer the same prefix and mask length, the router compares administrative distance and installs the route from the most trusted source.
3. The next hop must be resolvable. If the next hop is not on a directly connected network, the router performs a recursive lookup to find the interface that reaches it. A route whose next hop cannot be resolved is not installed.
4. Installed routes are copied to the FIB, where the forwarding lookup uses longest prefix match.

```mermaid
flowchart TD
    A["Candidate routes from connected, static, and protocols"] --> B{"Same prefix from multiple sources?"}
    B -->|Yes| C["Compare administrative distance — lowest wins"]
    B -->|No| D["Accept protocol's best path"]
    C --> E{"Next hop resolvable?"}
    D --> E
    E -->|No| F["Do not install route"]
    E -->|Yes| G["Install in routing table / FIB"]
    G --> H["Packet arrives — search all matching prefixes"]
    H --> I["Choose longest prefix match"]
    I --> J["Rewrite frame and forward"]
```

## Longest prefix match

When a packet arrives, the router compares the destination IP address against every installed prefix. Several entries may match. The rule is simple: the entry with the longest prefix length, meaning the most leading one bits in the mask and therefore the most specific network, wins.

A prefix length of `/0` matches no leading bits, so it matches every address. A `/32` matches all 32 bits, so it matches exactly one address. Longer prefix means narrower, more precise match.

### Worked example 1

Suppose a routing table contains:

| Prefix | Next hop |
|---|---|
| `0.0.0.0/0` | R1 |
| `172.16.0.0/16` | R2 |
| `172.16.10.0/24` | R3 |

Now consider three packets:

- Destination `172.16.10.5`: all three prefixes match. `/24` is the longest, so the packet goes to R3.
- Destination `172.16.20.5`: `172.16.10.0/24` does not match, but `172.16.0.0/16` and the default route do. `/16` wins, so the packet goes to R2.
- Destination `8.8.8.8`: only `0.0.0.0/0` matches, so the packet goes to R1, the last-resort gateway.

### Worked example 2 — overlapping prefixes

Table:

| Prefix | Next hop |
|---|---|
| `192.168.1.0/24` | 10.0.0.1 |
| `192.168.1.128/25` | 10.0.0.2 |

A destination of `192.168.1.200` belongs to both the `/24` (addresses `192.168.1.0` through `192.168.1.255`) and the `/25` (`192.168.1.128` through `192.168.1.255`). The `/25` is more specific, so traffic is sent to `10.0.0.2`. A destination of `192.168.1.10` is only inside the `/24`, so it goes to `10.0.0.1`.

This is how route summarization and exception routes coexist: a broad summary can cover most of an address range while a narrower route overrides part of it.

> [!warning]+ AD does not beat a longer prefix
>
> If a static route for `192.168.1.0/24` (AD 1) and an OSPF route for `192.168.1.128/25` (AD 110) are both installed, a packet to `192.168.1.200` follows the OSPF `/25` route. The AD decides which routes are installed; the prefix length decides which installed route forwards the packet.

## Troubleshooting a routing table

Work from the table outward.

| Symptom | Likely cause | Useful checks |
|---|---|---|
| No route to the destination at all | Missing static route, protocol not enabled, or route filtered | `show ip route <prefix>`, `show ip protocols`, `ip route get <address>` on Linux |
| Route exists but points to the wrong next hop | Wrong static entry, metric policy, or unexpected AD | `show ip route <prefix>`, compare AD values in the table |
| Route exists but is not installed | Next hop cannot be resolved | Check for a route to the next-hop address and interface state |
| Traffic goes out the wrong interface for part of a subnet | Overlapping prefixes; longest prefix match is choosing a more specific route | Look for narrower prefixes that also match the destination |
| Intermittent or one-way connectivity | Asymmetric paths, a missing return route, or divergence during convergence | Check tables on both routers; verify routing in both directions |
| All unknown traffic follows one path | Default route present and working as designed | Check `Gateway of last resort` or the `default` entry |

A practical sequence on Cisco IOS is `show ip interface brief` (are interfaces up?), `show ip route` (is the route present?), `show ip route <destination>` (which route would be used?), `ping` (is there connectivity?), then `traceroute` (where does it stop?). The host equivalents are `ip addr`, `ip route`, `ip route get`, `ping`, and `traceroute` or `tracert`.

Remember that routing is only one of three things that must work. The host's default gateway must be correct, the router must have a route, and ARP ([[ARP-and-MAC-Resolution]]) must resolve the next hop's MAC address on Ethernet.

## Related notes

- [[Routing-Fundamentals]] — where routing tables fit in the router's job.
- [[Static-Routing]] and [[Dynamic-Routing]] — ways routes are learned.
- [[Default-Routes]] — the `0.0.0.0/0` entry.
- [[RIP]], [[OSPF]], [[BGP]] — the protocols whose routes appear in the table.
- [[CIDR-Notation]] — how prefix lengths are written and calculated.
- [[Traceroute-and-Packet-Forwarding]] — what happens after the lookup.

## References

- [Cisco: Understand Administrative Distance](https://www.cisco.com/c/en/us/support/docs/ip/border-gateway-protocol-bgp/15986-admin-distance.html)
- [Linux manual page: ip-route(8)](https://man7.org/linux/man-pages/man8/ip-route.8.html)
- [RFC 1812: Requirements for IP Version 4 Routers](https://www.rfc-editor.org/rfc/rfc1812)
- [Cisco: IP Routing Troubleshooting TechNotes index](https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/7039-1.html)
