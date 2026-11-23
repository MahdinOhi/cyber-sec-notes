---
title: Analyzing DHCP Traffic
aliases:
  - DHCP Analysis Lab
  - DHCP Packet Analysis
  - Inspecting DORA
tags:
  - network-security
  - packet-analysis
  - dhcp
  - wireshark
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Analyzing DHCP Traffic

> [!info]+ Key idea
>
> DHCP (Dynamic Host Configuration Protocol) assigns IP addresses and network settings automatically through a four-message exchange called DORA. Because the first messages are broadcasts and the protocol has no built-in authentication, a defender watches for unexpected DHCP servers handing out addresses.

## Title

Analyzing the DHCP DORA Exchange on an Isolated Network

## Objective

You will obtain a lease from a lab DHCP server, capture the four-step DORA exchange, and identify the BOOTP header fields and DHCP options defined in RFC 2131 and RFC 2132. You will then inspect a prepared PCAP containing a rogue DHCP offer and describe how a defender detects it.

## Difficulty

Intermediate.

## Learning Outcomes

- [ ] Capture a complete DHCP Discover, Offer, Request, Acknowledge (DORA) exchange on the lab network.
- [ ] Identify the BOOTP-derived header fields in a DHCP message.
- [ ] Interpret key DHCP options including message type, subnet mask, router, lease time, and DNS server.
- [ ] Explain why DHCP uses UDP ports 67 and 68 and why the early messages are broadcasts.
- [ ] Detect a rogue DHCP server in a prepared PCAP using Wireshark filters.
- [ ] Complete verification and cleanup steps.

## Prerequisites

- [[DHCP]] — the primary theory note for lease allocation and options.
- [[UDP]] and [[IP]] — DHCP runs over UDP, which runs over IP.
- [[ARP]] — the client uses ARP after receiving a lease to verify the address is unused.
- The ARP lab in this directory for broadcast frame familiarity.

## Required Tools

| Tool | Purpose | Assumption |
|---|---|---|
| Wireshark 4.x | Decode DHCP messages and options | Installed on the analysis VM |
| `tshark` | Extract DHCP fields from PCAP | From the `wireshark` package |
| `dhclient` or NetworkManager | Request a lease on the lab client | Ubuntu 24.04 |
| Lab DHCP server | Issue lab-only leases | `dnsmasq` or `isc-dhcp-server` on the lab router |

## Lab Environment

Three VMs on a host-only `192.168.56.0/24` network with no upstream link. The lab router runs the only legitimate DHCP server for the segment and listens on UDP port 67. The client requests a lease from it. A prepared capture `dhcp-rogue.pcapng` contains a contrived offer from an unauthorised server for detection practice. Take snapshots and use `labuser` / `Lab-Only-Password-123`.

> [!warning]+ Authorized use only
>
> Run a DHCP server only on your own isolated lab network. Never start a rogue DHCP service on a shared or production network, never scan public IPs, never intercept third-party traffic, and never bridge the lab to production. Analyse the rogue PCAP offline; do not replay it onto the wire.

## Network Topology

```mermaid
flowchart LR
    A["Analysis VM 192.168.56.10<br/>Wireshark"]
    C["Client VM 192.168.56.20<br/>DHCP client UDP/68"]
    R["Lab router 192.168.56.1<br/>legitimate DHCP server UDP/67"]
    SW["Isolated host-only switch<br/>192.168.56.0/24"]
    P["Prepared PCAP<br/>dhcp-rogue.pcapng"]
    A --- SW
    C --- SW
    R --- SW
    P -.->|"offline analysis"| A
```

The analysis VM sees the broadcast DORA messages. The prepared rogue PCAP is a file only; no second DHCP server runs on the live segment.

## IP Addressing Plan

| Device | Role | IP address | Example MAC address | Notes |
|---|---|---|---|---|
| Lab router | Gateway and legitimate DHCP server | 192.168.56.1 | 02:00:00:00:00:01 | Listens on UDP/67 |
| Analysis VM | Capture and decode | 192.168.56.10 | 02:00:00:00:00:0A | Static address |
| Client VM | DHCP client | Leased from 192.168.56.50–.60 | 02:00:00:00:00:14 | Initially no address |
| DHCP pool | Lease range | 192.168.56.50–192.168.56.60 | — | Lab-only pool |
| Rogue server (PCAP only) | Contrived unauthorised responder | Offers 192.168.56.99 | 02:00:00:00:00:63 | Exists only in prepared file |
| Lab network | Isolated segment | 192.168.56.0/24 | — | Host-only, never bridged |

