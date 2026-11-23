---
title: Dynamic Host Configuration Protocol
aliases:
  - DHCP
  - DHCP Protocol
tags:
  - networking
  - application-layer
  - ip-configuration
  - protocol
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Dynamic Host Configuration Protocol

> [!info]+ Key idea
>
> DHCP automatically gives a device its IP address, subnet mask, default gateway, DNS servers, and other settings when it joins a network. It runs at Layer 7 over UDP ports 67 (server) and 68 (client) and uses a four-step exchange called DORA: Discover, Offer, Request, Acknowledge.

## Introduction and purpose

Every device on an IP network needs an IP address, a subnet mask, a default gateway, and usually DNS server addresses. Configuring these by hand on every laptop, phone, and printer would be slow and error-prone, especially as devices move between networks. The Dynamic Host Configuration Protocol (DHCP) automates this.

A DHCP server maintains a pool of addresses (a scope) and leases them to clients for a limited time. A lease is a temporary permission to use an address. When the lease expires, the client must renew it or stop using the address, which lets the server reclaim addresses for other devices.

DHCP for IPv4 is defined in RFC 2131 (with option details in RFC 2132) and evolved from an older protocol called BOOTP. DHCPv6 for IPv6 is defined in RFC 8415 and works differently (using different message names and multicast addresses), but the idea is the same. This note focuses on DHCPv4, the common case.

DHCP operates at the application layer (Layer 7) and uses [[UDP]] because the client often has no IP address yet and must broadcast. The server listens on port 67; the client uses port 68.

> [!note]+ Why broadcast matters
>
> A device that just joined a network does not know the DHCP server's address. It sends a broadcast (a message to everyone on the local network) to discover the server. [[UDP]] supports broadcast; [[TCP]] does not. This is one of the clearest examples of choosing UDP over TCP (see [[TCP-vs-UDP]]).

## The DORA process

A client obtains configuration in four steps, remembered by the acronym DORA:

1. Discover: The client broadcasts a DHCPDISCOVER message from source port 68 to destination port 67 (broadcast address 255.255.255.255). It includes its MAC address (hardware address) so servers can identify it.
2. Offer: Each DHCP server that receives theDiscover can offer an address. It sends a DHCPOFFER, containing a proposed IP address, subnet mask, lease time, and other options, typically broadcast or sent to the client's hardware address.
3. Request: The client picks one offer (usually the first) and broadcasts a DHCPREQUEST naming the chosen server. Broadcasting lets the other servers know their offers were declined, so they can return those addresses to their pools.
4. Acknowledge: The chosen server sends a DHCPACK, confirming the lease and delivering the final configuration. The client then configures its network interface and can communicate.

```mermaid
sequenceDiagram
    participant C as Client (port 68)
    participant S1 as DHCP server 1 (port 67)
    participant S2 as DHCP server 2 (port 67)
    C->>S1: 1. DHCPDISCOVER (broadcast)
    C->>S2: 1. DHCPDISCOVER (broadcast)
    S1->>C: 2. DHCPOFFER (IP + options)
    S2->>C: 2. DHCPOFFER (IP + options)
    C->>S1: 3. DHCPREQUEST (broadcast, chooses server 1)
    C->>S2: 3. DHCPREQUEST (server 2 sees it lost)
    S1->>C: 4. DHCPACK (lease confirmed)
    Note over C: Client configures IP, mask, gateway, DNS
```

The diagram shows why broadcasting is used and how multiple servers compete. Only after the ACK does the client use the address.

## DHCP message format

DHCP messages are carried in UDP datagrams, and their structure is inherited from BOOTP. The main fields are:

| Field | Size | Purpose |
|---|---|---|
| OP | 1 byte | Message type: 1 = request (client to server), 2 = reply (server to client) |
| HTYPE / HLEN | 1 byte each | Hardware address type and length (for Ethernet: 1 and 6) |
| HOPS | 1 byte | Number of relay agents the message has passed through |
| XID | 4 bytes | Transaction ID that matches requests to replies |
| SECS | 2 bytes | Seconds since the client began the process |
| FLAGS | 2 bytes | Includes the broadcast flag |
| CIADDR | 4 bytes | Client IP address, if already known |
| YIADDR | 4 bytes | "Your" IP address: the address the server offers or assigns |
| SIADDR | 4 bytes | Address of the next server for bootstrapping (often the server) |
| GIADDR | 4 bytes | Relay agent IP address, used when the server is on another network |
| CHADDR | 16 bytes | Client hardware (MAC) address |
| SNAME / FILE | 64 / 128 bytes | Optional server name and boot file name (legacy BOOTP fields) |
| OPTIONS | Variable | Magic cookie `0x63825363` followed by option fields, including the message type and configuration parameters |

The Options field is where modern DHCP carries its flexibility. The message type is option 53 (1 = Discover, 2 = Offer, 3 = Request, 4 = Decline, 5 = ACK, 6 = NAK, 7 = Release, 8 = Inform). A client can also request a specific set of options with option 55 (Parameter Request List).

## Key DHCP options

