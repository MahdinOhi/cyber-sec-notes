---
title: Identifying Suspicious Network Traffic
aliases:
  - Suspicious Traffic Analysis
  - Network Anomaly Detection with Wireshark
  - Defensive Packet Analysis
tags:
  - networking
  - wireshark
  - lab
  - security
  - forensics
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Identifying Suspicious Network Traffic

> [!info]+ Key idea
>
> Suspicious traffic is traffic that deviates from a network's normal pattern: unusual scan-like connections, excessive broadcasts, strange DNS names, or regular beaconing to one host. Wireshark helps you spot these patterns with filters and statistics, but a pattern is an indicator to investigate, not proof of an attack.

## Objective

By the end of this lab you will use display filters and Wireshark's statistics tools to recognize common suspicious patterns, and you will document a finding in a repeatable, defensive way.

## Prerequisites

Read these theory notes first:

- [[TCP]] — SYN and RST behaviour used to recognize scanning.
- [[ARP]] — ARP replies and gratuitous ARP used to recognize spoofing indicators.
- [[DNS]] — query names and record types used to recognize tunneling indicators.
- [[ICMP]] — echo traffic that can be used for probing.
- [[Unicast-Broadcast-Multicast-and-Anycast]] — why high broadcast rates matter.
- [[Ports-and-Port-Numbers]] — what counts as an unusual port.
- the Network Security domain — the defensive context for these findings.

You should also be comfortable with [[Applying-Display-Filters]] and Wireshark's statistics menus.

## Lab Environment

Use a capture you made yourself on your own isolated network, or a prepared teaching capture. A good teaching capture contains a mix of normal traffic and one deliberate anomaly created in a lab.

> [!warning]+ Authorized use only
>
> This lab is purely defensive. Analyze captures only from networks you own or are explicitly authorized to monitor. Do not run scanners, spoofing tools, or any attack against real systems. If you want to generate an example anomaly, do it between two personal VMs on an internal-only virtual network.

## Step-by-Step Procedure

1. Open your capture in Wireshark and first establish a baseline. Open Statistics → Protocol Hierarchy and note which protocols are normally present and in what proportion.
2. Open Statistics → Conversations and sort by packet count. Note the busiest talkers. This is your "normal" reference before you hunt for anomalies.
3. Look for scanning indicators. Type `tcp.flags.syn==1 && tcp.flags.ack==0` in the display filter bar. A single host sending SYN packets to many different ports or many different addresses in rapid sequence is a pattern worth investigating. Check the Info column for replies: unanswered SYNs or RST replies are common signs of a port scan.
4. Look for ARP spoofing indicators. Filter with `arp.opcode == 2`. Many unsolicited replies, or two different MAC addresses claiming the same IP address, are warning signs. Compare with your baseline ARP traffic from [[Analyzing-ARP]].
5. Look for DNS tunneling indicators. Filter with `dns.qry.name.len > 50` and `dns.qry.type == 16`. Very long, high-entropy names, many unique subdomains, or an unusual volume of TXT records can indicate data being carried inside DNS. This is an indicator only; legitimate software also uses long names.
6. Look for unusual ports. Use Statistics → Conversations and inspect the port columns, then filter with `tcp.port > 49151` combined with a host of interest. High ports are not automatically malicious, because they are normal for client source ports and many legit applications, so correlate with the conversation list.
7. Look for high broadcast rates. Filter with `eth.dst == ff:ff:ff:ff:ff:ff` and watch the packet count. A sudden burst of ARP broadcasts can indicate an ARP storm or a scanning tool. [[Unicast-Broadcast-Multicast-and-Anycast]] explains why broadcasts are visible to every host.
8. Look for beaconing. Open Statistics → Conversations and find a host that contacts the same remote address repeatedly with small, similarly sized packets. Confirm with Statistics → I/O Graphs using a filter for that host. A near-constant interval over a long period is the pattern to note.
9. Open Analyze → Expert Information and review warnings such as retransmissions, resets, and checksum errors for additional context.
10. Document one finding. Record the capture filename, the time range, the source and destination addresses, ports, protocols, packet counts, the display filter used, and a plain-language description of why the pattern stood out. Note clearly that it is a suspected indicator, not a confirmed incident.

The triage workflow is shown below.

```mermaid
flowchart TD
    A[Open capture] --> B[Build baseline with Protocol Hierarchy and Conversations]
    B --> C[Apply targeted display filters]
    C --> D{Does a pattern stand out?}
    D -->|No| E[Record that no indicator was found]
    D -->|Yes| F[Collect timestamps, addresses, ports, and counts]
    F --> G[Correlate with other statistics views]
    G --> H[Write a defensive finding with evidence]
```

## Commands and Filters

Display filters for the patterns in this lab:

