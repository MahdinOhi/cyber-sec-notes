---
title: OWASP Threat Dragon and MASVS
module: Security Standards and Frameworks
category: API Security and Projects
difficulty: Intermediate
tags:
  - owasp
  - threat-dragon
  - masvs
  - threat-modeling
  - mobile-security
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/www-project-threat-dragon/
  - https://mas.owasp.org/MASVS/
---

# OWASP Threat Dragon and MASVS

> [!info]+ Key idea
>
> Threat Dragon helps teams find threats while designing a system. MASVS states security requirements for mobile applications. One works at design time; the other defines what a finished mobile app must satisfy.

## Introduction

This note covers two OWASP projects that sit at different points in the lifecycle. Threat Dragon is a threat modeling tool. MASVS is a verification standard for mobile applications. They are grouped because both extend the same security thinking beyond a simple web application review.

Threat modeling asks a question before code exists: what can go wrong, and what will we do about it? Mobile security asks a different question: what controls must a mobile app have, given that it runs on a device the organization does not control?

> [!note]+ Verified status at a glance
>
> Threat Dragon v2.6.2 is the latest version on the official OWASP project page. The MASVS site presents the current standard in eight categories; the exact version number was not displayed in the public page retrieved on 2026-11-27, so no version claim is made here.

## Part One: OWASP Threat Dragon

### Purpose and Status

The official OWASP project page describes Threat Dragon as a free, open-source, cross-platform threat modeling application used to draw threat modeling diagrams and list threats for elements in the diagram. It is designed to be accessible, with an emphasis on flexibility and simplicity.

The page states that Threat Dragon supports multiple threat modeling frameworks including STRIDE, CIA, and LINDDUN, and more. It can run as a standalone desktop application or as a self-hosted web application. The official page lists v2.6.2 as the latest version.

Threat Dragon follows the values and principles of the threat modeling manifesto. It can be used to record possible threats, decide mitigations, and show the components and threat surfaces of a system visually.

### Architecture and Concepts

A threat model in Threat Dragon is built from a diagram. The diagram contains elements such as processes, data stores, actors, and trust boundaries. Data flows connect the elements. Each element can have threats attached to it. Each threat has a description, a category, and a mitigation.

```mermaid
flowchart TD
  A["Actor"] -->|"request"| B["Process"]
  B -->|"query"| C["Data store"]
  C -->|"result"| B
  B -->|"response"| A
  D["Trust boundary"] --- B
  E["Rule engine"] --> F["Suggested threats"]
  F --> G["Review and mitigation"]
  G --> H["Threat model record"]
```

The diagram shows a simple model. An actor sends a request to a process, which queries a data store. The trust boundary marks where trust changes. The rule engine suggests threats, which a human reviews and mitigates. The final record is the artefact that the team keeps.

### STRIDE and Other Frameworks

STRIDE is a mnemonic for six threat categories.

- Spoofing: pretending to be something or someone else. This threatens authenticity.
- Tampering: modifying data or code without authorization. This threatens integrity.
- Repudiation: denying that an action happened. This threatens non-repudiation.
- Information disclosure: exposing data to parties who should not see it. This threatens confidentiality.
- Denial of service: making a service unavailable to legitimate users. This threatens availability.
- Elevation of privilege: gaining capabilities that should not be granted. This threatens authorization.

CIA stands for confidentiality, integrity, and availability. LINDDUN focuses on privacy threats. The Threat Dragon page also mentions DIE and PLOT4ai. The tool implements a rule engine that can generate threats and mitigations automatically. Generated threats are suggestions, not finished analysis. A human must decide which ones apply.

> [!important]+ A tool is not a threat model
>
> Drawing boxes and arrows is not threat modeling. The value comes from asking what can go wrong at each boundary and recording a decision. A diagram with no threats and no mitigations is a picture, not a model.

### Practical Workflow

A productive threat modeling session follows these steps.

