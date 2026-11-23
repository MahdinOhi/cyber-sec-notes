---
title: ICMP Flood
aliases:
  - ICMP Flood
  - Ping Flood
  - Echo Request Flood
tags:
  - network-security
  - denial-of-service
  - icmp
  - flooding
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# ICMP Flood

> [!info]+ Key idea
>
> An ICMP flood sends a large volume of ICMP echo requests (ping packets) to a target so that bandwidth and CPU are consumed generating replies. It is a classic volumetric denial-of-service technique and a building block of the historical smurf amplification attack.

> [!warning]+ Authorized use only and denial of service
>
> Never flood a public or third-party host. Study the mechanism with a prepared capture or a tiny, bounded number of echo requests to a lab VM you own (`192.168.56.0/24`). Take a snapshot, keep the count low, and verify the target afterwards.

## What an ICMP flood is

ICMP echo requests are the packets used by ping. RFC 792 specifies that a host receiving an echo request should reply with an echo reply. An ICMP flood (or ping flood) sends these requests at high rate, forcing the victim to answer each one and consuming link capacity in both directions.

## Prerequisites

- ICMP echo request and reply structure, from [[ICMP]].
- IP header and addressing, from [[IP]].
- [[ICMP-Based-Attacks]] for the broader abuse family.
- [[UDP-Flood]] and [[SYN-Flood]] for comparison.
- [[DoS-Fundamentals]] for the taxonomy.

## Network layer and protocol

ICMP is a layer-3 protocol carried in IP packets with protocol number 1. It uses no TCP/UDP ports.

### ICMP echo header (RFC 792)

| Field | Size (bits) | Value in request | Value in reply |
|---|---|---|---|
| Type | 8 | 8 (echo request) | 0 (echo reply) |
| Code | 8 | 0 | 0 |
| Checksum | 16 | Computed over the ICMP message | Recomputed |
| Identifier | 16 | Chosen by sender | Copied from request |
| Sequence number | 16 | Usually incremented | Copied from request |
| Data | variable | Often a timestamp or padding | Echoed back unchanged |

Because the reply echoes the data, a flood with large payloads multiplies bandwidth use: the victim sends back roughly as much data as it receives, plus IP and Ethernet headers.

### Volume calculation

If the attacker sends N echo requests per second with payload P bytes, the outbound rate is roughly N x (P + 20 IP + 8 ICMP) x 8 bits/s, and the victim generates a similar reply rate. For example, 10,000 requests per second with 1000-byte payloads produce about 82 Mbit/s each way (10,000 x 1028 x 8), or roughly 164 Mbit/s of link capacity consumed in total, before Ethernet overhead.

## Communication flow

```mermaid
sequenceDiagram
    participant Attacker as "Lab attacker 192.168.56.20"
    participant Victim as "Lab victim 192.168.56.10"
    loop "Many echo requests"
        Attacker->>Victim: "ICMP echo request (type 8) with data"
        Victim-->>Attacker: "ICMP echo reply (type 0) echoing data"
    end
    Note over Victim: "CPU and link consumed replying"
    Note over Attacker,Victim: "Legitimate traffic suffers loss"
```

The loop shows the symmetry: each request produces a reply, so the victim must both receive and transmit. This makes ICMP floods effective against asymmetric links too.

## Normal versus abnormal flow

Normal ping traffic is occasional, small, and part of diagnostics. Abnormal signs:

- Very high rate of echo requests from one or many sources.
- Large ICMP payloads (normal ping default is small, often 32 or 56 bytes).
- Many hosts replying to unsolicited echo requests (smurf pattern).
- Link saturation with ICMP as the dominant protocol.

## Attack mechanism

1. Choose a victim IP in the lab and send echo requests at high rate.
2. Optionally spoof the source so replies go to another host or to the victim itself via broadcast reflection (smurf).
3. The victim consumes CPU and bandwidth replying.
4. Legitimate traffic experiences loss and latency.

Smurf-style amplification: an attacker sends echo requests to a network broadcast address with the victim's address as the source. Every host on that network replies to the victim. Modern routers disable directed broadcast forwarding by default, so this is largely historical, but it is an important concept for understanding amplification ([[Amplification-Attacks]]).

## Security weakness and root cause

RFC 792 requires hosts to answer echo requests, and ICMP has no authentication or rate control. Network devices historically forwarded directed broadcasts, multiplying a single packet into many replies. These design choices are the root causes.

## Impact

- Availability: link saturation, CPU load, and packet loss.
- Collateral damage: other users sharing the link are affected.
- Used as a smokescreen to hide other malicious activity.
- In the smurf variant, innocent reflector networks also suffer.

