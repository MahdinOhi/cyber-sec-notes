---
title: Network Pivoting
aliases:
  - Pivot Host
  - Routing Through a Compromised Host
tags:
  - network-security
  - advanced-threats
  - tunneling
  - detection
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Pivoting

> [!info]+ Key idea
>
> Pivoting uses a compromised host as a stepping stone to reach networks that are otherwise unreachable. The host becomes a relay, a proxy, or a router for traffic from the attacker. Detection looks for a host that suddenly carries traffic between networks it never connected before.

> [!note]+ Prerequisites
>
> Read `[[Lateral-Movement]]`, `[[Tunneling]]`, and [[SSH]] from the completed networking domain. [[TCP]], [[IP]], and [[NAT]] are used throughout. All pivot examples use isolated VMs and lab-only addresses.

---

## 1. What a Pivot Is

A pivot is a host that an attacker controls and uses as an access point into another network. The classic pattern is a compromised machine with two network interfaces: one facing the attacker's network and one facing an internal segment. By routing or proxying through that machine, the attacker can reach internal services from outside.

Pivoting is closely related to lateral movement but not identical.

- Lateral movement answers "which other hosts can I compromise?" It is about spreading.
- Pivoting answers "how do I reach a network I cannot route to?" It is about connectivity.

An attacker usually does both: move to a host, then pivot through it to reach the next segment.

A jump host is the legitimate counterpart. Administrators use a hardened jump host to reach systems in a protected network. The technology is the same; the difference is authorisation and control.

---

## 2. How Pivoting Works at the Network Layer

Pivoting exploits a host's ability to forward traffic. Three mechanisms are common.

1. Port forwarding. A connection to a port on the pivot is translated and sent to a destination reachable only from the pivot. [[SSH]] local forwarding (`-L`) and remote forwarding (`-R`) are standard examples, defined in RFC 4254.
2. Proxying. The pivot runs a proxy service, such as a SOCKS proxy created with SSH dynamic forwarding (`-D`). Clients connect to the proxy and ask it to open connections on their behalf. The proxy sees the destination and relays bytes.
3. Routing. The pivot is configured to forward IP packets between interfaces, effectively acting as a router. This is sometimes combined with network address translation so return traffic comes back to the pivot.

Each mechanism leaves different evidence. Port forwarding shows a listening socket and paired connections. Proxying shows many destinations reached from one host. Routing shows packets with the pivot as the next hop.

### 2.1 Pivot path diagram

```mermaid
flowchart LR
    A["Attacker lab VM 192.168.56.20"] -->|"SSH to pivot host"| P["Compromised pivot 192.168.56.25 and 10.0.0.25"]
    P -->|"Forwarded or SOCKS traffic"| S1["Internal server 10.0.0.30"]
    P -->|"Forwarded or SOCKS traffic"| S2["Internal server 10.0.0.31"]
    P -->|"Second hop through another pivot"| Q["Second pivot 10.0.0.40"]
    Q -->|"Reach isolated segment"| S3["Isolated host 172.16.0.10"]
```

The diagram shows a double pivot. The attacker reaches the first pivot on `192.168.56.0/24`. That pivot has an interface on `10.0.0.0/24`, so it can reach internal servers. A second pivot on `10.0.0.0/24` has access to `172.16.0.0/16`, extending the path again. Each hop is a legitimate host doing something it is technically capable of doing; the anomaly is the new traffic pattern.

---

## 3. Common Pivot Techniques

### 3.1 SSH local and dynamic forwarding

SSH local forwarding maps a local port to a remote destination through the SSH server. Dynamic forwarding creates a SOCKS proxy on the client side. In a lab, these are legitimate features used for secure access; in the wrong hands they turn a host into a relay.

```bash
# Purpose: create a lab SSH dynamic proxy through a pivot host.
ssh -N -D 1080 labuser@192.168.56.25
```

`-N` means no remote command is executed, and `-D 1080` opens a local SOCKS proxy on port 1080. The session must stay open. Expected result is a listening socket on the local machine; connections sent to that socket emerge from the pivot host. Requires the lab account `labuser` and key or password authentication on the lab pivot. Do not expose this proxy outside the lab.

### 3.2 Remote forwarding

Remote forwarding maps a port on the SSH server back to a service reachable from the SSH client. It can expose an internal service to the attacker's side of the network.

