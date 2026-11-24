---
title: Nmap Timing Templates
aliases:
  - Timing Templates
  - Nmap Timing
tags:
  - nmap
  - timing
  - performance
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Nmap Timing Templates

> [!info]+ Key idea
>
> Nmap timing controls balance speed against reliability and noise. Templates from `-T0` to `-T5` set groups of related values, while individual options let a tester adjust retries, rates, parallelism, and delays precisely.

> [!warning]+ Authorized use only
>
> All examples target `192.168.56.0/24` and `192.168.56.10`. Aggressive timing can disrupt services and create heavy traffic. Use conservative settings outside a controlled lab.

## Introduction

A scan that runs too fast loses replies, overloads a target, and creates obvious traffic. A scan that runs too slowly wastes time and may exceed an engagement window. Nmap's timing system exists to manage this trade-off automatically and to give the tester explicit controls when the automatic behaviour is unsuitable.

By default Nmap adapts. It measures round-trip times, adjusts its timeouts, retransmits unanswered probes, and sends many probes in parallel. The timing templates change the starting assumptions and limits for this adaptive process.

This note explains the templates, the individual controls, how adaptation works, and how to choose settings for a lab exercise. Exact numeric thresholds depend on the Nmap version, so the reference guide should be consulted when precise values matter.

## The Six Templates

Nmap defines six named templates. The names describe intent rather than exact speeds.

| Template | Name | Behaviour |
| --- | --- | --- |
| `-T0` | Paranoid | Extremely slow, serializes probes, maximises time between packets |
| `-T1` | Sneaky | Very slow, designed to reduce detection risk |
| `-T2` | Polite | Slow, reduces load on the target |
| `-T3` | Normal | Default, balanced for typical networks |
| `-T4` | Aggressive | Fast, assumes a reliable network |
| `-T5` | Insane | Very fast, sacrifices accuracy and politeness for speed |

The templates are shortcuts for groups of individual settings. Choosing one changes timeouts, retry counts, parallelism, and delays together. `-T3` is the default and is appropriate for the lab exercises in this domain.

> [!important]+ Faster is not better
>
> A fast scan that reports filtered ports because replies arrived late is worse than a slow scan that gives accurate results. Choose timing based on the question and the network, not on impatience.

## Individual Timing Controls

The template can be overridden with specific options.

| Option | Purpose |
| --- | --- |
| `--min-rtt-timeout` | Lower bound for the estimated round-trip timeout |
| `--max-rtt-timeout` | Upper bound for the estimated round-trip timeout |
| `--initial-rtt-timeout` | Starting estimate before adaptation begins |
| `--max-retries` | Number of attempts for an unanswered probe |
| `--min-rate` | Minimum packets per second |
| `--max-rate` | Maximum packets per second |
| `--min-hostgroup` | Smallest number of hosts scanned at once |
| `--max-hostgroup` | Largest number of hosts scanned at once |
| `--min-parallelism` | Minimum number of probes in flight |
| `--max-parallelism` | Maximum number of probes in flight |
| `--scan-delay` | Fixed pause between probes |
| `--max-scan-delay` | Upper bound on adaptive delays |
| `--host-timeout` | Maximum time spent on one host |

```bash
# Conservative lab scan with bounded rate and bounded parallelism
sudo nmap -sS -T3 --max-rate 200 --max-parallelism 20 \
  -p 1-1024 192.168.56.10

# Slow scan with a fixed delay between probes
sudo nmap -sS -T2 --scan-delay 50ms -p 22,80 192.168.56.10
```

The first command limits both the packet rate and the number of probes in flight. The second inserts a pause between probes, which is useful when studying traffic or when a service is fragile.

## How Adaptation Works

Nmap does not wait a fixed time for every reply. It records how long responses take and updates its estimate. A short reply time allows shorter timeouts and faster sending. A long reply time or missing replies lengthens the timeout and triggers retries.

```mermaid
flowchart TD
    A["Send probe with current timeout"] --> B{"Reply received?"}
    B -- "yes" --> C["Measure round-trip time"]
    C --> D["Update timeout estimate"]
    D --> E["Send next probe"]
    B -- "no" --> F{"Retries remaining?"}
    F -- "yes" --> G["Retransmit with adjusted timeout"]
    G --> B
    F -- "no" --> H["Classify port as filtered or unresolved"]
```

The diagram shows why timing and port states are linked. A timeout that is too short produces false filtered results. A timeout that is too long makes a scan slow.

## Choosing a Template

