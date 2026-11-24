---
title: Host Discovery Scanning
aliases:
  - Host Discovery
  - Live Host Detection
tags:
  - scanning
  - host-discovery
  - nmap
  - icmp
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Host Discovery Scanning

> [!info]+ Key idea
>
> Host discovery answers the question "which addresses in this range are alive?" before any port is probed. It combines ARP on the local network with ICMP echo and selected TCP or UDP probes across networks, and getting it wrong either wastes time on dead addresses or silently skips live ones.

## Introduction and purpose

A range such as 192.168.56.0/24 contains 256 addresses, but usually only a handful correspond to running machines. Running a full port scan against all 256 is wasteful and noisy. Host discovery, also called a ping sweep, filters the range down to the addresses that respond, so later stages spend their effort where it matters.

The term "ping sweep" is slightly misleading. The classic `ping` tool sends an ICMP echo request, and early network scanners did exactly that for every address. Modern discovery uses a mixture of techniques because many hosts and firewalls block ICMP echo. A host can be fully alive and serve a web application while refusing to answer a ping. Discovery must therefore ask several questions and accept a reply to any of them as evidence of liveness.

Discovery matters in cybersecurity for two reasons. Offensively it defines the true target set from an authorized range, which is the first concrete output of the scanning phase. Defensively, unexpected sweeps across a network are a common early indicator of reconnaissance, and knowing which probes a scanner uses lets a defender configure telemetry to see them.

## How discovery differs from reconnaissance and from port scanning

Discovery sits at the boundary between reconnaissance and scanning. Like reconnaissance, it works across a whole range and collects coarse information. Unlike reconnaissance, it sends packets directly to each address in the authorized range, so the targets can observe it. Unlike port scanning, it does not enumerate individual services; it only decides whether an address is worth further attention.

This ordering is captured in the funnel described in [[Scanning-Fundamentals]]. Discovery reduces a range of addresses to a list of live hosts. [[Port-Discovery]] then reduces each live host to a list of open ports. Confusing the two leads to a common error: treating a host that answers ARP but has no open ports as a failed scan, when in fact discovery worked and the host simply exposes nothing.

## Technical internals: the discovery probes

Nmap sends several probe types by default when the scanner is on the same network as the target and has raw-socket privileges. The exact set depends on privilege level and on whether the target is local.

Address Resolution Protocol, abbreviated ARP, maps an IPv4 address to a physical Ethernet address. ARP works only within a broadcast domain, so it is used for targets on the local subnet. It is the most reliable discovery method available because the owner of an IP address must answer an ARP request for that address to be reachable at all. Nmap uses ARP when scanning a local network as root or with `CAP_NET_RAW`.

ICMP echo request is the probe associated with `ping`. A live host that permits ICMP replies with an echo reply. Many hosts and firewalls block this, so it is only one input to the decision. RFC 792 defines ICMP, including echo and the timestamp and address-mask messages that older scanners also used.

TCP discovery probes send a SYN to a port that is likely to be open, conventionally 80 (HTTP), and an ACK to a port likely to be filtered or open, conventionally 443. A SYN-ACK reply proves the host is alive because only the owner of the address could produce it. A RST reply to an ACK also proves liveness, because it means the host received the packet and rejected it. Nmap treats either as evidence that the address is up.

UDP discovery probes send a datagram to a common UDP port such as 53 (DNS) or 125 (a port used by some discovery tools). A reply, or an ICMP error that identifies the host, indicates liveness. UDP discovery is slower and less reliable than TCP discovery because silence is ambiguous.

```mermaid
flowchart TD
    A["Address in authorized range"] --> B{"Same subnet?"}
    B -->|"Yes"| C["ARP request"]
    B -->|"No"| D["ICMP echo request"]
    C --> E{"Reply?"}
    D --> F{"Reply?"}
    E -->|"Yes"| G["Mark host up"]
    E -->|"No"| H["Try TCP SYN to 80"]
    F -->|"Yes"| G
    F -->|"No"| H
    H --> I{"SYN-ACK or RST?"}
    I -->|"Yes"| G
    I -->|"No"| J["Try ACK to 443"]
    J --> K{"RST or other reply?"}
    K -->|"Yes"| G
    K -->|"No"| L["Try UDP probe"]
    L --> M{"Any reply or ICMP error?"}
    M -->|"Yes"| G
    M -->|"No"| N["Mark host down or unknown"]
```

