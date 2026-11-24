---
title: BPF Syntax for Capture Filters
aliases:
  - pcap-filter Syntax
  - Packet Filter Grammar
  - tcpdump Filter Qualifiers
tags:
  - linux
  - tcpdump
  - bpf
  - packet-capture
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# BPF Syntax for Capture Filters

> [!info]+ Key idea
>
> A filter primitive is an identifier preceded by up to three kinds of qualifier: proto, direction, and type. When a qualifier is omitted, libpcap assumes a sensible default. Primitives are joined by `and`, `or`, and `not`, and raw byte accessors let you test any field by offset. The result compiles to a small stack-free virtual machine program.

## What BPF means in this context

BPF stands for Berkeley Packet Filter. It has two meanings that are easy to confuse. Historically it is the name of the filter language used by tcpdump and libpcap, formally documented as pcap-filter. It is also the name of the virtual machine that executes the compiled form of that language, both in the kernel and inside libpcap. Modern Linux also has an extended BPF subsystem used for many purposes beyond packet filtering, but that is not what a tcpdump expression compiles into.

In this note, BPF primarily means the filter language. Understanding its grammar precisely is what separates a student who guesses filters from one who can construct exactly the expression needed. The language is deliberately small: it has primitives, qualifiers, Boolean operators, and arithmetic comparisons against packet bytes.

## The three kinds of qualifier

A primitive usually consists of an identifier, called an id, preceded by one or more qualifiers. There are three kinds.

A proto qualifier restricts the match to a particular protocol. Possible protocols include `ether`, `link`, `wlan`, `ip`, `ip6`, `arp`, `tcp`, `udp`, `sctp`, `iso`, `isis`, `rarp`, `decnet`, `fddi`, `tr`, `ppp`, and `slip`. Examples are `ether src foo`, `arp net 192.168.1.0/24`, and `tcp port 21`.

A direction qualifier specifies a transfer direction relative to the id. Possible directions are `src`, `dst`, `src or dst`, `src and dst`, and for wireless links `ra`, `ta`, `addr1`, `addr2`, `addr3`, and `addr4`. If no direction qualifier is given, `src or dst` is assumed.

A type qualifier says what kind of thing the id refers to. Possible types are `host`, `net`, `proto`, `port`, `portrange`, `protochain`, and `gateway`. If no type qualifier is given, `host` is assumed.

```bash
# All three qualifier kinds present, in the required order
sudo tcpdump -i eth1 -n -- 'tcp dst port 80'

# Only direction and type
sudo tcpdump -i eth1 -n -- 'dst port 80'

# Only type
sudo tcpdump -i eth1 -n -- 'port 80'

# Direction defaults to src or dst, type defaults to host
sudo tcpdump -i eth1 -n -- '192.168.56.10'
```

The last form is equivalent to `src or dst host 192.168.56.10`. Seeing this equivalence is the key to reading filters fluently.

## Ordering rules and invalid combinations

Each qualifier kind may appear at most once in a primitive. When more than one kind is present, a proto qualifier must come first and a type qualifier must come last, with the direction qualifier between them. Thus `tcp dst port 80` is valid, while `dst tcp port 80` is not.

Not all combinations make sense. An Ethernet header has no ports, so `ether port` is invalid. A TCP header has no layer-three address fields, so `tcp net` is invalid. A protocol field applies equally to both source and destination, so `dst proto` is invalid. Some combinations are syntactically invalid because they were never implemented, such as `iso net` and `aarp host`.

```mermaid
flowchart TD
    A["Primitive"] --> B{"Has proto qualifier"}
    B -->|Yes| C["Place proto first"]
    B -->|No| D["Skip proto"]
    C --> E{"Has direction qualifier"}
    D --> E
    E -->|Yes| F["Place direction next"]
    E -->|No| G["Assume src or dst"]
    F --> H{"Has type qualifier"}
    G --> H
    H -->|Yes| I["Place type last"]
    H -->|No| J["Assume host"]
    I --> K["Attach the id"]
    J --> K
```

## Defaults in detail

