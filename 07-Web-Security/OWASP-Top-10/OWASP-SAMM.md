---
title: OWASP SAMM
aliases:
  - Software Assurance Maturity Model
  - SAMM
tags:
  - web-security
  - owasp
  - program-maturity
  - framework
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# OWASP SAMM

The Software Assurance Maturity Model (SAMM) is an OWASP framework for measuring and improving an organization's software security program. It answers the question, "How mature is our ability to build secure software, and what should we improve next?" This note explains the model's structure, how assessments work, how to build a roadmap, and how SAMM relates to the other OWASP projects.

> [!info]+ Key idea
>
> SAMM measures processes, not individual bugs. It scores an organization across business functions and security practices, then helps teams choose realistic improvements. Use it to run a program, not to test a single application.

## Fundamentals

### What maturity means

Maturity describes how consistently and effectively an organization performs a practice. A low-maturity team may do security work only when an incident occurs. A high-maturity team defines the practice, measures it, and improves it continuously. SAMM provides a scale so that progress can be discussed and tracked.

### Why a program framework is needed

Tools and checklists address individual applications. They do not answer whether an organization can repeat success across all projects. A program framework covers governance, design, implementation, verification, and operations. It helps leaders allocate resources and show improvement over time.

> [!note+] Different purpose
>
> [[OWASP-ASVS]] defines requirements for an application. [[OWASP-WSTG]] defines how to test one. The Cheat Sheet Series gives implementation guidance. [[OWASP-SAMM]] measures the organization that produces the applications. See [[OWASP-Cheat-Sheet-Series]].

### The structure of SAMM

SAMM organizes practices under business functions. The current model defines five functions:

1. Governance.
2. Design.
3. Implementation.
4. Verification.
5. Operations.

Under each function are practices, and under each practice are activities. A practice has a maturity level from 0 to 3. Level 0 means no activity. Level 1 means initial or ad hoc practice. Level 2 means managed and measured practice. Level 3 means optimized practice with continuous improvement.

The table below summarizes the functions.

| Business function | Focus | Example concern |
|---|---|---|
| Governance | Strategy, policy, compliance, training | Is security owned and funded |
| Design | Threat modeling, architecture, requirements | Are risks found before code |
| Implementation | Secure coding, building, deployment | Are controls built correctly |
| Verification | Testing, review, assurance | Are controls proven to work |
| Operations | Incident handling, environment, configuration | Is security maintained in production |

## Technical internals

### How a SAMM assessment works

An assessment collects evidence about each activity. Evidence may include documents, tool configurations, reports, and interviews. A trained assessor scores each activity, which produces a practice score, which rolls up to a function score. The result is a maturity profile, often shown as a radar chart.

The diagram below shows the assessment flow.

```mermaid
flowchart TD
  Scope["Define assessment scope"] --> Collect["Collect evidence"]
  Collect --> Score["Score activities 0 to 3"]
  Score --> Practice["Aggregate to practices"]
  Practice --> Function["Aggregate to functions"]
  Function --> Profile["Maturity profile"]
  Profile --> Gap["Identify gaps"]
  Gap --> Roadmap["Build improvement roadmap"]
  Roadmap --> Reassess["Reassess after time"]
```

Scope matters. An assessment may cover one team, one product line, or the whole organization. Comparing results is only meaningful when scopes are comparable. Record the scope and the assessor.

### Activities inside practices

Each practice contains specific activities. Examples include:

- Governance: create a security policy, assign ownership, manage education and guidance.
- Design: perform threat modeling, define secure architecture, set security requirements.
- Implementation: build secure code, manage dependencies, harden deployment.
- Verification: perform security testing, review code, manage assurance evidence.
- Operations: handle incidents, manage configuration, monitor environments.

Scoring is evidence-based. A policy document alone does not prove practice. A team must show that the policy is used. A threat model template with no completed models scores low. This focus on evidence prevents SAMM from becoming a paperwork exercise.

### Choosing target levels

Not every function needs level 3. Targets depend on risk, regulation, and business context. A small startup may aim for level 1 in several practices first. A regulated enterprise may need level 2 or 3 in governance and verification. Set targets that are ambitious but achievable. A roadmap with too many goals is rarely completed.

