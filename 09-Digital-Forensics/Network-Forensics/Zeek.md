---
title: Zeek
aliases:
  - Zeek Network Security Monitor
  - Bro IDS historical name
tags:
  - digital-forensics
  - network-forensics
  - tool
  - network-security-monitor
type: tool
category: network-forensics
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Zeek

> [!info]+ Key idea
>
> Zeek is an event-driven network security monitor that turns packets into structured transaction logs. In forensics it provides a high-level summary of connections, DNS lookups, HTTP requests, and TLS handshakes, which makes long captures searchable without reading every packet.

## 1. Fundamentals

### Definition and purpose

Zeek is a passive network analysis framework. It reads traffic from a capture file or a live interface and generates detailed logs of network activity. The project began in the 1990s as Bro at the University of California, Berkeley. The name was changed to Zeek in 2018 to avoid confusion with a fictional character and to signal a mature project. Older documentation, scripts, and job postings still use the Bro name.

Zeek is not a signature-based intrusion detection system in the usual sense. A traditional intrusion detection system compares packets against attack signatures and produces alerts. Zeek instead reconstructs network transactions and writes logs. Detection logic can be added with scripts, but the primary output is a record of what happened. This distinction matters in forensics because logs can be revisited with new questions, while a signature alert only answers the question it was written for.

In digital forensics Zeek is used for triage and correlation. An analyst with a large capture can run Zeek once and then search the resulting connection and DNS logs for suspicious patterns. The logs are text files with a stable column layout, which makes them easy to parse with command-line tools or a spreadsheet. The underlying capture remains the primary evidence; the logs are derived evidence.

### Why it exists

Packet capture alone does not scale to human analysis. A busy network produces millions of packets per hour. Zeek converts those packets into one line per connection or transaction. A connection log line records addresses, ports, protocol, duration, and byte counts. That compression lets an analyst see the shape of an incident before drilling into individual packets with [[Wireshark]].

Zeek also preserves context across packets. It tracks TCP (Transmission Control Protocol) state, associates DNS (Domain Name System) queries with replies, and follows HTTP (Hypertext Transfer Protocol) transactions. This stateful view prevents common mistakes such as counting a retransmitted packet as a new request.

The project's long history is useful context for an analyst. Zeek grew out of research on network intrusion detection and has been deployed on real research and campus networks for decades. That heritage shows in its design: it favours explicit, inspectable logs over opaque alerts. When an analyst reads a Zeek log, the columns can be traced back to a script and an event. This transparency is valuable in forensics, where a finding must be explainable to a reviewer who was not present during the examination.

### Terminology defined at first use

- Event: a notification raised by Zeek when something meaningful occurs, such as a new connection or a DNS reply.
- Script: a file written in the Zeek scripting language that subscribes to events and writes logs or notices.
- Notice: a Zeek-generated alert for behaviour the scripts consider interesting.
- Log: a tab-separated text file with a header that names each column.
- Analyzer: a component that decodes one protocol and raises events.
- Cluster: a deployment where multiple Zeek worker processes analyse traffic under a manager.

### A simple example

An analyst runs Zeek against a prepared PCAP (Packet Capture) file in an isolated lab. Zeek writes several log files, including `conn.log` for connections and `dns.log` for name resolution. The analyst searches `dns.log` for a suspicious hostname, finds the timestamp and querying address, then opens the capture in Wireshark at that time to inspect the packets. The logs guide the analysis; the capture provides the proof.

## 2. Technical internals

### Architecture and processing path

Zeek processes packets through a pipeline of source, analysers, event engine, and log writers.

```mermaid
flowchart TD
  A["PCAP file or live interface"] --> B["Packet source"]
  B --> C["Link and IP analysers"]
  C --> D["Transport analysers"]
  D --> E["Application analysers"]
  E --> F["Event engine"]
  F --> G["Base and site scripts"]
  G --> H["Log writer"]
  H --> I["conn.log dns.log http.log ssl.log"]
  G --> J["notice.log"]
```

The diagram shows that packets pass through layered analysers. Each analyser raises events. Scripts subscribe to those events and decide what to record. The log writer formats records into tab-separated files. Notice that scripts sit between the event engine and the logs. This means the content of a log depends on which scripts are loaded. An analyst must record the script set used for a run, because a different set can produce different logs from the same capture.

