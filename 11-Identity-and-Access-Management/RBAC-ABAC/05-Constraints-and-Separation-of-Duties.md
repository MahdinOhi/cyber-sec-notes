---
title: Constraints and Separation of Duties
module: Identity and Access Management
category: RBAC Fundamentals
difficulty: Intermediate
tags:
  - identity-and-access-management
  - separation-of-duties
  - constraints
  - role-based-access-control
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/53/r5/final
  - https://csrc.nist.gov/projects/role-based-access-control
---

# Constraints and Separation of Duties

> [!info]+ Key idea
>
> A constraint is a rule that limits how roles may be assigned or activated. Separation of duties uses constraints to ensure that no single person can complete a sensitive task alone. Static constraints block conflicting assignments; dynamic constraints block conflicting activations in the same session.

> [!important]+ Control family
> >
> NIST SP 800-53 Rev. 5 includes Separation of Duties as control AC-5 and Least Privilege as AC-6. RBAC constraints are one practical way to implement these controls in an application.

## Introduction

A payment system illustrates why constraints are needed. A clerk can create a vendor payment. An approver can release the payment. If one person can do both, that person can create a payment to a vendor they control and approve it immediately. The technical controls may be perfect, the authentication may be strong, and the audit log may be complete, yet the system is still open to fraud because the business process allows one person to hold both powers. Separation of duties closes that gap by making the two roles mutually exclusive.

Separation of duties, often abbreviated as SoD, is the principle that a sensitive operation should require more than one person. It is not a technology. It is a business rule that technology enforces. The rule may be as simple as "the person who raises a purchase order may not approve it" or as complex as "a contract above a value threshold requires two approvers from different departments". RBAC contributes the mechanism: roles that represent the conflicting duties are declared incompatible, and the system refuses to combine them.

Constraints are broader than separation of duties. A constraint is any rule that restricts the basic RBAC relations. It may limit how many roles a user may hold, require one role before another can be assigned, or prevent a role from being inherited. Some constraints protect against fraud. Others protect against error, confusion, or excessive privilege. All of them make the model more expressive and harder to implement casually.

The value of a constraint depends on enforcement. A policy document that says two roles are incompatible has no effect if the assignment interface allows both. The rule must live in the authorization system and be checked at the moment of assignment or activation. It must also be checked when hierarchies are involved, because a senior role may inherit a conflicting permission through a path that is not obvious.

## Static and Dynamic Constraints

Constraints are commonly divided into two groups based on when they are checked.

A static constraint is checked when roles are assigned. Static separation of duties prevents a user from holding two conflicting roles at all. If a user already holds `Payment Creator`, an attempt to assign `Payment Approver` is rejected. The check may also reject the first assignment if the conflicting role is already present. Static constraints are the strongest form because the forbidden combination can never exist in the assignment store.

Static constraints have a downside. They can be too rigid for small teams. In a team of three people, a strict static rule may make it impossible to cover absences. One person may legitimately need both roles at different times. Static separation would deny that need entirely and push the team toward risky workarounds such as shared accounts.

A dynamic constraint is checked when roles are activated. Dynamic separation of duties allows a user to hold both conflicting roles but prevents both from being active in one session. The user might activate `Payment Creator` in the morning and `Payment Approver` in the afternoon, with a clear audit event marking the switch. The combination never exists at the moment a decision is made.

Dynamic constraints solve the small-team problem but leave a residual risk. The user still holds both roles. If an attacker compromises the session while the approver role is active, the attacker has approval power. If the user makes a mistake while switching, the wrong role may be active. The control is weaker than static separation but more usable. Many organizations accept it for lower-value transactions and require static separation for high-value ones.

The choice between static and dynamic is a risk decision, not a technical preference. Document the reason for each choice so that a later reviewer can judge whether it remains appropriate.

## Types of Constraints

Several concrete constraint types appear in most RBAC implementations.

Mutual exclusion is the best known. Two roles are declared incompatible, so a user may not hold both, or may not activate both, depending on whether the rule is static or dynamic. Mutual exclusion can apply to permissions as well as roles. Two permissions may be declared incompatible so that no single role may contain both.

Cardinality constraints limit counts. A system may allow at most one administrative role per user, or at most five active roles per session. Cardinality keeps the effective permission set small and predictable. It also limits the damage of a compromised session because fewer powerful roles are live at once.

Prerequisite constraints require one role before another. A user must hold `Approver` before being assigned `Senior Approver`. Prerequisites encode training or experience requirements and help keep hierarchies consistent. They should be checked on assignment, because checking them only at activation allows an invalid assignment to sit unnoticed.