Defaults are what make short filters work, and they are a frequent source of confusion. If there is no proto qualifier, all protocols consistent with the type are assumed. The manual gives these examples. `src foo` means the source is foo across IPv6, IPv4, ARP, or RARP. `port 53` means port 53 across TCP, UDP, or SCTP. `net 192.168` means the network across IPv6, IPv4, ARP, or RARP.

The implication is that `port 53` captures both TCP and UDP port 53. If you want only DNS over UDP, write `udp port 53`. If you want only TCP, write `tcp port 53`. Beginners frequently report that a port filter captures unexpected traffic, and the default protocol set is usually the reason.

> [!important]+ Qualifiers apply to primitives, not to the whole expression
>
> In `tcp port 80 or port 443`, the proto qualifier `tcp` applies only to the first primitive. The second primitive is unqualified and therefore matches TCP, UDP, or SCTP port 443. To apply TCP to both, write `tcp port 80 or tcp port 443`, or use the shorthand `tcp port 80 or 443` described next.

## Omitting repeated qualifiers

When several primitives share identical qualifier lists, libpcap lets you write the list once. The expression `tcp dst port ftp or ftp-data or domain` is exactly equivalent to `tcp dst port ftp or tcp dst port ftp-data or tcp dst port domain`. This shorthand is convenient in real filters but hides the qualifiers from a reader. When learning, write the full form; when automating, prefer clarity over brevity.

## Boolean operators and precedence

Primitives combine with `and`, `or`, and `not`, equivalently `&&`, `||`, and `!`. The precedence from highest to lowest is `not`, then `and`, then `or`. Parentheses override precedence and are essential for clarity. Because shells treat parentheses as syntax, quote the whole expression.

```bash
# Without parentheses this means (A and B) or C
sudo tcpdump -n -- 'host 192.168.56.10 and tcp port 80 or icmp'

# With parentheses the grouping is explicit
sudo tcpdump -n -- 'host 192.168.56.10 and (tcp port 80 or icmp)'

# Negation applies to the following primitive or group
sudo tcpdump -n -- 'not host 192.168.56.10'
```

## Special primitives that break the pattern

Several primitives do not follow the qualifier-id pattern. They are keywords in their own right.

`broadcast` and `multicast` match link-layer broadcast or multicast destination addresses. Their protocol forms include `ether broadcast`, `ip broadcast`, `ether multicast`, `ip multicast`, and `ip6 multicast`. `less length` and `greater length` compare the packet length. `inbound` and `outbound` match direction on the few link types that support them, including the Linux cooked headers used by `any`. `vlan` and `mpls` match tagged frames, and using them changes the decoding offsets for the rest of the expression. `pppoed`, `pppoes`, `geneve`, and `vxlan` similarly adjust offsets for encapsulation.

```bash
# Broadcast and multicast
sudo tcpdump -n -- 'broadcast or multicast'

# Packets larger than 1000 bytes
sudo tcpdump -n -- 'greater 1000'

# VLAN 100 and IP inside it
sudo tcpdump -n -- 'vlan 100 and ip'

# Nested VLAN tags
sudo tcpdump -n -- 'vlan 100 and vlan 200'
```

The offset-shifting behaviour of `vlan`, `mpls`, and tunnel keywords is subtle. Once such a keyword appears, later primitives examine fields at positions shifted by the encapsulation header. This is why `vlan 100 and ip` works: the `ip` test looks after the VLAN tag.

## Packet data accessors and arithmetic

The most powerful part of the language is direct byte access. The general form is `expr1 relop expr2`, where each expression may contain packet data accessors, constants, and arithmetic.

A packet data accessor has the form `proto[offset:size]`. The protocol qualifier may be `ether`, `ip`, `ip6`, `tcp`, `udp`, `icmp`, and others. The offset is measured from the beginning of that protocol header. The optional size is one, two, or four bytes; if omitted, one byte is assumed. A multi-byte value is interpreted in network byte order, meaning big-endian, unless the protocol's fields are defined otherwise.

Relational operators are `>`, `<`, `>=`, `<=`, `=`, `==`, and `!=`. Arithmetic operators include addition, subtraction, multiplication, division, bitwise AND, bitwise OR, bitwise XOR, shifts, and negation.

