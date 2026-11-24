---
title: Timestamp Formats in tcpdump
aliases:
  - tcpdump -t Options
  - tcpdump Time Stamps
  - Nanosecond Capture tcpdump
tags:
  - linux
  - tcpdump
  - packet-capture
  - time
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Timestamp Formats in tcpdump

> [!info]+ Key idea
>
> Every printed line normally starts with a timestamp applied by the kernel when it processed the packet. The `-t` family changes how that time is displayed, from no timestamp to absolute epoch seconds, deltas, full dates, and deltas from the first packet. `-j` selects a timestamp source and `--time-stamp-precision` chooses microsecond or nanosecond resolution.

## Where the timestamp comes from

The manual is precise about this. A timestamp reflects the time the kernel applied a time stamp to the packet. It is not the instant the signal arrived at the network interface. The delay between the interface finishing reception and the kernel receiving an interrupt, and the delay between servicing that interrupt and applying the timestamp, are not accounted for.

For most learning and troubleshooting this difference is irrelevant. For precise timing analysis, such as measuring microsecond gaps between packets or correlating two captures from different machines, it matters a great deal. Clock accuracy depends on hardware and on whether the system uses a synchronised clock such as NTP or PTP.

By default, the timestamp is printed as hours, minutes, seconds, and fractions of a second since midnight, in the form `hh:mm:ss.frac`. The fraction's precision depends on the configured resolution, normally microseconds.

## The -t family of options

Five options control timestamp display. Each has a distinct purpose.

`-t` suppresses the timestamp entirely. Its syntax is just `-t`. This is useful when you want clean output for parsing or when timestamps are irrelevant.

`-tt` prints the timestamp as seconds since January 1, 1970, 00:00:00 UTC, plus fractional seconds. This is the Unix epoch format, convenient for machine processing and correlation with logs.

`-ttt` prints the delta between the current line and the previous line, at microsecond or nanosecond resolution depending on precision.

`-tttt` prints a full date and time: hours, minutes, seconds, and fractions since midnight, preceded by the date.

`-ttttt` prints the delta between the current line and the first line.

```bash
# No timestamp
sudo tcpdump -i eth1 -n -t -c 5

# Epoch seconds
sudo tcpdump -i eth1 -n -tt -c 5

# Delta from previous line
sudo tcpdump -i eth1 -n -ttt -c 5

# Full date and time
sudo tcpdump -i eth1 -n -tttt -c 5

# Delta from the first line
sudo tcpdump -i eth1 -n -ttttt -c 5
```

No special privilege is needed for a particular timestamp format, beyond that required to open the live interface. Output is the normal description with the chosen prefix. Verification is to capture a short burst of packets, such as four pings spaced one second apart, and confirm that the deltas are close to one second while the full date matches the system clock.

An illustrative comparison using the same notional packets follows. These values are chosen to show the format and are not captured from a real session.

```text
Illustrative formats only, not a live capture:

default   14:32:10.123456 IP 192.168.56.1 > 192.168.56.10: ICMP echo request
-tt       1732533130.123456 IP 192.168.56.1 > 192.168.56.10: ICMP echo request
-ttt      0.000000 IP ... first line often shows zero
-tttt     2026-11-25 14:32:10.123456 IP ...
-ttttt    0.000000 IP ... first line often shows zero
```

> [!note]+ Deltas depend on capture order
>
> A delta is calculated between printed lines, not between packets on the wire. If a filter excludes some packets or if packets are processed out of order, the delta reflects the sequence tcpdump saw. Do not treat a delta as a precise wire-level gap without considering filtering and processing effects.

## Choosing the right format

Each format suits a different task. The default is good for human reading during a short session. `-tttt` is better when a capture spans midnight or when you need a date in a report. `-tt` is best for correlation with other timestamps in log files because epoch seconds are unambiguous across systems and time zones. `-ttt` and `-ttttt` are best for studying timing patterns, such as the interval between retransmissions or the spacing of a scan. `-t` is best when you will parse output and supply your own time reference.

```mermaid
flowchart TD
    A["What do you need"] --> B{"Human reading"}
    B -->|Yes| C["Use default or -tttt"]
    B -->|No| D{"Correlate with logs"}
    D -->|Yes| E["Use -tt epoch seconds"]
    D -->|No| F{"Study timing gaps"}
    F -->|Yes| G["Use -ttt or -ttttt"]
    F -->|No| H["Use -t and parse yourself"]
```

## Timestamp precision

The `--time-stamp-precision` option sets capture precision to either `micro` or `nano`. The long values are `micro` for microsecond resolution and `nano` for nanosecond resolution. The shorthands `--micro` and `--nano` are equivalent.

```bash
# Request nanosecond precision while capturing
sudo tcpdump -i eth1 -n --time-stamp-precision=nano -c 5

# Shorthand form
sudo tcpdump -i eth1 -n --nano -c 5

# Explicit microseconds, the default
sudo tcpdump -i eth1 -n --micro -c 5
```

