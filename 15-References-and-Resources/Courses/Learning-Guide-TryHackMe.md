---
title: Learning Guide TryHackMe
module: References and Resources
category: Courses
resource_type: learning-guide
difficulty: Beginner to Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - learning-guide
  - tryhackme
  - labs
  - learning-paths
url: https://tryhackme.com/
related_modules:
  - "08-Penetration-Testing/"
  - "03-Network-Security/"
  - "05-Linux-and-Ethical-Hacking-Tools/"
  - "14-Practical-Labs-and-CTFs/"
---

# Learning Guide TryHackMe

> [!info]+ Key idea
>
> This guide turns TryHackMe rooms into a sequenced program. It covers a free-first route and an optional premium route. Each stage names the vault notes to read first and the deliverable that proves the room was understood.

---

## 1. Guide purpose and scope

TryHackMe has more than 1,400 labs and many learning paths. That abundance creates a decision problem. A beginner can complete dozens of easy rooms without ever building a method. This guide fixes the order and adds reflection.

The plan has ten stages. It works with free rooms alone. A premium subscription can extend the later stages, but the fetched home page did not state the exact free and premium boundary. Check the live pricing page before paying.

Three rules apply throughout.

- Read the matching vault note before a room.
- Write the objective and one error for every room.
- Choose either offense or defense at stage five, not both at once.

---

## 2. Prerequisites and preparation

Before stage one, set up three things.

- A browser that can run the platform's in-browser machine, or a reliable internet connection.
- A note system with one file per room.
- A vocabulary list for terms that appear often.

The vault's `01-Networking-Fundamentals/` supplies the network vocabulary. `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/` supplies the shell vocabulary. Read those notes when a room uses a term that is unclear.

> [!note]+ No local install required
>
> The platform page states that learners can access a machine with security tools through the browser. That removes most setup. A local virtual machine is still useful for reviewing commands after a room.

---

## 3. Resources used

| Resource | Role | Access |
|---|---|---|
| TryHackMe rooms and paths | Guided practice | Free tier plus optional subscription |
| `01-Networking-Fundamentals/` | Network vocabulary | Local vault notes |
| `05-Linux-and-Ethical-Hacking-Tools/` | Command and tool fluency | Local vault notes |
| `08-Penetration-Testing/` | Methodology and reporting | Local vault notes |
| `03-Network-Security/` | Defensive concepts | Local vault notes |
| `14-Practical-Labs-and-CTFs/` | Local practice | Local vault labs |

---

## 4. Overall flow

```mermaid
flowchart TD
  A["Pre Security rooms"] --> B["Cyber Security 101"]
  B --> C["Linux and networking rooms"]
  C --> D["Introduction to tools"]
  D --> E{"Choose a direction"}
  E -->|Offense| F["Jr Penetration Tester path"]
  E -->|Defense| G["SOC Level 1 path"]
  F --> H["Web or red team specialisation"]
  G --> I["Detection and investigation"]
  H --> J["Review and report writing"]
  I --> J
```

The branch at stage five is deliberate. Offense and defense share fundamentals but diverge quickly. Pick one path, finish it, and then sample the other.

---

## 5. Stage-by-stage plan

### Stage 1: Pre Security

Goal: build vocabulary without pressure.

- Complete the Pre Security path rooms that are available on your access tier.
- Read `01-Networking-Fundamentals/Network-Basics/` first.
- Write a glossary of twenty terms with one-sentence definitions.
- Deliverable: the glossary.
- Checkpoint: can you explain what a port, protocol, and subnet are without looking?

### Stage 2: Cyber Security 101

Goal: understand the security field's structure.

- Complete Cyber Security 101 rooms.
- Read `03-Network-Security/Security-Fundamentals/` and `12-Security-Standards-and-Frameworks/` overview notes.
- Record the difference between a threat, vulnerability, risk, and control.
- Deliverable: a one-page concept map.
- Checkpoint: can you place a room's topic into one of the four categories?

### Stage 3: Linux and networking

Goal: become comfortable in a terminal.

- Complete beginner Linux and networking rooms.
- Read `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/`.
- Practise file navigation, permissions, process listing, and basic networking commands.
- Deliverable: a command sheet with purpose, syntax, and one observed output for each command.
- Checkpoint: can you find a file, inspect its permissions, and explain the result?

### Stage 4: Tools and web requests

Goal: understand the tools before using them against a target.

- Complete introductory tool and web request rooms.
- Read `05-Linux-and-Ethical-Hacking-Tools/Reconnaissance-Tools/` and `07-Web-Security/Web-Fundamentals/`.
- Record what each tool answers, not just its flags.
- Deliverable: a tool table with purpose, input, output, and limitation.
- Checkpoint: can you explain what an HTTP request contains and how a proxy changes it?

### Stage 5: Choose a direction

