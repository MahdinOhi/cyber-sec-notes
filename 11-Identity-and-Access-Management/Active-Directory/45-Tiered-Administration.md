---
title: Tiered Administration
module: Identity and Access Management
category: Active Directory - Security
difficulty: Intermediate
tags:
  - active-directory
  - privileged-access
  - tiering
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - CISA AD secure
  - Microsoft tiering
---

# Tiered Administration

> [!info]+ Key idea
>
> Tiered administration separates administrative accounts and privileged credentials by the sensitivity of the assets they manage. The goal is to stop a compromise on a low-value machine from reaching high-value identity infrastructure.

## Introduction

Credential theft attacks move laterally. An attacker who compromises a workstation looks for credentials that grant access to other machines, then repeats the process. Tiered administration interrupts this chain by ensuring that credentials for powerful systems never appear on less trusted systems.

The common model has three tiers, labeled tier 0, tier 1, and tier 2. Tier 0 contains identity infrastructure such as domain controllers and the directory itself. Tier 1 contains servers and applications. Tier 2 contains user workstations and devices. Administrative accounts are assigned to one tier and are only allowed to authenticate to assets in that tier or higher.

This note explains the model, the rules, and the controls that enforce it. It builds on [[44-Domain-Administrator-Security]] and connects to [[47-Authentication-Policies-and-Silos]] and [[46-Protected-Users]].

> [!important]+ The core rule
>
> A credential may flow downward from a more trusted tier to a less trusted tier, but never upward. A tier 2 compromise must not yield a tier 1 or tier 0 credential.

## The Three Tiers

### Tier 0: Identity Infrastructure

Tier 0 includes assets that control identity and security across the domain.

- Domain controllers.
- Active Directory forest and domain configuration.
- Identity management systems and privileged access management systems.
- Certificate authorities, especially an Active Directory Certificate Services enterprise CA. See [[52-AD-CS-Security]].
- Domain-joined systems that hold domain-wide secrets or can replicate directory data.
- Administrative groups such as Domain Administrators and Enterprise Administrators.

Compromise of tier 0 is compromise of the entire identity plane.

### Tier 1: Servers and Applications

Tier 1 includes servers that provide services but do not control the identity plane.

- Application servers.
- Database servers.
- File and print servers that host business data.
- Web servers and middleware.
- Server administrative accounts with local rights on these machines.

A tier 1 compromise exposes business data and may provide a path toward tier 0 if credentials are reused or if a server holds domain-wide rights.

### Tier 2: Workstations and Devices

Tier 2 includes end-user devices.

- Desktop and laptop computers.
- Tablets and thin clients that authenticate to the domain.
- User accounts and local administrator accounts on those devices.

Tier 2 is the largest and most exposed tier. Users browse the web, open email, and run untrusted content here. Assume tier 2 will be compromised eventually.

```mermaid
flowchart TD
    T0["Tier 0: Identity infrastructure"] --> T1["Tier 1: Servers and applications"]
    T1 --> T2["Tier 2: Workstations and devices"]
    T2 --> X["Compromise stays in tier 2"]
    T0 -. "No upward credential flow" .-> X
```

The diagram shows the trust direction. Arrows point downward from higher trust to lower trust. The dashed line states the rule that credential flow must not reverse. Explain to a learner that a tier 2 compromise is expected; the design goal is to contain it.

## Administrative Accounts per Tier

Each tier needs its own administrative accounts.

- Tier 0 administrators manage domain controllers and directory configuration. Their accounts are members of Domain Administrators or equivalent groups.
- Tier 1 administrators manage servers. Their accounts have local administrative rights on servers but not on domain controllers.
- Tier 2 administrators manage workstations. Their accounts have local administrative rights on workstations but not on servers or domain controllers.

These accounts must be separate from daily-use user accounts. An administrator may hold several accounts, one per tier, and uses each only in its own context.

## Logon Restrictions

The most important control is restricting where each account can log on. Tier 0 accounts should only log on to tier 0 assets. Tier 1 accounts should log on to tier 1 and tier 0 assets if needed, but never tier 2. Tier 2 accounts can log on to tier 2 assets.

Windows provides several ways to enforce this.

1. The user right `Allow log on locally` on domain controllers, restricted to tier 0 administrators.
2. The user right `Deny access to this computer from the network` on servers and workstations, listing higher-tier groups.
3. Authentication policies and silos, described in [[47-Authentication-Policies-and-Silos]].
4. Group Policy settings that control local group membership through Restricted Groups.

> [!warning]+ Deny beats allow
>
> The `Deny access to this computer from the network` right overrides allow rights. Use it carefully in a lab and document every entry. A mistaken deny entry can block legitimate administration.

