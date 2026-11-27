---
title: IPv4 and IPv6 Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: intermediate
status: UNVERIFIED
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - networking
  - ipv4
  - ipv6
url: https://www.rfc-editor.org/rfc/rfc8200.txt
related_modules:
  - 01-Networking-Fundamentals/
  - 03-Network-Security/
  - 15-References-and-Resources/
---

# IPv4 and IPv6 Cheat Sheet

> [!info]+ Key idea
>
> IPv4 uses 32-bit addresses written in four decimal octets, while IPv6 uses 128-bit addresses written in eight hexadecimal groups. IPv6 was created mainly to solve address exhaustion and to simplify packet processing, not to change the basic idea of routing.

## 1. Topic and Purpose

IPv4 is specified in RFC 791. It provides 32-bit addresses, a 20-byte base header, fragmentation, a Time to Live field, and a header checksum. IPv6 is specified in RFC 8200. It provides 128-bit addresses, a fixed 40-byte base header, no router fragmentation, a Hop Limit field, and no header checksum. The larger address space of IPv6 allows a very large number of devices to have globally unique addresses.

The two protocols are not directly interoperable. An IPv4-only host cannot open a native connection to an IPv6-only host. Transition mechanisms such as dual stack, tunneling, and translation exist to bridge the gap. A security learner must recognize which address family is in use because firewall rules, logging formats, and attack surfaces differ.

This cheat sheet collects the address notation rules, the header differences, the most useful commands, and the common errors seen when moving from IPv4 to IPv6. Deeper theory belongs in `01-Networking-Fundamentals/Addressing-and-Routing/`.

> [!note]+ Address exhaustion
>
> IPv4 address exhaustion is the reason IPv6 exists. Allocation of new IPv4 address blocks to regional registries has effectively ended, so new networks rely on IPv6 or on carrier-grade network address translation.

## 2. Prerequisites

- Binary and hexadecimal notation. Hexadecimal uses digits `0`-`9` and letters `a`-`f`.
- Familiarity with CIDR prefix length, covered in [[Subnetting-Cheat-Sheet]].
- A lab host with `ip`, `ping`, and DNS tools. Most modern systems support both families.
- Willingness to use documentation ranges instead of real addresses.

## 3. Command Summary

| Command | Purpose | Basic syntax |
|---|---|---|
| `ip -4 addr show` | Show IPv4 addresses | `ip -4 -br addr show` |
| `ip -6 addr show` | Show IPv6 addresses | `ip -6 -br addr show` |
| `ip -6 route` | Show the IPv6 routing table | `ip -6 route show` |
| `ping -4` | Force IPv4 in ping | `ping -4 -c 2 labhost.example` |
| `ping -6` | Force IPv6 in ping | `ping -6 -c 2 labhost.example` |
| `dig A` | Query an IPv4 address record | `dig +short A www.example.com` |
| `dig AAAA` | Query an IPv6 address record | `dig +short AAAA www.example.com` |
| `ss -6` | Show IPv6 sockets | `ss -6 -tuln` |
| `curl -6` | Force IPv6 in curl | `curl -6 -I https://www.example.com/` |

## 4. Syntax and Parameters

### IPv4 notation

An IPv4 address has four decimal octets separated by dots, such as `192.168.56.10`. Each octet ranges from 0 to 255. A prefix length is appended with a slash, such as `/24`. Private ranges from RFC 1918 are `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`. Loopback is `127.0.0.0/8`. Link-local addresses use `169.254.0.0/16`. Documentation ranges from RFC 5737 are `192.0.2.0/24`, `198.51.100.0/24`, and `203.0.113.0/24`.

### IPv6 notation

An IPv6 address has eight groups of four hexadecimal digits separated by colons, such as `2001:0db8:0000:0000:0000:0000:0000:0001`. Two rules shorten the text form:

1. Leading zeros in a group may be omitted. The example becomes `2001:db8:0:0:0:0:0:1`.
2. One consecutive run of zero groups may be replaced by a double colon. The example becomes `2001:db8::1`.

The double colon may appear only once, because using it twice would leave the number of omitted groups ambiguous. A lab loopback address is `::1`. An IPv6 link-local address begins with `fe80::` and requires a zone identifier such as `%eth0` on many systems. The documentation prefix is `2001:db8::/32`. Multicast addresses begin with `ff`.

### Header comparison

