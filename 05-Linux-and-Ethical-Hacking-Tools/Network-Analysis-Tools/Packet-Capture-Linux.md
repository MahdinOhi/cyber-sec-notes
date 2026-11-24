---
title: Packet Capture on Linux
aliases:
  - Linux Packet Capture
  - AF_PACKET Capture
  - libpcap Internals
tags:
  - packet-analysis
  - linux
  - capture
  - af_packet
  - libpcap
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Packet Capture on Linux

> [!info]+ Key idea
>
> On Linux, packet capture works because the kernel gives privileged programs a raw view of frames arriving at a network interface. The chain runs from the network interface card, through the driver and kernel socket layer, into libpcap, and finally into a tool such as tcpdump or Wireshark. Understanding this chain explains both what a capture can see and why it sometimes drops packets.

## What this note covers

This note explains the machinery underneath capture. It does not repeat the tcpdump or Wireshark command references, which live in the `tcpdump/` and `Wireshark/` subdirectories. Instead it answers the questions those tools hide: how does a frame get from the wire into a file, what is promiscuous mode, what are AF_PACKET sockets and ring buffers, and why do captures lose data. The methodology that this machinery supports is in [[Packet-Analysis-Fundamentals]].

## The capture pipeline at a glance

Every packet capture on a typical Linux system follows the same path. The diagram below names each stage; each is explained in the sections that follow.

```mermaid
flowchart TD
    NIC["Network interface card receives encoded signals"]
    DRV["Device driver places frames into a receive ring"]
    AF["Kernel AF_PACKET socket copies frames to user space"]
    LIB["libpcap wraps the socket and applies capture filters"]
    APP["Capture application decodes and writes output"]
    FILE["Capture file stored on disk"]
    NIC --> DRV
    DRV --> AF
    AF --> LIB
    LIB --> APP
    APP --> FILE
```

There are two important boundaries in this picture. The first is between the network interface card and the driver, where hardware and firmware decide which frames to accept. The second is between the kernel and user space, where frames are copied from kernel memory into the memory of the capture program. Packet loss can happen at either boundary, and at the disk at the end.

## Promiscuous mode

A network interface card normally accepts only frames addressed to its own MAC address, frames addressed to a multicast group it has joined, and broadcast frames. Everything else is discarded in hardware. This filtering is efficient for ordinary networking but useless for an analyst who wants to observe all traffic on a segment.

Promiscuous mode is a setting that tells the card to accept every frame it sees and pass it all to the driver. It does not guarantee that an analyst sees all traffic on a network. On a modern switched network, frames are delivered only to the port leading to their destination, so a promiscuous interface on a different port sees almost nothing. To observe traffic that is not addressed to the capture host, an analyst needs one of the following conditions.

- A hub or repeater is used, so every frame is repeated to every port. Hubs are obsolete but still appear in old labs.
- A switch port is configured as a mirror port, also called a SPAN port, which copies traffic from another port or VLAN to the capture port.
- A network tap is installed, which is a hardware device that passively copies the signal.
- The traffic is broadcast, multicast, or flooded because the switch does not yet know the destination MAC address.
- The analyst is capturing on the same host that is a party to the conversation, so the traffic naturally passes through its interface.

> [!note]+ Promiscuous mode and wireless
>
> On wireless interfaces the equivalent concept is monitor mode, which captures raw 802.11 frames including management and control frames rather than only data frames addressed to the host. Monitor mode is configuration dependent and is covered in the wireless module. promiscuous mode on an Ethernet interface and monitor mode on a wireless interface are not the same thing.

To check and set promiscuous mode from the command line, use `ip` or the older `ifconfig` tool:

```bash
# Show current interface flags, PROMISC indicates promiscuous mode
ip link show dev eth0

# Enable promiscuous mode
sudo ip link set eth0 promisc on

# Disable promiscuous mode
sudo ip link set eth0 promisc off

# The older tool prints PROMISC in its flags line
ifconfig eth0
```

`ip link show` prints the interface state and flags. The token `PROMISC` appears inside angle brackets when the mode is enabled. `ip link set dev eth0 promisc on` enables it, and must be run with sufficient privileges, normally root or the `CAP_NET_ADMIN` capability. `ifconfig` is deprecated on many distributions but still installed on some, and produces a flags line containing `PROMISC`. After changing the setting, verify it by running the show command again.

