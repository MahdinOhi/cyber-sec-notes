---
title: Active Reconnaissance
aliases:
  - Active Reconnaissance
  - Active Recon
  - Probing
tags:
  - network-security
  - reconnaissance
  - scanning
  - detection
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Active Reconnaissance

> [!info]+ Key idea
>
> Active reconnaissance gathers information by sending packets to the target and analysing the replies. It gives fresh, accurate results, but every probe is a two-way event that can be logged, correlated, and detected.

> [!warning]+ Authorized use only
>
> Active probing touches the target directly. Run every command in this note only against hosts you own in an isolated lab such as `192.168.56.0/24`. Never scan public IPs or third-party systems. Take a snapshot before lab exercises.

## What active reconnaissance is

Active reconnaissance is the phase where the attacker (or authorized tester) transmits packets toward the target and studies what comes back. Unlike [[Passive-Reconnaissance]], it creates traffic that the target can observe.

Common active techniques include:

- Ping sweeps and ARP scans to find live hosts ([[Host-Discovery]]).
- TCP and UDP port scans to find open services ([[Port-Scanning]]).
- Service and version probes ([[Service-Enumeration]], [[Banner-Grabbing]]).
- OS fingerprinting through TCP/IP stack quirks ([[OS-Fingerprinting]]).
- Topology discovery with traceroute-style techniques ([[Network-Mapping]]).

The advantage is accuracy: a SYN-ACK received now proves a port is listening now. The cost is visibility: the same exchange can appear in firewall and IDS logs.

## Prerequisites

- IP addressing and subnetting, from [[IP]] and [[Subnetting-Fundamentals]].
- TCP handshake and flags, from [[TCP]] and [[TCP-Three-Way-Handshake]].
- ICMP echo behaviour, from [[ICMP]].
- ARP operation on a local network, from [[ARP]].
- The overview in [[Network-Reconnaissance]].

## Network layer and protocol behaviour

Active recon spans layers 2 to 7:

- Layer 2: ARP requests reveal which IPs are in use on the local segment.
- Layer 3: ICMP echo requests and IP TTL behaviour discover hosts and estimate distance.
- Layer 4: TCP SYN/ACK/FIN/NULL probes and UDP datagrams probe ports.
- Layer 7: application banners reveal service versions.

The packet structures for these protocols are documented in [[IP]], [[TCP]], [[UDP]], [[ICMP]], and [[ARP]]. The field table below focuses on the TCP header because port scanning depends on its flag bits.

### TCP header fields used in scanning

Defined in RFC 793, the smallest TCP header is 20 bytes.

| Field | Size (bits) | Relevance to active recon |
|---|---|---|
| Source port | 16 | Chosen by scanner; sometimes used to evade simple rules |
| Destination port | 16 | The port being probed |
| Sequence number | 32 | Set by scanner; echoed in replies, useful for OS fingerprinting |
| Acknowledgment number | 32 | Valid when ACK bit set |
| Data offset | 4 | Header length in 32-bit words |
| Flags (CWR, ECE, URG, ACK, PSH, RST, SYN, FIN) | 8 (6 core + 2) | The probe type; SYN, ACK, FIN, RST drive scan behaviour |
| Window size | 16 | Values differ by OS, used in fingerprinting |
| Checksum | 16 | Integrity check |
| Urgent pointer | 16 | Used only with URG |

A scan is essentially a set of TCP packets with chosen flag combinations sent to chosen ports, with the replies classified.

## Normal versus abnormal flow

Normal traffic follows a meaningful request-and-response pattern: a client connects to a service it intends to use and completes the handshake. Active recon often produces incomplete or unusual exchanges.

```mermaid
sequenceDiagram
    participant Scanner as "Lab scanner"
    participant Target as "Lab target"
    Note over Scanner,Target: "Normal: full handshake to an open port"
    Scanner->>Target: "SYN to port 80"
    Target-->>Scanner: "SYN-ACK"
    Scanner->>Target: "ACK (handshake complete)"
    Scanner->>Target: "HTTP GET /"
    Target-->>Scanner: "HTTP response"
    Note over Scanner,Target: "Abnormal: SYN scan leaves handshake half-open"
    Scanner->>Target: "SYN to port 22"
    Target-->>Scanner: "SYN-ACK (port is open)"
    Scanner->>Target: "RST (tear down before completing)"
    Scanner->>Target: "SYN to port 81"
    Target-->>Scanner: "RST (port is closed)"
```

In the normal exchange the client completes the three-way handshake and sends data. In the SYN scan the scanner deliberately sends RST as soon as the SYN-ACK arrives, so no full connection is recorded by the application. A SYN to a closed port returns RST, which tells the scanner the port is not listening. This interpretation of replies is the engine behind [[Port-Scanning]].

## Attack mechanism: how probing maps replies to facts

The scanner classifies each reply into a state:

- SYN-ACK to a SYN means the port is open (RFC 793 behaviour).
- RST to a SYN means the port is closed.
- No reply, or an ICMP unreachable, often means a firewall filtered the probe.
- An ICMP echo reply means the host is alive.
- An ARP reply maps an IP to a MAC on the local segment.
- A service banner reveals a product name and version.

