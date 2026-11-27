---
title: Use Case and Complexity Comparison
module: Identity and Access Management
category: Comparison
difficulty: Intermediate
tags:
  - identity-and-access-management
  - authorization
  - comparison
  - complexity
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/162/upd2/final
  - https://csrc.nist.gov/projects/role-based-access-control
---

# Use Case and Complexity Comparison

> [!info]+ Key idea
>
> Authorization models differ in what they express and how much they cost to operate. Choose the simplest model that covers the real rules. Complexity that is not used becomes a source of error rather than security.

> [!note]+ Scope
> >
> This note compares RBAC, ABAC, and hybrids by scenario. It does not repeat the formal model descriptions in [[06-Core-RBAC-Model]] or [[12-ABAC-Fundamentals]].

## Introduction

The question "which authorization model should we use" rarely has a single answer for an entire organization. A large enterprise may use RBAC for application access, ABAC for data sharing, and attribute-driven assignment for provisioning. The right approach is to match each use case to a model and to understand the operational cost of each choice.

Complexity has three dimensions. The first is expression complexity: how hard is it to write the rules. The second is data complexity: how many facts must be collected and kept current. The third is verification complexity: how hard is it to prove that the rules produce the intended decisions. RBAC scores well on all three when job functions are stable. ABAC scores well on expression when conditions vary, but poorly on data and verification.

A model that is too simple leads to workarounds. Teams create many roles to express conditions, or they hard-code checks outside the model. A model that is too complex leads to mistakes because nobody can predict the result of a change. The goal is the smallest model that expresses the rules and can be reviewed.

## Scenario Comparison

The following scenarios show how the choice changes with the problem.

A small internal application has six job functions and no contextual rules. RBAC is the clear choice. Six roles with clear permission sets are easy to review. ABAC would add policy infrastructure without adding expression.

A document management system must restrict documents by department and classification. RBAC can work if departments are few and stable, using one role per department and classification. ABAC is better if departments change often or documents carry multiple labels. A hybrid is often best: a base reader role plus department and classification conditions.

A healthcare system must enforce that clinicians read only their patients' records during working hours from managed devices. ABAC or a hybrid is necessary. A role-only design would require roles per department and per time window, which is not maintainable.

A financial system must enforce separation of duties between creating and approving payments. RBAC with constraints is the natural fit because the conflict is structural. Attributes could express it, but the exclusion is clearer as a role constraint.

A multi-tenant software service must prevent users from accessing another tenant's data. This is a hybrid. A tenant-scoped role assignment provides the structural rule, and a tenant attribute check at the decision point provides defence in depth. [[32-Multi-Tenant-Access-Checks]] covers this.

A cross-organizational research collaboration must share data under agreements that vary by project and data label. Standardized ABAC is the best fit because policies can be exchanged and enforced by different organizations.

## Complexity Dimensions

Expression complexity measures how many rules are needed and how readable they are. RBAC expressions are role membership checks, which are short. ABAC expressions are attribute conditions, which can be long and interacting. A hybrid splits the difference.

Data complexity measures the facts required. RBAC needs user-role and permission-role rows. ABAC needs attribute values from several sources, kept current. A hybrid needs both.

Verification complexity measures the effort to prove correctness. RBAC can be verified by listing effective permissions per role. ABAC requires a decision table over attribute combinations, which grows exponentially with the number of conditions.

Operational complexity measures the day-to-day work. RBAC operations are assignments and role edits. ABAC operations are policy edits and attribute corrections. A hybrid requires both skill sets.

Performance complexity measures decision latency. RBAC decisions are local table lookups. ABAC decisions may involve remote calls. Caching mitigates this but adds invalidation logic.

## Cost of Errors

The cost of an error differs by model. An incorrect RBAC assignment usually affects one user. An incorrect role definition affects everyone holding that role. An incorrect ABAC policy may affect every user and resource that matches its target. An incorrect attribute value may affect many decisions silently.

