---
title: DCSync
module: Identity and Access Management
category: Privileged Access Management
difficulty: advanced
tags:
  - privileged-access-management
  - dcsync
  - active-directory
  - attack
  - replication
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MITRE ATT&CK
  - Microsoft Learn
---

# DCSync

> [!info]+ Key idea
>
> DCSync abuses the Active Directory replication protocol to ask a domain controller for account password data. An attacker with replication rights can retrieve hashes for any account, including KRBTGT, without logging on to a domain controller.

> [!warning]+ Authorized practice only
>
> This note is written for detection and defense in an isolated lab domain with synthetic accounts. Do not invoke replication APIs against systems you do not own or have written permission to test. No real hashes or credentials appear in examples.

## Introduction

Domain controllers replicate directory data between themselves. That is how changes made at one site reach the others. The replication protocol is a legitimate and necessary part of Active Directory. DCSync turns that legitimate feature into a credential theft tool.

Instead of dumping a domain controller's database file, an attacker calls the replication API remotely and asks the domain controller to send password data for specific accounts or for the whole directory. The domain controller believes the request comes from another domain controller that has the right to replicate. It replies with the requested data.

MITRE ATT&CK classifies DCSync as T1003.006 under OS Credential Dumping. It is one of the most damaging credential theft techniques because it can recover the hash of the KRBTGT account, which enables the Golden Ticket attack described in [[31-Golden-and-Silver-Ticket|Golden and Silver Ticket]].

## Background: Directory Replication

Active Directory stores objects such as users, groups, and computers in a naming context. Domain controllers replicate changes to a naming context using the Directory Replication Service (DRS) Remote Protocol, documented by Microsoft as MS-DRSR. The core operation for pulling changes is `IDL_DRSGetNCChanges`, which has Opnum 3.

Replication is not open to everyone. To replicate a naming context, a principal needs specific extended rights on the directory partition, commonly described as:

- DS-Replication-Get-Changes, which allows replication of changes to the partition.
- DS-Replication-Get-Changes-All, which allows replication of all attributes, including secrets such as password hashes.

Members of Domain Admins and Enterprise Admins typically hold these rights. Domain controller computer accounts also hold them. That is why compromise of a single domain administrator account is enough to perform DCSync.

> [!note]+ Why both rights matter
>
> The first right permits replication. The second permits replication of sensitive attributes. An account with only the first may not receive password hashes. Attackers seek accounts with the full set.

## Attack Prerequisites

- A domain account with replication rights on a naming context. Usually this is a domain or enterprise administrator, or an account deliberately granted replication rights.
- Network access to a domain controller on the ports used by the DRS remote protocol.
- Code that can call the replication API. MITRE notes that DCSync functionality appears in credential dumping tools such as the `lsadump` module in Mimikatz, and a legacy variant called NetSync uses an older replication protocol.
- An objective: recover hashes for specific accounts, or for all accounts including KRBTGT.

> [!important]+ No domain controller logon required
>
> DCSync is a remote API call. The attacker does not need an interactive session on the domain controller. This makes it quieter than dumping a local database file and highlights the value of monitoring replication requests from non-domain-controller hosts.

## Attack Mechanism

1. The attacker obtains an account with replication rights. This may come from credential theft, Pass-the-Hash, or a previous privilege escalation.
2. The attacker connects to a domain controller using the DRS remote protocol.
3. The attacker calls `IDL_DRSGetNCChanges` to request changes for a naming context, often targeting specific user objects.
4. The domain controller checks the caller's rights. If the account holds the replication rights, the request is accepted.
5. The domain controller returns attribute data that includes current and historical password hashes.
6. The attacker extracts the hashes and uses them for Pass-the-Hash, Kerberoasting support, or Golden Ticket forging.

```mermaid
flowchart TD
  A["Attacker with replication rights"] --> B["Connect to domain controller via DRS"]
  B --> C["Call IDL_DRSGetNCChanges"]
  C --> D["DC checks Replicating Directory Changes rights"]
  D --> E["DC returns directory attributes with hashes"]
  E["DC returns directory attributes with hashes"] --> F{"Target account"}
  F -->|"KRBTGT hash"| G["Forge Golden Ticket"]
  F -->|"Admin hash"| H["Pass-the-Hash"]
  F -->|"Service hash"| I["Silver Ticket or Kerberoasting support"]
```

