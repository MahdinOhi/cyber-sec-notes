---
title: Firewall Logs
aliases:
  - Network Firewall Log Analysis
  - Firewall Event Records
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

# Firewall Logs

> [!info]+ Key idea
>
> Firewall logs record decisions about network traffic. They show which flows were allowed or denied and which rule made the decision. They describe packets seen by a device, not the intent of the people who sent them.

## 1. Fundamentals

### What firewall logs are

A firewall is a network security device that controls traffic between zones. A firewall log is a record of a decision made by that device. The decision may be allow, deny, drop, reject, or reset. The record usually carries a timestamp, a source address, a destination address, a protocol, ports, an interface, and a rule name or number.

Firewall logs differ from packet captures. A capture stores packet bytes. A firewall log stores a summary of a decision. The summary is compact and often survives longer. It cannot show payload content. It can show that a connection was attempted.

### Why firewall logs matter

Firewall logs answer scope questions. They show which external addresses contacted a host. They show which internal hosts reached the internet. They show when a policy blocked an attempt. In an intrusion, they may be the only record of outbound command and control traffic. They also help separate noise from relevant activity. A scanner may probe thousands of addresses. A successful connection to one internal host is more important.

Firewall logs support timeline work. A connection at 09:14 may precede a logon at 09:15 on the target host. Joining the two builds a story. See `[[Event-Correlation]]`.

### Terminology

A zone is a logical area with a trust level. An interface is a physical or virtual network port. A rule is a condition that matches traffic and specifies an action. Stateful inspection means the device tracks connection state. Network address translation, abbreviated NAT, rewrites addresses. A five-tuple is the set of source address, source port, destination address, destination port, and protocol that identifies a flow.

A deny drops traffic and usually sends no reply. A reject drops traffic and sends a response such as a TCP reset or an internet control message protocol error. The difference matters in interpretation. A deny may leave the sender waiting. A reject tells the sender the path is blocked.

### A simple example

```text
2026-11-27T09:14:22Z FW-EDGE allow src=192.0.2.55 dst=198.51.100.10 proto=TCP sport=51234 dport=3389 rule=ALLOW_RDP
```

This line says that the device named FW-EDGE allowed a TCP flow from `192.0.2.55` to `198.51.100.10` on destination port 3389 at 09:14:22 UTC. The rule name is ALLOW_RDP. The observation is a decision by the device. It does not prove that a person opened a Remote Desktop session. It does not prove that the source address was not translated.

> [!warning]+ NAT changes attribution
>
> The source address in a firewall log is the address seen by the device. NAT may replace the original address. Check NAT rules before attributing a flow to a host. Look for translated fields in vendor formats.

### Allowed versus denied traffic

Investigators often focus on denied traffic because it looks like an attack. This is a mistake. Denied traffic is common on any internet-facing device. Allowed traffic shows what actually reached the network. A single allowed flow from an unexpected address may matter more than ten thousand denied probes.

The meaning of a deny depends on the rule. A deny at the edge may be the firewall working correctly. A deny from an internal host to the internet may indicate a compromised machine reaching a command server. Map addresses to zones and assets before judging. Keep an asset inventory with the case notes.

### Flow records versus firewall logs

Flow records, such as NetFlow or IPFIX, summarize traffic at routers and switches. Firewall logs record decisions at a control point. The two sources complement each other. A firewall may log only denied traffic while a flow exporter records all conversations. Both survive longer than a packet capture. See `07-Network-Forensics/` for flow concepts.

### Historical background

Early firewalls were simple packet filters that checked headers. Stateful firewalls added connection tracking. Next generation firewalls added application awareness and user identity. Each generation added fields to logs. An investigator must read the vendor field reference for the device in the case.

## 2. Technical Internals

### Common log formats

Vendor formats vary widely. Some write space-separated key value pairs. Some write comma separated values. Some write structured data in JSON. PfSense and many Unix tools use a syslog style line. Cisco devices use a percent coded message with a severity and a facility. Palo Alto and Fortinet devices have their own field names and traffic log types.

A generic key value line may look like this.

```text
time=2026-11-27T09:14:22Z action=allow src=192.0.2.55 dst=198.51.100.10 proto=6 sport=51234 dport=3389 bytes_out=1420 bytes_in=980 rule_id=17
```

