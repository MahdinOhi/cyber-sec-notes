---
title: Engagement Workflow Examples
aliases:
  - PT Engagement Examples
  - Sample Engagement Walkthroughs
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

# Engagement Workflow Examples

> [!info]+ Key idea
>
> Workflow examples show how the lifecycle adapts to different targets and constraints. Each fictional engagement applies the same ten phases with different inputs, decisions, and outputs. Study the patterns, not the invented addresses.

> [!warning]+ Authorization boundary
>
> Every example below is fictional and uses invented lab addresses. Do not reproduce the actions against real systems. Use your own isolated lab and written permission for any real engagement.

---

## 1. Why examples matter

The lifecycle in [[Penetration-Testing-Lifecycle]] describes phases in the abstract. Examples show how the phases connect in practice. They teach decision points that a list cannot: what to do when a discovered asset is out of scope, when to stop, and how a limitation changes a report.

This note presents four fictional engagements. All data is invented. No real result is claimed. Each example includes the phase flow, inputs, outputs, decisions, and completion criteria.

---

## 2. Example A: external black-box web test

Context: a small company authorizes a test of its public website. The tester receives one domain and a signed scope. No accounts are provided. The test type is external, black box, web target.

Phase flow:

1. Pre-engagement: the tester confirms the client owns the domain and agrees on a two-day window.
2. Scope and rules: the scope names the exact domain and subdomains discovered from approved sources. Social engineering and denial of service are prohibited.
3. Information gathering: the tester collects DNS records and certificate names for the domain.
4. Attack surface: the tester maps the web host, paths, and HTTP methods.
5. Vulnerability discovery: the tester sends harmless inputs and observes error handling.
6. Exploitation: the tester proves unauthenticated access to one test path.
7. Post-exploitation: the tester documents what the path reveals, without expanding.
8. Evidence: the tester captures the request and response with timestamps.
9. Reporting: the report states the black-box limitation and rates the finding with CVSS v4.0.
10. Retest: after the fix, the tester repeats the request and records a denial.

Decision points: whether a discovered subdomain is in scope; whether a test input is harmless; whether the limitation is clearly stated.

Completion criteria: every discovered asset was classified as in or out of scope; one finding was verified with evidence; the report states that internal issues may be missed.

```mermaid
flowchart TD
  A["Domain and scope"] --> B["DNS and certificate data"]
  B --> C["Web host and paths"]
  C --> D["Harmless input testing"]
  D --> E["Unauthenticated access proof"]
  E --> F["Evidence capture"]
  F --> G["Report with limitation"]
  G --> H["Retest after fix"]
```

The diagram shows the flow from a domain to a verified retest. The limitation statement is part of the report.

---

## 3. Example B: internal gray-box network test

Context: a company grants a tester a standard user account and a lab network segment. The goal is to find excessive internal trust. The test type is internal, gray box, network target.

Phase flow:

1. Pre-engagement: the tester confirms the account is a realistic user and that the segment is approved.
2. Scope and rules: the scope names the segment and forbids access to other business units.
3. Information gathering: the tester reviews the provided network diagram.
4. Attack surface: the tester discovers live hosts and open internal services.
5. Vulnerability discovery: the tester identifies a file share readable by all users.
6. Exploitation: the tester reads a harmless test file from the share with the standard account.
7. Post-exploitation: the tester documents which hosts are reachable from this position, without moving further.
8. Evidence: the tester captures the share listing and the test file name.
9. Reporting: the report explains that a standard account reaches a sensitive internal share.
10. Retest: after permissions change, the tester repeats the read and records a denial.

Decision points: whether a discovered host belongs to an out-of-scope unit; whether reading the test file is harmless; whether reachability is documented without exploitation.

Completion criteria: all findings tied to the granted account; no out-of-scope host touched; retest confirms the permission change.

---

## 4. Example C: cloud configuration review

Context: a company grants read-only access to a lab cloud account. Provider notification is required. The test type is internal, gray box, cloud target.

Phase flow:

1. Pre-engagement: the tester confirms both client and provider authorization.
2. Scope and rules: the scope names the account and forbidden actions, such as changing resources.
3. Information gathering: the tester reads the shared responsibility boundary and inventories identities.
4. Attack surface: the tester maps storage, roles, and network security groups.
5. Vulnerability discovery: the tester identifies a storage policy with a broad wildcard.
6. Exploitation: the tester verifies exposure by reading a harmless test object placed in the lab bucket from an unauthenticated context.
7. Post-exploitation: the tester records what the policy would allow, without extracting real data.
8. Evidence: the tester captures the policy text and the response.
9. Reporting: the report assigns the finding to the customer side and recommends narrowing the policy.
10. Retest: after the policy change, the tester repeats the read and records a denial.

Decision points: whether an action is allowed by provider policy; whether a test object is harmless; whether a finding belongs to the provider or customer.

Completion criteria: no real data accessed; provider rules followed; each finding assigned to the correct owner.

---

## 5. Example D: purple team detection exercise

Context: an organization wants to improve detection. The tester and the blue team work together in a lab. The test type is internal, gray box, with a purple team goal.

Phase flow:

1. Pre-engagement: the tester and defenders agree on objectives and a safe technique list.
2. Scope and rules: the scope names the lab endpoints and forbids real persistence.
3. Information gathering: the tester identifies the systems and log sources.
4. Attack surface: the tester maps the endpoint and its telemetry.
5. Vulnerability discovery: not the main goal; the team selects techniques from MITRE ATT&CK.
6. Exploitation: the tester executes a harmless technique, such as a test process on a lab endpoint.
7. Post-exploitation: the tester records what the blue team observed.
8. Evidence: both teams capture logs and alert records.
9. Reporting: the report lists detection gaps and tuned rules, not only technical findings.
10. Retest: the technique is repeated after tuning to confirm the alert now fires.

