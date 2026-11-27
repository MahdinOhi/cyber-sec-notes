---
title: TShark Tool
aliases:
  - TShark
  - tshark
tags:
  - digital-forensics
  - forensics-tools
  - network-forensics
  - command-line
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Network Tools
difficulty: intermediate
---

# TShark Tool

> [!info]+ Key idea
>
> TShark is the command-line counterpart of [[Wireshark-Tool]]. It uses the same protocol dissectors to read or capture packets and to emit structured fields, making it the preferred tool for scripted and repeatable network forensics.

This note follows five depth levels: fundamentals, technical internals, forensic analysis, practical implementation, and advanced usage. Outputs shown are illustrative. Code validation is NOT_TESTED because no commands were executed during writing.

> [!warning]+ Read-only analysis workflow
>
> Use `-r` to read a preserved capture and write derived output to a case directory. Live capture with `-i` changes the analyzer system and must be authorized and documented.

---

## 1. Fundamentals: definition, purpose, and terminology

### Tool overview

TShark is a terminal-based network protocol analyzer distributed with Wireshark. It captures traffic from interfaces or reads PCAP and PCAPNG files. It decodes protocols with the same dissectors as the graphical tool and can write selected fields in structured formats.

TShark is current and maintained by the Wireshark community. It is not a historical tool.

### Purpose and why it exists

Graphical analysis is excellent for exploration but poor for repeatability. TShark exists to make packet analysis scriptable. An examiner can record the exact command, run it on a preserved capture, and produce identical output.

Typical uses include:

- Counting packets and conversations in a capture.
- Extracting specific protocol fields into CSV or JSON-like output.
- Applying display filters in automated workflows.
- Capturing traffic to a file with a stop condition.
- Producing statistics for triage.

### Importance in cybersecurity

TShark is used in incident response pipelines and large-scale forensics. It bridges interactive analysis and automation. Because it shares dissectors with Wireshark, findings can be moved between the two tools.

### Supported operating systems

TShark runs wherever Wireshark runs, including Windows, Linux, and macOS. It uses Npcap on Windows and libpcap on other platforms.

### Supported evidence formats

TShark reads PCAP and PCAPNG files. It can write capture files in several formats using the `-F` option. It can read captures produced by [[tcpdump-Tool]], Wireshark, and other libpcap-compatible tools.

### Current status and licensing

TShark is current and free software under an open-source license. The Wireshark documentation is authoritative.

### Key terminology

- Read mode: analyzing an existing capture with `-r`.
- Capture mode: capturing live traffic with `-i`.
- Capture filter: a Berkeley Packet Filter expression applied before capture.
- Display filter: a Wireshark expression applied to packets after capture.
- Field extraction: selecting protocol fields with `-T fields` and `-e`.
- Two-pass analysis: a second pass that enables information derived from later packets.

---

## 2. Technical internals: architecture and data structures

### Processing architecture

TShark uses the same capture engine and dissector library as Wireshark. Packets are read from a file or interface, dissected into protocol layers, and filtered. Output is produced by a selected renderer.

```mermaid
flowchart TD
  A["PCAP or PCAPNG file"] --> B["Packet reader"]
  B --> C["Dissector chain"]
  C --> D["Display filter"]
  D --> E{"Output mode"}
  E -->|fields| F["Selected fields with -e"]
  E -->|summary| G["One line per packet"]
  E -->|verbose| H["Full protocol tree"]
  E -->|statistics| I["Statistics with -z"]
  F --> J["Case output directory"]
  G --> J
  H --> J
  I --> J
```

The diagram shows that filtering occurs after dissection. Output modes are alternatives. All derived output should go to a case directory rather than the evidence directory.

### Capture filters and display filters

Capture filters use Berkeley Packet Filter syntax and are passed with `-f`. Display filters use Wireshark syntax and are passed with `-Y`. A capture filter reduces what is written to disk. A display filter changes only what is shown or emitted.

### Field extraction

The `-T fields` option switches to field output. Each `-e` option names a field, such as `ip.src` or `http.host`. Fields are separated by a configurable separator. This mode is the basis of most automation.

### Two-pass analysis

The `-2` option performs two passes. The second pass can fill in information that depends on later packets. This improves some reassembly and conversation features at the cost of time.

---

## 3. Forensic analysis: evidence, artifacts, and interpretation

