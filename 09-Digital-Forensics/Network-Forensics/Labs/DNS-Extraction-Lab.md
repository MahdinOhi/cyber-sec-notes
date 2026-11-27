---
title: DNS Extraction Lab
aliases:
  - DNS Query Extraction Lab
tags:
  - digital-forensics
  - network-forensics
  - lab
  - dns
type: lab
category: network-forensics
difficulty: intermediate
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# DNS Extraction Lab

> [!info]+ Key idea
>
> In this lab you extract DNS (Domain Name System) queries and replies from a controlled capture, examine record types and response codes, and build a table of names, addresses, and timestamps. You will treat each extracted row as an observation and state what it cannot prove.

## Lab Title

DNS Extraction Lab: recovering query names, record types, and replies from an isolated capture.


## Objective

The objective of this lab is to practice dns extraction on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. You need basic familiarity with domain names and IP (Internet Protocol) addresses. The lab introduces DNS message fields in a controlled setting where you know which names you generated.

## Estimated Completion Time

Three hours. Allow 30 minutes for setup, 45 minutes for generating and preserving the capture, 75 minutes for extraction and interpretation, 40 minutes for reporting, and 30 minutes for validation and cleanup.

## Learning Objectives

After completing this lab you can:

1. Generate controlled DNS queries on an isolated laboratory network.
2. Identify query and reply frames in Wireshark.
3. Explain the roles of question, answer, authority, and additional sections.
4. Extract query names and response addresses with TShark.
5. Distinguish a cached answer from a fresh lookup.
6. Recognise a negative response such as NXDOMAIN (non-existent domain).
7. Build a timestamped table of DNS observations.
8. State why a DNS query does not prove that a connection followed.


## Prerequisites

Basic TCP/IP and packet concepts. Read the packet capture notes in `Network-Forensics/` before starting.

## Background Scenario

A training organisation wants to test its analysts' ability to describe name resolution activity. You run a short exercise in which a client resolves several names under a documentation domain through a local resolver on the lab network. The names are harmless and chosen by you. Your task is to produce a table of queries and replies and a short finding that separates what the capture shows from what it cannot show.

## Evidence Description

The evidence is a synthetic PCAP (Packet Capture) file containing UDP (User Datagram Protocol) traffic on port 53, the standard DNS port. It includes queries from the client and replies from the lab resolver. Some queries receive an address answer, and at least one receives a negative answer. The file is small, unencrypted, and complete for the exercise window.

The names use the reserved `example` domain from RFC 2606 and addresses from RFC 5737. Timestamps come from the capture host clock. The capture does not include the applications that triggered the lookups, so the reason for each query is unknown from the packets alone.

## Evidence Identifiers

Assign identifiers before starting. Replace placeholder hashes with your own values.

| Identifier | Item | Source | Hash algorithm | Hash value |
|---|---|---|---|---|
| NET-DNS-001 | Original capture | Sensor VM, host-only interface | SHA-256 | to be recorded by learner |
| NET-DNS-001-WC | Verified working copy | Copy of NET-DNS-001 | SHA-256 | must equal NET-DNS-001 |
| NET-DNS-DER-01 | Query and answer table | Derived from working copy | SHA-256 | to be recorded by learner |

Record collector, date, time, timezone, acquisition method, tool name, and version. A matching hash supports integrity. It does not prove authenticity or correct collection.

## Authorization and Scope

Operate only on virtual machines you control, on a host-only network with no production route. Use a local resolver that you operate. Do not query public resolvers as part of this exercise and do not capture traffic on shared networks. The scope is the lab client, the lab resolver, and the traffic between them during the exercise.

> [!warning]+ Passive scope
>
> This lab uses ordinary DNS queries from a lab client. It does not include scanning, flooding, or queries to systems outside the lab. Keep all generated traffic inside the isolated network.

## Required Software

- Two virtual machines on a host-only network: a client and a resolver.
- A local DNS resolver such as dnsmasq or a simple Python DNS responder.
- tcpdump or Wireshark to capture on the lab network.
- Wireshark and TShark for analysis.
- Python 3 and Scapy if you choose to generate packets directly.
- A hashing utility.

