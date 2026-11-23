---
title: Tunneling
aliases:
  - Protocol Tunneling
  - Network Encapsulation Abuse
tags:
  - network-security
  - advanced-threats
  - encryption
  - detection
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Tunneling

> [!info]+ Key idea
>
> Tunneling wraps one protocol inside another so traffic can traverse a network that would not otherwise carry it. The same mechanism powers legitimate VPNs and SSH port forwarding, which is why detection must look at context: who opened the tunnel, where it leads, and whether the pattern matches normal behaviour.

> [!note]+ Prerequisites
>
> Read [[TCP]], [[UDP]], [[IP]], [[NAT]], [[DNS]], [[SSH]], and [[TLS]] from the completed networking domain. Read `[[Network-Pivoting]]` and `[[Firewall-Evasion-Fundamentals]]` first. Protocol encapsulation is described in official RFCs; no packet fields are invented here.

---

## 1. Definition and Purpose

A tunnel carries a payload protocol inside the data portion of a carrier protocol. From the carrier network's perspective, the traffic is just an ordinary flow to an ordinary service. From the endpoints' perspective, there is a logical connection between them.

Tunnels exist for legitimate reasons:

- connecting two private networks over a public network, which is what a VPN does;
- giving a remote user secure access to internal services, which is what SSH forwarding and SSL VPNs do;
- transporting a protocol across a network that does not natively support it, such as IPv6 over IPv4;
- protecting traffic with encryption when the original protocol has none.

The same properties make tunnels useful for evasion. If a firewall permits outbound HTTPS, an attacker can carry another protocol inside that flow. If DNS resolution is allowed, data can be encoded in DNS queries, as described in `[[DNS-Tunneling]]`.

> [!important+] A tunnel is not automatically a covert channel
>
> A tunnel changes the carrier of a protocol, but the tunnel itself may be obvious in flow records: a long-lived encrypted session to a fixed destination. A covert channel tries to hide the existence of the communication. That distinction is developed in `[[Covert-Channels]]`.

---

## 2. Layering and Encapsulation

Encapsulation means placing one protocol's data unit inside another's payload. The outer protocol supplies addressing and delivery across the intervening network; the inner protocol is reconstructed at the far end.

| Tunnel type | Carrier | Typical port or protocol | Inner traffic | Specification |
|---|---|---|---|---|
| SSH local or dynamic forwarding | SSH over TCP | 22 | TCP connections | RFC 4254 |
| IPsec tunnel mode | IP | IP protocol 50 (ESP) or UDP 4500 with NAT-T | IP packets | RFC 4301 and related RFCs |
| WireGuard | UDP | 51820 by default | IP packets | WireGuard protocol specification |
| OpenVPN | UDP or TCP | 1194 by default | IP packets or TCP streams | OpenVPN documentation |
| TLS-based VPN | TLS over TCP | 443 | IP packets or application traffic | Vendor specifications |
| DNS tunnel | DNS queries and responses | UDP/TCP 53 | Encoded data | RFC 1034 and RFC 1035 |
| HTTP tunnel | HTTP requests and responses | TCP 80 or 443 | Arbitrary bytes in headers or bodies | RFC 9112 |

Encapsulation adds overhead. Each layer adds headers, so the effective maximum transmission unit shrinks. If the inner packets are not sized correctly, fragmentation occurs, which affects performance and can create detection opportunities. See `[[Fragmentation-Based-Attacks]]` for the related attack surface.

### 2.1 Encapsulation structure

```text
Outer IP header | Outer TCP/UDP header | Tunnel header | Encrypted inner packet | Trailer
```

The outer headers are what intermediate devices see. The inner packet is visible only at the tunnel endpoints. That is the source of both the privacy benefit and the detection challenge.

---

## 3. Common Tunnel Types

### 3.1 SSH tunnels

SSH defines port forwarding in RFC 4254. Local forwarding listens on the client and sends connections through the SSH server to a destination; remote forwarding listens on the server and sends connections back through the client; dynamic forwarding creates a SOCKS proxy.

SSH tunnels are encrypted and authenticated, so a passive observer cannot read the inner traffic. Signatures of SSH tunneling include long-lived sessions, large data transfer on a session that appears to have no interactive shell, and SSH traffic between hosts that do not normally administer each other.

### 3.2 VPN tunnels

A VPN creates a logical network link over a public network.

