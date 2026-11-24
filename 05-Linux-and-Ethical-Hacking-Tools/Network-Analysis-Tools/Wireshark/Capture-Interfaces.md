---
title: Capture Interfaces
aliases:
  - Wireshark Capture Interfaces
  - Network Interfaces for Capture
tags:
  - wireshark
  - tools
  - capture
  - interfaces
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Capture Interfaces

> [!info]+ Key idea
>
> A capture interface is the source of raw packets, usually a network card but also a loopback device, a virtual adapter, a wireless adapter in monitor mode, or even a pipe. Choosing the right interface and setting its options correctly decides what Wireshark can see before any filter is applied.

## Introduction

Before Wireshark can analyse traffic it must obtain packets from somewhere. That somewhere is called a capture interface. On a typical lab machine the interesting choices are the physical or virtual Ethernet adapter connected to the lab network and the loopback interface used by local processes. Understanding the differences matters because traffic visible on one interface may be invisible on another.

The concept comes from the early days of packet capture on Unix, when tools used the Berkeley Packet Filter (BPF) and the `tcpdump` program to read from a named device. Wireshark inherited that model through libpcap on Linux and macOS and through Npcap on Windows. The interface name you pass to TShark is the same name libpcap uses.

> [!warning]+ Authorized use only
>
> Use interfaces attached only to networks you own or are authorized to monitor. Prefer a host-only adapter on `192.168.56.0/24`, the loopback device, or a prepared capture file. Never capture on a public or third-party network to practise.

## Kinds of Capture Interface

Ethernet and virtual Ethernet adapters are the usual choice. On Linux a physical adapter might be named `eth0` or `enp0s3`, while a VirtualBox host-only adapter often appears as `enp0s8`. The old `eth0` naming is not guaranteed on modern distributions because systemd uses predictable network interface names. Always list interfaces rather than guessing.

Loopback is a special software interface named `lo` on Linux. Traffic between processes on the same host, such as a browser talking to a local web server on `127.0.0.1`, never leaves the machine and appears only on `lo`. It is ideal for safe lab exercises because nothing reaches an external network.

Wireless adapters can operate in two modes. In managed mode the adapter behaves like a normal client and sees only frames addressed to it. In monitor mode it records all frames on the channel, including management frames. Monitor mode is relevant to the wireless tools course and to [[Wireshark-Automation]] only in a lab with an owned adapter; it is not needed for ordinary Ethernet analysis. TShark supports monitor mode with `-I` on supported systems.

Other sources exist. A remote capture interface using the `rpcap://` protocol lets TShark read from another machine where an RPCAP daemon is running; this requires authentication with `-A` and should be confined to a lab. A FIFO or standard input can be used as a capture source with `-i -`, which is useful when another process produces pcap or pcapng data. These advanced sources are less common in learning labs.

## How the Kernel Delivers Packets

On Linux, libpcap opens a packet socket using the `AF_PACKET` address family and asks the kernel to deliver copies of frames that match a filter. If promiscuous mode is enabled, the adapter is told to accept frames whose destination MAC address is not its own, which is what allows a machine to observe traffic between two other hosts on the same segment. On switched networks this still only reveals broadcast, multicast, and traffic involving the host, unless a span port or tap is used.

Modern libpcap can use a memory-mapped ring buffer through `PACKET_MMAP`. The kernel writes packet data into a shared memory region and the capture program reads from it, avoiding a system call and a copy for each packet. This significantly reduces overhead on busy links. The same mechanism underlies the `-B` buffer-size option in TShark and dumpcap.

On Windows, Npcap provides the kernel driver and the same libpcap programming interface. Npcap is the maintained replacement for WinPcap, which is no longer developed. Wireshark 4.x requires Npcap for live capture on Windows.

## Listing Interfaces

```bash
# List interfaces visible to TShark with numeric indices and descriptions
tshark -D

# The same information from the capture engine
dumpcap -D

# Capture from a chosen interface by index or by name
tshark -i 1 -c 5
tshark -i lo -c 5

# Show the data link types supported by an interface
tshark -i lo -L
```

