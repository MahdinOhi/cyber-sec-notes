---
title: Zeek Tool
aliases:
  - Zeek
  - Bro Network Security Monitor
tags:
  - digital-forensics
  - forensics-tools
  - network-forensics
  - event-analysis
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Network Tools
difficulty: advanced
---

# Zeek Tool

> [!info]+ Key idea
>
> Zeek, formerly named Bro, is a current open-source network security monitor that turns traffic into structured event logs such as `conn.log`, `dns.log`, and `http.log`. Its scripting language lets an examiner define exactly which events are recorded.

This note follows five depth levels: fundamentals, technical internals, forensic analysis, practical implementation, and advanced usage. Outputs shown are illustrative. Code validation is NOT_TESTED because no commands were executed during writing.

> [!warning+] Historical name
>
> Older documents and scripts use the name Bro. The project was renamed Zeek. Treat Bro references as historical and confirm that scripts are compatible with the current Zeek version.

---

## 1. Fundamentals: definition, purpose, and terminology

### Tool overview

Zeek is a passive network analysis framework. It reads packets from an interface or a capture file and generates detailed logs of network activity. It is not an intrusion detection system in the signature-matching sense, although it can detect and notice suspicious behavior through scripts.

Zeek is current and maintained. It evolved from the Bro project. The name change is important when reading older reports.

### Purpose and why it exists

Packet-by-packet analysis is tedious. Zeek exists to convert traffic into high-level records. A connection log describes every TCP, UDP, and ICMP flow. Protocol logs describe DNS queries, HTTP requests, TLS handshakes, and transferred files.

Typical uses include:

- Building connection inventories from a capture.
- Extracting DNS, HTTP, TLS, and file metadata.
- Generating notices for suspicious behavior.
- Correlating host activity across logs.
- Writing custom scripts for specific artifacts.

### Importance in cybersecurity

Zeek logs are compact and structured, which makes them useful for large-scale analysis and long-term retention. They are derived evidence and should be stored alongside the original PCAP.

### Supported operating systems

Zeek runs on Linux and macOS. It can analyze capture files produced on any platform. Deployment on sensors commonly uses Linux.

### Supported evidence formats

Zeek reads PCAP files and live interfaces through libpcap. It does not natively read PCAPNG in all versions. Convert a copy to PCAP if needed and document the conversion.

### Current status and licensing

Zeek is maintained open-source software. The official site and documentation are authoritative. It is not discontinued.

### Key terminology

- Event: a defined network occurrence, such as a new connection.
- Script: a file written in the Zeek scripting language that reacts to events.
- Log: a tab-separated output file with a defined set of fields.
- Notice: a script-generated indicator of suspicious or notable activity.
- Policy script: a script that controls what Zeek records or reports.
- `zeekctl`: a deployment tool for managing sensor clusters.

---

## 2. Technical internals: architecture and data structures

### Event-driven architecture

Zeek parses packets into protocol events. Scripts subscribe to events and write logs or notices. This design separates parsing from policy.

```mermaid
flowchart TD
  A["PCAP file or live interface"] --> B["Packet and protocol analyzers"]
  B --> C["Event engine"]
  C --> D["Base scripts"]
  C --> E["Custom scripts"]
  D --> F["Structured log files"]
  E --> F
  E --> G["Notice log"]
  F --> H["Analysis with zeek-cut or scripts"]
  G --> H
```

The diagram shows that logs are produced by scripts reacting to events. Changing scripts changes what is recorded. The original capture remains the primary evidence.

### Log files

Common logs include:

| Log | Purpose |
|---|---|
| `conn.log` | Connection metadata with addresses, ports, durations, and byte counts |
| `dns.log` | DNS queries and responses |
| `http.log` | HTTP requests and responses |
| `ssl.log` | TLS handshake metadata |
| `files.log` | File metadata and hashes where available |
| `notice.log` | Script-generated notices |
| `weird.log` | Protocol anomalies |

Log fields are tab-separated. Records have a timestamp field and a unique identifier that links logs.

### Scripting model

Zeek scripts define event handlers. They can enrich logs, generate notices, and export derived data. Scripts are derived tooling and must be validated on synthetic traffic before casework.

### Linking across logs

A connection identifier links records across logs. This lets an examiner trace a DNS query to a connection and to a file transfer. The linkage is a strong feature of Zeek's design.

---

