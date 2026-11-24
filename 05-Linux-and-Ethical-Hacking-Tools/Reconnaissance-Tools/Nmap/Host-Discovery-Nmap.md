---
title: Host Discovery with Nmap
aliases:
  - Host Discovery Nmap
  - Nmap Ping Scanning
tags:
  - nmap
  - host-discovery
  - icmp
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Host Discovery with Nmap

> [!info]+ Key idea
>
> Host discovery decides which addresses are alive before any port scan runs. Nmap combines several probes, because a host that blocks one kind of traffic may answer another, and it records which probe produced each positive result.

> [!warning]+ Authorized use only
>
> All examples target the private lab range `192.168.56.0/24`. Discovery still sends packets and is logged by firewalls. Never probe addresses outside a written scope.

## Introduction

Before scanning ports, Nmap needs to know which addresses are worth examining. Scanning every address in a range with thousands of ports would waste time and generate enormous traffic. Host discovery filters the list down to hosts that answer at least one probe.

The process is more subtle than a single ping. Many systems block Internet Control Message Protocol, or ICMP, echo requests. Some firewalls drop traffic to common ports but allow others. A host that is genuinely online can therefore appear offline if only one probe is used. Nmap solves this by sending several different probes and treating any response as evidence that the host is up.

This note explains each discovery probe, the packets it sends, and the responses Nmap interprets as positive. It also explains how to skip discovery when it produces false negatives, and how discovery interacts with firewalls.

## Why Discovery Is Necessary

A port scan against an address where no host exists produces no useful result and consumes time. Discovery is an inexpensive first pass that answers a binary question: does anything respond at this address?

The answer is not always reliable. A firewall can drop every probe, making a live host look dead. A network device can answer on behalf of an address that has no host behind it. A host can answer slowly enough that default timeouts expire. Discovery therefore produces a list of candidates with reasons, not a perfect inventory.

> [!tip]+ Discovery is evidence, not truth
>
> A host reported as down means only that it did not answer the probes that were sent. It does not prove that no system exists at that address. Use `-Pn` when you already know a host is live.

## The Discovery Pipeline

Nmap expands the target list, applies exclusions, and then sends probes to each address. A response of any kind marks the host as up and adds a reason to the result.

```mermaid
flowchart TD
    A["Expanded target list"] --> B["Send ICMP echo request"]
    B --> C{"Any response?"}
    C -- "yes" --> D["Mark host up with reason"]
    C -- "no" --> E["Send TCP SYN probe"]
    E --> F{"Any response?"}
    F -- "yes" --> D
    F -- "no" --> G["Send TCP ACK probe"]
    G --> H{"Any response?"}
    H -- "yes" --> D
    H -- "no" --> I["Send ICMP timestamp probe"]
    I --> J{"Any response?"}
    J -- "yes" --> D
    J -- "no" --> K["Mark host down or unknown"]
```

The diagram shows the order concept rather than a strict serial sequence; Nmap sends many probes in parallel. The important point is that each probe type provides an independent chance to detect a live host. The reason recorded in the XML output tells you which probe succeeded.

## Discovery Probes and Their Packets

Each probe has a distinct packet structure. The table below describes what is sent and what counts as a response.

| Probe | Nmap option | Packet sent | Positive response | Common reason label |
| --- | --- | --- | --- | --- |
| ICMP echo | `-PE` | ICMP type 8 code 0 | ICMP echo reply type 0 code 0 | `echo-reply` |
| TCP SYN | `-PS<port>` | TCP flags SYN, value `0x02` | SYN-ACK `0x12` or RST `0x04` | `syn-ack` or `reset` |
| TCP ACK | `-PA<port>` | TCP flags ACK, value `0x10` | RST `0x04` | `reset` |
| ICMP timestamp | `-PP` | ICMP type 13 | ICMP type 14 reply | `timestamp-reply` |
| ICMP netmask | `-PM` | ICMP type 17 | ICMP type 18 reply | `mask-reply` |
| UDP | `-PU<port>` | UDP datagram, usually empty | Any UDP reply or ICMP error | `udp-response` |
| ARP | `-PR` | ARP request for the target address | ARP reply | `arp-reply` |
| IP protocol | `-PO<protocol>` | IP header with given protocol number | Any response | protocol-specific |

