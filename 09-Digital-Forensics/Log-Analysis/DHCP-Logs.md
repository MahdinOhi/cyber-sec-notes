---
title: DHCP Logs
aliases:
  - Dynamic Host Configuration Protocol Logs
  - DHCP Lease Log Analysis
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

# DHCP Logs

> [!info]+ Key idea
>
> DHCP logs record the assignment of network addresses to devices. They link a Media Access Control address to an internet protocol address at a point in time. That link supports attribution. It does not prove that a person used the device.

## 1. Fundamentals

### What DHCP logs are

The Dynamic Host Configuration Protocol, abbreviated DHCP, assigns network settings to devices. A DHCP server gives a client an internet protocol address, a subnet mask, a default gateway, and domain name system settings. The server writes a record for each step. The main steps are discover, offer, request, and acknowledge. A common shorthand is DORA.

A DHCP log is a record of one of these steps. The record usually contains a timestamp, a client identifier, a Media Access Control address, an assigned address, a lease duration, and a server identifier. The client identifier may be the hardware address or a value sent by the client.

### Why DHCP logs matter

DHCP logs answer a question that other logs cannot. They show which device held an address at a time. An authentication log may show a login from `192.0.2.55`. A DHCP log can show which network interface card held that address. That helps an investigator move from an address to a device.

DHCP logs also show rogue activity. An unexpected server may hand out addresses. A device that requests many addresses in a short time may be scanning. A client identifier that changes rapidly may indicate spoofing.

### Terminology

A lease is a temporary assignment of an address. A lease duration is the time the assignment remains valid. Renewal is the process of extending a lease. A Media Access Control address, abbreviated MAC address, is a hardware identifier at the data link layer. A client identifier is a value that the client sends to identify itself. A scope is a range of addresses that a server may assign. A relay agent forwards DHCP messages across networks.

### What a lease record contains

A lease record combines several identifiers. The hardware address identifies the network interface. The client identifier may repeat the hardware address or carry a different value. The assigned address is the internet protocol address. The lease start and end times bound the assignment. The server identifier names the server that answered. The host name is a value reported by the client.

Investigators should keep all identifiers. A case may require moving from an address to a hardware address and then to an asset record. Dropping the client identifier loses a possible link. Keeping the host name helps when the asset inventory uses names.

| Field | Meaning | Reliability |
|---|---|---|
| Hardware address | Reported interface identifier | Can be changed by software |
| Client identifier | Value sent by the client | Can be changed by software |
| Assigned address | Address given to the client | Reliable if the log is intact |
| Lease times | Start and end of assignment | Depends on clock accuracy |
| Host name | Client reported name | Not verified |
| Server identifier | Server that answered | Reliable if the log is intact |

### A simple example

```text
Nov 27 09:14:22 dhcpd: DHCPACK on 192.0.2.55 to 00:11:22:33:44:55 via eth0
```

This line says that the server acknowledged address `192.0.2.55` for hardware address `00:11:22:33:44:55` at 09:14:22. The observation is a server record. It does not prove that the device was physically present. It does not prove that a specific person used it. A spoofed hardware address can produce the same line.

> [!warning]+ MAC addresses can change
>
> A client can change its reported hardware address. A virtual machine can generate a new one on each boot. Treat a MAC address as a reported identifier, not a permanent identity.

### Historical background

DHCP replaced the Bootstrap Protocol. Early servers wrote simple text logs. Modern servers write structured records. Windows DHCP servers write events and audit files. Cloud providers write logs for virtual networks. Each source has different fields.

## 2. Technical Internals

### The DORA exchange

A client broadcasts a discover message. A server replies with an offer. The client broadcasts a request for that offer. The server sends an acknowledgement. The client then holds the address for the lease duration. A renewal happens at half the lease time. The server writes records at several steps.

```mermaid
flowchart TD
  C["Client broadcasts discover"] --> S["Server sends offer"]
  S --> R["Client broadcasts request"]
  R --> A["Server sends acknowledgement"]
  A --> L["Server writes DHCPACK record"]
  L --> X["Parser links MAC to address and time"]
  X --> T["Correlated timeline"]
```

The diagram shows one exchange. An investigator should look for the acknowledgement because it confirms assignment. Discover messages alone do not prove that an address was assigned.

### Log formats by platform

