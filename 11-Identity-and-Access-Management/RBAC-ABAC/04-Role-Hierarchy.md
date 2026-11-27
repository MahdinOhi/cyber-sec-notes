---
title: Role Hierarchy
module: Identity and Access Management
category: RBAC Fundamentals
difficulty: Intermediate
tags:
  - identity-and-access-management
  - role-based-access-control
  - role-hierarchy
  - inheritance
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/projects/role-based-access-control
  - https://csrc.nist.gov/pubs/sp/800/53/r5/final
---

# Role Hierarchy

> [!info]+ Key idea
>
> A role hierarchy lets a senior role inherit the permissions of a junior role. The administrator defines each permission once at the lowest appropriate level, and senior roles gain it automatically. This reduces duplication, but it also means that a single bad permission can spread to many roles.

> [!warning]+ Inheritance is transitive
> >
> If role A inherits role B, and role B inherits role C, then A also holds the permissions of C. Always compute the full closure before judging what a role can do.

## Introduction

In a flat RBAC model, every role carries its own list of permissions. A `Senior Accountant` role and a `Junior Accountant` role both need the ability to read the ledger. In a flat model that permission is written twice. If the finance team later decides that reading the ledger should also include a new object, both roles must be updated. Miss one and the two roles silently diverge.

A role hierarchy removes the duplication. The administrator places the read-ledger permission on the `Junior Accountant` role and declares that `Senior Accountant` inherits from it. The senior role now holds the permission through inheritance. A change to the junior role flows upward automatically. The hierarchy mirrors the structure of authority that already exists in most organizations, which makes it intuitive for role owners.

Hierarchies also reduce the number of assignments. A user assigned to a senior role does not need a separate assignment to the junior role. The senior role already includes everything the junior role can do. This simplifies provisioning and removes one source of error.

The benefit comes with a cost. Inheritance is transitive and often hard to visualise in a large catalog. A permission placed near the bottom of a deep tree can reach dozens of roles. An administrator who edits a low-level role may not know all the roles affected. For this reason, hierarchies need good tooling, documented ownership, and regular review of the effective permission sets rather than the local ones.

## Direction of Inheritance

RBAC literature uses the terms upward and downward inheritance, and the wording is easy to confuse. The safest approach is to avoid the terms in conversation and draw the graph instead.

In the common convention, a senior role inherits the permissions of a junior role. Draw an arrow from the senior role to the junior role and label it "inherits from". Permission flow follows the arrow in the opposite direction, from junior to senior. This matches the everyday idea that a manager can do everything a team member can do, plus more.

The opposite convention places permissions at the top and pushes them down. That model is useful for classifying data by sensitivity, where a high-clearance role is not automatically granted to everyone below it. It is less common in business applications. Mixing the two conventions in one catalog creates dangerous confusion. Choose one and document it in the role design standard.

The formal RBAC model calls the inheritance relation a partial order. A partial order has three properties. It is reflexive, meaning a role inherits from itself in the mathematical sense. It is antisymmetric, meaning two distinct roles cannot each inherit from the other. It is transitive, meaning inheritance flows through intermediate roles. Antisymmetry prevents cycles. A cycle such as A inherits from B and B inherits from A is meaningless and usually indicates a design error. An implementation should reject cycles at write time.

## Trees and Directed Acyclic Graphs

The simplest hierarchy is a tree. Each role has at most one parent, and there is a single root. Trees are easy to draw and easy to reason about. They work well when an organization has a clean reporting structure.

Most real organizations need a directed acyclic graph, often shortened to DAG. In a DAG a role may inherit from several other roles. A `Regional Manager` role might inherit from `Budget Reader` and from `Case Approver`, combining two independent permission sets. A DAG allows this without duplicating permissions.

The price of a DAG is ambiguity. Two paths may lead to the same permission, so a reviewer cannot assume that a permission reached a role through only one route. When a permission is removed from a shared ancestor, several branches change at once. Tooling should highlight all paths from a permission to the roles that receive it.

The diagram below shows a small DAG with four roles. The arrows point from the inheriting role to the source role.

```mermaid
flowchart TD
  M["Regional Manager"] --> B["Budget Reader"]
  M --> C["Case Approver"]
  B --> V["Viewer"]
  C --> V
  V --> P["Base Permission Set"]
```

Read the diagram from top to bottom. `Regional Manager` inherits from `Budget Reader` and `Case Approver`. Both of those inherit from `Viewer`, and `Viewer` inherits from a base permission set. The effective permissions of `Regional Manager` therefore include everything in the base set, plus the viewer permissions, plus the budget and approval permissions. Notice that two paths lead from `Regional Manager` to `Viewer`. This is the defining feature of a DAG and the reason that effective sets must be computed rather than read from a single parent link.

## Computing the Effective Permission Set

