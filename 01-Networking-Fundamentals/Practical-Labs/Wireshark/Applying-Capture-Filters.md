---
title: Applying Capture Filters
aliases:
  - Wireshark Capture Filters
  - BPF Capture Filter Lab
  - libpcap Filters
tags:
  - networking
  - wireshark
  - lab
  - filters
  - bpf
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Applying Capture Filters

> [!info]+ Key idea
>
> A capture filter uses BPF syntax and runs before Wireshark stores any packet, so it reduces noise and file size at the source. Anything it discards cannot be recovered from that capture, which makes it powerful and unforgiving.

## Objective

By the end of this lab you will set BPF capture filters through Capture Options, verify that only matching packets are recorded, and explain exactly where a capture filter acts compared with a display filter.

## Prerequisites

Read these theory notes first:

- [[TCP]] and [[UDP]] — the transport protocols and ports used in filter expressions.
- [[IP]] — IP addresses and protocol numbers.
- [[ARP]] and [[ICMP]] — protocols that do not use ports.
- [[Ports-and-Port-Numbers]] — why `port 53` means DNS and `port 80` means HTTP.
- [[Applying-Display-Filters]] — the other filter language, for direct comparison.

## Lab Environment

Use your own machine or a personal VM on a network you control. You will generate ordinary traffic such as a DNS lookup and a ping.

> [!warning]+ Authorized use only
>
> Capture only on networks you own or are authorized to monitor. Capture filters affect only what your own Wireshark records; they do not block traffic or change other machines. Never mistake a capture filter for a firewall rule.

## Step-by-Step Procedure

1. Open Wireshark and choose Capture → Options.
2. Tick the interface you want to use and leave promiscuous mode at its default.
3. In the "Capture filter" field, type `icmp` and click Start.
4. Generate both DNS and ICMP traffic. Run `nslookup example.com`, then `ping -c 2 192.168.1.1` (use your own gateway address).
5. Stop the capture. Confirm that only ICMP rows appear, even though you generated DNS traffic. This proves the capture filter discarded the DNS packets before they were stored.
6. Save the result as `capture-filter-icmp.pcapng` so you can compare it later.
7. Start a second capture with the filter `port 53`. Repeat the `nslookup` and stop. Confirm that only DNS rows appear.
8. Start a third capture with the filter `not port 22` if you have SSH traffic on the network. Confirm that SSH packets are absent while other traffic remains.
9. Open Capture → Capture Filters to view the built-in filter bookmarks. These are named shortcuts such as "TCP only" or "HTTP TCP port 80". You can add your own with the plus button and a name.
10. Compare with a display filter: open the first capture and type `icmp` in the display filter bar. It shows the same rows as before, but now remove it and the ICMP packets are still in the file. The DNS packets are not, because the capture filter removed them.

The position of a capture filter in the packet path is shown below.

```mermaid
flowchart LR
    A[Network interface] --> B[Capture driver]
    B --> C{BPF capture filter}
    C -->|Match| D[Capture buffer]
    C -->|Drop| E[Discarded forever]
    D --> F[pcapng file]
    F --> G{Display filter}
    G -->|Match| H[Visible rows]
    G -->|Hide| I[Still in the file]
```

The key difference is that the BPF filter acts before storage, while the display filter acts after storage.

## Commands and Filters

Capture filters in BPF syntax, entered in Capture → Options:

```text
host 192.168.1.10                     # packets where that IP is source or destination
src host 192.168.1.10                 # packets sent by that IP
dst host 192.168.1.10                 # packets sent to that IP
net 192.168.1.0/24                    # packets to or from that subnet
port 53                               # packets with source or destination port 53
tcp port 80                           # TCP traffic on port 80, normally HTTP
udp port 53                           # UDP traffic on port 53, normally DNS
arp                                   # ARP frames only
icmp                                  # ICMP packets only
not port 22                           # everything except SSH on port 22
tcp and port 443                      # TCP traffic on port 443, normally HTTPS
portrange 8000-8080                   # packets with a port in that range
ether host 00:1a:2b:3c:4d:5e          # frames to or from one MAC address
greater 200                           # packets larger than 200 bytes
```

