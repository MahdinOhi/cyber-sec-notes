---
title: Stateful Inspection
aliases:
  - Stateful Firewall Inspection
  - Connection Tracking
tags:
  - network-security
  - firewalls
  - state
  - tcp
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Stateful Inspection

> [!info]+ Key idea
>
> Stateful inspection tracks the state of each connection and uses that state to decide what to do with a packet. Instead of writing rules for every reply packet, you allow a new connection once; the firewall then recognises its packets and lets them through automatically.

## Why state matters

A pure packet filter treats every packet in isolation. To allow a user to browse a website, you must permit the outbound request and also permit the inbound reply, which means allowing traffic from remote ports back to your high-numbered source ports. That is inconvenient and risky, because an attacker can send packets that look like replies.

Stateful inspection solves this by remembering connections. When a packet starts a new connection and matches an allow rule, the firewall creates an entry in its state table (also called a connection table). Subsequent packets belonging to that connection are matched against the entry and allowed without being checked against the whole rule set. A packet that claims to be a reply but has no matching state entry is dropped.

The result is a much smaller and safer rule set: you write rules for connections, not for packets. NIST SP 800-41 Rev. 1 describes stateful inspection as a significant improvement over static packet filtering because it considers the context of packets within a session.

## The state table

A state table entry records enough information to identify a connection. A simplified entry looks like this:

| Field | Example | Purpose |
|---|---|---|
| Protocol | TCP | Matches the IP protocol |
| Source address | `10.0.0.50` | Internal client |
| Source port | `51234` | Ephemeral client port |
| Destination address | `203.0.113.10` | External server |
| Destination port | `443` | Service port |
| Connection state | ESTABLISHED | Current TCP state |
| Timeout | 3600 s | When the entry expires |

For TCP, the firewall follows the connection state machine. For UDP, which is connectionless, the firewall uses a timeout-based approximation: an outbound UDP packet creates a state entry, and replies matching the addresses and ports are allowed until the timer expires. ICMP is handled similarly with request/reply matching.

The entry is bidirectional. The firewall expects replies in the reverse direction with swapped addresses and ports. This is why an attacker cannot simply send a packet with a source address of a trusted server; without a matching state entry, it is dropped.

## States and their meaning

Linux netfilter, used by iptables and nftables, defines several connection states:

- NEW: the packet starts a new connection, such as a TCP SYN. It must match an allow rule to create a state entry.
- ESTABLISHED: the packet belongs to an existing connection. It is normally allowed automatically.
- RELATED: the packet belongs to a connection related to an existing one, such as an ICMP error generated in response to a session, or an FTP data channel.
- INVALID: the packet does not belong to any known connection and is malformed or unexpected. It should be dropped.
- UNTRACKED: the packet is deliberately excluded from tracking, used in specific configurations such as certain NAT setups.

Other vendors use different names but the same idea. pfSense and Cisco ASA use states such as new, established, and invalid with similar semantics.

## How a TCP connection progresses through a stateful firewall

```mermaid
sequenceDiagram
    participant C as Client 10.0.0.50
    participant F as Stateful firewall
    participant S as Server 203.0.113.10
    C->>F: SYN to server port 443
    F->>F: State lookup: none, rule check NEW
    F->>S: SYN forwarded, create state SYN_SENT
    S->>F: SYN-ACK
    F->>F: State lookup: matches SYN_SENT
    F->>C: SYN-ACK forwarded, state ESTABLISHED
    C->>F: ACK
    F->>F: State lookup: matches ESTABLISHED
    F->>S: ACK forwarded
    Note over F,S: Data flows under ESTABLISHED state
    C->>F: FIN
    F->>F: State moves to closing
    F->>S: FIN forwarded
    S->>F: FIN-ACK, then ACK
    F->>F: State entry removed after timeout
```

The diagram shows why stateful filtering is both convenient and potent. The SYN is checked against the rules. Once permitted, the SYN-ACK, ACK, and data packets are handled by the state entry. When the connection closes, the entry is removed after a short timeout.

