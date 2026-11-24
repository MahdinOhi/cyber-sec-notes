---
title: Capture Filters in tcpdump
aliases:
  - tcpdump Filter Expressions
  - tcpdump Boolean Expressions
  - Compiling Capture Filters
tags:
  - linux
  - tcpdump
  - packet-capture
  - bpf
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Capture Filters in tcpdump

> [!info]+ Key idea
>
> The expression at the end of a tcpdump command is a small program compiled into BPF instructions and run against every packet before it is copied to user space. Primitives are combined with `and`, `or`, and `not`, and the result decides whether a packet is kept or discarded. Learning to read the compiled code with `-d` turns filter surprises into understandable behaviour.

## Where the filter fits

A capture filter is not the same thing as a display filter. A capture filter decides which packets tcpdump receives at all; a display filter decides which already-captured packets are shown. tcpdump only has capture filters, applied before the read loop. Wireshark has both: its capture filter box uses the same pcap-filter language as tcpdump, while its display filters use a separate, richer language. Confusing the two is a common beginner error.

The practical consequence of filtering early is efficiency. A narrow expression means fewer packets are copied from kernel memory into the process and fewer packets need to be parsed. On a busy link this can be the difference between a complete capture and one full of drops. A wide expression such as `ip` or no expression at all captures everything and can overwhelm a modest machine.

```mermaid
flowchart TD
    A["Packet arrives at capture hook"] --> B["BPF program starts at instruction zero"]
    B --> C{"Load field from packet"}
    C --> D{"Compare to constant"}
    D -->|Condition true| E["Advance to next instruction"]
    D -->|Condition false| F["Jump to reject branch"]
    E --> G{"More instructions"}
    G -->|Yes| C
    G -->|No| H["Return nonzero keep packet"]
    F --> I["Return zero discard packet"]
```

## The shape of an expression

An expression is made of one or more primitives combined with the Boolean operators `and`, `or`, and `not`. The equivalent symbolic forms `&&`, `||`, and `!` also work. Parentheses group subexpressions and control precedence; `not` binds tightly, `and` next, and `or` last.

```bash
# Three simple primitives combined
sudo tcpdump -i eth0 -n -- 'host 192.168.56.10 and tcp port 22'

# Negation and grouping
sudo tcpdump -i eth0 -n -- 'not (host 192.168.56.10 or port 53)'

# Symbolic operators are equivalent
sudo tcpdump -i eth0 -n -- 'host 192.168.56.10 && tcp port 22'
```

No elevated privilege is needed to parse an expression, but a live capture still needs it. If the expression is invalid, tcpdump prints a syntax message and exits before capturing. Expected output on success is the normal packet lines. Verification of a complex expression is best done with `-d` before running the capture.

> [!warning]+ Quote the expression
>
> The manual recommends options first, then a `--` delimiter, then the expression as a single quoted string. Shells interpret characters such as parentheses, angle brackets, asterisks, and the pipe symbol before tcpdump ever sees them. A filter containing `tcp[tcpflags] & tcp-syn != 0` will be mangled by the shell unless it is quoted. On Windows cmd.exe, use double quotes instead of single quotes.

## Omitting repeated qualifiers

To save typing, an expression may leave out qualifier lists that are identical to those already stated. For example, `tcp dst port ftp or ftp-data or domain` means the same as `tcp dst port ftp or tcp dst port ftp-data or tcp dst port domain`. This is convenient but can make expressions harder for a beginner to read, because the qualifier that applies to a later term is not visible on that line. When learning, write the full form until the shorthand becomes natural.

## Inspecting compiled code with -d, -dd, and -ddd

The `-d` option dumps the compiled packet-matching code in human-readable form to standard output and then stops. It does not capture packets. The variants `-dd` and `-ddd` emit the same program as a C array of `struct bpf_insn` structures and as decimal numbers respectively, which are mainly useful to tool developers.

```bash
# Inspect a simple filter
tcpdump -d -i eth0 -- 'tcp port 80'

# Inspect a filter when reading a file, using that file link type
tcpdump -d -r session.pcap -- 'icmp'

# Compile without an interface, assuming Ethernet as the default link type
tcpdump -d -- 'udp port 53'
```

The output of `-d` is a sequence of instructions such as loading a halfword from an offset, comparing it with a constant, and jumping to another instruction if a condition holds. Verification of a filter becomes possible: you can see which packet field is loaded, which comparison is made, and where the reject branch sits. No privileges are needed for `-d` when no live interface must be opened, though specifying `-i` may still require access to the device depending on the build.

> [!note]+ Why -d can change interface guessing
>
> The manual notes that when neither `-r` nor `-i` is specified, using `-d` prevents tcpdump from guessing a network interface. In that case the data link type defaults to Ethernet, and `-y` can select another type. This matters for filters that reference link-layer fields.

## Reading filters from a file with -F

The `-F` option takes the filter expression from a file instead of the command line. Its syntax is `-F file`. If it is used, any expression also given on the command line is ignored.

