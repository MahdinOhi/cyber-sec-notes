---
title: Nmap Overview
aliases:
  - Nmap
  - Network Mapper
tags:
  - nmap
  - scanning
  - reconnaissance
  - tool
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Nmap Overview

> [!info]+ Key idea
>
> Nmap is a free, open-source command-line tool for host discovery, port scanning, service and version detection, operating-system detection, and scripted probing. It is the reference implementation against which other network scanners are compared.

> [!warning]+ Authorized use only
>
> Every example in this directory targets the private lab network `192.168.56.0/24`. Never scan public addresses or systems outside a written scope. Active scanning creates logs and can disrupt fragile services.

## Introduction

Nmap, short for Network Mapper, is a tool that answers a small number of questions very well: which hosts are alive, which ports are open, what services are running, which operating systems are in use, and what additional information can be learned by running scripts. It was created by Gordon Lyon, known online as Fyodor, and first released in 1997.

The tool's longevity comes from a combination of design choices. It is command-line driven, which makes it scriptable. It sends raw packets when given the privilege, which gives precise control over what a target sees. It ships with curated data files that are updated regularly, including a list of well-known ports, service signatures, and operating-system fingerprints. And it has a scripting engine that extends it without changing the core program.

For a learner, Nmap is the single most important tool in this domain. The notes that follow decompose it into its parts: architecture, discovery, each scan type, detection features, timing, output, and automation. This note provides the map of that territory.

## Purpose and Use Cases

Nmap is used in several distinct roles.

- Network inventory: finding which hosts exist on a network and which services they expose.
- Security assessment: identifying exposures that should be closed or monitored.
- Verification: confirming that a firewall rule or service change had the intended effect.
- Troubleshooting: checking whether a port is reachable and whether a service is listening.
- Research: studying how different TCP stacks and firewalls respond to unusual packets.

The same tool can be used defensively. A network administrator can scan their own range to find unauthorised devices. A blue team can use Nmap output to understand what an attacker would see.

> [!note+] Assumed versions
>
> Examples assume Nmap 7.9x on Ubuntu 24.04 or Kali 2025.x, Python 3.11 or newer, and Bash. Syntax and default port lists can differ between releases. Check `nmap --version` in your lab.

## Project Status and Sources

Nmap is maintained by the Nmap Project. The official website is `https://nmap.org/`, the reference guide is at `https://nmap.org/book/man.html`, and the source repository is hosted at `https://github.com/nmap/nmap`. Releases are frequent enough that port lists and fingerprint databases change between versions.

The tool is distributed under a permissive licence derived from the GNU GPL with exceptions. It is included in the standard repositories of major Linux distributions and in security-focused distributions such as Kali Linux. Installing from the distribution repository is the simplest route; building from source is useful when studying the internals.

## Installation and Dependencies

```bash
# Install from the official Ubuntu repository
sudo apt update && sudo apt install nmap

# Verify the installed version and build information
nmap --version

# Confirm which capabilities are available to the current user
id
capsh --print | grep -i cap_net_raw
```

The `nmap --version` command prints the version, the built-in libraries, and the compile date. The `capsh` command shows whether the current user has the capability needed to craft raw packets. On Linux, raw scans require root or `CAP_NET_RAW`. A connect scan does not.

Common installation problems include an outdated package index, a missing repository, and an attempt to run raw scans as an unprivileged user. The error message for the last case is explicit and is covered in [[Nmap-Troubleshooting]].

## Architecture in Brief

Nmap is structured as a pipeline. Each stage consumes the output of the previous one.

```mermaid
flowchart TD
    A["Parse targets and options"] --> B["Resolve and group hosts"]
    B --> C["Host discovery"]
    C --> D["Port scanning"]
    D --> E["Service and version detection"]
    E --> F["OS detection"]
    F --> G["NSE scripts"]
    G --> H["Output formatting"]
```

Target parsing turns command-line arguments into a list of addresses. Host discovery filters that list down to hosts that respond. Port scanning classifies ports. Service detection probes open ports, OS detection examines packet behaviour, and NSE scripts run additional checks. The output subsystem writes results in one or more formats.

The internal components are data files as much as code. `nmap-services` maps port numbers to service names and probabilities. `nmap-os-db` holds operating-system fingerprints. `nmap-service-probes` contains probes and match expressions for version detection. `nmap-protocols` and `nmap-rpc` support IP protocol and RPC detection. The NSE script library holds Lua scripts. These files are described in [[Nmap-Architecture]].

## Command-Line Basics

The general form of an Nmap command is a set of options followed by one or more targets.

```bash
nmap [scan type(s)] [options] {target specification}
```

Targets can be single addresses, ranges, hostnames, or CIDR prefixes. A private lab range is written as `192.168.56.0/24`. Multiple targets can be supplied in one command, and a file of targets can be read with `-iL`.

The following table lists the option groups used most often.

