---
title: Netcat and tcpdump Commands
aliases:
  - netcat command
  - nc command
  - ncat command
  - tcpdump command
tags:
  - linux
  - command-reference
  - networking
  - packet-analysis
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Netcat and tcpdump Commands

> [!info]+ Key idea
>
> Netcat reads and writes data across TCP or UDP connections, making it a universal network debugging tool. `tcpdump` captures and prints packets that pass through an interface. One generates or carries traffic, the other observes it.

Netcat is often called the "TCP/IP Swiss Army knife". It can open a connection to a port, listen for incoming connections, transfer files, and act as a simple backdoor in the wrong hands. Because of that last property, every example here is framed for authorized labs only. Variants include the original netcat, OpenBSD `nc`, `ncat` from the Nmap project, and a small BusyBox `nc`; their options differ substantially.

`tcpdump` captures packets using libpcap (a library that provides access to raw network packets) and prints them according to a display format. It uses Berkeley Packet Filter (BPF) syntax to select which packets to capture. It is the command-line companion to Wireshark and is covered in depth again in `04-Network-Analysis-Tools/tcpdump/`; this note focuses on the reference usage.

> [!warning]+ Authorized use only
>
> Every demonstration in this note must run in a local VM, a private lab network such as `192.168.56.0/24`, `10.0.0.0/24`, or `172.16.0.0/16`, an intentionally vulnerable application, or a prepared PCAP file. Never point listeners or scans at public IPs, never collect real credentials, and never capture traffic on networks you do not own or administer. Use dummy credentials such as `test`/`dummy`. Capture only your own lab traffic.

---

## Netcat (nc and ncat)

Purpose. Netcat establishes TCP or UDP connections and moves raw bytes between standard input/output and the network. With no protocol interpretation, it works with any service that speaks a text or binary protocol. Typical uses in a lab are checking whether a port is open, sending a crafted request to a service, transferring a test file, and creating a temporary listener for a controlled exercise.

Syntax varies by implementation:

```text
nc [OPTION]... HOST PORT
nc -l [OPTION]... PORT
ncat [OPTION]... HOST PORT
```

Important options for OpenBSD-style `nc`.

- `-l`: listen for an incoming connection instead of connecting out.
- `-p PORT`: specify the local source port. In older netcat versions, `-p` also specified the listening port when combined with `-l`.
- `-n`: do not resolve names; use numeric addresses only.
- `-v`: verbose output, especially useful to see connection success or failure. `-vv` gives more detail.
- `-w SECONDS`: set a timeout for connections and final net reads.
- `-z`: zero-I/O mode; scan for listening services without sending data. This is the classic port-check switch.
- `-e PROGRAM` (traditional netcat, often removed): execute a program on connection, redirecting its input and output to the socket. This is the feature that makes netcat a backdoor tool and is disabled or absent in many builds.
- `-u`: use UDP instead of TCP.
- `-k` (some implementations): keep listening after a connection closes, allowing multiple sequential connections.
- `-4` / `-6`: force IPv4 or IPv6.

Important options for `ncat` (Nmap project).

- `--listen` / `-l`: listen mode.
- `--keep-open`: keep listening after a client disconnects.
- `--ssl` / `--ssl-verify`: encrypt the connection with TLS; `--ssl-verify` also validates the certificate.
- `--allow HOST` / `--deny HOST`: restrict which addresses may connect.
- `--max-conns N`: limit the number of concurrent connections.
- `--exec PROGRAM` / `--sh-exec COMMAND`: run a program or shell command on connection. Use only in a lab.
- `--chat-server` and `--chat`: simple chat modes.
- `-v`, `-n`, `-w`, `-u`, `-p`: similar meanings to nc.

Arguments. A host and port when connecting, or a port when listening (with syntax varying by version).

Privileges. No special privileges for unprivileged ports above 1024. Binding to ports below 1024 requires root or `CAP_NET_BIND_SERVICE`. Listening may be blocked by a firewall or by a security module.

Expected output (illustrative). In verbose mode, a successful connection reports something like:

```text
Connection to 192.168.56.20 80 port [tcp/http] succeeded!
```

A failed scan with `-z -v` reports:

```text
nc: connect to 192.168.56.20 port 9999 (tcp) failed: Connection refused
```