The `-D` option prints one interface per line with a number, a name such as `enp0s8`, and often a human-readable description. You can pass either the number or the name to `-i`. Using the name is clearer in scripts because numbering can change when hardware is added. The `-c 5` option stops after five packets, which keeps a lab capture short. The `-L` option lists link-layer types such as `EN10MB` for Ethernet or `RAW` for raw IP; these correspond to the `-y` option if you need to override the default.

In the graphical application, interfaces appear in the Capture section of the Welcome screen and in the Capture Options dialog. Selecting one and starting a capture is equivalent to a command such as `tshark -i enp0s8 -w lab-capture.pcapng`.

## Important Interface Options

Several options are set at the interface or capture level rather than in a filter.

Promiscuous mode is enabled by default for most interfaces. It allows the adapter to pass up frames not addressed to it. TShark disables it with `-p`. Disabling it reduces the amount of traffic seen, which can be useful for confirming what the host itself receives, but it does not guarantee that only host traffic appears because broadcast and multicast are still delivered.

Snapshot length, set with `-s`, limits how many bytes of each packet are stored. A value of zero, the default, means the full packet is captured up to a large internal maximum. In a lab, a small snapshot length such as 96 bytes can reduce file size while preserving Ethernet, IP, and TCP headers; it will discard application payloads, so it is unsuitable when you need to read HTTP or DNS content.

Buffer size, set with `-B` in MiB, controls how much data the capture driver can hold before the application reads it. If Wireshark reports dropped packets, increasing this value is the first remedy.

The link-layer type, set with `-y`, tells the dissector how to interpret the first bytes of each frame. Wireshark normally detects this correctly. Overriding it is necessary only when reading an unusual source such as raw IP.

```bash
# Short capture with a small snapshot length and a larger kernel buffer
tshark -i lo -s 96 -B 4 -c 20 -w lab-short.pcapng

# Non-promiscuous capture on the lab adapter
tshark -i enp0s8 -p -a duration:10 -w lab-nonpromisc.pcapng

# Read pcap data supplied on standard input by another process
cat lab-short.pcapng | tshark -i - -T fields -e frame.number
```

The `-a duration:10` option is an autostop condition that ends the capture after ten seconds. The last example reads a prepared pcapng file from standard input to illustrate the pipe source. The data supplied on a pipe must be valid pcap or pcapng with the same byte order as the capturing host.

## Link-Layer Type and Decoding

The link-layer type determines which dissector starts the chain. An Ethernet capture begins with the Ethernet dissector, which reads the EtherType and passes the payload to IPv4, IPv6, ARP, or another protocol. A raw IP capture starts directly at IP. A Linux cooked capture, often produced on some virtual interfaces, uses a different pseudo-header. If the link type is wrong, the protocol tree will show malformed data or nothing meaningful.

You can confirm the link type of a saved file with `capinfos`.

```bash
capinfos lab-short.pcapng
```

The output includes a line reporting the link-layer type, along with packet count, capture duration, and file size. Record this when a capture decodes unexpectedly.

## Prepared PCAP Exercise: Choosing an Interface

The following exercise uses only traffic you generate locally. It demonstrates the difference between loopback and a host-only adapter without touching an external network.

1. Start a local HTTP server in a lab directory with `python3 -m http.server 8000 --bind 127.0.0.1`.
2. In a second terminal, capture twenty packets from loopback with `tshark -i lo -c 20 -w lab-loopback.pcapng`.
3. In a third terminal, request the page with `curl http://127.0.0.1:8000/`.
4. Stop the capture when it completes, then open the file and apply the display filter `http` with `tshark -r lab-loopback.pcapng -Y http`.
5. Repeat the capture on the host-only adapter `enp0s8` while requesting an address on `192.168.56.0/24` from a second lab VM. Compare which file contains the HTTP exchange.

