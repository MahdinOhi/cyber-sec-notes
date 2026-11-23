---
title: Firewall Rules
aliases:
  - Host Firewall Rule Design
  - nftables and Defender Firewall Rules
tags:
  - system-security
  - secure-configuration
  - firewall
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Firewall Rules

> [!info]+ Key idea
>
> A host firewall controls which network connections are allowed in and out. Secure rule design starts from a default-deny posture, adds only the specific traffic the host needs, and verifies the effective rules. Rules are easier to reason about when they are few, explicit, and documented.

## Version assumptions

Assume Ubuntu 24.04 LTS with nftables 1.0.7 or ufw 0.36.2, or Windows Server 2022 with the `NetSecurity` PowerShell module. Syntax differs between nftables and the older iptables, and ufw is a frontend that generates nftables rules. Check with `nft --version`, `ufw version`, and `Get-NetFirewallRule`.

> [!warning]+ Options differ by version
>
> nftables replaced iptables as the default Linux backend in recent distributions. Rules written for iptables are not directly valid in nftables. Do not mix nftables and ufw management on the same host; choose one tool and use it consistently.

## Rule design principles

Good firewall rules follow a small set of rules.

- Default deny inbound: block everything that is not explicitly allowed.
- Explicit allow: list the exact protocol, port, and source range for each permitted service.
- Specific sources: prefer a known subnet such as `192.168.56.0/24` over `any`.
- Logging: log dropped traffic so you can detect scanning and troubleshoot legitimate blocks.
- Order: place specific rules before broad rules, because many firewalls evaluate top-down and stop at the first match.
- Documentation: add comments explaining why each rule exists.

The diagram shows a typical decision path for an inbound packet.

```mermaid
flowchart TD
    P["Inbound packet arrives"] --> E{"Established or related connection?"}
    E -->|Yes| A["Accept"]
    E -->|No| LP{"Loopback interface?"}
    LP -->|Yes| A
    LP -->|No| R{"Matches an allow rule: port, protocol, source?"}
    R -->|Yes| A
    R -->|No| DR["Drop and log"]
```

The important detail is that established connections are accepted first, so return traffic for outbound requests works without a rule per connection. This is the stateful behavior of modern firewalls.

## Linux: ufw

ufw (Uncomplicated Firewall) is a frontend that makes nftables rules easier to manage. It is a good choice for a single host.

INSECURE example, a permissive default:

```bash
# Insecure: allow everything inbound
sudo ufw default allow incoming
sudo ufw enable
```

SECURE replacement:

```bash
# Secure ufw configuration on Ubuntu 24.04
sudo ufw reset
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.56.0/24 to any port 22 proto tcp comment 'lab SSH'
sudo ufw logging on
sudo ufw enable
sudo ufw status verbose
```

What changed and why:

- `default deny incoming` blocks unsolicited inbound traffic; forgotten services stay closed.
- `default allow outgoing` lets the host reach updates; a stricter outbound policy is an advanced option.
- The SSH rule allows TCP 22 only from the lab subnet, reducing exposure compared with allowing the world.
- `logging on` records denied packets.
- `ufw reset` clears existing rules so the result is deterministic; run it only on a host you can access locally.

Expected result: `ufw status verbose` shows a deny incoming default, an allow outgoing default, and the single SSH rule. Common error: enabling ufw before adding your SSH rule, which cuts your connection. Add the rule first and keep a session open.

## Linux: nftables rule file

For more control, nftables uses a rule file. The following is a complete, commented example for a lab host.

INSECURE example, an nftables table that accepts everything:

```text
# Insecure nftables fragment
table inet filter {
  chain input {
    type filter hook input priority 0; policy accept;
  }
}
```

SECURE replacement:

```text
# /etc/nftables.conf (secure lab host example)
#!/usr/sbin/nft -f
flush ruleset

table inet filter {
  chain input {
    type filter hook input priority 0; policy drop;

    # Accept loopback traffic
    iif "lo" accept

    # Accept return traffic for connections this host initiated
    ct state established,related accept

    # Drop clearly invalid packets
    ct state invalid drop

    # Allow SSH only from the lab subnet
    ip saddr 192.168.56.0/24 tcp dport 22 ct state new accept

    # Allow ICMP echo for diagnostics
    ip protocol icmp icmp type echo-request accept

    # Log and drop anything else
    log prefix "nft-drop: " flags all counter
    counter drop
  }

  chain forward {
    type filter hook forward priority 0; policy drop;
  }

  chain output {
    type filter hook output priority 0; policy accept;
  }
}
```

