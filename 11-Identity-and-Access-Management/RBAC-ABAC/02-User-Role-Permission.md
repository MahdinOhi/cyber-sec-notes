---
title: User, Role and Permission
module: Identity and Access Management
category: RBAC Fundamentals
difficulty: Beginner
tags:
  - identity-and-access-management
  - role-based-access-control
  - permissions
  - authorization
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/projects/role-based-access-control
  - https://csrc.nist.gov/pubs/sp/800/53/r5/final
---

# User, Role and Permission

> [!info]+ Key idea
>
> In RBAC, a user is an identity, a role is a job function, and a permission is an approved operation on a resource. Users never hold permissions directly. They hold roles, and roles hold permissions. This single indirection is what makes RBAC manageable at scale.

> [!note]+ Scope
> >
> This note explains the three core sets and the two relations between them. The formal model is developed in [[06-Core-RBAC-Model]]. Hierarchies are added in [[04-Role-Hierarchy]].

## Introduction

The three nouns in the title of this note are the whole vocabulary of Role-Based Access Control. An engineer who understands exactly what each noun means, and exactly how the three connect, can read almost any RBAC design without confusion. An engineer who blurs them will build a system that looks like RBAC but behaves unpredictably.

Consider a simple example. A synthetic user named `alice.nurse` works as a nurse in a clinic. The clinic defines a role called `Nurse`. The role carries two permissions: read a patient record and add a nursing note. When Alice signs in, she activates the `Nurse` role. She can now read records and add notes. She cannot delete records, because no permission for deletion exists in her active role. The system never asks whether Alice personally is allowed to read a record. It asks whether the `Nurse` role carries that permission.

This example shows the two relations clearly. The user-role assignment links `alice.nurse` to `Nurse`. The permission-role assignment links `Nurse` to the two permissions. Neither relation touches the other directly. That separation is deliberate. It lets an administrator change what a nurse may do by editing one role, and the change applies to every nurse at once.

## The User Set

A user in RBAC is any identity that can request access. In most systems the user is a person represented by an account. The account has a stable identifier that does not change when the person changes their name. Using a stable identifier matters because role assignments survive name changes. A database row keyed on a display name would break when a person marries or changes a preferred name.

Service accounts are users too. A backup job that runs each night has an account, and that account can hold roles such as `Backup Operator`. Treating machine identities as users keeps the authorization model uniform. The same decision function then serves both people and services. The only difference is how each authenticates, which is a separate concern.

A user record usually carries a small amount of state: a unique identifier, a display name, an enabled or disabled flag, and perhaps an organizational unit. The enabled flag is useful because it allows instant suspension without deleting assignments. If an account is disabled and later re-enabled, its roles are still there. That behavior is desirable when a suspension is temporary, but dangerous when a person has left the organization. A formal leaver process must remove roles rather than only disable the account. `IAM-Fundamentals/21-Suspension-and-Deprovisioning.md` covers that process.

The user set should not contain groups. A group is a collection of identities, while a user is a single identity. Some directory products allow a group to be placed where a user is expected. That practice creates confusion because a role assignment to a group may grant access to many people at once, including people who were not intended. If a group must be used as a source of role assignment, the system should expand the group to individual users at provisioning time and record the resulting assignments explicitly.

## The Role Set

A role is a named collection of permissions that represents a job function. The name should describe the function, not a person and not a technology. `Accounts Payable Clerk` is a good role name. `Alice` is not. `AdminFinal_v2` is not. A good role name lets a reviewer understand the purpose without reading the permission list.

Roles differ from job titles in one important way. A job title describes a position in an organization chart. A role describes what a person may do in a system. One job title may require several roles across several systems. A regional manager may hold `Expense Approver` in the finance application, `Report Reader` in the analytics platform, and `Case Reviewer` in the case management system. Trying to force all of that into one role called `Regional Manager` produces either excessive access or constant exceptions.