This asymmetry argues for strong change control on shared artifacts. Role definitions and policies need review and testing. Attribute sources need integrity controls. Individual assignments need approval but have smaller blast radius.

A useful rule is to apply more protection to artifacts with wider reach. A role definition change that affects a thousand users deserves more scrutiny than an assignment change for one user. A policy change at the top of a policy set deserves more scrutiny than a change to one rule.

## Decision Factors

Several questions help choose a model.

How many distinct job functions exist? If the number is small and stable, RBAC is enough.

Do rules depend on resource properties or context? If yes, ABAC or a hybrid is needed.

How often do conditions change? Frequent change favours attributes over roles.

How trustworthy are attribute sources? If sources are weak, RBAC is safer.

How important is audit simplicity? RBAC provides it more easily.

Must policies be shared with other organizations? Standardized ABAC helps.

What expertise is available? ABAC requires policy authors and testers.

What is the performance requirement? RBAC is faster.

The answers rarely point to a pure model. A hybrid is usually the practical result.

## Migration Cost

Moving between models has a cost that is often underestimated. Migrating from RBAC to a hybrid usually means adding attribute checks to existing roles. This is incremental and low risk if decisions are compared in parallel.

Migrating from ABAC to RBAC means converting conditions into roles. If conditions include time or device state, this is impossible without a hybrid. Teams attempting a pure RBAC conversion often produce an explosion of narrow roles.

Migrating from pure RBAC to pure ABAC means rewriting all permissions as policies and populating attributes for every subject and object. This is a major program, not a configuration change.

Parallel running is the safest migration technique. The new model evaluates decisions in report-only mode, differences are investigated, and only then does enforcement switch. [[22-RBAC-vs-ABAC]] discusses this further.

## Documentation Requirements

Each model needs different documentation. RBAC needs a role catalog with names, purposes, owners, permissions, and constraints. ABAC needs an attribute registry, a policy catalogue, and decision tables. A hybrid needs both and a statement of which model owns each condition.

Documentation is not decoration. It is the artifact that reviewers and incident responders use. A model without current documentation cannot be audited reliably.

## Common Mistakes

A common mistake is selecting a model based on fashion rather than requirements.

Another is using ABAC for structural rules that RBAC expresses clearly.

A third is using RBAC for contextual rules and accepting role explosion.

A fourth is underestimating attribute governance.

A fifth is migrating without parallel comparison.

## Summary

> [!important]+ Key points to remember
> >
> Choose the simplest model that expresses the real rules. RBAC fits stable job functions. ABAC fits contextual and cross-domain rules. Hybrids keep roles for structure and attributes for conditions. Consider expression, data, verification, and operational complexity before deciding.

## Related Notes

- [[22-RBAC-vs-ABAC]] — direct model comparison.
- [[23-Hybrid-RBAC-ABAC]] — hybrid patterns.
- [[09-Role-Engineering]] — controlling role complexity.
- [[10-Role-Mining-and-Explosion]] — a common complexity failure.

## Detailed Scenario Analysis

To see how the selection method works in practice, consider four detailed scenarios. Each one has different requirements, and each one leads to a different design. The scenarios are synthetic and use no real data.

The first scenario is an internal expense application with five job functions: employee, approver, finance clerk, auditor, and administrator. Employees submit expenses, approvers approve them within a limit, finance clerks process payments, auditors read records, and administrators manage users. There are no time-based or device-based rules. A RBAC design with five roles and clear permission sets handles this completely. Adding attributes would provide no benefit and would introduce new sources of data to maintain. The review artifact is a short role catalogue, and an auditor can understand it in minutes.

The second scenario is a document repository used across several departments. Documents carry a department and a classification label. Users may read documents in their own department, and only users with a higher clearance may read confidential documents. The organization has eight departments and three classification levels. A pure RBAC design would need at least twenty-four roles to cover the combinations, and a new department would add three more. An ABAC design expresses the rule with two attribute comparisons and no new roles when a department is added. A hybrid is better still: a base reader role provides the structural authority, and the two conditions constrain it. This is the clearest case for attributes.

