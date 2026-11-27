---
title: IAM and ISO 27001
module: Identity and Access Management
category: Integration
difficulty: Intermediate
tags:
  - identity-and-access-management
  - integration
  - iso-27001
  - governance
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - ISO/IEC 27001:2022
  - ISO/IEC 27002:2022
  - ISO/IEC 27005
---

# IAM and ISO 27001

> [!info]+ Key idea
>
> ISO 27001 is a standard for an information security management system. IAM is the discipline that implements many of its access-control requirements. The standard asks for risk-based controls and evidence; IAM supplies the identities, roles, approvals, reviews, and logs that make those controls work.

> [!warning]+ Authorized practice
>
> Use synthetic identities and a lab environment when modeling controls. Never place real audit evidence, personal data, or production access lists in a note. This note does not provide certification advice.

## 1. Introduction

ISO/IEC 27001 is an international standard for establishing, implementing, maintaining, and continually improving an information security management system (ISMS). The current edition is ISO/IEC 27001:2022. ISO/IEC 27002:2022 provides a code of practice for the controls. Identity and access management appears in the standard as a set of controls about user registration, access rights, authentication, and review.

IAM is the discipline that governs digital identities across their lifecycle. [[09-Enterprise-IAM-Architecture]] introduces IAM architecture, and [[24-Identity-Governance-and-Administration]] introduces governance. The standard and the discipline fit together because both are management-oriented: they care about policy, ownership, evidence, and continual improvement. [[17-IAM-and-ISO-27001]] places the pair in the integration map.

This note connects IAM to the standard without duplicating the framework material in `12-Security-Standards-and-Frameworks/`. It uses path text for that domain. It focuses on the control themes that IAM implements, the evidence an ISMS expects, and the risk-based way to select controls.

## 2. Definitions and Boundaries

An information security management system is a management framework that applies risk-based controls to protect information. ISO 27001 defines requirements for such a system. A control is a measure that reduces risk. ISO 27002 provides guidance on implementing controls. A statement of applicability records which controls apply and why. An ISMS audit examines whether the system works in practice.

IAM implements controls through identities, accounts, roles, authentication policies, approval workflows, and review processes. [[01-Digital-Identity]] defines identity. [[12-Role-Based-Access-Control]] explains roles. [[28-Access-Request-and-Approval-Workflows]] covers approvals. [[25-Access-Review-and-Certification]] covers review.

> [!note+] Standard versus discipline
>
> ISO 27001 is a management system standard. ISO 27002 gives control guidance. IAM is a security discipline that implements identity controls. A certificate covers a management system, not a technology. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the categories.

### 2.1 Control Themes Relevant to IAM

| Theme | IAM implementation | Typical evidence |
|---|---|---|
| User registration and de-registration | Joiner and leaver processes | Account creation and removal records |
| User access rights | Role assignment and provisioning | Approval and assignment records |
| Secure authentication | MFA and password policy | Authentication logs and factor records |
| Access review | Certification campaigns | Review results and remediation |
| Privileged access | PAM controls | Checkout and session records |
| Access to source and systems | Directory and application controls | Access control configurations |

[[17-Joiner-Mover-Leaver]] covers the lifecycle. [[19-Provisioning-and-Role-Assignment]] covers assignment. [[01-MFA-Fundamentals]] covers factors. [[25-Access-Review-and-Certification]] covers certification. [[12-AD-and-PAM]] covers privileged access. [[24-Insecure-Default-Permissions]] covers configuration.

### 2.2 What ISO 27001 Does Not Specify

The standard does not specify identity protocols, token formats, or password hashing algorithms. [[04-OAuth-and-OIDC]], [[07-SAML-and-SSO]], and [[11-Argon2id-bcrypt-scrypt-PBKDF2]] cover those topics. It does not tell an organization exactly which role to create or which factor to require. It requires a risk-based decision and evidence that the decision is implemented. [[06-Identity-Proofing-and-Assurance]] and [[04-Authentication-Assurance-Levels]] explain how to make strength decisions.

ISO 27001 also does not replace technical standards. [[16-IAM-and-NIST-Digital-Identity]] covers NIST Digital Identity Guidelines. [[18-IAM-and-CIS-Controls]] covers concrete controls. [[19-IAM-and-OWASP-Broken-Access-Control]] covers application vulnerabilities. These sources complement rather than replace the management system.

