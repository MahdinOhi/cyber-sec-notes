---
title: ARP Attacks
aliases:
  - ARP Spoofing and Poisoning
  - Gratuitous ARP Abuse
  - ARP Cache Poisoning
tags:
  - network-security
  - arp
  - layer-2
  - protocol-attack
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# ARP Attacks

> [!info]+ Key idea
>
> ARP maps IPv4 addresses to Ethernet addresses, but it has no authentication. An attacker can send forged ARP replies to poison neighbours' caches, claim another host's address with gratuitous ARP, and redirect local traffic through themselves.

## 1. Scope and relationship to other notes

ARP (Address Resolution Protocol, RFC 826) operates at the boundary of Layer 2 and Layer 3. This note explains the packet structure, the abuse of gratuitous ARP, detection, and switch-level defences. The dedicated deep dives are [[ARP-Spoofing]] for impersonating a host and [[ARP-Poisoning]] for corrupting caches; [[Man-in-the-Middle-Attacks]] explains the goal of redirecting traffic. The IPv6 equivalent is [[IPv6-Neighbor-Discovery-Attacks]].

> [!warning+] Authorised use only
>
> ARP spoofing disrupts real networks. Perform any exercise only on an isolated lab network you own, with private addresses such as `192.168.56.0/24`, and clean up ARP entries and tools afterwards.

## 2. ARP packet structure

The ARP packet format is defined in RFC 826. No fields below are invented.

| Field | Size | Meaning | Relevance to attacks |
|---|---|---|---|
| Hardware Type | 16 bits | Type of hardware address; 1 = Ethernet | Normally fixed |
| Protocol Type | 16 bits | Protocol being resolved; 0x0800 = IPv4 | Normally fixed |
| Hardware Address Length | 8 bits | Length in bytes; 6 for Ethernet | Used by parsers |
| Protocol Address Length | 8 bits | Length in bytes; 4 for IPv4 | Used by parsers |
| Opcode | 16 bits | 1 = request, 2 = reply | Forged replies are the classic attack |
| Sender Hardware Address | variable | Sender's MAC | Attacker puts their own MAC here |
| Sender Protocol Address | variable | Sender's IPv4 | Attacker puts the victim's IP here |
| Target Hardware Address | variable | Intended recipient's MAC | Often zero in a request |
| Target Protocol Address | variable | Intended recipient's IPv4 | Identifies the victim |

A normal request asks "who has IP X? tell IP Y" and is broadcast. A normal reply is unicast and says "IP X is at MAC Z". The weakness is that hosts accept replies they did not request and overwrite cache entries with the new information.

## 3. Normal and abnormal flows

```mermaid
sequenceDiagram
    participant A as Host A
    participant G as Default gateway
    participant M as Attacker
    A->>G: ARP request: who has 192.168.56.1?
    G-->>A: ARP reply: 192.168.56.1 is at MAC-GW
    Note over A: Cache now maps gateway to MAC-GW
    M-->>A: Forged ARP reply: 192.168.56.1 is at MAC-M
    Note over A: Cache overwritten, traffic to gateway goes to attacker
    M-->>G: Forged ARP reply: 192.168.56.10 is at MAC-M
    Note over G: Both directions now pass through attacker
```

In the normal upper exchange, A learns the gateway's real MAC from the gateway itself. In the attack, the attacker sends unsolicited replies to both A and the gateway, poisoning both caches so traffic flows through the attacker. This is the man-in-the-middle setup described in [[ARP-Poisoning]].

## 4. Gratuitous ARP

A gratuitous ARP is a request or reply in which the sender and target protocol addresses are the same, or a reply sent without a preceding request. RFC 5227 describes its legitimate use in IPv4 address conflict detection: when a host configures an address, it announces it to see whether anyone else claims it.

Legitimate uses include:

- Duplicate address detection when a host starts up.
- Announcing a new MAC address after a network interface change.
- Failover, where a redundant gateway takes over an IP and announces its MAC so hosts update their caches quickly.

Abuse uses the same mechanism:

- Claiming the default gateway's IP with the attacker's MAC, so hosts redirect traffic.
- Overwriting cached entries on many hosts at once, faster than answering individual requests.
- Maintaining the poisoning by periodically re-announcing, which defeats cache timeouts.

Because gratuitous ARP is legitimate in some scenarios, blocking all of it can break failover and address detection. Defences must distinguish authorised announcements from unexpected ones.

## 5. Illustrative traffic calculation

All numbers are invented lab examples.

```text
Lab subnet: 192.168.56.0/24 with 20 active hosts
Attacker sends 2 forged replies per host per 60 s to maintain poisoning
  = 40 ARP replies/minute ~= 0.67 replies/s
Bandwidth: an ARP packet is ~60 bytes on the wire
  40 x 60 = 2400 bytes/minute = 320 bps
```

The attack is effectively invisible in bandwidth terms. Detection must therefore look at ARP semantics — unexpected sender MAC/IP pairs — rather than volume.

```text
Switch CAM table: if an attacker floods frames with thousands of random source MACs,
the table (for example 8,000 entries) can be filled in seconds, causing unknown
unicast frames to be flooded out every port. See [[MAC-Flooding]] and
[[Switch-Table-Attacks]]. This is a different attack that shares the same Layer 2 trust problem.
```

## 6. Weaknesses exploited