Temporal constraints restrict when a role may be active. A role may be valid only during business hours or only for a limited number of days after assignment. Temporal constraints are a bridge to ABAC, because they depend on environment attributes such as time. Hybrid models use RBAC for the role and attributes for the condition.

Tenant constraints keep roles within a boundary. A role assigned in one tenant must not be effective in another. This is not always called a constraint, but it behaves like one: it restricts a relation and must be checked at assignment, activation, and decision time. [[32-Multi-Tenant-Access-Checks]] covers this pattern.

## The Decision Flow with Constraints

The diagram below shows where constraints enter the normal RBAC flow. Static checks occur at assignment. Dynamic checks occur at activation. Both feed the decision function through the active role set.

```mermaid
flowchart TD
  REQ["Assignment request"] --> SC{"Static constraint check"}
  SC -- "reject" --> DENY1["Assignment denied"]
  SC -- "accept" --> STORE["Write assignment"]
  STORE --> ACT["Activation request"]
  ACT --> DC{"Dynamic constraint check"}
  DC -- "reject" --> DENY2["Activation denied"]
  DC -- "accept" --> SESS["Add role to session"]
  SESS --> DEC["Decision function"]
  DEC --> OUT["Permit or deny"]
```

Read the diagram from top to bottom. An assignment request is tested against static constraints before it is stored. If the roles conflict, the assignment is denied and nothing is written. After storage, an activation request is tested against dynamic constraints. A conflict at this point denies activation but leaves the assignment intact. Only roles that pass both checks reach the session and therefore the decision function.

The two denial points produce different audit events and different messages to the user. An assignment denial is an administrative event. An activation denial is a session event. Both should be logged with the conflicting role identifiers so that a reviewer can understand the rule that fired.

## Implementation Example

The example below models both kinds of constraint in Python. It is a lab implementation. A production system would enforce constraints inside database transactions to prevent race conditions.

```python
STATIC_EXCLUSIONS = {
    "payment_creator": {"payment_approver"},
    "payment_approver": {"payment_creator"},
}

DYNAMIC_EXCLUSIONS = {
    "payment_creator": {"payment_approver"},
    "payment_approver": {"payment_creator"},
    "auditor": {"payment_creator"},
}

MAX_ACTIVE_ROLES = 5

def check_static_assignment(user_id, role_id, assignments):
    held = {a["role_id"] for a in assignments if a["user_id"] == user_id}
    for conflict in STATIC_EXCLUSIONS.get(role_id, set()):
        if conflict in held:
            return False, f"conflicts with assigned role {conflict}"
    return True, "ok"

def check_dynamic_activation(session, role_id):
    if role_id not in session.active_roles and \
            len(session.active_roles) >= MAX_ACTIVE_ROLES:
        return False, "maximum active roles reached"
    for conflict in DYNAMIC_EXCLUSIONS.get(role_id, set()):
        if conflict in session.active_roles:
            return False, f"conflicts with active role {conflict}"
    return True, "ok"
```

The static check looks at assigned roles. The dynamic check looks at active roles in the session and also enforces a cardinality limit. Notice that the static exclusion map contains the creator and approver pair, while the dynamic map adds the auditor pair. This allows a user to hold auditor and creator roles but not activate both at once, which supports review work without combining powers.

Illustrative use:

```python
assignments = [{"user_id": "u-3001", "role_id": "payment_creator"}]
print(check_static_assignment("u-3001", "payment_approver", assignments))
```

The expected output format is a tuple with a boolean and a reason string, such as `False conflicts with assigned role payment_creator`. This output is illustrative and has not been executed here. The code is `NOT_TESTED`.

A production implementation must avoid a time-of-check to time-of-use gap. If two requests assign conflicting roles at the same moment, both may pass the check before either write completes. Use a database transaction with a lock on the user's assignment rows, or express the exclusion as a database constraint. Cache invalidation is also required, because a cached role set may hide a newly assigned conflicting role.

## A Synthetic Case Study

Consider a synthetic finance application with four roles. `Payment Creator` raises payments. `Payment Approver` releases them. `Auditor` reads all records. `Finance Manager` holds oversight duties.

The organization first tries static separation between creator and approver. This works for the main team but fails during holidays, because a small office cannot cover both duties with separate people. The team then switches to dynamic separation. Users may hold either or both roles, but a session cannot activate both. A policy requires that approver activation uses step-up authentication. Each activation is logged with a reason.

The auditor role is allowed alongside either role but not active with them. An auditor who needs to investigate a payment activates the auditor role in a separate session. This prevents the same session from both changing a payment and auditing the change. The finance manager role inherits read permissions from the auditor role through the hierarchy, but the manager role is declared non-inheritable for the approval permission. This prevents every manager from becoming an approver by inheritance.

