---
title: Clock Synchronization
aliases:
  - NTP Forensics
  - Time Synchronization Concepts
tags:
  - digital-forensics
  - log-analysis
  - concept
type: concept
category: log-analysis
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Clock Synchronization

> [!info]+ Key idea
>
> Clock synchronization keeps the clocks of different systems close to a common reference. Forensic timelines depend on it: when clocks disagree, event order becomes uncertain, and the size and cause of the disagreement must be recorded rather than ignored.

## 1. Fundamentals

### Definition and purpose

Clock synchronization is the process of adjusting computer clocks so that they agree with a reference. The most common method is the Network Time Protocol (NTP), which disciplines a local clock using time from servers. Precision Time Protocol (PTP) provides higher precision on specialised networks.

The purpose in forensics is comparability. A timeline that joins logs from several hosts assumes that their clocks mean roughly the same thing over the period being examined. If one host is minutes ahead, its events appear early or late. A synchronization mechanism reduces that error to a known and usually small range. An investigator still has to assess the remaining uncertainty.

This note explains how clocks work, how synchronization mechanisms behave, and how to reason about their limits. [[Timezones]] covers the separate question of offsets. [[Timestamp-Formats]] covers encoding. [[Network-Timeline-Lab]] demonstrates a deliberate clock offset.

### Why clocks drift

A computer clock is a hardware oscillator counted by software. No oscillator is exact. Temperature, age, and manufacturing variation cause the clock to run slightly fast or slow. The difference from true time is called drift or skew. Left alone, a clock may diverge by seconds per day.

Synchronization corrects drift by periodically comparing the local clock with a reference and adjusting it. Between corrections, the clock drifts again. The quality of a timeline therefore depends on how recently a host was corrected and how stable its oscillator is.

Drift is usually expressed in parts per million. A clock that drifts by 100 parts per million gains or loses roughly 0.36 seconds per hour, which is about 8.6 seconds per day. That sounds small, but over a day it becomes several seconds. In an incident that spans days, the difference can exceed the interval between events. An investigator should not assume that two hosts that were correct last week are still aligned today.

Temperature changes can make drift worse. A host that heats up under load may run at a different rate. A laptop that sleeps and wakes may have a different offset after each cycle. These details explain why a single offset measurement is rarely enough for a long investigation.

### Terminology defined at first use

- Clock drift: the gradual divergence of a clock from a reference.
- Offset: the instantaneous difference between a clock and the reference.
- Stratum: the distance in hops from a reference clock in NTP.
- Reference clock: a source of time considered accurate, such as an atomic clock or a GPS receiver.
- Discipline: the process of gradually adjusting a clock rather than jumping it.
- Step: an abrupt clock change.
- Slew: a gradual clock adjustment.

### A simple example

Two hosts log events at the same instant. One is synchronized and reports `10:00:00Z`. The other is three minutes fast and reports `10:03:00Z`. A naive merge places the second host's events three minutes early. If the investigator knows the offset from a time-service log, the events can be corrected. If not, the order is uncertain by at least three minutes.

## 2. Technical internals

### How NTP works

NTP exchanges timestamped messages between a client and a server. From the four timestamps in the exchange, the client estimates the network delay and the clock offset. It then adjusts its local clock. The protocol uses strata to describe distance from a reference clock. A stratum 1 server is directly connected to a reference clock. A stratum 2 server synchronises with stratum 1, and so on.

```mermaid
flowchart TD
  A["Reference clock"] --> B["Stratum 1 NTP server"]
  B --> C["Stratum 2 server"]
  C --> D["Client host"]
  D --> E["Local clock discipline"]
  E --> F["Timestamps in logs"]
  F --> G["Forensic timeline"]
```

The diagram shows the path from a reference clock to the timestamps in a log. Each hop adds a small uncertainty. The client's clock discipline adds another. A forensic timeline inherits all of them. The investigator should record the synchronization source of each host when that information is available.