Two practical consequences follow. First, a stateful firewall drops unsolicited inbound SYN packets because there is no state entry, which is the main security benefit. Second, if the state table is full or the return path bypasses the firewall, legitimate traffic can be dropped, which is the main operational risk.

## Configuring stateful inspection

### nftables

```bash
# Purpose: stateful policy on a lab firewall (Ubuntu 24.04, nftables 1.0.x)
sudo nft add table inet filter
sudo nft add chain inet filter input '{ type filter hook input priority 0; policy drop; }'
sudo nft add chain inet filter forward '{ type filter hook forward priority 0; policy drop; }'
sudo nft add rule inet filter input ct state established,related accept
sudo nft add rule inet filter input ct state invalid drop
sudo nft add rule inet filter input iif lo accept
sudo nft add rule inet filter input tcp dport 22 ct state new accept
sudo nft add rule inet filter forward ct state established,related accept
sudo nft add rule inet filter forward ip saddr 10.0.0.0/24 tcp dport 443 ct state new accept
```

The expression `ct state established,related accept` is the core of stateful behaviour. The `ct state invalid drop` rule discards malformed or unexpected packets early. New SSH connections are permitted by an explicit rule; everything else to the firewall is dropped. The forward chain allows internal users to reach HTTPS and permits the replies automatically.

To observe the states:

```bash
# Purpose: inspect tracked connections and ruleset (Ubuntu 24.04)
sudo nft list ruleset
sudo conntrack -L | head -20
```

`conntrack -L` lists live connection entries; install the `conntrack` package if needed. Each line shows protocol, source, destination, and state. After a test connection you should see an ESTABLISHED entry.

> [!warning]+ Access-affecting rule set
>
> Default-drop policies with state rules can break your own session if the established rule is missing or placed after a drop. Keep console access, snapshot the VM, and roll back with `sudo nft delete table inet filter`. Never place a broad `drop` rule above the established/related accept.

### iptables

```bash
# Purpose: stateful policy with iptables conntrack (Ubuntu 24.04)
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -m conntrack --ctstate INVALID -j DROP
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -j ACCEPT
sudo iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A FORWARD -s 10.0.0.0/24 -p tcp --dport 443 -m conntrack --ctstate NEW -j ACCEPT
```

The module `-m conntrack --ctstate` supplies state matching. Older examples use `-m state --state`; that form is deprecated but still seen. Verify with `sudo iptables -L -n -v` and `sudo conntrack -L`. Save with `iptables-save` and roll back by restoring the saved file or flushing with care.

### pfSense

pfSense is stateful by default. Every rule that passes traffic creates a state entry, and return traffic is allowed automatically. You can see states under Diagnostics > State Table, and tune state timeouts and the maximum number of states in system settings. Because pfSense is stateful, a rule set that explicitly allows return traffic is unnecessary and can even create security gaps.

### Windows Defender Firewall

Windows Defender Firewall is stateful: allowed outbound connections automatically permit their inbound replies. A PowerShell rule permitting outbound HTTPS needs no matching inbound rule:

```powershell
# Purpose: allow outbound HTTPS with stateful return traffic (Windows 11 23H2)
New-NetFirewallRule -DisplayName "Lab Outbound HTTPS" `
  -Direction Outbound -Protocol TCP -RemotePort 443 -Action Allow
