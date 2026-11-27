---
title: Subnetting Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: intermediate
status: UNVERIFIED
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - networking
  - subnetting
  - cidr
url: https://www.rfc-editor.org/rfc/rfc4632.txt
related_modules:
  - 01-Networking-Fundamentals/
  - 03-Network-Security/
  - 05-Linux-and-Ethical-Hacking-Tools/
  - 15-References-and-Resources/
---

# Subnetting Cheat Sheet

> [!info]+ Key idea
>
> Subnetting divides an IP network into smaller logical blocks by borrowing host bits for the network prefix. Classless Inter-Domain Routing (CIDR) writes the prefix length as a slash followed by a number, such as `192.168.56.0/24`.

## 1. Topic and Purpose

An IPv4 address is 32 bits. A subnet mask tells a host which part of that address identifies the network and which part identifies the host. In the older classful system, the first bits of the address determined a fixed mask: class A used `/8`, class B used `/16`, and class C used `/24`. RFC 4632 defines Classless Inter-Domain Routing, which removes that restriction and allows any prefix length from `/0` to `/32`.

Subnetting matters because it controls broadcast domains, routing table size, and address allocation. A `/24` network holds 256 addresses, of which 254 are normally usable for hosts. A `/30` holds four addresses, of which two are usable, and is common on point-to-point links. A `/32` is a single host, often used in loopback interfaces and host routes.

This cheat sheet gives the learner a repeatable method for answering three questions: how many addresses are in a block, what the network and broadcast addresses are, and which block contains a given address. It also gives commands that calculate and verify these values in a lab. The full reasoning and history belong in `01-Networking-Fundamentals/Addressing-and-Routing/`.

> [!note]+ Classful addressing is historical
>
> Modern networks use CIDR and variable-length subnet masks. Mention class A, B, and C only as historical background, never as the current allocation rule.

## 2. Prerequisites

- Comfort with binary numbers and powers of two.
- Understanding that an IPv4 address has four octets of eight bits each.
- A lab shell with Python 3 available for the `ipaddress` examples, or `ipcalc` installed.
- Knowledge of the private ranges in RFC 1918: `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`.

## 3. Command Summary

| Command | Purpose | Basic syntax |
|---|---|---|
| `ipcalc` | Calculate subnet information | `ipcalc 192.168.56.10/24` |
| `sipcalc` | Alternative subnet calculator | `sipcalc 192.168.56.10/24` |
| `python3 -m ipaddress` | Query an address from the standard library | See the examples below |
| `ip -br addr show` | Show configured addresses and prefixes | `ip -br addr show` |
| `ip route show` | Display routes built from prefixes | `ip route show` |
| `ip route add` | Add a static route in the lab | `ip route add 192.168.60.0/24 via 192.168.56.1` |
| `ping` | Verify reachability across a subnet | `ping -c 2 192.168.56.1` |

## 4. Syntax and Parameters

### The powers-of-two table

| Prefix | Mask | Addresses | Usable hosts (IPv4) | Typical use |
|---:|---|---:|---:|---|
| `/8` | 255.0.0.0 | 16777216 | 16777214 | Large private network |
| `/16` | 255.255.0.0 | 65536 | 65534 | Medium network |
| `/24` | 255.255.255.0 | 256 | 254 | Common LAN |
| `/25` | 255.255.255.128 | 128 | 126 | Split LAN |
| `/26` | 255.255.255.192 | 64 | 62 | Small LAN |
| `/27` | 255.255.255.224 | 32 | 30 | Small segment |
| `/28` | 255.255.255.240 | 16 | 14 | Very small segment |
| `/29` | 255.255.255.248 | 8 | 6 | Management network |
| `/30` | 255.255.255.252 | 4 | 2 | Point-to-point link |
| `/31` | 255.255.255.254 | 2 | 2 | Point-to-point per RFC 3021 |
| `/32` | 255.255.255.255 | 1 | 1 | Single host |

The number of addresses is `2` raised to `32 - prefix`. For a `/26`, `32 - 26 = 6`, and `2^6 = 64`. The usual count of usable hosts subtracts two for the network address and the broadcast address. A `/31` and `/32` are exceptions in point-to-point and host-route use.

### The mask conversion method

