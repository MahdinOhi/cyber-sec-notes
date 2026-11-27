---
title: TShark
aliases:
  - tshark CLI
  - Terminal Wireshark
tags:
  - digital-forensics
  - network-forensics
  - tool
  - command-line
type: tool
category: network-forensics
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# TShark

> [!info]+ Key idea
>
> TShark is the command-line version of the Wireshark packet analyzer. It reads the same capture files with the same dissectors, but produces text, CSV (comma-separated values), JSON (JavaScript Object Notation), or new capture files, which makes it the preferred tool for repeatable and scriptable forensic analysis.

## 1. Fundamentals

### Definition and purpose

TShark is a terminal program that captures and decodes network traffic. The name is a contraction of "terminal Shark" and it is distributed with [[Wireshark]] by the Wireshark Foundation. It uses the same libpcap capture library and the same protocol dissectors as the graphical tool. The difference is the interface: instead of panes and mouse clicks, the analyst supplies arguments and receives text on standard output.

The purpose in forensics is repeatability. A graphical click sequence is hard to document exactly. A command line can be copied into a case note, rerun by a reviewer, and compared byte for byte with the original result. For that reason TShark is used for triage of large captures, extraction of selected fields, and generation of derived evidence files.

TShark first appeared as a separate tool in the early 2000s when the Ethereal project added terminal capture support. After the project was renamed Wireshark in 2006, TShark remained the command-line companion and has been developed alongside it ever since. Because it shares the dissector library, a protocol supported by Wireshark is normally supported by TShark at the same time. This shared codebase is the reason field names are identical in the two tools and why the display filter reference applies to both.

TShark is a reader in forensic workflows. It can capture live traffic, but investigators normally point it at an acquired file so that the examination is stable. A matching hash on a file confirms it has not changed since acquisition. It does not prove that the file was collected correctly. That distinction is explained in [[Hash-Verification]].

### Why it exists

Graphical analysis does not scale. An analyst faced with a 50 GB (gigabyte) capture cannot click through every packet. TShark solves this by letting the analyst ask a precise question, such as "list all DNS (Domain Name System) query names", and receive only the answer. It also enables automation. A script can run the same extraction across many captures and write one summary table.

### Terminology defined at first use

- Standard output: the stream of text a command writes to the terminal by default.
- Field: a named value decoded from a packet, such as `ip.src` for the source IP (Internet Protocol) address.
- Dissector: the component that converts raw protocol bytes into named fields.
- Display filter: a query that selects packets by decoded field values.
- Capture filter: a BPF (Berkeley Packet Filter) expression applied before packets are stored.
- Plain text output: readable rows where each packet is one line.

### A simple example

An analyst has a working copy of a prepared capture. They run TShark with a display filter for DNS and a field selector for the query name. The command prints one hostname per query. The analyst saves the result to a derived file in a separate directory and records the exact command in the case notes. The original capture is never modified.

## 2. Technical internals

### Architecture and processing path

TShark shares its decoding core with Wireshark. The processing path is linear and can be described as a pipeline.

```mermaid
flowchart TD
  A["Input file or live interface"] --> B["Capture reader"]
  B --> C["Frame and protocol dissectors"]
  C --> D["Display filter evaluation"]
  D --> E["Field extraction"]
  E --> F["Output formatter"]
  F --> G["Text, CSV, JSON or new capture"]
```

The diagram shows that input is read, dissected, filtered, and then formatted. The dissectors are identical to those in the graphical tool, so a field name that works in Wireshark also works in TShark. The output formatter decides how results appear. This separation matters because the same query can produce plain text for reading or JSON for a parser without changing what was selected.

### Input formats

TShark reads PCAP (Packet Capture) and PCAPNG (PCAP Next Generation) files, as described in [[PCAP-and-PCAPNG]]. It can read from a live network interface, from standard input, and from compressed files on some builds. It can also read from a FIFO (named pipe) which allows another process to feed packets into it.

When reading a file, TShark can apply a read filter with the `-R` flag in older versions. Current guidance is to use the display filter `-Y` instead, because `-R` behaviour changed across versions. The analyst should confirm the installed version before relying on a legacy flag. Version-sensitive flags are recorded as a known limitation.

### Dissectors and field names

