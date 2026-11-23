---
title: DNS Spoofing
aliases:
  - DNS Spoofing
  - DNS Answer Forgery
  - DNS Redirection
tags:
  - network-security
  - spoofing
  - dns
  - man-in-the-middle
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# DNS Spoofing

> [!info]+ Key idea
>
> DNS spoofing is the forging of DNS replies so that a victim resolves a name to an attacker-chosen IP address. The victim believes it is connecting to a trusted name, but the traffic goes to the attacker, enabling credential capture, content injection, or further man-in-the-middle attacks.

> [!warning]+ Authorized use only and access-affecting
>
> Spoof DNS only in an isolated lab you own (`192.168.56.0/24`). The technique usually requires intercepting the victim's DNS queries, for example via [[ARP-Spoofing]], so it can disrupt name resolution. Snapshot the VMs, use lab-only names, and restore caches and ARP state during cleanup.

## What DNS spoofing is

Normally, when a host wants to reach a name such as `www.lab.example.internal`, it sends a DNS query and receives an answer containing the correct IP. In DNS spoofing, an attacker sends a forged answer with a different IP before the legitimate answer arrives. If the victim accepts the forged answer, it caches the false mapping and connects to the attacker's machine.

There are two closely related but distinct attacks:

- DNS spoofing: forging replies to a victim's queries, usually by an on-path attacker (this note).
- DNS cache poisoning: corrupting the cache of a recursive resolver so many users receive the false answer ([[DNS-Cache-Poisoning]]).

## Prerequisites

- DNS resolution and record types, from [[DNS]].
- [[ARP-Spoofing]] to become an on-path attacker on a local network.
- [[Packet-Sniffing]] to observe queries.
- [[Man-in-the-Middle-Attacks]] for the redirection concept.
- UDP basics, from [[UDP]], because DNS queries normally use UDP port 53.

## Network layer and protocol

DNS is an application-layer protocol that normally uses UDP port 53 for queries and replies. A forged DNS reply is a UDP packet whose source appears to be the legitimate DNS server but whose answer section contains the attacker's IP.

### DNS message header (RFC 1035)

| Field | Size (bits) | Meaning | Attacker's concern |
|---|---|---|---|
| ID | 16 | Transaction ID matching query to reply | Must guess or copy the query's ID |
| Flags | 16 | QR, Opcode, AA, TC, RD, RA, Z, RCODE | Set QR=1 (reply), often AA=1 |
| QDCOUNT | 16 | Number of questions | Mirrors the query |
| ANCOUNT | 16 | Number of answer records | At least one forged answer |
| NSCOUNT | 16 | Number of authority records | May contain extra forged data |
| ARCOUNT | 16 | Number of additional records | May contain extra forged data |

Each resource record contains NAME, TYPE, CLASS, TTL, RDLENGTH, and RDATA. In an A-record forgery, RDATA is a four-byte IPv4 address chosen by the attacker. The TTL controls how long the victim caches the false answer.

## Communication flow

```mermaid
sequenceDiagram
    participant Victim as "Lab victim 192.168.56.10"
    participant Attacker as "Lab attacker 192.168.56.20"
    participant DNS as "Lab DNS server 192.168.56.53"
    Note over Victim,Attacker: "Become on-path via ARP poisoning"
    Attacker->>Victim: "Forged ARP reply (gateway/DNS at attacker MAC)"
    Note over Victim,DNS: "Normal query (intercepted)"
    Victim->>Attacker: "DNS query: A www.lab.example.internal, ID=0x1234"
    Attacker->>DNS: "Observe legitimate query ID, then race"
    Attacker-->>Victim: "Forged reply: ID=0x1234, answer=192.168.56.20"
    DNS-->>Victim: "Legitimate reply (may arrive too late)"
    Victim->>Attacker: "HTTP connection to forged IP 192.168.56.20"
```

The diagram shows the race. Because the attacker is on-path, they can read the victim's query and learn the transaction ID, then craft a matching forged reply. If it arrives first, the victim accepts it. The legitimate reply may still arrive but is discarded or ignored because the transaction is already complete.

## Normal versus abnormal flow

Normal DNS replies come from the configured server's IP and MAC, carry the query's ID, and contain plausible answers. Abnormal signs:

- A DNS reply whose Ethernet source MAC is not the DNS server's.
- Two replies for the same query with different answers.
- Answers with very long TTLs for names that normally have short ones.
- Name resolutions pointing to unexpected IPs on the lab subnet.

## Attack mechanism

On a local network the typical sequence is:

1. Become on-path using ARP poisoning ([[ARP-Spoofing]]) or a rogue DHCP server ([[Rogue-DHCP-Server]]).
2. Sniff DNS queries (UDP port 53) and read the transaction ID and question.
3. Build a forged reply with the same ID, QR bit set, and an answer pointing to the attacker's IP.
4. Send it to the victim before the legitimate server responds.
5. Optionally keep poisoning so the false entry stays cached, and run a fake service at the forged IP.

Tools in a lab include `dnsspoof` (from dsniff), `ettercap`, `bettercap`, or a Scapy script. The core work is crafting the DNS header and answer fields correctly.

## Security weakness and root cause

Traditional DNS (RFC 1035-era behaviour) does not cryptographically authenticate replies. It relies on the transaction ID and the expectation that replies come from the server's IP. An on-path attacker can observe the ID and forge a reply; even off-path attackers can guess IDs if randomness is weak. DNSSEC was created to add signed answers, but it is not universally deployed, so spoofing remains feasible where validation is absent.

