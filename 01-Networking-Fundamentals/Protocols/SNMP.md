---
title: Simple Network Management Protocol
aliases:
  - SNMP
  - SNMP Protocol
tags:
  - networking
  - application-layer
  - network-management
  - protocol
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Simple Network Management Protocol

> [!info]+ Key idea
>
> SNMP is a Layer 7 protocol for monitoring and managing network devices. A manager queries agents on routers, switches, and servers using UDP port 161, while agents send unsolicited traps to the manager on UDP port 162. Data is organized as MIB objects addressed by OIDs, and only SNMPv3 provides meaningful security.

## Introduction and purpose

Network administrators need to know the state of their devices: interface status, traffic counters, CPU load, errors, and device health. The Simple Network Management Protocol (SNMP), first defined in RFC 1157 and substantially revised in the SNMPv3 specification (RFC 3410 through RFC 3415), provides a standard way to ask for that information and receive alerts.

SNMP runs at the application layer (Layer 7) and normally uses [[UDP]]:

- UDP port 161: agents listen for requests from managers (polling).
- UDP port 162: managers listen for unsolicited notifications (traps) from agents.

UDP is used because management traffic is small, periodic, and tolerant of occasional loss; a simple request/reply is enough. The design emphasizes simplicity and low overhead, which is why SNMP is supported by almost every network device.

## Manager, agent, and the management model

SNMP uses a manager/agent model:

- A network management system (NMS) is the manager. It sends queries and receives traps, often running software that graphs and alerts on the data.
- An agent is software running on a managed device (router, switch, server, printer). It maintains a database of management information and answers queries.
- A Management Information Base (MIB) is the structured collection of objects the agent exposes. A MIB is a text file that defines object names, types, and meanings; the agent holds the actual values.
- An Object Identifier (OID) is a numeric address for one object in the MIB tree, written as dot-separated numbers such as `1.3.6.1.2.1.1.5.0` (the system description). OIDs form a global hierarchy maintained by IANA and standards bodies.

```mermaid
flowchart LR
    NMS["NMS / manager"]
    A1["Agent: router"]
    A2["Agent: switch"]
    A3["Agent: server"]
    NMS -- "Get/GetNext/Set (UDP 161)" --> A1
    NMS -- "Get/GetNext/Set (UDP 161)" --> A2
    NMS -- "Get/GetNext/Set (UDP 161)" --> A3
    A1 -- "Trap / Inform (UDP 162)" --> NMS
    A2 -- "Trap / Inform (UDP 162)" --> NMS
```

The diagram shows two directions: polling from manager to agent on port 161, and notifications from agent to manager on port 162.

## SNMP operations (PDUs)

SNMP messages are called Protocol Data Units (PDUs). The main operations:

| PDU | Direction | Purpose |
|---|---|---|
| GetRequest | Manager to agent | Read the value of one or more specific OIDs |
| GetNextRequest | Manager to agent | Read the next OID in the tree; used to walk a table |
| GetBulkRequest | Manager to agent | Efficiently retrieve a large block of data (SNMPv2c and later) |
| SetRequest | Manager to agent | Change a value on the device (configuration) |
| Response | Agent to manager | Return the requested data or status |
| Trap | Agent to manager | Unsolicited alert, unacknowledged |
| InformRequest | Manager to manager or agent to manager | Unsolicited alert that is acknowledged (SNMPv2c and later) |

Polling (Get, GetNext, GetBulk) is the manager asking for data on a schedule. Traps and informs are event-driven: the agent detects something (link down, authentication failure, high temperature) and notifies the manager immediately. Traps are fire-and-forget UDP datagrams; informs require an acknowledgment, so they are more reliable but use more traffic.

## Message structure

All SNMP messages share a common structure:

| Field | Purpose |
|---|---|
| Version | SNMP version (v1, v2c, or v3) |
| Community (v1/v2c) or security parameters (v3) | Access control and authentication information |
| PDU type | Get, Set, Trap, and so on |
| Request ID | Matches responses to requests |
| Error status / error index | Result of the operation (v1/v2c) |
| Variable bindings | List of OID/value pairs being read or written |

A Variable Binding (varbind) is the core payload: a pair of an OID and its value. A Get request carries OIDs with empty values; the Response fills in the values.

