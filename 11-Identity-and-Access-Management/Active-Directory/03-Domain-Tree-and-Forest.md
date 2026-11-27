---
title: Domain, Tree, and Forest
module: Identity and Access Management
category: Active Directory
difficulty: Beginner
tags:
  - active-directory
  - forest
  - domain
  - dns
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn - Active Directory Domain Services overview
  - Microsoft Learn - Active Directory functional levels
  - Microsoft Learn - MS-ADTS specification
---

# Domain, Tree, and Forest

> [!info]+ Key idea
>
> A domain is a management and replication boundary. A tree is one or more domains that share a contiguous DNS namespace. A forest is the top-level security boundary and the unit that shares a schema, configuration, and global catalog.

## 1. Why the hierarchy exists

A large organisation cannot manage every identity as one flat list. Different regions may need different administrators. Different business units may need different password policies. Different legal entities may need separated data. AD DS answers these needs with a hierarchy of containers and boundaries.

The hierarchy has three levels that learners must distinguish. A domain groups objects that share a directory database. A tree groups domains that share a DNS suffix. A forest groups trees that share a schema and a global catalog. Each level adds a different kind of sharing and a different kind of separation.

> [!note]+ The most important distinction
>
> A domain is not a security boundary. A forest is the security boundary. An administrator who controls a domain can affect that domain, but forest-wide assets such as the schema remain protected by forest-level permissions. A compromise that reaches Enterprise Admins or forest-level services can affect the whole forest.

## 2. The domain

A domain is a set of directory objects that share a common database, a common DNS domain name, and a common Kerberos realm. Every domain has at least one domain controller that holds a writable copy of the domain naming context.

A domain provides four boundaries.

1. Replication boundary. Every writable domain controller in a domain holds a complete copy of the domain data and replicates changes with its partners.
2. Administrative boundary. Domain administrators manage objects in that domain. Delegation can narrow that scope further.
3. Authentication boundary. The domain is a Kerberos realm. The KDC issues tickets for principals in that realm.
4. Policy boundary. Group Policy objects are linked to domains, sites, and organisational units.

A domain has a DNS name, such as `lab.example.com`, and a NetBIOS name, such as `LAB`. Older protocols and some command-line tools use the NetBIOS name. Modern tools prefer the DNS name.

### 2.1 The first domain in a forest

The first domain created in a new forest is the forest root domain. It holds several forest-wide roles and groups. The Schema Admins and Enterprise Admins groups exist in the root domain. Several flexible single master operations (FSMO) roles are forest-wide and stay in the root domain. See [[14-FSMO-Roles]].

The forest root domain cannot be renamed in a simple operation. Choosing its name deserves care. Microsoft guidance generally recommends a name that is not used for public DNS and that will remain stable for many years. A synthetic lab name such as `lab.example.com` is safe for learning.

## 3. The tree

A tree is one or more domains that share a contiguous DNS namespace. Contiguous means that the child domain name ends with the parent domain name. If the parent is `lab.example.com`, then `emea.lab.example.com` and `apac.lab.example.com` are children in the same tree. A domain named `widgets.example.net` is not in that tree because its DNS suffix differs.

Trees matter mainly for naming. A contiguous namespace lets administrators use DNS name resolution and Kerberos referral rules across the domains. Automatic two-way transitive trusts join domains inside a forest, so users in one domain can access resources in another when permissions allow. See [[11-Trust-Relationships]].

```mermaid
flowchart TD
  F["Forest lab.example.com"] --> T1["Tree lab.example.com"]
  F --> T2["Tree widgets.example.net"]
  T1 --> R["Root domain lab.example.com"]
  R --> C1["Child emea.lab.example.com"]
  R --> C2["Child apac.lab.example.com"]
  C1 --> OU["OU People"]
  OU --> U["User alice"]
```

