---
title: Windows Defender Architecture
aliases:
  - Microsoft Defender Architecture
  - Windows Security Components
tags:
  - system-security
  - endpoint-security
  - windows
  - defender
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Windows Defender Architecture

> [!info]+ Key idea
>
> "Windows Defender" is not one program. It is a family of built-in protections: antivirus, firewall, SmartScreen reputation checks, exploit mitigation, application control, and a cloud-connected EDR service. Understanding which component does what — and where local policy ends and cloud management begins — is essential for configuring and troubleshooting it.

## Names and scope

Microsoft has changed product names several times. Microsoft Defender Antivirus is the built-in antivirus component (formerly Windows Defender). Microsoft Defender Firewall is the host firewall (formerly Windows Firewall). Microsoft Defender SmartScreen checks URLs, downloads, and apps against reputation services. Windows Security is the user-facing app that exposes settings and health. Microsoft Defender for Endpoint is the enterprise EDR/XDR platform that adds telemetry, detection, investigation, and response. Microsoft Defender XDR is the broader suite that correlates endpoint, identity, email, and cloud-app signals.

This note assumes Windows 11 23H2 and Windows Server 2022 or later. Some features differ on older builds, on Server, and when a third-party antivirus is installed (Defender Antivirus can enter passive mode). Always check the official documentation for your build before relying on a specific setting.

> [!note]+ Where the details live
>
> This note describes the architecture and integration. The day-to-day antivirus configuration and cmdlets are in [[Microsoft-Defender-Antivirus]]. Detection mechanisms are in [[Malware-Detection-Fundamentals]], [[Signature-Based-Detection]], [[Heuristic-Detection]], and [[Behavioral-Detection]]. Host firewall concepts are in Module 2's [[Firewall-Configuration]] and this module's [[Host-Based-Firewalls]]; application control is in [[Application-Control]].

## The component stack

```mermaid
flowchart TD
    subgraph Local["Local endpoint"]
        A["Windows Security app<br/>user view and settings"]
        B["Microsoft Defender Antivirus<br/>real-time, cloud, tamper protection, scanning"]
        C["Defender Firewall<br/>host network filtering"]
        D["SmartScreen<br/>reputation for URLs, files, apps"]
        E["Exploit Protection<br/>ASLR, DEP, CFG, ASR rules"]
        F["Application Control<br/>AppLocker / WDAC"]
        G["Event logs and ETW<br/>Security, Defender, Sysmon if installed"]
    end
    subgraph Cloud["Microsoft cloud"]
        H["Cloud-delivered protection<br/>reputation, block at first seen"]
        I["Defender for Endpoint<br/>telemetry, detections, timeline, response"]
        J["Defender XDR<br/>cross-domain correlation"]
    end
    subgraph Mgmt["Management plane"]
        K["Group Policy"]
        L["Intune / MDM"]
        M["Defender portal"]
        N["PowerShell Defender module"]
    end
    B <--> H
    D <--> H
    G --> I
    I --> J
    K --> B
    K --> C
    K --> E
    L --> B
    L --> F
    M --> I
    N --> B
    A --> B
```

The diagram shows three planes. The local plane enforces protection and generates events; the cloud plane adds reputation and EDR analytics; the management plane delivers policy. A setting can be configured in more than one place, and the effective value is determined by precedence rules. That is the most common source of confusion when a setting "will not stick."

### Microsoft Defender Antivirus

The antivirus engine provides real-time protection (scanning files as they are accessed), scheduled and on-demand scans, signature and engine updates, behaviour monitoring, and remediation (clean, quarantine, or remove). Tamper protection prevents unauthorised changes to key security settings. Cloud-delivered protection supplies fast reputation verdicts for new files. Detailed configuration is in [[Microsoft-Defender-Antivirus]].

### Defender Firewall

A stateful host firewall that filters inbound and outbound traffic according to rules and network profiles (Domain, Private, Public). It integrates with Windows Networking and with Group Policy. It is one control in a layered design; network firewalls and segmentation remain necessary. See [[Host-Based-Firewalls]].

### SmartScreen