The third scenario is a clinical records system. Clinicians may read records of patients assigned to their care team, during working hours, from a managed device. This combines a relationship attribute, a time condition, and a device condition. A role-only design cannot express any of the three without an explosion of narrow roles. ABAC is necessary. The organization already has authoritative sources for care team assignments and device posture, so the data work is manageable. A hybrid keeps a clinician role as the base authority.

The fourth scenario is a financial control requiring that the person who creates a payment cannot approve it. This is a structural conflict between two duties. RBAC with a static or dynamic exclusion expresses it directly and is easy to audit. ABAC could express the same rule with a comparison between subject identifier and object creator, but the rule is really about roles, and a constraint is clearer. The best design uses role constraints for the structural conflict and attributes only for the approval limit.

## Estimating Verification Effort

The number of test cases needed to verify a policy grows with the number of independent conditions. A policy with one condition needs two cases. A policy with three conditions may need eight cases to cover all combinations, and more if the conditions interact. A policy with ten conditions may need hundreds. A team that cannot maintain a test suite of that size should simplify the policy.

RBAC verification is simpler because the input space is smaller. For each role, compute the effective permission set and confirm it matches the role's purpose. For each assignment, confirm the user still needs the role. The review is linear in the number of roles and users, not exponential in the number of conditions.

This difference is often the deciding factor for teams with limited testing maturity. ABAC offers more expression, but the team must be able to prove that the expression is correct. If it cannot, a smaller RBAC model is safer even if it requires a few more roles.

## Cost of Attribute Sourcing

When estimating ABAC cost, list every attribute the policy needs and identify its source. If the source already exists with strong governance, the cost is low. If a new source must be built, the cost may exceed the entire authorization project. A policy that needs a risk score requires a risk engine with explainability and monitoring. A policy that needs device posture requires a device management service with revocation. These are substantial programs.

RBAC also depends on data, but the data is the role catalog and assignment table, which the authorization system owns. There is no dependency on external sources. This is a real advantage for teams without a mature identity data infrastructure.

## Migration Path

Most systems do not start from a clean choice. They start with an existing model and a new requirement. A safe migration uses parallel evaluation. Implement the new model alongside the old one, log decisions from both, and compare them for a period. Investigate every difference. Differences usually reveal a missing condition, an incorrect attribute, or a role that was broader than anyone realised.

After the differences are resolved, switch enforcement to the new model while keeping the old path available for rollback. Monitor denial rates and user reports for a defined period. Then remove the old path. This process is slower than a direct switch, but it prevents the most common migration failure: silently granting or denying access that was previously correct.

## Reviewing the Choice Periodically

The model choice should be revisited when requirements change significantly. A system that began with five roles may later serve hundreds of customers. A policy set that began with two conditions may grow to twenty. Record the original decision and the reasons, then review it annually or when a major change is proposed.

Signals that a change is needed include a role count that grows faster than the user population, frequent exceptions, a policy set that cannot be explained in a short meeting, and repeated incidents caused by stale attributes. Each signal points to a specific mismatch between the model and the requirements.


## Detailed Scenario Analysis

To see how the selection method works in practice, consider four detailed scenarios. Each one has different requirements, and each one leads to a different design. The scenarios are synthetic and use no real data.

The first scenario is an internal expense application with five job functions: employee, approver, finance clerk, auditor, and administrator. Employees submit expenses, approvers approve them within a limit, finance clerks process payments, auditors read records, and administrators manage users. There are no time-based or device-based rules. A RBAC design with five roles and clear permission sets handles this completely. Adding attributes would provide no benefit and would introduce new sources of data to maintain. The review artifact is a short role catalogue, and an auditor can understand it in minutes.

The second scenario is a document repository used across several departments. Documents carry a department and a classification label. Users may read documents in their own department, and only users with a higher clearance may read confidential documents. The organization has eight departments and three classification levels. A pure RBAC design would need at least twenty-four roles to cover the combinations, and a new department would add three more. An ABAC design expresses the rule with two attribute comparisons and no new roles when a department is added. A hybrid is better still: a base reader role provides the structural authority, and the two conditions constrain it. This is the clearest case for attributes.

