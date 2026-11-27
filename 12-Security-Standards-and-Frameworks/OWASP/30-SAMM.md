---
title: OWASP Software Assurance Maturity Model (SAMM)
module: Security Standards and Frameworks
category: API Security and Projects
difficulty: Intermediate
tags:
  - owasp
  - samm
  - maturity-model
  - process-improvement
  - secure-development
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/www-project-samm/
  - https://owasp.samm.dev/
---

# OWASP Software Assurance Maturity Model (SAMM)

> [!info]+ Key idea
>
> SAMM measures how well an organization performs software security, then helps it improve step by step. It is a maturity model for processes, not a checklist for a single application.

## Introduction

The OWASP Software Assurance Maturity Model (SAMM) is an open framework that helps an organization analyze and improve its software security posture. The official project page describes SAMM as an effective and measurable way for all types of organizations to analyze and improve their software security posture. It supports the complete software lifecycle and is technology and process agnostic.

The problem SAMM solves is different from the problem solved by [[27-ASVS]]. ASVS asks whether a particular application meets requirements. SAMM asks whether the organization has the ability to build and verify secure applications repeatedly. A team can pass an ASVS assessment once through heroic effort. SAMM asks what happens on the next release, with the next team, and under the next deadline.

> [!note]+ Two kinds of measurement
>
> ASVS measures an artefact. SAMM measures a capability. Both are useful. A mature organization with weak requirements will still produce weak software. A team with excellent requirements but no process will apply them inconsistently.

## Purpose and Intended Uses

The official SAMM project page lists four things the model helps an organization do.

1. Evaluate existing software security practices. This produces a baseline.
2. Build a balanced software security assurance program in well-defined iterations. This produces a roadmap.
3. Demonstrate concrete improvements to the program. This produces evidence of progress.
4. Define and measure security-related activities throughout the organization. This produces management visibility.

These uses explain why SAMM is structured around practices and maturity levels rather than application features. The unit of analysis is an organizational activity, such as security testing or incident management. The model asks how that activity is performed today and what a better version looks like.

SAMM is risk-driven in nature. The official description says there is no single recipe that works for all organizations. A small product company and a large bank should not aim for the same programme. They face different risks, have different budgets, and need different paths.

## Version Status

The official OWASP project page lists version 2.2.0 as the latest version of SAMM. It also points to the SAMM website and to version 2 of the model as the current framework. The page identifies SAMM as a flagship project in the Standards category, with documentation in Markdown, HTML, and JavaScript and a Creative Commons Attribution Share-Alike licence.

> [!important]+ Verify before formal use
>
> Version numbers and model documentation can change. Confirm the current version at the official project page before starting a formal assessment. Record the version in your assessment report, just as you would record an [[27-ASVS]] version.

## Architecture and Structure

SAMM is organized around business functions. Each business function contains practices. Each practice contains activities, and the activities have defined objectives at increasing maturity levels.

### Business Functions

The model groups related practices into four business functions.

| Business function | Focus | Representative practices |
|---|---|---|
| Governance | Direction, policy, and oversight | Strategy and metrics, policy and compliance, education and guidance |
| Construction | Activities that build secure software | Threat assessment, security requirements, secure design, secure coding, security testing |
| Verification | Activities that check software before release | Design review, code review, security testing, vulnerability management |
| Operations | Activities that protect software in use | Incident management, environment and configuration management, operational practices |

The table gives representative examples, not a complete normative list. Consult the official SAMM v2 model for the exact practice names and definitions for the version you use.

The four functions follow the natural flow of software work. Governance sets direction. Construction builds. Verification checks. Operations runs. This structure is why SAMM is easy to explain to non-specialists: a manager can understand which part of the lifecycle a practice belongs to.

### Practices and Activities

A practice is a coherent security activity, such as security testing or threat assessment. A practice is achieved through activities. An activity is a concrete behaviour that an organization can perform. For example, a security testing practice may include activities such as defining test cases, running tests in a pipeline, and tracking defects to closure.

SAMM defines more than one activity per practice at each maturity level. This is important. A practice is not "done" when one activity exists. Higher maturity requires breadth and consistency, not just a single heroic project.

### Maturity Levels

SAMM uses progressive maturity levels. The exact labels are defined in the official model. The underlying idea is straightforward:

- At the starting point, the activity is absent or accidental. Nobody is responsible and there is no repeatable approach.
- At an early level, the activity is performed in some places, often by individuals who care about it. Results vary by team.
- At a middle level, the activity is standardized across the organization, measured, and taught.
- At a higher level, the activity is optimized using data and feedback, and it adapts to changing risk.

> [!warning]+ Higher is not always better
>
> A maturity level describes capability, not business value. A small company does not need maximum maturity in every practice. Choose target levels based on risk and cost. Over-engineering a low-risk practice wastes effort that another practice needs.

