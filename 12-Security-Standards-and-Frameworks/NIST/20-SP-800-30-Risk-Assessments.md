---
title: NIST SP 800-30 Risk Assessments
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - risk-assessment
  - sp-800-30
  - risk-register
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/30/r1/final
---

# NIST SP 800-30 Risk Assessments

> [!info]+ Key idea
>
> NIST Special Publication (SP) 800-30 Revision 1 is the NIST guide for conducting risk assessments. It turns the broad risk management process into a repeatable set of steps that produce a prioritized list of risks for decision makers.

> [!important]+ Verified publication status
>
> The current final publication is SP 800-30 Revision 1, published September 2012. It supersedes SP 800-30 from July 2002. No later final revision was listed on the NIST Computer Security Resource Center (CSRC) page accessed 2026-11-27.

## Introduction and purpose

Risk management is the process of identifying uncertainty that could affect an organization and deciding what to do about it. A risk assessment is one part of that process. It is the analytical step that produces evidence about which risks matter most.

NIST SP 800-30 Revision 1, titled *Guide for Conducting Risk Assessments*, explains how to perform that analysis. It was published in September 2012 by a Joint Task Force Transformation Initiative. The document amplifies the guidance in NIST SP 800-39, which describes risk management at three levels of an organization.

The publication does not tell an organization which risks it must accept. It provides a method. Senior leaders use the output to decide appropriate courses of action. This distinction matters. The guide supports judgment rather than replacing it.

The official abstract states that risk assessments are carried out at all three tiers in the risk management hierarchy. Those tiers are the organization level, the mission and business process level, and the information system level. A risk assessment performed for a single application looks different from one performed for an entire agency. The same terminology and logic apply at each tier.

This note explains the concepts, process, and practical output of SP 800-30 Revision 1. It uses a fictional organization with synthetic data. It does not reproduce the text of the publication. Readers who need the authoritative requirements should read the official document from NIST CSRC.

## Why a formal risk assessment method is needed

People assess risk informally all the time. A developer might say that a bug is unlikely to matter. A manager might say that a system is important. Those statements are not comparable. They use different scales, different evidence, and different assumptions.

A formal method solves four problems. First, it creates a common vocabulary. Everyone uses the same terms for threat, vulnerability, impact, and likelihood. Second, it creates a repeatable process. Two different analysts working from the same evidence should reach similar conclusions. Third, it creates a traceable record. A reviewer can see why a risk was rated high or low. Fourth, it creates a prioritized list. Resources are finite, so the organization needs to know where to spend them first.

Without a formal method, risk decisions depend on who speaks loudest. With a formal method, decisions depend on documented evidence and explicitly stated assumptions.

> [!note]+ Scope of this note
>
> This note explains SP 800-30 Revision 1 as a publication and a method. The broader Risk Management Framework is covered in [[12-NIST-RMF-Overview]] and [[21-SP-800-37-RMF]]. Control selection is covered in [[22-SP-800-53-Security-Controls]]. A worked categorization example appears in [[36-System-Categorization-Example]].

## Core terminology

Precision matters in risk work. The following terms are used in SP 800-30 and throughout this vault.

Risk is the potential that a given threat will exploit vulnerabilities of an asset or group of assets and thereby cause harm to the organization. It is not a certainty. It is a possibility combined with a consequence. Many practitioners write risk as a function of likelihood and impact. That shorthand is useful, but it hides the role of threat sources and predisposing conditions.

A threat source is the actor or event that could cause harm. Examples include a hostile attacker, a careless insider, a software defect, a natural disaster, and a structural failure. Threat sources can be intentional or unintentional. They can be human or environmental.

A threat event is the specific action or occurrence that a threat source could carry out. An attacker attempting credential stuffing against a web login is a threat event. A power failure in a data center is a threat event.

A vulnerability is a weakness in an information system, a security procedure, an internal control, or a design that a threat source could exploit. A missing patch, a misconfigured firewall rule, and an unclear approval process are all vulnerabilities. The publication also uses the term predisposing condition. A predisposing condition is a characteristic of the system or environment that increases the likelihood of a successful attack. An exposed service on the public internet is a predisposing condition.

