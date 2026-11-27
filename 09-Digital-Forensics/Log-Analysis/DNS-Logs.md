---
title: DNS Logs
aliases:
  - Domain Name System Logs
  - DNS Query Log Analysis
tags:
  - digital-forensics
  - log-analysis
  - networking
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Log Sources
---

# DNS Logs

> [!info]+ Key idea
>
> DNS logs record name resolution requests and responses. They show which host asked for which name and when. They reveal command and control patterns and browsing scope. A query does not prove that a connection followed.

## 1. Fundamentals

### What DNS logs are

The Domain Name System, abbreviated DNS, translates names into addresses. A DNS log is a record of a query or a response. The record usually contains a timestamp, the client address, the queried name, the record type, the response code, and the answer. Some logs also include the server address and a transaction identifier.

DNS logs appear in several places. A recursive resolver may write query logs. A client may write its own resolution events. Windows DNS Client events appear in the event log. Security products often generate DNS events from endpoint telemetry. Sysmon event 22 records DNS queries on Windows. Cloud providers write DNS query logs for their networks.

### Why DNS logs matter

DNS is used by almost every network application. Malware uses DNS to find command and control servers. Attackers use DNS for data exfiltration by encoding data in subdomains. Users browse to domains that reveal intent. A DNS log can show the first contact with an attacker-controlled domain even when the connection itself was not captured.

DNS logs also support scoping. A domain that resolves to a known malicious address can be searched across the fleet. A newly registered domain queried by one host is a lead. A long series of queries with random labels suggests an algorithm.

### Terminology

A resolver is a server that answers queries on behalf of clients. An authoritative server holds the official records for a zone. A recursive query asks the resolver to find the answer. A fully qualified domain name, abbreviated FQDN, includes all labels and the root. A resource record is an entry in a DNS zone. Common record types include A for an IPv4 address, AAAA for an IPv6 address, CNAME for an alias, MX for mail, TXT for text, and NS for a name server.

A response code, abbreviated RCODE, describes the result. Code 0 means no error. Code 3 means the name does not exist. Code 2 means a server failure. A negative response still produces a log line. Cache means the resolver answered without contacting an authoritative server. Cached queries may not appear in resolver logs.

### Record types in detail

The record type reveals what the client wanted. An A query asks for an IPv4 address. An AAAA query asks for an IPv6 address. A CNAME query asks for an alias. An MX query asks for mail servers. A TXT query asks for text data. An NS query asks for name servers. A PTR query asks for a name from an address, which is reverse resolution.

Most normal browsing produces A and AAAA queries. A client that queries TXT records for many random names may be tunneling data. A client that queries MX records for many domains may be enumerating mail infrastructure. Keep the type in the timeline. Do not drop it during parsing.

| Type | Meaning | Common in normal traffic | Forensic interest |
|---|---|---|---|
| A | IPv4 address | Yes | Map names to addresses |
| AAAA | IPv6 address | Yes | Map names to addresses |
| CNAME | Alias | Yes | Trace redirect chains |
| MX | Mail server | Sometimes | Enumerate mail systems |
| TXT | Text record | Sometimes | Tunneling indicator |
| PTR | Reverse name | Sometimes | Map addresses to names |
| NS | Name server | Rare from clients | Infrastructure mapping |

### A simple example

```text
2026-11-27T09:14:22Z client=192.0.2.55 query=update.example-cdn.net type=A rcode=0 answer=198.51.100.80
```

This line says that the resolver recorded a query from `192.0.2.55` for `update.example-cdn.net` at 09:14:22 UTC. The answer was an IPv4 address. The observation is a resolution event. It does not prove that the client connected to that address. It does not prove that the domain was malicious. A name can be legitimate and compromised.

> [!note]+ Query is not connection
>
> A DNS query shows intent to resolve a name. It does not show a completed connection. Correlate with firewall flows and endpoint telemetry before concluding that traffic occurred.

### Who writes DNS logs

Several components can write a DNS record. The recursive resolver sees queries from its clients. The authoritative server sees queries from resolvers. The client operating system may write its own event. An endpoint agent may capture the process that made the query. A cloud provider may log queries to its private zones.

Each view is partial. The authoritative server rarely sees the original client. The resolver may not know the process. The endpoint agent may not see queries that bypass the operating system. An investigator who collects one view gets one part of the story. Ask which components were active during the incident window.

