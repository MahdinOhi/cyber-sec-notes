---
title: Configure Windows Defender Firewall
aliases:
  - Windows Firewall Lab
  - Defender Firewall Rule Configuration
  - Host Firewall Windows
tags:
  - system-security
  - windows-hardening
  - firewall
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Configure Windows Defender Firewall

> [!info]+ Key idea
>
> Windows Defender Firewall filters network traffic per profile and per rule, giving you a host-level barrier even on an isolated VM. This lab verifies the profiles, sets sensible defaults, adds a tightly scoped rule, and explains how to recover if a change blocks your connection.

## Lab Title

Configure Windows Defender Firewall Profiles and Rules on an Isolated Windows Virtual Machine.

## Objective

By the end of this lab you will be able to list firewall profiles and their settings, confirm inbound and outbound default behavior, create a rule that allows a specific connection, set a rule scope to a single lab address, verify the rule with PowerShell and a connection test, remove the rule, and restore the original configuration.

## Difficulty Level

Intermediate. Firewall rules affect live connectivity, so you must add allow rules before tightening defaults and keep a recovery path.

## Required Knowledge

Windows Defender Firewall is a stateful host firewall built into Windows. A profile is a set of rules applied depending on where the machine believes it is: Domain, Private, or Public. Each profile has a default inbound action and a default outbound action. A rule can allow or block traffic based on port, program, address, or profile. Stateful means replies to allowed outbound traffic are permitted automatically. Read [[Firewall-Configuration]] and [[Firewall-Rules]] for design principles, and [[Host-Based-Firewalls]] for how host filtering fits into endpoint defence.

## Required Tools

- VirtualBox or VMware Workstation Player.
- A Windows 11 23H2 or Windows Server 2022 evaluation VM on a host-only network, snapshot named `pre-fw-lab`.
- An elevated PowerShell terminal with the `NetSecurity` module (`Get-NetFirewallProfile`, `Set-NetFirewallProfile`, `New-NetFirewallRule`, `Get-NetFirewallRule`, `Remove-NetFirewallRule`).
- A second machine on the same `192.168.56.0/24` network for connection tests.
- Dummy account `labuser` with password `Lab-Only-Password-123`.

## Lab Environment

Use two machines on the isolated host-only network: the Windows VM you are hardening and a client used to test connectivity. Take the VM snapshot first. All addresses are dummy. Do not configure a firewall on a machine you do not own or on a network that contains real systems.

## Network and System Architecture

The diagram shows the firewall profile applied to the VM and the single allowed management connection. The console path remains available if network access breaks.

```mermaid
flowchart TD
    CLIENT["Client (192.168.56.1)"]
    SWITCH["Host-only switch (192.168.56.0/24)"]
    FW["Windows Defender Firewall (Private profile)"]
    ALLOW["Custom rule: TCP 8080 from 192.168.56.1"]
    DEFAULT["Default inbound: block"]
    CONSOLE["Hypervisor console (recovery)"]
    SNAP["Snapshot: pre-fw-lab"]
    CLIENT -- "allowed" --> SWITCH
    SWITCH --- FW
    FW --- ALLOW
    FW --- DEFAULT
    CONSOLE --- FW
    FW --- SNAP
```

The console link is the recovery route. If a rule blocks Remote Desktop or your test connection, you can fix it locally or restore the snapshot.

## Safety Requirements

> [!warning]+ Lockout warning
>
> Changing firewall profiles or adding block rules can cut your own network access, including Remote Desktop. Add and verify the allow rule before blocking anything, keep an existing session open, and keep the VM console available. If you lose access, use the console to open PowerShell and remove the new rule with `Remove-NetFirewallRule`, or restore the `pre-fw-lab` snapshot. Never test firewall changes on a production host without out-of-band access.

Work only on the isolated VM and network. Use a non-critical test port such as 8080 rather than a management port for the practice rule. Do not disable the firewall entirely as a shortcut.

## Initial System State

Confirm the firewall is enabled and export the current profile settings for comparison:

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction | Format-Table -AutoSize
Get-NetFirewallProfile | Export-Csv "$env:USERPROFILE\Documents\fw-profiles-before.csv" -NoTypeInformation
```

`Get-NetFirewallProfile` returns one object per profile with its enabled state and default actions. `Export-Csv` saves the starting state as evidence; `-NoTypeInformation` removes a PowerShell metadata line. An elevated terminal is recommended. Verification: the CSV file should exist in Documents. `# Example output on Windows 11 23H2 (illustrative): Domain/Private/Public Enabled True, DefaultInboundAction Block, DefaultOutboundAction Allow.`

