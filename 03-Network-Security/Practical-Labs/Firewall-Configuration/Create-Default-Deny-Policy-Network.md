---
title: Create Default-Deny Policy Network Lab
aliases:
  - Default Deny Network Lab
  - Default-Deny Firewall Policy Exercise
tags:
  - network-security
  - firewalls
  - default-deny
  - policy
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Create Default-Deny Policy Network Lab

> [!info]+ Key idea
>
> A default-deny policy drops everything that is not explicitly allowed. In this lab you turn a permissive lab gateway into a default-deny firewall in stages: observe traffic, log what would be blocked, write a minimal allow list, then switch the policy and verify allowed and denied flows. A console and snapshot keep the change reversible.

## Title

Building a network default-deny policy on a lab gateway: discovery, logging-only mode, a minimal allow list, enforcement, and rollback.

## Objective

By the end of this lab you will be able to:

1. Explain the difference between a default-allow and a default-deny firewall policy and why the latter is safer.
2. Discover the traffic that must be permitted before enforcing a deny policy.
3. Write a migration plan with a logging-only stage to avoid breaking legitimate flows.
4. Implement a default-deny FORWARD policy with nftables on a lab gateway, including management access.
5. Verify allowed and denied traffic and roll back from the console or a snapshot if needed.

The theory behind this lab is in [[Default-Deny-Policies]], [[Firewall-Rules]], [[Firewall-Rule-Ordering]], and [[Network-Security-Policies]].

## Difficulty

Intermediate to advanced. The firewall syntax is modest; the challenge is the disciplined migration process and understanding which flows must be allowed.

## Learning Outcomes

After this lab you can design a default-deny migration with an observation stage, explain why management access needs an explicit exception, write a rule order table for a gateway firewall, apply the policy with nftables, and document before-and-after rulesets with evidence that intended traffic still works.

## Prerequisites

- [[Firewall-Rule-Ordering]] and [[Default-Deny-Policies]] from Module 3 if available.
- [[Configure-Nftables-Lab]] for nftables tables, chains, and policies.
- [[IP]], [[TCP]], [[UDP]], [[ICMP]], and [[NAT]] fundamentals from `01-Networking-Fundamentals/`.
- Console access to the gateway VM and snapshot capability.

## Required Tools

- Three VMs on a host-only network plus a second internal network: `gw-vm` (gateway, `192.168.56.1` on LAN and `10.0.0.1` on the protected segment), `mgmt-vm` (`192.168.56.10`), and `server-vm` (`10.0.0.80`).
- Ubuntu 24.04 LTS for all VMs, nftables 1.0.x, `tcpdump`, and `curl`/`nc` for testing.
- VirtualBox/VMware configured with two internal networks so the gateway actually routes between them.
- Dummy credentials `labuser` / `Lab-Only-Password-123`.

## Lab Environment

> [!warning]+ Isolation and lockout warning
>
> Take a snapshot (`fw-default-deny-clean`) before starting and keep a console session on `gw-vm`. Use only `192.168.56.0/24` and `10.0.0.0/24`, and the dummy credentials `labuser` / `Lab-Only-Password-123`. Never apply a default-deny policy to a production gateway or a third-party system. If you drop management traffic, you may lose SSH to the gateway; the rollback is to restore the snapshot or flush the ruleset from the console. Do not test against public IPs.

The gateway currently forwards all traffic between the management network and the protected segment. Your task is to permit only: SSH from the management VM to the gateway, ICMP for diagnostics, established/related reply traffic, and HTTP from the management VM to the server on `10.0.0.80`.

## Network Topology

```mermaid
flowchart LR
    M["mgmt-vm 192.168.56.10"] -->|"SSH, ICMP, HTTP"| G["gw-vm<br/>192.168.56.1 / 10.0.0.1<br/>nftables FORWARD"]
    G -->|"forwarded HTTP"| S["server-vm 10.0.0.80"]
    G -.->|"SSH to gateway itself"| G
    Note["INPUT chain protects the gateway,<br/>FORWARD chain protects traffic passing through"]
```

The distinction between INPUT and FORWARD is central: SSH to the gateway is handled by INPUT, while HTTP from `mgmt-vm` to `server-vm` is handled by FORWARD. Both need rules in a default-deny design.

## IP Addressing Plan

