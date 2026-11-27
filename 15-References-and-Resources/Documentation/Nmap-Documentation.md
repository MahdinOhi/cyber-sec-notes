---
title: Nmap Documentation
module: References and Resources
category: Tool Documentation
resource_type: official-documentation
difficulty: Beginner to Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - official-documentation
  - nmap
  - scanning
  - networking
url: https://nmap.org/book/man.html
related_modules:
  - "01-Networking-Fundamentals"
  - "03-Network-Security"
  - "05-Linux-and-Ethical-Hacking-Tools"
  - "08-Penetration-Testing"
  - "14-Practical-Labs-and-CTFs"
  - "15-References-and-Resources"
---

# Nmap Documentation

> [!info]+ Key idea
>
> The Nmap Reference Guide defines every scan technique, option, and output mode. This note explains how to read it and how to connect each scan type to the protocol behaviour it relies on.

> [!warning]+ Authorized targets only
>
> Use Nmap against systems you own or have explicit written permission to test. Scanning systems you do not control can be disruptive and may be illegal. All examples in this vault assume an isolated lab.

## Introduction

Nmap is a network discovery and security auditing tool. It discovers hosts, finds open ports, detects service versions, and can infer operating systems. It also includes a scripting engine for additional checks.

The official documentation lives on `nmap.org`. The Reference Guide, also published as the man page, was fetched successfully at `https://nmap.org/book/man.html` on 2026-11-27. The book index at `https://nmap.org/book/` and the port scanning techniques chapter were also reached.

This note explains the documentation structure. It does not replace the Nmap cheat sheet in `15-References-and-Resources/Cheat-Sheets/`.

## Reference record

| Field | Value |
|---|---|
| Official organization | Nmap Project |
| Documentation name | Nmap Reference Guide, Nmap man page, Nmap Network Scanning book, NSE documentation |
| Official URL | https://nmap.org/book/man.html |
| Purpose | Document host discovery, port scanning, version detection, scripts, timing, and output |
| Main sections | Target specification, host discovery, scan techniques, service detection, OS detection, scripts, timing, output |
| Important technical topics | TCP SYN scan, UDP scan, ACK scan, version detection, OS detection, NSE, timing templates |
| Version information | Nmap releases have version numbers; check the installed version before reading option details |
| Target audience | Network administrators, penetration testers, security students |
| Recommended starting point | Reference Guide sections on target specification and scan techniques |
| Related vault modules | `01-Networking-Fundamentals`, `03-Network-Security`, `05-Linux-and-Ethical-Hacking-Tools`, `08-Penetration-Testing`, `14-Practical-Labs-and-CTFs`, `15-References-and-Resources` |
| Known limitations | Results depend on network conditions; OS detection is inference; scripts can be intrusive |
| Last verified | 2026-11-27 |

## Main sections

### Reference Guide

The Reference Guide is the complete manual. It is divided into sections. Target specification explains how to name hosts and networks. Host discovery explains how Nmap decides whether a host is up. Scan techniques define how ports are tested. Service and version detection explains how Nmap identifies software. OS detection describes fingerprinting. Timing and output sections explain performance and reporting.

### Nmap Network Scanning book

The book at `https://nmap.org/book/` gives deeper explanation. Its chapter on port scanning techniques explains why each scan works. A learner should read this chapter when a scan result seems surprising. The Reference Guide says what a flag does; the book explains the protocol reasoning.

### NSE documentation

The Nmap Scripting Engine documentation describes script categories and usage. Scripts extend Nmap beyond port scanning. The documentation warns that some scripts are more intrusive than others.

### Zenmap and output tools

Zenmap is a graphical interface. The documentation explains profiles and output. Other tools convert Nmap output into different formats.

## Important technical topics

### TCP SYN scan

A TCP SYN scan sends a synchronization packet and observes the response without completing the connection. The Reference Guide calls this the default scan when raw packet privileges are available. The book explains the TCP state transitions. A learner should pair this with `[[RFC-793-TCP]]` and the three-way handshake material in `01-Networking-Fundamentals`.

### Other scan techniques

The book and guide document ACK, FIN, NULL, XMAS, and idle scans. Each technique exploits a different aspect of TCP behaviour. The documentation states what each result means and when a result is ambiguous. A learner should not assume that a filtered port and a closed port are the same.

### UDP scanning

UDP scanning sends datagrams and interprets responses. The documentation explains why it is slower and less certain than TCP scanning. Many services do not reply to an empty probe, so an open port may appear as open or filtered.

### Service and version detection

Nmap sends probes and matches responses to signatures. The documentation explains how to control intensity. A learner should understand that the result is a guess based on observed responses. Pair the result with banner information and other evidence.