The diagram shows the single API call at the center. Because the domain controller sees a valid replication request, there is no failed logon and no obvious error. Detection must focus on who is calling replication and from where.

### NetSync Variant

MITRE also describes NetSync, which performs the same goal over a legacy replication protocol. Defenders should not rely only on detecting the modern DRS call. Behavioral detection on account rights and unusual directory access is more durable.

## Security Impact

- Recovery of password hashes for all domain accounts, including privileged ones.
- Recovery of the KRBTGT hash, which enables a Golden Ticket and long-lived domain compromise.
- Offline password cracking against the recovered hashes.
- Password change for an account using the recovered hash, which is a form of account manipulation.
- Large-scale credential exposure from a single API call.

The impact is close to a full domain compromise. An attacker who can DCSync effectively owns the directory's secrets. This is why excessive replication rights are treated as a critical misconfiguration.

## Indicators of Compromise

- A replication request from a host that is not a domain controller. This is the strongest indicator.
- Event 4662 on a domain controller showing directory service access with replication extended rights, especially from an unusual account or source.
- A standard user account or a workstation account holding replication rights.
- A sudden increase in DRS protocol traffic to a domain controller.
- A privileged account authenticating from a workstation rather than an administrative host.
- KRBTGT-related activity, such as a reset that was not scheduled, or ticket anomalies described in [[31-Golden-and-Silver-Ticket|Golden and Silver Ticket]].
- New accounts or groups added to privileged roles shortly after replication activity.

> [!note]+ Event GUID specifics
>
> Directory service access events may record the extended right by a GUID. Commonly cited values include DS-Replication-Get-Changes (`1131f6aa-9c07-11d1-f79f-00c04fc2dcd2`) and DS-Replication-Get-Changes-All (`1131f6ad-9c07-11d1-f79f-00c04fc2dcd2`). Verify the exact values and event fields on your Windows version before building a rule.

## Detection Sources

| Data source | What it reveals |
|---|---|
| Domain controller Security log, Event 4662 | Directory object access with replication rights |
| Network telemetry | DRS traffic to domain controllers from non-DC hosts |
| Directory ACL review | Accounts holding replication extended rights |
| Sysmon and EDR | Processes on hosts making replication calls |
| Identity governance tools | Changes to privileged roles and ACLs |
| Domain controller performance logs | Unusual replication volume |

Microsoft and the wider security community recommend correlating replication events with the source host. A request originating from a workstation is a high-confidence signal.

### Example: Finding Accounts with Replication Rights

This PowerShell snippet uses the Active Directory module to list principals that hold replication-related extended rights on a naming context. It is a defensive audit query. Run it in an isolated lab domain with synthetic accounts.

```powershell
# Purpose: list principals with replication rights on the domain root.
# Prerequisites: RSAT ActiveDirectory module; lab domain; read rights.
# Dependencies: ActiveDirectory PowerShell module.
# Security: read-only audit; no secrets accessed.
Import-Module ActiveDirectory
$nc = (Get-ADRootDSE).defaultNamingContext
$acl = Get-Acl "AD:\$nc"
$repGuids = @(
    "1131f6aa-9c07-11d1-f79f-00c04fc2dcd2",
    "1131f6ad-9c07-11d1-f79f-00c04fc2dcd2",
    "89e95b76-444d-4c62-991a-0facbeda640c"
)
$acl.Access |
    Where-Object {
        $_.ObjectType -in $repGuids -and $_.AccessControlType -eq "Allow"
    } |
    Select-Object IdentityReference, ObjectType, IsInherited |
    Format-Table -AutoSize
```

Explanation of the code: `Get-ADRootDSE` finds the default naming context. `Get-Acl` reads its access control list. The `repGuids` array lists replication-related extended right identifiers. The filter keeps allow entries whose object type matches one of those identifiers. Output is a table of principals and rights. Expected output is a small list in a healthy domain; an unexpected user or workstation account is a finding. Errors occur if RSAT is missing or rights are insufficient. Limitations: GUID values and inheritance vary, and the third GUID is an additional replication-related right that should be verified against current Microsoft documentation. Code validation: `NOT_TESTED`.

