---
title: Network-Based Intrusion Detection Systems
aliases:
  - NIDS
  - Network IDS
  - Network-Based IDS
tags:
  - network-security
  - detection
  - ids
  - monitoring
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network-Based Intrusion Detection Systems

> [!info]+ Key idea
>
> A network-based IDS (NIDS) is a sensor that observes traffic passing across a network segment, copies it, inspects it, and reports suspicious activity. Because one sensor can watch a whole segment, it gives broad, low-cost visibility, but it is blind to anything hidden by encryption or confined to a single host.

> [!important]+ Where this note sits
>
> [[IDS-Fundamentals]] explains the shared detection pipeline; this note applies it to sensors that watch the wire. [[Host-Based-IDS-Network]] covers the complementary host sensor. [[Network-Security-Monitoring]] explains how NIDS telemetry fits into a wider monitoring programme, and [[IDS-IPS-Deployment]] covers physical placement and sizing.

---

## 1. What Makes a NIDS Different

A network-based sensor captures packets from a point in the network and reconstructs what is happening. It does not need an agent on every machine. A single well-placed sensor can observe traffic to hundreds of servers, see scanning and reconnaissance activity, and detect attacks that are blocked before they reach a host.

The trade-off is visibility. A NIDS sees only traffic that crosses its observation point. It sees packet headers clearly, but if the payload is encrypted with Transport Layer Security ([[TLS]]) it cannot read the application data. It also cannot see events that happen entirely inside a machine, such as a malicious process reading a local file.

> [!note]+ A useful analogy
>
> Think of a NIDS as a camera watching a highway. It sees every car (packet) that passes, including where it came from and where it is going. It cannot see what is inside a car's trunk (encrypted payload), and it cannot see what happens after the car reaches its destination (host activity).

---

## 2. Capturing the Traffic

For a NIDS to see traffic, the network must provide a copy. Three mechanisms are common.

- Network tap. A hardware device inserted into the cable that electrically copies every packet to a monitoring port. It is the most reliable method because it sees errors and does not depend on switch configuration.
- SPAN or mirror port. A switch feature (called SPAN on Cisco devices, port mirroring on others) that copies traffic from one or more source ports or VLANs (Virtual Local Area Networks, logical separations of a network) to a destination port connected to the sensor. It is convenient but can drop packets under load.
- Network tap via virtual switch. In virtualized or cloud environments, a virtual switch or a cloud traffic mirroring service provides the copy.

```mermaid
flowchart LR
    H1["Host A"] --> SW["Switch"]
    H2["Host B"] --> SW
    SW --> SRV["Server"]
    SW -.->|"SPAN / mirror copy"| SEN["NIDS sensor"]
    TAP["Network TAP"] -.-> SEN2["NIDS sensor"]
```

The dotted lines are copies; the sensor never sits in the forwarding path, so it cannot affect production traffic. This is why a NIDS is usually deployed as an IDS rather than an IPS. An inline IPS ([[IPS-Fundamentals]]) deliberately places the sensor in the path.

> [!warning+] Never exceed the monitor port
>
> If a SPAN destination receives more traffic than its link can carry, the switch silently drops packets. The sensor then has gaps it may not report. Size the monitor link and check for drops as part of sensor health monitoring.

---

## 3. Architecture of a NIDS Sensor

A NIDS sensor is a combination of capture hardware, decoding software, detection engines, and an output pipeline.

1. Capture interface. A network interface card (NIC) placed in promiscuous mode (a mode where it accepts all packets it sees, not just those addressed to it). Fast sensors use specialized NICs and drivers such as PF_RING or AF_PACKET with tuning to avoid packet loss.
2. Decoder and pre-processors. These parse protocols from Ethernet up. Suricata, for example, has pre-processors for HTTP, DNS, TLS, SSH ([[SSH]]), and more. Zeek produces structured logs rather than signature alerts.
3. Detection engine. Compares parsed data against signatures or behavioural models.
4. Event and alert output. Writes to files such as Suricata's `eve.json` (a JSON-structured event file) or Zeek's tab-separated logs, and optionally forwards to a SIEM (a centralized security logging and analysis platform, introduced in [[Network-Security-Monitoring]]).

