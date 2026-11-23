---
title: Allow Selected Services Network Lab
aliases:
  - Allowed Services Firewall Lab
  - Selective Service Allow List Exercise
tags:
  - network-security
  - firewalls
  - services
  - nftables
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Allow Selected Services Network Lab

> [!info]+ Key idea
>
> Once a firewall defaults to deny, every service you want reachable needs an explicit allow rule. In this lab you build a service allow list on a lab gateway — SSH, DNS, HTTP, HTTPS, and NTP — each scoped to the right sources and interfaces, then verify exactly which services are reachable and which are not.

## Title

Allowing selected services through a default-deny gateway: least-privilege rules, service port mapping, and positive and negative tests.

## Objective

By the end of this lab you will be able to:

1. Map common services to their transport protocol and well-known port numbers.
2. Write explicit allow rules for selected services, each scoped by source and destination.
3. Explain why the order and specificity of allow rules matters even in a default-deny policy.
4. Test each service from an allowed source and a denied source with `nc`, `curl`, `dig`, and `nmap`.
5. Produce a before-and-after ruleset and a rule-order table, with a reliable rollback.

The theory behind this lab is in [[Firewall-Rules]], [[Inbound-and-Outbound-Filtering]], and [[Default-Deny-Policies]].

## Difficulty

Intermediate. You should be comfortable with nftables basics from [[Configure-Nftables-Lab]] and with common service ports.

## Learning Outcomes

After this lab you can explain the five-tuple used in a firewall decision, choose the correct protocol and port for a service, write a least-privilege allow rule, distinguish an allowed service from a merely open port, and verify the ruleset with both positive and negative tests. You will also understand why a broad allow rule can undermine an otherwise strict policy.

## Prerequisites

- [[TCP]], [[UDP]], [[DNS]], and [[TLS]] fundamentals from `01-Networking-Fundamentals/`.
- [[Create-Default-Deny-Policy-Network]] for the default-deny baseline; this lab starts from that policy.
- nftables basics from [[Configure-Nftables-Lab]].
- Console access to the gateway VM and snapshot capability.

## Required Tools

- Three or four Ubuntu 24.04 LTS VMs: `gw-vm` (`192.168.56.1` and `10.0.0.1`), `mgmt-vm` (`192.168.56.10`), `server-vm` (`10.0.0.80`), and optionally `test-vm` (`192.168.56.30`).
- Services on `server-vm`: SSH (22), DNS (`dnsmasq`, UDP 53), HTTP (port 80), HTTPS (443 with a self-signed lab certificate), and NTP (UDP 123 if available).
- nftables 1.0.x, `nmap`, `dnsutils`, `curl`, `netcat-openbsd`, and `tcpdump`.
- Dummy credentials `labuser` / `Lab-Only-Password-123`.

## Lab Environment

> [!warning]+ Isolation and lockout warning
>
> Take a snapshot (`fw-services-clean`) and keep a console session on the gateway. Use only `192.168.56.0/24` and `10.0.0.0/24`, and the dummy credentials `labuser` / `Lab-Only-Password-123`. Never apply experimental service rules to a production gateway or a third-party system, and never target public IPs. Keep the SSH allow for the management address at the top of the INPUT chain before any drop, and roll back from the console or snapshot if access is lost.

The gateway already has a default-deny policy from the previous lab. Your job is to add only the services required by the lab scenario: management SSH to the gateway, plus DNS, HTTP, HTTPS, and NTP from `mgmt-vm` to `server-vm`. Everything else stays denied.

## Network Topology

```mermaid
flowchart LR
    M["mgmt-vm 192.168.56.10"] -->|"SSH to gateway"| G["gw-vm<br/>default-deny nftables"]
    M -->|"DNS, HTTP, HTTPS, NTP"| G
    G -->|"permitted services only"| S["server-vm 10.0.0.80"]
    T["test-vm 192.168.56.30"] -->|"all denied"| G
    Note["Each allowed service needs its own rule,<br/>unlisted services hit the catch-all drop"]
```

The diagram shows that every permitted service is a separate decision. A single broad rule such as "allow all from mgmt to server" would defeat the purpose of the exercise.

## IP Addressing Plan