Text sent through a listener appears verbatim, so output depends entirely on what the peer sends.

Practical examples.

```bash
nc -vz 192.168.56.20 22
nc -v 192.168.56.20 80
nc -lvnp 4444
nc -u -lvnp 5353
ncat --listen --keep-open 4444
printf 'GET / HTTP/1.0\r\n\r\n' | nc 192.168.56.20 80
nc -lvnp 8000 > received.txt
```

The sixth example sends a minimal HTTP request to a local lab web server and prints the response, which is a good way to learn what HTTP looks like on the wire. The last starts a listener that saves incoming data to a file. Always stop listeners when finished and verify with `ss -ltnp`.

Common errors.

- `nc: getaddrinfo: Name or service not known`: DNS failed. Use `-n` with an IP address.
- `nc: connect to ... failed: Connection refused`: no service is listening on that port, or a firewall rejected the connection.
- `nc: Address already in use`: another process holds the port. Find it with `ss -ltnp`.
- A listener that exits after one connection: add `-k` on implementations that support it, or use `ncat --keep-open`.
- Confusing `-p` semantics between traditional netcat and OpenBSD nc: check `nc -h` before using it in a script.
- Hanging after sending data: netcat keeps the connection open until EOF. Press `Ctrl+D` to signal end of input, or add `-w` to set a timeout.

Security implications. Netcat is a dual-use tool. In defense, it verifies that a port accepts connections and helps debug protocols by hand. In offense, it can bind a shell to a port with `-e` or `--exec`, transfer files silently, or create a reverse connection. Because of this, some distributions ship a version with `-e` removed. Detection focuses on unexpected listening ports (`ss -ltnp`), unusual processes owning sockets (`lsof -i`), and shells spawned by network-facing processes. Remediation includes host firewalls, egress filtering, and restricting which users can bind privileged ports. Never use netcat to move data off a system you do not own, and never leave a listener running in a lab after the exercise.

Verification. Confirm a listener with `ss -ltnp 'sport = :4444'` and confirm a client connection with a second `nc` or with `curl` for HTTP services. After an exercise, verify the port is closed with `nc -vz 127.0.0.1 4444` and `ss`. Capture the exchange with `tcpdump` in another terminal to see what actually crossed the wire.

Related commands. `ncat` is the Nmap-project variant with SSL and access control. `socat` is a more powerful connector. `curl` speaks HTTP natively. `ss` inspects sockets. `tcpdump` captures the packets. `ssh` provides authenticated encrypted tunnels where netcat would be unsafe.

Implementation differences. The original netcat (Hobbit) is unmaintained. OpenBSD rewrote it as `nc` with a smaller, safer option set, which is what Debian and Ubuntu use; its `-l` form takes the listening port as the final argument, and it has no `-e`. Traditional netcat on some systems supports `-e` and uses `-l -p PORT`. `ncat` from Nmap supports SSL and connection controls. BusyBox `nc` supports `-l`, `-p`, `-n`, `-v`, `-w`, and `-z` in many builds but not `-e` or `--ssl`. Always check `nc -h` on the target system.

---

## tcpdump

Purpose. `tcpdump` captures packets from a network interface and prints a human-readable summary of each one. It can also write the raw packets to a file in PCAP (packet capture) format for later analysis in Wireshark. It is the standard command-line packet analyser and is essential for verifying what a tool actually sends, for troubleshooting network problems, and for incident response.

Syntax.

```text
tcpdump [OPTION]... [EXPRESSION]
```

The expression is a BPF filter that selects which packets to capture. Without a filter, all packets on the chosen interface are captured.

Important options.