The protocol may appear as a number. Internet Assigned Numbers Authority protocol number 6 means TCP. Number 17 means User Datagram Protocol. Number 1 means Internet Control Message Protocol. Keep a mapping in the case notes.

### Log transport

Firewall devices usually send logs over syslog. Syslog over UDP is common but provides no delivery guarantee. Syslog over TCP improves reliability. Some devices use a vendor protocol or an API. The transport affects completeness. A collector that receives UDP may lose packets during congestion. Record the transport in the case notes.

A collector may apply filters. A rule may drop low severity records to save space. An investigator who assumes complete data may misread a gap. Ask the network team for the collector configuration. Keep a copy with the evidence record.

### Fields and their meaning

| Field | Meaning | Forensic use |
|---|---|---|
| Timestamp | Time of the decision | Timeline building |
| Action | Allow or deny | Outcome of the attempt |
| Source address | Address seen at the device | Network correlation |
| Destination address | Target address | Scope and asset mapping |
| Ports | Service endpoints | Identify the application |
| Protocol | Transport protocol | Identify behavior |
| Interface or zone | Path through the device | Locate the segment |
| Rule name or identifier | Policy that matched | Explain why traffic passed |
| Byte and packet counts | Volume of the flow | Identify transfers |
| Session duration | Time from start to end | Identify long connections |

Rule identifiers matter. A flow allowed by a broad any any rule is different from one allowed by a narrow rule. Record rule names in the case notes with a copy of the policy. A policy change during the incident changes the meaning of the logs.

### Stateful logging and session records

A stateful firewall logs a session start and a session end. The end record carries byte counts and duration. Some devices log only the end. An investigator who reads only start records misses transfer volume. A large byte count on an outbound session may indicate data theft.

Some devices log only denied traffic by default. Allowed traffic may be unlogged. This is a common configuration. A gap in allowed records may be policy, not tampering. Check the logging policy before drawing conclusions.

```mermaid
flowchart TD
  S["Host sends packet"] --> D["Firewall receives on interface"]
  D --> M{"Rule match"}
  M -->|Allow| A["Session created and allowed record"]
  M -->|Deny| N["Denied record and drop"]
  A --> E["Session close record with byte counts"]
  A --> C["Collector stores record"]
  N --> C
  E --> C
  C --> T["Correlated timeline"]
```

The diagram shows that allowed traffic may produce two records. Denied traffic produces one. The collector may hold copies. An investigator should collect both device logs and collector copies.

### NAT and translated fields

Network address translation changes addresses in transit. Source NAT hides an internal host behind a public address. Destination NAT maps a public address to an internal server. A firewall log may record both the original and the translated address in separate fields. Vendor names vary. Common labels include `src`, `translated_src`, `nat_src`, `dst`, and `translated_dst`.

An investigator must identify which field holds the address seen by the device and which holds the original address. For attribution, the original address is more useful. For matching with host logs behind the firewall, the translated address may be correct. Record both in the timeline with clear column names.

### Application awareness fields

Next generation firewalls identify applications from traffic patterns. A log may name an application such as a remote access tool or a file sharing service. This field is a vendor classification. It is not proof of the payload. Treat it as a lead. Verify with host evidence.

### Policy logging behavior

A rule may have logging enabled for session start only, session end only, or both. A rule may log only the first packet. Some devices log a deny once per session. Others log every denied packet. This changes counts dramatically. Read the logging settings before comparing volumes across rules.

### Time and synchronization

Firewall clocks drift. A device that is two minutes fast will place its records early in a timeline. Network Time Protocol, abbreviated NTP, reduces drift. Check the device time source. Record the offset if known. Normalize all times to UTC before joining with host logs. A device that lost time synchronization may show a step. A step during the incident window makes order unreliable.

### Storage and retention

Firewall logs may reside on the device, on a syslog server, or in a cloud service. Device storage is often small and wraps quickly. A collector usually holds more history. Retention may be days or weeks. Request logs early. Export them to durable storage with a hash record.

## 3. Forensic Analysis

### Observable evidence

The investigator observes flows. Patterns include many denied attempts from one address, one allowed flow from a new address, outbound traffic to an unusual destination, and a large outbound transfer. Each pattern is a set of records. The interpretation comes later.

Denied traffic can be noise. A public firewall receives constant scanning. Allowed traffic from an unexpected address deserves more attention. A large outbound flow to an unknown host may indicate exfiltration. Check the destination against threat intelligence and against the asset inventory.

