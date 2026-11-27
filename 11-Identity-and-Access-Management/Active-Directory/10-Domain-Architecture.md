---
title: Domain Architecture
module: Identity and Access Management
category: Active Directory
difficulty: Intermediate
tags:
  - active-directory
  - domain
  - replication
  - fsmo
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn - Active Directory Domain Services overview
  - Microsoft Learn - MS-ADTS specification
  - Microsoft Learn - Planning domain controller placement
---

# Domain Architecture

> [!info]+ Key idea
>
> A domain is a replication unit, a Kerberos realm, and a management boundary. It holds a complete copy of its naming context on each writable domain controller and relies on five flexible single master operation roles for operations that cannot be performed in parallel.

## 1. What makes a domain

A domain is the central unit of AD DS administration. It has a DNS name, a NetBIOS name, a security identifier, a set of domain controllers, and a naming context that holds its objects. Every writable domain controller in the domain holds a complete replica of that naming context.

The domain is a replication boundary because changes are replicated among its domain controllers. It is an authentication boundary because the domain is a Kerberos realm whose Key Distribution Center issues tickets for principals in that realm. It is a management boundary because Domain Admins and delegated groups manage objects inside it.

These boundaries are useful but limited. The forest remains the security boundary. A domain cannot isolate itself completely from forest-wide administrators.

> [!note]+ Domain controller equality
>
> Writable domain controllers are peers. A change made on one replicates to the others. There is no primary server for ordinary writes. This is called multi-master replication.

## 2. The domain naming context

The domain naming context is the partition of the directory that holds the domain's objects. It includes users, groups, computers, organisational units, Group Policy objects, and other domain-specific data. Every writable domain controller holds a full copy.

The distinguished name of the naming context is built from domain components. For `lab.example.com`, it is `DC=lab,DC=example,DC=com`. LDAP searches use this as a base. PowerShell path parameters use the same string.

The naming context is replicated independently of the configuration and schema naming contexts. A change to a user object replicates to domain controllers in that domain. It does not replicate to domain controllers in other domains, except for attributes included in the global catalog. See [[15-Naming-Contexts]].

## 3. Operations masters in a domain

Five flexible single master operation (FSMO) roles exist. Three are domain-wide and two are forest-wide.

The domain-wide roles are as follows.

1. The RID master allocates blocks of relative identifiers to domain controllers. Without it, object creation eventually stops.
2. The PDC emulator handles password changes, account lockouts, and time synchronisation for the domain. It also serves as a fallback for older clients.
3. The infrastructure master updates references to objects in other domains when those objects are renamed or moved.

The forest-wide roles are the schema master and the domain naming master. See [[14-FSMO-Roles]].

These roles exist because some operations cannot safely be performed by multiple servers at once. Two domain controllers that allocated the same relative identifier would create conflicting accounts. Two servers that accepted schema changes could diverge.

## 4. Domain controller roles and placement

A domain should have at least two writable domain controllers. Additional controllers may be placed in remote sites. Some may be global catalog servers. Some may be read-only domain controllers.

Placement decisions follow users and network latency. A client in a site should find a nearby domain controller through DNS. A remote office with a slow link benefits from a local server. See [[12-Sites-and-Subnets]] and [[05-Domain-Controllers-and-Global-Catalog]].

```mermaid
flowchart TD
  A["Domain lab.example.com"] --> B["Naming context DC=lab,DC=example,DC=com"]
  A --> C["Writable DC dc01"]
  A --> D["Writable DC dc02"]
  A --> E["RODC branch01"]
  C --> F["RID master"]
  C --> G["PDC emulator"]
  D --> H["Infrastructure master"]
  F --> I["Replication to all peers"]
  G --> I
  H --> I
  I --> E
```

The diagram shows one domain with a naming context and three domain controllers. Two are writable and one is read-only. Three domain-wide FSMO roles are placed on two servers. Replication carries changes to all servers.

## 5. Trusts and domain relationships

Domains in a forest are joined by automatic two-way transitive trusts. A parent and child domain trust each other. Because the trust is transitive, a user in one domain can authenticate to a resource in another domain through the chain.

A trust is an authentication path. Access still requires permissions. A common pattern is to create a domain-local group in the resource domain and add users or global groups from other domains to it. The resource grants rights to the domain-local group.

Outside the forest, an external trust connects two domains. A forest trust connects two forests and is transitive across them. Selective authentication can restrict which users may cross.

## 6. Inspecting domain architecture

Purpose: read domain-wide properties and role holders from the lab.

Prerequisites: the ActiveDirectory module and read permission.

```powershell
Import-Module ActiveDirectory

$d = Get-ADDomain -Identity lab.example.com
$d | Format-List DNSRoot, NetBIOSName, DomainSID, DomainMode, ParentDomain

$fsmo = Get-ADDomain | Select-Object RIDMaster, PDCEmulator, InfrastructureMaster
$fsmo | Format-List

Get-ADReplicationPartnerMetadata -Target dc01.lab.example.com -Scope Domain |
    Select-Object Server, Partner, LastReplicationSuccess
```