```text
tcp.flags.syn==1 && tcp.flags.ack==0        # SYN packets, useful for scan indicators
tcp.flags.reset==1                          # RST packets, often seen when ports are closed
arp.opcode == 2                             # ARP replies, check for conflicting claims
arp.opcode == 1                             # ARP requests, check for unusual broadcast volume
dns.qry.name.len > 50                       # unusually long DNS query names
dns.qry.type == 16                          # DNS TXT records, often used for data carrying
dns                                         # all DNS traffic, for volume comparison
eth.dst == ff:ff:ff:ff:ff:ff                # all broadcast frames
icmp                                        # echo traffic, including probes
tcp.port > 49151                            # traffic on high, dynamically assigned ports
ip.addr==192.168.1.10 && tcp.flags.syn==1    # focus on one host's SYN packets
frame.len > 1000                            # unusually large frames
```

The field `dns.qry.name.len` is present in recent Wireshark releases. If your version does not recognise it, use `dns` and inspect the Names column, or use `dns.qry.name matches "[a-z0-9]{40,}"` to find long labels.

Capture filters in BPF syntax, useful when you want a small, focused capture:

```text
tcp                                   # record TCP traffic for connection analysis
arp                                   # record ARP traffic for spoofing indicators
port 53                               # record DNS traffic for tunneling indicators
broadcast                             # record broadcast frames for storm analysis
not port 22                           # exclude noisy SSH management traffic
```

## Expected Observations

For a scan indicator, the packet list filtered on SYN packets shows many rows from one source address, often with sequence numbers increasing and destination ports stepping through values such as 21, 22, 23, 80, 443. If the target is closed, the replies are RST frames; if a firewall silently drops the packets, you may see repeated SYNs with no reply at all.

For an ARP indicator, you may see a frame where the sender IP address is the gateway's address but the sender MAC address is not the gateway's usual MAC. Another warning sign is two ARP replies for the same IP with different MAC addresses close together in time.

For a DNS tunneling indicator, the Info column shows long names made of seemingly random letters and digits, often as subdomains of one base domain, and the packet count for `dns` is much higher than the baseline. TXT record queries are more common than in the baseline.

For high broadcast rates, the broadcast filter shows a burst of many ARP frames within a short time, far above the few broadcasts seen normally.

For beaconing, the Conversations window shows the same pair of endpoints appearing again and again, often with similar packet lengths. The I/O Graph shows a roughly regular series of small spikes.

> [!note]+ Indicators are not proof
>
> A vulnerability scanner, a backup agent, a monitoring system, and a broadcast-heavy legacy protocol can all produce patterns that look alarming. Always compare against a baseline and correlate with other evidence before drawing a conclusion. Your job in this lab is to describe what you saw, not to accuse anyone.

## Explanation of Results

Defensive analysis starts with a baseline, which is why steps 1 and 2 come first. Without knowing what normal looks like on your network, you cannot judge whether a pattern is unusual. Protocol Hierarchy and Conversations give you that baseline by summarizing protocols, addresses, and traffic volumes.

The SYN filter works because [[TCP]] begins every connection with a SYN, so an orderly sweep through many ports or addresses from a single source is the natural signature of a port scan. The ARP filter works because [[ARP]] replies contain an IP-to-MAC mapping, so conflicting mappings are visible directly in the sender fields. The DNS filters work because [[DNS]] query names are carried in plaintext in traditional DNS, which makes unusually long or high-entropy names visible.

Broadcast and beaconing patterns are about rate and rhythm rather than a single packet. A high broadcast rate can exhaust network resources or indicate spoofing activity, which is why [[Unicast-Broadcast-Multicast-and-Anycast]] matters here. Beaconing suggests a compromised host checking in with a remote controller at regular intervals, though software update checks can look similar.

Documentation is part of the defensive process. Recording exact filters, timestamps, addresses, and counts lets another person reproduce your observation, which is a core idea in incident response and the Digital Forensics domain. Never modify the evidence: keep the original pcapng file unchanged and work on a copy if you need to annotate.

## Learning Outcomes

- [ ] Built a traffic baseline with Protocol Hierarchy and Conversations.
- [ ] Recognized scan-like SYN patterns, ARP conflicts, and unusual DNS names.
- [ ] Identified high broadcast rates and regular beaconing patterns.
- [ ] Used Expert Information and I/O Graphs as supporting evidence.
- [ ] Documented a suspected indicator without claiming more than the evidence shows.

## References

- [Wireshark User Guide: Statistics](https://www.wireshark.org/docs/wsug_html_chunked/ChStatistics.html) — Protocol Hierarchy, Conversations, Endpoints, and I/O Graphs.
- [Wireshark User Guide: Expert Information](https://www.wireshark.org/docs/wsug_html_chunked/ChAdvExpert.html) — interpreting expert warnings.
- [Wireshark Wiki: DisplayFilters](https://wiki.wireshark.org/DisplayFilters) — filter syntax and field examples.
- [NIST SP 800-61 Rev. 2: Computer Security Incident Handling Guide](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r2.pdf) — guidance on detection and documentation.
- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — ARP behaviour behind the spoofing indicators.
- [RFC 1035: Domain Names — Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — DNS query name and record format.
