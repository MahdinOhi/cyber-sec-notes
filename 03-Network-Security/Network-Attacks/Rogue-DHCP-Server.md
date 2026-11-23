---
title: Rogue DHCP Server
aliases:
  - Rogue DHCP Server
  - DHCP Spoofing
  - Malicious DHCP Server
tags:
  - network-security
  - dhcp
  - spoofing
  - man-in-the-middle
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Rogue DHCP Server

> [!info]+ Key idea
>
> A rogue DHCP server answers clients on a network it does not administer, handing out configuration that points the default gateway and DNS server at the attacker. Clients trust DHCP responses by design, so they silently route their traffic through the attacker, creating a man-in-the-middle position.

> [!warning]+ Authorized use only and access-affecting
>
> Run a rogue DHCP server only on an isolated lab network you own (for example `192.168.56.0/24`) with lab VMs. It changes real client configuration and can break connectivity. Snapshot the VMs, use option values pointing at your own attacker VM, and release/renew client leases during cleanup.

## What a rogue DHCP server is

DHCP clients obtain their IP settings by broadcasting a discover message and accepting an offer. There is no built-in authentication of the server in basic DHCP (RFC 2131). Any host on the segment can reply with an offer, and a client typically accepts the first plausible one.

A rogue DHCP server exploits this by offering configuration controlled by the attacker:

- Option 3 (Router) set to the attacker's IP, so the client sends off-subnet traffic to the attacker.
- Option 6 (DNS) set to the attacker's IP, so name lookups can be spoofed (see [[DNS-Spoofing]]).
- Option 5 (Name Server) or other options pointing at attacker services.

It is often paired with [[DHCP-Starvation]], which disables the legitimate server so clients accept the rogue one more readily.

## Prerequisites

- DHCP and the DORA exchange, from [[DHCP]].
- DHCP message format and options, reviewed in [[DHCP-Starvation]].
- [[Man-in-the-Middle-Attacks]] and [[ARP-Spoofing]] for the interception concept.
- UDP and broadcast behaviour, from [[UDP]].
- IP routing and default gateways, from [[IP]].

## Network layer and protocol

DHCP is application layer over UDP: clients use port 68, servers use port 67. Offers are normally broadcast so the client can receive them before it has an address.

### DHCP fields and options used by a rogue server

| Field or option | Size | Legitimate value | Rogue value |
|---|---|---|---|
| OP | 1 byte | 2 (reply) | 2 |
| YIADDR | 4 bytes | Address from the legitimate pool | Attacker-chosen lab address |
| SIADDR | 4 bytes | Next server or 0 | May be set by attacker |
| Option 53 | variable | Message type 2 (OFFER), 5 (ACK) | Same type, attacker-originated |
| Option 54 | variable | Legitimate server identifier | Attacker's IP |
| Option 3 (Router) | variable | Real gateway (for example `192.168.56.1`) | Attacker VM (for example `192.168.56.20`) |
| Option 6 (DNS) | variable | Real DNS server | Attacker VM or rogue resolver |
| Option 51 | variable | Normal lease time | Often long, to persist |

The magic cookie `0x63825363` precedes the options. Attacker tools build these fields automatically, but understanding them is essential for reading captures and writing detections.

## Communication flow

```mermaid
sequenceDiagram
    participant Client as "Lab client 192.168.56.10"
    participant Rogue as "Rogue DHCP 192.168.56.20"
    participant Legit as "Legit DHCP 192.168.56.1"
    participant Attacker as "Attacker services on 192.168.56.20"
    Client->>Rogue: "DHCPDISCOVER (broadcast)"
    Client->>Legit: "DHCPDISCOVER (broadcast)"
    Rogue-->>Client: "DHCPOFFER with router=192.168.56.20"
    Legit-->>Client: "DHCPOFFER with router=192.168.56.1"
    Client->>Rogue: "DHCPREQUEST for rogue offer"
    Rogue-->>Client: "DHCPACK"
    Client->>Attacker: "Off-subnet traffic sent to rogue gateway"
    Client->>Attacker: "DNS queries sent to rogue DNS"
```

Both servers see the broadcast discover. The rogue server's offer may arrive first, or the legitimate server may be disabled by [[DHCP-Starvation]]. Once the client requests the rogue offer and receives the ACK, its routing table and resolver point at the attacker. The attacker then enables IP forwarding to relay traffic and position a sniffer or proxy ([[Man-in-the-Middle-Attacks]]).

## Normal versus abnormal flow

Normal DHCP traffic has one authoritative server replying with known option values. Abnormal signs:

- DHCPOFFER or DHCPACK packets from a source IP or MAC that is not the approved server.
- Option 3 (router) values pointing to an unusual host.
- Two servers answering the same discover.
- Clients whose gateway suddenly changes.

## Attack mechanism

1. Connect an attacker host to the target segment (lab only).
2. Listen for DHCPDISCOVER broadcasts, or pre-empt them after starving the legitimate server.
3. Reply with a DHCPOFFER containing attacker-controlled router and DNS options.
4. Send a DHCPACK when the client requests the offer.
5. Enable IP forwarding and run interception tools so the victim's traffic continues while being observed.
6. Maintain the rogue lease or repeat the process if the client renews.

## Security weakness and root cause

Basic DHCP has no server authentication (RFC 2131). Clients accept offers based on protocol correctness, not identity. Broadcast-based discovery means any device on the segment can hear and answer. The design assumption, again, is a trusted LAN. DHCP snooping and 802.1X were created to restore trust by controlling which ports may send DHCP server messages.

## Impact

