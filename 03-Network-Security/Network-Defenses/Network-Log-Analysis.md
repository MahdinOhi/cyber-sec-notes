---
title: Network Log Analysis
aliases:
  - Log Analysis for Networks
  - Zeek Log Analysis
tags:
  - network-security
  - monitoring
  - logs
  - zeek
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Log Analysis

> [!info]+ Key idea
>
> Network log analysis turns device-generated event records into evidence and alerts. Firewalls, DNS and DHCP servers, IDS/IPS, and Zeek all produce logs with different formats. The analyst's job is to normalise them, correlate across sources, and reconstruct what happened. Zeek's compact connection and DNS logs are among the most useful sources for this work.

## 1. Log Sources in a Network

- Firewall logs: permits, denies, NAT translations, and session teardown. See [[Firewall-Logging]].
- IDS/IPS alerts: signature or anomaly matches with packet context. See [[IDS-Fundamentals]].
- Zeek logs: a family of structured logs summarising connections, DNS, HTTP, TLS, SSL, and more.
- Server logs: DNS queries, DHCP leases, authentication events, and web access logs.
- Device syslog: routing changes, interface state, and configuration changes.

Each source is partial. A firewall sees policy decisions, Zeek sees conversations, and a DNS server sees name resolution. Correlation combines them into a narrative.

```mermaid
flowchart LR
    FW["Firewall logs"] --> NORM["Normalise: parse, timestamp, enrich"]
    ZEEK["Zeek conn.log and dns.log"] --> NORM
    DNS["DNS server logs"] --> NORM
    SYS["Syslog and device logs"] --> NORM
    NORM --> STORE["Log index / SIEM"]
    STORE --> SEARCH["Search and correlation"]
    SEARCH --> ALERT["Alerts and investigations"]
```

## 2. Syslog Basics

Syslog is a standard message format (RFC 5424) with a PRI (priority) value combining facility and severity, a timestamp, a hostname, an application name, and a message. Severity ranges from 0 (emergency) to 7 (debug). Syslog is usually sent over UDP/514 (unreliable) or TCP/514 and TLS/6514 (reliable and encrypted).

> [!warning]+ Log integrity
>
> UDP syslog can be dropped or spoofed. For security logging prefer TCP with TLS and forward logs off the device immediately so an attacker who compromises it cannot delete local evidence.

## 3. Zeek Logs in Depth

Zeek (formerly Bro) is a passive traffic analyser that writes high-level logs. Assume Zeek 6.x. Logs are tab-separated with `#` comment lines, including a `#fields` line that lists column names.

### 3.1 conn.log fields

| Field | Meaning |
|---|---|
| ts | Timestamp of the first packet |
| uid | Unique connection identifier used to join logs |
| id.orig_h / id.orig_p | Source address and port |
| id.resp_h / id.resp_p | Destination address and port |
| proto | Transport protocol (tcp, udp, icmp) |
| service | Detected application protocol (http, dns, ssl) |
| duration | Connection length in seconds |
| orig_bytes / resp_bytes | Payload bytes sent by each side |
| conn_state | Summary of connection state |
| history | Flag sequence, such as `ShADadF` |
| orig_pkts / resp_pkts | Packet counts per direction |
| missed_bytes | Bytes Zeek could not reassemble |

Common `conn_state` values: `S1` (connection established, no teardown), `S2` (established, closed cleanly), `SF` (normal establishment and termination), `REJ` (connection attempt rejected), `RSTOS0` (SYN followed by RST), `RSTR` (RST from responder), `S0` (no reply, common in scans), and `OTH` (no SYN seen). The `history` field encodes flags: `S` SYN, `h` SYN-ACK, `A` ACK, `D` data, `F` FIN, `R` RST.

### 3.2 dns.log fields