### Example: Hunting Replication Event 4662

```text
index=windows EventCode=4662 ObjectType IN ("1131f6aa...", "1131f6ad...")
| where NOT SourceHost IN (domain_controllers)
| stats count by SubjectUserName, SourceHost
```

Explanation: this illustrative search looks for directory access events with replication rights from hosts that are not domain controllers. Expected output is a short list of candidate accounts and hosts. Limitations: the GUIDs are abbreviated here and must be expanded with verified values; legitimate management tools can produce similar events. Code validation: `NOT_TESTED`.

## Mitigations and Defenses

### Tighten Replication Rights

- Review who holds DS-Replication-Get-Changes and DS-Replication-Get-Changes-All. Remove the rights from accounts that do not need them.
- Keep domain controller computer accounts as the normal replication principals.
- Audit any service account granted replication rights, such as directory synchronization tools, and restrict where it can log on.

### Limit Privileged Exposure

- Reduce Domain Admins and Enterprise Admins membership. Use tiered administration from [[36-Windows-Privileged-Account-Management|Windows Privileged Account Management]].
- Do not place domain user accounts in local administrator groups across many hosts. This is the overlap that enables the initial compromise.
- Use unique local administrator passwords with Windows LAPS.

### Detect Replication Abuse

- Forward Event 4662 to a central SIEM and alert on replication rights usage from non-domain-controller hosts.
- Monitor network traffic for DRS calls to domain controllers from unexpected sources.
- Baseline normal replication partners and alert on new ones.

### Reduce Value of Stolen Hashes

- Use group managed service accounts where possible so service passwords rotate automatically.
- Rotate secrets as described in [[38-Secret-Rotation|Secret Rotation]].
- Protect the KRBTGT account and follow the double reset procedure after suspected compromise. See [[31-Golden-and-Silver-Ticket|Golden and Silver Ticket]].

## Incident Response

1. Identify the account that performed the replication and the source host.
2. Isolate the source host and preserve logs and memory before rebooting.
3. Reset the exposed account and any other accounts that were likely harvested.
4. If KRBTGT exposure is suspected, perform the documented double reset with replication in between.
5. Search for Golden Ticket indicators and for new privileged accounts or group memberships.
6. Review replication ACLs and remove rights that enabled the attack.
7. Rebuild compromised systems from known-good media.
8. Update detection rules to catch replication from non-domain controllers.

> [!warning]+ Scope decision
>
> Not every replication event is malicious. Domain controllers replicate constantly. Focus on source identity and source host, not on the presence of replication alone.

## Advanced Considerations

### Why DCSync Is Preferred Over Database Theft

Dumping NTDS.dit requires access to a domain controller, either physical, administrative, or through a backup. DCSync needs only network access and an account with replication rights. That lower bar explains its popularity in intrusions.

### Read-Only Domain Controllers

Read-only domain controllers change the replication model. They do not hold all secrets, but they still replicate some data. Evaluate how replication rights are scoped in environments that use them, and include those hosts in the baseline of legitimate replication partners.

### Replication Rights and Cloud Sync

Directory synchronization tools used in hybrid environments often hold replication rights. These accounts are high value. Restrict their logon scope, monitor their behavior, and treat their credentials as privileged secrets stored in a vault.

### Detection Engineering

A pure event-ID rule produces noise because replication is normal. Combine three conditions: a replication extended right, a source that is not a domain controller, and an account that is not an approved replication partner. Add endpoint telemetry for stronger confidence.

## Common Mistakes and Misconceptions

- Believing that only a domain controller can read password hashes. Replication rights change that.
- Ignoring service accounts with replication rights in hybrid environments.
- Assuming DCSync requires a logon to the domain controller. It does not.
- Performing a single KRBTGT reset after a suspected DCSync. The documented double reset is required.
- Treating all Event 4662 replication activity as malicious without a baseline of legitimate partners.

## Relationship to Other Controls

