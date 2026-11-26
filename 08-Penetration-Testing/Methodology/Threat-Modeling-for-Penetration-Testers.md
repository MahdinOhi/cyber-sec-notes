---
title: Threat Modeling for Penetration Testers
aliases:
  - Threat Modeling
  - PT Threat Model
tags:
  - penetration-testing
  - methodology
  - lifecycle
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Methodology
difficulty: intermediate
---

# Threat Modeling for Penetration Testers

> [!info]+ Key idea
>
> Threat modeling identifies what an attacker wants, how they might get it, and which assets matter most. For a tester, it turns a target list into a focused test plan. It answers why a particular weakness deserves attention before tools are run.

> [!warning]+ Authorization boundary
>
> A threat model is planning, not permission. It must stay inside the written scope. Do not model or probe systems the client has not authorized. Keep lab models on paper or in a local file.

---

## 1. Definition and purpose

Threat modeling is a structured process for identifying threats, vulnerabilities, and mitigations for a system. In software engineering, it happens during design. In penetration testing, it happens after information gathering and attack surface mapping.

For a tester, the purpose is focus. A large environment contains thousands of possible weaknesses. A threat model estimates which attackers are likely, which assets they want, and which paths they would take. The tester then tests those paths first.

> [!note+] Terminology
>
> A threat is a potential cause of harm. An attacker is a person or group that may act on a threat. An attack path is a sequence of steps from a starting position to an objective. An asset is something of value. These terms are defined in [[Introduction-to-Penetration-Testing]].

---

## 2. Why testers need threat models

A test without a threat model becomes a checklist exercise. The tester finds whatever the tools find, which may not matter to the business. A threat model connects testing to real risk.

It also prevents wasted effort. If the main threat is external crime, internal privilege issues may be lower priority. If the main threat is a malicious insider, internal tests matter more. The model decides where to spend time.

A third reason is communication. A report that says "this matters because an external attacker could reach customer records" is stronger than a report that lists a severity score. The threat model provides that narrative.

---

## 3. Common threat modeling frameworks

Several frameworks exist. A tester should know their purpose, not memorize every detail.

STRIDE is a mnemonic from Microsoft: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, and Elevation of privilege. It classifies threat types, mainly for software design.

MITRE ATT&CK is a catalog of attacker tactics and techniques based on real-world observations. It is useful for planning red team and purple team work. See [[Red-Team-vs-Blue-Team-vs-Purple-Team]].

PASTA (Process for Attack Simulation and Threat Analysis) is a risk-centric method with seven stages.

LINDDUN focuses on privacy threats.

For penetration testing, a lightweight approach is usually enough. The tester asks four questions: what are the assets, who are the attackers, what are the attack paths, and what controls exist.

```mermaid
flowchart TD
  A["Identify assets"] --> B["Identify likely attackers"]
  B --> C["Identify attack paths"]
  C --> D["Identify existing controls"]
  D --> E["Rank paths by risk"]
  E --> F["Build test plan"]
```

The diagram shows a simple model. Ranking paths produces the test plan.

---

## 4. Inputs, outputs, and decision points

Inputs: the attack surface map, business context from the client, public threat intelligence, and the rules of engagement.
Outputs: a ranked list of attack paths and a test plan.
Decision points:

- Which assets matter most to the business?
- Which attackers are realistic for this client?
- Which paths are reachable from the test position?
- Which controls are known to exist?
- How does threat intelligence change priority?

Dependencies: accurate surface mapping and client context. Completion: the test plan names specific paths and explains why each matters.

---

## 5. Depth level 1: fundamentals in practice

A beginner can build a simple model for a lab application.

Scenario: a lab web application with user accounts and an admin page.

Step 1, list assets: user records, admin functions, and the server itself.
Step 2, list attackers: an unauthenticated visitor and a standard user.
Step 3, list paths: login bypass, access another user's record, reach the admin page as a standard user.
Step 4, list controls: password login, session cookies, role checks.
Step 5, rank: reaching the admin page as a standard user has the highest impact.

A simple record:

```yaml
assets:
  - user_records
  - admin_functions
attackers:
  - unauthenticated_visitor
  - standard_user
paths:
  - name: admin_access_as_standard_user
    impact: high
    priority: 1
  - name: other_user_record
    impact: medium
    priority: 2
controls:
  - password_login
  - session_cookie
  - role_check
```

Objective: translate the model into a test order. Expected output: the priority list. Limitation: the model is illustrative. Defensive relevance: the same model guides control design.

---

## 6. Depth level 2: core theory

Several ideas support threat modeling.

Attacker motivation. Different attackers want different things. Criminal groups want money or data. Hacktivists want publicity. Insiders want revenge or advantage. Motivation predicts targets.

Capability. A skilled attacker can chain complex steps. A less skilled attacker uses known exploits. The tester models a realistic capability level.