### Artifact creation and storage

The device creates a record when a session matches a logging rule. A collector copies it over syslog or an API. Rotation and retention delete old records. A device reboot may lose local logs. A collector copy is usually more durable.

### Recording firewall evidence

Record an identifier for each log source. Note the device name, the interface or zone, the collector path, the acquisition time, the timezone, and the hash of the working copy. Also record a copy of the rule set that was active during the incident. A rule name without its definition has little meaning. Keep the policy backup with the case notes.

### Worked interpretation example

A firewall log shows a denied TCP flow from `203.0.113.9` to an internal host on port 22 at 09:10 UTC. At 09:11 an allowed flow from the same address to port 443 appears. At 09:12 a Windows event 4624 with logon type 10 appears on a different host. The observations are three records from three sources. The interpretation is that a probe was followed by an allowed connection and a remote logon. The assumption is that the same actor controlled both connections. Check NAT and the target addresses before joining them.

An alternative explanation is possible. The allowed flow may be an outbound web request from a different user. The logon may belong to an administrator working remotely. The addresses may be shared through NAT. State these alternatives before concluding.

### Recovery method

Collect device logs and collector logs. Normalize field names into a common schema. Normalize timestamps to UTC. Build a flow table. Group by source, destination, and port. Look for bursts and for large transfers. Join with host authentication and process events.

If logs are missing, ask the network team for the policy. Check whether logging was enabled for the relevant rule. Check the collector retention. The absence of a flow record does not prove that no traffic occurred.

### Supported and unsupported conclusions

A record supports the statement that the device made a decision about a flow. It does not prove that the payload was benign or malicious. It does not prove that the source address belonged to a specific person. It does not prove that the connection succeeded end to end. A firewall may allow a SYN packet while the server refuses the session.

### Alternative explanations

A denied burst may be a misconfigured client. An allowed flow to a new destination may be a cloud service used by a legitimate application. A large transfer may be a backup job. Check change records and ask the owner before calling traffic malicious.

### Ports and service mapping

Port numbers suggest services but do not prove them. Port 443 usually means HTTPS. Port 3389 usually means Remote Desktop. An attacker can run any service on any port. Encryption hides the protocol. A next generation firewall may classify the application. Treat the classification as a lead. Verify with host evidence.

Well known ports range from 0 to 1023. Registered ports range from 1024 to 49151. Dynamic ports range from 49152 to 65535. A connection to a high destination port may be a peer to peer tool or a custom service. Keep the port in the timeline without a hasty label.

### Reliability and limitations

Firewall logs are strong for network scope and weak for payload detail. They depend on logging policy. NAT hides original addresses. Encryption hides content. A device under attacker control may stop logging. Corroborate with host evidence and with flow records from other devices.

### Correlation

Join firewall records to DNS logs by address and time. Join to web logs by address and port. Join to Windows events by source address in logon records. See `[[Endpoint-Network-Correlation-Lab]]`. A useful sequence is a DNS query for a domain, a firewall flow to its address, and a process creation event on the host.

## 4. Practical Implementation

### Command-line inspection

```bash
# Show denied flows from a key value firewall log
grep 'action=deny' firewall.log | head -n 30
```

`grep` selects deny records. `head` limits output. Expected output is a set of lines. Interpret each line as a decision by the device.

```bash
# Rank destination ports by number of allowed flows
grep 'action=allow' firewall.log | grep -oE 'dport=[0-9]+' \
  | sort | uniq -c | sort -nr
```

The command extracts destination ports and counts them. A high count on a common port may be normal. A rare port may deserve review. Compare with a baseline.

### Python parsing of firewall logs

The script below parses key value firewall logs into a common CSV schema. It normalizes protocol numbers and timestamps. It extracts addresses and ports.

```python
import csv
import re
from datetime import datetime, timezone

PAIR_RE = re.compile(r'(\w+)=("[^"]*"|\S+)')
PROTOCOL = {'6': 'TCP', '17': 'UDP', '1': 'ICMP', '58': 'ICMPv6'}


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
    proto = fields.get('proto', '')
    return {
        'time_utc': stamp,
        'action': fields.get('action', ''),
        'source': fields.get('src', ''),
        'destination': fields.get('dst', ''),
        'sport': fields.get('sport', ''),
        'dport': fields.get('dport', ''),
        'protocol': PROTOCOL.get(proto, proto),
        'rule': fields.get('rule', fields.get('rule_id', '')),
        'bytes_out': fields.get('bytes_out', ''),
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
    print(f'Wrote {build_csv(["firewall.log"], "fw_timeline.csv")} rows')
```

