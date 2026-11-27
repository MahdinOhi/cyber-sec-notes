---
title: NIST RMF Overview
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - rmf
  - risk-management
  - authorization
  - sp800-37
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/37/r2/final
  - https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
---

# NIST RMF Overview

> [!info]+ Key idea
>
> The Risk Management Framework is a seven-step process for managing security and privacy risk for systems. Its steps are Prepare, Categorize, Select, Implement, Assess, Authorize, and Monitor. SP 800-53 supplies the controls used in the middle steps.

## What the RMF is

The Risk Management Framework, shortened to RMF, is described in NIST Special Publication 800-37 Revision 2, published in December 2018. It provides a disciplined process for managing security and privacy risk across a system life cycle. Federal agencies use it to meet FISMA responsibilities. Other organizations adopt it because it creates a clear link between risk decisions and controls.

The RMF has seven steps.

1. Prepare.
2. Categorize.
3. Select.
4. Implement.
5. Assess.
6. Authorize.
7. Monitor.

The steps are not a one-time waterfall. Monitoring feeds back into earlier steps. A significant change can trigger recategorization or reassessment. The publication calls this ongoing authorization.

> [!important]+ Process versus catalog
>
> The RMF is a process. SP 800-53 is a control catalog. The RMF tells you when to select and assess controls. SP 800-53 tells you which controls exist.

## The seven steps

### Prepare

Preparation happens at the organization level and the system level. The organization establishes governance, risk strategy, common controls, and trained personnel. The system team identifies stakeholders, defines the boundary, and gathers requirements. Preparation makes later steps possible. A poorly prepared system enters categorization with unclear boundaries.

### Categorize

Categorization describes the system by the potential impact of a loss of confidentiality, integrity, or availability. FIPS 199 defines the three impact levels: low, moderate, and high. The result drives the choice of baseline.

### Select

The team selects controls from SP 800-53. It starts with a baseline from SP 800-53B. It then scopes and tailors the controls for the system. It may add controls based on risk assessment. It documents the result in a system security plan and, where relevant, a privacy plan.

### Implement

The team implements the selected controls. It records how each control is implemented and assigns responsibility. Configuration management keeps the implementation aligned with the plan. Gaps go into a plan of action and milestones.

### Assess

An assessor examines evidence to determine whether controls are implemented correctly and operating as intended. SP 800-53A provides assessment procedures. The result is a security assessment report and updated risk assessment.

### Authorize

An authorizing official makes a risk-based decision. The decision can be an authorization to operate, an authorization to use, or a denial. The decision uses the system security plan, the assessment report, and the plan of action and milestones.

### Monitor

The organization monitors control effectiveness and system changes on an ongoing basis. SP 800-137 provides continuous monitoring guidance. Findings can trigger reassessment or reauthorization.

## RMF diagram

The diagram below shows the seven steps and the feedback loop.

```mermaid
flowchart TD
  P["Prepare"] --> C["Categorize"]
  C["Categorize"] --> S["Select"]
  S["Select"] --> I["Implement"]
  I["Implement"] --> A["Assess"]
  A["Assess"] --> AU["Authorize"]
  AU["Authorize"] --> M["Monitor"]
  M["Monitor"] --> C["Categorize"]
  M["Monitor"] --> S["Select"]
  M["Monitor"] --> A["Assess"]
  S["Select"] --> CAT["SP 800-53 control catalog"]
  S["Select"] --> BASE["SP 800-53B baselines"]
  A["Assess"] --> ASS["SP 800-53A assessment procedures"]
  C["Categorize"] --> FIPS["FIPS 199 impact levels 199 impact levels"]
```

The diagram shows two important ideas. First, the steps form a sequence. Second, Monitor feeds back into Categorize, Select, and Assess. This feedback is the mechanism for ongoing authorization.

## Key concepts

### Risk management tiers

NIST describes risk management at three levels. The organization level sets strategy and governance. The mission and business process level defines how risk supports the mission. The system level implements controls. The RMF primarily operates at the system level and links to the higher levels.

