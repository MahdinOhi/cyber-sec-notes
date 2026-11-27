---
title: TryHackMe
module: References and Resources
category: Courses
resource_type: course
difficulty: Beginner to Advanced
status: ACTIVE
last_verified: 2026-11-27
tags:
  - courses
  - tryhackme
  - labs
  - subscription
url: https://tryhackme.com/
related_modules:
  - "08-Penetration-Testing/"
  - "03-Network-Security/"
  - "14-Practical-Labs-and-CTFs/"
  - "06-Operating-System-Security/"
---

# TryHackMe

> [!info]+ Key idea
>
> TryHackMe is a browser-based cybersecurity training platform with guided rooms and learning paths. It has a free tier and a paid subscription. The fetched page states more than 1,400 hands-on labs and challenges, and a free join option.

---

## 1. Course record

| Field | Value |
|---|---|
| Course name | TryHackMe, a platform of rooms, challenges, and learning paths |
| Provider | TryHackMe |
| Official URL | https://tryhackme.com/ |
| Difficulty | Beginner to Advanced; paths are labelled easy, intermediate, and hard |
| Prerequisites | Browser access and basic IT literacy. Some paths assume Linux and networking basics |
| Main topics | Security fundamentals, SOC work, penetration testing, web application testing, red teaming, defensive security, AI security, and certification preparation |
| Practical labs | The page states 1,400 plus hands-on labs and challenges with new content added weekly |
| Programming languages | No single language is required. Scripting helps in later paths |
| Estimated duration | `not verified` for individual rooms or paths |
| Price or access model | Free tier plus paid subscription. The page shows a free join option and refers to premium content. Exact subscription price: `not verified` |
| Certificate availability | A certifications area is shown on the page. Exam rules and prices: `not verified` |
| Last verified | 2026-11-27 |
| Relevant vault modules | `08-Penetration-Testing/`, `03-Network-Security/`, `14-Practical-Labs-and-CTFs/`, `06-Operating-System-Security/` |
| Recommended learning order | Pre Security or Cyber Security 101, then SOC Level 1 or Jr Penetration Tester, then a specialisation |

The page lists learning paths including Cyber Security 101, Pre Security, SOC Level 1, Jr Penetration Tester, Offensive Pentesting, Web Application Pentesting, Red Teaming, Defending Azure, Advanced Endpoint Investigations, Security Engineer, and DevSecOps. Some are marked new in 2026. Path contents are `not verified` beyond the labels shown.

---

## 2. Platform model

TryHackMe organises learning into three layers.

- Rooms are individual lessons or challenges. A room usually combines short reading with tasks.
- Learning paths order rooms around a role or skill.
- Competitive events and certifications provide extra practice and formal assessment.

The browser-delivered machine is a major convenience. The page states that learners can access a machine with security tools through the browser. That removes most local setup. A learner still needs a stable internet connection.

> [!warning+] Free tier versus subscription
>
> The home page offers a free join and refers to free rooms. It also refers to premium content and a subscription. The exact boundary between free and premium is `not verified` here. Check the live pricing page before assuming a path is free.

---

## 3. Prerequisites and audience

The platform is designed for complete beginners. Pre Security and Cyber Security 101 are the named entry paths. A learner should still bring the following habits.

- Write notes outside the platform.
- Record each command and its purpose.
- Keep a separate list of failed attempts.
- Stop and read a vault note when a term is unclear.

For a learner coming from theory study, the first rooms will feel easy. The value appears in later paths where several tools and ideas must be combined.

---

## 4. Main topics

The visible paths cover three broad directions.

- Defensive. SOC Level 1, Defending Azure, Advanced Endpoint Investigations, and Security Engineer.
- Offensive. Jr Penetration Tester, Offensive Pentesting, Web Application Pentesting, Red Teaming, and CompTIA Pentest+ preparation.
- Emerging. AI Security, DevSecOps, and AI upskilling material.

Mapping to the vault is direct.

- Offensive paths map to `08-Penetration-Testing/`.
- SOC paths map to `03-Network-Security/` and `09-Digital-Forensics/`.
- Web paths map to `07-Web-Security/`.
- Linux and tool work maps to `05-Linux-and-Ethical-Hacking-Tools/`.

Use the vault notes for mechanism explanations. Use the rooms for repetition and pace.

---

## 5. Practical labs and exercises

Rooms are the core product. A guided room introduces a tool or concept and asks the learner to complete tasks. A challenge room gives less guidance. The page states exercises in every lesson and network simulations built from real-world scenarios.

Recommended lab routine.

1. Read the matching vault note before the room.
2. State the room objective in one sentence.
3. Complete tasks without searching for answers.
4. Record one error and the command that fixed it.
5. Write a short conclusion that names the underlying mechanism.

All activity stays inside the platform's lab networks. Do not reuse a technique from a room on a real system without explicit authorization. The vault's ethical boundary applies to every room and every CTF.

---

## 6. Programming languages and tools

The platform supplies tools in the browser environment. Linux commands, networking utilities, and basic scripting appear often. Python and Bash are the most useful languages for later rooms. PowerShell appears in Windows-focused paths.

