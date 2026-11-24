---
title: Snap Length in tcpdump
aliases:
  - tcpdump -s Option
  - Packet Truncation
  - snaplen Explained
tags:
  - linux
  - tcpdump
  - packet-capture
  - performance
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Snap Length in tcpdump

> [!info]+ Key idea
>
> The `-s` option sets how many bytes of each packet tcpdump copies from the kernel. The current default is 262144 bytes, which captures whole packets. Reducing it saves memory and CPU but truncates payloads, shown by markers such as `[|tcp]`, and can change how much the protocol printer can tell you.

## What snap length means

Snap length, written `snaplen`, is the number of bytes copied from each captured packet into the capture buffer and eventually into the savefile. It is a limit applied per packet, not a limit on the number of packets. The option syntax is `-s snaplen`, with the long form `--snapshot-length=snaplen`.

```bash
# Use the current default explicitly
sudo tcpdump -i eth1 -n -s 262144

# Capture only the first 96 bytes of each packet
sudo tcpdump -i eth1 -n -s 96

# Setting zero restores the default for backward compatibility
sudo tcpdump -i eth1 -n -s 0
```

The manual states that the default is 262144 bytes. Setting snaplen to zero selects that default, for compatibility with older versions. Older tcpdump releases used much smaller defaults, including 65535 bytes and at one time 96 bytes, so documentation that says the default is 96 is out of date for current builds. Always verify with your installed version and the manual page that matches it.

No special privilege is needed to choose a snap length, beyond that required for the live capture. Output is the normal description, with truncation markers when a packet exceeds the limit.

## How truncation appears

When a packet is truncated, tcpdump indicates the point with a marker of the form `[|proto]`, where proto is the name of the protocol level where copying stopped. If only part of the TCP header was captured, the marker is `[|tcp]`. If the IP header was cut, it is `[|ip]`.

```text
Illustrative only, not a live capture: a packet truncated in the TCP header

IP 192.168.56.10.45678 > 192.168.56.20.80: [|tcp]
```

The manual explains that when the snapshot is small enough that tcpdump cannot capture the full TCP header, it interprets as much as it can and then reports the marker. It also describes two related markers. `[bad opt]` appears when a TCP option has an impossible length, and `[bad hdr length]` appears when the header length indicates options that the datagram is too short to contain. These indicate malformed or truncated data, not necessarily an attack.

Verification of truncation is easiest with `--lengths`, which prints the captured length and the original on-wire length at the start of each line.

```bash
# Show caplen and len so truncation is visible
sudo tcpdump -i eth1 -n -s 96 --lengths -c 10
```

When the first number is smaller than the second, bytes were discarded. This is more reliable than scanning output for markers, because a truncated payload beyond all headers may not produce a marker at all.

## The caplen and len fields

Every pcap packet record stores two lengths. The captured length, often called caplen, is how many bytes were actually stored. The original length, often called len or wire length, is how long the packet was on the wire. When snap length is large enough, the two are equal.

```mermaid
flowchart TD
    A["Packet arrives, 1500 bytes on wire"] --> B{"Snap length"}
    B -->|262144| C["Copy all 1500 bytes, caplen equals len"]
    B -->|96| D["Copy 96 bytes, caplen 96 and len 1500"]
    C --> E["Full payload available offline"]
    D --> F["Payload beyond 96 bytes lost forever"]
```

This distinction matters for analysis. A saved file with caplen smaller than len cannot be repaired; the missing bytes were never written. If you later discover you need application data, you must capture again. That is why a generous snap length is the safe default for general-purpose captures.

## The trade-off with performance and loss

The manual describes the trade-off clearly. Taking larger snapshots increases the time it takes to process packets and effectively decreases the amount of packet buffering, because each packet occupies more space in a fixed-size buffer. This may cause packets to be lost. Taking smaller snapshots discards data above the transport layer, losing information that may be important.

The practical consequences are these. A full snap length means every packet consumes up to 1500 bytes or more of buffer space, so a finite buffer holds fewer packets and a burst can overflow it. A small snap length means more packets fit and each is cheaper to copy, but payloads are gone.

The specific example the manual gives is NFS and AFS, whose requests and replies are very large. With a short snap length, much of the detail is unavailable. The same applies to HTTP uploads, DNS over TCP with large responses, and file transfers generally.

> [!important]+ Choose the smallest snap length that still answers the question
>
> If you only need IP and TCP headers, a snap length of around 96 bytes is often enough. If you need payloads, use the default. The error is choosing a small value for a question that needs application data, then discovering the file is useless.

## Choosing a snap length by task

Different tasks call for different values. The table below is a guide, not a set of guarantees, because header sizes vary with options and encapsulation.

