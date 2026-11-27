---
title: Forest Architecture
module: Identity and Access Management
category: Active Directory
difficulty: Intermediate
tags:
  - active-directory
  - forest
  - architecture
  - security-boundary
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn - Active Directory Domain Services overview
  - Microsoft Learn - MS-ADTS specification
  - Microsoft Learn - Active Directory functional levels
---

# Forest Architecture

> [!info]+ Key idea
>
> A forest is the security boundary of Active Directory. All domains in a forest share one schema, one configuration naming context, and one global catalog. Forest-wide groups and roles control the most sensitive directory operations.

## 1. Why the forest is the boundary

Administrators often describe a domain as a security boundary. That description is not accurate. A domain controls its own objects and its own administrative groups, but forest-wide assets sit above it. The schema is forest-wide. The configuration naming context is forest-wide. Enterprise Admins and Schema Admins are forest-wide groups. A compromise that reaches those assets can affect every domain.

The forest is therefore the unit of complete trust. If two organisations do not fully trust each other, they should not share a forest. A trust between two forests can still allow collaboration, but it is an explicit, reviewable connection rather than an implicit one.

> [!important]+ Practical rule
>
> Put objects in the same forest only when the same administrators may be trusted with forest-wide changes. Use multiple forests when that trust does not exist.

## 2. What the forest contains

A forest contains one or more domains. The first domain is the forest root domain. Additional domains may be child domains in the same tree or root domains of new trees. All domains share the following structures.

1. A single schema, stored in the schema naming context.
2. A single configuration naming context, which holds sites, services, and replication topology.
3. A global catalog, which holds a partial replica of every domain.
4. Automatic two-way transitive trusts between all domains.
5. Forest-wide groups, notably Enterprise Admins and Schema Admins.
6. Forest-wide flexible single master operation roles, namely the schema master and the domain naming master.

The forest root domain holds these forest-wide groups and roles. Moving them is possible in limited circumstances but requires careful planning. A new forest should therefore begin with a root domain name that will remain stable.

## 3. Forest-wide roles and groups

Two flexible single master operation roles are forest-wide.

The schema master is the only domain controller that can modify the schema. An administrator who wants to add an attribute must contact this server. The change then replicates to every domain controller in the forest. See [[06-Schema-and-Object-Attributes]].

The domain naming master controls the addition and removal of domains in the forest. It also manages application partitions. An administrator who creates a child domain contacts this role holder.

Two groups have forest-wide influence.

Enterprise Admins can make changes across all domains. Membership should be extremely small and closely monitored.

Schema Admins can modify the schema. Many organisations keep this group empty except during a planned schema change.

Additional groups exist in each domain, such as Domain Admins. Domain Admins control one domain. That is a narrower scope than Enterprise Admins but still highly sensitive.

```mermaid
flowchart TD
  F["Forest lab.example.com"] --> NC1["Schema naming context"]
  F --> NC2["Configuration naming context"]
  F --> GC["Global catalog"]
  F --> G1["Enterprise Admins"]
  F --> G2["Schema Admins"]
  F --> R1["Schema master FSMO"]
  F --> R2["Domain naming master FSMO"]
  F --> D1["Root domain lab.example.com"]
  F --> D2["Child emea.lab.example.com"]
```

The diagram places forest-wide structures above the domains. The naming contexts, global catalog, groups, and roles are shared. The root and child domains sit below them.

## 4. Application partitions

An application partition is a naming context that holds data for a specific application. It can be replicated to a selected set of domain controllers instead of every domain controller in the domain. This makes it useful for DNS zones and application data that should not be forest-wide.

Application partitions have distinguished names that do not follow the domain DNS hierarchy. They are created under a domain naming context but can be replicated independently. The domain naming master controls their creation. See [[15-Naming-Contexts]].

## 5. Trusts within and beyond a forest

All domains inside a forest are connected by automatic two-way transitive trusts. A user in one domain can authenticate to a resource in another domain when permissions allow. The trust is a path for authentication, not a grant of access.

