---
title: SP 800-53A Assessments
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - sp800-53a
  - assessment
  - evidence
  - oscal
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/53/a/r5/final
  - https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
---

# SP 800-53A Assessments

> [!info]+ Key idea
>
> SP 800-53A explains how to assess controls. SP 800-53 states what a control is. SP 800-37 places assessment inside the RMF. The three publications form a chain from safeguard to evidence to risk decision.

## What SP 800-53A provides

NIST Special Publication 800-53A Revision 5 is titled Assessing Security and Privacy Controls in Information Systems and Organizations. It was published in January 2022. It supersedes Revision 4 from December 2014. NIST issued Release 5.2.0 in August 2025, adding assessment procedures for new controls.

The publication provides a methodology and a set of assessment procedures. The procedures align with the controls in SP 800-53 Revision 5. This alignment is why the two publications are usually read together. They are customizable. An organization can tailor them to a system.

Assessment answers a practical question. Does the control work as intended? A policy that states a rule is not enough. The assessor needs evidence that the rule is followed.

> [!important]+ What, how, and when
>
> SP 800-53 says what controls exist. SP 800-53A says how to assess them. SP 800-37 says when assessment happens in the RMF.

## Assessment objects

An assessment object is the thing being examined. SP 800-53A groups objects into three types.

Specifications are documents. Policies, procedures, plans, requirements, and design specifications belong here. They describe what should happen.

Mechanisms are technical or physical implementations. A firewall rule, an access control list, an encryption setting, and a lock are mechanisms.

Activities are actions by people. An access review, a training session, an incident exercise, and a patch deployment are activities.

A strong assessment covers all three types. A policy alone shows design. A mechanism shows implementation. An activity shows operation.

## Assessment methods

Three methods are used to examine objects.

Examine means reviewing an artifact. An assessor reads a policy or a configuration export. Examination is good for specifications and mechanisms.

Interview means asking a person. An assessor asks how a review is performed. Interviews reveal practice but depend on memory and honesty.

Test means operating the control. An assessor attempts an action and observes the result. Testing gives direct evidence of behaviour.

Using several methods for one control gives stronger assurance. A test that is not supported by a record may not show consistent operation. A record with no test may not show correct configuration.

## Assessment procedures and determinations

A procedure contains steps for evaluating a control. Each step includes a determination statement. The assessor evaluates the statement against evidence and records a determination.

Determinations are narrow. Each answers one question about a control. A finding is broader. It summarises the condition of the control and its effect on risk.

The assessor links each determination to evidence. A reviewer should be able to open a determination and see what supported it.

Results are used in the security assessment report. They also update the risk assessment and support the authorization decision.

## Assessment plan

An assessment plan defines scope, methods, and schedule. It should include the following.

- System identity and boundary.
- Controls in scope.
- Inherited controls and provider evidence.
- Selected procedures and tailoring.
- Evidence needed for each procedure.
- Assessor names and independence notes.
- Timeline and reporting format.

A good plan prevents discovery during the assessment that evidence does not exist.

## Relationship to the RMF

Assessment is the fifth RMF step. It follows Implement and precedes Authorize. The system security plan defines scope. The assessment produces a report. The report feeds the authorization decision.

Assessment also supports Monitor. Ongoing authorization uses assessment results as a baseline. A later reassessment shows whether controls still work.

## Diagram

The diagram below shows the assessment workflow.

```mermaid
flowchart TD
  SSP["System security plan"] --> PLAN["Assessment plan"]
  P53["SP 800-53 controls"] --> PLAN["Assessment plan"]
  P53A["SP 800-53A procedures"] --> PLAN["Assessment plan"]
  PLAN["Assessment plan"] --> SPEC["Examine specifications"]
  PLAN["Assessment plan"] --> MECH["Examine mechanisms"]
  PLAN["Assessment plan"] --> ACT["Examine activities"]
  SPEC["Examine specifications"] --> DET["Determinations"]
  MECH["Examine mechanisms"] --> DET["Determinations"]
  ACT["Examine activities"] --> DET["Determinations"]
  DET["Determinations"] --> FIND["Findings"]
  FIND["Findings"] --> SAR["Security assessment report"]
  SAR["Security assessment report"] --> RISK["Risk assessment update"]
  RISK["Risk assessment update"] --> AO["Authorization decision"]
  SAR["Security assessment report"] --> MON["Monitoring baseline"]
```

The diagram shows that three object types feed determinations. Determinations become findings. Findings support the report, the risk update, the decision, and monitoring.

## Practical work: summarizing determinations in Python

The example below computes a summary from synthetic determination records.

### Purpose

The script reports controls with unsatisfied determinations and counts methods used.