| Task | Suggested snaplen | Reason |
|---|---|---|
| General capture for later analysis | 262144, the default | Preserves whole packets |
| Studying ARP, IP, and TCP headers | 96 to 128 | Headers fit, payload not needed |
| Inspecting DNS questions and answers | 512 or default | DNS messages can be large |
| Reading HTTP text payloads | Default | Payloads can be long |
| Measuring packet rates on a busy link | 64 to 96 | Minimises copy cost |
| Investigating file transfer contents | Default | Need full payload |

Before committing to a small value, verify that the fields you need are within it. Compile and test with `-s` on a short capture and inspect the result with `--lengths` and `-e -v`.

## Interaction with the capture buffer

Snap length and the `-B` buffer option are closely linked. The buffer holds bytes, not abstract packets, so halving snap length roughly doubles the number of full-size packets that fit. If you are losing packets on a busy link, reducing snap length can help, provided you do not need the missing bytes.

```bash
# A high-rate header-only capture with a large buffer
sudo tcpdump -i eth1 -n -s 96 -B 8192 -w headers.pcap
```

The counter-intuitive result is that a smaller snap length can improve completeness. It does so by trading payload detail for packet count fidelity. If your question is about which hosts and ports are active rather than what they said, that is an excellent trade.

## Snap length and savefiles

The snap length chosen at capture time is stored in the pcap global header. Readers can see it and may use it when interpreting records. A file captured with `-s 96` will show that limit even when opened in Wireshark, where packets appear truncated.

When reading a file, the `-s` option can change how much tcpdump reads from each record, but it cannot restore bytes that were not saved. Reducing snap length on read is only useful for display performance. Increasing it does not help.

```bash
# Read a truncated file: no option can restore missing bytes
tcpdump -n -r truncated.pcap -s 262144
```

This is a common misconception worth stating plainly: `-s` is a capture-time decision. Offline it can only reduce what is shown.

## Snapshots on different link types

The number of bytes needed for headers depends on the link layer. Ethernet with VLAN tags, MPLS labels, or tunnels adds bytes before the IP header. Wi-Fi in monitor mode adds a radiotap header and 802.11 fields. A 96-byte snap length that works on plain Ethernet may cut into the TCP header on a VLAN-tagged or encapsulated link.

```bash
# Tagged traffic needs more bytes for headers
sudo tcpdump -i eth1 -n -s 128 -- 'vlan 100'
```

If you see `[|tcp]` markers where you did not expect them, increase snap length before suspecting malformed packets. Encapsulation is the usual cause.

## Troubleshooting snap length problems

If payloads are missing, check the snap length first. Compare the captured and original lengths with `--lengths`. If they differ and you need the payload, recapture with the default.

If output shows many `[|proto]` markers, increase `-s`. If you are dropping packets, try reducing `-s` to the smallest value that keeps the fields you need, and increase `-B`. If a file opened in Wireshark appears truncated, the truncation happened at capture time.

A confusing case is a file captured on `any`, which uses a cooked header that is larger than a plain Ethernet header in some respects. Allow a few extra bytes when choosing a small snap length on `any`.

## Security considerations

Truncation can hide evidence. A capture filtered and truncated to headers will not show the payload of an exploit, a credential, or a malicious file transfer. An analyst who assumes the capture is complete may draw the wrong conclusion. Always document the snap length used and check caplen against len before making claims about payload content.

Conversely, full-payload captures are sensitive data. Use them only in authorized labs, with dummy credentials, and store them securely. There is a direct tension between evidence completeness and data exposure.

## Automation example

A Bash script can select a snap length based on a mode argument, capture a bounded number of packets, and report the length fields.

```bash
#!/bin/bash
set -euo pipefail
MODE="${1:?usage: snapcap.sh headers|full}"
IFACE="eth1"
if [ "$MODE" = "headers" ]; then
  SNAP=96
else
  SNAP=262144
fi
sudo tcpdump -i "$IFACE" -n -s "$SNAP" --lengths -c 50 \
  -w "snap-${MODE}.pcap"
tcpdump -n -r "snap-${MODE}.pcap" --lengths -c 5
```

A Python version can capture with a chosen snap length and parse the captured and original lengths from the output for a quick completeness report.

```python
import subprocess
import sys

snap = 96 if sys.argv[1] == "headers" else 262144
cmd = ["sudo", "tcpdump", "-i", "eth1", "-n", "-s", str(snap),
       "--lengths", "-c", "50"]
proc = subprocess.run(cmd, capture_output=True, text=True, check=True, timeout=60)
for line in proc.stderr.splitlines()[:5]:
    print(line)
```

