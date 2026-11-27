---
title: Hierarchical RBAC
module: Identity and Access Management
category: RBAC Architecture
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

# Hierarchical RBAC

> [!info]+ Key idea
>
> Hierarchical RBAC adds a partial order over roles so that a senior role can inherit the permissions of junior roles. The model distinguishes general hierarchies, which allow a directed acyclic graph, from restricted hierarchies, which allow only a tree. Inheritance must be computed as a transitive closure before any access decision.

> [!important]+ Standard view
> >
> The RBAC standard treats hierarchy as a component built on top of core RBAC. It defines role-role relations and adds functions for computing inherited users and inherited permissions.

## Introduction

Hierarchical RBAC is the component of the RBAC standard that introduces structure among roles. In core RBAC every role stands alone. A `Manager` role and a `Team Member` role each carry a full list of permissions, and the two lists overlap heavily. As an organization grows, this duplication becomes a maintenance burden. A change to a shared permission must be applied to every affected role, and any missed role behaves differently from the rest.

A hierarchy replaces duplication with relationships. The administrator places shared permissions on a lower role and declares that higher roles inherit from it. The effective permission set of a higher role is then the union of its own permissions and all permissions reached through the inheritance relation. Because the relation is transitive, a role inherits not only from its immediate parents but from every role above them in the chain.

This structure mirrors familiar organizational ideas. A supervisor can do everything a team member can do, plus additional tasks. A specialist can perform the general duties of the profession plus specific ones. When the hierarchy reflects a real relationship, it is easy to explain and easy to review. When it is used as a convenient way to copy permissions between unrelated jobs, it becomes a source of unintended access.

The security challenge is that inheritance is invisible at the point of use. A user assigned to a role may receive permissions that appear nowhere in that role's own definition. Reviewers who look only at local permissions will approve access they do not understand. Every review of a hierarchical system must work from computed effective sets, and every change to the graph must show the roles and users whose effective access will change.

## Formal Basis

The standard expresses a role hierarchy as a partial order, written as a relation that is reflexive, antisymmetric, and transitive. Reflexive means that a role relates to itself. Antisymmetric means that two different roles cannot each inherit from the other. Transitive means that if role A inherits from role B and role B inherits from role C, then A inherits from C. The combination of these properties makes the structure predictable and prevents cycles.

The formal model adds functions that compute inherited users and inherited permissions. The inherited users of a role are the users assigned to that role and to every role below it in the hierarchy. The inherited permissions of a role are the permissions assigned to that role and to every role above it. These two directions are easy to mix up, so it helps to state them in plain language: authority flows up from juniors to seniors, while membership flows down from seniors to juniors for the purpose of counting who is covered.

A conforming system must define which direction it uses and apply it consistently. Most business applications use the seniority convention: a senior role inherits the permissions of a junior role. The alternative convention places broad permissions at the top and restricts them from flowing downward. That convention is more common in systems that model data sensitivity levels than in ordinary business applications. Mixing the two in one catalog produces results that nobody can predict.

The hierarchy relation must be validated on every write. A cycle should be rejected immediately. A self-loop is harmless mathematically but confusing to administrators and should also be rejected. A role that inherits from a role in a different tenant must be rejected in a multi-tenant system, because it would cross the boundary between customers.

## General and Restricted Hierarchies

The standard distinguishes two forms of hierarchy. A general hierarchy allows a role to inherit from several other roles, producing a directed acyclic graph. A restricted hierarchy limits each role to at most one parent, producing a tree.

A tree is easier to manage. There is exactly one path between any two roles, so the origin of every inherited permission is unambiguous. A reviewer can follow a single chain upward from a role and list everything it receives. Trees work well when the organization has a clear hierarchy of job levels and permissions are tightly coupled to those levels.

A directed acyclic graph is more expressive. A role can combine two independent permission sets without duplicating either. A `Regional Coordinator` role may inherit from `Budget Reader` and from `Case Reviewer`, drawing authority from two separate families. This avoids creating a single giant role that mixes unrelated functions.

The cost of a graph is ambiguity. A permission may reach a role through several paths. Removing a permission from a shared ancestor affects every branch that uses it. A reviewer must compute the closure rather than follow one path. Tooling becomes more important as the graph grows. A system that supports graphs should be able to highlight all paths from a permission to the roles that receive it.

Choose the simplest structure that matches the real relationships. Many organizations begin with a tree and introduce a graph only when a role genuinely needs to combine two families. Starting with a graph because it seems more flexible usually produces a catalog that nobody can explain.