After six months, the review team notices that several users hold both creator and approver roles permanently. The dynamic control prevented simultaneous use, but the standing combination created an expectation that anyone could approve. The team adds an expiry to dual assignments and requires a fresh approval every ninety days. This change reduced the standing combinations and made the remaining ones visible.

The lesson is that a constraint controls a specific risk. It does not remove the need to manage assignments. Dynamic separation allowed a necessary arrangement, but without lifecycle management the exception became normal.

## Security Analysis

Constraints protect against fraud and error, but they create their own risks.

The first risk is incomplete coverage. A constraint may exist in the application interface but not in the application programming interface. An attacker can call the interface directly and bypass the check. All enforcement must sit at the same trust boundary as the decision function.

The second risk is hierarchy leakage. A role may not conflict directly with another role, yet one may inherit a permission that creates the conflict. Constraint evaluation must use effective permission sets as well as role identifiers. A safe implementation computes the closure of the hierarchy before applying exclusion rules.

The third risk is exception creep. Every organization needs exceptions. If exceptions are permanent and undocumented, the constraint becomes decorative. Time boundaries, named approvers, and mandatory reasons keep exceptions visible.

The fourth risk is denial of service through strict cardinality. If a legitimate emergency requires six active roles and the limit is five, staff may share accounts to work around the rule. Shared accounts destroy accountability. Set limits that match real work and monitor denials to detect rigid rules.

The fifth risk is information leakage through error messages. A denial that names the conflicting role tells a user which role to seek. Keep detailed reasons in the audit log and return a generic message to the client.

Residual risk remains even with perfect enforcement. A constraint cannot detect collusion between two people, and it cannot prevent misuse of a role that a person legitimately holds. Pair SoD with transaction monitoring, anomaly detection, and periodic review.

## Common Mistakes

A common mistake is defining mutual exclusion only in a policy document. If the system does not check it, the rule does not exist. Write constraints as data that the authorization engine can read.

Another mistake is applying static separation everywhere. Overly strict rules encourage workarounds that are worse than the risk they address. Use dynamic separation where the business need is occasional and static separation where the risk is high.

A third mistake is forgetting hierarchies. A senior role that inherits two conflicting permissions is a violation even if no user holds both roles directly. Check constraints after computing inherited permissions.

A fourth mistake is ignoring expiry. A temporary dual assignment that never expires becomes a permanent exception. Make expiry mandatory and enforce it automatically.

A fifth mistake is placing the constraint check in the user interface only. Buttons may be hidden, but direct requests still reach the server. Enforce constraints in the server-side authorization layer.

## Separation of Duties in Regulated Environments

Many regulated industries treat separation of duties as a mandatory control rather than an optional design choice. Financial reporting rules often require that the person who prepares a statement is not the person who approves it. Healthcare privacy rules may require that access to sensitive records is reviewed by someone who did not grant it. Procurement standards commonly require at least two independent approvals for contracts above a value threshold. In each case the regulator is concerned with the same failure mode: a single individual with unchecked power over a valuable asset.

An RBAC implementation can encode these requirements, but it cannot interpret them automatically. The organization must first translate the regulation into concrete role pairs and thresholds. That translation is a governance activity, not a programming task. A compliance analyst decides that `Statement Preparer` and `Statement Approver` are incompatible. An engineer then records that decision in the exclusion map. If the translation is wrong, the technical control is perfectly enforced but still non-compliant.

Auditors usually ask for two kinds of evidence. The first is design evidence: a document showing which roles are incompatible and why. The second is operating evidence: logs showing that the system rejected attempts to combine those roles, or a report showing that no user holds both. RBAC systems can produce the second kind easily if assignment checks are logged. Many teams fail the audit because they only have the policy document and no evidence that the system enforces it.

Regulated environments also need a process for emergency access. An incident may require one person to perform both duties. The acceptable pattern is to grant a time-bounded exception with a documented reason, a named approver, and full transaction logging. After the incident, a reviewer examines every action taken under the exception. This preserves the business goal of separation while acknowledging that real emergencies do not wait for a committee.

## Technical and Operational Controls

It is useful to distinguish technical separation from operational separation. Technical separation is enforced by software. The system refuses to assign two roles or refuses to activate them together. Operational separation is enforced by process. Two people sign a form, or a supervisor reviews a list of actions after the fact.

Technical separation is stronger because it cannot be bypassed by forgetfulness. It is also rigid and can block legitimate work. Operational separation is flexible and can handle unusual cases, but it relies on people following the process and on someone actually reading the review evidence.

A mature design uses both. Technical constraints handle common, repeatable conflicts such as creator and approver. Operational review handles exceptions and rare combinations. The logs from the technical system feed the operational review, so the reviewer starts with facts rather than memory. For example, every activation of a privileged role can generate a weekly report sent to the role owner. The owner looks for activations without a matching change record or incident ticket.

