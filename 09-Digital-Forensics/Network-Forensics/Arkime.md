---
title: Arkime
aliases:
  - Arkime Formerly Moloch
  - Arkime Full Packet Capture
  - Moloch
tags:
  - digital-forensics
  - network-forensics
  - forensics-tools
  - packet-capture
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Network Capture Tools
difficulty: advanced
---

# Arkime

> [!info]+ Key idea
>
> Arkime is an open-source full packet capture and session analysis platform, formerly named Moloch. It stores raw PCAP on capture sensors and indexes session metadata in OpenSearch or Elasticsearch so an examiner can search, pivot, and export the packets behind a session.

This note follows the five depth levels used in the digital forensics vault. Facts about components, ports, settings, and health checks come from the official Arkime documentation. Command output shown is illustrative and not captured. Code validation is `NOT_TESTED` because nothing was executed while writing. All examples assume an authorized laboratory network or a network for which monitoring permission exists.

> [!warning]+ Capture affects privacy
>
> Full packet capture can record credentials and private content. Capture only on networks you own or are authorized to monitor. Restrict access to PCAP files and the viewer. The official architecture guide recommends TLS, separate secrets, and network controls around the database ports.

---

## 1. Fundamentals: Definition, Purpose, and Place in Network Forensics

### 1.1 What Arkime is

Arkime is a full packet capture system with a graphical viewer. The official FAQ describes it as a standalone open-source solution for full packet capture and network analysis that combines metadata parsing with searching. The project was previously called Moloch. The documentation explains that the name changed, and the upgrade tables show a path from Moloch 2.x to Arkime 3.x and later.

Full packet capture means the system writes the packets it sees, not just flow records. [[Full-Packet-Capture]] explains why this matters. A flow record says that two hosts communicated. A packet capture can show the DNS query, the HTTP request, the TLS handshake, and the payload when it is not encrypted. [[PCAP-and-PCAPNG]] describes the file formats.

### 1.2 Why an indexed capture system exists

A raw PCAP file is useful but hard to search at scale. An examiner must run a tool over the file each time. Arkime solves this by parsing packets at capture time and writing session metadata to a searchable database. The raw packets remain on disk. The viewer queries the database and then fetches the relevant PCAP when the examiner asks to see the traffic.

This design separates two questions. The index answers which sessions are interesting. The PCAP answers what happened inside a session. Both are needed. A session record without PCAP cannot show payload. PCAP without an index is slow to explore.

### 1.3 Main components

The documentation names several components. `capture` reads packets and writes PCAP and session records. `viewer` serves the web interface and APIs. OpenSearch or Elasticsearch stores the session index. The `db.pl` script initializes and upgrades the database. WISE enriches sessions with intelligence data. Cont3xt looks up indicators across sources. Parliament monitors cluster health. Alkeme is a terminal interface for searching and reading sessions.

| Component | Role | Where it runs |
|---|---|---|
| capture | Reads packets, parses protocols, writes PCAP and index records | Sensor near the mirror port or tap |
| viewer | Web interface and REST APIs | Central or per-cluster host |
| OpenSearch or Elasticsearch | Stores indexed session metadata | Database tier |
| WISE | Threat intelligence and enrichment | Service host |
| Cont3xt | Indicator lookup across sources | Service host |
| Parliament | Cluster health dashboard | Operations host |

### 1.4 What Arkime does not do

Arkime indexes and presents what it captures. It does not decrypt ordinary TLS traffic. The architecture page states that encrypted sessions appear as opaque ciphertext. It describes a proof of concept that uses PolarProxy to supply decrypted traffic, and a proof of concept for supplying session keys, but these are special configurations, not a general capability. Do not claim that Arkime reveals encrypted content by default. See [[Encrypted-Traffic-Analysis]].

Arkime also cannot recover traffic that never reached its sensor. A mirror port that drops packets under load, asymmetric routing, or a missing tap produces an incomplete record. [[Network-Forensic-Limitations]] collects these limits.

### 1.5 Supported platforms and versions