A Linux `dhcpd` server writes lines such as `DHCPDISCOVER from 00:11:22:33:44:55 via eth0` and `DHCPACK on 192.0.2.55 to 00:11:22:33:44:55`. Windows DHCP servers write audit files under `%SystemRoot%\System32\dhcp\` with comma separated fields. The fields include date, time, description, IP address, host name, hardware address, and user name. Windows also writes events to the System channel.

Cloud providers write JSON records with a client identifier, an assigned address, a subnet, and a time. Some providers record only allocations and releases. Check the provider documentation for the exact fields.

### Windows DHCP audit files

Windows DHCP servers write audit files under `%SystemRoot%\System32\dhcp\`. The files are comma separated. A row may read `2026-11-27,09:14:22,DHCPACK,192.0.2.55,hostname,00-11-22-33-44-55`. The description field names the message type. The hardware address uses hyphens rather than colons. A parser must normalize separators.

Windows also writes events to the System channel. Those events may have a different level of detail. Collect both. The audit file may hold records that were never written as events.

### Lease files and persistence

A DHCP server keeps a lease database. On Linux this is often `/var/lib/dhcp/dhcpd.leases`. On Windows it is a binary database under the DHCP directory. The lease file may hold records beyond what the log keeps. It shows current and past leases. Collect it with the logs. Treat it as evidence and hash the copy. A lease file is overwritten more often than a log file. Copy it before any service action.

### Lease duration and renewal

A lease has a duration. The client renews at half the duration. A server log shows renewal messages. A client that never renews may have left the network. A client that renews too often may be misconfigured. An attacker may request short leases to churn addresses. Record the duration from the server configuration.

### Scope and exclusions

A scope is a range of assignable addresses. Exclusions remove addresses from the range. A reservation assigns a fixed address to a hardware address. An investigator should collect the scope configuration. It explains why an address appears. A reserved address for a printer is not suspicious. An address outside the scope may indicate a rogue server or a static host.

### Message types in detail

Discover is a broadcast from a client looking for a server. Offer is a server response with a proposed address. Request is the client asking for a specific offer. Acknowledgement confirms the assignment. Negative acknowledgement refuses it. Release is sent when the client gives up the address. Inform asks for settings without an address.

An investigator should count each type. A host with many discovers but few acknowledgements may be failing to get an address. A host with many releases may be unstable or testing. A negative acknowledgement may mean the address was already in use. Keep the type as a column in the timeline.

### Relay agents and options

A relay agent forwards DHCP messages between networks. The server log may show the relay address instead of the client's network. Option 82 carries circuit and remote identifiers. These fields help locate a physical port. Record them when present. A relay may add its own identifier to each record.

DHCP option 12 carries a host name. A client may send a name that helps attribution. The name is client-controlled. Do not treat it as verified identity. Option 55 lists requested parameters. A client that requests an unusual set may be a custom tool.

### Time and timezone

 DHCP servers often log local time. Some write UTC. Record the server timezone in the case notes. Normalize to UTC before joining with other sources. A lease that crosses a daylight saving change may appear twice or be missing an hour.

## 3. Forensic Analysis

### Observable evidence

The investigator observes assignments, renewals, and releases. Useful questions include which device held an address, when the lease started, how long it lasted, and whether the same device held other addresses. A device that moves between addresses may be normal roaming. It may be an attacker changing identity.

A rogue server log may show acknowledgements from an unexpected source. Clients may record which server responded. Collect client logs when available.

### Artifact creation and storage

The server writes a record at each step. Rotation archives old files. A collector copies records off-host. The lease database changes in place. An investigator should copy the lease file before any service restart. A restart may rewrite it.

### Recording DHCP evidence

Record an identifier for each source. Note the server name, the path or channel, the collector, the acquisition time, the timezone, and the hash of the working copy. Note the scope configuration and the lease duration. Keep the record with the chain-of-custody material in `02-Chain-of-Custody/`. A scope change during the incident changes the meaning of assignments.

### Worked interpretation example

An authentication event on a Windows host records a successful logon from `192.0.2.55` at 09:15 UTC. A DHCP log shows an acknowledgement for that address to hardware address `00:11:22:33:44:55` at 09:14. An asset inventory names that hardware address as a conference room laptop. The observations support a narrow chain. The interpretation is that the logon likely came from that laptop. The assumption is that the hardware address was not spoofed and that the lease was still active. Check the lease end time and ask the owner before concluding.

An alternative explanation is possible. A virtual machine may use the same hardware address. A client may report a changed address. The address may have been reassigned between the lease and the logon. State these alternatives.

### Recovery method

Collect server logs, lease databases, Windows audit files, and cloud records. Normalize time to UTC. Build a table with address, hardware address, host name, start, and end. Sort by address and time. Look for conflicts where two devices held the same address.

If server logs are missing, check client systems. Windows clients write DHCP events. Linux clients may write NetworkManager logs. The absence of a DHCP log does not prove that no address was assigned.

### Supported and unsupported conclusions

A DHCP record supports the statement that a server assigned an address to a reported identifier. It does not prove that the hardware address was genuine. It does not prove that a person used the device. It does not prove that the device still held the address later.

### Alternative explanations

A changed hardware address may be a new virtual machine. A short lease may be a network test. A rogue server may be a legitimate device configured by a user. Ask the network team before calling it malicious.

### Time precision and lease boundaries

A lease record has a start time. The end time may be inferred from the duration. A device may release a lease early. A release record marks the end. An investigator should not assume that the lease lasted the full duration. Look for release messages. A gap between release and a new acknowledgement may mean the device left the network.

Clock accuracy matters. A server that is fast by a minute places assignments early. Compare with authentication events on the same host. If every DHCP event precedes the logon by an impossible margin, suspect clock drift. Record the offset in the case notes.

### Reliability and limitations

DHCP logs are strong for address mapping inside a controlled network. They are weak outside it. They do not cover static addresses. A device with a static address never requests a lease. A virtual private network client may receive an address from a different system. Document these gaps.

### Correlation

Join DHCP logs to authentication logs by address and time. Join to firewall logs by address. Join to web logs by address. See `[[Event-Correlation]]`. A useful join is a Windows logon from an address, a DHCP lease for that address, and a hardware address that matches an asset inventory.

Another useful join uses the host name. A client reported host name may match a name in an endpoint inventory. The name is client-controlled, so treat the match as a lead. Combine it with the hardware address to raise confidence. A mismatch deserves review but may reflect a renamed device.

## 4. Practical Implementation

### Command-line inspection

```bash
# Show acknowledgement lines from a dhcpd log
grep 'DHCPACK' /var/log/dhcpd.log | head -n 30
```

`grep` selects acknowledgement lines. `head` limits output. Expected output is a set of assignment records. Interpret each as a report by the server.

```bash
# List addresses assigned to one hardware address across logs
grep -h '00:11:22:33:44:55' /var/log/dhcpd.log* | grep 'DHCPACK' \
  | awk '{print $5}' | sort | uniq -c