## Step-by-Step Procedure

1. Inspect all three profiles and note which one is active on the private network.
2. Export the profile settings as a baseline.
3. Confirm that inbound is blocked by default and outbound is allowed.
4. Create a custom inbound rule allowing TCP port 8080 from the single lab client address.
5. Enable the rule and confirm it appears with the correct scope.
6. Open a temporary listener on port 8080 in the VM using a built-in tool.
7. From the client, test that port 8080 is reachable and that an unallowed port is not.
8. Inspect rule properties to verify the remote address restriction.
9. Remove the rule and restore the profile settings.

## Commands and Scripts

```powershell
# Purpose: inspect default actions and confirm which profile is active.
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
Get-NetConnectionProfile | Select-Object Name, NetworkCategory
```

The first command shows each profile's defaults. The second shows the current network's category, which determines which profile applies; on a host-only lab adapter it is commonly Private, but you must check rather than assume. Both are read-only.

```powershell
# Purpose: create a narrowly scoped inbound allow rule.
New-NetFirewallRule -DisplayName 'Lab Practice 8080' `
  -Direction Inbound -Protocol TCP -LocalPort 8080 `
  -RemoteAddress 192.168.56.1 -Action Allow -Profile Private
```

`New-NetFirewallRule` creates a rule. `-Direction Inbound` controls incoming traffic, `-Protocol TCP` and `-LocalPort 8080` select the traffic, `-RemoteAddress` restricts the source to the single lab client, `-Action Allow` permits it, and `-Profile Private` applies it only to the Private profile. An elevated terminal is required. Verification: `Get-NetFirewallRule -DisplayName 'Lab Practice 8080'` should show Enabled True. The backticks are PowerShell line-continuation characters. `# Example output on Windows 11 23H2 (illustrative): rule created with Enabled=True.`

```powershell
# Purpose: verify the rule's scope and profile.
Get-NetFirewallRule -DisplayName 'Lab Practice 8080' |
  Select-Object DisplayName, Enabled, Direction, Action, Profile
(Get-NetFirewallRule -DisplayName 'Lab Practice 8080' | Get-NetFirewallAddressFilter).RemoteAddress
```

The first command shows the rule summary; the second uses `Get-NetFirewallAddressFilter` to reveal the remote address restriction, which should be exactly `192.168.56.1`. This confirms the rule is not open to the whole network.

```powershell
# Purpose: start a temporary listener for a connection test.
$listener = [System.Net.Sockets.TcpListener]::new([System.Net.IPAddress]::Any, 8080)
$listener.Start()
Write-Output "Listener running on 8080; press Ctrl+C to stop"
```

This PowerShell snippet opens a TCP listener on port 8080 so the rule can be tested. It requires an elevated session because it binds to a port. A simpler alternative is `python -m http.server 8080` if Python is installed. Keep this window open while testing from the client, then stop it with Ctrl+C.

```powershell
# Purpose: verify allowed and denied traffic from the client and locally.
# Run on the CLIENT:
Test-NetConnection -ComputerName 192.168.56.10 -Port 8080
Test-NetConnection -ComputerName 192.168.56.10 -Port 8081
# Run on the SERVER:
Get-NetFirewallRule -DisplayName 'Lab Practice 8080' | Select-Object Enabled, Action
```

On the client, the test to port 8080 should show `TcpTestSucceeded : True`, while port 8081 should fail because no rule allows it. This proves both the allow rule and the default-deny behavior. `# Example output on Windows 11 23H2 (illustrative): 8080 True, 8081 False.`

## Expected Output

All three profiles should be enabled with inbound block and outbound allow on a default image. After creating the rule, `Get-NetFirewallRule` shows it enabled with Action Allow, Direction Inbound, and profile Private, and its remote address is `192.168.56.1`. From the client, the test to port 8080 succeeds while 8081 fails. On the VM, the listener confirms a connection arrived. If results differ, treat the connection test as the authority and investigate the rule scope.

## Technical Explanation

Profiles exist because a laptop on a trusted home network needs different rules from the same laptop on a public Wi-Fi. Windows selects a profile based on the network category, so a rule scoped to Private has no effect on a Public network. This is why the lab checks `Get-NetConnectionProfile` before adding the rule. The default inbound action of Block means traffic that matches no allow rule is dropped, which is a fail-safe default; outbound is usually allowed so the host can browse and fetch updates, with replies admitted by stateful tracking.

