---
title: Network Address Translation Services
aliases:
  - NAT Services
  - PAT Services
tags:
  - networking
  - network-services
  - nat
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Network Address Translation Services

[[NAT]] and [[PAT]] explain the mechanics of rewriting addresses and ports. This note looks at NAT and PAT as services running on routers and firewalls: how rules are organized, how zones and policies interact, how servers are published, and why some applications are difficult to carry through a translator.

> [!info]+ Key idea
>
> NAT/PAT is rarely a standalone program; it is a function of a router or firewall that translates addresses according to ordered rules. The service-level challenges are rule ordering, zone design, publishing internal servers, handling protocols that embed addresses, and troubleshooting the resulting state.

## NAT as a Deployed Service

In most networks, NAT runs on the device that connects an internal network to the internet: a router, a firewall, or a combined security appliance. Its most common job is to let many private addresses share one (or a few) public addresses. The private address ranges are defined in RFC 1918, and the addressing background is in [[Public-and-Private-IP-Addresses]].

The service works by maintaining a translation table. When an internal client sends a packet outward, the device rewrites the source address (and often the source port) and records the mapping. When a reply comes back to the translated address and port, the device uses the table to reverse the change and deliver it to the original client. The detailed behavior of the mapping is in [[PAT]].

Because translation depends on stored state, NAT is a stateful service. It creates entries as traffic flows and removes them when conversations end or time out. Rebooting the device clears the table and breaks existing connections, which is a familiar operational effect.

> [!note]+ NAT changes addresses, not intent
>
> The translator rewrites headers. It does not know or care what the application is doing. That is why protocols that place IP addresses or port numbers inside the payload can break: the translator changes the header but not the embedded values. This is explored later in the note.

## Inside, Outside, and Zones

Firewalls organize interfaces into security zones, and NAT rules are tied to those zones. The two traditional NAT terms are:

- Inside: the network whose addresses are translated, usually internal and trusted.
- Outside: the network presenting the translated addresses, usually the internet.

A device may have several zones, such as inside, outside, and a demilitarized zone (DMZ) holding public-facing servers. Each zone has a security level, and policies control what traffic may move between zones. NAT and firewall policy are separate but interacting functions: a packet must be permitted by policy and matched by a NAT rule.

```mermaid
flowchart LR
    LAN[Inside network] --> FW[Firewall with NAT]
    FW -->|translated source| WAN[Outside network]
    DMZ[DMZ servers] --> FW
```

The diagram shows a firewall with three connections. Internal clients are translated as they go out; DMZ servers may have static translations so they can be reached from outside. The exact order in which a device applies NAT and policy checks varies by product, which is why vendor documentation must be consulted for a specific platform.

## Policy and Rule Ordering

NAT rules are evaluated in order, and the usual rule is first match wins. This makes rule ordering critical.

General principles:

- Specific rules come before general rules. A rule for one internal host must appear before a broad rule for the whole subnet, or the broad rule will capture the traffic first.
- A deny or no-translate exception, where supported, must precede the rule it is meant to override.
- After a packet matches a rule, later rules are not evaluated.
- Changes to rule order can silently alter behavior for traffic that previously matched a different entry.

In Cisco IOS terminology, a static mapping for one address and a dynamic pool for the rest illustrate the point. A static entry must be in place so that a particular internal server always receives the same external address, while other clients draw from the dynamic pool. If the general pool rule is processed first, the static mapping may never apply. Other vendors use different terms and screens, but the first-match principle is widespread.

> [!warning]+ Test rule changes in a lab
>
> Reordering NAT rules can cause an outage that looks like a firewall problem. On a device you administer, record the current rule set before changing it, then verify with a known test flow. All examples in this note assume an authorized lab or production environment you control.

## Publishing Servers with Static PAT

 NAT is not only for outbound traffic. An organization that hosts a server internally must make it reachable from outside. Static PAT (also called port forwarding or destination NAT) maps a port on the external address to a specific internal address and port.

For example, a company with one public address might map:

- External TCP 443 to internal 192.0.2.10 TCP 443 for the web server.
- External TCP 25 to internal 192.0.2.11 TCP 25 for the mail server.
- External UDP 1194 to internal 192.0.2.12 UDP 1194 for a VPN service.

A configuration fragment for a pfSense-style firewall expresses one such mapping in conceptual form:

```text
Interface: WAN
Protocol: TCP
External port: 443
Destination IP: 192.0.2.10
Destination port: 443
```

Explanation: traffic arriving on the WAN interface destined for TCP port 443 has its destination rewritten to 192.0.2.10 port 443. The firewall creates a state entry so replies from the server are translated back to the public address. Prerequisites: the internal server uses a fixed address, its service is listening, and a firewall rule permits the traffic. Expected result: an external client reaching the public address on 443 connects to the internal server. A common error is forgetting the companion firewall rule, because translation alone does not permit traffic.

Static PAT is a security boundary. Only the mapped ports should be reachable; all others should be blocked. Narrow rules with specific ports and source restrictions are preferable to broad ones.

## Hairpin NAT