The manual warns that high precision availability and actual accuracy are platform and hardware dependent. Requesting nanoseconds does not make a clock nanosecond-accurate; it only asks the capture mechanism to record nanosecond-resolution values when the hardware and driver can supply them.

There is a file-format consequence. When captures made with nanosecond accuracy are written to a savefile, timestamps are stored with nanosecond resolution and the file uses a different magic number to indicate seconds and nanoseconds. Not all programs that read pcap files can read those captures. Verify that your analysis tool supports nanosecond pcap before adopting it in a workflow.

When reading a savefile, `--time-stamp-precision` converts timestamps to the requested precision. If you request less precision than the file contains, information is lost. The manual notes that `--micro` truncates timestamps from a nanosecond file, while `--nano` adds trailing zeros to timestamps from a microsecond file.

```bash
# Read a nanosecond capture but display microseconds
tcpdump -n -r nano.pcap --micro
```

## Timestamp types and -j

The `-j tstamp_type` option selects the timestamp type for the capture. The long form is `--time-stamp-type=tstamp_type`. Available names are described in the pcap-tstamp manual page, and not every type is valid for a given interface.

Common types include `host`, which uses the host clock when the packet is read by the kernel, and hardware-related types on adapters that support them. Hardware timestamps can be far more accurate for network measurement because they are applied at the interface rather than later in the software path.

```bash
# List supported timestamp types for an interface
tcpdump -J -i eth1

# Use a specific type if listed
sudo tcpdump -i eth1 -n -j host -c 5
```

The `-J` option, long form `--list-time-stamp-types`, lists the supported types for the interface and exits. If the type cannot be set, no types are listed. No special privilege is needed to list, though the interface must be accessible.

> [!important]+ Do not assume hardware timestamps exist
>
> Many virtual machines and ordinary Ethernet adapters support only host timestamps. If `-J` lists only `host`, that is the entire set available. Requests for other types will fail. Verify with `-J` rather than guessing.

## How precision and format interact

The `-ttt` and `-ttttt` deltas use the resolution selected by `--time-stamp-precision`. With microseconds, a delta of 0.000120 means 120 microseconds. With nanoseconds, the same gap might print as 0.000120000. This matters when comparing captures from tools configured differently.

Combining `-t` with a delta option is contradictory: `-t` removes the timestamp, so a delta cannot be shown. In practice later options win or the flags conflict depending on the build; verify with a short run rather than assuming. For clean scripts, choose exactly one timestamp option.

## Reading timestamps from saved files

When tcpdump reads a file with `-r`, the timestamps come from the file and are not regenerated. This makes the `-t` family a display choice for offline analysis. You can switch from the original default format to epoch seconds for correlation with application logs without changing the file.

```bash
# Display a saved capture in epoch time
tcpdump -n -r session.pcap -tt

# Display deltas from the first packet
tcpdump -n -r session.pcap -ttttt
```

The saved file itself is unchanged. If you want to convert its precision, use the precision flags on the read command, understanding that reducing precision is irreversible in the displayed output though the file remains intact.

## Troubleshooting timestamp issues

If all lines show the same timestamp, you may be reading a capture from a tool that stamps all packets at file-write time, or you may be using `-t` accidentally. If timestamps look wrong by hours, the system clock or time zone is misconfigured; epoch output with `-tt` helps diagnose this because it is independent of local time zone display.

If deltas are negative or nonsensical, packets may have been processed out of order, or the capture may have been merged from multiple sources. If nanosecond precision produces unreadable files in another tool, write with microsecond precision instead or confirm the other tool's support.

If hardware timestamps are unavailable, accept host timestamps and avoid conclusions that require sub-microsecond accuracy. The manual reminds us that even the kernel timestamp lags the true wire arrival time.

## Security and forensic considerations

Timestamps are evidence. In network forensics, the accuracy and source of a timestamp affect what can be claimed. A capture used in an investigation should record the clock source, precision, and synchronisation state. See `09-Digital-Forensics/` in this vault for the broader evidence-handling workflow.

Attackers can manipulate timing to evade detection, for example by slowing a scan so that threshold-based alerts do not fire. Delta output is a useful way to study such patterns. Conversely, a defender should not assume that a tool's timestamps are precise enough to prove exact ordering between two hosts without synchronised clocks.

## Automation example

A Python script can capture a small number of packets with epoch timestamps and parse the first field into a numeric value for analysis.

```python
import subprocess

cmd = ["sudo", "tcpdump", "-i", "eth1", "-n", "-tt", "-c", "50"]
proc = subprocess.run(cmd, capture_output=True, text=True, check=True, timeout=60)
times = []
for line in proc.stderr.splitlines():
    first = line.split(maxsplit=1)[0] if line else ""
    try:
        times.append(float(first))
    except ValueError:
        continue
if times:
    print("span in seconds:", round(times[-1] - times[0], 6))
```

