---
title: Packet Capture with tcpdump
aliases:
  - tcpdump Capture Process
  - Capturing Packets
  - Live Capture tcpdump
tags:
  - linux
  - tcpdump
  - packet-capture
  - libpcap
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Packet Capture with tcpdump

> [!info]+ Key idea
>
> A live capture is a race between arriving packets and the program reading them out of a finite kernel buffer. tcpdump gives you three controls over that race: the interface and its mode, a limit on how many packets to read with `-c`, and the size of the buffer with `-B`. Understanding the race explains packet loss better than any single option does.

## What live capture actually means

When tcpdump captures live traffic, it does not intercept packets in the way a firewall does. Instead it asks the kernel for a copy of packets as they pass a chosen interface. The original packet continues on its normal path through the network stack; the capture is a parallel copy. This is why a capture usually does not disturb the traffic being observed, and why it can see packets addressed to other machines when the interface is in promiscuous mode.

The sequence for every packet is short but important. The network interface card receives a frame and raises an interrupt. The driver moves the frame into kernel memory. The kernel's packet capture hook sees the frame and tests it against the compiled filter. If the filter accepts it, the kernel copies the packet bytes into a capture buffer. libpcap reads from that buffer in a loop and hands each packet to tcpdump. tcpdump prints or saves it.

```mermaid
flowchart TD
    A["Frame arrives at NIC"] --> B["Driver raises interrupt"]
    B --> C["Kernel stores frame in socket buffer"]
    C --> D["BPF filter test"]
    D -->|Reject| E["Discard no copy made"]
    D -->|Accept| F["Copy into capture ring buffer"]
    F --> G{"Buffer full"}
    G -->|Yes| H["Packet dropped counter increases"]
    G -->|No| I["libpcap read loop dequeues packet"]
    I --> J["tcpdump parses and prints"]
    J --> K{"Packet count equals -c"}
    K -->|Yes| L["Exit and print summary"]
    K -->|No| I
```

Every arrow in this diagram is a potential bottleneck. The interrupt and driver step is limited by hardware. The BPF test is limited by CPU. The copy into the ring buffer is limited by memory bandwidth. The read loop is limited by how fast tcpdump can parse and print. Any one of these can be the point where packets are lost.

## Promiscuous mode and the -p option

By default libpcap puts a live capture interface into promiscuous mode. Promiscuous mode tells the network card to accept every frame it sees on the wire, not only frames addressed to its own MAC address or to broadcast and multicast addresses. Without promiscuous mode, a machine on a typical switched network would only capture traffic addressed to itself, which would make most capture work useless.

The `-p` option disables this behaviour. Its syntax is simply `-p` with no argument; the long form is `--no-promiscuous-mode`.

```bash
# Capture only traffic the interface would normally accept
tcpdump -n -p -i eth0

# Default behaviour, with promiscuous mode enabled by libpcap
tcpdump -n -i eth0
```

The effect of `-p` is that only packets destined for the capturing host, broadcast packets, and multicast packets the host has joined are captured. The privilege requirement is unchanged: opening the capture socket still needs root or CAP_NET_RAW on Linux. The output format is identical; only the set of packets differs.

> [!warning]+ -p is not a host filter
>
> The manual page explicitly warns that `-p` cannot be used as a shorthand for `ether host <your-mac>` or `ether broadcast`. The interface may already be in promiscuous mode for another reason, and the exact set of accepted frames depends on driver and switch behaviour. If you need a precise packet set, write a precise filter expression instead.

Common errors with `-p` are usually surprises rather than messages. A student captures on a machine that is not the destination of the traffic and sees almost nothing, then assumes tcpdump is broken. The verification step is to compare a capture with and without `-p` on the same interface while generating known traffic, such as a ping from another lab machine. On a switch, you will also discover that promiscuous mode alone does not reveal traffic between two other hosts; that requires a hub, a span port, or an ARP manipulation technique that belongs only in an authorized lab.

## Limiting a capture with -c

The `-c` option stops tcpdump after a specified number of packets. Its syntax is `-c count`, where count is a positive integer. It works both for live captures and when reading a savefile with `-r`.

```bash
# Capture exactly 20 packets then exit
sudo tcpdump -i eth0 -n -c 20

# Read only the first 50 packets of a saved file
tcpdump -n -r session.pcap -c 50

# Combine a count with a filter
sudo tcpdump -i eth0 -n -c 10 -- 'icmp'
```

The effect is that tcpdump exits cleanly after the count is reached, prints its usual summary, and returns a normal exit status. This clean termination is what makes `-c` essential for scripts. Without it, a background tcpdump process would run until explicitly killed, which is harder to manage reliably.

Required privileges depend on the source: a live interface needs elevated privilege, a savefile does not. Expected output is the normal per-packet lines followed by the three-line summary of captured, filtered, and dropped packets.

