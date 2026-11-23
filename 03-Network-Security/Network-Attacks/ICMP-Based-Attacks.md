---
title: ICMP-Based Attacks
aliases:
  - ICMP-Based Attacks
  - ICMP Abuse
  - ICMP Protocol Attacks
tags:
  - network-security
  - icmp
  - spoofing
  - denial-of-service
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# ICMP-Based Attacks

> [!info]+ Key idea
>
> ICMP (Internet Control Message Protocol) carries diagnostics and error messages, but its messages influence how hosts route and send traffic. ICMP-based attacks abuse those messages to redirect paths, break path MTU discovery, or flood victims, because many systems trust ICMP without strong authentication.

> [!warning]+ Authorized use only
>
> Keep every ICMP test inside a lab you own (`192.168.56.0/24` or `10.0.0.0/24`). Never send redirects, floods, or smurf traffic toward public or third-party systems. Flood notes here are conceptual; the dedicated lab safe notes are [[ICMP-Flood]] and [[Reflection-Attacks]].

## What ICMP-based attacks are

ICMP, defined in RFC 792 for IPv4, reports errors and provides diagnostics. Common messages include echo request/reply (used by ping), destination unreachable, time exceeded (used by traceroute), and redirect. Because these messages can change a host's behaviour, attackers abuse them.

This note is the umbrella for ICMP abuse techniques; the flood-specific variant is documented once in [[ICMP-Flood]], and reflection/amplification in [[Reflection-Attacks]] and [[Amplification-Attacks]].

## Prerequisites

- ICMP message types and echo behaviour, from [[ICMP]].
- IP header and routing basics, from [[IP]].
- [[IP-Spoofing]] for forged source addresses.
- [[ICMP-Flood]] for the volumetric variant.
- Basic ping and traceroute use.

## Network layer and protocol

ICMP is a layer-3 protocol carried directly in IP packets (IPv4 protocol number 1). It is not a transport protocol and uses no TCP/UDP ports.

### ICMP header fields (RFC 792)

| Field | Size (bits) | Meaning |
|---|---|---|
| Type | 8 | Message type (for example 0 echo reply, 3 unreachable, 5 redirect, 8 echo request, 11 time exceeded) |
| Code | 8 | Further detail depending on type |
| Checksum | 16 | Integrity check over the ICMP message |
| Rest of header | 32 | Meaning depends on type and code; for echo it carries Identifier and Sequence Number; for redirect it carries the gateway IP address |

### Commonly abused ICMP messages

| Type | Name | Legitimate purpose | Abuse |
|---|---|---|---|
| 5 | Redirect | Router tells host of a better next hop | Attacker tricks host into routing through them |
| 3 | Destination Unreachable (with "fragmentation needed", code 4) | Path MTU discovery | Attacker forges it to shrink packets and degrade or break connectivity |
| 8/0 | Echo request/reply | Diagnostics | Floods and covert channels |
| 11 | Time Exceeded | Traceroute | Topology probing (see [[Network-Mapping]]) |

## Communication flow

The diagram shows an ICMP redirect attack: an attacker sends a forged redirect telling the victim to use the attacker as its gateway for a destination.

```mermaid
sequenceDiagram
    participant Attacker as "Lab attacker 192.168.56.20"
    participant Victim as "Lab victim 192.168.56.10"
    participant GW as "Lab gateway 192.168.56.1"
    participant Server as "Lab server 10.0.0.10"
    Note over Attacker,Victim: "Forged redirect"
    Attacker->>Victim: "ICMP Redirect (type 5): use 192.168.56.20 for 10.0.0.10"
    Victim->>Victim: "Update routing entry for that destination"
    Victim->>Attacker: "Traffic to server now sent to attacker"
    Attacker->>GW: "Relayed traffic"
    GW->>Server: "Delivered"
    Note over Attacker,Victim: "Forged fragmentation-needed (type 3 code 4)"
    Attacker->>Victim: "ICMP frag-needed claiming small MTU"
    Victim->>Victim: "Shrinks packets, throughput collapses"
```

The first exchange positions the attacker as a router for a specific destination, enabling interception ([[Man-in-the-Middle-Attacks]]). The second degrades performance by manipulating path MTU discovery. Both messages are small but have large effects because hosts trust them.

## Normal versus abnormal flow

Normal ICMP traffic is sparse, comes from routers or endpoints involved in the communication, and relates to actual packets. Abnormal patterns:

- Redirects from a source that is not the current gateway.
- Unreachable messages for destinations the host is actively reaching.
- High rates of echo requests from one source (flood).
- ICMP packets with forged source addresses ([[IP-Spoofing]]).

## Attack mechanisms

1. ICMP redirect: forge a type 5 message claiming a better route via the attacker. Many hosts only accept redirects from their current gateway, but misconfigurations and older systems may accept others.
2. Path MTU manipulation: forge type 3 code 4 (fragmentation needed) with a tiny MTU, causing the victim to shrink packets drastically, which reduces throughput or breaks tunnels.
3. Smurf-style amplification: send echo requests to a broadcast address with the victim's source address so many hosts reply to the victim (historical; most routers now block directed broadcast). See [[Amplification-Attacks]].
4. ICMP floods and tunnels: send high-volume echoes for denial of service ([[ICMP-Flood]]) or hide data in ICMP payloads for covert channels (see [[Tunneling]] and [[Covert-Channels]] in the plan).
5. Topology probing: use time-exceeded replies to map networks ([[Network-Mapping]]).

