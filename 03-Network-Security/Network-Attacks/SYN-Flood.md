---
title: SYN Flood
aliases:
  - TCP SYN Flood
  - SYN Flood
  - Half-Open Connection Attack
tags:
  - network-security
  - denial-of-service
  - tcp
  - flooding
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# SYN Flood

> [!info]+ Key idea
>
> A SYN flood exploits the TCP three-way handshake by sending many SYN packets without completing the connection. The victim allocates state for each half-open connection until its backlog fills, at which point legitimate users cannot establish new connections.

> [!warning]+ Authorized use only and denial of service
>
> Never send a SYN flood to a public or third-party system. For learning, trace a prepared packet capture or send a tiny, bounded number of packets to a lab VM you own (`192.168.56.0/24`). Take a snapshot, limit the rate, and restore the service during cleanup. The goal is understanding the mechanism and its defenses, not causing an outage.

## What a SYN flood is

TCP establishes a connection with a three-way handshake: the client sends SYN, the server replies SYN-ACK, and the client sends ACK. The server must remember the half-open connection between steps 1 and 3, storing it in a connection queue (the listen backlog).

In a SYN flood, an attacker sends SYN packets faster than the server can age out the half-open entries, and never sends the final ACK. The backlog fills, so new legitimate SYNs are dropped. This is a protocol-level denial of service: it targets limited state, not bandwidth.

## Prerequisites

- TCP three-way handshake and connection termination, from [[TCP]], [[TCP-Three-Way-Handshake]], and [[TCP-Connection-Termination]].
- IP header and spoofing, from [[IP]] and [[IP-Spoofing]].
- [[Port-Scanning]] for the related half-open technique used by SYN scans.
- [[DoS-Fundamentals]] and [[Connection-Exhaustion]] in the plan for the DoS taxonomy.

## Network layer and protocol

SYN flooding is a layer-4 attack against TCP. The abused field is the SYN flag in the TCP header, and the consumed resource is the server's half-open connection table.

### TCP header fields in a SYN flood

Defined in RFC 793; the base header is 20 bytes.

| Field | Size (bits) | Normal SYN value | Flood value |
|---|---|---|---|
| Source port | 16 | Ephemeral port chosen by client | Random or spoofed |
| Destination port | 16 | Service port (for example 80) | Target service port |
| Sequence number | 32 | Random initial sequence number (ISN) | Often random; irrelevant for half-open attack |
| Acknowledgment number | 32 | 0 (no ACK yet) | 0 |
| Data offset | 4 | Usually 5 or more with options | Often minimal |
| Flags | 8+ | SYN set | SYN set, ACK not set |
| Window size | 16 | Client receive window | Arbitrary |
| Checksum | 16 | Computed by sender | Computed correctly |
| Urgent pointer | 16 | 0 | 0 |

An important detail: the packet is a valid TCP SYN. The attack is defined by behaviour (never completing the handshake and high volume), not by malformed fields.

### Server state during the handshake

| Stage | Server action | State stored |
|---|---|---|
| SYN received | Allocate a transmission control block (TCB), send SYN-ACK | SYN-RECEIVED entry in backlog |
| ACK received | Move entry to established queue | Full connection |
| Timeout | Retransmit SYN-ACK, then drop entry | Entry removed after retries |

The backlog has finite size. A flood keeps entries in SYN-RECEIVED until they time out, consuming the queue.

## Communication flow

```mermaid
sequenceDiagram
    participant Attacker as "Lab attacker"
    participant Server as "Lab server 192.168.56.10"
    participant Legit as "Legitimate lab client"
    Note over Attacker,Server: "Flood of half-open connections"
    loop "Many SYNs, no final ACK"
        Attacker->>Server: "TCP SYN (often with spoofed source)"
        Server-->>Attacker: "TCP SYN-ACK"
        Note over Server: "Allocate backlog entry"
    end
    Server->>Server: "Backlog full"
    Note over Legit,Server: "Legitimate user blocked"
    Legit->>Server: "TCP SYN"
    Server-->>Legit: "No SYN-ACK (dropped)"
```

