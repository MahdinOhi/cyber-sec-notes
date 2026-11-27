---
title: RMF Assess and Authorize
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - rmf
  - assess
  - authorize
  - ato
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/37/r2/final
  - https://csrc.nist.gov/pubs/sp/800/53/a/r5/final
---

# RMF Assess and Authorize

> [!info]+ Key idea
>
> Assess gathers evidence and produces findings about control effectiveness. Authorize is the risk-based decision that follows. SP 800-53A explains how to assess controls; SP 800-37 explains how results support the decision.

## What Assess does

Assess answers whether the selected controls are implemented and work as intended. The step uses the system security plan as its scope. It produces an assessment report and an updated risk assessment.

Independence matters. An assessor who designed a control may be biased toward a favourable result. Federal systems often use an independent assessor. Private organizations should also separate design from assessment where risk is high.

Assessment does not prove security. It produces evidence and findings within a scope and a time window. A system can be assessed today and change tomorrow. A good report states both the scope and the date so that a reader knows how far the result reaches.

## SP 800-53A relationship

NIST SP 800-53A Revision 5 was published in January 2022. It aligns with SP 800-53 Revision 5. NIST issued a minor release, Release 5.2.0, in August 2025.

The publication provides assessment procedures for controls. Each procedure contains statements that an assessor evaluates. It also describes assessment objects and methods.

Assessment objects are the things examined.

- Specifications include policies, procedures, plans, and design documents.
- Mechanisms include hardware, software, and configuration settings.
- Activities include actions by people, such as reviews or exercises.

Assessment methods are the ways to examine objects.

- Examine means reviewing a document or configuration.
- Interview means asking a person about practice.
- Test means operating a control to observe behaviour.

Using all three methods gives stronger evidence. An interview alone is weak. A test alone may miss policy problems.

## Assessment outputs

A typical assessment produces several artifacts.

- An assessment plan with scope, methods, and schedule.
- Evidence records with dates and owners.
- Findings that describe strengths and weaknesses.
- A security assessment report.
- An updated risk assessment.
- Updates to the POA&M.

A finding should separate observation from interpretation. The observation is what the assessor saw. The interpretation is what it means. A reviewer must be able to check the observation. An interpretation that is written as a fact weakens trust in the report.

## What Authorize does

Authorize is a decision by an authorizing official. The official reviews the system security plan, the assessment report, and the POA&M. The official decides whether to accept the residual risk.

Possible decisions include an authorization to operate, an authorization to use, or a denial. An authorization can carry terms and conditions. A denial requires remediation before operation.

The official is accountable for the decision. The system owner is accountable for the system. Separation prevents self-approval.

Authorization is not permanent. A significant change can trigger reauthorization. Monitoring can reveal a need to revisit the decision.

## Diagram

The diagram below shows the flow from plan to decision.

```mermaid
flowchart TD
  SSP["System security plan"] --> PLAN["Assessment plan"]
  CAT["SP 800-53 control catalog"] --> PLAN["Assessment plan"]
  A5["SP 800-53A procedures"] --> PLAN["Assessment plan"]
  PLAN["Assessment plan"] --> EX["Examine"]
  PLAN["Assessment plan"] --> INT["Interview"]
  PLAN["Assessment plan"] --> TEST["Test"]
  EX["Examine"] --> FIND["Findings"]
  INT["Interview"] --> FIND["Findings"]
  TEST["Test"] --> FIND["Findings"]
  FIND["Findings"] --> SAR["Security assessment report"]
  SAR["Security assessment report"] --> RISK["Updated risk assessment"]
  POAM["POA&M"] --> AO["Authorizing official"]
  RISK["Updated risk assessment"] --> AO["Authorizing official"]
  SSP["System security plan"] --> AO["Authorizing official"]
  AO["Authorizing official"] --> ATO["Authorization to operate"]
  AO["Authorizing official"] --> DENY["Deny or condition"]
```

The diagram shows that assessment is evidence-driven. Three methods feed findings. Findings feed the report and the risk assessment. The authorizing official uses the report, the plan, and the POA&M.

## Practical work: summarizing assessment findings in Python

The example below summarizes synthetic finding records.

### Purpose

The script counts findings by severity and reports controls with unresolved high findings.

### Prerequisites and dependencies

Use Python 3.9 or later. No packages are needed. Create `findings.json` in a lab folder.

### Complete code

