---
title: Confidentiality, Integrity and Availability at the Network Layer
aliases:
  - CIA at the Network Layer
  - Network CIA
tags:
  - network-security
  - fundamentals
  - objectives
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Confidentiality, Integrity and Availability at the Network Layer

> [!info]+ Key idea
>
> Confidentiality on a network means limiting who can read traffic and metadata; integrity means detecting any change to packets or control information; availability means the paths and services keep working. Each goal has its own mechanisms, its own attacks, and its own measurements.

## Applying the familiar triad to packets

The host-security treatment of these goals lives in the companion notes [[Confidentiality]], [[Integrity]], and [[Availability]]. On a network the same words describe different objects. The "data" is not only a file on disk but a stream of packets crossing links owned and operated by other parties, through devices that make decisions on behalf of the sender. A student should therefore ask, for each packet: who can see it, who can change it, and can it still be delivered.

> [!note+] Metadata is data too
>
> Even when the payload is encrypted, source and destination addresses, packet sizes, timing, and DNS queries can reveal sensitive facts. A request to a particular domain name at 03:00 is informative without reading a single byte of the request body. This is why confidentiality on a network covers traffic analysis, not just encryption.

## Confidentiality

### What it means on a wire

Confidentiality requires that only authorised parties can read the information carried by the network. Three separate exposures must be considered:

- The payload: the application data, such as a web page, file, or message.
- The headers: addresses and ports that reveal communicating parties and services.
- The existence of the flow: timing and volume that reveal activity even if contents are hidden.

### Mechanisms

| Mechanism | Layer | Protects | Limitation |
|---|---|---|---|
| TLS ([[TLS]]) | Transport/application | Application payload and most headers inside the tunnel | DNS name may still be visible unless encrypted; endpoints must be authenticated |
| IPsec (Module 3 [[IPsec]]) | Network | Payload, and in tunnel mode the original headers | Requires key management; NAT traversal can complicate deployment |
| WPA3 / enterprise Wi-Fi (Module 4) | Link/radio | Wireless frames over the air | Does not protect traffic beyond the access point |
| Segmentation and VLANs ([[Network-Segmentation]]) | Link/network | Limits who is on the same observation domain | Does not encrypt; a compromised device on the VLAN still sees local traffic |
| Physical control | Physical | Limits access to cable and fibre | Cannot protect traffic crossing shared provider networks |

### Attacks that defeat it

Passive sniffing is the simplest: a device on a shared segment or a switch port configured for monitoring captures copies of frames. Module 2's [[Packet-Sniffing]] develops this at packet level. A more powerful position is on-path, where traffic actually passes through the attacker's device, as in [[Man-in-the-Middle-Attacks]] or ARP-based redirection. Weak or deprecated cryptography is a third route: if a protocol negotiates an old cipher or fails to validate a certificate, an observer may recover plaintext.

### What TLS actually hides

The table shows which common fields remain visible to an observer when an application uses TLS. This is why "we use HTTPS" is not a complete confidentiality answer.

| Field | Visible on the wire with TLS? | Reason |
|---|---|---|
| Destination IP address | Yes | Needed for routing at Layer 3 |
| Destination port (typically 443) | Yes | Needed for transport demultiplexing |
| Source IP and port | Yes | Needed for the return path |
| Server name in TLS Client Hello | Often yes (SNI) in TLS 1.2 and much TLS 1.3 traffic | Sent unless encrypted client hello is used |
| HTTP URL path, headers, body | No | Inside the encrypted record |
| DNS query name | Often yes unless DoT or DoH is used | Separate protocol |
| Packet sizes and timing | Yes | Metadata remains observable |

### Small office confidentiality example

In the accounting office, guest Wi-Fi is isolated in VLAN 20 so guests cannot observe staff frames, and the NAS uses TLS for its web interface. If the guest SSID were bridged into VLAN 10, a guest could run a capture and see ARP and other broadcast traffic, and could attempt to reach the NAS directly. The design statement "guest traffic is separate" must be verified with `show vlan brief` and a test capture from a guest device.

### Enterprise confidentiality example

An enterprise adds IPsec between sites, TLS everywhere internally (not only at the edge), encrypted DNS for sensitive clients, and strict controls on SPAN sessions. A monitoring sensor that receives a copy of all payment-zone traffic in plaintext would undermine the confidentiality objective even though it improves detection. The resolution is to place sensors where encrypted traffic can still be analysed through metadata, or to decrypt deliberately at a controlled point with strong access controls.

## Integrity

### What it means on a wire

Integrity requires that packets arrive as sent and that the information used to route them has not been tampered with. The second part is often more dangerous than the first: changing a DNS answer or an ARP mapping redirects traffic without touching the payload at all. The system-side equivalent is [[Integrity]], but the network adds control-plane targets.

### Control-plane integrity targets

- ARP caches, which map IP addresses to MAC addresses on a local link ([[ARP]]).
- DHCP state, including which server is authoritative and which gateway clients use ([[DHCP]]).
- DNS records and resolver configuration ([[DNS]]).
- Routing tables and protocol adjacencies ([[Routing-Tables]], [[OSPF]], [[BGP]]).
- Switch MAC address tables ([[MAC-Addressing]], [[Switch]]).

A change to any of these can cause traffic to be delivered to the wrong place, which is a confidentiality failure as well as an integrity failure. This is why Module 2 covers ARP spoofing, rogue DHCP, and routing attacks before defences.

### Mechanisms

