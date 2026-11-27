---
title: Threat Modeling with OWASP
module: Security Standards and Frameworks
category: OWASP
difficulty: Intermediate
tags:
  - owasp
  - threat-modeling
  - stride
  - design
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/www-project-threat-dragon/
  - https://threatmodelingmanifesto.org/
  - https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html
---

# Threat Modeling with OWASP

> [!info]+ Key idea
>
> Threat modeling is a structured way to ask what can go wrong before code is written. It maps data flows, finds trust boundaries, and produces a list of threats that become security requirements and tests.

## Introduction

A design review that asks "is this secure?" usually produces a vague answer. Threat modeling replaces that vague question with specific ones. Where does data enter the system? Who is allowed to see it? What happens if an attacker controls this input? Which component makes the decision? How would we know if the control failed?

Threat modeling is a pre-code activity. OWASP calls for it in secure design, and the 2025 edition of the Top 10 treats weak design as a root cause in A06 Insecure Design. A threat model is not a document that sits on a shelf. It is a living artifact that changes when data flows or authorization rules change.

This note explains the core concepts, common methods, a step-by-step procedure, and a worked local example. It connects to [[02-Secure-Development-Lifecycle|the secure development lifecycle]] and [[34-Threat-Dragon-and-MASVS|Threat Dragon]].

## Origins and Evolution

Threat modeling entered software practice in the 1990s. Early work focused on security requirements and attacker goals. Microsoft formalized STRIDE in the early 2000s and paired it with data flow diagrams. That combination made the technique teachable to ordinary development teams. Since then, methods have multiplied. LINDDUN added privacy. PASTA added business context. Attack trees added structured reasoning about multi-step attacks.

The 2021 edition of the OWASP Top 10 introduced Insecure Design as a category. That change gave threat modeling a direct place in the most widely read application security document. The 2025 edition kept the category and OWASP's guidance calls for more use of threat modeling, secure design patterns, and reference architectures. The trend is clear: the industry accepted that implementation testing alone cannot catch design flaws.

Threat modeling also appears in process standards. OWASP SAMM includes a Threat Assessment practice. NIST Special Publication 800-218, the Secure Software Development Framework, includes practices for defining and reviewing security requirements. This alignment means a team can satisfy several frameworks with one well-run modeling program if it keeps good evidence.

## Core Concepts

Four terms appear in every threat model.

- An asset is something worth protecting. It may be data, a credential, a service, or a business function.
- A trust boundary is a point where data passes between components with different privilege levels. A browser crossing into a server is a trust boundary. An application crossing into a database is another.
- A threat is a possible event that harms an asset. A threat is not the same as a vulnerability. A threat can exist even when no weakness exists.
- A control is a safeguard that prevents, detects, or responds to a threat.

Threat modeling also distinguishes a threat actor from a threat. An actor is who or what causes the event. Actors include external attackers, malicious insiders, misconfigured services, and accidental errors. A useful model names actors because their capabilities differ. An external attacker controls requests but not server memory. An insider may have valid credentials.

> [!note]+ Threat versus risk
>
> A threat is a possible cause of harm. Risk combines the likelihood of that threat with the size of its impact. A threat with low likelihood and low impact may be accepted. A threat with high impact usually needs a control even when likelihood is low.

## What Threat Modeling Is Not

Threat modeling is not a vulnerability scan. A scanner finds implementation defects in running code. Threat modeling finds missing controls in a design. It is also not a compliance exercise with a fixed checklist. A checklist can support the work, but the value comes from reasoning about a specific system.

Threat modeling is not a one-time event. A new endpoint, a new data field, or a new integration can create a new data flow. When that happens, the model must be updated. Teams that treat the model as a release artifact miss this.

## Common Methods

Several methods exist. Each provides a different lens. A team can use one or combine them.

### STRIDE

STRIDE is a mnemonic from Microsoft. It classifies threats into six types.

- Spoofing means pretending to be another identity. It threatens authenticity.
- Tampering means changing data without authorization. It threatens integrity.
- Repudiation means denying an action that occurred. It threatens accountability.
- Information disclosure means exposing data to unauthorized parties. It threatens confidentiality.
- Denial of service means making a service unavailable. It threatens availability.
- Elevation of privilege means gaining permissions beyond those granted. It threatens authorization.