### Authorizing official

An authorizing official is a senior leader with the authority to accept risk for a system. The official is not the system owner. Separation prevents a person from approving their own work.

### Common controls

A common control is a control that applies to multiple systems. An organization-wide identity service is a common control. Systems inherit it. The common control provider is responsible for it. Inheritance reduces duplicate work but creates dependency.

### System boundary

The system boundary defines what the RMF process covers. It includes people, processes, and technology. A boundary that is too broad makes the work unmanageable. A boundary that is too narrow leaves risk unmanaged.

### Plan of action and milestones

A plan of action and milestones, shortened to POA&M, lists weaknesses, planned fixes, owners, and dates. It is not a place to hide problems. An authorizing official uses it to understand residual risk.

## Relationship to SP 800-53

SP 800-53 Revision 5 provides the control catalog. The RMF uses it in the Select step. SP 800-53B provides baselines for low, moderate, and high impact. SP 800-53A provides assessment procedures. Together these publications form a set.

The catalog contains twenty control families. Controls have identifiers such as AC-2. Enhancements add detail, such as AC-2(1). Tailoring adapts the baseline to the system. These topics are developed in [[17-SP-800-53-Control-Families]] and [[18-SP-800-53-Baselines-and-Tailoring]].

## Relationship to the Cybersecurity Framework

The RMF and the Cybersecurity Framework are complementary. The framework describes outcomes. The RMF describes a process. A framework profile can describe the state of an organization. The RMF can manage the risk of a specific system inside that organization.

Use the framework to communicate and prioritize. Use the RMF to authorize and monitor a system. Do not treat one as a replacement for the other.

## Practical work: an RMF artifact tracker in Python

The example below tracks the artifacts produced by each RMF step.

### Purpose

The script reads synthetic records and reports steps with missing artifacts.

### Prerequisites and dependencies

Use Python 3.9 or later. No packages are needed. Create `rmf_artifacts.json` in a lab folder.

### Complete code

```python
import json
from pathlib import Path

DATA = Path("rmf_artifacts.json")

STEPS = ["Prepare", "Categorize", "Select", "Implement", "Assess", "Authorize", "Monitor"]

SAMPLE = [
    {"step": "Prepare", "artifact": "Risk strategy", "present": True},
    {"step": "Categorize", "artifact": "Categorization record", "present": True},
    {"step": "Select", "artifact": "System security plan", "present": True},
    {"step": "Implement", "artifact": "Implementation evidence", "present": False},
    {"step": "Assess", "artifact": "Assessment report", "present": False},
    {"step": "Authorize", "artifact": "Authorization decision", "present": False},
    {"step": "Monitor", "artifact": "Monitoring plan", "present": True}
]

def load(path):
    if path.exists():
        return json.loads(path.read_text(encoding="utf-8"))
    return SAMPLE

def missing(records):
    found = {}
    for rec in records:
        found.setdefault(rec["step"], []).append(rec)
    result = []
    for step in STEPS:
        rows = found.get(step, [])
        if not any(row.get("present") for row in rows):
            result.append(step)
    return result

if __name__ == "__main__":
    gaps = missing(load(DATA))
    if gaps:
        print("Steps without a present artifact:")
        for step in gaps:
            print(f"- {step}")
    else:
        print("All steps have at least one present artifact")
```

### Explanation of the code

The `missing` function groups records by step. It reports a step only when no record for that step is marked present. This rule tolerates multiple artifacts per step.

### Execution

Run `python rmf_tracker.py`. Replace the sample with a JSON file for lab work.

### Expected output format

Illustrative output, not tested here:

```text
Steps without a present artifact:
- Implement
- Assess
- Authorize
```

### Error handling and security considerations

The script assumes expected fields. Add validation for real use. RMF artifacts can be sensitive. Store them in a controlled location.

### Limitations and testing method

The script does not judge artifact quality. A present but empty record still counts. To test it, mark one missing step as present and confirm that it disappears from the list. Code validation status: NOT_TESTED in this environment.

