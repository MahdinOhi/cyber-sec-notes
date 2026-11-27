---
title: Active Directory and Role-Based Access Control
module: Identity and Access Management
category: Integration
difficulty: Intermediate
tags:
  - identity-and-access-management
  - integration
  - active-directory
  - rbac
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST RBAC Standard
  - Microsoft Learn AD Groups
  - Microsoft Learn Access Control
---

# Active Directory and Role-Based Access Control

> [!info]+ Key idea
>
> Active Directory groups are the most common way to implement role-based access control in a Windows environment. A role becomes a group, a permission becomes a right on an object, and role assignment becomes group membership. The mapping is convenient but requires disciplined design to avoid group explosion and excessive rights.

> [!warning]+ Authorized practice
>
> Use an isolated lab domain and synthetic users and groups. Never enumerate or modify production AD groups, and never copy real membership lists into notes.

## 1. Introduction

Role-based access control (RBAC) assigns permissions to roles and assigns users to roles. [[12-Role-Based-Access-Control]] and [[01-RBAC-Fundamentals]] explain the model. Active Directory (AD) does not use the word role as a first-class object, but its groups play the same part. A user is added to a group, a right is granted to that group on a resource, and the user inherits the right. [[02-AD-Domain-Services]] introduces AD.

This mapping is why AD group design is one of the most important authorization decisions in a Windows environment. A well-designed group structure makes access easy to explain and review. A poorly designed structure creates thousands of groups, unclear membership, and rights that nobody can justify. [[09-Role-Engineering]] explains how to design roles, and [[10-Role-Mining-and-Explosion]] explains the failure mode.

This note connects [[01-RBAC-Fundamentals]] with [[02-AD-Domain-Services]]. It explains how AD groups implement the RBAC relations, how group scopes and nesting work, what security descriptors do, and how to keep the model reviewable.

## 2. Definitions and Boundaries

In the NIST RBAC model, users are assigned to roles and roles are authorized for permissions. [[06-Core-RBAC-Model]] describes the relations. In AD, users and computers are security principals, groups are security principals that can contain other principals, and permissions are stored in security descriptors on objects. [[07-Access-Control-Lists-and-Security-Descriptors]] explains descriptors.

AD supports three group scopes: domain local, global, and universal. Domain local groups are typically used to grant rights on resources in a domain. Global groups typically contain users from the same domain. Universal groups can contain accounts from any domain and appear in the global catalog. [[04-Organizational-Units]] and [[03-Domain-Tree-and-Forest]] give the domain context. A common design pattern is AGDLP: Accounts into Global groups, into Domain Local groups, with Permissions granted to the domain local group. [[26-Role-Permission-Mapping]] discusses mapping.

Nesting allows a group to contain other groups. [[07-Hierarchical-RBAC]] explains the model equivalent. AD group nesting must respect scope rules, and excessive nesting makes effective membership hard to determine. [[08-SID-and-GUID]] explains the security identifier that appears in tokens.

> [!note+] Role versus group
>
> A role is an abstract model concept. An AD group is a concrete directory object. A role can be implemented by a group, but the group also has properties such as scope, replication behavior, and a security identifier that the model does not describe.

### 2.1 AD Group Compared With RBAC Concepts

| RBAC concept | AD implementation | Note |
|---|---|---|
| Role | Security group | Group must be designed and named |
| User-role assignment | Group membership | Nested groups complicate review |
| Permission | Access control entry | Applied to an object descriptor |
| Role hierarchy | Nested groups and scope rules | Subject to AD scope restrictions |
| Constraint | Group policy and admin controls | Not native RBAC constraints |
| Session role activation | Token group membership | Fixed at logon |

The last row is important. AD group membership is placed into the user's token at logon. [[30-PAC]] explains how group data travels in Kerberos tickets. A change in group membership may not take effect until the user logs on again. [[32-Ticket-Lifetime-and-Clock-Skew]] explains ticket lifetime. This is a practical difference from a dynamic RBAC engine that evaluates membership on every request.

### 2.2 What AD Groups Do Not Provide