```

The command finds records for one hardware address. `awk` prints the assigned address. Counting shows repeats. A device that held many addresses may be roaming or spoofing.

### Python parsing of DHCP logs

The script below parses Linux `dhcpd` acknowledgement lines and builds a lease timeline.

```python
import csv
import re
from datetime import datetime, timezone

LINE_RE = re.compile(
    r'^(?P<mon>[A-Z][a-z]{2})\s+(?P<day>\d{1,2})\s+'
    r'(?P<clock>\d{2}:\d{2}:\d{2})\s+\S+\s+dhcpd\[?\d*\]?:?\s*'
    r'(?P<kind>DHCPACK|DHCPREQUEST|DHCPDISCOVER|DHCPRELEASE)'
    r'(?: on (?P<ip>\d+\.\d+\.\d+\.\d+))?'
    r'(?: to (?P<mac>(?:[0-9a-fA-F]{2}:){5}[0-9a-fA-F]{2}))?'
)
MONTHS = {m: i for i, m in enumerate(
    ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun',
     'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'], start=1)}


def parse_line(line, year=2026):
    match = LINE_RE.match(line.rstrip('\n'))
    if not match:
        return None
    parts = match.groupdict()
    stamp = datetime(
        year, MONTHS[parts['mon']], int(parts['day']),
        *(int(x) for x in parts['clock'].split(':')), tzinfo=timezone.utc)
    return {
        'time_utc': stamp.isoformat(),
        'kind': parts['kind'],
        'address': parts['ip'] or '',
        'mac': (parts['mac'] or '').lower(),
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
    print(f'Wrote {build_csv(["dhcpd.log"], "dhcp_timeline.csv")} rows')
```

Objective: turn DHCP server lines into a sorted timeline. Dependencies: Python 3 standard library. Installation: none. Structure: `LINE_RE` matches the syslog prefix and the DHCP message. `parse_line` builds a row with UTC time. `build_csv` writes sorted output. Execution: run in a working directory. Expected output: a row count. Interpretation: an acknowledgement row confirms assignment. A discover row shows a request only. Limitations: the year is a parameter. Windows audit files need a different parser. Validation status: NOT_TESTED.

### Linking addresses to devices

```python
def address_to_macs(rows):
    result = {}
    for row in rows:
        if row['kind'] == 'DHCPACK' and row['address']:
            result.setdefault(row['address'], set()).add(row['mac'])
    return result
```

The function builds a map from an address to the set of hardware addresses that held it. A set removes duplicates. More than one hardware address for one address at the same time is a conflict. Check the times before calling it spoofing. Validation status: NOT_TESTED.

### Parsing Windows audit files

Windows audit rows use commas and hyphenated hardware addresses. The function below reads them into the same schema as the Linux parser.

```python
import csv

def parse_windows_audit(path, output_path):
    rows = []
    with open(path, 'r', encoding='utf-8', errors='replace') as handle:
        for record in csv.reader(handle):
            if len(record) < 6:
                continue
            date, clock, kind, address, host, mac = record[:6]
            rows.append({
                'time_utc': f'{date}T{clock}Z',
                'kind': kind,
                'address': address,
                'mac': mac.lower().replace('-', ':'),
                'host': host,
            })
    rows.sort(key=lambda r: r['time_utc'])
    with open(output_path, 'w', newline='', encoding='utf-8') as handle:
        writer = csv.DictWriter(handle, fieldnames=list(rows[0].keys()))
        writer.writeheader()
        writer.writerows(rows)
    return len(rows)
```

`csv.reader` splits each row. The function normalizes hyphens to colons. The `time_utc` field assumes the audit file used UTC. Check the server timezone before trusting that. Expected output is a row count. Validation status: NOT_TESTED.

### JSON output

```python
import json

def write_jsonl(rows, output_path):
    with open(output_path, 'w', encoding='utf-8') as handle:
        for row in rows:
            handle.write(json.dumps(row, sort_keys=True) + '\n')
```

JSON Lines keeps fields for indexing. Keep the output separate from source files. Preserve the original line in each object. A parser may normalize separators in hardware addresses. The raw text supports verification.

### Counting leases per device

```python
from collections import Counter

def lease_counts(rows):
    counts = Counter()
    for row in rows:
        if row['kind'] == 'DHCPACK' and row['mac']:
            counts[row['mac']] += 1
    return counts
```

The function counts acknowledgements per hardware address. `Counter` tallies values. A device that receives many leases may roam. It may also spoof addresses. Compare with the asset inventory. Validation status: NOT_TESTED.

### Evidence integrity for leases

A lease database is a live file. Copy it with a documented tool and hash the copy. Do not restart the DHCP service before collection. A restart may rewrite the database. Record the service state at collection time. Treat the copy as evidence and parse a second copy.

## 5. Advanced Topics

### Rogue DHCP detection

A rogue server can redirect clients. Indicators include acknowledgements from an unexpected server identifier and clients receiving addresses outside the scope. Collect client logs to see which server answered. Compare with the authorized server list.

### Address conflict analysis

Two devices using one address cause disruption. An attacker may do this to bypass access control. Look for the same address assigned to different hardware addresses at overlapping times. Check lease durations. A short lease may indicate an attempt to churn addresses.

### Wireless and VPN contexts

Wireless networks often use DHCP through a controller. The log may show the controller address rather than the access point. A wireless controller may log the association separately. An investigator can join a wireless association record with a DHCP lease to locate a device. That link is stronger than a hardware address alone.

Virtual private network clients receive addresses from a pool. The pool may be managed by the VPN service rather than the network DHCP server. A logon from a VPN address may not appear in DHCP logs. Ask which system assigns those addresses. Document the gap.

### Static addresses and gaps

Devices with static addresses do not request leases. Servers, printers, and network equipment often use static addresses. A firewall or authentication log may show traffic from an address with no DHCP record. That is expected. Do not treat it as tampering. Keep an inventory of static assignments.

### Duplicate hardware addresses

Two devices may report the same hardware address. This may be a virtualization artifact. It may be deliberate spoofing. A log that shows one hardware address holding two addresses at the same time deserves review. Check the lease times. A short overlap may be a renewal with a stale record. A long overlap suggests a conflict.

### Research and validation

Read the documentation for the DHCP server version in the case. Parse a small sample by hand. Compare with script output. Record the validation result. Vendor formats change. An unvalidated parser may drop the host name or misread the timezone. Label output as preliminary until checked.

### Anti-forensic indicators

An attacker with server access may edit the lease database. Indicators include missing acknowledgements, a lease file modified outside normal times, and a gap in client records. Compare with client logs and network telemetry. See `[[Log-Tampering-Indicators]]`.

### Automation and baselines

Track the normal rate of assignments per network. Alert on a burst. Track hardware addresses against an asset inventory. An unknown address may be a new device or a spoof. Ask the owner before concluding.

## Common mistakes to avoid

Do not treat a hardware address as a person. Do not assume all devices use DHCP. Static addresses are invisible here. Do not read only discovers. Acknowledgements confirm assignment. Do not ignore the timezone. A local time lease can appear an hour off during daylight saving changes.

## Summary

### Combining with Windows logon identifiers

A Windows logon event may carry a workstation name but not an address. A DHCP record can supply the address for that name at that time. Join on the name and the time window. Treat the result as a lead. A name can be reused. A client can report a false name. Confirm with the hardware address.

### Gaps in the middle of a lease

A log may show an acknowledgement and later a release with no renewals in between. This is normal when logging is sparse. It is also consistent with log deletion. Check the logging configuration. Compare with a collector copy. A gap that matches the policy is a limitation. A gap that contradicts it needs explanation.

## Summary

DHCP logs record address assignments and link hardware identifiers to addresses at a time. Formats differ across Linux, Windows, and cloud platforms. Parse acknowledgements, normalize time, and build an address to device map. Correlate with authentication and firewall evidence. Absence of a DHCP record does not prove that no address was used.

### Practical checks before reporting

Before writing a finding from DHCP records, perform four checks. First, confirm that the server clock was synchronized. A fast clock shifts every lease into the wrong part of the timeline. Second, confirm that the scope configuration covered the address. An address outside the scope may be static or assigned by another server. Third, confirm that the lease was active at the time of the event you are explaining. A lease that ended before the event does not link the device to that event. Fourth, confirm that the hardware address matches an asset record. A mismatch is a lead, not proof of spoofing.

Write the result of each check in the case notes. A reader should be able to see why a link was accepted or rejected. A negative result is useful. It bounds what the evidence can support.

### Evidence handling reminders

A lease database is a live file that changes while the service runs. Collect it early. Record the service state at collection. A restart can rewrite records. Hash the copy and parse a second copy. Keep derived timelines in a working directory. Do not place parsed output in the evidence directory. Record the parser version and the time normalization rule.

### Reporting lease findings

A lease finding should name the address, the reported hardware address, the lease window, and the source of the record. It should state whether the device had a static address option. It should state whether the hardware address matched an asset record. It should list a benign reason for a change. A lease supports a link between an address and an interface identifier. It does not identify a person.

When two sources disagree about a lease, keep both records in the report. A difference may be a clock offset or a reporting delay. Do not resolve it by dropping one source. State the uncertainty and the check needed to resolve it.

A device that roams between subnets may appear in several server logs. Collect each server copy before concluding that a lease is missing. The active lease may be held by a different server than the one you first queried.

## References

- [RFC 2131 — Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131) — IETF. March 1997. Accessed 2026-11-27.
- [ISC DHCP documentation](https://kb.isc.org/docs/isc-dhcp-44-manual-pages) — Internet Systems Consortium. Accessed 2026-11-27.
- [Windows DHCP server documentation](https://learn.microsoft.com/en-us/windows-server/networking/dhcp/) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-92, Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
- [Python documentation: datetime](https://docs.python.org/3/library/datetime.html) — Python Software Foundation. Accessed 2026-11-27.
