---
title: Skeleton Key
module: Identity and Access Management
category: Active Directory - Attacks
difficulty: Advanced
tags:
  - active-directory
  - credential-access
  - domain-controller
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MITRE ATT&CK T1556.001
  - Microsoft LSA
---

# Skeleton Key

> [!info]+ Key idea
>
> A skeleton key is a domain-wide backdoor installed in the authentication process on a domain controller that accepts one shared password for any account. It requires domain administrator access to install and leaves the domain controller running normally.

## Introduction

A skeleton key attack installs a backdoor into the Local Security Authority, abbreviated LSA, on a domain controller. The injected code modifies the authentication path so that a single password works for any user account. The attacker can then authenticate as any account without knowing its real password.

This is a domain-wide persistence technique. It is not a protocol weakness in Kerberos or NTLM; it is a modification of the domain controller's authentication component. Because the domain controller continues to function normally, the attack can remain hidden for a long time.

This note covers prerequisites, mechanism, behavior, impact, indicators, detection sources, mitigations, incident response, and a safe lab exercise. It builds on [[51-Domain-Controller-Security]] and [[56-Golden-and-Silver-Ticket]].

> [!warning]+ Authorized lab only
>
> Installing a skeleton key requires domain administrator rights and modifies a domain controller. Practice only in an isolated lab domain with synthetic accounts. Never modify a production domain controller.

## Prerequisites

1. Domain administrator or equivalent rights on the domain.
2. Local administrator access to a domain controller.
3. Ability to load code into the LSA process, often through a security support provider or injection technique.
4. A maintenance window in a lab, because the technique usually requires a domain controller restart to take effect.

The attack is post-compromise. It is used to maintain access after an attacker already controls the domain.

## Mechanism

### Local Security Authority

LSA is the Windows component that handles authentication. On a domain controller, LSA processes logon requests and works with the Kerberos KDC and Netlogon. Security support providers, abbreviated SSPs, are modules that LSA loads to support different authentication packages.

### The Backdoor

A skeleton key implants a malicious security support provider or patches the authentication code. The injected logic checks submitted passwords against a secret value chosen by the attacker. If the password matches, the backdoor accepts the authentication regardless of the account's real password.

The result is a master password that works for any account in the domain. The attacker can authenticate as a synthetic administrator without knowing that account's actual password.

```mermaid
flowchart TD
    A["Attacker has domain admin rights"] --> B["Install malicious LSA component"]
    B --> C["Restart domain controller"]
    C --> D["LSA loads malicious component"]
    D --> E["Any account authenticates with shared secret"]
    E --> F["Attacker gains domain-wide access"]
```

The diagram shows the installation path and the resulting behavior. Explain to a learner that the attack changes the verifier, not the password database. The stored password hashes remain unchanged, which is why directory-based audits may not reveal the attack.

## Behavior During Authentication

When a user logs on, LSA evaluates the supplied credential. With a skeleton key present, the malicious component first checks whether the password equals the attacker's shared secret. If it does, authentication succeeds for the requested account. Otherwise, normal authentication proceeds.

This behavior affects both interactive logon and network authentication handled by the domain controller, depending on how the backdoor is implemented. The exact behavior depends on the tool and Windows version; study it in a lab rather than assuming details.

### Why It Is Stealthy

- The domain controller keeps working normally.
- Account passwords and hashes in the directory are unchanged.
- Legitimate logons continue to work.
- The malicious component may be loaded as an SSP, which is a normal mechanism.
- Standard ticket-based detections may not trigger because the KDC issues tickets normally after the backdoor accepts the password.

## Impact

An attacker with a skeleton key can authenticate as any domain account, including domain administrators, without knowing their passwords. This provides persistent domain-wide access. The backdoor survives password changes for ordinary accounts because it does not depend on their passwords. It survives until the domain controller is cleaned or rebuilt.

> [!important]+ Not a ticket forgery
>
> A skeleton key produces legitimate tickets because the KDC believes authentication succeeded. This differs from golden ticket attacks, where the attacker forges a ticket. Detection must focus on the domain controller itself.

## Indicators