## 3. Background and Evolution

The ISO 27000 family evolved from earlier information security management standards. ISO 27001:2013 was widely used, and ISO/IEC 27001:2022 is the current edition. The 2022 update aligned the standard with newer control guidance and updated the control structure. ISO/IEC 27002:2022 provides the code of practice for controls. ISO/IEC 27005 provides guidance on information security risk management.

IAM became more prominent in the standard over time because identity is now the primary access boundary. Cloud services, remote work, and third-party access mean that network location is no longer a reliable control. [[35-Zero-Trust-Identity-Principles]] explains the shift. [[09-Cloud-SSO]] and [[11-Identity-Broker]] show modern architectures. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why identity is a discipline and architecture rather than a single product.

The risk-based approach is central. An organization identifies assets and threats, decides which controls are needed, implements them, and reviews their effectiveness. [[06-Identity-Proofing-and-Assurance]] and [[05-Phishing-Resistance]] inform the strength decisions. [[24-Identity-Governance-and-Administration]] explains governance. [[25-Access-Review-and-Certification]] covers the review loop.

## 4. Architecture: The ISMS and IAM

The following diagram shows how an ISMS governs IAM controls.

```mermaid
flowchart TD
  CTX["Organizational context and scope"] --> RISK["Risk assessment"]
  RISK --> DEC["Risk treatment decision"]
  DEC --> SOA["Statement of applicability"]
  SOA --> POL["IAM policies and standards"]
  POL --> CTRL["IAM controls"]
  CTRL --> ID["Identity lifecycle"]
  CTRL --> AUTHN["Authentication policy"]
  CTRL --> AUTHZ["Authorization model"]
  CTRL --> REV["Access review"]
  CTRL --> AUD["Audit and monitoring"]
  ID --> EVID["Evidence records"]
  AUTHN --> EVID
  AUTHZ --> EVID
  REV --> EVID
  AUD --> EVID
  EVID --> IMP["Management review and improvement"]
  IMP --> RISK
```

The diagram shows the management loop. Risk assessment leads to control selection, controls produce evidence, and evidence feeds management review. [[24-Identity-Governance-and-Administration]] explains governance, and [[29-Identity-Audit-Trails]] covers the trail. [[20-Master-IAM-Architecture]] shows the technical architecture that implements the controls.

### 4.1 User Registration and De-registration

A management system expects a defined process for granting and removing access. IAM implements this through the joiner, mover, and leaver workflow. [[17-Joiner-Mover-Leaver]] explains the lifecycle. [[18-Account-Creation-and-Verification]] covers creation. [[19-Provisioning-and-Role-Assignment]] covers assignment. [[21-Suspension-and-Deprovisioning]] covers removal. [[22-Reconciliation-and-Orphaned-Accounts]] covers detection of gaps.

Evidence should show that a new account was requested, approved, created, and assigned the correct roles, and that a departed account was removed within the defined window. [[28-Access-Request-and-Approval-Workflows]] covers approval. [[29-Identity-Audit-Trails]] covers the trail. An ISMS audit will ask for these records, not a verbal assurance.

### 4.2 User Access Rights

Access rights should be based on a documented model. [[12-Role-Based-Access-Control]] and [[13-Attribute-Based-Access-Control]] explain models. [[13-AD-and-RBAC]] shows a directory implementation. [[26-Separation-of-Duties-and-Least-Privilege]] explains the governance goal. [[29-Deny-by-Default]] explains the engineering rule.

The standard expects that access is authorized, documented, and reviewed. [[30-Authorization-Testing]] covers testing. [[31-Authorization-Audit-Logging]] covers decision evidence. [[27-Entitlement-Management]] covers entitlements. A role with no owner violates the management expectation even if it works technically.

### 4.3 Secure Authentication

Authentication controls should be selected based on risk. [[01-Authentication-Fundamentals]] explains authentication. [[01-MFA-Fundamentals]] explains MFA. [[05-Phishing-Resistance]] explains factor strength. [[04-Authentication-Assurance-Levels]] explains assurance levels. [[16-IAM-and-NIST-Digital-Identity]] connects to NIST levels.

The standard does not require a specific factor, but it does require a considered decision and evidence that the decision is enforced. [[31-MFA-Fatigue-and-Replay]] covers replay. [[34-Weak-Recovery-Workflows]] covers recovery. [[10-Password-Reset-Security]] covers reset. An authentication control with a weak recovery path is not effective in practice.