Every decoded value has a field name. Examples include `frame.number`, `frame.time_epoch`, `ip.src`, `ip.dst`, `tcp.srcport`, `tcp.flags`, `dns.qry.name`, `http.request.method`, and `tls.handshake.type`. Field names are hierarchical and follow the protocol tree. The full list is published in the Wireshark display filter reference.

A field may occur more than once in a packet. For example, an HTTP (Hypertext Transfer Protocol) request can contain several header lines. TShark prints each occurrence on its own row when multiple `-e` flags are used. The analyst must understand this behaviour to avoid double-counting records in a summary.

### Output formats

TShark supports several output modes:

- Default text: one summary line per packet.
- `-V`: verbose output showing the full protocol tree.
- `-T fields -e FIELD`: selected fields separated by a chosen character.
- `-T json` or `-T ek`: structured output for machines and for Elasticsearch (a search and analytics engine).
- `-w FILE`: write the selected packets to a new capture file.
- `-z STAT`: produce statistics such as conversations, endpoints, or HTTP requests.

Each mode serves a different forensic purpose. Text is for reading. Fields and JSON are for parsing. The write mode creates a derived capture that must be hashed and logged. Statistics provide triage counts that must later be verified against the underlying packets.

The table below maps each output mode to a forensic use and a caution.

| Output mode | Forensic use | Caution |
|---|---|---|
| Default text | Quick reading of a small capture | One line per packet is hard to parse at scale |
| Verbose `-V` | Verifying one suspicious frame | Produces very large output |
| Fields `-T fields` | Building CSV tables of named values | Repeated fields create repeated rows |
| JSON `-T json` | Feeding a parser or a database | Field names may vary by version |
| Write `-w` | Carving a smaller working capture | The output is derived evidence |
| Statistics `-z` | Triage counts of conversations | Counts exclude packets dropped in acquisition |

## 3. Forensic analysis

### Observable evidence

TShark exposes the same observations as Wireshark: addresses, ports, timestamps, flags, protocol metadata, and clear-text payload text. It also exposes derived observations such as conversation counts, endpoint lists, and request counts through statistics options.

The analyst separates observation from interpretation. A line reading `192.0.2.10 -> 198.51.100.20 TCP 54321 > 443 [SYN]` is an observation. Saying that it represents the start of a web connection is an interpretation. Saying that a named person made the connection is an assumption unless supported by separate evidence. This discipline follows [[Scientific-Method-in-Digital-Investigations]].

### Artifact creation and storage location

TShark writes derived artifacts only where the analyst directs them. Text printed to the terminal is not automatically saved. Redirecting output with `>` creates a file in the current directory, which may be the evidence directory if the analyst is careless. The correct practice is to run from a dedicated working directory and write all derived output there.

TShark may write a preferences file in the user profile. It does not alter the input capture when reading. The `-w` flag creates a new file; it never rewrites the input. Even so, the analyst should mount the evidence read-only and keep the original separate from the working copy, as required by [[Original-vs-Forensic-Image-vs-Working-Copy]].

### Recovery method

To recover evidence, the analyst selects packets with a display filter and extracts fields with `-e`. For example, a DNS query name can be recovered from `dns.qry.name`. A transferred file can be recovered with the export objects options in Wireshark or by carving from a follow-stream export. All recovered material is derived evidence and must be hashed.

### Supported and unsupported conclusions

TShark can support statements about the packets present in the file and the values decoded from them. It cannot prove that the file contains every packet that crossed the network, because drops may have occurred during acquisition. It cannot attribute traffic to a user. It cannot read encrypted application content without keys. Encrypted analysis limits are covered in [[Encrypted-Traffic-Analysis]].

### Alternative explanations

Repeated identical queries may indicate malware beaconing, a misconfigured client retrying, or a monitoring tool polling a service. A high count of reset flags may indicate scanning, service refusal, or a load balancer. TShark provides the counts; the analyst supplies the alternative explanations and the tests that would separate them.

Consider a capture with ten thousand DNS queries for one hostname at intervals of exactly sixty seconds. One explanation is automated beaconing by malware. A second is a monitoring agent checking service availability. A third is a misconfigured application retry loop. To separate them the analyst would look at the query content, the process responsible on the host, and any related connections. Those checks require sources beyond the capture. TShark alone cannot choose between the explanations, and a finding that claims beaconing without those checks would overstate the evidence.

