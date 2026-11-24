---
title: DHCP Packet
aliases:
  - DHCP Message Format
  - DORA Process
  - RFC 2131
tags:
  - packet-analysis
  - dhcp
  - application-layer
  - rfc-2131
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# DHCP Packet

> [!info]+ Key idea
>
> DHCP automatically gives a device its IP address, subnet mask, gateway, and other settings. Its packet is derived from the older BOOTP format and carries configuration in a block of typed options. Because a client accepts configuration from the first plausible server that answers, a rogue DHCP server can redirect traffic through an attacker, which makes DHCP both essential and security-sensitive.

## Standards and purpose

Dynamic Host Configuration Protocol is defined in RFC 2131, which obsoleted BOOTP while keeping its packet layout for compatibility. DHCP uses UDP. A client sends from port 68 to port 67, and the server replies from port 67 to port 68. A client that has no address uses 0.0.0.0 as its source and 255.255.255.255 as the destination broadcast address, which is why DHCP traffic is visible to every host on the local segment.

The basic exchange is often abbreviated DORA: Discover, Offer, Request, Acknowledgment. The client broadcasts a Discover; servers respond with an Offer containing a proposed address and configuration; the client broadcasts a Request for one offer; the chosen server sends an Acknowledgment. Renewals are shorter exchanges between client and server using unicast. The flow is shown below.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as DHCP Server
    C->>S: DHCP Discover broadcast
    S->>C: DHCP Offer with proposed address
    C->>S: DHCP Request for the offered address
    S->>C: DHCP Acknowledgment with lease and options
    Note over C,S: Client configures its interface and starts the lease timer
