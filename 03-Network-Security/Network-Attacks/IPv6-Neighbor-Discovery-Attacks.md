---
title: IPv6 Neighbor Discovery Attacks
aliases:
  - IPv6 ND Attacks
  - Neighbor Discovery Spoofing
  - NDP Attacks
tags:
  - network-security
  - ipv6
  - neighbor-discovery
  - protocol-attack
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# IPv6 Neighbor Discovery Attacks

> [!info]+ Key idea
>
> IPv6 replaces ARP with Neighbor Discovery (ND), a set of ICMPv6 messages that resolve addresses, find routers, and detect duplicate addresses. ND has no built-in authentication in its basic form, so the same impersonation and cache-poisoning attacks that work against ARP also work against IPv6 — with router advertisements adding a powerful new lever.

## 1. Scope and link to ARP attacks

Neighbor Discovery is defined in RFC 4861, with duplicate address detection in RFC 4862. It runs over ICMPv6 (RFC 4443) and uses multicast and link-local addresses. [[ARP-Attacks]] covers the IPv4 equivalent; this note covers the IPv6 version and its defences. [[IPv6-Neighbor-Discovery]] and [[IPv6-Addressing]] in the fundamentals domain provide the protocol background.

> [!warning+] Authorised use only
>
> ND attacks disrupt local networks. Use only an isolated lab with a private unique-local prefix such as `fd00:lab::/64`, or prepared captures. Never send crafted router advertisements on a shared network.

## 2. ND/RA message structure

All ND messages are ICMPv6 messages. The following fields are from RFC 4861 and RFC 4862; no fields are invented.

| Message | ICMPv6 Type | Key fields / options | Purpose |
|---|---|---|---|
| Router Solicitation (RS) | 133 | Source link-layer address option | Host asks routers to send RAs |
| Router Advertisement (RA) | 134 | Cur hop limit, router lifetime, reachable time, retrans timer; Prefix Information, Source link-layer address, MTU, Route Information options | Routers announce prefixes, MTU, and themselves as default routers |
| Neighbor Solicitation (NS) | 135 | Target Address, Source link-layer address option | Resolve a neighbour's link-layer address; also used for DAD |
| Neighbor Advertisement (NA) | 136 | Target Address, Target link-layer address option, flags (Router, Solicited, Override) | Respond to NS or announce address changes |
| Redirect | 137 | Target Address, Destination Address | Tell a host of a better next hop |

Important option details:

- The Prefix Information option carries the prefix, prefix length, and the autonomous/stateful address configuration flags that tell hosts how to configure addresses.
- The Source/Target link-layer address options carry MAC addresses — the equivalent of ARP's address fields.
- The Router Lifetime value tells hosts how long to treat the sender as a default router; zero means "not a default router".

## 3. Attack techniques

### 3.1 Neighbour cache poisoning (ARP-poisoning equivalent)

An attacker sends a forged NA claiming that a victim IPv6 address is at the attacker's MAC address. Hosts update their neighbour cache, and traffic for that address is sent to the attacker. The `Override` flag can force replacement of an existing entry. This is the direct equivalent of [[ARP-Poisoning]].

### 3.2 Router advertisement abuse

A forged RA can:

- Install the attacker as a default router, enabling man-in-the-middle interception.
- Advertise a false prefix so hosts configure addresses in an attacker-chosen range.
- Set a small MTU to force fragmentation and degrade performance.
- Set a long router lifetime so the false route persists.

[[Rogue-Router-Advertisements]] covers this attack in detail, including flood variants.

### 3.3 Duplicate Address Detection denial of service

Before using an address, a host sends NS messages for that address (DAD, RFC 4862). If it receives an NA claiming the address, it considers the address a duplicate and does not use it. An attacker who answers every DAD probe can prevent hosts from configuring any address — a denial of service that needs only a few packets per host.

### 3.4 Neighbour cache and routing table exhaustion

