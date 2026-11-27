---
title: Role Inheritance Lab
module: Identity and Access Management
category: RBAC and ABAC Labs
difficulty: Intermediate
tags:
  - identity-and-access-management
  - lab
  - role-hierarchy
  - python
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/projects/role-based-access-control
  - https://csrc.nist.gov/pubs/sp/800/53/r5/final
---

# Role Inheritance Lab

> [!info]+ Key idea
>
> This lab builds a role hierarchy, computes the transitive closure of inherited roles, and compares direct permissions with effective permissions. It shows how a permission placed on a base role reaches every role above it and how a non-inheritable edge stops that flow.

> [!warning]+ Authorized practice
> >
> Use only synthetic identities and a local Python file. Do not modify any production role catalog while learning these concepts.

## Lab Title

Role Inheritance Lab — computing effective permissions in a general RBAC hierarchy.

## Objective

By the end of this lab you can represent a role hierarchy as a directed acyclic graph, compute the inherited role closure with a visited set, calculate effective permissions, apply a non-inheritable edge, and explain why a reviewer must inspect effective sets rather than local definitions.

## Difficulty

Intermediate. You should understand basic Python sets and dictionaries. Familiarity with [[04-Role-Hierarchy]] is helpful.

## Estimated Duration

75 to 100 minutes.

## Prerequisites

- Completion of [[04-Role-Hierarchy]] and [[07-Hierarchical-RBAC]].
- Python 3.10 or later.
- A local working directory.

## Environment

Create a directory named `iam-inheritance-lab`. The lab uses only the Python standard library. All roles and permissions are synthetic strings. No database or server is required.

## Required Tools

- Python 3.10 or later.
- A text editor.
- A terminal.

## Setup Instructions

Create the directory and confirm Python is available.

```bash
mkdir iam-inheritance-lab
cd iam-inheritance-lab
python --version
```

Create a file named `hierarchy.py`. You will add the functions in the Commands and Code section.

## Test Identities

The lab uses one synthetic user and six synthetic roles.

| Identifier | Meaning |
|---|---|
| u-7001 | Synthetic user for the lab |
| base | Foundation permissions |
| employee | Ordinary staff role |
| reviewer | Review duty |
| team_lead | Team leadership duty |
| manager | Management duty |
| director | Senior duty |

## Step-by-Step Procedure

1. Define the hierarchy edges as a dictionary from a role to the roles it inherits from.
2. Define direct permissions for each role.
3. Implement a closure function with a visited set.
4. Implement an effective permission function that unions direct permissions across the closure.
5. Compute and print the effective permissions of each role.
6. Mark the employee role as non-inheritable on the edge from reviewer and observe the change.
7. Show that two paths reach the same role but the permission appears once.
8. Add a deliberate cycle and confirm the visited set prevents an infinite loop.
9. Explain the blast radius of adding a permission to the base role.
10. Complete the verification checklist.

## Commands and Code

Part one defines the data. The graph has two paths to the employee role, which makes it a directed acyclic graph rather than a tree.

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
```

Part two computes the closure. The visited set makes the walk safe when two paths reach the same role.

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
    return seen | {role_id}

def effective_permissions(role_id, edges, direct, non_inheritable=None):
    roles = inherited_closure(role_id, edges, non_inheritable)
    result = set()
    for rid in roles:
        result.update(direct.get(rid, set()))
    return result
```

Part three prints effective sets for every role.

```python
for role in sorted(direct):
    perms = effective_permissions(role, edges, direct)
    print(role, sorted(perms))
```

Part four demonstrates restricted inheritance. The employee role is marked non-inheritable, so the reviewer and team lead paths stop there.

```python
restricted = effective_permissions(
    "manager", edges, direct, {"employee"})
print("manager restricted:", sorted(restricted))
full = effective_permissions("manager", edges, direct)
print("manager full:", sorted(full))
```

Part five demonstrates cycle safety. This is a deliberate malformed configuration. The closure function returns without looping forever.

```python
cyclic = dict(edges)
cyclic["base"] = ["director"]
print("cycle safe:", sorted(inherited_closure(
    "employee", cyclic))[:3])
```

## Expected Results

The printed effective sets have the following shape. Values are illustrative because they depend on the exact data inserted.

