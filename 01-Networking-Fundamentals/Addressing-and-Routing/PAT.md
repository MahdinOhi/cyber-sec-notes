---
title: PAT
aliases:
  - Port Address Translation
  - NAT Overload
  - NAPT
tags:
  - networking
  - nat
  - ports
  - ipv4
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# PAT

> [!info]+ Key idea
>
> PAT lets many internal hosts share one public IP address by translating both the source address and the source port. The port number acts as a label that tells the router which internal host and connection each returning packet belongs to.

## What PAT is

Port Address Translation (PAT), also called NAT overload or Network Address and Port Translation (NAPT), is a form of [[NAT]] in which a single public IP address is shared by many internal devices. It is defined as part of RFC 3022.

Plain static or dynamic NAT creates a one-to-one mapping: one inside local address becomes one inside global address. That does not scale when hundreds of hosts need internet access but only a handful of public addresses are available. PAT solves this by adding the transport-layer port number to the translation key, as described in [[Ports-and-Port-Numbers]].

Because TCP and UDP each have a 16-bit port field, thousands of simultaneous connections can be distinguished even when they all use the same public IP address.

## How port multiplexing works

For each outbound connection, the NAT device records the original source address and source port. It then rewrites the source IP to the public address and, when necessary, chooses a unique source port for the translated flow. The combination of public IP and translated port uniquely identifies the session.

When a reply arrives, the device looks at the destination IP and destination port of the packet, finds the matching entry in its translation table, and reverses both values before forwarding the packet inside.

A simplified translation table looks like this:

| Protocol | Inside local | Inside global | Outside global | Timer |
|---|---|---|---|---|
| TCP | `192.168.1.10:49152` | `203.0.113.5:10001` | `8.8.8.8:443` | 00:04:12 |
| TCP | `192.168.1.11:49152` | `203.0.113.5:10002` | `8.8.8.8:443` | 00:03:58 |
| UDP | `192.168.1.10:5353` | `203.0.113.5:10003` | `8.8.8.8:53` | 00:00:41 |

Notice that both internal hosts used source port 49152. There is no conflict because the translated ports are different. The port is what makes sharing possible.

```mermaid
flowchart LR
    H1["PC-A<br/>192.168.1.10:49152"]
    H2["PC-B<br/>192.168.1.11:49152"]
    NAT["PAT router<br/>203.0.113.5"]
    SVC["Internet server<br/>8.8.8.8:443"]
    H1 -->|"map to 203.0.113.5:10001"| NAT
    H2 -->|"map to 203.0.113.5:10002"| NAT
    NAT -->|"two distinct sessions"| SVC
    SVC -->|"reply to port 10001"| NAT
    NAT -->|"forward to 192.168.1.10:49152"| H1
```

## Worked example

Two hosts on `192.168.1.0/24` connect to a web server at `8.8.8.8` on TCP port 443. The router's outside interface has public address `203.0.113.5`.

1. PC-A sends a SYN from `192.168.1.10:49152` to `8.8.8.8:443`.
2. The router receives it on the inside interface, sees that no translation exists, and creates an entry mapping `192.168.1.10:49152` to `203.0.113.5:10001`.
3. It rewrites the source to `203.0.113.5:10001`, recomputes checksums, and forwards the packet.
4. PC-B sends a SYN from `192.168.1.11:49152` to the same server. Because the source IP differs, this is a different flow. The router maps it to `203.0.113.5:10002` and records a second entry.
5. The server sends replies to `203.0.113.5:10001` and `203.0.113.5:10002`. The router looks up each destination port, restores the matching inside local address and port, and forwards each reply to the correct host.
6. After the TCP sessions close, or after an inactivity timeout, the entries are removed and the ports become available for reuse.

The table can also preserve the original port when it is free, a behavior sometimes called port preservation. When two hosts choose the same source port, the router must change at least one of them.

## Capacity and port exhaustion

A port number is 16 bits, so there are 65536 possible values per protocol per public IP address. Some are reserved or in use, and operating systems normally choose ephemeral source ports from a range such as 49152 to 65535, so the practical number of concurrent connections per public address is tens of thousands, not the full theoretical maximum. Using a pool of several public addresses multiplies that capacity.

Port exhaustion happens when all available ports for a public address are in use. New connections then fail or time out even though bandwidth is available. Common causes include:

- Many hosts behind one address, each opening multiple connections.
- Applications that hold many connections open, such as peer-to-peer software, messaging apps, or database clients.
- Long translation timeouts that keep entries alive after traffic has stopped.
- Scanning activity or malware generating large numbers of short-lived connections.

Mitigations include adding more public addresses to the NAT pool, reducing TCP and UDP translation timeouts where safe, limiting the number of connections per host, and investigating abnormal traffic. Monitoring `show ip nat translations` counts and `show ip nat statistics` helps catch the problem before users notice.