```mermaid
flowchart LR
  REQ["Access request"] --> APP["Approval workflow"]
  APP -->|"approved"| PROV["Provisioning service"]
  PROV --> ID["Directory or identity store"]
  ID --> AUTHN["Authentication policy applies"]
  AUTHN --> SESS["Session with assurance"]
  SESS --> AUTHZ["Authorization decision"]
  REV["Periodic access review"] -->|"findings"| CH["Change or revoke"]
  CH --> ID
  LOG["Audit store"] -->|"evidence"| REV
```

The diagram shows the same controls as a sequence. Request, approval, provisioning, authentication, authorization, review, and change form a closed loop. [[21-End-to-End-Identity-Flow]] shows the full lifecycle sequence.

## 5. Security Analysis

### 5.1 Assets

The assets are identity records, role definitions, approval records, authentication logs, review results, and privileged session records. An attacker who changes a role definition can grant access while leaving the review record apparently correct. [[30-Excessive-Trust]] covers trust issues. [[49-AdminSDHolder-and-Security-Descriptors]] covers protected objects.

### 5.2 Threats and Mitigations

| Threat | Target | Mitigation |
|---|---|---|
| Orphaned accounts | Lifecycle | Reconciliation and leaver process |
| Unapproved access | Role assignment | Approval workflow |
| Weak authentication | Login | Risk-based factor policy |
| Review fatigue | Certification | Risk-ranked review scope |
| Log gaps | Evidence | Protected audit store |
| Privilege abuse | Admin accounts | PAM and session recording |

[[22-Reconciliation-and-Orphaned-Accounts]], [[28-Access-Request-and-Approval-Workflows]], [[31-MFA-Fatigue-and-Replay]], and [[12-AD-and-PAM]] cover these issues. [[17-Broken-Access-Control]] explains the application vulnerability class.

### 5.3 STRIDE View

Spoofing appears when a weak authentication control allows an attacker to claim an identity. Tampering targets role definitions and approval records. Repudiation is reduced by logs and signed approvals. Information disclosure appears when identity records or review reports leak. Denial of service can target the identity provider. Elevation of privilege appears when review fails to remove excess access. [[20-Horizontal-and-Vertical-Escalation]] explains the directions.

### 5.4 Residual Risk

A management system can be certified while an individual system remains weak. [[19-IAM-and-OWASP-Broken-Access-Control]] explains application-level failures that an ISMS may not catch. [[15-PAM-and-Zero-Trust]] explains why continuous evaluation is needed. [[32-Session-Hijacking-and-Token-Theft]] covers session theft. [[29-Identity-Audit-Trails]] covers evidence limits. Residual risk should be recorded and accepted by management.

## 6. Practical Implementation

### 6.1 Purpose

The example produces a synthetic access review record that supports the management-system evidence requirement. It uses no real identity data.

### 6.2 Prerequisites and Dependencies

Use Python 3.11 or later with no external packages. Values are synthetic.

### 6.3 Code

```python
import json
from dataclasses import dataclass, asdict

@dataclass(frozen=True)
class ReviewItem:
    user_id: str
    role: str
    last_used_days: int
    approved: bool

def review(items: list[ReviewItem]) -> dict:
    removals = [i.user_id for i in items if i.last_used_days > 90]
    approvals = [i.user_id for i in items if i.approved]
    return {
        "reviewed": len(items),
        "removal_candidates": removals,
        "approved_count": len(approvals),
    }

items = [
    ReviewItem("synthetic-user-01", "viewer", 20, True),
    ReviewItem("synthetic-user-02", "viewer", 120, False),
]
print(json.dumps(review(items), sort_keys=True))
```

### 6.4 Explanation

The function flags unused roles and counts approvals. [[25-Access-Review-and-Certification]] covers certification. [[23-Dormant-Accounts-and-Certification]] covers dormant accounts. [[27-Entitlement-Management]] covers entitlements. A production system adds an approver identity, timestamps, and a record of remediation. The review report should be retained as evidence. [[29-Identity-Audit-Trails]] covers the trail.

### 6.5 Execution and Expected Output

Run the script. Expected output is a JSON object with `reviewed` 2, one removal candidate, and one approval. Output is illustrative and not a captured run. Validation state is `NOT_TESTED`.