```bash
# Purpose: expose a lab internal service through the pivot, in the lab only.
ssh -N -R 127.0.0.1:8080:10.0.0.30:80 labuser@192.168.56.25
```

Traffic arriving at port 8080 on the pivot is forwarded to `10.0.0.30:80` through the client. This inverts the usual direction and can bypass inbound firewall rules, because the connection is initiated from inside. Verify all addresses are lab-only.

### 3.3 Proxy and relay tools

Penetration testing frameworks commonly provide a route command that tells a compromised agent to forward traffic through itself. Conceptually this is the same as a SOCKS proxy: the attacker sends a request to the agent, and the agent initiates the connection from its own network position. The defensive signal is unchanged: one host begins connecting to many destinations on behalf of another.

### 3.4 Routing through a host

If the attacker configures IP forwarding on the pivot and adjusts routing tables, the pivot becomes a router. This is powerful but leaves stronger evidence: routing table changes, forwarding enabled in the kernel, and packets with the pivot as the next hop.

---

## 4. Normal and Abnormal Behaviour

Normal behaviour:

- a designated jump host is the only system allowed to connect to a protected segment;
- a VPN concentrator or bastion host terminates remote sessions for administrative access;
- a host with two interfaces routes traffic as part of its intended role, such as a firewall;
- administrative sessions are logged and originate from known management addresses.

Abnormal behaviour:

- an ordinary workstation starts listening on a new high port;
- a host begins connecting to many internal hosts on administrative ports;
- traffic to an internal subnet appears to originate from a host that has no legitimate reason to reach it;
- a long-lived encrypted session from a workstation to an external address, with sustained bidirectional data;
- routing table or IP forwarding changes on a host that is not a router;
- SSH sessions with no interactive shell, often a sign of `-N` forwarding.

---

## 5. Prerequisites, Root Cause, and Impact

Prerequisites:

- a foothold on a host with connectivity to more than one network;
- permission to create listeners, proxies, or routing changes on that host;
- a client on the attacker side that can reach the pivot.

Root causes include flat networks, missing egress controls, excessive local privileges, and the absence of host-level controls on forwarding. Many operating systems allow a user with sufficient privileges to enable forwarding or create a listener.

Impact:

- access to otherwise isolated networks;
- bypass of perimeter firewall rules that only filter north-south traffic;
- the ability to scan and attack internal systems from a trusted source address;
- persistence of access through a chain of pivots that is hard to unravel.

---

## 6. Detection

### 6.1 Flow analysis

Flow records are the best source for pivot detection at scale. Look for:

- a host that begins communicating with a new network;
- one host acting as a conduit between two distinct security zones;
- many connections from one source to many destinations in a short time;
- long-lived, low-volume bidirectional sessions.

### 6.2 Wireshark and TShark

```text
tcp.port == 1080
tcp.port == 22 && tcp.length > 100
ip.addr == 192.168.56.25 && ip.addr != 192.168.56.20
```

The first filter finds SOCKS proxy traffic. The second highlights SSH sessions carrying data. The third shows traffic involving the pivot other than the expected management client.

```bash
# Purpose: list distinct destinations contacted through a lab pivot.
tshark -r lab-capture.pcapng -Y 'ip.src == 192.168.56.25 && tcp.flags.syn == 1' \
  -T fields -e ip.dst -e tcp.dstport | sort -u
```

This requires read access to your own capture. A large set of destinations from a host that normally contacts only a few is the pivot signal. If the pivot is encrypted from the attacker side, you will see the SSH session on one interface and the forwarded connections on the other; correlating both is the proof.

### 6.3 Zeek

```zeek
@load base/protocols/conn

event new_connection(c: connection)
{
    if ( c$id$orig_h == 192.168.56.25 &&
         c$id$resp_h in 10.0.0.0/24 &&
         c$id$resp_h != 10.0.0.25 )
    {
        NOTICE([$note=Notice::ACTION_NOTE,
                $msg=fmt("Pivot candidate contacts internal host %s", c$id$resp_h),
                $conn=c]);
    }
}
```

The script flags new connections from the lab pivot to internal hosts. Verify the subnet syntax against your Zeek version. In production you would also check that the host is not an approved jump host and that the destination is not on its normal list.

### 6.4 Suricata