## AF_PACKET sockets

AF_PACKET, also called packet sockets, is the Linux kernel interface that lets a program receive raw frames before they are processed by the normal network protocol stack. It was introduced in the early Linux kernel and is the mechanism used by libpcap and therefore by tcpdump and Wireshark on Linux. The authoritative documentation is the `packet(7)` man page and the kernel's `Documentation/networking/packet_mmap.rst`.

A program creates an AF_PACKET socket with the `socket` system call, binds it to a specific interface using `bind`, and then reads frames with `recvfrom` or, when memory-mapped rings are used, by mapping kernel memory into the process. The three key parameters are the address family `AF_PACKET`, a socket type of either `SOCK_RAW` or `SOCK_DGRAM`, and a protocol number in network byte order.

- `SOCK_RAW` receives the complete frame including the link-layer header. This is what packet analysers use.
- `SOCK_DGRAM` receives the frame with the link-layer header removed, so only the network-layer payload is visible.
- The protocol argument is an EtherType such as `ETH_P_ALL` to receive every protocol, `ETH_P_IP` for IPv4, or `ETH_P_ARP` for ARP. These constants are defined in `linux/if_ether.h`.

```c
#include <sys/socket.h>
#include <linux/if_packet.h>
#include <linux/if_ether.h>
#include <arpa/inet.h>
#include <string.h>

int main(void) {
    int fd = socket(AF_PACKET, SOCK_RAW, htons(ETH_P_ALL));
    struct sockaddr_ll addr;
    memset(&addr, 0, sizeof(addr));
    addr.sll_family = AF_PACKET;
    addr.sll_protocol = htons(ETH_P_ALL);
    addr.sll_ifindex = 2;  /* replace with the real interface index */
    bind(fd, (struct sockaddr *)&addr, sizeof(addr));
    /* frames can now be read with recvfrom */
    return 0;
}
```

This minimal C example shows the shape of the API. `htons` converts the protocol constant to network byte order, because protocol identifiers in headers are stored big-endian. `sockaddr_ll` is the link-layer address structure used to bind the socket to one interface by its index. The interface index can be found with `ip link show` or with the `if_nametoindex` library function. This snippet is illustrative and intentionally omits error handling and the read loop; production code must check every return value.

> [!warning]+ Privileges matter
>
> Creating a raw AF_PACKET socket requires `CAP_NET_RAW`, and changing promiscuous mode requires `CAP_NET_ADMIN`. On distributions such as Ubuntu, members of the `wireshark` group or a dedicated capture group may be granted these capabilities through file capabilities on `/usr/bin/dumpcap`. Granting broad raw-socket access effectively allows a user to observe all traffic on the host, so it should be treated as a security-sensitive privilege.

## libpcap: the portable layer

libpcap is a library that provides a single application programming interface for packet capture across operating systems. On Linux it uses AF_PACKET underneath; on other systems it uses the appropriate native mechanism such as BPF on BSD. tcpdump, tshark, Wireshark, Snort, Zeek, and many other tools rely on it, which is why they share the same pcap file format and the same capture filter syntax.

libpcap performs several jobs.

- It opens a capture handle on a named interface or a saved file.
- It applies the capture filter, which is compiled into a BPF program and injected into the kernel so unwanted frames are discarded early. See [[Packet-Filtering-Fundamentals]].
- It manages buffers, reading batches of frames from the kernel into user space.
- It writes frames to a pcap or pcapng file with a standard header and timestamps.
- It reports statistics such as packets captured, packets received by the filter, and packets dropped by the kernel.

The following Python example uses Scapy, which relies on libpcap for live capture, to open an interface and count frames for a fixed number of packets. It is intentionally small; larger automation is in [[Packet-Analysis-Automation]].

```python
from scapy.all import sniff

def show(pkt):
    print(pkt.summary())

sniff(iface="eth0", prn=show, count=10, store=False)
```

`sniff` opens the interface, registers the callback `show`, and stops after ten frames. `prn` is the callback invoked for each frame, `count` is the number of frames to capture, and `store=False` prevents Scapy from keeping every frame in memory. In a lab, replace `eth0` with the interface name shown by `ip link`. Run this with sufficient privileges.

## Ring buffers and the TPACKET family