### Event-driven model

An event is a typed message such as `new_connection`, `dns_request`, or `http_request`. Zeek's scripting language uses handler blocks that run when a matching event occurs. Base scripts handle common protocols and write the standard logs. Site scripts can add organisation-specific logic. Because scripts run on events, they can correlate information across packets and across protocols.

The scripting language has its own syntax and is not Python or C (a general-purpose compiled language). Analysts should not assume that a Python expression will work inside a Zeek script. Documentation should be consulted when writing custom logic.

Zeek also provides frameworks that extend the event model. The file analysis framework extracts files from protocols such as HTTP and passes them through analysers that can compute hashes or identify file types. The notice framework formats and filters alerts. The signature framework can match simple byte patterns inside connections. These frameworks are built on the same event engine, so a log entry and a notice can refer to the same underlying transaction. An analyst who understands this structure can trace a notice back to the connection that produced it instead of treating the notice as an isolated fact.

### Log structure and formats

Zeek logs are plain text with a header. Lines beginning with `#` are comments. The `#fields` line lists column names in order, and each following line contains tab-separated values. A separator value of `-` means the field was unset. Timestamps are recorded as floating-point epoch seconds by default.

Common logs include:

- `conn.log`: one row per TCP, UDP (User Datagram Protocol), or ICMP (Internet Control Message Protocol) connection.
- `dns.log`: DNS queries and replies.
- `http.log`: HTTP requests and responses with method, host, and uniform resource identifier.
- `ssl.log`: TLS (Transport Layer Security) handshake metadata.
- `files.log`: files seen in transfers with hashes when computed.
- `weird.log`: unusual protocol behaviour that the analysers could not parse cleanly.
- `notice.log`: events flagged by scripts.

### Input formats

Zeek reads PCAP files with the `-r` flag and live interfaces with the `-i` flag. It can read from a FIFO (named pipe) for integration with other tools. It does not natively read PCAPNG (PCAP Next Generation) in all builds, so an analyst may need to convert a PCAPNG capture to PCAP first. That conversion is a derived artifact and must be hashed. The format differences are described in [[PCAP-and-PCAPNG]].

## 3. Forensic analysis

### Observable evidence

Zeek logs record connections, transaction metadata, and derived values. Observations include source and destination addresses and ports, connection duration, bytes sent and received, DNS names, HTTP methods and hosts, TLS certificate subjects, and computed file hashes. Each log row is an observation produced by a script. The analyst records the row before interpreting it.

Zeek can also compute hashes of transferred files when file analysis is enabled. A hash in `files.log` is a derived value. A match against a known malicious hash is an interpretation supported by an external database. The limits of hash evidence are covered in [[Cryptographic-Hashing]] and [[Hash-Verification]].

### Artifact creation and storage location

Running Zeek writes log files to the current working directory unless an output directory is set. In a forensic workflow this is a risk: if the analyst runs Zeek from the evidence directory, derived logs are mixed with the original capture. The correct practice is to create a dedicated output directory and run Zeek there. All logs are derived evidence and must be hashed.

Zeek does not modify the input capture. It reads the file sequentially. Even so, the original should be stored read-only and a working copy used for processing.

### Recovery method

To recover evidence, the analyst searches the logs for a lead and then returns to the capture with a time-and-address filter. For example, a suspicious entry in `dns.log` gives a timestamp and source address. The analyst opens the capture in Wireshark and filters on that address and a narrow time window. The log provides the map; the packet provides the detail. This two-stage method is also used in [[Network-Session-Reconstruction]].

### Supported and unsupported conclusions

Zeek logs can support statements about transactions observed during the capture window. A connection row can show that two addresses exchanged a number of bytes over a stated interval. It cannot prove who controlled either address. It cannot show packets that were dropped before Zeek saw them. It cannot decrypt TLS payloads. Those limits belong in every report that uses Zeek output.

### Alternative explanations

