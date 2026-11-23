---
title: Firewall Configuration
aliases:
  - Host Firewall
  - ufw nftables iptables
  - Windows Defender Firewall Rules
tags:
  - system-security
  - hardening
  - firewall
  - linux
  - windows
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Firewall Configuration

> [!info]+ Key idea
>
> A host firewall decides which network packets may enter or leave a single machine. Hardening it means starting from a default-deny position, allowing only the traffic a role requires, understanding how rules are ordered and evaluated, and verifying the result from another host. Linux offers `ufw` for simplicity and `nftables` or `iptables` for full control; Windows uses Windows Defender Firewall with Advanced Security.

## What a host firewall does

A firewall inspects packets and applies rules that either accept, drop, or reject them. A host firewall runs on the machine it protects, which makes it useful even when network firewalls exist: it travels with the host, protects it on untrusted networks, and provides a second layer if perimeter controls fail.

Three decisions define a firewall policy:

- The default policy for traffic that matches no rule, usually accept or deny.
- The explicit rules that create exceptions.
- The order in which rules are evaluated, because many firewalls use the first matching rule.

A default-deny policy means anything not explicitly allowed is blocked. This is the fail-safe default principle from [[Fail-Safe-Defaults]] applied to networking. A default-allow policy is convenient but means every new service is automatically exposed.

> [!warning]+ Firewall changes are the most likely hardening change to cut access
>
> Enabling a default-deny policy or changing rule order can block SSH, RDP, DNS, or management traffic instantly. Work from a console or an existing session, take a snapshot, allow your own management source address first, and always write the reverse command before applying a rule. Test on a lab network such as `192.168.56.0/24` with dummy credentials. Never lock yourself out of a remote host.

## Rule evaluation and ordering

Different tools express order differently, but the logic is similar. The diagram below shows a typical evaluation path for an inbound packet.

```mermaid
flowchart TD
    A["Packet arrives at interface"] --> B{"Matches an existing connection?"}
    B -->|Yes| C["Accept via connection tracking"]
    B -->|No| D{"Matches a rule?"}
    D -->|Accept rule| E["Accept"]
    D -->|Drop or reject rule| F["Block"]
    D -->|No match| G{"Default policy"}
    G -->|Accept| E
    G -->|Drop| F
    C --> H["Service receives packet"]
    E --> H
```

Connection tracking, also called stateful inspection, lets a firewall automatically permit reply traffic for an established connection. This is why a default-deny inbound policy does not break outbound web browsing: replies to outbound requests are recognised as part of an existing connection.

Order matters because firewalls stop at the first match in many designs. A broad accept rule placed before a specific deny rule makes the deny ineffective. In `nftables`, chains have a policy and rules are evaluated in the order written; in `iptables`, chains are traversed in order with jumps; in Windows Defender Firewall, allow and block rules are evaluated with explicit block rules generally taking precedence, and profile and rule scope apply.

## Linux: `ufw` for straightforward policies

`ufw` (Uncomplicated Firewall) is a front end for `iptables` or `nftables`, depending on the distribution. It is the recommended starting point on Ubuntu hosts where the policy is simple.

```bash
# Syntax: sudo ufw COMMAND
# Privileges: root or sudo for all state-changing commands.

# Inspect current status:
sudo ufw status verbose

# Set defaults (do this before enabling):
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow a service by name and restrict the source:
sudo ufw allow from 192.168.56.0/24 to any port 22 proto tcp comment 'lab admin SSH'

# Allow a web service from anywhere:
sudo ufw allow 80/tcp comment 'lab web'

# Enable the firewall. WARNING: confirm your SSH rule first.
sudo ufw enable

# Verify:
sudo ufw status numbered
```

Common subcommands and flags:

- `allow`, `deny`, `reject` add rules; `deny` drops silently, `reject` sends an error response.
- `delete ALLOW 1` removes a rule by number or specification; use `status numbered` first.
- `from`, `to`, `port`, and `proto` narrow a rule to source, destination, port, and protocol.
- `comment` attaches a human-readable explanation, which is extremely useful in audits.
- `logging on` enables logging of blocked packets; check where logs go with `sudo ufw status verbose`.

Illustrative output:

```text
# Example output on Ubuntu 24.04 (illustrative)
$ sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    192.168.56.0/24  # lab admin SSH
80/tcp                     ALLOW IN    Anywhere         # lab web
```

Possible errors: `ERROR: need to specify a port number when using from` means the rule syntax is incomplete; enabling without an SSH allow rule on a remote host causes lockout. Verification: `sudo ufw status numbered` shows the active rules, and a connection test from an allowed and a blocked source confirms behaviour.

Rollback: `sudo ufw disable` turns the firewall off, which is a blunt but effective emergency measure; more precisely, `sudo ufw delete <number>` removes one rule. Disabling should be a documented emergency action, not the normal fix.

## Linux: `nftables` and `iptables` concepts

`nftables` is the modern Linux packet-filtering framework and the default backend on current distributions. It replaces the older `iptables`, `ip6tables`, `arptables`, and `ebtables` tools with a single tool and a cleaner syntax. `iptables` remains common in older systems and scripts.

