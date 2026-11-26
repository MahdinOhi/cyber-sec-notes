---
title: Penetration Testing Lifecycle
aliases:
  - PT Lifecycle
  - Testing Phases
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

# Penetration Testing Lifecycle

> [!info]+ Key idea
>
> The penetration testing lifecycle is a repeatable sequence of phases from authorization through retest. Each phase has a purpose, inputs, outputs, decision points, and completion criteria. The phases overlap and repeat, but skipping one produces weak or unsafe work.

> [!warning]+ Authorization boundary
>
> No phase begins before authorization exists. Keep every example in an isolated lab or an authorized environment. Do not perform reconnaissance, scanning, or exploitation against systems you do not own or have written permission to test.

---

## 1. What a lifecycle is and why it exists

A lifecycle is a structured sequence of stages that turns a request into a verified result. Penetration testing uses a lifecycle because the work is complex, risky, and evidence-dependent. Without structure, a tester might scan before confirming scope, exploit before verifying a weakness, or report without proof.

A lifecycle provides four benefits. First, it enforces order: authorization comes before action. Second, it defines deliverables: each phase produces something the next phase needs. Third, it supports review: a lead can check whether a phase is complete. Fourth, it makes estimates possible: a tester can plan time and cost per phase.

The lifecycle is not a rigid waterfall. Testers return to earlier phases when new information appears. A vulnerability found during exploitation may send the tester back to enumeration to find related hosts. A retest may reveal new scope. The model is iterative.

Several published methods describe similar lifecycles. NIST SP 800-115 defines an assessment process with planning, discovery, attack, and reporting stages. The Penetration Testing Execution Standard (PTES) defines pre-engagement, intelligence gathering, threat modeling, vulnerability analysis, exploitation, post-exploitation, and reporting. This vault combines them into a ten-phase model.

---

## 2. The full lifecycle diagram

The following diagram is the canonical lifecycle used throughout this domain. It matches the diagram in the Learning Plan.

```mermaid
flowchart TD
  A["Pre-engagement and authorization"] --> B["Scope and rules of engagement"]
  B --> C["Reconnaissance"]
  C --> D["Enumeration and attack surface mapping"]
  D --> E["Vulnerability discovery and validation"]
  E --> F["Controlled exploitation"]
  F --> G["Privilege and impact analysis"]
  G --> H["Evidence collection"]
  H --> I["Risk rating and reporting"]
  I --> J["Remediation and retest"]
  J --> C
```

The diagram shows ten boxes connected in order, with a return arrow from retest to reconnaissance. That return arrow is important. Remediation changes the environment, so a retest may reveal new information and restart discovery.

Read the diagram in three groups. Phases A and B are governance: they establish permission and rules. Phases C through H are technical: they discover, prove, and record. Phases I and J are closure: they rate, report, and verify fixes.

> [!important]+ Governance before technical work
>
> A common beginner error is to start at phase C. Phases A and B are not paperwork to skip. They are the legal and operational foundation of every later action.

---

## 3. The ten phases

Each phase is described below with its purpose, inputs, outputs, decision points, and completion criteria. Deeper treatment appears in linked notes.

### Phase 1: Pre-engagement and authorization

Purpose: confirm that the tester is allowed to proceed and understand the client's goal.
Inputs: a request from the client, a proposed scope, and goals.
Outputs: a signed authorization and an agreed objective.
Decision points: does the client own the target, and is the requested type appropriate?
Completion: written permission exists and the goal is stated.
See [[Pre-engagement-Activities]].

### Phase 2: Scope and rules of engagement

Purpose: define exact boundaries, windows, contacts, and stop procedures.
Inputs: the authorization and client constraints.
Outputs: a rules of engagement document.
Decision points: which assets are in and out of scope, and which techniques are allowed?
Completion: every action has a rule and every risk has a contact.
Detailed scope work belongs to Module 02 (`Rules-of-Engagement/`).

### Phase 3: Reconnaissance

Purpose: collect information about the target, passively first and actively second.
Inputs: approved target identifiers.
Outputs: a target list and intelligence map.
Decision points: when to move from passive to active collection?
Completion: an attack surface map exists.
See [[Information-Gathering-Methodology]] and Module 03 (`Reconnaissance/`).

### Phase 4: Enumeration and attack surface mapping

Purpose: identify services, versions, users, and configurations.
Inputs: the target list.
Outputs: a verified service inventory.
Decision points: which services deserve deeper testing?
Completion: every reachable service is recorded and interpreted.
Detailed enumeration belongs to Module 04 (`Enumeration/`).

### Phase 5: Vulnerability discovery and validation

Purpose: find weaknesses and remove false positives.
Inputs: the service inventory.
Outputs: a list of validated candidate weaknesses.
Decision points: which findings are real and which are scanner noise?
Completion: each candidate is verified or rejected.
See [[Vulnerability-Discovery]] and Module 05 (`Vulnerability-Analysis/`).

### Phase 6: Controlled exploitation

