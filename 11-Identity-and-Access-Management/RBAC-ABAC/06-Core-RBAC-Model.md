---
title: Core RBAC Model
module: Identity and Access Management
category: RBAC Architecture
difficulty: Intermediate
tags:
  - identity-and-access-management
  - role-based-access-control
  - formal-model
  - incits-359
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/projects/role-based-access-control
  - https://csrc.nist.gov/pubs/sp/800/53/r5/final
---

# Core RBAC Model

> [!info]+ Key idea
>
> The core RBAC model is a formal specification of users, roles, permissions, objects, operations, sessions, and the relations between them. It defines what a conforming system must do, independently of any product or programming language. Understanding the formal model makes it possible to compare implementations precisely.

> [!note]+ Standard
> >
> The NIST RBAC model became ANSI/INCITS 359-2004 and was revised as INCITS 359-2012. The NIST project page records that the standard has two main parts: the RBAC Reference Model and the RBAC System and Administrative Functional Specification. The project is now archived.

## Introduction

A formal model is a precise description of a system using sets, relations, and functions. The core RBAC model exists because informal descriptions of access control are too loose to implement consistently. Two engineers can read the sentence "roles give users access" and build very different systems. If they read a definition that names the sets and the relations, they have a common reference. Disagreements then become visible as mismatches with the model rather than as arguments about wording.

The core model is deliberately small. It does not include role hierarchies, constraints, or attributes. Those are separate components added in later parts of the standard. Keeping the core small has a practical benefit. Every RBAC system, even a simple one, should be able to implement the core correctly before adding complexity. A team that cannot explain its user-role relation will not produce a reliable hierarchy.

The model was developed through a sequence of publications. Ferraiolo and Kuhn formalized the idea in 1992. Sandhu and colleagues proposed a framework in 1996. The two were merged into the NIST model in 2000 and published as the ANSI standard in 2004, revised in 2012. The NIST RBAC project page records this history and notes that the standard consists of a reference model and a functional specification. Both parts matter. The reference model says what the pieces are. The functional specification says what operations a conforming system must provide.

## The Reference Model

The reference model defines a small number of primitive sets and the relations among them. Every other concept in RBAC is built from these pieces.

The set USERS contains all users. A user is an identity that can be the subject of an access decision. The set ROLES contains all roles. The set OPS contains all operations. The set OBS contains all objects. A permission is a pair from OPS and OBS, so the set PERMS is a subset of the Cartesian product OPS times OBS. This definition is precise: a permission is not an abstract right, but an ordered pair naming an operation and an object.

The relation UA is a subset of USERS times ROLES. It records user-role assignments. A pair in UA means that the user is assigned to the role. The relation PA is a subset of PERMS times ROLES. It records permission-role assignments. A pair in PA means that the permission is assigned to the role. Notice the direction. Permissions are assigned to roles, not roles to permissions. The direction is a convention, but using it consistently avoids confusion when reading the standard.

The function assigned_roles maps a user to the set of roles for which the user has an assignment. Formally it takes a user and returns all roles r such that the pair appears in UA. The function assigned_users maps a role to the set of users assigned to it. These two functions are inverse views of the same relation. A conforming system should be able to answer both efficiently.

The set SESSIONS contains all sessions. Each session is associated with one user. The function session_user maps a session to its user. The function session_roles maps a session to the set of roles active in that session. A key property follows: the active roles of a session must be a subset of the roles assigned to the session's user. A system cannot activate a role that the user does not hold. This property is the formal statement of the assignment-activation distinction introduced earlier in this module.

The function authorized_transactions is not part of the simplest formulation, but a useful way to think about decisions is to define the effective permissions of a session as the union of the permissions assigned to its active roles. An access decision checks whether the requested operation-object pair belongs to that union.

## The Functional Specification

The functional specification describes the operations that a conforming RBAC system must provide. These fall into three groups: administrative operations, review operations, and system functions.

Administrative operations create and delete users and roles, assign and revoke roles to users, and assign and revoke permissions to roles. Each operation must maintain the invariants of the model. Deleting a role must remove all assignments and all permission links that reference it, otherwise the store contains dangling references. Assigning a role to a user must not create a duplicate pair, because duplicates complicate review without adding meaning.

Review operations return the state of the model. They include functions to list the users assigned to a role, the roles assigned to a user, the permissions assigned to a role, and the sessions of a user. A system may also provide a function to compute the effective permissions of a user or a session. The standard expects these views because governance depends on them.

System functions create and delete sessions, add and delete active roles in a session, and check access. The check-access function takes a session, an operation, and an object, and returns whether access is permitted. It uses the active roles of the session, not all assigned roles, unless the implementation activates all roles by default.