## Tool Versions

Record actual versions on the day of the lab. The table is a planning baseline only.

| Tool | Baseline for planning | Verification command |
|---|---|---|
| Wireshark | 4.x | `wireshark -v` |
| TShark | 4.x | `tshark -v` |
| tcpdump | 4.99.x | `tcpdump --version` |
| Scapy | current stable | print `scapy.__version__` |
| dnsmasq | distribution package | `dnsmasq --version` |
| Operating system | Ubuntu 24.04 or similar | `cat /etc/os-release` |

## Lab Architecture

The client sends DNS queries to a resolver on the same host-only network. The sensor observes the exchange. The capture file is preserved, and a working copy is analysed. The table you produce is derived evidence, not the primary record.

```mermaid
flowchart TD
  A["Lab client 192.0.2.10"] --> B["Host-only virtual network"]
  B --> C["Lab resolver 198.51.100.53"]
  B --> D["Sensor capture interface"]
  D --> E["NET-DNS-001 PCAP"]
  E --> F["Working copy NET-DNS-001-WC"]
  F --> G["Wireshark DNS filter"]
  F --> H["TShark field extraction"]
  G --> I["Query and reply observations"]
  H --> J["Derived table NET-DNS-DER-01"]
```

The diagram shows the client and resolver exchanging DNS messages while the sensor records them. Both analysis paths read the working copy. The derived table must be hashed and logged.

## Dataset Source

Generate the dataset yourself. Configure a local resolver with a small zone containing a few names under `example`, with one negative case. Start a capture on the sensor. From the client, resolve the configured names with a standard tool such as `dig` or `getent`, and resolve one name that does not exist to produce a negative response. Stop the capture after the replies arrive.

An alternative is to build queries directly with Scapy on an isolated segment and a controlled responder. If you use a public dataset instead, record the exact dataset name, source page, and licence at the time of use. Do not treat a public capture as freely redistributable without checking.

## Dataset Licensing Information

The traffic you generate has no third-party licence. The names and addresses are reserved for documentation, and the resolver is configured by you. Public DNS captures from reputable corpora may carry research-only terms or redistribution limits. Check the licence at the source before use, record a link or the licence text, and never place real private names or addresses in the lab dataset.

## Setup Instructions

1. Create a host-only virtual network with no internet route.
2. Assign the client address `192.0.2.10` and the resolver address `198.51.100.53` within the lab design.
3. Configure the resolver with a small zone containing names such as `www.example` and `lab.example`, mapping them to documentation addresses.
4. Point the client's resolver setting at the lab resolver address.
5. Create `case03/evidence`, `case03/derived`, and `case03/notes`.
6. Identify the sensor interface with `tcpdump -D` and record it.
7. Confirm one successful lookup before starting the capture.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Capture only on the isolated lab segment. Do not sniff production traffic.

## Evidence Preservation Instructions

Stop writes to the capture, compute its SHA-256 value, and record the identifier, source, collector, time, timezone, method, tool, and version. Set the original read-only. Copy it to `NET-DNS-001-WC` and verify that the copy hash matches. Store original and working copy in separate directories and record every transfer. Analyse only the working copy. A matching hash supports integrity but does not prove authenticity or correct collection.

## Step-by-Step Procedure

1. Start the capture on the sensor with full snap length and no filter.
2. From the client, resolve at least three configured names.
3. Resolve one name that is not in the zone to produce a negative reply.
4. Repeat one query after a short pause to observe a second lookup.
5. Stop the capture cleanly and record the packet count.
6. Hash the original, create and verify the working copy, and log both.
7. Open the working copy in Wireshark and apply the filter `dns`.
8. Identify one query frame and one reply frame. Read the question name and the answer address.
9. Apply the filter `dns.flags.rcode != 0` to find error replies.
10. Use TShark to extract timestamp, source, query name, record type, and reply code into a derived table.
11. Hash the derived table and record the exact command.
12. Write a finding with observation, interpretation, and assumption sections.
13. Validate the work using the Validation Procedure.

## Commands and Code

