---
title: Role Permission Database Lab
module: Identity and Access Management
category: RBAC and ABAC Labs
difficulty: Intermediate
tags:
  - identity-and-access-management
  - lab
  - rbac
  - sql
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/projects/role-based-access-control
  - https://csrc.nist.gov/pubs/sp/800/53/r5/final
---

# Role Permission Database Lab

> [!info]+ Key idea
>
> This lab builds a small RBAC database from scratch, assigns users to roles, attaches permissions to roles, and computes effective access with SQL queries. It shows why immutable identifiers, unique constraints, and tenant columns matter.

> [!warning]+ Authorized practice
> >
> Use only the synthetic identities in this lab. Run every command against a local database file. Never connect to a production system or use real user data.

## Lab Title

Role Permission Database Lab — building and querying a core RBAC schema in SQLite.

## Objective

By the end of this lab you can create a normalized RBAC schema, load synthetic users and roles, assign permissions to roles, compute effective permissions with queries, and explain how constraints in the schema prevent common authorization errors.

You will also practise reading the model in both directions: from a user to their roles and permissions, and from a permission to the roles and users affected by a change.

## Difficulty

Intermediate. You should be comfortable reading SQL SELECT statements with JOIN clauses. No prior RBAC implementation experience is required.

## Estimated Duration

90 to 120 minutes, including setup, execution, verification, and cleanup.

## Prerequisites

- Completion of [[01-RBAC-Fundamentals]] and [[02-User-Role-Permission]].
- Basic familiarity with the relational model: tables, primary keys, and foreign keys.
- A local environment where you can create files and run commands.

## Environment

Use an isolated directory on your own machine. The lab uses SQLite through its command-line shell or a Python script. No server is required. The database is a single file that you can delete at the end.

Create a working directory named `iam-rbac-lab`. Keep all files there. Do not place the database inside a synced folder that contains real documents.

## Required Tools

- Python 3.10 or later, or the SQLite command-line shell.
- A text editor.
- A terminal with permission to create files in the working directory.

Python includes the `sqlite3` module in the standard library, so no third-party package is needed.

## Setup Instructions

Create the working directory and confirm the tool is available.

```bash
mkdir iam-rbac-lab
cd iam-rbac-lab
python --version
```

If you prefer the SQLite shell, verify it with `sqlite3 --version`. The rest of the lab uses Python because it is available in more environments. Create a file named `build_rbac.py` in the working directory and add the schema from the next sections.

## Test Identities

All identities are synthetic and have no real credentials.

| User ID | Display name | Intended role |
|---|---|---|
| u-1001 | Alice Nurse | Nurse |
| u-1002 | Ben Cashier | Cashier |
| u-1003 | Cara Auditor | Auditor |
| u-1004 | Dan Manager | Manager |

Tenants are `tenant-a` and `tenant-b`. All four identities belong to `tenant-a`. `tenant-b` exists to demonstrate that an assignment in one tenant does not grant access in another.

## Step-by-Step Procedure

1. Create the database file and the core tables for users, roles, object types, operations, and permissions.
2. Insert the synthetic users, roles, object types, operations, and permissions.
3. Insert the user-role assignments and the permission-role assignments.
4. Query the roles held by each user.
5. Compute the effective permissions of each user.
6. Run a reverse query to find all users affected by a permission.
7. Demonstrate that a role assignment in `tenant-a` does not grant access in `tenant-b`.
8. Attempt to insert a duplicate assignment and observe the database rejecting it.
9. Write an authorization check in Python that uses the computed permission set.
10. Record observations and complete the verification checklist.

## Commands and Code

The complete script is shown in parts. Each part has a purpose and an explanation.

Part one creates the schema. Unique constraints prevent duplicate user names and duplicate permission pairs. Foreign keys require referenced rows to exist.