| Option | Number | Purpose |
|---|---|---|
| Subnet Mask | 1 | Defines the network portion of the address (see [[Subnet-Masks]]) |
| Router (default gateway) | 3 | The device that forwards traffic off the local network ([[Default-Gateway]]) |
| Domain Name Server | 6 | DNS server addresses ([[DNS]]) |
| Domain Name | 15 | The local DNS domain |
| Lease Time | 51 | How long the address is valid, in seconds |
| DHCP Message Type | 53 | Discover, Offer, Request, ACK, and so on |
| Server Identifier | 54 | The DHCP server's IP address, used to select and identify the server |
| Renewal (T1) Time | 58 | When the client should renew |
| Rebinding (T2) Time | 59 | When the client should try any server |
| Broadcast Address | 28 | The broadcast address for the subnet |

## Relay agents

Broadcasts do not cross routers. If the DHCP server is on a different network from the client, a DHCP relay agent (usually the router or a helper service) listens for the client's broadcast and forwards the message as a unicast to the DHCP server, filling in the GIADDR field so the server knows which subnet the client is on. The server uses that subnet to choose an appropriate address.

This is why large organizations can run one or two central DHCP servers for many VLANs, with the router or a helper address relaying requests. The relay agent's operation is transparent to the client.

## Lease renewal: T1 and T2

A lease is not permanent. Two timers control renewal:

- T1 (renewal time), typically 50% of the lease time: the client sends a DHCPREQUEST directly (unicast) to the server that granted the lease, asking to extend it. The server replies with a DHCPACK containing new timers.
- T2 (rebinding time), typically 87.5% of the lease time: if the client could not reach the original server, it broadcasts a DHCPREQUEST to try any server that can renew the lease.

If the lease expires without renewal, the client must stop using the address and restart the DORA process. A related message, DHCPNAK, tells a client that its requested or held address is no longer valid, forcing it to restart. DHCPRELEASE lets a client voluntarily give up an address (for example, when it shuts down cleanly).

```mermaid
flowchart LR
    A["Lease acquired"] --> B{"T1 reached (50%)?"}
    B -- Yes --> C["Unicast DHCPREQUEST to original server"]
    C --> D{"DHCPACK received?"}
    D -- Yes --> A
    D -- No --> E{"T2 reached (87.5%)?"}
    E -- Yes --> F["Broadcast DHCPREQUEST to any server"]
    F --> D
    E -- "Lease expires" --> G["Stop using address; restart DORA"]
```

## Real-world use cases

- Home routers act as DHCP servers for Wi-Fi clients.
- Enterprise networks use central DHCP servers with relay agents across VLANs.
- Public Wi-Fi and hotspots use short leases to handle many transient clients.
- PXE network booting uses DHCP options to tell a client which boot file to fetch (the SNAME/FILE fields and options 66/67).
- IP address management (IPAM) systems track leases and integrate with DNS.

## Security implications

### Rogue DHCP server

An attacker who can run a DHCP server on the local network can answer Discover messages faster than the legitimate server. By issuing a malicious default gateway or DNS server, the attacker can redirect all of a victim's traffic through their machine (a man-in-the-middle attack) and steal credentials or inject content. Defenses include DHCP snooping on switches (only trusted ports may send DHCP server messages), Dynamic ARP Inspection, and 802.1X network access control.

### DHCP starvation

An attacker floods the server with Discover messages using many forged MAC addresses, exhausting the address pool. Legitimate users then cannot get an address (denial of service). Defenses include DHCP snooping with MAC address verification, port security limiting the number of MAC addresses per switch port, and rate limiting.

### Information leakage and other risks

DHCP messages reveal host information (MAC addresses, hostnames in option 12) to anyone on the local network. DHCP itself has no authentication in its basic form (RFC 3118 defines an authentication option, but it is rarely used). Because the client accepts configuration from any server, the trust model is weak at the link layer.

> [!warning]+ Lab boundary
>
> Rogue DHCP and starvation attacks disrupt real networks. Practice only in an isolated lab with your own virtual machines and a switch that supports DHCP snooping, and never on a shared or production network.

## Inspecting DHCP in Wireshark

```text
dhcp
bootp
dhcp.option.dhcp == 1
dhcp.option.dhcp == 3
dhcp.ip.your
udp.port == 67 || udp.port == 68
```

The `dhcp` filter shows the DORA exchange. The Info column identifies the message type (Discover, Offer, Request, ACK). Expand the Dynamic Host Configuration Protocol section to see the transaction ID (matching requests to replies), your IP address (YIADDR), and the options such as subnet mask, router, and DNS server. Filtering by `dhcp.option.dhcp` lets you isolate message types. See [[Analyzing-DHCP]] for a guided lab.

## Advantages and limitations

DHCP removes manual configuration errors, scales to large and mobile populations, and centralizes address management through leases and options. Its limitations are the weak trust model (any server on the link can answer), dependence on broadcast and relay agents, and the fact that devices without an address must rely on this fundamentally unauthenticated process.

## References

- [RFC 2131: Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131)
- [RFC 2132: DHCP Options and BOOTP Vendor Extensions](https://www.rfc-editor.org/rfc/rfc2132)
- [RFC 8415: Dynamic Host Configuration Protocol for IPv6 (DHCPv6)](https://www.rfc-editor.org/rfc/rfc8415)
- [RFC 3118: Authentication for DHCP Messages](https://www.rfc-editor.org/rfc/rfc3118)
- [Wireshark: DHCP display filters](https://www.wireshark.org/docs/dfref/d/dhcp.html)
- [IANA: Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
