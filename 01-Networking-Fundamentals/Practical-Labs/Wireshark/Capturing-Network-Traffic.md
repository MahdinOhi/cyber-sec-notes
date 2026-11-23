---
title: Capturing Network Traffic
aliases:
  - Starting a Wireshark Capture
  - Live Packet Capture
  - Capture Options
tags:
  - networking
  - wireshark
  - lab
  - capture
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Capturing Network Traffic

> [!info]+ Key idea
>
> A capture is a recording of frames passing an interface, saved so you can study them later. Choosing the right interface, enabling promiscuous mode, and saving the file correctly are the skills that make every later lab possible.

## Objective

By the end of this lab you will start and stop a live capture on an authorized interface, generate traffic on demand, and save the result in pcapng format. You will also explain what promiscuous mode changes and why capture filters must be chosen before recording begins.

## Prerequisites

Read these theory notes first:

- [[Introduction-to-Computer-Networking]] — the basic idea of devices exchanging messages.
- [[Network-Devices]] — NICs, switches, and how a network interface connects you to a network.
- [[Unicast-Broadcast-Multicast-and-Anycast]] — why some frames are sent to everyone.
- [[OSI-Model]] — where frames and packets sit in the layered model.
- [[ICMP]] — the protocol behind the `ping` command you will use to generate traffic.

You also need Wireshark installed as described in [[Wireshark-Installation-and-Interface]], plus permission to capture on the chosen network.

## Lab Environment

Use a personal virtual machine on an internal or host-only virtual network, or your own computer on your own home network. The goal is to generate only ordinary traffic such as a ping and a web request.

> [!warning]+ Authorized use only
>
> Capture only on networks you own or are authorized to monitor. Promiscuous mode can expose other people's traffic on a shared segment, so never enable it on a network where you lack permission. On a switched network you usually see only your own unicast traffic plus broadcasts, which is the safest setup for a beginner.

## Step-by-Step Procedure

1. Open Wireshark. On the start screen, look at the interface list and its activity graph. Pick the interface that shows traffic when you browse the web.
2. Instead of double-clicking, open Capture → Options to see the full settings dialog. This is where you control the capture before it starts.
3. In the top area, tick the interface you want. Confirm that "Enable promiscuous mode" is ticked. Leave "Enable monitor mode" off unless you are deliberately capturing Wi-Fi management frames, which is outside this lab.
4. In the Capture filter field, type `icmp` for this first run. This keeps only ping traffic so the result is easy to read.
5. Set "Update list of packets in real time" if you want to watch packets arrive. Leave "Automatic scrolling" on so the newest row stays visible.
6. Under "Output", leave "Use temporary file" selected for now. You will save a permanent file at the end. If you expect a long capture, you can set a file size limit and a number of files to create a ring buffer (a set of files that overwrite the oldest when full).
7. Click Start. The status bar turns red and shows a packet counter, and the title bar shows the interface name.
8. Generate traffic from a terminal. On Windows or Linux run `ping 192.168.1.1` (replace with your own gateway address) and press Ctrl+C after four replies. On Linux you can also use `ping -c 4 192.168.1.1`.
9. Return to Wireshark and watch rows appear. Click the red square stop button when you have enough packets.
10. Choose File → Save As, select a folder you own, enter `icmp-lab.pcapng`, and click Save. Keep pcapng as the format because it stores extra metadata and multiple interfaces.

The workflow is shown below. Notice that the capture filter is applied at the very beginning, while analysis happens only after the file exists.

```mermaid
flowchart TD
    A[Choose interface in Capture Options] --> B[Enable promiscuous mode]
    B --> C[Set capture filter: icmp]
    C --> D[Click Start]
    D --> E[Generate traffic with ping]
    E --> F[Click Stop]
    F --> G[Save as pcapng]
    G --> H[Analyze with display filters]
```

> [!note]+ Capture and display filters are different tools
>
> A capture filter uses libpcap/BPF syntax and runs before any packet is written to disk. A display filter uses Wireshark syntax and runs afterwards. If you forget a capture filter, the packets are still on screen and you can use a display filter instead. If a capture filter dropped them, no display filter can bring them back.

## Commands and Filters

Commands to generate harmless traffic in the lab:

```bash
# Linux: send exactly four ICMP echo requests, then stop
ping -c 4 192.168.1.1

# Windows Command Prompt: send four echo requests and exit
ping -n 4 192.168.1.1
```

