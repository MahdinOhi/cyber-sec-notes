---
title: Packet Analysis Fundamentals
aliases:
  - Packet Analysis Basics
  - Packet Analysis Methodology
  - Network Protocol Analysis
tags:
  - packet-analysis
  - networking
  - methodology
  - wireshark
  - tcpdump
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Packet Analysis Fundamentals

> [!info]+ Key idea
>
> Packet analysis is the practice of capturing, decoding, and interpreting the individual units of data that travel across a network. It turns invisible electrical or radio signals into a readable record of who talked to whom, when, and what they said, which is the foundation of network troubleshooting, security monitoring, and forensics.

## What packet analysis actually is

When a computer sends data over a network, that data is broken into small, numbered pieces. Each piece is wrapped in a series of headers that describe where it came from, where it is going, and how it should be handled. A packet analyser captures these pieces from a network interface and decodes each header so a human or a program can read it. The result is a detailed view of network conversation that no ordinary application log can provide.

The words used for these pieces depend on the layer being discussed. At the physical Ethernet layer the piece is called a frame. At the IP layer it is called a packet or datagram. At the TCP layer it is called a segment. At the UDP layer it is called a datagram. Analysts use the word packet as a convenient, informal name for any of them, but precision matters when reading documentation. A structure that includes headers from several layers is sometimes called a protocol data unit, abbreviated PDU.

> [!note]+ Why the layers matter
>
> Each layer adds its own header and sometimes a trailer. A web request becomes an HTTP message, then a TCP segment, then an IP packet, then an Ethernet frame. Understanding this stacking, called encapsulation, is the single most important idea in packet analysis. The full background lives in `01-Networking-Fundamentals/` and the model is introduced again in [[Ethernet-Frames]] and [[IPv4-Packet]].

## A short history

Packet analysis grew out of network debugging in the early days of the ARPANET. In the 1980s, tools such as `tcpdump` were written at Lawrence Berkeley National Laboratory to capture traffic on early UNIX networks. They relied on a kernel mechanism that allowed a program to see every frame arriving at a network interface. In the 1990s the libpcap library standardised that mechanism behind a portable interface, which let the same capture code run on many operating systems. The Wireshark project, started as Ethereal in 1998, added a graphical interface and a huge library of protocol decoders called dissectors. Today the same core ideas support everything from home troubleshooting to enterprise intrusion detection and national-scale network forensics.

## The five depth layers of this textbook

Packet analysis can be studied at five levels of depth, and this note maps the whole methodology before the specific notes fill in the detail.

- Fundamentals: what frames and packets are, how encapsulation works, and why analysis matters. This note.
- Technical internals: how the operating system captures frames, how filters are compiled, and how files are written. See [[Packet-Capture-Linux]] and [[Packet-Filtering-Fundamentals]].
- Security analysis: how attackers manipulate each protocol and how defenders detect it. Every protocol note from [[ARP-Packet]] to [[TLS-Packet]] covers this.
- Practical: commands, filters, and scripts that answer real questions. See [[PCAP-Analysis]] and [[Packet-Analysis-Automation]].
- Advanced: baselines, anomalies, forensics, and large-scale automation. See [[Network-Traffic-Baselines]], [[Anomaly-Detection-Packets]], and [[Network-Forensics-Packets]].

## Encapsulation, step by step

Encapsulation is the process of wrapping data with protocol headers as it moves down the network stack. The reverse process, decapsulation, happens at the receiver. The diagram below shows a typical web request travelling from an application to the network wire.

```mermaid
flowchart TD
    APP["Application data from a web browser"]
    HTTP["HTTP layer adds request line and headers"]
    TCP["TCP layer adds source and destination ports and sequence numbers"]
    IP["IP layer adds source and destination addresses"]
    ETH["Ethernet layer adds MAC addresses and a frame check sequence"]
    WIRE["Encoded bits transmitted on the physical medium"]
    APP --> HTTP
    HTTP --> TCP
    TCP --> IP
    IP --> ETH
    ETH --> WIRE
```

Each arrow represents a header being added. Notice that the original application data is never changed; it is simply carried inside a growing envelope. When a packet analyser captures the frame, it reverses the process: it reads the Ethernet header, then the IP header, then the TCP header, then the HTTP content. This is why a dissector must understand the exact byte layout of every protocol it decodes. The Ethernet frame layout is detailed in [[Ethernet-Frames]], and the IP layouts in [[IPv4-Packet]] and [[IPv6-Packet]].

> [!tip]+ A useful mental model
>
> Think of a packet like a postal parcel. The Ethernet header is the outer wrapping with the local street address, the IP header is the city and country address, and the TCP header is the instruction telling the recipient which numbered page of a multi-page letter this piece belongs to. The application data is the letter itself. A packet analyser reads every label without opening a parcel out of order.

## Terminology every analyst must know

A capture is the act of recording traffic, and the resulting file is usually called a capture file. The most common format is pcap, and a newer, more flexible format is pcapng. Both are described in [[PCAP-Analysis]].