There is an important interaction with the `--skip` option. If `--skip count` is used, the `-c` count begins after the skipped packets. The `--skip` option discards the first N packets before writing or printing, which is occasionally useful when you only want later packets of a long conversation.

Common errors include passing a non-numeric value or a negative number, which produces an option parsing error, and expecting `-c` to limit bytes rather than packets. The verification is straightforward: count the printed lines. Note that with verbose output a single packet may span several terminal lines, so counting terminal lines is not the same as counting packets; use `--number` to place an explicit packet index at the start of each line.

> [!tip]+ Bounded captures are safer captures
>
> In a lab, always consider using `-c`. It prevents a runaway capture from filling a disk when writing to a file with `-w`, and it guarantees that an automated script will finish.

## Sizing the buffer with -B

The `-B` option sets the operating system capture buffer size. Its syntax is `-B buffer_size`, and the value is interpreted in units of KiB, meaning 1024 bytes. The long form is `--buffer-size=buffer_size`.

```bash
# Set a 4 MiB kernel capture buffer
sudo tcpdump -i eth0 -n -B 4096

# A large buffer for a busy link
sudo tcpdump -i eth0 -n -B 16384 -w busy.pcap
```

The effect is to give the kernel more room to hold packets while tcpdump is busy parsing or while the CPU is otherwise occupied. A larger buffer does not make the network faster and does not make tcpdump read faster. It only increases the burst the system can absorb before packets are discarded. Required privileges are the same as for any live capture.

There is no output specific to `-B`; you verify its effect indirectly through the dropped-packet counter at the end of a capture. If drops fall to zero after increasing the buffer, the buffer was the bottleneck. If drops remain high, the bottleneck is elsewhere, perhaps the filter complexity, the snap length, or the rate at which tcpdump prints to a slow terminal.

Common errors include allocating an excessively large buffer on a memory-constrained virtual machine, which can cause the capture to fail to start or the system to swap heavily. Linux also imposes limits on how much memory a user can lock for socket buffers, controlled by the `net.core.rmem_max` sysctl and the RLIMIT_MEMLOCK resource limit. If you request a buffer larger than the kernel permits, libpcap may silently use a smaller value or return an error, depending on the platform.

> [!note]+ The buffer is in the kernel, not in tcpdump
>
> `-B` does not allocate a user-space queue inside tcpdump. It sizes the kernel-side capture buffer that libpcap reads from. This is why its benefit is limited by kernel memory limits and why it interacts with snap length: each packet in the buffer consumes space according to how many bytes were captured.

## Measuring and interpreting packet loss

At the end of a capture tcpdump prints three numbers. Packets captured is the count tcpdump actually received and processed. Packets received by filter is platform-dependent and may or may not include packets that failed the filter. Packets dropped by kernel is the number of packets the capture mechanism discarded because the buffer was full; if the operating system does not report this, the value is shown as zero.

```text
Illustrative summary only, not captured from a real session:

12345 packets captured
13100 packets received by filter
755 packets dropped by kernel
```

The drop counter is the number to watch. A nonzero value means your capture is incomplete. It does not necessarily mean the filter is wrong or that tcpdump crashed; it means the system could not keep up. The most common causes are a very high packet rate, a large snap length, printing to a slow terminal, running other CPU-heavy tasks at the same time, and a buffer that is too small.

The fixes follow from the causes. Narrow the filter so fewer packets need to be copied. Reduce the snap length with `-s` if you do not need full payloads. Increase the buffer with `-B`. Write to a file with `-w` instead of printing to the screen, because printing is surprisingly expensive. Use `-U` if you need each packet flushed to the output immediately but still want file output. Run the capture on a machine with adequate CPU and avoid doing other work at the same time.

> [!important]+ Zero drops is the verification target
>
> A capture with missing packets can lead to completely wrong conclusions. If you are counting packets, detecting a scan, or measuring a protocol, always check the drop counter and repeat the capture with adjusted settings if it is nonzero. A capture you cannot trust is worse than no capture.

## Capture limitations you cannot tune away

Some limitations are structural. A capture on a switched network sees only the traffic that reaches the capturing port; promiscuous mode does not defeat switching. Wireless capture is constrained by which channel and frequency the adapter is tuned to, and monitor mode support depends on both hardware and driver. The `any` pseudo-interface on Linux captures from all regular interfaces but is not promiscuous and presents a cooked link-layer header that lacks some low-level detail.

Timestamps are another limitation. The kernel applies a timestamp when it processes the packet, not at the instant the signal arrives at the interface. Interrupt delays and scheduling mean the recorded time can be slightly later than the true arrival time. For precise timing analysis this matters; for most learning and troubleshooting it does not.