No language version is verified here. Use the versions described inside each room. Label any local reproduction as `NOT_TESTED` unless it was actually run.

---

## 7. Duration and pacing

The home page states no duration. Record the value as `not verified`. Room length varies widely, and subscription access affects how fast a learner can progress.

A sustainable plan is three rooms per week with one vault note read before them. Add a review day every fourth week. The [[Learning-Guide-TryHackMe]] note in this folder gives a longer sequence.

---

## 8. Certificate and credential options

The page has a certifications area and mentions certification preparation paths. No exam price, passing rule, or renewal policy is stated on the home page. Those values are `not verified`.

Keep the categories distinct.

- Room completion is practice.
- A path completion record is a learning artifact.
- A certification requires a separate exam under separate rules.

---

## 9. How this platform supports the vault

- `08-Penetration-Testing/` supplies methodology, rules of engagement, and reporting structure.
- `03-Network-Security/` supplies attack and defense theory.
- `05-Linux-and-Ethical-Hacking-Tools/` supplies command-level tool knowledge.
- `14-Practical-Labs-and-CTFs/` supplies local lab exercises that match room topics.
- `09-Digital-Forensics/` supports the defensive and incident paths.

Use path text for vault modules outside this domain.

---

## 10. Recommended learning order

1. Complete Pre Security and read the matching `01-Networking-Fundamentals/` notes.
2. Complete Cyber Security 101 and write a vocabulary list.
3. Choose one direction: SOC Level 1 for defense or Jr Penetration Tester for offense.
4. Pair each room with a vault note before attempting it.
5. Add Web Application Pentesting after the basic web notes in `07-Web-Security/`.
6. Follow [[Learning-Guide-TryHackMe]] for the full staged route.

---

## 11. Limitations and verification notes

- The URL was fetched successfully on 2026-11-27. Lab count, free join, and path labels come from that page.
- Prices, exact free and premium boundaries, durations, and certificate rules are `not verified`.
- Content is added weekly, so path labels may change.
- No walkthroughs or paid material are reproduced here.

---

## Room journal format

A room combines reading and tasks. The reading is easy to revisit; the reasoning is not. Keep one short journal entry per room.

- Objective in one sentence.
- Three commands or actions that mattered.
- One error and its exact message.
- One vault note that explains the mechanism.
- One sentence on what the room did not teach.

The last line matters. It identifies the next vault note to read. A learner who finishes a room and cannot name a gap has probably followed steps without understanding them.

## Common mistakes

- Completing easy rooms repeatedly for streaks. Streaks measure consistency, not learning.
- Searching for a walkthrough at the first difficulty. Struggle is the useful part.
- Ignoring free rooms in favour of paid paths. The free content is sufficient for a long time.
- Reusing a lab credential on another service. Treat every captured value as temporary.
- Skipping the report. Rooms rarely require a written finding, so the learner must add that step.

## Worked example: one enumeration room

A learner works on a room that asks for open services.

1. Read the scanning notes in `05-Linux-and-Ethical-Hacking-Tools/Scanning-and-Enumeration/`.
2. Write the scope from the room description before scanning.
3. Run one narrow scan and record the output.
4. Explain one discovered port in your own words, including the service and its usual role.
5. Form one hypothesis about the weakest service and state why.
6. Test the hypothesis with a single action.
7. Write the journal entry, including the failed hypothesis.

The hypothesis line turns a scan into reasoning. Without it, the learner only collects port numbers.

## Free-first planning

Start with the free tier and record which rooms are available. When a desired path is locked, check the live page before assuming the whole path is premium. The fetched home page did not state the exact boundary, so any claim about a specific room is `not verified`.

A free-first learner can cover networking, Linux, web fundamentals, and basic security using the platform's free rooms plus the vault. That is enough for most beginner goals.

## Choosing an offensive or defensive direction

Offensive paths build enumeration, exploitation, and reporting. Defensive paths build log analysis, detection, and investigation. Both need the same base: networking, Linux, and HTTP.

Choose one direction for six to eight weeks. Then sample the other. A learner who switches every week builds familiarity with both and competence in neither. The vault's `08-Penetration-Testing/` and `03-Network-Security/` folders provide the theory for either choice.

## A second worked example: an alert triage room

A defensive learner works on an alert about a suspicious login.

1. Read the alert triage notes in `03-Network-Security/Network-Defenses/`.
2. Write the difference between an alert and an incident in one sentence.
3. Record the first three questions to ask about the alert.
4. Find the source data in the room and copy one relevant line.
5. Separate what the line shows from what it suggests.
6. State one additional source that would corroborate the finding.
7. Write the triage note with observation, interpretation, and action.

The fifth step is the core of defensive work. An alert is a claim. Evidence supports or rejects it. A learner who writes interpretation as fact will produce poor reports.

## Rechecking this note

The home page states a lab count of more than 1,400 and a weekly content cadence. Both are dated observations. Path labels change, and a path that was beginner-friendly in one quarter may be restructured later.

Check the live pricing page for the free and premium boundary and for subscription cost. Record `not verified` where the page is silent. Do not infer a price from a promotional banner.

## References

- [TryHackMe](https://tryhackme.com/) — Accessed 2026-11-27.