Goal: commit to one path for the next stages.

- Offense: start the Jr Penetration Tester path. Read `08-Penetration-Testing/Methodology/` first.
- Defense: start the SOC Level 1 path. Read `03-Network-Security/Network-Defenses/` first.
- Write one sentence that states why the direction was chosen.
- Deliverable: the decision note.
- Checkpoint: can you name three activities that belong to your chosen direction?

### Stage 6: Offense branch

Goal: practise a repeatable engagement process.

- Complete rooms mapped to reconnaissance, scanning, enumeration, and exploitation.
- Read `08-Penetration-Testing/` notes for each stage before the room.
- Keep a rules-of-engagement note from `08-Penetration-Testing/Rules-of-Engagement/`.
- Deliverable: a short engagement log for one room with scope, actions, findings, and remediation.
- Checkpoint: can you explain why scope is written before scanning?

### Stage 6 alternative: Defense branch

Goal: practise alert triage and investigation.

- Complete SOC rooms on logs, alerts, and common attacks.
- Read `09-Digital-Forensics/Log-Analysis/` and `03-Network-Security/Network-Defenses/`.
- Record the signal that detected the event and the evidence that confirmed it.
- Deliverable: an alert triage note with observation, interpretation, and action.
- Checkpoint: can you separate an observed fact from an assumption?

### Stage 7: Web or identity specialisation

Goal: deepen one technical area.

- Offense: complete Web Application Pentesting rooms and pair them with `07-Web-Security/`.
- Defense: complete detection or endpoint rooms and pair them with `06-Operating-System-Security/`.
- Add `11-Identity-and-Access-Management/` for rooms involving accounts and tokens.
- Deliverable: a vulnerability or detection write-up in your own words.
- Checkpoint: can you explain root cause, impact, and prevention without a template?

### Stage 8: Practice under time pressure

Goal: work without step-by-step guidance.

- Choose challenge rooms that are labelled harder than your comfort level.
- Allow a fixed time box, then stop and review regardless of outcome.
- Record what was tried and why it failed.
- Deliverable: a failure analysis with three lessons.
- Checkpoint: can you identify a wrong assumption rather than blaming the tool?

### Stage 9: Reporting

Goal: communicate findings clearly.

- Rewrite one engagement log as a short report for a technical reader.
- Use the structure in `08-Penetration-Testing/Reporting/`.
- Separate evidence from interpretation.
- Deliverable: a two-page report with an executive summary, findings, and remediation.
- Checkpoint: can a reader understand the impact without seeing your commands?

### Stage 10: Review and next step

Goal: consolidate and choose what comes next.

- Re-read all deliverables in order.
- Re-solve one room from stages three, six, and seven without notes.
- Decide the next provider: [[PortSwigger-Web-Security-Academy]] for web depth, [[Hack-The-Box-Academy]] for structured modules, or [[Open-Security-Training]] for systems depth.
- Deliverable: a final one-page progress review.
- Checkpoint: can you list three skills that were weak at the start and are now reliable?

---

## 6. Weekly rhythm

A practical week has three room sessions and one writing session. The writing session is where learning becomes permanent.

If time is scarce, do one room and one five-minute note. Consistency matters more than volume. The platform adds new content weekly, so there will always be more rooms. A fixed review habit prevents endless starting.

---

## 7. Lab safety and ethics

All rooms run inside TryHackMe lab networks. That authorization ends at the lab boundary.

- Do not scan or attack a system you do not own or have written permission to test.
- Use only the provided target addresses.
- Do not reuse lab credentials elsewhere.
- Keep the note file free of real personal data.
- If a room asks for behavior that would be unsafe outside a lab, record that boundary explicitly.

The vault's `08-Penetration-Testing/Rules-of-Engagement/` folder is the reference for scope and permission.

---

## 8. Deliverables and portfolio

The guide produces eleven artifacts: a glossary, a concept map, a command sheet, a tool table, a decision note, an engagement log or triage note, a technical write-up, a failure analysis, a short report, and a final review.

These artifacts are personal study records. They are not certifications and should not be presented as such. They are most useful when they show errors and corrections, because that is where learning is visible.

---

## 9. Assessment method

Use a three-part check for each stage.

- Recall: answer the checkpoint question without notes.
- Practice: solve one similar room without a walkthrough.
- Explanation: write the mechanism in plain English for a beginner.

If a stage fails twice, return to the vault note rather than searching for more rooms. The gap is theory, not exposure.

---

## 10. Adaptations

Free-only route: stay within the free tier. Confirm room availability on the live site before starting a stage. Substitute local labs from `14-Practical-Labs-and-CTFs/` when a room requires premium access.

Premium route: use the subscription only after stages one through four are complete. Paying early does not improve fundamentals.

Defensive route: follow the defense branch and add `09-Digital-Forensics/` labs. This suits learners who prefer evidence work over exploitation.

