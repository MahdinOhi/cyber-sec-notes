---
title: Windows Update for Business
aliases:
  - WUfB
  - Update Rings and Deferrals
  - WSUS and Intune Update Management
tags:
  - system-security
  - patch-management
  - windows
  - policy
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Windows Update for Business

> [!info]+ Key idea
>
> Windows Update for Business is a set of policies and services that let an organisation control when devices receive quality and feature updates, group them into rings, and set deadlines, instead of letting every PC update on its own schedule.

## Why central control is needed

On an unmanaged Windows PC, updates arrive on Microsoft's schedule. In an organisation this is problematic: a feature update can break a line-of-business application, and a restart during a critical business period can disrupt work. At the same time, leaving devices unpatched is dangerous.

Windows Update for Business (WUfB) resolves this by giving administrators policy controls over:

- When quality updates are offered (deferral in days).
- When feature updates are offered (deferral in days) and which version is targeted.
- How long a device can postpone a restart before a deadline forces it.
- Which subset of devices receives an update first (rings).
- Whether peer-to-peer delivery or specific network options are used.

WUfB is a set of policies delivered through Group Policy or Microsoft Intune (a cloud-based device management service) together with the Windows Update service. It is not a separate update catalogue.

## Servicing: quality and feature tracks

Windows uses two servicing tracks, described in [[Operating-System-Updates]]:

- Quality updates are monthly cumulative fixes for the current Windows version.
- Feature updates are twice-yearly upgrades to a new Windows version.

WUfB policies control each track independently. This is important because an organisation can defer feature updates for compatibility testing while continuing to receive monthly security fixes. The result is a device that is secure but on a slightly older feature version, which is an acceptable and common state.

```mermaid
flowchart TD
    A["Monthly quality update released"] --> B["Deferral policy waits N days"]
    B --> C["Ring 1 receives update first"]
    C --> D["Ring 2 after observation"]
    D --> E["Ring 3 receives update"]
    F["Feature update released"] --> G["Feature deferral waits M days"]
    G --> H["Serving profile selects target version"]
    H --> I["Feature update offered through rings"]
```

Reading the diagram: the two tracks have separate deferral controls but both flow through rings, so early rings act as a test group for each type of update.

## Deferrals and deadlines

A deferral is a policy that delays when an update becomes available to a device. Common policies include:

- Select when Quality Updates are received: a deferral period in days, typically 0 to 30.
- Select when Feature Updates are received: a deferral period in days, often 0 to 365.
- Servicing profile or feature update version: selects which feature version devices move to.

A deadline is different from a deferral. A deferral controls when an update is offered; a deadline controls how long the user can postpone installation and restart before it is enforced. Policies such as "Configure deadline for automatic Updates and restart" and "Always restart at the specified deadline" make the restart predictable.

> [!important]+ Deferral is not a permanent exemption
>
> A deferred update still arrives. Deferrals exist to give testing time, not to avoid patching forever. A device that is perpetually deferred will eventually lose support.

Example policy values (fictional, illustrative):

| Policy | Example value | Effect |
|---|---|---|
| Quality update deferral | 7 days | Updates offered one week after release |
| Feature update deferral | 120 days | Feature upgrade offered four months after release |
| Quality update deadline | 7 days | Restart enforced one week after update is offered |
| Active hours | 08:00 to 18:00 | No automatic restart during working day |
| Servicing profile | Windows 11 24H2 | Target a specific feature version |

## Update rings

A ring is a group of devices that receives updates at a given time. Rings implement staged rollout ([[Patch-Deployment]]) for Windows.

- Ring 0: a small group of IT and test devices, possibly with no deferral, to catch problems first.
- Ring 1: early adopters and low-risk users.
- Ring 2: the broad population of standard users.
- Ring 3: critical or sensitive devices, sometimes with longer deferral.

In Intune, these are configured as update rings (software update policies) with settings for deferral, deadline, and restart behaviour. In Group Policy, similar behaviour is achieved by applying different policies to different organisational units or security groups.

The value of rings is containment. If a quality update causes a problem, it affects Ring 0 first, where the impact is small and the feedback is fast. The organisation can pause the wider rollout while investigating.

## WSUS and the WUfB blend

WSUS (Windows Server Update Services) is an on-premises server that approves and distributes updates to computers in an organisation. Administrators can approve specific updates, decline others, and report on compliance. It gives fine control but requires server infrastructure and maintenance.

WUfB is cloud-led: devices receive updates directly from Microsoft according to policy. It has less granular approval control than WSUS but much less infrastructure.

Many organisations use a blend:

- Devices with internet access use WUfB policies for quality and feature updates.
- A WSUS server remains for scenarios requiring strict approval of specific updates, such as isolated networks or regulatory constraints.
- Intune can manage update policies while WSUS handles content for certain device groups.

> [!note]+ Choosing between WSUS and WUfB
>
> WUfB suits modern, cloud-connected fleets that want policy-based control with low overhead. WSUS suits environments that need explicit per-update approval or have many devices with limited internet access. The blend lets an organisation migrate gradually.