Impact is the magnitude of harm that could result if a threat event occurs. Impact is usually expressed for the security objectives of confidentiality, integrity, and availability. Confidentiality means that information is not disclosed to unauthorized parties. Integrity means that information is not modified without authorization and remains trustworthy. Availability means that information and systems are accessible when needed.

Likelihood is the probability that a threat event will occur and result in harm. Likelihood combines the motivation and capability of a threat source with the ease of exploitation and the presence of safeguards.

Residual risk is the risk that remains after safeguards are applied. Inherent risk is the risk that would exist without safeguards. The difference between inherent and residual risk is one way to express the value of a control.

> [!warning]+ Do not equate threat with risk
>
> A threat exists whether or not a vulnerability exists. A vulnerability exists whether or not anyone tries to exploit it. Risk exists when a threat source can exploit a vulnerability and cause harm. A missing patch on an isolated lab machine and a missing patch on an internet-facing server carry very different risk.

## The three tiers of risk management

SP 800-30 supports risk assessments at three tiers. Understanding the tiers prevents a common error: assessing a system in isolation from the mission it supports.

Tier 1 is the organization level. Risk assessment at this tier considers the entire enterprise. It covers governance, strategy, legal obligations, the risk appetite of senior leaders, and the overall threat environment. Output at this tier guides investment and policy.

Tier 2 is the mission and business process level. Risk assessment at this tier considers a specific business function, such as payment processing or patient record management. It translates organization-level guidance into operational priorities.

Tier 3 is the information system level. Risk assessment at this tier considers a particular system, such as a web application or a database server. It uses the most detailed evidence, including configuration data, scan results, and audit logs.

A risk identified at Tier 3 can be escalated to Tier 2 or Tier 1 if it affects higher-level objectives. A vulnerability in one system might reveal a systemic problem in how the organization manages patches. The tiers are connected through communication, not through a one-way command chain.

## The risk assessment process

SP 800-30 organizes risk assessment into three main steps. Each step has outputs that feed the next. The model is deliberately simple enough to apply at any tier.

```mermaid
flowchart TD
  A["Step 1 Prepare"] --> B["Define purpose and scope"]
  B --> C["Identify assumptions and constraints"]
  C --> D["Step 2 Conduct assessment"]
  D --> E["Identify threat sources and events"]
  E --> F["Identify vulnerabilities and conditions"]
  F --> G["Determine impact"]
  G --> H["Determine likelihood"]
  H --> I["Determine risk"]
  I --> J["Step 3 Maintain assessment"]
  J --> K["Monitor risk over time"]
  K --> L["Update when systems or threats change"]
```

The diagram shows a linear flow for clarity. In practice the steps repeat. New information during assessment can change the scope established during preparation. Maintenance triggers a fresh assessment when conditions change materially.

### Step 1. Prepare for the assessment

Preparation establishes the purpose, scope, and boundaries of the work. This step is often rushed, and that causes most later problems.

The purpose statement answers why the assessment is being done. A purpose might be to support an authorization decision, to prioritize a remediation budget, or to satisfy a contractual obligation. A clear purpose determines how much detail is needed.

The scope statement answers what is included and what is excluded. It names the systems, processes, locations, and time period. It also names the assumptions. An assumption might be that the network diagram is current or that a third party provides a particular safeguard. Assumptions must be written down because they can be wrong.

Preparation also identifies the risk model and the assessment approach. A qualitative approach uses categories such as low, moderate, and high. A quantitative approach uses numerical probabilities and loss estimates. Most organizations use a qualitative approach because reliable numerical data is hard to obtain.

Finally, preparation assigns roles. Analysts gather evidence, subject matter experts validate it, and decision makers accept the results. Separating these roles reduces bias.

### Step 2. Conduct the assessment

This is the analytical core. It produces the risk results.

The first activity is identifying threat sources and threat events. Analysts consider the full range: hostile actors, malicious insiders, unintentional human error, structural failures, natural disasters, and environmental hazards. For each source, they identify plausible events. The publication emphasizes that threat information should come from multiple sources. Threat intelligence feeds, incident history, audits, and vendor advisories all contribute.