STRIDE works well when applied to each element of a data flow diagram. For each component and each flow, the team asks whether each of the six threat types applies.

The table below maps each STRIDE letter to the property it attacks and a typical web example. Keeping this table next to the diagram helps new participants contribute.

| Letter | Threat type | Property harmed | Typical web example |
|---|---|---|---|
| S | Spoofing | Authenticity | Stolen session token reused by an attacker |
| T | Tampering | Integrity | Changing a price in a hidden form field |
| R | Repudiation | Accountability | No audit record of an administrative change |
| I | Information disclosure | Confidentiality | Error page reveals a database version |
| D | Denial of service | Availability | Oversized upload fills storage |
| E | Elevation of privilege | Authorization | Normal user calls an admin endpoint |

A useful discipline is to ask all six questions even when the answer seems obvious. Naming a non-threat in writing prevents later disagreement about whether it was considered. It also produces evidence that the team performed the activity.

### LINDDUN

LINDDUN focuses on privacy. The letters stand for Linkability, Identifiability, Non-repudiation, Detectability, Disclosure, Unawareness, and Non-compliance. It is useful when a system processes personal data and privacy obligations matter.

### Attack Trees

An attack tree starts with a goal, such as "read another user's record." The tree breaks that goal into subgoals joined by AND and OR conditions. A leaf is a specific action. Attack trees make complex paths visible and help compare which route is cheapest for an attacker.

### Kill Chains and ATT&CK

A kill chain describes the stages of an attack from reconnaissance to impact. MITRE ATT&CK organizes adversary behavior into tactics and techniques. Those models are covered in `12-Security-Standards-and-Frameworks/MITRE-ATT-CK/`. They help ask which techniques a design would enable.

### PASTA

PASTA stands for Process for Attack Simulation and Threat Analysis. It is a seven-stage, risk-centric method that starts with business objectives. It suits organizations that need to tie technical threats to business impact.

> [!important]+ Method choice
>
> No method is universally best. STRIDE is easy to teach and works for most web systems. LINDDUN adds privacy depth. Attack trees help with complex goals. Pick the simplest method the team will actually repeat.

## Data Flow Diagrams

A data flow diagram (DFD) is the usual input to a threat model. It shows processes, data stores, external entities, and the flows between them. Trust boundaries are drawn around groups of elements.

Consider a local application that lets a user upload a document and later download it. The diagram below shows the essential flows.

```mermaid
flowchart TD
  U["External user browser"] -->|"Upload with token"| P["Web front end"]
  P -->|"Validated metadata"| A["API process"]
  A -->|"Object bytes"| S["Object store"]
  A -->|"Record"| D["Metadata database"]
  A -->|"Scan request"| M["Malware scanner service"]
  EXT["Third-party scan provider"] -->|"Verdict"| M
  LOG["Audit log store"] <--- A
  subgraph Trusted zone
    A
    S
    D
    LOG
  end
```

The external user sits outside the trusted zone. Requests cross into the trusted zone at the web front end. The API process talks to an object store, a database, an audit log, and a malware scanner. The malware scanner receives a verdict from a third-party provider, which is another trust boundary. The diagram deliberately omits internal implementation detail. The goal is to see where trust changes, not to list every function.

A reader should note two risky flows. User bytes reach the object store. A third party supplies a verdict that the application trusts. Both flows need controls. The first needs type checks and storage outside the web root. The second needs authenticity checks and a safe failure mode.

DFDs use a small notation. A rectangle represents an external entity, such as a user or a third-party service. A circle or rounded box represents a process that transforms data. A cylinder or open rectangle represents a data store. An arrow represents a data flow. A dashed line or enclosing box marks a trust boundary. Labels should name the data, not just the protocol. "Uploaded bytes and filename" is better than "HTTP". Good labels let a reviewer see where sensitive data travels.

Teams often make two diagram mistakes. The first is confusion between a process and a data store. A queue is a store, not a process. The second is showing only happy paths. Error flows, retry flows, and administrative flows are where threats often hide. Add them to the diagram even if they are drawn with a different line style.

