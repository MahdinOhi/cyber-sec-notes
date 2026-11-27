---
title: NetworkMiner
aliases:
  - NetworkMiner forensic analyzer
  - Netresec NetworkMiner
tags:
  - digital-forensics
  - network-forensics
  - tool
  - gui
type: tool
category: network-forensics
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# NetworkMiner

> [!info]+ Key idea
>
> NetworkMiner is a Windows-based network forensic analysis tool that presents a captured session as a set of hosts, conversations, and extracted files. Unlike a packet-by-packet viewer, it organises evidence around hosts and transfers, which makes it useful for quickly finding what a machine sent or received.

## 1. Fundamentals

### Definition and purpose

NetworkMiner is a network forensic analysis tool developed by Netresec. It reads a capture file and reconstructs the hosts, sessions, and transferred files present in that capture. The free edition provides core analysis features, while a commercial Professional edition adds live capture and extra capabilities. The tool runs natively on Windows and depends on the .NET (dotNET) framework.

The design goal is host-centric analysis. A packet viewer such as [[Wireshark]] answers "what is in this packet". NetworkMiner answers "which hosts were present, what did they talk about, and what files moved between them". It groups packets by host, lists open ports inferred from traffic, shows DNS (Domain Name System) names, and extracts files rebuilt from TCP (Transmission Control Protocol) streams.

In digital forensics NetworkMiner is used for rapid triage and for file extraction. An analyst with a prepared capture can open it, review the host list, and export transferred files into a working directory for hashing and further examination. The extracted files are derived evidence. The original capture remains primary evidence and is never modified. This separation of roles is a practical application of the working-copy rule described in [[Original-vs-Forensic-Image-vs-Working-Copy]].

### Why it exists

Reconstructing a transferred file by hand is slow. An analyst must find the stream, follow it, identify the boundaries of the payload, and save the bytes correctly. NetworkMiner automates that reconstruction for common protocols. It also builds a host inventory automatically, which helps answer questions such as "how many internal systems talked to this address".

The tool complements rather than replaces a protocol analyzer. NetworkMiner is strong at extraction and host grouping; Wireshark is stronger at detailed field inspection and precise filtering. A typical workflow uses NetworkMiner to find the interesting transfer and Wireshark to verify the packets that carried it.

The host-centric design also has a limitation that an analyst should understand early. A host that did not send a single packet during the capture window will not appear in the inventory. A machine that was present but silent is invisible. The host list is therefore a list of talkers, not a list of connected devices. Reports should say "observed hosts" rather than "all hosts on the network". This precision matters when the question is whether a particular machine was ever present.

### Terminology defined at first use

- Host-centric view: an organisation of evidence by participating machines rather than by packet order.
- Conversation: a bidirectional flow of packets between two endpoints, usually identified by address and port pairs.
- Artifact extraction: the process of rebuilding a file from the payload bytes of one or more packets.
- OS fingerprinting: inferring a host's operating system from protocol characteristics such as TCP window size and TTL (Time to Live).
- PCAP (Packet Capture): the standard file format for saved packets.
- GUI (graphical user interface): a visual interface operated with a mouse and menus.

### A simple example

An analyst receives a prepared PCAP from an isolated laboratory exercise. They open it in NetworkMiner and see three hosts in the host list. They select one host and review its DNS names and open ports. In the Files tab they find a transferred document, export it to a separate directory, and compute its SHA-256 (Secure Hash Algorithm 256-bit) value. They record the export and hash in the evidence log. The original capture is untouched.

## 2. Technical internals

### Architecture and processing path

NetworkMiner reads a capture and builds several indexed views from the same packets.

```mermaid
flowchart TD
  A["PCAP file"] --> B["Packet reader"]
  B --> C["Session reassembly"]
  C --> D["Host inventory builder"]
  C --> E["Protocol artefact parser"]
  E --> F["DNS names and parameters"]
  E --> G["HTTP and FTP file extraction"]
  E --> H["Clear-text credentials"]
  D --> I["Hosts tab"]
  F --> J["DNS tab"]
  G --> K["Files tab"]
  H --> L["Credentials tab"]
```