- `-i INTERFACE`: choose the interface, for example `eth0` or `enp0s3`. `-i any` captures on all interfaces where supported.
- `-D` / `--list-interfaces`: list available interfaces, useful when you do not know the name.
- `-c N`: capture N packets and stop. Use this to bound captures.
- `-w FILE`: write packets to a PCAP file rather than printing them.
- `-r FILE`: read packets from a PCAP file instead of a live interface.
- `-A`: print each packet's payload as ASCII.
- `-X`: print payload in both hexadecimal and ASCII.
- `-xx` / `-X`: include link-layer headers in hexadecimal.
- `-n`: do not resolve addresses to names, avoiding DNS queries during capture.
- `-nn`: do not resolve addresses or port numbers to service names. This is the usual choice.
- `-v`, `-vv`, `-vvv`: increase verbosity, showing more protocol fields.
- `-e`: print the link-layer (Ethernet) header, including MAC addresses.
- `-s SNAPLEN` / `--snapshot-length=SNAPLEN`: set the number of bytes captured per packet. Modern tcpdump uses 262144 by default; older tools used 68 bytes, which truncated packets.
- `-C SIZE` / `-W COUNT`: rotate capture files by size and keep a limited number, preventing a capture from filling the disk.
- `-G SECONDS`: rotate files on a time interval.
- `-K`: do not verify checksums, useful when hardware offloading produces incorrect checksums in software.
- `-p` / `--no-promiscuous-mode`: do not put the interface into promiscuous mode, so only packets addressed to this host are captured.
- `-Q DIRECTION` / `--direction=DIRECTION`: select `in`, `out`, or `inout` on supported interfaces.
- `--time-stamp-precision=NANO`: request nanosecond timestamps where supported.
- `-#` / `--number`: print packet numbers.

BPF filter primitives.

- `host ADDRESS`: packets to or from an address.
- `src HOST` / `dst HOST`: packets from or to a host.
- `net NETWORK/mask`: packets to or from a network, for example `net 192.168.56.0/24`.
- `port PORT` / `src port` / `dst port`: packets by port number.
- `tcp`, `udp`, `icmp`, `arp`, `ip`, `ip6`: protocol selection.
- `vlan N`: packets on a VLAN.
- `greater N` / `less N`: packets larger or smaller than N bytes.
- Operators: `and` (or `&&`), `or` (or `||`), `not` (or `!`), and parentheses for grouping. Parentheses must be escaped or quoted so the shell does not interpret them.

Arguments. An optional filter expression. Everything after the options is parsed as the filter.

Privileges. Capturing requires root or the `CAP_NET_RAW` and `CAP_NET_ADMIN` capabilities on Linux. Reading a PCAP file with `-r` needs no special privileges, provided the file is readable.

Expected output (illustrative). A single TCP packet printed by `tcpdump -nn` looks like:

```text
10:12:31.456789 IP 192.168.56.10.54322 > 192.168.56.20.80: Flags [S], seq 1234567890, win 64240, options [mss 1460,sackOK,TS val 1 ecr 0], length 0
```

Reading it: the timestamp is followed by the protocol, source address and port, an arrow, destination address and port, TCP flags, sequence number, window size, options, and payload length. `[S]` means SYN, `[S.]` means SYN-ACK, `[.]` means ACK, `[P.]` means PSH-ACK, and `[F.]` means FIN-ACK. An ICMP echo request appears as `ICMP echo request, id 1, seq 1, length 64`. Output formatting varies between libpcap versions, so treat these as illustrative.

Practical examples.

```bash
tcpdump -D
sudo tcpdump -i enp0s3 -nn -c 10
sudo tcpdump -i any -nn 'host 192.168.56.20'
sudo tcpdump -i enp0s3 -nn 'tcp port 80'
sudo tcpdump -i enp0s3 -nn -w /tmp/lab-capture.pcap 'net 192.168.56.0/24'
tcpdump -nn -r /tmp/lab-capture.pcap 'icmp'
sudo tcpdump -i enp0s3 -nn -e 'arp'
sudo tcpdump -i enp0s3 -nn -X 'udp port 53'
```

The filter `'tcp port 80 and src host 192.168.56.10'` demonstrates combining primitives. Quote the entire expression so the shell passes parentheses and operators through intact. Write captures to `/tmp` or a dedicated lab directory and delete them when the lab ends.

Common errors.

- `tcpdump: enp0s3: No such device`: the interface name is wrong. List interfaces with `-D`.
- `tcpdump: permission denied`: you need root or the appropriate capabilities.
- `tcpdump: verbose output suppressed, use -v or -vv for full protocol decode`: this is an informational banner, not an error.
- No packets captured: the wrong interface, a wrong filter, or traffic not reaching that host. Check with `ip link` and try `-i any`.
- `tcpdump: pcap_loop: truncated dump file`: the PCAP file is corrupt or incomplete.
- Filters with unescaped parentheses causing shell errors: quote the whole expression in single quotes.
- A capture filling the disk: always use `-c`, `-C`/`-W`, or a short time window when capturing on a busy interface.

