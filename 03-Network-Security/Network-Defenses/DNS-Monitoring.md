---
title: DNS Monitoring
aliases:
  - DNS Security Monitoring
  - DNS Log Analysis
tags:
  - network-security
  - monitoring
  - dns
  - detection
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# DNS Monitoring

> [!info]+ Key idea
>
> DNS monitoring examines DNS queries and responses to find malicious activity. Because almost every network interaction begins with a name lookup, DNS is a rich source of evidence: command-and-control domains, domain generation algorithms, tunneling, and scanning all leave distinctive query patterns. Zeek's `dns.log` and Wireshark display filters make these patterns visible.

## 1. Why DNS Is a Goldmine

DNS (Domain Name System, [[DNS]]) translates human-readable names into IP addresses. It is ubiquitous, often allowed through firewalls, and frequently overlooked. Attackers abuse it because it provides a reliable channel that blends with normal traffic. Monitoring DNS gives defenders a view of which names hosts are resolving, which reveals intent even when the subsequent connection is encrypted.

> [!note]+
>
> Protecting DNS itself is a separate topic, [[Secure-DNS]], [[DNS-over-HTTPS]], and [[DNS-over-TLS]]. This note focuses on observing DNS for security, not on configuring encrypted DNS.

## 2. DNS Protocol Refresher

A DNS query contains a transaction ID, flags (including RD, recursion desired), and one or more questions with a name and type (A, AAAA, MX, TXT, and so on). A response echoes the ID and question, includes answer records with TTLs, and sets a response code: 0 (NOERROR), 2 (SERVFAIL), or 3 (NXDOMAIN, name does not exist). DNS usually uses UDP/53; TCP/53 is used for large responses and zone transfers.

Important behaviours for monitoring:

- Caching: resolvers cache answers for the TTL duration, so repeated queries at a client may not reach the authoritative server.
- NXDOMAIN: a high rate suggests DGA or a misconfigured application.
- TXT and NULL records: can carry data, which is why they appear in DNS tunneling.
- Long, random labels: characteristic of algorithmically generated domains.

## 3. Zeek dns.log Fields

See [[Network-Log-Analysis]] for the full table. The fields most used in DNS monitoring are:

| Field | Use in detection |
|---|---|
| ts | Timeline and query-rate calculation |
| id.orig_h | Identify the querying client |
| query | The domain name, for reputation and entropy analysis |
| qtype_name | Unusual types (TXT, NULL) suggest tunneling |
| rcode_name | NXDOMAIN rate suggests DGA |
| answers | Resolved IPs, for correlating with connections |
| TTLs | Very low TTLs can indicate fast-flux infrastructure |

The `uid` field joins a DNS query to the corresponding `conn.log` entry and any `http.log` or `ssl.log` entry, which is essential for investigation.

## 4. Practical Filters and Commands

Assume Zeek 6.x logs and Wireshark 4.x / TShark 4.x.

```bash
# Purpose: list all DNS queries from a lab client with their names.
awk -F '\t' '$1 !~ /^#/ {print $3, $9, $12}' /tmp/zeeklogs/dns.log
# Fields: id.orig_h, query, qtype_name (verify positions with #fields).
# Illustrative output:
# 192.168.56.10 www.example.com A

# Purpose: count queries per client to find abnormally chatty hosts.
awk -F '\t' '$1 !~ /^#/ {c[$3]++} END {for (ip in c) print c[ip], ip}' \
  /tmp/zeeklogs/dns.log | sort -rn | head

# Purpose: find NXDOMAIN responses (possible DGA).
awk -F '\t' '$1 !~ /^#/ && $16 == 3 {print $1, $3, $9}' /tmp/zeeklogs/dns.log
# Verify the rcode column position with the #fields header.

# Purpose: show DNS queries from a prepared capture with tshark.
tshark -r /tmp/lab.pcap -Y 'dns' -T fields -e ip.src -e dns.qry.name -e dns.qry.type

# Purpose: find DNS responses in a capture.
tshark -r /tmp/lab.pcap -Y 'dns.flags.response == 1'
```

Wireshark display filters for interactive work:

| Filter | Purpose |
|---|---|
| `dns` | All DNS traffic |
| `dns.flags.response == 0` | Queries only |
| `dns.flags.rcode == 3` | NXDOMAIN responses |
| `dns.qry.name contains "xyz"` | Names containing a string |
| `dns.qry.type == 16` | TXT queries (often abused) |
| `dns.resp.len > 200` | Large responses, possible tunneling |

Common errors: wrong `awk` column numbers produce nonsense; encrypted DNS (DoH/DoT) hides names from passive monitoring, so a drop in visible DNS may mean clients adopted encryption, not that queries stopped. Verification: compare query counts in Zeek with `tshark` from the same capture. Security implications: DNS logs reveal browsing and can contain personal data; protect them. Cleanup: remove lab outputs.

## 5. Detecting Malicious DNS Patterns

### 5.1 High query rate

A host issuing hundreds of queries per second suggests DGA or a tunneling tool. Compare with a baseline ([[Traffic-Baselines]]). Measure with the `awk` count above or a Python script.

### 5.2 NXDOMAIN storm

DGA malware tries many generated domains, most of which do not exist, producing a high NXDOMAIN rate. The metric is NXDOMAIN responses divided by total responses for a client. A sharp rise is suspicious.

### 5.3 Domain name entropy

