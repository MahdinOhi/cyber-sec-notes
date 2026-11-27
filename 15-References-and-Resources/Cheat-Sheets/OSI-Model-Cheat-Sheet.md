---
title: OSI Model Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: beginner
status: UNVERIFIED
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - networking
  - osi-model
url: https://www.itu.int/rec/T-REC-X.200-199407-I/en
related_modules:
  - 01-Networking-Fundamentals/
  - 03-Network-Security/
  - 15-References-and-Resources/
---

# OSI Model Cheat Sheet

> [!info]+ Key idea
>
> The OSI model is a seven-layer reference framework that divides network communication into application, presentation, session, transport, network, data link, and physical layers. It is a teaching and troubleshooting model, not a protocol that runs on a network.

## 1. Topic and Purpose

The Open Systems Interconnection (OSI) reference model was published as ISO/IEC 7498-1 and as ITU-T Recommendation X.200. It describes communication between systems as seven layers. Each layer provides services to the layer above it and uses services from the layer below it. The model was designed to make different vendors' equipment interoperable by giving engineers a common vocabulary.

Modern networks run TCP/IP, which does not map perfectly onto seven layers. The TCP/IP model has four or five layers depending on the author. Despite this, the OSI vocabulary remains universal. A network engineer says "a layer 3 problem" to mean a routing or IP addressing problem. A security analyst says "layer 7 attack" to mean an attack against application logic such as HTTP. A firewall vendor advertises "layer 7 inspection" to indicate that it understands application protocols rather than only ports.

The purpose of this cheat sheet is to give the learner three things: a reliable table of the seven layers, the protocol and device examples associated with each layer, and a set of verification commands that make the abstract layers concrete in a lab. The deeper theory belongs in `01-Networking-Fundamentals/Network-Models/`. This sheet is the quick reminder used during exercises.

> [!note]+ Model versus implementation
>
> A layer is a concept. A protocol is a rule set that implements layer functions. A device is hardware that forwards traffic. Do not treat the six words as interchangeable.

## 2. Prerequisites

- Basic idea of a network packet (a formatted block of data with headers and payload).
- Familiarity with the terms client, server, and router.
- A lab host with `ip`, `ping`, and `curl` available, or Windows equivalents.
- Willingness to accept that the mapping is approximate. The OSI layers are a model, and real protocols often span more than one layer.

## 3. Command Summary

| Command | Layer it demonstrates | Purpose | Basic syntax |
|---|---|---|---|
| `curl -I` | 7 Application | Fetch HTTP response headers | `curl -I https://example.invalid/` |
| `openssl s_client` | 6 Presentation | Inspect a TLS session | `openssl s_client -connect lab.example:443` |
| `ss -tuln` | 4 Transport | List TCP and UDP endpoints | `ss -tuln` |
| `ping` | 3 Network | Test IP reachability with ICMP | `ping -c 3 192.168.56.10` |
| `ip -br addr` | 3 and 2 | Show addresses and interfaces | `ip -br addr show` |
| `ip neigh` | 2 Data link | Show the ARP or neighbour table | `ip neigh show` |
| `ethtool` | 1 Physical | Show link speed and duplex | `ethtool eth0` |
| `Get-NetIPAddress` | 3 Network | Windows address display | `Get-NetIPAddress` |

## 4. Syntax and Parameters

### The seven layers

| Number | Layer | Core job | Example protocols or data units | Example hardware |
|---:|---|---|---|---|
| 7 | Application | Provide network services to user programs | HTTP, DNS, SMTP, FTP | Application gateway |
| 6 | Presentation | Translate, encrypt, and compress data | TLS, JPEG, ASCII, JSON encoding | None dedicated |
| 5 | Session | Establish, manage, and end sessions | NetBIOS, RPC control, TLS session state | None dedicated |
| 4 | Transport | End-to-end delivery, segmentation, reliability | TCP, UDP, SCTP | Layer 4 switch |
| 3 | Network | Logical addressing and routing | IP, ICMP, IPsec, OSPF | Router, layer 3 switch |
| 2 | Data link | Framing and delivery on one local link | Ethernet, ARP, PPP, VLAN tags | Switch, bridge, NIC |
| 1 | Physical | Bits, voltages, light signals, connectors | Ethernet PHY, Wi-Fi radio, fibre | Hub, cable, transceiver |