Roles should be stable over time. If a role is renamed often, audit records that mention the old name become hard to interpret. A better approach is to keep the identifier stable and change the human-readable label. Audit logs should record the identifier so that a rename does not break history.

The number of roles in a healthy system is usually much smaller than the number of users. A rough pattern in small applications is a few dozen roles. Large enterprises may have hundreds. When the count reaches thousands, something has gone wrong. The likely cause is role explosion, discussed in [[10-Role-Mining-and-Explosion]].

## The Permission Set

A permission is an approval to perform an operation on an object. It is not a vague statement of trust. Every permission can be written as a short sentence with three parts: who is approved (implicitly the role), what action, and on what resource. Examples include "read the patient record", "approve the purchase order", and "restart the report service".

The operation part must be precise. Common operations are create, read, update, and delete, often abbreviated as CRUD. Many systems need more specific operations. Approve, reject, sign, export, and audit are operations that cannot be reduced to update without losing meaning. A role that can approve a payment is different from a role that can edit the payment amount. Keeping those operations separate supports separation of duties.

The object part must also be precise. An object may be a whole class of resources, such as all purchase orders, or a single instance, such as purchase order 4821. RBAC normally works at the class level. A role can read purchase orders, not one specific order. Instance-level conditions usually require attributes and belong to ABAC. This distinction is developed in [[13-Subject-and-Object-Attributes]].

Permissions should be written in a consistent vocabulary. If one role uses `view` and another uses `read` for the same action, the decision function must handle both or access becomes inconsistent. Consistency is easiest when permissions are generated from a controlled list of operations and object types rather than typed freely by administrators.

> [!warning]+ Avoid wildcard permissions
> >
> A permission such as "all operations on all objects" is tempting during development and dangerous in production. It collapses the meaning of the role and defeats least privilege. If an emergency role needs broad power, give it an expiry time and require approval.

## The Two Relations

The user-role assignment relation records which users hold which roles. The permission-role assignment relation records which permissions belong to which roles. Both relations are many-to-many. A user may hold several roles, and a role may be held by many users. A role may carry many permissions, and a permission may appear in several roles.

Many-to-many relationships are powerful but easy to misuse. Because a permission can appear in several roles, removing it from one role does not remove it from everyone. An administrator must check all roles that contain the permission. A good practice is to maintain a reverse index from permission to roles so that the impact of a change is visible before it is applied.

Because a user may hold several roles, the effective permission set is the union of the permissions of all assigned roles, and in many systems all active roles. A single broad role can therefore grant far more than intended if it is assigned carelessly. Reviewers should always compute the union, not inspect one role at a time.

The two relations can be stored in a relational database with join tables. The tables contain only identifiers. Human-readable names live in the user and role tables. This design makes renames safe and keeps audit records stable.

## Data Model Example

The structured data below shows a small synthetic configuration in JSON. It is not an executable policy. It illustrates the sets and relations in a form that is easy to read.

```json
{
  "users": [
    { "user_id": "u-1001", "display_name": "Alice Nurse" },
    { "user_id": "u-1002", "display_name": "Ben Cashier" }
  ],
  "roles": [
    { "role_id": "r-nurse", "label": "Nurse" },
    { "role_id": "r-cashier", "label": "Cashier" },
    { "role_id": "r-auditor", "label": "Read-only Auditor" }
  ],
  "permissions": [
    { "permission_id": "p-read-record", "operation": "read", "object": "patient_record" },
    { "permission_id": "p-add-note", "operation": "add", "object": "nursing_note" },
    { "permission_id": "p-read-ledger", "operation": "read", "object": "cash_ledger" },
    { "permission_id": "p-post-payment", "operation": "post", "object": "payment" }
  ],
  "user_role": [
    { "user_id": "u-1001", "role_id": "r-nurse" },
    { "user_id": "u-1002", "role_id": "r-cashier" }
  ],
  "permission_role": [
    { "role_id": "r-nurse", "permission_id": "p-read-record" },
    { "role_id": "r-nurse", "permission_id": "p-add-note" },
    { "role_id": "r-cashier", "permission_id": "p-read-ledger" },
    { "role_id": "r-cashier", "permission_id": "p-post-payment" },
    { "role_id": "r-auditor", "permission_id": "p-read-record" },
    { "role_id": "r-auditor", "permission_id": "p-read-ledger" }
  ]
}
```

