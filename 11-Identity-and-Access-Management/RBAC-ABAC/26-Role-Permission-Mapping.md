---
title: Role Permission Mapping
module: Identity and Access Management
category: Implementation
difficulty: Intermediate
tags:
  - identity-and-access-management
  - permissions
  - role-design
  - implementation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/projects/role-based-access-control
  - https://csrc.nist.gov/pubs/sp/800/53/r5/final
---

# Role Permission Mapping

> [!info]+ Key idea
>
> Role permission mapping decides which operations and objects belong in each role. Good mapping produces permissions that are business-meaningful, consistent, and narrow enough to support least privilege. Poor mapping creates roles that are either too broad or too numerous.

> [!note]+ Relationship to engineering
> >
> [[09-Role-Engineering]] defines which roles should exist. This note focuses on the practical act of attaching permissions to them and keeping the mapping consistent.

## Introduction

Mapping permissions into roles is where the abstract role catalog meets the operations that an application actually exposes. The map must be precise enough to support least privilege and broad enough to be usable. A permission that corresponds to one button in a user interface is too narrow. A permission that corresponds to a whole application is too broad.

A good permission names a business action on a business object. Add invoice, approve invoice, read patient record, and export financial report are examples. Each can be explained to a manager without referring to application code. The underlying code may implement several technical steps, but the permission describes the outcome.

Mapping begins with a permission inventory. List every operation that the system can perform on every object type. Remove synonyms and duplicates. Give each operation a stable identifier. Then decide which role should carry each permission. If a permission appears in several roles, that is acceptable, but the impact of a change must be visible.

The map should be reviewed as a whole. A list of roles with their permissions reveals overlaps and gaps. Two roles that differ by one permission may be duplicates. A permission that appears in every role may belong on a base role. A permission that appears in no role may indicate dead code or a missing function.

## Granularity

Granularity is the most important mapping decision.

Too coarse means a role grants far more than the job requires. A single `Finance` role with read, write, approve, and export permissions on all financial objects gives every finance user every power. A compromised account can approve its own payments.

Too fine means the catalog explodes. A permission for each button and each screen creates hundreds of tiny permissions. Administrators cannot assemble roles efficiently, and reviewers cannot see the overall access.

A practical level is the business transaction. If a person can describe the action in a sentence, it is a good permission. Group technical steps into one permission. Keep distinct business outcomes separate, especially where separation of duties applies.

Object types should be equally considered. A permission on all documents may be too broad if documents include both public templates and confidential contracts. Separate object types when their sensitivity differs.

## Naming Permissions

Use a consistent pattern such as operation:object_type. Examples include read:patient_record, approve:invoice, and export:financial_report. The pattern is short, sortable, and easy to compare. Avoid spaces and mixed case in identifiers.

Keep labels separate from identifiers. An identifier such as `p-1042` remains stable when the label changes. Audit records reference the identifier. Reports show the label.

Avoid negative permission names such as `no_export`. Permissions are positive grants. Prohibitions belong in constraints or deny rules. A negative permission that is absent does not tell a reviewer whether access is allowed or simply undefined.

Document each permission with a one-sentence description and an owner. The owner is accountable for deciding which roles should carry it.

## Assigning Permissions to Roles

Several rules guide assignment.

Assign a permission to the role whose job function includes the action. If two functions include it, consider whether both roles are correct or whether a shared base role is needed.

Do not assign a permission to a role as a shortcut for one user. Use a time-bounded exception instead.

Check constraints before assignment. A permission that conflicts with another permission in the same role may violate separation of duties. Compute effective permissions from the hierarchy before checking.

Check the blast radius. A permission assigned to a role that is widely held affects many users. Show the affected user count before saving.

Record the assigner and the reason. These fields support review and incident investigation.

## Mapping with Hierarchies

A hierarchy changes where a permission should be placed. Place a permission on the lowest role in the hierarchy whose holders should all receive it. If every role in a branch needs it, place it on the base role. If only a senior role needs it, place it there.

Placing a permission too low grants it to everyone above. Placing it too high requires repeated assignments in each role that needs it. Review the effective sets after any change.

Mark permissions that must not flow upward. Self-service actions and personal data access are common examples. If the schema supports a non-inheritable flag on an edge, use it.

## Practical Example

