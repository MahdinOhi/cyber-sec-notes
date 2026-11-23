---
title: IPFIX
aliases:
  - IP Flow Information Export
  - RFC 7011
tags:
  - network-security
  - monitoring
  - ipfix
  - netflow
type: tool
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# IPFIX

> [!info]+ Key idea
>
> IPFIX (IP Flow Information Export) is the IETF-standardised protocol for exporting flow records from an exporter to a collector. Defined in RFC 7011, it evolved from NetFlow v9, keeps the template model, and adds a formal architecture, extensible Information Elements, and options for metadata such as exporter information and sampling configuration.

## 1. Background and Standardisation

NetFlow v9 was powerful but was published as an informational RFC and remained tied to one vendor's terminology. The IETF formed the IPFIX working group to produce a vendor-neutral standard. RFC 3917 defined the requirements, RFC 7011 defined the protocol, RFC 7012 the Information Elements, and RFC 7013 the default UDP and SCTP transport. IPFIX keeps the idea of templates and reuses the first Information Element numbers from the NetFlow v9 field registry, so knowledge of [[NetFlow]] transfers directly.

> [!note]+ Terminology shift
>
> In IPFIX, a device that observes traffic and sends records is an Exporting Process, and a device that receives them is a Collecting Process. The observation point is separate from the exporter in the formal architecture, which matters because one exporter can collect from several observation points.

## 2. IPFIX Architecture

The IPFIX architecture separates three roles:

- Observation Point: the place where packets are observed, such as an interface or a line card.
- Metering Process: observes packets, creates flow records, and maintains the flow cache.
- Exporting Process: packages records into IPFIX messages and sends them to one or more collectors.

Separating these roles allows an enterprise to place cheap observation points everywhere and centralise export, or to mediate records (RFC 7600) by aggregating, filtering, or anonymising them before they reach storage.

```mermaid
flowchart LR
    OP1["Observation Point: interface 1"] --> MP["Metering Process: flow cache"]
    OP2["Observation Point: interface 2"] --> MP
    MP --> EP["Exporting Process"]
    EP -->|"UDP 4739 or SCTP"| CP1["Collecting Process A"]
    EP --> CP2["Collecting Process B"]
    CP1 --> APP["Analysis application"]
    CP2 --> ARCH["Archive"]
```

This fan-out is useful for security: the same export stream can feed a billing system and a security collector with different retention policies.

## 3. IPFIX Message Format

An IPFIX Message has a 16-byte header followed by Sets. Unlike NetFlow v9's 20-byte header, IPFIX uses a fixed 4-byte Observation Domain ID instead of a source ID and engine fields.

| Field | Bytes | Meaning |
|---|---|---|
| Version | 2 | 10 for IPFIX (not 9) |
| Length | 2 | Total message length including header |
| Export Time | 4 | UNIX seconds when the message was exported |
| Sequence Number | 4 | Sequence of data records within the observation domain |
| Observation Domain ID | 4 | Identifies the observation domain |

Each Set has a 4-byte header: Set ID (2 bytes) and Length (2 bytes). Reserved Set IDs are 0 (Template Set), 1 (Options Template Set), and 2 (Reserved for future use). Data Set IDs are 256 or greater and match a Template ID.

The Template Set, Options Template Set, and Data Set work as in NetFlow v9: a template declares ordered (Information Element ID, length) pairs, and data records follow the declared layout. The Options Template Set adds Scope fields, which say what the options apply to (for example, "these counters belong to observation domain 5").

```mermaid
flowchart TD
    M["IPFIX Message, version 10"] --> H["16-byte header with Observation Domain ID"]
    H --> TS["Template Set ID 0"]
    H --> OS["Options Template Set ID 1 with Scope fields"]
    H --> DS["Data Set ID >= 256"]
    TS -.templates define record layout.-> DS
    OS -.options describe metadata.-> DS
```

> [!important]+ Data records carry no field names
>
> A collector must have seen the template before it can decode a data record. IPFIX exporters resend templates periodically. A collector that starts mid-stream will show undecodable data until the next template arrives.

## 4. Information Elements

Information Elements (IEs) are the defined fields of IPFIX, maintained by IANA. Each IE has a number, name, data type, and description. The numbering begins with the NetFlow v9 field types, which is why the table below overlaps with [[NetFlow]].

