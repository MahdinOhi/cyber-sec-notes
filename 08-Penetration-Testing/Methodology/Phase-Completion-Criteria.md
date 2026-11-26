---
title: Phase Completion Criteria
aliases:
  - PT Phase Exit Criteria
  - Phase Exit Checklist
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

# Phase Completion Criteria

> [!info]+ Key idea
>
> A phase is complete when its required outputs exist and can be reviewed, not when the tester feels finished. Exit criteria define those outputs. They prevent skipped steps, weak evidence, and reports that overstate coverage.

> [!warning]+ Authorization boundary
>
> Completion checks must confirm that scope and authorization were respected in every phase. If any phase shows an unauthorized action, stop and escalate before continuing.

---

## 1. Definition and purpose

Completion criteria are the conditions that must be met before a phase is closed and the next begins. They are also called exit criteria. A phase that lacks its outputs is incomplete, even if work was done.

The purpose is quality control. A tester working alone can mistake activity for progress. Exit criteria provide an objective check: does the deliverable exist, is it accurate, and was it reviewed?

They also support estimation and handover. A team lead can see exactly what is done. A replacement tester can pick up from a defined boundary.

> [!note+] Relationship to other notes
>
> The full phase list is in [[Penetration-Testing-Lifecycle]]. Each phase note in Module 01 includes a short completion statement. This note consolidates them into a usable checklist.

---

## 2. Why this note exists

Without exit criteria, common failures appear: scanning before authorization, exploiting unverified findings, writing reports without evidence, and marking findings fixed without retest. Each failure is a phase that was never truly complete.

Exit criteria also protect the client. They ensure that limitations are stated and that findings are supported. A report that passes a checklist is more trustworthy.

---

## 3. General completion rules

Three rules apply to every phase:

1. Output exists. The required artifact is written or captured.
2. Output is accurate. A second check confirms it reflects what happened.
3. Scope was respected. No unauthorized action occurred.

If any rule fails, the phase stays open.

```mermaid
flowchart TD
  A["Phase work done"] --> B{"Output exists?"}
  B -->|No| C["Continue the phase"]
  B -->|Yes| D{"Output accurate?"}
  D -->|No| E["Correct the output"]
  D -->|Yes| F{"Scope respected?"}
  F -->|No| G["Stop and escalate"]
  F -->|Yes| H["Mark phase complete"]
```

The diagram shows three gates. A failure at any gate sends the tester back or stops the engagement.

---

## 4. Criteria per phase

### Phase 1: Pre-engagement and authorization

Complete when: written authorization exists; the client owner is identified; the goal is stated; the test type is chosen; deliverables and schedule are agreed.
Evidence: signed authorization and engagement record.
Common failure: verbal permission only.

### Phase 2: Scope and rules of engagement

Complete when: in-scope and out-of-scope assets are named; windows, rate limits, allowed techniques, contacts, and stop procedures are recorded; third parties are addressed.
Evidence: rules of engagement document.
Common failure: an out-of-list discovered asset has no rule.

### Phase 3: Information gathering

Complete when: sources are recorded; each item has a confidence level; no out-of-scope probing occurred; the map is sufficient to enumerate.
Evidence: intelligence map.
Common failure: active probing before passive collection.

### Phase 4: Enumeration and attack surface mapping

Complete when: every reachable service is recorded and interpreted; entry points are mapped; priorities are assigned; ambiguous results are noted.
Evidence: service inventory and attack surface map.
Common failure: treating a banner as confirmed without context.

### Phase 5: Vulnerability discovery and validation

Complete when: each candidate is validated or rejected; preconditions are recorded; false positives are logged; priority is assigned.
Evidence: validation record and false-positive log.
Common failure: reporting a scanner result without verification.

### Phase 6: Exploitation

Complete when: each attempted finding has a result; proofs are harmless; evidence is captured; non-exploitable results are recorded.
Evidence: proof artifacts.
Common failure: overstating impact or expanding access without authorization.

### Phase 7: Privilege and impact analysis

Complete when: environment and context are identified; reachability is documented; impact is stated without damage; artifacts are removed.
Evidence: impact map and lab snapshot restored.
Common failure: confusing reachability with access.

### Phase 8: Evidence collection

Complete when: every finding has linked evidence; timestamps and scope are recorded; sensitivity review passed; integrity recorded where required.
Evidence: evidence set and index.
Common failure: evidence captured after leaving the environment.

### Phase 9: Risk rating and reporting

Complete when: every finding has a CVSS v4.0 rating with rationale; business impact is written; limitations are stated; peer review is done; the report is delivered.
Evidence: delivered report and review record.
Common failure: outdated CVSS terms or vague remediation.

### Phase 10: Remediation and retest