The loop shows why the attack works: each SYN causes the server to allocate state and send a SYN-ACK, but the attacker never replies. When the backlog is full, the legitimate SYN receives no response.

If the attacker spoofs source addresses ([[IP-Spoofing]]), the SYN-ACK goes to innocent hosts, which makes tracing harder and may cause those hosts to receive unsolicited replies.

## Normal versus abnormal flow

Normal SYN traffic is followed quickly by an ACK and a short-lived connection. Abnormal patterns:

- Very high SYN arrival rate with almost no matching ACKs.
- Many SYNs with identical or rapidly changing source addresses.
- SYN-ACK retransmissions to hosts that never respond.
- Backlog utilisation near 100 percent with few established connections.
- A large ratio of half-open to completed connections.

## Attack mechanism

1. Choose a target service port on a lab server.
2. Send a rapid stream of SYN packets, optionally with spoofed source IPs to complicate blocking.
3. Never send the final ACK, so entries remain half-open.
4. Keep the rate high until the backlog fills.
5. Legitimate connection attempts are now dropped.

Because the attack exploits a design property of TCP, it can be effective with relatively little bandwidth compared with volumetric floods. This is why it is classified as a protocol attack in DoS taxonomies (see [[DoS-Fundamentals]]).

## Security weakness and root cause

The root cause is that TCP must allocate state before it knows whether the client is legitimate, because the protocol has no client authentication in the handshake. RFC 793 defines this behaviour, and any compliant server is potentially vulnerable. The fix is to make state allocation cheap or delayed (SYN cookies) and to limit how many half-open connections one source can create.

## Impact

- Availability: new connections to the targeted service fail, causing an outage.
- Resource exhaustion: memory and CPU are consumed managing half-open entries.
- Collateral damage: spoofed sources receive SYN-ACK floods, and upstream links may carry retransmissions.
- Reputation and revenue loss for real services; in a lab, it is a controlled learning exercise.

## Detection methods

- Monitor SYN arrival rate versus completed handshakes (SYN:ACK ratio).
- Alert when the listen backlog is near full or SYN-RECEIVED entries dominate.
- Track SYN packets with no matching ACK from the same source.
- Detect spoofed sources using ingress filtering and reverse-path checks.
- IDS signatures for SYN flood patterns and rate thresholds.
- NetFlow analysis showing many small flows from one source or many sources.

Lab capture filters:

```bash
# Capture SYN-only packets heading to a lab server
sudo tcpdump -i eth0 -n 'dst host 192.168.56.10 and tcp[tcpflags] & tcp-syn != 0 and tcp[tcpflags] & tcp-ack == 0'

# Count SYN packets over a short window (lab diagnostic)
sudo tcpdump -i eth0 -n -c 100 'tcp[tcpflags] & tcp-syn != 0 and tcp[tcpflags] & tcp-ack == 0'
```

Wireshark display filter: `tcp.flags.syn == 1 && tcp.flags.ack == 0`. Use Statistics > Conversations to find sources sending many SYNs with no completed sessions.

## Prevention and mitigation

- SYN cookies: encode connection state in the SYN-ACK's sequence number so no backlog entry is needed until the final ACK arrives (Linux `net.ipv4.tcp_syncookies=1`).
- Increase the listen backlog and tune SYN-ACK retry counts to shed stale entries faster.
- Rate-limit SYNs per source (iptables/nftables recent or hashlimit modules).
- Drop spoofed packets with ingress filtering (BCP 38 / RFC 3704).
- Use a firewall or load balancer that can absorb floods and proxy connections.
- Deploy anycast and scrubbing services for large-scale attacks (see [[DDoS-Mitigation]]).
- Monitor and alert on handshake anomalies.

## Authorized lab example

