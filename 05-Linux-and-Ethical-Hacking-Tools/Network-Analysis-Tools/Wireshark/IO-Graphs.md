---
title: I/O Graphs
aliases:
  - Wireshark IO Graphs
  - Traffic Rate Graphs in Wireshark
tags:
  - wireshark
  - tools
  - statistics
  - graphs
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# I/O Graphs

> [!info]+ Key idea
>
> The I/O Graphs window plots packet or byte rate over time from a capture. It turns a flat list of frames into a timeline, which makes bursts, idle periods, and repeating patterns visible before you filter down to the packets that caused them.

## Introduction

A packet list is good for detail but poor for rhythm. The I/O Graphs window groups packets into time intervals and plots a value such as packet count or bytes per interval. Add a display filter to a graph and you can compare two protocols or two hosts on the same timeline.

This note covers the general I/O Graphs window. [[TCP-Stream-Analysis]] covers the TCP-specific stream graphs, which plot sequence numbers, round-trip time, throughput, and window size from TCP fields.

> [!warning]+ Authorized use only
>
> Graph only prepared captures or traffic recorded in your own lab. A timeline can reveal the behaviour of systems you were not authorized to observe.

## Opening and Configuring the Window

Open Statistics, then I/O Graphs. The window shows a graph area, a legend, and a control area at the bottom.

The most important settings are:

- Interval, the width of each time bucket in milliseconds or seconds. A short interval shows fine detail; a long interval smooths bursts.
- Y Axis, the unit plotted. Common choices are packets, bytes, and bits, with scaling options.
- Graph type, such as line, bar, or dot, and whether the axis is linear or logarithmic.
- Filter, a display filter applied only to that graph. Leaving it empty plots all packets.
- The button to add a new graph, which lets you overlay several series.

Each graph has its own colour and appears in the legend with its filter text. This makes it possible to compare, for example, DNS queries and HTTP requests over the same period.

An important behaviour documented in the User's Guide is that missing values are treated as zero. If an interval contains no matching packets, the graph drops to zero rather than leaving a gap. This is the correct representation for rate data but can be misread as a measurement failure.

```mermaid
flowchart TD
    A["Packets with timestamps"] --> B["Choose interval width"]
    B --> C["Bucket packets by time"]
    C --> D["Apply graph filter"]
    D --> E["Count packets or sum bytes"]
    E --> F["Plot value against time"]
    F --> G["Compare multiple graphs in one legend"]
```

## Choosing an Interval

The interval controls what the graph can show. For a twenty-second lab capture, an interval of one second gives twenty points, which is readable. For a burst lasting milliseconds, a one-second interval will hide the structure; use 10 or 100 milliseconds instead.

There is a trade-off. Short intervals produce noisy graphs with many small values. Long intervals can hide a short burst entirely. A practical method is to start broad, identify where activity occurs, and then reduce the interval around that region.

## What to Plot

Packets per interval is the simplest view and is useful for finding bursts. Bytes per interval shows volume and is better for data transfer. Bits per interval is a scaled view of bytes and is convenient when thinking about link capacity.

With filters, common comparisons include:

- All TCP traffic versus all UDP traffic.
- One host versus another, using `ip.addr == 192.168.56.10`.
- Retransmissions only, using `tcp.analysis.retransmission`.
- Errors only, using `dns.flags.rcode == 3` or `http.response.code >= 400`.

Reading a graph always leads back to packets. Clicking in the graph area can select the corresponding interval in the packet list in many builds, letting you inspect the exact frames that created a spike.

## TShark I/O Statistics

TShark can print interval statistics with `-z io,stat`. The general form is `-z io,stat,interval[,filter]`, where interval is in seconds. Filters are appended as additional comma-separated arguments.

```bash
# One-second packet and byte counts for the whole capture
tshark -r lab-io.pcapng -q -z io,stat,1

# One-second counts for TCP and for UDP as separate columns
tshark -r lab-io.pcapng -q -z io,stat,1,tcp,udp

# Counts for traffic involving one lab host
tshark -r lab-io.pcapng -q -z io,stat,1,"ip.addr == 192.168.56.10"

# Faster intervals for a short burst
tshark -r lab-io.pcapng -q -z io,stat,0.1
```

Quote a filter that contains spaces so the shell passes it as one argument. The output is a table with one row per interval and columns for each filter. Check `tshark -z help` for the exact syntax supported by your version.

## Prepared PCAP Exercise

1. Start a local HTTP server on `127.0.0.1:8000`.
2. Capture with `tshark -i lo -a duration:20 -w lab-io.pcapng`.
3. Generate a quiet period, then a burst of several requests, then another quiet period.
4. Open Statistics, then I/O Graphs, and set the interval to one second with packets on the Y axis.
5. Identify the burst. Reduce the interval to 100 milliseconds and observe how the shape changes.
6. Add a second graph with the filter `tcp.flags.syn == 1` and compare it with total traffic.
7. Run the TShark commands above and compare the interval counts with the plotted curve.
8. Explain why an interval with no packets is plotted as zero.

