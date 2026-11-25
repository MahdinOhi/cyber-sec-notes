---
title: Windows Firewall
aliases:
  - Windows Defender Firewall
tags:
  - operating-system-security
  - windows-security
  - network-security
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Firewall

> [!info]+ Key idea
> Windows Firewall is a host-based stateful packet filter built on the Windows Filtering Platform, with separate profiles, inbound and outbound rules and connection security rules that enforce policy on the local machine.

## 1. Fundamentals

A host firewall controls network traffic entering and leaving one computer. Windows Firewall is built into the operating system and enabled by default. It is often called Windows Defender Firewall with Advanced Security in management interfaces.

The firewall uses profiles. Domain profile applies when the machine is connected to a network where it can authenticate to a domain controller. Private profile applies to trusted networks such as home or small office. Public profile applies to untrusted networks such as coffee shops. Each profile has its own rules and default actions.

Rules can be inbound or outbound. An inbound rule controls traffic arriving at the host. An outbound rule controls traffic leaving. Each rule can allow or block, and can match on port, protocol, program path, remote address, interface and user or service identity.

The default inbound action is block. The default outbound action is allow. This design means unsolicited connections are refused while ordinary applications can reach the network unless a rule blocks them.

Connection security rules use IPsec to authenticate and encrypt traffic between hosts. They are separate from ordinary firewall rules and support server and domain isolation scenarios.

> [!note]+ Host firewall versus network firewall
> A network firewall protects many hosts at a perimeter. A host firewall protects one machine including traffic that never leaves the local network. Both are needed in a layered design.

## 2. Technical Internals

Windows Firewall is implemented on the Windows Filtering Platform, shortened to WFP. WFP is a set of kernel-mode and user-mode components that provide a general framework for filtering network traffic. The firewall service, other Windows features and third-party products register filters at different layers of the platform.

When a packet arrives, WFP evaluates it at several layers such as network receive and transport. Each layer has filters with weights. A filter can permit, block or defer a decision. The final decision combines all matching filters. This layered model explains why enabling a third-party security product can change the effective firewall behaviour.

The firewall service stores rules in a configuration store. Rules have properties such as name, direction, action, protocol, local port, remote port, program and profile scope. Group Policy can deploy rules and override local settings.

Stateful filtering means the firewall tracks connections. An inbound response to an outbound request is allowed because it belongs to an existing connection. This is why a web browser can receive replies without an explicit inbound rule.

Logging can record allowed and dropped packets. The firewall log is a text file with a default path under the system log directory. It is useful for diagnosing why a connection fails.

```mermaid
flowchart TD
    A["Network packet arrives"] --> B["WFP network layer filters"]
    B --> C["Transport layer filters"]
    C --> D{"Active profile"}
    D --> E["Profile rules evaluated"]
    E --> F{"Matching allow rule"}
    F --> G["Packet permitted"]
    F --> H["Default inbound block"]
    F --> I["Explicit block rule"]
    H --> J["Packet dropped and logged"]
    I --> J
```

The diagram shows that the active profile determines which rule set applies. A machine moving between networks can change behaviour without any rule changing.

## 3. Security Analysis

The host firewall reduces exposure by limiting listening services and blocking unsolicited inbound traffic. It is a basic control that should never be disabled without a compensating measure.

The main risk is overly broad rules. An inbound rule that allows any program on any port from any address effectively disables filtering for that port. Rules that allow all traffic from any remote address are common in poorly managed environments. Review rules for scope and program path.

A second risk is profile confusion. A server connected to a network where domain authentication fails will use the Public profile, which may block management traffic. Administrators sometimes disable the firewall to fix this, which creates a larger problem. Diagnose the profile instead.

A third risk is application-based rules. A rule that allows a program path can be abused if the program is replaced or if a malicious DLL is loaded into it. Restrict rules by program path, digital signature where possible, remote address and user identity.

