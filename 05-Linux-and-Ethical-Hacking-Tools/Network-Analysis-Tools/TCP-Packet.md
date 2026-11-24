---
title: TCP Packet
aliases:
  - TCP Header
  - Transmission Control Protocol Segment
  - RFC 9293
tags:
  - packet-analysis
  - tcp
  - transport-layer
  - rfc-9293
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# TCP Packet

> [!info]+ Key idea
>
> TCP turns an unreliable packet network into a reliable stream of bytes. It does this with sequence numbers, acknowledgements, a state machine, flow control, and congestion control, all carried in a 20-byte base header. Reading TCP fields lets an analyst reconstruct connections, detect scans and floods, and understand why an application is slow or failing.

## Standards and purpose

The original TCP specification was RFC 793 from 1981. It was updated by several later documents and was consolidated and obsoleted by RFC 9293 in 2022. When writing or teaching, RFC 9293 is the current authoritative reference, while many older texts still cite RFC 793. The field layout is essentially unchanged between them, so an analyst can read old captures with either document.

TCP is a connection-oriented, reliable transport protocol. Before data flows, the two hosts establish a connection with a three-way handshake. During the connection, each byte of data is numbered, the receiver acknowledges what it has received, lost data is retransmitted, and the sender adjusts its rate to avoid overwhelming the receiver or the network. This complexity is visible in the header fields and in the pattern of packets.

The segment is the protocol data unit of TCP. It sits inside an IP packet and carries application data such as HTTP. The protocol field in IPv4, or the next header in IPv6, is 6 for TCP. The encapsulation sequence is shown below.

```mermaid
flowchart TD
    APP["Application data such as an HTTP request"]
    TCP["TCP header with ports sequence numbers and flags"]
    IP["IPv4 or IPv6 header with addresses"]
    ETH["Ethernet frame"]
    APP --> TCP
    TCP --> IP
    IP --> ETH
```

## The TCP header field table

The table follows RFC 9293. The base header is 20 bytes; options may extend it up to 60 bytes.

| Field | Size in bits | Purpose and normal value |
|---|---:|---|
| Source port | 16 | Identifies the sending application or process |
| Destination port | 16 | Identifies the receiving application or service |
| Sequence number | 32 | Number of the first data byte in this segment, or the initial sequence number during setup |
| Acknowledgment number | 32 | Next sequence number the sender expects to receive, valid when ACK is set |
| Data offset | 4 | Length of the TCP header in 32-bit words; 5 for no options |
| Reserved | 4 | Reserved for future use, should be zero |
| Control flags | 8 in modern form | Bits including CWR, ECE, URG, ACK, PSH, RST, SYN and FIN |
| Window size | 16 | Size of the receive window in bytes, scaled by the window scale option if negotiated |
| Checksum | 16 | Checksum over the TCP header, payload, and a pseudo-header from IP |
| Urgent pointer | 16 | Meaningful only when URG is set, indicates the end of urgent data |
| Options | Variable | Negotiated parameters such as maximum segment size, window scale, timestamps and selective acknowledgment |
| Padding | Variable | Zero bytes so the header ends on a 32-bit boundary |

> [!note]+ The flags field
>
> Older texts describe six flag bits: URG, ACK, PSH, RST, SYN and FIN. RFC 3168 added two bits for explicit congestion notification at the same positions in the byte, named CWR and ECE. An analyser therefore shows eight named flags in that byte. Both descriptions refer to the same eight bits, which is why the table says eight in modern form.

## The three-way handshake and connection states

A TCP connection begins with three packets. The client sends a segment with the SYN flag set and an initial sequence number. The server replies with SYN and ACK set, acknowledging the client's sequence number and providing its own. The client sends an ACK, acknowledging the server's sequence number. After this exchange both hosts have agreed on initial sequence numbers and the connection is established.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN with initial sequence number
    S->>C: SYN ACK with server sequence number
    C->>S: ACK acknowledging server sequence number
    Note over C,S: Connection is established and data can flow