This lab observes the mechanism with a small, bounded number of lab-only packets. Assume Ubuntu 24.04 attacker `192.168.56.20` and lab server `192.168.56.10` with a service on port 80.

```bash
# 1) On the attacker: confirm the lab service is reachable with a safe SYN scan
sudo nmap -sS -p 80 192.168.56.10

# 2) Capture SYN traffic on the server while a short lab test runs
sudo tcpdump -i eth0 -n -c 50 'dst host 192.168.56.10 and tcp[tcpflags] & tcp-syn != 0 and tcp[tcpflags] & tcp-ack == 0'

# 3) Illustrative Scapy sketch: a SMALL number of SYN packets to your own lab server
sudo python3 -c "from scapy.all import IP, TCP, send; \
[send(IP(dst='192.168.56.10')/TCP(dport=80, flags='S', seq=1000+i)) for i in range(5)]"

# 4) Inspect half-open connections on the lab server (illustrative output varies by distro)
ss -tan state syn-recv

# 5) Restore/verify the service afterwards
curl -s -o /dev/null -w '%{http_code}' http://192.168.56.10/
```

Purpose: step 1 uses Nmap's SYN scan ([[Port-Scanning]]) to verify reachability; a single SYN scan is not a flood. Step 2 captures the SYN signature. Step 3 is a deliberately tiny Scapy sketch (5 packets) to illustrate the packet shape; it must not be scaled up or aimed elsewhere. Step 4 shows half-open connections on the server. Step 5 verifies the service still works.

Packet-level explanation: each Scapy packet is `IP[dst=192.168.56.10]/TCP[dport=80, flags=S]`. The server replies with SYN-ACK; because no ACK is sent, the connection stays in SYN-RECEIVED until it times out. Nmap's `-sS` sends the same kind of packet but immediately sends RST on receiving SYN-ACK, so it does not fill the backlog. The difference is behaviour and volume.

Expected output (illustrative): Nmap reports `80/tcp open`; tcpdump lists SYN packets; `ss -tan state syn-recv` shows a few entries; curl returns `200`. Errors: "Permission denied" means use `sudo`; if `ss` shows no entries, the lab server may already send SYN cookies or the entries timed out before you looked. Verification: compare the SYN count in tcpdump with the `ss` output and confirm the service remains available.

## Limitations and misconceptions

- SYN cookies mitigate the classic attack but have trade-offs (some TCP options may be lost).
- A SYN flood consumes state, not necessarily bandwidth; large botnets can also add volumetric pressure.
- Spoofing sources does not hide the attacker from their own provider and is blocked by ingress filtering.
- The half-open state is a normal part of TCP; only the volume and non-completion make it an attack.

## Relationship to the rest of this module

SYN flooding relates to [[Port-Scanning]] (same SYN packet shape), [[IP-Spoofing]] (source forging), [[UDP-Flood]], [[ICMP-Flood]], [[Reflection-Attacks]], and [[Amplification-Attacks]]. DoS classification is in [[DoS-Fundamentals]] and [[Connection-Exhaustion]].

## References

- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-23.
- [RFC 4987: TCP SYN Flooding Attacks and Common Mitigations](https://www.rfc-editor.org/rfc/rfc4987) — IETF, 2007. Accessed 2026-11-23.
- [RFC 3704: Ingress Filtering for Multihomed Networks (BCP 38)](https://www.rfc-editor.org/rfc/rfc3704) — IETF, 2004. Accessed 2026-11-23.
- [Nmap Reference Guide: SYN Scan (-sS)](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project, version 7.9x. Accessed 2026-11-23.
- [MITRE ATT&CK: Network Denial of Service - SYN Flood (T1498.001)](https://attack.mitre.org/techniques/T1498/001/) — MITRE, current. Accessed 2026-11-23.
- [Linux sysctl documentation (tcp_syncookies)](https://www.kernel.org/doc/Documentation/networking/ip-sysctl.txt) — Linux kernel project, current. Accessed 2026-11-23.