## History and development of the RMF

The RMF evolved over more than two decades. Early federal security guidance treated certification and accreditation as a project with a beginning and an end. A system was assessed, approved, and then left alone until the next review. Technology changed faster than the review cycle.

NIST SP 800-37 Revision 1, published in 2014, replaced the older certification model with the six-step Risk Management Framework. It emphasized continuous monitoring and ongoing authorization. Revision 2, published in December 2018, added the Prepare step and strengthened the connection between organizational and system-level risk management. It also integrated privacy into the process.

This history explains why the current framework has seven steps. Preparation was not a separate step in the earlier model. Practitioners found that systems entered the process without clear boundaries, trained staff, or governance support. Adding Prepare made those conditions explicit.

The integration of privacy is also significant. SP 800-53 Revision 5 combined security and privacy controls into one catalog. The RMF now addresses both. A system that processes personal data needs privacy considerations in categorization, selection, assessment, and authorization.

## Detailed step interactions

The seven steps are not isolated. Outputs from one step become inputs to another.

Prepare produces a risk management strategy, a list of common controls, and a prepared system team. Categorize uses the system boundary from Prepare. It produces an impact level for each security objective. Select uses that impact level to pick a baseline. Implement turns selected controls into working safeguards. Assess examines the safeguards. Authorize uses the assessment results to make a decision. Monitor watches the environment and sends findings back.

Feedback matters most at Monitor. A change in the system can invalidate an earlier categorization. A new threat can require additional controls. A control failure can require reassessment. A significant change can require a new authorization decision. The RMF calls this ongoing authorization.

The feedback loop also connects to the system development life cycle. A new system starts in Prepare during concept development. Controls are selected during design. Implementation happens during development and testing. Assessment occurs before deployment. Authorization permits operation. Monitoring continues through operations and disposal.

A team that treats the RMF as separate from development will produce documents that do not match the system. Integrate the steps into project milestones instead.

## Roles and responsibilities in depth

Successful RMF work depends on named roles.

Senior leaders set direction and provide resources. They approve the risk strategy and accept risk at the organization level.

A risk executive function coordinates risk decisions across systems. It helps ensure that one system's risk does not contradict another's. It also prepares information for authorizing officials.

A system owner is accountable for a system. The owner owns the system security plan and the implementation of controls. The owner does not usually authorize the system.

An authorizing official accepts risk for the system. The official reviews the assessment and the POA&M. The decision is formal and recorded.

A common control provider manages controls inherited by many systems. The provider must communicate changes. A system that inherits a control still needs evidence that the control works.

A control assessor evaluates evidence. Independence is important. An assessor who designed the control may be biased toward a favourable result.

An information owner or steward decides how information is used and protected. A system privacy officer supports privacy decisions where personal data is involved.

Small organizations combine roles. The key rule is that the most significant decisions still have separate accountability. A person who implements a control should not be the only person who judges it.

## Artifacts and evidence

Each step produces recognizable artifacts.

Prepare produces a risk management strategy, common control documentation, and a prepared team record.

Categorize produces a categorization record with impact levels and a rationale. It also defines the authorization boundary.

Select produces a system security plan, a privacy plan where needed, a tailored control list, and a risk assessment.

Implement produces implementation statements, configuration records, and a POA&M for gaps.

Assess produces an assessment plan, evidence records, findings, and a security assessment report.

Authorize produces a decision letter with terms and conditions.

Monitor produces a monitoring strategy, metrics, status reports, and update records.

Artifacts are not the same as evidence of operation. A system security plan states intent. A configuration export shows a state. A log record shows behaviour. Assessors need all three.

Keep artifacts under version control. A decision made in 2024 should remain readable in 2026. Record the date, author, and version for each document.

## Operational considerations

A mature RMF program has a rhythm.

- Review the risk strategy annually.
- Recheck categorization when a system changes function or data.
- Review the control baseline after a publication update.
- Refresh the assessment on a schedule and after major changes.
- Review the POA&M monthly with owners.
- Report monitoring metrics to the authorizing official.

