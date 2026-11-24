---
title: Ring Buffers and Capture Loss in tcpdump
aliases:
  - tcpdump -B Buffer
  - Packet Drop Analysis
  - Capture Buffer Sizing
tags:
  - linux
  - tcpdump
  - packet-capture
  - performance
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Ring Buffers and Capture Loss in tcpdump

> [!info]+ Key idea
>
> The kernel places captured packets into a fixed circular buffer that libpcap reads. If packets arrive faster than they are consumed, the buffer wraps and new packets are discarded, which tcpdump reports as packets dropped by kernel. `-B` sizes that buffer in KiB, but it is only one of several knobs that control loss.

## Why a ring buffer is needed

A network interface can receive packets far faster than a user-space program can process them. A gigabit link at line rate can deliver well over a million small packets per second. No general-purpose program can print or parse each one in real time without help. The kernel therefore provides a staging area where packets wait briefly until the capture program reads them.

The staging area is a ring buffer, also called a circular buffer. It has a fixed size and two positions: one where the kernel writes new packets and one where the reader consumes them. When the writer reaches the end of the memory area, it wraps around to the beginning. If the writer catches up with the reader, there is nowhere to put the next packet, so it is dropped.

```mermaid
flowchart TD
    A["Kernel receives packet"] --> B["Is capture buffer full"]
    B -->|No| C["Write packet at producer position"]
    C --> D["Advance producer position, wrapping at end"]
    D --> E["libpcap reads at consumer position"]
    E --> F["Advance consumer position, wrapping at end"]
    B -->|Yes| G["Drop packet and increment drop counter"]
```

The ring structure is efficient because it avoids allocating and freeing memory for every packet. The memory is mapped into user space in high-performance configurations, so libpcap can read packets without a copy for each one.

## The Linux capture path

On Linux, libpcap uses the AF_PACKET socket family with its memory-mapped ring implementation, often called TPACKET. There have been several versions of this mechanism, known as TPACKET_V1, V2, and V3, each improving efficiency and timestamp handling. libpcap selects a suitable version at runtime.

When a capture socket is opened, the kernel allocates a ring of buffers. The driver copies received frames into these buffers, and libpcap reads them through a memory mapping. This avoids the older approach of copying each packet through several kernel buffers and then into user space with a system call per packet.

The buffer size requested by tcpdump with `-B` is passed to libpcap, which asks the kernel to allocate a ring of approximately that size. The unit is KiB, so `-B 4096` requests roughly 4 MiB. The kernel may round the value or impose limits, so the requested size is not always the granted size.

```bash
# Request a 4 MiB capture buffer
sudo tcpdump -i eth1 -n -B 4096

# Request 16 MiB for a busy link
sudo tcpdump -i eth1 -n -B 16384 -w busy.pcap
```

No special privilege is needed to specify `-B`, but opening the live interface needs root or CAP_NET_RAW. Output is the normal packet description. Verification of the buffer's effect is indirect, through the drop counter printed at exit.

> [!note]+ The buffer is per capture socket
>
> `-B` sizes the kernel ring for the socket libpcap opens. It does not change the network card's own receive ring, which is configured with tools such as ethtool. Both rings matter. Drops can happen at the card before the packet ever reaches libpcap's socket.

## Where drops happen

Drops can occur at several points, and the counter tcpdump prints only reflects some of them. Understanding the locations prevents misdiagnosis.

At the network card, the device has its own receive ring. If the kernel is not servicing interrupts and draining that ring fast enough, the card drops packets. These drops appear in driver statistics, not in tcpdump's summary.

At the kernel capture hook, packets are copied into the libpcap ring. If that ring is full, the packet capture mechanism discards them. This is the number tcpdump reports as packets dropped by kernel, when the operating system provides the information.

At the user-space boundary, libpcap reads packets and tcpdump parses them. If tcpdump spends too long printing or the process is not scheduled, the kernel ring fills. Nothing is lost at this exact point, but the resulting overflow appears as kernel drops.

```mermaid
flowchart TD
    A["NIC receive ring"] --> B{"NIC ring full"}
    B -->|Yes| C["Hardware drop, seen in ethtool statistics"]
    B -->|No| D["Kernel capture hook"]
    D --> E{"libpcap ring full"}
    E -->|Yes| F["Kernel drop, reported by tcpdump"]
    E -->|No| G["libpcap read loop"]
    G --> H["tcpdump parse and print"]
```

Checking both counters gives a fuller picture. Use `ethtool -S eth1` to inspect driver drop statistics and compare them with tcpdump's final summary.

## Measuring loss

tcpdump prints three numbers at exit. Packets captured is what tcpdump processed. Packets received by filter has platform-dependent meaning. Packets dropped by kernel is the number discarded because the capture buffer was full, reported as zero if the operating system does not supply the information.

```text
Illustrative summary only, not captured from a real session:

200000 packets captured
205000 packets received by filter
5000 packets dropped by kernel
```