### Why DNS is valuable in intrusions

DNS is often allowed through firewalls. Attackers use it for command and control because it is rarely blocked. A compromised host may query a generated domain to find a server. The query appears in the resolver log even when no connection follows. That makes DNS an early warning source.

DNS can also carry data. An attacker may encode stolen data in subdomain labels. Each query sends a small piece. The resolver logs the label. An investigator can detect this by looking for long labels and high query volume. The evidence is the query text, not a payload capture.

### Historical background

Early DNS logs were simple text lines from BIND. Modern resolvers write structured formats. Windows added DNS Client events in later versions. Endpoint tools added DNS events through Sysmon and similar agents. Each source has different visibility.

## 2. Technical Internals

### Common log formats

BIND writes query logs with a client address, a time, a query name, a record type, and a response code. A line may include flags that show recursion. Microsoft DNS writes events to the System channel or to a Debug log file. Sysmon event 22 writes a QueryName, a QueryType, a status, and a process identifier. Cloud DNS logs write JSON with a project, a region, and a client address.

The table below compares common sources.

| Source | Format | Key fields | Limitation |
|---|---|---|---|
| BIND query log | Plain text | Client, time, name, type, response | Verbose and high volume |
| Windows DNS server | Event log or debug file | Client, name, type, response | Debug logging may be off |
| Sysmon event 22 | EVTX | Process, name, type, status | Requires Sysmon installation |
| Cloud provider DNS | JSON | Client, name, response, project | Short retention |

### Resolution flow

A client asks a resolver. The resolver checks its cache. On a miss, it queries authoritative servers. It returns the answer to the client. Each stage may write a record. The client may cache the answer. Later queries may not appear at the resolver.

```mermaid
flowchart TD
  C["Client asks resolver"] --> R{"Cache hit"}
  R -->|Yes| A["Cached answer returned"]
  R -->|No| Q["Resolver queries authoritative server"]
  Q --> B["Answer cached and returned"]
  A --> L["Query log record written"]
  B --> L
  L --> X["Parser normalizes names and times"]
  X --> T["Correlated timeline"]
```

The diagram shows that a cached answer may still produce a log record at the resolver. The authoritative server may see no query at all. An investigator should not expect the same name to appear in every DNS log.

### Record types and what they reveal

A records map names to IPv4 addresses. AAAA records map names to IPv6 addresses. CNAME records point to aliases. TXT records may carry verification text. MX records reveal mail infrastructure. NS records reveal name servers. A query for a rare type may indicate tunneling or reconnaissance.

Algorithmically generated domains produce many similar names. A human browses a few domains. A malware agent may query hundreds of random labels in an hour. Count distinct queried names per client per hour. A high count is a lead. Compare with a baseline.

### Time-to-live and caching

A resource record carries a time to live, abbreviated TTL. The TTL tells resolvers how long to cache the answer. A low TTL means frequent queries. Malware often uses low TTL values to change addresses quickly. An investigator can see repeated queries for the same name at short intervals. This pattern supports a lead but does not prove malicious intent.

### Query logging configuration

A resolver writes logs only when query logging is enabled. BIND requires a logging channel and a category. Windows DNS Server has a debug log that is off by default. A SIEM agent may generate DNS events from endpoint telemetry instead. An investigator must ask which configuration was active. A gap that matches the configuration is a limitation. A gap that contradicts it needs explanation.

Some resolvers log only authoritative answers. Others log every query including cached hits. The difference changes counts. Record the setting with the case notes.

### Response codes in detail

Code 0 means no error. Code 1 means the format was wrong. Code 2 means a server failure. Code 3 means the name did not exist. Code 4 means the query type was not implemented. Code 5 means the query was refused. A run of code 3 responses for similar names suggests domain generation. A run of code 2 responses suggests resolver trouble. Treat codes as observations.

### Storage and retention

DNS logs may live on the resolver, on a collector, or in a cloud service. Device storage wraps quickly. A collector usually holds more. Cloud retention is configurable and often short. Request logs early. Export them with a hash record.

## 3. Forensic Analysis

### Observable evidence

The investigator observes queries, responses, and clients. Useful patterns include a query for a newly registered domain, many random subdomains, a query for a known malicious domain, a query followed by a firewall flow, and a query from a host that should not use that service.