## SNMP versions and security

| Version | Security | Notes |
|---|---|---|
| SNMPv1 | Community strings only, sent in cleartext | Original version; minimal security; still widely supported |
| SNMPv2c | Community strings only, sent in cleartext | Adds GetBulk and informs, but no real security improvements; "c" means community-based |
| SNMPv3 | Authentication and encryption (USM), plus access control (VACM) | Adds usernames, auth (HMAC-MD5/SHA), and privacy (DES/AES); the only version suitable for untrusted networks |

Community strings: in v1 and v2c, a community string acts like a password. The default `public` (read-only) and `private` (read-write) are famously weak and widely scanned for. Anyone who knows the community string can read or even change device settings. SNMPv3 replaces community strings with users, authentication, and encryption.

Version differences matter greatly for security: v1 and v2c should only be used on isolated management networks, and v3 should be used wherever SNMP crosses any untrusted boundary.

## Real-world use cases

- Network monitoring dashboards that graph interface utilization and errors (for example, LibreNMS, Zabbix, or PRTG).
- Alerting on link failures, device reboots, and temperature alarms via traps.
- Capacity planning using long-term traffic counters.
- Inventory discovery using system description and interface tables.
- Configuration changes through Set operations (less common, and risky, because a mistake can disrupt a device).

## Security implications

### Community string guessing and information leakage

Attackers scan for SNMP agents on UDP 161 and try default or common community strings. A successful read can reveal device names, IP addresses, interfaces, routing tables, and software versions, which is valuable reconnaissance. A successful read-write community (such as `private`) can allow an attacker to change configuration, shut down interfaces, or download configuration files. Defenses include using SNMPv3 with strong authentication and encryption, changing default community strings, restricting access by source IP (ACLs), and disabling SNMP on interfaces that do not need it.

### Amplification and reflection

Because SNMP uses UDP and responses can be much larger than requests, misconfigured agents can be abused for amplification denial-of-service attacks: an attacker spoofs the victim's address and sends small GetBulk requests, and the agent sends large responses to the victim. Defenses include ingress filtering (BCP 38), restricting SNMP to management networks, disabling v1/v2c, and rate limiting.

### Traps as an attack vector

Unsolicited traps can be spoofed to flood a management system with false alerts or to hide real events in noise. SNMPv3 authenticates traps, which mitigates this.

> [!warning]+ Lab boundary
>
> Query only devices you own or are authorized to manage. Scanning community strings on third-party devices is unauthorized access in most jurisdictions.

## Inspecting SNMP in Wireshark

```text
snmp
udp.port == 161 || udp.port == 162
snmp.community
snmp.version
snmp.objid
```

The `snmp` filter shows the version, community string (in cleartext for v1/v2c), PDU type, and variable bindings, including OIDs and values. Traps appear as Trap PDUs addressed to port 162. With SNMPv3, the authentication and encryption fields are visible but the variable bindings are encrypted, so you see less. Right-click and choose "Follow > UDP Stream" to inspect an exchange. See [[UDP]] for why SNMP uses a connectionless transport.

## Advantages and limitations

SNMP is simple, universally supported, and efficient for polling large numbers of devices. Its limitations are weak security in v1/v2c, a complex MIB/OID naming system that is hard to navigate without MIB files, and the fact that frequent polling does not scale well to very large networks without careful design.

## References

- [RFC 3410: Introduction and Applicability Statements for Internet Standard Management Framework](https://www.rfc-editor.org/rfc/rfc3410)
- [RFC 3411: Architecture for Describing Simple Network Management Protocol (SNMP) Management Frameworks](https://www.rfc-editor.org/rfc/rfc3411)
- [RFC 3412: Message Processing and Dispatching for the Simple Network Management Protocol (SNMP)](https://www.rfc-editor.org/rfc/rfc3412)
- [RFC 3414: User-based Security Model (USM) for version 3 of the Simple Network Management Protocol](https://www.rfc-editor.org/rfc/rfc3414)
- [RFC 1157: Simple Network Management Protocol (SNMPv1)](https://www.rfc-editor.org/rfc/rfc1157)
- [Wireshark: SNMP display filters](https://www.wireshark.org/docs/dfref/s/snmp.html)