### Roadmap construction

A roadmap orders improvements by business value and effort. Quick wins build momentum. High-risk gaps should not wait simply because they are hard. Each roadmap item names a target practice, a target level, an owner, a measure, and a time frame. Review progress regularly and reassess on a schedule.

## Security analysis

### Strengths of SAMM

SAMM is flexible and technology-neutral. It applies to small teams and large organizations. It is openly licensed. It emphasizes evidence and continuous improvement. It connects security activities to business functions, which helps communication with management.

### Limitations

1. SAMM does not test applications. Use ASVS and WSTG for that.
2. Scoring requires judgment. Two assessors may differ without clear evidence.
3. A high score does not prove that a specific application is secure.
4. The model evolves; record the version used.
5. Improvement takes time. SAMM is a program tool, not a quick fix.

> [!warning]+ Avoid this mistake
>
> Do not treat a SAMM score as a security certification or as proof that an application is safe. It describes process maturity. Pair it with application-level verification.

### Measuring improvement

Track practice scores over time. Look for movement in the practices tied to your highest risks. If verification stays low while implementation rises, code may be written faster than it is checked. If governance stays low, security work may lack ownership. Use the profile to find imbalances.

## Practical implementation

### A local assessment worksheet

```python
# Illustrative SAMM-style worksheet for a local exercise.
PRACTICES = {
    "governance": {"policy": 1, "ownership": 2, "training": 0},
    "design": {"threat_modeling": 0, "requirements": 1},
    "verification": {"security_testing": 2, "code_review": 1},
}

def average(values):
    return round(sum(values) / len(values), 2)

for function, activities in PRACTICES.items():
    print(function, average(activities.values()))
```

Explain the code. The dictionary holds illustrative activity scores from 0 to 3. The `average` function computes a simple practice score. Output is one line per function. Dependencies are Python 3.11 standard library. Security implication: a simple score makes gaps visible, but the values must come from evidence. A common error is entering optimistic scores without proof. Verify by replacing dummy values with evidence-backed scores in a real assessment.

### An evidence checklist

```text
Practice: Verification / Security Testing
Target level: 2
Evidence to collect:
  - Test plan with scope and selected cases
  - Tool configuration for the local scanner
  - Sample findings with request and response evidence
  - Retest results after fixes
Measure: Percentage of high-risk cases executed per release
Owner: named test lead
Time frame: next two release cycles
```

Explain the checklist. It names a target, the evidence required, a measure, an owner, and a time frame. This converts a maturity goal into work. Prerequisites are an authorized lab and a test lead. Expected output is a completed evidence pack. Security implication: measurable goals are achievable goals. A common error is setting a target with no owner. Verify that each item has an owner and a measure.

### Linking SAMM to ASVS and WSTG

```text
SAMM practice: Verification / Security Testing
ASVS use: define the requirements that must be verified
WSTG use: select the test cases that produce the evidence
Cheat Sheet use: guide remediation of findings
Top 10 use: prioritize which findings matter most
```

Explain the linkage. SAMM provides the program context. The other projects provide the technical detail. This prevents the frameworks from being used in isolation. Prerequisites are an agreed scope and version records. Security implication: integrated frameworks reduce gaps between policy and practice. A common error is recording a maturity score without technical evidence. Verify that each roadmap item cites the relevant ASVS or WSTG identifiers.

## Advanced topics

### SAMM and compliance

Regulators and customers often ask for evidence of a security program. SAMM can provide a structured response. Map regulatory duties to SAMM practices and show evidence. Avoid claiming that a maturity score equals compliance; the two are different questions. Use SAMM as the management layer over technical verification.

### Building a security champion network

A common implementation activity is to designate security champions inside product teams. Champions help apply guidance, review designs, and connect teams to the central security group. SAMM can measure whether this activity is formal and effective. Success depends on clear expectations and time allocation.

### Continuous improvement

Mature programs reassess on a schedule and after major incidents. They compare scores, review measures, and adjust roadmaps. They also watch for drift, where a practice decays after staff changes. Documentation and automation help preserve gains.

### Relationship to other categories