| Group | Examples | Purpose |
| --- | --- | --- |
| Target input | `-iL`, `--exclude`, `--excludefile` | Choose which hosts to examine |
| Discovery | `-sn`, `-Pn`, `-PS`, `-PA`, `-PU` | Decide which hosts are considered up |
| Scan technique | `-sS`, `-sT`, `-sU`, `-sA`, `-sF` | Choose the packet pattern sent to ports |
| Ports | `-p`, `-p-`, `-F`, `--top-ports` | Choose which ports to scan |
| Detection | `-sV`, `-O`, `-A` | Identify services and operating systems |
| Scripts | `-sC`, `--script`, `--script-args` | Run NSE scripts |
| Timing | `-T0` to `-T5`, `--min-rate`, `--max-rate` | Control speed and politeness |
| Output | `-oN`, `-oX`, `-oA`, `-v` | Write and display results |

The `-A` option is a convenient aggregate that enables OS detection, version detection, script scanning, and traceroute. It is noisy and should be reserved for lab use while learning.

## A First Lab Scan

The following sequence demonstrates a careful progression from narrow to broad. It targets only the private lab range.

```bash
# Step 1: discover live hosts without scanning ports
nmap -sn -T3 192.168.56.0/24 -oX ~/recon-lab/outputs/nmap-discovery.xml

# Step 2: scan common ports on one confirmed lab host
nmap -sS -T3 -p 1-1024 192.168.56.10 -oX ~/recon-lab/outputs/nmap-ports.xml

# Step 3: identify services on the ports found
nmap -sV -T3 -p 22,80 192.168.56.10 -oX ~/recon-lab/outputs/nmap-services.xml
```

Each command writes XML with `-oX` so that results can be parsed later. Step one uses a ping scan, step two uses a SYN scan, and step three uses version detection. The port list is explicit, which is a good habit: it makes the scope of the scan visible in the command itself.

Expected result in a prepared lab is one or two live hosts and a small set of open ports. If every port appears open or filtered, verify the network configuration before interpreting the result.

## Port States

Nmap reports six port states, and understanding them is essential before reading any scan output.

- open: the target accepted a connection or responded in a way that indicates a service is listening.
- closed: the target responded in a way that indicates no service is listening, and the port is reachable.
- filtered: packet filtering prevented Nmap from determining whether the port is open.
- unfiltered: the port is reachable but Nmap could not determine whether it is open; produced mainly by ACK scans.
- open|filtered: Nmap cannot distinguish an open port from a filtered one; common in UDP and FIN-style scans.
- closed|filtered: Nmap cannot distinguish closed from filtered; produced by certain idle and IP ID scans.

These states are inferences from responses, not direct observations of a service list. A closed port is as much a response as an open one.

## Privileges and Operating Modes

Nmap behaves differently depending on privileges. As root or with `CAP_NET_RAW`, it can craft raw TCP, UDP, and ICMP packets and use any scan technique. As an ordinary user on Linux, it falls back to a TCP connect scan for port scanning, because the operating system's socket interface is available without raw access.

```bash
# Raw SYN scan, requires elevated privilege
sudo nmap -sS -p 80 192.168.56.10

# Connect scan, works for any user
nmap -sT -p 80 192.168.56.10
```

On Windows, raw packet support depends on the Npcap driver and administrator rights. The lab examples in this domain assume Linux.

## History and Evolution

Nmap was first released in 1997 by Gordon Lyon, who publishes under the name Fyodor. At that time network discovery was dominated by simple utilities such as `ping`, `telnet`, and `traceroute`. Nmap combined several of those capabilities into one program and added a flexible port-scanning engine that could send different flag combinations.

The tool evolved alongside the internet. Scanning techniques were added as researchers explored how different TCP stacks respond to unusual packets. Version detection arrived to answer not just whether a port was open but what was listening. OS detection followed, using stack behaviour as a fingerprint. The Nmap Scripting Engine, introduced in the 2000s, turned the scanner into a platform that could be extended with Lua code.

The project remains actively maintained. Its data files are updated as new services and operating systems appear. That maintenance matters because a scanner with stale signatures produces stale answers. When studying Nmap, always verify the installed version rather than assuming that behaviour from an older release still applies.

> [!tip]+ Why history matters here
>
> Many scan techniques exist because of quirks in specific operating systems or because of responses defined in old standards. Knowing that a technique was designed for a particular stack behaviour helps predict when it will fail.

## Internal Data Files in Practice

The curated data files are not hidden implementation details; they are resources a tester can read. Inspecting them turns mysterious output into traceable evidence.

```bash
# Show the first few entries of the services list
head -n 5 /usr/share/nmap/nmap-services

# Search for a specific service name in the signature database
grep -n -m 5 'ssh' /usr/share/nmap/nmap-service-probes

# Count the operating-system fingerprints shipped with the installation
grep -c '^Fingerprint' /usr/share/nmap/nmap-os-db
```