> [!warning]+ APIPA is a different problem
>
> Windows uses Automatic Private IP Addressing (APIPA) when DHCP fails, assigning an address from `169.254.0.0/16` (IPv4 link-local, RFC 3927). Such a host has no usable default gateway, so it cannot reach the internet at all. This is often mistaken for a PAT or NAT failure. Check `ipconfig` first: if the address starts with `169.254`, fix DHCP before investigating translation. Linux and macOS have similar link-local fallbacks through zeroconf.

## Configuration in a lab

The following is an isolated Cisco IOS lab example; interfaces and IP addresses must already be configured. The key difference from dynamic NAT in [[NAT]] is the `overload` keyword.

```text
R1(config)# access-list 1 permit 192.168.1.0 0.0.0.255
R1(config)# ip nat inside source list 1 interface GigabitEthernet0/1 overload
R1(config)# interface GigabitEthernet0/0
R1(config-if)# ip nat inside
R1(config-if)# exit
R1(config)# interface GigabitEthernet0/1
R1(config-if)# ip nat outside
R1(config-if)# end
```

- `access-list 1 permit 192.168.1.0 0.0.0.255` selects the internal network eligible for translation; the wildcard mask matches the whole `/24`.
- `ip nat inside source list 1 interface GigabitEthernet0/1 overload` translates matching sources to the address of the outside interface and multiplexes them using ports. Without `overload`, this would be one-to-one dynamic NAT and would run out of addresses quickly.
- `ip nat inside` and `ip nat outside` mark the inside and outside interfaces, as in [[NAT]].

Verification:

```text
R1# show ip nat translations
R1# show ip nat statistics
R1# clear ip nat translation *
```

Expect translation entries to show both an IP address and a port for the inside local and inside global values, for example `192.168.1.10:49152` mapped to `203.0.113.5:10001`. Entries for TCP and UDP appear separately because port numbers are independent per protocol. The `clear` command is lab-only and disrupts active connections.

## Relationship to NAT

PAT is not a separate technology from NAT; it is a mode of NAT.

- Static NAT maps one inside address to one fixed public address, and inbound connections to that address reach the mapped host.
- Dynamic NAT maps one inside address to one address borrowed from a pool, with no port translation.
- PAT maps many inside address-and-port pairs to one (or a few) public addresses, using ports to distinguish them.

[[NAT]] explains the address terminology, the rewrite process, and the general limitations. PAT inherits all of them and adds port exhaustion and the need for port-aware application handling.

## Advantages and limitations

Advantages:

- Maximizes the useful life of scarce IPv4 addresses; this is the form used by home routers and most small offices.
- Hides internal addressing and adds a natural stateful behavior: unsolicited inbound packets do not match a translation entry and are dropped.
- Requires only one public address for an entire network.

Limitations:

- Unsolicited inbound connections are impossible without static port forwarding, which maps a public port to a specific inside host and port.
- Applications that embed IP addresses or negotiate additional connections can break without an Application Layer Gateway. FTP active mode and some conferencing protocols are classic examples.
- Port exhaustion under heavy or malicious connection loads.
- Attribution depends on detailed translation logs with precise timestamps.
- Some protocols need special traversal techniques, such as STUN or TURN for real-time communication and NAT-T for IPsec.

## Security considerations

PAT hides internal hosts and blocks unsolicited inbound traffic by default, which is useful but not a substitute for a firewall. A port forwarding rule can expose an internal service directly, so it should be paired with restrictive source address rules and monitoring. Attackers can sometimes guess or probe translated ports, and malware behind PAT makes all hosts appear to share one external identity, so internal logging matters. Keep NAT logs, correlate them with DHCP records, and apply egress filtering so compromised hosts cannot use the shared address for abuse.

## Related notes

- [[NAT]] — address terminology, static and dynamic translation, and the packet rewrite process.
- [[Ports-and-Port-Numbers]] — the port field and port ranges used for multiplexing.
- [[Public-and-Private-IP-Addresses]] — why private hosts need translation.
- [[Default-Routes]] — how internal hosts reach the NAT router.
- [[Traceroute-and-Packet-Forwarding]] — how translated packets traverse multiple routers.

## References

- [RFC 3022: Traditional IP Network Address Translator (Traditional NAT)](https://www.rfc-editor.org/rfc/rfc3022)
- [RFC 2663: IP Network Address Translator (NAT) Terminology and Considerations](https://www.rfc-editor.org/rfc/rfc2663)
- [RFC 3927: Dynamic Configuration of IPv4 Link-Local Addresses](https://www.rfc-editor.org/rfc/rfc3927)
- [IANA: Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
