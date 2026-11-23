---
title: Static Routing
aliases:
  - Static Route Lab
  - Three Network Routing Lab
tags:
  - networking
  - packet-tracer
  - lab
  - routing
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Static Routing

> [!info]+ Key idea
>
> A static route is a manually entered instruction that tells a router how to reach a remote network. This lab connects three networks through two routers and adds the two static routes needed to make end-to-end ping work.

Connected routes only cover directly attached networks. Read [[Routing-Fundamentals]], [[Routing-Tables]], and [[Static-Routing]] before this lab. [[Default-Routes]] explains the special route used for destinations that are not listed explicitly.

## Objective

Build a two-router, three-network topology and add static routes so that PC1 in 172.16.1.0/24 can ping PC2 in 172.16.3.0/24 through the intermediate 172.16.2.0/24 network.

## Prerequisites

Theory notes already read:

- [[Routing-Fundamentals]] — how a router chooses a path using its routing table.
- [[Routing-Tables]] — connected, static, and dynamic route entries.
- [[Static-Routing]] — when manual routes are appropriate.
- [[Default-Routes]] — the route of last resort.
- [[Router-Configuration]] — interface configuration and `show ip route`.
- [[Subnetting-Fundamentals]] — the three 172.16 networks used here.

Software needed: Cisco Packet Tracer 8.x with the NetAcad account described in [[Introduction-to-Cisco-Packet-Tracer]].

## Lab Environment

Both routers, both PCs, and all links are simulated locally. The static routes exist only in this packet file and are never applied to a real network.

> [!note]+ Simulator note
>
> Packet Tracer accepts the `ip route` command with either a next-hop address or an outgoing interface. The next-hop form is used here because it is the most common and the easiest to verify. Real routers support additional options such as floating static routes and administrative distance changes that are outside this lab.

For simplicity the point-to-point link uses a /24. In a real network a /30 would normally be used on a two-device link to conserve addresses.

Addressing table:

| Device | Interface | IP address | Subnet mask | Default gateway |
|---|---|---|---|---|
| PC1 | FastEthernet0 | 172.16.1.10 | 255.255.255.0 | 172.16.1.1 |
| R1 | GigabitEthernet0/0 | 172.16.1.1 | 255.255.255.0 | not applicable |
| R1 | GigabitEthernet0/1 | 172.16.2.1 | 255.255.255.0 | not applicable |
| R2 | GigabitEthernet0/0 | 172.16.2.2 | 255.255.255.0 | not applicable |
| R2 | GigabitEthernet0/1 | 172.16.3.1 | 255.255.255.0 | not applicable |
| PC2 | FastEthernet0 | 172.16.3.10 | 255.255.255.0 | 172.16.3.1 |

```mermaid
flowchart LR
    PC1["PC1<br/>172.16.1.10/24<br/>GW 172.16.1.1"] -->|"straight-through"| R1["R1 2911<br/>Gi0/0 172.16.1.1<br/>Gi0/1 172.16.2.1"]
    R1 -->|"crossover<br/>172.16.2.0/24"| R2["R2 2911<br/>Gi0/0 172.16.2.2<br/>Gi0/1 172.16.3.1"]
    R2 -->|"straight-through"| PC2["PC2<br/>172.16.3.10/24<br/>GW 172.16.3.1"]
```

The router-to-router cable is crossover under the classic rule because both ends are routers. If your Packet Tracer build accepts straight-through thanks to auto-MDIX, that is acceptable; check that the link light turns green.

## Step-by-Step Procedure

1. Create a new Packet Tracer file. Place two 2911 routers (R1 and R2) and two PCs (PC1 and PC2).

2. Connect PC1 to R1 GigabitEthernet0/0 with a straight-through cable. Connect R1 GigabitEthernet0/1 to R2 GigabitEthernet0/0 with a crossover cable. Connect R2 GigabitEthernet0/1 to PC2 with a straight-through cable.

3. Configure PC1 with 172.16.1.10 / 255.255.255.0 and gateway 172.16.1.1. Configure PC2 with 172.16.3.10 / 255.255.255.0 and gateway 172.16.3.1.

4. On R1, enter global configuration mode, set the hostname, and configure both interfaces with their addresses and `no shutdown`. Exit to privileged mode.

5. Run `show ip route` on R1. Notice it knows 172.16.1.0/24 and 172.16.2.0/24 but not 172.16.3.0/24.

6. Add the static route on R1 with `ip route 172.16.3.0 255.255.255.0 172.16.2.2`. The next-hop address is R2's interface on the shared 172.16.2.0/24 network.

7. On R2, configure the hostname and both interfaces, then add `ip route 172.16.1.0 255.255.255.0 172.16.2.1`.

8. Run `show ip route` on both routers. Each table should now show two connected routes marked `C` and one static route marked `S`.

9. From PC1, ping `172.16.2.2` and then `172.16.3.10`. The first ping tests the intermediate router; the second tests the full path.