```mermaid
flowchart TD
    A["Local client requests 127.0.0.1"] --> B["Traffic appears on lo only"]
    C["Lab VM requests 192.168.56.x"] --> D["Traffic appears on host-only adapter"]
    B --> E["Capture with the matching interface"]
    D --> E
    E --> F["Dissect and verify with a display filter"]
```

The point of the exercise is that interface choice, not the display filter, decides whether the traffic is present at all. A display filter can only select from packets that were captured.

## TShark Interface Automation with Python

For repeated labs, a small Python script can enumerate interfaces and verify that a named interface exists before capturing. The script calls `tshark -D` and parses the numbered output.

```python
"""List TShark capture interfaces and check that a chosen one is present."""
import re
import subprocess

WANTED = "lo"

result = subprocess.run(
    ["tshark", "-D"], capture_output=True, text=True, check=True
)

interfaces = {}
for line in result.stdout.splitlines():
    match = re.match(r"^(\d+)\.\s+(\S+)\s*(.*)$", line)
    if match:
        number, name, description = match.groups()
        interfaces[name] = (number, description.strip())

for name, (number, description) in interfaces.items():
    print(f"{number}: {name} {description}")

if WANTED in interfaces:
    print(f"Interface {WANTED} is available with index {interfaces[WANTED][0]}")
else:
    raise SystemExit(f"Interface {WANTED} was not found")
```

The regular expression matches the numbered format printed by `tshark -D`: a number, a dot, whitespace, the interface name, and an optional description. Building a dictionary keyed by name avoids relying on numeric indices, which can change. The script is read-only and safe.

A second automation pattern captures a fixed number of packets with a capture filter and then parses the resulting JSON for interface metadata.

```python
"""Capture a short lab trace and read interface statistics from pcapng JSON."""
import json
import subprocess

command = [
    "tshark", "-i", "lo", "-c", "10",
    "-f", "tcp port 8000",
    "-w", "lab-iface.pcapng",
]
subprocess.run(command, capture_output=True, text=True, check=True)

info = subprocess.run(
    ["capinfos", "-c", "lab-iface.pcapng"],
    capture_output=True, text=True, check=True,
)
print(info.stdout.strip())

packets = subprocess.run(
    ["tshark", "-r", "lab-iface.pcapng", "-T", "json"],
    capture_output=True, text=True, check=True,
)
data = json.loads(packets.stdout)
print(f"Parsed {len(data)} packets from the prepared capture")
```

Here `-f` sets a capture filter, described fully in [[Capture-Filters]]. `capinfos -c` prints the packet count. The JSON parse shows how the same file can be handed to TShark for structured analysis.

## Permissions and Common Errors

Permission failures are the most frequent interface problem. Typical messages say that the interface cannot be opened or that the process lacks permission. Remedies are:

- Check `getcap /usr/bin/dumpcap`. If no capabilities are set, install Wireshark from the official package and follow the distribution guidance for capture permissions.
- Do not work around permission errors by running the GUI as root. If a privileged helper is used, let it do the capture.
- On a fresh virtual machine, confirm that the adapter is connected and enabled in the hypervisor settings. A disconnected adapter may not appear in `tshark -D`.
- If TShark reports that no interfaces were found, check that libpcap or Npcap is installed.

Other errors include selecting the wrong interface and seeing an empty capture, using a snapshot length too small to include application data, and capturing on a wireless adapter in managed mode when management frames were expected.

## Security and Privacy Considerations

Capturing on an interface exposes every frame the adapter receives in promiscuous mode. Even in a lab, avoid leaving a capture running unattended. Name-resolution features can generate DNS traffic from the analysis host; disable them for sensitive captures, as explained in [[Name-Resolution]]. Store capture files with restrictive permissions and remove them after the exercise, because reassembled streams may contain credentials from lab services.

Remote capture with `rpcap://` deserves extra care. Use it only against a lab machine you control, require authentication, and never expose the RPCAP daemon to an untrusted network.