1. Define the scope and the system boundary. Decide what is inside and outside.
2. Draw the main components and data flows.
3. Mark trust boundaries. These are the places where an attacker gains or loses trust.
4. Apply a framework such as STRIDE to each element and flow.
5. Record threats with enough detail to explain the attack path.
6. Assign mitigations and owners.
7. Link the most important threats to requirements in [[27-ASVS]] or a test in [[28-WSTG]].
8. Review the model when the design changes.

See [[03-Threat-Modeling-with-OWASP]] for the broader method. Threat Dragon is the drawing and recording tool; the method is the thinking.

### Practical Use: Counting Threats by Category

Threat Dragon stores models as structured data. The following Python script reads a synthetic JSON file and counts threats by STRIDE category. It demonstrates analysis without depending on a specific export schema.

Purpose: summarize threat categories in a local threat model export.
Prerequisites: Python 3.9 or later. Dependencies: standard library only. Installation: none.

```json
{
  "model": "fictional checkout service",
  "threats": [
    {"title": "forged session", "category": "Spoofing", "mitigation": "rotate token"},
    {"title": "modified price", "category": "Tampering", "mitigation": "server-side pricing"},
    {"title": "hidden field trusted", "category": "Elevation of privilege", "mitigation": "authorize on server"}
  ]
}
```

```python
import json
from collections import Counter
from pathlib import Path

def count_categories(path: Path) -> Counter:
    data = json.loads(path.read_text(encoding="utf-8"))
    return Counter(item.get("category", "unknown") for item in data.get("threats", []))

if __name__ == "__main__":
    for category, total in sorted(count_categories(Path("threat-model.json")).items()):
        print(f"{category}: {total}")
```

Explanation: the script parses a local JSON file and counts threat categories with `Counter`. The sample data is synthetic. Expected output format: one line per category with a count. This note does not print computed results. Error handling: invalid JSON raises `json.JSONDecodeError`. Limitations: the script does not judge threat quality and does not validate categories against the official model. Code status: NOT_TESTED in this environment.

Testing method: save the synthetic JSON and confirm that three categories appear. Then add a threat with a missing category and confirm that it appears as `unknown`.

## Part Two: OWASP MASVS

### Purpose and Ecosystem

The OWASP Mobile Application Security Verification Standard (MASVS) establishes baseline security and privacy requirements for mobile apps. The official README states that the requirements are broken down in the OWASP Mobile Security Weakness Enumeration (MASWE) and tested in the OWASP Mobile Application Security Testing Guide (MASTG).

This three-part structure is worth understanding.

- MASVS states what must be true. It is the requirements catalog.
- MASWE names the weaknesses that violate those requirements.
- MASTG explains how to test for them.

The same separation appears in the web world with [[27-ASVS]], [[04-OWASP-Top-10-2025-Overview]], and [[28-WSTG]]. If you understand that pattern, MASVS is easy to place.

### Structure

The official MASVS site lists eight categories. Each category contains numbered requirements such as MASVS-STORAGE-1 or MASVS-AUTH-3.

| Category | Focus | Example concern |
|---|---|---|
| MASVS-STORAGE | Storage | Sensitive data written to device storage |
| MASVS-CRYPTO | Cryptography | Key management and algorithm choice |
| MASVS-AUTH | Authentication and Authorization | Local authentication and session handling |
| MASVS-NETWORK | Network Communication | Transport security and certificate validation |
| MASVS-PLATFORM | Platform Interaction | Permissions, intents, and WebViews |
| MASVS-CODE | Code Quality | Input handling and update mechanisms |
| MASVS-RESILIENCE | Reverse Engineering and Tampering | Resistance to modification and analysis |
| MASVS-PRIVACY | Privacy | Data minimization and user consent |

The exact requirement wording and level definitions belong to the official standard. This note explains the categories in original words and does not reproduce normative text.

> [!warning]+ Version uncertainty
>
> The public MASVS page retrieved on 2026-11-27 displayed the categories but not a clear version number in the fetched text. Do not assert a specific MASVS version in a report. Check `mas.owasp.org/MASVS/` and the official releases page first.