A response code matters. Code 3 means the name did not exist. Repeated code 3 responses for similar names may show domain generation. Code 0 with an answer shows resolution. The answer address can be joined with firewall logs.

### Artifact creation and storage

The resolver writes the record when it handles the query. A collector copies it. Rotation removes old records. A client may hold a cached answer with no log. The DNS log is a record by the resolver, not a full record of client behavior.

### Recording DNS evidence

Record an identifier for each DNS source. Note the resolver name, the path or channel, the collector, the acquisition time, the timezone, and the hash of the working copy. Note whether query logging was enabled. Note the retention period. These fields explain gaps. Keep the record with the chain-of-custody material in `02-Chain-of-Custody/`.

### Worked interpretation example

A DNS log shows fifty queries from `192.0.2.55` for labels such as `a1b2c3d4e5f6.example.net` in ten minutes. All return code 0. A firewall log shows ten outbound flows to the answer address. Sysmon event 22 on a host names a process for the same queries. The observations are three sources with times. The interpretation is that a process on that host queried many generated names and then connected. The assumption is that the same host generated all queries. Check the client address against DHCP records before concluding.

Alternative explanations exist. A security product may generate similar queries. A content delivery client may use many subdomains. The firewall flows may belong to another application. State these alternatives.

### Recovery method

Collect resolver logs, client DNS events, and cloud query logs. Normalize names to lowercase. Strip a trailing dot. Normalize timestamps to UTC. Group by client. Count distinct names. Join answer addresses with firewall flows.

If resolver logs are missing, check endpoint DNS events. Sysmon event 22 can fill the gap. If that is missing too, check firewall logs for port 53 traffic. The absence of a DNS log does not prove that no resolution occurred.

### Supported and unsupported conclusions

A query record supports the statement that a resolver recorded a name from a client. It does not prove that the client connected to the answer. It does not prove that the domain was controlled by an attacker. It does not prove that a person typed the name.

### Working with firewall and web evidence

A DNS answer is an address. That address can be searched in firewall logs. A flow to the answer shortly after the query strengthens a lead. A flow that never appears weakens it. A web log may name the same domain in a Host header. Join on both the name and the time. Keep the query record when the join fails. A failed join is still evidence of intent.

### Alternative explanations

A query for a strange domain may be a security probe by an approved tool. Many random names may come from an advertisement service. A known malicious domain may be blocked before any connection. Ask the owner and check the tool inventory. A resolver may query on behalf of many clients, so the client field matters.

### Reliability and limitations

### Cache effects on evidence

Caching reduces the number of queries that reach a resolver. A client that cached an answer may not query again for hours. A burst of queries may therefore reflect a cache flush rather than new behavior. Check the time to live of the record. Record cache settings when known. A gap caused by caching is not tampering.

### Reliability and limitations

DNS logs are strong for discovering names and weak for proving connections. Encryption does not hide DNS in all cases, but DNS over HTTPS can move queries into encrypted web traffic. A resolver log may then show only the provider name. Record which protocols the environment allows. Static entries in a hosts file bypass DNS entirely. A host with a static entry produces no query.

### Correlation

Join DNS logs to firewall flows by answer address and time. Join to web logs by domain. Join to Sysmon event 22 by process identifier to name the process that queried. See `[[Event-Correlation]]` and `[[Sysmon]]`.

## 4. Practical Implementation

### Command-line inspection

```bash
# Show the most queried names in a BIND query log
grep -oE 'query: [^ ]+' named.log | awk '{print $2}' \
  | sort | uniq -c | sort -nr | head -n 25
```

`grep` extracts query names. `awk` prints the name. Counting ranks names. A high count may be normal for a popular site. Compare with a baseline.

```powershell
# Show Sysmon DNS events from a working EVTX copy
Get-WinEvent -Path 'C:\work\Sysmon.evtx' -FilterXPath "*[System[EventID=22]]" |
    Select-Object -First 20 TimeCreated, Id, Message
```

Event 22 is the Sysmon DNS query event. The message contains the query name and process. Expected output is a table. Interpret each row as a record by Sysmon.

### Python parsing of DNS logs

The script below parses key value DNS records into a CSV timeline. It normalizes names and times and extracts answer addresses.