## Performance Notes

On a busy interface, dropped packets are reported at the end of a TShark capture and in the GUI status area. Increase `-B`, enable a capture filter to reduce volume, and write to a local solid-state disk. If drops persist, the host may simply be too slow for the link rate, in which case a dedicated capture appliance or hardware tap is appropriate. For learning labs with a few hosts this is rarely an issue.

## Summary

The capture interface is the gateway to everything Wireshark does. List interfaces with `tshark -D`, prefer loopback or a host-only lab adapter, choose promiscuous mode and snapshot length deliberately, and verify the link type with `capinfos`. Remember that the interface decides which packets exist, while filters decide which of those packets are shown.

## Worked Example: Choosing the Right Interface

A lab has two VMs on a host-only network and a local web server on the analysis machine. Three different questions require three different interfaces.

To inspect the browser talking to the local server on `127.0.0.1:8000`, capture on `lo`. Those packets never reach the physical or virtual Ethernet adapter, so a capture on `enp0s8` shows nothing. The loopback interface is also the safest choice for learning because no traffic leaves the host.

To inspect traffic between the two lab VMs, capture on the host-only adapter `enp0s8`. Promiscuous mode is normally enabled, but on a switched or virtual network this still only exposes broadcast traffic and traffic involving the capturing machine. If you need to observe a conversation between the other two VMs, use a port mirror or a capture on one of the participants.

To inspect traffic leaving the lab through a router, capture on the interface that connects to that router, with a capture filter restricted to the lab subnet. Never capture broadly on an interface that carries traffic outside your authorized scope.

A quick verification sequence confirms the choice:

```bash
tshark -D
tshark -i lo -c 5
tshark -i enp0s8 -c 5
```

If the first command shows a different interface name than expected, use the name from its output rather than a name from a tutorial. Predictable interface naming means `eth0` is not guaranteed.

## Special Interface Cases

A Linux bridge interface presents traffic passing through the bridge, but the individual member interfaces may see the same frames. Capturing on both can produce duplicates. If you need one clean view, choose the bridge or a single member deliberately and record the choice.

Virtual interfaces created by container or virtualisation software often appear with names such as `veth` or `virbr`. They can be useful for observing traffic between a host and a container, but they may use a different link-layer type. Check with `capinfos` after capture, as described in [[PCAP-File-Formats]].

A monitor-mode capture on a wireless adapter records management frames that a managed-mode adapter never sees. It also disassociates the adapter from its network on many systems, so keep a second adapter if you need network access while capturing. This topic belongs to the wireless tools course; for ordinary protocol analysis, use Ethernet or loopback.

Remote capture through `rpcap://` extends the same interface model across a network. It requires an RPCAP daemon and authentication, and it should only be used against a lab machine you control. The `-A` option supplies credentials, which should be dummy lab credentials only.

## Common Mistakes

Selecting the wrong interface is the most common error, and it produces a file that is empty rather than an error message. Always test with a short unfiltered capture before assuming a tool is broken.

Using a display filter to fix an interface mistake is impossible. If the packets were not captured, no filter can recover them. This is the same principle described in [[Capture-Filters]].

Setting a small snapshot length to save space silently removes payloads. Use the default unless you only need headers and have confirmed that application content is irrelevant.

Finally, running the whole application as root to gain capture permission is unnecessary. Grant capabilities to `dumpcap` and keep analysis unprivileged.

## References

- [Wireshark User's Guide, Capturing Live Network Data](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [dumpcap(1) manual page](https://www.wireshark.org/docs/man-pages/dumpcap.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [capinfos(1) manual page](https://www.wireshark.org/docs/man-pages/capinfos.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark CaptureFilters wiki](https://gitlab.com/wireshark/wireshark/-/wikis/CaptureFilters) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark wiki home](https://gitlab.com/wireshark/wireshark/-/wikis/home) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark official website](https://www.wireshark.org/) — Wireshark Foundation, current. Accessed 2026-11-25.
