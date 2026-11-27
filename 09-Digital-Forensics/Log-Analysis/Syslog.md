---
title: Syslog
aliases:
  - Syslog Protocol Analysis
  - RFC 3164 and RFC 5424
tags:
  - digital-forensics
  - log-analysis
  - protocol
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Log Sources
---

# Syslog

> [!info]+ Key idea
>
> Syslog is a protocol for sending event messages between systems. It defines how a message is formatted and transported. A forensic examiner reads syslog to understand how records reached a collector and what fields the collector added.

## 1. Fundamentals

### What syslog is

Syslog is a message logging protocol. A device or application sends a short message to a syslog server. The message includes a facility and a severity. The receiving service writes the message to a file or forwards it. The protocol was documented in RFC 3164 and later updated in RFC 5424.

Syslog matters in forensics because it is the transport for many log sources. Network devices, Linux hosts, and security appliances use it. A record in a collector may be the only surviving copy. Understanding the protocol explains which fields came from the sender and which were added by the collector.

### Why syslog matters

A syslog message carries a timestamp and a hostname. Those fields may come from the sender or the collector. A mismatch between them reveals clock or configuration problems. The facility and severity explain the category and urgency. Structured data in RFC 5424 can carry a structured identifier and additional fields.

Syslog also supports forwarding. A local log can be copied to a central server. That copy may survive when the local file is cleared. An investigator should ask which hosts forwarded to which collectors.

### Terminology

A facility is a category of message. Classic facilities include kern, user, daemon, auth, syslog, lpr, mail, news, uucp, cron, authpriv, ftp, and local0 through local7. A severity is a level from 0 to 7. A header is the part of the message that carries time, hostname, and process information. A structured data element is a named field in RFC 5424. A relay is a service that forwards messages.

### Severity levels

| Value | Name | Meaning |
|---|---|---|
| 0 | Emergency | System unusable |
| 1 | Alert | Immediate action needed |
| 2 | Critical | Critical condition |
| 3 | Error | Error condition |
| 4 | Warning | Warning condition |
| 5 | Notice | Normal but significant |
| 6 | Informational | Informational message |
| 7 | Debug | Debugging detail |

An investigator should not assume that severity reflects forensic importance. A low severity message may be important. A high severity message may be noise.

### A simple example

An RFC 3164 message looks like this.

```text
<34>Nov 27 09:14:22 labhost sshd[1842]: Failed password for invalid user admin from 192.0.2.55 port 51234 ssh2
```

The number 34 in angle brackets is the priority. It encodes facility and severity. The value 34 means facility 4 divided by 8 equals 4 with remainder 2. Facility 4 is auth. Severity 2 is critical. The rest of the line follows the older format with no year.

An RFC 5424 message looks like this.

```text
<165>1 2026-11-27T09:14:22.123Z labhost sshd 1842 ID47 [exampleSDID@32473 iut="3"] Failed password
```

The version is 1. The timestamp carries a year and a timezone. The hostname, application name, process identifier, and message identifier follow. The bracketed part is structured data.

> [!note]+ Who added the timestamp?
>
> In RFC 3164 the timestamp comes from the sender. In some deployments the collector adds its own receipt time. Keep both when available. A difference may mean delayed delivery.

## 2. Technical Internals

### Priority calculation

The priority value is a single number. The facility is multiplied by eight and the severity is added. To decode, divide by eight for the facility and take the remainder for the severity. A value of 34 gives facility 4 and severity 2. A value of 165 gives facility 20 and severity 5.

### Message structure differences

RFC 3164 has a timestamp with no year. It uses a hostname, a process name, and a message. RFC 5424 adds a version, a full timestamp, an application name, a process identifier, a message identifier, and structured data. RFC 5424 messages are more reliable for timeline work because the year and timezone are present.

Many devices still send RFC 3164. A parser must support both. Detect the format by looking for a version number after the priority. If the next token is `1`, the message is likely RFC 5424.

### Transport

Syslog commonly uses User Datagram Protocol on port 514. UDP is fast but provides no delivery guarantee. Packets may be lost. Syslog over TCP on port 514 or 601 provides a stream and better reliability. RFC 5426 documents syslog over UDP. RFC 5425 documents syslog over TLS. TLS adds confidentiality and authentication.