### Operating system detection

OS detection compares network stack behaviour with fingerprints. The documentation states that the result is an inference. It is a useful hint, not proof.

### Timing and output

Timing templates trade speed for accuracy and network impact. Output options include normal, XML, and grepable formats. The documentation explains each. In a lab, a beginner should use conservative timing.

```text
https://nmap.org/book/man.html
https://nmap.org/book/
https://nmap.org/book/man-port-scanning-techniques.html
```

## Navigating the documentation

The following diagram shows how to connect a flag to protocol behaviour.

```mermaid
flowchart TD
  A["Lab question about a host"] --> B["Open the Reference Guide"]
  B --> C["Choose a scan technique"]
  C --> D["Read the option and result meanings"]
  D --> E["Open the techniques chapter"]
  E --> F["Run against a lab host"]
  F --> G["Inspect with Wireshark"]
  G --> H["Record the command and result"]
```

The diagram includes a Wireshark step. Watching the packets a scan generates is the best way to understand what the flag did. It also reinforces the authorized-use rule, because the lab is local.

A practical sequence for a learner studying SYN scans looks like this. Open the Reference Guide and find the SYN scan option. Read the result categories. Open the techniques chapter and read the TCP explanation. Run the scan against a lab virtual machine. Capture the traffic with Wireshark and inspect the handshake behaviour.

```text
1. Read the Reference Guide entry
2. Read the techniques chapter
3. Scan one lab host
4. Capture the traffic
5. Record the result and the observation
```

No scan output is fabricated. The result depends on the lab host and network.

## Important pages for practical implementation

| Page | What it gives you | When to use it |
|---|---|---|
| Reference Guide | Every option and flag | Before running a command |
| Book index | Deeper chapters | Understanding why a scan works |
| Port scanning techniques chapter | TCP state behaviour | Protocol study |
| NSE documentation | Script categories | Extending a scan |
| Zenmap documentation | Graphical interface | Visualizing results |
| Output format documentation | Reporting options | Saving lab results |

> [!warning]+ Conservative lab scanning
>
> Use conservative timing in a lab. Aggressive timing can overwhelm small virtual networks. Do not run scripts against hosts you do not own.

## Practical example

A learner wants to confirm what a SYN scan sends. Read the Reference Guide entry and the techniques chapter. Start a capture in Wireshark. Scan one lab host. Stop the capture and inspect the first packets. Record the flags you observe.

```text
1. Read the documentation
2. Start a local capture
3. Scan one lab host
4. Stop the capture
5. Record the observed packet flags
```

The documentation explains the intent. The capture shows the actual packets. This pairing is the core learning method of this vault.

## Target audience and prerequisites

The Reference Guide suits learners with basic networking knowledge. The book chapters suit those who want protocol depth. A learner should understand IP addresses, ports, and TCP before running a scan.

## Reliability and limitations

Nmap documentation is a primary source maintained by the project. Results depend on network conditions. A firewall, an intrusion prevention system, or a rate limit can change what a scan reports. The documentation states these limits.

OS and version detection are inferences. A learner should not present them as confirmed facts. Corroborate with other evidence. Scripts vary in intrusiveness; read the category description before using one.

## Recommended starting point

Read the target specification section and the SYN scan entry in the Reference Guide. Run one scan against a lab host. Then read the port scanning techniques chapter. Compare the explanation with a Wireshark capture. Record the command, the version, and the result.

For reporting, continue with the material in `08-Penetration-Testing/` using path text, and for protocol depth use `[[RFC-Index]]`.

## Related vault notes

- [[Wireshark-Documentation]] — the companion tool for inspecting scan packets.
- [[RFC-Index]] — the protocol specifications behind scan behaviour.
- [[Metasploit-Documentation]] — a later stage of an authorized test.
- [[00-Documentation-Index]] — the entry point for this folder.

Use path text for modules outside this domain. Write `08-Penetration-Testing/` as a folder reference rather than an Obsidian wiki link.

## Questions learners ask

Which scan should I learn first? Learn the SYN scan. It is the default in many environments and its behaviour is easy to observe in a capture.

Does an open port mean a service is vulnerable? No. It means something is listening. Version detection is a guess. Further authorized testing is required.

Where do I learn what each script does? Read the NSE documentation and the script description before running it. Some scripts are intrusive.

## Common mistakes

The first mistake is interpreting a filtered port as a closed port. The Reference Guide distinguishes these results. A firewall may drop a probe, which produces a different answer from a host refusing a connection. A learner should read the result definitions before drawing conclusions.