The FAQ lists supported operating systems. Current examples include Alpine 3.24 in Arkime 7 and later, Amazon Linux 2023 and 2027, Arch, Debian 12 and 13, EL 9 and 10, Fedora 44 and 45, Ubuntu 22.04, 24.04 and 26.04, and FreeBSD 14 and 15. Amazon Linux 2 and EL 7 are not supported in Arkime 6 and later. Ubuntu 20.04 is not supported in Arkime 6 and later. Support for 32-bit machines has been phased out. A Homebrew tap exists for macOS but is not vetted for production. Containers are supported.

The FAQ at research time listed Arkime 7 RC1 and described 7.x as a release candidate requiring Arkime 6.5.0 or later. Version status changes quickly. Record the exact version used in a case.

### 1.6 Importance in cybersecurity

Network evidence often exists only at the moment of transmission. Logs may survive, but they rarely contain payload. An indexed full capture system lets an investigator pivot from an indicator to sessions and then to packets. Typical uses include incident scoping, command and control investigation, data exfiltration review, and retrospective hunting after a new indicator is learned. See [[C2-Traffic-Analysis]] and [[Data-Exfiltration-Indicators]].

---

## 2. Technical Internals: Capture, Indexing, and Viewer

### 2.1 End-to-end architecture

The diagram shows the flow from mirrored traffic to an exported PCAP. Each box represents a distinct function, and the raw packets stay on the sensor.

```mermaid
flowchart TD
  A["Mirror port or network tap"] --> B["Capture sensor"]
  B --> C["Raw PCAP on sensor disk"]
  B --> D["Parsed session metadata"]
  D --> E["OpenSearch or Elasticsearch index"]
  E --> F["Viewer web interface"]
  F --> G["SPIview and SPIgraph pivots"]
  F --> H["Session detail"]
  H --> I["Fetch packets from sensor"]
  I --> J["Exported PCAP"]
```

The diagram explains why a viewer can be central while PCAP stays distributed. The index is queryable across the cluster. The packets are fetched from the sensor that holds them. An examiner who only has viewer access may see metadata but not payload.

### 2.2 The life of a packet

The FAQ has a section called Life of a Packet. At a high level, capture reads packets from the chosen reader, decodes protocols, builds session state, writes the packet bytes to PCAP, and writes session fields to the index. The official FAQ also states that live capture mode writes records when a session has ended, so a newly started session may not appear immediately. It notes that OpenSearch or Elasticsearch refreshes indices once a minute by default and that a manual refresh is possible.

This delay matters in incident response. An empty search result right after an event does not prove no traffic. The examiner checks the time range, the session timeouts, and the index refresh state.

### 2.3 Readers and packet sources

The architecture guide describes several ways to feed capture. A local mirror port or tap is typical. A network packet broker can load balance traffic across several capture nodes and recombine traffic in high-rate or asymmetric environments. TZSP forwarding is documented for remote devices that can capture but cannot run a full install; capture listens with `pcapReadMethod=tzsp` on UDP port 37008. PCAP-over-IP is used with PolarProxy on TCP port 57012. An SSH pcap stream through a named pipe is documented but explicitly not recommended.

The FAQ states that the pcap and afpacket readers are commonly used and recommends afpacket where possible for capture performance. It also states that a single capture process can listen on multiple interfaces and that multiple capture processes can run on one machine.

### 2.4 Indexed fields and session records

Arkime parses many protocols and stores fields per session. The official documentation includes a supported protocols page and JA4+ fingerprinting guidance. Fields include addresses, ports, packets, bytes, protocol names, DNS information, HTTP details, TLS handshake values, and derived values. A search expression selects sessions. The viewer then shows session detail with the fields and the packet bytes.

The examiner treats each field as an observation produced by a parser. A protocol label is a classification, not proof of intent. Fingerprints such as JA3 or JA4 are leads. Applications change fingerprints after updates and attackers can mimic common values.

### 2.5 SPIview and SPIgraph

The viewer provides pivot views commonly called SPIview and SPIgraph. They aggregate values from indexed sessions so the examiner can see which domains, addresses, certificates, or user agents occur in a result set and select one to narrow the search. Exact labels and layouts vary by version; the concept is a field distribution view linked to session search. Use these views to form hypotheses, then confirm with session detail and PCAP.

### 2.6 PCAP storage and export

