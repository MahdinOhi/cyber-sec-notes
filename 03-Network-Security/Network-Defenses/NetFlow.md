---
title: NetFlow
aliases:
  - Cisco NetFlow v9
  - NetFlow v9
tags:
  - network-security
  - monitoring
  - netflow
  - cisco
type: tool
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# NetFlow

> [!info]+ Key idea
>
> NetFlow is a Cisco-originated technology that summarises IP traffic into flows and exports the records to a collector. Version 9, defined in RFC 3954, introduced flexible templates that let an exporter describe the fields it sends, which is why v9 became the basis for the standardised IPFIX protocol.

## 1. Background and Evolution

NetFlow v1 was a simple fixed-format export in early Cisco routers. Version 5 became the de facto standard for years, using a fixed 48-byte record with a fixed set of fields. Version 7 added aggregation for Catalyst switches. Version 8 added more aggregation schemes. Version 9, documented as an informational RFC in 2004, replaced fixed records with a template system: the exporter sends a template that says "record type X has fields 1, 2, 4, 7, 8 in this order", then sends data records referring to that template. The innovation is extensibility; new fields can be added by defining new field types without changing the protocol.

> [!note]+ NetFlow v9 and IPFIX
>
> IPFIX ([[IPFIX]], RFC 7011) was standardised by the IETF by evolving the NetFlow v9 concept. Field type numbers in NetFlow v9 became the first Information Elements in the IANA IPFIX registry. A device that supports IPFIX often supports a NetFlow-v9-compatible mode as well.

## 2. NetFlow v9 Message Structure

A NetFlow v9 export packet is UDP-based and consists of a 20-byte header followed by one or more sets. Each set is either a Template Set, an Options Template Set, or a Data Set.

### 2.1 Export packet header

| Field | Bytes | Meaning |
|---|---|---|
| Version | 2 | 9 for NetFlow v9 |
| Count | 2 | Number of sets (not records) in this packet |
| Uptime | 4 | Milliseconds since exporter started |
| UNIX timestamp | 4 | Seconds since epoch of export |
| Sequence number | 4 | Cumulative count of records exported |
| Source ID | 4 | Exporter identifier, often the engine or slot ID |

The sequence number lets a collector detect lost exports: a gap means UDP datagrams were dropped. The UNIX timestamp is what makes time-based correlation possible; if it is wrong, every downstream alert is suspect.

### 2.2 Set header and templates

Each set begins with a 4-byte set header: Set ID (2 bytes) and Length (2 bytes, including the header). Set ID 0 is the Template Set, Set ID 1 is the Options Template Set, and IDs 256 and above identify Data Sets, with the ID matching the template they belong to.

A Template FlowSet contains one or more template records. Each template record starts with a Template ID (matching a Data Set ID), a Field Count, and then pairs of Field Type and Field Length. Field length 65535 means a variable-length field, which carries an extra length byte in the data record.

```mermaid
flowchart TD
    P["NetFlow v9 UDP packet"] --> H["20-byte packet header: version, count, uptime, time, sequence, source ID"]
    H --> T["Template Set ID 0: template ID + field type/length pairs"]
    H --> O["Options Template Set ID 1: scope + option fields"]
    H --> D["Data Set ID >= 256: records in template order"]
    T -.defines layout.-> D
```

The collector must receive the template before it can decode the corresponding Data Set. Exporters resend templates periodically (commonly every few minutes) so a collector that starts late can catch up, and so a collector restart does not permanently break decoding.

## 3. Common NetFlow v9 Field Types

These numbers come from the NetFlow v9 field-type registry that was later absorbed into the IPFIX Information Element registry. A field's length depends on its type.