## Safety Requirements

- Use only the isolated `192.168.56.0/24` host-only network and prepared PCAPs.
- Snapshot all VMs before the lab; restore them during cleanup.
- Use only `labuser` / `Lab-Only-Password-123`.
- Never start a DHCP server on a network you do not control, never scan public IPs, never intercept third-party traffic, never bridge the lab to production.
- Analyse the rogue capture offline only.

## Initial Configuration

1. Start the analysis VM, client VM, and lab router.
2. On the lab router, configure a lab-only DHCP pool. For example with `dnsmasq`: `sudo dnsmasq --no-daemon --interface=eth0 --dhcp-range=192.168.56.50,192.168.56.60,12h --dhcp-option=3,192.168.56.1`.
3. Confirm UDP port 67 is listening: `sudo ss -lunp | grep ':67'`.
4. On the analysis VM, start Wireshark on the lab interface with capture filter `udp port 67 or udp port 68`.
5. On the client, ensure its interface is set to obtain an address automatically (DHCP), then start the capture.
6. Copy `dhcp-rogue.pcapng` into `~/lab-captures/` and verify with `capinfos dhcp-rogue.pcapng`.

## Step-by-Step Procedure

1. On the client, request a lease: `sudo dhclient -v eth0` (use your lab interface name).
2. Watch the Wireshark capture fill with four DHCP messages.
3. Stop the capture and apply the display filter `dhcp`.
4. Click the Discover frame and record the Transaction ID (xid), the client MAC address (chaddr), and the option showing Message Type 1 (Discover).
5. Click the Offer frame and record the Your IP Address (yiaddr) and the options for subnet mask, router, and lease time.
6. Click the Request and Acknowledge frames and confirm the same Transaction ID links all four messages.
7. On the client, confirm the lease with `ip -4 addr show eth0` and `ip route`.
8. Open `dhcp-rogue.pcapng`, filter `dhcp`, and look for an Offer from a server identifier that is not `192.168.56.1`.
9. Note the option 54 (Server Identifier) and option 3 (Router) values in the rogue offer for your report.

## Commands

```bash
# Request a DHCP lease on the lab client (lab VM only)
sudo dhclient -v eth0

# Show the lease just obtained
ip -4 addr show eth0
ip route

# Extract DHCP fields from the live capture
tshark -r ~/lab-captures/dhcp-live.pcap -Y dhcp -T fields \
  -e frame.number -e dhcp.option.dhcp -e dhcp.xid -e dhcp.ip.your \
  -e dhcp.option.server_id -e dhcp.option.router

# List all DHCP offers in the prepared capture
tshark -r ~/lab-captures/dhcp-rogue.pcapng -Y "dhcp.option.dhcp == 2" \
  -T fields -e dhcp.option.server_id -e dhcp.ip.your -e dhcp.option.router
```

Purpose and syntax:

- `dhclient -v eth0` starts a DHCP client on interface `eth0`; `-v` prints each step. It requires root because it changes network configuration.
- `ip -4 addr show eth0` confirms the address assigned to the lab interface; `ip route` shows the default route learned from option 3.
- `tshark -Y dhcp` filters DHCP messages; `-T fields -e <field>` prints selected fields.
- Field names: `dhcp.option.dhcp` is the numeric DHCP message type (1 Discover, 2 Offer, 3 Request, 5 ACK), `dhcp.xid` is the transaction ID, `dhcp.ip.your` is the yiaddr (offered address), `dhcp.option.server_id` is option 54, and `dhcp.option.router` is option 3.
- Privileges: `dhclient` needs root; capture needs root or `wireshark` group; reading a PCAP needs none.
- Expected errors: `dhclient: eth0: interfaces are down` means bring the interface up first with `sudo ip link set eth0 up`; if no offer arrives, check the lab server.
- Verification: all four messages should share the same `dhcp.xid`.

