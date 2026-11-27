---
title: Sites and Subnets
module: Identity and Access Management
category: Active Directory
difficulty: Intermediate
tags:
  - active-directory
  - sites
  - subnets
  - replication
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn - MS-ADTS specification
  - Microsoft Learn - Planning domain controller placement
  - Microsoft Learn - Active Directory Domain Services overview
---

# Sites and Subnets

> [!info]+ Key idea
>
> Sites model the physical network of an AD DS forest. Subnets map IP ranges to sites. Clients use that mapping to find a nearby domain controller, and replication uses it to choose efficient paths.

## 1. Why physical topology matters

The logical directory tree does not describe where servers and users physically sit. A domain may span many cities. Without a physical model, a client in one city might contact a domain controller on another continent, and replication might cross the same expensive link many times.

Sites solve this problem. A site is usually a group of well-connected IP subnets. The default site is created during the first domain controller promotion. Administrators add sites and map subnets to them.

> [!note]+ Well connected
>
> Microsoft defines a site as a set of subnets with fast, reliable connectivity. The exact threshold is a design decision. A site boundary should match a network boundary where bandwidth or cost changes significantly.

## 2. How clients use sites

When a client needs a domain controller, it queries DNS. The DNS service returns records that may include the site name. The directory service locator on the client compares its own IP address with the configured subnets. It then prefers servers in the matching site.

This process is called site awareness. A client that is not in any configured subnet falls back to a site with no subnet coverage or to any available server. Correct subnet coverage is therefore essential.

The global catalog role also participates. During logon, a domain controller may need a global catalog server for universal group expansion. It prefers one in the same site.

## 3. How replication uses sites

Site objects, subnet objects, and site links live in the configuration naming context, which replicates to every domain controller in the forest. The Knowledge Consistency Checker builds connection objects within and between sites.

Site links carry a cost and a schedule. A lower cost is preferred. A schedule may restrict replication to certain hours. Bridgehead servers are selected to handle traffic crossing a site link, so one server per site manages the inter-site connection.

```mermaid
flowchart TD
  S1["Site Lab Main"] --> L["Site link cost 10"]
  S2["Site Branch One"] --> L
  S1 --> D1["Domain controller dc01"]
  S2 --> D2["Domain controller br01"]
  N1["Subnet 10.20.0.0/16"] --> S1
  N2["Subnet 10.30.0.0/16"] --> S2
  C["Client 10.30.0.25"] --> N2
```

The diagram shows two sites connected by a site link. Each subnet maps to one site. A client in the second subnet resolves the local domain controller. Replication between sites follows the link.

## 4. Creating sites and subnets

Purpose: create a synthetic site and subnet in the lab forest.

Prerequisites: the ActiveDirectory module and enterprise or domain administrative rights.

```powershell
Import-Module ActiveDirectory

New-ADReplicationSite -Name "Branch-One" -Description "Synthetic branch site"
New-ADReplicationSubnet -Name "10.30.0.0/16" -Site "Branch-One"

Get-ADReplicationSubnet -Filter * |
    Select-Object Name, Site
```

Explanation: `New-ADReplicationSite` creates a site object in the configuration context. `New-ADReplicationSubnet` creates a subnet and links it to the site. The final command lists subnets and their sites. Expected output format is a table of subnet names and site names.

Error handling: overlapping subnet definitions cause ambiguity. Use the most specific match. A wrong subnet mask produces unexpected site resolution.

Security considerations: this changes forest-wide configuration. Use the lab only.

Limitations: site changes do not move domain controllers. A server is assigned to a site based on its IP address during promotion or through manual placement. Testing: confirm that a client in the subnet resolves the local server.

## 5. Security analysis

Sites influence where credentials are cached and which server handles authentication. A misconfigured site can send clients to a remote server, exposing authentication traffic on a wider network path. Site link schedules can delay replication of password changes and group updates.

Controls include correct subnet coverage, protected domain controllers in each site, and monitoring of replication across links. Residual risk remains when a branch site has poor physical security. A read-only domain controller is the usual mitigation.

## 6. Common mistakes

1. Creating a site without mapping any subnet to it.
2. Overlapping subnet definitions.
3. Assuming a site is a security boundary.
4. Setting a replication schedule that delays urgent changes too long.
5. Placing all domain controllers in the default site.

## Deep dive: how sites and subnets is implemented

The directory service does not expose sites and subnets as a single setting. It is implemented through several cooperating mechanisms. Each mechanism has its own storage, its own management interface, and its own failure modes. Understanding those mechanisms is what separates a descriptive understanding from an operational one.

Sites are objects in the configuration naming context. Subnets are linked to sites. When a client resolves a domain controller through DNS, the site-aware locator uses the client IP address to find the matching subnet and returns servers in that site. Replication uses site links with a cost and a schedule. Bridgehead servers handle replication traffic between sites so that only one connection crosses the link.

A useful mental model is to separate the control plane from the data plane. The control plane is where administrators define rules and where the domain controllers exchange metadata. The data plane is where clients and services consume the result. A fault in the control plane often appears later as a confusing data plane symptom. This is why administrators are asked to check replication and DNS before they investigate an application error.

> [!note]+ Reading the implementation from logs
>
> Directory logs describe operations in terms of the underlying mechanism rather than the friendly name in a management console. Learning the vocabulary of the implementation makes logs far easier to interpret.

## Worked lab scenario