AD groups do not enforce least privilege automatically. [[26-Separation-of-Duties-and-Least-Privilege]] explains the goal. A group with excessive rights grants excessive access. AD also does not provide a constraint engine equivalent to RBAC constraints. [[05-Constraints-and-Separation-of-Duties]] explains constraints. Separation of duties must be enforced through process, tooling, or application logic. [[22-Least-Privilege-for-Admin]] covers privileged administration.

AD groups also do not express fine-grained conditional access. An ABAC rule that depends on device posture or time cannot be expressed by group membership alone. [[13-Attribute-Based-Access-Control]] explains ABAC. [[23-Hybrid-RBAC-ABAC]] explains the hybrid approach.

## 3. Background and Evolution

Early Windows environments granted rights to individual users, which was unmanageable at scale. Groups were introduced to collect users and receive rights once. The NIST RBAC model formalized the same idea in vendor-neutral terms. [[06-Core-RBAC-Model]] explains the model. AD group scopes were designed for multi-domain forests, which is why the scope rules exist. [[03-Domain-Tree-and-Forest]] describes the forest.

Role engineering emerged when organizations realized that ad hoc groups grow without limit. [[09-Role-Engineering]] explains the discipline. [[10-Role-Mining-and-Explosion]] describes how roles proliferate. In AD this appears as groups named for one application, one location, and one project, with overlapping membership and no owner.

Delegation of administration added another layer. [[48-Delegation-Models]] explains the options. An organization can delegate the right to manage group membership to a team, which is a practical way to scale role assignment. [[41-GPO-Inheritance-and-Filtering]] and [[39-Group-Policy-Fundamentals]] show how policy is applied through the directory.

Modern identity governance treats AD groups as entitlements. [[27-Entitlement-Management]] explains the governance model. [[25-Access-Review-and-Certification]] covers certification. [[31-Authorization-Audit-Logging]] covers decision evidence. A mature program reviews group membership on a schedule and removes access that is no longer needed.

## 4. Architecture: Groups as Roles

The following diagram shows the mapping from users to rights.

```mermaid
flowchart LR
  U["User account"] -->|"member of"| GG["Global group representing a job function"]
  GG -->|"member of"| DL["Domain local group representing a resource role"]
  DL -->|"access control entry"| SDL["Security descriptor on resource"]
  SDL -->|"grants right"| RES["Resource"]
  GP["Group Policy"] -->|"applies settings"| U
  PAC["PAC in Kerberos ticket"] -->|"carries group SIDs"| RES
  REVIEW["Access review"] -->|"certifies membership"| GG
```

The diagram shows the AGDLP pattern and the role of the PAC. Group membership becomes a set of security identifiers in the token, and the resource compares those identifiers to its access control list. [[07-Access-Control-Lists-and-Security-Descriptors]] explains the list.

### 4.1 Group Scopes and Nesting

Global groups typically collect users from one domain. Domain local groups typically grant rights on resources in one domain. Universal groups can cross domains but require replication of membership through the global catalog. [[04-Organizational-Units]] and [[15-Naming-Contexts]] give context. A design that uses universal groups without need increases replication traffic. [[13-Replication]] explains replication.

Nesting reduces the number of direct memberships but makes review harder. [[07-Hierarchical-RBAC]] explains the benefit and [[10-Role-Mining-and-Explosion]] explains the cost. A reviewer should be able to compute effective membership from a small number of groups. A nesting depth that requires a script to understand is already too complex.

### 4.2 Token Composition and Freshness

At logon, AD computes the user's group memberships and places the security identifiers in the token. [[08-SID-and-GUID]] explains the identifier. In a domain, the PAC carries group data inside the Kerberos ticket. [[30-PAC]] covers it. A group change made after logon may not be reflected until a new logon or ticket renewal. [[32-Ticket-Lifetime-and-Clock-Skew]] explains the timing.

This matters for deprovisioning. Removing a user from a group does not immediately remove access from an existing session. [[21-Suspension-and-Deprovisioning]] explains the lifecycle problem. A strong process disables the account and revokes sessions as well as changing group membership.

```mermaid
sequenceDiagram
  participant U as User
  participant DC as Domain controller
  participant SVC as Resource server
  U->>DC: "Authenticate at logon"
  DC-->>U: "Ticket with group SIDs"
  U->>SVC: "Request resource"
  SVC->>SVC: "Compare group SIDs to access control list"
  SVC-->>U: "Resource or deny"
  Note over DC,SVC: "Group changes may require a new logon"
```

