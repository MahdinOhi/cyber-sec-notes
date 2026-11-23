---
title: Routing Table Interpretation — Exercises
aliases:
  - Routing Table Exercises
  - Reading Routing Tables Practice
  - Route Selection Practice
tags:
  - networking
  - exercises
  - routing
  - ipv4
  - practice
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Routing Table Interpretation — Exercises

> [!info]+ Key idea
>
> A routing table is a list of "if the destination looks like this, send it there" rules. Reading one means finding the matching entry, choosing the most specific match, and understanding where the next hop points. Review [[Routing-Tables]], [[Routing-Fundamentals]], [[Default-Routes]], and [[Static-Routing]] before starting.

## Instructions

Work through the questions before opening the Solutions section at the end.

1. Refer to the topology and routing tables below for questions 2 to 6 and 11 to 16. Assume all links and interfaces are up.
2. For every route choice, state the matching prefix, the next hop, and the outgoing interface.
3. When two entries could match, apply longest prefix match: the entry with the most leading 1 bits in its mask wins.
4. Finish Foundation, then Intermediate, then Challenge before checking answers.
5. When reviewing, trace the packet hop by hop. A routing table only tells one router what to do next; it does not describe the whole path.

### Shared topology and R1 routing table

```mermaid
flowchart LR
    PCA[PC A - 192.168.1.10] --- LANA[LAN A - 192.168.1.0/24]
    LANA --- R1[R1]
    R1 ---|10.0.0.0/30| R2[R2]
    R2 ---|10.0.0.4/30| R3[R3]
    R2 --- LANB[LAN B - 192.168.2.0/24]
    LANB --- PCB[PC B - 192.168.2.10]
    R3 --- LANC[LAN C - 192.168.3.0/24]
    LANC --- PCC[PC C - 192.168.3.10]
    R1 --- ISP[ISP and internet]
```

R1 has G0/0 on LAN A with address 192.168.1.1/24, and S0/0/0 on the link to R2 with address 10.0.0.1/30. R2 is 10.0.0.2 on that link. The output below is from `show ip route` on R1.

```text
R1# show ip route
Codes: L - local, C - connected, S - static, R - RIP, O - OSPF, B - BGP
Gateway of last resort is 10.0.0.2 to network 0.0.0.0

C    10.0.0.0/30 is directly connected, Serial0/0/0
L    10.0.0.1/32 is directly connected, Serial0/0/0
C    192.168.1.0/24 is directly connected, GigabitEthernet0/0
L    192.168.1.1/32 is directly connected, GigabitEthernet0/0
S    192.168.2.0/24 [1/0] via 10.0.0.2
O    192.168.3.0/24 [110/65] via 10.0.0.2, 00:12:30, Serial0/0/0
S*   0.0.0.0/0 [1/0] via 10.0.0.2
```

---

## Questions

### Foundation

1. Name the five pieces of information a routing table entry normally contains. Explain what the "next hop" is.

2. Which route does R1 use for a packet destined to 192.168.1.50? Give the entry, the next hop, and the outgoing interface.

3. Which route does R1 use for a packet destined to 192.168.2.10? Give the next hop and explain how R1 knows that next hop is reachable.

4. Which route does R1 use for a packet destined to 192.168.3.20? Explain what the letter O means and what the number 110 represents.

5. What is the gateway of last resort? Which route does R1 use for a packet to 8.8.8.8, and what happens if that route is removed?

6. Why does the table contain entries such as 10.0.0.1/32 and 192.168.1.1/32? What purpose do they serve?

### Intermediate

7. Define administrative distance (AD). List the default AD values for connected, static, eBGP, OSPF, RIP, and iBGP routes.

8. What is a metric, and how is it different from administrative distance? In the OSPF entry `[110/65]`, identify which number is the AD and which is the metric.

9. A router has two entries: 10.0.0.0/8 via Router A and 10.1.0.0/16 via Router B. A packet arrives for 10.1.2.3. Which entry is used? Explain the rule and verify by counting prefix bits.

10. Interpret this Linux routing table and answer the questions below:

    ```text
    $ ip route
    default via 192.168.1.1 dev eth0
    192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.10
    172.16.0.0/16 via 192.168.1.254 dev eth0
    127.0.0.0/8 dev lo scope link
    ```

    - a. Which route is used for 172.16.5.5?
    - b. Which route is used for 8.8.8.8?
    - c. What does `src 192.168.1.10` tell you?
    - d. What does `proto kernel` mean?