## Inheritance Semantics

Inheritance applies to permissions, not to assignments. When role A inherits from role B, a user assigned to A does not become assigned to B. Instead, the user's effective permission set includes the permissions assigned to B. This distinction matters for review reports, which should show both direct assignments and reached roles.

Inheritance is transitive, so the closure matters. A permission placed at the bottom of a long chain reaches every role above it. A permission placed near the top reaches only that role and its descendants in the seniority convention. Understanding where to place a permission is the main design skill in a hierarchy.

Some permissions should not be inherited. A self-service permission that lets a user change their own contact details should not flow to managers. A permission that allows a user to view their own payslip should not flow to supervisors. The standard allows a role to be marked as non-inheritable for this purpose. An implementation must honour that flag during closure computation.

Private roles are a related tool. A private role can be assigned directly to a user but cannot be inherited by another role. This keeps an exception local. If one analyst needs access to a legacy report, a private role grants it to that analyst without giving it to everyone above the analyst in the hierarchy.

## Structure Diagram

The diagram below shows a general hierarchy with five roles. Arrows point from an inheriting role to the role from which it inherits.

```mermaid
flowchart TD
  D["Director"] --> M["Manager"]
  M --> T["Team Lead"]
  T --> E["Employee"]
  M --> R["Reviewer"]
  R --> E
  E --> B["Base Access"]
```

Read the diagram from top to bottom. The director inherits from the manager. The manager inherits from both the team lead and the reviewer, so this is a graph rather than a tree. Both of those inherit from the employee role, and the employee role inherits from a base access role. Effective permissions flow upward along the arrows. A user assigned to the director role therefore receives the base access permissions, the employee permissions, the reviewer permissions, the team lead permissions, and the manager permissions.

Notice that two paths lead from the manager to the employee role: one through team lead and one through reviewer. A permission placed on the employee role reaches the manager twice, but the effective set contains it once because sets remove duplicates. This example shows why closure computation must use a visited set and why a reviewer cannot reason about a graph by following a single path.

## Computing the Closure

The effective permission set of a role is computed by walking the inheritance graph and unioning the permissions of every reached role. The walk must handle multiple paths and must not loop forever if the input contains a cycle.

```python
def inherited_closure(role_id, edges, non_inheritable=None):
    non_inheritable = non_inheritable or set()
    seen = set()
    stack = [role_id]
    while stack:
        current = stack.pop()
        for parent in edges.get(current, []):
            if parent in seen or parent in non_inheritable:
                continue
            seen.add(parent)
            stack.append(parent)
    return seen

def effective_permissions(role_id, edges, direct, non_inheritable=None):
    roles = inherited_closure(
        role_id, edges, non_inheritable) | {role_id}
    result = set()
    for rid in roles:
        result.update(direct.get(rid, set()))
    return result
```

The `edges` dictionary maps each role to the roles it inherits from. The closure function skips parents marked as non-inheritable, which implements the restricted-inheritance rule. The effective function adds the role itself and unions all direct permission sets. The visited set makes the walk safe even if the configuration is malformed.

Illustrative configuration:

```python
edges = {
    "director": ["manager"],
    "manager": ["team_lead", "reviewer"],
    "team_lead": ["employee"],
    "reviewer": ["employee"],
    "employee": ["base"],
}
direct = {
    "base": {"read:public"},
    "employee": {"read:record", "update:record"},
    "reviewer": {"read:audit"},
    "team_lead": {"assign:task"},
    "manager": {"approve:leave"},
    "director": {"sign:budget"},
}
print(sorted(effective_permissions("director", edges, direct)))
```

The expected output format is a sorted list of six distinct permission strings combining every entry in `direct`. This output is illustrative and has not been executed here. The code is `NOT_TESTED`.

Performance matters in large catalogs. Recomputing the closure on every request is wasteful. Compute closures when the graph changes, store them, and invalidate on edits. A background job can verify stored closures against a fresh computation and alert on differences. That check catches stale caches and incomplete invalidation.

## Activation in a Hierarchy

Activation still operates on assigned roles. A user assigned to the `Manager` role activates that role. The user does not separately activate the roles from which it inherits. The inheritance is applied when permissions are computed, so the active role set can remain small while the effective permission set is large.

This has a useful consequence. A system can log the role the user activated, which stays meaningful, while still evaluating the full inherited permission set. An audit record that says "user acted through the manager role" is clearer than one listing six inherited roles.

