---
title: Host-Based Firewalls
aliases:
  - Host Firewall
  - Personal Firewall
tags:
  - system-security
  - endpoint-security
  - firewall
  - networking
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Host-Based Firewalls

> [!info]+ Key idea
>
> A host-based firewall filters network traffic on a single device, using that device's own operating system. It complements a network firewall by following the machine wherever it goes and by controlling traffic that never leaves the host. Good policy design starts with a default-deny stance and makes deliberate, documented exceptions.

This note explains how host firewalls differ from network firewalls, how Windows Defender Firewall profiles work, how to configure Linux with ufw and nftables, and how to design a policy that protects without causing outages. For the broader attack-surface reduction context, see [[Firewall-Configuration]] and [[Introduction-to-System-Hardening]].

---

## Host firewall versus network firewall

Both kinds of firewall make allow/deny decisions about network traffic, but they operate at different places and see different things.

| Property | Network firewall | Host firewall |
|---|---|---|
| Location | Dedicated appliance or virtual appliance in the network | Software on each endpoint |
| Scope | Protects many devices behind it | Protects one device |
| Follows the device | No | Yes, including on hotel or home networks |
| Sees local traffic | Usually not | Yes, including traffic between local processes and services |
| Depends on device state | No | Yes: OS, user, and application context available |
| Failure impact | Can affect many users | Usually affects one device |
| Management | Central appliance policy | OS policy, often distributed by management tools |

The two are complementary. A network firewall can stop traffic before it reaches a vulnerable service; a host firewall still protects the device when it is outside the network perimeter or when an attacker is already inside. This is a direct application of [[Defense-in-Depth]].

> [!note]+ A common misconception
>
> "We have a corporate firewall, so host firewalls are unnecessary." A laptop that connects to a coffee-shop network has left the corporate firewall behind. Host firewalling is what protects it there.

---

## How a host firewall makes decisions

A host firewall evaluates packets or connections against an ordered set of rules. A rule typically specifies:

- Direction: inbound or outbound.
- Protocol and ports: for example TCP destination port 22.
- Source and destination addresses or interfaces.
- Network profile or zone: for example Private on Windows.
- Application or process identity on some platforms.
- Action: allow, block, or drop.

Most implementations use a default action when no rule matches. A default-allow policy is convenient but weak; a default-deny policy is stronger but requires you to enumerate the traffic you need.

Rules are usually first-match, so order matters. A broad allow rule placed before a specific deny rule can accidentally open a path. Always verify the effective rules, not just the rule you think you added.

```mermaid
flowchart TD
    P["Packet or connection arrives"] --> D{"Direction and interface?"}
    D --> R{"Matches an explicit rule?"}
    R -->|"Yes"| ACT["Apply rule action: allow or block"]
    R -->|"No"| DEF["Apply default policy for the zone"]
    ACT --> LOG["Log if logging enabled"]
    DEF --> LOG
```

The diagram highlights two operational truths: default policy decides everything unmatched, and logging only happens if it is enabled. Without logging, a block can be invisible and confusing.

---

## Windows Defender Firewall profiles

Windows Defender Firewall (built into Windows) organises settings into three profiles:

- Domain: applied when the device is connected to a network where it can authenticate to a domain controller.
- Private: applied on a trusted network such as home or work, chosen by the user or administrator.
- Public: applied on untrusted networks such as cafés and airports. It is the most restrictive by default.

Each profile has its own enabled state, default inbound action, default outbound action, and rule set. A rule can be scoped to one or more profiles. This design lets a machine allow file sharing at home while blocking it on public Wi-Fi.

> [!important]+ Profile detection matters
>
> If a device is on a network it cannot identify as domain, it may fall back to Public and suddenly block expected traffic. When troubleshooting "the firewall broke the app", check the active profile first.

### Inspect profiles

```powershell
# Show the state and defaults for all three profiles
Get-NetFirewallProfile |
    Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction |
    Format-Table -AutoSize
```

Purpose: `Get-NetFirewallProfile` reads the firewall configuration for Domain, Private, and Public profiles. The selected fields show whether each profile is enabled and what it does with unmatched traffic.

Privileges: reading works for normal users; changing requires elevation. Illustrative output (lab VM):

```text
Name    Enabled DefaultInboundAction DefaultOutboundAction
----    ------- -------------------- ---------------------
Domain  True    Block                Allow
Private True    Block                Allow
Public  True    Block                Allow
```

Interpretation: inbound traffic is blocked by default in all profiles, outbound is allowed. That is a common and sensible baseline. Possible errors: `The term 'Get-NetFirewallProfile' is not recognized` on very old Windows versions; use the `netsh advfirewall` legacy command there. Verification: compare the output before and after any policy change.

