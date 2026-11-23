---
title: Firewall Evasion Fundamentals
aliases:
  - Bypassing Firewall Rules
  - Firewall Rule Logic Gaps
tags:
  - network-security
  - advanced-threats
  - firewalls
  - detection
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Firewall Evasion Fundamentals

> [!info]+ Key idea
>
> Firewall evasion exploits what a firewall allows rather than what it blocks. If outbound HTTPS is permitted to any destination, a tunnel over HTTPS passes. If a rule is shadowed by a broader rule above it, the intended restriction never applies. Reading rules the way the engine reads them is the core defensive skill.

> [!note]+ Prerequisites
>
> Read `[[Tunneling]]`, `[[Network-Evasion-Techniques]]`, [[TCP]], [[UDP]], and [[NAT]] from the completed networking domain. Firewall implementation details belong to the planned `03-Network-Defenses/` module: `[[Firewall-Rules]]`, `[[Firewall-Rule-Ordering]]`, and `[[Default-Deny-Policies]]`. All rule changes are made in an isolated lab with documented rollback.

---

## 1. How a Firewall Makes Decisions

A firewall evaluates traffic against an ordered set of rules. Each rule matches a subset of packets, such as source address, destination address, protocol, and port. The first matching rule decides the action: accept, drop, or reject. If no rule matches, a default policy applies.

Two models exist.

- Default allow: everything is permitted unless a rule denies it. This is easy to deploy but unsafe, because any forgotten path remains open.
- Default deny: nothing is permitted unless a rule allows it. This is safer but requires a complete inventory of legitimate traffic.

Most modern firewalls are stateful. They track connections and automatically permit return traffic for established sessions. This simplifies rules but means that an attacker who can initiate an allowed connection can often carry data in both directions.

> [!important]+ Rule order is logic
>
> A rule low in the list may never be reached because an earlier rule matches the same traffic. This is called a shadowed rule. When a restriction appears not to work, read the rules from top to bottom before suspecting the software.

---

## 2. Evasion Through Allowed Ports

The simplest evasion is to use a port the firewall already permits.

| Allowed service | Attacker use | Defensive response |
|---|---|---|
| HTTPS, TCP 443 | Tunnel arbitrary traffic over TLS | Restrict destinations, inspect metadata, endpoint controls |
| DNS, UDP/TCP 53 | Encode data in queries, see `[[DNS-Tunneling]]` | Force internal resolver, log queries |
| SSH, TCP 22 | Port forwarding and SOCKS proxy, see `[[Network-Pivoting]]` | Restrict source hosts, monitor sessions |
| SMTP, TCP 25 or 587 | Send data as an attachment | Restrict to mail servers, DLP |
| HTTP proxy, TCP 8080 | Proxy arbitrary connections | Authenticate users, log destinations |
| Generic high ports | Run a service on an allowed port | Protocol detection instead of port matching |

A firewall that allows outbound TCP 443 to any address is, from an exfiltration perspective, very permissive. Detecting abuse requires looking beyond the port: destination reputation, session duration, volume, TLS fingerprint, and endpoint process identity.

---

## 3. Tunneling Over Permitted Protocols

When only a few protocols are allowed, an attacker encapsulates the desired traffic inside one of them. The carrier appears legitimate to the firewall.

- HTTPS tunnelling: a TCP stream inside TLS on port 443, often indistinguishable from browsing without metadata analysis.
- DNS tunnelling: data in query labels and responses, described in `[[DNS-Tunneling]]`.
- SSH forwarding: TCP connections carried inside an SSH session, described in `[[Network-Pivoting]]`.
- ICMP tunnelling: data in echo request and reply payloads, where ICMP is permitted.

The defence is not to block these protocols outright, which would break business functions. It is to constrain where they may go, who may use them, and what they look like when normal. Application-aware firewalls and secure web gateways help, but endpoint context is usually decisive.

---

## 4. Rule Logic Gaps

Common mistakes that create evasion opportunities:

- Shadowed rules, where a broad allow rule precedes a restrictive rule.
- Overly broad allows, such as `any any` for a protocol used only by one server.
- Missing egress filtering, so compromised internal hosts can connect anywhere.
- Source-only restrictions that ignore the destination or the user.
- Allowing a whole port range when only one port is needed.
- Neglecting return traffic rules in a stateless device, which leads administrators to add broad allows.
- Failing to log allowed traffic, so abuse of an allowed path is invisible.
- Not reviewing rules after changes, so temporary rules become permanent.
- Treating NAT as a security control; it hides addresses but does not enforce policy.

A rule audit answers three questions for every allow rule: who needs it, to what destination, and for how long. Rules that cannot answer these questions are candidates for removal.

---

## 5. Normal and Abnormal Behaviour

Normal behaviour:

- internal hosts reach only the services required for their role;
- outbound web traffic goes through an approved proxy;
- DNS queries go to the internal resolver;
- administrative access comes from a management subnet;
- firewall logs show consistent patterns per host group.

Abnormal behaviour:

- a workstation connects directly to an external IP on port 443, bypassing the proxy;
- a host sends DNS queries to an external resolver;
- a permitted tunnel carries far more data than expected;
- an allow rule receives traffic from sources it was never intended to cover;
- a new service appears on a port the firewall permits;
- traffic to a destination that was recently added to an allow rule.

---

## 6. Detection