The physical layer deals with the electrical, optical, or radio properties of the medium rather than with packet structure.

### Encapsulation

Encapsulation is the process of wrapping data with headers as it moves down the layers on the sender, and removing those headers as it moves up on the receiver.

1. Application data is produced by a program, for example an HTTP request.
2. The presentation layer may encode or encrypt that data, for example with TLS.
3. The session layer maintains the conversation state.
4. The transport layer adds a TCP or UDP header, creating a segment or datagram.
5. The network layer adds an IP header, creating a packet.
6. The data link layer adds a frame header and trailer, creating a frame.
7. The physical layer transmits bits as electrical, optical, or radio signals.

On the receiver the order reverses. Each layer reads only the header intended for it and passes the rest upward. A useful mnemonic for the order is "All People Seem To Need Data Processing", though the reader should learn the layer names rather than rely on the phrase.

### Layer 2 addresses versus layer 3 addresses

A media access control (MAC) address identifies a network interface on a local link. An IP address identifies an endpoint in an internetwork. The Address Resolution Protocol (ARP) maps an IPv4 address to a MAC address on the local network. IPv6 uses Neighbor Discovery instead. This distinction explains why `ip neigh` shows MAC addresses while `ip addr` shows IP addresses.

### `curl -I`

`curl` is a command-line client that transfers data with a URL. `-I` sends a HEAD request and prints only the response headers. `-v` prints verbose connection details including the HTTP version and TLS handshake summary. `-X` selects a method explicitly. The reader must use only lab or public documentation hosts.

```bash
curl -I https://www.example.com/
```

Illustrative output begins with an HTTP status line such as `HTTP/2 200` followed by header lines such as `content-type:` and `server:`. The exact headers depend on the server.

### `ip neigh`

`ip neigh` displays the neighbour table, which is the IPv4 ARP cache or the IPv6 Neighbor Discovery cache. `show` is the default action. `flush` clears entries and requires care because it can interrupt local communication until ARP resolves again.

```bash
ip neigh show dev eth0
```

Each line contains an IP address, the word `dev`, the interface, a MAC address, and a state such as `REACHABLE` or `STALE`.

### `ethtool`

`ethtool` queries and changes network interface controller settings. `ethtool eth0` prints link status, speed, duplex, and auto-negotiation state. Changing settings with `-s` can disconnect the interface and must be done only in a lab.

```bash
ethtool eth0
```

## 5. Practical Examples

### Example 1 — Walk down the layers for a web request

```bash
curl -I https://www.example.com/
```

Explanation of the layers involved: DNS resolves the name at layer 7; TLS protects the data at layer 6; the TCP session is established at layer 4; IP routes the packets at layer 3; Ethernet frames carry them at layer 2; and the NIC transmits bits at layer 1.

### Example 2 — Observe the transport layer endpoints

```bash
ss -tuln
```

A line such as `tcp LISTEN 0 511 0.0.0.0:443 0.0.0.0:*` shows a service accepting TCP connections on port 443 on all local interfaces. The asterisk in the peer column means no specific peer is associated with a listening socket.

### Example 3 — Observe the network and data link layers together

```bash
ip -br addr show
ip neigh show
```

The first command shows IP addresses assigned to interfaces. The second shows the MAC address resolved for a neighbouring IP. Comparing them makes the layer 3 to layer 2 relationship visible.

### Example 4 — Observe the physical layer

```bash
ethtool eth0
```

Look for `Link detected: yes`, `Speed: 1000Mb/s`, and `Duplex: Full`. A `Link detected: no` result points to a cable, interface, or switch port problem at layer 1.

### Example 5 — Windows equivalent of the address check

```powershell
Get-NetIPAddress -AddressFamily IPv4 | Format-Table InterfaceAlias, IPAddress, PrefixLength
```