| IE ID | Name | Type | Meaning |
|---|---|---|---|
| 1 | octetDeltaCount | unsigned64 | Bytes since previous record |
| 2 | packetDeltaCount | unsigned64 | Packets since previous record |
| 4 | protocolIdentifier | unsigned8 | IP protocol number |
| 5 | ipClassOfService | unsigned8 | IP ToS/DSCP byte |
| 6 | tcpControlBits | unsigned8 | TCP flags bitmask |
| 7 | sourceTransportPort | unsigned16 | Source port |
| 8 | sourceIPv4Address | ipv4Address | Source IP |
| 11 | destinationTransportPort | unsigned16 | Destination port |
| 12 | destinationIPv4Address | ipv4Address | Destination IP |
| 14 | egressInterface | unsigned32 | Output interface index |
| 10 | ingressInterface | unsigned32 | Input interface index |
| 22 | flowStartSysUpTime | unsigned32 | Start time relative to exporter uptime |
| 21 | flowEndSysUpTime | unsigned32 | End time relative to exporter uptime |
| 150 | flowStartMilliseconds | dateTimeMilliseconds | Absolute start time |
| 151 | flowEndMilliseconds | dateTimeMilliseconds | Absolute end time |
| 61 | direction | unsigned8 | Flow direction |

Variable-length IEs (for example a username or an application name) use a length encoding of one byte when shorter than 255, or three bytes with a 0xFF marker when longer. Parsers must handle both forms or they will misalign every subsequent field.

## 5. Transport and Reliability

RFC 7013 defines the default transport. UDP port 4739 is the standard IPFIX port; SCTP port 4739 is also defined and offers reliable, multi-homed delivery. Some deployments use TCP for reliability at the cost of overhead. UDP is simple but lossy: the sequence number lets a collector detect gaps, but recovery is impossible. For security monitoring, losing a few records is usually acceptable because aggregate patterns survive; for billing, SCTP or TCP may be required.

> [!tip]+ Health monitoring
>
> Alert on gaps in the IPFIX sequence number and on the absence of expected templates. A collector that suddenly sees no records is often suffering an exporter or network failure, not a genuine traffic drop. This is the same failure mode described in [[Network-Monitoring-Fundamentals]].

## 6. Practical Lab Configuration

Open-source routers such as `softflowd` or IPFIX-capable daemons can export IPFIX from a lab host. The following uses `softflowd` on Ubuntu 24.04 to export IPFIX-style v9 records from interface `enp0s8` to a collector at `192.168.56.30`. This is illustrative; verify flag names against the installed version with `softflowd -h`.

```bash
# Purpose: start a flow exporter on the lab interface.
# Syntax: sudo softflowd -i <iface> -n <host:port> -v <version> -d
# Privileges: root (raw packet capture).
sudo softflowd -i enp0s8 -n 192.168.56.30:4739 -v 10 -d

# Purpose: receive IPFIX on the collector.
sudo nfcapd -p 4739 -w /tmp/ipfixdata -D

# Purpose: decode and list top destination addresses.
nfdump -R /tmp/ipfixdata -s dstip/bytes
# Example output (illustrative):
# Dst IP Address          Flows  Bytes
# 192.168.56.20              18  2.1 M
# 192.168.56.1               15  900 K

# Verification: confirm exporter is running and collector files are growing.
pgrep -a softflowd
ls -l /tmp/ipfixdata
```

Common errors: "cannot open interface" means a wrong interface name or missing privileges; a collector with templates but no data may indicate a version mismatch; "unknown IE" means the collector does not recognise a vendor-specific Information Element. Security implications: flow files expose lab topology; keep them local. Cleanup: stop `softflowd` and `nfcapd` by PID and remove data.

## 7. IPFIX Versus NetFlow v9

| Aspect | NetFlow v9 | IPFIX |
|---|---|---|
| Status | Informational RFC 3954 | IETF standard RFC 7011 and companions |
| Header | 20 bytes with engine/source fields | 16 bytes with Observation Domain ID |
| Field registry | NetFlow field types | IANA Information Elements (superset) |
| Transport | UDP, vendor-specific ports | UDP 4739, SCTP, TCP defined |
| Metadata | Options supported | Options Templates with Scope formalised |
| Extensibility | Templates | Templates plus registered and enterprise IEs |

For new deployments, IPFIX is the preferred standard. Many vendors still call their IPFIX implementation "NetFlow v10" or "NetFlow v9/IPFIX", so read the documentation carefully.

## 8. Security Considerations and Limitations

- Information Elements can carry identifiers such as usernames or MAC addresses, which are personal data; a collection policy should define which IEs are exported.
- Sampling configuration should be exported as options so analysts know the data is partial.
- IPFIX has no built-in authentication or encryption in its base specification; secure the transport path with network controls, or use a secured transport where supported.
- A large number of IEs increases record size and CPU cost; export only what analysis needs.
- Enterprise-specific IEs (numbered 32768 and above) require the collector to know their meaning.

## 7. Options Templates and Metadata

One of IPFIX's most useful formal features is the Options Template, which lets an exporter describe metadata that applies to a scope rather than to a flow. A normal Template declares fields like source address and byte count. An Options Template declares fields such as "sampling algorithm", "sampling interval", or "exporter information", together with Scope fields that say what the options apply to, for example an observation domain or an interface.