| Role | Address | Protocol / port | Allowed from | Notes |
|---|---|---|---|---|
| Gateway SSH | `192.168.56.1` | TCP 22 | `192.168.56.10` | INPUT chain |
| Server DNS | `10.0.0.80` | UDP 53 | `192.168.56.10` | FORWARD chain |
| Server HTTP | `10.0.0.80` | TCP 80 | `192.168.56.10` | FORWARD chain |
| Server HTTPS | `10.0.0.80` | TCP 443 | `192.168.56.10` | self-signed lab cert |
| Server NTP | `10.0.0.80` | UDP 123 | `192.168.56.10` | if installed |
| Test source | `192.168.56.30` | any | denied | negative test |

All values are private lab addresses. Port numbers follow the IANA service registry; no custom or public services are contacted.

## Safety Requirements

- Snapshot before adding rules and keep console access open.
- Add the management SSH exception before touching the INPUT policy.
- Scope each allow rule to a specific source, destination, protocol, and port; avoid `accept` rules that match whole subnets unless the scenario requires it.
- Do not install a real certificate or expose a service outside the lab; the HTTPS certificate is self-signed and fictional.
- Use only private addresses and dummy credentials; do not scan or test public IPs or third-party systems.
- Keep a copy of the working ruleset so you can reload it with `nft -f` after a mistake.

## Initial Configuration

Confirm the default-deny baseline is active and services are listening:

```bash
# Purpose: verify starting policy and service availability.
sudo nft list ruleset > ~/allow-before.txt
sudo nft list chain inet gatewayfw forward
sudo ss -lntup | grep -E ':(22|53|80|443|123)\b'
```

Expected output shows the `gatewayfw` table with `policy drop` and services listening on `server-vm` (run `ss` there). On the gateway, confirm SSH works from `mgmt-vm` before proceeding.

On `server-vm`, start the required services (illustrative):

```bash
# Purpose: provide lab services for the allow-list tests.
sudo apt install -y dnsmasq nginx
sudo tee /etc/dnsmasq.d/lab.conf > /dev/null <<'EOF'
listen-address=10.0.0.80
address=/lab.example.test/10.0.0.80
bind-interfaces
EOF
sudo systemctl restart dnsmasq nginx
```

`dnsmasq` answers DNS on UDP 53 and `nginx` serves HTTP on TCP 80. HTTPS on 443 requires a lab TLS configuration; if you skip it, omit the HTTPS rule from the allow list and note this in your report.

## Step-by-Step Procedure

1. Review the current ruleset and identify where new rules should be inserted (after established/related, before the catch-all drop).
2. Add the DNS allow rule for UDP 53 from `192.168.56.10` to `10.0.0.80`.
3. Add the HTTP allow rule for TCP 80 with the same scope.
4. Add the HTTPS allow rule for TCP 443 if the service is running.
5. Add the NTP allow rule for UDP 123 if the service is running.
6. Verify rule order with `nft -a list chain inet gatewayfw forward` and record handle numbers.
7. Positive tests from `mgmt-vm`: `dig @10.0.0.80 lab.example.test +short`, `curl -s http://10.0.0.80/`, `curl -sk https://10.0.0.80/`, and `nmap -sT -p 22,53,80,443,123 10.0.0.80`. Confirm only allowed ports appear open.
8. Negative tests from `test-vm` (`192.168.56.30`): repeat the HTTP and DNS tests and confirm they fail.
9. Negative service test: from `mgmt-vm`, attempt a connection to a service you did not allow, for example TCP 23 or 8080, and confirm it fails.
10. Save the after-state and compare it with `~/allow-before.txt`; then roll back from the console.

## Commands

| Command | Purpose | Syntax and key flags | Privileges | Expected output / errors |
|---|---|---|---|---|
| `nft add rule inet gatewayfw forward MATCH accept` | Add an allow rule | append with `add rule`; insert with `insert rule ... position` | `sudo` | No output; verify with `nft list` |
| `nft -a list chain inet gatewayfw forward` | List rules with handles | `-a` prints handle numbers | `sudo` | Rules prefixed with `handle N` |
| `nft delete rule inet gatewayfw forward handle N` | Remove a rule by handle | handle from `-a list` | `sudo` | No output; wrong handle removes wrong rule |
| `dig @SERVER NAME +short` | Test DNS through firewall | `@` selects server | User | `10.0.0.80`; `connection timed out` if blocked |
| `curl -s http://HOST` | Test HTTP | `-s` silent, `-k` skips TLS validation in lab | User | Page body or empty |
| `nc -vz HOST PORT` | Test TCP reachability | `-v` verbose, `-z` zero-I/O scan | User | `succeeded` or `timed out` |
| `nmap -sT -p PORTS HOST` | Test a port set | `-sT` TCP connect scan, `-p` port list | User | Table of open/filtered ports |
| `ss -lntup` | List listening sockets | `-l` listening, `-n` numeric, `-t`/`-u` protocols, `-p` process | Root for process names | Service ports in use |