Purpose: prove that a weakness is exploitable without causing unnecessary harm.
Inputs: validated weaknesses and preconditions.
Outputs: a safe proof of access or effect.
Decision points: is the proof safe in this environment?
Completion: impact is demonstrated with evidence.
See [[Exploitation-Phase]] and Module 06 (`Exploitation/`).

### Phase 7: Privilege and impact analysis

Purpose: measure what the access can reach.
Inputs: a proof of access.
Outputs: an impact map showing reach and privilege boundaries.
Decision points: may the tester demonstrate access without expanding it?
Completion: impact is documented without damage.
See [[Post-Exploitation-Phase]] and Module 08 (`Post-Exploitation/`).

### Phase 8: Evidence collection

Purpose: capture proof that supports each finding.
Inputs: all observations from earlier phases.
Outputs: an evidence set with timestamps and context.
Decision points: what is the minimum evidence needed?
Completion: every finding has reproducible proof.
See [[Evidence-Collection]].

### Phase 9: Risk rating and reporting

Purpose: translate technical proof into business meaning.
Inputs: findings and evidence.
Outputs: a report with severity, impact, and remediation.
Decision points: how do technical severity and business context combine?
Completion: the client can decide what to fix first.
See [[Risk-Assessment-in-Penetration-Testing]] and [[Reporting-in-Penetration-Testing]].

### Phase 10: Remediation and retest

Purpose: verify that fixes work.
Inputs: the report and the client's changes.
Outputs: a retest result per finding.
Decision points: is a targeted check enough, or is a full repeat needed?
Completion: each finding is marked fixed, partial, or open.
See [[Retesting-and-Remediation-Verification]].

---

## 4. Phase dependency map

Phases depend on each other. The following diagram shows the dependency chain and the supporting prerequisite modules.

```mermaid
flowchart TD
  A["Methodology"] --> B["Rules of engagement"]
  B --> C["Reconnaissance"]
  C --> D["Enumeration"]
  D --> E["Vulnerability analysis"]
  E --> F["Exploitation"]
  F --> G["Privilege escalation"]
  G --> H["Post-exploitation"]
  H --> I["Reporting"]
  I --> J["Practice scenarios"]
  NET["Networking 01"] --> C
  TOOLS["Tools 05"] --> D
  WEB["Web Security 07"] --> F
  OS["OS Security 06"] --> G
```

The diagram shows that prerequisites feed specific phases. Networking knowledge supports reconnaissance and enumeration. Tool knowledge supports enumeration. Web security supports exploitation. Operating system security supports privilege analysis.

---

## 5. Depth level 1: a simple engagement

A beginner can walk through a simple lab engagement.

Scenario: a local vulnerable virtual machine on an isolated network.

1. The tester writes a one-page authorization for the lab, naming the machine address.
2. The tester records rules: no destructive payloads, no internet access, snapshot before testing.
3. The tester finds the machine address by discovery.
4. The tester lists open ports.
5. The tester identifies one outdated service.
6. The tester verifies the service behavior with a harmless request.
7. The tester captures the request and response.
8. The tester explains the impact and a fix in a short report.
9. The tester applies the fix in the lab and repeats the request.

This nine-step exercise contains the full lifecycle. A beginner should complete it before attempting complex targets.

---

## 6. Depth level 2: core theory and data flow

The lifecycle is a data transformation pipeline. Information grows more certain as it moves forward.

At the start, the tester has an identifier, such as a domain name. Reconnaissance turns it into a list of hosts. Enumeration turns hosts into services and versions. Vulnerability analysis turns versions into candidate weaknesses. Exploitation turns candidates into verified impact. Evidence turns observations into proof. Reporting turns proof into decisions.

Each transformation adds value and reduces uncertainty. It also adds cost. A tester stops when the value of the next transformation no longer justifies the cost. This is a key decision principle.

Another core idea is the feedback loop. Results from later phases often invalidate earlier assumptions. A service version may be wrong. A firewall may block a path. A finding may be a false positive. A mature tester expects corrections and records them.

A third idea is phase overlap. A tester may perform reconnaissance while already enumerating a known host. Overlap is efficient, but it must not break order: no exploitation before the weakness is validated.

```mermaid
flowchart TD
  A["Identifier"] --> B["Host list"]
  B --> C["Service inventory"]
  C --> D["Candidate weaknesses"]
  D --> E["Verified findings"]
  E --> F["Proof and evidence"]
  F --> G["Business decision"]
  G --> H["Remediation"]
  H --> B
```

The diagram shows how data changes form and how remediation feeds back into a new discovery cycle.

---

## 7. Depth level 3: technical internals per phase

Each phase has technical mechanisms a tester must understand.

Authorization uses legal and contractual mechanisms: a statement of work, a scope appendix, and signatures. The tester checks that the signer has authority over the asset.

Reconnaissance uses public data mechanisms: DNS records, certificate transparency logs, and search engines. Each source has a reliability level.

Enumeration uses protocol behavior: TCP handshakes, banners, and service responses. The tester interprets packet-level signals.

Vulnerability discovery uses matching mechanisms: version comparison, configuration checks, and code patterns. A scanner automates matching; a human verifies.