### 6.6 Security and Limitations

The function handles synthetic data only. Limitations are that no real usage data, no approver identity, and no retention policy are modeled. A small test should assert that an unused role is flagged and an approved role is counted. [[31-Authorization-Unit-Tests]] covers test structure.

### 6.7 Mapping Evidence to Controls

A lab can produce a short mapping table: each control theme maps to a process, a system, and an evidence record. [[28-Access-Request-and-Approval-Workflows]], [[17-Joiner-Mover-Leaver]], and [[31-Authorization-Audit-Logging]] provide the sources. [[24-Identity-Governance-and-Administration]] explains oversight. This mapping is more useful than a long narrative because an auditor can trace each requirement to proof.

## 7. Advanced Topics

### 7.1 Risk Treatment and Control Selection

ISO 27001 expects risk-based control selection. [[06-Identity-Proofing-and-Assurance]] and [[04-Authentication-Assurance-Levels]] show how to choose strength. [[05-Phishing-Resistance]] explains factor choice. [[12-AD-and-PAM]] covers privileged controls. [[35-Zero-Trust-Identity-Principles]] explains the architecture. The decision record should state the risk, the chosen control, and the reason. [[24-Identity-Governance-and-Administration]] explains governance.

### 7.2 Statement of Applicability

The statement of applicability records which controls apply and why. In IAM terms, it should say which lifecycle, authentication, authorization, and review controls are in scope for the ISMS. [[09-Enterprise-IAM-Architecture]] shows the architecture. [[16-Audit-and-Monitoring-Systems]] covers monitoring. [[14-Provisioning-and-Federation-Services]] covers provisioning and federation. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why a control, a product, and a protocol are different things.

### 7.3 Continual Improvement

An ISMS is not static. Findings from review should lead to changes. [[25-Access-Review-and-Certification]] covers review. [[30-Authorization-Testing]] covers testing. [[29-Logout-Failures]] covers failure analysis. [[36-SSO-Audit-Logging]] covers correlation. [[24-Identity-Governance-and-Administration]] explains the management loop. [[20-Master-IAM-Architecture]] shows how the technical architecture supports it.

### 7.4 Failure Modes and Audit

Failures include missing approvals, orphaned accounts, stale roles, weak authentication, and incomplete logs. [[17-Broken-Access-Control]] covers application failures. [[22-Reconciliation-and-Orphaned-Accounts]] covers orphans. [[31-Authorization-Audit-Logging]] covers logs. [[29-Identity-Audit-Trails]] covers the broader trail. Audit evidence should be protected from modification. [[51-Domain-Controller-Security]] discusses protecting a high-value system.

### 7.5 Scale Considerations

At scale, review and evidence collection become expensive. [[14-Discovery-Engine]] covers discovery. [[27-Entitlement-Management]] covers governance. [[16-Audit-and-Monitoring-Systems]] covers monitoring. Risk-ranked review scopes focus effort where it matters. [[04-Authentication-Assurance-Levels]] informs prioritization. Automation helps, but a human must still accept the risk. [[24-Identity-Governance-and-Administration]] explains why.

### 7.6 Integration With Other Frameworks

ISO 27001 is a management system standard. [[16-IAM-and-NIST-Digital-Identity]] covers identity assurance levels. [[18-IAM-and-CIS-Controls]] covers concrete controls. [[19-IAM-and-OWASP-Broken-Access-Control]] covers application risk. `12-Security-Standards-and-Frameworks/` contains the full framework treatment. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why these are different categories. [[20-Master-IAM-Architecture]] integrates them.

## 8. How IAM and ISO 27001 Depend on Each Other

ISO 27001 needs IAM to implement its access-control themes in real systems. Without identity lifecycle, authentication, authorization, and review controls, the management system has no substance. IAM needs ISO 27001 for a management framework that demands ownership, risk decisions, and evidence. Without it, IAM can become a set of tools with no governance loop.

The dependency is asymmetric. IAM can exist without ISO 27001. ISO 27001 can exist as a management system without a mature IAM program, but its access-control theme would be weak. [[17-IAM-and-ISO-27001]] returns to the pair from the integration index.

> [!important]+ Design rule
>
> Turn each access-control requirement into an owned IAM process, produce evidence automatically, review the evidence on a schedule, and feed findings back into the risk assessment.

## 9. Common Mistakes and Misconceptions