Cryptographic authentication is the strongest mechanism: TLS record authentication, IPsec authentication, DNSSEC for DNS data, and routing protocol authentication (MD5 or HMAC-based depending on the protocol and version). Operational mechanisms include Dynamic ARP Inspection, DHCP snooping, port security, configuration baselines, and change control. Their implementation belongs to Module 3; their purpose here is to make unauthorised modification detectable or impossible.

### Detection

Integrity failures often appear as anomalies rather than obvious corruption: ARP mappings changing frequently, a sudden new default gateway, DNS answers pointing to unexpected addresses, routing adjacencies with unknown neighbours, or TCP sessions with invalid checksums. [[Network-Monitoring]] explains how to collect the evidence, and [[Network-Security-Assessment]] explains how to audit configuration against a baseline.

## Availability

### What it means on a wire

Availability requires that authorised traffic reaches its destination with acceptable loss, latency, and capacity. It involves every device on the path and every shared resource: link bandwidth, switch and router forwarding capacity, firewall session tables, DNS resolvers, and authentication servers. An outage in any one of these can make a correctly configured network unusable.

### Mechanisms

Redundancy is the primary tool: multiple links, dual routers, diverse internet providers, and clustered firewalls. Rate limiting and quality of service protect critical traffic during congestion. Session limits and SYN cookies protect stateful devices from exhaustion. Monitoring and capacity planning identify growth before it causes failure. See [[Bandwidth-Throughput-Latency-and-Jitter]] for the underlying measures and [[Network-Security-Controls]] for corrective controls.

### Attacks that defeat it

Volumetric floods consume bandwidth; protocol attacks consume connection tables; application-layer attacks consume server resources. Module 2 covers [[SYN-Flood]], [[UDP-Flood]], [[ICMP-Flood]], and [[Reflection-Attacks]]. A cheaper local failure is a loop, a broadcast storm, or a misconfigured route that blackholes traffic. Availability is therefore also a configuration-quality problem, not only an attack problem.

### Measuring the three goals

| Goal | Example metric | Collection source |
|---|---|---|
| Confidentiality | Share of internal flows using authenticated encryption | Flow records, TLS handshake metadata, audit |
| Integrity | Number of unauthorised configuration changes; ARP anomaly count | Configuration audit, IDS alerts, DHCP snooping logs |
| Availability | Uptime, packet loss, latency, session-table utilisation, time to restore | Device counters, SNMP, synthetic probes, flow records |

## Commands for objective verification

On a Linux lab host, interface counters give a quick availability picture:

```bash
ip -s link show dev eth0
```

Purpose: show per-interface statistics including received and transmitted packets, bytes, errors, and dropped packets. Privileges: a normal user can read these counters. Expected output is a two-block RX/TX summary; exact formatting depends on iproute2 version. Rising error or drop counts suggest physical problems, congestion, or driver issues. No configuration is changed, so no rollback is needed. Verify by comparing counters before and after a controlled test flow.

On Cisco IOS 15.x, interface error counters serve the same role:

```cisco
show interfaces GigabitEthernet0/1 counters errors
```

This is read-only. It lists CRC errors, collisions, drops, and other interface-level faults. A common error is interpreting a clean counter on one interface as proof of a healthy path; check every hop. Illustrative output varies by platform and version.

To confirm that a sensitive service is not listening on all interfaces on a Windows host:

```powershell
Get-NetTCPConnection -LocalPort 445 -State Listen
```

If the local address is `0.0.0.0` or `::`, the service accepts connections on every interface; a network control may be needed to limit exposure. If it is `127.0.0.1`, exposure is limited to the host. Full parameter documentation is in the Microsoft reference.

> [!warning+] Access-affecting changes
>
> Disabling a port, changing a VLAN, or adding a firewall rule to stop a flood can also remove legitimate access. In the lab, record the current configuration, apply one change at a time, and keep a rollback command ready. Never test these changes on a network shared with others.

## Design versus implementation for the triad

A design can state all three goals clearly and still fail. For example, the design may say "payment traffic is encrypted and only the payment server is reachable". The implementation may use an old TLS version with a weak cipher (confidentiality gap), accept an unsigned ARP reply from any port (integrity gap), and place the payment server behind a single firewall with no session limit (availability gap). Each gap is visible only in configuration or traffic, not in the design document. [[Network-Security-Assessment]] provides the method for checking both.

Conversely, an excellent implementation cannot compensate for a design that routes every guest packet through the internal core, because the architecture places the observation point and the trust boundary in the wrong location. This is the central lesson of [[Network-Security-Architecture]].

## References

- "Internet Protocol" (RFC 791) — IETF, 1981. https://www.rfc-editor.org/rfc/rfc791. Accessed 2026-11-23.
- "The Transport Layer Security (TLS) Protocol Version 1.3" (RFC 8446) — IETF, 2018. https://www.rfc-editor.org/rfc/rfc8446. Accessed 2026-11-23.
- "Security Architecture for the Internet Protocol" (RFC 4301) — IETF, 2005. https://www.rfc-editor.org/rfc/rfc4301. Accessed 2026-11-23.
- "ip-route(8) and ip-link(8) Linux manual pages" — man-pages project, current. https://man7.org/linux/man-pages/man8/ip-link.8.html. Accessed 2026-11-23.
- "Get-NetTCPConnection (NetTCPIP)" — Microsoft, PowerShell reference, updated 2025. https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection. Accessed 2026-11-23.
- "Guide to Intrusion Detection and Prevention Systems" (SP 800-94) — NIST, 2007. https://doi.org/10.6028/NIST.SP.800-94. Accessed 2026-11-23.
