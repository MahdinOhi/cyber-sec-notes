---
title: Configure Windows Firewall Network Lab
aliases:
  - Windows Defender Firewall Lab
  - Windows Firewall Network Configuration
tags:
  - network-security
  - firewalls
  - windows
  - powershell
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Configure Windows Firewall Network Lab

> [!info]+ Key idea
>
> Windows Defender Firewall with Advanced Security filters traffic per network profile and supports precise inbound and outbound rules. In this lab you inspect the current ruleset, create scoped rules with PowerShell, understand how block rules override allow rules, and keep a rollback path so an RDP rule change cannot lock you out of the VM.

## Title

Configuring Windows Defender Firewall on a lab VM: profiles, scoped rules, rule precedence, and console-based rollback.

## Objective

By the end of this lab you will be able to:

1. Explain Windows firewall profiles (Domain, Private, Public) and when each applies.
2. Inspect existing rules with `Get-NetFirewallRule` and `Get-NetFirewallProfile`.
3. Create inbound and outbound rules with `New-NetFirewallRule`, scoped by address and port.
4. Explain the precedence of block and allow rules and read effective rules with `Get-NetFirewallRule` and the Windows Firewall with Advanced Security console.
5. Disable or remove rules from the hypervisor console or an alternate administrative session if Remote Desktop is blocked.

The theory behind this lab is in [[Firewall-Rules]], [[Host-Based-Firewalls]], and [[Firewall-Rule-Ordering]].

## Difficulty

Intermediate. Windows PowerShell syntax is verbose but readable; the main challenge is understanding precedence and profiles.

## Learning Outcomes

After this lab you can identify which profile is active on a network interface, create a rule that allows a service only from a management address, predict whether a block or allow rule wins, export a before-and-after ruleset for comparison, and recover from a rule that blocks Remote Desktop or WinRM.

## Prerequisites

- Basic Windows networking: IP addresses, TCP/UDP ports, and the concept of a network profile.
- [[Create-Linux-Firewall-Rules]] for general firewall concepts (helpful, not required).
- PowerShell basics: running as Administrator, piping objects, and using `Get-`/`New-` cmdlets.
- Hypervisor console access to the Windows VM; do not rely only on RDP.

## Required Tools

- Two VMs on a host-only network: `win-host` (Windows 11 23H2 or Server 2022, `192.168.56.20`) and `mgmt-vm` (Linux or Windows, `192.168.56.10`).
- Windows Defender Firewall with Advanced Security (built in) and PowerShell 5.1 or 7.x running as Administrator.
- Optional: `Test-NetConnection` (built in) and `pktmon` or Wireshark on the management VM for verification.
- Hypervisor console and snapshot capability.
- Dummy credentials `labuser` / `Lab-Only-Password-123`.

## Lab Environment

> [!warning]+ Isolation and lockout warning
>
> Take a snapshot (`fw-win-clean`) before changing rules and keep the VM console open. Use only `192.168.56.0/24` and the dummy credentials `labuser` / `Lab-Only-Password-123`. Never apply experimental firewall rules to a production Windows host or a third-party system. A rule that blocks RDP or WinRM can end your only remote session; verify rules from the console and know how to disable the firewall profile before making risky changes. Test only inside the lab; never target public IPs.

The lab network is recognised as Private so that file and printer sharing rules can be used as examples, but you will create explicit custom rules rather than relying on built-in groups.

## Network Topology

```mermaid
flowchart LR
    M["mgmt-vm 192.168.56.10"] -->|"RDP 3389 allowed"| W["win-host 192.168.56.20<br/>Windows Firewall"]
    T["test-vm 192.168.56.30"] -->|"RDP 3389 blocked"| W
    W --> P["Active profile: Private"]
    Note["Block rules take precedence<br/>over allow rules at the same layer"]
```

The diagram emphasises two points: rules are scoped by source address, and block rules win over allow rules, which is the opposite of many Linux firewalls' first-match behaviour.

## IP Addressing Plan

