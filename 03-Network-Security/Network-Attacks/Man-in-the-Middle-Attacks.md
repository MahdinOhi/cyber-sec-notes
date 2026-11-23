---
title: Man-in-the-Middle Attacks
aliases:
  - Man-in-the-Middle Attack
  - MITM
  - Adversary-in-the-Middle
tags:
  - network-security
  - man-in-the-middle
  - interception
  - spoofing
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Man-in-the-Middle Attacks

> [!info]+ Key idea
>
> A man-in-the-middle (MITM) attack places the attacker secretly in the path between two communicating parties, so that they can read, modify, or inject traffic while both sides believe they are talking directly. It is a goal rather than one technique: ARP poisoning, DNS spoofing, rogue access points, and proxy tools are common ways to achieve it.

> [!warning]+ Authorized use only and access-affecting
>
> MITM exercises redirect real traffic and can break connectivity. Perform them only between isolated VMs you own on a host-only network (for example `192.168.56.0/24`). Never intercept third-party traffic. Snapshot the VMs, keep forwarding under control, and complete the cleanup steps.

## What a man-in-the-middle attack is

In a normal conversation, two parties exchange messages directly. In a MITM attack, an attacker inserts themselves between them: Alice sends to the attacker, who forwards to Bob, and vice versa. If the attacker simply relays, the conversation continues normally but is observed. If the attacker modifies messages, either party can be deceived.

MITM attacks target two properties:

- Confidentiality: the attacker reads data that should be private.
- Integrity: the attacker changes data in transit.

The attacker also exploits the fact that many protocols trust the network path rather than authenticating the endpoint cryptographically.

## Prerequisites

- [[ARP-Spoofing]] and [[ARP-Poisoning]] for local redirection.
- [[IP-Spoofing]] and [[MAC-Spoofing]] for identity forgery.
- [[Packet-Sniffing]] for capturing relayed traffic.
- [[DNS-Spoofing]] for name-resolution redirection.
- TCP, TLS, and the idea of certificates, from [[TCP]] and [[TLS]].
- [[Session-Hijacking]] for taking over authenticated sessions.

## Network layers and techniques

MITM can occur at different layers:

- Layer 2: ARP poisoning or MAC spoofing on a shared segment (see [[ARP-Spoofing]]).
- Layer 3: rogue router or routing-protocol manipulation (see [[Routing-Protocol-Attacks]] in the plan).
- Layer 7: DNS spoofing, rogue proxies, or malicious browser extensions.

This note focuses on the common network-level path: ARP poisoning to redirect traffic, IP forwarding to relay it, and sniffing or proxying to inspect it.

### Relevant packet fields

MITM uses the headers of the protocols it abuses. The ARP fields used to redirect local traffic are listed in [[ARP-Spoofing]]. The IP header (RFC 791) is relevant because during relaying the attacker forwards packets without altering the source and destination addresses. When a proxy terminates connections, it creates new TCP connections, so the TCP ports may change.

| Technique | Layer | Header field abused | Result |
|---|---|---|---|
| ARP poisoning | 2 | ARP sender protocol/hardware address | Victim sends frames to attacker's MAC |
| DNS spoofing | 7 | DNS answer RDATA | Victim connects to attacker's IP |
| Rogue DHCP | 2/3/7 | DHCP options (gateway, DNS) | Victim routes through attacker |
| Proxy MITM | 7 | TCP connection endpoints | Attacker terminates and re-originates sessions |

## Communication flow

The diagram shows a classic ARP-based MITM with relaying.