The diagram shows one forest with two trees. The left tree contains a root domain and two child domains. The child names are contiguous with the root. The right tree starts at a different DNS suffix. The user object sits inside an organisational unit in one child domain. All domains share the same schema and global catalog because they are in one forest.

## 4. The forest

A forest is a collection of trees that share five things.

1. A common schema, which defines all object classes and attributes.
2. A common configuration naming context, which holds sites, services, and replication settings.
3. A common global catalog, which supports forest-wide searches.
4. Automatic trusts between all domains.
5. A common set of enterprise administrative groups.

The forest is the boundary for several high-impact operations. Schema changes apply forest-wide. Enterprise administrators can affect every domain. A compromised domain controller with forest-level rights may affect the schema or configuration.

> [!important]+ One forest, one schema
>
> Every domain in a forest sees the same schema. An attribute added for one application is visible to all domains. This is why schema changes require forest-level approval and careful testing.

### 4.1 Why an organisation might create several forests

A multi-forest design separates security boundaries completely. Organisations choose this design for several reasons.

- A merged company needs isolation until identities are reconciled.
- A regulated unit must keep its directory separate from the rest of the business.
- A service provider must host customers without giving one customer access to another.
- A lab or development environment must never share the production schema.

Trusts can connect forests when collaboration is needed. A forest trust allows Kerberos authentication across the boundary. Selective authentication can limit which users may reach which resources. External trusts connect a domain to a domain outside any forest. Realm trusts connect to non-Windows Kerberos realms.

## 5. Naming and identity across boundaries

Each object has names at several levels. Confusing them leads to design errors.

A domain DNS name identifies the domain. A user principal name (UPN) identifies a user in a form that looks like an email address, such as `alice@lab.example.com`. The UPN suffix usually matches the domain DNS name but can be replaced with an alternate suffix. A service principal name (SPN) identifies a service instance. See [[28-Realm-and-Principal]] and [[29-SPN]].

A Kerberos realm is usually the uppercase DNS name of the domain, such as `LAB.EXAMPLE.COM`. The realm names the authority that issues tickets. A principal includes a name and a realm. Cross-realm authentication depends on trusts and on the ability to find the right KDC.

A security identifier (SID) identifies a security principal in access control decisions. The SID contains a domain identifier and a relative identifier. SIDs are stable across renames. See [[08-SID-and-GUID]].

## 6. Inspecting the structure with PowerShell

Purpose: read the forest and domain structure of the synthetic lab environment.

Prerequisites: a domain-joined Windows machine, the ActiveDirectory module, and read permission on the directory.

Installation: install RSAT if the module is missing, then import it in the session.

```powershell
Import-Module ActiveDirectory

Get-ADForest | Format-List Name, RootDomain, ForestMode, Domains, GlobalCatalogs, SchemaMaster

Get-ADDomain -Identity lab.example.com |
    Format-List DNSRoot, NetBIOSName, DomainMode, ParentDomain, DomainSID, InfrastructureMaster

Get-ADDomain -Identity emea.lab.example.com |
    Select-Object DNSRoot, ParentDomain, DomainSID

Get-ADTrust -Filter * | Select-Object Name, Direction, TrustType, Transitive
```

Explanation:

- `Get-ADForest` returns forest-wide properties, including the root domain and the list of domains.
- `Get-ADDomain` returns domain properties. `ParentDomain` shows the tree relationship.
- `Get-ADTrust` lists trusts. `Direction` shows whether the trust is one-way or two-way, and `TrustType` shows whether it is a forest, domain, external, or realm trust.

Expected output format: a property list for the forest, a property list for each domain, and a table of trusts. In a single-domain lab, `ParentDomain` is empty and the trust list may be empty.

Error handling: a missing domain name produces an object-not-found error. Check spelling with `Get-ADForest` first.

Security considerations: this is a read operation. Run it in the lab only.

Limitations: these cmdlets show logical structure but not physical site topology. Use `Get-ADReplicationSite` for that. Testing: compare the output with the diagram above.