```mermaid
flowchart TD
    A["Quiet burst quiet pattern"] --> B["Capture to file"]
    B --> C["Plot packets per second"]
    C --> D["Reduce interval to see burst detail"]
    D --> E["Overlay a SYN-only graph"]
    E --> F["Verify counts with TShark io stat"]
```

## Automation with Python

TShark field output can be turned into a time series without relying on the graph window.

```python
"""Bucket packets into one-second intervals and count them."""
from collections import Counter
import csv
import io
import subprocess

command = [
    "tshark", "-r", "lab-io.pcapng",
    "-T", "fields", "-E", "header=y", "-E", "separator=,",
    "-e", "frame.time_relative", "-e", "frame.len",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
rows = list(csv.DictReader(io.StringIO(result.stdout)))

packets = Counter()
bytes_per_second = Counter()
for row in rows:
    second = int(float(row["frame.time_relative"]))
    packets[second] += 1
    bytes_per_second[second] += int(row["frame.len"])

for second in sorted(packets):
    print(f"{second}s: {packets[second]} packets, {bytes_per_second[second]} bytes")
```

`frame.time_relative` is the time since the first packet, so integer conversion creates one-second buckets. The same data could be plotted with a charting library, but printing it is enough for a lab report.

A second script compares two filters over the same intervals.

```python
"""Count SYN packets per second alongside all packets."""
from collections import Counter
import subprocess

def counts(expression):
    command = [
        "tshark", "-r", "lab-io.pcapng",
        "-T", "fields", "-e", "frame.time_relative",
    ]
    if expression:
        command[3:3] = ["-Y", expression]
    result = subprocess.run(command, capture_output=True, text=True, check=True)
    buckets = Counter()
    for line in result.stdout.splitlines():
        if line.strip():
            buckets[int(float(line.strip()))] += 1
    return buckets

total = counts("")
syns = counts("tcp.flags.syn == 1")
for second in sorted(total):
    print(f"{second}s: total {total[second]}, SYN {syns.get(second, 0)}")
```

Using `get` with a zero default reproduces the I/O Graphs rule that missing values are zero.

## Security Analysis

Traffic timelines support several lab investigations.

A burst of connections from one source may indicate scanning or a misconfigured client. Overlay a SYN-only graph on total traffic to see what share of the burst is connection attempts.

Regular small transfers at fixed intervals can indicate beaconing. The I/O Graphs window makes the periodicity visible; confirming it requires filtering to the source and reading the packets.

A sudden drop to zero can indicate a host stopping, a link failure, or the capture ending. Check file properties with `capinfos` before interpreting an empty tail.

A spike in error responses can be plotted with `http.response.code >= 400` or `dns.flags.rcode == 3` and then inspected with the protocol filters from the relevant analysis notes.

Detection at scale belongs to monitoring systems, but the reasoning is the same: establish a baseline, look for deviations, then inspect packets. Remediation depends on the cause and stays inside systems you own.

## Common Errors

If the graph is flat, the interval may be too long to show short activity, or the filter may match nothing. Try a shorter interval and an empty filter.

If the graph shows values where you expected gaps, remember that missing values are plotted as zero.

If two graphs are hard to distinguish, change their colours or use different graph types. The legend identifies which filter produced each line.

If TShark interval output differs from the GUI, compare the interval units and confirm that the same display filter was used.

## Performance Notes

Graphing scans the whole file, and many overlaid filters multiply the work. Use a narrow time slice with `editcap` when investigating a short event in a long capture. For automation, computing buckets from field output in Python is often faster and more controllable than parsing graph text.

## Summary

I/O Graphs plot packet or byte rate over time with optional display filters and adjustable intervals. Use them to find bursts, gaps, and periodic behaviour, then drill into the frames behind each spike. Reproduce the same timeline with TShark `-z io,stat` or with Python bucketing of `frame.time_relative`.

## Worked Example: Investigating a Burst

Suppose a prepared lab capture spans two minutes. The total packet count is modest, but a colleague reports that the application "felt slow" during one short period. Open the I/O Graphs window and plot packets per second with an empty filter. A tall spike around the middle of the timeline confirms that the period exists.

Add a second graph with the filter `tcp.analysis.retransmission`. If the retransmission line rises at the same moment as the total traffic spike, loss is a plausible contributor. If it stays at zero, look elsewhere. Add a third graph with `tcp.flags.syn == 1`; a burst of SYNs would suggest many new connections rather than one large transfer.