```bash
# Store a reusable filter
cat > lab-filter.txt <<'EOF'
host 192.168.56.10 and (tcp port 80 or tcp port 443)
EOF

# Use the stored filter
sudo tcpdump -i eth1 -n -F lab-filter.txt -c 50
```

The effect is identical to typing the expression directly, but the filter can be version-controlled, reviewed, and reused across captures. No special privilege is needed to read the file. A common error is including a trailing newline with extra text or shell comments; the file contains the expression only. Verification is to run `tcpdump -d -i eth1 -F lab-filter.txt` and inspect the compiled program.

This option is valuable in automation, where a complex filter stored as a file is easier to manage than a long quoted argument embedded in a script.

## Capture filters versus display filters

Students often try to use Wireshark display filter syntax in tcpdump and get syntax errors. The two languages solve different problems. A capture filter is compiled to BPF and can only inspect bytes that are present in the packet as it arrives. It cannot follow a stream, reference a previous packet, or evaluate a field that requires reassembly. A display filter runs after capture, has access to Wireshark's protocol tree, and can express ideas such as `tcp.flags.syn == 1` or `http.request.method == "GET"`.

| Property | Capture filter in tcpdump | Display filter in Wireshark |
|---|---|---|
| Language | pcap-filter, also called BPF | Wireshark display filter language |
| When it runs | Before the packet is copied | After the packet is captured |
| Sees reassembled streams | No | Yes |
| Can reference other packets | No | Yes |
| Typical use | Reduce capture volume | Search within a capture |
| Example | `tcp port 80` | `tcp.flags.syn == 1` |

The right workflow often uses both: a capture filter in tcpdump to keep the file small, then a display filter in Wireshark to find the interesting packets inside it.

## Filter primitives in brief

Primitives are the building blocks. Host primitives select a source or destination address. Network primitives select an address within a prefix. Port primitives select a transport port. Protocol primitives select a protocol type. Special primitives handle broadcast, multicast, VLAN tags, MPLS labels, packet length, and raw byte offsets.

```bash
# Host, net, port, and protocol primitives together
sudo tcpdump -i eth1 -n -- 'src host 192.168.56.10 and dst net 10.0.0.0/8 and tcp port 443'

# Length-based primitives
sudo tcpdump -i eth1 -n -- 'greater 1000 and ip'

# Raw byte access, useful for flags and unusual fields
sudo tcpdump -i eth1 -n -- 'tcp[tcpflags] & tcp-syn != 0'
```

The precise grammar of primitives and qualifiers is the subject of BPF-Syntax, and each major family has its own note: Host-Filters, Network-Filters, Port-Filters, and Protocol-Filters.

## Verifying a filter before a long capture

A disciplined verification sequence prevents wasted time. Compile the expression with `-d` and confirm it does not produce an error. Run a short capture with `-c` while generating known traffic. Check that the captured packets match what you expected. If the capture is empty, remove parts of the expression until packets appear, then add them back one at a time. If the capture contains unexpected packets, check the direction qualifiers and remember that an unqualified `host` or `port` usually matches both source and destination.

```bash
# Step-by-step verification of a compound expression
tcpdump -d -i eth1 -- 'tcp port 80 and host 192.168.56.10'
sudo tcpdump -i eth1 -n -c 3 -- 'tcp port 80 and host 192.168.56.10'
sudo tcpdump -i eth1 -n -c 3 -- 'tcp port 80'
sudo tcpdump -i eth1 -n -c 3 -- 'host 192.168.56.10'
```

## Common errors and their meaning

A syntax error such as `syntax error in filter expression` means the grammar is wrong or a keyword needs escaping with a backslash. A message about an unknown host means name resolution failed; using `-n` and numeric addresses avoids this. An empty capture with no error usually means the filter is too narrow, the wrong interface was chosen, or no matching traffic was generated. Drops at the end mean the filter may be too broad or the buffer too small; see Ring-Buffers.

Another subtle error is relying on service names. A name from `/etc/services` checks both the port number and the protocol, while a number checks only the port. Thus `port domain` matches both TCP and UDP port 53, while `udp port domain` restricts it. This is intentional but surprises people who expect a name to imply one protocol.

## Performance implications of filter design

Filter order matters at the margins. BPF evaluates instructions in sequence, so a cheap and selective test placed early can avoid expensive later tests. The libpcap optimizer normally reorders and simplifies expressions, and `-O` disables that optimizer for debugging. Complex constructs such as `protochain` generate long bytecode that the kernel may not support efficiently, which can increase loss. The manual explicitly warns that protochain code cannot be optimized and may cause more packets to be dropped.

A practical rule is to filter on the highest-level, most selective field available as early as possible. A specific host and port combination is cheaper than a broad protocol test followed by byte inspection. When in doubt, compile with `-d` and compare the instruction counts of two candidate expressions.

## Security considerations