### 6.1 A Python view of the naming context

Purpose: read the root naming context from the Root DSE entry. The Root DSE is a special entry that describes the server.

Prerequisites: Python 3.10 or later, the `ldap3` package, and network access to a lab domain controller.

Installation: `python -m pip install ldap3`.

```python
from ldap3 import Server, Connection, BASE

server = Server("dc01.lab.example.com")
conn = Connection(server, auto_bind=True)
conn.search(
    search_base="",
    search_filter="(objectClass=*)",
    search_scope=BASE,
    attributes=["rootDomainNamingContext", "configurationNamingContext",
                "schemaNamingContext", "namingContexts"],
)
print(conn.entries[0].entry_to_json())
conn.unbind()
```

Explanation: an empty base DN with `BASE` scope reads the Root DSE. The attributes list asks for the naming contexts. Expected output format is a JSON-like representation of the entry. The values are distinguished names such as `DC=lab,DC=example,DC=com`. Naming contexts are covered in [[15-Naming-Contexts]].

Security considerations: anonymous Root DSE reads are usually permitted. No credentials appear in the code. Limit the server name to the lab.

Limitations: this shows the naming contexts on one server. All domain controllers in a domain hold the same domain context. Testing: verify that the returned names match the PowerShell output.

## 7. Trusts and access across domains

Domains in a forest are joined by automatic two-way transitive trusts. Transitive means that a trust between A and B and a trust between B and C allows A to trust C. This property makes a forest behave like a connected identity space.

A trust does not grant access by itself. It only allows authentication to cross the boundary. Resource permissions still apply. A user from one domain must be granted rights on a resource in another domain, usually through a group that contains members from both domains.

Outside the forest, trusts must be created deliberately. A forest trust is transitive across the two forests. An external trust is non-transitive and connects two domains. A realm trust connects to a non-Windows Kerberos realm. Selective authentication on a forest trust requires explicit permission for each user who crosses.

> [!warning]+ Trusts widen the attack surface
>
> Every trust is a path that authentication can travel. Review trusts regularly. Remove trusts that are no longer needed and restrict selective authentication where possible.

## 8. Planning a domain and forest structure

A good design balances isolation against complexity. Each additional domain adds domain controllers, FSMO roles, replication links, and administrative overhead. Each additional forest adds a separate schema and a separate identity silo.

Common design patterns include the following.

1. Single forest, single domain. Simplest and suitable for small organisations and all labs.
2. Single forest, multiple domains. Used when regional administration or policy separation is needed.
3. Single forest, multiple trees. Used when a merger brings a different DNS suffix but shared administration is acceptable.
4. Multiple forests with trusts. Used when security separation is a hard requirement.

Questions to ask before designing include the following.

- Which groups of administrators must be isolated from each other?
- Which applications require a single schema?
- Where are the users and the resources physically located?
- What is the plan for mergers and divestitures?
- Which name will remain stable for a decade?

## 9. Security analysis

### 9.1 Assets

Forest-wide assets include the schema, the configuration naming context, enterprise administrative groups, and the global catalog. Domain assets include the domain database, domain administrative groups, and Group Policy objects.

### 9.2 Threats

- An attacker with forest-level rights can change the schema or configuration.
- An attacker who controls one domain may attempt to cross a trust.
- An attacker who compromises a global catalog server may enumerate forest-wide data.
- Misplaced administrative groups can give one domain unintended power over another.
- DNS hijacking can redirect clients to a malicious directory server.

### 9.3 Mitigations

- Keep forest-level groups small and carefully monitored.
- Use selective authentication on forest trusts.
- Restrict who can create trusts.
- Protect DNS with secure dynamic updates and access control.
- Place global catalog servers on protected networks.
- Audit changes to the schema and configuration naming context.

Residual risk remains. Trusts are inherently a path for identity. Continuous monitoring is the only practical way to detect misuse quickly.

## 10. Common mistakes