Explanation: `Get-ADDomain` returns the domain naming context and role holders. `Get-ADReplicationPartnerMetadata` shows replication partners and the last successful replication time.

Expected output format: a property list, a role holder list, and a table of replication partners.

Error handling: a missing domain name produces an error. Confirm the DNS root with `Get-ADForest`.

Security considerations: read only. Keep the output in the lab.

Limitations: role holder names do not indicate health. Use `dcdiag` for health checks. Testing: confirm replication success times are recent.

## 7. Security analysis

### 7.1 Assets

Domain assets include the naming context, Domain Admins, domain controllers, Group Policy objects, and domain-wide FSMO roles.

### 7.2 Threats

- Compromise of Domain Admins.
- Replication abuse through excessive rights.
- FSMO role failure that blocks object creation or password changes.
- Group Policy abuse that delivers malicious settings.
- DNS manipulation that redirects clients.

### 7.3 Mitigations

- Keep privileged group membership small.
- Use tiered administration.
- Monitor privileged group changes and replication events.
- Protect domain controllers physically and logically.
- Keep multiple domain controllers for resilience.
- Enforce LDAP signing and channel binding.

Residual risk remains if an attacker obtains privileged credentials. Detection and response are the remaining controls.

## 8. Common mistakes

1. Treating a domain as the security boundary.
2. Placing all FSMO roles on one domain controller without a recovery plan.
3. Creating extra domains when an OU would meet the requirement.
4. Forgetting that global catalog availability affects universal group expansion.
5. Ignoring replication health until a password change fails.

## 9. Deep dive: replication inside a domain

Every writable domain controller holds a full copy of the domain naming context. When an administrator changes a user object on one server, that server records the change with an update sequence number. Replication partners pull changes from each other using these numbers. A partner asks for changes newer than the highest number it has already received.

This pull model has several benefits. A server that is offline for a while can catch up when it returns. No server needs to push changes to every other server. Conflicting changes are resolved by rules that include a timestamp and a originating server identifier.

The replication topology is generated automatically. A component called the Knowledge Consistency Checker builds a ring or mesh of connection objects. Administrators can add connection objects to improve performance but should not try to manage every link by hand in a large domain.

### 9.1 Replication and passwords

Password changes are handled with special care. A password change is replicated quickly to other domain controllers. A user who changed a password may attempt to sign in against another server immediately. The PDC emulator is a central point for password updates and lockout information. This reduces confusion when changes are in flight.

## 10. The PDC emulator in detail

The PDC emulator role has several responsibilities.

1. It processes password changes and replicates them urgently.
2. It is the authoritative source for account lockout information.
3. It provides a consistent time reference for the domain.
4. It handles authentication for older clients that cannot use Kerberos.
5. It processes changes to Group Policy that must be applied at the domain level.

Loss of the PDC emulator does not stop all authentication, but it causes noticeable problems. Password changes may not take effect immediately. Lockouts may behave inconsistently. Time synchronisation may drift.

## 11. A worked lab scenario

A synthetic lab domain has two writable domain controllers. The lab exercises are as follows.

1. Identify which server holds each domain-wide FSMO role.
2. Change a synthetic user's password on one domain controller.
3. Immediately authenticate against the other domain controller and observe success.
4. Create a new user and confirm that a relative identifier is assigned.
5. Stop replication temporarily and observe that changes do not appear on the partner.
6. Restore replication and confirm that the partner catches up.
7. Move a FSMO role to the second server and verify the new holder.

These exercises show that ordinary writes are multi-master while special operations are centralised.

## 12. Failure analysis

If password changes seem inconsistent, check the PDC emulator and urgent replication. If new accounts cannot be created, check the RID master and allocated identifiers. If cross-domain references are stale, check the infrastructure master and replication.

If a domain controller is stale, check connection objects and site links. If clients authenticate against a stale server, check DNS service records and site coverage.

## 13. Operational procedures

- Maintain a current list of FSMO role holders.
- Verify replication health daily through monitoring.
- Test role transfer procedures in the lab.
- Keep at least two writable domain controllers per domain.
- Review DNS registration after network changes.
- Monitor time synchronisation sources.

## 14. Comparison of domain structures

| Structure | Scope | Replicated to | Main purpose |
|---|---|---|---|
| Domain naming context | One domain | Domain controllers in that domain | Objects and policy |
| Configuration context | Forest | All domain controllers | Topology and services |
| Schema context | Forest | All domain controllers | Definitions |
| Application partition | Selected servers | Replica list | Application data |

The table shows why a domain is a replication unit. Not every partition follows the same replication scope.

## 15. Practice exercises

1. Identify the domain naming context and list three objects inside it.
2. Determine which server holds each domain-wide FSMO role.
3. Compare replication partners on two domain controllers.
4. Create a user and observe the assigned relative identifier.
5. Explain why a domain is not a security boundary.

Use synthetic identities and an isolated lab.

## Deep dive: how domain architecture is implemented

