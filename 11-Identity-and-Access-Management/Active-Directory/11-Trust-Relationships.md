---
title: Trust Relationships
module: Identity and Access Management
category: Active Directory
difficulty: Intermediate
tags:
  - active-directory
  - trust
  - authentication
  - sid-filtering
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn - MS-KILE specification
  - Microsoft Learn - Kerberos authentication overview in Windows Server
  - Microsoft Learn - MS-ADTS specification
---

# Trust Relationships

> [!info]+ Key idea
>
> A trust is a relationship that allows authentication to cross a boundary. It does not grant access to resources. Access still depends on permissions, and every trust is a path that an attacker may try to follow.

## 1. What a trust does

A directory trust creates a path between authentication authorities. When a user in one domain wants to use a resource in another domain, the user's client needs a service ticket from the KDC in the resource domain. That KDC will only issue a ticket if it trusts the user's domain. The trust provides that assurance.

The trust does not decide whether the user may read a file. That decision belongs to the resource's access control list. A trust is therefore a necessary condition for cross-domain access, not a sufficient one.

> [!note]+ Common wording
>
> Trusts have a direction. If domain A trusts domain B, then users in B may authenticate to resources in A. Administrators often describe this as a one-way trust from A to B. The wording is easy to reverse, so always verify direction with a command.

## 2. Trust properties

Several properties describe a trust.

- Direction may be one-way or two-way.
- Transitivity may be enabled or disabled. A transitive trust can be chained through another trusted domain.
- Type describes the relationship. Common types are forest, domain, external, and realm.
- Authentication may be selective. Selective authentication requires an explicit right for each user who crosses the trust.

Domains in the same forest are joined by automatic two-way transitive trusts. These cannot be removed. Trusts to other forests or external domains are created explicitly and can be removed.

```mermaid
flowchart TD
  A["Root domain lab.example.com"] --> B["Child domain emea.lab.example.com"]
  B --> A
  A --> C["Forest trust to partner.example.org"]
  C --> D["External trust to legacy.example.net"]
  A --> E["Realm trust to UNIX realm"]
```

The diagram shows automatic bidirectional trust inside a forest and explicit trusts to other authorities. Arrows show the direction in which authentication may travel.

## 3. Trust types

A forest trust connects two forests. It is transitive across both forests and supports name suffix routing. Selective authentication can restrict which accounts may cross.

An external trust connects a domain in one forest to a domain in another. It is non-transitive. It is often used when only a narrow relationship is needed.

A realm trust connects an Active Directory domain to a non-Windows Kerberos realm. It allows Kerberos authentication across implementations.

A shortcut trust is created between two domains in the same forest to shorten a long referral path. It improves performance in large forests.

## 4. How Kerberos uses a trust

A client that requests a service ticket for a principal in another realm follows a referral. The KDC in the client's realm tells the client to contact a KDC in the next realm along the trust path. The client repeats the request until it reaches the realm that owns the service. Each KDC validates the evidence from the previous realm and issues a new ticket.

Name suffix routing controls which realm a client should try for a given name. A forest trust stores suffixes that are routed to the other forest. Incorrect routing produces an unknown principal error even when the trust is healthy.

## 5. SID filtering

When a user authenticates across a trust, the resulting ticket contains security identifiers. SID filtering removes identifiers that are not from the trusted domain. This prevents SID history from carrying privileges from an unrelated domain across the trust.

SID filtering is a security control with a compatibility cost. During a migration, an organisation may intentionally rely on SID history. In that case the filtering setting may need a temporary exception. The exception should be documented and removed when the migration completes. See [[08-SID-and-GUID]].

## 6. Inspecting trusts

Purpose: list trusts in the lab forest and inspect their properties.

Prerequisites: the ActiveDirectory module and read permission.

```powershell
Import-Module ActiveDirectory

Get-ADTrust -Filter * |
    Select-Object Name, Direction, TrustType, Transitive, SelectiveAuthentication

Get-ADObject -LDAPFilter "(objectClass=trustedDomain)" `
    -SearchBase "CN=System,DC=lab,DC=example,DC=com" |
    Select-Object Name, DistinguishedName