The effective permission set of a role is the union of its own permissions and the effective permissions of every role it inherits from. Because inheritance is transitive, the computation is a graph traversal. A depth-first walk with a visited set is sufficient. The visited set prevents infinite loops if a malformed configuration contains a cycle.

The Python example below computes the closure for a small catalog. It is a lab model. A production system would cache the result and invalidate the cache whenever the hierarchy changes.

```python
def inherited_roles(role_id, edges):
    seen = set()
    stack = [role_id]
    while stack:
        current = stack.pop()
        for parent in edges.get(current, []):
            if parent not in seen:
                seen.add(parent)
                stack.append(parent)
    return seen

def effective_permissions(role_id, edges, direct_permissions):
    roles = inherited_roles(role_id, edges) | {role_id}
    result = set()
    for rid in roles:
        result.update(direct_permissions.get(rid, set()))
    return result
```

The `edges` dictionary maps a role to the roles it inherits from. The `inherited_roles` function walks the graph and returns every ancestor. The `effective_permissions` function adds the role itself and unions all direct permission sets. The visited set makes the traversal safe even if the input contains a cycle, although a cycle should still be rejected by validation.

Illustrative configuration:

```python
edges = {
    "regional_manager": ["budget_reader", "case_approver"],
    "budget_reader": ["viewer"],
    "case_approver": ["viewer"],
    "viewer": ["base"],
}
direct = {
    "base": {"read:public"},
    "viewer": {"read:record"},
    "budget_reader": {"read:budget"},
    "case_approver": {"approve:case"},
    "regional_manager": {"sign:report"},
}
print(sorted(effective_permissions("regional_manager", edges, direct)))
```

The expected output format is a sorted list of five permission strings: `approve:case`, `approve:case` is not duplicated, `read:budget`, `read:public`, `read:record`, and `sign:report`. Sets remove duplicates, so a permission reached through two paths appears once. This output is illustrative and has not been executed here. The code is `NOT_TESTED`.

## Private Roles and Restricted Inheritance

Sometimes a role should not be inherited even though it sits low in a hierarchy. A classic example is a self-service role that lets a user reset their own password. A manager inherits the team member's ordinary permissions, but should not inherit the ability to reset the team member's password. RBAC standards allow a role to be marked as not inheritable for this reason.

A related concept is a private role. A private role can be assigned directly to a user but cannot be inherited by another role. This keeps an exception from spreading through the hierarchy. For example, a single analyst may need access to a legacy report. A private role grants that access to the analyst without giving it to everyone above the analyst in the hierarchy.

Implementation of restricted inheritance requires an extra flag on each inheritance edge or on each role. The traversal must respect that flag. A simple visited set is not enough. The code below shows the idea.

```python
def effective_with_private(role_id, edges, direct, private_roles):
    result = set(direct.get(role_id, set()))
    for parent in edges.get(role_id, []):
        if parent in private_roles:
            continue
        result |= effective_with_private(
            parent, edges, direct, private_roles)
    return result
```

This recursive version skips any parent that is marked private. In production, add a memoisation layer and a cycle guard. The important point is that inheritance must be explicit about what it does not carry. An administrator who assumes all permissions flow upward will otherwise grant access they did not intend.

## Security Analysis

A hierarchy is a force multiplier. A well-placed permission saves work. A badly placed permission spreads risk widely. The main security question for any hierarchy is: what is the blast radius of a change to this role?

Consider a permission that allows deletion of records. If it is placed on a base role inherited by everyone, every user can delete records. The mistake may look harmless in the role editor because the base role is described as containing only read permissions. Effective-set tooling is the only reliable defence. Before saving a change, show the list of roles and users whose effective permissions will change. Require confirmation for changes that affect more than an expected number of roles.

Hierarchies also interact with separation of duties. If two roles are declared mutually exclusive, a senior role that inherits both effectively violates the constraint for anyone assigned to the senior role. Constraint checking must therefore run on effective role sets, not only on directly assigned roles. This topic is developed in [[05-Constraints-and-Separation-of-Duties]].

Another risk is stale hierarchy data. A role may be removed from the graph while cached effective sets still include its permissions. Invalidate caches on hierarchy changes and log the change with the same care as a permission change.

The STRIDE view is useful here. Tampering with an edge changes access for an entire branch. Information disclosure follows from over-inheritance. Elevation of privilege occurs when an administrator assigns a senior role to gain inherited permissions without an explicit grant. Repudiation is reduced when hierarchy changes are logged. Denial of service is possible if a deep graph makes traversal slow; cache the closure.

## Common Mistakes

One common mistake is building a hierarchy that mirrors the organization chart exactly. Reporting lines are not permission boundaries. A team leader may manage people but not their payroll records. Model authority over resources, not authority over people.