A long connection with steady small transfers may be command-and-control beaconing, a streaming service, or a backup agent. A connection with no reply may be a scan, a firewall drop, or an unreachable service. Zeek records the pattern. The analyst lists alternative explanations and identifies what additional evidence would separate them. [[C2-Traffic-Analysis]] and [[Network-Anomaly-Detection]] explore these patterns in depth.

To illustrate, suppose `conn.log` shows a destination that receives short connections every five minutes from one internal host. Beaconing is one explanation. A monitoring agent polling a health endpoint is a second. A user with a sync tool is a third. The log alone cannot decide. The analyst would check the destination reputation from a trusted source, look at the process list from memory evidence in [[Process-Enumeration]], and search host logs for a scheduled task. If those checks are unavailable, the finding must say that the pattern is consistent with beaconing but not proven. Overstatement at this stage is one of the most common errors in network reports.

### Reliability and correlation

Zeek reliability depends on complete input and correct scripts. If the capture has gaps, connection durations and byte counts are wrong. If a custom script has a logic error, its notices are unreliable. Analysts should run Zeek with the standard base scripts first, verify the output against the capture, and only then add custom scripts.

A practical validation method is to run Zeek twice: once with the default scripts and once with the site scripts added, then compare the two sets of logs. Any new notice in the second run should be traced to the script that raised it. If a base log changes shape between runs, a site script has altered the field set, and any downstream query that assumes the old columns will fail. Recording both runs gives a reviewer a clear baseline and makes the effect of customisation visible.

Correlation with host logs uses address, port, and time keys. Timestamps from Zeek are epoch seconds and must be converted to the same timezone as other sources. [[Clock-Synchronization]] explains why the clock source matters before merging.

## 4. Practical implementation

### Installation

Zeek is available for Linux and macOS through package repositories and source builds. On Ubuntu or Debian a package may be available from the distribution or from the Zeek project repository.

```bash
sudo apt-get update
sudo apt-get install zeek
```

After installation, the binaries are usually under `/usr/bin` or a project-specific path such as `/opt/zeek/bin`. The analyst should confirm the path with `which zeek`. All commands below are illustrative and labelled `NOT_TESTED`; they were not executed in this environment.

### Command syntax and key options

The general form is:

```text
zeek [options] [site scripts] [input source]
```

Important options include:

- `-r FILE`: read packets from a PCAP file.
- `-i INTERFACE`: capture from a live interface.
- `-C`: ignore checksum errors, useful when capture offloading has produced bad checksums.
- `-f FILTER`: apply a BPF (Berkeley Packet Filter) read filter.
- `-b`: bypass load balancing for a single process run.
- `local`: load the site scripts from the local configuration.
- `--time INTERVAL`: rotate logs at a time interval during long runs.
- `-e SCRIPT`: execute an inline script expression for quick tests.

### Example 1: analyse a capture file

```bash
mkdir -p derived/zeek-out
cd derived/zeek-out
zeek -r ../../evidence/case01-working.pcap local
```

Purpose: process a working capture with base and site scripts and write logs to a derived directory. Prerequisites: Zeek installed and a working copy of the capture. Privileges: none for offline reading. Syntax: `-r` selects the input and `local` loads the site scripts. Expected output: several log files such as `conn.log`, `dns.log`, and `http.log`. Interpretation: each log is derived evidence and must be hashed. Errors: missing logs usually mean the protocol was absent or the script was not loaded. Limitations: checksum errors may suppress analysis unless `-C` is used. Forensic relevance: the logs provide a searchable map of the capture.

### Example 2: ignore bad checksums

```bash
zeek -C -r ../../evidence/case01-working.pcap local
```

Purpose: process a capture where hardware offloading has produced invalid checksums. The `-C` flag tells Zeek to ignore checksum validation. Expected output: the same logs as Example 1 but with more connections recorded. Interpretation: the added connections are real packets whose checksums were unreliable, not fabricated data. Limitations: ignoring checksums also accepts genuinely corrupt packets, so `weird.log` should be reviewed.

### Example 3: extract selected columns

```bash
zeek-cut ts id.orig_h id.orig_p id.resp_h id.resp_p < conn.log > conn-summary.tsv
```

Purpose: reduce `conn.log` to timestamp and address columns for a timeline. `zeek-cut` is a utility shipped with Zeek that selects named columns from a Zeek log. Expected output: a tab-separated file with five columns. Interpretation: the output is a derived artifact for correlation, not a replacement for the original log. Limitations: column names must match the `#fields` header exactly.

