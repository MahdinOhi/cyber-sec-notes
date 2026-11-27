---
title: Windows Event Forwarding
aliases:
  - WEF
  - Event subscriptions
tags:
  - digital-forensics
  - log-analysis
  - windows
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Log Sources
---

# Windows Event Forwarding

> [!info]+ Key idea
>
> Windows Event Forwarding copies selected events from many hosts to a collector. The collector copy may survive after a local log is cleared. An investigator must understand the subscription to know which events were collected.

## 1. Fundamentals

### What Windows Event Forwarding is

Windows Event Forwarding, abbreviated WEF, is a mechanism that collects events from remote computers. A collector subscribes to events. Sources send matching events to the collector. The events arrive in the Forwarded Events channel on the collector.

Two models exist. In a collector initiated subscription, the collector pulls events from sources. In a source initiated subscription, sources pull a subscription from the collector. The source initiated model scales better because the collector does not need to know every host.

### Why forwarding matters

A local Security log is a file an administrator can clear. A collector holds a copy on another system. An attacker who clears the local log may not reach the collector. This makes forwarded events a key source in intrusion cases.

Forwarding also centralizes visibility. An analyst can query one channel for many hosts. A gap in reporting can reveal a host that is offline or compromised.

### Terminology

A subscription is a rule that defines which events to collect. The Event Collector service receives events. The Event Forwarding service sends them. A query filter is an XPath expression that selects events. A source is a host that forwards. A collector is a host that receives.

### A simple example

A subscription may select event 4624 from the Security channel on all workstations. Each matching event appears in Forwarded Events on the collector with the source computer name in the `Computer` field. The observation is a forwarded copy. It does not prove that the local log still holds the event.

> [!note]+ Forwarding is selective
>
> A subscription collects only events that match its filter. A missing event may be outside the subscription. Check the query before calling a gap suspicious.

## 2. Technical Internals

### Subscription models

A collector initiated subscription configures a list of source computers. The collector polls them. This model needs firewall rules and permissions on each source. A source initiated subscription uses a subscription manager address. Sources contact the collector and request the subscription. This model works better with dynamic hosts.

### Query filters

A subscription uses an XPath query. A query may name a channel and one or more event identifiers. A query may also filter on fields. A query that selects only event 4624 will not collect event 4625. An investigator should read the query and record it.

```xml
<QueryList>
  <Query Id="0" Path="Security">
    <Select Path="Security">*[System[EventID=4624 or EventID=4625]]</Select>
  </Query>
</QueryList>
```

The query selects two identifiers from the Security channel. The `Select` element holds the XPath. A more complex query can filter by user or by time.

### Delivery and reliability

Forwarding may use HTTP or HTTPS. A source buffers events when the collector is unavailable. The buffer has a limit. A long outage causes loss. Some configurations use aSyslog or a custom transport. Record the transport and the buffer settings.

```mermaid
flowchart TD
  S["Source host writes event"] --> F["Event Forwarding service"]
  F --> Q{"Matches subscription"}
  Q -->|No| L["Stays in local log only"]
  Q -->|Yes| B["Buffer and send"]
  B --> C["Collector receives"]
  C --> E["Forwarded Events channel"]
  E --> X["Analyst queries collector"]
```

The diagram shows that nonmatching events stay local. Matching events are buffered and sent. The collector writes to Forwarded Events. An investigator needs both the collector and the source logs.

### Computer field and original record

A forwarded event keeps the source computer name. The collector channel holds that field. The record identifier may still refer to the source log. An investigator should preserve the computer name in the timeline. A join on record identifier alone can be wrong across hosts.

## 3. Forensic Analysis

### Observable evidence

The investigator observes events in Forwarded Events. Each has a source computer and a time. The investigator also observes the subscription configuration. The configuration explains coverage.

### Artifact creation and storage

The source writes the event locally. The forwarding service copies it. The collector writes it to Forwarded Events. Rotation may remove the collector copy. A collector has its own log size limit.

### Recovery method

Export Forwarded Events from the collector. Read the subscription query. Group events by source computer. Compare with source logs when available. Look for hosts that stopped reporting.

### Supported and unsupported conclusions

A forwarded event supports the statement that a source reported an event and the collector received it. It does not prove that the source log is intact. It does not prove that all matching events arrived. Delivery gaps are possible.