A rule is a combination of conditions and an action. Scope matters as much as the port: allowing TCP 8080 from one address is far safer than allowing it from anywhere, because only that source can reach the service. Verification with `Get-NetFirewallAddressFilter` is important because the summary view does not show the scope. The connection test with `Test-NetConnection` checks the real network path, complementing the configuration check; a rule can look correct yet fail because the wrong profile is active or the listener is not running.

Firewall rules are one layer of defence. In [[Configure-Windows-Defender-Firewall]] you are practising the host control; on a real network it would sit behind a network firewall and be combined with strong authentication and patching. The same discipline applies to Linux with UFW in [[Configure-Host-Firewall]]. Both connect to [[Firewall-Configuration]] for design rules. Remember that specific allow rules still expose the matched service, so the underlying application must be secured and unnecessary services removed as in [[Inspect-Windows-Services]].

## Verification Procedure

Confirm the final rule state and that the management path still works:

```powershell
Get-NetFirewallRule -DisplayName 'Lab Practice 8080' | Select-Object DisplayName, Enabled, Action, Direction
(Get-NetFirewallRule -DisplayName 'Lab Practice 8080' | Get-NetFirewallAddressFilter).RemoteAddress
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction
```

The rule must show Enabled True, Action Allow, Direction Inbound, and remote address `192.168.56.1`. Profiles must remain enabled with inbound block. From the VM, confirm you can still run PowerShell and that Remote Desktop still works if it was configured. If connectivity is broken, use the console recovery path before proceeding.

## Common Errors

- Adding a rule to the wrong profile, so it never applies to the active network.
- Forgetting `-RemoteAddress`, which opens the port to every host.
- Testing from the VM itself rather than from the client, which bypasses the inbound path.
- Stopping the listener before the client test, producing a false failure.
- Removing the wrong rule during cleanup because display names were not checked.

## Troubleshooting

If the connection test fails, first confirm the listener is running, then check the active profile with `Get-NetConnectionProfile` and the rule's profile. If the rule is enabled but traffic still fails, inspect the remote address filter for a typo. If you lose Remote Desktop access, use the hypervisor console to run `Remove-NetFirewallRule -DisplayName 'Lab Practice 8080'` or, ideally, restore the snapshot. If a block rule was added by mistake, disable it with `Disable-NetFirewallRule -DisplayName '<name>'` from the console.

## Security Observations

Host firewalling is a strong example of defence in depth: even a vulnerable service cannot be reached unless a rule admits traffic. Profile awareness prevents rules from being applied in contexts where they are not wanted, such as Public networks. The main limitation is that a firewall cannot inspect the content of an allowed connection, so it does not replace authentication, patching, or application security. Rule sets also grow over time and need review; stale allow rules are a common source of unnecessary exposure. Record the rule in a baseline and monitor for drift as described in [[Configuration-Drift]] and [[Security-Baseline-Validation]].

## Cleanup Procedure

Remove the practice rule and restore the profile settings:

```powershell
Remove-NetFirewallRule -DisplayName 'Lab Practice 8080'
Get-NetFirewallRule -DisplayName 'Lab Practice 8080' -ErrorAction SilentlyContinue
Import-Csv "$env:USERPROFILE\Documents\fw-profiles-before.csv" | Format-Table -AutoSize
Remove-Item "$env:USERPROFILE\Documents\fw-profiles-before.csv" -ErrorAction SilentlyContinue
```

The second command is a verification check: it should return nothing, confirming the rule is gone. The imported CSV shows the original profile values for comparison. Then shut down the VM and restore the `pre-fw-lab` snapshot, which is the guaranteed rollback for any firewall change. Do not leave custom allow rules in the VM.

## Questions

1. Why do Windows firewall profiles exist, and how is one selected?
2. What is the difference between a default action and a rule action?
3. Why is restricting a rule to one remote address safer than opening a port globally?
4. How does a stateful firewall handle replies to outbound connections?
5. Describe the recovery path if a firewall change blocks Remote Desktop.

## References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-23.
- [Microsoft Learn: Windows Defender Firewall](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/) — Microsoft. Accessed 2026-11-23.
- [Microsoft Learn: New-NetFirewallRule](https://learn.microsoft.com/en-us/powershell/module/netsecurity/new-netfirewallrule) — Microsoft. Accessed 2026-11-23.
- [Microsoft Learn: Get-NetFirewallProfile](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallprofile) — Microsoft. Accessed 2026-11-23.
- [Microsoft Learn: Test-NetConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection) — Microsoft. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