## 3. Forensic analysis: evidence, artifacts, and interpretation

### Observable evidence

Zeek logs describe connections, protocol transactions, files, and notices. Each record is derived from packets in the capture. A notice is a script judgment, not proof of malicious activity.

### Recovery mechanisms

Zeek can extract transferred files to a directory when configured. Extracted files are derived evidence and must be hashed. For broader file carving use [[PhotoRec]] or [[Scalpel]] on disk images.

### Supported conclusions

Reasonable conclusions include:

- A connection with given endpoints and duration exists in the capture.
- A DNS query for a name was observed.
- An HTTP request with a given URI was observed.
- A file with given metadata was transferred.

### Unsupported conclusions

Zeek output alone does not prove:

- Who generated traffic.
- That a notice indicates malicious intent.
- That a captured session was complete.
- That a source address maps to a person.

### Alternative explanations and reliability

Notices can fire on benign behavior. Logs can be incomplete if packets were lost. Checksum handling affects analysis of corrupted captures. State alternatives.

### Correlation

Correlate Zeek logs with [[Wireshark-Tool]] for packet-level confirmation. Compare notices with [[Suricata-Tool]] alerts. Correlate hosts with logs in `08-Log-Analysis/` and memory artifacts in `06-Memory-Forensics/`.

---

## 4. Practical implementation: installation, interface, and commands

### Installation and dependencies

Typical steps:

1. Install Zeek from the official package repository or build from source.
2. Confirm the version.
3. Prepare a case directory for logs.
4. Confirm the capture file is PCAP and hash it.

Dependencies include libpcap and standard build tools. Package installation is preferred.

### Interface

Zeek runs from the command line. Logs are written to the current working directory unless configured otherwise. A deployment uses `zeekctl` to manage multiple processes.

### Command-line options

| Option | Purpose |
|---|---|
| `-r <file>` | Read packets from a PCAP file |
| `-i <iface>` | Capture from a live interface |
| `<scripts>` | Load policy scripts, such as `local` |
| `-C` | Ignore checksum errors |
| `-l <dir>` | Set the log output directory in supported versions |
| `--help` | Show help |

Confirm options with `zeek --help` on the installed version.

### Practical example: generating logs from a capture

Objective: process a preserved PCAP file into Zeek logs and inspect DNS activity.

Prerequisites: Zeek installed, a working-copy PCAP, and a case output directory.

```bash
# Purpose: record the Zeek version.
zeek --version

# Purpose: process a PCAP file with local policy scripts.
# Syntax: zeek -r <file> local
# Logs are written to the current directory by default.
mkdir -p /cases/case001/zeek
cd /cases/case001/zeek
zeek -r /evidence/capture_work.pcap local

# Purpose: view selected DNS fields with zeek-cut.
zeek-cut ts id.orig_h query < dns.log
```

The first command records the version. The second processes the capture and writes logs into the case directory. The third extracts fields from `dns.log`.

#### Example input

A PCAP file containing DNS queries and HTTP traffic.

#### Expected output (illustrative, NOT_TESTED)

```text
1764201600.123456  10.0.0.5  www.example.com
1764201601.456789  10.0.0.5  example.org
```

The timestamps and names are illustrative. Never report them as captured evidence.

#### Output interpretation

Observation: two DNS queries were logged. Interpretation: queries appeared in the capture. Unsupported conclusion: a person intentionally visited those domains.

#### Common errors

- No logs produced: the PCAP is empty or unsupported.
- Checksum errors: use `-C` on a copy after documenting the decision.
- Missing `dns.log`: no DNS traffic or the policy did not load.
- Log fields differ: Zeek version or scripts changed the field set.

#### Troubleshooting

Confirm the PCAP has packets with [[TShark-Tool]]. Run Zeek in a clean directory. Load the `local` script set explicitly. Record version and scripts used.

---

## 5. Advanced usage: custom scripts, clusters, and correlation

### Custom scripting

Scripts can add fields, generate notices, and extract files. Validate each script on synthetic traffic. Store scripts with the case record because they define how logs were produced.

### Deployment and clusters

`zeekctl` manages sensor deployments and clusters. A cluster can monitor multiple interfaces and centralize logs. Configuration must be documented because it defines what was observed.

### Large-scale analysis

Zeek logs are compact compared with PCAP. Retain both when possible. Use scripts and databases to query logs at scale. Preserve log hashes as derived evidence.

