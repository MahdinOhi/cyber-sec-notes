---
title: Nmap Architecture
aliases:
  - Nmap Architecture
  - Nmap Internals
tags:
  - nmap
  - architecture
  - internals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Nmap Architecture

> [!info]+ Key idea
>
> Nmap is a pipeline of cooperating components: target parsing, host discovery, a packet engine, scan modules, detection modules, a scripting engine, and output writers, supported by curated data files that define ports, signatures, and fingerprints.

> [!warning]+ Authorized use only
>
> Internal behaviour is studied here to understand evidence and detection, not to evade controls on systems you do not own. All examples target `192.168.56.0/24`.

## Introduction

Understanding Nmap's architecture explains why its output looks the way it does. A port state is not read from a service list; it is inferred by a scan module from a packet response. A version string is not reported by the service on request; it is matched by a detection engine against a signature file. Once those mechanisms are clear, ambiguous results become easier to interpret.

The architecture also explains Nmap's flexibility. Scan techniques are interchangeable modules that share a common packet engine. Detection features are separate stages that can be enabled or disabled. Scripts extend the pipeline without modifying the core program.

This note describes the major components, the data files they use, and the order in which they run. Details of individual techniques are in the notes that follow.

## High-Level Pipeline

A typical Nmap run passes through a sequence of stages. Not every stage runs in every scan; a simple ping scan stops after discovery.

```mermaid
flowchart TD
    A["Command line and target expressions"] --> B["Target resolution and grouping"]
    B --> C["Host discovery engine"]
    C --> D["Port scanning engine"]
    D --> E["Service and version detection"]
    E --> F["OS fingerprinting"]
    F --> G["NSE script engine"]
    G --> H["Output writers"]
```

Each stage has a clear responsibility. Target resolution expands expressions into addresses. Discovery decides which addresses are worth scanning. The port scanning engine classifies ports. Detection stages enrich the open ports and hosts. Scripts run additional logic. Output writers serialise the result.

## Target Resolution

Target specifications are expanded into a list of addresses. Nmap accepts single IPv4 and IPv6 addresses, hostnames, CIDR prefixes, hyphenated ranges, and octet ranges. The `-iL` option reads a list from a file, and `--exclude` and `--excludefile` remove addresses.

Resolution uses the system resolver for hostnames. This means that a hostname in scope may expand to several addresses, some of which could be outside the intended boundary. The target list should be reviewed when a hostname is used. In the lab, numeric addresses avoid this ambiguity.

Targets are grouped into batches for scanning. Group size affects memory use and parallelism. The options `--min-hostgroup` and `--max-hostgroup` influence this stage and are described in [[Nmap-Optimization]].

## Host Discovery Engine

Discovery reduces the target list to hosts that appear to be up. It can send ICMP echo requests, TCP SYN or ACK probes, ICMP timestamp and netmask requests, UDP probes, and ARP requests on a local network. A host is considered up if it answers any probe.

The discovery engine is separate from port scanning. The `-sn` option runs discovery without a port scan, while `-Pn` skips discovery and treats all targets as up. Skipping discovery is useful when a host blocks ICMP but is known to be live.

Results from this stage are recorded in the XML output as a status element with a reason value. That reason names the probe that produced the response, which is valuable evidence when a result is surprising. See [[Host-Discovery-Nmap]].

## The Packet Engine

The packet engine is the core that builds and sends probes and collects responses. When Nmap has raw-packet privileges, it constructs TCP, UDP, ICMP, and IP headers directly. Without them, it uses the operating system's socket interface, which limits the available techniques.

Raw packet construction matters because the exact combination of TCP flags is the defining feature of each scan type. A SYN scan sets the SYN bit; a FIN scan sets FIN; a NULL scan sets no flags. The engine also controls source ports, time-to-live values, IP identification fields, and packet fragmentation.

Response collection is asynchronous. Nmap sends many probes and then matches incoming packets back to the probes that triggered them. It uses packet fingerprints such as source address, ports, and IP identification values to do this. Timing controls in the engine determine how long it waits and how many times it retries.

> [!note]+ Why raw packets matter
>
> The operating system's TCP stack insists on completing a handshake when a socket connects. That behaviour prevents an unprivileged process from sending a bare SYN or a FIN-only packet. Raw sockets bypass the stack and let Nmap choose the flags itself.

## Port Scanning Modules

Each scan technique is implemented as a module that tells the packet engine what to send and how to classify responses. The modules share the same engine but differ in three ways: the probe they send, the responses they expect, and the states they can report.

