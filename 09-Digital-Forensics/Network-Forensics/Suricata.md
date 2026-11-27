---
title: Suricata
aliases:
  - Suricata IDS
  - Suricata network detection engine
tags:
  - digital-forensics
  - network-forensics
  - tool
  - intrusion-detection
type: tool
category: network-forensics
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Suricata

> [!info]+ Key idea
>
> Suricata is a multithreaded network detection engine that applies rules to traffic and writes structured alerts and metadata. In forensics it is used on working copies of captures to generate leads, which the analyst then verifies against packets before writing any finding.

## 1. Fundamentals

### Definition and purpose

Suricata is an open-source network security monitoring tool maintained by the Open Information Security Foundation (OISF). It can run as an intrusion detection system, an intrusion prevention system, or a network security monitoring engine. It reads packets from a live interface or a saved capture, applies a rule set, and produces alerts and protocol metadata.

The rule language is compatible with Snort (a older open-source intrusion detection system) rules. A rule describes a pattern to match, such as a protocol, an address range, a port, and a byte string. When traffic matches, Suricata emits an event. The software is multithreaded, so it can process high-speed links by distributing work across processor cores.

In digital forensics Suricata is a lead generator, not a truth machine. An alert says that a rule matched. It does not prove that an attack succeeded, that the traffic was malicious, or that a person was involved. The analyst records the alert, verifies it against the underlying packets in [[Wireshark]], and only then writes an observation. This discipline is consistent with [[Forensic-Hypothesis-Development]].

### Why it exists

An analyst cannot watch every packet on a busy network. Automated detection narrows the search. Suricata also writes metadata events such as DNS (Domain Name System) lookups, HTTP (Hypertext Transfer Protocol) requests, and TLS (Transport Layer Security) handshakes even when no rule fires. That metadata is often more useful in forensics than the alerts, because it describes normal and suspicious activity alike.

The structured output is a further advantage. Suricata writes EVE (Extensible Event Format) JSON (JavaScript Object Notation), which can be indexed and queried. A reviewer can reproduce a query against the same file and get the same events, provided the rule set and configuration are the same.

The project began around 2010 as an alternative to older single-threaded engines. Its multithreaded design and its support for several capture methods reflect that origin. For an analyst the important consequence is speed, not history: a capture that would take hours to process with a simple script can often be handled in minutes. Speed changes the workflow. It becomes practical to run detection on a whole capture, then refine the question, rather than guessing a narrow window in advance.

### Terminology defined at first use

- Rule: a text statement describing traffic to match and what to do when it matches.
- Alert: an event produced when traffic matches a rule.
- EVE: the JSON event output format used by Suricata.
- Signature identifier (SID): a numeric identifier for a rule.
- Rule set: the collection of rules loaded for a run.
- IDS (intrusion detection system): a mode that observes and alerts without blocking traffic.
- IPS (intrusion prevention system): a mode that can block traffic, used only on authorised networks.

### A simple example

An analyst runs Suricata against a prepared PCAP (Packet Capture) file using a documented open rule set. Suricata writes `eve.json` and `fast.log`. The analyst reads the alerts, selects one, finds the matching packet in Wireshark, and confirms what the traffic actually contained. The alert is a lead; the packet is the evidence.

## 2. Technical internals

### Architecture and processing path

Suricata processes packets through captures, decoders, detection, and output modules.

```mermaid
flowchart TD
  A["PCAP file or live interface"] --> B["Packet capture module"]
  B --> C["Protocol decoders"]
  C --> D["Flow and stream engine"]
  D --> E["Rule detection engine"]
  E --> F["Alert output"]
  C --> G["Metadata loggers"]
  G --> H["EVE JSON events"]
  F --> H
  H --> I["eve.json and fast.log"]
```

The diagram shows that capture input is decoded, flows are tracked, and rules are evaluated. Two output paths exist: alerts from the detection engine and metadata from protocol loggers. Both are written into the EVE file. This means an analyst querying EVE sees alerts and neutral metadata together. The rule engine is only one source of events.

### Rule structure and detection