Another common case is a large transfer to an unfamiliar address. It may be legitimate backup traffic, an approved file upload, or data exfiltration. TShark can report the byte count and the destination. It cannot report the user's intent or whether the destination was authorised. Policy records and endpoint evidence are needed. This limitation is examined in [[Data-Exfiltration-Indicators]].

### Reliability and correlation

TShark output is only as reliable as the dissectors and the capture. Malformed packets can produce partial fields. Time values depend on the capture clock and the display timezone. Before correlating with logs, the analyst converts all timestamps to UTC and documents clock sources. [[Clock-Synchronization]] explains why this step is essential.

## 4. Practical implementation

### Installation

TShark is included with Wireshark on all major platforms. On Ubuntu or Debian:

```bash
sudo apt-get update
sudo apt-get install tshark
```

On Windows, the Wireshark installer includes TShark. On macOS, the Wireshark application bundle includes it as well. No additional package is normally required. All commands below are illustrative and labelled `NOT_TESTED`; they were not executed on a live host in this environment.

### Command syntax and key options

The general form is:

```text
tshark [global options] [input options] [display filter] [output options]
```

Important options include:

- `-r FILE`: read packets from FILE instead of a live interface.
- `-i INTERFACE`: capture from a named interface.
- `-f FILTER`: apply a BPF capture filter.
- `-Y FILTER`: apply a Wireshark display filter after reading.
- `-T fields -e FIELD`: output selected fields.
- `-E separator=,`: set the field separator for fields output.
- `-c COUNT`: stop after COUNT packets.
- `-w FILE`: write selected packets to FILE.
- `-z STAT`: produce a statistics report.
- `-n`: disable name resolution, which avoids DNS lookups that could leak information or alter timing.
- `-V`: produce verbose protocol tree output.

### Example 1: list DNS query names

```bash
tshark -r case01-working.pcapng -Y "dns.qry.name" -T fields -e frame.time_epoch -e ip.src -e dns.qry.name -E separator=, > derived/dns-queries.csv
```

Purpose: extract a timestamp, the querying address, and the queried name for every DNS query. Prerequisites: TShark installed and a working capture named `case01-working.pcapng`. Privileges: none are needed for offline reading. Syntax: `-r` selects the input, `-Y` selects query packets, `-T fields -e` names three fields, and `-E` sets a comma separator. Expected output: rows such as `1764234000.123,192.0.2.10,example.com`, where the first value is an epoch timestamp. Interpretation: each row is one observation of a query. Errors: an empty result usually means the filter matched nothing or the capture contains no DNS. Limitations: `-n` is not used here, so name resolution may add noise; add it when strict behaviour is required. Forensic relevance: the derived CSV is a new artifact that must be hashed and logged.

### Example 2: count conversations

```bash
tshark -r case01-working.pcapng -q -z conv,tcp
```

Purpose: produce a table of TCP (Transmission Control Protocol) conversations with packet and byte counts. The `-q` flag suppresses the per-packet line output so only statistics are shown. `-z conv,tcp` requests the TCP conversation report. Expected output: a table with address and port pairs for both directions, frames, bytes, and duration. Interpretation: high byte counts identify candidates for file transfer or exfiltration. Errors: an empty table means no TCP packets were present. Limitations: counts reflect only captured packets, so dropped packets distort the totals.

### Example 3: carve a time window

```bash
tshark -r case01-working.pcapng -Y "frame.time >= \"2026-11-27 10:00:00\" && frame.time <= \"2026-11-27 10:05:00\"" -w derived/window-1000-1005.pcapng
```

Purpose: write a smaller derived capture covering five minutes. The `-Y` filter uses quoted local-time strings and the logical AND operator `&&`. Expected output: no terminal text on success, and a new file under `derived/`. Interpretation: the new file is derived evidence, not the original. Errors: if no frames match, the output file may be empty or absent. Limitations: the time strings are interpreted in the capture's timezone setting, so the timezone must be recorded.

### Example 4: verbose output for one frame

```bash
tshark -r case01-working.pcapng -Y "frame.number == 42" -V -n
```

Purpose: show the full protocol tree for frame 42 without name resolution. Expected output: an indented tree with each decoded layer and field. Interpretation: use this to verify a suspicious dissector result. Limitations: verbose output is large and should be redirected to a file if kept.