- A new or unknown dynamic link library referenced in the LSA security support provider registry configuration.
- A domain controller restart associated with administrative activity.
- Unexpected authentication successes for an account from an unusual source after a password change.
- A password that works across many unrelated accounts. This is difficult to observe from logs alone.
- LSA loading an unsigned or unusual module, visible through process inspection.
- File creation in system directories followed by LSA configuration changes.
- Security log events 4616 or related system time and service changes around the installation window.

### Registry Location

The list of security support providers is stored under the LSA registry key. On a lab domain controller, inspect it and compare with a baseline.

```powershell
Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' -Name 'Security Packages' |
  Select-Object -ExpandProperty 'Security Packages'
```

Purpose: list configured security support provider packages on a lab domain controller. Prerequisites: local administrator rights. Expected output: an array of package names such as `kerberos`, `msv1_0`, and others. Compare with a known baseline from before the lab exercise. Error handling: if the property is missing or access is denied, check rights and path. Limitation: an attacker can hide a module by other means; this check is one part of a hunt.

## Detection Sources

1. Registry monitoring for changes to `HKLM\SYSTEM\CurrentControlSet\Control\Lsa`, especially the `Security Packages` value.
2. File integrity monitoring on domain controller system directories.
3. Sysmon event 1 for process creation around installation, and event 7 for image loads where configured.
4. LSA process module inventory compared with a baseline.
5. Security log events for logons from accounts at unusual times or sources.
6. Endpoint detection alerts for LSA injection or unsigned modules loaded into LSA.
7. Domain controller restart events correlated with administrative logons.

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; Id=6006,6008} -MaxEvents 20 |
  Select-Object TimeCreated, Id, Message