A fourth risk is outbound traffic. Since outbound is allowed by default, malware can usually communicate freely. Restricting outbound traffic improves security but requires careful planning. [[Attack-Surface-Reduction]] and endpoint detection provide complementary controls.

> [!warning]+ Do not disable the firewall
> Disabling the firewall to make an application work exposes every listening service. Add a narrow rule instead and document the reason.

## 4. Practical Implementation

These commands inspect firewall state. They are read-only.

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```

Get-NetFirewallProfile returns firewall profile objects. Select-Object prints profile name, enabled state and default actions. Verify that all profiles used by the machine are enabled. No state is changed.

```powershell
Get-NetFirewallRule -Direction Inbound -Action Allow |
    Select-Object -First 20 Name, DisplayName, Profile, Enabled
```

Get-NetFirewallRule lists rules. The Direction parameter selects inbound rules and Action selects allow rules. Select-Object limits output and prints names, profiles and enabled state. This is a safe audit of inbound exposure.

```powershell
Get-NetFirewallRule -Enabled True -Action Block |
    Select-Object -First 20 Name, DisplayName, Direction
```

This selects enabled block rules. Select-Object prints names and direction. Read only.

```powershell
Get-NetFirewallProfile -Name Public | Select-Object Name, LogFileName, LogAllowed, LogBlocked
```

This reads the Public profile logging settings. Select-Object prints the log path and whether allowed and blocked traffic are logged. Read only.

```powershell
Get-Command New-NetFirewallRule -Syntax
```

Get-Command prints syntax for the cmdlet that creates rules. Learn the parameters before using it in a lab. Do not create rules on production from this exercise.

```powershell
Get-NetIPAddress -AddressFamily IPv4 | Select-Object IPAddress, InterfaceAlias
```

Get-NetIPAddress lists addresses. AddressFamily selects IPv4. Select-Object prints address and interface. This helps determine which profile is likely active.

> [!important]+ Lab boundary
> Use a disposable virtual machine when creating or changing rules. Record existing rules first so you can restore them. A wrong rule can block remote access to the lab machine.

## 5. Advanced Topics

Windows Filtering Platform filters can be inspected with the netsh wfp show state command, which writes an XML file describing the filter engine. This is useful for advanced troubleshooting when third-party products add filters. The output is large and version-dependent.

Connection security rules use IPsec. They can require authentication for traffic between domain members, which supports server isolation. Kerberos is typically used for authentication. This topic connects to [[Kerberos-Windows]] and belongs to a network security curriculum at `03-Network-Security/Network-Defenses/` by path text.

Firewall rules can be deployed through Group Policy. Central deployment is preferred because local changes can be overwritten. [[Group-Policy-Security]] explains the mechanism.

Researchers study firewall rule shadowing. A broad allow rule can make a specific block rule ineffective because evaluation stops at the first decisive match. Auditors should check rule order and specificity rather than relying on the presence of a block rule.

For detection, firewall logs reveal scanning and blocked connections. Correlating them with process and event data helps distinguish external scanning from malware activity. [[Windows-Security-Monitoring]] covers correlation.

## Summary

Windows Firewall is a stateful host firewall built on the Windows Filtering Platform. Profiles determine which rules apply, inbound is blocked by default and outbound is allowed. Overly broad rules, profile confusion and weak outbound control are the main risks.

## Cross-Links

- [[Windows-Defender-Architecture-OS]] shares management infrastructure.
- [[Group-Policy-Security]] deploys rules centrally.
- [[Attack-Surface-Reduction]] provides complementary control.
- Network defences: `03-Network-Security/Network-Defenses/` as path text.

## References

- [Windows Defender Firewall overview](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/) — Microsoft. 2026. Accessed 2026-11-25.
- [Windows Filtering Platform](https://learn.microsoft.com/en-us/windows/win32/fwp/windows-filtering-platform-start-page) — Microsoft. 2026. Accessed 2026-11-25.
- [Get-NetFirewallRule](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallrule) — Microsoft. 2026. Accessed 2026-11-25.
- [Firewall profiles](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallprofile) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
