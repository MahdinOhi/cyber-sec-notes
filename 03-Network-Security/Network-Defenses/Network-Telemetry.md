---
title: Network Telemetry
aliases:
  - Streaming Telemetry
  - Model-Driven Telemetry
tags:
  - network-security
  - monitoring
  - telemetry
  - snmp
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Telemetry

> [!info]+ Key idea
>
> Network telemetry is the automated, continuous export of operational data from devices to a collector. Modern streaming telemetry pushes structured measurements in near real time, replacing or complementing older polling methods such as SNMP. It gives defenders fast, high-resolution visibility into interface state, routing changes, control-plane health, and device configuration.

## 1. Polling versus Streaming

Traditional monitoring is pull-based: a management station periodically asks each device for values using SNMP (Simple Network Management Protocol). The station sends a GET request, the device replies, and the process repeats every 30 to 300 seconds. This is simple but has drawbacks: long poll intervals miss short events, polling many devices consumes management traffic, and the data model is often a flat set of object identifiers (OIDs) with little structure.

Streaming telemetry is push-based: the device sends data to a collector continuously according to a subscription. The collector declares what it wants, and the device streams it at a chosen interval (for example every 100 milliseconds). This is closer to the flow-export model in [[Flow-Monitoring]] and suits high-resolution detection.

| Aspect | SNMP polling | Streaming telemetry |
|---|---|---|
| Direction | Collector pulls | Device pushes |
| Interval | Typically 30–300 s | Milliseconds to seconds |
| Data model | OID-based, flat | Structured, model-driven (YANG) |
| Efficiency | Repeated requests | One subscription, continuous stream |
| Best for | Slow counters, legacy devices | Fast changes, modern fabric |

## 2. The Model-Driven Telemetry Stack

Model-driven telemetry describes data with a formal model, usually written in YANG (Yet Another Next Generation, a data-modelling language defined by the IETF). The model defines what fields exist and their types, so both device and collector agree on meaning.

- YANG model: the schema, for example `ietf-interfaces` defining interface names, speeds, and counters.
- Encoding: how data is serialised, commonly JSON or protobuf over gRPC (gRPC Network Management Interface, gNMI).
- Transport: gRPC or UDP-based export to a collector.
- Subscription: the collector's request specifying the data path and interval.

```mermaid
flowchart LR
    COL["Collector with gNMI client"] -->|"subscription: /interfaces/interface/state"| DEV["Network device with telemetry agent"]
    DEV -->|"stream: JSON or protobuf over gRPC"| PIPE["Telemetry pipeline"]
    PIPE --> TS["Time-series database"]
    PIPE --> RULES["Detection rules: interface down, BGP flap, CPU spike"]
    RULES --> AL["Alerting"]
```

The subscription path is like a file path into the model. A collector can subscribe to `/interfaces/interface[name='GigabitEthernet0/0']/state/counters` and receive just those counters. This precision reduces bandwidth compared with polling entire tables.

## 3. Data Sources and What They Reveal

- Interface counters: bytes, packets, errors, discards, and queue depth. These feed [[Bandwidth-Monitoring]] and reveal congestion or a failing link.
- Routing state: BGP neighbour state and prefix counts. A BGP flap (a neighbour repeatedly going up and down) can indicate a link fault or a routing attack; see [[BGP-Security-Threats]].
- Control-plane health: CPU and memory utilisation on the device. A CPU spike can mean a control-plane attack or a misconfiguration.
- Forwarding state: prefix and next-hop changes, useful for detecting route hijacks.
- Configuration state: the running configuration, useful for auditing and drift detection ([[Network-Configuration-Auditing]]).

> [!important]+ Telemetry is not a replacement for flow or packet data
>
> Telemetry tells you what the device is doing; flow ([[NetFlow]], [[IPFIX]], [[sFlow]]) tells you what traffic is doing; packet capture ([[Packet-Capture]]) tells you what the traffic contains. A complete monitoring design uses all three.

## 4. SNMP Fundamentals for Defenders

Even in a streaming world, SNMP remains widespread. Understanding it is necessary for legacy devices.