A mask in dotted decimal is the binary prefix written as four bytes. A `/24` has 24 one-bits followed by 8 zero-bits, which is `11111111.11111111.11111111.00000000`, or `255.255.255.0`. A `/27` has 27 one-bits, so the last byte is `11100000`, which is decimal 224.

| Last octet bits | Decimal | Prefix in the last octet |
|---|---:|---|
| 10000000 | 128 | `/25` |
| 11000000 | 192 | `/26` |
| 11100000 | 224 | `/27` |
| 11110000 | 240 | `/28` |
| 11111000 | 248 | `/29` |
| 11111100 | 252 | `/30` |

### The three-question method

1. Block size: `256 - mask_value_in_the_changing_octet`. For `/27` the changing octet mask is 224, so the block size is 32.
2. Network address: round the address down to the nearest multiple of the block size in the changing octet. For `192.168.56.70/27`, the multiples are 0, 32, 64, 96, so the network is `192.168.56.64/27`.
3. Broadcast and range: the next block starts at 96, so the broadcast is `192.168.56.95` and usable hosts are `.65` through `.94`.

### `ipcalc`

`ipcalc` performs subnet calculations and prints network, broadcast, netmask, host range, and number of addresses. `-n` suppresses name resolution. `-b` displays broadcast in a compact form. Some distributions package a different `ipcalc` with fewer options, so check `ipcalc --help` in the lab.

```bash
ipcalc -n 192.168.56.70/27
```

### Python `ipaddress`

The Python standard library module `ipaddress` creates network and address objects without any third-party dependency. `ip_network` returns a network object; `ip_address` returns a single address. `num_addresses` gives the size, and `hosts()` yields usable hosts for IPv4 networks larger than `/31`.

```python
import ipaddress
net = ipaddress.ip_network("192.168.56.64/27")
print(net.network_address)
print(net.broadcast_address)
print(net.num_addresses)
print(list(net.hosts())[0], list(net.hosts())[-1])
```

Purpose: compute network, broadcast, size, and usable host range. Prerequisites: Python 3. Dependencies: none. Execution: save as `subnet_check.py` and run `python3 subnet_check.py`. Output format: one value per `print` call. Error handling: invalid input raises `ValueError`. Security: synthetic data only. Code validation: `NOT_TESTED` in this environment, but the module behaviour is stable and documented.

### `ip route`

`ip route show` displays the kernel routing table. Each line begins with a destination prefix. `via` identifies the next-hop router. `dev` identifies the outgoing interface. `ip route add` installs a route and requires elevated privileges.

```bash
ip route add 192.168.60.0/24 via 192.168.56.1 dev eth0
```

This creates a lab route to the `192.168.60.0/24` network through the gateway `192.168.56.1`.

## 5. Practical Examples

### Example 1 — Calculate a `/26`

```bash
ipcalc 192.168.56.130/26
```

The mask is `255.255.255.192`, the block size is 64, the network is `192.168.56.128/26`, the broadcast is `192.168.56.191`, and usable hosts are `.129` through `.190`.

### Example 2 — Verify with Python

```python
import ipaddress
for prefix in (24, 26, 27, 30):
    net = ipaddress.ip_network(f"192.168.56.0/{prefix}")
    print(prefix, net.netmask, net.num_addresses)
```

The loop prints the prefix, dotted mask, and address count for four common subnet sizes.

### Example 3 — Check that an address belongs to a subnet

```python
import ipaddress
net = ipaddress.ip_network("192.168.56.64/27")
host = ipaddress.ip_address("192.168.56.90")
print(host in net)
```

The expression returns `True`. Membership testing is useful when validating that a lab address was assigned correctly.

### Example 4 — Configure and verify a lab address

```bash
sudo ip addr add 192.168.56.10/24 dev eth0
ip -br addr show dev eth0
ping -c 2 192.168.56.1
```

The first line adds an address to the interface; it changes system state and must only be run in a lab. The second shows the result. The third verifies that the gateway responds.

## 6. Output Format

Illustrative `ipcalc` output:

```text
Address:   192.168.56.70
Netmask:   255.255.255.224 = 27
Network:   192.168.56.64/27
HostMin:   192.168.56.65
HostMax:   192.168.56.94
Broadcast: 192.168.56.95
Hosts/Net: 30
```