The sequence shows that group membership is evaluated at logon and carried forward. A reviewer who changes membership must understand when the change takes effect.

## 5. Security Analysis

### 5.1 Assets

The assets are the privileged groups, the group membership lists, the security descriptors on resources, and the group policy settings. A user added to Domain Administrators gains domain-wide power. [[44-Domain-Administrator-Security]] explains the risk. A resource with a broad access control entry grants access to everyone in a group. [[24-Insecure-Default-Permissions]] explains the problem.

### 5.2 Threats and Mitigations

| Threat | Target | Mitigation |
|---|---|---|
| Excessive group membership | Privileged groups | Review and certification |
| Nested group obscurity | Effective membership | Limit nesting depth |
| Broad access control entry | Resources | Least privilege on descriptors |
| Stale token after removal | Sessions | Disable account and revoke sessions |
| Uncontrolled delegation | Group management | Restrict who can change membership |
| Group explosion | Entire model | Role engineering |

[[49-AdminSDHolder-and-Security-Descriptors]] protects key objects. [[61-RBCD-and-ACL-Abuse]] covers ACL abuse. [[25-Access-Review-and-Certification]] covers certification. [[23-Privileged-Account-Separation]] covers separation.

### 5.3 STRIDE View

Spoofing appears when a user obtains a token with group identifiers they should not have. Tampering targets group membership and security descriptors. Repudiation requires logs of membership changes. Information disclosure appears when group names reveal sensitive roles. Denial of service can target group policy processing. Elevation of privilege is the primary risk, because group membership is the mechanism of grant. [[20-Horizontal-and-Vertical-Escalation]] explains the directions.

### 5.4 Residual Risk and Trust Boundaries

AD group enforcement depends on the resource honoring the token. An application that ignores group membership and uses its own authorization has a separate model. [[17-Broken-Access-Control]] explains the vulnerability. Residual risk includes delayed membership changes and nested groups that reviewers do not understand. [[30-PAC]] explains how group data is carried. [[29-Identity-Audit-Trails]] covers logging.

```mermaid
flowchart LR
  AD["AD is the authority for membership"] -->|"group SIDs"| TOKEN["User token"]
  TOKEN -->|"presented"| RES["Resource boundary"]
  ACL["Access control list"] -->|"evaluated"| RES
  CHANGE["Membership change"] -->|"applies at next logon"| TOKEN
  LOG["Directory logs"] -->|"change events"| MON["Monitoring"]
```

The resource trusts the token, and the token reflects membership at logon. Monitoring membership changes is essential.

## 6. Practical Implementation

### 6.1 Purpose

The example reports synthetic group membership in a lab domain using PowerShell. It demonstrates a read-only audit query that can support access review.

### 6.2 Prerequisites and Dependencies

Use a Windows lab machine in an isolated domain with the Active Directory PowerShell module. Use synthetic group names. No changes are made.

### 6.3 Code

```powershell
$groupName = "Lab-App-Readers"
$members = Get-ADGroupMember -Identity $groupName -Recursive |
    Select-Object -ExpandProperty SamAccountName

[pscustomobject]@{
    Group = $groupName
    MemberCount = @($members).Count
    SampleMembers = @($members | Select-Object -First 3) -join ", "
}
```

### 6.4 Explanation

`Get-ADGroupMember` with `-Recursive` expands nested groups, which is necessary for an accurate review. [[07-Hierarchical-RBAC]] explains nesting. The output includes a count and a sample of synthetic names. [[26-Role-Permission-Mapping]] explains how to map the group to a permission. [[25-Access-Review-and-Certification]] explains how to use the report in a review.

### 6.5 Execution and Expected Output

Run in the lab domain. Expected output is an object with the synthetic group name, a count, and up to three sample names. Output is illustrative and not a captured run. Validation state is `NOT_TESTED`.

### 6.6 Error Handling, Security, Limitations, and Testing

The command fails if the group does not exist or the identity lacks read rights. Limitations are that it does not compute effective rights from security descriptors and does not show membership changes over time. A small verification step should confirm that a known synthetic nested member appears in the output. [[42-Service-Account-Audit]] shows a similar audit approach.

### 6.7 Mapping to a Permission