Decision points: which techniques are safe; how much the blue team knows in advance; what counts as a detection.

Completion criteria: each technique has a detection result; gaps have proposed rules; a retest confirms improvement.

See [[Red-Team-vs-Blue-Team-vs-Purple-Team]] for the roles.

---

## 6. Comparing the workflows

| Example | Position | Box | Target | Main output |
|---|---|---|---|---|
| A | External | Black | Web | Unauthenticated access finding |
| B | Internal | Gray | Network | Excessive internal trust finding |
| C | Internal | Gray | Cloud | Policy misconfiguration finding |
| D | Internal | Gray | Detection | Detection gaps and tuned rules |

The table shows that the lifecycle stays constant while position, box, and target change. The outputs match the goals. A tester who learns these four patterns can adapt to most engagements.

---

## 7. Depth level 1: fundamentals in practice

A beginner should practice by writing one-page workflow records for each example. Use the ten phases as headings and fill in the input, output, and decision for each. Do not add technical detail beyond what the fictional example provides.

A simple record skeleton:

```text
ENGAGEMENT: fictional name
Type: position, box, target
Goal: one sentence

For each phase:
  Input:
  Action:
  Output:
  Decision point:
  Complete when:
```

Expected output: four one-page records. Interpretation: the patterns become familiar. Limitation: paper exercises do not build tool skill. Defensive relevance: clear planning improves real tests.

---

## 8. Depth level 2: core theory

Workflows illustrate several ideas.

Phase order is stable, but depth varies. A cloud test may spend little time on port scanning and more on policy review. A purple team exercise may spend little time on reporting technical findings and more on detection.

Limitations are part of the output. Each example states what was not tested. This is a professional habit.

Inputs determine outputs. If no account is provided, the test cannot find account-based issues. If read-only access is granted, the test cannot verify write permissions directly.

Retest closes the loop. Every example ends with a focused repeat after a change. This is the arrow from retest back to reconnaissance in [[Penetration-Testing-Lifecycle]].

---

## 9. Depth level 3: technical internals

Each workflow uses specific technical mechanisms.

Example A uses DNS and certificate data, HTTP requests, and response analysis. Example B uses host discovery, protocol enumeration, and file permission checks. Example C uses identity policy documents and object storage reads. Example D uses endpoint telemetry and log correlation.

The mechanism determines the evidence. Web tests produce request and response pairs. Network tests produce command output. Cloud tests produce policy text and API responses. Purple team tests produce logs and alert records.

The mechanism also determines safety. Harmless proofs are chosen to match the mechanism: a read instead of a write, a test object instead of real data, a benign process instead of persistence.

---

## 10. Depth level 4: practical implementation in a lab

Exercise: reconstruct Example B in a home lab.

Step 1, create two virtual machines on an internal network: one file server and one tester machine.

Step 2, create a standard user account and a harmless test file on a share.

Step 3, follow the ten phases with a one-page record for each.

Step 4, capture evidence for the share read.

```bash
# Purpose: list a lab share with the standard account.
smbclient //192.168.230.10/labshare -U LAB_STANDARD_USER -c ls
```

Expected output: a directory listing with the test file. Interpretation: the share is readable. Common errors: authentication failure. Limitation: a lab share is not a production share. Defensive relevance: review share permissions regularly. Tool documentation is in `05-Linux-and-Ethical-Hacking-Tools/`.

Step 5, change the permissions, repeat the read, and record the denial as the retest result.

> [!important]+ Illustrative output
>
> The output described is illustrative. Run the commands in your isolated lab and record real results.

---

## 11. Depth level 5: advanced practice

At an advanced level, workflows combine. A full assessment may include an external web test, an internal network test, a cloud review, and a purple team exercise. The tester builds one narrative from all sources.

Workflow templates standardize planning. A team uses the same record structure for every engagement, which makes review and estimation easier.

Change management handles surprises. If a discovered asset changes scope, a written request updates the rules. If the environment changes mid-test, the workflow is adjusted and recorded.

Metrics compare workflows over time. Time per phase, findings per phase, and retest pass rate reveal where the process improves.

---

## 12. Common mistakes, decision points, and completion criteria

Common mistakes:

- Reusing a workflow without adapting it to the target.
- Ignoring the goal and following a checklist blindly.
- Omitting limitations from the output.
- Skipping the retest.
- Treating fictional addresses as real targets in practice.

Decision points:

- Which position, box, and target fit the goal?
- What input does each phase need?
- Which decisions require client approval?
- What counts as completion?

Completion criteria for this note:

1. Describe the four example workflows.
2. Explain why the lifecycle stays constant.
3. Reconstruct one example in a lab.
4. State one limitation for each example.

---

## 13. Connection to Module 01

This note applies [[Penetration-Testing-Lifecycle]] and the fundamentals and lifecycle notes together. It uses [[Types-of-Penetration-Testing]], [[Black-Box-Testing]], [[Gray-Box-Testing]], [[Internal-vs-External-Penetration-Testing]], [[Cloud-Penetration-Testing]], and [[Red-Team-vs-Blue-Team-vs-Purple-Team]]. Practical scenarios are in Module 10 (`Practice-Scenarios/`) by path text.

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](https://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-26.
- [Cloud Security Alliance Cloud Controls Matrix](https://cloudsecurityalliance.org/research/cloud-controls-matrix/) — Cloud Security Alliance. Accessed 2026-11-26.