Use `-T3` for normal lab work. Use `-T2` when a service is slow or fragile. Use `-T4` only when the network is known to be reliable and speed matters. Use `-T5` only for demonstrations on an isolated lab, because it can produce inaccurate results and heavy traffic.

Templates `-T0` and `-T1` are rarely useful in a lab. They exist for situations where avoiding detection is more important than finishing quickly. Even then, they do not make a scan invisible.

## Timing and Scan Types

Different scan types respond differently to timing. SYN and connect scans are fast when ports are open or closed, because replies arrive quickly. FIN, NULL, and Xmas scans are slow when ports are open because they rely on silence. UDP scans are slow because closed ports produce rate-limited ICMP errors.

A scan full of filtered or open|filtered results is often a timing problem rather than a firewall problem. Increasing `--max-retries` or using a slower template is the first diagnostic step.

## Firewall Interaction

Aggressive timing can cause a firewall to rate-limit or drop probes, producing filtered results. Slow timing can help a scan pass through rate limits, but it also extends the period over which a defender can correlate alerts. There is no timing setting that removes traffic; there is only a trade-off between rate and duration.

Decoys and fragmentation change the visible pattern, not the amount of traffic. These techniques are described in [[Firewall-Detection]].

## Practical Lab Commands

```bash
# Default lab scan
sudo nmap -sS -T3 -p 1-1024 192.168.56.10 \
  -oX ~/recon-lab/outputs/timing-default.xml

# Slower scan with explicit retry count
sudo nmap -sS -T2 --max-retries 5 -p 1-1024 192.168.56.10 \
  -oX ~/recon-lab/outputs/timing-slow.xml

# Bounded rate on a small lab range
nmap -sn -T3 --max-rate 50 192.168.56.0/24
```

The three commands demonstrate the default, a slower variant, and a rate-limited discovery scan. Comparing the first two results in a lab shows whether timing changed the classification of any ports.

## Python: Reading Timing Metadata

XML output contains a `times` element with values Nmap measured during the scan.

```python
import xml.etree.ElementTree as ET
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "timing-default.xml"
root = ET.parse(path).getroot()

for host in root.findall("host"):
    address = host.findtext("address[@addrtype='ipv4']", "unknown")
    times = host.find("times")
    if times is None:
        print(f"{address}: no timing data")
        continue
    print(
        address,
        "srtt=" + str(times.get("srtt")),
        "rttvar=" + str(times.get("rttvar")),
        "timeout=" + str(times.get("to")),
    )
```

`ET.parse` loads the file, and the `times` child holds smoothed round-trip time, variance, and the timeout Nmap settled on. Expected output is one line per host with numeric values. These values are measurements, not settings, and they explain why a scan took as long as it did.

## Detection and Remediation

Fast scans produce high-rate patterns that are easy to detect. Slow scans require correlation over longer windows. A defender can use both rate-based and cumulative rules. Rate limiting on the defender side can cause Nmap to slow down and increase its timeouts.

Mitigation includes connection limits, firewall rate limits, and monitoring for cumulative probe counts from one source.

## Limitations

Templates are coarse. A network can be fast in one direction and slow in another. A target can rate-limit only some protocols. Individual options are needed when a template does not fit. Numeric thresholds change between releases, so a report should record the Nmap version.

## Common Errors

One error is using `-T5` and then trusting filtered results. Another is setting `--max-rate` below `--min-rate`, which produces a configuration conflict. A third is forgetting that timing changes the evidence, not just the duration.

## Historical Context

Early scanners used fixed timeouts and fixed parallelism. Nmap introduced adaptive timing, which improved accuracy on variable networks. The templates were added to make common choices easy and later gained individual override options for fine control.

## Advanced Considerations

A mature lab pipeline bounds timing explicitly. It sets `--max-rate`, `--max-retries`, and a template in one place, then records those values with the output. This makes scans repeatable and prevents a change in defaults from changing the evidence. See [[Nmap-Automation]].

## Extended Discussion: Timing and Evidence

Every port state is produced under a timing regime. A result obtained with a very short timeout is weaker evidence than one obtained with a generous timeout and retries. A report should record the template and key overrides so that a reader can judge the strength of the result.

## Summary

Timing templates from `-T0` to `-T5` set groups of related controls. `-T3` is the default. Individual options adjust rates, retries, parallelism, and delays. Faster scans are noisier and less reliable; slower scans are more accurate but take longer.

## Historical Context

The first port scanners used fixed timeouts and a fixed number of retries. They worked on fast local networks but produced poor results when responses were slow. Nmap introduced adaptive timing, which measures real round-trip times and adjusts its own behaviour. The templates were added to give testers a simple way to express intent without setting every variable individually.