| Role | Hostname | IP address | Rule outcome | Purpose |
|---|---|---|---|---|
| Management | `mgmt-vm` | `192.168.56.10` | RDP allowed | Administrative access |
| Windows host | `win-host` | `192.168.56.20` | rules applied here | Protected machine |
| Untrusted test | `test-vm` | `192.168.56.30` | RDP blocked | Negative test |
| Lab service | `win-host` | `tcp/8080` | allowed from mgmt only | Demonstrates scoped allow |

All addresses are private and confined to `192.168.56.0/24`.

## Safety Requirements

- Snapshot before changing rules and confirm you can restore it from the hypervisor console.
- Keep an interactive console session open; do not depend solely on RDP or WinRM.
- Use `New-NetFirewallRule` with `-RemoteAddress` so rules are least privilege, and verify with `Get-NetFirewallRule` before enabling any broad block.
- Never run `Set-NetFirewallProfile -Enabled False` on a machine outside the lab; here it is the rollback control.
- Use only private addresses and the dummy credentials `labuser` / `Lab-Only-Password-123`.
- Do not test against public IPs or third-party systems.

## Initial Configuration

Open PowerShell as Administrator on `win-host` and record the baseline:

```bash
# Purpose: inspect active profiles and export the current ruleset.
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction | Format-Table -AutoSize
Get-NetFirewallRule | Select-Object -First 10 Name, DisplayName, Direction, Action, Enabled | Format-Table -AutoSize
Get-NetFirewallRule | Export-Csv -Path "$env:USERPROFILE\fw-before.csv" -NoTypeInformation
```

The first command lists the three profiles; `DefaultInboundAction` is usually `Block` and `DefaultOutboundAction` is `Allow` on a standard installation. `Export-Csv` creates a before-state for comparison. Requires an elevated PowerShell session; without it you get `Access is denied`.

Identify the active profile:

```powershell
# Purpose: see which profile the lab adapter is using.
Get-NetConnectionProfile | Select-Object InterfaceName, NetworkCategory
```

Expected output shows `NetworkCategory : Private` for the lab adapter. If it shows `Public`, set it for the lab only with `Set-NetConnectionProfile -InterfaceAlias "Ethernet" -NetworkCategory Private`.

## Step-by-Step Procedure

1. From `mgmt-vm`, confirm RDP connectivity: `Test-NetConnection -ComputerName 192.168.56.20 -Port 3389` (or `nc -vz` from Linux). It should succeed if Remote Desktop is enabled.
2. On `win-host`, create a scoped allow rule for RDP from the management IP (see Scripts).
3. Create an allow rule for a lab service on TCP 8080 from the management IP.
4. Create a block rule for RDP from the untrusted test IP and place it in the ruleset.
5. Verify with `Get-NetFirewallRule -DisplayName "Lab *"` that all three rules exist and are enabled.
6. From `mgmt-vm`, re-test RDP — it must still work. From `test-vm`, RDP must fail. This is the safety checkpoint and the negative test.
7. Create a broad block rule for RDP from any address temporarily, observe that it overrides the allow, then remove it immediately from the console. This demonstrates precedence.
8. Export the after-state with `Get-NetFirewallRule | Export-Csv ... fw-after.csv` and compare with `fw-before.csv` in PowerShell using `Compare-Object`.
9. Open Windows Firewall with Advanced Security (`wf.msc`) and visually confirm the custom rules and their scope columns.
10. Rollback exercise: remove the three lab rules with `Remove-NetFirewallRule` and confirm the ruleset matches the baseline. If RDP is ever blocked, use the console to run `Set-NetFirewallProfile -Profile Private -Enabled False` as an emergency measure.

## Commands