`Get-NetIPAddress` returns address objects. `Format-Table` selects and arranges properties. `Where-Object` can filter by interface. The pipeline passes objects rather than plain text, which is a PowerShell convention discussed in [[PowerShell-Cheat-Sheet]].

## 6. Output Format

Illustrative `ip -br addr show` output:

```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0             UP             192.168.56.10/24 fe80::a00:27ff:fe4e:1/64
```

The columns are interface name, administrative state, and addresses in CIDR notation. `UP` means the interface is administratively enabled and has link. `UNKNOWN` on loopback is normal on many systems.

Illustrative `ip neigh show` output:

```text
192.168.56.1 dev eth0 lladdr 00:1a:2b:3c:4d:5e REACHABLE
```

The `lladdr` field is the link-layer address, which is a MAC address on Ethernet. `REACHABLE` means the entry was recently confirmed. All addresses and MAC values here are synthetic.

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| `ethtool: command not found` | Package not installed | Install the ethtool package in the lab |
| `Link detected: no` | Cable, interface, or switch port down | Check the physical connection and interface state |
| `ip neigh` shows `INCOMPLETE` | ARP did not resolve | Verify the neighbour address and local subnet |
| `curl` returns a DNS error | Name resolution failed at layer 7 support service | Check DNS with [[DNS-Cheat-Sheet]] |
| `curl` returns a TLS error | Certificate or protocol mismatch | Check time, trust store, and TLS version in the lab |
| Connection refused | No listener at layer 4 | Use `ss -tuln` to find the actual port |

## 8. Troubleshooting

Use the model as a checklist and work from layer 1 upward.

1. Layer 1: confirm link with `ethtool` or the interface indicator. Replace cables or enable the interface if needed.
2. Layer 2: confirm the interface has a MAC address and check `ip neigh` for the gateway.
3. Layer 3: confirm an IP address and correct subnet mask with `ip -br addr`. Ping the gateway, then a remote lab host.
4. Layer 4: confirm that a service listens with `ss -tuln` and that a firewall is not dropping the port.
5. Layer 6: if TLS is involved, check certificate validity and the negotiated version with `openssl s_client`.
6. Layer 7: check the application response with `curl -I` and read the status code and headers.
7. Record the layer at which the failure was isolated. This prevents random trial and error.

> [!important]+ Troubleshooting rule
>
> Do not jump to layer 7 fixes when layer 1 is down. The most common network faults are physical or addressing faults.

## 9. Security Considerations

- Each layer has its own attack surface. Layer 2 spoofing and layer 3 route manipulation can redirect traffic before application controls apply.
- Encryption at the presentation layer protects content in transit but does not hide IP addresses or port numbers from a network observer.
- A Web Application Firewall operating at layer 7 cannot compensate for a misconfigured layer 3 network.
- ARP is trust-based on a local link. Use dynamic ARP inspection and port security in a defended network.
- Do not use the model to claim that a control is impossible. Real systems blur layers, and a protocol such as TLS spans session and presentation functions.
- Keep all tests on authorized lab equipment. Changing interface settings with `ethtool -s` or flushing neighbour tables can disrupt a shared network.

## 10. Related Notes

- [[TCP-IP-Cheat-Sheet]] — the protocol suite most often mapped onto this model.
- [[HTTP-HTTPS-Cheat-Sheet]] — application layer detail.
- [[TLS-Cheat-Sheet]] — presentation and session layer detail.
- [[Linux-Networking-Cheat-Sheet]] — practical interface and routing commands.
- [[Wireshark-Filters-Cheat-Sheet]] — filters layered by protocol.

## References

- [ITU-T Recommendation X.200: Information technology — Open Systems Interconnection — Reference Model](https://www.itu.int/rec/T-REC-X.200-199407-I/en) — ITU-T. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791.txt) — Information Sciences Institute, USC, September 1981. Fetched 2026-11-27.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793.txt) — DARPA, September 1981. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [ip(8) manual page](https://man7.org/linux/man-pages/man8/ip.8.html) — Linux man-pages project. Fetched 2026-11-27.
- [PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/scripting/overview) — Microsoft. Fetched 2026-11-27.