The diagram shows the fallback ladder. Each failed probe leads to another; any positive reply short-circuits to "host up." The final state "down or unknown" is deliberately cautious: silence is not proof of absence, only absence of evidence under the probes used.

## Nmap discovery flags and their meaning

Nmap groups host discovery options under the `-P` family. Learning these flags lets you match discovery to the network you are testing.

- `-Pn` treats all specified hosts as up and skips discovery entirely. Use it when a target blocks every discovery probe but you still want to scan its ports. It makes later scans slower because ports on dead addresses are still probed.
- `-PS[portlist]` performs a TCP SYN discovery probe to the listed ports, defaulting to 80. A separate ACK probe list can be given with `-PA`.
- `-PU[portlist]` performs a UDP discovery probe to the listed ports.
- `-PY[portlist]` performs an SCTP discovery probe, which is rarely needed.
- `-PE` uses ICMP echo, `-PP` uses ICMP timestamp, and `-PM` uses ICMP address mask.
- `-PR` performs ARP discovery on the local network.
- `-sn` disables port scanning after discovery, producing a host list only. This is the flag to use for a pure ping sweep.
- `--disable-arp-ping` suppresses ARP, which is occasionally needed when a lab upstream device answers ARP on behalf of other addresses.

Privilege level changes behaviour. Without root or `CAP_NET_RAW`, Nmap cannot craft raw packets and falls back to a TCP connect probe, which completes a handshake and is therefore visible in application logs. With raw-socket access it can send SYN or ACK probes directly. The `-v` verbosity flag reports which probes were used, which helps when a result surprises you.

## Practical: discovering hosts in the lab

The following assumes a Kali or Ubuntu attacker VM on 192.168.56.0/24 with a target VM somewhere on that subnet. Nmap 7.9x is assumed. Output shown is illustrative and must not be treated as a recording of a specific machine.

Confirm your own address and subnet mask first, because ARP discovery only makes sense for addresses in the same broadcast domain:

```bash
ip -brief address show
```

Run a pure discovery sweep with no port scan:

```bash
sudo nmap -sn 192.168.56.0/24
```

Root is used so Nmap can send ARP requests. Illustrative output has this form:

```text
Starting Nmap 7.94 ( https://nmap.org ) at 2026-11-25 10:05 UTC
Nmap scan report for 192.168.56.1
Host is up (0.00030s latency).
MAC Address: 0A:00:27:00:00:01 (Unknown)
Nmap scan report for 192.168.56.10
Host is up (0.00045s latency).
MAC Address: 08:00:27:3A:1C:9B (Oracle VirtualBox virtual NIC)
Nmap done: 256 IP addresses (2 hosts up) scanned in 2.11 seconds
```

The MAC address line appears because ARP reveals it, and the vendor string is resolved from the OUI prefix. That detail is useful in a lab because virtual network interfaces have recognisable prefixes. It is not reliable evidence of a device type on a real network because MAC addresses can be changed.

Now test how a host that blocks ICMP behaves. Run a discovery that uses only ICMP echo and observe that a host can be missed:

```bash
sudo nmap -sn -PE 192.168.56.10
```

If the host blocks echo but is otherwise alive, Nmap reports it as down. Re-run with ARP discovery forced:

```bash
sudo nmap -sn -PR 192.168.56.10
```

ARP should now find it, because ARP operates below IP and cannot be filtered by an IP firewall rule on the host. This is a concrete demonstration of why multiple probes are needed.

For a remote lab subnet where ARP cannot cross the router, force TCP discovery:

```bash
sudo nmap -sn -PS80,443 10.0.0.0/24
```

The `-PS80,443` option sends SYN probes to both ports. A reply on either marks the host up. Use `-Pn` only when you already know the address exists and want to skip this stage.

A manual cross-check with `ping` is useful for understanding what Nmap adds:

```bash
ping -c 2 192.168.56.10
```

A failure here does not contradict an ARP-based Nmap result. Ping tests one probe; Nmap tests several.

## Security analysis: exposure, detection, and mitigation

Discovery reveals which addresses respond, which is itself information. Even before any port is examined, an attacker learns the layout of a network and may infer device roles from MAC vendor prefixes or reply timing. The attack surface created by discovery is mostly the set of interfaces that answer unsolicited probes.

Detection of a host sweep uses several data sources. An Intrusion Detection System, abbreviated IDS, can alert when one source address sends ARP or ICMP requests to many addresses in a short interval. Netflow or IPFIX records show a fan-out pattern from one source to many destinations. On the local network, ARP tables on switches can show a burst of requests for addresses that do not exist. Web servers do not help at this stage because discovery alone usually does not complete an HTTP connection unless a connect-based probe is used.