### Prerequisites and dependencies

Use Python 3.9 or later. No packages are needed. Create `determinations.json` in a lab folder.

### Complete code

```python
import json
from collections import Counter, defaultdict
from pathlib import Path

DATA = Path("determinations.json")

SAMPLE = [
    {"control": "AC-2", "method": "examine", "satisfied": True},
    {"control": "AC-2", "method": "interview", "satisfied": True},
    {"control": "AU-6", "method": "examine", "satisfied": True},
    {"control": "AU-6", "method": "test", "satisfied": False},
    {"control": "IR-4", "method": "interview", "satisfied": True}
]

def load(path):
    if path.exists():
        return json.loads(path.read_text(encoding="utf-8"))
    return SAMPLE

def summarize(records):
    methods = Counter()
    problems = defaultdict(list)
    for rec in records:
        methods[rec["method"]] += 1
        if not rec["satisfied"]:
            problems[rec["control"]].append(rec["method"])
    return methods, dict(problems)

if __name__ == "__main__":
    methods, problems = summarize(load(DATA))
    print("methods used:", dict(methods))
    if problems:
        print("controls with unsatisfied determinations:")
        for control, items in sorted(problems.items()):
            print(f"- {control}: {', '.join(items)}")
    else:
        print("no unsatisfied determinations")
```

### Explanation of the code

The script counts methods and groups unsatisfied determinations by control. A control with an unsatisfied test is a candidate for a finding.

### Execution

Run `python assessment_summary.py`. Replace the sample with `determinations.json` for lab work.

### Expected output format

Illustrative output, not tested here:

```text
methods used: {'examine': 2, 'interview': 2, 'test': 1}
controls with unsatisfied determinations:
- AU-6: test
```

### Error handling and security considerations

The script assumes expected fields. Add validation for real use. Determination records are sensitive. Store them in a controlled location.

### Limitations and testing method

The script does not judge whether a determination is correct. To test it, mark all determinations satisfied and confirm the output changes. Code validation status: NOT_TESTED in this environment.

## Assessment methodology in depth

An assessment is a structured investigation. It begins with a question and ends with a supported conclusion.

Define the question. Each procedure asks whether a control is effective. Effectiveness has two parts. The control must be implemented correctly. It must operate as intended.

Select evidence. A procedure lists the objects an assessor should examine. The assessor gathers those objects. If an object does not exist, that is a finding.

Apply methods. Examine for documents and settings. Interview for practice. Test for behaviour. Record which method produced each observation.

Record determinations. Each determination answers one part of the procedure. Write the evidence reference beside it.

Analyse results. A single unsatisfied determination may be minor. Several related failures can indicate a systemic problem. Look for patterns.

Report. Findings describe conditions and effects. Strengths are also reported. A report with only negative findings gives a distorted picture.

Review. A second person can sample determinations and evidence links. This catches errors before the report is final.

## Evidence quality

Evidence varies in strength. Understanding the differences helps an assessor weigh results.

A document produced by the system is strong. A configuration export from a production device shows a state.

A signed record is strong. A quarterly access review with a reviewer name and date shows operation.

A sample is useful but limited. Ten reviewed accounts do not prove that all accounts were reviewed.

An interview is weak alone. It becomes stronger when supported by a record.

A screenshot can be useful but should include a date and a scope. An undated image has little value.

Freshness matters. A record from before a major change may describe a different system.

Relevance matters. A training record for a different team does not support a control for this system.

## Tailoring procedures

SP 800-53A procedures are customizable. Tailoring adapts them to a system.

Remove steps that do not apply. A step about removable media can be removed when the system has none. Record the reason.

Add steps for system-specific risks. A custom application may need a test that the standard procedure does not include.

Set evidence expectations. State what document, setting, or record is needed for each step.

Define the sample. A procedure may require reviewing a selection of records. State how many and how they are chosen.

Record the tailoring in the assessment plan. An assessor who changes procedures during the assessment without a record creates an inconsistent result.

## Reporting

The security assessment report collects results. A useful report has a clear structure.

Start with scope. Name the system, the boundary, the controls, and the date.

Describe the method. List the procedures, the methods used, and any tailoring.

Present findings. Each finding should include the control, the condition, the evidence, the cause, and the effect on risk.

Include strengths. A successful control is useful information. It shows where the program works.

State limitations. A scope exclusion or a missing evidence source should be visible.

Provide a conclusion. Summarize the overall result without claiming more than the evidence supports.

## OSCAL and automation

NIST provides OSCAL formats for assessment plans and results. Machine-readable data helps teams avoid manual copying.

Automation can check that every selected control has a procedure. It can check that every determination has an evidence link. It can count findings by severity.

