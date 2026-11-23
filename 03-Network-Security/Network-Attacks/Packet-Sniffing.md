---
title: Packet Sniffing
aliases:
  - Packet Sniffing
  - Packet Capture
  - Network Eavesdropping
tags:
  - network-security
  - packet-analysis
  - wireshark
  - tcpdump
type: technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Packet Sniffing

> [!info]+ Key idea
>
> Packet sniffing is the capture and inspection of network traffic as it passes through a network interface. It is a dual-use skill: defenders use it to troubleshoot and detect intrusions, while attackers use it to steal cleartext credentials and map conversations. Encryption is the main reason sniffing often yields less than attackers hope.

> [!warning]+ Authorized use only
>
> Capture traffic only on networks you own or are explicitly authorized to monitor, such as an isolated lab (`192.168.56.0/24`). Never capture third-party traffic. Sniffing on a shared or production network may be illegal. Take a snapshot before lab exercises that involve redirection.

## What packet sniffing is

A network interface card (NIC) normally accepts frames addressed to its own MAC, broadcast frames, and multicast groups it joined. Packet sniffing puts the interface into promiscuous mode (a mode where it accepts every frame it sees) and hands those frames to software such as tcpdump or Wireshark.

Sniffing lets an analyst see:

- Which hosts are talking and when.
- Protocol headers and payloads, including cleartext credentials.
- Errors, retransmissions, and performance problems.
- Attack traffic such as scans and poisoned ARP replies.

## Prerequisites

- Ethernet frames and MAC addresses, from [[MAC-Spoofing]].
- TCP, UDP, IP, ARP, and DNS basics, from [[TCP]], [[UDP]], [[IP]], [[ARP]], and [[DNS]].
- Basic Linux command-line use (Ubuntu 24.04 in the labs).
- The related recon notes [[Passive-Reconnaissance]] and [[Active-Reconnaissance]].

## Network layers and packet structures

Sniffing captures frames at layer 2 and can decode every higher layer. The structures you will see repeatedly are the Ethernet frame, the IPv4 header, and the TCP header.

### Ethernet II frame header

| Field | Size (bytes) | Meaning |
|---|---|---|
| Destination MAC | 6 | Receiver hardware address |
| Source MAC | 6 | Sender hardware address |
| EtherType | 2 | Payload type (0x0800 IPv4, 0x0806 ARP, 0x86DD IPv6) |
| Payload | 46-1500 | Encapsulated packet |
| FCS | 4 | Frame check sequence, usually stripped by the NIC |

### IPv4 header summary (RFC 791)

| Field | Size (bits) | Meaning |
|---|---|---|
| Version / IHL | 4 / 4 | Version 4 and header length in 32-bit words |
| Total Length | 16 | Total datagram size |
| Identification / Flags / Fragment Offset | 16 / 3 / 13 | Fragmentation control |
| TTL | 8 | Hop limit |
| Protocol | 8 | 6 TCP, 17 UDP, 1 ICMP |
| Header Checksum | 16 | Header integrity |
| Source / Destination IP | 32 / 32 | Endpoints |

### TCP header summary (RFC 793)

| Field | Size (bits) | Meaning |
|---|---|---|
| Source / Destination Port | 16 / 16 | Application endpoints |
| Sequence / Acknowledgment | 32 / 32 | Reliable delivery state |
| Data Offset / Flags | 4 / 8+ | Header length and control bits |
| Window Size | 16 | Flow control |
| Checksum / Urgent Pointer | 16 / 16 | Integrity and urgent data |

See [[IP]], [[TCP]], and [[ARP]] for full explanations of these headers.

## Capture architectures

Where you capture determines what you can see.

- Hub-based network: every frame reaches every port, so any host can sniff everything. Hubs are obsolete but useful for teaching.
- Switched network: frames are forwarded only to the destination port, so a host sees only its own traffic plus broadcasts. Sniffing requires help: a SPAN/mirror port, a network TAP, ARP poisoning ([[ARP-Spoofing]]), or flooding ([[MAC-Flooding]]).
- Wireless: a monitor-mode interface captures frames on a channel; see Module 4.

A SPAN (Switched Port Analyzer, Cisco terminology) port copies traffic from one port or VLAN to another for monitoring. This is the legitimate way to sniff switched traffic and is used by defenders.

