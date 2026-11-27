---
title: Hack The Box Academy
module: References and Resources
category: Courses
resource_type: course
difficulty: Beginner to Advanced
status: ACTIVE
last_verified: 2026-11-27
tags:
  - courses
  - hack-the-box
  - labs
  - certifications
url: https://academy.hackthebox.com/
related_modules:
  - "05-Linux-and-Ethical-Hacking-Tools/"
  - "08-Penetration-Testing/"
  - "11-Identity-and-Access-Management/"
  - "14-Practical-Labs-and-CTFs/"
---

# Hack The Box Academy

> [!info]+ Key idea
>
> Hack The Box Academy is a guided training platform with modules, skill paths, job-role paths, and certifications. The fetched page states an in-browser pentesting VM, practical exercises, and certification bundles with prices shown at verification.

---

## 1. Course record

| Field | Value |
|---|---|
| Course name | Hack The Box Academy |
| Provider | Hack The Box |
| Official URL | https://academy.hackthebox.com/ |
| Difficulty | Beginner to Advanced. Modules are labelled Fundamental, Easy, Medium, and Hard |
| Prerequisites | Linux and networking basics for most modules. Fundamental modules start at zero |
| Main topics | Linux, Windows, networking, web applications, Active Directory, binary exploitation, forensics, defensive security, and programming for security |
| Practical labs | Interactive exercises and skills assessments. The page mentions a Pwnbox in-browser VM and real-world applications |
| Programming languages | Bash, Python, Go, C#, PowerShell, and assembly appear in module and path descriptions |
| Estimated duration | `not verified`. Module section counts are shown, but no time estimate is stated on the home page |
| Price or access model | Free start plus paid access. The page shows "Start for Free" and certification bundles. Exact subscription tiers: `not verified` |
| Certificate availability | Yes. Certification bundles were listed at $490 and $1,260 at verification, with the price depending on certification |
| Last verified | 2026-11-27 |
| Relevant vault modules | `05-Linux-and-Ethical-Hacking-Tools/`, `08-Penetration-Testing/`, `11-Identity-and-Access-Management/`, `14-Practical-Labs-and-CTFs/` |
| Recommended learning order | Fundamentals, Linux and networking, web requests, scripting, then a job-role path |

The page lists certifications including Certified Junior Cybersecurity Associate, Certified Penetration Testing Specialist, Certified Web Exploitation Specialist, Certified Defensive Security Analyst, and several expert-level certifications. It shows module counts such as 20 modules and 28 modules for some bundles. Prices are a snapshot from 2026-11-27 and may change.

> [!note]+ Price verification
>
> The $490 and $1,260 figures come directly from the fetched page and are tied to certification bundles, not to every module. Treat them as observed values with a date. Recheck before purchase.

---

## 2. Platform model

Academy has four building blocks.

- Modules are single subjects with sections and exercises.
- Skill paths group modules around a technique area.
- Job-role paths group modules around a role, such as penetration tester or SOC analyst.
- Certifications combine modules with an exam and a required report.

The page states that completed courses remain available, using the phrase "lifetime access to completed courses". Exact terms are `not verified`. The in-browser Pwnbox removes local setup, which is valuable for learners without a dedicated lab host.

---

## 3. Prerequisites and audience

A complete beginner can begin with the Fundamental modules. The visible list includes Learning Process, Intro to Academy, Linux Fundamentals, Windows Fundamentals, Introduction to Networking, Web Requests, and Introduction to Web Applications.

A learner who already has the vault's networking base can skip the introductory modules and start at a skill path. Useful prior knowledge includes the following.

- Navigate a Linux shell.
- Read an HTTP request.
- Understand an IP address and a port.
- Write a short script.

Those skills are covered in `05-Linux-and-Ethical-Hacking-Tools/` and `01-Networking-Fundamentals/`.

---

## 4. Main topics

The catalog is wide. The grouped clusters most relevant to this vault are the following.

- Foundations. Linux, Windows, macOS, networking, and web requests.
- Scripting. Bash, Python, C#, and PowerShell.
- Offensive. Penetration testing process, Active Directory enumeration, local privilege escalation, binary exploitation, and web exploitation.
- Defensive. Incident handling, network traffic analysis, and detection engineering.
- Specialised. Android fundamentals, Android forensics, hardware attacks, and AI foundations.

The page also shows preparation paths for CompTIA Security+, CREST certifications, and a Google Cybersecurity Certificate. These are preparation paths, not the exams themselves.

---

## 5. Practical labs and exercises

The Academy is built around interactive exercises. The page describes real-world applications and infrastructure, skills assessment exercises, and an in-browser VM. That makes it one of the most practice-dense providers in this folder.

Use a strict lab routine.

1. Read the vault note that explains the technique.
2. Read the module section and write the objective.
3. Run the exercise in Pwnbox or a local lab.
4. Record the command, the output, and the mistake.
5. Write a short explanation of why the result occurred.

Skills assessments are the checkpoint. If an assessment fails, return to the vault note rather than guessing. Failure usually means a concept was skipped.

> [!warning+] Authorization
>
> Every exercise runs inside Hack The Box infrastructure. Do not apply the same action to a real network. The vault's rules of engagement and lab-only boundary still apply.

---

## 6. Programming languages and tools

The visible module list names Introduction to Bash Scripting, Introduction to Python 3, Introduction to C#, and DNS Enumeration Using Python. A skill path named Programming for Cybersecurity mentions PowerShell, Bash, Python, and Go. Assembly appears in the Intro to Binary Exploitation path.

