---
title: Offensive Security Courses
module: References and Resources
category: Courses
resource_type: course
difficulty: Intermediate to Advanced
status: ACTIVE
last_verified: 2026-11-27
tags:
  - courses
  - offsec
  - penetration-testing
  - certifications
url: https://www.offsec.com/
related_modules:
  - "08-Penetration-Testing/"
  - "05-Linux-and-Ethical-Hacking-Tools/"
  - "10-Malware-Analysis/"
---

# Offensive Security Courses

> [!info]+ Key idea
>
> OffSec, formerly Offensive Security, is a paid training and certification provider known for hands-on penetration testing courses and exams. The fetched page states a Learn One subscription price, a large learning library, and industry-recognized certifications. Exact per-course prices are not stated on that page.

---

## 1. Course record

| Field | Value |
|---|---|
| Course name | OffSec training catalog, including Learn One and individual courses such as PEN-200 and WEB-300 |
| Provider | OffSec Services, LLC |
| Official URL | https://www.offsec.com/ |
| Difficulty | Intermediate to Advanced |
| Prerequisites | Solid networking, Linux, and scripting fundamentals before the main courses |
| Main topics | Penetration testing, web exploitation, exploit development, active directory, SOC defense, and offensive AI |
| Practical labs | The page states 750 plus labs and Proving Grounds Practice environments |
| Programming languages | Python, scripting, assembly, and C are common in higher-level courses. Exact requirement is course-specific |
| Estimated duration | The page states 7,500 plus hours of content across the library. Per-course duration: `not verified` |
| Price or access model | Paid. Learn One was listed at $2,749 per year with a promotional price of $2,199 at verification. Individual course prices: `not verified` |
| Certificate availability | Yes. The page states 14 certifications and includes exam attempts in Learn One. Exam rules vary by certification |
| Last verified | 2026-11-27 |
| Relevant vault modules | `08-Penetration-Testing/`, `05-Linux-and-Ethical-Hacking-Tools/`, `10-Malware-Analysis/` |
| Recommended learning order | Build fundamentals, then PEN-200 level, then specialise in web, exploit development, or defense |

The fetched page names course codes such as PEN-200, WEB-200, WEB-300, SOC-200, EXP-301, and PEN-300. It also mentions Learn One, subscriptions, learning paths, Proving Grounds Practice, and certification offerings. The OSCP certification is described on the page in historical marketing text.

> [!warning+] Price is a dated observation
>
> The $2,749 list price and $2,199 promotional price were shown on 2026-11-27 with promotion wording. Treat them as observed values, not a lasting quote. The Learn One package was described as one year of access to one 200 or 300 level course, its labs, and two exam attempts. Recheck before buying.

---

## 2. Who this provider is for

OffSec is not a starting point for most learners. Its courses assume that the reader can already use Linux, understand TCP/IP, and write a simple script. A beginner who starts here will spend more time on prerequisites than on the course.

The right time to use OffSec is after the vault's fundamentals are solid. The learner should be able to explain the following without notes.

- The stages of a penetration test and the role of rules of engagement.
- TCP handshake, common ports, and basic network segmentation.
- Linux shell use and basic Python scripting.
- How a web request is structured.

Those topics live in `08-Penetration-Testing/`, `01-Networking-Fundamentals/`, and `05-Linux-and-Ethical-Hacking-Tools/`.

---

## 3. Prerequisites and audience

The intended audience is a security professional or a serious learner preparing for a certification. The page describes Learn One as end-to-end online training for security professionals.

Practical prerequisites for study success include the following.

- A dedicated lab host or reliable browser lab access.
- Enough time for long lab sessions.
- A note system that records commands and failures.
- Comfort with reading documentation instead of being told every step.

The training is deliberately difficult. That is part of its value. The learner should expect to be stuck and should plan to resolve stuck states through method rather than answer copying.

---

## 4. Main topics and structure

The catalog covers several disciplines.

- Penetration testing methodology and practice. This maps to `08-Penetration-Testing/`.
- Web application exploitation. This maps to `07-Web-Security/`.
- Exploit development and binary exploitation. This maps to `10-Malware-Analysis/` and `06-Operating-System-Security/Memory-Protection/`.
- Defensive security and SOC work. This maps to `03-Network-Security/` and `09-Digital-Forensics/`.
- Offensive AI, a newer area mentioned on the page. Treat as evolving.

Course codes change and syllabi are detailed on individual pages. Do not infer a full syllabus from a code name. Read the official course page.

---

## 5. Practical labs

The page emphasizes hands-on practice over passive video. It states 750 plus labs, more than 125 learning paths, and Proving Grounds Practice. Learn One includes labs with the course and exam attempts.

A study loop for an OffSec course follows a strict pattern.

1. Read the relevant vault methodology note before the module.
2. Build a lab plan with a defined target range and scope.
3. Work through the exercise and record every command.
4. Write the failed attempts as well as the success.
5. Produce a short report as if for a client.

The report habit matters. Certification at this level often requires documentation, not just access. The vault's `08-Penetration-Testing/Reporting/` folder supports this skill.

> [!warning+] Isolated lab only
>
> Use only the provided lab environment or a personal isolated virtual machine. Never point an exploit at a system without explicit written authorization. The vault's rules-of-engagement material defines that boundary.

---

## 6. Programming languages and tools