### Cross-source correlation

A connection identifier links Zeek logs. Combine with [[Suricata-Tool]] alerts and [[Wireshark-Tool]] packet views. Correlate host activity with logs in `08-Log-Analysis/`.

### Anti-forensic indicators

Protocol anomalies appear in `weird.log`. They can indicate malicious traffic, broken implementations, or capture artifacts. State alternatives and confirm at packet level.

---

## Evidence-integrity considerations

- Preserve the original capture and process a working copy.
- Record evidence identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, transfer history, and examination history.
- Record the Zeek version, loaded scripts, and options such as `-C`.
- Keep PCAP, logs, extracted files, and reports separate.
- Hash logs and extracted files as derived evidence.
- A matching hash supports integrity. It does not establish authenticity.
- Do not claim that a notice proves malicious intent or that an address identifies a person.

---

## Limitations

- PCAPNG support is limited in some versions.
- Logs are derived and depend on scripts.
- Encryption hides application content in many cases.
- Notices can produce false positives.
- Capture completeness limits all conclusions.
- Custom scripts require validation.

---

## Tool selection and comparative context

Zeek produces structured logs rather than packet summaries or signature alerts. That makes it a poor fit for some questions and an excellent fit for others.

| Need | Better fit | Reason |
|---|---|---|
| Structured connection and protocol logs | Zeek | Event-based logs with linked identifiers |
| Signature-based alerts | [[Suricata-Tool]] | Rule engine focused on detection |
| Packet-level detail | [[Wireshark-Tool]] | Full dissection and byte views |
| Host-centric artifacts | [[NetworkMiner-Tool]] | Files, hosts, and credentials |
| Scripted field extraction | [[TShark-Tool]] | Direct field output from PCAP |

Zeek is strongest when the question spans many connections. A connection log gives a compact inventory. Protocol logs add detail for DNS, HTTP, TLS, and files. The unique identifiers link the logs, so an examiner can move from a DNS query to a connection to a transferred file.

Licensing is not a constraint. Zeek is open source. The cost is a scripting language and a deployment model that takes time to learn.

A common mistake is treating a notice as a confirmed incident. Notices are script judgments. They can fire on benign behavior. Confirm at packet level before reporting.

Another mistake is discarding the PCAP after generating logs. Logs are derived. They reflect the scripts that produced them. The original capture allows new scripts and new questions later.

---

## Additional worked example: linking DNS to a connection

Objective: use a unique identifier to connect a DNS query record to a connection record.

Prerequisites: Zeek logs generated from a working-copy PCAP and a case output directory.

```bash
# Purpose: show DNS queries from the DNS log.
zeek-cut ts uid id.orig_h query < dns.log

# Purpose: find the connection with the same identifier.
zeek-cut ts uid id.orig_h id.resp_h id.resp_p < conn.log

# Purpose: preserve the logs with hashes as derived evidence.
sha256sum dns.log conn.log > /cases/case001/zeek_log_hashes.txt
```

The first command extracts DNS records. The second extracts connections. The third records hashes. The identifier field is the join key.

#### Example input

A Zeek output directory containing `dns.log` and `conn.log` for a capture with one DNS resolution.

#### Expected output (illustrative, NOT_TESTED)

```text
1764201600.123456  Cj3k2x1abc 10.0.0.5  www.example.com
1764201600.124001  Cj3k2x1abc 10.0.0.5  203.0.113.10  443
```

The identifier and addresses are illustrative. Never report them as captured evidence.

#### Output interpretation

Observation: the two logs share an identifier. Interpretation: Zeek linked the query and the connection. Unsupported conclusion: a person intentionally visited the site.

#### Error handling

If no matching identifier exists, the DNS resolution and connection may be in different capture segments. If logs are empty, confirm the PCAP and script set.

---

## Reporting and documentation checklist

Record the following for each Zeek run.

- The PCAP path, size, and hash.
- The Zeek version and platform.
- Every loaded policy script.
- Options such as `-C` and the reason for them.
- The output directory and log hashes.
- The identifiers cited in findings.
- The script or command used to parse logs.
- Cross-checks with [[Wireshark-Tool]] or [[Suricata-Tool]].
- Alternatives for every notice.
- Separation of observation, interpretation, and assumption.

---

## Extended discussion: why logs are not the capture