```mermaid
flowchart TD
  A["Choose SAMM version"] --> B["Assess current practices"]
  B --> C["Score activities by level"]
  C --> D["Identify gaps against target"]
  D --> E["Build a timeboxed roadmap"]
  E --> F["Perform improvement iterations"]
  F --> G["Reassess and record progress"]
  G --> D
```

The diagram shows the SAMM improvement cycle. Assessment produces a current state. Target levels produce a gap view. A timeboxed roadmap turns gaps into work. After each iteration, the organization reassesses. The loop is deliberate: maturity improvement is a sequence of small steps, not a single project.

## Assessment Workflow

A SAMM assessment is a structured conversation backed by evidence. The following steps describe a practical approach.

1. Define the scope. Decide which part of the organization is assessed. A whole company, a business unit, and a single product team produce very different results.
2. Select the version and record it.
3. Collect evidence. Interviews, documents, repository configuration, pipeline definitions, and defect records are all useful.
4. Score each activity. Base the score on observed evidence, not on what people say they intend to do.
5. Derive practice and business function scores according to the official model.
6. Set target levels based on risk, regulatory needs, and customer expectations.
7. Build a roadmap with a small number of timeboxed iterations.
8. Reassess after each iteration and publish the change.

> [!tip]+ Evidence beats opinion
>
> If a team says "we do code review", ask to see a recent review, the review checklist, and a defect that was fixed because of it. A claim without evidence is a plan, not a capability.

## Interpreting Scores

A maturity score is a summary, and summaries can mislead. Three rules help keep interpretation honest.

First, compare like with like. An assessment of one team cannot be compared with an assessment of a whole business unit. Scope changes the result.

Second, look at distribution. An organization with strong Verification and weak Construction is good at finding defects but poor at preventing them. That pattern usually costs more than a uniform moderate score, because defects found late are expensive to fix.

Third, connect scores to outcomes. If security testing maturity rises but defects in production do not fall, something is wrong with the assessment or the implementation. Use metrics such as escape rate, time to remediate, and test coverage to check whether maturity improvements translate into results.

## Practical Use: Scoring a Synthetic Assessment

The following Python script reads a synthetic JSON file of activity scores and prints an average for each business function. It demonstrates the mechanics of scoring without reproducing the official SAMM calculation.

Purpose: compute a simple average maturity score per business function from local data.
Prerequisites: Python 3.9 or later. Dependencies: standard library only. Installation: none.
Security considerations: the script reads a local file and prints numbers. It contains no credentials and sends no network requests.

```json
{
  "version": "2.2.0",
  "scope": "fictional product team",
  "activities": [
    {"function": "Governance", "activity": "strategy-and-metrics", "level": 2},
    {"function": "Governance", "activity": "education", "level": 1},
    {"function": "Construction", "activity": "threat-assessment", "level": 1},
    {"function": "Construction", "activity": "secure-coding", "level": 2},
    {"function": "Verification", "activity": "code-review", "level": 2},
    {"function": "Verification", "activity": "security-testing", "level": 1},
    {"function": "Operations", "activity": "incident-management", "level": 1}
  ]
}
```

The JSON uses synthetic data and fictional scope. Levels are illustrative integers, not official SAMM labels.

```python
import json
from collections import defaultdict
from pathlib import Path

def average_by_function(path: Path) -> dict:
    scores = defaultdict(list)
    data = json.loads(path.read_text(encoding="utf-8"))
    for entry in data.get("activities", []):
        level = entry.get("level")
        if isinstance(level, int) and 0 <= level <= 3:
            scores[entry.get("function", "unknown")].append(level)
    return {name: sum(values) / len(values) for name, values in scores.items()}

if __name__ == "__main__":
    for function, average in sorted(average_by_function(Path("samm-assessment.json")).items()):
        print(f"{function}: {average:.2f}")
```

Explanation: the script loads the JSON, groups levels by business function, ignores invalid values, and calculates an arithmetic mean. The range check accepts values from 0 to 3 as a simple guard. A real SAMM assessment must use the official scoring rules from the model, not this simplified average.

Expected output format: lines such as `Governance: 1.50`. This note does not print calculated results, because the outcome depends on the file you supply. Error handling: invalid JSON raises `json.JSONDecodeError`; a missing file raises `FileNotFoundError`. Limitations: the script does not implement official weighting, does not validate practice names, and does not store evidence. Code status: NOT_TESTED in this environment.

Testing method: create the JSON above, run the script, and check that four business functions appear with averages between 0 and 3. Then add an invalid level and confirm that it is ignored.

## Building a Roadmap

A roadmap converts a gap into work. Keep it short. A long roadmap is a wish list, not a plan.