```python
import json
from collections import Counter
from pathlib import Path

DATA = Path("findings.json")

SAMPLE = [
    {"control": "AC-2", "severity": "high", "resolved": False},
    {"control": "AC-2", "severity": "medium", "resolved": True},
    {"control": "AU-6", "severity": "high", "resolved": False},
    {"control": "IR-4", "severity": "low", "resolved": True}
]

def load(path):
    if path.exists():
        return json.loads(path.read_text(encoding="utf-8"))
    return SAMPLE

def summarize(records):
    counts = Counter()
    open_high = set()
    for rec in records:
        severity = rec.get("severity")
        if severity not in {"low", "medium", "high"}:
            raise ValueError(f"bad severity: {severity}")
        counts[severity] += 1
        if severity == "high" and not rec.get("resolved"):
            open_high.add(rec["control"])
    return counts, sorted(open_high)

if __name__ == "__main__":
    counts, open_high = summarize(load(DATA))
    print("counts:", dict(counts))
    print("open high findings:", ", ".join(open_high) if open_high else "none")
```

### Explanation of the code

The script counts findings by severity and collects controls with unresolved high findings. Those controls deserve attention before authorization.

### Execution

Run `python summarize_findings.py`. Replace the sample with `findings.json` for lab work.

### Expected output format

Illustrative output, not tested here:

```text
counts: {'high': 2, 'medium': 1, 'low': 1}
open high findings: AC-2, AU-6
```

### Error handling and security considerations

An invalid severity raises a clear error. The script reads local synthetic data. Finding records can be sensitive. Store them in a controlled location.

### Limitations and testing method

The script does not judge finding validity. A marked high finding may be a false positive. To test it, mark both high findings resolved and confirm the output changes. Code validation status: NOT_TESTED in this environment.

## Assessment planning in depth

An assessment plan defines what will be examined and how. A good plan prevents surprises.

Start with scope. List the system boundary, the controls in scope, and the controls inherited from common control providers. State which controls are marked not applicable and note the rationale to be verified.

Choose procedures. SP 800-53A provides procedures for controls. A team selects the relevant ones and tailors them. Tailoring may remove parts that do not apply or add organization-specific checks.

Define the evidence expected for each procedure. A procedure that examines a policy needs the policy document. A procedure that tests a control needs a test procedure and expected result. Listing evidence needs before the assessment begins saves time.

Set a schedule. Assessment can occur at several points in the system life cycle. A pre-deployment assessment supports authorization. Assessments during operation support monitoring.

Assign assessors. Record independence. If an assessor designed a control, note the relationship and decide whether a second reviewer is needed.

Define the reporting format. Agree on severity definitions, finding structure, and evidence references before work starts.

## Methods and evidence quality

Each assessment method has strengths and limits.

Examine is good for documents and configurations. It can confirm that a policy states a rule and that a device has a setting. It cannot confirm that staff follow the rule.

Interview is good for understanding practice and intent. It can reveal how work really happens. It depends on the honesty and memory of the person. An interview should not be the only evidence for a control.

Test is good for behaviour. It can confirm that a failed login is logged or that an account is disabled after a request. A test can be narrowly scoped and miss variation.

Evidence quality depends on several factors. Direct observation is strong. A record produced by the system is strong. A record produced by hand after the fact is weaker. A statement without a record is weak.

Freshness matters. A policy from three years ago may still be approved, but it may not describe current practice. A configuration export from last month is more useful than one from last year.

Coverage matters. Evidence from one server in a ten-server scope supports partial coverage. The finding should say so.

Sampling is normal. An assessor cannot inspect every record. The plan should state the sample size and the selection method. A random sample is more defensible than a convenient one.

## Findings and reporting

A finding is a statement about a control. It should include the control identifier, the requirement, the evidence examined, the condition found, the cause if known, and the effect on risk.

Separate the condition from the effect. A condition might be that access reviews are not stored. The effect is that review operation cannot be verified. The effect is a risk statement.

Rate severity consistently. Severity should consider both the weakness and the importance of the system. A missing record on a low-impact system differs from the same gap on a high-impact system.

Recommendations should be specific. "Improve access review" is vague. "Store signed quarterly review records for all privileged accounts" is clear.

The security assessment report collects findings. It should also note successful controls. A report with only negative findings gives a misleading picture.

The updated risk assessment combines findings with the threat environment. A weakness that is difficult to exploit may be lower priority. A weakness with public exploit code may be urgent.

## Authorization decision in depth

The authorizing official makes a risk-based decision. The decision is not a vote on individual controls. It is a judgement about whether residual risk is acceptable for the mission.

Inputs include the system security plan, the assessment report, the updated risk assessment, the POA&M, and any terms from higher-level governance. The official may ask for clarification or additional evidence.

An authorization to operate permits the system to operate. It can include conditions such as closing specific POA&M items by a date. An authorization to use applies when the system is not under the organization's direct control, such as a cloud service. A denial means the risk is not acceptable.