## Impact

- Redirection of victims to attacker-controlled servers for credential phishing.
- Content injection and malware delivery on cleartext HTTP.
- Disruption of name resolution if forged answers point to dead addresses.
- Enablement of broader MITM attacks against services that trust names.
- Erosion of trust in DNS as a naming infrastructure.

## Detection methods

- Detect ARP anomalies that indicate an on-path position (see [[ARP-Spoofing]]).
- Monitor for two different answers to the same DNS query (duplicate responses).
- Validate that DNS replies arrive from the expected server IP and MAC.
- Alert on sudden changes in A records for important names or unusual TTLs.
- Endpoint detection of unexpected certificate names when a resolved name leads to HTTPS.
- Use DNSSEC validation where available so forged answers are rejected.

Lab capture filters:

```bash
# Capture DNS queries and replies on the lab interface
sudo tcpdump -i eth0 -n 'port 53'

# Show DNS replies only (QR bit set in the flags byte)
sudo tcpdump -i eth0 -n 'udp port 53 and udp[8] & 0x80 != 0'
```

Wireshark display filters: `dns` for all DNS traffic, `dns.flags.response == 1` for replies, and `dns.a == 192.168.56.20` to spot a forged answer pointing at the attacker. Compare the Ethernet source MAC of replies with the legitimate server's MAC.

## Prevention and mitigation

- Deploy DNSSEC validation so forged answers fail verification where supported.
- Use encrypted DNS (DNS over HTTPS or DNS over TLS) to prevent on-path observation and injection (see [[Secure-DNS]] and [[DNS-over-HTTPS]] in Module 3).
- Enable Dynamic ARP Inspection and DHCP snooping to prevent the on-path positioning.
- Use source-port randomization and 0x20 encoding on resolvers for off-path resistance (see [[DNS-Cache-Poisoning]]).
- Keep local DNS caches small and flush them after an incident.
- Monitor DNS traffic for duplicate or inconsistent answers.

## Authorized lab example

Victim `192.168.56.10`, attacker `192.168.56.20`, lab DNS server `192.168.56.53`, Ubuntu 24.04 with `dnsspoof` and `tcpdump`.

```bash
# 1) Become on-path (two terminals, see ARP-Spoofing)
sudo arpspoof -i eth0 -t 192.168.56.10 192.168.56.53

# 2) Observe DNS queries and their transaction IDs
sudo tcpdump -i eth0 -n 'udp port 53'

# 3) Run dnsspoof with a lab hosts file mapping a name to the attacker IP
#    /etc/lab-hosts contains: 192.168.56.20 www.lab.example.internal
sudo dnsspoof -i eth0 -f /etc/lab-hosts

# 4) On the victim, resolve the name and see the forged answer
nslookup www.lab.example.internal 192.168.56.53

# 5) Cleanup: stop poisoning, flush DNS and ARP caches on the victim
sudo sysctl -w net.ipv4.ip_forward=0
sudo ip -s -s neigh flush all
```

Purpose and flags: `arpspoof` redirects the victim's DNS traffic through the attacker. `tcpdump` shows the query ID. `dnsspoof -i` selects the interface and `-f` supplies a hosts-format file mapping names to IPs; the tool answers matching queries with forged replies. `nslookup` queries the lab DNS server directly. Cleanup stops the redirection and flushes stale caches.

Expected output (illustrative): `nslookup` on the victim returns `Address: 192.168.56.20` for the lab name, and tcpdump shows both the real and forged replies. Errors: "dnsspoof: command not found" means install `dsniff`; "libnet_open_raw_sock failed" means root privileges are missing; if the legitimate reply wins the race, repeat the poisoning or slow the server in the lab.

Verification: flush the victim's DNS cache between attempts (`sudo resolvectl flush-caches` on systemd systems) and confirm the forged answer reappears only while poisoning is active.

## Limitations and misconceptions

- DNS spoofing needs on-path access or guessable transaction IDs; modern resolvers use random IDs and source ports.
- HTTPS with valid certificates limits the damage of redirection: the victim sees a certificate mismatch.
- Cached answers persist, so an attack can outlive the packet injection.
- DNS spoofing differs from [[DNS-Cache-Poisoning]], which targets the resolver's cache for many users.

## Relationship to the rest of this module

DNS spoofing builds on [[ARP-Spoofing]] and [[Packet-Sniffing]] and is a key enabler of [[Man-in-the-Middle-Attacks]] and [[Session-Hijacking]]. Compare with [[DNS-Cache-Poisoning]] and the protocol-level [[DNS-Attacks]] note in the plan.

## References

- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-23.
- [RFC 5452: Measures for Making DNS More Resilient against Forged Answers](https://www.rfc-editor.org/rfc/rfc5452) — IETF, 2009. Accessed 2026-11-23.
- [MITRE ATT&CK: Adversary-in-the-Middle (T1557)](https://attack.mitre.org/techniques/T1557/) — MITRE, current. Accessed 2026-11-23.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, version 7.9x. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: DNS](https://www.wireshark.org/docs/dfref/d/dns.html) — Wireshark, current. Accessed 2026-11-23.
- [Cisco: Dynamic ARP Inspection configuration guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3560/software/release/15-0_2_se/configuration/guide/scg3560/swdynarp.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