DCSync is both a credential theft technique and an enabler of ticket forgery. The theft context is [[28-Credential-Theft|Credential Theft]]. Reuse of harvested hashes is in [[29-Pass-the-Hash-and-Ticket|Pass-the-Hash and Pass-the-Ticket]]. The Golden Ticket consequence is in [[31-Golden-and-Silver-Ticket|Golden and Silver Ticket]]. Service account rights are governed in [[27-Service-Account-Governance|Service Account Governance]] and audited in [[42-Service-Account-Audit|Service Account Audit]]. Privileged tiering is implemented in [[23-Privileged-Account-Separation|Privileged Account Separation]]. Protocol detail for MS-DRSR is in the Active Directory domain notes under `Active-Directory/`.

## The Replication Protocol in More Detail

Active Directory replication moves changes between domain controllers. Each domain controller keeps an update sequence number for every naming context it replicates. When one domain controller wants changes, it calls the directory replication service and asks for updates since a given number. The responding domain controller returns the changes that occurred after that point. This is efficient because it transfers only deltas.

The operation used to pull changes is `IDL_DRSGetNCChanges`, identified as Opnum 3 in the MS-DRSR specification. A caller supplies the naming context and a vector of update sequence numbers. The response includes attribute values for changed objects. Some attributes contain secrets, such as password hashes. A caller with the right extended rights receives those secret attributes.

DCSync abuses this by presenting itself as a replication partner. The attacker does not need to be a domain controller. They need an account that the domain controller trusts for replication. The domain controller cannot easily distinguish a legitimate replication partner from an attacker using a privileged account, because both present valid credentials and both have the rights.

Legacy protocols provide a similar path. MITRE notes a variant called NetSync that uses an older replication mechanism. A detection strategy that looks only for one specific API call will miss this variant. Behavioral detection based on account rights and source host is more durable.

## Replication Rights and Access Control Lists

The rights that matter are extended rights on the directory partition. The commonly cited values are DS-Replication-Get-Changes and DS-Replication-Get-Changes-All. The first allows replication of changes. The second allows replication of all attributes, including secrets. A related right is also used by some directory synchronization products.

These rights are granted through access control entries on the naming context. By default, domain controller computer accounts and high-privilege groups hold them. Problems arise when the rights are granted too broadly. A service account for directory synchronization may be given full replication rights when a narrower scope would work. A helpdesk group may inherit rights through an unexpected group nesting. An old migration account may still hold rights years later.

Review the access control list of the domain naming context on a schedule. Look for entries that grant replication rights to user accounts or to groups that are not domain controllers. For each finding, decide whether the right is required. Where it is required, restrict where the account can log on and monitor its behavior. Where it is not required, remove it.

## Lab Scenario: Detecting Unauthorized Replication

In an isolated lab domain, create a synthetic account and grant it replication rights. From a workstation, make a replication request against the domain controller. Then review the domain controller security log and network telemetry. Observe which events are produced and which source address appears. This exercise shows what a real detection rule would see.

Next, remove the replication rights and repeat the request. Observe that the domain controller denies it and that a different event pattern appears. Record both observations as your own lab results. Do not perform this exercise outside the lab domain.

For a network-level view, compare the source addresses of replication traffic with the list of domain controllers. Any replication request from a host that is not a domain controller is a strong signal. In a lab, you can build this comparison manually. In production, a SIEM does it automatically.

## Distinguishing Legitimate Replication

Domain controllers replicate constantly, so a rule that alerts on replication alone is useless. The useful question is who is replicating and from where. Build an inventory of legitimate replication partners: all domain controllers, read-only domain controllers, and any approved directory synchronization accounts. Treat any other source as suspicious.

Legitimate replication also follows a pattern. It occurs at regular intervals between known hosts. A single large request from a workstation at an unusual time does not fit that pattern. Combine the source check with a volume check and a time-of-day check.

Remember that a compromised domain controller is also a legitimate replication partner. Monitor domain controllers for process-level indicators such as unusual tools executing, because a compromised domain controller can perform DCSync without appearing as an unexpected source.

## Hardening Checklist

Use this checklist in the lab and adapt it for production:

1. Inventory every principal with replication extended rights on each naming context.
2. Remove rights from accounts that do not need them.
3. Restrict logon scope for accounts that do need them.
4. Ensure Domain Admins and Enterprise Admins membership is minimal.
5. Keep domain controller computer accounts as the normal replication principals.
6. Forward directory service access events to a central collector.
7. Add a network detection for replication traffic from non-domain-controller hosts.
8. Test that the detection fires using the lab scenario above.
9. Review the inventory quarterly and after every major directory change.
10. Document an incident procedure that includes the KRBTGT double reset.