The FAQ states that PCAP files are stored on the file system in raw format on the capture machines. It gives `/opt/arkime/raw` as the default directory. The viewer fetches packets from the sensor to display session detail. The Arkime 7 API documentation lists export PCAP as an API capability. The FAQ has a section about exported PCAP files being corrupt or session detail failing, so export must be verified rather than assumed.

An exported PCAP is derived evidence. Record the session identifier, the source sensor, the export time, and a hash of the exported file. Do not treat an export as the original capture.

### 2.7 Configuration and secrets

The architecture guide names settings including `certFile` and `keyFile` for viewer TLS, `elasticsearchBasicAuth` and `elasticsearchAPIKey` for database credentials, and two distinct secrets. `passwordSecret` encrypts stored password hashes. `serverSecret` is the server-to-server key. The guide warns that if `serverSecret` is unset it falls back to `passwordSecret`, tying two keys with different lifetimes together. It recommends different values and periodic rotation of `serverSecret`.

The FAQ names other settings used in health checks and troubleshooting: `bpf` for a capture filter, `viewHost`, `debug`, `saveUnknownPackets`, and `disableParsers`. The `bpf` setting is important in forensics because a filter can intentionally or accidentally exclude traffic.

```json
{
  "default": {
    "viewPort": "8005",
    "elasticsearch": "http://127.0.0.1:9200",
    "pcapDir": "/opt/arkime/raw",
    "bpf": "",
    "passwordSecret": "<secret from secure store>",
    "serverSecret": "<different secret from secure store>"
  }
}
```

Explanation. This illustrative fragment shows the kinds of settings the documentation discusses. It is not a complete configuration file and must not be copied into production. An empty `bpf` value means no capture filter. Real secrets belong in a protected store, not in a note. Record the effective configuration, with secrets redacted, in the case file.

### 2.8 Health checks from the official FAQ

The FAQ gives a diagnostic checklist. It includes checking database health with `curl http://localhost:9200/_cat/health`, checking database initialization with `db.pl ... info`, reaching the viewer on port 8005, reading `viewer.log` and `capture.log`, checking the stats page, disabling `bpf` temporarily, forcing a database refresh, and checking the selected time range.

```bash
# Illustrative health checks from the official FAQ. NOT_TESTED.
curl http://localhost:9200/_cat/health
/opt/arkime/db/db.pl http://127.0.0.1:9200 info
pgrep -lf capture
pgrep -lf viewer
grep arkime_packet_log /opt/arkime/logs/capture.log | tail
```

Explanation. The first command reports database health. The second reports database version and session count. The third and fourth check that capture and viewer processes are running. The fifth checks that packets were processed. Expected output is version and status information, not evidence content. Interpretation: a healthy cluster is a precondition for trusting a search result. A failed check does not prove an incident.

---

## 3. Forensic Analysis: Observation, Interpretation, and Limits

### 3.1 Separating layers

> [!note]+ Observation and interpretation
>
> Observation: Arkime returned 14 sessions matching a domain in a selected time range, and one session's exported PCAP contained a DNS query for that name. Interpretation: the sensor observed those sessions in that window. Unsupported conclusion: a particular person issued the query. Attribution requires endpoint or identity evidence.

### 3.2 Observable evidence

An examiner can observe session records, field values, packet bytes from stored PCAP, sensor names, timestamps, and export hashes. Each has a source. The session record comes from the capture parser. The packet bytes come from the sensor disk. The timestamp comes from the capture host clock. [[Clock-Synchronization]] and [[Timezones]] explain how to treat recorded times.

### 3.3 Supported conclusions

Metadata supports conclusions about communication between endpoints at observed times. PCAP supports conclusions about unencrypted content and handshake metadata. A JA4 fingerprint supports a statement that the handshake had a certain shape. A session with no PCAP available supports only a metadata conclusion.

### 3.4 Unsupported conclusions

Absence of a session is not proof that traffic did not occur. The sensor may not have seen it, a BPF filter may have excluded it, or the index may not have refreshed. A TLS session does not reveal its content. A fingerprint match does not identify a specific tool with certainty. A high byte count does not prove exfiltration without context.

### 3.5 Alternative explanations