### How to Use MASVS

A mobile assessment follows the same logic as an ASVS assessment.

1. Select the applicable requirements based on the app's features and risk.
2. Record which requirements are in scope.
3. Map each requirement to a test in MASTG.
4. Execute the test on a local or authorized device or emulator.
5. Record evidence with the requirement identifier.
6. Remediate gaps and retest.

The mobile context changes some details. Testing often needs an emulator, a rooted lab device, or an instrumented build. Those details belong in a mobile lab, not in a general web lab. Keep the testing environment isolated and use synthetic accounts.

### Practical Use: A Mobile Checklist

The following Python script reads a synthetic list of MASVS-style requirements and prints those not yet tested. It is a simple way to track coverage.

```json
{
  "checks": [
    {"id": "MASVS-STORAGE-1", "status": "tested"},
    {"id": "MASVS-CRYPTO-1", "status": "pending"},
    {"id": "MASVS-NETWORK-1", "status": "pending"}
  ]
}
```

```python
import json
from pathlib import Path

def pending(path: Path) -> list:
    data = json.loads(path.read_text(encoding="utf-8"))
    return [item["id"] for item in data.get("checks", []) if item.get("status") != "tested"]

if __name__ == "__main__":
    for identifier in pending(Path("mobile-checklist.json")):
        print(f"pending: {identifier}")
```

Explanation: the script filters checks whose status is not `tested` and prints their identifiers. Prerequisites: Python 3.9 or later. Dependencies: standard library only. Expected output format: one line per pending requirement. The identifiers shown are synthetic examples of the format. Error handling: invalid JSON raises `json.JSONDecodeError`. Limitations: the script does not validate identifiers against the official catalog. Code status: NOT_TESTED.

## Relationship Between the Two Projects

Threat Dragon and MASVS meet at design time. A threat model for a mobile application may identify weak local storage as a risk. MASVS-STORAGE requirements then state what correct storage looks like. MASTG tests verify the implementation. The same pattern works for web systems with Threat Dragon and [[27-ASVS]].

```mermaid
flowchart LR
  A["Threat Dragon model"] --> B["Threat and mitigation"]
  B --> C["MASVS or ASVS requirement"]
  C --> D["MASTG or WSTG test"]
  D --> E["Evidence"]
```

The diagram shows the chain from design to evidence. Threats drive requirements; requirements drive tests; tests produce evidence. Keeping this chain explicit prevents a threat model from becoming a document that nobody uses.

## Limitations and Common Mistakes

Threat Dragon limits: generated threats are suggestions, not analysis; a diagram does not prove that mitigations were implemented; models become stale when systems change.

MASVS limits: it is a requirements catalog, not a certification; it does not replace platform-specific guidance; version claims must be verified.

Common mistakes include treating a tool-generated threat list as complete, drawing a diagram without trust boundaries, asserting an unverified MASVS version, and testing a mobile app on a device that contains personal data.

## Threat Dragon in Practice: A Web Application Model

The following example shows how a small local application can be modeled. It uses a fictional checkout service and is illustrative.

Scope: a checkout service that accepts an order, reads a product catalogue, and stores orders in a database. Users authenticate through a separate identity service. The model contains four elements: a browser actor, a checkout process, an identity service, and an order data store.

Trust boundaries sit between the browser and the checkout service, and between the checkout service and the identity service. The first boundary matters because requests from the browser are untrusted. The second matters because identity assertions cross a network.

Applying STRIDE at the browser boundary produces useful questions. Spoofing asks whether the service can be certain who the user is. Tampering asks whether a price in a request can be changed. Repudiation asks whether an order can be tied to an authenticated actor. Information disclosure asks whether one user's order can be read by another. Denial of service asks whether one client can exhaust order processing. Elevation of privilege asks whether a normal user can reach an administrative function.