```mermaid
flowchart LR
    A["Victim host on switch port 2"] --> S["Lab switch"]
    B["Server on switch port 3"] --> S
    S --> C["SPAN/mirror port 4"]
    C --> D["Sniffer: Wireshark or tcpdump"]
    E["Attacker on port 5"] --> S
    E -. "ARP poisoning redirects traffic" .-> A
```

The solid path is a legitimate SPAN-based capture: the switch copies traffic to the sniffer. The dotted path is an attacker using ARP poisoning to make traffic pass through their port instead. Both end with the sniffer seeing frames that were not originally addressed to it.

## Communication flow: an ARP-assisted capture

```mermaid
sequenceDiagram
    participant Victim as "Lab victim 192.168.56.10"
    participant Attacker as "Lab attacker 192.168.56.20 (sniffer)"
    participant GW as "Lab gateway 192.168.56.1"
    Note over Attacker,Victim: "Positioning"
    Attacker->>Victim: "Forged ARP reply: gateway is at attacker MAC"
    Attacker->>GW: "Forged ARP reply: victim is at attacker MAC"
    Note over Victim,GW: "Traffic now passes the sniffer"
    Victim->>Attacker: "Frame to gateway"
    Attacker->>Attacker: "Capture and log frame"
    Attacker->>GW: "Forward frame"
    GW-->>Attacker: "Reply"
    Attacker->>Attacker: "Capture and log reply"
    Attacker-->>Victim: "Forward reply"
```

The attacker must enable IP forwarding so the victim keeps working (see [[Man-in-the-Middle-Attacks]]). The capture itself is passive; the redirection is what makes it useful on a switch.

## Normal versus abnormal behaviour

Normal sniffing by an administrator is authorized, uses a SPAN port or a host's own interface, and is documented. Abnormal signs:

- A host's NIC in promiscuous mode without a legitimate reason.
- A workstation receiving traffic not addressed to it (revealed by monitoring tools).
- ARP cache changes that redirect traffic through an unexpected host.
- Unexpected SPAN or mirror configuration changes on a switch.

## Attack mechanism

The attacker's sequence:

1. Gain a position where interesting traffic passes the interface (SPAN/TAP if authorized on your own gear, or ARP poisoning/rogue DHCP in a lab).
2. Enable promiscuous mode (capture tools do this automatically with root privileges).
3. Capture traffic with BPF filters to reduce noise.
4. Decode protocols, follow streams, and extract credentials or data from cleartext protocols.
5. Cover tracks by restoring ARP state and disabling forwarding.

## Security weakness and root cause

Ethernet was designed for shared media where seeing all frames was normal. Switches improved privacy by forwarding only to the destination port, but ARP remains unauthenticated (RFC 826), so an attacker can redirect traffic back to their port. The deeper weakness is that many protocols transmit credentials or data in cleartext, so captured frames directly expose secrets.

## Impact

- Confidentiality loss: passwords, session tokens, emails, and files in cleartext protocols.
- Reconnaissance: full visibility of hosts, services, and conversations (see [[Passive-Reconnaissance]]).
- Integrity and authentication attacks: captured cookies enable [[Session-Hijacking]].
- Privacy loss: browsing habits and communications expose user behaviour.
- Compliance failure: unauthorized capture can violate privacy laws and regulations.

## Detection methods

Detecting a passive sniffer is hard because it sends nothing. Practical approaches:

- Nmap's `sniffer-detect` NSE script tests whether a host responds to unusual ARP frames, which can indicate promiscuous mode (lab use only; results are unreliable on modern systems).
- Check switch configuration for unexpected SPAN/mirror sessions.
- Monitor for ARP anomalies and MAC flapping that indicate redirection.
- Endpoint agents that check NIC promiscuous mode.
- Look for hosts sending traffic they should not originate (a sniffer that also forwards).

Lab capture filters (BPF, used by tcpdump):

```bash
# Capture ARP traffic
sudo tcpdump -i eth0 -n arp

# Capture DNS on the lab interface
sudo tcpdump -i eth0 -n 'port 53'

# Capture TCP SYN packets only
sudo tcpdump -i eth0 -n 'tcp[tcpflags] & tcp-syn != 0 and tcp[tcpflags] & tcp-ack == 0'

# Capture HTTP GET/POST requests (ASCII print)
sudo tcpdump -i eth0 -n -A 'tcp port 80 and tcp[((tcp[12:1] & 0xf0) >> 2):4] = 0x47455420'

# Save a capture for later analysis
sudo tcpdump -i eth0 -n -w /tmp/lab-capture.pcap 'port 53 or port 80'
```

