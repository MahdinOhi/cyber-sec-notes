---
title: Security Risk Assessment
module: Security Standards and Frameworks
category: Security Compliance
difficulty: beginner
tags:
  - risk-assessment
  - risk
  - threats
  - methodology
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-30 Rev. 1
  - NIST SP 800-39
  - NIST Cybersecurity Framework 2.0
---

# Security Risk Assessment

> [!info]+ Key idea
>
> A security risk assessment identifies what could harm an objective, estimates how likely and severe it is, and decides what to do. It produces a ranked list of risks with owners, not a document that sits on a shelf.

## What a risk assessment is

A risk assessment is a structured process for understanding uncertainty that could affect objectives. It asks three questions about each possible harm: what could happen, how likely is it, and what would the impact be. The answers produce a risk statement and a priority. The assessment then recommends treatments and assigns owners.

The word assessment is sometimes confused with audit. An assessment looks forward and deals with possibilities. An audit looks backward and tests evidence. Both are needed, but they answer different questions. [[25-Internal-and-External-Audits]] covers audits; this note covers the forward-looking process.

NIST SP 800-30 Rev. 1 is a widely used guide for conducting risk assessments. NIST SP 800-39 describes risk management across three tiers: organization, mission and business process, and information system. An assessment should state which tier it addresses. A board-level assessment and a system-level assessment differ in detail, but they should connect.

> [!note]+ Risk needs an objective
>
> Without an objective, there is nothing to lose. State the objective first: a customer service, a record set, a production line. Then ask what could prevent it.

## The risk lifecycle

Risk assessment is one stage in a larger lifecycle. The diagram shows the full cycle and how assessment connects to governance.

```mermaid
flowchart TD
  S["Set context and objectives"] --> I["Identify assets threats and vulnerabilities"]
  I --> A["Analyze likelihood and impact"]
  A --> E["Evaluate against appetite"]
  E --> T["Select and assign treatment"]
  T --> M["Monitor controls and risk"]
  M --> R["Review and reassess"]
  R --> S
```

The cycle has no final step. Conditions change: systems are replaced, threats evolve, and objectives shift. A review that does not return to context will assess last year's objectives. The arrow from review back to setting context is what keeps the assessment relevant.

Two feedback loops are worth naming. Treatment feeds monitoring because a control must be checked. Monitoring feeds review because results change the risk score. A program that assesses once and then monitors controls may know the control state but not whether the risk picture changed.

## Scope and preparation

Preparation determines the quality of everything that follows. Define the scope by objective, system boundary, data, location, and time. State which tier is addressed. Name the team and the sponsor. Collect inputs: the asset inventory, data classifications, previous incidents, audit findings, threat intelligence, contracts, and the risk appetite statement.

The asset inventory from [[15-Asset-Management-Policy-Template]] sets the boundary. An assessment that misses a system cannot assess its risk. Data classification from [[16-Data-Classification-Policy-Template]] helps estimate impact. The obligation register from [[03-Legal-Regulatory-and-Contractual-Requirements]] identifies duties that create severe consequences.

Choose a method and record it. The organization's approved methodology defines scales, categories, and how scores are combined. This note does not impose a formula. [[23-Risk-Matrix-and-Scoring]] explains that scoring is a local governance decision. Use the approved method consistently so results can be compared over time.

## Identifying risk

Identification produces risk statements. A useful statement has four parts: an asset or objective, a threat, a vulnerability or condition, and the consequence.

For example: "The customer database could be exposed because administrative access does not require a second factor, allowing a stolen password to read customer records." The asset is the database, the threat is credential theft, the vulnerability is the missing second factor, and the consequence is exposure of records.

Sources for identification include workshops with system owners, threat modeling for applications, vulnerability scan results, incident history, audit findings, supplier dependencies, and threat intelligence. No single source is complete. A workshop captures business context; a scan finds technical weaknesses; incidents show what actually happened.

> [!tip]+ Write risks as sentences, not labels
>
> "Phishing" is a topic. "A manager could approve a fraudulent payment after a phishing message because payment requests require no second channel" is a risk that can be scored and treated.

## Analyzing likelihood and impact

Analysis assigns values using the approved scale. Likelihood asks how plausible the event is given existing controls and the threat environment. Impact asks how severe the consequence would be if it occurred. Consider several impact types: financial, legal, operational, safety, and reputation. The highest relevant impact usually drives the result, but the reasoning should be recorded.

