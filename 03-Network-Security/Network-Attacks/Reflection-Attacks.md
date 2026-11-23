---
title: Reflection Attacks
aliases:
  - Reflection Attacks
  - Reflected Denial of Service
  - Spoofed-Source Reflection
tags:
  - network-security
  - denial-of-service
  - spoofing
  - reflection
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Reflection Attacks

> [!info]+ Key idea
>
> In a reflection attack, an attacker sends requests to third-party servers while forging the victim's IP address as the source. The servers reply to the victim, so the attack traffic arrives as apparently legitimate responses from many innocent reflectors, hiding the attacker and complicating filtering.

> [!warning]+ Authorized use only
>
> Never use reflectors on the public internet. Demonstrate reflection only with lab servers you own (`192.168.56.0/24`) and packets addressed only to your own lab victim. Forging source addresses outside your lab is unauthorized and is filtered by responsible providers.

## What a reflection attack is

A reflection attack uses IP spoofing ([[IP-Spoofing]]) to turn ordinary request/response protocols into attack traffic. The attacker sends a request to a reflector (for example a DNS, NTP, or HTTP server) with the source IP field set to the victim's address. The reflector, following the protocol, sends its response to the victim.

The victim receives unsolicited responses from many sources. Because the responses come from real servers and look like normal protocol traffic, simple source-based blocking is ineffective.

When each response is larger than the request, the attack also amplifies; that special case is [[Amplification-Attacks]].

## Prerequisites

- IP spoofing, from [[IP-Spoofing]].
- UDP and TCP basics, from [[UDP]] and [[TCP]].
- DNS queries and replies, from [[DNS]].
- [[UDP-Flood]] and [[ICMP-Flood]] for the direct-flood baseline.
- BCP 38 ingress filtering concepts (RFC 3704).

## Network layer and protocol

Reflection works at layers 3 and 4, using protocols that reply to a source address. Common reflectors include:

| Protocol | Transport | Typical port | Request | Response |
|---|---|---|---|---|
| DNS | UDP | 53 | Query (for example A or ANY) | Answer record(s) |
| NTP | UDP | 123 | Time request / monlist (legacy) | Time data / server list |
| SSDP | UDP | 1900 | Discovery request | Device description |
| ICMP echo | IP protocol 1 | none | Echo request | Echo reply |
| HTTP | TCP | 80 | GET request | Web page |

The key field is the IP Source Address (RFC 791). The attacker replaces it with the victim's address; the reflector replies to that address.

### IP header fields in reflection

| Field | Size (bits) | Normal | In reflection |
|---|---|---|---|
| Source Address | 32 | Attacker's IP | Victim's IP (forged) |
| Destination Address | 32 | Reflector's IP | Reflector's IP |
| Protocol | 8 | 6 TCP, 17 UDP, 1 ICMP | Same as normal |
| Header Checksum | 16 | Computed | Recomputed after forging source |

## Communication flow

```mermaid
sequenceDiagram
    participant Attacker as "Lab attacker 192.168.56.20"
    participant Reflector1 as "Lab DNS server 192.168.56.53"
    participant Reflector2 as "Lab NTP/echo server 192.168.56.54"
    participant Victim as "Lab victim 192.168.56.10"
    Attacker->>Reflector1: "DNS query, SRC=192.168.56.10 (forged)"
    Attacker->>Reflector2: "NTP/echo request, SRC=192.168.56.10 (forged)"
    Reflector1-->>Victim: "DNS response (unsolicited)"
    Reflector2-->>Victim: "Response (unsolicited)"
    Note over Victim: "Traffic arrives from many legitimate servers"
    Note over Attacker: "Real source hidden behind reflectors"
```

The diagram shows why reflection is attractive: the victim sees responses from legitimate servers, not from the attacker. The attacker's own IP never appears in the attack traffic reaching the victim.

## Normal versus abnormal flow

Normal: a client sends a request and receives a reply from the same server; the client has a record of making the request. Abnormal: a host receives many responses to requests it never sent, from servers it may never have contacted, often with a common victim source address pattern visible at the reflectors.

## Attack mechanism

1. Select reflectors that will answer requests without authentication (open DNS resolvers, legacy NTP, SSDP devices).
2. Forge the victim's IP as the source address in requests to those reflectors.
3. The reflectors reply to the victim, consuming its bandwidth and CPU.
4. Maintain a high request rate across many reflectors to overwhelm the victim.

For TCP-based services, reflection is harder because the three-way handshake requires the victim to complete the connection, but SYN-ACK floods against a forged source are possible (a form of reflection). UDP services are the common choice because they need no handshake.

## Security weakness and root cause

Two weaknesses combine:

- IP spoofing: source addresses are not authenticated (RFC 791), so attackers can forge them. BCP 38 (RFC 3704) fixes this at network edges but is not universally deployed.
- Open or misconfigured services: servers that answer anyone (open resolvers, NTP monlist) become willing reflectors.

## Impact