A companion report can list access control entries that reference the group on a synthetic share. [[07-Access-Control-Lists-and-Security-Descriptors]] explains descriptors. A review should confirm that every entry is still needed. [[24-Insecure-Default-Permissions]] explains why stale entries matter.

## 7. Advanced Topics

### 7.1 Role Engineering in AD

A good AD role maps to a job function with a clear owner. The group name should say what the role allows, not who happens to be in it. [[09-Role-Engineering]] explains the method. [[10-Role-Mining-and-Explosion]] covers discovery of existing roles. A group that exists for one user is usually a sign of a missing exception mechanism. [[23-Hybrid-RBAC-ABAC]] explains how to express exceptions with attributes.

### 7.2 AGDLP Pattern

Accounts go into global groups, global groups go into domain local groups, and permissions are granted to domain local groups. The pattern separates identity management from resource management. [[26-Role-Permission-Mapping]] explains the mapping. A variation uses universal groups for cross-domain membership. [[04-Organizational-Units]] gives context. The pattern is a naming and scoping discipline, not a protocol feature.

### 7.3 Administrative Tiering

Privileged groups must follow tiering. [[45-Tiered-Administration]] explains the model. [[44-Domain-Administrator-Security]] covers domain administrators. [[46-Protected-Users]] covers protected accounts. [[49-AdminSDHolder-and-Security-Descriptors]] explains protected objects. [[08-Authorization-and-RBAC-ABAC]] connects the model to the broader discipline. A tier-zero group must never be used for routine administration of tier-two workstations.

### 7.4 Failure Modes and Audit

Failures include orphaned groups, stale membership, excessive nesting, and rights granted directly to users. [[22-Reconciliation-and-Orphaned-Accounts]] covers orphan detection. [[25-Access-Review-and-Certification]] covers certification. Directory logs should record membership changes with the actor and time. [[29-Identity-Audit-Trails]] covers the trail. A review that only looks at current membership misses how access was granted.

### 7.5 Scale Considerations

Large forests have thousands of groups. Recursive membership queries can be expensive. Reviews should be scoped to privileged and high-value groups first. [[14-Discovery-Engine]] covers discovery. [[27-Entitlement-Management]] covers governance. Automation helps, but a reviewer must still understand what each role permits. A report that lists group names without permissions is not useful for certification.

### 7.6 AD Groups in Federation

AD group membership can be released as claims through an identity provider. [[18-Attribute-Statements]] explains attribute release. [[33-OIDC-SSO-Integration]] and [[34-SAML-SSO-Integration]] cover federation. An application that consumes group claims should validate them and should not assume they are current. [[18-Attribute-Sources]] discusses authoritative sources. [[13-Attribute-Based-Access-Control]] explains how attributes can supplement roles.

### 7.7 Group Membership and the Lifecycle

Joiner, mover, and leaver events change group membership. [[17-Joiner-Mover-Leaver]] explains the lifecycle. [[19-Provisioning-and-Role-Assignment]] covers assignment. [[20-Access-Changes-and-Temporary-Access]] covers temporary access. [[21-Suspension-and-Deprovisioning]] covers removal. A lifecycle process that forgets to remove group membership leaves access alive, and a token may retain the group until logon. [[32-Ticket-Lifetime-and-Clock-Skew]] explains the timing.

## 8. How AD and RBAC Depend on Each Other

AD needs a role model to organize its groups and rights. RBAC needs an implementation, and AD groups are a common one. A group is not a perfect role: it has scopes, replication behavior, and token timing that the abstract model ignores. A good design acknowledges those differences.

The dependency runs both ways. AD without a role model becomes an unmanaged set of groups. RBAC without an implementation remains an abstract idea. [[13-AD-and-RBAC]] returns to the pair from the integration index. [[08-Authorization-and-RBAC-ABAC]] connects it to authorization theory.

> [!important]+ Design rule
>
> Name groups after job functions, use AGDLP for scope, limit nesting, grant rights to groups rather than users, and certify membership on a schedule with data that shows what each role permits.

## 9. Common Mistakes and Misconceptions

- Granting rights directly to individual users.
- Using universal groups where domain local groups would work.
- Nesting groups so deeply that effective membership is unclear.
- Assuming a group change takes effect immediately in an open session.
- Creating a new group for every exception.
- Reviewing membership without reviewing the rights the group grants.