Stratum is not a measure of accuracy by itself. A stratum 2 server with a good local network may be more accurate for a client than a distant stratum 1 server reached over a congested link. Network delay and its variation affect the estimate. An analyst should read the offset values rather than relying on stratum alone.

NTP also uses a concept called dispersion, which accumulates uncertainty from the path and from previous measurements over time. A high dispersion indicates that the client has low confidence in its estimate. Time-service logs may record it. When dispersion is high, a wider tolerance window is justified.

### Step and slew

A clock can be corrected abruptly by a step or gradually by a slew. A step changes the reported time instantly, sometimes by minutes. It can cause timestamps to go backwards, which produces out-of-order records in a log that is otherwise sequential. A slew adjusts the rate so that the clock catches up over time. It avoids backwards jumps but takes longer.

For forensics, a step near the incident window is important. It may produce a cluster of records with the same timestamp or a segment where time appears to run backwards. A slew produces a subtle pattern that is harder to see. Time-service logs usually record both. [[Log-Tampering-Indicators]] discusses how to distinguish a legitimate correction from manipulation.

Some systems refuse to step the clock after startup and only slew, because a backwards jump can break applications. Others step when the offset exceeds a threshold. The threshold is configuration that should be recorded. A correction that is larger than the threshold may indicate a manual action rather than routine discipline.

Clock discipline also affects packet captures. A capture host that steps its clock during recording produces timestamps that jump. Frames are still in the correct order on the wire, but their reported times are not monotonic. An analyst who sorts by timestamp rather than frame number may misorder them. [[Packet-Capture]] covers capture mechanics.

### Precision Time Protocol

PTP is designed for networks where microsecond or sub-microsecond accuracy matters. It uses hardware timestamping and a hierarchical clock architecture. It is common in financial systems, industrial control, and telecommunications. A forensic analyst may encounter PTP in such environments. The same principles apply: identify the source, the uncertainty, and any recent correction.

### Sources of time

Hosts may use several time sources. A battery-backed hardware clock keeps time while the system is off. A network protocol corrects it while running. A virtual machine may inherit time from its hypervisor. A container may share its host's clock. Cloud instances often use a provider-managed time service. Each source has different reliability.

A virtual machine is a special concern. If it is suspended and resumed, its clock may jump unless the hypervisor corrects it. A snapshot restored later may carry an old clock. An investigator working with virtual evidence should record the hypervisor's time settings.

Containers usually share their host's clock. They cannot set an independent time source. A log from a container therefore inherits the host's clock behaviour. This is useful because it reduces the number of clocks to assess, but it means that a host clock error affects every container on that host at once.

A battery-backed hardware clock may be wrong if the battery has failed. A host that starts with a wrong time and then synchronises will show a step in its logs at boot. That step is legitimate and should not be mistaken for tampering. Check boot records and time-service messages together.

### Measuring synchronization

Tools such as `timedatectl`, `ntpq`, and `chronyc` report synchronization state, offset, drift, and the selected source. These commands show current values, not necessarily values during an older incident. Logs from the time service provide history. An investigator should collect both and record the measurement time.

## 3. Forensic analysis

### Observed evidence

Observations include the synchronization state of each host, the reported offset, the last correction time, the stratum, and the time source. These observations come from configuration and time-service logs, not from the event records themselves.

A log line reporting an offset of 0.002 seconds is an observation about what the time service measured. The statement that the host was accurate to two milliseconds is an interpretation that depends on the measurement method. The statement that an event occurred at a precise instant is stronger still and usually unjustified.

### Artifact creation and storage location

Synchronization evidence is created by time services and stored in their logs. In an investigation these logs are acquired like any other source, hashed, and analysed on working copies. Derived calculations of offset and uncertainty are new artifacts that must be recorded.

When a timeline is corrected using a measured offset, keep both the original and corrected times. The correction is a transformation, not a new observation. [[Timestamp-Formats]] states the same rule for format conversion.

### Recovery method