```python
import sqlite3

conn = sqlite3.connect("rbac_lab.db")
conn.execute("PRAGMA foreign_keys = ON")
conn.executescript("""
CREATE TABLE IF NOT EXISTS iam_user (
  user_id TEXT PRIMARY KEY,
  username TEXT NOT NULL UNIQUE,
  tenant_id TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'active'
);
CREATE TABLE IF NOT EXISTS rbac_role (
  role_id TEXT PRIMARY KEY,
  tenant_id TEXT NOT NULL,
  label TEXT NOT NULL UNIQUE
);
CREATE TABLE IF NOT EXISTS rbac_operation (
  operation_id TEXT PRIMARY KEY
);
CREATE TABLE IF NOT EXISTS rbac_object_type (
  object_type_id TEXT PRIMARY KEY
);
CREATE TABLE IF NOT EXISTS rbac_permission (
  permission_id TEXT PRIMARY KEY,
  operation_id TEXT NOT NULL REFERENCES rbac_operation(operation_id),
  object_type_id TEXT NOT NULL REFERENCES rbac_object_type(object_type_id),
  UNIQUE(operation_id, object_type_id)
);
CREATE TABLE IF NOT EXISTS rbac_user_role (
  tenant_id TEXT NOT NULL,
  user_id TEXT NOT NULL REFERENCES iam_user(user_id),
  role_id TEXT NOT NULL REFERENCES rbac_role(role_id),
  granted_by TEXT NOT NULL,
  PRIMARY KEY(tenant_id, user_id, role_id)
);
CREATE TABLE IF NOT EXISTS rbac_role_permission (
  role_id TEXT NOT NULL REFERENCES rbac_role(role_id),
  permission_id TEXT NOT NULL REFERENCES rbac_permission(permission_id),
  PRIMARY KEY(role_id, permission_id)
);
""")
```

Part two loads synthetic data. Permission identifiers are stable strings. Labels are human-readable and could change without breaking references.

```python
users = [
    ("u-1001", "alice.nurse", "tenant-a"),
    ("u-1002", "ben.cashier", "tenant-a"),
    ("u-1003", "cara.auditor", "tenant-a"),
    ("u-1004", "dan.manager", "tenant-a"),
]
roles = [
    ("r-nurse", "tenant-a", "Nurse"),
    ("r-cashier", "tenant-a", "Cashier"),
    ("r-auditor", "tenant-a", "Read-only Auditor"),
    ("r-manager", "tenant-a", "Manager"),
]
operations = [("read",), ("add",), ("post",), ("approve",)]
objects = [("patient_record",), ("nursing_note",), ("cash_ledger",),
           ("payment",), ("report",)]
permissions = [
    ("p-1", "read", "patient_record"),
    ("p-2", "add", "nursing_note"),
    ("p-3", "read", "cash_ledger"),
    ("p-4", "post", "payment"),
    ("p-5", "approve", "payment"),
    ("p-6", "read", "report"),
]
conn.executemany(
    "INSERT INTO iam_user(user_id,username,tenant_id) VALUES(?,?,?)", users)
conn.executemany(
    "INSERT INTO rbac_role(role_id,tenant_id,label) VALUES(?,?,?)", roles)
conn.executemany("INSERT INTO rbac_operation VALUES(?)", operations)
conn.executemany("INSERT INTO rbac_object_type VALUES(?)", objects)
conn.executemany(
    "INSERT INTO rbac_permission VALUES(?,?,?)", permissions)
conn.commit()
```

Part three assigns roles and permissions. Alice holds the nurse role. Ben holds cashier. Cara holds auditor. Dan holds manager and auditor.

```python
assignments = [
    ("tenant-a", "u-1001", "r-nurse", "lab-admin"),
    ("tenant-a", "u-1002", "r-cashier", "lab-admin"),
    ("tenant-a", "u-1003", "r-auditor", "lab-admin"),
    ("tenant-a", "u-1004", "r-manager", "lab-admin"),
    ("tenant-a", "u-1004", "r-auditor", "lab-admin"),
]
role_permissions = [
    ("r-nurse", "p-1"), ("r-nurse", "p-2"),
    ("r-cashier", "p-3"), ("r-cashier", "p-4"),
    ("r-auditor", "p-1"), ("r-auditor", "p-3"), ("r-auditor", "p-6"),
    ("r-manager", "p-5"), ("r-manager", "p-6"),
]
conn.executemany(
    "INSERT INTO rbac_user_role VALUES(?,?,?,?)", assignments)
conn.executemany(
    "INSERT INTO rbac_role_permission VALUES(?,?)", role_permissions)
conn.commit()
```

