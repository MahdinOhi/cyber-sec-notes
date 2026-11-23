---
title: RIP
aliases:
  - Routing Information Protocol
  - RIPv2
tags:
  - networking
  - routing
  - distance-vector
  - legacy
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# RIP

> [!info]+ Key idea
>
> RIP is a distance-vector routing protocol that counts hops, using 15 as the maximum usable path length. It is simple to configure but converges slowly and cannot scale, so it is now mostly a teaching and legacy protocol.

## Overview and history

RIP stands for Routing Information Protocol. It was one of the first widely used interior routing protocols. Version 1 is specified in RFC 1058 from 1988; version 2 is specified in RFC 2453 from 1998 and adds classless addressing, multicast updates, and authentication.

RIP belongs to the distance-vector family described in [[Dynamic-Routing]]. Each router periodically tells its directly connected neighbors which networks it can reach and how many hops away they are. The neighbors add one hop and pass the information on. A router does not have a map of the network; it only knows a direction (the next hop) and a distance (the hop count) for each destination.

RIP uses UDP port 520. RIPv1 sends updates as broadcasts to `255.255.255.255`; RIPv2 sends them as multicasts to `224.0.0.9`. This means a host on the segment that is not running RIP can ignore RIPv2 traffic without processing it.

> [!note]+ RIP is historical
>
> RIPv1 predates classless inter-domain routing (CIDR, [[CIDR-Notation]]) and assumes the old address classes. When you see class A, B, and C behavior in RIP documentation, it is a historical artifact, not modern addressing practice.

## How RIP works

### The hop-count metric

RIP measures distance in hops, where one hop is one router. A directly connected network is 0 hops from the router. A network reachable through one neighboring router is 1 hop, and so on. The maximum valid metric is 15; a metric of 16 means unreachable.

This simplicity is also the main limitation. RIP treats a slow 64 kbps link and a fast 10 Gbps link as equal if both are one hop. It also cannot serve networks with more than 15 routers in series, which rules it out for large topologies.

### Periodic updates

Every RIP router sends its routing table to its neighbors roughly every 30 seconds. The RFC calls for 30 seconds with a small random variation so that routers do not synchronize their updates. Each update is a list of destination prefixes and metrics.

When a router receives an advertisement for a destination, it adds one to the metric (the cost of reaching the advertising neighbor) and compares the result with its existing route. If the new path is better, it installs it. Routes learned from RIP expire if no refresh arrives within the invalid timer.

### RIPv1 versus RIPv2

| Feature | RIPv1 | RIPv2 |
|---|---|---|
| Specification | RFC 1058 | RFC 2453 |
| Addressing | Classful; subnet masks are not sent | Classless; masks are included, so VLSM and CIDR work |
| Update destination | Broadcast `255.255.255.255` | Multicast `224.0.0.9` |
| Authentication | None | Plain-text password and MD5 (MD5 defined in RFC 2082) |
| Next-hop field | No | Yes, allows a better next hop to be specified |
| Route tags | No | Yes, useful for redistribution policy |
| Current status | Obsolete | Legacy but still encountered |

The classful behavior of RIPv1 is important. Without a mask in the update, a receiving router applies the default class mask based on the first octet. A subnet such as `172.16.10.0/24` would be interpreted as the class B network `172.16.0.0/16`, which breaks subnetted designs. RIPv2 fixes this by carrying the mask.

## Loop prevention mechanisms

Distance-vector protocols are prone to routing loops because information travels one hop at a time and routers can briefly disagree. RIP includes several mechanisms to reduce the problem.

- Split horizon. A router does not advertise a route back out the same interface on which it learned that route. If R1 learns about network N from R2, R1 does not tell R2 that it can reach N. This prevents the simplest two-router loop.
- Poison reverse. A variation of split horizon in which the router does advertise the route back, but with metric 16 (unreachable). This explicitly tells the neighbor not to use this router as a path, which is faster and clearer than silence.
- Hold-down timers. After a route is reported unreachable, the router ignores new advertisements for that destination for a hold-down period. This prevents a stale, longer path from being accepted before the bad news has propagated everywhere.
- Triggered updates. When a metric changes, the router sends an update immediately instead of waiting for the next 30-second timer.
- Maximum hop count. The 15-hop limit bounds the damage of count-to-infinity, because loops eventually settle at metric 16.

### The count-to-infinity problem

Suppose R1 has a direct link to network N. R2 learns N from R1 at metric 1, and R3 learns N from R2 at metric 2. If R1's link to N fails, R1 withdraws the route. But R2 may have just told R3 about it, and R3 may tell R2 that it can reach N in 2 hops. R2, having lost its own path, believes R3 and installs a route with metric 3. R3 then hears metric 3 and updates to 4, and the routers slowly increase the metric toward 16. During this process traffic loops between them until TTL expires.

Split horizon and poison reverse prevent the two-router version of this loop, and hold-down timers limit larger ones, but they do not eliminate slow convergence. This is a fundamental weakness of distance-vector routing.

```mermaid
flowchart LR
    N["Network N"] --- R1["R1"]
    R1 ---|"learn N: metric 1"| R2["R2"]
    R2 ---|"learn N: metric 2"| R3["R3"]
    R2 -. "split horizon: suppress the advertisement back to R1" .-> R1
    R2 -. "or poison reverse: advertise N back to R1 with metric 16" .-> R1
```

## RIP timers

These are typical Cisco IOS defaults:

