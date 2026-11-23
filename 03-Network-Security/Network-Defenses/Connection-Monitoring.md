---
title: Connection Monitoring
aliases:
  - Connection Analysis
  - Zeek conn.log Analysis
tags:
  - network-security
  - monitoring
  - zeek
  - detection
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Connection Monitoring

> [!info]+ Key idea
>
> Connection monitoring tracks TCP and UDP conversations at the session level: who connected to whom, when, how long, how much data moved, and how the session ended. Zeek's `conn.log` is the canonical source, and its `conn_state` and `history` fields reveal scans, failed connections, long-lived tunnels, and abnormal teardown in a single compact record.

## 1. What Connection Monitoring Adds

Flow records ([[Flow-Monitoring]]) summarise traffic by tuple and counters; connection monitoring adds session semantics. It records whether a TCP handshake completed, which side closed the connection, and the sequence of control flags. This makes it far better than raw flow data for spotting half-open scans, rejected connections, and beaconing.

> [!note]+ TCP states recap
>
> A normal TCP connection progresses through SYN, SYN-ACK, ACK, data transfer, and FIN or RST teardown. See [[TCP-Three-Way-Handshake]] and [[TCP-Connection-Termination]]. Connection monitoring compresses this sequence into a state label and a flag history string.

## 2. Zeek conn.log in Detail

The complete field list is in [[Network-Log-Analysis]]. The fields that matter most for connection monitoring are:

| Field | What it tells you |
|---|---|
| ts, uid | When the connection started; join key to other Zeek logs |
| id.orig_h, id.orig_p | Initiator address and port |
| id.resp_h, id.resp_p | Responder address and port |
| proto, service | Transport and detected application |
| duration | Session length in seconds |
| orig_bytes, resp_bytes | Payload bytes per direction |
| conn_state | Connection outcome category |
| history | Sequence of TCP flags observed |
| orig_pkts, resp_pkts | Packets per direction |
| orig_ip_bytes, resp_ip_bytes | Total IP bytes per direction |

### 2.1 conn_state values

| State | Meaning | Security relevance |
|---|---|---|
| S0 | No reply to SYN | Classic scan or unreachable host |
| S1 | Established, no teardown seen | Long-lived or abruptly ended session |
| S2 | Established, closed by originator | Normal-ish |
| SF | Established and normal termination | Normal |
| REJ | Connection attempt rejected | Closed port or firewall reject |
| RSTOS0 | SYN answered by RST | Port closed |
| RSTR | RST from responder | Connection refused or reset |
| RSTH | RST from originator after handshake | Aborted session |
| SH | SYN-ACK seen but no final ACK | Half-open handshake |
| OTH | No SYN seen | Traffic observed mid-stream |

### 2.2 history symbols

Zeek records flags as a string: `S` (SYN), `h` (SYN-ACK), `A` (ACK), `D` (data), `F` (FIN), `R` (RST), `q` (data from originator with RST), and others. A history of `S` alone means a SYN with no response, a scan indicator. `ShADadF` represents a more complete exchange. The exact symbol set is documented in Zeek's conn.log reference.

## 3. Communication Flow and Observation

```mermaid
sequenceDiagram
    participant C as Client 192.168.56.10
    participant S as Server 192.168.56.20
    participant Z as Zeek sensor
    C->>S: SYN
    S->>C: SYN-ACK
    C->>S: ACK
    C->>S: HTTP GET
    S->>C: HTTP 200 + data
    C->>S: FIN
    S->>C: FIN
    S->>C: ACK
    Note over Z: writes conn.log: state SF, history ShADadFfF
```

The sensor must see both directions to build a complete history. A SPAN port that only mirrors one direction produces misleading states such as `OTH` or `S0`, so sensor placement is part of correct interpretation.

## 4. Practical Analysis Commands

```bash
# Purpose: list connection states and counts from conn.log.
awk -F '\t' '$1 !~ /^#/ {c[$13]++} END {for (s in c) print c[s], s}' \
  /tmp/zeeklogs/conn.log | sort -rn
# Illustrative output:
#   842 SF
#    63 S0
#    12 REJ
# Verify column 13 is conn_state with the #fields header.

# Purpose: find half-open or rejected connections (scan indicators).
awk -F '\t' '$1 !~ /^#/ && ($13=="S0" || $13=="REJ" || $13=="RSTOS0" || $13=="SH") \
  {print $3, $5, $6, $13}' /tmp/zeeklogs/conn.log | head

# Purpose: find the longest-lasting connections.
awk -F '\t' '$1 !~ /^#/ {print $9, $3, $5, $6}' /tmp/zeeklogs/conn.log \
  | sort -rn | head
# Column 9 is duration; verify with #fields.

# Purpose: find hosts with the most distinct destinations.
awk -F '\t' '$1 !~ /^#/ {print $3, $5}' /tmp/zeeklogs/conn.log \
  | sort -u | awk '{c[$1]++} END {for (ip in c) print c[ip], ip}' | sort -rn | head

# Purpose: list busiest TCP conversations from a PCAP with tshark.
tshark -r /tmp/lab.pcap -q -z conv,tcp
```

Common errors: mismatched column indices after a Zeek version change; treating `S0` as proof of a scan when it may be a firewall dropping traffic; ignoring that UDP has no handshake, so conn_state semantics differ. Verification: replay a known lab scan and confirm the states appear. Security implications: connection logs reveal internal relationships; protect them. Cleanup: remove lab outputs.