Measures include the percentage of systems with current authorization, the age of POA&M items, the number of overdue assessments, and the trend of repeated findings. These measures help leaders see where the process is weak.

Avoid a culture where the goal is to obtain an authorization rather than to manage risk. An authorization is a decision based on evidence at a point in time. It is not a permanent badge.

## Final perspective

The RMF is a management discipline. It links business context to controls and evidence to decisions. A student should remember three ideas. The process has seven steps. Monitor closes the loop. The control catalog supports selection and assessment but does not replace judgement.

## Categorization and baselines in context

Categorization is the bridge between business context and control selection. FIPS 199 asks for an impact level for confidentiality, integrity, and availability. The highest of the three is often called the overall system impact level, though the record should keep all three values.

A financial system may be moderate for confidentiality, high for integrity, and moderate for availability. A public website may be low for confidentiality, moderate for integrity, and high for availability. These ratings determine the starting baseline.

SP 800-53B provides three security baselines. A low-impact system starts with the low baseline. A moderate system starts with the moderate baseline. A high system starts with the high baseline. A privacy baseline applies regardless of impact level where personal data is involved.

The baseline is a starting point. Tailoring adjusts it. Scoping limits which controls apply to the boundary. Parameter selection fills in organization-defined values. Compensating controls address cases where the baseline control cannot be applied as written.

A student should not memorize the exact control lists of the baselines. Baselines change with catalog releases. Understand the mechanism instead.

## Integration with the system development life cycle

The RMF works best when it follows the system life cycle.

During concept development, the organization defines the need, identifies stakeholders, and begins preparation. During design, the team sets the boundary and categorizes the system. During development, controls are implemented and documented. During testing, assessors examine evidence. Before deployment, the authorizing official decides. During operations, monitoring continues. During disposal, data is preserved or destroyed according to policy and the system is removed from the inventory.

This integration prevents a common failure. A team that writes a system security plan after deployment will describe a system that already exists. Changes then require rework. A team that documents during design records decisions as they are made.

Procurement also connects. Requirements for controls should appear in contracts before a product is purchased. A product that cannot support logging or access control will create gaps later.

## RMF in non-federal organizations

Private organizations are not required to use the RMF unless a contract or regulator requires it. Many still adopt it because it provides structure. A private company can use the same seven steps without the formal federal authorization process.

The adaptation requires judgement. A small company may not have a separate authorizing official. It can assign the decision to a named executive. It may not have common control providers. It can still document inherited services. It may not need FIPS 199 terminology. It can still rate impact.

The key is to keep the logic. Context leads to categorization. Categorization leads to control selection. Controls are implemented and assessed. A responsible person accepts residual risk. Monitoring keeps the picture current.

A private organization should not claim FISMA compliance merely because it uses the RMF. The legal framework is different. Say the organization uses the RMF as a management method.

## Common failure patterns

Several patterns appear in RMF programs.

A system enters Select without a clear boundary. Controls are assigned to services that are not part of the system, and gaps remain elsewhere.

A team copies a baseline without tailoring. Controls that do not apply are marked as implemented. Controls that do apply are missed.

Implementation evidence is collected at assessment time. Records are incomplete because ordinary operations were not documented.

The assessor reports only strengths. The authorizing official then makes a decision on false information.

The POA&M grows without closure. Weaknesses become permanent fixtures.

Monitoring collects metrics that nobody reads. Changes are not detected.

Each failure has a remedy. Define the boundary. Tailor with rationale. Collect evidence continuously. Require independent assessment. Review the POA&M. Give monitoring a purpose and an owner.

## Risk communication across tiers

The RMF connects system-level risk to organizational risk. This connection depends on communication.

At the system level, teams produce detailed information about threats, controls, and weaknesses. At the organization level, leaders need a summary that supports decisions across many systems. A risk executive function translates between these views.

