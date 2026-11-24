---
title: Host Discovery Practical
aliases:
  - Nmap Ping Scan Lab
  - Practical Host Discovery
  - Nmap -sn Workflow
tags:
  - nmap
  - host-discovery
  - scanning
  - practical
  - lab
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Host Discovery Practical

> [!info]+ Key idea
>
> Host discovery answers one question before any port scan: which addresses in a range are alive right now from this scanner? In the lab you control the answers, so you can compare each discovery probe with ground truth and learn exactly what a "host up" line means.

> [!warning]+ Authorized use only
>
> All examples scan only `192.168.56.0/24`, an isolated host-only network. Never sweep public ranges or networks outside your authorization. The scanner is `192.168.56.10` and the known target is `192.168.56.20`. Keep timing polite with `-T2` or `-T3` and take a snapshot before the exercises.

## Relationship to the theory path

The reasoning behind discovery probes, the default probe set, and the ARP behaviour on a local network are explained in `Reconnaissance-Tools/Nmap/Host-Discovery-Nmap.md`. The timing model behind `-T0` through `-T5` is in `Reconnaissance-Tools/Nmap/Timing-Templates.md`, and firewall-related behaviour is in `Reconnaissance-Tools/Nmap/Firewall-Detection.md`. This note assumes those concepts and covers only command construction, result interpretation, and reporting. For the overall lab setup, start with [[Nmap-Practical-Overview]].

> [!note]+ Version basis and verification
>
> Commands are written for Nmap 7.9x syntax from the official Reference Guide and were not executed while this note was written. Confirm with `nmap -V` in your lab. All output blocks labelled illustrative are examples for interpretation practice, not captured results.

## Lab ground truth

Write down the expected answers before scanning. On the target `192.168.56.20` run:

```bash
ip -4 addr show
ss -lntup
```

`ip -4 addr show` confirms the target address. `ss -lntup` lists listening TCP and UDP sockets with owning processes; it is your independent evidence that the host is running. On the scanner, `ping -c 2 192.168.56.20` confirms ICMP echo reachability. The host-only gateway at `192.168.56.1` and the scanner at `192.168.56.10` will also respond to a sweep, so the range contains three expected responders.

## Choosing a discovery method

Different probes answer different questions. The lab lets you trigger each one deliberately.

| Command flag | Probe sent | What it proves | When to use it |
|---|---|---|---|
| `-sn` | Default discovery set, no port scan | Host responds to at least one default probe | First sweep of a lab range |
| `-PR` | ARP request | Address is mapped to a live local MAC | Local Ethernet only |
| `-PE` | ICMP echo request | Host answers ping | Host allows ICMP |
| `-PP` | ICMP timestamp request | Host answers a less common ICMP query | ICMP echo is filtered |
| `-PM` | ICMP address mask request | Host answers another ICMP query | Optional extra evidence |
| `-PS22` | TCP SYN to port 22 | Port 22 triggers SYN-ACK or RST | TCP stack is reachable |
| `-PA80` | TCP ACK to port 80 | Port 80 answers with RST | Stateful firewall drops SYN |
| `-PU53` | UDP to port 53 | ICMP port unreachable or UDP answer | UDP reachability check |
| `-Pn` | No discovery probes | Treat every address as up | Known host that blocks discovery |

The default local-network behaviour includes ARP because ARP operates at layer 2 and cannot be routed off the local segment. That is why a sweep of `192.168.56.0/24` usually produces `arp-reply` reasons rather than `echo-reply`. A sweep of a distant network would use routed probes instead; that case is outside this lab.

## Workflow diagram

```mermaid
flowchart TD
    A["Define lab range"] --> B["Record ground truth"]
    B --> C["Run default sweep with -sn"]
    C --> D["Compare responders with inventory"]
    D --> E{"Missing known host?"}
    E -->|"yes"| F["Try TCP and ICMP probes"]
    E -->|"no"| G["Save XML and report"]
    F --> H["Try -Pn on known target"]
    H --> G
    G --> I["Parse XML into host list"]
```

The decision node is the practical heart of discovery: a missing host is not proof that it is down. It may be filtering the probe. The workflow tries alternate probes before changing the conclusion.

## Exercise 1: the default sweep

```bash
mkdir -p nmap
nmap -sn 192.168.56.0/24 -oA nmap/discovery-default
```

`mkdir -p nmap` creates the output directory without error if it already exists. `nmap -sn` runs host discovery and suppresses port scanning, which makes the sweep fast and quiet. `192.168.56.0/24` is the entire lab range. `-oA nmap/discovery-default` writes text, XML, and grepable output with one base name.

Inspect the saved text file:

```bash
cat nmap/discovery-default.nmap
```