Security implications. tcpdump is a powerful observation tool and a dual-use one. Defenders use it to verify suspicious traffic, confirm that a block rule works, and collect evidence. Attackers on a compromised host can use it to capture credentials sent in clear text and to map internal traffic. Promiscuous mode allows a host to see traffic not addressed to it, which is why switch port security and network segmentation matter. On systems you are authorized to test, restrict capture to lab interfaces and private ranges, avoid capturing real user traffic, and protect PCAP files because they may contain passwords and personal data. Detection of unauthorised sniffing includes monitoring for interfaces entering promiscuous mode and for unexpected tcpdump processes. Remediation includes encryption such as TLS, network segmentation, and limiting who has raw-socket capabilities.

Verification. Confirm the capture contains the expected packets by reading it back with `tcpdump -nn -r FILE`. Cross-check counts with a second tool such as Wireshark or `capinfos`. Verify a filter against a known event, for example generate one ping with `ping -c 1` and confirm it appears. Check file size with `stat` to ensure rotation settings worked. After a lab, confirm listeners and capture processes are stopped with `ps` and remove PCAP files.

Related commands. `tshark` is the command-line equivalent from Wireshark with display filters. Wireshark provides a graphical view. `capinfos` summarises PCAP files. `editcap` modifies captures. `ss` and `lsof` identify the processes behind captured sockets. `nmap` generates traffic to capture in authorized labs.

Implementation differences. tcpdump relies on libpcap, so options and output are similar on GNU/Linux, BSD, and macOS. BusyBox provides a small `tcpdump`-like applet in some builds with very limited filters. The `-i any` capability and `--time-stamp-precision` depend on the platform. On some systems the capture device requires membership in a group rather than full root. Output details such as TCP option formatting change between libpcap versions. Check `tcpdump --version` before relying on version-specific options.

---

## Using the two tools together

A practical lab workflow is to start a capture in one terminal, generate traffic with netcat in another, then read the capture back. For example, start `sudo tcpdump -i lo -nn -c 20` and then run `printf 'hello\n' | nc 127.0.0.1 4444` against a local listener. The capture shows the three-way handshake, data, and connection teardown, which makes the abstract protocol concrete.

Another workflow is to verify that a service binds only where intended. Start a netcat listener on `127.0.0.1` and on `0.0.0.0` in turn, then use `ss -ltnp` and a capture on the lab interface to see whether the traffic is visible beyond the host. This reinforces the security meaning of bind addresses.

Cleanup is mandatory: stop all listeners with `Ctrl+C`, confirm no port remains open with `ss -ltnp`, stop captures, and delete PCAP files from the lab VM. Snapshot the VM before the exercise so it can be restored.

## Related commands

- [[Network-ip-ss-ping-traceroute-tracepath]] for interface and socket inspection before capturing.
- [[DNS-and-Web-dig-nslookup-host-curl-wget]] for generating HTTP and DNS traffic to observe.
- [[Process-Info-top-htop-ps-lsof-vmstat-iostat-dmesg]] for finding processes behind captured sockets.
- `04-Network-Analysis-Tools/tcpdump/` and `04-Network-Analysis-Tools/Wireshark/` for deeper packet-analysis theory (other vault domains).

## References

- [tcpdump(8) manual page](https://man7.org/linux/man-pages/man8/tcpdump.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [tcpdump documentation](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump project, current. Accessed 2026-11-25.
- [pcap-filter(7) manual page](https://man7.org/linux/man-pages/man7/pcap-filter.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [nc(1) manual page (OpenBSD)](https://man.openbsd.org/nc.1) — OpenBSD Project, current. Accessed 2026-11-25.
- [Ncat Users Guide](https://nmap.org/ncat/guide/) — Nmap Project, current. Accessed 2026-11-25.
- [Wireshark documentation: capture filters](https://www.wireshark.org/docs/wsug_html_chunked/AppCaptures.html) — Wireshark project, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Network Sniffing, T1040](https://attack.mitre.org/techniques/T1040/) — MITRE, version 1.7, modified 2026-05-12. Accessed 2026-11-25.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-25.
