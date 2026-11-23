---
title: ARP Cache Poisoning
aliases:
  - ARP Poisoning
  - ARP Cache Poisoning
  - ARP Table Poisoning
tags:
  - network-security
  - spoofing
  - arp
  - layer-2
  - cache
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# ARP Cache Poisoning

> [!info]+ Key idea
>
> ARP cache poisoning is the corruption of a host's ARP cache with false IP-to-MAC mappings. Where [[ARP-Spoofing]] emphasizes impersonating a host, this note focuses on the cache itself: how entries are learned, aged, and overwritten, and how an attacker turns the cache into a weapon for redirection and interception.

> [!warning]+ Authorized use only and access-affecting
>
> Poison caches only on isolated VMs you own (for example `192.168.56.10` and `192.168.56.20` on a host-only network). Poisoned caches break connectivity if forwarding is not maintained. Snapshot the VMs, note original mappings, and flush caches during cleanup.

## What ARP cache poisoning means

The ARP cache (also called the ARP table or neighbour table) is a small in-memory table that maps IPv4 addresses to MAC addresses. It exists because resolving an address with a broadcast is expensive; the answer is cached for a short time. On Linux you can view it with `ip neigh show`; on Windows with `arp -a`.

ARP cache poisoning is the injection of incorrect entries into this table. Once an entry is poisoned, the victim constructs Ethernet frames with the attacker's MAC as the destination for that IP, even though the IP header still names the legitimate destination. The frame therefore arrives at the attacker's interface.

## Prerequisites

- ARP request/reply exchange and the cache, from [[ARP]].
- Ethernet frame fields and MAC addresses, from [[MAC-Spoofing]].
- The impersonation attack in [[ARP-Spoofing]] (read it first).
- IPv4 addressing, from [[IP]].

## Network layer and protocol

ARP is a layer-2 protocol defined in RFC 826. The poisoning targets the cache, but the trigger is an ARP message with forged Sender Protocol Address (SPA) and Sender Hardware Address (SHA) fields.

### ARP fields relevant to poisoning (RFC 826)