### Example 5: HTTP request summary

```bash
tshark -r case01-working.pcapng -q -z http,stat -n
```

Purpose: list HTTP requests found in the capture with method, host, and request uniform resource identifier. The `-q` flag suppresses per-packet lines and `-z http,stat` requests the HTTP statistics report. Privileges: none for offline reading. Expected output: a short table of request lines. Interpretation: unusual methods or long uniform resource identifiers are leads for further analysis, not proof of an attack. Errors: an empty table means no HTTP requests were decoded; encrypted traffic will not appear. Limitations: the report reflects only clear-text HTTP and only captured packets. Forensic relevance: the summary guides where to apply deeper extraction with Wireshark or field selection.

### Workflow summary

1. Hash the acquired file and make a working copy.
2. Confirm the file type and time range with `capinfos` or the capture file information tool.
3. Run broad statistics with `-z` to map traffic.
4. Apply targeted display filters and extract fields.
5. Save derived outputs to a separate directory.
6. Hash every derived file and record the exact command used.

## 5. Advanced techniques

### Automation and orchestration

TShark is well suited to scripting. A Bash (Bourne Again Shell) loop can run the same field extraction across many files and append results to one manifest. A Python script can call TShark with the subprocess module and parse JSON output. When automating, record the TShark version in the script output, because field names and output formats can change between releases.

### Timelines and cross-source correlation

Epoch timestamps from TShark can be merged with file-system and log timestamps. Convert all values to UTC before sorting. Use a common key such as source address or session identifier. [[Network-Timeline-Analysis]] and [[Timeline-Reconstruction-Logs]] describe the correlation method in more detail.

### Large-scale processing

For very large captures, use `-c` to sample, `-Y` to reduce early, and statistics to triage before extracting. Consider converting to flow records with [[Zeek]] for long time ranges, then returning to TShark for the small window of interest. Write derived captures rather than repeatedly scanning the full file.

### Encrypted traffic and metadata

TShark exposes TLS (Transport Layer Security) handshake fields such as `tls.handshake.type` and `tls.handshake.extensions_server_name`. The server name indication may reveal a requested hostname even when the payload is encrypted. This is metadata, not content, and must be reported as such. Session-key decryption is possible in a controlled lab but not against ordinary evidence.

### Anti-forensic indicators and limits

TShark cannot detect every evasion. Fragmented packets, tunnelling, and padding can hide intent. Dissectors may fail on deliberately malformed traffic. Statistics can be skewed by capture drops. The analyst must validate any statistic against raw frames and state the capture limitations in the report.

A further limitation is name resolution. By default TShark may try to resolve addresses to names, which can generate DNS queries from the analyst's machine and contaminate a laboratory network. The `-n` flag prevents this. On an isolated lab this risk is small, but on a shared network the analyst should always use `-n` to keep the examination passive. This is one of the practical reasons forensic tools are run on isolated segments, as described in [[Network-Forensic-Limitations]].

Version drift is the final concern. A field name that exists in one release may be renamed in another, and the JSON output structure can change. A command that worked in an earlier case may fail silently in a later one if the reviewer does not check the version. Recording `tshark -v` output alongside each command removes this ambiguity.

> [!important]+ Command discipline
>
> Always record the exact TShark command and version in the case notes. An extraction that cannot be reproduced by a reviewer is not a reliable finding.

## References

- [tshark man page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation. Current documentation. Accessed 2026-11-27.
- [Wireshark User Guide, Command Line section](https://www.wireshark.org/docs/wsug_html_chunked/AppToolstshark.html) — Wireshark Foundation. Accessed 2026-11-27.
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Foundation. Accessed 2026-11-27.
- [Wireshark Wiki: DisplayFilters](https://wiki.wireshark.org/DisplayFilters) — Wireshark community. Accessed 2026-11-27.
- [Wireshark Wiki: Statistics](https://wiki.wireshark.org/Statistics) — Wireshark community. Accessed 2026-11-27.
- [capinfos man page](https://www.wireshark.org/docs/man-pages/capinfos.html) — Wireshark Foundation. Accessed 2026-11-27.
- [Wireshark Downloads](https://www.wireshark.org/download.html) — Wireshark Foundation. Accessed 2026-11-27.
- [RFC 5737: IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