The third scenario is a clinical records system. Clinicians may read records of patients assigned to their care team, during working hours, from a managed device. This combines a relationship attribute, a time condition, and a device condition. A role-only design cannot express any of the three without an explosion of narrow roles. ABAC is necessary. The organization already has authoritative sources for care team assignments and device posture, so the data work is manageable. A hybrid keeps a clinician role as the base authority.

The fourth scenario is a financial control requiring that the person who creates a payment cannot approve it. This is a structural conflict between two duties. RBAC with a static or dynamic exclusion expresses it directly and is easy to audit. ABAC could express the same rule with a comparison between subject identifier and object creator, but the rule is really about roles, and a constraint is clearer. The best design uses role constraints for the structural conflict and attributes only for the approval limit.

## Estimating Verification Effort

The number of test cases needed to verify a policy grows with the number of independent conditions. A policy with one condition needs two cases. A policy with three conditions may need eight cases to cover all combinations, and more if the conditions interact. A policy with ten conditions may need hundreds. A team that cannot maintain a test suite of that size should simplify the policy.

RBAC verification is simpler because the input space is smaller. For each role, compute the effective permission set and confirm it matches the role's purpose. For each assignment, confirm the user still needs the role. The review is linear in the number of roles and users, not exponential in the number of conditions.

This difference is often the deciding factor for teams with limited testing maturity. ABAC offers more expression, but the team must be able to prove that the expression is correct. If it cannot, a smaller RBAC model is safer even if it requires a few more roles.

## Cost of Attribute Sourcing

When estimating ABAC cost, list every attribute the policy needs and identify its source. If the source already exists with strong governance, the cost is low. If a new source must be built, the cost may exceed the entire authorization project. A policy that needs a risk score requires a risk engine with explainability and monitoring. A policy that needs device posture requires a device management service with revocation. These are substantial programs.

RBAC also depends on data, but the data is the role catalog and assignment table, which the authorization system owns. There is no dependency on external sources. This is a real advantage for teams without a mature identity data infrastructure.

## Migration Path

Most systems do not start from a clean choice. They start with an existing model and a new requirement. A safe migration uses parallel evaluation. Implement the new model alongside the old one, log decisions from both, and compare them for a period. Investigate every difference. Differences usually reveal a missing condition, an incorrect attribute, or a role that was broader than anyone realised.

After the differences are resolved, switch enforcement to the new model while keeping the old path available for rollback. Monitor denial rates and user reports for a defined period. Then remove the old path. This process is slower than a direct switch, but it prevents the most common migration failure: silently granting or denying access that was previously correct.

## Reviewing the Choice Periodically

The model choice should be revisited when requirements change significantly. A system that began with five roles may later serve hundreds of customers. A policy set that began with two conditions may grow to twenty. Record the original decision and the reasons, then review it annually or when a major change is proposed.

Signals that a change is needed include a role count that grows faster than the user population, frequent exceptions, a policy set that cannot be explained in a short meeting, and repeated incidents caused by stale attributes. Each signal points to a specific mismatch between the model and the requirements.


## Detailed Scenario Analysis

To see how the selection method works in practice, consider four detailed scenarios. Each one has different requirements, and each one leads to a different design. The scenarios are synthetic and use no real data.

The first scenario is an internal expense application with five job functions: employee, approver, finance clerk, auditor, and administrator. Employees submit expenses, approvers approve them within a limit, finance clerks process payments, auditors read records, and administrators manage users. There are no time-based or device-based rules. A RBAC design with five roles and clear permission sets handles this completely. Adding attributes would provide no benefit and would introduce new sources of data to maintain. The review artifact is a short role catalogue, and an auditor can understand it in minutes.

