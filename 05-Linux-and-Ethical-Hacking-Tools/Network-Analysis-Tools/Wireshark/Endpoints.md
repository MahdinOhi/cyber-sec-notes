---
title: Endpoints
aliases:
  - Wireshark Endpoints Window
  - Endpoint Statistics
tags:
  - wireshark
  - tools
  - statistics
  - analysis
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Endpoints

> [!info]+ Key idea
>
> An endpoint is one address at a chosen protocol layer, such as an IP address or a MAC address. The Endpoints window ranks those addresses by packets and bytes, which makes it the fastest way to identify the busiest hosts in a prepared capture before you drill into their conversations.

## Introduction

Where [[Conversations]] groups traffic into pairs, the Endpoints window aggregates by one side at a time. This answers a different question: which individual hosts generated or received the most traffic. It is the natural first stop when you suspect a noisy machine or want to find a host that appears unexpectedly.

Endpoints exist at several layers. Ethernet endpoints are MAC addresses, IPv4 and IPv6 endpoints are IP addresses, and transport endpoints combine an address with a port. The window has tabs for each.

> [!warning]+ Authorized use only
>
> Use endpoints statistics only on prepared captures or traffic generated in your own lab. A ranked list of addresses can reveal systems and people you were not authorized to monitor.

## Reading the Window

Open Statistics, then Endpoints. Select a tab such as Ethernet, IPv4, or TCP. The table lists each endpoint with columns for packets, bytes, and separate counts for outgoing and incoming traffic.

Useful columns include:

- Address, and Port where relevant.
- Packets, the total number of packets involving that endpoint.
- Bytes, the total volume associated with it.
- TX Packets and RX Packets, showing how much it sent and received.
- Name, when name resolution is enabled.

Sorting by bytes finds heavy data users. Sorting by packets finds chatty hosts, which often correlates with scanning, broadcasting, or protocol chatter. Comparing transmit and receive counts reveals asymmetry; a host that receives far more than it sends may be a server or a victim of a flood.

```mermaid
flowchart TD
    A["All packets in capture"] --> B["Choose protocol layer"]
    B --> C["Group by source and destination address"]
    C --> D["Count packets and bytes per address"]
    D --> E["Sort to reveal top talkers"]
    E --> F["Apply filter or inspect conversations"]
```

## Endpoint Versus Conversation

The two views are easy to confuse. An IP conversation between two lab VMs appears as one row in the Conversations window, but as two rows in the Endpoints window, one per address. A TCP conversation includes ports, so an IP endpoint row may correspond to many TCP conversation rows.

Use Endpoints to find which host matters, then Conversations to find which exchange involving that host matters. This two-step workflow keeps a large capture manageable.

## Filtering from an Endpoint Row

Right-click a row to apply a display filter. The generated expression uses the field appropriate to the selected layer: `eth.addr`, `ip.addr`, `ipv6.addr`, or a transport address and port combination. Because `ip.addr` matches both source and destination, applying it shows all traffic involving that host, which is usually what you want.

To narrow to one direction, edit the generated filter to use `ip.src` or `ip.dst`. To narrow to a service, add a port field such as `tcp.port == 443`.

```bash
# All traffic involving one lab host
tshark -r lab-endpoints.pcapng -Y "ip.addr == 192.168.56.10"

# Only traffic sent by that host
tshark -r lab-endpoints.pcapng -Y "ip.src == 192.168.56.10"

# Traffic involving the host on one service
tshark -r lab-endpoints.pcapng -Y "ip.addr == 192.168.56.10 and tcp.port == 8000"
```

## TShark Endpoint Statistics

TShark provides endpoint tables using the `-z endpoints` family. Check exact names with `tshark -z help` because they have changed across releases.

```bash
# Ethernet endpoints by MAC address
tshark -r lab-endpoints.pcapng -q -z endpoints,eth

# IPv4 endpoints
tshark -r lab-endpoints.pcapng -q -z endpoints,ip

# TCP endpoints with address and port
tshark -r lab-endpoints.pcapng -q -z endpoints,tcp

# Disable name resolution for reproducible output
tshark -n -r lab-endpoints.pcapng -q -z endpoints,ip
```

As with conversation statistics, the table is printed after processing and `-q` suppresses per-packet lines. Using `-n` prevents reverse DNS lookups from slowing the command or changing the output.

## Prepared PCAP Exercise

Use a prepared capture named `lab-endpoints.pcapng` or generate one in the lab with a local server and a second VM on the host-only network.

1. Capture with `tshark -i enp0s8 -a duration:20 -w lab-endpoints.pcapng` while generating HTTP requests and pings between two lab hosts.
2. Open Statistics, then Endpoints, and select the IPv4 tab.
3. Identify the endpoint with the largest byte count. Confirm it is one of the lab hosts.
4. Note the transmit and receive packet counts for each endpoint.
5. Right-click the busiest endpoint and apply a display filter. Confirm that only traffic involving that host remains.
6. Open Conversations and find which exchange accounts for most of that host's traffic.
7. Run the TShark endpoint commands and compare the table with the GUI.