Encryption changes what you can see. On an encrypted Wi-Fi network, tcpdump sees encrypted frames and cannot show the TCP or HTTP headers inside. On a wired network, an encrypted tunnel such as TLS hides application data from tcpdump even though the TCP and IP headers remain visible. Capturing a packet is not the same as understanding its payload.

Finally, tcpdump reports each packet independently. It does not reorder packets, does not reassemble fragmented IP datagrams into a single view, and does not reconstruct TCP streams. Those tasks belong to Wireshark and other analysers.

## Practical workflow for a lab capture

A disciplined capture follows a repeatable sequence. First, define the question you want the capture to answer. Second, choose the interface and confirm it is up. Third, write the narrowest filter that captures the relevant packets. Fourth, compile the filter with `-d` to catch syntax errors before capturing. Fifth, run a short test capture with `-c` and check the output. Sixth, run the real capture, writing to a file if you will analyse it later. Seventh, read the summary and verify that drops are acceptably low.

```bash
# 1. Find candidate interfaces
tcpdump -D

# 2. Check the chosen interface is up
ip link show eth0

# 3. Compile and inspect the filter before using it
tcpdump -d -i eth0 -- 'tcp port 80'

# 4. Short test capture
sudo tcpdump -i eth0 -n -c 5 -- 'tcp port 80'

# 5. Real capture to a file with a generous buffer
sudo tcpdump -i eth0 -n -B 4096 -w web.pcap -- 'tcp port 80'
```

## Automation of capture runs

For automated environments, a bounded capture with a filter and a file output is predictable. A Bash wrapper can create a timestamped filename, run the capture with a packet count, and record the exit status. A Python version can use `subprocess.run` with a timeout as a second safety net, because `-c` only counts packets and a quiet network could otherwise leave the process running indefinitely.

```python
import subprocess
import datetime

stamp = datetime.datetime.now().strftime("%Y%m%d-%H%M%S")
outfile = f"lab-{stamp}.pcap"
cmd = ["sudo", "tcpdump", "-i", "eth0", "-n", "-B", "4096",
       "-c", "200", "-w", outfile, "--", "icmp"]
result = subprocess.run(cmd, capture_output=True, text=True, timeout=60)
print("exit status:", result.returncode)
print(result.stderr)
```

This example assumes passwordless sudo or an already-root process, which is acceptable in an isolated lab but should not be assumed on a production host. The `timeout` argument protects against a network with too little traffic to reach the packet count. The stderr stream contains the summary and any errors, because tcpdump writes diagnostics there. A fuller treatment of parsing the resulting file is in tcpdump-Automation.

## Security considerations

Promiscuous capture can expose credentials and other sensitive data that travels in clear text on the local network. That is a reason to handle capture files carefully: store them in a protected directory, avoid copying them to shared locations, and delete them when the lab is finished. A capture file is evidence and may contain passwords, session cookies, and personal data even in a lab if real accounts are used. Use dummy credentials in all exercises.

From a defensive viewpoint, the ability to detect a sniffer matters. A process holding a raw capture socket, an interface unexpectedly in promiscuous mode, and audit events for CAP_NET_RAW use are all indicators. On Linux, `ip link` can show the PROMISC flag on an interface, and audit frameworks can be configured to log socket calls.

## Cleanup and verification

After a lab capture, stop the process if it is still running, with Ctrl+C or a SIGTERM. Confirm that the file exists and is readable, check its size, and read the summary output for drops. If the interface was put into monitor mode for wireless work, restore managed mode. Delete capture files that contain test data once the analysis is complete.

## Summary

Live capture is a pipeline of copy, buffer, read, and print. Promiscuous mode controls which frames reach the pipeline, `-c` bounds how many packets are read, and `-B` controls how much burst the buffer can absorb. Packet loss is measured, not guessed, using the summary that tcpdump prints at exit. A careful capture is narrow, bounded, buffered, and verified.

## References

- [tcpdump(1) manual page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump and libpcap developers, version 5.0.0-PRE-GIT manual page, updated 20 November 2026. Accessed 2026-11-25.
- [pcap(3PCAP) manual page](https://www.tcpdump.org/manpages/pcap.3pcap.html) — tcpdump and libpcap developers, current. Accessed 2026-11-25.
- [Linux AF_PACKET documentation](https://www.kernel.org/doc/Documentation/networking/packet_mmap.txt) — Linux kernel documentation, current. Accessed 2026-11-25.
- [Linux socket(7) manual page](https://man7.org/linux/man-pages/man7/socket.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Ubuntu tcpdump package documentation](https://packages.ubuntu.com/noble/tcpdump) — Ubuntu, 24.04 LTS. Accessed 2026-11-25.
- [Wireshark Capture Filters documentation](https://www.wireshark.org/docs/wsug_html_chunked/ChCapCaptureFilterSection.html) — Wireshark developers, version 4.x. Accessed 2026-11-25.
