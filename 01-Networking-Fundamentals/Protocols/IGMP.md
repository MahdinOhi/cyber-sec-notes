---
title: Internet Group Management Protocol (IGMP)
aliases:
  - IGMP
  - Internet Group Management Protocol
  - IGMPv3
tags:
  - networking
  - protocols
  - layer-3
  - multicast
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Internet Group Management Protocol (IGMP)

> [!info]+ Key idea
>
> IGMP is how IPv4 hosts tell nearby routers which multicast groups they want to receive. It manages group membership on the local network at Layer 3. It is IP protocol number 2 and does not use TCP or UDP ports.

## Introduction: why IGMP exists

Unicast delivery sends one packet to one destination. Broadcast sends one packet to everyone on a network. Multicast sits between them: it sends one packet to a group of interested receivers. A multicast group is identified by a multicast IPv4 address in the range `224.0.0.0` to `239.255.255.255` (the `224.0.0.0/4` block).

Multicast is useful when the same data must reach many receivers, for example live video streaming, IPTV, stock price feeds, or routing protocol updates. Without multicast, the source would have to send a separate copy to each receiver, wasting bandwidth. With multicast, the source sends one copy and the network duplicates it only where paths split.

But there is a problem: how does a router know which of its directly connected hosts actually want a given multicast group? It cannot simply flood every multicast group to every host, because that would waste bandwidth and CPU on uninterested machines. IGMP solves this local discovery problem.

IGMP is the conversation between hosts and their local routers. Hosts use it to join and leave groups, and routers use it to learn which groups have listeners on each local network. The router then combines that local knowledge with a multicast routing protocol to build delivery trees across the wider network. IGMP does not perform the forwarding itself.

> [!important]+ IGMP does not use ports
>
> IGMP messages are carried directly in IP packets with the IPv4 Protocol field set to `2`. There is no TCP or UDP header and no port number. In Wireshark you see an IP header followed immediately by an IGMP section. Do not confuse IGMP with the applications that generate multicast traffic, such as a video streaming service; those applications use ordinary TCP or UDP, while IGMP only manages group membership.

## Where IGMP operates

IGMP is a Layer 3 (network layer) protocol. It works between a host and the routers on the same local network. Its messages are addressed using multicast IPv4 addresses and, like ARP, it is limited to the local link; routers do not forward IGMP membership messages between networks. Two multicast addresses are special:

- `224.0.0.1` is the all-hosts group, used by routers to send membership queries to every multicast-capable host on the segment.
- `224.0.0.2` is the all-routers group, used by hosts when reporting or leaving a group so that all local routers hear.

IGMP messages have an IP TTL (time-to-live) of `1`, which keeps them on the local network. RFC 3376 is the current specification for IGMP version 3.

## IGMP versions

Three versions exist, and they are backward compatible. The differences matter when reading captures or troubleshooting older networks.

| Version | RFC | Key features |
|---|---|---|
| IGMPv1 | RFC 1112 | Basic join via membership reports. No explicit leave message. Querier chosen by the multicast routing protocol. |
| IGMPv2 | RFC 2236 | Adds an explicit leave group message so routers learn quickly when a host stops listening. Adds an independent querier election process. Adds group-specific queries. |
| IGMPv3 | RFC 3376 | Adds source filtering: a host can request traffic only from specific sources (include) or from all except listed sources (exclude). This enables Source-Specific Multicast (SSM). |

IGMPv1 hosts learn of a multicast router because the router periodically sends general membership queries to `224.0.0.1`. When a host wants to join a group, it sends a membership report to that group address. Other hosts listening to the same group also hear the report, so only one report is normally needed; this is called report suppression. IGMPv2 removed report suppression in many implementations in favor of sending reports to the group directly, and IGMPv3 changed the report format again to carry source lists.

Because IGMPv1 has no leave message, a router only discovers that no hosts remain for a group by repeatedly sending queries and receiving no reports, which takes minutes. IGMPv2 and v3 leave groups much faster.

## IGMP message types

The common IGMP message types are identified by a type value in the IGMP header:

