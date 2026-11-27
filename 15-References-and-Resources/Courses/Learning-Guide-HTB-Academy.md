---
title: Learning Guide HTB Academy
module: References and Resources
category: Courses
resource_type: learning-guide
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - learning-guide
  - hack-the-box
  - penetration-testing
  - certifications
url: https://academy.hackthebox.com/
related_modules:
  - "05-Linux-and-Ethical-Hacking-Tools/"
  - "08-Penetration-Testing/"
  - "11-Identity-and-Access-Management/"
  - "14-Practical-Labs-and-CTFs/"
---

# Learning Guide HTB Academy

> [!info]+ Key idea
>
> This guide sequences Hack The Box Academy modules into a job-role program. It starts with fundamentals, adds scripting, then follows one role path. Each stage pairs the module with vault notes and a written deliverable.

---

## 1. Guide purpose and scope

Hack The Box Academy has many modules, skill paths, and job-role paths. The fetched page lists modules such as Linux Fundamentals, Windows Fundamentals, Introduction to Networking, and Introduction to Web Applications. It also lists job-role paths for penetration tester and SOC analyst.

A learner who starts with an advanced module will hit unfamiliar assumptions immediately. This guide builds the base first and then allows specialisation.

The plan has eleven stages. It uses the free start where possible and adds paid access only when a chosen path requires it. Certification bundles were listed at $490 and $1,260 on 2026-11-27. Treat those as dated observations.

Three rules apply.

- Read the vault note before the Academy module.
- Complete the module exercises before the skills assessment.
- Write a short report after every module, even when no report is required.

---

## 2. Prerequisites and preparation

The Fundamental modules are designed for beginners. A learner should still prepare a workspace.

- A browser able to run the in-browser Pwnbox, or a local Kali-style virtual machine.
- A note file per module.
- A snapshot or clean state before each exercise.

The page states that Pwnbox removes infrastructure and tool requirements. If local lab work is preferred, the vault's `05-Linux-and-Ethical-Hacking-Tools/` notes define the tool baseline.

> [!note]+ Local versus in-browser
>
> Use one environment consistently. Switching between Pwnbox and a local virtual machine creates path and version confusion. Choose one for the whole guide.

---

## 3. Resources used

| Resource | Role | Access |
|---|---|---|
| Hack The Box Academy modules and paths | Guided training | Free start plus paid access |
| `05-Linux-and-Ethical-Hacking-Tools/` | Command and tool theory | Local vault notes |
| `08-Penetration-Testing/` | Methodology and reporting | Local vault notes |
| `11-Identity-and-Access-Management/` | Active Directory theory | Local vault notes |
| `14-Practical-Labs-and-CTFs/` | Local labs | Local vault labs |
| [[TryHackMe]] | Beginner practice before this guide | Free tier plus subscription |

---

## 4. Overall flow

```mermaid
flowchart TD
  A["Learning Process and Intro to Academy"] --> B["Linux and Windows Fundamentals"]
  B --> C["Networking and Web Requests"]
  C --> D["Bash and Python scripting"]
  D --> E["Information Security Foundations path"]
  E --> F{"Choose a role path"}
  F -->|Penetration Tester| G["Active Directory and web exploitation"]
  F -->|SOC Analyst| H["Detection and incident handling"]
  G --> I["Skills assessment and report"]
  H --> I
  I --> J["Certification decision"]
```

The branch at stage seven follows the platform's job-role structure. Choose one branch. The report at stage nine is required in both branches because professional security work always ends in documentation.

---

## 5. Stage-by-stage plan

### Stage 1: Learning Process and Intro to Academy

Goal: learn how the platform measures progress.

- Complete the two introductory modules shown on the catalog.
- Read `08-Penetration-Testing/Methodology/` overview notes.
- Write a personal rule for handling a stuck exercise.
- Deliverable: a one-page study contract with weekly hours and lab rules.
- Checkpoint: do you know where notes and assessments are stored?

### Stage 2: Linux Fundamentals

Goal: operate a Linux system from the shell.

- Complete the Linux Fundamentals module. The page listed 30 sections at verification.
- Read `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/` first.
- Record navigation, permissions, users, processes, and networking commands.
- Deliverable: a command sheet with purpose and one observed output.
- Checkpoint: can you create a file, change its permissions, and explain the result?

### Stage 3: Windows Fundamentals and command line

Goal: operate Windows without a graphical interface.

- Complete Windows Fundamentals and Introduction to Windows Command Line.
- Read `06-Operating-System-Security/Windows-Security/` notes.
- Record directory, user, and process commands.
- Deliverable: a Windows command sheet alongside the Linux one.
- Checkpoint: can you list users and explain what a local group does?

### Stage 4: Networking and web requests

Goal: understand the traffic that tools generate.