The following scenario uses only synthetic identities in an isolated lab domain. It is designed to expose cause and effect rather than to reproduce a production environment.

1. Establish a baseline. Record the current state of sites and subnets with a read-only command and save the result in a lab folder.
2. Make one deliberate change. Change only one setting so that the effect can be attributed to that change.
3. Observe the result from a client. Use the client's perspective, because that is how users experience the directory.
4. Observe the result from a domain controller. Compare the server view with the client view.
5. Reverse the change and confirm that the environment returns to the baseline.

Create a synthetic subnet and site in the lab, place a domain controller in the site, and confirm that a client in that subnet resolves the local server. Change the site link cost and observe topology changes.

This sequence teaches a habit that matters more than any single command. Change one thing, observe, and record. A learner who follows this habit can debug unfamiliar problems without guessing.

## Operational checklist

Routine administration of sites and subnets benefits from a fixed checklist. A checklist removes the need to remember steps under pressure and produces evidence that work was performed.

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

Failures around sites and subnets rarely announce their cause directly. Work from the dependencies toward the symptom.

If a client uses a remote domain controller, check subnet coverage and site link configuration. If replication is slow, check the link schedule and bridgehead servers.

Start with the simplest explanation. A name that cannot be resolved, a clock that has drifted, or a service that has stopped explains more incidents than a subtle protocol defect. Once the simple causes are eliminated, move to replication state and access control. Keep a written record of what was checked, because repeated checks waste time during an incident.

## Comparison with related concepts

| Concept | Scope | Primary purpose | Common confusion |
|---|---|---|---|
| sites and subnets | Forest-wide configuration | Model physical network and replication | People think sites define security boundaries |
| Forest | Security boundary | Complete trust unit | Often mistaken for a domain boundary |
| Domain | Replication and realm boundary | Management unit | Often mistaken for a security boundary |
| Organisational unit | Container inside a domain | Delegation and policy | Often mistaken for a security group |

The table places sites and subnets beside the structures that surround it. A concept is understood when a learner can say which layer it belongs to and which layer it is not.

## Practice exercises

1. Explain sites and subnets in three sentences without using an acronym that has not been defined.
2. Perform the read-only baseline command and annotate every field in the output.
3. Make one controlled change and describe which dependency must be healthy for it to take effect.
4. Induce one common failure in the lab and write down the exact error that appears.
5. Teach the concept to another learner and record the questions they ask.

Map the lab IP ranges to sites and verify the mapping with a client logon.

Use synthetic identities and isolated virtual machines for every exercise. Do not connect the lab to a production network and do not reuse real credentials.

## Security analysis in depth

Every directory feature has two sides. It exists to make administration possible, and it creates a surface that an attacker may use. For sites and subnets, the useful side is described above. The risky side deserves its own analysis.

The assets are the data and the control over the data. An attacker who changes sites and subnets can alter authentication results, authorisation decisions, or the configuration that clients receive. The trust boundary sits wherever a less trusted party can submit a request that affects the feature. In most directory designs that boundary is the network path between a client and a domain controller, plus the administrative path through delegated groups.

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

Question one: which layer owns sites and subnets? Answer: identify whether the structure is forest-wide, domain-wide, or contained inside an organisational unit. The layer determines who may change it and where the change replicates.

Question two: what breaks if the feature is unavailable? Answer: name the client operation that depends on it and the visible symptom. A good answer mentions discovery or authentication before application behaviour.

Question three: how is a change verified? Answer: read the state before and after, from both a client and a domain controller, and record the result.

Question four: which control limits abuse? Answer: name at least one least-privilege control and one detection control.

Question five: what is the most common misconfiguration? Answer: describe the mistake in terms of scope, naming, or dependency rather than a specific command typo.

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

Before a change affecting sites and subnets, answer these questions.

1. What is the exact scope of the change, and is that scope written down?
2. Which systems depend on the current state?
3. Is there a tested rollback path?
4. What observation will prove that the change succeeded?
5. Which log entries will record the change?
6. Who reviews the result after replication has settled?

If any answer is missing, the change is not ready. A decision checklist is not bureaucracy; it is the difference between a controlled change and an outage.

## Where this fits in the identity flow

Identity systems are layered. DNS publishes where services run. sites and subnets contributes one part of the identity or policy data that those services consume. Kerberos provides authentication, LDAP provides directory access, and authorisation decisions use the resulting security identifiers. A defect at one layer surfaces at another layer, which is why a broad mental model is valuable.

See [[05-Domain-Controllers-and-Global-Catalog]] for server discovery and [[13-Replication]] for site links.

A reader who can connect this note to the adjacent notes has moved from memorising facts to understanding the system. That is the goal of the module.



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

## 7. Summary

Sites model the physical network and subnets map IP ranges to sites. Clients use the mapping to find nearby domain controllers. Replication uses site links with cost and schedule. Correct subnet coverage is essential for both behaviours.

## References

- [MS-ADTS specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/) — Microsoft. Accessed 2026-11-27.
- [Planning domain controller placement](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/planning-domain-controller-placement) — Microsoft. Accessed 2026-11-27.
- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) — Microsoft. Accessed 2026-11-27.
- [Global catalog](https://learn.microsoft.com/en-us/windows/win32/ad/global-catalog) — Microsoft. Accessed 2026-11-27.
- [Active Directory Domain Services functional levels](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/active-directory-functional-levels) — Microsoft. Accessed 2026-11-27.
