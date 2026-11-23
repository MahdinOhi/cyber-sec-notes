---
title: BGP
aliases:
  - Border Gateway Protocol
  - BGP-4
  - Path Vector Routing
tags:
  - networking
  - routing
  - bgp
  - internet
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# BGP

> [!info]+ Key idea
>
> BGP is the path-vector protocol that routes traffic between autonomous systems on the internet. It runs over TCP port 179 and chooses paths using policy and attributes such as AS_PATH, not just a simple metric.

## Overview and standards

BGP stands for Border Gateway Protocol. The current version, BGP-4, is specified in RFC 4271. It is the Exterior Gateway Protocol (EGP) of the modern internet: it connects the networks of different organizations, while protocols such as [[OSPF]] connect routers inside one organization.

BGP is a path-vector protocol. Each route advertisement carries the list of autonomous systems it has passed through. A router receiving an advertisement can see the whole path, reject it if its own AS already appears (a loop), and apply policy based on who originated the route and which providers carried it.

> [!important]+ BGP uses TCP port 179
>
> BGP establishes a reliable session using TCP port 179. One router acts as the client and connects to the other on port 179; both then exchange BGP messages over that session. This is different from [[OSPF]], which uses IP protocol 89, and [[RIP]], which uses UDP port 520. TCP gives BGP reliable delivery and flow control, which matters for a protocol carrying hundreds of thousands of routes.

## Autonomous systems

An autonomous system (AS) is a set of IP networks and routers under one administrative control that presents a single, clear routing policy to the internet. Examples include internet service providers, large enterprises, universities, and content networks.

Each AS has an Autonomous System Number (ASN). Original AS numbers are 16 bits, ranging from 1 to 65535. The range 64512 to 65534 is reserved for private use, similar to private IP addresses defined in RFC 1918. Four-octet AS numbers, which greatly expand the space, are supported under RFC 6793.

BGP's job is to find paths between ASes. Within an AS, an IGP such as OSPF handles reachability to the router that will exit toward the destination.

```mermaid
flowchart LR
    AS1["AS 65001 — Customer"]
    AS2["AS 65002 — Provider A"]
    AS3["AS 65003 — Provider B"]
    AS4["AS 65004 — Content network"]
    AS1 ---|"eBGP"| AS2
    AS1 ---|"eBGP"| AS3
    AS2 ---|"eBGP"| AS4
    AS3 ---|"eBGP"| AS4
```

## eBGP and iBGP

BGP has two modes distinguished by the relationship between the peers.

- External BGP (eBGP) runs between routers in different autonomous systems. This is how organizations exchange routes with providers and peers.
- Internal BGP (iBGP) runs between routers inside the same autonomous system. Its purpose is not to discover internal paths — that is the IGP's job — but to distribute BGP-learned routes throughout the AS so every exit router knows what the others know.

A key iBGP rule is split horizon: a route learned from one iBGP peer is not advertised to another iBGP peer. This prevents loops inside an AS, but it means iBGP speakers must form a full mesh (every router peers with every other router), which does not scale. Large networks use route reflectors (RFC 4456) or confederations to relax the full-mesh requirement.

Another common iBGP issue is the next hop. When an eBGP router advertises a route to an iBGP peer, it normally leaves the NEXT_HOP attribute unchanged, often pointing to an address in a neighboring AS that internal routers cannot reach directly. The `next-hop-self` configuration tells the router to set the next hop to itself, making the route usable inside the AS.

## BGP session lifecycle

BGP peers move through several states: Idle, Connect, Active, OpenSent, OpenConfirm, and Established. Only in Established do they exchange route updates. A session that remains in Active usually cannot reach the peer's TCP port; one stuck in OpenConfirm may have a parameter mismatch such as the AS number, router ID, or authentication.

## BGP attributes

Attributes are the values attached to a BGP route. They are carried in UPDATE messages and drive path selection and policy.

| Attribute | Category | Purpose |
|---|---|---|
| AS_PATH | Well-known mandatory | The list of AS numbers the route has traversed. Shorter paths are generally preferred, and a router rejects a path containing its own AS. |
| NEXT_HOP | Well-known mandatory | The IP address of the next router to use. It must be reachable through the IGP or a connected route. |
| Origin | Well-known mandatory | How the route entered BGP: IGP, EGP, or incomplete. Lower origin types are preferred. |
| LOCAL_PREF | Well-known discretionary | Used inside an AS to rank paths. Higher is preferred. It does not leave the AS. |
| MED | Optional non-transitive | Multi Exit Discriminator, used to influence how a neighboring AS enters this AS. Lower is preferred. |
| Communities | Optional transitive | Labels attached to routes (RFC 1997) that other routers can use for policy, such as "do not advertise to peers." |
| Weight | Cisco-specific | A local value on a Cisco router, not sent to any peer. Higher is preferred and it takes precedence over LOCAL_PREF. |