The JSON below shows a synthetic mapping. It is illustrative data.

```json
{
  "permissions": [
    { "id": "p-1", "label": "read:patient_record" },
    { "id": "p-2", "label": "add:nursing_note" },
    { "id": "p-3", "label": "prescribe:medicine" },
    { "id": "p-4", "label": "dispense:medicine" },
    { "id": "p-5", "label": "read:audit_log" }
  ],
  "role_permissions": {
    "r-nurse": ["p-1", "p-2"],
    "r-clinician": ["p-1", "p-3"],
    "r-pharmacist": ["p-3", "p-4"],
    "r-auditor": ["p-1", "p-5"]
  },
  "exclusions": [
    { "role_a": "r-clinician", "role_b": "r-pharmacist",
      "reason": "Prescriber must not dispense" }
  ]
}
```

The clinician and pharmacist roles both contain the prescribe permission in this simplified example, which is why an exclusion is declared between the roles. In a careful design, the prescribe action might be split into request and authorise so that the conflict is explicit. The example shows why mapping and constraints must be reviewed together.

## Verification Query

A useful query lists every role that carries a permission.

```sql
SELECT r.role_id, r.label, COUNT(DISTINCT ur.user_id) AS users
FROM rbac_role_permission rp
JOIN rbac_role r ON r.role_id = rp.role_id
LEFT JOIN rbac_user_role ur ON ur.role_id = r.role_id
WHERE rp.permission_id = :permission_id
GROUP BY r.role_id, r.label
ORDER BY users DESC;
```

Run this query before changing a permission. It shows the blast radius. A permission with a large user count deserves a second approver.

## Security Analysis

The main risk is over-broad mapping. A role that carries an action the job does not need grants unused power. An attacker who compromises that account can use the power even if the legitimate user never does.

A second risk is inconsistent granularity. Two permissions that represent the same action with different names cause some roles to grant access and others not. Maintain a controlled inventory.

A third risk is constraint conflict. Two roles that are individually acceptable may combine powers that must be separated. Check effective sets and exclusions together.

A fourth risk is hierarchy leakage. A permission placed on a base role reaches senior roles. Show the closure before saving.

## Common Mistakes

A common mistake is mapping permissions directly from application menus. Menus reflect product structure, not business functions.

Another is creating a permission for every technical operation. Group technical steps into business actions.

A third is assigning a permission to a role for one exceptional user.

A fourth is omitting the blast radius check.

A fifth is using negative permission names.

## Summary

> [!important]+ Key points to remember
> >
> Map business actions on business objects into permissions. Use consistent operation:object identifiers and stable IDs. Place permissions at the lowest appropriate role in a hierarchy. Check constraints, effective sets, and affected user counts before saving.

## Related Notes

- [[09-Role-Engineering]] — deciding which roles exist.
- [[02-User-Role-Permission]] — the underlying sets.
- [[04-Role-Hierarchy]] — inheritance effects on mapping.
- [[25-RBAC-Database-Schema]] — storage for the map.

## Mapping Across Applications

A large organization runs many applications, and a job function usually spans several of them. A clinician may use a records system, a scheduling system, and a reporting portal. Mapping permissions separately in each application creates inconsistent role names and duplicated effort. Define the role once in the catalog and map it to the corresponding permissions in each application.

Use stable identifiers across applications. A role identifier such as `clinician` can be referenced by each application's mapping table. Display labels may differ by language, but the identifier remains the same. Audit events from different applications can then be correlated by role identifier.

When an application adds a new operation, decide which business permission it belongs to. If it changes a meaningful outcome, such as approving or exporting, define a new permission. If it is a technical variant of an existing action, map it to the existing permission. Record the decision so that a future reviewer understands why the mapping was chosen.

## Granularity Revisited

The right granularity is the one a business owner can review. If a permission list has fifty entries with technical names, no manager will read it. If it has two entries covering an entire application, it grants too much. A useful middle ground groups technical operations into business transactions.

A test for granularity is to ask whether the permission appears in a business process description. Approve invoice and read patient record pass. Get endpoint with query parameter does not. If the name only makes sense to a developer, it is too fine or too technical.

Object types deserve the same treatment. Separate object types when their sensitivity differs. Public templates and confidential contracts should not share a permission, even if the application stores them in the same table. The object type is the business distinction, not the storage detail.

