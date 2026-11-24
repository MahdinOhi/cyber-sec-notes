---
title: Troubleshooting tcpdump
aliases:
  - tcpdump Errors
  - tcpdump Not Capturing
  - tcpdump Permission Denied
tags:
  - linux
  - tcpdump
  - packet-capture
  - troubleshooting
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Troubleshooting tcpdump

> [!info]+ Key idea
>
> Most tcpdump problems fall into a few families: privileges, interface selection, filter syntax, empty output, packet loss, and malformed packets. A disciplined method checks each layer in order and uses `-d`, `-c`, and the final summary to turn a vague failure into a specific cause.

## A troubleshooting method

Random flag guessing wastes time. A reliable method moves from the simplest checks to the more detailed ones.

Start with the version and the interface list. Confirm that tcpdump can see the device you intend to use. Confirm that the device is up and has an address. Compile the filter before capturing. Run a short bounded capture while generating known traffic. Read the final summary and check drops. Only then adjust advanced options.

```mermaid
flowchart TD
    A["Check version and interface list"] --> B["Check interface is up"]
    B --> C["Compile filter with -d"]
    C --> D["Run short -c capture with known traffic"]
    D --> E{"Packets appear"}
    E -->|No| F["Remove filter and retry"]
    E -->|Yes| G{"Drop count high"}
    F --> H["Check privileges and topology"]
    G -->|Yes| I["Narrow filter reduce snaplen raise buffer"]
    G -->|No| J["Capture is usable"]
```

## Problem: permission denied

A message such as "permission denied" when opening an interface means the process lacks the privileges to create a capture socket. On Linux this requires root or the CAP_NET_RAW capability.

```bash
# Confirm who you are and your capabilities
id
sudo tcpdump -i eth1 -n -c 3
```

The fix is to use sudo or grant the specific capability to a dedicated lab account. Capability-based access is more granular but must be managed carefully.

```bash
# Grant CAP_NET_RAW and CAP_NET_ADMIN to a binary, in a lab only
sudo setcap cap_net_raw,cap_net_admin=eip /usr/sbin/tcpdump
```

> [!warning]+ Capabilities on a binary are a security decision
>
> Granting capabilities to tcpdump allows any user who can execute it to capture packets. In a shared environment this may violate policy. Prefer sudo with a narrow command rule in a lab, and remove the capability afterwards.

A related case is a capture that opens successfully but fails to write its savefile. If `-Z` is used, privileges are dropped before the output file is opened, so the target user must be able to write there. Choose a writable directory or omit `-Z`.

## Problem: no suitable interface found

This message means libpcap found no device it could use. Common causes are a wrong interface name, an interface that is down, missing drivers, or a container that has no network device exposed.

```bash
# List what libpcap can see
tcpdump -D

# List kernel interfaces and their state
ip link show

# Bring a lab interface up if appropriate
sudo ip link set eth1 up
```

Another cause is a virtual environment where the expected interface has a predictable name such as `enp0s3` rather than `eth0`. Always use the exact name from `tcpdump -D` rather than assuming.

## Problem: empty capture with no error

This is the most common complaint and the hardest to diagnose because there is no message. Work through the possible causes systematically.

First, remove the filter entirely. If packets then appear, the filter is the problem. Compile it with `-d` and check the logic, especially implicit protocol sets and direction qualifiers.

Second, confirm traffic actually passes the interface. Generate a known ping from another lab machine while capturing.

Third, check the interface. A host-only lab may use a different adapter than the one with internet access.

Fourth, check privileges, since some builds refuse silently in unusual configurations.

Fifth, consider the topology. On a switched network, your interface sees only traffic addressed to it, broadcast traffic, and multicast traffic it joined. Promiscuous mode does not defeat switching. Use a host-only topology, a span port, or capture on one of the communicating hosts.

Sixth, check that `-c` was not set to a very small value or that a snap length is not cutting off the fields your filter tests.

```bash
# Systematic empty-capture investigation
sudo tcpdump -i eth1 -n -c 5
sudo tcpdump -i eth1 -n -c 5 'icmp'
tcpdump -d -i eth1 -- 'icmp'
ping -c 2 192.168.56.10
```

## Problem: filter syntax errors

A message such as "syntax error in filter expression" means the grammar could not be parsed. Common causes are unescaped keywords, unbalanced parentheses, and shell interpretation of special characters.

```bash
# Escape a protocol name that is also a keyword
tcpdump -d -- 'proto \tcp'

# Quote a filter containing parentheses or ampersands
tcpdump -d -- 'tcp[tcpflags] & tcp-syn != 0'

# Use the -- delimiter before the expression
tcpdump -d -i eth1 -- 'host 192.168.56.10'
```

The manual recommends options first, a `--` delimiter, then the expression as a single quoted string. This pattern works with all expressions regardless of environment settings. On Windows cmd.exe, use double quotes.

A filter that compiles but matches nothing is different from a syntax error. Check the compiled program with `-d` and verify the field offsets. For byte-level filters, test against a saved capture where you already know the answer.