### 6.1 Firewall logs

Enable logging on both allowed and denied traffic for critical rules. With default-deny policies, denied traffic logs reveal scanning and misconfiguration. With allowed traffic, logs reveal abuse of permitted paths.

### 6.2 Wireshark and TShark

```text
tcp.port == 443 && ip.addr == 192.168.56.10
dns.qry.name
tcp.port == 22
```

These filters focus on the permitted paths most often abused. Compare against a baseline to determine whether a host normally uses them.

```bash
# Purpose: list destinations contacted over port 443 by one lab host.
tshark -r lab-capture.pcapng \
  -Y 'ip.src == 192.168.56.10 && tcp.dstport == 443' \
  -T fields -e ip.dst | sort | uniq -c | sort -rn
```

The command requires only read access to your capture. A destination outside the approved set is a lead. With TLS, the SNI extension can reveal the hostname if it is not encrypted; TLS 1.3 with Encrypted Server Name Indication may hide it, so plan for metadata-only detection.

### 6.3 Zeek and Suricata

```suricata
alert tcp 192.168.56.0/24 any -> $EXTERNAL_NET 443 (msg:"LAB Direct HTTPS bypassing proxy"; flow:to_server,syn; sid:1002101; rev:1;)
```

This rule flags direct HTTPS from a workstation subnet where a proxy is expected. Adapt address groups to your lab and validate with `suricata -T`. Zeek's `conn.log` and `ssl.log` provide the same view with more context, including certificate issuers and fingerprints.

### 6.4 Rule auditing

Use the firewall's own rule listing and hit counters where available. On Linux with nftables, `sudo nft list ruleset` shows the active rules; `sudo nft list ruleset -a` includes handles for targeted deletion. On Cisco IOS, `show access-lists` displays match counters. Compare counters against expected traffic to find unused or unexpectedly active rules.

---

## 7. Prevention and Mitigation

1. Use a default-deny policy for inbound and outbound traffic.
2. Apply least privilege to every allow rule: specific source, destination, protocol, and port.
3. Put broad rules last and specific rules first, then verify order with the firewall's rule listing.
4. Filter egress traffic, not only ingress. This directly limits tunnelling and exfiltration.
5. Force web and DNS traffic through approved proxies and resolvers.
6. Use application-aware inspection where a permitted protocol is frequently abused.
7. Log allowed traffic on high-value rules and monitor for anomalies.
8. Review rules on a fixed schedule and remove rules with no legitimate owner or hit count.
9. Test rule changes in a lab before production, including a verification step for each intended allow and deny.
10. Combine firewall controls with endpoint detection, because a host can always use a permitted path in an unexpected way.

---

## 8. Safe Lab Example

Assumed versions: Ubuntu 24.04 with nftables 1.0.x, Windows 11 23H2 client, Cisco IOS 15.x in Packet Tracer or GNS3, TShark 4.x. Network `192.168.56.0/24`.

1. Snapshot all VMs and record the current firewall ruleset with `sudo nft list ruleset > lab-rules-backup.txt`.
2. Create a default-deny outbound policy with a single allow rule for DNS to the lab resolver and HTTPS to one lab proxy.
3. Verify from the lab client that allowed traffic works and that a connection to a blocked address fails.
4. Add a deliberately broad allow rule above the restrictive ones, then demonstrate that a blocked destination becomes reachable. This shows shadowing directly.
5. Run the TShark command in section 6.2 to confirm the traffic before and after the rule change.
6. Remove the broad rule, verify the block returns, and confirm with `sudo nft list ruleset` that the active order is correct.
7. On the Cisco lab router, use `show access-lists` to inspect match counters and identify a rule with unexpected hits.
8. Clean up: restore the saved ruleset with `sudo nft -f lab-rules-backup.txt`, verify connectivity, delete the backup file, and restore snapshots.

> [!warning]+ Access-affecting changes
>
> A default-deny outbound rule can block SSH, DNS, or package updates. Write the rollback command before applying changes, keep console access, and verify each rule from the lab client. Never apply experimental rules to a production firewall.

---

## 9. Limitations

- Application-aware inspection cannot always identify a tunnel inside a legitimate TLS session.
- Encrypted SNI and certificate encryption reduce metadata visibility.
- Rule hit counters show that traffic matched, not whether it was legitimate.
- Firewalls cannot detect misuse by an authorised user through an authorised path without behavioural analytics.
- Complexity itself is a risk: large rule sets are harder to audit and more likely to contain gaps.

---

## References

- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, 2009. Accessed 2026-11-23.
- [nftables documentation](https://wiki.nftables.org/wiki-nftables/index.php/Main_Page) — nftables project, current. Accessed 2026-11-23.
- [Cisco, Access Control Lists documentation](https://www.cisco.com/c/en/us/support/docs/security/asa-5500-x-series-next-generation-firewalls/81824-common-asa-config.html) — Cisco, current. Accessed 2026-11-23.
- [MITRE ATT&CK, Protocol Tunneling, T1572](https://attack.mitre.org/techniques/T1572/) — MITRE, current. Accessed 2026-11-23.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, August 2018. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
- [Zeek Documentation](https://docs.zeek.org/en/master/) — Zeek, current. Accessed 2026-11-23.
- [Suricata User Guide](https://docs.suricata.io/en/latest/) — Suricata, current. Accessed 2026-11-23.