`cat` prints the file so you can read the exact wording Nmap produced. Add `-v` to the scan next time if you want per-probe detail in the text output.

Illustrative output (lab demonstration, not captured from a live scan):

```text
Nmap scan report for 192.168.56.1
Host is up (0.00024s latency).
Nmap scan report for 192.168.56.10
Host is up (0.00006s latency).
Nmap scan report for 192.168.56.20
Host is up (0.00018s latency).
Nmap done: 256 IP addresses (3 hosts up) scanned in 1.94 seconds
```

Interpretation: `Host is up` means at least one discovery probe produced a response attributed to that address. The latency in parentheses is the round-trip estimate, not a measurement of service quality. The summary counts all 256 addresses in a `/24`, including the network and broadcast addresses, even though they cannot be assigned to hosts.

## Exercise 2: request specific reasons

```bash
sudo nmap -sn -PR 192.168.56.0/24 --reason -v -oA nmap/discovery-arp
```

`sudo` supplies the privileges needed for raw packet operations. `-PR` forces ARP discovery, valid only for the local Ethernet segment. `--reason` adds the packet-level explanation to each state line in normal output. `-v` increases verbosity so that Nmap reports which probes it is using. `-oA nmap/discovery-arp` saves the results separately from the first sweep.

Illustrative output (lab demonstration, not captured from a live scan):

```text
Nmap scan report for 192.168.56.20
Host is up, received arp-reply (0.00018s latency).
```

The phrase `received arp-reply` is the evidence. A report that says "host alive" is weaker than one that says "host answered an ARP request from the lab scanner at 09:20". Keep the reason string in your notes.

## Exercise 3: isolate each probe type

Run one command per probe so that the effect is unambiguous. Use `-n` to disable reverse DNS lookups, which keeps the output short and prevents delays from name resolution.

```bash
sudo nmap -sn -PE -n 192.168.56.20 --reason
sudo nmap -sn -PP -n 192.168.56.20 --reason
sudo nmap -sn -PS22 -n 192.168.56.20 --reason
sudo nmap -sn -PA80 -n 192.168.56.20 --reason
sudo nmap -sn -PU53 -n 192.168.56.20 --reason
```

`-PE` sends an ICMP echo request and expects an echo reply. `-PP` sends an ICMP timestamp request and expects a timestamp reply. `-PS22` sends a TCP SYN to port 22; a SYN-ACK means the port is open, an RST means the port is closed, and either response proves the host is live. `-PA80` sends a TCP ACK to port 80; most TCP stacks answer with RST whether the port is open or closed, which helps when SYN packets are filtered. `-PU53` sends a UDP datagram to port 53; an ICMP port unreachable message proves the host is live even though the port may be closed. `-n` prevents reverse DNS in all five commands. `--reason` prints which reply justified the up state.

Compare the reason strings. If `-PE` reports `echo-reply` and `-PA80` reports `reset`, both are valid evidence from different protocols. A report can state that the host responded to two independent probe types, which is stronger than a single response.

## Exercise 4: when discovery fails

Sometimes a known live host does not answer discovery probes because a firewall drops them. Nmap provides `-Pn` to skip discovery entirely.

```bash
nmap -Pn -p 22,80 192.168.56.20 -oA nmap/no-discovery
```

`-Pn` disables host discovery and marks the target as up without proof. `-p 22,80` limits the port scan to two known services. `-oA nmap/no-discovery` saves the result. Nmap still probes the ports, so an open port becomes the real evidence of liveness.

> [!important]+ What -Pn does and does not mean
>
> `-Pn` is an instruction to scan, not a discovery result. Do not write "host is up" in a report based only on `-Pn`. Write "target treated as up by operator instruction; port 22 responded with SYN-ACK". On a lab range of 256 addresses, `-Pn` on the whole range would multiply the work by 256, so use it on single known hosts.

## Timing and rate control in discovery

A default sweep is deliberately conservative. Two flags let you control it without changing probe semantics:

```bash
nmap -sn -T2 --max-retries 2 192.168.56.0/24
nmap -sn --min-rate 20 --max-retries 1 -PS22,80,443 192.168.56.0/24
```

`-T2` selects a polite timing template that increases delays and reduces packet rates. `--max-retries 2` caps retransmissions at two per probe, reducing traffic on a quiet network. `--min-rate 20` asks Nmap to send at least about 20 packets per second, which speeds up small lab sweeps but should not be used to overwhelm a target. `--max-retries 1` limits retries to one. `-PS22,80,443` sends TCP SYN discovery probes to three ports instead of the default one.

Keep `-T3` unless you have a reason to change it. Faster templates are compared in [[Scan-Comparison]], with the theory in `Reconnaissance-Tools/Nmap/Timing-Templates.md`.