The diagram shows that one packet stream feeds multiple views. Session reassembly orders packets into conversations. A host inventory builder collects addresses, MAC (Media Access Control) addresses, and inferred operating systems. Protocol parsers produce DNS names, extracted files, and clear-text credentials. Each view is a derived representation of the same underlying bytes. An analyst must not treat two views as independent evidence; they are different presentations of one capture.

### Session reassembly and file extraction

NetworkMiner reassembles TCP streams using sequence numbers, in the same way as [[Network-Session-Reconstruction]]. It identifies protocols by port and by payload patterns. For HTTP (Hypertext Transfer Protocol) and FTP (File Transfer Protocol), it can locate the start and end of a transferred object and write the payload to disk. Reassembly can fail if packets were dropped during acquisition or if the capture begins mid-stream.

Extracted files are new evidence items. Their bytes come from the capture, but their file system metadata, such as creation time, is created at export time. An analyst must not confuse an export timestamp with a time when the file existed on a host. This distinction is a common source of error and is reinforced in [[File-Extraction-from-Captures]].

### Host inventory and fingerprinting

The host list is built from observed addresses, MAC addresses, and protocol behaviour. NetworkMiner may report an operating system guess based on TCP characteristics. Such a guess is an interpretation, not a direct observation. It must be reported as an inference with uncertainty, not as a fact.

Name information comes from DNS replies, NetBIOS (Network Basic Input/Output System) names, and other broadcasts. A name is evidence that a name was used on the network. It is not proof that the name was correct or that a particular person used it.

The distinction between observation and inference is easiest to see with MAC addresses. A MAC address observed in a frame is a direct observation. Saying that it belongs to a particular laptop requires an inventory record that maps the address to a device. Even then, addresses can be changed in software. An analyst should record the observed address, the source of any mapping, and the confidence in that mapping. This practice follows the general rule in [[Evidence-Reliability]] that a fact and its interpretation are written separately.

### Input formats and output artefacts

NetworkMiner reads PCAP files. Support for PCAPNG (PCAP Next Generation) should be confirmed against the installed version because it has changed over time. The tool can also capture live traffic on Windows in editions that include that feature, but forensic examination should use an acquired file.

Outputs are not a single log. They are the tabs and exported files produced during a session: host details, conversations, DNS entries, parameters, extracted files, and credentials. There is no standard machine-readable log format comparable to [[Zeek]] logs. This is one reason scripted reproducibility is weaker in NetworkMiner than in command-line tools.

## 3. Forensic analysis

### Observable evidence

NetworkMiner presents observations such as host addresses, MAC addresses, observed names, inferred ports, DNS queries, HTTP hosts and uniform resource identifiers, transferred files, and clear-text credentials. Each is a derived view of packet bytes.

A credential shown in the Credentials tab is an observation only when the protocol was unencrypted. For example, a plain FTP login carries the password in readable form. A TLS (Transport Layer Security) login does not. The absence of a credential in the tab does not prove that no login occurred. It may mean the session was encrypted. This point must be stated in any report that uses the credential view.

### Artifact creation and storage location

NetworkMiner writes exported files to a directory chosen by the analyst. The tool may also write its own configuration or recent-file records in the user profile. Exported files must go to a dedicated working directory, not to the evidence directory. Each exported file must be hashed and logged with the name of the capture and the stream it came from.

The tool does not modify the input capture when reading. The same evidence handling rules apply as for other tools: preserve the original, analyse a working copy, and record every derived output. See [[Evidence-Integrity]].

### Recovery method

To recover a file, the analyst selects it in the Files tab and exports it to the working directory. They then hash it, record the source stream, and examine it with appropriate tools. If the file is a document or image, standard file analysis applies. If it is an executable, analysis belongs in a dedicated malware workflow, not in the network note.

### Supported and unsupported conclusions

NetworkMiner can support statements about hosts and transfers observed in the capture. It can show that a file with a given hash was transferred between two addresses at a recorded time. It cannot prove who initiated the transfer. It cannot decrypt encrypted content. Its operating system guesses are interpretations with known uncertainty. Its host inventory is limited to hosts that actually transmitted packets during the window.