### Observable evidence

TShark produces packet summaries, selected fields, full protocol trees, and statistics. Each line or record is derived from packets in the capture.

### Recovery mechanisms

TShark itself does not carve files. It can export objects in some configurations and can feed other tools. For object extraction, [[Wireshark-Tool]] or [[NetworkMiner-Tool]] may be more convenient.

### Supported conclusions

Reasonable conclusions include:

- A capture contains a given number of packets matching a filter.
- A field has a given value in a given packet.
- A conversation exists between two endpoints.
- A statistic shows a count of a protocol or event type.

### Unsupported conclusions

TShark output alone does not prove:

- Who generated traffic.
- That a source address maps to a person without other records.
- That the capture is complete.
- That a timestamp reflects a user action time.

### Alternative explanations and reliability

Name resolution can alter displayed values. Use `-n` to disable name resolution when reproducibility matters. Packet loss and capture filters can omit relevant traffic. State these limits.

### Correlation

Compare TShark field output with [[Wireshark-Tool]] views. Correlate endpoints with logs in `08-Log-Analysis/` and with memory artifacts from [[Volatility-3-Tool]].

---

## 4. Practical implementation: installation, interface, and commands

### Installation and dependencies

Typical steps:

1. Install Wireshark, which includes TShark, from the official source or package manager.
2. Ensure Npcap or libpcap is installed for live capture.
3. Confirm the version with `tshark -v`.
4. Prepare a working copy of the capture.
5. Create a case output directory.

### Interface

TShark is command-line only. There is no interactive display. Output goes to standard output or to files through shell redirection.

### Command-line options

| Option | Purpose |
|---|---|
| `-r <file>` | Read a capture file |
| `-i <interface>` | Capture from an interface |
| `-f <filter>` | Apply a capture filter |
| `-Y <filter>` | Apply a display filter |
| `-T fields -e <field>` | Emit selected fields |
| `-w <file>` | Write captured packets to a file |
| `-c <count>` | Stop after a number of packets |
| `-a <condition>` | Set an automatic stop condition |
| `-F <format>` | Set the output file format |
| `-2` | Perform two-pass analysis |
| `-V` | Produce verbose protocol output |
| `-n` | Disable name resolution |
| `-q -z <stat>` | Produce statistics |
| `-t <format>` | Set timestamp display format |

Confirm options with `tshark -h` on the installed version.

### Practical example: extracting HTTP hosts

Objective: extract timestamps, source addresses, and HTTP host fields from a preserved capture.

Prerequisites: TShark installed, a working-copy capture, and a case output directory.

```bash
# Purpose: record the installed TShark version.
tshark -v

# Purpose: extract HTTP request fields from a capture.
# Install: part of the Wireshark package.
# Syntax: tshark -r <file> -Y <display filter> -T fields -e <fields>
tshark -r /evidence/capture_work.pcapng -n -Y "http.request" \
  -T fields -e frame.time_epoch -e ip.src -e http.host -e http.request.uri \
  > /cases/case001/http_hosts.tsv

# Purpose: count packets in the capture.
tshark -r /evidence/capture_work.pcapng -q -z io,phs
```

The first command records the version. The second writes a tab-separated table of HTTP request fields. The third prints a protocol hierarchy statistic. The capture is only read.

#### Example input

A PCAPNG capture containing several HTTP requests with host headers.

#### Expected output (illustrative, NOT_TESTED)

```text
1764201600.123456789  10.0.0.5  www.example.com  /index.html
1764201602.987654321  10.0.0.5  www.example.com  /logo.png
```

The values are illustrative. Epoch timestamps and addresses must never be copied into a real report as captured facts.

#### Output interpretation

Observation: two HTTP requests were extracted with fields. Interpretation: the capture contains requests for those hosts. Unsupported conclusion: a person visited those sites at the exact epoch times without clock verification.

#### Common errors

- Field not found: the field name differs in this version or the dissector did not parse the protocol.
- Empty output: the display filter matched no packets.
- Malformed separator: fields run together in the output file.
- Name resolution changes values: use `-n` for reproducibility.

#### Troubleshooting

Confirm the capture has packets with a simple `-r` count. Check field names in the display filter reference. Use `-V` on one packet to inspect available fields. Record the exact command in the case notes.

---

## 5. Advanced usage: automation, statistics, and correlation