- `base` shows read public.
- `employee` shows read public, read record, and update record.
- `reviewer` and `team_lead` each include the employee permissions plus their own.
- `manager` includes everything from both branches plus approve leave.
- `director` includes all six permission strings, each appearing once.
- The restricted manager set does not include read record or update record.
- The full manager set does include them.
- The cyclic case prints a short list rather than hanging.

## Technical Explanation

The hierarchy is a partial order. In this lab the arrows point from an inheriting role to the role it inherits from. Permissions flow in the opposite direction, from the base role up to the director. Because inheritance is transitive, the director receives permissions from every role in the graph.

The closure function uses a stack and a visited set. The visited set serves two purposes. It removes duplicate paths, so a permission reached through both the team lead and the reviewer branch appears once in the result. It also prevents an infinite loop if the configuration contains a cycle. A production system should still reject cycles at write time rather than relying on this guard.

The non-inheritable set demonstrates restricted inheritance. When a role is marked non-inheritable, the walk does not cross that edge. The manager then loses the employee permissions that would otherwise arrive through two paths. This is how a design prevents personal or self-service permissions from spreading to senior roles.

The restricted output is smaller than the full output. That difference is the security control. A reviewer who looks only at direct permissions on the manager role would see only approve leave and would miss the inherited permissions entirely. This is why effective sets are the correct review artifact.

## Verification

Confirm the following.

- The script completes without hanging.
- The director set contains six distinct permission strings.
- Read record appears once in the director set even though it is reached through two paths.
- The restricted manager set lacks the employee permissions.
- The full manager set includes them.
- The cyclic configuration does not cause an infinite loop.
- All data used is synthetic.

## Troubleshooting

If a role has fewer permissions than expected, check the direction of the edges. If a permission appears twice, the code is using a list rather than a set. If the script hangs, the visited set is missing. If the non-inheritable case shows no change, check that the flag is passed into both functions and that the role name matches exactly.

## Security Considerations

A hierarchy is a force multiplier. A permission placed on the base role reaches every role in the graph. Before making a change, compute the effective sets before and after and compare them. Validate the graph on write and reject cycles. Include the tenant in edges in a multi-tenant system. Constraints must be evaluated against effective roles, because a senior role may inherit a conflicting permission.

## Cleanup

Delete the working directory after the lab.

```bash
cd ..
Remove-Item -Recurse -Force iam-inheritance-lab
```

## Review Questions

1. Why does the closure function need a visited set?
2. What is the difference between a tree and a directed acyclic graph in this lab?
3. Which role has the largest effective permission set, and why?
4. What changes when the employee role is marked non-inheritable?
5. Why must constraints be checked against effective roles?
6. What control should reject a cycle at write time?

### Extended Observation

Add a new permission to the base role and print the effective sets of every role again. Count how many roles gain the permission. This count is the blast radius of a low-level change. Record it in your notes. A permission that reaches every role should be reviewed with extra care, because a mistake in its definition affects the entire catalog.

Now add a private role that is assigned directly but never inherited. Give it a permission that should not reach managers. Confirm that the manager's effective set excludes it even though the private role sits below the manager in the graph. This exercise demonstrates how restricted inheritance protects self-service and personal data actions.

### Discussion Points

Consider the two paths from manager to employee. If a reviewer follows only one path, they may conclude that a permission has one source. The closure computation is the only reliable answer. In a larger graph there may be a dozen paths, and a permission may appear to come from nowhere. Tooling that highlights all paths is worth the effort.

Consider also what would happen if the graph were deep and recomputed on every request. Caching helps, but invalidation on structural change is essential. A cached closure computed before an edge was added will grant too little access. A cached closure computed after an edge was removed will grant too much. The second case is a security defect. Record a version identifier with each cached closure and discard it when the graph version changes.

### Further Practice

Add a constraint table with an exclusion pair such as reviewer and team_lead. Check the exclusion against the effective role set rather than the directly assigned roles. A manager reaches both through inheritance, so the constraint should fire. This connects the hierarchy lab to the constraints developed in other notes.

Write a small impact report function that takes a proposed edge and returns the users whose effective permissions would change. Run it for an edge from manager to reviewer. The report lists the manager role, the users assigned to it, and the permissions gained. This is the artifact a reviewer should see before a hierarchy change is approved.