A conversation is the set of packets exchanged between two endpoints. For TCP it is usually identified by the pair of IP addresses and the pair of ports. A stream is the reassembled payload of one TCP conversation, which is how a analyser reconstructs a downloaded file or a chat message from many segments.

A dissector is the piece of decoder code that understands one protocol. Wireshark ships with dissectors for thousands of protocols. A display filter is a query that hides or highlights packets after decoding, while a capture filter is a query applied before capture to reduce what is stored. The distinction is explained in [[Packet-Filtering-Fundamentals]].

Promiscuous mode is a setting on a network interface that makes it accept all frames it sees, not only those addressed to it. A promiscuous interface is required for most passive analysis, but on a switched network it will only see traffic that is intentionally sent to that port, mirrored to it, or flooded. The mechanics, including AF_PACKET sockets and kernel ring buffers, are in [[Packet-Capture-Linux]].

## Where analysis is used in cybersecurity

Packet analysis sits underneath several security disciplines.

- Incident response uses captures to reconstruct what happened during a breach. See [[Network-Forensics-Packets]] and the digital forensics material in `09-Digital-Forensics/`.
- Detection engineering turns knowledge of attack packets into signatures and behavioural rules. See [[Anomaly-Detection-Packets]] and `03-Network-Security/`.
- Penetration testing uses analysis to verify whether an exploit produced the expected traffic and whether detection fired. See `08-Penetration-Testing/`.
- Malware analysis observes command-and-control traffic generated by a sample in a sandbox. See `10-Malware-Analysis/`.
- Network troubleshooting identifies retransmissions, latency, and misconfiguration before they become security incidents.

> [!warning]+ Authorized use only
>
> Capture traffic only on networks you own or are explicitly authorized to monitor. Use local virtual machines, private ranges such as 192.168.56.0/24, 10.0.0.0/24 and 172.16.0.0/16, intentionally vulnerable applications, or prepared capture files. Never capture third-party traffic, never insert yourself into a real conversation, and never collect real credentials. On many jurisdictions, intercepting communications without consent is illegal regardless of intent.

## Packet loss and why captures are incomplete

No capture is perfect. A packet analyser can miss frames for several reasons. The interface may be running faster than the disk can write. The kernel buffer may overflow before the capture application reads it. The capture filter may deliberately discard frames. On a busy link, the network interface card itself may drop frames when its receive queue fills. Wireless interfaces may miss frames due to poor signal or because they are not in monitor mode.

Understanding packet loss is critical because an incomplete capture can lead to wrong conclusions. A missing packet may be evidence of an attack, or it may be a capture artefact. The mechanisms that cause loss, including ring buffers and the AF_PACKET path, are explained in [[Packet-Capture-Linux]], and measurement techniques are covered in [[PCAP-Analysis]].

> [!important]+ Never assume a capture is complete
>
> Always check the dropped-packet counter reported by your capture tool and record it in your notes. If the counter is rising, reduce the capture scope, apply a tighter filter, capture to a faster disk, or increase the kernel buffer. State any known gaps explicitly in reports.

## A repeatable analysis methodology

Good analysts follow a consistent process so that findings are reproducible.

1. Define the question. Write down what you are trying to learn before opening a tool. Examples include "which host is scanning" or "is this TLS session legitimate".
2. Scope the capture. Choose the interface, the time window, and any filters. Record them so somebody else can repeat the capture.
3. Verify capture health. Check dropped counters and confirm that the expected traffic is present.
4. Establish the baseline. Learn what normal looks like for this network before hunting for the unusual. See [[Network-Traffic-Baselines]].
5. Work from high level to low level. Start with conversation statistics and protocol hierarchies, then drill into individual packets.
6. Follow the evidence. Reassemble streams, extract files, and correlate with logs from other sources.
7. Document and report. Record filters, packet numbers, timestamps, and interpretations with enough detail for a third party to verify.

Each step protects against a common mistake. Skipping the question leads to aimless clicking. Skipping capture health leads to conclusions based on missing data. Skipping the baseline makes every unusual packet look malicious.

## Tools used in this methodology

The two core tools in this module are tcpdump, a command-line capture and filter tool, and Wireshark, a graphical analyser with its command-line companion tshark. Their installation, options, and internals live in the `tcpdump/` and `Wireshark/` subdirectories of this module. The notes in this directory are the methodology that explains what those tools are showing you.

Python libraries extend the workflow. Scapy can read, dissect, and craft packets, and dpkt is a fast, lightweight parser. Both are used throughout [[PCAP-Analysis]] and [[Packet-Analysis-Automation]]. The choice between them is a trade-off: scapy is expressive and excellent for interactive work, while dpkt is leaner and better for large files.

## How the protocol notes are organised