### Example 4: view a log safely

```bash
head -n 20 dns.log
```

Purpose: show the header and first rows of the DNS log. The `head` command prints the first lines of a file. Expected output: comment lines including `#fields`, followed by tab-separated rows. Interpretation: reading the header is essential before parsing, because column order can vary with loaded scripts. Limitations: this shows only a sample.

### Example 5: test a filter before a long run

```bash
zeek -r ../../evidence/case01-working.pcap -f "tcp port 443" -b
```

Purpose: confirm that a BPF read filter selects the intended traffic before committing to a full run. The `-f` flag applies the filter at the packet source and `-b` keeps processing in one process. Expected output: logs containing only connections on the selected port. Interpretation: a small first run prevents hours of wasted processing with a wrong filter. Limitations: the filter cannot select on application fields, and packets excluded here are absent from all logs. Forensic relevance: use this for scoping, but keep an unfiltered run when the capture is small enough.

### Workflow summary

1. Hash the acquired capture and create a working copy.
2. Run Zeek from a dedicated output directory with base scripts.
3. Verify that expected logs exist and read their `#fields` headers.
4. Search logs for leads and record the exact queries.
5. Return to the capture for packet-level verification.
6. Hash all logs and record the Zeek version and script set.

## 5. Advanced techniques

### Automation and cluster deployment

For continuous monitoring Zeek runs as a cluster with a manager, proxy, and worker nodes. Workers analyse traffic, the manager coordinates, and proxies share state. `zeekctl` is the deployment tool used to start and stop a cluster. In forensic exercises a single-process run with `-b` is simpler and easier to reproduce. Cluster output must be collected from every worker, because a transaction may be logged by only one of them.

### Timelines and correlation

Zeek timestamps are epoch seconds and can be converted to UTC (Coordinated Universal Time) for merging with [[Log-Formats]] sources. A typical correlation joins a connection in `conn.log` with a process execution record from [[Sysmon]] and a DNS lookup from `dns.log`. The join keys are time, address, and port. [[Event-Correlation]] describes the method in general terms.

### Encrypted evidence

Zeek records TLS metadata in `ssl.log`, including the server name indication when present and the certificate subject. It cannot read encrypted application data. An analyst can still identify a suspicious destination by certificate or by the pattern of connection sizes. Deeper limits are covered in [[Encrypted-Traffic-Analysis]].

### Large-scale processing

Zeek scales better than a graphical analyzer because it writes compact logs. For a multi-gigabyte capture, run Zeek once, index the logs, and query them. Use `-f` with a BPF filter to reduce the input when the question is narrow. Rotate logs with `--time` for long captures so that a single file does not become unmanageable.

### Anti-forensic indicators and limits

`weird.log` is a valuable source of anti-forensic leads. It records packets that the analysers found unusual, such as TCP flags that should not occur together. Such entries may indicate evasion, a non-standard implementation, or simple corruption. Zeek does not decide which. Custom scripts can raise notices for specific patterns, but every notice must be validated against the packets.

> [!note]+ Derived evidence rule
>
> Zeek logs are derived from a capture. Keep the capture as primary evidence, store logs in a separate directory, hash them, and record the version and script set used to produce them.

## References

- [Zeek Documentation](https://docs.zeek.org/en/master/) — Zeek project. Current documentation. Accessed 2026-11-27.
- [Zeek GitHub repository](https://github.com/zeek/zeek) — Zeek project. Accessed 2026-11-27.
- [Zeek Log Files documentation](https://docs.zeek.org/en/master/logs/index.html) — Zeek project. Accessed 2026-11-27.
- [Zeek Scripting documentation](https://docs.zeek.org/en/master/scripting/) — Zeek project. Accessed 2026-11-27.
- [Zeek Documentation: scripts and log processing](https://docs.zeek.org/en/master/) — Zeek project. Accessed 2026-11-27.
- [Zeek Cluster Architecture](https://docs.zeek.org/en/master/cluster/index.html) — Zeek project. Accessed 2026-11-27.
- [RFC 5737: IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