BPF (Berkeley Packet Filter) syntax matches bytes in headers; the third filter checks the TCP flags byte, and the fourth looks for the ASCII bytes of "GET " at the start of the TCP payload. Verify complex filters visually in Wireshark, since offsets depend on header options.

Wireshark display filters (applied after capture):

| Purpose | Display filter |
|---|---|
| ARP traffic | `arp` |
| DNS | `dns` |
| HTTP requests | `http.request` |
| TCP SYNs | `tcp.flags.syn == 1 && tcp.flags.ack == 0` |
| A host's IP | `ip.addr == 192.168.56.10` |
| Follow a conversation | right-click, Follow TCP Stream |

## Prevention and mitigation

- Encrypt traffic: TLS for web, secure DNS, VPN/IPsec across untrusted segments. This is the only reliable protection against a sniffer that already sees your frames.
- Use switches, not hubs, and disable unused ports.
- Enable DHCP snooping and Dynamic ARP Inspection to block redirection ([[ARP-Spoofing]]).
- Use 802.1X to control who connects.
- Protect switch management interfaces and audit SPAN configuration.
- Monitor for promiscuous-mode hosts and ARP anomalies.
- Avoid cleartext protocols such as Telnet and FTP (see [[SSH]] and [[SFTP]] for secure alternatives).

## Authorized lab example

Assume an Ubuntu 24.04 lab VM with tcpdump and Wireshark available, and a lab target `192.168.56.10`.

```bash
# 1) Discover lab hosts first (Nmap, private range only)
nmap -sn 192.168.56.0/24

# 2) Capture DNS and HTTP traffic on the lab interface for 30 seconds
sudo timeout 30 tcpdump -i eth0 -n -w /tmp/lab-traffic.pcap 'port 53 or port 80'

# 3) Check whether the NIC went promiscuous
ip link show dev eth0 | grep -i promisc

# 4) Read the capture back
tcpdump -n -r /tmp/lab-traffic.pcap | head -20

# 5) Restore non-promiscuous mode if needed
sudo ip link set dev eth0 promisc off
```

Purpose: step 1 finds lab hosts so you know what to expect. Step 2 uses `timeout 30` to bound the capture and `-w` to write a PCAP file. Step 3 checks interface flags; capture tools set promiscuous mode automatically. Step 4 reads the saved file. Step 5 restores the interface state.

Expected output (illustrative): step 1 lists live lab hosts; step 2 reports "captured N packets"; step 4 shows a packet list with timestamps, IPs, and ports. Errors: "eth0: No such device" means use the correct interface name (`ip link` lists them); "Permission denied" means use `sudo`; "promisc" appearing in step 3 is expected while capturing. Verification: open the PCAP in Wireshark and apply the display filters above to confirm the visible protocols.

## Limitations and misconceptions

- On a switch you normally see only your own traffic; sniffing requires positioning (SPAN, TAP, or poisoning).
- Promiscuous mode does not defeat encryption; HTTPS content remains unreadable.
- Capture files can contain sensitive data; store them securely and delete lab captures when finished.
- tcpdump BPF filters operate at capture time; Wireshark display filters operate after capture. Do not mix the two syntaxes.
- Wireless sniffing has different requirements (monitor mode, channel selection); see Module 4.

## Relationship to the rest of this module

Sniffing supports [[Passive-Reconnaissance]], [[ARP-Spoofing]], [[Man-in-the-Middle-Attacks]], [[DNS-Spoofing]], and [[Session-Hijacking]]. It is also a core defensive skill covered further in Module 3's capture and monitoring notes.

## References

- [IEEE 802.3 standard information](https://standards.ieee.org/ieee/802.3/7058/) — IEEE, current. Accessed 2026-11-23.
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IETF, 1981. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
- [tcpdump man page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump project, current. Accessed 2026-11-23.
- [Nmap Scripting Engine: sniffer-detect](https://nmap.org/nsedoc/scripts/sniffer-detect.html) — Nmap Project, current. Accessed 2026-11-23.
- [MITRE ATT&CK: Network Sniffing (T1040)](https://attack.mitre.org/techniques/T1040/) — MITRE, current. Accessed 2026-11-23.