The notes from [[Ethernet-Frames]] through [[TLS-Packet]] follow a consistent pattern so they can be used as a reference. Each begins with the standards that define the protocol, then presents a table of the exact header fields. Each explains normal behaviour, then abnormal behaviour, then how attackers abuse the protocol and how defenders detect the abuse. Where relevant, a Mermaid diagram shows where the protocol sits in the encapsulation chain. Practical command-line and Python examples show how to inspect the protocol in a lab.

This consistency is deliberate. Once you have read one protocol note, you know where to look in the next. The notes are not copies of the networking theory in `01-Networking-Fundamentals/`; they focus on what the bytes look like on the wire and what an analyst can conclude from them.

> [!note]+ Overlap avoided
>
> This note teaches methodology and terminology. Authoritative protocol theory is in `01-Networking-Fundamentals/`; tool internals are in the `tcpdump/` and `Wireshark/` subdirectories; cross-domain defensive strategy is in `03-Network-Security/`. Each note here links by path rather than repeating full theory.

## Common mistakes for beginners

New analysts often read too much into a single packet. A SYN without a following SYN-ACK may be a blocked connection, not an attack. A packet with an unusual flag combination may be a scanner, a broken application, or a firewall probe. Context is everything, which is why baselines and conversations matter more than isolated packets.

Another mistake is trusting names in a capture at face value. DNS names, MAC addresses, and even IP addresses can be spoofed. A packet analyser reports what the sender claimed, not necessarily the truth. Correlating with other evidence is the only way to distinguish a claim from a fact.

## How a dissector decodes a frame

A packet analyser does not recognise a frame by looking at the whole thing at once. It follows a chain of decisions, and each decision is based on a field in the header decoded at the previous step. Understanding this chain turns a capture from a wall of text into a predictable structure.

The process starts with the link-layer type recorded in the capture file. For Ethernet, the dissector reads the first 14 bytes of the frame. Bytes zero through five are the destination MAC address, bytes six through eleven are the source MAC address, and bytes twelve and thirteen are the EtherType. If the EtherType is 0x0800, the dissector knows the next header is IPv4; if it is 0x86DD, it is IPv6; if it is 0x0806, it is ARP. This handoff is described in [[Ethernet-Frames]].

For an IPv4 packet, the dissector reads the version and header length from the first byte, then uses the header length to find where the IP header ends. It reads the protocol field to decide what comes next: 6 means TCP, 17 means UDP, and 1 means ICMP. For TCP, it reads the data offset to find where the TCP header ends, and the destination port to choose an application dissector. Port 80 suggests HTTP, port 53 suggests DNS, and port 443 suggests TLS. The remaining bytes are handed to that dissector.

This chain explains three practical facts. First, a wrong value early in the chain causes everything after it to be decoded incorrectly. A mistyped EtherType can make an IPv4 packet appear as an unknown protocol. Second, a dissector cannot decode what it does not recognise, so an uncommon protocol may be shown only as a hex dump. Third, encryption stops the chain: after TLS, the payload is ciphertext, and the analyser can only report the record layer and the application inferred from the port or ALPN value.

A useful exercise is to open one small frame in a hex view and identify each boundary by hand: 14 bytes for Ethernet, 20 for IPv4 if there are no options, 20 for TCP if there are no options, then the application bytes. Doing this once makes the column display in Wireshark much easier to read, because you know where each dissector starts and stops. It also helps you spot a truncated capture: if the frame ends before the expected application data, the snapshot length was too short, a point returned to in [[Packet-Capture-Linux]] and [[PCAP-Analysis]].

> [!note]+ Decoding is inference
>
> Every decoded field is a claim based on a byte at a known offset. If the bytes are malformed or the capture is truncated, the claim may be wrong. When a finding matters, verify it against the raw bytes rather than trusting the decoded view alone.

## Where to go next

Start with [[Packet-Capture-Linux]] to understand how packets reach your tool, then work through the protocol notes in layer order: [[Ethernet-Frames]], [[ARP-Packet]], [[IPv4-Packet]], [[TCP-Packet]], and so on. Finish with [[PCAP-Analysis]] and [[Packet-Analysis-Automation]] to turn knowledge into repeatable scripts.

## References

- [RFC 1122: Requirements for Internet Hosts, Communication Layers](https://www.rfc-editor.org/rfc/rfc1122) — IETF, 1989. Accessed 2026-11-25.
- [RFC 1123: Requirements for Internet Hosts, Application and Support](https://www.rfc-editor.org/rfc/rfc1123) — IETF, 1989. Accessed 2026-11-25.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark documentation team, current. Accessed 2026-11-25.
- [tcpdump man page](https://www.tcpdump.org/manpages/tcpdump.1.html) — The tcpdump developers, current. Accessed 2026-11-25.
- [libpcap documentation](https://www.tcpdump.org/pcap.html) — The tcpdump developers, current. Accessed 2026-11-25.
- [RFC 1700: Assigned Numbers](https://www.rfc-editor.org/rfc/rfc1700) — IETF, 1994. Accessed 2026-11-25.
- [NIST Special Publication 800-61 Rev. 2: Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — NIST, 2012. Accessed 2026-11-25.