| Command | Purpose | Syntax and key flags | Privileges | Expected output / errors |
|---|---|---|---|---|
| `Get-NetFirewallProfile` | List profile settings | pipe to `Select-Object` to narrow | Administrator for changes | Table of Domain/Private/Public settings |
| `Get-NetFirewallRule` | List firewall rules | `-DisplayName`, `-Direction`, `-Action` filter | Administrator for changes | Rule objects; empty if filters match nothing |
| `New-NetFirewallRule` | Create a rule | `-DisplayName`, `-Direction Inbound`, `-Action Allow\|Block`, `-Protocol TCP`, `-LocalPort`, `-RemoteAddress`, `-Profile` | Administrator | Object describing the new rule |
| `Set-NetFirewallRule` | Modify a rule | `-Enabled True\|False`, `-RemoteAddress` | Administrator | No output on success |
| `Remove-NetFirewallRule` | Delete a rule | `-DisplayName` or `-Name` | Administrator | Confirmation prompt unless `-Confirm:$false` |
| `Enable-NetFirewallRule` / `Disable-NetFirewallRule` | Toggle a rule | `-DisplayName` | Administrator | No output |
| `Get-NetFirewallAddressFilter` | Show a rule's address scope | `-AssociatedFirewallRuleName` | Administrator | Remote and local address lists |
| `Test-NetConnection` | Test a TCP port | `-ComputerName`, `-Port` | User | `TcpTestSucceeded : True/False` |
| `Set-NetFirewallProfile -Enabled False` | Emergency disable | `-Profile Private` targets one profile | Administrator | No output — lab rollback only |

Verification after each command: re-run `Get-NetFirewallRule -DisplayName "Lab *"` and `Test-NetConnection` from the appropriate source. A rule that appears but does not work usually has the wrong profile or remote address.

## Scripts

Save as `C:\Users\labuser\Documents\configure-fw.ps1` and run from an elevated PowerShell session.

```powershell
# Authorized lab use only: scoped Windows Firewall rules.
$Mgmt = "192.168.56.10"
$Test = "192.168.56.30"

# Allow RDP only from the management VM.
New-NetFirewallRule -DisplayName "Lab RDP from MGMT" `
  -Direction Inbound -Action Allow -Protocol TCP -LocalPort 3389 `
  -RemoteAddress $Mgmt -Profile Private -Enabled True

# Allow a lab service only from the management VM.
New-NetFirewallRule -DisplayName "Lab Service 8080 from MGMT" `
  -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8080 `
  -RemoteAddress $Mgmt -Profile Private -Enabled True

# Explicitly block RDP from the untrusted test VM.
New-NetFirewallRule -DisplayName "Lab RDP block TEST" `
  -Direction Inbound -Action Block -Protocol TCP -LocalPort 3389 `
  -RemoteAddress $Test -Profile Private -Enabled True

Get-NetFirewallRule -DisplayName "Lab *" |
  Select-Object DisplayName, Direction, Action, Enabled, Profile |
  Format-Table -AutoSize
```

Explanation: `-RemoteAddress` restricts the rule to one source, which is the most important safety feature here. `-Profile Private` limits the rule to the lab profile so it cannot accidentally affect a different network. `-LocalPort` is the port on this host. Expected output lists the three rules with their actions. If you get `Access is denied`, rerun PowerShell as Administrator; if a rule already exists, remove it first with `Remove-NetFirewallRule -DisplayName "Lab RDP from MGMT"`.

## Expected Output

Illustrative `Get-NetFirewallRule` output (Windows PowerShell 5.1, Windows 11 23H2):

```text
DisplayName                    Direction Action Enabled Profile
-----------                    --------- ------ ------- -------
Lab RDP from MGMT              Inbound   Allow  True    Private
Lab Service 8080 from MGMT     Inbound   Allow  True    Private
Lab RDP block TEST             Inbound   Block  True    Private
```

Illustrative connectivity test from `mgmt-vm`:

```text
Test-NetConnection -ComputerName 192.168.56.20 -Port 3389
...
TcpTestSucceeded : True
```

From `test-vm`, `TcpTestSucceeded : False`. If the allow test fails, check the active profile with `Get-NetConnectionProfile` and the rule scope with `Get-NetFirewallAddressFilter`.

## Packet-Level Explanation

Windows Firewall evaluates rules using a layered model in the Windows Filtering Platform. The packet fields used by the rules in this lab are listed below.

| Packet / rule field | Example | Purpose |
|---|---|---|
| Direction | Inbound | applies to traffic entering the host |
| Protocol | TCP (6) | selects transport protocol |
| Local port | 3389 | destination port on this host |
| Remote address | `192.168.56.10` | source restriction |
| Action | Allow / Block | verdict |
| Profile | Private | applies only under this network category |
| Connection state | stateful by default | replies to outbound traffic are tracked |