11. R1 also learns an OSPF route for 192.168.2.0/24 with AD 110. The static route with AD 1 is already installed. Which one will R1 actually use, and why?

12. The static route to 192.168.2.0/24 is removed from R1. Can R1 still deliver a packet to 192.168.2.10? Explain using the remaining table.

### Challenge

13. R1 receives a packet for 10.0.0.2. Which route matches, and is a next-hop address needed?

14. A packet arrives at R1 for 192.168.99.5. There is no matching specific route and the default route has been removed. What happens to the packet, and what message does R1 send? Name the protocol involved.

15. R2 has these two routes installed for the same destination:

    ```text
    O    192.168.3.0/24 [110/65] via 10.0.0.1, Serial0/0/0
    O    192.168.3.0/24 [110/65] via 10.0.0.6, Serial0/0/1
    ```

    Explain how both can be installed at once and what benefit this gives. What is the term for this?

16. R1 can ping 10.0.0.2 but cannot ping 192.168.2.10. PC B can ping its own gateway 192.168.2.1 but its configured default gateway is 192.168.2.254. Diagnose the problem: trace where R1's ping goes and where PC B's reply goes.

---

---

## Solutions

### Foundation — worked answers

1. A typical entry contains: the destination prefix and mask, the next hop (the IP address of the next router to send the packet to), the outgoing interface, the administrative distance, and the metric. Some tables also show how the route was learned and how long ago. The next hop is the address of the immediately adjacent router on the path; it is not necessarily the final destination. See [[Routing-Tables]].

2. Match 192.168.1.50 against the entry 192.168.1.0/24. It matches, and it is directly connected. No next hop is needed: R1 sends the packet out GigabitEthernet0/0 and delivers it directly on LAN A, resolving PC A's MAC address with ARP. See [[ARP]].

3. Match 192.168.2.10 against 192.168.2.0/24, the static route. The next hop is 10.0.0.2 (R2) and the outgoing interface is Serial0/0/0. R1 knows 10.0.0.2 is reachable because 10.0.0.0/30 is a directly connected network on Serial0/0/0. A next hop is only useful if the router has a route to that next hop. See [[Static-Routing]].

4. Match 192.168.3.20 against 192.168.3.0/24, the OSPF route. The letter O means the route was learned by OSPF (Open Shortest Path First, a link-state dynamic routing protocol). The value 110 is the administrative distance of OSPF. The value 65 after the slash is the OSPF metric, called cost. See [[OSPF]] and [[Dynamic-Routing]].

5. The gateway of last resort is 10.0.0.2, the router R1 sends unknown destinations to. For 8.8.8.8 there is no specific match, so the default route 0.0.0.0/0 (marked S*) is used, with next hop 10.0.0.2. If it is removed, R1 has no path to 8.8.8.8 and will drop the packet, sending an ICMP destination unreachable message back to the source. See [[Default-Routes]].

6. These are local host routes automatically created for the router's own interface addresses. The /32 mask means exactly one address. They let the router treat traffic destined to its own IP as local, which is important for services running on the router itself. They are not routes to other networks. The L code identifies them as local.

### Intermediate — worked answers

7. Administrative distance is a trust rating a router gives to routes learned from different sources. A lower value is preferred when the same destination is learned from more than one source. Defaults: connected 0, static 1, eBGP 20, EIGRP 90, OSPF 110, IS-IS 115, RIP 120, iBGP 200. Verification: connected routes are trusted most because the interface is physically attached, and externally learned BGP is trusted more than an interior protocol such as OSPF. See [[Routing-Fundamentals]] and [[Dynamic-Routing]].

8. A metric is a cost calculated by a routing protocol to compare routes learned by the same protocol. Administrative distance compares routes from different sources; metric compares routes within one source. In `[110/65]`, 110 is the AD (OSPF default) and 65 is the OSPF cost. For OSPF, cost is derived from interface bandwidth. A smaller cost is better. The metric shown in a static route `[1/0]` is 0 because a static route has no calculated cost.

9. Method: count the leading 1 bits of each mask. /8 has 8, /16 has 16, so /16 is the longer (more specific) prefix. The address 10.1.2.3 matches both (its first octet is 10 and its first two octets are 10.1), so R1 uses 10.1.0.0/16 via Router B. This is longest prefix match, and it applies regardless of AD or metric. See [[Routing-Tables]].