A rule has a header and options. The header states the action, protocol, source and destination addresses, ports, and direction. The options are enclosed in parentheses and include a message, match conditions, a signature identifier, and a revision.

```text
alert tcp any any -> any any (msg:"LAB test rule"; content:"lab.example"; nocase; sid:1000001; rev:1;)
```

This rule generates an alert for any TCP (Transmission Control Protocol) packet containing the text `lab.example`. The `nocase` option makes the match case insensitive. The `sid` is a unique identifier and `rev` is the rule revision. This is a laboratory example only. It must not be used to monitor networks without permission.

Detection uses several engines. Fast pattern matching selects candidate rules by a distinctive string. Content matching checks byte sequences. Byte-jump and byte-test options inspect numeric fields. Flow options restrict rules to a direction or connection state. An analyst who writes a custom rule should validate it against a synthetic capture before trusting an alert.

A rule can also reference a flow bit, which is a label set by one rule and tested by another. Flow bits let a rule set describe a sequence, such as a request followed by a response. In forensics this matters because a single alert may represent only part of a transaction. When reporting an alert based on a flow bit, the analyst should check whether the companion event is present. A missing companion may mean the session was incomplete rather than that the activity was benign.

### Input formats and capture modules

Suricata reads PCAP files and live interfaces. On Linux it supports capture methods such as AF_PACKET (a kernel packet socket interface) and, with additional setup, PF_RING or DPDK (high-speed packet processing frameworks). On Windows it can use Npcap. It does not natively read PCAPNG (PCAP Next Generation) in all builds, so conversion may be needed. That conversion creates a derived file that must be hashed.

### Output formats

Outputs are configured in `suricata.yaml`. Common files include:

- `eve.json`: structured events including alerts, flows, DNS, HTTP, TLS, files, and statistics.
- `fast.log`: one line per alert, intended for quick reading.
- `stats.log`: processing statistics such as packet and drop counts.
- `suricata.log`: engine start-up and runtime messages.

The EVE file is the primary forensic output because it is structured and queryable. The analyst should record which event types were enabled, because a disabled logger produces no events for that protocol.

## 3. Forensic analysis

### Observable evidence

Suricata observations include alerts with rule identifiers, flow records with byte counts and durations, DNS names, HTTP hosts and uniform resource identifiers, TLS certificate details, file metadata, and engine statistics. Each event is produced by a rule or a logger. The analyst records the event before interpreting it.

A rule identifier is a strong lead only if the rule is understood. The same identifier may indicate a benign protocol pattern in one environment and an attack in another. The analyst should read the rule text and its revision, not just the alert message.

### Artifact creation and storage location

Suricata writes all outputs to a chosen log directory. If the analyst runs it from the evidence directory, derived files mix with primary evidence. The correct practice is to set `-l` to a dedicated derived directory. Every output file must be hashed and logged. Suricata does not modify the input capture.

The rule set and configuration file are also evidence of the analysis method. The analyst should preserve a copy of the exact rule files and configuration used for the run, or at least record their versions and checksums. Without them, a reviewer cannot reproduce the alerts.

### Recovery method

To recover evidence behind an alert, the analyst reads the flow identifier and packet timestamp from EVE, then opens the capture in Wireshark with a filter on those addresses and a narrow time window. The alert provides a pointer. The packet provides the observation. This two-stage pattern appears in [[Network-Intrusion-Investigation]].

### Supported and unsupported conclusions

Suricata can support statements about which rules matched and what metadata was observed in the capture. It cannot prove that an attack succeeded. It cannot prove intent. It cannot see packets that were dropped before processing. It cannot decrypt encrypted payloads, so rules that depend on content will not match inside TLS. These limits must be written into the report.

### Alternative explanations

An alert for a suspicious user agent may be a real tool, a browser extension, or a custom application. An alert for a known malicious address may be a false positive from a shared hosting provider. Suricata reports the match. The analyst lists alternative explanations and checks the packets, the destination reputation from a trusted source, and host evidence.

False positives are common enough that they must be expected. A rule that matches a generic string will fire on legitimate traffic that happens to contain it. A rule that matches an address associated with malware will fire on a connection to a reused internet protocol address. A rule that was accurate when written may become noisy after a software update changes normal traffic. None of these cases means the rule is useless; they mean the alert needs verification. The verification step is not optional in a forensic report.