```suricata
alert tcp 192.168.56.25 any -> 10.0.0.0/24 any (msg:"LAB Pivot host reaching internal segment"; flow:to_server; sid:1001401; rev:1;)
alert tcp any any -> 192.168.56.25 1080 (msg:"LAB SOCKS proxy port on pivot"; flow:to_server; sid:1001402; rev:1;)
```

The first rule flags any new connection from the pivot into the internal segment. The second detects a listener on the common SOCKS port. Tune with a baseline; validate with `suricata -T` and a PCAP replay.

### 6.5 Host-level checks

- List listening sockets with `ss -tulpn` on Linux or `Get-NetTCPConnection -State Listen` in PowerShell, and compare with an inventory.
- Check `sysctl net.ipv4.ip_forward` on Linux; it should be 0 unless the host is a router.
- Inspect routing tables for unexpected changes.
- On Windows, check for unexpected port proxy rules with `netsh interface portproxy show all`.

---

## 7. Prevention and Mitigation

1. Segment networks so a single compromised host does not have interfaces on multiple trust zones. See `[[Network-Segmentation]]` and `[[Internal-Network-Segmentation]]` in the planned `03-Network-Defenses/` module.
2. Use a designated, hardened jump host for administrative access and monitor it heavily.
3. Apply egress filtering so internal hosts cannot initiate arbitrary connections outside their zone.
4. Disable IP forwarding on hosts that are not routers, and monitor for changes.
5. Restrict who can create local listeners or install proxy software, using application control where possible.
6. Block unnecessary SSH access between workstations; allow only management networks.
7. Deploy host firewalls that limit listening ports to known services.
8. Centralise flow logs and build host-to-host relationship baselines.
9. Alert on the flow and host patterns in section 6.
10. Remove local administrator privileges from ordinary users to make pivot setup harder.

---

## 8. Safe Lab Example

Assumed versions: Ubuntu 24.04 pivot and internal servers, Windows 11 23H2 attacker client, Zeek 6.x, Suricata 7.x, TShark 4.x. Networks: `192.168.56.0/24` (outer) and `10.0.0.0/24` (inner), host-only, no bridge to production.

1. Snapshot every VM and confirm the two lab networks are isolated.
2. Build a baseline: capture normal traffic between the outer client and the pivot, with no forwarding.
3. Create an SSH dynamic forwarding session from the outer client to the pivot using the lab account. Keep the session open.
4. From the outer client, connect to an internal lab server through the proxy. Confirm the server sees the pivot's address as the source.
5. Capture both legs and run the TShark command in section 6.2. Confirm the destination set expands beyond the baseline.
6. Load the Zeek script and Suricata rules and confirm notices and alerts.
7. Enable a firewall rule on the pivot blocking traffic to the internal segment except from the designated management host. Confirm the proxied connection fails, then restore the rule.
8. Clean up: close the SSH session, remove the firewall change, restore snapshots, and delete captures.

> [!warning]+ Routing and firewall changes
>
> Enabling forwarding or changing firewall rules can disrupt connectivity for every VM using the lab network. Record the original settings, prepare a rollback command, and keep console access to the pivot. Never point a pivot at a network you do not own.

---

## 9. Limitations

- Encrypted pivots hide payload content; detection depends on flow patterns and both-side correlation.
- A legitimate jump host produces similar traffic, so baselines and change records are essential.
- If the attacker uses a permitted protocol such as HTTPS, port-based rules will not help.
- Single-hop pivots that only reach one destination may not cross volume thresholds.
- Host-level checks require administrative access and reliable inventory data.

---

## References

- [RFC 4254: The Secure Shell (SSH) Connection Protocol](https://www.rfc-editor.org/rfc/rfc4254) — IETF, January 2006. Accessed 2026-11-23.
- [MITRE ATT&CK, Proxy, T1090](https://attack.mitre.org/techniques/T1090/) — MITRE, current. Accessed 2026-11-23.
- [MITRE ATT&CK, Protocol Tunneling, T1572](https://attack.mitre.org/techniques/T1572/) — MITRE, current. Accessed 2026-11-23.
- [Cisco, Network Segmentation and Segmentation design guidance](https://www.cisco.com/c/en/us/about/security-center/network-security-architecture.html) — Cisco, current. Accessed 2026-11-23.
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, 2009. Accessed 2026-11-23.
- [Zeek Documentation](https://docs.zeek.org/en/master/) — Zeek, current. Accessed 2026-11-23.
- [Suricata User Guide](https://docs.suricata.io/en/latest/) — Suricata, current. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