Verification: each positive test must produce a valid response and each negative test must fail. Re-list the ruleset after every change to confirm rule order.

## Scripts

Save as `~/allow-services.nft`, a complete service-based ruleset for the gateway:

```nft
#!/usr/sbin/nft -f
# Authorized lab use only: service allow list on a default-deny gateway.
table inet gatewayfw {
    chain input {
        type filter hook input priority 0; policy drop;
        iif "lo" accept
        ct state established,related accept
        ct state invalid drop
        ip saddr 192.168.56.10 tcp dport 22 ct state new accept
        counter drop
    }

    chain forward {
        type filter hook forward priority 0; policy drop;
        ct state established,related accept
        ct state invalid drop
        # DNS from management to lab server (UDP 53).
        ip saddr 192.168.56.10 ip daddr 10.0.0.80 \
          udp dport 53 ct state new accept
        # HTTP from management to lab server (TCP 80).
        ip saddr 192.168.56.10 ip daddr 10.0.0.80 \
          tcp dport 80 ct state new accept
        # HTTPS from management to lab server (TCP 443).
        ip saddr 192.168.56.10 ip daddr 10.0.0.80 \
          tcp dport 443 ct state new accept
        # NTP from management to lab server (UDP 123), if running.
        ip saddr 192.168.56.10 ip daddr 10.0.0.80 \
          udp dport 123 ct state new accept
        counter drop
    }

    chain output {
        type filter hook output priority 0; policy accept;
    }
}
```

Explanation: every allow rule names the source (`ip saddr`), destination (`ip daddr`), protocol (`udp`/`tcp`), and destination port. `ct state new` limits the rule to the first packet of a connection; subsequent packets match the established rule at the top. The final `counter drop` is the explicit deny that the policy also enforces. Validate with `sudo nft -c -f ~/allow-services.nft` then load with `sudo nft -f ~/allow-services.nft`. Expected: SSH from `mgmt-vm` still works and the services become reachable from `mgmt-vm` only.

Rule-order table for the FORWARD chain:

| Order | Match | Verdict | Reason |
|---|---|---|---|
| 1 | established,related | accept | permit reply traffic |
| 2 | invalid | drop | remove malformed packets early |
| 3 | mgmt to server UDP/53 | accept | DNS |
| 4 | mgmt to server TCP/80 | accept | HTTP |
| 5 | mgmt to server TCP/443 | accept | HTTPS |
| 6 | mgmt to server UDP/123 | accept | NTP |
| 7 | any | counter drop | deny everything else |

## Expected Output

Illustrative service test results from `mgmt-vm` (Ubuntu 24.04 tools):

```text
dig @10.0.0.80 lab.example.test +short  -> 10.0.0.80
curl -s http://10.0.0.80/               -> <html>...Lab page...</html>
nc -vz 10.0.0.80 443                    -> succeeded
nmap -sT -p 22,53,80,443,123 10.0.0.80  -> 80/tcp open, 443/tcp open
```

Illustrative `nmap` port table:

```text
PORT     STATE    SERVICE
22/tcp   filtered ssh
53/udp   open     domain
80/tcp   open     http
443/tcp  open     https
123/udp  open     ntp
```

From `test-vm` (`192.168.56.30`), the same HTTP and DNS tests should time out. If every port appears filtered from `mgmt-vm`, the rules were not loaded or the source IP is wrong; check `nft list ruleset` and `ip addr` on `mgmt-vm`.

## Packet-Level Explanation

A firewall decision is based on the packet's five-tuple plus interface and connection state. The table shows the values used for each service.

| Service | Transport | Destination port | Source scope | Additional match |
|---|---|---|---|---|
| SSH | TCP | 22 | `192.168.56.10` | INPUT chain, state NEW |
| DNS | UDP | 53 | `192.168.56.10` | destination `10.0.0.80` |
| HTTP | TCP | 80 | `192.168.56.10` | destination `10.0.0.80` |
| HTTPS | TCP | 443 | `192.168.56.10` | destination `10.0.0.80` |
| NTP | UDP | 123 | `192.168.56.10` | destination `10.0.0.80` |