A second mistake is creating very deep hierarchies. Depth makes the effective set hard to predict and traversal slower. A depth of three or four levels is usually enough. If a design needs ten levels, it probably needs better role naming rather than more inheritance.

A third mistake is placing a permission on a role merely because many users need it. If the users do not share a job function, create a functional role and assign it to them. Inheritance should express a real seniority or specialisation relationship.

A fourth mistake is allowing roles to inherit from roles in other tenants. A role in tenant A must never inherit permissions from a role in tenant B. Include the tenant in the edge key and validate it on write.

A fifth mistake is reviewing only direct permissions. Auditors must be shown the effective set. A review that lists only local grants will approve dangerous inheritance chains.

## Hierarchies and Role Explosion

Hierarchies are one of the main tools against role explosion. Without inheritance, each variation of a job needs a full copy of the permission list. With inheritance, a common base role holds the shared permissions and small specialised roles add only their differences. A dozen specialised roles can share one base instead of repeating fifty permissions each.

The tool can be misused. If every small difference produces a new inherited role, the catalog still explodes, only with shorter definitions. The number of roles may remain large even though each role is small. Combine hierarchy with careful role engineering: look for recurring patterns, merge near-duplicate roles, and use attributes for differences that are contextual rather than structural. [[09-Role-Engineering]] and [[10-Role-Mining-and-Explosion]] explain how.

## Why Hierarchies Matter in Practice

To understand the practical value of a hierarchy, imagine an organization with four job levels in its support function. Without inheritance, each level needs a complete permission list. The junior support engineer can read tickets, update tickets, and view customer details. The senior engineer needs all of those plus the ability to escalate a ticket. The team lead needs all of those plus the ability to reassign tickets. The support manager needs all of those plus the ability to view team performance reports. In a flat catalog, four roles each carry a long and mostly identical permission list. Every change to ticket handling must be made four times, and a missed change means that one level behaves differently from the others.

With a hierarchy, the base permission set is defined once on a role that represents the common job. Each higher role adds only its distinctive permission. The team lead role contains one new permission rather than a complete copy. Changes to the base flow upward automatically, so all four levels stay consistent without repeated edits. The catalog is smaller, the review is shorter, and the chance of divergence is much lower.

The same logic applies across functional boundaries. A finance analyst and a finance manager share many read permissions but differ in approval power. A health records clerk and a health records supervisor share access to the record system but differ in the ability to amend a record. In each case, inheritance expresses a genuine relationship: the senior role is a superset of the junior role. When that relationship does not hold, inheritance should not be used. A sales manager does not automatically inherit the technical permissions of a systems administrator, and a model that implies otherwise is wrong.

Hierarchies also help with onboarding. When a person is promoted, the administrator changes one assignment from a junior role to a senior role. Because the senior role already includes the junior permissions, nothing is lost and the new authority is gained immediately. When a person moves to a different department, the old role is removed and the new role assigned. The hierarchy does not blur the boundary between departments because roles in different branches do not inherit from each other unless explicitly designed to do so.

## Designing a Hierarchy Step by Step

A good hierarchy is designed, not grown by accident. The following sequence works well in practice and is accessible to administrators who are new to the model.

1. Inventory the job functions that need access. Write each one as a short sentence describing what the person does, not as a list of application screens.
2. Identify the permissions that are common to several functions. These become candidates for base roles. A permission used by almost every role may belong in a shared foundation role, but check carefully that it is truly universal.
3. Group the functions into families. A family is a set of roles where a genuine seniority or specialisation relationship exists. Support, finance, and clinical access are typical families.
4. Within each family, order the roles from general to specific. The most general role holds the shared permissions. Specific roles inherit from it and add their own.
5. Draw the resulting graph and look for roles with more than one parent. Each multi-parent role should be justified in writing, because it is where unexpected permission combinations arise.
6. Mark permissions that must not be inherited. Self-service actions and personal data access are common examples.
7. Compute the effective permission set of every role and compare it with what the role owner expects. Differences reveal design errors before deployment.
8. Record the owner of each role and the reason for each inheritance edge. An undocumented edge will be removed by someone who does not understand it.

This process produces a hierarchy that can be explained to an auditor in a few sentences. If the explanation becomes long, the hierarchy is too complex. Complexity is not a sign of thoroughness in authorization design. It is a source of mistakes.

## Inheritance and Delegation

Inheritance and delegation are different mechanisms that are often confused. Inheritance is a structural property of roles. It says that one role includes the permissions of another role all the time, for everyone who holds it. Delegation is an act by which a person grants a role or permission to another person, usually for a limited time.

A manager may delegate the `Approver` role to a colleague during a holiday. That delegation creates a user-role assignment. It does not change the hierarchy. The colleague gains the effective permissions of the `Approver` role, including everything that role inherits. When the delegation expires, the assignment is removed and the access disappears.