## 5. Detection Use Cases

- Port scanning: one source, many destination ports or IPs, states `S0` or `REJ`, tiny byte counts, short duration.
- Beaconing: repeated connections from one source to one destination at regular intervals with similar `orig_bytes`.
- Long-lived tunnels: duration far above the baseline with steady bidirectional bytes; see [[Tunneling]].
- Lateral movement: a host connecting to many internal hosts it never contacted before.
- Data exfiltration: `orig_bytes` greatly exceeding `resp_bytes` to a rare destination.
- Firewall bypass: connections to unexpected ports or from zones that should not communicate, relevant to [[East-West-Traffic]] controls.

> [!tip]+ Join with other Zeek logs
>
> Use `uid` to pull the DNS query and HTTP request for a suspicious connection. A connection to an IP is far more meaningful when you can show the domain name that resolved to it.

## 6. Metrics for Connection Monitoring

| Metric | Meaning |
|---|---|
| Connections per second | Activity level; spikes suggest scans or worms |
| Unique destinations per source | Breadth of contact; scan and lateral-movement indicator |
| Ratio of S0/REJ to SF | Failure rate; high values suggest scanning or misconfiguration |
| Median connection duration | Detects long-lived tunnels when exceeded |
| orig_bytes / resp_bytes ratio | Detects exfiltration when skewed heavily outbound |

## 7. Limitations and Failure Scenarios

- UDP connections have no handshake, so state labels are less meaningful.
- Asymmetric routing can cause missing packets and misleading histories.
- Zeek may miss connections during CPU overload; check Zeek's `stats.log`.
- Encryption hides application data but not connection metadata, which remains valuable.
- NAT collapses many clients into one address, distorting per-host counts.

## 7. Connection Lifecycle and State Interpretation

A complete TCP connection has a predictable lifecycle, and each Zeek state corresponds to a point where observation stopped or the protocol changed direction. Understanding that mapping prevents misreading normal events as attacks.

```mermaid
stateDiagram-v2
    [*] --> SYN_SENT: client sends SYN
    SYN_SENT --> ESTABLISHED: SYN-ACK then ACK
    SYN_SENT --> S0: no reply
    SYN_SENT --> REJ: RST from responder
    ESTABLISHED --> SF: FIN exchange completed
    ESTABLISHED --> S1: observation ends before teardown
    ESTABLISHED --> RSTH: originator sends RST
    ESTABLISHED --> RSTR: responder sends RST
```

A state of `S1` is not automatically suspicious. It often means Zeek saw the connection but the session lasted beyond the capture window or the teardown used a method Zeek did not classify. A state of `S0` is more meaningful because it means no reply at all, but a firewall that silently drops packets produces the same observation as a closed port. Always check policy before concluding.

The `history` string adds detail. A history of `S` alone means only a SYN was seen. `Sh` means a SYN-ACK was returned but the final ACK was not seen, which can indicate a half-open handshake or an asymmetric path. `ShA` shows the handshake completed. `D` marks data, `F` marks FIN, and `R` marks RST.

> [!important]+ Asymmetric paths corrupt history
>
> If the sensor sees only the client-to-server direction, it records SYNs but no SYN-ACKs, producing misleading `S0` states at scale. Before investigating a scan, confirm the sensor sees both directions by checking a known good connection's history.

## 8. Worked Example: Finding a Long-Lived Tunnel

Scenario: you suspect a host is maintaining a covert channel ([[Tunneling]]).

1. Sort `conn.log` by duration descending and look for connections far longer than the host's baseline.
2. For each candidate, check byte counts in both directions. A tunnel often has steady, moderate traffic in both directions, unlike a download which is heavily inbound.
3. Check the `service` field. If it says `ssl` or `http` on an unusual port, note the mismatch.
4. Join with `dns.log` on `uid` to find the name that preceded the connection.
5. Check whether the destination address appears in the host's baseline peer list.
6. Confirm with packet-level timing, looking for regular intervals and consistent packet sizes.
7. Document the evidence and recommended action; do not block on this single signal.

## 9. Common Mistakes

- Treating UDP states like TCP states.
- Ignoring sensor placement when interpreting `S0` counts.
- Comparing connection duration without considering protocol; a DNS socket and an SSH session naturally differ.
- Forgetting that NAT merges many clients, so a single IP's connection count may represent many users.
- Overlooking `missed_bytes`, which indicates Zeek could not reassemble all data and may have produced incomplete records.

## 10. Connection Metrics for Dashboards

A useful connection-monitoring dashboard shows: connections per second over time, distribution of `conn_state` values, top sources by distinct destinations, top destinations by connection count, median and p99 duration, and the ratio of outbound to inbound bytes. Together these answer most first-level triage questions without opening a packet capture.

## References

- [Zeek Documentation: conn.log](https://docs.zeek.org/en/master/logs/conn.html) — Zeek, current. Accessed 2026-11-23.
- [Wireshark User Guide: Conversations](https://www.wireshark.org/docs/wsug_html_chunked/ChStatConversations.html) — Wireshark, current. Accessed 2026-11-23.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-23.
- [MITRE ATT&CK: Remote Service Discovery (T1046)](https://attack.mitre.org/techniques/T1046/) — MITRE, current. Accessed 2026-11-23.
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