| Iteration | Target practice | Concrete change | Evidence of completion |
|---|---|---|---|
| 1 | Secure coding | Publish coding standards and run a training session | Standards file and attendance record |
| 2 | Code review | Add a security checklist to pull request reviews | Checklist and sample reviews |
| 3 | Security testing | Add a local scanner job to the pipeline | Pipeline definition and report artifact |
| 4 | Vulnerability management | Define remediation targets by severity | Defect board with ageing data |

Each row has a single change and a single form of evidence. This makes the roadmap easy to verify. Notice that the first iteration is education, not tooling. A tool without skilled people produces reports that nobody acts on.

> [!note]+ Link roadmap items to requirements
>
> When a roadmap item produces a control, link it to the relevant [[27-ASVS]] requirement and the [[28-WSTG]] test that verifies it. This keeps the process model connected to the artefact model.

## Integration with Other OWASP Projects

SAMM is the process layer of the OWASP ecosystem. [[02-Secure-Development-Lifecycle]] describes the lifecycle activities. SAMM measures how well an organization performs them. [[27-ASVS]] supplies the requirements that Construction and Verification activities aim to satisfy. [[28-WSTG]] supplies the tests used during Verification. [[29-Cheat-Sheet-Series]] supplies implementation guidance for Secure Coding. [[31-Dependency-Check]] and [[32-ZAP]] automate checks that support Security Testing.

```mermaid
flowchart LR
  A["SAMM target level"] --> B["Security requirements"]
  B --> C["ASVS requirements"]
  C --> D["Cheat Sheet implementation"]
  D --> E["WSTG verification"]
  E --> F["Evidence for SAMM reassessment"]
```

The diagram shows the closed loop. SAMM sets a capability target. The target produces concrete requirements and work. Verification produces evidence, which feeds the next SAMM assessment. Without the evidence step, SAMM scores become self-reported opinions.

## Limitations and Common Mistakes

SAMM is a model, and models simplify reality.

- SAMM does not certify organizations. There is no official SAMM certificate issued by OWASP.
- Scoring involves judgement. Two assessors can score the same activity differently. Resolve this with evidence and written reasoning.
- The model does not tell you which risks to prioritize. Risk decisions remain with the organization.
- A high maturity score does not guarantee secure software. It describes capability, not outcomes.
- Assessment can become a paperwork exercise. Keep interviews short and grounded in real artefacts.

Common mistakes include assessing too large a scope, setting every target to the maximum level, copying another organization's roadmap, measuring intent instead of evidence, and never reassessing after changes.

## Verification and Review

A SAMM assessment is credible when three conditions hold.

1. Scope and version are stated explicitly.
2. Each score has a short evidence reference.
3. Targets are justified by risk rather than by fashion.

Review the assessment with the people who do the work. They can point out where the evidence is misleading. This is not a negotiation over scores; it is a check on facts.

## Governance in Detail

Governance answers the question of direction. Without it, security work depends on the enthusiasm of individuals. The representative practices in this function have distinct purposes.

Strategy and metrics define what the organization is trying to achieve and how it will know whether progress is happening. A strategy that says "improve security" is not useful. A strategy that says "reduce the number of high-severity vulnerabilities older than thirty days by half this year" gives a target that can be measured. Metrics should be attached to decisions. If nobody will change behaviour because of a number, do not collect it.

Policy and compliance turn strategy into rules that people can follow. A policy states what is required, who is responsible, and what happens when the rule is not met. A policy that nobody can read is not a control. Keep policies short and link them to concrete standards and procedures.

Education and guidance ensure that people have the skills to follow the rules. Training is not a one-time event. New hires need an introduction, and existing staff need refreshers when technology or guidance changes. Measure whether training changes behaviour, not only whether people attended.

A common failure in Governance is to write policy without providing guidance. The policy says "use strong cryptography"; developers have no idea which library or algorithm to choose. The [[29-Cheat-Sheet-Series]] exists to fill exactly this gap.

## Construction, Verification, and Operations in Detail

Construction covers the activities that create secure software. Threat assessment identifies what can go wrong before code is written. Security requirements record what must be true. Secure design turns requirements into an architecture that can satisfy them. Secure coding implements the design safely. Security testing finds mistakes before release. These practices map naturally onto [[03-Threat-Modeling-with-OWASP]], [[27-ASVS]], and [[29-Cheat-Sheet-Series]].

A useful test of Construction maturity is to ask where requirements come from. In a low-maturity team, requirements appear after a penetration test. In a higher-maturity team, requirements exist before implementation and are tracked like functional stories. The difference shows up in defect cost: a requirement caught before coding is much cheaper than a vulnerability found after release.