Complete when: scope is confirmed; each finding has a status; evidence compares before and after; residual risk is recorded; the client receives the result.
Evidence: retest record.
Common failure: marking fixed without repeating the proof.

---

## 5. Depth level 1: fundamentals in practice

A beginner can use the criteria as a checklist for a lab test.

Step 1, print or copy the ten-phase list.
Step 2, after each phase, write one line stating which criterion is hardest for you.
Step 3, before writing the report, check that phases 1 through 8 are complete.
Step 4, after delivery, check phase 10.

Example record:

```yaml
phase_check:
  phase_1: "authorization written - complete"
  phase_2: "exclusions listed - complete"
  phase_3: "passive first - complete"
  phase_4: "every port interpreted - partial, 2 banners unclear"
  phase_5: "false positives logged - complete"
```

Objective: honest self-assessment. Expected output: a status per phase. Interpretation: partial phases need work before proceeding. Limitation: self-check is weaker than peer review. Defensive relevance: disciplined process reduces errors.

---

## 6. Depth level 2: core theory

Several ideas support exit criteria.

Deliverable orientation. A phase is defined by what it produces, not by time spent. Time estimates are secondary.

Verification. Completion should be checked by someone other than the author when possible. A peer catches blind spots.

Traceability. Each criterion links to an artifact. A reader can inspect the artifact rather than trust a claim.

Iteration. A phase may reopen. New information can send a tester back to enumeration. Completion is a snapshot, not a permanent state.

Honesty. A tester marks a phase partial rather than claiming completion. False completion damages trust and safety.

---

## 7. Depth level 3: technical internals

Technical artifacts make criteria concrete.

Authorization artifacts carry signatures and dates. Scope artifacts contain exact addresses and domains. Intelligence maps contain sources and confidence. Service inventories contain port states and versions. Validation records contain evidence references and preconditions. Proof artifacts contain requests and responses. Impact maps contain reachability notes. Evidence indexes contain hashes and timestamps. Reports contain CVSS vectors and business impact. Retest records contain status values.

Each artifact should be versioned. A change to a report after delivery creates a new version. The final version is the one the client received.

Mapping criteria to tools helps. A scanner output is not a validation record. A screenshot is not a full evidence set with context. A verbal confirmation is not a retest result.

---

## 8. Depth level 4: practical implementation in a lab

Exercise: apply the completion checklist to a lab test.

Step 1, run a small lab test covering phases 1 through 5 only.

Step 2, for each phase, write the output artifact.

Step 3, check each artifact against its criterion.

Step 4, mark any gap honestly.

```text
Phase 1 output: lab authorization note - present, signed
Phase 2 output: rules note - present, exclusions named
Phase 3 output: intelligence map - present, sources listed
Phase 4 output: port table - present, 1 port unexplained -> GAP
Phase 5 output: validation record - pending -> GAP
```

Expected output: a checklist with two gaps. Interpretation: do not proceed to exploitation until gaps are closed. Limitation: a lab test is simpler than a commercial engagement. Defensive relevance: process discipline transfers to real work.

---

## 9. Depth level 5: advanced practice

At an advanced level, completion criteria are embedded in workflow tools.

A testing platform tracks phases and blocks advancement until required artifacts are attached. This enforces discipline automatically.

Quality metrics measure completion. Average time per phase, rework rate, and number of late findings reveal process weaknesses.

Peer review gates are formal. A senior tester signs off on each phase. The signature records who accepted the output.

Retrospectives improve criteria. After an engagement, the team asks which phase was weakest and updates the checklist. Criteria evolve with experience.

Client acceptance is separate from internal completion. A phase can be internally complete but rejected by the client. The tester records the reason and reopens the phase.

---

## 10. Common mistakes, decision points, and completion criteria

Common mistakes:

- Marking a phase complete because time ran out.
- Treating a tool output as the required artifact.
- Skipping peer review under schedule pressure.
- Claiming full coverage without checking scope.
- Never reopening a phase when new data appears.

Decision points:

- Does the required artifact exist?
- Is it accurate and reviewed?
- Was scope respected?
- Does new information require reopening a phase?

Completion criteria for this note (self-check):

1. State the three general completion rules.
2. Give the output and common failure for phases 1, 5, 9, and 10.
3. Apply the checklist to a lab test.
4. Explain why completion is a snapshot, not permanent.

---

## 11. Connection to Module 01

This note closes Module 01. It applies to every phase described in [[Penetration-Testing-Lifecycle]] and every note in the module. It connects directly to [[Pre-engagement-Activities]], [[Vulnerability-Discovery]], [[Reporting-in-Penetration-Testing]], [[Retesting-and-Remediation-Verification]], and [[Engagement-Workflow-Examples]]. Later modules provide the detail behind each criterion.

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](https://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
- [CREST Penetration Testing Guide](https://www.crest-approved.org/resources/guides/) — CREST. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-26.