Confusion arises when teams try to use inheritance to implement delegation. They create a role called `Acting Manager` that inherits from `Manager`, then assign it temporarily. This works mechanically but creates a permanent role for a temporary need. The role remains in the catalog after the event and may be reused incorrectly. A time-bounded assignment to the existing `Manager` role is simpler and safer, provided the system supports expiry.

The two mechanisms can be combined deliberately. A restricted delegation policy may allow a team lead to assign only roles at or below their own level in the hierarchy. The hierarchy then defines the boundary of the delegated authority. This pattern scales well because it uses the structure to express what a delegate may grant. It still requires logging and expiry, because delegation remains an administrative act.

## Reviewing a Hierarchy

A hierarchy review differs from a normal access review. The reviewer does not look at individual users first. The reviewer looks at the structure and asks whether each inheritance edge is still justified.

Start with the base roles. These have the widest reach because many roles inherit from them. A permission that should be removed usually sits here. Removing it from a base role affects an entire branch, which is efficient when the removal is correct and dangerous when it is not. Show the list of affected roles before making the change.

Next, inspect multi-parent roles. These are the places where independent permission sets meet. A role that inherits from both a finance role and an operations role may unintentionally combine duties that should be separated. Compare the effective set with the separation of duties policy.

Then examine private roles and non-inheritable permissions. Confirm that they still need to be excluded. A restriction that was added for a temporary regulation may no longer be necessary, or a new regulation may require another restriction.

Finally, sample users. Pick a few users at different levels and compute their effective permissions from the graph. Show the result to their managers and ask whether it matches reality. This step catches structural errors that look reasonable on paper.

Record the outcome of the review with the graph version. If a later incident raises questions about who had access, the team can reconstruct the hierarchy as it stood at the time. Without versioned graph data, that reconstruction is guesswork.

## Closing Note

A hierarchy is a promise that senior roles contain everything their juniors can do. Keep that promise only where it is true. Where a senior role should not inherit a particular permission, use a private role or a restricted edge rather than relying on convention. A hierarchy that is slightly smaller but easy to explain is safer than a large one that nobody fully understands.

## Summary

> [!important]+ Key points to remember
> >
> A hierarchy lets senior roles inherit junior permissions by transitive closure. Draw the graph and compute effective permission sets before making changes. Use private roles to stop unwanted inheritance. Check constraints against effective roles. Keep the graph shallow and tenant-scoped.

## Related Notes

- [[01-RBAC-Fundamentals]] — the base model without hierarchy.
- [[07-Hierarchical-RBAC]] — the formal architecture view of hierarchies.
- [[05-Constraints-and-Separation-of-Duties]] — constraints on inherited roles.
- [[10-Role-Mining-and-Explosion]] — using hierarchy to control role count.
- [[26-Role-Permission-Mapping]] — mapping permissions into roles.

## Audit Trail Requirements for Hierarchies

A hierarchy change is a change to authorization state, and every change must be attributable. Record the actor, the timestamp, the edge or permission affected, the reason, and the before and after effective sets. The before and after comparison is what makes the record useful to an auditor. A log that says only that an edge was added leaves the reviewer to reconstruct the consequences.

Version the graph and include the version in decision logs. A decision made last quarter may have been based on a graph that no longer exists. Without a version identifier, an investigator computes today's closure and reaches a wrong conclusion. Snapshots are small and inexpensive, so there is no good reason to omit them.

## Practical Advice for Reviewers

When reviewing a hierarchy, start at the base roles because they have the widest reach. A permission that should be removed almost always sits near the bottom. Show the list of roles and users affected by its removal before acting. Next inspect roles with several parents, because they are where independent permission sets meet. A role that inherits from both finance and operations may combine duties that should be separated.

Then check the non-inheritable flags. A restriction that was added for a past regulation may no longer apply, or a new regulation may require another one. Finally sample users at different levels and ask their managers whether the computed effective set matches reality. This last step catches structural errors that a graph-only review misses.

## Closing Perspective

A hierarchy is a promise that senior roles contain everything juniors can do. Keep the promise only where it is true. Where a senior role should not inherit a permission, use a private role or a restricted edge rather than relying on convention. A hierarchy that is slightly smaller but easy to explain is safer than a large one that nobody fully understands.

## References

- [NIST Role Based Access Control project](https://csrc.nist.gov/projects/role-based-access-control) — NIST. Archived project; updated 4 March 2026. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020, errata 10 December 2020. Accessed 2026-11-27.
- [SP 800-162, Guide to Attribute Based Access Control (ABAC) Definition and Considerations](https://csrc.nist.gov/pubs/sp/800/162/upd2/final) — NIST. January 2014, updated 2 August 2019. Accessed 2026-11-27.
- [XACML Version 3.0 Core Specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS Standard. 22 January 2013. Accessed 2026-11-27.
- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. 2021. Accessed 2026-11-27.