Each question becomes a threat record. A record that says "user can change price" is more useful than "insecure design". The mitigation names a control, such as recalculating prices on the server. The record then links to a requirement and a test. For this example, server-side pricing connects to [[22-API6-Sensitive-Business-Flows]] and a business logic test in [[28-WSTG]].

> [!tip]+ Keep threat titles specific
>
> A good threat title names the actor, the action, and the asset. "Normal user reads another user's order by changing an identifier" is a good title. "Broken access control" is a category, not a threat.

The model is reviewed when the design changes. If a new payment provider is added, a new trust boundary appears and new threats must be considered. A threat model that is never updated becomes misleading documentation.

## MASVS Verification Depth and Profiles

MASVS supports different depths of verification. The official site presents the standard in categories with numbered requirements and also describes assessment and certification. Some requirements apply to all mobile apps; others apply to apps with specific features, such as local authentication or resistance to tampering.

The practical approach is to record which requirements apply and why. An app with no authentication does not need authentication requirements, but it may need strong requirements for local storage if it handles sensitive data. An app that processes payments needs deeper verification than a simple information app.

The MAS site also presents MAS Profiles, which group requirements for common app types. Consult the official site for exact profile definitions. Do not invent a profile name in a report.

> [!warning]+ Certification is a separate matter
>
> MASVS is a standard. A certification program, if one is used, is run by an independent body. Do not claim MASVS certification because you completed a checklist. Record instead that an assessment used MASVS requirements.

## Mobile Threats and Requirements

The following table connects common mobile threats to MASVS categories. It is an analytical summary, not normative text.

| Threat | MASVS category | Control idea |
|---|---|---|
| Sensitive data written to unencrypted storage | MASVS-STORAGE | Store only what is needed and protect it with platform facilities |
| Weak key storage in an app package | MASVS-CRYPTO | Use platform key storage and avoid hard-coded keys |
| Bypass of local authentication | MASVS-AUTH | Enforce authorization on the server as well as on the device |
| Ignoring a certificate error | MASVS-NETWORK | Validate certificates and pin where justified |
| WebView loading untrusted content | MASVS-PLATFORM | Restrict origins and disable dangerous settings |
| Unsafe deserialization of input | MASVS-CODE | Use safe parsers and validate schemas |
| App modified and redistributed | MASVS-RESILIENCE | Detect tampering and protect critical logic |
| Collecting more data than needed | MASVS-PRIVACY | Minimize collection and explain use to the user |

The most important insight is that the device is not trusted. A mobile app runs in an environment the organization does not control. Client-side checks can be bypassed. Server-side authorization remains essential. This is the same principle as [[05-A01-2025-Broken-Access-Control]] in web systems.

## Integration into a Program

Threat Dragon and MASVS connect to the rest of the OWASP toolchain. A threat model identifies which risks matter. [[27-ASVS]] or MASVS states requirements. [[29-Cheat-Sheet-Series]] shows how to implement controls. [[28-WSTG]] provides web test procedures, while MASTG provides mobile test procedures. [[30-SAMM]] measures whether the organization repeats this work.

A program that adopts this chain gains traceability. A requirement exists because a threat was identified. A test exists because a requirement must be verified. Evidence exists because the test was performed. Nobody has to guess why a control is present.

## Working with LINDDUN and Other Frameworks

STRIDE is about security properties. LINDDUN is about privacy properties. The Threat Dragon project page states support for LINDDUN, CIA, DIE, and PLOT4ai in addition to STRIDE. Using more than one framework is useful when a system handles personal data.

A privacy threat model asks different questions. Linkability asks whether data about a person can be connected across systems. Identifiability asks whether a person can be identified from the data. Detectability asks whether the existence of data can be discovered. Non-compliance asks whether processing violates obligations. These questions complement STRIDE rather than replace it.

A practical method is to use STRIDE for the technical boundaries and a privacy framework for data flows that carry personal information. Record the two sets of threats separately so that owners do not confuse them. A technical mitigation such as encryption does not automatically resolve a privacy concern such as excessive collection.

