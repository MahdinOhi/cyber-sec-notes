---
title: Physical Security Assessment
aliases:
  - Physical Penetration Test
  - Physical Security Testing
tags:
  - penetration-testing
  - methodology
  - fundamentals
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Methodology
difficulty: beginner
---

# Physical Security Assessment

> [!info]+ Key idea
>
> A physical security assessment tests controls that protect people and places: fences, locks, badges, guards, and cameras. Because it involves real-world presence and safety, it needs separate written authorization, a safety plan, and close coordination with the client.

> [!warning]+ Authorization boundary
>
> Never test a real facility without explicit written permission and a named escort or contact. This note describes methods and a tabletop lab only. Do not trespass, tailgate, or bypass locks at a real site.

---

## 1. Definition and scope

A physical security assessment evaluates the controls that protect a facility and its occupants. It is also called a physical penetration test when it includes attempting to bypass controls.

A typical engagement covers:

- Perimeter barriers such as fences and walls.
- Entry points such as doors and gates.
- Badge and access control systems.
- Security guards and reception procedures.
- Surveillance cameras and monitoring.
- Server rooms and sensitive areas.
- Equipment disposal and document handling.

The output is a report of physical control gaps with a safety plan and remediation. Standards include NIST SP 800-115 for testing process and guides from physical security organizations.

> [!note+] Safety first
>
> Physical tests carry real risk. A tester must never endanger people, break laws, or damage property. Many engagements use a tabletop exercise or a controlled walkthrough instead of covert entry. The method must be agreed in writing.

---

## 2. Why physical testing exists

A strong digital defense can be bypassed by walking through an open door. An attacker who reaches a server room can connect a device directly. A tester who finds this gap gives the client evidence to fix it.

Physical testing also validates procedures. A badge system may be technically sound but useless if employees hold doors open for strangers. A guard may follow policy only when watched. Testing reveals the human factor.

A third reason is convergence. Modern facilities combine physical and digital systems. Badge readers, cameras, and alarms run on networks. A tester may find that a physical control has a digital weakness. See [[Network-Penetration-Testing]] and [[Cloud-Penetration-Testing]] for related systems.

---

## 3. The assessment process

```mermaid
flowchart TD
  A["Separate written authorization"] --> B["Safety and legal review"]
  B --> C["Tabletop planning with client"]
  C --> D["Observe perimeter and entry points"]
  D --> E["Review badges and procedures"]
  E --> F["Evaluate cameras and logging"]
  F --> G["Verify findings safely"]
  G --> H["Report with remediation"]
```

The diagram begins with authorization and safety. No physical action happens before these are complete.

Inputs and outputs:

- Input: written permission, site map, named contacts, and a safety plan.
- Observation output: a list of controls and their observed state.
- Finding output: gaps with evidence and risk.
- Final output: a report and a remediation plan.

Dependencies: client escort, agreed test windows, and emergency contacts. Decision points include whether a test is overt or covert and which areas are allowed.

---

## 4. Depth level 1: fundamentals

A beginner can practice with a tabletop exercise rather than a real site. Build a simple floor plan on paper and walk through scenarios.

Scenario: an unrecognized person approaches the entrance and asks to enter. Questions to consider:

- Does a guard or receptionist challenge them?
- Is a badge required?
- Is the visitor logged?
- Is an escort assigned?

This exercise teaches the logic without physical risk. It is the recommended lab for this topic.

A simple checklist in a text file can structure the exercise:

```text
PHYSICAL ASSESSMENT TABLETOP CHECKLIST
1. Define the facility boundary on the map.
2. List all entry points.
3. Name the control at each entry point.
4. State the expected procedure.
5. Record what would happen if the control failed.
6. Note who must be notified.
```

Explanation: the checklist turns observation into repeatable evidence. Expected output: a written map with notes. Interpretation: gaps appear where no control or no procedure exists. Limitation: a tabletop cannot prove real behavior. Defensive relevance: regular walkthroughs improve readiness.

---

## 5. Depth level 2: core theory

Physical testing rests on several ideas.

Layers of control. A secure facility uses multiple layers: perimeter, building entry, internal doors, and room access. Each layer should slow or detect an intruder. A single strong lock is not enough.

Deterrence, detection, and response. Controls either discourage an attack, notice it, or respond to it. Cameras deter and detect. Guards respond. A gap in any category matters.