The `Read-only Auditor` role has no user assigned in this sample. That is intentional. Roles may exist before anyone is assigned to them. An unassigned role is useful as a prepared template for future access, provided it is reviewed like any other role.

To see the effective access of Alice, start at `u-1001` in `user_role`, find `r-nurse`, then find the two permissions linked to `r-nurse` in `permission_role`. Alice can read patient records and add nursing notes. She cannot read the cash ledger, even though the auditor role can, because she does not hold that role.

## Mapping Decisions to Code

A decision function receives a user identifier, an operation, and an object. It resolves the user's roles, resolves the permissions of those roles, and compares. The Python example below is a lab model. It uses data structures already loaded from a trusted store.

```python
def effective_permissions(user_id, user_roles, permission_roles, permissions):
    role_ids = {link["role_id"] for link in user_roles
                if link["user_id"] == user_id}
    permission_ids = {link["permission_id"] for link in permission_roles
                      if link["role_id"] in role_ids}
    return [perm for perm in permissions
            if perm["permission_id"] in permission_ids]

def can(user_id, operation, object_name, config):
    for perm in effective_permissions(
            user_id, config["user_role"], config["permission_role"],
            config["permissions"]):
        if perm["operation"] == operation and perm["object"] == object_name:
            return True
    return False
```

The first function computes the union of permissions across all roles held by the user. Set comprehensions remove duplicates, which matters because the same permission may appear in several roles. The second function performs exact string comparison on the operation and object. Exact comparison is a security control. Loose matching, such as accepting a prefix, allows a request for `read_all` to satisfy a permission for `read`.

Illustrative execution with the JSON configuration above:

```python
allowed = can("u-1001", "read", "patient_record", config)
print(allowed)
denied = can("u-1001", "read", "cash_ledger", config)
print(denied)
```

The expected output format is two boolean lines: `True` then `False`. This output is illustrative and has not been executed here. The code is `NOT_TESTED`.

Error handling deserves attention in a real implementation. If a user identifier is not found, the function must return false, not raise an uncaught exception that a caller might treat as permit. If a role references a permission identifier that does not exist, the system should log a configuration error and ignore the broken link. Silently granting access for unknown identifiers is never acceptable.

## Relationship to Sessions

The relations described so far concern assigned roles. A running system also needs active roles. The user-role assignment says what a user may activate. The session says what the user has activated now. A decision function should evaluate active roles, not assigned roles, whenever the application supports role activation.

This distinction prevents a class of accidents. Suppose a user holds both `Cashier` and `Auditor` for a special project. If both roles are active all the time, the user's interface may display audit functions and the user may use them without intending to. If only `Cashier` is active by default, the audit functions stay hidden until the user deliberately activates the auditor role. That extra step creates a moment of reflection and produces a distinct audit event.

Constraints apply at two points. Static constraints are checked when roles are assigned. Dynamic constraints are checked when roles are activated. Static separation of duties prevents a user from holding both conflicting roles. Dynamic separation of duties allows the user to hold both but prohibits activating both in the same session. Both are examined in [[05-Constraints-and-Separation-of-Duties]].

## Security Analysis

The user-role and permission-role relations are high-value targets. An attacker who can insert a row into `user_role` can grant themselves any role. An attacker who can insert a row into `permission_role` can give a benign role a dangerous permission. These changes may not appear in the application audit log if only business actions are logged. Authorization administration must therefore be logged separately and reviewed frequently.