The default probe set depends on whether the target is on the local network. For a local network, Nmap commonly uses ICMP echo, TCP SYN to port 80, TCP ACK to port 443, and an ICMP timestamp request. Remote targets may use a reduced set. Check the installed reference guide for exact behaviour in your version; the principle of combining probes is stable.

## TCP SYN Discovery in Detail

A TCP SYN discovery probe sends a packet with only the SYN bit set. This is the first packet of a normal connection attempt. A listening service replies with SYN-ACK. A port with no listener replies with RST. Both responses prove that a TCP stack exists at the address, so Nmap treats either as evidence that the host is up.

```bash
# Discover hosts by sending SYN probes to lab ports 22 and 80
nmap -sn -PS22,80 -T3 192.168.56.0/24

# Discover hosts by sending an ACK probe to port 443
nmap -sn -PA443 -T3 192.168.56.0/24
```

The `-sn` option keeps the scan at the discovery stage. `-PS` and `-PA` specify the ports and the flag pattern. Using a port that is commonly allowed through firewalls, such as 443 for ACK discovery, often gets through filters that block ICMP.

> [!note] Why RST means the host is up
>
> A RST response comes from the target's TCP stack and says that no service is listening on that port. The stack itself is proof of a live system. The distinction between up and down is being made at the host level, not the service level.

## TCP ACK Discovery in Detail

An ACK probe has only the ACK bit set. According to TCP state rules, a host that receives an ACK for a connection that does not exist should reply with RST. That response proves the host is alive without completing a handshake.

Because ACK packets are part of established connections, some firewalls treat them differently from SYN packets. This makes ACK discovery useful when SYN probes are dropped. The technique is closely related to the ACK port scan described in [[ACK-Scan]], but here the goal is only to detect the host.

## ICMP Discovery in Detail

ICMP echo is the classic ping. Nmap sends an ICMP type 8 code 0 message and expects a type 0 code 0 reply. Many hosts and firewalls block it, so Nmap adds other probes.

ICMP timestamp and netmask requests use types 13 and 17. They were designed for clock synchronisation and network information, but they are now mostly legacy. Some systems still answer them, which makes them useful as fallback probes. Because they are unusual, they also stand out in logs.

```bash
# ICMP echo only
nmap -sn -PE -T3 192.168.56.10

# ICMP timestamp only
nmap -sn -PP -T3 192.168.56.10

# ARP discovery on the local lab network
nmap -sn -PR -T3 192.168.56.0/24
```

ARP discovery works only when the target is on the same local network, because ARP does not cross routers. It is very reliable on a host-only lab network and produces almost no false negatives.

## UDP Discovery

A UDP discovery probe sends a datagram, often empty, to a chosen port. A response may come as a UDP packet from a service or as an ICMP error from the target stack. Either proves that something is there. Silence is ambiguous, because a firewall may drop the datagram.

UDP discovery is slower than TCP discovery because the absence of a response must be timed out. It is useful when a host blocks TCP probes but runs UDP services.

## Skipping Discovery

The `-Pn` option disables discovery entirely and treats every target as up. This is appropriate when you know the host exists but it blocks all discovery probes. It is also appropriate when a firewall is known to drop ICMP and common TCP probes.

```bash
# Treat the lab host as up and scan ports directly
nmap -Pn -sS -T3 -p 22,80 192.168.56.10
```

The cost is that Nmap will scan every supplied address, including ones with no host. On a large range this wastes time and creates unnecessary traffic. Use `-Pn` for a known host rather than a whole network.

## Privileges and Timing

ICMP and raw TCP probes require root or `CAP_NET_RAW` on Linux. ARP discovery also needs raw access. An unprivileged Nmap run falls back to a connect-based discovery approach, which is slower and more visible.

Timing controls apply to discovery as they do to port scanning. A `-T3` scan is appropriate in the lab. Slower templates increase timeouts, which helps when a host responds slowly. Faster templates increase the risk of marking a live host as down because replies arrive after the timeout. The `--max-retries` and RTT timeout options are described in [[Timing-Templates]].

## Firewall Interaction

Firewalls affect each probe differently. A stateless firewall may drop ICMP but allow TCP. A stateful firewall may drop unsolicited ACK packets because they do not belong to a known connection, even though RFC behaviour would produce a RST. Some firewalls answer all TCP probes with RST, which makes every address look up, while others drop everything, which makes every address look down.

The practical response is to run more than one discovery method and compare. If ICMP reports no hosts but ARP reports two, the hosts are live and ICMP is being filtered. If SYN discovery finds a host that ACK discovery misses, the firewall is treating new and established connections differently. These differences are findings in their own right.