The second activity is identifying vulnerabilities and predisposing conditions. Analysts examine the system and its environment. They review scan reports, configuration settings, policies, and past findings. They also look for conditions that make exploitation easier, such as flat networks or shared administrative credentials.

The third activity is determining impact. Analysts estimate the harm to confidentiality, integrity, and availability. They also consider harm to organizational operations, organizational assets, individuals, other organizations, and the nation. The impact analysis should be tied to the value of the information and the mission, not to the technical severity of a vulnerability alone.

The fourth activity is determining likelihood. Analysts consider the threat source's motivation and capability, the nature of the threat event, the presence and effectiveness of safeguards, and the predisposing conditions. Likelihood is not a guess about whether an attack will happen this year. It is a reasoned estimate under stated assumptions.

The fifth activity is determining risk. Analysts combine impact and likelihood using a defined scale. The combination produces a risk level and a rationale. The rationale is essential. A rating without a rationale cannot be reviewed or challenged.

The final activity is producing the assessment results. Results are recorded in a risk register or equivalent artifact. Each entry includes the risk scenario, the affected assets, the impact, the likelihood, the resulting risk level, the recommended course of action, and the owner.

### Step 3. Maintain the assessment

Risk is not static. Systems change, patches are applied, new threats appear, and business priorities shift. Maintenance keeps the assessment current.

The publication recommends monitoring risk on an ongoing basis. Organizations track risk factors and triggers. A trigger might be a new critical vulnerability, a change in the threat environment, a significant architecture change, or the completion of a remediation project.

Maintenance also includes reviewing the assessment at defined intervals and after significant events. The output of monitoring feeds [[28-SP-800-137-Continuous-Monitoring]] and the Monitor step of the Risk Management Framework.

> [!important]+ Risk registers are living documents
>
> A risk register that is written once and stored in a folder is nearly useless. Assign an owner to every risk, attach a review date, and record the evidence used for each rating. See [[34-CSF-Gap-Assessment]] for a related prioritization approach.

## A worked qualitative risk model

The following model is illustrative and uses synthetic data. It follows the logic of SP 800-30 without reproducing the publication's tables.

Impact is rated on a four-point scale:

| Impact rating | Meaning for the fictional organization |
|---|---|
| Very low | Negligible disruption, no sensitive data involved |
| Low | Minor disruption, internal data only, easily recovered |
| Moderate | Meaningful disruption, internal data exposed, recovery in days |
| High | Major disruption, regulated data exposed, recovery in weeks |

Likelihood is rated on a four-point scale:

| Likelihood rating | Meaning for the fictional organization |
|---|---|
| Very low | No credible threat source identified; strong safeguards |
| Low | Credible source but strong controls or low motivation |
| Moderate | Credible source and plausible path; some safeguards absent |
| High | Known active threat, exposed path, weak safeguards |

Risk is determined by combining the two ratings. A simple matrix works for many organizations.

| Impact / Likelihood | Very low | Low | Moderate | High |
|---|---|---|---|---|
| Very low | Very low | Low | Low | Moderate |
| Low | Low | Low | Moderate | Moderate |
| Moderate | Low | Moderate | High | High |
| High | Moderate | Moderate | High | High |

An organization must define this matrix before the assessment begins. Changing the matrix after seeing results produces biased outcomes.

Consider a fictional organization, Northwind Labs, which operates a customer portal. A threat event is credential stuffing against the portal. The impact is rated moderate because customer records could be exposed. The likelihood is rated high because the portal is internet-facing, multifactor authentication is absent, and the organization has seen similar attempts. The resulting risk is high.

## Building a risk register

A risk register is the primary practical output of a risk assessment. It converts analysis into actionable items. The table below shows a small synthetic register for Northwind Labs.