## 10. Summary

AD groups implement RBAC by collecting users and receiving rights on objects. AGDLP provides scope discipline. Group membership becomes security identifiers in a token, which a resource evaluates against an access control list. The model is practical but requires role engineering, limited nesting, tiering for privileged groups, and scheduled certification.

## 11. Worked Scenario and Operational Review

### 11.1 Synthetic Role Assignment

A synthetic analyst joins the lab and is placed in the global group `Lab-Analysts`. That group is a member of the domain local group `Lab-App-Readers`, which has read rights on a synthetic share. At logon, the analyst's ticket carries the group identifiers. The share grants read access. When the analyst moves to another team, membership in `Lab-Analysts` is removed and `Lab-Auditors` is added. A new logon is required before the change takes effect. [[19-Provisioning-and-Role-Assignment]] covers the process.

### 11.2 Review Scenario

A quarterly review lists members of `Lab-App-Readers`, including nested groups. One nested group contains a service account that no longer has a purpose. The reviewer removes it and records the reason. [[25-Access-Review-and-Certification]] explains the process. [[22-Reconciliation-and-Orphaned-Accounts]] covers orphan detection. The review also confirms that the share's access control entry still grants only read, not write.

### 11.3 Review Questions

1. How does an AD group correspond to an RBAC role?
2. What does AGDLP stand for and why does it matter?
3. When does a group change take effect for an open session?
4. Why is nesting useful and dangerous?
5. What must a certification report show besides membership?
6. How do privileged groups differ from ordinary role groups?

### 11.4 Detailed Security Model

The security descriptor on a resource holds access control entries. Each entry names a security identifier and a set of rights. During access, the resource compares the token's identifiers to the entries. [[07-Access-Control-Lists-and-Security-Descriptors]] explains the structure. [[30-PAC]] explains how identifiers reach the token. [[49-AdminSDHolder-and-Security-Descriptors]] protects key objects. An entry that grants a broad right to a broad group is the most common source of excessive access.

### 11.5 Relationship to Other Models

AD groups are RBAC in practice, but modern environments add ABAC conditions through claims and policies. [[23-Hybrid-RBAC-ABAC]] explains the hybrid. [[13-Attribute-Based-Access-Control]] explains ABAC. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why AD is a product, groups are a mechanism, and RBAC is a model. The governance discipline decides which role should exist; AD implements it.

## 12. Detailed Design Practice

### 12.1 Naming Conventions

A group name should encode the function and scope without listing people. A synthetic example is `Lab-ExpenseApprovers-Global`. Avoid names that include individual usernames or temporary project codes that will outlive the project. [[09-Role-Engineering]] explains the discipline. A consistent naming convention makes automation and review possible, because a reviewer can infer intent from the name.

### 12.2 Membership Sources

Membership should come from a documented source such as a joiner workflow, a role assignment request, or a rule based on department. [[28-Access-Request-and-Approval-Workflows]] explains the workflow. Direct manual additions bypass the source and create drift. [[22-Reconciliation-and-Orphaned-Accounts]] explains how to detect drift. A mature program treats group membership as data produced by a process, not as an ad hoc list.

### 12.3 Privileged Group Controls

Privileged groups need stricter controls than ordinary role groups. Membership requires approval, is time-bounded where possible, and is reviewed more frequently. [[44-Domain-Administrator-Security]] covers domain administrators. [[40-Temporary-Privileged-Access]] covers temporary grants. [[05-Just-in-Time-Access]] covers just-in-time access. [[12-AD-and-PAM]] explains how PAM can control the use of these accounts.

### 12.4 Cross-Domain Membership

A multi-domain forest complicates group design. Global groups cannot contain users from other domains, and universal groups require global catalog replication. [[03-Domain-Tree-and-Forest]] explains the structure. [[15-Naming-Contexts]] explains partitions. [[13-Replication]] explains replication. A design that ignores these rules fails when access is needed across domains. Testing in a lab with two domains is the best way to learn the behavior.

### 12.5 Final Integration View

AD and RBAC are tightly coupled in Windows environments. AD supplies the directory objects, scopes, tokens, and security descriptors. RBAC supplies the abstract mapping from users to roles to permissions. [[13-AD-and-RBAC]] returns to the pair from the integration index. [[08-Authorization-and-RBAC-ABAC]] places RBAC among authorization models. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the category boundaries.