Well-known attributes must be understood by every BGP implementation; optional transitive attributes are passed along even by routers that do not understand them.

## How routes are advertised

BGP does not flood everything to everyone. Its advertisement rules are policy-driven:

- A router advertises its best path for a prefix, not every path it knows.
- Routes learned from an eBGP peer are advertised to other eBGP and iBGP peers, subject to policy.
- Routes learned from an iBGP peer are not re-advertised to other iBGP peers (the split-horizon rule above).
- A router can advertise a network it originates with the `network` command, provided there is an exact matching route in the local routing table.
- Filters, route maps, prefix lists, and AS_PATH filters decide which routes are accepted from or sent to each neighbor.

This policy control is why BGP is more than a routing protocol: it is the mechanism by which business relationships and traffic engineering are expressed on the internet.

## Best-path selection overview

When a router has several paths to the same prefix, it applies a decision process. The following order is typical of Cisco IOS; other vendors differ in details, especially at the top where local features are involved.

1. Prefer the path with the highest Weight (Cisco-specific, local only).
2. Prefer the highest LOCAL_PREF.
3. Prefer a route originated locally on this router.
4. Prefer the shortest AS_PATH.
5. Prefer the lowest Origin type (IGP before EGP before incomplete).
6. Prefer the lowest MED, normally compared only between paths from the same neighboring AS.
7. Prefer eBGP paths over iBGP paths.
8. Prefer the path with the lowest IGP cost to the NEXT_HOP.
9. Use tie-breakers such as the oldest path, lowest router ID, and lowest neighbor address.

A path whose NEXT_HOP is unreachable is ignored entirely. The winning route is installed in the routing table with administrative distance 20 if it came from eBGP or 200 if it came from iBGP, which is why a connected or static route to the same prefix would normally win over BGP.

## Convergence

BGP convergence is usually slower than IGP convergence. Several reasons explain this:

- The table is enormous; a full internet routing table has hundreds of thousands of prefixes.
- BGP exchanges incremental updates but applies policy to each path.
- When a path is withdrawn, BGP may explore several alternative paths before settling, a process called path exploration.
- Timer settings such as the minimum route advertisement interval limit how quickly changes are sent.

Operators manage this with route refresh, graceful restart, and features such as BGP PIC (Prefix Independent Convergence), which precomputes backup next hops so forwarding can switch quickly after a failure. Stability and policy predictability often matter more than raw convergence speed in BGP design.

## Route leaks, hijacks, and defenses

Because BGP relies on trust between ASes, mistakes or malicious actions can have global consequences.

- A route leak occurs when a router advertises routes to a peer that it should not, usually because it failed to apply its intended export policy. Traffic then follows a suboptimal or unintended path, often through the leaking network. Leaks can cause congestion, outages, and on-path exposure.
- A route hijack occurs when an AS advertises a prefix it does not legitimately own. If the false advertisement is more specific than the real one, longest prefix match sends traffic to the hijacker.

Two widely cited examples show the scale of the problem. In 2008, Pakistan Telecom advertised a more specific route for a portion of YouTube's address space; the false route propagated and made YouTube unreachable for many users worldwide. In 2021, a configuration change at Facebook led to the withdrawal of the company's BGP routes, making its services and internal tools unreachable for several hours. Neither required an attack on the company's servers; the routing control plane alone was enough.

Defenses include:

- Prefix filtering. An AS should accept from a customer only the prefixes that customer is authorized to announce, and should reject private or reserved ranges and its own prefixes from peers.
- AS_PATH filtering. Reject advertisements whose AS_PATH contains private AS numbers or unexpected ASes.
- RPKI origin validation. The Resource Public Key Infrastructure (RFC 6480) lets the holder of an address block publish a signed Route Origin Authorization. Routers using origin validation (RFC 6811) can classify an advertisement as valid, invalid, or unknown and reject invalid origins.
- Max-prefix limits. A peer that suddenly advertises far more prefixes than expected is a sign of a misconfiguration or attack; the session can be limited or shut down.
- Session protection. BGP's TCP session can be authenticated with MD5 or TCP Authentication Option (RFC 5925), and GTSM (RFC 5082) uses TTL checks to limit who can form a session.
- Industry cooperation. MANRS (Mutually Agreed Norms for Routing Security) documents practical actions operators should take, including filtering, anti-spoofing, and coordination.