10. From PC1, run `tracert 172.16.3.10` (Packet Tracer's Windows-style traceroute command). The path should show the gateway first, then the destination.

11. Temporarily remove R1's static route with `no ip route 172.16.3.0 255.255.255.0 172.16.2.2` and repeat the ping to observe failure. Re-add the route. Save the file as `PT-Lab09.pkt`.

## Commands and Configuration

On R1:

```bash
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip address 172.16.1.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# interface gigabitEthernet 0/1
R1(config-if)# ip address 172.16.2.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# ip route 172.16.3.0 255.255.255.0 172.16.2.2
R1(config)# exit
R1# show ip route
R1# copy running-config startup-config
```

On R2:

```bash
Router> enable
Router# configure terminal
Router(config)# hostname R2
R2(config)# interface gigabitEthernet 0/0
R2(config-if)# ip address 172.16.2.2 255.255.255.0
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# interface gigabitEthernet 0/1
R2(config-if)# ip address 172.16.3.1 255.255.255.0
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# ip route 172.16.1.0 255.255.255.0 172.16.2.1
R2(config)# exit
R2# show ip route
R2# copy running-config startup-config
```

- `ip route 172.16.3.0 255.255.255.0 172.16.2.2` has three parts: the destination network, its mask, and the next-hop router address. It means "to reach 172.16.3.0/24, send the packet to 172.16.2.2."
- The next hop must be an address on a network that this router is directly connected to. R1 can use 172.16.2.2 because R1 itself has 172.16.2.1 on that link.
- `no ip route ...` removes the route. It is used here only to demonstrate the failure state and is safe in the lab.
- `show ip route` displays the routing table. Expected output on R1 includes `S 172.16.3.0/24 [1/0] via 172.16.2.2`. The `S` means static, and `[1/0]` shows an administrative distance of 1 and a metric of 0.
- `tracert 172.16.3.10` on the PC shows each hop on the path. It uses ICMP Time Exceeded messages as described in [[Traceroute-and-Packet-Forwarding]].

## Expected Observations

- All three links show green lights after boot.
- Before adding static routes, PC1 can ping its own gateway 172.16.1.1 but cannot ping 172.16.3.10. R1's routing table has no entry for the far network.
- After adding both static routes, `show ip route` on each router shows two `C` entries and one `S` entry.
- PC1's ping to 172.16.2.2 succeeds because that network is directly connected to R1.
- PC1's ping to 172.16.3.10 succeeds. The first ping may be delayed while ARP resolves each hop.
- `tracert 172.16.3.10` shows the path through 172.16.1.1 and then 172.16.3.10.
- Removing R1's static route causes the ping to fail with a destination unreachable message from R1. Re-adding it restores connectivity.

## Explanation of Results

A router forwards a packet by looking up the destination IP in its routing table. Connected routes are added automatically when an interface has an address and is up; they cover only the networks physically attached to the router. R1 knows 172.16.1.0/24 and 172.16.2.0/24, but it has no way to learn about 172.16.3.0/24 unless someone tells it. That is what the static route does.

Static routes are preferred when the network is small, stable, and well understood. They are predictable, consume no routing-protocol overhead, and are easy to audit. Their disadvantage is administrative effort: if the topology changes, every affected static route must be updated by hand. Dynamic protocols such as OSPF and RIP, introduced in [[Dynamic-Routing]], automate this in larger networks.

Notice that routing must work in both directions. A common mistake is to add the route from R1 to PC2 but forget the return route on R2. Because ping requires a reply, a single missing route breaks the test. This is why both routers received a static route.

> [!tip]+ Static route to a network, not to a host
>
> The route uses `172.16.3.0 255.255.255.0`, which covers the whole /24. A host route using `/32` would also work for a single PC but would not scale. Routing tables are built around networks and prefixes, which is why [[CIDR-Notation]] matters here.

A default route is a static route with the network and mask `0.0.0.0 0.0.0.0`. It matches any destination not covered by a more specific entry and is typically used toward an internet provider. See [[Default-Routes]] for that pattern.

## Learning Outcomes

- [ ] I can build a multi-router topology with correct cabling and addressing.
- [ ] I can add a static route using a destination network, mask, and next hop.
- [ ] I can verify static routes with `show ip route` and interpret the `S` and `[1/0]` fields.
- [ ] I can explain why routes are needed in both directions.
- [ ] I can use `ping` and `tracert` to verify an end-to-end path.
- [ ] I can describe when static routing is suitable and when dynamic routing is better.

## References

- [Cisco Packet Tracer — Cisco Networking Academy](https://www.netacad.com/cisco-packet-tracer)
- [Cisco IOS IP Routing: Protocol-Independent Command Reference](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_pi/command/iri-cr-book.html)
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
- [Cisco IOS Configuration Fundamentals Command Reference](https://www.cisco.com/c/en/us/td/docs/ios/fundamentals/command/reference/cf_book.html)