## Intune concepts

Microsoft Intune is a cloud-based unified endpoint management service. For updates it provides:

- Software update policies (update rings) for Windows 10 and 11, controlling deferral, deadline, and restart behaviour.
- Feature update policies to target a specific Windows version.
- Quality update policies for expedited fixes outside the normal ring.
- Driver and firmware update policies where supported.
- Compliance policies that can mark a device non-compliant if it is missing required updates, which can be linked to conditional access.

A simple example policy set (fictional):

| Policy | Target group | Quality deferral | Feature deferral | Deadline |
|---|---|---|---|---|
| Ring 0 - IT test | it-test | 0 days | 30 days | 2 days |
| Ring 1 - early | early-adopters | 3 days | 90 days | 5 days |
| Ring 2 - broad | all-staff | 10 days | 180 days | 7 days |
| Critical servers | server-critical | 5 days | 365 days | 14 days |

Groups and policies are the mechanism; the numbers are illustrative and should be set to match organisational risk and testing capacity.

## Verification and reporting

WUfB reports through Intune or the Microsoft Endpoint Manager admin centre, showing update compliance, devices with updates pending, and deferral status. On a device, the same commands from [[Windows-Update]] verify what is actually installed:

```powershell
# Illustrative verification on a managed device
Get-HotFix -Id KB5034121
Get-CimInstance Win32_QuickFixEngineering | Select-Object -First 3 HotFixID, InstalledOn
```

Compliance reporting is covered in [[Patch-Compliance]]. The important point is that policy shows what should happen, while `Get-HotFix` shows what did happen.

## Security analysis

- Too-long deferrals stretch the window of exposure; balance testing time against risk, especially for KEV-listed flaws.
- Rings without a pause mechanism can push a bad update to the whole fleet quickly; make sure there is a way to halt a ring.
- Deadlines that are too short disrupt users; deadlines that are too long leave pending reboots and inactive fixes.
- Devices that are offline or not managed by policy will not receive updates as expected; monitor for stale devices.
- Mixing WSUS and WUfB without a clear design can cause conflicting policy and confusing compliance data.

## A worked deferral calculation

Deferral numbers are easier to choose when you work backwards from a deadline. Suppose a fictional organisation requires all critical quality updates to be verified within 21 days of publication. It allows 3 days for the vendor's initial rollout, 7 days of deferral, and 5 days for its own testing and deployment, leaving 6 days of margin.

```text
21-day target - 3-day vendor rollout - 7-day deferral - 5-day internal work = 6-day margin
```

If the organisation increased the deferral to 14 days, the margin would disappear and the target would be missed. This arithmetic is why deferral values should be set from an overall remediation objective rather than chosen arbitrarily. Feature updates have more room because they are not usually emergency fixes, but they still need a deadline that falls before the current version loses support.

## Reporting and Windows Autopatch

Update rings and policies are only useful if their outcome is visible. Intune and the Microsoft Endpoint Manager admin centre report on update compliance by policy, showing devices that are up to date, pending, failed, or deferred. These reports answer policy-level questions, but they must be reconciled with device-level evidence from `Get-HotFix` and `Get-CimInstance Win32_QuickFixEngineering` ([[Windows-Update]]) because policy can report an update as installed while a reboot is still pending.

Windows Autopatch is a Microsoft service that automates much of this management for eligible organisations: it handles update rings, feature updates, and driver updates for enrolled devices. It reduces administrative overhead but does not remove the need to test line-of-business applications or to understand the underlying policy model. Treat it as an implementation of the architecture in [[Automated-Patch-Management]], not as a replacement for a patch policy.

> [!note]+ Policy tells you the intent; the host tells you the truth
>
> A compliance report generated from policy is a statement about what should happen. Verification on the device is a statement about what did happen. Compliance programmes need both.

## Summary

Windows Update for Business provides policy control over Windows servicing: quality and feature updates are deferred independently, deadlines enforce installation and restart, and rings stage the rollout. WSUS offers per-update approval on-premises, while Intune delivers cloud policies and compliance reporting; many organisations blend them. The controls speed up safe deployment, but deferrals must be time-limited and verified on devices with `Get-HotFix` or CIM queries.

## References

- [Microsoft Learn: Configure update settings (Windows Update policy CSP)](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-update) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Microsoft Intune documentation](https://learn.microsoft.com/en-us/intune/) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Troubleshoot Windows Update problems](https://learn.microsoft.com/en-us/windows/deployment/update/windows-update-troubleshooting) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: How Windows Update works](https://learn.microsoft.com/en-us/windows/deployment/update/how-windows-update-works) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Windows Server Update Services (WSUS)](https://learn.microsoft.com/en-us/windows-server/administration/windows-server-update-services/get-started/windows-server-update-services-wsus) — Microsoft, current. Accessed 2026-11-23.