SAMM supports every Top 10 category at the program level. It is especially relevant to [[A03-2025-Software-Supply-Chain-Failures]] because supply chain defense requires build, governance, and operations practices rather than a single code fix. It also supports [[A06-2025-Insecure-Design]] through threat modeling and requirements.

## Summary

OWASP SAMM is a maturity model with five business functions and practices scored from 0 to 3. Use it to assess processes, build a roadmap, and track improvement. Record scope, version, and evidence. Pair it with ASVS for requirements, WSTG for tests, cheat sheets for implementation, and the Top 10 for prioritization.


## Review questions with worked answers

Question one. What does SAMM measure? The maturity of an organisation's software security processes.

Question two. How many business functions does the current model define? Five: Governance, Design, Implementation, Verification, and Operations.

Question three. What do the maturity levels mean? Zero is no activity. One is initial. Two is managed and measured. Three is optimised with continuous improvement.

Question four. Why is evidence required for scoring? To prevent a score based only on documents that describe intent. A practice must be used.

Question five. Is a SAMM score a certification? No. It describes process maturity. It does not prove a specific application is secure.

Question six. Which project verifies application requirements? ASVS. SAMM governs the program that produces applications.

## Extended scenario: running a first assessment

A team new to SAMM starts with one product line. Collect evidence for each practice. Look for policies, threat models, code review records, test reports, incident procedures, and configuration baselines. Score each activity from zero to three. Aggregate to practices and functions. Show the result as a profile.

Identify the largest gaps relative to the organisation's risk. Do not try to fix everything at once. Choose a few improvements with clear owners and measures. A roadmap with too many goals rarely completes. Reassess after a fixed period and compare scores.

```python
# Illustrative SAMM scoring helper for a local lab.
PRACTICES = {
    "governance": {"policy": 1, "ownership": 2, "training": 0},
    "design": {"threat_modeling": 1, "requirements": 2},
    "verification": {"testing": 2, "review": 1},
}

def score(values):
    return round(sum(values) / len(values), 2)

for name, acts in PRACTICES.items():
    print(name, score(list(acts.values())))
```

Explain the code. The helper averages activity scores for each function. Dependencies are Python 3.11. Expected output is one average per function. Security implication: a simple score reveals imbalances. A common error is entering scores without evidence. Verify with evidence-backed values in a real assessment.

## Extended scenario: building the roadmap

A profile shows strong implementation but weak verification. Code is written carefully but not tested systematically. The roadmap should improve verification first. Add a test plan, adopt WSTG cases, and require evidence before release. Assign an owner and a measure such as percentage of high-risk cases executed per release.

A different profile shows strong verification but weak design. Tests find flaws late. Add threat modeling and security requirements to the design phase. Track the number of designs reviewed before implementation. Each roadmap item should name a target practice, a target level, an owner, a measure, and a date.

## Extended scenario: security champions

A common implementation activity is a security champion in each product team. Champions help apply guidance, review designs, and connect teams to the central security group. Define the role and allocate time. Measure whether the activity actually happens. A champion with no time allocation is a label, not a practice.

## Extended scenario: linking technical work to the program

Use SAMM to make technical work repeatable. Supply chain defense needs governance, build practices, verification, and operations. It is not only a dependency scanner. Insecure design needs threat modeling in the design function. Logging needs operations and verification. The maturity model connects these activities to business functions so management can resource them.

## Extended scenario: reassessment and drift

Practices decay when staff change or tools are removed. Schedule reassessment and check after major incidents. Compare scores over time. Investigate a drop. Keep evidence current so the profile reflects reality rather than history.

## Final notes

SAMM is a program framework with five functions and levels from zero to three. Assess with evidence, choose realistic targets, build a roadmap with owners and measures, and reassess on a schedule. Pair it with ASVS, WSTG, cheat sheets, and the Top 10 for technical depth.


## Extended questions and practical notes

Question seven. What is a practice in SAMM? A security activity under a business function, such as threat modeling under Design.

Question eight. What evidence supports a score? Documents, configurations, reports, records of reviews, and interviews showing that the activity is actually used.

Question nine. Why is a roadmap needed? Because an assessment produces gaps but no plan. The roadmap turns gaps into owned work.