## Detection methods

- Monitor ICMP echo request/reply rates and payload sizes.
- Alert on ICMP becoming a large share of link traffic.
- Detect directed broadcast echo requests at router interfaces.
- Track sources sending unusually many requests.
- Use NetFlow or sFlow to see the volumetric spike ([[Flow-Monitoring]] in Module 3).

Lab capture filters:

```bash
# Capture ICMP echo requests and replies
sudo tcpdump -i eth0 -n 'icmp[icmptype] == 8 or icmp[icmptype] == 0'

# Show only echo requests with their identifiers
sudo tcpdump -i eth0 -n 'icmp[icmptype] == icmp-echo'
```

Wireshark display filters: `icmp.type == 8` for requests and `icmp.type == 0` for replies. Enable Statistics > Protocol Hierarchy to see ICMP's share of traffic.

## Prevention and mitigation

- Rate-limit ICMP at routers and firewalls while preserving diagnostics.
- Block directed broadcast forwarding (modern default) to stop smurf attacks.
- Apply ingress filtering (BCP 38 / RFC 3704) to drop spoofed sources.
- Disable or filter ICMP echo responses on hosts where it is safe to do so.
- Use upstream scrubbing and anycast for large floods ([[DDoS-Mitigation]]).
- Monitor baselines and alert on ICMP anomalies ([[Network-Anomaly-Detection]]).

## Authorized lab example

Assume Ubuntu 24.04 attacker `192.168.56.20` and lab victim `192.168.56.10`.

```bash
# 1) Verify the lab target with a normal ping
ping -c 3 192.168.56.10

# 2) Capture baseline ICMP
sudo tcpdump -i eth0 -n icmp -c 10

# 3) Illustrative Scapy sketch: a tiny number of echo requests to your own lab VM
sudo python3 -c "from scapy.all import IP, ICMP, Raw, send; \
[send(IP(dst='192.168.56.10')/ICMP(type=8, id=0x1234, seq=i)/Raw(b'lab')) for i in range(5)]"

# 4) Observe the replies on the attacker and confirm the victim is healthy
sudo tcpdump -i eth0 -n 'icmp[icmptype] == 0' -c 5
ping -c 3 192.168.56.10
```

Purpose: `ping` establishes normal behaviour; tcpdump shows the baseline. The Scapy sketch sends five small echo requests with a fixed identifier and increasing sequence numbers, illustrating the header fields from the table above. The reply capture confirms the echo behaviour. Keep the count at five; do not scale it up or direct it outside the lab.

Packet-level explanation: each packet is `IP[dst=192.168.56.10, proto=1]/ICMP[type=8, code=0, id=0x1234, seq=i, data='lab']`. The victim replies with `type=0` and copies the identifier, sequence, and data. That echoing is why reply bandwidth matches request bandwidth.

Expected output (illustrative): `ping` shows three replies; the Scapy capture shows five replies with sequence numbers 0-4; the final ping still succeeds. Errors: "Permission denied" means use `sudo`; "Destination Host Unreachable" means the lab IP is wrong or the VMs are not on the same host-only network. Verification: match request sequence numbers to replies in the capture.

## Limitations and misconceptions

- Most operating systems rate-limit or deprioritise ICMP replies, reducing the local impact of a small flood.
- Large-scale ICMP floods typically come from botnets; a single lab VM cannot demonstrate true volumetric effects.
- Blocking all ICMP breaks diagnostics and path MTU discovery, so filtering must be selective.
- This is distinct from [[ICMP-Based-Attacks]], which covers redirect and unreachable abuse.

## Relationship to the rest of this module

ICMP flooding relates to [[ICMP-Based-Attacks]], [[UDP-Flood]], [[SYN-Flood]], [[Reflection-Attacks]], and [[Amplification-Attacks]]. ICMP is documented in [[ICMP]].

## References

- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF, 1981. Accessed 2026-11-23.
- [MITRE ATT&CK: Network Denial of Service - Direct Network Flood (T1498.002)](https://attack.mitre.org/techniques/T1498/002/) — MITRE, current. Accessed 2026-11-23.
- [US-CERT Alert TA14-017A: UDP-Based Amplification Attacks](https://www.us-cert.gov/ncas/alerts/TA14-017A) — US-CERT/CISA, 2014. Accessed 2026-11-23.
- [Nmap Reference Guide: Host Discovery with ICMP (-PE)](https://nmap.org/book/man-host-discovery.html) — Nmap Project, version 7.9x. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: ICMP](https://www.wireshark.org/docs/dfref/i/icmp.html) — Wireshark, current. Accessed 2026-11-23.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project, current. Accessed 2026-11-23.