## Practical Configuration in a Lab

### Restricting Logon with Group Policy

Configure the `Deny access to this computer from the network` setting on a lab OU containing workstations. Add the tier 0 and tier 1 administrative groups.

```powershell
Set-GPRegistryValue -Name 'LAB - Tier 2 Logon Restriction' `
  -Key 'HKLM\SYSTEM\CurrentControlSet\Control\Lsa' `
  -ValueName 'LabDenyTier0' -Type String -Value 'LAB\Domain Admins'
```

Purpose: illustrate the registry-backed nature of a logon restriction in a lab GPO. Prerequisites: the GPO exists and is linked to a workstation OU. Expected result: the value is written into the GPO registry policy. Limitation: production configurations should use the proper security settings node in the Group Policy Management Editor, because deny logon entries are stored in a security template rather than a simple registry value. Verify the exact setting path in your lab version. Do not deploy this to production hosts.

### Verifying Local Group Membership

```powershell
Get-LocalGroupMember -Group 'Administrators' |
  Select-Object Name, PrincipalSource
```

Purpose: list local administrators on a lab workstation. Prerequisites: local administrator rights. Expected output: a table of members and their source domain or local machine. Look for higher-tier accounts that should not be present. If a domain group appears, check whether membership is enforced by a Restricted Groups policy.

### Auditing Logon by Tier

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} |
  Where-Object { $_.Message -match 'LAB\\Tier0Admin' } |
  Select-Object TimeCreated, Id, Message -First 20