Algorithmically generated domains have high character-level entropy and unusual length. Compute Shannon entropy over the characters of the label: H = -sum(p_i * log2(p_i)). A human-readable name such as `www.example.com` has low entropy; `x7q9v2m4p8.example.com` has high entropy. Combine with length and NXDOMAIN rate to reduce false positives.

### 5.4 DNS tunneling

Tunneling ([[DNS-Tunneling]]) encodes data in query names or TXT records. Indicators: very long labels, high query volume to a single domain, unusual record types, and high bytes-out in the corresponding `conn.log` entry. TShark field `dns.qry.name.len` helps find long names.

### 5.5 Rare domains and new domains

A host contacting a domain never seen in the baseline, especially newly registered domains, deserves attention. This usually requires threat intelligence or a local allow-list.

> [!warning]+ Encrypted DNS changes visibility
>
> DNS-over-HTTPS and DNS-over-TLS encrypt queries. Passive DNS monitoring still sees the IP of the resolver and query timing, but not the name. Detection then shifts to flow metadata and endpoint logs. Plan for this rather than assuming DNS is always visible.

## 6. Detection Engineering Example

Rule: alert when a client exceeds 100 queries in 60 seconds AND more than 40 percent are NXDOMAIN AND the average query-name length exceeds 25 characters. This combines rate, failure, and entropy-like features, which is more robust than any single signal. Test it in the lab by generating controlled queries to a local DNS server inside `192.168.56.0/24`, never against public resolvers.

## 7. Metrics Summary

| Metric | Suspicious when | Source |
|---|---|---|
| DNS query rate | Far above baseline | Zeek dns.log, counters |
| NXDOMAIN ratio | Above roughly 40 percent sustained | Zeek dns.log |
| Name entropy | High with long labels | Zeek dns.log |
| Unique domains | Sudden large increase | Zeek dns.log |
| TXT / NULL usage | Unusual for the host | Zeek dns.log |

## 7. Passive DNS and Historical Context

Passive DNS is the practice of recording DNS answers over time to build a historical map of which domain names resolved to which addresses. A single query tells you a name and an address at one moment; months of passive DNS tell you that a domain changed addresses five times in a week, which is a strong fast-flux or infrastructure-rotation indicator.

For a lab, passive DNS can be built from Zeek `dns.log`: store each (query, answer, first-seen, last-seen) tuple in a small table and update the timestamps on repeated sightings. A domain whose answers change frequently deserves investigation. A domain that resolves to an address in your own lab range is expected; one that resolves to an unfamiliar address is not.

> [!note]+ Privacy note
>
> Passive DNS records browsing-related information. Keep the dataset inside the lab, restrict access, and define retention. Do not feed it to external services.

## 8. Worked Example: Investigating a DGA Indicator

Scenario: a workstation generates a high NXDOMAIN ratio and long random-looking domain names between 02:00 and 02:05.

1. Confirm the time range and client from Zeek `dns.log`.
2. Extract all queries from that client in the window with `awk -F '\t' '$1 !~ /^#/ && $3=="192.168.56.10" {print $9}' dns.log`.
3. Compute the NXDOMAIN ratio and the average name length. Both should be far above the client's baseline.
4. Compute character-level entropy for each name using Shannon's formula over the label characters. High values support the DGA hypothesis.
5. Check whether any query succeeded and what address it returned; a successful resolution is where to look next.
6. Join the successful query's `uid` to `conn.log` to find the connection that followed.
7. Check the host for other indicators: unusual processes or persistence, which belong to endpoint investigation rather than network monitoring.
8. Document facts and interpretation separately, and recommend isolation pending verification.

Mitigation in a real network includes sinkholing known malicious domains, restricting DNS egress to approved resolvers, and using [[Secure-DNS]]. Detection without containment leaves the host active.

## 9. DNS Tunneling Inspection

A DNS tunnel encodes data in the query name or in answers. Detection focuses on structure rather than content:

- Very long labels, often close to the DNS limit of 63 characters per label.
- High query volume to a single registered domain.
- Unusual record types such as TXT or NULL used for data transport.
- Low ratio of successful answers to queries, or many unique subdomains under one parent.
- Small, regular request sizes and a steady bidirectional byte pattern in `conn.log`.

In Wireshark, sort by `dns.qry.name.len` to surface long names quickly. Combine with a flow-level view because the bytes moving over UDP/53 will appear in connection records. Be aware that legitimate services also use long DNS names, so a single indicator is not proof.

## 10. Common Mistakes

- Assuming DNS is always visible; encrypted DNS removes names from passive view.
- Alerting on name entropy alone, which flags legitimate random identifiers.
- Ignoring caching, which means low query volume does not prove low activity.
- Forgetting that internal DNS servers are high-value targets and need their own monitoring.
- Comparing query rates across clients with different roles; a resolver and a workstation are not comparable.

## References

- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-23.
- [Zeek Documentation: dns.log](https://docs.zeek.org/en/master/logs/dns.html) — Zeek, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: DNS](https://www.wireshark.org/docs/dfref/d/dns.html) — Wireshark, current. Accessed 2026-11-23.
- [MITRE ATT&CK: Application Layer Protocol - DNS (T1071.004)](https://attack.mitre.org/techniques/T1071/004/) — MITRE, current. Accessed 2026-11-23.
- [NIST SP 800-81 Rev. 2: Secure Domain Name System Deployment Guide](https://doi.org/10.6028/NIST.SP.800-81r2) — NIST, 2013. Accessed 2026-11-23.