## Handling Conflicting Permissions

Two permissions may be individually reasonable but dangerous in combination. The classic case is creating and approving a payment. The remedy is not to remove either permission. It is to declare the roles containing them as mutually exclusive or to add a deny condition. Mapping and constraints must be designed together.

Before adding a permission to a role, check the effective permissions of that role after inheritance. A permission that seems harmless locally may combine with an inherited permission to create a conflict. This check is the same one used in role engineering, but it must be repeated at mapping time because roles evolve.

## Documentation and Ownership

Each permission needs a one-sentence description and an owner. The owner is accountable for deciding which roles may carry it. When a permission is reused across roles, all roles should be visible in a reverse index. A change to the permission definition then has a known blast radius.

Document the mapping between business permissions and technical operations. This is the bridge that lets an auditor understand what a permission actually allows. A permission named approve payment is meaningful, but the reviewer should also see that it corresponds to three API operations and one database state change.

## Practical Rules

Never create a permission for a single user. Use a bounded exception. Never use a negative permission name; prohibitions belong in constraints and deny rules. Never permit a wildcard permission outside a tightly controlled emergency role. Always check the affected user count before changing a permission. Always record the assigner and the reason. These rules are short and prevent the most common mapping errors.


## Mapping Across Applications

A large organization runs many applications, and a job function usually spans several of them. A clinician may use a records system, a scheduling system, and a reporting portal. Mapping permissions separately in each application creates inconsistent role names and duplicated effort. Define the role once in the catalog and map it to the corresponding permissions in each application.

Use stable identifiers across applications. A role identifier such as `clinician` can be referenced by each application's mapping table. Display labels may differ by language, but the identifier remains the same. Audit events from different applications can then be correlated by role identifier.

When an application adds a new operation, decide which business permission it belongs to. If it changes a meaningful outcome, such as approving or exporting, define a new permission. If it is a technical variant of an existing action, map it to the existing permission. Record the decision so that a future reviewer understands why the mapping was chosen.

## Granularity Revisited

The right granularity is the one a business owner can review. If a permission list has fifty entries with technical names, no manager will read it. If it has two entries covering an entire application, it grants too much. A useful middle ground groups technical operations into business transactions.

A test for granularity is to ask whether the permission appears in a business process description. Approve invoice and read patient record pass. Get endpoint with query parameter does not. If the name only makes sense to a developer, it is too fine or too technical.

Object types deserve the same treatment. Separate object types when their sensitivity differs. Public templates and confidential contracts should not share a permission, even if the application stores them in the same table. The object type is the business distinction, not the storage detail.

## Handling Conflicting Permissions

Two permissions may be individually reasonable but dangerous in combination. The classic case is creating and approving a payment. The remedy is not to remove either permission. It is to declare the roles containing them as mutually exclusive or to add a deny condition. Mapping and constraints must be designed together.

Before adding a permission to a role, check the effective permissions of that role after inheritance. A permission that seems harmless locally may combine with an inherited permission to create a conflict. This check is the same one used in role engineering, but it must be repeated at mapping time because roles evolve.

## Documentation and Ownership

Each permission needs a one-sentence description and an owner. The owner is accountable for deciding which roles may carry it. When a permission is reused across roles, all roles should be visible in a reverse index. A change to the permission definition then has a known blast radius.

Document the mapping between business permissions and technical operations. This is the bridge that lets an auditor understand what a permission actually allows. A permission named approve payment is meaningful, but the reviewer should also see that it corresponds to three API operations and one database state change.

## Practical Rules

Never create a permission for a single user. Use a bounded exception. Never use a negative permission name; prohibitions belong in constraints and deny rules. Never permit a wildcard permission outside a tightly controlled emergency role. Always check the affected user count before changing a permission. Always record the assigner and the reason. These rules are short and prevent the most common mapping errors.


## Mapping Across Applications

A large organization runs many applications, and a job function usually spans several of them. A clinician may use a records system, a scheduling system, and a reporting portal. Mapping permissions separately in each application creates inconsistent role names and duplicated effort. Define the role once in the catalog and map it to the corresponding permissions in each application.

Use stable identifiers across applications. A role identifier such as `clinician` can be referenced by each application's mapping table. Display labels may differ by language, but the identifier remains the same. Audit events from different applications can then be correlated by role identifier.