Tailgating. Following an authorized person through a door without credentials. This is a common weakness because people hesitate to challenge strangers.

Social engineering. Manipulating a person into granting access or information. Any such test requires separate authorization; see [[Professional-Ethics-and-Legal-Responsibilities]].

Convergence. Physical systems connect to networks. A badge controller with a default password is a digital and physical finding at once.

---

## 6. Depth level 3: technical internals

Several internals matter.

Access control systems. Badge readers connect to a controller that checks permissions against a database. An administrator console may be reachable from the network. A tester reviews whether management interfaces are segmented and authenticated.

Cameras. IP cameras stream video over the network. Default credentials and exposed management interfaces are common issues. A tester checks whether cameras are on a separate network and whether recordings are protected.

Alarms and sensors. Door contacts and motion sensors report to a monitoring system. A tester checks whether alerts are logged and acted upon.

Locks and hardware. Mechanical locks have different security levels. A tester observes whether high-value areas use stronger locks and whether keys are managed.

Lighting and sightlines. Good lighting and clear visibility support detection. A tester notes dark or hidden areas near entry points.

Evidence handling. Physical findings may include photographs. The tester follows client rules on what may be photographed and where images are stored. See [[Evidence-Collection]].

---

## 7. Depth level 4: practical implementation in a lab

Recommended lab: a tabletop exercise plus a controlled walkthrough of a space you control, such as a home office or a lab room.

Step 1, draw a simple map of the space.

```text
LAB MAP
North wall: window
East wall: main door with lock
South wall: internal door
Assets: lab server in locked cabinet
```

Step 2, list controls for each boundary. For the main door, note the lock type. For the window, note whether it locks. For the cabinet, note the lock.

Step 3, run a tabletop scenario: a visitor asks to enter. Record the expected procedure and what happens if it is skipped.

Step 4, write a finding. Example: the lab server cabinet uses the same key as the main door, so one key compromise exposes the asset. Remediation: use a separate, restricted key or a badge-controlled cabinet.

> [!important]+ No real covert entry
>
> This lab uses observation and reasoning only. Do not attempt to bypass locks or enter spaces without permission. The educational goal is understanding control layers and documentation.

---

## 8. Depth level 5: advanced practice

At an advanced level, physical assessment integrates with red team operations. A tester may be authorized to attempt controlled entry under strict rules: named targets, time limits, a safety observer, and a stop word. Every detail is agreed in writing.

Social engineering authorization is separate. Phone, email, and in-person pretexts affect real people and must be tightly scoped. Many organizations prohibit them. The tester follows the rules exactly.

Reporting includes the test conditions: time of day, weather, staffing level, and whether guards were informed. These conditions affect the result. A finding that succeeded at 3 a.m. may not succeed at noon.

Remediation covers both hardware and procedure. Adding a camera helps only if someone watches it. Training staff to challenge strangers often yields the biggest improvement.

Legal and ethical care is paramount. Trespass, disorderly conduct, and privacy laws apply. A tester works with the client's legal team and local authorities where required.

---

## 9. Common mistakes, decision points, and completion criteria

Common mistakes:

- Testing a facility without written permission.
- Endangering people or damaging property.
- Ignoring the human procedure layer.
- Photographing areas the client did not allow.
- Reporting a physical gap without a safe fix.
- Combining social engineering into a physical test without separate authorization.

Decision points:

- Is the test overt, covert, or tabletop?
- Which areas are in scope?
- Are photographs allowed?
- What is the stop condition?

Completion criteria for this note:

1. Name three physical control layers.
2. Explain deterrence, detection, and response.
3. Describe a safe tabletop lab.
4. State why authorization must be separate.

---

## 10. Connection to Module 01

This note is the physical target view from [[Types-of-Penetration-Testing]]. It connects to [[Wireless-Penetration-Testing]], [[Red-Team-vs-Blue-Team-vs-Purple-Team]], [[Professional-Ethics-and-Legal-Responsibilities]], and [[Evidence-Collection]].

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [NIST Special Publication 800-53, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-26.
- [CIS Controls](https://www.cisecurity.org/controls) — Center for Internet Security. Accessed 2026-11-26.
- [ASIS International Security Standards](https://www.asisonline.org/) — ASIS International. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](https://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