| Type | Name | Length | Purpose |
|---|---|---|---|
| 1 | IN_BYTES | 4 or 8 | Ingress byte count |
| 2 | IN_PKTS | 4 or 8 | Ingress packet count |
| 4 | PROTOCOL | 1 | IP protocol number (6 TCP, 17 UDP, 1 ICMP) |
| 5 | SRC_TOS | 1 | IP type of service byte |
| 6 | TCP_FLAGS | 1 | Cumulative OR of TCP flags |
| 7 | L4_SRC_PORT | 2 | Source port |
| 8 | IPV4_SRC_ADDR | 4 | Source IPv4 address |
| 9 | SRC_MASK | 1 | Source prefix length |
| 10 | INPUT_SNMP | 2 or 4 | Ingress interface index |
| 11 | L4_DST_PORT | 2 | Destination port |
| 12 | IPV4_DST_ADDR | 4 | Destination IPv4 address |
| 13 | DST_MASK | 1 | Destination prefix length |
| 14 | OUTPUT_SNMP | 2 or 4 | Egress interface index |
| 15 | IPV4_NEXT_HOP | 4 | Next-hop IPv4 address |
| 16 | SRC_AS | 2 or 4 | Source autonomous system |
| 17 | DST_AS | 2 or 4 | Destination autonomous system |
| 21 | LAST_SWITCHED | 4 | Uptime at last packet (ms) |
| 22 | FIRST_SWITCHED | 4 | Uptime at first packet (ms) |
| 23 | OUT_BYTES | 4 or 8 | Egress byte count |
| 24 | OUT_PKTS | 4 or 8 | Egress packet count |
| 44 | IPV6_SRC_ADDR | 16 | Source IPv6 address |
| 46 | IPV6_DST_ADDR | 16 | Destination IPv6 address |
| 60 | IP_PROTOCOL_VERSION | 1 | 4 for IPv4, 6 for IPv6 |
| 61 | DIRECTION | 1 | 0 ingress, 1 egress, 2 intermediate |

> [!important]+ Field numbering is not arbitrary
>
> Field 6 is TCP_FLAGS because that is its registered number. Never invent field numbers when writing parsers or documentation; use the IANA registry, which is also the authoritative source for IPFIX Information Elements.

## 4. Cisco IOS Configuration

Assume Cisco IOS 15.x. The following configures a router to export flows from its lab-facing interface to a collector at `192.168.56.30` on UDP port 2055. This changes device configuration, so take a snapshot or copy the running config first.

```cisco
! Purpose: enable flow monitoring on an interface and point it at a collector.
! Privileges: privileged EXEC mode (enable).
configure terminal
ip flow-export destination 192.168.56.30 2055
ip flow-export version 9
ip flow-export source loopback0
!
interface GigabitEthernet0/0
 ip address 192.168.56.1 255.255.255.0
 ip flow ingress
 ip flow egress
 no shutdown
end
write memory
```

Command explanation: `ip flow-export destination` defines the collector address and UDP port. `ip flow-export version 9` selects v9. `ip flow-export source` sets the source interface for exported packets, which makes collector filtering stable. `ip flow ingress` and `ip flow egress` enable flow creation on traffic entering and leaving the interface.

Expected output: the CLI returns no substantive success message; verification uses `show ip flow export`, which should list the destination, version, and active flows.

```cisco
show ip flow export
show ip cache flow
```

Common errors: "Flow export destination is not reachable" indicates routing or ACL problems; a collector that sees templates but no data may be affected by an export ACL; high CPU can result from enabling flows on too many interfaces. Verification: the collector's file size should grow, and `show ip flow export` should show increasing export packet counters.

> [!warning]+ Access-affecting change
>
> Applying interface configuration on a production router can disrupt traffic. In the lab use a GNS3 or Packet Tracer router with internal networks only. Rollback is `no ip flow ingress`, `no ip flow egress`, and `no ip flow-export destination ...` followed by `write memory`.

## 5. Collector and Analysis Workflow

```bash
# Purpose: receive v9 exports on the lab collector.
# Syntax: nfcapd -p <port> -w <dir>
nfcapd -p 2055 -w /tmp/nfdata -D

# Purpose: show the top applications by bytes (v9 may include application fields).
nfdump -R /tmp/nfdata -s record/metrics/bytes

# Purpose: list flows with SYN flag set to look for scanning or half-open sessions.
nfdump -R /tmp/nfdata 'flags S' 
# Illustrative output:
# Date       Src IP          Dst IP          SrcPort DstPort Flags Packets Bytes
# 2026-11-23 192.168.56.10   192.168.56.20   40000   22      S      1       60
```

Common errors: if `nfdump` prints "unknown template", the collector missed the template export; restart the exporter or enable periodic template resend. Security implications: flow data reveals internal addressing and behaviour, so restrict collector access. Cleanup: stop `nfcapd` and delete lab files.

## 6. Detection Engineering with NetFlow

Useful detection ideas built on v9 fields:

- Port scan: same source IP, more than N distinct destination ports in a short window, with low per-flow packet counts.
- Horizontal scan: same source IP, more than N distinct destination IPs on the same port.
- SYN flood: flows with TCP_FLAGS containing only SYN and a high rate of tiny records. Confirm with [[Packet-Capture]] because sampled or aggregated flows can mislead.
- Beaconing: repeated flows from one source to one destination at near-regular intervals with similar byte counts.
- Data exfiltration: a flow or group of flows with OUT_BYTES far exceeding IN_BYTES to an unusual destination.

Each detection needs a threshold derived from a baseline ([[Traffic-Baselines]]) and a documented false-positive analysis ([[Network-Anomaly-Detection]]).