- SYN scan sends SYN and classifies based on SYN-ACK, RST, or silence.
- Connect scan asks the operating system to connect, then closes the connection.
- ACK scan sends ACK and maps filtering rather than port state.
- FIN, NULL, and Xmas scans send unusual flag combinations and rely on RFC 793 behaviour.
- UDP scan sends datagrams and observes replies or ICMP errors.
- Window scan sends ACK and inspects the window field of returned RST packets.

The modules are described individually in [[SYN-Scan]], [[TCP-Connect-Scan]], [[ACK-Scan]], [[FIN-Scan]], [[NULL-Scan]], [[Xmas-Scan]], [[UDP-Scan]], and [[Window-Scan]].

## Detection Modules

Service detection and version detection send probes to open ports and match responses against `nmap-service-probes`. That file contains probe definitions, match expressions, and softmatch expressions. A match expression names the service, product, version, and often a CPE identifier.

OS detection sends a set of carefully constructed probes and compares the target's behaviour against `nmap-os-db`. The database stores fingerprint strings that describe TCP sequence generation, IP identification behaviour, TCP options, ICMP responses, and other stack characteristics.

Both modules depend on having useful port information. OS detection requires at least one open and one closed port. Version detection probes only ports that are open or open|filtered. The ordering in the pipeline is therefore significant.

## NSE Engine

The Nmap Scripting Engine runs Lua scripts after the main scan stages. Scripts can use information gathered earlier, such as open ports and detected services. They can also perform their own network activity.

The engine provides libraries for socket operations, HTTP, SMB, SSL certificates, and common formatting tasks. Script selection rules decide when a script runs: a port rule, a host rule, a pre-scan rule, or a post-scan rule. Categories such as safe, default, discovery, and vuln group scripts by behaviour and risk.

See [[NSE]], [[NSE-Script-Categories]], and [[Nmap-Scripting]].

## Curated Data Files

Nmap's knowledge is stored largely in text files installed with the program. Understanding them explains where output values come from.

| File | Contents | Used by |
| --- | --- | --- |
| `nmap-services` | Port numbers, service names, and frequency ranks | Port reporting and `--top-ports` |
| `nmap-service-probes` | Probes and match expressions | Version detection |
| `nmap-os-db` | TCP/IP stack fingerprints | OS detection |
| `nmap-protocols` | IP protocol numbers and names | IP protocol scan |
| `nmap-rpc` | RPC program numbers and names | RPC detection |
| `nmap-mac-prefixes` | MAC address prefixes and vendors | Local network discovery |
| NSE scripts directory | Lua scripts and libraries | Scripting engine |

```bash
# Locate the installed data files on a Debian-style system
dpkg -L nmap | grep -E 'nmap-services|nmap-os-db|nmap-service-probes'

# Show where Nmap searches for its data at runtime
nmap --version | grep -i 'compiled with'
```

The `dpkg -L` command lists files installed by the package. Paths differ between distributions and between source builds. Knowing the location is useful when studying a signature or when debugging a detection failure.

## Packet Construction Details

When Nmap has raw privileges, the packet engine builds headers itself. For a TCP probe it chooses the source and destination ports, the sequence number, the acknowledgment number, the data offset, the flags byte, the window size, the checksum, and the urgent pointer. For an IP packet it chooses the version, header length, time-to-live, protocol number, identification value, flags such as don't fragment, and source address.

The flags byte is the part that distinguishes scan types. Each flag occupies one bit: FIN is 0x01, SYN is 0x02, RST is 0x04, PSH is 0x08, ACK is 0x10, and URG is 0x20. A SYN scan sends 0x02. An ACK scan sends 0x10. A FIN scan sends 0x01. A NULL scan sends 0x00. An Xmas scan combines FIN, URG, and PSH into 0x29. A Maimon scan combines FIN and ACK into 0x11.

```bash
# Display the flags byte of a probe sent by Nmap in the lab
sudo tcpdump -i any -nn -c 1 'tcp and host 192.168.56.10 and tcp[tcpflags] & tcp-syn != 0' -X
```

The filter selects one TCP packet involving the lab host with the SYN bit set. The `-X` option prints the packet bytes in hexadecimal and ASCII, which shows the header fields directly. This is an educational observation of traffic you generate yourself; do not capture traffic on networks you do not own.

The engine also supports decoys with `-D`, source port spoofing with `-g`, fragmentation with `-f` or `--mtu`, and arbitrary payload length with `--data-length`. These options change what a defender sees and are discussed in [[Firewall-Detection]].

## Concurrency and Host Groups

Nmap scans efficiently by working on several hosts and ports at once. Hosts are divided into groups, and the engine sends probes to many ports within a group before waiting for responses. It then adjusts its timing based on observed round-trip times.