## Reading ambiguous cases

| Output pattern | What it usually means in the lab | Next action |
|---|---|---|
| Host is up, reason `arp-reply` | Live on the local segment | Confirm with `ss` on the target |
| No host line for `192.168.56.20` | Probe was filtered or target stopped | Try `-PS22`, then `-Pn` |
| Host is up but no MAC address | Routed response rather than ARP | Record address type; confirm with `ip neigh` |
| Repeated `sendto` warnings | Interface or route problem | Check `ip route` and the virtual adapter |
| Many unknown hostnames | Reverse DNS noise | Add `-n` and repeat |

## Python XML parsing: host state and reason

The XML from `-oA nmap/discovery-default` contains one `host` element per address. This script prints a table of addresses, states, and reasons, and counts how many hosts were up.

```python
#!/usr/bin/env python3
import xml.etree.ElementTree as ET

tree = ET.parse("nmap/discovery-default.xml")
root = tree.getroot()

rows = []
for host in root.findall("host"):
    status = host.find("status")
    address = host.find("address")
    if status is None or address is None:
        continue
    rows.append((
        address.get("addr"),
        address.get("addrtype"),
        status.get("state"),
        status.get("reason", "none"),
    ))

for ip, kind, state, reason in rows:
    print(f"{ip:16} {kind:6} {state:5} {reason}")

up = sum(1 for row in rows if row[2] == "up")
print(f"Total hosts up: {up} of {len(rows)} entries")
```

`ET.parse` reads the file produced by `-oX` or `-oA`. `root.findall("host")` returns every host element, including those marked down when Nmap reports them. `status` holds `state` and `reason` attributes; `address` holds `addr` and `addrtype`. The guard clause skips malformed entries rather than crashing. The final count uses a generator expression over the collected rows.

Expected behaviour in this lab is three `up` entries: the gateway, the scanner, and the target. If the count differs, compare with `ip neigh show` on the scanner before assuming a scan error.

## Security analysis and limitations

Discovery is the noisiest phase relative to the information it returns. A sweep touches every address in the range, so intrusion detection systems commonly alert on it. In the lab this is useful: you can watch the same sweep from the target with `tcpdump` and see which probe arrived first.

Defensive takeaways:

- ARP discovery cannot cross a router, so a remote host must be discovered with routed probes. This is a property of the protocol, not a Nmap limitation.
- ICMP-based discovery fails when ICMP is filtered; TCP ACK discovery often succeeds because RST replies are commonly allowed.
- A UDP probe may be dropped silently, producing `udp-response` only when a service answers or an ICMP error returns.
- Reverse DNS (`-R`) can leak target names to a DNS server you do not control; use `-n` in the lab unless name resolution is the exercise.

Operational limits to record in a report:

- Discovery results are a snapshot. A host powered off after the sweep will still appear as up in the saved file.
- The reason string reflects the last decisive reply, not every probe sent.
- `-sn` proves liveness only; it says nothing about which services are reachable.

## Common errors

| Symptom | Cause | Fix |
|---|---|---|
| `WARNING: No targets were specified` | Missing target argument | Add `192.168.56.0/24` |
| `nmap: invalid option --sn` or similar | Very old Nmap version | Check `nmap -V` and consult `man nmap` |
| All 256 addresses marked up | `-Pn` used on the whole range | Remove `-Pn` for sweeps |
| Slow sweep with DNS delays | Reverse lookup enabled | Add `-n` |
| Empty XML host list | Wrong output base name | Verify `ls nmap/` and the `-oA` path |

## Option-by-option reference

The table below lists every flag used in this note with its precise role. Keep it beside the commands while you work, and copy the relevant line into your report when you need to explain a choice.

| Option | Role | Effect on the lab scan |
|---|---|---|
| `-sn` | Ping scan, no port scan | Stops after host discovery; no port table is produced |
| `-PR` | ARP ping | Sends ARP requests; only meaningful on the local Ethernet segment |
| `-PE` | ICMP echo ping | Sends an echo request and expects an echo reply |
| `-PP` | ICMP timestamp ping | Sends a timestamp request; useful when echo is filtered |
| `-PM` | ICMP address mask ping | Sends an address mask request as an additional ICMP probe |
| `-PS[ports]` | TCP SYN ping | Sends SYN to listed ports; SYN-ACK or RST proves liveness |
| `-PA[ports]` | TCP ACK ping | Sends ACK to listed ports; RST usually proves liveness |
| `-PU[ports]` | UDP ping | Sends UDP datagrams; an ICMP error can prove liveness |
| `-Pn` | Skip discovery | Treats targets as up without evidence; use only on known hosts |
| `-n` | Never resolve DNS | Removes reverse lookups and their delays |
| `-R` | Resolve all hosts | Adds reverse DNS names; avoid in a small lab exercise |
| `--reason` | Explain states | Adds the packet that justified each up or down verdict |
| `-v` | Verbose output | Reveals which probes Nmap selected |
| `-T2`, `-T3` | Timing templates | Polite or default delays and retry behaviour |
| `--max-retries 2` | Retry cap | Limits how many times a probe is repeated |
| `--min-rate 20` | Minimum packet rate | Speeds up small sweeps without changing probe meaning |
| `-oA` | All formats | Writes normal, XML, and grepable files from one scan |