### Scripted pipelines

TShark output can be piped into Python or shell scripts for aggregation. A typical pipeline extracts fields, groups by endpoint, and writes a lead list. Preserve the raw TShark output alongside the parsed report.

### Statistics for triage

Statistics such as protocol hierarchy, conversations, and endpoint counts help identify unusual traffic. Use them to focus deeper analysis. Statistics are observations, not proof of malicious intent.

### Large captures

Large captures benefit from two-pass analysis and careful filter design. Write derived output to fast storage. Split captures by time range when needed. Keep the original capture immutable.

### Decryption and encryption

TShark can use TLS keys in some configurations. Decrypted content is derived evidence. Consider the possibility of interception before attributing content to an application.

### Anti-forensic indicators

Gaps, truncated sessions, and inconsistent timestamps can indicate capture loss or manipulation. Benign explanations exist. State alternatives and correlate with other sources.

---

## Evidence-integrity considerations

- Preserve the original capture and analyze a working copy.
- Record evidence identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, transfer history, and examination history.
- Record the exact command line, including filters and field list.
- Keep the capture, derived tables, statistics, and reports separate.
- Use `-n` where reproducibility matters.
- A matching hash supports integrity. It does not establish authenticity.
- Do not claim that an address identifies a person without supporting context.

---

## Limitations

- Command output requires field-name knowledge.
- Missing dissectors limit protocol decoding.
- Encryption hides content without keys.
- Capture completeness depends on the capture method.
- Graphical reassembly is easier in Wireshark.
- Attribution remains limited by NAT and spoofing.

---

## Tool selection and comparative context

TShark is the scriptable member of the Wireshark family. It is not always the most efficient tool. Selection depends on whether the work needs repeatability, interactivity, or simple capture.

| Need | Better fit | Reason |
|---|---|---|
| Repeatable field extraction | TShark | Exact command line with structured output |
| Interactive exploration | [[Wireshark-Tool]] | Graphical views and filters |
| Minimal capture tool | [[tcpdump-Tool]] | Small footprint and BPF filters |
| Structured connection logs | [[Zeek-Tool]] | High-level event records |
| Signature alerts | [[Suricata-Tool]] | Rule-based detection |

TShark is strongest when the same operation must run on many captures. It shares dissectors with Wireshark, so a filter tested graphically can be moved to the command line. The main cost is that field names must be known.

A common mistake is relying on name resolution in output. Resolved names can come from the analyst's environment. Use `-n` when the output will be used as evidence.

Another mistake is assuming that an empty field means the protocol was absent. A field can be empty because a dissector did not parse the packet or because the field name changed in that version.

Licensing is not a constraint. TShark is free software.

---

## Additional worked example: building a conversation summary

Objective: produce a list of unique conversations from a preserved capture.

Prerequisites: TShark installed, a working-copy capture, and a case output directory.

```bash
# Purpose: write a tab-separated conversation table.
tshark -r /evidence/capture_work.pcapng -n -q -z conv,tcp \
  > /cases/case001/tcp_conversations.txt

# Purpose: extract unique source and destination pairs from IP headers.
tshark -r /evidence/capture_work.pcapng -n -T fields \
  -e ip.src -e ip.dst | sort -u > /cases/case001/ip_pairs.txt

# Purpose: count total packets as a sanity check.
tshark -r /evidence/capture_work.pcapng -q -z io,phs
```

The first command produces a conversation statistic. The second writes unique address pairs. The third provides a protocol hierarchy count. All three read the capture only.

#### Example input

A PCAPNG capture with several TCP conversations between internal hosts and external services.

#### Expected output (illustrative, NOT_TESTED)

```text
10.0.0.5:54321  <->  203.0.113.10:443   12 packets  1840 bytes
10.0.0.5:54322  <->  203.0.113.10:80     4 packets   620 bytes
```

These values are illustrative. Never report them as captured evidence.

#### Output interpretation

Observation: two conversations were listed with packet and byte counts. Interpretation: those flows appeared in the capture. Unsupported conclusion: the internal host initiated the connections or a person was involved.

#### Error handling

If the conversation list is empty, confirm the capture contains packets. If fields are missing, check the field names in the installed version. Record the exact command line in the case notes.

---

## Reporting and documentation checklist

Record the following for each TShark run.