Qualitative scales use words such as low, medium, and high with definitions. They are easier for workshops and are common in organizations starting a program. Quantitative approaches use numbers such as expected loss, which needs reliable data that many organizations lack. A hybrid uses words supported by numeric ranges. Choose what the organization can sustain; a complex method with poor data produces false precision.

Evidence matters. A likelihood rating should reference something: an incident history, a scan result, an exposure path, or an expert judgment with a name. An impact rating should reference the business impact analysis or a legal duty. Record the basis in the register so a reviewer can challenge it.

## Evaluating against appetite

Evaluation compares each risk with the appetite and tolerance thresholds in [[08-Risk-Ownership-and-Appetite]]. A risk may be technically high but within appetite for a low-value internal tool, or moderate but outside appetite because it touches personal data. The comparison turns scores into decisions.

Risks above appetite require action. The options are to reduce the risk with controls, transfer part of the consequence, avoid the activity, or seek a formal acceptance from the proper authority. Risks within appetite still need an owner and monitoring; they are not ignored.

## Qualitative and quantitative approaches

| Aspect | Qualitative | Quantitative |
|---|---|---|
| Scale | Words with definitions | Numeric estimates |
| Data need | Moderate | High |
| Speed | Fast in workshops | Slower, needs analysis |
| Strength | Captures context and judgment | Supports cost comparison |
| Weakness | Can be inconsistent between people | False precision with poor data |

Most security programs use a qualitative or hybrid method. The important property is not the sophistication of the scale but its consistent application. Two assessors looking at the same risk should reach a similar rating after discussion. If they do not, the scale definitions need work.

## A worked example

Northwind Example Ltd assesses an order service. The team identifies a risk: a long outage of the checkout service could prevent orders and breach a contract. The asset is the checkout service, the threat is a storage failure, the vulnerability is that the service depends on a single storage cluster, and the consequence is lost orders and a contract penalty.

Using the organization's approved scale, the team assigns a medium likelihood and a high impact. Evaluation against appetite shows that availability risk for customer-facing services is set to low, so the risk is outside appetite. Treatment options are a second storage target, a tested failover, and a manual order process for a limited period. The team selects the second target and a failover test, assigns the platform owner, and sets a review date.

After implementation, the residual assessment is lower because the single point of failure is removed. The residual value is recorded with the evidence: a configuration export and a failover test result. The risk stays on the register because it still exists, but it now sits within tolerance. [[24-Inherent-and-Residual-Risk]] explains these two states in detail.

## Running a risk workshop

A workshop is the most common way to identify and analyze risks. Invite the objective owner, a system owner, a security specialist, an operations representative, legal or compliance where duties are involved, and a facilitator who does not own the systems. A mix of people prevents a single perspective dominating.

The facilitator states the objective and scope, then asks each participant to list risks silently before discussion. Silent listing reduces the influence of senior voices. Read the list aloud, merge duplicates, and write each risk as a full sentence. Then score each one with the approved scale, discussing disagreements rather than averaging them silently.

End the workshop with three outputs: the risk statements, the owners, and the follow-up actions for missing information. Circulate the notes within a defined period and ask for corrections. An assessment that is not reviewed by the owners will contain errors.

## A scoring helper in Python

A small script can apply an approved local mapping to a set of risks. The example below uses a synthetic mapping and data; it does not define a universal formula.

```python
# Purpose: apply a locally approved qualitative mapping to fictional risks.
# Prerequisites: Python 3.9+ with standard library only.
# Dependencies: none. Input is a JSON array of risk records.
# Validation status: NOT_TESTED (illustrative, not executed here).
import json
from pathlib import Path

# Illustrative local mapping. Replace with the organization's approved method.
BANDS = {
    ("low", "low"): "low",
    ("low", "medium"): "low",
    ("medium", "low"): "low",
    ("medium", "medium"): "medium",
    ("high", "low"): "medium",
    ("low", "high"): "medium",
    ("medium", "high"): "high",
    ("high", "medium"): "high",
    ("high", "high"): "high",
}

def band(risk):
    return BANDS.get((risk["likelihood"], risk["impact"]), "undefined")

if __name__ == "__main__":
    risks = json.loads(Path("risks.json").read_text(encoding="utf-8"))
    for item in risks:
        print(f"{item['id']}: {band(item)}")
```

Save a JSON array such as `{"id": "R-01", "likelihood": "medium", "impact": "high"}` as `risks.json` and run `python apply_bands.py`. Expected output is one line per risk with its band. An unknown combination prints `undefined` rather than guessing, which is the correct behavior when the approved method does not cover a case. Error handling is simple: malformed input raises a Python exception. Security considerations: risk data is sensitive, so restrict file access and do not print full statements to shared logs. Testing method: confirm each of the nine defined combinations and one invalid combination. Limitation: the script applies a mapping only. It cannot judge whether the likelihood and impact inputs are correct, and the mapping is illustrative, not a requirement.