| Timer | Default | Purpose |
|---|---|---|
| Update | 30 seconds | Interval between regular routing updates |
| Invalid | 180 seconds | Time without an update after which the route is marked unreachable |
| Hold-down | 180 seconds | Period during which better-but-untrusted information about a failed route is ignored |
| Flush | 240 seconds | Time after which the route is removed from the routing table |

The relationship matters: a route first becomes invalid at 180 seconds, stays in hold-down, and is finally flushed at 240 seconds unless refreshed. All timers can be tuned with the `timers basic` router configuration command, but changing them carelessly can cause instability.

## Configuration in a lab

The following is for an isolated Cisco IOS lab, such as Packet Tracer. Only the RIP-related commands are shown; interfaces must already have addresses, as in [[Static-Routing]].

```text
R1# configure terminal
R1(config)# router rip
R1(config-router)# version 2
R1(config-router)# network 192.168.1.0
R1(config-router)# network 10.0.0.0
R1(config-router)# passive-interface GigabitEthernet0/0
R1(config-router)# no auto-summary
R1(config-router)# end
R1# copy running-config startup-config
```

Command by command:

- `router rip` enters routing process configuration mode and starts the RIP process.
- `version 2` selects RIPv2, which is essential for subnetted networks and authentication. Without it, the router sends and receives RIPv1.
- `network <network>` enables RIP on interfaces whose addresses fall inside that network and advertises those connected networks to neighbors. Cisco's RIP `network` command is classful: `network 10.0.0.0` covers every interface in the 10.0.0.0/8 range regardless of the subnet mask you actually use.
- `passive-interface GigabitEthernet0/0` stops RIP updates on a user-facing interface while still advertising that network to other neighbors. Use it wherever no legitimate RIP neighbor exists.
- `no auto-summary` disables automatic summarization at classful boundaries. Older IOS releases enabled it by default, which could break discontiguous subnets. On images where it is already off, the command is harmless; check with `show running-config | section router rip`.

RIPv2 authentication is configured on the interface:

```text
R1(config)# key chain RIP-KEYS
R1(config-keychain)# key 1
R1(config-keychain-key)# key-string lab-secret
R1(config-keychain-key)# exit
R1(config-keychain)# exit
R1(config)# interface GigabitEthernet0/1
R1(config-if)# ip rip authentication mode md5
R1(config-if)# ip rip authentication key-chain RIP-KEYS
```

Both ends of the link must use the same key and mode. Use a lab-only secret; this is not encryption of the routing data, only a check that the neighbor knows the key.

## Verification and expected output

```text
R1# show ip protocols
R1# show ip route rip
R1# show ip route 192.168.3.0
R1# debug ip rip
```

- `show ip protocols` reports the routing process, the version, the networks included, timers, passive interfaces, and the IP addresses of neighbors from which updates have been received.
- `show ip route rip` filters the routing table to RIP-learned entries. Expected lines begin with `R` and show brackets like `[120/2]`, meaning AD 120 and metric 2 hops.
- `show ip route <prefix>` confirms which route would be used for a destination.
- `debug ip rip` prints updates as they are sent and received. It is a lab-only troubleshooting tool; on a busy production router it can consume significant CPU. Turn it off with `undebug all` or `no debug ip rip`.

A typical RIP route line looks like:

```text
R     192.168.3.0/24 [120/2] via 10.0.12.2, 00:00:11, GigabitEthernet0/1
```

The age field of 11 seconds is consistent with the 30-second update timer. If the route disappears and reappears regularly, suspect a timer or authentication mismatch.

## Convergence problems and why RIP is legacy

RIP's weaknesses compound:

- Slow convergence caused by periodic updates and hold-down timers. A topology change can take minutes to propagate through several routers.
- Small diameter. The 15-hop limit makes RIP unusable beyond small networks.
- Poor metric. Hop count ignores bandwidth, delay, and congestion.
- Loop risk. Count-to-infinity and transient loops are inherent to the algorithm, even with split horizon and poison reverse.
- Weak security. RIPv1 has no authentication; RIPv2 authentication is better than nothing but unencrypted simple passwords and shared MD5 keys have known operational limitations.
- Classful heritage. RIPv1 cannot represent modern subnetted addressing correctly.

Modern internal networks use [[OSPF]] or IS-IS, while external routing uses [[BGP]]. RIP survives in old equipment, in teaching labs, and in very small networks where its simplicity outweighs its limitations. Studying it is still valuable because it demonstrates the distance-vector idea and the loop problems that later protocols were designed to solve.

## Security considerations

An attacker who can send a UDP packet to port 520 on a RIP router may be able to inject false routes if no authentication is configured. A forged update can redirect traffic through the attacker's system or create a black hole. Defenses include using RIPv2 with MD5 authentication on every RIP link, making user-facing interfaces passive, filtering updates with distribute lists, and monitoring for unexpected routes with codes `R` in the routing table. Never run RIP on a network segment where untrusted devices can send packets.

## Related notes

- [[Dynamic-Routing]] — protocol families, metrics, and convergence.
- [[Routing-Tables]] — route codes, administrative distance, and the `[120/2]` notation.
- [[OSPF]] and [[BGP]] — the protocols that replaced RIP.
- [[Static-Routing]] — interface configuration used in the lab example.
- [[CIDR-Notation]] — why classful addressing is obsolete.

## References

- [RFC 1058: Routing Information Protocol](https://www.rfc-editor.org/rfc/rfc1058)
- [RFC 2453: RIP Version 2](https://www.rfc-editor.org/rfc/rfc2453)
- [RFC 2082: RIP-2 MD5 Authentication](https://www.rfc-editor.org/rfc/rfc2082)
- [IANA: Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