Get-NetFirewallRule -DisplayName "Lab Outbound HTTPS" | Select-Object DisplayName,Enabled,Direction,Action
```

The stateful behaviour is implicit; there is no flag to toggle in this command. Rollback: `Remove-NetFirewallRule -DisplayName "Lab Outbound HTTPS"`.

## Stateful packet processing internals

At a deeper level, the firewall performs these steps for each packet:

1. Validate the packet and compute a connection identifier from the five-tuple (protocol, source address, source port, destination address, destination port).
2. Look up the identifier in the state table.
3. If found and the state allows the packet, skip rule evaluation and forward.
4. If not found, evaluate rules in order. A matching allow rule for a NEW packet creates a state entry.
5. If no rule matches, apply the default action, normally drop.
6. Update state on TCP flag changes and reset timers on activity.

Performance depends on state-table lookup speed and size. Enterprise firewalls use hash tables and may offload established flows to hardware so that only new connections consume CPU. This is why throughput for established traffic is often much higher than for new-connection rates.

## State exhaustion attacks

Because state is stored in memory, an attacker can try to fill the table. A SYN flood (see [[SYN-Flood]] in Network Attacks) sends many SYN packets that create half-open state entries without completing the handshake. When the table is full, legitimate users cannot create new connections.

Attack details:

- Prerequisite: the attacker can send many packets to the firewall or protected server.
- Mechanism: each SYN creates a state entry that waits for a handshake that never comes.
- Impact: denial of service for new connections; existing connections may continue.
- Detection: a rapidly growing state count, a high ratio of SYN_SENT entries, and alerts from IDS rules.
- Mitigation: SYN cookies, rate limiting new connections, shorter timeouts for half-open states, state-table limits per source, and upstream filtering with DDoS protection. [[DDoS-Mitigation]] in Network Attacks covers the broader strategy.

Configuration example on Linux to reduce timeout for unresponded SYNs:

```bash
# Purpose: shorten half-open state timeout in the lab (Ubuntu 24.04)
sudo sysctl -w net.netfilter.nf_conntrack_tcp_timeout_syn_sent=30
```

Lower values free state entries faster but can break clients on slow links. Test before relying on it.

## Failure scenarios and trade-offs

- Asymmetric routing. If the reply leaves through a different device that has no state entry, the stateful firewall drops it. Ensure both directions cross the same firewall, or use state synchronization between peers.
- Failover. A standby firewall without shared state drops existing sessions after failover. Use state sync or accept reconnection.
- Timeout tuning. Too long leaves stale entries; too short breaks idle connections such as SSH sessions or database pools.
- NAT interaction. Translation changes the tuple stored in the state table; the order of NAT and state lookup matters and is covered in [[NAT-and-Firewall-Interaction]].
- Encrypted traffic. State tells you a connection exists, not what it contains; application-layer controls are still needed.

## Comparison with stateless filtering

| Aspect | Stateful | Stateless |
|---|---|---|
| Reply traffic | Automatic | Must be allowed explicitly |
| Memory use | Higher | None |
| Resistance to spoofed replies | High | Low |
| Rule set size | Smaller | Larger |
| Failure modes | State exhaustion, asymmetric routing | Misordered rules, broad reply rules |

[[Stateless-Filtering]] explains when the stateless approach is still useful.

## Verification checklist

1. Confirm a new connection from an allowed source creates a state entry.
2. Confirm replies are allowed without an explicit rule.
3. Send an unsolicited inbound packet and confirm it is dropped with no state entry.
4. Inspect the state table before and after a test connection.
5. Test behaviour when the return path is altered, to understand asymmetric routing risk.
6. Confirm that the established/related rule is above any broad drop rule.

## References

- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, September 2009. Accessed 2026-11-23.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, September 1981. Accessed 2026-11-23.
- [nftables Wiki: Connection Tracking](https://wiki.nftables.org/wiki-nftables/index.php/Quick_start/nftables_examples) — nftables project, current. Accessed 2026-11-23.
- [iptables Manual](https://www.man7.org/linux/man-pages/man8/iptables.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [pfSense Documentation: State Table](https://docs.netgate.com/pfsense/en/latest/diagnostics/statetable/view.html) — Netgate, current. Accessed 2026-11-23.
- [Microsoft Learn: New-NetFirewallRule](https://learn.microsoft.com/en-us/powershell/module/netsecurity/new-netfirewallrule) — Microsoft, current. Accessed 2026-11-23.