## Common mistakes and limitations

- Assessing systems instead of objectives.
- Writing risks as topics rather than statements.
- Scoring without evidence or a recorded basis.
- Treating the score as a fact rather than an estimate.
- Using a different scale in each team.
- Ignoring risks that sit within appetite.
- Never revisiting an assessment after a change.
- Letting the person who owns a control score its own effectiveness without review.

An assessment is a snapshot of judgment. It cannot reveal an unknown threat or guarantee that a score is right. Its value is a shared, recorded view of uncertainty that leaders can act on. [[01-Governance-Risk-and-Compliance]] connects that view to governance decisions.

## How risk assessment practice developed

Risk assessment entered security from other disciplines. Engineering had failure analysis, finance had credit and market risk, and safety had hazard analysis. Each offered a way to combine likelihood and consequence. Security teams adopted these ideas in the 1990s and 2000s as systems became central to business operations. Early efforts were often spreadsheet exercises with scores that nobody trusted, because the inputs were guesses and the outputs were not used.

The field improved when two things happened. First, organizations connected assessments to real decisions: a risk above appetite had to be treated or formally accepted by a named person. This gave the process consequences. Second, standards such as NIST SP 800-30 and NIST SP 800-39 provided a common vocabulary and structure. A team could now run an assessment that another team understood.

Current practice emphasizes repeatability and evidence. A score should be supported by something observable, and the same method should be used each cycle so trends are meaningful. When a program produces an assessment nobody uses, the problem is usually not the template. It is that no decision authority is attached to the results. [[08-Risk-Ownership-and-Appetite]] supplies that authority.

## Threats, vulnerabilities, and controls

Clear definitions prevent confusion in workshops. A threat is a possible cause of harm, such as an attacker, a mistake, a hardware failure, or a storm. A vulnerability is a weakness that a threat can exploit, such as a missing control, a misconfiguration, or an absent process. A control is a measure that reduces likelihood or impact. A risk exists when a threat can exploit a vulnerability to harm an objective.

This separation helps because treatments differ. If the threat is a component failure, the treatment may be redundancy. If the vulnerability is a missing check, the treatment is the check. If both exist, several controls may be needed. A risk statement that names only the threat, such as "ransomware," does not tell the team what to fix.

Controls also change the assessment. Controls already in place affect the initial likelihood estimate. Proposed controls affect the residual estimate after treatment. Record which controls are assumed in each rating, so a future reviewer can see whether those controls still exist. [[24-Inherent-and-Residual-Risk]] explains the two states.

## Using evidence in ratings

A rating without evidence is an opinion. Opinions are useful in workshops, but they should be recorded as such and replaced with data where possible. Evidence for likelihood includes incident counts, near-miss reports, scan results, access review findings, and exploit catalogs. Evidence for impact includes the business impact analysis, contract clauses, legal duties, and customer commitments.

Where evidence is thin, state the assumption and name the person who made it. Review those assumptions first in the next cycle. A risk register that lists the source of each rating is far more useful than one with bare scores. It also makes disagreement productive: two people can discuss the evidence rather than defend a number.

> [!note]+ Expert judgment is allowed
>
> Not everything can be measured. A senior engineer's view that a design is fragile is valuable. Record it as expert judgment with the person's role and the date, and test it when possible.

## Connecting to the risk register

An assessment produces risk statements; the register manages them over time. Each assessed risk should enter the register with an ID, owner, scores, basis, treatment, control links, and review date. The register then becomes the single source for reporting and for tracking treatments. [[22-Risk-Register-with-Python]] shows how to analyze the data. [[23-Risk-Matrix-and-Scoring]] explains how the approved method is represented.

Do not run a separate list for each team and expect a consistent view. Use shared identifiers and a common method. Where a risk is specific to one system, link it to the asset record. Where a risk is tied to a duty, link it to the obligation register. These links are what turn a register into a governance tool.

## Assurance and limits of the assessment

An assessment can be reviewed for quality. Check that objectives were stated, that risks are full sentences, that scores have a recorded basis, that appetite was applied, that owners are named, and that treatments have dates. Sample a few risks and ask the owner whether the statement matches reality. This review is itself evidence that the process is governed.