### Reliability and correlation

Reliability depends on three inputs: complete traffic, a validated rule set, and correct configuration. If `stats.log` reports dropped packets, the run is incomplete. If rules are outdated, new threats are missed. If a protocol logger is disabled, no metadata is produced for it. Correlation with [[Zeek]] logs and host logs uses address, port, and time keys after timezone normalisation. When an alert and a Zeek connection disagree on byte counts, the discrepancy usually comes from different observation points or from packets dropped by one of the tools. Record the discrepancy and check both counters before choosing which source to trust.

## 4. Practical implementation

### Installation

Suricata is available in many Linux distributions and from the official project. On Ubuntu or Debian:

```bash
sudo apt-get update
sudo apt-get install suricata
```

Rule sets are obtained separately. The Emerging Threats Open rules are a commonly cited free set, and commercial sets are available. Any rule set must be checked against its licence before use. Licence terms can change, so verify them at the source rather than relying on an old note. Installation and live capture require administrative privileges; offline PCAP analysis does not. All commands below are illustrative and labelled `NOT_TESTED`.

### Command syntax and options

The general form is:

```text
suricata [options] -c CONFIG -r PCAP
```

Important options include:

- `-c FILE`: specify the configuration file, usually `suricata.yaml`.
- `-r FILE`: read packets from a PCAP file.
- `-i INTERFACE`: capture from a live interface.
- `-l DIR`: write logs to DIR.
- `-s FILE`: load an additional rule file.
- `-S FILE`: use only the named rule file, excluding configured defaults.
- `-T`: test the configuration and exit without processing traffic.
- `-V`: print the version and exit.
- `-v`: increase verbosity during startup.

### Example 1: verify configuration

```bash
suricata -T -c /etc/suricata/suricata.yaml -v
```

Purpose: check that the configuration and rule files load without errors. Expected output: a series of startup lines ending with a configuration test success message. Interpretation: a successful test does not validate rule logic, only syntax. Errors: missing rule files or invalid YAML (a configuration format) cause failure. Limitations: the test does not process packets.

### Example 2: analyse a capture file

```bash
mkdir -p derived/suricata-out
suricata -c /etc/suricata/suricata.yaml -l derived/suricata-out -r evidence/case01-working.pcap
```

Purpose: process a working capture and write derived logs. Privileges: none for offline reading. Expected output: files such as `eve.json`, `fast.log`, and `stats.log` in the output directory. Interpretation: every file is derived evidence and must be hashed. Errors: an empty `fast.log` means no rules matched; check EVE for metadata. Limitations: encrypted payloads produce no content matches. Forensic relevance: the run creates a reproducible lead set.

### Example 3: use a specific laboratory rule file

```bash
suricata -c /etc/suricata/suricata.yaml -S derived/lab-rules.rules -l derived/suricata-out -r evidence/case01-working.pcap
```

Purpose: run only the rules in a named file. The `-S` flag excludes configured rule files, which makes the result easier to interpret. Expected output: alerts only from the laboratory rule set. Interpretation: a clean result helps validate a custom rule. Limitations: metadata loggers still produce events. Forensic relevance: use this for testing rules against a synthetic capture, not as a complete analysis.

### Example 4: query EVE JSON

```bash
jq -c 'select(.event_type=="alert") | {timestamp, src_ip, dest_ip, alert}' derived/suricata-out/eve.json
```

Purpose: print alert events from the EVE file in a compact form. `jq` is a command-line JSON processor. Expected output: one JSON object per alert with timestamp, addresses, and alert details. Interpretation: each object is a lead. Errors: an empty result means no alerts. Limitations: the field names depend on the Suricata version. Forensic relevance: redirect selected events to a derived file and hash it.

### Example 5: check for dropped packets

```bash
grep -i drop derived/suricata-out/stats.log
```

Purpose: look for packet drop counts in the statistics log. Expected output: counter lines showing dropped packets. Interpretation: a nonzero drop count means the analysis is incomplete and conclusions must be qualified. Limitations: the counter reflects the processing engine, not losses during the original acquisition.

