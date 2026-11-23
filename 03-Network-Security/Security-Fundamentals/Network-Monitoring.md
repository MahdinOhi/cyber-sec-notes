---
title: Network Monitoring
aliases:
  - Network Visibility
  - Telemetry and Observation Points
tags:
  - network-security
  - fundamentals
  - monitoring
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Monitoring

> [!info]+ Key idea
>
> Network monitoring is the deliberate collection of evidence about traffic and devices. Its goals are detection, baselining, incident response, performance, and compliance. A control that is not observed cannot be trusted, and an alert nobody reads is not a control.

## What monitoring is for

Monitoring serves five distinct goals:

1. Detection: notice attacks, misconfigurations, and policy violations.
2. Baselining: learn what normal looks like so anomalies are visible.
3. Incident response: reconstruct what happened with packet, flow, and log evidence.
4. Performance and availability: find congestion, loss, and failing devices.
5. Compliance and assurance: prove that controls operated as intended.

These goals share infrastructure but not necessarily the same configuration. A sensor tuned for rare attack patterns may miss a gradual capacity problem; a flow record useful for billing may lack the payload detail needed for an investigation. [[Network-Security-Objectives]] explains how objectives map to measurements.

## Visibility points

| Visibility point | What it sees | Advantages | Limitations |
|---|---|---|---|
| Network tap | Every frame on a link, full duplex | Complete, passive, no blind spots | Requires physical access and a port; cost per link |
| SPAN / mirror port | Copy of selected switch traffic | Cheap, built into switches | Can drop frames under load; only on that switch |
| Inline sensor | Traffic as it passes through | Can block, not just observe | Adds a failure point; must fail open or closed by design |
| Router or firewall logs | Decisions made by the device | Directly shows policy actions | Only shows what that device saw |
| Flow export (NetFlow, IPFIX, sFlow) | Metadata about flows | Scales to high speeds | No payload; sampling may miss short flows |
| Host agent | Connections and processes on a host | Sees encrypted traffic before encryption | Only one host; depends on agent health |
| DNS and DHCP logs | Name resolution and address assignment | Rich internal signals | Requires centralising server logs |

Placement is an architectural decision. [[Network-Security-Architecture]] marks sensors at the edge and core; [[East-West-Traffic]] explains why internal visibility matters as much as edge visibility. A monitoring plan should state which asset or boundary each sensor covers and what it cannot see.

## The monitoring pipeline

```mermaid
flowchart LR
    Sources["Sources<br/>taps, SPAN, flows, logs, agents"]
    Collect["Collection<br/>sensor or collector"]
    Normalise["Normalise and time-sync<br/>NTP, parsing, enrichment"]
    Store["Storage<br/>PCAP archive, flow DB, log index"]
    Analyse["Analysis<br/>signatures, baselines, correlation"]
    Alert["Alerting<br/>triage and prioritisation"]
    Respond["Response<br/>investigation and corrective action"]

    Sources --> Collect --> Normalise --> Store --> Analyse --> Alert --> Respond
    Respond -.->|"feedback: tune rules and scope"| Analyse
    Respond -.->|"new capture scope"| Sources
```

The feedback loops matter. Analysis produces alerts; response determines whether they were useful; useful feedback tunes the rules and sometimes changes what is collected. Without this loop, a monitoring system accumulates noise until analysts ignore it. [[Network-Security-Lifecycle]] places the review on a schedule.

## Telemetry sources

Packet capture is the richest source. A full PCAP (packet capture file) allows reconstruction of sessions and inspection of headers. It is also expensive to store and raises privacy concerns, so capture is usually targeted: a small set of high-value links, plus short captures during incidents. See Module 3's [[Packet-Capture]] and the local note [[Network-Security-Assessment]].

Flow records describe conversations: source, destination, ports, protocol, bytes, packets, start and end time. NetFlow (Cisco), IPFIX (the IETF standard), and sFlow (sampled) are the main families. They scale well and are ideal for baselines and traffic analysis; Module 3's [[NetFlow]], [[IPFIX]], and [[sFlow]] cover them in depth.

Logs from firewalls, routers, switches, DHCP, DNS, RADIUS, and IDS provide decisions and state changes. They are compact and easy to centralise, but only record what the device chose to log. Configuration audit logs are detective controls for drift, not traffic.

## Capturing in the lab

With tcpdump on a Linux lab host, a short capture on the lab interface might be:

```bash
sudo tcpdump -i eth0 -nn -s 0 -w lab-capture.pcap 'net 192.168.56.0/24'
```