A name-related error such as "unknown host lab-target" means name resolution failed. Use numeric addresses.

## Problem: packets dropped by kernel

A nonzero drop count means the capture is incomplete. The causes and fixes are covered fully in Ring-Buffers, but the quick response is to narrow the filter, reduce snap length, increase the buffer, and stop printing to a slow terminal.

```bash
# A low-loss configuration
sudo tcpdump -i eth1 -n -s 128 -B 8192 -w compact.pcap \
  -- 'tcp port 443 and host 192.168.56.10'
```

Remember that a reported zero does not prove a perfect capture on every platform; some systems do not report drops. Cross-check driver statistics with `ethtool -S` if completeness matters.

## Problem: truncated packets

Markers such as `[|tcp]` or `[|ip]` indicate that the snap length cut off the packet. Use `--lengths` to compare captured length with original length.

```bash
sudo tcpdump -i eth1 -n -s 96 --lengths -c 10
```

The fix is to increase `-s`, up to the default of 262144 for whole packets. If you are reading an old file, the missing bytes cannot be recovered; recapture. Encapsulation such as VLAN or Wi-Fi headers consumes extra bytes, so a snap length that works on plain Ethernet may be too small on a tagged link.

## Problem: checksums reported as bad

Verbose output may show bad IP, TCP, or UDP checksums. On many systems this is caused by checksum offload, where the network card computes the checksum after tcpdump sees the packet.

```bash
# Check whether offload is enabled
ethtool -k eth1 | grep -i checksum

# Compare with verification disabled
sudo tcpdump -i eth1 -n -v -K -c 10
```

If bad checksums disappear with `-K` and offload is enabled, the warning was an artefact. If offload is off, investigate genuine corruption or malformed traffic. Do not disable verification reflexively; it is a useful signal.

## Problem: unexpected output or confusing lines

If names appear where you expected numbers, add `-n`. If lines are too long, add `-q`. If you cannot see MAC addresses, add `-e` and check that you are not using the cooked `any` interface. If output is delayed, add `-l` or `-U`. If a single packet spans many lines, you are probably using `-X`, `-XX`, `-A`, `-x`, or `-xx`; remove the payload option.

If packets from `any` include extra interface names and direction markers, that is expected behaviour for the cooked pseudo-interface, not a fault.

## Problem: version differences

tcpdump and libpcap evolve. Defaults, supported options, and protocol decoders differ between releases. The current manual page documents 5.0.0-PRE-GIT and libpcap 1.11.1-PRE-GIT, while many systems ship 4.99.x.

```bash
tcpdump --version
man tcpdump
man pcap-filter
```

Always consult the manual installed on the system you are using when an option behaves unexpectedly. Specific areas where versions differ include the default snap length, nanosecond precision support, rpcap availability, and some protocol decoders.

## A diagnostic matrix

The table below maps symptoms to the first checks to perform.

| Symptom | First check | Likely cause |
|---|---|---|
| Permission denied | `id`, `sudo -n true` | No CAP_NET_RAW or root |
| No suitable interface | `tcpdump -D`, `ip link` | Wrong name, interface down |
| Empty capture | Remove filter, generate ping | Filter or topology error |
| Syntax error | `tcpdump -d` with quotes | Shell or escaping problem |
| Drops reported | Check filter, `-s`, `-B` | Buffer overflow |
| Truncated packets | `--lengths` | Snap length too small |
| Bad checksums | `ethtool -k`, `-K` | Offload artefact |
| Delayed output | `-l`, `-U` | Buffering |
| Unreadable file | Check precision and magic | Nanosecond format mismatch |

## Verification techniques

Verification means proving that the capture answers your question. Four techniques are reliable. Compile filters with `-d` before use. Run short captures with `-c` before long ones. Generate controlled traffic with `ping`, `curl`, or `nc` against a local lab service so you know what should appear. Read the final summary and confirm that drops are acceptable.

For quantitative work, use `--count` on a saved file to get a fast packet total and compare it with an independent count from a library.

```bash
# Compile, test, then capture
tcpdump -d -i eth1 -- 'tcp port 80 and host 192.168.56.10'
sudo tcpdump -i eth1 -n -c 5 -- 'tcp port 80 and host 192.168.56.10'
curl http://192.168.56.10/ >/dev/null
tcpdump --count -r test.pcap
```

## Security and safety notes

Troubleshooting often involves relaxing filters and privileges, which can expose more traffic than intended. Do all experiments in a lab. If you temporarily grant capabilities or passwordless sudo, remove them afterwards. If you capture full payloads while debugging, delete those files when finished.

When reading capture files supplied by others, use a current version and no privileges; parser bugs have existed historically.

## Automation: a preflight checker

A Bash preflight script can check privileges, list interfaces, and compile a filter before a capture begins.

```bash
#!/bin/bash
set -euo pipefail
IFACE="eth1"
FILTER="${1:-icmp}"
echo "User: $(id -un)"
echo "Interfaces:"
tcpdump -D
echo "Interface state:"
ip link show "$IFACE"
echo "Compiled filter:"
tcpdump -d -i "$IFACE" -- "$FILTER"
```