It also has a risk. A user may not know that an activated role carries an inherited permission. A manager who activates their normal role may have approval power inherited from a role far down the graph. Provide a view that shows the effective permissions of an active role so that users and reviewers understand what is live.

Dynamic separation of duties must be checked against effective permissions, not only role identifiers. Two roles may look unrelated while one inherits a permission that conflicts with the other. Compute closure first, then apply exclusion rules. This order of operations is important and is easy to get wrong.

## Security Analysis

Hierarchy introduces a multiplier effect on errors. A permission placed at the wrong level reaches many roles. A missing non-inheritable flag can expose personal data to managers. A cycle can make closure computation unpredictable. These are configuration errors, but their impact is identical to a deliberate privilege grant.

The main threats are the following. Tampering with an inheritance edge changes access for an entire branch, so edges need the same protection and logging as permissions. Information disclosure follows from over-inheritance, especially of personal or self-service data. Elevation of privilege occurs when a user is assigned a senior role purely to gain an inherited permission that was never deliberately granted. Denial of service can occur if closure computation is performed recursively on every request over a deep graph.

Mitigations are straightforward but must be applied consistently. Validate the graph on every write. Show the impact of each change before saving. Compute and cache closures. Enforce non-inheritable flags in the closure function, not in the user interface. Log edge changes with an actor and reason. Review effective sets rather than local definitions.

Residual risk remains because a hierarchy is a semantic model. Only a human can decide whether it is appropriate for a manager to inherit a particular permission. Tooling can show the consequence, but it cannot supply the business judgement.

## Review and Audit

A hierarchy review begins with the graph, not with users. Review each edge and ask what business relationship justifies it. An edge added for a temporary project should be removed when the project ends. An edge that no one can explain should be treated as a defect until proven otherwise.

Next review the placement of permissions. Permissions that apply to everyone belong on the base role. Permissions that apply to a specific job belong on that job's role. A permission that appears on many roles may indicate that it should be moved down the graph.

Then check effective sets against expectations. For each role, ask the role owner to confirm the effective permission list. Discrepancies reveal misunderstanding or misconfiguration. Record the agreed list as a baseline so that future changes are visible.

Finally sample users. Compute the effective permissions of a few users at different levels and compare them with what their managers believe. This step catches assignment errors that a graph review misses. Keep versioned copies of the graph and the baseline so that an incident responder can reconstruct the state at a past date.

## Common Mistakes

One common mistake is building a hierarchy that copies the organization chart. Reporting lines are not permission boundaries. A team leader manages people but may not manage their payroll data. Model authority over resources, not authority over people.

Another mistake is deep nesting. A chain of ten levels is hard to explain and slow to compute. Three or four levels is usually enough. If the model needs more depth, it probably needs clearer role definitions instead.

A third mistake is using inheritance for temporary needs. Creating an `Acting Manager` role that inherits from `Manager` leaves a permanent role for a temporary situation. Use a time-bounded assignment to the existing role instead.

A fourth mistake is reviewing local permissions. An auditor who sees only the permissions defined directly on a role will miss everything inherited. Always show the effective set.

A fifth mistake is allowing inheritance across tenants. Include the tenant in every edge and reject cross-tenant inheritance in validation.

## Practical Guidance

For teams new to hierarchical RBAC, a sensible sequence is to implement core RBAC correctly, add a shallow tree, introduce a graph only where two real families meet, and mark sensitive self-service permissions as non-inheritable from the start. Document each edge in one sentence. Keep a generated report of effective permissions and distribute it at review time.

This approach produces a hierarchy that can be explained in a meeting without a diagram tool. That is a useful test. If the design needs a long explanation, it will be misused.

## General and Restricted Hierarchies in Practice

The distinction between a general hierarchy and a restricted one is not only a matter of diagram shape. It changes how administrators reason about the catalog and how much tooling they need. A restricted hierarchy, which allows only one parent per role, gives every permission a single path to every role that receives it. When an administrator asks why a role has a permission, the answer can be found by following one chain upward. This makes investigations short and reviews predictable.

A general hierarchy allows several parents, so the same question may have several answers. That flexibility is useful when a role genuinely combines two families of authority. It is harmful when used as a convenient shortcut to avoid defining a new role properly. A team that creates multi-parent roles for every small variation will end up with a graph that behaves like a flat catalog of oversized roles, without the clarity that a good hierarchy should provide.

A sensible rule is to introduce a second parent only when the role's purpose explicitly mentions both source functions. A `Regional Coordinator` whose job includes budget review and case oversight qualifies. A `Senior Analyst` that simply needs a few extra permissions from another team does not. In the second case, define the extra permissions directly on the role or create a small shared base role.