```bash
# TCP SYN packets, using the named tcpflags offset
sudo tcpdump -n -- 'tcp[tcpflags] & tcp-syn != 0'

# A SYN that is not an ACK, the classic start of a connection
sudo tcpdump -n -- 'tcp[tcpflags] & (tcp-syn|tcp-ack) == tcp-syn'

# IP total length greater than 100 bytes, using offsets
sudo tcpdump -n -- 'ip[2:2] > 100'

# Time-to-live exactly 64
sudo tcpdump -n -- 'ip[8] = 64'
```

The `tcpflags` name is a convenient alias for offset 13 in the TCP header. Named constants such as `tcp-syn`, `tcp-ack`, `tcp-fin`, `tcp-rst`, `tcp-push`, and `tcp-urg` correspond to the flag bits. Similar aliases exist for IP and ICMP fields.

> [!warning]+ Byte offsets require care
>
> An off-by-one offset produces a filter that compiles cleanly but matches the wrong thing. Verify any byte-level filter by compiling it with `-d`, then testing it against a known capture with `-r` so you can see which packets it selects. Do not assume an offset is correct because the expression is accepted.

## The compiled program and the BPF virtual machine

libpcap's `pcap_compile` turns the expression into a sequence of instructions for a tiny virtual machine. The machine has an accumulator, an index register, and a small scratch memory, but no general-purpose stack. Instructions load a packet byte or word, load a constant, perform arithmetic, compare, and jump. The program ends with a return instruction that yields zero to discard the packet or a nonzero value to keep it.

```mermaid
flowchart TD
    A["Expression text"] --> B["Lexer and parser"]
    B --> C["Expression tree"]
    C --> D["Code generator"]
    D --> E["BPF instruction sequence"]
    E --> F{"Optimizer enabled"}
    F -->|Yes| G["Simplified and reordered program"]
    F -->|No| H["Raw program, -O"]
    G --> I["Kernel interpreter or JIT"]
    H --> I
    I --> J["Per-packet keep or discard decision"]
```

The `-O` option disables the optimizer. It is useful only when you suspect an optimizer bug, which is rare. The `-d` option prints the human-readable program, `-dd` prints it as a C array of `struct bpf_insn`, and `-ddd` prints it as decimal numbers. Inspecting these outputs is the best way to understand what an expression really asks for.

Some constructs generate code the kernel cannot run efficiently. The `protochain` primitives chase a chain of protocol headers and produce long programs that the manual says cannot be optimized and may increase packet drops. When performance matters, prefer simple primitives over complex byte chains.

## Escaping keywords

Several protocol names are also language keywords and must be escaped with a backslash when used as protocol values. For example, `ether proto \ip` is needed where `ip` might be parsed as a primitive keyword, and `ip proto \tcp` is the safe form for the TCP protocol number. Service names that clash with keywords follow the same rule. This is a common cause of syntax errors that looks mysterious until you recognise the clash.

## Practical examples with verification

The following set demonstrates each major part of the grammar and a way to verify it.

```bash
# Qualifier order and defaults
tcpdump -d -i eth1 -- 'src host 192.168.56.10 and dst port 22'

# Byte access for TCP flags
tcpdump -d -i eth1 -- 'tcp[tcpflags] & tcp-syn != 0'

# Length comparison with arithmetic
tcpdump -d -i eth1 -- 'ip[2:2] - (ip[0] & 0xf) * 4 > 100'

# Encapsulation offset shifting
tcpdump -d -i eth1 -- 'vlan 100 and ip and tcp port 443'
```

Each `-d` command compiles and prints the program without capturing. If the expression is wrong, the error appears here. Only after the program looks right should you run the live capture.

## Security and correctness considerations

Filters can give false confidence. A `port 80` filter does not mean HTTP traffic, because port 80 can carry anything and HTTP can run on other ports. A `host` filter matches both directions unless qualified, so it may include responses you did not intend. Fragmented IP packets after the first fragment do not contain the transport header, so a port filter will not match them. An attacker who understands these limits can evade a filter, and an analyst who does not will misread the result.