| ID | Risk scenario | Impact | Likelihood | Risk | Owner | Action | Review date |
|---|---|---|---|---|---|---|---|
| R-001 | Credential stuffing on customer portal exposes accounts | Moderate | High | High | IAM lead | Enable multifactor authentication | 2027-01-15 |
| R-002 | Unpatched web server allows remote code execution | High | Moderate | High | Platform lead | Deploy patch within 14 days | 2026-12-10 |
| R-003 | Lost laptop exposes internal documents | Low | Low | Low | IT manager | Enable full disk encryption | 2027-03-01 |
| R-004 | Ransomware halts file server operations | High | Moderate | High | Infrastructure lead | Test offline backups | 2026-12-20 |
| R-005 | Misconfigured storage bucket exposes reports | Moderate | Low | Low | Cloud lead | Add configuration check | 2027-02-01 |

The register shows why narrative matters. R-002 and R-004 have the same rating but very different actions. A register that only stores a color or a number loses that information.

## Python risk scoring example

The following script implements the illustrative matrix and computes a risk register summary. It uses synthetic data and no credentials.

Purpose: demonstrate repeatable risk scoring from structured input.

Prerequisites: Python 3.9 or later. No third-party packages are required.

Installation: no installation is needed. Save the code as `risk_score.py`.

```python
# risk_score.py
# Illustrative SP 800-30 style qualitative risk scoring.
# Synthetic data only. Code validation: NOT_TESTED (not executed).

from dataclasses import dataclass
from typing import Dict, List

ORDER = {"Very low": 0, "Low": 1, "Moderate": 2, "High": 3}

# Rows are impact levels, columns are likelihood levels.
MATRIX = {
    "Very low": ["Very low", "Low", "Low", "Moderate"],
    "Low": ["Low", "Low", "Moderate", "Moderate"],
    "Moderate": ["Low", "Moderate", "High", "High"],
    "High": ["Moderate", "Moderate", "High", "High"],
}

@dataclass
class Risk:
    risk_id: str
    scenario: str
    impact: str
    likelihood: str
    owner: str

def determine_risk(impact: str, likelihood: str) -> str:
    """Return the qualitative risk level defined by the matrix."""
    if impact not in MATRIX or likelihood not in ORDER:
        raise ValueError("Impact or likelihood value is outside the defined scale")
    return MATRIX[impact][ORDER[likelihood]]

def summarize(risks: List[Risk]) -> Dict[str, int]:
    """Count risks by result level."""
    summary: Dict[str, int] = {}
    for risk in risks:
        level = determine_risk(risk.impact, risk.likelihood)
        summary[level] = summary.get(level, 0) + 1
    return summary

if __name__ == "__main__":
    sample = [
        Risk("R-001", "Credential stuffing on portal", "Moderate", "High", "IAM lead"),
        Risk("R-002", "Unpatched web server", "High", "Moderate", "Platform lead"),
        Risk("R-003", "Lost laptop", "Low", "Low", "IT manager"),
        Risk("R-004", "Ransomware on file server", "High", "Moderate", "Infrastructure lead"),
        Risk("R-005", "Misconfigured storage bucket", "Moderate", "Low", "Cloud lead"),
    ]
    for item in sample:
        print(item.risk_id, determine_risk(item.impact, item.likelihood), item.owner)
    print("Summary:", summarize(sample))
```

Explanation of the code:

- `ORDER` converts the four likelihood labels into column indexes. Keeping the scale in one place prevents inconsistent ordering.
- `MATRIX` encodes the organization's agreed risk determination rule. It must be approved before use.
- `determine_risk` combines an impact rating and a likelihood rating. It raises a `ValueError` if an input is outside the defined scale. That validation prevents silent errors.
- `summarize` counts results by level. The count helps a manager see where to focus.
- The `__main__` block uses five synthetic risks. No real data is present.

Execution: run `python risk_score.py` from a directory containing the file.

Expected output format: one line per risk containing the identifier, the risk level, and the owner, followed by a summary dictionary. The output is illustrative and was not executed during writing.

Error handling: invalid rating strings raise a `ValueError`. In production, that exception should be caught and reported with the record identifier.

Security considerations: the script reads no files and makes no network calls. A production version that loads a register from disk should validate the schema and restrict file paths.