```

Purpose: check whether a synthetic tier 0 account authenticated to a lab workstation. Prerequisites: synthetic accounts and Security log access. Expected output: a list of logon events. Any such event on a tier 2 host is a policy violation and should be investigated. Replace the placeholder with your synthetic account name.

## Privileged Access Workstations

A privileged access workstation, abbreviated PAW, is a dedicated computer used only for administrative tasks. It has no email client, no general browsing, and limited software. The administrator uses a separate machine for daily work.

The PAW pattern supports tiering because the administrative credential is only ever entered on a hardened machine. Even if the daily-use machine is compromised, the attacker cannot capture the administrative credential.

Key properties of a PAW include the following.

- Dedicated hardware or a strongly isolated virtual machine.
- Network restrictions that allow access only to administrative interfaces of the target tier.
- No general-purpose applications.
- Credential Guard and application control enabled.
-严格的 account separation between daily and administrative identities.

## Just-in-Time and Just-Enough Administration

Tiering works best with time-limited elevation. Just-in-Time access grants rights only for an approved window. Just-Enough Administration grants only the specific rights needed. These patterns reduce the number of standing privileged accounts and shrink the window of opportunity for an attacker. See `11-Identity-and-Access-Management/Privileged-Access-Management/` notes by path text for the broader PAM design.

## Detection Strategy

Build detections around tier violations.

1. A tier 0 account authenticating to a tier 2 workstation, from event 4624.
2. A tier 1 account authenticating to a tier 2 workstation.
3. A privileged account appearing in a local Administrators group on a lower-tier asset.
4. Changes to the privileged groups themselves, from event 4732 or 4756.
5. A management host contacting an unexpected tier, from network logs.
6. A privileged session originating from a source address outside the administrative network.

Correlate with the account's normal behavior. A single event may be an approved exception; a pattern indicates a problem.

## Incident Response Value

When an incident occurs, tiering limits the blast radius. If the attacker is on a tier 2 machine, the defender knows that any tier 0 or tier 1 credential found there is suspicious. The tier model also guides recovery order: clean tier 0 first, then tier 1, then tier 2. Rebuilding tier 2 from trusted media is cheaper than rebuilding identity infrastructure.

## Common Mistakes

- Treating tiering as documentation only, without logon restrictions.
- Allowing a single account to span multiple tiers.
- Forgetting service accounts that hold server-local rights across tiers.
- Ignoring cloud and hybrid identity systems that also belong in tier 0.
- Placing certificate authorities in tier 1 even though they can issue authentication credentials.
- Allowing help desk staff to use domain administrator credentials for routine workstation tasks.

## Safe Lab Exercise

In an isolated Windows domain, create three synthetic administrative accounts named for tiers and place them in synthetic groups. Create one domain controller, one member server, and one workstation. Configure deny logon rights so the tier 0 group cannot log on to the workstation. Test each account against each asset and record the results in a table. Enable auditing and collect event 4624 for successful and failed attempts. Create a query that lists any successful logon by a higher-tier account on a lower-tier asset. Then create a PAW-like machine with no email or browser and confirm that only the tier 0 account can administer the domain controller from it. Use synthetic identities and never connect the lab to a production network.

## Summary

Tiered administration separates identity infrastructure, servers, and workstations into tier 0, tier 1, and tier 2. Credentials may flow downward but never upward. Each tier has its own administrative accounts, and logon restrictions prevent higher-tier credentials from reaching lower-tier assets. Privileged access workstations, Just-in-Time access, and detection rules complete the design. The result is containment of the expected workstation compromise.

## Enforcing the Tier Model

A tier model remains a diagram until logon rights, account separation, and detections enforce it. This section translates the model into controls that can be built and verified in a lab.

### Step-by-Step Detail

1. Classify assets into tier 0, tier 1, and tier 2 and record the classification.

2. Create separate administrative accounts for each tier and place them in corresponding groups.

3. Configure logon restrictions so higher-tier accounts cannot reach lower-tier assets.

4. Build a privileged access workstation for tier 0 administration.

5. Write detections for tier violations using logon events and group membership changes.


### Practical Exercises in the Lab

#### Exercise 1

Create three synthetic administrative accounts and test each against all three asset classes. Record allow and deny results in a matrix.

#### Exercise 2

Configure a deny logon right on the workstation OU and confirm the tier 0 account cannot log on there.

#### Exercise 3

Build a query that lists any successful logon by a tier 0 account on a tier 2 host and test it with a deliberately allowed exception.

### Common Mistakes and Misconceptions

- Putting certificate authorities in tier 1. They issue authentication credentials and belong in tier 0.

- Allowing one account to span tiers for convenience. This defeats the model.

- Ignoring service accounts in the tier design.

- Implementing tiering as documentation without logon restrictions.

- Forgetting hybrid identity systems that hold tier 0 secrets.


### Case Study with Synthetic Accounts

A synthetic organization places a domain administrator account on a help desk workstation for convenience. The workstation is compromised and the account is used to change a GPO. The incident review identifies the tier violation immediately because the logon source was a tier 2 asset. Remediation creates separate accounts, restricts logon, and provides a privileged access workstation for administrative tasks.

### Large-Scale and Advanced Considerations

Tiering works best with Just-in-Time and Just-Enough Administration from the privileged access management discipline. Reduce standing privilege, grant time-limited elevation, and record sessions. Extend the model to cloud and hybrid identity so that a compromise in one plane cannot cross to the other. Review the asset classification as the environment changes.

### Key Takeaways

Tiering separates identity infrastructure, servers, and workstations. Credentials flow downward only. Enforce with logon restrictions, separate accounts, privileged access workstations, and detections. Include certificate authorities and hybrid identity in tier 0.

## Worked Example: Building a Three-Tier Lab

Create three synthetic administrative accounts and three groups named for tiers. Classify the lab domain controller as tier 0, the member server as tier 1, and the client as tier 2. Configure logon restrictions so the tier 0 group cannot log on to tier 2 and the tier 1 group cannot log on to tier 2. Test each account against each asset and record allow or deny in a matrix. Review event 4624 for each attempt and confirm the source address matches the expected host.

Add a privileged access workstation as a dedicated lab machine. Allow only the tier 0 group to administer the domain controller from it. Remove email and browser applications from that machine in the lab to model the pattern. Confirm that the daily-use account cannot be used there. This exercise shows how tiering and privileged access workstations reinforce each other.

Now create a violation. Temporarily allow the tier 0 account to log on to the workstation and generate an event. Write a query that finds it. The query should flag a tier 0 account authenticating to a tier 2 host. Test it against the baseline first to confirm it produces no alerts when the environment is clean.

## Detailed Design Considerations

Classify assets by what they can affect, not by their physical location. A server that can issue certificates belongs in tier 0 even if it sits in a server room. A management host that can control domain controllers belongs in tier 0. A hybrid identity system that synchronizes privileged attributes also belongs in tier 0. Record the classification and review it when new systems are added.

Separate identities completely. An administrator holds a daily account for email and a privileged account for administration. The privileged account never appears on a lower-tier machine. Use Just-in-Time elevation from the privileged access management discipline so that standing privilege is minimized. Combine with Protected Users and authentication silos so that even a stolen credential is hard to use outside the intended hosts.

## Incident Case: Lateral Movement Contained

A synthetic workstation is compromised. The attacker finds a local administrator hash that is unique to that machine, so it grants no access elsewhere. The attacker then tries to reach a member server with a tier 1 account that is denied by logon restrictions. Finally the attacker attempts to use a tier 0 account that was never present on the workstation. The incident stops at tier 2. The review confirms that the tier model converted a potential domain compromise into an isolated workstation rebuild.

## Consolidating the Tier Model

To finish this topic, consolidate what has been covered into a reusable mental model for tiered administration. The model has four parts: the mechanism, the evidence it leaves, the controls that stop it, and the recovery steps when it succeeds. Each part is useful on its own, but the value comes from moving between them during an investigation or a design review.

### Mechanism in Summary Form

The following statements capture the technical core. Read each one and explain it in your own words before moving on. If a statement cannot be explained clearly, return to the relevant section earlier in this note.

1. Tier 0 contains identity infrastructure including domain controllers, certificate authorities, and privileged groups.

2. Tier 1 contains servers and applications; tier 2 contains workstations and devices.

3. Credentials may flow downward but must never appear on a lower-trust tier.

4. Logon restrictions and separate accounts enforce the model at the boundary.

5. Privileged access workstations isolate administrative sessions from daily work.

6. Just-in-Time and Just-Enough Administration reduce standing privilege.


### Evidence and Verification Checklist

Evidence is only useful when it is collected deliberately. The following checks turn the mechanism into observable facts. Run each one in the isolated lab, record what you see, and compare the result with the expected behavior described in this note. Do not assume a value from documentation alone; Windows versions differ in event text and field names.

1. Classify every lab asset and record the classification with a rationale.

2. Create separate administrative accounts for each tier and test all allowed and denied combinations.

3. Review local administrator groups on lab machines for higher-tier accounts.

4. Build a detection for a tier 0 account authenticating to a tier 2 host.

5. Confirm that the privileged access workstation has no general-purpose applications.


### Response and Recovery Sequence

When the control fails, work in a fixed order. Preserve evidence first, because a cleanup action can overwrite the record that explains the incident. Identify the source and scope before removing access. Then restore configuration from a known baseline and verify that the system returns to the expected state. The sequence below is a teaching example; a real incident follows the organization's approved procedure.

1. Treat any higher-tier credential found on a lower-tier host as a policy violation.

2. Determine how the credential crossed the boundary and which assets were accessed.

3. Remove the account from the local group and purge tickets on the affected host.

4. Rotate the credential and review directory changes made with it.

5. Rebuild the lower-tier host from trusted media.


### The Transferable Lesson

Tiering converts an assumed boundary into an enforced one. Its value appears during an incident: a workstation compromise stays contained because the credentials needed to move upward simply are not present. The model is only as strong as its least-enforced boundary.

Keep this model with the lab notes. Revisit it when studying related notes in this category, because the same four-part structure applies to most identity attacks and controls. The goal is not to memorize steps but to recognize the shape of a problem quickly and know which evidence to seek.

## Additional Worked Scenarios

The following scenarios apply the ideas in this note to small, complete problems. Each one uses the isolated lab and synthetic identities only. Work through them in order, because later scenarios build on the habits formed in earlier ones. Write down the evidence you collected and the decision you made; the written record is as valuable as the commands.

### Scenario 1: Three Accounts Three Assets

Setup. Three synthetic administrative accounts and three asset classes exist. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Test every account against every asset and record the allow and deny matrix. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The matrix makes the tier boundary concrete and reveals any unintended access. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 2: Privileged Workstation

Setup. A dedicated lab machine is prepared as a privileged access workstation. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Remove general applications and allow only the tier 0 group to administer the domain controller. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Administrative credentials are now confined to a hardened endpoint. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 3: Detected Violation

Setup. A tier 0 account logs on to a tier 2 host in the lab. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Write a query that finds the event and test it against a clean baseline first. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The detection fires only for the deliberate violation, demonstrating precision. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 4: Contained Compromise

Setup. A tier 2 workstation is compromised in the exercise. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Inventory credential material present on the host and confirm no higher-tier credential exists. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The incident stays contained because the tier model removed the upward path. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### How to Use These Scenarios

After completing all scenarios for tiered administration, write a one-page summary that answers four questions. What was the mechanism? What evidence revealed it? Which control prevented or limited it? What would you do first in an incident? If you cannot answer a question without looking back, revisit that part of the note. The purpose is fluency, not memorization.

## References

- [Microsoft: Tiered Administration Model](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/implementing-tiered-administration) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Privileged Access Workstations](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-workstations) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Securing Active Directory Administrative Groups](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/active-directory-administrative-groups) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Authentication Policies and Silos](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/authentication-policies-and-authentication-silos) — Microsoft. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
- [MITRE ATT&CK: Lateral Movement](https://attack.mitre.org/tactics/TA0008/) — MITRE. Accessed 2026-11-27.
- [NIST SP 800-53 AC-6 Least Privilege](https://pages.nist.gov/800-53-Rev5/sp800-53r5.html) — NIST. Accessed 2026-11-27.