- IPsec in tunnel mode encrypts whole IP packets and provides authentication and integrity. It uses ESP (IP protocol 50) or UDP port 4500 when network address translation is involved. RFC 4301 describes the architecture.
- WireGuard is a modern VPN using a small codebase and Noise-based key exchange. It runs over UDP.
- OpenVPN can run over UDP or TCP and uses [[TLS]] for authentication and key exchange.
- TLS-based VPNs from vendors often use TCP 443 so traffic resembles HTTPS.

VPN detection depends on the type. IPsec and WireGuard have recognisable protocol signatures; a TLS-based VPN on port 443 can be separated from ordinary web traffic only by fingerprinting and behaviour.

### 3.3 DNS tunnels

DNS tunneling encodes data in query names and responses. It is slow but widely available because DNS is rarely blocked. It deserves its own note, `[[DNS-Tunneling]]`.

### 3.4 HTTP and TLS tunnels

Tools can carry arbitrary traffic inside HTTP requests or WebSocket connections, effectively turning an allowed web service into a relay. Because the traffic uses valid HTTPS, the only reliable signals are destination reputation, session duration, volume, and TLS fingerprint. This connects directly to `[[Firewall-Evasion-Fundamentals]]`.

---

## 4. Normal and Abnormal Behaviour

Normal behaviour:

- a corporate VPN client connects to a known gateway and authenticates with a managed certificate;
- an administrator uses SSH forwarding to reach a specific internal service from a known management host;
- backups and replication use defined tunnels between known endpoints;
- a TLS session to a known service has normal duration and volume.

Abnormal behaviour:

- a workstation opens a long-lived encrypted session to an unknown destination;
- an SSH session carries far more data than an interactive shell would;
- a host listens on a local port and forwards traffic to an internal network;
- a TLS session with a fingerprint unlike the browsers normally used on that host;
- traffic to a new VPN-like UDP port, such as 51820, from a host that has no VPN client installed;
- a DNS resolver sees a domain with unusually long, random-looking labels.

---

## 5. Prerequisites, Root Cause, and Impact

Prerequisites are a client and server that support the tunnel, network reach to the carrier service, and permission to create the tunnel on at least one endpoint.

Root cause is an allow-list that permits a protocol based on its outer appearance without inspecting what it carries. A firewall that allows outbound TCP 443 cannot tell an HTTPS web request from a tunnel carrying SSH inside TLS unless it performs deeper inspection.

Impact:

- bypass of network segmentation and egress controls;
- access to internal services from outside the network;
- concealment of command and control, exfiltration, and lateral traffic;
- difficulty of investigation, because the carrier protocol is legitimate and often encrypted.

---

## 6. Detection

### 6.1 Wireshark and TShark

```text
ssh
udp.port == 51820
ip.proto == 50 || udp.port == 4500
tls.handshake.extensions_server_name
dns.qry.name
```

These filters inventory the main tunnel types. The last two show destinations that can carry hidden traffic.

```bash
# Purpose: list long SSH sessions from a lab capture.
tshark -r lab-capture.pcapng -Y 'ssh' \
  -T fields -e tcp.stream -e ip.src -e ip.dst -e frame.time_relative \
  | sort -u | head -40
```

This requires only read access to your own capture. Long streams with many packets are candidates for forwarding rather than interactive use. Correlate with endpoint process information to confirm.

### 6.2 Zeek

Zeek records SSH sessions in `ssh.log` and TLS sessions in `ssl.log`. A script that flags SSH between workstation addresses illustrates the idea.

```zeek
@load base/protocols/ssh

event ssh_capabilities(c: connection, algorithm: string, direction: string)
{
    if ( c$id$orig_h in 192.168.56.0/24 &&
         c$id$resp_h in 192.168.56.0/24 )
    {
        NOTICE([$note=Notice::ACTION_NOTE,
                $msg=fmt("Internal SSH session %s -> %s", c$id$orig_h, c$id$resp_h),
                $conn=c]);
    }
}
```

The exact event signature varies by Zeek version; verify against the installed documentation. The logic is to flag internal SSH where it is not expected.

### 6.3 Suricata

```suricata
alert ssh any any -> $HOME_NET any (msg:"LAB SSH session between internal hosts"; sid:1001501; rev:1;)
alert udp any any -> any 51820 (msg:"LAB WireGuard-like UDP traffic"; sid:1001502; rev:1;)
```