The pipeline mirrors the generic model in [[IDS-Fundamentals]], but NIDS-specific emphasis falls on capture integrity and protocol parsing.

---

## 4. Working With Suricata

Suricata is an open-source network IDS and IPS. The following commands assume Ubuntu 24.04 and Suricata 7.x in a lab.

Check the installed version:

```bash
suricata --build-info | head -n 20
```

Purpose: print build and version details. `--build-info` reports compiled features such as support for AF_PACKET, NFQUEUE, and the rule engines. No special privileges are needed for this read-only command.

Validate the configuration and rules before starting:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml -v
```

Purpose: test mode. `-T` parses the configuration and rules and exits without capturing. `-c` sets the configuration file. `-v` prints verbose details. Run as root because the configuration may reference privileged interfaces. Expected output ends with a success message such as a confirmation that the configuration was loaded; a syntax error prints the rule and line.

Run on a lab interface in IDS mode:

```bash
sudo suricata -c /etc/suricata/suricata.yaml -i enp0s8 -v
```

Purpose: start capture on interface `enp0s8`. `-i` selects the interface (use `ip link show` to find yours). This is an IDS run, so it does not block traffic. Stop with Ctrl+C. Expected output includes startup lines about rule loading and interface setup, followed by periodic statistics if enabled.

Read the alerts:

```bash
sudo tail -f /var/log/suricata/eve.json | jq 'select(.event_type=="alert") | {timestamp, src_ip, dest_ip, alert}'
```

Purpose: follow the structured event file and show only alert events. `jq` is a JSON query tool; the filter selects objects whose `event_type` is `alert` and prints selected fields. Install it with `sudo apt install jq` if missing.

> [!note]+ Example output (illustrative), Suricata 7.x
>
> ```json
> {"timestamp":"2026-11-23T10:15:02.123456+0000","src_ip":"192.168.56.10","dest_ip":"192.168.56.20","alert":{"signature_id":1000001,"signature":"Suspicious long DNS query","severity":2}}
> ```
>
> This is a fabricated but realistic event showing the fields an analyst sees. Real output varies by configuration.

---

## 5. Working With Zeek

Zeek (formerly named Bro) is a passive network security monitor. Instead of prioritizing signature alerts, it writes detailed logs about every connection and protocol it observes, and it has a powerful scripting language for custom analysis.

Start Zeek on a lab interface:

```bash
zeek -i enp0s8
```

Purpose: capture on interface `enp0s8` using the local network configuration. By default Zeek uses a home network definition from its configuration; adjust `Networks::local_nets` for your lab range. Run from a directory where you want logs written, or set `Log::default_logdir`. Stop with Ctrl+C. Expected output is initially quiet while capture runs; Zeek writes log files at shutdown or rotation.

Analyse a prepared capture file instead of a live interface:

```bash
zeek -r /lab/captures/dns-lab.pcap
```

Purpose: read a packet capture file offline. `-r` specifies the capture file. This is the safest way to learn, because no live traffic is involved.

The most useful logs include:

- `conn.log`: one record per TCP or UDP connection, with addresses, ports, duration, and byte counts.
- `dns.log`: DNS queries and replies, including query names and response codes.
- `http.log`: HTTP requests with methods, URLs, user agents, and status codes.
- `ssl.log`: TLS handshake metadata such as versions, cipher suites, and certificate subjects.
- `files.log`: files extracted or observed in transfers.

A sample `conn.log` row (illustrative, Zeek 6.x):

```text
#fields ts uid id.orig_h id.orig_p id.resp_h id.resp_p proto service duration orig_bytes resp_bytes conn_state
1690000000.123456 C1z9kX3 192.168.56.10 49152 192.168.56.20 443 tcp ssl 12.34 1520 8421 SF
```

`conn_state` of `SF` means a normal TCP session with data in both directions and a clean finish. Zeek's connection state values are a compact way to spot half-open scans (`SH`) or rejected connections (`REJ`).

> [!tip]+ Suricata alerts plus Zeek context
>
> A common pattern in Security Onion style deployments (a distribution that bundles Suricata, Zeek, and analysis tools) is to use Suricata for high-precision alerts and Zeek for the surrounding narrative. An alert says "this signature fired"; the Zeek logs show the full connection, DNS lookups, and TLS certificate that led up to it. [[Alert-Correlation]] builds on this combination.

---

## 6. Signature Example for a NIDS

The following Suricata rule detects an HTTP request that appears to probe for a common administrative login page.

```text
alert http any any -> any 80 (msg:"WEB PHPMyAdmin probe"; \
    flow:established,to_server; \
    http.uri; content:"/phpmyadmin/"; nocase; \
    classtype:web-application-activity; \
    sid:1000030; rev:1;)