- SNMP versions: v1 and v2c use a community string (a shared password sent in clear text), which is insecure; SNMPv3 adds authentication and encryption and is the only version recommended for security-sensitive use. See [[SNMP]].
- MIB (Management Information Base): a hierarchical database of OIDs; a MIB file maps OIDs to human-readable names.
- Traps: unsolicited notifications from device to manager, useful for immediate alerts such as link down.
- get, getnext, walk: read operations; `snmpwalk` retrieves a tree of values.

Common OIDs include `1.3.6.1.2.1.2.2.1.10` (ifInOctets, bytes received) and `1.3.6.1.2.1.2.2.1.16` (ifOutOctets, bytes sent). Polling these twice and computing the difference over time gives bps.

> [!warning]+ SNMPv2c is insecure
>
> Community strings travel in clear text and are often guessed (`public`, `private`). Use SNMPv3 with authPriv (authentication and privacy) and restrict access to a management VLAN. Never expose SNMP to the internet.

## 5. Practical Lab Commands

Assume Ubuntu 24.04 with `snmpd` and `net-snmp` tools. The community string is a lab-only dummy value.

```bash
# Purpose: install SNMP tools.
sudo apt update && sudo apt install snmp snmpd

# Purpose: read system description from a lab device via SNMPv3.
# Syntax: snmpget -v3 -l authPriv -u <user> -a SHA -A <auth> -x AES -X <priv> <host> <OID>
snmpget -v3 -l authPriv -u labuser -a SHA -A 'Lab-Only-Password-123' \
  -x AES -X 'Lab-Only-Password-123' 192.168.56.1 1.3.6.1.2.1.1.1.0
# Example output (illustrative):
# SNMPv2-MIB::sysDescr.0 = STRING: Lab router, IOS 15.x

# Purpose: read interface byte counters twice, 60 seconds apart.
snmpget -v3 -l authPriv -u labuser -a SHA -A 'Lab-Only-Password-123' \
  -x AES -X 'Lab-Only-Password-123' 192.168.56.1 1.3.6.1.2.1.2.2.1.10.2
sleep 60
snmpget -v3 -l authPriv -u labuser -a SHA -A 'Lab-Only-Password-123' \
  -x AES -X 'Lab-Only-Password-123' 192.168.56.1 1.3.6.1.2.1.2.2.1.10.2

# Purpose: verify the agent is listening.
ss -lunp | grep 161
```

bps calculation: (second value minus first value) multiplied by 8, divided by 60 seconds. Common errors: "timeout" means the agent is down or UDP/161 is blocked; "authentication failure" means SNMPv3 credentials are wrong; counter wrap-around produces negative differences, which monitoring software must handle. Security implications: SNMP read access reveals topology; restrict source addresses. Cleanup: stop and disable unused `snmpd` services.

## 6. Detection Engineering with Telemetry

- Link down and BGP flap: immediate alerts from traps or subscriptions; correlate with [[Latency-Monitoring]] to see user impact.
- Interface error spikes: rising CRC or discard counters suggest physical problems or a flood.
- Control-plane CPU spike: can indicate a routing protocol attack or a management-plane scan.
- Configuration change: an unexpected running-config change is a high-value alert, because it may be an attacker establishing persistence.
- Counter gaps: a stream that stops may mean the device is unreachable or compromised.

## 7. Enterprise Deployment and Scaling

At scale, telemetry involves a collector cluster, a time-series database, and a stream-processing layer. Trade-offs include:

- Sampling interval: finer intervals give better detection but more storage. A common pattern is 1-second interface counters and 10-second routing state.
- Reliability: gRPC over TCP is reliable but backpressure can affect the device; UDP export is lossy but light.
- Retention: keep high-resolution data days and rolled-up data months.
- Normalisation: map vendor YANG models to a common schema so alerts work across device types.

> [!tip]+ Failure scenario to plan for
>
> During a DDoS, the management plane can be overwhelmed exactly when telemetry is needed. Out-of-band management networks and rate-limited exports protect the monitoring path. This is the same principle described in [[Network-Monitoring-Fundamentals]] for collector health.

## 7. YANG Models and gNMI Operations

A YANG model describes data as a tree. A small illustrative snippet for an interface counter might look like this:

```text
module ietf-interfaces {
  container interfaces {
    list interface {
      key "name";
      leaf name { type string; }
      leaf enabled { type boolean; }
      container state {
        leaf oper-status { type enumeration { enum up; enum down; } }
        leaf last-change { type uint64; }
      }
    }
  }
}
```