1. Calling a domain a security boundary. The forest is the security boundary.
2. Creating a child domain when an organisational unit would satisfy the requirement.
3. Choosing a forest root name that is also a public website name.
4. Assuming that a trust grants resource access. It only allows authentication.
5. Forgetting that the global catalog holds a partial copy of objects from other domains.
6. Renaming a domain without understanding the impact on Kerberos realms and UPN suffixes.

## 11. Troubleshooting structure problems

If a child domain cannot authenticate to the parent, check the trust first with `Get-ADTrust`. Confirm that DNS name resolution works in both directions. Check that the time difference between domain controllers is within the allowed skew. See [[32-Ticket-Lifetime-and-Clock-Skew]].

If a user cannot be found through a forest-wide search, check whether the global catalog holds the needed attributes. The partial attribute set is limited by design. See [[05-Domain-Controllers-and-Global-Catalog]].

If a schema change does not appear in a child domain, check replication of the schema naming context. The schema master is the only writable source. See [[14-FSMO-Roles]].

## 12. Advanced considerations

Large forests benefit from a documented naming standard. A standard defines the forest root name, child domain names, organisational unit names, UPN suffixes, and service account naming. Consistency reduces errors and makes automation reliable.

Some organisations use alternate UPN suffixes so that user logon names match email addresses. An alternate suffix does not change the Kerberos realm. It only changes the name that a user types.

Forest and domain functional levels interact with structure. A child domain cannot have a lower functional level than the forest in some configurations. Verify the compatibility matrix in Microsoft documentation before raising levels.

## Deep dive: how domain, tree, and forest structure is implemented

The directory service does not expose domain, tree, and forest structure as a single setting. It is implemented through several cooperating mechanisms. Each mechanism has its own storage, its own management interface, and its own failure modes. Understanding those mechanisms is what separates a descriptive understanding from an operational one.

A tree relationship is recorded in the DNS names of the domains. A child domain name ends with the parent domain name, and the directory uses this relationship when it builds trust links. A forest relationship is recorded in the configuration naming context, which lists every domain and every site. When an administrator adds a child domain, the domain naming master updates that list and the change replicates across the forest. The global catalog then begins to carry a partial replica of the new domain. Automatic trusts are created from parent to child and from child to parent, and transitivity makes the whole forest reachable through the trust graph. None of this happens because of a DNS suffix alone; the suffix is a naming convention that reflects the underlying directory relationships.

A useful mental model is to separate the control plane from the data plane. The control plane is where administrators define rules and where the domain controllers exchange metadata. The data plane is where clients and services consume the result. A fault in the control plane often appears later as a confusing data plane symptom. This is why administrators are asked to check replication and DNS before they investigate an application error.

> [!note]+ Reading the implementation from logs
>
> Directory logs describe operations in terms of the underlying mechanism rather than the friendly name in a management console. Learning the vocabulary of the implementation makes logs far easier to interpret.

## Worked lab scenario

The following scenario uses only synthetic identities in an isolated lab domain. It is designed to expose cause and effect rather than to reproduce a production environment.

1. Establish a baseline. Record the current state of domain, tree, and forest structure with a read-only command and save the result in a lab folder.
2. Make one deliberate change. Change only one setting so that the effect can be attributed to that change.
3. Observe the result from a client. Use the client's perspective, because that is how users experience the directory.
4. Observe the result from a domain controller. Compare the server view with the client view.
5. Reverse the change and confirm that the environment returns to the baseline.

Create a synthetic child domain in the lab forest. Confirm that a two-way trust appears automatically. Query the global catalog from the child domain for an object in the root domain. Then search for an attribute that is not in the partial attribute set and observe that the query must be sent to the object's home domain.

This sequence teaches a habit that matters more than any single command. Change one thing, observe, and record. A learner who follows this habit can debug unfamiliar problems without guessing.

## Operational checklist