What changed and why:

- The input policy moved from `accept` to `drop`, implementing default deny.
- `ct state established,related accept` handles replies to outbound connections, so ordinary web browsing and package updates work.
- `ct state invalid drop` discards malformed or unexpected packets early.
- The SSH rule is scoped to a source subnet and to new connections.
- `forward` is dropped because the host is not a router.
- A final `log` then `counter drop` provides evidence of blocked traffic and counters for troubleshooting.

Required privileges: root. Apply and verify:

```bash
sudo nft -c -f /etc/nftables.conf     # syntax check only
sudo systemctl reload nftables
sudo nft list ruleset
sudo nft list chain inet filter input
```

Expected result: the `list` commands show the loaded chains and rules with counters. Common errors: losing SSH access if the source subnet is wrong, or flushing a ruleset that another service depends on. Test with `nft -c`, keep a session open, and consider a scheduled reload of a known-good file as a safety net.

> [!warning+] Network-interrupting change
>
> A firewall policy change can cut all remote access. Validate syntax first, keep an existing session open, and use an out-of-band console for important hosts. Never experiment on a production firewall.

## Windows Defender Firewall rules via PowerShell

The `NetSecurity` module manages Defender Firewall with Advanced Security. Profiles (Domain, Private, Public) each have defaults and a rule set.

INSECURE example, firewall disabled or default inbound allow:

```powershell
# Insecure: firewall off for a profile
Set-NetFirewallProfile -Profile Public -Enabled False
```

SECURE replacement:

```powershell
# Secure baseline: all profiles on, inbound blocked by default
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled True -DefaultInboundAction Block -DefaultOutboundAction Allow -LogBlocked True
# Allow lab SSH from the lab subnet
New-NetFirewallRule -DisplayName 'Lab SSH' -Direction Inbound -Protocol TCP -LocalPort 22 -RemoteAddress 192.168.56.0/24 -Action Allow -Profile Domain,Private
# Verification
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, LogBlocked
Get-NetFirewallRule -DisplayName 'Lab SSH' | Select-Object DisplayName, Enabled, Direction, Action
```

What changed and why:

- All three profiles are enabled with a block inbound default, so there is no unfiltered profile.
- `LogBlocked True` records dropped packets for troubleshooting and detection.
- `New-NetFirewallRule` allows only TCP 22 from a specific subnet and only on Domain and Private profiles; Public remains closed.
- The verification commands display the effective profile and rule state.

Required privileges: administrator. Expected result: the profiles show enabled and block defaults, and the rule is listed. Common errors: a rule scoped to the wrong profile, so it does not apply when the network category changes, or forgetting that a domain GPO may override local rules. See [[Network-Configuration]] for profile assignment.

To remove a lab rule:

```powershell
Remove-NetFirewallRule -DisplayName 'Lab SSH'
```

## Rule review and maintenance

Firewall rules accumulate over time. Review them periodically.

- Delete rules for services that no longer exist.
- Replace broad `any` sources with specific ranges.
- Check for duplicate or conflicting rules.
- Confirm that each rule still has a documented owner and purpose.
- Test rules from a second host on the lab network, not only from the firewall host itself.

## Summary

Secure firewall rules use a default-deny inbound posture with a small number of explicit, documented allow rules scoped by protocol, port, source, and profile. Linux offers ufw for simplicity and nftables for control; both should be validated with a syntax check before loading. Windows uses profile defaults and `New-NetFirewallRule` with PowerShell. In every case, keep a session open during changes, verify effective rules, and review them regularly to prevent rule sprawl.

## References

- [nftables documentation](https://wiki.nftables.org/wiki-nftables/index.php/Main_Page) — nftables project, current. Accessed 2026-11-23.
- [Ubuntu UFW documentation](https://documentation.ubuntu.com/server/how-to/security/install-ufw/) — Canonical, current. Accessed 2026-11-23.
- [Microsoft Learn — NetSecurity module](https://learn.microsoft.com/en-us/powershell/module/netsecurity/) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn — Set-NetFirewallProfile](https://learn.microsoft.com/en-us/powershell/module/netsecurity/set-netfirewallprofile) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn — New-NetFirewallRule](https://learn.microsoft.com/en-us/powershell/module/netsecurity/new-netfirewallrule) — Microsoft, current. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