```mermaid
flowchart TD
    A["Generated lab traffic"] --> B["Capture to file"]
    B --> C["Open Endpoints IPv4 tab"]
    C --> D["Find top endpoint by bytes"]
    D --> E["Apply filter from the row"]
    E --> F["Use Conversations to find the main exchange"]
```

## Automation with Python

Python can compute an endpoint ranking directly from field output, which is more portable than parsing formatted tables.

```python
"""Rank IP endpoints by packets and bytes."""
import csv
import io
import subprocess
from collections import defaultdict

command = [
    "tshark", "-r", "lab-endpoints.pcapng", "-Y", "ip",
    "-T", "fields", "-E", "header=y", "-E", "separator=,",
    "-e", "ip.src", "-e", "ip.dst", "-e", "frame.len",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
rows = list(csv.DictReader(io.StringIO(result.stdout)))

stats = defaultdict(lambda: [0, 0])
for row in rows:
    length = int(row["frame.len"])
    for address, direction in ((row["ip.src"], 0), (row["ip.dst"], 1)):
        stats[address][0] += 1
        stats[address][1] += length

for address, (packets, total_bytes) in sorted(
    stats.items(), key=lambda item: item[1][1], reverse=True
):
    print(f"{address}: {packets} packets, {total_bytes} bytes")
```

Each packet contributes once to the source and once to the destination, matching Wireshark's endpoint counting. The script counts frame bytes rather than payload bytes, which is the same basis used by the GUI for the byte column.

A second script uses TShark's endpoint table text for a quick check.

```python
"""Print the raw IPv4 endpoint table from TShark."""
import subprocess

command = [
    "tshark", "-n", "-r", "lab-endpoints.pcapng", "-q",
    "-z", "endpoints,ip",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
for line in result.stdout.splitlines():
    if "|" in line or "Address" in line:
        print(line.rstrip())
```

This is convenient for a report but depends on the table format. Prefer the field-based approach when a script must survive version changes.

## Security Analysis

Endpoint rankings are useful for triage in a lab investigation.

A host with a very high packet count but small byte volume may be generating scanning traffic or broadcast storms. Pivot to Conversations to see whether it opens many short connections.

A host with high byte volume may be transferring data. Pivot to [[TCP-Stream-Analysis]] or [[Follow-TCP-Stream]] to see what was moved, subject to encryption.

An endpoint that appears only briefly may be a lab target or a temporary service. Check timestamps and [[IO-Graphs]] to place it in time.

Unexpected broadcast or multicast endpoints can indicate misconfiguration. Use a display filter on `eth.dst` with the broadcast address to inspect them.

Detection of suspicious endpoints is normally done by a monitoring platform, while Wireshark provides the packet-level confirmation. Remediation depends on the finding: isolate a misconfigured host, apply rate limits, or change an application, always within systems you own.

## Common Errors

If IP endpoints do not include a host you expected, check whether the traffic used IPv6. Use the IPv6 tab or the `ipv6` protocol filter.

If MAC and IP endpoints rank differently, remember that ARP frames contribute to Ethernet statistics but not to IP statistics.

If name resolution shows confusing names, disable it with `-n` in TShark or in the GUI as described in [[Name-Resolution]].

If TShark reports an unknown statistics option, run `tshark -z help` and use the name supported by your version.

## Performance Notes

Endpoint aggregation scans the full file. Use `-n` to avoid lookup overhead, and compute summaries from field output when integrating with a pipeline. For very large files, take a time slice with `editcap` first.

## Summary

Endpoints rank individual addresses by packets and bytes at a chosen layer. Use them to find the busiest host, then move to Conversations and packet-level filters for detail. Reproduce the ranking with TShark endpoint statistics or with field extraction in Python.

## Worked Example: Finding a Noisy Host

Imagine a prepared capture from a lab segment where one VM is suspected of generating unexpected traffic. Open the Endpoints window on the IPv4 tab and sort by bytes. Suppose the top row is `192.168.56.20` with far more bytes than any other address. That is a lead, not a conclusion.

The next step is to look at direction. If the transmit count is high and the receive count is low, the host is sending data. If the reverse is true, it may be receiving a stream or a flood. Apply a display filter from the row, which produces `ip.addr == 192.168.56.20`, then open the Protocol Hierarchy window on the filtered set. If most packets are DNS, the host is generating lookups; if most are TCP, open Conversations and sort by bytes to find the specific connection.

Now add time. Open [[IO-Graphs]] with the same filter. A steady horizontal line suggests a continuous process such as a backup or beacon; a single spike suggests a one-off transfer. Reduce the interval to see short bursts. If the activity is periodic, note the spacing in seconds and compare it with known application behaviour.

