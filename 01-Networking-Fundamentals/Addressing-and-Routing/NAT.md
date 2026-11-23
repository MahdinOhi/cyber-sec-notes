---
title: NAT
aliases:
  - Network Address Translation
  - Basic NAT
tags:
  - networking
  - nat
  - ipv4
  - security
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# NAT

> [!info]+ Key idea
>
> NAT rewrites IP addresses in packet headers as packets pass through a router, letting devices with private addresses communicate with the internet using public addresses. It was created to slow IPv4 exhaustion and to hide internal addressing, but it breaks the original end-to-end model of IP.

## What NAT is and why it exists

Network Address Translation (NAT) is a function, usually performed by a router or firewall, that modifies the source or destination IP address in a packet as it passes through. The device keeps a translation table so it can reverse the change for returning traffic.

NAT was standardized in RFC 3022, with terminology clarified in RFC 2663. It became widespread for two reasons.

- IPv4 address conservation. The private address ranges defined in RFC 1918, described in [[Public-and-Private-IP-Addresses]], can be reused in every organization. NAT lets thousands of internal hosts share a small number of public addresses instead of requiring a unique public address each.
- Hiding internal addressing. A network can change its internal addressing plan without renumbering anything visible on the internet, and outside observers cannot directly infer the internal layout.

NAT is a Layer 3 function, but it often inspects Layer 4 information too, because port numbers are needed to distinguish multiple conversations.

## Address terminology

RFC 2663 defines four terms that are easy to mix up. "Inside" and "outside" describe which side of the NAT device a network is on. "Local" and "global" describe whether the address is seen before or after translation.

| Term | Meaning | Example |
|---|---|---|
| Inside local | The address of an internal host as seen on the inside network | `192.168.1.10` |
| Inside global | The public address that represents the internal host on the outside | `203.0.113.5` |
| Outside local | The address of an external host as seen from the inside | Often the same as outside global |
| Outside global | The real address of an external host | `8.8.8.8` |

For the common case of an internal client visiting an external server, NAT translates the inside local address to the inside global address on the way out, and translates the destination back from inside global to inside local on the way in.

The documentation addresses `192.0.2.0/24`, `198.51.100.0/24`, and `203.0.113.0/24` are reserved for examples. They are used here so the lab configurations cannot accidentally refer to real hosts.

## Types of NAT

- Static NAT. A fixed one-to-one mapping between an inside local address and an inside global address. The mapping never changes, so external hosts can initiate connections to the global address and reach the internal server. Useful for a web server in a DMZ.
- Dynamic NAT. A pool of public addresses is defined, and internal hosts are assigned one from the pool when they need outbound communication. The mapping is one-to-one while active but the specific address can differ between sessions. If the pool is exhausted, new connections fail.
- Overloading NAT, better known as PAT (Port Address Translation), maps many internal addresses to one public address by also translating source ports. This is the form used in almost every home router and is covered in [[PAT]].

```mermaid
flowchart LR
    HOST["Inside host<br/>inside local 192.168.1.10"]
    NAT["NAT router<br/>inside global 203.0.113.5"]
    SERVER["Internet server<br/>outside global 8.8.8.8"]
    HOST -->|"src 192.168.1.10 — before translation"| NAT
    NAT -->|"src 203.0.113.5 — after translation"| SERVER
    SERVER -->|"dst 203.0.113.5 — return packet"| NAT
    NAT -->|"dst 192.168.1.10 — reversed translation"| HOST
```

## The translation table

NAT maintains a table of active mappings. For static NAT the entry is permanent; for dynamic NAT and PAT it is created when traffic starts and removed after a timeout. A simplified static entry looks like this:

| Inside local | Inside global | Direction | Timer |
|---|---|---|---|
| `192.168.1.10` | `203.0.113.5` | static | permanent |

PAT extends the table with port numbers so several hosts can share one address; see [[PAT]] for that version. The table is the state that makes return traffic possible. If it is lost, for example after a router reload with only dynamic entries, active connections stop working even though new ones can start.

## Packet rewrite: a worked example

An internal host `192.168.1.10` sends a packet to a server at `8.8.8.8`. The NAT router has a static mapping from `192.168.1.10` to `203.0.113.5`.

1. The host builds an IP packet with source `192.168.1.10` and destination `8.8.8.8`, inside an Ethernet frame addressed to the host's default gateway.
2. The router receives the frame on its inside interface, removes the Layer 2 header, and decrements the TTL as any router would.
3. It consults its NAT rules and finds the mapping for `192.168.1.10`.
4. It rewrites the source IP address in the IP header to `203.0.113.5`. The destination is unchanged.
5. It recomputes the IP header checksum, because the header changed. It also recomputes the TCP or UDP checksum, because the pseudo-header used by that checksum contains the source and destination IP addresses.
6. It looks up the route to `8.8.8.8`, builds a new Layer 2 frame for the outgoing interface, and transmits it.
7. The server replies to `203.0.113.5`. When the reply reaches the NAT router, the router looks in its translation table, finds that `203.0.113.5` corresponds to `192.168.1.10`, and rewrites the destination address back.
8. The router recomputes checksums again and forwards the packet onto the inside network. The original host sees a normal reply and is unaware that translation occurred.