Tooling requirements differ as well. A tree can be reviewed with a printed list. A graph needs a visual view and an impact report that shows every path affected by a change. If a team does not have such tooling, a restricted hierarchy is the safer choice.

## Impact Analysis Before Changes

Every change to a hierarchy should answer one question before it is applied: who will gain or lose access? The answer is computed by comparing the effective permission sets before and after the change. The comparison must include users, because a change to a role that nobody holds is harmless, while a change to a widely assigned role is not.

A practical impact report has three columns. The first lists roles whose effective permissions change. The second lists the users assigned to each of those roles, directly or through inheritance. The third lists the specific permissions added or removed. A reviewer can then judge whether the change matches the intended business outcome.

For large organizations, the report should be generated automatically and attached to the change record. A threshold can require a second approver when more than a set number of users are affected. That threshold turns a vague sense of risk into an explicit control.

The same analysis applies to removing a permission. Teams often focus on the gain side of a change and forget that removing a permission from a low-level role can break legitimate work in several branches. The impact report makes both directions visible.

## Summary

> [!important]+ Key points to remember
> >
> Hierarchical RBAC adds a partial order over roles. General hierarchies allow a graph; restricted hierarchies allow a tree. Compute the transitive closure with a visited set, honour non-inheritable roles, and evaluate constraints and decisions against effective permissions. Review the graph and cache computed closures safely.

## Related Notes

- [[04-Role-Hierarchy]] — a practical introduction to inheritance.
- [[06-Core-RBAC-Model]] — the base component of the standard.
- [[08-Constrained-RBAC]] — constraints applied to hierarchical roles.
- [[09-Role-Engineering]] — designing roles before adding hierarchy.
- [[10-Role-Mining-and-Explosion]] — hierarchy as a tool against role count.

## General and Restricted Hierarchies in Practice

The distinction between a general hierarchy and a restricted one is not only a matter of diagram shape. It changes how administrators reason about the catalog and how much tooling they need. A restricted hierarchy, which allows only one parent per role, gives every permission a single path to every role that receives it. When an administrator asks why a role has a permission, the answer can be found by following one chain upward. This makes investigations short and reviews predictable.

A general hierarchy allows several parents, so the same question may have several answers. That flexibility is useful when a role genuinely combines two families of authority. It is harmful when used as a convenient shortcut to avoid defining a new role properly. A team that creates multi-parent roles for every small variation will end up with a graph that behaves like a flat catalog of oversized roles, without the clarity that a good hierarchy should provide.

A sensible rule is to introduce a second parent only when the role's purpose explicitly mentions both source functions. A regional coordinator whose job includes budget review and case oversight qualifies. A senior analyst that simply needs a few extra permissions from another team does not. In the second case, define the extra permissions directly on the role or create a small shared base role.

## Impact Analysis Before Changes

Every change to a hierarchy should answer one question before it is applied: who will gain or lose access? The answer is computed by comparing the effective permission sets before and after the change. The comparison must include users, because a change to a role that nobody holds is harmless, while a change to a widely assigned role is not.

A practical impact report has three columns. The first lists roles whose effective permissions change. The second lists the users assigned to each of those roles, directly or through inheritance. The third lists the specific permissions added or removed. A reviewer can then judge whether the change matches the intended business outcome. For large organizations, generate the report automatically and attach it to the change record. A threshold can require a second approver when more than a set number of users are affected.

The same analysis applies to removing a permission. Teams often focus on the gain side of a change and forget that removing a permission from a low-level role can break legitimate work in several branches. The impact report makes both directions visible.

## References

- [NIST Role Based Access Control project](https://csrc.nist.gov/projects/role-based-access-control) — NIST. Archived project; updated 4 March 2026. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020, errata 10 December 2020. Accessed 2026-11-27.
- [SP 800-162, Guide to Attribute Based Access Control (ABAC) Definition and Considerations](https://csrc.nist.gov/pubs/sp/800/162/upd2/final) — NIST. January 2014, updated 2 August 2019. Accessed 2026-11-27.
- [XACML Version 3.0 Core Specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS Standard. 22 January 2013. Accessed 2026-11-27.
- [Role-Based Access Control Models](https://csrc.nist.gov/projects/role-based-access-control) — Sandhu, Coyne, Feinstein and Youman. IEEE Computer, February 1996. Accessed 2026-11-27.