## Privacy Threats

STRIDE does not cover privacy concerns well. A system can satisfy all six STRIDE categories and still process personal data badly. LINDDUN fills that gap. It asks whether individuals can be linked across datasets, identified from outputs, tracked through detectability, or affected by non-compliance. For a local application with synthetic data, these questions are still useful practice.

A privacy threat register looks like a security register but records data subjects and purposes. For example: "A download log links an object identifier to an account, allowing an administrator to reconstruct a user's reading history." The control might be to store a hashed subject identifier for routine audit events and keep the mapping in a restricted store. This kind of reasoning belongs in design, before the log table is created.

## A Step-by-Step Threat Modeling Procedure

The following procedure works for a small web application and fits inside a design session.

1. Define scope. Name the feature or system to model. State what is in scope and what is out of scope.
2. Identify assets. List the data and functions that need protection. Mark sensitive fields.
3. Draw the data flow diagram. Show external entities, processes, stores, flows, and trust boundaries.
4. Identify threat actors. Name the parties who can interact with each boundary.
5. Apply a method. For STRIDE, walk each flow and ask about all six categories.
6. Record threats. Write each threat as a short statement with an actor, an asset, and a harm.
7. Assess risk. Estimate likelihood and impact. Use simple values such as low, medium, and high.
8. Choose controls. For each threat, decide to mitigate, avoid, transfer, or accept it.
9. Convert to requirements. Write testable security requirements for chosen mitigations.
10. Validate. Check that each high-impact threat has a control and a test.
11. Review periodically. Update the model when flows or rules change.

Step 10 is where many teams stop early. A threat without a test tends to remain unmitigated. Writing the test converts a design concern into an engineering task.

## Risk Scoring Without False Precision

Teams often argue about exact numbers. A simple three-level scale is enough for most sessions. Impact can be low, medium, or high. Likelihood can be low, medium, or high. A matrix maps the pair to a priority.

| Likelihood | Low impact | Medium impact | High impact |
|---|---|---|---|
| Low | Accept or monitor | Monitor | Mitigate |
| Medium | Monitor | Mitigate | Mitigate |
| High | Mitigate | Mitigate | Mitigate urgently |

This table is a decision aid, not a mathematical model. Its value is consistency. Two reviewers using the same scale reach similar priorities.

> [!warning]+ Do not confuse severity with priority
>
> Severity describes harm if a threat occurs. Priority includes likelihood and cost of mitigation. A severe but unlikely threat may rank below a moderate but frequent one.

## Worked Example: Upload Feature

Apply STRIDE to the upload application in the diagram.

Spoofing: an attacker uploads while claiming another user's identity. Control: validate the token and bind the object to the authenticated subject.

Tampering: an attacker changes the metadata record after upload. Control: write metadata through the API only, and enforce ownership on update.

Repudiation: a user denies uploading a malicious file. Control: write an audit event with subject, object identifier, time, and source address.

Information disclosure: another user downloads the file by guessing its identifier. Control: check ownership before serving bytes and use unguessable identifiers.

Denial of service: an attacker uploads very large files until storage fills. Control: enforce size limits, quotas, and rate limits.

Elevation of privilege: an attacker supplies a crafted filename that writes outside the object store. Control: generate storage names server-side and never use client filenames as paths.

Each row becomes a requirement. For example: "The download endpoint returns 403 unless the authenticated subject owns the object record." That requirement maps to [[05-A01-2025-Broken-Access-Control|A01 Broken Access Control]] and to [[17-API1-BOLA|API1 BOLA]].

## A Local Threat Register Script

The following Python script stores a small threat register in JSON and reports unmitigated high-impact threats. It shows how a threat model can become a trackable artifact. It uses only the standard library.

Purpose: read a local threat register and list entries that need a control. Prerequisites: Python 3.8 or newer. Dependencies: none. Installation: none. Code validation: `NOT_TESTED` unless run locally.