Question ten. How often should reassessment happen? On a schedule and after major incidents or organisational changes.

## Extended scenario: a first roadmap

An assessment shows low scores in Governance and Design. The team chooses three improvements. First, name a security owner for each product. Second, create a threat modeling practice for new features. Third, add security requirements to the design template. Each item has an owner, a measure, and a date.

After two quarters the team reassesses. Governance has improved because owners exist and meet. Design has improved because new features have models. Verification still lags. The next roadmap addresses testing. This incremental approach works better than a large transformation program.

## Extended scenario: evidence quality

A team claims a threat modeling practice because a template exists. The assessor finds no completed models. The score stays low. A completed model for a recent feature would have been evidence. A template is only evidence of intent. This focus on use prevents a paperwork exercise.

## Extended scenario: measuring value

A mature program tracks measures rather than only scores. Percentage of features with a threat model. Percentage of high-risk test cases executed per release. Time to remediate critical findings. These measures show whether the practice is effective. Scores show maturity; measures show outcomes.

## Extended scenario: regulatory conversation

A regulator asks how the organisation manages software security. SAMM provides a structured answer with functions, practices, and evidence. Avoid claiming that a maturity score equals compliance. Map regulatory duties to practices and show the evidence. Use SAMM as the management layer over technical verification.

## Extended scenario: security champions in detail

A champion network works when champions have time, training, and a clear role. They help apply guidance, review designs, and connect teams to the central group. Measure whether they actually perform these activities. A champion with no allocated time is a label.

## Extended scenario: sustaining improvement

Practices decay when staff change or tools are removed. Keep documentation current, automate checks, and reassess on a schedule. After an incident, compare what the model said with what happened. Update the roadmap to reflect the gap. This is continuous improvement in practice.

## Final notes (continued)

SAMM measures process maturity across five functions with levels from zero to three. Assess with evidence, build a focused roadmap, measure outcomes, and reassess. Pair it with ASVS, WSTG, cheat sheets, and the Top 10 to connect program maturity to technical results.


## Final verification note

SAMM measures processes, not applications. Five business functions, levels from zero to three, evidence-based scoring, a focused roadmap, and reassessment make up the method. Pair it with ASVS for application evidence and WSTG for tests. A high maturity score does not prove a specific application is secure.

This is the last of the five OWASP resource notes. The Top 10 sets priorities, ASVS defines requirements, WSTG defines tests, cheat sheets guide implementation, and SAMM improves the program that does the work. Cite the OWASP project page and record the access date.


## Final note on program maturity

SAMM measures the ability of an organisation to build secure software repeatedly. Five business functions hold practices, each scored from zero to three based on evidence. An assessment produces a profile. A roadmap turns gaps into owned work with measures and dates. Reassessment on a schedule tracks improvement and catches drift.

A high maturity score does not prove a specific application is secure. Use ASVS for application evidence and WSTG for tests. Map regulatory duties to practices and show evidence rather than claiming equivalence. Cite the OWASP SAMM project page, ASVS, WSTG, and NIST SP 800-218, and record the access date for each. This is the final resource note in the OWASP chapter.


## Closing paragraph

SAMM turns security from a series of heroics into a repeatable program. Assess with evidence, choose a few realistic improvements, assign owners and measures, and reassess on a schedule. Do not confuse a maturity score with application security. Use ASVS and WSTG for that. The five OWASP resources in this chapter now form a complete map: the Top 10 for priority, ASVS for requirements, WSTG for tests, cheat sheets for implementation, and SAMM for the program that ties them together. Record the access date for each source.

## References

- [OWASP SAMM](https://owasp.org/www-project-samm/) — OWASP. Accessed 2026-11-26.
- [OWASP SAMM documentation](https://owasp.org/www-project-samm/#documentation) — OWASP. Accessed 2026-11-26.
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-26.
- [OWASP WSTG](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10:2025](https://owasp.org/Top10/2025/) — OWASP. 2025. Accessed 2026-11-26.
- [NIST SP 800-218 Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final) — NIST. 2022. Accessed 2026-11-26.
- [BSI Building Security In Maturity Model](https://www.bsimm.com/) — BSI. Accessed 2026-11-26.