Zeek logs are a convenient summary, but they are not a replacement for the PCAP. A log records what the scripts chose to record. If a script did not parse a protocol, no field exists. If the capture missed packets, the log is incomplete. If a checksum was ignored, some anomalies disappear.

Keeping both files solves several problems. A new script can be run against the capture later. A disputed alert can be checked at packet level. A field that seems wrong can be traced to the bytes that produced it. The capture is the primary evidence; the logs are derived analysis.

Script changes matter as much as version changes. A local script that adds one field changes every log it touches. Store scripts with the case and record their hashes. An examiner who receives the logs without the scripts cannot know exactly how they were produced.

The same principle applies to notices. A notice is the output of logic written by a person. It reflects assumptions about what is suspicious. In a different environment, the same traffic may be normal. Report the observed traffic first, then the notice, then the interpretation.

---

## Extended discussion: reading Zeek log fields correctly

Zeek logs are tab-separated text. They look simple, but several fields need careful interpretation. Misreading them is a common source of incorrect conclusions.

Timestamps are usually epoch values with fractional seconds. They come from the capture, which in turn comes from the capturing host clock. Convert them with an explicit timezone and record that timezone in the report. Relative ordering is reliable within a capture. Absolute wall-clock meaning depends on the clock.

The unique identifier links records across logs. It is generated by Zeek, not by the network. It is useful for joining a DNS record to a connection and that connection to a file record. It does not identify a person or a persistent device across captures.

Addresses and ports describe endpoints as observed. NAT can change them. A response can come from a different address than the one in the request if a load balancer is involved. Where attribution matters, corroborate with logs in `08-Log-Analysis/` and with asset records.

The `weird.log` file records protocol anomalies. An anomaly can indicate malicious traffic, a nonstandard implementation, or a capture problem. Do not treat it as proof of an attack. Inspect the underlying frames in [[Wireshark-Tool]] before drawing a conclusion.

File records deserve special care. A file hash in `files.log` describes bytes that Zeek reconstructed from the stream. Missing packets can change those bytes. Compare the hash with an extracted copy and, where possible, with a disk file in [[Autopsy]].

Log fields can change between versions and with local scripts. Before citing a field, confirm its name in the installed version's documentation. Store the version and scripts with the case. A log without its generating configuration is only partially reproducible.

---

One more practical point concerns script output. A local script can enrich logs with fields that are not part of the default set. Those fields are only as trustworthy as the script that produced them. Store the script, its dependencies, and its version with the case. If a script queries an external source, record that source and the time of the query, because external data can change.

When logs are produced from live traffic, record the monitoring point and interface. A sensor on one segment sees a different picture from a sensor at the network edge. The same caveat applies to a capture file produced elsewhere. Zeek can only describe what it was given.

For teaching, Zeek is useful precisely because its logs force structured thinking. A learner must decide which event matters and which field supports it. That habit transfers to other forensic tools and to report writing.

---

Finally, treat logs as a team product. The parser, the scripts, the configuration, and the capture together produce the result. Any one of them can change the output. Keeping all four together is the difference between a reproducible analysis and a collection of unexplained files.

This is especially true when a case is reviewed by a second examiner. That person should be able to rebuild the logs from the preserved capture using the stored scripts and configuration. If they cannot, the logs are an assertion rather than a reproducible result. Record the version and file hashes so the comparison is unambiguous. A review that cannot reproduce the logs should be recorded as an open issue, not silently accepted.

---

## Related notes

- [[Suricata-Tool]] — signature-based detection on the same traffic.
- [[Wireshark-Tool]] — packet-level confirmation of Zeek events.
- [[TShark-Tool]] — field extraction from the original capture.
- [[tcpdump-Tool]] — capture generation.
- [[NetworkMiner-Tool]] — host-centric traffic analysis.
- [[Flow-Records]] — related summary evidence.
- [[Evidence-Integrity]] — governing rules for derived logs.

For topics outside this domain, use path text: `01-Networking-Fundamentals/`, `03-Network-Security/`, `08-Log-Analysis/`.

---

## References

- [Zeek](https://zeek.org/) — Zeek project. Accessed 2026-11-27.
- [Zeek Documentation](https://docs.zeek.org/) — Zeek contributors. Accessed 2026-11-27.
- [Wireshark](https://www.wireshark.org/) — Wireshark Foundation and community. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