| Type value | Message | Purpose |
|---|---|---|
| `0x11` | Membership Query | Sent by the querier to ask which groups have listeners. Can be general (all groups) or group-specific. |
| `0x12` | IGMPv1 Membership Report | Legacy join message from an IGMPv1 host. |
| `0x16` | IGMPv2 Membership Report | Join message from an IGMPv2 host. |
| `0x17` | IGMPv2 Leave Group | Tells routers the host is leaving a group. |
| `0x22` | IGMPv3 Membership Report | Carries current-state records with optional source lists. |

IGMPv3 reports contain one or more group records. Each record states a record type (such as "include sources" or "exclude sources") plus the multicast group address and any source addresses. This is what allows a host to say "I want traffic for group `239.1.1.1`, but only from source `10.0.0.5`."

## How routers discover group members

A router with multicast enabled on an interface acts as the IGMP querier for that network. Its job is to periodically ask who is listening and to maintain a table of groups that have at least one interested host on each interface.

1. The querier sends a general membership query to `224.0.0.1` at a regular interval. RFC 3376 sets a default query interval of 125 seconds, tuned by the network administrator.
2. Hosts that want to receive a group respond with a membership report after a short, randomized delay (the max response time in the query, commonly around 10 seconds). Randomizing the delay prevents all hosts from replying at once.
3. The querier records that the group is active on that interface. It then informs the multicast routing protocol, which can build a forwarding tree toward the group's sources.
4. When a host leaves a group (IGMPv2/v3), it sends a leave group message to `224.0.0.2`. The querier then sends a group-specific query to check whether any other host still wants that group before removing it from its table.

```mermaid
sequenceDiagram
    participant H1 as Host A
    participant H2 as Host B
    participant R as IGMP querier
    Note over R: Periodically sends general query to 224.0.0.1
    R->>H1: Membership Query (type 0x11) to 224.0.0.1
    R->>H2: Membership Query (type 0x11) to 224.0.0.1
    H1->>R: Membership Report (type 0x22) for 239.1.1.1
    Note over R: Records group 239.1.1.1 as active on this interface
    Note over H1: Later, Host A leaves the group
    H1->>R: Leave Group / state change to 224.0.0.2
    R->>H1: Group-Specific Query for 239.1.1.1
    Note over R: No reports arrive, so group is removed from the table
```

The diagram shows both halves of the process: joining through a report, and leaving through a leave message followed by a verification query. Host B receives the same queries but stays silent because it is not interested in the group.

## Querier election

On a network segment with more than one multicast router, all routers initially may believe they are the querier. To avoid duplicate queries, they run a querier election. The rule is simple: the router with the lowest IPv4 address on the segment becomes the querier. Non-queriers stay silent and monitor the querier; if the querier stops sending queries, the others elect a replacement. This process is automatic in IGMPv2 and IGMPv3, which is an improvement over IGMPv1 where the querier was chosen by the multicast routing protocol.

## Multicast forwarding context

It helps to keep the big picture straight. IGMP only reports local interest. A separate multicast routing protocol, such as Protocol Independent Multicast (PIM), uses that information plus knowledge of sources to actually forward multicast packets between networks. Switches add another layer with IGMP snooping, described below.

When a source sends a multicast packet, routers build a distribution tree so copies flow only along branches that lead to interested receivers. The router connected to a receiver uses its IGMP table to decide whether to forward the packet onto that local network. If no host reported interest, the router drops it instead of flooding it.

## IGMP versus MLD (IPv6)

IPv6 replaces IGMP with MLD (Multicast Listener Discovery). MLDv1 (RFC 3810) is functionally similar to IGMPv2, and MLDv2 (RFC 4604) adds the same source filtering capabilities as IGMPv3. Like IGMP, MLD is carried in ICMPv6 messages rather than TCP or UDP. Since IPv6 Neighbor Discovery also uses ICMPv6, it is worth reading [[IPv6-Neighbor-Discovery]] to see how IPv6 groups these functions together.

## Security considerations