- ARP has no authentication; any host can claim any IP-to-MAC mapping.
- Hosts cache replies and accept unsolicited ones.
- Cache timeouts mean poisoning must be refreshed but also that it persists after a single forged reply.
- Switches learn source MAC addresses from frames without verifying identity.

## 7. Impact

- Interception of local traffic, enabling sniffing of unencrypted protocols ([[Packet-Sniffing]]).
- Denial of service if the attacker drops traffic or points the gateway mapping at a nonexistent MAC.
- Session hijacking of protocols that rely only on IP/MAC identity ([[Session-Hijacking]]).
- Lateral movement and credential capture when plaintext or weakly protected protocols are used.
- Network instability and difficult-to-diagnose intermittent failures.

## 8. Detection

- Compare ARP cache entries with known-good mappings and look for one MAC address mapped to many IPs.
- Monitor for ARP replies whose sender IP does not match the sender's authorised address.
- Watch for frequent gratuitous ARP announcements from unexpected hosts.
- Use switch features such as DHCP snooping binding tables, Dynamic ARP Inspection logs, and port-security violations.
- Wireshark filters on a prepared capture:

```text
arp                                  // all ARP traffic
arp.opcode == 2                      // ARP replies
arp.duplicate-address-detected       // duplicate address announcements
arp.senderprotoaddr == 192.168.56.1  // claims about the gateway IP
```

Suricata rule concept for ARP replies claiming the lab gateway address from an unauthorised MAC:

```text
alert arp any any -> any any (msg:"LAB ARP claim for gateway"; arp.opcode == 2; arp.sender_proto_addr == 192.168.56.1; sid:900100; rev:1;)
```

Purpose: alert when an ARP reply claims the gateway IP. Privileges: read access to the interface. Expected output: alerts with the sender MAC. Common error: a legitimate gateway failover also generates such claims; maintain an allowlist of authorised gateway MACs. Confirm the exact keyword syntax against your Suricata version using a lab capture.

## 9. Prevention and mitigation

- Enable Dynamic ARP Inspection (DAI) on access switches, using the DHCP snooping binding table to validate ARP packets. For static hosts, add static bindings.
- Enable DHCP snooping so the binding table is trustworthy ([[DHCP-Attacks]]).
- Use port security to limit MAC addresses per port and detect MAC changes.
- Use static ARP entries for critical infrastructure where manageable.
- Apply segmentation and private VLANs so hosts cannot reach each other at Layer 2 unnecessarily.
- Use 802.1X/network access control to keep unauthorised devices off the network.
- Use encryption and authentication (for example [[TLS]] and [[IPsec]]) so intercepted traffic is not useful.
- Monitor ARP tables and alert on changes.

Illustrative Cisco IOS configuration for a lab switch:

```cisco
ip dhcp snooping
ip dhcp snooping vlan 10
!
ip arp inspection vlan 10
ip arp inspection validate src-mac dst-mac ip
!
interface GigabitEthernet0/1
 description LAB-UPLINK-TO-SERVER
 ip dhcp snooping trust
 ip arp inspection trust
!
interface GigabitEthernet0/2
 description LAB-ACCESS-PORT
 spanning-tree portfast
```

Purpose: enable DHCP snooping and DAI on VLAN 10, validate ARP fields, and trust only the uplink. Privileges: privileged configuration mode. Warn: incorrect trust settings can block all ARP on the VLAN and isolate users; take a backup and know the rollback (`no ip arp inspection vlan 10`). Verify with `show ip arp inspection` and `show ip dhcp snooping binding`, and confirm that a lab client can still reach its gateway.

## 10. Engineering depth and current practice

ARP is inherently stateless and unauthenticated, so host-side fixes are limited. The effective control point is the switch, which sees every frame and can validate ARP against the DHCP binding table. DAI has limitations: it depends on accurate bindings, and static hosts need manual entries. Encryption reduces the value of interception but not the ability to deny service. In IPv6, ARP is replaced by Neighbor Discovery, which has its own authentication extension (SEND) and its own attack surface ([[IPv6-Neighbor-Discovery-Attacks]]). The lasting lesson is that trust at Layer 2 must be enforced by infrastructure, not assumed from endpoints.

## 11. Related notes

- [[ARP-Spoofing]], [[ARP-Poisoning]] — the dedicated deep dives.
- [[MAC-Spoofing]], [[MAC-Flooding]], [[Switch-Table-Attacks]] — related Layer 2 attacks.
- [[DHCP-Attacks]] — source of the binding table used by DAI.
- [[Man-in-the-Middle-Attacks]], [[Packet-Sniffing]] — attack goals.
- [[ARP]] — fundamentals domain background.

## References

- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — IETF, 1982. Accessed 2026-11-23.
- [RFC 5227: IPv4 Address Conflict Detection](https://www.rfc-editor.org/rfc/rfc5227) — IETF, 2008. Accessed 2026-11-23.
- [Cisco: Dynamic ARP Inspection configuration documentation](https://www.cisco.com/) — Cisco Systems, current. Accessed 2026-11-23.
- [Cisco IOS Security Configuration Guide](https://www.cisco.com/) — Cisco Systems, current. Accessed 2026-11-23.
- [MITRE ATT&CK: Man-in-the-Middle, T1557](https://attack.mitre.org/techniques/T1557/) — MITRE, current. Accessed 2026-11-23.
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, 2009. Accessed 2026-11-23.