```

Purpose: list lab domain controller shutdown and unexpected restart events. Prerequisites: local rights. Expected output: event records with timestamps. Correlate any restart with administrative activity and LSA configuration changes. Limitation: restarts have many legitimate causes; use this as context, not proof.

## Mitigations

1. Restrict domain administrator rights and logon to domain controllers. See [[44-Domain-Administrator-Security]].
2. Use tiered administration so domain controller access is limited to tier 0. See [[45-Tiered-Administration]].
3. Enable Credential Guard and LSA protection, which block unsigned code from loading into LSA.
4. Deploy application control to prevent unauthorized binaries.
5. Monitor LSA registry configuration and file integrity on domain controllers.
6. Forward domain controller logs to a protected collector. See [[51-Domain-Controller-Security]].
7. Rebuild compromised domain controllers from trusted media rather than attempting in-place cleanup.

> [!important]+ LSA protection is a strong control
>
> Running LSA as a protected process prevents many injection and module-loading techniques. Enable it in the lab, verify compatibility, and then deploy it to domain controllers.

## Incident Response

If a skeleton key is suspected, treat the domain controller as fully compromised.

1. Isolate the domain controller from the network after preserving volatile evidence.
2. Inspect LSA configuration and loaded modules against a trusted baseline.
3. Review administrative logons and restarts in the days before detection.
4. Determine which accounts were accessed with the backdoor.
5. Rebuild the domain controller from trusted media. Do not rely on in-place removal.
6. Rotate privileged credentials and review directory changes for persistence.
7. Check other domain controllers for the same backdoor, since an attacker with domain rights may have installed it on several.

## Safe Lab Exercise

Use an isolated domain with a lab domain controller and synthetic accounts. Record a baseline of the `Security Packages` value and the loaded modules in LSA. In the lab, install a benign test module as a security support provider using an appropriate lab procedure that documents the exact steps for your Windows version, then restart the domain controller. Confirm the module appears in the LSA configuration and that a test authentication behaves as expected for the lab tool you used. Detect the change by comparing the registry value with the baseline and reviewing system restart events. Remove the module and restore the baseline, then confirm detection still flags the original deviation from the saved baseline. Use only synthetic accounts and keep all artifacts in the lab. Do not install real credential-stealing tools.

## Summary

A skeleton key is a backdoor in the domain controller's LSA that accepts one shared password for any account. It requires domain administrator rights to install and is a persistence technique, not a protocol flaw. Because it leaves passwords and hashes unchanged, detection focuses on LSA configuration, module loading, and restarts. Strong controls include restricted domain administrator access, LSA protection, Credential Guard, application control, and monitoring of domain controller integrity. Recovery requires rebuilding the domain controller from trusted media.

## Advanced Operational Detail

A skeleton key changes the verifier on the domain controller rather than the stored passwords. That makes directory-based password audits blind to it. Detection focuses on the integrity of the authentication component and on anomalous authentication success after the implant is installed.

### Detection Engineering Notes

Build detection around observable facts rather than assumptions. The following sources are useful in the isolated lab. For each one, collect a baseline first, then generate the lab activity and confirm the expected record appears. Record the exact event text you observe, because field names differ between Windows versions.

1. Monitor changes to the LSA security packages registry value on domain controllers. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

2. Collect file integrity events for system directories on domain controllers. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

3. Review event 4624 for logons by accounts at unusual times or from unusual sources. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

4. Correlate domain controller restarts with administrative logons. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

5. Collect endpoint detection alerts for unsigned modules loaded into LSA. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.


### Incident Response Playbook

Use this playbook only in the lab. A real incident follows an approved organizational procedure with legal and communications involvement.

1. Isolate the domain controller after preserving volatile evidence. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

2. Inspect LSA configuration and loaded modules against a trusted baseline. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

3. Review administrative logons and restarts before detection. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

4. Determine which accounts were accessed with the backdoor. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

5. Rebuild from trusted media rather than attempted in-place cleanup. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

6. Check other domain controllers for the same implant. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.


### Common Mistakes and Misconceptions

- Assuming password rotation removes the backdoor.

- Treating the attack as a protocol flaw in Kerberos or NTLM.

- Ignoring a domain controller restart because restarts are common.

- Relying only on directory audit logs.

- Attempting in-place cleanup instead of rebuilding.

- Leaving domain administrator rights broadly assigned.


### Additional Lab Exercises

#### Exercise 1

Record a baseline of the LSA configuration on a lab domain controller. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 2

Install a benign test module as a security support provider and detect the deviation from baseline. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 3

Review restart events and correlate them with the configuration change. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.


### Closing Perspective

The technique described in this note is one step in a chain. An attacker needs discovery, access, and a path to the target. Removing any one step breaks the chain. Defensive work is therefore layered: reduce what a low-privilege account can learn, protect credentials on endpoints, restrict where privileged identities can be used, and monitor for the anomalies that remain. Practice the entire chain in the lab so that the defensive controls are understood in context rather than as isolated settings.

## Consolidating Authentication Implant Defense

To finish this topic, consolidate what has been covered into a reusable mental model for the skeleton key attack. The model has four parts: the mechanism, the evidence it leaves, the controls that stop it, and the recovery steps when it succeeds. Each part is useful on its own, but the value comes from moving between them during an investigation or a design review.

### Mechanism in Summary Form

The following statements capture the technical core. Read each one and explain it in your own words before moving on. If a statement cannot be explained clearly, return to the relevant section earlier in this note.

1. A skeleton key is a backdoor in the domain controller authentication component.

2. It accepts one shared secret for any account without changing stored hashes.

3. Installation requires domain administrator rights and usually a restart.

4. Directory password audits do not reveal the implant.

5. Detection focuses on LSA configuration, module integrity, and anomalous logons.

6. Recovery requires rebuilding the domain controller from trusted media.


### Evidence and Verification Checklist

Evidence is only useful when it is collected deliberately. The following checks turn the mechanism into observable facts. Run each one in the isolated lab, record what you see, and compare the result with the expected behavior described in this note. Do not assume a value from documentation alone; Windows versions differ in event text and field names.

1. Baseline the LSA security packages value on each domain controller.

2. Collect file integrity events for system directories.

3. Review restarts and correlate them with administrative logons.

4. Collect endpoint alerts for unsigned modules loaded into LSA.

5. Review logons for accounts used at unusual times or sources.


### Response and Recovery Sequence

When the control fails, work in a fixed order. Preserve evidence first, because a cleanup action can overwrite the record that explains the incident. Identify the source and scope before removing access. Then restore configuration from a known baseline and verify that the system returns to the expected state. The sequence below is a teaching example; a real incident follows the organization's approved procedure.

1. Isolate the domain controller after preserving volatile evidence.

2. Inspect LSA configuration and loaded modules against the baseline.

3. Determine which accounts were accessed with the backdoor.

4. Rebuild from trusted media and rotate privileged credentials.

5. Check all other domain controllers for the same implant.


### The Transferable Lesson

An authentication implant defeats controls that assume the verifier is trustworthy. The defense is integrity monitoring of the verifier itself, tight control of who can modify a domain controller, and a recovery plan that rebuilds rather than repairs.

Keep this model with the lab notes. Revisit it when studying related notes in this category, because the same four-part structure applies to most identity attacks and controls. The goal is not to memorize steps but to recognize the shape of a problem quickly and know which evidence to seek.

## Additional Worked Scenarios

The following scenarios apply the ideas in this note to small, complete problems. Each one uses the isolated lab and synthetic identities only. Work through them in order, because later scenarios build on the habits formed in earlier ones. Write down the evidence you collected and the decision you made; the written record is as valuable as the commands.

### Scenario 1: Baseline

Setup. The LSA configuration on a lab domain controller is recorded. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Add a benign test module as a security support provider and restart. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The deviation from baseline is visible in the registry value. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 2: Detection

Setup. Restart events and configuration changes are collected. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Write a query that flags a change to the LSA security packages value. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The implant produces a detectable configuration change. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 3: Authentication Effect

Setup. A test authentication is performed with the lab implant. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Observe that the shared secret works for multiple synthetic accounts. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The verifier was changed, not the stored passwords. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 4: Recovery

Setup. The domain controller is rebuilt from trusted media. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Restore from baseline and confirm the malicious module is absent. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. In-place cleanup is unreliable; rebuild is the correct response. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### How to Use These Scenarios

After completing all scenarios for authentication implants, write a one-page summary that answers four questions. What was the mechanism? What evidence revealed it? Which control prevented or limited it? What would you do first in an incident? If you cannot answer a question without looking back, revisit that part of the note. The purpose is fluency, not memorization.

## Study Questions with Guidance

Question one asks why password rotation does not remove a skeleton key. The answer is that the backdoor changes the verifier, not the stored hashes. Rotating passwords leaves the malicious component in place. Question two asks why directory audits miss it. The answer is that no directory attribute records the change; it lives in the domain controller's authentication configuration. Question three asks why rebuild is preferred over in-place cleanup. The answer is that an attacker with domain rights may have modified several components, and trusted media removes all of them at once.

For each question, write a two-sentence answer and then find the evidence in the lab that supports it. This turns abstract reasoning into an evidence-backed understanding. Compare your answer with the incident response sequence earlier in the note and check that nothing is missing.

## Reference Checklist

Keep the following artifacts as study evidence. The baseline of the security support provider list. The event records for the restart and the configuration change. The comparison that shows the deviation. The rebuild verification that shows the module is absent. These four artifacts describe the complete lifecycle of detection and recovery. Store only synthetic data and delete the artifacts during cleanup.

## Final Consolidation

A skeleton key changes the verifier on the domain controller. Because stored hashes and account passwords remain unchanged, password audits and directory reviews do not reveal it. The defender must watch the integrity of the authentication component itself.

The checklist is short but demanding. Baseline the security support provider list on every domain controller. Monitor changes to that configuration. Collect file integrity and endpoint alerts for modules loaded into LSA. Correlate restarts with administrative logons. Investigate any deviation as a tier 0 event.

Recovery is deliberately severe. Rebuild from trusted media rather than attempting in-place removal. Rotate privileged credentials and check every other domain controller for the same implant. The cost of a rebuild is far below the cost of leaving a domain-wide backdoor in place.

## References

- [MITRE ATT&CK: Skeleton Key T1556.001](https://attack.mitre.org/techniques/T1556/001/) — MITRE. Accessed 2026-11-27.
- [Microsoft: LSA (Local Security Authority)](https://learn.microsoft.com/en-us/windows/win32/secauthn/local-security-authority-lsa) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Configure LSA protection](https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/configuring-additional-lsa-protection) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Credential Guard](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/credential-guard) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Security Support Providers](https://learn.microsoft.com/en-us/windows/win32/secauthn/security-support-providers) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Audit Logon Events](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-logon-events) — Microsoft. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