Objective: normalize firewall key value records into a CSV timeline. Dependencies: Python 3 standard library. Installation: none. Structure: `PAIR_RE` extracts key value pairs. `PROTOCOL` maps numbers to names. `parse_line` builds a row. `build_csv` writes sorted output. Execution: run the script in a working directory. Expected output: a row count. Interpretation: an empty time field means the timestamp did not parse. Check those rows. Limitations: vendor formats differ. Adjust the key names after reading a sample. Validation status: NOT_TESTED.

### Filtering and volume analysis

```python
from collections import defaultdict


def bytes_by_destination(rows):
    totals = defaultdict(int)
    for row in rows:
        try:
            totals[row['destination']] += int(row['bytes_out'] or 0)
        except ValueError:
            continue
    return dict(totals)


def unusual_destinations(rows, threshold):
    totals = bytes_by_destination(rows)
    return {dst: total for dst, total in totals.items() if total >= threshold}
```

`bytes_by_destination` sums outbound bytes using a dictionary. `unusual_destinations` returns destinations above a threshold. `defaultdict` avoids a key check. The `try` block skips bad values. Expected output is a dictionary. Interpretation requires a baseline. A single large backup can dominate the result.

### Parsing syslog style firewall lines

Many devices send key value records through syslog. A prefix adds a timestamp, a hostname, and a process name. The script below strips the prefix before parsing.

```python
import re

PREFIX_RE = re.compile(
    r'^(?P<mon>[A-Z][a-z]{2})\s+(?P<day>\d{1,2})\s+'
    r'(?P<clock>\d{2}:\d{2}:\d{2})\s+(?P<host>\S+)\s+.*?:\s*(?P<body>.*)$')


def strip_syslog_prefix(line):
    match = PREFIX_RE.match(line.rstrip('\n'))
    return match.group('body') if match else line.strip()
```

`PREFIX_RE` captures the syslog header and the body. `strip_syslog_prefix` returns only the body. Feed that body into the `parse_line` function shown earlier. Limitations: the pattern assumes a classic syslog header. RFC 5424 headers need a different pattern. Validation status: NOT_TESTED.

### Duration and byte analysis

Session end records carry duration. A short session that transfers many bytes may indicate a bulk download. A long session with little traffic may indicate a dormant tunnel. Compute both metrics per session. Compare with normal application behavior. Keep the original fields in the timeline.

### JSON output

```python
import json

def write_jsonl(rows, output_path):
    with open(output_path, 'w', encoding='utf-8') as handle:
        for row in rows:
            handle.write(json.dumps(row, sort_keys=True) + '\n')
```

JSON Lines preserves field names and is easy to index. Keep the output separate from the source. Record the parser version in the case notes.

## 5. Advanced Topics

### Automation and baselines

Learn normal traffic patterns per site. Alert on a new destination or a rare port. Keep the baseline versioned with the policy. A policy change can make old baselines invalid. A sudden drop in log volume may mean logging stopped. Treat it as an alert.

### Large-scale processing

A fleet of firewalls produces large volumes. Use a central collector with a common schema. Keep the original record alongside the normalized fields. A normalizer may drop a vendor field that later proves important. Preserve the raw text.

### Anti-forensic indicators

An attacker with device access may disable logging for a rule. Indicators include a gap in records, a rule with logging turned off, a collector that stops receiving data, and a device configuration changed during the incident. Compare with the policy backup. See `[[Log-Tampering-Indicators]]`.

### Cloud firewalls and security groups

Cloud providers log flow decisions in provider services. Fields differ from on-premises devices. A cloud flow log may record only accepted traffic. Record the configuration. Preserve the flow log identifier for provider queries. See `[[Cloud-Audit-Logs]]`. Cloud security groups often have no deny log at all. The absence of a record is expected.

### Host firewalls

Host based firewalls run on the endpoint. Linux uses `iptables`, `nftables`, or `firewalld`. Windows Defender Firewall writes events to the Windows event log. Host firewall logs supplement network device logs. They can show traffic that never crossed a network firewall. Collect them when the case involves lateral movement.