- Availability: the victim's link and CPU are consumed by unsolicited responses.
- Attribution difficulty: traffic comes from many legitimate servers, not the attacker.
- Collateral load on reflectors, which also spend resources answering.
- Filtering challenges: blocking legitimate servers can break other services.

## Detection methods

- At the victim: detect unsolicited responses (responses without matching outbound requests) by protocol and source.
- At reflectors: detect requests with source addresses that do not belong to the expected client population, or high-rate queries from one source.
- NetFlow analysis showing many servers sending the same protocol to one destination.
- BCP 38 compliance checks to reduce spoofed traffic entering your network.
- IDS rules for reflected response patterns.

Lab capture filters:

```bash
# At the victim: capture unsolicited DNS responses
sudo tcpdump -i eth0 -n 'udp src port 53'

# At the reflector: capture DNS queries and their source addresses
sudo tcpdump -i eth0 -n 'udp dst port 53'
```

Wireshark display filters: `dns.flags.response == 1` at the victim to see responses, and `ip.src == 192.168.56.10` at the reflector to spot the forged source arriving.

## Prevention and mitigation

- Ingress filtering (BCP 38 / RFC 3704) so spoofed source packets cannot leave your network; this is the primary fix.
- uRPF on routers to validate source addresses.
- Close or restrict open resolvers and NTP servers (disable monlist, restrict queries).
- Rate-limit responses and implement Response Rate Limiting (RRL) on DNS servers.
- Anycast and scrubbing services at the victim ([[DDoS-Mitigation]]).
- Filtering of traffic with source addresses that should not appear on a given interface.
- Monitoring for reflected response patterns.

## Authorized lab example

Lab attacker `192.168.56.20`, lab DNS reflector `192.168.56.53`, lab victim `192.168.56.10`, Ubuntu 24.04 with Scapy. All addresses are in your own lab.

```bash
# 1) At the victim, watch for unsolicited DNS responses
sudo tcpdump -i eth0 -n 'udp src port 53'

# 2) Illustrative Scapy sketch: ONE forged DNS query per lab reflection test
sudo python3 -c "from scapy.all import IP, UDP, DNS, DNSQR, send; \
send(IP(src='192.168.56.10', dst='192.168.56.53')/UDP(sport=53000, dport=53)/DNS(id=0x1234, rd=1, qd=DNSQR(qname='lab.example.internal', qtype='A')))"

# 3) Confirm the victim (not the attacker) received the response
#    (run the tcpdump from step 1 on the victim VM)

# 4) Cleanup: nothing persistent changes, but flush any DNS cache on the victim
sudo resolvectl flush-caches
```

Purpose: the Scapy packet has a forged source IP of the victim and a DNS query to the lab reflector. Because UDP needs no handshake, the reflector sends its answer to the victim. The tcpdump on the victim shows the unsolicited response. Keep the count at one; do not scale up or use external reflectors.

Packet-level explanation: `IP[src=192.168.56.10 (victim), dst=192.168.56.53 (reflector)]/UDP[dport=53]/DNS[query]`. The reflector builds a reply with `IP[src=192.168.56.53, dst=192.168.56.10]`, so the victim sees a normal DNS response it never requested.

Expected output (illustrative): the victim's tcpdump shows a DNS response from `192.168.56.53`; the attacker sees no response. Errors: "Permission denied" means use `sudo`; if the reflector does not reply, check that it allows recursive queries from the lab subnet. Verification: confirm the source address in the forged query and the destination address in the response match your lab plan.

## Limitations and misconceptions

- Reflection requires a protocol where the response goes to the source address and the source can be forged; TCP is generally harder than UDP.
- BCP 38 deployment reduces the attacker's ability to spoof; responsible networks filter this at the edge.
- Reflection alone does not multiply traffic; amplification does ([[Amplification-Attacks]]).
- A victim can reduce impact by filtering unsolicited responses, but doing so at scale is operationally difficult.

## Relationship to the rest of this module

Reflection builds on [[IP-Spoofing]] and leads to [[Amplification-Attacks]], [[DNS-Amplification]], [[NTP-Amplification]], [[SYN-Flood]], [[UDP-Flood]], and [[ICMP-Flood]]. It is a key technique in [[Distributed-Denial-of-Service]].

## References

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IETF, 1981. Accessed 2026-11-23.
- [RFC 3704: Ingress Filtering for Multihomed Networks (BCP 38)](https://www.rfc-editor.org/rfc/rfc3704) — IETF, 2004. Accessed 2026-11-23.
- [US-CERT Alert TA14-017A: UDP-Based Amplification Attacks](https://www.us-cert.gov/ncas/alerts/TA14-017A) — US-CERT/CISA, 2014. Accessed 2026-11-23.
- [MITRE ATT&CK: Network Denial of Service (T1498)](https://attack.mitre.org/techniques/T1498/) — MITRE, current. Accessed 2026-11-23.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: DNS](https://www.wireshark.org/docs/dfref/d/dns.html) — Wireshark, current. Accessed 2026-11-23.