```python
import csv
import re
from datetime import datetime, timezone

PAIR_RE = re.compile(r'(\w+)=("[^"]*"|\S+)')


def parse_line(line):
    fields = dict(PAIR_RE.findall(line.strip()))
    if not fields:
        return None
    raw = fields.get('time', '')
    stamp = ''
    try:
        stamp = datetime.fromisoformat(raw.replace('Z', '+00:00')).astimezone(
            timezone.utc).isoformat()
    except ValueError:
        stamp = ''
    name = fields.get('query', fields.get('name', '')).lower().rstrip('.')
    return {
        'time_utc': stamp,
        'client': fields.get('client', ''),
        'name': name,
        'type': fields.get('type', ''),
        'rcode': fields.get('rcode', ''),
        'answer': fields.get('answer', ''),
    }


def build_csv(paths, output_path):
    rows = []
    for path in paths:
        with open(path, 'r', encoding='utf-8', errors='replace') as handle:
            for line in handle:
                row = parse_line(line)
                if row:
                    rows.append(row)
    rows.sort(key=lambda r: r['time_utc'])
    with open(output_path, 'w', newline='', encoding='utf-8') as handle:
        writer = csv.DictWriter(handle, fieldnames=list(rows[0].keys()))
        writer.writeheader()
        writer.writerows(rows)
    return len(rows)


if __name__ == '__main__':
    print(f'Wrote {build_csv(["dns.log"], "dns_timeline.csv")} rows')
```

Objective: normalize DNS query records into a CSV timeline. Dependencies: Python 3 standard library. Installation: none. Structure: `PAIR_RE` extracts fields. `parse_line` lowercases names, removes a trailing dot, and converts time. `build_csv` writes sorted output. Execution: run in a working directory with copies of logs. Expected output: a row count. Interpretation: an empty time means a parse failure. Limitations: BIND text lines need a different parser. Validation status: NOT_TESTED.

### Detecting random names

```python
import re
from collections import Counter

HEX_LABEL = re.compile(r'^[a-f0-9]{16,}$', re.I)


def random_labels(rows):
    counts = Counter()
    for row in rows:
        labels = row['name'].split('.')
        for label in labels:
            if HEX_LABEL.match(label):
                counts[row['client']] += 1
    return counts
```

`HEX_LABEL` matches long hexadecimal labels. `random_labels` counts them per client. A high count is a lead. Malware can use other encodings, so this is not complete. Validation status: NOT_TESTED.

### Entropy as a lead

Random looking labels have high character variety. Shannon entropy measures variety in a string. A label with many distinct characters has higher entropy than a word. Compute entropy for the longest label in each name. Compare with a baseline. A high value is a lead, not a finding. Legitimate services use random identifiers too.

```python
import math
from collections import Counter


def entropy(value):
    if not value:
        return 0.0
    counts = Counter(value)
    total = len(value)
    return -sum((n / total) * math.log2(n / total) for n in counts.values())
```

The function computes Shannon entropy in bits per character. `math.log2` gives base two units. `Counter` tallies characters. Expected output is a float. Validation status: NOT_TESTED.

### Parsing BIND text lines

BIND query logs use a different shape. A line may read `client 192.0.2.55 #51234: query: example.net IN A + (192.0.2.1)`. A parser should extract the client, the name, the class, and the type.

```python
BIND_RE = re.compile(r'client (?P<client>\S+) #\d+: query: (?P<name>\S+) (?P<class>\S+) (?P<type>\S+)')

def parse_bind(line):
    match = BIND_RE.match(line)
    return match.groupdict() if match else None
```

`BIND_RE` uses named groups. `parse_bind` returns a dictionary or none. Expected output is a small map. Limitations: BIND formats vary by version. Read a sample first. Validation status: NOT_TESTED.

### JSON output

```python
import json

def write_jsonl(rows, output_path):
    with open(output_path, 'w', encoding='utf-8') as handle:
        for row in rows:
            handle.write(json.dumps(row, sort_keys=True) + '\n')
```

JSON Lines keeps field names. Index the output in a SIEM. Keep the source logs separate. When writing JSON, preserve the raw query name alongside the normalized name. A normalization step may lowercase a name or remove a trailing dot. The raw text supports verification.

### Counting distinct names

```python
def distinct_names(rows):
    result = {}
    for row in rows:
        result.setdefault(row['client'], set()).add(row['name'])
    return {client: len(names) for client, names in result.items()}
```

The function returns the number of distinct names per client. A set removes repeats. A high number is a lead. Compare with a baseline before reporting. Validation status: NOT_TESTED.