The `nmap-services` file lists a service name, a port number and protocol, and a frequency value. The frequency value is what `--top-ports` uses to choose the most common ports. The service probe file contains probe definitions and match expressions, which are examined in [[Service-Detection]] and [[Version-Detection]]. The OS database contains fingerprint entries grouped by operating system.

Paths differ between distributions. The examples assume a Debian-style layout; on other systems use the package manager or `nmap --version` output to locate the files.

## Verification and Expected Evidence

A scan result should be checked before it is reported. Verification does not require a different tool; it requires a different question. If a SYN scan reports a port open, a connect scan can confirm that a service accepts a normal connection. If a scan reports a host down, a ping with a different probe can confirm whether the host answers anything at all.

```bash
# Confirm an open lab port with a normal connection attempt
nc -vz -w 2 192.168.56.10 22

# Repeat the same check through Nmap's connect scan
nmap -sT -T3 -p 22 192.168.56.10
```

The `nc` command opens a TCP connection and exits; `-z` scans without sending data and `-w` sets a timeout. This is a separate implementation from Nmap's SYN scan, so agreement between them is useful evidence. Disagreement is more interesting: it may indicate filtering that treats bare SYN packets differently from completed handshakes.

Expected result in a prepared lab is agreement between the two checks on the ports that were deliberately opened. Anything else should be investigated before it is written into a report.

## Integration With Other Tools

Nmap rarely works alone. DNS and certificate sources define the targets. Wireshark and tcpdump explain unexpected responses by showing the packets. Python turns XML output into inventories and change reports. Web testing tools use the service information to focus their work.

The practical pattern is to let each tool do what it does best and to store outputs in a common directory structure. Dated output directories make it possible to compare runs. Explicit port lists make the scope of each scan visible. XML output makes the results available to scripts.

## Common Workflows

Several workflows recur often enough to be worth naming.

A basic inventory run performs host discovery, then a top-ports scan, then version detection on the results. A firewall verification run compares ACK scan results before and after a rule change. A service audit runs version detection with a matching NSE script set. A change-monitoring run repeats the same narrow scan on a schedule and compares XML output.

The common thread is that each workflow uses a small, repeatable command set and stores output in files. Automation is covered in [[Nmap-Automation]].

## Output Formats

Nmap can write several formats. Normal output (`-oN`) is human-readable. XML (`-oX`) is structured and machine-readable. Greppable output (`-oG`) is deprecated in current releases and should not be used in new work. The `-oA` option writes normal, XML, and greppable formats at once using a shared base name.

```bash
# Write normal and XML output from one scan
nmap -sS -T3 -p 22,80 192.168.56.10 \
  -oN ~/recon-lab/outputs/lab.txt \
  -oX ~/recon-lab/outputs/lab.xml
```

The output formats are explained in [[Output-Formats]] and [[XML-Output]]. XML is the correct choice for a Python pipeline.

## Security Limitations

Nmap is a reconnaissance tool, not an exploit tool, but it is powerful enough to be restricted in some environments. Several limitations matter.

Scans can be detected. Every active technique creates observable traffic. A port sweep is visible in firewall and host logs, and unusual flag combinations are suspicious to intrusion detection systems.

Scans can be inaccurate. A firewall that sends RST to every SYN makes all ports appear closed. A host that blocks ICMP may still be up. Version detection can be fooled by a service that returns a misleading banner.

Scans can be disruptive. Aggressive timing, protocol-specific probes, and NSE scripts that send malformed input can crash poorly written services. Use conservative timing outside the lab.

Finally, Nmap does not prove vulnerability. A version string suggests a possible weakness, but a tester must verify before reporting it.

## Detection and Remediation

Defenders can detect Nmap activity through connection-rate monitoring, unusual TCP flag patterns, and DNS or web requests generated by scripts. Mitigation includes filtering unused ports, rate-limiting connection attempts, logging firewall drops, and keeping services patched so that discovered versions are less useful.

These defensive considerations appear throughout the scan-specific notes, especially [[SYN-Scan]], [[ACK-Scan]], and [[Firewall-Detection]].

## Alternatives

Other tools overlap with Nmap. Masscan is optimised for very fast port scans of large ranges. Zmap is designed for internet-wide surveying. Amass and theHarvester focus on passive discovery rather than packet probing. Poppi and similar tools enumerate hosts from cloud providers. Nmap remains the most complete general-purpose option and the best documented for learning.

## Knowledge Check

- Which Nmap feature requires raw-packet privileges, and which common scan type does not?
- What is the difference between a filtered port and a closed port?
- Why should XML output be preferred for automation?
- Name three limitations of Nmap results.

## References

- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Official Website](https://nmap.org/) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Source Repository](https://github.com/nmap/nmap) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Installation Guide](https://nmap.org/book/inst-general.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Port Scanning Techniques](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Output Formats](https://nmap.org/book/man-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap History](https://nmap.org/book/history.html) — Nmap Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Active Scanning T1595](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