Normal behaviour with default inbound block: an unsolicited SYN to port 3389 is dropped unless a rule allows it. With the scoped rule, a SYN from `192.168.56.10` matches the allow and is delivered; a SYN from `192.168.56.30` matches the block rule. When both an allow and a block rule could match the same packet, the block rule wins at the same filtering layer — this is the key difference from first-match Linux filtering. The stateful engine automatically permits reply traffic for allowed connections, so no explicit outbound reply rule is needed.

## Security Analysis

Windows Defender Firewall is a stateful host firewall integrated with the Windows Filtering Platform and managed through profiles, Group Policy, or PowerShell. Its strengths include deep integration with Windows networking, per-profile policy, and rich scoping by address, port, interface, and application. Its limitations include complexity in large rule sets, interactions with third-party security products, and the operational risk of remote lockout.

The least-privilege principle is applied through `-RemoteAddress`: instead of opening RDP to the world, only the management VM can reach it. Block rules are useful for explicit denial but must be used carefully because they override allows. Defence in depth combines the host firewall with network segmentation and monitoring; a host firewall alone cannot stop an attacker who compromises an allowed service from the management network. Always export a baseline before changes so drift can be detected and reverted.

## Verification

- `Get-NetFirewallRule -DisplayName "Lab *"` lists exactly the three lab rules with the expected actions and `Enabled : True`.
- `Get-NetConnectionProfile` shows the lab adapter in the Private profile.
- `Test-NetConnection -ComputerName 192.168.56.20 -Port 3389` succeeds from `mgmt-vm` and fails from `test-vm`.
- A connection to TCP 8080 from `mgmt-vm` succeeds; from `test-vm` it fails.
- Temporarily adding a broad block rule for 3389 causes RDP to fail even from `mgmt-vm`, proving block precedence; removing it restores access.
- `Compare-Object` on the exported CSVs shows only the lab rules as differences.
- After `Remove-NetFirewallRule`, the ruleset matches the baseline.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Rule exists but traffic still blocked | Wrong active profile | Check `Get-NetConnectionProfile` and set the lab adapter to Private |
| RDP blocked after adding rules | Block rule too broad or missing allow | From console run `Set-NetFirewallProfile -Profile Private -Enabled False`, then fix the rule |
| `Access is denied` | PowerShell not elevated | Reopen PowerShell as Administrator |
| Rule applies to IPv6 only by default | Address family mismatch | Specify both IPv4 and IPv6 addresses or use `-RemoteAddress` explicitly |
| `Test-NetConnection` shows True but app fails | Application not listening | Check `Get-NetTCPConnection -LocalPort 8080 -State Listen` |
| Rule name collision | Rule already exists | Remove the existing rule with `Remove-NetFirewallRule` before recreating |

## Cleanup

1. From the console, remove the lab rules: `Remove-NetFirewallRule -DisplayName "Lab RDP from MGMT", "Lab Service 8080 from MGMT", "Lab RDP block TEST"`.
2. Confirm `Get-NetFirewallRule -DisplayName "Lab *"` returns nothing and `Compare-Object` shows no differences from `fw-before.csv`.
3. Restore the network category if you changed it, and confirm the Private profile is still enabled with its original settings.
4. Delete `fw-before.csv`, `fw-after.csv`, and `configure-fw.ps1`.
5. Verify RDP from `mgmt-vm`, then shut down the VMs and restore the `fw-win-clean` snapshot.

## Questions

1. Which Windows firewall profile applies to a home or lab network by default?
2. What does `-RemoteAddress` add to a rule?
3. If an allow and a block rule both match a packet, which wins?
4. Why is `Set-NetFirewallProfile -Enabled False` an emergency rollback, not a permanent fix?
5. Why export a before-state ruleset before making changes?

## References

- [Microsoft Learn: Windows Defender Firewall with Advanced Security](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: NetSecurity module](https://learn.microsoft.com/en-us/powershell/module/netsecurity/) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: New-NetFirewallRule](https://learn.microsoft.com/en-us/powershell/module/netsecurity/new-netfirewallrule) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Get-NetFirewallProfile](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallprofile) — Microsoft, current. Accessed 2026-11-23.
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, 2009. Accessed 2026-11-23.