## Security weakness and root cause

ICMP was designed for a cooperative internet where routers and hosts are trusted. Many operating systems accept redirects and unreachable messages with limited validation, and ICMP has no built-in authentication. Firewalls often permit ICMP broadly because diagnostics need it, giving attackers a channel.

## Impact

- Traffic redirection and interception (redirect attacks).
- Denial of service or severe performance degradation (fragmentation spoofing, floods).
- Bandwidth amplification against a victim (smurf, reflected echoes).
- Information leakage through topology probing.
- Hidden command channels through ICMP payloads.

## Detection methods

- Alert on ICMP redirects from sources that are not legitimate routers.
- Monitor for unreachable messages that contradict successful connections.
- Rate-limit and alert on ICMP echo floods by source.
- Check for directed broadcast echo requests at router interfaces.
- Inspect unusual ICMP payload sizes or contents for tunneling.

Lab capture filters:

```bash
# Capture ICMP redirects (type 5)
sudo tcpdump -i eth0 -n 'icmp[icmptype] == 5'

# Capture ICMP fragmentation-needed messages (type 3 code 4)
sudo tcpdump -i eth0 -n 'icmp[icmptype] == 3 and icmp[icmpcode] == 4'

# Capture all ICMP on the lab interface
sudo tcpdump -i eth0 -n icmp
```

Wireshark display filters: `icmp.type == 5` for redirects, `icmp.type == 3 && icmp.code == 4` for fragmentation-needed, and `icmp.type == 8` for echo requests.

## Prevention and mitigation

- Ignore ICMP redirects on hosts where they are not needed (Linux `net.ipv4.conf.all.accept_redirects=0`; Windows firewall or registry policy).
- Apply ingress filtering (BCP 38 / RFC 3704) to block forged sources.
- Disable directed broadcast forwarding on routers (modern default) to stop smurf attacks.
- Rate-limit ICMP at firewalls while preserving needed diagnostics.
- Use authentication for routing protocols so redirect-like information cannot be forged (see [[Secure-Routing]] in Module 3).
- Encrypt traffic so redirection does not expose content.
- Monitor and alert on ICMP anomalies with an IDS.

## Authorized lab example

Lab attacker `192.168.56.20`, victim `192.168.56.10`, gateway `192.168.56.1`, Ubuntu 24.04 with Scapy.

```bash
# 1) Observe routing and MTU state on the lab victim
ip route show
ip link show dev eth0

# 2) Illustrative Scapy sketch: forge an ICMP redirect to the victim
sudo python3 -c "from scapy.all import IP, ICMP, send; \
send(IP(src='192.168.56.1', dst='192.168.56.10')/ICMP(type=5, code=1, gw='192.168.56.20'))"

# 3) Capture ICMP on the victim to see the forged message
sudo tcpdump -i eth0 -n icmp

# 4) Confirm the victim ignored or accepted the redirect
ip route show

# 5) Cleanup: remove any injected route and restore normal state
sudo ip route del 10.0.0.10 via 192.168.56.20 2>/dev/null || true
```

Purpose: the Scapy packet claims to come from the real gateway (`src=192.168.56.1`) and tells the victim to use `192.168.56.20` as the gateway for a destination. `type=5` is redirect, `code=1` is "redirect for host", and `gw` is the suggested next hop. Most hardened systems ignore this because it did not actually arrive from the gateway's MAC, which is the point of the demonstration. Cleanup removes any route that was added.

Expected output (illustrative): tcpdump shows the forged redirect; the victim's route table usually remains unchanged on a patched system. Errors: "Permission denied" means use `sudo`; if the route changes in your lab, remove it with the cleanup command. Verification: compare `ip route show` before and after.

## Limitations and misconceptions

- Many modern hosts ignore ICMP redirects from non-gateway sources, so the attack often fails outside badly configured labs.
- Smurf attacks are largely historical because directed broadcast is disabled by default on routers.
- ICMP floods are a volumetric DoS and are covered separately in [[ICMP-Flood]].
- Blocking all ICMP breaks path MTU discovery and diagnostics; rate limiting is usually better.

## Relationship to the rest of this module

ICMP-based attacks connect [[IP-Spoofing]], [[ICMP-Flood]], [[Reflection-Attacks]], [[Amplification-Attacks]], and [[Network-Mapping]]. ICMP is documented in [[ICMP]]; protocol abuse is summarised in [[ICMP-Abuse]] in the plan.

## References

- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF, 1981. Accessed 2026-11-23.
- [RFC 3704: Ingress Filtering for Multihomed Networks (BCP 38)](https://www.rfc-editor.org/rfc/rfc3704) — IETF, 2004. Accessed 2026-11-23.
- [MITRE ATT&CK: Adversary-in-the-Middle - ICMP Redirect (T1557.004)](https://attack.mitre.org/techniques/T1557/004/) — MITRE, current. Accessed 2026-11-23.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: ICMP](https://www.wireshark.org/docs/dfref/i/icmp.html) — Wireshark, current. Accessed 2026-11-23.
- [Linux sysctl documentation (proc/sys/net/ipv4)](https://www.kernel.org/doc/Documentation/networking/ip-sysctl.txt) — Linux kernel project, current. Accessed 2026-11-23.