Hairpin NAT (also called NAT loopback or NAT reflection) addresses a common problem. An internal client tries to reach the company's public server name, which resolves to the public address. Without help, the client sends the packet to the firewall's outside address, and the connection fails because the firewall is not set up to route that traffic back into the same internal network.

Hairpin NAT solves this by translating both the destination (to the internal server) and the source (to the firewall's internal interface) so that replies return through the firewall instead of directly to the client. If the source were not translated, the server would reply directly to the client, which would drop the reply because it expected it from the firewall.

Symptoms that point to missing hairpin NAT: external users reach the service fine, but internal users using the public name or address cannot. Fixes include enabling NAT reflection on the firewall, using split-horizon DNS (described in [[DNS-Services]]) so internal users get the private address, or placing the service in a DMZ. Split-horizon DNS is usually the cleaner design because it avoids the extra translation.

## NAT Traversal Problems

Some applications carry address or port information inside the data they exchange. Because NAT only rewrites headers, the embedded values remain wrong, and the application fails or degrades.

### Voice over IP and RTSP

Protocols such as SIP (session initiation protocol) for voice calls and RTSP (real-time streaming protocol) for media streams negotiate secondary connections using addresses in their payloads. A SIP client behind NAT may advertise its private address in a signaling message, so the remote party tries to send media to an unreachable private address.

Solutions include:

- Application layer gateways (ALGs) on the firewall that understand the protocol and rewrite embedded addresses. ALGs are convenient but can be buggy and may interfere with encrypted signaling.
- STUN (Session Traversal Utilities for NAT), which lets a client discover the public address and port the NAT has assigned to it.
- TURN (Traversal Using Relays around NAT), which relays media through a server when direct paths are impossible.
- ICE (Interactive Connectivity Establishment), which combines candidates and tests paths to find one that works.

### IPsec

IPsec (Internet Protocol Security) can encounter NAT in several ways. The AH (Authentication Header) protocol authenticates parts of the IP header, so changing an address in transit breaks the integrity check; AH generally does not work through NAT. ESP (Encapsulating Security Payload) does not authenticate the outer IP header and is more compatible. NAT traversal for IPsec typically encapsulates ESP in UDP on port 4500 so that NAT devices can handle it, combined with keepalive packets to keep mappings alive. [[VPN-Services]] covers IPsec at the service level.

### General Symptoms

- One-way audio in calls, failing media streams, or video that never starts.
- A connection that establishes but then stalls when a secondary channel opens.
- VPN tunnels that establish and immediately drop.

> [!note]+ IPv6 reduces the need, but does not remove NAT entirely
>
> With the large IPv6 address space, end-to-end addressing is possible again and NAT is less necessary for address sharing. However, NAT-like functions and firewalls still exist in IPv6 deployments, and transition technologies can introduce their own translation.

## Logging and Troubleshooting

NAT is stateful, so troubleshooting centers on whether state and rules line up.

Useful information to gather:

- The translation table or session table on the device, showing internal address, translated address, ports, protocol, and timers.
- Firewall logs showing permitted and denied flows.
- Packet captures on inside and outside interfaces, to see addresses before and after translation.
- Server logs showing the source address that actually arrived.

A structured approach:

1. Confirm the client has correct addressing and a default gateway, as covered in [[DHCP-Services]].
2. Verify that traffic reaches the translator and is permitted by policy.
3. Check whether a translation entry is created for the flow.
4. Confirm the translated address and port are correct and that replies return to the device.
5. For published servers, verify the static mapping and the companion firewall rule.
6. For application failures, check whether the protocol embeds addresses and whether an ALG or traversal method is needed.

Common root causes include pool exhaustion (no free translation available), overly broad rules matching the wrong traffic, missing firewall rules, stale state after a topology change, and ALGs interfering with protocols. Timeouts matter too: a translation entry that expires during a quiet period can break a long-lived session.

> [!tip]+ Label your rules
>
> Give NAT rules descriptive names and document what each one is for. Six months later, an unlabeled rule that "translates 10.0.0.0/8" is much harder to reason about than one labeled "guest Wi-Fi outbound PAT."

## Summary

NAT and PAT are deployed as functions of routers and firewalls, governed by ordered rules and security zones. Specific rules must precede general ones, and published servers need static PAT plus a matching permit. Hairpin NAT handles internal clients using public names, while protocols that embed addresses, such as SIP, RTSP, and IPsec, need ALGs or traversal methods like STUN, TURN, and ICE. Troubleshooting depends on inspecting state tables, logs, and captures on both sides of the translator. The next note covers VPN services, which must often work around these same translation behaviors.

## References

- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 5389: Session Traversal Utilities for NAT (STUN)](https://www.rfc-editor.org/rfc/rfc5389)
- [RFC 5766: Traversal Using Relays around NAT (TURN)](https://www.rfc-editor.org/rfc/rfc5766)
- [RFC 8445: Interactive Connectivity Establishment (ICE)](https://www.rfc-editor.org/rfc/rfc8445)
- [RFC 3947: Negotiation of NAT-Traversal in the IKE](https://www.rfc-editor.org/rfc/rfc3947)
- [Cisco: Network Address Translation (NAT) configuration](https://www.cisco.com/c/en/us/support/docs/ip/network-address-translation-nat/13772-10.html)