```

## The DHCP message field table

The table follows RFC 2131 and the BOOTP-derived layout that it inherits. The fixed portion is 236 bytes, followed by an optional area of up to 312 bytes and a four-byte magic cookie.

| Field | Size in bytes | Purpose and normal value |
|---|---:|---|
| Operation code | 1 | 1 for a client request, 2 for a server reply |
| Hardware type | 1 | 1 for Ethernet, matching ARP hardware type values |
| Hardware address length | 1 | 6 for Ethernet |
| Hops | 1 | Number of relay agents the message has passed, usually 0 locally |
| Transaction ID | 4 | A random value chosen by the client and copied into all messages in the exchange |
| Seconds elapsed | 2 | Seconds since the client began the exchange, used by servers to prioritise |
| Flags | 2 | The broadcast flag and reserved bits |
| Client IP address | 4 | 0.0.0.0 until the client has an address |
| Your IP address | 4 | The address the server offers or assigns to the client |
| Server IP address | 4 | The address of the server, filled in replies |
| Gateway IP address | 4 | Set by a relay agent, otherwise 0.0.0.0 |
| Client hardware address | 16 | The client MAC address, padded to 16 bytes |
| Server host name | 64 | Optional server name, often empty |
| Boot file name | 128 | Optional boot file name, used by network boot, often empty |
| Magic cookie | 4 | The fixed value 99.130.83.99 marking the start of DHCP options |
| Options | Variable | Typed length-value fields carrying configuration |

> [!note]+ Options are type-length-value
>
> Each DHCP option begins with a one-byte tag, followed in most cases by a one-byte length and then the data. A few single-byte options such as the end marker have no length. The client uses these options to learn the subnet mask, default gateway, DNS servers, lease time, domain name, and many other settings. The magic cookie tells the parser where the options begin.

## Common DHCP options

The following table lists frequently seen option codes from RFC 2132 and later assignments. Only a subset appears in any one packet.

| Option code | Name | Purpose |
|---:|---|---|
| 1 | Subnet mask | The mask for the assigned network |
| 3 | Router | The default gateway address |
| 6 | Domain name server | One or more DNS resolver addresses |
| 12 | Host name | The client's requested host name |
| 15 | Domain name | The local DNS domain |
| 28 | Broadcast address | The broadcast address for the subnet |
| 51 | IP address lease time | Requested or granted lease duration in seconds |
| 53 | DHCP message type | Discover, Offer, Request, Decline, Ack, Nak or Release |
| 54 | Server identifier | The IP address of the DHCP server |
| 58 | Renewal time | Time after which the client should renew |
| 59 | Rebinding time | Time after which the client should broadcast to renew |
| 82 | Relay agent information | Added by relay agents, used for security and tracking |

The message type option, code 53, is the most important for an analyst because the fixed header does not say whether a packet is a Discover or an Acknowledgment. The transaction ID ties the four messages of DORA together, and the client hardware address identifies the device.

## Normal versus abnormal behaviour

A normal DORA sequence has a single transaction ID across all four messages. The Discover and Request are broadcasts from 0.0.0.0, while the Offer and Acknowledgment come from the server. The offered address belongs to the local subnet, the options contain a valid mask and gateway, and the lease time is sensible. Renewals occur near the renewal time and are often unicast.

Abnormal behaviour includes the following.

- Multiple servers offering addresses for the same transaction, which may be a misconfiguration or a rogue server.
- An Offer with a gateway address that is not on the local subnet, which may indicate a rogue server attempting to intercept traffic.
- A DHCP Acknowledgment arriving when the client sent a Request for a different server, which indicates a race between servers.
- A very high rate of Discover messages from different MAC addresses, which may indicate a starvation attack.
- Options that are missing or contain implausible values, such as a DNS server outside the expected networks.
- DHCP replies sent to unicast when the client cannot yet accept them, or a broadcast flag that is inconsistent with the client state.
- DHCP traffic from unexpected ports or with a missing magic cookie, which suggests a crafted packet.

> [!tip]+ Follow the transaction ID
>
> When examining a busy DHCP capture, filter on one transaction ID to isolate a single DORA exchange. This is far clearer than reading packets in arrival order, because replies from several servers and renewals from other clients interleave.

## How attackers abuse DHCP

A rogue DHCP server is the primary attack. The attacker starts a DHCP service on the local network and responds to Discover messages faster than the legitimate server, offering an address, a gateway, and DNS servers controlled by the attacker. Victims then send their traffic through the attacker, creating a man-in-the-middle position. Because the attack only requires hosting a service on the local segment, it is often combined with ARP spoofing and credential capture. Defences are described below.

DHCP starvation, also called address exhaustion, floods the server with Discover messages using many forged client hardware addresses. The server assigns every address in its pool to nonexistent clients, so legitimate users cannot obtain an address. When the legitimate server is exhausted, the attacker can then introduce a rogue server to complete the takeover. This is a common two-stage pattern.

Option abuse is also possible. An attacker who controls a server can supply a malicious DNS server, a wrong gateway, or a bogus domain name. Some DHCP clients historically executed configuration in shell or boot scripts, making option injection more dangerous. Modern clients are more cautious, but the principle remains that DHCP configuration is trusted input.

> [!warning]+ Authorized lab only
>
> Run a rogue DHCP server or a starvation test only in an isolated lab with owned virtual machines and a private range such as 192.168.56.0/24. Never serve addresses on a real network, never intercept real users' traffic, and never collect real credentials. Use a lab server you control, verify that DHCP snooping blocks the rogue server, and remove all services and pool changes during cleanup.

## Detection and remediation

The strongest defence is DHCP snooping on managed switches. The switch classifies ports as trusted, where DHCP servers are allowed, and untrusted, where only clients may send requests. Replies on untrusted ports are dropped and logged. DHCP snooping also builds a binding table of MAC address, IP address, port, and lease, which dynamic ARP inspection uses to validate ARP traffic, as described in [[ARP-Packet]]. Additional measures include the following.

- Rate limiting DHCP requests per port to slow starvation attempts.
- Port security to limit the number of MAC addresses per port, described in [[MAC-Addresses]].
- DHCPv6 guard and RA guard for IPv6 equivalent protections, noted in [[IPv6-Packet]].
- Monitoring for more than one DHCP server on a segment and for offers with unexpected gateway or DNS options.
- Encrypting application traffic with TLS so that a redirected path does not expose credentials.

The following commands inspect DHCP traffic in a prepared capture.

```bash
# List DHCP messages with client hardware address and transaction ID
tshark -r lab.pcap -Y dhcp -T fields -e frame.number -e dhcp.option.dhcp -e dhcp.hw.mac_addr -e dhcp.id -e dhcp.ip.your -e dhcp.option.router

# Find DHCP Offer and Acknowledgment messages
tshark -r lab.pcap -Y "dhcp.option.dhcp in {2,5}" -T fields -e frame.number -e ip.src -e dhcp.ip.your -e dhcp.option.router

# Count DHCP messages by transaction ID to find interleaved exchanges
tshark -r lab.pcap -Y dhcp -T fields -e dhcp.id | sort | uniq -c | sort -rn | head -n 20
```

The first command prints the message type, client hardware address, transaction ID, assigned address, and gateway. The second uses numeric message type values: 2 is Offer and 5 is Acknowledgment according to RFC 2132. The third counts messages by transaction ID using standard Unix tools, which makes interleaved DORA exchanges easier to separate and avoids relying on a version-specific statistics window.

```python
from scapy.all import PcapReader, DHCP
from collections import Counter

types = Counter()
with PcapReader("lab.pcap") as reader:
    for pkt in reader:
        if DHCP in pkt and pkt[DHCP].options:
            for opt in pkt[DHCP].options:
                if isinstance(opt, tuple) and opt[0] == "message-type":
                    types[opt[1]] += 1

for msg_type, count in sorted(types.items()):
    print(f"message type {msg_type}: {count} packets")