### Threat intelligence enrichment

An analyst may enrich destination addresses with threat intelligence. A match supports a lead. It does not prove malicious activity. Intelligence feeds contain errors and stale entries. Record the feed name, version, and query time. Keep the raw address in the timeline. A later feed version may change the result.

Enrichment also has privacy implications. Do not send internal addresses to a public service without authorization. Use an approved internal service or a local feed.

### Incident scope from firewall data

To scope an incident, list every external address that communicated with the affected host. Sort by first and last seen time. Mark addresses that appear in threat intelligence. Mark addresses that appear in authentication logs. The result is a set of leads, not a list of attackers. Verify each lead with host evidence.

A common error is to treat the first denied probe as patient zero. Scanning is constant. The first successful allowed connection is usually more important. State why a particular address was selected for deeper analysis.

### Research and validation

Read the vendor reference for the device version in the case. Parse a small sample by hand and compare with the script output. Record the validation. An unvalidated normalizer produces misleading counts. Label its output as preliminary until checked.

Test the normalizer on records with missing fields. A vendor may omit a port for certain protocols. A parser that assumes every field exists will fail. Handle missing values explicitly. Count them so the analyst knows the data quality.

### Device time zones and log collectors

A collector may rewrite timestamps when it receives a record. Some devices send local time. Others send UTC. Some syslog collectors add their own receipt time. A record may therefore carry both an event time and a receipt time. Keep both. The event time supports the timeline. The receipt time shows when the collector saw the record. A large gap between them may indicate a delivery delay.

### Comparing device and collector copies

A collector copy is useful when device storage has wrapped. Compare counts and record identifiers. A device may log a session that the collector dropped. A collector may record a record that the device lost during reboot. Treat differences as findings to investigate, not as errors to ignore.

## Common mistakes to avoid

Do not assume the source address is the original host. Check NAT. Do not read only denied traffic. Allowed flows carry the evidence of successful access. Do not ignore byte counts. A small session may be more important than a large one, but volume helps find transfers. Do not assume logging covered all rules. Check the policy. Do not trust a vendor application label without host corroboration. Do not compare volume across rules without knowing the logging settings.

## Summary

Firewall logs record allow and deny decisions with addresses, ports, protocols, and rule identifiers. Formats differ by vendor. Parse with a matching normalizer, map protocol numbers, and normalize time to UTC. Use byte counts for transfer analysis. Correlate with DNS, web, and host evidence. Check NAT and logging policy before judging a gap. Absence of a flow record does not prove that no traffic occurred.

A final practical note: keep the raw line beside every normalized row. A normalizer may drop a vendor field that later matters. Record the rule set version used during the incident window. A policy change changes the meaning of every decision record. Preserve the device clock setting with the case notes.

### Reporting firewall findings

A firewall finding should name the decision, the addresses, the ports, the time, and the rule that matched. It should state whether NAT was in effect. It should state whether logging was enabled for that rule. It should list an alternative explanation for the flow. A conclusion about intent needs host evidence. A flow alone supports a statement about traffic, not about a person.

A device log and a collector log both deserve a place in the evidence inventory. Record each with its own identifier, hash, and acquisition time. Keep them separate throughout the analysis.

## References

- [NIST SP 800-92, Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
- [RFC 3164 — The BSD syslog Protocol](https://www.rfc-editor.org/rfc/rfc3164) — IETF. August 2003. Accessed 2026-11-27.
- [IANA protocol numbers registry](https://www.iana.org/assignments/protocol-numbers/protocol-numbers.xhtml) — IANA. Accessed 2026-11-27.
- [pfSense log documentation](https://docs.netgate.com/pfsense/en/latest/logs/index.html) — Netgate. Accessed 2026-11-27.
- [Cisco ASA logging documentation](https://www.cisco.com/) — Cisco. Accessed 2026-11-27.
- [Python documentation: defaultdict](https://docs.python.org/3/library/collections.html) — Python Software Foundation. Accessed 2026-11-27.
- [NIST SP 800-41 Rev. 1, Guidelines on Firewalls and Firewall Policy](https://csrc.nist.gov/pubs/sp/800/41/r1/final) — NIST. September 2009. Accessed 2026-11-27.