| Field | Meaning |
|---|---|
| ts, uid, id.orig_h, id.orig_p, id.resp_h, id.resp_p | Base connection fields |
| proto | Transport protocol |
| trans_id | DNS transaction ID |
| query | Queried domain name |
| qtype / qtype_name | Query type numeric and name (e.g. 1 / A) |
| rcode / rcode_name | Response code (e.g. 3 / NXDOMAIN) |
| AA, TC, RD, RA | DNS header flags |
| answers | List of answer values |
| TTLs | Time-to-live values of answers |

### 3.3 http.log fields

| Field | Meaning |
|---|---|
| ts, uid, id.orig_h, id.resp_h | Base fields |
| method | HTTP method (GET, POST) |
| host | Host header value |
| uri | Requested path |
| user_agent | Client user-agent string |
| status_code / status_msg | HTTP response status |
| request_body_len / response_body_len | Body sizes |
| orig_fuids / resp_fuids | File identifiers linking to extracted files |

The `uid` field is the join key across all Zeek logs. A suspicious `conn.log` entry can be traced to its DNS query and HTTP request by searching for the same `uid`.

## 4. Command-Line Analysis

```bash
# Purpose: list all source/destination pairs from conn.log.
# Syntax: awk -F '\t' 'condition {print fields}' <log>
# -F sets tab as separator; lines starting with # are comments.
awk -F '\t' '$1 !~ /^#/ {print $3, $5, $6, $12}' /tmp/zeeklogs/conn.log | head
# Illustrative output:
# 192.168.56.10 192.168.56.20 443 tcp

# Purpose: count connections by source address.
awk -F '\t' '$1 !~ /^#/ {c[$3]++} END {for (ip in c) print c[ip], ip}' \
  /tmp/zeeklogs/conn.log | sort -rn | head

# Purpose: show only rejected or half-open connections (possible scans).
awk -F '\t' '$1 !~ /^#/ && ($13 ~ /REJ|S0|RSTOS0/) {print $1, $3, $5, $13}' \
  /tmp/zeeklogs/conn.log
# Note: verify column positions with the #fields line before relying on $13.

# Purpose: find NXDOMAIN responses in dns.log.
grep -v '^#' /tmp/zeeklogs/dns.log | awk -F '\t' '$7 == 3 {print $3, $9}'
# Illustrative output:
# 192.168.56.10 random-string.example

# Purpose: show HTTP requests with their user agents.
awk -F '\t' '$1 !~ /^#/ {print $3, $6, $9, $11}' /tmp/zeeklogs/http.log | head
```

Common errors: wrong field numbers produce nonsense, so always check the `#fields` header first; CRLF line endings can break `awk`, so normalise with `dos2unix` if needed; compressed `.gz` logs require `zcat` or `zeek-cut`. Verification: cross-check a count with `wc -l`. Security implications: logs contain internal addresses and hostnames; store them access-controlled. Cleanup: remove lab outputs.

## 5. Step-by-Step Investigation Example

Scenario: a workstation is suspected of scanning the lab subnet.

1. Establish the time window from the alert or complaint.
2. Filter `conn.log` for that source and window; list unique destinations with `awk`.
3. Check `conn_state`: many `S0` or `REJ` entries with `history` `S` only indicate SYN scanning.
4. Confirm with packet data: `tshark -r lab.pcap -Y 'ip.src==192.168.56.10 && tcp.flags.syn==1 && tcp.flags.ack==0'`.
5. Check `dns.log` for unusual queries from the same host at the same time.
6. Correlate with firewall logs to see whether the traffic was blocked.
7. Write a short report with timestamps, field values, and the evidence chain.

## 6. Correlation and SIEM Concepts

A SIEM (Security Information and Event Management system) centralises logs, normalises them, and runs correlation rules that join events across sources. For example: a failed login, followed by a new external destination, followed by a large upload, may indicate account compromise and exfiltration. The same logic can be prototyped in Python ([[Log-Analysis-Automation]]) before being deployed in a SIEM.

> [!tip]+ Use the uid
>
> Zeek's `uid` makes correlation trivial within Zeek. For cross-source correlation, use a common tuple (source IP, destination IP, port, and a timestamp within a few seconds).