- Believing certification proves that every application is secure.
- Implementing tools without a risk-based rationale.
- Treating access reviews as a spreadsheet exercise with no remediation.
- Ignoring recovery paths when selecting authentication controls.
- Failing to record why a control was or was not selected.
- Logging only successful events and omitting denials and changes.

## 10. Summary

ISO 27001 provides a management system for risk-based security controls. IAM implements many of those controls through lifecycle, authentication, authorization, review, and audit processes. The standard asks for decisions and evidence; IAM produces both. The result is a closed loop of risk assessment, control selection, implementation, evidence, and improvement.

## 11. Worked Scenario and Operational Review

### 11.1 Synthetic Control Mapping

A synthetic organization selects a control theme for user registration. The risk record says that unmanaged account creation could grant access to former employees. The chosen control is an approval workflow with automated provisioning. The IAM implementation is a joiner process. [[17-Joiner-Mover-Leaver]] explains the lifecycle. [[18-Account-Creation-and-Verification]] covers creation. [[28-Access-Request-and-Approval-Workflows]] covers approval. The evidence is a record with requester, approver, timestamp, and resulting account. [[29-Identity-Audit-Trails]] covers the trail.

### 11.2 Review Scenario

A quarterly review flags a synthetic account whose role has not been used in 120 days. The owner confirms the role is no longer needed. The role is removed and the remediation is recorded. [[25-Access-Review-and-Certification]] covers certification. [[23-Dormant-Accounts-and-Certification]] covers dormant accounts. [[27-Entitlement-Management]] covers entitlements. The finding also updates the risk assessment because it reveals a gap in the mover process. [[20-Access-Changes-and-Temporary-Access]] covers changes.

### 11.3 Review Questions

1. What is an information security management system?
2. Which IAM areas map to user registration and de-registration?
3. Why does ISO 27001 not specify a particular authentication factor?
4. What evidence should an access review produce?
5. How does continual improvement apply to IAM?
6. Why is a management system not the same as a technical control?

### 11.4 Detailed Evidence Model

Evidence should answer four questions for each control: was it applied, when was it applied, who applied it, and what was the result. [[29-Identity-Audit-Trails]] covers the trail. [[31-Authorization-Audit-Logging]] covers decision logs. [[41-Administrative-Session-Logging]] covers privileged sessions. [[36-SSO-Audit-Logging]] covers federation. [[24-Identity-Governance-and-Administration]] explains oversight. Evidence should be protected from modification and retained according to policy.

### 11.5 Relationship to Zero Trust and Other Integrations

ISO 27001 provides governance; Zero Trust provides an architecture. [[15-PAM-and-Zero-Trust]] connects architecture to privileged access. [[35-Zero-Trust-Identity-Principles]] explains identity principles. [[18-IAM-and-CIS-Controls]] provides concrete controls. [[19-IAM-and-OWASP-Broken-Access-Control]] connects to vulnerabilities. [[16-IAM-and-NIST-Digital-Identity]] provides assurance levels. [[20-Master-IAM-Architecture]] integrates the whole system. [[22-Protocols-Architectures-Products-and-Disciplines]] categorizes the concepts.

## 12. Detailed Management Theory

### 12.1 Scope and Boundaries

An ISMS has a defined scope. IAM controls inside that scope must be identified, and controls outside it must be documented. [[09-Enterprise-IAM-Architecture]] shows the system boundary. [[14-Provisioning-and-Federation-Services]] covers provisioning and federation. [[11-Identity-Broker]] covers brokers. [[10-Identity-Providers-and-Service-Providers]] covers providers. A scope that excludes a major identity provider leaves a gap that an auditor will find. [[24-Identity-Governance-and-Administration]] explains governance.

### 12.2 Leadership and Ownership

The standard expects leadership commitment. In IAM terms, each control needs an owner with authority to enforce it. [[24-Identity-Governance-and-Administration]] explains governance. [[27-Entitlement-Management]] covers entitlements. [[25-Access-Review-and-Certification]] covers review. [[26-Separation-of-Duties-and-Least-Privilege]] covers separation. A control with no owner is a document, not a control.

### 12.3 Risk Assessment Method