> [!note]+ Keep frameworks honest
>
> Do not claim that a framework covers a threat it does not. If a privacy concern has no mapping in your chosen framework, record it as an additional threat. A tool's category list is a prompt, not a boundary on what you may think of.

## MASVS Testing Environment

Mobile verification needs an environment. Use an emulator or a dedicated lab device with synthetic accounts. Do not test on a personal device that holds real messages, photos, or credentials.

The typical environment has three parts. An emulator or device runs the application under test. A proxy on the development machine observes network traffic. A local analysis toolkit inspects stored data and the application package. Each part stays on the local network.

Testing often requires a debug build or an instrumented build. Use a build produced from your own source in a local environment. Do not download an unknown modification of an application and run it on a device you care about.

Record the environment in the assessment report: device or emulator version, operating system version, application build identifier, and tool versions. A result without an environment record cannot be reproduced.

## Reviewing a Threat Model

A threat model review asks three questions.

1. Does the diagram match the deployed system? Compare it with configuration and data flow documentation.
2. Are the trust boundaries in the right places? A missing boundary usually hides a whole class of threats.
3. Do the mitigations have owners and follow-up? A mitigation without an owner is a wish.

Review the model with people who know different parts of the system. A developer sees implementation details. An operator sees deployment realities. A tester sees attack paths. A single reviewer will miss something.

The output of a review is a short list of changes to the model, not a rewrite. Update the diagram, add or revise threats, and record the review date. This keeps the model useful over time.

## Common Mistakes in Mobile Verification

The following mistakes appear often when teams first apply MASVS.

1. Testing release binaries without a way to inspect local storage or traffic. Use an instrumented lab build.
2. Trusting client-side checks. A rooted or modified device can bypass them.
3. Hard-coding API keys in the application package. Anything in the package can be extracted.
4. Ignoring certificate validation errors during development. The habit can reach production.
5. Blaming the platform for a design flaw. Most mobile weaknesses are application design choices.
6. Asserting a MASVS version that was not verified from the official source.
7. Treating a passing local test as proof that the server is secure. Mobile and server controls must both be verified.

Each mistake has a small countermeasure. Build an instrumented lab variant, enforce authorization on the server, keep secrets outside the package, treat certificate errors as defects, record the exact requirement version, and link mobile findings to backend verification.

## Keeping the Two Records Separate

A threat model and a verification report answer different questions. Keep them as separate documents with explicit links. A threat model record should say which requirement addresses a threat. A verification record should say which threat a requirement was meant to cover. This bidirectional link makes review possible.

Do not merge the two into one giant document. A threat model changes when the design changes; a verification report changes when the code changes. Different lifecycles need different artefacts. A short link between them is enough.

## Choosing a Starting Point

A team new to threat modeling should pick one small feature and model it well. A login flow or a payment flow is a good choice because it has clear boundaries and meaningful assets. A whole system diagram on the first attempt is usually too large to finish.

For mobile work, start with the requirements that match the features you actually ship. An application without local authentication does not need authentication requirements. An application that stores tokens needs storage requirements. Scope the standard to the system rather than applying every item blindly.

## Summary

Threat Dragon brings structure to design-time threat modeling. MASVS brings structure to mobile verification. Used together with ASVS, WSTG, and the OWASP cheat sheets, they extend a consistent security process from design through testing.

## References

- [OWASP Threat Dragon](https://owasp.org/www-project-threat-dragon/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Threat Dragon GitHub Repository](https://github.com/OWASP/threat-dragon) — OWASP. Accessed 2026-11-27.
- [OWASP MASVS](https://mas.owasp.org/MASVS/) — OWASP Mobile Application Security. Accessed 2026-11-27.
- [OWASP MASVS GitHub Repository](https://github.com/OWASP/masvs) — OWASP. Accessed 2026-11-27.
- [OWASP MASTG](https://mas.owasp.org/MASTG/) — OWASP Mobile Application Security. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-27.