The `--lengths` output format should be verified against the installed version before any script depends on parsing it. For precise length analysis, read the pcap records with dpkt or Scapy.

## Summary

Snap length controls bytes copied per packet. The current default of 262144 bytes captures whole packets; smaller values trade payload detail for lower copy cost and better buffer efficiency. Truncation appears as `[|proto]` markers and as caplen below len in `--lengths` output. Choose the smallest value that preserves the fields you need, and remember that truncation cannot be repaired offline.

## Historical defaults and why they changed

Older tcpdump documentation often says the default snap length is 96 bytes. That was a sensible choice when networks were slow and the goal was to print a short line per packet. Modern tcpdump uses 262144 bytes by default, which is large enough to capture whole jumbo frames and preserve application payloads.

The change reflects how the tool is used. A capture is now often saved to disk and analysed later in Wireshark or a Python parser, so preserving all bytes is more valuable than saving a few bytes of kernel memory. Setting `-s 0` still selects the large default for compatibility with older scripts.

```bash
# Explicit default, equivalent to -s 0 on current builds
sudo tcpdump -i eth1 -n -s 262144 -w full.pcap
```

When following an old tutorial that recommends `-s 96`, understand the reason before copying it. If the exercise only studies headers, 96 bytes may still be appropriate. If it studies payloads, the old advice produces an unusable capture.

## Snap length and evidence quality

In an investigation, a truncated capture is incomplete evidence. The original length field records how large the packet was, but the missing bytes cannot be recovered. Any claim about payload content requires that the captured length equal the original length for the relevant packets.

```bash
# Verify that captured length equals original length
tcpdump -n -r evidence.pcap --lengths -c 20
```

If the two numbers differ, document the snap length used and qualify any conclusion. For forensic work, capture with the default full snap length unless there is a compelling reason not to. See `09-Digital-Forensics/` in this vault for the broader evidence workflow.

There is a tension with data minimisation. Full payloads may contain sensitive personal data, and capturing more than necessary can breach policy. The right approach is to define the question first, capture only the relevant traffic with a narrow filter, and then use a generous snap length for those packets. Narrow scope and full fidelity are complementary, not contradictory.

## Checking snap length in an existing file

The global header of a pcap file stores the snap length used at capture time. You can infer it from the data by comparing captured and original lengths across many packets.

```bash
# Look for any packet where caplen is below the wire length
tcpdump -n -r old.pcap --lengths | head -20
```

A library such as dpkt yields the captured bytes but not the original length field, so it cannot by itself reveal truncation. For a definitive check, parse the pcap record headers directly. Each record header contains a timestamp, the captured length, and the original length.

```python
import struct

path = "old.pcap"
truncated = 0
total = 0
with open(path, "rb") as fh:
    fh.read(24)  # global header: magic, version, snaplen, link type
    while True:
        header = fh.read(16)
        if len(header) < 16:
            break
        ts_sec, ts_frac, incl_len, orig_len = struct.unpack("<IIII", header)
        fh.read(incl_len)
        total += 1
        if incl_len < orig_len:
            truncated += 1
print("records:", total)
print("truncated records:", truncated)
```

This example assumes a little-endian microsecond pcap file, which is the common format on x86 Linux. A nanosecond file uses a different magic number and still has 16-byte record headers, so the length fields are read the same way. Verify the byte order from the magic number before applying the script to a file from another architecture.

## A final decision rule

When unsure about snap length, capture with the default and narrow the filter instead. A narrow filter with full packets is almost always more useful than a broad filter with truncated packets, because the filter decides what is stored while truncation destroys detail inside what was stored. Only reduce `-s` when the traffic rate makes completeness impossible and the question genuinely concerns headers alone.

## References

- [tcpdump(1) manual page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump and libpcap developers, version 5.0.0-PRE-GIT manual page, updated 20 November 2026. Accessed 2026-11-25.
- [pcap-savefile(5) manual page](https://www.tcpdump.org/manpages/pcap-savefile.5.html) — tcpdump and libpcap developers, current. Accessed 2026-11-25.
- [Linux AF_PACKET documentation](https://www.kernel.org/doc/Documentation/networking/packet_mmap.txt) — Linux kernel documentation, current. Accessed 2026-11-25.
- [Wireshark Capture Filters documentation](https://www.wireshark.org/docs/wsug_html_chunked/ChCapCaptureFilterSection.html) — Wireshark developers, version 4.x. Accessed 2026-11-25.
- [RFC 793 Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, September 1981. Accessed 2026-11-25.
- [Ubuntu tcpdump package documentation](https://packages.ubuntu.com/noble/tcpdump) — Ubuntu, 24.04 LTS. Accessed 2026-11-25.