The distinction between administrative and system functions is important for security. Administrative functions change the authorization state and must be restricted to administrative roles. System functions use the state to make decisions and are called on ordinary requests. An application that exposes administrative functions through the same interface as ordinary requests creates an obvious elevation path.

## Architecture of the Core Model

The diagram below shows the core model as components and data flows. It is a structural view rather than a deployment view. A real product may spread these components across several services.

```mermaid
flowchart LR
  ADMIN["Administrative functions"] --> USERS["USERS"]
  ADMIN --> ROLES["ROLES"]
  ADMIN --> UA["UA user-role assignments"]
  ADMIN --> PA["PA permission-role assignments"]
  ADMIN --> OPS["OPS operations"]
  ADMIN --> OBS["OBS objects"]
  SYS["Session management"] --> SESS["SESSIONS"]
  SESS --> USERFN["session_user"]
  SESS --> ROLEFN["session_roles"]
  USERFN --> UA
  ROLEFN --> UA
  CHECK["Check access"] --> ROLEFN
  CHECK --> PA
  CHECK --> RESULT["Permit or deny"]
  PA --> PERMS["PERMS operation-object pairs"]
  PERMS --> CHECK
```

Read the diagram in three parts. On the left, administrative functions maintain the sets and relations. In the middle, session management connects a session to a user and to active roles, with the active roles drawn from the assignment relation. On the right, the check-access function combines active roles with permission assignments and returns a result. The important design point is that the check path never goes directly from a user to a permission. It always passes through roles.

## Invariants and Their Importance

An invariant is a property that must remain true after every operation. The core RBAC model relies on several invariants, and a correct implementation must preserve them.

The first invariant is that active roles are a subset of assigned roles. If a session contains a role that the user does not hold, the model is broken. This invariant is checked at activation and should be rechecked at decision time if assignments can change during a session.

The second invariant is that every permission in PA references an existing role and a valid operation-object pair. A dangling reference can either grant nothing or, in a poorly written decision function, be treated as a wildcard. Validate references at write time.

The third invariant is that each session belongs to exactly one user. A session shared between users destroys accountability because the audit log cannot say who acted. Shared accounts in an application session violate this invariant in spirit even if the technical session is single-user.

The fourth invariant is that permission pairs are well formed. An operation must be from the defined operation set, and an object must be from the defined object set. Accepting arbitrary strings from an administrator allows values that no decision function can interpret consistently.

These invariants are not theoretical. Each one corresponds to a real bug that has appeared in production systems. Writing them down turns accidental correctness into testable correctness. A test suite should attempt to violate each invariant and assert that the system refuses the operation.

## Implementation Sketch

The example below expresses the core sets and functions in Python. It is a lab model intended to make the formal definitions concrete.

```python
class CoreRBAC:
    def __init__(self):
        self.users = set()
        self.roles = set()
        self.operations = set()
        self.objects = set()
        self.UA = set()
        self.PA = set()
        self.sessions = {}
        self.active_roles = {}

    def assigned_roles(self, user):
        return {role for u, role in self.UA if u == user}

    def assigned_users(self, role):
        return {user for user, r in self.UA if r == role}

    def create_session(self, session_id, user, roles):
        if user not in self.users:
            raise ValueError("unknown user")
        if not set(roles).issubset(self.assigned_roles(user)):
            raise ValueError("roles not assigned to user")
        self.sessions[session_id] = user
        self.active_roles[session_id] = set(roles)

    def check(self, session_id, operation, obj):
        user = self.sessions.get(session_id)
        if user is None:
            return False
        roles = self.active_roles.get(session_id, set())
        for perm_role, perm_op, perm_obj in self.PA:
            if perm_role in roles and perm_op == operation \
                    and perm_obj == obj:
                return True
        return False
```

The `create_session` method enforces the subset invariant by rejecting roles that the user does not hold. The `check` method evaluates only active roles and returns false when the session is unknown. That default is the deny-by-default rule in code.

Illustrative use:

```python
m = CoreRBAC()
m.users.add("u-4001")
m.roles.update({"r-reader", "r-writer"})
m.UA.add(("u-4001", "r-reader"))
m.PA.add(("r-reader", "read", "report"))
m.create_session("s-1", "u-4001", ["r-reader"])
print(m.check("s-1", "read", "report"))
print(m.check("s-1", "write", "report"))
```

The expected output format is two boolean lines: `True` then `False`. This output is illustrative and has not been executed here. The code is `NOT_TESTED`.