Because filters are compiled code, a malformed expression is rejected cleanly rather than crashing tcpdump in normal use. Still, keep the tool updated: parsing untrusted packets and compiling untrusted filter strings have both had security fixes historically.

## Automation with compiled filters

A script can compile a filter, save the compiled program as evidence, and then run the capture. This is useful in a documented lab where you want to prove exactly which expression was used.

```python
import subprocess
import pathlib

iface = "eth1"
expression = "src host 192.168.56.10 and tcp port 22"
preflight = subprocess.run(
    ["tcpdump", "-d", "-i", iface, "--", expression],
    capture_output=True, text=True, check=True
)
pathlib.Path("filter-bytecode.txt").write_text(preflight.stdout, encoding="utf-8")
print(preflight.stdout)
```

This uses no shell, so parentheses and special characters in the expression are passed literally. The `check=True` argument raises an exception if the filter is invalid, stopping the automation before a capture begins.

## Summary

BPF syntax is built from primitives with three optional qualifier kinds: proto, direction, and type. Proto comes first, type last, and omitted qualifiers take defined defaults. Boolean operators combine primitives, while byte accessors and arithmetic express fine-grained tests. The expression compiles to a small virtual machine program that you can inspect with `-d`. Precision here pays off in smaller captures, fewer drops, and trustworthy results.

## Arithmetic operators and useful idioms

The arithmetic part of the language is small but expressive. Knowing the operators lets you translate a protocol specification directly into a filter.

| Operator | Meaning | Typical use |
|---|---|---|
| `+` `-` `*` `/` | Addition, subtraction, multiplication, division | Computing offsets and lengths |
| `&` | Bitwise AND | Testing flag bits and masking fields |
| `\|` | Bitwise OR | Combining flag bits |
| `^` | Bitwise XOR | Rare in capture work |
| `<<` `>>` | Left and right shift | Extracting shifted fields |
| `!` | Negation | Reversing a condition |

A common idiom calculates the TCP payload length by subtracting header lengths from the IP total length. The expression `ip[2:2] - ((ip[0]&0xf)<<2) - ((tcp[12]&0xf0)>>2)` reads the IP total length at offset 2, the IP header length from the low nibble of byte 0 multiplied by four, and the TCP header length from the high nibble of byte 12 multiplied by four. Combining these with a comparison selects packets carrying data rather than bare acknowledgements.

Another idiom tests a specific TCP flag while ignoring the rest. Because flags occupy a bit field at offset 13, the pattern `tcp[tcpflags] & tcp-ack != 0` means the ACK bit is set regardless of other bits. Changing the operator from `!= 0` to `== flag` means only that bit is set and all others are clear, which is how you isolate a plain SYN from a SYN-ACK.

The manual notes that multi-byte values are taken in network byte order. This is why `ip[2:2]` reads the total length correctly on a little-endian host without extra byte swapping.

> [!note]+ Verify every byte-level idiom
>
> Compile with `-d` and test against a saved capture where you already know which packets should match. An offset that is off by one still produces valid bytecode and a silent wrong answer.

## References

- [pcap-filter(7) manual page](https://www.tcpdump.org/manpages/pcap-filter.7.html) — tcpdump and libpcap developers, version 1.11.1-PRE-GIT manual page, updated 16 September 2026. Accessed 2026-11-25.
- [tcpdump(1) manual page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump and libpcap developers, version 5.0.0-PRE-GIT manual page, updated 20 November 2026. Accessed 2026-11-25.
- [BPF documentation in the Linux kernel](https://www.kernel.org/doc/html/latest/networking/filter.html) — Linux kernel documentation, current. Accessed 2026-11-25.
- [libpcap pcap_compile documentation](https://www.tcpdump.org/manpages/pcap_compile.3pcap.html) — tcpdump and libpcap developers, current. Accessed 2026-11-25.
- [Wireshark Capture Filters documentation](https://www.wireshark.org/docs/wsug_html_chunked/ChCapCaptureFilterSection.html) — Wireshark developers, version 4.x. Accessed 2026-11-25.
- [RFC 793 Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, September 1981. Accessed 2026-11-25.