```

Field by field:

- `alert http` uses the HTTP application-layer protocol matcher rather than raw TCP.
- `flow:established,to_server;` only applies to packets in an established connection travelling toward the server, reducing false positives.
- `http.uri; content:"/phpmyadmin/"; nocase;` inspects the normalized URI (Uniform Resource Identifier, the path in a web request) case-insensitively.
- `classtype` categorizes the event.
- `sid` and `rev` identify and version the rule.

Tuning such a rule might involve restricting the destination to your web server subnet or excluding a known monitoring host that legitimately scans for such pages. That tuning process is the topic of [[IDS-False-Positives]] and [[Detection-Rules]].

---

## 7. Strengths, Limitations, and Evasion

Strengths:

- One sensor covers many hosts and is cheap to deploy.
- It is invisible to attackers and does not consume host resources.
- It sees reconnaissance and scanning that hosts may not log.
- It preserves a network-level record useful for forensics.

Limitations:

- Encrypted payloads hide application data; only metadata remains.
- It cannot see host-local events or decrypt traffic by itself.
- High-speed links require careful sizing and tuning.
- Fragmentation and normalization differences can be exploited.

Evasion techniques that target NIDS include sending fragmented packets, overlapping TCP segments with conflicting data, and crafting traffic so the sensor and the target reconstruct different byte streams. Defences include normalization in the pre-processor, stateful protocol analysis ([[Stateful-Protocol-Analysis]]), and correlation with host sensors. All such testing belongs in a lab with prepared captures.

---

## 8. Placement Summary

| Placement | What it sees | Typical use |
|---|---|---|
| Internet edge, before firewall | All inbound and outbound traffic, including blocked scans | Situational awareness and reconnaissance detection |
| DMZ segment (a segregated zone for public servers) | Traffic to and from public services | Protecting web, mail, and DNS servers |
| Internal core | East-west traffic between internal hosts | Detecting lateral movement |
| Inside a VLAN | Local segment traffic | Investigating a specific department or high-value zone |

Multiple sensors at different points give layered coverage; this is expanded in [[IDS-IPS-Deployment]].

---

## References

- Scarfone, K. and Mell, P. *NIST Special Publication 800-94: Guide to Intrusion Detection and Prevention Systems (IDPS)*. NIST, February 2007. https://doi.org/10.6028/NIST.SP.800-94. Accessed 2026-11-23.
- Suricata Documentation Team. *Suricata User Guide*. Open Information Security Foundation, current. https://docs.suricata.io/. Accessed 2026-11-23.
- Zeek Project. *Zeek Documentation and Log File Reference*. Zeek, current. https://docs.zeek.org/en/master/logs/index.html. Accessed 2026-11-23.
- Cisco Systems. *SPAN and RSPAN Configuration Guide*. Cisco, current. https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3750/software/release/12-2_55_se/configuration/guide/sc3750/swspan.html. Accessed 2026-11-23.
- Security Onion Solutions. *Security Onion Documentation*. Security Onion, current. https://docs.securityonion.net/. Accessed 2026-11-23.