Trusts to other forests must be created deliberately. A forest trust is transitive across the two forests. An external trust connects two domains and is non-transitive. A realm trust connects to a non-Windows Kerberos realm. Selective authentication can require explicit permission for each user who crosses a forest trust. See [[11-Trust-Relationships]].

> [!warning]+ Trusts are attack paths
>
> Every trust is a route that an attacker may try to follow. Review trust relationships regularly and remove those that no longer serve a purpose.

## 6. Inspecting forest architecture

Purpose: read forest-wide properties and naming contexts from the lab forest.

Prerequisites: the ActiveDirectory module and read permission.

```powershell
Import-Module ActiveDirectory

Get-ADForest | Format-List Name, RootDomain, Domains, GlobalCatalogs, SchemaMaster, DomainNamingMaster

Get-ADRootDSE | Select-Object configurationNamingContext, schemaNamingContext, rootDomainNamingContext

Get-ADObject -Identity "CN=Enterprise Admins,CN=Users,DC=lab,DC=example,DC=com" `
    -Properties member | Select-Object DistinguishedName, member
```

Explanation: `Get-ADForest` lists forest-wide properties. `Get-ADRootDSE` reveals the naming contexts on the contacted server. `Get-ADObject` reads the Enterprise Admins group and its members. Expected output format is a property list and a distinguished name list.

Error handling: the group distinguished name depends on the root domain name. Read the root domain from `Get-ADForest` and adjust the path.

Security considerations: this is a read operation. Keep the membership list inside the lab.

Limitations: the output does not show trust details. Use `Get-ADTrust` for that. Testing: compare the role holders with the server inventory.

## 7. Security analysis

### 7.1 Assets

Forest-wide assets include the schema, configuration, global catalog, Enterprise Admins, Schema Admins, and forest FSMO roles. Domain assets include domain databases, Domain Admins, and Group Policy objects.

### 7.2 Threats

- Compromise of an Enterprise Admin account.
- Unauthorised schema change.
- Trust abuse to reach another domain or forest.
- Global catalog enumeration.
- DNS manipulation that redirects clients to a malicious server.

### 7.3 Mitigations

- Keep forest-wide groups nearly empty.
- Use dedicated administrative accounts and protected workstations.
- Monitor changes to schema and configuration.
- Restrict who may create trusts.
- Protect DNS and global catalog servers.
- Review forest trust settings and enable selective authentication where appropriate.

Residual risk remains because forest-wide trust is inherent in the design. Monitoring and rapid response are essential.

## 8. Common mistakes

1. Creating many forests when an OU would satisfy the requirement.
2. Putting one forest in place for organisations that do not trust each other.
3. Placing routine users in Enterprise Admins for convenience.
4. Assuming a child domain is a security boundary.
5. Ignoring the forest-wide impact of schema extensions.
6. Forgetting that the domain naming master must be available to add a domain.

## 9. Deep dive: the configuration naming context

The configuration naming context is the forest-wide store of topology and service information. It contains site objects, subnet objects, site links, connection objects, services, and the list of naming contexts. Every domain controller in the forest holds a writable replica of this context. Changes to it replicate to all domain controllers.

Because the configuration context is forest-wide, a change made in one domain can affect servers in another. Creating a new site, for example, changes replication behaviour for the entire forest. Adding a service connection point publishes an application to clients across domains. Administrators who manage sites need forest-level awareness even though they work in one domain.

The schema naming context is similar but narrower in scope of change. Only the schema master accepts writes. Every domain controller holds a read-only replica. A schema change therefore starts in one place and fans out through replication.

## 10. Forest design patterns

Several patterns recur in enterprise design.

A single forest with a single domain is the simplest model. It suits small organisations and every lab in this module. Administration is centralised, replication is simple, and there is one Kerberos realm. Growth eventually pushes some organisations to add OUs rather than domains.

A single forest with multiple domains suits organisations with distinct administrative groups or distinct password and policy requirements. Each domain is a replication unit. Domains in the same forest share the schema and global catalog, so identity searches remain forest-wide.

A single forest with multiple trees suits a merger where the acquired organisation keeps its DNS suffix. The trees share everything except the DNS namespace.

Multiple forests suit organisations that must keep security boundaries absolute. Trusts allow controlled collaboration. Each forest has its own schema, so application changes must be repeated in each.

### 10.1 Questions that drive the design

- Which administrators may change the schema?
- Which identities must be searchable across the whole organisation?
- Which groups must never gain rights in another part of the organisation?
- Which DNS names will remain stable?
- What is the plan for future mergers or divestitures?
- Where are the applications that require a schema extension?

A design that ignores these questions tends to require a costly redesign later.

## 11. A worked lab scenario

A synthetic lab begins with one forest and one domain named `lab.example.com`. The lab administrator adds a child domain named `emea.lab.example.com`.

The steps are as follows.

1. Confirm that the forest root domain holds Enterprise Admins and Schema Admins.
2. Promote a server in the child domain and observe the automatic trust to the parent.
3. Confirm that the schema is identical in both domains.
4. Query the global catalog from a client in the child domain and find an object in the root domain.
5. Confirm that an attribute outside the partial attribute set must be read from the object's home domain.
6. Create a synthetic universal group in the root domain with a user from the child domain as a member.
7. Verify that logon works when a global catalog is reachable.

This scenario shows the practical meaning of a shared forest. Identity data crosses domain boundaries through the global catalog and trusts.

## 12. Failure analysis

If a schema change is not visible in a child domain, check replication of the schema naming context from the schema master. If a forest-wide search misses objects, check global catalog health and the partial attribute set.

If cross-domain authentication fails, check the trust, DNS name resolution, and clock synchronisation. If a user in a child domain cannot log on, check whether a global catalog is reachable for universal group expansion.

If a new domain cannot be added, check the domain naming master and the functional levels. If an application partition does not appear where expected, check its replica list.

## 13. Operational procedures

- Document the forest root name and the reason for it.
- Maintain an inventory of forest-wide role holders.
- Review Enterprise Admins and Schema Admins membership monthly.
- Review trusts quarterly and remove obsolete ones.
- Monitor changes to the schema and configuration naming contexts.
- Confirm global catalog health across sites.

These procedures produce evidence. Evidence is what makes an audit meaningful.

## 14. Comparison of boundaries

| Boundary | Shared schema | Shared global catalog | Security boundary | Typical use |
|---|---|---|---|---|
| Organisational unit | Yes | Yes | No | Delegation and policy |
| Domain | Yes | Yes | No | Replication and realm |
| Tree | Yes | Yes | No | DNS namespace grouping |
| Forest | Yes within itself | Yes within itself | Yes | Complete trust unit |

The table shows why the forest is described as the top boundary. Everything below it shares the forest-wide structures.

## 15. Practice exercises

1. Identify the forest root domain and all domains in the lab forest.
2. Locate the schema master and domain naming master.
3. List the members of Enterprise Admins and explain why each membership is justified.
4. Query the global catalog for an object in another domain.
5. Explain what would break if the only global catalog server were offline.

Use synthetic identities and isolated virtual machines only.

## Deep dive: how forest architecture is implemented

The directory service does not expose forest architecture as a single setting. It is implemented through several cooperating mechanisms. Each mechanism has its own storage, its own management interface, and its own failure modes. Understanding those mechanisms is what separates a descriptive understanding from an operational one.

The forest is represented by the configuration naming context, which lists every domain, site, and service. The schema naming context is shared across the forest and is writable only on the schema master. The global catalog is populated from every domain through a partial attribute set. Forest-wide groups are stored in the root domain but can be used to grant rights anywhere in the forest. When a new domain joins, each of these structures is updated through replication rather than by manual configuration on every server.

A useful mental model is to separate the control plane from the data plane. The control plane is where administrators define rules and where the domain controllers exchange metadata. The data plane is where clients and services consume the result. A fault in the control plane often appears later as a confusing data plane symptom. This is why administrators are asked to check replication and DNS before they investigate an application error.

> [!note]+ Reading the implementation from logs
>
> Directory logs describe operations in terms of the underlying mechanism rather than the friendly name in a management console. Learning the vocabulary of the implementation makes logs far easier to interpret.

## Worked lab scenario

The following scenario uses only synthetic identities in an isolated lab domain. It is designed to expose cause and effect rather than to reproduce a production environment.

1. Establish a baseline. Record the current state of forest architecture with a read-only command and save the result in a lab folder.
2. Make one deliberate change. Change only one setting so that the effect can be attributed to that change.
3. Observe the result from a client. Use the client's perspective, because that is how users experience the directory.
4. Observe the result from a domain controller. Compare the server view with the client view.
5. Reverse the change and confirm that the environment returns to the baseline.

Add a synthetic child domain to the lab forest and confirm the automatic trust. Query the global catalog from the child domain for a root domain object. Identify the forest-wide role holders and record them in a lab inventory.

This sequence teaches a habit that matters more than any single command. Change one thing, observe, and record. A learner who follows this habit can debug unfamiliar problems without guessing.

## Operational checklist

Routine administration of forest architecture benefits from a fixed checklist. A checklist removes the need to remember steps under pressure and produces evidence that work was performed.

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

Failures around forest architecture rarely announce their cause directly. Work from the dependencies toward the symptom.

If a schema change is missing in a child domain, check replication of the schema context. If a forest search misses an object, check global catalog health. If cross-domain logon fails, check trusts, DNS, and time.

Start with the simplest explanation. A name that cannot be resolved, a clock that has drifted, or a service that has stopped explains more incidents than a subtle protocol defect. Once the simple causes are eliminated, move to replication state and access control. Keep a written record of what was checked, because repeated checks waste time during an incident.

## Comparison with related concepts

| Concept | Scope | Primary purpose | Common confusion |
|---|---|---|---|
| forest architecture | Forest | Define the complete trust boundary | People treat a domain as the top security boundary |
| Forest | Security boundary | Complete trust unit | Often mistaken for a domain boundary |
| Domain | Replication and realm boundary | Management unit | Often mistaken for a security boundary |
| Organisational unit | Container inside a domain | Delegation and policy | Often mistaken for a security group |

The table places forest architecture beside the structures that surround it. A concept is understood when a learner can say which layer it belongs to and which layer it is not.

## Practice exercises

1. Explain forest architecture in three sentences without using an acronym that has not been defined.
2. Perform the read-only baseline command and annotate every field in the output.
3. Make one controlled change and describe which dependency must be healthy for it to take effect.
4. Induce one common failure in the lab and write down the exact error that appears.
5. Teach the concept to another learner and record the questions they ask.

List every forest-wide structure and explain which domain stores it and which servers replicate it.

Use synthetic identities and isolated virtual machines for every exercise. Do not connect the lab to a production network and do not reuse real credentials.

## Where this fits in the identity flow

Identity systems are layered. DNS publishes where services run. forest architecture contributes one part of the identity or policy data that those services consume. Kerberos provides authentication, LDAP provides directory access, and authorisation decisions use the resulting security identifiers. A defect at one layer surfaces at another layer, which is why a broad mental model is valuable.

See [[03-Domain-Tree-and-Forest]] for the naming relationships, [[14-FSMO-Roles]] for forest-wide roles, and [[15-Naming-Contexts]] for the partitions involved.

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

## 17. Summary

A forest is the security boundary of AD DS. It shares a schema, configuration, and global catalog across all domains. Forest-wide roles and groups control the most sensitive operations. Application partitions provide scoped replication. Trusts connect domains and forests but do not grant access by themselves.

## References

- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) — Microsoft. Accessed 2026-11-27.
- [MS-ADTS specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/) — Microsoft. Accessed 2026-11-27.
- [Active Directory Domain Services functional levels](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/active-directory-functional-levels) — Microsoft. Accessed 2026-11-27.
- [Active Directory schema](https://learn.microsoft.com/en-us/windows/win32/ad/active-directory-schema) — Microsoft. Accessed 2026-11-27.
- [Global catalog](https://learn.microsoft.com/en-us/windows/win32/ad/global-catalog) — Microsoft. Accessed 2026-11-27.
- [Kerberos authentication overview in Windows Server](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview) — Microsoft. Accessed 2026-11-27.