Routine administration of domain, tree, and forest structure benefits from a fixed checklist. A checklist removes the need to remember steps under pressure and produces evidence that work was performed.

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

Failures around domain, tree, and forest structure rarely announce their cause directly. Work from the dependencies toward the symptom.

If a child domain cannot authenticate to the parent, check DNS resolution in both directions, trust state, and clock synchronisation. If a forest-wide search returns partial results, check global catalog replication. If a new domain does not appear in the forest inventory, check the domain naming master and replication of the configuration naming context.

Start with the simplest explanation. A name that cannot be resolved, a clock that has drifted, or a service that has stopped explains more incidents than a subtle protocol defect. Once the simple causes are eliminated, move to replication state and access control. Keep a written record of what was checked, because repeated checks waste time during an incident.

## Comparison with related concepts

| Concept | Scope | Primary purpose | Common confusion |
|---|---|---|---|
| domain, tree, and forest structure | Forest and domain hierarchy | Organise administration and replication | People often call a domain a security boundary |
| Forest | Security boundary | Complete trust unit | Often mistaken for a domain boundary |
| Domain | Replication and realm boundary | Management unit | Often mistaken for a security boundary |
| Organisational unit | Container inside a domain | Delegation and policy | Often mistaken for a security group |

The table places domain, tree, and forest structure beside the structures that surround it. A concept is understood when a learner can say which layer it belongs to and which layer it is not.

## Practice exercises

1. Explain domain, tree, and forest structure in three sentences without using an acronym that has not been defined.
2. Perform the read-only baseline command and annotate every field in the output.
3. Make one controlled change and describe which dependency must be healthy for it to take effect.
4. Induce one common failure in the lab and write down the exact error that appears.
5. Teach the concept to another learner and record the questions they ask.

Draw the lab forest on paper and label each boundary. Then verify your drawing with Get-ADForest and Get-ADDomain.

Use synthetic identities and isolated virtual machines for every exercise. Do not connect the lab to a production network and do not reuse real credentials.

## Where this fits in the identity flow

Identity systems are layered. DNS publishes where services run. domain, tree, and forest structure contributes one part of the identity or policy data that those services consume. Kerberos provides authentication, LDAP provides directory access, and authorisation decisions use the resulting security identifiers. A defect at one layer surfaces at another layer, which is why a broad mental model is valuable.

See [[05-Domain-Controllers-and-Global-Catalog]] for the servers that host these structures, [[11-Trust-Relationships]] for the authentication paths between domains, and [[15-Naming-Contexts]] for the partitions that hold the data.

A reader who can connect this note to the adjacent notes has moved from memorising facts to understanding the system. That is the goal of the module.


## 13. Summary

A domain shares a database, a Kerberos realm, and policy. A tree groups domains with a contiguous DNS name. A forest shares a schema, configuration, and global catalog, and it is the security boundary. The forest root domain holds forest-wide roles and groups. Trusts allow authentication to cross boundaries but do not grant resource access. PowerShell and LDAP both expose the structure. Good design balances isolation against operational complexity.

## References

- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) — Microsoft. Accessed 2026-11-27.
- [Active Directory Domain Services functional levels](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/active-directory-functional-levels) — Microsoft. Accessed 2026-11-27.
- [MS-ADTS specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/) — Microsoft. Accessed 2026-11-27.
- [Global catalog](https://learn.microsoft.com/en-us/windows/win32/ad/global-catalog) — Microsoft. Accessed 2026-11-27.
- [Kerberos authentication overview in Windows Server](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview) — Microsoft. Accessed 2026-11-27.
- [Kerberos constrained delegation overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-constrained-delegation-overview) — Microsoft. Accessed 2026-11-27.
- [Active Directory schema](https://learn.microsoft.com/en-us/windows/win32/ad/active-directory-schema) — Microsoft. Accessed 2026-11-27.
- [Planning domain controller placement](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/planning-domain-controller-placement) — Microsoft. Accessed 2026-11-27.