```text
# Wireshark display filters for DHCP analysis
dhcp                              # all DHCP messages
dhcp.option.dhcp == 1             # Discover
dhcp.option.dhcp == 2             # Offer
dhcp.option.dhcp == 3             # Request
dhcp.option.dhcp == 5             # ACK
dhcp.option.dhcp == 6             # NAK
dhcp.option.server_id == 192.168.56.1   # offers from the legitimate server
bootp.option.dhcp == 2            # older field name for Offer in some versions
```

A capture filter of `udp port 67 or udp port 68` is appropriate because DHCP uses those ports; a display filter of `dhcp` is more precise and can be changed after capture.

## Scripts

This Python script reads a prepared PCAP and lists each DHCP server identifier with the addresses it offered, using Scapy. It is read-only.

```python
#!/usr/bin/env python3
# Read-only DHCP server identifier check on a prepared capture.
from collections import Counter
from scapy.all import rdpcap, DHCP, BOOTP

servers = Counter()
for pkt in rdpcap("dhcp-rogue.pcapng"):
    if DHCP in pkt and pkt[DHCP].options:
        opts = dict(
            (k, v) for k, v in pkt[DHCP].options if isinstance(k, str)
        )
        sid = opts.get("server_id")
        if sid:
            servers[(sid, pkt[BOOTP].yiaddr)] += 1

for (sid, offered), n in servers.items():
    verdict = "expected" if sid == "192.168.56.1" else "UNEXPECTED SERVER"
    print(f"{n:3} offer(s)  server_id={sid:15} yiaddr={offered:15} {verdict}")
```

Explanation: `rdpcap` reads the file without network access; `BOOTP.yiaddr` is the offered address; the `server_id` option (54) identifies the responding server. Any server identifier other than the lab router is flagged `UNEXPECTED SERVER`. Run with `python3 dhcp_servers.py`. If Scapy cannot open pcapng, convert it with `tshark -r dhcp-rogue.pcapng -w dhcp-rogue.pcap` first.

## Expected Output

A clean DORA exchange produces four frames. Illustrative:

| No. | Time | Source | Destination | Protocol | Info |
|---|---|---|---|---|---|
| 1 | 0.000 | 0.0.0.0 | 255.255.255.255 | DHCP | Discover Transaction ID 0x8f2a1c |
| 2 | 0.003 | 192.168.56.1 | 255.255.255.255 | DHCP | Offer Transaction ID 0x8f2a1c |
| 3 | 0.004 | 0.0.0.0 | 255.255.255.255 | DHCP | Request Transaction ID 0x8f2a1c |
| 4 | 0.006 | 192.168.56.1 | 255.255.255.255 | DHCP | ACK Transaction ID 0x8f2a1c |

The prepared rogue PCAP shows an additional Offer with server identifier `192.168.56.9` offering `192.168.56.99`, which the script flags as unexpected. This is contrived data for detection practice only.

## Packet-Level Explanation

DHCP messages reuse the BOOTP header defined in RFC 2131, with options added by RFC 2132. A 4-byte magic cookie `0x63825363` marks where options begin.

| Field | Size (bytes) | Meaning |
|---|---|---|
| op | 1 | 1 = client request, 2 = server reply |
| htype | 1 | Hardware address type; 1 = Ethernet |
| hlen | 1 | Hardware address length; 6 for Ethernet |
| hops | 1 | Relay hop count, normally 0 in a lab |
| xid | 4 | Transaction ID linking the DORA messages |
| secs | 2 | Seconds elapsed since the client started |
| flags | 2 | Broadcast flag and reserved bits |
| ciaddr | 4 | Client IP address, 0 until the client has one |
| yiaddr | 4 | "Your" IP address offered by the server |
| siaddr | 4 | Next server address (for example a boot server) |
| giaddr | 4 | Relay agent IP address |
| chaddr | 16 | Client hardware address (MAC) |
| sname | 64 | Optional server host name |
| file | 128 | Optional boot file name |
| options | variable | Begins with magic cookie `0x63825363`, then tagged options |

