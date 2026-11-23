---
title: Rogue Router Advertisements
aliases:
  - Rogue RA
  - RA Flood
  - Fake Default Gateway IPv6
tags:
  - network-security
  - ipv6
  - router-advertisement
  - man-in-the-middle
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Rogue Router Advertisements

> [!info]+ Key idea
>
> In IPv6, hosts learn their default router from Router Advertisement messages. An attacker on the local link can send a false RA naming themselves as the router, causing hosts to send off-link traffic through the attacker. A flood of RAs can also exhaust host routing tables and CPU.

## 1. Definition and context

A router advertisement (RA) is an ICMPv6 type 134 message defined in RFC 4861. Legitimate routers send RAs periodically and in response to Router Solicitations. Hosts use the RA to learn prefixes, the default router, the link MTU, and other parameters. There is no authentication in basic RA, so any device on the link can send one.

[[IPv6-Neighbor-Discovery-Attacks]] covers the wider ND attack surface; this note focuses on rogue RAs, their use for man-in-the-middle attacks, and the defences. The IPv4 equivalent of installing a false default gateway is [[DHCP-Attacks]] option 3 abuse.

> [!warning+] Authorised use only
>
> Sending RAs on a shared network can break IPv6 connectivity for real users. Use only an isolated lab with a unique-local prefix such as `fd00:lab::/64` or a prepared capture, and stop the lab process afterwards.

## 2. RA fields

The following fields come from RFC 4861. No fields are invented.

| Field | Size | Meaning | How an attacker abuses it |
|---|---|---|---|
| Type | 8 bits | 134 for RA | Identifies the message |
| Code | 8 bits | 0 | Normally zero |
| Checksum | 16 bits | Covers the ICMPv6 message | Must be correct to be accepted |
| Cur Hop Limit | 8 bits | Default hop limit for hosts | Can be set absurdly low or high |
| M and O flags | 1 bit each | Managed/other configuration flags for DHCPv6 | Can push hosts toward a malicious DHCPv6 server |
| Router Lifetime | 16 bits | Seconds the sender remains a default router | Long lifetime makes the fake route persist |
| Reachable Time / Retrans Timer | 32 bits each | Neighbour discovery timing | Can be manipulated to disrupt ND |
| Source link-layer address option | variable | The router's MAC address | Attacker puts their own MAC here |
| Prefix Information option | variable | Prefix, length, and address-configuration flags | Attacker can advertise a false prefix |
| MTU option | variable | Link MTU | Small values force fragmentation and slow traffic |
| Route Information option | variable | Additional routes | Can redirect specific destinations |

## 3. Normal versus abnormal flow

```mermaid
sequenceDiagram
    participant H as Victim host
    participant LR as Legitimate router
    participant AR as Attacker
    participant S as External server
    LR-->>H: RA: default router = LR, prefix fd00:lab::/64
    H->>LR: Neighbor Solicitation for LR
    LR-->>H: Neighbor Advertisement
    Note over H: Correct default route installed
    AR-->>H: Forged RA: default router = AR, Router Lifetime = 1800
    Note over H: Default route replaced by attacker
    H->>AR: Packet to external server
    AR->>S: Forwarded packet (attacker can inspect or modify)
    S-->>AR: Reply
    AR-->>H: Reply returned to victim
    Note over H,AR: Man-in-the-middle established
```

The upper exchange is normal: the host learns the real router and verifies its link-layer address. The lower exchange shows the attack: a forged RA replaces the default route, and because the attacker forwards traffic onward, the interception can be hard to notice.

## 4. Attack variants

### 4.1 Fake default gateway

The attacker sends an RA with their own MAC in the source link-layer address option and a long router lifetime. Hosts install the attacker as a default router. If the attacker also answers Neighbor Solicitations for the legitimate router's address, the takeover is more reliable.

### 4.2 RA flood

The attacker sends many RAs with different router addresses, prefixes, or MTU values. Effects include:

- Host routing tables filling with default routes and prefixes.
- Frequent route changes causing CPU load and connectivity flapping.
- Confusion in automated address configuration, leading to invalid addresses.

Illustrative calculation using lab numbers:

```text
Host default-route table capacity: ~16 entries (implementation-dependent)
Attacker sends one RA with a new source MAC every 2 seconds:
  16 entries reached in ~32 seconds
Router lifetime = 1800 s means entries persist far longer than the flood.
CPU: processing 1 RA/s is negligible in bandwidth but triggers route
recalculation and Neighbor Solicitation for each new router.
```

### 4.3 Prefix and MTU manipulation

Advertising a false prefix can make hosts configure addresses in a range the attacker controls. Advertising a tiny MTU forces fragmentation, which can degrade performance and assist evasion techniques described in [[Fragmentation-Based-Attacks]].

## 5. Weaknesses exploited

- RAs are unauthenticated in basic IPv6.
- Hosts accept unsolicited RAs and give them high trust because they define default connectivity.
- RAs are sent to multicast groups, so one packet reaches every host on the link.
- Many networks have IPv6 enabled by default without security policy, so no one monitors RAs.

## 6. Impact