Offensive courses commonly require Python for scripting, Bash for Linux automation, and assembly or C for exploit development. Windows paths may use PowerShell. The exact mix depends on the course.

The vault's `05-Linux-and-Ethical-Hacking-Tools/` gives command-level grounding before the learner meets these tools in a timed exam context. Use synthetic data and lab-only targets.

---

## 7. Duration and pacing

The provider page states a large library total of 7,500 plus hours. That is a catalog figure, not a course duration. Per-course duration is `not verified`.

A realistic plan treats a main course as a multi-month commitment. Use weekly blocks and a monthly review. The review should check whether the learner can reproduce a lab from notes without re-reading the material.

---

## 8. Certificate and credential options

Certifications are central to this provider. The page states 14 certifications. Learn One includes two exam attempts for the chosen course. Exact exam rules, renewal policies, and pass criteria are `not verified` on the home page.

Keep these categories clear.

- Course access includes content and labs.
- Exam attempts are a separate entitlement listed in Learn One.
- Certification is awarded only after passing the exam under its rules.
- Certification renewal follows a separate policy.

Read the official certification page for each credential before planning.

---

## 9. How this provider supports the vault

- `08-Penetration-Testing/` is the main companion for methodology, exploitation, and reporting.
- `05-Linux-and-Ethical-Hacking-Tools/` supports tool fluency.
- `10-Malware-Analysis/` supports exploit development and reverse engineering topics.
- `07-Web-Security/` supports the web courses.
- [[Hack-The-Box-Academy]] and [[TryHackMe]] are lower-cost routes to build the same prerequisite skills.

Use path text for vault modules outside this domain.

---

## 10. Recommended learning order

1. Finish the vault networking and Linux fundamentals.
2. Complete a beginner lab platform to build confidence.
3. Study `08-Penetration-Testing/` end to end, including rules of engagement.
4. Take a core penetration testing course at this provider.
5. Specialise in web exploitation, exploit development, or defense.
6. Attempt certification only after reproducing labs from notes.

---

## 11. Limitations and verification notes

- The URL was fetched successfully on 2026-11-27. Prices, library counts, course codes, and exam attempts come from that page.
- Per-course prices, per-course durations, and certification rules are `not verified`.
- Promotional pricing is date-stamped and may expire.
- No paid course material is reproduced here.

---

## Preparing before enrollment

The main risk with this provider is starting too early. A learner who has not built fundamentals will spend the course learning prerequisites under pressure. Do three things before paying.

- Reproduce a small penetration test in a personal lab from start to finish, including the report.
- Read `08-Penetration-Testing/` through the reporting module.
- Write down three topics that are still unclear and confirm that the chosen course addresses them.

If the third list is still long, use [[TryHackMe]] or [[Hack-The-Box-Academy]] for another month. The subscription price is a dated observation and should not drive the decision.

## Common mistakes

- Treating lab access as a substitute for methodology. A root shell without a scope note is not a penetration test.
- Memorising tool flags instead of learning what a tool answers.
- Skipping the report. Certification at this level often requires documentation as evidence of work.
- Reusing a lab technique on a real system without permission. The lab environment is the only authorized target here.
- Starting an advanced course before exploit development or scripting fundamentals exist.

## Worked example: one lab and its report

A learner completes a lab that exploits a vulnerable service.

1. Write the scope from the lab description before connecting.
2. State one hypothesis about the service and the reason for it.
3. Test the hypothesis with one action and copy the output.
4. Confirm access and immediately record how it was obtained.
5. Write three findings in plain English with evidence and impact.
6. Write one remediation for each finding.
7. Produce a short report using `08-Penetration-Testing/Reporting/` structure.

Steps one and four are the ones beginners omit. They are also the ones that matter most in professional work.

## Subscription versus individual course

The fetched page describes Learn One as one year of access to one 200 or 300 level course, its labs, and two exam attempts. It also describes a larger learning library through subscription. Which option is better depends on the goal.

A learner pursuing one certification should compare the cost of one course bundle with the annual subscription. A learner exploring several areas benefits more from broad access. Do not infer a price for either from this note. Read the live pricing page and record the date.

## Comparison with SANS

SANS is instructor-led and structured around intensive multi-day courses with GIAC exams. OffSec is more self-directed and lab-intensive. Both are paid and both are aimed at professionals. A learner who wants guided instruction and immediate feedback may prefer SANS. A learner who wants to struggle through labs may prefer OffSec. The vault supports both with methodology and reporting theory.

## A second worked example: reading a course code

A learner sees a course code such as WEB-300 and assumes it is an intermediate web course. The code alone does not define the syllabus.

1. Open the official course page for that code.
2. Copy the stated prerequisite list into your note.
3. List the topics the page names and map each to a vault module.
4. Identify one topic that has no vault note and mark it as a gap.
5. Read the lab description and count the stated labs if a number is given.
6. Write one sentence on why this course matters for the target role.
7. Record the verification date.

The prerequisite list is the most useful part. It tells the learner whether the course is appropriate now or later. A course taken too early is expensive practice in frustration.

## Rechecking this note

The home page states a library count, a lab count, an hours figure, and a subscription price. All four are dated observations. Recheck each before using it in a decision.

Write `not verified` for any individual course price that the page does not show. Exam rules and renewal policies live on separate certification pages and were not fetched for this note. Do not infer them from marketing text.

## References

- [OffSec](https://www.offsec.com/) — Accessed 2026-11-27.