- IGMP snooping: this is a switch feature, not an attack. A switch that performs IGMP snooping listens to IGMP messages and builds a table mapping multicast groups to the physical ports that have listeners. The switch then forwards multicast frames only to those ports instead of flooding them to every port in the VLAN. This saves bandwidth and reduces the chance that a host sees traffic it should not. However, if an attacker sends forged IGMP reports, they can trick the switch into adding their port to groups and receiving traffic they should not see, so snooping is not a security boundary on its own.
- Multicast flooding abuse: if IGMP snooping is disabled, multicast frames are flooded to all ports in the VLAN. An attacker can exploit this by injecting high-volume multicast traffic to saturate links or by passively receiving group traffic. Enabling snooping on managed switches is the standard mitigation.
- Denial of service: an attacker can send many forged membership reports or leave messages to churn the router's IGMP state and the switch's snooping table. This can cause the router to forward unwanted traffic or to drop legitimate groups, and it can force the switch to flood traffic. Rate limiting IGMP on ports and using features such as "unknown multicast flood control" reduce the impact.
- Unauthorized listening: because multicast group addresses are often predictable, an attacker who can join a group (or forge a report) may receive sensitive streams, such as internal video or service discovery traffic, that the sender assumed was private. Multicast should not be treated as a confidentiality mechanism; encryption is required when content is sensitive.

> [!warning]+ Authorized use only
>
> Experiments that forge IGMP messages or inject multicast traffic belong in an isolated lab with virtual machines or a dedicated switch. Do not send crafted IGMP traffic on a production or shared network.

## Observing IGMP in Wireshark

Use the display filter:

```text
igmp
```

You can also filter by the multicast destination addresses used around IGMP:

```text
ip.dst == 224.0.0.1    # general queries (all hosts)
ip.dst == 224.0.0.2    # reports and leave messages (all routers)
```

Expected observations:

- Membership queries appear from the router's IP address, sent to `224.0.0.1`, with type `0x11`. Notice the IP TTL of `1`.
- Membership reports appear from host addresses, sent to the multicast group address being joined (or to `224.0.0.2` for leave messages in IGMPv2/v3).
- The IP header shows Protocol `2` (IGMP), with no TCP or UDP layer and no ports.
- Wireshark decodes IGMPv3 reports into group records with source lists, so you can see whether a host requests "include" or "exclude" sources.
- A healthy network shows periodic queries at the configured interval and reports only when hosts join or respond to queries. A flood of reports or repeated leaves and joins from one host may indicate misbehavior or an attack.

## Summary

IGMP is the small but essential protocol that lets IPv4 hosts declare multicast membership to their local routers. Version 1 introduced basic joins, version 2 added leaves and querier election, and version 3 added source filtering for Source-Specific Multicast. It uses IP protocol number `2` and no ports. Understanding IGMP makes multicast forwarding, switch snooping, and the many "why is multicast flooding my network?" troubleshooting cases much easier. Its IPv6 counterpart is MLD, and the broader ICMPv6-based neighbor functions are covered in [[IPv6-Neighbor-Discovery]].

## References

- [RFC 3376: Internet Group Management Protocol, Version 3](https://www.rfc-editor.org/rfc/rfc3376) — the current IGMPv3 specification.
- [RFC 2236: Internet Group Management Protocol, Version 2](https://www.rfc-editor.org/rfc/rfc2236) — defines leave messages and querier election.
- [RFC 1112: Host extensions for IP multicasting](https://www.rfc-editor.org/rfc/rfc1112) — the original IGMPv1 and multicast foundation.
- [RFC 3810: Multicast Listener Discovery Version 2 (MLDv2) for IPv6](https://www.rfc-editor.org/rfc/rfc3810) and [RFC 4604: Using IGMPv3 and MLDv2 for Source-Specific Multicast](https://www.rfc-editor.org/rfc/rfc4604) — the IPv6 counterparts and SSM behavior.
- [IANA: IGMP Type Numbers](https://www.iana.org/assignments/igmp-type-numbers/igmp-type-numbers.xhtml) — authoritative registry of IGMP message type values.
- [Wireshark Wiki: IGMP](https://wiki.wireshark.org/IGMP) — display filters and example captures.