| Feature | IPv4 | IPv6 |
|---|---|---|
| Address length | 32 bits | 128 bits |
| Base header length | 20 to 60 bytes | Fixed 40 bytes |
| Header checksum | Present | Absent; upper layers check integrity |
| Fragmentation | By routers and hosts | By source hosts only |
| Hop limit field | Time to Live | Hop Limit |
| Extensions | Options in base header | Separate extension headers |
| Broadcast | Present | No broadcast; multicast and anycast |
| Configuration | DHCP or manual | SLAAC, DHCPv6, or manual |

RFC 8200 removes the header checksum because link layers and transport protocols already perform integrity checks. Removing options from the base header speeds up router processing. Extension headers such as Hop-by-Hop, Routing, Fragment, Authentication, and Encapsulating Security Payload can be inserted between the base header and the upper-layer header.

### ICMPv6

Internet Control Message Protocol version 6 supports errors and diagnostics, but it also carries functions that ARP performed in IPv4. Neighbor Discovery uses ICMPv6 messages to resolve a link-layer address. Router Advertisement messages allow a host to configure its own address through Stateless Address Autoconfiguration (SLAAC). This means ICMPv6 is essential to normal operation and should not be blindly blocked on a lab network.

### `ip -6`

The `-6` flag restricts `ip` to the IPv6 family. `-br` prints a brief table. `show` is the default action for `addr` and `route`. `ip -6 neigh show` displays the IPv6 neighbour cache, which is the equivalent of the ARP cache.

```bash
ip -6 -br addr show
ip -6 route show
ip -6 neigh show
```

### `ping -6` and `ping -4`

`-6` and `-4` force the address family. `-c` sets the count on Linux; Windows uses `-n`. Forcing the family removes ambiguity when a hostname has both A and AAAA records.

```bash
ping -6 -c 3 ::1
```

Pinging `::1` validates the local IPv6 stack without any external dependency.

### `dig AAAA`

`dig` is a DNS lookup tool. `+short` prints a compact answer. The record type follows the domain name. `AAAA` maps a name to an IPv6 address; `A` maps a name to an IPv4 address. See [[DNS-Cheat-Sheet]] for more detail.

```bash
dig +short AAAA www.example.com
```

The answer is illustrative only. No query is sent in this environment.

## 5. Practical Examples

### Example 1 — Inventory both address families on the lab host

```bash
ip -4 -br addr show
ip -6 -br addr show
```

The IPv4 output shows a private address such as `192.168.56.10/24`. The IPv6 output usually shows a link-local `fe80::...` address and, depending on the network, a global address beginning with `2` or `3`.

### Example 2 — Verify the IPv6 stack locally

```bash
ping -6 -c 3 ::1
```

Three replies confirm that the kernel IPv6 stack works. This test does not need a router.

### Example 3 — Force one family for a web request

```bash
curl -6 -I https://www.example.com/
```

If DNS has an AAAA record but the network has no IPv6 route, curl reports a network unreachable error. Repeating with `-4` isolates the problem to the IPv6 path.

### Example 4 — Show IPv6 listeners

```bash
ss -6 -tuln
```

A line such as `tcp LISTEN 0 128 :::22 :::*` means the SSH service listens on all IPv6 addresses. The triple colon is the wildcard address `::` followed by the port separator.

### Example 5 — Translate addresses with Python

```python
import ipaddress
v4 = ipaddress.ip_address("192.168.56.10")
v6 = ipaddress.ip_address("2001:db8::1")
print(v4.version, v6.version)
print(v6.compressed)
print(int(v6))
```

Purpose: demonstrate address objects and canonical text. Prerequisites: Python 3. Dependencies: none. Output: version numbers, compressed IPv6 text, and the integer value. Error handling: invalid strings raise `ValueError`. Security: synthetic documentation addresses only. Code validation: `NOT_TESTED` in this environment.

## 6. Output Format

Illustrative IPv6 brief address output:

```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0             UP             192.168.56.10/24 fe80::a00:27ff:fe4e:1/64
```

Illustrative IPv6 route output:

```text
::1 dev lo proto kernel metric 256 pref medium
fe80::/64 dev eth0 proto kernel metric 256 pref medium
```

The word `dev` names the interface, `proto kernel` indicates a kernel-installed route, `metric` is the route preference value, and `pref medium` is the preference level. All addresses are synthetic.

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| `connect: Network is unreachable` with IPv6 | No IPv6 route or no global address | Check `ip -6 route show` and the router advertisement setting |
| `ping: unknown host` | DNS has no AAAA record or name is wrong | Query with `dig AAAA` and check spelling |
| `invalid address` when typing IPv6 | More than one double colon, or missing brackets with a port | Use one `::` and enclose IPv6 literals in square brackets in URLs |
| `ss -6` shows no listeners | Service bound only to IPv4 | Check the service configuration and bind to `::` in the lab |
| Neighbour entry stays `INCOMPLETE` | ICMPv6 Neighbor Discovery blocked | Check firewall rules for ICMPv6 in the lab |
| Unexpected global address | SLAAC from a lab router | Record the address; do not assume it is stable |