Finally inspect packets. Select a representative packet, read its fields in [[Packet-Details]], and if the transport is TCP open [[Follow-TCP-Stream]]. The stream often identifies the application immediately. If the traffic is encrypted, [[TLS-Analysis-Wireshark]] explains what can still be learned from the handshake. The chain from endpoint ranking to packet evidence is the core investigative habit.

## Advanced Endpoint Analysis

Endpoint counts are computed per layer, so the same traffic produces different rankings in different tabs. A host that tops the Ethernet tab because it sends many broadcasts may not appear in the IPv4 tab at all. ARP is the usual reason; see [[ARP-Analysis-Wireshark]]. Comparing tabs is a quick way to separate layer-two noise from IP traffic.

Transport endpoint tables combine an address with a port. These reveal services rather than hosts. One IP address may appear many times with different ports, once for each local connection. Sorting this table by packets finds the busiest service on a host, which is useful when a lab machine runs several applications.

IPv6 endpoints are increasingly common even on simple lab networks because operating systems send neighbour discovery and router advertisement messages. Do not assume an unexpected IPv6 endpoint is suspicious; check the protocol field first. The display filter `icmpv6` isolates this traffic.

Broadcast and multicast addresses appear as endpoints too. A high count for `255.255.255.255` or `224.0.0.0/24` usually indicates discovery protocols rather than host-to-host communication. Filtering on `eth.dst` with the broadcast address confirms it.

When you need a byte ranking that TShark's textual table does not provide in a convenient form, compute it from field output as shown earlier. Each packet contributes once to the source and once to the destination, which matches the GUI. Adding `frame.time_relative` lets you build an endpoint timeline in Python without relying on the graph window.

## Common Mistakes and Misconceptions

A high byte count is not evidence of malicious activity. File transfers, backups, and software updates legitimately dominate a capture. Establish a baseline from a quiet lab session before calling anything unusual.

Do not confuse endpoints with conversations. An endpoint aggregates all traffic involving one address; a conversation isolates one exchange. Jumping from an endpoint directly to a stream without the Conversations step often lands on an arbitrary connection rather than the one that matters.

Name resolution can distort interpretation. A resolved hostname may apply to many addresses or none, as explained in [[Name-Resolution]]. Use `-n` in TShark for stable output and verify names against raw fields.

Finally, remember that a capture is a sample. A host that is quiet in a twenty-second file may be busy outside that window. Check capture duration with `capinfos` before generalising from a ranking.

## Where to Go Next

For the other side of the same question, read [[Conversations]] to isolate individual exchanges, [[IO-Graphs]] to place volume in time, and [[Statistics-Wireshark]] to understand which protocols account for the traffic.

## Further Practice

Use the prepared capture `lab-endpoints.pcapng` for these exercises.

1. Rank IPv4 endpoints by packet count and then by byte count. Explain why the two rankings differ using the packet-length statistics from [[Statistics-Wireshark]].
2. Compare the IPv4 and TCP tabs. Count how many transport endpoints belong to the busiest IP endpoint and list their ports. Identify which service each port corresponds to, remembering that a resolved service name is only a convention.
3. Filter on `eth.dst == ff:ff:ff:ff:ff:ff` and compare the Ethernet endpoint ranking with the unfiltered view. Identify how much of the original ranking was broadcast traffic.

Write the filter next to each number in your notes. A ranking without its scope is difficult to reproduce.

## Version and Compatibility Notes

Endpoint statistics options have changed names across releases. Use `tshark -z help` to discover the supported form instead of relying on a copied command. The GUI window is more stable than the command-line option names.

Column meanings also vary slightly. Some builds report bytes at the link layer for all tabs, while others report protocol payload. When comparing a GUI table with a Python computation, state which layer you counted and expect small differences.

Field names such as `ip.addr` and `ipv6.addr` are stable, but column fields like `_ws.col.Protocol` depend on the profile. Disable name resolution with `-n` and select a known profile with `-C` when reproducing a result.

## Quick Reference

| Task | Method |
|---|---|
| Find the busiest host | Endpoints tab, sort by bytes |
| Check whether it sends or receives | Compare TX and RX columns |
| Isolate its traffic | Right-click, Apply as Filter |
| Narrow to one direction | Edit the filter to `ip.src` or `ip.dst` |
| Reproduce from a script | `tshark -q -z endpoints,ip` |

Each packet contributes once to the source endpoint and once to the destination endpoint, so endpoint totals will exceed the packet count. This is expected. Use an endpoint to find which host matters, then use [[Conversations]] to find which exchange involving that host matters. Always check the capture duration with `capinfos` before calling a host noisy, because a short capture can exaggerate the apparent rate of a quiet process.

## References

- [Wireshark User's Guide, Endpoints](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark FAQ](https://gitlab.com/wireshark/wireshark/-/wikis/FAQ) — Wireshark Foundation, current. Accessed 2026-11-25.