Common options: 1 subnet mask, 3 router, 6 DNS server, 51 lease time, 53 message type, 54 server identifier. The message type option (53) is what makes a message Discover, Offer, Request, or ACK.

```mermaid
sequenceDiagram
    participant C as Client 192.168.56.20
    participant S as Lab DHCP server 192.168.56.1
    C->>S: Discover (broadcast, xid=0x8f2a1c)
    S->>C: Offer (yiaddr=192.168.56.50, option 54=192.168.56.1)
    C->>S: Request (broadcast, asks for .50)
    S->>C: ACK (confirms .50, lease 12h, router .1)
```

A defender expects one recognised server identifier, offers from addresses inside the approved pool, and a single ACK per transaction. Abnormal activity includes an Offer from an unknown server identifier (possible rogue DHCP, see [[Rogue-DHCP-Server]]), an option 3 router pointing to an unexpected host (traffic redirection), or an overwhelming rate of Discover messages (possible DHCP starvation). Detect by listing server identifiers and comparing them to an approved list, and by alerting on offers outside the pool. Mitigation includes DHCP snooping on switches, which blocks DHCP replies on untrusted ports, plus port security to limit the number of MAC addresses. These defences are discussed, not configured, in this observation lab.

## Security Analysis

DHCP is essential for automatic configuration but trusts the first offer it receives, so an attacker on the segment can redirect traffic by offering a malicious default gateway or DNS server. From a defender's view, DHCP is valuable evidence because the server identifier and option values reveal who configured the network. The limitation is that a capture on one segment cannot see offers sent only to another client, so switch logs and DHCP server logs complement the PCAP. Encryption does not hide DHCP options because the exchange happens before the host has full network settings.

## Verification

1. On the client, run `ip -4 addr show eth0` and confirm an address in `192.168.56.50–.60`.
2. Run `ip route` and confirm the default gateway is `192.168.56.1`.
3. In Wireshark, set `dhcp.option.dhcp == 2` and confirm the live Offer's `dhcp.option.server_id` is `192.168.56.1`.
4. Run the Python script on the prepared PCAP and confirm it flags the unexpected server identifier.

## Troubleshooting

- No Offer arrives: confirm the lab DHCP server is listening on UDP/67 and the client is on the same host-only segment.
- `dhclient` hangs: check for a second DHCP server or a firewall on the lab router blocking UDP/67.
- Wireshark shows BOOTP but not DHCP options: enlarge the capture snaplen or make sure options are not truncated; use `-s 0` in `tcpdump`.
- Field name errors in `tshark`: `dhcp.option.dhcp` is correct in current Wireshark; older versions used `bootp.option.dhcp`.
- Scapy cannot parse pcapng: convert to classic pcap with `tshark -w` as noted above.

## Cleanup

1. Stop the Wireshark capture and release the lab lease with `sudo dhclient -r eth0` on the client (lab VM only).
2. Stop the lab DHCP server with `sudo pkill dnsmasq` on the router.
3. Remove temporary live captures you no longer need: `rm ~/lab-captures/dhcp-live.pcap`.
4. Restore all VMs to the pre-lab snapshot so the client returns to its original network settings.
5. Confirm no capture or DHCP process is running with `pgrep -a tshark` and `pgrep -a dnsmasq`.

## Questions

1. What does DORA stand for, and which messages are broadcasts?
2. Which DHCP option carries the message type, and which carries the server identifier?
3. Why do all four messages share the same Transaction ID?
4. How does DHCP snooping mitigate a rogue DHCP server?
5. Why might a defender compare option 3 (router) values against an approved list?

## References

- [RFC 2131: Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131) — R. Droms, IETF, March 1997, Accessed 2026-11-23.
- [RFC 2132: DHCP Options and BOOTP Vendor Extensions](https://www.rfc-editor.org/rfc/rfc2132) — S. Alexander, IETF, March 1997, Accessed 2026-11-23.
- [Wireshark Display Filter Reference: DHCP](https://www.wireshark.org/docs/dfref/d/dhcp.html) — Wireshark Team, current, Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Team, current 4.x, Accessed 2026-11-23.
- [dhclient(8) man page](https://linux.die.net/man/8/dhclient) — ISC, current, Accessed 2026-11-23.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project, current, Accessed 2026-11-23.