The directory service does not expose domain architecture as a single setting. It is implemented through several cooperating mechanisms. Each mechanism has its own storage, its own management interface, and its own failure modes. Understanding those mechanisms is what separates a descriptive understanding from an operational one.

A domain is implemented as a naming context that is replicated to each writable domain controller. Ordinary writes are accepted by any writable server and recorded with an update sequence number. Partners pull changes using those numbers. Certain operations are centralised in FSMO roles because they cannot be performed safely in parallel. The domain also defines a Kerberos realm, so the KDC on any domain controller can issue tickets for principals in that realm.

A useful mental model is to separate the control plane from the data plane. The control plane is where administrators define rules and where the domain controllers exchange metadata. The data plane is where clients and services consume the result. A fault in the control plane often appears later as a confusing data plane symptom. This is why administrators are asked to check replication and DNS before they investigate an application error.

> [!note]+ Reading the implementation from logs
>
> Directory logs describe operations in terms of the underlying mechanism rather than the friendly name in a management console. Learning the vocabulary of the implementation makes logs far easier to interpret.

## Worked lab scenario

The following scenario uses only synthetic identities in an isolated lab domain. It is designed to expose cause and effect rather than to reproduce a production environment.

1. Establish a baseline. Record the current state of domain architecture with a read-only command and save the result in a lab folder.
2. Make one deliberate change. Change only one setting so that the effect can be attributed to that change.
3. Observe the result from a client. Use the client's perspective, because that is how users experience the directory.
4. Observe the result from a domain controller. Compare the server view with the client view.
5. Reverse the change and confirm that the environment returns to the baseline.

Identify the domain-wide FSMO role holders. Change a synthetic password on one domain controller and authenticate against another. Stop replication, create a user, and observe that the partner does not see it until replication is restored.

This sequence teaches a habit that matters more than any single command. Change one thing, observe, and record. A learner who follows this habit can debug unfamiliar problems without guessing.

## Operational checklist

Routine administration of domain architecture benefits from a fixed checklist. A checklist removes the need to remember steps under pressure and produces evidence that work was performed.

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

Failures around domain architecture rarely announce their cause directly. Work from the dependencies toward the symptom.

If password changes seem inconsistent, check the PDC emulator. If new accounts cannot be created, check the RID master. If a server is stale, check connection objects and site links.

Start with the simplest explanation. A name that cannot be resolved, a clock that has drifted, or a service that has stopped explains more incidents than a subtle protocol defect. Once the simple causes are eliminated, move to replication state and access control. Keep a written record of what was checked, because repeated checks waste time during an incident.

## Comparison with related concepts

| Concept | Scope | Primary purpose | Common confusion |
|---|---|---|---|
| domain architecture | Domain | Group objects and define a realm | People expect one server to be the primary for all writes |
| Forest | Security boundary | Complete trust unit | Often mistaken for a domain boundary |
| Domain | Replication and realm boundary | Management unit | Often mistaken for a security boundary |
| Organisational unit | Container inside a domain | Delegation and policy | Often mistaken for a security group |

The table places domain architecture beside the structures that surround it. A concept is understood when a learner can say which layer it belongs to and which layer it is not.

## Practice exercises

1. Explain domain architecture in three sentences without using an acronym that has not been defined.
2. Perform the read-only baseline command and annotate every field in the output.
3. Make one controlled change and describe which dependency must be healthy for it to take effect.
4. Induce one common failure in the lab and write down the exact error that appears.
5. Teach the concept to another learner and record the questions they ask.

Compare replication partner metadata on two domain controllers and explain any difference.

Use synthetic identities and isolated virtual machines for every exercise. Do not connect the lab to a production network and do not reuse real credentials.

## Where this fits in the identity flow

Identity systems are layered. DNS publishes where services run. domain architecture contributes one part of the identity or policy data that those services consume. Kerberos provides authentication, LDAP provides directory access, and authorisation decisions use the resulting security identifiers. A defect at one layer surfaces at another layer, which is why a broad mental model is valuable.

See [[13-Replication]] for the change flow, [[14-FSMO-Roles]] for the centralised roles, and [[12-Sites-and-Subnets]] for topology.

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

## 17. Summary

A domain is a replication unit, a management boundary, and a Kerberos realm. Its naming context holds all domain objects and replicates to every writable domain controller. Three FSMO roles are domain-wide. Trusts connect domains, but permissions still control access. Domain security depends on protecting privileged groups, domain controllers, and replication.

## References

- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) — Microsoft. Accessed 2026-11-27.
- [MS-ADTS specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/) — Microsoft. Accessed 2026-11-27.
- [Planning domain controller placement](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/planning-domain-controller-placement) — Microsoft. Accessed 2026-11-27.
- [Active Directory schema](https://learn.microsoft.com/en-us/windows/win32/ad/active-directory-schema) — Microsoft. Accessed 2026-11-27.
- [Global catalog](https://learn.microsoft.com/en-us/windows/win32/ad/global-catalog) — Microsoft. Accessed 2026-11-27.
- [Kerberos authentication overview in Windows Server](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview) — Microsoft. Accessed 2026-11-27.