- Full traffic interception for victims, enabling credential capture and content injection.
- DNS redirection to attacker-controlled resolvers (see [[DNS-Spoofing]]).
- Denial of service if the rogue gateway does not forward traffic correctly.
- Persistence through long lease times.
- Erosion of trust in automatic network configuration.

## Detection methods

- Switch-side DHCP snooping: drop server messages on untrusted ports and log violations.
- Alert on DHCPOFFER/DHCPACK from unknown IPs or MACs.
- Monitor option 3 and option 6 values for changes from the approved gateway and DNS.
- Endpoint checks of default gateway and DNS settings against a known-good baseline.
- IDS signatures for rogue DHCP server behaviour.
- Watch for two servers replying to one discover.

Lab capture filters:

```bash
# Capture DHCP offers and acknowledgements on the lab interface
sudo tcpdump -i eth0 -n 'port 67 or port 68'

# Show broadcasts that reveal DHCP discovery
sudo tcpdump -i eth0 -n 'broadcast and udp port 67'
```

Wireshark display filters: `dhcp.option.dhcp == 2` for OFFER and `dhcp.option.dhcp == 5` for ACK. Expand the option tree to inspect `Option 3: Router` and `Option 6: Domain Name Server` and verify they match your lab's approved values.

## Prevention and mitigation

- Enable DHCP snooping on switches; mark only legitimate server ports as trusted.
- Use 802.1X to prevent unauthorized devices from joining the segment.
- Use Dynamic ARP Inspection with the snooping binding table to block follow-on ARP poisoning (see [[ARP-Spoofing]]).
- Monitor gateway/DNS settings on endpoints for drift.
- Encrypt traffic with TLS and validate certificates so interception is detectable.
- Consider static configuration for critical infrastructure where practical.
- Use DHCPv6 shield / RA guard analogues for IPv6 (see [[Rogue-Router-Advertisements]] in the plan).

## Authorized lab example

Lab client `192.168.56.10`, legitimate DHCP `192.168.56.1`, attacker VM `192.168.56.20` on Ubuntu 24.04. Use a lab-only service such as `dnsmasq` on the attacker.

```bash
# 1) Prepare an isolated lab-only dnsmasq configuration (illustrative)
# /etc/dnsmasq-lab.conf
# interface=eth0
# dhcp-range=192.168.56.100,192.168.56.110,12h
# dhcp-option=3,192.168.56.20
# dhcp-option=6,192.168.56.20

# 2) Enable forwarding so the victim keeps connectivity
sudo sysctl -w net.ipv4.ip_forward=1

# 3) Start the lab DHCP service in the foreground to observe it
sudo dnsmasq -d -C /etc/dnsmasq-lab.conf

# 4) On the victim, force a fresh DHCP exchange and inspect the result
sudo dhclient -r eth0 && sudo dhclient eth0
ip route show
cat /etc/resolv.conf

# 5) Cleanup: stop dnsmasq with Ctrl-C, disable forwarding, restore lease
sudo sysctl -w net.ipv4.ip_forward=0
sudo dhclient -r eth0 && sudo dhclient eth0
```

Purpose: the `dnsmasq` configuration assigns lab addresses and sets the router and DNS options to the attacker's IP. `ip_forward=1` lets the attacker relay traffic. `dhclient -r` releases the current lease and `dhclient` requests a new one; `ip route show` and `/etc/resolv.conf` reveal the poisoned gateway and DNS settings. Cleanup restores normal configuration.

Expected output (illustrative): after renewal, `ip route` shows `default via 192.168.56.20`, and the resolver file lists `192.168.56.20`. Errors: "dnsmasq: command not found" means install it; "failed to create listening socket: Address already in use" means port 67 is occupied, often by the legitimate server or a system service; if the client ignores the rogue offer, check that the attacker's interface is on the same lab segment.

Verification: capture step 4 with the tcpdump filter and confirm the rogue OFFER/ACK contain option 3 and 6 pointing to `192.168.56.20`. After cleanup, confirm the gateway returns to `192.168.56.1`.

## Limitations and misconceptions

- DHCP snooping on a managed switch blocks rogue servers on untrusted ports entirely.
- Clients may keep an existing lease, so the attacker often waits for renewal or combines the attack with [[DHCP-Starvation]].
- A rogue gateway that cannot forward traffic causes an immediate outage rather than stealthy interception.
- IPv6 uses router advertisements instead of DHCP for default gateways; see [[Rogue-Router-Advertisements]].

## Relationship to the rest of this module

Rogue DHCP is a positioning technique for [[Man-in-the-Middle-Attacks]] and [[DNS-Spoofing]], and a common partner to [[DHCP-Starvation]]. DHCP itself is in [[DHCP]]; protocol-level abuse is summarised in [[DHCP-Attacks]].

## References

- [RFC 2131: Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131) — IETF, 1997. Accessed 2026-11-23.
- [RFC 2132: DHCP Options and BOOTP Vendor Extensions](https://www.rfc-editor.org/rfc/rfc2132) — IETF, 1997. Accessed 2026-11-23.
- [MITRE ATT&CK: Adversary-in-the-Middle - DHCP Spoofing (T1557.003)](https://attack.mitre.org/techniques/T1557/003/) — MITRE, current. Accessed 2026-11-23.
- [Cisco: DHCP Snooping configuration guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3560/software/release/15-0_2_se/configuration/guide/scg3560/swdhcp82.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
- [dnsmasq documentation](https://thekelleys.org.uk/dnsmasq/doc.html) — dnsmasq project, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: DHCP/BOOTP](https://www.wireshark.org/docs/dfref/b/bootp.html) — Wireshark, current. Accessed 2026-11-23.