A risk assessment identifies assets, threats, and impacts. [[05-Phishing-Resistance]] and [[04-Authentication-Assurance-Levels]] help evaluate authentication threats. [[17-Broken-Access-Control]] covers application risk. [[28-Credential-Theft]] covers credential threats. [[25-IdP-Compromise]] covers provider compromise. [[29-Identity-Audit-Trails]] covers evidence. ISO/IEC 27005 provides risk-management guidance in the framework domain. The output is a prioritized list of risks and selected treatments.

### 12.4 Control Operation

Controls must operate consistently. [[29-MFA-Middleware]] covers enforcement. [[25-Permission-Middleware]] covers authorization enforcement. [[12-Privileged-Access-Gateway]] covers privileged paths. [[09-Centralized-vs-Distributed-Authorization]] discusses placement. [[24-Session-Isolation]] covers isolation. A control that exists only in policy is not operating. [[30-Authorization-Testing]] covers validation.

### 12.5 Performance Evaluation

The management system expects measurement. [[16-Audit-and-Monitoring-Systems]] covers monitoring. [[29-Identity-Audit-Trails]] covers collection. [[36-Continuous-and-Context-Aware-Access]] covers evaluation. [[04-Authentication-Assurance-Levels]] informs metrics. [[25-Access-Review-and-Certification]] covers review. Metrics should lead to decisions, not just dashboards. [[24-Identity-Governance-and-Administration]] explains management review.

### 12.6 Final Integration View

ISO 27001 is a standard for a management system. IAM is a discipline that implements identity controls. WebAuthn is a protocol. Active Directory is a product. RBAC is a model. Zero Trust is an architecture. [[22-Protocols-Architectures-Products-and-Disciplines]] explains all five categories. [[17-IAM-and-ISO-27001]] returns to the pairing. [[20-Master-IAM-Architecture]] shows how IAM controls fit into the technical system.

## 13. Detailed Implementation Theory

### 13.1 Policy Hierarchy

An ISMS expects a hierarchy of documents. Top-level policy states the organization's intent. Standards define mandatory rules. Procedures describe how work is performed. Records provide evidence. IAM maps naturally to this structure: an access-control policy states least privilege, an authentication standard defines required factors, a joiner procedure describes the steps, and a provisioning record proves the result. [[24-Identity-Governance-and-Administration]] explains governance. [[28-Access-Request-and-Approval-Workflows]] covers procedures. [[29-Identity-Audit-Trails]] covers records. [[04-Authentication-Assurance-Levels]] informs the standard.

A common failure is to have policy and tools but no procedure. The tools behave differently in different teams, and evidence cannot be compared. [[09-Centralized-vs-Distributed-Authorization]] discusses consistency. [[13-AD-and-RBAC]] shows a concrete implementation. [[08-Authorization-and-RBAC-ABAC]] explains the model. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why a tool is not a discipline.

### 13.2 Access Request Lifecycle in Evidence Terms

A request begins with a requester and a business reason. Approval adds an approver and a timestamp. Provisioning adds the identity and the resulting entitlements. Use adds authentication and authorization events. Review adds a decision about continued need. Revocation closes the loop. [[18-Account-Creation-and-Verification]], [[19-Provisioning-and-Role-Assignment]], [[28-Access-Request-and-Approval-Workflows]], [[25-Permission-Middleware]], [[25-Access-Review-and-Certification]], and [[21-Suspension-and-Deprovisioning]] cover the stages. [[21-End-to-End-Identity-Flow]] shows the whole sequence.

An auditor traces one identity through these stages. If any stage lacks a record, the control is not demonstrated. [[31-Authorization-Audit-Logging]] covers decision records. [[36-SSO-Audit-Logging]] covers federation. [[41-Administrative-Session-Logging]] covers privileged sessions. [[29-Identity-Audit-Trails]] ties them together.

### 13.3 Risk Ranking in Reviews

Not all access carries the same risk. [[04-Authentication-Assurance-Levels]] informs authentication priority. [[44-Domain-Administrator-Security]] covers high-risk accounts. [[45-Tiered-Administration]] covers tiering. [[27-Entitlement-Management]] covers entitlements. A review that treats every account equally spends effort on low-risk items and may miss privileged ones. [[14-Discovery-Engine]] covers discovery. [[25-Access-Review-and-Certification]] covers certification. [[23-Dormant-Accounts-and-Certification]] covers dormant accounts. Risk ranking is a management decision supported by IAM data.

### 13.4 Corrective Action

