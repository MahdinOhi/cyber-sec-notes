---
title: Port Scanning with Nmap
aliases:
  - Port Scanning Nmap
  - Nmap Port Scan Fundamentals
tags:
  - nmap
  - port-scanning
  - tcp
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Port Scanning with Nmap

> [!info]+ Key idea
>
> Port scanning classifies numbered endpoints on a host as open, closed, filtered, or one of several ambiguous states. Nmap does this by sending a chosen probe to each port and interpreting the response according to protocol rules.

> [!warning]+ Authorized use only
>
> All examples scan `192.168.56.10` inside the private lab range. Port scanning is active, creates logs, and can disrupt fragile services. Never scan systems outside a written scope.

## Introduction

A port is a numbered endpoint that an operating system uses to deliver network data to a service. Port scanning sends a probe to each port of interest and observes the reply. The goal is not to exploit anything; it is to build an accurate map of what is reachable.

Nmap's strength is that it offers many probe types. Each type exploits a different part of TCP or UDP behaviour, and each produces a different pattern of evidence. Understanding the common framework behind them makes the individual techniques much easier to learn.

This note introduces that framework: the six port states, the role of the flags byte, how responses are classified, how port selection works, and how timing and firewalls shape the result. The scan-specific notes then apply the framework to each technique.

## The Six Port States

Nmap reports six states. They are inferences, not direct readings of a service list.

| State | Meaning | Typical cause |
| --- | --- | --- |
| open | A service accepted contact or responded positively | SYN-ACK, completed handshake, or protocol reply |
| closed | The port is reachable but no service is listening | RST response |
| filtered | Packet filtering blocked classification | Silence or ICMP unreachable |
| unfiltered | The port is reachable but openness is unknown | RST to an ACK probe |
| open|filtered | Open and filtered cannot be distinguished | No response to a FIN, NULL, Xmas, or UDP probe |
| closed|filtered | Closed and filtered cannot be distinguished | Certain advanced idle scans |

A closed port is not a failure of the scan. It is a response that tells you the host is reachable and the port is unused. A filtered port is different: it means the tester cannot see past a filtering device.

## The Flags Byte

TCP headers contain six control flags in modern use. Each occupies one bit in the flags byte. The exact value is what distinguishes scan types.

| Flag | Bit value | Role in a normal connection |
| --- | --- | --- |
| FIN | `0x01` | Sender has no more data |
| SYN | `0x02` | Synchronise sequence numbers to start a connection |
| RST | `0x04` | Reset an invalid or unwanted connection |
| PSH | `0x08` | Push buffered data to the application |
| ACK | `0x10` | Acknowledgment field is significant |
| URG | `0x20` | Urgent pointer is significant |

A SYN scan sends `0x02`. A connect scan performs a full handshake using SYN, then SYN-ACK, then ACK. An ACK scan sends `0x10`. A FIN scan sends `0x01`. A NULL scan sends `0x00`. An Xmas scan sends FIN, URG, and PSH, which is `0x29`. A window scan sends ACK like the ACK scan but reads a different field from the reply.

## Classification Logic

The classification process has three steps. First, Nmap sends a probe. Second, it waits for a response and retries if none arrives. Third, it maps the response to a state according to the rules of the chosen scan type.

```mermaid
flowchart TD
    A["Choose probe and port"] --> B["Send packet through packet engine"]
    B --> C{"Response received?"}
    C -- "no" --> D["Retry according to timing settings"]
    D --> C
    C -- "ICMP unreachable" --> E["Classify as filtered"]
    C -- "RST" --> F["Depends on scan type"]
    C -- "SYN-ACK" --> G["Classify as open"]
    C -- "protocol reply" --> G
    F --> H["Open, closed, or unfiltered by probe rules"]
```

The diagram shows why the same response can produce different states. A RST to a SYN probe means closed. A RST to an ACK probe means unfiltered. A RST to a FIN probe means closed on a compliant stack. The probe defines the interpretation.

## Expected Responses for Core Probes

The table below summarises the packet-level expectations. Later notes repeat this detail for each technique.