Combining these facts builds the inventory described in [[Network-Mapping]] and [[Service-Enumeration]].

## Security weakness and root cause

Active recon works because protocol stacks are required to answer. RFC 793 requires a TCP endpoint to reply to a SYN; RFC 792 requires echo handling; RFC 826 requires ARP replies. A host cannot simply refuse to speak these protocols and still participate in a network. The defender's levers are therefore limiting who can reach the host (filtering), making replies less informative (hardening), and detecting the pattern (monitoring).

## Impact

- For an attacker: accurate, current maps of the attack surface.
- For a defender: each probe is a potential evidence source; a burst of probes is a strong indicator of reconnaissance.
- Operationally, aggressive scans can themselves cause minor disruptions on fragile devices, which is why lab-only scanning is required.

## Detection methods

Defenders detect active recon by pattern and volume:

- Many SYNs to distinct ports from one source in a short window.
- Half-open connections (SYN received, no final ACK) accumulating in connection tables.
- Unusual flag combinations (FIN-only, NULL, ACK sweeps), detailed in [[Port-Scanning]].
- ICMP sweeps across sequential addresses.
- ARP request floods on a local segment.

Useful lab capture filters:

```bash
# Show SYN-only packets (the signature of a SYN scan)
sudo tcpdump -i eth0 'tcp[tcpflags] & tcp-syn != 0 and tcp[tcpflags] & tcp-ack == 0' -n

# Show all ICMP traffic on the lab interface
sudo tcpdump -i eth0 icmp -n
```

Wireshark equivalents: `tcp.flags.syn == 1 && tcp.flags.ack == 0` and `icmp`. In Suricata or Zeek (Module 3), these patterns become signatures and connection logs.

## Prevention and mitigation

- Default-deny firewall rules so only required ports respond.
- Rate limiting and connection tracking to slow or drop scan bursts.
- Disable unnecessary services and ICMP responses where safe.
- SYN cookies and backlog tuning on servers to survive half-open floods (see [[SYN-Flood]]).
- IDS/IPS rules tuned to a documented baseline so legitimate traffic is not flagged.
- Logging and alerting on connection-rate anomalies.

## Authorized lab example with packet-level explanation

Assume Nmap 7.9x on Ubuntu 24.04 and a lab target `192.168.56.10`.

```bash
# Host discovery sweep across the lab subnet
nmap -sn 192.168.56.0/24

# TCP SYN scan of two ports with version detection
nmap -sS -sV -p 22,80 192.168.56.10

# A stealthier FIN scan (lab only)
nmap -sF -p 22,80 192.168.56.10
```

Purpose and flags:

- `-sn` disables port scanning and performs discovery only. On a local Ethernet segment Nmap uses ARP requests; the reply maps each live IP to a MAC. Root privileges are normally required for raw ARP.
- `-sS` is the TCP SYN scan described above: it sends a SYN and reads SYN-ACK (open), RST (closed), or nothing (filtered). It requires raw-socket privileges (`sudo` on Linux).
- `-sV` probes open ports to determine service versions by reading banners and matching fingerprints.
- `-p` restricts the port set. Use narrow port lists in the lab to keep traffic low.
- `-sF` sends a FIN-only packet. A closed port replies with RST per RFC 793; an open port typically ignores it. This behaviour is OS-dependent, which is why [[OS-Fingerprinting]] uses it as a signal.

Expected output (illustrative, Nmap 7.9x) is a port table such as `22/tcp open ssh OpenSSH 9.x` and `80/tcp open http`. If Nmap reports "Host seems down", add `-Pn` to skip discovery. If it reports "You requested a scan type which requires root privileges", rerun with `sudo`.

Verification: open Wireshark on the lab interface during the scan and apply the SYN filter above. You will see the SYN go out and the SYN-ACK or RST come back, matching Nmap's classification.

## Limitations and misconceptions

- No reply is ambiguous: it can mean filtered, down, or a quiet host. Scanning tools report "filtered" or "open|filtered" for this reason.
- FIN/NULL/XMAS scans are unreliable against some operating systems (notably Windows), which reply with RST regardless of port state.
- Active recon is noisy compared to passive work; it should follow a passive pass.
- Scanning speed and safety are a trade-off; aggressive timing can overwhelm lab services.

## Relationship to the rest of this module

Active recon is the umbrella for [[Host-Discovery]], [[Port-Scanning]], [[Service-Enumeration]], [[OS-Fingerprinting]], and [[Banner-Grabbing]]. [[Network-Reconnaissance]] introduces both categories, and [[Packet-Sniffing]] covers the passive listening counterpart.

## References

- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-23.
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF, 1981. Accessed 2026-11-23.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, version 7.9x. Accessed 2026-11-23.
- [Nmap Network Scanning: Port Scanning Techniques](https://nmap.org/book/scan-methods.html) — Nmap Project, current. Accessed 2026-11-23.
- [MITRE ATT&CK: Active Scanning](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-23.
- [Wireshark User Guide: Display Filters](https://www.wireshark.org/docs/wsug_html_chunked/ChCapDisplayFilter.html) — Wireshark, current. Accessed 2026-11-23.