This matters for security analysis because sampling changes how results should be interpreted. If an exporter sends sampled flow records but does not export the sampling configuration, the analyst must guess whether byte counts are exact or estimates. An Options Template with the sampling interval Information Element removes that ambiguity. A collector that understands it can scale estimates correctly and label records accordingly.

> [!important]+ Read the options before the data
>
> A collector should process Options Templates and their records before drawing conclusions from Data Sets. Ignoring them is a common cause of reports that mix sampled and unsampled data without warning.

Common uses of Options Templates include:

- Sampling configuration per observation point.
- Exporter information such as device identity and software version.
- Interface description and speed, which make reports readable.
- Flow key definition, telling the collector which Information Elements form the flow key.

## 8. Mediation and Privacy

RFC 7600 describes IPFIX mediation: an intermediate process that receives records, transforms them, and re-exports them. This is more than a theoretical feature. It solves real operational problems.

A mediator can aggregate records from many exporters into one stream, reducing collector load. It can filter out records that are not needed, for example dropping flows to a backup network. It can also anonymise data before storage by replacing IP addresses with hashed or prefixed values. The last capability is directly relevant to privacy: a security team may need flow patterns without retaining raw internal addresses in a long-term research store.

A typical chain is: observation points feed a local exporter, several exporters feed a mediator in the campus core, and the mediator feeds both a security collector and a billing collector with different filtering and retention policies. This is cleaner than configuring every device to export twice.

```mermaid
flowchart LR
    E1["Exporter A: access layer"] --> M["IPFIX Mediator"]
    E2["Exporter B: core"] --> M
    M -->|"filtered and anonymised"| SEC["Security collector"]
    M -->|"aggregated"| BILL["Billing collector"]
```

## 9. Worked Example: Decoding a Message by Hand

Understanding the byte layout turns a black box into something you can reason about. Consider the first bytes of an illustrative IPFIX message, shown as hexadecimal values:

```text
00 0a 00 48 68 7a 3c 10 00 00 00 05 00 00 00 01
```

Reading the 16-byte header field by field:

- `00 0a` is version 10, confirming IPFIX rather than NetFlow v9.
- `00 48` is total length 72 bytes, including the header.
- `68 7a 3c 10` is the export time as a UNIX timestamp, corresponding to a date in 2026.
- `00 00 00 05` is the sequence number, the fifth data record exported.
- `00 00 00 01` is the Observation Domain ID, identifying the first observation domain.

The next four bytes would be a Set header: a Set ID followed by a length. If the Set ID is 2, it is a Template Set; if it is 256 or greater, it is a Data Set using template 256. A collector repeats this parsing for every Set in the message.

A parser must handle variable-length Information Elements correctly. Encoding rules define that a value shorter than 255 bytes uses a one-byte length, while longer values use a marker byte followed by a two-byte length. Getting this wrong shifts every subsequent field and produces nonsense, which is why production collectors are preferred over hand-written parsers for anything beyond learning.

## 10. Common Mistakes and Failure Scenarios

- Confusing version numbers. IPFIX is version 10, while NetFlow v9 is version 9, even though IPFIX descends from v9.
- Assuming a field's length. Information Elements have defined types; a collector must respect the template's declared length.
- Ignoring Observation Domain ID. Two exporters may both start their sequence numbers at one; without the domain ID, gaps look like corruption.
- Exporting too many Information Elements. Large records increase bandwidth and collector cost without necessarily improving detection.
- Forgetting that most IPFIX deployments use UDP. Sequence gaps are visible but unrecoverable; SCTP should be considered when completeness is critical.

## References

- [RFC 7011: Specification of the IP Flow Information Export (IPFIX) Protocol for the Exchange of IP Traffic Flow Information](https://www.rfc-editor.org/rfc/rfc7011) — IETF, 2013. Accessed 2026-11-23.
- [RFC 7012: Information Elements for IPFIX](https://www.rfc-editor.org/rfc/rfc7012) — IETF, 2013. Accessed 2026-11-23.
- [RFC 7013: IPFIX Media and Transport Considerations](https://www.rfc-editor.org/rfc/rfc7013) — IETF, 2013. Accessed 2026-11-23.
- [RFC 7600: IPFIX Mediation: Mediation, Exporting, and Collecting Processes](https://www.rfc-editor.org/rfc/rfc7600) — IETF, 2015. Accessed 2026-11-23.
- [IANA IPFIX Information Elements Registry](https://www.iana.org/assignments/ipfix/ipfix.xhtml) — IANA, current. Accessed 2026-11-23.
- [softflowd Project](https://github.com/djmdjm/softflowd) — softflowd contributors, current. Accessed 2026-11-23.