```mermaid
sequenceDiagram
    participant Victim as "Lab victim 192.168.56.10"
    participant Attacker as "Lab attacker 192.168.56.20"
    participant GW as "Lab gateway 192.168.56.1"
    participant Server as "Lab server 10.0.0.10"
    Note over Victim,Attacker: "Redirection via ARP poisoning"
    Attacker->>Victim: "ARP reply: gateway is at attacker MAC"
    Attacker->>GW: "ARP reply: victim is at attacker MAC"
    Note over Victim,Server: "Intercepted exchange"
    Victim->>Attacker: "Packet to server (dst MAC = attacker)"
    Attacker->>Attacker: "Sniff / modify / log"
    Attacker->>GW: "Forward original packet"
    GW->>Server: "Packet delivered"
    Server-->>GW: "Reply"
    GW-->>Attacker: "Reply forwarded through attacker"
    Attacker->>Attacker: "Sniff / modify / log again"
    Attacker-->>Victim: "Reply relayed to victim"
```

Both directions pass through the attacker. Because the attacker enables IP forwarding, the victim's connections keep working, which makes the attack hard to notice. Without forwarding, the victim simply loses connectivity, which is a denial of service rather than a stealthy MITM.

## Normal versus abnormal flow

Normal flow: frames between two hosts carry the source and destination MACs of those hosts. Abnormal flow: frames carry a MAC that does not correspond to the IP's legitimate owner, or a host sees the same TCP conversation from two different paths. Other signals include unexpected certificate warnings (when a TLS proxy substitutes certificates) and DNS answers pointing to unfamiliar IPs.

## Attack mechanism

A full MITM usually combines several steps:

1. Position: use ARP poisoning ([[ARP-Spoofing]]), DNS spoofing ([[DNS-Spoofing]]), rogue DHCP ([[Rogue-DHCP-Server]]), or a rogue access point (Module 4) to get into the path.
2. Relay: enable IP forwarding so packets continue to their real destination.
3. Intercept: capture traffic with [[Packet-Sniffing]] tools, or run a transparent proxy that terminates and re-originates connections.
4. Exploit: steal cleartext credentials, capture session cookies, inject content, or downgrade encryption.
5. Cover: keep the relay stable so neither side notices.

For TLS-protected traffic, simple sniffing only reveals metadata unless the attacker can substitute a certificate the victim trusts (for example a lab CA installed on the victim) or exploit a misconfiguration. This is why TLS is a primary MITM defense.

## Security weakness and root cause

The underlying weakness is missing authentication of the communication path and, in older protocols, of the endpoint itself. ARP has no authentication (RFC 826); DNS answers are often accepted without validation (RFC 1035-era behaviour); DHCP has no built-in authentication in its basic form (RFC 2131). When endpoints trust these protocols, an attacker who controls a position on the path can impersonate them. Cryptographic authentication (TLS certificates, DNSSEC, 802.1X, IPsec) closes the gap by proving identity independent of the path.

## Impact

- Confidentiality loss: cleartext protocols expose passwords, emails, and files (see [[Password-Sniffing]]).
- Integrity loss: injected content can deliver malware or alter transactions.
- Authentication bypass: captured session cookies can be replayed ([[Session-Hijacking]]).
- Availability loss: if the relay fails, connectivity breaks.
- Compliance and trust damage: undetected interception undermines the confidentiality and integrity guarantees a network is supposed to provide.

## Detection methods

- ARP anomalies: unsolicited replies, IP-to-MAC changes, duplicate MACs.
- Unexpected certificate handshakes or certificate warnings from clients.
- DNS answers pointing to unfamiliar IPs, or TTLs that change unexpectedly.
- Traffic taking an unexpected path (revealed by traceroute or flow data).
- Hosts acting as both endpoint and forwarder (a workstation sending packets with its MAC as the next hop for many destinations).
- IDS signatures for known MITM tools and proxy behaviour.

Lab capture filters:

```bash
# See ARP redirection while it happens
sudo tcpdump -i eth0 -n -e arp

# Find packets whose Ethernet source MAC does not match the IP owner
sudo tcpdump -i eth0 -n -e 'ip and ether host 02:00:00:00:00:aa'
```