Limitations: a qualitative matrix cannot express uncertainty or combined risk. It also treats all risks within one cell as equal. Analysts must still write the rationale.

Testing method: add unit tests for all sixteen combinations of impact and likelihood. Assert that a moderate impact with high likelihood returns high, and that an out-of-range value raises an error.

## Common mistakes and misconceptions

Several errors appear repeatedly in risk assessments.

The first error is treating a vulnerability scan as a risk assessment. A scan finds technical weaknesses. It does not identify threat sources, estimate business impact, or determine likelihood. Scan output is evidence for an assessment, not the assessment itself.

The second error is rating risk by technical severity alone. A critical vulnerability on an isolated test system may pose little organizational risk. A medium vulnerability on a system holding regulated data may pose significant risk. Impact must be tied to mission and data value.

The third error is ignoring safeguards. Some teams rate likelihood as high because an attack is possible everywhere. That ignores controls that block the attack path. Safeguards should be identified and their effectiveness considered.

The fourth error is omitting rationale. A risk level without a rationale cannot be audited or updated reliably.

The fifth error is confusing the three tiers. A system-level assessment should not substitute for an organization-level assessment. Each tier asks different questions.

## Advanced considerations

Risk assessments operate under uncertainty. Evidence is incomplete, threat behavior changes, and people interpret scales differently. Mature programs address this in several ways.

They calibrate their scales with examples. An organization defines what "moderate impact" means for availability using concrete recovery times and affected user counts. Calibration reduces disagreement between analysts.

They separate inherent and residual risk. Inherent risk shows the exposure without safeguards. Residual risk shows what remains. Reporting only residual risk can hide dependence on a fragile control.

They aggregate carefully. Adding risk scores across systems can produce misleading totals. A high risk in one critical system matters more than many low risks in unimportant systems. Narrative and context remain necessary.

They link assessment to monitoring. Static assessments decay quickly. A continuous monitoring program, as described in [[28-SP-800-137-Continuous-Monitoring]], supplies the evidence that keeps ratings current.

They document uncertainty explicitly. If a key assumption is unverified, the register should say so. An assumption that later proves false should trigger reassessment.

## Relationship to other NIST publications

SP 800-30 sits inside a larger ecosystem. SP 800-39 describes the overall risk management process at three tiers. SP 800-37 describes the Risk Management Framework, which uses risk assessment results during categorization, control selection, and authorization. SP 800-53 provides the control catalog. SP 800-53A explains how to assess whether controls work as intended.

The Cybersecurity Framework 2.0, described in [[03-NIST-CSF-2.0-Overview]], uses risk management as a central idea. CSF Tier and Profile concepts complement SP 800-30 but are not identical to it. Do not assume that a CSF Tier corresponds directly to an SP 800-30 risk rating.

For readers who want the control side of the same process, [[23-SP-800-53A-Assessments]] explains control assessment. For the governance context, [[33-Publication-Status-Register]] records the current status of each publication cited here.

## Summary

SP 800-30 Revision 1 provides a structured method for risk assessment. It defines preparation, conduct, and maintenance as three steps. It requires analysts to identify threat sources and events, vulnerabilities and predisposing conditions, impact, and likelihood before determining risk. Its output is a prioritized, evidence-based set of risks with owners and actions.

The publication is a 2012 document and remains the current final revision on CSRC as of 2026-11-27. It is guidance, not a certification standard. Its value comes from disciplined application: clear scope, defined scales, written rationale, assigned owners, and regular updates.

## References

- [NIST SP 800-30 Rev. 1, Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — NIST Computer Security Resource Center. Accessed 2026-11-27.
- [NIST SP 800-39, Managing Information Security Risk](https://csrc.nist.gov/pubs/sp/800/39/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-37 Rev. 2, Risk Management Framework](https://csrc.nist.gov/pubs/sp/800/37/r2/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST SP 800-137, Information Security Continuous Monitoring](https://csrc.nist.gov/pubs/sp/800/137/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST Risk Management group publications](https://csrc.nist.gov/projects/risk-management) — NIST CSRC. Accessed 2026-11-27.