Integrity is more important than secrecy for these tables. Role names and permission names are not secret, but the assignment data must not be altered by unauthorized parties. Database permissions should restrict write access to a dedicated administrative service. Application code should not hold a database account that can modify assignment tables. This is a practical form of least privilege for the authorization system itself.

A second concern is consistency during updates. If an administrator removes a permission from a role while a request is being evaluated, the request may see either the old or the new state. Both outcomes are acceptable if the change is atomic, but a partial update can produce a window where inconsistent data grants access. Use transactions for multi-row changes and invalidate any cached permission map after a commit.

A third concern is data leakage through error messages. An endpoint that says "user does not have role X" reveals the role structure to an attacker. Return a generic denial to the client and write the detailed reason only to the server audit log.

## Common Mistakes

Beginners often assign a role to a user for a one-time task and forget to remove it. This is the seed of privilege creep. Use temporary assignments with an expiry field, and run a scheduled job that removes expired rows.

Another mistake is creating a permission for every button in the interface. Permissions should map to meaningful business operations, not to user interface elements. A permission called `can_click_export_button` is too narrow and too technical. A permission called `export financial report` describes a business action and can be reused.

A third mistake is storing role names rather than identifiers in assignment rows. Renaming a role then breaks every assignment. Use immutable identifiers and keep labels separate.

A fourth mistake is allowing a user to see all permissions of all roles in a production interface. That information helps an attacker plan privilege escalation. Role administrators need the view, but ordinary users do not.

## Classifying Roles

Not all roles carry the same risk. A useful design practice is to classify roles by the power they grant and the care required to assign them. A simple classification has three levels.

An operational role grants everyday permissions needed to do normal work. Examples include `Report Reader`, `Ticket Creator`, and `Expense Submitter`. These roles can usually be requested through a standard workflow with a manager's approval. They carry limited risk because their permissions are narrow and their misuse is visible in routine logs.

A privileged role grants power that can change the state of the system in a significant way. Examples include `Payment Approver`, `User Administrator`, and `Database Operator`. These roles require a stronger approval process, a shorter assignment duration, and more detailed logging. Many organizations require a second approver for a privileged role, and some require just-in-time activation that expires after a few hours.

An emergency role grants broad power for incident response. It should remain unassigned during normal operations. Access is granted only during a declared incident, with a hard expiry, and every action is recorded for later review. Emergency roles are sometimes called break-glass roles. They are covered in the Privileged Access Management module of this vault.

Classifying roles this way makes review meetings more productive. A reviewer can spend most of the time on privileged and emergency roles and sample the operational roles. Without classification, every role receives the same shallow review and dangerous grants may be missed.

## Assignment Lifecycle in Practice

A role assignment is not a one-time event. It has a lifecycle that begins with a request and ends with a removal. Each stage should be observable and auditable.

The first stage is the request. A manager or the user asks for a role and states a business reason. The request should name the role explicitly rather than asking for "access to the finance system". Vague requests produce over-broad grants.

The second stage is approval. The approver should be the owner of the role, not the requester. Role owners are people accountable for the permissions in a role. They can judge whether the request is legitimate. A manager may approve the business need, while the role owner approves the specific permission set.

The third stage is provisioning. The assignment is written to the user-role table with a timestamp, the approver's identity, and an optional expiry. The application should reload the user's active roles or invalidate its cache so that the new role takes effect promptly. A common defect is a delay between assignment and effect, which leads users to request stronger temporary access.

The fourth stage is use. During use, decisions are made from active roles and every decision of interest is logged. The log should include the user identifier, the role identifier that justified the decision, the operation, the object, and the outcome.

The fifth stage is recertification. At a schedule, the role owner confirms that each assignment is still appropriate. Unconfirmed assignments are removed automatically. Automatic removal is important because manual cleanup is unreliable.

The sixth stage is removal. Removal may happen because of recertification, a job change, or departure. The removal should be immediate and should invalidate existing sessions or at least force a refresh of active roles. A stale session that keeps a removed role is a serious gap.

## Verification Queries