- Man-in-the-middle interception, enabling credential capture and traffic manipulation.
- Denial of service through black-holed routes, false MTU, or RA floods.
- Hosts configuring unusable addresses and losing connectivity.
- ARP-style attacks becoming invisible to tools that only monitor IPv4.

## 7. Detection

- Switch RA Guard logs reporting RAs on untrusted ports.
- Wireshark filters on a prepared capture:

```text
icmpv6.type == 134                          // router advertisements
icmpv6.nd.ra.router_lifetime > 0            // RAs claiming default-router status
icmpv6.nd.ra.option.prefix                  // RAs carrying a prefix option
eth.src == <authorised-router-mac>          // verify legitimate sources
```

- Host routing tables: unexpected default routers or prefixes.
- Monitoring: count of RAs per source MAC and per port compared with a baseline.

Suricata rule concept for a high rate of RAs:

```text
alert icmpv6 any any -> any any (msg:"LAB Possible RA flood"; itype:134; threshold: type both, track by_src, count 5, seconds 10; sid:900140; rev:1;)
```

Purpose: alert when one source sends more than five RAs in ten seconds. Legitimate routers send periodic RAs at intervals configured by the operator, so baseline those intervals first. Privileges: read access to the interface. Expected output: alerts with source address. Common error: router startup or restart generates a burst; correlate with maintenance events. Verify with a lab capture containing a known RA flood.

## 8. Prevention and mitigation

- Enable RA Guard on all access ports, trusting only ports connected to legitimate routers (RFC 6105). This is the primary defence.
- Use SEND (RFC 3971) where the certificate infrastructure is available, so routers prove their identity cryptographically.
- Use switch ACLs to deny ICMPv6 type 134 from untrusted ports where RA Guard is unavailable.
- Use 802.1X/network access control to keep unauthorised devices off the link.
- Monitor IPv6 control traffic and include it in the security operations baseline.
- If IPv6 is not used, disable it deliberately on hosts and enable it only where planned — but do not rely on this as a sole control, because operating systems may re-enable it.
- Protect applications with encryption and authentication so intercepted traffic is less useful.

Illustrative switch ACL denying RAs from an access port in a lab (conceptual syntax, verify on your platform):

```cisco
ipv6 access-list LAB-BLOCK-RA
 deny icmpv6 any any router-advertisement
 permit ipv6 any any
!
interface GigabitEthernet0/2
 description LAB-ACCESS-PORT
 ipv6 traffic-filter LAB-BLOCK-RA in
```

Purpose: block router advertisements entering from an access port while permitting other IPv6 traffic. Privileges: privileged configuration mode. Warn: access-affecting — if applied to the port connected to the real router, hosts lose IPv6 connectivity. Take a backup, verify the interface, and roll back with `no ipv6 traffic-filter LAB-BLOCK-RA in`. Syntax for matching ICMPv6 types varies by platform; validate in the lab.

## 9. Engineering depth and current practice

RA Guard is effective when applied consistently, but it has failure modes. Some implementations can be bypassed if an attacker sends RAs in fragmented packets so that the type field is not in the first fragment — the problem described in RFC 6980 and [[Fragmentation-Based-Attacks]]. Newer implementations check extension headers and fragment handling. SEND is stronger cryptographically but needs a trust anchor and address generation support, which limits deployment. Operationally, many organisations still treat IPv6 as an afterthought, so the best practice is to include IPv6 in network access policy, monitoring, and incident response from the start. When investigating an incident, check both IPv4 and IPv6 control traffic — an attacker who cannot spoof ARP may find IPv6 ND wide open.

## 10. Related notes

- [[IPv6-Neighbor-Discovery-Attacks]] — the broader ND attack surface.
- [[DHCP-Attacks]] — the IPv4 default-gateway equivalent.
- [[Man-in-the-Middle-Attacks]] — the goal of rogue RA attacks.
- [[Fragmentation-Based-Attacks]] — RA Guard bypass via fragmentation.
- [[IPv6-Neighbor-Discovery]], [[Default-Gateway]] — fundamentals domain background.

## References

- [RFC 4861: Neighbor Discovery for IP version 6 (IPv6)](https://www.rfc-editor.org/rfc/rfc4861) — IETF, 2007. Accessed 2026-11-23.
- [RFC 6105: IPv6 Router Advertisement Guard](https://www.rfc-editor.org/rfc/rfc6105) — IETF, 2011. Accessed 2026-11-23.
- [RFC 3971: SEcure Neighbor Discovery (SEND)](https://www.rfc-editor.org/rfc/rfc3971) — IETF, 2005. Accessed 2026-11-23.
- [RFC 6980: Security Implications of IPv6 Fragmentation with IPv6 Neighbor Discovery](https://www.rfc-editor.org/rfc/rfc6980) — IETF, 2013. Accessed 2026-11-23.
- [RFC 4443: Internet Control Message Protocol (ICMPv6)](https://www.rfc-editor.org/rfc/rfc4443) — IETF, 2006. Accessed 2026-11-23.
- [Cisco IPv6 Configuration Guide](https://www.cisco.com/) — Cisco Systems, current. Accessed 2026-11-23.