Wireshark display filters: `arp.opcode == 2` for forged replies, `ip.src == 192.168.56.10` to follow the victim's IP, and `tls` to inspect certificate exchanges. The "Follow TCP Stream" feature shows whether content is cleartext.

## Prevention and mitigation

- Encryption everywhere: TLS for web traffic, secure DNS, VPNs or IPsec across untrusted segments.
- Certificate validation and public-key pinning where appropriate; never ignore certificate warnings.
- Dynamic ARP Inspection and DHCP snooping at layer 2 (see [[ARP-Spoofing]]; DHCP snooping is covered as a defense concept in Module 3).
- DNSSEC where supported to authenticate DNS answers (see [[Secure-DNS]] in Module 3).
- 802.1X network access control and switch port security to keep unauthorized devices off the segment.
- Segmentation and private VLANs to reduce shared broadcast domains.
- Monitoring for path anomalies and ARP/DNS irregularities.

## Authorized lab example

Victim `192.168.56.10`, attacker `192.168.56.20`, gateway `192.168.56.1`, Ubuntu 24.04 with `arpspoof` and `tcpdump` available.

```bash
# 1) Enable forwarding on the attacker so the victim keeps working
sudo sysctl -w net.ipv4.ip_forward=1

# 2) Poison both directions (two terminals)
sudo arpspoof -i eth0 -t 192.168.56.10 192.168.56.1
sudo arpspoof -i eth0 -t 192.168.56.1 192.168.56.10

# 3) Capture relayed cleartext traffic (third terminal)
sudo tcpdump -i eth0 -n -A 'tcp port 80 or tcp port 23'

# 4) Cleanup: stop poisoning, disable forwarding, flush caches
sudo sysctl -w net.ipv4.ip_forward=0
sudo ip -s -s neigh flush all
```

Purpose and flags: the `arpspoof` sessions install false mappings in victim and gateway caches (see [[ARP-Spoofing]] for packet details). `ip_forward=1` lets the attacker route packets onward. `tcpdump -A` prints ASCII so cleartext protocols are readable. The `-t` option of arpspoof targets a specific host; the final argument is the IP being impersonated.

Expected output (illustrative): the capture shows HTTP requests and responses passing through the attacker. For HTTPS, only the TLS handshake and encrypted records are visible, illustrating the value of encryption. Errors: "Operation not permitted" means use `sudo`; if the victim loses connectivity, forwarding was not enabled or the poisoned entries were not maintained.

Verification: on the victim, use a browser over plain HTTP to a lab server and confirm the page still loads (relay works) while the attacker's tcpdump shows the content. After cleanup, confirm ARP caches return to the legitimate gateway MAC and connectivity remains.

## Limitations and misconceptions

- MITM is an outcome, not one tool; the positioning method matters more than the sniffing tool.
- Strong TLS with validated certificates defeats passive interception; attacks then require certificate misuse or endpoint compromise.
- Switched networks limit simple sniffing, which is why ARP/DNS redirection is used.
- Modern browsers and OSes warn about certificate and DNS anomalies, so stealth is decreasing.
- Wireless MITM (evil twin, rogue AP) is covered in Module 4 and uses different frames.

## Relationship to the rest of this module

MITM builds on [[ARP-Spoofing]], [[ARP-Poisoning]], [[DNS-Spoofing]], [[Rogue-DHCP-Server]], [[Packet-Sniffing]], and [[Session-Hijacking]]. Defenses are detailed in Module 3 (for example [[NAC-Implementation]] and [[Secure-DNS]]).

## References

- [MITRE ATT&CK: Adversary-in-the-Middle (T1557)](https://attack.mitre.org/techniques/T1557/) — MITRE, current. Accessed 2026-11-23.
- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — IETF, 1982. Accessed 2026-11-23.
- [RFC 2131: Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131) — IETF, 1997. Accessed 2026-11-23.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-23.
- [Cisco: Dynamic ARP Inspection configuration guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3560/software/release/15-0_2_se/configuration/guide/scg3560/swdynarp.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