Filters are a safety tool as well as a convenience. On a shared lab, a narrow filter ensures you collect only traffic relevant to your exercise and reduces the risk of accidentally capturing unrelated personal data. Capture files should still be treated as sensitive, and only authorized networks should be observed.

There is a defensive angle too. Attackers who want to avoid detection may craft packets that evade naive filters, for example by fragmenting packets so that port numbers are absent from later fragments. Understanding filter limitations prevents false confidence. The Port-Filters note explains the fragment behaviour of `port`.

## Automation examples

A filter stored as a variable in Bash can be reused across captures, and the compiled form can be logged for evidence.

```bash
#!/bin/bash
set -euo pipefail
IFACE="eth1"
FILTER='host 192.168.56.10 and tcp port 80'
echo "Compiled filter:"
tcpdump -d -i "$IFACE" -- "$FILTER"
sudo tcpdump -i "$IFACE" -n -c 100 -w "web-$(date +%s).pcap" -- "$FILTER"
```

In Python, the filter can be passed as a single argument list element, which avoids shell quoting problems entirely because `subprocess` does not invoke a shell.

```python
import subprocess

iface = "eth1"
flt = "host 192.168.56.10 and tcp port 80"
cmd = ["sudo", "tcpdump", "-i", iface, "-d", "--", flt]
compiled = subprocess.run(cmd, capture_output=True, text=True, check=True)
print(compiled.stdout)
```

The `-d` run is a cheap preflight check. If it fails, the script stops before starting a capture.

## Cleanup

Remove any temporary filter files you created if they are no longer needed, and delete capture files after the analysis. Stop running captures cleanly.

## Summary

Capture filters are Boolean expressions of primitives compiled into BPF and applied before the packet reaches tcpdump. Use `--` and quotes, verify with `-d`, store complex filters with `-F`, and remember that these filters cannot see reassembled data. The language itself is explained precisely in BPF-Syntax.

## Filter design patterns

Three patterns cover most real capture work. Recognising them helps you build expressions quickly and explain them to others.

The first pattern is the host-and-service pair. Write `host A and tcp port P` when you want one machine's use of one service. This is the default choice for troubleshooting a specific application. Adding a direction qualifier to each primitive narrows it further to requests or replies.

The second pattern is the protocol-plus-range pair. Write `net PREFIX and proto` when you want all of one kind of traffic inside a subnet. For example, `net 192.168.56.0/24 and udp` collects all UDP activity on the lab network, which is useful for studying DNS, DHCP, and NTP in one capture.

The third pattern is the negative filter. Write `not host A` or `not port P` when the interesting traffic is everything except a noisy baseline. Negative filters are convenient but must be used carefully: `not port 22` still matches ARP, ICMP, and every other protocol, so the result may be much larger than expected. Combine a negative filter with a positive protocol limit such as `ip and not port 22`.

```bash
# Pattern one: host and service
sudo tcpdump -i eth1 -n -- 'host 192.168.56.10 and tcp port 443'

# Pattern two: subnet and protocol
sudo tcpdump -i eth1 -n -- 'net 192.168.56.0/24 and udp'

# Pattern three: negative filter with a positive bound
sudo tcpdump -i eth1 -n -- 'ip and not port 22'
```

A fourth pattern is worth knowing for security work: the state-sensitive filter. TCP flag combinations let you select particular moments in a connection. A plain SYN marks the start of a connection, a SYN-ACK marks a response, a reset marks a refusal, and a FIN marks a graceful close. The expression `tcp[tcpflags] & (tcp-syn|tcp-fin) != 0` selects the start and end packets of conversations, which is a compact way to see connection volume without recording payloads.

Whichever pattern you use, compile it with `-d` first, run a short `-c` test, and check the final summary for drops. A filter that is theoretically correct but too broad for the link will produce an incomplete capture.

## References

- [tcpdump(1) manual page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump and libpcap developers, version 5.0.0-PRE-GIT manual page, updated 20 November 2026. Accessed 2026-11-25.
- [pcap-filter(7) manual page](https://www.tcpdump.org/manpages/pcap-filter.7.html) — tcpdump and libpcap developers, version 1.11.1-PRE-GIT manual page, updated 16 September 2026. Accessed 2026-11-25.
- [BPF documentation in the Linux kernel](https://www.kernel.org/doc/html/latest/networking/filter.html) — Linux kernel documentation, current. Accessed 2026-11-25.
- [Wireshark Capture Filters documentation](https://www.wireshark.org/docs/wsug_html_chunked/ChCapCaptureFilterSection.html) — Wireshark developers, version 4.x. Accessed 2026-11-25.
- [tcpdump Examples page](https://www.tcpdump.org/tcpdump-man.html) — tcpdump project, current. Accessed 2026-11-25.
- [Ubuntu tcpdump package documentation](https://packages.ubuntu.com/noble/tcpdump) — Ubuntu, 24.04 LTS. Accessed 2026-11-25.