Purpose: capture packets on `eth0`, without name resolution (`-nn`), with full packet length (`-s 0`), writing to a file, filtered to the lab subnet. Privileges: root or CAP_NET_PACKET. Expected result: a PCAP file that can be opened in Wireshark. A common error is choosing the wrong interface and capturing nothing. The filter limits collection to the private lab range.

> [!warning+] Capture only traffic you are authorised to observe
>
> Do not capture third-party traffic, do not sniff shared or public networks, and do not collect credentials. Use an internal virtual network, a lab with hosts you own, or prepared captures. Stop the capture with Ctrl+C and remove the file during cleanup. Capturing on a network you do not own can be illegal.

On Cisco IOS 15.x, check an existing SPAN session without changing it:

```cisco
show monitor session 1
```

This shows source interfaces or VLANs, destination port, and direction. Output is illustrative and varies by release. A finding is a session whose source does not include the boundary you intended to observe, or a destination that is oversubscribed and dropping frames.

On Windows, connection state can be inspected with:

```powershell
Get-NetTCPConnection -State Established |
    Sort-Object RemoteAddress
```

This lists established TCP connections, useful when correlating a host-side view with network telemetry. No state is changed; normal user privileges suffice.

## Wireshark display filters

Wireshark filters help turn a capture into evidence. These are display filters (applied after capture), not capture filters:

```text
ip.addr == 192.168.56.20
tcp.port == 445
dns
arp
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

Purpose: isolate traffic for one lab host, a file-sharing port, DNS, ARP, or TCP SYN packets without acknowledgment (a scanning indicator). Prerequisites: Wireshark with a prepared lab capture. Expected output: a filtered packet list. A common error is using `ip.addr == A && ip.addr == B` expecting only A-to-B traffic; it matches either direction, which is usually what you want. Full syntax is in the Wireshark documentation.

## Monitoring goals and metrics

| Goal | Metric | Source |
|---|---|---|
| Detection | Mean time to detect; alert precision | IDS and log records |
| Baselining | Deviation from normal flow volume and destinations | Flow records |
| Response | Mean time to investigate and contain | Incident records |
| Availability | Loss, latency, device uptime | Device counters, probes |
| Assurance | Percentage of critical boundaries with visibility | Architecture and sensor inventory |

A network with perfect detection but no response process still has poor outcomes. [[Network-Security-Controls]] classifies monitoring as a detective control and explains why it must feed corrective action. [[Network-Security-Assessment]] uses the same telemetry as audit evidence.

## Small office and enterprise monitoring

Small office: router logs forwarded to a local collector, a simple IDS on the uplink, weekly review of denied traffic, and a monthly authorised scan. No full packet archive; privacy and storage are disproportionate to the need. The goal is to notice obvious problems and preserve enough evidence for an incident.

Enterprise: taps at internet and core links, SPAN on selected access switches, flow export from all routers, centralised DNS, DHCP, RADIUS, firewall, and host logs with NTP synchronisation, a packet archive for a defined retention period, and analysts using correlation rules. Coverage is measured against the zone matrix from [[Security-Zones]], and gaps are reported to the architecture team. [[Zero-Trust-Architecture]] depends on this telemetry for continuous evaluation.

## Design versus implementation

The design states which boundaries are observed, which telemetry is collected, how long it is retained, and who reviews it. The implementation is the actual tap installation, SPAN configuration, flow export settings, log forwarding, and alert rules. A design can call for east-west visibility while the implementation monitors only the internet edge; an implementation can collect terabytes of packets that nobody analyses. [[Network-Security-Assessment]] verifies both coverage and usefulness.

## References

- "Guide to Intrusion Detection and Prevention Systems" (SP 800-94) — NIST, 2007. https://doi.org/10.6028/NIST.SP.800-94. Accessed 2026-11-23.
- "Wireshark User Guide" — Wireshark Foundation, current. https://www.wireshark.org/docs/wsug_html_chunked/. Accessed 2026-11-23.
- "tcpdump(1) — Linux manual page" — tcpdump project / man-pages, current. https://www.tcpdump.org/manpages/tcpdump.1.html. Accessed 2026-11-23.
- "IP Flow Information Export (IPFIX) Protocol" (RFC 7011) — IETF, 2013. https://www.rfc-editor.org/rfc/rfc7011. Accessed 2026-11-23.
- "Get-NetTCPConnection (NetTCPIP)" — Microsoft, PowerShell reference, updated 2025. https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection. Accessed 2026-11-23.
- "Security and Privacy Controls for Information Systems and Organizations" (SP 800-53 Rev. 5) — NIST, 2020. https://doi.org/10.6028/NIST.SP.800-53r5. Accessed 2026-11-23.