SmartScreen uses a cloud reputation service to warn about or block untrusted websites, downloaded files, and applications. It is a delivery-layer control: it reduces the chance that a malicious file reaches execution. It is not a replacement for antivirus, and it can be bypassed by signed-but-malicious binaries or by files delivered through channels SmartScreen does not inspect.

### Exploit Protection and Attack Surface Reduction

Exploit Protection applies process-level mitigations such as Address Space Layout Randomisation (ASLR), Data Execution Prevention (DEP), Control Flow Guard (CFG), and structured exception handler hardening. Attack Surface Reduction (ASR) rules block specific behaviours commonly used by malware, such as an Office application creating a child process or executable content running from an email attachment folder. These are behaviour and hardening controls, not file scanning.

### Application Control

AppLocker and Windows Defender Application Control (WDAC) restrict which applications may run. AppLocker uses rules based on file paths, publishers, and hashes; WDAC uses a policy that can enforce code integrity at the kernel level. This is the strongest structural defence against unknown executables, but it requires careful planning because an overly strict policy breaks software. See [[Application-Control]].

### Microsoft Defender for Endpoint

Defender for Endpoint is the enterprise EDR layer. Its agent collects the endpoint telemetry described in [[Endpoint-Telemetry]] — process creation, file and registry activity, network events, logons, and more — and sends it to a cloud service. It adds behavioural detection, an incident timeline, device isolation, live response, automated investigation and remediation, and vulnerability management. The cloud service stores and correlates data across all enrolled devices, which is why it can detect lateral movement that a single host cannot see.

Defender for Endpoint and Microsoft Defender Antivirus are related but distinct. A device can run Defender Antivirus as its AV engine while also being onboarded to Defender for Endpoint for EDR. Alternatively, a third-party AV may be the primary engine while Defender for Endpoint provides EDR in passive mode.

## Integration and data flow

The practical flow on an onboarded device is:

1. Local drivers and providers observe activity (ETW, kernel callbacks, file minifilters).
2. Defender Antivirus makes local prevention decisions for file and process activity, consulting cloud reputation when needed.
3. The Defender for Endpoint sensor forwards selected events to the cloud service.
4. Cloud analytics correlate events across devices, identities, and (in XDR) email and cloud applications.
5. Alerts and incidents appear in the Defender portal; response actions such as isolation are sent back to the agent.

This architecture explains two operational facts. First, cloud lookup can be slower than a local hash check, so products use caches and timeouts to avoid delaying legitimate work. Second, if the device loses network connectivity, local protection continues but cloud-delivered verdicts and EDR visibility are degraded. Design for offline behaviour.

## Management and policy precedence

| Management method | Typical use | Scope |
|---|---|---|
| Windows Security app | Local user or administrator viewing and basic settings | Single device |
| PowerShell Defender module | Scripting, automation, lab work, one-off checks | Single device or remote via CIM |
| Group Policy | Traditional domain-managed settings | Domain-joined devices |
| Intune / MDM | Cloud-managed, modern endpoint configuration | Enrolled devices, often remote |
| Defender portal | EDR configuration, alerts, investigations, response | Onboarded devices |
| Security Configuration Management / baseline tools | Enforcing a hardened standard at scale | Estates with compliance requirements |

When several methods configure the same setting, precedence and conflict resolution matter. A policy delivered by Intune or Group Policy generally overrides a local setting, and tamper protection blocks changes made through unsupported paths. Rather than guessing, verify the effective value on the device with the appropriate cmdlet (for example `Get-MpPreference` or `Get-MpComputerStatus`, both covered in [[Microsoft-Defender-Antivirus]]) and check the management console's reported status.

> [!warning]+ Change control
>
> Do not experiment with policy precedence on production devices. Use a lab VM, document the policy source, and verify both the intended and the effective value. A misconfigured exclusions policy can disable meaningful protection across an entire estate.

## Practical inspection

### Windows: identify the protection components present

```powershell
# Requires: elevated PowerShell on Windows 11 23H2 / Server 2022
# Purpose: confirm AV product, Defender health, and firewall profile state
Get-CimInstance -Namespace root\SecurityCenter2 -ClassName AntiVirusProduct |
  Select-Object displayName, productState | Format-List

Get-MpComputerStatus |
  Select-Object AMServiceEnabled, AntivirusEnabled, RealTimeProtectionEnabled,
                BehaviorMonitorEnabled, IoavProtectionEnabled,
                AntivirusSignatureVersion | Format-List

Get-NetFirewallProfile |
  Select-Object Name, Enabled, DefaultInboundAction | Format-Table -AutoSize
```