The tree path to a value is written like a filesystem path: `/interfaces/interface[name='enp0s8']/state/oper-status`. gNMI defines operations on this tree:

- Get: retrieve a snapshot of a path once.
- Set: modify configuration, which is an access-affecting operation and out of scope for this note's lab exercises.
- Subscribe: stream updates to a path, either on change or periodically.

A subscription with a periodic mode and a 1000-millisecond interval gives one update per second, which is far finer than a typical SNMP poll. A subscription with on-change mode sends data only when a value changes, which is efficient for state such as interface status.

> [!warning]+ Configuration versus state
>
> Read-only monitoring should subscribe to `state` and `statistics` branches, never to `config` branches. A mistaken Set operation can change device behaviour. Use a read-only account where the device supports role separation.

## 8. Deployment Considerations

Streaming telemetry changes the operational model. Instead of a management station polling hundreds of devices, devices push to a collector that must be sized for the aggregate stream. Sizing starts with a simple calculation: number of devices multiplied by number of paths per device multiplied by update frequency multiplied by average message size. A thousand devices streaming twenty paths at one-second intervals can produce a surprisingly large flow of data.

Other decisions include:

- Collector redundancy: two collectors receiving the same stream prevent a single point of failure.
- Backpressure: with gRPC over TCP, a slow collector can cause the device to buffer telemetry. Rate limits and bounded subscriptions avoid affecting the device.
- Normalisation: vendor YANG models differ. OpenConfig models aim for consistency, but not every device supports every path.
- Security: gRPC should use TLS with mutual authentication, and the collector should be on a management network separated from user traffic.
- Retention: high-resolution data is expensive. Keep it briefly and roll it up, as described in [[Traffic-Baselines]].

```mermaid
flowchart TD
    A["Define required signals"] --> B["Find YANG paths on devices"]
    B --> C["Choose subscription mode and interval"]
    C --> D["Size collector for aggregate rate"]
    D --> E["Secure transport with TLS"]
    E --> F["Normalise and store"]
    F --> G["Build alerts and dashboards"]
```

## 9. Worked Example: Detecting an Interface Flap

Scenario: a lab switch port is suspected of flapping, which could indicate a cable fault or a deliberate disruption.

1. Subscribe to the interface `oper-status` leaf with on-change mode.
2. Log each update with its timestamp and new value.
3. Count transitions from up to down within a ten-minute window.
4. Alert if the count exceeds a small threshold, such as three, while excluding planned maintenance.
5. Correlate with interface error counters from [[Bandwidth-Monitoring]] and with routing neighbour changes.
6. Verify physically in the lab by reseating a test cable and confirming the alert appears.

This detection is impossible with a 5-minute SNMP poll if the flaps are short. It illustrates the main advantage of streaming telemetry: resolution that matches the speed of the event.

## 10. Common Mistakes

- Streaming everything. Focus on signals that drive alerts or capacity decisions.
- Ignoring timestamp quality; telemetry is useless for correlation without accurate clocks ([[NTP]]).
- Assuming all devices expose the same paths; verify with a capability query.
- Forgetting that a telemetry outage can be an incident indicator, not just a monitoring fault.
- Using polling-era thresholds on millisecond-resolution data, which produces constant false alerts.

## References

- [RFC 7950: The YANG 1.1 Data Modeling Language](https://www.rfc-editor.org/rfc/rfc7950) — IETF, 2016. Accessed 2026-11-23.
- [gNMI Specification](https://github.com/openconfig/gnmi/blob/master/proto/gnmi/gnmi.proto) — OpenConfig, current. Accessed 2026-11-23.
- [RFC 3411: An Architecture for SNMP](https://www.rfc-editor.org/rfc/rfc3411) — IETF, 2002. Accessed 2026-11-23.
- [RFC 3414: User-based Security Model (USM) for SNMPv3](https://www.rfc-editor.org/rfc/rfc3414) — IETF, 2002. Accessed 2026-11-23.
- [Net-SNMP Documentation](http://www.net-snmp.org/docs/) — Net-SNMP project, current. Accessed 2026-11-23.
- [OpenConfig Models](https://github.com/openconfig/public) — OpenConfig, current. Accessed 2026-11-23.