| Probe | Flags sent | Open port | Closed port | Filtered port |
| --- | --- | --- | --- | --- |
| SYN | `0x02` | SYN-ACK `0x12` | RST `0x04` | Silence or ICMP unreachable |
| Connect | SYN then ACK | Handshake completes | RST `0x04` | Silence or ICMP unreachable |
| ACK | `0x10` | RST `0x04` | RST `0x04` | Silence or ICMP unreachable |
| FIN | `0x01` | Silence on compliant stacks | RST `0x04` | Silence or ICMP unreachable |
| NULL | `0x00` | Silence on compliant stacks | RST `0x04` | Silence or ICMP unreachable |
| Xmas | `0x29` | Silence on compliant stacks | RST `0x04` | Silence or ICMP unreachable |
| Window | `0x10` | RST with nonzero window on some stacks | RST with zero window on some stacks | Silence or ICMP unreachable |

For FIN, NULL, and Xmas scans, silence is reported as open|filtered because the tester cannot distinguish an open port from a filtered one. This ambiguity is a property of the probe, not a mistake.

## Port Selection

By default Nmap scans the 1000 most common ports for each protocol, using frequency data from `nmap-services`. Several options change the set.

- `-F` scans the 100 most common ports.
- `--top-ports <n>` scans the n most common ports.
- `-p <list>` specifies explicit ports, ranges, or a comma-separated list.
- `-p-` scans all ports from 1 to 65535.
- `-p T:80,U:53` mixes TCP and UDP ports.

```bash
# Scan only common lab ports with the fast option
nmap -F -T3 192.168.56.10

# Scan an explicit list
nmap -sS -T3 -p 21,22,80,443,3306 192.168.56.10

# Scan all TCP ports on a single lab host
nmap -sS -T3 -p- 192.168.56.10 -oX ~/recon-lab/outputs/all-tcp.xml
```

Explicit port lists are good practice while learning because they make the scan's boundary visible in the command. A full 65535-port scan is appropriate only on a lab host and takes much longer.

## Privileges

Raw scans such as SYN, FIN, NULL, Xmas, ACK, and Window require raw-packet privileges. On Linux this means running as root or holding `CAP_NET_RAW`. The connect scan works without special privilege because it uses the operating system's socket interface.

```bash
# Raw SYN scan, requires elevation
sudo nmap -sS -p 80 192.168.56.10

# Connect scan, available to an ordinary user
nmap -sT -p 80 192.168.56.10
```

If a raw scan is attempted without privilege, Nmap reports an error rather than silently switching technique. That behaviour prevents a tester from believing they performed a scan they did not.

## Timing Considerations

Timing controls speed, reliability, and noise. Nmap adjusts its timeouts based on observed round-trip times and retries unanswered probes. The `-T3` template is the default and is suitable for the lab. Slower templates are used when a target or link is fragile; faster templates are used only when speed is more important than stealth.

Important controls include `--min-rate` and `--max-rate` for packets per second, `--max-retries` for unanswered probes, `--scan-delay` for a fixed pause between probes, and RTT timeout options. These are described in [[Timing-Templates]].

A scan that reports every port as filtered often indicates that replies are arriving after the timeout, not that a firewall blocks everything. Increasing timeouts or using a slower template is the first diagnostic step.

## Firewall Interaction

Firewalls change the meaning of silence and RST responses. A stateless filter may drop a probe, producing silence. A stateful firewall may reply with RST to SYN packets for ports it blocks, making every port appear closed. Some firewalls answer all TCP traffic with RST, which defeats most fingerprinting techniques.

ACK scans are designed to map filtering rather than service state. A port that returns RST to an ACK is considered unfiltered, meaning the probe reached a TCP stack. A port that produces no response is considered filtered. Comparing SYN and ACK results often reveals whether a firewall is dropping new connections or all traffic.

> [!important]+ Silence is not a single answer
>
> No response can mean a filtered port, a dropped packet, an overloaded target, or a timeout set too low. Always consider timing before concluding that filtering is present.

## Practical: Comparing Two Probe Types

```bash
# SYN scan of a small lab port set
sudo nmap -sS -T3 -p 22,80,443 192.168.56.10 \
  -oX ~/recon-lab/outputs/syn-ports.xml

# ACK scan of the same ports for comparison
sudo nmap -sA -T3 -p 22,80,443 192.168.56.10 \
  -oX ~/recon-lab/outputs/ack-ports.xml
```

The two scans answer different questions. The SYN scan attempts to classify openness. The ACK scan checks whether packets reach the target stack at all. Agreement and disagreement are both informative.

## Python: Extracting Port States From XML

The script below reads the SYN scan output and builds a simple state summary.