```

The connection then moves through states such as ESTABLISHED, FIN-WAIT, and TIME-WAIT. A normal close uses a FIN from each side, often described as a four-way handshake. An abrupt close uses RST. Understanding the states helps an analyst decide whether a packet is part of a legitimate flow or an attempt to inject into one.

Sequence and acknowledgment numbers are the core of reliability. If a host sends bytes numbered 1000 through 1999, the receiver acknowledges 2000, meaning it expects byte 2000 next. If an acknowledgment is missing, the sender retransmits. TCP also uses flow control through the receive window: the receiver advertises how much buffer space it has, and the sender must not send more than that amount without a new acknowledgment. Congestion control adjusts the sender's rate based on loss or explicit congestion notification.

## Normal versus abnormal behaviour

Normal TCP traffic has a clear structure. Connections begin with a handshake, data flows in order with acknowledgements, and the connection closes with FIN or RST. The sequence numbers increase by the number of data bytes sent. Flags are used in sensible combinations: SYN alone for the first packet, SYN-ACK for the reply, ACK for most data packets, FIN or FIN-ACK for a graceful close, and RST for an error. Window sizes are plausible and change gradually.

Abnormal behaviour includes the following patterns.

- A SYN with no matching SYN-ACK and no further packets, especially repeated from many sources, which suggests a SYN flood or a scan.
- A SYN-ACK arriving without a preceding SYN from that host, which may be a reflection or a response to a spoofed source.
- Impossible flag combinations such as SYN and FIN together, or all flags cleared. These are often produced by scanners attempting to fingerprint a system or evade filters.
- Acknowledgment numbers that do not correspond to any sent data, which may indicate injection or a broken implementation.
- A RST arriving from a third party during an established connection, which can be a legitimate reset or a spoofed RST injection.
- Repeated retransmissions, duplicate acknowledgements, or a shrinking receive window, which usually indicate network congestion or a slow receiver rather than an attack.
- A very small window or zero window advertised repeatedly, which can indicate a resource problem or a deliberate slowdown.
- Connections that are established but carry no data, which may be a probe or a keepalive.

> [!important]+ Context before conclusion
>
> Retransmissions and out-of-order packets are common on real networks and are not evidence of an attack by themselves. A high rate of RST packets may reflect an application closing connections aggressively. Always compare with a baseline from [[Network-Traffic-Baselines]] before escalating a finding.

## How attackers abuse TCP

SYN flooding is a classic denial-of-service technique. The attacker sends many SYN packets, often with spoofed source addresses, and never completes the handshake. The server allocates state for each half-open connection, and its backlog fills, preventing legitimate connections. The defence is SYN cookies, a technique in which the server encodes connection state into the initial sequence number of the SYN-ACK instead of storing it, so no state is allocated until the final ACK arrives. Most modern operating systems enable SYN cookies, and they can be enabled on Linux with `sysctl net.ipv4.tcp_syncookies=1`.

Port scanning uses TCP flags to learn which services are open. A SYN scan sends a SYN and observes whether a SYN-ACK or RST comes back, without completing the connection. A FIN scan sends a FIN, relying on differences in how operating systems respond to a FIN for a closed port. NULL and XMAS scans set unusual flag combinations. These techniques are detected by monitoring for sequential ports, for packets with unusual flags, and for a high rate of connection attempts from a single source. The tool theory is in the reconnaissance and scanning modules, and the packet patterns are the subject here.

TCP session hijacking and RST injection aim to take over or disrupt an existing connection. If an attacker can predict sequence numbers, they can inject data into a stream or send a RST to close it. Modern operating systems use randomised initial sequence numbers, which makes prediction impractical, but weak implementations still exist. Detection looks for packets whose source address and ports match an established conversation but whose sequence numbers are inconsistent with the expected values.

TCP reflection and amplification are less common than UDP variants but possible. An attacker sends SYN packets with a victim's spoofed source address to many servers, which respond with SYN-ACK packets to the victim. The volume can be significant. Ingress filtering and SYN cookies reduce the effect.

> [!warning]+ Authorized lab only
>
> Demonstrate SYN floods, scans, and injection only against owned virtual machines on a private lab network such as 192.168.56.0/24. Never aim a flood or scanner at a public address or a system you do not own. Capture the traffic, identify each pattern with the techniques below, verify that SYN cookies and firewall rules mitigate the flood, and clean up all generator processes and firewall changes after the exercise.

## Detection and remediation

Defence combines host settings, firewall rules, and capture analysis.

- SYN cookies and a adequately sized backlog mitigate SYN floods.
- Ingress filtering and anti-spoofing rules prevent forged source addresses from leaving the lab or the network.
- Firewalls and intrusion detection systems alert on sequential port attempts, unusual flag combinations, and high rates of half-open connections.
- Rate limiting and connection tracking protect servers from excessive connection attempts.
- Encryption with TLS protects application data even if an attacker can observe or inject TCP packets, although it does not prevent a RST from closing the connection.

The following tshark commands inspect TCP traffic in a prepared capture.

```bash
# List SYN packets with source and destination ports
tshark -r lab.pcap -Y "tcp.flags.syn == 1 && tcp.flags.ack == 0" -T fields -e frame.number -e ip.src -e tcp.srcport -e tcp.dstport

# Find unusual flag combinations: SYN and FIN together, or no flags
tshark -r lab.pcap -Y "(tcp.flags.syn == 1 && tcp.flags.fin == 1) || tcp.flags == 0x00" -T fields -e frame.number -e ip.src -e tcp.flags

# Show TCP conversations ranked by packets
tshark -r lab.pcap -q -z conv,tcp
```

The first filter isolates the initial SYN of a handshake and prints the ports, which reveals scanning when many destination ports appear from one source. The second looks for two suspicious combinations: SYN with FIN, and a flags byte of zero. The third prints a conversation table, which is the quickest way to find the busiest connections. Filter syntax and field names are documented by Wireshark and are explained in [[Packet-Filtering-Fundamentals]].

```python
from scapy.all import PcapReader, IP, TCP
from collections import Counter