Exam route: use the path labelled for the target exam, but keep the vault notes in parallel. A preparation path is not the exam itself.

---

## 11. Limitations and verification notes

- The platform URL, lab count, free join, and path names were verified on 2026-11-27.
- The exact free and premium boundary, prices, and certificate rules are `not verified`.
- The ten-stage order is this guide's design, not an official TryHackMe curriculum.
- New paths appear often. Recheck before starting a stage that depends on a named path.
- No room solutions or walkthroughs are reproduced here.

---

## Common failure modes and fixes

- Failure: many rooms completed, little retained. Cause: no written reflection. Fix: enforce the five-minute note after every room and review the notes weekly.
- Failure: the same command is searched every time. Cause: no command sheet. Fix: keep one sheet per tool with purpose, syntax, and one example. Update it after each room.
- Failure: a room feels impossible. Cause: a missing prerequisite rather than a hard concept. Fix: identify the unknown term and read the matching vault note before trying again.
- Failure: offense and defense both feel unfinished. Cause: switching branches at stage five. Fix: finish one branch before sampling the other.
- Failure: a room is solved with a walkthrough and the result feels unearned. Fix: note the exact step that was copied, then re-solve the room without the walkthrough two days later.

A stuck learner should change method before changing platform. Switching from TryHackMe to another provider rarely fixes a missing prerequisite.

## Example four-week calendar

Week one: stages one and two. Complete the glossary and the concept map. Add five networking rooms.

Week two: stage three. Complete the Linux command sheet. Add two rooms on permissions and processes.

Week three: stage four. Complete the tool table and the request diagram. Add two web request rooms.

Week four: stage five decision and the first three rooms of the chosen branch. Write the decision note and the first engagement log or triage note.

At the end of week four, re-solve one room from week two without notes. If it fails, spend the next week on prerequisites rather than new rooms.

## Detailed checkpoint rubric

Each stage checkpoint passes at three levels.

- Recall: the learner answers the checkpoint in two or three sentences without notes.
- Application: the learner solves a similar room within one session without a walkthrough.
- Explanation: the learner writes the mechanism in plain English and names the vault note that supports it.

The explanation level is the one most often skipped. A learner who cannot explain a room to a beginner has collected an experience, not a skill.

## Adapting for different goals

For a SOC goal, follow the defense branch and add log analysis labs from `09-Digital-Forensics/`. Spend extra time on observation versus interpretation.

For a penetration testing goal, follow the offense branch and add the rules-of-engagement reading before stage six. Write a report for every engagement log.

For a cloud security goal, use stages one through four, then move to [[Learning-Guide-Microsoft-Learn]] or [[Google-Cloud-Skills-Boost]]. The platform provides a bridge, not cloud depth.

For a CTF goal, use stages one through three and then spend time in `14-Practical-Labs-and-CTFs/`. CTF success requires pattern recognition that comes from repeated short challenges.

## Evidence of progress

Progress cannot be measured by room count alone. Use four pieces of evidence instead.

- A command sheet that can be used without looking at the platform.
- A room solved twice, with the second solve faster and from notes.
- A written explanation of one mechanism that a beginner can follow.
- A short report with scope, evidence, and remediation.

Review these four items at the end of every fourth week. If none has improved, the current routine is producing activity rather than skill. Change the routine before adding more rooms.

## A second worked example: a web request room

A learner studies a room about HTTP requests.

1. Read the request and response notes in `07-Web-Security/Web-Fundamentals/`.
2. Write the purpose of method, path, header, and body in one sentence each.
3. Send one request in the room and copy the exact response.
4. Change one header and predict the response before sending it.
5. Compare the prediction with the observed response.
6. Explain the difference using the vault note.
7. Add the header to the personal command sheet with its observed effect.

The prediction step turns browsing into experimentation. A learner who only observes will remember the result of that one room. A learner who predicts and compares builds a rule that applies elsewhere.

## Recovering from a lost month

Study is rarely continuous. A month can disappear because of work, illness, or exhaustion. The recovery rule is simple: do not restart from the beginning.

Open the last journal entry and read it. Choose the stage that entry belongs to. Re-solve one room from that stage. If it succeeds, continue forward. If it fails, read one vault note and try again. Only after two failures should the learner return an entire stage.

Restarting from stage one after every break is a common cause of abandonment. It converts a short pause into a reason to quit.

## Verification of provider claims

The home page statements used in this guide were checked on 2026-11-27. Path labels, lab counts, and promotional wording change. Recheck the live page before building a paid plan.

Record any new price or access boundary with its date. Where the page is silent, keep `not verified`. This guide deliberately never states a subscription price because the fetched page did not provide one.

## References

- [TryHackMe](https://tryhackme.com/) — Accessed 2026-11-27.