Automation needs provenance. Record the catalog and procedure versions. A result generated from an old procedure may be invalid.

Do not let automation make risk decisions. A tool can flag a gap. A person decides what it means.

## Common mistakes expanded

A common error is treating a passed interview as a passed control. A statement about practice needs support.

Another error is assessing only the easy controls. A report that ignores difficult areas gives false comfort.

A third error is using one sample for many systems. A control may operate differently in each.

A fourth error is reporting a finding without a risk effect. A reader cannot prioritize it.

## Determinations in depth

A determination is the smallest unit of assessment result. It answers a narrow question about an assessment object.

Write a determination so that a reviewer can check it. "Policy exists" is better than "good". Include the object identifier and the evidence reference.

A determination can support or not support a statement. Record both. A list with only positive results hides the analysis.

Link evidence directly. A reviewer should not have to search a register. A short reference with a date is enough.

Keep determinations separate from conclusions. A determination says what was observed. A conclusion says what it means for the control.

Group determinations by control in the report. A reader can then see which parts of a control passed and which failed.

## Independence and assessor qualification

An assessor should be competent and, where possible, independent.

Competence means understanding the control, the system, and the assessment method. A person who knows only the tool may miss a policy gap.

Independence means not being the sole judge of your own work. A designer can supply evidence. Another person should evaluate it.

Record the relationship. If an assessor previously worked on the system, note it. A second reviewer can check a sample.

Avoid conflicts of interest. An assessor who is responsible for meeting a deadline may feel pressure to report favourable results. Governance should protect the assessment.

## Worked example

A fictional scheduling system is assessed against a tailored control set. The plan includes an account management control.

For specifications, the assessor examines the access policy. It states a ninety-day review interval and names the approver. The determination is satisfied.

For mechanisms, the assessor exports the group membership list from the identity service. The list shows named accounts. The determination is satisfied.

For activities, the assessor reviews two quarterly access review records. One is complete. The other has no reviewer signature. The determination is not satisfied for the second record.

The finding states the condition. It notes that one of two sampled reviews lacks a signature. The effect is that operation cannot be verified for that quarter. The recommendation is to require a signed record for every review.

For an audit control, the assessor examines log settings and then tests a login failure. The test produces the expected event. Both determinations are satisfied. The report records the strength.

The assessor writes the report with findings and strengths. The risk assessment is updated. The POA&M receives the unsigned review item.

## Assessment lifecycle

Assessment happens at several points in the system life cycle.

An early assessment can evaluate design before implementation. It finds missing plans and unclear responsibilities.

A pre-deployment assessment supports authorization. It is the most comprehensive.

Assessments during operation support monitoring. They can be focused on changed controls.

A final assessment supports retirement. It confirms that data handling and access removal are complete.

Each assessment produces a dated result. Keep results in a series. A trend across results is more useful than one report.

## Final perspective

SP 800-53A turns control language into evidence-based conclusions. A student should remember three ideas. Use more than one method. Separate observations from conclusions. Link every determination to evidence. These habits produce reports that support real decisions.

## Evidence register

An assessment needs a controlled evidence register. The register holds the objects that determinations reference.

Each entry should include an identifier, a title, an object type, a date, an owner, a scope, and a location. The object type tells whether the item is a specification, mechanism, or activity.

Store originals separately from working copies. An analyst may mark up a copy. The original should remain unchanged.

Use a hash where appropriate. A hash lets a reviewer confirm that an item did not change after collection.

Restrict access. The register contains detailed information about controls and weaknesses.

Retire old items by moving them to an archive. Keep the index clear so that current evidence is easy to find.

## Sampling

An assessor rarely examines every instance. Sampling makes assessment practical.

Define the population. A review of access records should name the accounts and the time period.

Choose a method. Random sampling reduces selection bias. Risk-based sampling focuses on high-value items. Both are valid when stated.

State the sample size. A sample of two is weak. A sample should be large enough to support a conclusion.

Report the sample in the finding. A reader needs to know how much was examined.

Avoid convenient samples. Choosing only the nearest records can hide problems.

## Findings structure

A finding should be consistent and concise.

Start with the control identifier and the requirement.

State the condition. This is what the assessor observed.

State the cause if known. A root cause helps the team fix the problem.

State the effect. This is the risk consequence. A condition without an effect is hard to prioritize.

Provide a recommendation. Make it specific and achievable.

Record the evidence references. A reviewer should be able to verify the condition.

Rate severity consistently. Consider the weakness and the importance of the system.

## Assessment plan detail

A plan is more than a schedule. It is a contract between the assessor and the system owner.

List the controls in scope with their identifiers. State which come from the baseline and which were added by tailoring.