| Role | Host / interface | IP address | Permitted flow | Chain |
|---|---|---|---|---|
| Management | `mgmt-vm` | `192.168.56.10` | SSH to gateway, HTTP to server, ICMP | INPUT + FORWARD |
| Gateway LAN | `gw-vm` `enp0s8` | `192.168.56.1` | gateway address on management side | INPUT |
| Gateway protected | `gw-vm` `enp0s9` | `10.0.0.1` | gateway address on server side | FORWARD |
| Server | `server-vm` | `10.0.0.80` | HTTP from mgmt only | FORWARD |

All addresses are private RFC 1918 ranges used only in the lab; `10.0.0.0/24` is the protected segment, not a production network.

## Safety Requirements

- Snapshot the gateway before the first change and confirm console access.
- Use a logging-only stage before enforcing DROP so you can discover required flows without breaking them.
- Keep an explicit SSH allow for `192.168.56.10` in the INPUT chain before any drop policy.
- Never run `nft flush ruleset` outside this lab; on the gateway it is the emergency rollback along with the snapshot.
- Use only private addresses and dummy credentials; never target public IPs or third-party systems.
- Document the before-state ruleset and routing table so you can verify a clean restore.

## Initial Configuration

Enable routing on the gateway and save the baseline:

```bash
# Purpose: allow the gateway to route and record its starting state.
sudo sysctl -w net.ipv4.ip_forward=1
sudo nft list ruleset > ~/gw-before.txt
ip route show > ~/gw-routes-before.txt
sudo tcpdump -i enp0s8 -c 20 -w ~/gw-discovery.pcap &
```

`ip_forward` lets the VM route between its two interfaces. `tcpdump` captures a small sample of traffic for the discovery stage; `-c 20` bounds it. Expected: `net.ipv4.ip_forward = 1` and a 20-packet capture file. On `server-vm`, start a simple HTTP service on `10.0.0.80` so there is a real flow to inspect.

Verify routing works before filtering:

```bash
# Purpose: confirm unfiltered connectivity through the gateway.
ping -c 2 10.0.0.80
curl -s http://10.0.0.80/index.html
```

Both should succeed. If not, fix routing before proceeding; a firewall cannot repair a broken route.

## Step-by-Step Procedure

1. Discovery stage: from `mgmt-vm`, generate the traffic you intend to permit (SSH to gateway, ping, HTTP to server). Capture it with TShark: `tshark -r ~/gw-discovery.pcap -T fields -e ip.src -e ip.dst -e ip.proto -e tcp.dstport | sort -u`.
2. Write down the required flows from the capture: source `192.168.56.10` to gateway `192.168.56.1` port 22; ICMP both ways; source `192.168.56.10` to `10.0.0.80` port 80.
3. Logging-only stage: build the allow rules plus a final `log` rule for everything else, with chain policy still `accept`. Load with `nft -f`.
4. From `mgmt-vm` and a test host, generate allowed and disallowed traffic. Check `dmesg` or the nftables log target for packets that *would* be dropped. Confirm no legitimate flow would be blocked.
5. Rule-order review: create a table listing each rule, its match, and verdict (see table below). Confirm narrow allows precede the catch-all log/drop.
6. Enforcement stage: change the INPUT and FORWARD policies to `drop` and replace the final log with `log drop`. Ensure SSH allow remains above the policy.
7. Re-test: SSH to gateway, ping, and HTTP to server must work; an unsolicited TCP connection from `mgmt-vm` to `10.0.0.80` port 23 must fail.
8. Compare `~/gw-before.txt` with `sudo nft list ruleset` and save as `~/gw-after.txt`.
9. Rollback exercise: from the console, run `sudo nft flush ruleset` then `sudo nft -f ~/gw-before.txt` (or restore the snapshot) and confirm all original flows return.

## Commands