Key concepts:

- A table holds chains and belongs to a family such as `ip`, `ip6`, `inet`, or `bridge`. The `inet` family handles IPv4 and IPv6 together.
- A chain is a list of rules, attached to a hook such as `input` (inbound to the host), `output` (outbound from the host), or `forward` (routed through the host).
- A rule matches packets and applies a verdict such as `accept`, `drop`, or `reject`.
- Sets allow many addresses or ports to be stored in one named object, which keeps rules short.

A minimal default-deny ruleset for a lab host:

```bash
# Purpose: create and load a simple nftables firewall. Root required.
# WARNING: ensure SSH from your management subnet is allowed before loading this.
sudo nft add table inet lab_filter
sudo nft add chain inet lab_filter input '{ type filter hook input priority 0; policy drop; }'
sudo nft add chain inet lab_filter output '{ type filter hook output priority 0; policy accept; }'
sudo nft add rule inet lab_filter input ct state established,related accept
sudo nft add rule inet lab_filter input iif lo accept
sudo nft add rule inet lab_filter input ip saddr 192.168.56.0/24 tcp dport 22 accept
sudo nft add rule inet lab_filter input tcp dport 80 accept

# View the active ruleset:
sudo nft list ruleset
```

Explanation of the rules in order:

1. A table named `lab_filter` is created in the `inet` family, covering IPv4 and IPv6.
2. The `input` chain is hooked to inbound traffic with policy `drop`, so unmatched packets are blocked.
3. The `output` chain has policy `accept`, so the host can initiate traffic and receive replies via connection tracking.
4. Established and related connections are accepted first, which handles reply traffic.
5. Loopback traffic (`iif lo`) is accepted so local services can talk to each other.
6. SSH from the lab management subnet is accepted.
7. HTTP on port 80 is accepted from any source.

Illustrative output of `sudo nft list ruleset` shows the same structure in declarative form. Possible errors: `Error: Could not process rule: File exists` means the table already exists; `Error: Could not process rule: No such file or directory` usually means a referenced chain or set is missing. Verification: list the ruleset, then test from allowed and blocked hosts with `ssh` or `curl`.

Rollback is to flush the table and delete it:

```bash
# Emergency rollback for the lab ruleset:
sudo nft flush table inet lab_filter
sudo nft delete table inet lab_filter
```

For persistence, rules are loaded from a file such as `/etc/nftables.conf` by the `nftables` service. Edit the file, validate with `sudo nft -c -f /etc/nftables.conf`, then reload. Validation before reload prevents a syntax error from leaving the host with no firewall. The file-level detail belongs to Module 3's [[Firewall-Rules]].

### `iptables` for legacy systems

`iptables` operates on separate tables for IPv4 and IPv6 (`ip6tables`) and uses chains such as INPUT, OUTPUT, and FORWARD in the `filter` table.

```bash
# Purpose: inspect legacy firewall rules. Privileges: root.
sudo iptables -L -n -v
sudo iptables -S

# A minimal IPv4 default-deny example. WARNING: allow SSH first on remote hosts.
sudo iptables -P INPUT DROP
sudo iptables -P OUTPUT ACCEPT
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A INPUT -s 192.168.56.0/24 -p tcp --dport 22 -j ACCEPT
```

Flags: `-L` lists rules, `-n` avoids name resolution, `-v` adds counters, `-S` prints rules as commands, `-P` sets a chain policy, `-A` appends a rule, `-m conntrack` selects the connection-tracking module, and `-j` gives the target verdict.

Possible errors: using `iptables` commands on a system where `nftables` is the backend requires the `iptables-nft` compatibility layer; mixing `iptables-legacy` and `iptables-nft` produces confusing results. Check with `sudo update-alternatives --config iptables` on Debian-family systems. Verification: `iptables -L -n -v` shows increasing packet counters on matching rules.

Rollback mirrors the commands:

```bash
sudo iptables -P INPUT ACCEPT
sudo iptables -F
```

Rule ordering in `iptables` is append order, so a broad ACCEPT before a specific DROP makes the DROP unreachable. Use `iptables -I CHAIN RULE NUMBER` to insert at a specific position and `-D` to delete.

## Windows: Windows Defender Firewall with Advanced Security

Windows Defender Firewall is a host firewall with profiles for Domain, Private, and Public networks. Each profile has its own default inbound and outbound behaviour and rule set. The Public profile should be the strictest because it applies on untrusted networks.

Inspect the current state with PowerShell:

```powershell
# Purpose: show firewall profile settings.
# Syntax: Get-NetFirewallProfile [-Name <profile>]
# Privileges: none to read; administrator to change.
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction

# List active inbound rules:
Get-NetFirewallRule -Direction Inbound -Enabled True |
    Select-Object DisplayName, Action, Profile, LocalPort
```

Illustrative output:

```text
# Example output on Windows Server 2022 (illustrative)
Name    Enabled DefaultInboundAction DefaultOutboundAction
----    ------- -------------------- ---------------------
Domain  True    Block                Allow
Private True    Block                Allow
Public  True    Block                Allow
```

Create a rule with `New-NetFirewallRule`:

```powershell
# WARNING: confirm the management path before restricting traffic.
# Purpose: allow SSH from the lab management subnet on the Domain profile.
# Privileges: run PowerShell as administrator.
New-NetFirewallRule -DisplayName 'Lab SSH from management' `
    -Direction Inbound -Action Allow -Protocol TCP -LocalPort 22 `
    -RemoteAddress 192.168.56.0/24 -Profile Domain `
    -Description 'Lab rule CHG-0142'

# Verify:
Get-NetFirewallRule -DisplayName 'Lab SSH from management' | Format-List *
```

Important parameters:

- `-Direction Inbound` or `Outbound` chooses the traffic direction.
- `-Action Allow` or `Block` sets the verdict.
- `-Protocol` and `-LocalPort` identify the traffic; `-RemoteAddress` and `-LocalAddress` scope it.
- `-Profile` limits which network profiles the rule applies to.
- `-Program` scopes a rule to an executable path, and `-Service` to a Windows service, which is more precise than a port alone.
- `-Enabled False` creates a disabled rule for later activation.

Illustrative verification output:

```text
# Example output on Windows Server 2022 (illustrative)
DisplayName      : Lab SSH from management
Direction        : Inbound
Action           : Allow
Enabled          : True
Profile          : Domain
LocalPort        : 22
RemoteAddress    : 192.168.56.0/24
```

Possible errors: "Access is denied" without elevation; a rule with a conflicting Block rule may not have the intended effect, so review `Get-NetFirewallRule` and the Windows Defender Firewall console. Verification: test from an allowed source and a blocked source, and check the firewall log if enabled.

Rollback for a created rule:

```powershell
Remove-NetFirewallRule -DisplayName 'Lab SSH from management'
```

For a policy change, set the profile back with `Set-NetFirewallProfile -Name Domain -DefaultInboundAction Allow`, but treat this as an emergency step because it widens exposure.

Local Security Policy and Group Policy can define firewall settings centrally, which is how a baseline is enforced across many hosts; see [[Secure-System-Baselines]]. Windows Defender Firewall is distinct from Microsoft Defender Antivirus: the former filters network traffic, the latter detects malware, and both are part of Windows Security. Module 6 covers the detection side.

## Comparing the tools

| Tool | Platform | Strength | Limitation |
|---|---|---|---|
| `ufw` | Debian/Ubuntu Linux | Simple, readable, quick for basic policies | Limited expressiveness for complex rules |
| `nftables` | Modern Linux | Full control, IPv4/IPv6 together, sets, fast | Steeper syntax; mistakes can cut access |
| `iptables` | Older Linux and scripts | Widely understood, large body of examples | Separate IPv4/IPv6; legacy on current systems |
| Windows Defender Firewall | Windows | Profiles, GUI and PowerShell, service and program scoping | Rule interactions need careful review |

## Security analysis and common mistakes

A firewall reduces reachability but does not fix a vulnerable service. It is one layer of [[Defense-in-Depth]]. A default-deny inbound policy with a small allowlist is highly effective against opportunistic scanning, but it cannot stop an attacker who comes from an allowed source with valid credentials.

Mistakes to avoid:

- Enabling a default-deny policy before adding the rule that preserves your own access.
- Creating broad allow rules "temporarily" and never removing them.
- Forgetting IPv6, so a host is exposed over IPv6 while IPv4 is filtered.
- Allowing a whole subnet when a single address would do.
- Assuming rule order does not matter.
- Ignoring outbound filtering in high-security environments, where it can limit command-and-control traffic.
- Not saving a working ruleset before experimenting, so recovery requires guesswork.

## Verification checklist

Every firewall change should end with:

1. A configuration read-back: `ufw status`, `nft list ruleset`, `iptables -S`, or `Get-NetFirewallRule`.
2. A positive test from an allowed source, confirming the service works.
3. A negative test from a blocked source, confirming the traffic is denied.
4. A log check showing the expected allowed and blocked events, as described in [[Logging-and-Auditing]].
5. Evidence saved to the change record, including the baseline control ID.

## Summary

Host firewalls implement default-deny policies by dropping unmatched traffic and allowing explicit exceptions. Use `ufw` for simple Linux policies, `nftables` for full control, `iptables` on legacy systems, and Windows Defender Firewall profiles and `New-NetFirewallRule` on Windows. Understand rule order and connection tracking, allow your management path first, keep a rollback ready, and verify from both allowed and blocked sources.

## References

- [UFW (Ubuntu Community Help Wiki)](https://help.ubuntu.com/community/UFW) — Ubuntu community documentation / Canonical, current. Accessed 2026-11-23.
- [nftables(8) manual page](https://man7.org/linux/man-pages/man8/nft.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [iptables(8) manual page](https://man7.org/linux/man-pages/man8/iptables.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Windows Defender Firewall with Advanced Security overview](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/) — Microsoft Learn, current. Accessed 2026-11-23.
- [New-NetFirewallRule (NetSecurity)](https://learn.microsoft.com/en-us/powershell/module/netsecurity/new-netfirewallrule) — Microsoft Learn, current. Accessed 2026-11-23.
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, 2009. Accessed 2026-11-23.