List inherited controls. Name the provider and the evidence to be used.

List the selected procedures. Note any tailoring applied to them.

State the evidence needed. A owner who knows the requirements can prepare records in advance.

Name the assessors and note independence.

Define the reporting date and format.

## Relationship to baselines

Baselines determine which controls are selected. Assessment verifies those controls. A control that was excluded by scoping does not appear in the assessment.

A control marked inherited is assessed through provider evidence. A control with a compensating control needs an equivalence check. A control with an unset parameter cannot be fully assessed.

Assessment results can feed back into selection. A control that consistently fails may need a different implementation. A risk that remains after assessment may require additional controls.

## Practical orientation exercise

A short exercise builds assessment skill. Pick one control you know. Write three determination questions for it. For each, name the object type and the method you would use. List the evidence you would need.

Ask a colleague to answer the questions using only the evidence you listed. If they cannot, your evidence description needs work.

Repeat with a control that has an inherited element. Notice how the evidence comes from a provider rather than the system team.

## Assurance and confidence

Assessment produces confidence, not certainty. Confidence depends on evidence quality, coverage, and independence.

Coverage asks how much of the system was examined. A single sample provides limited confidence. A broad sample with consistent results provides more.

Consistency asks whether results agree across methods. A policy, a configuration, and a test that all support the same conclusion give strong confidence. A conflict between them needs investigation.

Independence asks whether the evaluator can be trusted. A second review of a sample improves confidence at low cost.

Report confidence honestly. A phrase such as "no evidence of a problem" is weaker than "no problem exists". Use the weaker phrase when evidence is limited.

## Common mistakes and misconceptions

- Using only interviews as evidence.
- Treating a policy as proof of operation.
- Mixing determination and finding.
- Skipping inherited controls.
- Reporting only strengths.
- Treating an assessment as a permanent guarantee.

## Links to later notes

The catalog is explained in [[17-SP-800-53-Control-Families]]. Baselines appear in [[18-SP-800-53-Baselines-and-Tailoring]]. The RMF step is in [[15-RMF-Assess-and-Authorize]].

## Version awareness

SP 800-53A Revision 5 was published in January 2022 and aligns with SP 800-53 Revision 5. Revision 4 aligned with an earlier catalog. An assessment report should state which version of the assessment publication was used.

NIST issued Release 5.2.0 in August 2025. That release added assessment procedures for controls added to the catalog at the same time. A team using those controls should confirm that its procedure set includes the new items.

A report that mixes procedures from different revisions is inconsistent. It may assess a control using wording that no longer applies. Record versions in the assessment plan.

## Evidence that supports assessment

An assessor expects an assessment plan, evidence records, determinations, findings, a security assessment report, and a risk update. The plan should show tailoring. The determinations should link to evidence. The report should state scope and date.

A strong assessment package shows consistency. Control identifiers match the system plan. Evidence dates fall within the assessment period. Findings link to recommendations and owners.

## Relationship to the wider module

This note completes the RMF and Controls section. Together the notes in this category cover the framework, the process, and the control catalog. The Cybersecurity Framework describes outcomes. The RMF describes the process. SP 800-53 describes safeguards. SP 800-53A describes verification. Each answers a different question, and none replaces the others.

## Closing perspective

Assessment turns control language into evidence-based conclusions. Use several methods. Separate what you saw from what you think it means. Link each determination to evidence. Write findings that include an effect on risk. A report built this way supports an authorization decision and a later monitoring cycle. One built on assumption supports neither. An assessment is a service to decision makers. Write it so that a reader can check the work without asking the assessor to explain it.

## Study note on evidence links

An evidence link is a small field with a large job. It connects a judgement to something a reviewer can inspect. Write the link so that a person can find the item without asking the assessor. Include an identifier, a date, and a location. A phrase such as policy reviewed is not a link. A reference such as POL-01, dated 12 October 2026, evidence register, is. Where an item has a hash, record it. Where an item is a test result, record the test conditions. A link that points to a different scope is misleading. A training record for another team does not support this system's training control. Collect links while the work happens. Reconstructing them later creates gaps and weakens the report.

## Self-check questions

1. When was SP 800-53A Revision 5 published?
2. Name the three assessment object types.
3. Name the three assessment methods.
4. What is a determination statement?
5. How does assessment support monitoring?

## References

- [NIST SP 800-53A Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5 with updates](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-37 Rev. 2](https://csrc.nist.gov/pubs/sp/800/37/r2/final) — NIST. Accessed 2026-11-27.
- [OSCAL content repository](https://github.com/usnistgov/oscal-content) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53B](https://csrc.nist.gov/pubs/sp/800/53/b/upd1/final) — NIST. Accessed 2026-11-27.