Part four queries effective permissions. The query joins the assignment table to the permission table and filters by tenant.

```python
def effective_permissions(user_id, tenant_id):
    rows = conn.execute("""
        SELECT DISTINCT op.operation_id, ot.object_type_id
        FROM rbac_user_role ur
        JOIN rbac_role_permission rp ON rp.role_id = ur.role_id
        JOIN rbac_permission p ON p.permission_id = rp.permission_id
        JOIN rbac_operation op ON op.operation_id = p.operation_id
        JOIN rbac_object_type ot ON ot.object_type_id = p.object_type_id
        WHERE ur.user_id = ? AND ur.tenant_id = ?
    """, (user_id, tenant_id)).fetchall()
    return sorted(rows)

for user in ["u-1001", "u-1002", "u-1003", "u-1004"]:
    print(user, effective_permissions(user, "tenant-a"))
```

Part five demonstrates tenant scoping. The same user in another tenant has no permissions because no assignment exists there.

```python
print("tenant-b:", effective_permissions("u-1001", "tenant-b"))
```

Part six tests the duplicate constraint. The second insert should fail with an integrity error.

```python
try:
    conn.execute(
        "INSERT INTO rbac_user_role VALUES(?,?,?,?)",
        ("tenant-a", "u-1001", "r-nurse", "lab-admin"))
    print("duplicate accepted: ERROR")
except sqlite3.IntegrityError:
    print("duplicate rejected: OK")
```

Part seven implements a decision function using the computed set.

```python
def is_allowed(user_id, tenant_id, operation, object_type):
    return (operation, object_type) in effective_permissions(
        user_id, tenant_id)

print("nurse read record:", is_allowed(
    "u-1001", "tenant-a", "read", "patient_record"))
print("nurse post payment:", is_allowed(
    "u-1001", "tenant-a", "post", "payment"))
```

## Expected Results

The effective permission output has the following form. Values are illustrative because they depend on the exact data inserted.

- `u-1001` shows read patient record and add nursing note.
- `u-1002` shows read cash ledger and post payment.
- `u-1003` shows read patient record, read cash ledger, and read report.
- `u-1004` shows approve payment, read report, read patient record, and read cash ledger.
- The `tenant-b` query returns an empty list.
- The duplicate insert prints `duplicate rejected: OK`.
- The decision function prints `True` for nurse read record and `False` for nurse post payment.

## Technical Explanation

The schema implements the core RBAC model. Users and roles are sets. The user-role and role-permission tables are relations implemented as join tables. Composite primary keys make each pair unique, which prevents duplicate grants that would confuse review.

Permissions are stored as operation-object pairs. This matches the formal definition of a permission. The operation and object type tables are controlled vocabularies, so an administrator cannot invent a new operation without adding it to the table.

The tenant column appears on users, roles, and assignments. The effective permission query filters on the assignment tenant. A user with an assignment in one tenant therefore sees no permissions in another. This is the database-level boundary that prevents cross-tenant access.

The decision function checks membership in the computed set. It does not inspect role names. This is the correct pattern because a user's effective access is the union of permissions across all assigned roles. In a full system the function would also consider active roles in a session and would deny by default, which it does here because a missing pair is not in the set.

Foreign keys require referenced rows to exist. The `PRAGMA foreign_keys = ON` statement enables enforcement in SQLite, which is off by default in some configurations.

## Verification

Confirm the following before finishing.

- The script runs without errors.
- Every user shows only the permissions granted through their assigned roles.
- Dan's effective set is the union of the manager and auditor roles.
- The tenant-b query returns an empty list.
- The duplicate assignment is rejected.
- The nurse cannot post a payment.
- No plaintext credentials or real personal data appear in the database.

## Troubleshooting