```python
import xml.etree.ElementTree as ET
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "syn-ports.xml"
root = ET.parse(path).getroot()

counts = {}
for host in root.findall("host"):
    address = host.findtext("address[@addrtype='ipv4']", "unknown")
    print(f"Host {address}")
    for port in host.findall(".//port"):
        state_el = port.find("state")
        if state_el is None:
            continue
        state = state_el.get("state", "unknown")
        reason = state_el.get("reason", "not recorded")
        counts[state] = counts.get(state, 0) + 1
        print(f"  {port.get('protocol')}/{port.get('portid')} {state} ({reason})")

print("Summary:", ", ".join(f"{k}={v}" for k, v in sorted(counts.items())))
```

`ET.parse` loads the XML file produced by `-oX`. Each port element contains a state child with a `state` attribute and a `reason` attribute. Printing the reason alongside the state preserves the evidence. The summary counts states across all hosts in the file.

Expected output is a list of the probed ports with their states and reasons, followed by counts. In a lab this should match the deliberately configured services and closed ports.

## Choosing a Scan Technique

The right technique depends on the question and on the environment. A SYN scan is the default choice for a general inventory when raw privileges are available, because it is fast and does not complete a handshake. A connect scan is used when privileges are unavailable or when a full connection is needed to reach a service through a proxy. An ACK scan answers a filtering question rather than an openness question. FIN, NULL, and Xmas scans are useful for studying stack behaviour but are unreliable against systems that send RST to all unusual probes. A UDP scan is required when the service of interest uses UDP.

The choice also changes what a defender sees. A connect scan produces completed connections in application logs. A SYN scan produces half-open connections in firewall logs but usually no application log entry. Unusual flag scans are conspicuous because normal software never sends them. Understanding this trade-off is part of working professionally within an authorized engagement.

## Advanced Classification Cases

Some scan results need extra care. A port reported as open|filtered has produced no response. For a UDP probe this can mean a silent service or a dropped packet. For a FIN-style probe it can mean a compliant open port or a filter. The only way to reduce the ambiguity is a second probe of a different type.

A port reported as unfiltered has returned RST to an ACK probe. This says that the packet reached a TCP stack; it does not say whether a service is listening. To answer that question, a SYN scan or a connect scan is needed.

Extraports are another detail worth understanding. When dozens or hundreds of ports share the same state, Nmap groups them in an extraports element rather than listing each one. A parser that looks only at port elements will miss them. The XML parsing examples in later notes read both individual ports and extraports where relevant.

> [!tip]+ Read the reason, not just the state
>
> The reason attribute records the packet that caused the classification, such as `syn-ack`, `reset`, or `icmp-port-unreachable`. Two ports with the same state can have different evidence, and that difference often explains a surprising result.

## Detection and Remediation

Port scanning is visible in firewall logs, host connection logs, and intrusion detection alerts. Sequential probing across many ports is a strong signal. Unusual flags are stronger still because normal applications rarely send FIN-only or NULL packets.

Mitigation includes filtering unused ports, rate-limiting connection attempts, logging dropped packets, and keeping services patched. A host that exposes only required services gives an attacker less to work with and a defender less to monitor.

## Limitations

No scan type is universally reliable. Stack behaviour differs between operating systems. Firewalls can make open ports appear closed or filtered. Services can respond slowly or not at all. A scan is a snapshot at one moment and one network position.

## Common Errors

One error is treating a closed port as a vulnerability-free port. A closed port may open later. Another is using an explicit port list that omits the service under study. A third is interpreting open|filtered as open without further evidence.

## Recording Scan Metadata

A good evidence record stores the exact command, the Nmap version, the timing template, the probe type, and the port set. The XML output already contains much of this in its `nmaprun` attributes and `scaninfo` element. Keeping the command text alongside the file makes a report reproducible without relying on memory.

Port scanning is the central stage of Nmap because every later stage depends on its output. Service detection probes only ports reported open or open|filtered, OS detection needs at least one open and one closed port, and scripts attach themselves to specific ports. An error at this stage propagates through the entire run, which is why understanding the classification rules matters more than memorising command flags.

These notes treat each state as a conclusion backed by a reason. That habit is what makes a scan result defensible in a report.

## Knowledge Check

- Name the six Nmap port states.
- Which flag value does a NULL scan send?
- Why can a RST mean closed in one scan and unfiltered in another?
- What is the difference between `-F` and `-p-`?

## References

- [Nmap Port Scanning Techniques](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-25.
- [Nmap Host Discovery](https://nmap.org/book/man-host-discovery.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Timing and Performance](https://nmap.org/book/man-performance.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Active Scanning T1595](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