```mermaid
flowchart TD
  A["Device creates message"] --> B["Priority and header added"]
  B --> C{"Transport"}
  C -->|UDP 514| D["Collector receives without confirmation"]
  C -->|TCP or TLS| E["Collector receives with session"]
  D --> F["Collector adds receipt time"]
  E --> F
  F --> G["File or index"]
  G --> X["Parser distinguishes sender and collector fields"]
```

The diagram shows two transports. UDP may lose messages. TCP or TLS gives a session. The collector may add a receipt time. An investigator must know which transport was used.

### Relay chains

A message may pass through several relays. Each relay may add or rewrite a field. A hostname may change. A timestamp usually does not. An investigator should map the relay path. A record with an unexpected hostname may have been rewritten by a relay.

### Reliability and delivery

UDP delivery is not guaranteed. A collector may miss messages during congestion. A gap in a syslog stream may be transport loss. A gap in a local file may be rotation or deletion. Do not treat them the same. Record the transport and the collector configuration.

## 3. Forensic Analysis

### Observable evidence

The investigator observes messages with priorities, timestamps, hostnames, and text. The investigator also observes collector configuration. Configuration shows retention and filtering. A collector may drop messages below a severity. A missing low severity message may be policy.

### Artifact creation and storage

The sender creates the message. A transport carries it. The collector writes it to a file or an index. Rotation archives the file. Each step can change the record. A collector that adds a receipt time creates a second timestamp. Keep both.

### Recovery method

Collect original device logs and collector files. Compare counts and time ranges. Parse both formats. Decode priorities. Normalize timestamps. Use the sender timestamp for the timeline. Use the receipt time to study delivery.

### Supported and unsupported conclusions

A syslog message supports a statement about what a sender reported. It does not prove that the event happened exactly as described. It does not prove that the sender hostname was genuine. A device can be configured to send a different hostname.

### Alternative explanations

A missing message may be UDP loss. It may be a collector filter. It may be rotation. A changed hostname may be a relay rewrite. State alternatives before calling tampering.

### Reliability and limitations

Syslog is widely supported but weak on integrity. UDP messages can be lost or forged. A sender can craft any header. TLS improves transport security but does not prove the sender's content. Corroborate with local logs.

### Correlation

Join syslog messages with local host logs and network flows. See `[[Event-Correlation]]`. A message about a service start can be joined with a process event. A message from a firewall can be joined with a flow record.

## 4. Practical Implementation

### Command-line inspection

```bash
# Show messages from the auth facility with severity critical or lower
grep '^<3[0-9]>' /var/log/messages | head -n 20
```

The pattern matches priorities 30 through 39. These correspond to facility 3 with severities 0 through 7. Adjust for the facility in the case. Expected output is a set of lines. Interpret them as reports by senders.

### Python parsing of both formats

```python
import re
from datetime import datetime, timezone

PRI_RE = re.compile(r'^<(?P<pri>\d{1,3})>')
RFC3164_RE = re.compile(
    r'^(?P<mon>[A-Z][a-z]{2})\s+(?P<day>\d{1,2})\s+'
    r'(?P<clock>\d{2}:\d{2}:\d{2})\s+(?P<host>\S+)\s+'
    r'(?P<rest>.*)$')
RFC5424_RE = re.compile(
    r'^(?P<version>\d)\s+(?P<time>\S+)\s+(?P<host>\S+)\s+'
    r'(?P<app>\S+)\s+(?P<pid>\S+)\s+(?P<msgid>\S+)\s+'
    r'(?P<sd>\[.*?\]|-)(?:\s+(?P<msg>.*))?$')
MONTHS = {m: i for i, m in enumerate(
    ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun',
     'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'], start=1)}
FACILITY = {0: 'kern', 1: 'user', 2: 'mail', 3: 'daemon',
            4: 'auth', 5: 'syslog', 10: 'authpriv'}


def parse_syslog(line, year=2026):
    pri_match = PRI_RE.match(line)
    if not pri_match:
        return None
    priority = int(pri_match.group('pri'))
    facility = FACILITY.get(priority // 8, str(priority // 8))
    severity = priority % 8
    body = line[pri_match.end():]
    if body.startswith('1 '):
        match = RFC5424_RE.match(body[2:])
        if not match:
            return None
        parts = match.groupdict()
        stamp = ''
        try:
            stamp = datetime.fromisoformat(
                parts['time'].replace('Z', '+00:00')).astimezone(
                timezone.utc).isoformat()
        except ValueError:
            stamp = ''
        return {'format': 'rfc5424', 'time_utc': stamp,
                'facility': facility, 'severity': severity,
                'host': parts['host'], 'app': parts['app'],
                'message': parts['msg'] or ''}
    match = RFC3164_RE.match(body)
    if not match:
        return None
    parts = match.groupdict()
    stamp = datetime(year, MONTHS[parts['mon']], int(parts['day']),
                     *(int(x) for x in parts['clock'].split(':')),
                     tzinfo=timezone.utc).isoformat()
    return {'format': 'rfc3164', 'time_utc': stamp,
            'facility': facility, 'severity': severity,
            'host': parts['host'], 'app': '', 'message': parts['rest']}
```