A nonzero drop count means the capture is incomplete. For any quantitative conclusion, such as counting packets, measuring rates, or detecting scans, that is a serious problem. Repeat the capture with changes until drops are zero or acceptably low.

On platforms supporting SIGINFO, such as most BSD systems and macOS, tcpdump reports these counts when it receives that signal and continues capturing. On platforms without SIGINFO, the same can be achieved with SIGUSR1. On Linux, sending SIGUSR1 to tcpdump during a long capture is a useful way to watch loss without stopping the run.

```bash
# During a long capture, from another terminal, request a status report
sudo kill -USR1 "$(pgrep -n tcpdump)"
```

## Sizing the buffer

Buffer sizing is a balancing act. A larger buffer absorbs bursts but consumes kernel memory and may be limited by system configuration. A smaller buffer uses less memory but overflows sooner.

The relevant Linux limits include `net.core.rmem_max`, which caps socket receive buffer sizes, and the locked-memory resource limit, because packet rings use pinned pages. If you request a buffer larger than these allow, libpcap may use a smaller value or fail.

```bash
# Inspect current receive buffer maximum
sysctl net.core.rmem_max

# Inspect locked memory limit
ulimit -l
```

To raise the limit temporarily in a lab, use `sudo sysctl -w net.core.rmem_max=33554432`. Document any system change and restore it after the exercise.

The practical sizing process is empirical. Start with a moderate value such as 4096 KiB. Run the capture while generating representative traffic. Check the drop counter. If drops are present, increase the buffer and try again. If drops persist, the bottleneck may be elsewhere: too broad a filter, too large a snap length, or printing to a slow terminal.

## Reducing the work per packet

The ring buffer is only one part of loss control. Four other measures often matter more.

Narrow the filter so fewer packets are copied into the ring at all. A specific host and port reduces volume dramatically compared with a protocol-only filter.

Reduce the snap length if payloads are not needed. As explained in Snap-Length, this directly reduces bytes per packet and lets the buffer hold more packets.

Write to a file instead of printing to a terminal. Printing is surprisingly expensive, especially to a slow or scrolling terminal. Use `-w` and analyse offline.

Avoid competing CPU work. A capture competes with other processes for CPU time. If the machine is busy, the reader is not scheduled promptly and the ring fills.

```bash
# A low-loss recipe: narrow filter, small snaplen, large buffer, file output
sudo tcpdump -i eth1 -n -s 128 -B 8192 -w compact.pcap \
  -- 'tcp port 443 and host 192.168.56.10'
```

## Immediate mode and buffering effects

The `--immediate-mode` option delivers packets to tcpdump as soon as they arrive rather than buffering them for efficiency. The manual says this is the default when printing packets to a terminal rather than saving to a file or pipe.

Immediate mode reduces latency between arrival and display, which matters when you are watching output interactively. It can increase overhead because the reader wakes more often. For maximum capture efficiency, writing to a file with normal buffering is usually better.

The `-U` option, described in PCAP-Saving, controls flush behaviour of printed or saved output rather than the kernel ring. Do not confuse the two: `--immediate-mode` affects when libpcap delivers packets from the kernel, while `-U` affects when tcpdump flushes its output.

## Specialised high-performance mechanisms

The AF_PACKET TPACKET ring used by libpcap is capable but not the fastest option available. Specialised frameworks such as PF_RING, DPDK, and netmap bypass parts of the kernel network stack to achieve very high capture rates. These require separate libraries and drivers and are beyond normal tcpdump use.

For a student, the important point is that tcpdump is a general-purpose tool, not a line-rate capture appliance. When a link is extremely busy, a dedicated sensor with one of these frameworks is the right answer. tcpdump remains excellent for learning, troubleshooting, and moderate-rate lab work.

## Common misconceptions

A larger buffer does not fix all loss. If the filter is too broad or printing is too slow, the reader still cannot keep up, and a bigger buffer only delays the overflow.

Drops reported as zero do not prove a perfect capture. Some operating systems do not report drops, in which case tcpdump prints zero regardless of reality. Cross-check with driver statistics.

Promiscuous mode does not increase loss by itself, but it increases the number of packets seen, which can overwhelm a slow setup. Combining promiscuous capture with a narrow filter is the standard approach.

## Troubleshooting a lossy capture

Work through the causes in order. Check the filter breadth with `--count` on a short capture to see how many packets match. Check snap length with `--lengths`. Check terminal output by switching to `-w`. Check the buffer with increasing `-B` values. Check system limits with `sysctl` and `ulimit`. Check driver drops with `ethtool -S`.

```bash
# Compare capture summary with driver statistics
ethtool -S eth1 | grep -i -E 'drop|miss|nobuf'

# Check how many packets the filter selects
tcpdump --count -r sample.pcap 'tcp port 443'
```

If driver drops are high but tcpdump drops are zero, the bottleneck is before the capture socket. Increase the NIC ring with `ethtool -G` where the driver supports it, or reduce overall traffic.

## Security considerations

Packet loss is not merely a performance issue; it is an evidence quality issue. A capture that misses packets may fail to record the beginning of an attack or may undercount its scope. In a security investigation, document the drop counter and the capture settings so that conclusions can be qualified.