One practical rule is to automate anything that happens more than a few times a week. Manual review does not scale to hundreds of events and becomes a rubber stamp. If a combination is common enough to need frequent exceptions, the constraint or the role design should be changed. Persistent exceptions are a signal that the model does not match the work.

## Representing Constraints as Data

Constraints should live in structured data that the authorization engine can load, not in source code that only a developer can change. A simple representation records the kind of constraint, the roles involved, the scope, and whether it is static or dynamic.

```json
{
  "constraints": [
    {
      "id": "sod-payment",
      "type": "mutual_exclusion",
      "enforcement": "static",
      "roles": ["payment_creator", "payment_approver"],
      "scope": "tenant",
      "reason": "Prevent single-person payment fraud"
    },
    {
      "id": "sod-audit",
      "type": "mutual_exclusion",
      "enforcement": "dynamic",
      "roles": ["auditor", "payment_creator"],
      "scope": "session",
      "reason": "Prevent simultaneous change and review"
    },
    {
      "id": "max-active",
      "type": "cardinality",
      "enforcement": "dynamic",
      "max_active_roles": 5,
      "scope": "session",
      "reason": "Limit exposure in one session"
    }
  ]
}
```

The `scope` field matters in multi-tenant systems. A constraint scoped to a tenant applies only within that tenant, so a user may hold conflicting roles in different customers as long as they are never combined inside one customer. A global constraint applies everywhere. Choosing the wrong scope either blocks legitimate cross-tenant work or permits a conflict inside a tenant.

Constraint data should be versioned. When a rule changes, the system should record which version was active at the time of each decision. Without versioning, an auditor cannot tell whether a past assignment was valid under the rules that existed then. Versioning also supports testing, because a new rule can be evaluated against historical assignments before it is activated.

## Testing Constraints Before Deployment

A new constraint can break legitimate work if it is deployed without analysis. The safest approach is to run it in report-only mode for a period. In that mode the system records what would have been denied but does not actually deny anything. Administrators examine the results and adjust the rule or the affected assignments.

Report-only mode is not the same as enforcement. It must never be left on indefinitely by accident. A configuration flag with an expiry and a named owner prevents that. Once the rule is enforced, a small set of regression tests should confirm that the intended conflicts are still blocked. Tests include a positive case where two safe roles are combined, a negative case where the excluded pair is rejected, a hierarchy case where the conflict arrives through inheritance, and a tenant case where the same pair in another tenant is allowed.

Tests must also cover concurrency. Two simultaneous assignment requests should not both succeed when they create a conflict. A single-threaded test will miss this. Use a test that fires both requests at once and assert that at most one assignment is written.

## Closing Perspective

Constraints are the point where an abstract access model meets real business risk. They are simple to describe and surprisingly easy to get wrong, because they interact with hierarchies, sessions, tenants, and exceptions. Keep the rules as data, evaluate them against effective roles, and treat every emergency exception as an event that will be reviewed later. A constraint that nobody can explain will eventually be bypassed.

One further point is worth keeping in view. Separation of duties protects an organization from the mistakes and the dishonesty of a single insider. It does not protect against two people who choose to act together. That is why transaction monitoring and audit review remain necessary even when every constraint is enforced perfectly. Constraints narrow the opportunity; they do not remove the need for detection.

## Summary

> [!important]+ Key points to remember
> >
> Constraints restrict role assignment and activation. Static separation of duties blocks conflicting assignments; dynamic separation blocks conflicting activations in one session. Check constraints against effective roles, include tenants, use transactions, and give every exception a short expiry.

## Related Notes

- [[01-RBAC-Fundamentals]] — the base model.
- [[04-Role-Hierarchy]] — inheritance and its effect on constraints.
- [[08-Constrained-RBAC]] — the formal view of constrained RBAC.
- [[03-Role-Assignment-and-Activation]] — where checks occur in the lifecycle.
- [[11-Role-Lifecycle-and-Certification]] — governance of exceptions.

## References

- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020, errata 10 December 2020. Accessed 2026-11-27.
- [NIST Role Based Access Control project](https://csrc.nist.gov/projects/role-based-access-control) — NIST. Archived project; updated 4 March 2026. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
- [SP 800-162, Guide to Attribute Based Access Control (ABAC) Definition and Considerations](https://csrc.nist.gov/pubs/sp/800/162/upd2/final) — NIST. January 2014, updated 2 August 2019. Accessed 2026-11-27.
- [XACML Version 3.0 Core Specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS Standard. 22 January 2013. Accessed 2026-11-27.
- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. 2021. Accessed 2026-11-27.