When an application adds a new operation, decide which business permission it belongs to. If it changes a meaningful outcome, such as approving or exporting, define a new permission. If it is a technical variant of an existing action, map it to the existing permission. Record the decision so that a future reviewer understands why the mapping was chosen.

## Granularity Revisited

The right granularity is the one a business owner can review. If a permission list has fifty entries with technical names, no manager will read it. If it has two entries covering an entire application, it grants too much. A useful middle ground groups technical operations into business transactions.

A test for granularity is to ask whether the permission appears in a business process description. Approve invoice and read patient record pass. Get endpoint with query parameter does not. If the name only makes sense to a developer, it is too fine or too technical.

Object types deserve the same treatment. Separate object types when their sensitivity differs. Public templates and confidential contracts should not share a permission, even if the application stores them in the same table. The object type is the business distinction, not the storage detail.

## Handling Conflicting Permissions

Two permissions may be individually reasonable but dangerous in combination. The classic case is creating and approving a payment. The remedy is not to remove either permission. It is to declare the roles containing them as mutually exclusive or to add a deny condition. Mapping and constraints must be designed together.

Before adding a permission to a role, check the effective permissions of that role after inheritance. A permission that seems harmless locally may combine with an inherited permission to create a conflict. This check is the same one used in role engineering, but it must be repeated at mapping time because roles evolve.

## Documentation and Ownership

Each permission needs a one-sentence description and an owner. The owner is accountable for deciding which roles may carry it. When a permission is reused across roles, all roles should be visible in a reverse index. A change to the permission definition then has a known blast radius.

Document the mapping between business permissions and technical operations. This is the bridge that lets an auditor understand what a permission actually allows. A permission named approve payment is meaningful, but the reviewer should also see that it corresponds to three API operations and one database state change.

## Practical Rules

Never create a permission for a single user. Use a bounded exception. Never use a negative permission name; prohibitions belong in constraints and deny rules. Never permit a wildcard permission outside a tightly controlled emergency role. Always check the affected user count before changing a permission. Always record the assigner and the reason. These rules are short and prevent the most common mapping errors.


## Worked Mapping Example

A synthetic application has three object types: invoice, payment, and report. It has six operations: create, read, update, approve, export, and delete. The design team defines five business permissions: submit invoice (create invoice), read invoice, approve payment, export report, and delete invoice. Note that approve exists only for payment, not for invoice, and export exists only for report. The controlled list prevents an administrator from granting export on invoices.

Three roles are defined. Employee carries submit invoice and read invoice. Approver carries read invoice and approve payment. Auditor carries read invoice and export report. The manager role inherits from approver and adds export report. The permission placement follows the lowest-appropriate-role rule: read invoice is on employee because all roles need it, while approve payment stays on approver because only that function needs it.

A review computes the effective set of the manager role and finds four permissions. The manager cannot submit invoices, because that action belongs to the employee function and is not inherited downward. This is correct. If the team had placed submit invoice on a base role inherited by everyone, the manager would gain it unnecessarily.

The example shows why mapping and hierarchy must be designed together. Move a permission up and it spreads. Move it down and it may disappear from roles that need it. Compute the closure after every change.


## Final Checklist

Confirm that every permission names a business action on a business object. Confirm that operation and object vocabularies are controlled. Confirm that each permission has an owner and a description. Confirm that permissions are placed at the lowest appropriate role in a hierarchy. Confirm that the reverse index shows all roles carrying a permission. Confirm that the affected user count is reviewed before a change. Confirm that constraints were checked against effective permissions. These checks are quick and prevent most mapping errors.


## One Last Practical Point

Generate the reverse report before changing a permission. It lists every role carrying the permission and every user holding those roles. Without it, an administrator cannot know the blast radius of a change. Keep the report with the change record so that a later audit can see what was known at the time.


## Closing Note

A permission is a business statement expressed in data. Keep the vocabulary controlled, the identifiers stable, and the blast radius visible. A change to a permission is a change to every role that carries it.

## References

- [NIST Role Based Access Control project](https://csrc.nist.gov/projects/role-based-access-control) — NIST. Archived project; updated 4 March 2026. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020, errata 10 December 2020. Accessed 2026-11-27.
- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. 2021. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