Verification covers the activities that check the result. Design review checks architecture decisions. Code review checks implementation. Security testing exercises the running application. Vulnerability management handles findings from all sources and tracks them to closure. [[28-WSTG]] supplies test procedures; [[32-ZAP]] and [[31-Dependency-Check]] automate part of the work.

A useful test of Verification maturity is to ask what happens to findings. In a low-maturity team, findings sit in a document. In a higher-maturity team, each finding has an owner, a due date based on severity, and a retest step. Without closure tracking, finding more bugs produces no improvement.

Operations covers the activities that keep software safe after release. Incident management prepares for and handles security events. Environment and configuration management keeps production settings correct over time. These practices connect to the compliance and operations work in other modules; use path text for cross-domain references such as `Security-Compliance/35-Continuous-Monitoring.md`.

A useful test of Operations maturity is to ask whether a recent incident produced a written lesson that changed a control. If the same incident type repeats, the learning loop is broken.

## Metrics That Support SAMM

Metrics make maturity visible. Choose a small set that maps to decisions.

| Metric | Question it answers | Decision it supports |
|---|---|---|
| Escape rate | How many security defects reach production? | Whether Verification needs investment |
| Mean time to remediate | How fast are findings fixed? | Whether remediation targets are realistic |
| Coverage of security tests | Which controls have automated tests? | Where to add the next test |
| Reassessment delta | Did a SAMM score change after an iteration? | Whether the roadmap worked |
| Training completion and application | Do people use what they learned? | Whether education needs redesign |

Avoid counting activity for its own sake. The number of training hours is not useful. The number of security defects caught by developers before release is useful. Measure outcomes where you can, and treat activity counts as secondary.

> [!important]+ Metrics can be gamed
>
> Any metric that affects rewards will be optimized. If you reward the number of closed findings, teams may close easy findings and ignore hard ones. Pair each metric with a qualitative review and rotate the metrics you emphasize.

## Example Assessment Record

A short record per activity makes reassessment possible. The following YAML uses synthetic data.

```yaml
assessment:
  version: "2.2.0"
  scope: "fictional checkout team"
  assessed_on: "2026-11-27"
  activities:
    - id: "verification.code-review"
      observed_level: 2
      evidence: "pull-request checklist and three sampled reviews"
      gap: "no security-specific checklist for authorization changes"
      target_level: 3
    - id: "construction.threat-assessment"
      observed_level: 1
      evidence: "one workshop document from last year"
      gap: "not repeated for new features"
      target_level: 2
```

Explanation: each entry states an observed level, the evidence used, the specific gap, and a target level. The evidence field is what makes the score defensible. The gap field turns a number into an action. This record is a template; the activity identifiers are synthetic and must be replaced with official model identifiers.

Expected output: this file is input for review, not a program that prints results. Limitations: the record does not capture interviews or dissenting opinions. Add a notes field if your assessment needs them. Code status: NOT_TESTED.

## Working with Regulated Environments

Organizations in regulated sectors often ask how SAMM relates to formal compliance. The honest answer is that SAMM is not a compliance scheme. It does not map cleanly to a payment standard or a certification audit, and it does not produce an attestation. What it does provide is a way to organize the engineering work that compliance reports eventually describe.

Use SAMM internally to plan and improve. Use the relevant external standard to define what you must prove. Keep the two records separate but link them. For example, a SAMM practice for security testing may support several external requirements at once. A single external requirement may need activities from several SAMM practices. Claiming a one-to-one mapping would be false equivalence.

This separation also protects the maturity model. If SAMM scores become tied to compliance rewards, teams start optimizing scores instead of software. Keep the assessment focused on real capability and evidence.

## Starting a SAMM Program

A first assessment should cover a small scope. Choose one product team and one release. Explain to participants that the goal is improvement, not blame. If people believe the score will be used to punish them, they will hide evidence and the result will be worthless.

Collect evidence before the interview. Repository settings, pipeline definitions, templates, and defect records are more reliable than memory. Ask for a recent example of each activity. A policy that exists but has never been applied is not the same as a practice that people follow.

After the assessment, publish three things: the current state, the target state, and the first two roadmap items. Do not publish a long list of every gap. A short list gets worked on; a long list gets archived.

## Summary

SAMM turns software security from a collection of good intentions into a measurable capability. Its value lies in the improvement cycle: assess with evidence, choose risk-based targets, improve in small iterations, and reassess.

## References

- [OWASP SAMM Project](https://owasp.org/www-project-samm/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP SAMM Website](https://owasp.samm.dev/) — OWASP. Accessed 2026-11-27.
- [OWASP SAMM GitHub Repository](https://github.com/OWASP/samm) — OWASP. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-27.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — OWASP. Accessed 2026-11-27.
- [OWASP Secure Development Lifecycle Project](https://owasp.org/www-project-secure-development-lifecycle/) — OWASP. Accessed 2026-11-27.