An administrator should be able to answer three questions quickly: which roles does a user hold, which permissions does a role grant, and which users are affected by a permission. SQL makes these questions simple when the schema is normalized.

Roles held by a user:

```sql
SELECT r.role_id, r.role_name
FROM rbac_user_role ur
JOIN rbac_role r ON r.role_id = ur.role_id
WHERE ur.user_id = :user_id;
```

Permissions granted by a role:

```sql
SELECT o.object_name, p.operation
FROM rbac_permission p
JOIN rbac_object o ON o.object_id = p.object_id
WHERE p.role_id = :role_id;
```

Users affected by a permission change:

```sql
SELECT DISTINCT u.user_id, u.username
FROM rbac_permission p
JOIN rbac_user_role ur ON ur.role_id = p.role_id
JOIN rbac_user u ON u.user_id = ur.user_id
WHERE p.permission_id = :permission_id;
```

The named parameters shown as `:user_id`, `:role_id`, and `:permission_id` are placeholders filled by a database library. Never concatenate untrusted input into a query string. The third query is the one most often forgotten. Before removing or broadening a permission, an administrator must know every user who will be affected. Results should be saved with the change record so that a later audit can reconstruct the impact.

These queries assume the schema introduced in [[01-RBAC-Fundamentals]]. A fuller schema with constraints and audit fields is given in [[25-RBAC-Database-Schema]].

## Security Analysis Using STRIDE

The STRIDE categories give a compact way to check the design of the three sets and two relations.

Spoofing is outside the scope of RBAC, but the user identifier it consumes must come from a verified session. If an application accepts a user identifier from a request parameter, an attacker can choose any victim and inherit their roles.

Tampering threatens the assignment tables. Protect them with database privileges, integrity checks, and change logs. A change to a role definition should require the same approval as a change to a permission.

Repudiation is reduced when assignment changes and decisions are logged with an actor and a timestamp. Without those records, an administrator can quietly grant access and later deny it.

Information disclosure follows from over-broad roles. The union of permissions across all assigned roles is the real exposure. Reviewers must calculate that union rather than reading role names.

Denial of service can occur when the permission lookup depends on a remote store that is slow or unavailable. Cache the permission map with a short time-to-live and fail closed when the store cannot be reached.

Elevation of privilege is the central risk. It happens through weak approval, exposed administrative endpoints, stale sessions, or wildcard permissions. Each of these has a concrete control described in this note and in the lifecycle note that follows.

## Summary

> [!important]+ Key points to remember
> >
> Users, roles, and permissions are three separate sets. A user-role assignment links identity to job function. A permission-role assignment links job function to approved action. Effective access is the union of permissions across the user's active roles. Use immutable identifiers, exact matching, deny by default, and audited administrative changes.

## Related Notes

- [[01-RBAC-Fundamentals]] — the high-level introduction to RBAC.
- [[03-Role-Assignment-and-Activation]] — how assignments become active roles.
- [[06-Core-RBAC-Model]] — the formal set and relation definitions.
- [[26-Role-Permission-Mapping]] — practical mapping patterns.
- [[25-RBAC-Database-Schema]] — a complete relational schema.

## References

- [NIST Role Based Access Control project](https://csrc.nist.gov/projects/role-based-access-control) — NIST. Archived project; updated 4 March 2026. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020, errata 10 December 2020. Accessed 2026-11-27.
- [SP 800-162, Guide to Attribute Based Access Control (ABAC) Definition and Considerations](https://csrc.nist.gov/pubs/sp/800/162/upd2/final) — NIST. January 2014, updated 2 August 2019. Accessed 2026-11-27.
- [XACML Version 3.0 Core Specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS Standard. 22 January 2013. Accessed 2026-11-27.
- [Django permissions and authorization documentation](https://docs.djangoproject.com/en/stable/topics/auth/default/) — Django Software Foundation. Accessed 2026-11-27.
- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. 2021. Accessed 2026-11-27.