The assessment has real limits. It reflects what participants knew at the time. It may miss a novel attack path or overestimate a familiar one. It depends on the quality of the inventory and the honesty of the discussion. Threats change between cycles, so a current assessment can become stale quickly. Require reassessment on trigger events such as a major incident, a new system, or a change in a critical supplier.

## Records to retain

Keep the scope statement, the participant list, the inputs used with their dates, the method version, the risk statements with ratings and bases, the appetite comparison, the owners and treatments, the workshop notes with corrections, and the approval record. Retain these with the risk register so an examiner can follow one risk from identification to treatment.

A dated record of the method is especially important. If the scale changes, last year's scores cannot be compared directly. Note the version of the method on every assessment.

## Reporting assessment results

The output of an assessment should reach three audiences. The steering committee needs the risks above appetite, the trend, and the decisions required. System owners need their assigned risks and treatments. Auditors need the method, evidence, and approval record. A single long report rarely serves all three; produce a short leadership summary and keep the detail in the register.

The leadership summary should fit on a few pages. State the scope and date, the number of risks by band, the changes since the last assessment, the risks above appetite, and the decisions requested. Avoid technical detail that does not change a decision. Include the method version so a reader knows how to interpret the bands.

Owners receive their risk rows with the evidence basis and the treatment requested. They should confirm or challenge the statement before it is finalized. An owner who never saw the assessment cannot be held to it. Record the confirmation date.

## Common facilitation problems

Workshops fail in predictable ways. A senior participant may state a rating first, and others follow. The facilitator should list risks silently before discussion and invite the quietest voices first. A team may focus on technologies they like rather than objectives that matter. Restate the objective whenever the conversation drifts. A group may treat likelihood as certainty because an event happened once. Ask for the conditions that would allow it again.

Another problem is confusing a control with a risk. "We have a firewall" is not a risk statement. Ask what threat the firewall addresses and what would happen if it failed. The resulting statement can be scored. A workshop that produces a list of controls has not assessed risk, though the list may be useful later when treatments are chosen.

Time pressure leads to rushed scores. If a rating cannot be justified with evidence or a named judgment, mark it as provisional and assign someone to resolve it. A register with a few honest provisional entries is better than one with confident guesses. Record the follow-up date and review those entries first in the next cycle.

## Linking assessment to controls

An assessment should identify which controls currently address each risk and which proposed controls would reduce it. This link turns the assessment into a treatment plan. Without it, the team may propose a new control when an existing one already covers the threat but needs better operation. Check whether each existing control is operating before assuming it reduces risk. [[05-Control-Objectives-and-Baselines]] explains how control effectiveness is tested.

Where no control exists, define the objective first and then select a control. Record the expected change in likelihood or impact. After implementation, reassess with the same method and compare. If the rating did not move, investigate why. A treatment that produces no measurable change is either poorly chosen or not working.

Keep the links in the register as IDs, not prose. A script can then report which risks rely on a control that has a failed test. This is one of the most useful automated checks in a risk program. [[22-Risk-Register-with-Python]] shows the pattern.

## Frequency and triggers

Assessments should run on a schedule and on events. A full assessment might be annual, with focused assessments when a major system, supplier, or regulation changes. A trigger list makes this predictable: significant incident, new critical service, new high-tier supplier, major architecture change, change in law, or a control that fails repeatedly. The risk manager opens the assessment and records why.

Between full assessments, keep the register alive by updating individual risks when evidence changes. A failed control test, a new scan result, or a near miss may warrant a rescore. Record the reason with the new rating. This avoids waiting a year to reflect a known change. [[24-Inherent-and-Residual-Risk]] explains how residual ratings move when controls fail.

## Summary

A security risk assessment identifies risks as full statements, analyzes them with the approved local method, evaluates them against appetite, and assigns treatments and owners. It is one stage in a repeating lifecycle. Record the basis for each rating and revisit the assessment when conditions change.

> [!success]+ Key takeaways
>
> Start with objectives. Write risk statements with threat, vulnerability, and consequence. Use the organization's approved scale and record the evidence. Evaluate against appetite and assign an owner. Repeat on change.

## References

- [NIST SP 800-30 Rev. 1, Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST SP 800-39, Managing Information Security Risk](https://csrc.nist.gov/pubs/sp/800/39/final) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [CISA Risk Management resources](https://www.cisa.gov/resources-tools) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
- [ISO 31000 risk management public page](https://www.iso.org/standard/65694.html) — International Organization for Standardization. Automated fetch returned HTTP 403 during research; edition claims require manual verification. Accessed 2026-11-27.