```python
import json
from pathlib import Path

REGISTER = Path("threat_register.json")

SAMPLE = [
    {"id": "T1", "stride": "S", "impact": "high", "control": "token validation"},
    {"id": "T2", "stride": "D", "impact": "high", "control": ""},
    {"id": "T3", "stride": "I", "impact": "medium", "control": "owner check"}
]

def load(path):
    if not path.exists():
        path.write_text(json.dumps(SAMPLE, indent=2), encoding="utf-8")
    return json.loads(path.read_text(encoding="utf-8"))

def gaps(records):
    return [r for r in records if r["impact"] == "high" and not r["control"]]

for item in gaps(load(REGISTER)):
    print(f"Missing control: {item['id']} ({item['stride']})")
```

The `load` function creates a synthetic register on first run. The `gaps` function selects high-impact entries with an empty control field. The loop prints each gap. Expected output format is one line per gap with an identifier and STRIDE letter. In the sample, only T2 appears. Error handling is minimal; malformed JSON raises an exception.

Security considerations: the register may describe sensitive design details. Store it in a controlled repository. Do not publish it. Limitations: impact and likelihood are text labels, so the script does not compute numeric risk. Testing method: run the script once to create the file, then edit T2 to add a control and run again. Confirm that no lines print.

## Threat Modeling in Agile and DevOps

A common objection is that threat modeling is too slow for short iterations. The answer is to make it incremental. Instead of modeling an entire product once, model the stories that change a trust boundary.

A simple rule works well. If a story adds a new external input, a new data store, a new role, or a new integration, it needs a model update. If it only changes a label or adds a field to an existing validated structure, a quick review is enough. The team records the decision in the story so it can be audited later.

In continuous delivery, the model lives beside the code. A change to the diagram is part of the same pull request as the code change. Automated checks can verify that every high-impact threat entry has a control field. The local script earlier in this note demonstrates that check. This keeps the model from drifting away from the system.

## Threat Modeling with OWASP Threat Dragon

Threat Dragon is an open-source threat modeling tool. It supports data flow diagrams, STRIDE prompts, and report generation. It runs as a desktop application or a web application. See [[34-Threat-Dragon-and-MASVS|Threat Dragon and MASVS]] for details.

A typical session uses Threat Dragon to draw the diagram, then fills a threat table for each element. The tool stores the model as JSON, which can live in version control beside the code. That gives the model a review history. A pull request that changes a data flow can include the model change.

Threat Dragon does not replace thinking. It provides structure and storage. The quality of the model still depends on the team's questions.

## Facilitating a Session

A productive session has a small group and a fixed agenda. Include a developer, a tester, an architect or designer, and a person familiar with the data. A facilitator keeps time and asks the questions. A scribe records threats directly into the register.

A 90-minute agenda works for one feature.

1. Spend 10 minutes agreeing on scope and assets.
2. Spend 20 minutes drawing or reviewing the data flow diagram.
3. Spend 35 minutes applying STRIDE to each flow and recording threats.
4. Spend 15 minutes assigning impact, likelihood, and proposed controls.
5. Spend 10 minutes converting the highest priorities into requirements and test cases.

The facilitator should watch for two failure modes. The first is a debate about implementation detail. Park it and return to the flow. The second is premature reassurance, where someone says a control already exists without evidence. Ask for the requirement or test that proves it. If none exists, record the gap.

End the session by reading the list of requirements aloud. Everyone should agree on who will implement each one and when. A threat model with no owners produces no change.

## Key Takeaways

The following points are worth keeping after the detail has faded.

First, threat modeling is a root cause, not a single bug. A fix that applies only to the code that produced a finding will not protect the next feature. A fix that changes a policy, a shared component, or a design rule protects every path that uses it.

Second, every decision has a location. The server makes it at a trust boundary. A client cannot be trusted with a security decision, because the attacker controls the client. This rule explains why the mechanisms in this note belong in server-side code and configuration.

Third, a control without evidence is an assertion. Requirements, threat models, test matrices, and alert rules are the records that show a control exists. Reviewers and auditors work from records, not from confidence.

Fourth, detection and response are part of the design. A preventive control can fail. A log that records the failure and an alert that triggers a response turn a silent failure into a visible event. This is why the logging category and this topic often appear together in a review.