A finding is not complete until it is remediated. [[27-Entitlement-Management]] explains entitlement cleanup. [[21-Suspension-and-Deprovisioning]] covers removal. [[25-Token-Revocation]] covers token revocation. [[21-Credential-Revocation]] covers credential revocation. [[22-Reconciliation-and-Orphaned-Accounts]] covers orphan cleanup. [[24-Identity-Governance-and-Administration]] explains oversight. A corrective action should have an owner, a due date, and evidence of completion.

### 13.5 Competence and Awareness

The standard expects people to understand their security roles. [[20-MFA-Fatigue]] shows what happens when users approve prompts without reading them. [[34-Weak-Recovery-Workflows]] shows what happens when recovery is weak. [[24-Weak-Enrollment-and-Recovery]] shows enrollment risk. [[03-Step-Up-and-Adaptive-Authentication]] shows how friction can be applied thoughtfully. IAM training should explain why controls exist, not just how to click through them. [[01-Authentication-Fundamentals]] and [[01-MFA-Fundamentals]] provide the conceptual basis.

### 13.6 Final Relationship

ISO 27001 provides management discipline. IAM provides identity substance. [[17-IAM-and-ISO-27001]] returns to the pairing. [[16-IAM-and-NIST-Digital-Identity]] provides assurance levels. [[18-IAM-and-CIS-Controls]] provides concrete controls. [[19-IAM-and-OWASP-Broken-Access-Control]] provides the application view. [[20-Master-IAM-Architecture]] integrates the technical architecture. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why a management standard, a discipline, and a product are distinct categories.

### 13.7 Internal Audit and Evidence Quality

An internal audit tests whether controls operate as documented. In IAM, that means sampling accounts and tracing them through request, approval, creation, use, and review. [[29-Identity-Audit-Trails]] covers the trail. [[30-Authorization-Testing]] covers testing. [[25-Access-Review-and-Certification]] covers certification. Evidence quality matters: a record with a timestamp but no approver is weak. A record with a role name but no permission definition is weak. [[26-Role-Permission-Mapping]] explains the mapping. [[27-Entitlement-Management]] covers entitlements. An audit finding should lead to a corrective action, not just a note. [[24-Identity-Governance-and-Administration]] explains oversight.

### 13.8 Management Review

Management review asks whether the ISMS is suitable, adequate, and effective. IAM contributes metrics: leaver closure time, orphaned account count, review completion rate, factor strength distribution, and privileged session coverage. [[23-Dormant-Accounts-and-Certification]], [[22-Reconciliation-and-Orphaned-Accounts]], [[04-Authentication-Assurance-Levels]], and [[14-PAM-and-MFA]] provide the sources. [[16-Audit-and-Monitoring-Systems]] covers collection. [[36-Continuous-and-Context-Aware-Access]] covers evaluation. A metric that nobody acts on is not a control. [[24-Identity-Governance-and-Administration]] explains ownership.

## 13. Self-Check Questions and Answers

1. What is an ISMS? An information security management system that applies risk-based controls and continual improvement. [[24-Identity-Governance-and-Administration]]
2. Which IAM areas map to user registration? Joiner workflow, proofing, account creation, and approval records. [[17-Joiner-Mover-Leaver]]
3. Why does ISO 27001 not specify a factor? It requires a risk-based decision and evidence, not a particular technology. [[05-Phishing-Resistance]]
4. What evidence should an access review produce? Decisions, approver identity, timestamps, and remediation of findings. [[25-Access-Review-and-Certification]]
5. How does continual improvement apply to IAM? Findings from review change policy, roles, and procedures, which are then tested again. [[30-Authorization-Testing]]
6. Why is a management system not a technical control? It governs decisions and evidence; a missing enforcement point still exists. [[19-IAM-and-OWASP-Broken-Access-Control]]
7. What is a statement of applicability? A record of which controls apply and why, which IAM maps to owned processes. [[09-Enterprise-IAM-Architecture]]
8. Why does each control need an owner? A control with no owner is a document rather than an operating practice. [[24-Identity-Governance-and-Administration]]
9. What should an internal audit sample? Accounts traced through request, approval, creation, use, and review. [[29-Identity-Audit-Trails]]
10. How do risk-ranked reviews help? They focus effort on privileged and high-value access rather than treating all accounts equally. [[44-Domain-Administrator-Security]]
11. What is the role of ISO 27002? It provides control guidance that complements the requirements in ISO 27001. [[18-IAM-and-CIS-Controls]]
12. How does IAM evidence support management review? Metrics such as leaver closure time and review completion rate show whether controls work. [[16-Audit-and-Monitoring-Systems]]
13. How does IAM relate to the broader framework domain? This note covers the interface; `12-Security-Standards-and-Frameworks/` holds the full framework treatment. [[22-Protocols-Architectures-Products-and-Disciplines]]

