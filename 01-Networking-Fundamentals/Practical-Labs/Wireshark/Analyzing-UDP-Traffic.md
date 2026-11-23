---
title: Analyzing UDP Traffic
aliases:
  - UDP Lab
  - Observing UDP in Wireshark
  - UDP Header Analysis
tags:
  - networking
  - wireshark
  - lab
  - udp
  - transport-layer
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Analyzing UDP Traffic

> [!info]+ Key idea
>
> UDP sends data without a handshake, acknowledgments, or retransmissions. Its eight-byte header is small and simple, and the protocols that use it, such as DNS and DHCP, show up in a capture as isolated request and response packets rather than long conversations.

## Objective

By the end of this lab you will identify UDP datagrams in a capture, read the four fields of the UDP header, and explain how UDP differs from TCP in behaviour and in what Wireshark shows.

## Prerequisites

Read these theory notes first:

- [[UDP]] — the full protocol explanation, including the header and checksum.
- [[TCP-vs-UDP]] — the comparison of reliability, ordering, and overhead.
- [[Transport-Layer]] — where UDP sits in the layered model.
- [[DNS]] and [[DHCP]] — two common protocols carried by UDP.
- [[Ports-and-Port-Numbers]] — how ports identify applications.

You should also be able to start a capture from [[Capturing-Network-Traffic]].

## Lab Environment

Use your own machine or a personal VM on your own network. Generate only normal DNS and NTP traffic.

> [!warning]+ Authorized use only
>
> Capture only on networks you own or are authorized to monitor. On a shared network you may capture other users' DNS queries. Keep the capture short and store it securely.

## Step-by-Step Procedure

1. In Wireshark, open Capture → Options, set the capture filter to `udp`, and click Start.
2. Generate UDP traffic. Run `nslookup example.com` from a terminal. On Linux you can also run `ntpdate -q pool.ntp.org` if installed, which queries a time server over UDP port 123.
3. Stop the capture after a few seconds.
4. Type `udp` in the display filter bar and press Enter.
5. Select a DNS query frame and expand "User Datagram Protocol" in the packet details pane.
6. Read the four header fields: source port, destination port, length, and checksum.
7. In the packet bytes pane, highlight the UDP header. Confirm it occupies exactly eight bytes immediately after the IPv4 header.
8. Notice that there are no sequence numbers, acknowledgment numbers, flags, or window fields anywhere in the UDP section.
9. Use `udp.port == 53` to isolate DNS over UDP, then `udp.port == 123` for NTP if you generated it.
10. Compare with a TCP frame from a previous lab: TCP has a 20-byte base header plus options, while UDP has a fixed eight bytes.
11. Save the capture as `udp-lab.pcapng`.

The contrast with TCP is shown below. UDP sends its data immediately, with no setup exchange.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as UDP service (port 53)
    Note over C,S: UDP has no connection setup
    C->>S: DNS query in one UDP datagram
    S->>C: DNS response in one UDP datagram
    Note over C: If the response is lost,<br/>the application decides what to do
```

There is no SYN, no ACK, and no teardown. Reliability, if needed, must be built into the application or accepted as absent.

## Commands and Filters

Commands to generate UDP traffic in the lab:

```bash
# DNS lookup, uses UDP port 53 in most default configurations
nslookup example.com

# Linux: query a network time server over UDP port 123, if ntpdate is installed
ntpdate -q pool.ntp.org
```

Both commands are read-only queries and are safe on your own machine. The NTP command only asks for the time; it does not change your clock when `-q` is used.

Capture filters in BPF syntax:

```text
udp                                   # record all UDP datagrams
udp port 53                           # record DNS over UDP
udp port 67 or udp port 68            # record DHCP traffic
udp port 123                          # record NTP traffic
```

Display filters in Wireshark syntax:

```text
udp                                   # show all UDP packets
udp.srcport == 53                     # show datagrams sent from a DNS server
udp.dstport == 53                     # show datagrams sent to a DNS server
udp.port == 53                        # show datagrams with 53 at either end
udp.length > 100                      # show larger UDP datagrams
udp.checksum == 0x0000                # show datagrams with a zero checksum
```

A zero UDP checksum is normal for IPv4, where the checksum is optional and some implementations leave it as zero. For IPv6 the checksum is mandatory, so a zero there would be unusual.

## Expected Observations

A DNS query captured here resembles:

| Field in UDP header | Example value | Meaning |
|---|---|---|
| Source Port | `54321` | A temporary port chosen by your machine. |
| Destination Port | `53` | The DNS service on the resolver. |
| Length | `45` | Total length of UDP header plus payload, in bytes. |
| Checksum | `0x8b3f` | An integrity check over header and payload. |

The response reverses the ports: source port 53 and destination port 54321. In the packet list, the Info column shows text such as `Standard query 0x4d3a A example.com`, because Wireshark decodes the payload as DNS.

The length field is worth checking against the frame size. For IPv4, the UDP length equals the total IP length minus the IP header length. For a typical small DNS query you may see a UDP length of about 45 bytes inside an IPv4 packet of about 65 bytes plus the 14-byte Ethernet header.

In the bytes pane, the eight UDP bytes sit right after the IP header. The first four bytes are the two ports in hexadecimal, for example `d4 31 00 35` for port 54257 and port 53. The next two bytes are the length, and the last two are the checksum.

## Explanation of Results

UDP is defined in [[UDP]] as a minimal transport protocol. It adds only multiplexing through ports and a lightweight checksum. There is no handshake, no sequence numbering, no acknowledgment, no retransmission, and no congestion control. This makes it fast and predictable in delay, which suits short request/response exchanges like DNS and DHCP, and it also suits real-time traffic where a late packet is less useful than a fresh one.

The absence of a handshake is exactly why the capture shows isolated packets. With TCP, you would first see three setup frames as described in [[Analyzing-TCP-Three-Way-Handshake]]. With UDP, the application simply sends the datagram and hopes it arrives. If reliability matters, the application must handle retries itself. [[TCP-vs-UDP]] covers this trade-off in detail.

The checksum gives a weak integrity check. It can detect accidental corruption but it is not a security feature, because an attacker can recalculate it. This matters when you analyze suspicious traffic later: a valid UDP checksum does not prove the payload is trustworthy.

> [!note]+ Modern transport context
>
> Some newer applications use QUIC, which is built on UDP but adds its own reliability and encryption. Wireshark still labels the outer header as UDP, so do not assume every UDP packet is simple or unencrypted. The outer header simply tells you which transport port was used.

## Learning Outcomes

- [ ] Captured UDP traffic using a BPF capture filter.
- [ ] Identified the four UDP header fields and their byte positions.
- [ ] Explained why UDP has no handshake, sequence numbers, or acknowledgments.
- [ ] Compared UDP overhead with the TCP header seen in an earlier lab.
- [ ] Recognised DNS over UDP port 53 in the packet list and details pane.

## References

- [RFC 768: User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768) — the complete UDP specification and header layout.
- [Wireshark Wiki: UDP](https://wiki.wireshark.org/UDP) — UDP display filters and dissection notes.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — capture filters and packet inspection.
- [RFC 1122: Requirements for Internet Hosts](https://www.rfc-editor.org/rfc/rfc1122) — host behaviour for UDP checksums and ports.
- [IANA Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml) — authoritative port assignments.