syn_counts = Counter()
with PcapReader("lab.pcap") as reader:
    for pkt in reader:
        if IP in pkt and TCP in pkt:
            flags = int(pkt[TCP].flags)
            if flags & 0x02 and not flags & 0x10:
                syn_counts[pkt[IP].src] += 1

for src, count in syn_counts.most_common(10):
    print(f"{src}: {count} SYN packets")
```

This Scapy script counts SYN-only packets per source address. The flags field is compared with numeric masks: 0x02 is SYN and 0x10 is ACK, using the standard bit positions. A source with a very high count is a candidate scanner or flood source. The script uses streaming input and prints the top ten. Detection engineering refinements such as time windows and thresholds belong in [[Anomaly-Detection-Packets]].

## Practical lab workflow

1. Generate a normal HTTP request between two lab hosts and capture it with tcpdump as described in [[Packet-Capture-Linux]].
2. In Wireshark, follow the TCP stream and identify the three handshake packets, the data packets, and the close.
3. Verify that sequence numbers increase by the number of data bytes and that acknowledgements point to the next expected byte.
4. Inspect the options in the SYN packet and identify the maximum segment size, window scale, and timestamps.
5. In the lab only, generate a SYN scan and a small SYN flood against a lab VM, capture both, and identify them with the filters above.
6. Verify that SYN cookies are enabled and that the target remains responsive to legitimate connections.
7. Stop the generators, restore settings, and confirm cleanup.

## Advanced considerations

The window scale option allows the receive window to be multiplied by a power of two, supporting high-bandwidth links. Selective acknowledgment, abbreviated SACK, lets a receiver acknowledge non-contiguous blocks of data, which speeds recovery when packets are lost. Both options are negotiated in the handshake; an analyst reading only the base header may misjudge the effective window size if scaling is active.

Checksum offload affects TCP as it does IP. A capture taken on the sending host may show an incorrect TCP checksum because the network card computes it after the capture point. Confirm suspicious checksums from a monitoring host before reporting them. This is described in [[Packet-Capture-Linux]] and [[IPv4-Packet]].

Modern transports such as QUIC use UDP rather than TCP and implement reliability in user space. An analyst who assumes all reliable traffic is TCP will misclassify QUIC traffic. The UDP packet is described in [[UDP-Packet]] and the TLS layer in [[TLS-Packet]].

## Worked example: reading a three-packet handshake

Consider a client at 192.168.56.10 opening a web connection to a server at 192.168.56.20 on port 80. The values below are illustrative and show how the fields relate; they are not captured data.

In the first packet the client sets SYN, leaves ACK unset, and places an initial sequence number in the sequence field. The acknowledgment field is meaningless here and is usually zero. The destination port is 80 and the source port is a high, ephemeral number. The options carry the maximum segment size, a window scale, and timestamps. The window field advertises the client's initial receive buffer.

The server replies with SYN and ACK both set. Its sequence field holds its own initial sequence number, and its acknowledgment field holds the client's initial sequence number plus one. The plus one is the key detail: ACK acknowledges the next byte the server expects, and the SYN consumes one sequence number even though it carries no data.

The client's third packet sets ACK only. Its sequence number is the client's initial value plus one, and its acknowledgment number is the server's initial value plus one. At this point both sides have confirmed the other's initial sequence number, and the connection is established. The first application data packet follows, typically carrying an HTTP request as described in [[HTTP-Packet]].

An analyst can use this pattern to find scans. A source that sends the first packet of this sequence to many ports or many hosts, and never sends the third, is scanning or flooding. The tshark filter for SYN without ACK in the detection section isolates exactly these packets. Conversely, a SYN-ACK with no matching SYN may be a response to a spoofed source or a late reply from a dropped request, so context matters.

When a connection closes gracefully, each side sends a FIN, and each FIN consumes a sequence number. A RST closes the connection immediately and does not require the same exchange. Recognising the difference helps an analyst decide whether a connection ended normally or was cut short, which is often relevant in an investigation.

## Where to go next

Read [[UDP-Packet]] for the alternative transport, [[TLS-Packet]] for the encryption layer used by most TCP applications, [[IPv4-Packet]] for the packet that carries TCP, and [[HTTP-Packet]] for a common payload. Deeper background on the TCP state machine is in `01-Networking-Fundamentals/`.

## References

- [RFC 9293: Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293) — IETF, 2022. Accessed 2026-11-25.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-25. Superseded by RFC 9293 but cited for historical context.
- [RFC 3168: The Addition of Explicit Congestion Notification to IP](https://www.rfc-editor.org/rfc/rfc3168) — IETF, 2001. Accessed 2026-11-25.
- [RFC 4987: TCP SYN Flooding Attacks and Common Mitigations](https://www.rfc-editor.org/rfc/rfc4987) — IETF, 2007. Accessed 2026-11-25.
- [Wireshark: TCP Dissector](https://www.wireshark.org/docs/dfref/t/tcp.html) — Wireshark documentation team, current. Accessed 2026-11-25.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy contributors, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Network Denial of Service](https://attack.mitre.org/techniques/T1498/) — MITRE, current. Accessed 2026-11-25.