- Complete Introduction to Networking and Web Requests.
- Read `01-Networking-Fundamentals/` and `07-Web-Security/Web-Fundamentals/`.
- Draw one request path from browser to server and back.
- Deliverable: a labelled request and response diagram.
- Checkpoint: can you name three headers and explain each one?

### Stage 5: Scripting

Goal: automate simple tasks.

- Complete Introduction to Bash Scripting and Introduction to Python 3. The page listed 10 and 14 sections at verification.
- Read the relevant notes in `05-Linux-and-Ethical-Hacking-Tools/`.
- Write one script that parses a simple log file.
- Deliverable: the script with comments and a sample synthetic output. Label output as illustrative if it was not generated.
- Checkpoint: can you explain each line of your own script?

### Stage 6: Information Security Foundations

Goal: fill conceptual gaps before role paths.

- Complete the Information Security Foundations skill path. The page listed 12 modules at verification.
- Read `03-Network-Security/Security-Fundamentals/` and `12-Security-Standards-and-Frameworks/` overview notes.
- Keep a term list for every framework name encountered.
- Deliverable: a map from path topics to vault modules.
- Checkpoint: can you explain how a control differs from a vulnerability?

### Stage 7: Choose a role path

Goal: commit to one direction.

- Penetration tester branch: use the Penetration Tester job-role path. Read `08-Penetration-Testing/` in order.
- SOC analyst branch: use the SOC Analyst path. Read `03-Network-Security/Network-Defenses/` and `09-Digital-Forensics/Log-Analysis/`.
- Write the reason for the choice.
- Deliverable: a decision note with three learning goals.
- Checkpoint: can you list the three most important skills for your role?

### Stage 8: Specialised modules

Goal: deepen two technical areas.

- Penetration tester: complete Active Directory Enumeration and a web exploitation module. Pair with `11-Identity-and-Access-Management/Active-Directory/` and `07-Web-Security/`.
- SOC analyst: complete network traffic analysis and incident handling modules. Pair with `03-Network-Security/` and `09-Digital-Forensics/`.
- Deliverable: one technical write-up with root cause, evidence, and remediation.
- Checkpoint: can you explain the finding without naming the tool that found it?

### Stage 9: Skills assessment and report

Goal: work without guidance and document the result.

- Attempt the skills assessment for the chosen path.
- Follow the report structure in `08-Penetration-Testing/Reporting/`.
- Separate observed facts from interpretation.
- Deliverable: a two-page report with scope, findings, evidence, and remediation.
- Checkpoint: can a technical reader follow the report without seeing your screen?

### Stage 10: Review and consolidation

Goal: make the skill repeatable.

- Re-solve two exercises from earlier stages without notes.
- Rewrite the weakest write-up.
- List three topics that still need work.
- Deliverable: a final review with a next-step plan.
- Checkpoint: can you explain your role path to a beginner in five minutes?

### Stage 11: Certification decision

Goal: decide whether a credential is worth paying for.

- Read the certification descriptions on the platform.
- Compare requirements with your deliverables.
- Record the price shown on the verification date and recheck it before payment.
- Deliverable: a decision note that states what the credential proves and what it does not.
- Checkpoint: can you explain the difference between module completion and certification?

---

## 6. Weekly rhythm

Use two module sessions and one writing session per week. Deep modules may take several weeks. Do not rush a module to keep the calendar.

The platform page states that completed courses remain available. Treat that as an observed claim and recheck the current terms if long-term access matters.

---

## 7. Lab safety and ethics

The platform supplies lab infrastructure. Authorization does not extend beyond it.

- Use only the provided targets.
- Do not run module commands on a personal or work network.
- Store no real credentials in notes.
- Treat the rules-of-engagement notes in `08-Penetration-Testing/` as part of every exercise.
- If an exercise requires a report, write it honestly even when nobody grades it.

---

## 8. Deliverables and portfolio

The guide produces twelve artifacts: a study contract, two command sheets, a request diagram, a script, a foundations map, a decision note, a technical write-up, a report, a final review, and a certification decision note.

These are study records, not certifications. They are most valuable when they show failed attempts and corrections.

---

## 9. Assessment method

Use three checks per stage.

- Recall: answer the checkpoint without notes.
- Application: solve a similar exercise without guidance.
- Explanation: write the mechanism in plain English.

A module is complete when all three pass. A skills assessment is a checkpoint, not a teaching moment. Use it to find gaps.

---

## 10. Adaptations

Free-only route: complete the Fundamental modules and as many free modules as the current access tier allows. Substitute `14-Practical-Labs-and-CTFs/` for paid modules.

Structured route: follow the platform's Information Security Foundations path exactly, then choose a job-role path. This is the closest match to the platform's own design.

Certification route: use the guide to build fundamentals first. Then select the certification whose module list matches your completed work. Recheck prices and exam rules on the live page.