### 12.6 Effective Rights Analysis

Membership alone does not tell a reviewer what a user can do. Effective rights require combining group membership, security descriptors, and any deny entries. [[07-Access-Control-Lists-and-Security-Descriptors]] explains the structure. [[24-Insecure-Default-Permissions]] explains why defaults matter. A lab can compute effective rights for a synthetic user on a synthetic share and compare the result to the documented role. A mismatch is a finding. [[30-Authorization-Testing]] covers testing methods.

### 12.7 Dynamic Access and Claims

Modern Windows environments can add claims to tokens and use conditional expressions in access control entries. [[18-Attribute-Sources]] explains attribute sources. [[14-Action-and-Environment-Attributes]] explains context attributes. This is a hybrid of RBAC and ABAC, where the group provides the role and a claim adds a condition. [[23-Hybrid-RBAC-ABAC]] explains the pattern. A design that relies on claims must ensure that claims are issued by a trusted authority and are fresh.

### 12.8 Role Lifecycle

A role has a lifecycle just like an account. It is proposed, approved, implemented as a group, assigned to users, reviewed, and eventually retired. [[11-Role-Lifecycle-and-Certification]] covers the lifecycle. [[27-Entitlement-Management]] covers entitlements. A group that no longer has members or rights should be removed. [[22-Reconciliation-and-Orphaned-Accounts]] covers detection. An unmanaged group is a future finding.

### 12.9 Interaction with Group Policy

Group Policy applies settings to users and computers based on organizational units and security filtering. [[39-Group-Policy-Fundamentals]], [[40-GPO-Processing]], and [[41-GPO-Inheritance-and-Filtering]] explain the mechanics. Security filtering uses group membership to decide which systems receive a policy. [[43-Group-Policy-Troubleshooting]] covers problems. A group used for security filtering is effectively a role that controls configuration, not just data access. It deserves the same review attention as a resource group.

### 12.10 Governance Summary

AD group design is a governance problem implemented with directory objects. [[24-Identity-Governance-and-Administration]] explains governance. [[26-Separation-of-Duties-and-Least-Privilege]] explains the goal. [[25-Access-Review-and-Certification]] explains certification. [[13-AD-and-RBAC]] returns to the pair. A program that treats groups as entitlements with owners, purposes, and review dates will stay healthy. A program that treats them as convenient buckets will drift within a year.

## 13. Self-Check Questions and Answers

1. How does an AD group correspond to an RBAC role? It collects users and receives rights on objects, which is the role-to-permission mapping. [[06-Core-RBAC-Model]]
2. What does AGDLP stand for? Accounts into Global groups, into Domain Local groups, with Permissions granted to the domain local group. [[26-Role-Permission-Mapping]]
3. When does a group change take effect for an open session? Usually at the next logon, because group identifiers are placed in the token at logon. [[30-PAC]]
4. Why is nesting useful and dangerous? It reduces direct memberships but makes effective membership hard to compute. [[07-Hierarchical-RBAC]]
5. What must a certification report show besides membership? The rights the group grants, so reviewers can judge whether access is appropriate. [[25-Access-Review-and-Certification]]
6. How do privileged groups differ? They need approval, tiering, time bounds, and more frequent review. [[44-Domain-Administrator-Security]]
7. Why should rights be granted to groups instead of users? It makes access explainable and revocable through membership change. [[07-Access-Control-Lists-and-Security-Descriptors]]
8. What is group explosion? Uncontrolled growth of groups for individual exceptions, which makes the model unmanageable. [[10-Role-Mining-and-Explosion]]
9. How does group policy use groups? Security filtering uses group membership to decide which systems receive a policy. [[41-GPO-Inheritance-and-Filtering]]
10. What is effective membership? The complete set of groups a user belongs to after all nesting is expanded. [[02-User-Role-Permission]]
11. How do AD groups feed federation? Group membership can be released as claims by an identity provider. [[18-Attribute-Statements]]
12. What is a hybrid role model? Group membership provides a baseline and attributes add conditions such as department or region. [[23-Hybrid-RBAC-ABAC]]
13. Why should a group have an owner and a purpose? Without them it becomes an orphaned entitlement that nobody can certify. [[27-Entitlement-Management]]