This is a useful language spread for security work. Start with Bash and Python. Add PowerShell for Windows paths. Add assembly only for binary exploitation.

Keep all code in the lab environment. Do not store real credentials. Label local reproductions as untested unless executed.

---

## 7. Duration and pacing

No time estimate is stated on the fetched page. Section counts are shown for paths, such as 93 sections for Basic Toolset and 205 sections for Information Security Foundations. Those counts are not durations. Record duration as `not verified`.

A practical plan is one module per week with a vault note before it. The [[Learning-Guide-HTB-Academy]] note gives a longer schedule.

---

## 8. Certificate and credential options

Certifications are a major part of this provider. The page lists several with exam included and shows prices of $490 or $1,260 at verification. The page also mentions a commercial-grade report as part of passing. That detail is verified from the fetched text.

Keep three facts separate.

- A module completion is education.
- A skills assessment is practice.
- A certification requires an exam and a report under separate rules.

Check the current certification page for exam format, renewal, and price before enrolling.

---

## 9. How this platform supports the vault

- `05-Linux-and-Ethical-Hacking-Tools/` is the strongest companion for the technical modules.
- `08-Penetration-Testing/` supplies methodology and reporting.
- `11-Identity-and-Access-Management/` supports Active Directory modules.
- `14-Practical-Labs-and-CTFs/` provides local labs for repetition.
- `10-Malware-Analysis/` connects to reverse engineering and forensics modules.

Use path text for vault modules outside this domain.

---

## 10. Recommended learning order

1. Complete Learning Process and Intro to Academy.
2. Complete Linux Fundamentals and Windows Fundamentals.
3. Study Introduction to Networking and Web Requests alongside `01-Networking-Fundamentals/`.
4. Add Bash scripting and Python scripting.
5. Follow the Information Security Foundations path.
6. Choose a job-role path such as Penetration Tester or SOC Analyst.
7. Follow [[Learning-Guide-HTB-Academy]] for the staged plan.

---

## 11. Limitations and verification notes

- The URL was fetched successfully on 2026-11-27. Prices, module counts, Pwnbox, and certification information come from that page.
- Durations, subscription tiers, and detailed exam rules are `not verified`.
- Prices are date-stamped observations and may change.
- No module content or solutions are reproduced here.

---

## Module journal format

Academy modules are longer than most platform rooms. Without a record, a learner finishes a module and remembers only the final exercise. Keep one journal entry per module section.

- Section title and the question it answers.
- One command or configuration that mattered.
- One observed output, copied exactly.
- One error and the correction.
- One vault note that explains the mechanism.

At the end of a module, write a paragraph that connects all section entries. This paragraph is the real deliverable. It shows whether the module produced understanding or a list of steps.

## Common mistakes

- Starting advanced modules before Linux and networking fundamentals. The failure will be blamed on the subject instead of the prerequisites.
- Rushing to the skills assessment. The assessment measures what has already been learned. It is not a teaching tool.
- Using a local lab for one section and Pwnbox for the next. Environment differences create false failures.
- Copying a report template without understanding what evidence belongs in it.
- Treating certification bundles as the only way to learn. Modules are useful without an exam.

## Worked example: an Active Directory module

A learner studies an enumeration module.

1. Read `11-Identity-and-Access-Management/Active-Directory/` notes on domain structure and naming.
2. Write the difference between a domain, a forest, and a trust in your own words.
3. Confirm the lab scope from the module page before running any command.
4. Run one narrow enumeration command and copy the output.
5. Name one result that is useful and one that is noise.
6. Explain why the noisy result still matters to an attacker.
7. Write the module paragraph that connects the steps.

The scope check in step three is a habit that transfers to real engagements. It belongs in every exercise.

## Deciding on a certification

The page lists several certifications at two price points at verification. Choose one only after completing a related job-role path. Compare the module list in the certification with modules already completed. If most are familiar, preparation is short. If most are new, more study is needed.

Write three facts in the decision note: what the credential proves, what it does not prove, and the price with its check date. If a fact is not stated on the official page, write `not verified`.

## Comparison with nearby providers

[[TryHackMe]] is easier for a beginner and stronger on guided first exposure. [[Offensive-Security-Courses]] is more exam-focused and assumes more experience. [[PortSwigger-Web-Security-Academy]] is free and stronger on web vulnerabilities. Hack The Box Academy sits between them: structured modules, strong labs, and a clear role and certification ladder.

A learner can use TryHackMe for the first month and Academy for the next six. That avoids paying before the fundamentals are in place.

## A second worked example: a web module

A learner studies an introduction to web applications module.

1. Read the HTTP and request sections in `07-Web-Security/Web-Fundamentals/`.
2. Write the difference between a GET parameter and a POST body in one sentence.
3. Open the module and list each section title before starting.
4. Use the in-browser environment to send one request and copy the exact response headers.
5. Change one header and observe how the application responds.
6. Write a paragraph that connects the observation to a vault note.
7. Record one error and its correction.

This exercise is deliberately small. Its purpose is to make the request and response concrete. Later web exploitation modules depend on that concreteness.

## Rechecking this note

Module counts, section counts, prices, and certification names change. Before enrolling, recheck the module you plan to take, not the home page. Record its difficulty label, section count, and any stated prerequisite with a date.

Certification prices were observed at verification and are tied to bundles. Treat them as a dated fact. Confirm whether an exam attempt is included and whether a report is required. If the page is silent, write `not verified`. Do not carry an old price into a new budget.

## References

- [Hack The Box Academy](https://academy.hackthebox.com/) — Accessed 2026-11-27.