Over time, individual override options were added so that a tester could refine one aspect of timing without changing the whole template. That layering is why timing can be controlled at two levels: a broad template and specific limits.

## Verification With Verbose Output

Verbose and debug output reveal the timing decisions Nmap makes.

```bash
# Verbose scan showing host and port progress
nmap -v -sT -T3 -p 22,80 192.168.56.10

# Debug level one showing timing details in the lab
nmap -d1 -sT -T3 -p 80 192.168.56.10
```

Verbose output shows when hosts are discovered and ports are scanned. Debug output adds the estimated round-trip time and retry decisions. Reading these together with the XML timing values explains why a scan took a particular amount of time.

## Detailed Analysis of Rate and Parallelism

Rate controls and parallelism controls limit different things. `--min-rate` and `--max-rate` bound packets per second, which affects how a network observer sees the scan. `--min-parallelism` and `--max-parallelism` bound how many probes are outstanding at once, which affects local resource use and target load.

A scan can send many packets slowly with low parallelism, or a few packets quickly with high parallelism. The two settings are independent. When a target has low connection limits, reducing parallelism matters more than reducing rate. When a firewall rate-limits, reducing rate matters more.

Host grouping is a third dimension. `--min-hostgroup` and `--max-hostgroup` control how many hosts Nmap works on at a time. Scanning one host with a thousand ports differs from scanning a thousand hosts with one port, even when the total probe count is the same.

## Security Analysis for Defenders

Timing affects detection. Fast scans create high-rate patterns that are easy to alert on. Slow scans require cumulative correlation over a longer window. A defender who understands the templates can write rules for both cases.

Rate limiting changes the evidence. When a defender drops probes, Nmap increases its timeouts and retries, which slows the scan and can change port states. This interaction is a useful reminder that scanning is a dialogue between the tester and the network.

## Extended Discussion: Choosing Settings for a Report

A professional report records the timing template and any overrides because they affect the strength of the result. A port classified after five retries with a generous timeout is stronger evidence than one classified after a single quick probe. Keeping these values with the XML output makes the report reproducible.

## Additional Practical Notes

When comparing two scans, use the same timing settings unless timing is the variable under study. A difference in results caused by different templates is not a change in the target. Keeping settings stable is one of the simplest ways to make change detection meaningful.

## Summary of the Trade-off

Timing is a three-way balance between speed, accuracy, and noise. Templates express a broad choice. Individual options refine it. The default is suitable for lab work; production testing requires deliberate selection.

## Common Errors in Practice

A common mistake is using a faster template to make a slow scan finish, then reporting the filtered results as real. A second is setting rate limits that conflict with each other. A third is comparing two scans performed with different timing settings and attributing the difference to the target.

## Final Note on Scope

Aggressive timing increases the chance of disrupting a service. It should be used only in a controlled lab. Even in a lab, record the settings so that the evidence can be reproduced and explained.

## Extended Example: Observing Timing Changes

A lab experiment can show the effect of a template directly.

```bash
# Scan with the default template
sudo nmap -sS -T3 -p 1-1024 192.168.56.10 \
  -oX ~/recon-lab/outputs/timing-t3.xml

# Repeat with a polite template
sudo nmap -sS -T2 -p 1-1024 192.168.56.10 \
  -oX ~/recon-lab/outputs/timing-t2.xml
```

The `runstats/finished` element in each file records elapsed time. Comparing the two values shows the cost of the slower template. The port states should be identical in a stable lab; a difference suggests that the faster scan lost replies.

## Additional Discussion

Timing values are measurements of the path as much as settings of the scanner. A host that rate-limits replies changes the measured round-trip time, which changes Nmap's behaviour. A report that records the template and the measured `times` values gives a reader both the intent and the observed result.

A final practical rule is to choose timing before the scan, not during it. Changing settings mid-run is not possible, and changing them between runs breaks comparability. Record the chosen template with the evidence.

A final practical habit is to record elapsed time from `runstats` with each scan. It makes the cost of a template visible and supports evidence-based choices in later exercises.

A slower scan that produces reliable states is usually the better choice. Speed is valuable only when it does not change the evidence.

Reliability matters more than speed.

Choose deliberately and record the choice.

## Knowledge Check

- Which template is the default?
- What does `--max-retries` control?
- Why can a fast scan report false filtered ports?
- Which XML element holds measured timing values?

## References

- [Nmap Timing and Performance](https://nmap.org/book/man-performance.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Port Scanning Techniques](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Active Scanning T1595](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