Mitigation limits the information a sweep returns. Host firewalls can drop ICMP echo and unnecessary ICMP types. Network devices can rate-limit ARP and ICMP. Segmenting a network reduces the number of addresses a single broadcast domain exposes, which directly reduces what ARP discovery can learn. These controls do not make a host invisible, because any host that serves an application must answer traffic to its address, but they raise the noise cost of discovery.

> [!warning]+ Authorized practice only
>
> Sweep only the private range assigned to your lab, such as 192.168.56.0/24, 10.0.0.0/24, or 172.16.0.0/16. Never sweep a public range or a network you do not own or have written permission to test. Record the scope in writing before running `-sn` over any range.

> [!important]+ Silence is not absence
>
> A host that does not answer any discovery probe may be down, may be firewalled, or may be on a different broadcast domain. Record the probe set you used. A later scan with `-Pn` can reveal ports on a host that discovery marked down.

## Advanced: accuracy, performance, and failure scenarios

Large networks make discovery a performance problem. ARP is fast and reliable on a local segment because it completes in microseconds, but it does not cross routers. ICMP and TCP probes across many subnets are limited by latency and by the number of concurrent probes Nmap allows. Timing templates from `-T0` to `-T5` trade speed against reliability; faster templates use shorter timeouts, which can mark slow hosts as down.

Accuracy problems are common. A host may answer ARP through a proxy or a redundant gateway even when the actual machine is down. A firewall may answer TCP SYN with SYN-ACK for every address as a deception technique. DHCP and IPv6 privacy addresses mean a host has multiple addresses, so a single IPv4 sweep may undercount devices. Modern networks require an IPv6 discovery pass, which uses ICMPv6 neighbour discovery and multicast; Nmap accepts IPv6 addresses directly but the workflow differs.

Failure scenarios worth practising in the lab include a target that blocks ICMP only, a target that blocks all TCP discovery probes but serves a web application, and a target behind a firewall that drops everything except one port. For each case, compare the results of `-sn`, `-sn -PE`, `-sn -PS80`, and `-sn -Pn` followed by a port scan. The comparison teaches which probe produced the host-up decision.

Automation integrates discovery into asset inventory. Nmap's `-oX` output can be parsed with Python to maintain a list of live hosts and diff it against a previous scan. Such automation should run from a dedicated authorized host, at a predictable time, and at a modest rate so that it does not trigger its own alerts. A change-detection alert on a new host appearing in the lab range is a useful defensive exercise.

## Common mistakes and misconceptions

Believing that `ping` and discovery are equivalent is the most common mistake. Ping tests ICMP echo only; discovery uses several probes. Believing that ARP works remotely is wrong; ARP is confined to a broadcast domain. Believing that `-Pn` means "the host is up" is wrong; it means "skip the check and assume up," so it can silently waste time scanning dead addresses.

Another misconception is that MAC addresses reliably identify devices. They are easily changed in software and anonymised by some operating systems. Treat the vendor string as a hint to verify, not as a fact.

## Summary

Host discovery reduces an authorized address range to a list of live hosts using ARP on the local subnet and ICMP, TCP, and UDP probes across networks. No single probe is sufficient because firewalls commonly block ICMP. Nmap's `-sn` performs discovery without port scanning, while `-PE`, `-PS`, `-PA`, `-PU`, and `-PR` select specific probes, and `-Pn` skips discovery entirely. Results are evidence under a specific probe set, not proof of absence. Discovery traffic is detectable, so it must stay inside authorized scope and be paired with defensive understanding. The live-host list produced here feeds directly into [[Port-Discovery]].

## Understanding the ARP request in discovery

ARP operates below IP and answers a simpler question than IP discovery: which physical address owns this IPv4 address on this local network? A node broadcasts an ARP request for a target IP, and the owner replies with its MAC address. Because a host must answer ARP to communicate on the local segment at all, ARP is the most reliable discovery method available there. It cannot be filtered by an IP firewall rule on the host, which is why a host that blocks every IP probe can still be found with ARP.

The trade-off is scope. Routers do not forward ARP broadcasts, so ARP only works for addresses in the same broadcast domain. The subnet mask in `ip -brief address show` tells you which addresses are local. A target across a router requires ICMP, TCP, or UDP discovery probes instead.