```

Explanation: `Get-ADTrust` is the supported way to read trust properties. `Get-ADObject` shows the underlying trusted domain objects. Expected output format is a trust table. A single-domain lab may show no explicit trusts.

Error handling: a permission error means the account cannot read trust objects. Verify group membership.

Security considerations: trust information is useful to an attacker for mapping. Keep the output in the lab.

Limitations: the cmdlets do not show name suffix routing in detail. Use the graphical console for that.

## 7. Security analysis

Trusts widen the identity surface. An attacker who compromises one domain may attempt to cross a trust to reach another. Controls include selective authentication, SID filtering, monitoring of cross-domain logons, and removal of obsolete trusts.

Residual risk remains because a trust must allow some authentication by design. The realistic goal is to make the path narrow and visible.

## 8. Common mistakes

1. Reversing the direction of a trust when describing it.
2. Assuming a trust grants resource access.
3. Leaving obsolete trusts in place.
4. Disabling SID filtering permanently after a migration.
5. Confusing a forest trust with an external trust.

## Deep dive: how trust relationships is implemented

The directory service does not expose trust relationships as a single setting. It is implemented through several cooperating mechanisms. Each mechanism has its own storage, its own management interface, and its own failure modes. Understanding those mechanisms is what separates a descriptive understanding from an operational one.

A trust is represented by a trust object that records the direction, the type, and the transitive flag. Authentication across a trust uses referrals. A client in one realm follows the trust path to the realm that owns the target service. Windows also applies SID filtering at trust boundaries so that identifiers from outside the trusted domain are not automatically accepted. Selective authentication adds a per-user right that must be granted before a cross-forest logon succeeds.

A useful mental model is to separate the control plane from the data plane. The control plane is where administrators define rules and where the domain controllers exchange metadata. The data plane is where clients and services consume the result. A fault in the control plane often appears later as a confusing data plane symptom. This is why administrators are asked to check replication and DNS before they investigate an application error.

> [!note]+ Reading the implementation from logs
>
> Directory logs describe operations in terms of the underlying mechanism rather than the friendly name in a management console. Learning the vocabulary of the implementation makes logs far easier to interpret.

## Worked lab scenario

The following scenario uses only synthetic identities in an isolated lab domain. It is designed to expose cause and effect rather than to reproduce a production environment.

1. Establish a baseline. Record the current state of trust relationships with a read-only command and save the result in a lab folder.
2. Make one deliberate change. Change only one setting so that the effect can be attributed to that change.
3. Observe the result from a client. Use the client's perspective, because that is how users experience the directory.
4. Observe the result from a domain controller. Compare the server view with the client view.
5. Reverse the change and confirm that the environment returns to the baseline.

Create a lab forest trust and inspect it with Get-ADTrust. Authenticate a synthetic user across the trust, then enable selective authentication and observe the failed logon until the right is granted.

This sequence teaches a habit that matters more than any single command. Change one thing, observe, and record. A learner who follows this habit can debug unfamiliar problems without guessing.

## Operational checklist

Routine administration of trust relationships benefits from a fixed checklist. A checklist removes the need to remember steps under pressure and produces evidence that work was performed.

- Record the current state before making a change.
- Confirm that the change is authorised and scoped to the lab or approved production window.
- Identify the dependency chain. DNS, time, replication, and permissions usually come before application behaviour.
- Apply the change through a supported interface rather than by editing internal storage.
- Verify the result from at least two perspectives, typically a client and a server.
- Record the time, the account used, and the observed result.
- Check logs for errors generated by the change.
- Schedule a follow-up check after replication has settled.

A checklist that is never written down is a checklist that will be skipped. Keep it short enough to use.

## Failure analysis

Failures around trust relationships rarely announce their cause directly. Work from the dependencies toward the symptom.

If cross-domain authentication fails, check DNS resolution, trust direction, transitivity, and clock skew. If a user is denied after a migration, check SID filtering.

Start with the simplest explanation. A name that cannot be resolved, a clock that has drifted, or a service that has stopped explains more incidents than a subtle protocol defect. Once the simple causes are eliminated, move to replication state and access control. Keep a written record of what was checked, because repeated checks waste time during an incident.

## Comparison with related concepts

| Concept | Scope | Primary purpose | Common confusion |
|---|---|---|---|
| trust relationships | Domain or forest boundary | Allow authentication across boundaries | People assume a trust grants resource access |
| Forest | Security boundary | Complete trust unit | Often mistaken for a domain boundary |
| Domain | Replication and realm boundary | Management unit | Often mistaken for a security boundary |
| Organisational unit | Container inside a domain | Delegation and policy | Often mistaken for a security group |

The table places trust relationships beside the structures that surround it. A concept is understood when a learner can say which layer it belongs to and which layer it is not.

## Practice exercises

1. Explain trust relationships in three sentences without using an acronym that has not been defined.
2. Perform the read-only baseline command and annotate every field in the output.
3. Make one controlled change and describe which dependency must be healthy for it to take effect.
4. Induce one common failure in the lab and write down the exact error that appears.
5. Teach the concept to another learner and record the questions they ask.

Draw the trust graph of the lab and label direction and transitivity for each link.

Use synthetic identities and isolated virtual machines for every exercise. Do not connect the lab to a production network and do not reuse real credentials.

## Security analysis in depth

Every directory feature has two sides. It exists to make administration possible, and it creates a surface that an attacker may use. For trust relationships, the useful side is described above. The risky side deserves its own analysis.

The assets are the data and the control over the data. An attacker who changes trust relationships can alter authentication results, authorisation decisions, or the configuration that clients receive. The trust boundary sits wherever a less trusted party can submit a request that affects the feature. In most directory designs that boundary is the network path between a client and a domain controller, plus the administrative path through delegated groups.

Common threats include information disclosure through broad reads, tampering through excessive delegated rights, denial of service through expensive requests, and elevation of privilege through misplaced trust. Defences include least privilege, transport protection, auditing, and topology limits. No single defence is sufficient. A layered approach assumes that one control will fail and keeps the damage small.

Residual risk remains because directory administration must be delegated to be usable. The practical answer is to make delegation narrow, make changes visible in logs, and review access on a schedule.

## Command reference with explanations

A short command reference helps a learner move from theory to practice. The commands below are read-oriented and safe to run in the lab.

| Command | Purpose | What to look for |
|---|---|---|
| Get-ADForest | Forest-wide inventory | Root domain, domains, role holders |
| Get-ADDomain | Domain inventory | DNS root, SID, role holders |
| Get-ADRootDSE | Server metadata | Naming contexts and supported capabilities |
| repadmin /replsummary | Replication health | Failures and stale servers |
| dcdiag /v | Domain controller health | Failed tests |
| Get-ADTrust | Trust inventory | Direction and type |
| Get-ADReplicationSite | Site topology | Site names and links |

Before running any command, confirm that the target is the lab. Read-only commands still reveal internal information. When a command produces an error, read the full message rather than the dialog title. Directory errors usually name the missing object, the denied right, or the unreachable server.

## Review questions with answers

Question one: which layer owns trust relationships? Answer: identify whether the structure is forest-wide, domain-wide, or contained inside an organisational unit. The layer determines who may change it and where the change replicates.

Question two: what breaks if the feature is unavailable? Answer: name the client operation that depends on it and the visible symptom. A good answer mentions discovery or authentication before application behaviour.

Question three: how is a change verified? Answer: read the state before and after, from both a client and a domain controller, and record the result.

Question four: which control limits abuse? Answer: name at least one least-privilege control and one detection control.

Question five: what is the most common misconfiguration? Answer: describe the mistake in terms of scope, naming, or dependency rather than a specific command typo.

## Where this fits in the identity flow

Identity systems are layered. DNS publishes where services run. trust relationships contributes one part of the identity or policy data that those services consume. Kerberos provides authentication, LDAP provides directory access, and authorisation decisions use the resulting security identifiers. A defect at one layer surfaces at another layer, which is why a broad mental model is valuable.

See [[09-Forest-Architecture]] for the boundary, [[28-Realm-and-Principal]] for cross-realm names, and [[08-SID-and-GUID]] for SID filtering.

A reader who can connect this note to the adjacent notes has moved from memorising facts to understanding the system. That is the goal of the module.



## Detailed command walkthrough

A walkthrough turns the abstract description into a repeatable procedure. The commands below are illustrative and use synthetic names. They are labelled as not tested because they were not executed for this note. Run them only in the lab.

```powershell
Import-Module ActiveDirectory
Get-ADRootDSE | Select-Object rootDomainNamingContext, configurationNamingContext
```

Read the naming contexts first. Every later command needs a correct base or target name. A wrong base does not always raise an error; it often returns an empty result, which is harder to notice.

```powershell
Get-ADDomain -Identity lab.example.com | Format-List DNSRoot, DomainSID
```

Record the domain SID and DNS root. These values appear in tickets, trust objects, and access control entries. Knowing them makes later output readable.

```powershell
Get-ADObject -LDAPFilter "(objectClass=*)" -SearchBase "OU=People,DC=lab,DC=example,DC=com" -ResultSetSize 20
```

A small result set confirms that the base and filter work before a larger query is attempted. Add attributes explicitly when needed. Requesting every attribute is wasteful and may reveal data that the task does not require.

The expected output of each command is a structured object or a short table. If the output is empty, check the base first, then the filter, then permissions. If the command raises an error, read the whole message. Directory errors usually identify the missing object or the denied right.

## Threat model summary

| Threat | Entry point | Impact | Control |
|---|---|---|---|
| Enumeration | Broad LDAP reads | Identity data exposed | Narrow bases and read restrictions |
| Tampering | Delegated write rights | Directory state changed | Least privilege and auditing |
| Spoofing | Unprotected bind | Wrong identity accepted | Signing and TLS |
| Denial of service | Expensive queries | Server resources exhausted | Limits and monitoring |
| Elevation of privilege | Misplaced trust | Rights cross a boundary | Filtering and review |

The table is a reminder that security is not one control. Each row needs an owner and a verification step. A control that is configured but never checked tends to drift.

## Decision checklist

Before a change affecting the topic of this note, answer these questions.

1. What is the exact scope of the change, and is that scope written down?
2. Which systems depend on the current state?
3. Is there a tested rollback path?
4. What observation will prove that the change succeeded?
5. Which log entries will record the change?
6. Who reviews the result after replication has settled?

If any answer is missing, the change is not ready. A decision checklist is not bureaucracy; it is the difference between a controlled change and an outage.


## Extended worked example

A second example shows the same principle from the client side. The following PowerShell snippet is illustrative and not tested. It reads state and prints a short report. Use synthetic names and run it only in the lab.

```powershell
Import-Module ActiveDirectory
$Target = "lab.example.com"
$Report = [ordered]@{
    Domain    = (Get-ADDomain -Identity $Target).DNSRoot
    Forest    = (Get-ADForest).Name
    Context   = (Get-ADRootDSE).rootDomainNamingContext
    Roles     = (Get-ADDomain -Identity $Target).PDCEmulator
}
$Report.GetEnumerator() | ForEach-Object {
    "{0}: {1}" -f $_.Key, $_.Value
}
```

Explanation: the script builds an ordered map of four facts and prints them as labelled lines. Each fact comes from a different cmdlet, which mirrors the way a real investigation assembles evidence from several sources. Expected output format is four labelled lines. If a command fails, the map still prints the values that were read before the failure.

Security considerations: the report reveals internal names. Store it in the lab and do not paste it into public documents. Testing: compare the printed values with the values in this note's examples.

## Common misconceptions

- Misconception one: the feature is configured in one place. In practice, metadata and data are often stored separately and must agree.
- Misconception two: a successful command proves the design is correct. A command proves only that one operation succeeded at one moment.
- Misconception three: replication will fix any inconsistency. Replication propagates both correct and incorrect changes.
- Misconception four: a graphical console shows the whole state. Consoles hide attributes and apply filters.
- Misconception five: an error message names the root cause. Error messages usually name the first failed dependency.

Each misconception leads to a specific troubleshooting mistake. Recognising the pattern saves time during an incident.

## Further practice

Extend the lab exercise by changing one variable at a time. Record the result after each change. Try to predict the outcome before running the command. When the prediction is wrong, write down why.

Read the logs generated by the exercise. Logs are the bridge between the conceptual model and the actual behaviour of the service. A learner who reads logs early develops intuition faster than one who relies only on console output.


## Additional considerations for large environments

Small labs hide problems that appear at scale. A domain with one domain controller and ten users behaves predictably. A forest with dozens of domains and thousands of domain controllers does not. Several effects deserve attention.

The first effect is replication latency. A change made on one server takes time to reach the others. During that interval, different users may see different answers. A password changed at one site may not yet be accepted at another. A group added on one server may not be visible in a ticket issued by a different server. Good design places frequently used servers close to users and keeps replication paths healthy.

The second effect is query cost. A filter that is fast on a small directory may be slow on a large one. Unindexed attributes require many comparisons. Ancestry matching with a high fan-out can consume significant processor time. Applications should request only the attributes they need and use the narrowest useful base.

The third effect is administrative drift. Over time, delegations accumulate, groups gain nested members, and exceptions become permanent. A control that was correct on the day it was deployed may no longer reflect the organisation. Regular review is the only practical response. A review should compare the documented design with the live state and record every difference.

> [!note]+ Evidence over memory
>
> An environment is understood through recorded evidence, not through recollection. Keep a current inventory of domains, domain controllers, role holders, delegated rights, and trusts.

## Investigation workflow

A structured workflow makes troubleshooting repeatable. The steps below apply to most directory problems, regardless of the specific feature.

1. Define the symptom precisely. State which user, which client, and which operation failed.
2. Record the exact error. A result code or event identifier is more useful than a paraphrase.
3. Establish the scope. Determine whether one user, one client, one site, or the whole environment is affected.
4. Check the dependency chain in order. DNS, network reachability, time, service health, replication, and permissions precede application behaviour.
5. Compare working and failing cases. The difference between them usually points to the cause.
6. Make one change at a time and observe the result.
7. Record the finding and update the inventory if the live state differed from the documented state.

This workflow is deliberately boring. Boring workflows produce consistent results. A learner who follows it will solve unfamiliar problems faster than one who relies on intuition.

## Threat scenarios to consider

Several scenarios recur in identity environments. Each one begins with a valid capability that has been misused.

- A delegated administrator grants rights to a group that contains more members than intended. The fix is a narrower delegation and a membership review.
- A service account holds duplicate names with another account. The KDC selects the wrong key and authentication fails. The fix is unique registration and an audit.
- A stale domain controller continues to answer queries after replication fails. Users receive old group data. The fix is replication health monitoring.
- A legacy client cannot use modern security settings. An administrator disables the requirement globally. The fix is isolation of the client and a migration plan.
- A time source drifts. Many authentications fail at once. The fix is a defined and monitored time hierarchy.

Each scenario illustrates the same lesson. A security control is only as strong as the operational discipline behind it.

## Verification checklist

Before concluding that a directory task is complete, verify all of the following.

1. The intended object or setting exists with the expected name.
2. The change is visible from at least two domain controllers.
3. A client can observe the expected behaviour.
4. No unexpected error appears in the relevant event log.
5. The result was recorded in the lab notes.
6. The change did not affect objects outside the intended scope.

A task that passes these checks is finished. A task that passes only the first check is unproven.

## Connecting the topic to security governance

Directory features do not exist in isolation from governance. Identity data supports audits, access reviews, and incident response. A design that is difficult to inspect is also difficult to govern.

Keep naming consistent. A naming convention makes reports readable and automation reliable. Keep ownership explicit. Every group, service account, and delegated right should have a named owner. Keep changes visible. Logging and retention turn a configuration history into evidence.

When an incident occurs, these habits pay off. An investigator can answer who changed a setting, when it changed, and which systems were affected. Without them, the investigation becomes a reconstruction exercise with incomplete data.

## Final practice suggestion

Return to the worked example in this note and repeat it from memory. Then explain it to another learner without looking at the commands. When the explanation is clear, read the official references listed below and note any point where the documentation is more precise than this note. That habit keeps the knowledge current as products change.

## 9. Summary

A trust is an authentication path between authorities. It does not grant resource access. Domains in a forest are joined by automatic two-way transitive trusts. Forest, external, and realm trusts are created deliberately. SID filtering and selective authentication narrow the risk. Every trust should be reviewed regularly.

## References

- [MS-KILE specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-kile/) — Microsoft. Accessed 2026-11-27.
- [Kerberos authentication overview in Windows Server](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview) — Microsoft. Accessed 2026-11-27.
- [MS-ADTS specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/) — Microsoft. Accessed 2026-11-27.
- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) — Microsoft. Accessed 2026-11-27.
- [RFC 4120](https://www.rfc-editor.org/rfc/rfc4120) — IETF. Accessed 2026-11-27.