### Alternative explanations

An extracted file may be a legitimate update, a user action, or an attacker payload. A host with many open ports may be a server, a poorly configured workstation, or the result of a scan that generated replies. NetworkMiner reports the pattern. The analyst supplies alternative explanations and seeks disambiguating evidence from host logs, memory, or configuration records.

Consider a capture that contains a file named `report.docx` transferred over HTTP. NetworkMiner rebuilds the file and computes a hash. Three explanations fit: an employee downloaded a work document, a sync client refreshed a cached copy, or an attacker staged a payload with a harmless name. The hash, the destination address, and the time do not decide between them. The analyst would check the user's activity, the process that made the request, and the file's content. If those sources are unavailable, the report must state that the transfer is observed but its purpose is unknown.

### Reliability and correlation

Reliability depends on capture completeness and protocol support. A capture that starts after a stream began may produce a partial file. A protocol not recognised by the tool may yield no artifact. Correlation uses host address, file hash, and time. Timestamps from the capture must be normalised to UTC (Coordinated Universal Time) before merging with logs. [[Timestamp-Formats]] and [[Timezones]] cover the conversion rules.

## 4. Practical implementation

### Installation

Install the .NET runtime required by the installed version, then download NetworkMiner from the official Netresec site. The free edition is sufficient for offline analysis of captures. The Professional edition is commercial and must be licensed. Installation requires administrator privileges on Windows.

NetworkMiner is fundamentally a GUI application. There is no general documented batch command language comparable to TShark flags. To keep work reproducible, analysts should record the exact menu steps and combine them with scripted hashing and directory preparation. The commands below are illustrative and labelled `NOT_TESTED`.

### Command syntax and workflow controls

Because the tool is GUI-driven, the "commands" are menu actions. The main controls are:

- File > Open: select a PCAP file for analysis.
- Hosts tab: review the host inventory and select a host.
- Conversations tab: list sessions between endpoints.
- DNS tab: list names observed in DNS traffic.
- Files tab: list and export reconstructed files.
- Credentials tab: show clear-text credentials found in supported protocols.
- Parameters tab: show protocol parameters such as host headers and user agents.

A capture file can also be passed as an argument when launching the executable on many builds, for example:

```text
NetworkMiner.exe case01-working.pcap
```

This behaviour is version dependent. Confirm it in the installed build before relying on it. All such examples here are illustrative and not tested in this environment.

### Example 1: prepare a working directory

```powershell
New-Item -ItemType Directory -Force -Path "C:\cases\case01\derived\networkminer"
Get-FileHash -Algorithm SHA256 "C:\cases\case01\evidence\case01-working.pcap" | Format-List
```

Purpose: create a dedicated output directory and hash the working capture. Prerequisites: PowerShell on Windows. Expected output: a directory listing and a SHA-256 value with the file path. Interpretation: the hash establishes a baseline for the working copy. Errors: a path error means the directory structure is wrong. Limitations: hashing confirms integrity at this moment, not authenticity of acquisition.

### Example 2: export and hash an extracted file

```powershell
Get-ChildItem "C:\cases\case01\derived\networkminer" -File | ForEach-Object {
  Get-FileHash -Algorithm SHA256 $_.FullName | Select-Object Path, Hash
}
```

Purpose: hash every file exported from NetworkMiner. Expected output: a list of paths and hashes. Interpretation: each hash becomes a derived-evidence record. Limitations: the script hashes files present at run time; it does not prove they came from the capture. The analyst must record the export step separately.

### Example 3: convert a capture when needed

```bash
tshark -r case01-working.pcapng -w derived/case01-working.pcap
```

Purpose: create a PCAP copy from a PCAPNG file if the installed NetworkMiner version cannot read PCAPNG directly. Expected output: a new PCAP file with no terminal text. Interpretation: the new file is a derived copy and must be hashed. Limitations: conversion may drop PCAPNG metadata such as interface descriptions. Forensic relevance: keep the original PCAPNG as primary evidence.