### Add a rule safely

The following command opens a lab port only on the Domain profile. Read the warning before running it.

```powershell
# Allow inbound TCP 8080 on the Domain profile only
New-NetFirewallRule -DisplayName 'LabApp TCP 8080' `
    -Direction Inbound -Action Allow -Protocol TCP `
    -LocalPort 8080 -Profile Domain
```

- `New-NetFirewallRule` creates a rule object.
- `-DisplayName` is the human-readable name shown in the console.
- `-Direction Inbound` applies to traffic entering the host.
- `-Action Allow` permits matching traffic; use `Block` to deny explicitly.
- `-Protocol TCP` and `-LocalPort 8080` define the match.
- `-Profile Domain` limits the rule so it does not open the port on public networks.
- The backtick continues the command across lines.

Privileges: elevated PowerShell. Expected output: a rule object with `Enabled : True`. Verification:

```powershell
Get-NetFirewallRule -DisplayName 'LabApp TCP 8080' |
    Select-Object DisplayName, Enabled, Direction, Action, Profile
```

Removal (rollback): `Remove-NetFirewallRule -DisplayName 'LabApp TCP 8080'`.

> [!warning]+ Avoid locking yourself out
>
> Changing firewall rules over a remote desktop or SSH connection can cut your own session. Use the physical or console session, or add a rule allowing your management address before tightening defaults. Always keep a rollback command ready.

### A note on Windows firewall logging

Dropped packets are not logged by default for every profile. Enabling logging is useful in a lab but produces large files. Use the Windows Defender Firewall advanced settings or the documented `Set-NetFirewallProfile` logging parameters, and record your original values first.

---

## Linux host firewalls

Linux packet filtering is implemented in the kernel by netfilter. The modern command-line tool for managing it is nftables; Ubuntu also ships ufw (Uncomplicated Firewall) as a simpler frontend. The Ubuntu firewall documentation describes ufw as intended mainly for host-based firewalls, which is exactly our use case.

### ufw: the simple option

Assumed OS: Ubuntu 24.04 LTS. ufw is disabled by default after installation.

```bash
# Show current status and defaults
sudo ufw status verbose

# Set sensible defaults: deny incoming, allow outgoing
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow SSH from the lab management subnet only
sudo ufw allow proto tcp from 192.168.56.0/24 to any port 22

# Preview rules before enabling (safe: does not apply them)
sudo ufw --dry-run allow http

# Enable the firewall, then verify
sudo ufw enable
sudo ufw status verbose
```

Purpose and flags:

- `ufw status verbose` shows whether the firewall is active, the default policies, and the current rules.
- `default deny incoming` sets the fallback action for unsolicited inbound traffic.
- `default allow outgoing` permits the machine to initiate connections, which keeps updates and DNS working.
- `allow proto tcp from <network> to any port 22` restricts SSH to the lab management subnet. Restricting by source is much stronger than allowing the whole world.
- `--dry-run` prints the rules that would be added without applying them. This is a valuable safety habit.
- `enable` activates the firewall at boot and now.
- `status verbose` is the verification step.

Illustrative output (lab VM):

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    192.168.56.0/24
```

Possible errors: `Command may disrupt existing ssh connections. Proceed with operation (y|n)?` appears when enabling over SSH; confirm you have an allowed rule first. If you lose access, use the VM console. Verification: from another lab host, confirm the allowed service works and a blocked port does not.

Useful extras from the Ubuntu documentation: `sudo ufw logging on`, `sudo ufw status numbered` (to see rule numbers), `sudo ufw delete <number>` (to remove a numbered rule), and application profiles under `/etc/ufw/applications.d` used with `sudo ufw allow <profile>`.

### nftables: the modern native tool

nftables replaces the older iptables tools and can handle IPv4, IPv6, and bridges in one ruleset. Commands modify the kernel ruleset immediately, so mistakes can break connectivity. A safer approach is to write a ruleset file and load it with `nft -f`.

```bash
# Inspect the current ruleset first
sudo nft list ruleset

# Create a minimal lab ruleset file (text editor of your choice)
sudo tee /etc/nftables.conf > /dev/null <<'EOF'
#!/usr/sbin/nft -f
flush ruleset

table inet filter {
  chain input {
    type filter hook input priority 0; policy drop;
    ct state established,related accept
    ct state invalid drop
    iif lo accept
    tcp dport 22 ip saddr 192.168.56.0/24 accept
  }
  chain forward {
    type filter hook forward priority 0; policy drop;
  }
  chain output {
    type filter hook output priority 0; policy accept;
  }
}
EOF