10. Interpretation:
    - a. 172.16.5.5 matches 172.16.0.0/16, so it goes via 192.168.1.254 on eth0.
    - b. 8.8.8.8 matches only the default route, so it goes via 192.168.1.1 on eth0.
    - c. `src 192.168.1.10` is the source address the kernel uses by default for packets sent out on that connected route.
    - d. `proto kernel` means the kernel itself installed the route automatically when the interface was configured, rather than a routing protocol or an administrator. `scope link` means the destination is valid only on that local link. Routes installed via 192.168.1.254 are reachable because the kernel route covers 192.168.1.0/24.

11. R1 uses the static route. Both routes describe the same prefix /24, so the tie is broken by administrative distance before metric: static AD 1 beats OSPF AD 110. The OSPF route stays in the routing table's database but is not installed as the best path. If the static route is removed, the OSPF route becomes active automatically. See [[Static-Routing]] and [[OSPF]].

12. Yes. The default route 0.0.0.0/0 via 10.0.0.2 still matches every destination, including 192.168.2.10. R1 sends the packet to R2, and R2 is directly connected to 192.168.2.0/24, so R2 delivers it. The difference is efficiency and control: without the specific route, R1 cannot judge whether R2 is the best path, and it will send all traffic for that network through the default route. Verification: 10.0.0.2 is still reachable via the connected 10.0.0.0/30.

### Challenge — worked answers

13. 10.0.0.2 falls inside 10.0.0.0/30 (network .0, hosts .1 and .2, broadcast .3), so the connected route on Serial0/0/0 matches. No next-hop address is needed because the destination is on a directly connected network. R1 resolves 10.0.0.2 directly on the point-to-point link. The /32 local entry 10.0.0.1/32 does not match, because the destination is .2, not .1.

14. The packet is dropped. R1 looks up the destination, finds no match, and cannot forward it. It generates an ICMP destination unreachable message (ICMP type 3) back to the source and discards the original packet. This is why a missing default route on an internet-facing router breaks connectivity for every destination not explicitly listed. See [[ICMP]] and [[Default-Routes]].

15. Both routes have the same prefix and the same AD and the same metric, so neither is better than the other. The router installs both and can share traffic across the two links. This is equal-cost multipath routing, usually shortened to ECMP. The benefit is higher throughput and redundancy: if one link fails, the remaining route is still installed. Modern routers often use Cisco Express Forwarding or an equivalent to distribute packets across the available paths. See [[OSPF]] and [[Dynamic-Routing]].

16. Method: trace both directions separately.
    - R1 to PC B: R1 has a route to 192.168.2.0/24 via 10.0.0.2, so the ping reaches R2 and then PC B. This direction works.
    - PC B back to R1: PC B sends traffic for 192.168.1.10 to its configured default gateway 192.168.2.254, but no such router exists (the real gateway is 192.168.2.1). The reply is sent to an address that either does not respond or is not a router, so it never returns to R1. R1 therefore sees request timeouts even though its own forwarding is correct.
    - Likely root cause: an incorrect default gateway on PC B. Fix it to 192.168.2.1 and verify with `ipconfig` on Windows or `ip route` on Linux, then repeat the ping. This is a classic asymmetric routing problem, where the forward and return paths differ. See [[Default-Gateway]] and [[Network-Troubleshooting-Scenarios]].

---

## References

Internal theory notes in this vault:

- [[Routing-Tables]] — how to read route entries and select the best path.
- [[Routing-Fundamentals]] — next hops, metrics, and administrative distance.
- [[Default-Routes]] — 0.0.0.0/0 and the gateway of last resort.
- [[Static-Routing]], [[Dynamic-Routing]], [[OSPF]], [[RIP]], [[BGP]] — route sources and their distances.
- [[ARP]], [[ICMP]], [[Default-Gateway]], [[Network-Troubleshooting-Scenarios]] — concepts used in the worked answers.

Primary sources:

- [Cisco: What Is Administrative Distance?](https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/13788-3.html)
- [Cisco: Routing Table Basics](https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/13788-1.html)
- [RFC 2328: OSPF Version 2](https://www.rfc-editor.org/rfc/rfc2328)
- [Linux `ip route` manual page](https://man7.org/linux/man-pages/man8/ip-route.8.html)