The second mistake is assuming version detection is certain. Nmap matches responses to signatures. The result is an inference. Corroborate with other evidence.

The third mistake is using aggressive timing in a small lab. Timing templates trade speed for network impact. An aggressive scan can overwhelm a virtual network and produce unreliable results.

The fourth mistake is running a script without reading its description. NSE scripts vary in intrusiveness. The documentation categorizes them. A learner should read the script page before enabling it.

## Practice plan

A learner can use a deliberate routine. Read one Reference Guide section. Choose one lab host. Run a single scan. Capture the traffic with `[[Wireshark-Documentation]]`. Compare the packets with the explanation in the techniques chapter. Record the command, the version, and the result.

For protocol study, use this order. Start with host discovery. Move to the SYN scan. Then study the other TCP scan types. Finish with UDP scanning and version detection. Each step depends on understanding the previous one.

For reporting practice, save output in more than one format. The Reference Guide explains the options. A readable format supports learning. A structured format supports later processing.

Always confirm authorization before a scan. Keep a written record of the scope and the target addresses. A lab is the right place to build this habit.

## Deep dive: four areas of the documentation

### The SYN scan

The techniques chapter explains the TCP SYN scan in detail. Nmap sends a synchronization packet. A response indicates the port state. The connection is not completed in the usual way. The Reference Guide states the option that selects this scan.

A learner should watch the scan in `[[Wireshark-Documentation]]`. The packet sequence confirms the explanation. This is the clearest way to learn the difference between a connection attempt and a scan.

### Result categories

The Reference Guide defines open, closed, filtered, unfiltered, open or filtered, and closed or filtered. Each category reflects what the probe observed. A filtered result means Nmap could not determine the state because something discarded the probe. A learner should memorize the definitions, not just the names.

Ambiguous results are normal. A learner should record the category exactly rather than converting it into a simpler claim.

### The scripting engine

The NSE documentation explains script categories. Some scripts are safe and passive. Others send crafted requests. A learner should read the script description before enabling it. The documentation states which categories are more intrusive.

Keep a lab inventory of scripts you used. A result without the script name is hard to reproduce.

### Timing and output

Timing templates trade speed for reliability. The Reference Guide explains the options. A beginner should use conservative timing in a lab. Output formats include a readable form and structured forms. Use the readable form while learning and the structured form when processing results.

Always record the target, the scope, the command, and the Nmap version. This is the evidence that the exercise was authorized and repeatable.

## Verification record and scope

Three official addresses were reached on 2026-11-27. The Reference Guide, the book index, and the port scanning techniques chapter all returned successful responses. They are recorded in the references.

Verification here means the addresses were reached. It does not mean every option description was rechecked. A learner who needs exact syntax should open the Reference Guide directly.

No Nmap version is asserted in this note. The tool is updated regularly. A learner should check the installed version and record it with every scan result. An option in a newer guide may be absent from an older build.

The documentation describes the tool and the reasoning behind its techniques. It does not grant permission to scan. Authorization is a separate requirement and must be recorded before any exercise.

Protocol background belongs in `[[RFC-Index]]`. Traffic observation belongs in `[[Wireshark-Documentation]]`. Using both sources turns a scan into a learning exercise rather than a memorized command.

## Scope and limitations

The documentation describes the tool. It does not grant permission. A learner must record authorization and scope before any scan. Keep that record with the lab notes.

Results depend on the network. A firewall, a rate limit, or a busy host can change the answer. The Reference Guide defines result categories for this reason. A learner should record the exact category rather than simplifying it.

Inference is not fact. Version detection and OS detection compare observations with signatures. They produce likely answers. Corroborate them with other evidence before writing a conclusion.

The documentation changes between releases. Check the installed version and record it with every result. Old guides may use options that no longer exist.

For protocol reasoning, read the relevant RFC notes through `[[RFC-Index]]`. For packet evidence, use `[[Wireshark-Documentation]]`. A scan paired with a capture is one of the strongest learning exercises in this vault.

## Final note on study order

A learner should master one scan type before reading about the others. The SYN scan is the right first choice because its behaviour is easy to observe. Once the result categories make sense, the remaining techniques are variations on the same ideas.

Record the command exactly as you ran it. A result without the command is not reproducible. Include the version, the target scope, and the date. This is also the evidence that the exercise was authorized.

When a result surprises you, do not change flags at random. Read the relevant section of the Reference Guide, then capture the traffic. The packets usually explain the result faster than trial and error.

## References

- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project. Accessed 2026-11-27.
- [Nmap book index](https://nmap.org/book/) — Nmap Project. Accessed 2026-11-27.
- [Nmap port scanning techniques](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project. Accessed 2026-11-27.
