---
title: Windows Firewall Lab
aliases:
  - Windows Defender Firewall Lab
  - Firewall Rule Exercise
tags:
  - operating-system-security
  - windows-security
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Firewall Lab

> [!info]+ Key idea
>
> Windows Defender Firewall applies profiles and ordered rules to inbound and outbound traffic. In this lab you inspect the three profiles, add a lab-only inbound block rule, test it against a local listener, and remove the rule so the VM returns to its baseline.

## Title and Objective

This lab is titled "Configuring and verifying Windows Defender Firewall". Its objective is to show how profiles and rules combine. You will read the active profile, create a rule that blocks a chosen local port, confirm the rule appears in the rule store, test connectivity, then disable and delete the rule.

By the end of this lab you will be able to:

1. List the Domain, Private, and Public firewall profiles and their defaults.
2. Explain the difference between inbound and outbound rules.
3. Create, enable, disable, and remove a firewall rule with PowerShell.
4. Verify a rule's effect with a loopback or local-network test.
5. Explain why remote firewall changes risk lockout.

The theory behind this lab is in [[Windows-Firewall-OS]] and [[Security-Baselines-Windows]]. Packet-filtering fundamentals are in `03-Network-Security/` path text.

## Difficulty

Beginner to intermediate. Commands are read-only except for one lab rule that is fully reversible.

## Learning Outcomes

After this lab you can audit firewall profiles, write a narrowly scoped rule with explicit direction, protocol, and port, verify it through both the rule store and a traffic test, and remove it safely. You can also explain why default-deny inbound is a sensible baseline.

## Prerequisites

- A Windows 11 or Windows Server 2022 evaluation VM with snapshot support.
- PowerShell running as Administrator inside the VM.
- Basic TCP concepts from `01-Networking-Fundamentals/` path text.
- Console access to the VM in case a rule blocks remote management.

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `Get-NetFirewallProfile` | Read profile state and defaults | `Get-NetFirewallProfile | Format-List` |
| `New-NetFirewallRule` | Create a rule | `Get-Command New-NetFirewallRule` |
| `Get-NetFirewallRule` | List and filter rules | `Get-NetFirewallRule -DisplayName 'Lab*'` |
| `Set-NetFirewallRule` | Enable or disable a rule | `Get-Command Set-NetFirewallRule` |
| `Remove-NetFirewallRule` | Delete a rule | `Get-Command Remove-NetFirewallRule` |
| `Get-NetTCPConnection` | Confirm a local listener exists | `Get-NetTCPConnection -State Listen` |

All cmdlets are built into Windows.

## Lab Environment

> [!warning+] Keep a console path open
>
> Take a snapshot named `fw-lab-clean` before changing rules. Never disable the firewall on a host or production system, and never apply rules over a remote session without console access. This lab uses only a lab rule on a lab port. All output shown is illustrative and was not generated in the writing environment; rule names and counts will differ.

Create `C:\Lab\Firewall` and keep a PowerShell transcript of your changes.

## Initial Configuration

Capture the baseline:

```powershell
# Purpose: prepare the directory and record current profiles.
New-Item -ItemType Directory -Force -Path C:\Lab\Firewall | Out-Null
Set-Location C:\Lab\Firewall
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction |
    Out-File -FilePath .\firewall-before.txt
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```

## Safety Requirements

- Work only in the VM with console access available.
- Do not set a profile to disabled and do not change default actions on the host.
- Create rules with a distinctive `Lab` prefix so they are easy to remove.
- Verify each rule after creation and after removal.
- Do not block ports used for VM console or remote management.

## Step-by-Step Procedure

1. Record the three profiles and their default actions.
2. Identify which profile is active for the current network location.
3. Start a harmless local TCP listener on port 18081 using PowerShell.
4. Confirm the listener exists with `Get-NetTCPConnection`.
5. Create an inbound block rule for TCP port 18081 scoped to the active profile.
6. Confirm the rule exists and is enabled with `Get-NetFirewallRule`.
7. Test a loopback connection and explain why loopback may still succeed.
8. Disable the rule with `Set-NetFirewallRule` and confirm the state changes.
9. Remove the rule with `Remove-NetFirewallRule` and confirm it is gone.
10. Compare the final profile state with `firewall-before.txt`.

## Commands and Scripts

Inspect profiles and start a listener:

```powershell
# Purpose: show all profiles and their defaults.
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction

# Purpose: show the active network location.
Get-NetConnectionProfile | Select-Object Name, NetworkCategory

# Purpose: start a harmless listener on a lab port.
$listener = [System.Net.Sockets.TcpListener]::new([System.Net.IPAddress]::Loopback, 18081)
$listener.Start()
Get-NetTCPConnection -LocalPort 18081 -State Listen
```

Create, verify, disable, and remove a rule:

```powershell
# Purpose: create a lab-only inbound block rule.
New-NetFirewallRule -DisplayName 'Lab Block 18081' `
    -Direction Inbound -Protocol TCP -LocalPort 18081 `
    -Action Block -Profile Private

# Purpose: verify the rule exists and is enabled.
Get-NetFirewallRule -DisplayName 'Lab Block 18081' |
    Select-Object DisplayName, Enabled, Direction, Action, Profile

# Purpose: show the rule's port filter for a precise check.
Get-NetFirewallRule -DisplayName 'Lab Block 18081' | Get-NetFirewallPortFilter

# Purpose: disable then remove the rule.
Set-NetFirewallRule -DisplayName 'Lab Block 18081' -Enabled False
Get-NetFirewallRule -DisplayName 'Lab Block 18081' | Select-Object DisplayName, Enabled
Remove-NetFirewallRule -DisplayName 'Lab Block 18081'
Get-NetFirewallRule -DisplayName 'Lab Block 18081' -ErrorAction SilentlyContinue
```