| Command | Purpose | Syntax and key flags | Privileges | Expected output / errors |
|---|---|---|---|---|
| `sysctl -w net.ipv4.ip_forward=1` | Enable routing | `-w` writes runtime value | `sudo` | `net.ipv4.ip_forward = 1` |
| `nft -c -f FILE` | Validate a ruleset file | `-c` check only | `sudo` | No output on success; line-numbered error otherwise |
| `nft -f FILE` | Load a ruleset | `-f` file | `sudo` | No output on success |
| `nft list ruleset` | Show current rules | No flags | `sudo` | All tables and chains |
| `nft add rule ... log prefix "..."` | Log matching packets | `log prefix` adds a string to kernel logs | `sudo` | No output; see `dmesg -w` |
| `dmesg -w` | Watch kernel log messages | `-w` follows new messages | `sudo` or group membership | Lines containing the log prefix |
| `tshark -r FILE -T fields -e FIELD` | Extract capture fields | `-e` selects fields | User | Unique flows after `sort -u` |
| `curl -s http://HOST` | Test HTTP access | `-s` silent | User | Page body or empty on failure |
| `nft flush ruleset` | Emergency rollback | No arguments | `sudo` | No output — removes all rules |

Verification: after each stage, run `nft list ruleset` and re-test each flow from `mgmt-vm`. Check `dmesg` during the logging stage for the log prefix on packets you expect to block later.

## Scripts

Save the enforcement ruleset as `~/gw-default-deny.nft`:

```nft
#!/usr/sbin/nft -f
# Authorized lab use only: gateway default-deny policy.
table inet gatewayfw {
    chain input {
        type filter hook input priority 0; policy drop;
        iif "lo" accept
        ct state established,related accept
        ct state invalid drop
        ip saddr 192.168.56.10 tcp dport 22 ct state new accept
        ip protocol icmp icmp type echo-request accept
        counter drop
    }

    chain forward {
        type filter hook forward priority 0; policy drop;
        ct state established,related accept
        ct state invalid drop
        # Management to lab web server only.
        ip saddr 192.168.56.10 ip daddr 10.0.0.80 tcp dport 80 ct state new accept
        # ICMP diagnostics from management to the protected segment.
        ip saddr 192.168.56.10 ip protocol icmp icmp type echo-request accept
        counter drop
    }

    chain output {
        type filter hook output priority 0; policy accept;
    }
}
```

Explanation: the `input` chain protects the gateway itself and allows SSH only from `192.168.56.10`. The `forward` chain protects traffic passing through and allows only HTTP from management to `10.0.0.80` plus ICMP. `ct state established,related` permits replies without explicit reverse rules. The final `counter drop` makes blocked packets visible. For the logging-only stage, use the same file with `policy accept` and a final `log prefix "WOULD-DROP" accept` instead of `counter drop`. Validate with `sudo nft -c -f ~/gw-default-deny.nft` before loading.

Rule order for the FORWARD chain:

| Order | Rule | Verdict | Why here |
|---|---|---|---|
| 1 | `ct state established,related` | accept | let replies through first |
| 2 | `ct state invalid` | drop | discard malformed packets early |
| 3 | saddr mgmt, daddr server, dport 80, NEW | accept | the one permitted service |
| 4 | saddr mgmt, ICMP echo | accept | diagnostics |
| 5 | `counter drop` | drop | catch-all deny |

## Expected Output

Illustrative `nft list chain inet gatewayfw forward` output (nftables 1.0.x):

```text
chain forward {
    type filter hook forward priority filter; policy drop;
    ct state established,related accept
    ct state invalid drop
    ip saddr 192.168.56.10 ip daddr 10.0.0.80 tcp dport 80 ct state new accept
    ip saddr 192.168.56.10 ip protocol icmp icmp type echo-request accept
    counter packets 27 bytes 1944 drop
}
```

Illustrative connectivity results:

```text
mgmt-vm -> gw-vm  ssh      : succeeded
mgmt-vm -> server-vm http  : succeeded
mgmt-vm -> server-vm tcp/23: timed out (dropped)
```

If HTTP fails after enforcement, check that `ct state new` is present on rule 3 and that the server's IP matches `10.0.0.80`.

## Packet-Level Explanation

The gateway inspects packets at two distinct hooks. The table shows the fields used in each chain.

| Hook | Packet direction | Fields matched in this lab |
|---|---|---|
| input | mgmt to gateway itself | source IP, destination port 22, TCP state, ICMP type |
| forward | mgmt to server through gateway | source IP, destination IP, protocol, port, connection state |
| output | gateway-generated traffic | left at ACCEPT |