Exploitation uses the mechanism of the specific flaw: injection, memory corruption, or misconfiguration. Preconditions must be checked.

Privilege analysis uses operating system models: Linux users and groups, Windows tokens, and cloud roles. The tester reads permissions.

Evidence uses capture mechanisms: screenshots, command output with timestamps, and stored request-response pairs. Integrity matters.

Reporting uses severity models such as CVSS version 4.0 and business context. The tester separates technical severity from business risk.

Retest uses the same mechanisms as the original test, applied to the fixed system. The tester confirms the specific change.

---

## 8. Depth level 4: engagement workflow examples

This section gives three fictional engagement workflows. All names and addresses are invented and represent labs. They show how the lifecycle adapts.

### Example A: external black-box web test

A small company authorizes a test of its public website. The tester receives the domain and a signed scope. No accounts are provided.

Workflow:

1. Confirm authorization and read the rules.
2. Collect public DNS and certificate data for the domain.
3. Identify the web host and any subdomains in scope.
4. Enumerate HTTP methods and technologies.
5. Send harmless inputs to observe error handling.
6. Verify one access control issue with an unauthenticated request.
7. Capture the request and response.
8. Rate the finding and write a report stating the black-box limitation.
9. Wait for the client to fix and retest the specific path.

The workflow shows that exploitation here means proving unauthenticated access, not installing anything.

### Example B: internal gray-box network test

A company grants a tester a standard user account and a lab network segment.

Workflow:

1. Confirm the account and segment in writing.
2. Review the provided network diagram.
3. Discover hosts on the approved segment.
4. Enumerate internal protocols such as file sharing and directory services.
5. Identify a file share readable by all users.
6. Verify with the standard account that a harmless test file can be read.
7. Capture evidence and note the account used.
8. Rate the finding with business context.
9. Confirm the share is restricted and retest with the same account.

The workflow shows how position changes the surface and how the granted account defines the limitation.

### Example C: cloud configuration review

A company grants a tester read-only access to a lab cloud account and requires provider notification.

Workflow:

1. Confirm client and provider authorization.
2. Read the shared responsibility boundary.
3. List identities, policies, and storage resources.
4. Identify a storage policy with a broad wildcard.
5. Verify exposure with a harmless test object in the lab bucket.
6. Capture the policy and the response.
7. Rate the finding and assign it to the customer side.
8. Confirm the policy is narrowed and retest.

The workflow shows how cloud tests replace network exploitation with policy verification.

> [!important]+ Illustrative workflows
>
> These examples are fictional and illustrative. No real result is claimed. Use your own lab and record real evidence.

---

## 9. Depth level 5: advanced practice

At an advanced level, the lifecycle becomes a managed program.

Continuous testing compresses the loop. Automated discovery and scanning run daily. Manual tests focus on changes. The lifecycle still applies, but phases 3 through 5 are partly automated.

Threat-informed testing starts from intelligence. CISA Known Exploited Vulnerabilities and FIRST EPSS guide which candidates to verify first. This makes prioritization evidence-based.

Purple teaming modifies phases 6 and 7. Exploitation is executed with the blue team watching, and detection gaps become findings alongside technical issues. See [[Red-Team-vs-Blue-Team-vs-Purple-Team]].

Governance tools track phase completion. A platform may record which assets were tested, which findings are open, and which are retested. The tester keeps a human journal because tools cannot capture judgment.

Quality assurance adds a review step before delivery. A senior tester checks that every finding has evidence and that limitations are stated. See [[Phase-Completion-Criteria]].

---

## 10. Common mistakes, decision points, and completion criteria

Common mistakes:

- Starting technical work before authorization.
- Treating phases as a one-way street and never revisiting earlier data.
- Exploiting an unverified scanner finding.
- Skipping evidence capture until after the test.
- Reporting without stating limitations.
- Marking a finding fixed without a retest.

Decision points:

- Is the current phase complete enough to advance?
- Does a new observation require returning to an earlier phase?
- Is a proof safe in the current environment?
- Is a targeted retest sufficient?

Completion criteria for this note:

1. Name all ten phases in order.
2. State the input and output of each phase.
3. Explain why the retest arrow returns to reconnaissance.
4. Walk through one of the three engagement examples.
5. Identify one mistake you are likely to make and how to avoid it.

---

## 11. Connection to Module 01

This note is the center of Module 01. It uses concepts from every fundamentals note and introduces every lifecycle note. The next notes expand pre-engagement, information gathering, attack surface, threat modeling, discovery, exploitation, post-exploitation, evidence, risk, reporting, retesting, ethics, workflow examples, and completion criteria.

Detailed phase work lives in later modules: `Rules-of-Engagement/`, `Reconnaissance/`, `Enumeration/`, `Vulnerability-Analysis/`, `Exploitation/`, `Privilege-Escalation/`, `Post-Exploitation/`, and `Reporting/`.

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](https://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-26.
- [FIRST CVSS v4.0](https://www.first.org/cvss/v4.0/) — FIRST, 2023. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
