---
title: Firewall Troubleshooting
aliases:
  - Firewall Problem Diagnosis
  - Firewall Debugging
tags:
  - network-security
  - firewalls
  - troubleshooting
  - diagnostics
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Firewall Troubleshooting

> [!info]+ Key idea
>
> Firewall problems usually come from a wrong interface, wrong address because of NAT, wrong rule order, or missing state. A structured method that checks the packet path and rule counters finds the cause faster than random rule changes.

## The troubleshooting mindset

The most common mistake is to start editing rules before understanding the packet. A single change can fix one symptom and break something else, especially if remote access is affected. The disciplined approach is:

1. Define the failing flow precisely: source, destination, protocol, port, and direction.
2. Determine the expected path, including NAT and which interfaces are crossed.
3. Check whether the packet reaches the firewall.
4. Check which rule matched, using counters and logs.
5. Check state and NAT entries.
6. Change one thing, test, and document.

This method works on every platform because the underlying questions are the same.

## A diagnostic flowchart

```mermaid
flowchart TD
    A["Define the failing flow"] --> B["Does traffic reach the firewall?"]
    B -->|"no"| C["Check routing, cabling, ARP, upstream device"]
    B -->|"yes"| D["Which chain / interface / direction?"]
    D --> E["List rules in order with counters"]
    E --> F{"Did a rule match?"}
    F -->|"no"| G["Implicit deny: add correct allow at right position"]
    F -->|"yes, wrong action"| H["Rule order or content wrong: reorder or narrow"]
    F -->|"yes, correct action"| I{"Stateful device: state entry present?"}
    I -->|"no"| J["Check established rule, asymmetric routing, timeouts"]
    I -->|"yes"| K{"NAT translating as expected?"}
    K -->|"no"| L["Check NAT rule and which address the filter sees"]
    K -->|"yes"| M["Look beyond firewall: host firewall, service, application"]
```

The flowchart moves from simple to complex. Most problems are found in the first few steps: traffic never arrives, or the wrong rule matched because of ordering. Only after those are eliminated should you investigate state, NAT, and the endpoint.

## Step 1: define the flow

Write the packet fields before touching a device:

| Field | Example |
|---|---|
| Source | `10.0.0.50` |
| Destination | `10.0.30.20` |
| Protocol and port | TCP 443 |
| Direction | outbound from user VLAN to server VLAN |
| Interfaces crossed | `eth1` in, `eth2` out |
| NAT expected | none |
| Expected action | allow |

A vague report like "the website does not work" cannot be diagnosed. Which client, which server, which port, and which path?

## Step 2: check basic connectivity

Before blaming the firewall, confirm the packet arrives.

```bash
# Purpose: check path and reachability from a lab client
ping -c 3 10.0.30.20
traceroute 10.0.30.20
ip route get 10.0.30.20
```

If there is no route, the firewall is irrelevant. Check [[Routing-Tables]] and addressing. If a ping works but the service does not, the problem is specific to a port.

## Step 3: capture traffic at the firewall

A packet capture tells you whether traffic arrives and leaves.

```bash
# Purpose: capture packets on a lab firewall interface (Ubuntu 24.04)
sudo tcpdump -ni eth1 host 10.0.0.50 and port 443
```

If you see the arrival but no departure, the firewall dropped it. If you see neither, the problem is upstream. [[Packet-Capture]] in the monitoring section covers filters in depth; Wireshark display filters such as `ip.addr == 10.0.0.50 && tcp.port == 443` are useful for later analysis.

## Step 4: check rules and counters

### nftables

```bash
sudo nft -a list ruleset
```

Look at counters if configured (`counter` statement) and at which rule would match first. Rule handles let you delete a specific rule with `sudo nft delete rule inet filter forward handle <n>`.

### iptables

```bash
sudo iptables -L -n -v --line-numbers
sudo iptables -t nat -L -n -v
```

The packet counters in the first columns show which rules matched. A rule with zero packets did not match your traffic. Check the policy of each chain as well.

### Cisco IOS

```cisco
show access-lists
show ip interface brief
show logging | include LAB-POLICY
```

Match counters appear beside each ACL line. An incrementing deny counter confirms which rule dropped the packet. Check that the ACL is applied to the correct interface and direction.

### Windows

```powershell
Get-NetFirewallRule -DisplayName "Lab*" | Select-Object DisplayName,Enabled,Direction,Action
Get-NetFirewallProfile | Select-Object Name,DefaultInboundAction
```

Confirm the rule is enabled on the active profile and that a conflicting Block rule does not override it. Review the firewall log file enabled in [[Firewall-Logging]].

### pfSense

Check the firewall log under Status > System Logs > Firewall for a matching entry with the rule description. Review Diagnostics > State Table for state entries. Confirm that rules on the correct interface are ordered as intended.

## Common problems and fixes

| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| All new connections fail after a change | Default policy set to drop without allows | Chain policy / profile default | Add allows before the policy change |
| Replies are dropped | Missing established/related rule | State table and rule order | Add `ct state established,related accept` above drops |
| Inbound service unreachable | Filter matches pre-NAT address | NAT order and rule address | Match the translated address; see [[NAT-and-Firewall-Interaction]] |
| One host blocked, others work | Specific deny or missing allow | Counters for that source | Adjust the specific rule |
| Rule never matches | Shadowed by earlier rule | Rule order | Move rule up; see [[Firewall-Rule-Ordering]] |
| Intermittent failures | Asymmetric routing or state timeout | State table and routing | Force symmetric path or tune timeouts |
| Traffic denied unexpectedly after failover | Standby has no state | State sync configuration | Enable state synchronization |

## Step 5: check state

On Linux:

```bash
sudo conntrack -L | grep 10.0.0.50
```

An ESTABLISHED entry should exist for a working connection. If a SYN_SENT entry accumulates without progressing, the handshake is not completing, possibly because the reply is blocked or the server is down. If there is no entry at all for an allowed flow, the packet did not match a new-connection allow rule.

On pfSense, Diagnostics > State Table shows equivalent information. A packet that is blocked despite an apparently correct rule often has no matching state, which is normal for a new inbound connection but indicates a problem for a reply.

## Step 6: check beyond the firewall

If the firewall is doing its job but traffic still fails, check the endpoint:

- Is the service actually listening? Use `ss -tlnp` on Linux or `Get-NetTCPConnection -State Listen` on Windows.
- Is a host firewall blocking the connection? See [[Host-Based-Firewalls]].
- Is DNS resolving to the expected address? See [[DNS]] in Networking Fundamentals.
- Does the application reject the request for its own reasons?

This step prevents hours of debugging a firewall that is working correctly.

## Safe change procedure

Because troubleshooting changes can lock out access, follow this routine:

1. Save the current configuration (`iptables-save`, `nft list ruleset`, Cisco `show running-config`, pfSense backup, PowerShell export).
2. Keep console or out-of-band access.
3. Change one variable at a time.
4. Test the failing flow and one known-good flow.
5. If the result is worse, roll back immediately.
6. Document the cause and fix.

> [!warning]+ Access-affecting changes
>
> Flushing rules with `iptables -F`, deleting a table with `nft delete table`, or applying an ACL to a management interface can cut off remote access. Have console access, take a snapshot, and restore the saved configuration if you lose connectivity. On Cisco IOS, `reload in 5` before changes and `reload cancel` after verification.

## BEFORE and AFTER: a real fix

### Before

```bash
# BEFORE: DNAT configured, but filter still matches the public address (Ubuntu 24.04)
sudo iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 443 -j DNAT --to-destination 172.16.40.10:443
sudo iptables -A FORWARD -i eth0 -d 203.0.113.10 -p tcp --dport 443 -j ACCEPT
# Symptom: connection to 203.0.113.10 times out; FORWARD counter stays at zero
```

### After

```bash
# AFTER: filter matches the post-DNAT destination (Ubuntu 24.04)
sudo iptables -D FORWARD -i eth0 -d 203.0.113.10 -p tcp --dport 443 -j ACCEPT
sudo iptables -A FORWARD -i eth0 -d 172.16.40.10 -p tcp --dport 443 -m conntrack --ctstate NEW -j ACCEPT
sudo iptables -L FORWARD -n -v --line-numbers
```

What changed and why: the filter rule was written against the public address, but destination NAT rewrites it before filtering, so the rule never matched. The corrected rule matches `172.16.40.10`. After the change, generate a test connection and confirm the counter increments. Rollback: restore the saved `iptables-save` output. This scenario is explained fully in [[NAT-and-Firewall-Interaction]].

## Escalation and documentation

Record the failing flow, evidence, root cause, and fix in a troubleshooting log. Repeated issues indicate a design or process problem: unclear rule ownership, missing documentation, or changes without testing. Feed those observations into [[Firewall-Auditing]] and the architecture notes so the same problem does not recur.

## Verification checklist

1. Define the flow with exact addresses and ports.
2. Confirm the packet reaches the firewall with a capture.
3. Identify the first matching rule from ordered listings and counters.
4. Check state entries and NAT translations.
5. Check the endpoint service and host firewall.
6. Change one thing at a time and re-test.
7. Confirm rollback works and document the resolution.

## References

- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, September 2009. Accessed 2026-11-23.
- [iptables Manual](https://www.man7.org/linux/man-pages/man8/iptables.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [nftables Manual](https://www.man7.org/linux/man-pages/man8/nft.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [tcpdump Manual](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump project, current. Accessed 2026-11-23.
- [Cisco: Configuring IP Access Lists](https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
- [pfSense Documentation: State Table](https://docs.netgate.com/pfsense/en/latest/diagnostics/statetable/view.html) — Netgate, current. Accessed 2026-11-23.
- [Microsoft Learn: Get-NetFirewallRule](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallrule) — Microsoft, current. Accessed 2026-11-23.