RPKI is not a complete answer: it validates the origin AS, not the entire path, so it does not stop every leak or hijack. Filtering and monitoring remain necessary.

## Basic configuration in a lab

The following is a minimal eBGP configuration for two routers in different autonomous systems. Only BGP commands are shown; the link interfaces must already be addressed. This belongs in an isolated lab, not on a production router.

```text
R1# configure terminal
R1(config)# router bgp 65001
R1(config-router)# bgp router-id 1.1.1.1
R1(config-router)# neighbor 10.0.12.2 remote-as 65002
R1(config-router)# network 192.168.1.0 mask 255.255.255.0
R1(config-router)# end
```

```text
R2# configure terminal
R2(config)# router bgp 65002
R2(config-router)# bgp router-id 2.2.2.2
R2(config-router)# neighbor 10.0.12.1 remote-as 65001
R2(config-router)# network 192.168.2.0 mask 255.255.255.0
R2(config-router)# end
```

- `router bgp 65001` starts the BGP process and declares the local AS from the private range.
- `bgp router-id` sets a stable identifier.
- `neighbor <address> remote-as <asn>` defines a peer and says which AS it belongs to. If the number differs from the local AS, the session is eBGP; if it matches, it is iBGP.
- `network <prefix> mask <mask>` advertises a local prefix. The exact prefix and mask must already exist in the routing table, otherwise BGP will not advertise it.
- Use `show ip bgp summary` to check that the session reaches Established and to see how many prefixes were received.

## Verification and expected output

```text
R1# show ip bgp summary
R1# show ip bgp
R1# show ip bgp neighbors
R1# show ip route bgp
```

- `show ip bgp summary` lists each neighbor, its AS, the session state, and prefix counts. A state column showing a number means Established and reports how long the session has been up. `Idle` or `Active` means no session.
- `show ip bgp` displays the BGP table with available paths, the best path marked with `>`, and attributes such as AS_PATH, origin, and LOCAL_PREF.
- `show ip bgp neighbors` gives detailed session information, including timers, negotiated capabilities, and the addresses of advertised and received routes.
- `show ip route bgp` shows BGP routes installed in the IP routing table, marked with `B` and carrying AD 20 for eBGP routes.

Useful lab troubleshooting order: confirm the TCP session with `show ip bgp summary`, check that `network` prefixes exist in the routing table, verify that filters are not blocking advertisements, and check that NEXT_HOP addresses are reachable.

## Security considerations summary

BGP security is largely about controlling what you send and accept. Authenticate sessions, filter prefixes and AS paths at every external boundary, set max-prefix limits, use RPKI origin validation where available, monitor for unexpected path changes, and keep configuration changes under strict change control. Most internet routing incidents are caused by configuration errors rather than deliberate attacks, but the defensive measures for both are the same.

## Related notes

- [[Dynamic-Routing]] — path-vector protocols and the IGP versus EGP split.
- [[OSPF]] and [[RIP]] — interior protocols used inside an AS.
- [[Routing-Tables]] — administrative distance 20 and 200 for BGP routes.
- [[Default-Routes]] — sending a default route to a customer.
- [[Public-and-Private-IP-Addresses]] — the address ranges that BGP should and should not advertise.

## References

- [RFC 4271: A Border Gateway Protocol 4 (BGP-4)](https://www.rfc-editor.org/rfc/rfc4271)
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 1997: BGP Communities Attribute](https://www.rfc-editor.org/rfc/rfc1997)
- [RFC 4456: BGP Route Reflection: An Alternative to Full Mesh Internal BGP (IBGP)](https://www.rfc-editor.org/rfc/rfc4456)
- [RFC 6793: BGP Support for Four-Octet Autonomous System (AS) Number Space](https://www.rfc-editor.org/rfc/rfc6793)
- [RFC 6811: BGP Prefix Origin Validation](https://www.rfc-editor.org/rfc/rfc6811)
- [Cisco: Select BGP Best-path Algorithm](https://www.cisco.com/c/en/us/support/docs/ip/border-gateway-protocol-bgp/13753-25.html)
- [MANRS: Mutually Agreed Norms for Routing Security](https://www.manrs.org/)