The second scenario is a document repository used across several departments. Documents carry a department and a classification label. Users may read documents in their own department, and only users with a higher clearance may read confidential documents. The organization has eight departments and three classification levels. A pure RBAC design would need at least twenty-four roles to cover the combinations, and a new department would add three more. An ABAC design expresses the rule with two attribute comparisons and no new roles when a department is added. A hybrid is better still: a base reader role provides the structural authority, and the two conditions constrain it. This is the clearest case for attributes.

The third scenario is a clinical records system. Clinicians may read records of patients assigned to their care team, during working hours, from a managed device. This combines a relationship attribute, a time condition, and a device condition. A role-only design cannot express any of the three without an explosion of narrow roles. ABAC is necessary. The organization already has authoritative sources for care team assignments and device posture, so the data work is manageable. A hybrid keeps a clinician role as the base authority.

The fourth scenario is a financial control requiring that the person who creates a payment cannot approve it. This is a structural conflict between two duties. RBAC with a static or dynamic exclusion expresses it directly and is easy to audit. ABAC could express the same rule with a comparison between subject identifier and object creator, but the rule is really about roles, and a constraint is clearer. The best design uses role constraints for the structural conflict and attributes only for the approval limit.

## Estimating Verification Effort

The number of test cases needed to verify a policy grows with the number of independent conditions. A policy with one condition needs two cases. A policy with three conditions may need eight cases to cover all combinations, and more if the conditions interact. A policy with ten conditions may need hundreds. A team that cannot maintain a test suite of that size should simplify the policy.

RBAC verification is simpler because the input space is smaller. For each role, compute the effective permission set and confirm it matches the role's purpose. For each assignment, confirm the user still needs the role. The review is linear in the number of roles and users, not exponential in the number of conditions.

This difference is often the deciding factor for teams with limited testing maturity. ABAC offers more expression, but the team must be able to prove that the expression is correct. If it cannot, a smaller RBAC model is safer even if it requires a few more roles.

## Cost of Attribute Sourcing

When estimating ABAC cost, list every attribute the policy needs and identify its source. If the source already exists with strong governance, the cost is low. If a new source must be built, the cost may exceed the entire authorization project. A policy that needs a risk score requires a risk engine with explainability and monitoring. A policy that needs device posture requires a device management service with revocation. These are substantial programs.

RBAC also depends on data, but the data is the role catalog and assignment table, which the authorization system owns. There is no dependency on external sources. This is a real advantage for teams without a mature identity data infrastructure.

## Migration Path

Most systems do not start from a clean choice. They start with an existing model and a new requirement. A safe migration uses parallel evaluation. Implement the new model alongside the old one, log decisions from both, and compare them for a period. Investigate every difference. Differences usually reveal a missing condition, an incorrect attribute, or a role that was broader than anyone realised.

After the differences are resolved, switch enforcement to the new model while keeping the old path available for rollback. Monitor denial rates and user reports for a defined period. Then remove the old path. This process is slower than a direct switch, but it prevents the most common migration failure: silently granting or denying access that was previously correct.

## Reviewing the Choice Periodically

The model choice should be revisited when requirements change significantly. A system that began with five roles may later serve hundreds of customers. A policy set that began with two conditions may grow to twenty. Record the original decision and the reasons, then review it annually or when a major change is proposed.

Signals that a change is needed include a role count that grows faster than the user population, frequent exceptions, a policy set that cannot be explained in a short meeting, and repeated incidents caused by stale attributes. Each signal points to a specific mismatch between the model and the requirements.

## References

- [SP 800-162, Guide to Attribute Based Access Control (ABAC) Definition and Considerations](https://csrc.nist.gov/pubs/sp/800/162/upd2/final) — NIST. January 2014, updated 2 August 2019. Accessed 2026-11-27.
- [NIST Role Based Access Control project](https://csrc.nist.gov/projects/role-based-access-control) — NIST. Archived project; updated 4 March 2026. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020, errata 10 December 2020. Accessed 2026-11-27.
- [XACML Version 3.0 Core Specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS Standard. 22 January 2013. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