Flooding NS/NA messages or RAs with many different prefixes can fill host neighbour caches and routing tables, consuming memory and CPU. This is the IPv6 version of [[Resource-Exhaustion]].

```mermaid
sequenceDiagram
    participant H as Victim host
    participant A as Attacker on-link
    participant R as Legitimate router
    R-->>H: Legitimate RA: prefix fd00:lab::/64, router lifetime 1800
    Note over H: Host installs default route via R
    A-->>H: Forged NA: fd00:lab::10 is at ATTACKER-MAC (Override set)
    Note over H: Neighbour cache poisoned
    A-->>H: Forged RA: attacker is default router, new prefix
    Note over H: Default route and addressing now attacker-controlled
    H->>A: Traffic for off-link destinations
```

The diagram shows both directions of attack: poisoning the neighbour cache for a specific address, and changing the default route with a forged RA.

## 4. Illustrative calculation

All numbers are invented lab examples.

```text
Host neighbour cache capacity: 1024 entries; lifetime ~ 4 minutes
Attacker sends one forged NA per second for 300 distinct addresses:
  entries created in 4 minutes = 300 -> about 29% of the cache
At 5 forged NAs/s for 2000 addresses, the cache fills in under 7 minutes.

DAD DoS: a host performs DAD once per address attempt.
Attacker answers 100% of probes -> host cannot configure an address,
regardless of attacker bandwidth (a few packets per host).
```

## 5. Normal versus abnormal behaviour

Normal ND traffic is modest: a few solicitations and advertisements during address configuration and neighbour discovery. Abnormal signs include:

- NAs with the Override flag from unexpected MAC addresses.
- RAs from a source that is not an authorised router.
- Prefixes or MTU values that do not match the network design.
- A rapid rise in neighbour cache entries or DAD failures.
- NS messages for many addresses that do not exist on the link.

## 6. Weaknesses exploited

- Basic ND has no cryptographic authentication, so any on-link host can send ND messages claiming any address.
- Hosts accept unsolicited NA and RA messages.
- RA contents are trusted for critical settings such as default router, prefix, and MTU.
- DAD assumes that a negative answer is trustworthy.

SEND (SEcure Neighbor Discovery, RFC 3971) addresses this with cryptographically generated addresses and signatures, but it requires an infrastructure for certificates and is not widely deployed.

## 7. Impact

- Man-in-the-middle interception of local and off-link traffic.
- Denial of service via DAD abuse, cache exhaustion, or false MTU values.
- Redirection of traffic to nonexistent next hops causing outages.
- Erosion of IPv6 availability, which is increasingly important as IPv6 adoption grows.

## 8. Detection

- Switch logs from RA Guard and DHCPv6 snooping showing untrusted RAs.
- Host and router logs showing neighbour cache changes and DAD failures.
- Wireshark filters on a prepared capture:

```text
icmpv6.type == 134              // router advertisements
icmpv6.type == 136              // neighbor advertisements
icmpv6.nd.na.override == 1      // NA with override flag
ipv6.addr == ff02::1            // all-nodes multicast
```

- Monitoring for RAs whose source MAC is not in the authorised router list, and for unexpected prefixes.

Suricata rule concept for an RA from an unauthorised source address (replace with your lab router address):

```text
alert icmpv6 any any -> any any (msg:"LAB Unexpected IPv6 RA"; itype:134; sid:900130; rev:1;)
```

Purpose: alert on any RA to the all-nodes multicast group. Treat it as a starting point and add an allowlist for legitimate router addresses; verify the exact IPv6 syntax against your Suricata version. Privileges: read access to the interface. Expected output: alerts with source address. Common error: legitimate routers send periodic RAs; a baseline and allowlist are required. Verify with a lab capture.

## 9. Prevention and mitigation