Start the capture. Privileges are required on the sensor.

```bash
sudo tcpdump -i eth0 -nn -s 0 -w case03/evidence/NET-DNS-001.pcap
```

Purpose: acquire a full capture without a filter so that retries and negative replies are retained. `-nn` keeps output numeric. Expected output: a startup line and a packet count when stopped. Illustrative and `NOT_TESTED`.

Generate queries from the client.

```bash
for name in www.example lab.example missing.example; do dig +noall +answer @198.51.100.53 "$name"; done
```

Purpose: produce two successful lookups and one negative lookup. `dig` is a DNS query tool; `@` selects the resolver. Expected output: answer lines for the first two names and no answer or an error status for the third. Interpretation: each command should correspond to a query and reply pair in the capture. Limitations: output formatting varies between `dig` versions.

Extract a DNS table with TShark.

```bash
tshark -r case03/derived/NET-DNS-001-WC.pcap -Y "dns" -T fields -e frame.time_epoch -e ip.src -e ip.dst -e dns.qry.name -e dns.qry.type -e dns.flags.rcode -e dns.a -E separator=, > case03/derived/NET-DNS-DER-01.csv
```

Purpose: create a derived table of query names, record types, reply codes, and answer addresses. Expected output: one row per DNS frame, with empty fields where a value is absent. Interpretation: a row with an empty answer and a nonzero reply code represents a negative reply. Errors: an empty file means the filter matched no DNS. Limitations: a field may be absent in a reply frame, so the table needs careful reading. Forensic relevance: hash the table and record the command.

Generate a query with Scapy if a resolver is not available.

```python
from scapy.all import IP, UDP, DNS, DNSQR, sr1

pkt = IP(dst="198.51.100.53") / UDP(dport=53) / DNS(rd=1, qd=DNSQR(qname="lab.example"))
reply = sr1(pkt, timeout=3, verbose=0)
print(reply.summary() if reply else "no reply")
```

Objective: produce one controlled DNS exchange on the isolated lab. Dependencies: Python 3, Scapy, and a lab responder. Execution: run on the lab client only. Expected output: a one-line summary of the reply. Interpretation: this is generated evidence, not an incident. Limitations: sending packets requires privileges and must stay in the lab. Evidence implications: keep synthetic traffic files separate from case evidence.

## Expected Output

Expect the following artifacts. Specific values depend on your configuration; any values shown here are illustrative and labelled `NOT_TESTED`.

| Artifact | Expected content | Validation |
|---|---|---|
| Original PCAP | Query and reply frames for each lookup | Hash recorded, read-only |
| Working copy | Byte-for-byte copy | Hash matches |
| Wireshark DNS view | Question and answer fields visible | Filter selects DNS frames |
| Derived table | Rows with time, name, type, code, answer | Row count near DNS frame count |
| Finding | Observation, interpretation, assumption | Claims traceable to frames |

Illustrative table row: `1764234100.5,192.0.2.10,198.51.100.53,www.example,1,0,203.0.113.10`. This is a format example only and must not be reported as a captured observation.

## Technical Explanation

A DNS message contains a header and up to four sections: question, answer, authority, and additional. The question holds the name being resolved and the record type. The answer holds resource records returned by the resolver. The reply code in the header reports success or an error. A type value of 1 means an IPv4 address record, often called an A (address) record. A type value of 28 means an IPv6 address record, often called AAAA (quad-A).

DNS commonly runs over UDP on port 53. Each query is a separate datagram, and each reply is a separate datagram. Because UDP is connectionless, a capture cannot rely on a conversation identifier in the way TCP (Transmission Control Protocol) does. The analyst pairs queries and replies by transaction identifier, address, port, and time.

Caching changes what appears on the wire. If a client already has an answer cached, it may send no query at all. The absence of a DNS query therefore does not prove that a name was never resolved. It may mean the answer was cached, the host used a different resolver, or the capture window missed the lookup. Connection to the resolved address is a separate event that must be observed independently.