The decision must be recorded. The record names the system, the boundary, the decision, the date, the official, and the terms. It should state which risks were accepted.

Authorization is tied to a boundary. A change outside the boundary may not matter. A change inside it can invalidate the decision. The official should receive notice of significant changes.

Reauthorization is required when the risk picture changes materially. Ongoing authorization uses continuous monitoring to reduce the need for full repeated reviews. It does not remove the need for a decision.

## POA&M management

The POA&M is a living register. Each item should have a unique identifier, a description, the affected control, a risk rating, an owner, a planned date, a status, and evidence of completion.

Weaknesses should not be grouped so broadly that progress is invisible. One item per distinct weakness is clearer.

Review items monthly. An item past its date needs a decision. Either the date changes with a reason, or the item is escalated.

Link each item to risk. A high-risk weakness should not sit next to a cosmetic issue without a rating difference.

Record completion evidence. An item closed without evidence may reopen later. Evidence makes the closure defensible.

## Operational considerations

Assessment and authorization need a rhythm.

- Assess before initial deployment.
- Assess after major changes.
- Refresh evidence on a schedule.
- Review the POA&M monthly.
- Report status to the authorizing official on a defined cadence.
- Archive decision records with their evidence.

Measures include the age of open high findings, the percentage of controls with current evidence, and the number of authorization decisions with expired terms.

## Final perspective

Assess produces evidence. Authorize turns evidence into a decision. A student should remember that assessment has limits and authorization is accountability. Neither is a claim that the system is secure.

## Determination statements and results

SP 800-53A structures assessment procedures around statements that an assessor evaluates. The assessor records a determination for each statement and links evidence.

A determination is not the same as a finding. A determination answers a narrow question about a procedure step. A finding summarises the overall condition of a control.

Keep the link between determination and evidence. A reviewer should be able to open a determination and see what supported it. Without that link, the result is an opinion.

Assessment results are used in several ways. They inform the security assessment report. They update the risk assessment. They support the authorization decision. They feed continuous monitoring.

Results should be versioned. A result from a point in time is valid for that time. A later assessment may change it.

## Evidence chain

A strong assessment has an evidence chain.

The chain starts with the requirement. A control states what should be true.

The next link is the implementation statement. The system security plan says how the control is implemented.

The third link is the evidence. A record, configuration, or test result shows what happened.

The fourth link is the determination. The assessor states what the evidence shows.

The fifth link is the finding. The finding describes the condition and its effect on risk.

The sixth link is the decision. The authorizing official accepts the risk or requires action.

A break in any link weakens the decision. A missing implementation statement forces the assessor to guess. Missing evidence forces an assumption. A finding with no link to risk leaves the official without context.

## Independence and bias

Assessment quality depends on independence. Several biases are common.

Confirmation bias occurs when an assessor looks for evidence that supports a preferred conclusion. Mitigate it by defining evidence needs before the assessment.

Familiarity bias occurs when an assessor has worked on the system for years and assumes behaviour. Mitigate it by testing critical controls rather than relying on memory.

Authority bias occurs when a senior person states that a control works and nobody checks. Mitigate it by requiring evidence regardless of who makes the claim.

Time bias occurs when an assessment is rushed to meet an authorization date. Mitigate it by planning the assessment early.

A second reviewer can help. The reviewer checks a sample of determinations and evidence links. This is cheaper than a full reassessment and catches defects.

## Worked example

A fictional scheduling system is ready for assessment. The assessor builds a plan that covers twelve controls. For an account management control, the plan calls for an examination of the procedure, an interview with the administrator, and a test of a new account request.

The examination finds a written procedure with a Ninety-day review interval. The interview confirms that reviews happen. The test shows that a new account required an approval ticket. The determination is satisfied. The finding notes the strength.

For an audit control, the examination finds that logging is enabled on four of six servers. The test confirms that two servers do not forward records. The determination is not satisfied for those two. The finding describes partial coverage and the effect on incident analysis.

The report includes both findings. The risk assessment notes that partial logging reduces detection on part of the system. The POA&M gets an item to enable forwarding on the remaining servers.

The authorizing official reviews the package. The residual risk is acceptable with a condition that the logging item closes within sixty days. The decision is recorded with that term.

## Assessment scope decisions

The boundary from Categorize defines the assessment scope. Decisions within that scope still matter.

System-specific controls are assessed against the system. Inherited controls are assessed against the common control provider. The system plan points to the provider's evidence. The assessor checks that the evidence covers the system.