## Recovery Considerations

If DCSync is confirmed, assume that all domain secrets were exposed. The immediate task is to determine which accounts were replicated. Directory logs may show the objects requested. If the request covered an entire naming context, treat every account as exposed.

Reset the KRBTGT password twice with replication in between. Reset other privileged accounts. Purge tickets on affected hosts. Review privileged group membership for changes made with the stolen credentials. Search for persistence such as new accounts and scheduled tasks.

Rebuild any domain controller whose integrity is uncertain. A domain controller that hosted the attacker's code is not trustworthy even if no directory changes are visible. Rebuilding from known-good media is safer than in-place cleanup.

## Questions Practitioners Ask

Is every replication request suspicious? No. Domain controllers replicate constantly. The useful signal is the source. A request from a host that is not a domain controller is suspicious. A request from an approved synchronization account is expected if it comes from the approved host.

Does a read-only domain controller change the model? It changes which data is held locally, but it still participates in replication. Include it in your list of legitimate replication partners. If it is compromised, investigate it as carefully as a full domain controller.

What if the attacker uses a domain controller itself? Then the source check will not help. Monitor domain controllers for process-level indicators and unusual tool execution. Tier 0 protection is what prevents the initial compromise.

Why is the KRBTGT hash the most important result? Because it signs ticket-granting tickets. With it, an attacker can forge a ticket for any identity and choose a long lifetime. Resetting the impersonated user's password does not stop that. Only the double reset invalidates the forged tickets.

Can I rely on event 4662 alone? Not by itself. It records directory access with specific rights, but legitimate management tools can produce similar events. Combine it with the source host and the account identity.

How do I verify that replication rights are correct? Read the access control list of the naming context and list all principals with the replication extended rights. Compare the list with your inventory of domain controllers and approved synchronization accounts. Investigate everything else.

What should I do after a confirmed DCSync? Treat all domain secrets as exposed. Reset KRBTGT twice with replication in between, reset privileged accounts, purge tickets, and search for persistence. Rebuild any domain controller whose integrity is uncertain.


## Final Review Points

Three ideas are worth keeping together. Replication is legitimate and necessary, so the detection question is never whether replication happened but who requested it and from where. The rights to replicate are powerful, so any principal holding them deserves Tier 0 treatment and regular review. The output of a DCSync is a full set of hashes, so a confirmed incident is a domain-wide credential exposure rather than a single account compromise.

For the lab, remember that every exercise uses a synthetic domain and synthetic accounts. Record your own observations with timestamps and source identifiers. When you move from the lab to a real environment, verify event identifiers, extended right values, and protocol behavior against the actual Windows version in use. Those details change between releases and must not be assumed from a note.


## Summary

DCSync abuses the legitimate Active Directory replication protocol to retrieve password data remotely. It requires an account with replication extended rights and network access to a domain controller. The result can include the KRBTGT hash, enabling a Golden Ticket. Defenses tighten replication ACLs, reduce privileged accounts, baseline replication partners, and alert on replication from non-domain-controller hosts.

## References

- [MITRE ATT&CK: DCSync (T1003.006)](https://attack.mitre.org/techniques/T1003/006/) — The MITRE Corporation. Accessed 2026-11-27.
- [MITRE ATT&CK: OS Credential Dumping (T1003)](https://attack.mitre.org/techniques/T1003/) — The MITRE Corporation. Accessed 2026-11-27.
- [Microsoft: MS-DRSR Directory Replication Service (DRS) Remote Protocol](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-drsr/) — Microsoft. Accessed 2026-11-27.
- [Microsoft: IDL_DRSGetNCChanges (Opnum 3)](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-drsr/) — Microsoft. Accessed 2026-11-27.
- [MITRE ATT&CK Mitigation: Active Directory Configuration (M1015)](https://attack.mitre.org/mitigations/M1015/) — The MITRE Corporation. Accessed 2026-11-27.
- [Microsoft: Securing privileged access](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/best-practices-for-securing-active-directory) — Microsoft. Accessed 2026-11-27.