## 14. Additional Design Considerations

### 14.1 Control Mapping in Practice

An access-control theme becomes an IAM process through a mapping. [[09-Enterprise-IAM-Architecture]] shows the system. [[18-Account-Creation-and-Verification]] covers creation. [[17-Joiner-Mover-Leaver]] covers the lifecycle. [[28-Access-Request-and-Approval-Workflows]] covers approval. [[19-Provisioning-and-Role-Assignment]] covers assignment. [[12-Role-Based-Access-Control]] covers roles. [[13-Attribute-Based-Access-Control]] covers ABAC. [[25-Access-Review-and-Certification]] covers review. [[21-Suspension-and-Deprovisioning]] covers removal. [[31-Authorization-Audit-Logging]] covers decision evidence. [[29-Identity-Audit-Trails]] covers trails. [[24-Identity-Governance-and-Administration]] explains oversight. [[17-IAM-and-ISO-27001]] returns to the standard. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the categories.

### 14.2 Evidence Quality

Evidence should be complete, attributable, and protected. [[29-Identity-Audit-Trails]] covers collection. [[31-Authorization-Audit-Logging]] covers decisions. [[41-Administrative-Session-Logging]] covers privileged sessions. [[36-SSO-Audit-Logging]] covers federation. [[11-Session-Recording]] covers recordings. [[25-Command-Auditing]] covers commands. [[27-Entitlement-Management]] covers entitlements. [[26-Role-Permission-Mapping]] covers role definitions. [[23-Dormant-Accounts-and-Certification]] covers dormancy. [[22-Reconciliation-and-Orphaned-Accounts]] covers gaps. [[42-Service-Account-Audit]] covers service accounts. [[16-Audit-and-Monitoring-Systems]] covers monitoring. [[24-Identity-Governance-and-Administration]] explains management review. [[17-IAM-and-ISO-27001]] returns to the management system.

### 14.3 Risk and Treatment

Risk treatment chooses controls. [[06-Identity-Proofing-and-Assurance]] informs proofing decisions. [[04-Authentication-Assurance-Levels]] informs authentication strength. [[05-Phishing-Resistance]] explains factor strength. [[29-Brute-Force-and-Spraying]] covers guessing. [[28-Credential-Theft]] covers theft. [[25-IdP-Compromise]] covers provider compromise. [[17-Broken-Access-Control]] covers application failure. [[19-IAM-and-OWASP-Broken-Access-Control]] connects it to IAM. [[30-Excessive-Trust]] covers over-trust. [[15-PAM-and-Zero-Trust]] covers architecture. [[35-Zero-Trust-Identity-Principles]] covers principles. [[16-IAM-and-NIST-Digital-Identity]] provides identity assurance. [[18-IAM-and-CIS-Controls]] provides controls. [[17-IAM-and-ISO-27001]] returns to the management loop.

### 14.4 Final Synthesis

ISO 27001 provides the management frame. IAM provides the operating substance. [[17-IAM-and-ISO-27001]] returns to the pair. [[20-Master-IAM-Architecture]] shows the technical system. [[21-End-to-End-Identity-Flow]] shows the lifecycle. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the categories. [[16-IAM-and-NIST-Digital-Identity]], [[18-IAM-and-CIS-Controls]], and [[19-IAM-and-OWASP-Broken-Access-Control]] complete the framework view. A management system whose access-control theme has no owner, process, and evidence is a document, not a control.

## References

- [ISO/IEC 27001:2022](https://www.iso.org/standard/82875.html) — ISO/IEC. Accessed 2026-11-27.
- [ISO/IEC 27002:2022](https://www.iso.org/standard/75652.html) — ISO/IEC. Accessed 2026-11-27.
- [ISO/IEC 27005:2022](https://www.iso.org/standard/78035.html) — ISO/IEC. Accessed 2026-11-27.
- [ISO/IEC 27000:2018](https://www.iso.org/standard/73906.html) — ISO/IEC. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