## 5. Advanced Topics

### DNS tunneling indicators

Tunneling encodes data in query names. Indicators include very long labels, high query volume for one domain, many unique subdomains, and TXT or NULL record queries. A single indicator is weak. Combine them. Compare query size distributions with a baseline.

### DNS over HTTPS

DNS over HTTPS, abbreviated DoH, carries DNS inside encrypted web traffic. A resolver log may not show the queried name. A firewall may see only a connection to a DoH provider. Endpoint telemetry becomes more important. Record which protocols the environment permits.

### Automation and threat intelligence

Enrich queried domains with intelligence feeds. Record the feed version and query time. A match is a lead. A domain may be newly registered and absent from feeds. Combine with passive DNS data if available. Preserve the original name.

### Anti-forensic indicators

An attacker may clear resolver logs. A gap in query volume suggests loss. Compare with firewall port 53 counts. A mismatch deserves attention. See `[[Log-Tampering-Indicators]]`.

### Cloud DNS

Cloud providers write query logs to monitoring services. Fields include a project, a region, and a client. Preserve the request identifier. See `[[Cloud-Audit-Logs]]`. Export early because retention is short. A cloud private zone may resolve names that do not exist publicly. A query for a private name from an unexpected host may reveal lateral movement.

### Passive DNS and external data

Passive DNS services record how names resolved over time. An investigator can use them to learn when a domain first appeared. A domain registered shortly before the incident is a lead. A domain that resolved to many addresses may be part of a fast flux network. Record the service and query time. Treat external data as supporting evidence. It may be incomplete.

### Split horizon and internal names

Some organizations use different answers for internal and external clients. This is split horizon DNS. An internal name may resolve to a private address. An investigator should collect logs from both internal and external resolvers. A query that appears only in one source may be missed. Document the resolver topology in the case notes.

### Query volume baselines

Build a baseline of queries per client per hour. A normal workstation produces a modest number. A server may produce more. A client with a sudden tenfold increase deserves review. Keep the baseline versioned by software changes. A browser update can change DNS behavior.

### Research and validation

Read the documentation for the resolver version in the case. Parse a small sample by hand and compare with script output. Record the validation result. An unvalidated parser may mishandle a common field. Label its output as preliminary until checked.

### Preserving derived output

DNS timelines are derived evidence. Store them in a working directory. Record the parser name and version. Record the time normalization rule. A later analyst should be able to reproduce the timeline from the source logs. If the parser changes, create a new timeline rather than overwrite the old one. Keep both with labels.

## Common mistakes to avoid

Do not treat a query as a connection. Do not assume all queries reached the resolver. Caching hides repeats. Do not assume a malicious domain means a compromise. Check whether the connection was blocked. Do not ignore response codes. Negative answers are evidence too. Do not drop the record type during parsing. Do not assume that one resolver log covers every client.

## Summary

DNS logs record resolution requests and responses. Sources include resolvers, Windows events, Sysmon, and cloud services. Parse records, normalize names and times, and count distinct names per client. Join answer addresses with firewall flows. Check the logging configuration and caching behavior before calling a gap suspicious. A query shows intent to resolve, not a completed connection. Absence of a DNS log does not prove that no resolution occurred.

A final practical note: keep the raw query name beside the normalized name. A lowercase conversion can hide the original spelling. A trailing dot can matter. Record the resolver configuration with the case notes, including whether query logging was active and which clients used the resolver. These details explain gaps that otherwise look suspicious.

### Reporting DNS findings

A DNS finding should name the client, the queried name, the record type, the response, and the time. It should state whether caching may have hidden earlier queries. It should state whether the client address was translated. It should list a benign explanation for the name. A conclusion that a host was compromised needs independent evidence. A query supports a statement about resolution intent only.

## References

- [RFC 1034 — Domain Names, Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034) — IETF. November 1987. Accessed 2026-11-27.
- [RFC 1035 — Domain Names, Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. November 1987. Accessed 2026-11-27.
- [BIND 9 Administrator Reference Manual](https://docs.isc.org/) — Internet Systems Consortium. Accessed 2026-11-27.
- [Sysmon event 22 documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-92, Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
- [RFC 8484 — DNS Queries over HTTPS](https://www.rfc-editor.org/rfc/rfc8484) — IETF. October 2018. Accessed 2026-11-27.