This design has consequences. A scan of one host with 1000 ports produces a very different traffic pattern from a scan of 100 hosts with 10 ports each, even though both involve 1000 probes. Grouping changes memory use and how quickly a host completes. The relevant options are `--min-hostgroup`, `--max-hostgroup`, `--min-parallelism`, and `--max-parallelism`.

Round-trip estimation is continuous. If replies arrive quickly, Nmap shortens its timeouts and sends faster. If replies are slow or absent, it lengthens timeouts and retransmits. This is why a scan on a busy link can take much longer than the same scan on an idle lab network.

## Result Model and Data Flow

All output writers draw from the same internal result model. A host record holds its addresses, hostnames, status and reason, ports, OS information, uptime estimates, sequence metadata, and script results. A port record holds its number, protocol, state, reason, service information, and any script output attached to it.

This design explains why the XML output is consistent with normal output and why parsing XML is reliable. The XML writer serialises the model directly; it does not reformat human-readable text. A parser that reads XML therefore sees the same facts that the terminal showed.

The model also records uncertainty. A port state can be `open|filtered`, a service name can be marked with a confidence value, and an OS guess can carry an accuracy range. These labels are not cosmetic; they are part of the inference produced by the scan modules and should be preserved in any report.

## Debugging the Pipeline

When a scan behaves unexpectedly, the fastest approach is to identify the stage where evidence stops. Verbose output with `-v` or `-vv` shows hosts being discovered and ports being scanned. Debug output with `-d` exposes internal decisions such as round-trip estimates and retry counts.

```bash
# Verbose scan of a lab host showing stage progress
nmap -v -sS -T3 -p 22,80 192.168.56.10

# Debug level one for timing details in the lab
nmap -d1 -sS -T3 -p 80 192.168.56.10
```

Verbose output increases the amount of information printed but does not change the packets sent. Debug output similarly changes reporting, not behaviour. Packet capture is the definitive way to see what was actually transmitted; see [[Nmap-Troubleshooting]].

## Output Subsystem

The output subsystem writes results in the requested formats. Normal output is formatted for people. XML output is structured for programs. Verbosity and debug levels add detail. The `-oA` option writes several formats from one scan so that they remain consistent with each other.

Output is generated from an internal result model that holds hosts, ports, states, services, OS guesses, and script results. Because all writers use the same model, the XML and normal reports describe the same run. This is why XML is the correct source for automation; parsing normal output is fragile.

## Execution Example With Internal Stages

The following command exercises most stages of the pipeline on a lab host.

```bash
nmap -sS -sV -O -sC -T3 -p 22,80,443 192.168.56.10 \
  -oX ~/recon-lab/outputs/full-pipeline.xml
```

The `-sS` option selects the SYN scan module, `-sV` enables version detection, `-O` enables OS detection, and `-sC` runs default scripts. The output file contains results from every stage. Because the command is aggressive relative to a simple ping scan, it is appropriate only for the lab.

## Performance and Failure Points

Each stage has a typical failure mode. Target resolution can produce unexpected addresses from a hostname. Discovery can miss a host that blocks all probes. Port scanning can misclassify filtered ports. Detection can fail when a service returns no useful data. OS detection fails without one open and one closed port. Scripts can fail because of missing arguments or permissions.

Diagnosis starts from the stage where evidence stops. If a host is missing, examine discovery. If ports are present but services are unknown, examine version detection. The XML output records reasons for most states, which makes this tracing practical.

## Security and Detection View

Every stage produces observable traffic. Discovery generates probe patterns, port scanning generates sequences of packets, detection generates application-level requests, and scripts may generate distinctive payloads. A defender who understands the pipeline can write detection rules at each layer.

Mitigation follows from visibility. Filter unused ports, rate-limit connection attempts, log dropped packets, and monitor for unusual flag combinations. These controls are revisited in [[Firewall-Detection]].

## Summary

Nmap is best understood as a set of stages that share a packet engine and a result model. Each stage adds evidence, and each data file supplies the knowledge that stage needs. Reading output with that structure in mind turns a list of ports into a traceable account of what was sent, what came back, and how Nmap interpreted it.

## Knowledge Check

- Why are scan techniques implemented as interchangeable modules?
- Which data file does version detection use, and what does it contain?
- Why must OS detection have both an open and a closed port?
- What is stored in the internal result model used by output writers?

## References

- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Architecture Overview](https://nmap.org/book/arch-overview.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Service and Version Detection](https://nmap.org/book/man-version-detection.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap OS Detection](https://nmap.org/book/man-os-detection.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Scripting Engine](https://nmap.org/book/man-nse.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Source Repository](https://github.com/nmap/nmap) — Nmap Project, current. Accessed 2026-11-25.