The transaction identifier is a two-byte value placed in the DNS header. A reply normally repeats the identifier of its query, which helps pair the two datagrams. An analyst should not treat a matching identifier as proof of pairing by itself, because a resolver may reuse identifiers and a capture may contain queries from several clients. Use the identifier together with address, port, and time. This is one more example of why a single field is rarely enough to support a forensic conclusion.

## Evidence Interpretation

An observation is a decoded field, such as a query for `www.example` at a recorded time. An interpretation is a statement such as "the client attempted to resolve that name". An assumption would be "a user typed the name into a browser". The packets support the first two, not the third.

Supported conclusions include the names queried, the record types requested, the reply codes, the answer addresses, and the times. Unsupported conclusions include why a query was made, whether the name was visited by a user, and whether the resolved address was later contacted. A DNS query and a subsequent connection are related events, but the link must be observed, not assumed.

When you write the table, keep the raw timestamp string and the normalised value side by side. If the capture clock later proves to be wrong, the original value remains available for audit. [[Timestamp-Formats]] explains why overwriting a raw value with a converted one destroys information that a reviewer may need.

## Alternative Explanations

A query for an unfamiliar name may come from a user action, an application update check, an operating system service, or a background process. A negative reply may mean the name does not exist, the resolver was misconfigured, or the query used a name that was intentionally nonexistent for testing. A repeated query may indicate a retry after no reply, a cache expiry, or two separate applications asking for the same name.

For each pattern, identify what additional evidence would decide between explanations. In this lab your own commands are the ground truth. In a real case the sources might be process execution logs, browser history, or resolver logs. [[DNS-Logs]] describes how server-side records can confirm what the client capture suggests.

Consider the negative lookup you generated. In this lab you know the name was chosen to fail, so the reply code is expected. In a real case the same reply code could mean a typo, a deleted record, a deliberate test, or a name that never existed. The packets show the reply, not the reason. A careful finding says that a negative reply was observed at a stated time and that the cause is unknown. Adding the cause without evidence is an assumption presented as a fact.

## Validation Procedure

1. Confirm the working copy hash matches the original.
2. Confirm the DNS filter selects at least one query and one reply for each lookup you performed.
3. Confirm the negative lookup appears with a nonzero reply code.
4. Confirm the derived table row count is close to the DNS frame count.
5. Confirm every derived file is hashed and logged.
6. Confirm the original is still read-only.
7. Repeat one TShark command from your notes and compare the extracted names.
8. Confirm that names use reserved domains and addresses use documentation ranges.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

The lab uses unencrypted UDP DNS. Real environments may use DNS over TLS (Transport Layer Security) or DNS over HTTPS, which hide query names from a passive observer. The resolver is local, so the capture does not show recursive lookups across the internet. The client is controlled, so the reason for each query is known and the uncertainty of a real case is absent. The capture clock may not agree with the resolver clock. Caching effects are limited in a short lab window.


## Troubleshooting

If the capture is empty, check the capture filter and interface. Packet truncation limits reconstruction; record the snap length. Encrypted payloads cannot be read; use metadata and endpoint logs instead.

## Cleanup Instructions

Stop the resolver and remove the test zone if it was created only for this lab. Keep the original capture, working copy, and hash records in the case directory. Keep derived tables with their hashes. Do not copy lab configuration onto a production resolver. If the lab is complete, archive the case directory and remove the virtual machines after recording disposal.

## Review Questions

1. What are the four sections of a DNS message?
2. Why are queries and replies paired by transaction identifier and time rather than by a connection?
3. What does a nonzero reply code indicate?
4. Why does a missing query not prove that a name was never resolved?
5. Give two alternative explanations for a repeated query.
6. What would DNS over TLS change in this lab?
7. Why does a DNS query not prove a connection followed?
8. How would a resolver log help validate your table?
9. Why must the derived table be hashed?
10. What field would you use to build a timeline of lookups?

## References

- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [tshark man page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation. Accessed 2026-11-27.
- [tcpdump man page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump project. Accessed 2026-11-27.
- [RFC 2606: Reserved Top Level DNS Names](https://www.rfc-editor.org/rfc/rfc2606) — IETF. Accessed 2026-11-27.
- [RFC 5737: IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