To assess synchronization, the analyst first identifies each host's time source from configuration. Then they collect time-service logs covering the incident window. They look for steps, large offsets, and loss of synchronization. They compare repeated events across hosts to estimate any remaining difference.

A practical check is to find an event that both hosts record, such as a connection that appears in a client log and a server log. The difference in reported times is an estimate of the offset at that moment. A constant difference across several events supports a fixed offset. A changing difference supports drift.

The quality of this estimate depends on choosing truly shared events. A connection attempt recorded by a client and a connection accepted by a server are related but not identical moments. The delay between them is real. An analyst should use several pairs and look for a stable value rather than treating one pair as exact. The residual spread becomes part of the uncertainty.

Where a protocol carries its own timestamp, such as a challenge value or a transaction identifier with time, it can provide an independent reference. Such fields are not always present. Their use should be documented because a protocol timestamp may itself be generated by an untrusted clock.

### Supported and unsupported conclusions

Synchronization evidence supports statements about the relationship between clocks. It can show that a host was synchronized to a source at a stated time with a stated offset. It cannot prove that the reference was correct. It cannot establish the order of events closer together than the combined uncertainty.

A report should state the uncertainty for each source and the effect on any claimed order. If two events fall within the uncertainty window, the correct statement is that their order is indeterminate.

A useful way to express this is to give a range rather than a point. For example, a connection may have started between 08:00:00 and 08:00:03 because the two hosts' clocks differ by up to three seconds. This is more accurate than choosing one time. A reviewer can then judge whether the claim in the finding is compatible with the range.

### Alternative explanations and reliability

A clock jump may be a manual correction, a time-service step, a virtual machine resume, or manipulation. A loss of synchronization may be a network outage, a firewall rule, or a disabled service. The analyst lists alternatives and checks configuration and network logs.

Reliability depends on the source, the measurement, and the interval since the last correction. A host synchronized minutes before an event is more reliable than one synchronized days before. A host with no network time source may still be approximately correct, but that must be assessed rather than assumed.

A useful classification is to label each source as synchronized, unsynchronized, or unknown. Synchronized means that evidence shows a working time service near the event. Unsynchronized means that evidence shows it was absent or failing. Unknown means that no evidence was available. The label should appear in the timeline so that a reader can see which parts of the order are well supported.

### Correlation

Correlation should use a tolerance window derived from clock uncertainty. A window of one second may be appropriate for well-synchronized hosts. A window of minutes may be necessary for unsynchronized systems. The window should be recorded. [[Event-Correlation]] describes the broader method. [[Network-Timeline-Lab]] shows how a deliberate offset changes event order.

## 4. Practical implementation

### Investigation principles

Identify the time source for every host in scope. Collect time-service logs for the incident window. Record steps and large offsets. Estimate remaining offset from shared events. Apply corrections to derived timestamps only, and keep originals. State the uncertainty in the report.

### Command examples

Check synchronization status on a Linux host.

```bash
timedatectl status
```

Purpose: show whether the host is synchronized, which source it uses, and the local timezone. Expected output: a status block with lines for synchronization and time source. Interpretation: a host that is not synchronized may have an unreliable clock. Limitations: the output describes the present state, not the incident window.

Query NTP peers with `ntpq`.

```bash
ntpq -p
```

Purpose: list configured NTP peers and their offsets. Expected output: a table of peers with delay and offset columns. Interpretation: a small offset suggests good synchronization at the time of the query. Limitations: historical behaviour requires logs.

Query chrony sources with `chronyc`.

```bash
chronyc sources -v
```

Purpose: show chrony's view of its time sources. Expected output: a table with source state and offset. Interpretation: the selected source is marked in the output. Limitations: different tools use different markers, so read the documentation.

Review the time-service journal for history.

```bash
journalctl -u systemd-timesyncd --since "2026-11-27 09:00" --until "2026-11-27 11:00"
```

Purpose: show synchronization events in a one-hour window. Expected output: lines describing source changes and clock steps. Interpretation: a step at 09:30 explains a jump in log timestamps. Limitations: the service name differs between distributions, and older logs may have rotated away.