An attacker can exploit loss by generating a flood that overwhelms the sensor, a technique related to denial of service against monitoring. Defensive designs use sampling, specialised hardware, and distributed sensors to reduce this risk.

## Automation example

A Python script can run a capture, capture the summary from stderr, and extract the drop count with a regular expression, then report whether the capture is usable.

```python
import re
import subprocess

cmd = ["sudo", "tcpdump", "-i", "eth1", "-n", "-B", "8192",
       "-c", "1000", "-w", "loss-check.pcap"]
proc = subprocess.run(cmd, capture_output=True, text=True, check=True, timeout=120)
match = re.search(r"(\d+) packets dropped by kernel", proc.stderr)
drops = int(match.group(1)) if match else -1
print("reported drops:", drops)
if drops > 0:
    print("capture may be incomplete, increase -B or narrow the filter")
```

The exact wording of the summary should be verified on the installed version, since it can vary across platforms. For rigorous monitoring, parse drop counters from the operating system directly rather than relying on text.

## Cleanup

Restore any sysctl or ethtool changes you made for the experiment. Stop captures cleanly. Remove large capture files when analysis is finished to avoid filling the disk.

## Summary

The kernel ring buffer holds captured packets until libpcap reads them, and overflow causes the drops tcpdump reports. `-B` sizes this ring in KiB, but loss is also influenced by filter breadth, snap length, output speed, CPU contention, and NIC-level drops. Measure loss, reduce work per packet, and verify with both tcpdump's summary and driver statistics.

## Kernel space versus user space

The capture path crosses the boundary between kernel space and user space, and each side has different costs. Kernel code can copy packets quickly but must run for every packet on the interface. User-space code is flexible but requires the kernel to deliver data through a socket interface.

The memory-mapped ring used by AF_PACKET reduces the boundary cost. Instead of copying each packet into a new buffer and then into user memory with a system call, the kernel writes into pages that libpcap has mapped. libpcap then reads those pages directly and advances a consumer index. This is why a well-configured capture can handle high rates without extreme CPU usage.

Older mechanisms copied each packet several times: from the driver into a socket buffer, then into user space on a read call. Understanding the difference explains why buffer sizing matters more on some systems than others. It also explains why very high-rate capture eventually needs specialised frameworks: even a memory-mapped ring has finite size and must be serviced by a scheduled process.

## Watching loss over time

A single drop count at exit tells you the total but not when loss occurred. For long captures, periodic status reports reveal whether loss is steady or concentrated in bursts.

On Linux, sending SIGUSR1 to a running tcpdump prints the counters without stopping the process. A monitoring loop can sample these reports at intervals.

```bash
# Start a long capture in the background
sudo tcpdump -i eth1 -n -B 8192 -w long.pcap &
PID=$!

# Every 30 seconds, request a status report
for i in 1 2 3 4; do
  sleep 30
  kill -USR1 "$PID"
done
wait "$PID"
```

The status lines go to standard error and can be collected in a log. A rising drop count that grows only during bursts suggests the buffer is too small for peak load; a steady rise suggests the reader cannot keep up at all, which points to filter breadth or output cost.

> [!note]+ SIGINFO and SIGUSR1
>
> On BSD systems and macOS, SIGINFO is the traditional status signal. On systems without SIGINFO, tcpdump accepts SIGUSR1 for the same purpose. Verify which signal your platform supports before depending on it in a script.

## A checklist for loss-free captures

Use this sequence when a capture must be complete. Choose a specific interface. Write the narrowest filter that answers the question. Reduce snap length if payloads are unnecessary. Increase the buffer with `-B` to absorb bursts. Write to a file rather than a terminal. Avoid other CPU-heavy work on the host. Check the final summary and repeat if drops are nonzero. Cross-check NIC statistics with `ethtool -S` if the numbers still look suspicious.

These steps are cumulative and cheap. Skipping the filter step is the most common reason a capture fails under load, because every other optimisation then has to handle far more packets.

## References

- [tcpdump(1) manual page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump and libpcap developers, version 5.0.0-PRE-GIT manual page, updated 20 November 2026. Accessed 2026-11-25.
- [Linux AF_PACKET documentation](https://www.kernel.org/doc/Documentation/networking/packet_mmap.txt) — Linux kernel documentation, current. Accessed 2026-11-25.
- [ethtool(8) manual page](https://man7.org/linux/man-pages/man8/ethtool.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux proc sysctl documentation](https://www.kernel.org/doc/Documentation/networking/ip-sysctl.txt) — Linux kernel documentation, current. Accessed 2026-11-25.
- [pcap(3PCAP) manual page](https://www.tcpdump.org/manpages/pcap.3pcap.html) — tcpdump and libpcap developers, current. Accessed 2026-11-25.
- [Ubuntu tcpdump package documentation](https://packages.ubuntu.com/noble/tcpdump) — Ubuntu, 24.04 LTS. Accessed 2026-11-25.