A Python version can capture stderr from a short test run and flag a nonzero drop count automatically.

```python
import re
import subprocess

iface = "eth1"
flt = "icmp"
probe = subprocess.run(
    ["sudo", "tcpdump", "-i", iface, "-n", "-c", "20", "--", flt],
    capture_output=True, text=True, check=True, timeout=30
)
drop_match = re.search(r"(\d+) packets dropped by kernel", probe.stderr)
drops = int(drop_match.group(1)) if drop_match else -1
lines = [line for line in probe.stderr.splitlines() if "IP" in line or "ARP" in line]
print("packet lines:", len(lines))
print("reported drops:", drops)
```

The parsing depends on exact output wording and should be validated on the installed version before it is trusted.

## Summary

Diagnose tcpdump problems in layers: privileges, interface, filter, traffic, loss, and interpretation. Use `-d` to validate filters, `-c` to bound tests, `--lengths` to see truncation, `-K` to test offload artefacts, and the final summary to check drops. Consult the manual matching your installed version, because defaults and features change.

## Interpreting the three summary numbers

The summary printed at exit is a diagnostic instrument, not boilerplate. Reading it carefully resolves many apparent failures.

Packets captured is the number tcpdump received and processed. If this is zero, no packets reached the printer, which points to a filter, interface, or privilege problem.

Packets received by filter has a meaning that depends on the operating system and its configuration. On some systems it counts all packets seen by the capture mechanism regardless of whether they matched; on others it counts only matching packets. Do not compare this number across platforms. Its value is mainly useful in relation to the other two numbers on the same host.

Packets dropped by kernel is the number discarded because the capture buffer was full. A large value relative to packets captured means the capture is incomplete and cannot support quantitative conclusions.

```text
Illustrative relationships only, not a live capture:

captured  = 950
filtered  = 1000
dropped   = 50
```

In this notional example the filter selected about a thousand packets but fifty were lost before processing. The fix is to reduce work per packet or increase the buffer, as described in Ring-Buffers.

## When to move to Wireshark

tcpdump is excellent at capturing and at quick line-oriented inspection. It is not the best tool for every question. Move a file to Wireshark when you need to follow a TCP stream, view a protocol hierarchy, filter on decoded fields rather than raw bytes, or reconstruct a conversation across many packets.

```bash
# Capture narrowly with tcpdump, then analyse in Wireshark
sudo tcpdump -i eth1 -n -w handoff.pcap -- 'host 192.168.56.10 and tcp port 80'
wireshark handoff.pcap
```

The division of labour is deliberate. tcpdump runs on machines without a display and captures with minimal overhead. Wireshark runs on a workstation where rich analysis is comfortable. See the Wireshark notes in this domain for display filters and stream analysis.

## Building a personal checklist

A short checklist turns troubleshooting into a repeatable procedure. Keep it beside you while learning.

First, run `tcpdump --version` and record it. Second, run `tcpdump -D` and copy the exact interface name. Third, confirm the interface is up with `ip link`. Fourth, compile the filter with `-d`. Fifth, capture five packets with no filter while generating a ping. Sixth, add the filter and capture ten packets. Seventh, read the summary and check drops. Eighth, adjust `-n`, `-e`, `-s`, or `-B` according to what is missing.

```bash
# The checklist as a single command sequence
tcpdump --version
tcpdump -D
ip link show eth1
tcpdump -d -i eth1 -- 'icmp'
sudo tcpdump -i eth1 -n -c 5
sudo tcpdump -i eth1 -n -c 10 -- 'icmp'
```

Following this order prevents the most common mistake, which is changing several settings at once and losing track of what fixed the problem. Change one thing, test, and record the result.

## Recording what you changed

Troubleshooting often involves several tentative changes. Keep a short log of each command and its result, either mentally or in a text file. When a problem is fixed, the log shows which change mattered and prevents the same mistake from returning in a future lab.

```bash
# A simple troubleshooting log entry
printf '%s\n' "$(date -Is) added -n and -e, MAC addresses now visible" >> debug.log
```

This habit is especially valuable in automation, where a fix applied to one script should be applied to the others.

## References

- [tcpdump(1) manual page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump and libpcap developers, version 5.0.0-PRE-GIT manual page, updated 20 November 2026. Accessed 2026-11-25.
- [pcap-filter(7) manual page](https://www.tcpdump.org/manpages/pcap-filter.7.html) — tcpdump and libpcap developers, version 1.11.1-PRE-GIT manual page, updated 16 September 2026. Accessed 2026-11-25.
- [Linux capabilities(7) manual page](https://man7.org/linux/man-pages/man7/capabilities.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [ethtool(8) manual page](https://man7.org/linux/man-pages/man8/ethtool.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux ip-link(8) manual page](https://man7.org/linux/man-pages/man8/ip-link.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Ubuntu tcpdump package documentation](https://packages.ubuntu.com/noble/tcpdump) — Ubuntu, 24.04 LTS. Accessed 2026-11-25.