### Reading the tabs as evidence

Each tab answers a different question, and the analyst should read them in a consistent order. The Hosts tab answers "who talked". The Conversations tab answers "who talked to whom and for how long". The DNS tab answers "which names were resolved". The Parameters tab answers "which headers and identifiers appeared". The Files tab answers "what moved". The Credentials tab answers "which clear-text logins appeared". Reading in this order builds context before the analyst reaches the most detailed artifacts.

A tab can be empty for benign reasons. An empty Credentials tab is expected on a capture of HTTPS traffic. An empty Files tab is expected when no supported transfer protocol was used. An empty DNS tab is expected when the capture window was too short to include a lookup. The analyst should record why a tab is empty rather than treating emptiness as a finding.

### Workflow summary

1. Hash the acquired capture and make a working copy.
2. Open the working copy in NetworkMiner from a dedicated output directory.
3. Review the host list and note addresses, names, and inferred systems.
4. Inspect DNS, Parameters, and Conversations tabs for leads.
5. Export relevant files into the derived directory.
6. Hash every export and record the menu steps used.
7. Verify important artifacts in Wireshark at packet level.

## 5. Advanced techniques

### Automation limits and workarounds

NetworkMiner does not provide a rich scripting interface. For repeatable bulk extraction, use [[TShark]] or a Python (a general-purpose programming language) script with a packet parsing library, and use NetworkMiner for visual confirmation. A practical pattern is to automate the first pass with command-line tools, then open the small derived capture in NetworkMiner to confirm host groupings and extracted files.

This division of labour also helps with documentation. A scripted first pass produces an exact command line that a reviewer can rerun. The visual pass in NetworkMiner produces screenshots or exported files that illustrate the result. Neither replaces the other. A finding should cite the reproducible command and the visual confirmation together, and it should name the tool version used for both. Version naming is important because host fingerprinting rules and supported protocols change between releases.

### Timelines and correlation

Host information from NetworkMiner can be joined with authentication logs and process logs. A DNS name observed for a host can be compared with a DNS log in [[DNS-Logs]]. A transferred file hash can be compared with file-system evidence in [[File-Signatures]]. All joins use address, hash, and time, with timestamps normalised first.

### Encrypted evidence

NetworkMiner shows metadata for encrypted sessions but not decrypted content. Its credential view only reveals credentials sent in clear text. An analyst must not conclude that no credentials were used because the tab is empty. [[Encrypted-Traffic-Analysis]] explains the general limits.

There is one narrow exception in a controlled laboratory setting. If the analyst owns the server and can supply its TLS private key or a session key log, decryption may be possible in a tool that supports it. NetworkMiner is not the usual choice for that task; Wireshark with key material is better documented. Outside a lab, key material is rarely available, and an attempt to obtain it from a production system would exceed the scope of a lawful examination. The correct report is a statement that content was unavailable.

### Large captures and performance

NetworkMiner is convenient for moderate captures. For very large files the GUI can be slow. Triage with [[Zeek]] logs or [[TShark]] statistics first, then carve a smaller working capture. Open that smaller file in NetworkMiner for host and file views.

### Anti-forensic indicators and limits

Fragmented traffic, unusual ports, and encryption reduce what NetworkMiner can extract. A file reassembled from a partial stream may be incomplete. An operating system guess may be wrong when a host uses non-default settings. Every such output must be labelled as an inference and checked against packet-level evidence.

> [!warning]+ Interpretation warning
>
> An operating system label or hostname in NetworkMiner is an inference from observed bytes. Do not present it as a proven fact. Report the observation and the uncertainty separately.

## References

- [NetworkMiner official page](https://www.netresec.com/?page=NetworkMiner) — Netresec. Accessed 2026-11-27.
- [Netresec documentation and blog](https://www.netresec.com/?page=Blog) — Netresec. Accessed 2026-11-27.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [tshark man page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation. Accessed 2026-11-27.
- [Zeek Documentation](https://docs.zeek.org/en/master/) — Zeek project. Accessed 2026-11-27.
- [RFC 5737: IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