This output is illustrative and was not produced by running `ipcalc` in this environment. Values follow directly from the method above.

Illustrative Python output for the `/27` example:

```text
192.168.56.64
192.168.56.95
32
192.168.56.65 192.168.56.94
```

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| `ValueError: 192.168.56.70/27 is not a network address` | `ip_network` defaults to strict mode | Pass `strict=False` or use the rounded network address |
| Wrong usable host count | Subtracted two from `/31` or `/32` | Apply the exception for point-to-point and host routes |
| Address appears unreachable | Mask mismatch between two hosts | Compare `ip -br addr show` on both systems |
| Broadcast address mistaken for a host | Rounded up instead of down | Recalculate using the block size method |
| `ip route add` reports `Permission denied` | Missing privileges | Run in the lab with elevated privileges |
| Overlapping subnets | Two blocks assigned from the same range | Draw the ranges on paper and check boundaries |

## 8. Troubleshooting

1. Write the address in binary in the changing octet.
2. Write the mask in binary below it.
3. Mark the boundary between one-bits and zero-bits.
4. Compute the block size from the number of host bits in that octet.
5. List the multiples of the block size and locate the address between two of them.
6. Verify with `ipcalc` or Python before changing any device configuration.
7. After configuration, confirm both ends agree on the mask with `ip -br addr show`.
8. Ping the gateway, then a host in a different subnet, to confirm routing rather than only local delivery.

## 9. Security Considerations

- A wrong mask can place a host in the wrong broadcast domain and expose traffic to unintended listeners.
- Overly large subnets increase broadcast traffic and enlarge the local attack surface.
- Use documentation ranges from RFC 5737 in examples: `192.0.2.0/24`, `198.51.100.0/24`, and `203.0.113.0/24`. Use the lab-only range `192.168.56.0/24` for virtual machines.
- Do not scan or probe addresses outside the authorized lab range. A subnet calculation is not permission to test a network.
- Segment lab networks by function, such as attacker, target, and management, and document the boundaries.
- Keep a written record of the addressing plan. Changes without records cause troubleshooting errors.

## 10. Related Notes

- [[TCP-IP-Cheat-Sheet]] — IP header fields and verification commands.
- [[IPv4-IPv6-Cheat-Sheet]] — address formats and IPv6 prefix notation.
- [[Routing-Cheat-Sheet]] — next hops and routing tables.
- [[Linux-Networking-Cheat-Sheet]] — `ip` command details.

## 11. Subnet Design Practice

A lab addressing plan should be written before any device is configured. Start with the largest required block, then split it into smaller blocks that do not overlap. Allocate the same function to the same position in each subnet so that patterns are easy to recognise. For example, use the first usable address for the gateway and reserve the last few addresses for lab services.

Variable Length Subnet Masking (VLSM) means using different prefix lengths inside one larger network. A point-to-point link needs only two host addresses, so `/30` is appropriate. A user segment may need `/24` or `/25`. VLSM saves addresses but requires careful planning because overlapping blocks break routing.

Summarisation is the reverse idea. Several contiguous smaller blocks can be advertised as one larger prefix. A network of four `/26` blocks inside `192.168.56.0/24` can be summarised as `192.168.56.0/24`. Summarisation reduces routing table size but hides detail; a lab router cannot route to a subnet more specific than the summary it advertises.

A quick sanity check list: confirm the block size, confirm the network address, confirm the broadcast address, confirm the first and last usable addresses, confirm that no two blocks overlap, and confirm that every host mask matches the router interface mask. Most connectivity faults in a new lab come from a mask mismatch or an address assigned inside the wrong block.

Document each block with its prefix, purpose, gateway, and usable range. Keep the document beside the lab topology. Update it whenever a block changes.

## References

- [RFC 4632: Classless Inter-Domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632.txt) — IETF, August 2006. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918.txt) — IETF, February 1996. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [RFC 5737: IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737.txt) — IETF, January 2010. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Python `ipaddress` module documentation](https://docs.python.org/3/library/ipaddress.html) — Python Software Foundation. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [ip(8) manual page](https://man7.org/linux/man-pages/man8/ip.8.html) — Linux man-pages project. Fetched 2026-11-27.