```

This Scapy script counts DHCP message types. Scapy represents options as a list of tuples, and the message-type option appears with the name `message-type`. A capture dominated by Discover messages with very few Acknowledgments suggests starvation, while multiple servers answering can be found by examining the server identifier option. The script streams the file; larger correlation logic belongs in [[Packet-Analysis-Automation]].

## Practical lab workflow

1. Release and renew a lab client address with `dhclient -r` and `dhclient` while capturing traffic, then identify the four DORA messages.
2. Expand one packet in Wireshark and compare every field with the table above, including the magic cookie and several options.
3. Filter on one transaction ID and follow that exchange end to end.
4. In the lab only, start a controlled rogue DHCP server and observe the client being offered two addresses; capture this and identify the competing server identifier.
5. Enable DHCP snooping on the lab switch and verify that the rogue offer is blocked.
6. In the lab only, generate a small starvation test and confirm that request rate monitoring detects it and that the address pool is protected.
7. Restore the client address, remove the rogue service, and clear the binding table during cleanup.

## Advanced considerations

Relay agents forward DHCP messages between clients and a server on another network. They set the gateway IP address field and may add option 82, which identifies the client's physical location. Option 82 is a security aid because a switch can insert information that a client cannot forge, and a server can use it to apply the right policy. An analyst reading a relayed DHCP packet should expect nonzero gateway and hops fields.

DHCPv6 differs significantly. It uses different message types, uses UDP ports 547 and 546, relies on IPv6 link-local addresses, and often works alongside router advertisements for address assignment. The concepts of IA_NA and DUID replace some IPv4 fields. The packet-level introduction to IPv6 is in [[IPv6-Packet]], and the full protocol is documented in RFC 8415.

Lease timing matters for analysis. A client renews at half the lease time and rebinds at about seven eighths. A capture that includes a renewal shows unicast Request and Acknowledgment messages without a fresh Discover, which can confuse an analyst expecting DORA every time.

## Worked example: the four DORA messages

Consider a lab client with MAC address 00:0c:29:11:22:33 joining a network whose DHCP server is at 192.168.56.1. The values below are illustrative and use a private range.

In the Discover, the operation code is 1 because this is a client request. The client IP address field is 0.0.0.0 because the host has no address yet. The your IP address, server IP, and gateway fields are all zero. The client hardware address field contains the MAC. The transaction ID is a random value that will appear in every message of this exchange. The options begin with the magic cookie and include the DHCP message type set to Discover, a requested host name, and a list of requested parameters such as subnet mask, router, and DNS server.

The server's Offer has operation code 2. It fills the your IP address field with a proposed address, for example 192.168.56.50, and the server identifier option with its own address. The transaction ID is unchanged. The client may receive offers from more than one server, which is why the transaction ID and the server identifier both matter.

In the Request, the client again uses operation 1 and the same transaction ID, but now sets the server identifier option to the address of the server it chose. This tells the other servers that their offers were declined. The client is still using 0.0.0.0 as its source address at this point.

The Acknowledgment has operation 2, the same transaction ID, and fills the your IP address field with the confirmed address. The options carry the subnet mask, the default gateway, DNS servers, the lease time, and the renewal and rebinding timers. The client then configures its interface and starts its timers.

An analyst verifies that the transaction ID is constant across all four messages, that the hardware address is the same, and that the acknowledged address matches the offer. A rogue server typically appears as a second Offer with a different server identifier and different gateway option, which is the signature described in the detection section above.

## Where to go next

Read [[UDP-Packet]] for the transport, [[ARP-Packet]] for how DHCP snooping supports dynamic ARP inspection, [[DNS-Packet]] for the resolver addresses DHCP supplies, and [[IPv6-Packet]] for DHCPv6. Address management concepts are in `01-Networking-Fundamentals/` and network defence in `03-Network-Security/`.

## References

- [RFC 2131: Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131) — IETF, 1997. Accessed 2026-11-25.
- [RFC 2132: DHCP Options and BOOTP Vendor Extensions](https://www.rfc-editor.org/rfc/rfc2132) — IETF, 1997. Accessed 2026-11-25.
- [RFC 8415: Dynamic Host Configuration Protocol for IPv6 (DHCPv6)](https://www.rfc-editor.org/rfc/rfc8415) — IETF, 2018. Accessed 2026-11-25.
- [Wireshark: DHCP Dissector](https://www.wireshark.org/docs/dfref/d/dhcp.html) — Wireshark documentation team, current. Accessed 2026-11-25.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy contributors, current. Accessed 2026-11-25.
- [Cisco: DHCP Snooping Configuration Guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-9/configuration_guide/sec/b_179_sec_9300_cg/dhcp_snooping.html) — Cisco Systems, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Adversary-in-the-Middle](https://attack.mitre.org/techniques/T1557/) — MITRE, current. Accessed 2026-11-25.