Copying every frame from kernel memory to user memory with a system call is expensive. At high packet rates the overhead of millions of system calls per second becomes the bottleneck. Linux solves this with memory-mapped ring buffers through the TPACKET protocols, sometimes written tpacket.

A ring buffer is a fixed region of memory shared between the kernel and the capture program. The kernel writes incoming frames into slots in the ring, and the program reads them by inspecting the shared memory, without a system call for each frame. The `PACKET_RX_RING` socket option creates the receive ring, and `mmap` maps it into the process address space. The application then uses `poll` or `select` to learn that new frames are available.

There are several versions of the TPACKET API. TPACKET_V1 was the original, TPACKET_V2 added nanosecond timestamps and a cleaner layout, and TPACKET_V3 added block-based reading that reduces the number of wake-ups by delivering many frames at once. libpcap can be asked to use the memory-mapped path, and modern versions do so where available. The kernel documentation in `Documentation/networking/packet_mmap.rst` is the authoritative reference for layout and options.

> [!important]+ Why rings matter for security tools
>
> High-speed intrusion detection systems depend on memory-mapped capture to avoid losing frames. When an IDS misses packets it can miss an attack, so enterprises carefully size rings, pin processes to CPU cores, and tune interrupts. The same principles apply to a student capturing a busy lab network, just at a smaller scale.

## Packet loss: causes and measurement

Packet loss in a capture means frames that arrived at the host but never reached the capture file or the analyser. It is distinct from network loss, which happens when frames never arrive at all. Confusing the two leads to wrong conclusions.

The main causes of capture loss are the following.

- The kernel socket buffer fills because the application does not read fast enough. This is the classic overflow and is reported as `dropped` by libpcap.
- The hardware receive ring on the network interface card overflows when frames arrive faster than the driver can move them into kernel memory. These losses are counted in driver statistics and may not appear in libpcap counters.
- The disk cannot keep up with the write rate, so the application blocks and stops draining the kernel buffer.
- The CPU is saturated by decoding or filtering, leaving no time to read new frames.
- A capture filter is compiled and applied late, so many frames are copied before being discarded.
- On virtual machines, the virtual switch and the host operating system add extra queues and scheduling delays that increase loss.

tcpdump prints a summary line when it exits, including the number of packets captured, received by the filter, and dropped by the kernel. The `-s` snaplen option controls how many bytes of each frame are captured; a small snaplen reduces load but may truncate the headers you need. The `-B` option on some builds sets the buffer size. To see interface-level drops, use `ip -s link` or `ethtool -S`.

```bash
# Show per-interface statistics including drops and overruns
ip -s link show dev eth0

# Show detailed driver statistics, look for rx_dropped and rx_no_buffer_count
sudo ethtool -S eth0 | grep -i -E 'drop|miss|overrun|no_buffer'

# Capture to a file with a large kernel buffer and report statistics on exit
sudo tcpdump -i eth0 -B 4096 -w /tmp/lab.pcap -c 1000
```

`ip -s link` prints counters such as received packets, errors, and dropped frames. `ethtool -S` prints driver-specific counters; names vary between hardware, so the grep pattern looks for common words. In the tcpdump command, `-i` selects the interface, `-B 4096` requests a large buffer where supported, `-w` writes to a file, and `-c 1000` stops after one thousand packets so the summary line is printed. After the capture, compare the captured count with the received count; any difference is evidence of loss.

> [!tip]+ Reducing loss in a lab
>
> Capture to a local SSD rather than a network share, keep the capture filter tight, avoid running visual dissectors in real time on a busy link, and close other heavy applications. For very busy links, consider a hardware tap and a dedicated capture host. Always record the dropped-packet count in your notes.

## Capture files and timestamps

libpcap writes a global header followed by one record per frame. The global header contains a magic number that identifies the file format and byte order, a version, a time zone correction, a snap length, and a link-layer type. The link-layer type matters because it tells the analyser how to decode the first header; Ethernet is type 1, raw IP is type 101, and Linux cooked capture is type 113. The pcap and pcapng formats are described in [[PCAP-Analysis]].

Timestamps are another source of subtle error. By default libpcap records the time at which the kernel delivered the frame to the socket, not the exact moment it arrived at the card. Hardware time stamping and Precision Time Protocol can provide more accurate timing, but most teaching labs use the default. When correlating captures with logs, allow for clock differences between hosts and synchronise clocks with NTP where possible.