- The capture path, size, and hash algorithm and value.
- The TShark version.
- The exact command line including filters and fields.
- Whether `-n` was used.
- Whether two-pass analysis was used.
- The output path and hash of derived files.
- Field names used and their source version.
- Cross-checks with [[Wireshark-Tool]].
- Separation of observation, interpretation, and assumption.

This checklist turns a command into a reproducible analytical step.

---

## Common workflow sequence

A TShark examination follows a short order. Verify the capture hash. Confirm the version. Run a simple packet count. Test the display filter interactively in [[Wireshark-Tool]] if needed. Run TShark with `-T fields`. Save output to a case directory. Hash the output. Correlate with other evidence. Report with limitations.

Testing filters graphically first reduces the chance of a silent empty result. A filter that shows packets in Wireshark should show packets in TShark when the same syntax is used.

---

## Extended discussion: designing reliable field extractions

A TShark command is a small program. Like any program, it must be designed and tested before its output is trusted. This section explains the habits that make field extraction reliable in forensic work.

Start with a question, not with a field list. Write down what the extraction must answer. For example: "Which internal hosts made HTTP requests to external addresses during the capture window?" That question determines the fields: source address, destination address, host header, and timestamp. A field list chosen without a question tends to include irrelevant columns and omit the one that matters.

Test the display filter on a small, known capture first. Use [[Wireshark-Tool]] to confirm that the filter selects the expected packets. Then run TShark with the same filter on the evidence copy. An empty result from a complex filter is ambiguous. It could mean the event was absent, the field name changed, or the syntax was wrong. Testing removes two of those possibilities.

Choose field names carefully. Field names are version-specific. `http.host` and `ip.src` are common, but a field can be renamed between releases. Inspect a single verbose packet with `-V` to confirm the field exists before building a large extraction. Record the TShark version with the command so that another examiner knows which field definitions applied.

Disable name resolution with `-n`. Resolved names can come from the analyst's DNS configuration or host file. They are not inherent properties of the capture. If a resolved name is useful as a lead, record it separately and verify it against authoritative records.

Keep raw output and parsed output separate. The TShark output file is derived evidence. A Python script that groups those rows produces further derived evidence. Both need hashes and both need to be preserved. If the script changes, the original TShark output still allows a new analysis.

Watch for reassembly effects. Two-pass analysis with `-2` can fill in information that depends on later packets. It is useful but changes results. Record whether it was used.

Finally, resist the temptation to treat counts as conclusions. A count of packets matching a filter is a count under that filter and capture conditions. It is not a count of events in the world. State the filter, capture scope, and version whenever a number appears in a report.

---

Output files from TShark are derived evidence. A table of HTTP hosts, a conversation statistic, and a JSON export each represent a particular filter and a particular version of the dissectors. Preserve the command line with the output. If an examiner changes a filter and reruns the command, keep both versions rather than overwriting the first.

When a finding will be cited in a report, confirm it at packet level. Use [[Wireshark-Tool]] to open the capture, apply the same display filter, and inspect one representative frame. This step catches cases where a field name changed or a dissector failed silently. It also gives the report a frame number that another examiner can locate quickly.

Finally, be careful with encodings. Field values can contain non-ASCII bytes. Shell redirection writes the terminal encoding, which may not be UTF-8. If a report quotes a value containing unusual characters, verify the bytes in the output file. Record the encoding used when reproducibility matters.

---

Two-pass analysis deserves another note. It can improve reassembly and conversation information, but it changes the output of some fields. Use it deliberately, record that it was used, and keep a single-pass output when comparing results across tools.

---

## Related notes

- [[Wireshark-Tool]] — graphical counterpart using the same dissectors.
- [[tcpdump-Tool]] — lightweight capture tool.
- [[Zeek-Tool]] — structured event logs from traffic.
- [[Suricata-Tool]] — signature-based detection.
- [[PCAP-and-PCAPNG]] — capture formats.
- [[Evidence-Integrity]] — governing rules for derived evidence.

For topics outside this domain, use path text: `01-Networking-Fundamentals/`, `03-Network-Security/`, `08-Log-Analysis/`.

---

## References

- [Wireshark](https://www.wireshark.org/) — Wireshark Foundation and community. Accessed 2026-11-27.
- [TShark manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark contributors. Accessed 2026-11-27.
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark contributors. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