Stop the listener with `$listener.Stop()`.

## Expected Output

Illustrative profile output:

```text
Name    Enabled DefaultInboundAction DefaultOutboundAction
----    ------- -------------------- ---------------------
Domain  True    NotConfigured        NotConfigured
Private True    Block                Allow
Public  True    Block                Allow
```

`Block` for inbound means unsolicited inbound traffic is denied unless a rule allows it. `Allow` for outbound means the host can initiate connections by default.

Illustrative rule verification:

```text
DisplayName       Enabled Direction Action Profile
-----------       ------- --------- ------ -------
Lab Block 18081   True    Inbound   Block  Private
```

Illustrative port filter:

```text
Protocol LocalPort RemotePort IcmpType DynamicTarget
-------- --------- ---------- -------- -------------
TCP      18081     Any        Any      Any
```

After removal, the final `Get-NetFirewallRule` command returns nothing, confirming the rule is gone.

## Technical Explanation

Windows Defender Firewall has three profiles: Domain, Private, and Public. Windows selects one based on the network location detected for the current connection. Each profile has default inbound and outbound actions and its own rule set. A common baseline is to block inbound by default and allow outbound, which permits the host to browse and update while refusing unsolicited connections.

A rule combines several conditions: direction, protocol, local and remote ports, addresses, interfaces, and profile scope. The lab rule is narrow because it specifies inbound, TCP, one local port, and one profile. Broad rules that allow any protocol on any port are dangerous because they create large holes in the policy.

Rule evaluation checks explicit allow and block rules together with connection security rules. Block rules take precedence over allow rules for the same traffic. The order and grouping matter when troubleshooting, so an analyst should inspect both the rule list and the effective profile defaults.

```mermaid
flowchart TD
    A["Packet arrives at host"] --> B{"Which profile is active?"}
    B --> C["Apply profile defaults"]
    C --> D{"Matches a block rule?"}
    D -->|"yes"| E["Drop packet"]
    D -->|"no"| F{"Matches an allow rule?"}
    F -->|"yes"| G["Permit packet"]
    F -->|"no"| H["Apply default inbound action"]
```

## Security Analysis

A host firewall reduces attack surface by limiting which services are reachable. On Windows it complements network firewalls by travelling with the device when it moves between networks. The Public profile is intentionally strict because coffee shop and hotel networks are untrusted.

Misconfiguration is the common failure. Disabling the firewall to make an application work removes a protective layer entirely. An allow rule scoped to `Any` address and `Any` profile can expose a service on public networks. An exclusion for a management tool can become a persistent backdoor if the tool is compromised. Each change should be narrow, named, documented, and reviewed.

Verification has two parts. The rule store shows what policy says, while a traffic test shows what the kernel enforces. Loopback traffic may behave differently from traffic arriving on a network interface, so a lab should not rely on a loopback test alone when validating a rule for real network traffic. Remote firewall changes should always have a console rollback path.

## Verification

- All three profiles are listed with an enabled state.
- The active network category is identified.
- A listener exists on port 18081 before the rule is created.
- The new rule appears with direction `Inbound`, action `Block`, and protocol `TCP`.
- `Get-NetFirewallPortFilter` shows the expected local port.
- Disabling the rule changes `Enabled` to false.
- Removing the rule leaves no matching rule.
- The final profile state matches `firewall-before.txt`.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Access denied` creating a rule | PowerShell not elevated | Open PowerShell as Administrator inside the VM |
| Rule is created but traffic still passes | Rule scoped to a different profile | Check `Get-NetConnectionProfile` and the rule's `Profile` field |
| `New-NetFirewallRule` says the object exists | Rule from a previous run remains | Remove it first or choose a different display name |
| `Get-NetTCPConnection` shows no listener | PowerShell listener was stopped or blocked | Recreate the listener with the command shown |
| Remote desktop disconnects after a change | Rule affected a management port | Use the VM console and restore the snapshot |
| Loopback test does not reflect the rule | Loopback bypasses some filters | Test from another lab VM on the same private network |

## Cleanup

1. Stop the listener with `$listener.Stop()`.
2. Remove any remaining lab rule with `Remove-NetFirewallRule -DisplayName 'Lab*'`.
3. Confirm the rule list is clear with `Get-NetFirewallRule -DisplayName 'Lab*'`.
4. Delete `C:\Lab\Firewall` and shut down the VM.
5. Restore the `fw-lab-clean` snapshot.

## Review Questions

1. Which firewall profile applies on an untrusted public network?
2. What is a sensible default for inbound traffic on an endpoint?
3. Which conditions should a narrow rule specify?
4. Why can loopback traffic behave differently from network traffic?
5. Why should remote firewall changes have a console rollback path?
6. How do block and allow rules interact for the same traffic?

## References

- [Windows Defender Firewall with Advanced Security — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/) — Microsoft, current. Accessed 2026-11-25.
- [Get-NetFirewallProfile — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallprofile) — Microsoft, current. Accessed 2026-11-25.
- [New-NetFirewallRule — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/netsecurity/new-netfirewallrule) — Microsoft, current. Accessed 2026-11-25.
- [Get-NetFirewallRule — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallrule) — Microsoft, current. Accessed 2026-11-25.
- [Get-NetFirewallPortFilter — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallportfilter) — Microsoft, current. Accessed 2026-11-25.
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, 2009. Accessed 2026-11-25.