### Example 6: list loaded rules

```bash
grep -c '^alert' /etc/suricata/rules/lab-rules.rules
```

Purpose: count the alert rules in a rule file. Expected output: a single number. Interpretation: the count is part of the method record, since the number of active rules affects which alerts are possible. Errors: a zero count means the file is empty or uses a different action keyword. Limitations: the count includes disabled rules unless they are commented out. Forensic relevance: record the count together with the file hash.

### Workflow summary

1. Hash the acquired capture and make a working copy.
2. Record the Suricata version, configuration, and rule set versions.
3. Test the configuration with `-T`.
4. Run Suricata on the working copy with `-l` pointing to a derived directory.
5. Review `stats.log` for drops and rule load errors.
6. Query EVE for alerts and metadata.
7. Verify each significant alert in Wireshark before writing a finding.
8. Hash all derived outputs and record the exact commands, including the configuration path and rule file checksums.

Skipping step 8 is a frequent cause of unreviewable work. An alert without a rule set version can only be described as "an alert occurred". With the version recorded, a reviewer can read the rule text and decide whether the match was meaningful.

## 5. Advanced techniques

### Automation and rule management

Rule sets change frequently. An automated pipeline should record the rule file checksum with every run. A rule that produced an alert in one run may have been revised in the next, so the checksum links the alert to a specific rule text. When a custom rule is written, test it against a synthetic capture with a known match and a known non-match before using it on case data.

### Timelines and correlation

EVE timestamps can be converted to UTC (Coordinated Universal Time) and merged with [[Zeek]] logs and host logs. A useful correlation joins a DNS event, an HTTP event, and an alert that share an address within a short window. [[Event-Correlation]] describes the general method. Always keep the original timestamp string alongside the normalised value.

### Encrypted evidence

Suricata can log TLS metadata such as certificate subjects and server name indication, but content rules cannot match inside encrypted payloads. An alert that depends on a content string will silently fail on HTTPS (HTTP over TLS). Analysts should not interpret the absence of content alerts as proof of benign activity. See [[Encrypted-Traffic-Analysis]].

### Large-scale processing

Suricata is designed for high throughput. For a large capture, run it once, index EVE, and query the result. Use flow metadata to find high-volume conversations and alerts to find candidate events. Carve a small window with [[TShark]] for packet-level review. Monitor drop counters throughout.

The multithreaded design introduces one reproducibility detail. The order of events in EVE may differ between runs on the same file, because threads write independently. The set of events should remain the same. An analyst who compares two runs should compare sorted event sets rather than assuming identical line order. This is a practical reason to key findings by timestamp and event identifier instead of by line number.

### Anti-forensic indicators and limits

Evasion techniques include fragmentation, unusual ports, and encryption. Rules that assume standard ports miss traffic on other ports. Rules that assume clear-text content miss encrypted sessions. A rule identifier with a high revision number may have been tuned for a different environment. Every alert must be validated against packets, and every absence of alerts must be reported with its cause.

> [!warning]+ Lead-versus-proof rule
>
> A Suricata alert is a lead generated by a rule. It is not proof of an attack. Verify the packets, read the rule text, record the rule set version, and state alternative explanations before reporting a finding.

## References

- [Suricata Documentation](https://docs.suricata.io/en/latest/) — Open Information Security Foundation. Current documentation. Accessed 2026-11-27.
- [Suricata official site](https://suricata.io/) — Open Information Security Foundation. Accessed 2026-11-27.
- [Suricata GitHub repository](https://github.com/OISF/suricata) — Open Information Security Foundation. Accessed 2026-11-27.
- [Suricata Rules documentation](https://docs.suricata.io/en/latest/rules/index.html) — Open Information Security Foundation. Accessed 2026-11-27.
- [EVE JSON output documentation](https://docs.suricata.io/en/latest/output/eve/eve-json-output.html) — Open Information Security Foundation. Accessed 2026-11-27.
- [Suricata YAML configuration reference](https://docs.suricata.io/en/latest/configuration/suricata-yaml.html) — Open Information Security Foundation. Accessed 2026-11-27.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