For an HTTP SYN from `192.168.56.10` to `10.0.0.80:80`, the FORWARD chain sees source IP `192.168.56.10`, destination IP `10.0.0.80`, TCP destination port `80`, and state NEW. Rule 1 does not match (not established), rule 2 does not match (valid), rule 3 matches and accepts. The server's SYN/ACK returns as ESTABLISHED and matches rule 1. A SYN to port 23 matches none of rules 1-4 and is dropped by rule 5 and the policy. An SSH SYN to the gateway itself goes through the INPUT chain instead, where the source-restricted rule allows it.

This separation is why a default-deny migration must consider both local and transit traffic: forgetting the INPUT SSH rule locks you out; forgetting the FORWARD rules breaks every service behind the gateway.

## Security Analysis

Default-deny is stronger than default-allow because it makes the exposed surface explicit: every permitted flow is a deliberate decision recorded in a rule. The alternative, default-allow, exposes any service that happens to be running, including accidental ones. The migration risk is breaking legitimate traffic, which is why the logging-only stage is essential — it converts an outage into an observation exercise.

The root cause addressed here is implicit trust in anything that reaches the firewall. Prerequisites for a safe migration are a complete inventory of required flows, a management path that remains available, and a rollback. Strengths include precise least-privilege control and clear auditability. Limitations include ongoing maintenance as services change, the need to handle protocols with multiple connections (such as FTP), and the fact that a default-deny gateway does not inspect application content. Combine with monitoring and host firewalls for defence in depth.

## Verification

- `nft list ruleset` shows `policy drop` on input and forward, with the SSH and HTTP allow rules in place.
- SSH from `mgmt-vm` to the gateway succeeds after enforcement.
- HTTP from `mgmt-vm` to `10.0.0.80` succeeds; TCP/23 fails.
- The final `counter drop` counters increase only for disallowed flows.
- During the logging-only stage, `dmesg` shows `WOULD-DROP` entries for traffic you intended to block and none for legitimate flows.
- `~/gw-before.txt` and `~/gw-after.txt` differ only by the `gatewayfw` table.
- After rollback, `nft list ruleset` matches `~/gw-before.txt` and all original flows return.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| SSH to gateway fails after enforcement | INPUT SSH rule missing or wrong source | From console run `nft flush ruleset` and reload the baseline, then fix the rule |
| HTTP through gateway fails | FORWARD rule missing `ct state new` or wrong server IP | Check `nft list chain inet gatewayfw forward` and the server address |
| Traffic works but drop counter does not increase | Traffic matches an allow rule | Expected; generate a disallowed flow to test the counter |
| Logging stage shows no packets | Log rule placed after an accept | Move the log rule to the end with `nft add rule ... log` last |
| `nft -c -f` reports syntax error | Unquoted braces or wrong family | Check the file line reported; use `inet` and quote chains in shell |
| Routing fails before firewall change | `ip_forward` not set or wrong interfaces | Re-run `sysctl` and check `ip route` on all VMs |

## Cleanup

1. From the console, remove the policy with `sudo nft delete table inet gatewayfw` or `sudo nft flush ruleset` if this VM had no other tables.
2. Restore forwarding state to the baseline: `sudo sysctl -w net.ipv4.ip_forward=0` if it was originally off; verify with `sysctl net.ipv4.ip_forward`.
3. Confirm `nft list ruleset` matches `~/gw-before.txt` and `ip route show` matches `~/gw-routes-before.txt`.
4. Delete `~/gw-default-deny.nft`, `~/gw-discovery.pcap`, and the before/after files if not needed for a report.
5. Verify all flows return, then shut down the VMs and restore the `fw-default-deny-clean` snapshot on the gateway.

## Questions

1. Why is a logging-only stage safer than switching directly to DROP?
2. Why do INPUT and FORWARD both need rules on a gateway?
3. What role does `ct state established,related` play in a default-deny policy?
4. What would happen if you forgot the SSH exception for the management IP?
5. Why is a default-deny policy more auditable than a default-allow one?

## References

- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, 2009. Accessed 2026-11-23.
- [nftables wiki: Ruleset configuration](https://wiki.nftables.org/wiki-nftables/index.php/Quick_reference-nftables_in_10_minutes) — netfilter project, current. Accessed 2026-11-23.
- [Linux `sysctl` networking documentation](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/net.html) — Linux kernel documentation, current. Accessed 2026-11-23.
- [Cisco: Access Control Lists Configuration Guide](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_data_acl/configuration/15-mt/sec-data-acl-15-mt-book.html) — Cisco Systems, IOS 15.x. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