A useful system-level report states the current impact level, the authorization status, the open high-priority POA&M items, and any change since the last report. A useful organization-level report shows trends across systems, such as the number of overdue assessments or the concentration of risk in one service.

Avoid two errors. Sending raw system documents to leaders overwhelms them. Sending only a green or red status hides the reason. Provide both a concise status and a short explanation.

Communication also flows downward. A risk tolerance decision at the organization level must reach system teams. A system owner who does not know the tolerance cannot make consistent trade-offs.

## Privacy integration

Revision 5 of SP 800-53 combined security and privacy controls. Revision 2 of SP 800-37 integrated privacy into the RMF. This means a system that processes personal data needs privacy consideration throughout the process.

Privacy categorization is not identical to security categorization. A system can have low security impact and still process sensitive personal data. The privacy baseline applies regardless of the security impact level.

Privacy risk assessment asks how data handling could harm individuals. Security risk assessment asks how system compromise could harm the organization. Both matter. A single assessment that ignores one will be incomplete.

The system privacy officer or privacy lead should participate in selection, assessment, and authorization. Privacy evidence includes data flow diagrams, consent records, retention rules, and processing agreements.

## Evidence lifecycle

Evidence has a lifecycle similar to the system. It is created during design, operation, assessment, and monitoring. It must be stored, protected, and eventually retired.

Create evidence at the moment work happens. A configuration export taken during a change is more reliable than one reconstructed later. A signed review record is stronger than a memory.

Protect evidence integrity. Record a hash where appropriate. Restrict edits. Keep an original copy separate from working copies.

Retain evidence long enough to support review. The retention period should match the assessment cycle and any legal requirement. A record deleted before an assessor arrives is a gap.

Retire evidence according to policy. Old records can confuse a reviewer. Keep a clear index of current evidence and move superseded items to an archive.

## Common mistakes and misconceptions

- Treating the RMF as a one-time project.
- Confusing the RMF with a control catalog.
- Allowing the system owner to authorize the system alone.
- Defining a boundary that excludes shared services.
- Treating a POA&M as a closed list of harmless issues.
- Skipping preparation.

## Links to later notes

The steps are developed in [[13-RMF-Prepare-and-Categorize]], [[14-RMF-Select-and-Implement]], [[15-RMF-Assess-and-Authorize]], and [[16-RMF-Monitor]]. The formal publication is described in [[21-SP-800-37-RMF]].

## Closing perspective

The RMF is useful because it connects context to evidence and evidence to a decision. Seven steps give teams a shared order of work. Monitor prevents the order from becoming a one-time event. The catalog supplies safeguards, but judgement still belongs to people. A student should leave this note able to explain why the process exists and what each step produces.

## Study note on artifacts

Artifacts are how the RMF becomes visible. A verbal statement about a control is not an artifact. A dated record with an owner is. Each step produces recognizable records. Prepare produces strategy and role assignments. Categorize produces impact levels and a boundary. Select produces the plan and tailored control list. Implement produces configuration records and a POA&M. Assess produces findings and a report. Authorize produces a decision. Monitor produces status reports. Keep artifacts consistent with one another. A decision that refers to a boundary different from the plan is a defect. Version each record. A reader should be able to see what changed and when. Store artifacts where authorized people can find them. A record that nobody can locate does not support a decision.

## Self-check questions

1. Name the seven RMF steps in order.
2. Which publication defines the RMF?
3. Which publication supplies the controls?
4. Why must the authorizing official be separate from the system owner?
5. What does Monitor feed back into?

## References

- [NIST SP 800-37 Rev. 2](https://csrc.nist.gov/pubs/sp/800/37/r2/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5 with updates](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53B](https://csrc.nist.gov/pubs/sp/800/53/b/upd1/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53A Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) — NIST. Accessed 2026-11-27.
- [FIPS 199](https://csrc.nist.gov/pubs/fips/199/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-137](https://csrc.nist.gov/pubs/sp/800/137/final) — NIST. Accessed 2026-11-27.