Normal behaviour with the allow list: the first packet of each permitted flow matches its service rule and is accepted; reply packets match `established,related` and return. Abnormal behaviour from the firewall's perspective is any packet whose tuple is not in the list — for example a SYN from `192.168.56.30` to port 80 — which falls through to the catch-all drop. A port appearing "open" in `nmap` means a reply was received; "filtered" means packets were dropped with no reply, which is the expected signature of this firewall. Note that UDP services such as DNS and NTP produce different `nmap` states than TCP services because UDP has no handshake.

## Security Analysis

The root cause addressed by a service allow list is implicit exposure: without explicit rules, any service on the protected network may be reachable. Least privilege means each rule grants only the minimum — one source, one destination, one protocol, one port. This limits lateral movement and reduces the attack surface visible to a compromised management host.

Strengths of the approach include clear auditability and strong containment between zones. Limitations include maintenance overhead as services change, the risk that a broad rule (for example allowing all TCP from a subnet) silently re-opens exposure, and the fact that permitted services can still be attacked through application vulnerabilities. Defence in depth therefore requires patching and monitoring of allowed services in addition to firewall rules. Regular audits, as in [[Audit-Firewall-Rules-Network]], catch rule creep over time.

## Verification

- `nft -a list chain inet gatewayfw forward` shows the service rules in the order above.
- Each positive test from `mgmt-vm` returns a valid response.
- Each negative test from `test-vm` times out, and the catch-all drop counter increases.
- `nmap` from `mgmt-vm` shows only the allowed ports as open; unspecified ports are filtered.
- SSH to the gateway from `mgmt-vm` still works throughout.
- `~/allow-before.txt` and the after-state differ only by the added service rules.
- After rollback with `nft -f ~/allow-before.txt`, the ruleset matches the baseline and services are unreachable again.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| DNS works but HTTP fails | HTTP rule uses UDP instead of TCP | Check protocol in the rule; HTTP uses TCP/80 |
| All service tests fail after load | Source address wrong or rules not loaded | Compare `ip addr` on `mgmt-vm` with `ip saddr` in rules |
| nmap shows ports filtered unexpectedly | Rules scoped to the wrong destination | Confirm server IP is `10.0.0.80` and correct `ip daddr` |
| Rules appear but drop counter does not rise | No disallowed traffic generated | Run a test from `test-vm` or to an unlisted port |
| `nft -c -f` fails on the ruleset | Line continuation or syntax error | Check the reported line; each `ip saddr ... accept` must be one rule |
| HTTPS test fails | TLS not configured on server | Omit the TCP/443 rule and document the omission |

## Cleanup

1. From the console, restore the baseline: `sudo nft delete table inet gatewayfw` then `sudo nft -f ~/allow-before.txt`, or restore the snapshot.
2. On `server-vm`, stop and remove the lab services: `sudo systemctl stop dnsmasq nginx` and remove `/etc/dnsmasq.d/lab.conf`.
3. Delete `~/allow-services.nft`, `~/allow-before.txt`, and any test output files.
4. Confirm `nft list ruleset` matches the baseline and SSH still works, then shut down the VMs and restore the `fw-services-clean` snapshot.

## Questions

1. What five values are commonly used to identify a flow in a firewall rule?
2. Why does each service need its own rule instead of one broad allow?
3. What does an `nmap` state of `filtered` tell you about the firewall?
4. Why do UDP services appear differently from TCP services in scan results?
5. How can a broad allow rule undermine a default-deny policy?

## References

- [IANA Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml) — IANA, current. Accessed 2026-11-23.
- [RFC 6335: Internet Assigned Numbers Authority (IANA) Procedures for the Management of the Service Name and Transport Protocol Port Number Registry](https://www.rfc-editor.org/rfc/rfc6335) — IETF, 2011. Accessed 2026-11-23.
- [nftables wiki](https://wiki.nftables.org/wiki-nftables/index.php/Main_Page) — netfilter project, current. Accessed 2026-11-23.
- [Nmap documentation: Port scanning basics](https://nmap.org/book/man-port-scanning-basics.html) — Nmap project, current. Accessed 2026-11-23.
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, 2009. Accessed 2026-11-23.