## 14. Additional Design Considerations

### 14.1 Mapping Groups to Permissions in Practice

A group is useful only when the permissions it grants are understood. [[26-Role-Permission-Mapping]] describes the mapping, and [[07-Access-Control-Lists-and-Security-Descriptors]] explains where the rights are stored. A reviewer who sees a group name but not its rights cannot certify it. A practical report lists each group, its members including nested members, the resources where it appears in access control lists, and the rights granted. [[25-Access-Review-and-Certification]] covers certification, and [[29-Identity-Audit-Trails]] covers the evidence. A group with no entries in any access control list is unused and should be removed. [[22-Reconciliation-and-Orphaned-Accounts]] covers cleanup.

### 14.2 Nesting Depth Limits

Nesting is valuable because it mirrors organizational structure. [[07-Hierarchical-RBAC]] explains the benefit. It becomes dangerous when a reviewer cannot compute effective membership without a script. [[10-Role-Mining-and-Explosion]] explains the cost. A reasonable lab rule is to cap nesting depth and require a tool to display effective membership. [[02-User-Role-Permission]] gives a simple model. [[30-Python-Policy-Evaluator]] shows evaluation code that can be adapted. [[31-Authorization-Unit-Tests]] covers tests for the computation. A membership calculation that is wrong grants or denies access incorrectly, so it deserves a test like any other security logic.

### 14.3 Privileged Group Exceptions

Privileged groups cannot follow an ordinary role process. [[44-Domain-Administrator-Security]] covers the domain groups. [[05-Just-in-Time-Access]] covers time-bounded grants. [[40-Temporary-Privileged-Access]] covers implementation. [[12-AD-and-PAM]] explains how PAM controls use. [[14-PAM-and-MFA]] explains checkout factors. [[45-Tiered-Administration]] limits where credentials can be used. [[49-AdminSDHolder-and-Security-Descriptors]] protects key objects. [[48-Delegation-Models]] explains delegated management. [[03-Shared-and-Break-Glass-Accounts]] covers emergency accounts. [[20-Emergency-Access]] covers the workflow. A design that applies normal membership rules to Domain Administrators misses these controls.

### 14.4 Cross-Domain Note

A multi-domain forest changes group behavior. [[03-Domain-Tree-and-Forest]] explains the structure. [[15-Naming-Contexts]] explains partitions. [[13-Replication]] explains replication. [[11-Trust-Relationships]] explains trust. [[14-Discovery-Engine]] covers inventory. [[11-AD-and-LDAP]] covers directory queries. [[10-AD-and-Kerberos]] covers ticket flow. [[10-Domain-Architecture]] gives the architecture. [[04-Organizational-Units]] explains OU structure. [[12-Sites-and-Subnets]] explains sites. [[39-Group-Policy-Fundamentals]] covers policy application. [[17-SSO-Protocol-Comparison]] compares SSO protocols. A lab with two domains reveals behaviors that a single-domain lab hides.

### 14.5 Final Synthesis

AD and RBAC are tightly connected but not identical. AD supplies groups, scopes, tokens, and security descriptors. RBAC supplies the abstract mapping from user to role to permission. [[06-Core-RBAC-Model]] explains the model. [[08-Authorization-and-RBAC-ABAC]] places it among models. [[22-Protocols-Architectures-Products-and-Disciplines]] explains that AD is a product and RBAC is a model. [[13-AD-and-RBAC]] returns to the pair. [[20-Master-IAM-Architecture]] shows the map. [[21-End-to-End-Identity-Flow]] shows the sequence. A learner who understands both can design groups that reviewers can certify and applications can enforce.

## References

- [NIST RBAC Standard](https://csrc.nist.gov/projects/role-based-access-control) — NIST. Accessed 2026-11-27.
- [Microsoft Learn: Active Directory groups](https://learn.microsoft.com/windows-server/identity/ad-ds/manage/understand-security-groups) — Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: Access control lists](https://learn.microsoft.com/windows-server/identity/ad-ds/manage/access-control) — Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: Group scopes](https://learn.microsoft.com/windows-server/identity/ad-ds/manage/understand-security-group-scopes) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