A production implementation would add transactions, audit events, cache invalidation, and tenant scoping. It would also use immutable identifiers rather than strings that a caller can fabricate. The sketch is useful because it keeps the model visible. When a real system behaves unexpectedly, returning to this small model often reveals which invariant was dropped.

## Comparing Core, Hierarchical and Constrained RBAC

The standard organizes RBAC into components that build on the core. Knowing the boundaries helps when reading product documentation.

Core RBAC contains users, roles, permissions, sessions, and the two assignments. It supports least privilege through narrow roles and basic separation through role design, but it has no formal constraints.

Hierarchical RBAC adds a partial order over roles. It supports permission inheritance and may be general, allowing a directed acyclic graph, or restricted, allowing only a tree. The added complexity is in computing effective permissions and reviewing inheritance paths.

Constrained RBAC adds constraints. The standard discusses separation of duties as a central constraint, with both static and dynamic forms. Constraint checks modify assignment and activation operations.

A product that claims RBAC support may implement only the core. That is not a defect, but it matters when a requirement depends on hierarchy or constraints. Ask which components are present before assuming that a product can enforce a separation rule. [[07-Hierarchical-RBAC]] and [[08-Constrained-RBAC]] describe the added components in detail.

## Security Analysis

The core model places trust in the assignment relations. Any weakness in creating, changing, or revoking those relations undermines everything above them.

Tampering with UA or PA is the highest-impact attack. Protect these relations with database privileges that are separate from application runtime privileges. Log every change with an actor and reason. A change to PA can be more dangerous than a change to UA, because it alters what a role means for all of its members.

Spoofing is handled by authentication, but the core model assumes that session_user is trustworthy. A session identifier that a client can forge defeats the model. Use opaque, server-side session identifiers or cryptographically protected tokens.

Information disclosure follows when review functions are exposed too broadly. A user who can list all permissions of all roles gains a map of the system. Limit review functions to administrative roles and log their use.

Denial of service can occur if check access performs a slow database query on every request. Cache the permission map and invalidate it on changes. Ensure that a cache failure results in denial rather than an unrestricted bypass.

Elevation of privilege occurs when the subset invariant is not enforced. A user who can add an arbitrary role to their own session has effectively granted themselves permission. Recheck assignments at activation and, for sensitive actions, at decision time.

## Common Mistakes

A frequent mistake is treating the formal model as academic and building a simpler ad hoc system. The ad hoc system usually reimplements the same sets and relations without naming them, which makes review harder rather than easier.

Another mistake is skipping sessions. A system that maps a user directly to all assigned roles for every decision cannot support dynamic constraints or short-lived activation. Adding sessions later requires changing every decision path.

A third mistake is storing permissions as free text. Use controlled operation and object sets so that checks are exact and review is consistent.

A fourth mistake is allowing administrative functions to be called without their own authorization check. The functions that change UA and PA need a role, an audit event, and in many cases a second approver.

## Reading the Formal Notation

Formal notation can look intimidating, but each symbol maps to an ordinary idea. The expression UA is a subset of USERS times ROLES simply means that the assignment table contains pairs, and every pair must have a real user on the left and a real role on the right. The expression PERMS is a subset of OPS times OBS means that a permission is a pair of an operation and an object. The word subset matters because not every possible combination is a valid permission. The system should reject a permission that names an undefined operation or an object that does not exist.

The function notation is equally plain. assigned_roles of a user means "look up the roles for this user". session_roles of a session means "look up the active roles for this session". When the standard says that session_roles must be a subset of assigned_roles of session_user, it is saying that a session cannot use a role the user does not hold. Writing this as a set relation removes ambiguity about what happens when roles are removed during a session. The implementation must keep the subset true at all times.

Readers sometimes ask why the model uses sets rather than lists. Sets express the idea that order and duplicates do not matter. A user either holds a role or does not. Recording the same assignment twice adds no meaning and creates review noise. Sets also make the union operation natural, which is exactly how effective permissions are computed. When an implementation uses lists, it must add checks to prevent duplicates from changing behaviour.

The functional specification uses precise verbs such as create, delete, add, delete, and assign. These are not interchangeable. Adding a role to a session is different from assigning a role to a user. Confusing the two is a common source of bugs, because the first affects one session while the second affects every future session. Keep the verbs distinct in code, in documentation, and in audit events.

## How the Model Maps to Products

Commercial products implement the core model with different vocabulary. A directory group may represent the user set. An entitlement may represent a permission. A security role in a cloud platform may combine what the model separates into role and permission. These differences are superficial as long as the underlying relations exist.