Hybrid controls have both elements. The assessor examines the provider part and the system part. A gap may sit between them. A clear responsibility statement prevents that.

Controls marked not applicable need verification. The assessor checks the rationale. A control marked not applicable because no removable media exists should be consistent with the system inventory.

POA&M items from a previous assessment need review. An item marked complete should have evidence. An item still open affects the current risk picture.

## Risk update mechanics

The risk assessment is updated after assessment. The update uses findings and current threat information.

A finding can raise likelihood. A missing control makes exploitation easier. A finding can raise impact. A weakness in a critical data store increases potential harm.

Existing controls reduce risk. The update should credit controls that work. Overstating risk is as unhelpful as understating it.

Residual risk is the risk that remains after controls. The authorizing official accepts residual risk. The updated assessment should state it plainly.

New information can change the picture after the report. Monitoring supplies that information. The risk assessment is a living artifact.

## Terms and conditions

An authorization can carry conditions. A condition is a requirement that must be met by a date or before an event.

Conditions should be specific. "Improve logging" is not specific. "Enable central log forwarding on the six portal servers by 15 January 2027" is specific.

Each condition needs an owner and a verification method. The authorizing official needs to know how closure will be confirmed.

Conditions should be tracked in the POA&M. They are not separate informal promises.

A condition that cannot be met should be escalated. Silence does not extend the deadline.

## Evidence packages

An authorization package collects the key documents. It usually contains the system security plan, the security assessment report, the updated risk assessment, the POA&M, and the authorization decision.

Keep the package coherent. All documents should refer to the same boundary and the same date. A plan describing an older version of the system undermines the package.

Store the package in a controlled location. Access should be limited to people with a need. The package contains detailed weakness information.

Version the package. A decision record from a previous cycle remains important even after a new decision. It shows why risk was accepted at that time.

## Reporting to stakeholders

Different stakeholders need different views of the assessment.

The authorizing official needs residual risk, significant findings, and the POA&M. The system owner needs specific weaknesses and owners. The risk executive function needs a view across systems. Technical teams need the evidence and test details.

Write each view separately. A single document that serves all audiences will be too detailed for some and too vague for others.

State what was not assessed. A scope limitation is important information. A reader should not assume that untested controls passed.

## Common mistakes and misconceptions

- Using only interviews as evidence.
- Mixing observation and interpretation.
- Treating an assessment as a security guarantee.
- Allowing the system owner to approve the result alone.
- Hiding weaknesses in the POA&M.
- Treating authorization as permanent.

## Links to later notes

Assessment methods are developed in [[19-SP-800-53A-Assessments]]. Control structure appears in [[17-SP-800-53-Control-Families]]. Monitoring continues in [[16-RMF-Monitor]].

## Relationship to continuous monitoring

An assessment is a snapshot. Monitoring keeps the picture current. The findings from an assessment become the baseline for monitoring. A control that was strong can drift. A weakness that was closed can reopen.

The assessment report should identify which controls need frequent monitoring. High-risk controls and controls that changed recently deserve attention. Stable controls can be checked less often.

Monitoring data can trigger reassessment. A failed control test, a new vulnerability, or a major change are all triggers. The RMF treats this as ongoing authorization.

## Closing perspective

Assessment and authorization turn evidence into accountability. An assessor gathers observations with several methods and separates them from interpretation. An authorizing official reads the result with the plan and the POA&M, then accepts or declines residual risk. Neither role should be collapsed into the other. The decision is a record, not a celebration. Monitoring will test it again. A decision that cannot be explained to a system owner is a decision that needs more evidence.

## Study note on independence

Independence is a practical safeguard in assessment. It does not mean the assessor knows nothing about the system. It means the assessor does not benefit from a favourable result. A person who built a control can describe it well. That same person may overlook its weaknesses. Use the builder as a source of evidence. Let another person judge the evidence. Where a second assessor is not available, use a structured checklist and record each step. A checklist reduces the freedom to skip uncomfortable questions. Second review of a sample also helps. One reviewer checking five determinations can catch a pattern of optimistic judgement. Record independence in the assessment plan. A reader should know who assessed and who designed. A hidden relationship discovered later can undermine the whole report.

## Self-check questions

1. Which publication provides assessment procedures?
2. Name the three assessment methods.
3. What are the three types of assessment objects?
4. What does an authorizing official decide?
5. Why should assessment and design be separated?

## References

- [NIST SP 800-37 Rev. 2](https://csrc.nist.gov/pubs/sp/800/37/r2/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53A Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5 with updates](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53B](https://csrc.nist.gov/pubs/sp/800/53/b/upd1/final) — NIST. Accessed 2026-11-27.