Compute an offset from two logs with Python.

```python
from datetime import datetime, timezone

def parse(value):
    return datetime.strptime(value, "%Y-%m-%dT%H:%M:%S").replace(tzinfo=timezone.utc)

client_events = ["2026-11-27T10:00:05", "2026-11-27T10:05:05"]
server_events = ["2026-11-27T10:00:03", "2026-11-27T10:05:03"]
offsets = [(parse(c) - parse(s)).total_seconds() for c, s in zip(client_events, server_events)]
print("offsets:", offsets)
```

Objective: estimate the clock offset between client and server from shared events. Dependencies: Python 3 standard library. Expected output: a list of offsets in seconds. Interpretation: a constant value supports a fixed offset. Error handling: the lists must be aligned to corresponding events. Evidence implications: record the calculation and keep the raw timestamps. Limitations: this assumes the two events are truly the same occurrence.

### Workflow summary

1. Identify every host whose logs are in scope.
2. Record each host's time source and synchronization configuration.
3. Acquire and hash time-service logs for the incident window.
4. Look for steps, slew periods, and loss of synchronization.
5. Estimate remaining offsets from shared events.
6. Define a tolerance window for each source.
7. Apply corrections only to derived values.
8. State the resulting uncertainty in the finding with a numeric window where possible.

A reviewer should be able to repeat each offset estimate from the notes alone. Record the raw timestamps from both sources, the pairs chosen, and the calculation, so that a later reviewer can see how the window was derived.

## 5. Advanced techniques

### Automation and continuous monitoring

Organisations can monitor clock offset continuously and alert on large deviations. Those alerts become evidence that a host lost synchronization. An investigator should request them when available. Record the monitoring system's own clock source, because it may share the same fault.

### Large-scale correlation

In large environments, thousands of hosts may contribute logs. Per-host offset estimates are impractical for every case. Analysts group hosts by synchronization source and apply a group-level uncertainty. Exceptions, such as hosts that lost synchronization, are handled individually.

### Virtual and cloud environments

Virtual machines and cloud instances depend on a hypervisor or provider time service. A restored snapshot may carry an old clock. A migrated virtual machine may briefly use a different source. Record these events from infrastructure logs when available. [[Cloud-Audit-Logs]] covers provider records.

### Anti-forensic indicators

An attacker with administrative access can change a clock. Signs include a step without a matching time-service event, a clock that disagrees with peers, and event sequences that reverse. A legitimate manual correction also produces a step, so check administrative records. [[Log-Tampering-Indicators]] describes related analysis.

### Research and emerging practice

Newer time protocols and hardware timestamping reduce uncertainty in specialised networks. Their use is growing in financial and industrial systems. An investigator should identify the protocol in use rather than assuming NTP. The forensic principle is unchanged: record the source, the uncertainty, and any correction.

Hardware timestamping deserves a specific note. When a network interface records the time at which a frame physically arrived, the timestamp avoids delays in the operating system. This improves precision but still depends on the interface clock being disciplined. A forensic analyst should not treat hardware timestamps as inherently correct.

> [!important]+ Timelines and uncertainty
>
> A merged timeline is only as accurate as its least reliable clock. State the uncertainty window and refuse to order events that fall inside it.

## References

- [RFC 5905: Network Time Protocol Version 4](https://www.rfc-editor.org/rfc/rfc5905) — IETF. Accessed 2026-11-27.
- [RFC 8189: Precision Time Protocol Version 2](https://www.rfc-editor.org/rfc/rfc8189) — IETF. Accessed 2026-11-27.
- [systemd timedatectl documentation](https://www.freedesktop.org/software/systemd/man/latest/timedatectl.html) — systemd project. Accessed 2026-11-27.
- [chrony documentation](https://chrony-project.org/documentation.html) — chrony project. Accessed 2026-11-27.
- [NTP Project documentation](https://www.ntp.org/) — Network Time Foundation. Accessed 2026-11-27.
- [NIST SP 800-92](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