This depends on `-tt` placing a numeric epoch value first. Verify against your version. For precise work, parse a pcap file with a library that reads the per-packet timestamp field directly rather than parsing text.

## Cleanup

Stop captures cleanly, store or discard files according to your lab policy, and restore any timestamp configuration you changed on an interface if you altered hardware settings through other tools.

## Summary

The `-t` family controls display: none, epoch, inter-packet delta, full date, or delta from the first packet. `--time-stamp-precision` selects microsecond or nanosecond resolution, with file-format implications. `-j` selects a timestamp source and `-J` lists valid types. Remember that the kernel timestamp lags the true wire arrival time, so precision claims must be modest.

## Clock synchronisation and timestamp trust

A timestamp is only as meaningful as the clock that produced it. On a standalone lab machine the clock may drift or may be set incorrectly, which shifts every timestamp in a capture. On a network of lab machines, unsynchronised clocks make it impossible to place events from different captures on a common timeline.

The Network Time Protocol, specified in RFC 5905, is the usual way to synchronise hosts. The Precision Time Protocol provides higher accuracy where hardware supports it. The manual warns that nanosecond precision availability and accuracy depend on hardware, so requesting `-j` with a hardware timestamp type or using `--nano` does not guarantee accuracy.

```bash
# Check synchronisation state before a timing-sensitive capture
timedatectl status

# On systems using chrony, inspect source state
chronyc tracking
```

For a capture that will be used as evidence, record the clock source, the synchronisation state, and the precision setting alongside the file. A few lines of metadata make the difference between a timestamp that can be trusted and one that is merely a number.

## Correlating distributed captures

When two captures are taken on different hosts, start by establishing the clock offset between them. A simple method generates a packet that both hosts see, such as a broadcast ICMP echo request, and compares the timestamp each capture assigned to it. The difference approximates the offset.

```bash
# On both hosts, capture the same broadcast ping with epoch timestamps
sudo tcpdump -i eth1 -n -tt -c 10 'icmp and broadcast'
```

If host A stamps the shared packet at time T and host B stamps it at T + 0.4 seconds, the captures have a 400 millisecond offset. Subtracting that offset from one file places events on a common timeline.

Delta output is useful here. `-ttt` shows the gap between consecutive lines within one capture, and those gaps are independent of absolute clock offset. Comparing patterns of gaps between two captures can reveal whether they observed the same sequence of events, even when the absolute times differ.

## Timestamp pitfalls in analysis

Several errors recur. A capture spanning midnight is confusing with the default format because the date is absent; use `-tttt`. A capture read with a different precision than it was written shows either truncated values or added zeros; neither changes the file, but the displayed values may mislead. A delta from the first packet is not the same as a delta from the previous packet; `-ttt` and `-ttttt` answer different questions.

```bash
# Compare the two delta formats on the same file
tcpdump -n -r session.pcap -ttt -c 10
tcpdump -n -r session.pcap -ttttt -c 10
```

A final pitfall is assuming that the kernel timestamp equals wire arrival. The manual explicitly states that it does not, and that interrupt and scheduling delays are not accounted for. For most learning this is fine; for precise measurement it is not, and hardware timestamps or a dedicated measurement tool are required.

## Choosing one format per workflow

For a live terminal session the default format is easiest to read. For a report use `-tttt`. For machine parsing use `-tt`. For timing studies use `-ttt` or `-ttttt`. Mixing formats within one workflow invites mistakes, so decide at the start and document the choice.

```bash
# A consistent set for an automated report
tcpdump -n -r session.pcap -tttt 'tcp port 443' > report-lines.txt
tcpdump --count -r session.pcap 'tcp port 443' > report-count.txt
```

Keeping the human-readable and machine-count outputs separate avoids trying to parse prose.

## References

- [tcpdump(1) manual page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump and libpcap developers, version 5.0.0-PRE-GIT manual page, updated 20 November 2026. Accessed 2026-11-25.
- [pcap-tstamp(7) manual page](https://www.tcpdump.org/manpages/pcap-tstamp.7.html) — tcpdump and libpcap developers, current. Accessed 2026-11-25.
- [pcap-savefile(5) manual page](https://www.tcpdump.org/manpages/pcap-savefile.5.html) — tcpdump and libpcap developers, current. Accessed 2026-11-25.
- [Linux time(7) manual page](https://man7.org/linux/man-pages/man7/time.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [RFC 5905 Network Time Protocol Version 4](https://www.rfc-editor.org/rfc/rfc5905) — IETF, June 2010. Accessed 2026-11-25.
- [Ubuntu tcpdump package documentation](https://packages.ubuntu.com/noble/tcpdump) — Ubuntu, 24.04 LTS. Accessed 2026-11-25.