When evaluating a product, map its features back to the formal model. Ask where users are stored, where roles are defined, where operations and objects are enumerated, and where the two assignment relations live. If the product cannot show a user-role relation and a permission-role relation separately, it may be implementing something closer to access control lists than RBAC. That is not necessarily bad, but the distinction matters when predicting how a change propagates.

A cloud platform may define a role as a named set of actions and attach it at a scope such as a subscription or a resource group. The scope behaves like an implicit object set, so the permission pair is present but hidden. A database product may grant privileges to a database role and assign the role to users. Here the mapping is direct. An application framework may use decorators that check a permission string on the current user, which often means that permissions are attached directly to users rather than roles. Such a framework can still support RBAC, but the team must add the role layer deliberately.

Understanding the mapping helps with incident response. If an attacker gained access through a role assignment, the responder needs to know which store to inspect. If the assignment relation is split across a directory and an application database, the responder must check both. A single authoritative assignment store makes this dramatically easier.

## Reviewing a Core RBAC Implementation

A review of the core model checks both structure and operation. Structural review asks whether the sets and relations are complete and consistent. Operational review asks whether the functions preserve the invariants.

Begin with the operation and object sets. Are they enumerated, or can an administrator type any string? Enumerated sets make checks exact and reviews meaningful. Next inspect the user and role sets for stale entries. Disabled users and unused roles should be removed or marked, because they confuse review reports.

Then examine the two assignment relations. Look for duplicate pairs, dangling references, and assignments to roles that no longer exist. Check that each assignment has an owner, a reason, and an expiry where appropriate. The formal model does not require metadata, but governance does.

Next review sessions. Determine how a session is created, how active roles are selected, and what happens when an assignment is revoked. If revocation does not affect an existing session, the implementation is missing a control. Confirm that the system can list all sessions belonging to a user, because an incident responder will ask for that list.

Finally test the check-access function with a small matrix of cases. Combine a user with no roles, a user with one role, a user with several roles, a missing session, an unknown operation, and an object that the role does not cover. Every case except the matching permission should deny. This matrix is small enough to run by hand and catches most defects in the decision path.

## Testing the Invariants

Invariants become useful when they are tested automatically. A small test suite for the core model can be written without any external dependencies. The following Python snippet uses assertions to check the most important properties of the sketch shown earlier.

```python
def test_core_invariants():
    m = CoreRBAC()
    m.users.add("u-1")
    m.roles.add("r-1")
    m.UA.add(("u-1", "r-1"))
    assert "r-1" in m.assigned_roles("u-1")
    assert "u-1" in m.assigned_users("r-1")
    try:
        m.create_session("s-bad", "u-1", ["r-unknown"])
        raise AssertionError("unassigned role was accepted")
    except ValueError:
        pass
    m.create_session("s-ok", "u-1", ["r-1"])
    assert m.check("s-ok", "read", "missing") is False
    assert m.check("s-unknown", "read", "missing") is False
```

The test checks both directions of the assignment relation, confirms that activation rejects an unassigned role, and verifies that unknown sessions and non-granted permissions deny. It is a starting point rather than a complete suite. Add cases for duplicate assignments, role deletion, and permission changes during a session.

The code is `NOT_TESTED` in this note. If executed in a lab, the expected result is a clean pass with no output. If an assertion fails, the corresponding invariant has been broken by a change.

## Summary

> [!important]+ Key points to remember
> >
> The core RBAC model defines users, roles, operations, objects, permissions, sessions, and two assignment relations. Active roles must be a subset of assigned roles. Administrative functions change the model; system functions use it. Check access evaluates active roles against permission assignments and denies by default.

## Related Notes

- [[01-RBAC-Fundamentals]] — an intuitive introduction to the same model.
- [[02-User-Role-Permission]] — the three core sets in practical terms.
- [[07-Hierarchical-RBAC]] — the hierarchy component of the standard.
- [[08-Constrained-RBAC]] — the constraints component.
- [[25-RBAC-Database-Schema]] — a relational implementation of the core.

## References

- [NIST Role Based Access Control project](https://csrc.nist.gov/projects/role-based-access-control) — NIST. Archived project; updated 4 March 2026. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
- [The NIST Model for Role-Based Access Control: Towards a Unified Standard](https://csrc.nist.gov/projects/role-based-access-control) — Sandhu, Ferraiolo and Kuhn. 2000. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020, errata 10 December 2020. Accessed 2026-11-27.
- [SP 800-162, Guide to Attribute Based Access Control (ABAC) Definition and Considerations](https://csrc.nist.gov/pubs/sp/800/162/upd2/final) — NIST. January 2014, updated 2 August 2019. Accessed 2026-11-27.
- [XACML Version 3.0 Core Specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS Standard. 22 January 2013. Accessed 2026-11-27.