Objective: parse both syslog formats into a common structure. Dependencies: Python 3 standard library. Installation: none. Structure: `PRI_RE` decodes priority. Two regular expressions match the formats. `parse_syslog` returns a dictionary. Execution: call the function for each line of a working copy. Expected output: a dictionary or none. Interpretation: a `None` result means the line did not match. Review those lines. Limitations: facility names beyond the small map appear as numbers. Extend the map. The year is a parameter for RFC 3164. Validation status: NOT_TESTED.

### Decoding priority

```python
def decode_priority(value):
    return value // 8, value % 8
```

The function returns facility and severity. For 34 it returns 4 and 2. Validation status: NOT_TESTED.

### JSON output

```python
import json

def write_jsonl(rows, output_path):
    with open(output_path, 'w', encoding='utf-8') as handle:
        for row in rows:
            handle.write(json.dumps(row, sort_keys=True) + '\n')
```

JSON Lines keeps both timestamp fields if the collector adds one. Keep the output separate from source logs.

## 5. Advanced Topics

### Centralized collection

A central collector improves survival. Use a separate account and a different trust domain. An attacker who controls the host may not control the collector. Use TCP or TLS where possible. Record the transport.

### Timestamps and clock drift

A sender with a wrong clock writes wrong timestamps. A collector receipt time can reveal the offset. Compare the two across many messages. A constant offset suggests misconfiguration. A changing offset suggests drift. Record the offset in the case notes.

### Anti-forensic indicators

Indicators include a gap in received messages, a sudden change in facility or severity, a host name that changes, and a collector filter altered during the incident. See `[[Log-Tampering-Indicators]]`.

### Large-scale processing

A collector may receive millions of messages per day. Stream parsing avoids memory problems. Count rejected lines. Keep the raw message in the output. A parser that drops structured data loses fields.

### Research and validation

Read RFC 3164 and RFC 5424 for the exact grammar. Test parsers on synthetic messages. Record validation results. Label untested output as preliminary.

## Common mistakes to avoid

Do not assume the year in an RFC 3164 line. Do not assume the hostname is genuine. Do not assume UDP delivered every message. Do not ignore the collector receipt time. Do not treat severity as forensic importance.

## Summary

Syslog is a message protocol used by many log sources. RFC 3164 lines omit the year. RFC 5424 lines carry a full timestamp and structured data. Decode priority into facility and severity. Keep sender and collector timestamps separate. Correlate with local logs. Absence of a message does not prove that no event occurred.

## References

- [RFC 3164 — The BSD syslog Protocol](https://www.rfc-editor.org/rfc/rfc3164) — IETF. August 2003. Accessed 2026-11-27.
- [RFC 5424 — The Syslog Protocol](https://www.rfc-editor.org/rfc/rfc5424) — IETF. March 2009. Accessed 2026-11-27.
- [RFC 5425 — TLS Transport Mapping for Syslog](https://www.rfc-editor.org/rfc/rfc5425) — IETF. March 2009. Accessed 2026-11-27.
- [RFC 5426 — UDP Transport Mapping for Syslog](https://www.rfc-editor.org/rfc/rfc5426) — IETF. March 2009. Accessed 2026-11-27.
- [NIST SP 800-92, Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