A missing time range can result from a timezone error or clock drift. A low packet count can result from a mirror port dropping traffic, a disk queue backup, or a capture filter. The FAQ specifically warns that low packet counts or stale timestamps on the stats page indicate a node problem, and that Disk Q or ES Q values above 50 indicate trouble. These are health observations, not evidence of an attack.

### 3.6 Correlation

Network sessions become stronger when correlated with endpoint logs, DNS logs, and file evidence. A DNS query in PCAP can be compared with [[DNS-Logs]] on the resolver. A TLS certificate can be compared with proxy logs. A beacon interval can be compared with process creation records. [[Event-Correlation]] gives the general method. Every comparison must state the timezone and the clock source.

---

## 4. Practical Implementation: An Authorized Lab Workflow

### 4.1 Objective

Build a single-host Arkime lab, replay or generate traffic into a monitored interface, search sessions, pivot with field views, export one PCAP, and document the result. Use an isolated virtual network with no production traffic.

### 4.2 Prerequisites

A supported Linux distribution, a mirror port or virtual switch span, enough disk for PCAP, and authorization for the test network. The official install guide covers OpenSearch or Elasticsearch, capture, viewer, and the first user. The official Docker guide provides a container path. Follow the version-specific guide rather than copying commands from this note.

### 4.3 Installation path

The documentation points to distribution packages and containers. The repository publishes releases, and the site has an installation guide and a Docker page. Verify the installed version and the database version before collecting evidence.

```bash
# Illustrative verification after installation. NOT_TESTED.
arkime_capture --version
/opt/arkime/db/db.pl http://127.0.0.1:9200 info
curl http://127.0.0.1:8005
```

Explanation. The first command is intended to print the capture version; some builds may not implement that exact flag, so confirm against the installed package. The second prints the database version and session count. The third checks that the viewer answers on port 8005. Expected output is version and status text. Interpretation: these checks establish that the platform is running, not that captured data is complete.

### 4.4 Capturing lab traffic

Send controlled traffic across the monitored interface. Generate a DNS lookup, an HTTP request, and a TLS connection from a lab client. Wait for sessions to close, because the FAQ states that live capture writes records at session end. Force an index refresh if the search is empty.

```bash
# Illustrative refresh from the official FAQ. NOT_TESTED.
curl http://127.0.0.1:9200/_refresh
```

Explanation. This command asks the search database to refresh so new records become visible. It does not create or change evidence. Interpretation: a session appearing after refresh was already captured; refresh only affected visibility.

### 4.5 Searching and pivoting

In the viewer, select a time range that covers the lab activity. Search by a lab domain or address. Use the field distribution views to see which values occur, then select one to narrow the result. Open session detail to see parsed fields. Request the packets for one session and save the export to a working directory.

Expected output. Session rows with fields such as addresses, ports, protocol, and byte counts. Illustrative only:

```text
start time    src        dst        protocol   bytes   sensor
10:02:11      192.0.2.10 198.51.100.2  dns     184     lab-sensor-1
10:02:12      192.0.2.10 198.51.100.5  tls    2813     lab-sensor-1
```

Interpretation. These rows support a statement that the sensor observed connections. They do not identify a user or prove content.

### 4.6 Exporting and hashing PCAP

```bash
# Illustrative only. Export through the viewer or API to a working directory.
sha256sum exported-session.pcap
```

Explanation. The export is produced by Arkime through its interface or API. The hash command is independent and creates a record of the exported file. Expected output is a SHA-256 value. Interpretation: the hash applies to the export, not to the original PCAP on the sensor. Record both if both are retained.

### 4.7 Common errors and responses

| Symptom | Likely cause | Response |
|---|---|---|
| Viewer shows no data but stats show packets | Session not ended, index not refreshed, wrong time range, or a view filter | Wait, refresh, widen the range, clear filters |
| Low packet count on a sensor | Mirror dropping traffic or disk queue problem | Check `capture.log` and stats |
| Stale sensor timestamp | Capture process stalled | Check process and log |
| Search result differs between reviewers | Timezone or saved view difference | Record timezone and view state |
| Exported PCAP fails to open | Export or session detail problem noted in the FAQ | Re-export and validate with [[TShark]] |
| Encrypted session shows no content | Expected TLS behavior | Use endpoint evidence; do not claim content |