Now reduce the interval from one second to one hundred milliseconds around the spike. A wide spike that resolves into several narrow peaks indicates a series of separate events, perhaps one per request. A single narrow peak with a long tail suggests one large transfer followed by acknowledgements. Switch the Y axis from packets to bytes; if the byte graph stays low while the packet graph spikes, the event is many small packets, which points toward handshakes, errors, or scanning rather than data movement.

Filter the packet list to the spike interval by selecting the region in the graph where supported, then apply `tcp.analysis.flags` to find analysis notes. Open one retransmission and read the surrounding stream with `tcp.stream eq N`. Check [[Expert-Information]] for capture drops before blaming the network, because a host that could not keep up produces a very similar picture.

## Advanced Interpretation

The graph is a rate view, so it cannot show content. A spike in bytes and a spike in packets can have very different causes. Byte volume reflects payload size; packet count reflects framing overhead. A transfer of small files produces many packets with modest bytes, while a single large file produces fewer, larger packets.

Comparing directions requires two graphs. Use `ip.src == 192.168.56.10` for one and `ip.dst == 192.168.56.10` for the other. A symmetric pair suggests request and response traffic; a one-sided line suggests streaming or flooding. Overlaying `tcp.flags.syn == 1` on these helps distinguish many short connections from one long one.

The choice of scale matters. A linear axis makes small values hard to see when one spike dominates; a logarithmic axis reveals background traffic at the cost of intuitive reading. Try both before concluding that an interval is empty. Because missing values are drawn as zero, a graph that touches the baseline may mean no matching packets rather than a measurement of zero bytes.

For very long captures, graph a time slice produced with `editcap` rather than the entire file. The interval then applies to the slice, and fine detail becomes visible without an unreadably wide plot.

## Common Mistakes

Using an interval that is too long is the most common problem. A one-second bucket can completely hide a burst lasting a few milliseconds. Start with the duration of the capture in mind: a twenty-second lab file is readable at one second, while a two-minute file may need five seconds for an overview and then a much smaller interval for detail.

Another mistake is assuming that a filter applied in the packet list automatically applies to a graph. Each graph has its own filter field. Always check the legend, which shows the expression used for each line.

A third mistake is treating the graph as evidence on its own. A spike tells you where to look; the evidence is the field values and payload bytes of the packets in that interval. Record the interval, filter, and Y-axis setting in your notes so the observation can be reproduced.

A fourth mistake is forgetting name-resolution overhead. On a live capture, external lookups can cause drops that appear as gaps or artifacts. Disable resolution with `-n` in TShark or in the GUI, as described in [[Name-Resolution]].

## Further Practice

Use the prepared capture `lab-io.pcapng` for these exercises.

1. Plot total packets at one-second intervals and record the interval with the highest value. Switch the Y axis to bytes and check whether the same interval remains highest. Explain any difference in terms of packet size.
2. Add a graph with `tcp.flags.syn == 1` and a graph with `tcp.flags.reset == 1`. Compare their curves. A burst of SYNs followed shortly by resets suggests connection attempts that were refused.
3. Reproduce the busiest interval with TShark: use `-z io,stat,1` and identify the row with the largest count. Confirm by counting packets in that second with Python and `frame.time_relative`.

State the interval, filter, and Y-axis unit whenever you cite a graph. A curve without those three details is not reproducible.

## Version and Compatibility Notes

Graph controls and colour schemes vary between Wireshark releases, but the underlying computation is stable. The interval is expressed in seconds in the TShark `-z io,stat` option, while the GUI may present milliseconds or seconds depending on the value entered. Confirm the effective interval before comparing the two.

TShark statistics options are version-dependent. Run `tshark -z help` and use the supported form. When parsing the textual table, expect column widths to change; field extraction with `-T fields` is more portable for automation.

Name resolution affects readability but not counts. Use `-n` in TShark and disable external resolution in the GUI as described in [[Name-Resolution]].

## Quick Reference

| Task | Method |
|---|---|
| Open the timeline | Statistics, then I/O Graphs |
| Set bucket width | Interval field |
| Show bytes instead of packets | Y Axis setting |
| Compare two protocols | Add a graph with its own display filter |
| Print interval counts | `tshark -q -z io,stat,1` |

The three details to record with any graph observation are the interval, the filter, and the Y-axis unit. Without them, a curve cannot be reproduced. Missing values are drawn as zero, so a line touching the baseline means no matching packets in that interval rather than a measurement failure.

## References

- [Wireshark User's Guide, The I/O Graphs Window](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [editcap(1) manual page](https://www.wireshark.org/docs/man-pages/editcap.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark FAQ](https://gitlab.com/wireshark/wireshark/-/wikis/FAQ) — Wireshark Foundation, current. Accessed 2026-11-25.