| Field | Size (bits) | Role in poisoning |
|---|---|---|
| Operation | 16 | 1 request, 2 reply; forged replies are common triggers |
| Sender hardware address (SHA) | 48 | The MAC being advertised (often the attacker's) |
| Sender protocol address (SPA) | 32 | The IP being claimed (often the gateway's) |
| Target hardware address (THA) | 48 | The victim's MAC in a directed reply |
| Target protocol address (TPA) | 32 | The victim's IP |

A poisoning reply typically sets SPA to the IP being hijacked, SHA to the attacker's MAC, TPA to the victim's IP, and THA to the victim's MAC. Some stacks also accept "gratuitous" ARP where SPA equals TPA and the target is broadcast.

### Cache entry lifecycle

| Stage | What happens | Relevance |
|---|---|---|
| Learn | A reply is received and the mapping is stored | Forged replies are accepted here |
| Use | Outgoing frames use the cached MAC | Victim sends traffic to attacker |
| Age | Entry expires after a timeout (implementation-specific) | Attacker must re-poison periodically |
| Overwrite | A new reply replaces an existing mapping | Repeated forged replies keep the poison active |

The cache is stateful even though ARP itself is stateless. That mismatch is central: the protocol accepts claims without proof, and the cache trusts them for a period.

## Communication flow and cache state

```mermaid
sequenceDiagram
    participant Victim as "Lab victim 192.168.56.10"
    participant Cache as "Victim ARP cache"
    participant Attacker as "Lab attacker 192.168.56.20"
    participant GW as "Lab gateway 192.168.56.1"
    Victim->>Cache: "Store 192.168.56.1 -> MAC GW (legitimate)"
    Note over Attacker,Cache: "Poisoning sequence"
    Attacker->>Victim: "ARP reply: 192.168.56.1 -> MAC ATT"
    Victim->>Cache: "Overwrite entry with MAC ATT"
    Attacker->>GW: "ARP reply: 192.168.56.10 -> MAC ATT"
    Note over GW: "Gateway cache also poisoned"
    Victim->>Attacker: "Frames for gateway now arrive at attacker"
    Attacker->>GW: "Frames relayed onward"
    Note over Attacker,Cache: "Maintenance: repeat replies before timeout"
    Attacker->>Victim: "Periodic forged ARP reply"
```

The diagram shows both caches being poisoned and the maintenance loop. Poisoning one direction only intercepts traffic one way; full interception requires poisoning both the victim and the gateway, then relaying traffic with IP forwarding enabled (as in [[Man-in-the-Middle-Attacks]]).

## Normal versus abnormal flow

Normal: a host broadcasts a request for an IP it lacks; the true owner replies; the mapping is learned and remains stable until it expires. Abnormal: unsolicited replies arrive for addresses the host did not ask about, mappings flip between MACs, and one MAC is advertised for many IPs.

A subtle abnormal case is "cache flapping": an attacker and a defensive static entry or legitimate owner keep overwriting the same mapping, causing intermittent connectivity. This is a strong detection signal.

## Attack mechanism

1. Choose a target IP to hijack (commonly the default gateway).
2. Forge ARP replies with SPA = target IP and SHA = attacker MAC.
3. Send them to the victim (directed) or to the broadcast address (gratuitous).
4. Repeat at intervals shorter than the cache timeout.
5. Optionally poison the gateway's cache for the victim's IP to intercept return traffic.
6. Enable IP forwarding so traffic is relayed and the attack stays unnoticed.

Tools: `arpspoof`, `ettercap`, `bettercap`, or a Scapy loop. The packet-level content is the ARP header shown above; no IP header is involved.

## Security weakness and root cause

RFC 826 provides no mechanism to authenticate the sender of an ARP reply, and many implementations update cache entries from unsolicited replies. There is also no freshness or ownership proof. These design choices, made for a trusted LAN, allow any device on the segment to rewrite another device's cache.

## Impact

- Traffic redirection and interception, enabling credential theft and data modification.
- Denial of service when poisoned entries are not maintained or forwarding fails.
- Corruption of network monitoring and logging because flows appear to originate from the attacker.
- Facilitation of downstream attacks such as [[DNS-Spoofing]], [[Session-Hijacking]], and HTTPS downgrading attempts.

## Detection methods

- Compare the cache against a known-good mapping database; alert on changes.
- Detect unsolicited ARP replies and repeated replies for the same IP.
- Watch for one MAC claiming multiple IPs, or one IP mapped to multiple MACs.
- Use arpwatch or similar tools that report address-MAC pairing changes by email or log.
- Switch-side: DAI logs and DHCP snooping mismatch alerts.
- Endpoint-side: anomalous ARP cache entries reported by EDR agents.

Lab capture filters:

```bash
# Display ARP replies with sender IP and MAC visible
sudo tcpdump -i eth0 -n -e 'arp and arp[6:2] == 2'

# Watch for repeated claims about the gateway IP
sudo tcpdump -i eth0 -n -e 'arp and arp[8:4] = 192.168.56.1'
```

`arp[6:2]` is the operation field; `arp[8:4]` is the sender protocol (IP) address. Wireshark filters: `arp.opcode == 2` and `arp.src.proto_ipv4 == 192.168.56.1`.

## Prevention and mitigation

- Dynamic ARP Inspection (DAI) validating ARP against DHCP snooping bindings.
- DHCP snooping to create trusted IP-MAC-port bindings.
- Static ARP entries for gateways and critical servers on small, stable networks.
- 802.1X and port security to keep unauthorized devices off the segment.
- Encryption at higher layers (TLS, IPsec, secure DNS) so redirected traffic is not useful.
- Segmentation and private VLANs to limit the broadcast domain (see [[VLAN-Hopping]]).
- Monitoring and alerting on cache changes and ARP anomalies.

## Authorized lab example

Victim `192.168.56.10`, attacker `192.168.56.20`, gateway `192.168.56.1`, Ubuntu 24.04.

```bash
# Observe the legitimate mapping before the exercise
ip neigh show 192.168.56.1

# Poison the victim's cache with a Scapy loop (one reply shown; repeat periodically)
sudo python3 -c "from scapy.all import ARP, send; send(ARP(op=2, psrc='192.168.56.1', hwsrc='02:00:00:00:00:aa', pdst='192.168.56.10', hwdst='02:00:00:00:00:bb'))"

# Verify the cache changed on the victim (run on the victim VM)
ip neigh show 192.168.56.1

# Cleanup: flush stale neighbour entries on victim and gateway
sudo ip -s -s neigh flush all
```

Purpose: `psrc` is the forged gateway IP, `hwsrc` is the attacker's MAC (or a chosen lab MAC), `pdst` and `hwdst` identify the victim. `op=2` makes it a reply. The victim's cache should now show the forged MAC for the gateway IP. Flushing removes the poisoned entry so normal resolution returns.

Expected output (illustrative): before poisoning, `192.168.56.1 dev eth0 lladdr 00:1a:2b:3c:4d:5e`; after, the lladdr matches `02:00:00:00:00:aa`. Errors: "Permission denied" means use `sudo`; "Invalid MAC address" means the `hwsrc` format is wrong; if the victim does not update, its OS may ignore unsolicited replies, in which case sending a broadcast gratuitous ARP or using a directed request-reply pattern is needed.

Verification: run the tcpdump filter on the victim during poisoning and confirm the forged reply is visible; then confirm the cache entry matches its SHA/SPA values.

## Limitations and misconceptions

- Some systems require the attacker to first send a request so the reply matches an outstanding query.
- Static ARP entries cannot be overwritten by forged replies, though other attack paths remain.
- Cache timeouts vary; poisoning must be refreshed on schedule.
- ARP poisoning is confined to the local broadcast domain; it cannot cross a router by itself.

## Relationship to the rest of this module

ARP cache poisoning is the cache-centric view of [[ARP-Spoofing]] and a building block of [[Man-in-the-Middle-Attacks]], [[DNS-Spoofing]], and [[Session-Hijacking]]. Related layer-2 techniques are [[MAC-Flooding]] and [[Switch-Table-Attacks]].

## References

- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — IETF, 1982. Accessed 2026-11-23.
- [MITRE ATT&CK: Adversary-in-the-Middle - ARP Cache Poisoning (T1557.002)](https://attack.mitre.org/techniques/T1557/002/) — MITRE, current. Accessed 2026-11-23.
- [Cisco: Dynamic ARP Inspection configuration guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3560/software/release/15-0_2_se/configuration/guide/scg3560/swdynarp.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project, current. Accessed 2026-11-23.
- [Linux ip-neighbour man page](https://man7.org/linux/man-pages/man8/ip-neighbour.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: ARP](https://www.wireshark.org/docs/dfref/a/arp.html) — Wireshark, current. Accessed 2026-11-23.