The `-c` and `-n` flags both mean "send four requests". Replace the address with your own default gateway, which you can find with `ip route` on Linux or `ipconfig` on Windows.

Capture filters in BPF syntax, entered in Capture → Options:

```text
icmp                    # keep only ICMP packets, ideal for a ping lab
port 53                 # keep only traffic using port 53, normally DNS
tcp port 80             # keep only TCP traffic on port 80, normally HTTP
not port 22             # keep everything except SSH traffic on port 22
host 192.168.1.10       # keep packets where that address is source or destination
```

Each filter reduces what gets recorded. `icmp` matches the protocol field in the IP header. `port 53` matches either source or destination port equal to 53. `not port 22` is useful on a machine where SSH noise would otherwise fill the capture.

Display filters for after the capture:

```text
icmp                    # show only ICMP rows
ip.addr==192.168.1.1    # show packets with that address as source OR destination
icmp.type==8            # show only echo requests
icmp.type==0            # show only echo replies
```

Beware the common trap with `ip.addr`: it matches both the source and the destination fields, so a filter for one host shows traffic in both directions. Use `ip.src==` or `ip.dst==` when direction matters.

## Expected Observations

With the `icmp` capture filter, the packet list contains only ICMP rows. A typical echo exchange looks like this:

| No. | Time | Source | Destination | Protocol | Info |
|---|---|---|---|---|---|
| 1 | 0.000000 | 192.168.1.10 | 192.168.1.1 | ICMP | Echo (ping) request id=0x0001, seq=1 |
| 2 | 0.001204 | 192.168.1.1 | 192.168.1.10 | ICMP | Echo (ping) reply id=0x0001, seq=1 |
| 3 | 1.003110 | 192.168.1.10 | 192.168.1.1 | ICMP | Echo (ping) request id=0x0001, seq=2 |
| 4 | 1.004355 | 192.168.1.1 | 192.168.1.10 | ICMP | Echo (ping) reply id=0x0001, seq=2 |

Four pings produce eight packets. In the details pane, expanding the Internet Control Message Protocol section shows the Type field as 8 for a request and 0 for a reply, plus an identifier and sequence number that pair each request with its reply. Expanding IPv4 above it shows the source and destination addresses. The packet bytes pane shows the header as hexadecimal, starting with `45 00` for a typical IPv4 header.

If you remove the capture filter and browse a website instead, you will also see DNS, TCP, and TLS rows. That expected variety is exactly why the next labs use display filters to focus on one protocol at a time.

## Explanation of Results

Each request/reply pair demonstrates [[ICMP]], which is introduced in the protocol notes and used by the `ping` utility to test reachability. The reply comes back with source and destination addresses swapped, which is how you confirm that the far end answered. The identifier and sequence number let your operating system match replies to the correct outstanding request, even if packets arrive out of order.

Promiscuous mode matters because a network card normally accepts only frames addressed to its own MAC address (the hardware address of the interface) or to a broadcast address. Promiscuous mode tells the card to pass every frame it sees up to the capture driver. On a modern switched network this mostly means your own traffic and broadcasts, because a switch forwards unicast frames only to the port that owns the destination MAC address, a behavior explained in [[Network-Devices]].

The save step creates a pcapng file (packet capture next generation, the modern capture file format). Saving early is good practice because a live capture disappears when you close Wireshark.

> [!tip]+ Reading the time column
>
> By default the Time column shows seconds since the capture started. You can change this in View → Time Display Format to show the absolute wall-clock time, which is more useful when you correlate a capture with log files.

## Learning Outcomes

- [ ] Selected the correct interface and started a live capture through Capture Options.
- [ ] Explained promiscuous mode and when it is safe to enable.
- [ ] Generated controlled ICMP traffic and observed request/reply pairs.
- [ ] Saved a capture as a pcapng file.
- [ ] Distinguished a BPF capture filter from a Wireshark display filter.

## References

- [Wireshark User Guide: Capturing Live Network Data](https://www.wireshark.org/docs/wsug_html_chunked/ChapterCapture.html) — official instructions for capture options and interfaces.
- [Wireshark Wiki: CaptureFilters](https://wiki.wireshark.org/CaptureFilters) — BPF syntax and examples.
- [Wireshark man page: dumpcap](https://www.wireshark.org/docs/man-pages/dumpcap.html) — the capture engine behind Wireshark, including ring buffer options.
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — the specification for the echo request and reply messages.
- [RFC 1122: Requirements for Internet Hosts](https://www.rfc-editor.org/rfc/rfc1122) — host behavior including ICMP processing.