Fifth, risk depends on context. The same weakness in a local lab exercise and in a payment service has different consequences. Use the category guidance to structure thinking, then apply the organization's own data classification and exposure to set priority.

## Common Audit Findings

Reviews of threat modeling commonly produce the following observations.

A policy exists in a document but not in code. The team can describe the rule but cannot show where it is enforced. The remedy is to express the rule in a shared component.

A control covers one environment but not another. Development and staging are hardened while production drifts, or the reverse. The remedy is automated deployment from one baseline.

A test checks the happy path only. The negative case that matters most is never exercised. The remedy is a matrix with explicit expected results for each actor.

An exception has no owner or expiry. What began as a temporary workaround becomes permanent. The remedy is an exception register with review dates.

An alert exists but no playbook explains the response. The alert arrives and is ignored. The remedy is a use case with an action.

Each observation is process-level. Technical fixes alone will not prevent recurrence.

## Review Questions

1. What asset does this note help protect, and where does its data cross a trust boundary?
2. Which decision must the server make at that boundary?
3. What happens if the decision code fails or is unavailable?
4. What record proves that the decision was made correctly on the last release?
5. Which test would catch a regression introduced by a harmless-looking refactor?
6. How would an attacker automate an attack against this boundary?
7. What would you change first with a one-week budget and a two-person team?

## How to Practise

Use a local application and synthetic data. Start by drawing the relevant part of the architecture. Mark the boundary. Write the policy in one sentence. Implement the smallest control that enforces it. Write a test that fails without the control. Add a log event for the decision. Run the test after a deliberate regression.

Repeat the exercise with a second actor who has different permissions. Most controls that look correct with one actor fail with two. This is the cheapest way to find the gap before an attacker does.

Keep the artifacts in version control with the code. A note in a chat message disappears. A requirement, a test, and a log event survive.

Related notes: [[02-Secure-Development-Lifecycle|SDLC]], [[10-A06-2025-Insecure-Design|A06]].

## Common Mistakes

- Modeling the whole system at once. Scope a feature so the session finishes.
- Drawing a diagram without trust boundaries. Without them, the model hides the most important decisions.
- Listing threats but never converting them to requirements. Nothing changes.
- Treating a tool output as a complete model. Tools prompt; people reason.
- Using fear, uncertainty, and doubt to inflate every threat. Inflated risk destroys prioritization.
- Forgetting insiders and failures. A misconfigured service can cause the same harm as an attacker.
- Never revisiting the model. Architecture changes invalidate old models.

## Relationship to the Top 10

Threat modeling addresses A06 Insecure Design directly. It also prevents categories that are often treated as coding problems. A model that asks about ownership prevents A01 Broken Access Control. A model that asks about error states prevents A10 Mishandling of Exceptional Conditions. A model that asks about third-party data prevents A08 Software or Data Integrity Failures and API10 Unsafe Consumption of APIs. The categories overlap; threat modeling works at the level where the root cause sits.

## Summary

Threat modeling turns a vague concern about security into specific threats and controls. The core artifacts are an asset list, a data flow diagram with trust boundaries, a threat list, a risk decision for each threat, and testable requirements. STRIDE is a practical starting method. A local register script shows how to track gaps. The next note gives the full list of OWASP Top 10 2025 categories.

## References

- [OWASP Threat Dragon](https://owasp.org/www-project-threat-dragon/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Threat Modeling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [The Threat Modeling Manifesto](https://threatmodelingmanifesto.org/) — Threat Modeling Manifesto contributors. Accessed 2026-11-27.
- [OWASP Top 10 2025: A06 Insecure Design](https://owasp.org/Top10/2025/A06_2025-Insecure_Design/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP Top 10 2025: Establishing a Modern Application Security Program](https://owasp.org/Top10/2025/0x03_2025-Establishing_a_Modern_Application_Security_Program/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP SAMM Design: Threat Assessment](https://owaspsamm.org/model/design/threat-assessment/) — OWASP Foundation. Accessed 2026-11-27.
- [Microsoft STRIDE](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) — Microsoft. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard V1](https://owasp.org/www-project-application-security-verification-standard/) — OWASP Foundation. Accessed 2026-11-27.