The first rule flags internal SSH. The second flags the default WireGuard UDP port; a tuned deployment should also fingerprint the protocol rather than relying only on the port. Validate with `suricata -T` and a lab capture.

### 6.4 Behavioural detection

- Compare session duration and byte counts against a baseline for each destination.
- Fingerprint TLS clients with JA3 or JA4 and flag fingerprints that do not match the host's role. See `[[Command-and-Control-Traffic]]`.
- Correlate a forwarded connection on one interface with an encrypted session on another.
- Alert when a host begins using a new tunnel protocol or a new destination port.

---

## 7. Prevention and Mitigation

1. Apply egress filtering with a default-deny posture, allowing only approved destinations and protocols.
2. Inspect permitted protocols deeply where possible: TLS termination, application control, and DNS monitoring.
3. Restrict SSH between workstations and require it to originate from management hosts.
4. Inventory VPN clients and permit only managed gateways.
5. Use certificate-based authentication and MFA for VPN and SSH access. See `11-Identity-and-Access-Management/` (path text).
6. Build baselines of session duration, volume, and destinations for each host group. See `[[Traffic-Baselines]]` in the planned `03-Network-Defenses/` module.
7. Monitor DNS for tunnelling patterns, described in `[[DNS-Tunneling]]`.
8. Segment networks so a tunnel into one zone cannot reach all others.
9. Control local administrative privileges to make tunnel creation harder.
10. Alert on the behavioural patterns in section 6 and tune with real lab baselines.

---

## 8. Safe Lab Example

Assumed versions: Ubuntu 24.04 client and pivot, Windows 11 23H2 management VM, Zeek 6.x, Suricata 7.x, Wireshark 4.x. Networks `192.168.56.0/24` and `10.0.0.0/24`, host-only.

1. Snapshot all VMs and verify isolation.
2. Establish a baseline of normal traffic without tunnels.
3. Create an SSH local forwarding session from the outer client to a lab service on the inner network. Keep the session open and transfer a small harmless file through it.
4. Capture both the outer SSH session and the inner connection. Run the TShark command in section 6.1 and confirm the long SSH stream.
5. Load the Zeek script and Suricata rule, replay the capture, and confirm an alert.
6. Configure a lab WireGuard tunnel between two VMs using keys you generate, capture the handshake and data, and confirm the UDP signature.
7. Apply an egress rule on the outer client that blocks the pivot address, repeat the forwarding attempt, and record the failure. Restore the rule afterwards.
8. Clean up: stop the tunnels, remove keys and rules, restore snapshots, and delete captures.

> [!warning]+ Firewall and tunnel changes
>
> Tunnel configuration and firewall changes can interrupt connectivity. Record rollback commands before making changes and keep console access. Never connect a lab tunnel to an external service or a network you do not own.

---

## 9. Limitations

- Encrypted tunnels hide payload content, so content-based signatures will not work.
- Legitimate VPNs and SSH forwarding produce the same technical patterns as malicious ones; identity and change records decide.
- Port-based detection fails when a tunnel uses a nonstandard port or a permitted protocol such as HTTPS.
- Flow baselines require sufficient retention and consistent host naming to be useful.
- Deep inspection of TLS has privacy and performance implications and must be governed carefully.

---

## References

- [RFC 4254: The Secure Shell (SSH) Connection Protocol](https://www.rfc-editor.org/rfc/rfc4254) — IETF, January 2006. Accessed 2026-11-23.
- [RFC 4301: Security Architecture for the Internet Protocol](https://www.rfc-editor.org/rfc/rfc4301) — IETF, December 2005. Accessed 2026-11-23.
- [RFC 1034: Domain Names - Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034) — IETF, November 1987. Accessed 2026-11-23.
- [WireGuard protocol documentation](https://www.wireguard.com/protocol/) — WireGuard project, current. Accessed 2026-11-23.
- [OpenVPN documentation](https://openvpn.net/community-resources/) — OpenVPN, current. Accessed 2026-11-23.
- [MITRE ATT&CK, Protocol Tunneling, T1572](https://attack.mitre.org/techniques/T1572/) — MITRE, current. Accessed 2026-11-23.
- [Zeek Documentation](https://docs.zeek.org/en/master/) — Zeek, current. Accessed 2026-11-23.
- [Suricata User Guide](https://docs.suricata.io/en/latest/) — Suricata, current. Accessed 2026-11-23.