## Security analysis of the capture mechanism itself

Capture is not passive in every respect, and the mechanism has its own attack surface.

- Enabling promiscuous mode changes interface behaviour and may be detected remotely in some circumstances. A defender should know which interfaces on important hosts are promiscuous.
- Raw sockets can be used to craft spoofed packets, not only to observe them. Limiting `CAP_NET_RAW` reduces this risk. A note on the defensive use of capabilities is in `02-System-Security/`.
- An attacker with access to a virtual machine host may be able to observe traffic of guest machines, so host isolation matters.
- A capture file is sensitive evidence. It may contain passwords, session tokens, and personal data. Store it encrypted and follow the chain-of-custody guidance in [[Network-Forensics-Packets]].
- High-rate capture can itself become a denial of service against the capture host by filling its disk or CPU. Size resources accordingly.

> [!warning]+ Detection and remediation
>
> Defenders can detect unexpected promiscuous interfaces by auditing interface flags with `ip link` and by monitoring for changes to `CAP_NET_RAW` and `CAP_NET_ADMIN` grants. Unexpected raw-socket processes can be found with process introspection tools and audit rules. Remediation is to remove unnecessary capabilities, restrict capture to dedicated monitoring hosts, and use switch port security and DHCP snooping to limit an attacker's ability to redirect traffic into a capture port.

## Practical verification checklist

After setting up a capture in an authorized lab, verify the following.

1. The chosen interface is up and has an address, confirmed with `ip addr show`.
2. Promiscuous mode is enabled if you intend to observe traffic not addressed to the host.
3. A test generator produces known traffic, such as a ping to another lab host.
4. The capture tool reports the expected number of packets and a dropped count of zero.
5. The capture file contains the expected protocols, verified with `tshark -r file.pcap -q -z io,phs`.
6. The file is stored in a location with enough free space and appropriate permissions.

If any check fails, stop and fix the capture before drawing conclusions about the network. A capture that silently drops frames is worse than no capture, because it looks authoritative.

## Advanced topics and failure scenarios

At enterprise scale, several refinements appear. PF_RING is a high-speed packet capture framework that uses a circular buffer shared between kernel and user space to reach very high rates. AF_XDP, part of the eBPF ecosystem, moves packets between the driver and user space while bypassing parts of the kernel network stack. DPDK goes further by driving the network card entirely from user space. These are specialised tools; the student should understand AF_PACKET and libpcap first, because they explain the common case and the meaning of the statistics these advanced systems report.

Virtualised environments introduce another failure mode. A virtual switch may not deliver all traffic to a capture virtual machine unless port mirroring or promiscuous mode is enabled on the virtual switch itself, not just inside the guest. Cloud environments often prohibit promiscuous capture entirely, so analysts rely on flow logs and VPC traffic mirroring instead. Recognising when capture is impossible is as important as knowing how to capture.

## Where to go next

Read [[Packet-Filtering-Fundamentals]] to learn how capture filters are compiled and applied, then [[PCAP-Analysis]] for the file format and parsing, and [[Ethernet-Frames]] for the first header a captured frame contains. Tool-specific commands are in the `tcpdump/` and `Wireshark/` subdirectories.

## References

- [packet(7) — Linux manual page](https://man7.org/linux/man-pages/man7/packet.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux kernel: packet_mmap.rst](https://www.kernel.org/doc/html/latest/networking/packet_mmap.html) — Linux kernel documentation, current. Accessed 2026-11-25.
- [libpcap documentation](https://www.tcpdump.org/pcap.html) — The tcpdump developers, current. Accessed 2026-11-25.
- [tcpdump man page](https://www.tcpdump.org/manpages/tcpdump.1.html) — The tcpdump developers, current. Accessed 2026-11-25.
- [iproute2 ip-link manual](https://man7.org/linux/man-pages/man8/ip-link.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [ethtool manual](https://man7.org/linux/man-pages/man8/ethtool.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux capabilities(7) — Linux manual page](https://man7.org/linux/man-pages/man7/capabilities.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Wireshark: Capture Interfaces and Promiscuous Mode](https://www.wireshark.org/docs/wsug_html_chunked/ChCapInterfaceSection.html) — Wireshark documentation team, current. Accessed 2026-11-25.