- Enable RA Guard on access switches (RFC 6105) so only trusted ports may send RAs. This is the primary defence against rogue routers.
- Deploy SEND where the environment can support its certificate infrastructure.
- Use DHCPv6 snooping and ND inspection where available to validate address assignments.
- Filter ICMPv6 type 134 on untrusted access ports with switch ACLs.
- Use static neighbour entries for critical infrastructure where practical.
- Apply 802.1X/network access control to prevent unauthorised devices from connecting.
- Monitor ND traffic as part of network security monitoring.

Illustrative Cisco IOS RA Guard configuration for a lab switch:

```cisco
ipv6 unicast-routing
!
interface GigabitEthernet0/1
 description LAB-ROUTER-PORT
 ! mark this port as trusted using the platform's RA Guard trust command
!
interface GigabitEthernet0/2
 description LAB-ACCESS-PORT
 ipv6 nd raguard
```

Purpose: keep the router port trusted and enable RA Guard on the access port. Note: command syntax varies across Cisco platforms and versions — on many IOS releases RA Guard uses `ipv6 nd raguard` with a policy attached via `ipv6 nd raguard policy`, while the trust command differs by platform. Verify against your device. Privileges: privileged configuration mode. Warn: applying RA Guard to the wrong port can break IPv6 address configuration for hosts; take a backup and verify with `show ipv6 nd raguard policy` and a lab host's address configuration. Rollback: remove the `ipv6 nd raguard` commands.

> [!note]+ Syntax caution
>
> The exact RA Guard command set differs between Cisco IOS, IOS-XE, and Nexus platforms. The example expresses the intent — trust the router port, block RAs from access ports — and must be adapted to the device in your lab.

## 10. Engineering depth and current practice

IPv6 security lags IPv4 in tooling maturity, partly because many networks disable or ignore IPv6 while it is in fact enabled by default on modern operating systems. Attackers can exploit this gap: a network with no planned IPv6 policy may still have functioning IPv6 via router advertisements, giving an attacker an unmonitored path. RA Guard is widely available but must be enabled consistently; SEND is powerful but operationally heavy, so few organisations deploy it. Fragmentation adds further risk because ND messages carried in fragments can evade simple filters (RFC 6980), a topic developed in [[Fragmentation-Based-Attacks]]. The practical baseline is: enable IPv6 deliberately, apply RA Guard on every access port, monitor ICMPv6, and include IPv6 in security policy rather than treating it as optional.

## 11. Related notes

- [[ARP-Attacks]] — the IPv4 equivalent.
- [[Rogue-Router-Advertisements]] — forged RAs in detail.
- [[ICMP-Abuse]] — ICMP filtering trade-offs.
- [[Fragmentation-Based-Attacks]] — fragmented ND evasion.
- [[IPv6-Neighbor-Discovery]], [[IPv6-Addressing]] — fundamentals domain background.

## References

- [RFC 4861: Neighbor Discovery for IP version 6 (IPv6)](https://www.rfc-editor.org/rfc/rfc4861) — IETF, 2007. Accessed 2026-11-23.
- [RFC 4862: IPv6 Stateless Address Autoconfiguration](https://www.rfc-editor.org/rfc/rfc4862) — IETF, 2007. Accessed 2026-11-23.
- [RFC 3971: SEcure Neighbor Discovery (SEND)](https://www.rfc-editor.org/rfc/rfc3971) — IETF, 2005. Accessed 2026-11-23.
- [RFC 6105: IPv6 Router Advertisement Guard](https://www.rfc-editor.org/rfc/rfc6105) — IETF, 2011. Accessed 2026-11-23.
- [RFC 6980: Security Implications of IPv6 Fragmentation with IPv6 Neighbor Discovery](https://www.rfc-editor.org/rfc/rfc6980) — IETF, 2013. Accessed 2026-11-23.
- [Cisco IPv6 Configuration Guide](https://www.cisco.com/) — Cisco Systems, current. Accessed 2026-11-23.