Exposure. A threat only matters if the asset is reachable. The attack surface map provides reachability.

Controls. Existing defenses change the likelihood of success. A path with strong controls may be lower priority.

Risk. Risk combines likelihood and impact. A tester estimates both, then ranks paths. Formal risk assessment is covered in [[Risk-Assessment-in-Penetration-Testing]].

Data flow. Understanding how data moves reveals where it can be intercepted or altered. Diagrams help.

---

## 7. Depth level 3: technical internals

Threat modeling uses technical detail to make paths concrete.

Authentication flows. The tester models how a credential becomes a session and how the session is validated. Weak points include predictable tokens, missing expiry, and weak password reset.

Authorization flows. The tester models where role checks occur. A check only in the browser is not a control. A check on every server request is.

Data flows. The tester traces sensitive data from input to storage and back. Each hop is a place where exposure can occur.

Trust boundaries. A boundary is where trust changes. The tester marks boundaries between internet and internal network, between user and admin, and between application and database. Controls should exist at boundaries.

Attack trees. An attack tree is a diagram with a goal at the top and ways to achieve it below. Nodes combine with AND or OR. It makes complex paths explicit.

```mermaid
flowchart TD
  A["Goal: read admin report"] --> B["Steal admin session"]
  A --> C["Bypass role check"]
  A --> D["Compromise database"]
  B --> E["Predict session token"]
  C --> F["Change client role value"]
  D --> G["Use exposed credentials"]
```

The diagram shows three high-level paths and one sub-step each. The tester uses it to select tests.

---

## 8. Depth level 4: practical implementation in a lab

Exercise: build and use a threat model for a lab target.

Step 1, map the surface with the method in [[Attack-Surface-Identification]].
Step 2, write assets and possible attackers.
Step 3, draw an attack tree for the highest-value asset.
Step 4, choose one path that is safe to test in the lab.

For a path involving a role value sent by the client, a safe test is to submit a harmless changed value with a standard test account and observe whether access changes:

```bash
# Purpose: verify server-side role enforcement in a lab application.
# Authorization: local lab application and test accounts only.
curl -s -i -b "session=LAB_STANDARD_USER" \
  -H "X-Lab-Role: admin" \
  http://192.168.160.10/admin-report
```

Expected output: either a denial or the admin report. Interpretation: access granted means the server trusted a client-supplied role, a serious flaw. Common errors: session expiry. Limitation: one header does not prove all paths. Defensive relevance: server logs should record role changes. Do not use this against real systems.

Step 5, record the result against the model and update priorities.

> [!important]+ Harmless proof
>
> Use test accounts and read-only access. Do not modify data or expand access beyond the lab. The model guides safe verification, not real compromise.

---

## 9. Depth level 5: advanced practice

At an advanced level, threat models incorporate external intelligence.

Threat intelligence feeds identify active attacker groups and the techniques they use. A tester maps these techniques to the surface and tests them first. MITRE ATT&CK provides the structure.

CISA KEV and EPSS add exploit likelihood. A technology in the KEV catalog with a high EPSS score deserves early attention. These sources are covered in the Vulnerability Analysis domain.

Purple teaming uses the model to select techniques for detection testing. Each path becomes a controlled exercise with the blue team. See [[Red-Team-vs-Blue-Team-vs-Purple-Team]].

Models are living documents. A finding during exploitation may reveal a path the model missed. The tester updates the model and shares it with the client as a deliverable.

Reporting uses the model to explain relevance. Instead of listing findings by tool output, the report groups them by attack path and business impact.

---

## 10. Common mistakes, decision points, and completion criteria

Common mistakes:

- Modeling every possible threat without prioritizing.
- Using an unrealistic attacker with unlimited capability.
- Ignoring business context.
- Confusing a threat with a vulnerability.
- Never updating the model when new data appears.
- Modeling out-of-scope systems.

Decision points:

- Which assets matter most?
- Which attackers are realistic?
- Which paths are reachable?
- Which controls are trusted?

Completion criteria for this note:

1. Define threat modeling for a tester.
2. Name STRIDE and MITRE ATT&CK and their purpose.
3. Build a simple attack tree for a lab asset.
4. Explain how a model sets test priority.

---

## 11. Connection to Module 01

This note follows [[Attack-Surface-Identification]] in [[Penetration-Testing-Lifecycle]]. It informs [[Vulnerability-Discovery]], [[Exploitation-Phase]], [[Risk-Assessment-in-Penetration-Testing]], and [[Red-Team-vs-Blue-Team-vs-Purple-Team]]. Detailed threat catalogs are in the Exploitation domain and in `12-Security-Standards-and-Frameworks/` by path text.

---

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-26.
- [Threat Modeling: Designing for Security (STRIDE)](https://learn.microsoft.com/en-us/security/engineering/threat-modeling) — Microsoft. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](https://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
