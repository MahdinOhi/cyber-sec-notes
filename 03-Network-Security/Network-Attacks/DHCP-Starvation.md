---
title: DHCP Starvation
aliases:
  - DHCP Starvation
  - DHCP Exhaustion
  - DHCP Pool Depletion
tags:
  - network-security
  - dhcp
  - denial-of-service
  - layer-2
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# DHCP Starvation

> [!info]+ Key idea
>
> DHCP starvation exhausts a DHCP server's pool of IP addresses by sending many requests with different forged client hardware addresses. Once the pool is empty, legitimate users cannot obtain an address, which is a denial of service and often a setup step for a rogue DHCP server.

> [!warning]+ Authorized use only and access-affecting
>
> Starvation denies address assignment to real users. Run it only against a lab DHCP server on an isolated network (for example `192.168.56.0/24`) with no legitimate clients. Snapshot the DHCP server, limit the attack to a few addresses, and release/restore the pool during cleanup.

## What DHCP starvation is

DHCP (Dynamic Host Configuration Protocol, RFC 2131) automatically gives devices an IP address, subnet mask, default gateway, DNS servers, and a lease time. The server maintains a pool of addresses and leases them to clients identified by their client hardware address (CHADDR, normally the client's MAC).

In DHCP starvation, an attacker sends a flood of DHCPDISCOVER or DHCPREQUEST messages with random CHADDR values. The server treats each as a new client and allocates an address from the pool. After enough requests, every address is leased, and genuine clients receive no offer.

## Prerequisites

- DHCP operation and the DORA exchange, from [[DHCP]].
- UDP basics, from [[UDP]].
- IP addressing and subnetting, from [[IP]] and [[Subnetting-Fundamentals]].
- Ethernet and MAC addresses, from [[MAC-Spoofing]].
- The rogue-server follow-on attack in [[Rogue-DHCP-Server]].

## Network layer and protocol

DHCP is an application-layer protocol carried in UDP. Clients send to UDP port 67 (server); servers reply to UDP port 68 (client). DHCP evolved from BOOTP and keeps a similar fixed-format header followed by variable options.

### DHCP message format (RFC 2131)

| Field | Size (bytes) | Meaning | Use in starvation |
|---|---|---|---|
| OP | 1 | 1 = request from client, 2 = reply from server | 1 for forged requests |
| HTYPE | 1 | Hardware type (1 = Ethernet) | 1 |
| HLEN | 1 | Hardware address length (6 for Ethernet) | 6 |
| HOPS | 1 | Relay hop count | 0 |
| Transaction ID (xid) | 4 | Matches request to reply | Random per request |
| SECONDS | 2 | Seconds since client began acquisition | Usually 0 |
| FLAGS | 2 | Broadcast flag | May set broadcast |
| CIADDR | 4 | Client IP if already configured | 0 |
| YIADDR | 4 | Your (assigned) IP, filled by server | 0 in requests |
| SIADDR | 4 | Next server (for boot) | 0 |
| GIADDR | 4 | Relay agent IP | 0 |
| CHADDR | 16 | Client hardware address | Forged with random MACs |
| SNAME | 64 | Server name | 0 |
| FILE | 128 | Boot file name | 0 |
| OPTIONS | variable | Magic cookie 0x63825363 then TLV options | Option 53 sets message type |

Important options:

| Option number | Name | Purpose |
|---|---|---|
| 53 | DHCP Message Type | 1 = DISCOVER, 2 = OFFER, 3 = REQUEST, 5 = ACK |
| 54 | Server Identifier | Identifies the DHCP server |
| 3 | Router | Default gateway handed to clients |
| 6 | Domain Name Server | DNS server list handed to clients |
| 51 | IP Address Lease Time | How long the assignment is valid |

## Communication flow

Normal DHCP uses the DORA sequence (Discover, Offer, Request, Acknowledge). Starvation floods the first step with unique hardware addresses.

```mermaid
sequenceDiagram
    participant Attacker as "Lab attacker 192.168.56.20"
    participant DHCP as "Lab DHCP server 192.168.56.1"
    participant Pool as "Address pool"
    participant Legit as "Legitimate lab client"
    Note over Attacker,Pool: "Starvation"
    loop "Many forged clients"
        Attacker->>DHCP: "DHCPDISCOVER with random CHADDR"
        DHCP->>Pool: "Reserve one address"
        DHCP-->>Attacker: "DHCPOFFER (ignored)"
    end
    Pool->>Pool: "Pool exhausted"
    Note over Legit,DHCP: "Legitimate client fails"
    Legit->>DHCP: "DHCPDISCOVER with real MAC"
    DHCP-->>Legit: "No offer available"
```

The loop is the attack: each forged DISCOVER consumes one address. When the pool is empty, the legitimate client's DISCOVER gets no OFFER, so it cannot join the network.

## Normal versus abnormal flow

Normal DORA has a modest rate, CHADDR values matching the actual Ethernet source MAC, and a balance of DISCOVER/OFFER/REQUEST/ACK messages. Abnormal patterns:

- Very high rate of DHCPDISCOVER messages from one source MAC.
- CHADDR values that do not match the Ethernet source MAC.
- Many different CHADDR values in a short time.
- Pool utilisation rising sharply without corresponding clients.

## Attack mechanism

1. Send DHCPDISCOVER messages with randomly generated CHADDR values.
2. The server reserves an address and sends an OFFER for each.
3. Optionally send DHCPREQUEST messages to make the leases firm.
4. Repeat until the pool is exhausted.
5. Legitimate clients are now denied addresses, which may drive them to accept a rogue server (see [[Rogue-DHCP-Server]]).

Tools in a lab include `dhcpstarv`, `yersinia`, `bettercap`, or a Scapy script. The forged field is CHADDR; the packet is otherwise a normal DHCPDISCOVER.

## Security weakness and root cause

DHCP was designed for a trusted LAN where clients are honest. RFC 2131 has no built-in authentication of clients, and the server trusts CHADDR as the client identity. Because CHADDR is just a field in the payload, anyone can change it. Switches that do not validate CHADDR against the Ethernet source allow the flood to succeed.

## Impact

- Availability: legitimate users cannot obtain an address and lose network access.
- Facilitation: a following rogue DHCP attack can take over as the address authority.
- Resource exhaustion: server memory and lease tables are consumed.
- Confusion in logs and inventory systems, which record many fake clients.

## Detection methods

- Sudden spike in DHCPDISCOVER rate, especially from one Ethernet source.
- Mismatch between CHADDR and the frame's source MAC.
- Rapid pool depletion and many leases with random hardware addresses.
- DHCP server logs showing many clients with unrealistic vendor patterns.
- Switch port seeing an unusually high number of DHCP broadcasts from one port.

Lab capture filters:

```bash
# Capture DHCP traffic on the lab interface
sudo tcpdump -i eth0 -n 'port 67 or port 68'

# Show only DHCPDISCOVER messages (option 53 = 1)
sudo tcpdump -i eth0 -n 'udp port 67 and udp[248] = 1'
```

The byte offset in the second filter depends on the DHCP packet layout and is illustrative; use Wireshark's `dhcp.option.dhcp == 1` display filter for a reliable match. Wireshark filters: `bootp` for all DHCP/BOOTP and `dhcp.option.dhcp == 1` for DISCOVER. To spot a forged client, expand the DHCP section in the packet details and compare the Client Hardware Address field with the Ethernet source MAC shown in the frame section.

## Prevention and mitigation

- DHCP snooping on switches, which limits DHCP messages to trusted ports and can rate-limit them.
- Port security limiting the number of MAC addresses per port.
- DHCP server configuration that only leases to known MACs where practical, or that validates CHADDR against the source MAC.
- Rate limiting of DHCP requests at the server or switch.
- 802.1X authentication so only authorized devices can connect.
- Monitoring of pool utilisation with alerts on abnormal depletion.
- Splitting large broadcast domains to reduce the blast radius.

## Authorized lab example

Assume a lab DHCP server on `192.168.56.1` with a small pool (for example `192.168.56.100-192.168.56.110`) and an attacker VM `192.168.56.20` on Ubuntu 24.04.

```bash
# 1) Check current pool usage on the lab server (example uses ISC DHCP)
grep -c 'lease' /var/lib/dhcp/dhcpd.leases

# 2) Observe normal DHCP traffic before the exercise
sudo tcpdump -i eth0 -n 'port 67 or port 68'

# 3) Run a starvation tool on the lab interface; press Ctrl-C after a few seconds
sudo dhcpstarv -i eth0

# 4) Watch offers accumulate and the pool shrink
sudo tcpdump -i eth0 -n 'port 67 or port 68' -c 30

# 5) Cleanup: stop the tool, restart the DHCP service and clear leases
sudo systemctl restart isc-dhcp-server
```

Purpose and flags: `dhcpstarv -i eth0` sends forged DHCPDISCOVER packets on the chosen interface; stop it quickly with Ctrl-C so the lab pool is not fully destroyed. Check the tool's own help output for version-specific options rather than assuming flags. tcpdump shows the DISCOVER/OFFER pairs. Restarting the DHCP server in cleanup restores normal operation; check your distribution's service name (`isc-dhcp-server` or `dhcpd`).

Expected output (illustrative): repeated `DHCPDISCOVER`/`DHCPOFFER` pairs in tcpdump, with different CHADDR values in the offers. Errors: "dhcpstarv: command not found" means install the lab tool; "permutation" or raw-socket errors mean use `sudo`. Verification: on the server, confirm lease count rose by roughly the number of forged clients, then confirm it resets after cleanup.

## Limitations and misconceptions

- Starvation denies service; it does not by itself steal traffic. It is often paired with [[Rogue-DHCP-Server]].
- Many servers now rate-limit or validate requests, so the classic flood may be less effective.
- Leases expire, so the attack needs maintenance to persist.
- DHCP snooping on a switch blocks forged DHCP from untrusted ports entirely.

## Relationship to the rest of this module

DHCP starvation is the precursor to [[Rogue-DHCP-Server]] and enables [[Man-in-the-Middle-Attacks]]. DHCP itself is documented in [[DHCP]] and [[DHCP-Attacks]] in the plan. The pooling concept relates to [[Resource-Exhaustion]] and [[DoS-Fundamentals]].

## References

- [RFC 2131: Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131) — IETF, 1997. Accessed 2026-11-23.
- [RFC 2132: DHCP Options and BOOTP Vendor Extensions](https://www.rfc-editor.org/rfc/rfc2132) — IETF, 1997. Accessed 2026-11-23.
- [MITRE ATT&CK: Adversary-in-the-Middle - DHCP Spoofing (T1557.003)](https://attack.mitre.org/techniques/T1557/003/) — MITRE, current. Accessed 2026-11-23.
- [Cisco: DHCP Snooping configuration guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3560/software/release/15-0_2_se/configuration/guide/scg3560/swdhcp82.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: DHCP/BOOTP](https://www.wireshark.org/docs/dfref/b/bootp.html) — Wireshark, current. Accessed 2026-11-23.
- [ISC DHCP documentation](https://kb.isc.org/docs/isc-dhcp-41-manual-pages-dhcpdconf) — Internet Systems Consortium, version 4.x. Accessed 2026-11-23.