BPF uses the words `and`, `or`, and `not`. Modern libpcap also accepts `&&`, `||`, and `!`, but the words are clearer and work everywhere. There are no comparison operators such as `==` in BPF; you write `port 53` rather than `port==53`.

Equivalent display filters, for contrast:

```text
ip.addr==192.168.1.10
ip.src==192.168.1.10
ip.dst==192.168.1.10
ip.addr==192.168.1.0/24
tcp.port==80
udp.port==53
arp
icmp
!tcp.port==22
```

Notice the small syntax differences: `not port 22` becomes `!tcp.port==22`, and `host 192.168.1.10` becomes `ip.addr==192.168.1.10`.

## Expected Observations

In the first capture, the packet list contains only ICMP rows such as `Echo (ping) request` and `Echo (ping) reply` from `192.168.1.10` to `192.168.1.1`, even though you also ran `nslookup`. The capture file is small, often just a few kilobytes.

In the second capture with `port 53`, you see DNS queries and responses between your machine and the resolver. The source and destination ports show that the filter matched either side.

With `not port 22`, most normal traffic appears but SSH packets are missing. Be aware that protocols without ports, such as ARP and ICMP, are still included, because they do not have a port equal to 22.

If you write a filter with a BPF syntax error, Wireshark shows a red error message in the Capture Options dialog and refuses to start the capture. Common mistakes include using display-filter syntax such as `ip.addr==192.168.1.10` in the BPF field, or forgetting the `ether` keyword when filtering MAC addresses.

> [!note]+ Capture filters cannot see inside encrypted traffic
>
> A BPF filter matches header values such as addresses, ports, and protocol numbers. It cannot match an HTTP hostname or a DNS query name, because those are payload fields decoded later. Use a display filter such as `http.host=="example.com"` after capture for that.

## Explanation of Results

Capture filters are implemented by libpcap or Npcap using the Berkeley Packet Filter language. BPF is a small virtual machine that evaluates an expression against each frame as it arrives from the network card. Frames that fail the test are dropped before they reach Wireshark's buffer, which is why the resulting file contains only matching packets.

This early filtering is useful on busy networks because it reduces memory use and disk space, and it keeps the packet list readable. The cost is inflexibility. A display filter, described in [[Applying-Display-Filters]], runs after capture and can be changed endlessly because the source data is still available.

The port examples rely on the assignments explained in [[Ports-and-Port-Numbers]]: DNS uses port 53, HTTP uses port 80, HTTPS uses port 443, and SSH uses port 22. The `arp` and `icmp` examples work because BPF can match the EtherType and IP protocol fields directly, which is important because those protocols have no ports at all, as noted in [[ARP]].

When you compared the two filter types in step 10, the display filter hid rows without deleting them, while the capture filter had already removed the DNS packets in step 3. That single comparison captures the whole distinction.

## Learning Outcomes

- [ ] Set BPF capture filters through Capture Options.
- [ ] Verified that discarded packets are absent from the saved file.
- [ ] Used host, net, port, protocol, and negation expressions.
- [ ] Compared BPF syntax with Wireshark display filter syntax.
- [ ] Explained why capture filters cannot match decoded payload fields.

## References

- [Wireshark Wiki: CaptureFilters](https://wiki.wireshark.org/CaptureFilters) — BPF syntax, examples, and common errors.
- [pcap-filter man page](https://www.tcpdump.org/manpages/pcap-filter.7.html) — authoritative BPF grammar from the tcpdump project.
- [Wireshark User Guide: Filtering Packets while Capturing](https://www.wireshark.org/docs/wsug_html_chunked/ChCapCaptureFilterSection.html) — official capture filter instructions.
- [Wireshark Wiki: DisplayFilters](https://wiki.wireshark.org/DisplayFilters) — contrast with display filters.
- [IANA Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml) — authoritative port assignments.