## Practical: A Layered Lab Discovery Run

```bash
# Layer one: default discovery across the lab range
nmap -sn -T3 192.168.56.0/24 -oX ~/recon-lab/outputs/discover-default.xml

# Layer two: ARP discovery on the same local network
nmap -sn -PR -T3 192.168.56.0/24 -oX ~/recon-lab/outputs/discover-arp.xml

# Layer three: SYN discovery to specific ports
nmap -sn -PS22,80,443 -T3 192.168.56.0/24 -oX ~/recon-lab/outputs/discover-syn.xml
```

Each run writes a separate XML file so that results can be compared. In a correct lab, ARP should find the same live hosts as the default probes. If a host appears only in one file, investigate the firewall or host configuration before continuing.

## Python: Reading Discovery Reasons

The XML output stores the status of each host and the reason for that status. The script below reads a discovery file and reports the reason associated with each address.

```python
import xml.etree.ElementTree as ET
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "discover-default.xml"
root = ET.parse(path).getroot()

for host in root.findall("host"):
    status = host.find("status")
    address = host.findtext("address[@addrtype='ipv4']", "unknown")
    if status is None:
        print(f"{address}: no status element")
        continue
    state = status.get("state", "unknown")
    reason = status.get("reason", "not recorded")
    print(f"{address}: {state} because {reason}")
```

`ET.parse` loads the XML file. `findall("host")` selects each host record, and `find("status")` returns its status element. The `state` and `reason` attributes carry Nmap's conclusion and the probe that produced it. Expected output is one line per discovered address stating that it is up and naming the response. This is real evidence that can be placed in a report.

## Detection and Remediation

Discovery traffic is visible. ICMP echo requests are logged byhosts and firewalls, TCP SYN probes appear in connection logs, and unusual ICMP types are flagged by intrusion detection systems. ARP requests are local and generally not logged, which makes ARP discovery quiet on a local segment.

Defenders can reduce discovery success by filtering ICMP, restricting which TCP ports are reachable from untrusted networks, and monitoring for repeated probes across many addresses. Rate limiting reduces the effectiveness of fast discovery. Local network segmentation limits what ARP-based discovery can see.

## Limitations

Discovery cannot find a host that answers none of the probes sent. It can produce false positives when a network device answers for an unused address. It cannot tell whether a host is authorised to be on the network. And it is a snapshot: a host that is offline during the scan may appear later.

## Common Errors

One error is treating a host reported as down as absent. Use another probe or `-Pn` before concluding. A second is scanning a broad range with `-Pn`, which wastes time and creates traffic for addresses with no host. A third is ignoring the reason field in the XML output, which is the evidence that explains the result.

## Verification and Common Errors

A discovery result should be checked when it is surprising. If a host you expect is missing, repeat with a different probe. If a host you do not expect appears, confirm its address before scanning it. The reason field in the XML output is the first place to look, because it names the response that caused the classification.

One common error is running a discovery scan against a range that includes addresses outside the scope. A typo in a CIDR prefix can double the size of a range. Check the expanded list with `--list-scan` style options available in your version, or simply review the command and the scope file before running it.

A second error is assuming that ARP discovery works through a router. It does not. If the target is on another network, ARP probes go only to the local segment. A third error is interpreting a RST response as a vulnerability. RST to a SYN discovery probe means only that a TCP stack is alive and the probed port has no listener.

## Summary

Host discovery is a filtering stage that uses several independent probes to decide which addresses are live. ICMP echo, TCP SYN, TCP ACK, ICMP timestamp, UDP, and ARP each cover a different filtering situation. The reason recorded in the output identifies which probe succeeded. When discovery fails, additional probes or `-Pn` are the correct response, not the assumption that the host is absent.

Discovery is cheap compared with a full port scan, so running two or three probe types across a small lab range is a reasonable habit. The small extra cost is repaid by confidence in the resulting host list.

## Knowledge Check

- Why does Nmap send several discovery probes instead of one?
- What does a RST response to a SYN discovery probe indicate?
- When is `-Pn` appropriate?
- Which discovery method works only on the local network?

## References

- [Nmap Host Discovery](https://nmap.org/book/man-host-discovery.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF, 1981. Accessed 2026-11-25.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-25.
- [Nmap XML Output](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Active Scanning T1595](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