---

## 5. Advanced: Scale, Enrichment, and Limits

### 5.1 Scaling horizontally

The architecture guide recommends scaling horizontally by adding capture machines, using a network packet broker in front of them. It also notes that multiple capture processes can run on one host, provided disk input and output do not overwhelm the system. A single-host deployment is recommended only for demonstrations and very low traffic networks. Use a tap rather than a mirror port on high-rate networks because mirror ports may drop traffic.

### 5.2 Security of the platform

The guide recommends viewer TLS, database credentials held in configuration rather than URLs, and two different secret values. It recommends firewall rules around database ports 9200 and 9300 and viewer port 8005. It describes esProxy, which sits between capture nodes and the database so a compromised sensor cannot read or change data it should not. These controls matter in forensic work because an altered index undermines the reliability of search results.

### 5.3 Encryption limits

The architecture guide states that TLS sessions appear as ciphertext. A PolarProxy configuration can stream decrypted traffic to Arkime, and a separate proof of concept covers supplying session keys. Both change the evidence collection method and must be documented. If no decryption was configured, the report states that payload was unavailable. Do not use the presence of a certificate in a handshake as proof of the site's content.

### 5.4 Enrichment and automation

WISE enriches sessions with threat intelligence and local data. Cont3xt provides indicator lookup. The documentation lists a rules file format for tagging, dropping, and truncating traffic, and a tagger plugin that adds tags from lists of addresses, domains, hashes, and URIs. A command socket permits querying and controlling a running capture process. REST APIs support session search and PCAP export, which enables scripted evidence collection with recorded parameters.

Automation must preserve forensic records. A tag is an observation produced by a rule, not a conclusion. A drop rule means traffic was not stored. Record the active rules and filters when a capture is used as evidence.

### 5.5 Retention and derived evidence

PCAP consumes disk. The FAQ covers deletion and expiration behavior. An examiner must preserve relevant PCAP before routine expiration runs. Copy the original PCAP from the sensor to archival storage with a hash, then analyze a working copy. Do not let retention policy delete evidence before it is preserved.

### 5.6 Cross-source correlation

Arkime session times can be aligned with endpoint logs, [[Suricata]] alerts, [[Zeek]] logs, and [[DNS-Logs]]. A JA4 value can be compared with fingerprint records, with the caveat that values change across versions. [[Network-Timeline-Analysis]] describes timeline construction. State which clock each source uses.

### 5.7 Limitations summary

- Arkime only sees traffic delivered to its sensor.
- BPF filters and parser settings can exclude or change what is stored.
- Live capture writes session records when sessions end, and index refresh has a default delay.
- TLS content is not visible without a documented decryption setup.
- Exported PCAP is derived evidence and must be hashed and recorded.
- Field values are parser outputs, not conclusions about intent.
- Absence of a session is weak evidence of absence of traffic.
- Version 7 RC1 status and supported platforms changed during research; verify current release notes.

> [!important]+ Reporting rule
>
> Record the Arkime version, sensor identity, capture reader, interface or tap, BPF filter, active rules, time range with timezone, search expression, session identifiers, export method, and export hash. Separate observation, interpretation, and assumption.

---

## References

- [Arkime FAQ](https://arkime.com/faq) — Arkime project. Accessed 2026-11-27.
- [Arkime Architecture](https://arkime.com/architecture) — Arkime project. Accessed 2026-11-27.
- [Arkime Learn documentation index](https://arkime.com/learn) — Arkime project. Accessed 2026-11-27.
- [Arkime Settings](https://arkime.com/settings) — Arkime project. Accessed 2026-11-27.
- [Arkime GitHub repository](https://github.com/arkime/arkime) — Arkime project. Accessed 2026-11-27.
- [Arkime v7 APIs](https://arkime.com/apiv7) — Arkime project. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE 17-F-002-2.1 Best Practices for Computer Forensic Acquisitions](https://www.nist.gov/osac/standards-library/swgde-17-f-002-21) — SWGDE, OSAC Registry. Accessed 2026-11-27.