# Validate syntax by loading it; verify afterwards
sudo nft -f /etc/nftables.conf
sudo nft list ruleset
```

Explanation of the ruleset:

- `flush ruleset` removes existing rules so the file defines the complete desired state. This is destructive if the file is incomplete, so keep a backup with `sudo nft list ruleset > ~/nft-backup.rules` first.
- `table inet filter` creates a table that handles both IPv4 and IPv6.
- `chain input { type filter hook input priority 0; policy drop; ... }` creates the inbound chain with a default drop.
- `ct state established,related accept` allows replies to connections the host initiated, so outbound web requests keep working.
- `ct state invalid drop` discards packets that connection tracking considers invalid.
- `iif lo accept` allows loopback traffic, which local services need.
- `tcp dport 22 ip saddr 192.168.56.0/24 accept` permits SSH only from the lab management subnet.
- The forward chain drops transit traffic, which is correct for an endpoint that is not a router.
- The output chain accepts outbound traffic.

Privileges: root. Expected output: `nft list ruleset` prints the table and chains you defined. Possible errors: syntax errors at load time mean no rules were applied, which is safer than a partial load; `Permission denied` means you forgot `sudo`. Security implication: a `policy drop` input chain with no established-connection rule would break DNS and updates. Verification: test allowed and blocked traffic from another lab VM, then confirm the rules survived a reboot according to your distribution's nftables service setup.

> [!warning]+ Take a snapshot before firewall work
>
> Host firewall changes can sever remote access instantly. On a lab VM, take a snapshot first. On a managed fleet, stage changes through a test group and keep an out-of-band path to the device.

---

## Policy design principles

A good host firewall policy is small, explicit, and documented.

1. Choose a default stance. For most endpoints: deny inbound, allow outbound, with a short list of exceptions.
2. Restrict by source where possible. Allowing a port from one management subnet is far safer than allowing it from anywhere.
3. Prefer profiles or zones. On Windows, scope rules to Domain or Private and avoid Public exceptions unless necessary.
4. Allow only what the host needs to be. A workstation usually needs no inbound services at all; a web server needs specific ones.
5. Control outbound traffic deliberately on high-value hosts. Blocking arbitrary outbound connections can stop command-and-control traffic, but it requires careful planning for updates and DNS.
6. Log and review. Logging blocked traffic reveals both attacks and misconfigurations.
7. Document and review exceptions. Every allow rule should have an owner, a reason, and a review date.
8. Test and verify. Confirm the rule works as intended and that nothing important broke.

Common mistakes include leaving a broad allow rule after troubleshooting, enabling a firewall remotely without an access rule, forgetting loopback, and assuming a rule applies to all profiles when it does not.

---

## Advanced considerations

- Application-aware rules: Windows can scope rules to a specific executable, which is more precise than a port alone. [[Application-Control]] provides the complementary execution policy.
- Dynamic rules: some products create temporary rules in response to an EDR alert, for example blocking an address for one hour. Ensure these expire and are audited.
- IPv6 parity: a policy that filters IPv4 but ignores IPv6 leaves an open path. nftables handles both in one table; check Windows rules cover both where relevant.
- Container and virtual interfaces: Docker and virtual adapters create interfaces that may bypass naive rules. Scope rules to interfaces explicitly.
- Roaming devices: a laptop moves between networks; profile or zone logic must be robust. Test on a network the device has never seen.
- Central management: enterprise endpoint firewalls are usually configured through Group Policy or a management console so local users cannot weaken them. Audit local changes.

---

## Where to go next

Continue with [[Application-Control]] to decide what may run, [[Endpoint-Threat-Landscape]] for the traffic patterns attackers use, and [[Host-Logging]] for firewall log handling. Module 2's [[Firewall-Configuration]] introduces the broader concepts; this note focuses on the endpoint implementation.

---

## References

- [Microsoft Learn: Windows Firewall documentation](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Get-NetFirewallProfile](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallprofile) — Microsoft, current. Accessed 2026-11-23.
- [Ubuntu Server Documentation: Firewall](https://documentation.ubuntu.com/server/how-to/security/firewalls/) — Canonical, current. Accessed 2026-11-23.
- [Ubuntu Community Help: UncomplicatedFirewall](https://help.ubuntu.com/community/UFW) — Ubuntu community, current. Accessed 2026-11-23.
- [nftables project documentation](https://www.nftables.org/) — nftables project, current. Accessed 2026-11-23.
- [CIS Controls Version 8](https://www.cisecurity.org/controls/v8) — Center for Internet Security, 2021. Accessed 2026-11-23.