## 7. Limitations and Failure Scenarios

- Logs can be lost if UDP syslog is used or if the collector is full.
- Different devices use different timestamp formats and time zones; normalise to UTC.
- Zeek logs only what it sees, so sensor placement matters.
- Parsers break when a vendor changes log format; version-pin your parsers.
- High log volumes require indexing and retention planning.

## 8. Log Normalisation and Enrichment

Raw logs from different devices cannot be compared directly. Normalisation converts them to a common shape: a timestamp in UTC, source and destination addresses, a source and destination port, an event type, and a severity. Enrichment adds context that the log lacks, such as the asset owner, the VLAN name, or whether the destination is internal.

A simple normalised event dictionary in Python might contain:

```python
event = {
    "ts_utc": "2026-11-23T10:15:30Z",
    "src_ip": "192.168.56.10",
    "dst_ip": "192.168.56.20",
    "dst_port": 443,
    "event_type": "connection_attempt",
    "source": "zeek_conn",
    "severity": "info",
}
```

The value of normalisation appears during correlation. A firewall deny and a Zeek `S0` connection describing the same attempt can be joined on source, destination, port, and a timestamp within a few seconds. Without a common shape, that join requires custom code for every device pair.

> [!important]+ Preserve the original
>
> Normalisation is lossy. Keep the original log line alongside the normalised fields so an analyst can always check the source. Never discard raw evidence in the name of tidiness.

## 9. Worked Investigation: From Alert to Timeline

Scenario: a lab IDS alerts on a suspicious DNS query from `192.168.56.10` at 10:15:30.

1. Open the Zeek `dns.log` for that minute and find the query, noting the `uid` and `query` fields.
2. Search `conn.log` for the same `uid` to find the connection that carried the query and its destination IP.
3. Search `http.log` for the same `uid` to see whether a web request followed.
4. Check firewall logs for the destination IP at the same time to see whether the connection was permitted.
5. Check `dns.log` for other queries from the same host in the preceding hour to establish a pattern.
6. Build a timeline: each row has a UTC timestamp, an event, a source, and a confidence note.
7. State what is proven and what is inferred, then decide whether to escalate.

The timeline is the output that matters. It turns scattered log lines into a narrative that another person can review and challenge. This is the same method used in [[Suspicious-Traffic-Detection]].

## 10. Common Mistakes and Failure Scenarios

- Deleting logs to save space before the retention period ends.
- Trusting device timestamps without checking time zone and synchronisation.
- Parsing with hard-coded column numbers and never checking the header after a Zeek upgrade.
- Ignoring gaps in logs; a missing interval may mean an attacker cleared them.
- Treating a single log source as complete evidence.
- Storing logs on the same device that generates them, so compromise removes the evidence.

## 11. Retention and Integrity

Log retention is a balance between investigation needs and cost. A practical approach keeps hot, searchable logs for 30 to 90 days and compressed archives for a year or more, depending on policy. Ensure that collectors forward logs off the generating device in near real time, and use a write-once or append-only store where possible.

Integrity matters as much as availability. Compute hashes of archived log files and verify them periodically. Record who accessed the archive. These controls make the logs usable as evidence rather than just operational data.

## References

- [Zeek Documentation: Logs](https://docs.zeek.org/en/master/logs/index.html) — Zeek, current. Accessed 2026-11-23.
- [Zeek Documentation: conn.log](https://docs.zeek.org/en/master/logs/conn.html) — Zeek, current. Accessed 2026-11-23.
- [RFC 5424: The Syslog Protocol](https://www.rfc-editor.org/rfc/rfc5424) — IETF, 2009. Accessed 2026-11-23.
- [GNU Awk User's Guide](https://www.gnu.org/software/gawk/manual/) — Free Software Foundation, current. Accessed 2026-11-23.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://doi.org/10.6028/NIST.SP.800-92) — NIST, 2006. Accessed 2026-11-23.