Defensive route: follow the SOC branch and add `09-Digital-Forensics/` labs. This avoids assuming that every learner wants an offensive path.

---

## 11. Limitations and verification notes

- The URL, module names, path names, Pwnbox, and certification prices were verified on 2026-11-27.
- Section counts and prices are a snapshot and may change.
- Subscription tiers and detailed exam rules are `not verified`.
- The stage order is this guide's design, not an official Academy curriculum.
- No module content or solutions are reproduced here.

---

## Common failure modes and fixes

- Failure: a module is finished but the paragraph connecting its sections cannot be written. Cause: sections were treated as tasks. Fix: write one sentence per section immediately after finishing it.
- Failure: exercises fail because commands behave differently locally and in Pwnbox. Cause: environment switching. Fix: choose one environment for the entire stage and record its version.
- Failure: the skills assessment exposes a large gap. Cause: exercises were completed without understanding. Fix: return to the module section that covers the gap and re-run its exercise from notes.
- Failure: the report feels artificial. Cause: no scope was written before the work. Fix: write scope first in every future exercise, even when nobody asks.
- Failure: study stops after the free fundamentals. Cause: no decision point. Fix: use stage seven as a deliberate branch and record the reason.

## Example four-week calendar

Week one: stages one and two. Complete the study contract and the Linux command sheet.

Week two: stage three and stage four. Produce the Windows command sheet and the request diagram. Re-run one Linux command from memory.

Week three: stage five. Write and test the log parsing script. Label output as illustrative if it was not generated.

Week four: stage six. Complete the foundations path entry modules and write the foundations map. At the end of week four, explain one foundation topic to another person using only the map.

The calendar front-loads fundamentals. This is deliberate. Role paths attempted earlier produce frustration and wasted paid access.

## Detailed checkpoint rubric

Each stage passes at three levels.

- Recall: answer the checkpoint without notes.
- Reproduction: run the exercise again from the written record, not from the module page.
- Explanation: write the mechanism in plain English and connect it to a vault module by path text.

The reproduction level catches environment mistakes. A learner who can only follow the module page does not own the skill yet.

## Adapting for different goals

For a junior analyst goal, follow the SOC branch and add `09-Digital-Forensics/` labs. Reduce time on binary exploitation.

For a web penetration testing goal, use the offense branch but add stages two through six of the PortSwigger guide. Academy gives structure; PortSwigger gives web volume.

For a certification goal, use stages one through nine before reading the certification module list. Compare the list with completed modules and pay only for the gap.

For a self-directed goal with no certificate, stop at stage nine. Stages ten and eleven are still useful as a review and a record of what was learned.

## Evidence of progress

Use four measures rather than module count.

- A module paragraph written without the module page open.
- An exercise reproduced from the lab record two days later.
- A technical write-up that names root cause, evidence, and remediation.
- A report with a clear scope statement.

Review the four measures every fourth week. If the module paragraph cannot be written, the learner is collecting sections rather than understanding them. Fix that before starting the next module.

## A second worked example: a traffic analysis module

A learner studies network traffic analysis.

1. Read `03-Network-Security/Network-Defenses/` notes on monitoring and anomaly detection.
2. Write the difference between a packet and a flow in one sentence.
3. Open the module and identify the tool used for capture.
4. Capture a short session in the lab and record one observed protocol.
5. Predict what an anomaly would look like in that protocol.
6. Compare the prediction with the module's example.
7. Write a paragraph that separates observation from interpretation.

The comparison in step six is where theory meets evidence. A learner who cannot describe an anomaly has only learned where to click.

## Recovering from a long break

A break is not a reset. Return to the last module paragraph and read it. Re-run one exercise from that module from the written record. If it succeeds, continue to the next module. If it fails, reread the relevant vault note and repeat.

Do not re-enroll or restart the path. Restarting discards the record that makes recovery possible. The only reason to revisit an earlier stage is a failed reproduction.

## Verification of provider claims

Module counts, section counts, and certification prices were observed on 2026-11-27. All are dated facts. Recheck the module you plan to take and the certification you plan to buy.

The platform states that completed courses remain available. Treat that as an observed claim and confirm the current terms if long-term access matters. Keep `not verified` for anything the live page does not state.

## Final self-check

Before declaring the guide complete, answer five questions without notes.

- What is the difference between a module and a path?
- Why is scope written before an exercise?
- How does a skills assessment differ from a module exercise?
- What does the chosen certification prove and what does it not prove?
- Which vault module explains the technique you found hardest?

Write each answer in two or three sentences. Any answer that cannot be produced should point to a specific stage to revisit. The guide is complete when all five answers are clear and the final report from stage nine is readable by another person.

The report is the strongest evidence. A learner who can write scope, evidence, and remediation has the professional habit that the technical modules are meant to support.

## References

- [Hack The Box Academy](https://academy.hackthebox.com/) — Accessed 2026-11-27.