## 7. Limitations

NetFlow v9 is informational, not an IETF standard, so implementations differ. Some devices count bytes at Layer 3, others at Layer 2, which changes totals. Sampling on high-speed platforms means counts are estimates. Flow records cannot show payload, and multiple short connections may be aggregated. Version 9 templates require the collector to maintain state; a missed template means data sets are undecodable until the next resend.

## 8. Flow Cache Internals

Understanding the exporter's flow cache explains several otherwise puzzling behaviours. A flow cache is a hash table in device memory, keyed by the selected tuple. When a packet arrives, the device computes a hash of the key fields, looks up the entry, and updates counters, timestamps, and the cumulative flags byte. If no entry exists, a new one is created.

Memory is finite, so the cache has limits. When it fills, the device may export the oldest or least-recently-used entries early to make room. This means a flow record does not necessarily represent a complete conversation; it may be one slice of a long connection. Two records with the same tuple and adjacent time windows may need to be stitched together in analysis.

Export happens in three situations:

- Active timeout: a flow has been alive for a configured maximum, commonly 30 minutes. The exporter sends a record and resets the counters while the flow continues.
- Inactive timeout: no packets have matched the flow for a configured period, commonly 15 seconds. The exporter assumes the flow ended and exports it.
- Cache pressure or protocol event: the cache needs space, or a TCP FIN or RST is observed.

The choice of timeouts has direct security consequences. A short inactive timeout produces many records for intermittent traffic and inflates flows/sec, which can look like scanning. A long timeout merges separate bursts into one record, hiding beaconing structure. There is no universally correct value; pick one, document it, and keep it stable so baselines remain comparable.

```mermaid
stateDiagram-v2
    [*] --> NoFlow: packet arrives
    NoFlow --> Active: create cache entry
    Active --> Active: update counters and flags
    Active --> Exported: active timeout or FIN/RST
    Exported --> Active: same tuple continues
    Exported --> [*]: inactive timeout or cache pressure
```

## 9. Worked Example: Investigating a SYN Flood from v9 Records

Scenario: an alert reports unusually high flows/sec from `192.168.56.10`. The following reasoning uses only NetFlow v9 fields.

1. Query records for that source in the last five minutes and group by destination port and cumulative flags.
2. Look for records where the flags byte equals `0x02` (SYN only) and packet count is 1. A flood produces thousands of such records with tiny byte counts.
3. Count distinct destinations. A SYN flood aimed at one victim shows one destination with many source ports; a distributed scan shows many destinations.
4. Compare with the baseline flows/sec for that host. A tenfold increase raises confidence.
5. Confirm with packet capture, because v9 records on some platforms are sampled or aggregated; see [[Packet-Capture]].
6. Correlate with firewall logs to see whether the traffic was dropped, and check Zeek `conn.log` for the corresponding half-open states.

Mitigation in the lab is to enable a default-deny rule or rate limiting on the victim's interface ([[Default-Deny-Policies]]), then repeat the capture to confirm the flood is blocked. On a real network, mitigation belongs to a documented DDoS response plan, not an ad-hoc script.

## 10. Common Mistakes

- Assuming field numbers from memory. Use the IANA registry; a wrong field ID produces silently wrong data.
- Ignoring template refresh. A collector that misses the initial template cannot decode records and may report zero traffic.
- Mixing byte-count conventions. Some exporters count Layer 3 bytes, others count Layer 2; comparing them directly produces apparent discrepancies.
- Treating flows/sec as a pure traffic metric. It is also a device-health metric; a spike or a disappearance can indicate an exporter problem.
- Forgetting IPv6. Ensure the template includes fields 44 and 46 if the lab uses IPv6, otherwise IPv6 traffic is invisible.

## References

- [RFC 3954: Cisco Systems NetFlow Services Export Version 9](https://www.rfc-editor.org/rfc/rfc3954) — IETF, 2004. Accessed 2026-11-23.
- [Cisco IOS NetFlow Configuration Guide](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/netflow/configuration/xe-16/netflow-xe-16-book.html) — Cisco, current. Accessed 2026-11-23.
- [IANA IPFIX Information Elements Registry](https://www.iana.org/assignments/ipfix/ipfix.xhtml) — IANA, current. Accessed 2026-11-23.
- [nfdump Documentation](https://github.com/phaag/nfdump) — nfdump project, current. Accessed 2026-11-23.
- [RFC 7011: Specification of the IP Flow Information Export (IPFIX) Protocol](https://www.rfc-editor.org/rfc/rfc7011) — IETF, 2013. Accessed 2026-11-23.