If foreign key errors occur, check that `PRAGMA foreign_keys = ON` was executed before inserts. If a permission query returns no rows, check that identifiers match exactly; string comparison is case-sensitive. If the duplicate insert succeeds, the primary key was not created as intended and the table must be rebuilt. If the database file is locked, close other connections before rerunning the script.

## Security Considerations

Use only synthetic data. A real authorization store needs write privileges separated from application runtime privileges. Audit records should be stored where application users cannot modify them. Timestamps and expiry fields should be added for assignments, and expired assignments should be filtered in the effective permission query. The decision function must be called at the enforcement point in an application, not only in a reporting script.

## Cleanup

Close the connection and delete the lab directory when finished.

```python
conn.close()
```

```bash
cd ..
Remove-Item -Recurse -Force iam-rbac-lab
```

If you used the SQLite shell, delete the database file. Confirm that no synthetic data remains in other directories.

## Review Questions

1. Why is a permission stored as an operation-object pair rather than a free-text string?
2. What does the composite primary key on the user-role table prevent?
3. Why does the tenant-b query return no permissions for Alice?
4. How would you add an expiry check to the effective permission query?
5. Why is effective access the union of permissions across all assigned roles?
6. What would change if the decision function inspected role names instead of permissions?

### Extended Observation

After completing the lab, add a new role called `Temp Auditor` and assign it to Alice with an expiry date in the past. Add an `expires_at` column to the assignment table and modify the effective permission query to filter expired rows. Confirm that Alice's effective set no longer includes the auditor permissions. This exercise shows how the formal model supports temporary access without creating a permanent grant.

Next, add a second tenant assignment for Alice with the manager role. Confirm that the manager permissions appear only when the query uses the correct tenant. This demonstrates that tenant scope is a property of the assignment, not of the user. A user can hold different roles in different customers, and a single unscoped query would mix them.

### Discussion Points

Consider what would happen if permission rows could be inserted by the application runtime account. A routine application flaw could then grant arbitrary powers. Separate administrative credentials prevent this. Consider also what would be lost if the schema stored role labels instead of identifiers. A rename would break assignments and audit history. These two design choices illustrate that schema decisions are security decisions.

Think about the reverse query that lists users affected by a permission change. A team that cannot run that query before a change is working blind. The count of affected users is the blast radius. A permission used by one role with two members is low risk. A permission used by ten roles with five hundred members deserves a second approver. Build the query into the change process rather than running it only during an incident.

### Further Practice

Add an audit table and write an event for each assignment, each permission change, and each decision. Include an actor, a reason, and a timestamp. Then query the table to reconstruct who granted a role and when. A lab without audit events teaches only half of the model, because governance depends on evidence.

Add a role hierarchy edge from manager to cashier and compute a closure in Python using the assignment rows as input. Compare the effective sets before and after the edge is added. The difference is the impact of a structural change. Repeat the exercise with a non-inheritable flag and confirm that the flow stops.


### Final Reflection

The schema built in this lab is small, but it contains the essential controls: immutable identifiers, unique constraints, foreign keys, tenant columns, and expiry fields. A production system adds indexes, migrations, audit stores, and separate credentials, but it does not change the model. When reviewing a real RBAC implementation, look for the same elements. A missing unique constraint or a missing tenant column is a defect, not a detail.


### Extra Practice: Auditing Changes

Add an audit table with columns for event type, actor, target, reason, and timestamp. Write an event when a role is assigned, when a permission is added to a role, and when a decision is made. Query the table to reconstruct who granted the manager role to Dan and when. This exercise links the database model to the governance practices described in the role lifecycle note.

Consider what would be lost if the audit table used the same database credentials as the assignment tables. An attacker with write access to assignments could also erase the evidence. In a production system, write audit events to a separate store with restricted permissions.

## References

- [NIST Role Based Access Control project](https://csrc.nist.gov/projects/role-based-access-control) — NIST. Archived project; updated 4 March 2026. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020, errata 10 December 2020. Accessed 2026-11-27.
- [SQLite documentation](https://www.sqlite.org/docs.html) — SQLite project. Accessed 2026-11-27.
- [[25-RBAC-Database-Schema]] — the full schema used as a reference for this lab.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