## 8. Troubleshooting

1. Confirm the family with `ip -4 -br addr show` and `ip -6 -br addr show`.
2. Ping the loopback address for the family: `127.0.0.1` or `::1`. A failure here means the stack is broken.
3. Ping the link-local gateway with a zone identifier, for example `ping -6 fe80::1%eth0`.
4. Check the route table with `ip -6 route show`. Without a default route, remote packets cannot leave the host.
5. Check DNS with `dig AAAA`. A missing record is a DNS issue, not an IPv6 stack issue.
6. Use `curl -4` and `curl -6` to compare paths.
7. Capture with tcpdump using `ip6` to see IPv6 packets specifically.
8. Record the address family in every lab note. Mixing families in notes causes confusion.

## 9. Security Considerations

- IPv6 gives devices global addresses, so an exposed host can be reachable without NAT. Lab firewalls must be configured for both families.
- Do not block all ICMPv6. Neighbor Discovery and Path MTU Discovery depend on it. Filter specific types in a lab policy.
- Extension headers can be used to obscure upper-layer protocol information. Analysis tools must be configured to display them.
- A dual-stack host has two attack surfaces. Both families need patching, logging, and access control.
- Use `2001:db8::/32` for documentation examples. Do not paste real global addresses into notes.
- Tunnel interfaces can bypass a firewall that only inspects native traffic. Include tunnel rules in the lab design.
- Address privacy extensions change interface identifiers over time. Do not treat an IPv6 address as a stable device identity.

## 10. Related Notes

- [[TCP-IP-Cheat-Sheet]] — IPv4 header fields and TCP behaviour.
- [[Subnetting-Cheat-Sheet]] — prefix length and mask calculations.
- [[DNS-Cheat-Sheet]] — A and AAAA records.
- [[Routing-Cheat-Sheet]] — next hops and default routes.
- [[Linux-Networking-Cheat-Sheet]] — interface configuration commands.

## 11. Transition Mechanisms

Because IPv4 and IPv6 are not directly interoperable, networks use transition mechanisms during the long migration. Dual stack is the simplest: a host runs both protocol stacks and chooses the family based on the destination and DNS records. Most modern operating systems are dual stack by default. The learner should verify both families on a lab host rather than assuming that IPv4 connectivity implies IPv6 connectivity.

Tunnelling carries IPv6 packets inside IPv4 packets, or the reverse. A configured tunnel encapsulates packets between two endpoints; a 6in4 tunnel uses IP protocol 41. Teredo and similar mechanisms encapsulate IPv6 in UDP to traverse network address translation, but they are historical and often disabled. A tunnel interface appears in `ip -6 addr show` and has its own routes. Tunnel endpoints must be trusted because traffic is decapsulated at the far end.

Translation mechanisms such as NAT64 with DNS64 allow IPv6-only hosts to reach IPv4-only services. A NAT64 gateway maps IPv6 prefixes to IPv4 addresses, and DNS64 synthesises AAAA records from A records. This breaks protocols that embed addresses in payloads, so application behaviour must be tested in the lab.

Extension headers deserve special attention in analysis. RFC 8200 places options after the base header. A packet can carry Hop-by-Hop, Routing, Fragment, Destination Options, Authentication, and Encapsulating Security Payload headers. Wireshark displays them in the packet details pane. A filter on `ipv6.nxt` or the specific extension header field can find them. Security appliances differ in how deeply they inspect extension headers, so a lab should test the actual device.

For documentation, record the address family used for each test, the tunnel interface if any, and the DNS records involved. Mixing families in a single sentence often causes confusion during review.

## References

- [RFC 8200: Internet Protocol, Version 6 (IPv6) Specification](https://www.rfc-editor.org/rfc/rfc8200.txt) — IETF, July 2017. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791.txt) — Information Sciences Institute, USC, September 1981. Fetched 2026-11-27.
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918.txt) — IETF, February 1996. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [RFC 5737: IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737.txt) — IETF, January 2010. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [ip(8) manual page](https://man7.org/linux/man-pages/man8/ip.8.html) — Linux man-pages project. Fetched 2026-11-27.