ARP also reveals the MAC address and, from its vendor prefix, a guess about the hardware. That guess is weak evidence because MAC addresses can be changed in software and many virtual machines use the same vendor prefixes. Use it as a hint to verify, not as a conclusion.

## TTL and the network distance problem

When discovery relies on ICMP or TCP replies across routers, the time-to-live value in the reply has been decremented by each hop. A Linux host that starts with a TTL of 64 may answer with a TTL of 57 after seven routers. Nmap estimates the initial value and reports a network distance. A large distance reduces confidence because a firewall in the path may have rewritten the value or answered on behalf of the target.

A practical lab experiment is to scan the same target from two virtual networks with different numbers of hops and compare the reported TTL and distance. The host does not change; the path does. This demonstrates why discovery results depend on vantage point and should be recorded with the source address.

## Discovery false positives and negatives

A firewall can answer SYN probes with SYN-ACK for addresses that do not host anything, producing false positives. A load balancer can answer ARP for many addresses, making an entire range appear live. A host can be down during the sweep and up later, producing a false negative. DHCP and privacy addresses mean a single machine may have several IPv4 and IPv6 addresses, so a sweep of one family undercounts devices.

The response to uncertainty is a second probe type, not a larger range. Re-run with a different discovery method and compare. A host found by ARP but not ICMP is a normal case and teaches more than a clean single-method result. Record the probe set with every host-up decision so a later reader can judge it.

## Extended detection and remediation

Sweeps are visible. An IDS can alert when one source sends ARP or ICMP requests to many addresses in a short interval. A switch can show a burst of ARP requests for unused addresses. Netflow or IPFIX records show a fan-out pattern from one source to many destinations. A defender who maintains an allowlist of authorized scanners can filter routine scans and focus on the rest.

Mitigation limits what a sweep returns. Drop unnecessary ICMP types, rate-limit ARP and ICMP, and segment networks so a broadcast domain contains fewer hosts. These controls do not make a serving host invisible, because it must answer traffic to its address, but they raise the effort and noise of discovery. Logging is as important as blocking: a sweep that is blocked but not recorded leaves no evidence.

## Advanced: IPv6 discovery

IPv6 changes discovery because broadcast ARP is replaced by neighbour discovery using ICMPv6 and multicast addresses. A host may have a stable global address, a temporary privacy address that changes, and a link-local address on every interface. A sweep of only IPv4 addresses therefore misses part of a modern network.

Nmap accepts IPv6 addresses directly, but the discovery workflow differs and a local-link scan uses different probes. In a lab, enable IPv6 on the target and compare an IPv4 sweep with an IPv6 scan. Record which addresses belong to the same machine by examining interface identifiers. Treat this as an introduction; authoritative IPv6 behaviour belongs in `01-Networking-Fundamentals/Protocols/`.

## Integration with later stages and automation

The output of discovery is a target list, not a result. Feed only addresses inside the authorized range into port discovery, and keep the probe set with the list. A Python script can parse Nmap's `-sn` XML output with `xml.etree.ElementTree`, collect host addresses, validate each with `ipaddress.ip_address` against the scope network, and write a target file. This prevents an accidental scan of an address discovered outside scope.

Detection engineering uses the lab network as a sensor. Run a sweep from a second lab VM, capture the traffic with tcpdump, and confirm that the expected ARP and ICMP requests appear. Write an alert on request fan-out and test it against ordinary network traffic to measure false positives. Compare how a single-method sweep and a mixed-method sweep appear in the logs.

## Common mistakes extended

Treating ping and discovery as equivalent is wrong. Assuming ARP crosses routers is wrong. Treating `-Pn` as a liveness assertion is wrong. Believing MAC vendor strings identify devices reliably is risky. Ignoring IPv6 undercounts hosts. Assuming silence proves absence is wrong; it proves only that the chosen probes received no reply.

## References

- [Nmap Reference Guide — Host Discovery](https://nmap.org/book/man-host-discovery.html) — Nmap Project, current. Accessed 2026-11-25.
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF, 1981. Accessed 2026-11-25.
- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — IETF, 1982. Accessed 2026-11-25.
- [MITRE ATT&CK T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) — MITRE, current. Accessed 2026-11-25.
- [Nmap Network Scanning — Host Discovery chapter](https://nmap.org/book/host-discovery.html) — Gordon Lyon, Nmap Project. Accessed 2026-11-25.
- [Linux capabilities man page](https://man7.org/linux/man-pages/man7/capabilities.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