### Final Reflection

The closure function is the heart of hierarchical RBAC. Everything else depends on it: effective permissions, constraint checks, review reports, and audit reconstruction. A closure that ignores a non-inheritable flag grants too much. A closure that fails to remove a stale cache grants too much. Keep it simple, test it with multiple paths and with malformed graphs, and version its result.


### Extra Practice: Impact Reporting

Write a function that takes a proposed new edge and returns the users whose effective permission sets would change. Build it by computing closures before and after the edge and comparing the permission sets for every assigned user. Print a short report listing each affected user, the permissions gained or lost, and the role through which they hold them.

Run the report for an edge from director to auditor. The director should gain the audit permissions. Now mark the edge non-inheritable and confirm that the report shows no change. This is the practical impact analysis that should precede every hierarchy change in a real system.


### Extra Practice: Constraint Interaction

Create an exclusion pair between the reviewer and team_lead roles. Check the pair against the effective role set of the manager, which reaches both through inheritance. The constraint should fire. Then mark the edge from manager to team_lead as non-inheritable and confirm that the constraint no longer fires. This exercise shows that constraints must be evaluated after closure and that restricted inheritance changes the result.

Record the before and after effective sets in your notes. A reviewer who looks only at directly assigned roles would see a single manager role and conclude that no conflict exists. The closure computation is the only reliable answer. This is the central lesson of the lab.


### Final Reflection on Graph Changes

Every graph change should produce an impact report listing the roles and users whose effective permissions change. The report is computed by comparing closures before and after. A change that reaches a large number of users deserves a second approver. A change that produces no difference may be unnecessary. The report is the artifact that turns a structural edit into a reviewable decision.


### Additional Practice

Add a third path to the graph by making the director inherit directly from the employee role. Confirm that the closure still contains each role once and that the effective permission set is unchanged. This demonstrates that duplicate paths do not change the result when a set is used. Then remove the original path and observe that the result is still unchanged. The exercise shows why a reviewer must inspect the graph, not just the result.


### Additional Practice Note

Add a cycle involving three roles and run the closure function. Confirm that it terminates and returns a finite set. Then write a validation function that rejects the cycle at write time. The closure guard protects evaluation, but validation prevents the bad configuration from being stored in the first place. Both are needed in a real system.


### Final Lab Note

The closure function is the single most important piece of code in hierarchical RBAC. Compute it once, version it, and invalidate it when the graph changes. A stale closure after an edge removal grants too much access. A stale closure after an edge addition grants too little. Only the first case is a security defect, but both are confusing in review.


### Final Exercise

Write a short paragraph explaining why a reviewer must compute the effective permission set of every role before approving a hierarchy change. Use the two-path example from the lab as evidence. The explanation should mention that a permission may arrive through several paths and that a local view of a role shows only a fraction of what it grants.

Then describe how a non-inheritable edge changes the result. A role that is private to a user should not grant its permissions to senior roles, even though it sits below them in the graph. This is the practical reason for restricted inheritance.


### Additional Worked Example

Extend the graph with a fourth parent relationship. Add a role called `Compliance Officer` that inherits from both `Reviewer` and `Manager`. Compute the closure and confirm that the compliance officer reaches the employee and base roles through both branches. The effective permission set should include all permissions from both branches plus any local ones.

Now mark one of the two inheritance edges as non-inheritable. Recompute and record which permissions disappear. The result demonstrates that a single flag can change the authority of a role that sits far away in the graph. This is why the flag belongs in the graph data and why changes to it need the same impact report as any other structural edit.

Write a small function that checks for cycles before an edge is added. It should perform a depth-first walk from the proposed parent and reject the change if it reaches the source role. Run it on the valid graph and on a deliberately cyclic one. The valid case should be accepted and the cyclic case rejected. This is the write-time validation that complements the visited-set guard in the closure function.

## References

- [NIST Role Based Access Control project](https://csrc.nist.gov/projects/role-based-access-control) — NIST. Archived project; updated 4 March 2026. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020, errata 10 December 2020. Accessed 2026-11-27.
- [[07-Hierarchical-RBAC]] — the formal architecture behind this lab.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
- [OWASP Cheat Sheet Series: Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