### Alternative explanations

A reporting gap may be network outage. It may be a subscription change. It may be a host that was decommissioned. State alternatives before calling tampering.

### Reliability and limitations

Forwarding improves survival. It is still selective and may lose events during outages. A collector under attacker control is not useful. Use a collector with separate credentials.

### Correlation

Join forwarded events with source logs by computer, time, and record identifier. See `[[Event-Correlation]]`. A local clear with a surviving forwarded copy is strong evidence of tampering.

## 4. Practical Implementation

### Reading forwarded events

```powershell
# Show forwarded logon events from a collector
Get-WinEvent -LogName ForwardedEvents -FilterXPath "*[System[EventID=4624]]" |
    Select-Object -First 20 TimeCreated, MachineName, Id, Message
```

`Get-WinEvent` reads the channel. `FilterXPath` selects the identifier. `MachineName` shows the source. Expected output is a table. Interpret each row as a forwarded copy.

```powershell
# List event subscriptions on a collector
Get-Subscription | Select-Object Name, Enabled, EventQuery
```

`Get-Subscription` lists subscriptions. Expected output is a table of names and queries. Record the query with the case notes.

### Parsing forwarded events with Python

```python
import json
from Evtx.Evtx import Evtx
from xml.etree import ElementTree as ET

NS = {'e': 'http://schemas.microsoft.com/win/2004/08/events/event'}


def export_forwarded(evtx_path, output_path):
    count = 0
    with Evtx(evtx_path) as log, open(output_path, 'w', encoding='utf-8') as out:
        for record in log.records():
            root = ET.fromstring(record.xml())
            system = root.find('e:System', NS)
            out.write(json.dumps({
                'event_id': system.findtext('e:EventID', namespaces=NS),
                'computer': system.findtext('e:Computer', namespaces=NS),
                'channel': system.findtext('e:Channel', namespaces=NS),
            }, sort_keys=True) + '\n')
            count += 1
    return count
```

The function opens a ForwardedEvents EVTX copy and writes JSON Lines. Expected output is a count. Interpretation: the computer field names the source. Limitations: the function extracts only three fields. Validation status: NOT_TESTED.

## 5. Advanced Topics

### Collector hardening

Give the collector separate credentials. Restrict who can clear its logs. Monitor the collector itself. An attacker who compromises the collector can remove evidence. Forward collector events to a second system where possible.

### Reporting gaps

Track events per source per hour. A host that stops reporting is an alert. A gap may be normal decommissioning. Check the asset inventory. A silent host during an incident deserves attention.

### Anti-forensic indicators

A local clear with a surviving forwarded copy is a strong indicator. A subscription disabled during the incident is another. See `[[Log-Tampering-Indicators]]`.

### Large-scale processing

A collector may receive events from thousands of hosts. Use a common schema. Preserve the source computer. Do not deduplicate across hosts. Two events with the same identifier from different hosts are separate.

## Common mistakes to avoid

Do not assume forwarding collected every event. Read the query. Do not assume delivery was perfect. Check buffer settings. Do not merge events from different hosts without keeping the computer field. Do not ignore the collector's own logs.

## Summary

Windows Event Forwarding copies selected events to a central collector. The collector copy may survive a local clear. Subscriptions use XPath filters. Check the query before interpreting gaps. Preserve the source computer in the timeline. Absence of a forwarded event does not prove that no local event occurred.

## References

- [Windows Event Forwarding documentation](https://learn.microsoft.com/en-us/windows/security/threat-protection/use-windows-event-forwarding-to-assist-in-incident-response) — Microsoft. Accessed 2026-11-27.
- [Event subscriptions documentation](https://learn.microsoft.com/en-us/windows/win32/eventlog/event-subscriptions) — Microsoft. Accessed 2026-11-27.
- [Event 1102 — The audit log was cleared](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-1102) — Microsoft. Accessed 2026-11-27.
- [python-evtx parser](https://github.com/williballenthin/python-evtx) — Willi Ballenthin. Apache License 2.0. Accessed 2026-11-27.
- [Windows Event Log documentation](https://learn.microsoft.com/en-us/windows/win32/eventlog/event-logging) — Microsoft. Accessed 2026-11-27.