Only the addresses (and possibly ports) change. The payload is untouched, and NAT does not encrypt anything.

## Configuration in a lab

These commands are for an isolated Cisco IOS lab. Replace the addresses with those used in your own topology, and never apply them on a production device without authorization.

Static NAT:

```text
R1(config)# ip nat inside source static 192.168.1.10 203.0.113.5
R1(config)# interface GigabitEthernet0/0
R1(config-if)# ip nat inside
R1(config-if)# exit
R1(config)# interface GigabitEthernet0/1
R1(config-if)# ip nat outside
R1(config-if)# end
```

- `ip nat inside source static <inside-local> <inside-global>` creates the permanent one-to-one mapping.
- `ip nat inside` marks the interface connected to the internal network.
- `ip nat outside` marks the interface connected to the external network. The router only translates packets crossing between inside and outside interfaces.

Dynamic NAT from a pool:

```text
R1(config)# ip nat pool LAB-POOL 203.0.113.10 203.0.113.20 netmask 255.255.255.0
R1(config)# access-list 1 permit 192.168.1.0 0.0.0.255
R1(config)# ip nat inside source list 1 pool LAB-POOL
```

- `ip nat pool <name> <start> <end> netmask <mask>` defines the range of public addresses available.
- `access-list 1 permit ...` selects which inside addresses are eligible. The wildcard mask `0.0.0.255` matches the `/24` network.
- `ip nat inside source list 1 pool LAB-POOL` links the allowed list to the pool.

Verification:

```text
R1# show ip nat translations
R1# show ip nat statistics
R1# clear ip nat translation *
```

- `show ip nat translations` lists current mappings, including protocol, inside local, inside global, outside local, and outside global values.
- `show ip nat statistics` shows counters, pool usage, and the number of active translations.
- `clear ip nat translation *` removes dynamic entries; it is a lab-only troubleshooting command that will disrupt active sessions.

## Advantages and limitations

Advantages:

- Conserves public IPv4 addresses, especially with PAT.
- Allows private address reuse across many organizations.
- Hides internal addressing from outside observers.
- Simplifies internal renumbering and network moves.
- Can be combined with firewall rules, since all traffic crosses a central device.

Limitations:

- Breaks end-to-end connectivity. IP was designed so every host has a unique address and can be reached directly. NAT introduces state and makes unsolicited inbound connections impossible without explicit mappings.
- Protocols that embed IP addresses in their payload can fail. FTP active mode, SIP, H.323, and some online games carry address information inside the application data, which a NAT device cannot fix by rewriting only the header. Application Layer Gateways (ALGs) attempt to handle this, but they add complexity and their own bugs.
- Adds state and CPU cost. Every packet must be examined and headers rewritten, and translation tables consume memory.
- Complicates logging and attribution. Many internal hosts share one public address, so external logs cannot identify the original host without NAT logs correlated by timestamp and port.
- Interacts poorly with some security protocols. IPsec AH authenticates the IP header and fails when NAT changes it; IPsec ESP needs NAT traversal encapsulation. Some peer-to-peer applications need STUN, TURN, or relay servers.
- Can create a single point of failure and a bottleneck at the NAT device.

## Security implications

NAT is often mistaken for a security control. It does provide one useful side effect: a host on the inside cannot be reached from outside unless a mapping or port forwarding rule exists, and dynamic translation entries only accept replies to traffic that originated inside. But NAT is not a firewall. It does not inspect application content, it does not stop malware, and a misconfigured static mapping can expose an internal server directly.

Real defenses still require firewall rules, segmentation, and monitoring on both sides of the NAT device. Because NAT obscures internal addresses, defenders must keep accurate NAT logs to investigate incidents. On the internet, large-scale NAT (Carrier Grade NAT) means that a single public IP may serve thousands of subscribers, which further complicates attribution and abuse handling.

## Related notes

- [[PAT]] — overloading NAT with port multiplexing.
- [[Public-and-Private-IP-Addresses]] — why private ranges need translation.
- [[IPv4-Addressing]] — the address exhaustion problem behind NAT.
- [[Ports-and-Port-Numbers]] — the port field that PAT relies on.
- [[Routing-Tables]] — the route lookup that happens after translation.

## References

- [RFC 3022: Traditional IP Network Address Translator (Traditional NAT)](https://www.rfc-editor.org/rfc/rfc3022)
- [RFC 2663: IP Network Address Translator (NAT) Terminology and Considerations](https://www.rfc-editor.org/rfc/rfc2663)
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