Two of these options are frequently misunderstood. First, `-Pn` does not make a host respond; it only tells Nmap to continue to later phases. If you use `-Pn` on `192.168.56.0/24`, every one of the 256 addresses becomes a scan target, which wastes time and obscures the real discovery result. Second, `-sn` does not mean silent. It still sends probes and is visible in captures, it simply stops before port scanning.

The reason strings deserve special attention in reporting. `arp-reply` comes from layer 2 and cannot cross a router. `echo-reply` comes from ICMP and can be filtered independently of TCP services. `reset` from a TCP ACK probe shows that a TCP stack answered, but says nothing about which application is listening. Keeping these strings next to each host in your notes makes the final report specific.

## Verification checklist

Use this short checklist before recording a discovery result as final:

1. Confirm the scanner address with `ip -4 addr show` and the route with `ip route`.
2. Confirm the target is powered on and has the expected address with `ip -4 addr show` on the target.
3. Confirm at least one listener with `sudo ss -lntup` on the target.
4. Re-run the sweep with `--reason` and record each host's reason string.
5. Check whether the gateway `192.168.56.1` and the scanner itself appear, and label them as infrastructure.
6. Save all three output formats with `-oA` and verify the files exist with `ls -l nmap/`.
7. Parse the XML with the script above and confirm the host count matches the text output.

If step 5 and step 7 disagree, the cause is usually a different output file name rather than a scanning problem. Check the file names before changing the command.

## Advanced: repeatable discovery logging

Once the single commands are understood, wrap them in a small script so that each exercise produces a dated artefact. This is a lab-only helper, not a general scanner framework.

```bash
#!/usr/bin/env bash
set -euo pipefail
mkdir -p nmap
date +%Y-%m-%dT%H:%M:%S >> nmap/discovery-log.txt
echo "nmap -sn -T2 192.168.56.0/24" >> nmap/discovery-log.txt
nmap -sn -T2 192.168.56.0/24 -oA "nmap/discovery-$(date +%Y%m%d-%H%M%S)"
grep -h "Host: " nmap/discovery-*.gnmap | tail -n 20
```

`set -euo pipefail` makes the script stop on errors, treat unset variables as errors, and detect failures in piped commands. `date +%Y-%m-%dT%H:%M:%S >> nmap/discovery-log.txt` appends a timestamp so each run can be identified. The following `echo` records the exact command. `nmap -sn -T2 ... -oA "nmap/discovery-$(date +%Y%m%d-%H%M%S)"` writes a uniquely named set of files, preventing one run from overwriting another. `grep -h "Host: "` extracts up-host lines from all saved grepable files, and `tail -n 20` shows the most recent ones.

Save the script as `nmap/discover.sh`, make it executable with `chmod +x nmap/discover.sh`, and run it from the scanner. Do not extend the target range beyond the lab. The value of this exercise is that the log and XML together are enough to reconstruct what happened, which is the standard a report should meet.

## Cleanup

Save the XML files you want to keep, stop any temporary listeners, and restore the VM snapshots. Do not leave a background sweep running after the exercise. Record the commands and reason strings in your lab log so that later notes can compare discovery methods.

## Knowledge check

1. Why does `-PR` work on `192.168.56.0/24` but not across a router?
2. What evidence does `-PA80` use to prove a host is alive?
3. Why must a report avoid claiming "host is up" when only `-Pn` was used?
4. Which XML attribute tells you the packet that justified an up state?
5. What does `-n` change in both output and network traffic?

## References

- [Nmap Reference Guide: Host Discovery](https://nmap.org/book/man-host-discovery.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Host Discovery Documentation](https://nmap.org/book/host-discovery.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide: Timing and Performance](https://nmap.org/book/man-performance.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output Documentation](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Python `xml.etree.ElementTree` Documentation](https://docs.python.org/3/library/xml.etree.elementtree.html) — Python Software Foundation, 3.11+. Accessed 2026-11-25.
- [Linux `ip` Command Manual](https://man7.org/linux/man-pages/man8/ip.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Project, current. Accessed 2026-11-25.