`Get-CimInstance ... AntiVirusProduct` reports which antivirus product Windows considers registered. `Get-MpComputerStatus` verifies that the Defender service, antivirus engine, real-time protection, behaviour monitoring, and downloaded-file scanning are enabled, and shows the signature version. `Get-NetFirewallProfile` shows whether the Domain, Private, and Public profiles are on and what their default inbound action is.

Illustrative output:

```text
displayName   : Microsoft Defender Antivirus
productState  : 397568

AMServiceEnabled         : True
AntivirusEnabled         : True
RealTimeProtectionEnabled : True
BehaviorMonitorEnabled   : True
IoavProtectionEnabled    : True
AntivirusSignatureVersion : 1.427.123.0

Name    Enabled DefaultInboundAction
----    ------- --------------------
Domain  True    Block
Private True    Block
Public  True    Block
```

`productState` is an opaque bitmap; use the display name for interpretation. Errors: the SecurityCenter2 namespace is absent on some Server editions, and `Get-MpComputerStatus` fails if the Defender module is not installed or a third-party AV owns the antimalware interface. Verify with `Get-Module -ListAvailable Defender` and the Windows Security app.

### Confirm EDR onboarding

```powershell
# Requires: Defender for Endpoint onboarding already performed
# Purpose: verify the sensor service is running
Get-Service -Name Sense | Select-Object Name, Status, StartType | Format-List
```

`Sense` is the Defender for Endpoint sensor service. `Running` with `Automatic` start type indicates the agent is installed. On non-onboarded machines the service will not exist, which is expected. See [[Endpoint-Detection-and-Response]] for what EDR adds beyond antivirus.

## Advanced considerations

- Passive mode: when a third-party antivirus is registered, Defender Antivirus may run in passive mode, in which it can still scan but does not act as the primary real-time engine. Verify with `Get-MpComputerStatus` (fields such as `AMRunningMode`) before attributing a detection to the wrong product.
- Trial and licensing: EDR features require appropriate licensing and onboarding; installing the AV alone does not provide EDR telemetry.
- Co-management: devices managed by both Configuration Manager and Intune have workload-specific authority; determine which plane controls a setting before troubleshooting.
- Exclusions are shared configuration: a broad path exclusion protects performance but creates a blind spot for every component that respects it. [[Microsoft-Defender-Antivirus]] explains the risks.
- Telemetry volume: enabling rich EDR events increases storage and privacy exposure; [[Endpoint-Telemetry]] covers the trade-offs.
- Verification is continuous: health monitoring should alert when the sensor stops, signatures go stale, or firewall profiles are disabled.

## Summary

Windows protection is a stack: Defender Antivirus for malware, Firewall for network filtering, SmartScreen for reputation, Exploit Protection and ASR for behaviour, Application Control for execution policy, and Defender for Endpoint for EDR telemetry and response. They share data and management planes, which creates power and complexity. Know which component owns a control, which plane configured it, and how to verify the effective value on the device.

## References

- [Microsoft Defender for Endpoint overview](https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-endpoint) — Microsoft Learn, current. Accessed 2026-11-23.
- [Microsoft Defender Antivirus overview](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-antivirus/) — Microsoft Learn, current. Accessed 2026-11-23.
- [Windows Security app](https://support.microsoft.com/en-us/windows/stay-protected-with-windows-security-2d036835-39ad-5dd7-8b18-b6dbde45abdd) — Microsoft Support, current. Accessed 2026-11-23.
- [Attack surface reduction rules](https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference) — Microsoft Learn, current. Accessed 2026-11-23.
- [Windows Defender Application Control](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/windows-defender-application-control/) — Microsoft Learn, current. Accessed 2026-11-23.
- [Get-MpComputerStatus (Defender)](https://learn.microsoft.com/en-us/powershell/module/defender/get-mpcomputerstatus) — Microsoft Learn, updated 2025-05-14. Accessed 2026-11-23.
